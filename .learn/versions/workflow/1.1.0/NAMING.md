# Naming convention
| Đối tượng | Quy chuẩn | Ví dụ |
|---|---|---|
| File điều phối | UPPER-KEBAB.md | USER-REQUESTS.md |
| File roadmap | NN-kebab-case.md | 03-javascript.md |
| Module / lesson | Mnn / Mnn-Lnn | M03-L04 |
| Project / milestone | Pnn / Pnn-Mnn | P01-M03 |
| Attempt / question / criterion | A001 / Q01 / AC01 (scope lesson) | M03-L04-A001 |
| Session | S-YYYYMMDD-NNN | S-20261221-001 |
| Archive | history/attempts/<lesson-id>/<attempt-id>/ | M03-L04/A001 |
| JS/TS variable, function | camelCase, động từ cho function | createTask |
| Boolean | is/has/can + nghĩa | isCompleted |
| React component / type | PascalCase | TaskCard |
| Constant bất biến cấp module | UPPER_SNAKE_CASE | MAX_TITLE_LENGTH |
| CSS class | kebab-case; BEM tùy bài | task-card__title |
| API | danh từ số nhiều, kebab-case | /api/v1/tasks |
| SQL | snake_case, nhất quán | task_id |
Tên tiếng Anh có nghĩa; tránh data1, temp, handleStuff nếu có tên rõ hơn. Không áp quy tắc framework vào bài chưa học. Theo convention project đã thống nhất nếu khác; ghi lý do. ID không tái sử dụng; đổi tên hiển thị không đổi ID. Đường dẫn trong Markdown dùng relative path khi có thể, quote đường dẫn có khoảng trắng. Không ghi secret.
