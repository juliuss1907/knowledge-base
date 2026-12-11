# Output Validation — 2026-12-06

**Status:** applied
**Approved by:** Julius
**Applied:** 2026-12-11 — Kara; Connor đã đối chiếu 3 WARNING trên tệp hiện tại. Chưa chạy lại toàn bộ validator.
**Issues found:** 3 (0 ERROR, 3 WARNING, 0 INFO)
**Created:** 2026-12-06 23:00:48 +0700
**Validator:** output-validator
**Files checked:** 889 (238 sources + 651 concepts), quét cơ học; 6 tệp có ngày biên soạn hoặc cập nhật hôm nay được đọc chi tiết.

## Phạm vi và giới hạn

Sáu tệp được đọc chi tiết: `src_stop-prompting-start-delegating.md`, `agent-handoff.md`, `agentic-coding.md`, `factory-workstreams.md`, `orchestrator-worker-validator.md`, `shared-agent-workspace.md`. Chúng cũng là sáu tệp có thời gian sửa sau báo cáo 2026-12-05. Đã đối chiếu nội dung liên quan với bản chép video trong `raw/videos/2026-12-04_stop-prompting-start-delegating.md` và nguồn Fable trong wiki. Không kiểm chứng độc lập toàn bộ nội dung video hoặc mọi khẳng định trong 883 tệp còn lại; quét cơ học không thay thế đánh giá nội dung đầy đủ.

Bốn nhóm mẫu lỗi mất chữ `i` được quét bổ sung không phân biệt hoa thường: không có kết quả trong sources/concepts. Các liên kết wiki trong sáu tệp đều có đích source hoặc concept chính xác; liên kết `original` được kiểm tra riêng với raw. Frontmatter và mục Sources của ba concept đa nguồn trong lô khớp danh sách nguồn. Source mới có mục `## Key points`. Kết quả quét nhanh 117 định nghĩa một câu và 77 concept ít ý chính là chỉ báo toàn kho, không mặc nhiên coi tất cả là lỗi mới.

---

## Issue 1: Khái quát hóa nhận định về giới hạn model

**File:** `wiki/concepts/agentic-coding.md:15,19`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Định nghĩa phát biểu chung rằng chất lượng không bị giới hạn bởi model mà bởi con người. Dòng 19 lại giới hạn đây là nhận định trong khung Fable, không phải kết luận tổng quát. Hai mức khái quát không nhất quán; nguồn Fable cũng gắn phát biểu với model cụ thể.
**Evidence:** “chất lượng output không bị bottleneck bởi khả năng của model, mà bởi khả năng của con người” so với “claim thuộc framework Fable, không phải general claim”.
**Suggested fix:** Viết lại định nghĩa như một yếu tố có thể giới hạn chất lượng; nếu nhắc kết luận mạnh hơn thì quy thuộc Thariq và giới hạn vào Fable.

---

## Issue 2: Handoff được mô tả như bảo đảm chính xác

**File:** `wiki/concepts/agent-handoff.md:15`
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Định nghĩa khẳng định handoff bảo đảm truyền chính xác trạng thái. Việc chuyển giao tự nó không bảo đảm đầy đủ hoặc chính xác; điều đó phụ thuộc thiết kế, kiểm tra và thực thi.
**Evidence:** “Handoff đảm bảo state transfer (memory, context, progress) được truyền tải chính xác giữa các agents.”
**Suggested fix:** Đổi thành mục tiêu chuyển giao state; nêu protocol, kiểm tra và xác nhận là các biện pháp giảm rủi ro, không phải bảo đảm mặc định.

---

## Issue 3: Định nghĩa thiếu độ đầy đủ theo tiêu chí

**File:** `wiki/concepts/orchestrator-worker-validator.md:13-15`
**Severity:** WARNING
**Dimension:** Completeness
**Issue:** Định nghĩa chỉ có một câu; tiêu chí yêu cầu 2–3 câu. Câu hiện tại nêu vai trò nhưng chưa giải thích quan hệ hoặc giới hạn giữa thực thi và kiểm định.
**Evidence:** “Multi-agent architecture pattern với 3 roles: Orchestrator (delegates), Worker (executes), Validator (reviews) — used trong Factory Missions system.”
**Suggested fix:** Thêm câu giải thích cách orchestrator giao việc cho worker và kết quả được validator kiểm tra, dựa trên nguồn đã dẫn; không suy diễn rằng validator luôn độc lập hoặc luôn tự phê duyệt.

---

## Hành động

Đề nghị duyệt ba cảnh báo trước khi sửa. Không thay đổi tệp nguồn hoặc concept trong lượt này.
