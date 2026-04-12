# Phần C - Cấu Hình Docker Compose

> **Sinh viên:** Nguyễn Như Khiêm - MSSV: K225480106030

---

## C.1. Tạo Cấu Trúc Thư Mục

SSH vào Ubuntu, chạy các lệnh sau:

```bash
# Tạo và di chuyển vào thư mục dự án
mkdir -p ~/myapp
cd ~/myapp

# Tạo các thư mục con
mkdir -p myweb nginx nodered
```

![](images/img-2026-04-11-17-25-25.png)

---

## C.2. Tạo File `myweb/index.html`

```bash
nano ./myweb/index.html
```

Nội dung file:

```html
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Nguyễn Như Khiêm - Profile</title>
    <link
      href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=Playfair+Display:wght@600;700&display=swap"
      rel="stylesheet"
    />
    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      body {
        font-family: "Poppins", sans-serif;
        background: linear-gradient(135deg, #f8f9fa 0%, #f0f2f5 100%);
        min-height: 100vh;
        padding: 2rem 1rem;
      }

      .container {
        max-width: 900px;
        margin: 0 auto;
      }

      .card {
        background: #ffffff;
        border-radius: 16px;
        box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);
        overflow: hidden;
        display: flex;
      }

      .header-section {
        background: linear-gradient(135deg, #5490c4 0%, #27d7e3 100%);
        padding: 2rem;
        text-align: center;
        color: white;
        width: 45%;
        display: flex;
        flex-direction: column;
        justify-content: center;
      }

      .avatar {
        width: 70px;
        height: 70px;
        background: rgba(255, 255, 255, 0.2);
        border: 2px solid rgba(255, 255, 255, 0.4);
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 2rem;
        margin: 0 auto 1rem;
      }

      .name {
        font-family: "Playfair Display", serif;
        font-size: 1.4rem;
        font-weight: 700;
        margin-bottom: 0.3rem;
        letter-spacing: -0.3px;
      }

      .student-id {
        font-size: 0.75rem;
        opacity: 0.85;
        letter-spacing: 0.4px;
        font-weight: 500;
      }

      .content-section {
        padding: 2rem;
        width: 55%;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
      }

      .info-group {
        margin-bottom: 0;
      }

      .info-group:last-of-type {
        margin-bottom: 0;
      }

      .info-row {
        display: flex;
        justify-content: space-between;
        align-items: flex-start;
        gap: 1rem;
        margin-bottom: 1rem;
        padding-bottom: 1rem;
        border-bottom: 1px solid #efefef;
      }

      .info-row:last-child {
        margin-bottom: 0;
        padding-bottom: 0;
        border-bottom: none;
      }

      .info-label {
        font-size: 0.7rem;
        font-weight: 600;
        color: #1a4d7a;
        text-transform: uppercase;
        letter-spacing: 0.4px;
        min-width: 70px;
      }

      .info-value {
        font-size: 0.8rem;
        color: #2c3e50;
        font-weight: 500;
        text-align: right;
        flex: 1;
        line-height: 1.4;
      }

      .api-section {
        background: #f8f9fa;
        padding: 1.5rem;
        border-radius: 10px;
        margin-top: 1rem;
      }

      .api-title {
        font-size: 0.85rem;
        font-weight: 600;
        color: #1a4d7a;
        margin-bottom: 0.7rem;
        display: flex;
        align-items: center;
        gap: 0.5rem;
      }

      .api-description {
        font-size: 0.75rem;
        color: #5a6c7d;
        line-height: 1.5;
        margin-bottom: 1rem;
      }

      .api-description code {
        background: white;
        padding: 0.2rem 0.4rem;
        border-radius: 4px;
        font-family: "Courier New", monospace;
        font-size: 0.7rem;
        color: #1a4d7a;
        font-weight: 600;
      }

      .btn {
        width: 100%;
        padding: 0.7rem 0.8rem;
        background: linear-gradient(135deg, #1a4d7a 0%, #2d6a9f 100%);
        color: white;
        border: none;
        border-radius: 8px;
        font-size: 0.8rem;
        font-weight: 600;
        cursor: pointer;
        transition: all 0.3s ease;
        font-family: "Poppins", sans-serif;
        letter-spacing: 0.2px;
        box-shadow: 0 4px 15px rgba(26, 77, 122, 0.2);
      }

      .btn:hover:not(:disabled) {
        transform: translateY(-2px);
        box-shadow: 0 6px 25px rgba(26, 77, 122, 0.3);
      }

      .btn:active:not(:disabled) {
        transform: translateY(0);
      }

      .btn:disabled {
        opacity: 0.7;
        cursor: not-allowed;
      }

      #result {
        display: none;
        margin-top: 1rem;
        padding: 0.9rem;
        background: white;
        border: 1px solid #e0e0e0;
        border-radius: 8px;
        font-family: "Courier New", monospace;
        font-size: 0.7rem;
        color: #2c3e50;
        line-height: 1.6;
        white-space: pre-wrap;
        word-break: break-word;
        max-height: 250px;
        overflow-y: auto;
      }

      #result.show {
        display: block;
        animation: slideIn 0.3s ease;
      }

      #result.ok {
        border-color: #4caf50;
        background: #f1f8f4;
        color: #2e7d32;
      }

      #result.err {
        border-color: #f44336;
        background: #fef5f5;
        color: #c62828;
      }

      @keyframes slideIn {
        from {
          opacity: 0;
          transform: translateY(-10px);
        }

        to {
          opacity: 1;
          transform: translateY(0);
        }
      }

      @media (max-width: 768px) {
        .card {
          flex-direction: column;
        }

        .header-section {
          width: 100%;
          padding: 1.5rem;
        }

        .content-section {
          width: 100%;
          padding: 1.5rem;
        }

        .name {
          font-size: 1.2rem;
        }

        .info-label {
          min-width: 60px;
        }
      }
    </style>
  </head>

  <body>
    <div class="container">
      <div class="card">
        <div class="header-section">
          <div class="avatar">👨‍🎓</div>
          <h1 class="name">Nguyễn Như Khiêm</h1>
          <p class="student-id">K225480106030</p>
        </div>

        <div class="content-section">
          <div class="info-group">
            <div class="info-row">
              <div class="info-label">Lớp</div>
              <div class="info-value">K58KTPM</div>
            </div>
            <div class="info-row">
              <div class="info-label">Chuyên ngành</div>
              <div class="info-value">Công nghệ phần mềm</div>
            </div>
            <div class="info-row">
              <div class="info-label">Môn học</div>
              <div class="info-value">Phát triển ứng dụng với mã nguồn mở</div>
            </div>
            <div class="info-row">
              <div class="info-label">Domain</div>
              <div class="info-value">nhukhiem.id.vn</div>
            </div>
            <div class="info-row">
              <div class="info-label">Stack</div>
              <div class="info-value">Nginx · Node-RED · Docker</div>
            </div>
          </div>

          <div class="api-section">
            <h2 class="api-title">⚡ API Node-RED</h2>
            <p class="api-description">
              Nhấn nút để gửi request tới <code>/api</code> thông qua Nginx
            </p>
            <button class="btn" id="callBtn" onclick="goiAPI()">Gọi API</button>
            <div id="result"></div>
          </div>
        </div>
      </div>
    </div>

    <script>
      async function goiAPI() {
        const btn = document.getElementById("callBtn");
        const box = document.getElementById("result");

        btn.disabled = true;
        btn.textContent = "⏳ Đang gọi...";
        box.className = "show";
        box.textContent = "Đang gửi request...";

        try {
          const res = await fetch("/api");
          const data = await res.json();
          box.className = "show ok";
          box.textContent = JSON.stringify(data, null, 2);
        } catch (err) {
          box.className = "show err";
          box.textContent = "Lỗi: " + err.message;
        } finally {
          btn.disabled = false;
          btn.textContent = "Gọi lại API";
        }
      }
    </script>
  </body>
</html>
```

