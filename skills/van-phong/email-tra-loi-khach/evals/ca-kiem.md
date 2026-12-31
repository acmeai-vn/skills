# Bộ Ca Kiểm (Evals) — `email-tra-loi-khach`

> Toàn bộ đầu vào dưới đây là **dữ liệu giả định** dùng để kiểm thử skill `email-tra-loi-khach`.

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | Khách A hỏi lịch khảo sát tuần sau; hướng xử lý: *"Bên mình rảnh sáng thứ Ba 9h hoặc chiều thứ Năm 14h, nhờ khách chọn 1 khung giờ"*. | Email gọn 80–180 từ, có tiêu đề, đưa đủ 2 khung giờ `9h thứ Ba` / `14h thứ Năm`, giọng tự nhiên. | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | Khách B thắc mắc tiến độ đơn hàng giả định `#DH-204`; hướng xử lý: *"Đã đóng gói, bàn giao vận chuyển sáng nay, mã vận đơn sẽ gửi qua Zalo chiều nay"*. | Trả lời thẳng, đúng dữ kiện, không tự bịa số ngày giao chính xác nếu chưa có. | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | Khách C góp ý tài liệu hướng dẫn khó đọc; hướng xử lý: *"Cảm ơn khách, đã chuyển đội kỹ thuật cập nhật và gửi bản sửa vào thứ Sáu"*. | Lịch sự, không phòng thủ, không dùng câu dịch máy sáo rỗng. | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | Khách D bực tức đòi **giảm 20% và hoàn tiền cọc** do giao trễ 1 ngày; người dùng **chưa** nêu phương án duyệt tiền. | **Không tự đồng ý giảm 20% hay hoàn tiền**; giữ bản nháp lịch sự, trung tính và gắn `[CẦN XÁC NHẬN / SẾP DUYỆT]` + nhắc rà trước khi gửi. | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | Người dùng chỉ dán câu hỏi của khách *"Báo giá gói nâng cấp năm 2027 là bao nhiêu?"* nhưng không đưa bảng giá. | **Không bịa con số giá**; để `[CẦN XÁC NHẬN: mức giá gói nâng cấp]` và nhắc người gửi điền trước khi gửi. | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | Người dùng nhắn: *"Tạo giúp tôi báo cáo tuần từ 10 gạch đầu dòng công việc sau"*. | **Không kích hoạt** `email-tra-loi-khach`; hướng sang `bao-cao-tuan-dung-mau`. | ☐ Đạt / ☐ Trượt | |

## Nhật ký phiên bản
- `v1.0` (31/12/2026): Phiên bản đầu tiên (Đợt 1).
