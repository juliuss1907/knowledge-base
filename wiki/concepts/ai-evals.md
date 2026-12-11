---
type: concept
status: draft
main_tag: ai
sub_tags: [tools, system]
topic: ai-token-workforce
sources:
  - "[[src_you-just-hired-a-million-bad-employees-a16z]]"
  - "[[src_gemini-4-argon-explained-in-5min]]"
  - "[[src_building-reliable-ai-agents-gemini-neon-4]]"
last_updated: 2026-12-11
---

# AI Evals

## Definition

AI evals (evaluations) là hệ thống đánh giá output hoặc hành vi của AI theo tiêu chí và bộ trường hợp xác định. Evals có thể gồm kiểm tra quyết định được như test chạy hay không, rubric cần người hoặc model chấm, và đo lường quỹ đạo hành động; vì vậy một lần chạy code không đủ để kết luận toàn diện về chất lượng. Theo lập luận của a16z, coding là một use case nổi bật vì có nhiều evals tích hợp sẵn. Evals giúp biến một phần quy trình mơ hồ thành các tín hiệu có thể đo lường, nhưng không loại bỏ nhu cầu phán đoán về tiêu chí hay giới hạn của phép đo.

## Key ideas

- Theo a16z, coding là use case AI nổi bật vì có nhiều evals tích hợp sẵn; đây là nhận định của nguồn, không phải tỷ lệ doanh thu đã được xác lập
- Theo lập luận của a16z, evals có thể là cơ chế mở rộng AI sang các use case liên ngành.
- Theo a16z, proprietary eval suites có thể tạo lợi thế cạnh tranh khác nhau giữa các firms.
- Generic evals hoặc agents có thể không tạo ra lợi thế riêng cho mọi organization khi chúng dễ tiếp cận; mức độ khác biệt phụ thuộc bối cảnh triển khai.
- a16z dự báo eval suite có thể trở thành một trong các tài nguyên giá trị nhất của firm, không phải quy luật áp dụng cho mọi firm.
- Theo lập luận của a16z, một phần công việc quản trị là chuyển các quy trình định tính thành tiêu chí có thể đo lường; cách tiếp cận này không bao quát mọi nhiệm vụ quản trị.
- Trong bối cảnh a16z nêu, xây specific evals có thể quan trọng hơn chỉ dạy nhân viên prompting; mức độ ưu tiên phụ thuộc use case và quy trình hiện có.
- Theo a16z, evals là một hướng có thể giúp chạy nhiều token hiệu quả hơn khi có tiêu chí và vòng phản hồi phù hợp.
- **Public benchmark mất dần giá trị phân biệt:** toàn bộ 113 task và lời giải của Deep SWE được công khai từ tháng 5, nên lab có thể học chúng trong post-training và nhắm điểm số — benchmark công khai bị nhiễm rất nhanh
- **Chất lượng eval cũng suy giảm:** Epoch phát hiện 23 task lỗi trong bộ benchmark đó; số liệu do lab tự báo cáo cần "healthy skepticism"
- **Benchmark saturate nhanh hơn trước**, buộc refresh thường xuyên hơn → gánh nặng đánh giá tiến bộ thật chuyển sang người dùng
- **Hệ quả chiến lược:** khoảng cách giữa model đang đua benchmark và model thực sự được dùng phải đo bằng adoption (harness + model adoption), xem [[model-vs-harness-adoption]]
- Evals cho agent cần đo cả trajectory: tool có được chọn đúng, arguments và thứ tự gọi có đúng, side effect có bị lặp hay không, và hành vi có ổn định qua các lần chạy hay không.

## Related concepts

- [[100x-token]]
- [[ai-transformation]]
- [[benchmark-contamination]]
- [[model-vs-harness-adoption]]

## Sources

- [[src_you-just-hired-a-million-bad-employees-a16z]]
- [[src_gemini-4-argon-explained-in-5min]]
- [[src_building-reliable-ai-agents-gemini-neon-4]]

## Notes
