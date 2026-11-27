# Hệ thống quản lý nhân sự và chấm công với quy trình điều chỉnh có kiểm soát
# HR and Attendance Management System with Audited Attendance Corrections

Ứng dụng web xây dựng bằng Django, hỗ trợ quản lý hồ sơ nhân sự, chấm công trên web và
bằng khuôn mặt, quy trình điều chỉnh chấm công có kiểm soát, nghỉ phép, nhật ký hoạt động
và báo cáo tháng.

## Công nghệ

- Python 3.13, Django 6.0
- MySQL 9.4 (charset `utf8mb4`, chế độ `STRICT_TRANS_TABLES`)
- PyMySQL, python-dotenv
- Bootstrap 5, Bootstrap Icons, Flatpickr (locale tiếng Việt), Chart.js
- xhtml2pdf và openpyxl cho xuất PDF/Excel
- OpenCV (YuNet) và ONNX Runtime (ArcFace) cho chấm công bằng khuôn mặt

## Yêu cầu môi trường

- Python 3.12 trở lên, có trong PATH
- MySQL Server đang chạy ở cổng `3306`
- Tài khoản MySQL có quyền tạo cơ sở dữ liệu
- Trên Windows cần gói `tzdata` để Python có dữ liệu múi giờ (đã khai báo trong
  `requirements.txt`)

## Cài đặt

### 1. Tạo cơ sở dữ liệu

```sql
CREATE DATABASE hr_system CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 2. Tạo môi trường Python (khuyến nghị)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Nếu PowerShell chặn kích hoạt, có thể bỏ qua môi trường ảo và dùng Python hệ thống.

### 3. Cài thư viện

```powershell
python -m pip install -r requirements.txt
```

### 4. Cấu hình biến môi trường

```powershell
Copy-Item .env.example .env
```

Cập nhật `MYSQL_PASSWORD` và các giá trị cần thiết. Tệp `.env` không được commit.

### 5. Tạo bảng và chạy ứng dụng

```powershell
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Mở http://127.0.0.1:8000/login/

### 6. Dữ liệu mẫu (tùy chọn)

```powershell
python manage.py seed_demo
```

Tạo ba phòng ban và sáu nhân viên mẫu. Chạy lại nhiều lần không sinh dữ liệu trùng.

## Tài khoản demo

| Tài khoản | Vai trò | Phạm vi |
|---|---|---|
| `admin` | Quản trị nhân sự | Các màn hình quản trị |
| `anh` | Nhân viên | Chức năng cá nhân |
| `bao` | Nhân viên | Chức năng cá nhân |

Mật khẩu do người cài đặt đặt; không dùng thông tin đăng nhập mẫu trong môi trường thật.

## Kiểm thử

```powershell
python manage.py check
python manage.py test
```

Bộ kiểm thử gồm 132 trường hợp thuộc 15 lớp, bao phủ đăng nhập và phân quyền, chấm công
và các tình huống đồng thời, ngày nghiệp vụ theo múi giờ, quy trình điều chỉnh và chống
ghi đè, nghỉ phép, nhật ký, xuất PDF/Excel, cùng luồng khuôn mặt.

## Cấu trúc chính

```text
config/           Cấu hình Django và URL gốc
accounts/         Người dùng, đăng nhập, phân quyền, thông báo
employees/        Phòng ban, hồ sơ nhân viên, cấp tài khoản
attendance/       Chấm công, điều chỉnh, quản lý chấm công
attendance/face/  Xử lý khuôn mặt (băm ảnh, sinh biến thể, phát hiện, embedding)
leave/            Nghỉ phép
reports/          Báo cáo tháng, xuất PDF và Excel
audit/            Nhật ký thao tác
templates/        Giao diện Django Templates
static/           CSS, JavaScript và font
models/face/      Hai tệp mô hình ONNX (không commit)
```

## Chức năng

### Nhân sự và tài khoản

- Quản lý phòng ban: thêm, sửa, xóa; chặn xóa khi còn nhân viên
- Hồ sơ nhân viên với mã tự sinh `NV0001`, `NV0002`, …
- Tìm kiếm theo tên hoặc mã, lọc theo phòng ban và trạng thái, phân trang
- Cấp tài khoản đăng nhập gắn một–một với hồ sơ
- Vô hiệu hóa nhân viên: khóa đăng nhập nhưng giữ toàn bộ dữ liệu lịch sử

### Chấm công

- Chấm công vào/ra trên web theo giờ máy chủ; lưu UTC, ngày nghiệp vụ theo
  `Asia/Ho_Chi_Minh`
- Mỗi nhân viên chỉ có một bản ghi cho mỗi ngày (ràng buộc duy nhất ở cơ sở dữ liệu)
- Chấm công đồng thời chỉ tạo một bản ghi nhờ giao dịch và khóa dòng nhân viên
- Phiên thiếu giờ ra không tính thời lượng và được cảnh báo riêng
- Phiên của hôm trước không chặn chấm công hôm nay; phiên không vượt qua nửa đêm
- Lịch sử chấm công cá nhân theo tháng, chọn tháng bằng Flatpickr

### Điều chỉnh chấm công có kiểm soát

- Nhân viên gửi yêu cầu với giờ đề xuất và lý do; chặn ngày tương lai, ngày ngoài
  khoảng làm việc và yêu cầu trùng đang chờ
- Giá trị gốc không bao giờ bị sửa; thay đổi chỉ tác động lên giá trị hiệu lực
- Mỗi thay đổi tăng `revision`; yêu cầu lưu `base_revision` tại thời điểm gửi
- Khi duyệt, nếu dữ liệu đã thay đổi thì yêu cầu chuyển “Đã thay thế” thay vì ghi đè
- Người gửi không thể tự duyệt yêu cầu của mình
- Duyệt yêu cầu cho ngày bị bỏ quên sẽ tạo bản ghi mới với giờ gốc để trống

