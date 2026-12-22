# Lịch sử thay đổi (Changelog)

Mọi thay đổi đáng chú ý của **My Widget cho HONOR MagicOS** được ghi theo từng bản phát hành (`arm64-v8a`, Android 13 trở lên). Ngày ghi theo giờ Việt Nam (`UTC+7`).

## [0.5.11] - 2026-12-22
### Đã thêm
- Tab **Thời tiết** có sáu biểu tượng động chạy ngoại tuyến. Rive hiển thị nắng, Lottie hiển thị mây, mưa, dông, tuyết và sương mù.
- Thêm sóng nước cho **Uống nước**, vòng năng lượng cho **Pin thông minh** và ba vòng đồng tâm cho **Hiệu năng máy**. Các vòng chuyển động trong bộ sưu tập và hiển thị số liệu theo lần cập nhật trên màn hình chính.
- Bổ sung giọt nước đọng và trượt trên kính khi chọn hiệu ứng mưa.

### Đã sửa
- Tên phường, xã dài tự xuống dòng trên thẻ thời tiết. **Lịch tháng mini** dành riêng một dòng cho tháng và năm.
- Các thẻ pin và uống nước cập nhật khi thay đổi tùy chọn hiệu ứng thời tiết cho mọi widget.

## [0.5.10] - 2026-12-22
### Đã sửa
- Sửa lỗi **INSTALL_FAILED_TEST_ONLY** khi cài bản 0.5.9. Có thể cập nhật trực tiếp từ 0.5.8 mà không cần gỡ ứng dụng.

## [0.5.9] - 2026-12-22
### Đã thêm
- **Pin thông minh 2 × 2** hiển thị mức pin, trạng thái sạc, nhiệt độ và số chu kỳ trên thiết bị hỗ trợ. Chạm thẻ để cập nhật cả hai mẫu.
- **Pin thông minh 4 × 2** bổ sung điện áp và công suất sạc ước tính tại pin. Dấu **—** cho biết thông số không có hoặc không áp dụng.

## [0.5.8] - 2026-12-22
### Đã thêm
- **Bật/tắt giờ trên widget khác**: thêm 3 công tắc **Ẩn / Hiện** riêng cho **Lịch và thời tiết**, **Lịch gọn** và **Bản đồ Việt Nam** trong tab **Đồng hồ → Giờ trên widget khác** (mặc định **Ẩn** để tránh lặp giờ với widget Đồng hồ, vẫn giữ hiệu ứng kính lỏng gốc MagicOS).

## [0.5.7] - 2026-12-21
### Đã thêm
- **Lịch sử cập nhật trong ứng dụng**: mở offline bằng nút **Lịch sử cập nhật** hoặc chạm dòng phiên bản trong tab **Cài đặt**, hiển thị dạng modal kính lỏng kèm huy hiệu bản hiện tại.

## [0.5.6] - 2026-12-21
### Đã sửa
- **Thanh điều hướng kính lỏng**: khi kéo qua các tab chỉ trượt giọt kính và rung nhẹ, chỉ chuyển trang sau khi thả tay; tự trả mượt về tab cũ nếu thao tác bị hủy.

## [0.5.5] - 2026-12-19
### Đã thay đổi
- **Thẻ Lịch và thời tiết**: tách nhiệt độ/thời tiết ở trên và tên xã/phường ở dưới, giữ mỗi dòng gọn trên 1 hàng không bị xuống dòng.

## [0.5.4] - 2026-12-19
### Đã sửa
- Sửa cắt chữ thời tiết/xã phường trên thẻ **Lịch và thời tiết** và chữ **Uống nước** (kèm vòng tự co giãn) trên thẻ **Uống nước**.

### Đã nâng cấp
- **Không khí & UV**: vòng phổ US AQI kính lỏng có vạch ngưỡng `50/100/150/200`, thanh quang học PM2.5/PM10/UV, hiện tên xã/phường và pill giờ cập nhật.
- **Tỷ giá ngoại tệ**: lưới 2 × 2 ô kính lỏng, thêm quy đổi nhanh `100¥` / `1k₩` và mũi tên biến động `▲+`/`▼−`.
- **Hiệu năng máy**: thanh bộ nhớ quang học và màu cảnh báo khi tải/bộ nhớ ≥ 85% hoặc pin ≤ 20% / đang sạc.

