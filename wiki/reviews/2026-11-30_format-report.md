# Format Validation — 2026-11-30

**Status:** approved
**Approved by:** Julius
**Issues found:** 394
**Created:** 2026-11-30 23:16:05 +0700
**Validator:** format-validator
**Files checked:** 1202 (649 concepts, 234 sources, 34 indexes, 285 topics)
**ERRORs**: 0
**WARNINGS**: 394
**INFOS:** 0
**Total issues**: 394
Files checked: 1202
Total issues: 394

Δ from 2026-11-29 23:16:11 (pending — lượt trước): đầu ra bộ kiểm tra trùng từng byte; không có thay đổi thuần. Git ghi nhận sửa tag và topic, đồng thời thêm 3 tệp raw; không suy luận các tệp đều bất biến.

| Chỉ số | 2026-11-29 | 2026-11-30 | Chênh lệch |
|---|---:|---:|---:|
| Tệp được kiểm tra | 1202 | 1202 | 0 |
| ERROR | 0 | 0 | 0 |
| WARNING | 394 | 394 | 0 |
| Mục liên kết đơn / nhóm | 375 / 19 | 375 / 19 | 0 / 0 |
| Đích riêng trong mục đơn | 267 | 267 | 0 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1202 | 649 | 234 | 34 | 285 |

## Kết quả

394 WARNING gồm 375 mục liên kết đơn và 19 mục nhóm; mỗi nhóm có thể chứa nhiều liên kết. Con số 267 chỉ tính đích riêng trong các mục đơn. `[[game-theory]]` xuất hiện 10 lần, `[[confirmation-bias]]` 8 lần; `[[deep-work]]`, `[[ai-coding-agents]]`, `[[career-design]]` và `[[decision-making]]` mỗi đích 5 lần. Cần xác minh ngữ cảnh trước khi tạo đích hoặc sửa liên kết; không xóa hàng loạt.

## 20 vấn đề cần xem xét

Mỗi mục là WARNING: bộ kiểm tra không tìm thấy đích. Mức độ và đề xuất chung: đối chiếu đích và ngữ cảnh, sau đó biên soạn đích hoặc sửa liên kết nếu thích hợp.

1. `wiki/concepts/activation-energy.md`: `[[breaking-point]]`.
2. `wiki/concepts/activation-energy.md`: `[[inertia]]`.
3. `wiki/concepts/activation-energy.md`: `[[momentum]]`.
4. `wiki/concepts/agent-backtesting.md`: `[[quantitative-finance]]`.
5. `wiki/concepts/agent-backtesting.md`: `[[reinforcement-learning-environments]]`.
6. `wiki/concepts/agent-sandbox-runtimes.md`: `[[prompt-injection]]`.
7. `wiki/concepts/ai-agent-tool-orchestration.md`: `[[agent-capability-discovery]]`.
8. `wiki/concepts/ai-agent-tool-orchestration.md`: `[[mcp-protocol]]`.
9. `wiki/concepts/ai-alignment.md`: `[[interpretability]]`.
10. `wiki/concepts/ai-alignment.md`: `[[reinforcement-learning]]`.
11. `wiki/concepts/ai-alignment.md`: `[[rlhf]]`.
12. `wiki/concepts/ai-dependency.md`: `[[attention-economy]]`.
13. `wiki/concepts/ai-dependency.md`: `[[automation-paradox]]`.
14. `wiki/concepts/ai-dependency.md`: `[[digital-minimalism]]`.
15. `wiki/concepts/ai-impression-of-work.md`: `[[ai-hype-vs-reality]]`.
16. `wiki/concepts/ai-legal-personhood.md`: `[[dao-legal-structure]]`.
17. `wiki/concepts/ai-safety-monitoring.md`: `[[ai-control]]`.
18. `wiki/concepts/ai-safety-monitoring.md`: `[[alignment-evaluation]]`.
19. `wiki/concepts/ai-safety-monitoring.md`: `[[capability-evaluation]]`.
20. `wiki/concepts/ai-text-watermarking.md`: `[[llm-output-detection]]`.

Danh sách giới hạn 20 mục. Toàn bộ đầu ra giống `wiki/reviews/.format-validation-current.txt`.

## Giới hạn kiểm tra

1. Script chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`. Không thể coi 0 ERROR là chứng nhận tuân thủ đầy đủ.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR; lượt này không có cảnh báo loại đó.
3. Kiểm tra đích có thể tính liên kết trong khối mã; cần xác minh từng trường hợp. Danh sách tag trong script cố định, không tự đồng bộ `TAGS.md`.
4. Phạm vi index dựa trên danh sách đường dẫn cố định; topic được kiểm tra theo quy tắc nhẹ.

## Escalations

Không phát hiện thay đổi mới trong đầu ra. Các giới hạn kiểm tra và trạng thái không nhất quán của các mục chờ cũ đã được báo trước.

## Verification

- Đã đọc `wiki/meta/format-spec.md` và `wiki/meta/index-spec.md`; chạy `validate.py` và `parse_issues.py`. Bộ kiểm tra báo 0 lỗi đọc.
- So sánh byte với đầu ra được lưu từ lượt trước: giống nhau. Git ghi nhận sửa tag/topic và thêm 3 tệp raw; trạng thái làm việc của các đường dẫn quét sạch tại thời điểm kiểm tra.
- Không sửa nội dung wiki. Không truy cập hoặc ghi bộ nhớ; vùng ghi chỉ cho phép `wiki/reviews/`.
