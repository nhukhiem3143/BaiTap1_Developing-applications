# Phần F: Gỡ Lỗi & Monitoring

**Mục tiêu:** Debug, health check, giới hạn resources, optimize performance

---

## F.1: Debug Container Bị Lỗi

### Tình Huống 1: Container Restart Liên Tục

**Triệu chứng:**
```bash
docker-compose ps
# STATUS: Restarting (1) 2s ago
```

**Nguyên nhân:**
- App crash khi startup
- Missing dependencies
- Port bị dùng rồi
- Config file sai

**Giải pháp:**

```bash
# Bước 1: Xem logs chi tiết
docker logs myapi

# Output ví dụ:
# Traceback (most recent call last):
#   File "/app/app.py", line 5, in <module>
#     from flask import Flask
# ModuleNotFoundError: No module named 'flask'

# Bước 2: Check Dockerfile/requirements.txt
cat myapi/Dockerfile
cat myapi/requirements.txt

# Bước 3: Fix lỗi (thêm vào requirements.txt)
echo "Flask==2.3.3" >> myapi/requirements.txt

# Bước 4: Rebuild & restart
docker-compose down
docker-compose up -d
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 1: Terminal, `docker logs myapi`, hiển thị error traceback

---

### Tình Huống 2: Port Bị Dùng Rồi

**Triệu chứng:**
```
Error response from daemon: Ports are not available
```

**Giải pháp:**

```bash
# Bước 1: Tìm process dùng port 9630
sudo lsof -i :9630
# OUTPUT: PID xxx

# Bước 2: Kill process
kill -9 xxx

# Bước 3: Thử chạy lại
docker-compose restart myapi
```

---

### Tình Huống 3: Permission Denied

**Triệu chứng:**
```
Permission denied while trying to connect
```

**Giải pháp:**

```bash
# Thêm user vào docker group
sudo usermod -aG docker $USER
newgrp docker

# Hoặc dùng sudo
sudo docker-compose ps
```

---

## F.2: Health Check Config

### Chi Tiết Health Check trong docker-compose.yml

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:9630/health"]
  interval: 10s      # Kiểm tra mỗi 10 giây
  timeout: 5s        # Timeout mỗi check 5 giây
  retries: 3         # Retry 3 lần rồi fail

  # Kết quả:
  # - Sau 30 giây (10s × 3 retries): Still starting
  # - Sau 1 phút: Healthy (nếu tất cả pass)
  # - Nếu fail 3 lần liên tiếp: Unhealthy → Container restart
```

### Types của Health Check

**1. CMD (Shell command)**
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:9630/health"]
```

**2. CMD-SHELL**
```yaml
healthcheck:
  test: ["CMD-SHELL", "curl -f http://localhost:9630 || exit 1"]
```

**3. Simple HTTP GET**
```yaml
healthcheck:
  test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost/health"]
```

### Kiểm Tra Health Status

```bash
# Xem chi tiết health của container
docker inspect myapi --format='{{.State.Health.Status}}'
# Output: healthy

# Xem lịch sử health checks
docker inspect myapi | grep -A 20 '"Health"'
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 2: Terminal, `docker inspect` health, output "healthy"

---

## F.3: Giới Hạn Resources

### Tại Sao Cần Limit Resources?

Nếu không giới hạn, 1 service lỗi có thể chiếm hết RAM/CPU → máy ảo crash

### Cấu Hình Limits

**Trong docker-compose.yml:**

```yaml
services:
  myapi:
    ...
    deploy:
      resources:
        limits:
          cpus: '0.5'        # Max 50% 1 CPU
          memory: 512M       # Max 512 MB RAM
        
        reservations:        # Guaranteed resources
          cpus: '0.25'       # Min 25% CPU
          memory: 256M       # Min 256 MB RAM
```

### Ví Dụ Cấu Hình Toàn Bộ

```yaml
version: '3.8'

services:
  mynginx:
    image: nginx:latest
    container_name: mynginx
    deploy:
      resources:
        limits:
          memory: 256M      # Web server nhẹ
        reservations:
          memory: 128M

  mynodered:
    image: nodered/node-red:latest
    container_name: mynodered
    deploy:
      resources:
        limits:
          memory: 512M      # Node-RED cần nhiều RAM
          cpus: '1.0'
        reservations:
          memory: 256M
          cpus: '0.5'

  myapi:
    build:
      context: ./myapi
      dockerfile: Dockerfile
    container_name: myapi
    deploy:
      resources:
        limits:
          memory: 256M      # Flask app nhẹ
          cpus: '0.5'
        reservations:
          memory: 128M
          cpus: '0.25'
```

---

## F.4: Monitor Resource Usage

### Real-time Monitoring

```bash
# Xem CPU & Memory realtime
docker stats

# Output:
# CONTAINER      CPU %    MEM USAGE / LIMIT
# mynginx        0.01%    8.5MiB / 256MiB
# mynodered      2.5%     120MiB / 512MiB
# myapi          0.05%    45MiB / 256MiB

# Thoát: Ctrl+C
```

### Monitor Một Container

