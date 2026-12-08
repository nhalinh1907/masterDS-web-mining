# Kiểm soát chất lượng và giao thức đánh giá

Mục tiêu của tài liệu: phát hiện sai hướng **sớm**, trước khi tốn nhiều công. Mỗi gói việc có Definition of Done, tiêu chí nghiệm thu quan sát được, cách kiểm tra, checkpoint và dấu hiệu cảnh báo.

## 1. Definition of Done chung (áp dụng cho mọi task)

Một task chỉ được đánh dấu **Done** khi:

- [ ] Đầu ra nằm trong repo đúng vị trí ghi ở `TASK_BREAKDOWN.md`.
- [ ] Mọi tiêu chí nghiệm thu của task được đáp ứng, có bằng chứng (output test, bảng số, ảnh chụp) dán trong PR.
- [ ] `pytest` và `ruff check` xanh trên nhánh đã merge.
- [ ] Code mới có test; hàm public có type hint và docstring một dòng.
- [ ] Không có tham số gõ cứng trong code thực nghiệm; mọi tham số đi qua config.
- [ ] Người review (theo `TEAM_RESPONSIBILITIES.md`) đã duyệt PR.
- [ ] Nếu task tạo ra quyết định (chọn tham số, ngưỡng, phương án) thì đã ghi vào `DECISIONS.md`.
- [ ] Không đọc dữ liệu test trừ task INT-03.

Checklist cho người review PR: chạy lại test trên máy mình; kiểm tra tiêu chí nghiệm thu bằng bằng chứng, không tin lời mô tả; kiểm tra run được sinh bằng script chung.

## 2. Tiêu chí theo gói việc

### 2.1 Dữ liệu và tiền xử lý (DATA, PRE)

| | Nội dung |
| --- | --- |
| DoD riêng | Script `prepare_data.py` tái tạo toàn bộ `data/processed/` từ đầu; `MANIFEST.json` có checksum |
| Nghiệm thu | 1.400 / 225 / 1.837; mọi ID là chuỗi; split không giao nhau; test stemming theo slide 26 |
| Kiểm tra | Unit test; chạy hai lần so checksum; người khác chạy trên máy khác |
| Checkpoint | C1: tải được và đếm đúng (ngày 2). C2: báo cáo chất lượng xong, ngưỡng nhãn chốt (ngày 4). C3: split commit (ngày 5) |
| Không đạt thì | Số lượng lệch → kiểm tra phiên bản `ir_datasets`, mở issue, báo TV2 trước khi ai dùng dữ liệu |

### 2.2 Index (IDX)

| | Nội dung |
| --- | --- |
| DoD riêng | Lưu/đọc index cho ra đối tượng bằng nhau; nén là tuỳ chọn, không làm chậm đường găng |
| Nghiệm thu | Fixture slide 33 khớp chính xác; nén → giải nén khớp toàn bộ |
| Kiểm tra | Unit test; so sánh df của 20 từ ngẫu nhiên với cách đếm thô bằng Python |
| Checkpoint | C1: fixture slide 33 xanh. C2: index Cranfield đầy đủ + thống kê |

### 2.3 Bộ đánh giá (EVAL) — **ưu tiên cao nhất, vì mọi kết luận dựa vào nó**

| | Nội dung |
| --- | --- |
| DoD riêng | Metric tự viết khớp `ir_measures`; `validate_run` chạy trước mọi lần đánh giá |
| Nghiệm thu | AP slide 21 = 0,8115 ± 0,001; lệch với `ir_measures` < 1e-6 trên mọi truy vấn; P-R slide 22 khớp |
| Kiểm tra | So với thư viện tham chiếu; ca biên: truy vấn không có văn bản liên quan nào trong run (AP = 0), run rỗng, run toàn văn bản liên quan (AP = 1) |
| Checkpoint | C1: fixture slide 21 xanh (tuần 1, ngày 3). C2: đối chiếu với `ir_measures` trên run BM25 thật. C3: kiểm định thống kê xong (tuần 2) |
| Không đạt thì | Không ai được báo cáo số liệu cho đến khi C2 đạt |

### 2.4 Baseline (BASE, QE-02)

| | Nội dung |
| --- | --- |
| DoD riêng | Mỗi baseline có run dev, config, tham số đã dò; được đối chiếu với bản cài đặt tham chiếu khi có |
| Nghiệm thu | BM25 lệch bản tham chiếu ≤ 0,01 MAP; B4 ≥ B2 trên dev; thứ tự hợp lý: B1 ≤ B2 (thường gặp trong tài liệu, nếu ngược lại phải điều tra trước khi chấp nhận) |
| Kiểm tra | So với Pyserini/rank_bm25; ví dụ tính tay cho TF-IDF |
| Checkpoint | C1: BM25 mặc định (k1 = 1,2; b = 0,75) chạy và khớp tham chiếu. C2: lưới tham số xong. C3: **M2** bảng baseline khoá |

### 2.5 Hướng đề xuất (SEM, QE, DOC)

| | Nội dung |
| --- | --- |
| DoD riêng | Mỗi biến thể có run dev sinh từ config; bảng so với B2 và B4; phân tích theo truy vấn |
| Nghiệm thu | Cài đặt đúng theo fixture (LSI slide 51, fusion slide 58); kết quả dev được đánh giá bằng script chung |
| Kiểm tra | Fixture; kiểm tra tính hợp lý (sanity check) bên dưới |
| Checkpoint | C1 (tuần 1): ghi chú paper + kế hoạch thực nghiệm 1 trang (biến thể, lưới tham số, ngân sách thời gian). C2 (đầu tuần 2): prototype trên 10 truy vấn dev chạy đầu-cuối. C3 (cuối tuần 2): kết quả dev đầy đủ cho cấu hình mặc định. C4 (cuối tuần 3): dò tham số + phân tích xong → **M3** |
| Không đạt thì | Ở C2 mà kết quả tệ hơn B2 rất nhiều (MAP thấp hơn quá 50%) → kiểm tra lỗi trước (tiền xử lý không khớp, ID sai, điểm đảo dấu) rồi mới kết luận phương pháp kém |

