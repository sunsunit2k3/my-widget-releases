# My Widget cho HONOR MagicOS

Bộ **17 widget Liquid Glass gốc** dành cho màn hình chính HONOR MagicOS, gồm giờ, lịch âm dương Việt Nam, thời tiết, chất lượng không khí & UV, bản đồ Việt Nam, giá xăng dầu, giá vàng, tỷ giá ngoại tệ, thông tin máy, pin thông minh, ghi chú, đếm ngược, uống nước và mã QR.

Giao diện bên trong ứng dụng dùng **Jetpack Compose** và **Kyant0 Backdrop** (hiệu ứng kính lỏng AGSL thời gian thực trên Android 13+), còn các thẻ trên màn hình chính dùng cơ chế **Liquid Glass gốc của launcher MagicOS**.

## Tải xuống

- **Bản mới nhất:** [Tải APK tại GitHub Releases](https://github.com/sunsunit2k3/my-widget-releases/releases/latest)
- **Yêu cầu:** Thiết bị Android 13 (API 33) trở lên, kiến trúc `arm64-v8a` (tối ưu cho HONOR MagicOS).
- **Cập nhật tự động:** Từ bản đã cài, vào **Cài đặt → Kiểm tra cập nhật** để tải và cài đè bản mới.
- **Lịch sử thay đổi:** [CHANGELOG.md](CHANGELOG.md)

> Kho này chỉ chứa bản cài đặt APK. Hai mục **Source code** do GitHub tự tạo chỉ gồm tài liệu phát hành.

## Danh sách 17 widget

| Widget | Kích thước | Nội dung chính |
|---|---|---|
| Lịch và thời tiết | 4 × 2 | Giờ, lịch âm dương theo tuần, thời tiết kèm tên xã/phường và 3 vòng đo CPU/RAM/GPU (`%`) |
| Lịch gọn | 2 × 2 | Giờ, ngày dương/âm, nhiệt độ và vị trí |
| Đồng hồ kính lỏng | 4 × 2 | Giờ và phút kiểu số kính lỏng hoặc chữ trắng, hiệu ứng lật |
| Bản đồ Việt Nam | 4 × 2 | Bản đồ địa hình ngoại tuyến (có Phú Quốc, Côn Đảo, Hoàng Sa, Trường Sa), chấm vị trí & địa chỉ xã/phường |
| Pin thông minh | 2 × 2 | Mức pin, trạng thái sạc, nhiệt độ và số chu kỳ trên thiết bị hỗ trợ từ Android 14 |
| Pin thông minh · Chi tiết | 4 × 2 | Thêm điện áp và công suất sạc ước tính tại pin |
| Hiệu năng máy | 4 × 2 | Vòng đo CPU (kèm GHz), RAM, GPU/Pin, nhiệt độ pin và thanh bộ nhớ quang học |
| Không khí & UV | 4 × 2 | Vòng phổ US AQI có vạch ngưỡng, PM2.5, PM10, tia UV và tên xã/phường |
| Tỷ giá ngoại tệ | 4 × 2 | USD, EUR, JPY, KRW sang VND trên lưới 2 × 2, quy đổi nhanh `100¥` / `1k₩` và biến động |
| Giá xăng dầu | 4 × 2 | E10 RON 95-III, E5 RON 92-II và DO 0,05S-II của Petrolimex Vùng 1 |
| Giá vàng | 4 × 2 | Giá mua/bán vàng miếng SJC và nhẫn trơn PNJ TP.HCM |
| Lịch vạn niên | 4 × 2 | Ngày dương lớn, âm lịch, Can Chi ngày/tháng/năm và đếm ngược ngày lễ Việt Nam |
| Lịch tháng mini | 4 × 2 | Lịch tháng dương kèm ngày âm, đánh dấu Mùng 1 và Rằm |
| Ghi chú nhanh | 4 × 2 | Ghi chú và lời nhắc ngay trên màn hình chính, hỗ trợ nhiều thẻ độc lập |
| Đếm ngược ngày | 2 × 2 | Đếm ngày tới sự kiện quan trọng, hỗ trợ nhiều widget riêng |
| Uống nước | 2 × 2 | Theo dõi số ly mỗi ngày (`+1` / `−`), tự đặt lại lúc 00:00 |
| Mã QR | 2 × 2 | Tự tách sạch phần mã QR dạng kính lỏng, chạm để phóng to, hỗ trợ nhiều mã |

## Tính năng trong ứng dụng

- **Hiệu ứng thời tiết:** Tự động (Nắng, Mưa, Tuyết, Bụi) theo thời tiết & AQI hiện tại, hoặc chọn cố định / tắt cho thẻ Lịch & Thời tiết hoặc toàn bộ widget.
- **Vị trí linh hoạt:** Chọn một trong 8 thành phố có sẵn hoặc bật **Dùng vị trí của tôi** để hiện tên xã/phường.
- **Tùy chỉnh đồng hồ:** Định dạng Hệ thống / 12 giờ / 24 giờ và kiểu chữ số (Kính lỏng / Trắng).
- **Cập nhật nhanh:** Các thẻ tỷ giá, giá xăng dầu, giá vàng, AQI và hiệu năng máy đều hỗ trợ chạm trực tiếp để làm mới.

## Cài đặt & sử dụng

1. Tải tệp `MyWidget-<phiên bản>-arm64-v8a.apk` từ [Releases mới nhất](https://github.com/sunsunit2k3/my-widget-releases/releases/latest).
2. Mở tệp APK để cài đặt (hoặc chạy `adb install -r MyWidget-<phiên bản>-arm64-v8a.apk`).
3. Mở **My Widget → Widgets**, chọn mẫu rồi bấm **Ghim** (hoặc thêm từ danh sách widget của màn hình chính).

> **Về thông báo quét Play Protect:** Khi cài hoặc cập nhật APK ngoài Google Play, Google Play Protect có thể yêu cầu quét mỗi bản mới (mất vài giây). Đây là cơ chế mặc định với tệp cài ngoài Store; mọi bản phát hành đều dùng chung khóa ký cố định để cập nhật đè an toàn.

## Nguồn dữ liệu & quyền riêng tư

- **Thời tiết, không khí & UV:** [Open-Meteo](https://open-meteo.com/). Tọa độ gửi tới API thời tiết được làm tròn đến 2 chữ số thập phân.
- **Địa chỉ xã/phường:** OpenStreetMap Nominatim, BigDataCloud và Android Geocoder khi người dùng cấp quyền vị trí.
- **Thị trường & tỷ giá:** [Petrolimex](https://www.petrolimex.com.vn/), [PNJ](https://www.pnj.com.vn/site/gia-vang) và ExchangeRate-API (`open.er-api.com`).
- **Dữ liệu cá nhân:** Ảnh QR, ghi chú, đếm ngược và số ly nước lưu cục bộ trong bộ nhớ riêng của ứng dụng (`allowBackup="false"`). Màn hình xem QR phóng to bật `FLAG_SECURE`.
- **Hiệu ứng kính lỏng:** Phụ thuộc khả năng dựng nền của launcher MagicOS; trên launcher khác, giao diện thẻ có thể khác biệt.
