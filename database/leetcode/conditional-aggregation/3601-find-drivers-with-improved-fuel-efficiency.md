# 3601. Find Drivers with Improved Fuel Efficiency

> **Mức độ:** Medium · **Kiến thức:** CTE, `AVG` với `IF`, `HAVING` · **Ôn lại:** [truy vấn báo cáo](../../sql/15-analytical-queries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-drivers-with-improved-fuel-efficiency/)

## 1. Đề bài

### Bối cảnh

Công ty vận tải ghi mỗi chuyến đi được bao nhiêu km và tốn bao nhiêu lít xăng. Họ muốn khen những tài xế lái **tiết kiệm hơn** ở nửa cuối năm.

### Bảng dữ liệu

**`drivers`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `driver_id` | `INT` | Mã tài xế, không trùng nhau |
| `driver_name` | `VARCHAR` | Tên |

**`trips`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `trip_id` | `INT` | Mã chuyến, không trùng nhau |
| `driver_id` | `INT` | Ai lái |
| `trip_date` | `DATE` | Ngày |
| `distance_km` | `DECIMAL` | Số km |
| `fuel_consumed` | `DECIMAL` | Số lít xăng |

### Yêu cầu

**Hiệu suất** của một chuyến là `distance_km / fuel_consumed` (mỗi lít đi được mấy km). Với mỗi tài xế, tính hiệu suất trung bình nửa đầu năm (tháng 1 tới 6) và nửa cuối năm (tháng 7 tới 12).

Chỉ in người **có chuyến ở cả hai nửa** và **có cải thiện**, kèm mức cải thiện `efficiency_improvement` = nửa cuối trừ nửa đầu. Làm tròn 2 chữ số. Xếp mức cải thiện giảm dần, rồi tên tăng dần.

### Ví dụ

**Bảng `drivers`:**

| driver_id | driver_name |
| ---: | :--- |
| 1 | An |
| 2 | Bình |
| 3 | Chi |
| 4 | Dũng |

**Bảng `trips`:**

| trip_id | driver_id | trip_date | distance_km | fuel_consumed |
| ---: | ---: | :--- | ---: | ---: |
| 1 | 1 | 2026-02-15 | 120.00 | 10.00 |
| 2 | 1 | 2026-03-20 | 200.00 | 20.00 |
| 3 | 1 | 2026-08-10 | 150.00 | 10.00 |
| 4 | 2 | 2026-01-10 | 100.00 | 10.00 |
| 5 | 2 | 2026-09-15 | 250.00 | 20.00 |
| 6 | 3 | 2026-05-12 | 100.00 | 8.00 |
| 7 | 3 | 2026-10-01 | 90.00 | 9.00 |
| 8 | 4 | 2026-07-07 | 300.00 | 20.00 |

**Kết quả cần in ra:**

| driver_id | driver_name | first_half_avg | second_half_avg | efficiency_improvement |
| ---: | :--- | ---: | ---: | ---: |
| 1 | An | 11.00 | 15.00 | 4.00 |
| 2 | Bình | 10.00 | 12.50 | 2.50 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS drivers, trips;
CREATE TABLE drivers (driver_id INT PRIMARY KEY, driver_name VARCHAR(30));
CREATE TABLE trips (trip_id INT PRIMARY KEY, driver_id INT, trip_date DATE, distance_km DECIMAL(8,2), fuel_consumed DECIMAL(8,2));

