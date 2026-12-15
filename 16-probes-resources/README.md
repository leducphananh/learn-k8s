# Bài 16: Kiểm Tra Sức Khoẻ (Probes) & Giới Hạn Tài Nguyên (Resources)

Ở các bài trước, bạn đã biết cách triển khai `Deployment`, mở mạng với `Service`/`Ingress`, và gắn ổ đĩa `PVC`. Tài liệu này giải thích cách bảo vệ ứng dụng chạy ổn định ở môi trường Production thông qua **Probes** (tự động phát hiện app treo/chưa sẵn sàng) và **Resources** (quản lý CPU/RAM, tránh một Pod làm sập cả Node).

---

## 1. Đặt vấn đề: Tại sao Pod `Running` vẫn gây sập hệ thống?

Khi chạy thực tế, bạn sẽ gặp 2 bài toán "chết người" mà `Deployment` mặc định không tự xử lý được:

1. **Pod báo `Running` nhưng thực chất không phục vụ được:**
   * **Tình huống A (Chậm khởi động):** App Java/Node.js mất 15 giây mới load xong cache và nối được Database, nhưng ngay giây thứ 1 khi container vừa bật, Service đã đẩy traffic của người dùng vào $\rightarrow$ Khách hàng bị lỗi **`502 Bad Gateway`**.
   * **Tình huống B (Treo ngầm - Deadlock):** Tiến trình web vẫn chạy (container không thoát nên Pod vẫn xanh `Running`), nhưng code bị kẹt deadlock không phản hồi request nào nữa.
2. **Hiệu ứng "Hàng xóm ồn ào" (Noisy Neighbor):**
   * Một Pod bị lỗi rò rỉ bộ nhớ (Memory Leak) hoặc chạy vòng lặp vô tận ngốn hết 100% RAM/CPU của Node $\rightarrow$ Kéo sập toàn bộ các Pod quan trọng khác đang chạy chung trên Node đó.

👉 **Giải pháp của Kubernetes:**
* Dùng **`Probes`** để K8s chủ động "khám sức khoẻ" ứng dụng bên trong container định kỳ.
* Dùng **`resources` (`requests` & `limits`)** để đặt mức tối thiểu và mức trần CPU/RAM cho từng container.

---

## 2. Kiến thức cốt lõi

### 2.1. Ba loại Probe trong Kubernetes

`kubelet` trên Node sẽ định kỳ gửi tín hiệu kiểm tra vào Container theo 3 vai trò khác nhau:

| Loại Probe | Câu hỏi K8s đặt ra | Điều gì xảy ra khi **THẤT BẠI (Fail)**? | Khi nào nên dùng? |
| :--- | :--- | :--- | :--- |
| **`startupProbe`** | *"App đã khởi động xong lần đầu chưa?"* | Tạm giữ `liveness` & `readiness` chưa chạy. Nếu quá lâu vẫn fail $\rightarrow$ **Restart container** | App khởi động rất chậm (Java Spring Boot, model AI...) |
| **`readinessProbe`** | *"App đã sẵn sàng nhận traffic chưa?"* | **Ngắt IP của Pod ra khỏi `Endpoints` của Service** (KHÔNG restart Pod). Khi khoẻ lại $\rightarrow$ Tự nối lại | Mọi web server / API cần nối DB/Redis trước khi đón khách |
| **`livenessProbe`** | *"App còn sống hay bị treo rồi?"* | **Kill và Restart lại Container** | Phát hiện app bị deadlock, kẹt cứng cần khởi động lại |

#### Sơ đồ phân biệt `readinessProbe` vs `livenessProbe`:
```text
                         [ Kubelet kiểm tra Container ]
                                       │
              ┌────────────────────────┴────────────────────────┐
              ▼ (Readiness Fail)                                ▼ (Liveness Fail)
  ┌───────────────────────┐                         ┌───────────────────────┐
  │ Pod vẫn sống (Running)│                         │ Container bị Kill     │
  │ READY đổi thành 0/1   │                         │ & Restart lại         │
  │ Rút IP khỏi Service   │                         │ RESTARTS tăng +1      │
  └───────────────────────┘                         └───────────────────────┘
```

