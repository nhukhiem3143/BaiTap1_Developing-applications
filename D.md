# Phần D — Bonus: Thêm Flask API (myapi) — Giải Đố

> **Sinh viên:** Nguyễn Như Khiêm — MSSV: K225480106030

---

## D.1. Tạo Thư Mục `./myapi`

```bash
cd ~/myapp
mkdir myapi
```

![](images/img-2026-04-12-15-04-28.png)

---

## D.2. Tạo File `./myapi/app.py`

Ứng dụng Flask — trả về câu đố ngẫu nhiên và kiểm tra đáp án (hỗ trợ cả có dấu / không dấu, không phân biệt chữ hoa thường):

```bash
nano ./myapi/app.py
```

Nội dung:

```python
from flask import Flask, request, jsonify
from datetime import datetime
import random
import unicodedata

app = Flask(__name__)

# ── Hàm chuẩn hoá chuỗi: bỏ dấu, lowercase, trim
def normalize(s: str) -> str:
    """Chuyển về chữ thường, bỏ dấu tiếng Việt để so sánh linh hoạt."""
    s = s.strip().lower()
    s = unicodedata.normalize('NFD', s)
    s = ''.join(c for c in s if unicodedata.category(c) != 'Mn')
    s = s.replace('đ', 'd').replace('Đ', 'd')
    return ' '.join(s.split())   # chuẩn hoá khoảng trắng


# ── Danh sách câu đố
CAU_DO = [
    {
        "id": 1,
        "cau_hoi": "Tôi có kim nhưng không may vá. Tôi có mặt số nhưng không đọc được. Tôi là gì?",
        "dap_an": "đồng hồ",
        "goi_y": "Thứ bạn nhìn mỗi sáng để biết giờ đi học"
    },
    {
        "id": 2,
        "cau_hoi": "Càng rửa thì càng bẩn. Tôi là gì?",
        "dap_an": "nước",
        "goi_y": "Thứ bạn dùng để rửa mặt mỗi ngày"
    },
    {
        "id": 3,
        "cau_hoi": "Tôi đi khắp thế giới nhưng chỉ nằm ở một góc. Tôi là gì?",
        "dap_an": "tem thư",
        "goi_y": "Dán lên bì thư trước khi gửi đi"
    },
    {
        "id": 4,
        "cau_hoi": "Có đầu nhưng không có cổ, có đuôi nhưng không có mình. Tôi là gì?",
        "dap_an": "đồng xu",
        "goi_y": "Thứ bạn bỏ vào lợn đất tiết kiệm"
    },
    {
        "id": 5,
        "cau_hoi": "Ban ngày nằm co, ban đêm vươn dài. Tôi là gì?",
        "dap_an": "cái bóng",
        "goi_y": "Theo bạn khắp nơi nhưng bạn không bao giờ chạm được"
    },
]


def binh_luan_dung():
    return random.choice([
        "Xuất sắc! Bạn đúng rồi! 🎉",
        "Chính xác! Bộ não bạn đỉnh thật! 🧠",
        "Tuyệt vời! Câu này không qua được bạn! 🏆",
    ])


def binh_luan_sai():
    return random.choice([
        "Sai rồi bạn ơi! Thử lại đi nào 😅",
        "Chưa đúng! Đọc lại câu hỏi cẩn thận hơn nhé 🤔",
        "Trật rồi! Câu này hóc búa thật sự 😂",
    ])


# ── Lấy câu đố ngẫu nhiên
@app.route('/cau-do', methods=['GET'])
def lay_cau_do():
    cau = random.choice(CAU_DO)
    return jsonify({
        "id":       cau["id"],
        "cau_hoi":  cau["cau_hoi"],
        "goi_y":    cau["goi_y"],
        "huong_dan": "Gọi /kiem-tra?id=<id>&dap_an=<đáp án> để kiểm tra"
    })


# ── Kiểm tra đáp án
@app.route('/kiem-tra', methods=['GET'])
def kiem_tra():
    id_input  = request.args.get('id')
    dap_an_ng = request.args.get('dap_an', '').strip()

    if not id_input or not dap_an_ng:
        return jsonify({"error": "Cần có tham số 'id' và 'dap_an'"}), 400

    try:
        cau = next((c for c in CAU_DO if c["id"] == int(id_input)), None)
    except ValueError:
        return jsonify({"error": "'id' phải là số nguyên"}), 400

    if cau is None:
        return jsonify({"error": f"Không tìm thấy câu đố có id={id_input}"}), 404

    # So sánh linh hoạt: bỏ dấu, thường, trim
    dung = normalize(dap_an_ng) == normalize(cau["dap_an"])

    return jsonify({
        "id":               cau["id"],
        "cau_hoi":          cau["cau_hoi"],
        "dap_an_cua_ban":   dap_an_ng,
        "ket_qua":          "ĐÚNG" if dung else "SAI",
        "dap_an_chinh_xac": None if dung else cau["dap_an"],
        "binh_luan":        binh_luan_dung() if dung else binh_luan_sai()
    })


# ── Health check
@app.route('/health', methods=['GET'])
def health():
    return jsonify({
        "status":  "ok",
        "service": "myapi - Giải Đố",
        "author":  "Nguyen Nhu Khiem",
        "mssv":    "K225480106030",
        "time":    datetime.now().strftime("%H:%M:%S %d/%m/%Y")
    })


if __name__ == '__main__':
    # Chạy ứng dụng tại cổng 9630
    app.run(host='0.0.0.0', port=9630, debug=False)
```

