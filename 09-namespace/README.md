# Bài 09: Namespace — Phân Chia Vùng Làm Việc Logic Trong Cluster

Tài liệu này giải thích khái niệm **Namespace**, sự khác biệt giữa **Namespace** và **Node**, quy tắc ánh xạ tên (Name Mapping) trong Deployment/Service, phân biệt 3 vị trí khai báo `labels`, và hướng dẫn thực hành tách môi trường `dev` / `staging`.

---

## 1. Đặt vấn đề: Tại sao cần Namespace?

Nếu cả công ty hoặc nhiều môi trường (`dev`, `staging`, `prod`) đều đặt hết tài nguyên vào một chỗ (`default`):
1. **Đụng độ tên (Name Collision):** Không thể có hai Service cùng tên `web` hoặc `postgres` nằm chung một nơi.
2. **Nguy hiểm khi thao tác:** Gõ nhầm lệnh `kubectl delete` rất dễ xoá nhầm tài nguyên của môi trường `prod` trong lúc đang test `dev`.
3. **Không tách biệt quyền và hạn mức:** Khó giới hạn RAM/CPU riêng cho từng nhóm hoặc phân quyền ai được chạm vào môi trường nào.

👉 **Namespace** hoạt động như các **"vách ngăn logic" (Virtual Clusters)** chia nhỏ một Cluster Kubernetes thành nhiều vùng làm việc độc lập.

---

## 2. Kiến thức cốt lõi

```text
Cluster (Toàn bộ cụm Kubernetes)
 ├── Node 1 (Máy chủ vật lý A)          ──▶  Tài nguyên cấp Cluster (không thuộc Namespace)
 │    ├── Pod [namespace: dev]
 │    └── Pod [namespace: prod]
 │
 └── Namespaces (Phân chia logic)
      ├── default       (Nơi chứa mặc định nếu không khai báo namespace)
      ├── dev           (Môi trường phát triển - có Deployment `web`, Service `web`)
      ├── staging       (Môi trường kiểm thử)
      └── kube-system   (Chứa các thành phần lõi K8s: coredns, local-path...)
```

### Những nguyên tắc cực kỳ quan trọng:
1. **Namespace ≠ Node:** Namespace là phân chia về **logic/quản lý**, còn Node là máy chủ **vật lý**. Pod ở `dev` và Pod ở `prod` hoàn toàn có thể chạy chung trên cùng 1 Node.
2. **Tài nguyên `Namespaced` vs `Cluster-scoped`:**
   * **Thuộc Namespace:** `Pod`, `Deployment`, `Service`, `ConfigMap`, `Secret`, `PVC`.
   * **Cấp toàn Cluster (không thuộc Namespace nào):** `Node`, `PersistentVolume (PV)`, `StorageClass`, và chính `Namespace`.
3. **Trùng tên khác loại & khác Namespace:**
   * Trong cùng namespace `dev`, một `Deployment` và một `Service` được phép cùng tên `web` vì chúng khác `kind`.
   * Hai `Deployment` cùng tên `web` được phép tồn tại song song nếu một cái ở `dev` và một cái ở `staging`.

---

## 3. Giải phẫu cấu hình & Quy tắc đặt tên (`deployment.yaml` & `service.yaml`)

### 3.1. Phân biệt 3 vị trí khai báo `labels` trong `09-namespace/deployment.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web
  namespace: dev           # Chỉ định Deployment nằm trong namespace `dev`
  labels:                  # [VỊ TRÍ 1] Nhãn của chính Deployment (KHÔNG bắt buộc khớp [2]/[3])
    app: nginx
    env: dev

spec:
  replicas: 2

  selector:
    matchLabels:           # [VỊ TRÍ 2] Bộ lọc tìm Pod con (BẮT BUỘC khớp [3])
      app: nginx
      env: dev

  template:
    metadata:
      labels:              # [VỊ TRÍ 3] Nhãn dán lên các Pod con được sinh ra
        app: nginx
        env: dev

    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
