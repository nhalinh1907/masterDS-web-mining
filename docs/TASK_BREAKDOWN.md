# Phân rã công việc (WBS)

Quy ước:

- **Người**: TV1–TV5 là vai trò (xem `TEAM_RESPONSIBILITIES.md`). Tên thật **[MỞ]** — điền ở SETUP-02.
- **Ưu tiên**: Critical (chặn người khác hoặc chặn mốc) / High / Medium / Low.
- **Công**: giờ làm ước tính, **tạm tính**, chưa gồm họp và review (~2 giờ/tuần/người).
- **Trạng thái**: tất cả đang **Chưa bắt đầu**. Chỉ chuyển sang Done khi tiêu chí nghiệm thu đã được *người review* xác nhận (`VALIDATION_AND_EVALUATION.md`).
- Tham chiếu tài liệu: `L02 s.21` = slide 21 bài giảng; tên paper xem `RESEARCH_REFERENCES.md`.

## G0 — Khởi động

| ID | Tên & mô tả | Người | Ưu tiên | Phụ thuộc | Đầu ra | Tiêu chí nghiệm thu | Cách kiểm tra | Tham chiếu | Công | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SETUP-01 | Tạo repo theo cấu trúc trong `TECHNICAL_ARCHITECTURE.md` §6: `pyproject.toml`, `requirements.txt` khoá phiên bản, `.gitignore`, ruff, pytest, `.env.example`, bảo vệ nhánh `main` | TV1 | Critical | — | Repo trên GitHub/GitLab | Một thành viên khác clone sạch, cài môi trường, `pytest` và `ruff check` chạy thành công | TV2 thử trên máy mình, ghi kết quả vào PR | §5–7 TECHNICAL_ARCHITECTURE | 4 | Chưa bắt đầu |
| SETUP-02 | Họp khởi động: chốt các mục [KN], điền tên thành viên, phân công người review, gửi giảng viên các câu hỏi Q1–Q4 trong `DECISIONS.md` | TV1 | Critical | — | `DECISIONS.md` cập nhật; biên bản `docs/notes/kickoff.md` | Mỗi câu hỏi mở có người theo dõi và hạn; mọi [KN] được đánh dấu chốt hoặc sửa | Cả nhóm đọc và bấm đồng ý trên PR | DECISIONS.md | 3 | Chưa bắt đầu |

## G1 — Dữ liệu, tiền xử lý, index (TV1, TV3, TV4)

