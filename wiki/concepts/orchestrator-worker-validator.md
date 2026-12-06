---
type: concept
status: reviewed
main_tag: ai
sub_tags: [automation, tools]
topic: multi-agent-architecture
sources: ["[[src_luke-alvoeiro-multi-agent-architecture-factory]]", "[[src_stop-prompting-start-delegating]]"]
last_updated: 2026-12-06
---

# Orchestrator-Worker-Validator

## Definition

Multi-agent architecture pattern với 3 roles: Orchestrator (delegates), Worker (executes), Validator (reviews) — used trong Factory Missions system.

## Key ideas

- Orchestrator: Planning, delegation, coordination
- Worker: Task execution, tool calling
- Validator: Review, approval, quality control
- Clear separation of concerns
- Handoff protocols giữa agents
- Orchestrator có thể là điểm tiếp xúc bền vững với người dùng: nó nhận direction, quản lý workers và chỉ escalate khi cần human steering.
- Với workload tạo nhiều PR, orchestration phải gắn delegation với review preferences, automations và validation loops để human review không trở thành bottleneck.

## Related concepts

- [[factory-missions]]
- [[agent-handoff]]
- [[validation-contract]]
- [[factory-workstreams]]
- [[shared-agent-workspace]]

## Sources

- [[src_luke-alvoeiro-multi-agent-architecture-factory]]
- [[src_stop-prompting-start-delegating]]

## Notes
