# JDCloud OpenWrt Manager

Ứng dụng Android Flutter để quản trị router JDCloud RE-SS-01 chạy Kwrt/OpenWrt qua LAN và Tailscale.

## Build APK tự động

Repository đã có GitHub Actions workflow tại `.github/workflows/build-apk.yml`.

**Bước còn cần làm một lần:** tải file `jdcloud_openwrt_manager_github_actions.zip` từ cuộc trò chuyện ChatGPT, sau đó tải file ZIP đó lên thư mục gốc của repository này (nút **Add file → Upload files**) và commit vào nhánh `main`.

Workflow sẽ tự chạy, giải nén project Flutter, tạo Android Gradle scaffold, chạy kiểm tra chẩn đoán và build APK. Khi build thành công, mở tab **Actions**, chọn workflow **Build JDCloud OpenWrt Manager APK**, mở run thành công và tải artifact `jdcloud-openwrt-manager-apk`. Bên trong artifact có `JDCloud-OpenWrt-Manager.apk` và checksum SHA-256.

Hướng dẫn chi tiết: [GITHUB_BUILD_GUIDE_VI.md](GITHUB_BUILD_GUIDE_VI.md).

## Lưu ý

- Chưa có APK được commit vào repository; APK chỉ được tạo bởi GitHub Actions sau khi source archive được tải lên.
- Workflow chỉ biên dịch ứng dụng. Nó không kết nối tới router và không chỉnh sửa cấu hình firewall.
- Chức năng quản lý thiết bị và chặn/mở Internet phải được thử nghiệm trên firmware JDCloud thực tế trước khi dùng thường xuyên.
- Không commit mật khẩu router, SSH private key, Tailscale auth key hoặc keystore.
