# JDCloud OpenWrt Manager (`vn.jdcloud.openwrtmanager`)

Ứng dụng Android (Flutter + Material 3 + Riverpod + GoRouter) quản trị router **JDCloud RE-SS-01** (`jdcloud,re-ss-01`, `qualcommax/ipq60xx`, firmware **Kwrt 25.12-SNAPSHOT**, Kernel `6.12.108`) qua **ubus JSON-RPC** và **SSH**, hỗ trợ **Dual Connection Mode** (Home LAN + Remote Tailscale).

---

## 1. Các tính năng đã triển khai (Phase 1–9)

1. **Dual Connection Mode & Bảo mật (`Phase 1`)**:
   - Hai profile độc lập: **Home LAN** (`192.168.1.1`) và **Remote Tailscale** (`100.x.x.x` hoặc MagicDNS `*.ts.net`).
   - Tự động ưu tiên LAN khi ở nhà, tự chuyển sang Tailscale khi LAN không truy cập được.
   - Lưu mật khẩu và SSH host key fingerprint (SHA-256 TOFU) trong `flutter_secure_storage`; xác thực chứng chỉ HTTPS theo fingerprint từng profile; yêu cầu xác nhận khi dùng HTTP.
   - Bộ `SafeJson` parser chống lỗi ép kiểu `bool` thay `num` và không biến lỗi thành số 0 giả.
2. **Ubus RPC, SSH & Hardware Detection (`Phase 2`)**:
   - Tự động phát hiện RPC object (`ubus list *`) và báo rõ nếu thiếu quyền ACL.
   - Đọc `system.board`, `system.info`, `/proc/cpuinfo`, `/proc/stat` (CPU% thực tế), `/sys/class/thermal/thermal_zone0/temp`, `df -k /overlay`, `network.interface.dump`, `network.device.status`.
3. **Dashboard thời gian thực (`Phase 3`)**:
   - 4 biểu đồ `fl_chart` (CPU, RAM, Download, Upload) chỉ vẽ từ dữ liệu thực tế; hiển thị `N/A` nếu thiếu dữ liệu.
   - Trạng thái WAN, Tailscale (chỉ đọc), RAM/Storage/Swap, số thiết bị online & bị chặn.
4. **Device Discovery đa nguồn (`Phase 4`)**:
   - Hợp nhất `luci-rpc.getDHCPLeases`, `iwinfo` (2.4 GHz / 5 GHz / RSSI), `ip neigh` (IPv4 & IPv6) / `/proc/net/arp`, và `bridge fdb show dev br-lan` (Ethernet).
   - Phân biệt `Online` thực sự, `Chỉ có DHCP lease`, `Offline`, cảnh báo **MAC ngẫu nhiên** (Private WiFi Address) và **trùng IP**, hỗ trợ đổi tên thiết bị.
5. **Access Control qua `fw4`/nftables (`Phase 5`)**:
   - Chặn/Cho phép Internet (`src='lan'`, `dest='wan'`, `family='any'` cho cả IPv4 & IPv6) theo MAC address.
   - Luôn sao lưu `/etc/config/firewall`, kiểm tra `fw4 -q check`, áp dụng `fw4 reload`, xóa `conntrack` đúng IP thiết bị, và **tự động rollback** nếu lỗi.
   - Không ảnh hưởng quản trị router (`INPUT`), thiết bị khác hoặc interface `tailscale0`.
6. **Quản lý WiFi 2.4 GHz & 5 GHz (`Phase 6`)**:
   - Xem và sửa SSID, mật khẩu, bật/tắt radio, channel, channel width với backup/rollback `/etc/config/wireless` (không thay đổi country code).
7. **Network Monitor (`Phase 7`)**:
   - Giám sát interface WAN/LAN, IPv4/IPv6, Gateway, DNS, RX/TX và công cụ Ping/Traceroute (có kiểm tra đầu vào chống command injection).
8. **System Management & Security Audit (`Phase 8`)**:
   - Xem System Logs (`logread`), trạng thái Service, Tailscale Status (chỉ đọc), kiểm toán bảo mật Firewall/ACL (cảnh báo nếu mở cổng 22/80/443 từ WAN), và Reboot có xác nhận.

---

## 2. Hướng dẫn kết nối JDCloud RE-SS-01

### Kết nối Home LAN
1. Kết nối điện thoại vào WiFi/LAN của JDCloud RE-SS-01.
2. Mở app -> tab **Công cụ** -> **Cấu hình kết nối LAN & Tailscale** -> Profile **1. Home LAN**:
   - Host: `192.168.1.1`, Port RPC: `80` (HTTP) hoặc `443` (HTTPS), SSH Port: `22`, Username: `root`, nhập mật khẩu router.
3. Nhấn **Kiểm tra kết nối** để xác nhận ubus phản hồi.

### Kết nối từ xa qua Tailscale (đã cài sẵn trên router)
1. Bật ứng dụng **Tailscale** trên điện thoại Android và đăng nhập cùng tailnet với router JDCloud.
2. Trên router, đảm bảo `uhttpd` và `dropbear` (SSH) đang lắng nghe trên địa chỉ Tailscale (hoặc `0.0.0.0`) và firewall cho phép truy cập từ interface `tailscale0`.
3. Trong app -> Profile **2. Remote Tailscale**:
   - Nhập Tailscale IP (`100.x.x.x`) hoặc MagicDNS hostname (`<tên-router>.<tailnet>.ts.net`), Port RPC & SSH tương ứng, Username `root` và mật khẩu.
4. Nhấn **Kiểm tra kết nối**. Sau khi lưu cả 2 profile, nhấn **Kết nối tự động** để app ưu tiên LAN khi ở nhà và tự chuyển sang Tailscale khi ra ngoài.

---

## 3. Build APK tự động bằng GitHub Actions

Bạn không cần cài Flutter/Android Studio trên Windows. Xem hướng dẫn tại [`GITHUB_BUILD_GUIDE_VI.md`](GITHUB_BUILD_GUIDE_VI.md). Workflow nằm ở `.github/workflows/build-android-apk.yml`; sau khi upload source vào repository và commit lên `main`, GitHub sẽ tự build APK và lưu dưới dạng Artifact.

---

## 4. Báo cáo trạng thái kiểm thử & giới hạn môi trường
- **Môi trường sandbox**: Không có Flutter SDK, Dart SDK, Android SDK và không có kết nối mạng tới router JDCloud RE-SS-01 thật.
- **Chưa thể thực hiện trong sandbox**:
  - Chạy `flutter pub get`, `flutter analyze`, `flutter test`.
  - Biên dịch file `.apk` bằng `flutter build apk --release`.
  - Kiểm thử trực tiếp trên router JDCloud RE-SS-01 thật qua LAN và Tailscale.
- **Đã hoàn thành**: Toàn bộ mã nguồn Phase 1–9 tích hợp trong một project duy nhất, bộ unit test (`safe_json_test.dart`, `connection_profile_test.dart`, `ubus_parser_test.dart`, `dashboard_metrics_test.dart`, `device_discovery_test.dart`, `firewall_service_test.dart`, `phase6_8_test.dart`) và kiểm tra cú pháp tĩnh các file Dart.
