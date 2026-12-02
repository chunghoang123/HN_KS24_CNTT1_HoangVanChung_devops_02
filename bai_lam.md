# Bài làm DevOps – ShopLite

Họ tên: Hoàng Văn Chung
Mã sinh viên:
Lớp: HN_KS24_CNTT1
Repository: https://github.com/chunghoang123/HN_KS24_CNTT1_HoangVanChung_devops_02

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `db` dừng ngay với lỗi `Database is uninitialized and superuser password is not specified` (xem qua `docker compose logs db`). | `junior/docker-compose.yml` dùng biến `${POSTGRES_PASSWORD}` cho service `db`, trong khi `junior/.env.example` và service `app` dùng biến `DB_PASSWORD`. | Đổi `POSTGRES_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD is required}` trong `junior/docker-compose.yml` và tạo `junior/.env` từ `junior/.env.example`. | `cd junior && cp .env.example .env && docker compose up -d db && docker compose ps` |
| 2 | Service `app` không kết nối được PostgreSQL, báo `UnknownHostException: postgres` (xem qua `docker compose logs app`). | `app` cấu hình `DB_HOST: postgres`, nhưng tên service database trong `docker-compose.yml` là `db`. | Đổi `DB_HOST: db` trong `junior/docker-compose.yml`. | `docker compose logs app` và `curl http://localhost:8080/actuator/health` |
| 3 | Service `app` đôi khi lỗi `Connection refused` lúc khởi động cùng lúc với `db`. | `depends_on: [db]` chỉ chờ container `db` start chứ chưa chờ PostgreSQL sẵn sàng nhận kết nối. | Thêm `healthcheck` (`pg_isready -U shoplite -d shoplite`) cho `db` và cấu hình `depends_on: db: condition: service_healthy` cho `app`. | `docker compose ps` (kiểm tra `db` ở trạng thái `healthy`) |
| 4 | Container `proxy` (Nginx) crash với lỗi `"server" directive is not allowed here in /etc/nginx/nginx.conf:1` (xem qua `docker compose logs proxy`). | Mount `./nginx/default.conf` (chỉ chứa block `server {}`) đè lên file cấu hình chính `/etc/nginx/nginx.conf` thay vì thư mục `/etc/nginx/conf.d/`. | Đổi volume mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` và thêm `depends_on: [app]`. | `docker compose exec proxy nginx -t` |
| 5 | Nginx báo `host not found in upstream "shop-app"` hoặc trả `502 Bad Gateway` (xem qua `docker compose logs proxy`). | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop-app:8080;`, không khớp tên service `app` trong `docker-compose.yml`. | Đổi thành `proxy_pass http://app:8080;` trong `junior/nginx/default.conf`. | `curl -i http://localhost:8080/api/version` và `curl -i http://localhost:8080/actuator/health` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Trigger không khớp quy ước release tag**: Đổi `on.push.branches: ['release-*']` thành `on.push.tags: ['v*']` để tự động phát hành khi push tag phiên bản (ví dụ `v1.0.0`).
2. **Thiếu quyền push lên GHCR**: Thêm `permissions: { contents: read, packages: write }` cho job `image` để `GITHUB_TOKEN` có quyền đăng tải container image lên `ghcr.io`.
3. **Sai phiên bản Java**: Đổi `java-version: '11'` thành `'17'` cho khớp với `JavaLanguageVersion.of(17)` trong `app/build.gradle`.
4. **Sai thư mục chạy Gradle**: Thêm `working-directory: app` và chuẩn hoá quyền thực thi `gradlew` trước khi chạy `./gradlew test --no-daemon` (vì `gradlew` nằm trong `app/`, không ở thư mục gốc).
5. **Sai Docker build context và chuẩn hoá tên image**: Đổi `context: .` thành `context: ./app` (nơi chứa `Dockerfile`), thêm `docker/setup-buildx-action@v3` và chuyển `github.repository_owner` sang chữ thường để hợp lệ với GHCR.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Hỗ trợ hoàn thiện các phần còn lại (Dockerfile, docker-compose, CI, sửa lỗi `junior/` và `release.yml`). | Viết multi-stage `app/Dockerfile` (JDK 17 build + JRE 17 runtime non-root), `docker-compose.yml` gốc, `.github/workflows/ci.yml`, sửa 5 lỗi trong `junior/` và 5 lỗi trong `release.yml`. | Giữ toàn bộ vì đã đối chiếu trực tiếp với `app/build.gradle`, `application.properties`, `junior/docker-compose.yml`, `junior/nginx/default.conf` và chạy kiểm thử `./gradlew test`. |
