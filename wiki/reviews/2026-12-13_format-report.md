# Format Validation — 2026-12-13

**Status:** pending
**Issues found:** 382
**Created:** 2026-12-13 23:16 +0700
**Validator:** format-validator
**Files checked:** 1233 (662 concepts, 241 sources, 34 indexes, 296 topics)
**ERRORs**: 0
**WARNINGS**: 382
**INFOS:** 0
**Total issues**: 382
Files checked: 1233
Total issues: 382

Δ from 2026-12-12 23:16 (pending — lượt trước): các số tổng hợp không đổi. Không khẳng định từng cảnh báo hoặc nội dung tệp không đổi, cũng không giả định không có sửa chữa.

| Chỉ số | 12-12 | 12-13 | Chênh lệch |
|---|---:|---:|---:|
| Tệp kiểm tra | 1233 | 1233 | 0 |
| ERROR | 0 | 0 | 0 |
| WARNING | 382 | 382 | 0 |
| Cảnh báo liên kết đơn / nhóm | 363 / 19 | 363 / 19 | 0 / 0 |
| Đích riêng trong cảnh báo đơn | 261 | 261 | 0 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1233 | 662 | 241 | 34 | 296 |

## Liên kết ưu tiên xác minh

**Severity:** WARNING  
**Category:** Markdown  
**Current:** Bộ kiểm tra không tìm thấy hai đích dưới đây.  
**Expected:** Wikilink trỏ đến tệp tồn tại theo `format-spec.md` §6.2.  
**Suggested fix:** Kiểm tra ngữ cảnh từng liên kết; tạo đích nếu phù hợp và có nguồn, hoặc sửa thành đích đúng. Không xóa hàng loạt chỉ để giảm cảnh báo.

1. `[[game-theory]]` — 10 cảnh báo: `wiki/concepts/greshams-law.md`, `wiki/concepts/incentives-mental-model.md`, `wiki/concepts/mutually-assured-destruction.md`, `wiki/concepts/nash-equilibrium.md`, `wiki/concepts/negotiation.md`, `wiki/concepts/reciprocity.md`, `wiki/concepts/repeated-games.md`, `wiki/concepts/ultimatum-game.md`, `wiki/concepts/zero-sum-game.md`, `wiki/sources/src_mutually-assured-destruction.md`.
2. `[[confirmation-bias]]` — 8 cảnh báo: `wiki/concepts/framing-mental-model.md`, `wiki/concepts/galilean-relativity.md`, `wiki/concepts/hanlons-razor.md`, `wiki/concepts/map-is-not-territory.md`, `wiki/concepts/occams-broom.md`, `wiki/concepts/perspective-bias.md`, `wiki/sources/src_hanlons-razor.md`, `wiki/sources/src_occams-razor.md`.

Tổng 382 mục gồm 363 cảnh báo liên kết đơn và 19 cảnh báo nhóm; mỗi nhóm có thể chứa nhiều liên kết. Con số 261 chỉ tính đích riêng trong cảnh báo đơn. Báo cáo nêu 18 cảnh báo đơn ưu tiên, không phải danh sách đầy đủ. Đích thiếu không tự chứng minh đó là khái niệm cần biên soạn.

## Giới hạn kiểm tra

1. Script chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`; 0 ERROR không chứng nhận tuân thủ toàn bộ đặc tả. Kiểm tra thứ tự phần có giới hạn.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR; lượt này không có cảnh báo loại đó.
3. Kiểm tra đích có thể tính liên kết trong khối mã; tập tag được cố định trong script. Topic chỉ được kiểm tra theo quy tắc nhẹ.

## Escalations

Không xác nhận phát hiện hệ thống mới. Hai đích ưu tiên tiếp tục có 18 cảnh báo như lượt trước. Các số tổng hợp bằng nhau không chứng minh thành phần chi tiết hoàn toàn không đổi.

## Verification

- Đã đọc `wiki/meta/format-spec.md`, `wiki/meta/index-spec.md`; chạy `validate.py` và `parse_issues.py`. Script báo 0 lỗi đọc.
- Báo cáo ngày 12-12 còn pending; so sánh ở mức tổng hợp. Git có thay đổi trong phạm vi sau lượt trước; không suy luận rằng không có sửa chữa.
- Không sửa nội dung wiki. Chỉ ghi báo cáo và cập nhật hàng đợi trong `wiki/reviews/`.
