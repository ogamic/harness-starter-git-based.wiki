🌐 [[English|Troubleshooting-FAQ]] · **Tiếng Việt**

# Xử lý sự cố & FAQ

## "Stale generated files — run `node scripts/sync-agents.mjs`"

`--check` phát hiện config được sinh ra không còn khớp với nguồn — ai đó đã sửa `agents/`, `skills/` hoặc manifest mà chưa chạy lại generator, hoặc đã sửa tay một file được sinh ra.

```bash
cd management
node scripts/sync-agents.mjs
git add agents/ skills/ .claude/ .codex/ .agents/
```

Nếu file bị lệch là do sửa tay trong `.claude/`, `.codex/` hoặc `.agents/`, hãy chuyển thay đổi đó vào nguồn trước — lần sync sẽ ghi đè nó.

## "… is N chars — Antigravity caps rules files at 12000"

Một role hoặc skill quá dài với Antigravity. Generator dừng lại thay vì sinh ra một file mà Antigravity sẽ cắt cụt. Chuyển phần chi tiết sang một tài liệu được link tới (với surface agent là `documents/` của sub-project) rồi chạy lại. Cắt bớt cho vừa mà làm rơi quy tắc thì agent sẽ làm việc thiếu quy tắc đó mà không ai biết.

Generator không đo `AGENTS.md` — hãy kiểm tra bằng `wc -c AGENTS.md`.

## "contains ''' — cannot emit as a TOML literal string"

Nội dung hoặc description của một role có ba dấu nháy đơn liền nhau. Agent của Codex được ghi dưới dạng TOML literal string, vốn không chứa được `'''`. Viết lại dòng đó.

## Agent đã đổi tên hoặc đã xoá vẫn hiện trong Antigravity

Generator chỉ dọn file mồ côi trong `.claude/agents/` và `.codex/agents/`. Thư mục cũ thì xoá tay:

```bash
rm -r .agents/skills/<old-name>
```

Tương tự với skill bạn đã bỏ khỏi manifest: xoá thư mục của nó trong `.claude/skills/`, `.codex/skills/` và `.agents/skills/`. `--check` không phát hiện những file sót lại này.

## Chỉnh sửa của mình trong `.claude/agents/…` biến mất

File được sinh ra bị ghi đè sau mỗi lần sync. Hãy sửa `agents/<name>.md` (nội dung) hoặc `agents/manifest.json` (description, các tuỳ chỉnh `claude`/`codex`).

## Agent sửa code ngay từ hub

PM không bao giờ được viết code triển khai. Nguyên nhân thường gặp:

- **Bạn khởi chạy từ thư mục gốc**, không phải `management/`, nên harness không nạp `AGENTS.md` / `CLAUDE.md`. Khởi chạy lại từ `management/`.
- **Yêu cầu nghe như "cứ làm luôn đi".** Yêu cầu rõ ràng là mở ticket và giao việc, và chỉ cho nó quy tắc trong `AGENTS.md`.
- **Chưa có sub-agent nào sở hữu thư mục đó.** Thêm một cái — xem [[Thêm một sub-project|Adding-a-Sub-project-vi]].

Nếu code đã bị sửa, hãy review hoặc revert, rồi ghi một harness delta để bài học được đưa vào playbook.

## `STATUS.md` không khớp với các file ticket

Chuyện bình thường — nó được cập nhật bằng tay. Chạy [[skill board-doctor|Skills-vi]]. Skill này dựng lại index từ thư mục, giữ nguyên các ghi chú `Agents` / `Waiting on` / `Detail` của bạn, và không bao giờ sửa nội dung ticket.

## Hai ticket trùng số

Ai đó đã lấy ID tiếp theo từ `STATUS.md` thay vì từ thư mục. `board-doctor` sẽ báo các chỗ trùng; bạn quyết định file nào đổi số (đổi tên file và sửa dòng STATUS tương ứng). Từ giờ, dùng:

```bash
ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1
```

## Lệnh lấy ID tiếp theo trả về `STATUS.md`

Bạn thiếu `grep`. `STATUS.md` được sắp xếp sau các file có số, nên `ls | sort | tail -1` trả về nó. Dùng lệnh ở trên.

## PM đã bắt đầu một việc mà mình tưởng nó sẽ hỏi trước

Xem phần Context của ticket, tìm dòng `Auto-persisted: rubric (…)` — đó là kết luận rubric mà nó dựa vào. Nếu kết luận sai, sửa ticket và ghi harness delta; nếu chính rubric đang quá lỏng so với bạn, siết lại cột Auto trong `pm-playbook.md`.

## Sub-agent báo "xong" mà không có bằng chứng

Tiêu chuẩn bằng chứng yêu cầu số lượng test, tên công cụ build, và hành vi được quan sát. Chạy [[skill ticket-close|Skills-vi]] — nó từ chối đóng nếu thiếu. Kiểm tra luôn `documents/response-format.md` của sub-project có yêu cầu những bằng chứng đó không.

## Hai công cụ giành nhau cùng một file

Đừng chạy hai harness trên cùng một bản checkout một lúc. Cho mỗi cái một `git worktree` riêng — xem [[Thiết lập harness|Harness-Setup-vi]].

## Hook Claude Code của mình không chạy trên Codex hay Antigravity

Đúng vậy — hook và permission deny-list chỉ có ở Claude Code. Thứ gì cần đúng ở mọi nơi thì phải nằm trong prompt (scope fence, cổng kiểm soát của `ops`) hoặc ở sự đồng ý rõ ràng của bạn. Với các harness khác, những kiểm tra kiểu hook phải chạy tay.

## Muốn agent ghi nhớ điều gì thì để ở đâu?

Trên board — một ticket, một ADR trong `decisions/`, hoặc `documents/` của một sub-project. Không để trong `~/.claude`, `~/.codex` hay `~/.gemini`; những chỗ đó chỉ riêng một harness thấy và không có version.
