# Access Control System V2 – 4\_Layer PCB



## Giới thiệu dự án



\- Thiết kế bo mạch điều khiển hệ thống kiểm soát ra vào sử dụng STM32F103 và ESP32, hỗ trợ xác thực bằng thẻ RFID, vân tay, mật khẩu và kết nối Wi-Fi.



\- Dự án được phát triển từ phiên bản PCB 2 lớp của đồ án tốt nghiệp lên PCB 4 lớp nhằm cải thiện khả năng phân phối nguồn, bố trí linh kiện và tổ chức đường tín hiệu.



## Cấu trúc PCB 4 lớp



|**Layer**|**Tên lớp**|**Chức năng**|
|-|-|-|
|L1|Top Layer|Linh kiện, tín hiệu và GND|
|L2|Ground Layer|Mặt phẳng GND|
|L3|Power Layer|Phân phối nguồn 5V và 3.3V|
|L4|Bottom Layer|Tín hiệu và GND|



## Kỹ thuật thiết kế PCB



\- Thiết kế PCB 4 lớp bằng Altium Designer.



\- Phân chia linh kiện theo từng khối chức năng.



\- Thiết lập Design Rules cho từng nhóm đường mạch.



\- Sử dụng Ground Plane riêng trên Layer 2.



\- Phân chia vùng nguồn 5V và 3.3V trên Layer 3.



\- Sử dụng Polygon Pour cho các vùng đồng.



\- Bổ sung 77 GND stitching vias.



\- Thiết lập vùng Keepout cho anten ESP32.



\- Bố trí tụ decoupling gần vi điều khiển.



\- Routing đa lớp với các góc chuyển hướng 45 độ.



\- Kiểm tra thiết kế bằng DRC.



Dự án hiện đã hoàn thành giai đoạn thiết kế phần cứng và dựng mô hình PCB 3D. Chưa tiến hành sản xuất và kiểm thử phần cứng thực tế.

