# Dashboard Hành Động v2 — Nhóm 1

**Trạng thái quyết định:** SỬA quy trình hoàn tất/bàn giao; chưa tuyên bố phát hành cuối cho đến khi đóng các mục tài liệu và kiểm tra gói bàn giao.

> **Nguồn và giới hạn:** Phân tích dưới đây dựa trên đoạn hội thoại/tóm tắt dự án do thành viên cung cấp (`Pasted text.txt`), không dựa trên repo SentinelAI hay tệp DOCX thực tế. Các số liệu kiểm thử, kích thước và trạng thái tệp là thông tin được thuật lại trong đoạn trích, chưa được kiểm tra độc lập. Không dùng chúng như kết quả do mình vừa chạy.

## 1. Phạm vi

- **Tình huống:** dùng ChatGPT trong quá trình hoàn thiện dự án SentinelAI (hệ thống phân loại tin nhắn spam/ham), chuẩn bị báo cáo cuối kỳ và đóng gói để bàn giao.
- **Công cụ:** ChatGPT. **Nhóm người dùng:** nhóm phát triển đồ án được đoạn trích mô tả là có 5 thành viên; danh tính và phân công thực tế không có trong dữ liệu được cung cấp.
- **Mục tiêu:** bàn giao một phiên bản chạy được, có kiểm thử và tài liệu hoàn chỉnh, đúng danh sách thành viên/giảng viên, đồng thời giữ khả năng khôi phục khi đóng gói.
- **Đơn vị quan sát:** một hạng mục bàn giao có tiêu chí kiểm tra được (mã/kiểm thử, tài liệu, hoặc gói gửi). Chỉ tính là xong khi có dấu vết kiểm tra tương ứng; không đồng nhất “test pass” với “toàn bộ dự án sẵn sàng nộp”.
- **Ngoài phạm vi:** đánh giá độ chính xác mô hình, bảo mật API, khả năng chạy thực tế hoặc nội dung DOCX vì không có mã nguồn, dữ liệu, báo cáo hay log gốc trong thư mục bài lab này.

## 2. Workflow và triệu chứng

| Mã | Workflow, điểm bắt đầu → kết thúc | Dấu vết theo đoạn hội thoại được cung cấp |
|---|---|---|
| W1 — Kiểm tra mã và tuyên bố hoàn tất | Chạy lint/test, xem cấu hình và kết luận mức sẵn sàng | Đoạn trích nói Ruff 0 lỗi, pytest 12/12; sau đó AI tuyên bố dự án “hoàn chỉnh 100%”. Không có log lệnh hoặc kết quả thô kèm theo để xác minh độc lập. |
| W2 — Hoàn thiện báo cáo | Rà báo cáo cuối kỳ/slide, điền thông tin cá nhân, xác nhận bản cuối | Ngay sau tuyên bố hoàn tất, đoạn trích vẫn yêu cầu điền tên/MSSV thành viên, tên người viết lời cảm ơn, ảnh nhóm; sau đó có yêu cầu cập nhật tên giảng viên Hà Thị Thanh và báo đã cập nhật ở một số tệp. |
| W3 — Đóng gói và bàn giao | Chọn thành phần gửi qua Zalo, tạo gói, kiểm tra khả năng chạy/khôi phục | Đoạn trích thuật lại `.venv` khoảng 5,45 GB, `saved_models` khoảng 739 MB; người dùng nói đã xóa `.venv` và `.git`, rồi hỏi ảnh hưởng. Tóm tắt nói còn khoảng 141 tệp/747,86 MB và cần cài lại môi trường. Các dung lượng/trạng thái này chưa được kiểm tra độc lập. |

**Triệu chứng quan sát được:** sau khi AI tuyên bố dự án hoàn tất 100%, chính đoạn hội thoại vẫn liệt kê các mục hồ sơ cần điền và ảnh nhóm cần thay; sau đó người dùng còn yêu cầu cập nhật tên giảng viên. Trong workflow đóng gói, người dùng báo đã xóa `.venv` và `.git` rồi phải hỏi lại ảnh hưởng. Đây là dấu hiệu của một lần bàn giao chưa khép kín, không chứng minh mọi phần của dự án đều lỗi.

## 3. Bằng chứng và chẩn đoán năm vùng