| ID | Tên & mô tả | Người | Ưu tiên | Phụ thuộc | Đầu ra | Tiêu chí nghiệm thu | Cách kiểm tra | Tham chiếu | Công | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DATA-01 | `irh.data`: tải `cranfield` qua `ir_datasets`, xuất `docs.jsonl` (doc_id, title, text), `queries.jsonl`, `qrels.tsv` (giữ nhãn gốc), `MANIFEST.json` | TV1 | Critical | SETUP-01 | File trong `data/processed/`; `scripts/prepare_data.py` | Đúng 1.400 docs, 225 queries, 1.837 qrels; mọi ID là chuỗi; chạy lại cho checksum giống hệt | `tests/test_data.py` kiểm số lượng và kiểu ID | DATA_SOURCES §1 | 4 | Chưa bắt đầu |
| DATA-02 | Báo cáo chất lượng dữ liệu: văn bản rỗng, trùng lặp, ID trong qrels không tồn tại, phân bố nhãn và số văn bản liên quan mỗi truy vấn, độ dài văn bản | TV3 | High | DATA-01 | `docs/reports/data_quality.md` + script sinh ra nó | Có đủ mọi mục trong DATA_SOURCES §3, số liệu sinh tự động (không gõ tay) | TV1 review; chạy lại script ra đúng file | DATA_SOURCES §3 | 3 | Chưa bắt đầu |
| DATA-03 | Chốt ngưỡng nhãn liên quan (mặc định nhãn ≥ 1), sinh `qrels_binary.tsv`; liệt kê truy vấn không còn văn bản liên quan | TV1 | Critical | DATA-02 | `qrels_binary.tsv`; mục quyết định trong `DECISIONS.md` | Quyết định có lý do; số truy vấn bị loại được ghi | TV2 (người dùng qrels) xác nhận | DATA_SOURCES §3 | 2 | Chưa bắt đầu |
| DATA-04 | Chia dev 75 / test 150 cố định (seed 42), chỉ trên các truy vấn hợp lệ sau DATA-03 | TV1 | Critical | DATA-03 | `data/splits/cranfield_split.json` (commit) | Hai tập không giao nhau, hợp lại đủ truy vấn hợp lệ; trung vị số văn bản liên quan hai tập chênh ≤ 2 | Test tự động + TV2 review | DATA_SOURCES §2 | 2 | Chưa bắt đầu |
| PRE-01 | Chuẩn hoá: chữ thường, bỏ dấu câu, gạch nối → khoảng trắng, giữ chữ số; một hàm dùng chung cho cả truy vấn và văn bản | TV1 | High | SETUP-01 | `irh/preprocess.py` | `pre-processing` → `pre processing` (L02 s.27); truy vấn và văn bản đi qua cùng một hàm | Unit test | L02 s.24–27 | 3 | Chưa bắt đầu |
| PRE-02 | Stopword (`ENGLISH_STOP_WORDS`) + Porter stemming, bật/tắt qua config | TV1 | High | PRE-01 | Hàm `tokenize(text, cfg)` | `computer`, `computing`, `compute` → `comput`; `walks`, `walking` → `walk` (L02 s.26); `the` bị loại | Unit test | L02 s.25–26 | 2 | Chưa bắt đầu |
| PRE-03 | Bộ test tiền xử lý đầy đủ (chuỗi rỗng, Unicode, chỉ dấu câu, chữ số) | TV1 | High | PRE-02 | `tests/test_preprocess.py` | ≥ 10 trường hợp, tất cả xanh | CI / `pytest` | — | 2 | Chưa bắt đầu |
| IDX-01 | Inverted index: postings `<doc_id, tf, [offset]>`, độ dài văn bản, df, lưu/đọc từ `artifacts/index/` | TV1 | Critical | PRE-02, DATA-01 | `irh/index/inverted.py`, `scripts/build_index.py` | Với 3 văn bản slide 33: postings khớp *chính xác* bảng b); truy vấn "web mining" trả id1, id3 (s.35) | `tests/test_index.py` dùng fixture slide 33 | L02 s.32–35 | 5 | Chưa bắt đầu |
| IDX-02 | Nén postings: gap encoding + variable-byte; Elias gamma (tuỳ chọn); giải nén | TV4 | Medium | IDX-01 | `irh/index/compression.py` | `[4,10,300,305]` → gap `[4,6,290,5]` (s.38); gamma(9) = `0001001` (s.39); nén → giải nén toàn bộ index Cranfield bằng hệt bản gốc | `tests/test_compression.py` + kiểm tra round-trip | L02 s.38–42 | 4 | Chưa bắt đầu |
| IDX-03 | Thống kê index: kích thước từ vựng, số postings, dung lượng trước/sau nén, thời gian build | TV4 | Low | IDX-02 | `docs/reports/index_stats.md` | Số liệu sinh bằng script; có tỉ lệ nén | TV1 review | L02 s.42 | 1 | Chưa bắt đầu |

## G1 — Bộ đánh giá (TV2, TV4)

