# Hygiene Inspection — 2026-12-24

**Status:** pending  
**Issues found:** 9 nhóm (4 ERROR, 5 WARNING, 0 INFO)  
**Created:** 2026-12-24 23:30 +0700  
**Validator:** hygiene-inspector  
**Paths checked:** 1.942 tệp/liên kết và 22 thư mục trong `raw/`, `wiki/`, `context/` trước khi ghi báo cáo. Định nghĩa: duyệt đệ quy, gồm ba thư mục gốc, cắt `.git`, `.obsidian`, `node_modules`, không theo symlink. Sau khi tạo báo cáo, số tệp tăng ít nhất 1 nếu không có thay đổi đồng thời.

## Phương pháp và giới hạn

Đối chiếu `wiki/meta/folder-structure.md` v1.2. Bộ quét tham chiếu đi qua 510.712 tên tệp, bao gồm nội bộ runtime và phụ thuộc; đây không phải phạm vi được kiểm tra đầy đủ. Bộ quét không cắt `node_modules`, bỏ qua kiểm tra orphan sâu trong nhà tác nhân và không kiểm tra đầy đủ mọi quy tắc thư mục. Kiểm tra bổ sung cấu trúc và slug wiki tại các vùng nội dung; không phát hiện lỗi bổ sung trong phép kiểm tra đó. Không đọc nội dung bộ nhớ hoặc nhật ký.

Bộ quét ghi **325 phát hiện máy chưa gộp**: 4 ERROR, 321 WARNING. Trong đó 303 WARNING là đường dẫn con của `memory/`, 15 là bản sao archive, 2 báo cáo kiểm tra lại và 1 artifact Format. Chín nhóm dưới đây gồm bốn ERROR và năm WARNING; hai nhóm WARNING đến từ kiểm tra bổ sung. So với phụ lục 2026-12-23: 322 → 325 phát hiện máy; số đường dẫn con `memory/` 300 → 303. Không có danh sách đầy đủ lần trước để xác định từng đường dẫn mới. Số nhóm và số phát hiện máy là hai đơn vị khác nhau.

**CARRIED FORWARD từ 2026-12-23:** các nhóm dưới đây tiếp nối báo cáo đang pending. Chưa có bằng chứng Fix Agent đã xử lý; duyệt không đồng nghĩa đã sửa. Không phát lại cảnh báo hệ thống.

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
**Current:** 303 cảnh báo máy cho đường dẫn con, gộp vào nhóm này.  
**Expected:** Vị trí phù hợp quy chuẩn và phê duyệt.  
**Suggested fix:** Giữ dữ liệu theo phê duyệt; xử lý tiến trình tạo trước, không xóa để làm sạch báo cáo.

## Issue 3: Marker di chuyển ngoài whitelist
**Path:** `openclaw-workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.e79d1c6c-d9cd-4f3c-b9eb-65b970017373`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Marker tại root không thuộc whitelist §2.  
**Current:** Marker root và marker `.openclaw/workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.fb077b94-2792-4ca2-b7d8-fc10c5575d51` đều được Git theo dõi; `git check-ignore --no-index` không trả rule cho hai đường dẫn. Marker bên trong nhà tác nhân không tự động là orphan.  
**Expected:** Không có marker ngoài whitelist root.  
**Suggested fix:** Xem xét rule wildcard và Git index sau phê duyệt; không chỉ xóa bản trên đĩa.

## Issue 4: Symlink sai vị trí và đứt
**Path:** `wiki/HEARTBEAT.md`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Symlink ngoài whitelist §7.  
**Current:** `../../.openclaw/HEARTBEAT.md` phân giải đến `/home/julius/.openclaw/HEARTBEAT.md`; đích không tồn tại, link vẫn tồn tại, không có trong Git index.  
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
**Issue:** Dữ liệu runtime được theo dõi cần rà soát; không tự coi nội bộ nhà tác nhân là orphan.  
**Current:** Trong ba mẫu, chỉ `.hermes/MEMORY.md` có trong index; không đọc nội dung.  
**Expected:** Quyết định dữ liệu runtime được phép theo dõi.  
**Suggested fix:** Rà soát độ nhạy, lịch sử Git và ignore trước khi xử lý theo phê duyệt.

## Issue 7: Loại báo cáo chưa quy định
**Path:** `wiki/reviews/archive/2026-06/2026-06-15_spot-check-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] Bộ quét chấp nhận `spot-check-report`, nhưng §7 không liệt kê loại này.  
**Current:** Phát hiện tồn đọng từ báo cáo trước.  
**Expected:** Quy định ngoại lệ workflow rõ ràng.  
**Suggested fix:** Làm rõ quy chuẩn và bộ quét. §6–7 đồng thời yêu cầu và cấm chỉ mục root; không báo các chỉ mục bắt buộc là orphan.

## Issue 8: Artifact ngoài whitelist reviews
**Path:** `wiki/reviews/.format-validation-current.txt`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** [SPEC CONFLICT] §7 không liệt kê artifact Format.  
**Current:** Bộ quét phát hiện; chưa xác minh tiến trình hiện sử dụng.  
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
