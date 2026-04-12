# 📋 Báo Cáo Bài Tập 01 - Phát Triển Ứng Dụng Với Mã Nguồn Mở

> **Môn học:** Phát triển ứng dụng với mã nguồn mở - TEE0421  
> **Lớp:** 58KTPM  
> **Sinh viên:** Nguyễn Như Khiêm  
> **MSSV:** K225480106030  
> **Deadline:** 23h59 ngày 13/04/2026

---

## 📁 Mục Lục

| Phần  | Nội dung                               | Link           |
| ----- | -------------------------------------- | -------------- |
| **A** | Đăng ký tên miền & cấu hình Cloudflare | [A.md](./A.md) |
| **B** | Cài đặt Ubuntu + Docker trên Hyper-V   | [B.md](./B.md) |
| **C** | Cấu hình Docker Compose                | [C.md](./C.md) |
| **D** | Bonus: Flask API (myapi)               | [D.md](./D.md) |
| **E** | Triển khai & kiểm thử                  | [E.md](./E.md) |
| **F** | Gỡ lỗi & Monitoring                    | [F.md](./F.md) |
| **G** | Public qua Cloudflare Tunnel + Q&A     | [G.md](./G.md) |

---

## 🗂️ Cấu Trúc Thư Mục Dự Án

```
myapp/
├── docker-compose.yml
├── .env
├── .gitignore
├── nginx/
│   └── nginx.conf
├── myweb/
│   └── index.html
├── myapi/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
└── nodered/
    ├── settings.js     ← cần chỉnh sửa thủ công
    └── ... (các file tự sinh)
```

---

## 🌐 Thông Tin Triển Khai

| Thành phần     | Địa chỉ                     |
| -------------- | --------------------------- |
| Domain         | `nhukhiem.id.vn`            |
| SSH vào Ubuntu | `khiem@10.68.187.200`       |
| Node-RED       | `http://10.68.187.200:1880` |
| Web (nginx)    | `http://10.68.187.200:80`   |
| Flask API      | `http://10.68.187.200:9630` |

---

_Sinh viên: Nguyễn Như Khiêm - MSSV: K225480106030_
