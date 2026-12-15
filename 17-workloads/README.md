# Bài 17: Các Workload Chuyên Biệt — StatefulSet, Job, CronJob & DaemonSet

Trong các bài trước, bạn đã dùng `Deployment` cho hầu hết ứng dụng. Tuy nhiên, không phải thứ gì trong Kubernetes cũng dùng `Deployment`. Tài liệu này giải thích 4 loại Workload chuyên biệt còn lại (**StatefulSet**, **Job**, **CronJob**, **DaemonSet**) và khi nào cần dùng đúng loại cho từng bài toán thực tế.

---

## 1. Đặt vấn đề: Khi nào `Deployment` "bó tay"?

`Deployment` được thiết kế cho các ứng dụng **Stateless** (không lưu trạng thái riêng từng Pod, như Web server, REST API): mọi Pod giống hệt nhau, mang tên ngẫu nhiên (`web-78f9-abc`), có thể bật tắt đồng loạt không cần thứ tự.

Nhưng ở thực tế, bạn sẽ gặp 3 bài toán mà `Deployment` không giải quyết được:

1. **Chạy cụm Database / Message Queue (PostgreSQL Primary-Replica, Kafka, Redis Cluster):**
   * Cần biết chính xác Pod nào là `db-0` (Primary), Pod nào là `db-1` (Replica).
   * Mỗi Pod **bắt buộc phải giữ 1 ổ đĩa PVC riêng biệt** (không được dùng chung 1 PVC).
   * Cần khởi động và tắt theo đúng thứ tự (`0` trước rồi mới tới `1`).
   $\rightarrow$ Cần **`StatefulSet`**.
2. **Chạy tác vụ chạy 1 lần rồi thoát (DB Migration) hoặc chạy theo lịch hẹn (Backup lúc 2h sáng):**
   * Với `Deployment`, nếu container chạy xong script và thoát thành công (exit code `0`), K8s lại tưởng nó chết và **khởi động lại vô tận**!
   $\rightarrow$ Cần **`Job`** và **`CronJob`**.
3. **Chạy Agent thu thập log / giám sát phần cứng trên TẤT CẢ các máy chủ Node:**
   * Với `Deployment` đặt `replicas: 3` trên cụm có 3 Node, Scheduler hoàn toàn có thể xếp cả 3 Pod vào cùng Node 1, để trống Node 2 và Node 3.
   $\rightarrow$ Cần **`DaemonSet`**.

---

## 2. Kiến thức cốt lõi

### 2.1. `StatefulSet` (Dành cho ứng dụng có trạng thái - Stateful)

So với `Deployment`, `StatefulSet` có **3 điểm khác biệt vàng**:

```text
  [ Deployment ]                           [ StatefulSet + Headless Service ]
  ├── web-5499c6768-lrscz                  ├── web-sts-0  ──▶ [ PVC: www-web-sts-0 ]
  ├── web-5499c6768-w76vl                  └── web-sts-1  ──▶ [ PVC: www-web-sts-1 ]
  (Tên ngẫu nhiên, dùng chung cấu hình)    (Tên cố định, mỗi Pod 1 ổ đĩa riêng)
```

1. **Định danh mạng cố định (Sticky Identity):**
   * Các Pod được đánh số thứ tự cố định từ `0` đến `N-1`: `web-sts-0`, `web-sts-1`, `web-sts-2`...
   * Khi đi kèm **Headless Service** (`clusterIP: None`), mỗi Pod có luôn một **tên miền DNS riêng cố định**:
     * `web-sts-0.<tên-headless-service>`
     * `web-sts-1.<tên-headless-service>`
   * Nếu `web-sts-0` bị chết, Pod mọc lại vẫn mang đúng tên `web-sts-0` và giữ nguyên tên miền DNS đó.
2. **Ổ đĩa riêng cho từng Pod (`volumeClaimTemplates`):**
   * Thay vì gắn chung 1 PVC, `StatefulSet` khai báo **khuôn mẫu PVC**. Khi tạo `web-sts-0`, K8s tự sinh riêng `www-web-sts-0`; khi tạo `web-sts-1`, K8s tự sinh riêng `www-web-sts-1`.
   * Nếu `web-sts-0` chết và được tạo lại, nó sẽ **tự nối lại vào đúng ổ đĩa `www-web-sts-0` cũ** chứa dữ liệu của riêng nó.
