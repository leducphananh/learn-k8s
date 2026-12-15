# Bài 18: Tự Động Co Giãn (HPA) & Đóng Gói Với Helm

Trong các bài trước, bạn đã làm chủ cách triển khai, cấu hình, lưu trữ và giám sát ứng dụng trên Kubernetes. Tài liệu này giới thiệu 2 mảnh ghép quan trọng giúp hệ thống vận hành linh hoạt ở quy mô lớn: **HPA (HorizontalPodAutoscaler)** để tự động tăng/giảm số lượng Pod theo tải thực tế, và **Helm** để đóng gói, tái sử dụng toàn bộ YAML cho nhiều môi trường.

---

## 1. Đặt vấn đề: Tại sao cần HPA và Helm?

1. **Vấn đề về tải biến động (HPA):**
   * Lúc 3 giờ sáng chỉ có vài người truy cập (1 Pod chạy là đủ tiết kiệm), nhưng đến 8 giờ tối lượng truy cập tăng vọt gấp 20 lần. Bạn không thể thức canh để gõ tay lệnh `kubectl scale` mỗi khi có đợt cao điểm!
   * 👉 Cần **`HPA`** để Kubernetes tự động đo CPU/RAM thực tế và tăng/giảm số Pod.
2. **Vấn đề về quản lý hàng chục file YAML (Helm):**
   * Một dịch vụ thực tế thường gồm 5–6 file (`Deployment`, `Service`, `Ingress`, `ConfigMap`, `Secret`, `HPA`). Nếu có 3 môi trường (`dev`, `staging`, `prod`), bạn phải copy-paste thành 15–18 file khác nhau và rất dễ sửa sót!
   * 👉 Cần **`Helm`** — trình quản lý gói cho Kubernetes (tương tự `npm` của Node.js, `pip` của Python, hay `brew` của macOS).

---

## 2. Kiến thức cốt lõi

### 2.1. `HPA` (HorizontalPodAutoscaler)

* **Horizontal Scaling (Mở rộng ngang):** Tăng/giảm **số lượng Pod** (1 Pod $\leftrightarrow$ 5 Pod). Đây là cơ chế của **HPA**.
* *(Phân biệt với **Vertical Scaling — VPA**: giữ nguyên 1 Pod nhưng nâng cấu hình RAM/CPU cho chính Pod đó).*

#### Cơ chế hoạt động của HPA:
```text
  [ Pods đang chạy ]
          │  (Mỗi 15 giây báo cáo mức dùng CPU/RAM)
          ▼
  [ Metrics Server ]  <── BẮT BUỘC phải cài trong Cluster
          │
          ▼  (HPA Controller đọc chỉ số & so với `requests`)
  [ HPA Controller ]  ──▶  Nếu vượt ngưỡng ──▶ Tự chỉnh `replicas` của Deployment
```

#### ⚠️ 2 điều kiện bắt buộc để HPA hoạt động:
1. Cluster phải cài đặt **`Metrics Server`** (nếu chưa cài, HPA sẽ báo `<unknown>` và không thể scale).
2. Container trong Deployment **bắt buộc phải khai báo `resources.requests`** (ví dụ `cpu: 50m`), vì HPA tính toán phần trăm dựa trên `requests`:
   * Công thức ước lượng của K8s:
     $$\text{Số Pod mong muốn} = \left\lceil \text{Số Pod hiện tại} \times \frac{\text{CPU thực tế}}{\text{Ngưỡng CPU mục tiêu}} \right\rceil$$
   * Ví dụ: Pod có `requests.cpu: 50m`, HPA đặt mục tiêu `50%` (tức `25m`). Nếu tải thực tế lên `100m` (tức `200%` của `requests`), HPA sẽ tăng từ 1 Pod lên tối đa `4` Pod để chia tải.

---

### 2.2. `Helm` (Package Manager cho Kubernetes)

Thay vì viết lặp lại các file YAML cứng nhắc, Helm tách **khuôn mẫu (Template)** ra khỏi **giá trị cấu hình (Values)**:

```text
  [ Helm Chart ]
   ├── templates/deployment.yaml  (Chứa biến: {{ .Values.replicaCount }})
   ├── values.yaml                (Giá trị mặc định: replicaCount: 1)
   └── values-prod.yaml           (Ghi đè cho prod: replicaCount: 5)
            │
            ▼  (helm install / helm upgrade)
  [ Kubernetes Cluster ]  ──▶  Tạo ra một "Release" (có lịch sử Revision để Rollback)
```

