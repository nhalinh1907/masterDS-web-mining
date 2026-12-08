# Tài liệu tham khảo

Cột **XM** (xác minh): **✔** = trang đã được mở/đọc khi lập kế hoạch (05/12/2026); **○** = tài liệu chuẩn, được biết rộng rãi nhưng trang chưa được mở trong lúc lập kế hoạch — người phụ trách mở link và xác nhận trước khi trích dẫn trong báo cáo (task REP-01).

Cột **Mức**: **BB** = bắt buộc đọc (với người được ghi tên); **TK** = tham khảo thêm.

## 1. Nền tảng (bài giảng và giáo trình)

| Tài liệu | Tác giả | Năm | Loại | Phần liên quan | Dùng để | Mức | XM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Web Mining – Lecture 02: Information Retrieval (file PDF môn học) | Giảng viên môn học | — | Slide | Toàn bộ, đặc biệt mục 2–7, 9 | Định nghĩa chuẩn cho mọi công thức; nguồn của test fixture | BB (cả nhóm) | ✔ |
| Introduction to Information Retrieval — https://nlp.stanford.edu/IR-book/ | Manning, Raghavan, Schütze | 2008 | Giáo trình | Ch. 6 (TF-IDF), 8 (đánh giá), 9 (relevance feedback), 11 (BM25), 12 (language model), 18 (LSI) | Giải thích chi tiết hơn slide | TK | ○ |

## 2. Paper gốc của từng kỹ thuật

| Tài liệu | Tác giả | Năm | URL | Dùng để | Người đọc | Mức | XM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| The Probabilistic Relevance Framework: BM25 and Beyond | Robertson, Zaragoza | 2009 | Tra theo tên (Foundations and Trends in IR) | Công thức BM25, ý nghĩa k1, b | TV2 | BB | ○ |
| A Study of Smoothing Methods for Language Models Applied to Ad Hoc IR | Zhai, Lafferty | 2001 | Tra theo tên (SIGIR 2001) | Làm trơn Dirichlet cho B3 | TV2 | BB | ○ |
| Relevance-Based Language Models | Lavrenko, Croft | 2001 | Tra theo tên (SIGIR 2001) | Nền tảng của RM3 | TV2, TV4 | BB | ○ |
| Indexing by Latent Semantic Analysis | Deerwester và cộng sự | 1990 | Tra theo tên (JASIS) | LSI gốc | TV3 | TK | ○ |
| Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods | Cormack, Clarke, Büttcher | 2009 | https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf (DOI 10.1145/1571941.1572114) | Công thức RRF, hằng số k = 60; bằng chứng RRF vượt từng hệ thống riêng và Condorcet | TV3, TV5 | BB | ✔ |
| Combination of Multiple Searches (CombSUM, CombMNZ) | Fox, Shaw | 1994 | Tra theo tên (TREC-2) | Biến thể gộp so sánh với RRF | TV3 | TK | ○ |

## 3. Bằng chứng thực nghiệm hiện đại (cơ sở cho các quyết định)

| Tài liệu | Tác giả | Năm | URL | Điểm chính dùng cho dự án | Người đọc | Mức | XM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Critically Examining the "Neural Hype": Weak Baselines and the Additivity of Effectiveness Gains from Neural Ranking Models | Yang, Lu, Yang, Lin | 2019 | https://arxiv.org/abs/1904.09171 | BM25+RM3 được tinh chỉnh vượt phần lớn kết quả đã công bố trên Robust04 → lý do chọn B4 làm baseline mạnh; cách dùng cross-validation | Cả nhóm | BB | ✔ |
| The Neural Hype and Comparisons Against Weak Baselines | Lin | 2018 | https://cs.uwaterloo.ca/~jimmylin/publications/Lin_SIGIRForum2018.pdf | Vì sao phải so với baseline đã tinh chỉnh | Cả nhóm | TK | ✔ |
| The Simplest Thing That Can Possibly Work: Pseudo-Relevance Feedback Using Text Classification | Lin | 2019 | https://arxiv.org/abs/1904.08861 | Một biến thể PRF cho cải thiện cộng thêm trên BM25+RM3 — ý tưởng mở rộng cho P2 | TV4 | TK | ✔ |
| BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of IR Models | Thakur và cộng sự | 2021 | https://arxiv.org/abs/2104.08663 — code https://github.com/UKPLab/beir | BM25 bền vững khi zero-shot; re-ranking mạnh nhưng tốn tính toán → lý do gộp dense với BM25 và cân nhắc P3b | TV3, TV5 | BB | ✔ |
| A Replication Study of Dense Passage Retriever | Ma và cộng sự | 2021 | https://arxiv.org/abs/2104.05740 | Lai dense + BM25 (tổ hợp tuyến tính) cho cải thiện có ý nghĩa thống kê → cơ sở cho P1 | TV3 | BB | ✔ |
| Pretrained Transformers for Text Ranking: BERT and Beyond | Lin, Nogueira, Yates | 2021 | https://arxiv.org/abs/2010.06467 | Tổng quan dense, sparse, re-ranking, hybrid | TV3, TV5 | TK | ✔ |
| Document Expansion by Query Prediction (doc2query) | Nogueira, Yang, Lin, Cho | 2019 | https://arxiv.org/abs/1904.08375 | Mở rộng văn bản nhắm vào vocabulary mismatch; hiệu quả hơn mở rộng truy vấn trên dữ liệu của họ → P3a | TV5 | BB | ✔ |
| From doc2query to docTTTTTquery | Nogueira, Lin | 2019 | https://cs.uwaterloo.ca/~jimmylin/publications/Nogueira_Lin_2019_docTTTTTquery-v2.pdf — code https://github.com/castorini/docTTTTTquery | Bản dùng T5, cải thiện lớn so với doc2query gốc → P3a | TV5 | BB | ✔ |
| Query2doc: Query Expansion with Large Language Models | Wang, Yang, Wei | 2023 | https://arxiv.org/abs/2303.07678 (EMNLP 2023) | BM25 tăng 3–15% trên MS MARCO/TREC DL không cần fine-tune → P2b | TV4 | BB | ✔ |
| When do Generative Query and Document Expansions Fail? | Weller và cộng sự | 2023 | https://arxiv.org/abs/2309.08541 | Mở rộng thường giúp mô hình yếu nhưng không giúp mô hình mạnh → giả thuyết cần kiểm tra ở ablation | TV4, TV5 | BB | ✔ |
| A Deep Look into Neural Ranking Models for IR | Guo và cộng sự | 2019 | https://arxiv.org/abs/1903.06902 | RM3 và LTR là baseline khó vượt | TV2 | TK | ✔ |
| Dense Passage Retrieval for Open-Domain QA | Karpukhin và cộng sự | 2020 | https://arxiv.org/abs/2004.04906 | Bi-encoder dense | TV3 | TK | ○ |
| Sentence-BERT | Reimers, Gurevych | 2019 | https://arxiv.org/abs/1908.10084 | Nền tảng thư viện sentence-transformers | TV3 | TK | ○ |
| Passage Re-ranking with BERT | Nogueira, Cho | 2019 | https://arxiv.org/abs/1901.04085 | Cross-encoder re-ranking → P3b | TV5 | TK | ○ |