## [0.5.3] - 2026-12-19
### Đã thêm
- **Phường/xã cho thời tiết**: khi chọn **Dùng vị trí của tôi**, tự dùng `LocationResolver` để hiển thị tên xã/phường (dạng gọn trên thẻ 4 × 2 / 2 × 2, đầy đủ trong app) thay cho "Tại đây".

### Đã thay đổi
- **Thẻ Lịch và thời tiết**: đổi vòng CPU từ `GHz` sang `%` đồng bộ với RAM, GPU và widget **Hiệu năng máy**.

## [0.5.2] - 2026-12-19
### Đã nâng cấp
- Sinh lại 12 tệp Nine-Patch viền kính (`widget_tile`, `widget_pill`, `widget_badge_*`) theo mô hình quang học SDF, pháp tuyến 3D cung tròn, Schlick Fresnel, phản quang kép 235° và tán sắc RGB nhẹ dọc rìa; giữ tâm trong suốt thoáng cho nền kính gốc MagicOS.
- Nâng cấp chữ số đồng hồ kính lỏng (`GlassDigits`) bằng EDT chính xác kết hợp pháp tuyến 3D, Fresnel và viền độ dày kính.
- Đồng bộ mô hình quang học 3D cho viên ngày hôm nay trên thẻ **Lịch và thời tiết**.

## [0.5.1] - 2026-12-19
### Đã nâng cấp
- **Thanh điều hướng iOS 26 Liquid Glass**: thiết kế dock nổi `58dp` với đĩa chọn mờ khi nghỉ, điểm nhấn xanh iOS (`#66D4FF`) và giọt kính phóng đại tán sắc khi nhấn/kéo/chuyển tab.
- **Chuyển động & chuyển trang đồng bộ**: co giãn đàn hồi theo vận tốc, rung nhẹ qua từng tab, hiệu ứng trượt/thu phóng chiều sâu, parallax nền Aurora và chạm lại tab đang mở để cuộn về đầu trang.

## [0.5.0] - 2026-12-19
### Đã thay đổi
- Chuyển toàn bộ giao diện bên trong ứng dụng sang **Kotlin + Jetpack Compose** với **Kyant0 Backdrop 2.0** (AGSL `RuntimeShader` trên Android 13+).
- Nâng cấp 3 vòng đo CPU/RAM/GPU với vành kính 235° rãnh lõm, lõi trong suốt, dải `SweepGradient`, bloom Gaussian và hạt ngọc sáng đầu kim.
- Giữ nguyên 15 widget Liquid Glass gốc của MagicOS và khóa ký release cố định.

## [0.4.12] - 2026-12-19
### Đã thêm
- Hiệu ứng chuyển động trên widget **Bản đồ Việt Nam** 4 × 2: viền đất liền phát sáng kèm tia sáng chạy dọc bờ biển và vòng sonar xanh băng quanh Phú Quốc, Côn Đảo, Hoàng Sa, Trường Sa (vẫn giữ vùng biển trong suốt để lộ nền kính).

## [0.4.11] - 2026-12-18
### Đã thêm
- Mở rộng lên bộ **15 widget Liquid Glass gốc** cho MagicOS.
- Cơ chế kiểm tra, tải, xác minh SHA-256 và cài bản cập nhật trực tiếp trong tab **Cài đặt** từ GitHub Releases.
- Khóa ký release cố định mới (người dùng từ `0.4.10` trở xuống cần gỡ bản cũ trước khi cài).

### Đã nâng cấp
- Tối ưu hiệu năng cuộn; tạm dừng hiệu ứng khi widget ngoài khung nhìn.
- Cải thiện nhãn xã/phường trên **Bản đồ Việt Nam**, vòng đo trên **Hiệu năng máy** và viên ngày hôm nay trên thẻ lịch.

## [0.4.10] - 2026-12-15
### Phát hành ban đầu trên kho tải
- Gồm 3 mẫu widget: **Lịch và thời tiết** (4 × 2), **Lịch gọn** (2 × 2) và **Đồng hồ** (4 × 2).
- Dùng nền Liquid Glass gốc của MagicOS và khóa ký release mới.
