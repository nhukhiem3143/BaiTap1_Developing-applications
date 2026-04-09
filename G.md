# Phần G: Triển Khai Public & Q&A

**Mục tiêu:** Công khai ứng dụng bằng Cloudflare Tunnel, trả lời các câu hỏi chuyên sâu

---

## G.1: Cloudflare Tunnel Setup

### Bước 1: Tạo Tunnel Trên Cloudflare

1. Vào **Cloudflare Dashboard**: https://dash.cloudflare.com
2. Chọn domain: **nhukhiem.id.vn**
3. Vào mục **"Networks"** (hoặc **"Access"**)
4. Chọn **"Tunnels"**
5. Click **"Create a tunnel"**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 1: Cloudflare Dashboard, tìm Tunnels

---

### Bước 2: Chọn Loại Connector

1. Chọn **"Cloudflared"** (Docker)
2. Đặt tên tunnel: `myapp-tunnel`
3. Click **"Save and continue"**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 2: Tạo tunnel, chọn cloudflared, đặt tên

---

### Bước 3: Lấy Token

Cloudflare sẽ hiển thị:

```
cloudflare/cloudflared:latest run --token [VERY_LONG_TOKEN_HERE]
```

**📌 Ghi lại token này, rất quan trọng!**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 3: Cloudflare display token, copy token

---

### Bước 4: Cấu Hình .env File

**Tạo file ~/myapp/.env:**

```bash
cd ~/myapp
nano .env
```

**Nhập:**
```env
CLOUDFLARE_TOKEN=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Hoặc copy-paste từ Cloudflare tunnel token
CLOUDFLARE_TOKEN=<YOUR_VERY_LONG_TOKEN>
```

**Lưu & Thoát:**
```
Ctrl+O → Enter
Ctrl+X
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 4: Nano editor, nhập CLOUDFLARE_TOKEN vào .env

---

### Bước 5: Thêm .gitignore

```bash
cd ~/myapp
echo ".env" >> .gitignore
```

**Kiểm tra:**
```bash
cat .gitignore
# Output: .env
```

---

### Bước 6: Cập Nhật docker-compose.yml

Uncomment service `mycloudflared`:

```yaml
services:
  ...
  
  mycloudflared:
    image: cloudflare/cloudflared:latest
    container_name: mycloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TOKEN}
    networks:
      - mynetwork
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 5: Nano editor, uncomment mycloudflared service

---

### Bước 7: Start Tunnel

```bash
cd ~/myapp

# Restart docker-compose để load .env
docker-compose down
docker-compose up -d

# Kiểm tra tunnel container
docker logs mycloudflared

# Output mong đợi:
# Tunnel registered successfully
# Your tunnel is now connected
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 6: Terminal, `docker logs mycloudflared`, tunnel connected

---

## G.2: Cấu Hình Public Router

### Bước 1: Quay Lại Cloudflare

1. Vào **Tunnels** → chọn tunnel `myapp-tunnel` vừa tạo
2. Click **"Configure"**
3. Phần **"Public Hostnames"**, click **"Add a public hostname"**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 7: Cloudflare, configure tunnel, add public hostname

---

### Bước 2: Tạo Router

**Thêm Public Hostname:**

| Subdomain | Domain | Service |
|-----------|--------|---------|
| nhukhiem | nhukhiem.id.vn | http://mynginx:80 |

**Hoặc dạng form:**
- **Subdomain:** nhukhiem (hoặc để trống = root)
- **Domain:** nhukhiem.id.vn
- **Type:** HTTP
- **URL:** http://mynginx:80

Click **"Save"**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 8: Add public hostname, điền subdomain/domain/service

---

### Bước 3: Kiểm Tra Public Access

Mở browser, truy cập:

```
https://nhukhiem.id.vn
```

**Kỳ vọng:**
- Hiển thị index.html từ Nginx
- Không cần biết IP của Ubuntu
- HTTPS tự động (Cloudflare SSL)

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 9: Browser, https://nhukhiem.id.vn hiển thị trang chủ

---

### Bước 4: Test Các Endpoint Public

```bash
# Test API qua tunnel
curl "https://nhukhiem.id.vn/api?tien=100000"

