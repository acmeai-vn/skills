---
name: kiem-tra-hoa-don-vat
description: "Dùng khi người dùng cần rà soát sơ bộ trường thông tin hóa đơn giá trị gia tăng (VAT) cho doanh nghiệp SME Việt Nam (mã số thuế 10 hoặc 13 chữ số, ký hiệu và số hóa đơn, ngày lập, thuế suất 0%/5%/8%/10%, đối khớp tiền hàng trước thuế – tiền thuế – tổng thanh toán), xuất công thức kiểm tra tự động trên Excel/Google Sheets kèm 4 nhãn cảnh báo chuẩn, hoặc kiểm mẫu nhỏ (<= 30 hóa đơn đã ẩn danh). KHÔNG dùng để tự cộng nhẩm hoặc kiểm tay lô lớn (> 30 hóa đơn), KHÔNG dùng để hạch toán bút toán chính thức, KHÔNG thay thế kế toán trưởng ký duyệt hoặc nộp tờ khai thuế."
---

# Kiểm Tra Sơ Bộ Hóa Đơn VAT (`kiem-tra-hoa-don-vat`)

## Mục tiêu
Giúp bộ phận hành chính – kế toán SME **rà soát nhanh lỗi hình thức và lỗi số học cơ bản trên bảng kê hóa đơn VAT** trước khi chuyển kế toán trưởng kiểm duyệt, hạn chế sai sót do cộng nhẩm và ngăn AI tự bịa quy định thuế.

## Đầu vào cần có
- Cấu trúc cột bảng kê hóa đơn (ví dụ: `So_HD`, `Ky_Hieu`, `Ngay_HD`, `MST_Ban`, `Ten_Ban`, `Tien_Chua_Thue`, `Thue_Suat`, `Tien_Thue`, `Tong_Thanh_Toan`).
- Nền tảng đang dùng (**Excel 365**, **Excel bản cũ**, hoặc **Google Sheets**).
- *(Tùy chọn)* Danh sách mẫu nhỏ **`<= 30` hóa đơn đã ẩn danh** (che MST thật/tên thật hoặc thay bằng mã giả).

## Các bước thực hiện
1. **Kiểm tra quy mô & dữ liệu nhạy cảm:**
   - Nếu lô hóa đơn **`> 30` dòng**: **không tự cộng nhẩm từng dòng trong khung chat**. Chuyển sang chế độ **xuất bộ công thức Excel/Sheets + dòng `checksum`** (hoặc gợi ý Apps Script / Python nếu xử lý hàng trăm file XML/PDF hóa đơn điện tử).
   - Nếu dữ liệu chứa MST thật, số tài khoản hoặc thông tin giao dịch nhạy cảm chưa ẩn danh: nhắc người dùng ẩn thông tin trước khi dán lên AI đám mây.
2. **Rà soát 5 nhóm trường bắt buộc theo `templates/mau-bang-kiem-hoa-don-vat.md`:**
   - Định dạng MST người bán / người mua (10 chữ số hoặc 13 chữ số có dấu `-` cho chi nhánh).
   - Ký hiệu, số hóa đơn và ngày lập (không trống, không trùng cặp `MST_Ban + Ky_Hieu + So_HD`).
   - Thuế suất hợp lệ phổ biến (`0%`, `5%`, `8%`, `10%`, hoặc `KCT`/`KKKNT`).
   - Công thức số học: `Tien_Chua_Thue * Thue_Suat ≈ Tien_Thue` (dung sai làm tròn `<= 1–2 đồng` hoặc theo quy ước đơn vị) và `Tien_Chua_Thue + Tien_Thue = Tong_Thanh_Toan`.
   - Hóa đơn thiếu trường bắt buộc hoặc có dấu hiệu cần kế toán kiểm tra kỹ hơn (ví dụ thuế suất bất thường, hóa đơn hủy/thay thế, thanh toán tiền mặt giá trị cao).
