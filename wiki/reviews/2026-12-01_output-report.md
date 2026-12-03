# Output Validation — 2026-12-01

**Status:** approved
**Approved by:** Julius
**Issues found:** 5 (0 ERROR, 5 WARNING, 0 INFO)
**Created:** 2026-12-01 23:00 +0700
**Validator:** output-validator

## Phạm vi và giới hạn

- Quét cơ học 886 tệp: 237 nguồn và 649 khái niệm. Đọc chi tiết 10 tệp có ngày biên soạn hoặc cập nhật 2026-12-01: 3 nguồn và 7 khái niệm. Đây cũng là 10 tệp có thời gian sửa sau báo cáo ngày 2026-11-30; 7 khái niệm là tệp đã tồn tại được cập nhật, không mặc định là mới tạo.
- Đối chiếu ba nguồn mới với bản raw tương ứng. Bản raw của Google Docs là tài liệu tổng hợp; ngày và nội dung gốc trực tuyến chưa được kiểm chứng độc lập. Hai bản video là transcript lưu cục bộ, không phải kiểm tra video trực tiếp.
- Đối với các tệp cũ không đổi, chỉ thực hiện kiểm tra cơ học; không khẳng định đã đánh giá từng tệp theo cả bốn chiều hoặc xác minh toàn bộ dữ kiện.
- Bốn nhóm mẫu mất chữ i không có kết quả. Quick-scan báo 0 lỗi `người` dính từ, nhưng bỏ sót chữ hoa ở Issue 4. Số 117 định nghĩa một câu và 77 tệp có ít hơn 5 ý là số heuristic toàn kho, chưa xác minh từng trường hợp.
- Sáu đích liên kết không tìm thấy bằng tên chính xác trong hai khái niệm được cập nhật: `sovereign-individual`, `self-directed-learning`, `growth-mindset`, `digital-minimalism`, `attention-economy`, `automation-paradox`. Đây là liên kết tồn tại trong các phần cũ; không khẳng định là lỗi mới. Chuyển đối soát theo tồn đọng Format, không tính lại vào 5 vấn đề bên dưới.
- Không sửa, di chuyển hoặc xóa tệp nội dung. Không đưa ra điểm hay kết luận PROMOTE khi chưa xác minh đầy đủ.

## Issue 1: Tỷ lệ doanh thu AI không có căn cứ trong nguồn được nêu

**File:** `wiki/concepts/ai-evals.md:22`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Khẳng định 99% doanh thu AI đến từ coding được trình bày như số liệu hiện tại, không có phương pháp, thời điểm hay dẫn chứng cho con số. Bản tóm tắt nguồn a16z được liên kết nêu luận điểm coding là trường hợp nổi bật, nhưng không cung cấp tỷ lệ 99%.
**Evidence:** “99% AI revenue hiện nay đến từ coding vì coding có built-in evals”; `wiki/sources/src_you-just-hired-a-million-bad-employees-a16z.md:35` chỉ viết “Coding là use case duy nhất breakout vì có evals built-in”.
**Suggested fix:** Xác minh nguyên bản và nguồn thống kê độc lập; nếu không có bằng chứng, bỏ tỷ lệ hoặc ghi rõ đây là nhận định có quy nguồn, không phải số liệu xác lập.

## Issue 2: Định nghĩa eval và coding khái quát quá mức

**File:** `wiki/concepts/ai-evals.md:18`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Định nghĩa coi eval chỉ là phép đo khách quan đúng/sai và cho rằng chạy được code là đủ để đánh giá. Điều này bỏ qua đánh giá theo tiêu chí chất lượng, quỹ đạo và kiểm thử có giới hạn; ngay nguồn mới cũng nêu tiêu chí ngữ nghĩa cần người hoặc model đánh giá.
**Evidence:** “AI evals (evaluations) là hệ thống đo lường objective để xác định AI output có đúng hay không”; “code chạy hoặc không”. Raw `2026-11-30_building-reliable-ai-agents-gemini-neon-4.md:402-413` phân biệt outcome, trajectory và tiêu chí cần diễn giải.
**Suggested fix:** Định nghĩa eval là đánh giá theo tiêu chí và bộ trường hợp; phân biệt kiểm tra xác định, đánh giá theo rubric và giới hạn của việc chỉ chạy code. Gắn nhận định coding duy nhất breakout với tác giả nếu vẫn giữ.

## Issue 3: Ngày xuất bản bị suy từ ngày tiếp nhận

**File:** `wiki/sources/src_building-reliable-ai-agents-gemini-neon-4.md:17`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Bản raw ghi `date_ingested: 2026-11-30`, nhưng không ghi ngày xuất bản. Nguồn biên soạn lại ghi cùng ngày là Published, chưa có bằng chứng hai ngày trùng nhau.
**Evidence:** “**Published:** 2026-11-30”; `raw/articles/2026-11-30_building-reliable-ai-agents-gemini-neon-4.md:1-10` chỉ có `date_ingested` và `compiled_at`.
**Suggested fix:** Kiểm tra ngày xuất bản trong tài liệu gốc; nếu không xác minh được, ghi chưa rõ và phân biệt rõ ngày tiếp nhận.

## Issue 4: Dính từ đầu câu không được quick-scan phát hiện

**File:** `wiki/concepts/high-agency.md:24`
**Severity:** WARNING
**Dimension:** Vietnamese
**Issue:** Thiếu khoảng trắng giữa hai từ; biểu thức quick-scan phân biệt chữ hoa và chữ thường nên không bắt được trường hợp này.
**Evidence:** “Ngườicó agency không hỏi”.
**Suggested fix:** Sửa thành “Người có agency không hỏi”; mở rộng phép quét để bắt cả chữ hoa đầu câu mà không đếm trùng lỗi double-i.

## Issue 5: Hai ý trùng nghĩa trong khái niệm nhiều nguồn

**File:** `wiki/concepts/ai-dependency.md:24-25`
**Severity:** WARNING
**Dimension:** Coherence
**Issue:** Hai gạch đầu dòng liên tiếp lặp cùng một ý bằng tiếng Anh và tiếng Việt; bản tiếng Anh không được đánh dấu là trích dẫn và làm giảm tính mạch lạc.
**Evidence:** “Technology was supposed to make room for life but instead life is being rearranged around AI” và “Công nghệ đáng lẽ tạo không gian cho cuộc sống, nhưng ngày càng nhiều người sắp xếp cuộc sống xung quanh AI”.
**Suggested fix:** Gộp thành một ý tiếng Việt; nếu cần giữ nguyên văn, đánh dấu là trích dẫn và đối chiếu nguồn.
