# 1729. Find Followers Count

> **Mức độ:** Easy · **Kiến thức:** `GROUP BY`, `ORDER BY` · **Ôn lại:** [GROUP BY](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-followers-count/)

## 1. Đề bài

### Bối cảnh

Bảng `Followers` ghi ai đang theo dõi ai.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Người **được** theo dõi |
| `follower_id` | `INT` | Người theo dõi. Hai cột cùng nhau là **khóa chính** |

### Yêu cầu

Đếm số người theo dõi của mỗi `user_id`, xếp theo `user_id` tăng dần.

### Ví dụ

**Bảng `Followers`:**

| user_id | follower_id |
| ---: | ---: |
| 0 | 1 |
| 1 | 0 |
| 2 | 0 |
| 2 | 1 |

**Kết quả cần in ra:**

| user_id | followers_count |
| ---: | ---: |
| 0 | 1 |
| 1 | 1 |
| 2 | 2 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Followers;
CREATE TABLE Followers (user_id INT, follower_id INT, PRIMARY KEY (user_id, follower_id));

INSERT INTO Followers VALUES (0, 1), (1, 0), (2, 0), (2, 1);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 0` nghĩa là "người 2 được người 0 theo dõi".

Mỗi dòng là một lượt theo dõi. Gom theo người **được** theo dõi rồi đếm dòng.

## 3. Đáp án

```sql
SELECT user_id, COUNT(*) AS followers_count
FROM Followers
GROUP BY user_id
ORDER BY user_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY user_id` | Gom theo người **được** theo dõi |
| `COUNT(*)` | Mỗi dòng là một người theo dõi, nên đếm dòng là ra số người |
| `ORDER BY user_id` | Xếp theo mã tăng dần |

Đọc thành lời: "Với mỗi người, đếm xem có bao nhiêu người theo dõi họ."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Followers`:** 4 lượt theo dõi.

**Bước 2. `GROUP BY user_id`:** 3 nhóm.

**Bước 3. `COUNT(*)`:** đếm từng nhóm.

**Bước 4. `ORDER BY`:** xếp theo mã.

| `user_id` | Người theo dõi | Số lượng |
| :---: | :--- | :---: |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 2 | 0, 1 | 2 |

Từ MySQL 8.0, `GROUP BY` **không còn tự sắp xếp** như các bản cũ. Đề đòi thứ tự thì phải viết `ORDER BY`.

### Lỗi hay gặp

**1. Gom nhầm `follower_id`.** Ra "mỗi người đang **đi** theo dõi bao nhiêu người", một câu hỏi khác.

**2. Tin rằng `GROUP BY` đã xếp sẵn.** Có thể đúng do tình cờ, vì MySQL đọc theo index. Không có gì bảo đảm.