```bash
# Chỉ myapi
docker stats myapi

# Không show header
docker stats --no-stream

# Export JSON
docker stats --format "{{json .}}"
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 3: Terminal, `docker stats`, hiển thị CPU/Memory real-time

---

### Kiểm Tra Memory Limit Có Hoạt Động

```bash
# Tạo stress test
docker run --rm -it \
  -m 256m \
  --name stress-test \
  progrium/stress \
  --vm 1 --vm-bytes 256m --vm-hang 60

# Mở terminal khác, xem stats
docker stats stress-test

# Sẽ thấy memory capped ở 256M
```

---

## F.5: Logs Management

### View Logs Chi Tiết

```bash
# Logs realtime
docker-compose logs -f myapi

# Logs từ 5 phút trước
docker logs --since 5m myapi

# Logs 100 dòng cuối cùng
docker logs --tail 100 myapi

# Logs với timestamp
docker logs --timestamps myapi

# Logs từ múi giờ cụ thể (UTC)
docker logs --until 2026-04-10T00:00:00Z myapi
```

---

### Save Logs Ra File

```bash
# Lưu logs vào file
docker logs myapi > myapi.log 2>&1

# Lưu logs tất cả services
docker-compose logs > all-services.log

# Lưu logs realtime
docker-compose logs -f > app.log &
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 4: Terminal, `docker-compose logs`, output logs

---

## F.6: Các Lệnh Debug Hữu Ích

### Exec Into Container

```bash
# Chạy shell trong running container
docker exec -it myapi /bin/bash

# Hoặc sh (trong Alpine)
docker exec -it myapi sh

# Bây giờ trong container:
ls -la /app
cat app.py
ps aux
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 5: Terminal, `docker exec -it myapi /bin/bash`, chạy commands

---

### Check Network Connectivity

```bash
# Từ bên trong container, ping service khác
docker exec myapi ping mynodered

# Hoặc curl
docker exec myapi curl http://mynodered:1880

# Hoặc kiểm tra port mở
docker exec myapi ss -tlnp
```

---

### Inspect Container Config

```bash
# Xem tất cả config của container
docker inspect myapi

# Xem một field cụ thể
docker inspect myapi --format='{{.Config.Image}}'
docker inspect myapi --format='{{.NetworkSettings.IPAddress}}'

# Xem volumes mounted
docker inspect myapi --format='{{json .Mounts}}'
```

---

## F.7: Performance Optimization

### 1. Optimize Dockerfile

**Before (Hạn chế):**
```dockerfile
FROM python:3.9            # 900MB
RUN pip install Flask       # Không cache
COPY . .
RUN pip install -r requirements.txt
```

**After (Tối ưu):**
```dockerfile
FROM python:3.9-slim       # 150MB (gọn hơn)
WORKDIR /app

# Copy & install requirements trước (reuse layer)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy source code sau
COPY app.py .

# Health check
HEALTHCHECK --interval=10s CMD curl -f http://localhost:9630/health || exit 1

EXPOSE 9630
CMD ["python", "app.py"]
```

**Size Comparison:**
```bash
# Before: ~950MB
# After: ~300MB
```

---

### 2. Use .dockerignore

**Tạo file ~/myapp/.dockerignore:**
```
__pycache__/
*.pyc
.git
.gitignore
README.md
.env
venv/
.DS_Store
```

---

### 3. Multi-Stage Build (Advanced)

```dockerfile
# Stage 1: Build
FROM python:3.9-slim as builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Stage 2: Runtime (nhẹ hơn)
FROM python:3.9-slim
WORKDIR /app
# Copy chỉ installed packages (không cần build tools)
COPY --from=builder /usr/local/lib/python3.9/site-packages /usr/local/lib/python3.9/site-packages
COPY app.py .
EXPOSE 9630
CMD ["python", "app.py"]
```

---

## F.8: Restart Policies

**Tùy chọn restart trong docker-compose:**

```yaml
services:
  myapi:
    restart: always              # Luôn restart nếu exit

  mynodered:
    restart: unless-stopped      # Restart trừ khi manually stopped

  mynginx:
    restart: on-failure          # Restart chỉ nếu exit code != 0
    restart_policy:
      condition: on-failure
      delay: 5s                  # Đợi 5s trước restart
      max_attempts: 3            # Thử tối đa 3 lần
      window: 60s                # Trong vòng 60s
```

**So sánh:**
```
always:           → Luôn restart (ngay cả khi manual stop, lúc reboot)
unless-stopped:   → Restart trừ khi manual stop
on-failure:       → Chỉ restart nếu crash (exit code != 0)
no:               → Không restart (default)
```

---

## 📌 Tóm Tắt Phần F

- ✅ Debug containers bằng `docker logs`
- ✅ Cấu hình health check
- ✅ Giới hạn CPU & Memory cho containers
- ✅ Monitor real-time bằng `docker stats`
- ✅ Lưu logs ra file
- ✅ Exec vào container để debug
- ✅ Optimize Dockerfile (slim, multi-stage)
- ✅ Cấu hình restart policies

**Checklist Debug:**
```
[ ] Logs không lỗi?              docker logs myapi
[ ] Health check passing?        docker ps → STATUS
[ ] Resources không quá?         docker stats
[ ] Network connectivity OK?     docker exec myapi ping mynodered
[ ] Config file mount đúng?      docker inspect myapi → Mounts
```

---

**Tiếp theo:** [Phần G - Triển Khai Public & Q&A](./G.md) ➡️
