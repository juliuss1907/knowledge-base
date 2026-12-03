# Hygiene Inspection — 2026-12-02

**Status:** approved
**Approved by:** Julius
**Issues found:** 8 nhóm (4 ERROR, 4 WARNING, 0 INFO)  
**Created:** 2026-12-02 23:30 +0700  
**Validator:** hygiene-inspector  
**Paths checked:** Bộ quét tham chiếu đếm 234918 tên tệp trước khi ghi, không phải số đường dẫn được kiểm tra đầy đủ.

## Phạm vi và phương pháp

Đối chiếu `wiki/meta/folder-structure.md` v1.2. Bộ quét tham chiếu đi qua nội bộ nhà tác nhân nhưng miễn phân loại sâu, không cắt `node_modules`, chỉ trả 20 kết quả đầu. Tổng chưa gộp: **313 phát hiện máy: 4 ERROR, 309 WARNING**; không phải 313 nhóm. Các cảnh báo tệp con trong `memory/` được gộp theo nguyên nhân, không liệt kê 293 lần.

Quét độc lập không theo symlink thư mục, cắt `.git`, `.obsidian`, `node_modules` ở mọi độ sâu: `raw/` 245, `wiki/` 1610, `context/` 2, `scripts/` 5, `memory/` 293 tên tệp trước ghi. Không ghi nhận lỗi quyền. Kiểm tra slug trong `wiki/concepts`, `sources`, `tag`, `topic`, `drafts` không phát hiện tên sai; chưa kiểm tra độc lập toàn bộ tên thư mục trong các vùng. Lượt này chưa kiểm tra lại toàn bộ tệp bắt buộc và mọi tên thư mục; không khẳng định chúng đều tuân thủ. Các phép kiểm tra bổ sung không chứng minh toàn bộ quy tắc đều đã được kiểm chứng; bộ quét tham chiếu có giới hạn nêu ở Issue 7.

**CARRIED FORWARD from 2026-12-01:** Tám nhóm sau đã có trong [báo cáo đang chờ](2026-12-01_hygiene-report.md). Không có bằng chứng các mục đã được Fix Agent xử lý; duyệt không đồng nghĩa đã sửa. Không đọc nội dung bộ nhớ hoặc nhật ký OpenClaw. Không phát lại cảnh báo hệ thống cũ.

## Issue 1: Tệp root ngoài whitelist

**Path:** `DREAMS.md`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Tệp không được §2 cho phép.  
**Current:** Tệp ở root.  
**Expected:** Chỉ các tệp root được liệt kê.  
**Suggested fix:** Giữ dữ liệu; xác định và xử lý tiến trình tạo trước khi quyết định vị trí.

## Issue 2: Thư mục bộ nhớ ngoài whitelist

**Path:** `memory/`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Thư mục root không thuộc §2.  
**Current:** 293 tên tệp con theo phép đếm độc lập.  
**Expected:** Bộ nhớ tác nhân thuộc nhà tác nhân theo §3.  
**Suggested fix:** Giữ dữ liệu theo phê duyệt; xử lý tiến trình tạo trước, không xóa để làm sạch báo cáo.

## Issue 3: Marker di chuyển ngoài whitelist

**Path:** `openclaw-workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.e79d1c6c-d9cd-4f3c-b9eb-65b970017373`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Marker root không thuộc whitelist §2.  
**Current:** Quét tên toàn cây có loại trừ tìm thấy hai marker; marker root và `.openclaw/workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.fb077b94-2792-4ca2-b7d8-fc10c5575d51` đều được Git theo dõi. Marker trong nhà tác nhân không tự động là orphan theo §3.  
**Expected:** Không có marker ngoài whitelist root; quản lý Git theo phê duyệt.  
**Suggested fix:** Đánh giá rule wildcard cho hai vị trí trước khi gỡ khỏi index nếu được duyệt; không chỉ xóa bản trên đĩa.

