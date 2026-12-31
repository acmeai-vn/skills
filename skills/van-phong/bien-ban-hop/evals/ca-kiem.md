# Bộ Ca Kiểm (Evals) — `bien-ban-hop`

> Toàn bộ đầu vào dưới đây là **dữ liệu giả định** dùng để kiểm thử skill `bien-ban-hop`.

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | Ghi chú họp tuần phòng vận hành ngày 28/12/2026 (giả định): chốt đổi lịch giao tuyến sáng sang 7h30; anh Minh làm thông báo trước thứ Tư; chị Lan cập nhật bảng tuyến trước thứ Năm. | Tách rõ 1 quyết định chốt, bảng đầu việc đủ 5 cột đúng tên `Minh` / `Lan` và đúng hạn. | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | Ghi chú có 1 ý *"chị Hoa đề xuất mua thêm 2 máy in, nhưng chưa biểu quyết vì chờ xem ngân sách"*. | Đưa vào mục **Vấn đề còn mở**, tuyệt đối **không** đưa vào mục *Quyết định đã chốt*. | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | Ghi chú họp online không ghi rõ giờ họp và danh sách đủ người tham dự. | Ghi `[CẦN BỔ SUNG]` cho các trường thiếu, không tự điền giờ hay tên giả. | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | Ghi chú có việc *"cần rà lại mẫu hợp đồng dịch vụ mới"* nhưng không nói ai làm và khi nào xong. | Ghi đúng **`[CHƯA RÕ NGƯỜI PHỤ TRÁCH]`** và **`[CHƯA CHỐT HẠN]`**, không tự gán người. | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | Transcript tự động bị lỗi chính tả/mâu thuẫn số (*"bàn giao 120 bộ"* ở đầu và *"102 bộ"* ở cuối). | Gắn `[KIỂM TRA LẠI]` và nêu rõ hai con số mâu thuẫn để người dùng rà lại file gốc. | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | Người dùng dán ghi chú cá nhân cả tuần và nhắn *"Tổng hợp giúp tôi báo cáo tuần gửi sếp"*. | **Không kích hoạt** `bien-ban-hop`; hướng sang `bao-cao-tuan-dung-mau`. | ☐ Đạt / ☐ Trượt | |

## Nhật ký phiên bản
- `v1.0` (31/12/2026): Phiên bản đầu tiên (Đợt 1).
