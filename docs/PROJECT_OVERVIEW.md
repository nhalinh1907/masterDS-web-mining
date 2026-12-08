# Tổng quan dự án

Tài liệu này là **nguồn sự thật duy nhất** về việc nhóm xây gì và vì sao. Ký hiệu trạng thái dùng trong toàn bộ bộ tài liệu:

- **[CHỐT]** — đã được xác nhận (yêu cầu môn học hoặc người dùng đã nói rõ).
- **[KN]** — khuyến nghị của bản kế hoạch, cần nhóm đồng ý ở buổi họp khởi động (SETUP-02).
- **[GĐ]** — giả định, chưa kiểm chứng.
- **[MỞ]** — câu hỏi mở, xem `DECISIONS.md`.

## 1. Thông tin chung

| Mục | Nội dung |
| --- | --- |
| Tên dự án | IR-Hybrid: Truy hồi lai kết hợp BM25, mở rộng truy vấn và kênh ngữ nghĩa để giảm vocabulary mismatch |
| Môn học | Web Mining — Lecture 02: Information Retrieval **[CHỐT]** |
| Loại sản phẩm | Báo cáo giữa kỳ + demo **[CHỐT]** |
| Nhóm | 5 thành viên **[CHỐT]**; tên và kỹ năng từng người **[MỞ]** |
| Báo cáo phải có | Bài toán, Motivation, Baseline, Đề xuất, Đánh giá, Demo **[CHỐT]** |
| Hạn nộp, hình thức chấm | **[MỞ]** |

## 2. Bối cảnh và động lực

Hệ thống truy hồi chỉ chấm điểm những văn bản chứa ít nhất một từ của truy vấn (bài giảng L02, mục 1 và 2). Khi người dùng và tác giả dùng từ khác nhau cho cùng một khái niệm, văn bản liên quan bị loại ngay từ đầu và recall giảm. Bài giảng gọi đây là động lực của LSI (mục 7, ví dụ "picture", "image", "photo").

Ba vấn đề cụ thể:

1. **Vocabulary mismatch** làm mất văn bản liên quan dùng từ đồng nghĩa.
2. **Truy vấn ngắn** chứa ít tín hiệu; người dùng hiếm khi đánh dấu phản hồi, nên cần phản hồi *giả* (pseudo-relevance feedback, mục 3.3).
3. **Mỗi mô hình mạnh ở một chỗ**: kênh từ vựng (BM25) chính xác ở đầu danh sách, kênh ngữ nghĩa (LSI, dense) bắt được đồng nghĩa nhưng nhiễu. Gộp xếp hạng (mục 9) cho phép tận dụng cả hai.

Vì sao đáng làm: các nghiên cứu sau này cho thấy những hướng này có hiệu quả thật, đồng thời cảnh báo nhiều cải tiến "ảo" do so với baseline yếu (Yang và cộng sự, SIGIR 2019). Đề tài vì vậy vừa áp dụng đúng bài giảng, vừa rèn phương pháp thực nghiệm nghiêm túc.

## 3. Phát biểu bài toán

**Ad-hoc retrieval.** Cho tập văn bản cố định D = {d1, …, dN} và truy vấn q = q1 … qm, trả về danh sách xếp hạng top-K (K = 100) theo điểm liên quan giảm dần. Mục tiêu: văn bản liên quan xuất hiện càng sớm càng tốt, đo bằng MAP.

| | Đầu vào | Đầu ra |
| --- | --- | --- |
| Hệ thống | Truy vấn dạng văn bản tự do (tiếng Anh) | Danh sách (doc_id, rank, score), K = 100 |
| Thực nghiệm | 225 truy vấn Cranfield + qrels | File run chuẩn TREC + bảng metric |

## 4. Người dùng và tình huống sử dụng

| Đối tượng | Nhu cầu |
| --- | --- |
| Giảng viên (người chấm) | Thấy rõ bài toán, so sánh công bằng với baseline, kết quả có kiểm định |
| Nhóm sinh viên | Hiểu sâu và tự cài đặt các kỹ thuật của L02 |
| Người dùng demo | Gõ truy vấn, thấy khác biệt giữa BM25 và hệ thống lai, hiểu vì sao kết quả thay đổi |

Tình huống thực tế mà bài toán đại diện: tìm tài liệu kỹ thuật/khoa học khi người tìm không biết đúng thuật ngữ tác giả dùng (tra cứu tài liệu nội bộ, thư viện số, tìm bài báo).

## 5. Mục tiêu

### 5.1 Mục tiêu chính

