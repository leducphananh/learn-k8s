# Bài 10: Gỡ Lỗi Kubernetes (Troubleshooting & Debugging)

Tài liệu này hướng dẫn quy trình gỡ lỗi chuẩn mực trong Kubernetes, giải thích nguyên nhân và dấu hiệu của các trạng thái lỗi phổ biến nhất (`ImagePullBackOff`, `CrashLoopBackOff`, `Pending`, `OOMKilled`), cùng kịch bản thực hành gỡ lỗi trực tiếp với file `broken-deployment.yaml`.

---

## 1. Đặt vấn đề: Tại sao cần quy trình chuẩn khi gỡ lỗi K8s?

Trong môi trường máy chủ truyền thống (VM / VPS), khi có lỗi bạn thường SSH vào server và xem file syslog.

Trong Kubernetes:
* Pod có tính **tạm thời (ephemeral)**, có thể bị xoá và tạo lại tự động.
* Ứng dụng chạy đóng gói trong container bị cô lập.
* Lỗi có thể xuất phát từ nhiều tầng: **Cấu hình K8s (Manifest) $\rightarrow$ Tải Image $\rightarrow$ Lập lịch Node $\rightarrow$ Code ứng dụng $\rightarrow$ Mạng/Service**.

Nếu không có quy trình, bạn sẽ mất nhiều thời gian đoán mò. Kubernetes đã tích hợp sẵn công cụ cung cấp thông tin cực kỳ chi tiết — chỉ cần **đọc đúng nơi, hỏi đúng lệnh**.

---

## 2. Kiến thức cốt lõi

### 2.1. Quy trình 4 bước vàng để gỡ lỗi Pod

```text
  [ Bước 1: kubectl get pods ]
       │
       ▼ (Xác định triệu chứng: Status là gì? Có Restart không?)
  [ Bước 2: kubectl describe pod <tên-pod> ]
       │
       ▼ (Soi bảng Events ở cuối - giải quyết được 80-90% vấn đề)
  [ Bước 3: kubectl logs <tên-pod> ]
       │
       ▼ (Đọc log ứng dụng stdout/stderr; thêm --previous nếu vừa crash)
  [ Bước 4: kubectl exec -it <tên-pod> -- sh ]
         (Vào bên trong container kiểm tra file, mạng, biến môi trường)
```

1. **Bước 1 — `kubectl get pods -o wide`:** Đọc cột `STATUS` (`Pending`, `CrashLoopBackOff`, `ErrImagePull`), cột `RESTARTS` (tăng liên tục nghĩa là app crash sau khi chạy) và `READY` (`0/1` nghĩa là chưa sẵn sàng nhận traffic).
2. **Bước 2 — `kubectl describe pod <tên-pod>` (Vũ khí số 1):** Cuộn xuống bảng **`Events`** ở cuối cùng và kiểm tra mục `State` / `Last State` (xem `Reason` và `Exit Code`).
3. **Bước 3 — `kubectl logs <tên-pod>`:** Xem log đầu ra; dùng thêm **`--previous`** để đọc lại log của lần chạy trước khi Pod crash.
4. **Bước 4 — `kubectl exec -it <tên-pod> -- sh`:** Chỉ chạy được khi container đang `Running`, dùng để kiểm tra mạng/DNS, file cấu hình và `env`.

### 2.2. Bảng chẩn đoán các lỗi thường gặp

| Trạng thái (`STATUS`) | Ý nghĩa | Nguyên nhân thường gặp | Lệnh kiểm tra chính |
| :--- | :--- | :--- | :--- |
| **`ImagePullBackOff`** / **`ErrImagePull`** | Không tải được container image | • Sai tên image hoặc tag<br>• Private registry thiếu `imagePullSecrets`<br>• Lỗi mạng / rate limit | `kubectl describe pod <tên-pod>` (xem mục `Events`) |
| **`CrashLoopBackOff`** | Container bật lên rồi crash ngay, K8s thử lại liên tục | • Lỗi code / thiếu biến môi trường<br>• Sai `command` / `args`<br>• Không kết nối được DB lúc khởi động | `kubectl logs <tên-pod> --previous`<br>`kubectl describe pod <tên-pod>` |
| **`OOMKilled`** (`Exit Code 137`) | Dùng vượt quá RAM `limits` | • Cấu hình `limits.memory` quá thấp<br>• App bị rò rỉ bộ nhớ (memory leak) | `kubectl describe pod <tên-pod>` (mục `Last State`) |
| **`Pending`** | Chưa xếp được Pod vào Node nào | • Cụm hết CPU/RAM<br>• PVC chưa có PV thỏa mãn<br>• Node bị Taint / lệch `nodeSelector` | `kubectl describe pod <tên-pod>` (mục `Events`) |
| **`CreateContainerConfigError`** | Lỗi nạp cấu hình trước khi bật container | • Trỏ tới `ConfigMap` hoặc `Secret` chưa tồn tại | `kubectl describe pod <tên-pod>` |
| **`Running` nhưng không gọi được** | Pod xanh nhưng traffic báo lỗi/timeout | • Lệch `selector` giữa Service và Pod<br>• `readinessProbe` bị fail | `kubectl get endpoints <tên-svc>`<br>`kubectl describe pod <tên-pod>` |

