# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Số dùng từ Khối 1 (bài A · Keeply): giá 99.000đ/tháng; chi phí AI trung bình 28.000đ mỗi người trả tiền; 10% nặng nhất 85.000đ; người miễn phí 2.500đ; CAC 420.000đ; mục tiêu LTV/CAC ≥ 3 và hoàn vốn ≤ 6 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ lại mỗi tuần sau tuần 4 | ≥ 0,987 | 0,980-0,987 | < 0,980 | TỰ TÍNH: xem phép tính L1 | Dưới 0,987 mình không đạt LTV/CAC 3, dưới 0,980 thì LTV/CAC còn chưa tới 2. |
| L2 | Kích hoạt ngày đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 29/12/2026 | Khối 1 không đủ để mình suy ra mức kích hoạt, slide cũng ghi chỉ số này phải tự đo. |
| L3 | Chi phí AI nhóm dùng nặng trên doanh thu | ≤ 0,29 | 0,29-0,65 | > 0,65 | TỰ TÍNH: xem phép tính L3 | Trên 0,65 thì riêng người dùng nặng cần hơn 12 tháng mới hoàn được CAC. |
| O1 | Dùng thử sang trả tiền | > 8,5% | 5-8,5% | < 5% | NGÀNH: RevenueCat State of Subscription Apps 2026 (deck Day 27, slide 31) · kiểm tra 14/12/2026 | 8,5% là trung vị app có AI, 5% thấp hơn cả app không AI (5,6%). |
| O2 | Chi phí AI người miễn phí trên mỗi người trả tiền | ≤ 1.000đ | 1.000-36.000đ | > 36.000đ | TỰ TÍNH: xem phép tính O2 | Đây là phần ngân sách AI còn lại cho người miễn phí sau khi trừ người trả tiền mà vẫn hoàn vốn đúng hạn. |
| O3 | Người trả tiền còn dùng trong tuần | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 29/12/2026 | Mình không có số ngành và chưa có lịch sử riêng của người trả tiền. |
| G1 | Còn trả tiền sau 12 tháng | > 30% | 21-30% | < 21% | NGÀNH: RevenueCat State of Subscription Apps 2026 (deck Day 27, slide 31) · kiểm tra 14/12/2026 | 21,1% là trung vị gói năm của app có AI, 30,7% là của app không AI. |
| G2 | Thời gian hoàn vốn CAC | ≤ 6 tháng | 6-12 tháng | > 12 tháng | TỰ TÍNH: xem phép tính G2 | Xanh là mục tiêu của công ty, đỏ là trần 12 tháng trên slide. |

## Phép tính TỰ TÍNH

Lãi gộp mỗi người trả tiền mỗi tháng (chưa tính người miễn phí): 99.000 − 28.000 = 71.000đ.

### L1

LTV cần đạt: 420.000 × 3 = 1.260.000đ
Số tháng khách phải ở lại: 1.260.000 ÷ 71.000 ≈ 17,75 tháng
Churn tháng tối đa: 1 ÷ 17,75 ≈ 5,6%
Đổi sang tuần (52 ÷ 12 ≈ 4,33 tuần/tháng): (1 − 0,056)^(1 ÷ 4,33) ≈ 0,987 (mức xanh)
Mức đỏ mình đặt ở LTV/CAC dưới 2 (mất một phần ba mục tiêu): 420.000 × 2 = 840.000đ; 840.000 ÷ 71.000 ≈ 11,8 tháng; churn 1 ÷ 11,8 ≈ 8,5%
(1 − 0,085)^(1 ÷ 4,33) ≈ 0,980 (mức đỏ)

Giả định mình phải kiểm: tỷ lệ còn ghi biên bản của một đợt đăng ký đại diện cho tỷ lệ còn trả tiền. Sau 2 chu kỳ, mình đối chiếu với churn thật ở cổng thanh toán; lệch nhiều thì đổi cách đo L1.
Mình lấy trung bình 2 tuần để một tuần lễ, Tết hay lỗi app không tự làm đèn đổi màu.

### L3

Hoàn vốn ≤ 6 tháng cần lãi gộp ≥ 420.000 ÷ 6 = 70.000đ, tức chi phí AI ≤ 99.000 − 70.000 = 29.000đ
Mức xanh: 29.000 ÷ 99.000 ≈ 0,29
Trần 12 tháng cần lãi gộp ≥ 420.000 ÷ 12 = 35.000đ, tức chi phí AI ≤ 99.000 − 35.000 = 64.000đ
Mức đỏ: 64.000 ÷ 99.000 ≈ 0,65

### O2

Tổng chi phí AI cho phép mỗi người trả tiền (hoàn vốn 6 tháng): 29.000đ
Người trả tiền đã dùng 28.000đ, phần còn lại cho người miễn phí: 29.000 − 28.000 = 1.000đ (mức xanh)
Trần 12 tháng: 64.000 − 28.000 = 36.000đ (mức đỏ)

### G2

Mức xanh theo mục tiêu công ty: 420.000 ÷ 70.000 = 6 tháng
Mức đỏ: 420.000 ÷ 35.000 = 12 tháng
