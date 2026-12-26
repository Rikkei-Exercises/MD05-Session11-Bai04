# Bài tập Tối ưu hóa Nginx & Zero-Downtime Reload trên Production

## 1. Tình huống nghiệp vụ

Hệ thống E-commerce gặp 2 vấn đề:
1. Chức năng **upload Avatar** báo lỗi `413 Request Entity Too Large` khi người dùng tải ảnh `3MB` (do cấu hình mặc định của Nginx chỉ cho phép `client_max_body_size 1m`).
2. Tốc độ tải trang chậm do các file tài nguyên văn bản (HTML, CSS, JS, JSON) chưa được nén trước khi gửi về trình duyệt.

---

## 2. Cấu hình bổ sung (`client_max_body_size` và `gzip`)

Chỉnh sửa file `/etc/nginx/nginx.conf` (trong block `http { ... }`). Mẫu đầy đủ được lưu tại [nginx-optimization.conf](./nginx-optimization.conf):

```nginx
http {
    # 1. Cho phép upload file tối đa 10MB (mặc định của Nginx là 1m)
    client_max_body_size 10M;

    # 2. Bật nén Gzip cho HTML, CSS, JS, JSON, ...
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 5;
    gzip_min_length 1024;
    gzip_types
        text/plain
        text/css
        application/json
        application/javascript
        text/javascript
        application/xml
        text/xml
        image/svg+xml;
}
```

### Giải thích chi tiết từng chỉ thị

#### A. Upload tối đa 10MB (`client_max_body_size`)
- `client_max_body_size 10M;`: Nâng giới hạn kích thước request body từ mặc định **`1m`** lên **`10MB`**, khắc phục triệt để lỗi `413 Request Entity Too Large` khi upload ảnh `3MB`.
- **Vị trí đặt khuyến nghị:**
  - `http {}`: áp dụng cho mọi website/API trên Nginx.
  - `server {}`: áp dụng riêng cho 1 domain.
  - `location /api/upload {}`: **tốt nhất về bảo mật**, chỉ mở giới hạn `10M` cho đúng endpoint upload ảnh, các API JSON thông thường vẫn giữ mức nhỏ để chống spam/DoS payload lớn.
- Đừng quên đồng bộ giới hạn này ở Backend (ví dụ: `Multer` trong Node.js hoặc `spring.servlet.multipart.max-file-size` trong Spring Boot).

#### B. Nén dữ liệu (`gzip`)
- `gzip on;`: Bật tính năng nén Gzip. (Mặc định Nginx đã tự nén `text/html` nên **không** khai báo lại `text/html` trong `gzip_types` để tránh cảnh báo `duplicate MIME type "text/html"`.)
- `gzip_types ...`: Bật nén cho CSS, JS, JSON, XML, plain text và SVG. **Không** nén ảnh/video (`jpg`, `png`, `webp`, `mp4`) vì chúng đã được nén sẵn — nén thêm chỉ tốn CPU.
- `gzip_comp_level 5;`: Mức nén cân bằng tối ưu giữa dung lượng giảm được và tải CPU (thang 1–9; production nên dùng 4–6).
- `gzip_min_length 1024;`: Chỉ nén các file ≥ `1KB` để tránh lãng phí CPU cho response quá nhỏ.
- `gzip_proxied any;`: Nén cả các response đi qua Reverse Proxy (từ React/API Gateway).
- `gzip_vary on;`: Thêm header `Vary: Accept-Encoding` giúp CDN và proxy cache đúng bản nén và bản không nén.

---

## 3. Câu hỏi bẫy: `systemctl reload nginx` vs `systemctl restart nginx` trên Production

### Lệnh BẮT BUỘC gõ đầu tiên để kiểm tra lỗi cú pháp
```bash
sudo nginx -t
```
Lệnh này kiểm tra toàn bộ cú pháp file cấu hình và các file được tham chiếu. Nếu báo lỗi (`test failed`), **tuyệt đối không** áp dụng cấu hình cho tới khi sửa xong.

### Trên Production nên dùng `systemctl reload nginx` (KHÔNG dùng `restart`)

Cách chạy an toàn chuẩn trên production:
```bash
sudo nginx -t && sudo systemctl reload nginx
```

### Sự khác biệt chí mạng giữa hai lệnh

| Tiêu chí | `systemctl reload nginx` (Zero-downtime) | `systemctl restart nginx` (Có downtime) |
| --- | --- | --- |
| Cơ chế hoạt động | Gửi tín hiệu `SIGHUP` tới Master process. Master tạo **worker mới** dùng config mới; **worker cũ** tiếp tục xử lý nốt request đang dở rồi mới tự thoát. | Dừng cứng toàn bộ tiến trình Nginx hiện tại, rồi khởi động lại từ đầu. |
| Ảnh hưởng khách đang online | **Zero-downtime**: Không ngắt kết nối nào. Khách đang thanh toán, gọi API hay upload ảnh vẫn hoàn tất bình thường. | **Rớt kết nối đột ngột**: Khách đang checkout/upload bị lỗi giữa chừng, xuất hiện khoảng gián đoạn dịch vụ (downtime). |
| Nếu config mới bị lỗi cú pháp | Nginx **từ chối áp dụng config lỗi và tiếp tục chạy bằng config cũ** → web vẫn sống. | Nginx **tắt xong không khởi động lại được** → **sập toàn bộ website** cho tới khi sửa xong. |

---

## 4. Kiểm tra kết quả sau khi áp dụng

```bash
# 1. Kiểm tra cú pháp và reload an toàn
sudo nginx -t && sudo systemctl reload nginx

# 2. Kiểm tra Gzip đã hoạt động (tìm dòng "Content-Encoding: gzip" trong output)
curl -H "Accept-Encoding: gzip" -I http://localhost/assets/main.js

# 3. Kiểm tra upload Avatar:
# - Upload ảnh 3MB (và <= 10MB) -> Thành công (200 OK / 201 Created)
# - Upload file > 10MB          -> Bị Nginx chặn đúng với lỗi 413 Request Entity Too Large
```
