# 3832. Find Users with Persistent Behavior Patterns

> **Mức độ:** Hard · **Kiến thức:** Gaps and islands, `ROW_NUMBER` hai lần · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-users-with-persistent-behavior-patterns/)

## 1. Đề bài

### Bối cảnh

Bảng `activity` ghi mỗi ngày mỗi người làm **hành động** gì. Ta muốn tìm người giữ đúng **một thói quen** nhiều ngày liên tiếp.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Ai |
| `action_date` | `DATE` | Ngày |
| `action` | `VARCHAR` | Hành động. Ba cột cùng nhau là **khóa chính** |

### Yêu cầu

Tìm người có **chuỗi ít nhất 5 ngày liên tiếp**, trong đó mỗi ngày chỉ làm **đúng một** hành động, và ngày nào cũng là **cùng một** hành động.

Một người có nhiều chuỗi thì chỉ lấy chuỗi **dài nhất**. Dài bằng nhau thì lấy hành động có tên đứng trước theo bảng chữ cái. Vẫn bằng thì lấy chuỗi bắt đầu **muộn hơn**.

In `user_id`, `action`, `streak_length`, `start_date`, `end_date`. Xếp `streak_length` giảm dần, rồi `user_id` tăng dần.

### Ví dụ

**Bảng `activity`:**

| user_id | action_date | action |
| ---: | :--- | :--- |
| 1 | 2026-01-01 | login |
| 1 | 2026-01-02 | login |
| 1 | 2026-01-03 | login |
| 1 | 2026-01-04 | login |
| 1 | 2026-01-05 | login |
| 1 | 2026-01-06 | logout |
| 2 | 2026-01-01 | click |
| 2 | 2026-01-02 | click |
| 2 | 2026-01-03 | click |
| 2 | 2026-01-03 | view |
| 2 | 2026-01-04 | click |
| 2 | 2026-01-05 | click |
| 2 | 2026-01-06 | click |
| 3 | 2026-01-01 | view |
| 3 | 2026-01-02 | view |
| 3 | 2026-01-04 | view |
| 3 | 2026-01-05 | view |
| 3 | 2026-01-06 | view |

**Kết quả cần in ra:**

| user_id | action | streak_length | start_date | end_date |
| ---: | :--- | ---: | :--- | :--- |
| 1 | login | 5 | 2026-01-01 | 2026-01-05 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS activity;
CREATE TABLE activity (user_id INT, action_date DATE, action VARCHAR(20), PRIMARY KEY (user_id, action_date, action));

