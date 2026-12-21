# Hướng dẫn sử dụng .learn

Áp dụng cho Workflow / Roadmap / Schema 1.0.0. Đây là hướng dẫn dành cho người học; quy tắc thực thi của Agent nằm trong `AGENTS.md` và `core/`.

## 1. Cài đặt lần đầu

1. Giải nén ZIP vào thư mục học tập, ví dụ `D:\Projects\Learning`.
2. Kiểm tra thư mục `.learn` xuất hiện trực tiếp bên trong Learning (không lồng thêm một cấp ZIP).
3. Mở Learning bằng VSCode (File > Open Folder). Cài hoặc mở Agent có quyền đọc/ghi file trong workspace.
4. Mở Agent Chat và gửi:

```text
Read .learn/AGENTS.md and follow its workflow.
INIT
```

5. Trả lời các câu hỏi chẩn đoán và xác nhận thông tin được lưu vào `workspace/PROFILE.md`. Không cần khởi tạo lại mỗi khi đổi Agent.

Ví dụ bố trí:

```text
Learning/
├── .learn/
├── html-profile/
└── todo-app/
```

## 2. Quy trình học hằng ngày

| Bước | Lệnh gửi Agent | Việc bạn làm |
|---|---|---|
| 1 | `CONTINUE` | Xem bài hiện tại và việc tiếp theo |
| 2 | `START` (nếu chưa có bài đang học) | Bắt đầu bài đủ điều kiện |
| 3 | `LESSON` | Đọc lý thuyết trong LESSON.md |
| 4 | `EXERCISE` | Đọc đề và tự tạo project |
| 5 | `CHECK "D:\Projects\Learning\todo-app"` | Gửi đường dẫn project thực tế |
| 6 | `RECHECK` | Tự sửa lỗi rồi yêu cầu kiểm tra lại |
| 7 | `QUIZ` | Đọc câu hỏi, tự trả lời trong ANSWERS.md |
| 8 | `GRADE` | Đọc điểm và nhận xét |
| 9 | `NEXT` | Yêu cầu chuyển bài nếu đạt mastery gate |
| 10 | `END` | Lưu phiên học trước khi nghỉ |

Nếu đang học dở, không dùng START để tạo lại bài. CONTINUE sẽ đọc trạng thái đã lưu. Không tạo lại QUIZ khi đang trả lời một attempt; yêu cầu Agent giữ nguyên câu hỏi hoặc lưu attempt cũ trước.

## 3. File nào cần mở?

Các đường dẫn dưới đây tính từ `.learn/`.

| File | Người sử dụng | Mục đích |
|---|---|---|
| `roadmap/INDEX.md` | Cả hai | Xem lộ trình tổng thể |
| `roadmap/00-foundations.md` đến `10-production.md` | Cả hai | Danh sách chủ đề từng giai đoạn |
| `workspace/PROFILE.md` | Cả hai | Mục tiêu, nền tảng và sở thích học |
| `workspace/STATUS.md` | Agent cập nhật | Bài hiện tại, revision, trạng thái, bước tiếp |
| `workspace/PROGRESS.md` | Agent cập nhật | Tiến độ các bài |
| `workspace/SESSION.md` | Agent cập nhật | Ngữ cảnh phiên học |
| `workspace/PROJECTS.md` | Agent cập nhật | Đường dẫn project đã đăng ký |
| `workspace/USER-REQUESTS.md` | Bạn | Yêu cầu thay đổi cách học |
| `workspace/current/LESSON.md` | Bạn đọc | Nội dung bài học |
| `workspace/current/EXERCISE.md` | Bạn đọc | Đề bài và tiêu chí nghiệm thu |
| `workspace/current/QUIZ.md` | Bạn đọc | Câu hỏi kiểm tra |
| `workspace/current/ANSWERS.md` | Bạn viết | Câu trả lời của bạn |
| `workspace/current/HINTS.md` | Bạn đọc | Gợi ý |
| `workspace/current/REVIEW.md` | Agent viết | Kết quả đánh giá |
| `workspace/knowledge/NOTES.md` | Bạn ghi chú | Kiến thức cần nhớ |
| `workspace/knowledge/MISTAKES.md` | Agent cập nhật | Lỗi và lỗ hổng kiến thức |
| `workspace/knowledge/REVIEW-QUEUE.md` | Agent cập nhật | Nội dung cần ôn lại |
| `workspace/history/` | Agent lưu | Lịch sử bài, quiz, bài tập, phiên học |

