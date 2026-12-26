# Scarlet Gambit — Trợ lý Android

PWA tiếng Việt để dùng trên Android. Mở `index.html` qua HTTPS hoặc localhost trong Chrome, chọn **Cài ứng dụng** / **Thêm vào màn hình chính** để dùng như app độc lập.

## Đưa lên GitHub Pages

Trong repo có workflow `.github/workflows/pages.yml` để tự deploy thư mục app này khi push lên nhánh `main`. Trên GitHub, vào **Settings → Pages → Build and deployment → Source**, chọn **GitHub Actions**. Sau lần push đầu, xem trạng thái tại tab **Actions**; URL trang sẽ có dạng `https://<tên-user>.github.io/<tên-repo>/`.

## Cách dùng

1. Mở camera sau hoặc chọn ảnh chụp màn chơi.
2. Xác nhận hạng và chất của từng lá trong 5 ô. Biểu tượng chất theo bộ Scarlet Vine: ♥ Rose, ♣ Feather, ♦ Snowflake, ♠ Moon.
3. Chọn số lượt đổi còn lại rồi nhấn **Tính nước đi tốt nhất**.

Ứng dụng mô phỏng các phương án giữ/bỏ theo bộ 52 lá chuẩn và xếp hạng tay bài poker. Camera hiện chụp/hiển thị khung hình để đối chiếu; ứng dụng chưa tự nhận dạng lá từ ảnh. Điểm Scarlet Gambit còn chịu ảnh hưởng bởi Chip, Integrity, Informant và các nâng cấp, vì vậy kết quả là gợi ý xác suất theo hạng tay bài chứ không phải dự đoán điểm chính xác.
