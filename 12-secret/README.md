# Bài 12: Secret — Quản Lý Dữ Liệu Nhạy Cảm Trong Kubernetes

Tài liệu này giải thích chi tiết về **Secret**, sự khác biệt giữa **Secret** và **ConfigMap**, cơ chế mã hoá Base64, cách phối hợp cả ConfigMap lẫn Secret trong một Deployment, và hướng dẫn thực hành với `app-config.yaml`, `app-secret.yaml`, `app-deployment.yaml`.

---

## 1. Đặt vấn đề: Tại sao không lưu mật khẩu vào ConfigMap?

Ở bài `11-configmap`, ConfigMap lưu dữ liệu dưới dạng **văn bản thô (Plaintext)** — bất kỳ ai xem YAML hoặc chạy `kubectl describe cm` đều đọc được toàn bộ nội dung ngay lập tức.

👉 **Kubernetes Secret** được thiết kế riêng để lưu các thông tin nhạy cảm:
* Mật khẩu Database (`DB_PASSWORD`), API Keys, JWT Secret.
* Chứng chỉ bảo mật SSL/TLS (`kubernetes.io/tls`).
* Thông tin đăng nhập Docker Registry riêng tư (`kubernetes.io/dockerconfigjson`).

---

## 2. Kiến thức cốt lõi

```text
  [ app-config (ConfigMap) ] ──┐
  (NODE_ENV, DB_HOST, DB_PORT) │
                               ├──▶ [ Deployment: backend-app ] ──▶ [ 2 Pods backend ]
  [ app-secret (Secret) ]    ──┘     (envFrom: configMapRef + secretRef)
  (DB_USER, DB_PASSWORD)
```

### So sánh nhanh ConfigMap vs Secret:
| Đặc điểm | ConfigMap | Secret |
| :--- | :--- | :--- |
| **Mục đích** | Cấu hình chung không nhạy cảm (`DB_HOST`, `PORT`) | Dữ liệu nhạy cảm (`DB_PASSWORD`, `API_KEY`, SSL cert) |
| **Định dạng lưu trữ** | Plaintext đọc trực tiếp | Mã hoá **Base64** |
| **Khi `kubectl describe`** | Hiện rõ giá trị từng dòng | **Ẩn giá trị**, chỉ hiển thị số bytes (ví dụ `18 bytes`) |
| **Giới hạn kích thước** | Tối đa 1 MB | Tối đa 1 MB |

> ⚠️ **Hiểu lầm kinh điển cần nhớ:**  
> **Base64 KHÔNG PHẢI là mã hoá bảo mật (Encryption)** — nó chỉ là cách biểu diễn dữ liệu (Encoding) để tránh nhìn thấy trực tiếp bằng mắt thường. Bất kỳ ai lấy được chuỗi Base64 đều giải mã ra văn bản gốc trong 1 giây. Trong môi trường Production thực tế, ta cần bật thêm *Encryption at Rest* cho `etcd`, kết hợp RBAC phân quyền đọc Secret, hoặc dùng công cụ chuyên dụng như *HashiCorp Vault* / *External Secrets* / *Sealed Secrets*.

---

## 3. Giải phẫu cấu hình (`app-config.yaml`, `app-secret.yaml` & `app-deployment.yaml`)

### 3.1. File `12-secret/app-secret.yaml`
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque                  # Loại Secret phổ biến nhất (Key-Value tự do)
stringData:                   # Dùng stringData để gõ văn bản thuần, K8s tự encode Base64 khi apply
  DB_USER: 'admin'
  DB_PASSWORD: 'my-secret-password'
```
* **`stringData` vs `data`:**
  * Dùng **`stringData`** khi viết file YAML thủ công để nhập thẳng chữ thường (`'my-secret-password'`); Kubernetes tự động chuyển sang Base64 khi lưu.
  * Dùng **`data`** nếu bạn đã tự mã hoá Base64 trước (`echo -n 'my-secret-password' | base64` $\rightarrow$ `bXktc2VjcmV0LXBhc3N3b3Jk`).

### 3.2. File `12-secret/app-deployment.yaml` (Kết hợp ConfigMap + Secret)
```yaml
          envFrom:
            - configMapRef:
                name: app-config     # Nạp NODE_ENV, DB_HOST, DB_PORT
            - secretRef:
                name: app-secret     # Nạp DB_USER, DB_PASSWORD
```
* **Cách khác (Chọn lọc 1 khóa lẻ hoặc Mount thành File):**
  * Dùng `env` $\rightarrow$ `valueFrom.secretKeyRef` để chỉ lấy riêng 1 key.
  * Dùng `volumes` $\rightarrow$ `secret.secretName: app-secret` (kèm `readOnly: true`) để gắn thành file chứng chỉ/credential trong container.

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

### Bước 1: Tạo ConfigMap và Secret
```bash
kubectl apply -f 12-secret/app-config.yaml
kubectl apply -f 12-secret/app-secret.yaml
kubectl get configmaps,secrets
```

### Bước 2: Quan sát cách K8s ẩn & mã hoá Secret
```bash
# 1. Xem bằng describe -> Giá trị bị ẩn, chỉ hiện số bytes
kubectl describe secret app-secret

# 2. Xem dạng YAML -> Thấy chuỗi Base64 đã được K8s tự chuyển đổi
kubectl get secret app-secret -o yaml

# 3. Giải mã thử chuỗi Base64 (trên Windows dùng Git Bash)
echo "bXktc2VjcmV0LXBhc3N3b3Jk" | base64 --decode
```

### Bước 3: Triển khai Deployment và kiểm tra biến môi trường
```bash
kubectl apply -f 12-secret/app-deployment.yaml
kubectl get pods -l app=backend-app

# Xem log khởi động
kubectl logs -l app=backend-app --tail=20

# Vào trong 1 Pod để kiểm tra toàn bộ biến DB_* đã được nạp đủ
kubectl exec deployment/backend-app -- env | grep DB_
```
👉 Kết quả hiện đủ cả thông tin từ ConfigMap (`DB_HOST`, `DB_PORT`) lẫn Secret (`DB_USER`, `DB_PASSWORD`).

### Bước 4: Dọn dẹp tài nguyên
```bash
kubectl delete -f 12-secret/app-deployment.yaml
kubectl delete -f 12-secret/app-secret.yaml
kubectl delete -f 12-secret/app-config.yaml
kubectl get pods,secrets,configmaps
```

---

## 5. Bảng tra cứu lệnh `kubectl` với Secret

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem danh sách Secret | `kubectl get secrets` |
| Xem chi tiết Secret (ẩn giá trị) | `kubectl describe secret <tên-secret>` |
| Xem dữ liệu Base64 của Secret | `kubectl get secret <tên-secret> -o yaml` |
| Tạo Secret nhanh từ dòng lệnh (`literal` / `file`) | `kubectl create secret generic <tên> --from-literal=KEY=VAL` |
| Tạo Secret cho chứng chỉ SSL/TLS | `kubectl create secret tls <tên> --cert=tls.crt --key=tls.key` |
| Giải mã nhanh 1 giá trị từ Secret | `kubectl get secret <tên> -o jsonpath="{.data.KEY}" \| base64 --decode` |
| Xoá Secret | `kubectl delete secret <tên-secret>` |
