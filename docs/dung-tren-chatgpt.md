# Dùng Skill trên ChatGPT

> Cập nhật 12/2026 — giao diện và quyền dùng Skills/Plugins có thể thay đổi theo gói tài khoản. Lưu ý: OpenAI đã **ngừng hỗ trợ Custom GPTs** trên các gói phổ thông từ tháng **12/2026** (một số gói Enterprise/FedRAMP được gia hạn đến 02/2027) và chuyển hướng sang **Skills / Plugins** kết hợp **Projects**.

## Cách 1 — Tải Skill chuẩn (`SKILL.md` / `.zip`) *(Trên các gói có mục Skills / Plugins)*

1. Mở thanh bên trái, vào mục **Skills** (hoặc **Plugins → Skills**, tùy giao diện gói Business, Enterprise, Education hoặc gói cá nhân được mở tính năng).
2. Chọn **Upload** (tải lên trực tiếp file `SKILL.md` hoặc thư mục skill đã nén `.zip`), hoặc dùng trình soạn thảo **Create with Editor** để dán nội dung.
3. Khi bạn mở một đoạn chat phù hợp, ChatGPT đọc phần `name` và `description` ở đầu file `SKILL.md` rồi tự nạp toàn bộ hướng dẫn khi khớp yêu cầu.

## Cách 2 — Dùng Bản nhẹ trong ChatGPT Projects *(Chắc chắn chạy được và dễ quản lý)*

Nếu tài khoản của bạn chưa có nút tải Skills trực tiếp (hoặc muốn gom gọn theo từng đầu việc):

1. Tạo một **Project** mới trong ChatGPT (ví dụ: *Biên bản họp & Báo cáo tuần*).
2. Mở file `ban-nhe.md` của skill, sao chép phần **Chỉ dẫn hệ thống** dán vào mục **Instructions** của Project.
3. Tải file biểu mẫu (nếu có trong `templates/`) vào mục **Files** của Project.
4. Nếu bạn vẫn còn **Custom GPT** cũ thuộc nhóm Enterprise được gia hạn, OpenAI có công cụ chuyển đổi sang **Plugin/Skill** — hãy xuất riêng phần Instructions và file mẫu để không mất dữ liệu (lưu ý: các Custom Actions gọi API cũ không tự chuyển được).

## Cách phân biệt nhanh Projects vs Skills
- **Projects:** dành cho một không gian làm việc liên tục có nhiều file tài liệu và chuỗi chat xoay quanh cùng một dự án/mục tiêu.
- **Skills (`SKILL.md`):** dành cho quy trình lặp lại (tái sử dụng ở nhiều cuộc chat khác nhau).

## Lưu ý bảo mật
- Ẩn thông tin mật trước khi dán vào chat hoặc tải lên.
- Luôn chạy thử 2–3 ca kiểm trong `evals/ca-kiem.md` trước khi áp dụng cho báo cáo chính thức.
