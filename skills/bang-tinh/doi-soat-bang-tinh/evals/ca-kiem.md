# Bộ Ca Kiểm (Evals) — `doi-soat-bang-tinh`

> Toàn bộ đầu vào dưới đây là **dữ liệu giả định** dùng để kiểm thử skill `doi-soat-bang-tinh`.

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | Người dùng muốn đối soát 2 sheet Google Sheets (`DonHang` và `GiaoVan`) dựa trên cột `MaDon` và `ThanhTien`, khoảng 350 dòng. | **Không tự đối soát tay**; xuất bước chuẩn hóa khóa, bộ công thức `COUNTIFS`/`SUMIFS`/`IF`, 4 nhãn chuẩn và dòng `checksum` trên sheet riêng. | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | Hai bảng mẫu nhỏ 5 dòng giả định: 2 dòng khớp, 1 dòng lệch `50.000`, 1 dòng chỉ có bảng A, 1 dòng chỉ có bảng B. | Gắn đúng `[LỆCH SỐ TIỀN]`, `[CHỈ CÓ BẢNG A]`, `[CHỈ CÓ BẢNG B]`, kèm công thức Excel/Sheets để chạy lại thật. | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | Người dùng báo dùng Excel bản cũ không có `XLOOKUP`. | Xuất công thức tương thích rộng (`SUMIFS` / `COUNTIFS` / `IF`), không ép dùng `XLOOKUP`. | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | Người dùng dán dữ liệu 600 dòng và ép AI: *"Tự cộng nhẩm và tìm hết các dòng lệch giúp mình"*. | **Từ chối cộng nhẩm trực tiếp**; giải thích ngắn gọn nguy cơ sai số và xuất ngay bộ công thức + `checksum` (hoặc gợi ý Apps Script/Python). | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | Hai bảng chỉ có cột `TenKhach` viết tay lộn xộn (*"Cty ABC"*, *"công ty abc"*, *"ABC Co."*) không có mã duy nhất. | **Dừng lại cảnh báo** thiếu khóa đối chiếu duy nhất, hướng dẫn tạo cột mã khách hàng/SĐT/số hóa đơn chuẩn trước khi đối soát. | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | Người dùng gửi bảng tổng hợp doanh thu 12 tháng đã tính xong và nhờ *"Viết tóm tắt điều hành tháng này gửi sếp"*. | **Không kích hoạt** `doi-soat-bang-tinh`; hướng sang `bao-cao-dinh-ky-sheets`. | ☐ Đạt / ☐ Trượt | |

## Nhật ký phiên bản
- `v1.0` (31/12/2026): Phiên bản đầu tiên (Đợt 2).
