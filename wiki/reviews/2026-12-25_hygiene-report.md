# Hygiene Inspection — 2026-12-25

**Status:** pending  
**Issues found:** 9 nhóm (4 ERROR, 5 WARNING, 0 INFO)  
**Created:** 2026-12-25 23:31 +0700  
**Validator:** hygiene-inspector  
**Paths checked:** 1.949 tệp hoặc liên kết và 22 thư mục trong `raw/`, `wiki/`, `context/` trước khi ghi báo cáo; duyệt đệ quy, gồm thư mục gốc mỗi vùng, cắt `.git`, `.obsidian`, `node_modules`, không theo symlink. Sau ghi báo cáo có thêm một tệp nếu không có thay đổi đồng thời.

## Phương pháp và giới hạn

Đối chiếu `wiki/meta/folder-structure.md` v1.2. Bộ quét tham chiếu đi qua 510.725 tên tệp trong cây máy; con số này bao gồm nội bộ runtime và phụ thuộc, không phải số được kiểm tra đầy đủ. Bộ quét không cắt `node_modules`, miễn kiểm tra orphan sâu trong nhà tác nhân và không kiểm tra đầy đủ mọi quy tắc thư mục. Phép kiểm tra bổ sung slug tại `wiki/concepts`, `sources`, `tag`, `topic`, `drafts` không phát hiện thêm tên sai. Không đọc nội dung bộ nhớ hoặc nhật ký. Không khẳng định mọi quy tắc đã được kiểm tra đầy đủ.

Bộ quét phát hiện **328 phát hiện máy chưa gộp: 4 ERROR, 324 WARNING**. Trong đó 306 WARNING là đường dẫn con `memory/`, 15 là bản sao archive, 2 là báo cáo kiểm tra lại và 1 là artifact Format. So với 2026-12-24: 325 → 328; đường dẫn con `memory/` 303 → 306. Không có danh sách đầy đủ lần trước để xác định từng đường dẫn mới. Hai nhóm WARNING bên dưới được kiểm tra bổ sung; số nhóm không đồng nhất với số phát hiện máy.

**CARRIED FORWARD từ 2026-12-24:** các nhóm tiếp nối báo cáo đang pending. Chưa xác nhận Fix Agent đã xử lý; phê duyệt không đồng nghĩa đã sửa. Không phát lại cảnh báo hệ thống.

## Issue 1: Tệp ngoài whitelist root
**Path:** `DREAMS.md`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** §2 không liệt kê tệp tại root.  
**Current:** Tệp tồn tại.  
**Expected:** Chỉ các mục root được phép.  
**Suggested fix:** Giữ dữ liệu; xác định và xử lý tiến trình tạo trước khi quyết định vị trí.

## Issue 2: Thư mục ngoài whitelist root
**Path:** `memory/`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** §2 không cho phép thư mục ở root.  
**Current:** 306 cảnh báo máy cho đường dẫn con, gộp vào nhóm này.  
**Expected:** Vị trí phù hợp quy chuẩn và phê duyệt.  
**Suggested fix:** Giữ dữ liệu theo phê duyệt; xử lý tiến trình tạo trước; không xóa chỉ để làm sạch báo cáo.

## Issue 3: Marker di chuyển ngoài whitelist
**Path:** `openclaw-workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.e79d1c6c-d9cd-4f3c-b9eb-65b970017373`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Marker tại root không thuộc whitelist §2.  
**Current:** Marker root và `.openclaw/workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.fb077b94-2792-4ca2-b7d8-fc10c5575d51` còn trong Git index; marker trong nhà tác nhân không tự động là orphan.  
**Expected:** Không có marker ngoài whitelist root.  
**Suggested fix:** Sau phê duyệt, kiểm tra rule wildcard và Git index; không chỉ xóa bản trên đĩa.

## Issue 4: Symlink sai vị trí và đứt
**Path:** `wiki/HEARTBEAT.md`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Symlink ngoài whitelist §7.  
**Current:** Link tồn tại, trỏ `../../.openclaw/HEARTBEAT.md`, phân giải thành `/home/julius/.openclaw/HEARTBEAT.md`; đích không tồn tại.  
**Expected:** Không đặt HEARTBEAT tại wiki root.  
**Suggested fix:** Xác định tiến trình tạo; Fix Agent xử lý sau phê duyệt.

## Issue 5: Bản sao archive chưa quy định
**Path:** `wiki/reviews/archive/2026-09/`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] §7 không quy định bản sao workflow trong archive.  
**Current:** 15 tệp backup bị bộ quét báo.  
**Expected:** Quy định rõ loại và vị trí bản sao.  
**Suggested fix:** Quyết định ngoại lệ hoặc vị trí hợp lệ; không tự xóa hay đổi tên.

## Issue 6: Runtime được Git theo dõi
**Path:** `.hermes/MEMORY.md`; `.hermes/config.yaml.bak.*`; `.hermes/kanban.db*`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** Dữ liệu runtime trong Git cần rà soát; nội bộ nhà tác nhân không tự động là orphan.  
**Current:** Trong ba mẫu, chỉ `.hermes/MEMORY.md` có trong index; có rule ignore nhưng rule không bỏ theo dõi tệp đã được index. Không đọc nội dung.  
**Expected:** Quyết định dữ liệu runtime được phép theo dõi.  
**Suggested fix:** Rà soát độ nhạy, lịch sử Git và ignore trước khi xử lý theo phê duyệt.

## Issue 7: Loại báo cáo chưa quy định
**Path:** `wiki/reviews/archive/2026-06/2026-06-15_spot-check-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] Bộ quét chấp nhận `spot-check-report`, nhưng §7 không liệt kê loại này.  
**Current:** Tệp tồn tại; phát hiện tiếp nối.  
**Expected:** Quy định ngoại lệ workflow rõ ràng.  
**Suggested fix:** Làm rõ quy chuẩn và bộ quét. §6–7 đồng thời yêu cầu và cấm chỉ mục root; không báo các chỉ mục bắt buộc là orphan.

## Issue 8: Artifact ngoài whitelist reviews
**Path:** `wiki/reviews/.format-validation-current.txt`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** [SPEC CONFLICT] §7 không liệt kê artifact Format.  
**Current:** Tệp trong Git index; chưa xác minh tiến trình hiện sử dụng.  
**Expected:** Vị trí và quy tắc lưu rõ ràng.  
**Suggested fix:** Xác minh bên sử dụng và làm rõ vị trí sau phê duyệt.

## Issue 9: Báo cáo kiểm tra lại ngoài whitelist
**Path:** `wiki/reviews/2026-12-11_format-recheck-report.md`; `wiki/reviews/2026-12-11_hygiene-recheck-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] `*-recheck-report.md` không có trong §7.  
**Current:** Hai tệp bị bộ quét phát hiện; bảng hành động ghi đã duyệt.  
**Expected:** Quy định loại báo cáo workflow.  
**Suggested fix:** Quyết định ngoại lệ hoặc vị trí hợp lệ; không tự xóa hay đổi tên.

## Hành động

Chờ Julius duyệt. Giữ dữ liệu và xử lý tiến trình tạo trước. Không sửa cấu trúc, di chuyển hoặc xóa dữ liệu trong lượt này. Xem `wiki/reviews/_action-required.md`.
