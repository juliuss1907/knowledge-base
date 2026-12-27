# Output Validation — 2026-12-25

**Status:** pending
**Issues found:** 2 (0 ERROR, 2 WARNING, 0 INFO)
**Created:** 2026-12-25 23:02 +0700
**Validator:** output-validator
**Files checked:** Quét cơ học 909 tệp (245 nguồn + 664 khái niệm); đọc chi tiết 2 tệp mới hoặc cập nhật và đối chiếu bản raw liên quan.

## Phạm vi và giới hạn

Hai tệp có ngày biên soạn hoặc cập nhật 2026-12-25 cũng là hai tệp có thời gian sửa sau báo cáo Output 2026-12-24. Đã đọc toàn văn hai tệp và bản raw, đối chiếu các phát biểu chính với bản raw, kiểm tra tiêu đề, liên kết liên quan và tiếng Việt. Chưa xác minh độc lập bài đăng X hoặc các trang sản phẩm, vì vậy đối chiếu với raw không chứng minh tính xác thực của nguồn hay tình trạng tính năng hiện nay. Các tệp cũ chỉ được quét cơ học, không được đánh giá đầy đủ cả bốn chiều trong lượt này.

Quick-scan báo 116 định nghĩa một dấu kết câu và 78 khái niệm có ít ý; đây là tín hiệu cơ học toàn kho, không phải 194 lỗi mới đã xác nhận. Bốn nhóm mẫu mất chữ i, có xét chữ hoa, không có kết quả. Không sửa tệp nội dung.

## Issue 1: Chưa đủ số ý chính theo tiêu chí

**File:** `wiki/concepts/gemini-in-chrome.md:18-23`
**Severity:** WARNING
**Dimension:** Completeness
**Issue:** Mục Key ideas có 4 ý, dưới ngưỡng 5–10 của validator.
**Evidence:** Bốn gạch đầu dòng lần lượt đề cập Skills, tóm tắt và so sánh tab, auto browse, và điều kiện khả dụng.
**Suggested fix:** Sau khi được duyệt, bổ sung một ý độc lập có cơ sở trong raw; chẳng hạn bước xác nhận đối với hành động nhạy cảm theo `raw/posts/2026-12-23_70-most-helpful-tips-and-prompts-of-2026.md:72-73`. Không tách ý máy móc nếu không tăng thông tin.

## Issue 2: Thiếu phạm vi thiết bị cho Skills

**File:** `wiki/concepts/gemini-in-chrome.md:20`; `wiki/sources/src_70-most-helpful-tips-and-prompts-of-2026.md:28`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Hai tệp nêu khả năng lưu và chạy lại Skills trong Chrome mà không nêu giới hạn desktop được bản raw gắn với tính năng này. Câu có thể khiến người đọc hiểu rằng thao tác này áp dụng trên mọi nền tảng Chrome.
**Evidence:** Concept ghi “Có thể lưu prompt từ lịch sử chat hoặc chọn từ thư viện Skills”; raw dòng 43–44 ghi “Skills in Chrome on desktop”.
**Suggested fix:** Đối chiếu công bố gốc, rồi ghi rõ phạm vi desktop trong cả hai tệp nếu nguồn gốc xác nhận; không suy rộng điều kiện của Skills sang các tính năng khác.

## Hành động

Chờ Julius duyệt trước khi Fix Agent chỉnh sửa. Không di chuyển hoặc xóa tệp.
