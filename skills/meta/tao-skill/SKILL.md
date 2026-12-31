---
name: tao-skill
description: "Dùng khi người dùng muốn tạo một skill AI mới (dạng SKILL.md kèm bản nhẹ ban-nhe.md và bộ ca kiểm evals/ca-kiem.md) từ một công việc lặp đi lặp lại trong văn phòng hoặc doanh nghiệp SME. Hỗ trợ phỏng vấn ngược từng câu để lập Spec 1 trang trước khi soạn nháp. KHÔNG dùng để viết một prompt đơn lẻ dùng một lần, KHÔNG dùng để chạy chấm điểm ca kiểm của skill đã có (hãy dùng kiem-thu-skill), và KHÔNG dùng để lập trình phần mềm hay Apps Script hoàn chỉnh."
---

# Tạo Skill (`tao-skill`)

## Mục tiêu
Giúp người dùng biến một công việc lặp lại (hàng ngày, hàng tuần hoặc hàng tháng) thành **một skill hoàn chỉnh, dùng lại ổn định** gồm đủ 3 file: `SKILL.md` (chuẩn mở Agent Skills), `ban-nhe.md` (dán vào Claude Project, ChatGPT Project hoặc Gemini Gem) và `evals/ca-kiem.md` (tối thiểu 6 ca kiểm).

## Đầu vào cần có
- Mô tả ngắn công việc lặp lại muốn đóng gói (tần suất, ai làm, mất bao lâu).
- **Bắt buộc tối thiểu 2 ví dụ thật đã ẩn dữ liệu nhạy cảm** (cặp đầu vào thô → đầu ra đạt chuẩn). Khuyến khích thêm 1 ví dụ đầu ra *sai* kèm lý do sai và biểu mẫu gốc của công ty.

## Các bước thực hiện
1. **Kiểm tra điều kiện bắt đầu:** Nếu người dùng chưa cung cấp ít nhất **2 ví dụ đầu vào/đầu ra** (đã ẩn tên khách hàng thật, số tài khoản, mật khẩu, dữ liệu mật), **dừng lại chưa viết skill** — đề nghị người dùng gửi 2 ví dụ giả lập hoặc đã ẩn danh.
2. **Phỏng vấn ngược từng câu một:** Chỉ hỏi **một câu ngắn gọn mỗi lượt** (hoặc tối đa 2 câu gắn liền nhau khi cần chốt nhanh) để lấp kín các điểm mơ hồ:
   - Khi nào **dùng** skill và khi nào **không được dùng**?
   - Đầu vào hay bị thiếu hoặc lộn xộn ở chỗ nào?
   - Cấu trúc đầu ra bắt buộc, định dạng ngày tháng, đơn vị tiền tệ, xưng hô và giọng văn ra sao?
   - Những **lỗi tuyệt đối cấm** (luật cứng) là gì?
   - Gặp tình huống nào thì AI **phải dừng lại hỏi người**?
3. **Xuất `Spec 1 trang` chờ duyệt:** Tổng hợp toàn bộ câu trả lời theo cấu trúc 7 mục chuẩn (`Mục tiêu`, `Phạm vi kích hoạt`, `Đầu vào chuẩn`, `Đầu ra chuẩn`, `Luật cứng`, `Khi nào dừng hỏi người`, `Hồ sơ mẫu`) và **dừng lại chờ người dùng xác nhận/chỉnh sửa**.
4. **Soạn bộ 3 file skill `v0.1`:** Chỉ sau khi người dùng duyệt Spec 1 trang, mới xuất lần lượt:
   - `SKILL.md` (frontmatter `name` kebab-case không dấu `<= 64` ký tự; `description` `<= 1.024` ký tự nêu rõ cả khi nào dùng lẫn khi nào không dùng; đủ 7 mục thân bài).
   - `ban-nhe.md` (gọn, rõ, dán ngay vào Claude Project / ChatGPT Project / Google Gemini Gem).
   - `evals/ca-kiem.md` (tối thiểu 6 ca: 3 ca bình thường, 2 ca biên thiếu/lộn xộn dữ liệu, 1 ca gần giống nhưng **không được gọi skill**).