# Test Node-RED (nếu muốn public)
# curl "https://nhukhiem.id.vn/nodered/"

# Output: JSON từ Flask API
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 10: CMD, curl qua domain public, JSON response

---

## G.3: Các Câu Hỏi & Trả Lời

---

### **Q1: Tại Sao Phải Dùng Nginx Làm Reverse Proxy Mà Không Trỏ Thẳng Tunnel Vào Node-RED?**

**Trả lời:**

1. **Quản Lý Tập Trung:**
   - Nginx là điểm vào duy nhất cho tất cả services
   - Dễ cấu hình routing: `/api` → Flask, `/nodered/` → Node-RED
   - Một địa chỉ duy nhất (`nhukhiem.id.vn`) phục vụ mọi service

2. **Bảo Mật:**
   - Ẩn chi tiết bên trong (cổng 1880, 9630 không expose public)
   - Proxy có thể thêm security headers, rate limiting
   - Kiểm soát access từ một điểm

3. **Performance:**
   - Nginx rất nhẹ, xử lý request nhanh
   - Load balancing nếu có nhiều backend
   - Caching static files

4. **Flexibility:**
   - Thay đổi backend không phải thay đổi public URL
   - Dễ thêm services mới
   - Implement SSL/TLS tập trung

**Ví dụ:**
```
Client → https://nhukhiem.id.vn/api
                ↓
            (Tunnel)
                ↓
            Nginx (reverse proxy)
                ↓
        /api → http://myapi:9630
        /nodered/ → http://mynodered:1880
        / → http://myweb/
```

---

### **Q2: Sự Khác Biệt Giữa Mount File Và Mount Thư Mục Là Gì?**

**Trả lời:**

| Aspect | Mount Thư Mục | Mount File |
|--------|---------------|-----------|
| **Syntax** | `./folder:/data` | `./file.conf:/etc/app.conf` |
| **Use Case** | Data persistence | Single config file |
| **Thay đổi** | File trong folder thay → container nhìn thấy ngay | File thay → container cần restart |
| **Xóa** | Xóa folder bên ngoài → container vẫn có data | Xóa file → container không thấy |
| **Ví dụ** | Node-RED data, MySQL database | Nginx config, App settings |
| **Initial Empty** | Folder rỗng → mount rỗng → app tự sinh | File rỗng → container error |

**Ví dụ Cụ Thể:**

```yaml
volumes:
  # Mount thư mục (Node-RED data)
  - ./nodered:/data           # Folder có thể là rỗng, app tự sinh files
  
  # Mount file (Nginx config)
  - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    # File PHẢI đã tồn tại, không được rỗng
    # :ro = read-only
```

---

### **Q3: Nếu Thay Đổi File index.html Ở Máy Ubuntu, Nội Dung Trên Web Có Thay Đổi Ngay Không? Tại Sao?**

**Trả lời: CÓ, Thay Đổi Ngay Lập Tức**

**Tại sao:**
```
File trên host: ~/myapp/myweb/index.html (thay đổi)
        ↓ (Mount: ./myweb:/myweb:ro)
File trong container: /myweb/index.html
        ↓
Nginx serve file này
```

- Mount là **symbolic link** thực sự, không copy
- Khi file thay đổi trên host, container thấy ngay
- Nginx không cache file (hoặc cache rất ngắn)

**Thử nghiệm:**

```bash
# Lúc 1: Edit index.html
echo "<h1>Version 1</h1>" > ~/myapp/myweb/index.html

# Browser: curl http://192.168.100.123
# Kết quả: Version 1

# Lúc 2: Thay đổi
echo "<h1>Version 2</h1>" > ~/myapp/myweb/index.html

# Browser: Reload trang
# Kết quả: Version 2 (thấy ngay)
```

---

### **Q4: `restart: always` Hoặc `restart: unless-stopped` Để Làm Gì?**

**Trả lời:**

| Policy | Hành Động | Sử Dụng |
|--------|----------|--------|
| `always` | Luôn restart nếu container exit | Critical services (Nginx, API) |
| `unless-stopped` | Restart trừ khi manually stop | Services không critical (Node-RED) |
| `on-failure` | Chỉ restart nếu exit code != 0 | Test containers |
| `no` | Không restart | Data containers |

