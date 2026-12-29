# Lựa chọn kỹ thuật và lý do

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

Mình đặt `.project-list` là hộp linh hoạt có `flex-wrap: wrap` và `gap: 24px`, còn thẻ `.project-card` dùng viết tắt `flex: 1 1 <kích thước cơ sở>`: `100%` trên điện thoại, `40%` từ `768px` và `20%` từ `1024px`. Không đặt `width` hay `margin` lên thẻ dự án để tránh cộng dồn làm rớt dòng sớm.

Lý do: dùng phần trăm thay vì `px` cố định giúp thẻ co giãn mượt giữa hai điểm ngắt. Nếu đổi `20%` thành `30%` ở `1024px` (vùng nội dung `960px`), 3 thẻ chiếm `3 × 288 + 48 = 912px` nên vừa 1 dòng, còn thẻ thứ 4 bị rớt xuống dưới; ở mức `20%`, 4 thẻ có kích thước tối thiểu `4 × 192 + 72 = 840px ≤ 960px` nên xếp đúng 4 thẻ đều nhau, mỗi thẻ rộng `222px` ở `1024px` và `254px` ở `1280px`. Tương tự, với `768px` (vùng nội dung `704px`), `40%` cho đúng 2 thẻ rộng `340px` mỗi dòng.

## 2. Cách đặt điểm ngắt và thứ tự viết

Mình viết quy tắc gốc cho khung điện thoại `390px` và chỉ dùng đúng hai khối `@media (min-width: 768px)` và `@media (min-width: 1024px)` đặt theo thứ tự từ nhỏ đến lớn ở cuối tệp `css/style.css`, không trộn `max-width` vào truy vấn.

Lý do: cách ưu tiên điện thoại trước (*Mobile-First*) giúp mã gọn, ít ghi đè hơn so với viết cho màn hình lớn rồi lại thu nhỏ lại. Ở điện thoại các khối chỉ cần xếp dọc tự nhiên; khi lên `768px` chỉ cần đổi header, hero, footer sang hàng ngang và tăng số cột kỹ năng lên 3, dự án lên 2; còn từ `1024px` mới mở đủ 6 kỹ năng, 4 dự án một hàng, 3 mốc hành trình và chia đôi cột liên hệ `1 : 2`. Hai mốc `768px` và `1024px` gắn theo không gian nội dung cần thiết chứ không gắn theo tên mẫu điện thoại cụ thể.

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

Mình đặt `* { box-sizing: border-box; }`, lớp `.container` có `max-width: 1152px`, `margin: 0 auto`, `padding: 0 16px` (điện thoại) rồi tăng lên `0 32px` từ `768px`. Mọi thẻ `img` đều có `max-width: 100%; height: auto;` để ảnh tự thu theo khung chứa.

Lý do: `max-width` thay cho `width: 1152px` giúp vùng nội dung tự thu hẹp trên màn hình nhỏ thay vì tràn ngang gây thanh cuộn. Phần nền của từng `section` vẫn phủ kín chiều ngang màn hình, còn nội dung luôn nằm giữa: đo được `358px` ở `390px`, `704px` ở `768px`, `960px` ở `1024px` và `1088px` (bắt đầu cách mép trái `96px`) ở `1280px`. Nhờ dùng phần trăm cho `flex-basis` và `box-sizing: border-box`, khi kéo từ `320px` tới `1400px` không phát sinh thanh cuộn ngang ở bất kỳ bề rộng nào.