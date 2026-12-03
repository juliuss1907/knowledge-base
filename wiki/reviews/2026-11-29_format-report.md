# Format Validation — 2026-11-29

**Status:** approved
**Approved by:** Julius
**Issues found:** 394
**Created:** 2026-11-29 23:16:11 +0700
**Validator:** format-validator
**Files checked:** 1202 (649 concepts, 234 sources, 34 indexes, 285 topics)
**ERRORs**: 0
**WARNINGS**: 394
**INFOS:** 0
**Total issues**: 394
Files checked: 1202
Total issues: 394

Δ from 2026-11-28 23:15:38 (pending — lượt trước): không thay đổi. Đầu ra máy lưu từ lượt trước trùng từng byte với lượt này. Điều đó không có nghĩa các tệp đều không thay đổi: Git ghi nhận sửa các tệp tag và topic.

| Chỉ số | 2026-11-28 | 2026-11-29 | Chênh lệch |
|---|---:|---:|---:|
| Tệp kiểm tra | 1202 | 1202 | 0 |
| ERROR | 0 | 0 | 0 |
| WARNING | 394 | 394 | 0 |
| Mục liên kết đơn / nhóm | 375 / 19 | 375 / 19 | 0 / 0 |
| Đích riêng trong mục đơn | 267 | 267 | 0 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1202 | 649 | 234 | 34 | 285 |

## Kết quả

Bộ kiểm tra báo 394 WARNING: 375 mục liên kết đơn và 19 mục nhóm. Một nhóm có thể chứa nhiều liên kết; 394 không phải tổng số liên kết. Có 267 đích riêng trong các mục đơn, không tính các đích chỉ xuất hiện trong nhóm. `[[game-theory]]` xuất hiện trong 10 mục đơn; `[[confirmation-bias]]` trong 8; `[[deep-work]]`, `[[ai-coding-agents]]`, `[[career-design]]` và `[[decision-making]]` mỗi đích 5 mục đơn. Một số đích có thể chưa được biên soạn.

## 20 vấn đề ưu tiên

Mỗi mục là WARNING: bộ kiểm tra không tìm thấy đích. Xác minh ngữ cảnh và sự tồn tại thực tế trước khi biên soạn hoặc sửa; không xóa hàng loạt.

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

Danh sách giới hạn 20 mục; tổng 394 phản ánh toàn bộ đầu ra của bộ kiểm tra. Đầu ra đầy đủ trùng với `wiki/reviews/.format-validation-current.txt` đã có từ lượt trước; không tạo thêm tệp phụ.

## Giới hạn kiểm tra

1. Script chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`. Không thể coi 0 ERROR là chứng nhận tuân thủ đầy đủ.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR; lượt này không có cảnh báo loại đó.
3. Kiểm tra đích có thể tính liên kết trong khối mã; cần xác minh từng trường hợp. Danh sách tag trong script cố định, không tự đồng bộ `TAGS.md`.
4. Phạm vi index dựa trên danh sách đường dẫn cố định. Topic được kiểm tra theo quy tắc nhẹ.

## Escalations

Tồn đọng liên kết và giới hạn bộ kiểm tra đã được báo trước. Các mục chờ cũ trong `_action-required.md` có trạng thái không nhất quán, cần đối soát riêng.

## Verification

- Đã đọc `wiki/meta/format-spec.md` và `wiki/meta/index-spec.md`; chạy `validate.py` và `parse_issues.py`. Bộ kiểm tra báo 0 lỗi đọc.
- Đã so sánh toàn bộ đầu ra với tệp đầu ra lượt trước; trùng từng byte. Git ghi nhận thay đổi tag và topic trong khoảng giữa hai lượt.
- Không sửa nội dung wiki. Không ghi `MEMORY.md` vì phạm vi ghi cho phép chỉ là `wiki/reviews/`.
