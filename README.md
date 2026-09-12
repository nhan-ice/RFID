# Máy chấm công bằng RFID sử dụng ESP32

## 1. Giới thiệu

Dự án xây dựng một hệ thống chấm công tự động sử dụng công nghệ RFID trên nền tảng vi điều khiển ESP32. Người dùng quét thẻ RFID tại đầu đọc RC522, ESP32 xác thực mã UID, phản hồi trạng thái bằng LED và còi, đồng thời gửi dữ liệu chấm công lên Google Sheets thông qua kết nối Wi-Fi.

Mục tiêu của mô hình là tạo ra một hệ thống điểm danh đơn giản, phản hồi nhanh, có khả năng lưu trữ dữ liệu theo thời gian thực và có thể mở rộng thành giải pháp quản lý ra vào trong trường học, văn phòng hoặc khu vực kiểm soát. Nội dung này được tổng hợp từ báo cáo dự án, đồng thời đã loại bỏ toàn bộ thông tin cá nhân.

## 2. Chức năng chính

- Đọc và nhận dạng thẻ RFID Mifare S50 bằng module RC522.
- Đọc UID qua giao tiếp SPI giữa RC522 và ESP32.
- Xác thực thẻ theo danh sách UID hợp lệ.
- Chấm công theo hai trạng thái **VÀO / RA**.
- Dùng nút nhấn để chuyển đổi trạng thái VÀO / RA.
- LED hiển thị trạng thái hệ thống.
- Buzzer phản hồi khi quét thẻ thành công hoặc không hợp lệ.
- Kết nối Wi-Fi và gửi dữ liệu lên Google Apps Script / Google Sheets.
- Chống dội thẻ bằng cơ chế thời gian chờ tối thiểu 2 giây.
- Tách tác vụ đọc thẻ và giao tiếp mạng bằng FreeRTOS để giảm hiện tượng chặn khi mạng có độ trễ.

## 3. Kiến trúc hệ thống

```text
       ┌────────────────────┐
       │    Thẻ RFID        │
       │  Mifare S50        │
       └─────────┬──────────┘
                 │ UID
                 ▼
       ┌────────────────────┐
       │     RC522          │
       │   Bộ đọc RFID      │
       └─────────┬──────────┘
                 │ SPI
                 ▼
       ┌────────────────────┐
       │       ESP32        │
       │ Xử lý + Wi-Fi      │
       └───┬─────────┬──────┘
           │         │
       GPIO│         │HTTPS / Web App
           │         ▼
     ┌─────┴─────┐ ┌──────────────────┐
     │ LED/Buzzer│ │ Google Apps Script│
     │ phản hồi  │ └────────┬─────────┘
     └───────────┘          │
                            ▼
                    ┌───────────────┐
                    │ Google Sheets │
                    │ Dữ liệu chấm công │
                    └───────────────┘
```

![Sơ đồ khối hệ thống](readme_assets/block_diagram.png)

## 4. Phần cứng

| Thành phần | Vai trò |
|---|---|
| ESP32 DevKit V1 | Vi điều khiển trung tâm, xử lý logic và kết nối Wi-Fi |
| RFID RC522 | Đọc UID của thẻ RFID qua SPI |
| Thẻ Mifare S50 | Thẻ RFID thụ động 13,56 MHz |
| LED | Hiển thị trạng thái VÀO / RA và trạng thái hoạt động |
| Buzzer | Phản hồi âm thanh |
| Nút nhấn | Chuyển đổi trạng thái VÀO / RA |
| Điện trở 100 Ω | Hạn dòng cho LED |

### Hình ảnh linh kiện

<div align="center">
  <img src="readme_assets/rfid_card.jpeg" width="28%" alt="Thẻ RFID">
  <img src="readme_assets/rc522.jpeg" width="28%" alt="Module RC522">
  <img src="readme_assets/esp32.jpeg" width="18%" alt="ESP32">
</div>

## 5. Thông số và kết nối chính

### RC522 - ESP32

