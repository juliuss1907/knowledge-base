# Output Validation — 2026-12-11

**Status:** pending
**Issues found:** 4 (0 ERROR, 3 WARNING, 1 INFO)
**Created:** 2026-12-11 23:01 +0700
**Validator:** output-validator
**Files checked:** 898 tệp được quét cơ học (239 nguồn + 659 khái niệm); đọc chi tiết 18 tệp thay đổi sau báo cáo 2026-12-10 (6 nguồn + 12 khái niệm). Trong đó 12 khái niệm có `last_updated: 2026-12-11`; không coi tất cả là tệp tạo mới. Sáu nguồn giữ ngày biên soạn cũ và được sửa sau báo cáo trước.

## Phạm vi và giới hạn

Quét nhanh toàn bộ nguồn và khái niệm; bốn nhóm mẫu mất chữ i không có kết quả. Kiểm tra liên kết đích chính xác và đối chiếu nguồn trong frontmatter với mục Sources của 12 khái niệm được đọc; không phát hiện thiếu backlink nguồn trong số đó. Các phát hiện dưới đây có thể tồn tại từ trước trong các tệp vừa được sửa; không quy chúng cho lần sửa hôm nay.

**Giới hạn:** Không đọc và đánh giá chi tiết toàn bộ 898 tệp như yêu cầu; không đối chiếu độc lập các khẳng định với nguồn gốc trên web. Quét cơ học không chứng minh tính chính xác, đầy đủ, mạch lạc hay chất lượng tiếng Việt của toàn kho. Không có cơ sở kết luận các tệp không nêu dưới đây hoàn toàn đúng.

## Issue 1: Dự báo về agency và AI được nêu như sự thật chắc chắn

**File:** `wiki/concepts/high-agency.md:18,29`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Nhận định về kỹ năng quý giá nhất và khả năng AI không thể thay thế con người là dự báo, không phải kết luận đã chứng minh; tệp không quy thuộc các khẳng định này cho nguồn hoặc giới hạn bối cảnh.
**Evidence:** “Kỹ năng quý giá nhất” và “Agency = AI không thể thay thế bạn”.
**Suggested fix:** Quy thuộc dự báo cho tác giả nguồn tương ứng; diễn đạt có điều kiện, không khẳng định AI không thể thay thế con người nói chung.

## Issue 2: Sáu liên kết không có đích chính xác

**File:** `wiki/sources/src_activation-energy.md:41-42`; `wiki/sources/src_the-revenge-of-the-business-idiot.md:47`; `wiki/concepts/high-agency.md:38,41-42`
**Severity:** WARNING
**Dimension:** Completeness
**Issue:** Sáu liên kết có sẵn trong ba tệp được sửa không tìm thấy đích concept hoặc source theo tên chính xác. Chưa kiểm tra đầy đủ nguyên liệu raw, nên không kết luận các đích không có khả năng được biên soạn sau này.
**Evidence:** `[[momentum]]`, `[[breaking-point]]`, `[[executive-ai-psychosis]]`, `[[sovereign-individual]]`, `[[self-directed-learning]]`, `[[growth-mindset]]`; không tồn tại `wiki/concepts/<slug>.md` hoặc `wiki/sources/src_<slug>.md` tương ứng.
**Suggested fix:** Đối chiếu danh sách đích gãy của Format Validator và nguồn raw; biên soạn đích có nguồn phù hợp hoặc đề xuất chỉnh/gỡ liên kết sau khi duyệt.

## Issue 3: Nhận định của tác giả bị trình bày như sự thật phổ quát

**File:** `wiki/sources/src_the-revenge-of-the-business-idiot.md:24,30,34,37`
**Severity:** WARNING
**Dimension:** Coherence
**Issue:** Bản tóm tắt và các ý chính chuyển những lời phê bình và nhận định tuyệt đối của tác giả thành các mệnh đề không quy thuộc. Điều này làm mất ranh giới giữa ý kiến, cáo buộc và sự kiện đã kiểm chứng; chưa đối chiếu bài gốc hoặc nguồn Bloomberg độc lập trong lượt này.
**Evidence:** “AI never says no” và “Facebook, Google Search bị làm tệ cố ý”.
**Suggested fix:** Quy thuộc các nhận định cho Ed Zitron; phân biệt cáo buộc về Salesforce với kết luận đã được kiểm chứng và dẫn nguồn gốc cụ thể nếu xác nhận.

## Issue 4: Từ cuối câu bị cắt

**File:** `wiki/sources/src_the-revenge-of-the-business-idiot.md:24`
**Severity:** INFO
**Dimension:** Vietnamese
**Issue:** Từ cuối câu trong phần tóm tắt bị thiếu ký tự.
**Evidence:** “không hiểu mình đang làm g.”
**Suggested fix:** Sửa thành “không hiểu mình đang làm gì.” và rà soát câu sau khi được duyệt.

## Hành động

Đề nghị duyệt các phát hiện trước khi sửa. Không sửa, di chuyển hoặc xóa nội dung nguồn và khái niệm trong lượt kiểm tra.
