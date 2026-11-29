# Trạm Thanh Lọc (PWA)

Web tĩnh, chạy offline, cài được lên màn hình chính.

## Cấu trúc
- `index.html` – ứng dụng
- `manifest.webmanifest` – cấu hình PWA
- `sw.js` – service worker (offline + cache font)
- `icons/` – icon 192/512, maskable, apple-touch, favicon
- `.nojekyll`, `404.html` – tương thích GitHub Pages
- `.github/workflows/pages.yml` – tự động deploy (tuỳ chọn)

## Xuất bản
1. Tạo repo trên GitHub, upload **toàn bộ** nội dung thư mục này vào nhánh `main` (nhớ cả file ẩn `.nojekyll` và `.github`).
2. **Settings → Pages → Build and deployment → Source**:
   - Cách A (đơn giản): *Deploy from a branch* → `main` / `/ (root)`.
   - Cách B: *GitHub Actions* (dùng workflow có sẵn).
3. Chờ 1–2 phút, mở `https://<tên-user>.github.io/<tên-repo>/`.

## Cập nhật nội dung
Sửa `index.html`, rồi **tăng `VERSION` trong `sw.js`** (vd `v1.0.1`) để máy người dùng nhận bản mới.

## Cài đặt
- Android/Chrome: menu ⋮ → *Cài đặt ứng dụng*.
- iPhone/Safari: Chia sẻ → *Thêm vào MH chính*.
- PWA yêu cầu HTTPS (GitHub Pages đã có sẵn).
