# 1407. Top Travellers

> **Mức độ:** Easy · **Kiến thức:** `LEFT JOIN`, `COALESCE`, `ORDER BY` hai cột · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/top-travellers/)

## 1. Đề bài

### Bối cảnh

Ứng dụng đi xe chung có danh sách người dùng, và danh sách các chuyến đi kèm quãng đường.

### Bảng dữ liệu

**`Users`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã người dùng, không trùng nhau |
| `name` | `VARCHAR` | Tên |

**`Rides`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã chuyến, không trùng nhau |
| `user_id` | `INT` | Ai đi chuyến này |
| `distance` | `INT` | Quãng đường |

### Yêu cầu

In tên và **tổng quãng đường** (`travelled_distance`) của **mọi** người. Ai chưa đi chuyến nào thì ghi 0. Xếp quãng đường giảm dần, bằng nhau thì xếp theo tên tăng dần.

### Ví dụ

**Bảng `Users`:**

| id | name |
| ---: | :--- |
| 1 | Lan |
| 2 | Huy |
| 3 | Bảo |
| 4 | An |
| 7 | An |

**Bảng `Rides`:**

| id | user_id | distance |
| ---: | ---: | ---: |
| 1 | 1 | 120 |
| 2 | 2 | 317 |
| 3 | 7 | 200 |
| 4 | 1 | 80 |

**Kết quả cần in ra:**

| name | travelled_distance |
| :--- | ---: |
| Huy | 317 |
| An | 200 |
| Lan | 200 |
| An | 0 |
| Bảo | 0 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Users, Rides;
CREATE TABLE Users (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE Rides (id INT PRIMARY KEY, user_id INT, distance INT);

INSERT INTO Users VALUES (1, 'Lan'), (2, 'Huy'), (3, 'Bảo'), (4, 'An'), (7, 'An');
INSERT INTO Rides VALUES (1, 1, 120), (2, 2, 317), (3, 7, 200), (4, 1, 80);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `4, 1, 80` trong `Rides` nghĩa là "chuyến số 4, người dùng số 1 (Lan) đi 80 km".

Ba chỗ cần để ý:

1. Bảo và một bạn An chưa đi chuyến nào, vẫn phải có mặt với số **0**.
2. **Hai người cùng tên An** (mã 4 và 7) là hai người khác nhau. Gom theo tên là cộng nhầm quãng đường của họ vào nhau.
3. Lan đi 120 + 80 = 200, An (mã 7) cũng 200. Bằng nhau nên xếp theo tên: An trước Lan.

## 3. Đáp án

```sql
SELECT u.name, COALESCE(SUM(r.distance), 0) AS travelled_distance
FROM Users AS u
LEFT JOIN Rides AS r ON r.user_id = u.id
GROUP BY u.id, u.name
ORDER BY travelled_distance DESC, u.name;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `LEFT JOIN Rides AS r` | Giữ đủ mọi người, ai không có chuyến thì phần chuyến là `NULL` |
| `SUM(r.distance)` | Cộng quãng đường của từng người |
| `COALESCE(..., 0)` | Nếu tổng là `NULL` thì đổi thành 0 |
| `GROUP BY u.id, u.name` | Mỗi **người** một nhóm, phân biệt bằng mã |
| `ORDER BY travelled_distance DESC, u.name` | Xa nhất lên đầu, bằng nhau thì theo tên |

Đọc thành lời: "Với mỗi người dùng, cộng quãng đường các chuyến của họ, không có chuyến nào thì là 0, rồi xếp từ xa tới gần."

### Câu lệnh chạy từng bước

**Bước 1. `LEFT JOIN`:** Lan ghép được 2 chuyến, Huy và An (7) mỗi người 1 chuyến, Bảo và An (4) có phần chuyến là `NULL`.

**Bước 2. `GROUP BY u.id, u.name`:** 5 nhóm cho 5 người.

**Bước 3. `COALESCE(SUM(...), 0)`:** tính tổng, `NULL` đổi thành 0.

**Bước 4. `ORDER BY`:** xếp hai cấp.

| mã | tên | SUM | sau COALESCE |
| ---: | :--- | ---: | ---: |
| 1 | Lan | 200 | 200 |
| 2 | Huy | 317 | 317 |
| 3 | Bảo | `NULL` | 0 |
| 4 | An | `NULL` | 0 |
| 7 | An | 200 | 200 |

`SUM` của một nhóm toàn `NULL` là `NULL`, không phải 0. Đó là lý do phải có `COALESCE`.

### Lỗi hay gặp

**1. `GROUP BY u.name`.** Hai bạn An bị gộp làm một, kết quả thiếu một dòng.

**2. Dùng `JOIN` thường.** Mất Bảo và An (mã 4).

**3. Quên `COALESCE`.** In ra `NULL` thay vì 0.
