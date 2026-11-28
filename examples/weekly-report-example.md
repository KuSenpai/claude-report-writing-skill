# Example: weekly report (weekly type, Vietnamese)

> **Lưu ý:** dữ liệu dưới đây là **giả lập**, chỉ để minh họa cách skill hoạt động.

## Prompt

> Viết báo cáo tuần giúp mình từ ghi chú này:
> tuần 16-20/11. xong pipeline eval mới, PR #142 merged. fine-tune bản 7B lần 2, acc trên
> tập val lên 71.3 (tuần trước 68.9, target 72). latency p95 api 410ms (tuần trước 380,
> target <400) do thêm bước rerank. chưa có quyền ghi vào bucket data-prod, đã hỏi anh Minh
> bên infra từ thứ 3 chưa trả lời, cần trước thứ 4 tuần sau để chạy full eval. tuần sau:
> chạy full eval, giảm latency rerank, viết doc pipeline, demo cho team thứ 6.

## Skill trace

1. Type → **Weekly** ("báo cáo tuần", time period, blockers, plan).
2. Loaded `references/style-rules.md`, `references/weekly-report.md`, and
   `templates/weekly-report-template.md` (Vietnamese headings).
3. Facts check: all sections have data. Status → 🟡 because one metric misses its target
   and there is an external blocker.

## Output

# Báo cáo tuần · 16/11 – 20/11/2026

**Trạng thái:** 🟡 Có rủi ro

## Tóm tắt
Đã xong pipeline eval mới, và accuracy bản 7B tăng lên 71,3 (gần target 72). Latency p95
đang vượt ngưỡng (410 ms so với mục tiêu < 400 ms) do có thêm bước rerank. Đang bị chặn quyền
ghi bucket `data-prod`, cần có trước thứ 4 tuần sau để chạy full eval.

## Đã làm
- Merge pipeline eval mới (PR #142).
- Fine-tune bản 7B lần 2, accuracy trên tập val đạt 71,3.

## Kết quả / Số liệu

| Chỉ số | Tuần này | Tuần trước | Mục tiêu |
|--------|----------|------------|----------|
| Accuracy (val) ↑ | 71,3 | 68,9 | 72 |
| Latency p95 API ↓ | 410 ms | 380 ms | < 400 ms |

Latency tăng 30 ms vì có thêm bước rerank. Tuần sau sẽ tối ưu.

## Vướng mắc
- **Bị chặn:** chưa có quyền ghi bucket `data-prod` · Cần: anh Minh (Infra) cấp quyền ·
  Đã gửi yêu cầu từ thứ 3, chưa có phản hồi · **Hạn: thứ 4, 25/11**, nếu không có quyền thì
  full eval sẽ trễ.

## Kế hoạch tuần tới
1. Chạy full eval trên `data-prod` (phụ thuộc vào việc được cấp quyền).
2. Đưa latency p95 xuống dưới 400 ms (tối ưu bước rerank).
3. Viết tài liệu cho pipeline eval.
4. Demo cho team vào thứ 6, 27/11.

---

**Ghi chú cho người viết:**
- Ngày "thứ 4 tuần sau" được hiểu là 25/11/2026. Hãy kiểm tra lại.
- Mục "Kế hoạch tuần trước" đã được bỏ qua vì ghi chú không có thông tin này.