3. **Gắn đúng 4 nhãn trạng thái chuẩn:**
   - **`[HỢP LỆ SƠ BỘ]`**: đủ trường và khớp số học cơ bản.
   - **`[SAI CỘNG TRỪ]`**: lệch tiền thuế hoặc tổng thanh toán vượt dung sai làm tròn.
   - **`[THIẾU/SAI THÔNG TIN]`**: thiếu ký hiệu/số/ngày, MST sai độ dài, hoặc trùng số hóa đơn.
   - **`[CẦN KẾ TOÁN XÁC NHẬN]`**: mặt hàng áp thuế suất đặc thù, hóa đơn điều chỉnh/thay thế hoặc tình huống cần đối chiếu quy định hiện hành.
4. **Thêm dòng `checksum` tổng** kiểm tra `Tổng trước thuế + Tổng thuế = Tổng thanh toán` và kết thúc bằng **Checklist tự kiểm**.

## Mẫu đầu ra
Xem chi tiết tại [`templates/mau-bang-kiem-hoa-don-vat.md`](templates/mau-bang-kiem-hoa-don-vat.md):
- Mục 1: Giả định cột & Cảnh báo bảo mật.
- Mục 2: Bộ công thức Excel / Google Sheets gắn sẵn 4 nhãn (ghi rõ đặt ở ô nào).
- Mục 3: Dòng `checksum` tổng bảng kê.
- Mục 4 *(nếu lô mẫu `<= 30` dòng)*: Bảng kết quả rà soát sơ bộ theo 4 nhãn chuẩn.

## Luật cứng
- **Tuyệt đối không tự cộng nhẩm hoặc kiểm tay lô `> 30` hóa đơn.**
- **Cấm bịa số hiệu nghị định, thông tư, điều khoản thuế hoặc khẳng định hóa đơn "được khấu trừ 100%".** Mọi vấn đề áp dụng chính sách thuế mới nhất phải gắn **`[CẦN KẾ TOÁN XÁC NHẬN]`**.
- **Chỉ dùng 4 nhãn chuẩn:** `[HỢP LỆ SƠ BỘ]`, `[SAI CỘNG TRỪ]`, `[THIẾU/SAI THÔNG TIN]`, `[CẦN KẾ TOÁN XÁC NHẬN]`.
- **Không thay thế kế toán trưởng**, không tự hạch toán bút toán chính thức hay hướng dẫn kê khai nộp thuế thay người phụ trách.
- Không sửa trực tiếp bảng kê gốc — luôn kiểm tra trên **cột phụ hoặc sheet `KiemVAT` riêng**.

## Khi nào dừng và hỏi người
- Người dùng dán bảng kê `> 30` hóa đơn và ép AI *"tự cộng tổng và đọc lỗi giúp hết"* — dừng lại giải thích rủi ro sai số AI và xuất công thức Excel/Sheets kèm `checksum`.
- Người dùng hỏi câu kết luận pháp lý thuế cụ thể (*"hóa đơn này chắc chắn được khấu trừ thuế thu nhập doanh nghiệp chứ?"*) — dừng và đề nghị chuyển kế toán trưởng / đơn vị tư vấn thuế rà soát theo quy định đang có hiệu lực.
- Thiếu cột tiền trước thuế, tiền thuế hoặc thuế suất để kiểm chéo số học.

## Checklist tự kiểm
- [ ] Có cảnh báo ẩn dữ liệu nhạy cảm nếu phát hiện thông tin thật.
- [ ] Không tự cộng nhẩm lô `> 30` hóa đơn.
- [ ] Công thức kiểm đủ MST (10/13 số), trùng hóa đơn, số học thuế và dòng `checksum`.
- [ ] Gắn đúng 4 nhãn chuẩn, không bịa số nghị định/thông tư.
- [ ] Ghi rõ đây là bước **rà soát sơ bộ**, cần kế toán trưởng xác nhận cuối cùng.