---

## 3. Giải phẫu cấu hình `broken-deployment.yaml`

Xem cấu hình cố tình gây lỗi trong `10-debug/broken-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: broken-app
  template:
    metadata:
      labels:
        app: broken-app
    spec:
      containers:
        - name: broken-app
          image: nginx:this-image-does-not-exist   # <-- Tag image cố tình ghi sai
          ports:
            - containerPort: 80
```

* Mọi cấu hình khác (`selector`, `labels`, `ports`) đều hợp lệ, chỉ duy nhất dòng `image: nginx:this-image-does-not-exist` trỏ đến tag không tồn tại trên Docker Hub.

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

### Bước 1: Triển khai file lỗi lên Cluster
```bash
kubectl apply -f 10-debug/broken-deployment.yaml
```

### Bước 2: Quan sát hiện tượng
```bash
kubectl get pods -l app=broken-app -w
```
👉 **Quá trình chuyển trạng thái:** `ContainerCreating` $\rightarrow$ `ErrImagePull` $\rightarrow$ `ImagePullBackOff` (cột `READY` vẫn là `0/1`).

### Bước 3: Truy vết nguyên nhân bằng `describe`
```bash
kubectl describe pod -l app=broken-app
```
Cuộn xuống mục **`Events`**, Kubelet báo rõ:
```text
Warning  Failed   ...  kubelet  Failed to pull image "nginx:this-image-does-not-exist": ... not found
Warning  Failed   ...  kubelet  Error: ImagePullBackOff
```

### Bước 4: Sửa lỗi (Fixing)
Bạn có thể sửa bằng 1 trong 2 cách:
* **Cách 1 (Sửa nhanh trực tiếp bằng lệnh):**
  ```bash
  kubectl set image deployment/broken-app broken-app=nginx:alpine
  ```
* **Cách 2 (Sửa trong `10-debug/broken-deployment.yaml` rồi apply lại):**  
  Đổi `image: nginx:this-image-does-not-exist` thành `image: nginx:alpine`, rồi chạy:
  ```bash
  kubectl apply -f 10-debug/broken-deployment.yaml
  ```

### Bước 5: Kiểm tra kết quả & Dọn dẹp
```bash
kubectl get pods -l app=broken-app
# Lúc này Pod mới đạt 1/1 Running!

# Dọn dẹp sau thực hành:
kubectl delete -f 10-debug/broken-deployment.yaml
kubectl get pods
```

---

## 5. Bảng tra cứu lệnh `kubectl` gỡ lỗi

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem chi tiết cấu hình, trạng thái crash & bảng **Events** | `kubectl describe pod <tên-pod>` |
| Xem log hiện tại / theo dõi trực tiếp | `kubectl logs <tên-pod>` / `kubectl logs -f <tên-pod>` |
| Xem log của lần chạy **trước khi crash** | `kubectl logs <tên-pod> --previous` |
| Xem log theo nhãn hoặc container cụ thể | `kubectl logs -l app=<nhãn>` / `kubectl logs <pod> -c <container>` |
| Mở terminal tương tác bên trong Pod | `kubectl exec -it <tên-pod> -- sh` |
| Xem toàn bộ Events sắp xếp theo thời gian | `kubectl get events --sort-by='.metadata.creationTimestamp'` |
| Lọc chỉ xem các Event cảnh báo (`Warning`) | `kubectl get events --field-selector type=Warning` |
| Sắp xếp Pod theo số lần restart nhiều nhất | `kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'` |
| Theo dõi mức dùng CPU/RAM thực tế *(cần metrics-server)* | `kubectl top pods` |
