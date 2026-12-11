# Format Validation — 2026-12-03

**Status:** approved
**Approved by:** Julius
**Issues found:** 418
**Created:** 2026-12-03 23:15:17 +0700
**Validator:** format-validator
**Files checked:** 1208 (649 concepts, 237 sources, 34 indexes, 288 topics)
**ERRORs**: 0
**WARNINGS**: 418
**INFOS:** 0
**Total issues**: 418
Files checked: 1208
Total issues: 418

Δ from 2026-12-02 23:15:53 (approved): số tệp và số cảnh báo theo từng nhóm không đổi. Việc phê duyệt không chứng minh đã áp dụng sửa; số lượng bằng nhau cũng không chứng minh nội dung từng cảnh báo không đổi.

| Chỉ số | 2026-12-02 | 2026-12-03 | Chênh lệch |
|---|---:|---:|---:|
| Tệp kiểm tra | 1208 | 1208 | 0 |
| ERROR | 0 | 0 | 0 |
| WARNING | 418 | 418 | 0 |
| Liên kết đơn / nhóm | 375 / 19 | 375 / 19 | 0 / 0 |
| Đích riêng trong mục đơn | 267 | 267 | 0 |
| Cảnh báo khác | 24 | 24 | 0 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1208 | 649 | 237 | 34 | 288 |

## Vấn đề ưu tiên: `parent` không trích dẫn

**Severity:** WARNING  
**Category:** Frontmatter  
**Current:** `parent: [[tag]]` được YAML phân tích thành danh sách lồng thay vì chuỗi.  
**Expected:** `parent: "[[tag]]"`.  
**Suggested fix:** Sau khi duyệt, thống nhất quy ước giữa các đặc tả và sửa nguồn tạo cùng các tệp liên quan. `index-spec.md` dòng 333 minh họa dạng không trích dẫn; `format-spec.md` dòng 475 yêu cầu trích dẫn wikilink trong frontmatter. Đây là vấn đề đã báo 2026-12-02 và vẫn còn.

20 trong 24 tệp theo giới hạn ưu tiên:

1. `wiki/tag/ai.md`
2. `wiki/tag/automation.md`
3. `wiki/tag/coding.md`
4. `wiki/tag/crypto.md`
5. `wiki/tag/defi.md`
6. `wiki/tag/economic.md`
7. `wiki/tag/geopolitics.md`
8. `wiki/tag/hack.md`
9. `wiki/tag/health.md`
10. `wiki/tag/investment.md`
11. `wiki/tag/law.md`
12. `wiki/tag/layer1.md`
13. `wiki/tag/news.md`
14. `wiki/tag/opinion.md`
15. `wiki/tag/politic.md`
16. `wiki/tag/productivity.md`
17. `wiki/tag/psychology.md`
18. `wiki/tag/research.md`
19. `wiki/tag/strategy.md`
20. `wiki/tag/system.md`

Bốn tệp còn lại: `wiki/tag/tech.md`, `wiki/tag/tools.md`, `wiki/tag/tutorial.md`, `wiki/tag/vibecode.md`.

## Liên kết chưa tìm thấy

375 cảnh báo liên kết đơn và 19 cảnh báo nhóm; một nhóm có thể chứa nhiều liên kết. Trong các mục đơn có 267 đích riêng. `[[game-theory]]` xuất hiện 10 lần; `[[confirmation-bias]]` 8 lần; `[[deep-work]]`, `[[ai-coding-agents]]`, `[[career-design]]` và `[[decision-making]]` mỗi đích 5 lần. Xác minh ngữ cảnh trước khi tạo đích hoặc sửa liên kết; không xóa hàng loạt.

## Giới hạn kiểm tra

1. Bộ kiểm tra chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`. Không coi 0 ERROR là chứng nhận tuân thủ đầy đủ.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR. Kiểm tra lại từng trường hợp nếu phát sinh.
3. Kiểm tra đích có thể tính liên kết trong khối mã; tag trong script là danh sách cố định. Topic được kiểm tra theo quy tắc nhẹ.

## Escalations

Vấn đề 24 trường `parent` và khác biệt giữa hai đặc tả đã được nêu trong báo cáo 2026-12-02; chưa thấy được giải quyết trong kết quả lần này.

## Verification

- Đã đọc `wiki/meta/format-spec.md`, `wiki/meta/index-spec.md`; chạy `validate.py` và `parse_issues.py`. Script báo 0 lỗi đọc.
- 375 mục liên kết đơn + 19 nhóm + 24 cảnh báo frontmatter = 418 mục; số nhóm không phải số liên kết.
- Git ghi nhận các tệp nội dung và index đã sửa sau lượt trước; không suy luận rằng toàn bộ thành phần cảnh báo hoặc nội dung tệp không đổi từ số tổng bằng nhau.
- Không sửa tệp nội dung wiki. Báo cáo và hàng đợi được ghi trong `wiki/reviews/`.
