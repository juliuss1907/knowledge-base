---
type: concept
status: draft
main_tag: ai
sub_tags: [hack, system]
topic: agent-sandbox-runtimes
sources: "[[src_google-cloud-agent-sandbox-runtimes]]"
last_updated: 2026-12-11
---

# Prompt Injection

## Definition

Prompt injection là một dạng input không đáng tin cậy khiến agent hoặc model bị dẫn dắt khỏi mục tiêu và ràng buộc ban đầu. Rủi ro trở nên nghiêm trọng khi agent có quyền truy cập công cụ, dữ liệu nhạy cảm hoặc network egress.

## Key ideas

- Prompt injection không nhất thiết cần khai thác hypervisor hay lỗ hổng hệ điều hành để gây hại.
- Một agent có outbound access không giới hạn có thể bị dẫn tới exfiltrate dữ liệu hoặc gọi dịch vụ nội bộ.
- Sandbox isolation không thay thế cho kiểm soát quyền, egress allowlist và tách credentials khỏi môi trường thực thi.
- Dữ liệu, tool output và nội dung web cần được coi là input không đáng tin cậy.
- Phòng thủ hiệu quả là nhiều lớp: giới hạn quyền, kiểm soát mạng, gateway xác thực và kiểm tra hành động rủi ro.

## Related concepts

- [[agent-sandbox-runtimes]]
- [[network-egress-default-deny]]
- [[autonomous-agents]]

## Sources

- [[src_google-cloud-agent-sandbox-runtimes]]
