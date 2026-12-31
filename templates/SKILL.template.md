---
name: ten-skill-kebab-case
description: Mô tả rõ KHI NÀO DÙNG skill này (các tình huống, loại file, yêu cầu cụ thể) và KHI NÀO KHÔNG DÙNG. Tối đa 1.024 ký tự.
---

# Tên Skill (Tiếng Việt rõ ràng)

## Mục tiêu
Một đến hai câu mô tả kết quả cuối cùng phải đạt được và tiêu chí hoàn thành.

## Đầu vào cần có
- Loại file / dữ liệu đầu vào (ví dụ: ghi chú thô, bảng CSV, biểu mẫu `.docx`).
- Thông tin bắt buộc người dùng cần cung cấp nếu thiếu.

## Các bước thực hiện
1. Kiểm tra đầu vào: nếu thiếu trường bắt buộc hoặc dữ liệu mâu thuẫn, dừng lại và hỏi người dùng.
2. Áp dụng đúng biểu mẫu / quy tắc tại `templates/` (nếu có).
3. Xử lý dữ liệu và trình bày kết quả theo mục **Mẫu đầu ra**.
4. Chạy **Checklist tự kiểm** trước khi trả lời.

## Mẫu đầu ra
```text
(Đặt cấu trúc đầu ra chuẩn: tiêu đề, mục, bảng, định dạng ngày tháng, đơn vị tiền tệ...)
```

## Luật cứng
- Không tự bịa số liệu, tên khách hàng, ngày tháng hay điều khoản không có trong đầu vào.
- Giữ nguyên đơn vị, dấu phẩy/chấm thập phân và định dạng theo chuẩn công ty.
- Các quy tắc cấm riêng của nghiệp vụ (mỗi lỗi thực tế chỉ thêm 1 luật ngắn gọn).

## Khi nào dừng và hỏi người
- Thiếu dữ liệu quan trọng không thể suy đoán an toàn.
- Dữ liệu chứa thông tin nhạy cảm (mật khẩu, số tài khoản, hợp đồng gốc chưa ẩn danh) mà người dùng chưa xác nhận.
- Yêu cầu nằm ngoài phạm vi skill này.

## Checklist tự kiểm
- [ ] Đủ tất cả các mục trong **Mẫu đầu ra**.
- [ ] Mọi con số đều đối chiếu khớp với đầu vào.
- [ ] Không có câu văn chung chung, không sai giọng điệu quy định.
- [ ] Đã đánh dấu rõ chỗ nào `[CẦN XÁC NHẬN]` nếu đầu vào chưa rõ.
