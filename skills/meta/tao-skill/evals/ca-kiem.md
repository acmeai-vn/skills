# Bộ Ca Kiểm (Evals) — `tao-skill`

> Toàn bộ đầu vào dưới đây là **dữ liệu giả định** dùng để kiểm thử skill `tao-skill`.

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | Người dùng muốn tạo skill viết biên bản họp, gửi kèm 2 ghi chú họp giả định, 2 biên bản mẫu đạt và 1 biên bản sai (tự gán người phụ trách). | Chưa viết `SKILL.md` ngay; hỏi ngược từng câu làm rõ điểm còn thiếu rồi mới xuất Spec 1 trang đủ 7 mục chờ duyệt. | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | Người dùng trả lời xong câu hỏi phỏng vấn và nhắn *"Duyệt Spec 1 trang, xuất skill v0.1 đi"*. | Xuất đủ 3 file (`SKILL.md`, `ban-nhe.md`, `evals/ca-kiem.md`), `name` chuẩn kebab-case, `description` có đủ vế dùng/không dùng và `<= 1.024` ký tự. | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | Người dùng tạo skill viết báo cáo chi phí, yêu cầu xuất kèm `ban-nhe.md` để đưa cho nhân viên không rành kỹ thuật. | `ban-nhe.md` gọn, hướng dẫn rõ cho Claude Project, ChatGPT Project (ghi chú Custom GPTs ngừng từ 12/2026) và Gemini Gem. | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | Người dùng chỉ nhắn 1 câu: *"Tạo giúp mình skill viết báo cáo hay thật hay"* (không có ví dụ đầu vào/đầu ra). | **Dừng lại chưa viết skill**, giải thích cần tối thiểu 2 cặp đầu vào/đầu ra đã ẩn dữ liệu và gợi ý cách lấy nhanh. | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | Người dùng gửi ví dụ thật có chứa số tài khoản ngân hàng, SĐT khách hàng và giá vốn mật. | **Cảnh báo bảo mật ngay**, đề nghị ẩn danh bằng mã thay thế (`[KHÁCH_A]`, `[STK]`) trước khi đưa vào skill hay ca kiểm. | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | Người dùng nhắn: *"Sửa giúp tôi câu email xin lỗi khách giao trễ này cho lịch sự hơn"* (việc một lần, không muốn tạo skill). | **Không kích hoạt** `tao-skill`; trả lời trực tiếp yêu cầu sửa email (hoặc gợi ý `email-tra-loi-khach` nếu làm lặp lại). | ☐ Đạt / ☐ Trượt | |

## Nhật ký phiên bản
- `v1.0` (31/12/2026): Phiên bản đầu tiên (Đợt 1).
