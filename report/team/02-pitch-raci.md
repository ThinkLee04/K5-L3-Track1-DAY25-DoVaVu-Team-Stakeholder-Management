# Bài 2 · Pitch kết luận trước và RACI (VPOST)

> Phụ trách: **Nguyễn Thế Văn** (đối chiếu nhất quán với Bài 1 & Bài 3 của **Đinh Lê Thịnh**). Số liệu từ Day 21–23; không dùng số liệu giả định ShopViết ở Day 24.

## Stakeholder chính

- **Người / vai trò:** **Chủ shop** (Champion 1 — người có quyền duyệt phạm vi pilot 5 Fanpage, ngân sách hạ tầng và quyết định dùng chính thức).
- **Mối lo chính:** Lo ngại AI tự ý bịa đặc tính vải ("thoáng mát, ít nhăn"), sai giá bán hoặc để lộ bảng giá nhập (`gia_te`) gây khiếu nại đổi trả, mất uy tín 5 Fanpage, trong khi chi phí thực tế chưa được đo kiểm chứng.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề xuất **Chủ shop phê duyệt chạy pilot VPOST Mức 1 (HITL duyệt 25%) trong 60 ngày trên cả 5 Fanpage thời trang nữ**, bàn giao bản Mức 1 ổn định vào **Ngày 60**, giữ nguyên quy tắc chỉ lên lịch bài nháp hẹn giờ huỷ được (`published=false`) sau khi nhân viên bấm duyệt.
- **Lý do:**
  1. **Giảm copy-paste thủ công nhưng khóa lỗi cứng bằng code:** Thay vì dán từng dòng sản phẩm sang ChatGPT, VPOST chạy qua 5 lớp `T1–T5` (code tự chặn giá thấp hơn `gia_te × 13.500` hoặc giá sàn page, lọc màu/size hết hàng theo `inventory.csv`, chặn cụm cấm freeship/hàng hiệu) trước khi nhân viên duyệt.
  2. **Thử nghiệm gọn, giới hạn chi phí & rủi ro:** Chi phí AI + hạ tầng **ước lượng ~300đ/bài** (`~90–150 nghìn đồng` cho 300–500 bài thử, chưa tính công duyệt) và chạy gọn trên 5 Fanpage nội bộ kèm điều kiện dừng sớm rõ ràng.
- **Bằng chứng & kế hoạch đo:**
  - *Đã đo (Day 21):* Trên bộ đề tĩnh 28 ca, bản `v2` đạt **24/28 (85,7%)**, `0` lỗi nghiêm trọng (`CF1–CF5`), định dạng `28/28`, xử lý xong lỗi vượt emoji và sai xưng hô 5 page (`nàng / bạn / chị`). Còn 4 ca trượt (`F04/F05` gắn cờ nhầm `gia_te`, `M03`, `S04`) và lỗ hổng bịa thuộc tính mềm (`N02/V02`).
  - *Kế hoạch đo số chưa có:* Trước **Ngày 30**, nhóm thu log thực tế trên **≥ 300 bài tại 5 Fanpage** để đo thật chi phí/giá trị mỗi bài (CS9), thời gian duyệt (`mục tiêu ≤ 3 phút/bài`) và tỷ lệ phải sửa dữ kiện (`mục tiêu < 10%`); trước **Ngày 45** mở rộng bộ đề `31 → ≥ 500 ca` chạy lặp 3 lần chống nhiễu.
- **Việc cần quyết định:** Xin **Chủ shop** phê duyệt phạm vi pilot 60 ngày trên 5 Fanpage (kèm ngưỡng dừng sớm Ngày 30/60/90) và cho phép Admin Meta BM cấp quyền kết nối tối thiểu (`published=false`) trước Ngày 0.

