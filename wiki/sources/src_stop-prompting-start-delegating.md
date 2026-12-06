---
type: source
original: "[[2026-12-04_stop-prompting-start-delegating]]"
main_tag: ai
sub_tags: [tools, automation, coding]
topic: factory-workstreams
date_compiled: 2026-12-06
url: https://www.youtube.com/watch?v=OU0iA4Xo3Xw
author: Ross Cefalu & Dex Horthy
---

# Stop Prompting, Start Delegating — Ross Cefalu & Dex Horthy, Factory

## Metadata

- **Source type:** Video
- **Published:** 2026-12-04
- **Author:** Ross Cefalu & Dex Horthy
- **Source:** YouTube / AI Engineer
- **URL:** https://www.youtube.com/watch?v=OU0iA4Xo3Xw

## Summary

Ross Cefalu và Dex Horthy giới thiệu Factory Workstreams, một lớp điều phối biến các yêu cầu phát triển dài hạn từ chuỗi prompt rời rạc thành dự án được giao việc cho nhiều coding agents. Người dùng trao đổi chủ yếu với một orchestrator như engineering manager; agent này phân rã công việc, chọn nơi chạy, theo dõi workers và tạo PR để con người review hoặc can thiệp ở mức phù hợp. Workstreams dùng shared filesystem để lưu kế hoạch, handoff, quyết định và hiểu biết chung, nhằm duy trì coherence trong các tác vụ chạy dài. Diễn giả nhấn mạnh autonomy phải đi cùng goal, guardrails, validation loops và khả năng steering của con người, thay vì loại bỏ human oversight.

## Key points

- Workstream là giao diện chat với orchestrator, còn orchestrator chịu trách nhiệm phân rã và giao việc cho agents.
- Vai trò của developer chuyển sang đặt hướng đi, thiết lập scaffolding và quyết định mức độ tham gia thay vì quản lý từng prompt hay PR nhỏ.
- Các workflow tiêu biểu gồm development partner xử lý bugs, vulnerability discovery và remediation, migrations, automated research, code review và workflow tùy biến.
- Migration cần planning kỹ ở đầu và validation loops tự động để con người có thể đứng ngoài trong thời gian dài mà vẫn kiểm soát chất lượng.
- Với mục tiêu tối ưu rõ ràng, agent có thể chạy auto-research dài hạn; mục tiêu càng chủ quan càng cần cơ chế giữ coherence chặt hơn.
- Shared filesystem là không gian chung cho plans, notes, handoffs, specs, outputs và learnings giữa người, orchestrator và workers.
- Context trong shared folder có thể được để agent tự phối hợp hoặc được cấu trúc rõ hơn để con người review và steering.
- Orchestrator nên ưu tiên delegation, theo dõi trạng thái và xử lý interrupt/automation thay vì trực tiếp làm toàn bộ implementation.
- Hệ thống hỗ trợ kết hợp local, BYOM và cloud sandboxes để đặt từng tác vụ vào môi trường phù hợp.
- Quy mô tạo PR làm review trở thành bottleneck, vì vậy workflow cần mã hóa preference của reviewer và tự động hóa kiểm tra trước khi merge.

## Concepts referenced

- [[factory-workstreams]]
- [[shared-agent-workspace]]
- [[orchestrator-worker-validator]]
- [[agent-handoff]]
- [[agentic-coding]]

## Original excerpts

> "You really just want to give a direction and ultimately have the agent orchestrate that, handle delegating tasks."

> "The shared folder can be plans, notes, handoffs ... [for] a shared understanding about how you're trying to accomplish your task."