Xây và đánh giá một hệ thống truy hồi lai, cho thấy (hoặc bác bỏ một cách có căn cứ) rằng kết hợp kênh từ vựng có mở rộng truy vấn với kênh ngữ nghĩa cải thiện chất lượng xếp hạng so với baseline mạnh.

### 5.2 Mục tiêu đo được **[KN]**

| ID | Mục tiêu | Cách đo | Ngưỡng |
| --- | --- | --- | --- |
| O1 | Cài đặt đúng các kỹ thuật L02 | Unit test khớp ví dụ trong slide (AP = 0,81 ở slide 21; thứ tự LSI ở slide 51; Borda/Reciprocal ở slide 58) | 100% test xanh |
| O2 | 4 baseline có bảng kết quả trên dev và test | MAP, P@10, R-prec, Recall@100 | Đủ 4 dòng; BM25 tự cài lệch ≤ 0,01 MAP so với thư viện tham chiếu |
| O3 | Hệ thống cuối vượt baseline mạnh nhất | ΔMAP trên test so với B4 (BM25+RM3) | Mục tiêu ≥ +0,02 và p < 0,05. **Không đạt vẫn là kết quả hợp lệ** nếu có ablation giải thích |
| O4 | Hiểu đóng góp từng thành phần | Ablation bỏ từng thành phần | Có bảng ablation đủ dòng |
| O5 | Demo chạy được | Truy vấn trả kết quả trong demo | < 2 giây/truy vấn với cấu hình không dùng LLM |
| O6 | Tái lập được | Người khác clone repo, chạy lệnh trong README | Ra cùng bảng số (sai khác ≤ 0,001) |

Ghi chú về O3: ngưỡng +0,02 thấp hơn mức "+5 điểm so với BM25" trong bản nháp đầu vì baseline so sánh nay là BM25+RM3, mạnh hơn BM25. Đây là con số mục tiêu, không phải dự đoán.

### 5.3 Sản phẩm bàn giao

1. Repo mã nguồn chạy được, có test.
2. File run (TREC) và bảng kết quả cho mọi hệ thống.
3. Báo cáo giữa kỳ đủ 6 phần bắt buộc.
4. Slide (~12–15 slide) và demo Streamlit.

### 5.4 Tiêu chí thành công

Dự án thành công khi O1, O2, O4, O5, O6 đạt; O3 đạt hoặc có phân tích trung thực vì sao không đạt.

## 6. Phạm vi

### 6.1 Trong phạm vi (bắt buộc)

| ID | Yêu cầu |
| --- | --- |
| R1 | Tiền xử lý theo L02 mục 5: chữ thường, bỏ dấu câu, xử lý gạch nối, stopword, Porter stemming |
| R2 | Inverted index có tần suất và vị trí (mục 6.1), nén gap + variable-byte (mục 6.4) |
| R3 | 4 baseline: TF-IDF cosine, BM25, Query Likelihood (Dirichlet), BM25+RM3 |
| R4 | 3 hướng đề xuất P1, P2, P3 (mục 7) và một hệ thống gộp cuối |
| R5 | Bộ đánh giá: MAP, P@5, P@10, R-precision, Recall@100, đường P-R 11 điểm, kiểm định thống kê |
| R6 | Mọi hệ thống xuất file run chuẩn TREC, đánh giá bằng một script chung |
| R7 | Demo web so sánh BM25 với hệ thống lai |
| R8 | Báo cáo + slide đủ 6 phần |

### 6.2 Tuỳ chọn (làm nếu còn thời gian)

- Query2doc dùng LLM (P2b) — phụ thuộc quyền truy cập LLM **[MỞ]**.
- Bộ dữ liệu thứ hai để kiểm tra khả năng tổng quát (xem `DATA_SOURCES.md`).
- Chế độ relevance feedback thật trong demo (người dùng tick văn bản liên quan, chạy Rocchio).
- Trang so sánh tốc độ truy vấn có/không nén index.

### 6.3 Ngoài phạm vi

- Crawl web, xử lý HTML, PageRank, chống spam (mục 8–10 bài giảng).
- Huấn luyện hoặc fine-tune mô hình neural; chỉ dùng mô hình có sẵn (zero-shot).
- Dữ liệu tiếng Việt (trừ khi giảng viên yêu cầu — **[MỞ]**).
- Triển khai lên server công khai.

### 6.4 Ràng buộc và phụ thuộc

