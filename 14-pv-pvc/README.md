# Bài 14: Lưu Trữ Vĩnh Viễn — PersistentVolume (PV), PersistentVolumeClaim (PVC) & StorageClass

Tài liệu này cung cấp nền tảng kiến thức về lưu trữ bền vững (Persistent Storage) trong Kubernetes để bạn tự thiết kế manifest và thực hành.

---

## 1. Đặt vấn đề: Tại sao `emptyDir` chưa đủ?

Ở bài trước (`13-volume`), `emptyDir` gắn chặt với vòng đời của Pod:
* Khi container restart $\rightarrow$ Dữ liệu trong `emptyDir` vẫn còn.
* Khi Pod bị xoá hoặc Deployment tạo lại Pod trên Node khác $\rightarrow$ **Dữ liệu mất sạch**.

Với các ứng dụng cần giữ trạng thái (**Stateful** như PostgreSQL, MySQL, MongoDB, hoặc file upload), ta cần một cơ chế lưu trữ **tồn tại độc lập bên ngoài vòng đời của Pod**.

---

## 2. Kiến trúc 3 lớp: `PV`, `PVC` và `StorageClass`

Kubernetes tách riêng việc **cung cấp hạ tầng lưu trữ** và **sử dụng lưu trữ** thành 3 thành phần:

```text
  [ Pod / Deployment ]
          │  khai báo claimName
          ▼
  [ PersistentVolumeClaim (PVC) ]   ──▶  "Phiếu xin cấp ổ đĩa" (của Dev / App)
          │
          ▼  (nếu dùng cấp phát tự động)
  [ StorageClass (SC) ]             ──▶  "Bộ máy tự động tạo ổ đĩa"
          │  tự sinh ra
          ▼
  [ PersistentVolume (PV) ]         ──▶  "Ổ đĩa thực tế trong cụm" (cấp Cluster)
```

### 2.1. `PersistentVolume` (PV)
* Đại diện cho **tài nguyên ổ đĩa thực tế** trong cụm Kubernetes (ổ đĩa trên Node, AWS EBS, GCP Persistent Disk, NFS...).
* **Phạm vi:** Tồn tại ở cấp **Cluster** (không nằm trong riêng Namespace nào, giống như `Node`).
* **Vòng đời:** Độc lập với Pod. Pod bị xoá thì PV vẫn còn đó.

### 2.2. `PersistentVolumeClaim` (PVC)
* Là **yêu cầu cấp phát lưu trữ** do người dùng hoặc ứng dụng gửi lên (ví dụ: *"Tôi cần 1Gi dung lượng, chế độ ReadWriteOnce"*).
* **Phạm vi:** Nằm trong **Namespace** cụ thể (phải cùng Namespace với Pod sử dụng nó).
* Pod **không gắn trực tiếp vào PV**, mà luôn gắn vào **PVC**. K8s sẽ tìm hoặc tạo một PV phù hợp để ghép nối (`Bound`) với PVC đó.

### 2.3. `StorageClass` (SC)
* Định nghĩa các "loại hình ổ đĩa" (ví dụ: SSD tốc độ cao, HDD giá rẻ, hoặc `local-path` trên máy cá nhân) và **Provisioner** phụ trách tự động tạo PV.
* **Static Provisioning:** Admin tạo sẵn một danh sách PV $\rightarrow$ Dev tạo PVC $\rightarrow$ K8s ghép PVC vào PV có sẵn vừa khớp.
* **Dynamic Provisioning (Phổ biến nhất):** Dev chỉ cần tạo PVC $\rightarrow$ `StorageClass` tự động tạo ra một PV mới đúng kích thước yêu cầu rồi gắn vào PVC.

---

## 3. Giải phẫu cấu hình YAML (`accessModes`, `volumeBindingMode`, `ReclaimPolicy`)

### 3.1. `accessModes` (Chế độ truy cập ổ đĩa)
| Giá trị | Viết tắt | Ý nghĩa | Trường hợp dùng |
| :--- | :---: | :--- | :--- |
| `ReadWriteOnce` | `RWO` | Chỉ **1 Node** được gắn ở chế độ Đọc + Ghi cùng lúc | Database đơn lẻ (PostgreSQL, MySQL...) |
| `ReadOnlyMany` | `ROX` | Nhiều Node gắn cùng lúc ở chế độ **Chỉ đọc** | Tài nguyên tĩnh dùng chung |
| `ReadWriteMany` | `RWX` | Nhiều Node gắn cùng lúc ở chế độ **Đọc + Ghi** | File upload dùng chung giữa nhiều Pod Web (cần NFS/EFS...) |

