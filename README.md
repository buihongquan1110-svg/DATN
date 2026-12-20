# HỆ THỐNG BÃI ĐỖ XE THÔNG MINH ỨNG DỤNG IoT-RFID VÀ COMPUTER VISION
## 1. Giới thiệu.
- Đề tài xây dựng mô hình bãi đỗ xe thông minh dạng tầng, ứng dụng công nghệ RFID, Computer Vision và IoT nhằm hỗ trợ nhận diện phương tiện, quản lý trạng thái vị trí đỗ và điều khiển cơ cấu đưa xe vào, lấy xe ra.
- Mô hình gồm 3 tầng với tổng cộng 6 vị trí đỗ xe. Hệ thống sử dụng ESP32 làm bộ điều khiển trung tâm, kết hợp giao diện Web để theo dõi và điều khiển hoạt động.
## 2. Chức năng chính.
- Nhận diện biển số xe thông qua camera.

- Sử dụng RFID để kích hoạt quy trình gửi và lấy xe.

- Quản lý trạng thái 6 vị trí đỗ xe.

- Điều khiển cơ cấu di chuyển theo hai trục X và Z.

- Điều khiển servo thực hiện thao tác đưa xe vào vị trí đỗ.

- Hỗ trợ hai chế độ điều khiển: tự động và thủ công.

- Theo dõi thông tin xe, thời gian vào và ra.

- Tính toán phí gửi xe.

- Xuất dữ liệu quản lý ra file Excel.

- Phát hiện lửa và cảnh báo trên Web, đồng thời kích hoạt còi.
## 3. Phần cứng sử dụng.
### Danh sách linh kiện
| STT | Tên linh kiện | Số lượng | Chức năng |
|:---:|---|:---:|---|
| 1 | ESP32 DOIT DEVKIT V1 | 1 | Bộ điều khiển trung tâm, xử lý tín hiệu từ cảm biến, điều khiển động cơ và kết nối Wi-Fi với giao diện Web. |
| 2 | Module RFID RC522 | 1 | Đọc thông tin từ thẻ RFID khi người dùng thực hiện thao tác gửi hoặc lấy xe. |
| 3 | Thẻ RFID | 6 thẻ | Sử dụng để kích hoạt quá trình gửi xe và lấy xe. |
| 4 | Camera | 1 | Thu thập hình ảnh biển số phương tiện phục vụ quá trình nhận diện. |
| 5 | Động cơ bước | 2 | Điều khiển cơ cấu di chuyển theo hai trục X và Z. |
| 6 | Driver A4988 | 2 | Điều khiển hoạt động của động cơ bước thông qua tín hiệu STEP và DIR từ ESP32. |
| 7 | Động cơ Servo | 1 | Điều khiển cơ cấu đẩy xe vào vị trí đỗ và thu cơ cấu về vị trí ban đầu. |
| 8 | Cảm biến giới hạn hành trình | Theo mô hình | Xác định vị trí giới hạn, hỗ trợ xác định điểm gốc cho cơ cấu di chuyển. |
| 9| Cảm biến phát hiện lửa | 1 | Phát hiện tín hiệu lửa tại khu vực bãi đỗ xe và gửi tín hiệu cảnh báo về ESP32. |
| 10 | Còi Buzzer | 1 | Phát âm thanh cảnh báo khi cảm biến phát hiện lửa. |
| 11 | Màn hình LCD 16x2 I2C | 1 | Hiển thị các thông tin trạng thái của hệ thống. |
| 12 | Bộ nguồn | Theo thiết kế | Cung cấp điện áp và dòng điện cho mạch điều khiển, động cơ và các linh kiện. |
| 13 | Dây đai truyền động | Theo mô hình | Truyền chuyển động từ động cơ đến cơ cấu di chuyển. |
| 14 | Khung mô hình bãi đỗ xe | 1 | Tạo kết cấu cơ khí gồm 3 tầng và 6 vị trí đỗ xe. |
| 15 | Dây dẫn và phụ kiện kết nối | Theo nhu cầu | Kết nối các linh kiện, cảm biến, module điều khiển và nguồn điện. |
## 4. Phần mềm sử dụng.
- Arduino IDE: Lập trình ESP32.

- Python: Xây dựng chương trình xử lý hình ảnh và nhận diện biển số.

- YOLOv8: Phát hiện và xác định vùng biển số xe.

- EasyOCR: Nhận diện ký tự trên biển số.

- Web: Quản lý phương tiện, trạng thái vị trí đỗ và điều khiển cơ cấu.

- Altium Designer: Thiết kế sơ đồ nguyên lý và mạch PCB.

## 5. Nguyên lý hoạt động.
### Chế độ tự động

- Người dùng lựa chọn chức năng gửi xe trên giao diện Web.

- Quét thẻ RFID để kích hoạt quy trình.

- Camera thu thập hình ảnh và chương trình nhận diện biển số.

- Hệ thống kiểm tra vị trí đỗ còn trống.

- ESP32 điều khiển động cơ bước di chuyển cơ cấu đến vị trí tương ứng.

- Servo thực hiện thao tác đưa xe vào vị trí đỗ.

- Trạng thái vị trí và thông tin phương tiện được cập nhật trên Web.

### Chế độ thủ công

- Người dùng lựa chọn vị trí đỗ còn trống trên Web và điều khiển cơ cấu thông qua các nút điều khiển. Hệ thống cho phép điều khiển các trục X, Z và servo.

### Chức năng cảnh báo lửa

Khi cảm biến phát hiện lửa, ESP32 kích hoạt còi cảnh báo và cập nhật trạng thái WARNING trên giao diện Web.

## 6. Kết quả thu được.
### Mô hình đã hoàn thành các chức năng cơ bản:

- Điều khiển cơ cấu di chuyển đến 6 vị trí đỗ.

- Nhận diện biển số xe bằng YOLOv8 và EasyOCR.

- Quản lý trạng thái vị trí đỗ trên Web.

- Hỗ trợ điều khiển tự động và thủ công.

- Cảnh báo khi cảm biến phát hiện lửa.

- Link video demo: https://drive.google.com/drive/u/0/folders/1FQRUS_vC01P1PHcpoDcpakj8JtvUnOkK

