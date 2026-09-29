🌐 [[English|Skills]] · **Tiếng Việt**

# Skills

Skill là các quy trình đóng gói sẵn mà PM **thực thi** — là checklist, không phải tài liệu để đọc. Mỗi skill tồn tại để giữ một quy tắc trong playbook vốn dễ bị bỏ qua khi đang làm nhanh, và mỗi skill kết thúc bằng việc báo lại nó đã làm gì (hoặc dừng ở đâu) dưới dạng dữ liệu.

Nguồn: `management/skills/<name>/SKILL.md`. Generator chép nguyên văn từng skill có trong mục `skills` của `agents/manifest.json` sang `.claude/skills/`, `.codex/skills/` và `.agents/skills/`.

PM chạy một skill khi tình huống khớp với mô tả của nó. Bạn cũng có thể gọi đích danh ("run board-doctor"). Trong Antigravity, skill được gọi bằng `/<name>`.

| Skill | Chạy khi… | Quy tắc nó giữ |
|---|---|---|
| [`ticket-new`](#ticket-new) | Mở một ticket backlog hoặc bug | Tìm trước khi mở · ID lấy từ thư mục · chạy rubric trước khi lưu |
| [`ticket-close`](#ticket-close) | Hoàn tất một ticket | Bằng chứng kèm số lượng · harness delta |
| [`board-doctor`](#board-doctor) | `STATUS.md` có vẻ không khớp | `STATUS.md` vốn dĩ sẽ trễ so với thư mục |
| [`ingest`](#ingest) | Đưa một mớ tài liệu có sẵn lên board | Phân loại → xác nhận → ghi; không bao giờ import hàng loạt khi chưa xem |

## ticket-new

1. **Tìm** trong các mục Open, Awaiting Owner và Epics của `STATUS.md`, rồi `grep -ril <keyword> backlog/ bugs/`. Có ticket liên quan → mở rộng nó hoặc thêm phase, và dừng lại chờ bạn quyết, trừ khi rõ ràng đó chỉ là một phase mới.
2. **ID tiếp theo lấy từ thư mục:** `ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1`, rồi cộng thêm một (rỗng → `0001`).
3. **Chọn template** trong `templates/ticket.md`: light hoặc PRD-style.
4. **Chạy rubric bốn tín hiệu.** Tất cả Auto → lưu và giao việc, ghi dòng rubric trong Context. Có một cái Hỏi → soạn nháp, trình bày, chờ bạn đồng ý.
5. **Viết** `backlog/NNNN-slug.md` (hoặc `bugs/…`). Nếu tiêu đề cần chữ "và", hãy tách ra.
6. **Thêm dòng** vào lane **Open** của `STATUS.md`.

Báo lại: đường dẫn đã ghi, kết luận của rubric, và ticket nào đã được mở rộng thay vì mở mới.

## ticket-close

1. **Kiểm tra tiêu chuẩn bằng chứng:** test kèm số lượng hoặc build kèm tên công cụ, **và** hành vi được quan sát ở nơi nó chạy. Thiếu bất cứ thứ gì → skill từ chối đóng, nói rõ thiếu gì, và để ticket ở trạng thái đang làm.
2. **Điền Outcome:** `Files changed`, `Verified via`, `Evidence`.
3. **Viết harness delta** — bắt buộc, kể cả khi là "None" — và xử lý ngay (sửa playbook, viết ADR, hoặc mở ticket mới).
4. **Chuyển lane:** xong hoàn toàn → **Closed**; cần bạn commit / deploy / review / quyết định → **Awaiting Owner**.
5. **Đóng băng** nội dung. Việc mới có liên quan thì mở ticket mới.

Báo lại: lane mới, bằng chứng (kèm số lượng), và harness delta cùng nơi nó được đưa vào.

## board-doctor

Đối chiếu `backlog/` và `bugs/` với các file `STATUS.md` của chúng, rồi dựng lại index từ thư mục. Năm bước kiểm tra:

1. **Trùng ID** — hai file cùng số. Skill báo lại; bạn chọn file nào đổi số.
2. **Mồ côi** — file không có trong STATUS, và dòng STATUS trỏ tới file không tồn tại.
3. **Lệch lane** — `**Status:**` của ticket không khớp với lane trong STATUS. Nội dung ticket được ưu tiên.
4. **Awaiting Owner để lâu** — được đánh dấu để nhắc, không bao giờ bị chuyển đi (chỉ bạn mới dọn lane này).
5. **An toàn cho ID tiếp theo** — ID lớn nhất trong thư mục phải lớn hơn hoặc bằng ID lớn nhất trong STATUS.

Nó dựng lại các cột suy ra được (ID, title, priority, lane) và **giữ nguyên** các cột chỉ có trong STATUS (`Agents`, `Waiting on`, `Detail`). Nó hiển thị diff và hỏi bạn trước khi ghi bất cứ thay đổi nào bất ngờ. Nó không bao giờ sửa nội dung ticket cho khớp với STATUS.

## ingest

Dùng để đưa một mớ tài liệu có sẵn vào — một thư mục markdown, bản export wiki, một cây `docs/` cũ.

1. **Kiểm kê** mọi file trong đường dẫn nguồn (nếu bạn chưa đưa, nó sẽ hỏi).
2. **Phân loại** từng file vào `backlog/`, `bugs/`, `decisions/`, `projects/<name>/documents/`, hoặc **bỏ**.
3. **Đề xuất cách ánh xạ rồi dừng** — một bảng nguồn → đích → nhóm → lý do, kèm danh sách file bị bỏ và file chưa rõ. Chưa ghi gì cho đến khi bạn đồng ý.
4. **Khi được đồng ý thì ghi** — ID lấy từ thư mục, điền template, giữ ngày gốc và một dòng nguồn gốc `Ingested from: <path>`, Status/Priority không suy ra được thì đánh dấu `UNKNOWN — Owner to set`. Sau đó dựng lại cả hai file `STATUS.md` bằng bước đối chiếu của board-doctor.
5. **Báo lại** số lượng theo từng nhóm, các file bị bỏ và các file chưa rõ.

Nó chỉ chuyển nội dung về đúng chỗ; không viết lại nội dung. Chạy lần hai thì nó bỏ qua các file đã ingest (dựa vào dòng nguồn gốc).

## Thêm skill của riêng bạn

Một skill chỉ đáng có mặt nếu nó giữ một quy tắc mà cả người lẫn agent thường xuyên làm sai. Nếu không chỉ ra được nó bảo vệ quy tắc nào trong playbook, thì nó không nên nằm ở đây.

1. Tạo `management/skills/<name>/SKILL.md` với frontmatter `name` và `description` (xem một skill có sẵn).
2. Thêm `<name>` vào mảng `skills` trong `agents/manifest.json`.
3. Chạy `node scripts/sync-agents.mjs`, rồi commit cả nguồn lẫn output.

Giữ skill dưới 12.000 ký tự (giới hạn của Antigravity).