### 3.2. `volumeBindingMode` (Thời điểm ghép nối PV - PVC)
Khi chạy `kubectl get sc`, bạn sẽ thấy cột `VOLUMEBINDINGMODE`:
* **`Immediate`:** (Mặc định trên **`hostpath` của Docker Desktop Windows**) — Tạo PVC xong là K8s tạo PV và ghép (`Bound`) ngay lập tức.
* **`WaitForFirstConsumer`:** (Mặc định trên **`local-path` của OrbStack macOS**) — Khi mới tạo PVC, nó sẽ đứng ở trạng thái **`Pending`**. K8s cố tình **chờ đến khi có Pod đầu tiên gắn vào PVC** mới thực sự tạo PV trên đúng Node mà Pod đó được xếp lịch chạy.

### 3.3. `persistentVolumeReclaimPolicy` (Số phận PV khi xoá PVC)
* **`Delete`:** Khi bạn xoá PVC, Kubernetes **xoá luôn cả PV và dữ liệu vật lý** bên dưới.
* **`Retain`:** Khi bạn xoá PVC, PV chuyển sang trạng thái `Released` và **giữ nguyên dữ liệu** để Admin tự xử lý hoặc sao lưu thủ công.

### 3.4. Cách khai báo nối PVC vào Pod
Trong một Pod/Deployment, bạn gắn PVC qua 2 phần:
1. **`spec.volumes`** (ở cấp Pod): khai báo `persistentVolumeClaim.claimName: <tên-pvc>`.
2. **`spec.containers[].volumeMounts`** (ở cấp Container): trỏ `name` trùng với tên volume và đặt `mountPath` vào thư mục cần lưu dữ liệu (ví dụ `/var/lib/postgresql/data` hoặc `/usr/share/nginx/html`).

---

### 3.5. Cơ chế bảo vệ dữ liệu (`PVC Protection`)

Kubernetes có một Finalizer mặc định là `kubernetes.io/pvc-protection`:
* Nếu bạn lỡ tay chạy `kubectl delete pvc <tên-pvc>` trong khi vẫn còn một Pod đang chạy và gắn vào PVC đó, PVC **sẽ không bị xoá ngay** mà bị kẹt ở trạng thái **`Terminating`**.
* Nó chỉ thực sự bị xoá sau khi bạn xoá Pod đang sử dụng nó.

---

## 4. Hướng dẫn thực hành từng bước

Để tự kiểm chứng toàn bộ lý thuyết trên, bạn hãy tạo 2 file `pvc.yaml` và `deployment.yaml` trong thư mục `14-pv-pvc/` và thực hiện lần lượt các bước sau:

---

### Bước 1: Kiểm tra `StorageClass` đang có trên Cluster
```bash
kubectl get sc
```
👉 Tuỳ theo môi trường bạn đang thực hành:
* **macOS (OrbStack):** Thấy `local-path (default)` với `VOLUMEBINDINGMODE` là **`WaitForFirstConsumer`** và `RECLAIMPOLICY` là **`Delete`**.
* **Windows (Docker Desktop):** Thấy `hostpath (default)` với `VOLUMEBINDINGMODE` là **`Immediate`** và `RECLAIMPOLICY` là **`Delete`**.

---

### Bước 2: Tự tạo file `pvc.yaml` và apply
Tạo file `14-pv-pvc/pvc.yaml` với nội dung:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Áp dụng lên Cluster và kiểm tra trạng thái:
```bash
kubectl apply -f 14-pv-pvc/pvc.yaml
kubectl get pvc
```
👉 **Quan sát:**
* Trên **OrbStack (macOS):** Cột `STATUS` đang là **`Pending`** vì `local-path` dùng chế độ `WaitForFirstConsumer` (chờ có Pod đầu tiên dùng đến mới tạo PV).
* Trên **Docker Desktop (Windows):** Cột `STATUS` sẽ nhảy thẳng sang **`Bound`** ngay lập tức vì `hostpath` dùng chế độ `Immediate`.

---

