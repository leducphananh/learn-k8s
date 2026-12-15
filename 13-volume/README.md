# Bài 13: Volume & emptyDir — Chia Sẻ Dữ Liệu Trong Pod

Tài liệu này giải thích vấn đề lưu trữ tạm thời của Container, cách **Volume (`emptyDir`)** giúp giữ dữ liệu qua các lần container restart và chia sẻ file giữa nhiều container trong cùng một Pod, kèm hướng dẫn thực hành với `emptydir.yaml`.

---

## 1. Đặt vấn đề: Tại sao Container mất dữ liệu khi Restart?

Mặc định, hệ thống tập tin (filesystem) bên trong một Container có tính chất **tạm thời (ephemeral)**:
1. **Dữ liệu biến mất khi container restart:** Khi tiến trình trong container bị crash và K8s khởi động lại container, toàn bộ file đã ghi trong container bị xoá sạch, quay về trạng thái gốc của Image.
2. **Không chia sẻ được file giữa các container:** Hai container chạy cạnh nhau trong cùng một Pod mặc định bị cô lập ổ đĩa, không đọc được file của nhau.

👉 **Kubernetes Volume (`emptyDir`)** giúp bảo toàn dữ liệu xuyên suốt vòng đời của Pod và cho phép các container trong cùng Pod đọc/ghi chung một thư mục.

---

## 2. Kiến thức cốt lõi

```text
           [ Pod: shared-volume-demo ]
 ┌──────────────────────────────────────────────┐
 │                                              │
 │  [ Container: writer ]   [ Container: reader ]│
 │         │                       ▲            │
 │     ghi │                       │ đọc        │
 │         ▼                       │            │
 │    (/data/time.txt)        (/data/time.txt)  │
 │         └───────────┬───────────┘            │
 │                     ▼                        │
 │           [ Volume: shared-data ]            │
 │                 (emptyDir)                   │
 └──────────────────────────────────────────────┘
```

### Vòng đời của `emptyDir`:
* **Khởi tạo:** Tạo một thư mục trống rỗng ngay khi Pod được xếp lên Node.
* **Khi 1 Container trong Pod crash/restart:** Dữ liệu trong `emptyDir` **VẪN ĐƯỢC GIỮ NGUYÊN**.
* **Khi cả Pod bị xoá:** Dữ liệu trong `emptyDir` **BỊ XOÁ VĨNH VIỄN** (để giữ dữ liệu ngay cả khi xoá Pod/Deployment, cần học sang `PV/PVC` ở Bài 14).

### Tổng quan các loại Volume phổ biến trong Kubernetes:
| Loại Volume | Dữ liệu lưu ở đâu? | Tồn tại bao lâu? | Ứng dụng thực tế |
| :--- | :--- | :--- | :--- |
| **`emptyDir`** | Ổ cứng Node hoặc RAM (`medium: Memory`) | **Chết cùng với Pod** | Cache, file tạm, chia sẻ file giữa container trong 1 Pod |
| **`hostPath`** | Thư mục của máy chủ Node | Lưu trên Node cụ thể | Pod hệ thống cần đọc log Node / Docker socket |
| **`configMap` / `secret`** | Bộ nhớ K8s | Gắn theo tài nguyên | Nạp file cấu hình, chứng chỉ SSL |
| **`PersistentVolume (PV/PVC)`** | Ổ đĩa độc lập (EBS, Disk, NFS...) | **Vĩnh viễn** (Sống qua vòng đời Pod) | Database (PostgreSQL, MySQL, Redis) |

---

## 3. Giải phẫu cấu hình `emptydir.yaml`

Xem cấu hình mô hình **Producer - Consumer** (1 Container ghi + 1 Container đọc) trong `13-volume/emptydir.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-volume-demo
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command: ['sh', '-c']
      args:
        - |
          while true; do
            date >> /data/time.txt
            sleep 5
          done
      volumeMounts:
        - name: shared-data          # Trùng tên với volume khai báo ở cấp Pod bên dưới
          mountPath: /data           # Đường dẫn gắn vào bên trong container writer

    - name: reader
      image: busybox:1.36
      command: ['sh', '-c', 'sleep 3600']
      volumeMounts:
        - name: shared-data          # Cùng gắn volume shared-data vào /data của container reader
          mountPath: /data

  volumes:
    - name: shared-data
      emptyDir: {}                   # Có thể thêm medium: Memory & sizeLimit: 128Mi để làm RAM disk
```

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

### Bước 1: Khởi tạo Multi-container Pod
```bash
kubectl apply -f 13-volume/emptydir.yaml
kubectl get pods
```
👉 **Chú ý:** Cột `READY` hiển thị **`2/2`** (cả 2 container `writer` và `reader` đều đang chạy trong cùng 1 Pod).

### Bước 2: Kiểm tra chia sẻ dữ liệu giữa 2 container
Dùng container `reader` để đọc file `/data/time.txt` do container `writer` tạo ra:
```bash
kubectl exec -it shared-volume-demo -c reader -- cat /data/time.txt

# Theo dõi dòng thời gian mới ghi vào mỗi 5 giây (Ctrl + C để thoát):
kubectl exec -it shared-volume-demo -c reader -- tail -f /data/time.txt
```

### Bước 3: Thử nghiệm tính bền vững khi Container restart
1. Giết tiến trình chính bên trong container `writer`:
   ```bash
   kubectl exec -it shared-volume-demo -c writer -- kill 1
   kubectl get pods
   ```
   👉 Cột `RESTARTS` tăng lên `1` (`writer` vừa restart lại).
2. Đọc lại file từ `reader`:
   ```bash
   kubectl exec -it shared-volume-demo -c reader -- cat /data/time.txt
   ```
   👉 Dữ liệu ghi trước lúc crash **vẫn còn nguyên**!

### Bước 4: Thử nghiệm vòng đời khi Xoá hẳn Pod
```bash
kubectl delete -f 13-volume/emptydir.yaml
kubectl apply -f 13-volume/emptydir.yaml
kubectl exec -it shared-volume-demo -c reader -- cat /data/time.txt
```
👉 Toàn bộ các dòng thời gian của lần chạy trước đã **mất sạch**, chứng minh `emptyDir` gắn liền với vòng đời của Pod.

### Bước 5: Dọn dẹp tài nguyên
```bash
kubectl delete -f 13-volume/emptydir.yaml
kubectl get pods
```

---

## 5. Bảng tra cứu lệnh `kubectl` với Multi-Container Pod

Khi Pod có từ 2 container trở lên, luôn dùng thêm cờ **`-c <tên-container>`**:

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem log của một container cụ thể trong Pod | `kubectl logs <tên-pod> -c <tên-container>` |
| Theo dõi log thời gian thực của container | `kubectl logs -f <tên-pod> -c <tên-container>` |
| Mở terminal vào container cụ thể | `kubectl exec -it <tên-pod> -c <tên-container> -- sh` |
| Chạy nhanh 1 lệnh trong container cụ thể | `kubectl exec <tên-pod> -c <tên-container> -- <lệnh>` |
