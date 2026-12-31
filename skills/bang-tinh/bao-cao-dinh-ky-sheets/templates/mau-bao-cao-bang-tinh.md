# TÓM TẮT ĐIỀU HÀNH ĐỊNH KỲ — [Kỳ báo cáo: Tuần / Tháng / Quý]

- **Nguồn dữ liệu:** [Tên sheet / bảng tổng hợp]
- **Đơn vị tiền tệ / đo lường:** [VNĐ / triệu đồng / đơn hàng / `[CẦN XÁC NHẬN]`]

## 1. Tổng quan điều hành (tối đa 3 dòng)
- [Chỉ số trọng tâm nhất kèm số gốc và so sánh kỳ trước nếu có]
- [Điểm bất thường đáng chú ý nhất]
- [Việc ưu tiên cần kiểm tra / quyết định ngay]

## 2. Bảng chỉ số chính
| Chỉ số | Kỳ hiện tại | Kỳ trước / Mục tiêu | Thay đổi | Ghi chú |
|---|---:|---:|---:|---|
| [Tên chỉ số] | [Số gốc] | [Số gốc / `[CẦN XÁC NHẬN]`] | [Giá trị từ sheet] | |

## 3. Điểm bất thường & câu hỏi cần xác minh
- **Hiện tượng:** [Mô tả thuần số liệu từ bảng]
  - *Câu hỏi kiểm tra lại:* [Cần mở sheet chi tiết nào để biết nguyên nhân thật?]

## 4. Gợi ý công thức kiểm chứng / KPI còn thiếu
```excel
# Ví dụ tỷ lệ tăng trưởng an toàn (tránh lỗi chia cho 0):
=IFERROR((B2-C2)/C2, 0)
```
