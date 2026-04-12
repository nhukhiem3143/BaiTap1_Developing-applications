# Phần F - Gỡ Lỗi & Monitoring

> **Sinh viên:** Nguyễn Như Khiêm - MSSV: K225480106030

---

## F.1. Kiểm Tra Trạng Thái Containers

```bash
cd ~/myapp

# Xem tất cả container
docker compose ps

# Xem chi tiết hơn
docker ps -a
```

![](images/img-2026-04-12-17-59-30.png)

Nếu có container nào bị `restarting` hoặc `exited`, cần xem log để tìm lỗi.

---

## F.2. Xem Log Từng Service

```bash
# Xem log nginx
docker logs mynginx

# Xem log Flask API
docker logs myapi

# Xem log Node-RED
docker logs mynodered

# Xem log realtime (follow)
docker logs -f myapi

# Xem 50 dòng log gần nhất
docker logs --tail 50 mynginx
```

![](images/img-2026-04-12-18-00-21.png)

---

## F.3. Healthcheck cho myapi

File `docker-compose.yml` đã khai báo healthcheck:

```yaml
myapi:
  ...
    # ✅ Healthcheck
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9630/api/cau-do"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
```

Kiểm tra trạng thái health:

```bash
docker inspect myapi | grep -A 10 '"cau-do"'
```

---

## F.4. Giới Hạn Tài Nguyên (Resource Limits)

File `docker-compose.yml` đã khai báo giới hạn RAM:

```yaml
services:
  myapi:
    ...
    deploy:
      resources:
        limits:
          memory: 256M

  mynodered:
    ...
    deploy:
      resources:
        limits:
          memory: 512M
```

---

## F.5. Theo Dõi RAM/CPU Realtime

```bash
# Xem stats tất cả container
docker stats

```

![](images/img-2026-04-12-18-11-04.png)

---

## F.6. Một Số Lỗi Thường Gặp & Cách Xử Lý

### ❌ Lỗi: `Port already in use`

```
Error: Bind for 0.0.0.0:80 failed: port is already allocated
```

**Xử lý:**

```bash
# Tìm process đang dùng port 80
sudo ss -tlnp | grep :80

# Hoặc
sudo fuser 80/tcp

# Kill process đó
sudo kill -9 <PID>
```

---

### ❌ Lỗi: `nginx: [emerg] unknown directive`

**Nguyên nhân:** Sai cú pháp trong `nginx.conf`

**Xử lý:**

```bash
# Validate cú pháp nginx trước khi restart
docker compose exec mynginx nginx -t

# Nếu OK sẽ thấy:
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful
```

---

### ❌ Lỗi: Node-RED không yêu cầu đăng nhập

**Nguyên nhân:** Chưa cấu hình `adminAuth` trong `settings.js` hoặc file bị ghi đè.

**Xử lý:**

```bash
# Kiểm tra lại settings.js
cat ~/myapp/nodered/settings.js | grep -A 10 "adminAuth"

# Restart Node-RED sau khi sửa
docker compose restart mynodered
```

---

### ❌ Lỗi: Flask API trả về 500

**Xử lý:**

```bash
docker logs myapi --tail 20
```

Sửa lỗi trong `app.py`, sau đó rebuild:

```bash
docker compose build myapi
docker compose up -d myapi
```

---

## F.7. Restart Nhanh Một Service

```bash
# Restart chỉ nginx
docker compose restart mynginx

# Restart toàn bộ
docker compose restart

# Stop và start lại
docker compose down
docker compose up -d
```

---

## F.8. Dọn Dẹp Docker

```bash
# Xoá container đã stop
docker container prune

# Xoá image không dùng
docker image prune

# Xoá tất cả (cẩn thận!)
docker system prune -a
```

---

## ✅ Kết Quả Phần F

| Kỹ năng               | Trạng thái      |
| --------------------- | --------------- |
| Xem log container     | ✅ Đã thực hành |
| Healthcheck cho myapi | ✅ Đã cấu hình  |
| Giới hạn RAM          | ✅ Đã cấu hình  |
| docker stats          | ✅ Đã quan sát  |
| Xử lý lỗi thường gặp  | ✅ Đã ghi lại   |

---

[⬅ Phần E](./E.md) | [⬆ README](./README.md) | [➡ Phần G: Public qua Cloudflare](./G.md)
