# Phân tích diff lỗi – Bài C1

1. **Dòng `const today = now.toISOString().slice(0, 10);`**
   Hàm `toISOString()` chuyển thời điểm `now` sang múi giờ UTC thay vì lấy ngày theo giờ máy (`todayLocal(now)`). Hậu quả là khi ngày theo UTC lệch với ngày theo giờ máy (ví dụ ở Việt Nam UTC+7 lúc 06:30 sáng ngày 08/12, giờ UTC vẫn là 23:30 ngày 07/12), hàm lấy nhầm `today` là `2026-12-07` nên lọc sai việc của ngày hôm trước.

2. **Dòng `return tasks.filter(t => t.due === today);`**
   Biểu thức lọc chỉ kiểm tra `t.due === today` mà bỏ sót điều kiện việc chưa xong (`!t.done`). Hậu quả là các công việc đã hoàn thành nhưng có hạn trùng hôm nay (như `T5` ngày `2026-12-07` có `done: true`) vẫn bị hiển thị trong mục "Hôm nay cần xong".