3. **Khởi tạo & Xoá tuần tự (Ordered):**
   * Tạo mới: Tạo `0` $\rightarrow$ đợi `0` thành `Running & Ready` $\rightarrow$ mới tạo `1`.
   * Thu nhỏ (Scale down) / Xoá: Xoá ngược từ số lớn về `0` (`1` xoá trước rồi mới tới `0`).

> 💡 **Ẩn dụ dễ nhớ:**
> * **`Deployment`** giống **nhân viên giao hàng mặc đồng phục giống nhau**: ai giao đơn nào cũng được, nghỉ việc thì tuyển người mới tên khác thay vào.
> * **`StatefulSet`** giống **cầu thủ đá bóng có số áo cố định (`0`, `1`, `2`) và tủ đồ riêng**: cầu thủ số `0` luôn dùng tủ đồ số `0` và đứng đúng vị trí số `0`.

---

### 2.2. `Job` & `CronJob` (Tác vụ chạy 1 lần & Tác vụ định kỳ)

* **`Job`:**
  * Tạo ra 1 (hoặc nhiều) Pod để thực hiện một công việc hữu hạn (ví dụ: chạy script migration DB, xuất báo cáo).
  * Khi container thoát với **Exit Code `0`**, Pod chuyển sang trạng thái **`Completed`** và **dừng hẳn**, K8s không bật lại nữa.
  * Nếu container thoát với mã lỗi khác `0`, `Job` sẽ thử chạy lại tối đa theo số lần `backoffLimit` (mặc định 6 lần).
  * *Lưu ý bắt buộc:* `restartPolicy` trong Job chỉ được đặt là **`Never`** hoặc **`OnFailure`** (không được dùng mặc định `Always`).
* **`CronJob`:**
  * Là bộ hẹn giờ (giống `crontab` của Linux) tự động tạo ra các `Job` theo lịch biểu 5 trường:
    ```text
    ┌───────────── phút (0 - 59)
    │ ┌───────────── giờ (0 - 23)
    │ │ ┌───────────── ngày trong tháng (1 - 31)
    │ │ │ ┌───────────── tháng (1 - 12)
    │ │ │ │ ┌───────────── ngày trong tuần (0 - 6, Chủ nhật = 0)
    │ │ │ │ │
    * * * * *
    ```
  * Ví dụ: `*/1 * * * *` (mỗi 1 phút chạy 1 lần), `0 2 * * *` (2 giờ sáng hằng ngày).
  * **`concurrencyPolicy`:** Quy định khi Job cũ chưa chạy xong mà đã tới giờ chạy Job mới: `Allow` (chạy song song), `Forbid` (bỏ qua lượt mới), `Replace` (huỷ Job cũ, chạy Job mới).

---

### 2.3. `DaemonSet` (Chạy đúng 1 Pod trên mỗi Node)

* Đảm bảo **mọi Worker Node trong Cluster luôn chạy đúng 1 bản sao Pod** của DaemonSet đó.
* Khi bạn gắn thêm 1 máy chủ Node mới vào Cluster $\rightarrow$ K8s tự động cài ngay Pod lên Node mới. Khi rút Node ra $\rightarrow$ Pod tự biến mất theo.
* **Ứng dụng thực tế:** Thu thập log hệ thống (Fluentd, Promtail), giám sát CPU/RAM máy chủ (Prometheus Node Exporter), plugin mạng (Calico, Cilium).

---

### 2.4. Bảng tổng hợp so sánh 5 loại Workload

| Workload | Mục đích chính | Khi Container thoát (`exit 0`) | Gắn ổ đĩa PVC | Trường hợp thực tế |
| :--- | :--- | :--- | :--- | :--- |
| **`Deployment`** | App không lưu trạng thái (Stateless) | Tự bật lại (`Always`) | Không có hoặc dùng chung | Web server, REST API, Microservices |
| **`StatefulSet`** | App cần định danh & dữ liệu riêng | Tự bật lại (`Always`) | Mỗi Pod tự có **PVC riêng** | PostgreSQL, MySQL, Redis, Kafka |
| **`Job`** | Tác vụ chạy đến khi xong | Dừng ở `Completed` | Tuỳ chọn | DB Migration, import dữ liệu, batch job |
| **`CronJob`** | Tác vụ chạy lặp lại theo lịch | Tạo `Job` mới theo lịch | Tuỳ chọn | Backup DB mỗi đêm, gửi email định kỳ |
| **`DaemonSet`** | Chạy **1 Pod / 1 Node** | Tự bật lại (`Always`) | Thường gắn `hostPath` | Thu thập log Node, monitoring agent |

---

