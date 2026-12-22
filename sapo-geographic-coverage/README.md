# SAPO Geographic Coverage Đà Nẵng

Bản đồ tương tác chạy dưới dạng website tĩnh, phù hợp triển khai bằng GitHub Pages.

## Cấu trúc

- `index.html`: giao diện và mã JavaScript của bản đồ.
- `assets/areas/`: nơi lưu ảnh minh họa theo từng phường/xã (có thể tạo thư mục con theo địa bàn).

## Đưa website lên GitHub Pages

1. Tạo một repository mới trên GitHub, ví dụ `sapo-geographic-coverage`.
2. Tải toàn bộ nội dung thư mục này lên repository (giữ `index.html` ở thư mục gốc).
3. Mở **Settings → Pages**.
4. Trong **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, folder `/ (root)`, rồi nhấn **Save**.
6. Chờ GitHub Pages triển khai và mở URL được hiển thị trong mục Pages.

## Thêm ảnh địa bàn để tất cả người xem đều thấy

GitHub Pages là website tĩnh. Để ảnh mới xuất hiện với mọi người, quản trị viên cần:

1. Tải ảnh lên `assets/areas/` (nên đặt tên không dấu, ví dụ `tam-ky-01.jpg`).
2. Trong `index.html`, tìm `const AREA_PHOTOS = {`.
3. Thêm ảnh vào đúng khóa địa bàn, dùng đường dẫn tương đối. Ví dụ:

```js
const AREA_PHOTOS = {
  'tamky': [
    { src: 'assets/areas/tam-ky-01.jpg', caption: 'Hoạt động tại Tam Kỳ' }
  ]
};
```

Giữ nguyên các mục ảnh đã có, chỉ bổ sung mục mới vào danh sách tương ứng.

## Lưu ý về nút “Thêm ảnh” trong giao diện

Nút thêm ảnh ở phiên bản hiện tại lưu ảnh vào `localStorage` của trình duyệt đang sử dụng. Ảnh được thêm theo cách này chỉ hiển thị trên chính trình duyệt đó, không tự đồng bộ cho các Sale/trưởng phòng khác. Muốn ảnh được mọi người cùng xem, hãy tải ảnh vào repository và cập nhật `AREA_PHOTOS` như hướng dẫn trên.

## Phạm vi truy cập

GitHub Pages thường tạo website công khai. Người có URL có thể truy cập; không xem đây là cơ chế bảo mật hoặc phân quyền nội bộ. Không đưa dữ liệu nhạy cảm hoặc bí mật lên repository/website công khai.
