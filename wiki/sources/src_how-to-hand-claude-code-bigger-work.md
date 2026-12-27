---
type: source
original: "[[2026-12-26_how-to-hand-claude-code-bigger-work]]"
main_tag: ai
sub_tags: [coding, tools, tutorial]
topic: agent-work-verification
date_compiled: 2026-12-27
url: https://x.com/addyosmani/status/2136723307953262903
---

# How to hand Claude Code bigger work

## Metadata

- Tác giả: Addy Osmani (@addyosmani)
- Xuất bản: 2026-12-26; nền tảng: X
- URL: https://x.com/addyosmani/status/2136723307953262903

## Summary

Addy Osmani trình bày 12 cách giao việc lớn hơn cho Claude Code mà vẫn duy trì khả năng kiểm soát. Trọng tâm là cung cấp môi trường, bằng chứng và phương thức để agent tự kiểm tra kết quả thay vì chỉ đưa ra câu trả lời. Bài cũng bàn về đặt mục tiêu đo được, phỏng vấn yêu cầu, phản biện độc lập, hooks và lựa chọn cloud hoặc lịch tự động. Các tính năng và giới hạn cụ thể là mô tả của tác giả tại thời điểm đăng và có thể thay đổi.

## Key points

- Ghi lại cách khởi động ứng dụng và xác minh thực tế; test pass không tự chứng minh ứng dụng chạy đúng.
- Giao mục tiêu tham vọng kèm dữ liệu, quyền truy cập cần thiết và tiêu chí thành công đo được; để agent chọn bước thực hiện trong giới hạn đã định.
- Trước công việc lớn, yêu cầu agent kiểm tra code và hỏi các quyết định còn thiếu; ghi lại những thay đổi so với thỏa thuận.
- Dùng một agent độc lập tìm cách bác bỏ kết luận quan trọng và giữ lại bằng chứng kiểm tra; cần cân nhắc chi phí.
- Stop hook có thể chạy test trước khi kết thúc nhưng có nguy cơ lặp nếu test hoặc ràng buộc xung đột.
- Biến lỗi lặp thành quy tắc ngắn hoặc bổ sung nguồn dữ liệu còn thiếu; review hướng dẫn trước khi đưa vào repo.
- Cấu hình ranh giới auto mode và permissions; cloud session có môi trường và quy tắc áp dụng khác máy local.
- Cloud sessions và tác vụ định kỳ hỗ trợ việc dài hoặc lặp lại, nhưng vẫn cần người review PR và giới hạn connectors.
- Trước khi dùng /ship, kiểm tra thay đổi và secrets; tự xem xét các thay đổi khó đảo ngược, việc chưa kiểm tra và quyết định của agent.

## Concepts referenced

- [[agent-work-verification]]
- [[claude-code-routines]]