## 3. Giải phẫu cấu hình YAML

### 3.1. Cấu hình đặc thù của `StatefulSet` + Headless Service
```yaml
# 1. Headless Service: Đặt clusterIP: None để tạo DNS riêng cho từng Pod (pod-0.service, pod-1.service)
apiVersion: v1
kind: Service
metadata:
  name: web-headless
spec:
  clusterIP: None          # <-- Điểm làm nên Headless Service (không tạo IP ảo chung)
  selector:
    app: web-sts
  ports:
    - port: 80
---
# 2. StatefulSet
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web-sts
spec:
  serviceName: web-headless  # <-- Bắt buộc liên kết với Headless Service ở trên
  replicas: 2
  selector:
    matchLabels:
      app: web-sts
  template:
    metadata:
      labels:
        app: web-sts
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: www                    # Trùng tên với volumeClaimTemplates bên dưới
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:                    # <-- Khuôn mẫu tự sinh PVC riêng cho từng Pod
    - metadata:
        name: www
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

### 3.2. Cấu hình đặc thù của `CronJob`
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello-cron
spec:
  schedule: "*/1 * * * *"               # Chạy mỗi phút 1 lần
  concurrencyPolicy: Forbid             # Không chạy đè nếu lượt trước chưa xong
  successfulJobsHistoryLimit: 3         # Chỉ giữ lại lịch sử 3 Job thành công gần nhất
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure      # Bắt buộc: Never hoặc OnFailure
          containers:
            - name: hello
              image: busybox:1.36
              command: ["sh", "-c", "date; echo Hello from CronJob!"]
```

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

Bạn hãy tạo các file YAML trong thư mục `17-workloads/` và thực hành lần lượt 3 phần dưới đây:

### Phần A: Thực hành `Job` và `CronJob`

#### Bước 1: Thử nghiệm `Job` (`17-workloads/job-demo.yaml`)
Tạo file `17-workloads/job-demo.yaml`:
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: count-job
spec:
  backoffLimit: 3
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: counter
          image: busybox:1.36
          command: ['sh', '-c', 'for i in 1 2 3 4 5; do echo "Step $i"; sleep 1; done']
```

Apply và theo dõi:
```bash
kubectl apply -f 17-workloads/job-demo.yaml
kubectl get pods -l job-name=count-job -w
```
*(Sau khi nhấn `Ctrl + C`, chạy `kubectl get jobs,pods` để xem trạng thái hoàn tất của cả Job và Pod).*
👉 **Quan sát:** Sau 5 giây, Pod chuyển từ `Running` sang **`Completed`**, `COMPLETIONS` của Job là **`1/1`**, và Pod **không tự khởi động lại nữa**.
Xem log kết quả:
```bash
kubectl logs job/count-job
```
Dọn dẹp Job vừa test:
```bash
kubectl delete -f 17-workloads/job-demo.yaml
```

#### Bước 2: Thử nghiệm `CronJob` (`17-workloads/cronjob-demo.yaml`)
Tạo file `17-workloads/cronjob-demo.yaml` theo mẫu CronJob ở mục 3.2 (chạy mỗi 1 phút `*/1 * * * *`), sau đó apply:
```bash
kubectl apply -f 17-workloads/cronjob-demo.yaml
kubectl get cronjobs
```
Đợi 1–2 phút rồi kiểm tra:
```bash
kubectl get jobs,pods
```
👉 **Quan sát:** Cứ mỗi phút, Kubernetes tự tạo ra 1 `Job` mới và 1 `Pod` mới chạy xong rồi `Completed`.
Xoá CronJob ngay sau khi thấy chạy thành công để không sinh thêm Job mỗi phút:
```bash
kubectl delete -f 17-workloads/cronjob-demo.yaml
```

---

### Phần B: Thực hành `StatefulSet` (Định danh cố định & PVC riêng)

#### Bước 3: Tạo file `17-workloads/statefulset-demo.yaml`
Copy cấu hình `Headless Service` + `StatefulSet` từ mục 3.1 vào file `17-workloads/statefulset-demo.yaml` rồi chạy:
```bash
kubectl apply -f 17-workloads/statefulset-demo.yaml
kubectl get pods -l app=web-sts -w
```
👉 **Quan sát thứ tự khởi tạo:** `web-sts-0` chạy xong (`1/1 Running`) thì `web-sts-1` mới bắt đầu được tạo!

Kiểm tra danh sách PVC đã được tự động sinh ra:
```bash
kubectl get pvc,pv
```
👉 **Quan sát:** Có **2 PVC tách biệt** tên là `www-web-sts-0` và `www-web-sts-1`!

#### Bước 4: Ghi dữ liệu khác nhau vào 2 Pod và gọi qua DNS riêng
```bash
# Ghi nội dung riêng vào Pod 0 và Pod 1
kubectl exec web-sts-0 -- sh -c 'echo "Day la Pod 0" > /usr/share/nginx/html/index.html'
kubectl exec web-sts-1 -- sh -c 'echo "Day la Pod 1" > /usr/share/nginx/html/index.html'

