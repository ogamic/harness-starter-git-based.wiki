🌐 [[English|Home]] · **Tiếng Việt**

# Gangline — starter template trên nền Git

> Many harnesses. One line.
>
> *Nhiều harness, chung một sợi dây kéo.*

## Vấn đề

Coding agent làm tốt việc ngay trước mắt. Thứ hay hỏng là mọi thứ xung quanh việc đó:

- Ba tuần sau quay lại, không ai (cả bạn lẫn agent) nhớ vì sao nó được làm theo cách này.
- Bạn nhờ agent lên kế hoạch. Nó sửa luôn cả code, bỏ qua convention mà phần code đó vẫn theo.
- Một agent tự quyết một việc lẽ ra phải để bạn quyết.
- Agent báo xong. Không có gì chứng minh điều đó.
- Setup Claude Code và setup Codex của bạn lặng lẽ nói hai điều khác nhau.

Đó là vấn đề của một team, và chúng xuất hiện ngay từ ngày đầu, kể cả khi bạn làm một mình: bạn của ba tuần sau là một đồng đội không có trí nhớ.

## Gangline là gì

Trong môn đua xe chó kéo, harness giúp chú chó kéo được; *gangline*, cùng người lái giữ nó, quyết định cả đàn đi về đâu. Gangline áp dụng ý đó cho việc làm phần mềm: harness của bạn (Claude Code, Codex, Antigravity) lo chạy agent, kể cả sub-agent, còn Gangline là cách vận hành và phần ghi chép bao quanh các agent đó. Một PM agent lên kế hoạch và giao việc, mỗi phần của codebase có một sub-agent phụ trách, bạn giữ những quyết định thuộc về bạn, và mọi ticket, quyết định, kết quả nằm ngay trong repo. Mỗi vai trò được sinh thành sub-agent của từng công cụ (Antigravity thì thành skill), nên đổi công cụ hay đóng phiên thì team vẫn còn nguyên.

Starter này cung cấp lớp vận hành đó hoàn toàn bằng file thuần trong Git repo:

- **Một PM agent không bao giờ viết code.** Bạn chỉ làm việc với một agent duy nhất. Nó làm rõ yêu cầu, bóc tách ticket và giao việc cho sub-agent từng mảng.
- **Phân quyền như sơ đồ tổ chức.** Mỗi sub-agent sở hữu một thư mục. Ranh giới tự quyết — việc gì agent được tự làm, việc gì phải xin ý kiến bạn — được quy định rõ trong autonomy rubric ở trang [[PM Playbook thực chiến|PM-Playbook-in-Practice-vi]].
- **Board chỉ là các file.** Ticket, bug và quyết định (ADR) là các file Markdown được đánh số, index qua file `STATUS.md`. Không database, không service ngoài, không tài khoản.
- **Một định nghĩa cho mọi coding agent.** Role và skill viết một lần; chạy một lệnh `node management/scripts/sync-agents.mjs` là sinh ra config cho Claude Code, Codex và Antigravity.

## Starter này dành cho ai

**Một người, một máy.** Board dạng file được giữ đơn giản có chủ đích: `git` là toàn bộ backend và `STATUS.md` được cập nhật bằng tay (nên có lúc trễ).

Nếu chuẩn bị có **team** — thêm người, nhiều agent chạy song song, hoặc cần phân quyền — thì board dạng file sẽ dần quá tải. Khi đó có **Musher**, phiên bản cho đội nhóm đang thử nghiệm. Còn starter dựa trên Git này hoàn toàn miễn phí, mã nguồn mở, và đủ dùng cho nhu cầu độc lập. Xem [[Nâng cấp lên Musher|Graduating-to-Musher-vi]].

## Bản đồ trang

| Trang | Đọc khi… |
|---|---|
| [[Quickstart|Quickstart-vi]] | Bạn muốn đi từ template đến ticket đầu tiên được đóng |
| [[Thiết lập harness|Harness-Setup-vi]] | Bạn dùng Claude Code, Codex hoặc Antigravity (hoặc nhiều hơn một) |
| [[File board|The-File-Board-vi]] | Bạn muốn hiểu `backlog/`, `bugs/`, `decisions/` và `STATUS.md` liên kết với nhau thế nào |
| [[PM Playbook thực chiến|PM-Playbook-in-Practice-vi]] | Bạn muốn xem flow, rubric và tiêu chuẩn bằng chứng được áp dụng vào một ticket thật |
| [[Skills|Skills-vi]] | Bạn muốn biết `ticket-new`, `ticket-close`, `board-doctor` và `ingest` làm gì |
| [[Thêm một sub-project|Adding-a-Sub-project-vi]] | Bạn đang thay các stub ví dụ bằng code của mình |
| [[Xử lý sự cố & FAQ|Troubleshooting-FAQ-vi]] | Có gì đó bị lệch, bị lỗi hoặc khiến bạn bất ngờ |
| [[Nâng cấp lên Musher|Graduating-to-Musher-vi]] | File board bắt đầu quá tải |

## Toàn cảnh repo

```
management/   ← the hub: launch your coding agent HERE
  AGENTS.md         the operating contract (every harness reads it)
  CLAUDE.md         one line: imports AGENTS.md for Claude Code
  pm-playbook.md    flow, autonomy rubric, evidence bar
  agents/           role prompts + manifest.json      ┐ source —
  skills/           procedures the PM runs            │ edit these
  scripts/          sync-agents.mjs (the generator)   ┘
  templates/        ticket, ADR and agent skeletons
  backlog/ bugs/ decisions/    the board
  .claude/ .codex/ .agents/    generated — committed, never hand-edited
projects/     ← example sub-projects: api, app, android, ios
```

`management/` là hub, nơi bạn khởi chạy coding agent. `agents/`, `skills/` và `scripts/` là nguồn bạn sửa; `.claude/`, `.codex/`, `.agents/` là file được sinh ra — có commit, nhưng không bao giờ sửa tay.

## Tác giả

Mình là **Kevin Nguyen**, kỹ sư phần mềm và founder tại Hà Nội. Mình tự làm các sản phẩm AI từ đầu đến cuối (backend, web, mobile native, hạ tầng), tập trung vào những hệ thống tự tích lũy theo thời gian: event-driven engine, feedback loop, agentic pipeline. Mình xây Gangline bằng cách chỉ đạo Claude Code, và dùng chính mô hình này để quản lý sản phẩm của mình.
Mình viết bằng tiếng Việt tại **[hikevin.me](https://hikevin.me)** về phần việc khi làm phần mềm thật với AI, phần bắt đầu sau bản demo. GitHub: [@bangnguyenanh](https://github.com/bangnguyenanh).
