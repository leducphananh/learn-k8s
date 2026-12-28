# Bài 23: Sinh File YAML Nhanh Với `kubectl` & Các Mẫu Multi-Container Pod

Đây là bài mở đầu chặng ôn **CKAD**. Thay vì vội vàng học mẹo bấm giờ, bài này giúp bạn **hiểu từ gốc** cách nhờ `kubectl` tự tạo sẵn file YAML (để đỡ gõ tay dễ sai chính tả), cách tra cứu cấu trúc YAML ngay trong terminal, và phân biệt 3 mẫu thiết kế **Multi-Container Pod** (**Sidecar**, **Adapter**, **Ambassador**).

> 🎯 **Nguyên tắc học bài này:** Làm chậm, hiểu rõ **từng câu lệnh làm gì**. Chưa cần dùng viết tắt (`k`, `$do`) ngay — khi nào bạn hiểu thuộc lệnh gốc, việc rút gọn sẽ cực kỳ tự nhiên.

---

## 1. Đặt vấn đề: Tại sao cần biết cách sinh file YAML từ dòng lệnh?

Từ Bài 06 đến Bài 22, để tạo một `Pod` hay `Deployment`, bạn thường phải mở trình soạn thảo rồi gõ lại từ đầu `apiVersion`, `kind`, `metadata`, `spec`...
* Nếu gõ tay nhiều: rất dễ **gõ nhầm tên trường** hoặc **sai dấu cách thụt lề** của YAML.
* Khi đi thi hoặc làm việc trực tiếp trên server Linux (chỉ có màn hình đen Terminal, không có VS Code hay AI gợi ý), việc gõ tay 30 dòng YAML vừa chậm vừa dễ lỗi.

👉 **Cách làm thông minh hơn (2 bước):**
1. Nhờ **`kubectl` đẻ sẵn một file YAML mẫu chuẩn** chỉ bằng 1 câu lệnh ngắn.
2. Mở file YAML đó lên, **chỉ sửa hoặc thêm vài dòng bạn cần** (ví dụ: thêm `volumeMounts`, `env`, `livenessProbe`), rồi `kubectl apply -f ...`.

---

## 2. Kiến thức cốt lõi (Giải thích từng lệnh & Mức độ cần nhớ)

### 2.1. Hai "mảnh ghép" biến lệnh chạy thành file YAML

Bình thường khi bạn chạy:
```bash
kubectl run nginx-pod --image=nginx:alpine
```
$\rightarrow$ Kubernetes sẽ **tạo ngay một Pod thật** trên Cluster.

Nếu bạn gắn thêm **2 cờ** vào sau lệnh đó:
* **`--dry-run=client`** *(chạy nháp trên máy)*: Bảo `kubectl` **KHÔNG gửi lệnh lên Cluster**, chỉ kiểm tra cú pháp cho tôi thôi.
* **`-o yaml`** *(output yaml)*: In toàn bộ cấu hình của tài nguyên đó ra màn hình dưới dạng **YAML**.
* **`> pod.yaml`** *(dấu chuyển hướng của Terminal)*: Thay vì in ra màn hình, lưu nội dung đó vào file `pod.yaml`.

```text
  kubectl run nginx-pod --image=nginx:alpine --dry-run=client -o yaml > pod.yaml
  └────────────────────┬───────────────────┘ └───────┬──────┘ └──┬──┘ └───┬────┘
         Lệnh tạo Pod bình thường             Chỉ chạy nháp    Xuất YAML  Lưu vào file
```

---

### 2.2. Bảng phân loại: Câu lệnh nào CẦN HỌC THUỘC vs CHỈ CẦN HIỂU?

Bạn **không cần** phải học thuộc lòng hết tất cả mọi lệnh Kubernetes. Hãy chia làm 2 nhóm rõ ràng:

#### 🟢 NHÓM 1: Nên học thuộc (Chỉ 4 lệnh gốc + 2 cờ — dùng cho 80% công việc)

| Câu lệnh cần nhớ | Câu lệnh này làm gì? |
| :--- | :--- |
| **`--dry-run=client -o yaml`** | Gắn vào cuối lệnh tạo để **sinh ra file YAML mẫu** mà không tạo tài nguyên thật |
| **`kubectl run <tên> --image=<image> --dry-run=client -o yaml > pod.yaml`** | Sinh file YAML cho một **`Pod`** |
| **`kubectl create deployment <tên> --image=<image> --replicas=3 --dry-run=client -o yaml > deploy.yaml`** | Sinh file YAML cho một **`Deployment`** |
| **`kubectl expose deployment <tên> --port=80 --target-port=80`** | Tự động tạo **`Service`** nối đúng nhãn vào Pod của Deployment đang chạy (thêm `--dry-run=client -o yaml > svc.yaml` nếu muốn lưu thành file) |
| **`kubectl explain <tên-tài-nguyên>.<trường>`** | **Từ điển tra cứu ngay trong Terminal**: xem bên trong YAML đó có những trường nào và ý nghĩa từng trường |