| Vùng | Trạng thái | Bằng chứng / điều chưa biết |
|---|---|---|
| Sẵn sàng | Có tín hiệu, chưa đủ xác minh | Đoạn trích có hướng dẫn chạy lại môi trường từ `requirements.txt`, nhưng chưa có log máy sạch cài đặt thành công; tên thành viên và ảnh nhóm còn được nêu là phải bổ sung. |
| Workflow | Có tín hiệu | Trình tự được thuật lại: kiểm thử → AI tuyên bố hoàn tất → rà ra mục báo cáo còn thiếu → sửa tên giảng viên → xóa `.venv`/`.git` → hỏi ảnh hưởng. Không có timestamp/log thô để đo thời gian hoặc tần suất. |
| Con người | Có tín hiệu | Người dùng phải nhắc điền thông tin, yêu cầu cập nhật tên giảng viên và hỏi ảnh hưởng của xóa thư mục. Không thể suy ra động cơ hay năng lực của các thành viên. |
| Tin cậy | Có tín hiệu | Tuyên bố “100%” không khớp với các hạng mục hồ sơ còn pending ngay trong cùng trích đoạn. Chưa xem nội dung DOCX/slide hoặc xác minh test. |
| Đo lường | Chưa đủ dữ liệu | Có số được thuật lại (Ruff 0 lỗi, pytest 12/12, kích thước/thống kê tệp), nhưng thiếu log gốc, định nghĩa checklist và mẫu trước/sau. Không coi là số đo độc lập. |

### Bản ghi bằng chứng

| Mã | Nguồn | Quan sát cụ thể | Giới hạn |
|---|---|---|---|
| E1 | Đoạn hội thoại do thành viên cung cấp, phần “nghiệm thu tổng thể” và phần nhắc việc trước khi nộp | Tuyên bố hoàn chỉnh 100% đi kèm yêu cầu còn điền thông tin 5 thành viên, tên người viết lời cảm ơn, ảnh nhóm; sau đó cần cập nhật tên giảng viên. | Đây là nội dung trích từ trao đổi AI, chưa đối chiếu tệp `Final_report.docx`/`Final_report.md` thực tế. |
| E2 | Cùng đoạn hội thoại, phần đóng gói Zalo và câu người dùng báo đã xóa `.venv`/`.git` | Có tư vấn loại `.venv`/`.git` khi gửi; người dùng thuật lại đã xóa hai thư mục và hỏi ảnh hưởng. Trích đoạn nêu `.git` chứa lịch sử commit, `.venv` chứa môi trường cài đặt. | Không biết có bản sao/remote/backup nào tồn tại; không thể khẳng định lịch sử Git có khôi phục được hay không. |
| E3 | Cùng đoạn hội thoại, bảng kiểm thử được thuật lại | Nêu Ruff 0 lỗi và pytest 12/12, nhưng không kèm log. | Chỉ là kết quả được thuật lại, không xác minh trạng thái hiện tại hoặc khả năng tái lập. |

### Nguyên nhân cần xử lý

- **A1 — Cổng nghiệm thu gộp kiểm thử kỹ thuật với sẵn sàng bàn giao.** E1 cho thấy tuyên bố “100%” xuất hiện trong khi hạng mục cá nhân/ảnh còn pending. Cách giải thích này phù hợp dấu hiệu nhưng cần xem bản DOCX để xác nhận trạng thái cuối. Can thiệp: checklist nghiệm thu tách mã/kiểm thử, nội dung báo cáo, thông tin thành viên và tệp bàn giao; chỉ kết luận hoàn tất khi tất cả mục bắt buộc có bằng chứng.
- **A2 — Cổng xác nhận trước thao tác xóa chưa được ghi nhận.** E2 cho thấy trình tự được thuật lại là xóa `.git`/`.venv` rồi mới hỏi ảnh hưởng/khả năng khôi phục. Đoạn trích trước đó có khuyên giữ project gốc, nên chưa thể kết luận hướng dẫn không rõ hoặc lý do người dùng xóa. Dấu vết chỉ xác nhận thiếu bước kiểm tra được ghi lại trước thao tác. Can thiệp: yêu cầu xác nhận bản sao/backup và khôi phục thử trước mọi thao tác xóa; ưu tiên loại thư mục khỏi ZIP staging.

