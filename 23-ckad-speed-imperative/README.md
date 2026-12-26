# Bài 23: Kỹ Năng Tăng Tốc Thi CKAD & Multi-Container Patterns

Đây là bài đầu tiên trong chặng ôn thi chứng chỉ **CKAD (Certified Kubernetes Application Developer)**. Tài liệu này tổng hợp bộ kỹ năng sống còn giúp bạn làm bài **nhanh gấp 3–5 lần** khi thi chỉ với terminal thuần (`kubectl` + `vim`), đồng thời hệ thống hoá 3 mẫu thiết kế **Multi-Container Pod** (**Sidecar**, **Adapter**, **Ambassador**) hay xuất hiện trong phần *Application Design and Build (20%)*.

---

## 1. Đặt vấn đề: Tại sao đi thi CKAD hay bị thiếu giờ?

Trong các bài học trước, bạn viết YAML từ đầu trong VS Code có AI/extension gợi ý, và quản lý cụm bằng `k9s`/`Lens`.  
Nhưng **trong phòng thi CKAD**:
* Bạn chỉ có **120 phút** cho **15–20 câu thực hành** (trung bình **~6 phút/câu**).
* **Không có** VS Code, AI, `k9s`, hay `Lens` — chỉ có **Terminal + `kubectl` + `vim`**.
* Ngồi gõ tay từng dòng `apiVersion: apps/v1...` hoặc cứ mỗi trường YAML lại mở trình duyệt tra `kubernetes.io/docs` sẽ chắc chắn không kịp giờ!

👉 **Bí quyết của người đậu CKAD:**
1. **Không bao giờ tự gõ khung YAML từ số 0:** Dùng **Imperative Commands + `--dry-run=client -o yaml`** để `kubectl` đẻ ra 90% file YAML chỉ trong 2 giây.
2. **Tra tên trường YAML trực tiếp ngay trong Terminal:** Dùng **`kubectl explain`** thay cho trình duyệt.
3. **Chuẩn hoá môi trường đầu giờ (`alias` + `.vimrc` + `JSONPath`)** và nắm chắc **3 mẫu Multi-Container Pod** để gặp đề là gõ ngay không cần nghĩ.

---

## 2. Kiến thức cốt lõi

### 2.1. Quy trình "2 Giây Sinh YAML" (`--dry-run=client -o yaml`)

```text
  [ Lệnh Imperative ] ──(+ --dry-run=client -o yaml)──▶ [ File khung YAML chuẩn ]
                                                                 │
                                                                 ▼ (Mở vim sửa thêm vài dòng: env, volume, probe...)
                                                       [ kubectl apply -f ... ]
```

* **`--dry-run=client`:** Bảo `kubectl` **chỉ kiểm tra cú pháp trên máy client và KHÔNG gửi lên API Server** (không tạo tài nguyên thật).
* **`-o yaml`:** Xuất ra toàn bộ bản YAML chuẩn để lưu thẳng vào file (`> ten-file.yaml`).

---

### 2.2. Ba mẫu thiết kế Multi-Container Pod chuẩn CKAD

Ở Bài 13 (`emptyDir`), bạn đã thấy 2 container chạy chung trong 1 Pod. Trong đề thi CKAD, mô hình này được phân loại rõ thành **3 mẫu thiết kế (Design Patterns)**:

```text
  1. SIDECAR (Phụ tá)            2. ADAPTER (Chuyển đổi)         3. AMBASSADOR (Đại sứ)
  ┌─────────────────────┐        ┌─────────────────────┐        ┌─────────────────────┐
  │ [App] ──▶ [Volume]  │        │ [App] ──▶ [Volume]  │        │ [App] ──▶ localhost │
  │              │      │        │              │      │        │              │      │
  │              ▼      │        │              ▼      │        │              ▼      │
  │          [Sidecar]  │        │          [Adapter]  │        │        [Ambassador] │
  └─────────────────────┘        └─────────────────────┘        └─────────────────────┘
  Mở rộng tính năng cho App      Chuẩn hoá dữ liệu đầu ra       Làm cầu nối mạng ra ngoài
  (Ví dụ: đẩy log, sync git)     (Ví dụ: đổi format log/metric) (Ví dụ: proxy tới DB dev/prod)
```

