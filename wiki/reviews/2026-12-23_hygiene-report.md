# Hygiene Inspection — 2026-12-23

**Status:** pending  
**Issues found:** 9 nhóm (4 ERROR, 5 WARNING, 0 INFO)  
**Created:** 2026-12-23 08:06 +0700  
**Validator:** hygiene-inspector  
**Paths checked:** Sáng: 1.937 trước ghi / 1.939 sau ghi; quét lại 23:31: 1.939 tệp/liên kết và 22 thư mục trong `raw/`, `wiki/`, `context/` (gồm ba thư mục gốc; loại `.git`, `.obsidian`, `node_modules`; không đi theo symlink).
**Last re-scan:** 2026-12-23 23:31 +0700

## Phạm vi và giới hạn

Đối chiếu `wiki/meta/folder-structure.md` v1.2. Bộ quét tham chiếu chạy từ gốc, rà tên tệp toàn cây và thực hiện vòng kiểm tra thư mục rỗng. Nó đi qua nội bộ runtime, kể cả cây phụ thuộc: 509.486 lượt tên tệp ở lần chạy đầu **không phải số đường dẫn được kiểm tra đầy đủ**. Kiểm tra bổ sung 3 vùng nội dung bỏ `.git`, `.obsidian`, `node_modules`; kiểm tra thư mục và slug wiki theo chữ thường, ký tự và giới hạn 80. Không đọc nội dung bộ nhớ hoặc nhật ký. Nhà tác nhân sâu được miễn kiểm tra orphan; Git được kiểm tra bổ sung theo các mẫu đã biết. Bộ quét không kiểm tra đầy đủ mọi quy tắc thư mục, liên kết, hay mọi lỗi truy cập; không kết luận toàn kho tuân thủ.

Máy đếm **318 phát hiện chưa gộp: 4 ERROR, 314 WARNING**: 296 đường dẫn con `memory/`, 15 bản sao archive, 2 báo cáo kiểm tra lại, 1 artifact Format và 4 ERROR. Chỉ 20 phát hiện đầu được xuất mặc định; đã lấy toàn bộ danh sách từ bộ quét để phân nhóm. Chín nhóm dưới đây gồm 4 ERROR và 5 WARNING, trong đó 2 WARNING bổ sung ngoài máy. Kiểm tra bổ sung không phát hiện tên slug hay thư mục sai trong phạm vi đã nêu. Số nhóm và số phát hiện máy khác đơn vị.

**CARRIED FORWARD từ 2026-12-21:** 9 nhóm và 318 phát hiện máy không đổi về số lượng; không khẳng định mọi đường dẫn con giống hệt. Báo cáo trước còn pending; chưa có bằng chứng Fix Agent đã sửa các vấn đề này. Đã duyệt không đồng nghĩa đã sửa. Không phát lại cảnh báo hệ thống.

## Issue 1: Tệp root ngoài whitelist
**Path:** `DREAMS.md`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** §2 không cho phép tệp này ở root.  
**Current:** Tệp tồn tại.  
**Expected:** Root chỉ chứa các mục được liệt kê.  
**Suggested fix:** Giữ dữ liệu; xác định và xử lý tiến trình tạo trước khi quyết định vị trí.

## Issue 2: Thư mục bộ nhớ ngoài whitelist
**Path:** `memory/`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** §2 không cho phép thư mục này ở root.  
**Current:** 296 cảnh báo máy cho đường dẫn con được gộp vào nhóm này.  
**Expected:** Vị trí phù hợp quy chuẩn và phê duyệt.  
**Suggested fix:** Giữ dữ liệu theo phê duyệt; xử lý tiến trình tạo trước. Không xóa để làm sạch báo cáo.

## Issue 3: Marker ngoài whitelist
**Path:** `openclaw-workspace-state.json.migrated.43c9aa3dead1239e131cfd1ddf1a21fed91f1640ba72aeaf94714c3a31d1c72b.e79d1c6c-d9cd-4f3c-b9eb-65b970017373`  
**Severity:** ERROR  
**Category:** Path  
**Issue:** Marker root không thuộc whitelist §2.  
**Current:** Marker root và marker tương ứng trong `.openclaw/` đều có trong Git index; marker trong nhà tác nhân không tự động là orphan.  
**Expected:** Không có marker ngoài whitelist root.  
**Suggested fix:** Xác minh rule wildcard và phê duyệt trước khi xử lý index; không chỉ xóa bản trên đĩa.

## Issue 4: Liên kết sai vị trí và đứt
**Path:** `wiki/HEARTBEAT.md`  
**Severity:** ERROR  
**Category:** Orphan  
**Issue:** Symlink ngoài whitelist §7.  
**Current:** `../../.openclaw/HEARTBEAT.md` phân giải đến `/home/julius/.openclaw/HEARTBEAT.md`, đích không tồn tại; bản thân liên kết vẫn tồn tại.  
**Expected:** Không đặt HEARTBEAT ở wiki root.  
**Suggested fix:** Xác định và xử lý tiến trình tạo trước; Fix Agent xử lý sau phê duyệt.

## Issue 5: Bản sao archive chưa được quy định
**Path:** `wiki/reviews/archive/2026-09/`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] §7 không quy định rõ bản sao workflow trong archive.  
**Current:** 15 tệp backup bị bộ quét báo.  
**Expected:** Loại và vị trí bản sao được quy định rõ.  
**Suggested fix:** Quyết định ngoại lệ hoặc vị trí hợp lệ; không tự đổi tên hay xóa.

