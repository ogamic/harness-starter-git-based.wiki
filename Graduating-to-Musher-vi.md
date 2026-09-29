🌐 [[English|Graduating-to-Musher]] · **Tiếng Việt**

# Nâng cấp lên Musher

Gangline dựa trên git này là bản **miễn phí, mở hoàn toàn**, và được làm cho **một người trên một máy**. Giới hạn của nó nằm ở cấu trúc, và lộ ra khi bắt đầu có team.

## Dấu hiệu file board không còn đủ

- `STATUS.md` liên tục trễ so với các file ticket, và bắt đầu có ID bị trùng.
- Hai người — hoặc hai agent chạy song song — cùng sửa một lane và đụng nhau.
- Thành viên không dùng git thì không đọc được, cũng không cập nhật được board.
- Bạn cần phân quyền, hoặc cần biết ai đã làm gì.

`decisions/CANDIDATES.md` có sẵn đúng câu hỏi này làm mục ví dụ. Khi dấu hiệu xuất hiện, hãy chốt nó thành một ADR.

## Musher: phiên bản cho đội nhóm, đang thử nghiệm

**Musher** là phiên bản cho đội nhóm của Gangline, hiện vẫn đang thử nghiệm. Ý tưởng là giữ nguyên mô hình vận hành, nhưng đặt board ở một nơi dùng chung để cả team — kể cả người không dùng git — cùng làm việc.

<!-- TODO(owner): add a link (waitlist, repo or site) when you want people to follow Musher. Keep this page free of Musher commands, setup or data-migration steps until those are public. -->

## Những gì giữ nguyên

Chuyển sang board cho team chỉ nhằm đổi **nơi board nằm**, không đổi cách bạn làm việc:

- **PM không bao giờ viết code**; sub-agent mới là bên làm.
- **Playbook**: flow, autonomy rubric, brief giao việc, tiêu chuẩn bằng chứng, harness delta.
- **Template** và cấu trúc ticket.
- **Sub-agent**, các file role của chúng, và `sync-agents.mjs` sinh config cho mọi harness.
- **`documents/`** của từng sub-project vẫn là luật cho agent của nó.

Trước khi tới lúc đó, file board là toàn bộ hệ thống, và không có gì trong starter này phụ thuộc vào Musher.