INSERT INTO activity VALUES
(1, '2026-01-01', 'login'), (1, '2026-01-02', 'login'), (1, '2026-01-03', 'login'), (1, '2026-01-04', 'login'), (1, '2026-01-05', 'login'), (1, '2026-01-06', 'logout'),
(2, '2026-01-01', 'click'), (2, '2026-01-02', 'click'), (2, '2026-01-03', 'click'), (2, '2026-01-03', 'view'), (2, '2026-01-04', 'click'), (2, '2026-01-05', 'click'), (2, '2026-01-06', 'click'),
(3, '2026-01-01', 'view'), (3, '2026-01-02', 'view'), (3, '2026-01-04', 'view'), (3, '2026-01-05', 'view'), (3, '2026-01-06', 'view');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 2026-01-03, view` nghĩa là "ngày 3/1, người dùng 2 làm hành động view". Cùng ngày đó họ còn làm cả `click`, tức là **hai** hành động trong một ngày.

| Người | Diễn biến | Kết quả |
| :---: | :--- | :--- |
| 1 | login từ 1/1 tới 5/1, rồi logout | Chuỗi login 5 ngày. Đạt |
| 2 | click từ 1/1 tới 6/1, nhưng ngày 3/1 có thêm view | Ngày 3/1 không tính, chuỗi bị **đứt** thành 2 ngày và 3 ngày |
| 3 | view, nhưng **thiếu** ngày 3/1 | Đứt thành 2 ngày và 3 ngày |

Chia thành ba việc:

1. Chỉ giữ những ngày có **đúng một** hành động.
2. Tìm các chuỗi ngày liên tiếp cùng hành động. Dùng mẹo của [bài 601](./0601-human-traffic-of-stadium.md): lấy **ngày trừ số thứ tự**. Các ngày liền nhau cho ra cùng một kết quả, đứt quãng thì kết quả đổi.
3. Trong các chuỗi từ 5 ngày, chọn một chuỗi cho mỗi người theo ba luật.

## 3. Đáp án

```sql
WITH single_action_days AS (
    SELECT user_id, action_date, MIN(action) AS action
    FROM activity
    GROUP BY user_id, action_date
    HAVING COUNT(*) = 1
),
numbered AS (
    SELECT user_id, action, action_date,
           DATE_SUB(action_date, INTERVAL ROW_NUMBER() OVER (
               PARTITION BY user_id, action ORDER BY action_date
           ) DAY) AS island
    FROM single_action_days
),
streaks AS (
    SELECT user_id, action,
           COUNT(*) AS streak_length,
           MIN(action_date) AS start_date,
           MAX(action_date) AS end_date,
           ROW_NUMBER() OVER (
               PARTITION BY user_id
               ORDER BY COUNT(*) DESC, action, MIN(action_date) DESC
           ) AS rn
    FROM numbered
    GROUP BY user_id, action, island
    HAVING COUNT(*) >= 5
)
SELECT user_id, action, streak_length, start_date, end_date
FROM streaks
WHERE rn = 1
ORDER BY streak_length DESC, user_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `HAVING COUNT(*) = 1` | Ngày đó chỉ có một hành động |
| `MIN(action) AS action` | Nhóm chỉ có một dòng, nên `MIN` lấy ra đúng hành động đó |
| `ROW_NUMBER() OVER (PARTITION BY user_id, action ...)` | Đánh số các ngày của cùng người, cùng hành động |
| `DATE_SUB(action_date, INTERVAL ... DAY)` | Ngày trừ số thứ tự. Kết quả giống nhau nghĩa là cùng một chuỗi |
| `GROUP BY user_id, action, island` | Mỗi chuỗi liên tiếp là một nhóm |
| `HAVING COUNT(*) >= 5` | Chỉ giữ chuỗi từ 5 ngày |
| `ORDER BY COUNT(*) DESC, action, MIN(action_date) DESC` | Ba luật chọn chuỗi của đề |

Đọc thành lời: "Bỏ những ngày có nhiều hành động, gom các ngày liền nhau cùng hành động thành chuỗi, giữ chuỗi từ 5 ngày và chọn chuỗi tốt nhất của mỗi người."

### Câu lệnh chạy từng bước

**Bước 1. CTE `single_action_days`:** bỏ ngày 3/1 của người 2.

**Bước 2. CTE `numbered`:** mỗi ngày có thêm cột `island` để nhận ra chuỗi.

**Bước 3. CTE `streaks`:** gom theo chuỗi, giữ chuỗi từ 5 ngày, đánh số trong từng người.

**Bước 4. `WHERE rn = 1`:** mỗi người một chuỗi.

**Bước 5. `ORDER BY`:** xếp chuỗi dài lên trước.

Xem người 2 sau khi bỏ ngày 3/1:

| ngày | action | số thứ tự | island |
| :--- | :--- | ---: | :--- |
| 2026-01-01 | click | 1 | 2025-12-31 |
| 2026-01-02 | click | 2 | 2025-12-31 |
| 2026-01-04 | click | 3 | 2026-01-01 |
| 2026-01-05 | click | 4 | 2026-01-01 |
| 2026-01-06 | click | 5 | 2026-01-01 |

Hai giá trị `island` khác nhau, nên là hai chuỗi: 2 ngày và 3 ngày. Không chuỗi nào đủ 5.

### Lỗi hay gặp

**1. Lọc ngày có một hành động sau khi tìm chuỗi.** Người 2 có 6 ngày click liên tiếp nên lọt vào. Việc loại ngày phải làm **trước**.

**2. `PARTITION BY user_id` khi đánh số để tìm chuỗi.** Chuỗi đổi hành động ở giữa vẫn bị coi là liên tục. Phải chia theo cả `action`.

**3. Dùng `COUNT(DISTINCT action) = 1` trên cả chuỗi mà quên ngày có hai hành động.** Hai điều kiện "mỗi ngày một hành động" và "cùng một hành động" là khác nhau.
