# Bài 07: Deployment & Service (ClusterIP)

Ở bài trước (`06-pod`), bạn đã biết Pod đơn lẻ **không có khả năng tự phục hồi** khi bị chết và IP của Pod luôn thay đổi. Tài liệu này giải thích kiến trúc của **Deployment** (quản lý bản sao, tự phục hồi, cập nhật không gián đoạn) và **Service (`ClusterIP`)** (cố định địa chỉ truy cập & cân bằng tải), kèm bài học thực tế về gỡ lỗi lệch Selector.

---

## 1. Đặt vấn đề: Tại sao không chạy Pod đơn lẻ?

1. **Pod không tự chữa lành (Self-healing):** Nếu một Pod bị xoá hoặc crash, không có gì tạo lại nó.
2. **Không mở rộng và cập nhật an toàn được:** Khi muốn tăng từ 1 lên 3 bản sao hoặc nâng cấp version image mới mà không làm gián đoạn người dùng, Pod đơn lẻ không làm được.
3. **IP của Pod luôn thay đổi:** Khi Pod mới mọc lại, nó mang địa chỉ IP ngẫu nhiên khác hoàn toàn IP cũ — các dịch vụ khác không thể gọi thẳng vào IP của Pod.

👉 **Giải pháp của Kubernetes:**
* Dùng **`Deployment`** để duy trì số lượng Pod, tự phục hồi và cập nhật Rolling Update.
* Dùng **`Service` (`ClusterIP`)** để bọc phía trước nhóm Pod, cung cấp 1 IP ảo cố định + DNS nội bộ + cân bằng tải tự động.

---

## 2. Kiến thức cốt lõi

### 2.1. Mô hình phân tầng đầy đủ: `Service` $\rightarrow$ `Endpoints` $\rightarrow$ `Pod` $\leftarrow$ `ReplicaSet` $\leftarrow$ `Deployment`

```text
  [ Client / Pod khác ]                              [ Deployment: nginx-deployment ]
            │                                                        │ (tự tạo & quản lý)
            ▼                                                        ▼
  [ Service: nginx-service ]  (ClusterIP cố định)    [ ReplicaSet: nginx-deployment-xxxx ]
            │                                                        │ (duy trì đúng 3 Pod)
       Selector:                                             ┌───────┼───────┐
       app=nginx                                             ▼       ▼       ▼
            │                                             [Pod 1] [Pod 2] [Pod 3]
            ▼                                                ▲       ▲       ▲
  [ Endpoints / EndpointSlice ] ─────────────────────────────┴───────┴───────┘
  (K8s tự động gom IP của các Pod mang nhãn app=nginx để cân bằng tải)
```

* **Deployment $\rightarrow$ ReplicaSet $\rightarrow$ Pod:** Người dùng chỉ làm việc với Deployment; Deployment tự tạo `ReplicaSet` ở tầng dưới để duy trì đúng số lượng Pod (`replicas`).
* **Tính năng nổi bật của Deployment:**
  * **Self-healing:** Xoá thử 1 Pod $\rightarrow$ Lập tức sinh Pod mới thay thế.
  * **Rolling Update & Rollback:** Cập nhật image mới lần lượt từng Pod (Zero-downtime) và hoàn tác về bản cũ chỉ với 1 lệnh.
  * **Scaling:** Tăng giảm số lượng Pod nhanh chóng.
* **Service (`ClusterIP`) & Endpoints:**
  * Service tìm tất cả Pod có nhãn khớp với `selector` rồi tự động đưa IP:Port của chúng vào danh sách **`Endpoints` / `EndpointSlice`** để phân phối tải ngẫu nhiên.
  * Cung cấp tên miền DNS nội bộ ổn định (ví dụ: `http://nginx-service`).

---

## 3. Giải phẫu cấu hình `deployment.yaml` & `service.yaml`

### 3.1. File `deployment.yaml`
```yaml
apiVersion: apps/v1          # Nhóm API quản lý bộ điều khiển ứng dụng
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3                # Duy trì đúng 3 bản sao Pod chạy đồng thời

  selector:                  # Bộ chọn để Deployment tìm và quản lý Pod con
    matchLabels:
      app: nginx             # ⚠️ BẮT BUỘC KHỚP VỚI template.metadata.labels

  template:                  # Khuôn mẫu tạo mới các Pod
    metadata:
      labels:
        app: nginx           # Nhãn gắn lên mỗi Pod được sinh ra
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
```

### 3.2. File `service.yaml`
```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service        # Tên DNS nội bộ trong namespace

spec:
  type: ClusterIP            # Chỉ truy cập nội bộ trong cụm

  selector:
    app: nginx               # ⚠️ PHẢI KHỚP với nhãn của Pod do Deployment sinh ra

  ports:
    - protocol: TCP
      port: 80               # Cổng mở trên Service (ClusterIP:80)
      targetPort: 80         # Cổng thực tế bên trong container Pod (containerPort)
```