INSERT INTO drivers VALUES (1, 'An'), (2, 'Bình'), (3, 'Chi'), (4, 'Dũng');
INSERT INTO trips VALUES
(1, 1, '2026-02-15', 120, 10), (2, 1, '2026-03-20', 200, 20), (3, 1, '2026-08-10', 150, 10),
(4, 2, '2026-01-10', 100, 10), (5, 2, '2026-09-15', 250, 20),
(6, 3, '2026-05-12', 100, 8), (7, 3, '2026-10-01', 90, 9),
(8, 4, '2026-07-07', 300, 20);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 1, 2026-03-20, 200, 20` trong `trips` nghĩa là "chuyến số 2, tài xế 1 (An), ngày 20/3, đi 200 km hết 20 lít", tức là mỗi lít đi được 10 km.

Bốn tài xế, bốn trường hợp:

| Tài xế | Nửa đầu | Nửa cuối | Kết quả |
| :--- | :--- | :--- | :--- |
| An | (12 + 10) / 2 = 11 | 15 | Cải thiện 4 |
| Bình | 10 | 12,5 | Cải thiện 2,5 |
| Chi | 12,5 | 10 | Kém đi, bỏ |
| Dũng | Không có chuyến | 15 | Thiếu một nửa, bỏ |

Đề yêu cầu **trung bình của các hiệu suất**, tính từng chuyến trước rồi mới lấy trung bình. Khác với lấy tổng km chia tổng lít.

## 3. Đáp án

```sql
WITH halves AS (
    SELECT driver_id,
           AVG(IF(MONTH(trip_date) <= 6, distance_km / fuel_consumed, NULL)) AS first_avg,
           AVG(IF(MONTH(trip_date) > 6, distance_km / fuel_consumed, NULL)) AS second_avg
    FROM trips
    GROUP BY driver_id
)
SELECT d.driver_id,
       d.driver_name,
       ROUND(h.first_avg, 2) AS first_half_avg,
       ROUND(h.second_avg, 2) AS second_half_avg,
       ROUND(h.second_avg - h.first_avg, 2) AS efficiency_improvement
FROM halves AS h
JOIN drivers AS d ON d.driver_id = h.driver_id
WHERE h.second_avg > h.first_avg
ORDER BY efficiency_improvement DESC, d.driver_name;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| CTE `halves` | Tính sẵn hai số trung bình cho mỗi tài xế, đặt tên để dùng lại |
| `MONTH(trip_date) <= 6` | Chuyến thuộc nửa đầu năm |
| `IF(..., distance_km / fuel_consumed, NULL)` | Chuyến của nửa này thì lấy hiệu suất, chuyến nửa kia thì bỏ qua |
| `WHERE h.second_avg > h.first_avg` | Chỉ giữ người có cải thiện |
| `ROUND(h.second_avg - h.first_avg, 2)` | Trừ hai số **chưa làm tròn**, rồi mới làm tròn |

Đọc thành lời: "Tính hiệu suất trung bình nửa đầu và nửa cuối của từng tài xế, giữ người có nửa cuối cao hơn."

### Câu lệnh chạy từng bước

**Bước 1. CTE `halves`:** 8 chuyến gom thành 4 dòng, mỗi tài xế hai số trung bình.

**Bước 2. `JOIN drivers`:** lấy thêm tên.

**Bước 3. `WHERE`:** loại Chi vì kém đi, loại Dũng vì so sánh với `NULL`.

**Bước 4. `SELECT`:** làm tròn và tính mức cải thiện.

**Bước 5. `ORDER BY`:** xếp từ cải thiện nhiều tới ít.

Bảng `halves`:

| driver_id | first_avg | second_avg |
| ---: | ---: | ---: |
| 1 | 11.0000000000 | 15.0000000000 |
| 2 | 10.0000000000 | 12.5000000000 |
| 3 | 12.5000000000 | 10.0000000000 |
| 4 | `NULL` | 15.0000000000 |

Dũng không có chuyến nửa đầu năm nên `first_avg` là `NULL`. Phép so sánh `15 > NULL` không đúng, nên `WHERE` tự loại Dũng. Không cần viết riêng điều kiện "có đủ hai nửa".

### Lỗi hay gặp

**1. Trừ hai số đã làm tròn.** `ROUND(a, 2) - ROUND(b, 2)` có thể lệch 0,01 so với `ROUND(a - b, 2)`. Chỉ làm tròn **một lần, ở cuối cùng**.

**2. `SUM(distance_km) / SUM(fuel_consumed)`.** Đó là hiệu suất chung, không phải trung bình các chuyến. An nửa đầu sẽ ra 320 / 30 = 10,67 thay vì 11.

**3. In cả người kém đi.** Đề hỏi tài xế "đã cải thiện".