#### 🟡 NHÓM 2: Chỉ cần HIỂU để tra lại khi cần (KHÔNG cần học thuộc lòng)

| Câu lệnh | Làm gì & Tại sao không cần học thuộc? |
| :--- | :--- |
| `kubectl create job / cronjob / configmap / secret / serviceaccount` | Cách hoạt động y hệt `create deployment`: khi cần sinh YAML nhanh thì gõ `kubectl create <loại> --help` là nó hiện ví dụ ngay trên màn hình! |
| `kubectl get pods -o jsonpath='...'` | Dùng để lọc lấy đúng 1 cột (như tên Pod hoặc IP). Cú pháp ngoặc nhọn khá khó nhớ $\rightarrow$ khi nào cần dùng thì mở bảng tra cứu hoặc dùng `grep` / `awk` bình thường |
| `kubectl delete pod <tên> --force --grace-period=0` | Ép xoá Pod ngay lập tức không phải đợi 30 giây tắt êm. Chỉ dùng khi thực hành/thi cho đỡ sốt ruột |
| `alias k=kubectl` / `export do="..."` / `.vimrc` | **Mẹo rút gọn phím gõ (tuỳ chọn)**. Chỉ nên dùng sau khi bạn đã hiểu rõ lệnh gốc đầy đủ |

---

### 2.3. Ba mẫu thiết kế Multi-Container Pod (Lý thuyết nhẹ nhàng)

Ở Bài 13 (`emptyDir`), bạn đã tạo một Pod chứa 2 container (`writer` và `reader`). Khi đi làm hoặc đi thi, người ta chia việc ghép nhiều container trong cùng 1 Pod thành **3 tên gọi** dựa theo công việc của container phụ:

```text
  1. SIDECAR (Phụ tá)            2. ADAPTER (Chuyển đổi)         3. AMBASSADOR (Đại sứ)
  ┌─────────────────────┐        ┌─────────────────────┐        ┌─────────────────────┐
  │ [App] ──▶ [Volume]  │        │ [App] ──▶ [Volume]  │        │ [App] ──▶ localhost │
  │              │      │        │              │      │        │              │      │
  │              ▼      │        │              ▼      │        │              ▼      │
  │          [Sidecar]  │        │          [Adapter]  │        │        [Ambassador] │
  └─────────────────────┘        └─────────────────────┘        └─────────────────────┘
```

| Tên mẫu | Container phụ làm gì? | Ẩn dụ dễ nhớ |
| :--- | :--- | :--- |
| **Sidecar** *(Xe kéo phụ)* | **Làm thêm việc phụ giúp App chính** (ví dụ: app chính ghi log ra ổ đĩa chung, sidecar đọc log đó gửi về máy chủ log) | Trợ lý đứng cạnh scan tài liệu giúp sếp, không đụng vào việc chuyên môn của sếp |
| **Adapter** *(Bộ chuyển đổi)* | **Đổi định dạng dữ liệu đầu ra** của App chính cho khớp chuẩn hệ thống bên ngoài | Phiên dịch viên dịch báo cáo thô của nhân viên sang mẫu chuẩn tiếng Anh để gửi đi |
| **Ambassador** *(Đại sứ)* | **Đứng ra nối mạng thay cho App chính** (App chỉ cần gọi `localhost`, Ambassador tự chuyển tới đúng server thật bên ngoài) | Thư ký giữ danh bạ — nhân viên chỉ bấm số nội bộ của thư ký, thư ký tự nối máy tới đối tác |

---

## 3. Giải phẫu chi tiết từng loại câu lệnh (Đọc để hiểu)

### 3.1. Tra cứu tên trường YAML bằng `kubectl explain`
Nếu bạn quên tên trường `livenessProbe` hay `securityContext` viết hoa thường thế nào, thay vì mở Google, bạn hỏi thẳng `kubectl`:

```bash
# Hỏi xem bên trong `containers` của Pod có những trường nào:
kubectl explain pod.spec.containers

# Hỏi sâu hơn vào bên trong `livenessProbe`:
kubectl explain pod.spec.containers.livenessProbe
```
👉 `kubectl` sẽ in ra tiếng Anh giải thích từng trường con bên trong (chỉ rõ trường nào là `string`, `integer`, hay `object`).

---

