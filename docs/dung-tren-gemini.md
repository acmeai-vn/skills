# Dùng Skill trên Google Gemini (Gems)

> Cập nhật 12/2026 — giao diện và giới hạn file đính kèm có thể thay đổi theo gói tài khoản Google cá nhân hoặc Workspace.

Hiện tại, cách ổn định và trực quan nhất để sử dụng skill trên **Google Gemini** (web `gemini.google.com`) là tạo một **Gem** từ file **Bản nhẹ (`ban-nhe.md`)** kèm tài liệu mẫu.

## Các bước cài đặt

1. Mở [gemini.google.com](https://gemini.google.com), ở thanh bên trái chọn **Gems** (hoặc *Explore Gems*) → bấm **New Gem**.
2. **Đặt tên Gem:** ngắn gọn theo đúng công việc (ví dụ: *Trợ lý báo cáo tuần*, *Kiểm tra hóa đơn VAT*).
3. **Dán hướng dẫn:** mở file `ban-nhe.md` của skill, sao chép toàn bộ mục **Chỉ dẫn hệ thống** dán vào ô **Instructions**. (Nếu muốn tùy biến thêm, bạn có thể bấm nút viết lại hướng dẫn nhưng nhớ kiểm tra kỹ để không mất các **luật cứng**.)
4. **Đính kèm biểu mẫu (Knowledge):** ở mục **Knowledge → Add files**, tải lên tối đa khoảng **10 file** mẫu (mỗi file tối đa 100 MB, hỗ trợ `.txt`, `.doc`, `.docx`, `.pdf`, `.xlsx`, `.csv`, `.tsv`, **Google Docs**, **Google Sheets**).
   - **Mẹo hay:** nếu liên kết file **Google Docs** hoặc **Google Sheets** từ Google Drive (cần bật kết nối Workspace/Extensions), Gem sẽ tự nhận bản cập nhật mới nhất của file mẫu mà không cần tải lại thủ công.
5. **Chạy thử trước khi lưu:** dùng cửa sổ **Preview** bên phải để thử 2–3 ca kiểm từ `evals/ca-kiem.md`, rồi bấm **Save**.

## Mẹo dùng hiệu quả
- Với file `.pdf` hoặc `.docx` tải trực tiếp từ máy tính, mỗi khi đổi biểu mẫu công ty bạn phải tự xóa file cũ và tải bản mới lên.
- Đừng nhét nhiều công việc khác hẳn nhau vào cùng 1 Gem — hãy tách mỗi việc lặp lại thành 1 Gem riêng để AI làm ổn định hơn.

## Lưu ý bảo mật
- Chỉ đính kèm biểu mẫu rỗng hoặc file đã ẩn thông tin khách hàng / số liệu nhạy cảm.
