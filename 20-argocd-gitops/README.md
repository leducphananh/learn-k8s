# Bài 20: GitOps Continuous Delivery Với ArgoCD

Ở các bài trước, mỗi khi muốn triển khai hay cập nhật ứng dụng, bạn đều phải tự chạy lệnh `kubectl apply` hoặc `helm upgrade` từ máy cá nhân. Tài liệu này giới thiệu mô hình **GitOps** và công cụ **ArgoCD** — giúp Kubernetes tự động theo dõi Git Repository và đồng bộ mọi thay đổi lên Cluster một cách an toàn, minh bạch và trực quan.

---

## 1. Đặt vấn đề: Tại sao đi làm không chạy `kubectl apply` bằng tay?

Trong môi trường làm việc nhóm và Production thực tế, việc mỗi lập trình viên tự giữ file `kubeconfig` trên máy rồi chạy `kubectl apply` gây ra 3 rủi ro lớn:

1. **Lệch cấu hình (Configuration Drift):** Ai đó vào cụm chạy tay `kubectl scale` hoặc `kubectl edit`, dẫn đến hệ thống đang chạy thật khác hoàn toàn với file YAML lưu trên Git.
2. **Rủi ro bảo mật:** Máy cá nhân hoặc hệ thống CI (GitHub Actions/Jenkins) phải giữ quyền Admin trực tiếp của cụm Kubernetes để đẩy code vào.
3. **Khó kiểm toán & Rollback:** Không biết ai vừa sửa gì trên cụm nếu không ghi vào lịch sử Git commit.

👉 **ArgoCD (mô hình Pull-based GitOps)** giải quyết triệt để: **Git là nguồn chân lý duy nhất (Single Source of Truth)**. Bạn chỉ cần `git push` lên GitHub; ArgoCD nằm sẵn bên trong Cluster sẽ tự động kéo về và áp dụng lên Kubernetes.

---

## 2. Kiến thức cốt lõi

### 2.1. Push-based (Truyền thống) vs Pull-based GitOps (ArgoCD)

```text
[ Cách truyền thống (Push) ]
  Dev ──▶ GitHub ──▶ CI Server (GitHub Actions) ──(kubectl apply)──▶ K8s Cluster
                     (CI phải cầm quyền Admin K8s!)

[ Cách GitOps với ArgoCD (Pull) ]
  Dev ──▶ git push ──▶ GitHub Repo (YAML / Helm)
                              ▲
                              │ (ArgoCD tự kiểm tra thay đổi mỗi 3 phút / Webhook)
                       ┌──────┴─────────────────────────────┐
                       │  ArgoCD (chạy bên trong K8s)       │
                       │   └── Tự đồng bộ vào các Namespace │
                       └────────────────────────────────────┘
```

### 2.2. Hai trạng thái quan trọng nhất trên ArgoCD Dashboard

| Trạng thái | Giá trị | Ý nghĩa |
| :--- | :--- | :--- |
| **`Sync Status`**<br>*(So sánh Git vs Cluster)* | **`Synced`** | Tài nguyên đang chạy trên Cluster giống hệt 100% trên Git |
| | **`OutOfSync`** | Trên Git có commit mới chưa sync, hoặc ai đó vừa sửa tay trên Cluster khác với Git |
| **`Health Status`**<br>*(Sức khoẻ thực tế)* | **`Healthy`** | Toàn bộ Pod `Running & Ready`, Service có Endpoint, Ingress hoạt động |
| | **`Progressing`** | Đang trong quá trình Rolling Update / khởi tạo Pod |
| | **`Degraded`** | Pod bị lỗi (`CrashLoopBackOff`, `ImagePullBackOff`, fail probe...) |

### 2.3. Hai cơ chế tự động hoá quyền lực (`Automated Sync`)
* **`selfHeal: true` (Tự chữa lệch cấu hình):** Nếu ai đó lén chạy tay `kubectl scale` hoặc xoá mất một Service trên Cluster làm lệch với Git $\rightarrow$ ArgoCD tự động ghi đè lại về đúng trạng thái trên Git trong vài giây!
* **`prune: true` (Tự dọn tài nguyên thừa):** Khi bạn xoá một file YAML khỏi Git và `git push` $\rightarrow$ ArgoCD tự động xoá luôn tài nguyên tương ứng trên Cluster để không sót rác.

