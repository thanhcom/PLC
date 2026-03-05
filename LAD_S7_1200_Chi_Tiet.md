# TÀI LIỆU CHI TIẾT NGÔN NGỮ LAD (LADDER) -- PLC S7-1200

------------------------------------------------------------------------

# 1. LADDER LÀ GÌ?

LAD (Ladder Diagram) là ngôn ngữ lập trình dạng sơ đồ thang, mô phỏng
theo mạch relay điện công nghiệp.

Cấu trúc gồm: - Thanh nguồn bên trái (L) - Thanh nguồn bên phải (N) -
Các nhánh logic ở giữa

PLC sẽ quét từ: Trái → Phải Trên → Xuống

------------------------------------------------------------------------

# 2. CHU KỲ QUÉT PLC (SCAN CYCLE)

Mỗi vòng lặp PLC sẽ thực hiện:

1.  Đọc Input (I)
2.  Thực thi chương trình (OB1)
3.  Cập nhật Output (Q)

Chu kỳ này lặp lại liên tục trong vài mili giây.

------------------------------------------------------------------------

# 3. CẤU TRÚC 1 NETWORK LAD

Ví dụ:

| I0.0 \|----( Q0.0 )

Giải thích: Nếu I0.0 ON → Q0.0 ON

------------------------------------------------------------------------

# 4. TIẾP ĐIỂM (CONTACT)

## 4.1 Thường mở (NO)

Ký hiệu: \| \|

Logic: - Input = 1 → Cho dòng điện đi qua - Input = 0 → Ngắt

## 4.2 Thường đóng (NC)

Ký hiệu: \|/\|

Logic: - Input = 0 → Cho dòng điện đi qua - Input = 1 → Ngắt

------------------------------------------------------------------------

# 5. COIL (CUỘN DÂY)

Ký hiệu: ( )

Dùng để điều khiển Output hoặc Memory

Ví dụ: \| I0.0 \|----( Q0.0 )

------------------------------------------------------------------------

# 6. MẠCH TỰ GIỮ (SELF HOLDING)

Ví dụ:

| I0.0 \|----+----( Q0.0 ) \|
| Q0.0 \|----+

Giải thích: - Nhấn I0.0 → Q0.0 bật - Q0.0 duy trì trạng thái kể cả khi
nhả nút

------------------------------------------------------------------------

# 7. SET / RESET

## 7.1 Set (S)

Khi điều kiện đúng → bật và giữ trạng thái

## 7.2 Reset (R)

Khi điều kiện đúng → tắt

Ví dụ:

| I0.0 \|----(S Q0.0)
| I0.1 \|----(R Q0.0)

------------------------------------------------------------------------

# 8. TIMER

## 8.1 TON (On Delay)

Trễ bật

Khi IN = 1 → đếm thời gian PT Hết thời gian → Q = 1

Thông số: - IN - PT (Preset Time) - Q - ET (Elapsed Time)

## 8.2 TOF (Off Delay)

Trễ tắt

## 8.3 TP (Pulse)

Tạo xung thời gian cố định

------------------------------------------------------------------------

# 9. COUNTER

## 9.1 CTU (Counter Up)

Đếm tăng

## 9.2 CTD (Counter Down)

Đếm giảm

------------------------------------------------------------------------

# 10. BIẾN & VÙNG NHỚ

  Ký hiệu   Ý nghĩa
  --------- ------------
  I         Input
  Q         Output
  M         Memory
  DB        Data Block
  T         Timer
  C         Counter

------------------------------------------------------------------------

# 11. THỨ TỰ ƯU TIÊN TRONG 1 NETWORK

-   Tất cả tiếp điểm phải TRUE → coil mới bật
-   Các nhánh song song là OR
-   Các tiếp điểm nối tiếp là AND

------------------------------------------------------------------------

# 12. LỖI THƯỜNG GẶP

-   Dùng cùng 1 Output ở nhiều network
-   Không hiểu scan cycle
-   Dùng Set/Reset sai logic
-   Không reset Counter

------------------------------------------------------------------------

# 13. BÀI TẬP THỰC HÀNH

1.  Nhấn nút bật đèn
2.  Mạch Start/Stop có tự giữ
3.  Trễ 5 giây bật quạt
4.  Đếm 10 sản phẩm thì bật còi

------------------------------------------------------------------------

Tài liệu được biên soạn dành riêng cho việc học PLC S7-1200 từ cơ bản
đến nâng cao.
