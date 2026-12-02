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
| 1 | Container `db` dừng ngay với lỗi `Database is uninitialized and superuser password is not specified` (xem ở `docker compose -f junior/docker-compose.yml logs db`). | `junior/docker-compose.yml` dùng biến `${POSTGRES_PASSWORD}` cho service `db`, trong khi `junior/.env.example` và service `app` dùng biến `DB_PASSWORD`. | Đổi `POSTGRES_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD is required}` trong `junior/docker-compose.yml` và copy `junior/.env.example` sang `junior/.env`. | `cp junior/.env.example junior/.env && docker compose -f junior/docker-compose.yml up -d db && docker compose -f junior/docker-compose.yml ps` |
| 2 | Service `app` không kết nối được PostgreSQL, báo `UnknownHostException: postgres` (xem ở `docker compose -f junior/docker-compose.yml logs app`). | `app` cấu hình `DB_HOST: postgres`, không khớp tên service database là `db`. | Đổi `DB_HOST: db` trong `junior/docker-compose.yml`. | `docker compose -f junior/docker-compose.yml logs app` và `curl http://localhost:8080/actuator/health` |
| 3 | Service `app` báo `Connection refused` khi khởi động lần đầu trên volume trống. | `depends_on: [db]` không chờ PostgreSQL sẵn sàng nhận kết nối; `db` và `app` chưa có `healthcheck`. | Thêm `healthcheck` cho `db` (`pg_isready -U shoplite -d shoplite`), `healthcheck` cho `app` (`wget -qO- http://localhost:8080/actuator/health`), dùng `depends_on: condition: service_healthy`, giới hạn bộ nhớ `512M` và `restart: unless-stopped` cho các service. | `docker compose -f junior/docker-compose.yml ps` (kiểm tra `db` và `app` đều `healthy`) |
| 4 | Container `proxy` (Nginx) crash với lỗi `"server" directive is not allowed here in /etc/nginx/nginx.conf:1` (xem ở `docker compose -f junior/docker-compose.yml logs proxy`). | Mount `./nginx/default.conf` (chỉ có block `server {}`) đè trực tiếp lên `/etc/nginx/nginx.conf` thay vì `/etc/nginx/conf.d/default.conf`. | Đổi volume mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` và `depends_on: app: condition: service_healthy`. | `docker compose -f junior/docker-compose.yml exec proxy nginx -t` |
| 5 | Nginx báo `host not found in upstream "shop-app"` hoặc trả `502 Bad Gateway` (xem ở `docker compose -f junior/docker-compose.yml logs proxy`). | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop-app:8080;`, sai tên service `app`. | Đổi thành `proxy_pass http://app:8080;` trong `junior/nginx/default.conf`. | `curl -i http://localhost:8080/api/products` và `curl -i http://localhost:8080/actuator/health` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai trigger sự kiện**: `on.push.branches: ['release-*']` chỉ bắt nhánh, không bắt tag → đổi thành `on.push.tags: ['release-*']`.
2. **Thiếu quyền push GHCR**: Thêm `permissions: { contents: read, packages: write }` cho job `image` để `GITHUB_TOKEN` có quyền đẩy image lên `ghcr.io`.
3. **Sai phiên bản Java**: Đổi `java-version: '11'` thành `'17'` để khớp với toolchain Java 17 trong `app/build.gradle`, đồng thời bật cache Gradle.
4. **Sai thư mục chạy Gradle**: Thêm `working-directory: app` và cấp quyền thực thi cho `gradlew` trước khi chạy `./gradlew test --no-daemon`, tách job `test` và cho job `image` phụ thuộc `needs: test` (chỉ push khi test xanh).
5. **Sai Docker build context, chuẩn hoá tên image và truyền version**: Đổi `context: .` → `context: ./app`, thêm `docker/setup-buildx-action@v3`, chuyển `github.repository_owner` sang chữ thường, truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `GET /api/version` trả đúng tên tag, và gắn thêm tag `:latest`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Nhờ AI hoàn thiện Dockerfile, docker-compose, CI workflow, sửa hệ thống `junior/` và `release.yml`. | AI tạo multi-stage `app/Dockerfile`, `docker-compose.yml`, `ci.yml`, sửa `junior/` và `release.yml`. | Ban đầu AI để user `app` trong Dockerfile và trigger `v*` trong `release.yml`. Sau khi đối chiếu đề bài, đã yêu cầu sửa lại thành user `shop`, thêm network riêng ở compose gốc, thêm `upload-artifact` tên `shoplite-jar` ở CI, thêm healthcheck + giới hạn bộ nhớ cho `app` ở `junior/`, đổi trigger `release.yml` sang tag `release-*` kèm `APP_VERSION` build-arg. |
