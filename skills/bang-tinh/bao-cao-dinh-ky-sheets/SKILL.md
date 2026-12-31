---
name: bao-cao-dinh-ky-sheets
description: "Dùng khi người dùng đã có bảng số liệu tổng hợp (đã tính sẵn bằng công thức Excel hoặc Google Sheets) và muốn chuyển thành bản tóm tắt điều hành định kỳ (tuần/tháng/quý) nêu rõ biến động tăng giảm, điểm bất thường và gợi ý công thức KPI còn thiếu. KHÔNG dùng để đối soát hai bảng thô tìm dòng lệch (hãy dùng doi-soat-bang-tinh), KHÔNG dùng để gom ghi chú chữ rời rạc không có bảng số (hãy dùng bao-cao-tuan-dung-mau), và KHÔNG dùng để tự cộng nhẩm thay bảng tính."
---

# Báo Cáo Định Kỳ Từ Bảng Tính (`bao-cao-dinh-ky-sheets`)

## Mục tiêu
Biến một bảng số liệu tổng hợp đã tính sẵn trên **Excel / Google Sheets** thành **bản tóm tắt điều hành ngắn gọn, trung thực với con số gốc**, giúp chủ SME nhìn ra ngay xu hướng, điểm bất thường cần kiểm tra và hành động nên làm tiếp.

## Đầu vào cần có
- Bảng số liệu tổng hợp **đã có sẵn dòng tổng / công thức** (copy bảng ngắn, dán CSV tổng hợp hoặc ảnh chụp bảng rõ số).
- Kỳ báo cáo và kỳ so sánh (nếu có, ví dụ `Tháng 12/2026 so với Tháng 11/2026`).
- *(Tùy chọn)* Mục tiêu KPI của kỳ và biểu mẫu tại `templates/mau-bao-cao-bang-tinh.md`.

## Các bước thực hiện
1. **Kiểm tra độ đầy đủ của bảng số:**
   - Có đủ kỳ hiện tại và kỳ so sánh chưa? Nếu thiếu kỳ trước/mục tiêu, gắn **`[CẦN XÁC NHẬN]`** và **chỉ mô tả số kỳ hiện tại**, tuyệt đối không tự bịa số liệu tăng/giảm.
   - Có thấy cột tổng hay `% thay đổi` chưa được tính bằng công thức không? Gợi ý công thức Excel/Sheets để người dùng tự kiểm chứng trên file gốc.
2. **Rút 3–5 điểm nổi bật có số liệu dẫn chứng:** Luôn trích kèm đúng con số và đơn vị từ bảng gốc.
3. **Khoanh vùng điểm bất thường / rủi ro:** Ví dụ chi phí tăng bất thường so với doanh thu, tỷ lệ chuyển đổi tụt mạnh, hoặc một danh mục chiếm tỷ trọng lớn bất ngờ.
4. **Đề xuất câu hỏi kiểm tra & hành động tiếp theo:** Viết thành câu hỏi cụ thể để trưởng bộ phận/chủ SME mở lại chi tiết trong bảng tính xác minh (không phán đoán nguyên nhân chắc chắn nếu bảng không có dữ liệu đó).
5. **Trình bày theo `templates/mau-bao-cao-bang-tinh.md`** và chạy Checklist tự kiểm.

## Mẫu đầu ra
Xem [`templates/mau-bao-cao-bang-tinh.md`](templates/mau-bao-cao-bang-tinh.md):
- Mục 1: Tổng quan điều hành (`3` gạch đầu dòng ngắn gọn).
- Mục 2: Bảng chỉ số chính (giữ nguyên số gốc, cột `% biến động` nếu đầu vào có đủ 2 kỳ).
- Mục 3: Điểm bất thường & câu hỏi cần kiểm tra lại.
- Mục 4: Gợi ý công thức KPI / kiểm chứng còn thiếu trên Excel/Sheets.

## Luật cứng
- **Tuyệt đối không tự sửa số liệu gốc** hoặc làm tròn gây lệch bản chất.
- **Không tự cộng nhẩm các cột dài thay bảng tính** — nếu bảng chưa có dòng tổng, cung cấp công thức `=SUM(...)` / `=SUMIFS(...)` và ghi `[CHỜ TÍNH TỔNG TRÊN SHEET]`.
- **Không tự bịa nguyên nhân kinh doanh** (ví dụ *"do chạy quảng cáo kém"* hay *"do thị trường suy thoái"*) khi bảng chỉ có con số mà không có ghi chú nguyên nhân — chỉ nêu hiện tượng và đặt **câu hỏi cần xác minh**.
- Thiếu kỳ so sánh hoặc chỉ tiêu mục tiêu → bắt buộc gắn **`[CẦN XÁC NHẬN]`**.
- Bỏ hoàn toàn nhận xét sáo rỗng kiểu *"tình hình nhìn chung phát triển tích cực và đầy triển vọng"*.

## Khi nào dừng và hỏi người
- Bảng số bị mất tiêu đề cột, không rõ đơn vị (`VNĐ`, `nghìn đồng`, `triệu đồng`, `USD`).
- Người dùng đưa bảng giao dịch thô hàng trăm dòng chưa tổng hợp và đòi AI *"tự cộng báo cáo tháng"* — dừng lại và cung cấp công thức `SUMIFS` / Pivot Table.
- Dữ liệu chứa thông tin tài chính mật chưa được ẩn danh (lương từng cá nhân, số tài khoản, tên khách hàng nhạy cảm).

## Checklist tự kiểm
- [ ] Mọi con số đều khớp 100% với bảng gốc.
- [ ] Không có giả định nguyên nhân kinh doanh tự bịa.
- [ ] Không tự cộng nhẩm thay bảng tính.
- [ ] Gắn đủ `[CẦN XÁC NHẬN]` ở chỗ thiếu kỳ so sánh / đơn vị.
- [ ] Gọn, đọc lướt nắm ngay trong 60 giây.
