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

## Đối soát bổ sung — 2026-12-11 12:00 +0700

- `.gitignore` có rule cho `DREAMS.md`, `memory/` và `HEARTBEAT.md`; riêng `DREAMS.md` và `wiki/HEARTBEAT.md` không có trong Git index khi kiểm tra. Ignore không xác định hoặc ngăn tiến trình tạo tệp trên đĩa.
- `wiki/reviews/.format-validation-current.txt` vẫn được Git theo dõi; tìm chuỗi tên tệp trong mã skill Format không có kết quả, chưa xác định được thành phần sử dụng.
- Git index còn 20 backup config, 5 tệp kanban và `.hermes/MEMORY.md`; hai marker migration được Git theo dõi. Không đọc hoặc công bố nội dung.
- Chưa xác định được tiến trình tạo các đối tượng; chưa áp dụng thay đổi ngoài `wiki/reviews/`. Quy tắc `AGENTS.md` §4.1 chỉ cho phép Hermes ghi trong `wiki/reviews/`, §4.4 yêu cầu escalations đối với thay đổi phá hủy; cần Julius xử lý hoặc ủy quyền đúng tác nhân và phê duyệt cụ thể thao tác có rủi ro.

## Thực hiện có phê duyệt — 2026-12-11

Julius duyệt thêm rule `.gitignore` và gỡ khỏi Git index đúng 20 bản sao `.hermes/config.yaml.bak.*` cùng 5 đường dẫn `.hermes/kanban.db*`. Kiểm tra sau thao tác: 0 đường dẫn trong hai nhóm còn tracked; trên đĩa còn 20 bản sao và 5 đường dẫn kanban. Các lệnh gỡ và thay đổi `.gitignore` đều đang staged tại thời điểm kiểm tra. `.hermes/MEMORY.md` vẫn tracked, không thay đổi. Chưa commit hoặc push; thay đổi Git có thể ảnh hưởng bản sao trên máy khác khi đồng bộ. Các vấn đề Hygiene khác chưa được sửa.

## Ưu tiên xử lý theo Julius

1. Xác định chủ sở hữu và vị trí an toàn của artifact runtime còn trong Git trước khi đề xuất thay đổi Git index; không công bố nội dung nhạy cảm.
2. Xác định cơ chế tạo `memory/`, `DREAMS.md` và symlink; không dừng hoặc sửa gateway khi chưa chứng minh được nguồn tạo và ảnh hưởng.
3. Chốt quy chuẩn cho archive, artifact Format và spot-check với Julius; không sửa spec vốn chỉ Julius được thay đổi.
4. Chỉ đề xuất di chuyển, xóa hoặc ngừng Git theo dõi sau khi có danh sách đường dẫn và tác động cụ thể. Cho đến lúc đó giữ toàn bộ dữ liệu.
