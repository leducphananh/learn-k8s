# Bài 03: Docker Cơ Bản — Image, Container & Dockerfile

Tài liệu này giải thích các khái niệm cốt lõi của **Docker** (**Dockerfile**, **Image**, **Container**), cách đóng gói một ứng dụng Node.js (`server.js`) thành Docker Image, truyền biến môi trường, ánh xạ cổng mạng và các lệnh Docker thiết yếu.

---

## 1. Đặt vấn đề: Tại sao cần Docker?

Khi lập trình truyền thống, bạn rất hay gặp câu kinh điển: *"Trên máy tôi chạy bình thường mà sao lên server lại lỗi?"* — do khác phiên bản Node.js, thiếu thư viện hệ điều hành, hoặc khác biến môi trường.

👉 **Docker** giải quyết triệt để vấn đề này bằng cách **đóng gói toàn bộ code + runtime (Node.js) + thư viện + cấu hình** vào một gói thống nhất gọi là **Container**:
* Chạy giống hệt nhau trên macOS, Linux, Windows hay bất kỳ Cloud server nào.
* Cô lập hoàn toàn tiến trình và hệ thống tập tin giữa các ứng dụng.
* Là nền tảng bắt buộc trước khi học **Kubernetes** (vì Kubernetes dùng để điều phối hàng loạt Container).

---

## 2. Kiến thức cốt lõi: `Dockerfile` $\rightarrow$ `Image` $\rightarrow$ `Container`

```text
  [ Dockerfile ]   ──(docker build)──▶   [ Docker Image ]   ──(docker run)──▶   [ Container ]
  (Bản vẽ / Công thức)                   (Khuôn mẫu tĩnh)                       (Ứng dụng đang chạy)
```

### Phân biệt 3 khái niệm:
1. **`Dockerfile`:** File văn bản chứa các bước hướng dẫn tự động để cài đặt môi trường và đóng gói code.
2. **`Docker Image`:** Thành phẩm sau khi build từ Dockerfile (chỉ đọc — Read-only). Từ 1 Image, bạn có thể nhân bản ra bao nhiêu Container tuỳ thích.
3. **`Docker Container`:** Một thực thể đang chạy (Runtime instance) được sinh ra từ Image.

> 💡 **Ẩn dụ "Bản thiết kế – Khuôn đúc – Ngôi nhà":**
> * **`Dockerfile`** = Bản vẽ kỹ thuật xây dựng.
> * **`Image`** = Khuôn đúc mẫu hoàn chỉnh.
> * **`Container`** = Những ngôi nhà thật được đúc ra từ khuôn đó (có thể sơn màu khác nhau qua biến môi trường `-e APP_ENV=production`).

---

## 3. Giải phẫu cấu hình `Dockerfile`

Xem cấu hình trong `03-docker/Dockerfile`:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

COPY server.js ./

EXPOSE 3000

CMD ["npm", "start"]
```

* **`FROM node:22-alpine`:** Chọn Image nền có sẵn Node.js phiên bản 22 chạy trên hệ điều hành Alpine Linux siêu nhẹ.
* **`WORKDIR /app`:** Tạo và chuyển thư mục làm việc bên trong Image vào `/app`.
* **`COPY package*.json ./` & `COPY server.js ./`:** Chép các file khai báo và mã nguồn từ máy thật (**Build Context**) vào `/app`. *(Tách `COPY package*.json` riêng giúp tận dụng Docker Layer Cache nếu có chạy `npm install`)*.
* **`EXPOSE 3000`:** Ghi chú tài liệu rằng ứng dụng Node.js bên trong sẽ lắng nghe ở cổng `3000` (mang tính khai báo; muốn truy cập từ máy thật vẫn cần `-p` lúc `docker run`).
* **`CMD ["npm", "start"]`:** Câu lệnh mặc định được chạy khi Container khởi động (`node server.js`).

> 📌 **Lưu ý về `server.js`:** Ứng dụng lắng nghe ở `PORT` (`3000`) trên địa chỉ `'0.0.0.0'` (bắt buộc là `0.0.0.0` chứ không phải `127.0.0.1` để bên ngoài container có thể kết nối vào) và đọc biến `process.env.APP_ENV`.

---

## 4. Hướng dẫn thực hành từng bước

*(Chuyển vào thư mục `03-docker` trước khi chạy: `cd 03-docker`)*

### Bước 1: Build Docker Image từ Dockerfile
```bash
docker build -t docker-learning:1.0 .
```
* `-t docker-learning:1.0`: Đặt tên Image là `docker-learning`, tag/phiên bản `1.0`.
* `.` (dấu chấm): Đường dẫn Build Context chứa `Dockerfile` và mã nguồn.

Kiểm tra Image vừa tạo:
```bash
docker images
```

### Bước 2: Khởi chạy Container và ánh xạ cổng (`-p`)
```bash
docker run -d \
  --name docker-learning \
  -p 8080:3000 \
  docker-learning:1.0
```
* `-d`: Chạy ngầm dưới nền (Detached mode).
* `--name docker-learning`: Đặt tên dễ nhớ cho Container.
* `-p 8080:3000`: Ánh xạ **cổng `8080` của máy thật** vào **cổng `3000` bên trong Container**.

Kiểm tra bằng `curl` hoặc mở trình duyệt tại `http://localhost:8080`:
```bash
curl http://localhost:8080
# Kết quả: {"message":"Hello from Docker!","environment":"development"}
```

### Bước 3: Xem log, inspect và truy cập vào bên trong Container
```bash
# Xem container đang chạy
docker ps

# Xem log stdout/stderr của app Node.js
docker logs -f docker-learning

# Xem toàn bộ cấu hình mạng/biến môi trường dạng JSON
docker inspect docker-learning

# Mở shell tương tác bên trong container (dùng sh vì chạy Alpine Linux)
docker exec -it docker-learning sh
# Gõ `exit` để thoát
```

### Bước 4: Thử chạy với biến môi trường (`-e`)
Xoá container cũ rồi chạy lại với biến `APP_ENV=production`:
```bash
docker rm -f docker-learning

docker run -d \
  --name docker-learning \
  -p 8080:3000 \
  -e APP_ENV=production \
  docker-learning:1.0
```
Kiểm tra lại kết quả:
```bash
curl http://localhost:8080
# Kết quả: {"message":"Hello from Docker!","environment":"production"}
```

### Bước 5: Dọn dẹp tài nguyên
```bash
docker rm -f docker-learning
docker rmi docker-learning:1.0
```

---

## 5. Bảng tra cứu lệnh Docker cơ bản

| Mục đích | Câu lệnh |
| :--- | :--- |
| Build Image từ Dockerfile hiện tại | `docker build -t <tên>:<tag> .` |
| Liệt kê các Image đang có trên máy | `docker images` (hoặc `docker image ls`) |
| Chạy Container mới (chạy ngầm + map port) | `docker run -d --name <tên> -p 8080:3000 <image>` |
| Xem Container đang chạy / tất cả Container | `docker ps` / `docker ps -a` |
| Xem log ứng dụng theo thời gian thực | `docker logs -f <tên-container>` |
| Mở terminal bên trong Container | `docker exec -it <tên-container> sh` |
| Xem thông tin chi tiết cấp thấp (JSON) | `docker inspect <tên-container>` |
| Dừng hoặc ép xoá Container | `docker stop <tên>` / `docker rm -f <tên>` |
| Xoá Image | `docker rmi <tên>:<tag>` |
| Dọn dẹp toàn bộ rác (container tắt, network, cache thừa) | `docker system prune` |
