# PHẦN 3 -- VÙNG NHỚ & DATA BLOCK CHUYÊN SÂU (PLC S7‑1200)

------------------------------------------------------------------------

# 1. TỔNG QUAN VỀ BỘ NHỚ PLC

Trong PLC S7‑1200, dữ liệu được lưu trong nhiều **vùng nhớ (Memory
Areas)** khác nhau. Mỗi vùng có nhiệm vụ riêng trong quá trình thực thi
chương trình.

Các vùng nhớ chính:

  Vùng nhớ     Ký hiệu   Chức năng
  ------------ --------- ----------------------------
  Input        I         Lưu trạng thái chân input
  Output       Q         Lưu trạng thái chân output
  Memory       M         Biến trung gian
  Data Block   DB        Lưu dữ liệu có cấu trúc
  Timer        T         Lưu trạng thái timer
  Counter      C         Lưu trạng thái counter
  Local        L         Biến cục bộ trong block

------------------------------------------------------------------------

# 2. PROCESS IMAGE -- CÁCH PLC LƯU INPUT / OUTPUT

PLC không đọc trực tiếp I/O liên tục.

Nó sử dụng **Process Image**.

Chu kỳ:

1.  Đọc tất cả Input → lưu vào vùng I
2.  Chạy chương trình
3.  Ghi kết quả vào vùng Q
4.  Xuất Q ra chân Output

------------------------------------------------------------------------

# 3. INPUT MEMORY (I)

Input Memory lưu trạng thái các chân input vật lý.

Ví dụ địa chỉ:

I0.0\
I0.1\
I1.2

------------------------------------------------------------------------

# 4. OUTPUT MEMORY (Q)

Output Memory lưu trạng thái output.

Ví dụ:

Q0.0\
Q0.1\
Q1.0

PLC chỉ xuất ra chân vật lý **sau khi scan cycle kết thúc**.

------------------------------------------------------------------------

# 5. MEMORY BIT (M)

Memory (Merker) là vùng nhớ dùng cho logic trung gian.

Ví dụ:

M0.0\
M1.3\
M10.2

Ứng dụng:

-   cờ trạng thái
-   trung gian logic
-   lưu trạng thái hệ thống

------------------------------------------------------------------------

# 6. BYTE -- WORD -- DWORD

PLC hỗ trợ nhiều kích thước dữ liệu.

  Kiểu    Kích thước
  ------- ------------
  Bit     1 bit
  Byte    8 bit
  Word    16 bit
  DWord   32 bit

Ví dụ:

MB0 → Memory Byte\
MW10 → Memory Word\
MD20 → Memory Double Word

------------------------------------------------------------------------

# 7. DATA BLOCK (DB)

Data Block là vùng nhớ quan trọng khi lập trình PLC lớn.

Ưu điểm:

-   có cấu trúc
-   dễ quản lý
-   dùng cho SCADA / HMI

Có 2 loại:

1.  Global DB
2.  Instance DB

------------------------------------------------------------------------

# 8. GLOBAL DATA BLOCK

Global DB dùng chung cho toàn bộ chương trình.

Ví dụ DB1:

Temperature : REAL\
Pressure : REAL\
MotorRun : BOOL

Truy cập:

DB1.Temperature\
DB1.Pressure

------------------------------------------------------------------------

# 9. INSTANCE DATA BLOCK

Instance DB dùng cho **Function Block (FB)**.

Ví dụ:

FB_Motor → DB10

DB10 sẽ lưu:

-   biến nội bộ
-   timer
-   trạng thái FB

------------------------------------------------------------------------

# 10. STRUCT TRONG DATA BLOCK

Struct giúp tổ chức dữ liệu rõ ràng.

Ví dụ:

Motor:

Run : BOOL\
Fault : BOOL\
Speed : INT

Truy cập:

DB1.Motor.Run\
DB1.Motor.Speed

------------------------------------------------------------------------

# 11. ARRAY TRONG PLC

PLC hỗ trợ mảng dữ liệu.

Ví dụ:

Temperature\[0..9\] : REAL

------------------------------------------------------------------------

# 12. RETAIN MEMORY

Retain Memory giữ dữ liệu khi PLC mất điện.

Ứng dụng:

-   đếm sản phẩm
-   lưu cấu hình
-   lưu trạng thái hệ thống

------------------------------------------------------------------------

# 13. THIẾT KẾ DATA BLOCK CHUẨN

Ví dụ hệ thống băng tải:

DB_System

Motor1\
Motor2\
Temperature\
ProductCounter

------------------------------------------------------------------------

# 14. GIAO TIẾP SCADA / HMI

SCADA thường đọc DB.

Ví dụ:

DB1.Temperature\
DB1.Pressure\
DB1.Motor.Run

------------------------------------------------------------------------

# 15. LỖI THƯỜNG GẶP

1.  Dùng quá nhiều M bit
2.  Không dùng DB cho hệ thống lớn
3.  Không đặt tên biến rõ ràng
4.  Không bật Retain khi cần

------------------------------------------------------------------------

# 16. BÀI TẬP THỰC HÀNH

1.  Tạo DB chứa nhiệt độ, áp suất, trạng thái motor\
2.  Tạo Struct Motor gồm Run / Fault / Speed\
3.  Tạo Array lưu 20 cảm biến nhiệt độ\
4.  Lưu số lượng sản phẩm bằng Retain

------------------------------------------------------------------------

Tài liệu dành cho học PLC S7‑1200 chuyên sâu.