Lưu file: `Ctrl+O` → Enter → `Ctrl+X`

![](images/img-2026-04-11-17-26-25.png)

---

## C.3. Tạo File `nginx/nginx.conf`

```bash
nano ./nginx/nginx.conf
```

Nội dung:

```nginx
events {}

http {
    server {
        listen 80;

        # Sub-domain của em trên Cloudflare
        server_name nhukhiem.id.vn;

        # ── Phục vụ file tĩnh
        # location / trỏ root tới thư mục /myweb trong container
        location / {
            root /myweb;
            index index.html index.htm;
            try_files $uri $uri/ =404;
        }

        # ── Reverse Proxy tới Node-RED
        # Mọi request tới /api sẽ được forward sang Node-RED
        # "mynodered" là tên container, docker network tự resolve DNS
        location /api {
            proxy_pass http://mynodered:1880/xin-chao;
            proxy_set_header Host              $host;
            proxy_set_header X-Real-IP         $remote_addr;
            proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

Lưu file: `Ctrl+O` → Enter → `Ctrl+X`

## ![](images/img-2026-04-11-17-27-14.png)

## C.4. Tạo File `docker-compose.yml`

```bash
nano ./docker-compose.yml
```

Nội dung:

```yaml
services:
  # ── Node-RED
  mynodered:
    image: nodered/node-red
    container_name: mynodered
    restart: unless-stopped
    ports:
      - "1880:1880" # truy cập trực tiếp Node-RED editor
    volumes:
      - ./nodered:/data # dữ liệu Node-RED lưu tại thư mục ./nodered

  # ── Nginx
  mynginx:
    image: nginx
    container_name: mynginx
    restart: always
    ports:
      - "80:80"
    volumes:
      # Mount thư mục ./myweb thành /myweb trong container
      - ./myweb:/myweb:ro
      # Mount file cấu hình nginx
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - mynodered
```

Lưu file: `Ctrl+O` → Enter → `Ctrl+X`

![](images/img-2026-04-11-17-27-48.png)

---

## C.5. Chạy Node-RED Lần Đầu Để Sinh File Cấu Hình

Chạy riêng Node-RED trước để nó tự sinh thư mục và file `settings.js`:

```bash
# Chạy chỉ service Node-RED
docker compose up -d mynodered

