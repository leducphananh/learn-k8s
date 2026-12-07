# Bài 21: Quản Trị & Giám Sát Cụm — k9s, Rancher & Prometheus/Grafana

Ở các bài trước, bạn đã biết cách triển khai ứng dụng, tự động scale (`HPA`), đóng gói (`Helm`) và tự động đồng bộ từ Git (`ArgoCD`). Tài liệu này giới thiệu bộ công cụ thực chiến giúp bạn **vận hành và quan sát sức khoẻ toàn cụm Kubernetes**: **`k9s`** (quản trị siêu tốc qua Terminal), kiến trúc **`Rancher`** (quản trị đa cụm doanh nghiệp) và **`Prometheus + Grafana`** (giám sát chỉ số & vẽ biểu đồ).

---

## 1. Đặt vấn đề: Khi cụm lớn lên, `kubectl` thuần thôi là chưa đủ

1. **Thao tác chậm khi quản lý nhiều Namespace & Pod:**  
   Gõ lặp đi lặp lại `kubectl get pods -n ...`, copy tên Pod dài ngoằng, rồi gõ `kubectl logs ...`, `kubectl describe ...` tốn rất nhiều thời gian.
2. **Quản lý nhiều cụm cùng lúc (AWS + GCP + On-Premise):**  
   Khi công ty có 5–10 Cluster cho nhiều phòng ban, việc cấp quyền, quản lý user và theo dõi tập trung cần một giao diện Web thống nhất.
3. **"Mù" lịch sử tài nguyên:**  
   `kubectl top pods` chỉ cho biết CPU/RAM **ngay tại giây phút hiện tại** — không thể biết 3 giờ sáng qua Pod có bị tăng vọt RAM rồi sập `OOMKilled` hay không.

👉 **Giải pháp thực tế:**
* Dùng **`k9s`** để thao tác, xem log, exec vào Pod nhanh gấp 10 lần `kubectl`.
* Hiểu kiến trúc **`Rancher`** để quản trị tập trung nhiều cụm Kubernetes ở quy mô doanh nghiệp.
* Cài **`Prometheus + Grafana`** để thu thập lịch sử CPU/RAM/Network, vẽ Dashboard và bắn cảnh báo tự động.

---

## 2. Kiến thức cốt lõi

### 2.1. Công cụ quản trị: `k9s` vs `Rancher`

| Tiêu chí | `k9s` | `Rancher` |
| :--- | :--- | :--- |
| **Loại công cụ** | Terminal UI (chạy trên máy cá nhân) | Nền tảng Web quản trị đa cụm (Enterprise) |
| **Tài nguyên tiêu tốn trên Cluster** | **0 MB** (chỉ đọc `~/.kube/config` máy bạn) | Nặng (cài thành cụm quản lý riêng) |
| **Điểm mạnh nhất** | Thao tác phím tắt siêu nhanh (`log`, `exec`, `describe`, `yaml`) | Tạo/nâng cấp nhiều Cluster (EKS, GKE, RKE2), phân quyền RBAC công ty, App Catalog |
| **Khi nào dùng?** | **Hằng ngày** (Dev & DevOps cá nhân) | Quản trị hạ tầng nhiều cụm cho cả công ty |

#### Kiến trúc Multi-Cluster của `Rancher`:
```text
                    [ Rancher Management Server ]
                    (Web UI + RBAC + App Catalog)
                       │                   │
       (cattle-cluster-agent)       (cattle-cluster-agent)
                       ▼                   ▼
            [ Cluster 1: AWS EKS ]   [ Cluster 2: On-Premise ]
            (Production Apps)        (Dev / Staging Apps)
```
* Thay vì mỗi Cluster một kiểu phân quyền riêng, bạn cài **1 Rancher Server trung tâm**, sau đó kết nối các cụm ứng dụng (Downstream Clusters) vào thông qua một agent nhỏ để quản lý tập trung từ một màn hình Web.
* Trên máy Mac cá nhân (OrbStack), chạy cả Rancher Server sẽ khá nặng RAM — nên ta dùng **`k9s` + ArgoCD UI + Grafana** để làm việc hằng ngày, còn nắm chắc mô hình Rancher để sẵn sàng khi đi làm tại doanh nghiệp.

---

### 2.2. Giám sát hệ thống: `Prometheus` & `Grafana` (`kube-prometheus-stack`)

```text
  [ Các mục tiêu cần đo (Targets) ]
   ├── Node Exporter (DaemonSet - đo CPU/RAM/Disk từng máy chủ Node)
   ├── kube-state-metrics (đo trạng thái Pod, Deployment, RestartCount...)
   └── App của bạn (endpoint /metrics)
            ▲
            │  (1. Prometheus định kỳ 15-30s tự đi kéo dữ liệu - Pull/Scrape)
            │
  [ Prometheus Server ]  ──▶  [ Alertmanager ] (Bắn cảnh báo ra Slack / Telegram / Email)
   (Lưu Time-Series DB)
            ▲
            │  (2. Grafana dùng ngôn ngữ PromQL truy vấn dữ liệu để vẽ biểu đồ)
            │
     [ Grafana UI ]      ──▶  [ Dashboard trực quan trên trình duyệt ]
```