Không tự sửa điểm, trạng thái MASTERED hoặc revision để bỏ qua điều kiện đánh giá. Lưu file (Ctrl+S) trước khi yêu cầu Agent đọc.

## 4. Ví dụ làm bài thực hành

Gửi `EXERCISE`. Đọc đề trong `workspace/current/EXERCISE.md`, tự tạo project bằng terminal hoặc VSCode, tự viết code. Khi xong, gửi:

```text
CHECK "D:\Projects\Learning\todo-app"
```

Agent kiểm tra tĩnh trước và ghi kết quả vào REVIEW.md. Nếu cần chạy test, Agent phải nêu lệnh dự kiến và hỏi quyền. Bạn tự sửa source, sau đó gửi `RECHECK`. Nếu đường dẫn đổi, gửi CHECK với đường dẫn mới. Nếu project nằm ngoài thư mục VSCode đang mở, thêm project bằng File > Add Folder to Workspace hoặc cấp quyền truy cập phù hợp. Không cấp quyền rộng hơn cần thiết.

## 5. Ví dụ trả lời quiz

Gửi `QUIZ`, mở QUIZ.md và điền ANSWERS.md, giữ nguyên Lesson ID và Attempt ID do Agent cung cấp. Ví dụ nội dung dưới phần Learner answers:

```markdown
### Q1
HTTP là giao thức trao đổi thông điệp giữa client và server.

### Q2
Em chưa chắc về sự khác nhau giữa PUT và PATCH.
```

Dùng đúng ID câu hỏi thực tế. Lưu file rồi gửi `GRADE`. Nếu cần gợi ý trước khi nộp, gửi `HINT Q2`; bài có trợ giúp cần kiểm tra độc lập lại. Không yêu cầu Agent viết câu trả lời thay bạn.

## 6. Tra cứu lệnh

| Lệnh | Tác dụng |
|---|---|
| INIT | Chẩn đoán và thiết lập lần đầu |
| STATUS | Xem tiến độ, không sửa file |
| START [lesson-id] | Bắt đầu bài đủ điều kiện |
| CONTINUE | Tiếp tục phiên hiện tại |
| LESSON | Tạo hoặc giải thích bài hiện tại |
| EXERCISE | Tạo đề thực hành |
| CHECK <path> | Kiểm tra project theo đường dẫn |
| RECHECK | Kiểm tra lại project đã đăng ký |
| QUIZ | Tạo câu hỏi không kèm đáp án |
| GRADE | Chấm ANSWERS.md |
| HINT [question] | Gợi ý từng bước |
| EXPLAIN [topic] | Giải thích chủ đề |
| REVIEW | Ôn nội dung còn yếu |
| NEXT | Yêu cầu chuyển bài |
| END | Lưu phiên học |
| AUDIT | Kiểm tra tính nhất quán, chỉ đọc |
| UPDATE | Đề xuất cập nhật, chưa sửa file |
| MIGRATE | Áp dụng migration đã duyệt sau khi sao lưu |

Đây là lệnh văn bản cho Agent, không phải lệnh PowerShell hay slash command của extension.

## 7. Đổi Agent hoặc mở chat mới

Đóng phiên Agent đang ghi file, lưu các file đang chỉnh sửa, sau đó gửi Agent mới:

```text
Read .learn/AGENTS.md and follow its workflow.
CONTINUE
```

Nếu cần kiểm tra project ngay trong chat mới, thay CONTINUE bằng CHECK và đường dẫn. Không cần gửi lại lịch sử chat. Nếu Agent không đọc được file, yêu cầu báo BLOCKED và kiểm tra quyền truy cập.

## 8. Điều kiện chuyển bài