| Mẫu thiết kế | Vai trò chính | Ví dụ thực tế dễ nhớ |
| :--- | :--- | :--- |
| **Sidecar** *(Xe kéo bên hông)* | Hỗ trợ/mở rộng chức năng cho container chính mà **không sửa code app chính** | App ghi log ra file `/var/log/app.log` $\rightarrow$ Container **Sidecar** đọc file đó và đẩy về hệ thống log tập trung |
| **Adapter** *(Bộ chuyển đổi)* | Biến đổi dữ liệu đầu ra của app chính thành **định dạng chuẩn** bên ngoài yêu cầu | App cũ in log dạng thô lộn xộn $\rightarrow$ Container **Adapter** đọc, lọc định dạng lại thành JSON chuẩn Prometheus/ELK |
| **Ambassador** *(Đại sứ đại diện)* | Đóng vai trò **proxy trung gian** cho app chính khi gọi ra bên ngoài | App luôn gọi `localhost:6379` $\rightarrow$ Container **Ambassador** tự chuyển tiếp tới Redis thật (khác nhau giữa `dev` và `prod`) |

> 💡 **Ẩn dụ "Nhân viên văn phòng & 3 trợ lý":**
> * **Sidecar:** Trợ lý đứng cạnh scan giấy tờ cho nhân viên chính đỡ mất thời gian.
> * **Adapter:** Phiên dịch viên dịch báo cáo tiếng Việt của nhân viên sang tiếng Anh chuẩn cho sếp đọc.
> * **Ambassador:** Thư ký nghe điện thoại giúp — nhân viên chỉ cần quay số nội bộ của thư ký, thư ký tự biết nối máy tới khách hàng VIP hay đối tác bên ngoài.

---

### 2.3. Trích xuất dữ liệu bằng `JSONPath` (`-o jsonpath`)

Trong đề thi CKAD hay có câu: *"Lấy danh sách tên các Pod / IP các Node / sắp xếp theo thứ tự và lưu vào file `/opt/output.txt`"*.
* Không cần nhớ `jq`, Kubernetes tích hợp sẵn **`-o jsonpath='...'`** hoặc **`--sort-by`**.

---

## 3. Giải phẫu cấu hình & Mẹo cấu hình Terminal đầu giờ thi

### 3.1. Bộ cấu hình "20 giây đầu giờ" cho Shell & Vim (nhớ thuộc lòng)

Khi vào phòng thi Linux (hoặc luyện trên macOS / Windows Git Bash), hãy gõ nhanh các dòng sau:

```bash
# 1. Đặt alias & biến tiết kiệm thời gian gõ phím
alias k=kubectl
export do="--dry-run=client -o yaml"
export now="--force --grace-period=0"   # Xoá Pod lập tức (không chờ 30s Terminating!)

# 2. Bật gợi ý Tab cho `k` (trên Bash trong phòng thi)
# source <(kubectl completion bash)
# complete -o default -F __start_kubectl k

# 3. Lưu ý nếu luyện trên macOS iTerm2 (shell `zsh`):
# Mặc định `zsh` KHÔNG tách chuỗi theo dấu cách khi gọi `$do` (sẽ báo lỗi `unknown flag`),
# nên thêm dòng `setopt shwordsplit` hoặc khai báo mảng:
# setopt shwordsplit
```

Cấu hình file `~/.vimrc` để soạn YAML **không bao giờ bị lỗi dấu Tab**:
```vim
set tabstop=2
set shiftwidth=2
set expandtab
set number
```
* **`expandtab`:** Biến phím `Tab` thành 2 dấu cách (`spaces`) — vì YAML **cấm tuyệt đối** ký tự Tab!
* **Mẹo vàng trong `vim`:** Khi paste hoặc gõ xong, dùng `V` (chọn dòng) + `>` hoặc `<` để thụt lề cả khối YAML cực nhanh.

