# Hướng dẫn build APK tự động trên GitHub

Bạn không cần cài Flutter, Dart, Java hoặc Android Studio trên Windows. GitHub Actions sẽ build APK trên máy chủ GitHub.

## Việc cần làm đúng một lần

1. Tải file ZIP source project từ ChatGPT: [jdcloud_openwrt_manager_github_actions.zip](sandbox:/mnt/data/jdcloud_openwrt_manager_github_actions.zip).
2. Mở repository [tvh-12/jdcloud-openwrt-manager](https://github.com/tvh-12/jdcloud-openwrt-manager).
3. Nhấn **Add file → Upload files**.
4. Kéo file `jdcloud_openwrt_manager_github_actions.zip` vào trang upload. Đặt file ở thư mục gốc repository, không giải nén.
5. Nhấn **Commit changes** vào nhánh `main`.

Workflow `.github/workflows/build-apk.yml` đã được thêm vào repository. Khi ZIP được commit lên `main`, GitHub Actions sẽ tự chạy.

## Tải APK

1. Mở tab **Actions** của repository.
2. Chọn run mới nhất có tên **Build JDCloud OpenWrt Manager APK**.
3. Chờ các bước hoàn thành. Chỉ khi job có trạng thái thành công (màu xanh) mới có APK.
4. Trong phần **Artifacts**, tải `jdcloud-openwrt-manager-apk`.
5. Giải nén artifact ZIP. File cài đặt là `JDCloud-OpenWrt-Manager.apk`.

## Workflow thực hiện những gì?

- Checkout repository.
- Giải nén source project từ ZIP.
- Tạo Android Gradle project scaffold mới.
- Cài Java 17 và Flutter stable trên GitHub runner.
- Chạy `flutter pub get`, `flutter analyze`, `flutter test`.
- Build `flutter build apk --release`.
- Upload APK và SHA-256 checksum thành artifact giữ trong 30 ngày.

Analyzer và test là bước chẩn đoán; nếu chúng báo lỗi workflow vẫn thử build. Nếu bước biên dịch APK thất bại thì không có APK artifact. Gửi log lỗi ở Actions để được hỗ trợ sửa.

## An toàn

- Workflow chỉ build phần mềm; không đăng nhập router và không thay đổi firewall.
- Không đưa mật khẩu router, Tailscale auth key, SSH private key hoặc keystore lên GitHub.
- APK dùng signing key kiểm thử của Flutter runner, phù hợp cài thử trực tiếp (sideload), chưa phải bản ký phát hành Play Store.
- Trước khi dùng tính năng chặn Internet trên router thật, cần xác minh firewall rule và hành vi IPv4/IPv6 trên firmware JDCloud RE-SS-01.