| Tín hiệu | ESP32 |
|---|---:|
| SDA/SS | D5 |
| MOSI | D23 |
| MISO | D19 |
| SCK | D18 |
| LED | D25 |
| Buzzer | D27 |
| Nút nhấn | D26 |

Thẻ RFID được sử dụng trong mô hình có tần số 13,56 MHz và khoảng cách nhận dạng ngắn. Trong thực nghiệm, khoảng cách đọc ổn định đạt khoảng 2,5 - 3,0 cm.

### Sơ đồ nguyên lý và PCB

<div align="center">
  <img src="readme_assets/circuit_schematic.png" width="48%" alt="Sơ đồ nguyên lý">
  <img src="readme_assets/pcb_layout.png" width="40%" alt="Bố trí PCB">
</div>

## 6. Nguyên lý hoạt động

Quy trình xử lý chính:

1. Khởi tạo SPI, module RC522 và các chân GPIO.
2. ESP32 kiểm tra trạng thái nút nhấn để xác định chế độ **VÀO / RA**.
3. RC522 liên tục kiểm tra sự xuất hiện của thẻ và đọc UID.
4. ESP32 so sánh UID với danh sách hợp lệ.
5. Nếu hợp lệ:
   - ghi nhận UID, thời gian và trạng thái VÀO / RA;
   - báo hiệu thành công bằng 1 tiếng còi ngắn;
   - gửi dữ liệu lên Google Sheets.
6. Nếu không hợp lệ:
   - phát cảnh báo bằng 4 tiếng còi ngắn;
   - không ghi nhận chấm công hợp lệ.
7. Sau một lần ghi nhận thành công, hệ thống kích hoạt khoảng chờ để tránh ghi lặp khi người dùng giữ thẻ trên đầu đọc.

## 7. Xử lý thời gian thực và chống chặn

Giao tiếp mạng có thể có độ trễ, vì vậy chương trình tách tác vụ đọc thẻ và gửi dữ liệu mạng bằng **FreeRTOS Tasks** trên ESP32. Cách tổ chức này giúp việc đọc RFID và phản hồi I/O không bị treo khi kết nối mạng chậm.

Cơ chế chống dội được triển khai ở hai phía:

- Nút nhấn: debounce phần mềm khoảng 50 ms.
- Thẻ RFID: cooldown tối thiểu 2 giây giữa hai lần chấm công thành công liên tiếp của cùng một thẻ.

## 8. Luồng xử lý

![Lưu đồ thuật toán](readme_assets/flowchart.png)

## 9. Giao tiếp mạng và lưu trữ dữ liệu

ESP32 kết nối Wi-Fi và gửi dữ liệu tới Google Apps Script. Web App trung gian tiếp nhận dữ liệu và ghi vào Google Sheets.

Dữ liệu chấm công gồm các thông tin chính:

- UID thẻ.
- Thời gian quét.
- Trạng thái VÀO / RA.

Kênh truyền được thiết kế sử dụng HTTPS/SSL/TLS theo yêu cầu của đề tài. Khi gửi thất bại, chương trình kiểm tra mã phản hồi và thực hiện cơ chế retry để tăng độ tin cậy.

![Dữ liệu được gửi lên Google Sheets](readme_assets/google_sheet.jpeg)

## 10. Phần mềm

- Vi điều khiển: **ESP32**
- Ngôn ngữ: **C/C++**
- Môi trường lập trình: **Arduino IDE 2.3**
- Thư viện chính:
  - `MFRC522.h`
  - `SPI.h`
  - `WiFi.h`
  - `HTTPClient.h`
- Dịch vụ lưu trữ: **Google Sheets**
- Lớp trung gian: **Google Apps Script Web App**
- Cơ chế đa nhiệm: **FreeRTOS Tasks**

## 11. Kết quả thực nghiệm

