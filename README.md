# Simlydent landing page (bản thiết kế)

Trang tĩnh thuần HTML/CSS, không cần build. Đưa lên GitHub Pages:

1. Tạo repo, đẩy toàn bộ thư mục này lên nhánh `main`.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
3. Mở `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

## Cấu trúc
- `index.html`: toàn bộ trang (CSS và JS nội tuyến).
- `assets/logos/`: logo khách hàng (nhỏ, ~120px).
- `assets/screens/`: **thả ảnh chụp màn hình vào đây**, đặt tên `emr.jpg`, `lich.jpg`, `hoadon.jpg`, `doanhthu.jpg`, `kho.jpg`, `zalo.jpg`, `mobile.jpg` (tỉ lệ 16:10, ~1600×1000). Chưa có ảnh thì trang hiện khung giữ chỗ.
- `.nojekyll`, `robots.txt`.

## Cần làm trước khi công khai
- Gắn văn bản chứng minh cho câu "được Viện Răng Hàm Mặt TP.HCM đề xuất".
- Xác nhận quyền dùng logo và lời trích khách hàng.
- Thay 4 liên kết pháp lý ở footer (đang là `#`).
- Thêm `<link rel="canonical">` và ảnh `og:image` khi đã có tên miền.
- Các nút "Dùng thử", "Đặt demo" đang mở Zalo `0972090930`.
df
