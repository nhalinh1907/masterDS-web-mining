# Tóm tắt dự án IR-Hybrid (1 trang)

> Bản rút gọn để đọc nhanh. Chi tiết: `PROJECT_OVERVIEW.md`, `TEAM_RESPONSIBILITIES.md`, `TASK_BREAKDOWN.md`.

## Dự án làm gì

**Bài toán.** Cho một truy vấn tiếng Anh, trả về top-100 văn bản liên quan nhất trong tập **Cranfield** (1.400 văn bản, 225 truy vấn có nhãn). Đánh giá chính bằng **MAP**.

**Vấn đề cần giải.** BM25 và các mô hình từ vựng chỉ tìm được văn bản chứa đúng từ trong truy vấn. Khi tác giả dùng từ đồng nghĩa (*vocabulary mismatch*), văn bản liên quan bị bỏ sót.

**Cách làm.** Xây hệ thống truy hồi lai gồm hai kênh chạy song song rồi gộp kết quả:

- **Kênh từ vựng:** BM25, có mở rộng truy vấn (Rocchio, RM3, tuỳ chọn Query2doc).
- **Kênh ngữ nghĩa:** LSI (theo bài giảng) hoặc dense embedding.
- **Gộp:** Reciprocal Rank Fusion (RRF), so với gộp tuyến tính và CombMNZ.
- **Tuỳ chọn:** doc2query hoặc re-rank bằng cross-encoder (chọn một sau pilot).

**So sánh với 4 baseline:** TF-IDF cosine, BM25, Query Likelihood (Dirichlet), BM25+RM3. BM25+RM3 là baseline mạnh nhất, dùng làm mốc. Mục tiêu: hệ thống cuối vượt BM25+RM3 ít nhất +0,02 MAP trên tập test, có kiểm định thống kê và ablation. Nếu không đạt, nhóm vẫn nộp kết quả kèm phân tích lý do.

**Sản phẩm bàn giao:** repo chạy được, có test và tái lập được · file run TREC và bảng kết quả · báo cáo giữa kỳ đủ 6 phần (Bài toán, Motivation, Baseline, Đề xuất, Đánh giá, Demo) · slide và demo Streamlit so sánh BM25 với hệ thống lai.

**Thời gian:** khoảng 4 tuần (tạm tính), gồm 4 mốc: nền móng → khoá baseline → khoá cấu hình → kết quả cuối và bàn giao.

## 5 thành viên làm gì

Tên thật sẽ ghép vào vai trò ở buổi họp khởi động.

| Vai trò | Phụ trách | Sản phẩm chính |
| --- | --- | --- |
| **TV1 — Hạ tầng & Demo** (điều phối) | Repo, tải và chia dữ liệu, tiền xử lý, inverted index, script tái lập, demo Streamlit; chủ trì họp tuần | Dữ liệu sạch, index, app demo |
| **TV2 — Baseline & Đánh giá** | Bộ đánh giá dùng chung (MAP, P@10, R-prec, Recall@100, kiểm định), baseline TF-IDF / BM25 / QL, chạy test cuối, đối chiếu số liệu trong báo cáo | Script đánh giá, bảng baseline, bảng kết quả cuối |
| **TV3 — Kênh ngữ nghĩa & Gộp (P1)** | LSI, dense retrieval, module fusion (RRF, linear, CombMNZ), báo cáo chất lượng dữ liệu | Bảng kết quả P1, module `fusion` |
| **TV4 — Mở rộng truy vấn (P2)** | Rocchio, RM3 (chính là baseline B4), Query2doc (tuỳ chọn), phân tích query drift, nén index, đường P-R 11 điểm | Bảng kết quả P2, nén index |
| **TV5 — P3, Tích hợp & Báo cáo** | doc2query hoặc cross-encoder, chọn cấu hình cuối, ablation, phân tích lỗi; biên tập báo cáo và slide | Bảng P3, cấu hình FINAL, báo cáo hoàn chỉnh |

**Review chéo:** TV2 review TV1 và TV4 · TV4 review TV2 · TV3 và TV5 review lẫn nhau.
