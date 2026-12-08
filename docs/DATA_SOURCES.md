# Nguồn dữ liệu

Dự án **không cần tự thu thập dữ liệu**. Bộ dữ liệu chính là Cranfield, tải qua thư viện `ir_datasets`. Các ví dụ trong slide bài giảng được dùng làm dữ liệu kiểm thử (test fixture).

Mức độ xác minh: thông tin Cranfield bên dưới đã đối chiếu với trang tài liệu của `ir_datasets` (https://ir-datasets.com/cranfield.html), xem ngày 05/12/2026. Những mục ghi **[CẦN KIỂM TRA]** chưa được mở trang nguồn để xác minh; người phụ trách phải kiểm tra trước khi dùng.

## 1. Danh mục dữ liệu

### D1 — Cranfield collection (bắt buộc)

| Trường | Nội dung |
| --- | --- |
| Tên / ID | Cranfield; ID trong `ir_datasets`: `cranfield` |
| Đơn vị cung cấp | Bộ sưu tập kinh điển của Cranfield; được `ir_datasets` đóng gói. Trang `ir_datasets` dẫn sang thông tin tại ir.dcs.gla.ac.uk (University of Glasgow) |
| URL | https://ir-datasets.com/cranfield.html |
| Nội dung | 1.400 tóm tắt bài báo khoa học (khí động học), 225 truy vấn dạng câu hỏi, 1.837 dòng qrels |
| Trường của văn bản | `doc_id`, `title`, `text`, `author`, `bib` |
| Mức liên quan trong qrels | -1: không quan tâm (225 dòng); 1: quan tâm tối thiểu (128); 2: hữu ích làm nền hoặc phương pháp (387); 3: liên quan cao (734); 4: trả lời đầy đủ câu hỏi (363) |
| Định dạng | Truy cập bằng Python API (`ir_datasets.load("cranfield")`), trả về các iterator docs/queries/qrels. Nhóm xuất ra JSONL/TSV trong `data/processed/` |
| Cách lấy | `pip install ir-datasets`; lần đầu chạy sẽ tự tải file gốc |
| Giấy phép | **Trang không nêu giấy phép.** Dùng cho mục đích học tập là thông lệ phổ biến, nhưng **không commit dữ liệu thô lên repo công khai**; chỉ commit script tải |
| Dùng cho | Mọi thành phần: index, baseline, đề xuất, đánh giá, demo |
| Hạn chế | (1) Nhỏ: 225 truy vấn → kiểm định thống kê có lực yếu, cần chia dev/test cẩn thận. (2) Miền hẹp (khí động học), tiếng Anh, văn bản từ thập niên 1960: mô hình neural huấn luyện trên dữ liệu web hiện đại có thể chạy kém. (3) Nhãn có 5 mức, phải chọn ngưỡng để quy về nhị phân (xem mục 3). (4) Văn bản ngắn (tóm tắt), nên lợi ích của chuẩn hoá độ dài trong BM25 có thể khác so với văn bản dài |

### D2 — Ví dụ trong slide bài giảng L02 (bắt buộc, làm dữ liệu kiểm thử)

| Fixture | Slide | Dùng để kiểm tra |
| --- | --- | --- |
| Danh sách 20 vị trí, 8 văn bản liên quan, p_avg = 0,81 | 21 | Hàm AP, P@k, R@k |
| Bảng P-R 11 điểm | 22 | Hàm nội suy P-R |
| Ma trận term–document 12×9 (c1–c5, m1–m4) và truy vấn "user interface" | 48–51 | LSI: thứ tự kết quả phải là c3, c1, c2, c4, c5, m4, m3, m2, m1 với k = 2 |
| 5 search engine, 4 văn bản a–d | 58 | Borda (b, c, a, d), Condorcet (c, b, a, d), Reciprocal (c, b, a, d) |
| 3 văn bản "Web mining is useful…" | 33, 35 | Inverted index (postings, offset) và truy vấn "web mining" |
| Ví dụ mã hoá | 38–42 | Gap encoding (4,10,300,305 → 4,6,290,5); variable-byte; Elias gamma (9 → 0001001) |

Lưu ý khi viết test: một số phép cộng trên slide được làm tròn (ví dụ điểm Reciprocal của c ở slide 58 ghi 3,55, tính đúng là 1/3 + 1/4 + 1 + 1 + 1 ≈ 3,583). Test nên so **thứ tự xếp hạng** và dùng sai số cho điểm số. Với LSI, dấu của vector kỳ dị có thể đảo giữa các thư viện; test phải so thứ tự xếp hạng, không so dấu từng phần tử.

### D3 — Bộ dữ liệu thứ hai (tuỳ chọn) **[CẦN KIỂM TRA]**

Mục đích: kiểm tra kết luận trên Cranfield có còn đúng ở miền khác không. Ứng viên: một tập nhỏ trong benchmark BEIR (https://github.com/UKPLab/beir), ví dụ SciFact hoặc NFCorpus, cũng tải được qua `ir_datasets`. Trước khi dùng, người phụ trách phải kiểm tra trên trang dataset: số văn bản, số truy vấn, mức nhãn, giấy phép. Chỉ làm khi mốc M3 đã đạt.

## 2. Cần bao nhiêu dữ liệu

- Toàn bộ 1.400 văn bản được đánh index; không lấy mẫu.
- 225 truy vấn được chia cố định thành **dev 75 / test 150** **[KN]**, seed = 42, lưu ở `data/splits/cranfield_split.json`. Dev dùng để dò tham số; test chỉ chạy một lần khi cấu hình đã khoá (mốc M4).
- Lý do tỉ lệ 1/3–2/3: tập test lớn hơn giúp kiểm định thống kê có lực tốt hơn; 75 truy vấn đủ để dò vài tham số. Phương án thay thế nếu nhóm muốn tận dụng hết dữ liệu: cross-validation 5-fold (như cách làm của Yang và cộng sự trên Robust04). Quyết định ở DATA-04.
- Truy vấn không có văn bản liên quan nào sau khi áp ngưỡng phải bị loại khỏi đánh giá và ghi số lượng vào báo cáo chất lượng dữ liệu.

## 3. Chất lượng dữ liệu và cách xử lý

| Kiểm tra | Cách làm | Ngưỡng đạt / hành động |
| --- | --- | --- |
| Số lượng | Đếm docs, queries, qrels sau khi tải | Phải đúng 1.400 / 225 / 1.837. Lệch → dừng, kiểm tra phiên bản `ir_datasets` |
| Văn bản rỗng | Đếm văn bản có `text` rỗng hoặc chỉ khoảng trắng | Ghi số lượng; vẫn giữ trong index (ghép `title` + `text`); báo cáo trong DATA-02 |
| Trùng lặp | Hash nội dung `title + text` (chuẩn hoá khoảng trắng) để tìm văn bản trùng hoàn toàn; tuỳ chọn Jaccard trên 3-gram (bài giảng mục 5.5) cho gần trùng | Ghi lại cặp trùng; **không xoá** (sẽ làm sai qrels) |
| ID không khớp | Mọi `doc_id` trong qrels phải có trong docs; mọi `query_id` trong qrels phải có trong queries | Có ID lạ → ghi vào báo cáo, loại dòng qrels đó |
| Định dạng ID | `doc_id`/`query_id` luôn xử lý như **chuỗi** | Tránh lỗi "01" ≠ "1" khi so với file run |
| Phân bố nhãn | Thống kê số văn bản liên quan mỗi truy vấn | Báo cáo min / trung vị / max |
| Ngưỡng nhị phân | Metric nhị phân (AP, P@k) cần biết nhãn nào là "liên quan" | **[KN]** mặc định nhãn ≥ 1 là liên quan, nhãn -1 là không liên quan. Chạy thêm ngưỡng ≥ 3 làm phân tích độ nhạy. Ghi quyết định vào `DECISIONS.md` (DATA-03) |
| Thiên lệch | Qrels được tạo bằng tay, chỉ đánh giá các văn bản được người gán xem | Ghi chú: văn bản không có nhãn được coi là không liên quan; điều này có thể bất lợi cho phương pháp tìm ra văn bản "mới" (như kênh ngữ nghĩa). Báo cáo tỉ lệ văn bản chưa gán nhãn trong top-10 của mỗi hệ thống |

## 4. Dữ liệu có phù hợp với phương pháp không

| Thành phần | Phù hợp? | Ghi chú |
| --- | --- | --- |
| Baseline B1–B4 | Có | Đây là cách dùng Cranfield kinh điển |
| LSI | Có | 1.400 văn bản: SVD rút gọn chạy nhanh bằng CPU |
| Dense bi-encoder | Có, nhưng rủi ro | Mô hình huấn luyện trên dữ liệu web; miền khí động học cổ có thể làm nó kém. Chính vì vậy phải gộp với BM25 |
| doc2query / cross-encoder | Có, nhưng rủi ro | Mô hình huấn luyện trên MS MARCO; tương tự trên |
| Query2doc (LLM) | Tuỳ | Cần quyền truy cập LLM **[MỞ]**; 225 truy vấn nên chi phí nhỏ |

## 5. Quy tắc lưu trữ

- `data/raw/` và `data/processed/` nằm trong `.gitignore`. Chỉ commit script tạo ra chúng và file chia `data/splits/cranfield_split.json` (chỉ chứa ID).
- Mọi bước tiền xử lý phải tái tạo được bằng `python scripts/prepare_data.py`.
- File `data/processed/MANIFEST.json` ghi phiên bản `ir_datasets`, ngày tạo, số lượng bản ghi, checksum.
