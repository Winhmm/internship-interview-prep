# 180. Consecutive Numbers

> **Mức độ:** Medium · **Kiến thức:** Self join, hoặc `LAG` · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/consecutive-numbers/)

## 1. Đề bài

### Bối cảnh

Bảng `Logs` ghi một dãy số theo thứ tự thời gian, `id` tăng dần từng 1.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Thứ tự, **khóa chính**, tự tăng |
| `num` | `VARCHAR` | Con số ghi được |

### Yêu cầu

Tìm những số xuất hiện **ít nhất 3 lần liên tiếp**.

### Ví dụ

**Bảng `Logs`:**

| id | num |
| ---: | :--- |
| 1 | 1 |
| 2 | 1 |
| 3 | 1 |
| 4 | 2 |
| 5 | 1 |
| 6 | 2 |
| 7 | 2 |

**Kết quả cần in ra:**

| ConsecutiveNums |
| :--- |
| 1 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Logs;
CREATE TABLE Logs (id INT PRIMARY KEY AUTO_INCREMENT, num VARCHAR(10));

INSERT INTO Logs (num) VALUES ('1'), ('1'), ('1'), ('2'), ('1'), ('2'), ('2');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `4, 2` nghĩa là "lần ghi thứ 4 ra số 2".

Số 2 xuất hiện 3 lần nhưng **không liền nhau**, nên không tính. `GROUP BY` và đếm là sai.

"Ba lần liên tiếp" nghĩa là: có một dòng mà nó, dòng ngay sau, và dòng sau nữa đều bằng nhau. Đặt ba dòng đó cạnh nhau bằng cách nhìn bảng **ba lần**.

## 3. Đáp án

```sql
SELECT DISTINCT a.num AS ConsecutiveNums
FROM Logs AS a
JOIN Logs AS b ON b.id = a.id + 1
JOIN Logs AS c ON c.id = a.id + 2
WHERE a.num = b.num AND b.num = c.num;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `Logs AS a` | Dòng đầu của bộ ba |
| `JOIN Logs AS b ON b.id = a.id + 1` | Dòng ngay sau |
| `JOIN Logs AS c ON c.id = a.id + 2` | Dòng sau nữa |
| `WHERE a.num = b.num AND b.num = c.num` | Cả ba dòng cùng một số |
| `SELECT DISTINCT` | Một số có thể có nhiều bộ ba, chỉ in một lần |

Đọc thành lời: "Đặt mỗi dòng cạnh hai dòng ngay sau nó, giữ những bộ ba có cùng một số."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Logs AS a`:** 7 dòng.

**Bước 2. Hai lần `JOIN`:** còn 5 bộ ba, vì hai dòng cuối không đủ hai dòng theo sau.

**Bước 3. `WHERE`:** chỉ bộ ba bắt đầu từ dòng 1 có ba số giống nhau.

**Bước 4. `SELECT DISTINCT`:** in số 1.

Sau hai lần nối, mỗi dòng là một "cửa sổ" ba số liền nhau:

| bắt đầu từ | số 1 | số 2 | số 3 | giữ lại? |
| ---: | :--- | :--- | :--- | :--- |
| 1 | 1 | 1 | 1 | Có |
| 2 | 1 | 1 | 2 | Không |
| 3 | 1 | 2 | 1 | Không |
| 4 | 2 | 1 | 2 | Không |
| 5 | 1 | 2 | 2 | Không |

`DISTINCT` cần thiết: một số xuất hiện 4 lần liền thì có hai cửa sổ cùng thỏa.

**Khi `id` có thể bị đứt quãng**, dùng `LAG` để nhìn về trước theo **thứ tự**, không theo con số:

```sql
SELECT DISTINCT num AS ConsecutiveNums
FROM (
    SELECT num,
           LAG(num, 1) OVER (ORDER BY id) AS prev1,
           LAG(num, 2) OVER (ORDER BY id) AS prev2
    FROM Logs
) AS t
WHERE num = prev1 AND num = prev2;
```

### Lỗi hay gặp

**1. `GROUP BY num HAVING COUNT(*) >= 3`.** Ra cả số 2.

**2. Quên `DISTINCT`.** Kết quả bị lặp.

**3. Viết `WHERE a.num = b.num = c.num`.** MySQL hiểu là `(a.num = b.num) = c.num`: so kết quả 1 hoặc 0 với `c.num`. Không báo lỗi, chỉ sai.
