# Bài 4 · Team Health & Growth Plan (VPOST)

> Nộp kế hoạch 1 trang. Tổng hợp từ [phiếu điểm cá nhân](../working/04-diem-ca-nhan.md) của **Đinh Lê Thịnh** và **Nguyễn Thế Văn**.

## Hiện trạng

| Khía cạnh | Điểm từng người *(Văn, Thịnh)* | Trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | --- | ---: | --- | --- |
| **Chất lượng AI** | 3, 3 | **3,0** | 3 – 3 | Bản `v2` đạt `24/28 (85,7%)` trên bộ đề tĩnh Day 21 (`0` lỗi `CF1–CF5`), nhưng vẫn còn bịa thuộc tính mềm (`V01/M02/N02`), gắn cờ nhầm `gia_te` (`F04/F05`) và chưa hiệu chỉnh Judge khác họ model |
| **Tiến độ** | 3, 3 | **3,0** | 3 – 3 | Đã hoàn thành đánh giá tĩnh (Day 21), khung rủi ro pháp lý (Day 22) và lộ trình 3 tầng (Day 23); nhưng 4 ca trượt chưa sửa, bộ đề mới có `31` ca (mục tiêu `≥ 500`) và chưa đo CS9 thật |
| **Tinh thần team** | 4, 4 | **4,0** | 4 – 4 | Nhóm 2 người trao đổi thẳng thắn, chủ động nêu sớm lỗ hổng như nhiễu chạy 1 lần (`A04`) và thiếu số liệu CS9 thật thay vì giấu lỗi |
| **Tốc độ ra sản phẩm** | 2, 3 | **2,5** | 2 – 3 | Thấp nhất bảng: pipeline `T1–T5` ở local chạy được (3đ), nhưng chưa có người triển khai tại shop, còn ~`68%` dòng trống `chat_lieu` và chưa đo được log thực tế nên vòng phản hồi ra 5 Fanpage bị tắc (2đ) |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Lệch nhiều nhất (và cũng có trung bình thấp nhất `2,5`) là **Tốc độ ra sản phẩm (`2 – 3`, chênh 1 điểm)**. Thịnh đánh giá tốc độ phát triển kỹ thuật `T1–T5` ở mức 3 nhưng kẹt vòng phản hồi; Văn chấm 2 vì từ lúc sửa prompt đến khi nhân viên 5 Fanpage dùng thật, chuẩn hóa ~`68%` dòng trống `chat_lieu` và đo được CS9 vẫn chưa khép kín. Nhóm rút ra rằng không thể chỉ tối ưu prompt nội bộ: phải có người triển khai tại shop để mở vòng phản hồi thực địa và chốt đồng thời dữ liệu + tuân thủ trong 30 ngày đầu.

## Kế hoạch 30 ngày

| Điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| **1. Rút ngắn vòng phản hồi & đo CS9 thật** | Bổ sung người triển khai tại shop để quan sát nhân viên duyệt nháp ở 5 Fanpage, thu đủ log HITL và chi phí thật; sửa lỗi `gia_te` (`F04/F05`) và chặn thuộc tính mềm ngoài input ở `verify_post` (`T5`) | **Đinh Lê Thịnh** *(sửa `T1/T5` & log chi phí)* · **Nguyễn Thế Văn** *(theo dõi log CS9)* | Pass `31/31` ca v1.1 không trượt `F04/F05`; thu đủ `≥ 300` bài log thật trước Ngày 30 xác nhận đơn giá CS9 và duyệt `≤ 3 phút/bài` |
| **2. Mở rộng bộ đề & chuẩn hóa ~68% dòng trống `chat_lieu`** | Gửi danh sách dòng trống `chat_lieu` cho người nhập bảng SP, chốt quy ước xử lý; mở rộng bộ đề `31 → ≥ 200` ca trong 30 ngày đầu (đích `500` ca ngày 45) và chạy lặp 3 lần chống nhiễu `A04` | **Nguyễn Thế Văn** *(ca biên & chấm chéo)* · **Đinh Lê Thịnh** *(script chạy lặp 3 lần)* | Đạt `≥ 200` ca có 2 người chấm khớp `≥ 90%`, dao động 3 lần `< 2%`; quy ước `chat_lieu` được nhân viên soạn bài xác nhận |
| **3. Hoàn tất hồ sơ tuân thủ & cấp quyền tối thiểu** | Hoàn thiện hồ sơ Luật AI Đ.9/Đ.11, bảo mật `gia_te`/tồn kho/consent ảnh theo NĐ 356/2025 Đ.4; chốt RACI (quyền tạm dừng & duyệt chính thức) với Chủ shop, Admin Meta BM | **Nguyễn Thế Văn** *(hồ sơ tuân thủ & Pitch)* · **Đinh Lê Thịnh** *(OAuth `published=false` & kill-switch)* | Đạt `100%` checklist Đ.9/Đ.11/NĐ 356 trước Ngày 30, `0` sự cố lộ `gia_te`/token; có xác nhận bằng văn bản/tin nhắn của Chủ shop và Admin BM |

- **Một năng lực cần nâng cho một vai trò:** Vai trò **PM, Eval & Compliance (Nguyễn Thế Văn)** trên trục **Business**, từ **L1 (AI Literate)** lên **L2 (AI Practitioner)**. *Hoạt động phát triển trong 30 ngày:* Tự thiết kế và vận hành bảng đo kinh tế CS9 thật trên `≥ 300` bài tại 5 Fanpage (tách chi phí model, hạ tầng, công duyệt HITL và giá trị mỗi bài), đồng thời trực tiếp trình Pitch kết luận trước và xác nhận RACI với Chủ shop.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Kỹ sư triển khai tại shop (tự tuyển, bán thời gian)** — khớp vị trí ưu tiên #1 ở [Bài 3](03-ai-team.md). *Lý do:* Giải quyết trực tiếp nút thắt làm chậm "Tốc độ ra sản phẩm" (`2,5` điểm), làm cầu nối quan sát nhân viên duyệt nháp tại 5 Fanpage và thu đủ `≥ 300` bài log thật trước Ngày 30.
