# Output Validation — 2026-12-20

**Status:** pending
**Issues found:** 1 (0 ERROR, 1 WARNING, 0 INFO)
**Created:** 2026-12-20 23:04 +0700
**Validator:** output-validator
**Files checked:** Quét cơ học 907 tệp (244 nguồn, 663 khái niệm); đọc chi tiết 2 tệp mới (1 nguồn, 1 khái niệm).

## Phạm vi và giới hạn

Quét nhanh toàn bộ `wiki/sources/` và `wiki/concepts/`; đọc hai tệp mới hoặc cập nhật sau báo cáo 2026-12-19, kể cả khái niệm có trạng thái draft nằm trong `wiki/concepts/`. Đối chiếu các chủ đề chính với bản chép lời tự động tại `raw/videos/2026-05-26_su-vo-dao-duc-cua-ai-trong-truyen-thong-marketing.md`. Bản chép lời có thể có lỗi; không xác minh độc lập toàn bộ nghiên cứu hoặc mọi khẳng định trong video. Các tệp cũ chỉ được quét cơ học, không được đọc và thẩm định từng khẳng định trong lượt này.

Bốn nhóm mẫu lỗi mất chữ i được kiểm tra bổ sung, không có kết quả. Bộ quét báo 116 định nghĩa có một dấu kết câu và 77 khái niệm ít ý; đó là tín hiệu cơ học tồn đọng, không phải số lỗi đã xác nhận. Hai tệp mới dẫn tới nhau theo tên tệp chính xác.

## Issue 1: Mục khái niệm liên quan để trống

**File:** wiki/concepts/dao-duc-ai-trong-marketing.md:25–27
**Severity:** WARNING
**Dimension:** Completeness
**Issue:** Mục `Related concepts` không có nội dung, làm người đọc không có liên kết tới các khái niệm liên quan để tìm hiểu tiếp.
**Evidence:** `## Related concepts` được theo ngay bởi `## Sources`, không có mục nào ở giữa.
**Suggested fix:** Chọn và bổ sung các liên kết thật sự phù hợp, có đích tồn tại; nếu không có khái niệm phù hợp, ghi rõ chưa có thay vì tạo liên kết dự kiến không tồn tại.

## Hành động

Chờ Julius duyệt trước khi Fix Agent sửa. Lượt kiểm tra không sửa, di chuyển hoặc xóa tệp nội dung.
