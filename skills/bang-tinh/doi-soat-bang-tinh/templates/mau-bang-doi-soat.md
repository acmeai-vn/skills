# MẪU THIẾT KẾ ĐỐI SOÁT BẢNG TÍNH — [Bảng A] vs [Bảng B]

## 1. Giả định cấu trúc & Khóa đối chiếu
- **Nền tảng:** [Excel 365 / Excel cũ / Google Sheets]
- **Bảng A (`Sheet_A`):** Khóa `[Cột]` · Giá trị `[Cột]` · Khoảng dòng `[VD: 2..500]`
- **Bảng B (`Sheet_B`):** Khóa `[Cột]` · Giá trị `[Cột]` · Khoảng dòng `[VD: 2..500]`
- **Công thức chuẩn hóa khóa phụ (đặt ở cột phụ):**
  ```excel
  =TRIM(UPPER(TEXT(A2,"@")))
  ```

## 2. Bộ công thức đối soát (đặt trên sheet riêng `DoiSoat`)
| Cột | Ý nghĩa | Công thức mẫu (sửa đúng chữ cái cột) |
|---|---|---|
| `A` | Khóa chuẩn hóa | Danh sách khóa duy nhất (`UNIQUE` hoặc copy gộp + Remove Duplicates) |
| `B` | Số lần lặp ở Bảng A | `=COUNTIFS(Sheet_A!$Z$2:$Z$500, A2)` |
| `C` | Số lần lặp ở Bảng B | `=COUNTIFS(Sheet_B!$Z$2:$Z$500, A2)` |
| `D` | Tổng tiền Bảng A | `=SUMIFS(Sheet_A!$C$2:$C$500, Sheet_A!$Z$2:$Z$500, A2)` |
| `E` | Tổng tiền Bảng B | `=SUMIFS(Sheet_B!$C$2:$C$500, Sheet_B!$Z$2:$Z$500, A2)` |
| `F` | Chênh lệch (`A - B`) | `=D2-E2` |
| `G` | Trạng thái | `=IF(OR(B2>1,C2>1),"[TRÙNG MÃ]",IF(B2=0,"[CHỈ CÓ BẢNG B]",IF(C2=0,"[CHỈ CÓ BẢNG A]",IF(ABS(F2)>0,"[LỆCH SỐ TIỀN]","KHỚP"))))` |

## 3. Dòng kiểm tra chéo (`checksum`)
- Tổng Bảng A (`D1`): `=SUM(D2:D1000)`
- Tổng Bảng B (`E1`): `=SUM(E2:E1000)`
- Tổng chênh lệch (`F1`): `=SUM(F2:F1000)`
- **Kiểm tra (`G1`):** `=IF(ABS((D1-E1)-F1)<0.01,"CHECKSUM OK","CẢNH BÁO LỆCH TỔNG")`

## 4. Bảng chênh lệch mẫu *(chỉ điền khi đầu vào `<= 50` dòng đã ẩn danh)*
| Mã khóa | Tiền Bảng A | Tiền Bảng B | Chênh lệch | Nhãn trạng thái |
|---|---:|---:|---:|---|
| `[MÃ_MẪU]` | `0` | `0` | `0` | `KHỚP` |
