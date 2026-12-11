# Format Validation — 2026-12-05

**Status:** approved
**Approved by:** Julius
**Issues found:** 394
**Created:** 2026-12-05 23:15:37 +0700
**Validator:** format-validator
**Files checked:** 1208 (649 concepts, 237 sources, 34 indexes, 288 topics)
**ERRORs**: 0
**WARNINGS**: 394
**INFOS:** 0
**Total issues**: 394
Files checked: 1208
Total issues: 394

Δ from 2026-12-04 23:15:19 (pending — lượt trước): số tệp, số cảnh báo, số nhóm và số đích riêng trong cảnh báo đơn không đổi. Số lượng bằng nhau không chứng minh toàn bộ thành phần giống nhau; không suy luận các vấn đề đã được xử lý.

| Chỉ số | 2026-12-04 | 2026-12-05 | Chênh lệch |
|---|---:|---:|---:|
| Tệp kiểm tra | 1208 | 1208 | 0 |
| ERROR | 0 | 0 | 0 |
| WARNING | 394 | 394 | 0 |
| Liên kết đơn / nhóm | 375 / 19 | 375 / 19 | 0 / 0 |
| Đích riêng trong mục đơn | 267 | 267 | 0 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1208 | 649 | 237 | 34 | 288 |

## Các liên kết cần ưu tiên xác minh

**Severity:** WARNING  
**Category:** Markdown  
**Current:** Bộ kiểm tra không tìm thấy các đích dưới đây.  
**Expected:** Wikilink trỏ đến tệp tồn tại theo `format-spec.md` §6.2.  
**Suggested fix:** Xác minh từng ngữ cảnh; tạo nội dung đích nếu cần và có nguồn, hoặc sửa sang đích đúng. Không xóa liên kết hàng loạt chỉ để giảm cảnh báo.

Hai đích phổ biến nhất trong các cảnh báo đơn, tổng 18 mục:

1. `[[game-theory]]` — 10 mục: `wiki/concepts/greshams-law.md`, `wiki/concepts/incentives-mental-model.md`, `wiki/concepts/mutually-assured-destruction.md`, `wiki/concepts/nash-equilibrium.md`, `wiki/concepts/negotiation.md`, `wiki/concepts/reciprocity.md`, `wiki/concepts/repeated-games.md`, `wiki/concepts/ultimatum-game.md`, `wiki/concepts/zero-sum-game.md`, `wiki/sources/src_mutually-assured-destruction.md`.
2. `[[confirmation-bias]]` — 8 mục: `wiki/concepts/framing-mental-model.md`, `wiki/concepts/galilean-relativity.md`, `wiki/concepts/hanlons-razor.md`, `wiki/concepts/map-is-not-territory.md`, `wiki/concepts/occams-broom.md`, `wiki/concepts/perspective-bias.md`, `wiki/sources/src_hanlons-razor.md`, `wiki/sources/src_occams-razor.md`.

Tổng 394 mục gồm 375 cảnh báo liên kết đơn và 19 cảnh báo nhóm; mỗi nhóm có thể chứa nhiều liên kết. Con số 267 chỉ tính đích riêng trong các cảnh báo đơn, không bao gồm các đích ẩn trong nhóm.

## Giới hạn kiểm tra

1. Bộ kiểm tra chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`; 0 ERROR không chứng nhận tuân thủ toàn bộ đặc tả.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR; lượt này không có cảnh báo loại đó.
3. Kiểm tra đích có thể tính liên kết trong khối mã; tập tag được cố định trong script. Topic được kiểm tra theo quy tắc nhẹ.

## Escalations

Không có phát hiện hệ thống mới được xác nhận so với báo cáo trước. Khác biệt đã báo giữa ví dụ `parent` trong `index-spec.md` và ghi chú trích dẫn trong `format-spec.md` vẫn cần làm rõ.

## Verification

- Đã đọc hai đặc tả; chạy `validate.py` và `parse_issues.py`; script báo 0 lỗi đọc.
- `git status` không có thay đổi đang chờ trong các thư mục concept, source, tag và topic tại thời điểm kiểm tra; có commit liên quan sau lượt trước. Không suy luận thành phần cảnh báo không đổi từ tổng số bằng nhau.
- Không sửa tệp nội dung wiki; chỉ ghi báo cáo và cập nhật hàng đợi trong `wiki/reviews/`.
