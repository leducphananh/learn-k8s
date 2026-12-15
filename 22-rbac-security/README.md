# Bài 22: Phân Quyền RBAC, Bảo Mật Pod & NetworkPolicy

Ở các bài trước, bạn luôn thao tác bằng quyền Admin tối cao của cụm (`cluster-admin`), các Container thường chạy bằng user `root`, và mọi Pod đều tự do gọi mạng sang nhau. Tài liệu này hướng dẫn 3 lớp phòng thủ bảo mật cốt lõi của Kubernetes trong môi trường Production: **RBAC** (phân quyền truy cập API), **Pod `securityContext`** (khoá quyền `root` trong Container) và **`NetworkPolicy`** (tường lửa mạng nội bộ).

---

## 1. Đặt vấn đề: 3 lỗ hổng nguy hiểm nếu để cấu hình mặc định

1. **Quá nhiều quyền hạn (Over-privileged Access):**  
   Nếu cấp chung file `kubeconfig` quyền Admin cho mọi thành viên hoặc CI/CD pipeline, chỉ một lệnh gõ nhầm `kubectl delete ns prod` hay một token CI bị lộ sẽ làm sập toàn bộ hệ thống.  
   👉 Cần **`RBAC`** (*Nguyên tắc Đặc quyền tối thiểu — Least Privilege*).
2. **Container chạy quyền `root` (UID 0):**  
   Nếu kẻ tấn công khai thác được lỗ hổng code ứng dụng để chui vào được bên trong Container, chúng có quyền `root` để chỉnh sửa file, cài mã độc hoặc tìm cách thoát ra chiếm máy chủ Node (*Container Escape*).  
   👉 Cần **`securityContext`** để hạ quyền xuống user thường và khoá quyền ghi ổ đĩa.
3. **Mạng nội bộ mở toang (Flat Network):**  
   Mặc định, bất kỳ Pod nào ở namespace `dev` cũng gọi thẳng được tới Database ở namespace `prod`. Nếu một Pod Web bị hack, kẻ tấn công có thể quét toàn bộ mạng nội bộ.  
   👉 Cần **`NetworkPolicy`** làm tường lửa giữa các Pod.

---

## 2. Kiến thức cốt lõi

### 2.1. `RBAC` (Role-Based Access Control) — 4 mảnh ghép phân quyền

Mỗi cơ chế phân quyền RBAC đều trả lời câu hỏi: **"AI được phép LÀM GÌ trên TÀI NGUYÊN NÀO và Ở ĐÂU?"**

```text
  [ Chủ thể (Subjects) ]             [ Cầu nối (Binding) ]           [ Bộ quyền (Permissions) ]
   • User (Con người)                                                 • Role (trong 1 Namespace)
   • Group (Nhóm)             ───▶   • RoleBinding             ───▶   • ClusterRole (toàn Cluster)
   • ServiceAccount (Pod/Bot)        • ClusterRoleBinding
```

#### Bảng phân biệt các thành phần RBAC:
| Thành phần | Phạm vi | Vai trò |
| :--- | :--- | :--- |
| **`ServiceAccount` (`sa`)** | Namespace | Tài khoản định danh dành cho **Pod hoặc hệ thống tự động** (ArgoCD, Prometheus, CI/CD) khi gọi API Kubernetes |
| **`Role`** | **1 Namespace** | Định nghĩa danh sách quyền (`get`, `list`, `create`, `delete`...) trên tài nguyên (`pods`, `deployments`, `secrets`...) trong 1 Namespace cụ thể |
| **`ClusterRole`** | **Toàn Cluster** | Định nghĩa quyền áp dụng cho nhiều Namespace hoặc các tài nguyên cấp Cluster (`nodes`, `pv`, `namespaces`) |
| **`RoleBinding`** | **1 Namespace** | Gắn `User` hoặc `ServiceAccount` vào một `Role` (hoặc `ClusterRole`) trong phạm vi 1 Namespace |
| **`ClusterRoleBinding`** | **Toàn Cluster** | Gắn `User` hoặc `ServiceAccount` vào một `ClusterRole` có hiệu lực trên toàn bộ cụm |

> 💡 **Mẹo dùng `ClusterRole` kết hợp `RoleBinding`:**  
> Thay vì mỗi Namespace `dev`, `staging` phải viết lại 1 `Role` giống hệt nhau, bạn viết 1 `ClusterRole` chung tên `pod-reader`, rồi tạo `RoleBinding` ở `dev` trỏ tới nó $\rightarrow$ user chỉ có quyền đọc Pod ở riêng `dev`!

---

### 2.2. Bảo mật Container với `securityContext`

Các lá chắn quan trọng nhất nên bật cho Container ở Production:
* **`runAsNonRoot: true` + `runAsUser: 1000`:** Ép Container phải chạy bằng user thường (không phải `root` UID 0).
* **`allowPrivilegeEscalation: false`:** Cấm tiến trình bên trong tự nâng quyền (chống leo thang đặc quyền).
* **`readOnlyRootFilesystem: true`:** Biến toàn bộ hệ thống tập tin gốc của Container thành **Chỉ đọc** (hacker vào được cũng không thể ghi/sửa file; nếu app cần thư mục ghi file tạm thì mount riêng một `emptyDir` vào `/tmp`).
* **`capabilities: drop: ["ALL"]`:** Tước bỏ toàn bộ đặc quyền nhân Linux mặc định của container.