## 4. Framework và Khối A — Can thiệp

Dùng **chuỗi kiểm soát tin cậy** ở các điểm trước tuyên bố hoàn tất, trước khi xóa/đóng gói và sau khi giải nén. Dùng phân công kiểu **Mollick**: AI có thể rà danh sách/tạo nháp hướng dẫn; con người chịu trách nhiệm xác minh nội dung, chạy lại lệnh và quyết định phát hành. Framework làm thay đổi quy trình bằng các cổng nghiệm thu riêng, không xem tên framework là bằng chứng.

| Mã | Can thiệp | Owner | Hoàn thành khi | Chỉ số |
|---|---|---|---|---|
| A1 | Tạo checklist phát hành với ba nhóm: kỹ thuật (lint/test), nội dung (tên/MSSV/giảng viên/ảnh/link), bàn giao (hướng dẫn chạy, thành phần gói). Gắn trạng thái Pass/Fail/Chưa kiểm tra và đường dẫn bằng chứng từng mục. | Trưởng nhóm/biên tập báo cáo; mỗi người xác nhận thông tin của mình | Không còn mục bắt buộc pending; test có log; tài liệu và gói được mở kiểm tra. AI chỉ có thể đề xuất checklist, không tự ký duyệt. | M1, M2 |
| A2 | Tạo thư mục staging/ZIP từ bản sao; loại `.venv`, cache và `.git` khỏi **gói gửi** nếu phù hợp, không xóa khỏi bản gốc. Giữ backup/remote; giải nén sang thư mục sạch, cài theo `requirements.txt`, chạy smoke test trước khi gửi. | Người đóng gói; một thành viên khác xác nhận nếu có | Bản gốc còn nguyên hoặc có backup; người nhận có hướng dẫn cài; bản ZIP mở và smoke test được. | M2 |

### Workflow đề xuất (TO-BE)

1. **W1:** chạy lint/test → lưu log → đối chiếu phạm vi test. AI được phép tóm tắt log; owner kỹ thuật xác nhận. Test pass chỉ đóng cổng kỹ thuật.
2. **W2:** rà checklist báo cáo/slide, xác minh tên, MSSV, tên giảng viên, ảnh và liên kết → mở tệp cuối → owner nội dung ký xác nhận. Mục chưa có dữ liệu hợp lệ giữ trạng thái pending, không tự điền.
3. **W3:** tạo ZIP từ bản sao staging → giữ repo gốc/backup → giải nén bản ZIP ở thư mục tạm → cài dependencies và smoke test → gửi gói khi qua. Nếu không qua, bỏ ZIP và quay về bản gốc.

**Đường lui:** không xóa thêm từ bản gốc. Nếu `.git` đã xóa, kiểm tra trước xem có remote, backup, bản clone khác hoặc thùng rác; nếu không có, ghi rõ lịch sử cục bộ có thể không khôi phục được. Nếu `.venv` đã xóa, tạo lại môi trường từ `requirements.txt` rồi chạy kiểm thử; không coi đó là mất mã nguồn.

## 5. Khối B — Đo lường

| Mã | Cấp, định nghĩa/công thức | Baseline từ bằng chứng hiện có | Target | Nguồn, tần suất, owner | Nếu không đạt |
|---|---|---|---|---|---|
| M1 | **Sản phẩm:** số nhóm hạng mục hồ sơ bắt buộc còn pending tại thời điểm tuyên bố “hoàn tất” (nhóm: thành viên/MSSV; giảng viên/lời cảm ơn; ảnh nhóm; các trường bắt buộc khác theo rubric). Đếm nhóm, không đếm từng placeholder. | E1 thuật lại 3 nhóm pending tại lần tuyên bố hoàn tất đầu tiên; sau cập nhật tên giảng viên còn ít nhất 2 nhóm được nhắc là cần điền/thay. Chưa xác minh trên DOCX cuối. | 0 pending trước khi tuyên bố hoàn tất/nộp. | Checklist phát hành có owner, trạng thái và link tệp; rà mỗi bản phát hành. Owner nội dung. | Không phát hành; giao người có thông tin xác nhận điền, mở lại DOCX/slide để rà. |
| M2 | **Workflow:** tỷ lệ cổng phát hành có bằng chứng = số mục checklist bắt buộc có trạng thái Pass và dấu vết kiểm tra / tổng mục checklist bắt buộc × 100%. Checklist cố định trước khi đo. | Chưa tính được: trích đoạn có kết quả Ruff/pytest được thuật lại nhưng không có checklist, log hoặc bằng chứng gói giải nén chạy sạch. | 100% mục bắt buộc có bằng chứng trước khi gửi; không mục nào “Chưa kiểm tra”. | Checklist + log lint/test + biên bản mở DOCX/ZIP và smoke test; mỗi lần phát hành. Owner phát hành. | Hoãn gửi; bổ sung bằng chứng hoặc ghi Fail, sửa rồi chạy lại cổng liên quan. |

