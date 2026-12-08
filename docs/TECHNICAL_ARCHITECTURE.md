# Kiến trúc kỹ thuật

Mọi thành phần giao tiếp với nhau qua **hai hợp đồng dữ liệu**: (1) index dùng chung và (2) file run chuẩn TREC. Nhờ vậy 5 người làm song song mà kết quả vẫn so sánh được và bước gộp chỉ cần đọc file.

## 1. Kiến trúc tổng thể

```mermaid
flowchart TD
    subgraph Offline["Offline (chạy một lần)"]
        A[ir_datasets: cranfield] --> B[data/loader<br/>xuất JSONL + split]
        B --> C[preprocess<br/>chuẩn hoá, stopword, Porter]
        C --> D[index<br/>inverted index + nén]
        C --> E[lsi<br/>ma trận TF-IDF → SVD k chiều]
        B --> F[dense encoder<br/>vector văn bản]
        B --> G[doc2query<br/>văn bản mở rộng - P3a]
        G --> C
    end
    subgraph Online["Online (mỗi truy vấn)"]
        Q[Truy vấn] --> QP[preprocess]
        QP --> R1[B1-B3: TF-IDF / BM25 / QL]
        QP --> QE[query expansion<br/>Rocchio / RM3 / Query2doc - P2]
        QE --> R2[BM25 lượt 2]
        QP --> R3[LSI / dense - P1]
        R1 & R2 & R3 --> FU[fusion<br/>RRF / linear / CombMNZ]
        FU --> RR[re-rank cross-encoder<br/>tuỳ chọn - P3b]
        RR --> OUT[Run: top-100]
    end
    D --> R1
    D --> R2
    E --> R3
    F --> R3
    OUT --> EV[eval<br/>ir_measures + metric tự viết]
    EV --> RES[results/tables, figures]
    OUT --> APP[app Streamlit]
```

## 2. Module và hợp đồng

| Module | Trách nhiệm | Đầu vào | Đầu ra | Phụ thuộc | Test | Chủ |
| --- | --- | --- | --- | --- | --- | --- |
| `irh.data` | Tải Cranfield, xuất JSONL, tạo split, áp ngưỡng nhãn | `ir_datasets` | `data/processed/{docs,queries}.jsonl`, `qrels.tsv`, `data/splits/cranfield_split.json` | — | `tests/test_data.py` | TV1 |
| `irh.preprocess` | Chuẩn hoá văn bản theo L02 mục 5 | `str` | `list[str]` token | NLTK, sklearn | `tests/test_preprocess.py` | TV1 |
| `irh.index` | Inverted index có tf, offset; nén gap + v-byte; thống kê | token theo văn bản | đối tượng `InvertedIndex` (lưu `artifacts/index/`) | preprocess | `tests/test_index.py`, `tests/test_compression.py` | TV1 |
| `irh.models.*` | Mô hình xếp hạng, đều cài `Retriever` | `InvertedIndex`, cấu hình | `Run` | index | `tests/test_models.py` | TV2 (B1–B4), TV3 (LSI, dense), TV5 (P3) |
| `irh.expansion` | Rocchio, RM3, Query2doc | truy vấn + run lượt 1 | truy vấn mở rộng có trọng số | index, models | `tests/test_expansion.py` | TV4 |
| `irh.fusion` | RRF, linear (chuẩn hoá min-max), CombMNZ, Borda | danh sách `Run` | `Run` | — | `tests/test_fusion.py` (fixture slide 58) | TV3 |
| `irh.eval` | Đọc/ghi/kiểm tra run, metric, P-R 11 điểm, kiểm định, bảng | run + qrels | `results/metrics/*.csv`, `results/tables/*.md` | ir_measures, scipy | `tests/test_eval.py` (fixture slide 21) | TV2 |
| `scripts/` | Lệnh chạy: chuẩn bị dữ liệu, chạy thực nghiệm theo config, đánh giá | config YAML | run, bảng | tất cả | smoke test | TV1, TV5 |
| `app/` | Demo Streamlit | index, mô hình đã lưu | giao diện | tất cả | kiểm tra thủ công theo kịch bản | TV1 |

### 2.1 Giao diện `Retriever` (bắt buộc cho mọi mô hình)

