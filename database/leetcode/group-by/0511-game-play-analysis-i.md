# 511. Game Play Analysis I

> **Mức độ:** Easy · **Kiến thức:** `MIN`, `GROUP BY` · **Ôn lại:** [GROUP BY](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/game-play-analysis-i/)

## 1. Đề bài

### Bối cảnh

Bảng `Activity` ghi mỗi ngày mỗi người chơi đã đăng nhập bằng thiết bị nào và chơi mấy ván.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `player_id` | `INT` | Mã người chơi |
| `device_id` | `INT` | Mã thiết bị |
| `event_date` | `DATE` | Ngày chơi. Cùng với `player_id` là **khóa chính** |
| `games_played` | `INT` | Số ván (có thể là 0) |

### Yêu cầu

Tìm **ngày đăng nhập đầu tiên** của mỗi người chơi.

### Ví dụ

**Bảng `Activity`:**

| player_id | device_id | event_date | games_played |
| ---: | ---: | :--- | ---: |
| 1 | 2 | 2026-03-01 | 5 |
| 1 | 2 | 2026-05-02 | 6 |
| 2 | 3 | 2026-06-25 | 1 |
| 3 | 1 | 2026-03-02 | 0 |
| 3 | 4 | 2026-07-03 | 5 |

**Kết quả cần in ra:**

| player_id | first_login |
| ---: | :--- |
| 1 | 2026-03-01 |
| 2 | 2026-06-25 |
| 3 | 2026-03-02 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Activity;
CREATE TABLE Activity (player_id INT, device_id INT, event_date DATE, games_played INT, PRIMARY KEY (player_id, event_date));

INSERT INTO Activity VALUES (1, 2, '2026-03-01', 5), (1, 2, '2026-05-02', 6), (2, 3, '2026-06-25', 1), (3, 1, '2026-03-02', 0), (3, 4, '2026-07-03', 5);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 2, 2026-03-01, 5` nghĩa là "ngày 1/3, người chơi 1 dùng thiết bị 2, chơi 5 ván".

"**Mỗi** người chơi" là dấu hiệu của `GROUP BY player_id`. "Đầu tiên" là ngày **nhỏ nhất**: `MIN(event_date)`.

## 3. Đáp án

```sql
SELECT player_id, MIN(event_date) AS first_login
FROM Activity
GROUP BY player_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY player_id` | Gom mọi ngày chơi của cùng một người |
| `MIN(event_date)` | Ngày nhỏ nhất trong nhóm, tức là ngày sớm nhất |
| `AS first_login` | Đặt tên cột đúng như đề yêu cầu |

Đọc thành lời: "Với mỗi người chơi, lấy ngày sớm nhất họ xuất hiện trong bảng."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Activity`:** 5 dòng.

**Bước 2. `GROUP BY player_id`:** 3 nhóm.

**Bước 3. `MIN(event_date)`:** mỗi nhóm lấy một ngày.

| Nhóm | Các ngày | `MIN` |
| :---: | :--- | :--- |
| 1 | 01/03, 02/05 | 01/03 |
| 2 | 25/06 | 25/06 |
| 3 | 02/03, 03/07 | 02/03 |

`MIN` dùng được cho cả ngày và chữ, không chỉ số. Ngày cũ hơn là nhỏ hơn.

Bài này là nền cho [bài 550](../subqueries/0550-game-play-analysis-iv.md).

### Lỗi hay gặp

**1. Thêm `device_id` vào `SELECT`.** MySQL báo lỗi `ONLY_FULL_GROUP_BY`: mỗi người có nhiều thiết bị, không biết in cái nào. Muốn lấy thiết bị của lần đầu thì phải dùng [window function](../../sql/10-window-functions.md).

**2. Dùng `ORDER BY event_date LIMIT 1`.** Chỉ ra **một** dòng cho cả bảng, không phải mỗi người một dòng.
