# 1661. Average Time of Process per Machine

> **Mức độ:** Easy · **Kiến thức:** Self join, `AVG`, `ROUND` · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/average-time-of-process-per-machine/)

## 1. Đề bài

### Bối cảnh

Nhà máy có nhiều máy, mỗi máy chạy nhiều tiến trình. Mỗi tiến trình để lại **hai dòng**: lúc bắt đầu và lúc kết thúc.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `machine_id` | `INT` | Mã máy |
| `process_id` | `INT` | Mã tiến trình trên máy đó |
| `activity_type` | `ENUM('start', 'end')` | Bắt đầu hay kết thúc |
| `timestamp` | `FLOAT` | Thời điểm, tính bằng giây |

### Yêu cầu

Tính **thời gian trung bình** hoàn thành một tiến trình của mỗi máy, làm tròn 3 chữ số thập phân.

### Ví dụ

**Bảng `Activity`:**

| machine_id | process_id | activity_type | timestamp |
| ---: | ---: | :--- | ---: |
| 0 | 0 | start | 0.5 |
| 0 | 0 | end | 1.5 |
| 0 | 1 | start | 3.0 |
| 0 | 1 | end | 4.5 |
| 1 | 0 | start | 0.5 |
| 1 | 0 | end | 2.5 |
| 1 | 1 | start | 1.0 |
| 1 | 1 | end | 5.0 |

**Kết quả cần in ra:**

| machine_id | processing_time |
| ---: | ---: |
| 0 | 1.25 |
| 1 | 3.0 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Activity;
CREATE TABLE Activity (machine_id INT, process_id INT, activity_type ENUM('start', 'end'), timestamp FLOAT, PRIMARY KEY (machine_id, process_id, activity_type));

INSERT INTO Activity VALUES
(0, 0, 'start', 0.5), (0, 0, 'end', 1.5), (0, 1, 'start', 3), (0, 1, 'end', 4.5),
(1, 0, 'start', 0.5), (1, 0, 'end', 2.5), (1, 1, 'start', 1), (1, 1, 'end', 5);
```

</details>

## 2. Hiểu đề

Muốn tính "kết thúc trừ bắt đầu" thì hai thời điểm phải nằm trên **cùng một dòng**. Hiện chúng nằm ở hai dòng khác nhau. Self join sẽ kéo chúng về một dòng.

Một cặp khớp nhau khi: **cùng máy, cùng tiến trình**, một dòng là `start`, một dòng là `end`.

## 3. Đáp án

```sql
SELECT s.machine_id, ROUND(AVG(e.timestamp - s.timestamp), 3) AS processing_time
FROM Activity AS s
JOIN Activity AS e
  ON e.machine_id = s.machine_id
 AND e.process_id = s.process_id
 AND e.activity_type = 'end'
WHERE s.activity_type = 'start'
GROUP BY s.machine_id;
```

## 4. Giải thích đáp án

Sau khi ghép, mỗi dòng là một tiến trình trọn vẹn:

| máy | tiến trình | bắt đầu | kết thúc | mất |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0.5 | 1.5 | 1.0 |
| 0 | 1 | 3.0 | 4.5 | 1.5 |
| 1 | 0 | 0.5 | 2.5 | 2.0 |
| 1 | 1 | 1.0 | 5.0 | 4.0 |

Máy 0: trung bình của 1 và 1,5 là 1,25. Máy 1: trung bình của 2 và 4 là 3.

**Mẹo không cần `JOIN`:** cho `start` mang dấu trừ rồi cộng tất cả lại, chia cho số tiến trình:

```sql
SELECT machine_id,
       ROUND(SUM(IF(activity_type = 'end', timestamp, -timestamp)) / COUNT(DISTINCT process_id), 3) AS processing_time
FROM Activity
GROUP BY machine_id;
```

### Lỗi hay gặp

**1. Quên nối theo `process_id`.** Lúc bắt đầu của tiến trình 0 bị ghép với lúc kết thúc của tiến trình 1.

**2. Ở cách hai, chia cho `COUNT(*)`.** Mỗi tiến trình có hai dòng, kết quả chỉ còn một nửa.
