# Bài 06: Pod — Đơn Vị Triển Khai Nhỏ Nhất Trong Kubernetes

Tài liệu này giải thích khái niệm **Pod**, mối quan hệ giữa **Container** và **Pod**, cấu trúc 4 trường gốc của một file manifest Kubernetes (`pod.yaml`), vòng đời/trạng thái của Pod, cùng hướng dẫn thực hành trên macOS (OrbStack) & Windows (Docker Desktop).

---

## 1. Đặt vấn đề: Tại sao Kubernetes không chạy thẳng Container?

Ở bài `03-docker` và `04-compose`, bạn làm việc trực tiếp với từng Container. Tuy nhiên, trong hệ thống phân tán lớn, đôi khi một ứng dụng chính cần đi kèm sát sườn với một container phụ trợ (ví dụ: app chính sinh log ra ổ đĩa + container sidecar đọc và đẩy log đó đi).

👉 Thay vì quản lý từng Container rời rạc, **Kubernetes bọc Container vào bên trong một lớp vỏ gọi là `Pod`**:
* Kubernetes không bao giờ chạy trực tiếp Container trần; đơn vị nhỏ nhất nó tạo và lập lịch lên Node luôn là **Pod**.

---

## 2. Kiến thức cốt lõi

```text
┌─────────────────── Pod (1 IP riêng, chung Volume) ───────────────────┐
│                                                                      │
│   ┌───────────────────────┐          ┌───────────────────────────┐   │
│   │  Container 1 (Chính)  │◀────────▶│  Container 2 (Sidecar)    │   │
│   │  (Ví dụ: nginx :80)   │localhost │  (Tùy chọn, ít dùng hơn)  │   │
│   └───────────┬───────────┘          └─────────────┬─────────────┘   │
│               └──────────▶ [ Volume ] ◀────────────┘                 │
└──────────────────────────────────────────────────────────────────────┘
```

### Đặc điểm của Pod:
* **Vỏ bọc Container:** 90% trường hợp là **1 Pod = 1 Container**; trường hợp đặc biệt mới gộp 2+ container vào 1 Pod.
* **Chia sẻ tài nguyên trong cùng 1 Pod:**
  * **Chung địa chỉ IP:** Giao tiếp với nhau qua `localhost`.
  * **Chung Volume:** Cùng mount vào ổ đĩa dùng chung.
* **Tính tạm thời (Ephemeral):** Pod **không tự phục hồi (no self-healing)**. Nếu một Pod bị xoá hoặc Node chạy nó gặp sự cố, Kubernetes sẽ **không** tự tạo lại Pod mới thay thế (đó là lý do thực tế ta dùng `Deployment` ở bài `07`).

> 💡 **Ẩn dụ "Căn hộ và Thành viên":**
> * **Container** = Thành viên (mỗi người làm 1 việc).
> * **Pod** = Căn hộ chung cư (có **1 số nhà chung = IP**, **1 kho chứa đồ = Volume**, các thành viên nói chuyện trực tiếp ở phòng khách qua `localhost`).

### Các trạng thái (`STATUS`) thường gặp của Pod:
* **`Pending`:** Pod đã được K8s chấp nhận nhưng chưa xếp được vào Node hoặc đang tải image.
* **`Running`:** Pod đã nằm trên Node và ít nhất một container đang chạy.
* **`Succeeded` / `Completed`:** Tất cả container đã chạy xong và thoát thành công (exit code `0`, thường gặp ở `Job`).
* **`Failed`:** Ít nhất một container thoát với mã lỗi khác `0`.
* **`CrashLoopBackOff`:** Container bị crash liên tục, K8s tự bật lại nhưng vẫn chết tiếp.
* **`ImagePullBackOff` / `ErrImagePull`:** Sai tên image, sai tag, hoặc không có quyền kéo image từ private registry.

---

## 3. Giải phẫu cấu hình `pod.yaml`

Mọi tài nguyên Kubernetes đều gồm **4 trường gốc cơ bản** (`apiVersion`, `kind`, `metadata`, `spec`):

```yaml
apiVersion: v1               # 1. Phiên bản API của K8s (Pod thuộc nhóm core v1)
kind: Pod                    # 2. Loại tài nguyên (Pod, Deployment, Service...)

metadata:                    # 3. Thông tin định danh của tài nguyên
  name: nginx-pod            # Tên duy nhất của Pod trong một namespace

spec:                        # 4. Đặc tả kỹ thuật (Mong muốn K8s chạy gì)
  containers:
    - name: nginx            # Tên của container bên trong Pod
      image: nginx:alpine    # Docker Image tải từ container registry
      ports:
        - containerPort: 80  # Cổng container lắng nghe (mang tính khai báo)
```

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

### Bước 1: Tạo Pod từ file `06-pod/pod.yaml`
```bash
kubectl apply -f 06-pod/pod.yaml
kubectl get pods -o wide
```
👉 Quan sát cột `STATUS` chuyển sang `Running`, cột `IP` hiển thị IP nội bộ của Pod và cột `NODE` cho biết Pod đang chạy trên Node nào.

### Bước 2: Kiểm tra chi tiết, xem log và tương tác với Pod
```bash
# Xem cấu hình chi tiết & bảng Events ở cuối (rất quan trọng khi gỡ lỗi)
kubectl describe pod nginx-pod

# Xem log của ứng dụng Nginx
kubectl logs nginx-pod

# Mở terminal shell bên trong container của Pod
kubectl exec -it nginx-pod -- sh
```

### Bước 3: Truy cập thử nghiệm vào Nginx
Tuỳ theo máy bạn đang dùng:
1. **Dùng Port Forward (Chạy được trên cả Windows Docker Desktop & macOS OrbStack):**
   ```bash
   kubectl port-forward pod/nginx-pod 8080:80
   # Mở trình duyệt tại: http://localhost:8080 (Ctrl + C để dừng)
   ```
2. **Truy cập thẳng IP của Pod *(Chỉ hỗ trợ trên macOS OrbStack)*:**
   Lấy IP từ `kubectl get pod -o wide` rồi chạy:
   ```bash
   curl http://<IP-CỦA-POD>
   ```
   *(Trên Windows Docker Desktop không gọi thẳng Pod IP từ máy thật được — hãy dùng `port-forward` ở cách 1).*

### Bước 4: Dọn dẹp tài nguyên
```bash
kubectl delete -f 06-pod/pod.yaml
kubectl get pods
```

---

## 5. Bảng tra cứu lệnh `kubectl` với Pod

| Mục đích | Câu lệnh |
| :--- | :--- |
| Tạo hoặc cập nhật Pod từ file YAML | `kubectl apply -f 06-pod/pod.yaml` |
| Tạo nhanh 1 Pod bằng lệnh trực tiếp (không cần YAML) | `kubectl run nginx-test --image=nginx:alpine` |
| Xem danh sách Pod / kèm IP & Node / theo dõi liên tục | `kubectl get pods` / `-o wide` / `-w` |
| Xem chi tiết cấu hình và bảng **Events** của Pod | `kubectl describe pod <tên-pod>` |
| Xem log hiện tại / theo dõi log trực tiếp | `kubectl logs <tên-pod>` / `kubectl logs -f <tên-pod>` |
| Forward cổng máy thật vào Pod | `kubectl port-forward pod/<tên-pod> 8080:80` |
| Mở terminal shell bên trong container | `kubectl exec -it <tên-pod> -- sh` |
| Xoá Pod theo file YAML hoặc theo tên | `kubectl delete -f 06-pod/pod.yaml` / `kubectl delete pod <tên-pod>` |
