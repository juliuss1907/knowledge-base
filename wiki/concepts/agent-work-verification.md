---
type: concept
status: draft
main_tag: ai
sub_tags: [coding, tools, tutorial]
topic: agent-work-verification
sources:
  - "[[src_how-to-hand-claude-code-bigger-work]]"
last_updated: 2026-12-27
---

# Agent Work Verification

## Definition

Agent work verification là việc thiết kế cách kiểm tra để coding agent có thể thu thập bằng chứng về kết quả của công việc. Kiểm tra này bổ sung, không thay thế, việc con người đánh giá rủi ro và xem xét các quyết định quan trọng.

## Key ideas

- Cung cấp lệnh khởi động ứng dụng, môi trường và cách chạy test để agent kiểm tra hành vi thực tế.
- Chỉ rõ tiêu chí đo được và các ràng buộc, rồi yêu cầu báo cáo kết quả trước và sau.
- Một lượt kiểm tra độc lập có thể cố bác bỏ các kết luận thay vì lặp lại cùng giả định.
- Hook tự chạy test có thể phát hiện lỗi trước khi kết thúc, nhưng cần tránh vòng lặp khi ràng buộc xung đột.
- Yêu cầu liệt kê những gì chưa kiểm tra và ưu tiên review thay đổi khó đảo ngược; kiểm tra lại một phần bằng chứng độc lập.

## Related concepts

- [[claude-code-routines]]

## Sources

- [[src_how-to-hand-claude-code-bigger-work]]
