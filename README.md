# BÀI TẬP LỚN - LẬP TRÌNH WEB

- **Họ và tên:** Trần Tùng Lâm
- **MSSV:** K235480106039
- **Lớp:** K59-KTP-K01
- **Học phần:** Lập trình Web
- **Website 1:** https://web1.lucyna.id.vn
- **Website 2:** https://web2.lucyna.id.vn

## Bài tập 1: Hạ tầng máy chủ và đa tên miền

### Bước 1. Môi trường Linux (WSL/VirtualBox/...)
Mô tả ngắn + lệnh `lsb_release -a`.
![Linux](images/b1_01_linux.png)

### Bước 2. Cài Docker và Docker Compose
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
docker --version && docker compose version
```
![Docker](images/b1_02_docker.png)

### Bước 3. docker-compose.yml
(Dán nội dung file docker-compose.yml)
```bash
cd BTL_Web_TranTungLam_K235480106039
sudo chown -R 1000:1000 nodered
docker compose up -d
docker compose ps
```
![Compose ps](images/b1_03_compose.png)

### Bước 4. Cloudflare Tunnel
Zero Trust → Networks → Tunnels → tạo tunnel → lấy token → dán vào `.env`.
Thêm 2 Public Hostname, cùng trỏ Service tới `http://nginx:80`:
`web1.lucyna.id.vn` và `web2.lucyna.id.vn`.
![Tunnel](images/b1_04_tunnel.png)

### Bước 5. Nginx virtual host
(Dán nội dung nginx/conf.d/default.conf)
```bash
docker compose exec nginx nginx -t && docker compose exec nginx nginx -s reload
```
![Site1](images/b1_05_site1.png)

### Tổng kết và bài học kinh nghiệm (Bài 1)
- Lỗi gặp phải / cách khắc phục / kiến thức rút ra.

## Bài tập 2: Dịch vụ API với Node-RED

### Bước 1. Flow Node-RED
Flow: `http in (GET /api/tacke)` → `function` → `http response`.
![Flow](images/b2_01_flow.png)

### Bước 2. Thuật toán
Lọc theo tham số `?min=`, sắp xếp giảm dần theo `money`, tính `tong` và `trungbinh`.
(Dán mã function)

### Bước 3. Nginx proxy_pass
(Dán khối `location /api/`)

### Bước 4. Kiểm tra API
https://web2.lucyna.id.vn/api/tacke
![API](images/b2_02_api.png)

### Bước 5. Frontend dùng fetch
(Dán mã JS trong nginx/site2/index.html)
![Site2](images/b2_03_site2.png)

### Tổng kết và bài học kinh nghiệm (Bài 2)
- Ví dụ: CORS/Mixed Content được tránh nhờ gọi đường dẫn tương đối `/api/...` cùng origin.
