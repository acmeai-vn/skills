# Thư mục `skills/` — Skill tiếng Việt của ACME AI

Các nhóm skill đang được xây dựng và kiểm thử lần lượt theo từng đợt:

| Nhóm | Skill hiện có / phạm vi | Trạng thái |
|---|---|---|
| `meta/` | [`tao-skill`](meta/tao-skill/), [`kiem-thu-skill`](meta/kiem-thu-skill/) | **Sẵn sàng (Đợt 1)** |
| `van-phong/` | [`bao-cao-tuan-dung-mau`](van-phong/bao-cao-tuan-dung-mau/), [`bien-ban-hop`](van-phong/bien-ban-hop/), [`email-tra-loi-khach`](van-phong/email-tra-loi-khach/) | **Sẵn sàng (Đợt 1)** |
| `bang-tinh/` | [`doi-soat-bang-tinh`](bang-tinh/doi-soat-bang-tinh/), [`bao-cao-dinh-ky-sheets`](bang-tinh/bao-cao-dinh-ky-sheets/) | **Sẵn sàng (Đợt 2)** |
| `noi-dung/` | Giữ đúng giọng thương hiệu Việt cho nội dung và marketing | Sắp có |
| `ke-toan/` | Kiểm tra hóa đơn VAT, đối soát công nợ | Sắp có |
| `kinh-doanh/` | Báo giá từ mẫu, tóm tắt hợp đồng | Sắp có |

Mỗi skill trong nhóm sẵn sàng đều có đủ:
- `SKILL.md` (chuẩn mở Agent Skills, tải dạng `.zip` trên Claude.ai / ChatGPT gói hỗ trợ)
- `ban-nhe.md` (dán nhanh vào Claude Project, ChatGPT Project hoặc Google Gemini Gem)
- `evals/ca-kiem.md` (tối thiểu 6 ca kiểm gồm ca bình thường, ca biên và ca không được gọi)
- `templates/` (file biểu mẫu/Style Card đi kèm cho nhóm văn phòng)

Xem hướng dẫn tự tạo skill mới theo quy trình 7 bước tại [`../CONTRIBUTING.md`](../CONTRIBUTING.md) và bộ mẫu trống tại [`../templates/`](../templates/).
