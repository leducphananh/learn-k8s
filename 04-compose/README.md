# Bài 04: Docker Compose — Ứng Dụng Đa Container (Backend + PostgreSQL)

Ở bài trước (`03-docker`), bạn đã biết chạy từng Container đơn lẻ bằng `docker run`. Tài liệu này giải thích cách dùng **Docker Compose** để điều phối nhiều Container chạy cùng lúc (Node.js Backend + PostgreSQL Database), cơ chế mạng DNS nội bộ, `healthcheck` và lưu trữ dữ liệu qua Volume.

---

## 1. Đặt vấn đề: Tại sao cần Docker Compose?

Một hệ thống thực tế không chỉ có 1 Container. Nếu dự án cần **Backend + PostgreSQL + Redis**, việc tự gõ 3 lệnh `docker run` dài dòng kèm tạo network thủ công, gắn volume thủ công, và căn giờ bật Database xong mới bật Backend sẽ rất dễ sai sót.

👉 **Docker Compose** cho phép bạn khai báo **toàn bộ hạ tầng ứng dụng trong 1 file `compose.yaml` duy nhất** và khởi chạy tất cả chỉ bằng một lệnh `docker compose up`.

---

## 2. Kiến thức cốt lõi

```text
┌─────────────── Docker Compose Network (Bridge Nội bộ) ───────────────┐
│                                                                      │
│   [ Máy thật ] :8080 ──▶ [ backend (:3000) ]                         │
│                                 │                                    │
│                                 │ Gọi qua DNS: DB_HOST=postgres:5432 │
│                                 ▼                                    │
│                          [ postgres (:5432) ] ──▶ [ Volume: postgres-data ]
│                               (healthcheck: pg_isready)              │
└──────────────────────────────────────────────────────────────────────┘
```

### 3 khái niệm quan trọng nhất:
1. **Service Discovery (DNS nội bộ tự động):**  
   Docker Compose tự tạo một mạng riêng cho toàn bộ các service trong `compose.yaml`. Các container giao tiếp với nhau bằng **chính tên service** (ví dụ: `DB_HOST: postgres` thay vì phải nhớ địa chỉ IP).
2. **`depends_on` với `condition: service_healthy`:**  
   Nếu chỉ viết `depends_on: [postgres]`, Docker chỉ chờ container Postgres *vừa bật lên* chứ chưa chắc bên trong DB đã khởi tạo xong bảng biểu và sẵn sàng nhận kết nối. Dùng kèm `condition: service_healthy` kết hợp `healthcheck` giúp `backend` chỉ khởi chạy khi lệnh `pg_isready` thành công.
3. **Named Volume (`postgres-data`):**  
   Lưu trữ dữ liệu của PostgreSQL ra ngoài vòng đời container để không bị mất dữ liệu khi `docker compose down` hoặc khởi động lại.

---

## 3. Giải phẫu cấu hình `compose.yaml`

Cấu trúc thư mục thực hành:
```text
04-compose/
├── backend/             # Chứa Dockerfile, package.json, server.js (endpoints: /, /health, /db)
├── compose.yaml         # File định nghĩa services, network, volumes
└── README.md
```

Giải thích các trường trong `04-compose/compose.yaml`:
```yaml
services:
  backend:
    build:
      context: ./backend          # Build image từ Dockerfile trong thư mục ./backend
    ports:
      - '8080:3000'               # Cổng 8080 máy thật -> Cổng 3000 của container backend
    environment:
      APP_ENV: development
      PORT: 3000
      DB_HOST: wrong-postgres     # ⚠️ Cố tình đặt sai để thực hành gỡ lỗi (phải là: postgres)
      DB_PORT: 5432
      DB_NAME: app
      DB_USER: app
      DB_PASSWORD: app
    depends_on:
      postgres:
        condition: service_healthy # Đợi postgres pass healthcheck mới khởi động backend

  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
    volumes:
      - postgres-data:/var/lib/postgresql/data  # Giữ dữ liệu DB khi tắt/xoá container
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U app -d app']
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres-data:
```

---

## 4. Hướng dẫn thực hành từng bước

*(Chuyển vào thư mục `04-compose` trước khi chạy: `cd 04-compose`)*

### Bước 1: Build và khởi chạy hệ thống
```bash
docker compose up --build -d
```
Kiểm tra trạng thái các services:
```bash
docker compose ps
```
👉 **Quan sát:** Bạn sẽ thấy `postgres` đạt trạng thái `healthy` trước rồi `backend` mới được bật lên.

### Bước 2: Thử nghiệm và gỡ lỗi kết nối Database (`wrong-postgres`)
Thử gọi endpoint `/db` của backend:
```bash
curl http://localhost:8080/db
```
Nếu `DB_HOST` đang để sai là `wrong-postgres`, bạn sẽ gặp lỗi `getaddrinfo ENOTFOUND wrong-postgres` khi xem log:
```bash
docker compose logs backend
```

### Bước 3: Sửa cấu hình chuẩn và kiểm chứng lại
Mở `04-compose/compose.yaml`, sửa dòng `DB_HOST: wrong-postgres` thành `DB_HOST: postgres`, sau đó chạy lại:
```bash
docker compose up -d
curl http://localhost:8080/db
```
👉 Lúc này `backend` phân giải được DNS nội bộ `postgres` và kết nối thành công tới PostgreSQL!

### Bước 4: Tương tác vào DB & Backend
```bash
# Mở shell psql trong container postgres
docker compose exec postgres psql -U app -d app

# Xem log realtime của backend
docker compose logs -f backend
```

### Bước 5: Dọn dẹp tài nguyên
```bash
# Dừng và xoá container + network (vẫn giữ dữ liệu volume postgres-data)
docker compose down

# Dừng và xoá SẠCH cả volume dữ liệu
docker compose down -v
```

---

## 5. Bảng tra cứu lệnh Docker Compose

| Mục đích | Câu lệnh |
| :--- | :--- |
| Chạy hệ thống (in log ra terminal) | `docker compose up` |
| Chạy ngầm dưới nền | `docker compose up -d` |
| Build lại image và chạy ngầm (khi sửa code) | `docker compose up --build -d` |
| Xem danh sách service & trạng thái (`healthy`) | `docker compose ps` |
| Xem log của một service cụ thể theo thời gian thực | `docker compose logs -f backend` |
| Mở terminal hoặc `psql` bên trong service | `docker compose exec <service> sh` |
| Dừng tạm thời (giữ container) | `docker compose stop` |
| Dừng và xoá container + network (giữ volume) | `docker compose down` |
| Xoá sạch cả container, network và volume | `docker compose down -v` |
| Xoá triệt để nhất (cả image vừa build) | `docker compose down -v --rmi all` |