## Issue 6: Artifact runtime trong Git index
**Path:** `.hermes/MEMORY.md`; `.hermes/config.yaml.bak.*`; `.hermes/kanban.db*`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** Dữ liệu runtime được theo dõi cần rà soát; nội bộ nhà tác nhân không tự động là orphan theo §3.  
**Current:** Trong ba mẫu kiểm tra, chỉ `.hermes/MEMORY.md` có trong index. Không đọc nội dung.  
**Expected:** Quyết định dữ liệu runtime được phép theo dõi.  
**Suggested fix:** Rà soát độ nhạy, lịch sử Git và rule ignore trước khi xử lý theo phê duyệt.

## Issue 7: Loại báo cáo chưa được quy định
**Path:** `wiki/reviews/archive/2026-06/2026-06-15_spot-check-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] Bộ quét cho phép `spot-check-report`, nhưng §7 không liệt kê.  
**Current:** Tệp đã được ghi nhận ở báo cáo trước; bộ quét cho qua.  
**Expected:** Ngoại lệ workflow được quy định rõ.  
**Suggested fix:** Làm rõ loại báo cáo và bộ quét. §6–7 cũng vừa yêu cầu vừa cấm chỉ mục root: không báo `raw/raw.md` và `wiki/wiki.md` là orphan.

## Issue 8: Artifact ngoài whitelist reviews
**Path:** `wiki/reviews/.format-validation-current.txt`  
**Severity:** WARNING  
**Category:** Path  
**Issue:** [SPEC CONFLICT] §7 không liệt kê artifact Format.  
**Current:** Bộ quét phát hiện tệp; chưa xác minh tiến trình hiện sử dụng.  
**Expected:** Vị trí và quy tắc lưu rõ ràng.  
**Suggested fix:** Xác định bên sử dụng và làm rõ vị trí sau khi duyệt.

## Issue 9: Báo cáo kiểm tra lại ngoài whitelist
**Path:** `wiki/reviews/2026-12-11_format-recheck-report.md`; `wiki/reviews/2026-12-11_hygiene-recheck-report.md`  
**Severity:** WARNING  
**Category:** Naming  
**Issue:** [SPEC CONFLICT] `*-recheck-report.md` không có trong §7.  
**Current:** Hai tệp bị bộ quét phát hiện; bảng hành động ghi đã duyệt.  
**Expected:** Loại báo cáo workflow được quy định rõ.  
**Suggested fix:** Quyết định ngoại lệ hoặc vị trí hợp lệ; không tự đổi tên hay xóa.

## Hành động

Chờ Julius duyệt. Giữ dữ liệu và xử lý tiến trình tạo trước. Không sửa cấu trúc, di chuyển hoặc xóa dữ liệu trong lượt này. Xem `wiki/reviews/_action-required.md`.

---

## Phụ lục quét lại — 2026-12-23 23:31 +0700

**Status:** pending  
**Issues found:** 9 nhóm tiếp nối (4 ERROR, 5 WARNING, 0 INFO); không xác định nhóm mới hoặc nhóm đã xử lý.  
**Created:** 2026-12-23 23:31 +0700

1. Máy ghi 322 phát hiện chưa gộp: 4 ERROR và 318 WARNING, so với 318 phát hiện buổi sáng. Trong đó 300 WARNING là đường dẫn con `memory/`, tăng 4 về số lượng so với 296 buổi sáng. Không có danh sách đầy đủ buổi sáng để xác định chính xác bốn đường dẫn nào mới. Không đọc nội dung bộ nhớ.
2. 18 WARNING còn lại: 15 bản sao archive, 2 báo cáo kiểm tra lại và 1 artifact Format. Cùng các nhóm 5, 8, 9; nhóm 6 và 7 là hai kiểm tra bổ sung ngoài máy. Bốn ERROR tiếp nối nhóm 1–4. Báo cáo trước đang chờ; không có bằng chứng các vấn đề đã được sửa. Không phát lại cảnh báo hệ thống.
3. `wiki/HEARTBEAT.md` vẫn là symlink `../../.openclaw/HEARTBEAT.md`, phân giải đến `/home/julius/.openclaw/HEARTBEAT.md`; đích không tồn tại. Cả marker root và marker tương ứng trong `.openclaw/` vẫn được Git theo dõi. Trong ba mẫu runtime đã nêu ở nhóm 6, `.hermes/MEMORY.md` có trong index; hai mẫu còn lại không có.
4. Kiểm tra bổ sung cấu trúc `raw/`, `wiki/`, `context/` và slug các vùng nội dung wiki không phát hiện bất thường mới. Không xác nhận toàn bộ quy tắc được kiểm tra: bộ quét không đối chiếu đầy đủ mọi thư mục hoặc khả năng truy cập, và miễn orphan sâu trong nhà tác nhân.
5. Bộ quét đi qua 510.710 tên tệp ở lượt lấy toàn bộ, bao gồm nội bộ runtime và cây phụ thuộc; đây **không phải** số đường dẫn được kiểm tra đầy đủ. Bộ quét không prune `node_modules`; phép đếm vùng nội dung ở đầu báo cáo có prune và không thể so sánh trực tiếp.

**Hành động:** Giữ dữ liệu; xử lý tiến trình tạo trước, sau đó Fix Agent xử lý theo phê duyệt. Làm rõ ngoại lệ quy chuẩn cho các artifact và bản sao. Không xóa hay di chuyển trong lượt kiểm tra.
