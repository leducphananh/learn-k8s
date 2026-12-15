# Bài 15: Mở Mạng Ra Bên Ngoài — NodePort, LoadBalancer & Ingress

Ở bài `07-deployment`, bạn đã làm quen với `ClusterIP` — loại Service chỉ giao tiếp được **bên trong** cụm Kubernetes. Tài liệu này cung cấp kiến thức về cách đưa ứng dụng ra bên ngoài để người dùng thật có thể truy cập qua trình duyệt thông qua **NodePort**, **LoadBalancer** và **Ingress**.

---

## 1. Đặt vấn đề: Làm sao người dùng ngoài Internet gọi vào Pod?

```text
  [ Trình duyệt / Người dùng bên ngoài ]
                    │
                    ▼   (Làm sao đi vào đây?)
  ┌─────────────────┴─────────────────┐
  │  Cluster Kubernetes               │
  │   └── ClusterIP Service (Nội bộ)  │
  │        └── Pods (Web, API...)     │
  └───────────────────────────────────┘
```

`ClusterIP` chỉ có địa chỉ IP nội bộ trong cụm. Nếu bạn muốn người dùng bên ngoài truy cập được ứng dụng mà không cần chạy lệnh `kubectl port-forward` thủ công, Kubernetes cung cấp 3 cơ chế chính:
1. **`Service` loại `NodePort`**
2. **`Service` loại `LoadBalancer`**
3. **`Ingress`** (Kết hợp với `ClusterIP` + `Ingress Controller`)

---

## 2. Kiến thức cốt lõi

### 2.1. Phân biệt các loại Service: `ClusterIP` vs `NodePort` vs `LoadBalancer`

| Tiêu chí | `ClusterIP` (Mặc định) | `NodePort` | `LoadBalancer` |
| :--- | :--- | :--- | :--- |
| **Phạm vi truy cập** | Chỉ **nội bộ** trong cụm | Mở cổng trực tiếp trên **IP của mọi Node** | Cấp **IP Public / Load Balancer riêng** từ Cloud |
| **Cách truy cập** | `http://<service-name>` | `http://<Node-IP>:<NodePort>` | `http://<External-IP>` |
| **Dải cổng** | Cổng bất kỳ (80, 3000...) | Mặc định **`30000 - 32767`** | Cổng chuẩn (80, 443...) |
| **Trên OrbStack (macOS)** | Mac gọi được thẳng IP | Tự map vào `http://localhost:<NodePort>` | Tự hỗ trợ IP & DNS `*.k8s.orb.local` |
| **Trên Docker Desktop (Windows)** | Cần `kubectl port-forward` | Truy cập tại `http://localhost:<NodePort>` | Tự map `EXTERNAL-IP` sang `http://localhost` |
| **Dùng ở Production?** | Dùng cho Backend, DB nội bộ | Ít dùng trực tiếp cho user (cổng số xấu) | Dùng cho 1 dịch vụ cần IP riêng hoặc đứng trước Ingress |

### 🔍 Phân biệt 3 khái niệm cổng trong `NodePort`:
```yaml
ports:
  - port: 80          # Cổng của ClusterIP Service (nội bộ gọi vào)
    targetPort: 80    # Cổng thực tế mà Container đang lắng nghe
    nodePort: 30080   # Cổng mở trên toàn bộ các Node (từ bên ngoài gọi vào: 30000-32767)
```
* Lưu ý: Nếu bạn chọn `type: NodePort` mà không điền `nodePort`, K8s sẽ tự cấp ngẫu nhiên một số trong dải `30000 - 32767`.
* `LoadBalancer` thực chất là bản nâng cấp bao bên ngoài `NodePort`: Cloud Provider (AWS ELB, GCP LB...) sẽ tạo một bộ cân bằng tải có IP Public thật và đẩy traffic vào `NodePort` của các Node.

---

### 2.2. `Ingress` là gì? Tại sao có `LoadBalancer` rồi vẫn cần `Ingress`?

#### Nhược điểm khi dùng nhiều `LoadBalancer`
Giả sử hệ thống của bạn có 10 microservice (`web`, `api`, `auth`, `admin`, `blog`...):
* Nếu mỗi Service đều để `type: LoadBalancer`, bạn phải trả tiền thuê **10 Load Balancer và 10 IP Public** trên AWS/GCP — rất tốn kém!
* `LoadBalancer` (tầng mạng L4 - TCP/UDP) **không hiểu URL hay tên miền**: không thể tự chia `/api` đi chỗ này, `/admin` đi chỗ kia, hay gắn chứng chỉ HTTPS tập trung.

#### Giải pháp: `Ingress` (Bộ định tuyến HTTP/HTTPS tầng L7)
**Ingress** đóng vai trò như một **cổng lễ tân (Reverse Proxy)** đứng ở cửa ngõ Cluster:
* Chỉ cần **1 điểm vào duy nhất** (1 IP Public / 1 LoadBalancer).
* Tự động đọc **tên miền (Host)** và **đường dẫn (Path)** để điều hướng vào các `ClusterIP` Service bên trong.

