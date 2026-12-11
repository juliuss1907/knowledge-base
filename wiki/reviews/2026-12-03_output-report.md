# Output Validation — 2026-12-03

**Status:** applied
**Approved by:** Julius
**Applied:** 2026-12-11 — Kara; Connor đã đối chiếu 2 WARNING trên tệp hiện tại. Chưa chạy lại toàn bộ validator.
**Issues found:** 2 (0 ERROR, 2 WARNING, 0 INFO)
**Created:** 2026-12-03 23:01 +0700
**Validator:** output-validator

## Phạm vi và kết quả

- Quét cơ học 886 tệp: 237 nguồn và 649 khái niệm. Đọc chi tiết 4 tệp thay đổi sau báo cáo 2026-12-02: `ai-dependency.md`, `ai-evals.md`, `high-agency.md` và `src_building-reliable-ai-agents-gemini-neon-4.md`. Ba khái niệm có `last_updated: 2026-12-03`; chúng là tệp cập nhật, không phải tệp mới tạo. Nguồn còn lại giữ `date_compiled: 2026-12-01`.
- So sánh với trạng thái Git trước báo cáo 12-02: cả 5 vấn đề trong báo cáo 2026-12-01 đã được xử lý ở phần nội dung được nêu: bỏ số 99%, sửa định nghĩa eval, phân biệt ngày tiếp nhận với ngày xuất bản, sửa khoảng trắng và bỏ ý trùng. Đây là xác nhận nội dung trên đĩa, không phải xác minh độc lập toàn bộ nguồn gốc.
- Bốn nhóm mẫu mất chữ i không có kết quả. Quick-scan không phát hiện các mẫu lỗi `người` được quét. Các số 117 định nghĩa một câu và 77 khái niệm dưới 5 ý là heuristic toàn kho, chưa xác minh từng trường hợp.
- Hai vấn đề dưới đây nằm trong phần đã có trước của hai khái niệm vừa cập nhật; không khẳng định chúng được tạo hôm nay. Các liên kết thiếu đã nêu trong báo cáo 12-01 không được tính lại.
- Ngoài 4 tệp trên, các tệp không đổi chỉ được kiểm tra cơ học; không đánh giá chi tiết toàn bộ kho theo bốn chiều. Không xác minh độc lập mọi dữ kiện hoặc nội dung trực tuyến. Không sửa, di chuyển hay xóa tệp nội dung.

## Issue 1: Nhận định không thể dạy được trình bày như sự thật tuyệt đối

**File:** `wiki/concepts/high-agency.md:32`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Khẳng định high agency không thể dạy trong trường được trình bày không có giới hạn hoặc quy thuộc. Nguồn biên soạn `wiki/sources/src_ai-future-skills.md:38-39` nêu đây là lập luận của bài viết, không cung cấp chứng cứ loại trừ khả năng dạy hoặc rèn luyện kỹ năng này.
**Evidence:** “Không thể dạy trong trường: Phải phát triển qua tự học, tự thử nghiệm, và tự phản chiếu — không thể truyền đạt theo cách thông thường”.
**Suggested fix:** Quy thuộc nhận định cho tác giả, nêu đây là quan điểm thay vì kết luận đã chứng minh; hoặc bổ sung bằng chứng nghiên cứu phù hợp và giới hạn kết luận.

## Issue 2: Các dự báo về eval được trình bày như quy luật phổ quát

**File:** `wiki/concepts/ai-evals.md:23-29`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Các dự báo và nhận định chiến lược được nêu không có điều kiện hoặc quy thuộc, dù định nghĩa và ý đầu tiên đã phân biệt quan điểm a16z với sự thật được xác lập. Phần này không chứng minh rằng eval phổ thông không thể tạo lợi thế hoặc rằng bộ eval sẽ luôn là tài nguyên quý nhất.
**Evidence:** “Generic evals hoặc agents không tạo ra edge cho organizations”; “Eval suite sẽ trở thành tài nguyên quý giá nhất của một firm”.
**Suggested fix:** Quy thuộc các nhận định cho nguồn tương ứng; diễn đạt là khả năng hoặc dự báo có điều kiện, không phải quy luật áp dụng cho mọi tổ chức.
