# HSC S7-1200 -- COUNT Modes

## 1. HSC S7-1200 Overview

**HSC (High Speed Counter)** trong PLC **Siemens S7-1200** dùng để đếm
tín hiệu xung tốc độ cao từ:

-   Encoder
-   Sensor xung
-   Cảm biến quang
-   Công tắc hành trình tốc độ cao

PLC scan cycle bình thường có thể bỏ lỡ xung nhanh, vì vậy **HSC hoạt
động độc lập với chu kỳ scan**.

### Đặc điểm

-   Tốc độ tối đa: **100 kHz** (tùy model CPU)
-   Đếm độc lập với chương trình
-   Hỗ trợ nhiều chế độ đếm
-   Có thể đọc giá trị trực tiếp trong chương trình

### Các mode COUNT

  Mode                        Mô tả
  --------------------------- ----------------------------------
  COUNT Single Phase          Đếm xung 1 kênh
  COUNT Two Phase             Đếm 2 kênh
  COUNT AB Counter            Đếm encoder A/B
  COUNT AB Counter Fourfold   Đếm encoder A/B độ phân giải cao

------------------------------------------------------------------------

## 2. COUNT Single Phase

### Nguyên lý

Chỉ dùng **1 tín hiệu xung**.

PLC sẽ tăng bộ đếm mỗi khi phát hiện **cạnh xung**.

    Pulse ----|_|----|_|----|_|----
    Count     1      2      3

### Đặc điểm

-   Chỉ **đếm tăng**
-   Không xác định được **chiều quay**
-   Dùng cho sensor xung đơn giản

### Ứng dụng

-   Đếm sản phẩm
-   Đếm chai trên băng tải
-   Đếm xung từ sensor

------------------------------------------------------------------------

## 3. COUNT Two Phase

### Nguyên lý

Sử dụng **2 tín hiệu**:

-   **Count input**
-   **Direction input**

### Hoạt động

  Direction   Kết quả
  ----------- ------------
  0           Count up
  1           Count down

Ví dụ:

    I0.0 -> Count
    I0.1 -> Direction

------------------------------------------------------------------------

## 4. COUNT AB Counter

### Nguyên lý

Dùng **encoder A/B**.

Encoder có **2 tín hiệu lệch pha 90°**:

    A: _-_-_-_-_-_
    B: __-_-_-_-_-

PLC xác định **chiều quay** dựa trên pha.

### Nguyên tắc

  Quan hệ A/B   Kết quả
  ------------- ------------
  A dẫn B       Count up
  B dẫn A       Count down

### Độ phân giải

-   **1 count / cycle**

Ví dụ encoder **1000 PPR**

→ PLC đếm **1000 counts / vòng**

------------------------------------------------------------------------

## 5. COUNT AB Counter Fourfold

### Nguyên lý

PLC đếm **4 cạnh xung**:

-   Rising edge A
-   Falling edge A
-   Rising edge B
-   Falling edge B

### Độ phân giải

Ví dụ:

Encoder **1000 PPR**

    1000 × 4 = 4000 counts / vòng

### Ưu điểm

-   Độ chính xác cao hơn
-   Đo vị trí chính xác

------------------------------------------------------------------------

## 6. So sánh các Mode

  Mode           Input   Chiều   Độ phân giải   Ứng dụng
  -------------- ------- ------- -------------- -------------------
  Single Phase   1       Không   1x             Đếm sản phẩm
  Two Phase      2       Có      1x             Đếm thuận nghịch
  AB Counter     2       Có      1x             Encoder
  AB Fourfold    2       Có      4x             Encoder chính xác

------------------------------------------------------------------------

## 7. Cấu hình trong TIA Portal

### Bước 1

    Device configuration

### Bước 2

Chọn CPU → **High Speed Counter**

### Bước 3

Enable HSC

    HSC0
    HSC1
    HSC2

### Bước 4

Chọn mode

    Count Single Phase
    Count Two Phase
    Count AB Counter
    Count AB Counter Fourfold

### Bước 5

Chọn chân input

Ví dụ

    A -> I0.0
    B -> I0.1

### Bước 6

Download xuống PLC.

------------------------------------------------------------------------

## 8. Ví dụ Encoder Thực Tế

Giả sử encoder:

    1024 PPR

### Mode AB Counter

    1024 counts / vòng

### Mode AB Fourfold

    1024 × 4 = 4096 counts / vòng

### Ví dụ tính góc quay

    1 vòng = 360°

Với Fourfold:

    1 count = 360 / 4096
            ≈ 0.088°

------------------------------------------------------------------------

## Tổng kết

-   **Single Phase** → đơn giản\
-   **Two Phase** → thêm chiều\
-   **AB Counter** → encoder\
-   **AB Fourfold** → encoder độ chính xác cao

Chọn mode phụ thuộc vào **loại sensor / encoder và độ chính xác cần
thiết**.
