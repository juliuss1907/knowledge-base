# Hygiene — Kiểm tra lại 2026-12-11

**Status:** approved
**Approved by:** Julius
**Approved:** 2026-12-11 — chuyển Kara xử lý trong write zone; giữ dữ liệu, xác định tiến trình tạo trước; không tự di chuyển hay xóa.
**Created:** 2026-12-11 11:48 +0700
**Validator:** Connor — kiểm tra lại theo yêu cầu

## Kết quả

`scan-script.py` trả 313 phát hiện chưa gộp: 4 ERROR, 309 WARNING; chỉ in 20 phát hiện đầu. Kết quả khớp tổng và phân bố lần 10-12, không chứng minh từng phát hiện giống nhau. Bộ quét duyệt 234.960 tên tệp gồm runtime; không phải số đường dẫn đã được kiểm tra đầy đủ.

Bốn ERROR bộ quét vẫn ghi nhận: `DREAMS.md`, `memory/`, một marker di chuyển ở root, `wiki/HEARTBEAT.md`. Kiểm tra trên đĩa: các đối tượng còn; `wiki/HEARTBEAT.md` là symlink đứt tới `../../.openclaw/HEARTBEAT.md`. `memory/` có 293 tệp theo tên, không đọc nội dung.

Kiểm tra bổ sung: 15 bản sao `*-backup-*.md` trong archive 2026-09; 26 đường dẫn runtime trong Git index theo các mẫu được báo cáo; `.format-validation-current.txt` còn và được Git theo dõi; `2026-06-15_spot-check-report.md` còn trong archive. Đây là bằng chứng cho bốn nhóm WARNING trong báo cáo 10-12, không phải phân loại đầy đủ của 309 WARNING bộ quét.

## Hành động và giới hạn

Giữ nguyên dữ liệu; xác định tiến trình tạo trước khi xử lý các đường dẫn. Cần quyết định quy ước archive/artifact và xử lý sai lệch quy chuẩn trước khi di chuyển hoặc xóa. Bộ quét chưa kiểm tra đầy đủ tệp bắt buộc, tag, thư mục và độ dài slug. Không đọc nội dung bộ nhớ OpenClaw, không di chuyển hay xóa tệp.