### 3.2. Bộ câu lệnh sinh YAML chuẩn cho từng loại tài nguyên

```bash
# 1. Tạo Pod kèm biến môi trường & command
k run nginx-pod --image=nginx:alpine --port=80 --env="APP=web" $do > pod.yaml

# 2. Tạo Deployment kèm số replicas
k create deployment web --image=nginx:alpine --replicas=3 --port=80 $do > deploy.yaml

# 3. Tạo Service gắn sẵn vào Deployment (ClusterIP / NodePort)
k expose deployment web --name=web-svc --port=80 --target-port=80 --type=ClusterIP $do > svc.yaml

# 4. Tạo Job & CronJob
k create job my-job --image=busybox:1.36 $do -- sh -c "echo Hello && sleep 5" > job.yaml
k create cronjob my-cron --image=busybox:1.36 --schedule="*/5 * * * *" $do -- date > cron.yaml

# 5. Tạo ConfigMap & Secret
k create configmap app-cm --from-literal=ENV=prod $do > cm.yaml
k create secret generic app-sec --from-literal=PASS=123456 $do > secret.yaml

# 6. Tạo ServiceAccount & Role & RoleBinding
k create serviceaccount my-sa $do > sa.yaml
k create role pod-reader --verb=get,list --resource=pods $do > role.yaml
k create rolebinding read-pods --role=pod-reader --serviceaccount=default:my-sa $do > rb.yaml
```
*(Chú ý: Với `k run` hoặc `k create job` có phần lệnh `-- sh -c "..."`, phần `-- ...` **luôn phải đặt ở cuối cùng sau `$do`**).*

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

*(Lưu ý cho Windows: Chạy toàn bộ các bài tập bấm giờ bên dưới trong **Git Bash** để hỗ trợ `export`, `$do`, `base64`, `vim` giống hệt môi trường thi Linux!).*

### Bước 1: Thiết lập bộ tăng tốc trong Terminal hiện tại
```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
export now="--force --grace-period=0"

# ⚠️ Nếu dùng macOS iTerm2 (zsh), chạy thêm 1 dòng sau để $do và $now tự tách cờ giống Bash:
setopt shwordsplit
```
Kiểm tra `kubectl explain` (tra cứu cấu trúc YAML không cần mở web):
```bash
# Xem toàn bộ trường con của livenessProbe:
k explain pod.spec.containers.livenessProbe

# Xem nhanh tất cả các trường ở dạng cây đệ quy rồi lọc bằng grep:
k explain pod.spec.containers --recursive | grep -i -A 5 "securityContext"
```

---

### Bước 2: Luyện bài tập 1 — Tạo Multi-container Sidecar Pod trong dưới 2 phút
**Đề bài giả lập CKAD:**
> Tạo một Namespace tên `ckad-lab`. Trong đó, tạo một Pod tên `log-pod` có **2 container** cùng mount một `emptyDir` volume vào `/var/log`:
> 1. Container `app` (`busybox:1.36`): cứ mỗi 2 giây ghi ngày giờ vào `/var/log/app.log`.
> 2. Container `sidecar` (`busybox:1.36`): chạy lệnh `tail -n+1 -F /var/log/app.log` để phát log ra stdout.

**Cách làm tốc độ cao (không gõ tay từ đầu):**
```bash
# 1. Tạo namespace trực tiếp
k create ns ckad-lab

# 2. Sinh khung YAML của 1 Pod trước rồi chỉnh trong vim (hoặc editor)
k run log-pod -n ckad-lab --image=busybox:1.36 $do -- sh -c 'while true; do date >> /var/log/app.log; sleep 2; done' > 23-ckad-speed-imperative/sidecar.yaml
```
Mở file `23-ckad-speed-imperative/sidecar.yaml`, nhân đôi phần container thứ nhất để thêm container `sidecar` và gắn `volumes` / `volumeMounts`:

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