---

## 3. Giải phẫu cấu hình `Application` YAML của ArgoCD

ArgoCD định nghĩa một CRD (Custom Resource Definition) tên là **`Application`** để nối **1 thư mục trên Git** với **1 Namespace trên Cluster**:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd                  # Application luôn khai báo nằm trong namespace của ArgoCD
  finalizers:
    - resources-finalizer.argocd.argoproj.io  # Khi xoá Application, tự xoá sạch Pod/Svc nó đã tạo
spec:
  project: default

  # 1. NGUỒN (Git Repository chứa YAML hoặc Helm Chart)
  source:
    repoURL: https://github.com/argoproj/argocd-example-apps.git
    targetRevision: HEAD             # Nhánh (main/HEAD) hoặc Tag Git muốn theo dõi
    path: guestbook                  # Thư mục con bên trong repo

  # 2. ĐÍCH (Triển khai lên cụm & namespace nào)
  destination:
    server: https://kubernetes.default.svc  # Chính cụm K8s nơi ArgoCD đang chạy
    namespace: guestbook

  # 3. CHÍNH SÁCH ĐỒNG BỘ
  syncPolicy:
    automated:
      prune: true                    # Xoá file trên Git -> Tự xoá trên Cluster
      selfHeal: true                 # Sửa tay trên Cluster -> Tự ép về giống Git
    syncOptions:
      - CreateNamespace=true         # Tự tạo namespace đích nếu chưa tồn tại
```

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

*(Mẹo trước khi bắt đầu: Nếu cụm của bạn vẫn còn namespace `mini-app` từ Bài 19 và muốn nhẹ RAM hơn, bạn có thể dọn trước bằng `kubectl delete ns mini-app`. Nếu dùng **Windows**, hãy mở **Git Bash** để chạy được `base64 -d` giống hệt macOS).*

### Bước 1: Cài đặt ArgoCD lên Cluster
Tạo namespace `argocd` và áp dụng manifest cài đặt chính thức (thêm `--server-side --force-conflicts` để tránh lỗi giới hạn kích thước annotation CRD trên Kubernetes mới):

```bash
kubectl create namespace argocd

kubectl apply --server-side --force-conflicts -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Chờ khoảng 1–2 phút cho toàn bộ các Pod hệ thống của ArgoCD (`argocd-server`, `argocd-repo-server`, `argocd-application-controller`, `argocd-redis`...) lên `Running`:
```bash
kubectl get pods -n argocd -w
```
*(Khi tất cả đã `Running` và cột `READY` đạt `1/1`, nhấn `Ctrl + C`)*.

---

### Bước 2: Lấy mật khẩu và mở Giao diện Web (Dashboard) ArgoCD
1. Lấy mật khẩu đăng nhập mặc định cho tài khoản `admin` (được lưu sẵn trong Secret):
   ```bash
   kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
   ```
   *(Lưu lại chuỗi mật khẩu in ra màn hình).*

2. Mở cổng truy cập giao diện Web từ máy tính (mở ở một tab terminal riêng):
   ```bash
   kubectl port-forward svc/argocd-server -n argocd 8080:443
   ```
3. Mở trình duyệt truy cập **`https://localhost:8080`**:
   * Trình duyệt sẽ cảnh báo chứng chỉ tự ký HTTPS $\rightarrow$ Chọn *Nâng cao (Advanced)* $\rightarrow$ *Tiếp tục truy cập localhost*.
   * Đăng nhập với Username: **`admin`** và Password vừa lấy ở trên.

---

### Bước 3: Triển khai ứng dụng GitOps đầu tiên (`guestbook-app.yaml`)
Tạo file `20-argocd-gitops/guestbook-app.yaml` theo mẫu `Application` ở mục 3 (đang trỏ vào repo mẫu công khai `argocd-example-apps` của ArgoCD, nhánh `HEAD`, thư mục `guestbook`), sau đó apply:

```bash
kubectl apply -f 20-argocd-gitops/guestbook-app.yaml
```

