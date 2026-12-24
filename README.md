# Hệ thống kiểm soát ra vào tích hợp IoT



Đồ án tốt nghiệp kết hợp thiết kế PCB hai lớp, lập trình firmware và xây dựng website quản lý ra vào. STM32F103C8T6 xử lý xác thực và điều khiển cửa tại chỗ. ESP32-WROOM-32 giao tiếp với STM32 qua UART để đồng bộ dữ liệu và nhận lệnh từ xa qua Wi-Fi.



## Chức năng chính



\- **Xác thực đa yếu tố**: Người dùng kết hợp 2 trong 3 phương thức của cùng một tài khoản gồm thẻ RFID, vân tay và mã PIN. Truy cập menu quản trị trên thiết bị yêu cầu đủ cả 3 phương thức.



\- **Ghi nhận lượt ra vào**: Hai cảm biến hồng ngoại xác định hướng di chuyển để phân biệt lượt vào và lượt ra. Khi mất mạng, ESP32 lưu tạm nhật ký và đồng bộ lại khi có kết nối.



\- **Quản lý trên website**: Quản trị viên có thể thêm hoặc xóa người dùng, tra cứu lịch sử theo thời gian, tầng và phòng, đồng thời xuất báo cáo Excel hoặc PDF.



\- **Điều khiển và cảnh báo**: Blynk hỗ trợ reset mcu stm32 và xem nhật ký. Khi người dùng xác thực bằng thông tin khẩn cấp, hệ thống gửi cảnh báo qua Telegram sau khi ghi nhận lượt ra vào.



## Công nghệ sử dụng



**Phần cứng**: Altium Designer, PCB 2 lớp, STM32F103C8T6, ESP32-WROOM-32



**Firmware**: C, STM32 HAL, Arduino C++, UART, SPI, I²C, PWM



**Website và IoT**: HTML, CSS, JavaScript, Firebase Authentication, Firebase Realtime Database, Blynk, Telegram