### 3.2. Cách truyền lệnh chạy riêng khi sinh YAML (`-- sh -c "..."`)
Khi tạo `Pod` hay `Job` muốn chạy câu lệnh shell riêng, bạn đặt dấu **`--`** ở cuối cùng để báo hiệu: *"Phần phía sau `--` là câu lệnh chạy bên trong Container, không phải cờ của `kubectl`"*!

```bash
kubectl run hello-pod \
  --image=busybox:1.36 \
  --dry-run=client -o yaml \
  -- sh -c "echo Xin chao; sleep 3600" > hello-pod.yaml
```
* `kubectl run hello-pod`: Tên Pod là `hello-pod`.
* `--image=busybox:1.36`: Dùng image `busybox:1.36`.
* `--dry-run=client -o yaml`: Chỉ xuất YAML, chưa tạo thật.
* `-- sh -c "..."`: Lệnh sẽ được đưa vào mục `args` của container trong file YAML.
* `> hello-pod.yaml`: Ghi kết quả ra file `hello-pod.yaml`.

---

### 3.3. Cách hoạt động của `kubectl expose`
Thay vì tự viết file `service.yaml` dễ gõ sai `selector`, nếu bạn đã có một `Deployment` đang chạy (ví dụ tên `api`), lệnh sau sẽ **tự đọc nhãn của `api` để tạo ra `Service` khớp 100%**:

```bash
kubectl expose deployment api \
  --name=api-svc \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```
* `deployment api`: Lấy thông tin từ Deployment tên `api`.
* `--name=api-svc`: Đặt tên Service mới là `api-svc`.
* `--port=80`: Cổng của Service.
* `--target-port=80`: Cổng bên trong container của Pod.
* *(Nếu muốn lưu thành file YAML để sửa thêm trước khi chạy, chỉ cần gắn thêm `--dry-run=client -o yaml > api-svc.yaml` vào trước dấu `>`)*.

---

## 4. Hướng dẫn thực hành từng bước (Làm chậm, hiểu từng lệnh)

*(Chạy các lệnh đầy đủ bên dưới trên iTerm2 macOS hoặc Git Bash / PowerShell Windows — chưa cần dùng phím tắt viết tắt).*

### Bước 1: Dùng `kubectl explain` để tự tra cứu tài liệu
Hãy thử hỏi `kubectl` về cấu trúc của một `Pod`:
```bash
kubectl explain pod.spec.containers
```
Đọc thử vài dòng đầu xem nó mô tả `image`, `name`, `ports`, `volumeMounts` như thế nào. Tiếp tục tra thử 1 cấp nữa:
```bash
kubectl explain pod.spec.containers.volumeMounts
```
👉 **Ghi nhớ:** Sau này quên `mountPath` viết hoa chữ `P` hay thường, chỉ cần gõ lệnh này là thấy ngay!

---

### Bước 2: Dùng `--dry-run=client -o yaml` để sinh file Pod mẫu
Tạo namespace `ckad-lab` để thực hành cho sạch sẽ:
```bash
kubectl create namespace ckad-lab
```

Bây giờ hãy nhờ `kubectl` sinh sẵn file `23-ckad-speed-imperative/sidecar.yaml` chứa 1 container ghi log mỗi 2 giây:
```bash
kubectl run log-pod \
  -n ckad-lab \
  --image=busybox:1.36 \
  --dry-run=client -o yaml \
  -- sh -c 'while true; do date >> /var/log/app.log; sleep 2; done' \
  > 23-ckad-speed-imperative/sidecar.yaml
```
Mở file `23-ckad-speed-imperative/sidecar.yaml` bằng VS Code (hoặc `cat 23-ckad-speed-imperative/sidecar.yaml`) để xem thành quả: `kubectl` đã tự viết sẵn `apiVersion`, `kind`, `metadata`, `spec.containers` cho bạn!

---

### Bước 3: Chỉnh sửa file `sidecar.yaml` thành mẫu **Sidecar** (2 container)
Từ khung YAML vừa sinh ở Bước 2, bạn mở file lên và thêm:
1. Khối `volumes:` dùng `emptyDir: {}` ở cuối `spec`.
2. Gắn `volumeMounts:` vào container thứ nhất (`app`).
3. Copy thêm container thứ hai (`sidecar`) chạy `tail -n+1 -F /var/log/app.log` và gắn chung vào `log-vol`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: log-pod
  namespace: ckad-lab
spec:
  containers:
    - name: app
      image: busybox:1.36
      args:
        - sh
        - -c
        - while true; do date >> /var/log/app.log; sleep 2; done
      volumeMounts:
        - name: log-vol
          mountPath: /var/log
    - name: sidecar
      image: busybox:1.36
      args:
        - sh
        - -c
        - tail -n+1 -F /var/log/app.log
      volumeMounts:
        - name: log-vol
          mountPath: /var/log
  volumes:
    - name: log-vol
      emptyDir: {}
