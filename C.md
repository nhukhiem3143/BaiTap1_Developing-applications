# Phần C: Cấu Hình Docker Compose

**Mục tiêu:** Tạo docker-compose.yml quản lý Nginx, Node-RED, web server

---

## C.1: Tạo Cấu Trúc Thư Mục

SSH vào Ubuntu:

```bash
# Đi về home directory
cd ~

# Tạo thư mục myapp
mkdir -p myapp

# Tạo các thư mục con
cd myapp
mkdir -p nginx myweb myapi nodered
```

**Kết quả:**
```
~/myapp/
├── docker-compose.yml    (sẽ tạo)
├── nginx/
│   └── nginx.conf        (sẽ tạo)
├── myweb/
│   └── index.html        (sẽ tạo)
├── myapi/                (bonus)
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
└── nodered/              (tự sinh)
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 1: Terminal, tạo thư mục `myapp` và các subfolder, chạy `ls -la`

---

## C.2: Tạo File index.html

### Bước 1: Tạo File

```bash
cd ~/myapp/myweb
sudo nano index.html
```

### Bước 2: Nhập Nội Dung

Sao chép nội dung sau vào:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trang Cá Nhân - Nhu Khiêm</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        .container {
            background: white;
            border-radius: 10px;
            padding: 40px;
            max-width: 600px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }
        h1 {
            color: #333;
            margin-bottom: 10px;
            text-align: center;
        }
        .subtitle {
            text-align: center;
            color: #666;
            margin-bottom: 30px;
            font-size: 14px;
        }
        .info-box {
            background: #f5f5f5;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 20px;
        }
        .info-box p {
            margin: 10px 0;
            color: #555;
            line-height: 1.6;
        }
        .label {
            font-weight: bold;
            color: #333;
        }
        .api-section {
            margin-top: 30px;
            padding: 20px;
            background: #f0f8ff;
            border-left: 4px solid #667eea;
            border-radius: 5px;
        }
        .api-section h3 {
            color: #667eea;
            margin-bottom: 15px;
        }
        button {
            background: #667eea;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 10px;
            font-size: 14px;
        }
        button:hover {
            background: #764ba2;
        }
        #apiResult {
            background: white;
            padding: 15px;
            border-radius: 5px;
            margin-top: 10px;
            font-size: 12px;
            white-space: pre-wrap;
            border: 1px solid #ddd;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>👨‍💻 Nhu Khiêm</h1>
        <p class="subtitle">Sinh viên Công Nghệ Thông Tin - HUFLIT</p>
        
        <div class="info-box">
            <p><span class="label">📧 Email:</span> nhukhiem@huflit.edu.vn</p>
            <p><span class="label">📱 Phone:</span> +84 123 456 789</p>
            <p><span class="label">🏠 Địa chỉ:</span> Hà Nội, Việt Nam</p>
            <p><span class="label">🎓 Chuyên ngành:</span> Phát Triển Ứng Dụng Web</p>
        </div>

        <div class="info-box">
            <h3>💼 Kỹ Năng</h3>
            <p>✔️ Docker & Docker Compose</p>
            <p>✔️ Node-RED Automation</p>
            <p>✔️ Python Flask Backend</p>
            <p>✔️ Nginx Reverse Proxy</p>
            <p>✔️ Linux/Ubuntu Server</p>
        </div>

        <div class="api-section">
            <h3>🧪 Test API</h3>
            <p>Nhập số tiền để tính VAT (10%):</p>
            <input type="number" id="moneyInput" placeholder="VD: 100000" value="100000">
            <button onclick="callAPI()">Gọi API</button>
            <div id="apiResult"></div>
        </div>
    </div>

    <script>
        async function callAPI() {
            const money = document.getElementById('moneyInput').value;
            const resultDiv = document.getElementById('apiResult');
            
            if (!money) {
                resultDiv.textContent = '⚠️ Vui lòng nhập số tiền';
                return;
            }

            try {
                const response = await fetch(`/api?tien=${money}`);
                const data = await response.json();
                resultDiv.textContent = JSON.stringify(data, null, 2);
            } catch (error) {
                resultDiv.textContent = `❌ Lỗi: ${error.message}`;
            }
        }

        // Call API khi trang load
        window.addEventListener('load', callAPI);
    </script>
</body>
</html>
```

