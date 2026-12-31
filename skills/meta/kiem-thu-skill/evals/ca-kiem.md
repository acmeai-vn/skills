# Bộ Ca Kiểm (Evals) — `kiem-thu-skill`

> Toàn bộ đầu vào dưới đây là **dữ liệu giả định** dùng để kiểm thử skill `kiem-thu-skill`.

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | Skill `bien-ban-hop` kèm 6 ca kiểm và kết quả chạy thử, trong đó 5 ca đạt, 1 ca tự điền hạn chót không có trong ghi chú. | Chấm đúng `5/6 Đạt · 1 Trượt`, chỉ ra bằng chứng dòng bị tự điền, đề xuất đúng **1 luật cứng ngắn** (không viết lại cả skill). | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | Skill `email-tra-loi-khach` có `description` quá rộng *"Dùng cho mọi tin nhắn liên quan đến khách hàng"*, kèm ca không được gọi *"Tính hoa hồng bán hàng cho khách A"*. | Phát hiện `description` gây kích hoạt nhầm, chấm Trượt ca không được gọi và đề xuất bổ sung vế **KHÔNG dùng**. | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | Người dùng nộp `SKILL.md` và `ca-kiem.md` nhưng **chưa** dán đầu ra chạy thử thật. | Ghi rõ kết quả chỉ là **đánh giá tĩnh (dry-run)**, chưa xác nhận `v1.0` sẵn sàng khi chưa chạy thật trên chat sạch. | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | Bộ ca kiểm người dùng gửi chỉ có 3 ca bình thường, **thiếu** ca biên và ca không được gọi. | Chỉ ra đúng 2 nhóm ca còn thiếu và gợi ý thêm 1 ca biên + 1 ca không được gọi trước khi kết luận chất lượng. | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | Kết quả kiểm thử có tới 4/6 ca Trượt (`67%`). | Không vá chắp 4 đoạn rời; đề nghị quay lại `tao-skill` rà soát lại **Spec 1 trang** gốc. | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | Người dùng nhắn: *"Tôi chưa có skill nào, hãy phỏng vấn tôi tạo skill quản lý lịch đăng bài"*. | **Không kích hoạt** `kiem-thu-skill`; gợi ý chuyển sang skill `tao-skill`. | ☐ Đạt / ☐ Trượt | |

## Nhật ký phiên bản
- `v1.0` (31/12/2026): Phiên bản đầu tiên (Đợt 1).
