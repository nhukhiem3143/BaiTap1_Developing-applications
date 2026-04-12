# Phần E - Triển Khai & Kiểm Thử Ứng Dụng

> **Sinh viên:** Nguyễn Như Khiêm - MSSV: K225480106030

---

## E.1. Build và Khởi Động Lại Hệ Thống

```bash
cd ~/myapp

# Build image cho myapi từ Dockerfile
docker compose build myapi
```

![](images/img-2026-04-12-15-28-15.png)

```bash
# Khởi động lại toàn bộ hệ thống
docker compose up -d
```

```bash
# Kiểm tra trạng thái
docker compose ps
```

![](images/img-2026-04-12-15-31-42.png)

---

## E.2. Kiểm Tra Flask API (port 9630)

**Test trực tiếp qua port 9630:**

```bash
# Lấy câu đố ngẫu nhiên
"http://localhost:9630/cau-do"
```

![](images/img-2026-04-12-17-19-14.png)

**Test qua nginx proxy:**

```bash
"http://10.68.187.200//api/cau-do"
```

![](images/img-2026-04-12-15-52-56.png)

---

## E.3. Tạo API trên Node-RED

### E.3.1. Truy Cập Node-RED

Mở trình duyệt, truy cập:

```
http://10.68.187.200:1880
```

Đăng nhập bằng tài khoản đã cấu hình trong `settings.js`:

![](images/img-2026-04-12-14-55-45.png)

![](images/img-2026-04-12-14-56-07.png)

### E.3.2. Tạo Flow `/xin-chao` Node-RED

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
  sinh_vien: "Nguyễn Như Khiêm",
  mssv: "K225480106030",
  lop: "K58KTPM",
  chuyen_nganh: "Công nghệ phần mềm",
  mon_hoc: "Phát triển ứng dụng với mã nguồn mở",
  domain: "nhukhiem.id.vn",
  stack: ["Nginx", "Flask", "Node-RED", "Docker"],
  thoi_gian: new Date().toLocaleString("vi-VN", {
    timeZone: "Asia/Ho_Chi_Minh",
  }),
  service: "Node-RED API",
};
return msg;
```

**Cấu hình node `http response`:**

- **Status code:** `200`
- Bấm **Done**

**Bấm nút Deploy** (góc trên phải, màu đỏ):

![](images/img-2026-04-12-14-58-45.png)

### E.3.3. Test API Node-RED

Test API Node-RED:

```bash
http://10.68.187.200:1880/xin-chao
```

![](images/img-2026-04-12-17-53-19.png)

---

## E.4. Cập Nhật nginx.conf Để Proxy Tới Node-RED

Thêm location `/nodered` trỏ tới Node-RED:

```bash
nano ~/myapp/nginx/nginx.conf
```

Thêm location cho nodered

```nginx
        location /nodered/ {
            proxy_pass http://mynodered:1880/;
            proxy_set_header Host              $host;
            proxy_set_header X-Real-IP         $remote_addr;
            proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        }
