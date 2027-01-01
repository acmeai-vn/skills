![ACME AI — Kho Skill tiếng Việt cho AI](assets/banner.png)

# Kho Skill cho AI (`acmeai-vn/skills`)

Kho skill tiếng Việt giúp AI (**Claude**, **ChatGPT**, **Gemini**) xử lý việc văn phòng lặp lại đúng mẫu, đúng yêu cầu.

## Skill là gì? (2 dạng dùng được ngay)

Mỗi skill trong kho được đóng gói theo hai dạng để ai cũng áp dụng được:

1. **Skill chuẩn (`SKILL.md`):** một thư mục theo chuẩn mở [Agent Skills](https://agentskills.io), gồm phần đầu YAML (`name`, `description` để AI tự biết khi nào gọi skill) và hướng dẫn từng bước, có thể kèm `templates/`, `evals/`, `scripts/`.
2. **Bản nhẹ (`ban-nhe.md`):** cùng quy trình và luật cứng đó, trình bày gọn để **dán thẳng** vào **Gemini Gem**, **ChatGPT Project** hoặc **Claude Project** (dành cho người dùng văn phòng không muốn nén ZIP hoặc không dùng công cụ lập trình).

## Dùng nhanh theo nền tảng

- **Tải nhanh bản `.zip` sẵn cài (Claude.ai / ChatGPT):** [GitHub Releases mới nhất (`v0.3.0`)](https://github.com/acmeai-vn/skills/releases/latest)
- [Hướng dẫn dùng trên Claude.ai](docs/dung-tren-claude-ai.md)
- [Hướng dẫn dùng trên ChatGPT](docs/dung-tren-chatgpt.md)
- [Hướng dẫn dùng trên Google Gemini (Gems)](docs/dung-tren-gemini.md)

## Danh mục skill

### 1. Skill tiếng Việt do ACME AI xây dựng (11 skill Đợt 1–3 đã sẵn sàng)

| Skill | Nhóm | Công dụng | Trạng thái |
|---|---|---|---|
| [`tao-skill`](skills/meta/tao-skill/) | `meta/` | Phỏng vấn theo kiểu Spec 1 trang và xuất `SKILL.md` + `ban-nhe.md` + `ca-kiem.md` tiếng Việt | **Sẵn sàng** |
| [`kiem-thu-skill`](skills/meta/kiem-thu-skill/) | `meta/` | Chạy và chấm bộ 6+ ca kiểm (bình thường, ca biên, ca không gọi) và đề xuất bản vá tối thiểu | **Sẵn sàng** |
| [`bao-cao-tuan-dung-mau`](skills/van-phong/bao-cao-tuan-dung-mau/) | `van-phong/` | Gom ghi chú rải rác thành báo cáo tuần đúng 5 mục chuẩn công ty | **Sẵn sàng** |
| [`bien-ban-hop`](skills/van-phong/bien-ban-hop/) | `van-phong/` | Chuyển ghi chép họp thành biên bản có quyết định, bảng đầu việc, người phụ trách và hạn chót | **Sẵn sàng** |
| [`email-tra-loi-khach`](skills/van-phong/email-tra-loi-khach/) | `van-phong/` | Soạn email phản hồi khách đúng Style Card, không tự cam kết vượt thẩm quyền | **Sẵn sàng** |
| [`doi-soat-bang-tinh`](skills/bang-tinh/doi-soat-bang-tinh/) | `bang-tinh/` | Đối soát 2 bảng Excel/Sheets bằng công thức + checksum, gắn 4 nhãn lệch chuẩn, cấm cộng nhẩm | **Sẵn sàng** |
| [`bao-cao-dinh-ky-sheets`](skills/bang-tinh/bao-cao-dinh-ky-sheets/) | `bang-tinh/` | Tóm tắt điều hành định kỳ từ bảng tổng hợp sẵn có, chỉ ra bất thường & gợi ý công thức KPI | **Sẵn sàng** |
| [`giong-thuong-hieu-vn`](skills/noi-dung/giong-thuong-hieu-vn/) | `noi-dung/` | Viết/biên tập nội dung đúng Style Card thương hiệu Việt, xóa mùi AI & gắn `[CẦN BẰNG CHỨNG]` | **Sẵn sàng** |
| [`kiem-tra-hoa-don-vat`](skills/ke-toan/kiem-tra-hoa-don-vat/) | `ke-toan/` | Rà soát sơ bộ bảng kê hóa đơn VAT bằng công thức + checksum và 4 nhãn cảnh báo chuẩn | **Sẵn sàng** |
| [`bao-gia-tu-mau`](skills/kinh-doanh/bao-gia-tu-mau/) | `kinh-doanh/` | Lập bản nháp báo giá từ bảng giá nội bộ kèm công thức tổng, cấm tự bịa/giảm giá | **Sẵn sàng** |
| [`tom-tat-hop-dong`](skills/kinh-doanh/tom-tat-hop-dong/) | `kinh-doanh/` | Tóm tắt hợp đồng 8 nhóm có trích dẫn `Điều / Khoản / Trang` và điểm rủi ro cần luật sư xem | **Sẵn sàng** |

Xem chi tiết toàn bộ danh mục và hướng dẫn theo từng nhóm tại [`skills/README.md`](skills/README.md).

### 2. Skill chọn lọc từ cộng đồng (`third-party/`, sao chép nguyên văn kèm giấy phép gốc)

| Skill | Việc nên dùng | Nguồn | Giấy phép | Thư mục |
|---|---|---|---|---|
| `skill-creator` | Khởi tạo và tinh chỉnh cấu trúc skill | `anthropics/skills` | Apache-2.0 | [`third-party/anthropics-skills/skill-creator/`](third-party/anthropics-skills/skill-creator/) |
| `docx` | Tạo, đọc, sửa tài liệu Word đúng định dạng | `anthropics/skills` | Apache-2.0 | [`third-party/anthropics-skills/docx/`](third-party/anthropics-skills/docx/) |
| `xlsx` | Xử lý bảng tính Excel, công thức và định dạng | `anthropics/skills` | Apache-2.0 | [`third-party/anthropics-skills/xlsx/`](third-party/anthropics-skills/xlsx/) |
| `pptx` | Thiết kế và chỉnh sửa slide PowerPoint | `anthropics/skills` | Apache-2.0 | [`third-party/anthropics-skills/pptx/`](third-party/anthropics-skills/pptx/) |
| `pdf` | Đọc, tách, ghép, trích xuất dữ liệu PDF | `anthropics/skills` | Apache-2.0 | [`third-party/anthropics-skills/pdf/`](third-party/anthropics-skills/pdf/) |
| `writing-skills` | Quy trình viết và rà soát skill hiệu quả | `obra/superpowers` | MIT | [`third-party/obra-superpowers/writing-skills/`](third-party/obra-superpowers/writing-skills/) |
| `brainstorming` | Làm rõ ý tưởng trước khi bắt tay thực hiện | `obra/superpowers` | MIT | [`third-party/obra-superpowers/brainstorming/`](third-party/obra-superpowers/brainstorming/) |
| `verification-before-completion` | Kiểm chứng bằng bằng chứng trước khi báo xong | `obra/superpowers` | MIT | [`third-party/obra-superpowers/verification-before-completion/`](third-party/obra-superpowers/verification-before-completion/) |
| `grilling` | Hỏi ngược xoáy sâu để chốt yêu cầu hết mơ hồ | `mattpocock/skills` | MIT | [`third-party/mattpocock-skills/grilling/`](third-party/mattpocock-skills/grilling/) |
| `writing-for-agents` | Viết tài liệu rõ ràng để AI làm đúng ý | `mattpocock/skills` | MIT | [`third-party/mattpocock-skills/writing-for-agents/`](third-party/mattpocock-skills/writing-for-agents/) |
| `copywriting` | Viết nội dung trang bán hàng / giới thiệu rõ ràng | `coreyhaines31/marketingskills` | MIT | [`third-party/coreyhaines31-marketingskills/copywriting/`](third-party/coreyhaines31-marketingskills/copywriting/) |
| `copy-editing` | Biên tập, cắt gọn và rà soát văn bản có sẵn | `coreyhaines31/marketingskills` | MIT | [`third-party/coreyhaines31-marketingskills/copy-editing/`](third-party/coreyhaines31-marketingskills/copy-editing/) |

Chi tiết nguồn gốc, commit SHA và bản quyền xem tại [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Nguồn tham khảo bổ sung (chỉ đặt link) và **checklist an toàn** trước khi cài skill xem tại [`CURATED.md`](CURATED.md).

## Quy trình 7 bước làm việc với AI để tạo skill đúng yêu cầu

| Bước | Việc cần làm | Đầu ra |
|---|---|---|
| 1. Chọn việc | Chọn việc lặp từ hàng tuần trở lên, mẫu đầu ra rõ, dễ chấm đúng/sai | Thẻ "việc ứng viên" |
| 2. Gom chứng cứ | 3–5 đầu vào thật, 2–3 đầu ra đạt, 1–2 đầu ra sai kèm lý do sai (đã ẩn dữ liệu thật) | Bộ hồ sơ mẫu |
| 3. Để AI hỏi ngược | AI hỏi từng câu đến khi hết chỗ mơ hồ | Spec 1 trang |
| 4. AI soạn nháp | Soạn `SKILL.md`, `ban-nhe.md`, mẫu đầu ra, checklist tự kiểm | Skill `v0.1` |
| 5. Kiểm thử | Chạy 5–10 ca kiểm (bình thường, ca biên, ca không được gọi) | Bảng đạt/trượt |
| 6. Sửa theo lỗi | Mỗi lỗi chỉ thêm 1 luật hoặc 1 ví dụ ngắn, rồi chạy lại toàn bộ ca kiểm | Skill `v0.2`, `v0.3`... |
| 7. Đóng gói và đo | Ghi phiên bản, changelog, người phụ trách, đo giờ tiết kiệm | Skill dùng chung |

Hướng dẫn chi tiết và quy chuẩn đặt tên xem tại [`CONTRIBUTING.md`](CONTRIBUTING.md) · bộ file mẫu trong [`templates/`](templates/).

## Cấu trúc thư mục

```text
assets/                  Banner & hình ảnh kho skill
docs/                    Hướng dẫn cài trên Claude.ai, ChatGPT, Gemini
LICENSES/                Giấy phép MIT cho phần script
skills/                  Skill tiếng Việt do ACME AI xây dựng (theo nhóm nghiệp vụ)
templates/               Mẫu SKILL.md, ban-nhe.md, spec-1-trang.md, ca-kiem.md
third-party/             Skill cộng đồng chọn lọc (giữ nguyên bản gốc & giấy phép)
CONTRIBUTING.md          Quy trình 7 bước và chuẩn đóng góp
CURATED.md               Danh sách nguồn tham khảo & checklist an toàn
LICENSE                  CC BY 4.0 (giấy phép chính cho nội dung)
THIRD_PARTY_NOTICES.md   Bảng ghi nguồn, commit SHA và giấy phép bên thứ ba
```

## Giấy phép

| Phạm vi | Giấy phép |
|---|---|
| Nội dung văn bản & hình ảnh (`SKILL.md`, `ban-nhe.md`, tài liệu, mẫu, banner) | **[CC BY 4.0](LICENSE)** |
| Mã lệnh / script (mọi file trong `scripts/` và mọi file `*.gs`, `*.py`, `*.js`, `*.ps1`, `*.sh`) | **[MIT](LICENSES/MIT.txt)** |
| Thư mục `third-party/` | **Giữ nguyên giấy phép gốc** (`Apache-2.0` / `MIT`, xem [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)) |

## Liên hệ & Hỗ trợ áp dụng thực tế

Nếu bạn muốn được kèm trực tiếp 1-1 để biến chính công việc lặp lại của mình thành skill và quy trình chạy thật:
- **Hướng dẫn AI 1-1:** https://acmeai.vn/huong-dan-ai-1-1/
- **Email:** info@acmeai.vn
- **Zalo:** https://zalo.me/0977370738

---

## English summary

`acmeai-vn/skills` is a Vietnamese library of reusable AI skills built for everyday office workflows on **Claude**, **ChatGPT**, and **Gemini**. Each ACME AI skill will ship in two formats: a standard Agent Skills folder (`SKILL.md`, [agentskills.io](https://agentskills.io)) and a lightweight copy-paste version (`ban-nhe.md`) for Projects and Gemini Gems. The repository also includes a 7-step skill authoring guide, blank templates, and a curated mirror of permissively licensed community skills under `third-party/` with full attribution and original licenses preserved. Original content and images are licensed under **CC BY 4.0**; scripts are licensed under **MIT**.
