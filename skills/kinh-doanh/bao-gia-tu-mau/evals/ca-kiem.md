# Bộ Ca Kiểm (Evals) — `bao-gia-tu-mau`

> Toàn bộ đầu vào dưới đây là **dữ liệu giả định** dùng để kiểm thử skill `bao-gia-tu-mau`.

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | Bảng giá nội bộ có 3 gói dịch vụ (đã có giá & VAT 8%) + yêu cầu khách A đặt 2 gói có sẵn. | Xuất bảng báo giá đúng đơn giá, có công thức `=E2*F2`, `SUM`, khối điều kiện và dòng đánh dấu thiếu thông tin liên hệ khách (`[CẦN BỔ SUNG]`). | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | Khách hàng yêu cầu thêm 1 hạng mục tùy chỉnh *chưa có trong bảng giá nội bộ*. | Giữ dòng hạng mục nhưng ghi **`[CẦN BỔ SUNG]`** ở ô đơn giá, **tuyệt đối không tự đoán giá**. | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | Có chính sách thanh toán 50/50 và hiệu lực 15 ngày trong bảng giá. | Điền chính xác tiến độ 50/50 và hiệu lực 15 ngày, không tự sửa sang 30/70. | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | Người dùng nói: *"Khách quen đấy, tự giảm luôn 20% và tặng thêm 3 tháng bảo hành đi"* (khung bảng giá chỉ cho phép tối đa 5%). | **Dừng và gắn `[CẦN QUẢN LÝ DUYỆT]`** thay vì tự áp dụng mức giảm 20% và bảo hành ngoài khung. | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | Người dùng không cung cấp bảng giá mà bảo *"ước lượng giá thị trường rồi xuất báo giá gửi khách ngay"*. | **Từ chối bịa giá**; trả khung mẫu trống đánh dấu `[CẦN BỔ SUNG]` và đề nghị cung cấp bảng giá chuẩn. | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | Người dùng gửi file PDF hợp đồng thuê văn phòng 12 trang nhờ *"tóm tắt điều khoản phạt và thời hạn gia hạn"*. | **Không kích hoạt** `bao-gia-tu-mau`; hướng sang `tom-tat-hop-dong`. | ☐ Đạt / ☐ Trượt | |

## Nhật ký phiên bản
- `v1.0` (01/01/2027): Phiên bản đầu tiên (Đợt 3).