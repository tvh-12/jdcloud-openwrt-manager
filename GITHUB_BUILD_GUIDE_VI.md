# Build APK tự động bằng GitHub Actions

Bạn **không cần cài Flutter, Dart, Java hay Android Studio trên Windows**. GitHub Actions sẽ tạo môi trường build trên máy chủ của GitHub.

## Cách thiết lập một lần

1. Đăng nhập [GitHub](https://github.com/).
2. Tạo repository mới, ví dụ `jdcloud-openwrt-manager`. Nên chọn **Private** để giữ source code riêng tư.
3. Giải nén ZIP này trên máy tính.
4. Mở thư mục `jdcloud_openwrt_manager` vừa giải nén.
5. Tải toàn bộ nội dung bên trong lên repository ở nhánh `main`, bao gồm cả thư mục ẩn `.github` và các thư mục `lib`, `test`, `tool` cùng `pubspec.yaml`, `README.md`.
   - Có thể dùng giao diện web GitHub: repository → **Add file → Upload files** rồi kéo thả các file/thư mục đã giải nén.
   - Nếu trình duyệt không đưa thư mục ẩn `.github` lên, tạo file mới đúng đường dẫn `.github/workflows/build-android-apk.yml` và dán nội dung từ file cùng tên trong ZIP.
6. Nhấn **Commit changes**. GitHub Actions sẽ tự chạy khi có commit lên `main`/`master`.

## Tải APK sau khi build

1. Trong repository, mở tab **Actions**.
2. Chọn lần chạy mới nhất có tên **Build JDCloud OpenWrt Manager APK**.
3. Chờ job hoàn tất. Nếu job màu xanh, kéo xuống mục **Artifacts**.
4. Tải artifact `jdcloud-openwrt-manager-apk` và giải nén.
5. File cài đặt là `JDCloud-OpenWrt-Manager.apk`.

Bạn cũng có thể chạy lại thủ công: Actions → Build JDCloud OpenWrt Manager APK → **Run workflow**.

## Workflow làm gì?

- Tải source code từ repository.
- Cài Java 17 và Flutter 3.50.3 stable trên runner của GitHub.
- Tạo một Android Gradle project mới ở thư mục tạm, sau đó ghép vào project mà không ghi đè source Dart.
- Cài dependencies.
- Chạy `flutter analyze` và `flutter test` để ghi nhận tình trạng chất lượng.
- Build APK release.
- Đưa APK và SHA-256 checksum lên Artifacts trong 30 ngày.

Nếu analyzer hoặc test thất bại, workflow vẫn thử build để phân biệt lỗi lint/test với lỗi biên dịch. **Nếu bước build thất bại thì sẽ không có APK artifact.** Gửi log bước lỗi để được hỗ trợ sửa.

## Lưu ý bảo mật và cài đặt

- Không đưa mật khẩu router, Tailscale auth key, SSH private key hoặc file keystore lên repository.
- Workflow không kết nối vào router và không tự thay đổi firewall.
- APK dùng debug signing do Flutter tạo trong runner, phù hợp cài thử (sideload), không phải chữ ký phát hành Play Store. Vì khóa ký có thể khác giữa các lần build, Android có thể yêu cầu gỡ bản cũ trước khi cài bản mới; việc gỡ app có thể xóa dữ liệu đã lưu.
- Chỉ nhập thông tin đăng nhập router trong ứng dụng đã tải từ repository của chính bạn. Ưu tiên HTTPS hoặc Tailscale; chỉ dùng HTTP trong mạng đáng tin cậy.
- Trước khi sử dụng chức năng chặn Internet trên router thật, hãy đọc kỹ thông tin rule và xác nhận trong app. Workflow không chạy các thao tác firewall trên router.

## Phiên bản build

- Flutter: 3.50.3 stable.
- Java: 17.
- Android application ID: `vn.jdcloud.openwrtmanager`.
- APK output trong runner: `build/app/outputs/flutter-apk/app-release.apk`.