### Bước 3: Tự tạo file `deployment.yaml` dùng PVC và apply
Tạo file `14-pv-pvc/deployment.yaml` chạy PostgreSQL mount vào PVC vừa tạo:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres-db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres-db
  template:
    metadata:
      labels:
        app: postgres-db
    spec:
      containers:
        - name: postgres
          image: postgres:17-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_DB
              value: app
            - name: POSTGRES_USER
              value: app
            - name: POSTGRES_PASSWORD
              value: app
          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: postgres-storage
          persistentVolumeClaim:
            claimName: postgres-pvc
```

Áp dụng Deployment và theo dõi:
```bash
kubectl apply -f 14-pv-pvc/deployment.yaml
kubectl get pods -l app=postgres-db -w
```
Sau khi Pod chuyển sang `Running` (`1/1`), nhấn `Ctrl + C` rồi kiểm tra lại PVC và PV:
```bash
kubectl get pvc,pv
```
👉 **Quan sát:** `postgres-pvc` đã chuyển sang **`Bound`**, và một **PV** tương ứng (`pvc-...`) đã được `local-path` tự động tạo ra!

---

### Bước 4: Ghi dữ liệu thật vào Database
Mở giao diện `psql` bên trong Pod PostgreSQL:
```bash
kubectl exec -it deployment/postgres-db -- psql -U app -d app
```

Chạy các câu lệnh SQL sau để tạo bảng và thêm 1 dòng dữ liệu:
```sql
CREATE TABLE notes (id SERIAL PRIMARY KEY, content TEXT);
INSERT INTO notes (content) VALUES ('Du lieu nay duoc luu tren PVC!');
SELECT * FROM notes;
\q
```
*(Gõ `\q` để thoát khỏi `psql`)*.

---

### Bước 5: Thử thách xoá toàn bộ Deployment
Hãy xoá hẳn Deployment đi (không chỉ xoá 1 Pod, mà xoá cả Deployment):
```bash
kubectl delete -f 14-pv-pvc/deployment.yaml
```

Kiểm tra lại Cluster:
```bash
kubectl get pods
kubectl get pvc,pv
```
👉 **Quan sát:** Không còn bất kỳ Pod nào chạy, **nhưng `postgres-pvc` và `PV` vẫn nằm ở trạng thái `Bound`**.

---

### Bước 6: Tái tạo Deployment và kiểm chứng dữ liệu cũ
Bật lại Deployment mới:
```bash
kubectl apply -f 14-pv-pvc/deployment.yaml
kubectl get pods -l app=postgres-db -w
```
Khi Pod mới chuyển sang `Running` (`1/1`), truy vấn lại dữ liệu:
```bash
kubectl exec -it deployment/postgres-db -- psql -U app -d app -c "SELECT * FROM notes;"
```
👉 **Kết quả mong đợi:**
```text
 id |             content
----+---------------------------------
  1 | Du lieu nay duoc luu tren PVC!
(1 row)
```
🎉 Dữ liệu vẫn còn nguyên vẹn dù Pod cũ và Deployment cũ đã bị xoá hoàn toàn!

---

### Bước 7: Dọn dẹp tài nguyên đúng thứ tự
Nhớ xoá **Deployment trước**, rồi mới xoá **PVC sau** (để tránh PVC bị kẹt ở `Terminating`):
```bash
# 1. Xoá Deployment trước
kubectl delete -f 14-pv-pvc/deployment.yaml

# 2. Xoá PVC sau (PV sẽ tự xoá theo vì ReclaimPolicy là Delete)
kubectl delete -f 14-pv-pvc/pvc.yaml
```

Xác nhận Cluster đã sạch sẽ hoàn toàn:
```bash
kubectl get pods
kubectl get pvc,pv
```

---

## 5. Bảng tra cứu lệnh `kubectl` với PV, PVC & StorageClass

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem danh sách StorageClass trên cụm | `kubectl get sc` |
| Xem danh sách PVC trong namespace | `kubectl get pvc` |
| Xem danh sách PV toàn cluster | `kubectl get pv` |
| Xem chi tiết quá trình cấp phát & Events của PVC | `kubectl describe pvc <tên-pvc>` |
| Xem chi tiết PV (gắn với PVC nào, ReclaimPolicy gì) | `kubectl describe pv <tên-pv>` |