| ID | Tên & mô tả | Người | Ưu tiên | Phụ thuộc | Đầu ra | Tiêu chí nghiệm thu | Cách kiểm tra | Tham chiếu | Công | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EVAL-01 | Đọc/ghi/kiểm tra file run TREC (`validate_run`) | TV2 | Critical | SETUP-01 | `irh/eval/runio.py` | Từ chối: trùng doc trong một truy vấn, > 100 dòng, rank không tăng dần, ID không phải chuỗi; ghi → đọc lại bằng hệt | `tests/test_eval.py` | TECHNICAL_ARCHITECTURE §2.2 | 3 | Chưa bắt đầu |
| EVAL-02 | Metric tự viết (AP, P@5, P@10, R-prec, Recall@100) + wrapper `ir_measures`; xuất CSV theo từng truy vấn | TV2 | Critical | EVAL-01, DATA-03 | `irh/eval/metrics.py`, `scripts/evaluate.py` | Fixture slide 21: AP = 0,8115 ± 0,001; trên một run BM25 thật, metric tự viết và `ir_measures` lệch < 1e-6 cho mọi truy vấn | Unit test + so sánh tự động | L02 s.20–23; ir_measures | 5 | Chưa bắt đầu |
| EVAL-03 | Đường P-R 11 điểm nội suy (từng truy vấn và trung bình) + hàm vẽ | TV4 | High | EVAL-02 | `irh/eval/pr_curve.py` | Fixture slide 22 khớp bảng (sai số 0,01); precision nội suy không tăng theo recall | Unit test + nhìn biểu đồ | L02 s.22–23 | 3 | Chưa bắt đầu |
| EVAL-04 | Kiểm định: paired t-test, Wilcoxon, Holm–Bonferroni, bootstrap CI 95% của ΔMAP | TV2 | High | EVAL-02 | `irh/eval/significance.py` | Hai run giống hệt → Δ = 0, p không có ý nghĩa; kết quả t-test khớp `scipy.stats.ttest_rel` | Unit test với dữ liệu tổng hợp | TECHNICAL_ARCHITECTURE §4 | 4 | Chưa bắt đầu |
| EVAL-05 | Sinh bảng Markdown tự động từ thư mục run (MAP, P@10, R-prec, R@100, ký hiệu ý nghĩa thống kê) | TV2 | High | EVAL-02, EVAL-04 | `scripts/make_tables.py`, `results/tables/*.md` | Bảng không chứa số gõ tay; chạy lại ra cùng file | TV5 (người ghép báo cáo) review | — | 3 | Chưa bắt đầu |

## G2 — Baseline (TV2, TV4)

| ID | Tên & mô tả | Người | Ưu tiên | Phụ thuộc | Đầu ra | Tiêu chí nghiệm thu | Cách kiểm tra | Tham chiếu | Công | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BASE-00 | Đọc và ghi chú paper bắt buộc (BM25, Dirichlet, RM3, Yang 2019) | TV2 | High | SETUP-02 | `docs/notes/BASE-00.md` | Có công thức, tham số, giá trị mặc định, cảnh báo cài đặt | Thảo luận 10 phút ở họp tuần 1 | RESEARCH_REFERENCES §2–3 | 4 | Chưa bắt đầu |
| BASE-01 | B1: TF-IDF + cosine theo L02 s.11–12 (tf chuẩn hoá theo max, idf = log N/df, truy vấn Salton–Buckley) | TV2 | High | IDX-01, EVAL-02 | `models/tfidf.py`, run dev | Điểm trên ví dụ 3 văn bản tự tính tay khớp đến 1e-6; run dev hợp lệ | Unit test + `validate_run` | L02 s.11–12 | 4 | Chưa bắt đầu |
| BASE-02 | B2: BM25 tự viết; đối chiếu với Pyserini (hoặc rank_bm25 nếu Pyserini không cài được) cùng k1, b | TV2 | Critical | IDX-01, EVAL-02 | `models/bm25.py`, run dev, ghi chú đối chiếu | \|ΔMAP\| ≤ 0,01 so với bản tham chiếu; trùng trung bình top-10 ≥ 90%. Lệch hơn → tìm nguyên nhân (idf, tiền xử lý) và ghi lại | Script so sánh + TV4 review | Robertson & Zaragoza 2009 | 5 | Chưa bắt đầu |
| BASE-03 | Dò k1, b (BM25) và μ (QL) trên dev theo lưới trong TECHNICAL_ARCHITECTURE §4 | TV2 | Critical | BASE-02, BASE-04 | `results/metrics/grid_*.csv`; tham số tốt nhất trong `DECISIONS.md` | Lưới đủ; tham số được chọn chỉ dựa trên dev | Kiểm tra không có file test nào được đọc (log) | — | 2 | Chưa bắt đầu |
| BASE-04 | B3: Query Likelihood làm trơn Dirichlet | TV2 | High | IDX-01, EVAL-02 | `models/ql.py`, run dev | Không có điểm −∞ hoặc NaN với từ không có trong văn bản; tổng xác suất mô hình tài liệu xấp xỉ 1 (kiểm tra trên văn bản nhỏ) | Unit test | Zhai & Lafferty 2001; L02 s.13–14 | 3 | Chưa bắt đầu |
| QE-02 | B4: RM3 trên BM25 đã dò; dò fb_docs, fb_terms, orig_weight trên dev; đối chiếu Pyserini RM3 nếu có | TV4 | Critical | BASE-03 | `expansion/rm3.py`, run dev | B4 ≥ B2 trên dev (nếu không, ghi lại và kiểm tra code trước khi chấp nhận); \|ΔMAP\| ≤ 0,02 so với Pyserini hoặc giải thích khác biệt | Script so sánh + TV2 review | Lavrenko & Croft 2001; Yang 2019 | 6 | Chưa bắt đầu |
| BASE-06 | **Mốc M2** — khoá bảng baseline dev (B1–B4 + tham số) | TV2 | Critical | BASE-01, BASE-03, QE-02, EVAL-05 | `results/tables/baselines_dev.md`; tag git `m2-baselines` | Đủ 4 dòng, sinh tự động; cả nhóm đồng ý; sau mốc này không sửa baseline trừ khi sửa lỗi (ghi `DECISIONS.md`) | Họp review mốc M2 | — | 2 | Chưa bắt đầu |

