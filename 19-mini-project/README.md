# Bài 19: Mini-Project Tổng Hợp — Triển Khai Hệ Thống 3 Tầng Hoàn Chỉnh

Ở bài `04-compose`, bạn đã chạy một ứng dụng Backend + PostgreSQL bằng Docker Compose trên 1 máy. Tài liệu này hướng dẫn bạn xâu chuỗi **toàn bộ kiến thức từ Bài 06 đến Bài 18** (`Namespace`, `ConfigMap`, `Secret`, `StatefulSet`, `PVC`, `Deployment`, `initContainers`, `Probes`, `Resources`, `ClusterIP Service` và `Ingress`) để triển khai một **hệ thống 3 tầng hoàn chỉnh (Frontend + Backend + Database)** lên Kubernetes.

---

## 1. Đặt vấn đề: Từ Docker Compose lên Kubernetes thực chiến

Khi đưa ứng dụng đa container lên Kubernetes, bạn không thể dùng `depends_on` của Docker Compose hay file `.env` thô trên máy nữa, mà phải giải quyết đồng bộ 5 bài toán:
1. **Cô lập môi trường:** Gom toàn bộ hệ thống vào một `Namespace` riêng (`mini-app`).
2. **Bảo mật & Cấu hình:** Tách cấu hình thường sang `ConfigMap`, mật khẩu DB sang `Secret`.
3. **Database bền vững:** Chạy PostgreSQL bằng `StatefulSet` + `Headless Service` + `PVC` riêng.
4. **Thứ tự khởi động & Tự chữa lành:** Backend cần chờ Database mở cổng xong mới kết nối (`initContainers`), kèm `Probes` và `Resources`.
5. **Một cổng vào duy nhất:** Dùng `Ingress` + Nginx Reverse Proxy để điều phối cả Frontend (`/`) lẫn Backend API (`/api/*`) qua tên miền `http://app.k8s.orb.local`.

---

## 2. Kiến thức cốt lõi & Kiến trúc hệ thống

```text
                        [ Trình duyệt: http://app.k8s.orb.local ]
                                            │
                                            ▼
                             [ Ingress: app-ingress (NGINX) ]
                                            │
                                            ▼
                         [ Service: frontend-service (ClusterIP :80) ]
                                            │
                                            ▼
                        [ Deployment: frontend (Nginx + ConfigMap) ]
                            ├── /       ──▶ Trả về trang HTML giao diện
                            └── /api/*  ──▶ Proxy sang backend-service:3000
                                            │
                                            ▼
                          [ Service: backend-service (ClusterIP :3000) ]
                                            │
                                            ▼
                [ Deployment: backend (2 Pods | Probes + Resources + initContainer) ]
                   ├── ConfigMap: backend-config (APP_ENV, DB_HOST, DB_PORT...)
                   └── Secret:    db-secret      (POSTGRES_USER, POSTGRES_PASSWORD)
                                            │
                                            ▼
                       [ Service: postgres-headless (clusterIP: None :5432) ]
                                            │
                                            ▼
                        [ StatefulSet: postgres-0 ] ──▶ [ PVC: pgdata-postgres-0 ]
```

### 2 kỹ thuật thực chiến mới được kết hợp trong bài này:
1. **`initContainers` (Thay thế `depends_on` của Docker Compose):**
   * Là một hoặc nhiều container đặc biệt **chạy trước và phải hoàn thành (`exit 0`)** thì container chính của Pod mới được phép khởi động.
   * Trong bài này, `backend` có `initContainer` chạy `pg_isready` để **chờ đến khi `postgres-0` sẵn sàng nhận kết nối** rồi mới bật app Node.js (tránh lỗi crash lúc mới deploy cùng lúc).
2. **Dùng Docker Image vừa build trên máy cá nhân (`imagePullPolicy: IfNotPresent`):**
   * Trên cả **OrbStack (macOS)** lẫn **Docker Desktop (Windows)**, Docker Engine và Kubernetes dùng chung bộ nhớ image. Khi bạn `docker build -t k8s-backend:1.0 ...`, K8s có thể chạy thẳng image đó mà **không cần push lên Docker Hub** — miễn là bạn đặt tag cụ thể khác `:latest` (như `:1.0`) và đặt `imagePullPolicy: IfNotPresent`.

---

## 3. Giải phẫu cấu hình hệ thống (`4 file manifest`)

Để dễ quản lý và đọc hiểu, hệ thống trong `19-mini-project/` được chia thành 4 file theo đúng tầng hạ tầng:

