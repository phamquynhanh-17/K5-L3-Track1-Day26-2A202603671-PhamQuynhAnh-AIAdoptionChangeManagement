# Memo quyết định — Nhóm 1

**Quyết định: SỬA quy trình nghiệm thu và đóng gói; tạm giữ tuyên bố “hoàn tất 100%” cho đến khi có đủ bằng chứng.** Đây là kết luận theo đoạn hội thoại dự án do thành viên cung cấp, không phải kiểm định độc lập repo SentinelAI.

## Căn cứ

Đoạn trích ghi AI báo Ruff 0 lỗi và pytest 12/12, đồng thời tuyên bố dự án hoàn tất. Cũng trong trao đổi đó, báo cáo vẫn cần điền thông tin thành viên/ảnh nhóm và cập nhật tên giảng viên. Đây là căn cứ cho A1: cổng test kỹ thuật đã bị gộp với cổng sẵn sàng tài liệu. Đoạn trích còn ghi người dùng đã xóa `.venv` và `.git` rồi mới hỏi ảnh hưởng; đây là dấu vết cho A2 về thiếu bước xác nhận backup/khả năng khôi phục trước thao tác, nhưng không xác định được lý do xóa. Trích đoạn trước đó có lời khuyên giữ project gốc. Các số và trạng thái đều là tự thuật, chưa có repo/log/DOCX để xác minh.

M1 được thuật lại có 3 nhóm thông tin hồ sơ pending tại lần tuyên bố hoàn tất đầu tiên; sau cập nhật tên giảng viên, ít nhất nhóm thành viên và ảnh nhóm vẫn cần xử lý. M2 chưa tính được vì chưa có checklist phát hành và log đính kèm. Không dùng số test, dung lượng hay số tệp như kết quả mình vừa kiểm tra.

## Hành động tiếp theo

| Owner | Việc | Khi nào | Bằng chứng hoàn tất |
|---|---|---|---|
| Trưởng nhóm SentinelAI | Đối chiếu tên/MSSV thành viên, tên giảng viên và ảnh với DOCX/slide cuối; điền thông tin thật. | Trước khi chốt báo cáo | Mở bản cuối, checklist không còn trường bắt buộc pending. |
| Owner kỹ thuật | Chạy lại Ruff/pytest trên bản hiện tại và lưu log; xác nhận đúng môi trường/commit được bàn giao. | Trước khi tuyên bố hoàn tất kỹ thuật | Log có lệnh, phiên bản, kết quả và ngày chạy. |
| Người đóng gói | Không xóa bản gốc; dựng ZIP từ staging, giữ backup/remote; giải nén sạch, cài theo requirements và smoke test. | Trước khi gửi | ZIP mở được, hướng dẫn chạy và kết quả thử trên bản giải nén. |
| Phạm Quỳnh Anh | Nếu `.git` thực sự đã xóa, kiểm tra remote/backup/bản clone/thùng rác; ghi rõ khả năng khôi phục. Nếu `.venv` đã xóa, tạo lại môi trường từ requirements và chạy kiểm tra. | Trước bàn giao | Ghi nhận trạng thái backup và kết quả tái tạo môi trường; không khẳng định đã khôi phục nếu chưa thử. |

**Điều kiện chuyển sang Tiếp tục bàn giao:** M1 = 0 mục pending, M2 = 100% mục bắt buộc có dấu vết, kiểm thử có log, gói giải nén chạy được và bản gốc/backup được bảo toàn. Nếu còn thiếu thì tiếp tục Sửa; dừng gửi khi không rõ bản nào là bản gốc hoặc gói không chạy.

**Giới hạn checkpoint:** thành viên cung cấp đoạn hội thoại chứ chưa gửi repo SentinelAI, DOCX/slide cuối hay log. Do đó báo cáo ghi đúng nguồn là tự thuật; cần đối chiếu các tệp gốc trước khi gọi các con số là bằng chứng xác minh độc lập. Tên/MSSV thật và ảnh nhóm cũng chưa có trong dữ liệu được gửi.

**Hỗ trợ AI:** AI được dùng để đọc đoạn hội thoại do thành viên cung cấp, rút ra dấu vết, phân tích điểm nghẽn và soạn dashboard/memo. Các kết quả được trích từ đoạn hội thoại được đánh dấu là chưa xác minh độc lập; không tạo log, phỏng vấn hoặc số liệu mới.
