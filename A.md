# Phần A - Đăng Ký Tên Miền & Cấu Hình Cloudflare

> **Sinh viên:** Nguyễn Như Khiêm - MSSV: K225480106030  
> **Mục tiêu:** Đăng ký domain `nhukhiem.id.vn` và liên kết với Cloudflare để quản lý DNS

---

## A.1: Đăng Ký Tên Miền Trên INET

### Bước 1: Truy Cập Portal INET

1. Mở trình duyệt, vào: **https://portal.inet.vn/**
2. Đăng nhập tài khoản INET (hoặc tạo tài khoản mới)

![](images/img-2026-04-11-14-32-43.png)

---

### Bước 2: Tìm Kiếm Tên Miền .id.vn

1. Tìm mục **"Đăng ký domain"** hoặc tương tự
2. Nhập tên miền: ví dụ `nhukhiem1`
3. Chọn **".id.vn"** từ dropdown
4. Click **"Kiểm tra sẵn có"**

![](images/img-2026-04-11-14-40-14.png)

### Bước 3: Điền Thông tin Đăng ký và Thanh toán

1. Nếu domain sẵn có, click **"Xác nhận đăng ký"**
2. Chọn **thời hạn**: 2 năm
3. Đồng ý điều khoản
4. Thanh toán (miễn phí cho ≤ 23 tuổi hoặc chi phí tương ứng)
5. Xác nhận email để hoàn tất đăng ký

![](images/img-2026-04-11-14-56-26.png)

![](images/img-2026-04-11-14-57-34.png)

### Bước 4: Xác nhận và Hoàn tất

Sau khi thanh toán, hệ thống sẽ xử lý và xác nhận quá trình đăng ký.

Bạn sẽ nhận được email thông báo khi đăng ký hoàn tất.

![](images/img-2026-04-11-15-00-29.png)

**Lưu ý:** Sau khi đăng ký xong, bạn sẽ nhận được thông tin domain. Giữ lại **Nameserver hiện tại** của INET để sử dụng sau.

![](images/img-2026-04-11-15-05-51.png)

## A.2: Tạo Tài Khoản Cloudflare

### Bước 1: Đăng Ký Cloudflare

1. Truy cập: **https://dash.cloudflare.com/sign-up**
2. Nhập **email** và **mật khẩu**
3. Đồng ý các điều khoản
4. Click **"Create account"**
   ![](images/img-2026-04-11-15-09-03.png)

---

## A.3: Thêm Domain Vào Cloudflare

### Bước 1: Thêm Site Mới

1. Vào **Cloudflare Dashboard** (https://dash.cloudflare.com)
2. Click **"Add a site"** hoặc **"Add domain"**
3. Nhập domain: **nhukhiem.id.vn**
4. Click **"Continue"**

## ![](images/img-2026-04-11-15-11-19.png)

### Bước 2: Chọn Plan

1. Chọn **"Free"** plan
2. Click **"Continue"**

## ![](images/img-2026-04-11-15-17-12.png)

### Bước 3: Lấy Cloudflare Nameserver

Cloudflare sẽ hiển thị **2 dòng Nameserver**:

```
Nameserver 1: xxx.ns.cloudflare.com
Nameserver 2: yyy.ns.cloudflare.com
```

![](images/img-2026-04-11-15-19-12.png)

## **Ghi lại 2 dòng này, rất quan trọng!**

## A.4. Cập Nhật Nameserver tại iNET

**Bước 1:** Quay lại [https://portal.inet.vn](https://portal.inet.vn) → Vào **Quản lý tên miền** → Chọn `nhukhiem.id.vn` → **Cập nhật DNS**.

![](images/img-2026-04-11-15-28-55.png)

**Bước 2:** Xoá các nameserver mặc định của iNET, nhập 2 nameserver của Cloudflare vào:

```
Nameserver 1: xxxx.cloudflare.com
Nameserver 2: yyyy.cloudflare.com
```

![](images/img-2026-04-11-15-27-29.png)

**Bước 3:** Bấm **Cập nhật DNS**. Chờ từ 5–30 phút để DNS propagate.

**Bước 4:** Bước 4: Quay lại Cloudflare, mở tab **Overview** của domain. Nếu nameservers đã được trỏ đúng, Cloudflare sẽ tự động xác nhận và hiển thị thông báo **“Trang web hoặc ứng dụng của bạn hiện đã được bảo vệ bởi Cloudflare.”** cùng trạng thái **Active**. Khi thấy trạng thái **Active**, nghĩa là domain đã hoạt động qua Cloudflare

## ![](images/img-2026-04-11-15-47-03.png)

## ✅ Kết Quả Phần A

| Hạng mục              | Kết quả               |
| --------------------- | --------------------- |
| Tên miền đã đăng ký   | `nhukhiem.id.vn`      |
| Nhà đăng ký           | iNET (portal.inet.vn) |
| DNS quản lý bởi       | Cloudflare            |
| Trạng thái Cloudflare | Active ✅             |

---

[⬅ Quay lại README](./README.md) | [➡ Phần B: Cài Ubuntu + Docker](./B.md)
