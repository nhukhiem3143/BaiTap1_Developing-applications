# Bài Tập 01: Phát Triển Ứng Dụng Với Mã Nguồn Mở - TEE0421

**Lớp:** 58KTPM  
**Deadline:** 23h59 ngày 13 tháng 4 năm 2026  
**Tên miền:** nhukhiem.id.vn  
**Người thực hiện:** [Tên sinh viên]

---

## 📋 Nội Dung Bài Tập

| Phần | Tiêu Đề | Mô Tả |
|------|---------|-------|
| **A** | [Đăng Ký Tên Miền & Cloudflare](./A.md) | Đăng ký domain, cấu hình Cloudflare DNS |
| **B** | [Cài Đặt Ubuntu + Docker](./B.md) | Cài hệ điều hành, Docker, lệnh cơ bản |
| **C** | [Cấu Hình Docker Compose](./C.md) | Thiết lập Nginx, Node-RED, web server |
| **D** | [Bonus - Flask API](./D.md) | Tạo API Python Flask tùy chọn |
| **E** | [Triển Khai Ứng Dụng Test](./E.md) | Chạy docker-compose, kiểm tra services |
| **F** | [Gỡ Lỗi & Monitoring](./F.md) | Debug, health check, giới hạn resources |
| **G** | [Triển Khai Public + Q&A](./G.md) | Cloudflare Tunnel, câu hỏi chuyên sâu |

---

## 🎯 Mục Tiêu Bài Tập

- ✅ Đăng ký và quản lý domain riêng
- ✅ Cài đặt môi trường Linux + Docker
- ✅ Hiểu về Docker Compose và microservices
- ✅ Cấu hình Nginx làm Reverse Proxy
- ✅ Sử dụng Node-RED tạo workflow
- ✅ Triển khai ứng dụng public qua Cloudflare Tunnel

---

## 📁 Cấu Trúc Thư Mục Dự Kiến

```
myapp/
├── docker-compose.yml          # Khai báo các services
├── nginx/
│   └── nginx.conf              # Cấu hình web server
├── myweb/
│   └── index.html              # Trang chủ cá nhân
├── nodered/                    # (Tự sinh từ container)
│   ├── flows.json
│   ├── settings.js             # (Cần edit để bắt login)
│   └── ... (files tự sinh)
├── myapi/                      # (Bonus)
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
└── .env                        # (Cloudflare Token - bảo mật)
```

---

## 🚀 Các Bước Thực Hiện

1. **Bắt đầu:** Đọc và làm theo từng phần A → G
2. **Tài Liệu:** Chụp ảnh, ghi chú lại các bước
3. **Hoàn Thành:** Tạo các file markdown A.md, B.md, ... với ảnh + chú thích
4. **Nộp Bài:** Gửi link GitHub repo vào [Google Sheet](https://docs.google.com/spreadsheets/d/1zftQMj748nRpS-_br4_jdHZocNVvo848zqxCGcTy4uU/)

---

## 💡 Lưu Ý Quan Trọng

- 📌 **Tên miền:** `nhukhiem.id.vn` (trên portal.inet.vn)
- 📌 **Ubuntu version:** 24.04.4 LTS
- 📌 **RAM tối thiểu:** 8GB (máy ảo khuyến nghị 4-6GB)
- 📌 **SSH access:** Cấu hình mạng để SSH từ Windows CMD
- 📌 **Bảo mật:** Không commit Cloudflare Token lên GitHub

---

**Bắt đầu từ [Phần A](./A.md)** ➡️