#### 3 khái niệm cốt lõi trong Helm:
1. **`Chart`:** Một thư mục chứa bộ khuôn mẫu YAML hoàn chỉnh để chạy ứng dụng (gồm `Chart.yaml`, `values.yaml`, và thư mục `templates/`).
2. **`Values`:** File chứa các biến thay đổi theo từng môi trường (số lượng Pod, tag image, tên miền Ingress...). Bạn giữ nguyên `templates/`, chỉ cần truyền file `values-dev.yaml` hoặc `values-prod.yaml` khác nhau.
3. **`Release`:** Một bản triển khai thực tế của Chart đang chạy trên Cluster (ví dụ cài Chart `my-web` thành release tên `web-dev` và `web-prod` trên cùng cụm). Mỗi lần `helm upgrade` sẽ sinh ra một `Revision` mới giúp `helm rollback` chỉ với 1 lệnh.

---

## 3. Giải phẫu cấu hình

### 3.1. Cấu hình `HPA` (`autoscaling/v2`)
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: cpu-demo-hpa
spec:
  scaleTargetRef:               # Trỏ tới Deployment cần tự động co giãn
    apiVersion: apps/v1
    kind: Deployment
    name: cpu-demo
  minReplicas: 1                # Số Pod tối thiểu khi rảnh
  maxReplicas: 4                # Số Pod tối đa khi quá tải (tránh tốn hết tài nguyên cụm)
  metrics:
    - type: Resource
      resource:
        name: cpu               # Theo dõi CPU (cũng có thể theo dõi `memory`)
        target:
          type: Utilization
          averageUtilization: 50 # Mục tiêu giữ CPU trung bình <= 50% của `requests.cpu`
```

### 3.2. Cấu trúc một thư mục `Helm Chart` chuẩn (khi chạy `helm create my-web`)
```text
my-web/
├── Chart.yaml          # Thông tin của Chart (tên, version, mô tả)
├── values.yaml         # Giá trị mặc định cho toàn bộ các biến
└── templates/          # Chứa các file YAML dùng cú pháp Go Template
    ├── deployment.yaml # Dùng {{ .Values.image.repository }}, {{ .Values.replicaCount }}...
    ├── service.yaml
    ├── hpa.yaml
    └── ingress.yaml
```

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

### Phần A: Thực hành `HPA` (Tự động scale khi tăng tải CPU)

#### Bước 1: Cài đặt `Metrics Server` lên Cluster
Mặc định cụm OrbStack và Docker Desktop đều chưa cài sẵn Metrics Server. Trên cụm local có chứng chỉ tự ký, ta cần thêm cờ `--kubelet-insecure-tls`:

```bash
# 1. Cài Metrics Server bản chính thức
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 2. Thêm cờ --kubelet-insecure-tls để Metrics Server đọc được số liệu từ Node local
kubectl patch deployment metrics-server -n kube-system --type='json' -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/containers/0/args/-",
    "value": "--kubelet-insecure-tls"
  }
]'
```

Chờ khoảng 30 giây cho Pod `metrics-server` lên `1/1 Running`, rồi kiểm tra:
```bash
kubectl top node
kubectl top pods -A
```
👉 Khi thấy hiện ra cột `CPU(cores)` và `MEMORY(bytes)` (không còn báo `Metrics API not available`) là thành công!

#### Bước 2: Tạo file `18-autoscaling-helm/hpa-demo.yaml`
Tạo Deployment chạy `nginx:alpine` (đặt `requests.cpu: 50m`) kèm `HPA` (`minReplicas: 1`, `maxReplicas: 4`, ngưỡng `50%`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cpu-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cpu-demo
  template:
    metadata:
      labels:
        app: cpu-demo
    spec:
      containers:
        - name: web
          image: nginx:alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"
            limits:
              cpu: "200m"
              memory: "64Mi"
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: cpu-demo-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: cpu-demo
  minReplicas: 1
  maxReplicas: 4
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

Apply và chờ khoảng 30 giây để HPA đọc được chỉ số ban đầu:
```bash
kubectl apply -f 18-autoscaling-helm/hpa-demo.yaml
kubectl get hpa -w
```
👉 Cột `TARGETS` sẽ chuyển từ `<unknown>/50%` sang `0%/50%` (hoặc `1%/50%`). Nhấn `Ctrl + C`.

#### Bước 3: Bơm tải CPU giả lập để xem HPA tự động nhân bản Pod
Mở **2 cửa sổ terminal**:
* **Terminal 1:** Theo dõi chỉ số CPU và số `REPLICAS` của HPA theo thời gian thực (lưu ý `-w` chỉ dùng được cho 1 loại tài nguyên mỗi lần):
  ```bash
  kubectl get hpa -w
  # (Hoặc mở thêm tab xem riêng danh sách Pod mới mọc ra: kubectl get pods -l app=cpu-demo -w)
  ```
* **Terminal 2:** Chạy lệnh đốt 1 core CPU trong 60 giây bên trong Pod `cpu-demo`:
  ```bash
  kubectl exec deployment/cpu-demo -- sh -c "timeout 60 yes > /dev/null"
  ```
👉 **Quan sát tại Terminal 1:**
* Sau khoảng 15–30 giây, `TARGETS` vọt lên vượt `50%` (lên mức ~`300%–400%` vì container dùng tới `limits.cpu: 200m` so với `requests: 50m`).
* Cột `REPLICAS` tự động nhảy từ `1` lên **`4`** (`maxReplicas`), và bạn thấy 3 Pod mới lập tức được tạo ra!
* Sau khi lệnh `timeout 60` hết giờ, CPU tụt về `0%`. *(Lưu ý: HPA có cơ chế chờ ổn định `stabilizationWindowSeconds` mặc định là **5 phút** trước khi scale down về `1`, nhằm tránh bật/tắt liên tục khi tải chập chờn).*

Dọn dẹp Phần A:
```bash
kubectl delete -f 18-autoscaling-helm/hpa-demo.yaml
```

---

### Phần B: Thực hành `Helm` (Tạo, Cài đặt, Nâng cấp & Rollback Chart)

#### Bước 4: Cài đặt công cụ `helm` CLI
* **Trên macOS:**
  ```bash
  brew install helm
  helm version
  ```
* **Trên Windows (PowerShell / CMD):**
  ```powershell
  winget install Helm.Helm
  # Mở lại terminal (hoặc Git Bash) rồi kiểm tra:
  helm version
  ```
  *(Mẹo: Trên Windows, bạn nên dùng **Git Bash** đi kèm khi cài Git để chạy các bước bên dưới giống hệt macOS).*

#### Bước 5: Tự tạo một Helm Chart mới và xem kết quả sinh YAML
Chuyển vào thư mục bài học và tạo một Chart mẫu tên `my-web`:
```bash
cd 18-autoscaling-helm
helm create my-web
```
Thử render trước xem Helm sẽ biến `templates/` + `values.yaml` thành file YAML thật như thế nào mà chưa cài lên cụm:
```bash
helm template demo-release ./my-web
```

#### Bước 6: Cài đặt Chart lên Cluster, nâng cấp cấu hình và Rollback
```bash
# 1. Cài Chart thành một Release tên `my-app` (mặc định replicaCount=1)
helm install my-app ./my-web
kubectl get deployments,pods,svc

