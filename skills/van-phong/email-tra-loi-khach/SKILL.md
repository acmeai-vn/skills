---
name: email-tra-loi-khach
description: "Dùng khi người dùng cần soạn email phản hồi khách hàng bằng tiếng Việt (giải đáp thắc mắc, xác nhận yêu cầu, hẹn lịch trao đổi, báo tiến độ, xin lỗi vì chậm trễ đã được xác nhận) theo giọng văn lịch sự, gọn gàng và đúng Style Card. KHÔNG dùng để tự cam kết giảm giá/hoàn tiền/bồi thường, KHÔNG dùng cho văn bản pháp lý/công văn khiếu nại chính thức, và KHÔNG dùng để viết báo cáo tuần hoặc biên bản họp nội bộ."
---

# Email Trả Lời Khách Hàng (`email-tra-loi-khach`)

## Mục tiêu
Soạn bản nháp email trả lời khách hàng bằng tiếng Việt **lịch sự, ngắn gọn, đi thẳng vào giải pháp** theo đúng Style Card của công ty — đảm bảo không mắc lỗi giọng văn máy móc và không bao giờ tự hứa vượt thẩm quyền.

## Đầu vào cần có
- Nội dung email / câu hỏi của khách hàng (đã ẩn thông tin nhạy cảm nếu có).
- **Thông tin/hướng xử lý chính thức** mà người dùng muốn trả lời (ý chính, mốc thời gian được phép hẹn, người liên hệ).
- *(Tùy chọn)* Style Card riêng tại `templates/style-card-email.md` (xưng hô, chữ ký).

## Các bước thực hiện
1. **Xác định ý định email của khách:** Hỏi thông tin, xác nhận đơn/lịch, phản ánh sự cố, hay yêu cầu giảm giá/hoàn tiền/điều khoản đặc biệt.
2. **Kiểm tra ranh giới thẩm quyền:** Nếu khách đòi **giảm giá, hoàn tiền, bồi thường, miễn phạt, đổi điều khoản hợp đồng hoặc giao gấp** mà đầu vào của người dùng **chưa chốt**, **dừng lại hoặc giữ chỗ `[CẦN SẾP DUYỆT]`** — tuyệt đối không tự đồng ý.
3. **Áp dụng Style Card (`templates/style-card-email.md`):**
   - Tiêu đề (`Subject`) rõ nội dung, không phóng đại.
   - Mở đầu ngắn gọn, tự nhiên (tránh câu dịch máy *"Hy vọng email này tìm đến anh/chị trong tình trạng tốt đẹp"*).
   - Thân bài đi thẳng vào câu trả lời, chia gạch đầu dòng nếu có từ 2 ý trở lên.
   - Chốt rõ **bước tiếp theo** (ai làm gì, trước khi nào nếu có).
4. **Chạy Checklist tự kiểm** trước khi xuất bản nháp.

## Mẫu đầu ra

```text
Tiêu đề: [Ngắn gọn, đúng việc]

Chào anh/chị [Tên khách / [Tên]],

[1 câu xác nhận đã nhận thông tin / đi thẳng vào nội dung chính]

[Câu trả lời cụ thể — chia gạch đầu dòng nếu >= 2 ý]

[Bước tiếp theo rõ ràng]

Trân trọng,
[Tên người gửi / [Chức danh]]
[Thông tin liên hệ]
```

*(Nếu có thông tin còn thiếu cần xác nhận nội bộ trước khi bấm gửi, thêm 1 khối tách riêng bên dưới: `Lưu ý kiểm tra trước khi gửi: ...`)*

## Luật cứng
- **Tuyệt đối không tự cam kết giảm giá, hoàn tiền, bồi thường, bảo hành ngoài quy định hay ngày giao hàng** khi đầu vào chưa cho phép.
- **Không dùng câu mở đầu/kết dịch máy sáo rỗng** (ví dụ: *"Hy vọng email này đến với bạn thật tốt đẹp"*, *"Rất mong nhận được phản hồi sớm từ quý khách hàng đáng kính"*).
- **Không bịa chính sách, bảng giá, thông số kỹ thuật hay lý do trễ hẹn** không có trong đầu vào.
- Mọi chỗ còn chờ sếp duyệt hoặc thiếu thông tin phải gắn **`[CẦN XÁC NHẬN]`** để người gửi không vô tình bấm gửi nhầm.
- Giữ độ dài gọn (thông thường `80–180` từ) để khách đọc nhanh trên điện thoại.

## Khi nào dừng và hỏi người
- Khách yêu cầu xử lý **khiếu nại tài chính, bồi thường, hoàn tiền hoặc hủy hợp đồng** nhưng người dùng chưa đưa phương án được duyệt.
- Email khách có nội dung gay gắt cần cân nhắc pháp lý — chỉ gợi ý bản nháp trung tính để giữ thiện chí và nhắc quản lý/pháp chế rà trước khi gửi.
- Đầu vào chưa rõ cách xưng hô (`anh/chị`, `bạn`, `quý công ty`) và nội dung thiếu thông tin cốt lõi để trả lời.

## Checklist tự kiểm
- [ ] Không có cam kết giá, hoàn tiền, bồi thường hay mốc giao hàng tự bịa.
- [ ] Giọng văn tự nhiên, lịch sự, không mùi dịch máy.
- [ ] Đúng cấu trúc: Tiêu đề → Chào → Trả lời chính → Bước tiếp theo → Chữ ký.
- [ ] Các chỗ thiếu đã đánh dấu `[CẦN XÁC NHẬN]`.
- [ ] Đã đọc lướt gọn trong dưới 30 giây.
