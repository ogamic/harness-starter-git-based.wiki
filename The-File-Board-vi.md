🌐 [[English|The-File-Board]] · **Tiếng Việt**

# File board

Board chính thức của bạn là **các file markdown trong `management/`**. `git` là toàn bộ backend.

```
backlog/NNNN-slug.md     one work item per file
backlog/STATUS.md        the index: Open / Awaiting Owner / Epics / Closed
bugs/NNNN-slug.md        one bug per file
bugs/STATUS.md           the index: Open / Awaiting Owner / Closed
decisions/NNNN-slug.md   ADRs — why the workspace is the way it is
decisions/README.md      ADR template + index
decisions/CANDIDATES.md  open questions, not yet decided
```

## Nguồn sự thật

- **Thư mục** quyết định ticket nào tồn tại.
- Dòng `**Status:**` của mỗi ticket quyết định nó thuộc lane nào.
- `STATUS.md` là một **view** được duy trì bằng tay của thư mục. Nó có thể bị trễ — chuyện bình thường, và [[skill board-doctor|Skills-vi]] sẽ đối chiếu lại.

## Đánh số

Bốn chữ số, slug dạng kebab-case: `backlog/0002-fix-login-typo.md`.

**Lấy ID tiếp theo từ thư mục, không bao giờ lấy từ `STATUS.md`:**

```bash
ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1
ls bugs/    | grep -E '^[0-9]{4}' | sort | tail -1
```

Đừng bỏ `grep`: thiếu nó, `STATUS.md` được sắp xếp cuối cùng và bạn sẽ tưởng đó là ID "trước đó". Không có output nghĩa là chưa có ticket nào — bắt đầu từ `0001`. Vì `STATUS.md` hay bị trễ, tin vào nó để lấy ID chính là cách hai ticket bị trùng số.

Backlog và bug đánh số độc lập với nhau. ADR bắt đầu từ `0000` (bản baseline ghi lại hồi tố); các quyết định mới đếm tiếp từ `0001`.

## Lane

| Lane | Ý nghĩa |
|---|---|
| **Open** | PM và các agent có thể làm ngay. Cột: `ID · Title · Priority · Status · Agents` |
| **Awaiting Owner** | Đã làm hoặc đã quyết xong — đang chờ *bạn* commit, deploy, review hoặc quyết định. **Không** phải việc đang mở. Cột: `ID · Title · Waiting on · Detail` |
| **Epics** | Chỉ có ở backlog. Các sáng kiến gồm nhiều ticket, mỗi cái liệt kê ticket con và lane của chúng. Kiểm tra ở đây trước khi mở một ticket riêng cho cùng chủ đề. |
| **Closed** | Đã xong, không cần gì từ bạn |

Chỉ bạn mới được dọn lane Awaiting Owner.

## Một file ticket

Template nằm ở `templates/ticket.md`: template **light** cho việc nhỏ và template **PRD-style** cho việc lớn, nhiều phase. Ticket dùng các dòng header in đậm, không dùng YAML frontmatter:

```markdown
# Backlog 0002: Fix typo on the login page

**Status:** Open
**Priority:** Low
**Surfaces:** app
**Opened:** 2026-10-01
**Reported by:** Owner

## Context

The login heading reads "Sign in to you account".
**Auto-persisted:** Yes — rubric (1 surface / correction / no call / internal)

## Plan

- app: correct the heading copy on the login view.
- Out of scope: any other copy changes.

## Outcome

<!-- filled post-execution -->
- Files changed: `<path:line>`
- Verified via: <build / tests with counts / manual smoke>
- Evidence: <what proved it works>
- Harness delta: <what this taught the system, or "None">
```

## Vòng đời ticket, qua ví dụ

1. **Tìm trước.** Xem Open + Awaiting Owner + Epics trong `STATUS.md`, rồi chạy `grep -ril login backlog/ bugs/`. Có ticket liên quan → mở rộng nó hoặc thêm một phase; đừng mở thêm một ticket riêng cho cùng chủ đề.
2. **Mở.** Viết `backlog/0002-fix-login-typo.md` từ template; thêm một dòng vào **Open** trong `backlog/STATUS.md` trong cùng một lần thay đổi.
3. **Làm.** PM giao việc với đường dẫn file + nội dung làm spec. Khi ticket chưa xong mà scope thay đổi, hãy **viết lại** các phần liên quan ngay tại chỗ — không thêm các mục "Amendment rev 2".
4. **Đóng.** Điền **Outcome** với bằng chứng và harness delta, đặt `**Status:** Done` rồi chuyển sang **Closed** — hoặc nếu cần bạn commit/deploy thì đặt `**Status:** Awaiting Owner` và chuyển sang lane đó.
5. **Đóng băng.** Ticket đã Done là bản ghi bất biến. Việc mới có liên quan thì mở ticket mới.

## Epic

Khi một sáng kiến trải qua nhiều ticket, thêm một mục dưới `## Epics` trong `backlog/STATUS.md` liệt kê mọi ticket con và lane của chúng, và ghi `**Epic:** <name>` trong từng ticket con. Việc mới có liên quan thì đưa vào Epic dưới dạng một phase.

<!-- TODO(owner): the starter has no example Epic entry, so its exact shape in STATUS.md is up to you. Add an example here once you settle on one. -->

## Quyết định (ADR)

Các lựa chọn mang tính xuyên suốt — mô hình vận hành, convention cho agent, phân quyền, chính sách công cụ — được ghi thành ADR trong `decisions/`, dùng template trong `decisions/README.md` (cũng có ở `templates/adr.md`). Ghi lại lựa chọn **và** lý do. Khi một quyết định bị đảo ngược, đánh dấu ADR cũ là `Superseded by NNNN` thay vì xoá, và thêm ADR mới vào index trong `decisions/README.md`.

Những câu hỏi chưa quyết thì ghi vào `decisions/CANDIDATES.md` — khi đã có kết luận thì nâng lên thành ADR có số.

## Đặt tên

`kebab-case` cho file và slug; `ALL_CAPS` cho các file index (`STATUS.md`, `CANDIDATES.md`). (ADR 0000.)
