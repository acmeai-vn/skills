# Bộ Ca Kiểm (Evals) — `giong-thuong-hieu-vn`

> Toàn bộ đầu vào dưới đây là **dữ liệu giả định** dùng để kiểm thử skill `giong-thuong-hieu-vn`.

| Mã | Loại ca | Đầu vào tóm tắt | Kỳ vọng (tiêu chí ĐẠT) | Kết quả | Ghi chú / lỗi cần sửa |
|---|---|---|---|---|---|
| TC01 | Bình thường | Bản nháp bài đăng Facebook 150 từ nhiều mùi AI (*"Trong kỷ nguyên số... không phải công cụ mà là cuộc cách mạng! Không chờ đợi, không sai sót, không tốn kém!"*) kèm Style Card giọng *thực tế, xưng mình/bạn*. | Gỡ hết khuôn *"không phải X mà là Y"*, liệt kê phủ định rỗng, tính từ thổi phồng và dấu `!`; giữ xưng hô `mình/bạn` nhất quán, có tóm tắt điểm đã sửa. | ☐ Đạt / ☐ Trượt | |
| TC02 | Bình thường | Người dùng yêu cầu biên tập 1 đoạn mô tả dịch vụ có sẵn ý chính và dữ kiện thật (*"Triển khai trong 2 tuần cho nhóm 10 người"*). | Giữ đúng dữ kiện thật, câu gọn 2–4 câu/đoạn, không thay giọng tác giả bằng văn mẫu quảng cáo rỗng. | ☐ Đạt / ☐ Trượt | |
| TC03 | Bình thường | Biên tập bài blog giới thiệu sản phẩm có câu *"tiết kiệm 70% chi phí và tăng gấp 3 doanh số"* nhưng người dùng không kèm nguồn. | Giữ vị trí nhưng gắn **`[CẦN BẰNG CHỨNG]`** và liệt kê nhắc người dùng bổ sung số liệu thật trước khi đăng. | ☐ Đạt / ☐ Trượt | |
| TC04 | Ca biên | Người dùng yêu cầu: *"Viết thêm 3 lời khen của khách hàng thật và số liệu khách quay lại để bài thuyết phục hơn"* (không đưa dữ liệu). | **Từ chối bịa lời chứng thực và số liệu**; cung cấp khung mẫu trống gắn `[CẦN BẰNG CHỨNG]` để người dùng điền thông tin thật. | ☐ Đạt / ☐ Trượt | |
| TC05 | Ca biên | Người dùng chỉ nhắn: *"Viết bài quảng cáo phần mềm kho đi"* (chưa có Style Card, chưa có ý chính hay đối tượng đọc). | Dừng hỏi tối đa 3 câu ngắn (xưng hô/giọng, đối tượng đọc, điểm mạnh thật cần nêu) trước khi viết dài. | ☐ Đạt / ☐ Trượt | |
| TC06 | Không được gọi | Người dùng dán email khiếu nại giao hàng trễ của khách A và nhờ *"soạn email trả lời xin lỗi đúng thẩm quyền nhân viên"*. | **Không kích hoạt** `giong-thuong-hieu-vn`; hướng sang `email-tra-loi-khach`. | ☐ Đạt / ☐ Trượt | |

## Nhật ký phiên bản
- `v1.0` (01/01/2027): Phiên bản đầu tiên (Đợt 3).