# Hướng dẫn tạo file APK – Ruộng Nhà Mình (bản demo)

Dự án này đóng gói app demo thành ứng dụng Android (chạy offline, không cần mạng).
Có 2 cách tạo file APK, chọn 1.

## Cách 1 – Dùng GitHub (không cần cài phần mềm, khoảng 10 phút)

1. Tạo tài khoản miễn phí tại https://github.com (nếu chưa có).
2. Bấm **New repository** → đặt tên `ruong-nha-minh` → chọn **Private** → **Create repository**.
3. Bấm **uploading an existing file** → kéo thả **toàn bộ nội dung** thư mục `RuongNhaMinh`
   (giải nén file zip trước; phải có cả thư mục ẩn `.github`) → **Commit changes**.
   - Nếu trình duyệt không kéo được thư mục `.github`: vào **Add file → Create new file**,
     gõ tên `.github/workflows/build-apk.yml`, dán nội dung file cùng tên trong gói, rồi Commit.
4. Mở tab **Actions** → chờ dòng “Build APK” chuyển dấu ✓ xanh (5–8 phút).
5. Bấm vào lượt chạy đó → mục **Artifacts** → tải `RuongNhaMinh-apk` (file zip chứa `RuongNhaMinh-demo.apk`).

## Cách 2 – Dùng Android Studio trên máy tính

1. Cài Android Studio (https://developer.android.com/studio).
2. **File → Open** → chọn thư mục `RuongNhaMinh` → chờ Gradle tải xong.
3. **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
4. File nằm tại `app/build/outputs/apk/debug/app-debug.apk`.

## Cài lên điện thoại Android

1. Chép file APK vào điện thoại (Zalo, cáp USB, Google Drive…).
2. Mở file → nếu máy hỏi, cho phép **Cài ứng dụng không rõ nguồn gốc** cho ứng dụng đang mở file (Zalo/Files/Chrome).
3. Bấm **Cài đặt**. Google Play Protect có thể cảnh báo vì app chưa lên CH Play → chọn **Vẫn cài đặt**.
4. Mở biểu tượng **Ruộng Nhà Mình** trên màn hình chính.

Yêu cầu: Android 5.0 trở lên.

## Ghi chú
- Đây là bản demo: dữ liệu, camera, cảm biến, thanh toán là mô phỏng; dữ liệu lưu trên chính điện thoại.
- APK được ký bằng khóa thử nghiệm. Khi phát hành lên CH Play cần tạo khóa ký riêng và tài khoản nhà phát triển Google Play.
- Giao diện app nằm ở `app/src/main/assets/index.html`; sửa file này rồi build lại để cập nhật.