| Chỉ tiêu | Kết quả |
|---|---:|
| Khoảng cách đọc thẻ | 2,5 - 3,0 cm |
| Thời gian đọc UID | ~60 ms |
| Thời gian phản hồi LED/Buzzer | < 100 ms |
| Thời gian gửi dữ liệu lên Web | 500 - 900 ms |
| Tỷ lệ đọc thẻ thành công | 100% (30/30) |
| Tỷ lệ gửi dữ liệu thành công | 90% (27/30) |

Các kết quả cho thấy hệ thống đọc UID nhanh hơn yêu cầu thiết kế, phản hồi LED/Buzzer gần như tức thời và cơ chế chống dội hoạt động đúng. Tỷ lệ gửi dữ liệu chưa đạt 100% do phụ thuộc chất lượng kết nối Wi-Fi; báo cáo ghi nhận cơ chế retry giúp xử lý các trường hợp lỗi mạng.

## 12. Hình ảnh kiểm thử

### Kiểm thử đọc thẻ RFID

![Kiểm thử đọc thẻ RFID](readme_assets/test_rfid.jpeg)

### Kiểm thử LED và Buzzer

![Kiểm thử Buzzer](readme_assets/test_buzzer.jpeg)

### Kiểm thử nút nhấn đổi chế độ

![Kiểm thử nút nhấn](readme_assets/test_button.jpeg)

### Kết quả thi công mô hình

![Kết quả thi công](readme_assets/final_result.jpeg)

### Sơ đồ toàn mạch

![Sơ đồ toàn mạch](readme_assets/full_circuit.jpeg)

## 13. Ưu điểm

- Thiết kế phần cứng đơn giản, chi phí thấp.
- Tốc độ đọc UID nhanh.
- Phản hồi trực quan và âm thanh rõ ràng.
- Có kết nối Wi-Fi để lưu dữ liệu theo thời gian thực.
- Có cơ chế chống dội thẻ và debounce nút nhấn.
- Có thể mở rộng sang các bài toán IoT và kiểm soát ra vào.

## 14. Hạn chế

- Khoảng cách đọc thẻ còn ngắn do sử dụng RC522.
- Chưa có giao diện quản trị người dùng chuyên biệt.
- Bảo mật UID và xác thực thẻ nâng cao chưa được tích hợp.
- Chưa triển khai xác thực đa lớp như vân tay hoặc khuôn mặt.
- Hệ thống vẫn phụ thuộc vào chất lượng kết nối Wi-Fi khi gửi dữ liệu.

## 15. Hướng phát triển

- Xây dựng giao diện quản trị để xem, lọc và thống kê dữ liệu chấm công.
- Sử dụng cơ sở dữ liệu tập trung như MySQL hoặc Firebase để hỗ trợ nhiều thiết bị.
- Mở rộng phạm vi nhận dạng bằng RFID tầm xa UHF.
- Tăng cường bảo mật bằng mã hóa UID và cơ chế xác thực bằng token.
- Kết hợp RFID với vân tay hoặc khuôn mặt.
- Thiết kế PCB chuyên dụng để giảm kích thước và tăng độ ổn định.
- Phát triển ứng dụng di động để theo dõi lịch sử và quản lý từ xa.

## 16. Mã nguồn và cấu trúc đề xuất

Một cấu trúc kho mã nguồn phù hợp có thể tổ chức như sau:

```text
RFID/
├── README.md
├── readme_assets/
├── src/
│   └── rfid_attendance.ino
├── docs/
└── LICENSE
```

> Cấu trúc trên chỉ là gợi ý tổ chức mã nguồn cho GitHub, không phải tên tệp bắt buộc của báo cáo.

## 17. Trạng thái dự án

**Hoàn thành mô hình thử nghiệm** - hệ thống đã được thiết kế, lập trình và kiểm thử trên phần cứng ESP32 + RC522, có khả năng ghi nhận chấm công và đồng bộ dữ liệu lên Google Sheets.

## 18. Tài liệu tham khảo

- NXP Semiconductors - MFRC522 Standard Communication.
- Espressif Systems - ESP32 Technical Reference Manual.
- Arduino - Thư viện MFRC522.
- Google Developers - Google Apps Script Web Apps.