**Ví dụ thực tế:**

```yaml
services:
  mynginx:
    restart: always           # ← Critical: Luôn chạy
  
  myapi:
    restart: always           # ← Critical: App phải lên
  
  mynodered:
    restart: unless-stopped   # ← Non-critical: Có thể stop
```

**Khi nào được trigger:**

```
Scenario 1: Container crash (exit code != 0)
  → always: Restart (✓)
  → unless-stopped: Restart (✓) nếu chưa manual stop
  
Scenario 2: Docker daemon restart
  → always: Start container (✓)
  → unless-stopped: Start nếu chưa stop manual (✓)
  
Scenario 3: Manual stop (docker stop myapi)
  → always: Start lại (restart)
  → unless-stopped: Không start (stay stopped)
```

---

### **Q5: Cách Khai Báo Tất Cả Services Dùng Chung 1 Network?**

**Trả lời:**

**Định nghĩa Network ở cuối file:**

```yaml
version: '3.8'

services:
  mynginx:
    ...
    networks:
      - mynetwork    # ← Chỉ định network

  mynodered:
    ...
    networks:
      - mynetwork

  myapi:
    ...
    networks:
      - mynetwork

  mycloudflared:
    ...
    networks:
      - mynetwork

# Định nghĩa network
networks:
  mynetwork:
    driver: bridge         # Default driver
    # Optional:
    # driver_opts:
    #   com.docker.network.bridge.name: myapp_net
```

**Lợi Ích:**

1. **Service Discovery:** Container có thể ping nhau bằng tên
   ```bash
   # Từ myapi, ping Node-RED bằng tên service
   docker exec myapi ping mynodered
   # ✓ Hoạt động vì cùng network
   ```

2. **Isolation:** Services không trong network không thể connect
   - Bảo mật hơn

3. **Environment Variable Sharing:**
   ```bash
   # Services có thể đọc biến môi trường của nhau
   docker exec myapi curl http://mynodered:1880
   ```

4. **Hostname Resolution:**
   ```yaml
   # Trong nginx.conf
   proxy_pass http://myapi:9630;  # ← Hostname tự động resolve
   ```

---

### **Q6: Cloudflare Token & .env - Tại Sao Quan Trọng Về Bảo Mật?**

**Trả lời:**

**Nếu commit token lên GitHub:**

```bash
git add docker-compose.yml
git commit -m "Add tunnel"
git push
```

**Vấn đề:**
- Token public trên GitHub
- Bất cứ ai cũng có thể access Cloudflare account
- Hacker có thể:
  - Xóa tunnel
  - Redirect traffic
  - Access private services
  - Manipulate DNS

**Giải pháp:**

```bash
# 1. Tạo .env file
echo "CLOUDFLARE_TOKEN=secret_token_here" > .env

# 2. Thêm vào .gitignore
echo ".env" >> .gitignore

# 3. Verify
cat .gitignore  # Phải có .env

# 4. Docker sẽ load từ .env
docker-compose up -d

# 5. Khi push GitHub, .env không được include
git status  # .env phải ở "Untracked"
```

**Best Practice:**

```yaml
# docker-compose.yml (public)
services:
  mycloudflared:
    command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TOKEN}
    # ↑ Dùng variable, không hardcode
```

```bash
# .env (private - đừng commit)
CLOUDFLARE_TOKEN=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

```
# .gitignore (public)
.env
.env.local
*.log
__pycache__/
```

---

### **Q7: Tại Sao Thêm Hậu Tố `:ro` Khi Mount Nginx Config?**

**Trả lời: Read-Only Protection**

```yaml
volumes:
  # Không có :ro (read-write)
  - ./nginx/nginx.conf:/etc/nginx/nginx.conf
  # Container CÓ THỂ sửa file (nguy hiểm)
  
  # Có :ro (read-only)
  - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
  # Container KHÔNG ĐƯỢC sửa file (an toàn)
