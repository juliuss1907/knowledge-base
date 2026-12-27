# Output Validation — 2026-12-19

**Status:** pending
**Issues found:** 3 (0 ERROR, 2 WARNING, 1 INFO)
**Created:** 2026-12-19 23:02 +0700
**Validator:** output-validator
**Files checked:** Quét cơ học 905 tệp (243 nguồn, 662 khái niệm); đọc chi tiết 3 tệp mới hoặc cập nhật (2 nguồn, 1 khái niệm) kể từ báo cáo 2026-12-18.

## Phạm vi và giới hạn

Đối chiếu hai bản tóm tắt mới với bản lưu tương ứng trong `raw/posts/`; kiểm tra nội dung khái niệm cập nhật và các đích liên kết theo tên tệp chính xác. Khái niệm mang `status: draft` nhưng nằm trong `wiki/concepts/`, nên vẫn được xem xét theo phạm vi yêu cầu; không xem xét thư mục `wiki/drafts/`. Không xác minh độc lập toàn bộ các tuyên bố của bài gốc hoặc từng tệp cũ. Các phát hiện dưới đây đã tồn tại trước lần cập nhật hôm nay; chúng được phát hiện khi kiểm tra lại khái niệm cập nhật, không quy cho nội dung mới được thêm.

Quét nhanh không phát hiện tệp cụt theo tiêu chí công cụ, mục Key ideas/Sources rỗng, hoặc các mẫu lỗi người đã cài đặt. Bốn nhóm mẫu mất chữ i kiểm tra bổ sung không có kết quả. Các tín hiệu 116 định nghĩa một dấu kết câu và 77 khái niệm ít ý là phép đếm cơ học tồn đọng, không được xác nhận từng trường hợp.

## Issue 1: Điều kiện tái lập bị khẳng định quá mức

**File:** wiki/concepts/code2video-render-loop.md:18,23
**Severity:** WARNING
**Dimension:** Factual
**Issue:** Không dùng timer hoặc dùng seed chưa đủ để bảo đảm mọi lần render giống hệt nhau; còn phụ thuộc tài nguyên, phiên bản, môi trường thực thi và các nguồn bất định khác. Câu nói lỗi ngẫu nhiên khiến không thể sửa từng giây cũng khái quát quá mức.
**Evidence:** “Vì không phụ thuộc timer, render giống hệt nhau mọi lần chạy” và “nếu không thì mỗi lần render cho kết quả khác nhau và không sửa được từng giây”.
**Suggested fix:** Nêu tính tái lập có điều kiện: thời gian, nguồn ngẫu nhiên, đầu vào và môi trường phải được kiểm soát; phân biệt lỗi thiếu ổn định với khả năng render đoạn cục bộ.

## Issue 2: Một phương án triển khai bị trình bày như định nghĩa chung

**File:** wiki/concepts/code2video-render-loop.md:18,24
**Severity:** WARNING
**Dimension:** Coherence
**Issue:** Định nghĩa biến `seek(t)`, headless browser và MP4 thành thành phần bắt buộc, trong khi nguồn mới `raw/posts/2026-12-14_gpt-6-3-astra-builds-worlds-games-3d-films.md:373–393` mô tả renderer offline Python/OpenGL và timeline theo thời gian tuyệt đối, không yêu cầu browser. Nguồn được thêm vào khái niệm làm giới hạn định nghĩa hiện tại rõ hơn.
**Evidence:** “Model viết một hàm thuần `seek(t)` ... headless browser gọi hàm đó ... ffmpeg ghép lại thành MP4” và “Cơ chế render chuẩn”.
**Suggested fix:** Định nghĩa nguyên tắc chung là dựng video từ chương trình và vòng phản hồi; ghi browser/`seek(t)`/ffmpeg là một triển khai ví dụ, không phải yêu cầu phổ quát.

## Issue 3: Lỗi chính tả trong khái niệm

**File:** wiki/concepts/code2video-render-loop.md:24
**Severity:** INFO
**Dimension:** Vietnamese
**Issue:** Viết sai từ “đầu”.
**Evidence:** “đẩu vào ffmpeg qua pipe”.
**Suggested fix:** Sửa thành “đầu vào ffmpeg qua pipe” và rà lại câu cho tự nhiên.

## Hành động

Chờ Julius duyệt trước khi Fix Agent sửa. Lượt kiểm tra chỉ ghi báo cáo; không sửa, di chuyển hoặc xóa nội dung wiki.
