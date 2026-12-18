---
name: k8s-lesson-authoring
description: Use when creating a new Kubernetes lesson folder, writing or updating a lesson README, checking cluster cleanup after practice, or determining the next topic in the learning path.
---

# Kubernetes Lesson Authoring & Cluster Check

## Overview
Quy trình chuẩn để soạn bài giảng Kubernetes tiếp theo, viết `README.md` cho các bài thực hành hiện có, và kiểm tra dọn dẹp tài nguyên trên cụm (**macOS + OrbStack** hoặc **Windows + Docker Desktop**) sau khi người học thực hành xong.

## 1. Xác định tiến độ & Lộ trình hiện tại
Trước khi soạn bài mới hoặc gợi ý bài tiếp theo, luôn chạy `ls -d [0-9]*` để kiểm tra các thư mục hiện có thay vì đoán.

- **Các bài đã có (tính đến `22-rbac-security`):**
  - `03-docker`, `04-compose`
  - `06-pod`, `07-deployment` (+ Service `ClusterIP`)
  - `09-namespace`, `10-debug`
  - `11-configmap`, `12-secret`
  - `13-volume` (`emptyDir`)
  - `14-pv-pvc` (`PersistentVolume`, `PersistentVolumeClaim`, `StorageClass`)
  - `15-service-ingress` (`NodePort`, `LoadBalancer`, `Ingress`)
  - `16-probes-resources` (`LivenessProbe`, `ReadinessProbe`, `StartupProbe`, `resources`)
  - `17-workloads` (`StatefulSet`, `Job`, `CronJob`, `DaemonSet`)
  - `18-autoscaling-helm` (`HPA`, `Metrics Server`, `Helm`)
  - `19-mini-project` (Hệ thống 3 tầng: Frontend Nginx + Backend Node.js + Postgres StatefulSet + Ingress)
  - `20-argocd-gitops` (GitOps Continuous Delivery với `ArgoCD`)
  - `21-cluster-mgmt-monitoring` (Quản trị & Giám sát cụm: `k9s`, `Lens / Freelens`, kiến trúc `Rancher`, `Prometheus + Grafana`)
  - `22-rbac-security` (Phân quyền `RBAC`, Pod `securityContext` & `NetworkPolicy`)
- **Lộ trình đề xuất tiếp theo (Ôn thi chứng chỉ CKAD & DevOps thực chiến):**
  - `23-ckad-speed-imperative`: Kỹ năng tăng tốc thi CKAD (`--dry-run=client -o yaml`, `kubectl explain`, `alias`, `vim`, `jq`/JSONPath & Multi-container patterns: Sidecar, Adapter, Ambassador)
  - `24-kustomize-strategies`: Chiến lược triển khai `Blue/Green` & `Canary Deployment`, quản lý cấu hình với `Kustomize` (`kubectl apply -k`)
  - `25-ckad-policies-deprecations`: `ResourceQuota`, `LimitRange`, `StartupProbe`, `API Deprecations`, và thực hành `NetworkPolicy` thật trên cụm `kind` cài `Cilium`/`Calico`
  - `26-ckad-mock-exam`: Bộ đề thi thử CKAD giả lập (15–18 bài tập thực hành bấm giờ 120 phút kèm hướng dẫn chấm/đối chiếu)
  - `27-cicd-pipeline`: *(Mở rộng DevOps)* Kết hợp GitHub Actions (build & push Docker image) + ArgoCD (GitOps auto-deploy) trọn vẹn từ đầu đến cuối

## 2. Quy trình soạn bài học mới (`XX-<topic>/README.md`)
1. **Kiểm tra hạ tầng thực tế (nếu bài liên quan addon/storage/ingress):**
   - Ví dụ: kiểm tra `kubectl get sc` hoặc `kubectl get ingressclass` để hướng dẫn khớp với thực tế cụm hiện tại, đồng thời ghi chú rõ khác biệt cho cả **macOS (OrbStack)** và **Windows (Docker Desktop)** (như `local-path` vs `hostpath`, `*.k8s.orb.local` vs `*.localhost`, `brew` vs `winget`, `ClusterIP` direct vs `port-forward`).
2. **Chỉ tạo `XX-<topic>/README.md`:**
   - Không tạo sẵn các file `.yaml` mẫu trừ khi người học yêu cầu rõ ràng.
   - Khi tạo/cập nhật bài mới, cập nhật luôn danh sách "Các bài đã có" ở mục 1 của skill này để đồng bộ qua Git sang các máy khác.
3. **Cấu trúc chuẩn của một file `README.md` bài học:**
   - **Mục 1 — Đặt vấn đề:** Nối tiếp từ hạn chế của bài trước để giải thích *tại sao* cần khái niệm này.
   - **Mục 2 — Kiến thức cốt lõi & Sơ đồ ASCII:** Giải thích cơ chế hoạt động, phân biệt các khái niệm dễ nhầm lẫn.
   - **Mục 3 — Giải phẫu cấu hình YAML:** Giải thích chi tiết từng trường cấu hình (đặt trong code block của README).
   - **Mục 4 — Hướng dẫn thực hành từng bước:** Các bước cụ thể tương thích cả macOS (OrbStack) và Windows (Docker Desktop / Git Bash), bao gồm đoạn YAML để người học tự tạo file, lệnh kiểm tra trạng thái, cách test kết quả và bước **Dọn dẹp tài nguyên** ở cuối.
   - **Mục 5 — Bảng tra cứu lệnh `kubectl`:** Tổng hợp các lệnh hay dùng nhất cho chủ đề.

## 3. Quy trình kiểm tra dọn dẹp cụm ("kiểm tra xem tôi đã dọn dẹp chưa")
Khi người học nhờ kiểm tra dọn dẹp sau thực hành, chạy kiểm tra các tài nguyên không thuộc hệ thống trên cụm:

```bash
kubectl get ns
kubectl get all -A --field-selector metadata.namespace!=kube-system,metadata.namespace!=kube-public,metadata.namespace!=kube-node-lease
kubectl get pv,pvc,cm,secrets,ingress -A --field-selector metadata.namespace!=kube-system,metadata.namespace!=kube-public,metadata.namespace!=kube-node-lease
```

- **Trạng thái sạch chuẩn:** Chỉ còn các namespace mặc định (`default`, `kube-system`, `kube-public`, `kube-node-lease`), `service/kubernetes` và `configmap/kube-root-ca.crt` trong `default` (trừ trường hợp có cài `ingress-nginx` cho bài 15 thì ghi chú rõ).
- Nếu còn tài nguyên thực hành sót lại, liệt kê cụ thể và đưa ra lệnh `kubectl delete ...` tương ứng để dọn.
