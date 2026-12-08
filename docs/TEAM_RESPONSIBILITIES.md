# Phân công và tổ chức nhóm

Nhóm có 5 người **[CHỐT]**. Tên và kỹ năng từng người chưa biết **[MỞ]**, nên phân công theo **vai trò** TV1–TV5. Ở SETUP-02, nhóm ghép tên vào vai trò dựa trên kỹ năng ở cột "Kiến thức cần".

## 1. Vai trò

| Vai trò | Tên thật | Trách nhiệm chính | Gói việc | Sản phẩm | Kiến thức cần | Phụ thuộc vào | Được review bởi |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **TV1 — Hạ tầng & Demo** (kiêm điều phối) | TBD | Repo, dữ liệu, tiền xử lý, index, script tái lập, demo; chủ trì họp | SETUP, DATA (trừ DATA-02), PRE, IDX-01, INT-04, DEMO-01, DEMO-04, REP-02a | Repo chạy được, dữ liệu sạch, index, app | Python, git, cấu trúc dữ liệu, Streamlit | — (đứng đầu đường găng) | TV2 |
| **TV2 — Baseline & Đánh giá** | TBD | Bộ đánh giá dùng chung, baseline B1–B3, khoá bảng baseline, chạy test cuối | EVAL (trừ EVAL-03), BASE, INT-03, REP-02b | Script đánh giá, bảng baseline, bảng kết quả cuối | Công thức IR, thống kê cơ bản | TV1 (index, qrels), TV4 (B4) | TV4 |
| **TV3 — P1: Ngữ nghĩa & Gộp** | TBD | LSI, dense, module fusion, thực nghiệm P1 | SEM, DATA-02, DEMO-03, REP-02c | `models/lsi.py`, `models/dense.py`, `fusion.py`, bảng P1 | Đại số tuyến tính (SVD), embedding | TV1 (tiền xử lý), TV2 (đánh giá, BM25) | TV5 |
| **TV4 — P2: Mở rộng truy vấn** | TBD | Rocchio, RM3 (= B4), Query2doc, phân tích drift; nén index; đường P-R | QE, IDX-02, IDX-03, EVAL-03, DEMO-02, REP-02d | `expansion/`, `compression.py`, bảng P2 | Mô hình ngôn ngữ, PRF; (tuỳ chọn) gọi API LLM | TV2 (BM25 đã dò) | TV2 |
| **TV5 — P3 & Tích hợp & Báo cáo** | TBD | doc2query hoặc cross-encoder, chọn cấu hình cuối, ablation, phân tích lỗi; biên tập báo cáo và slide | DOC, INT-01, INT-02, INT-05, REP-01, REP-02e, REP-03, REP-04 | Bảng P3, config FINAL, báo cáo hoàn chỉnh | Transformers/Hugging Face, viết học thuật | TV2, TV3, TV4 (kết quả dev) | TV3 |

Nguyên tắc: mỗi module có **đúng một chủ**. Người khác muốn sửa module không phải của mình thì mở PR và chủ module review.

## 2. Ma trận RACI

R = làm; A = chịu trách nhiệm cuối, duyệt; C = được hỏi ý kiến; I = được thông báo.

| Gói việc | TV1 | TV2 | TV3 | TV4 | TV5 |
| --- | --- | --- | --- | --- | --- |
| Repo, môi trường, quy ước (SETUP) | R/A | C | I | I | I |
| Dữ liệu và split (DATA-01, 03, 04) | R/A | C | C | I | I |
| Báo cáo chất lượng dữ liệu (DATA-02) | A | I | R | I | I |
| Tiền xử lý, index (PRE, IDX-01) | R/A | C | C | I | I |
| Nén index (IDX-02, 03) | A | I | I | R | I |
| Bộ đánh giá (EVAL-01, 02, 04, 05) | I | R/A | I | C | C |
| Đường P-R (EVAL-03) | I | A | I | R | I |
| Baseline B1–B3 (BASE) | I | R/A | I | C | I |
| Baseline B4 = RM3 (QE-02) | I | A | I | R | I |
| P1 (SEM) | I | C | R/A | I | C |
| P2 (QE-01, 03–05) | I | C | I | R/A | C |
| P3 (DOC) | I | C | C | I | R/A |
| Cấu hình cuối, ablation (INT-01, 02) | I | C | C | C | R/A |
| Chạy test, kiểm định (INT-03) | I | R/A | I | I | C |
| Tái lập (INT-04) | R/A | C | C | I | I |
| Demo (DEMO) | R/A | I | R (DEMO-03) | R (DEMO-02) | C |
| Báo cáo và slide (REP) | R | R | R | R | R/A |

