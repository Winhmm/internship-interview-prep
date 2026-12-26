# 602. Friend Requests II: Who Has the Most Friends

> **Mức độ:** Medium · **Kiến thức:** `UNION ALL`, `GROUP BY`, `LIMIT` · **Ôn lại:** [truy vấn con](../../sql/06-subqueries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/friend-requests-ii-who-has-the-most-friends/)

## 1. Đề bài

### Bối cảnh

Bảng `RequestAccepted` ghi các lời mời kết bạn **đã được đồng ý**. Đồng ý rồi thì **cả hai** là bạn của nhau.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `requester_id` | `INT` | Người gửi lời mời |
| `accepter_id` | `INT` | Người đồng ý. Hai cột cùng nhau là **khóa chính** |
| `accept_date` | `DATE` | Ngày đồng ý |

### Yêu cầu

Tìm người có **nhiều bạn nhất**, và số bạn của người đó. Đề bảo đảm chỉ có một người như vậy.

### Ví dụ

**Bảng `RequestAccepted`:**

| requester_id | accepter_id | accept_date |
| ---: | ---: | :--- |
| 1 | 2 | 2026-06-03 |
| 1 | 3 | 2026-06-08 |
| 2 | 3 | 2026-06-08 |
| 3 | 4 | 2026-06-09 |

**Kết quả cần in ra:**

| id | num |
| ---: | ---: |
| 3 | 3 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS RequestAccepted;
CREATE TABLE RequestAccepted (requester_id INT, accepter_id INT, accept_date DATE, PRIMARY KEY (requester_id, accepter_id));

INSERT INTO RequestAccepted VALUES (1, 2, '2026-06-03'), (1, 3, '2026-06-08'), (2, 3, '2026-06-08'), (3, 4, '2026-06-09');
```

</details>

## 2. Hiểu đề

Người 3 có mặt ở **hai cột**: một lần gửi, hai lần đồng ý. Đếm riêng một cột thì thiếu.

Mẹo: xếp chồng hai cột lên nhau thành **một cột duy nhất**, rồi đếm bình thường. Xếp chồng là việc của `UNION ALL`.

## 3. Đáp án

```sql
SELECT id, COUNT(*) AS num
FROM (
    SELECT requester_id AS id FROM RequestAccepted
    UNION ALL
    SELECT accepter_id FROM RequestAccepted
) AS everyone
GROUP BY id
ORDER BY num DESC
LIMIT 1;
```

## 4. Giải thích đáp án

Bốn lời mời thành 8 dòng: 1, 1, 2, 3 (người gửi) và 2, 3, 3, 4 (người đồng ý). Đếm:

| người | số bạn |
| ---: | ---: |
| 3 | 3 |
| 1 | 2 |
| 2 | 2 |
| 4 | 1 |

Nếu có thể nhiều người cùng nhiều bạn nhất thì `LIMIT 1` không đủ, phải dùng `RANK()`.

### Lỗi hay gặp

**1. Dùng `UNION` thay cho `UNION ALL`.** `UNION` bỏ dòng trùng, mỗi người chỉ còn một dòng, và ai cũng có đúng 1 bạn.

**2. Chỉ đếm `requester_id`.** Ra người **gửi** nhiều nhất.
