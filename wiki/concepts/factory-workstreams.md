---
type: concept
status: draft
main_tag: ai
sub_tags: [tools, automation, coding]
topic: factory-workstreams
sources: ["[[src_stop-prompting-start-delegating]]"]
last_updated: 2026-12-06
---

# Factory Workstreams

## Definition

Factory Workstreams là sản phẩm điều phối coding agents cho các dự án phát triển dài hạn, trong đó người dùng trao đổi với một orchestrator thay vì điều khiển từng agent bằng prompt rời rạc. Orchestrator phân rã mục tiêu, giao việc, theo dõi tiến độ và tổng hợp kết quả thành các PR có thể review.

## Key ideas

- Workstream đặt direction và desired outcome lên trước các bước implementation cụ thể; orchestrator quyết định khi nào tạo task hoặc sub-agent.
- Người dùng chọn mức độ steering, từ chỉ làm việc với orchestrator đến tham gia trực tiếp vào từng agent khi cần.
- Các use case gồm xử lý bugs liên tục, quét và sửa vulnerability, migration, auto-research, code review và workflow tùy biến.
- Automation biến công việc lặp lại như security scan hoặc issue triage thành tác vụ định kỳ có thể tự surface hoặc tự xử lý theo policy.
- Một workstream có thể kết hợp máy local, BYOM và ephemeral cloud sandbox để vừa giữ dữ liệu đúng nơi vừa mở rộng compute.
- Output hướng tới là PR có evidence và review flow, không phải chỉ một câu trả lời trong chat.

## Related concepts

- [[orchestrator-worker-validator]]
- [[agent-handoff]]
- [[agentic-coding]]
- [[shared-agent-workspace]]

## Sources

- [[src_stop-prompting-start-delegating]]

## Notes