## G3 — P1: Kênh ngữ nghĩa và gộp (TV3)

| ID | Tên & mô tả | Người | Ưu tiên | Phụ thuộc | Đầu ra | Tiêu chí nghiệm thu | Cách kiểm tra | Tham chiếu | Công | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SEM-00 | Đọc và ghi chú (Cormack 2009, Ma 2021, BEIR, Deerwester 1990) | TV3 | High | SETUP-02 | `docs/notes/SEM-00.md` | Có công thức RRF, cách gộp tuyến tính, kết luận BEIR về BM25 | Họp tuần 1 | RESEARCH_REFERENCES | 4 | Chưa bắt đầu |
| SEM-01 | LSI: ma trận term–doc, SVD rút gọn, chiếu truy vấn `q_k = Σ_k⁻¹ U_kᵀ q`, cosine | TV3 | High | PRE-02 | `models/lsi.py` | Fixture slide 48–51, k = 2, truy vấn "user interface": thứ tự c3, c1, c2, c4, c5, m4, m3, m2, m1; giá trị kỳ dị gần 3,34 và 2,54 | `tests/test_lsi.py` | L02 s.43–52 | 5 | Chưa bắt đầu |
| SEM-02 | LSI trên Cranfield (ma trận TF-IDF), dò k ∈ {50, 100, 200, 300} trên dev; đo thời gian SVD | TV3 | High | SEM-01, IDX-01, EVAL-02 | Run dev, CSV lưới | Lưới đủ; thời gian SVD ghi lại | TV2 review | — | 3 | Chưa bắt đầu |
| SEM-03 | Dense bi-encoder: thử ≤ 2 mô hình nhỏ chạy CPU, mã hoá 1.400 văn bản, cache vector, tìm vét cạn | TV3 | High | DATA-01, EVAL-01 | `models/dense.py`, `artifacts/dense/`, run dev | Dùng đúng tiền tố truy vấn theo model card; mã hoá lại ra cùng vector (sai số 1e-5); ghi thời gian mã hoá | Unit test + đọc model card | sentence-transformers | 5 | Chưa bắt đầu |
| SEM-04 | `irh.fusion`: RRF (c, trọng số), linear (min-max), CombMNZ, Borda | TV3 | Critical | EVAL-01 | `irh/fusion.py` | Fixture slide 58: Borda → b, c, a, d (điểm 16; 15; 11,5; 7,5); Reciprocal (c = 0) → c, b, a, d; văn bản thiếu trong một run không gây lỗi | `tests/test_fusion.py` | L02 s.56–58; Cormack 2009 | 4 | Chưa bắt đầu |
| SEM-05 | Thực nghiệm P1 trên dev: BM25⊕LSI, BM25⊕dense, BM25⊕LSI⊕dense; dò c, trọng số, α | TV3 | High | SEM-02, SEM-03, SEM-04, BASE-06 | Run dev, `results/tables/p1_dev.md` | Mọi cấu hình đánh giá bằng script chung; so với B2 và B4 | TV2 review bảng | — | 4 | Chưa bắt đầu |
| SEM-06 | Phân tích: văn bản lọt top-10 nhờ kênh ngữ nghĩa (không có trong top-100 BM25); tỉ lệ có nhãn liên quan / chưa có nhãn | TV3 | Medium | SEM-05 | `docs/reports/p1_analysis.md` | Có số liệu + ≥ 3 ví dụ cụ thể | TV5 review | DATA_SOURCES §3 (thiên lệch qrels) | 3 | Chưa bắt đầu |