### Bảng chấm công toàn công ty

- Bảng theo ngày, lọc theo ngày, phòng ban và trạng thái
- Ba trạng thái: chưa chấm công, đang làm việc, đã hoàn thành
- Chỉnh sửa nhanh giờ vào/ra, bắt buộc lý do, chỉ đổi giá trị hiệu lực, có ghi nhật ký

### Nghỉ phép

- Gửi đơn theo khoảng ngày, chọn loại nghỉ và lý do
- Chặn trùng khoảng với đơn đang chờ hoặc đã duyệt; kiểm tra khoảng nằm trong thời
  gian làm việc
- HR duyệt hoặc từ chối, không tự duyệt đơn của mình
- Nhân viên hủy đơn đang chờ; HR hủy đơn đã duyệt kèm lý do
- Nghỉ phép không làm thay đổi dữ liệu chấm công

### Nhật ký hoạt động

- Ghi cho chấm công, gửi/duyệt/từ chối/thay thế yêu cầu điều chỉnh, nghỉ phép
- Mỗi bản ghi có người thực hiện, hành động, đối tượng, giá trị trước/sau, lý do
- Lọc theo hành động và loại đối tượng; trang chi tiết hiển thị đầy đủ thay đổi

### Báo cáo

- Báo cáo tháng, lọc theo tháng, phòng ban và nhân viên
- Thống kê ngày công, tổng giờ, ngày thiếu giờ ra, ngày được sửa, ngày nghỉ phép
- Biểu đồ cột tổng giờ theo nhân viên (Chart.js)
- Chi tiết theo ngày khi chọn một nhân viên, đánh dấu ngày sửa, thiếu giờ ra, nghỉ phép
- Cảnh báo khi ngày nghỉ đã duyệt trùng với ngày có chấm công
- Xuất PDF (xhtml2pdf, font DejaVu) và Excel (openpyxl, có dòng tổng) theo đúng bộ lọc

### Giao diện và thông báo

- Thẻ số liệu theo vai trò: HR thấy chỉ số toàn công ty, nhân viên thấy chỉ số cá nhân;
  tài khoản chưa gắn hồ sơ thì ẩn dải thẻ và ẩn nhóm chức năng cá nhân
- Chuông thông báo: HR nhận khi có đơn hoặc yêu cầu mới; nhân viên chỉ nhận khi có
  phản hồi; mở chuông sẽ đánh dấu đã đọc
- Bấm vào bất kỳ đâu trong dòng để mở trang tương ứng (hỗ trợ cả Enter/Space)

## Chấm công bằng khuôn mặt (mặc định tắt)

- Bật bằng `FACE_ENABLED=1`
- `FACE_ENGINE`: `arcface` (YuNet + ArcFace), `hash` (average hash), `auto` tự chọn
  ArcFace nếu có mô hình
- Mô hình đặt trong `models/face/`, không commit vì dung lượng lớn:
  - `face_detection_yunet_2023mar.onnx` (OpenCV Zoo)
  - `w600k_r50.onnx` (InsightFace buffalo_l)
- HR đăng ký 1–5 ảnh; mỗi ảnh sinh 6 biến thể (gốc, lật, xoay ±6°, phóng gần, thu xa).
  Mỗi mẫu lưu embedding 512 chiều và hash dự phòng; không lưu ảnh gốc
- So khớp ảnh chụp với tất cả mẫu bằng cosine similarity, lấy điểm cao nhất; ngưỡng
  `FACE_EMBEDDING_THRESHOLD` (mặc định `0.80`)
- Thiếu mô hình thì tự dùng average hash với ngưỡng `FACE_HASH_THRESHOLD` (mặc định `0.90`)
- Chấm công: mở camera và tự chụp sau 4 giây (`FACE_AUTO_CAPTURE_SECONDS`)
- Đăng ký: bật camera sẽ tự chụp 5 ảnh, cách nhau 3 giây (`FACE_ENROLL_INTERVAL_SECONDS`)
- Camera cần `localhost`/`127.0.0.1` hoặc HTTPS
- Áp dụng cho cả chấm công vào và ra; điểm khớp lưu riêng cho từng lần
- Dùng chung ràng buộc một bản ghi mỗi ngày và ghi nhật ký như chấm công thường

## Cấu hình môi trường

Xem `.env.example` để biết đầy đủ. Các nhóm chính:

| Nhóm | Biến |
|---|---|
| Bảo mật | `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS` |
| Cơ sở dữ liệu | `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_HOST`, `MYSQL_PORT` |
| Khuôn mặt | `FACE_ENABLED`, `FACE_ENGINE`, `FACE_EMBEDDING_THRESHOLD`, `FACE_HASH_THRESHOLD`, `FACE_MAX_UPLOAD_BYTES`, `FACE_MAX_ENROLL_IMAGES`, `FACE_AUTO_CAPTURE_SECONDS`, `FACE_ENROLL_INTERVAL_SECONDS`, `FACE_MODEL_DIR` |

## Lưu ý khi triển khai

- Đặt `DJANGO_DEBUG=False` và tạo `DJANGO_SECRET_KEY` mới
- Khai báo `DJANGO_ALLOWED_HOSTS` đúng tên miền
- Dùng tài khoản MySQL riêng, chỉ cấp quyền trên cơ sở dữ liệu `hr_system`
- Chạy sau proxy có HTTPS, cần thiết để trình duyệt cho phép dùng camera
- Đổi hoặc xóa toàn bộ tài khoản demo