# 2. Nâng cấp Release tăng số Pod lên 3 bằng cờ --set (không cần sửa file YAML!)
helm upgrade my-app ./my-web --set replicaCount=3
kubectl get pods

# 3. Xem lịch sử các lần triển khai (Revisions)
helm history my-app

# 4. Hoàn tác (Rollback) về Revision 1 (lúc chỉ có 1 Pod)
helm rollback my-app 1
kubectl get pods
```

> 💡 **Cài đặt Chart có sẵn từ cộng đồng (Thực tế hay dùng):**  
> Ngoài tự viết Chart, bạn có thể cài phần mềm phức tạp (như Redis, PostgreSQL, Prometheus) chỉ bằng 2 lệnh:
> ```bash
> helm repo add bitnami https://charts.bitnami.com/bitnami
> helm repo update
> # Ví dụ tìm kiếm chart: helm search repo bitnami/nginx
> ```

#### Bước 7: Dọn dẹp tài nguyên sau khi học xong
```bash
# Gỡ Release Helm khỏi Cluster (tự xoá sạch Deployment, Service, Pod của my-app)
helm uninstall my-app
helm list

# (Tuỳ chọn) Nếu muốn gỡ luôn Metrics Server để cluster tối giản như ban đầu:
# kubectl delete -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

kubectl get all
```

---

## 5. Bảng tra cứu lệnh `HPA` & `Helm`

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem thông số CPU/RAM thực tế của Node / Pod | `kubectl top nodes` / `kubectl top pods` |
| Xem trạng thái HPA hiện tại | `kubectl get hpa` |
| Xem chi tiết lý do HPA scale hoặc báo `<unknown>` | `kubectl describe hpa <tên-hpa>` |
| Tạo khung sườn Helm Chart mới | `helm create <tên-chart>` |
| Kiểm tra YAML đầu ra mà chưa deploy | `helm template <release> ./<chart>` |
| Cài đặt / Nâng cấp (hoặc tự cài nếu chưa có) | `helm install` / `helm upgrade --install <release> ./<chart>` |
| Nâng cấp truyền file values riêng cho môi trường | `helm upgrade <release> ./<chart> -f values-prod.yaml` |
| Liệt kê các Release đang chạy / Xem lịch sử | `helm list` / `helm history <release>` |
| Quay lại phiên bản cũ / Gỡ bỏ Release | `helm rollback <release> <revision>` / `helm uninstall <release>` |
