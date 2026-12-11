# Format Validation — 2026-12-06

**Status:** approved
**Approved by:** Julius
**Issues found:** 394
**Created:** 2026-12-06 23:15:48 +0700
**Validator:** format-validator
**Files checked:** 1213 (651 concepts, 238 sources, 34 indexes, 290 topics)
**ERRORs**: 0
**WARNINGS**: 394
**INFOS:** 0
**Total issues**: 394
Files checked: 1213
Total issues: 394

Δ from 2026-12-05 23:15:37 (pending — lượt trước): thêm 5 tệp được kiểm tra; số cảnh báo và cách phân nhóm không đổi. Không có đủ dữ liệu từ lượt trước để khẳng định toàn bộ thành phần cảnh báo không đổi.

| Chỉ số | 2026-12-05 | 2026-12-06 | Chênh lệch |
|---|---:|---:|---:|
| Tệp kiểm tra | 1208 | 1213 | +5 |
| ERROR | 0 | 0 | 0 |
| WARNING | 394 | 394 | 0 |
| Cảnh báo liên kết đơn / nhóm | 375 / 19 | 375 / 19 | 0 / 0 |
| Đích riêng trong cảnh báo đơn | 267 | 267 | 0 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1213 | 651 | 238 | 34 | 290 |

## Liên kết ưu tiên xác minh

**Severity:** WARNING  
**Category:** Markdown  
**Current:** Bộ kiểm tra không tìm thấy đích liên kết.  
**Expected:** Wikilink trỏ đến tệp tồn tại theo `format-spec.md` §6.2.  
**Suggested fix:** Kiểm tra từng ngữ cảnh; tạo nội dung đích nếu phù hợp và có nguồn, hoặc sửa liên kết sang đích đúng. Không xóa hàng loạt chỉ để giảm số cảnh báo.

1. `[[game-theory]]` — 10 cảnh báo: `wiki/concepts/greshams-law.md`, `wiki/concepts/incentives-mental-model.md`, `wiki/concepts/mutually-assured-destruction.md`, `wiki/concepts/nash-equilibrium.md`, `wiki/concepts/negotiation.md`, `wiki/concepts/reciprocity.md`, `wiki/concepts/repeated-games.md`, `wiki/concepts/ultimatum-game.md`, `wiki/concepts/zero-sum-game.md`, `wiki/sources/src_mutually-assured-destruction.md`.
2. `[[confirmation-bias]]` — 8 cảnh báo: `wiki/concepts/framing-mental-model.md`, `wiki/concepts/galilean-relativity.md`, `wiki/concepts/hanlons-razor.md`, `wiki/concepts/map-is-not-territory.md`, `wiki/concepts/occams-broom.md`, `wiki/concepts/perspective-bias.md`, `wiki/sources/src_hanlons-razor.md`, `wiki/sources/src_occams-razor.md`.

Tổng 394 mục gồm 375 cảnh báo liên kết đơn và 19 cảnh báo nhóm; mỗi nhóm có thể chứa nhiều liên kết. Con số 267 chỉ tính đích riêng trong các cảnh báo đơn, không bao gồm các đích ẩn trong nhóm. Báo cáo nêu 18 cảnh báo đơn ưu tiên, không phải danh sách đầy đủ.

## Giới hạn kiểm tra

1. Script chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`; 0 ERROR không chứng nhận tuân thủ toàn bộ đặc tả.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR; lượt này không có cảnh báo loại đó.
3. Kiểm tra đích có thể tính liên kết trong khối mã; tập tag được cố định trong script. Topic chỉ được kiểm tra theo quy tắc nhẹ.

## Escalations

Không xác nhận phát hiện hệ thống mới. Các liên kết thiếu là tồn đọng đã ghi nhận; không suy luận chúng đã được sửa từ số lượng không đổi.

## Verification

- Đã đọc `format-spec.md` và `index-spec.md`; chạy `validate.py` và `parse_issues.py`. Script báo 0 lỗi đọc.
- Git ghi nhận thêm 2 concept, 1 source và 2 topic từ lượt trước; `git status` không ghi nhận thay đổi chưa lưu trong các thư mục nội dung được kiểm tra tại thời điểm đối chiếu.
- Báo cáo trước vẫn `pending`; các con số của nó được dùng để so sánh quan sát, không khẳng định không có chỉnh sửa giữa hai lượt.
- Không sửa tệp nội dung wiki. Chỉ ghi báo cáo và cập nhật hàng đợi trong `wiki/reviews/`.