```python
class Retriever(Protocol):
    name: str                                  # trùng cột tag trong file run
    def search(self, query: str, k: int = 100) -> list[tuple[str, float]]:
        """Trả về [(doc_id, score)] đã sắp giảm dần theo score, dài tối đa k."""
    def batch_search(self, queries: dict[str, str], k: int = 100) -> Run: ...
```

`Run = dict[query_id, list[(doc_id, score)]]`. Mọi ID là `str`. Tie-break khi bằng điểm: `doc_id` tăng dần (để kết quả tất định).

### 2.2 Định dạng file run (TREC)

```text
<query_id> Q0 <doc_id> <rank> <score> <run_tag>
1 Q0 184 1 23.4410 bm25_k1.2_b0.75
```

- Rank bắt đầu từ 1, tối đa 100 dòng mỗi truy vấn, không trùng `doc_id` trong một truy vấn.
- Tên file: `results/runs/<split>/<run_tag>.trec`. `run_tag` mô tả cấu hình, không có khoảng trắng.
- `irh.eval.validate_run()` phải chạy trước mọi lần đánh giá; file sai định dạng bị từ chối.

### 2.3 Cấu hình

Mỗi thực nghiệm là một file `configs/<tên>.yaml`, ví dụ:

```yaml
run_tag: bm25_rm3_fb10_t20_w0.5
retriever: bm25
params: {k1: 1.2, b: 0.75}
expansion: {method: rm3, fb_docs: 10, fb_terms: 20, orig_weight: 0.5}
split: dev
k: 100
seed: 42
```

Không có hằng số "ma thuật" trong code thực nghiệm: mọi tham số đi qua config.

## 3. Phương pháp cài đặt theo giai đoạn

| Giai đoạn | Làm gì | Vì sao cần | Cách làm | Kết quả trung gian | Phụ thuộc | Khó khăn dự kiến |
| --- | --- | --- | --- | --- | --- | --- |
| G0 Khởi động | Repo, môi trường, chốt câu hỏi mở | Tránh làm lại | Họp 60 phút, ghi `DECISIONS.md` | Repo chạy `pytest` rỗng | — | Chưa có câu trả lời của giảng viên |
| G1 Nền móng | Dữ liệu, tiền xử lý, index, bộ đánh giá | Mọi thứ khác dựa vào | Như bảng module | Báo cáo chất lượng dữ liệu; test fixture slide 21, 33 xanh | G0 | Ngưỡng nhãn; ID chuỗi/số |
| G2 Baseline | B1–B4, dò tham số trên dev | Mốc so sánh | Grid search nhỏ | Bảng baseline khoá (M2) | G1 | BM25 tự viết lệch thư viện |
| G3 Đề xuất | P1, P2, P3 song song | Trả lời RQ1–RQ3 | Mỗi người một nhánh | Kết quả dev từng hướng | G2 (bộ đánh giá, BM25) | Mô hình neural chậm trên CPU; LLM không có quyền truy cập |
| G4 Tích hợp | Gộp, ablation, chạy test một lần | RQ4, kết luận | Chọn cấu hình trên dev, khoá, chạy test | Bảng cuối + kiểm định | G3 | Nhiều tổ hợp → cần giới hạn |
| G5 Trình bày | Demo, báo cáo, slide | Sản phẩm bàn giao | — | Diễn tập | G4 | Dồn việc cuối kỳ |

## 4. Thuật toán và công thức chính

**BM25** (B2, kênh từ vựng):

```text
score(q,d) = Σ_{t∈q} log((N − df_t + 0.5)/(df_t + 0.5) + 1) · f_{t,d}(k1+1) / (f_{t,d} + k1(1 − b + b·dl/avdl))
```

Ghi chú: có nhiều biến thể idf; "+1" trong log tránh idf âm (cách dùng của Lucene/Pyserini). Chọn một biến thể, ghi vào `DECISIONS.md`, giữ nhất quán. Dò k1 ∈ {0.6, 0.9, 1.2, 1.5, 2.0}, b ∈ {0.3, 0.5, 0.75, 0.9}.

