# Bài 1 · Sơ đồ stakeholder và chiến lược (VPOST)

> Nộp 1 trang. Bối cảnh: xin Chủ shop duyệt **pilot Mức 1 (HITL duyệt 25%, 60 ngày)** trên 5 Fanpage ([bối cảnh VPOST](../../docs/vpost-context.md)). Thái độ, được/mất và mối lo dưới đây là **giả định của nhóm**, cần xác minh bằng cách hỏi trực tiếp từng người ở lần gặp đầu tiên.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** Admin Meta BM (thận trọng; có quyền cấp hoặc thu OAuth, ít dùng hằng ngày) | **Quản lý chặt:** Chủ shop (Champion; duyệt pilot, ngân sách, dùng chính thức) · Trưởng vận hành Fanpage (Champion; giao việc và lịch đăng 5 page) · Nhân viên soạn & đăng bài (thận trọng; duyệt từng nháp, quyết định bài có lên page hay không) |
| **Ảnh hưởng thấp** | **Theo dõi:** Khách theo dõi 5 Fanpage (trung lập; nhận bài đăng, bị ảnh hưởng nếu bài sai giá/size) · Người mẫu trong ảnh sản phẩm (trung lập; cần consent hình ảnh) | **Thông tin đầy đủ:** Người nhập bảng sản phẩm và tồn kho (trung lập; nguồn `chat_lieu`, `gia_te`, `inventory.csv`) |

Cơ sở xếp trục: **ảnh hưởng** = có quyền duyệt, chặn hoặc quyết định dùng hay dừng VPOST; **quan tâm** = dùng hoặc chịu hậu quả của kết quả hằng ngày. Chủ shop và Admin Meta BM đều có quyền chặn nhưng Admin Meta BM ít dùng sản phẩm, nên chỉ cần giữ hài lòng.

## Đánh giá và chiến lược

Top 2 Champion: Chủ shop, Trưởng vận hành Fanpage. Top 2 thận trọng: Nhân viên soạn & đăng bài, Admin Meta BM.

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Chủ shop | Champion 1 · ủng hộ có điều kiện | Giảm công chép dòng sản phẩm sang ChatGPT và dán lên Facebook / chịu chi phí model và hạ tầng, rủi ro sai giá | Bài sai giá hoặc bịa thuộc tính làm mất uy tín page; chi phí chưa đo thật | Trình phạm vi pilot Mức 1, điều kiện dừng (lỗi nghiêm trọng `CF1–CF5` = tạm dừng) và ước lượng ~300đ/bài (ghi rõ là ước lượng Day 23, chưa đo thật) rồi xin duyệt | Trước khi bắt đầu pilot (trước Ngày 0) |
| Trưởng vận hành Fanpage | Champion 2 · ủng hộ | Lên bài 5 page đều và nhanh hơn / phải thay đổi lịch và quy trình hẹn giờ | Giọng văn mỗi page bị lẫn; thêm việc kiểm soát | Cho xem mẫu nháp đúng giọng và xưng hô từng page; thống nhất lịch duyệt và hẹn giờ | Tuần 1 của pilot |
| Nhân viên soạn & đăng bài | Thận trọng 1 · lo ngại | Bớt copy-paste / phải duyệt nháp, có thể bị coi là bị thay thế | AI bịa thuộc tính mềm ("thoáng mát, ít nhăn") khiến mình chịu trách nhiệm khi bài sai | Cùng lập danh sách lỗi bắt buộc chặn và cách đánh dấu dòng lỗi; để nhân viên là người bấm duyệt cuối, bài chỉ ở trạng thái `published=false` | Tuần 1, rồi họp phản hồi mỗi tuần |
| Admin Meta BM | Thận trọng 2 · thận trọng | Có hồ sơ quyền truy cập rõ ràng / chịu trách nhiệm khi cấp quyền cho công cụ | Lộ khóa kênh, token OAuth, `gia_te` | Gửi sơ đồ luồng dữ liệu và đề xuất quyền tối thiểu; cam kết AI không tự đăng | Trước khi kết nối Fanpage; hồ sơ NĐ 356/2025 Đ.4 xong trước Ngày 30 |
| Người nhập bảng sản phẩm / tồn kho | Trung lập | Cột dữ liệu có chuẩn rõ / thêm việc điền đủ trường | ~68% váy trống `chat_lieu` nên bị yêu cầu bổ sung | Gửi danh sách trường bắt buộc và danh sách dòng còn trống `chat_lieu` | Trước Ngày 30 |
| Khách theo dõi Fanpage và người mẫu ảnh | Trung lập | Nhận thông tin sản phẩm đúng / có thể gặp bài sai hoặc ảnh dùng chưa được đồng ý | Giá, size, chất liệu sai; ảnh mẫu chưa có consent | Chặn bài có giá lệch quá 2% và không dùng ảnh mẫu sinh AI khi chưa có consent | Áp dụng từ pilot; rà cuối mỗi tuần |
