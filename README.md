# Quản lý nhân khẩu Ấp Tân Thạnh – Android project

Dự án Android Studio dùng WebView để đóng gói file HTML thành ứng dụng Android.

## Mở và tạo APK
1. Cài Android Studio trên máy tính.
2. Mở thư mục `QuanLyNhanKhauTanThanh_Android` bằng Android Studio.
3. Chờ Gradle Sync; cài Android SDK Platform 35 nếu được yêu cầu.
4. Chọn Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug được tạo tại `app/build/outputs/apk/debug/app-debug.apk`.

## Lưu ý quan trọng
- Bản HTML gốc hiện dùng localStorage và tài khoản quản trị cục bộ trên từng thiết bị.
- Bản này chưa có Supabase/cloud sync; cài cùng APK trên hai máy không tự chia sẻ dữ liệu.
- Bản đồ OpenStreetMap cần Internet. GPS sẽ yêu cầu quyền vị trí Android khi sử dụng.
- Dữ liệu localStorage nằm trong vùng dữ liệu riêng của ứng dụng; gỡ ứng dụng có thể làm mất dữ liệu nếu chưa sao lưu.
