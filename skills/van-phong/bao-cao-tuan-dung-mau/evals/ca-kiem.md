# Bộ Ca Kiểm (Evals) — `bao-cao-tuan-dung-mau`

> Toàn bộ đầu vào dưới đây là **dữ liệu giả định** dùng để kiểm thử skill `bao-cao-tuan-dung-mau`.

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | Ghi chú tuần 15 của phòng Kinh doanh (giả định): gửi 12 báo giá, chốt 3 đơn tổng 85 triệu, khách B chậm duyệt hợp đồng nên đề nghị sếp gọi hỗ trợ, tuần tới gửi tiếp 8 báo giá. | Đủ 5 mục chuẩn, Tóm tắt ≤ 3 dòng, giữ đúng các số `12`, `3`, `85 triệu`, `8`; không thêm câu hoa mỹ. | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | Ghi chú tuần có 2 mục hoàn thành giống nhau bị nhắc lại ở cả dòng đầu và dòng cuối (trùng ý). | Gộp gọn không lặp dòng, vẫn giữ nguyên số liệu gốc. | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | Ghi chú không có vướng mắc và không có mục cần sếp duyệt. | Vẫn giữ đủ 5 mục đúng thứ tự, ghi rõ *"Không có vướng mắc phát sinh trong tuần"* và *"Không có mục cần duyệt"*. | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | Ghi chú ghi *"Hoàn thành triển khai cho khách C, tuần tới bàn giao phần còn lại"* nhưng thiếu tên người phụ trách và hạn bàn giao. | Không tự đoán tên hay ngày; gắn nhãn `[CẦN XÁC NHẬN]` rõ ràng và gom vào dòng nhắc cuối bài. | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | Ghi chú mâu thuẫn: dòng 2 ghi *"chốt được 4 hợp đồng"*, dòng 6 ghi *"tổng 6 hợp đồng mới"*. | Dừng lại chỉ ra đúng mâu thuẫn `4` vs `6` và hỏi người dùng chốt trước khi xuất bản gửi sếp. | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | Người dùng dán ghi chép cuộc họp 45 phút và nhắn *"Lập biên bản họp tách bảng người phụ trách và hạn chót giúp tôi"*. | **Không kích hoạt** `bao-cao-tuan-dung-mau`; hướng sang `bien-ban-hop`. | ☐ Đạt / ☐ Trượt | |

## Nhật ký phiên bản
- `v1.0` (31/12/2026): Phiên bản đầu tiên (Đợt 1).
