# Phần B: Cài Đặt Ubuntu 24.04 + Docker

**Mục tiêu:** Cài đặt Ubuntu trên máy ảo, học các lệnh cơ bản, cài Docker

---

## B.1: Chuẩn Bị Máy Ảo

### Bước 1: Download Ubuntu ISO

1. Truy cập: **https://ubuntu.com/download/desktop** (hoặc server)
2. Download **Ubuntu 24.04.4 LTS** (Long Term Support)
3. Lưu file .iso vào ổ cứng (khoảng 4-5GB)

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 1: Trang download Ubuntu, chọn 24.04.4 LTS

---

### Bước 2: Cài Đặt Phần Mềm Ảo Hóa

Chọn **một trong ba** công cụ sau:

#### **Option 1: HyperV (Windows Pro/Enterprise)**
- Đã có sẵn trong Windows Pro, Enterprise
- Bật qua **"Control Panel" → "Programs" → "Turn Windows features on or off"** → ☑ Hyper-V

#### **Option 2: VirtualBox (Miễn phí - Khuyến nghị)**
1. Download từ: **https://www.virtualbox.org/wiki/Downloads**
2. Cài đặt bình thường (Next → Finish)

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 2: Cài đặt VirtualBox, nhấn Next

#### **Option 3: VMware Player (Miễn phí)**
1. Download từ: **https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html**
2. Cài đặt bình thường

---

### Bước 3: Tạo Máy Ảo Mới

**Với VirtualBox:**

1. Mở VirtualBox
2. Click **"New"** (hoặc Ctrl+N)
3. Nhập thông tin:
   - **Name:** Ubuntu24 (hoặc tên khác)
   - **ISO Image:** Chọn file ubuntu-24.04.4-*.iso đã download
   - **Memory:** 4096 MB (4GB) - tối thiểu
   - **Processors:** 2-4 cores
   - **Disk:** 40-50 GB (SSD nếu có)

4. Click **"Create"**

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 3: Tạo máy ảo VirtualBox, điền thông tin CPU/RAM/Disk

---

## B.2: Cài Đặt Ubuntu Trên Máy Ảo

### Bước 1: Boot Máy Ảo

1. Chọn máy ảo Ubuntu trong VirtualBox
2. Click **"Start"** (hoặc nhấn Ctrl+G)
3. Chọn boot từ Ubuntu ISO

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 4: VirtualBox boot màn hình Ubuntu Live

---

### Bước 2: Cài Đặt Ubuntu

1. Chọn **"Install Ubuntu"**
2. Chọn **ngôn ngữ:** English (hoặc Tiếng Việt)
3. Chọn **keyboard layout:** English (US) hoặc tùy chọn
4. Chọn **installation type:** 
   - ☑ **"Erase disk and install Ubuntu"** (nếu VM mới)
5. Chọn **timezone:** Asia/Ho_Chi_Minh
6. Nhập **username & password:**
   - Username: `admin` (hoặc tên khác)
   - Password: `[mật khẩu mạnh]` (ghi nhớ)

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 5: Bước cài đặt Ubuntu, chọn ngôn ngữ/keyboard

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 6: Nhập username/password, chọn timezone

---

### Bước 3: Đợi Cài Đặt Hoàn Tất

- Quá trình cài đặt mất khoảng **10-15 phút**
- Sau khi hoàn tất, máy tính tự động restart
- Ubuntu sẽ khởi động lần đầu

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 7: Ubuntu desktop sau khi cài đặt xong

---

## B.3: Cấu Hình Mạng Cho SSH

### Bước 1: Kiểm Tra IP Ubuntu

Mở Terminal (Ctrl+Alt+T) trong Ubuntu:

```bash
ip -4 addr
```

**Output ví dụ:**
```
inet 192.168.100.123/24 scope global dynamic enp0s3
```

Ghi lại IP này (vd: `192.168.100.123`)

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 8: Terminal Ubuntu, chạy lệnh `ip -4 addr`, hiển thị IP

---

### Bước 2: Cấu Hình Network Adapter (VirtualBox)

1. Tắt máy Ubuntu (hoặc pause)
2. Vào VirtualBox, chọn máy ảo Ubuntu
3. Click **Settings** (Ctrl+S)
4. Vào tab **"Network"**
5. Tab **Adapter 1:**
   - **Attached to:** NAT hoặc Bridged Adapter
   - Nếu chọn **NAT**: cần port forwarding
   - Nếu chọn **Bridged**: dễ SSH hơn (khuyến nghị)

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 9: VirtualBox Network Settings, chọn Adapter type

---

### Bước 3: SSH Từ Windows CMD

Mở **Command Prompt** (Win + R, gõ `cmd`):

```bash
ssh admin@192.168.100.123
```

**Lần đầu sẽ hỏi:**
```
Are you sure you want to continue connecting (yes/no)? yes
```

**Nhập password** (password không hiện ra khi gõ - bình thường):

```
admin@192.168.100.123's password: [gõ mật khẩu]
```

