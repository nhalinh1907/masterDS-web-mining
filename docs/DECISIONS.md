# Quyết định, giả định và câu hỏi mở

Mỗi quyết định mới thêm một dòng vào bảng §2 kèm ngày, người quyết định, lý do. Không xoá dòng cũ; nếu đổi ý thì thêm dòng mới ghi "thay thế D-xx".

## 1. Hiện trạng dự án khi lập kế hoạch (05/12/2026)

- **Chưa có repo, chưa có code**, chưa có kết quả thực nghiệm. Bộ tài liệu này là sản phẩm đầu tiên.
- Tài liệu sẵn có: slide bài giảng *Web Mining – Lecture 02: Information Retrieval* (PDF), và một bản nháp đề tài trong Claude Docs ("Đề tài giữa kỳ: Tìm kiếm thông tin lai BM25 + LSI + Pseudo-Relevance Feedback"). Bản nháp đó giả định nhóm 3 người, baseline mạnh là BM25 và đề xuất là BM25 + Rocchio + LSI. **Bộ tài liệu này thay thế bản nháp** sau khi nhóm được xác nhận là 5 người và hướng đi được điều chỉnh theo bằng chứng từ paper (xem D-05 đến D-08). Bản nháp cần được cập nhật cho khớp, hoặc ghi chú là đã lỗi thời.

## 2. Nhật ký quyết định

| ID | Quyết định | Trạng thái | Nguồn / lý do | Ngày |
| --- | --- | --- | --- | --- |
| D-01 | Đề tài thuộc môn Web Mining, bài L02 Information Retrieval | CHỐT | Người dùng cung cấp slide L02 | 05/12/2026 |
| D-02 | Báo cáo phải có: Bài toán, Motivation, Baseline, Đề xuất, Đánh giá, Demo | CHỐT | Yêu cầu của người dùng | 05/12/2026 |
| D-03 | Nhóm 5 người | CHỐT | Người dùng xác nhận | 05/12/2026 |
| D-04 | Bài toán: ad-hoc retrieval văn bản tiếng Anh, top-100 | KN | Bản nháp đề tài | 05/12/2026 |
| D-05 | Dữ liệu chính: Cranfield qua `ir_datasets` | KN | Có qrels, nhỏ, chạy CPU; số liệu đã xác minh trên trang `ir_datasets` | 05/12/2026 |
| D-06 | 4 baseline: TF-IDF, BM25, QL-Dirichlet, BM25+RM3 (baseline mạnh) | KN | Yang và cộng sự 2019: so với baseline yếu cho cải thiện ảo | 05/12/2026 |
| D-07 | 3 hướng đề xuất: P1 ngữ nghĩa + gộp (LSI vs dense), P2 mở rộng truy vấn, P3 doc2query *hoặc* cross-encoder; cộng hệ thống FINAL | KN | Trao đổi trong cuộc trò chuyện; bằng chứng: Cormack 2009, Ma 2021, BEIR, Nogueira 2019, Wang 2023 | 05/12/2026 |
| D-08 | Gộp mặc định: RRF (c = 60); so với linear, CombMNZ, Borda | KN | Cormack 2009; L02 mục 9 | 05/12/2026 |
| D-09 | Hợp đồng chung: file run TREC + một script đánh giá | KN | Cho phép làm song song | 05/12/2026 |
| D-10 | Chia dev 75 / test 150, seed 42 | KN | Xem DATA_SOURCES §2; phương án thay thế: 5-fold CV | 05/12/2026 |
| D-11 | Ngưỡng nhãn: ≥ 1 là liên quan (phân tích độ nhạy với ≥ 3) | KN — chốt ở DATA-03 | DATA_SOURCES §3 | 05/12/2026 |
| D-12 | Phân công theo vai trò TV1–TV5, cân bằng ~38–42 giờ/người | KN | TEAM_RESPONSIBILITIES | 05/12/2026 |
| D-13 | Ngôn ngữ tài liệu: tiếng Việt; code, tên file, commit: tiếng Anh | CHỐT | Người dùng yêu cầu viết tiếng Việt | 05/12/2026 |
| D-14 | Có `CLAUDE.md` duy nhất ở gốc repo, không tạo file lồng nhau | KN | §4 bên dưới | 05/12/2026 |
| D-15 | Biến thể idf của BM25 | MỞ — chốt ở BASE-02 | TECHNICAL_ARCHITECTURE §4 | — |
| D-16 | P3 chọn doc2query hay cross-encoder | MỞ — chốt ở DOC-01 | Pilot đo thời gian thật | — |
| D-17 | Tách phụ thuộc neural (`sentence-transformers`, `transformers`, kéo theo PyTorch) sang `requirements-neural.txt` | CHỐT | Người dùng yêu cầu; phần baseline, LSI, đánh giá không cần PyTorch | 08/12/2026 |

## 3. Câu hỏi mở

