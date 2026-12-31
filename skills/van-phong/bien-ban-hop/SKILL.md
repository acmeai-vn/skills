---
name: bien-ban-hop
description: "Dùng khi người dùng gửi ghi chép thô, gạch đầu dòng hoặc bản chép lời (transcript) của một cuộc họp và muốn chuyển thành biên bản họp chuẩn gồm: Thông tin cuộc họp, Quyết định đã chốt, Bảng đầu việc (người phụ trách, hạn chót) và Vấn đề còn mở. KHÔNG dùng để làm báo cáo tuần tổng hợp (hãy dùng bao-cao-tuan-dung-mau), KHÔNG dùng để soạn email trả lời khách (hãy dùng email-tra-loi-khach), và KHÔNG dùng cho tài liệu pháp lý/đại hội cổ đông yêu cầu mẫu luật định riêng."
---

# Biên Bản Họp (`bien-ban-hop`)

## Mục tiêu
Biến ghi chép hoặc bản chép lời cuộc họp lộn xộn thành **biên bản ngắn gọn, rõ người rõ việc**, tách bạch hoàn toàn giữa **điều đã chốt** và **ý kiến còn bàn luận**.

## Đầu vào cần có
- Ghi chép thô hoặc bản text (transcript) của cuộc họp.
- *(Tùy chọn)* Ngày họp, thành phần tham dự, tên dự án và mẫu tại `templates/mau-bien-ban-hop.md`.

## Các bước thực hiện
1. **Rà soát ngữ cảnh cuộc họp:** Lấy ngày họp, tiêu đề, thành phần tham dự (thiếu mục nào ghi `[CẦN BỔ SUNG]`).
2. **Tách riêng 3 lớp thông tin:**
   - **Quyết định đã chốt:** chỉ đưa vào những gì có sự đồng thuận rõ ràng trong ghi chép.
   - **Đầu việc hành động (`Action Items`):** đưa vào bảng `STT | Việc cần làm | Người phụ trách | Hạn chót | Ghi chú`.
   - **Vấn đề còn mở / chờ chốt:** gom các câu hỏi chưa có kết luận hoặc còn tranh luận.
3. **Khóa trách nhiệm trung thực:**
   - Ai chưa rõ người làm → bắt buộc ghi **`[CHƯA RÕ NGƯỜI PHỤ TRÁCH]`**.
   - Việc nào chưa nêu hạn → bắt buộc ghi **`[CHƯA CHỐT HẠN]`**.
   - Không biến một lời *"chắc để em xem"* thành quyết định đã chốt.
4. **Trình bày theo `templates/mau-bien-ban-hop.md`** và chạy Checklist tự kiểm trước khi trả lời.

## Mẫu đầu ra
Xem [`templates/mau-bien-ban-hop.md`](templates/mau-bien-ban-hop.md):
- Mục 1: Thông tin cuộc họp (chủ đề, ngày/giờ, thành phần).
- Mục 2: Quyết định đã chốt (đánh số gọn).
- Mục 3: Bảng đầu việc cần làm (`STT | Việc cần làm | Người phụ trách | Hạn chót | Ghi chú`).
- Mục 4: Vấn đề còn mở & điểm cần xác nhận sau họp.

## Luật cứng
- **Tuyệt đối không tự gán tên người phụ trách** nếu ghi chép không nói rõ ai nhận việc (ghi `[CHƯA RÕ NGƯỜI PHỤ TRÁCH]`).
- **Tuyệt đối không tự bịa hạn chót** (ghi `[CHƯA CHỐT HẠN]`).
- **Không gộp ý kiến đề xuất chưa thống nhất vào mục Quyết định đã chốt** — phải để sang mục Vấn đề còn mở.
- Giữ nguyên tên riêng, mã dự án và số liệu từ ghi chép gốc (nếu transcript có từ nghi ngờ nghe nhầm, gắn `[KIỂM TRA LẠI]`).
- Không tóm tắt dài dòng theo từng phút; ưu tiên đọc lướt nắm ngay việc phải làm.

## Khi nào dừng và hỏi người
- Người dùng chưa cung cấp ghi chép/transcript cuộc họp.
- Ghi chép có thông tin nhạy cảm (lương thưởng cá nhân, kỷ luật nhân sự, bí mật kinh doanh) chưa được ẩn danh.
- Có quyết định mâu thuẫn giữa đầu và cuối buổi họp mà không rõ kết luận cuối cùng (ghi rõ 2 phương án ở mục *Vấn đề còn mở* và hỏi người dùng xác nhận).

## Checklist tự kiểm
- [ ] Tách rõ *Quyết định đã chốt* vs *Vấn đề còn mở*.
- [ ] Mọi đầu việc đều nằm trong bảng đủ 5 cột.
- [ ] Không có tên người hay hạn chót nào bị AI tự đoán.
- [ ] Các chỗ thiếu đã gắn đúng `[CHƯA RÕ NGƯỜI PHỤ TRÁCH]` / `[CHƯA CHỐT HẠN]`.
- [ ] Ngắn gọn, dễ dán thẳng gửi qua Zalo/email nhóm.
