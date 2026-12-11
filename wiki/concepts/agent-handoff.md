---
type: concept
status: reviewed
main_tag: ai
sub_tags: [automation, tools]
topic: multi-agent-architecture
sources: ["[[src_luke-alvoeiro-multi-agent-architecture-factory]]", "[[src_stop-prompting-start-delegating]]"]
last_updated: 2026-12-11
---

# Agent Handoff

## Definition

Process chuyển control từ agent này sang agent khác trong multi-agent system — critical cho workflow orchestration. Handoff nhằm chuyển state (memory, context, progress) giữa các agents; độ đầy đủ và chính xác phụ thuộc vào protocol, kiểm tra và xác nhận khi thực thi. Protocol definition xác định những gì được chuyển giao và cách thức thực hiện. Các handoff triggers bao gồm completion, escalation, và error conditions. Đây là pattern cơ bản được sử dụng rộng rãi trong Factory Missions cho complex workflows.

## Key ideas

- State transfer: memory, context, progress
- Protocol definition: what gets passed
- Handoff triggers: completion, escalation, error
- Synchronous vs asynchronous handoffs
- Used trong Factory Missions cho complex workflows
- Shared filesystem có thể làm handoff artifact bền vững: plans, notes, decisions và outputs vẫn sẵn cho agent hoặc human tiếp quản sau đó.
- Handoff tốt cần làm rõ mức autonomy, điều kiện escalate và bằng chứng validation, đặc biệt trong migration hoặc workflow chạy dài.

## Related concepts

- [[orchestrator-worker-validator]]
- [[factory-missions]]
- [[validation-contract]]
- [[shared-agent-workspace]]
- [[factory-workstreams]]

## Sources

- [[src_luke-alvoeiro-multi-agent-architecture-factory]]
- [[src_stop-prompting-start-delegating]]

## Notes