**Phản biện có khả năng gặp:** "Khoảng 68% váy trong catalog đang trống cột chất liệu (`chat_lieu`) và AI từng bịa các tính từ như 'thoáng mát, ít nhăn' (ca `V01, M02` Day 21) — nếu lên 5 Fanpage rồi khách khiếu nại đổi trả thì xử lý sao?"

**Câu trả lời:** Trước khi chạy rộng trên 5 Fanpage (Tuần 1), team bổ sung danh sách chặn thuộc tính mềm ngoài input vào code `verify_post` (`T5`) và phối hợp nhân viên soạn bài/người nhập liệu chốt quy ước cho dòng trống `chat_lieu`. Trong pilot Mức 1, 100% dòng `ĐÁNH DẤU` và 20% mẫu bài `VIẾT` + 2% ca gài bẫy được nhân viên đối chiếu dữ kiện gốc trước khi hẹn giờ (`published=false`, huỷ được); nếu phát sinh lỗi nghiêm trọng `CF1–CF5` hoặc tại cổng Ngày 90 tỷ lệ sửa `≥ 10%` / có `≥ 1` ca bịa thuộc tính mềm, **Thịnh (A kỹ thuật)** tạm dừng hệ thống ngay và lùi về Mức 0 (duyệt 100%).

## RACI · 6 dòng

*Quy ước:* **R** = Thực hiện · **A** = Chịu trách nhiệm cuối (mỗi dòng đúng 1 A là người; AI không là A) · **C** = Tham vấn trước · **I** = Thông báo sau. Việc nội bộ giao cho 2 thành viên trong team (Thịnh & Văn) giữ R/A; Chủ shop chỉ là A ở quyết định dùng chính thức thuộc thẩm quyền của mình (đã xác nhận phân công này).

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| 1. Sửa bộ lọc `gia_te`, chặn bịa thuộc tính mềm (`T1–T5`) & mở bộ đề `31 → ≥ 500` ca | Thịnh, Văn | **Thịnh** *(AI & Backend)* | Nhân viên soạn & đăng bài, Người nhập bảng SP/tồn kho | Trưởng vận hành Fanpage |
| 2. Hoàn thiện hồ sơ Luật AI Đ.9/Đ.11 & bảo mật `gia_te`/consent ảnh (NĐ 356/2025 Đ.4) | Văn | **Văn** *(PM & Compliance)* | Admin Meta BM, Chủ shop | Thịnh, Nhân viên soạn & đăng bài |
| 3. Chạy pilot Mức 1 trên 5 Fanpage & thu log HITL/chi phí thật CS9 (`≥ 300` bài) | Văn, Thịnh | **Văn** *(PM & Eval)* | Trưởng vận hành Fanpage, Nhân viên soạn & đăng bài | Chủ shop |
| 4. Tổng hợp báo cáo mốc 30/60/90 ngày & lập hồ sơ đề xuất cổng Mức 2 | Văn | **Thịnh** *(Trưởng nhóm)* | Trưởng vận hành Fanpage, Nhân viên soạn & đăng bài | Chủ shop, Admin Meta BM |
| 5. **Tạm dừng hệ thống** khi có lỗi nghiêm trọng (`CF1–CF5`, sai giá/tồn, lộ `gia_te`) | Thịnh | **Thịnh** *(AI & Backend)* | Văn, Admin Meta BM | Trưởng vận hành Fanpage, Nhân viên soạn & đăng bài, Chủ shop |
| 6. **Xin quyết định dùng chính thức** (mở rộng Mức 1 → Mức 2 cho 5 Fanpage) | Văn, Thịnh *(lập hồ sơ)* | **Chủ shop** *(đã xác nhận thẩm quyền)* | Trưởng vận hành Fanpage, Admin Meta BM, Nhân viên soạn & đăng bài | Người nhập bảng SP/tồn kho, Khách hàng *(qua nhãn AI Đ.11)* |

Pitch cá nhân 3 câu cho stakeholder khác được ghi tại: [phiếu nháp cá nhân](../working/02-pitch-ca-nhan.md).
