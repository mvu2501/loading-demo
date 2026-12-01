# Demo loading mini app

Prototype trang loading khi mở mini app từ app Driver (chế độ Trang chủ / Loading 1 / Loading 2).

- Xem demo: https://mvu2501.github.io/loading-demo/
- **Dev: xem tab Handoff trên trang demo hoặc [HANDOFF.md](HANDOFF.md)** để có thông số chi tiết (kích thước, màu, thời gian, hiệu ứng).

## Chạy thử trên máy
Mở `index.html` bằng trình duyệt, hoặc trong thư mục này chạy:

    npx serve .

## Đưa lên GitHub Pages
1. Tạo repo mới trên GitHub (nên để Private nếu tài khoản hỗ trợ Pages cho repo private).
2. Trong thư mục này:

       git init
       git add .
       git commit -m "Demo loading mini app"
       git branch -M main
       git remote add origin https://github.com/<tài-khoản>/<tên-repo>.git
       git push -u origin main

3. Trên GitHub: Settings → Pages → Source: "Deploy from a branch" → Branch `main`, thư mục `/ (root)` → Save.
4. Sau 1–2 phút, link có dạng `https://<tài-khoản>.github.io/<tên-repo>/`.

## Cấu trúc
- `index.html` — toàn bộ giao diện và logic (HTML/CSS/JS thuần, không cần build).
- `img/` — ảnh màn hình (home, sheet, ví) và icon dịch vụ.