# Chạy 1 Pod tạm để test gọi thẳng DNS riêng của từng Pod trong StatefulSet
kubectl run test-dns --rm -it --image=curlimages/curl --restart=Never -- sh -c "
  curl -s http://web-sts-0.web-headless
  curl -s http://web-sts-1.web-headless
"
```
👉 **Kết quả:** Trả về đúng `"Day la Pod 0"` và `"Day la Pod 1"` theo đúng từng tên miền riêng!

#### Bước 5: Thử xoá `web-sts-0` để kiểm chứng giữ đúng danh tính & dữ liệu
```bash
kubectl delete pod web-sts-0
kubectl get pods -l app=web-sts -w
```
Khi `web-sts-0` mọc lại (`1/1 Running`), kiểm tra lại nội dung trang web của nó:
```bash
kubectl exec web-sts-0 -- cat /usr/share/nginx/html/index.html
```
👉 **Kết quả:** Vẫn là `"Day la Pod 0"` — vì `web-sts-0` mới mọc lại đã tự gắn lại đúng ổ đĩa `www-web-sts-0` cũ!

#### Bước 6: Dọn dẹp `StatefulSet` (⚠️ Lưu ý cực kỳ quan trọng!)
```bash
kubectl delete -f 17-workloads/statefulset-demo.yaml
kubectl get pvc
```
👉 **Chú ý thực tế:** Khi xoá `StatefulSet`, **các PVC (`www-web-sts-0`, `www-web-sts-1`) vẫn còn nguyên chứ KHÔNG tự xoá theo**! Đây là cơ chế an toàn của Kubernetes để tránh việc xoá nhầm StatefulSet làm mất sạch dữ liệu Database.  
Để dọn dẹp hoàn toàn sau thực hành, bạn cần chạy thêm lệnh xoá PVC:
```bash
kubectl delete pvc www-web-sts-0 www-web-sts-1
```

---

### Phần C: Thực hành `DaemonSet` (Chạy trên từng Node)

#### Bước 7: Tạo file `17-workloads/daemonset-demo.yaml`
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      containers:
        - name: agent
          image: busybox:1.36
          command: ['sh', '-c', 'echo "Agent running on node"; sleep 3600']
```

Apply và kiểm tra:
```bash
kubectl apply -f 17-workloads/daemonset-demo.yaml
kubectl get daemonsets
kubectl get pods -l app=node-agent -o wide
```
👉 Trên cụm local 1 Node (như `orbstack` trên macOS hoặc `docker-desktop` trên Windows), bạn sẽ thấy cột `DESIRED = 1, CURRENT = 1`. Nếu sau này bạn làm việc trên cụm Production có 10 Worker Nodes, `DaemonSet` sẽ tự động trải đều đúng **10 Pod** trên cả 10 Nodes mà không cần đặt `replicas`.

Dọn dẹp `DaemonSet`:
```bash
kubectl delete -f 17-workloads/daemonset-demo.yaml
```

Xác nhận lại Cluster đã sạch sẽ hoàn toàn:
```bash
kubectl get all,pvc,pv
```

---

## 5. Bảng tra cứu lệnh `kubectl` với Workloads

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem StatefulSets / Jobs / CronJobs / DaemonSets | `kubectl get sts,jobs,cj,ds` |
| Xem log của Job | `kubectl logs job/<tên-job>` |
| Kích hoạt chạy thử ngay 1 CronJob mà không đợi tới giờ | `kubectl create job --from=cronjob/<tên-cj> test-run` |
| Tạm dừng (Suspend) không cho CronJob chạy tiếp | `kubectl patch cronjob <tên-cj> -p '{"spec":{"suspend":true}}'` |
| Tăng/giảm số lượng Pod của StatefulSet | `kubectl scale sts <tên-sts> --replicas=3` |
| Xoá toàn bộ PVC sinh ra từ StatefulSet | `kubectl delete pvc -l app=<nhãn-app>` |
