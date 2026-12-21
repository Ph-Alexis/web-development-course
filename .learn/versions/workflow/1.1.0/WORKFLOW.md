# Operational flows
## A. INIT / diagnostic
Đọc profile và state; nếu đã INIT thì không reset. Hỏi mục tiêu, thời lượng, kinh nghiệm và đường dẫn project; đăng ký P01 sau xác nhận. Diagnostic gồm giải thích khái niệm, đọc code, bài thực hành nhỏ; ghi evidence, không tự skip. Đề xuất bài đầu tiên và lưu checkpoint.
## B. START / teach / practice
Kiểm tra prerequisite, không có attempt chưa archive. Tạo lesson ID, attempt ID, milestone; tạo LESSON, EXERCISE, QUIZ, ANSWERS trống, HINTS, REVIEW theo template. Freeze rubric và quiz revision trước khi người học nộp. LESSON giải thích từng micro-step; STEP tiếp tục checkpoint sau khi người học báo kết quả. EXERCISE hiển thị đề đã freeze, không tạo lại tùy tiện. Người học tự viết code ở project riêng. HINT ghi cấp hỗ trợ, EXPLAIN không thay đổi rubric.
## C. CHECK / RECHECK
Xác nhận project và attempt, kiểm tra static trước, ghi từng AC pass/fail/not verified kèm file:line hoặc quan sát. Xin phép test nếu cần; lưu command, exit code, kết quả thật. REVIEW ghi điểm, blocker, expected/actual, gợi ý sửa và việc tiếp theo. RECHECK tạo review revision mới, giữ review cũ; kiểm tra cả regression và thay đổi rubric (nếu có, cần duyệt). Không sửa source.
## D. QUIZ / GRADE
QUIZ hiển thị câu hỏi đã freeze; người học chỉ sửa ANSWERS. GRADE kiểm tra ID và revision, chấm từng câu theo rubric, không coi câu trống là đúng; ghi feedback và điểm, giữ nguyên đáp án. Nếu cần làm lại, tạo attempt quiz mới và archive câu trả lời cũ sau xác nhận. Không công bố đáp án trước nộp. Assisted cần kiểm tra độc lập mới.
## E. NEXT / milestone
Đối chiếu mastery gate, evidence mới nhất và teach-back; nếu thiếu, báo việc cần làm, không advance. Khi đạt, ghi MASTERED và archive nguyên attempt. Nếu kết thúc milestone, yêu cầu demo tích hợp, regression, retrospective và checkpoint Git do người học tạo. Chỉ mở bài mới khi người học yêu cầu START/NEXT và prerequisite đạt.
## F. END / CONTINUE / recovery
END lưu checkpoint: đã hiểu, đang làm, câu hỏi, file và next action. CONTINUE đọc state, báo đúng bước tiếp theo, không tạo lại file. Agent mới đọc entrypoint. AUDIT kiểm tra ID, links, gate, revision, pending transaction, version và archive; không sửa. Nếu gián đoạn, BLOCKED và đề xuất phục hồi có duyệt.
## G. UPDATE / MIGRATE
UPDATE chỉ lập plan với diff, mapping ID, backup, rollback và ảnh hưởng mastery. MIGRATE chỉ sau duyệt; snapshot phiên bản, giữ dữ liệu người học, audit sau migration. Không nâng version ngầm.
