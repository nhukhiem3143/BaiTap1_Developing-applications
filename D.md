# Phần D: Bonus - Flask API (Tùy Chọn)

**Mục tiêu:** Tạo API Python Flask đơn giản trong Docker

---

## D.1: Tổng Quan Flask API

Flask là framework Python nhẹ để tạo web API. Ứng dụng này sẽ:
- Nhận tham số từ query string: `?tien=100000`
- Tính VAT 10%
- Trả về JSON response

```
GET /tinh-vat?tien=100000
→ {
    "so_tien_goc": 100000,
    "vat_rate": "10%",
    "tien_vat": 10000,
    "tong_cong": 110000
  }
```

---

## D.2: Chi Tiết app.py

### Phần 1: Import & Setup

```python
from flask import Flask, request, jsonify
import logging

app = Flask(__name__)

# Logging để debug
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)
```

**Giải thích:**
- `Flask()`: Tạo ứng dụng Flask
- `logging`: Ghi log để debug
- `request`: Đọc dữ liệu từ HTTP request
- `jsonify`: Chuyển Python dict → JSON

---

### Phần 2: Route /tinh-vat

```python
@app.route('/tinh-vat', methods=['GET'])
def tinh_vat():
    """
    Tính VAT 10% cho một số tiền
    
    Query params:
        tien (bắt buộc): Số tiền gốc
    
    Returns:
        JSON với các trường:
        - so_tien_goc: Số tiền nhập vào
        - vat_rate: Tỷ lệ VAT
        - tien_vat: Tiền VAT tính được
        - tong_cong: Tổng cộng
        - currency: Đơn vị tiền tệ
    """
    # Lấy tham số "tien" từ URL
    tien_input = request.args.get('tien')
    
    # Kiểm tra có nhập tham số không
    if tien_input is None:
        return jsonify({
            "error": "Vui lòng cung cấp tham số 'tien'"
        }), 400
    
    try:
        # Chuyển string thành number
        so_tien = float(tien_input)
        
        # Tính VAT 10%
        vat_rate = 0.1
        tien_vat = so_tien * vat_rate
        tong_cong = so_tien + tien_vat
        
        # Ghi log
        logger.info(f"Tính VAT: {so_tien} VND → {tong_cong} VND")
        
        # Trả về response thành công
        return jsonify({
            "so_tien_goc": so_tien,
            "vat_rate": "10%",
            "tien_vat": tien_vat,
            "tong_cong": tong_cong,
            "currency": "VND"
        }), 200
    
    except ValueError:
        # Nếu không phải số
        return jsonify({
            "error": f"'{tien_input}' không phải là số hợp lệ"
        }), 400
```

**Flow:**
1. ✅ Lấy tham số `tien` từ URL query string
2. ✅ Kiểm tra null → trả 400 nếu thiếu
3. ✅ Convert string → float
4. ✅ Tính: tien_vat = so_tien × 0.1
5. ✅ Tính: tong_cong = so_tien + tien_vat
6. ✅ Log thông tin
7. ✅ Trả JSON response

---

### Phần 3: Health Check Endpoint

```python
@app.route('/health', methods=['GET'])
def health_check():
    """Health check endpoint for monitoring"""
    return jsonify({"status": "ok"}), 200
```

**Tác dụng:** Docker sẽ gọi endpoint này để kiểm tra xem app còn sống hay không

---

### Phần 4: Main Entry Point

```python
if __name__ == '__main__':
    # host='0.0.0.0': Lắng nghe từ tất cả IP
    # port=9630: Cổng mặc định
    # debug=False: Tắt debug mode (bảo mật trong production)
    app.run(host='0.0.0.0', port=9630, debug=False)
```

---

## D.3: requirements.txt Chi Tiết

```
Flask==2.3.3
Werkzeug==2.3.7
```

**Giải thích:**
- `Flask==2.3.3`: Web framework chính
- `Werkzeug==2.3.7`: WSGI utility library (phụ thuộc của Flask)

**Cách generate requirements từ project thực:**
```bash
# Tạo virtual environment
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# hoặc: venv\Scripts\activate  # Windows

# Cài packages
pip install Flask

# Lưu vào requirements.txt
pip freeze > requirements.txt
```

---

## D.4: Dockerfile Chi Tiết

```dockerfile
# Bước 1: Chọn base image
FROM python:3.9-slim

# Bước 2: Thiết lập working directory
WORKDIR /app

# Bước 3: Copy requirements.txt vào container
COPY requirements.txt .

# Bước 4: Cài đặt dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Bước 5: Copy source code
COPY app.py .

# Bước 6: Health check
HEALTHCHECK --interval=10s --timeout=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:9630/health')"

# Bước 7: Declare port
EXPOSE 9630

# Bước 8: Run application
CMD ["python", "app.py"]
```

**Giải thích từng bước:**