#### 💡 Ẩn dụ "Nhân viên bán hàng":
* **`startupProbe`:** Buổi sáng nhân viên vừa đến cửa hàng, đang dọn hàng bật máy tính $\rightarrow$ Đừng vội đuổi việc hay đẩy khách vào vội.
* **`readinessProbe`:** Nhân viên đang chạy đi vệ sinh hoặc nghe điện thoại kho $\rightarrow$ Tạm treo biển *"Quầy tạm nghỉ"*, không cho khách xếp hàng vào quầy này (nhưng **không sa thải** nhân viên).
* **`livenessProbe`:** Nhân viên bị ngất xỉu ngay tại quầy $\rightarrow$ Gọi người khác vào thay ca ngay lập tức (**Restart container**).

#### 3 cách K8s thực hiện kiểm tra (Probe Mechanisms):
1. **`httpGet`:** Gọi HTTP GET tới một đường dẫn (ví dụ `/healthz` cổng `8080`). Mã trả về từ `200–399` là thành công.
2. **`tcpSocket`:** Thử mở kết nối TCP tới cổng của container (ví dụ cổng `5432` của Postgres). Kết nối được là thành công.
3. **`exec`:** Chạy một câu lệnh shell bên trong container (ví dụ `cat /tmp/healthy` hoặc `pg_isready`). Exit code `0` là thành công.

---

### 2.2. Quản lý tài nguyên: `requests` vs `limits`

Mỗi container nên khai báo rõ phần CPU và RAM cần thiết qua 2 mức:

| Khái niệm | Vai trò | Điều gì xảy ra nếu vượt quá? |
| :--- | :--- | :--- |
| **`requests`** *(Đảm bảo tối thiểu)* | **Dùng để xếp lịch (Scheduling):** `kube-scheduler` chỉ đặt Pod lên Node nào còn đủ lượng CPU/RAM tối thiểu này | Pod vẫn được phép dùng vượt qua `requests` nếu Node đang rảnh tài nguyên |
| **`limits`** *(Mức trần tối đa)* | **Dùng để giới hạn cứng (Cgroups):** Bảo vệ Node không bị 1 Pod chiếm hết tài nguyên | • **Vượt CPU limit:** Bị bóp hiệu năng (**CPU Throttling** — chạy chậm lại, không chết)<br>• **Vượt Memory limit:** Bị nhân Linux **giết ngay lập tức (`OOMKilled` — Exit Code 137)** |

#### 💡 Ẩn dụ "Đặt bàn nhà hàng":
* **`requests` (128Mi RAM, 100m CPU):** Bạn gọi đặt trước **bàn cho 4 người** — nhà hàng chỉ nhận khách nếu còn trống ít nhất 4 chỗ.
* **`limits` (256Mi RAM, 500m CPU):** Quy định tối đa của phòng ăn. Nếu kéo thêm người vượt quá sức chứa, bảo vệ sẽ chặn lại (**Throttling** với CPU, hoặc mời cả bàn ra ngoài **`OOMKilled`** với RAM).

#### Quy đổi đơn vị CPU & RAM trong Kubernetes:
* **CPU (tính theo core / millicore):**
  * `1` = 1 vCPU (1000 millicores)
  * `500m` = 0.5 vCPU (nửa core)
  * `250m` = 0.25 vCPU
* **Memory (RAM):**
  * `128Mi` = 128 Mebibytes (chuẩn hệ nhị phân: $1\text{ MiB} = 1024\text{ KiB}$)
  * `1Gi` = 1 Gibibyte ($1024\text{ MiB}$)
  * *Lưu ý:* Phân biệt `m` (millicore cho CPU) và `Mi` (Mebibyte cho RAM) — viết nhầm `128m` cho RAM nghĩa là 0.128 byte!

---

## 3. Giải phẫu cấu hình YAML