## G3 — P2: Mở rộng truy vấn (TV4)

| ID | Tên & mô tả | Người | Ưu tiên | Phụ thuộc | Đầu ra | Tiêu chí nghiệm thu | Cách kiểm tra | Tham chiếu | Công | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| QE-00 | Đọc và ghi chú (Lavrenko & Croft, Yang 2019, Query2doc, Weller 2023, Lin 2019) | TV4 | High | SETUP-02 | `docs/notes/QE-00.md` | Có công thức RM3, tham số mặc định Pyserini, cảnh báo của Weller 2023 | Họp tuần 1 | RESEARCH_REFERENCES | 4 | Chưa bắt đầu |
| QE-01 | Rocchio giả theo L02 s.16 (α, β, top-n, giữ m từ) | TV4 | High | BASE-02 | `expansion/rocchio.py`, run dev | Ví dụ nhỏ: từ phổ biến nhất trong top-n xuất hiện trong truy vấn mở rộng; α = 1, β = 0 cho kết quả giống BM25 | Unit test | L02 s.16, s.19 | 4 | Chưa bắt đầu |
| QE-03 | Pilot Query2doc trên 20 truy vấn dev (chỉ khi Q4 được trả lời "có"): prompt, cache, chi phí | TV4 | Medium | QE-02, Q4 | `expansion/query2doc.py`, `data/llm_cache/*.jsonl` (commit) | Output được cache để chạy lại không gọi API; chi phí ước tính cho 225 truy vấn; ΔAP trên 20 truy vấn | TV5 review | Wang 2023 | 4 | Chưa bắt đầu |
| QE-04 | Query2doc cho toàn bộ truy vấn (nếu pilot không làm giảm MAP trên 20 truy vấn) | TV4 | Low | QE-03 | Run dev | Toàn bộ output cache; không gọi API trong lúc đánh giá | Kiểm tra log | — | 2 | Chưa bắt đầu |
| QE-05 | Phân tích query drift: ΔAP từng truy vấn (B4 − B2, Rocchio − B2), 3 truy vấn lợi/hại nhất kèm từ được thêm | TV4 | High | QE-02, QE-01 | `docs/reports/p2_analysis.md` + biểu đồ ΔAP | Số truy vấn bị hại được báo cáo; có ví dụ cụ thể | TV5 review | Weller 2023 | 3 | Chưa bắt đầu |
| DEMO-02 | Panel giải thích trong demo: từ được thêm vào truy vấn, văn bản chỉ xuất hiện nhờ kênh ngữ nghĩa | TV4 | Medium | DEMO-01, QE-02, SEM-05 | Thành phần trong `app/` | Hiển thị đúng cho 3 truy vấn mẫu | TV1 kiểm tra thủ công | — | 3 | Chưa bắt đầu |

## G3 — P3: Phía văn bản / re-rank (TV5)