**Query Likelihood – Dirichlet** (B3): `log P(q|d) = Σ_{t∈q} f_{t,q} · log((f_{t,d} + μ·P(t|C)) / (dl + μ))`, μ ∈ {100, 500, 1000, 2000}.

**RM3** (B4, P2): lấy `fb_docs` văn bản đầu, ước lượng phân phối từ `P(t|R) ∝ Σ_d P(t|d)·P(q|d)`, giữ `fb_terms` từ cao nhất, nội suy với truy vấn gốc theo trọng số `orig_weight`. Dò fb_docs ∈ {5, 10, 20}, fb_terms ∈ {10, 20, 40}, orig_weight ∈ {0.3, 0.5, 0.7}.

**Rocchio giả** (P2, theo slide 16): `q_e = α·q + β·tâm(top-n)`, không có tập không liên quan.

**LSI** (P1): `A ≈ U_k Σ_k V_kᵀ`, truy vấn `q_k = Σ_k⁻¹ U_kᵀ q`, cosine với hàng của `V_k`. Dò k ∈ {50, 100, 200, 300}.

**Dense** (P1): mã hoá văn bản (`title + text`) và truy vấn bằng bi-encoder, cosine/inner product, tìm kiếm vét cạn (1.400 vector — không cần FAISS).

**RRF**: `score(d) = Σ_i w_i / (c + rank_i(d))`. Mặc định c = 60 (Cormack và cộng sự, 2009), w_i = 1. Với c = 0 và w_i = 1 thì trùng Reciprocal Ranking trong slide 57. Văn bản không xuất hiện trong run i đóng góp 0.

**Linear fusion**: chuẩn hoá min-max điểm từng run theo truy vấn rồi `α·s1 + (1−α)·s2`.

**doc2query** (P3a): sinh n truy vấn cho mỗi văn bản (n ∈ {5, 10, 20}), nối vào văn bản, đánh index lại, chạy BM25.

**Cross-encoder** (P3b): chấm lại top-100 của hệ thống tốt nhất bằng cross-encoder; tuỳ chọn gộp điểm với BM25.

**Kiểm định**: paired t-test trên AP từng truy vấn (và Wilcoxon signed-rank làm kiểm tra phụ). Khi so nhiều hệ thống với B4, dùng hiệu chỉnh Holm–Bonferroni. Báo cáo p-value và khoảng tin cậy 95% của ΔMAP (bootstrap 10.000 lần).

## 5. Công nghệ

| Công nghệ | Mục đích | Vì sao chọn | Thay thế |
| --- | --- | --- | --- |
| Python ≥ 3.10 **[GĐ]** | Ngôn ngữ chính | Hệ sinh thái IR/ML | — |
| NumPy, SciPy | Ma trận thưa, SVD, kiểm định | Chuẩn, đủ nhanh cho 1.400 văn bản | scikit-learn `TruncatedSVD` |
| NLTK | Porter stemmer | Đúng thuật toán bài giảng nhắc đến | `PyStemmer` |
| scikit-learn | Danh sách stopword tiếng Anh | Không cần tải dữ liệu riêng | Danh sách NLTK |
| ir_datasets | Tải Cranfield | Một dòng lệnh, có qrels | Tải thủ công từ Glasgow |
| ir_measures | Metric tham chiếu | Chuẩn TREC, tránh lỗi tự viết | pytrec_eval |
| Pyserini (tuỳ chọn) | Đối chiếu BM25, RM3 | Bản cài đặt tham chiếu được dùng trong Yang và cộng sự 2019 | rank_bm25 (chỉ BM25) |
| sentence-transformers | Dense, cross-encoder | API đơn giản, chạy CPU | Hugging Face transformers thuần |
| transformers | doc2query T5 | Mô hình có sẵn trên Hugging Face | — |
| pandas, matplotlib | Bảng, biểu đồ | Quen thuộc | — |
| Streamlit | Demo | Nhanh, không cần frontend | Gradio |
| PyYAML | Config | Đơn giản | Hydra (quá phức tạp cho dự án này) |
| pytest | Test | Chuẩn | — |

Không dùng: cơ sở dữ liệu, Docker, FAISS, Elasticsearch — không cần ở quy mô 1.400 văn bản.

## 6. Cấu trúc repo

