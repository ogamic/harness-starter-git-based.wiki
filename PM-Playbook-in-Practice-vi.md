🌐 [[English|PM-Playbook-in-Practice]] · **Tiếng Việt**

# PM Playbook thực chiến

Toàn bộ quy tắc nằm trong `management/pm-playbook.md`. Trang này cho thấy chúng được áp dụng ra sao. Playbook là một ví dụ tham khảo: bạn có thể chỉnh rubric theo mức chấp nhận rủi ro của mình, nhưng việc đổi nó là một lần sửa chính sách có chủ đích, không phải chuyện tiện tay.

## Ai làm gì

- **Owner (bạn)** — người chịu trách nhiệm. Bạn duyệt quyết định sản phẩm, việc chấp nhận quyết định, thay đổi contract, và mọi hành động không thể đảo ngược.
- **PM agent** — agent bạn khởi chạy trong `management/`. Trao đổi ý định, lo scope, viết ticket, giao việc, ghi lại kết quả. **Không bao giờ viết code triển khai.**
- **Sub-agent** — mỗi mảng một agent (`api`, `app`, `android`, `ios` trong starter), mỗi agent bị giới hạn trong thư mục của mình. Thêm `ops`, agent duy nhất được đụng tới những gì public ra bên ngoài.

**Vì sao PM không viết code:** convention của từng mảng nằm cùng sub-agent và `documents/` của mảng đó. PM mà tự sửa code là bỏ qua hết những convention này.

## Flow

```
Intent → discuss → plan
  → search the board (extend, don't duplicate)
  → autonomy rubric: all four Auto?  yes → persist + delegate, report "started"
                                     no  → you approve the plan first
  → write the ticket file + STATUS.md row
  → delegate (the brief IS the ticket)
  → sub-agent returns evidence as data
  → PM logs Outcome in the ticket, moves the lane
  → short report to you
```

## Autonomy rubric

PM chỉ tự lưu ticket và bắt đầu làm khi **cả bốn** tín hiệu đều là Auto:

| Tín hiệu | Auto | Hỏi |
|---|---|---|
| Phạm vi ảnh hưởng | 1 mảng / 1 sub-agent | Nhiều mảng |
| Loại thay đổi | Correction (sửa lỗi, chính tả, sửa tài liệu, revert) | Addition (tính năng, endpoint, màn hình mới) |
| Quyết định sản phẩm | Không có — chỉ một đáp án rõ ràng | Bất kỳ câu hỏi "A hay B?" nào |
| Contract | Chỉ nội bộ | Bất cứ thứ gì bên dùng phụ thuộc vào: shape của API, phân quyền, flag CLI, DB schema, URL công khai |

Mọi thứ đụng tới deploy public, DNS hay registry thì **không bao giờ** tự động. Đó là cổng kiểm soát của `ops`, cần bạn đồng ý rõ ràng cho đúng hành động đó.

Ticket được tự lưu sẽ ghi dòng rubric cho phép nó trong phần Context: `Auto-persisted: rubric (1 surface / correction / no call / internal)`. Sau đó bạn vẫn có thể điều chỉnh bằng cách sửa ticket.

## Brief giao việc

Một brief tốt giúp sub-agent tự đủ ngữ cảnh để làm:

1. **Ticket** — đường dẫn và nội dung của nó là spec. Dán phần nội dung liên quan vào.
2. **Ràng buộc, ghi rõ là ràng buộc** — contract phải tuân thủ, các field không được đổi shape.
3. **Scope fence** — thư mục nào là của nó; không chạy lệnh git trừ khi được yêu cầu.
4. **Tiêu chuẩn xác minh**, kèm câu: "your final message is data for the PM, not prose for the user."

## Tiêu chuẩn bằng chứng

"Xong" nghĩa là có bằng chứng trong phần **Outcome** của ticket:

- Test pass **kèm số lượng**; build pass **kèm tên công cụ**.
- Hành vi được quan sát ở nơi nó chạy: smoke test trên dev server, chạy thử binary, kiểm tra DOM render, một request thật.
- Việc gì kiểm tra nhanh được thì PM tự kiểm tra lại, thay vì chỉ chuyển lời agent.

Mỗi lần đóng ticket cũng phải trả lời **Harness delta**: ticket này dạy hệ thống điều gì? Trả lời "None" cũng được; để trống thì không. Nếu có bài học, PM xử lý ngay: sửa playbook, viết ADR, hoặc mở ticket mới.

## Ví dụ: một Addition cần bạn đồng ý

**Bạn:** "Người dùng cần export được dữ liệu của họ ra CSV."

**PM — tìm kiếm:** xem `backlog/STATUS.md`, chạy `grep -ril export backlog/ bugs/`. Không có gì liên quan.

**PM — rubric:**

| Tín hiệu | Kết luận |
|---|---|
| Phạm vi ảnh hưởng | `api` (endpoint mới) + `app` (nút bấm) → **Hỏi** |
| Loại thay đổi | Tính năng mới → **Hỏi** |
| Quyết định sản phẩm | Những field nào? Mọi người dùng hay chỉ admin? → **Hỏi** |
| Contract | Endpoint mới + response shape mới → **Hỏi** |

**PM — gửi bạn:** một kế hoạch ngắn: ticket dạng PRD, Phase 1 `api` thêm endpoint export, Phase 2 `app` thêm nút; các câu hỏi còn mở (field nào, ai được export); và một mục `## Contract` chốt endpoint cùng response shape trước khi agent nào bắt tay vào làm.

**Bạn:** trả lời các câu hỏi và đồng ý.

**PM — lưu ticket:** `ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1` → `0002`, nên nó viết `backlog/0003-csv-data-export.md` và thêm vào **Open**. (Nếu việc này nở ra thành nhiều ticket, nó sẽ thành một Epic.)

**PM — giao Phase 1** cho `api`:

> Ticket `backlog/0003-csv-data-export.md`, Phase 1. [body pasted]. The response shape in `## Contract` is fixed — flag, don't change it. Touch only `../projects/api`. No git. Verification: build with the tool named, tests with counts, a real request against the running server. Your final message is data for the PM, in the shape of `documents/response-format.md`.

**`api` trả về:**

```
Ticket: backlog/0003-csv-data-export.md
Status: done
Changed: <path:line>, <path:line>
Verified: tests: <N> passed / build: green (tsc) / request: GET <path> → 200
Evidence: <test summary, response headers and first rows>
Notes: none
Harness delta: None
```

**PM:** ghi Phase 1 vào Outcome của ticket, rồi giao Phase 2 cho `app` theo cùng contract. Khi cả hai phase đạt tiêu chuẩn bằng chứng, ticket chuyển sang **Awaiting Owner** để bạn review và commit, rồi sang **Closed**.

## Những việc PM *không* làm

- Viết code triển khai.
- Tự quyết scope cho bất kỳ việc gì không qua rubric.
- Tiện tay sửa luôn những lỗi phát hiện giữa chừng. Những việc đó thành ticket mới (rubric sẽ quyết định có cần bạn đồng ý hay không).