| ID | Tên & mô tả | Người | Ưu tiên | Phụ thuộc | Đầu ra | Tiêu chí nghiệm thu | Cách kiểm tra | Tham chiếu | Công | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DOC-00 | Đọc và ghi chú (doc2query, docTTTTTquery, Nogueira & Cho, BEIR, Weller 2023) | TV5 | High | SETUP-02 | `docs/notes/DOC-00.md` | Có cách sinh truy vấn, số câu, chi phí; cách re-rank | Họp tuần 1 | RESEARCH_REFERENCES | 4 | Chưa bắt đầu |
| DOC-01 | Pilot: doc2query trên 100 văn bản và cross-encoder trên 20 truy vấn dev; ước tính thời gian CPU cho toàn bộ; viết memo chọn **một** hướng | TV5 | Critical | BASE-03 | Memo trong `DECISIONS.md` | Memo có số đo thời gian thật, ví dụ output, lý do chọn; ước tính thời gian toàn bộ ≤ 4 giờ CPU | TV3 review memo | Nogueira 2019; BEIR | 5 | Chưa bắt đầu |
| DOC-02 | Chạy hướng đã chọn trên toàn bộ: (a) sinh truy vấn cho 1.400 văn bản và đánh index lại; hoặc (b) re-rank top-100 của B4 | TV5 | High | DOC-01 | Artifact + run dev | Output đầy đủ, có checkpoint để chạy tiếp khi bị ngắt; seed cố định | Đếm số văn bản/truy vấn đã xử lý | — | 6 | Chưa bắt đầu |
| DOC-03 | Thực nghiệm P3 trên dev, dò n truy vấn sinh (a) hoặc trọng số nội suy (b) | TV5 | High | DOC-02, BASE-06 | `results/tables/p3_dev.md` | Đánh giá bằng script chung; so với B2, B4 | TV2 review | — | 3 | Chưa bắt đầu |

## G4 — Tích hợp và đánh giá cuối

| ID | Tên & mô tả | Người | Ưu tiên | Phụ thuộc | Đầu ra | Tiêu chí nghiệm thu | Cách kiểm tra | Tham chiếu | Công | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| INT-01 | **Mốc M3** — chọn cấu hình FINAL trên dev từ kết quả P1–P3; khoá config | TV5 | Critical | SEM-05, QE-05, DOC-03 | `configs/final.yaml`; tag `m3-frozen` | Lựa chọn chỉ dựa trên dev; lý do ghi `DECISIONS.md`; sau tag không đổi tham số | Họp review M3 | — | 3 | Chưa bắt đầu |
| INT-02 | Ablation: FINAL, bỏ từng thành phần (−P1, −P2, −P3), BM25 thuần | TV5 | High | INT-01 | Config + run dev | Đủ dòng ablation | TV2 review | — | 3 | Chưa bắt đầu |
| INT-03 | Chạy **một lần** trên test cho mọi hệ thống trong bảng cuối + ablation; kiểm định so với B4 (Holm) | TV2 | Critical | INT-02, EVAL-04 | `results/tables/final_test.md`, run test | Run test sinh từ config đã khoá ở commit có tag; có p-value và CI | Kiểm tra commit hash trong metadata run | — | 3 | Chưa bắt đầu |
| INT-04 | Script tái lập toàn bộ từ clone sạch (`scripts/reproduce.sh`) | TV1 | High | INT-03 | Script + hướng dẫn README | Người không viết script chạy và ra cùng bảng (sai số ≤ 0,001), trừ phần cần LLM (dùng cache) | TV3 chạy thử trên máy mình | — | 3 | Chưa bắt đầu |
| INT-05 | Phân tích lỗi hệ thống cuối: 3 truy vấn lợi nhất, 3 hại nhất so với B4, nguyên nhân | TV5 | Medium | INT-03 | `docs/reports/error_analysis.md` | Mỗi ví dụ chỉ ra thành phần gây ra thay đổi | TV4 review | — | 3 | Chưa bắt đầu |

## G5 — Demo, báo cáo, slide

