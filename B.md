# Phần B - Cài Đặt Ubuntu 24.04 + Docker trên Hyper-V

> **Sinh viên:** Nguyễn Như Khiêm - MSSV: K225480106030

---

## B.1. Bật Hyper-V trên Windows

**Bước 1:** Mở **PowerShell (Administrator)** → Chạy lệnh bật Hyper-V:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
```

![](images/img-2026-04-11-15-53-58.png)

**Bước 2:** Khởi động lại máy. Sau khi reboot, mở **Hyper-V Manager** từ Start Menu.

## ![](images/img-2026-04-11-15-56-06.png)

## B.2. Tải File ISO Ubuntu 24.04.4 LTS

Truy cập: [https://ubuntu.com/download/server](https://ubuntu.com/download/server)

Tải file: `ubuntu-24.04.4-live-server-amd64.iso`

## ![](images/img-2026-04-11-15-56-54.png)

## B.3. Tạo Máy Ảo Ubuntu trong Hyper-V

**Bước 1:** Trong Hyper-V Manager → **Action** → **New** → **Virtual Machine**.

![](images/img-2026-04-11-15-58-13.png)

**Bước 2:** Cấu hình máy ảo:

| Thông số    | Giá trị                                |
| ----------- | -------------------------------------- |
| Tên máy ảo  | `Ubuntu24`                             |
| Generation  | Generation 2                           |
| RAM         | 4096 MB (tối thiểu 2048 MB)            |
| Network     | External Switch                        |
| Ổ cứng ảo   | 35 GB                                  |
| ISO cài đặt | `ubuntu-24.04.4-live-server-amd64.iso` |

![](images/img-2026-04-11-16-10-00.png)
![](images/img-2026-04-11-16-10-57.png)

**Bước 3:** Tắt **Secure Boot** (cần thiết cho Ubuntu): Chọn máy ảo → **Settings** → **Security** → Bỏ tick **Enable Secure Boot** (hoặc đổi template sang `Microsoft UEFI Certificate Authority`).

![](images/img-2026-04-11-16-12-22.png)

## **Bước 4:** Cấu hình mạng cho Ubuntu trong Hyper-V

**Bước 4.1:** Tạo Virtual Switch (External)  
Mở **Hyper-V Manager** → **Virtual Switch Manager** → chọn **New virtual network switch** → chọn **External** → nhấn **Create Virtual Switch**.

![](images/img-2026-04-11-16-19-07.png)

**Bước 4.2:** Thiết lập Virtual Switch

| Thông số         | Giá trị                                   |
| ---------------- | ----------------------------------------- |
| Name             | `Ubuntu24` (hoặc tên tùy ý)               |
| Connection type  | External network                          |
| External network | Chọn card mạng thật (Wi-Fi hoặc Ethernet) |
| Tùy chọn         | ✔ Allow management OS to share adapter    |

→ Nhấn **Apply → Yes → OK**

![](images/img-2026-04-11-16-14-35.png)

**Bước 4.3:** Gán Virtual Switch cho máy ảo

Chuột phải máy ảo → **Settings** → **Network Adapter**  
Trong **Virtual switch:** chọn **Ubuntu24**
→ Nhấn **OK**

![](images/img-2026-04-11-16-16-17.png)

**Bước 5:** Start máy ảo → Giao diện cài đặt Ubuntu xuất hiện.

## ![](images/img-2026-04-11-16-31-00.png)

## B.4. Cài Đặt Ubuntu Server

**Bước 1:** Chọn ngôn ngữ **English** → Tiếp tục.

![](images/img-2026-04-09-132043.png)

**Bước 2:** Cấu hình keyboard → Chọn **Done**.

**Bước 3:** Cấu hình network - Ubuntu sẽ tự DHCP. Em sẽ đặt IP tĩnh ở bước sau.

**Bước 4:** Chọn ổ đĩa cài đặt → **Use entire disk** → **Done** → Xác nhận.

**Bước 5:** Tạo user:

```
Your name:     khiem
Server name:   nhukhiem
Username:      khiem
Password:      ********
```

![](images/img-2026-04-09-132044.png)

**Bước 6:** Chọn cài **OpenSSH server** (tick vào ô "Install OpenSSH server") → **Done**.

![](images/img-2026-04-09-131751.png)

**Bước 7:** Chờ cài xong → Chọn **Reboot Now**.

---

## B.5. Cấu Hình IP Tĩnh cho Ubuntu

Sau khi Ubuntu khởi động, đăng nhập bằng user `khiem`. Cấu hình IP tĩnh qua `netplan`:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Nội dung file (đã cấu hình với IP `10.68.187.200`):

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 10.68.187.200/24
      routes:
        - to: default
          via: 10.68.187.132
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

![](images/img-2026-04-10-00-13-29.png)

Áp dụng cấu hình:

```bash
sudo netplan apply
```

Kiểm tra IP:

```bash
ip -4 addr
```

![](images/img-2026-04-10-01-13-12.png)

---

## B.6. Kiểm Tra SSH từ Windows

Mở **CMD** trên Windows, gõ:

```cmd
ssh khiem@10.68.187.200
```

![](images/img-2026-04-11-16-34-35.png)

Nhập mật khẩu khi được hỏi (chú ý: mật khẩu sẽ không hiện ra màn hình).

---

## B.7. Các Lệnh Cơ Bản Ubuntu

Dưới đây là các lệnh em đã tìm hiểu và thực hành:

```bash
# Liệt kê file trong thư mục
ls
ls -la          # Hiện cả file ẩn và quyền
```

![](images/img-2026-04-11-16-35-40.png)

```bash
# Tạo thư mục
mkdir hello
mkdir -p ~/xinchao/nguyen/nhu/khiem    # Tạo nhiều cấp thư mục

