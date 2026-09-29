🌐 [[English|Adding-a-Sub-project]] · **Tiếng Việt**

# Thêm một sub-project

`projects/api`, `projects/app`, `projects/android` và `projects/ios` là các **stub ví dụ**. Cứ giữ chúng trong lúc làm quen với cách tổ chức, rồi thay bằng code của bạn — hoặc xoá đi.

Một sub-project gồm ba phần: **thư mục code** cùng `documents/` của nó, một **file role**, và một **mục trong manifest**. Trong ví dụ dưới đây, mảng mới tên là `worker`.

## 1. Tạo thư mục project và tài liệu

```
projects/worker/
├── README.md                         what it is, stack, which agent owns it
└── documents/
    ├── architecture/01-overview.md   how it's built
    ├── coding-conventions.md         naming, layout, error handling, testing
    └── response-format.md            how its agent reports back to the PM
```

Chép cấu trúc từ một stub có sẵn (`projects/api/` là điểm khởi đầu tốt) rồi điền các quy tắc thật. `documents/` là **luật** của sub-agent: nó đọc các file này trước, và dừng lại khi có mâu thuẫn với ticket thay vì tự ứng biến.

- **`architecture/01-overview.md`** — các lớp, data model, mọi thứ mà một quyết định kiến trúc phụ thuộc vào. Các stub kết thúc bằng dòng `Last updated:`; cập nhật nó trong cùng lần sửa.
- **`coding-conventions.md`** — các quy tắc agent phải tuân theo, viết dưới dạng quy tắc.
- **`response-format.md`** — định dạng chính xác cho message cuối cùng của agent. Stub `api` (`projects/api/documents/response-format.md`) dùng:

  ```
  Ticket: <backlog/NNNN-slug.md>
  Status: done | blocked | needs-decision
  Changed: <path:line>, <path:line>
  Verified: <tests: N passed / build: green (tool) / request: <method path → status>>
  Evidence: <the concrete proof — test output summary, boot log line, response body>
  Notes: <gotchas, follow-ups, or a decision the PM must make>
  Harness delta: <what this taught the system, or "None">
  ```

  Các stub còn lại điều chỉnh dòng `Verified` theo mảng của mình (stub `app` yêu cầu smoke test trên dev server và kiểm tra DOM render; `android` và `ios` yêu cầu ghi lại những gì quan sát được trên thiết bị).

Code của bạn có thể nằm ngay trong thư mục này, hoặc thư mục này là một repo riêng — README gợi ý giữ mỗi sub-project thật thành một repo riêng.

<!-- TODO(owner): say how you recommend nesting a separate repo here (submodule, gitignored clone, sibling checkout). The starter doesn't prescribe one. -->

## 2. Viết file role

Tạo `management/agents/worker.md` — chỉ văn bản, **không có YAML frontmatter**. Dựa trên `management/templates/agent.md` hoặc một role có sẵn như `agents/api.md`. Một file role tốt gồm:

- **Quyền sở hữu:** "You own `../projects/worker` and nothing else."
- **Mảng của bạn:** stack, và "`../projects/worker/documents/` is your law."
- **Đọc khi cần:** một bảng dạng *khi sắp làm X → đọc file Y*.
- **Cách làm việc:** đường dẫn + nội dung ticket là spec; những gì nằm ngoài scope thì báo lại cho PM; contract thì báo lên, không bao giờ âm thầm thay đổi.
- **Tiêu chuẩn xác minh:** build pass kèm tên công cụ, test kèm số lượng, hành vi được quan sát ở nơi nó chạy.
- **Scope fence:** chỉ đụng vào `../projects/worker`; không chạy lệnh git trừ khi PM yêu cầu.

Giữ file dưới **12.000 ký tự** một khoảng thoải mái — giới hạn của Antigravity. Phần chi tiết thì đưa vào `documents/`.

## 3. Đăng ký trong manifest

Thêm một mục vào mảng `agents` trong `management/agents/manifest.json`:

```json
{
  "name": "worker",
  "description": "Use this agent for the background worker at ../projects/worker — <stack>. Owns <what>. Do NOT use for the backend (api), the web client (app), the hub, or the board.",
  "codex": {
    "model_reasoning_effort": "high",
    "sandbox_mode": "workspace-write"
  }
}
```

- `name` phải khớp với tên file `agents/worker.md`.
- `description` là thứ mọi harness dùng để **định tuyến** việc tới agent này — ghi rõ nó sở hữu gì và *không* được dùng cho việc gì.
- Có thể thêm object `claude` với `tools` và `model`; bỏ key nào thì key đó dùng mặc định của harness.
- Surface agent dùng `sandbox_mode: "workspace-write"`. Chỉ `ops` được `danger-full-access`.

Nhớ cập nhật dòng "Do NOT use for…" của các agent khác và bảng surface trong `AGENTS.md` để việc định tuyến không bị nhập nhằng.

## 4. Sync lại

```bash
cd management
node scripts/sync-agents.mjs
```

Bạn sẽ thấy `wrote .claude/agents/worker.md`, `wrote .codex/agents/worker.toml` và `wrote .agents/skills/worker/SKILL.md`. Sau đó:

```bash
node scripts/sync-agents.mjs --check
```

## 5. Commit nguồn và output cùng lúc

```bash
git add ../projects/worker agents/ .claude/ .codex/ .agents/ AGENTS.md
git commit -m "Add worker sub-project and agent"
```

## Xoá hoặc đổi tên một stub

Xoá hoặc đổi tên `agents/<name>.md`, cập nhật manifest, rồi chạy lại generator. Nó sẽ dọn `.claude/agents/<name>.md` và `.codex/agents/<name>.toml` bị mồ côi.

**Nhưng** nó không dọn `.agents/skills/<name>/` — thư mục này bạn phải xoá tay:

```bash
rm -r .agents/skills/<old-name>
```

Đồng thời bỏ stub đó khỏi các bảng trong `AGENTS.md` và `pm-playbook.md`, và khỏi phần "Do NOT use for…" trong description của các agent khác.