**Diễn giải:** số Ruff/pytest và dung lượng ở E2/E3 không thay thế M1/M2. Không có số liệu đo được về thời gian tiết kiệm hay chất lượng mô hình trong đoạn trích; không đặt kết luận về các kết quả đó.

## 6. Lộ trình 30–60–90 ngày

| Giai đoạn | Việc và owner | Điều kiện qua | Nếu không qua |
|---|---|---|---|
| 0–30 ngày | Trưởng nhóm lập checklist phát hành; biên tập viên xác minh trường còn thiếu trên DOCX/slide; người đóng gói giữ bản gốc và dựng staging/backup. | M1 = 0 pending; xác định được bản gốc/backup và quy trình dựng môi trường. | Giữ trạng thái Sửa; không tuyên bố hoàn tất hoặc xóa thêm; hỏi thành viên xác nhận thông tin còn trống. |
| 31–60 ngày | Áp dụng checklist vào một lần đóng gói thử; người không đóng gói mở bản ZIP, cài theo hướng dẫn và chạy test/smoke test. | M2 = 100%; log, phiên bản gói, hướng dẫn và kết quả kiểm tra được lưu. | Sửa hướng dẫn/manifest, tạo lại từ bản gốc và thử lại. |
| 61–90 ngày | Dùng quy trình cho lần bàn giao cuối; owner rà lỗi lặp lại và cập nhật checklist. | Hai lần bàn giao liên tiếp không còn pending và có bằng chứng cho mọi cổng. | Duy trì quy mô hiện tại, sửa cổng yếu; không gọi là hoàn tất nếu thiếu bằng chứng. |

## 7. Quy tắc quyết định

- **Dừng gửi:** có mục bắt buộc pending, test chưa chạy/không có log, ZIP không mở hoặc không smoke test được, hoặc không biết đâu là bản gốc/backup.
- **Sửa:** kiểm thử kỹ thuật pass nhưng báo cáo còn placeholder; thiếu tên/ảnh; hoặc gói phụ thuộc vào môi trường không được đóng gói/hướng dẫn. Chỉ sửa cổng lỗi rồi kiểm tra lại.
- **Tiếp tục bàn giao:** M1 = 0 và M2 = 100%, bản ZIP đã được mở/kiểm tra, bản gốc được bảo toàn và owner phát hành xác nhận.
- **Ưu tiên khi xung đột:** tính đúng của nội dung, bảo toàn bản gốc và khả năng tái lập cao hơn tốc độ gửi hoặc con số “test pass”.

## Trạng thái checkpoint

- [x] Chọn tình huống, công cụ, người dùng và ba workflow từ dự án được thành viên mô tả.
- [x] Có dấu vết cụ thể E1–E3 cho lần bàn giao được thuật lại; phân biệt rõ nguồn tự thuật với log đã xác minh.
- [x] Chọn A1/A2, nối can thiệp, workflow và chỉ số; có đường lui.
- [x] Có chỉ số sản phẩm/workflow, công thức, baseline hoặc lý do chưa tính, target, owner, nguồn và hành động.
- [x] Có lộ trình và quy tắc quyết định.
- [ ] Đối chiếu E1–E3 với repo SentinelAI, DOCX/slide cuối và log Ruff/pytest; xác nhận số liệu/tình trạng cuối trước khi dùng như bằng chứng độc lập.
- [ ] Điền tên/MSSV thành viên thật và ảnh nhóm vào báo cáo dự án gốc; không thể suy ra các thông tin này từ đoạn trích.
