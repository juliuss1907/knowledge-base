---
type: concept
status: draft
main_tag: tech
sub_tags: [tools, coding, tutorial]
topic: ai-pixel-art-games
sources: ["[[src_how-to-make-real-pixel-art-games-with-ai]]"]
last_updated: 2026-12-12
---

# Làm Sạch Pixel Art Do AI Tạo

## Definition

Làm sạch pixel art do AI tạo là quy trình chuyển một ảnh chỉ mang vẻ ngoài pixel art thành asset thực sự tuân thủ grid và palette của game. Quy trình này xử lý các lỗi thường gặp của image model như ô pixel không đều, màu gần trùng lặp, cạnh mềm và alpha bán trong suốt.

## Key ideas

- Đo kích thước pixel tự nhiên và offset của grid từ khoảng cách giữa các cạnh trong ảnh thay vì ép ảnh vào một grid tùy ý.
- Gán một màu đại diện cho từng cell bằng màu xuất hiện nhiều nhất, không lấy trung bình vì trung bình sinh ra màu ngoài palette.
- Giảm màu về palette chung của game và ép alpha thành hoàn toàn trong suốt hoặc hoàn toàn đục để giữ biên sắc nét.
- Chọn canvas và kích thước sprite phù hợp mật độ chi tiết của ảnh gốc; nén một nhân vật chi tiết thành sprite quá nhỏ làm mất khả năng nhận diện.
- Dùng cùng style sentence, asset tham chiếu, hướng sáng và pipeline cleanup cho cả bộ asset để tránh mỗi ảnh có một phong cách riêng.
- Kiểm tra asset ở kích thước trong game, ở vùng crop 1×/zoom và bằng các phép đo số màu, kích thước pixel và contrast.

## Related concepts

- [[pixel-art-production-constraints]]
- [[vibe-coding]]

## Sources

- [[src_how-to-make-real-pixel-art-games-with-ai]]

