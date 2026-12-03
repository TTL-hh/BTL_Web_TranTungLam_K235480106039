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
**Kết quả đạt được:** Dựng thành công hạ tầng gồm 5 dịch vụ (nginx, nodered, mariadb, phpmyadmin, cloudflared) bằng Docker Compose trên Ubuntu chạy trong VMware. Hai website chạy độc lập trên hai sub-domain thật (`web1.lucyna.id.vn`, `web2.lucyna.id.vn`) và được công khai ra Internet qua Cloudflare Tunnel.

**Các lỗi kỹ thuật đã gặp và cách khắc phục:**

| STT | Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
|---|---|---|---|
| 1 | `permission denied while trying to connect to the docker API at unix:///var/run/docker.sock` | Tài khoản người dùng chưa thuộc nhóm `docker` nên không có quyền truy cập Docker socket | Chạy `sudo usermod -aG docker $USER`, sau đó đăng xuất/đăng nhập lại để nhóm mới có hiệu lực |
| 2 | `Command 'Ssudo' not found`, `^[[200~` và ký tự `~` dính vào cuối lệnh | Dán lệnh vào terminal không đúng cách làm dính ký tự điều khiển (bracketed paste) và ký tự thừa | Dán bằng `Ctrl+Shift+V` hoặc gõ tay các lệnh ngắn, đọc lại dòng lệnh trước khi nhấn Enter |
| 3 | `Command 'newgrp' not found` | Máy chưa cài gói `util-linux-extra` | Không cần cài thêm, đăng xuất rồi đăng nhập lại là đủ để áp dụng quyền nhóm |
| 4 | `sudo reboot` báo `Operation inhibited ... user session inhibited` | Phiên đăng nhập đồ họa đang mở nên hệ thống chặn việc tắt máy | Dùng `sudo systemctl reboot -i` hoặc khởi động lại bằng giao diện |
| 5 | Không thấy tab "Public Hostname" khi cấu hình Tunnel | Cloudflare đã đổi giao diện, mục này nay là "Published application route" | Vào Networking → Tunnels → chọn tunnel → Routes → Add route → Published application |
| 6 | Trang tạo Tunnel mặc định hiện lệnh cho Windows | Hệ điều hành mặc định được chọn là Windows | Chọn môi trường **Docker** rồi lấy phần token để đặt vào biến `CF_TUNNEL_TOKEN` trong `.env` |

**Kiến thức rút ra:**
- Docker cần quyền truy cập socket, người dùng thường phải thuộc nhóm `docker`, và thay đổi nhóm chỉ có hiệu lực ở phiên đăng nhập mới.
- Cloudflare Tunnel hoạt động theo chiều kết nối **đi ra** từ máy chủ, nên không cần mở cổng hay có IP công cộng. Mỗi hostname được trỏ về `http://nginx:80`, còn việc phân biệt website do Nginx đảm nhiệm qua `server_name`.
- Token của tunnel cấp quyền vào tài khoản nên phải đặt trong tệp `.env` và loại khỏi kho mã nguồn bằng `.gitignore`.
- Giao diện các dịch vụ đám mây thay đổi thường xuyên, nên cần đọc tài liệu chính thức hiện hành thay vì chỉ làm theo hướng dẫn cũ.
- Nên đọc lại câu lệnh trước khi chạy, vì một ký tự thừa cũng có thể làm sai toàn bộ lệnh.

---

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
**Kết quả đạt được:** Xây dựng API RESTful `GET /api/tacke` bằng Node-RED (`http in` → `function` → `http response`) trả về JSON theo đúng định dạng yêu cầu. Thuật toán xử lý: lọc danh sách theo tham số `min`, sắp xếp giảm dần theo `money`, tính `tong` và `trungbinh`. Nginx định tuyến `/api/` tới Node-RED bằng `proxy_pass`, trang web dùng `fetch()` để gọi API và hiển thị dữ liệu dạng bảng.

**Các vấn đề kỹ thuật và cách xử lý:**

| STT | Vấn đề | Cách xử lý |
|---|---|---|
| 1 | Nguy cơ lỗi CORS và Mixed Content khi trang web gọi API | Gọi API bằng đường dẫn tương đối `/api/tacke` trên cùng tên miền, sau đó Nginx chuyển tiếp nội bộ tới `http://nodered:1880`. Trình duyệt chỉ thấy một origin HTTPS nên không bị chặn |
| 2 | Node-RED không ghi được dữ liệu vào thư mục `/data` | Phân quyền thư mục bằng `sudo chown -R 1000:1000 nodered` vì container chạy với người dùng có UID 1000 |
| 3 | Tiếng Việt trong JSON có thể hiển thị sai | Đặt header `Content-Type: application/json; charset=utf-8` trong function node |
| 4 | Cần chụp giao diện editor Node-RED nhưng dịch vụ không mở cổng ra ngoài | Mở cổng `127.0.0.1:1880` tạm thời để chụp minh chứng, sau đó đóng lại để tránh lộ trình soạn thảo chưa có mật khẩu ra Internet |

**Kiến thức rút ra:**
- Reverse proxy giúp gom nhiều dịch vụ (web tĩnh, API) về cùng một tên miền, vừa đơn giản hóa cấu hình phía client vừa tránh các lỗi bảo mật của trình duyệt.
- Trong Docker Compose, các container gọi nhau bằng tên dịch vụ (`nodered`, `nginx`) thông qua mạng nội bộ, không cần dùng IP.
- Node-RED cho phép dựng nhanh một API chỉ với 3 node, phù hợp để thử nghiệm và học tập, còn dịch vụ chạy thật cần bổ sung xác thực và kiểm tra dữ liệu đầu vào.
- Dữ liệu từ người dùng (như tham số `min`) cần được ép kiểu và kiểm tra giá trị hợp lệ trước khi xử lý để tránh lỗi bất thường.
