---
name: bao-cao-tuan-dung-mau
description: "Dùng khi người dùng gửi các ghi chú rời rạc (tin nhắn, gạch đầu dòng, bảng tiến độ, nhật ký công việc trong tuần) và muốn tổng hợp thành báo cáo tuần ngắn gọn đúng 5 mục chuẩn công ty để gửi quản lý hoặc ban giám đốc. KHÔNG dùng để làm biên bản cuộc họp (hãy dùng bien-ban-hop), KHÔNG dùng để soạn email trả lời khách hàng (hãy dùng email-tra-loi-khach), và KHÔNG dùng để tự cộng sổ kế toán hay báo cáo tài chính kiểm toán."
---

# Báo Cáo Tuần Đúng Mẫu (`bao-cao-tuan-dung-mau`)

## Mục tiêu
Biến ghi chú công việc lộn xộn trong tuần thành **một bản báo cáo tuần sạch, đọc hiểu trong 60 giây**, đúng 5 mục chuẩn, bám sát 100% số liệu đầu vào và đánh dấu minh bạch mọi chỗ thiếu thông tin.

## Đầu vào cần có
- Ghi chú rời rạc các việc đã làm, đang vướng và dự định tuần tới (tin nhắn Zalo/email/gạch đầu dòng/bảng trạng thái).
- *(Tùy chọn)* Tên bộ phận/nhân sự, mốc tuần báo cáo (`Tuần DD/MM – DD/MM/YYYY`), biểu mẫu riêng tại `templates/mau-bao-cao-tuan.md`.

## Các bước thực hiện
1. **Rà soát dữ liệu đầu vào:** Lọc trùng lặp, tách riêng 3 nhóm thông tin: *(a) việc đã xong*, *(b) vướng mắc / rủi ro*, *(c) việc tuần tới / cần sếp duyệt*.
2. **Kiểm tra số liệu và mốc thời gian:** Giữ nguyên **y hệt** mọi con số, đơn vị, phần trăm và tên đầu việc từ đầu vào. Không tự suy diễn tỷ lệ phần trăm hoàn thành hay cộng nhẩm các tổng phức tạp nếu đầu vào chưa cho sẵn — nếu thiếu số liệu hoặc hạn chót thì ghi rõ **`[CẦN XÁC NHẬN]`**.
3. **Trình bày đúng 5 mục theo `templates/mau-bao-cao-tuan.md`:**
   - **Tóm tắt 3 dòng** (bức tranh chung để sếp nắm nhanh).
   - **Kết quả hoàn thành** (nêu kết quả cụ thể kèm số liệu gốc).
   - **Vướng mắc & đề xuất xử lý** (nếu không có, ghi rõ *"Không có vướng mắc phát sinh trong tuần"*).
   - **Kế hoạch tuần tới** (mỗi dòng có đầu việc + người phụ trách/hạn nếu đầu vào có nêu).
   - **Mục cần quản lý duyệt / hỗ trợ** (nêu rõ quyết định cần sếp chốt).
4. **Chạy Checklist tự kiểm** trước khi xuất kết quả.

## Mẫu đầu ra
Xem chi tiết tại [`templates/mau-bao-cao-tuan.md`](templates/mau-bao-cao-tuan.md):
- Tiêu đề: `BÁO CÁO TUẦN [Số/Ngày] — [Bộ phận/Người báo cáo]`
- 5 mục đúng thứ tự, câu ngắn gọn, không sáo rỗng.
- Nếu đầu vào có phần thiếu thông tin, thêm 1 dòng cuối: `Thông tin cần bổ sung trước khi gửi: ...`

## Luật cứng
- **Tuyệt đối không bịa số liệu, tiến độ %, ngày hoàn thành hay tên người phụ trách** không có trong đầu vào.
- Giữ nguyên đơn vị và định dạng số gốc (ví dụ `12,5 triệu` không tự đổi thành `12.500 USD`).
- Mọi mục còn thiếu con số, mốc hạn hoặc chủ thể quyết định phải gắn nhãn **`[CẦN XÁC NHẬN]`**.
- Phần **Tóm tắt** không vượt quá **3 dòng** (tránh biến tóm tắt thành bài văn dài).
- Không dùng lời mở đầu hoa mỹ kiểu *"Kính thưa ban lãnh đạo, trong tuần qua chúng ta đã nỗ lực không ngừng..."*.

## Khi nào dừng và hỏi người
- Người dùng chưa cung cấp bất kỳ ghi chú công việc nào (chỉ nhắn *"viết báo cáo tuần giúp tôi"*).
- Hai ghi chú trong cùng đầu vào **mâu thuẫn trực tiếp về số liệu** (ví dụ đầu ghi `15 hợp đồng`, cuối ghi `19 hợp đồng`) — liệt kê rõ cả 2 con số và dừng hỏi người dùng chốt.
- Đầu vào chứa dữ liệu nhạy cảm mật (bảng lương chi tiết, số tài khoản, mật khẩu) chưa được ẩn danh.

## Checklist tự kiểm
- [ ] Đúng và đủ 5 mục theo thứ tự chuẩn.
- [ ] Phần Tóm tắt gọn trong tối đa 3 dòng.
- [ ] Mọi con số khớp 100% với ghi chú đầu vào.
- [ ] Không có chỗ nào đoán mò; các phần thiếu đã gắn `[CẦN XÁC NHẬN]`.
- [ ] Không còn câu văn sáo rỗng hay lỗi chính tả tiếng Việt.
