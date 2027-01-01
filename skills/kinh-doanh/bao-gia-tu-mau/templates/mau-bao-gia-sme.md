# Mẫu Báo Giá Chuẩn SME (`Bản nháp nội bộ`)

## 1. Thông tin chung
- **Mã báo giá:** `[BG-YYYYMMDD-01]` · **Ngày lập:** `[DD/MM/YYYY]`
- **Hiệu lực đến ngày:** `[CẦN BỔ SUNG — ví dụ 15 ngày kể từ ngày lập]`
- **Khách hàng:** `[CẦN BỔ SUNG — Tên công ty / Người liên hệ / SĐT / Email]`
- **Đơn vị báo giá:** `[Tên công ty / MST / Địa chỉ / Người phụ trách]`

## 2. Bảng hạng mục & Công thức kiểm chứng
*(Khi dán vào Excel/Google Sheets, giả sử dữ liệu dòng 2 đến dòng 10; cột `E`=SL, `F`=Đơn giá chưa VAT, `G`=Thành tiền, `H`=VAT%, `I`=Tiền VAT)*

| STT | Mã / Hạng mục | Phạm vi bàn giao | ĐVT | SL (`E`) | Đơn giá chưa VAT (`F`) | Thành tiền (`G`) | VAT% (`H`) | Tiền VAT (`I`) |
|---|---|---|---|---:|---:|---:|---:|---:|
| 1 | `[Mã]` | `[Mô tả ngắn]` | `[ĐVT]` | `[SL]` | `[Giá chuẩn]` | `=E2*F2` | `[0%/8%/10%]` | `=G2*H2` |

| Tổng kết | Công thức Excel / Google Sheets |
|---|---|
| Cộng trước thuế | `=SUM(G2:G10)` |
| Chiết khấu được duyệt *(nếu có)* | `[0 hoặc số tiền đã duyệt]` |
| Cộng tiền thuế VAT | `=SUM(I2:I10)` |
| **Tổng thanh toán** | `=SUM(G2:G10)-ChiếtKhấu+SUM(I2:I10)` |

## 3. Điều kiện thương mại & Giới hạn phạm vi
- **Tiến độ thanh toán:** `[Lấy đúng theo bảng giá nội bộ hoặc ghi CẦN BỔ SUNG]`
- **Thời gian giao hàng / triển khai:** `[CẦN BỔ SUNG]`
- **Bảo hành / hỗ trợ sau bàn giao:** `[CẦN BỔ SUNG]`
- **Ngoài phạm vi báo giá:** `[Nêu rõ hạng mục chưa bao gồm để tránh hiểu nhầm]`

## 4. Điểm cần kiểm tra trước khi gửi khách
- [ ] Đã kiểm lại toàn bộ `[CẦN BỔ SUNG]`.
- [ ] Đã tính lại tổng bằng công thức Excel/Sheets.
- [ ] Quản lý đã duyệt nếu có chiết khấu hoặc điều kiện đặc biệt.