## 4. Thư viện và tài liệu chính thức

Chi tiết phiên bản, yêu cầu cài đặt và giấy phép **chưa được xác minh** lúc lập kế hoạch; task SETUP-01 ghi lại phiên bản thực tế vào `requirements.txt`.

| Công cụ | URL | Dùng cho | Ghi chú | XM |
| --- | --- | --- | --- | --- |
| ir_datasets | https://ir-datasets.com/ — trang Cranfield: https://ir-datasets.com/cranfield.html | Tải Cranfield (DATA-01) | Đã xác minh số lượng docs/queries/qrels | ✔ |
| ir_measures | https://ir-measur.es/ | Tính metric chuẩn để đối chiếu với code tự viết (EVAL-02) | Kiểm tra cách đặt ngưỡng nhãn liên quan | ○ |
| pytrec_eval | https://github.com/cvangysel/pytrec_eval | Phương án thay thế ir_measures | — | ○ |
| Pyserini | https://github.com/castorini/pyserini | Tham chiếu BM25 và BM25+RM3 để đối chiếu code tự viết (BASE-02, QE-02) | Cần Java (JDK) — kiểm tra phiên bản yêu cầu. Nếu cài khó, dùng `rank_bm25` thay cho đối chiếu BM25 | ○ |
| rank_bm25 | https://github.com/dorianbrown/rank_bm25 | Đối chiếu BM25 thuần Python | Biến thể idf có thể khác → so thứ tự, chấp nhận sai lệch nhỏ | ○ |
| NLTK (PorterStemmer) | https://www.nltk.org/api/nltk.stem.porter.html | Stemming (PRE-02) | Porter stemmer có sẵn trong gói, không cần tải dữ liệu | ○ |
| scikit-learn | https://scikit-learn.org/ | Danh sách stopword `ENGLISH_STOP_WORDS`; `TruncatedSVD` | — | ○ |
| SciPy | https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.linalg.svds.html | `svds` cho LSI; `scipy.stats` cho t-test, Wilcoxon | — | ○ |
| sentence-transformers | https://www.sbert.net/ | Dense bi-encoder (SEM-03), CrossEncoder (P3b) | Chọn mô hình nhỏ chạy CPU, ví dụ `BAAI/bge-small-en-v1.5` hoặc `sentence-transformers/all-MiniLM-L6-v2`; đọc model card để biết tiền tố truy vấn và giấy phép | ○ |
| Mô hình doc2query T5 | https://huggingface.co/castorini/doc2query-t5-base-msmarco | P3a | Đọc model card: cách sinh, số câu truy vấn khuyến nghị | ○ |
| Cross-encoder MS MARCO | https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2 | P3b | Đọc model card: độ dài tối đa, cách gọi | ○ |
| Streamlit | https://docs.streamlit.io/ | Demo (DEMO-*) | — | ○ |
| pytest | https://docs.pytest.org/ | Unit test | — | ○ |

## 5. Thứ tự đọc khuyến nghị

1. **Ngày 1–2 (cả nhóm):** slide L02 mục 2–4, 9; Yang và cộng sự 2019 (phần giới thiệu và kết luận).
2. **Tuần 1 (theo người):** paper bắt buộc của mình ở mục 2–3. Mỗi người viết ghi chú 5–10 dòng vào `docs/notes/<ID>.md`: công thức, tham số, kết quả họ báo cáo, điều cần chú ý khi cài đặt.
3. **Trước khi viết báo cáo:** người phụ trách mục Related Work kiểm tra mọi tài liệu ○ và chuyển thành ✔.