## Issue 4: Symlink sai vị trí và đứt

**Path:** `wiki/HEARTBEAT.md`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Liên kết không thuộc whitelist wiki root §7.  
**Current:** `islink=True`, `readlink=../../.openclaw/HEARTBEAT.md`, `realpath=/home/julius/.openclaw/HEARTBEAT.md`, `exists=False`, `lexists=True`.  
**Expected:** Không đặt HEARTBEAT tại wiki root.  
**Suggested fix:** Xác định và xử lý tiến trình tạo trước; Fix Agent xử lý liên kết sau phê duyệt. Không suy đoán tác nhân tạo.

## Issue 5: Bản sao archive chưa được quy định

**Path:** `wiki/reviews/archive/`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] §7 không quy định rõ bản sao workflow trong archive.  
**Current:** 15 tên `*-backup-*.md` trong archive; đã báo trước.  
**Expected:** Vị trí và loại bản sao được quy định rõ.  
**Suggested fix:** Quyết định cho phép hoặc chọn nơi lưu hợp lệ; không tự đổi tên hay xóa.

## Issue 6: Artifact runtime được Git theo dõi

**Path:** `.hermes/config.yaml.bak.*`, `.hermes/kanban.db*`, `.hermes/MEMORY.md`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** Git theo dõi dữ liệu runtime; không tự kết luận là orphan theo §3.  
**Current:** `git ls-files` trả 26 đường dẫn: 20 bản sao config, 5 đường dẫn kanban, 1 MEMORY.md. `git check-ignore --no-index` cho thấy rule MEMORY.md tồn tại nhưng không loại tệp đã theo dõi; hai mẫu config và kanban được thử không khớp rule.  
**Expected:** Xác định dữ liệu runtime nào được phép theo dõi; ignore không có tác dụng hồi tố.  
**Suggested fix:** Rà soát độ nhạy và lịch sử Git; nếu được duyệt, thêm rule phù hợp trước khi gỡ index. Không công bố nội dung.

## Issue 7: Giới hạn bộ quét và loại báo cáo

**Path:** `.hermes/skills/hygiene-inspector/references/scan-script.py`; `wiki/reviews/archive/2026-06/2026-06-15_spot-check-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] Bộ quét cho phép `spot-check-report`, nhưng §7 không liệt kê loại này.  
**Current:** Bộ quét không kiểm tra đầy đủ tên thư mục, tệp bắt buộc, tập ký tự slug và giới hạn 80 ký tự; đầu ra bị cắt.  
**Expected:** Ngoại lệ workflow được quy định rõ; phép kiểm tra khớp quy chuẩn.  
**Suggested fix:** Làm rõ loại báo cáo và hoàn thiện bộ quét. §6–7 vừa yêu cầu `raw/raw.md`, `wiki/wiki.md` vừa cấm tệp tại root tương ứng; không coi hai chỉ mục bắt buộc là orphan.

## Issue 8: Tệp kết quả ngoài whitelist reviews

**Path:** `wiki/reviews/.format-validation-current.txt`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** [SPEC CONFLICT] Tệp kết quả mang tên công việc Format ở reviews nhưng §7 không liệt kê loại `.txt` này.  
**Current:** Tệp 44229 byte, được Git theo dõi; chưa xác minh tiến trình đang dùng. Đã báo ngày 11-28; tệp vẫn được Git theo dõi.  
**Expected:** Artifact công việc có vị trí và quy tắc lưu rõ ràng.  
**Suggested fix:** Xác định thành phần sử dụng; làm rõ hoặc thay đổi vị trí lưu và rule Git sau khi được duyệt. Không xóa trong lượt kiểm tra.

## Hành động

Chờ Julius duyệt. Giữ dữ liệu và xử lý tiến trình tạo trước. Không sửa cấu trúc, di chuyển hoặc xóa dữ liệu trong lượt này. Xem `wiki/reviews/_action-required.md`.
