# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm. ⏹ là luật ngừng.

## Luật 1 · L1 ⏹
- NẾU: L1 < 0,980
- TRONG: 2 đợt đăng ký liên tiếp đã qua W6
- VÀ: mỗi đợt ≥ 500 người
- THÌ: dừng toàn bộ quảng cáo kéo người mới trong 3 tuần, gọi cho 20 người đã ngừng ghi và sửa lỗi họ nhắc nhiều nhất
- KHÔNG THÌ: không tăng ngân sách quảng cáo để bù người rơi

## Luật 2 · O2 ⏹
- NẾU: O2 > 36.000đ
- TRONG: 1 tháng (chốt sổ cuối tháng)
- VÀ: ≥ 500 người trả tiền
- THÌ: cắt hạn mức gói miễn phí từ 3 xuống 2 cuộc họp mỗi tháng: áp từ thứ Hai cho người đăng ký mới, từ kỳ tháng sau cho người cũ sau khi báo trong app
- KHÔNG THÌ: không chạy quảng cáo kéo người dùng miễn phí và không tăng giá gói 99.000đ

## Luật 3 · L3 ⏹
- NẾU: L3 > 0,65
- TRONG: 1 tháng
- VÀ: nhóm 10% có ≥ 50 người
- THÌ: dừng cho ghi không giới hạn: đặt trần lượng ghi của gói 99.000đ ở mức tương đương 64.000đ chi phí AI mỗi tháng và mở gói riêng cho người dùng vượt trần
- KHÔNG THÌ: không tăng giá cho tất cả người trả tiền

## Luật 4 · O1
- NẾU: O1 < 5%
- TRONG: 4 tuần liên tiếp
- VÀ: ≥ 1.000 người dùng thử
- THÌ: chuyển lời mời nâng cấp tới ngay sau biên bản thứ 2 và gọi cho 10 người dùng thử không trả tiền
- KHÔNG THÌ: không giảm giá và không tặng tháng miễn phí

## Luật 5 · L2
- NẾU: L2 thấp hơn mốc 2 chu kỳ đầu từ 5 điểm phần trăm trở lên
- TRONG: 2 đợt tuần liên tiếp
- VÀ: mỗi đợt ≥ 500 người
- THÌ: cắt các màn hỏi trước lần ghi đầu và thêm nút ghi thử 1 phút
- KHÔNG THÌ: không tặng thêm lượt miễn phí để kéo số kích hoạt

## Guardrail

- Khi đẩy O1 lên hoặc siết gói miễn phí theo luật 2: L2 của đợt mới không được giảm quá 3 điểm phần trăm, và L1 không được giảm quá 0,005, đều so với đợt cùng nguồn ngay trước thay đổi. Vượt một trong hai thì thay đổi đó không tính là thắng và mình gỡ.