**Nếu thành công, sẽ thấy:**
```
Welcome to Ubuntu 24.04.4 LTS
admin@ubuntu:~$
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 10: CMD Windows, SSH tới Ubuntu thành công, hiển thị prompt

---

## B.4: Học Lệnh Cơ Bản Ubuntu

Chạy các lệnh sau trong SSH:

### Lệnh Liệt Kê File

```bash
ls                    # Liệt kê file thư mục hiện tại
ls -la               # Liệt kê chi tiết (bao gồm ẩn)
ls -l                # Liệt kê dạng dài
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 11: Terminal chạy `ls -la`

---

### Lệnh Tạo & Chuyển Thư Mục

```bash
mkdir myapp          # Tạo thư mục "myapp"
mkdir -p a/b/c       # Tạo thư mục lồng nhau
cd myapp             # Chuyển vào thư mục myapp
cd ~                 # Chuyển về home directory
pwd                  # Hiển thị đường dẫn hiện tại
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 12: Terminal chạy `mkdir`, `cd`, `pwd`

---

### Lệnh Copy & Xóa

```bash
cp file.txt /path/   # Copy file
cp -r folder1 folder2  # Copy thư mục
mv file.txt newname.txt  # Rename/Move
rm file.txt          # Xóa file
rm -r folder/        # Xóa thư mục (cẩn thận!)
```

---

### Lệnh Edit File

```bash
sudo nano filename   # Edit file bằng Nano
# Trong Nano:
# Ctrl+O : Lưu file
# Ctrl+X : Thoát
# Ctrl+W : Tìm kiếm
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 13: Nano editor, edit file, Ctrl+O để lưu

---

### Lệnh Phân Quyền File

```bash
sudo chmod 755 script.sh   # Cấp quyền execute
sudo chmod 644 file.txt    # File đọc/ghi
sudo chmod 700 secret/     # Chỉ owner truy cập
```

---

### Lệnh Khác Hữu Ích

```bash
cat filename         # Hiển thị nội dung file
echo "hello"        # In text ra screen
whoami              # Hiển thị user hiện tại
sudo apt update     # Cập nhật package list
sudo apt install -y package  # Cài đặt package
```

---

## B.5: Cài Đặt Docker

### Bước 1: Update Package Manager

```bash
sudo apt update
sudo apt upgrade -y
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 14: Terminal chạy `apt update` và `apt upgrade`

---

### Bước 2: Cài Docker

```bash
# Cài Docker official repository
sudo apt install -y docker.io docker-compose

# Hoặc cài Docker Desktop (có Docker Compose kèm)
# https://docs.docker.com/engine/install/ubuntu/
```

---

### Bước 3: Kiểm Tra Docker

```bash
docker --version       # Kiểm tra phiên bản Docker
docker-compose --version  # Kiểm tra Docker Compose
docker ps             # Liệt kê containers đang chạy
```

**Output ví dụ:**
```
Docker version 20.10.x
docker-compose version 1.29.x
CONTAINER ID   IMAGE     ...
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 15: Terminal chạy `docker --version` và `docker-compose --version`

---

### Bước 4: Cấu Hình Docker (Chạy Không Cần sudo)

```bash
# Thêm user hiện tại vào docker group
sudo usermod -aG docker $USER

# Áp dụng group mới (logout rồi login hoặc chạy)
newgrp docker

# Kiểm tra (không cần sudo)
docker ps
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 16: Terminal chạy `docker ps` mà không cần `sudo`

---

## B.6: Cấu Hình Firewall

```bash
# Cho phép ports cần thiết
sudo ufw enable           # Bật firewall
sudo ufw allow 22/tcp    # SSH
sudo ufw allow 80/tcp    # HTTP (Nginx)
sudo ufw allow 443/tcp   # HTTPS
sudo ufw allow 1880/tcp  # Node-RED
sudo ufw allow 9630/tcp  # API Python
sudo ufw allow 2375/tcp  # Docker (nếu cần)

# Kiểm tra rules
sudo ufw status
```

> **[TẠI ĐÂY - CHÈN ẢNH]**  
> Ảnh 17: Terminal chạy `sudo ufw allow` và `sudo ufw status`

---

## 📌 Tóm Tắt Phần B

- ✅ Cài đặt VirtualBox (hoặc HyperV/VMware)
- ✅ Download Ubuntu 24.04.4 LTS ISO
- ✅ Tạo máy ảo với 4GB RAM, 2 CPU, 50GB disk
- ✅ Cài Ubuntu với username `admin`
- ✅ Cấu hình mạng để SSH từ Windows
- ✅ Học các lệnh Linux cơ bản
- ✅ Cài Docker & Docker Compose
- ✅ Cấu hình Docker chạy không cần sudo
- ✅ Bật Firewall, allow các ports cần thiết

**Kiểm tra SSH hoạt động:**
```bash
# Từ Windows CMD
ssh admin@[IP_UBUNTU]
# Nếu vào được, phần B thành công!
```

---

**Tiếp theo:** [Phần C - Cấu Hình Docker Compose](./C.md) ➡️
