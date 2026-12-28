1. Số quy tắc `flex-basis` khớp `.plant-card` (ngăn Styles):
   - Trước viết lại: 1 quy tắc hoạt động theo từng mốc (390px: 100%, 768px: 48%, 1280px: 23%; các mốc nhỏ hơn bị gạch ngang do cascade).
   - Sau viết lại: [điền số đếm thực tế sau khi đo lại trên DevTools / chỉnh `flex` hoặc `flex-basis`].

2. Đối chiếu `.site-header` và `.plant-card` (Trước / Sau):
   - 390px: header 112px, card 358px.
   - 768px: header 70.4px, card 353.3px.
   - 1024px: header 70.4px, card 228.2px.
   - 1280px: header 70.4px, card 287px.
   - Ghi chú lệch (nếu có): `.plant-list` hiện dùng `justify-content: space-between` và `flex-basis` phần trăm (`48%`, `23%`) mà không đặt `gap`, nên bề rộng thẻ ở 768/1024/1280px cần xác nhận lại bằng Computed/Layout.
