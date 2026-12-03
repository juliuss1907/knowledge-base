# Hygiene Inspection — 2026-11-29

**Status:** approved
**Approved by:** Julius
**Issues found:** 8 nhóm (4 ERROR, 4 WARNING, 0 INFO)  
**Created:** 2026-11-29 23:31 +0700  
**Validator:** hygiene-inspector  
**Paths checked:** 234897 tên tệp được bộ quét tham chiếu đếm trước khi ghi; không phải số đường dẫn được kiểm tra đầy đủ.

## Phạm vi và phương pháp

Đối chiếu `wiki/meta/folder-structure.md` v1.2. Bộ quét đi từ root, miễn phân loại sâu nhà tác nhân nhưng vẫn duyệt nhiều nội bộ cài đặt; số máy không phải số đường dẫn KB được kiểm tra đầy đủ. Chạy bản tạm không giới hạn đầu ra: **313 phát hiện máy** gồm 4 ERROR và 309 WARNING. Trong đó có 293 cảnh báo tệp con `memory/`, 15 cảnh báo bản sao archive và một cảnh báo tệp reviews; chúng được gộp theo nguyên nhân. Tám nhóm dưới đây gồm các kiểm tra bổ sung, không phải 313 phát hiện riêng.

Phép đếm độc lập trước khi ghi: `raw/` 242, `wiki/` 1595, `context/` 2, `scripts/` 5, `memory/` 293 tên tệp; loại thư mục `.git`, `.obsidian`, `node_modules` ở mọi độ sâu, không theo symlink thư mục. Không ghi nhận lỗi quyền ở phép đếm này. Kiểm tra tên tệp trong `wiki/concepts`, `sources`, `tag`, `topic`, `drafts`: không phát hiện slug không hợp lệ theo chữ Latin thường, chữ số, gạch nối và giới hạn 80 ký tự. Bộ quét tham chiếu không xác minh đầy đủ mọi tên thư mục hoặc tệp bắt buộc; không khẳng định toàn bộ cây tuân thủ.

**CARRIED FORWARD from 2026-11-28:** tám nhóm đã có trong [báo cáo đang chờ](2026-11-28_hygiene-report.md). Không có bằng chứng các mục đã được Fix Agent xử lý; không phát lại cảnh báo hệ thống. Không đọc nội dung bộ nhớ hoặc nhật ký OpenClaw.

## Issue 1: Tệp root ngoài whitelist

**Path:** `DREAMS.md`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Tệp không được §2 cho phép ở root.  
**Current:** Tệp tồn tại.  
**Expected:** Chỉ các tệp được liệt kê trong §2.  
**Suggested fix:** Giữ dữ liệu; xác định và xử lý tiến trình tạo trước khi thay đổi vị trí.

## Issue 2: Thư mục bộ nhớ ngoài whitelist

**Path:** `memory/`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Thư mục root không được §2 cho phép.  
**Current:** 293 tên tệp con; 293 cảnh báo máy được gộp tại đây.  
**Expected:** Bộ nhớ tác nhân thuộc nhà tác nhân theo §3.  
**Suggested fix:** Giữ dữ liệu theo phê duyệt; xử lý tiến trình tạo trước, không xóa để làm sạch báo cáo.

## Issue 3: Marker di chuyển ngoài whitelist

**Path:** `openclaw-workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.e79d1c6c-d9cd-4f3c-b9eb-65b970017373`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Marker root không thuộc whitelist §2.  
**Current:** Git theo dõi marker root và `.openclaw/workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.fb077b94-2792-4ca2-b7d8-fc10c5575d51`; marker trong nhà tác nhân không tự động là orphan theo §3.  
**Expected:** Không có marker ngoài whitelist root; quản lý Git theo phê duyệt.  
**Suggested fix:** Xem xét rule wildcard cho cả hai vị trí trước khi gỡ khỏi index nếu được duyệt; không chỉ xóa bản trên đĩa.

## Issue 4: Symlink sai vị trí và đứt

**Path:** `wiki/HEARTBEAT.md`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Liên kết không thuộc whitelist wiki root §7.  
**Current:** `islink=True`, `readlink=../../.openclaw/HEARTBEAT.md`, `realpath=/home/julius/.openclaw/HEARTBEAT.md`, `exists=False`, `lexists=True`.  
**Expected:** Không đặt HEARTBEAT tại wiki root.  
**Suggested fix:** Xác định và xử lý tiến trình tạo trước; Fix Agent xử lý liên kết sau phê duyệt. Không suy đoán tác nhân tạo.

## Issue 5: Bản sao archive chưa được quy định

**Path:** `wiki/reviews/archive/2026-09/`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] §7 không quy định rõ bản sao workflow trong archive.  
**Current:** 15 tên `*-backup-*.md` được bộ quét báo; đây là tồn đọng, không coi là tệp mới.  
**Expected:** Vị trí và loại bản sao được quy định rõ.  
**Suggested fix:** Quyết định cho phép hoặc chọn nơi lưu hợp lệ; không tự đổi tên hay xóa.

## Issue 6: Artifact runtime được Git theo dõi

**Path:** `.hermes/config.yaml.bak.*`, `.hermes/kanban.db*`, `.hermes/MEMORY.md`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** Git theo dõi dữ liệu runtime; không tự kết luận là orphan theo §3.  
**Current:** `git ls-files` trả 26 đường dẫn cho ba mẫu trên, bằng số đã báo 11-28.  
**Expected:** Xác định dữ liệu runtime nào được phép theo dõi; ignore không có tác dụng hồi tố.  
**Suggested fix:** Rà soát độ nhạy và lịch sử Git; nếu được duyệt, thêm rule phù hợp trước khi gỡ index. Không công bố nội dung.

## Issue 7: Giới hạn bộ quét và loại báo cáo

**Path:** `.hermes/skills/hygiene-inspector/references/scan-script.py`; `wiki/reviews/archive/2026-06/2026-06-15_spot-check-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] Bộ quét cho phép `spot-check-report`, nhưng §7 không liệt kê loại này.  
**Current:** Tệp spot-check tồn tại. Bộ quét không kiểm tra đầy đủ tên thư mục, tệp bắt buộc, tập ký tự slug và giới hạn 80 ký tự.  
**Expected:** Ngoại lệ workflow được quy định rõ; phép kiểm tra khớp quy chuẩn.  
**Suggested fix:** Làm rõ loại báo cáo và hoàn thiện bộ quét. §6–7 vừa yêu cầu `raw/raw.md`, `wiki/wiki.md` vừa cấm tệp tại root tương ứng; không coi hai chỉ mục bắt buộc là orphan.

## Issue 8: Tệp kết quả ngoài whitelist reviews

**Path:** `wiki/reviews/.format-validation-current.txt`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** [SPEC CONFLICT] Tệp kết quả mang tên công việc Format ở reviews nhưng §7 không liệt kê loại `.txt` này.  
**Current:** Tệp 44229 byte, được Git theo dõi; chưa xác minh tiến trình đang dùng tệp. Đã báo ngày 11-28.  
**Expected:** Artifact công việc có vị trí và quy tắc lưu rõ ràng.  
**Suggested fix:** Xác định thành phần sử dụng; làm rõ hoặc thay đổi vị trí lưu và rule Git sau khi được duyệt. Không xóa tệp trong lượt kiểm tra.

## Hành động

Chờ Julius duyệt. Giữ dữ liệu và xử lý tiến trình tạo trước. Không sửa cấu trúc, di chuyển hoặc xóa dữ liệu trong lượt này. Xem `wiki/reviews/_action-required.md`.
