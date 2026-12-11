# Format — Kiểm tra lại 2026-12-11

**Status:** approved
**Approved by:** Julius
**Approved:** 2026-12-11 — chuyển Kara xử lý trong write zone; không xác nhận đã sửa.
**Created:** 2026-12-11 11:48 +0700
**Validator:** Connor — kiểm tra lại theo yêu cầu

## Kết quả

Chạy `validate.py` và `parse_issues.py`: 1.220 tệp (654 concepts, 239 sources, 34 indexes, 293 topics); 0 ERROR, 391 WARNING, 0 INFO; 0 lỗi đọc. Gồm 372 cảnh báo liên kết đơn và 19 nhóm; bộ phân tích ghi nhận 266 đích riêng trong cảnh báo đơn. So với report 10-12: 394 → 391 cảnh báo, 375 → 372 liên kết đơn; tổng giảm 3 không chứng minh thành phần còn lại không đổi.

Ba liên kết từng có trong `wiki/concepts/lifestyle-inflation.md` không còn ở tệp đó. Hai đích `psychology-of-money` và `saving-rate-vs-return` vẫn được báo trong `wiki/sources/src_tai-chinh-ca-nhan-9-ban-co-ang-thuc.md`; chưa coi toàn bộ các liên kết có cùng đích đã được giải quyết.

## Hành động và giới hạn

Kiểm tra ngữ cảnh từng liên kết trước khi tạo hoặc sửa đích; không xóa hàng loạt. Cảnh báo không tự chứng minh mọi liên kết đều là forward-reference hợp lệ. Bộ quét có các giới hạn được nêu trong `2026-12-10_format-report.md`, gồm thứ tự mục, đích chứa `/`, liên kết trong code fence và tag cố định; 0 ERROR không chứng nhận toàn bộ kho tuân thủ. Không sửa tệp nội dung.