#### 4 mảnh ghép cốt lõi trong bộ `kube-prometheus-stack`:
1. **`Prometheus`:** Hệ thống thu thập chỉ số theo mô hình **Pull (Scrape)** — tự động gọi vào endpoint `/metrics` của các dịch vụ mỗi 15–30 giây và lưu vào cơ sở dữ liệu chuỗi thời gian (Time-Series DB).
2. **`Node Exporter` (`DaemonSet`):** Áp dụng đúng kiến thức `DaemonSet` ở Bài 17 — chạy đúng 1 Pod trên mỗi Node để đo CPU, RAM, ổ cứng, mạng của máy chủ đó.
3. **`kube-state-metrics`:** Lắng nghe Kubernetes API để biến trạng thái tài nguyên (có bao nhiêu Pod đang `Pending`, bao nhiêu Pod bị `OOMKilled`, số lần restart...) thành chỉ số số học cho Prometheus đọc.
4. **`Grafana`:** Giao diện Web giúp vẽ biểu đồ từ dữ liệu Prometheus, đi kèm hàng chục **Dashboard Kubernetes dựng sẵn** rất đẹp.

---

## 3. Giải phẫu cấu hình giám sát (`ServiceMonitor` & Helm Values)

Khi dùng **Helm** (`kube-prometheus-stack`), bạn tuỳ biến thông số bằng file `values` (như Bài 18), và khi muốn Prometheus tự thu thập chỉ số từ ứng dụng Backend của chính bạn, bạn dùng tài nguyên CRD tên là **`ServiceMonitor`**:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: backend-monitor
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: backend            # Tìm Service có nhãn app=backend
  namespaceSelector:
    matchNames:
      - mini-app              # Trong namespace mini-app
  endpoints:
    - port: http              # Tên port trong Service
      path: /metrics          # Đường dẫn trả về metrics của app (thư viện prom-client...)
      interval: 15s           # Thu thập mỗi 15 giây
```

---

## 4. Hướng dẫn thực hành từng bước (trên OrbStack macOS)

*(Kiểm tra thực tế: Máy của bạn đã cài sẵn **`k9s`** và **`helm`**, đồng thời trên cụm đang chạy sẵn `argocd` và `ingress-nginx` nên bạn sẽ thấy dữ liệu thật ngay khi mở công cụ!)*

### Phần A: Làm chủ `k9s` (Thao tác Kubernetes qua Terminal UI)

#### Bước 1: Mở `k9s` và thực hành phím tắt vàng
Gõ ngay trong terminal:
```bash
k9s
```
Thử lần lượt các phím tắt sau ngay trong giao diện `k9s`:
1. **Chuyển nhanh loại tài nguyên:** Gõ `:` rồi gõ tên tài nguyên + `Enter` (ví dụ `:ns`, `:pod`, `:deploy`, `:svc`, `:sts`, `:ingress`).
2. **Lọc Namespace:** Khi đang ở danh sách `ns`, di chuyển phím mũi tên `↑`/`↓` vào `argocd` (hoặc `kube-system`), nhấn `Enter` để xem các Pod bên trong.
3. **Thao tác trên 1 Pod:** Di chuyển tới một Pod bất kỳ rồi thử:
   * Nhấn **`l`** (chữ L thường): Xem **Logs** trực tiếp (`Esc` để quay lại).
   * Nhấn **`d`**: Xem **`Describe`** (bảng Events ở cuối).
   * Nhấn **`y`**: Xem toàn bộ file **YAML** đang chạy trên cụm.
   * Nhấn **`s`**: Mở **Shell** (`sh`) vào thẳng bên trong Container (`exit` để thoát).
   * Nhấn **`/`**: Tìm kiếm/lọc nhanh theo tên.
   * Nhấn **`0`**: Xem lại tất cả các Namespace cùng lúc (`All`).
4. **Thoát `k9s`:** Gõ `:quit` rồi `Enter` (hoặc `Ctrl + C`).

---

### Phần B: Cài đặt & Khám phá `Prometheus + Grafana` bằng `Helm`

#### Bước 2: Cài đặt `kube-prometheus-stack` vào namespace `monitoring`
```bash
# 1. Thêm kho Helm chính thức của Prometheus Community
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# 2. Cài đặt toàn bộ bộ giám sát vào namespace monitoring
helm install prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace
```
*(Quá trình tải image và bật Pod mất khoảng 1–2 phút).*

#### Bước 3: Dùng chính `k9s` (hoặc `kubectl`) quan sát bộ giám sát vừa cài
Mở `k9s`, gõ `:pod` rồi chọn namespace `monitoring` (hoặc chạy `kubectl get pods,sts,ds -n monitoring`):
👉 **Nhìn thấy sự kết hợp của các bài học trước:**
* `prometheus-stack-prometheus-node-exporter-...` chạy dưới dạng **`DaemonSet`**!
* `prometheus-prometheus-stack-kube-prom-prometheus-0` chạy dưới dạng **`StatefulSet`**!
* `prometheus-stack-grafana-...` chạy dưới dạng **`Deployment`**!

#### Bước 4: Lấy mật khẩu và truy cập Dashboard **Grafana**
1. Lấy mật khẩu đăng nhập tài khoản `admin` (được lưu trong Secret):
   ```bash
   kubectl get secret -n monitoring prometheus-stack-grafana \
     -o jsonpath="{.data.admin-password}" | base64 --decode; echo
   ```
2. Mở Grafana trên trình duyệt máy Mac bằng **1 trong 2 cách**:
   * **Cách 1 (Độc quyền siêu tiện của OrbStack — không cần `port-forward`):**  
     Chạy `kubectl get svc -n monitoring prometheus-stack-grafana` lấy địa chỉ `CLUSTER-IP` rồi mở thẳng **`http://<CLUSTER-IP>`** trên trình duyệt!
   * **Cách 2 (Chuẩn chung mọi cụm K8s):**  
     ```bash
     kubectl port-forward -n monitoring svc/prometheus-stack-grafana 3000:80
     ```
     Mở trình duyệt tại **`http://localhost:3000`**.
