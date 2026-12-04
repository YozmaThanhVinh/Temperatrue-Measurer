# Temperatrue-measure


Dự án: Mô phỏng hệ thống đo nhiệt độ và cảnh báo 3 mức bằng ESP32
1. Giới thiệu
Dự án xây dựng một hệ thống mô phỏng đo nhiệt độ môi trường bằng
ESP32 kết hợp với cảm biến DHT22. Dựa trên nhiệt độ cảm biến
cung cấp, ESP32 phân loại nhiệt độ thành ba mức và điều khiển ba đèn LED
tương ứng:

LED xanh: Nhiệt độ thấp.
LED vàng: Nhiệt độ trung bình.
LED đỏ: Nhiệt độ cao.
Nhiệt độ đo được và trạng thái cảnh báo được hiển thị trên Serial
Monitor của Wokwi.

Phạm vi thực hiện: Dự án chỉ chạy mô phỏng trên nền tảng Wokwi,
không yêu cầu lắp ráp mạch thật hoặc sử dụng Arduino IDE cài trên máy
tính.

2. Mục tiêu dự án
Tìm hiểu cấu tạo cơ bản và chức năng của bo mạch ESP32.
Tìm hiểu cảm biến DHT22 và cách cảm biến cung cấp dữ liệu nhiệt độ.
Thiết kế sơ đồ kết nối ESP32, DHT22 và ba đèn LED trên Wokwi.
Viết chương trình để ESP32 đọc dữ liệu nhiệt độ theo chu kỳ khoảng
1--2 giây.
Sử dụng điều kiện if/else để phân loại nhiệt độ thành ba mức:
thấp, trung bình và cao.
Điều khiển LED tương ứng với từng mức nhiệt độ.
Hiển thị nhiệt độ và trạng thái cảnh báo trên Serial Monitor.
Kiểm thử hệ thống bằng cách thay đổi giá trị nhiệt độ trong mô
phỏng, bao gồm cả các giá trị gần ngưỡng phân chia.
3. Linh kiện và công cụ sử dụng
               STT Linh kiện /                 Số lượng Chức năng
                   Công cụ                              
                 1 ESP32 DevKit                       1 Bộ điều khiển
                                                        trung tâm, đọc
                                                        và xử lý dữ
                                                        liệu

                 2 Cảm biến DHT22                     1 Đo nhiệt độ môi
                                                        trường (cảm
                                                        biến cũng có
                                                        khả năng đo độ
                                                        ẩm)

                 3 LED xanh                           1 Báo nhiệt độ
                                                        thấp

                 4 LED vàng                           1 Báo nhiệt độ
                                                        trung bình

                 5 LED đỏ                             1 Báo nhiệt độ
                                                        cao

                 6 Điện trở hạn                       3 Hạn chế dòng
                   dòng LED                             điện qua LED

                 7 Breadboard                         1 Bố trí linh
                                                        kiện trong sơ
                                                        đồ mô phỏng

                 8 Dây nối                 Theo nhu cầu Kết nối các
                                                        chân linh kiện

                 9 Wokwi                     1 nền tảng Thiết kế mạch,
                                                        viết code và
                                                        chạy mô phỏng
Lưu ý: Các linh kiện trên đều được sử dụng dưới dạng linh kiện ảo
trong Wokwi. Không cần mua linh kiện vật lý.

4. Nguyên lý hoạt động
DHT22 đo nhiệt độ và gửi dữ liệu đến ESP32 thông qua chân DATA.
ESP32 đọc dữ liệu nhiệt độ theo chu kỳ đã lập trình.
Chương trình so sánh nhiệt độ với hai ngưỡng đã lựa chọn.
ESP32 bật LED tương ứng và tắt hai LED còn lại.
Nhiệt độ cùng trạng thái hiện tại được in ra Serial Monitor.
Quy ước ba mức cảnh báo
Ngưỡng dưới đây là ngưỡng thử nghiệm minh họa của dự án và có thể
điều chỉnh trong chương trình.

Nhiệt độ Mức cảnh báo LED

Dưới 25°C Thấp Xanh
Từ 25°C đến 30°C (bao gồm hai mốc) Trung bình Vàng
Trên 30°C Cao Đỏ

5. Sơ đồ kết nối
Điền hoặc cập nhật chân kết nối theo sơ đồ mạch thực tế trên Wokwi.

Linh kiện Chân linh kiện Chân ESP32

DHT22 VCC 3V3
DHT22 GND GND
DHT22 DATA GPIO 4 (có thể điều chỉnh theo mạch)
LED xanh Chân điều khiển GPIO 17 (có thể điều chỉnh theo mạch)
LED vàng Chân điều khiển GPIO 14 (có thể điều chỉnh theo mạch)
LED đỏ Chân điều khiển GPIO 16 (có thể điều chỉnh theo mạch)

Mỗi LED cần mắc nối tiếp với điện trở hạn dòng. Kiểm tra lại sơ đồ và số
GPIO trong file mô phỏng trước khi chạy.

6. Kiểm thử mô phỏng
Có thể thay đổi nhiệt độ của DHT22 trong Wokwi để kiểm tra các trường
hợp:

Nhiệt độ đầu vào Kết quả mong đợi
            24°C LED xanh sáng
            25°C LED vàng sáng
            28°C LED vàng sáng
            30°C LED vàng sáng
            31°C LED đỏ sáng
Khi kiểm thử, ghi lại kết quả thực tế, chụp ảnh hoặc quay video màn hình
để làm minh chứng cho báo cáo.

7. Sản phẩm dự kiến
Sơ đồ mạch mô phỏng ESP32, DHT22 và ba LED trên Wokwi.
Chương trình điều khiển ESP32 có chú thích.
Mô phỏng hoạt động đủ ba mức cảnh báo.
Kết quả hiển thị nhiệt độ và trạng thái trên Serial Monitor.
Bảng kiểm thử và ảnh/video minh chứng.
Báo cáo tổng kết và slide thuyết trình.
8. Công cụ và tài liệu tham khảo
Wokwi -- Online Electronics Simulator
Wokwi -- ESP32
DevKit
Wokwi -- DHT22
Espressif -- ESP32
Documentation
Adafruit -- DHT Sensor
Library
9. Thành viên thực hiện
Cao Thành Vinh
Nguyễn Thị Thanh Thương
Ghi chú: Đây là dự án học tập ở quy mô mô phỏng. Các ngưỡng nhiệt độ
chỉ phục vụ kiểm thử logic cảnh báo, không được xem là tiêu chuẩn an
toàn nhiệt độ cho môi trường thực tế.





⋮⋮⋮⋮
