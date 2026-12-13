# Hygiene Inspection — 2026-12-13

**Status:** pending  
**Issues found:** 9 nhóm (4 ERROR, 5 WARNING, 0 INFO)  
**Created:** 2026-12-13 23:31:08 +0700  
**Validator:** hygiene-inspector  
**Paths checked:** 234985 tên tệp ở lượt quét đầu, trước khi ghi báo cáo; không phải số đường dẫn được kiểm tra đầy đủ.

## Phạm vi và giới hạn

Đối chiếu `wiki/meta/folder-structure.md` v1.2. Bộ quét tham chiếu duyệt từ root hai lượt, không cắt `node_modules/` hoặc `.obsidian/` khi đi qua; miễn phân loại sâu bên trong nhà tác nhân. Số trên bao gồm nội bộ runtime, không đếm thư mục và không biểu thị quy mô nội dung KB. Bộ quét có giới hạn bao phủ quy tắc thư mục, slug và chỉ xuất 20 phát hiện theo mặc định; không thể kết luận mọi đường dẫn đều tuân thủ.

Bộ quét ghi **315 phát hiện chưa gộp: 4 ERROR, 311 WARNING**. Chạy lại với giới hạn xuất bỏ trong bộ nhớ cho thấy 293 WARNING thuộc `memory/`, 15 bản sao archive, hai báo cáo kiểm tra lại và một tệp kết quả Format. Chín nhóm dưới đây gộp theo nguyên nhân và bổ sung kiểm tra Git; số nhóm không phải số phát hiện máy. Không đọc nội dung bộ nhớ hoặc nhật ký OpenClaw.

Các nhóm tiếp nối [báo cáo 2026-12-12](2026-12-12_hygiene-report.md) đang chờ duyệt. Không thấy nhóm mới trong các phép kiểm tra đã thực hiện. Các vấn đề hệ thống được chuyển tiếp, không phát cảnh báo mới; đã duyệt không đồng nghĩa đã sửa.

## Issue 1: Tệp root ngoài whitelist

**Path:** `DREAMS.md`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Tệp root không thuộc whitelist §2.  
**Current:** Tệp tồn tại tại root.  
**Expected:** Chỉ các tệp root được liệt kê.  
**Suggested fix:** Giữ dữ liệu; xác định và xử lý tiến trình tạo trước khi quyết định vị trí.

## Issue 2: Bộ nhớ ngoài whitelist

**Path:** `memory/`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Thư mục root không thuộc §2.  
**Current:** Bộ quét phát 293 WARNING cho các đường dẫn con.  
**Expected:** Bộ nhớ tác nhân thuộc nhà tác nhân theo §3.  
**Suggested fix:** Giữ dữ liệu theo phê duyệt; xử lý tiến trình tạo trước, không xóa để làm sạch báo cáo.

## Issue 3: Marker di chuyển ngoài whitelist

**Path:** `openclaw-workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.e79d1c6c-d9cd-4f3c-b9eb-65b970017373`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Marker root không thuộc whitelist §2.  
**Current:** Marker root và `.openclaw/workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.fb077b94-2792-4ca2-b7d8-fc10c5575d51` đều còn trong Git index. Marker bên trong nhà tác nhân không tự động là orphan theo §3.  
**Expected:** Không có marker ngoài whitelist root; quản lý Git theo phê duyệt.  
**Suggested fix:** Đánh giá rule wildcard trước khi gỡ khỏi index nếu được duyệt; không chỉ xóa bản trên đĩa.

## Issue 4: Symlink sai vị trí và đứt

**Path:** `wiki/HEARTBEAT.md`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Liên kết không thuộc whitelist wiki root §7.  
**Current:** Symlink tới `../../.openclaw/HEARTBEAT.md`, phân giải thành `/home/julius/.openclaw/HEARTBEAT.md`; đích không tồn tại.  
**Expected:** Không đặt HEARTBEAT tại wiki root.  
**Suggested fix:** Xác định và xử lý tiến trình tạo trước; Fix Agent xử lý liên kết sau phê duyệt.

## Issue 5: Bản sao archive chưa được quy định

**Path:** `wiki/reviews/archive/2026-09/`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] §7 không quy định rõ bản sao workflow trong archive.  
**Current:** 15 tên khớp `*-backup-*.md`.  
**Expected:** Vị trí và loại bản sao được quy định rõ.  
**Suggested fix:** Quyết định cho phép hoặc chọn nơi lưu hợp lệ; không tự đổi tên hay xóa.

## Issue 6: Artifact runtime được Git theo dõi

**Path:** `.hermes/MEMORY.md`; `.hermes/config.yaml.bak.*`; `.hermes/kanban.db*`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** Dữ liệu runtime còn trong Git index; không tự kết luận là orphan theo §3.  
**Current:** Một tệp khớp ba mẫu được theo dõi: `.hermes/MEMORY.md`; không thấy config backup hoặc kanban trong index.  
**Expected:** Xác định dữ liệu runtime nào được phép theo dõi; ignore không có tác dụng hồi tố.  
**Suggested fix:** Rà soát độ nhạy và lịch sử Git; nếu được duyệt, thêm rule phù hợp trước khi gỡ index. Không công bố nội dung.

## Issue 7: Loại báo cáo chưa được quy định

**Path:** `.hermes/skills/hygiene-inspector/references/scan-script.py`; `wiki/reviews/archive/2026-06/2026-06-15_spot-check-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] Bộ quét cho phép `spot-check-report`, nhưng §7 không liệt kê loại này.  
**Current:** Quy tắc bộ quét cho phép loại này; báo cáo trước ghi nhận tệp archive. Chưa kiểm tra lại sự tồn tại của tệp này trong lượt hiện tại.  
**Expected:** Ngoại lệ workflow được quy định rõ; phép kiểm tra khớp quy chuẩn.  
**Suggested fix:** Làm rõ loại báo cáo và hoàn thiện bộ quét. §6–7 vừa yêu cầu `raw/raw.md`, `wiki/wiki.md` vừa cấm tệp tại root tương ứng; không coi hai chỉ mục bắt buộc là orphan.

## Issue 8: Tệp kết quả ngoài whitelist reviews

**Path:** `wiki/reviews/.format-validation-current.txt`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** [SPEC CONFLICT] Tệp kết quả Format ở reviews nhưng §7 không liệt kê loại `.txt` này.  
**Current:** Bộ quét phát hiện tệp; chưa xác minh tiến trình đang sử dụng.  
**Expected:** Artifact công việc có vị trí và quy tắc lưu rõ ràng.  
**Suggested fix:** Xác định thành phần sử dụng; làm rõ hoặc thay đổi vị trí lưu và rule Git sau khi được duyệt.

## Issue 9: Báo cáo kiểm tra lại chưa có trong whitelist

**Path:** `wiki/reviews/2026-12-11_format-recheck-report.md`; `wiki/reviews/2026-12-11_hygiene-recheck-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] Hai báo cáo kiểm tra lại thuộc workflow nhưng loại `*-recheck-report.md` không được §7 liệt kê.  
**Current:** Cả hai được bộ quét phát hiện; bảng hành động ghi đã duyệt.  
**Expected:** Loại báo cáo đang sử dụng được quy định rõ.  
**Suggested fix:** Quyết định bổ sung ngoại lệ vào quy chuẩn hoặc vị trí lưu hợp lệ; không tự đổi tên hoặc xóa.

## Hành động

Chờ Julius duyệt. Giữ dữ liệu và xử lý tiến trình tạo trước. Không sửa cấu trúc, di chuyển hoặc xóa dữ liệu trong lượt này. Xem `wiki/reviews/_action-required.md`.
