# Hygiene Inspection — 2026-12-08

**Status:** approved
**Approved by:** Julius
**Issues found:** 8 nhóm (4 ERROR, 4 WARNING, 0 INFO)  
**Created:** 2026-12-08 23:30:46 +0700  
**Validator:** hygiene-inspector  
**Paths checked:** 234949 tên tệp được bộ quét tham chiếu đi qua trước khi ghi; không phải số đường dẫn được kiểm tra đầy đủ.

## Phạm vi và giới hạn

Đối chiếu `wiki/meta/folder-structure.md` v1.2. Bộ quét đi qua cây, bỏ qua phân loại sâu nhà tác nhân; bộ quét tham chiếu không cắt `node_modules` và `.obsidian` khi đi qua. Số trên gồm nội bộ runtime, không đại diện phạm vi nội dung KB. Nó không đếm thư mục; bộ quét loại các đường dẫn `.git` theo điều kiện tại dòng 453–456 của `references/scan-script.py`.

Bộ quét báo **313 phát hiện chưa gộp: 4 ERROR, 309 WARNING**; đầu ra mặc định chỉ hiển thị 20. Chạy lại không giới hạn đầu ra cho thấy 293 WARNING con của `memory/`, 15 bản sao archive và một artifact Format. Tám nhóm bên dưới gồm các nhóm máy và hai kiểm tra bổ sung; không phải 313 vấn đề độc lập. Bộ quét không xác minh đầy đủ tệp bắt buộc, tag, quy tắc thư mục hay toàn bộ giới hạn slug; không khẳng định mọi tiêu chí đã được kiểm tra đầy đủ. Không đọc nội dung bộ nhớ hoặc nhật ký OpenClaw.

Các nhóm tiếp nối [báo cáo 2026-12-07](2026-12-07_hygiene-report.md) đang chờ duyệt: **CARRIED FORWARD**, chưa có bằng chứng Fix Agent đã xử lý. Không phát lại cảnh báo hệ thống cũ. Được duyệt để xử lý không đồng nghĩa đã sửa.

## Issue 1: Tệp root ngoài whitelist

**Path:** `DREAMS.md`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Tệp không thuộc whitelist §2.  
**Current:** Tệp tồn tại tại root.  
**Expected:** Chỉ các tệp root được liệt kê.  
**Suggested fix:** Giữ dữ liệu; xác định và xử lý tiến trình tạo trước khi quyết định vị trí.

## Issue 2: Thư mục bộ nhớ ngoài whitelist

**Path:** `memory/`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Thư mục root không thuộc §2; gộp phát hiện con theo nguyên nhân.  
**Current:** Bộ quét báo 293 WARNING về các đường dẫn con.  
**Expected:** Bộ nhớ tác nhân thuộc nhà tác nhân theo §3.  
**Suggested fix:** Giữ dữ liệu theo phê duyệt; xử lý tiến trình tạo trước, không xóa để làm sạch báo cáo.

## Issue 3: Marker di chuyển ngoài whitelist

**Path:** `openclaw-workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.e79d1c6c-d9cd-4f3c-b9eb-65b970017373`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Marker root không thuộc whitelist §2.  
**Current:** Marker root và `.openclaw/workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.fb077b94-2792-4ca2-b7d8-fc10c5575d51` còn trong Git index; marker trong nhà tác nhân không tự động là orphan theo §3.  
**Expected:** Không có marker ngoài whitelist root; quản lý Git theo phê duyệt.  
**Suggested fix:** Đánh giá rule wildcard trước khi gỡ khỏi index nếu được duyệt; không chỉ xóa bản trên đĩa.

## Issue 4: Symlink sai vị trí và đứt

**Path:** `wiki/HEARTBEAT.md`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Liên kết không thuộc whitelist wiki root §7.  
**Current:** Symlink tới `../../.openclaw/HEARTBEAT.md`, phân giải thành `/home/julius/.openclaw/HEARTBEAT.md`; đích không tồn tại, liên kết vẫn tồn tại.  
**Expected:** Không đặt HEARTBEAT tại wiki root.  
**Suggested fix:** Xác định và xử lý tiến trình tạo trước; Fix Agent xử lý liên kết sau phê duyệt.

## Issue 5: Bản sao archive chưa được quy định

**Path:** `wiki/reviews/archive/2026-09/`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] §7 không quy định rõ bản sao workflow trong archive.  
**Current:** Bộ quét báo 15 tên `*-backup-*.md`.  
**Expected:** Vị trí và loại bản sao được quy định rõ.  
**Suggested fix:** Quyết định cho phép hoặc chọn nơi lưu hợp lệ; không tự đổi tên hay xóa.

## Issue 6: Artifact runtime được Git theo dõi

**Path:** `.hermes/config.yaml.bak.*`, `.hermes/kanban.db*`, `.hermes/MEMORY.md`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** Git theo dõi dữ liệu runtime; không tự kết luận là orphan theo §3.  
**Current:** `git ls-files` trả 26 đường dẫn: 20 bản sao config, 5 đường dẫn kanban, 1 MEMORY.md.  
**Expected:** Xác định dữ liệu runtime nào được phép theo dõi; ignore không có tác dụng hồi tố.  
**Suggested fix:** Rà soát độ nhạy và lịch sử Git; nếu được duyệt, thêm rule phù hợp trước khi gỡ index. Không công bố nội dung.

## Issue 7: Giới hạn bộ quét và loại báo cáo

**Path:** `.hermes/skills/hygiene-inspector/references/scan-script.py`; `wiki/reviews/archive/2026-06/2026-06-15_spot-check-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] Bộ quét cho phép `spot-check-report`, nhưng §7 không liệt kê loại này.  
**Current:** Quy tắc bộ quét cho phép loại này; báo cáo trước ghi nhận một tệp trong archive. Chưa kiểm tra lại sự tồn tại của tệp trong lượt này.  
**Expected:** Ngoại lệ workflow được quy định rõ; phép kiểm tra khớp quy chuẩn.  
**Suggested fix:** Làm rõ loại báo cáo và hoàn thiện bộ quét. §6–7 vừa yêu cầu `raw/raw.md`, `wiki/wiki.md` vừa cấm tệp tại root tương ứng; không coi hai chỉ mục bắt buộc là orphan.

## Issue 8: Tệp kết quả ngoài whitelist reviews

**Path:** `wiki/reviews/.format-validation-current.txt`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** [SPEC CONFLICT] Tệp kết quả mang tên công việc Format ở reviews nhưng §7 không liệt kê loại `.txt` này.  
**Current:** Tệp tồn tại; chưa xác minh tiến trình đang dùng trong lượt này.  
**Expected:** Artifact công việc có vị trí và quy tắc lưu rõ ràng.  
**Suggested fix:** Xác định thành phần sử dụng; làm rõ hoặc thay đổi vị trí lưu và rule Git sau khi được duyệt. Không xóa trong lượt kiểm tra.

## Hành động

Chờ Julius duyệt. Giữ dữ liệu và xử lý tiến trình tạo trước. Không sửa cấu trúc, di chuyển hoặc xóa dữ liệu trong lượt này. Xem `wiki/reviews/_action-required.md`.
