# Hygiene Inspection — 2026-12-21

**Status:** pending  
**Issues found:** 9 nhóm (4 ERROR, 5 WARNING, 0 INFO)  
**Created:** 2026-12-21 23:30 +0700  
**Validator:** hygiene-inspector  
**Paths checked:** 1.935 tệp/liên kết trong `raw/`, `wiki/`, `context/` trước khi ghi báo cáo, cùng 22 thư mục tính cả ba thư mục gốc vùng; không bao gồm `scripts/`, root và nhà tác nhân trong con số này.

## Phạm vi và giới hạn

Đối chiếu `wiki/meta/folder-structure.md` v1.2. Chạy bộ quét tham chiếu từ root và một phép kiểm tra bổ sung thư mục và slug trong ba vùng nội dung; bỏ `.git`, `.obsidian`, `node_modules` trong phép đếm bổ sung. Bộ quét tham chiếu đi qua cả nội bộ runtime và đếm 509.343 tên tệp: **đây không phải số đường dẫn đã kiểm tra đầy đủ**. Bộ quét có giới hạn: không kiểm tra đầy đủ thư mục, slug và liên kết; không kết luận toàn bộ kho tuân thủ. Không đọc nội dung bộ nhớ hay nhật ký OpenClaw.

Bộ quét trả 318 phát hiện chưa gộp: 4 ERROR và 314 WARNING; trong đó 296 WARNING là đường dẫn con `memory/`, 15 bản sao archive, 2 báo cáo kiểm tra lại và 1 artifact Format. Chín nhóm dưới đây gồm 4 lỗi, 3 nhóm cảnh báo máy và 2 nhóm kiểm tra bổ sung. Số nhóm không phải số phát hiện máy. So với báo cáo 2026-12-13 đang chờ: tổng máy 315 → 318 do `memory/` 293 → 296; không xác nhận từng tệp tăng là mới. Các nhóm tồn đọng được chuyển tiếp từ báo cáo 2026-12-13; không phát lại cảnh báo hệ thống. Đã duyệt không đồng nghĩa đã sửa.

## Issue 1: Tệp ngoài whitelist ở root
**Path:** `DREAMS.md`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Tệp nằm ngoài danh sách §2.  
**Current:** Tệp tồn tại.  
**Expected:** Chỉ các tệp root được cho phép.  
**Suggested fix:** Giữ dữ liệu; xác định và xử lý tiến trình tạo trước khi quyết định vị trí.

## Issue 2: Thư mục bộ nhớ ngoài whitelist
**Path:** `memory/`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Thư mục không thuộc whitelist root §2.  
**Current:** 296 phát hiện WARNING máy ở đường dẫn con được gộp vào nhóm này.  
**Expected:** Vị trí phù hợp với quy chuẩn và phê duyệt.  
**Suggested fix:** Giữ dữ liệu theo phê duyệt; xử lý tiến trình tạo trước, không xóa để làm sạch báo cáo.

## Issue 3: Marker di chuyển ngoài whitelist
**Path:** `openclaw-workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.e79d1c6c-d9cd-4f3c-b9eb-65b970017373`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Marker root không được §2 cho phép.  
**Current:** Marker này và marker tương ứng tại `.openclaw/workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.fb077b94-2792-4ca2-b7d8-fc10c5575d51` đều được Git theo dõi; marker bên trong nhà tác nhân không tự động là orphan.  
**Expected:** Không có marker ngoài whitelist root; quản lý index theo phê duyệt.  
**Suggested fix:** Đối chiếu rule wildcard trước khi gỡ index nếu được duyệt; không chỉ xóa bản trên đĩa.

## Issue 4: Liên kết sai vị trí và đứt
**Path:** `wiki/HEARTBEAT.md`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Liên kết không thuộc whitelist §7.  
**Current:** Symlink `../../.openclaw/HEARTBEAT.md` phân giải tới `/home/julius/.openclaw/HEARTBEAT.md`; đích không tồn tại, bản thân liên kết vẫn tồn tại.  
**Expected:** Không đặt HEARTBEAT tại wiki root.  
**Suggested fix:** Xác định và xử lý tiến trình tạo trước; Fix Agent xử lý sau phê duyệt.

## Issue 5: Bản sao archive chưa được quy định
**Path:** `wiki/reviews/archive/2026-09/`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] §7 không quy định rõ bản sao workflow trong archive.  
**Current:** 15 tệp `*-backup-*.md` bị bộ quét báo.  
**Expected:** Loại và vị trí bản sao được quy định rõ.  
**Suggested fix:** Quyết định ngoại lệ hoặc nơi lưu hợp lệ; không tự đổi tên hay xóa.

## Issue 6: Artifact runtime được Git theo dõi
**Path:** `.hermes/MEMORY.md`; `.hermes/config.yaml.bak.*`; `.hermes/kanban.db*`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** Dữ liệu runtime trong index cần rà soát; không tự coi nội bộ nhà tác nhân là orphan theo §3.  
**Current:** Chỉ `.hermes/MEMORY.md` có trong index trong ba mẫu; rule `MEMORY.md` tồn tại nhưng không loại tệp đã theo dõi. Có rule cho `config.yaml.bak.*`.  
**Expected:** Xác định dữ liệu runtime được phép theo dõi; ignore không hồi tố.  
**Suggested fix:** Rà soát độ nhạy và lịch sử Git; nếu được duyệt, xác nhận rule trước khi gỡ index. Không công bố nội dung.

## Issue 7: Loại báo cáo chưa được quy định
**Path:** `wiki/reviews/archive/2026-06/2026-06-15_spot-check-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] Bộ quét cho phép `spot-check-report`, nhưng §7 không liệt kê.  
**Current:** Tệp tồn tại; bộ quét cho qua.  
**Expected:** Ngoại lệ workflow được quy định rõ.  
**Suggested fix:** Làm rõ loại báo cáo và sửa bộ quét. §6–7 cũng vừa yêu cầu vừa cấm tệp chỉ mục root; không báo `raw/raw.md` và `wiki/wiki.md` là orphan.

## Issue 8: Tệp kết quả ngoài whitelist reviews
**Path:** `wiki/reviews/.format-validation-current.txt`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** [SPEC CONFLICT] Artifact Format không được §7 liệt kê.  
**Current:** Bộ quét phát hiện tệp; chưa xác minh tiến trình hiện sử dụng.  
**Expected:** Artifact có vị trí và quy tắc lưu rõ ràng.  
**Suggested fix:** Xác định bên sử dụng và làm rõ vị trí lưu sau khi duyệt.

## Issue 9: Báo cáo kiểm tra lại ngoài whitelist
**Path:** `wiki/reviews/2026-12-11_format-recheck-report.md`; `wiki/reviews/2026-12-11_hygiene-recheck-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] Hai báo cáo thuộc workflow nhưng loại `*-recheck-report.md` không có trong §7.  
**Current:** Hai tệp được bộ quét phát hiện; bảng hành động ghi đã duyệt.  
**Expected:** Loại báo cáo đang sử dụng được quy định rõ.  
**Suggested fix:** Quyết định ngoại lệ hoặc vị trí lưu hợp lệ; không tự đổi tên hay xóa.

## Hành động

Chờ Julius duyệt. Giữ dữ liệu và xử lý tiến trình tạo trước. Không sửa cấu trúc, di chuyển hoặc xóa dữ liệu trong lượt này. Xem `wiki/reviews/_action-required.md`.
