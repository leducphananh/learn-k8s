# Bài 11: ConfigMap — Tách Biệt Cấu Hình Khỏi Mã Nguồn

Tài liệu này giải thích chi tiết về **ConfigMap**, nguyên lý tách biệt cấu hình khỏi mã nguồn (12-Factor App), 2 cách đưa cấu hình vào Pod (biến môi trường vs mount file), hiện tượng khi cập nhật ConfigMap, và hướng dẫn thực hành với `configmap.yaml`, `deployment-env.yaml`, `nginx.conf`.

---

## 1. Đặt vấn đề: Tại sao không ghi cứng cấu hình vào Docker Image?

Theo nguyên tắc **12-Factor App**, bạn **không bao giờ nên hardcode (ghi cứng) cấu hình vào mã nguồn hay Docker Image**:
* Cùng một Docker image, khi chạy ở môi trường **dev** sẽ nối database dev, cổng khác; khi lên **staging/prod** lại phải dùng cấu hình khác mà không cần build lại Image mới.

👉 **ConfigMap** giải quyết bài toán này bằng cách lưu trữ cấu hình dạng **Key - Value** hoặc file văn bản tách rời hoàn toàn khỏi Pod.

> ⚠️ **Lưu ý bảo mật:** ConfigMap lưu dữ liệu dạng **văn bản thô (Plaintext)**. Với dữ liệu nhạy cảm (mật khẩu, API key, token), phải dùng **Secret** (Bài 12).

---

## 2. Kiến thức cốt lõi

```text
               ┌──▶ Cách 1: Nạp thành Biến Môi Trường (Env Variables)
               │    ├── 1A: Nạp toàn bộ (envFrom -> configMapRef)
[ ConfigMap ] ─┤    └── 1B: Nạp từng key lẻ (env -> valueFrom.configMapKeyRef)
               │
               └──▶ Cách 2: Gắn thành File Cấu Hình (Volume Mount)
                    └── Mount file trực tiếp vào container (ví dụ: nginx.conf)
```

### So sánh 2 cách nạp ConfigMap vào Pod:
| Cách sử dụng | Cách hoạt động | Khi sửa ConfigMap, Pod cũ có tự cập nhật? |
| :--- | :--- | :--- |
| **Biến môi trường** (`envFrom` / `env`) | Giá trị được tiêm vào lúc container khởi động | ❌ **Không** — bắt buộc phải `kubectl rollout restart deployment` |
| **Gắn Volume** (`volumes` $\rightarrow$ `configMap`) | K8s mount key thành file vào thư mục trong container | ✅ **Có** — Kubelet tự đồng bộ file mới sau vài chục giây *(trừ khi dùng `subPath`)* |

---

## 3. Giải phẫu cấu hình (`configmap.yaml`, `deployment-env.yaml` & `nginx.conf`)

### 3.1. File `11-configmap/configmap.yaml`
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
data:
  APP_ENV: 'development'
  APP_PORT: '3000'
  API_URL: 'http://backend-service:8080'
  LOG_LEVEL: 'info'
```
* `data`: Chứa danh sách cặp Key-Value (giá trị nên đặt trong dấu nháy để tránh lỗi kiểu số/boolean trong YAML).

### 3.2. File `11-configmap/deployment-env.yaml` (Nạp qua `envFrom`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: config-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: config-demo
  template:
    metadata:
      labels:
        app: config-demo
    spec:
      containers:
        - name: app
          image: busybox:1.36
          command: ['sh', '-c']
          args:
            - |
              echo "Application started"
              echo "APP_ENV=$APP_ENV"
              echo "APP_PORT=$APP_PORT"
              echo "API_URL=$API_URL"
              sleep 3600
          envFrom:
            - configMapRef:
                name: backend-config   # Nạp toàn bộ key thành biến môi trường
```

### 3.3. Mẫu dùng cho `nginx.conf` (Nạp từng key hoặc Mount thành File)
* **Chọn lọc 1 biến lẻ:**
  ```yaml
  env:
    - name: MY_PORT
      valueFrom:
        configMapKeyRef:
          name: backend-config
          key: APP_PORT
  ```
* **Mount `11-configmap/nginx.conf` thành file cấu hình trong container Nginx:**
  ```yaml
  volumeMounts:
    - name: config-volume
      mountPath: /etc/nginx/conf.d/default.conf
      subPath: nginx.conf
  volumes:
    - name: config-volume
      configMap:
        name: nginx-custom-config
  ```

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

### Bước 1: Tạo ConfigMap
```bash
kubectl apply -f 11-configmap/configmap.yaml
kubectl get configmaps
kubectl describe configmap backend-config
```
*(Mẹo tạo nhanh từ file `nginx.conf` không cần viết YAML: `kubectl create configmap nginx-custom-config --from-file=11-configmap/nginx.conf`)*.

### Bước 2: Triển khai Deployment dùng ConfigMap
```bash
kubectl apply -f 11-configmap/deployment-env.yaml
kubectl get pods -l app=config-demo
```

### Bước 3: Kiểm tra biến môi trường trong Pod
```bash
# Cách 1: Xem log khởi động
kubectl logs -l app=config-demo

# Cách 2: Exec trực tiếp vào Pod kiểm tra env
kubectl exec -it deployment/config-demo -- env | grep APP_
```
👉 Kết quả hiện đúng `APP_ENV=development`, `APP_PORT=3000`, `API_URL=http://backend-service:8080`.

### Bước 4: Thử cập nhật ConfigMap và quan sát hiện tượng
1. Sửa `APP_PORT: '3000'` thành `'9000'` trong `11-configmap/configmap.yaml`, rồi chạy:
   ```bash
   kubectl apply -f 11-configmap/configmap.yaml
   kubectl exec deployment/config-demo -- printenv APP_PORT
   ```
   👉 Giá trị vẫn là **`3000`** vì biến môi trường chỉ được nạp lúc container bật lên!
2. Khởi động lại Deployment để Pod mới nhận cấu hình mới:
   ```bash
   kubectl rollout restart deployment config-demo
   kubectl logs -l app=config-demo
   ```
   👉 Pod mới sẽ in ra **`APP_PORT=9000`**. *(Nhớ đổi lại `'3000'` nếu muốn giữ nguyên file mẫu)*.

### Bước 5: Dọn dẹp tài nguyên
```bash
kubectl delete -f 11-configmap/deployment-env.yaml
kubectl delete -f 11-configmap/configmap.yaml
kubectl get pods,configmaps
```

---

## 5. Bảng tra cứu lệnh `kubectl` với ConfigMap

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem danh sách ConfigMap | `kubectl get cm` (hoặc `kubectl get configmaps`) |
| Xem chi tiết nội dung ConfigMap | `kubectl describe cm <tên-cm>` / `kubectl get cm <tên-cm> -o yaml` |
| Tạo ConfigMap từ giá trị trực tiếp (`literal`) | `kubectl create cm <tên> --from-literal=KEY=VALUE` |
| Tạo ConfigMap từ file cấu hình / file `.env` | `kubectl create cm <tên> --from-file=<path>` / `--from-env-file=.env` |
| Restart Deployment để nạp lại biến môi trường mới | `kubectl rollout restart deployment <tên-deployment>` |
| Xoá ConfigMap | `kubectl delete cm <tên-cm>` |