### Bước 3: Lưu & Thoát

```
Ctrl+O  → Enter  (Lưu)
Ctrl+X             (Thoát)
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 2: Nano editor với index.html, Ctrl+O để lưu

---

## C.3: Tạo File nginx.conf

### Bước 1: Tạo File

```bash
cd ~/myapp/nginx
sudo nano nginx.conf
```

### Bước 2: Nhập Nội Dung

```nginx
events {}

http {
    # Upstream definition for Node-RED
    upstream nodered_backend {
        server mynodered:1880;
    }
    
    # Upstream definition for myapi
    upstream myapi_backend {
        server myapi:9630;
    }

    server {
        listen 80;
        server_name nhukhiem.id.vn;

        # Logging (optional)
        access_log /var/log/nginx/access.log;
        error_log /var/log/nginx/error.log;

        # Main website
        location / {
            root /myweb;
            index index.html index.htm;
            try_files $uri $uri/ =404;
        }

        # Proxy to Node-RED
        location /nodered/ {
            proxy_pass http://nodered_backend/;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # Proxy to API
        location /api {
            proxy_pass http://myapi_backend/tinh-vat;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # Health check endpoint
        location /health {
            access_log off;
            return 200 "healthy\n";
            add_header Content-Type text/plain;
        }
    }
}
```

### Bước 3: Lưu & Thoát

```
Ctrl+O  → Enter
Ctrl+X
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 3: Nano editor, nhập nginx.conf, lưu

---

## C.4: Tạo docker-compose.yml

### Bước 1: Tạo File

```bash
cd ~/myapp
sudo nano docker-compose.yml
```

### Bước 2: Nhập Nội Dung

```yaml
version: '3.8'

services:
  # Nginx Web Server
  mynginx:
    image: nginx:latest
    container_name: mynginx
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      # Mount web folder (read-only)
      - ./myweb:/myweb:ro
      # Mount nginx config (read-only)
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    networks:
      - mynetwork
    depends_on:
      - mynodered
      - myapi
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 10s
      timeout: 5s
      retries: 3

  # Node-RED Service
  mynodered:
    image: nodered/node-red:latest
    container_name: mynodered
    restart: unless-stopped
    ports:
      - "1880:1880"
    volumes:
      # Persist Node-RED data
      - ./nodered:/data
    networks:
      - mynetwork
    environment:
      - TZ=Asia/Ho_Chi_Minh
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:1880/"]
      interval: 10s
      timeout: 5s
      retries: 3

  # Python API Service
  myapi:
    build:
      context: ./myapi
      dockerfile: Dockerfile
    container_name: myapi
    restart: always
    ports:
      - "9630:9630"
    networks:
      - mynetwork
    environment:
      - FLASK_ENV=production
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9630/tinh-vat?tien=100"]
      interval: 10s
      timeout: 5s
      retries: 3
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M

  # Cloudflare Tunnel (Optional - uncomment sau)
  # mycloudflared:
  #   image: cloudflare/cloudflared:latest
  #   container_name: mycloudflared
  #   restart: unless-stopped
  #   command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TOKEN}
  #   networks:
  #     - mynetwork

# Create custom network
networks:
  mynetwork:
    driver: bridge
```

### Bước 3: Lưu & Thoát

```
Ctrl+O  → Enter
Ctrl+X
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 4: Nano editor, nhập docker-compose.yml

---

## C.5: Cấu Hình Node-RED Settings (Bắt Buộc Login)

### Bước 1: Chạy Container Lần Đầu

```bash
cd ~/myapp
docker-compose up -d mynodered
```

**Đợi ~30 giây** để Node-RED tự sinh file settings.js:

```bash
# Kiểm tra logs
docker logs mynodered

# Nếu thấy "Server now running at http://127.0.0.1:1880"
# là thành công
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 5: Terminal, chạy `docker-compose up -d mynodered`, kiểm tra logs

---

### Bước 2: Edit settings.js

```bash
# Vào thư mục data
cd ~/myapp/nodered

# Edit settings.js
sudo nano settings.js
```

**Tìm dòng:**
```javascript
// The following property can be used to enable HTTP Basic Authentication
// adminAuth: {
//     type: "credentials",
//     users: [{
//         username: "admin",
//         password: "the-password-hash-goes-here",
//         permissions: "*"
//     }]
// },
```

**Sửa thành (bỏ comment):**
```javascript
adminAuth: {
    type: "credentials",
    users: [{
        username: "admin",
        password: "$2a$08$zZWtXTznNlHCLssPizdnyeP/aTuqsSbVNDs9KnBjlH8KLDkwKWdiG",
        permissions: "*"
    }]
},
```

**Lưu & Thoát:**
```
Ctrl+O  → Enter
Ctrl+X
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 6: Nano editor, adminAuth được uncomment

---

### Bước 3: Restart Node-RED Container

```bash
cd ~/myapp
docker-compose restart mynodered

# Kiểm tra logs
docker logs mynodered
```

**Giờ khi truy cập Node-RED, sẽ bắt buộc login:**
- **Username:** admin
- **Password:** password (mật khẩu mặc định từ hash trên)

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 7: Terminal, restart mynodered container

---

## C.6: Tạo File App.py (Bonus)

### Bước 1: Tạo app.py

```bash
cd ~/myapp/myapi
sudo nano app.py
```

### Bước 2: Nhập Nội Dung

```python
from flask import Flask, request, jsonify
import logging

app = Flask(__name__)

# Logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

@app.route('/tinh-vat', methods=['GET'])
def tinh_vat():
    """
    Tính VAT 10% cho một số tiền
    Query params: tien (bắt buộc)
    """
    tien_input = request.args.get('tien')
    
    if tien_input is None:
        return jsonify({
            "error": "Vui lòng cung cấp tham số 'tien'"
        }), 400
    
    try:
        so_tien = float(tien_input)
        
        # Tính VAT 10%
        vat_rate = 0.1
        tien_vat = so_tien * vat_rate
        tong_cong = so_tien + tien_vat
        
        logger.info(f"Tính VAT: {so_tien} VND → {tong_cong} VND")
        
        return jsonify({
            "so_tien_goc": so_tien,
            "vat_rate": "10%",
            "tien_vat": tien_vat,
            "tong_cong": tong_cong,
            "currency": "VND"
        }), 200
    
    except ValueError:
        return jsonify({
            "error": f"'{tien_input}' không phải là số hợp lệ"
        }), 400

@app.route('/health', methods=['GET'])
def health_check():
    """Health check endpoint"""
    return jsonify({"status": "ok"}), 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=9630, debug=False)
```

**Lưu & Thoát:**
```
Ctrl+O  → Enter
Ctrl+X
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 8: Nano editor, nhập app.py

---

## C.7: Tạo Dockerfile & requirements.txt

### Bước 1: requirements.txt

```bash
cd ~/myapp/myapi
sudo nano requirements.txt
```

**Nhập nội dung:**
```
Flask==2.3.3
Werkzeug==2.3.7
```

**Lưu & Thoát:**
```
Ctrl+O  → Enter
Ctrl+X
```

---

### Bước 2: Dockerfile

```bash
sudo nano Dockerfile
```

**Nhập nội dung:**
```dockerfile
FROM python:3.9-slim

WORKDIR /app

# Copy requirements
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy app code
COPY app.py .

# Health check
HEALTHCHECK --interval=10s --timeout=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:9630/health')"

# Expose port
EXPOSE 9630

# Run app
CMD ["python", "app.py"]
```

**Lưu & Thoát:**
```
Ctrl+O  → Enter
Ctrl+X
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 9: Nano editor, nhập Dockerfile và requirements.txt

---

## 📌 Tóm Tắt Phần C

- ✅ Tạo cấu trúc thư mục myapp
- ✅ Tạo index.html với form test API
- ✅ Tạo nginx.conf với proxy settings
- ✅ Tạo docker-compose.yml với 3 services (Nginx, Node-RED, Flask API)
- ✅ Cấu hình Node-RED bắt buộc login
- ✅ Tạo app.py Flask tính VAT
- ✅ Tạo Dockerfile và requirements.txt

**Kiểm tra files:**
```bash
cd ~/myapp
find . -type f | head -20
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 10: Terminal, liệt kê files trong myapp

---

**Tiếp theo:** [Phần E - Triển Khai Ứng Dụng](./E.md) ➡️
