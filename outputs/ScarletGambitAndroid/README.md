# Scarlet Gambit — Trợ lý Android

PWA tiếng Việt để dùng trên Android. Mở `index.html` qua HTTPS hoặc localhost trong Chrome, chọn **Cài ứng dụng** / **Thêm vào màn hình chính** để dùng như app độc lập.

## Đưa lên GitHub Pages

Trong repo có workflow `.github/workflows/pages.yml` để tự deploy thư mục app này khi push lên nhánh `main`. Trên GitHub, vào **Settings → Pages → Build and deployment → Source**, chọn **GitHub Actions**. Sau lần push đầu, xem trạng thái tại tab **Actions**; URL trang sẽ có dạng `https://<tên-user>.github.io/<tên-repo>/`.

## Cách dùng

1. Mở camera sau hoặc chọn ảnh chụp màn chơi.
2. Xác nhận hạng và chất của cả 8 lá. Biểu tượng chất theo bộ Scarlet Vine: ♥ Rose, ♣ Feather, ♦ Snowflake, ♠ Moon.
3. Nhập số lượt Play và Discard còn lại (mặc định 4 mỗi loại).
4. Nhấn **Chọn: chơi hay bỏ bài**. App liệt kê 5 lá tốt nhất để Play ngay và tối đa 5 lá nên Discard để đổi.

Ứng dụng dùng 8 lá đang có, tìm tay 5 lá tốt nhất để Play, rồi mô phỏng các phương án Discard tối đa 5 lá và chọn tay 5 lá tốt nhất sau khi rút thay thế. Camera hiện chụp/hiển thị khung hình để đối chiếu; ứng dụng chưa tự nhận dạng lá từ ảnh. Mô phỏng giả định bộ 52 lá chuẩn và chưa tính lá đã ra khỏi bộ, cấp Chip/Integrity, Informant, Wax Seal hay luật deck đặc biệt. Vì vậy kết quả là gợi ý xác suất, không phải dự đoán điểm chính xác.
