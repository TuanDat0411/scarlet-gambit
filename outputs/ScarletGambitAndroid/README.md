# Scarlet Gambit — Trợ lý Android

PWA tiếng Việt để dùng trên Android. Mở `index.html` qua HTTPS hoặc localhost trong Chrome, chọn **Cài ứng dụng** / **Thêm vào màn hình chính** để dùng như app độc lập.

## Đưa lên GitHub Pages

Trong repo có workflow `.github/workflows/pages.yml` để tự deploy thư mục app này khi push lên nhánh `main`. Trên GitHub, vào **Settings → Pages → Build and deployment → Source**, chọn **GitHub Actions**. Sau lần push đầu, xem trạng thái tại tab **Actions**; URL trang sẽ có dạng `https://<tên-user>.github.io/<tên-repo>/`.

## Cách dùng

1. Nếu chơi trên PC, mở camera sau và hướng vào toàn màn game Silver Palace; hoặc dùng **Quét ảnh** để chọn screenshot. Với game chạy trên cùng điện thoại, dùng screenshot vì trang web không thể nhìn nội dung ứng dụng khác bằng camera của chính máy.
2. Nhấn **Quét 8 lá** (hoặc chọn ảnh). Bộ OCR đọc hạng; hình/màu ở giữa từng lá phân biệt chất Scarlet Vine: ♥ Rose đỏ, ♣ Feather xanh lục lam, ♦ Snowflake xanh lam, ♠ Moon vàng.
3. Kiểm tra kết quả quét, sửa ô nào còn mờ, rồi nhập số lượt Play và Discard còn lại (mặc định 4 mỗi loại).
4. Nhấn **Chọn: chơi hay bỏ bài**. App liệt kê 5 lá tốt nhất để Play ngay và tối đa 5 lá nên Discard để đổi.

Nhận diện chạy trong trình duyệt bằng Tesseract.js và cần Internet để tải OCR lần đầu; ảnh không được gửi lên server OCR. Scanner dùng bố cục hàng 8 lá ở phần dưới màn game. Nếu game window không lấp đầy khung ảnh, OCR có thể đọc nhầm và cần chỉnh tay. Mô phỏng xác suất giả định bộ 52 lá chuẩn, chưa tính lá đã ra khỏi bộ, cấp Chip/Integrity, Informant, Wax Seal hay luật deck đặc biệt.
