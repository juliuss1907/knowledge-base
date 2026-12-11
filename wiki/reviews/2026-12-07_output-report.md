# Output Validation — 2026-12-07

**Status:** applied
**Approved by:** Julius
**Applied:** 2026-12-11 — Kara; Connor đã đối chiếu 4 WARNING trên tệp hiện tại. Chưa chạy lại toàn bộ validator.
**Issues found:** 4 (0 ERROR, 4 WARNING, 0 INFO)
**Created:** 2026-12-07 23:00:48 +0700
**Validator:** output-validator
**Files checked:** 893 (239 sources + 654 concepts), quét cơ học; 5 tệp mới hoặc cập nhật được đọc chi tiết.

## Phạm vi và giới hạn

Đọc chi tiết `wiki/sources/src_what-happens-money-plan-ai-changes-job.md` và bốn concept `financial-independence-planning.md`, `human-capital-portfolio-risk.md`, `lifestyle-inflation.md`, `sequence-of-returns-risk.md`. Cả năm có ngày biên soạn hoặc cập nhật hôm nay và có thời gian sửa sau báo cáo 2026-12-06; một concept là tệp cũ được cập nhật. Đối chiếu bài raw `raw/articles/2026-12-04_what-happens-money-plan-ai-changes-job.md` và source cũ về tài chính cá nhân. Chưa xác minh độc lập nguồn web hoặc tính đúng đắn của mọi khẳng định trong 888 tệp còn lại; quét cơ học không phải đọc, kiểm chứng nội dung đầy đủ toàn kho.

Bốn nhóm mẫu lỗi mất chữ i, bao gồm dạng viết hoa, không có kết quả trong sources/concepts. Source mới có `## Key points`; concept đa nguồn có đủ hai backlink trong mục Sources. Quét nhanh ghi nhận 117 định nghĩa một câu và 77 concept ít ý chính theo heuristic; các số này không tự động là lỗi mới.

---

## Issue 1: Điều kiện so sánh thời gian độc lập tài chính bị mất

**File:** `wiki/concepts/lifestyle-inflation.md:27`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Câu áp dụng kết luận cho mọi trường hợp chi tiêu tăng cùng mức tăng lương. Nguồn so sánh theo tỷ lệ tiết kiệm và cùng các giả định về lợi suất, rút tiền; tăng cùng một số tiền tuyệt đối làm tỷ lệ tiết kiệm giảm, trong khi các điều kiện khác như tài sản ban đầu cũng ảnh hưởng thời gian. Ngoài ra, chi tiêu tăng thêm vẫn có thể mang lại giá trị tiêu dùng, dù không góp vào tích lũy.
**Evidence:** “Nếu chi tiêu tăng cùng mức tăng lương, thu nhập cao hơn không rút ngắn thời gian đạt financial independence; phần tăng thêm chỉ có giá trị khi được giữ lại để tiết kiệm hoặc đầu tư.” Raw dòng 68 nêu các biến savings rate, lợi suất thực và tỷ lệ rút tiền.
**Suggested fix:** Diễn đạt rõ đây là kết quả trong mô hình có tỷ lệ tiết kiệm và các giả định tương ứng giống nhau; phân biệt tăng cùng tỷ lệ với tăng cùng số tiền, và giới hạn giá trị được nói đến là giá trị đối với mục tiêu tích lũy.

---

## Issue 2: Tỷ lệ tiết kiệm bị coi là biến duy nhất có thể kiểm soát

**File:** `wiki/concepts/lifestyle-inflation.md:25`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Câu khẳng định tuyệt đối về khả năng kiểm soát là quá mạnh: người lập kế hoạch cũng có thể điều chỉnh một số quyết định như phân bổ tài sản hoặc thời điểm chi tiêu, dù không kiểm soát chắc chắn kết quả. Nguồn wiki cũ cũng phát biểu theo cách này; trích nguồn không làm khẳng định phổ quát trở nên đúng.
**Evidence:** “Tỷ lệ tiết kiệm là biến số duy nhất bạn kiểm soát được (không thể kiểm soát thị trường)”.
**Suggested fix:** Đổi thành tỷ lệ tiết kiệm là một biến có thể chủ động tác động, với mức độ kiểm soát tùy thu nhập và hoàn cảnh; phân biệt quyết định với kết quả thị trường.

---

## Issue 3: Human capital bị mô tả giảm tất yếu

**File:** `wiki/concepts/human-capital-portfolio-risk.md:19`; `wiki/sources/src_what-happens-money-plan-ai-changes-job.md:29`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Mô hình hai bình của nguồn gốc là phép đơn giản hóa. Giá trị hiện tại của thu nhập lao động tương lai có thể tăng khi dự kiến lương, kỹ năng hoặc xác suất có việc thay đổi; thời gian lao động còn lại giảm không đủ bảo đảm giá trị luôn giảm.
**Evidence:** “nó giảm dần khi thời gian làm việc còn lại ngắn hơn” và “Human capital giảm dần theo thời gian lao động”.
**Suggested fix:** Quy thuộc mô hình hai bình cho nguồn, nêu xu hướng dưới giả định thu nhập dự kiến và các yếu tố khác không đổi; tránh phát biểu là quy luật không có ngoại lệ.

---

## Issue 4: Ba liên kết concept cũ chưa có đích chính xác

**File:** `wiki/concepts/lifestyle-inflation.md:31-33`
**Severity:** WARNING
**Dimension:** Completeness
**Issue:** `[[saving-rate-vs-return]]`, `[[psychology-of-money]]` và `[[wealth-building]]` không có tệp concept hoặc source tương ứng theo tên chính xác; không tìm thấy raw có tên chứa các slug này. Đây là liên kết đã có trong concept cập nhật, không xác định là nợ mới của lượt biên soạn hôm nay. Chưa có đường tự giải quyết rõ ràng theo tên tệp; Format Validator có thể theo dõi cùng đích.
**Evidence:** Ba liên kết tại dòng 31–33; kiểm tra trực tiếp `wiki/concepts/<slug>.md` và `wiki/sources/src_<slug>.md` đều không thấy.
**Suggested fix:** Đối soát với danh sách liên kết gãy của Format Validator; sau khi duyệt, biên soạn đích nếu có nguồn phù hợp hoặc gỡ/chỉnh liên kết đến đích thực sự phù hợp. Không tự sửa trong lượt kiểm tra.

## Hành động

Đề nghị duyệt bốn cảnh báo trước khi sửa. Không thay đổi tệp source hoặc concept trong lượt này.