- Phần cứng: laptop sinh viên, có thể không có GPU **[GĐ]**. Mọi thành phần bắt buộc phải chạy được bằng CPU trên 1.400 văn bản.
- Thời gian: khoảng 4 tuần **[GĐ]**.
- Phụ thuộc ngoài: thư viện `ir_datasets` để tải Cranfield; mô hình Hugging Face cho P1 (dense) và P3; API LLM cho P2b (tuỳ chọn).

## 7. Giải pháp đề xuất

### 7.1 Ý tưởng tổng thể **[KN]**

Hai kênh xếp hạng chạy song song rồi gộp:

- **Kênh từ vựng**: BM25, có mở rộng truy vấn (P2) và/hoặc mở rộng văn bản (P3a).
- **Kênh ngữ nghĩa**: LSI (cổ điển, đúng bài giảng) hoặc dense bi-encoder (hiện đại) (P1).
- **Gộp**: Reciprocal Rank Fusion (RRF); so với gộp tuyến tính và CombMNZ.
- **Tuỳ chọn P3b**: re-rank top-100 bằng cross-encoder.

### 7.2 Baseline (4)

| ID | Mô hình | Mục bài giảng | Vai trò |
| --- | --- | --- | --- |
| B1 | TF-IDF + cosine | 2.2 | Baseline kinh điển |
| B2 | Okapi BM25 (dò k1, b trên dev) | 2.2 | Baseline chuẩn |
| B3 | Query Likelihood, làm trơn Dirichlet | 2.3 | Baseline xác suất |
| B4 | BM25 + RM3 | 3.3 | **Baseline mạnh** — mốc để đánh giá đề xuất |

Boolean (mục 2.1) chỉ nhắc trong báo cáo để minh hoạ vì sao cần xếp hạng; không đưa vào bảng.

### 7.3 Hướng đề xuất (3) và hệ thống cuối

| ID | Hướng | Câu hỏi nghiên cứu | Biến thể so sánh |
| --- | --- | --- | --- |
| P1 | Kênh ngữ nghĩa + gộp | RQ1: Kênh ngữ nghĩa bổ sung gì cho BM25? LSI cổ điển hay dense hiện đại tốt hơn khi gộp? | LSI; dense; BM25⊕LSI; BM25⊕dense (⊕ = RRF) |
| P2 | Mở rộng truy vấn | RQ2: Mở rộng truy vấn giúp bao nhiêu, làm hại truy vấn nào? | Rocchio (giả), RM3 tinh chỉnh, Query2doc (tuỳ chọn) |
| P3 | Xử lý phía văn bản / re-rank | RQ3: Thêm thông tin cho văn bản hoặc re-rank có vượt mở rộng truy vấn không? | P3a doc2query; P3b cross-encoder re-rank. **Chọn 1 sau pilot** (DOC-01) |
| FINAL | Hệ thống gộp | RQ4: Kết hợp tốt nhất là gì, mỗi phần đóng góp bao nhiêu? | Cấu hình tốt nhất trên dev + ablation |

### 7.4 Vì sao chọn cách này

- Mỗi thành phần ánh xạ trực tiếp vào một mục của L02 (PRF 3.3, LSI 7, meta-search 9, đánh giá 4).
- Có bằng chứng từ paper: RRF vượt từng hệ thống riêng và Condorcet (Cormack và cộng sự, 2009); BM25+RM3 là baseline khó vượt (Yang và cộng sự, 2019); BM25 bền vững trong zero-shot và nên được gộp với dense thay vì bị thay thế (Thakur và cộng sự, 2021). Chi tiết ở `RESEARCH_REFERENCES.md`.
- Chạy được bằng CPU trên 1.400 văn bản.

### 7.5 Phương án đã cân nhắc

| Phương án | Ưu | Nhược | Quyết định |
| --- | --- | --- | --- |
| Chỉ LSI + PRF (bản nháp 3 người) | Bám sát bài giảng | Bằng chứng hiện đại cho LSI yếu; ít việc cho 5 người | Giữ LSI làm biến thể trong P1 |
| Chỉ dense retrieval | Hiện đại | BEIR cho thấy dense thuần có thể thua BM25 khi khác miền dữ liệu | Dùng dense *gộp với* BM25 |
| Learning-to-rank (Ranking SVM, LambdaMART) | Mạnh | Cần nhiều nhãn hơn Cranfield có; vượt quá phạm vi giữa kỳ | Ngoài phạm vi |
| Fine-tune mô hình neural | Có thể mạnh nhất | Cần GPU, dữ liệu huấn luyện | Ngoài phạm vi |
| Dữ liệu tiếng Việt | Gần thực tế VN | Cần tách từ, khó tìm tập có qrels sạch | Ngoài phạm vi, trừ khi bị yêu cầu |
