# Tuần 01 — Xác thực JWT bằng FastAPI và SQLite

Bản Auth API tại [merge seq1](https://github.com/phuong12-nhim/mini_project/pull/1). Người dùng có thể đăng ký, đăng nhập, xem hồ sơ, làm mới token và đăng xuất. SQLAlchemy tạo bảng trong file SQLite `auth.db` khi ứng dụng khởi động.

## Chạy bằng PowerShell

Mở terminal tại thư mục `week-01`, sau đó chạy lần lượt

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
if (!(Test-Path .env)) {
    .\.venv\Scripts\python.exe -c "import secrets; print('SECRET_KEY=' + secrets.token_hex(32))" | Set-Content -Encoding ascii .env
}
.\.venv\Scripts\python.exe -m uvicorn main:app --reload
```

Kiểm tra `SECRET_KEY` nếu đã có file `.env`. Giữ khóa và dữ liệu người dùng trên máy.

Mở [Swagger UI](http://127.0.0.1:8000/docs) và thử `GET /ping`. Tạo tài khoản bằng `POST /register`, đăng nhập qua `POST /login` rồi dùng access token trong **Authorize** để thử `GET /users/me`.

[Tuần 02](https://github.com/phuong12-nhim/mini-project-week-02) bổ sung Docker và Next.js. [Tuần 03](https://github.com/phuong12-nhim/mini-project-week-03) bổ sung phân quyền và quản lý sản phẩm siêu thị.
