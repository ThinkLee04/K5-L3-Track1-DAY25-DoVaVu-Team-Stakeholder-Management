# Thông tin nhóm

- **Tên nhóm:** DoVaVu
- **Trưởng nhóm và tài khoản GitHub:** Đinh Lê Thịnh (`ThinkLee04`)
- **Tên dự án, mô tả ngắn và giai đoạn hiện tại:** **VPOST** — Trợ lý AI kiểm tra dữ liệu/tồn kho (`T1–T2`) và soạn nháp bài đăng Facebook (`T3–T5`) cho 5 Fanpage thời trang nữ từ Excel/CSV. Giai đoạn hiện tại: hoàn tất PoC tĩnh (`v2` đạt `24/28 = 85,7%` ở Day 21), chuẩn bị xin chạy **pilot Mức 1 (HITL duyệt 25%, giao ngày 60)** theo lộ trình Day 23. Xem chi tiết tại [Tóm tắt bối cảnh VPOST](docs/vpost-context.md).
- **Link repo chung của nhóm:** https://github.com/ThinkLee04/K5-L3-Track1-DAY25-DoVaVu-Team-Stakeholder-Management

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công (làm trên nhánh riêng rồi PR vào `master`) |
| ---: | --- | --- | --- | --- |
| 1 | Đinh Lê Thịnh | 2A202603953 | Trưởng nhóm · AI & Backend Engineer | Nhánh `feat/thinh-cp1-cp3`: chủ trì **Bài 1** (`01-stakeholder.md`) và **Bài 3** (`03-ai-team.md`); điền phần Thịnh trong phiếu nháp Bài 2, Bài 4 và `INDIVIDUAL`; review PR của Văn |
| 2 | Nguyễn Thế Văn | 2A202603474 | Thành viên · PM, Eval & Compliance Lead | Nhánh `feat/van-cp2-cp4`: chủ trì **Bài 2** (`02-pitch-raci.md`) và hoàn thiện **Bài 4** (`04-team-health-growth.md`); điền phần Văn trong phiếu nháp Bài 2, Bài 4 và `INDIVIDUAL`; review PR của Thịnh |

## Sử dụng AI

Khai báo theo [quy tắc dùng AI](RULES.md#sử-dụng-ai). Nếu không dùng, ghi "Không dùng".

| Công cụ | Dùng vào việc gì | Nhóm đã kiểm tra thế nào |
| --- | --- | --- |
| Antigravity | Tổng hợp bối cảnh & số liệu VPOST từ các bài lab Day 15, 21, 22, 23 vào [docs/vpost-context.md](docs/vpost-context.md) và chia khung nhiệm vụ cho 2 thành viên | Đối chiếu trực tiếp từng con số (`24/28`, `31` ca v1.1, ~`68%` trống `chat_lieu`, ước lượng `300đ/bài`, lộ trình ngày `30/45/60/90`) với file gốc Day 21–23; không đưa số liệu giả định ShopViết (Day 24) vào VPOST |
| Antigravity (Gemini 4) | Hỗ trợ Văn soạn & rà cấu trúc Bài 2 (`02-pitch-raci.md`) và pitch 3 câu của Văn (`02-pitch-ca-nhan.md`) | Văn tự đối chiếu số liệu Day 21–23, đồng bộ tên stakeholder với Bài 1 của Thịnh và tự soát quy tắc RACI (đúng 1 A là người, ≥ 1 R, tách quyền nội bộ và Chủ shop) |
| Antigravity (Gemini 4) | Hỗ trợ Văn tổng hợp Bài 4 (`04-team-health-growth.md`) từ điểm cá nhân của hai người (`04-diem-ca-nhan.md`) | Văn và Thịnh tự chấm điểm 1–5; Văn tự kiểm phép tính trung bình (`3,0 / 3,0 / 4,0 / 2,5`), chỗ lệch (`2–3`) và khớp vị trí #1 với Bài 3 của Thịnh |
| Claude Code | Soạn Bài 1 (`01-stakeholder.md`): ma trận, thái độ, được/mất, chiến lược | Đối chiếu bối cảnh với [docs/vpost-context.md](docs/vpost-context.md); thái độ và mối lo ghi rõ là giả định, cần hỏi trực tiếp stakeholder để xác minh |
| Claude Code | Soạn Bài 3 (`03-ai-team.md`): kiến trúc, Team Topologies, sơ đồ, thứ tự bổ sung 3 vị trí | Chỉ dùng số liệu có trong `docs/vpost-context.md` (`24/28`, `31` ca, ~`68%` trống `chat_lieu`, mốc Ngày 30/45/60/90); Văn review theo RUBRIC.md |
| Claude Code | Điền dòng của Thịnh ở `02-pitch-ca-nhan.md`, `04-diem-ca-nhan.md` | Điểm Team Health là đánh giá của Thịnh, đã rà lại trước khi merge |

## INDIVIDUAL · Đóng góp cá nhân

Mỗi thành viên tự điền mục của mình sau khi hoàn thành phần việc được giao.

### DinhLeThinh-2A202603953

- Công việc đã làm và phần bài phụ trách: Lập bản đồ stakeholder và chiến lược cho VPOST (Bài 1); thiết kế AI team, loại Team Topologies và thứ tự bổ sung ba vị trí (Bài 3); điền pitch cá nhân và điểm Team Health của Thịnh.
- Bằng chứng đóng góp, chẳng hạn tên file hoặc link commit: `report/team/01-stakeholder.md`, `report/team/03-ai-team.md`, `report/working/02-pitch-ca-nhan.md`, `report/working/04-diem-ca-nhan.md`; nhánh `feat/thinh-cp1-cp3` (PR #2).
- Điều đã học hoặc cách áp dụng vào dự án: Chức vụ cao chưa chắc cần quản lý chặt; xếp theo quyền chặn và mức dùng hằng ngày. Với team hai người, ưu tiên người triển khai tại shop để có log thật trước khi xin mở Mức 2.

### NguyenTheVan-2A202603474

- Công việc đã làm và phần bài phụ trách: Tổng hợp bối cảnh VPOST từ Day 21–23 và thiết lập quy trình nhánh/PR song song; soạn **Bài 2** (Pitch kết luận trước cho Chủ shop, phản biện và bảng RACI 6 dòng); viết pitch cá nhân 3 câu cho Nhân viên soạn & đăng bài; chấm điểm Team Health cá nhân và tổng hợp hoàn thiện **Bài 4** (tính điểm TB/khoảng thấp–cao từ điểm của Văn và Thịnh, phân tích chênh lệch và lập kế hoạch 30 ngày khớp với Bài 3).
- Bằng chứng đóng góp, chẳng hạn tên file hoặc link commit: `docs/vpost-context.md`, `report/team/02-pitch-raci.md`, `report/team/04-team-health-growth.md`, `report/working/02-pitch-ca-nhan.md`, `report/working/04-diem-ca-nhan.md`; nhánh `docs/vpost-setup` (PR #1) và `feat/van-cp2-cp4` (PR #3).
- Điều đã học hoặc cách áp dụng vào dự án: Phân biệt tốc độ sửa code ở local với tốc độ đưa sản phẩm ra vận hành thật ở 5 Fanpage; biết cách đưa phần chưa đo (CS9) vào Pitch bằng kế hoạch đo cụ thể trước Ngày 30 và tách rạch ròi quyền A kỹ thuật (tạm dừng hệ thống) khỏi quyền A của Chủ shop (duyệt dùng chính thức).