## 3. Điểm tích hợp

| ID | Điểm tích hợp | Bên giao → bên nhận | Hợp đồng | Thời điểm |
| --- | --- | --- | --- | --- |
| I1 | Dữ liệu và split | TV1 → mọi người | `data/processed/*`, `data/splits/cranfield_split.json` | Cuối tuần 1 (M1) |
| I2 | Hàm `tokenize` + `InvertedIndex` | TV1 → TV2, TV3, TV4, TV5 | API trong TECHNICAL_ARCHITECTURE §2 | Cuối tuần 1 (M1) |
| I3 | Script đánh giá + `validate_run` | TV2 → mọi người | Định dạng run TREC | Cuối tuần 1 (M1) |
| I4 | BM25 đã dò tham số | TV2 → TV4, TV5 | `Retriever` + `configs/bm25.yaml` | Giữa tuần 2 |
| I5 | B4 (RM3) | TV4 → TV2 | Run dev + config | Cuối tuần 2 (M2) |
| I6 | Module fusion | TV3 → TV5 | `irh.fusion` | Đầu tuần 3 |
| I7 | Kết quả dev P1–P3 | TV3, TV4, TV5 → TV5 | Run + bảng | Cuối tuần 3 (M3) |
| I8 | Config FINAL | TV5 → TV1 (demo), TV2 (test) | `configs/final.yaml` | Cuối tuần 3 (M3) |

Để giảm chờ đợi: trước I2 và I4, người nhận dùng bản giả (stub) có cùng giao diện. Ví dụ TV1 làm demo với một `Retriever` trả kết quả cố định trước khi có FINAL.

## 4. Quy trình làm việc và báo cáo tiến độ

| Hoạt động | Tần suất | Ai | Nội dung |
| --- | --- | --- | --- |
| Cập nhật bảng task | Khi đổi trạng thái | Chủ task | Đổi trạng thái trong bảng theo dõi (GitHub Projects hoặc bảng tính — chọn ở SETUP-02) |
| Báo cáo ngắn | 2 lần/tuần (ví dụ thứ Hai, thứ Năm) | Mọi người, trong nhóm chat | 3 dòng: đã xong, sẽ làm, đang vướng gì |
| Họp tuần | 1 lần/tuần, 45 phút | Cả nhóm, TV1 chủ trì | Xem số liệu mới, kiểm tra checkpoint, xử lý vướng mắc |
| Review mốc | Ở M1, M2, M3, M4 | Cả nhóm | Đối chiếu tiêu chí trong `VALIDATION_AND_EVALUATION.md`; ghi đạt/không đạt vào `DECISIONS.md` |
| Review code | Mỗi PR | Người review theo bảng §1 | Trong 24 giờ; dùng checklist trong VALIDATION §1 |
| Leo thang | Khi bị chặn > 1 ngày | Chủ task → TV1 | TV1 điều chỉnh phân công hoặc phạm vi |

## 5. Review chéo (vì sao chọn như vậy)

- TV2 review TV1 và TV4: TV2 là người dùng chính của index và B4.
- TV4 review TV2: TV4 cần hiểu BM25 kỹ để làm RM3.
- TV5 review TV3, TV3 review TV5: hai hướng neural, dùng chung kiến thức Hugging Face.
- Mọi bảng số trong báo cáo được TV2 đối chiếu (REP-03).
