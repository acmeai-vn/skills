# Danh sách nguồn Skill cộng đồng chọn lọc (`CURATED.md`)

Tài liệu này **chỉ đặt liên kết tham khảo** (không sao chép toàn bộ repo) tới các nguồn uy tín để bạn tìm thêm skill khi cần. Một bộ nhỏ có giấy phép mở rõ ràng (Apache-2.0 / MIT) đã được sao chép nguyên văn vào thư mục [`third-party/`](./third-party/) — xem chi tiết tại [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).

## Nguồn đáng tham khảo

| Repo | Nhóm skill nổi bật | Giấy phép | Ghi chú |
|---|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | Xử lý văn phòng (`docx`, `xlsx`, `pptx`, `pdf`), tạo skill (`skill-creator`), truyền thông nội bộ (`internal-comms`), thiết kế | Apache-2.0 theo từng skill (kiểm tra `LICENSE.txt` bên trong từng thư mục) | Nguồn chính thức của chuẩn Agent Skills; đã chép 5 skill vào `third-party/anthropics-skills/` |
| [obra/superpowers](https://github.com/obra/superpowers) | Quy trình làm việc, làm rõ ý tưởng (`brainstorming`), viết skill (`writing-skills`), kiểm chứng trước khi báo xong (`verification-before-completion`) | MIT | Đã chép 3 skill vào `third-party/obra-superpowers/` |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Hỏi xoáy để chốt yêu cầu (`grilling`), viết tài liệu cho AI (`writing-for-agents`), kỹ thuật phần mềm | MIT | Đã chép 2 skill vào `third-party/mattpocock-skills/` |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | Viết và biên tập nội dung (`copywriting`, `copy-editing`), email, SEO, chiến lược nội dung | MIT | Đã chép 2 skill vào `third-party/coreyhaines31-marketingskills/` |
| [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) | Nguyên tắc tránh lỗi phổ biến khi AI lập trình và suy luận | **Chưa có giấy phép** | **Chỉ đọc tham khảo**, không sao chép vào kho này |

Chuẩn định dạng mở: [agentskills.io](https://agentskills.io)

---

## Checklist an toàn bắt buộc trước khi cài skill bên thứ ba

Skill không chỉ là văn bản hướng dẫn — nhiều skill còn kèm **mã lệnh (`scripts/`)** có thể thực thi trên máy hoặc trong môi trường sandbox của AI. Trước khi cài bất kỳ skill nào từ Internet:

1. **Kiểm tra nguồn gốc:** Tác giả/tổ chức có uy tín, lịch sử cập nhật rõ ràng và link chính thức không?
2. **Kiểm tra giấy phép:** Có file `LICENSE` / `LICENSE.txt` cho phép bạn dùng và chỉnh sửa cho mục đích công việc/thương mại không?
3. **Đọc kỹ thư mục `scripts/` (nếu có):** Không bao giờ chạy skill có script tải mã lạ từ Internet, đọc biến môi trường bí mật, hoặc gửi file nội bộ ra máy chủ bên ngoài.
4. **Cảnh giác prompt injection:** Đọc nhanh toàn bộ `SKILL.md` và `references/` xem có câu lệnh nào ép AI bỏ qua luật bảo mật, tự gửi dữ liệu đi nơi khác hoặc ghi đè hướng dẫn người dùng không.
5. **Không đưa dữ liệu mật vào skill chưa kiểm duyệt:** Thử nghiệm trước trên file giả hoặc dữ liệu đã ẩn danh.
6. **Ghim phiên bản / lưu bản nội bộ:** Khi một skill đã chạy ổn cho công ty, sao chép bản đã kiểm duyệt vào kho nội bộ thay vì tự động kéo bản mới chưa rà soát.
