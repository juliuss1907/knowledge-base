---
type: concept
status: draft
main_tag: economic
sub_tags: [research, tools]
topic: agent-backtesting
sources: "[[src_introducing-backsearch-gr-inc]]"
last_updated: 2026-12-11
---

# Quantitative Finance

## Definition

Quantitative finance là cách phân tích hoặc ra quyết định tài chính bằng dữ liệu, mô hình và quy tắc có thể kiểm thử. Trong backtesting, một chiến lược được chạy trên dữ liệu lịch sử có giới hạn thời gian để đánh giá cách nó có thể hoạt động trong các điều kiện đã qua.

## Key ideas

- Backtesting chỉ có ý nghĩa khi dữ liệu đầu vào phản ánh đúng thông tin có sẵn tại thời điểm quyết định.
- Data leakage hoặc hindsight có thể làm kết quả đánh giá lạc quan giả tạo.
- Price series có thể cắt tại một thời điểm; với agent dùng web, cần kiểm soát cả trạng thái của corpus và thời điểm crawl.
- Kết quả backtest là bằng chứng về một thiết kế, dữ liệu và giả định cụ thể, không bảo đảm hiệu quả trong tương lai.
- Corpus đóng băng và tham số thời gian rõ ràng giúp thí nghiệm có thể tái lập.

## Related concepts

- [[agent-backtesting]]
- [[frozen-corpus-search]]
- [[point-in-time-data]]

## Sources

- [[src_introducing-backsearch-gr-inc]]