3. Đăng nhập với Username: **`admin`** và Password vừa giải mã ở trên.

#### Bước 5: Xem biểu đồ tài nguyên thực tế trên Grafana
1. Ở menu bên trái Grafana, chọn **Dashboards**.
2. Gõ tìm và mở các Dashboard dựng sẵn cực kỳ hữu ích:
   * **`Kubernetes / Compute Resources / Cluster`**: Xem tổng CPU, RAM, Network toàn cụm OrbStack.
   * **`Kubernetes / Compute Resources / Namespace (Pods)`**: Chọn dropdown `namespace` sang **`argocd`** hoặc **`ingress-nginx`** hoặc **`monitoring`** để xem chính xác từng Pod đang ăn bao nhiêu MB RAM và % CPU theo thời gian!

---

### Bước 6: Dọn dẹp tài nguyên sau khi học xong
Gỡ Helm release `prometheus-stack` và dọn namespace `monitoring`:
```bash
helm uninstall prometheus-stack -n monitoring
kubectl delete namespace monitoring
```

*(Lưu ý: Helm không tự xoá các CRD do `kube-prometheus-stack` cài thêm. Nếu muốn xoá sạch hoàn toàn, chạy thêm)*:
```bash
kubectl delete crd alertmanagerconfigs.monitoring.coreos.com \
  alertmanagers.monitoring.coreos.com \
  podmonitors.monitoring.coreos.com \
  probes.monitoring.coreos.com \
  prometheusagents.monitoring.coreos.com \
  prometheuses.monitoring.coreos.com \
  prometheusrules.monitoring.coreos.com \
  scrapeconfigs.monitoring.coreos.com \
  servicemonitors.monitoring.coreos.com \
  thanosrulers.monitoring.coreos.com --ignore-not-found
```

*(Và nếu bạn đã hoàn thành toàn bộ khoá học, có thể dọn luôn `argocd` và `ingress-nginx` để đưa Cluster về trạng thái trống hoàn toàn)*:
```bash
# kubectl delete ns argocd ingress-nginx
```

---

## 5. Bảng tra cứu phím tắt `k9s` & lệnh Monitoring

| Công cụ / Mục đích | Phím tắt / Câu lệnh |
| :--- | :--- |
| **(`k9s`)** Chuyển đổi nhanh loại tài nguyên | `:` + tên (`pod`, `deploy`, `svc`, `ns`, `ing`, `pvc`, `ds`) |
| **(`k9s`)** Xem Log / Describe / YAML / Shell của Pod | `l` (Logs) / `d` (Describe) / `y` (YAML) / `s` (Shell) |
| **(`k9s`)** Lọc tìm nhanh / Xem toàn bộ Namespace | `/` (Search) / `0` (All Namespaces) |
| **(`k9s`)** Xoá tài nguyên đang chọn / Thoát `k9s` | `Ctrl + D` (Delete) / `:quit` |
| **(`Grafana`)** Lấy mật khẩu admin mặc định | `kubectl get secret -n monitoring prometheus-stack-grafana -o jsonpath="{.data.admin-password}" \| base64 --decode; echo` |
| **(`Grafana`)** Mở cổng localhost:3000 | `kubectl port-forward -n monitoring svc/prometheus-stack-grafana 3000:80` |
| **(`Prometheus`)** Mở giao diện kiểm tra Targets & PromQL | `kubectl port-forward -n monitoring svc/prometheus-stack-kube-prom-prometheus 9090:9090` |
