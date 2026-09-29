🌐 [[English|Quickstart]] · **Tiếng Việt**

# Quickstart

Từ template đến ticket đầu tiên được đóng. Bạn cần `git`, **Node.js 18 trở lên** (để chạy generator), và ít nhất một trong các công cụ Claude Code, Codex hoặc Antigravity.

```bash
node --version   # v18.0.0 or higher
```

## 1. Khởi tạo workspace repo

Bấm **[Use this template](https://github.com/ogamic/harness-starter-git-based/generate)** trên GitHub để tạo workspace repo của bạn, rồi clone về máy:

```bash
git clone <your-workspace-repo-url> my-workspace
cd my-workspace/management
```

Hoặc clone trực tiếp starter:

```bash
git clone https://github.com/ogamic/harness-starter-git-based.git my-workspace
cd my-workspace
git remote set-url origin <your-repo-url>   # so your first push doesn't target ogamic
cd management
```

## 2. Khởi chạy agent trong `management/`

Luôn khởi chạy coding agent **từ thư mục `management/`**, không phải từ thư mục gốc của repo. Đây là hub, nơi PM agent làm việc, và cũng là nơi mỗi harness tìm thấy cấu hình riêng của nó:

- **Claude Code** đọc `CLAUDE.md` (file này import `AGENTS.md`) và nạp sub-agent từ `.claude/agents/`.
- **Codex** đọc `AGENTS.md` và nạp custom agent từ `.codex/agents/`.
- **Antigravity** đọc `AGENTS.md` và nạp role cùng skill từ `.agents/skills/`.

Chi tiết: [[Thiết lập harness|Harness-Setup-vi]].

Tuỳ chọn: kiểm tra xem config được sinh ra có đồng bộ hoàn toàn với nguồn hay không:

```bash
node scripts/sync-agents.mjs --check
# agent config is in sync.
```

## 3. Cuộc trò chuyện đầu tiên

Agent chính là **PM** (Project Manager) của bạn. Nó không viết code; nó lo scope và giao việc. Bạn hãy thử nhắn:

> Read AGENTS.md and pm-playbook.md, then show me what's on the board.

(Bạn nhắn bằng tiếng Việt cũng hoàn toàn được: "Đọc AGENTS.md và pm-playbook.md, rồi cho mình xem trên board đang có gì.")

Nó sẽ dẫn bạn đến `backlog/STATUS.md`, nơi có sẵn một ticket ví dụ: `0001-example-settings-screen.md`. Ticket này chỉ nhằm mục đích minh hoạ format — hãy xoá nó (cùng dòng tương ứng trong `STATUS.md`) khi bạn bắt đầu tạo ticket thật đầu tiên.

Trước khi bắt tay vào dự án thật, hãy thay thế hoặc xoá các thư mục stub ví dụ trong `../projects/` — xem [[Thêm một sub-project|Adding-a-Sub-project-vi]].

## 4. Ticket đầu tiên, từ đầu đến cuối

Giả sử bạn có web client trong `projects/app` và muốn sửa một lỗi chính tả trên trang đăng nhập.

**Nêu yêu cầu.**

> The login page says "Sign in to you account". Fix the typo.

**PM mở ticket** (thường bằng cách gọi [[skill ticket-new|Skills-vi]]):

1. Tra cứu trong `backlog/STATUS.md` và grep `backlog/ bugs/` xem đã có ticket liên quan hay chưa.
2. Lấy mã ID tiếp theo trực tiếp từ thư mục, không phụ thuộc vào `STATUS.md`:
   ```bash
   ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1
   ```
3. Đánh giá qua autonomy rubric với 4 tín hiệu. Việc sửa một lỗi chính tả trên một mảng đơn lẻ thuộc dạng correction (sửa lỗi nhỏ), không đòi hỏi quyết định sản phẩm và không ảnh hưởng đến contract, vì vậy agent có thể bắt tay vào làm ngay mà không cần xin ý kiến bạn.
4. Tạo file `backlog/0002-fix-login-typo.md` với dòng `Auto-persisted: rubric (1 surface / correction / no call / internal)` trong phần Context, sau đó thêm một dòng vào lane **Open** của `STATUS.md`.

**PM ủy quyền thực thi** cho sub-agent `app`, chuyển đường dẫn và nội dung file ticket làm bản spec. Sub-agent chỉ được phép thao tác trong phạm vi `../projects/app` và báo cáo kết quả theo đúng định dạng quy định tại `projects/app/documents/response-format.md`.

**PM nghiệm thu và đóng ticket** ([[skill ticket-close|Skills-vi]]): đối soát theo tiêu chuẩn bằng chứng (build pass kèm tên công cụ, test pass kèm số lượng, hành vi được quan sát ở nơi nó chạy), điền kết quả vào mục **Outcome** kèm **Harness delta**, đặt `**Status:** Awaiting Owner` rồi chuyển dòng sang lane **Awaiting Owner**, vì thay đổi code vẫn cần bạn review và commit.

**Bạn commit, rồi đóng ticket.** Review thay đổi và commit; board là file thuần, nên ticket, `STATUS.md` và thay đổi code cùng nằm trong một lần commit. Sau đó đặt `**Status:** Done` và chuyển dòng sang **Closed** (hoặc nhờ PM làm).

Những đầu việc quy mô lớn hơn — tính năng mới, phạm vi trải rộng trên nhiều mảng, cần bạn quyết định giữa hai phương án ("A hay B?"), hoặc thay đổi các contract mà hệ thống khác đang phụ thuộc — sẽ không vượt qua rubric tự quyết. Khi đó, PM sẽ lập kế hoạch chi tiết và chờ sự phê duyệt từ bạn. Xem thêm tại [[PM Playbook thực chiến|PM-Playbook-in-Practice-vi]].

## Tiếp theo

- [[File board|The-File-Board-vi]] — lane, đánh số và vòng đời ticket
- [[Thiết lập harness|Harness-Setup-vi]] — chạy nhiều công cụ cùng lúc
