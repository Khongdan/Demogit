# Báo cáo chi tiết Setup & Hướng dẫn làm việc: `https://gift.khongdan.duckdns.org`

> **Ngày lập báo cáo:** 16/12/2026  
> **Dự án:** `gift-app`  
> **Thư mục mã nguồn:** `/home/khongdan/Workspace/gift-app`  
> **Hạ tầng Reverse Proxy:** `/home/khongdan/traefik` (Traefik v3 + CrowdSec + Let's Encrypt Wildcard)

---

## 1. Tổng quan thông số kỹ thuật

| Hạng mục | Giá trị |
| :--- | :--- |
| **Tên miền công khai** | `https://gift.khongdan.duckdns.org` |
| **Trạng thái hiện tại** | Đã giữ chỗ sẵn & kiểm chứng DNS + SSL (chưa chạy container -> Traefik trả về `404 page not found`) |
| **Thư mục dự án** | `/home/khongdan/Workspace/gift-app` |
| **Thư mục đặt code** | `/home/khongdan/Workspace/gift-app/src` |
| **Tên container web** | `gift-app` |
| **Tên container DB (tùy chọn)** | `gift-app-db` (đang comment trong `compose.yml`) |
| **Traefik Router / Service** | `gift-app` |
| **Docker Network** | `traefik_proxy` (external, kết nối Traefik) + `gift_app_internal` (internal, cô lập backend/DB) |
| **Chứng chỉ SSL/TLS** | Let's Encrypt Wildcard `*.khongdan.duckdns.org` (hợp lệ đến `09/03/2027`, tự động gia hạn) |
| **TLS Policy** | `modern-tls@file` (TLS 1.2+, Strict SNI) |
| **Chuỗi bảo mật Middleware** | `secure-chain@file` (`crowdsec-bouncer` -> `rate-limit` -> `security-headers`) |
| **IP LAN máy chủ (Traefik)** | `192.168.10.188` (cổng `80` tự redirect 301 sang `443`) |
| **Router ImmortalWrt** | `192.168.10.1` |

### Kết quả kiểm chứng thực tế lúc khởi tạo (16/12/2026)
- **Public DNS (`1.1.1.1`):** `gift.khongdan.duckdns.org` phân giải thành công qua wildcard DuckDNS về IP WAN `14.228.169.70`.
- **HTTPS qua Traefik (`192.168.10.188:443`):** Xác thực thành công chứng chỉ `*.khongdan.duckdns.org` (`Let's Encrypt YR2`, `SSL certificate verify ok`), trả về `HTTP/2 404` đúng trạng thái giữ chỗ.

---

## 2. Kiến trúc hệ thống & Luồng hoạt động

`gift.khongdan.duckdns.org` dùng chung cụm reverse proxy bảo mật tại `/home/khongdan/traefik`, hoàn toàn tách biệt container và mạng nội bộ với `web-app` và `nextcloud`.

```text
[Người nhận quà / Trình duyệt]
   ├── Từ Internet (4G / Wi-Fi ngoài) ──> DuckDNS (*.khongdan.duckdns.org -> IP WAN)
   │                                       └──> Router ImmortalWrt (Port Forward 80/443 -> 192.168.10.188)
   └── Từ Wi-Fi / LAN nhà             ──> Router Split-DNS -> thẳng 192.168.10.188
                                                 │
                                                 ▼
                                 [Traefik v3 @ 192.168.10.188:443]
                                 1. Ép HTTP (80) -> HTTPS (443)
                                 2. Xác thực SSL Wildcard *.khongdan.duckdns.org
                                 3. Middleware secure-chain@file:
                                    - CrowdSec Bouncer (chặn bot/IP quét lỗ hổng)
                                    - Rate Limit (100 req/s, burst 200)
                                    - Security Headers (HSTS, SAMEORIGIN, nosniff...)
                                                 │
                                    (Docker network: traefik_proxy)
                                                 │
                                                 ▼
                                      [Container: gift-app]
                                   (lắng nghe nội bộ APP_PORT)
                                                 │
                                  (Docker network: gift_app_internal)
                                                 │
                                                 ▼
                                  [Container: gift-app-db (tùy chọn)]
```

### Tách biệt an toàn với `web.khongdan.duckdns.org`
- Router Traefik mang tên riêng `gift-app` (không xung đột với `web-app`).
- Container mang tên riêng `gift-app` / `gift-app-db`.
- Mạng nội bộ riêng `gift_app_internal` (`internal: true`), không giao tiếp chéo với `web_app_internal` hay Nextcloud.

---

## 3. Cấu trúc thư mục `/home/khongdan/Workspace/gift-app`

```text
/home/khongdan/Workspace/gift-app/
├── compose.yml        # Định nghĩa container gift-app, labels Traefik, network, tùy chọn DB
├── .env               # Biến môi trường thực tế (quyền 600, APP_DOMAIN=gift.khongdan.duckdns.org)
├── .env.example       # Mẫu biến môi trường
├── .gitignore         # Bỏ qua .env, db_data/, logs/, *.log
├── README.md          # Ghi chú nhanh triển khai & Split-DNS
└── src/
    └── .gitkeep       # Thư mục rỗng giữ chỗ để bỏ mã nguồn trang quà tặng vào
```

---

## 4. Bước hoàn tất Split-DNS trên Router ImmortalWrt

Để khi bạn tự mở test `https://gift.khongdan.duckdns.org` trên máy tính/điện thoại trong mạng Wi-Fi nhà (`192.168.10.x`) đạt tốc độ LAN và không bị lỗi NAT Loopback, chạy lệnh sau trực tiếp trên terminal (nhập mật khẩu SSH của router khi được hỏi):

```bash
SPLIT_DOMAIN=gift.khongdan.duckdns.org /home/khongdan/Workspace/Network/setup-split-dns-router.sh
```

Xác minh lại ngay sau khi chạy:
```bash
dig @192.168.10.1 +short gift.khongdan.duckdns.org
# Kết quả mong đợi: 192.168.10.188
```

---

## 5. Hướng dẫn Setup & Đưa trang web quà tặng lên sóng

Tùy vào cách bạn xây dựng trang `gift`, chọn **1 trong 3 kịch bản** bên dưới:

### Kịch bản A (Phổ biến nhất cho trang quà tặng): Web tĩnh HTML / CSS / JS / React / Vite

1. Đưa toàn bộ file web (gồm `index.html`, ảnh, nhạc nền, CSS, JS hoặc thư mục `dist/` sau khi build) vào `/home/khongdan/Workspace/gift-app/src/`.
2. Chỉnh `/home/khongdan/Workspace/gift-app/.env`:
   ```dotenv
   APP_DOMAIN=gift.khongdan.duckdns.org
   APP_PORT=80
   APP_ENV=production
   ```
3. Chỉnh `/home/khongdan/Workspace/gift-app/compose.yml`:
   ```yaml
   image: nginx:alpine
   volumes:
     - ./src:/usr/share/nginx/html:ro
   ```
4. Khởi chạy:
   ```bash
   cd /home/khongdan/Workspace/gift-app
   docker compose up -d
   ```

---

### Kịch bản B: Ứng dụng tự build bằng `Dockerfile` (Next.js, Node.js, Python...)

1. Chép mã nguồn kèm `Dockerfile` vào `/home/khongdan/Workspace/gift-app/src/` (đảm bảo app lắng nghe trên `0.0.0.0`).
2. Điền `APP_PORT` (ví dụ `3000` hoặc `8000`) trong `/home/khongdan/Workspace/gift-app/.env`.
3. Trong `/home/khongdan/Workspace/gift-app/compose.yml`, bỏ dòng `image: ""` và bỏ comment phần `build:`:
   ```yaml
   build:
     context: ./src
     dockerfile: Dockerfile
   ```
4. Build và khởi chạy:
   ```bash
   cd /home/khongdan/Workspace/gift-app
   docker compose up -d --build
   ```

---

### Kịch bản C: Trang quà tặng có lưu lời chúc / dữ liệu bằng Database PostgreSQL

1. Trong `/home/khongdan/Workspace/gift-app/compose.yml`, bỏ comment service `db:` (`container_name: gift-app-db`) và thêm `depends_on: [db]` cho service `web:`.
2. Điền thông tin kết nối DB trong `/home/khongdan/Workspace/gift-app/.env` (host nội bộ là `db`):
   ```dotenv
   DB_NAME=giftdb
   DB_USER=gift_user
   DB_PASSWORD=mat-khau-manh-o-day
   DATABASE_URL=postgresql://gift_user:mat-khau-manh-o-day@db:5432/giftdb
   ```
3. Chạy `docker compose up -d --build`.

---

## 6. Lưu ý đặc thù khi làm trang web quà tặng (`gift`)

1. **Hiệu ứng tương tác cần Micro / Camera (ví dụ thổi nến sinh nhật bằng mic, chụp ảnh AR):**
   - Middleware `security-headers` mặc định trong `/home/khongdan/traefik/dynamic/middlewares.yml` đang có dòng:
     ```yaml
     permissionsPolicy: "camera=(), microphone=(), geolocation=()"
     ```
   - Nếu trang gift của bạn **cần dùng mic hoặc camera**, hãy tạo thêm một middleware riêng (ví dụ `gift-headers` với `permissionsPolicy: "camera=(self), microphone=(self), geolocation=()"`) và `gift-chain` trong `middlewares.yml`, rồi đổi label của `gift-app` sang `gift-chain@file` để không ảnh hưởng cấu hình bảo mật của Nextcloud hay `web-app`.
2. **Nhúng nhạc / video từ nguồn ngoài (YouTube, Spotify...):**
   - `customFrameOptionsValue: "SAMEORIGIN"` chỉ hạn chế *trang khác nhúng trang của bạn*, còn việc *trang bạn nhúng iframe YouTube/Spotify* vẫn hoạt động bình thường.
   - Nên nén ảnh (WebP) và file âm thanh (MP3/OGG nhẹ) để người nhận mở bằng 4G trên điện thoại tải nhanh, mượt.
3. **Muốn giữ bí mật trước giờ G (tránh ai mở sớm):**
   - Bạn có thể up code và test nội bộ trước, rồi chạy `docker compose down` để link quay về 404; sát giờ tặng chỉ cần chạy `docker compose up -d` (mất ~2 giây để lên sóng).
   - Hoặc nếu muốn khóa bằng mật khẩu trước khi công bố, có thể thêm middleware `basicAuth` vào Traefik bất cứ lúc nào.

---

## 7. Quy trình làm việc & vận hành hàng ngày

### Cập nhật nội dung trang gift
- **Web tĩnh (Nginx mount `./src`):** Chép đè file vào `/home/khongdan/Workspace/gift-app/src/` là có hiệu lực ngay lập tức (nhớ tải lại bỏ cache `Ctrl+Shift+R` trên trình duyệt).
- **Web build bằng Dockerfile:**
  ```bash
  cd /home/khongdan/Workspace/gift-app
  docker compose up -d --build
  ```

### Kiểm tra log & lượng truy cập
```bash
# Kiểm tra container đang chạy
cd /home/khongdan/Workspace/gift-app
docker compose ps

# Xem log ứng dụng
docker compose logs -f web

# Xem ai đã mở link gift.khongdan.duckdns.org (log JSON của Traefik)
grep "gift.khongdan.duckdns.org" /home/khongdan/traefik/logs/access.log | tail -n 20
```

### Tắt trang web sau sự kiện (hoặc tạm ẩn)
```bash
cd /home/khongdan/Workspace/gift-app
docker compose down
```

### Kiểm tra Traefik Dashboard & CrowdSec
```bash
# Mở SSH tunnel xem Dashboard từ máy cá nhân -> http://localhost:8088/dashboard/
ssh -L 8088:127.0.0.1:8088 khongdan@192.168.10.188

# Kiểm tra IP bị CrowdSec chặn (nếu người nhận báo lỗi 403)
docker exec crowdsec cscli decisions list

# Gỡ chặn IP nếu bị chặn nhầm
docker exec crowdsec cscli decisions delete --ip <DIA_CHI_IP>
```

---

## 8. Xử lý sự cố thường gặp (Troubleshooting)

| Triệu chứng | Nguyên nhân phổ biến | Cách khắc phục |
| :--- | :--- | :--- |
| **`404 page not found`** | Container `gift-app` chưa chạy hoặc chưa tham gia `traefik_proxy` | Chạy `cd /home/khongdan/Workspace/gift-app && docker compose ps` và kiểm tra lại `.env`. |
| **`502 Bad Gateway`** | `APP_PORT` trong `.env` không khớp cổng thật của app, hoặc app chỉ lắng nghe `127.0.0.1` | Kiểm tra log `docker compose logs web`, sửa đúng `APP_PORT` và đảm bảo app bind `0.0.0.0`. |
| **`403 Forbidden`** | CrowdSec chặn IP do mở/refresh quá nhanh hoặc truy cập nhiều đường dẫn không tồn tại | Kiểm tra `docker exec crowdsec cscli decisions list` và gỡ chặn IP. |
| **Điện thoại 4G vào được, Wi-Fi nhà lỗi** | Chưa chạy lệnh cài Split-DNS trên router | Chạy `SPLIT_DOMAIN=gift.khongdan.duckdns.org /home/khongdan/Workspace/Network/setup-split-dns-router.sh`. |
| **Trang gift không xin được quyền Mic/Camera** | `security-headers` mặc định chặn `camera=(), microphone=()` | Tạo middleware `gift-headers` riêng trong `/home/khongdan/traefik/dynamic/middlewares.yml` như hướng dẫn ở Mục 6. |
| **Gửi link nhưng người khác không tải được** | Router mất Port Forward 80/443 hoặc server đang tắt | Kiểm tra `dig +short gift.khongdan.duckdns.org @1.1.1.1` và kiểm tra container `traefik` (`docker ps`). |
