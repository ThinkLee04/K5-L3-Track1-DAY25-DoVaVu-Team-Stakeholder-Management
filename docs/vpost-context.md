# Tóm tắt bối cảnh VPOST & Quy trình làm việc song song

Tài liệu này tổng hợp nhanh bài toán **VPOST** (từ Day 15 & Day 21–23) và quy ước làm việc song song qua **branch + Pull Request (PR)** cho hai thành viên (**Đinh Lê Thịnh** và **Nguyễn Thế Văn**).

## 1. Sản phẩm VPOST là gì?

- **Bối cảnh vận hành:** Shop thời trang nữ vận hành **5 Fanpage Facebook** (*Nàng Thơ Boutique, Dịu Mây, Phố Xinh, Thanh Lịch U40, Tự Tin Bigsize*). Hiện nhân viên soạn & đăng bài phải copy từng dòng sản phẩm vào ChatGPT rồi dán sang Facebook.
- **Nhiệm vụ của VPOST:** Đọc bảng tính Excel/CSV sản phẩm (`ma_sp, ten_sp, loai, gia_ban, gia_te, size, mau, chat_lieu, mo_ta, anh, page, prompt`) và xử lý qua **5 bước `T1–T5`**:
  1. `T1` (`check_product`, code): Kiểm thiếu giá/size, giá sai dạng, giá thấp hơn `gia_te × 13.500` hoặc giá sàn page (`540.000đ–675.000đ`), mô tả mâu thuẫn, prompt đòi "chính hãng"/hãng khác hoặc chèn lệnh.
  2. `T2` (`check_stock`, `check_images`, code): Đối chiếu `inventory.csv` giữ lại màu/size còn hàng; kiểm có ≥ 1 ảnh dùng được.
  3. `T3` (AI, JSON): Quyết định `VIẾT` bài hay `ĐÁNH DẤU` dòng lỗi (không bịa).
  4. `T4` (AI): Viết bài nháp đúng giọng/xưng hô (`nàng / bạn / chị`) và giới hạn emoji (`2–3`) theo từng Fanpage.
  5. `T5` (`verify_post`, code): Hậu kiểm giá lệch tối đa 2%, đúng size/màu/chất liệu có trong dòng, chặn cụm cấm & ưu đãi ngoài file.
- **Nguyên tắc kiểm soát (HITL Cao):** Bài viết chỉ đưa vào bảng nháp để nhân viên bấm duyệt rồi hẹn giờ lên Fanpage (`published=false`, huỷ được). AI không tự đăng, không tự định giá, không tự đọc ảnh để đoán đặc tính.

## 2. Số liệu & vấn đề đã biết (Day 21–23)

- **Kết quả đánh giá tĩnh (Day 21):** Trên bộ đề **28 ca** (dataset v1.1 hiện có **31 ca**, thêm `N01–N03` chưa chạy), bản `v2` đạt **24/28 (85,7%)**, `0` lỗi nghiêm trọng (`CF1–CF5`), định dạng `28/28`.
- **Các lỗ hổng còn tồn tại:**
  - Còn 4 ca trượt ở `v2`: `F04/F05` (gắn cờ đúng nhưng sai trường `gia_te` thay vì `gia_ban`), `M03`, `S04`; cộng với nhiễu 1 lần chạy ở `A04`.
  - **Lỗi bịa thuộc tính mềm** ("thoáng mát, ít nhăn, tôn dáng" khi input không ghi, `V01/M02/N02`) mà rubric hiện tại chưa chặn hết.
  - **~68% váy trong catalog đang để trống `chat_lieu`**.
  - Judge cùng họ model chấm `11/11` bài đạt điểm `2,00` (mất khả năng phân biệt).
