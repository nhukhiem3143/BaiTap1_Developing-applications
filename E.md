# Phần E: Triển Khai Ứng Dụng (Docker Compose)

**Mục tiêu:** Chạy tất cả services bằng docker-compose, kiểm tra hoạt động

---

## E.1: Chạy Docker Compose Lần Đầu

### Bước 1: Chuẩn Bị

Đảm bảo cấu trúc thư mục:

```bash
cd ~/myapp
tree .  # Hoặc: find . -type f | grep -E "\.(yml|html|py|conf)$"
```

**Kết quả mong đợi:**
```
.
├── docker-compose.yml
├── nginx/
│   └── nginx.conf
├── myweb/
│   └── index.html
├── myapi/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
└── nodered/
    └── (sẽ tự sinh)
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 1: Terminal, liệt kê cấu trúc thư mục myapp

---

### Bước 2: Build & Run Docker Compose

```bash
cd ~/myapp

# Build images & start all services
docker-compose up -d

# Output:
# [+] Running 5/5
#  ✔ Network myapp_mynetwork Created
#  ✔ Container myapi       Created
#  ✔ Container mynodered   Created
#  ✔ Container mynginx     Created
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 2: Terminal, chạy `docker-compose up -d`, hiển thị containers created

---

### Bước 3: Kiểm Tra Containers Đang Chạy

```bash
# Liệt kê containers đang chạy
docker-compose ps

# Output:
# NAME         IMAGE               STATUS       PORTS
# mynginx      nginx:latest        Up 10s       0.0.0.0:80->80/tcp
# mynodered    nodered/node-red    Up 5s        0.0.0.0:1880->1880/tcp
# myapi        myapp-api:latest    Up 3s        0.0.0.0:9630->9630/tcp
```

**Kiểm tra:**
- ✅ `Up X seconds` = Container đang chạy
- ❌ `Restarting` = Container bị lỗi, liên tục restart

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 3: Terminal, `docker-compose ps`, tất cả containers Up

---

## E.2: Kiểm Tra Logs

### Xem Logs Của Từng Service

```bash
# Logs Nginx
docker logs mynginx

# Logs Node-RED
docker logs mynodered

# Logs API
docker logs myapi

# Logs tất cả (streaming)
docker-compose logs -f

# Thoát: Ctrl+C
```

**Ví dụ output thành công:**

```
# myapi logs:
 * Running on http://0.0.0.0:9630
 * Debug mode: off

# mynodered logs:
Welcome to Node-RED
[info] Server now running at http://127.0.0.1:1880
[info] Flows loaded successfully

# mynginx logs:
[notice] master process started
[notice] worker process started
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 4: Terminal, `docker logs`, logs của mỗi service

---

## E.3: Test Services Qua Port

### Bước 1: Test Nginx (Port 80)

**Từ Windows CMD:**
```bash
curl http://192.168.100.123/
# Hoặc mở browser: http://192.168.100.123
```

**Kỳ vọng:** Hiển thị index.html với thông tin cá nhân

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 5: Browser, mở http://192.168.100.123, hiển thị index.html

---

### Bước 2: Test Node-RED (Port 1880)

**Từ Windows Browser:**
```
http://192.168.100.123:1880
```

**Kỳ vọng:**
- Trang login Node-RED (nếu bắt buộc login ở C.5)
- Hoặc dashboard Node-RED

**Login với:**
- Username: `admin`
- Password: `password` (mật khẩu mặc định)

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 6: Browser, Node-RED login page

---

### Bước 3: Test Flask API (Port 9630)

```bash
# Từ Windows CMD
curl "http://192.168.100.123:9630/tinh-vat?tien=100000"

# Output:
# {
#   "so_tien_goc": 100000,
#   "vat_rate": "10%",
#   "tien_vat": 10000,
#   "tong_cong": 110000,
#   "currency": "VND"
# }
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 7: CMD/Powershell, curl API, JSON response

---

## E.4: Test Proxy Qua Nginx

### Bước 1: Test /api Endpoint (Nginx Proxy)

```bash
# Proxy endpoint /api → Flask API
curl "http://192.168.100.123/api?tien=50000"

# Kỳ vọng: Cùng response JSON
# {
#   "so_tien_goc": 50000,
#   ...
# }
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 8: CMD, curl qua Nginx proxy `/api`, kết quả thành công

---

### Bước 2: Test /nodered Endpoint

```bash
# Proxy endpoint /nodered → Node-RED
curl "http://192.168.100.123:80/nodered/"

