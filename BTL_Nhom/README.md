# Quiz Project - Hệ thống Quản lý Bài kiểm tra Trực tuyến

Hệ thống quản lý học tập trực tuyến với Django, tập trung vào quiz/kiểm tra cho sinh viên.

## ✨ Tính năng chính

- 🎯 **Quản lý Quiz**: Tạo và quản lý bài kiểm tra
- 👤 **Quản lý Tài khoản**: Đăng ký, đăng nhập, profile
- 📚 **Quản lý Lớp học**: Tạo lớp, thêm thành viên
- 💬 **Diễn đàn**: Thảo luận học tập
- 🔍 **Tìm kiếm**: Tìm tài liệu và nội dung
- 📊 **Thống kê**: Kết quả và leaderboard

## 🚀 Cài đặt nhanh

```bash
# Clone và setup
git clone <repository-url>
cd BTL_Nhom
python -m venv venv
venv\\Scripts\\activate  # Windows hoặc source venv/bin/activate (Linux/Mac)

# Install
pip install -r requirements.txt

# Setup environment
cp environment_template.txt .env
# Chỉnh sửa .env: SECRET_KEY, EMAIL_HOST_USER, EMAIL_HOST_PASSWORD

# Database
python manage.py migrate
python manage.py createsuperuser

# Run
python manage.py runserver
```

Truy cập: http://127.0.0.1:8000

## 🔧 Environment Variables

| Variable | Mô tả |
|----------|-------|
| `SECRET_KEY` | Django secret key |
| `EMAIL_HOST_USER` | Gmail username |
| `EMAIL_HOST_PASSWORD` | Gmail app password |

## 📝 Sử dụng

**Giảng viên**: Tạo lớp → Thêm sinh viên → Tạo quiz → Theo dõi kết quả

**Sinh viên**: Đăng ký → Tham gia lớp (mã lớp) → Làm bài → Xem kết quả

## 🛡️ Bảo mật

✅ CSRF Protection | ✅ User Authentication | ✅ Environment Variables