> ⚠️ **Cầu nối sống còn (Labels & Selector):**  
> `Deployment` (ở `spec.selector.matchLabels`) và `Service` (ở `spec.selector`) đều kết nối với `Pod` thông qua **nhãn `app: nginx`**. Nếu một trong hai bị lệch nhãn, Deployment báo lỗi hoặc Service sẽ bị "mồ côi" (`Endpoints: <none>`).

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

### Bước 1: Triển khai `Deployment` và `Service`
```bash
kubectl apply -f 07-deployment/deployment.yaml
kubectl apply -f 07-deployment/service.yaml

kubectl get deployments,rs,pods -l app=nginx
kubectl get svc,endpointslices -l kubernetes.io/service-name=nginx-service
```

### Bước 2: Thử nghiệm Tự phục hồi (Self-Healing) & Scale
```bash
# 1. Xoá thử 1 Pod bất kỳ trong 3 Pod -> K8s lập tức sinh Pod mới giữ đủ 3
kubectl delete pod <tên-1-pod>
kubectl get pods -l app=nginx

# 2. Thử Scale lên 5 Pod rồi giảm lại về 3 Pod
kubectl scale deployment nginx-deployment --replicas=5
kubectl scale deployment nginx-deployment --replicas=3
```

### Bước 3: Thử nghiệm Rolling Update & Rollback
```bash
# Nâng cấp image lên bản mới và xem tiến độ
kubectl set image deployment/nginx-deployment nginx=nginx:1.25-alpine
kubectl rollout status deployment/nginx-deployment

# Xem lịch sử sửa đổi và hoàn tác (Rollback) về bản trước
kubectl rollout history deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment
```

### Bước 4: Case Study thực tế — Gỡ lỗi Lệch Selector (`Selector Mismatch`)
1. Thử sửa `selector` trong `07-deployment/service.yaml` từ `app: nginx` sang `app: backend` rồi chạy `kubectl apply -f 07-deployment/service.yaml`.
2. Kiểm tra ngay hậu quả:
   ```bash
   kubectl get endpoints nginx-service        # Hiển thị <none>
   kubectl describe service nginx-service     # Selector: app=backend | Endpoints: <none>
   kubectl get pods -l app=backend            # No resources found
   # Test gọi thử (trên OrbStack dùng curl http://<ClusterIP>; trên Windows dùng port-forward svc/nginx-service 8080:80 rồi gọi http://localhost:8080)
   curl --connect-timeout 3 http://<ClusterIP> # Timeout / Connection refused
   ```
3. **Thử gán nhãn trực tiếp trên 1 Pod** để thấy K8s nối lại tức thì:
   ```bash
   kubectl label pod <tên-1-pod> app=backend --overwrite
   kubectl get endpoints nginx-service        # Lập tức hiện ra IP của Pod đó!
   ```
4. Sửa lại `app: nginx` trong `service.yaml` và `kubectl apply -f 07-deployment/service.yaml` để cả 3 Pod cùng quay lại danh sách Endpoints.

### Bước 5: Truy cập thử & Dọn dẹp tài nguyên
```bash
# Dùng port-forward (chạy được trên cả Windows Docker Desktop & macOS OrbStack):
kubectl port-forward svc/nginx-service 8080:80
# (Mẹo macOS OrbStack: Có thể gọi thẳng `curl http://<ClusterIP>` không cần port-forward)

# Dọn dẹp sau khi học xong
kubectl delete -f 07-deployment/service.yaml
kubectl delete -f 07-deployment/deployment.yaml
kubectl get deployments,svc,pods
```

---

## 5. Bảng tra cứu lệnh `kubectl` với Deployment & Service

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem Deployment, ReplicaSet, Pod | `kubectl get deployments,rs,pods` |
| Xem chi tiết Deployment & bảng Events | `kubectl describe deployment <tên-deployment>` |
| Scale số lượng Pod | `kubectl scale deployment <tên> --replicas=5` |
| Cập nhật image / Xem tiến độ / Rollback | `kubectl set image` / `kubectl rollout status` / `kubectl rollout undo` |
| Xem Service và ClusterIP | `kubectl get svc` |
| Kiểm tra Pod nào đang được nối vào Service | `kubectl get endpoints <tên-svc>` / `kubectl get endpointslices` |
| Xem nhãn thực tế đang gắn trên các Pod | `kubectl get pods --show-labels` |
| Forward cổng từ Service ra máy thật | `kubectl port-forward svc/<tên-svc> 8080:80` |