# Đợi vài giây rồi kiểm tra
docker compose ps
```

![](images/img-2026-04-11-17-28-31.png)

Kiểm tra thư mục `./nodered` đã có file chưa:

```bash
ls ./nodered/
```

## ![](images/img-2026-04-11-17-56-34.png)

## C.6. Chỉnh Sửa `nodered/settings.js` - Bắt Buộc Đăng Nhập

```bash
nano ./nodered/settings.js
```

Tìm đến phần `adminAuth` và bỏ comment, chỉnh sửa như sau:

```javascript
adminAuth: {
    type: "credentials",
    users: [{
        username: "admin",
        password: "$2b$08$V9pjKen1gsdgsFsINR.d/W9y7C.E2nD7BhJfqe", // mật khẩu mã hóa
        permissions: "*"
    }]
},
```

> **💡 Lưu ý:** Để tạo password hash riêng, chạy lệnh sau trong terminal:
>
> ```bash
> node -e "console.log(require('bcryptjs').hashSync('matkhau', 8))"
> ```

Sau khi sửa, restart Node-RED:

```bash
docker compose restart mynodered
```

```bash
docker compose up -d
```

## ![](images/img-2026-04-11-21-18-35.png)

## C.8. Tạo Flow API Đơn Giản Trên Node-RED

Mở trình duyệt truy cập Node-RED:

```
http://10.68.187.200:1880
```

Đăng nhập bằng `admin` / `admin123` (hoặc mật khẩu em đặt).

![](images/img-2026-04-12-14-55-45.png)

![](images/img-2026-04-12-14-56-07.png)

**Tạo flow:** Kéo thả 3 node sau và nối chúng lại:

```
[http in] ──► [function] ──► [http response]
```

**Cấu hình node `http in`** (double-click để mở):

- **Method:** `GET`
- **URL:** `/xin-chao`
- Bấm **Done**

**Cấu hình node `function`:**

```javascript
msg.payload = {
  loi_chao: "Xin chào từ Node-RED! 👋",
  sinh_vien: "Nguyễn Như Khiêm",
  mssv: "K225480106030",
  lop: "K58KTPM",
  chuyen_nganh: "Công nghệ phần mềm",
  thoi_gian: new Date().toLocaleString("vi-VN", {
    timeZone: "Asia/Ho_Chi_Minh",
  }),
  stack: ["Nginx", "Node-RED", "Docker"],
};
return msg;
```

**Cấu hình node `http response`:**

- **Status code:** `200`
- Bấm **Done**

**Bấm nút Deploy** (góc trên phải, màu đỏ):

![](images/img-2026-04-12-14-58-45.png)

---

## C.9. Kiểm Tra Toàn Bộ

**Test API Node-RED trực tiếp (bypass nginx):**

```bash
http://10.68.187.200:1880/xin-chao
```

![](images/img-2026-04-12-14-59-14.png)

**Test API qua Nginx proxy `/api`:**

```bash
http://10.68.187.200/api
```

![](images/img-2026-04-12-14-58-00.png)

**Test trang web và nút gọi API:**

Mở trình duyệt tại `http://10.68.187.200`, bấm nút **🚀 Gọi API Node-RED**:

![](images/img-2026-04-12-14-57-35.png)

## ![](images/img-2026-04-12-14-57-47.png)

## ✅ Tổng Kết Phần C

| Thành phần               | Địa chỉ                              | Kết quả                       |
| ------------------------ | ------------------------------------ | ----------------------------- |
| Trang web tĩnh           | `http://10.68.187.200`               | ✅ Hiển thị thông tin cá nhân |
| Node-RED editor          | `http://10.68.187.200:1880`          | ✅ Yêu cầu đăng nhập          |
| API Node-RED (trực tiếp) | `http://10.68.187.200:1880/xin-chao` | ✅ Trả JSON                   |
| API qua Nginx proxy      | `http://10.68.187.200/api`           | ✅ Nginx → Node-RED           |
| Nút gọi API trên web     | Bấm nút trên trang                   | ✅ JSON hiển thị trên trang   |

**Cấu trúc thư mục sau phần C:**

```
~/myapp/
├── docker-compose.yml       ← 2 services: mynodered + mynginx
├── nginx/
│   └── nginx.conf           ← location /api → mynodered:1880/xin-chao
├── myweb/
│   └── index.html           ← thông tin cá nhân + nút gọi API
└── nodered/                 ← tự sinh khi chạy lần đầu
    ├── settings.js          ← đã bật adminAuth
    ├── flows.json           ← flow gồm 3 node
    └── ... (các file khác)
```

![](images/img-2026-04-12-15-00-24.png)

---

[⬅ Phần B](./B.md) | [⬆ README](./README.md) | [➡ Phần D: Bonus Flask API](./D.md)
