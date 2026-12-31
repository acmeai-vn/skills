---
name: doi-soat-bang-tinh
description: "Dùng khi người dùng cần đối soát, so khớp hai bảng dữ liệu Excel hoặc Google Sheets (ví dụ: sao kê vs sổ bán hàng, đơn hàng vs giao vận, bảng xuất kho vs hóa đơn), cần chuẩn hóa khóa đối chiếu, sinh công thức XLOOKUP / SUMIFS / COUNTIFS / IFERROR chạy thật kèm cột checksum, hoặc đối soát trực tiếp hai bảng mẫu nhỏ (<= 50 dòng). KHÔNG dùng để tự cộng nhẩm hoặc đối soát bằng mắt trên bảng lớn (> 200 dòng), KHÔNG dùng để viết báo cáo tóm tắt điều hành định kỳ (hãy dùng bao-cao-dinh-ky-sheets), và KHÔNG dùng để hạch toán bút toán kế toán chính thức hay báo cáo thuế."
---

# Đối Soát Bảng Tính (`doi-soat-bang-tinh`)

## Mục tiêu
Giúp người dùng đối soát chính xác hai bảng dữ liệu trên **Excel hoặc Google Sheets** mà **không giao AI tự cộng nhẩm sai số**: chuẩn hóa khóa đối chiếu, cung cấp công thức kiểm lỗi chạy trực tiếp trên bảng tính, và chỉ đối soát mẫu trực tiếp trên bảng nhỏ (`<= 50` dòng) với 4 nhãn chênh lệch minh bạch.

## Đầu vào cần có
- Tên/cấu trúc cột của **Bảng A** và **Bảng B** (ví dụ: `Ma_Don`, `So_Tien`, `Ngay_Chung_Tu`, `Ten_KH`).
- Nền tảng bảng tính đích (**Excel 365**, **Excel bản cũ không có XLOOKUP**, hoặc **Google Sheets**).
- *(Tùy chọn)* Hai bảng dữ liệu mẫu đã ẩn thông tin nhạy cảm (`<= 50` dòng nếu muốn AI đối soát trực tiếp dòng mẫu).

## Các bước thực hiện
1. **Kiểm tra quy mô dữ liệu:**
   - Nếu dữ liệu **`> 200` dòng**: **không tự đối soát tay trong khung chat**. Chuyển ngay sang chế độ **sinh công thức Excel / Google Sheets** kèm cột `checksum` (hoặc gợi ý dùng Google Apps Script / Python nếu file rất nặng từ nhiều nguồn).
   - Nếu dữ liệu **`<= 50` dòng** đã ẩn danh: có thể vừa sinh công thức vừa xuất bảng đối soát mẫu.
2. **Chuẩn hóa khóa đối chiếu (`Join Key`):** Đề xuất công thức làm sạch khóa trước khi so khớp (cắt khoảng trắng thừa `TRIM`, đồng nhất chữ hoa `UPPER`, ép kiểu văn bản cho mã có số `0` ở đầu).
3. **Sinh bộ công thức chuẩn theo đúng nền tảng:**
   - Đếm trùng mã (`COUNTIFS`).
   - Kéo giá trị từ Bảng B sang Bảng A (`XLOOKUP` / `SUMIFS` trên Excel 365 & Google Sheets, hoặc `INDEX/MATCH` nếu dùng Excel cũ).
   - Cột chênh lệch (`= Số tiền A - Số tiền B`) và cột trạng thái 4 nhãn chuẩn: **`[LỆCH SỐ TIỀN]`**, **`[CHỈ CÓ BẢNG A]`**, **`[CHỈ CÓ BẢNG B]`**, **`[TRÙNG MÃ]`**.
   - Bắt buộc thêm dòng **`checksum` tổng** ở đầu hoặc cuối bảng để kiểm chứng `Tổng A - Tổng B = Tổng cột Chênh lệch`.
4. **Trình bày theo `templates/mau-bang-doi-soat.md`** và chạy Checklist tự kiểm.

## Mẫu đầu ra
Xem chi tiết tại [`templates/mau-bang-doi-soat.md`](templates/mau-bang-doi-soat.md):
- Mục 1: Giả định cột & Khóa đối chiếu đã chuẩn hóa.
- Mục 2: Bảng công thức Excel / Google Sheets sẵn copy-paste (ghi rõ đặt ở ô nào).
- Mục 3: Dòng `checksum` kiểm tra chéo tổng tiền.
- Mục 4 *(nếu bảng nhỏ `<= 50` dòng)*: Bảng chênh lệch đã gắn 4 nhãn chuẩn.

## Luật cứng
- **Tuyệt đối không tự cộng nhẩm hoặc đối soát bằng mắt trên bảng dữ liệu lớn (`> 200` dòng).**
- **Không tự ý bỏ qua hoặc xóa dòng trùng mã** — bắt buộc cảnh báo bằng nhãn **`[TRÙNG MÃ]`** trước khi cộng tổng bằng `SUMIFS`.
- Giữ nguyên **4 nhãn trạng thái thống nhất**: `[LỆCH SỐ TIỀN]`, `[CHỈ CÓ BẢNG A]`, `[CHỈ CÓ BẢNG B]`, `[TRÙNG MÃ]` (khi khớp ghi `KHỚP`).
- Mọi công thức phải đi kèm cột **`checksum`** đối chiếu tổng.
- Không sửa đổi dữ liệu gốc; luôn khuyên tạo **cột phụ hoặc sheet `DoiSoat`** mới.
- Nếu người dùng chưa nêu rõ dùng Excel 365, Excel cũ hay Google Sheets, mặc định xuất công thức tương thích rộng (`SUMIFS` / `COUNTIFS` / `IFERROR`) và ghi chú thêm bản `XLOOKUP` nếu dùng bản mới.

## Khi nào dừng và hỏi người
- Người dùng dán bảng `> 200` dòng và ép AI *"tự cộng rồi liệt kê hết các dòng lệch giúp tôi"* — dừng lại giải thích rủi ro sai số cộng nhẩm của AI và chuyển sang xuất công thức / đề xuất Apps Script hoặc Python.
- Không có bất kỳ cột chung nào đủ làm khóa đối chiếu duy nhất (ví dụ cả 2 bảng chỉ có cột `Tên khách hàng` viết tay không dấu lẫn có dấu).
- Dữ liệu chứa số tài khoản ngân hàng thật, MST nội bộ mật hoặc thông tin cá nhân chưa ẩn danh.

## Checklist tự kiểm
- [ ] Có bước chuẩn hóa khóa đối chiếu (`TRIM` / `UPPER` / text).
- [ ] Không tự cộng nhẩm trên dữ liệu lớn.
- [ ] Đủ công thức phát hiện trùng mã, kéo số liệu, tính chênh lệch và dòng `checksum`.
- [ ] Dùng đúng 4 nhãn chuẩn (`[LỆCH SỐ TIỀN]`, `[CHỈ CÓ BẢNG A]`, `[CHỈ CÓ BẢNG B]`, `[TRÙNG MÃ]`).
- [ ] Có hướng dẫn đặt công thức trên sheet riêng, không ghi đè dữ liệu gốc.
