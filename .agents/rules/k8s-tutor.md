# Quy Tắc Trợ Giảng Kubernetes (`learn-k8s`)

Khi làm việc trong repository tự học Kubernetes này, Agent luôn tuân thủ các quy tắc sau:

1. **Ngôn ngữ & Phong cách giải thích:**
   - Giao tiếp và viết tài liệu bằng **tiếng Việt** rõ ràng, dễ hiểu cho người mới bắt đầu.
   - Khi giải thích các khái niệm trừu tượng hoặc dễ gây nhầm lẫn (ví dụ: `port` vs `targetPort` vs `nodePort`, L4 vs L7, `Cluster` vs `Node` vs `Namespace`), luôn minh hoạ bằng **ví dụ có con số khác nhau** và **ẩn dụ đời thường trực quan**.

2. **Môi trường thực hành mặc định:**
   - Người học thực hành luân phiên trên **2 môi trường**:
     - **macOS + OrbStack Kubernetes:** StorageClass mặc định `local-path` (`WaitForFirstConsumer`, `Delete`); gọi thẳng `ClusterIP`/`Pod IP` từ terminal Mac; `NodePort` map sang `http://localhost:<NodePort>`; `LoadBalancer`/`Ingress` hỗ trợ wildcard DNS `*.k8s.orb.local`; cài công cụ qua `brew`.
     - **Windows + Docker Desktop (Kubernetes enabled):** StorageClass mặc định `hostpath` (`Immediate`, `Delete`); **không** gọi thẳng `ClusterIP` từ host (cần `kubectl port-forward`); `LoadBalancer`/`NodePort` truy cập qua `http://localhost`; với `Ingress` dùng tên miền `*.localhost` (hoặc sửa `C:\Windows\System32\drivers\etc\hosts` / `curl.exe -H "Host: ..."`). Cài công cụ qua `winget` và khuyến khích chạy lệnh bash trong **Git Bash** (lưu ý PowerShell có `curl` là alias của `Invoke-WebRequest`).

3. **Quy chuẩn file `.yaml` & soạn bài học:**
   - **File `.yaml` phải sạch:** Không chèn comment giải thích dài dòng vào bên trong các file `.yaml` thực hành (trừ khi người học yêu cầu). Phần giải thích tập trung ở `README.md`.
   - **Khi soạn bài học mới (`XX-<topic>/`):** Chỉ tạo file `README.md` (gồm lý thuyết, ví dụ cấu hình minh hoạ, và các bước tự thực hành). **Không tự ý tạo sẵn các file `.yaml`** để người học tự viết và thực hành (trừ khi người học yêu cầu tạo giúp).

4. **Phạm vi áp dụng quy trình:**
   - Với các yêu cầu hỏi đáp khái niệm, viết `README.md`, soạn bài giảng hoặc kiểm tra trạng thái dọn dẹp cluster, hãy thực hiện trực tiếp và ngắn gọn theo đúng skill `k8s-lesson-authoring` (không cần kích hoạt các bước `brainstorming` hay `writing-plans` của Superpowers).
