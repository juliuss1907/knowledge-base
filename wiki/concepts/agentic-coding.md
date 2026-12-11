---
type: concept
status: draft
main_tag: ai
sub_tags: [coding, tools]
topic: fable-finding-unknowns
sources: ["[[src_field-guide-to-fable-finding-unknowns]]", "[[src_ai-engineering-skills-map]]", "[[src_unreasonable-effectiveness-of-html]]", "[[src_pstack-cursor-engineer-ships-code-with-ai]]", "[[src_all-code-is-slop-except-mine]]", "[[src_true-cost-of-ai-coding]]", "[[src_stop-prompting-start-delegating]]"]
last_updated: 2026-12-11
---

# Agentic Coding

## Definition

Agentic Coding là kỹ năng lập trình với AI agent — không chỉ đơn thuần là "vibe coding" bằng ngôn ngữ tự nhiên, mà là khả năng giảm thiểu và quản lý unknowns (những điều chưa biết) trong quá trình tương tác với AI coding agent. Chất lượng output có thể bị giới hạn bởi cả khả năng của model lẫn khả năng của con người làm rõ những điều chưa biết về codebase, constraints và hành vi của model; trong framework Fable, Thariq nhấn mạnh vế thứ hai.

## Key ideas

- Bottleneck chính trong agentic coding không phải là model — theo Thariq, Fable là model đầu tiên mà chất lượng work bị giới hạn bởi khả năng của người dùng trong việc làm rõ unknowns của chính họ (claim thuộc framework Fable, không phải general claim)
- Rumsfeld framework áp dụng vào coding: Known Knowns (có trong prompt), Known Unknowns (biết mình chưa rõ gì), Unknown Knowns (điều hiển nhiên không viết ra nhưng sẽ nhận ra khi thấy), Unknown Unknowns (điều chưa từng cân nhắc)
- Các coder agentic giỏi nhất có rất ít unknowns — họ đồng bộ sâu với cả codebase và model behaviors
- **Blindspot Pass** là kỹ thuật pre-implementation: yêu cầu Claude tìm unknown unknowns trước khi bắt đầu code
- **Interviews:** Yêu cầu Claude phỏng vấn bạn từng câu một về ambiguities, ưu tiên những câu mà câu trả lời sẽ thay đổi kiến trúc
- **References qua source code:** Reference tốt nhất là chính source code — chỉ model vào folder/library và yêu cầu reimplement pattern tương tự
- **Implementation Notes:** Giữ file tạm tracking tất cả decisions, edge cases, và deviations trong quá trình implementation — chọn conservative option khi gặp edge case
- **Post-implementation quizzes:** Sau session dài, yêu cầu Claude quiz bạn về tất cả changes trước khi merge
- **Steering agent là kỹ năng cốt lõi (Andrew Ng):** biết khi nào can thiệp khi nào buông, quản lý context của agent, cân bằng planning vs execution, cung cấp verifiers/evals để agent tự close loop, orchestrate multi-agent; developer thiếu software fundamentals sẽ không biết cung cấp đúng context → agent ra poor tradeoffs
- **Spec-first shift:** khi agent giỏi deliver theo spec, giá trị engineer dịch chuyển sang shaping the build — quyết định cái gì nằm trong spec bằng product sense và business context
- **Spec chuyển từ bản edit tay sang reference file:** khi người dùng ngày càng ít tự sửa spec mà nhờ agent sửa, spec hạn chế ở vai trò reference — bù lại, spec phải dễ đọc và dễ chia sẻ hơn, dẫn tới dùng HTML artifact thay Markdown, xem [[html-as-agent-output-format]]
- **Exploration thay cho jumping to plan:** nhiều hướng khác nhau được sinh ra và so sánh cạnh nhau trước khi chốt hướng, thay vì plan một phương án ngay — xem [[multi-file-artifact-workflow]]
- Workflow chuyên biệt như Pstack kết hợp tìm hiểu codebase, thiết kế đa model, TDD, verification và giao PR để giảm việc agent phải tự suy đoán quy trình.
- Khi tăng tự động hóa, chất lượng phụ thuộc vào guardrails có thể thực thi và verification artifacts hơn là chỉ tăng số lượng agent hoặc PR.
- Tăng parallelism không mặc định tăng hiệu quả: nhiều agent cùng lúc có thể làm tăng context switching, decision fatigue và kéo người dùng vào vòng kiểm tra liên tục; cần giới hạn luồng theo khả năng review thực tế.
- Với dự án dài hạn, developer có thể giao direction cho orchestrator thay vì viết prompt cho từng bước; đổi lại phải đặt goal, guardrails, mức autonomy và điểm human steering rõ ràng.
- Shared workspace cho plans, handoffs và learnings giúp nhiều agent giữ context chung, nhưng không thay thế validation loops hoặc trách nhiệm review của con người.

## Related concepts

- [[vibe-coding]]
- [[map-is-not-territory]]
- [[ai-coach-prompting]]
- [[ai-engineering-skills]]
- [[html-as-agent-output-format]]
- [[multi-file-artifact-workflow]]
- [[pstack-agent-workflow]]
- [[deterministic-agent-guardrails]]
- [[factory-workstreams]]
- [[shared-agent-workspace]]

## Sources

- [[src_field-guide-to-fable-finding-unknowns]]
- [[src_ai-engineering-skills-map]] — Andrew Ng 2026-08-14: using coding agents là 1/4 kỹ năng AI engineering cốt lõi
- [[src_unreasonable-effectiveness-of-html]] — Thariq Shihipar, Anthropic (2026-05-20)
- [[src_pstack-cursor-engineer-ships-code-with-ai]]
- [[src_all-code-is-slop-except-mine]]
- [[src_true-cost-of-ai-coding]]
- [[src_stop-prompting-start-delegating]]

## Notes
