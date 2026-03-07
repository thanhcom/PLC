
# Tài liệu Chi tiết: Phần cứng PLC Siemens S7-1200

Dòng **S7-1200** của Siemens được thiết kế theo dạng Module hóa (Modular), cho phép người dùng tùy biến cấu hình hệ thống một cách linh hoạt theo quy mô dự án.

---

## 1. Bộ xử lý trung tâm (CPU)
CPU là thành phần quan trọng nhất, nơi lưu trữ và thực thi chương trình.



### Các dòng CPU phổ biến:
* **CPU 1211C:** Dòng nhỏ gọn, không cho phép mở rộng thêm Module tín hiệu (Signal Module).
* **CPU 1212C:** Cho phép mở rộng tối đa 2 Module tín hiệu.
* **CPU 1214C / 1215C / 1217C:** Dòng mạnh mẽ, hỗ trợ mở rộng tối đa 8 Module tín hiệu.

### Ký hiệu mã nguồn (Ví dụ: CPU 1214C DC/DC/RLY):
1. **Thành phần 1 (Nguồn cấp):** AC (110/220V) hoặc DC (24V).
2. **Thành phần 2 (Đầu vào):** DC (24V).
3. **Thành phần 3 (Đầu ra):** DC (Transistor) hoặc RLY (Relay - Rơ le).

---

## 2. Module Tín hiệu Số (Digital Input/Output)
Dùng để xử lý các tín hiệu nhị phân (0 hoặc 1).

* **Digital Input (DI):** Tiếp nhận tín hiệu từ nút nhấn, công tắc hành trình, cảm biến tiệm cận. Thường là 24VDC.
* **Digital Output (DQ/DO):**
    * **Dạng Relay:** Chịu dòng lớn (lên đến 2A), đóng ngắt chậm, có tiếng "tạch tạch". Phù hợp điều khiển tải trực tiếp.
    * **Dạng Transistor (DC):** Đóng ngắt cực nhanh, tuổi thọ cao. Bắt buộc phải dùng nếu muốn điều khiển xung (PWM) hoặc điều khiển động cơ Servo/Step.

---

## 3. Module Tín hiệu Tương tự (Analog Module)
Dùng để xử lý các tín hiệu biến thiên liên tục (Nhiệt độ, áp suất, lưu lượng).



* **Analog Input (AI):** Chuyển đổi tín hiệu từ cảm biến ($0-10V$, $4-20mA$) thành giá trị số trong PLC.
* **Analog Output (AQ):** Xuất tín hiệu điện để điều khiển tốc độ biến tần, độ mở của van tuyến tính.
* **Module đặc biệt:** RTD (Đo nhiệt độ bằng điện trở RTD như Pt100) và Thermocouple (Cặp nhiệt điện).

---

## 4. Module Truyền thông (Communication Module - CM)
S7-1200 mặc định có sẵn cổng **PROFINET** (RJ45). Tuy nhiên, nếu cần kết nối với các thiết bị khác, bạn cần gắn thêm CM ở **phía bên trái** của CPU.

* **CM 1241 (RS232/RS485):** Dùng để giao tiếp Modbus RTU với các dòng biến tần đời cũ hoặc đồng hồ nhiệt độ.
* **CM 1243-5 (PROFIBUS DP):** Kết nối vào mạng Profibus công nghiệp.
* **GPRS/LTE Module:** Dùng để gửi tin nhắn SMS báo lỗi hoặc truyền dữ liệu không dây về trung tâm.

---

## 5. Phụ kiện mở rộng đặc biệt (Signal Board - SB)
Đây là điểm độc đáo của S7-1200. Bạn có thể gắn một tấm board nhỏ ngay trên mặt trước của CPU.
* **Ưu điểm:** Tăng thêm vài cổng I/O hoặc Analog mà không làm thay đổi kích thước tổng thể của PLC trên ray nhôm.

---

## 6. Sơ đồ lắp đặt tổng quát
Thứ tự lắp đặt trên Ray nhôm (DIN Rail) theo quy tắc Siemens:
1. **Bên trái CPU:** Các Module truyền thông (Tối đa 3 CM).
2. **Ở giữa:** CPU chính (và Signal Board gắn trên mặt).
3. **Bên phải CPU:** Các Module tín hiệu DI/DQ/AI/AQ (Tối đa 8 SM tùy loại CPU).



---

## 7. Bảng so sánh nhanh đầu ra Relay và Transistor

| Đặc điểm | Đầu ra Relay (RLY) | Đầu ra Transistor (DC) |
| :--- | :--- | :--- |
| **Tải** | Xoay chiều hoặc Một chiều | Chỉ một chiều (DC) |
| **Dòng điện** | Cao (thường 2A) | Thấp (thường 0.5A) |
| **Tốc độ đóng ngắt** | Chậm | Rất nhanh (KHz) |
| **Ứng dụng** | Bật/tắt đèn, khởi động từ | Phát xung Servo, băm xung PWM |

## Ví dụ wiring

Sensor -> I0.0  
PLC logic  
Q0.0 -> Relay -> Motor
