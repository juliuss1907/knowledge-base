# Format Validation — 2026-12-11

**Status:** pending
**Issues found:** 382
**Created:** 2026-12-11 23:16:04 +0700
**Validator:** format-validator
**Files checked:** 1225 (659 concepts, 239 sources, 34 indexes, 293 topics)
**ERRORs**: 0
**WARNINGS**: 382
**INFOS:** 0
**Total issues**: 382
Files checked: 1225
Total issues: 382

Δ from 2026-12-11 11:48 (kiểm tra lại, approved): tổng giảm 9 WARNING; số tệp tăng 5. Đây là chênh lệch ròng, không xác nhận từng cảnh báo đã được sửa.

| Chỉ số | 11:48 | 23:16 | Chênh lệch |
|---|---:|---:|---:|
| Tệp kiểm tra | 1220 | 1225 | +5 |
| ERROR | 0 | 0 | 0 |
| WARNING | 391 | 382 | -9 |
| Cảnh báo liên kết đơn / nhóm | 372 / 19 | 363 / 19 | -9 / 0 |
| Đích riêng trong cảnh báo đơn | 266 | 261 | -5 |

---

| Files checked | Concepts | Sources | Indexes | Topics |
|---|---|---|---|---|
| 1225 | 659 | 239 | 34 | 293 |

## Liên kết ưu tiên xác minh

**Severity:** WARNING  
**Category:** Markdown  
**Current:** Bộ kiểm tra không tìm thấy các đích sau.  
**Expected:** Wikilink trỏ tới tệp tồn tại theo `format-spec.md` §6.2.  
**Suggested fix:** Kiểm tra ngữ cảnh từng liên kết; tạo đích nếu phù hợp và có nguồn hoặc sửa thành đích đúng. Không xóa hàng loạt chỉ để giảm cảnh báo.

1. `[[game-theory]]` — 10 cảnh báo: `wiki/concepts/greshams-law.md`, `wiki/concepts/incentives-mental-model.md`, `wiki/concepts/mutually-assured-destruction.md`, `wiki/concepts/nash-equilibrium.md`, `wiki/concepts/negotiation.md`, `wiki/concepts/reciprocity.md`, `wiki/concepts/repeated-games.md`, `wiki/concepts/ultimatum-game.md`, `wiki/concepts/zero-sum-game.md`, `wiki/sources/src_mutually-assured-destruction.md`.
2. `[[confirmation-bias]]` — 8 cảnh báo: `wiki/concepts/framing-mental-model.md`, `wiki/concepts/galilean-relativity.md`, `wiki/concepts/hanlons-razor.md`, `wiki/concepts/map-is-not-territory.md`, `wiki/concepts/occams-broom.md`, `wiki/concepts/perspective-bias.md`, `wiki/sources/src_hanlons-razor.md`, `wiki/sources/src_occams-razor.md`.

Tổng 382 mục gồm 363 cảnh báo liên kết đơn và 19 cảnh báo nhóm; mỗi nhóm có thể chứa nhiều liên kết. Con số 261 chỉ tính đích riêng trong cảnh báo đơn, không bao gồm các đích ẩn trong nhóm. Báo cáo nêu 18 cảnh báo đơn ưu tiên, không phải danh sách đầy đủ. Liên kết thiếu không tự chứng minh đó là tham chiếu hợp lệ tới khái niệm chưa biên soạn.

## Giới hạn kiểm tra

1. Script chưa bao phủ đầy đủ kiểu danh sách, một số kiểu trường, thứ tự phần và đích chứa `/`; 0 ERROR không chứng nhận tuân thủ toàn bộ đặc tả. Thứ tự phần được kiểm tra bằng danh sách dựng theo thứ tự chuẩn, không phải thứ tự thực tế.
2. Script phân loại `original` không tìm thấy là WARNING dù `format-spec.md` §3.2 quy định ERROR; lượt này không có cảnh báo loại đó.
3. Kiểm tra đích có thể tính liên kết trong khối mã; tập tag được cố định trong script. Topic chỉ được kiểm tra theo quy tắc nhẹ.

## Escalations

Không xác nhận phát hiện hệ thống mới. Hai đích ưu tiên tiếp tục có 18 cảnh báo như báo cáo ngày 12-10. Không có dữ liệu đầy đủ của lượt 11:48 để xác nhận toàn bộ thành phần thay đổi.

## Verification

- Đã đọc `format-spec.md` và `index-spec.md`; chạy `validate.py` và `parse_issues.py`. Script báo 0 lỗi đọc.
- Lượt kiểm tra lại 11:48 cùng ngày đã được duyệt; duyệt không đồng nghĩa đã sửa. Git ghi nhận 5 concept mới sau lượt trước: `ai-hype-vs-reality`, `inertia`, `prompt-injection`, `quantitative-finance`, `reinforcement-learning`. Trạng thái làm việc tại thời điểm kiểm tra không có thay đổi chưa commit trong các thư mục được quét.
- Không sửa nội dung wiki. Chỉ ghi báo cáo và cập nhật hàng đợi trong `wiki/reviews/`.