# Hoặc mở browser:
# http://192.168.100.123/nodered/
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 9: Browser, truy cập /nodered qua Nginx proxy

---

## E.5: Tạo Flow Node-RED Đơn Giản

### Bước 1: Truy Cập Node-RED Dashboard

1. Mở: `http://192.168.100.123:1880`
2. Login (nếu cần): admin / password
3. Click **"Create new flow"** (hoặc dùng flow mặc định)

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 10: Node-RED dashboard, Tab Flow 1

---

### Bước 2: Drag Nodes

1. **Left panel** → tìm **"http in"**
2. Drag vào canvas
3. Configure:
   - **Method:** GET
   - **URL:** /api/hello

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 11: Node-RED, drag http in node, cấu hình URL

---

### Bước 3: Thêm Function Node

1. Drag **"function"** node vào canvas
2. Connect: `http in` → `function`
3. Configure function:

```javascript
msg.payload = {
    message: "Hello from Node-RED!",
    timestamp: new Date().toISOString(),
    method: msg.req.method
};
return msg;
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 12: Node-RED function editor, code JavaScript

---

### Bước 4: Thêm HTTP Response

1. Drag **"http response"** node
2. Connect: `function` → `http response`
3. Deploy

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 13: Node-RED flow: http in → function → http response

---

### Bước 5: Test Flow

```bash
# Test flow
curl "http://192.168.100.123:1880/api/hello"

# Output:
# {
#   "message": "Hello from Node-RED!",
#   "timestamp": "2026-04-09T...",
#   "method": "GET"
# }
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 14: CMD, curl Node-RED endpoint, JSON response

---

## E.6: Test HTML + JavaScript Integration

### Bước 1: Cập Nhật index.html

File index.html (từ C.2) đã có JavaScript tự động gọi `/api`.

Kiểm tra:
1. Mở: `http://192.168.100.123`
2. Nhập số tiền (vd: 200000)
3. Click **"Gọi API"**
4. Kỳ vọng: Thấy JSON response

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 15: Browser, trang chính, nhập tiền, click gọi API, kết quả

---

### Bước 2: Kiểm Tra Network Tab

**Chrome DevTools:**
1. Bấm F12 → Network tab
2. Nhập tiền, click "Gọi API"
3. Thấy request `GET /api?tien=...`
4. Response: JSON từ Flask API

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 16: Chrome DevTools Network tab, request/response /api

---

## E.7: Health Check & Monitoring

### Bước 1: Kiểm Tra Health của Containers

```bash
# Xem health status
docker ps --format "table {{.Names}}\t{{.Status}}"

# Output:
# NAMES       STATUS
# mynginx     Up 5 minutes (healthy)
# mynodered   Up 5 minutes (healthy)
# myapi       Up 5 minutes (healthy)
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 17: Terminal, `docker ps --format`, status healthy

---

### Bước 2: Monitor Resource Usage

```bash
# Xem CPU & Memory của mỗi container
docker stats

# Output:
# CONTAINER   CPU %   MEM USAGE / LIMIT
# mynginx     0.01%   10.5MiB / 512MiB
# mynodered   1.5%    85MiB / 512MiB
# myapi       0.05%   45MiB / 256MiB

# Thoát: Ctrl+C
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 18: Terminal, `docker stats`, hiển thị CPU/Memory

---

## 📌 Tóm Tắt Phần E

- ✅ Chạy `docker-compose up -d` để start tất cả services
- ✅ Kiểm tra `docker-compose ps` để xem status
- ✅ Xem logs: `docker logs` từng service
- ✅ Test port 80 (Nginx), 1880 (Node-RED), 9630 (Flask)
- ✅ Test proxy qua Nginx: `/api`, `/nodered/`
- ✅ Tạo Node-RED flow đơn giản
- ✅ Test HTML + JavaScript gọi API
- ✅ Monitor health check & resource usage

**Troubleshooting:**

| Vấn Đề | Giải Pháp |
|--------|----------|
| Container restart liên tục | Xem logs: `docker logs myapi` |
| Không thể connect port 80 | Check firewall: `sudo ufw status` |
| Nginx trả 404 Not Found | Kiểm tra nginx.conf, xem logs |
| Node-RED không load | Đợi thêm, xem logs, khởi động lại |
| API không trả dữ liệu | Test trực tiếp port 9630, kiểm tra app.py |

---

**Tiếp theo:** [Phần F - Gỡ Lỗi & Monitoring](./F.md) ➡️
