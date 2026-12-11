# Format Validation — 2026-12-04

**Status:** approved
**Approved by:** Julius
**Issues found:** 394
**Created:** 2026-12-04 23:15:19 +0700
**Validator:** format-validator
**Files checked:** 1208 (649 concepts, 237 sources, 34 indexes, 288 topics)
**ERRORs**: 0
**WARNINGS**: 394
**INFOS:** 0
**Total issues**: 394
Files checked: 1208
Total issues: 394

Δ from 2026-12-03 23:15:17 (pending — lượt trước): tổng giảm 24 WARNING; bộ kiểm tra không còn báo 24 trường `parent` không trích dẫn. Số cảnh báo liên kết đơn, nhóm và đích riêng không đổi; số lượng bằng nhau không chứng minh toàn bộ thành phần giống nhau.

| Chỉ số | 2026-12-03 | 2026-12-04 | Chênh lệch |
|---|---:|---:|---:|
| Tệp kiểm tra | 1208 | 1208 | 0 |
| ERROR | 0 | 0 | 0 |
| WARNING | 418 | 394 | −24 |
| Liên kết đơn / nhóm | 375 / 19 | 375 / 19 | 0 / 0 |
| Đích riêng trong mục đơn | 267 | 267 | 0 |
| Cảnh báo khác | 24 | 0 | −24 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1208 | 649 | 237 | 34 | 288 |

## Các liên kết cần ưu tiên xác minh

**Severity:** WARNING  
**Category:** Markdown  
**Current:** Những liên kết dưới đây không có đích mà bộ kiểm tra tìm thấy.  
**Expected:** Wikilink trỏ đến tệp tồn tại theo `format-spec.md` §6.2.  
**Suggested fix:** Kiểm tra ngữ cảnh từng liên kết; tạo nội dung đích nếu thực sự cần và có nguồn, hoặc sửa liên kết sang đích đúng. Không xóa hàng loạt chỉ để giảm số cảnh báo.

Hai đích phổ biến nhất trong các cảnh báo đơn, tổng 18 mục:

1. `[[game-theory]]` — 10 mục: `wiki/concepts/greshams-law.md`, `wiki/concepts/incentives-mental-model.md`, `wiki/concepts/mutually-assured-destruction.md`, `wiki/concepts/nash-equilibrium.md`, `wiki/concepts/negotiation.md`, `wiki/concepts/reciprocity.md`, `wiki/concepts/repeated-games.md`, `wiki/concepts/ultimatum-game.md`, `wiki/concepts/zero-sum-game.md`, `wiki/sources/src_mutually-assured-destruction.md`.
2. `[[confirmation-bias]]` — 8 mục: `wiki/concepts/framing-mental-model.md`, `wiki/concepts/galilean-relativity.md`, `wiki/concepts/hanlons-razor.md`, `wiki/concepts/map-is-not-territory.md`, `wiki/concepts/occams-broom.md`, `wiki/concepts/perspective-bias.md`, `wiki/sources/src_hanlons-razor.md`, `wiki/sources/src_occams-razor.md`.

Tổng 394 mục gồm 375 cảnh báo liên kết đơn và 19 cảnh báo nhóm; mỗi nhóm có thể chứa nhiều liên kết. Con số 267 chỉ tính đích riêng trong các cảnh báo đơn, không bao gồm các đích ẩn trong nhóm.

## Giới hạn kiểm tra

1. Bộ kiểm tra chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`; 0 ERROR không chứng nhận tuân thủ toàn bộ đặc tả.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR; lần này không có cảnh báo loại đó.
3. Kiểm tra đích có thể tính liên kết trong khối mã; tập tag được cố định trong script. Topic được kiểm tra theo quy tắc nhẹ.

## Escalations

24 cảnh báo `parent` đã biến mất trong kết quả quét. Git ghi nhận ví dụ `wiki/tag/ai.md` đổi `parent: [[tag]]` thành `parent: "[[tag]]"` trong commit `1b1aff461`; không suy luận việc phê duyệt báo cáo 12-03 từ thay đổi này. Khác biệt giữa ví dụ `index-spec.md` dòng 333 và ghi chú `format-spec.md` dòng 475 vẫn cần làm rõ; đã báo trước đó.

## Verification

- Đã đọc hai đặc tả; chạy `validate.py` và `parse_issues.py`; script báo 0 lỗi đọc.
- Git ghi nhận tái tạo tệp tag và topic sau lượt trước; không có thay đổi đang chờ theo `git status` trong phạm vi quét tại thời điểm kiểm tra.
- Không sửa tệp nội dung wiki; chỉ ghi báo cáo và cập nhật hàng đợi trong `wiki/reviews/`.
