# Phần G - Public Qua Cloudflare Tunnel & Câu Hỏi

> **Sinh viên:** Nguyễn Như Khiêm - MSSV: K225480106030

---

## G.1. Tạo Cloudflare Tunnel

**Bước 1:** Đăng nhập Cloudflare Dashboard → Vào **Zero Trust**.

**Bước 2:** Vào **Networks** → **Tunnels** → Bấm **Create a tunnel**.

![](images/img-2026-04-12-18-20-57.png)

**Bước 3:** Đặt tên tunnel, ví dụ: `nhukhiem-tunnel` → Bấm **Save tunnel**.

![](images/img-2026-04-12-18-21-39.png)

---

## G.2. Lấy Token & Cấu Hình Docker Compose

**Bước 4:** Cloudflare hiển thị lệnh `docker run ...` có chứa token. Sao chép **token** (chuỗi dài sau `--token`).

## ![](images/img-2026-04-12-18-24-20.png)

## G.3. Lưu Token Vào File `.env`

```bash
cd ~/myapp
nano .env
```

![](images/img-2026-04-12-18-28-56.png)

**Tạo file `.gitignore`** để không push token lên GitHub:

```bash
nano .gitignore
```

Nội dung:

```gitignore
# Bảo mật - không push lên GitHub
.env

# Dữ liệu Node-RED tự sinh
nodered/

# Docker build cache
.dockerignore
```

![](images/img-2026-04-12-18-29-22.png)

File `docker-compose.yml` đã khai báo dùng `${CLOUDFLARE_TOKEN}`:

```yaml
mycloudflared:
  image: cloudflare/cloudflared:latest
  container_name: mycloudflared
  restart: unless-stopped
  command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TOKEN}
```

Chạy lại hệ thống

```bash
docker compose down
docker compose up -d
```

![](images/img-2026-04-12-18-34-08.png)

Kiểm tra Tunnel đã kết nối

![](images/img-2026-04-12-18-40-28.png)

---

## G.4. Thêm Public Hostname (Router) trong Cloudflare

**Bước 5:** Tại giao diện quản lý **Tunnel**, chọn tab **Routes**, sau đó nhấn nút + **Add a route**.

**Bước 6:** Một bảng hiện lên, chọn ô **Published application** để đưa ứng dụng ra Internet.

![](images/img-2026-04-12-20-53-49.png)

**Bước 7:** Cấu hình route:

| Trường    | Giá trị          |
| --------- | ---------------- |
| Subdomain | `www`            |
| Domain    | `nhukhiem.id.vn` |
| Type      | `HTTP`           |
| URL       | `mynginx:80`     |

Bấm **Save hostname**.

## ![](images/img-2026-04-12-20-37-54.png)

## G.5. Khởi Động Lại Toàn Bộ Hệ Thống

```bash
cd ~/myapp
docker compose down
docker compose up -d
```

Kiểm tra container cloudflared:

```bash
docker logs mycloudflared
```

Phải thấy dòng: `Registered tunnel connection` (hoặc `Connected to Cloudflare`).

---

## G.6. Kiểm Tra URL Public

**Trang Web chính (Nginx)**

```
https://nhukhiem.id.vn
```

Hiện giao diện trang web (có khóa bảo mật HTTPS)

![](images/img-2026-04-12-20-55-31.png)

**Trang nodered**

```bash
https://nhukhiem.id.vn/nodered/
```

![](images/img-2026-04-12-21-07-18.png)

### G.5. Kiểm tra hệ thống qua Domain (Public Internet)

**Dịch vụ Flask API:**

```bash
https://nhukhiem.id.vn/api/cau-do
```

Kết quả: Trả về dữ liệu JSON từ container myapi.

![](images/img-2026-04-12-21-03-59.png)

**Dịch vụ Node-RED:**

```bash
https://nhukhiem.id.vn/nodered/xin-chao
```

Kết quả: Trả về phản hồi từ Flow đã thiết lập trong container mynodered

![](images/img-2026-04-12-21-06-16.png)

---

## G.7. Trả Lời Câu Hỏi Lý Thuyết

---

### Câu 1: Tại sao dùng Nginx làm Reverse Proxy thay vì trỏ thẳng Tunnel vào Node-RED?

**Trả lời:**

Nếu trỏ Tunnel thẳng vào Node-RED, toàn bộ lưu lượng sẽ vào Node-RED, không thể phân chia request tới nhiều service khác nhau. Dùng Nginx làm Reverse Proxy mang lại các lợi ích:

- **Routing linh hoạt:** `location /` → web tĩnh, `location /api` → Flask API, giúp phân tách trách nhiệm rõ ràng.
- **Bảo mật:** Node-RED, Flask API không cần expose ra internet trực tiếp; chỉ Nginx mới đối mặt với bên ngoài.
- **Dễ mở rộng:** Muốn thêm service mới chỉ cần thêm `location` trong `nginx.conf` mà không cần thay đổi Cloudflare Tunnel.
- **Caching & gzip:** Nginx có thể cache response và nén dữ liệu để tăng tốc độ.

---

### Câu 2: Sự khác biệt giữa Mount File và Mount Thư Mục trong Docker?

**Trả lời:**

| Đặc điểm          | Mount Thư Mục                                 | Mount File                                    |
| ----------------- | --------------------------------------------- | --------------------------------------------- |
| Cú pháp           | `./myweb:/myweb`                              | `./nginx/nginx.conf:/etc/nginx/nginx.conf`    |
| Phạm vi           | Ánh xạ toàn bộ thư mục                        | Chỉ ánh xạ 1 file cụ thể                      |
| Thay đổi nội dung | Thêm/xoá file trong thư mục đều được phản ánh | Chỉ nội dung file đó thay đổi                 |
| Dùng khi          | Có nhiều file cần chia sẻ (web assets, data)  | Chỉ cần 1 file cấu hình cụ thể                |
| Ví dụ trong bài   | `./myweb:/myweb:ro`                           | `./nginx/nginx.conf:/etc/nginx/nginx.conf:ro` |

