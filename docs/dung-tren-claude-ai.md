# Dùng Skill trên Claude.ai

> Cập nhật 12/2026 — giao diện và quyền bật tính năng có thể thay đổi theo gói tài khoản (Free, Pro, Max, Team, Enterprise).

## Cách 1 — Tải Skill chuẩn (`SKILL.md` dạng `.zip`) *(Khuyên dùng nếu có gói hỗ trợ)*

Claude.ai hỗ trợ chuẩn **Agent Skills** trên các gói **Pro, Max, Team, Enterprise** (với Enterprise, quản trị viên tổ chức cần bật quyền sử dụng Skill).

1. **Bật quyền chạy mã & tạo file:** Vào **Settings → Capabilities**, bật **Code execution and file creation** (hoặc *Create and edit files*).
2. **Đóng gói đúng cấu trúc ZIP:** Nén **chính thư mục** chứa file `SKILL.md` (ví dụ `bao-cao-tuan-dung-mau/` → `bao-cao-tuan-dung-mau.zip`), **không** nén rời file lẻ và không bọc thêm thư mục thừa bên ngoài.
3. **Tải skill lên:** Mở mục **Customize → Skills** (một số giao diện nằm trong **Plugins**), bấm nút **`+` / Create skill → Upload a skill**, chọn file `.zip` rồi bật công tắc sử dụng.
4. **Kiểm tra nhanh:** Bắt đầu một đoạn chat mới và gửi 1 yêu cầu mẫu đúng tình huống — Claude sẽ chỉ tải nội dung đầy đủ của skill khi mô tả (`description`) khớp với yêu cầu.

## Cách 2 — Dùng Bản nhẹ trong Claude Project *(Chạy được trên mọi giao diện có Project)*

Nếu bạn không muốn nén ZIP hoặc không bật Code Execution:

1. Tạo một **Project** mới trên Claude.ai đặt tên theo đúng công việc (ví dụ: *Báo cáo tuần phòng Kinh doanh*).
2. Mở file `ban-nhe.md` của skill, sao chép phần **Chỉ dẫn hệ thống** dán vào mục **Project Instructions**.
3. Tải các file mẫu (trong thư mục `templates/`, nếu có) vào mục **Project Knowledge**.
4. Chạy thử 2–3 ca kiểm trong `evals/ca-kiem.md` trước khi đưa dữ liệu công việc thật vào.

## Lưu ý bảo mật
- Luôn ẩn tên khách hàng nhạy cảm, mật khẩu, số tài khoản hoặc điều khoản mật trước khi tải lên.
- Đọc kỹ mọi file bên trong `scripts/` trước khi cài skill từ bên thứ ba (xem thêm [`../CURATED.md`](../CURATED.md)).
