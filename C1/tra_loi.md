# Trả lời bài C1: Việc đến hạn hôm nay

## Các dòng sai trong diff và hậu quả

1. **Dòng `+  const today = now.toISOString().slice(0, 10);`**
   Hàm `toISOString()` lấy ngày theo múi giờ UTC thay vì giờ máy (đáng lẽ phải gọi `todayLocal(now)` có sẵn trong mã nền). Hậu quả là ở múi giờ Việt Nam (UTC+7), trong khoảng `00:00`–`06:59` (khi bên UTC vẫn là ngày hôm trước), giá trị `today` bị lùi 1 ngày nên lúc `06:30` ngày 08/12 hàm lọc nhầm sang các việc của ngày 07/12 (và ở múi giờ âm như New York, buổi tối lại bị nhảy sang ngày hôm sau).

2. **Dòng `+  return tasks.filter(t => t.due === today);`**
   Điều kiện lọc bỏ sót kiểm tra trạng thái chưa hoàn thành (`!t.done`) theo định nghĩa của đề bài. Hậu quả là những việc đã làm xong nhưng có hạn đúng ngày hôm nay (như `T5` có `done: true` vào ngày `2026-12-07`) vẫn bị hiện nhầm vào mục "Hôm nay cần xong".
