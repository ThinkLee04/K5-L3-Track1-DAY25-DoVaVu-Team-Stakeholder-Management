# Bài 3 · Thiết kế AI team (VPOST)

> Nộp 1 trang gồm sơ đồ team và bảng thứ tự bổ sung.

- **Giai đoạn dự án:** Đã có PoC tĩnh (`v2` đạt `24/28 = 85,7%`, Day 21), chuẩn bị pilot Mức 1 (HITL duyệt 25%, 60 ngày). Mốc: Ngày 30 hoàn tất tuân thủ và thu `≥ 300` bài log thật; Ngày 45 bộ đề `≥ 500` ca; Ngày 60 giao Mức 1; Ngày 90 họp cổng xét Mức 2.
- **Kiến trúc:** **Tập trung** — **lý do:** (1) *Nhu cầu phối hợp:* team chỉ 2 người, cần một cách đánh giá chung cho cả chuỗi `T1–T5` nên không tách vào từng Fanpage. (2) *Lợi ích:* một người giữ bộ đề và rubric thì kết quả giữa các page so sánh được, quyết định dừng hoặc tiếp tục thống nhất. (3) *Hạn chế cần quản lý:* team xa nghiệp vụ hằng ngày của nhân viên đăng bài, nên phải bổ sung người triển khai tại shop để lấy phản hồi và tránh nghẽn khi 5 page cùng cần hỗ trợ.
- **Loại team theo Team Topologies:** **Stream-aligned** — vì VPOST là một luồng giá trị trọn vẹn từ bảng sản phẩm đến nháp đã qua hậu kiểm, một team có thể sở hữu đầu-cuối. **Mục tiêu team sở hữu:** đầu ra là nháp bài Facebook đúng giá, size, màu, chất liệu và đúng giọng page, hoặc dòng bị `ĐÁNH DẤU` kèm lý do; phạm vi trách nhiệm gồm `T1–T5`, bộ đề đánh giá, log duyệt của nhân viên và việc tạm dừng hệ thống khi có lỗi nghiêm trọng. Team không chịu trách nhiệm đăng bài (nhân viên duyệt và hẹn giờ).

## Sơ đồ và vai trò

```mermaid
flowchart LR
    Owner["Chủ shop · A quyết định pilot"]
    PM["Văn · PM, Eval, Compliance · CÓ"]
    AI["Thịnh · AI & Backend · CÓ"]
    FDE["Kỹ sư triển khai tại shop · THIẾU"]
    Legal["Cố vấn pháp lý dữ liệu · THIẾU"]
    Infra["Hạ tầng và bảo mật · CẦN trong 6 tháng"]
    Staff["Nhân viên duyệt và đăng bài"]
    Pipe["Pipeline VPOST T1-T5"]

    Owner --> PM
    PM --> AI
    AI --> Pipe
    Pipe --> Staff
    FDE --> Staff
    FDE -.->|"phản hồi"| PM
    Legal -.->|"hồ sơ Đ.9, Đ.11, NĐ 356"| PM
    Infra -.->|"vận hành"| Pipe
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| PM · Eval · Compliance (Văn) | Có | Cần có | Phạm vi pilot, bộ đề, chỉ số, hồ sơ tuân thủ, làm việc với Chủ shop |
| AI & Backend (Thịnh) | Có | Cần có | Pipeline `T1–T5`, prompt, kiểm tra giá và tồn kho, tạm dừng hệ thống |
| Kỹ sư triển khai tại shop | Thiếu | Cần có | Quan sát nhân viên duyệt nháp, thu log bài thật, đưa phản hồi về team |
| Cố vấn pháp lý dữ liệu | Thiếu | Cần có (bán thời gian) | Rà hồ sơ Luật AI Đ.9, Đ.11, NĐ 356/2025 Đ.4 |
| Chuyên viên dữ liệu catalog | Thiếu | Cần có | Bổ sung `chat_lieu` còn trống (~68% váy), chuẩn hóa bảng sản phẩm |
| Hạ tầng và bảo mật | Thiếu (Thịnh kiêm nhiệm) | Cần có khi mở Mức 2 | Triển khai ổn định, quản lý token OAuth, bảo mật `gia_te` và tồn kho |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Kỹ sư triển khai tại shop | Tự tuyển (có thể bán thời gian) | Cần để thu `≥ 300` bài log thật trước Ngày 30 và nghe phản hồi của nhân viên duyệt. Không có người này, team chỉ có số đo tĩnh và chưa chứng minh được giá trị cho Chủ shop |
| 2 | Cố vấn pháp lý dữ liệu | Hợp tác (tư vấn theo giờ) | Hồ sơ Đ.9, Đ.11 và NĐ 356 phải xong trước Ngày 30 và là điều kiện để Admin Meta BM cấp quyền. Cần ngay sau vị trí 1 nhưng chỉ cần theo từng đợt nên không cần tuyển cố định |
| 3 | Chuyên viên dữ liệu catalog | Thuê ngoài (hợp đồng ngắn hạn) | Mở rộng bộ đề `31 → ≥ 500` ca và bổ sung `chat_lieu` cần nhân lực nhưng có thể làm theo gói đến Ngày 45, nên xếp sau hai vị trí trên |