1. **`01-namespace-config.yaml`:** Tạo `Namespace` `mini-app`, `Secret` (`db-secret` chứa tài khoản Postgres), `ConfigMap` (`backend-config` chứa cấu hình kết nối DB và `frontend-config` chứa `default.conf` + `index.html` cho Nginx).
2. **`02-postgres.yaml`:** Tạo `Headless Service` (`postgres-headless`) và `StatefulSet` (`postgres`) dùng image `postgres:17-alpine`, lấy thông tin đăng nhập từ `db-secret` và tự cấp ổ đĩa `1Gi` qua `volumeClaimTemplates`.
3. **`03-backend.yaml`:** Tạo `Deployment` (`backend`, 2 replicas) dùng image `k8s-backend:1.0` build từ `04-compose/backend`, kèm `initContainers` đợi Postgres, `envFrom` nạp ConfigMap + Secret, `readinessProbe` + `livenessProbe` gọi `/health`, `resources` và `ClusterIP Service` (`backend-service`).
4. **`04-frontend-ingress.yaml`:** Tạo `Deployment` (`frontend` chạy `nginx:alpine` mount `frontend-config`), `ClusterIP Service` (`frontend-service`) và `Ingress` (`app-ingress` mở tên miền `app.k8s.orb.local`).

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

### Bước 1: Build Docker Image Backend từ bài `04-compose`
Đứng ở thư mục gốc của repository (`learn-k8s`), build image Backend với tag `1.0` (không dùng `latest`):
```bash
docker build -t k8s-backend:1.0 ./04-compose/backend
docker images k8s-backend
```

---

### Bước 2: Đảm bảo cụm đã có NGINX Ingress Controller
Kiểm tra xem cụm đã cài `ingress-nginx` chưa:
```bash
kubectl get ingressclass
```
Nếu chưa có (`No resources found`), cài lại NGINX Ingress Controller và chờ Pod controller lên `1/1 Running`:
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
kubectl get pods -n ingress-nginx -w
```

---

### Bước 3: Tạo `19-mini-project/01-namespace-config.yaml`
Tạo file cấu hình Namespace, Secret và 2 ConfigMap:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: mini-app
---
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
  namespace: mini-app
type: Opaque
stringData:
  POSTGRES_DB: app
  POSTGRES_USER: app
  POSTGRES_PASSWORD: super-secret-password
  DB_NAME: app
  DB_USER: app
  DB_PASSWORD: super-secret-password
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
  namespace: mini-app
data:
  APP_ENV: production
  PORT: "3000"
  DB_HOST: postgres-0.postgres-headless
  DB_PORT: "5432"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend-config
  namespace: mini-app
data:
  default.conf: |
    server {
        listen 80;

        location / {
            root /usr/share/nginx/html;
            index index.html;
        }

        location /api/ {
            proxy_pass http://backend-service:3000/;
            proxy_set_header Host $host;
        }
    }
  index.html: |
    <!DOCTYPE html>
    <html lang="vi">
    <head><meta charset="UTF-8"><title>K8s Mini Project</title></head>
    <body style="font-family: sans-serif; max-width: 640px; margin: 40px auto;">
      <h1>Kubernetes 3-Tier Mini Project</h1>
      <p>Frontend (Nginx) -> Backend (Node.js x2) -> Database (PostgreSQL StatefulSet)</p>
      <ul>
        <li><a href="/api">/api</a> - Thông tin Backend &amp; Environment</li>
        <li><a href="/api/health">/api/health</a> - Health check</li>
        <li><a href="/api/db">/api/db</a> - Kiểm tra kết nối PostgreSQL</li>
      </ul>
    </body>
    </html>
```

Apply và kiểm tra:
```bash
kubectl apply -f 19-mini-project/01-namespace-config.yaml
kubectl get ns,cm,secrets -n mini-app
```

---

### Bước 4: Tạo `19-mini-project/02-postgres.yaml` (Tầng Database)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
  namespace: mini-app
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: mini-app
spec:
  serviceName: postgres-headless
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:17-alpine
          ports:
            - containerPort: 5432
          envFrom:
            - secretRef:
                name: db-secret
          volumeMounts:
            - name: pgdata
              mountPath: /var/lib/postgresql/data
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
  volumeClaimTemplates:
    - metadata:
        name: pgdata
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

Apply và theo dõi cho tới khi `postgres-0` đạt `1/1 Running`:
```bash
kubectl apply -f 19-mini-project/02-postgres.yaml
kubectl get pods -n mini-app -w
```

---

