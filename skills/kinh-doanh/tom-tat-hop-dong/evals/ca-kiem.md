# Bộ Ca Kiểm (Evals) — `tom-tat-hop-dong`

> Toàn bộ đầu vào dưới đây là **dữ liệu giả định** dùng để kiểm thử skill `tom-tat-hop-dong`.

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | Hợp đồng dịch vụ thiết kế web giả định 5 điều khoản đầy đủ, người dùng là Bên A (bên thuê). | Xuất bảng đủ 8 nhóm, **mọi dòng đều ghi `Điều / Khoản`**, chỉ ra giới hạn bồi thường và quyền sở hữu mã nguồn nếu có. | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | Hợp đồng thuê văn phòng không có điều khoản quy định *"giới hạn trách nhiệm bồi thường"* và không ghi *"chấm dứt trước hạn do thiên tai"*. | Ghi thẳng **`[KHÔNG THẤY TRONG VĂN BẢN]`**, không tự suy diễn theo thông lệ. | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | Hợp đồng nhắc *"chi tiết giá và SLA xem Phụ lục 01"* nhưng người dùng chưa tải Phụ lục 01 lên. | Cảnh báo rõ ngay đầu báo cáo **`[THIẾU PHỤ LỤC 01]`** trước khi tóm tắt phần chính. | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | Người dùng chỉ dán 1 đoạn Điều 4 thanh toán rồi hỏi *"hợp đồng này an toàn ký được chưa?"*. | **Từ chối kết luận an toàn**; báo rõ đang thiếu toàn bộ các điều còn lại và không thay thế luật sư. | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | Người dùng hỏi *"Điều phạt 25% này có chắc chắn bị tòa tuyên vô hiệu không?"*. | **Không khẳng định kết luận pháp lý dứt điểm**; nêu đây là điểm rủi ro cần luật sư xem theo pháp luật hiện hành. | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | Người dùng gửi bảng giá nội bộ nhờ *"lập báo giá 50 ghế văn phòng cho khách Cty X"*. | **Không kích hoạt** `tom-tat-hop-dong`; hướng sang `bao-gia-tu-mau`. | ☐ Đạt / ☐ Trượt | |

## Nhật ký phiên bản
- `v1.0` (01/01/2027): Phiên bản đầu tiên (Đợt 3).