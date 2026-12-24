# Hệ thống kiểm soát ra vào | Firmware và website



STM32F103C8T6 xử lý xác thực, điều khiển cửa và ghi nhận lượt ra vào tại chỗ. ESP32-WROOM-32 kết nối Wi-Fi để quản lý người dùng, đồng bộ nhật ký và nhận lệnh từ xa. Website cho phép quản trị viên quản lý tài khoản và tra cứu lịch sử ra vào.



## Kiến trúc firmware



\- **STM32 (C, STM32 HAL)**: Vòng lặp chính sử dụng máy trạng thái để xử lý giao diện, phiên xác thực, chuyển động của cửa và trình tự kích hoạt cảm biến. STM32 nhận từng byte từ ESP32 bằng ngắt UART.



\- **ESP32 (Arduino C++)**: Trao đổi lệnh và trạng thái với STM32 qua UART, đồng bộ thời gian qua NTP và gửi ngày giờ về STM32.



## Xác thực và kiểm soát ra vào



\- **Xác thực tại chỗ**: Người dùng kết hợp 2 trong 3 phương thức của cùng một tài khoản gồm thẻ RFID, vân tay và mã PIN. Quét lại cùng một phương thức chỉ được tính một lần. Menu quản trị yêu cầu tài khoản quản trị viên xác thực đủ cả ba.



\- **Điều khiển cửa**: STM32 điều khiển servo bằng PWM và phản hồi qua LCD, LED và còi. Cửa bắt đầu đóng sau 5 giây không có vật cản và mở lại nếu HC-SR04 phát hiện vật cản trong lúc đóng.



\- **Ghi nhận lượt ra vào**: STM32 dựa vào thứ tự kích hoạt hai cảm biến FC-51 để phân biệt chiều vào và ra. Sau khi cửa đóng, hệ thống chỉ ghi nhật ký khi xác định được chiều di chuyển.



## Quản lý người dùng và dữ liệu



\- **Tài khoản**: ESP32 chuyển lệnh thêm hoặc xóa người dùng từ Firebase sang STM32 và chờ xác nhận trước khi cập nhật kết quả. Người dùng mới nhập mã kích hoạt 6 chữ số trên bàn phím để thiết lập tài khoản.



\- **Lưu trữ**: EEPROM AT24C256 lưu hồ sơ người dùng, thông tin thẻ và 10 lượt ra vào gần nhất theo cơ chế ghi vòng. Mẫu vân tay được lưu trên cảm biến AS608.



\- **Đồng bộ**: ESP32 lưu tạm nhật ký trên LittleFS và gửi lên Firebase khi có kết nối. Các bản ghi chưa gửi thành công được giữ lại để thử lại.



## Giám sát và cảnh báo



\- **Blynk**: Khởi động lại STM32, xem nhật ký và hiển thị nội dung LCD. STM32 từ chối lệnh mở cửa từ xa khi có người đang thao tác tại chỗ.



\- **Telegram**: Khi người dùng xác thực bằng thẻ, vân tay hoặc mã PIN khẩn cấp, cửa vẫn mở theo quy trình thông thường. ESP32 chờ thông tin lượt ra vào tương ứng để gửi cảnh báo.



## Website quản lý và giám sát



Website sử dụng HTML, CSS và JavaScript. Firebase Realtime Database kết nối website với ESP32 và tự động cập nhật danh sách người dùng, lịch sử ra vào và trạng thái xử lý lệnh.



\- **Đăng nhập**: Firebase Authentication xác thực email và mật khẩu, duy trì phiên đăng nhập và hỗ trợ đăng xuất.



\- **Quản lý người dùng**: Quản trị viên có thể thêm hoặc xóa tài khoản, khai báo tầng và phòng, tạo mã kích hoạt dùng một lần gồm 6 chữ số và theo dõi kết quả xử lý từ thiết bị.



\- **Thống kê**: Website tổng hợp lượt vào, lượt ra và lần ra vào gần nhất của từng người. Số người đang ở bên trong được tính theo bản ghi vào hoặc ra gần nhất của mỗi người.



\- **Tra cứu và xuất báo cáo**: Lọc lịch sử theo tên, ngày, tháng, năm, trạng thái, tầng hoặc phòng. Có thể xuất kết quả đã lọc sang Excel hoặc PDF.