Lưu file: `Ctrl+O` → Enter → `Ctrl+X`

## ![](images/img-2026-04-12-15-21-26.png)

## D.3. Tạo File `./myapi/requirements.txt`

```bash
nano ./myapi/requirements.txt
```

Nội dung:

```
flask
```

Lưu file: `Ctrl+O` → Enter → `Ctrl+X`

## ![](images/img-2026-04-12-15-22-19.png)

## D.4. Tạo File `./myapi/Dockerfile`

```bash
nano ./myapi/Dockerfile
```

Nội dung:

```dockerfile
# Sử dụng phiên bản Python nhẹ (slim) để giảm dung lượng image
FROM python:3.9-slim

# Thiết lập thư mục làm việc bên trong container
WORKDIR /app

# Sao chép file requirements vào và cài đặt thư viện
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Sao chép toàn bộ mã nguồn vào container
COPY . .

# Thông báo container sẽ chạy ở cổng 9630
EXPOSE 9630

# Lệnh khởi chạy ứng dụng
CMD ["python", "app.py"]
```

Lưu file: `Ctrl+O` → Enter → `Ctrl+X`

![](images/img-2026-04-12-15-23-12.png)

---

## D.5. Sửa `./docker-compose.yml` — Thêm Service `myapi`

```bash
nano ./docker-compose.yml
```

Nội dung đầy đủ (thêm service `myapi`, giữ nguyên 2 service cũ):

```yaml
services:
  # ── Flask API
  myapi:
    build:
      context: ./myapi
      dockerfile: Dockerfile
    container_name: myapi
    ports:
      - "9630:9630"
    restart: always
    volumes:
      - ./myapi:/app # Mount thư mục code vào đúng WORKDIR
    working_dir: /app
    command: python app.py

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

![](images/img-2026-04-12-15-24-33.png)

---

## D.6. Sửa `./nginx/nginx.conf` — `/api/` Proxy Tới `myapi`

Dùng trailing slash (`/api/`) để nginx tự truyền đúng path con (`/cau-do`, `/kiem-tra`) sang Flask:

```bash
nano ./nginx/nginx.conf
```

Nội dung cập nhật:

```nginx
events {}

http {
    server {
        listen 80;
        server_name nhukhiem.id.vn;

        # Phục vụ file tĩnh từ /myweb
        location / {
            root /myweb;
            index index.html index.htm;
            try_files $uri $uri/ =404;
        }

        # Proxy tới Flask API (myapi) — truyền nguyên path
        # /api/cau-do      → myapi:9630/cau-do
        # /api/kiem-tra    → myapi:9630/kiem-tra
        location /api/ {
            proxy_pass http://myapi:9630/api/;
            proxy_set_header Host              $host;
            proxy_set_header X-Real-IP         $remote_addr;
            proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

> **Lưu ý:** Cả `location /api/` lẫn `proxy_pass` đều kết thúc bằng `/`. Nếu bỏ trailing slash ở một trong hai thì path sẽ bị sai.

Lưu file: `Ctrl+O` → Enter → `Ctrl+X`

![](images/img-2026-04-12-15-25-28.png)

---

## ✅ Cấu Trúc Thư Mục Hoàn Chỉnh Sau Phần D

```
~/myapp/
├── docker-compose.yml       ← 3 services: myapi + mynodered + mynginx
├── nginx/
│   └── nginx.conf           ← /api/ → myapi:9630/
├── myweb/
│   └── index.html           ← hiển thị câu đố, gọi Flask API
├── myapi/                   ← mới thêm ở phần D
│   ├── app.py               ← /cau-do và /kiem-tra
│   ├── requirements.txt
│   └── Dockerfile
└── nodered/
    ├── settings.js
    └── ...
```

![](images/img-2026-04-12-15-52-36.png)

---

[⬅ Phần C](./C.md) | [⬆ README](./README.md) | [➡ Phần E: Triển khai](./E.md)
