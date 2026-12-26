# 585. Investments in 2016

> **Mức độ:** Medium · **Kiến thức:** `COUNT() OVER`, hoặc hai truy vấn con · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/investments-in-2016/)

## 1. Đề bài

### Bối cảnh

Công ty bảo hiểm ghi mỗi khách đã đầu tư bao nhiêu năm 2015 (`tiv_2015`), năm 2016 (`tiv_2016`), và tọa độ nhà của họ.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `pid` | `INT` | Mã khách, **khóa chính** |
| `tiv_2015` | `FLOAT` | Tổng đầu tư năm 2015 |
| `tiv_2016` | `FLOAT` | Tổng đầu tư năm 2016 |
| `lat` | `FLOAT` | Vĩ độ |
| `lon` | `FLOAT` | Kinh độ |

### Yêu cầu

Cộng `tiv_2016` của những khách thỏa **cả hai**: có `tiv_2015` **giống ít nhất một người khác**, và **không ai khác ở cùng tọa độ** `(lat, lon)`. Làm tròn 2 chữ số.

### Ví dụ

**Bảng `Insurance`:**

| pid | tiv_2015 | tiv_2016 | lat | lon |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 10.0 | 5.0 | 10.0 | 10.0 |
| 2 | 20.0 | 20.0 | 20.0 | 20.0 |
| 3 | 10.0 | 30.0 | 20.0 | 20.0 |
| 4 | 10.0 | 40.0 | 40.0 | 40.0 |

**Kết quả cần in ra:**

| tiv_2016 |
| ---: |
| 45.0 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Insurance;
CREATE TABLE Insurance (pid INT PRIMARY KEY, tiv_2015 FLOAT, tiv_2016 FLOAT, lat FLOAT, lon FLOAT);

INSERT INTO Insurance VALUES (1, 10, 5, 10, 10), (2, 20, 20, 20, 20), (3, 10, 30, 20, 20), (4, 10, 40, 40, 40);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, 10, 30, 20, 20` nghĩa là "khách 3 đầu tư 10 trong năm 2015, 30 trong năm 2016, ở tọa độ (20, 20)".

Dịch hai điều kiện sang phép đếm:

- "Giống ít nhất một người khác": số người cùng `tiv_2015` **lớn hơn 1**.
- "Không ai ở cùng chỗ": số người cùng `(lat, lon)` **bằng 1**.

Cần đếm theo nhóm mà vẫn giữ từng dòng: đúng việc của window function.

## 3. Đáp án

```sql
SELECT ROUND(SUM(tiv_2016), 2) AS tiv_2016
FROM (
    SELECT tiv_2016,
           COUNT(*) OVER (PARTITION BY tiv_2015) AS same_tiv,
           COUNT(*) OVER (PARTITION BY lat, lon) AS same_place
    FROM Insurance
) AS t
WHERE same_tiv > 1 AND same_place = 1;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `COUNT(*) OVER (PARTITION BY tiv_2015)` | Có bao nhiêu khách cùng mức đầu tư năm 2015, tính cả mình |
| `COUNT(*) OVER (PARTITION BY lat, lon)` | Có bao nhiêu khách ở cùng tọa độ, tính cả mình |
| `WHERE same_tiv > 1` | Có người khác cùng mức đầu tư |
| `AND same_place = 1` | Không ai khác ở cùng chỗ |
| `ROUND(SUM(tiv_2016), 2)` | Cộng tiền năm 2016 của những khách còn lại |

Đọc thành lời: "Gắn cho mỗi khách hai con số đếm, giữ khách đạt cả hai điều kiện, rồi cộng tiền năm 2016 của họ."

### Câu lệnh chạy từng bước

**Bước 1. Bảng con `t`:** 4 khách, mỗi khách có thêm hai cột đếm. Không dòng nào bị gộp.

**Bước 2. `WHERE`:** khách 2 không ai cùng mức đầu tư, khách 3 có người ở cùng chỗ, cả hai bị loại.

**Bước 3. `SUM`:** 5 + 40 = 45.

| pid | tiv_2015 | tiv_2016 | lat | lon | same_tiv | same_place |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 10.0 | 5.0 | 10.0 | 10.0 | 3 | 1 |
| 2 | 20.0 | 20.0 | 20.0 | 20.0 | 1 | 2 |
| 3 | 10.0 | 30.0 | 20.0 | 20.0 | 3 | 2 |
| 4 | 10.0 | 40.0 | 40.0 | 40.0 | 3 | 1 |

Khách 1 và 4 thỏa cả hai: 5 + 40 = 45. Khách 3 ở cùng chỗ với khách 2 nên bị loại.

**Không dùng window function:**

```sql
SELECT ROUND(SUM(tiv_2016), 2) AS tiv_2016
FROM Insurance
WHERE tiv_2015 IN (SELECT tiv_2015 FROM Insurance GROUP BY tiv_2015 HAVING COUNT(*) > 1)
  AND (lat, lon) IN (SELECT lat, lon FROM Insurance GROUP BY lat, lon HAVING COUNT(*) = 1);
```

### Lỗi hay gặp

**1. Kiểm tra `lat` và `lon` riêng rẽ.** Hai người cùng vĩ độ nhưng khác kinh độ là hai chỗ khác nhau. Phải so cả **cặp**.

**2. Cộng nhầm `tiv_2015`.** Tên hai cột chỉ khác một chữ số.