Mặc định quiz và bài thực hành đều đạt ít nhất 80/100; đáp ứng mọi tiêu chí bắt buộc, không còn lỗi correctness/security mang tính blocking và giải thích độc lập được kiến thức cốt lõi. Agent không tự chuyển bài khi chưa được yêu cầu. Các nội dung yếu được đưa vào lịch ôn 1, 7, 30 ngày khi mở lại workspace (không có tác vụ chạy nền).

## 9. Cập nhật roadmap hoặc workflow

1. Sao lưu toàn bộ `.learn/` hoặc tạo Git commit riêng (không lưu secrets).
2. Gửi `UPDATE` kèm yêu cầu, ví dụ thêm chuyên đề browser performance.
3. Xem kế hoạch, thay đổi phiên bản, tác động đến lesson ID và tiến độ.
4. Chỉ sau khi đồng ý và có backup mới yêu cầu `MIGRATE` áp dụng kế hoạch đã duyệt.
5. Gửi `AUDIT`, kiểm tra STATUS, PROGRESS, ANSWERS và history.

`VERSION.md` lưu ba phiên bản độc lập; `CHANGELOG.md` ghi thay đổi; `versions/workflow/`, `versions/roadmap/`, `versions/migrations/` lưu hồ sơ phiên bản và migration. Không ghi đè workspace đang học bằng bản ZIP mới. Không đổi ID bài cũ tùy tiện.

## 10. Xử lý sự cố

- Agent quên workflow: gửi lại bootstrap prompt với CONTINUE.
- Agent không tìm thấy `.learn`: kiểm tra thư mục gốc đang mở, đường dẫn và quyền đọc file.
- Agent muốn sửa bài hộ: nhắc chỉ review, không sửa source.
- Agent báo revision conflict: dừng các phiên ghi khác, sao lưu và yêu cầu AUDIT trước khi tiếp tục.
- Agent bị ngắt giữa phiên: gửi CONTINUE; nếu trạng thái không nhất quán, AUDIT trước khi ghi tiếp.
- Markdown chưa cập nhật: Ctrl+S, yêu cầu Agent đọc lại file và xác nhận đường dẫn.

## 11. Giới hạn

Đây là workflow dựa trên Markdown, không phải extension hay chương trình tự động thực thi. Agent cần hỗ trợ đọc/ghi file và tuân thủ quy tắc. Kiểm soát ghi đồng thời chỉ mang tính quy ước, không có atomic locking. Kết quả review phụ thuộc quyền truy cập và bằng chứng kiểm thử; không coi static review là test đã chạy. Nội dung khóa học được tạo dần, chưa phải giáo trình hoàn chỉnh. Chưa live-test trên mọi Agent VSCode.

## V1.1 — Học qua dự án TaskFlow
Tạo repo TaskFlow riêng, mở thư mục cha chứa .learn và repo trong VSCode hoặc multi-root. Gửi `Read .learn/AGENTS.md. INIT`. Sau diagnostic, `PROJECT "D:/Projects/Learning/taskflow"`, `START`. Agent tạo lesson, giải thích một micro-step; bạn tự code rồi báo kết quả và `STEP`. Khi xong `CHECK "D:/Projects/Learning/taskflow"`; đọc REVIEW, tự sửa, `RECHECK`. `QUIZ`, điền ANSWERS.md, `GRADE`, trả lời teach-back, `NEXT`. Nếu hết thời gian dùng `END`; chat mới dùng `Read .learn/AGENTS.md. CONTINUE`.
Không cần tạo project mới mỗi bài; dùng milestone và checkpoint Git. `DEMO` khi kết thúc module. `SLOW`, `DEEP`, `EXAMPLE` điều chỉnh cách giảng. `RETRY` tạo lần đánh giá mới sau xác nhận. Xem [chuẩn giảng](core/TEACHING.md), [đặt tên](core/NAMING.md), [luồng](core/WORKFLOW.md), [state](core/STATE.md), [project](projects/taskflow/PROJECT.md).
Nếu đang dùng bản cũ, không giải nén đè dữ liệu: xem [migration](versions/migrations/1.0.0-to-1.1.0.md). Không chạy test khi chưa duyệt. Nếu agent không đọc được đường dẫn, mở thêm folder trong VSCode. Không chạy nhiều agent ghi cùng lúc.
