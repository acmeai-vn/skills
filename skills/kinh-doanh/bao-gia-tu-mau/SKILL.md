---
name: bao-gia-tu-mau
description: "Dùng khi người dùng cần lập bản nháp bảng báo giá B2B hoặc dịch vụ cho khách hàng SME từ bảng giá nội bộ có sẵn và danh sách yêu cầu của khách, kèm công thức cộng dòng/VAT/tổng thanh toán, khối điều kiện hiệu lực và đánh dấu [CẦN BỔ SUNG] cho mọi trường còn thiếu. KHÔNG dùng để tự bịa đơn giá, tự giảm giá hoặc đổi điều khoản bảo hành ngoài bảng giá; KHÔNG dùng để đàm phán pháp lý hay soạn hợp đồng chính thức."
---

# Lập Báo Giá Từ Mẫu (`bao-gia-tu-mau`)

## Mục tiêu
Giúp nhân viên kinh doanh và chủ SME **lập bản nháp báo giá nhất quán, đúng bảng giá nội bộ, không sai phép cộng và không lỡ miệng cam kết vượt thẩm quyền** trước khi quản lý duyệt gửi khách.

## Đầu vào cần có
- **Bảng giá nội bộ chuẩn** (tên hạng mục, mã, đơn vị tính, đơn giá chưa VAT, mức VAT, chính sách chiết khấu/thanh toán được duyệt).
- **Yêu cầu của khách hàng** (tên đơn vị, hạng mục và số lượng cần mua, thời điểm giao hàng mong muốn).
- *(Tùy chọn)* Mẫu báo giá của công ty (mặc định dùng `templates/mau-bao-gia-sme.md`).

## Các bước thực hiện
1. **Đối chiếu từng hạng mục khách hỏi với bảng giá nội bộ:**
   - Hạng mục có sẵn trong bảng giá → lấy đúng mã, đơn vị tính và đơn giá chuẩn.
   - Hạng mục chưa có trong bảng giá hoặc số lượng chưa rõ → **tuyệt đối không đoán giá**, ghi thẳng **`[CẦN BỔ SUNG]`**.
2. **Xây dựng bảng chi tiết theo `templates/mau-bao-gia-sme.md`:**
   - Đủ cột: `STT | Mã/Hạng mục | Mô tả phạm vi | ĐVT | SL | Đơn giá (chưa VAT) | Thành tiền | VAT (%) | Tiền VAT`.
   - Kèm **công thức Excel/Google Sheets** ở dòng tổng cộng (`Tạm tính`, `Chiết khấu được duyệt`, `Tiền thuế VAT`, `Tổng thanh toán`) để người dùng dán kiểm chứng lại số liệu trước khi xuất PDF.
3. **Điền khối điều kiện thương mại chuẩn:** hiệu lực báo giá, tiến độ thanh toán, thời gian giao/triển khai, bảo hành/hỗ trợ và phần **ngoài phạm vi**. Thông tin nào chưa có trong bảng giá chuẩn thì ghi `[CẦN BỔ SUNG]`.
4. **Thêm mục Kiểm soát thẩm quyền trước khi gửi:** liệt kê các điểm cần quản lý duyệt (ví dụ: yêu cầu giảm giá, thay đổi tiến độ thanh toán, mục `[CẦN BỔ SUNG]`).

## Mẫu đầu ra
Xem chi tiết tại [`templates/mau-bao-gia-sme.md`](templates/mau-bao-gia-sme.md):
- Phần 1: Thông tin báo giá & Khách hàng.
- Phần 2: Bảng hạng mục + dòng công thức Excel/Sheets đối khớp tổng.
- Phần 3: Điều kiện hiệu lực, thanh toán, giao hàng & ngoài phạm vi.
- Phần 4: Danh sách `[CẦN BỔ SUNG]` & điểm chờ quản lý duyệt.

## Luật cứng
- **Cấm tự bịa đơn giá** cho bất kỳ hạng mục nào không có trong bảng giá người dùng cung cấp.
- **Cấm tự ý giảm giá, tặng kèm miễn phí hoặc sửa điều khoản thanh toán/bảo hành** ngoài khung được phép.
- Mọi trường thông tin còn thiếu (email khách, MST, thời hạn giao hàng, đơn giá hạng mục tùy chỉnh) phải ghi **`[CẦN BỔ SUNG]`**.
- Luôn xuất kèm **công thức kiểm lại tổng tiền** (không chỉ tự tính nhẩm rồi bảo người dùng gửi ngay).
- Ghi rõ bản xuất ra là **bản nháp nội bộ**, cần người có thẩm quyền rà soát trước khi gửi khách.

## Khi nào dừng và hỏi người
- Người dùng chưa đưa bảng giá nội bộ mà yêu cầu *"ước lượng đại giá thị trường lập báo giá gửi khách luôn"* — dừng lại từ chối bịa giá và đề nghị cung cấp bảng giá chuẩn (hoặc tạo khung mẫu có chỗ `[CẦN BỔ SUNG]`).
- Khách hàng đòi chiết khấu vượt khung hoặc thay đổi điều khoản thanh toán công nợ — dừng đánh dấu **`[CẦN QUẢN LÝ DUYỆT]`**, không tự chốt trong báo giá.
- Người dùng nhờ soạn/sửa điều khoản pháp lý phạt vi phạm hợp đồng — chuyển sang `tom-tat-hop-dong` (nếu đọc hợp đồng có sẵn) hoặc đề nghị luật sư duyệt.

## Checklist tự kiểm
- [ ] Mọi đơn giá khớp 100% bảng giá nội bộ đầu vào.
- [ ] Hạng mục/thông tin thiếu được đánh dấu `[CẦN BỔ SUNG]`.
- [ ] Không tự ý chiết khấu hay cam kết ngoài thẩm quyền.
- [ ] Có công thức Excel/Sheets kiểm tra lại `Tạm tính + VAT = Tổng cộng`.
- [ ] Có khối điều kiện hiệu lực và phạm vi công việc rõ ràng.
