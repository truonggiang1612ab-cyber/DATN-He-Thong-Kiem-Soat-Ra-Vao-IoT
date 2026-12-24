# Hệ thống kiểm soát ra vào | STM32F103 \& ESP32



Thiết kế và phát triển phần cứng đồ án tốt nghiệp, sử dụng STM32F103C8T6 làm bộ điều khiển trung tâm và ESP32 - WROOM-32 làm mô-đun Wi-Fi. Sơ đồ nguyên lý và PCB 2 lớp được thiết kế bằng Altium Designer.



## Thiết kế phần cứng



\- **Khối nguồn**: Sử dụng bộ chuyển đổi DC-DC LM2596-ADJ hạ áp xuống 5V và IC ổn áp tuyến tính AMS1117-3.3 tạo nguồn 3.3V cung cấp cho các khối chức năng. Tích hợp cầu chì bảo vệ quá dòng, diode Schottky SS54 chống ngược cực và hệ thống tụ lọc đầu vào, đầu ra.



\- **Khối điều khiển trung tâm**: Sử dụng vi điều khiển STM32F103C8T6 với thạch anh ngoài 8MHz, các tụ decoupling lọc nhiễu nguồn, mạch Reset và lựa chọn chế độ Boot. Tích hợp cổng SWD phục vụ nạp chương trình và gỡ lỗi.



\- **Khối truyền thông IoT**: Sử dụng ESP32-WROOM-32 hỗ trợ kết nối Wi-Fi, trao đổi dữ liệu với STM32 thông qua UART. Tích hợp mạch RC trên chân EN, nút nhấn Boot, Reset và cổng UART riêng phục vụ nạp chương trình.



\- **Khối EEPROM**: Sử dụng AT24C256 giao tiếp với STM32 thông qua I2C. Đảm nhiệm lưu trữ thông tin người dùng và lịch sử ra vào, duy trì dữ liệu ngay cả khi mất nguồn.



\- **Khối nhập và thu nhận dữ liệu xác thực**: Bao gồm bàn phím ma trận 4×4 kết nối qua GPIO, đầu đọc thẻ RFID RC522 giao tiếp SPI và cảm biến vân tay AS608 giao tiếp UART, phục vụ thu nhận dữ liệu xác thực người dùng.



\- **Khối cảm biến**: Sử dụng hai cảm biến hồng ngoại FC-51 để xác định chiều ra vào và cảm biến siêu âm HC-SR04 để phát hiện vật cản. Tích hợp mạch chia áp trên đường ECHO nhằm chuyển mức tín hiệu phù hợp với STM32.



\- **Khối hiển thị**: Sử dụng LCD 16×2 giao tiếp song song chế độ 4 bit nhằm tiết kiệm chân GPIO của vi điều khiển. Tích hợp biến trở điều chỉnh độ tương phản màn hình.



\- **Khối chấp hành và cảnh báo**: Sử dụng động cơ servo điều khiển bằng tín hiệu PWM, kết hợp tụ lọc nhằm hạn chế sụt áp và nhiễu khi động cơ hoạt động. Tích hợp LED báo trạng thái và buzzer cảnh báo âm thanh.

