# DAYBOOK PWA

## Tải lên GitHub Pages
1. Giải nén thư mục này.
2. Trong repository `daybook-app`, chọn Add file → Upload files.
3. Tải lên 5 tệp nằm trong thư mục: `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`.
4. Nhấn Commit changes.
5. Vào Settings → Pages → Deploy from a branch → Branch `main` → Folder `/ (root)` → Save.
6. Chờ GitHub Pages xuất bản, mở URL Pages bằng Chrome Android.
7. Chọn menu ⋮ → Install app / Cài đặt ứng dụng.

## Lưu dữ liệu
- Nội dung và ảnh lưu cục bộ trong IndexedDB trên thiết bị/trình duyệt.
- Ảnh được thu nhỏ tối đa cạnh dài 1600 px và chuyển JPEG chất lượng 78% trước khi lưu.
- Không có đồng bộ đám mây.
- Dữ liệu của file HTML cũ không tự xuất hiện trên website mới vì `file://` và `https://` là hai vùng lưu trữ khác nhau. Trên bản cũ, xuất JSON bằng nút ⇧; sau khi mở PWA, dùng nút ↧ để nhập JSON.
- Không xóa dữ liệu trình duyệt hoặc gỡ ứng dụng trước khi có bản sao lưu. IndexedDB vẫn có giới hạn tùy thiết bị và trình duyệt.