Sanity check bắt buộc cho mọi mô hình mới:

1. Truy vấn là chính tiêu đề của một văn bản → văn bản đó phải nằm trong top-3.
2. Fusion của một run với chính nó → thứ tự không đổi.
3. RM3 với `orig_weight = 1` → kết quả bằng B2. Rocchio với β = 0 → bằng B2.
4. RRF với một run duy nhất → thứ tự không đổi.

### 2.6 Tích hợp và đánh giá cuối (INT)

| | Nội dung |
| --- | --- |
| DoD riêng | Config khoá bằng tag git trước khi chạy test; test chạy đúng một lần |
| Nghiệm thu | Bảng cuối có MAP, P@10, R-prec, R@100, ký hiệu ý nghĩa thống kê, CI 95%; ablation đủ dòng |
| Kiểm tra | Metadata của mỗi run test chứa commit hash trùng tag `m3-frozen`; người khác chạy `reproduce.sh` ra cùng số |
| Checkpoint | M3 (khoá) → M4 (kết quả test) |

### 2.7 Demo và báo cáo (DEMO, REP)

| | Nội dung |
| --- | --- |
| Nghiệm thu | Demo chạy bằng một lệnh, kịch bản ≤ 5 phút; báo cáo đủ 6 phần bắt buộc; mọi con số khớp `results/tables/` |
| Kiểm tra | Diễn tập; TV2 đối chiếu từng bảng; người không viết đọc lại từng mục |

## 3. Giao thức đánh giá thực nghiệm

| Mục | Quy định |
| --- | --- |
| Dữ liệu | Cranfield, ngưỡng nhãn theo DATA-03; dev 75 / test 150 (DATA-04) |
| Độ sâu | Top-100 mỗi truy vấn |
| Metric chính | MAP |
| Metric phụ | P@5, P@10, R-precision, Recall@100, đường P-R 11 điểm |
| So sánh chính | FINAL và từng hướng so với **B4** (baseline mạnh); thêm so với B2 |
| Kiểm định | Paired t-test trên AP từng truy vấn, α = 0,05, hiệu chỉnh Holm khi so nhiều hệ thống; Wilcoxon làm kiểm tra phụ; bootstrap CI 95% cho ΔMAP |
| Dò tham số | Chỉ trên dev. Ngân sách: tối đa ~50 cấu hình mỗi hướng để giảm rủi ro "khớp quá" dev |
| Test | Chạy một lần sau M3. Nếu phát hiện lỗi code sau khi chạy test: sửa, ghi vào `DECISIONS.md`, chạy lại *toàn bộ* bảng và nói rõ trong báo cáo |
| Báo cáo kết quả âm | Bắt buộc báo cáo cả biến thể không cải thiện |
| Thiên lệch nhãn | Báo cáo tỉ lệ văn bản chưa gán nhãn trong top-10 của mỗi hệ thống |

## 4. Dấu hiệu sai hướng (red flags) và hành động

| Dấu hiệu | Có thể do | Hành động |
| --- | --- | --- |
| Đếm dữ liệu khác 1.400 / 225 / 1.837 | Phiên bản thư viện; lỗi đọc | Dừng mọi task phụ thuộc; TV1 điều tra trong ngày |
| Metric tự viết khác `ir_measures` | Ngưỡng nhãn khác nhau; ID số/chuỗi; xử lý bằng điểm | Không báo cáo số nào; sửa trước |
| BM25 tự viết lệch tham chiếu > 0,01 MAP | Tiền xử lý khác; biến thể idf | Chạy cả hai với cùng token; ghi khác biệt; nếu chỉ do tiền xử lý thì chấp nhận và ghi lại |
| Mô hình mới tốt hơn baseline một cách bất thường (ví dụ +0,2 MAP) | Rò rỉ test/qrels; dùng nhãn khi xếp hạng | Kiểm tra code có đọc qrels không; chạy sanity check |
| LSI không ra đúng thứ tự slide 51 | Dùng V_k thay vì V_kΣ_k (hoặc ngược lại); ma trận đảo chiều | Thử cả hai cách, ghi cách nào khớp slide vào `DECISIONS.md` |
| Dense/doc2query chạy > 4 giờ CPU | Mô hình quá lớn; batch nhỏ | Đổi mô hình nhỏ hơn; giảm số truy vấn sinh; hoặc chuyển P3 sang hướng còn lại |
| Kết quả dev thay đổi giữa các lần chạy | Thiếu seed; thứ tự từ điển; tie-break | Cố định seed, tie-break theo `doc_id` |
| Một người sửa tham số sau M3 | Áp lực kết quả | Không chấp nhận, trừ sửa lỗi có ghi `DECISIONS.md` |
| Task "gần xong" quá 3 ngày | Phạm vi mơ hồ; vướng kỹ thuật | Báo TV1; tách task nhỏ hơn hoặc cắt phạm vi |
| Một tham chiếu không mở được hoặc nội dung khác mô tả | Link sai, trích dẫn sai | Không trích dẫn; tìm nguồn gốc; cập nhật `RESEARCH_REFERENCES.md` |
| Không có quyền dùng LLM (Q4) | Chi phí, chính sách | Bỏ QE-03/04, phạm vi P2 còn Rocchio + RM3 + phân tích drift |