| ID | Câu hỏi | Hỏi ai | Ảnh hưởng | Mặc định nếu chưa có câu trả lời | Người theo dõi |
| --- | --- | --- | --- | --- | --- |
| Q1 | Hạn nộp, hình thức chấm, thời lượng thuyết trình, giới hạn trang báo cáo? | Giảng viên | TIMELINE, REP-04 | Giả định 4 tuần, 15 phút trình bày, ~12–15 slide | TV1 |
| Q2 | Có bắt buộc dữ liệu tiếng Việt hoặc dữ liệu web tự crawl không? | Giảng viên | Toàn bộ phạm vi (R01) | Không — dùng Cranfield | TV1 |
| Q3 | Có được dùng thư viện có sẵn (Pyserini, mô hình pretrained) hay phải tự cài đặt mọi thứ? Có được dùng GPU Colab không? | Giảng viên | BASE-02, SEM-03, DOC-02 | Tự cài đặt phần cổ điển, dùng thư viện để đối chiếu và cho phần neural | TV2 |
| Q4 | Nhóm có ngân sách/quyền dùng API LLM cho Query2doc không? | Nhóm | QE-03, QE-04 | Không — bỏ QE-03/04 | TV4 |
| Q5 | Mỗi người dành được bao nhiêu giờ/tuần? Ai có kỹ năng gì? | Nhóm | Phân vai, TIMELINE | ~10–11 giờ/người/tuần | TV1 |
| Q6 | Dùng GitHub hay GitLab, repo công khai hay riêng tư? | Nhóm | SETUP-01, quy tắc dữ liệu | Riêng tư (vì giấy phép Cranfield không được nêu) | TV1 |
| Q7 | Có làm bộ dữ liệu thứ hai (D3) không? | Nhóm, sau M3 | Phạm vi | Không, trừ khi còn thời gian | TV5 |

## 4. Có cần `CLAUDE.md` không?

**Có, một file ngắn ở gốc repo.** Lý do: nếu thành viên dùng coding agent (Claude Code hoặc tương tự), agent cần biết những ràng buộc dễ bị phá vỡ mà không đọc hết bộ tài liệu: không đọc tập test, mọi mô hình phải cài `Retriever` và xuất run TREC, ID là chuỗi, không gõ cứng tham số, không commit dữ liệu.

Phân chia nội dung để tránh trùng lặp:

| Nội dung | Ở đâu |
| --- | --- |
| Lệnh cài đặt và chạy, ràng buộc kiến trúc, quy ước code, test bắt buộc, DoD rút gọn, quy tắc sửa code | `CLAUDE.md` (ngắn, dạng mệnh lệnh) |
| Lý do, bối cảnh, phân công, lịch, rủi ro | `docs/` — `CLAUDE.md` chỉ trỏ tới |
| Cách cài đặt cho người | `README.md` |

Không tạo `CLAUDE.md` lồng trong từng module: repo nhỏ, một file đủ, và nhiều file dễ mâu thuẫn. Khi quy ước thay đổi, sửa `TECHNICAL_ARCHITECTURE.md` trước rồi cập nhật dòng tương ứng trong `CLAUDE.md` trong cùng PR.

## 5. Kết quả rà soát nhất quán (05/12/2026)

| # | Kiểm tra | Kết quả |
| --- | --- | --- |
| 1 | Mỗi mục tiêu O1–O6 có ít nhất một task | O1: PRE-02, IDX-01/02, EVAL-02/03, SEM-01/04; O2: BASE-*, QE-02; O3: INT-01/03; O4: INT-02; O5: DEMO-*; O6: INT-04 — **đạt** |
| 2 | Mỗi task lớn có một chủ | **Đạt** (TASK_BREAKDOWN, TEAM_RESPONSIBILITIES §1) |
| 3 | Mỗi task có đầu ra cụ thể | **Đạt** |
| 4 | Tiêu chí nghiệm thu đo được | **Đạt**, trừ REP-04 phụ thuộc Q1 |
| 5 | Quyết định kỹ thuật có lý do/tham chiếu | **Đạt** — D-05 đến D-08 có paper; các tham chiếu ○ cần mở lại ở REP-01 |
| 6 | Mỗi bộ dữ liệu có nguồn | D1 đã xác minh; D3 ghi [CẦN KIỂM TRA] — **đạt có điều kiện** |
| 7 | Mỗi thành phần có cách kiểm tra | **Đạt** (VALIDATION §2) |
| 8 | Phụ thuộc hợp lý | **Đạt** — đã sửa: QE-02 (B4) phụ thuộc BASE-03, BASE-06 phụ thuộc QE-02 |
| 9 | Khối lượng cân bằng | 38–42 giờ/người — **đạt** |
| 10 | Kiến trúc khớp yêu cầu R1–R8 | **Đạt** |
| 11 | Cấu trúc repo hỗ trợ cài đặt | **Đạt** |
| 12 | Lịch khớp phụ thuộc | **Đạt** — Gantt dùng `after`, ngày bắt đầu là giả định |
| 13 | Rủi ro có phòng ngừa | **Đạt** (R01–R16) |
| 14 | Câu hỏi mở và giả định được ghi | **Đạt** (Q1–Q7, các mục [GĐ]) |

Khoảng trống phải giải quyết **trước khi bắt đầu viết code**: Q2 (có cần tiếng Việt không), Q3 (được dùng thư viện đến mức nào), Q5 (ghép tên vào vai trò).