```

Áp dụng lên Cluster và xem log từ container `sidecar`:
```bash
kubectl apply -f 23-ckad-speed-imperative/sidecar.yaml
kubectl get pods -n ckad-lab
kubectl logs -n ckad-lab log-pod -c sidecar --tail=5
```
👉 **Ý nghĩa:** Container `app` âm thầm ghi ngày giờ vào ổ đĩa, còn container `sidecar` đứng bên cạnh đọc dữ liệu đó đẩy ra log — đúng chuẩn mẫu **Sidecar**!

---

### Bước 4: Sinh Deployment & tạo Service tự động bằng `kubectl expose`
1. Sinh file YAML cho một Deployment 3 bản sao:
   ```bash
   kubectl create deployment api \
     -n ckad-lab \
     --image=nginx:alpine \
     --replicas=3 \
     --port=80 \
     --dry-run=client -o yaml > 23-ckad-speed-imperative/api.yaml
   ```
2. Mở file `api.yaml` xem qua cấu trúc, rồi chạy nó lên Cluster:
   ```bash
   kubectl apply -f 23-ckad-speed-imperative/api.yaml
   kubectl get deployments,pods -n ckad-lab
   ```
3. Tạo Service `api-svc` nối tới Deployment `api` chỉ bằng 1 câu lệnh (không cần viết tay file `service.yaml`):
   ```bash
   kubectl expose deployment api \
     -n ckad-lab \
     --name=api-svc \
     --port=80 \
     --target-port=80
   ```
4. Kiểm tra xem Service có tự ghép đúng với 3 Pod không:
   ```bash
   kubectl get svc,endpoints -n ckad-lab
   ```
   👉 Bạn sẽ thấy `ENDPOINTS` tự động nhận đủ cả 3 IP của 3 Pod!

---

### Bước 5: Dọn dẹp tài nguyên sau khi thực hành
```bash
kubectl delete namespace ckad-lab
kubectl get ns
```

---

### ✨ Phần mở rộng (CHỈ ĐỌC THÊM KHI ĐÃ QUEN LỆNH GỐC): Mẹo viết tắt khi đi thi
Khi bạn đã quen thuộc hoàn toàn các lệnh ở trên và muốn gõ nhanh hơn trong phòng thi Linux (chạy shell `bash`):
* `alias k=kubectl` $\rightarrow$ Gõ `k` thay cho `kubectl`.
* `export do="--dry-run=client -o yaml"` $\rightarrow$ Gõ `$do` thay cho `--dry-run=client -o yaml`.
* `export now="--force --grace-period=0"` $\rightarrow$ Gõ `k delete pod <tên> $now` để xoá Pod ngay lập tức không chờ 30 giây.

*(Lưu ý riêng nếu bạn thử mẹo `$do` trên macOS iTerm2 dùng `zsh`: cần chạy thêm `setopt shwordsplit` để `zsh` biết tự cắt khoảng trắng bên trong biến `$do` giống `bash` của phòng thi).*

---

## 5. Bảng tổng kết nhanh (Phân biệt Cần nhớ vs Tra cứu)

| Mức độ | Câu lệnh | Chức năng |
| :---: | :--- | :--- |
| ⭐ **Học thuộc** | `kubectl explain <resource>.<field>` | Tra cứu cấu trúc trường YAML ngay trong terminal |
| ⭐ **Học thuộc** | `--dry-run=client -o yaml > file.yaml` | Xuất khung YAML chuẩn ra file mà chưa tạo tài nguyên thật |
| ⭐ **Học thuộc** | `kubectl run <tên> --image=... --dry-run=client -o yaml` | Sinh YAML mẫu cho Pod |
| ⭐ **Học thuộc** | `kubectl create deployment <tên> --image=... --dry-run=client -o yaml` | Sinh YAML mẫu cho Deployment |
| ⭐ **Học thuộc** | `kubectl expose deployment <tên> --port=80 --target-port=80` | Tự tạo Service khớp sẵn nhãn cho Deployment |
| 📖 **Biết để tra** | `kubectl create <job\|cronjob\|cm\|secret> --help` | Xem ví dụ sinh YAML cho các tài nguyên khác khi cần |
| 📖 **Biết để tra** | `kubectl get pods -o jsonpath='{.items[*].metadata.name}'` | Lọc lấy riêng một trường dữ liệu cụ thể |
| 📖 **Tuỳ chọn** | `kubectl delete pod <tên> --force --grace-period=0` | Ép xoá Pod lập tức không cần chờ |
