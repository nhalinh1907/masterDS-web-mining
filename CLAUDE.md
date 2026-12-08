# CLAUDE.md

Repo đồ án giữa kỳ môn Web Mining (L02 Information Retrieval): truy hồi lai BM25 + mở rộng truy vấn + kênh ngữ nghĩa trên tập Cranfield. Bối cảnh đầy đủ: `docs/PROJECT_OVERVIEW.md`. Kiến trúc và quy ước: `docs/TECHNICAL_ARCHITECTURE.md`. Task và tiêu chí nghiệm thu: `docs/TASK_BREAKDOWN.md`.

## Lệnh

```bash
pip install -r requirements.txt
python scripts/prepare_data.py                     # tạo data/processed/
python scripts/build_index.py
python scripts/run_experiment.py --config configs/<name>.yaml --split dev
python scripts/evaluate.py --run results/runs/dev/<tag>.trec --split dev
pytest -q && ruff check . && ruff format --check .
streamlit run app/app.py
```

## Ràng buộc không được phá

1. **Không đọc tập test** (`split: test`) trừ khi task là INT-03. Mọi dò tham số dùng `split: dev`.
2. Mọi mô hình cài giao diện `Retriever` (`src/irh/models/base.py`) và xuất file run TREC qua `irh.eval.runio`. Không tự viết định dạng run khác.
3. `doc_id` và `query_id` luôn là `str`. Tie-break khi bằng điểm: `doc_id` tăng dần.
4. Truy vấn và văn bản đi qua cùng `irh.preprocess.tokenize` với cùng config.
5. Không gõ cứng tham số thực nghiệm; đưa vào `configs/*.yaml`. Mọi nguồn ngẫu nhiên nhận `seed` từ config.
6. Không commit `data/raw/`, `data/processed/`, `artifacts/`, `.env`. Có commit: `data/splits/`, `results/runs/`, `results/tables/`, `data/llm_cache/`.
7. Không gọi API LLM trong lúc đánh giá; chỉ đọc cache.
8. Không sửa config hoặc tham số sau tag `m3-frozen` trừ khi sửa lỗi và đã ghi vào `docs/DECISIONS.md`.
9. Số liệu trong báo cáo và bảng phải sinh bằng `scripts/make_tables.py`, không gõ tay.

## Quy ước code

- Python ≥ 3.10, type hint cho hàm public, docstring một dòng.
- `ruff format` + `ruff check` phải sạch.
- Tên nhánh `<loại>/<TASK-ID>-<mô-tả>`; commit `feat(scope): message [TASK-ID]`.
- Code, tên file, commit bằng tiếng Anh; tài liệu trong `docs/` bằng tiếng Việt.

## Test bắt buộc

- Code mới phải có test trong `tests/`. Fixture lấy từ slide bài giảng nằm ở `tests/fixtures/` — không sửa giá trị kỳ vọng cho khớp code; nếu không khớp, code sai hoặc ghi rõ lý do trong `docs/DECISIONS.md`.
- Với mô hình mới, chạy các sanity check trong `docs/VALIDATION_AND_EVALUATION.md` §2.5.

## Khi sửa code có sẵn

- Chỉ sửa trong phạm vi task đang làm; module của người khác thì để lại ghi chú trong PR cho chủ module (bảng chủ module: `docs/TECHNICAL_ARCHITECTURE.md` §2).
- Không đổi giao diện `Retriever`, định dạng run hay cấu trúc `configs/` mà không cập nhật `docs/TECHNICAL_ARCHITECTURE.md` trong cùng PR.
- Thêm quyết định mới vào `docs/DECISIONS.md`; không xoá dòng cũ.

## Definition of Done (rút gọn)

Đầu ra đúng chỗ · tiêu chí nghiệm thu của task có bằng chứng trong PR · test + ruff xanh · không đọc test · quyết định đã ghi · người review đã duyệt. Đầy đủ: `docs/VALIDATION_AND_EVALUATION.md` §1.
