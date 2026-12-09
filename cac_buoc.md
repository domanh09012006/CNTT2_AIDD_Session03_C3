# Các bước cho việc lớn của chị Linh

Mỗi bước: một thay đổi, một lệnh kiểm tra (đặt trong cặp dấu `), một kết quả mong đợi. Bước giữ nguyên kết quả làm trước. Trong bảng, dấu | của lệnh viết là \|, ví dụ `node src/app.js 2026-12-11 \| diff ban_luu.txt -`.

| Bước | Thay đổi | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Đổi tên trường `owner` thành `assignee` ở mọi chỗ dùng trong `src/tasks.js` và `src/report.js` (bước giữ nguyên kết quả báo cáo). | `npm test` ; `node src/app.js 2026-12-11 \| diff ban_luu.txt -` ; `node src/app.js 2026-12-11 Nam` | `npm test` đạt 4/4 test qua; `diff` không in ra gì (báo cáo chung khớp `ban_luu.txt`); báo cáo riêng của Nam giữ nguyên. |
| 2 | Thêm `'Ánh'` vào mảng `team` trong `src/team.js` để hiển thị đủ thành viên theo thứ tự Nam, An, Ánh, Bình, Hà, Chưa giao. | `npm test` ; `node src/app.js 2026-12-11` ; `node src/app.js 2026-12-11 Nam` | `npm test` đạt 4/4 test qua; báo cáo chung có thêm dòng `- Ánh: 0` đúng vị trí sau `- An: 1`, các số liệu khác giữ nguyên; báo cáo riêng của Nam giữ nguyên. |
| 3 | Cập nhật `weeklyReport` trong `src/report.js` để thêm mục `Việc chưa giao:` ở cuối báo cáo chung, mỗi việc chưa xong và chưa có `assignee` in dạng `- <tên việc> · <ngày/tháng>`. | `npm test` ; `node src/app.js 2026-12-11` ; `node src/app.js 2026-12-11 Nam` | `npm test` đạt 4/4 test qua; cuối báo cáo chung có `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`, khớp 100% mẫu đề bài; báo cáo riêng của Nam giữ nguyên. |
