# Vùng Nhớ và Kiểu Dữ Liệu trong S7-1200

## I. VÙNG NHỚ TRONG S7-1200

### 1. I -- Input (Ngõ vào)

-   Đọc trạng thái từ thiết bị ngoài (nút nhấn, cảm biến...)
-   Chỉ đọc (Read Only)
-   Ví dụ:
    -   I0.0
    -   IB0
    -   IW0

### 2. Q -- Output (Ngõ ra)

-   Điều khiển thiết bị ngoài (relay, motor, đèn...)
-   PLC ghi giá trị ra
-   Ví dụ:
    -   Q0.0
    -   QB0
    -   QW0

### 3. M -- Memory (Marker)

-   Vùng nhớ trung gian
-   Dùng làm cờ logic
-   Ví dụ:
    -   M0.0
    -   MB0
    -   MW0
    -   MD0

### 4. DB -- Data Block

-   Lưu dữ liệu có cấu trúc
-   Có thể retain (giữ giá trị khi mất điện)
-   Ví dụ:
    -   DB1.DBX0.0
    -   DB1.DBW2
    -   DB1.DBD4

### 5. Timer (T)

-   TON
-   TOF
-   TP

### 6. Counter (C)

-   CTU
-   CTD
-   CTUD

------------------------------------------------------------------------

## II. KIỂU DỮ LIỆU

### 1. Kiểu số nguyên

-   BOOL (1 bit)
-   BYTE (8 bit)
-   WORD (16 bit)
-   DWORD (32 bit)
-   INT (16 bit có dấu)
-   DINT (32 bit có dấu)

### 2. Kiểu số thực

-   REAL (32-bit float)
-   LREAL (64-bit float)

### 3. Kiểu thời gian

-   TIME (T#5s)
-   DATE (D#2026-03-04)
-   TOD (Time of Day)
-   DT (Date and Time)

### 4. Kiểu chuỗi

-   CHAR
-   STRING

------------------------------------------------------------------------

## III. Ghi chú

-   Nên dùng tag theo tên thay vì địa chỉ tuyệt đối.
-   Nên dùng Optimized Block Access trong TIA Portal.
-   DB hỗ trợ Struct, Array, UDT rất mạnh cho hệ thống lớn.
