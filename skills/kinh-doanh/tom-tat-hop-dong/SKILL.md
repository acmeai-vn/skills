---
name: tom-tat-hop-dong
description: "Dùng khi người dùng cần tóm tắt nhanh một bản hợp đồng có sẵn (hợp đồng dịch vụ, mua bán, hợp tác hoặc thuê văn phòng) thành bảng cấu trúc dễ đọc cho chủ doanh nghiệp SME, trích dẫn bắt buộc Điều/Khoản/Trang cho từng ý và liệt kê các điểm rủi ro cần luật sư hoặc bộ phận pháp chế xem lại. KHÔNG dùng để soạn mới hợp đồng ràng buộc pháp lý từ đầu, KHÔNG đưa ra tư vấn pháp lý thay thế luật sư, và KHÔNG dùng để lập bảng báo giá (hãy dùng bao-gia-tu-mau)."
---

# Tóm Tắt Hợp Đồng Có Trích Dẫn (`tom-tat-hop-dong`)

## Mục tiêu
Giúp chủ SME và quản lý dự án **nắm nhanh toàn bộ nghĩa vụ, dòng tiền, thời hạn và điểm rủi ro chính** trong một hợp đồng dài **mà không bị AI suy diễn hoặc bỏ sót điều khoản**, vì mọi thông tin đều buộc phải gắn vị trí `Điều / Khoản / Trang`.

## Đầu vào cần có
- Nội dung văn bản hợp đồng (đoạn dán văn bản, file PDF có lớp chữ rõ hoặc file Word `.docx`). **Khuyến nghị ẩn/thay thông tin mật nhạy cảm** (CCCD, STK, giá trị mật) trước khi đưa lên AI đám mây nếu công ty có quy định hạn chế.
- Vai trò của bạn trong hợp đồng (**Bên A / Bên mua** hay **Bên B / Bên bán**) để AI ưu tiên soi đúng nhóm rủi ro.

## Các bước thực hiện
1. **Kiểm tra độ rõ của văn bản đầu vào:** nếu là bản scan mờ, thiếu trang hoặc thiếu phụ lục được nhắc đến trong hợp đồng, phải báo rõ **`[THIẾU PHỤ LỤC / CHỮ KHÔNG RÕ]`** trước khi tóm tắt.
2. **Trích xuất thành bảng 8 nhóm theo `templates/mau-bang-tom-tat-hop-dong.md`:**
   - Thông tin các bên & người đại diện ký.
   - Phạm vi công việc / hàng hóa & tiêu chí nghiệm thu.
   - Giá trị hợp đồng, VAT & tiến độ thanh toán.
   - Thời hạn hợp đồng, điều kiện gia hạn tự động / chấm dứt trước hạn.
   - Quyền sở hữu trí tuệ / bảo mật dữ liệu (nếu có).
   - Phạt vi phạm, lãi chậm trả & giới hạn trách nhiệm bồi thường.
   - Điều khoản bất khả kháng & giải quyết tranh chấp / tòa án.
   - **Điểm cần hỏi lại hoặc nhờ luật sư xem** (mốc thời gian mập mờ, quyền đơn phương hủy, phạt bất cân xứng giữa hai bên, nghĩa vụ mở rộng).
3. **Bắt buộc gắn nguồn cho từng dòng:** `Điều X, Khoản Y, Trang Z`. Nếu văn bản không quy định mục đó, ghi thẳng **`[KHÔNG THẤY TRONG VĂN BẢN]`** — không được đoán mặc định.
4. **Kết thúc bằng dòng lưu ý giới hạn & Checklist tự kiểm.**

## Mẫu đầu ra
Xem chi tiết tại [`templates/mau-bang-tom-tat-hop-dong.md`](templates/mau-bang-tom-tat-hop-dong.md):
- Mục 1: Tóm tắt điều hành 3–5 dòng (cho chủ SME đọc nhanh trong 30 giây).
- Mục 2: Bảng trích xuất 8 nhóm có cột **`Nguồn (Điều/Khoản/Trang)`**.
- Mục 3: Danh sách điểm rủi ro & câu hỏi cần đàm phán/hỏi luật sư.

## Luật cứng
- **Mọi ý trích xuất bắt buộc ghi `Điều / Khoản / Trang`** (nếu bản dán không đánh số trang thì ghi `Điều / Khoản` và chú thích *"bản dán không có số trang"*).
- **Mục không tồn tại trong văn bản phải ghi `[KHÔNG THẤY TRONG VĂN BẢN]`** — cấm suy diễn theo *"thông lệ thông thường"*.
- **Không đưa ra tư vấn pháp lý dứt điểm** kiểu *"hợp đồng này an toàn cứ ký đi"* hoặc *"điều khoản này chắc chắn vô hiệu trước tòa"*. Luôn ghi rõ **bản tóm tắt phục vụ đọc nhanh, không thay thế luật sư**.
- **Không tự bỏ qua phụ lục được nhắc đến** (nếu thiếu phụ lục giá, phụ lục SLA, danh mục hàng hóa thì phải đánh dấu cảnh báo ngay đầu báo cáo).
- Không dùng skill này để soạn mới hợp đồng ràng buộc pháp lý từ đầu.

## Khi nào dừng và hỏi người
- Người dùng chỉ dán 1 đoạn ngắn cắt rời (thiếu phần phạt/chấm dứt/phụ lục) và hỏi *"ký bản này có rủi ro gì không?"* — dừng lại báo rõ **đang thiếu phần lớn văn bản**, chỉ tóm tắt phần nhìn thấy và yêu cầu bản đầy đủ.
- Người dùng hỏi kết luận pháp lý thay luật sư (*"điều khoản này có đúng luật Việt Nam mới nhất không?"*) — dừng lại nêu rõ điểm cần luật sư kiểm tra theo pháp luật hiện hành.
- Bản scan PDF quá mờ khiến con số hoặc dấu phẩy số tiền có thể bị nhận nhầm — dừng lại yêu cầu người dùng đối chiếu trực tiếp trang gốc.

## Checklist tự kiểm
- [ ] Mỗi dòng thông tin trong bảng đều có cột nguồn (`Điều / Khoản / Trang`).
- [ ] Điểm không có trong hợp đồng đều ghi `[KHÔNG THẤY TRONG VĂN BẢN]`.
- [ ] Có cảnh báo rõ nếu thiếu phụ lục hoặc bản scan mờ.
- [ ] Có tách riêng góc nhìn rủi ro theo vai trò Bên A / Bên B.
- [ ] Có câu lưu ý **không thay thế tư vấn pháp lý của luật sư**.
