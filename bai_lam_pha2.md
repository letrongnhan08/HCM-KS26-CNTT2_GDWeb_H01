# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Lê Trọng Nhân
- **Lớp:** HCM-KS26-CNTT2
- **Link repository:**https://github.com/letrongnhan08/HCM-KS26-CNTT2_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.google/aimode/441zo2wK4layDeCkg ; https://share.google/aimode/GIaNTgaQLlCWpYfr3

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file rangxinh/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 3 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |img { width: 100%; height: 300px; } |Ở mọi bề rộng, ảnh nhỏ bị phóng to vỡ nét, ảnh lớn bị ép chiều cao cứng 300px làm biến dạng, méo tỷ lệ khung hình. |img { max-width: 100%; height: auto; } |
| 2 |@media (min-width: 768) { |Thiếu đơn vị px nên trình duyệt bỏ qua toàn bộ khối truy vấn này. Từ 768px trở lên, .hero vẫn xếp dọc và .card vẫn chiếm 1 hàng 1 thẻ như trên điện thoại. |Thêm đơn vị px: @media (min-width: 768px) { |
| 3 |.card { flex-basis: 33.33%; } |Từ 768px trở lên, tổng 33.33% × 3 = 99.99% cộng thêm gap: 1.25rem của .card-list vượt quá 100% chiều rộng hàng, khiến thẻ thứ 3 bị rớt xuống dòng (chỉ hiển thị 2 thẻ mỗi hàng). |
Trừ phần gap bằng calc(33.33% - 1rem) hoặc đặt tỷ lệ nhỏ hơn khoảng cách hàng (ví dụ: flex: 1 1 30%;).
 |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
