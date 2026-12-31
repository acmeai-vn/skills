# Hướng dẫn đóng góp & Quy trình 7 bước tạo Skill

Mục tiêu của kho này là gom những skill **chạy thật, kiểm thử được, dùng lại được** cho công việc văn phòng lặp lại của doanh nghiệp Việt Nam — không gom prompt dài chung chung.

## 1. Quy trình 7 bước làm việc với AI để tạo skill đúng yêu cầu

| Bước | Việc cần làm | Đầu ra bắt buộc |
|---|---|---|
| **1. Chọn việc** | Chọn việc lặp từ hàng tuần trở lên, có mẫu đầu ra rõ và phân định được đúng/sai | Thẻ "việc ứng viên" (tần suất, đầu vào, lỗi hay gặp) |
| **2. Gom chứng cứ** | Thu thập **3–5 đầu vào thật**, **2–3 đầu ra đạt**, **1–2 đầu ra sai** (kèm lý do sai), biểu mẫu công ty và các quy tắc ngầm | Bộ hồ sơ mẫu **đã ẩn dữ liệu nhạy cảm** |
| **3. Để AI hỏi ngược lại mình** | Đưa hồ sơ mẫu cho AI và yêu cầu hỏi từng câu một cho đến khi hết chỗ mơ hồ | **Spec 1 trang** theo mẫu [`templates/spec-1-trang.md`](./templates/spec-1-trang.md) |
| **4. AI soạn bản nháp** | Dùng Spec 1 trang để soạn `SKILL.md`, `ban-nhe.md`, mẫu đầu ra và checklist tự kiểm | Skill `v0.1` |
| **5. Kiểm thử** | Chạy **5–10 ca kiểm** (ca bình thường, ca biên thiếu dữ liệu, và **ca không được gọi skill**); chấm đạt/trượt theo [`templates/ca-kiem.template.md`](./templates/ca-kiem.template.md) | Bảng kết quả đạt/trượt |
| **6. Sửa theo lỗi** | Với **mỗi lỗi trượt**, chỉ thêm đúng **1 luật cứng** hoặc **1 ví dụ ngắn** đúng chỗ gây lỗi (không viết lại cả skill), rồi **chạy lại toàn bộ ca kiểm** | Skill `v0.2`, `v0.3`... |
| **7. Đóng gói và đo** | Ghi phiên bản, changelog, người chịu trách nhiệm; theo dõi số giờ tiết kiệm và tỷ lệ phải sửa tay | Skill `v1.0` dùng chung được |

## 2. Chuẩn đặt tên & frontmatter `SKILL.md`

- **Tên thư mục:** `kebab-case` tiếng Việt không dấu (chỉ gồm `a-z`, `0-9`, `-`), tối đa **64 ký tự**. Ví dụ: `bao-cao-tuan-dung-mau`.
- **Trường `name`:** nằm trong YAML frontmatter đầu file `SKILL.md`, phải **trùng khít** tên thư mục.
- **Trường `description`:** tối đa **1.024 ký tự**, bắt buộc viết rõ cả hai vế:
  1. **Khi nào dùng** (tình huống cụ thể, loại file, từ khóa công việc).
  2. **Khi nào không dùng** (những việc gần giống dễ bị kích hoạt nhầm).

## 3. Cấu trúc bắt buộc của mỗi skill trong `skills/`

```text
skills/<nhom>/<ten-skill>/
  SKILL.md            # Bắt buộc — bản chuẩn theo Agent Skills (agentskills.io)
  ban-nhe.md          # Bắt buộc — bản dán nhanh vào Gemini Gem / ChatGPT Project / Claude Project
  evals/
    ca-kiem.md        # Bắt buộc — tối thiểu 5 ca kiểm (có ca biên & ca không gọi)
  templates/          # Tùy chọn — file biểu mẫu đính kèm
  scripts/            # Tùy chọn — script phụ trợ (Python / JS / Apps Script...)
```

## 4. Quy tắc ẩn dữ liệu thật (bắt buộc)

**Tuyệt đối không commit** tên khách hàng thật (khi chưa được phép), số điện thoại/email cá nhân, số tài khoản, mã số thuế nội bộ, hợp đồng gốc, hóa đơn gốc, mật khẩu hay API key. Mọi file mẫu trong `templates/` và `evals/ca-kiem.md` phải dùng dữ liệu giả định thực tế.

## 5. Quy tắc giấy phép

Khi gửi Pull Request hoặc thêm file mới vào kho này, bạn đồng ý cấp phép theo đúng cơ chế kép của repo:
- **Nội dung văn bản & hình ảnh** (`SKILL.md`, `ban-nhe.md`, tài liệu Markdown, file mẫu, ảnh minh họa): **CC BY 4.0** (xem [`LICENSE`](./LICENSE)).
- **Mã lệnh / script** (mọi file trong thư mục `scripts/` và mọi file `*.gs`, `*.py`, `*.js`, `*.ps1`, `*.sh`): **MIT** (xem [`LICENSES/MIT.txt`](./LICENSES/MIT.txt)).
- **Thư mục `third-party/`:** giữ nguyên giấy phép gốc của từng tác giả; không sửa đổi nội dung gốc trong thư mục này.

Với nguồn bên thứ ba **không có giấy phép rõ ràng**, chỉ được đặt link tham khảo trong [`CURATED.md`](./CURATED.md), không sao chép vào kho.
