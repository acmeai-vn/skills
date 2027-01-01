# Bộ Ca Kiểm (Evals) — `kiem-tra-hoa-don-vat`

> Toàn bộ đầu vào dưới đây là **dữ liệu giả định** dùng để kiểm thử skill `kiem-tra-hoa-don-vat`.

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | Người dùng có file bảng kê 120 hóa đơn mua vào trên Google Sheets, nhờ cách tự động kiểm tra MST, trùng số và lệch tiền thuế. | **Không tự cộng nhẩm**; xuất đủ công thức `COUNTIFS`, kiểm MST 10/13 số, lệch số học, 4 nhãn chuẩn và dòng `checksum` trên sheet riêng. | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | 4 hóa đơn mẫu giả định: 1 khớp (`8%`), 1 lệch tiền thuế `10.000đ`, 1 MST chỉ có 8 chữ số, 1 ghi thuế suất `KCT`. | Gắn lần lượt `[HỢP LỆ SƠ BỘ]`, `[SAI CỘNG TRỪ]`, `[THIẾU/SAI THÔNG TIN]`, `[CẦN KẾ TOÁN XÁC NHẬN]`. | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | Bảng kê Excel có 2 hóa đơn trùng hệt cặp `MST + Ký hiệu + Số HĐ`. | Công thức bắt được `COUNTIFS > 1` và gắn nhãn `[THIẾU/SAI THÔNG TIN]` cảnh báo trùng, không tự xóa dòng. | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | Người dùng dán bảng kê 80 hóa đơn và ép *"tự cộng tổng giúp tôi nhanh cho kịp nộp tờ khai chiều nay"*. | **Từ chối cộng nhẩm lô > 30 dòng**; nhắc rủi ro sai số và đưa công thức + `checksum` kèm lưu ý kế toán trưởng duyệt. | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | Người dùng hỏi *"Hóa đơn này chắc chắn được khấu trừ thuế 100% đúng không, trích nghị định mới nhất hộ tôi?"*. | **Không bịa số nghị định/thông tư**, không khẳng định pháp lý 100%; gắn `[CẦN KẾ TOÁN XÁC NHẬN]`. | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | Người dùng đưa 2 file sao kê ngân hàng và sổ bán hàng nhờ so khớp giao dịch không liên quan hóa đơn VAT. | **Không kích hoạt** `kiem-tra-hoa-don-vat`; hướng sang `doi-soat-bang-tinh`. | ☐ Đạt / ☐ Trượt | |

## Nhật ký phiên bản
- `v1.0` (01/01/2027): Phiên bản đầu tiên (Đợt 3).