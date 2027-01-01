# Mẫu Bảng Kiểm Sơ Bộ Hóa Đơn VAT

## 1. Giả định cấu trúc cột (Sheet gốc `BangKe`, từ dòng 2)
| Cột | Ý nghĩa | Ví dụ (giả định) |
|---|---|---|
| `A` | Ngày lập | `01/01/2027` |
| `B` | Ký hiệu | `1C27TAA` |
| `C` | Số hóa đơn | `00001234` |
| `D` | MST người bán | `0101234567` hoặc `0101234567-001` |
| `E` | Tiền trước thuế | `10000000` |
| `F` | Thuế suất (%) | `0.08` (8%) |
| `G` | Tiền thuế | `800000` |
| `H` | Tổng thanh toán | `10800000` |

## 2. Bộ công thức phụ (đặt từ cột `I` đến `L`, dòng 2)
| Cột | Kiểm tra | Công thức tương thích rộng (Excel & Google Sheets) |
|---|---|---|
| `I` | Trùng hóa đơn | `=COUNTIFS($D$2:$D$500,D2,$B$2:$B$500,B2,$C$2:$C$500,C2)` |
| `J` | MST 10 hoặc 13 số | `=OR(AND(LEN(TRIM(D2))=10,ISNUMBER(--TRIM(D2))),AND(LEN(TRIM(D2))=14,MID(TRIM(D2),11,1)="-"))` |
| `K` | Lệch số học (VNĐ) | `=ABS(E2*F2-G2)+ABS((E2+G2)-H2)` |
| `L` | Nhãn trạng thái | `=IF(OR(B2="",C2="",D2="",NOT(J2),I2>1),"[THIẾU/SAI THÔNG TIN]",IF(K2>2,"[SAI CỘNG TRỪ]",IF(OR(F2=0,F2=0.05,F2=0.08,F2=0.1),"[HỢP LỆ SƠ BỘ]","[CẦN KẾ TOÁN XÁC NHẬN]")))` |

> Lưu ý: dấu phân cách công thức trên máy cài tiếng Việt/châu Âu có thể là `;` thay cho `,`.

## 3. Dòng Checksum tổng (đặt ở dòng kiểm cuối bảng, giả sử dữ liệu dòng 2–500)
| Chỉ tiêu | Công thức |
|---|---|
| Tổng trước thuế | `=SUM(E2:E500)` |
| Tổng tiền thuế | `=SUM(G2:G500)` |
| Tổng thanh toán | `=SUM(H2:H500)` |
| **Checksum lệch** | `=SUM(E2:E500)+SUM(G2:G500)-SUM(H2:H500)` *(phải bằng `0`)* |

## 4. Nhắc nhở cuối bảng
- Toàn bộ kết quả chỉ là **rà soát sơ bộ**, cần **kế toán trưởng** xác nhận tính hợp pháp, nội dung hàng hóa và quy định thuế hiện hành trước khi kê khai.