```

**Lợi Ích:**

1. **Bảo vệ config:**
   - Nếu app bị hack, hacker không thể sửa config
   - Config luôn khớp với git repository

2. **Intentional:**
   - Rõ ràng: file này chỉ đọc
   - Nếu app cần sửa → lỗi → phát hiện sớm

3. **Best Practice:**
   ```yaml
   volumes:
     # Config files: read-only
     - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
     - ./nodered/settings.js:/data/settings.js:ro
     
     # Data folders: read-write
     - ./nodered/flows:/data/flows
     - ./myweb:/myweb:ro        # Static files: read-only
   ```

---

### **Q8: Khi Dùng Cloudflare Tunnel - Có Cần Mở Cổng Nữa Không?**

**Trả lời: KHÔNG CẦN**

**Hình Ảnh Flow:**

```
Không dùng Tunnel:
  Client → Port 80 (mở trên router) → Ubuntu:80

Dùng Cloudflare Tunnel:
  Client → Cloudflare Tunnel → Ubuntu (cổng kín, không mở)
  
  Tunnel tạo outbound connection từ Ubuntu → Cloudflare
  (Không cần inbound connection)
```

**Chi Tiết:**

```yaml
# Cấu hình với Tunnel
services:
  mynginx:
    ports:
      - "80:80"              # ← Không cần mở port router
    networks:
      - mynetwork
  
  mycloudflared:
    command: tunnel run --token ${CLOUDFLARE_TOKEN}
    # ↑ Tunnel tạo outbound connection
```

**So Sánh:**

| Aspect | Tunnel | Trực Tiếp |
|--------|--------|-----------|
| **Cần mở port** | ❌ Không | ✅ Có |
| **Firewall** | Không cần allow | Phải allow port 80/443 |
| **Router NAT** | Không cần port forward | Phải port forward |
| **Dynamic IP** | ✅ OK (Tunnel tự reconnect) | ❌ Rắc rối |
| **HTTPS** | ✅ Tự động (Cloudflare) | Phải buy SSL certificate |
| **DDoS Protection** | ✅ Có (Cloudflare) | ❌ Không |

---

## 📌 Tóm Tắt Phần G

- ✅ Tạo Cloudflare Tunnel
- ✅ Lấy Token, lưu vào .env
- ✅ Uncomment mycloudflared trong docker-compose
- ✅ Cấu hình public hostname
- ✅ Truy cập https://nhukhiem.id.vn public
- ✅ Hiểu 8 câu hỏi chuyên sâu
- ✅ Apply best practices

**Checklist Finalization:**

```
[ ] .env có CLOUDFLARE_TOKEN?
[ ] .gitignore có .env?
[ ] docker-compose.yml dùng ${CLOUDFLARE_TOKEN}?
[ ] Tunnel connected (docker logs)?
[ ] Public hostname pointing to mynginx?
[ ] https://nhukhiem.id.vn accessible?
[ ] API /api endpoint hoạt động?
[ ] Firewall không cần mở?
```

---

## 🎉 HOÀN THÀNH BÀI TẬP

**Bước cuối cùng: Push GitHub**

```bash
# Tại ~/myapp
git init
git add -A
git status  # Kiểm tra .env KHÔNG được add

git commit -m "Deploy Docker Compose app with Cloudflare Tunnel"
git branch -M main
git remote add origin https://github.com/[YOUR_USERNAME]/bai-tap-01.git
git push -u origin main
```

**Gửi Link:**

1. Tạo README.md với link đến các file A.md, B.md, ... G.md
2. Mỗi file chứa ảnh + chú thích
3. Push lên GitHub
4. Copy link repo vào Google Sheet: [Sheet Link](https://docs.google.com/spreadsheets/d/1zftQMj748nRpS-_br4_jdHZocNVvo848zqxCGcTy4uU/)

**Kết quả Mong Đợi:**

```
✅ Domain: nhukhiem.id.vn (Cloudflare DNS)
✅ Ubuntu 24.04 + Docker + Docker Compose
✅ Nginx (Port 80) + Node-RED (Port 1880) + Flask API (Port 9630)
✅ index.html + Nginx Config + docker-compose.yml
✅ Health checks & Resource limits
✅ Cloudflare Tunnel + Public URL
✅ GitHub repo + README.md + Markdown files
```

---

**Thành công! 🚀**