# Chuyển thư mục
cd test
cd ..           # Quay lại thư mục cha
cd ~            # Về home directory
```

![](images/img-2026-04-11-16-55-56.png)

```bash
# Copy file
cp file_nguon /path/file_dich

```

![](images/img-2026-04-11-17-02-47.png)

```bash
# Thay đổi quyền file
sudo chmod 755 filename    # rwxr-xr-x
sudo chmod 644 filename    # rw-r--r--
```

![](images/img-2026-04-11-17-12-21.png)

```bash
# Chỉnh sửa file
sudo nano tenfile
# CTRL+O : Lưu
# CTRL+X : Thoát
```

![](images/img-2026-04-11-17-13-49.png)

```bash
# Xem IP máy Ubuntu
ip -4 addr
```

## ![](images/img-2026-04-10-01-13-12.png)

## B.8. Cài Đặt Docker

Em làm theo hướng dẫn chính thức của Docker cho Ubuntu:

```bash
# Cập nhật apt và cài các gói cần thiết
sudo apt update
```

![](images/img-2026-04-10-00-07-36.png)

```bash
sudo apt install -y ca-certificates curl gnupg
```

![](images/img-2026-04-10-00-06-35.png)

```bash
# Thêm GPG key của Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

![](images/img-2026-04-11-17-20-16.png)

```bash
# Thêm Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

![](images/img-2026-04-11-17-20-41.png)

```bash
# Cài Docker Engine
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

![](images/img-2026-04-10-00-07-36.png)
![](images/img-2026-04-11-17-21-18.png)

**Kiểm tra phiên bản:**

```bash
docker --version
docker compose version
```

![](images/img-2026-04-10-00-09-00.png)

---

## B.9. Cấu Hình Docker Không Cần `sudo`

```bash
# Thêm user hiện tại vào group docker
sudo usermod -aG docker $USER

# Áp dụng ngay (không cần logout)
newgrp docker

# Kiểm tra
docker ps
```

![](images/img-2026-04-10-00-11-35.png)

---

## B.10. Cấu Hình Tường Lửa UFW

```bash
# Cho phép các cổng cần dùng
sudo ufw allow 22      # SSH
sudo ufw allow 80      # Nginx HTTP
sudo ufw allow 1880    # Node-RED
sudo ufw allow 9630    # Flask API

# Bật UFW (nếu chưa bật)
sudo ufw enable

# Kiểm tra trạng thái
sudo ufw status
```

![](images/img-2026-04-10-00-12-37.png)

---

## ✅ Kết Quả Phần B

| Hạng mục       | Kết quả                            |
| -------------- | ---------------------------------- |
| Hệ điều hành   | Ubuntu 24.04.4 LTS ✅              |
| Công cụ ảo hoá | Hyper-V (Windows) ✅               |
| IP Ubuntu      | `10.68.187.200` ✅                 |
| SSH            | `khiem@10.68.187.200` hoạt động ✅ |
| Docker         | Đã cài, chạy không cần sudo ✅     |
| Docker Compose | Đã cài (plugin) ✅                 |
| Firewall       | Đã mở port 22, 80, 1880, 9630 ✅   |

---

[⬅ Phần A](./A.md) | [⬆ README](./README.md) | [➡ Phần C: Docker Compose](./C.md)