```

* **Vị trí `[2]` và `[3]`:** Bắt buộc phải khớp nhau 100% để Deployment nhận ra Pod con (và `service.yaml` cũng dùng đúng cặp nhãn `app: nginx, env: dev` ở `selector` để nối tới các Pod này).
* **Vị trí `[1]`:** Là nhãn dán lên "người mẹ" Deployment để tiện lọc (`kubectl get deployment -n dev -l env=dev`). Việc viết giống `[2]/[3]` chỉ là thói quen đồng bộ.

### 3.2. Quy tắc Kubernetes tự map tên (Name Mapping)
| Đối tượng | Quy tắc đặt tên | Ví dụ thực tế |
| :--- | :--- | :--- |
| **Deployment** | Lấy từ `metadata.name` | `web` |
| **ReplicaSet** | `<Tên-Deployment>-<Mã-hash-template>` | `web-5499c6768` |
| **Pod** | `<Tên-ReplicaSet>-<Chuỗi-ngẫu-nhiên>` | `web-5499c6768-lrscz` |
| **Container** | Lấy từ `spec.template.spec.containers[0].name` | `nginx` |

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

### Bước 1: Tạo 2 Namespace `dev` và `staging`
```bash
kubectl create namespace dev
kubectl create namespace staging
kubectl get ns
```

### Bước 2: Triển khai ứng dụng vào Namespace `dev`
```bash
kubectl apply -f 09-namespace/deployment.yaml
kubectl apply -f 09-namespace/service.yaml
```
Kiểm tra tài nguyên trong `dev` (chú ý phải có cờ `-n dev`, nếu không K8s sẽ tìm ở `default`):
```bash
kubectl get all -n dev
kubectl get pods -n dev --show-labels
kubectl get endpointslices -n dev -l kubernetes.io/service-name=web
```

### Bước 3: Thử tương tác với Pod trong một Namespace cụ thể (ví dụ `staging`)
```bash
# Tạo nhanh 1 Pod thử nghiệm trong namespace staging
kubectl run my-nginx --image=nginx:alpine -n staging
kubectl get pods -n staging

# Truy cập terminal vào Pod trong namespace staging
kubectl exec -it my-nginx -n staging -- sh
```

### Bước 4: Mẹo đổi Namespace mặc định cho Terminal (đỡ gõ `-n ...` lặp lại)
```bash
# Chuyển context mặc định sang staging
kubectl config set-context --current --namespace=staging
kubectl get pods     # Lúc này tự hiểu là lấy pod trong staging

# Chuyển lại về default khi xong việc
kubectl config set-context --current --namespace=default
```

### Bước 5: Dọn dẹp tài nguyên
```bash
kubectl delete -f 09-namespace/service.yaml
kubectl delete -f 09-namespace/deployment.yaml

# Xoá namespace sẽ tự động xoá sạch MỌI tài nguyên còn bên trong (như Pod my-nginx ở staging)
kubectl delete namespace dev staging
kubectl get ns
```

---

## 5. Bảng tra cứu lệnh `kubectl` với Namespace

| Mục đích | Câu lệnh |
| :--- | :--- |
| Liệt kê tất cả các Namespace | `kubectl get ns` (hoặc `kubectl get namespaces`) |
| Tạo / Xoá Namespace | `kubectl create ns <tên>` / `kubectl delete ns <tên>` |
| Xem tài nguyên trong 1 Namespace cụ thể | `kubectl get all -n <tên-ns>` |
| Xem Pod trên **tất cả** các Namespace cùng lúc | `kubectl get pods -A` |
| Xem chi tiết / Log / Exec vào Pod trong Namespace | `kubectl describe\|logs\|exec ... -n <tên-ns>` |
| Đổi Namespace mặc định cho terminal hiện tại | `kubectl config set-context --current --namespace=<tên-ns>` |
| Kiểm tra loại tài nguyên nào thuộc Namespace / Cluster | `kubectl api-resources --namespaced=true\|false` |