Dưới đây là cấu hình chuẩn kết hợp cả `Probes` và `Resources` cho một Container:

```yaml
containers:
  - name: web
    image: nginx:alpine
    ports:
      - containerPort: 80

    # 1. Giới hạn tài nguyên CPU & RAM
    resources:
      requests:
        cpu: "100m"             # Xin tối thiểu 0.1 CPU để được xếp lịch vào Node
        memory: "64Mi"          # Xin tối thiểu 64 MiB RAM
      limits:
        cpu: "500m"             # Tối đa 0.5 CPU (vượt mức sẽ bị làm chậm)
        memory: "128Mi"         # Tối đa 128 MiB RAM (vượt mức sẽ bị OOMKilled)

    # 2. Kiểm tra sẵn sàng nhận traffic (Fail -> Rút khỏi Service Endpoints)
    readinessProbe:
      httpGet:
        path: /ready.html
        port: 80
      initialDelaySeconds: 3    # Chờ 3 giây sau khi container bật mới bắt đầu check
      periodSeconds: 5          # Cứ 5 giây check 1 lần
      timeoutSeconds: 2         # Quá 2 giây không trả lời tính là 1 lần fail
      failureThreshold: 2       # Fail liên tiếp 2 lần -> Đánh dấu Not Ready (0/1)

    # 3. Kiểm tra còn sống hay bị treo (Fail -> Restart Container)
    livenessProbe:
      exec:
        command:
          - cat
          - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 2       # Fail liên tiếp 2 lần -> Kill & Restart container
```

---

## 4. Hướng dẫn thực hành từng bước (macOS OrbStack & Windows Docker Desktop)

Bạn hãy tạo thư mục `16-probes-resources/` (đang ở sẵn) và tự tạo các file YAML theo 2 bài thực hành dưới đây để quan sát tận mắt sự khác biệt.

### Bài thực hành A: Phân biệt `readinessProbe` vs `livenessProbe`

#### Bước 1: Tạo file `16-probes-resources/probes-demo.yaml`
File này gồm 1 `Deployment` (tạo sẵn 2 file đánh dấu khoẻ mạnh `/tmp/healthy` và `/usr/share/nginx/html/ready.html` khi khởi động) và 1 `Service`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: probes-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: probes-demo
  template:
    metadata:
      labels:
        app: probes-demo
    spec:
      containers:
        - name: web
          image: nginx:alpine
          command: ['sh', '-c']
          args:
            - |
              touch /tmp/healthy
              echo "OK" > /usr/share/nginx/html/ready.html
              nginx -g 'daemon off;'
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /ready.html
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            exec:
              command:
                - cat
                - /tmp/healthy
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 2
---
apiVersion: v1
kind: Service
metadata:
  name: probes-demo-svc
spec:
  type: ClusterIP
  selector:
    app: probes-demo
  ports:
    - port: 80
      targetPort: 80