| ID | Tên & mô tả | Người | Ưu tiên | Phụ thuộc | Đầu ra | Tiêu chí nghiệm thu | Cách kiểm tra | Tham chiếu | Công | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DEMO-01 | Khung Streamlit: ô truy vấn, chọn truy vấn Cranfield mẫu, hai cột BM25 \| FINAL, đánh dấu ✔ theo qrels, chọn mô hình | TV1 | High | BASE-02 (dùng FINAL giả trước INT-01) | `app/app.py` | Chạy bằng một lệnh; < 2 giây/truy vấn (không LLM) | TV4 dùng thử, ghi lỗi | Streamlit docs | 5 | Chưa bắt đầu |
| DEMO-03 | Tab "LSI toy" (slide 48–51) + metric của truy vấn đang xem (AP, P@10, đường P-R) | TV3 | Medium | DEMO-01, SEM-01, EVAL-03 | Thành phần trong `app/` | Tab LSI ra đúng thứ tự slide 51 | TV1 kiểm tra thủ công | L02 s.48–51 | 3 | Chưa bắt đầu |
| DEMO-04 | Kịch bản demo 5 phút (truy vấn minh hoạ lấy từ INT-05), bản dự phòng (video/ảnh chụp), diễn tập | TV1 | High | DEMO-02, DEMO-03, INT-05 | `report/demo_script.md`, video dự phòng | Diễn tập 2 lần trơn tru ≤ 5 phút | Cả nhóm xem | — | 2 | Chưa bắt đầu |
| REP-01 | Khung báo cáo và slide; phân mục; chuyển mọi tài liệu ○ thành ✔ trong `RESEARCH_REFERENCES.md` | TV5 | High | SETUP-02 | `report/` skeleton | Đủ 6 phần bắt buộc; mỗi mục có người phụ trách | TV1 review | — | 3 | Chưa bắt đầu |
| REP-02a | Viết: Bài toán, Dữ liệu, Hệ thống, Demo | TV1 | High | REP-01, DATA-02 | Mục báo cáo | Số liệu dẫn từ file trong `docs/reports/` | TV5 biên tập | — | 4 | Chưa bắt đầu |
| REP-02b | Viết: Baseline, Phương pháp đánh giá, Kết quả chính | TV2 | High | REP-01, INT-03 | Mục báo cáo | Mọi bảng chép từ `results/tables/` | TV5 biên tập | — | 4 | Chưa bắt đầu |
| REP-02c | Viết: P1 (phương pháp, kết quả, phân tích) | TV3 | High | REP-01, SEM-06 | Mục báo cáo | Như trên | TV5 biên tập | — | 4 | Chưa bắt đầu |
| REP-02d | Viết: P2 | TV4 | High | REP-01, QE-05 | Mục báo cáo | Như trên | TV5 biên tập | — | 4 | Chưa bắt đầu |
| REP-02e | Viết: Motivation, Related work, P3, Tích hợp, Kết luận | TV5 | High | REP-01, INT-05 | Mục báo cáo | Như trên | TV1 review | — | 4 | Chưa bắt đầu |
| REP-03 | Ghép, biên tập, đối chiếu mọi con số với `results/tables/` | TV5 | Critical | REP-02a–e | Báo cáo hoàn chỉnh | Không có số nào trong báo cáo khác với file kết quả | TV2 đối chiếu từng bảng | — | 4 | Chưa bắt đầu |
| REP-04 | Slide (~12–15) + diễn tập thuyết trình (mỗi người trình bày phần mình) | TV5 | High | REP-03, DEMO-04 | `report/slides` | Diễn tập đủ thời gian quy định **[MỞ]** | Cả nhóm | — | 3 | Chưa bắt đầu |

## Tổng công theo người (tạm tính)

| Người | Task | Tổng giờ |
| --- | --- | --- |
| TV1 | SETUP-01, SETUP-02, DATA-01, DATA-03, DATA-04, PRE-01–03, IDX-01, INT-04, DEMO-01, DEMO-04, REP-02a | 41 |
| TV2 | BASE-00–04, BASE-06, EVAL-01, EVAL-02, EVAL-04, EVAL-05, INT-03, REP-02b | 42 |
| TV3 | SEM-00–06, DATA-02, DEMO-03, REP-02c | 38 |
| TV4 | QE-00–05, IDX-02, IDX-03, EVAL-03, DEMO-02, REP-02d | 38 |
| TV5 | DOC-00–03, INT-01, INT-02, INT-05, REP-01, REP-02e, REP-03, REP-04 | 41 |

Chênh lệch giữa người nhiều và ít nhất là 4 giờ. Nếu QE-03/QE-04 bị huỷ (không có LLM), TV4 nhận thêm EVAL-05 từ TV2.
