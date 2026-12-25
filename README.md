# Hệ thống tưới cây tự động trên ESP32

**Đồ án môn Thiết kế hệ thống nhúng · Nhóm 11, lớp 169119 · Đại học Bách khoa Hà Nội, 2026**

ESP32 tự quyết định khi nào cần tưới và bật bơm trong bao lâu. Chương trình ước tính giai đoạn sinh trưởng của cây từ tổng nhiệt tích lũy qua từng ngày, chọn ngưỡng độ ẩm đất cho giai đoạn đó rồi điều chỉnh thời gian tưới theo nhiệt độ và độ ẩm không khí.

Hệ thống dùng FreeRTOS để điều khiển bơm và gửi dữ liệu qua Wi-Fi/MQTT lên ThingsBoard. Khi mất kết nối, ESP32 vẫn điều khiển tưới tại chỗ. Sau khi tắt bơm, hệ thống đo lại độ ẩm đất để cập nhật quyết định tiếp theo.

**Nhóm thực hiện** · Nguyễn Trung Phong, Lương Thị Ngọc Hà và Trần Triệu Hoàng Nam

**Giảng viên hướng dẫn** · Nguyễn Cảnh Quang

[Đọc báo cáo thiết kế hệ thống nhúng](B%C3%A1o%20c%C3%A1o%20nh%C3%BAng.docx)

## ESP32 quyết định tưới như thế nào?

Với cùng độ ẩm đất **48%**, ở giai đoạn 1 hệ thống chọn thời gian tưới cơ bản là **5 giây**. Sang giai đoạn 2, đất đã đủ ẩm nên bơm tắt. Nếu ở giai đoạn 1 nhiệt độ không khí là 34 °C và độ ẩm không khí là 60%, thời gian tưới tăng lên **8 giây** khi đã đủ thời gian nghỉ giữa hai lần tưới.

### Ước tính giai đoạn sinh trưởng

ESP32 ghi nhận nhiệt độ cao nhất và thấp nhất trong ngày từ DHT22. Khi chốt ngày, chương trình tính nhiệt tích lũy trong ngày (GDD) với nhiệt độ cơ sở 10 °C và cộng vào tổng tích lũy (CGDD) một lần.

```text
GDD  = max(0, (T_max + T_min) / 2 − 10)
CGDD = tổng GDD của các ngày đã chốt
```

Ví dụ, nếu nhiệt độ dao động từ 24 °C đến 35 °C, GDD của ngày đó là 19,5. ESP32 dùng giờ Việt Nam (UTC+7) đồng bộ qua NTP để xác định ngày. CGDD được lưu trong RAM nên mỗi lần khởi động lại, hệ thống bắt đầu từ giai đoạn 1 với CGDD bằng 0.

### Ngưỡng độ ẩm và thời gian tưới

Bảng dưới đây ghi thời gian chạy bơm cơ bản trước khi hiệu chỉnh theo môi trường. Giá trị `H` là độ ẩm đất tính từ trung bình 12 mẫu ADC.

| Giai đoạn | CGDD | Điều kiện tắt bơm | Thời gian tưới cơ bản |
| --- | --- | --- | --- |
| 1 | Dưới 300 | H ≥ 55% | 5 giây nếu 40% ≤ H < 55% · 8 giây nếu 25% ≤ H < 40% · 15 giây nếu H < 25% |
| 2 | Từ 300 đến dưới 700 | H ≥ 45% | 10 giây nếu 30% ≤ H < 45% · 18 giây nếu H < 30% |
| 3 | Từ 700 trở lên | H ≥ 40% | 10 giây nếu 25% ≤ H < 40% · 20 giây nếu H < 25% |

Chương trình chỉ cho phép bắt đầu lần tưới mới sau **ít nhất 30 phút** kể từ lúc bắt đầu lần trước. Nếu cảm biến đất báo lỗi, bơm được giữ ở trạng thái tắt. Nếu DHT22 báo lỗi, hệ thống giữ giai đoạn gần nhất và dùng thời gian tưới cơ bản khi dữ liệu đất hợp lệ.

