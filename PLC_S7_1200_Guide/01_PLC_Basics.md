
# PLC Basics

# Kiến thức tổng quan về PLC (Programmable Logic Controller)

## 1. PLC là gì?
**PLC** (viết tắt của *Programmable Logic Controller*) là bộ điều khiển logic có thể lập trình được. Đây là một thiết bị điện tử chuyên dụng được thiết kế để điều khiển các quy trình máy móc trong công nghiệp một cách tự động, thay thế cho các hệ thống điều khiển bằng rơ-le cồng kềnh trước đây.

---

## 2. Cấu tạo và Sơ đồ khối
Một bộ PLC tiêu chuẩn bao gồm các thành phần chính sau:



* **CPU (Central Processing Unit):** "Bộ não" xử lý mọi thuật toán và lệnh điều khiển.
* **Bộ nhớ (Memory):** Lưu trữ chương trình điều khiển và các biến dữ liệu.
* **Module Đầu vào (Input):** Tiếp nhận tín hiệu từ các thiết bị ngoại vi (Cảm biến, nút nhấn, công tắc).
* **Module Đầu ra (Output):** Gửi tín hiệu điều khiển đến các thiết bị chấp hành (Động cơ, van điện từ, đèn báo).
* **Cổng truyền thông:** Dùng để kết nối với máy tính (lập trình) hoặc các thiết bị HMI, biến tần khác.

---

## 3. Nguyên lý hoạt động (Vòng quét PLC)
PLC hoạt động theo một chu kỳ lặp đi lặp lại gọi là **Scan Cycle**. Mỗi vòng quét thường diễn ra trong khoảng từ $1ms$ đến $100ms$.

1.  **Đọc tín hiệu đầu vào:** Kiểm tra trạng thái ON/OFF của các thiết bị đầu vào.
2.  **Thực hiện chương trình:** Chạy các dòng lệnh lập trình (Logic) từ trên xuống dưới.
3.  **Truyền thông & Tự chẩn đoán:** Kiểm tra lỗi hệ thống và xử lý các yêu cầu mạng.
4.  **Cập nhật đầu ra:** Xuất tín hiệu điều khiển ra các thiết bị thực thi.

---

## 4. Các ngôn ngữ lập trình phổ biến
Theo tiêu chuẩn quốc tế **IEC 61131-3**, có 5 loại ngôn ngữ lập trình chính cho PLC:

| Ngôn ngữ | Tên đầy đủ | Đặc điểm |
| :--- | :--- | :--- |
| **Ladder (LD)** | Ladder Logic | Dạng sơ đồ thang, trực quan giống mạch điện (Phổ biến nhất). |
| **FBD** | Function Block Diagram | Dạng khối chức năng, phù hợp cho dân điện tử. |
| **ST** | Structured Text | Ngôn ngữ dạng text cao cấp (giống Pascal/C). |
| **SFC** | Sequential Function Chart | Dạng lưu đồ, dùng cho các quy trình tuần tự phức tạp. |
| **IL** | Instruction List | Dạng hợp ngữ (hiện nay ít dùng hơn). |



---

## 5. Ưu điểm của PLC so với Hệ thống Rơ-le
* **Độ tin cậy cao:** Chống nhiễu tốt, chịu được môi trường công nghiệp khắc nghiệt.
* **Linh hoạt:** Thay đổi tính năng chỉ bằng cách nạp lại phần mềm, không cần đi dây lại.
* **Kích thước nhỏ gọn:** Tiết không gian lắp đặt tủ điện.
* **Khả năng mở rộng:** Dễ dàng thêm module nếu hệ thống phát triển thêm.

---

## 6. Các hãng sản xuất PLC hàng đầu
* **Đức:** Siemens (S7-1200, S7-1500), Beckhoff.
* **Nhật Bản:** Mitsubishi (Dòng FX, Q), Omron, Keyence.
* **Mỹ:** Rockwell Automation (Allen-Bradley).
* **Pháp:** Schneider Electric.

## Scan Cycle
1. Read Inputs
2. Execute Program
3. Update Outputs

## PLC vs MCU
| PLC | MCU |
|----|----|
| Công nghiệp | Nhúng |
| Bền | Linh hoạt |
| Lập trình ladder | Lập trình C/C++ |
