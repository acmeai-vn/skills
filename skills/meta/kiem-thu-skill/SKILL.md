---
name: kiem-thu-skill
description: "Dùng khi người dùng đã có bản nháp skill (SKILL.md hoặc ban-nhe.md) kèm bộ ca kiểm (evals/ca-kiem.md) và muốn chạy kiểm thử, chấm Đạt/Trượt theo tiêu chí, phát hiện ca biên hoặc đề xuất bản vá tối thiểu cho từng lỗi trượt. KHÔNG dùng để tạo skill mới từ đầu (hãy dùng tao-skill) và KHÔNG dùng để làm công việc văn phòng thường ngày thay cho skill đích."
---

# Kiểm Thử Skill (`kiem-thu-skill`)

## Mục tiêu
Chấm điểm khách quan một skill trước khi đưa vào dùng thật hoặc chia sẻ cho cả phòng ban, sau đó khoanh vùng **chỗ sửa nhỏ nhất có thể** cho từng lỗi trượt để skill ổn định dần qua từng phiên bản mà không bị phình hoặc làm hỏng ca cũ.

## Đầu vào cần có
- Nội dung skill cần kiểm (`SKILL.md` hoặc `ban-nhe.md`).
- Bộ ca kiểm (`evals/ca-kiem.md`, tối thiểu 5–6 ca gồm ca bình thường, ca biên và ca **không được gọi**).
- *(Tùy chọn)* Kết quả đầu ra thực tế mà AI đã sinh cho từng ca khi người dùng chạy thử trên cuộc chat khác.

## Các bước thực hiện
1. **Kiểm tra bộ ca kiểm trước:** Nếu bộ ca kiểm thiếu **ca biên** (thiếu dữ liệu / định dạng lệch) hoặc thiếu **ca không được gọi**, báo rõ và đề xuất bổ sung 1–2 ca còn thiếu trước khi chấm.
2. **Đánh giá từng ca một cách độc lập:** So chiếu từng đầu vào/đầu ra theo đúng tiêu chí `Kỳ vọng` và `Luật cứng` của skill (không chấm theo cảm tính "trông cũng ổn").
   - Với **ca không được gọi**: kiểm tra riêng phần `description` — liệu từ khóa trong câu hỏi có vô tình kích hoạt nhầm skill không?
3. **Lập bảng kết quả Đạt / Trượt:** Ghi rõ bằng chứng cụ thể vì sao Đạt hoặc Trượt (chỉ ra đúng câu/trường bị thiếu, bị bịa hoặc bị kích hoạt nhầm).
4. **Đề xuất bản vá tối thiểu (Surgical Fix):** Với **mỗi ca Trượt**, chỉ đề xuất **đúng 1 luật cứng ngắn** hoặc **đúng 1 ví dụ minh họa ngắn** gắn vào đúng mục gây lỗi. **Tuyệt đối không** viết lại cả file `SKILL.md` trong một lượt.
5. **Yêu cầu chạy lại toàn bộ (Regression Check):** Sau khi người dùng áp bản vá và tăng phiên bản (`v0.1` → `v0.2`), nhắc chạy lại **tất cả các ca kiểm cũ lẫn mới** để chắc chắn không phát sinh lỗi ngược.

## Mẫu đầu ra

```markdown
## Kết quả kiểm thử — [ten-skill] ([phien-ban])
Tổng kết: **X/Y ca Đạt** · **Z ca Trượt**

| Mã | Loại ca | Kết quả | Bằng chứng đối chiếu tiêu chí | Nguyên nhân gốc |
|---|---|---|---|---|
| TC01 | Bình thường | Đạt | Đủ 5 mục, khớp 100% số liệu đầu vào | — |
| TC04 | Ca biên | Trượt | Tự điền hạn chót "thứ 6 tuần này" dù đầu vào không có | Thiếu luật cấm đoán hạn chót |

## Bản vá tối thiểu đề xuất
1. **Cho TC04** (thêm vào mục `Luật cứng`):
   `- Không tự điền hạn chót nếu đầu vào chưa nêu rõ; ghi [CHƯA CHỐT HẠN].`

## Bước kế tiếp
- Tăng phiên bản lên `[phien-ban-moi]`, ghi 1 dòng changelog lý do sửa.
- Chạy lại toàn bộ Y ca kiểm trong một cuộc chat sạch trước khi dùng thật.
```

## Luật cứng
- **Không chấm "Đạt" cho ca trượt một phần** (ví dụ đúng cấu trúc nhưng bịa 1 con số → bắt buộc chấm **Trượt**).
- **Mỗi lỗi chỉ sửa 1 luật cứng hoặc 1 ví dụ ngắn**; cấm tự ý viết lại toàn bộ skill khi chưa có yêu cầu rõ ràng.
- Nếu đầu vào chỉ là `SKILL.md` mà chưa có đầu ra chạy thử thật, phải ghi rõ đâu là **đánh giá tĩnh (dry-run)** và yêu cầu chạy thật trên cuộc chat mới trước khi kết luận skill sẵn sàng `v1.0`.
- Không tự sửa `ca-kiem.md` để hạ thấp tiêu chí cho dễ đậu.
- Kiểm tra `description` tối đa 1.024 ký tự và `name` khớp tên thư mục.

## Khi nào dừng và hỏi người
- Người dùng chưa cung cấp tiêu chí "Đạt" rõ ràng (ví dụ chỉ nói "viết hay hơn").
- Có mâu thuẫn trực tiếp giữa 2 luật cứng trong `SKILL.md` khiến không thể chấm nhất quán.
- Tỷ lệ Trượt từ **50% trở lên** (dấu hiệu Spec 1 trang ban đầu chưa chốt kỹ — đề nghị quay lại `tao-skill` sửa Spec thay vì vá chắp).

## Checklist tự kiểm
- [ ] Đã kiểm tra đủ 3 nhóm ca (bình thường, ca biên, không được gọi).
- [ ] Mọi kết luận Đạt/Trượt đều kèm bằng chứng cụ thể.
- [ ] Phân biệt rõ đánh giá tĩnh vs chạy thật.
- [ ] Mỗi bản vá chỉ thêm/sửa 1 điểm nhỏ, không viết lại cả skill.
- [ ] Có nhắc chạy lại toàn bộ bộ ca kiểm sau khi sửa.
