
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

# Tài liệu Chuyên sâu: Chu kỳ quét (Scan Cycle) của PLC

## 1. Khái niệm cơ bản
**Scan Cycle** (Chu kỳ quét) là một quy trình lặp đi lặp lại liên tục mà bộ vi xử lý (CPU) của PLC thực hiện để quản lý hệ thống. PLC không xử lý tất cả các lệnh cùng một lúc mà thực hiện tuần tự theo một vòng lặp khép kín với tốc độ cực nhanh (thường từ $1ms$ đến $100ms$).



---

## 2. Các giai đoạn của một chu kỳ quét
Một vòng quét tiêu chuẩn bao gồm 4 giai đoạn chính diễn ra theo trình tự:

### Bước 1: Đọc đầu vào (Input Scan)
PLC kiểm tra trạng thái vật lý của các thiết bị đầu vào (cảm biến, nút nhấn, công tắc).
- Các trạng thái này được sao chép vào một vùng nhớ đệm gọi là **Input Image Table**.
- **Lưu ý:** Trong suốt chu kỳ, CPU chỉ sử dụng dữ liệu từ bảng nhớ đệm này, ngay cả khi tín hiệu bên ngoài thay đổi giữa chừng.

### Bước 2: Thực thi chương trình (Program Execution)
CPU đọc và xử lý các dòng lệnh lập trình (thường là Ladder Logic) từ trên xuống dưới, từ trái sang phải.
- CPU lấy dữ liệu từ *Input Image Table* để tính toán.
- Kết quả tính toán logic được ghi tạm vào **Output Image Table**.

### Bước 3: Truyền thông và Tự chẩn đoán (Overhead/Diagnostics)
Đây là giai đoạn "quản trị" hệ thống:
- Kiểm tra lỗi phần cứng, bộ nhớ và pin.
- Xử lý các yêu cầu truyền thông (ví dụ: cập nhật dữ liệu lên màn hình HMI hoặc trao đổi với PLC khác).

### Bước 4: Cập nhật đầu ra (Output Scan)
Đây là bước cuối cùng của vòng quét.
- Dữ liệu từ *Output Image Table* được chuyển đến các Module đầu ra vật lý để kích hoạt thiết bị (Động cơ, van, đèn báo).

---

## 3. Thời gian vòng quét (Scan Time)
Thời gian vòng quét ($T_{scan}$) là tổng thời gian để hoàn thành cả 4 bước trên.

### Công thức tổng quát:
$$T_{scan} = T_{input} + T_{program} + T_{diag} + T_{output}$$

### Các yếu tố ảnh hưởng:
* **Tốc độ CPU:** Vi xử lý càng mạnh, thời gian xử lý lệnh càng ngắn.
* **Độ dài chương trình:** Càng nhiều dòng lệnh (Network), $T_{scan}$ càng lớn.
* **Kiểu dữ liệu:** Các phép toán số thực (Floating point) tốn nhiều thời gian xử lý hơn số nguyên.

---

## 4. Tại sao Scan Time lại quan trọng?

| Vấn đề | Hệ quả | Giải pháp |
| :--- | :--- | :--- |
| **Tốc độ phản ứng** | Nếu $T_{scan}$ quá chậm, PLC có thể bỏ lỡ tín hiệu từ cảm biến tốc độ cao. | Sử dụng Module ngắt (Interrupt) hoặc CPU tốc độ cao hơn. |
| **Tính an toàn** | Nếu chương trình bị treo (vòng lặp vô tận), $T_{scan}$ sẽ kéo dài mãi mãi. | Sử dụng **Watchdog Timer** để tự động dừng PLC khi quá thời gian quy định. |
| **Độ chính xác** | Trong các hệ thống điều khiển vị trí, vòng quét chậm gây ra sai số lớn. | Tối ưu hóa thuật toán hoặc chia nhỏ chương trình. |

---

## 5. Ví dụ minh họa
Hãy tưởng tượng một băng chuyền:
1. **Quét đầu vào:** PLC thấy cảm biến vật cản báo ON.
2. **Thực thi:** Logic lập trình nói "Nếu có vật cản thì dừng băng tải".
3. **Chẩn đoán:** Hệ thống ổn định.
4. **Cập nhật:** Xuất lệnh OFF ra Relay điều khiển động cơ băng tải.
*Toàn bộ quá trình này diễn ra trong khoảng $10ms$, mắt người không thể nhận thấy độ trễ.*


1. Read Inputs
2. Execute Program
3. Update Outputs

## PLC vs MCU
| PLC | MCU |
|----|----|
| Công nghiệp | Nhúng |
| Bền | Linh hoạt |
| Lập trình ladder | Lập trình C/C++ |