```

Reload nginx:

```bash
docker compose exec mynginx nginx -s reload
```

![](images/img-2026-04-12-17-37-27.png)

---

## E.5. Kiểm Tra Web Qua Nginx (Proxy)

**Test qua nginx proxy:**

```bash
"http://10.68.187.200//api/cau-do"
```

![](images/img-2026-04-12-15-52-56.png)

# Test qua proxy /api/hello (Node-RED)

```bash
http://10.68.187.200/nodered/xin-chao
```

![](images/img-2026-04-12-17-53-51.png)

---

## E.6. Cập Nhật `./myweb/index.html` — Hiển Thị thông tin cá nhân và câu đố

Giao diện tải câu đố ngay khi mở trang. Người dùng nhập đáp án và bấm **Kiểm tra** — hỗ trợ cả có dấu lẫn không dấu, không phân biệt chữ hoa thường.

```bash
nano ./myweb/index.html
```

Cập nhật html và thêm js

```html
<div class="card">
  <!-- CỘT TRÁI: thông tin sinh viên -->
  <div class="left">
    <div class="avatar">&#128393;</div>
    <div class="sv-name" id="sv-name">Đang tải...</div>
    <div class="sv-mssv" id="sv-mssv"></div>
    <div class="divider"></div>

    <div class="info-list">
      <div class="info-item">
        <span class="info-label-l">Lớp</span>
        <span class="info-value-l" id="sv-lop"></span>
      </div>

      <div class="info-item">
        <span class="info-label-l">Chuyên ngành</span>
        <span class="info-value-l" id="sv-cn"></span>
      </div>

      <div class="info-item">
        <span class="info-label-l">Môn học</span>
        <span class="info-value-l">Phát triển ứng dụng với mã nguồn mở</span>
      </div>

      <div class="info-item">
        <span class="info-label-l">Domain</span>
        <span class="info-value-l">nhukhiem.id.vn</span>
      </div>

      <div class="info-item">
        <span class="info-label-l">Stack</span>
        <span class="info-value-l" id="sv-stack"></span>
      </div>

      <div class="info-item">
        <span class="info-label-l">Thời gian</span>
        <span class="info-value-l" id="sv-time"></span>
      </div>
    </div>
  </div>

  <!-- CỘT PHẢI: giao diện giải đố (chỉ UI, không có logic) -->
  <div class="right">
    <div class="puzzle-header">
      <div class="puzzle-icon">&#129513;</div>
      <div>
        <div class="puzzle-title">Giải Đố</div>
        <div class="puzzle-subtitle">Trả lời câu đố thông qua Flask API</div>
      </div>
    </div>

    <div class="nav-row">
      <span class="nav-label" id="nav-label">Đang tải...</span>
      <div class="nav-btns">
        <button class="nav-btn" onclick="prevCau()" title="Câu trước">
          &#8592;
        </button>
        <button class="nav-btn" onclick="nextCau()" title="Câu tiếp">
          &#8594;
        </button>
      </div>
    </div>

    <div class="question-box">
      <span class="question-text loading" id="question-text"
        >Đang tải câu đố từ API...</span
      >
    </div>

    <input
      class="ans-input"
      type="text"
      id="ans-input"
      placeholder="Nhập đáp án (có dấu hoặc không dấu đều được)..."
      autocomplete="off"
    />

    <div class="btn-row">
      <button class="btn btn-primary" onclick="kiemTra()">
        &#10004; Kiểm tra
      </button>
      <button class="btn btn-secondary" onclick="xemGoiY()">
        &#128161; Gợi ý
      </button>
      <button class="btn btn-secondary" onclick="cauMoi()">
        &#8635; Câu mới
      </button>
    </div>

    <div class="result-box" id="result-box"></div>
    <div class="hint-text" id="hint-text"></div>
  </div>
</div>