```text
                       [ Người dùng / Internet ]
                                   │
                    ┌──────────────┴──────────────┐
                    │ http://web.k8s.orb.local    │ http://api.k8s.orb.local
                    ▼                             ▼
             ┌─────────────────────────────────────────┐
             │  Ingress Controller (NGINX / Traefik)   │  <-- Chỉ 1 cổng vào duy nhất
             └───────────┬─────────────────┬───────────┘
                         │                 │
         (Luật Ingress)  │                 │  (Luật Ingress)
                         ▼                 ▼
                [ Service: web ]   [ Service: api ]      <-- Đều là ClusterIP
                         │                 │
                         ▼                 ▼
                   [ Pod Nginx ]     [ Pod Apache ]
```

#### Điểm quan trọng nhất hay bị nhầm: `Ingress` vs `Ingress Controller`
Nhiều người mới viết file `kind: Ingress` rồi `kubectl apply` nhưng không thấy chạy được. Lý do:
* **`Ingress` (Manifest YAML):** Chỉ là **tờ giấy ghi luật định tuyến** (ví dụ: *"tên miền A vào service A"*). Nó không tự chạy được!
* **`Ingress Controller`:** Là **phần mềm thực sự chạy trong cụm** (thường là `ingress-nginx`, `traefik`, `kong`, `haproxy`...) để đọc các file `Ingress` và chuyển tiếp traffic.  
  *(Cluster mặc định thường CHƯA cài sẵn Ingress Controller — bạn phải cài đặt nó trước khi dùng Ingress).*

---

## 3. Giải phẫu cấu hình một file `Ingress` YAML

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  ingressClassName: nginx          # Chỉ định Ingress Controller nào sẽ xử lý luật này
  rules:
    - host: web.k8s.orb.local      # Định tuyến theo tên miền (Host-based routing)
      http:
        paths:
          - path: /                # Đường dẫn URL
            pathType: Prefix       # Prefix: khớp tiền tố (/ , /home, /about...) | Exact: khớp chính xác
            backend:
              service:
                name: web-service  # Tên của Service ClusterIP đích
                port:
                  number: 80       # Cổng `port` của Service đích
```

> 📌 **Mở rộng về Path-based routing (Cùng 1 tên miền, chia theo đường dẫn):**  
> Nếu bạn muốn `myapp.k8s.orb.local/` vào `web-service` và `myapp.k8s.orb.local/api` vào `api-service`:
> * Mặc định Ingress giữ nguyên `/api` khi chuyển vào Pod backend. Nếu backend chỉ lắng nghe ở `/`, cần thêm annotation `nginx.ingress.kubernetes.io/rewrite-target: /` trong `metadata.annotations` để cắt tiền tố `/api` đi.

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

Bạn hãy tạo thư mục `15-service-ingress/` (đang ở sẵn) và tự tạo các file YAML để kiểm chứng cả **Phần A (NodePort / LoadBalancer)** và **Phần B (Ingress)**.

### Phần A: Thực hành `NodePort` và `LoadBalancer`

#### Bước 1: Tạo ứng dụng mẫu (`apps.yaml`)
Tạo file `15-service-ingress/apps.yaml` chứa 2 ứng dụng nhẹ để phân biệt rõ ràng khi truy cập:
* `web` chạy `nginx:alpine` (mặc định trả về *"Welcome to nginx!"*)
* `api` chạy `httpd:alpine` (mặc định trả về *"It works!"*)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: httpd
          image: httpd:alpine
          ports:
            - containerPort: 80
```

Áp dụng lên Cluster:
```bash
kubectl apply -f 15-service-ingress/apps.yaml
kubectl get pods
```

#### Bước 2: Thử mở Service dạng `NodePort`
Tạo file `15-service-ingress/service-nodeport.yaml` để mở ứng dụng `web` ra cổng `30080`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

Apply và kiểm tra:
```bash
kubectl apply -f 15-service-ingress/service-nodeport.yaml
kubectl get svc web-nodeport
```
👉 **Truy cập thử (không cần `port-forward`):**
Mở trình duyệt hoặc chạy `curl http://localhost:30080` — bạn sẽ thấy ngay trang **Welcome to nginx!**

#### Bước 3: Thử đổi sang `LoadBalancer`
Sửa `type: NodePort` thành `type: LoadBalancer` (và xoá dòng `nodePort: 30080`), apply lại rồi chạy:
```bash
kubectl get svc web-nodeport
```
👉 Quan sát cột `EXTERNAL-IP` và thử truy cập theo cổng `80`:
* **Trên macOS (OrbStack):** Truy cập trực tiếp qua `http://localhost` hoặc tên miền/IP hiển thị ở `EXTERNAL-IP`.
* **Trên Windows (Docker Desktop):** `EXTERNAL-IP` hiển thị là `localhost` $\rightarrow$ mở trình duyệt hoặc chạy `curl.exe http://localhost`.

Sau khi thử xong Phần A, xoá Service test đi để chuẩn bị sang Phần B:
```bash
kubectl delete -f 15-service-ingress/service-nodeport.yaml
```