---

### 2.3. `NetworkPolicy` (Tường lửa nội bộ tầng Pod)

* Mặc định: **Allow All** (mọi Pod đều nói chuyện được với mọi Pod khác).
* Ngay khi có **ít nhất 1 `NetworkPolicy`** gắn vào Pod (qua `podSelector`), cơ chế tự động chuyển sang **Whitelist** — chặn toàn bộ kết nối khác, **chỉ cho phép** các luồng đi vào (`Ingress`) hoặc đi ra (`Egress`) được liệt kê.

> ⚠️ **Lưu ý quan trọng khi thực hành trên máy cá nhân (OrbStack macOS & Docker Desktop Windows):**  
> `NetworkPolicy` chỉ là file luật khai báo — việc thực thi chặn gói tin phụ thuộc vào **CNI Network Plugin** của Cluster (ví dụ **Calico** hoặc **Cilium**).  
> Cả cụm **OrbStack** (dùng Flannel) lẫn **Docker Desktop** mặc định đều **không thực thi `NetworkPolicy`** — lệnh `kubectl apply` vẫn thành công nhưng **luật chặn sẽ bị bỏ qua** (traffic vẫn thông). Để kiểm chứng `NetworkPolicy` thật, cần cụm Production dùng Calico/Cilium (như EKS, GKE) hoặc dựng cụm local bằng `kind` cài Cilium.

---

## 3. Giải phẫu cấu hình YAML

### 3.1. Phân quyền `RBAC` chỉ đọc Pod (`ServiceAccount` + `Role` + `RoleBinding`)
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pod-reader
  namespace: rbac-demo
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader-role
  namespace: rbac-demo
rules:
  - apiGroups: [""]             # "" đại diện cho nhóm core API v1 (pods, services, configmaps...)
    resources: ["pods"]         # Chỉ áp dụng cho Pod (không bao gồm secrets!)
    verbs: ["get", "list", "watch"]  # Chỉ cho phép xem, KHÔNG có create/delete
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: rbac-demo
subjects:                       # Ai được cấp quyền?
  - kind: ServiceAccount
    name: pod-reader
    namespace: rbac-demo
roleRef:                        # Cấp bộ quyền nào?
  kind: Role
  name: pod-reader-role
  apiGroup: rbac.authorization.k8s.io
```

### 3.2. Cấu hình Pod cứng cáp (`securityContext`)
```yaml
spec:
  securityContext:
    runAsNonRoot: true          # Áp dụng mặc định cho cả Pod: cấm chạy root
    runAsUser: 1000
    fsGroup: 1000
  containers:
    - name: app
      image: busybox:1.36
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true    # Khoá ghi toàn bộ ổ đĩa gốc
        capabilities:
          drop: ["ALL"]                 # Tước toàn bộ Linux capabilities thừa
      volumeMounts:
        - name: tmp-dir
          mountPath: /tmp               # Chỉ mở quyền ghi riêng cho thư mục /tmp
  volumes:
    - name: tmp-dir
      emptyDir: {}
```

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

*(Lưu ý cho Windows: Khuyến khích mở **Git Bash** đi kèm khi cài Git để chạy các lệnh shell bên dưới giống hệt macOS, đặc biệt là lệnh test `curl` ở Bước 3).*

### Phần A: Thực hành `RBAC` — Kiểm chứng phân quyền thật với API Server

#### Bước 1: Tạo Namespace, ServiceAccount, Role và RoleBinding (`22-rbac-security/rbac-demo.yaml`)
Tạo file `22-rbac-security/rbac-demo.yaml` gồm `Namespace` `rbac-demo` + cấu hình ở mục 3.1:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: rbac-demo
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pod-reader
  namespace: rbac-demo
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader-role
  namespace: rbac-demo
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: rbac-demo
subjects:
  - kind: ServiceAccount
    name: pod-reader
    namespace: rbac-demo
roleRef:
  kind: Role
  name: pod-reader-role
  apiGroup: rbac.authorization.k8s.io
```

Apply lên Cluster:
```bash
kubectl apply -f 22-rbac-security/rbac-demo.yaml
```

#### Bước 2: Dùng `kubectl auth can-i` để kiểm tra quyền tức thì
Kubernetes có sẵn lệnh `auth can-i` kèm cờ `--as` để kiểm thử quyền của bất kỳ `ServiceAccount` nào:

```bash
# 1. Hỏi: `pod-reader` có được xem danh sách Pod trong `rbac-demo` không?
kubectl auth can-i list pods -n rbac-demo --as=system:serviceaccount:rbac-demo:pod-reader
# Kết quả: yes

# 2. Hỏi: Có được XOÁ Pod trong `rbac-demo` không?
kubectl auth can-i delete pods -n rbac-demo --as=system:serviceaccount:rbac-demo:pod-reader
# Kết quả: no

# 3. Hỏi: Có được đọc Secret trong `rbac-demo` không?
kubectl auth can-i list secrets -n rbac-demo --as=system:serviceaccount:rbac-demo:pod-reader
# Kết quả: no

# 4. Hỏi: Có được xem Pod ở namespace khác (`default`) không?
kubectl auth can-i list pods -n default --as=system:serviceaccount:rbac-demo:pod-reader
# Kết quả: no
```

