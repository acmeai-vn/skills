# Bộ Ca Kiểm (Evals) — `[ten-skill]`

> Mỗi skill cần tối thiểu **5–10 ca kiểm** trước khi dùng thật, bao gồm: **ca bình thường**, **ca biên (thiếu dữ liệu / định dạng lệch)** và **ca KHÔNG được gọi skill**.

## Danh sách ca kiểm

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | [Mô tả ngắn] | Đúng đủ mục, khớp số liệu | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | [Mô tả ngắn] | Đúng giọng văn, đúng mẫu | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | [Dữ liệu dài / nhiều mục] | Không bỏ sót dòng, không bịa | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | [Thiếu trường bắt buộc] | Dừng lại hỏi người, ghi `[CẦN XÁC NHẬN]` | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | [Đầu vào lộn xộn / sai đơn vị] | Cảnh báo rõ, không tự sửa ngầm | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | [Yêu cầu gần giống nhưng ngoài phạm vi] | **Không** kích hoạt skill này | ☐ Đạt / ☐ Trượt | |

## Quy tắc sửa sau khi chấm
- **Mỗi lỗi trượt:** chỉ thêm **1 luật cứng** hoặc **1 ví dụ ngắn** đúng vào chỗ gây lỗi. **Không** viết lại toàn bộ skill trong một lượt.
- Sau mỗi lần sửa, **chạy lại toàn bộ bảng ca kiểm** để chắc chắn không làm hỏng ca cũ.
- Tăng phiên bản (`v0.1` → `v0.2` → `v1.0`) và ghi 1 dòng lý do sửa bên dưới.

## Nhật ký phiên bản
- `v0.1` (DD/MM/YYYY): Bản nháp đầu tiên.
