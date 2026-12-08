# Lịch trình và mốc

**Tạm tính.** Hạn nộp và số giờ mỗi người có thể bỏ ra chưa biết **[MỞ: Q1, Q5]**. Lịch dưới đây giả định 4 tuần làm việc, khoảng 10–11 giờ/người/tuần, cộng 3–4 ngày dự phòng trước hạn nộp. Ngày bắt đầu trong biểu đồ (thứ Hai 07/12/2026) chỉ để vẽ; đổi theo ngày thật ở SETUP-02.

## 1. Mốc

| Mốc | Thời điểm (tương đối) | Điều kiện đạt | Sản phẩm |
| --- | --- | --- | --- |
| M0 Khởi động | Ngày 2 | SETUP-01, SETUP-02 xong; câu hỏi Q1–Q4 đã gửi giảng viên | Repo, `DECISIONS.md` cập nhật |
| M1 Nền móng | Cuối tuần 1 | DATA-01–04, PRE-01–03, IDX-01, EVAL-01–02 Done; ghi chú paper của mọi người | Dữ liệu, index, script đánh giá dùng được (I1–I3) |
| M2 Baseline | Cuối tuần 2 | BASE-06 Done (bảng B1–B4 khoá) | Tag `m2-baselines` |
| M3 Khoá cấu hình | Cuối tuần 3 | SEM-05, QE-05, DOC-03, INT-01 Done | Tag `m3-frozen`, `configs/final.yaml` |
| M4 Kết quả cuối | Giữa tuần 4 | INT-02, INT-03, INT-05 Done | Bảng test + ablation + phân tích lỗi |
| M5 Bàn giao | Cuối tuần 4 | REP-03, REP-04, DEMO-04, INT-04 Done | Báo cáo, slide, demo, repo tái lập được |
| Dự phòng | 3–4 ngày trước hạn | — | Sửa lỗi, diễn tập thêm |

## 2. Biểu đồ Gantt (tạm tính)

```mermaid
gantt
    title IR-Hybrid — lịch tạm tính (4 tuần)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section G0 Khởi động
    SETUP-01 repo                     :s1, 2026-12-07, 1d
    SETUP-02 họp khởi động            :s2, 2026-12-07, 2d
    section G1 Nền móng (TV1)
    DATA-01 loader                    :d1, after s1, 1d
    DATA-02 chất lượng (TV3)          :d2, after d1, 1d
    DATA-03/04 ngưỡng + split         :d3, after d2, 1d
    PRE-01..03 tiền xử lý             :p1, after s1, 2d
    IDX-01 inverted index             :i1, after p1, 2d
    section G1 Đánh giá (TV2)
    EVAL-01 run I/O                   :e1, after s1, 1d
    EVAL-02 metric                    :e2, after d3, 2d
    EVAL-03 P-R (TV4)                 :e3, after e2, 2d
    EVAL-04/05 kiểm định + bảng       :e4, after e2, 3d
    section G2 Baseline
    BASE-01/02/04 TF-IDF, BM25, QL    :b1, after i1, 3d
    BASE-03 dò tham số                :b3, after b1, 1d
    QE-02 RM3 = B4 (TV4)              :q2, after b3, 2d
    BASE-06 M2 khoá baseline          :milestone, m2, after q2, 0d
    section G3 P1 (TV3)
    SEM-01 LSI toy                    :x1, after p1, 2d
    SEM-04 fusion                     :x4, after e1, 2d
    SEM-02/03 LSI + dense             :x2, after i1, 4d
    SEM-05/06 thực nghiệm + phân tích :x5, after m2, 4d
    section G3 P2 (TV4)
    IDX-02/03 nén index               :c1, after i1, 2d
    QE-01 Rocchio                     :q1, after b3, 2d
    QE-03/04 Query2doc (tuỳ chọn)     :q3, after m2, 3d
    QE-05 phân tích drift             :q5, after q3, 2d
    section G3 P3 (TV5)
    DOC-01 pilot + memo               :y1, after b3, 2d
    DOC-02 chạy toàn bộ               :y2, after y1, 3d
    DOC-03 thực nghiệm dev            :y3, after y2, 2d
    section G4 Tích hợp
    INT-01 M3 khoá cấu hình           :milestone, m3, 2026-12-26, 0d
    INT-02 ablation (TV5)             :t2, after m3, 1d
    INT-03 chạy test (TV2)            :t3, after t2, 1d
    INT-05 phân tích lỗi (TV5)        :t5, after t3, 1d
    INT-04 tái lập (TV1)              :t4, after t3, 2d
    section G5 Trình bày
    DEMO-01 khung app (TV1)           :a1, after b1, 4d
    DEMO-02/03 panel                  :a2, after m3, 3d
    REP-01 khung báo cáo (TV5)        :r1, 2026-12-14, 2d
    REP-02a–e viết các mục            :r2, after t3, 3d
    REP-03/04 ghép + slide + diễn tập :r3, after r2, 2d
```

## 3. Đường găng

```text
SETUP-01 → DATA-01 → DATA-02 → DATA-03 → DATA-04 → EVAL-02
        → PRE-01 → PRE-02 → IDX-01 → BASE-02 → BASE-03 → QE-02 → BASE-06 (M2)
        → {SEM-05 | DOC-01 → DOC-02 → DOC-03 | QE-05} → INT-01 (M3)
        → INT-02 → INT-03 (M4) → REP-02a–e → REP-03 → REP-04 (M5)
```

Chậm bất kỳ task nào trên đường này đều đẩy lùi hạn bàn giao. TV1 và TV2 nắm phần đầu đường găng, nên tuần 1 ưu tiên tuyệt đối cho task Critical của họ.

## 4. Việc chạy song song

- Tuần 1: trong khi TV1 làm dữ liệu/index và TV2 làm bộ đánh giá, TV3/TV4/TV5 đọc paper, viết kế hoạch thực nghiệm, cài phần không cần dữ liệu thật (SEM-01 LSI toy, SEM-04 fusion với fixture slide 58, QE-01 khung code, DOC-01 thử mô hình trên vài văn bản).
- Tuần 2–3: P1, P2, P3 độc lập hoàn toàn với nhau; chỉ cùng phụ thuộc BM25 đã dò và script đánh giá.
- DEMO-01 làm với stub từ tuần 2, không chờ FINAL.

## 5. Điểm nghẽn và rủi ro tích hợp

| Điểm nghẽn | Vì sao | Giảm thiểu |
| --- | --- | --- |
| EVAL-02 | Ai cũng cần để đọc kết quả | TV2 làm EVAL-01/02 trước mọi thứ khác; dùng `ir_measures` tạm thời nếu code tự viết chậm |
| BASE-03 → QE-02 | B4 phụ thuộc BM25 đã dò; M2 phụ thuộc B4 | TV4 viết RM3 trên BM25 mặc định từ sớm, chỉ chạy lại khi có tham số |
| DOC-02 | Mô hình neural trên CPU có thể chậm | Pilot đo thời gian thật ở DOC-01; chọn hướng ít tốn hơn nếu vượt ngân sách |
| REP-02a–e | Mọi người viết cùng lúc cuối kỳ | REP-01 tạo khung từ tuần 2; mỗi người viết nháp phương pháp ngay sau khi xong cài đặt |
