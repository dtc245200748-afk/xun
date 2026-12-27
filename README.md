# Hệ thống nộp bài và chấm bài tự động (mô phỏng)

## Công nghệ
- Node.js + Express: Submission API
- RabbitMQ: hàng đợi yêu cầu chấm và kết quả chấm
- PostgreSQL: lưu bài tập, bài nộp, điểm và thông báo
- Grading Worker: chấm điểm giả lập
- Notification Service: lưu thông báo sau khi chấm xong

## Chạy bằng Docker
Cần cài Docker Desktop và mở Docker Desktop trước.

Mở terminal tại thư mục dự án, chạy:

```bash
docker compose up --build
```
Khi các dịch vụ khởi động xong, mở:
- API: http://localhost:3000
- RabbitMQ: http://localhost:15672 (tài khoản guest, mật khẩu guest)
## Thử PI
### 1. Xem bài tập
```bash
curl http://localhost:3000/assignments
```
### 2. Nộp bài (Windows PowerShell)
```powershell
Invoke-RestMethod -Method Post -Uri "http://localhost:3000/assignments/1/submissions" -ContentType "application/json" -Body '{"studentId":"SV001","content":"console.log(2 + 3);"}'
```
### 3. Xem kết quả chấm
Thay `1` bằng ID bài nộp nhận được ở bước 2:
```powershell
Invoke-RestMethod "http://localhost:3000/submissions/1"
```
### 4. Xem lịch sử nộp bài của sinh viên
```powershell
Invoke-RestMethod "http://localhost:3000/students/SV001/submissions"
```
### 5. Xem thông báo
```powershell
Invoke-RestMethod "http://localhost:3000/students/SV001/notifications"
```

## Lưu ý
Đây là chức năng chấm điểm giả lập để minh họa kiến trúc Worker + RabbitMQ, chưa chạy hoặc đánh giá mã nguồn thực sự. Muốn tắt hệ thống: `docker compose down`. Muốn xóa cả dữ liệu demo: `docker compose down -v`.