### Bước 5: Tạo `19-mini-project/03-backend.yaml` (Tầng API)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: mini-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      initContainers:
        - name: wait-for-db
          image: postgres:17-alpine
          command:
            - sh
            - -c
            - |
              until pg_isready -h postgres-0.postgres-headless -p 5432 -U app; do
                echo "Waiting for PostgreSQL..."
                sleep 2
              done
      containers:
        - name: backend
          image: k8s-backend:1.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: backend-config
            - secretRef:
                name: db-secret
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: backend-service
  namespace: mini-app
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 3000
      targetPort: 3000
```

Apply và kiểm tra quá trình `Init:0/1` $\rightarrow$ `Running`:
```bash
kubectl apply -f 19-mini-project/03-backend.yaml
kubectl get pods -n mini-app -l app=backend -w
```
Kiểm tra log của Backend để xác nhận đã kết nối thành công tới PostgreSQL:
```bash
kubectl logs -n mini-app -l app=backend
# Kết quả:
# Backend running on port 3000
# Connected to PostgreSQL
```

---

### Bước 6: Tạo `19-mini-project/04-frontend-ingress.yaml` (Tầng Web & Cổng vào)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: mini-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: frontend-config
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
            - name: frontend-config
              mountPath: /usr/share/nginx/html/index.html
              subPath: index.html
          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"
            limits:
              cpu: "100m"
              memory: "64Mi"
      volumes:
        - name: frontend-config
          configMap:
            name: frontend-config
---
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: mini-app
spec:
  type: ClusterIP
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: mini-app
spec:
  ingressClassName: nginx
  rules:
    - host: app.k8s.orb.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

Apply và kiểm tra:
```bash
kubectl apply -f 19-mini-project/04-frontend-ingress.yaml
kubectl get all,ingress,pvc -n mini-app
```

---

### Bước 7: Kiểm chứng toàn bộ hệ thống trên trình duyệt & Terminal
* **Trên macOS (OrbStack):** Mở trình duyệt truy cập **`http://app.k8s.orb.local`**, hoặc chạy `curl`:
  ```bash
  curl http://app.k8s.orb.local
  curl http://app.k8s.orb.local/api
  curl http://app.k8s.orb.local/api/health
  curl http://app.k8s.orb.local/api/db
  ```
* **Trên Windows (Docker Desktop):**
  * Trong file `04-frontend-ingress.yaml` ở Bước 6, đổi `host: app.k8s.orb.local` thành **`host: app.localhost`** để mở thẳng **`http://app.localhost`** trên trình duyệt (hoặc giữ nguyên `app.k8s.orb.local` và test bằng `curl.exe -H "Host: app.k8s.orb.local" http://localhost/api/db` / sửa `C:\Windows\System32\drivers\etc\hosts`).
👉 Khi gọi `/api/db`, bạn sẽ nhận được:
`{"database":"connected","time":"..."}` — Chứng minh request đã đi xuyên suốt từ **Ingress $\rightarrow$ Frontend Nginx $\rightarrow$ Backend Node.js $\rightarrow$ PostgreSQL StatefulSet**!

---

### Bước 8: Dọn dẹp toàn bộ hệ thống
Vì toàn bộ tài nguyên dự án nằm gọn trong namespace `mini-app`, bạn chỉ cần **1 câu lệnh duy nhất** để dọn sạch từ Deployment, StatefulSet, Service, Ingress, ConfigMap, Secret cho đến PVC:
```bash
kubectl delete namespace mini-app
```

*(Tuỳ chọn: Gỡ luôn `ingress-nginx` và image local nếu muốn)*:
```bash
kubectl delete -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
docker rmi k8s-backend:1.0
```

Xác nhận Cluster sạch sẽ:
```bash
kubectl get ns
kubectl get all,pv,pvc
```

---

## 5. Bảng tra cứu lệnh `kubectl` kiểm tra hệ thống đa tầng

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem toàn cảnh mọi tài nguyên trong dự án | `kubectl get all,ingress,pvc,cm,secrets -n mini-app` |
| Xem log của `initContainer` khi Pod bị kẹt ở `Init:0/1` | `kubectl logs <pod> -c wait-for-db -n mini-app` |
| Xem danh sách Endpoint đã nối tới Pod chưa | `kubectl get endpoints -n mini-app` |
| Kiểm tra Ingress đã nhận Address & trỏ đúng backend chưa | `kubectl describe ingress app-ingress -n mini-app` |
| Dọn sạch toàn bộ dự án nằm trong một Namespace | `kubectl delete namespace mini-app` |