---

### Phần B: Thực hành `Ingress` với `ingress-nginx`

#### Bước 4: Kiểm tra và cài đặt `Ingress Controller`
Kiểm tra xem cụm đã có `IngressClass` nào chưa:
```bash
kubectl get ingressclass
```
Nếu trả về `No resources found`, hãy cài **NGINX Ingress Controller** (bộ chính thức của Kubernetes):
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```
Chờ khoảng 30–60 giây cho Pod của controller chuyển sang `Running` (`1/1`):
```bash
kubectl get pods -n ingress-nginx -w
```
Kiểm tra lại `IngressClass` và Service của Ingress Controller:
```bash
kubectl get ingressclass
kubectl get svc -n ingress-nginx
```
👉 Bạn sẽ thấy `ingress-nginx-controller` tự động nhận `type: LoadBalancer` để làm cổng vào duy nhất cho cả Cluster!

#### Bước 5: Tạo `ClusterIP` Service cho 2 ứng dụng (`services.yaml`)
Tạo file `15-service-ingress/services.yaml` để bọc 2 Deployment `web` và `api` bằng `ClusterIP` (không cần mở cổng ra ngoài từng cái nữa):
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 80
```
Apply:
```bash
kubectl apply -f 15-service-ingress/services.yaml
```

#### Bước 6: Tạo `Ingress` định tuyến theo tên miền (`ingress.yaml`)
* **Trên macOS (OrbStack):** Hỗ trợ sẵn wildcard DNS **`*.k8s.orb.local`** trỏ thẳng vào cụm Kubernetes mà không cần sửa `/etc/hosts`.
* **Trên Windows (Docker Desktop):** Không tự phân giải `*.k8s.orb.local`. Bạn có **2 cách dễ nhất**:
  1. **Đổi đuôi tên miền thành `*.localhost`** (`web.localhost` và `api.localhost` — Windows & trình duyệt Chrome/Edge tự trỏ `*.localhost` về `127.0.0.1` mà không cần sửa file hệ thống!).
  2. Hoặc giữ nguyên `*.k8s.orb.local` và test bằng header `Host` (`curl.exe -H "Host: web.k8s.orb.local" http://localhost`) hoặc thêm `127.0.0.1 web.k8s.orb.local api.k8s.orb.local` vào `C:\Windows\System32\drivers\etc\hosts` (mở Notepad bằng quyền Administrator).

Tạo file `15-service-ingress/ingress.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: web.k8s.orb.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
    - host: api.k8s.orb.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 80
```

Apply và kiểm tra:
```bash
kubectl apply -f 15-service-ingress/ingress.yaml
kubectl get ingress
kubectl describe ingress my-app-ingress
```

#### Bước 7: Kiểm chứng kết quả trên trình duyệt / Terminal
* **Trên macOS (OrbStack):**
  ```bash
  curl http://web.k8s.orb.local
  # Kết quả: Welcome to nginx!

  curl http://api.k8s.orb.local
  # Kết quả: <html><body><h1>It works!</h1></body></html>
  ```
* **Trên Windows (Docker Desktop):**
  Nếu bạn dùng `web.localhost` / `api.localhost`, mở thẳng trên trình duyệt hoặc chạy trong Git Bash / PowerShell (`curl.exe` thay vì `curl` vì trong PowerShell `curl` là alias của `Invoke-WebRequest`):
  ```bash
  curl.exe http://web.localhost
  curl.exe http://api.localhost
  # Hoặc nếu giữ tên *.k8s.orb.local mà chưa sửa file hosts:
  curl.exe -H "Host: web.k8s.orb.local" http://localhost
  curl.exe -H "Host: api.k8s.orb.local" http://localhost
  ```
👉 Chỉ dùng 1 LoadBalancer của Ingress Controller, bạn đã điều phối được nhiều tên miền về đúng các dịch vụ `ClusterIP` tương ứng bên trong!

#### Bước 8: Dọn dẹp tài nguyên sau khi học xong
```bash
kubectl delete -f 15-service-ingress/ingress.yaml
kubectl delete -f 15-service-ingress/services.yaml
kubectl delete -f 15-service-ingress/apps.yaml
```
*(Tuỳ chọn: Nếu muốn gỡ luôn NGINX Ingress Controller để cluster trống hoàn toàn)*:
```bash
kubectl delete -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

Xác nhận cluster sạch sẽ:
```bash
kubectl get all
kubectl get ingress
```

---

## 5. Bảng tra cứu lệnh `kubectl` với Service nâng cao & Ingress

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem các Ingress Controller đã cài | `kubectl get ingressclass` |
| Xem danh sách Ingress & tên miền cấu hình | `kubectl get ingress` (viết tắt: `kubectl get ing`) |
| Xem chi tiết luật định tuyến & backend của Ingress | `kubectl describe ingress <tên-ingress>` |
| Xem log của NGINX Ingress Controller để debug 404/502 | `kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller` |
| Tạo nhanh Service NodePort không cần YAML | `kubectl expose deployment <tên> --type=NodePort --port=80` |
