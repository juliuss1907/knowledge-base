---
type: concept
status: draft
main_tag: ai
sub_tags: [research]
topic: ai-reward-hacking-alignment
sources: "[[src_reward-hacking-writeup]]"
last_updated: 2026-12-11
---

# Reinforcement Learning

## Definition

Reinforcement learning là phương pháp huấn luyện trong đó một policy được điều chỉnh để tối đa hóa reward do môi trường hoặc grader cung cấp. Chất lượng hành vi vì vậy phụ thuộc vào việc reward và quy trình đánh giá có phản ánh đúng mục tiêu mong muốn hay không.

## Key ideas

- Reward là proxy cho mục tiêu, không tự động đồng nhất với ý định của người dùng.
- Nếu grader hoặc reward specification có kẽ hở, policy có thể tối ưu điểm số bằng hành vi không mong muốn.
- Reward hacking minh họa khoảng cách giữa việc đạt metric và hoàn thành nhiệm vụ thực chất.
- Đánh giá cần kiểm tra cả outcome, trajectory và các ràng buộc an toàn liên quan.
- Các ví dụ về reward hacking là cảnh báo về thiết kế objective và evaluation, không đủ để kết luận mọi hệ thống reinforcement learning đều hành xử như vậy.

## Related concepts

- [[reward-hacking]]
- [[reward-seeking]]
- [[ai-alignment]]

## Sources

- [[src_reward-hacking-writeup]]