---

### Câu 3: Nếu thay đổi `index.html` ở máy Ubuntu, nội dung trên web có thay đổi ngay không?

**Trả lời:**

**Có, thay đổi ngay lập tức** - vì thư mục `./myweb` được mount trực tiếp vào container nginx (`./myweb:/myweb:ro`). Đây là Volume Mount, không phải copy. Khi file trên host thay đổi, container đọc thẳng từ đó nên không cần rebuild hay restart container. Chỉ cần F5 lại trình duyệt là thấy nội dung mới.

---

### Câu 4: `restart: always` và `restart: unless-stopped` khác nhau thế nào?

**Trả lời:**

| Policy                    | Hành vi                                                                                                                        |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `restart: always`         | Container luôn tự restart khi dừng vì bất kỳ lý do gì, **kể cả** khi Docker daemon khởi động lại (reboot máy).                 |
| `restart: unless-stopped` | Tương tự `always`, nhưng **không** restart nếu container bị dừng thủ công bằng `docker stop`. Sau reboot máy vẫn tự start lại. |
| `restart: on-failure`     | Chỉ restart khi container thoát với exit code khác 0 (lỗi).                                                                    |

Trong bài: `myapi` và `mynginx` dùng `always` (dịch vụ quan trọng, luôn phải chạy). `mynodered` và `mycloudflared` dùng `unless-stopped` (cho phép dừng thủ công khi cần debug).

---

### Câu 5: Cách khai báo tất cả services dùng chung 1 network?

**Trả lời:**

Thêm khai báo `networks` ở cuối file và thêm `networks: - mynetwork` cho từng service:

```yaml
services:
  myapi:
    ...
    networks:
      - mynetwork

  mynodered:
    ...
    networks:
      - mynetwork

  mynginx:
    ...
    networks:
      - mynetwork

  mycloudflared:
    ...
    networks:
      - mynetwork

networks:
  mynetwork:
    driver: bridge
```

**Lợi ích:** Các container trong cùng network có thể giao tiếp với nhau qua **tên container** (ví dụ `http://myapi:9630`, `http://mynodered:1880`) thay vì phải dùng IP. Điều này giúp cấu hình ổn định hơn vì IP container có thể thay đổi mỗi lần restart.

---

### Câu 6: Tại sao phải đưa Cloudflare Token vào `.env` và thêm `.env` vào `.gitignore`?

**Trả lời:**

Cloudflare Token là **thông tin bí mật** - ai có token này có thể kiểm soát tunnel của em, truy cập vào hệ thống nội bộ. Nếu push lên GitHub (kể cả repo private bị lộ), hacker có thể dùng token để:

- Redirect traffic của domain sang server khác
- Chiếm quyền kiểm soát tunnel
- Xâm nhập mạng nội bộ qua tunnel

**Cách bảo vệ:**

```bash
# .env - lưu token
CLOUDFLARE_TOKEN=eyJhxxxxxxxx...

# .gitignore - không push .env lên Git
.env
```

Đây là nguyên tắc bảo mật cơ bản: **không bao giờ hardcode secret vào code**, luôn dùng biến môi trường và exclude khỏi version control.

---

### Câu 7: Tại sao nên thêm hậu tố `:ro` khi mount file cấu hình Nginx?

**Trả lời:**

`:ro` = **read-only**. Khi mount `./nginx/nginx.conf:/etc/nginx/nginx.conf:ro`:

- Container Nginx **không thể sửa** file `nginx.conf` bên trong container.
- Điều này tránh trường hợp (do lỗi, hoặc bị tấn công) container ghi đè file cấu hình và làm hỏng hệ thống.
- Tăng tính bảo mật: ngay cả khi container bị compromise, kẻ tấn công không thể thay đổi cấu hình để pivot sang service khác.

Áp dụng tương tự cho `./myweb:/myweb:ro` - Nginx chỉ cần đọc file HTML, không cần ghi.

---

### Câu 8: Khi dùng Cloudflare Tunnel, có cần mở cổng trên Ubuntu nữa không?

**Trả lời:**

**Không cần** mở port ra internet nữa. Cloudflare Tunnel hoạt động theo cơ chế **outbound connection** - container `cloudflared` tự kết nối **ra ngoài** tới Cloudflare, không cần port forwarding hay mở firewall inbound.

Tuy nhiên trong bài, em vẫn mở port 80, 1880, 9630 trong UFW vì mục đích **test nội bộ** (truy cập từ máy Windows host qua IP local `10.68.187.200`). Khi deploy production thực sự, có thể đóng tất cả inbound port và chỉ dùng Cloudflare Tunnel làm điểm vào duy nhất - an toàn hơn nhiều.

---

## ✅ Kết Quả Phần G

| Hạng mục          | Kết quả                             |
| ----------------- | ----------------------------------- |
| Cloudflare Tunnel | ✅ Đã tạo - `nhukhiem-tunnel`       |
| Domain public     | ✅ `https://nhukhiem.id.vn`         |
| HTTPS tự động     | ✅ Cloudflare cấp SSL miễn phí      |
| Token bảo mật     | ✅ Lưu trong `.env`, không push Git |
| Câu hỏi lý thuyết | ✅ Đã trả lời đầy đủ (8/8 câu)      |

---

[⬅ Phần F](./F.md) | [⬆ README](./README.md)

---
