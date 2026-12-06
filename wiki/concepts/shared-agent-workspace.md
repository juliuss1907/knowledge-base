---
type: concept
status: draft
main_tag: ai
sub_tags: [automation, tools, coding]
topic: shared-agent-workspace
sources: ["[[src_stop-prompting-start-delegating]]"]
last_updated: 2026-12-06
---

# Shared Agent Workspace

## Definition

Shared agent workspace là không gian dữ liệu chung, thường là filesystem hoặc thư mục dự án, nơi con người, orchestrator và worker agents cùng lưu plans, handoffs, decisions và artifacts. Nó biến context ngắn hạn của từng phiên agent thành trạng thái có thể kiểm tra và tiếp tục trong workflow dài hạn.

## Key ideas

- Workspace có thể chứa plans, notes, specs, outputs, images, learnings và handoff artifacts cho toàn bộ dự án.
- Nó giúp duy trì coherence khi nhiều agents làm việc lâu hoặc khi mục tiêu không thể biểu diễn bằng một metric đơn giản.
- Context có thể được cấu trúc cho human review, hoặc để agents tự tạo pattern giao tiếp phù hợp với phối hợp nội bộ.
- Reviewer preferences và các lỗi lặp lại của team có thể được lưu trong workspace để orchestration và code review dùng lại.
- Shared state cần đi cùng conventions và kiểm tra rõ ràng; chỉ có filesystem chung không tự động giải quyết ambiguity hay verification.

## Related concepts

- [[context-engineering]]
- [[agent-handoff]]
- [[factory-workstreams]]
- [[agentic-coding]]

## Sources

- [[src_stop-prompting-start-delegating]]

## Notes
