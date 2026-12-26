# 1141. User Activity for the Past 30 Days I

> **Mức độ:** Easy · **Kiến thức:** `COUNT(DISTINCT)`, khoảng ngày · **Ôn lại:** [GROUP BY](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/user-activity-for-the-past-30-days-i/)

## 1. Đề bài

### Bối cảnh

Mạng xã hội ghi mọi hoạt động của người dùng: mở phiên, cuộn trang, gửi tin, kết thúc phiên.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Mã người dùng |
| `session_id` | `INT` | Mã phiên |
| `activity_date` | `DATE` | Ngày hoạt động |
| `activity_type` | `ENUM` | Loại hoạt động. Bảng **có thể có dòng trùng** |

### Yêu cầu

Đếm số **người hoạt động mỗi ngày** trong **30 ngày kết thúc vào 27/07/2019** (tính cả ngày đó). Ngày không có ai thì không cần in.

### Ví dụ

**Bảng `Activity`:**

| user_id | session_id | activity_date | activity_type |
| ---: | ---: | :--- | :--- |
| 1 | 1 | 2019-07-20 | open_session |
| 1 | 1 | 2019-07-20 | scroll_down |
| 2 | 4 | 2019-07-20 | open_session |
| 2 | 4 | 2019-07-21 | send_message |
| 3 | 2 | 2019-07-21 | open_session |
| 3 | 2 | 2019-07-21 | end_session |
| 4 | 3 | 2019-06-27 | open_session |
| 4 | 5 | 2019-06-28 | open_session |

**Kết quả cần in ra:**

| day | active_users |
| :--- | ---: |
| 2019-06-28 | 1 |
| 2019-07-20 | 2 |
| 2019-07-21 | 2 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Activity;
CREATE TABLE Activity (user_id INT, session_id INT, activity_date DATE, activity_type ENUM('open_session', 'end_session', 'scroll_down', 'send_message'));

INSERT INTO Activity VALUES
(1, 1, '2019-07-20', 'open_session'), (1, 1, '2019-07-20', 'scroll_down'), (2, 4, '2019-07-20', 'open_session'),
(2, 4, '2019-07-21', 'send_message'), (3, 2, '2019-07-21', 'open_session'), (3, 2, '2019-07-21', 'end_session'),
(4, 3, '2019-06-27', 'open_session'), (4, 5, '2019-06-28', 'open_session');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 4, 2019-07-21, send_message` nghĩa là "ngày 21/7, người dùng 2 gửi tin nhắn, trong phiên số 4".

Hai điểm dễ sai:

1. **Đếm người, không đếm hoạt động.** Người 1 có hai dòng ngày 20/7, vẫn là một người: `COUNT(DISTINCT user_id)`.
2. **30 ngày tính cả ngày cuối.** Ngày đầu là 27/7 lùi **29** ngày, tức 28/6. Ngày 27/6 nằm ngoài.

## 3. Đáp án

```sql
SELECT activity_date AS day, COUNT(DISTINCT user_id) AS active_users
FROM Activity
WHERE activity_date BETWEEN DATE_SUB('2019-07-27', INTERVAL 29 DAY) AND '2019-07-27'
GROUP BY activity_date;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `DATE_SUB('2019-07-27', INTERVAL 29 DAY)` | Ngày 27/7 lùi 29 ngày, ra 28/6 |
| `WHERE activity_date BETWEEN ... AND ...` | Chỉ giữ 30 ngày đề hỏi, tính cả hai đầu |
| `GROUP BY activity_date` | Mỗi ngày một nhóm |
| `COUNT(DISTINCT user_id)` | Đếm số **người** khác nhau trong ngày |

Đọc thành lời: "Trong 30 ngày kết thúc vào 27/7, đếm mỗi ngày có bao nhiêu người khác nhau hoạt động."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Activity`:** 8 dòng.

**Bước 2. `WHERE`:** bỏ dòng ngày 27/6, còn 7 dòng.

**Bước 3. `GROUP BY activity_date`:** 3 ngày.

**Bước 4. `COUNT(DISTINCT user_id)`:** đếm người, bỏ trùng.

| ngày | số dòng | số người | trong 30 ngày? |
| :--- | ---: | ---: | :--- |
| 2019-06-27 | 1 | 1 | Không |
| 2019-06-28 | 1 | 1 | Có |
| 2019-07-20 | 3 | 2 | Có |
| 2019-07-21 | 3 | 2 | Có |

Kiểm tra số ngày bằng cách nhẩm trên khoảng nhỏ: "2 ngày kết thúc vào ngày 27" là 26 và 27, lùi **1** ngày. Vậy 30 ngày thì lùi 29.

### Lỗi hay gặp

**1. Lùi 30 ngày.** Thành 31 ngày, lọt thêm ngày 27/6.

**2. Chỉ viết `DATEDIFF('2019-07-27', activity_date) < 30`.** Đúng ở cận dưới, nhưng ngày **sau** 27/7 cho hiệu số âm, cũng nhỏ hơn 30 và lọt vào. Phải thêm `activity_date <= '2019-07-27'`. Ngoài ra đặt hàm lên cột làm [mất index](../../performance/03-query-optimization.md#21-đừng-đặt-hàm-lên-cột).

**3. `COUNT(DISTINCT session_id)`.** Một người có thể mở nhiều phiên trong ngày.
