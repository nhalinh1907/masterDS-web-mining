# Sổ rủi ro

Xem lại ở mỗi họp tuần. Chủ rủi ro cập nhật cột trạng thái trong biên bản họp.

| ID | Mô tả | Khả năng | Tác động | Task bị ảnh hưởng | Phòng ngừa | Nếu xảy ra | Chủ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R01 | Giảng viên yêu cầu dữ liệu tiếng Việt hoặc đề tài khác hướng | Thấp | Cao | Toàn bộ G1–G3 | Hỏi ngay ở SETUP-02 (Q2) trước khi viết code | Giữ kiến trúc, thay loader + tiền xử lý (tách từ tiếng Việt); xin giảng viên chấp nhận phạm vi nhỏ hơn | TV1 |
| R02 | `ir_datasets` không tải được Cranfield (lỗi mạng, link gốc hỏng) | Thấp | Cao | DATA-01 và mọi task sau | Thử tải ngay ngày 1; lưu bản cache trong ổ nhóm (không công khai) | Tải thủ công từ trang Glasgow; viết loader cho định dạng gốc | TV1 |
| R03 | Ngưỡng nhãn liên quan bị chọn khác nhau giữa các thành viên | Trung bình | Cao | EVAL-02, mọi bảng | Một file `qrels_binary.tsv` duy nhất; quyết định ở DATA-03 | Chạy lại toàn bộ đánh giá bằng script chung | TV2 |
| R04 | Metric tự viết sai → kết luận sai | Trung bình | Cao | Mọi bảng | Đối chiếu `ir_measures` (EVAL-02); fixture slide 21 | Dùng `ir_measures` làm nguồn chính thức, code tự viết chỉ để minh hoạ | TV2 |
| R05 | Lỡ dùng tập test để dò tham số | Trung bình | Cao | INT-03, độ tin cậy | Split cố định; config có trường `split`; review kiểm tra | Ghi rõ trong báo cáo; nếu kịp, chia lại hoặc dùng cross-validation | TV2 |
| R06 | Cải thiện không có ý nghĩa thống kê do chỉ 150 truy vấn test | Cao | Trung bình | O3 | Đặt mục tiêu khiêm tốn (+0,02); báo cáo CI; ablation | Báo cáo trung thực; nhấn mạnh phân tích theo truy vấn; cân nhắc thêm tập dữ liệu D3 | TV5 |
| R07 | Mô hình neural (dense, doc2query, cross-encoder) kém trên miền Cranfield | Trung bình | Trung bình | SEM-03, DOC-02 | Luôn gộp với BM25 thay vì thay thế; pilot sớm | Đây vẫn là kết quả có giá trị (khớp nhận xét của BEIR); viết phân tích | TV3, TV5 |
| R08 | Chạy neural trên CPU quá chậm | Trung bình | Trung bình | SEM-03, DOC-02 | Đo thời gian ở pilot; mô hình nhỏ; cache output | Giảm số truy vấn sinh; dùng Google Colab GPU (nếu được phép — Q3); chuyển P3 sang hướng còn lại | TV5 |
| R09 | Không có quyền dùng LLM API cho Query2doc | Cao | Thấp | QE-03, QE-04 | Đánh dấu tuỳ chọn ngay từ đầu | Bỏ; TV4 nhận EVAL-05 để cân bằng | TV4 |
| R10 | BM25 tự viết lệch Pyserini; Pyserini khó cài (cần Java) | Trung bình | Thấp | BASE-02, QE-02 | Có phương án rank_bm25 | Đối chiếu với rank_bm25; ghi khác biệt biến thể idf | TV2 |
| R11 | Phụ thuộc chéo làm người sau chờ người trước | Trung bình | Trung bình | M1, M2 | Stub có cùng giao diện; việc chuẩn bị song song (TIMELINE §4) | TV1 điều chỉnh phân công trong họp tuần | TV1 |
| R12 | Một thành viên vắng/bận (thi, việc riêng) | Trung bình | Cao | Gói việc của người đó | Mọi code qua PR có người review → người review hiểu phần đó | Người review tiếp quản; cắt task Low/Medium | TV1 |
| R13 | Dồn việc viết báo cáo vào cuối | Cao | Trung bình | REP-* | REP-01 từ tuần 2; viết nháp phương pháp ngay sau cài đặt | Dùng 3–4 ngày dự phòng | TV5 |
| R14 | Kết quả không tái lập được trên máy khác | Trung bình | Trung bình | INT-04, O6 | Khoá phiên bản thư viện; seed; tie-break; metadata run | Sửa trước M5; ghi rõ phần không tái lập được (ví dụ LLM) | TV1 |
| R15 | Thiên lệch qrels làm kênh ngữ nghĩa bị đánh giá thấp (văn bản đúng nhưng chưa gán nhãn) | Trung bình | Trung bình | SEM-06, INT-05 | Báo cáo tỉ lệ văn bản chưa gán nhãn trong top-10 | Nêu là hạn chế; kiểm tra tay vài văn bản để minh hoạ (ghi rõ đây là nhận xét định tính) | TV3 |
| R16 | Trích dẫn sai paper hoặc link hỏng trong báo cáo | Thấp | Trung bình | REP-02e | Mọi tài liệu ○ phải được mở và chuyển ✔ (REP-01) | Bỏ trích dẫn không kiểm chứng được | TV5 |
