# Commands
| Command | Action |
|---|---|
| INIT | Diagnostic and setup |
| STATUS | Read-only progress |
| START [lesson-id] | Start eligible lesson |
| CONTINUE | Resume current session |
| LESSON | Generate or explain active lesson |
| EXERCISE | Generate project brief |
| CHECK <path> | Static project review; ask before tests |
| RECHECK | Review registered project again |
| QUIZ | Generate questions without solutions |
| GRADE | Grade ANSWERS.md |
| HINT [question] | Progressive hint |
| EXPLAIN [topic] | Explain concept |
| REVIEW | Review weak topics |
| NEXT | Request advancement |
| END | Save session |
| AUDIT | Read-only consistency check |
| UPDATE | Propose version changes, no edits |
| MIGRATE | Apply approved migration after backup |

| STEP | Tiếp tục một micro-step sau khi learner báo kết quả |
| SLOW | Giảm lượng kiến thức mỗi lượt |
| DEEP [topic] | Giải thích cơ chế sâu hơn |
| EXAMPLE [topic] | Ví dụ tương tự, không giải bài |
| PROJECT [path] | Đăng ký hoặc xác nhận project, không tạo source |
| DEMO | Đánh giá tích hợp milestone |
| RETRY | Tạo lần đánh giá mới sau xác nhận, giữ lịch sử |

Command không phải shell. CHECK không có path dùng registry đã xác nhận; nếu thiếu thì hỏi. START không có ID chọn bài đủ prerequisite đầu tiên. STATUS, CONTINUE, AUDIT chỉ đọc. UPDATE chỉ đề xuất. Các command thay đổi state tuân thủ STATE.md. Không tự chạy command tiếp theo.