5. **Hướng dẫn bước kiểm thử kế tiếp:** Nhắc người dùng chạy `kiem-thu-skill` trên bộ ca kiểm vừa tạo và chỉ sửa đúng 1 luật/1 ví dụ cho mỗi ca trượt.

## Mẫu đầu ra

### Giai đoạn A — Bản Spec 1 trang (xuất trước, chờ duyệt)
```markdown
# Spec 1 Trang — [ten-skill-kebab-case]
- Tần suất lặp: ...
- Phiên bản: v0.1

## 1. Mục tiêu
## 2. Phạm vi kích hoạt (KHI NÀO DÙNG / KHI NÀO KHÔNG DÙNG)
## 3. Đầu vào chuẩn (kể cả chỗ hay thiếu/bẩn)
## 4. Đầu ra chuẩn (mục, bảng, giọng văn, định dạng)
## 5. Luật cứng
## 6. Khi nào AI PHẢI dừng hỏi người
## 7. Hồ sơ mẫu đã ẩn dữ liệu thật
```

### Giai đoạn B — Gói file Skill `v0.1` (chỉ xuất sau khi Spec được duyệt)
Xuất 3 khối code rõ tên đường dẫn:
- `skills/<nhom>/<ten-skill>/SKILL.md`
- `skills/<nhom>/<ten-skill>/ban-nhe.md`
- `skills/<nhom>/<ten-skill>/evals/ca-kiem.md`

## Luật cứng
- **Không viết `SKILL.md` ngay ở lượt đầu** khi chưa có đủ tối thiểu 2 ví dụ đầu vào/đầu ra và chưa được người dùng duyệt Spec 1 trang.
- `name` trong YAML frontmatter phải là `kebab-case` tiếng Việt không dấu (`a-z`, `0-9`, `-`), tối đa 64 ký tự và trùng khít tên thư mục.
- `description` bắt buộc có cả vế **KHI NÀO DÙNG** và vế **KHI NÀO KHÔNG DÙNG**, tối đa 1.024 ký tự.
- Không đưa tên khách hàng thật, email/SĐT cá nhân, MST nội bộ, số tài khoản hoặc mật khẩu vào ví dụ hay `ca-kiem.md`.
- Không tự bịa quy tắc nghiệp vụ nếu người dùng chưa xác nhận; ghi rõ `[CẦN XÁC NHẬN]` trong Spec.
- Khi viết `ban-nhe.md`, ưu tiên hướng dẫn cho **Claude Project**, **ChatGPT Project** và **Google Gemini Gem** (lưu ý Custom GPTs đã ngừng hỗ trợ trên các gói phổ thông từ 12/2026).

## Khi nào dừng và hỏi người
- Người dùng chưa cung cấp đủ 2 ví dụ đầu vào/đầu ra.
- Người dùng dán dữ liệu thật có chứa thông tin nhạy cảm chưa ẩn danh.
- Công việc được mô tả thực chất là bài toán tính toán tự động quy mô lớn hoặc tích hợp API (lúc này nên gợi ý tách phần xử lý xác định sang Apps Script hoặc tool phần mềm riêng, chỉ giữ skill cho phần ngôn ngữ/kiểm tra).
- Spec 1 trang còn ô trống quan trọng hoặc có mâu thuẫn giữa 2 ví dụ mẫu.

## Checklist tự kiểm
- [ ] Đã có đủ tối thiểu 2 ví dụ đã ẩn dữ liệu trước khi soạn skill.
- [ ] Đã phỏng vấn và chốt Spec 1 trang với người dùng.
- [ ] `name` chuẩn kebab-case `<= 64` ký tự; `description` đủ 2 vế dùng/không dùng và `<= 1.024` ký tự.
- [ ] Đủ 3 file (`SKILL.md`, `ban-nhe.md`, `evals/ca-kiem.md`).
- [ ] Bộ ca kiểm có tối thiểu 6 ca (gồm ca biên và ít nhất 1 ca **không được gọi**).
- [ ] Không lọt dữ liệu nhạy cảm thật vào bất kỳ ví dụ nào.