## Kiến trúc FreeRTOS

Năm tác vụ trao đổi dữ liệu qua hàng đợi (queue). Hai mutex bảo vệ dữ liệu cảm biến và trạng thái bơm mới nhất. Watchdog giám sát các tác vụ với thời gian chờ 30 giây.

| Tác vụ | Lõi ESP32 | Ưu tiên | Công việc |
| --- | --- | --- | --- |
| `Task_Sensor` | 1 | 3 | Đọc DHT22 và cảm biến đất theo chu kỳ 60 giây. |
| `Task_Control` | 1 | 4 | Tính GDD, chọn thời gian tưới và gửi lệnh bật, tắt bơm. |
| `Task_Actuator` | 1 | 5 | Điều khiển GPIO 26 và báo trạng thái bơm theo lệnh đã thực hiện. |
| `Task_Feedback` | 1 | 3 | Khi nhận trạng thái `OFF`, chờ 1 giây rồi đo lại độ ẩm đất và gửi kết quả cho Control và Cloud. |
| `Task_Cloud` | 0 | 2 | Quản lý Wi-Fi, NTP và MQTT. Gửi dữ liệu mới nhất lên ThingsBoard mỗi giây. |

Các tác vụ và hàng đợi được khởi tạo trong [main.cpp](src/main.cpp). Mã xử lý nằm trong các mô-đun [đọc cảm biến](src/sensing.cpp), [điều khiển tưới](src/control.cpp), [điều khiển bơm](src/actuator.cpp) và [kết nối ThingsBoard](src/cloud.cpp).

## Phần cứng và đấu nối

Cấu hình PlatformIO sử dụng ESP32 DOIT DevKit V1 với Arduino framework. Bảng chân dưới đây theo [config.h](include/config.h).

| Thiết bị | Kết nối với ESP32 |
| --- | --- |
| DHT22 | DATA → GPIO 27 |
| Cảm biến độ ẩm đất điện dung | AOUT → GPIO 34 (ADC 12 bit) |
| Relay hoặc mạch công suất điều khiển bơm | Tín hiệu điều khiển từ GPIO 26 |

Thiết kế sử dụng bơm mini DC 3–5 V và adapter 5 V–2 A. Bơm lấy nguồn từ adapter qua mạch điều khiển. Hai cảm biến dùng nguồn 3,3 V và GND của ESP32.

## Chạy thử

1. Mở thư mục dự án trong VS Code có cài PlatformIO. Chọn môi trường `esp32doit-devkit-v1` trong [platformio.ini](platformio.ini).
2. Trong `include/config.h`, đặt `PUMP_ACTIVE_HIGH` theo mức kích của mạch bơm. Hiệu chuẩn `SOIL_ADC_DRY` và `SOIL_ADC_WET` theo cảm biến thực tế. Giá trị mặc định lần lượt là 3400 và 1200.
3. Điền tên Wi-Fi, mật khẩu, địa chỉ máy chủ và token thiết bị ThingsBoard vào các biến `WIFI_SSID`, `WIFI_PASSWORD`, `THINGSBOARD_HOST` và `THINGSBOARD_TOKEN`.
4. Kết nối ESP32 qua USB, chọn **Build**, **Upload** rồi mở **Serial Monitor** ở 115200 baud.

Theo dõi `H_soil`, `current_stage`, `control_status` và `pump_state` trong log `[Telemetry]` hoặc trên ThingsBoard. ESP32 gửi dữ liệu JSON qua chủ đề MQTT `v1/devices/me/telemetry`. Để so sánh độ ẩm đất trước và sau khi tưới, xem giá trị `H_soil` trước khi bơm bật và dòng `[Feedback]` sau khi bơm tắt.