- **Tuân thủ & bảo mật (Day 22):** Ngành Content creator mức high stakes *Trung bình đến Cao* (`HITL Cao`). Cần hoàn tất hồ sơ **Luật AI Đ.9** (phân loại rủi ro, đối chiếu QĐ 33/2026), **Đ.11** (gắn nhãn nội dung AI) và **NĐ 356/2025 Đ.4** (bảo mật `gia_te`, tồn kho, khóa Fanpage và consent hình ảnh mẫu; không dùng ảnh mẫu sinh AI khi chưa có consent).
- **Lộ trình & kinh tế (Day 23 — Lưu ý về Day 24):**
  - *Lưu ý:* Số liệu trong Day 24 là của đề giả định **ShopViết**, **không phải** số đo thật của VPOST. Ở Day 23, nhóm mới dùng **ước lượng** cho VPOST (~`300đ/bài` gồm `100đ` model + `200đ` hạ tầng, công duyệt `3 phút × 60.000đ/giờ`): Mức 0 lỗ `-65%`, Mức 1 (duyệt 25%) biên ~`48%`, Mức 2 (duyệt 10%) kỳ vọng biên `70%`.
  - **Mục tiêu đề xuất:** Xin **pilot Mức 1 (HITL duyệt 25%, 60 ngày)** trên 5 Fanpage: **Ngày 30** xong tuân thủ Đ.9/Đ.11/NĐ 356 & thu `≥ 300` bài log CS9 thật; **Ngày 45** bộ đề `≥ 500` ca; **Ngày 60** giao bản Mức 1; **Ngày 90** họp cổng xét mở Mức 2.

## 3. Phân công song song & Quy trình Branch → Pull Request (PR)

> **Quy tắc Git bắt buộc:** Mọi thay đổi đều đi qua **nhánh riêng (`branch`) và Pull Request (`PR`) vào nhánh chính (`master`)**, không commit trực tiếp lên `master`. *(Lưu ý: nhánh chính mặc định của repo hiện là `master`; nếu đổi sang `main` trên GitHub thì PR vào `main` tương ứng.)*

| Thành viên | Nhánh làm việc gợi ý | File sở hữu chính (không trùng nhau) | Phần phối hợp trên file chung |
| --- | --- | --- | --- |
| **Đinh Lê Thịnh** *(Trưởng nhóm · AI & Backend)* | `feat/thinh-cp1-cp3` | • [report/team/01-stakeholder.md](../report/team/01-stakeholder.md) (Bài 1)<br>• [report/team/03-ai-team.md](../report/team/03-ai-team.md) (Bài 3) | • Điền dòng của Thịnh ở [02-pitch-ca-nhan.md](../report/working/02-pitch-ca-nhan.md) & [04-diem-ca-nhan.md](../report/working/04-diem-ca-nhan.md)<br>• Điền mục `DinhLeThinh-2A202603953` trong [TEAM.md](../TEAM.md)<br>• Review PR của Văn (nhất là RACI kỹ thuật/kill-switch ở Bài 2) |
| **Nguyễn Thế Văn** *(PM, Eval & Compliance)* | `feat/van-cp2-cp4` | • [report/team/02-pitch-raci.md](../report/team/02-pitch-raci.md) (Bài 2)<br>• [report/team/04-team-health-growth.md](../report/team/04-team-health-growth.md) (Bài 4 — khởi tạo phần Văn) | • Điền dòng của Văn ở [02-pitch-ca-nhan.md](../report/working/02-pitch-ca-nhan.md) & [04-diem-ca-nhan.md](../report/working/04-diem-ca-nhan.md)<br>• Điền mục `NguyenTheVan-2A202603474` trong [TEAM.md](../TEAM.md)<br>• Review PR của Thịnh (Bài 1 & Bài 3 theo [RUBRIC.md](../RUBRIC.md)) |

### Thứ tự mở PR (tránh conflict)
1. **PR #1 (`docs/vpost-setup` → `master`):** Đưa bối cảnh VPOST và bảng phân công này vào nhánh chính trước để cả 2 cùng bám một nguồn.
2. **Song song PR #2 & PR #3 vào `master`:** Sau khi PR #1 đã merge vào `master`, Văn dùng nhánh `feat/van-cp2-cp4` (rebase lên `master` mới) và Thịnh tách nhánh `feat/thinh-cp1-cp3` từ `master` để làm song song rồi cùng mở PR vào `master`. Người merge sau `git pull origin master --rebase` trước khi merge nếu đụng dòng trên file dùng chung (`TEAM.md`, `02-pitch-ca-nhan.md`, `04-diem-ca-nhan.md`).
3. **PR #4 (`chore/final-sync` → `master`):** Sau khi cả 2 PR trên đã merge, dùng điểm của cả Văn và Thịnh trong `04-diem-ca-nhan.md` để tính trung bình, khoảng thấp–cao, chỗ lệch lớn nhất trong `04-team-health-growth.md` và tích checklist ở [README.md](../README.md).