```text
ir-hybrid/
├── README.md                  # giới thiệu, cài đặt, lệnh chạy
├── CLAUDE.md                  # hướng dẫn cho coding agent
├── requirements.txt           # phiên bản cố định (SETUP-01)
├── requirements-neural.txt    # sentence-transformers, transformers (PyTorch)
├── pyproject.toml             # cấu hình package irh, ruff, pytest
├── .gitignore                 # data/raw, data/processed, artifacts/, .venv
├── configs/                   # mỗi thực nghiệm một YAML
├── data/
│   ├── raw/                   # (gitignore) cache ir_datasets nếu trỏ vào đây
│   ├── processed/             # (gitignore) docs.jsonl, queries.jsonl, qrels.tsv, MANIFEST.json
│   └── splits/                # cranfield_split.json — CÓ commit
├── src/irh/
│   ├── data.py
│   ├── preprocess.py
│   ├── index/                 # inverted.py, compression.py
│   ├── models/                # base.py (Retriever), tfidf.py, bm25.py, ql.py, lsi.py, dense.py, rerank.py
│   ├── expansion/             # rocchio.py, rm3.py, query2doc.py
│   ├── docexp/                # doc2query.py (P3a)
│   ├── fusion.py
│   └── eval/                  # runio.py, metrics.py, pr_curve.py, significance.py, tables.py
├── scripts/                   # prepare_data.py, build_index.py, run_experiment.py, evaluate.py, make_tables.py
├── tests/
│   ├── fixtures/              # dữ liệu từ slide: slide21_ranking.json, slide48_lsi.json, slide58_fusion.json
│   └── test_*.py
├── artifacts/                 # (gitignore) index, ma trận SVD, vector dense, doc2query output
├── results/
│   ├── runs/{dev,test}/       # file .trec — CÓ commit (nhỏ, cần cho tái lập)
│   ├── metrics/               # CSV từng truy vấn
│   ├── tables/                # bảng Markdown cho báo cáo
│   └── figures/
├── app/app.py                 # Streamlit
├── notebooks/                 # chỉ để khám phá; không chứa logic dùng ở nơi khác
├── report/                    # báo cáo, slide, hình
└── docs/                      # bộ tài liệu kế hoạch này + notes/
```

Không tạo thư mục rỗng trước khi cần.

## 7. Quy ước

### 7.1 Code

- Định dạng và lint: `ruff format` + `ruff check`; bắt buộc trước khi mở PR.
- Kiểu dữ liệu: type hint cho mọi hàm public.
- Tên: module/hàm `snake_case`, lớp `PascalCase`, hằng `UPPER_CASE`. Tên mô hình trong run tag: chữ thường, nối bằng `_`.
- Tất định: mọi chỗ có ngẫu nhiên nhận `seed` từ config.
- Notebook không chứa logic duy nhất: hàm nào dùng lại phải nằm trong `src/irh/`.

### 7.2 Git

- Nhánh `main` luôn chạy được và test xanh; cấm push trực tiếp.
- Nhánh tính năng: `<loại>/<task-id>-<mô-tả-ngắn>`, ví dụ `feat/BASE-02-bm25`, `fix/EVAL-02-ap-ties`, `exp/QE-02-rm3-grid`.
- Pull request: ít nhất **1 người review** (người review theo `TEAM_RESPONSIBILITIES.md`), mô tả nêu task ID và bằng chứng nghiệm thu (test, bảng số).
- Commit theo Conventional Commits có task ID: `feat(bm25): add Robertson idf variant [BASE-02]`. Loại: `feat`, `fix`, `test`, `exp`, `docs`, `refactor`, `chore`.

### 7.3 Môi trường và artifact

- Mỗi người dùng `.venv` riêng từ `requirements.txt` đã khoá phiên bản.
- Khoá truy cập API (nếu dùng LLM) đặt trong `.env`, **không commit**; có `.env.example`.
- Artifact lớn (index, vector, output doc2query) không commit; tái tạo được bằng script. File run và bảng kết quả **có** commit để giảng viên và cả nhóm kiểm tra.
- Mỗi run có file `results/runs/<split>/<run_tag>.yaml` đi kèm: bản sao config + git commit hash + thời gian chạy.
