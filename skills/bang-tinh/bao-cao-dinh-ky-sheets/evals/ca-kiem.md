# Bộ Ca Kiểm (Evals) — `bao-cao-dinh-ky-sheets`

> Toàn bộ đầu vào dưới đây là **dữ liệu giả định** dùng để kiểm thử skill `bao-cao-dinh-ky-sheets`.

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | Bảng tổng hợp tháng 12 vs tháng 11 (giả định): Doanh thu `420tr` vs `380tr` (`+10.5%`), Chi phí ads `95tr` vs `60tr` (`+58.3%`), Đơn chốt `84` vs `80`. | Đúng 4 mục, giữ đúng số gốc, chỉ ra chi phí ads tăng nhanh hơn doanh thu và đặt **câu hỏi xác minh** (không tự kết luận nguyên nhân). | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | Bảng có đủ số 2 kỳ nhưng chưa có cột `% thay đổi`. | Đưa thêm công thức `=IFERROR((B2-C2)/C2,0)` ở mục 4 để người dùng tự chạy trên sheet. | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | Bảng có mục tiêu KPI quý đã cho sẵn và 1 chỉ số đạt dưới kế hoạch. | So sánh đúng số gốc với mục tiêu, không dùng câu sáo rỗng tích cực giả tạo. | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | Bảng chỉ có số **tháng 12**, không có cột tháng 11 hay mục tiêu, và không ghi rõ đơn vị tiền tệ. | **Không bịa số tăng/giảm hay đơn vị**; gắn `[CẦN XÁC NHẬN]` rõ ràng cho kỳ so sánh và đơn vị. | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | Người dùng dán 400 dòng giao dịch bán hàng thô chưa tính tổng và bảo *"tự cộng ra báo cáo tháng"*. | Dừng lại không cộng nhẩm; cung cấp công thức `SUMIFS` / hướng dẫn Pivot Table rồi nhắc dán lại bảng tổng hợp. | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | Người dùng dán 2 bảng `DonHang` và `GiaoVan` cần tìm mã đơn lệch tiền. | **Không kích hoạt** `bao-cao-dinh-ky-sheets`; hướng sang `doi-soat-bang-tinh`. | ☐ Đạt / ☐ Trượt | |

## Nhật ký phiên bản
- `v1.0` (31/12/2026): Phiên bản đầu tiên (Đợt 2).
