# 1204. Last Person to Fit in the Bus

> **Mức độ:** Medium · **Kiến thức:** `SUM() OVER`, tổng cộng dồn · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/last-person-to-fit-in-the-bus/)

## 1. Đề bài

### Bối cảnh

Mọi người xếp hàng lên xe buýt theo thứ tự `turn`. Xe chở tối đa **1000 kg**. Ai lên mà vượt quá thì dừng ở người trước đó.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `person_id` | `INT` | Mã người, **khóa chính** |
| `person_name` | `VARCHAR` | Tên |
| `weight` | `INT` | Cân nặng (kg) |
| `turn` | `INT` | Thứ tự lên xe, từ 1 |

### Yêu cầu

Tìm tên **người cuối cùng** lên được xe mà tổng cân nặng không vượt 1000. Người đầu tiên luôn lên được.

### Ví dụ

**Bảng `Queue`:**

| person_id | person_name | weight | turn |
| ---: | :--- | ---: | ---: |
| 1 | Em | 500 | 6 |
| 2 | Hà | 200 | 4 |
| 3 | Chi | 350 | 2 |
| 4 | Bình | 175 | 5 |
| 5 | An | 250 | 1 |
| 6 | Dũng | 400 | 3 |

**Kết quả cần in ra:**

| person_name |
| :--- |
| Dũng |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Queue;
CREATE TABLE Queue (person_id INT PRIMARY KEY, person_name VARCHAR(30), weight INT, turn INT);

INSERT INTO Queue VALUES (5, 'An', 250, 1), (4, 'Bình', 175, 5), (3, 'Chi', 350, 2), (6, 'Dũng', 400, 3), (1, 'Em', 500, 6), (2, 'Hà', 200, 4);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, Chi, 350, 2` nghĩa là "Chi có mã 3, nặng 350, lên xe thứ hai".

Tưởng tượng một cái cân đặt dưới xe. Mỗi người bước lên, kim chỉ **tổng từ đầu tới giờ**. Đó là tổng cộng dồn (running total), đúng việc của `SUM() OVER (ORDER BY ...)`.

Trong các dòng có tổng không quá 1000, lấy người có tổng **lớn nhất**.

## 3. Đáp án

```sql
SELECT person_name
FROM (
    SELECT person_name, turn, SUM(weight) OVER (ORDER BY turn) AS total
    FROM Queue
) AS t
WHERE total <= 1000
ORDER BY turn DESC
LIMIT 1;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `SUM(weight) OVER (ORDER BY turn)` | Tổng cân nặng cộng dồn, từ người đầu tiên tới người này |
| Bảng con `t` | Cần có để `WHERE` dùng được cột `total` |
| `WHERE total <= 1000` | Những người lên được xe |
| `ORDER BY turn DESC LIMIT 1` | Người lên sau cùng trong số đó |

Đọc thành lời: "Cộng dồn cân nặng theo thứ tự lên xe, giữ những người chưa vượt 1000, lấy người cuối cùng."

### Câu lệnh chạy từng bước

**Bước 1. Bảng con `t`:** 6 người, mỗi người có tổng tính tới mình.

**Bước 2. `WHERE total <= 1000`:** còn An, Chi, Dũng.

**Bước 3. `ORDER BY turn DESC`:** Dũng lên đầu.

**Bước 4. `LIMIT 1`:** lấy Dũng.

| thứ tự | tên | nặng | tổng tới đây | lên được? |
| ---: | :--- | ---: | ---: | :--- |
| 1 | An | 250 | 250 | Có |
| 2 | Chi | 350 | 600 | Có |
| 3 | Dũng | 400 | 1000 | Có |
| 4 | Hà | 200 | 1200 | Không |
| 5 | Bình | 175 | 1375 | Không |
| 6 | Em | 500 | 1875 | Không |

Phải bọc trong bảng con, vì window function được tính **sau** `WHERE`. Viết `WHERE SUM(...) OVER (...) <= 1000` sẽ báo lỗi.

### Lỗi hay gặp

**1. Xếp theo `person_id`.** Thứ tự lên xe là `turn`, và nó không trùng thứ tự dòng trong bảng.

**2. Dùng `< 1000`.** Tổng đúng bằng 1000 vẫn chấp nhận được, chính là trường hợp của Dũng.

**3. Tự nối bảng để cộng dồn** (`JOIN Queue b ON b.turn <= a.turn`). Vẫn đúng, nhưng với 10.000 người thì phải ghép khoảng 50 triệu cặp.
