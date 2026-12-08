# IR-Hybrid — Truy hồi lai BM25 + mở rộng truy vấn + kênh ngữ nghĩa

Đồ án giữa kỳ môn **Web Mining – Lecture 02: Information Retrieval**. Nhóm 5 người xây một search engine nhỏ, so sánh 4 baseline cổ điển với 3 hướng đề xuất nhằm giảm lỗi lệch từ vựng (*vocabulary mismatch*), đánh giá trên tập Cranfield và trình bày bằng demo web.

> Trạng thái: **giai đoạn lập kế hoạch**. Chưa có dòng code hay kết quả thực nghiệm nào. Mọi con số trong tài liệu là *mục tiêu*, không phải kết quả.

## Đọc gì trước

| Bạn là | Đọc theo thứ tự |
| --- | --- |
| Thành viên mới | `docs/PROJECT_OVERVIEW.md` → `docs/TEAM_RESPONSIBILITIES.md` → `docs/TASK_BREAKDOWN.md` (phần việc của mình) |
| Người viết code | thêm `docs/TECHNICAL_ARCHITECTURE.md` và `CLAUDE.md` |
| Người kiểm tra / review | `docs/VALIDATION_AND_EVALUATION.md` |
| Cần quyết định gì đó | `docs/DECISIONS.md` (đã chốt, khuyến nghị, câu hỏi mở) |

## Bộ tài liệu

| File | Nội dung |
| --- | --- |
| `docs/PROJECT_OVERVIEW.md` | Bối cảnh, bài toán, mục tiêu đo được, phạm vi, yêu cầu, giải pháp |
| `docs/DATA_SOURCES.md` | Bộ dữ liệu, cách tải, kiểm tra chất lượng, chia dev/test |
| `docs/RESEARCH_REFERENCES.md` | Paper, thư viện, tài liệu chính thức; mục nào bắt buộc đọc |
| `docs/TECHNICAL_ARCHITECTURE.md` | Kiến trúc, module, giao diện, công nghệ, cấu trúc repo, quy ước code/git |
| `docs/TASK_BREAKDOWN.md` | WBS: mọi task có ID, người làm, đầu ra, tiêu chí nghiệm thu |
| `docs/TEAM_RESPONSIBILITIES.md` | Phân công 5 người, ma trận RACI, điểm tích hợp, quy trình báo cáo |
| `docs/VALIDATION_AND_EVALUATION.md` | Definition of Done, checkpoint, dấu hiệu sai hướng, giao thức đánh giá |
| `docs/TIMELINE.md` | Lịch 4 tuần (tạm tính), mốc, đường găng, việc song song |
| `docs/RISK_REGISTER.md` | Sổ rủi ro |
| `docs/DECISIONS.md` | Nhật ký quyết định + câu hỏi mở + kết quả rà soát |
| `CLAUDE.md` | Hướng dẫn ngắn cho coding agent |

## Cài đặt (dự kiến — xác nhận ở task SETUP-01)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt         # đủ cho baseline, LSI, đánh giá
# pip install -r requirements-neural.txt  # thêm khi làm dense / cross-encoder / doc2query
python scripts/prepare_data.py          # tải Cranfield qua ir_datasets, xuất data/processed/
pytest -q                               # toàn bộ unit test phải xanh
python scripts/run_experiment.py --config configs/bm25.yaml --split dev
python scripts/evaluate.py --run results/runs/dev/bm25.trec --split dev
streamlit run app/app.py
```
