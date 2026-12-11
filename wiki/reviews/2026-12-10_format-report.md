# Format Validation — 2026-12-10

**Status:** approved
**Approved by:** Julius
**Issues found:** 394
**Created:** 2026-12-10 23:16:00 +0700
**Validator:** format-validator
**Files checked:** 1220 (654 concepts, 239 sources, 34 indexes, 293 topics)
**ERRORs**: 0
**WARNINGS**: 394
**INFOS:** 0
**Total issues**: 394
Files checked: 1220
Total issues: 394

Δ from 2026-12-09 23:15:45 (pending — lượt trước): các số tổng hợp không đổi. Không có danh sách đầy đủ của lượt trước để xác nhận từng cảnh báo không đổi.

| Chỉ số | 2026-12-09 | 2026-12-10 | Chênh lệch |
|---|---:|---:|---:|
| Tệp kiểm tra | 1220 | 1220 | 0 |
| ERROR | 0 | 0 | 0 |
| WARNING | 394 | 394 | 0 |
| Cảnh báo liên kết đơn / nhóm | 375 / 19 | 375 / 19 | 0 / 0 |
| Đích riêng trong cảnh báo đơn | 267 | 267 | 0 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1220 | 654 | 239 | 34 | 293 |

## Liên kết ưu tiên xác minh

**Severity:** WARNING  
**Category:** Markdown  
**Current:** Bộ kiểm tra không tìm thấy các đích sau.  
**Expected:** Wikilink trỏ tới tệp tồn tại theo `format-spec.md` §6.2.  
**Suggested fix:** Kiểm tra ngữ cảnh; tạo đích nếu phù hợp và có nguồn, hoặc sửa sang đích đúng. Không xóa hàng loạt để giảm cảnh báo.

1. `[[game-theory]]` — 10 cảnh báo: `wiki/concepts/greshams-law.md`, `wiki/concepts/incentives-mental-model.md`, `wiki/concepts/mutually-assured-destruction.md`, `wiki/concepts/nash-equilibrium.md`, `wiki/concepts/negotiation.md`, `wiki/concepts/reciprocity.md`, `wiki/concepts/repeated-games.md`, `wiki/concepts/ultimatum-game.md`, `wiki/concepts/zero-sum-game.md`, `wiki/sources/src_mutually-assured-destruction.md`.
2. `[[confirmation-bias]]` — 8 cảnh báo: `wiki/concepts/framing-mental-model.md`, `wiki/concepts/galilean-relativity.md`, `wiki/concepts/hanlons-razor.md`, `wiki/concepts/map-is-not-territory.md`, `wiki/concepts/occams-broom.md`, `wiki/concepts/perspective-bias.md`, `wiki/sources/src_hanlons-razor.md`, `wiki/sources/src_occams-razor.md`.

Tổng 394 mục gồm 375 cảnh báo liên kết đơn và 19 cảnh báo nhóm; mỗi nhóm có thể chứa nhiều liên kết. Con số 267 chỉ tính đích riêng trong cảnh báo đơn, không bao gồm các đích ẩn trong nhóm. Báo cáo nêu 18 cảnh báo đơn ưu tiên, không phải danh sách đầy đủ.

## Giới hạn kiểm tra

1. Script chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`; 0 ERROR không chứng nhận tuân thủ toàn bộ đặc tả. Thứ tự phần được kiểm tra bằng danh sách dựng theo thứ tự chuẩn, không phải thứ tự thực tế.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR; lượt này không có cảnh báo loại đó.
3. Kiểm tra đích có thể tính liên kết trong khối mã; tập tag được cố định trong script. Topic chỉ được kiểm tra theo quy tắc nhẹ.

## Escalations

Không xác nhận phát hiện hệ thống mới. Các liên kết thiếu là tồn đọng đã ghi nhận; tổng không đổi không chứng minh từng cảnh báo không đổi.

## Verification

- Đã đọc `format-spec.md` và `index-spec.md`; chạy `validate.py` và `parse_issues.py`. Script báo 0 lỗi đọc.
- Lượt trước vẫn `pending`, dùng làm mốc quan sát; không khẳng định không có chỉnh sửa giữa hai lượt. Git ghi nhận sửa các tệp tag và topic; trạng thái làm việc tại thời điểm kiểm tra không có thay đổi chưa commit trong các thư mục được quét.
- Không sửa nội dung wiki. Chỉ ghi báo cáo và cập nhật hàng đợi trong `wiki/reviews/`.
