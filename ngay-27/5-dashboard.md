# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). Mình tô màu theo ngưỡng đã đặt ở `3-thresholds.md`, bằng số Khối 2 (riêng L3 dùng số Khối 1 vì Khối 2 không có số nhóm dùng nặng).

- Sản phẩm: Keeply (app AI ghi biên bản họp cho cá nhân)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Giữ lại mỗi tuần sau tuần 4 · hiện 0,806 (đợt 3) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ lại mỗi tuần sau tuần 4 | Đợt 3 (sau quảng cáo lớn): √(13/20) ≈ 0,806; đợt 1: 0,986; đợt 2: 0,985 | ≥0,987 / 0,980-0,987 / <0,980 | TỰ TÍNH | G1, G2 | ĐỎ |
| BÁO SỚM | L2 | Kích hoạt ngày đầu | 4.080/12.000 = 34% | chưa có mốc | TỰ ĐO | L1, O1 | XÁM |
| BÁO SỚM | L3 | Chi phí AI nhóm nặng / doanh thu | 85.000/99.000 ≈ 0,86 (Khối 1) | ≤0,29 / 0,29-0,65 / >0,65 | TỰ TÍNH | G2 | ĐỎ |
| VẬN HÀNH | O1 | Dùng thử sang trả tiền | 5,1% | >8,5% / 5-8,5% / <5% | NGÀNH | G2 | VÀNG |
| VẬN HÀNH | O2 | Chi phí AI người miễn phí / người trả tiền | 9.000×2.500/610 ≈ 36.885đ | ≤1.000đ / 1.000-36.000đ / >36.000đ | TỰ TÍNH | G2 | ĐỎ |
| VẬN HÀNH | O3 | Người trả tiền còn dùng trong tuần | chưa đo | chưa có mốc | TỰ ĐO | G1 | XÁM |
| KẾT QUẢ | G1 | Còn trả tiền sau 12 tháng | chưa đo | >30% / 21-30% / <21% | NGÀNH | | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC | 420.000/(99.000-28.000-36.885) ≈ 12,3 tháng | ≤6 / 6-12 / >12 tháng | TỰ TÍNH | | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 0,980 TRONG 2 đợt đăng ký liên tiếp đã qua W6 VÀ mỗi đợt ≥ 500 người THÌ dừng toàn bộ quảng cáo kéo người mới trong 3 tuần, gọi cho 20 người đã ngừng ghi và sửa lỗi họ nhắc nhiều nhất KHÔNG THÌ không tăng ngân sách quảng cáo để bù người rơi.
2. ⏹ NẾU O2 > 36.000đ TRONG 1 tháng (chốt sổ cuối tháng) VÀ ≥ 500 người trả tiền THÌ cắt hạn mức gói miễn phí từ 3 xuống 2 cuộc họp mỗi tháng: áp từ thứ Hai cho người đăng ký mới, từ kỳ tháng sau cho người cũ sau khi báo trong app KHÔNG THÌ không chạy quảng cáo kéo người dùng miễn phí và không tăng giá gói 99.000đ.
3. ⏹ NẾU L3 > 0,65 TRONG 1 tháng VÀ nhóm 10% có ≥ 50 người THÌ dừng cho ghi không giới hạn: đặt trần lượng ghi của gói 99.000đ ở mức tương đương 64.000đ chi phí AI mỗi tháng và mở gói riêng cho người dùng vượt trần KHÔNG THÌ không tăng giá cho tất cả người trả tiền.
4. NẾU O1 < 5% TRONG 4 tuần liên tiếp VÀ ≥ 1.000 người dùng thử THÌ chuyển lời mời nâng cấp tới ngay sau biên bản thứ 2 và gọi cho 10 người dùng thử không trả tiền KHÔNG THÌ không giảm giá và không tặng tháng miễn phí.
5. NẾU L2 thấp hơn mốc 2 chu kỳ đầu từ 5 điểm phần trăm trở lên TRONG 2 đợt tuần liên tiếp VÀ mỗi đợt ≥ 500 người THÌ cắt các màn hỏi trước lần ghi đầu và thêm nút ghi thử 1 phút KHÔNG THÌ không tặng thêm lượt miễn phí để kéo số kích hoạt.

- GUARDRAIL: Khi đẩy O1 lên hoặc siết gói miễn phí theo luật 2: L2 của đợt mới không được giảm quá 3 điểm phần trăm, và L1 không được giảm quá 0,005, đều so với đợt cùng nguồn ngay trước thay đổi. Vượt một trong hai thì thay đổi đó không tính là thắng và mình gỡ.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2, vì O2 = 36.885đ > 36.000đ trong tháng đã chốt, với 610 người trả tiền (≥ 500). Luật 3 cũng đủ điều kiện (0,86 > 0,65) nhưng chỉ tiết kiệm khoảng 2.100đ mỗi người trả tiền, còn luật 2 khoảng 12.300đ khi cả người cũ đã sang hạn mức mới (giả định chi phí tỷ lệ với số cuộc họp). Chạy cả hai, mình ước hoàn vốn còn khoảng 8,7 tháng: hết đỏ nhưng chưa đạt 6. Luật 1 chưa chạy dù L1 đỏ vì mới có một đợt dưới 0,980.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 kích hoạt ngày đầu, tách theo nguồn quảng cáo và tự đến | Có mốc L2 từ ≥ 2 đợt, mỗi nguồn ≥ 500 người (13/01/2027) | Báo cáo kích hoạt theo đợt, có cột nguồn | FIX: gắn mã nguồn vào sự kiện đăng ký, đo lại trong 2 tuần |
| Ngày 60 | L1 của đợt mới nhất đã qua W6 | ≥ 0,980 (12/02/2027) | Báo cáo đường giữ chân theo đợt | FIX: sửa luồng kích hoạt thêm 30 ngày, chỉ một lần |
| Ngày 90 | G2 thời gian hoàn vốn CAC | ≤ 12 tháng (14/03/2027) | Sổ chi phí AI và doanh thu tháng | PIVOT: đổi sang tính tiền theo mức dùng, vẫn bán cho cá nhân |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 L1 của 2 đợt mới nhất vẫn dưới 0,980 và hoàn vốn CAC vẫn trên 12 tháng thì dừng chi quảng cáo và dừng phát triển Keeply bản cá nhân.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Kích hoạt ngày đầu (đã có số 34%, chưa có mốc) | Đo thêm 2 chu kỳ tuần để đặt mốc | 29/12/2026 |
| O3 · Người trả tiền còn dùng trong tuần | Ghép sự kiện ghi biên bản với danh sách gói đang hiệu lực | 29/12/2026 |
| G1 · Còn trả tiền sau 12 tháng | Một đợt trả tiền đủ 12 tháng, lấy từ cổng thanh toán | 14/12/2027 |