1. **FROM python:3.9-slim**: Dùng Python 3.9 phiên bản slim (nhẹ, ~150MB)
   - Các tùy chọn khác: `python:3.9-alpine` (~90MB, nhưng có thể thiếu libs)

2. **WORKDIR /app**: Set thư mục làm việc bên trong container
   - Tương đương `cd /app` trong Linux

3. **COPY requirements.txt .**: Copy file từ host → container
   - Dấu `.` = thư mục hiện tại trong container (WORKDIR)

4. **RUN pip install**: Cài đặt dependencies
   - `--no-cache-dir`: Không lưu cache (giảm size image)

5. **COPY app.py .**: Copy source code

6. **HEALTHCHECK**: Docker sẽ định kỳ check xem app còn sống không
   - Interval: 10 giây
   - Timeout: 5 giây
   - Retries: 3 lần thất bại mới restart

7. **EXPOSE 9630**: Khai báo port (không bắt buộc, chỉ là documentation)

8. **CMD ["python", "app.py"]**: Lệnh chạy khi container start

---

## D.5: Test API Locally (Trước Khi Docker)

### Bước 1: Cài Flask Locally

```bash
# Trên máy Ubuntu (không cần Docker)
pip3 install Flask

# Hoặc tạo virtual environment
python3 -m venv venv
source venv/bin/activate
pip install Flask
```

### Bước 2: Chạy app.py

```bash
python3 app.py
```

**Output:**
```
 * Running on http://127.0.0.1:9630
 * Debug mode: off
```

### Bước 3: Test Với curl (Trong Terminal Khác)

```bash
# Test /tinh-vat
curl "http://localhost:9630/tinh-vat?tien=100000"

# Output:
# {
#   "so_tien_goc": 100000.0,
#   "vat_rate": "10%",
#   "tien_vat": 10000.0,
#   "tong_cong": 110000.0,
#   "currency": "VND"
# }

# Test health check
curl "http://localhost:9630/health"
# Output: {"status":"ok"}
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 1: Terminal, Flask app chạy locally, curl test endpoint

---

## D.6: Build & Test Docker Image

### Bước 1: Build Image

```bash
cd ~/myapp/myapi

# Build image từ Dockerfile
docker build -t myapp-api:1.0 .

# Kiểm tra image được tạo
docker images | grep myapp
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 2: Terminal, chạy `docker build`, hiển thị "Successfully tagged"

---

### Bước 2: Run Container Test

```bash
# Chạy container từ image
docker run -d --name test-api -p 9630:9630 myapp-api:1.0

# Kiểm tra container đang chạy
docker ps

# Kiểm tra logs
docker logs test-api
```

---

### Bước 3: Test Container

```bash
# Từ Ubuntu, test API
curl "http://localhost:9630/tinh-vat?tien=50000"

# Hoặc từ Windows, nếu biết IP Ubuntu
curl "http://192.168.100.123:9630/tinh-vat?tien=50000"
```

---

### Bước 4: Stop Test Container

```bash
docker stop test-api
docker rm test-api
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 3: Terminal, test container, curl thành công

---

## D.7: Tối Ưu Hóa Flask App

### Lỗi Có Thể Gặp

#### Lỗi 1: "Address already in use"
```bash
# Port 9630 đã được dùng
# Kiểm tra
sudo lsof -i :9630

# Kill process
kill -9 <PID>
```

#### Lỗi 2: "Module not found"
```bash
# Thiếu dependencies
# Kiểm tra requirements.txt
cat requirements.txt

# Cài lại
pip install -r requirements.txt
```

#### Lỗi 3: Container restart liên tục
```bash
# Kiểm tra logs
docker logs myapi

# Health check fail → app crash
# Fix: Sửa app.py hoặc Dockerfile
```

---

### Tối Ưu Hóa Performance

**Production Settings:**
```python
# app.py
if __name__ == '__main__':
    # Dùng gunicorn thay flask dev server
    # app.run(...)  ← Chỉ cho development
    
    # Production:
    # gunicorn -w 4 -b 0.0.0.0:9630 app:app
```

**Cải thiện Dockerfile:**
```dockerfile
# Multi-stage build (optional)
FROM python:3.9-slim as builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM python:3.9-slim
WORKDIR /app
COPY --from=builder /usr/local/lib/python3.9/site-packages /usr/local/lib/python3.9/site-packages
COPY app.py .
EXPOSE 9630
CMD ["python", "app.py"]
```

---

## 📌 Tóm Tắt Phần D (Bonus)

- ✅ Hiểu Flask routing & request handling
- ✅ JSON response formatting
- ✅ Error handling (400, 500 status codes)
- ✅ Dockerfile best practices
- ✅ Docker health checks
- ✅ Local testing trước khi containerize

**File Checklist:**
```bash
~/myapp/myapi/
├── app.py              ✅
├── requirements.txt    ✅
└── Dockerfile          ✅
```

---

**Tiếp theo:** [Phần E - Triển Khai Ứng Dụng](./E.md) ➡️
