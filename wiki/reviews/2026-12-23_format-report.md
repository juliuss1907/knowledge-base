# Format Validation — 2026-12-23

**Status:** pending
**Issues found:** 382
**Created:** 2026-12-23 08:06 +0700
**Validator:** format-validator
**Files checked:** 1238 (663 concepts, 244 sources, 34 indexes, 297 topics)
**ERRORs**: 0
**WARNINGS**: 382
**INFOS:** 0
**Total issues**: 382
Files checked: 1238
Total issues: 382

Δ from 2026-12-21 23:15 (pending — lượt trước): tổng tệp, số cảnh báo, số cảnh báo đơn và nhóm, số đích riêng trong cảnh báo đơn đều không đổi. Không có dữ liệu đầy đủ của lượt trước để khẳng định mọi cảnh báo có thành phần giống hệt hoặc không có sửa chữa.

| Chỉ số | 12-21 | 12-23 | Chênh lệch |
|---|---:|---:|---:|
| Tệp kiểm tra | 1238 | 1238 | 0 |
| ERROR | 0 | 0 | 0 |
| WARNING | 382 | 382 | 0 |
| Liên kết đơn / nhóm | 363 / 19 | 363 / 19 | 0 / 0 |
| Đích riêng trong cảnh báo đơn | 261 | 261 | 0 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1238 | 663 | 244 | 34 | 297 |

## Liên kết ưu tiên xác minh

**Severity:** WARNING  
**Category:** Markdown  
**Current:** Bộ kiểm tra không tìm thấy hai đích sau.  
**Expected:** Wikilink trỏ đến tệp tồn tại theo `format-spec.md` §6.2.  
**Suggested fix:** Kiểm tra ngữ cảnh từng liên kết; tạo đích khi có nguồn và phù hợp, hoặc sửa thành đích đúng sau khi duyệt. Không xóa hàng loạt để giảm số cảnh báo.

1. `[[game-theory]]` — 10 cảnh báo: `wiki/concepts/greshams-law.md`, `wiki/concepts/incentives-mental-model.md`, `wiki/concepts/mutually-assured-destruction.md`, `wiki/concepts/nash-equilibrium.md`, `wiki/concepts/negotiation.md`, `wiki/concepts/reciprocity.md`, `wiki/concepts/repeated-games.md`, `wiki/concepts/ultimatum-game.md`, `wiki/concepts/zero-sum-game.md`, `wiki/sources/src_mutually-assured-destruction.md`.
2. `[[confirmation-bias]]` — 8 cảnh báo: `wiki/concepts/framing-mental-model.md`, `wiki/concepts/galilean-relativity.md`, `wiki/concepts/hanlons-razor.md`, `wiki/concepts/map-is-not-territory.md`, `wiki/concepts/occams-broom.md`, `wiki/concepts/perspective-bias.md`, `wiki/sources/src_hanlons-razor.md`, `wiki/sources/src_occams-razor.md`.

382 mục gồm 363 cảnh báo liên kết đơn và 19 cảnh báo nhóm; một nhóm có thể chứa nhiều liên kết. Con số 261 chỉ tính đích riêng trong cảnh báo đơn. Báo cáo nêu 18 cảnh báo đơn ưu tiên, không phải danh sách đầy đủ. Không thể suy ra mọi đích thiếu đều là khái niệm cần biên soạn.

## Giới hạn kiểm tra

1. Script chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`; 0 ERROR không chứng nhận tuân thủ toàn bộ đặc tả.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR; lượt này không có cảnh báo loại đó.
3. Kiểm tra đích có thể tính liên kết trong khối mã; tập tag cố định trong script. Topic chỉ được kiểm tra theo quy tắc nhẹ.

## Escalations

Không xác nhận phát hiện hệ thống mới. Hai đích ưu tiên tiếp tục có 18 cảnh báo như lượt trước. Tổng bằng nhau không chứng minh thành phần chi tiết hoàn toàn không đổi.

## Verification

- Đã đọc `wiki/meta/format-spec.md`, `wiki/meta/index-spec.md`; chạy `validate.py` và `parse_issues.py`. Script báo 0 lỗi đọc.
- Đã đối chiếu 18 dòng cảnh báo ưu tiên trong kết quả máy. Báo cáo 12-21 còn pending; chỉ so sánh số liệu tổng hợp.
- Git HEAD ngày 12-19; tệp index sửa và ba tệp nội dung/topic chưa theo dõi có thể không thể hiện trong git log. Không dùng git log đơn độc để kết luận hoạt động hay số tệp mới.
- Không sửa nội dung wiki. Chỉ ghi báo cáo và hàng đợi trong `wiki/reviews/`.
