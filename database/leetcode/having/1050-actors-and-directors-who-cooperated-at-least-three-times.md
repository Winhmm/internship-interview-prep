# 1050. Actors and Directors Who Cooperated At Least Three Times

> **Mức độ:** Easy · **Kiến thức:** `GROUP BY` hai cột, `HAVING` · **Ôn lại:** [HAVING](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/actors-and-directors-who-cooperated-at-least-three-times/)

## 1. Đề bài

### Bối cảnh

Bảng `ActorDirector` ghi mỗi lần một diễn viên và một đạo diễn làm phim chung. Ta muốn tìm những **cặp đôi ăn ý**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `actor_id` | `INT` | Mã diễn viên |
| `director_id` | `INT` | Mã đạo diễn |
| `timestamp` | `INT` | Thời điểm hợp tác, **khóa chính** |

### Yêu cầu

Tìm mọi cặp `(actor_id, director_id)` đã hợp tác **ít nhất 3 lần**.

### Ví dụ

**Bảng `ActorDirector`:**

| actor_id | director_id | timestamp |
| ---: | ---: | ---: |
| 1 | 1 | 0 |
| 1 | 1 | 1 |
| 1 | 1 | 2 |
| 1 | 2 | 3 |
| 1 | 2 | 4 |
| 2 | 1 | 5 |
| 2 | 1 | 6 |

**Kết quả cần in ra:**

| actor_id | director_id |
| ---: | ---: |
| 1 | 1 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS ActorDirector;
CREATE TABLE ActorDirector (actor_id INT, director_id INT, timestamp INT PRIMARY KEY);

INSERT INTO ActorDirector VALUES (1, 1, 0), (1, 1, 1), (1, 1, 2), (1, 2, 3), (1, 2, 4), (2, 1, 5), (2, 1, 6);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 2, 3` nghĩa là "diễn viên 1 và đạo diễn 2 đã làm chung một phim, vào thời điểm 3".

Thứ cần đếm không phải là một diễn viên, cũng không phải là một đạo diễn, mà là **một cặp**. Diễn viên 1 xuất hiện 5 lần, nhưng chia cho hai đạo diễn khác nhau: 3 lần với đạo diễn 1, 2 lần với đạo diễn 2.

Vì vậy phải gom nhóm theo **cả hai cột cùng lúc**.

## 3. Đáp án

```sql
SELECT actor_id, director_id
FROM ActorDirector
GROUP BY actor_id, director_id
HAVING COUNT(*) >= 3;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY actor_id, director_id` | Hai dòng cùng nhóm khi **cả hai** cột đều giống nhau |
| `COUNT(*)` | Số dòng của nhóm, tức là số lần hợp tác |
| `HAVING COUNT(*) >= 3` | Chỉ giữ nhóm có từ 3 dòng trở lên |

Đọc thành lời: "Gom theo từng cặp diễn viên và đạo diễn, giữ lại cặp nào có từ 3 lần."

### Câu lệnh chạy từng bước

**Bước 1. `FROM ActorDirector`:** đọc 7 lần hợp tác.

**Bước 2. `GROUP BY`:** gom thành 3 nhóm, mỗi nhóm là một cặp.

**Bước 3. `HAVING COUNT(*) >= 3`:** chỉ cặp (1, 1) đạt.

**Bước 4. `SELECT`:** in mã hai người.

| actor_id | director_id | số lần | giữ lại? |
| ---: | ---: | ---: | :--- |
| 1 | 1 | 3 | Có |
| 1 | 2 | 2 | Không |
| 2 | 1 | 2 | Không |

### Lỗi hay gặp

**1. Chỉ `GROUP BY actor_id`.** Diễn viên 1 đếm ra 5 lần. MySQL cũng báo lỗi vì `director_id` không nằm trong `GROUP BY`.

**2. Dùng `WHERE COUNT(*) >= 3`.** `WHERE` chạy trước khi gom nhóm, lúc đó chưa có gì để đếm. Điều kiện trên kết quả đếm phải nằm ở `HAVING`.

**3. Viết `> 3`.** "Ít nhất 3" là tính cả 3.
