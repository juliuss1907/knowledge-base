# Format Validation — 2026-12-02

**Status:** approved
**Approved by:** Julius
**Issues found:** 418
**Created:** 2026-12-02 23:15:53 +0700
**Validator:** format-validator
**Files checked:** 1208 (649 concepts, 237 sources, 34 indexes, 288 topics)
**ERRORs**: 0
**WARNINGS**: 418
**INFOS:** 0
**Total issues**: 418
Files checked: 1208
Total issues: 418

Δ from 2026-12-01 23:15:38 (pending — lượt trước): 394 → 418 WARNING (+24); số tệp không đổi. 24 cảnh báo mới thuộc loại `parent` không đặt trong dấu nháy; số mục liên kết đơn, nhóm và đích riêng không đổi. Đây là so sánh số liệu, không chứng minh từng liên kết không thay đổi.

| Chỉ số | 2026-12-01 | 2026-12-02 | Chênh lệch |
|---|---:|---:|---:|
| Tệp được kiểm tra | 1208 | 1208 | 0 |
| ERROR | 0 | 0 | 0 |
| WARNING | 394 | 418 | +24 |
| Liên kết đơn / nhóm | 375 / 19 | 375 / 19 | 0 / 0 |
| Đích riêng trong mục đơn | 267 | 267 | 0 |
| Cảnh báo khác | 0 | 24 | +24 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1208 | 649 | 237 | 34 | 288 |

## Vấn đề ưu tiên: 24 trường `parent` không được trích dẫn

**Severity:** WARNING  
**Category:** Frontmatter  
**Current:** `parent: [[tag]]` được YAML phân tích thành danh sách lồng, không phải chuỗi.  
**Expected:** `parent: "[[tag]]"`.  
**Suggested fix:** Sau khi được duyệt, sửa trường này trong 24 tệp; kiểm tra bộ tạo index để tránh tái diễn. `index-spec.md` dòng 333 vẫn minh họa dạng không trích dẫn, trong khi `format-spec.md` dòng 475 yêu cầu trích dẫn wikilink trong frontmatter. Cần làm rõ quy ước giữa hai đặc tả trước khi thay đổi bộ tạo.

20 tệp đầu theo thứ tự đầu ra, giới hạn báo cáo 20 mục:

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

Bốn tệp còn lại: `wiki/tag/tech.md`, `wiki/tag/tools.md`, `wiki/tag/tutorial.md`, `wiki/tag/vibecode.md`. Tổng 24 là số cảnh báo, không phải 20. Có thể tái tạo toàn bộ kết quả bằng `python3 .hermes/skills/format-validator/scripts/validate.py` từ thư mục gốc KB.

## Liên kết chưa tìm thấy

375 cảnh báo liên kết đơn và 19 cảnh báo nhóm; mỗi nhóm có thể chứa nhiều liên kết. Có 267 đích riêng trong các mục đơn. `[[game-theory]]` xuất hiện 10 lần, `[[confirmation-bias]]` 8 lần; `[[deep-work]]`, `[[ai-coding-agents]]`, `[[career-design]]`, `[[decision-making]]` mỗi đích 5 lần. Đối chiếu ngữ cảnh trước khi tạo đích hoặc sửa liên kết; không xóa hàng loạt.

## Giới hạn kiểm tra

1. Script chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`. Không coi 0 ERROR là chứng nhận tuân thủ đầy đủ.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR; không có cảnh báo loại đó trong lượt này.
3. Kiểm tra đích có thể tính liên kết trong khối mã; cần xác minh từng trường hợp. Danh sách tag trong script cố định, không tự đồng bộ `TAGS.md`.
4. Phạm vi index dựa trên danh sách đường dẫn cố định; topic được kiểm tra theo quy tắc nhẹ. Không xác định nguyên nhân thay đổi 24 trường chỉ từ đầu ra kiểm tra.

## Escalations

Tái xuất hiện lỗi có tính hệ thống: 24 tệp tag chứa `parent` không trích dẫn; hai đặc tả minh họa quy ước khác nhau. Kiểm tra nguồn tạo index và thống nhất đặc tả trước khi sửa hàng loạt.

## Verification

- Đã đọc `wiki/meta/format-spec.md`, `wiki/meta/index-spec.md`; chạy `validate.py` và `parse_issues.py`. Script báo 0 lỗi đọc.
- Phân loại: 375 liên kết đơn + 19 nhóm + 24 cảnh báo frontmatter = 418 mục. Tệp nhóm không tương đương số liên kết.
- Không sửa tệp nội dung wiki; báo cáo chỉ ghi trong `wiki/reviews/`.