```

Apply và kiểm tra trạng thái ban đầu:
```bash
kubectl apply -f 16-probes-resources/probes-demo.yaml
kubectl get pods -l app=probes-demo
kubectl get endpoints probes-demo-svc
```
👉 **Quan sát:** Pod có `READY` là **`1/1`**, `RESTARTS` là **`0`**, và `probes-demo-svc` có địa chỉ IP của Pod trong `ENDPOINTS`.

#### Bước 2: Giả lập lỗi `readinessProbe` (Rút khỏi Service, KHÔNG restart)
Xoá file `/usr/share/nginx/html/ready.html` bên trong Pod để `httpGet /ready.html` trả lỗi `404`:
```bash
kubectl exec deployment/probes-demo -- rm /usr/share/nginx/html/ready.html
```
Chờ khoảng 10 giây (2 lần check x 5 giây) rồi kiểm tra:
```bash
kubectl get pods -l app=probes-demo
kubectl get endpoints probes-demo-svc
```
👉 **Hiện tượng:**
* Cột `READY` tụt xuống **`0/1`**, nhưng `STATUS` vẫn là `Running` và `RESTARTS` vẫn là **`0`**!
* `ENDPOINTS` của `probes-demo-svc` biến thành **`<none>`** — Service đã tự động ngắt traffic vào Pod này để bảo vệ người dùng.

Khôi phục lại trạng thái sẵn sàng:
```bash
kubectl exec deployment/probes-demo -- sh -c 'echo "OK" > /usr/share/nginx/html/ready.html'
```
Đợi 5–10 giây và chạy lại `kubectl get pods,endpoints`: Pod lập tức trở lại `1/1` và IP xuất hiện lại trong `ENDPOINTS`!

#### Bước 3: Giả lập lỗi `livenessProbe` (App bị treo $\rightarrow$ Restart)
Xoá file `/tmp/healthy` bên trong Pod:
```bash
kubectl exec deployment/probes-demo -- rm /tmp/healthy
```
Chờ khoảng 15 giây và theo dõi bằng:
```bash
kubectl get pods -l app=probes-demo -w
```
👉 **Hiện tượng:**
* Chạy `kubectl describe pod -l app=probes-demo` và xem mục `Events`: bạn sẽ thấy `Liveness probe failed: cat: can't open '/tmp/healthy': No such file or directory` $\rightarrow$ `Killing container web`.
* Cột `RESTARTS` tăng lên **`1`**, container được khởi động lại sạch sẽ (chạy lại `touch /tmp/healthy` từ đầu nên tự khoẻ lại).

Dọn dẹp Bài thực hành A:
```bash
kubectl delete -f 16-probes-resources/probes-demo.yaml
```

---

### Bài thực hành B: Thử nghiệm `OOMKilled` với `resources.limits`

#### Bước 4: Tạo file `16-probes-resources/oom-demo.yaml`
Tạo một Pod có giới hạn RAM cứng là **`32Mi`**, nhưng chạy một lệnh Python cố tình cấp phát **`80MB`** RAM:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-demo
spec:
  containers:
    - name: memory-hog
      image: python:3.12-alpine
      command: ['python', '-c', "a = 'x' * 80_000_000; import time; time.sleep(60)"]
      resources:
        requests:
          memory: "16Mi"
          cpu: "50m"
        limits:
          memory: "32Mi"
          cpu: "200m"
```

Apply và quan sát:
```bash
kubectl apply -f 16-probes-resources/oom-demo.yaml
kubectl get pod oom-demo -w
```
👉 **Hiện tượng:**
* Pod sẽ lập tức rơi vào trạng thái **`OOMKilled`** $\rightarrow$ **`CrashLoopBackOff`**.
* Chạy `kubectl describe pod oom-demo`, tìm mục `Last State` sẽ thấy rõ:
  ```text
  Last State:   Terminated
    Reason:     OOMKilled
    Exit Code:  137
  ```
* Thử sửa `limits.memory` từ `"32Mi"` lên `"256Mi"`, xoá Pod cũ rồi apply lại (`kubectl delete -f ... && kubectl apply -f ...`), bạn sẽ thấy Pod chạy `Running` ổn định!

#### Bước 5: Dọn dẹp tài nguyên
```bash
kubectl delete -f 16-probes-resources/oom-demo.yaml
```
Xác nhận lại Cluster sạch sẽ:
```bash
kubectl get pods,svc
```

---

## 5. Bảng tra cứu lệnh `kubectl` với Probes & Resources

| Mục đích | Câu lệnh |
| :--- | :--- |
| Xem lý do Probe fail hoặc `OOMKilled` (`Exit Code 137`) | `kubectl describe pod <tên-pod>` |
| Kiểm tra Pod có đang được gắn vào Service hay bị rút ra | `kubectl get endpoints <tên-service>` |
| Xem cấu hình `requests`/`limits` đã cấp phát trên một Node | `kubectl describe node <tên-node>` |
| Xem mức dùng CPU/RAM thực tế của các Pod *(cần metrics-server)* | `kubectl top pods` |
| Xem event lỗi cảnh báo theo thời gian thực | `kubectl get events --field-selector type=Warning -w` |