Apply và kiểm chứng bằng log của container `sidecar`:
```bash
k apply -f 23-ckad-speed-imperative/sidecar.yaml
k get pods -n ckad-lab
k logs -n ckad-lab log-pod -c sidecar --tail=5
```
👉 Bạn thấy `sidecar` in ra đúng các dòng ngày giờ do `app` ghi!

---

### Bước 3: Luyện bài tập 2 — Tạo nhanh Deployment + Service + `JSONPath` trong 60 giây
**Đề bài giả lập CKAD:**
> Trong namespace `ckad-lab`, tạo Deployment `api` dùng image `nginx:alpine` với `3` replicas, nhãn `tier=backend`, mở cổng `80`. Tạo Service `api-svc` trỏ tới Deployment đó. Cuối cùng xuất danh sách tên tất cả Pod đang chạy ra màn hình bằng `JSONPath` (mỗi Pod trên 1 dòng).

```bash
# 1. Tạo nhanh Deployment (có thể vừa sinh YAML vừa sửa label, hoặc tạo thẳng rồi gắn label)
k create deploy api -n ckad-lab --image=nginx:alpine --replicas=3 --port=80 $do > 23-ckad-speed-imperative/api.yaml
```
*(Thử sửa nhanh `app: api` hoặc thêm `tier: backend` trong file `api.yaml`, rồi `k apply -f 23-ckad-speed-imperative/api.yaml`).*

```bash
# 2. Tạo nhanh Service trực tiếp từ Deployment vừa chạy
k expose deploy api -n ckad-lab --name=api-svc --port=80 --target-port=80

# 3. Trích xuất dữ liệu bằng JSONPath và --sort-by
k get pods -n ckad-lab -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'
```
👉 Kết quả in ra sạch đẹp `<tên-pod>   <IP>` không cần dùng `awk` hay `jq`!

---

### Bước 4: Luyện kỹ năng xoá Pod tức thì (`$now`) & dọn dẹp
Trong lúc thi, nếu sửa file `Pod` (vốn không cho `apply` đè một số trường như `image`/`command`), bạn phải xoá đi tạo lại. Chờ `kubectl delete pod` mất 30 giây là quá chậm — hãy dùng `$now`:
```bash
# Xoá Pod trong 0.5 giây thay vì chờ 30 giây!
k delete pod log-pod -n ckad-lab $now

# Dọn sạch toàn bộ bài thực hành
k delete ns ckad-lab $now
k get ns
```

---

## 5. Bảng tra cứu lệnh tăng tốc thi CKAD

| Mục đích | Câu lệnh mẫu |
| :--- | :--- |
| Khởi tạo bộ tăng tốc đầu buổi thi | `alias k=kubectl; export do="--dry-run=client -o yaml"; export now="--force --grace-period=0"` |
| Sinh khung YAML không cần gõ tay | `k run` / `k create deploy` / `k create job` / `k create cm` + `$do > file.yaml` |
| Sinh YAML Service từ Deployment/Pod có sẵn | `k expose deploy <tên> --port=80 --target-port=80 $do > svc.yaml` |
| Tra cứu cấu trúc trường YAML ngay trong terminal | `k explain <resource>.<field> --recursive` |
| Sắp xếp kết quả theo tên / thời gian tạo / restart | `k get pods --sort-by=.metadata.creationTimestamp` |
| Lấy chính xác 1 cột dữ liệu bằng JSONPath | `k get pods -o jsonpath='{.items[*].metadata.name}'` |
| Xem chỉ số tiêu thụ CPU/RAM cao nhất | `k top pods --sort-by=cpu` / `--sort-by=memory` |
| Xoá ngay lập tức không chờ graceful shutdown | `k delete pod <tên> $now` |
| Thay thế nóng toàn bộ cấu hình Pod (xoá cũ + tạo mới) | `k replace --force -f pod.yaml` |