Kiểm tra trên terminal và trên Web UI (`https://localhost:8080`):
```bash
kubectl get applications -n argocd
kubectl get all -n guestbook
```
👉 **Trên giao diện Web ArgoCD:** Nhấp vào thẻ **`guestbook`**, bạn sẽ thấy **toàn bộ sơ đồ cây tài nguyên trực quan** (`Service` $\rightarrow$ `Deployment` $\rightarrow$ `ReplicaSet` $\rightarrow$ `Pod`), trạng thái **`Synced`** và **`Healthy`** màu xanh lá!

---

### Bước 4: Thử thách `selfHeal` (Chống sửa tay trái phép trên Cluster)
Hãy thử đóng vai một người vào cụm chỉnh tay số lượng Pod lên `3` (trong khi file trên Git chỉ khai báo `1`):
```bash
kubectl scale deployment guestbook-ui -n guestbook --replicas=3
kubectl get pods -n guestbook -w
```
👉 **Quan sát hiện tượng kỳ diệu:**
* 2 Pod mới vừa kịp nhú lên thì trong vài giây, **ArgoCD lập tức phát hiện Cluster đang bị lệch so với Git** (`OutOfSync`) và **tự động ép số `replicas` quay trở về đúng `1`** như trên Git!

---

### Bước 5: Thử nghiệm với chính GitHub Repository của bạn (Tuỳ chọn nâng cao)
Bạn có thể biến chính repo `learn-k8s` (`https://github.com/leducphananh/learn-k8s.git`) thành nguồn GitOps của mình:
1. Tạo một thư mục nhỏ `20-argocd-gitops/my-app/` chứa một file `deployment.yaml` (ví dụ `nginx:alpine`, `replicas: 1`) rồi `git add`, `git commit`, `git push` lên GitHub.
   *(Lưu ý: Nếu repo GitHub của bạn đang để **Private**, vào giao diện Web ArgoCD $\rightarrow$ **Settings** $\rightarrow$ **Repositories** $\rightarrow$ **Connect Repo**, nhập URL repo cùng GitHub Personal Access Token trước khi tạo Application).*
2. Tạo một `Application` mới trỏ `repoURL` về `https://github.com/leducphananh/learn-k8s.git`, `targetRevision: main`, `path: 20-argocd-gitops/my-app`.
3. Thử sửa `replicas: 1` thành `replicas: 3` trên máy rồi `git push` $\rightarrow$ Vào ArgoCD UI bấm **Refresh** (hoặc chờ 3 phút) sẽ thấy Cluster tự nhân bản lên 3 Pod mà bạn không hề gõ bất kỳ lệnh `kubectl apply` nào!

---

### Bước 6: Dọn dẹp tài nguyên sau khi học xong
1. Xoá `Application` (nhờ có `finalizers` trong YAML, toàn bộ Deployment/Service/Pod trong namespace `guestbook` sẽ tự động bị xoá sạch theo):
   ```bash
   kubectl delete -f 20-argocd-gitops/guestbook-app.yaml
   kubectl delete namespace guestbook --ignore-not-found
   ```
2. *(Tuỳ chọn)* Gỡ bỏ ArgoCD nếu muốn Cluster gọn nhẹ hoàn toàn:
   ```bash
   kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml --ignore-not-found
   kubectl delete namespace argocd
   ```

Xác nhận lại trạng thái:
```bash
kubectl get ns
```

---

## 5. Bảng tra cứu lệnh ArgoCD & GitOps

*(Nếu muốn điều khiển ArgoCD bằng dòng lệnh thay vì Web UI, có thể cài thêm CLI qua `brew install argocd`).*

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem các `Application` đang được ArgoCD quản lý | `kubectl get applications -n argocd` (viết tắt: `kubectl get app -n argocd`) |
| Xem chi tiết trạng thái Sync / lỗi kết nối Git | `kubectl describe app <tên-app> -n argocd` |
| Lấy mật khẩu `admin` ban đầu | `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" \| base64 -d; echo` |
| Mở giao diện Web Dashboard (`https://localhost:8080`) | `kubectl port-forward svc/argocd-server -n argocd 8080:443` |
| *(CLI)* Đăng nhập ArgoCD CLI | `argocd login localhost:8080 --insecure` |
| *(CLI)* Ép đồng bộ ngay không cần chờ 3 phút | `argocd app sync <tên-app>` |
| *(CLI)* Xem khác biệt giữa Git và Cluster | `argocd app diff <tên-app>` |
