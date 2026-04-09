# Phần A: Đăng Ký Tên Miền & Cấu Hình Cloudflare

**Mục tiêu:** Đăng ký domain `nhukhiem.id.vn` và liên kết với Cloudflare để quản lý DNS

---

## A.1: Đăng Ký Tên Miền Trên INET

### Bước 1: Truy Cập Portal INET

1. Mở trình duyệt, vào: **https://portal.inet.vn/**
2. Đăng nhập tài khoản INET (hoặc tạo tài khoản mới)

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 1: Trang login portal.inet.vn

---

### Bước 2: Tìm Kiếm Tên Miền .id.vn

1. Tìm mục **"Đăng ký domain"** hoặc tương tự
2. Nhập tên miền: `nhukhiem` (phần trước .id.vn)
3. Chọn **".id.vn"** từ dropdown
4. Click **"Kiểm tra sẵn có"**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 2: Trang tìm kiếm domain, kết quả hiển thị "nhukhiem.id.vn" sẵn có

---

### Bước 3: Thanh Toán & Đăng Ký

1. Nếu domain sẵn có, click **"Đăng ký ngay"**
2. Chọn **thời hạn**: 1 năm (khuyến nghị)
3. Đồng ý điều khoản
4. Thanh toán (miễn phí cho ≤ 23 tuổi hoặc chi phí tương ứng)
5. Xác nhận email để hoàn tất đăng ký

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 3: Xác nhận thanh toán, thông báo đăng ký thành công

**Lưu ý:** Sau khi đăng ký xong, bạn sẽ nhận được thông tin domain. Giữ lại **Nameserver hiện tại** của INET để sử dụng sau.

---

## A.2: Tạo Tài Khoản Cloudflare

### Bước 1: Đăng Ký Cloudflare

1. Truy cập: **https://dash.cloudflare.com/sign-up**
2. Nhập **email** và **mật khẩu**
3. Đồng ý các điều khoản
4. Click **"Create account"**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 4: Trang đăng ký Cloudflare, form nhập email/password

---

### Bước 2: Xác Nhận Email

1. Cloudflare gửi email xác nhận
2. Vào inbox, click link xác nhận
3. Đợi chuyển hướng về dashboard Cloudflare

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 5: Email xác nhận từ Cloudflare

---

## A.3: Thêm Domain Vào Cloudflare

### Bước 1: Thêm Site Mới

1. Vào **Cloudflare Dashboard** (https://dash.cloudflare.com)
2. Click **"Add a site"** hoặc **"Add domain"**
3. Nhập domain: **nhukhiem.id.vn**
4. Click **"Continue"**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 6: Dashboard Cloudflare, nhập domain nhukhiem.id.vn

---

### Bước 2: Chọn Plan

1. Chọn **"Free"** plan (đủ cho bài tập)
2. Click **"Continue"**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 7: Chọn Free plan của Cloudflare

---

### Bước 3: Lấy Cloudflare Nameserver

Cloudflare sẽ hiển thị **2 dòng Nameserver**:

```
Nameserver 1: ns-xxx.ns.cloudflare.com
Nameserver 2: ns-yyy.ns.cloudflare.com
```

**✍️ Ghi lại 2 dòng này, rất quan trọng!**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 8: Màn hình hiển thị Cloudflare Nameserver, đã copy/ghi chép

---

## A.4: Cập Nhật Nameserver Trên INET

### Bước 1: Vào Portal INET Quản Lý Domain

1. Login vào **https://portal.inet.vn/**
2. Vào mục **"Quản lý domain"** hoặc **"My domains"**
3. Tìm domain **"nhukhiem.id.vn"**
4. Click vào domain để xem chi tiết

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 9: Danh sách domain trên INET, nhukhiem.id.vn

---

### Bước 2: Thay Đổi Nameserver

1. Tìm mục **"Nameserver"** hoặc **"DNS"**
2. Click **"Sửa"** hoặc **"Change Nameserver"**
3. Xóa nameserver cũ (của INET)
4. Nhập **2 dòng Cloudflare Nameserver** đã lấy ở A.3

```
ns-xxx.ns.cloudflare.com
ns-yyy.ns.cloudflare.com
```

5. Click **"Lưu"** hoặc **"Update"**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 10: Form thay đổi Nameserver trên INET, đã nhập Cloudflare NS

---

### Bước 3: Đợi Propagation

- Quá trình cập nhật DNS có thể mất **15-30 phút** (hoặc đến vài giờ)
- Vào Cloudflare Dashboard để kiểm tra trạng thái
- Khi thấy **✅ "Active"** là thành công

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 11: Cloudflare Dashboard hiển thị "Active" (Domain connected)

---

## A.5: Tạo DNS A Record (Tùy Chọn Hiện Tại)

**Lưu ý:** Bước này sẽ làm ở sau khi có IP của Ubuntu. Tạm thời bỏ qua.

Khi có IP Ubuntu, trở lại Cloudflare:

1. Vào **DNS** tab
2. Click **"Add record"**
3. Chọn **Type: A**
4. Name: **nhukhiem** (hoặc **@** cho root)
5. IPv4 address: **[IP Ubuntu của bạn]** (vd: 192.168.100.123)
6. Click **"Save"**

```
Type  | Name      | Content          | TTL   | Proxy
------|-----------|------------------|-------|------
A     | @         | 192.168.100.123  | Auto  | Proxied
```

---

## 📌 Tóm Tắt Phần A

- ✅ Đã đăng ký domain `nhukhiem.id.vn` trên INET
- ✅ Đã tạo tài khoản Cloudflare
- ✅ Đã thêm domain vào Cloudflare
- ✅ Đã cập nhật Nameserver (INET → Cloudflare)
- ✅ Đã chờ propagation đến khi Active
- ⏳ Sẽ thêm A record sau khi có IP Ubuntu (Phần B)

**Kiểm tra:** Truy cập https://whois.com hoặc `nslookup nhukhiem.id.vn` để xem Nameserver đã là Cloudflare chưa.

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 12: Kết quả nslookup/whois xác nhận Cloudflare Nameserver

---

**Tiếp theo:** [Phần B - Cài Đặt Ubuntu + Docker](./B.md) ➡️
