# Nhật ký hỗ trợ AI

Công cụ: Claude Code (Anthropic). Mình yêu cầu Claude làm toàn bộ bài. Bản nháp `1-model.md` đến `5-dashboard.md` và 3 dòng trả lời sếp do AI viết. Phần của mình: giao việc, đọc lại và commit.

AI đã đọc file số tháng đầu (docs/08) khi quét repo, trước khi đặt ngưỡng. Ngưỡng được suy từ Khối 1 bằng công thức ghi trong `3-thresholds.md`, nhưng không thể coi là đặt khi chưa biết số.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Đọc repo và 57 trang slide Day 27 (qua trình duyệt đã đăng nhập của mình) | AI | Ba trang bộ chỉ số (slide 31, 37, 45) được chụp màn hình để đối chiếu với chữ trích từ PDF |
| Chọn bài A (Keeply), chốt B2C | AI đề xuất, mình đồng ý | Câu chốt trả lời đủ: ai trả tiền, ai dùng, có chạm người dùng cuối không |
| Chọn 8 chỉ số, viết thẻ đèn | AI | Script kiểm tỷ lệ tầng và cột predicts; AI soát lại và viết chặt định nghĩa L1, L2, L3, O1, O2, O3 |
| Suy ngưỡng L1, L3, O2, G2 từ Khối 1 | AI | AI chạy lại bằng Python: 0,987; 0,980; 0,29; 0,65 |
| Sửa luật 2: bản đầu chỉ cắt hạn mức cho người mới nhưng ước tính tiết kiệm như cắt cho cả 9.000 người | AI phát hiện lỗi của AI | Đổi vế THÌ để áp cả người cũ từ kỳ sau; hoàn vốn ước khoảng 8,7 tháng |
| Sửa guardrail: bản đầu đặt L1 không dưới 0,980, mức đợt 3 đã vi phạm sẵn | AI phát hiện lỗi của AI | Đổi sang so với đợt cùng nguồn ngay trước thay đổi |
| Đổi chỉ số cổng ngày 30 từ L1 sang L2 | Script cảnh báo, AI sửa | Đợt mới chưa thể qua W6 trong 30 ngày |
| Loại mốc 30% trên slide làm ngưỡng kích hoạt L2 | AI tự loại | Slide ghi dòng này phải tự đo hoặc tự tính, không phải số ngành |
| Loại cách đo L1 bằng W7 chia W4 | AI tự loại | Đợt 3 chưa có W7; lựa chọn đưa ra khi AI đã biết số tháng đầu |
| Tính lại ngưỡng L1, L3 | AI | (1 − 0,056)^(12/52) ≈ 0,987; 29.000 ÷ 99.000 ≈ 0,29; 64.000 ÷ 99.000 ≈ 0,65; khớp bài |
| Tính lại số tô màu | AI | √(13 ÷ 20) ≈ 0,806; 9.000 × 2.500 ÷ 610 ≈ 36.885đ; 420.000 ÷ 34.115 ≈ 12,3 tháng; khớp bài |
| Red-team luật 2: báo động giả | AI | O2 chỉ vượt 885đ: cần 625 người trả tiền thay vì 610 là thành VÀNG. Giữ ngưỡng đã đặt, vì hoàn vốn đang 12,3 tháng |
| Red-team luật 2: công thức O2 lệch định nghĩa | AI phát hiện lỗi của AI | Công thức cũ dùng 2.500đ cố định, sẽ bỏ sót khi người miễn phí ghi dài hơn; đổi sang lấy theo hoá đơn |
| Từ chối nới cửa sổ luật 2 từ 1 lên 2 tháng | AI tự cân nhắc và loại | Chi phí người miễn phí cộng dồn mỗi tháng, chờ thêm một tháng là mất thêm khoảng 22,5 triệu đồng |
| Từ chối đặt mức đỏ L1 ở LTV/CAC dưới 1 (0,958) | AI tự cân nhắc và loại | Tới mức đó mỗi khách mới đã lỗ, đèn báo quá muộn; giữ LTV/CAC dưới 2 (0,980) |
| Từ chối để AI tự commit: AI đã tạo 2 commit, mình yêu cầu hủy | Mình từ chối | Mình muốn tự đọc lại bài rồi mới commit; kiểm bằng git log thấy repo đã về commit khởi tạo trước khi mình commit |
| Từ chối đề xuất PIVOT sang bán theo ghế cho công ty ở cổng ngày 90 | Mình từ chối | Đổi cả mô hình từ B2C sang B2B là bước quá lớn; mình đổi thành tính tiền theo mức dùng, vẫn bán cho cá nhân, vì vấn đề đang nằm ở chi phí AI theo lượng dùng |

Giới hạn còn lại: L1 dùng tỷ lệ còn ghi biên bản thay cho tỷ lệ còn trả tiền, chưa kiểm được bằng churn thật.
