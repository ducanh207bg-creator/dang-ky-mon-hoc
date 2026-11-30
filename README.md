# Hệ thống đăng ký môn học

Đồ án môn học bằng Java, mô phỏng hệ thống đăng ký tín chỉ cho sinh viên (lưu dữ liệu bằng SQLite). Có 3 giao diện: Web (`http://127.0.0.1:8000`), Swing (desktop) và menu console.

**Demo online (GitHub Pages):** https://ducanh207bg-creator.github.io/dang-ky-mon-hoc/  
*(Bản demo online chạy hoàn toàn trên trình duyệt bằng `localStorage`, không cần máy chủ Java).*

## Thành viên nhóm & tài khoản mẫu

| Mã SV | Họ tên |
|---|---|
| SV01 | Trần Văn Đức Anh |
| SV02 | Nguyễn Văn Long |
| SV03 | Nguyễn Tất Cương |
| SV04 | Nguyễn Quang Minh |

Mật khẩu mẫu chung cho cả 4 tài khoản là `demo1234` (xem trong [`src/data/setup.sql`](src/data/setup.sql)).

## Yêu cầu

- Windows (PowerShell)
- JDK 17 trở lên (`javac -version`)

## Cách chạy nhanh

Chạy file **`run.bat`** ở thư mục gốc. Script sẽ tự biên dịch, bật máy chủ (`WebServer`), mở app Swing và mở trang web.  
Khi muốn dừng máy chủ, chỉ cần đóng cửa sổ **Course server**.

## Chạy thủ công

Mở PowerShell tại thư mục gốc của project:

1. **Biên dịch:**
   ```powershell
   .\src\build.bat
   ```

2. **Chạy máy chủ web (giữ cửa sổ này mở):**
   ```powershell
   cd src
   java "-Djdk.net.unixdomain.tmpdir=$($PWD.Path)" --enable-native-access=ALL-UNNAMED -cp "out;lib/*" main.WebServer
   ```
   Mở trình duyệt tại <http://127.0.0.1:8000>.

3. **Chạy app Swing (mở cửa sổ PowerShell khác):**
   ```powershell
   cd src
   java -cp "out;lib/*" main.SwingApp
   ```

4. **Chạy menu console (không cần server, dữ liệu mẫu trong bộ nhớ):**
   ```powershell
   cd src
   java "-Dstdout.encoding=UTF-8" -cp "out;lib/*" main.Main
   ```

## Quy tắc đăng ký

- Môn học phải tồn tại và còn chỗ (`enrolled < capacity`)
- Không đăng ký trùng môn đã có
- Tổng số tín chỉ sau khi đăng ký không vượt quá giới hạn của sinh viên (`18` tín chỉ)
- Không trùng lịch học với môn đã đăng ký
- Chỉ được hủy môn mà sinh viên đã đăng ký

## Kiểm thử

Sau khi build, chạy test (dùng database tạm nên không ảnh hưởng dữ liệu thật):

```powershell
cd src
java "-Djdk.net.unixdomain.tmpdir=$($PWD.Path)" --enable-native-access=ALL-UNNAMED -cp "out;lib/*" tests/LoginTest.java
```

## Cấu trúc thư mục

```text
├── README.md
├── run.bat                  Chạy nhanh toàn bộ trên Windows
├── docs/                    Bản demo tĩnh cho GitHub Pages
└── src/
    ├── build.bat            Script biên dịch (tự tải sqlite.jar, gson.jar nếu thiếu)
    ├── data/setup.sql       Khởi tạo bảng và dữ liệu mẫu
    ├── web/index.html       Giao diện web
    ├── tests/LoginTest.java Kiểm thử đăng nhập và đăng ký môn
    └── src/
        ├── model/           User, Student, Course, Schedule
        ├── service/         AuthService, RegistrationService, CourseValidator
        ├── repository/      SqlRepository (SQLite)
        └── main/            WebServer, SwingApp, LoginFrame, TimetablePanel, Main
```
