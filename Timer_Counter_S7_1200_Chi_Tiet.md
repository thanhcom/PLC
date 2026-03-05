# TÀI LIỆU CHI TIẾT TIMER & COUNTER -- PLC S7-1200 (LAD)

------------------------------------------------------------------------

# 1. TỔNG QUAN

Timer và Counter là các khối lệnh cực kỳ quan trọng trong PLC. Chúng
được sử dụng để:

-   Tạo trễ thời gian
-   Tạo xung
-   Đếm sản phẩm
-   Giới hạn số lần hoạt động
-   Tạo chu kỳ lặp

Trong S7-1200, Timer và Counter là các Instruction dạng IEC.

------------------------------------------------------------------------

# 2. TIMER

S7-1200 có 3 loại Timer chính:

1.  TON (On Delay Timer)
2.  TOF (Off Delay Timer)
3.  TP (Pulse Timer)

------------------------------------------------------------------------

# 2.1 TON -- ON DELAY TIMER

Chức năng: Trễ bật.

Nguyên lý hoạt động:

-   Khi IN = 1 → bắt đầu đếm thời gian
-   Khi ET \>= PT → Q = 1
-   Khi IN = 0 → Reset về 0

Cấu trúc khối:

TON - IN (Bool) - PT (Time) - Q (Bool) - ET (Time)

Ví dụ:

Nhấn nút → sau 5 giây mới bật quạt

PT = T#5s

Phân tích Scan Cycle:

-   Trong thời gian đếm, Q vẫn = 0
-   Khi đủ 5s, Q chuyển sang 1
-   Nếu IN mất trước 5s → timer reset

------------------------------------------------------------------------

# 2.2 TOF -- OFF DELAY TIMER

Chức năng: Trễ tắt.

Nguyên lý:

-   Khi IN = 1 → Q = 1 ngay
-   Khi IN chuyển 0 → bắt đầu đếm
-   Sau PT → Q = 0

Ứng dụng:

-   Quạt chạy thêm 10s sau khi tắt công tắc
-   Trễ tắt đèn cầu thang

------------------------------------------------------------------------

# 2.3 TP -- PULSE TIMER

Chức năng: Tạo xung cố định.

Nguyên lý:

-   Khi IN có cạnh lên (0→1)
-   Q bật trong thời gian PT
-   Hết PT → Q = 0 dù IN vẫn = 1

Ứng dụng:

-   Tạo xung 1s
-   Kích relay ngắn hạn

------------------------------------------------------------------------

# 3. KIỂU DỮ LIỆU TIME

Trong S7-1200:

Time có định dạng:

T#5s T#100ms T#2m30s

Đơn vị: ms, s, m, h

------------------------------------------------------------------------

# 4. COUNTER

Counter là bộ đếm sự kiện.

Các loại:

1.  CTU -- Counter Up
2.  CTD -- Counter Down
3.  CTUD -- Counter Up/Down

------------------------------------------------------------------------

# 4.1 CTU -- COUNTER UP

Chức năng: Đếm tăng khi có cạnh lên.

Thông số:

-   CU (Count Up)
-   R (Reset)
-   PV (Preset Value)
-   CV (Current Value)
-   Q (Bool)

Nguyên lý:

-   Mỗi cạnh lên CU → CV +1
-   Khi CV \>= PV → Q = 1
-   Reset → CV = 0

Ví dụ:

Đếm 10 sản phẩm → bật còi.

PV = 10

------------------------------------------------------------------------

# 4.2 CTD -- COUNTER DOWN

Chức năng: Đếm giảm.

Nguyên lý:

-   Khi có cạnh → CV giảm
-   Khi CV \<= 0 → Q = 1

------------------------------------------------------------------------

# 4.3 CTUD -- UP/DOWN

Có 2 ngõ đếm: - CU (tăng) - CD (giảm)

Ứng dụng: Đếm người vào / ra phòng.

------------------------------------------------------------------------

# 5. LƯU Ý QUAN TRỌNG

1.  Counter chỉ đếm theo CẠNH LÊN (rising edge)
2.  Nếu giữ nút → không đếm liên tục
3.  Timer reset khi IN = 0 (TON)
4.  Dùng nhiều timer phải đặt tên khác nhau
5.  Instance DB lưu trạng thái timer/counter

------------------------------------------------------------------------

# 6. PHÂN TÍCH CHUYÊN SÂU SCAN CYCLE

Timer không phải phần cứng. Nó được cập nhật mỗi chu kỳ quét.

ET tăng theo chu kỳ scan. Vì vậy:

Scan time càng lớn → sai số càng lớn.

------------------------------------------------------------------------

# 7. BÀI TẬP THỰC HÀNH

1.  Nhấn nút → 3 giây bật đèn
2.  Nhả nút → 5 giây mới tắt
3.  Tạo xung 1s lặp lại
4.  Đếm 20 sản phẩm thì reset về 0
5.  Đếm người vào ra bằng CTUD

------------------------------------------------------------------------

# 8. ỨNG DỤNG THỰC TẾ

-   Băng tải công nghiệp
-   Điều khiển motor
-   Định lượng đóng gói
-   Hệ thống đèn cầu thang
-   Hệ thống đếm sản phẩm

------------------------------------------------------------------------

Tài liệu dành cho học chuyên sâu PLC S7-1200.
