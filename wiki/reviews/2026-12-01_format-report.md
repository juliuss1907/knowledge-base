# Format Validation — 2026-12-01

**Status:** approved
**Approved by:** Julius
**Issues found:** 394
**Created:** 2026-12-01 23:15:38 +0700
**Validator:** format-validator
**Files checked:** 1208 (649 concepts, 237 sources, 34 indexes, 288 topics)
**ERRORs**: 0
**WARNINGS**: 394
**INFOS:** 0
**Total issues**: 394
Files checked: 1208
Total issues: 394

Δ from 2026-11-30 23:16:05 (pending — lượt trước): thêm 3 source và 3 topic; nội dung danh sách vấn đề của bộ kiểm tra trùng từng byte với lượt trước. Số cảnh báo không đổi, không suy luận rằng các tệp nội dung không thay đổi.

| Chỉ số | 2026-11-30 | 2026-12-01 | Chênh lệch |
|---|---:|---:|---:|
| Tệp được kiểm tra | 1202 | 1208 | +6 |
| ERROR | 0 | 0 | 0 |
| WARNING | 394 | 394 | 0 |
| Mục liên kết đơn / nhóm | 375 / 19 | 375 / 19 | 0 / 0 |
| Đích riêng trong mục đơn | 267 | 267 | 0 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1208 | 649 | 237 | 34 | 288 |

## Kết quả

Bộ kiểm tra ghi 394 WARNING: 375 mục liên kết đơn và 19 mục nhóm. Một nhóm có thể chứa nhiều liên kết; 267 đích riêng chỉ tính trong các mục đơn. `[[game-theory]]` có 10 mục đơn, `[[confirmation-bias]]` 8; `[[deep-work]]`, `[[ai-coding-agents]]`, `[[career-design]]` và `[[decision-making]]` mỗi đích 5. Xác minh ngữ cảnh trước khi tạo đích hoặc sửa liên kết; không xóa hàng loạt.

## 20 vấn đề cần xem xét

Các mục dưới đây đều là WARNING, loại Markdown: bộ kiểm tra không tìm thấy đích. Yêu cầu: đối chiếu đích với ngữ cảnh, sau đó biên soạn đích hoặc sửa liên kết nếu phù hợp.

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

Danh sách chi tiết giới hạn 20 mục; có thể tái tạo toàn bộ bằng `python3 .hermes/skills/format-validator/scripts/validate.py` từ thư mục gốc KB.

## Giới hạn kiểm tra

1. Script chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`. Không coi 0 ERROR là chứng nhận tuân thủ đầy đủ.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR; lượt này không có cảnh báo loại đó.
3. Kiểm tra đích có thể tính liên kết trong khối mã; cần xác minh từng trường hợp. Danh sách tag trong script cố định, không tự đồng bộ `TAGS.md`.
4. Phạm vi index dựa trên danh sách đường dẫn cố định; topic được kiểm tra theo quy tắc nhẹ.

## Escalations

Không có vấn đề mới trong đầu ra bộ kiểm tra. Các giới hạn và bất nhất trạng thái các mục chờ cũ đã được báo trước.

## Verification

- Đã đọc `wiki/meta/format-spec.md` và `wiki/meta/index-spec.md`; chạy `validate.py` và `parse_issues.py`. Bộ kiểm tra báo 0 lỗi đọc.
- Danh sách vấn đề trùng byte với `wiki/reviews/.format-validation-current.txt` của lượt trước; phần thống kê đầu tệp thay đổi vì tăng 6 tệp.
- Git ghi nhận thêm 3 source, 3 topic và sửa 7 concept; `git status` sạch tại các đường dẫn được kiểm tra khi chạy.
- Không sửa tệp nội dung wiki. Không truy cập hoặc ghi bộ nhớ; chỉ ghi báo cáo trong `wiki/reviews/`.