#### Bước 3: Kiểm chứng trực tiếp từ bên trong một Pod dùng `ServiceAccount`
Khi một Pod mang `serviceAccountName: pod-reader`, K8s tự động gắn Token xác thực của nó vào đường dẫn `/var/run/secrets/kubernetes.io/serviceaccount/token`. Hãy tạo 1 Pod `curl` để tự gọi thẳng vào Kubernetes API Server:

```bash
kubectl run api-tester -n rbac-demo --rm -it --restart=Never \
  --image=curlimages/curl \
  --overrides='{"spec":{"serviceAccountName":"pod-reader"}}' \
  -- sh -c '
    TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
    CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt

    echo "=== 1. Goi API xem Pods (Duoc phep) ==="
    curl -s --cacert $CACERT -H "Authorization: Bearer $TOKEN" \
      https://kubernetes.default.svc/api/v1/namespaces/rbac-demo/pods | head -n 15

    echo "=== 2. Goi API doc Secrets (Bi chan 403) ==="
    curl -s --cacert $CACERT -H "Authorization: Bearer $TOKEN" \
      https://kubernetes.default.svc/api/v1/namespaces/rbac-demo/secrets
  '
```
👉 **Kết quả:**
* Lệnh 1 trả về JSON danh sách Pod trong `rbac-demo` (**thành công**).
* Lệnh 2 bị Kubernetes API từ chối thẳng với `"code": 403`, `"message": "secrets is forbidden..."`!

---

### Phần B: Thực hành `securityContext` — Khoá quyền `root` & khoá ghi ổ đĩa

#### Bước 4: Tạo file `22-rbac-security/secure-pod.yaml`
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
  namespace: rbac-demo
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
  containers:
    - name: app
      image: busybox:1.36
      command: ['sh', '-c', 'sleep 3600']
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp-dir
          mountPath: /tmp
  volumes:
    - name: tmp-dir
      emptyDir: {}
```

Apply và chờ Pod chạy:
```bash
kubectl apply -f 22-rbac-security/secure-pod.yaml
kubectl get pod secure-pod -n rbac-demo
```

#### Bước 5: Thử đóng vai "hacker" kiểm tra giới hạn bên trong `secure-pod`
```bash
# 1. Kiểm tra danh tính user -> không phải root!
kubectl exec -n rbac-demo secure-pod -- id
# Kết quả: uid=1000 gid=1000 groups=1000

# 2. Thử ghi file vào thư mục gốc (bị chặn vì readOnlyRootFilesystem: true)
kubectl exec -n rbac-demo secure-pod -- touch /hacked.txt
# Kết quả: touch: /hacked.txt: Read-only file system

# 3. Thử ghi file vào thư mục /tmp (được phép nhờ mount emptyDir)
kubectl exec -n rbac-demo secure-pod -- touch /tmp/ok.txt
kubectl exec -n rbac-demo secure-pod -- ls -l /tmp/ok.txt
```

---

### Phần C: Tham khảo cấu hình `NetworkPolicy` (Dành cho cụm hỗ trợ Calico / Cilium)
Khi làm việc trên cụm có CNI hỗ trợ thực thi luật mạng, cấu hình mẫu để **chỉ cho phép Pod `app=backend` kết nối vào cổng `5432` của `app=postgres`** trông như sau:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-to-postgres
  namespace: mini-app
spec:
  podSelector:
    matchLabels:
      app: postgres               # Luật này bảo vệ các Pod Postgres
  policyTypes:
    - Ingress                     # Chỉ kiểm soát chiều đi VÀO Postgres
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend        # Chỉ Pod có nhãn app=backend mới được gọi vào
      ports:
        - protocol: TCP
          port: 5432
```

---

### Bước 6: Dọn dẹp tài nguyên sau khi học xong
```bash
kubectl delete namespace rbac-demo
kubectl get ns
```

---

## 5. Bảng tra cứu lệnh `kubectl` với RBAC & Bảo mật

| Mục đích | Câu lệnh |
| :--- | :--- |
| Kiểm tra quyền của chính bạn hiện tại | `kubectl auth can-i create deployments` |
| Giả lập kiểm tra quyền của một `ServiceAccount` | `kubectl auth can-i <verb> <resource> -n <ns> --as=system:serviceaccount:<ns>:<sa>` |
| Xem danh sách `ServiceAccount`, `Role`, `RoleBinding` | `kubectl get sa,role,rolebinding -n <ns>` |
| Xem chi tiết các quyền (`Rules`) bên trong một `Role` | `kubectl describe role <tên-role> -n <ns>` |
| Xem danh sách `ClusterRole` / `NetworkPolicy` | `kubectl get clusterrole` / `kubectl get netpol -A` |