<script>

  /* ── Load thông tin từ Node-RED ── */
  async function loadProfileFromNodeRed() {
    try {
      const res = await fetch('/nodered/xin-chao');
      if (!res.ok) throw new Error('HTTP ' + res.status);

      const data = await res.json();

      // Gán dữ liệu vào UI
      document.getElementById('sv-name').textContent = data.sinh_vien || 'N/A';
      document.getElementById('sv-mssv').textContent = data.mssv || '';
      document.getElementById('sv-lop').textContent = data.lop || '';
      document.getElementById('sv-cn').textContent = data.chuyen_nganh || '';
      document.getElementById('sv-time').textContent = data.thoi_gian || '';
      document.getElementById('sv-stack').textContent = (data.stack || []).join(' · ');

    } catch (e) {
      document.getElementById('sv-name').textContent = '⚠️ Lỗi Node-RED';
      console.error('Node-RED error:', e);
    }
  }

  let danhSachCau = [];
  let curIdx = 0;
  let curCau = null; /
  function showResult(cls, html) {
    const rb = document.getElementById('result-box');
    rb.className = 'result-box';
    rb.innerHTML = '';
    rb.style.display = 'none';
    void rb.offsetHeight;

    rb.className = `result-box ${cls}`;
    rb.style.display = 'block';
    rb.innerHTML = html;
  }


  function clearResult() {
    const rb = document.getElementById('result-box');
    rb.className = 'result-box';
    rb.innerHTML = '';
    rb.style.display = 'none';
  }

  function renderCau(cau) {
    curCau = cau;
    const total = danhSachCau.length || '?';
    document.getElementById('nav-label').textContent = 'Câu ' + (curIdx + 1) + ' / ' + total;
    const qt = document.getElementById('question-text');
    qt.textContent = '❓ ' + cau.cau_hoi;
    qt.className = 'question-text';
    document.getElementById('ans-input').value = '';
    document.getElementById('hint-text').textContent = '';
    clearResult();
  }
  async function loadDanhSach() {
    const res = await fetch('/api/cau-do/all');
    if (!res.ok) throw new Error('HTTP ' + res.status);
    const data = await res.json();
    return data.danh_sach || [];
  }

  async function fetchCauNgauNhien() {
    const res = await fetch('/api/cau-do');
    if (!res.ok) throw new Error('HTTP ' + res.status);
    return res.json();
  }

  async function goiKiemTra(id, dapAn) {
    const url = '/api/kiem-tra?id=' + id + '&dap_an=' + encodeURIComponent(dapAn);
    const res = await fetch(url);
    if (!res.ok) throw new Error('HTTP ' + res.status);
    return res.json();
  }

  async function cauMoi() {
    try {
      const cau = await fetchCauNgauNhien();
      const idx = danhSachCau.findIndex(c => c.id === cau.id);
      if (idx !== -1) curIdx = idx;
      renderCau(cau);
    } catch (e) {
      showResult('err', '⚠️ Không kết nối được API: ' + e.message);
    }
  }

  function prevCau() {
    if (!danhSachCau.length) return;
    curIdx = (curIdx - 1 + danhSachCau.length) % danhSachCau.length;
    renderCau(danhSachCau[curIdx]);
  }

  function nextCau() {
    if (!danhSachCau.length) return;
    curIdx = (curIdx + 1) % danhSachCau.length;
    renderCau(danhSachCau[curIdx]);
  }

  function xemGoiY() {
    if (curCau) document.getElementById('hint-text').textContent = '💡 ' + curCau.goi_y;
  }

  async function kiemTra() {
    if (!curCau) { await cauMoi(); return; }

    const dapAn = document.getElementById('ans-input').value.trim();
    if (!dapAn) {
      showResult('warn', '⚠️ Nhập đáp án trước!');
      return;
    }

    try {
      const data = await goiKiemTra(curCau.id, dapAn);

      if (data.chinh_xac === true) {
        showResult('ok', '✅ <strong>ĐÚNG!</strong> ' + (data.binh_luan || ''));
      } else {
        const dapchinhhxac = data.dap_an_chinh_xac
          ? '<br>Đáp án đúng: <strong>' + data.dap_an_chinh_xac + '</strong>'
          : '';
        showResult('err', '❌ <strong>SAI.</strong> ' + (data.binh_luan || '') + dapchinhhxac);
      }
    } catch (e) {
      showResult('err', '⚠️ Lỗi kết nối API: ' + e.message);
    }
  }

  document.getElementById('ans-input').addEventListener('keydown', e => {
    if (e.key === 'Enter') kiemTra();
  });
  (async () => {
    loadProfileFromNodeRed();
    try {
      danhSachCau = await loadDanhSach();
    } catch {
      danhSachCau = [];
    }

    try {
      const cau = await fetchCauNgauNhien();
      const idx = danhSachCau.findIndex(c => c.id === cau.id);
      curIdx = idx !== -1 ? idx : 0;
      renderCau(cau);
    } catch (e) {
      document.getElementById('question-text').textContent = '⚠️ Không tải được câu đố: ' + e.message;
    }
  })();
</script>
```

Lưu file: `Ctrl+O` → Enter → `Ctrl+X`

Reload nginx để áp dụng thay đổi:

```bash
docker compose exec mynginx nginx -s reload
```

---

## E.7. Test Tính Năng Trang Web (index.html)

Mở trình duyệt tại `http://10.68.187.200`, nhập câu đố vào ô input và bấm **Kiểm tra**:

![](images/img-2026-04-12-17-55-15.png)

---

## ✅ Kết Quả Phần E

| Service               | URL                                     | Trạng thái   |
| --------------------- | --------------------------------------- | ------------ |
| Nginx (Web)           | `http://10.68.187.200`                  | ✅ Hoạt động |
| Flask API (trực tiếp) | `http://10.68.187.200:9630/api/cau-do`  | ✅ Hoạt động |
| Node-RED (trực tiếp)  | `http://10.68.187.200:1880/xin-chao`    | ✅ Hoạt động |
| Proxy /api (Flask)    | `http://10.68.187.200/api/cau-do`       | ✅ Hoạt động |
| Proxy /nodered        | `http://10.68.187.200/nodered/xin-chao` | ✅ Hoạt động |

---

[⬅ Phần D](./D.md) | [⬆ README](./README.md) | [➡ Phần F: Gỡ lỗi](./F.md)
