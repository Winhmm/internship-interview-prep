# 197. Rising Temperature

> **Mức độ:** Easy · **Kiến thức:** Self join, `DATEDIFF` · **Ôn lại:** [self join](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/rising-temperature/)

## 1. Đề bài

### Bối cảnh

Trạm khí tượng ghi nhiệt độ mỗi ngày một dòng. Có ngày máy hỏng nên **bị thiếu**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã dòng, **khóa chính** |
| `recordDate` | `DATE` | Ngày đo, không trùng nhau |
| `temperature` | `INT` | Nhiệt độ |

### Yêu cầu

Tìm `id` của những ngày **nóng hơn hôm trước đó một ngày** (đúng ngày liền trước trên lịch).

### Ví dụ

**Bảng `Weather`:**

| id | recordDate | temperature |
| ---: | :--- | ---: |
| 1 | 2026-07-01 | 30 |
| 2 | 2026-07-02 | 33 |
| 3 | 2026-07-03 | 31 |
| 4 | 2026-07-05 | 35 |
| 5 | 2026-07-06 | 36 |

**Kết quả cần in ra:**

| id |
| ---: |
| 2 |
| 5 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Weather;
CREATE TABLE Weather (id INT PRIMARY KEY, recordDate DATE UNIQUE, temperature INT);

INSERT INTO Weather VALUES
(1, '2026-07-01', 30), (2, '2026-07-02', 33), (3, '2026-07-03', 31), (4, '2026-07-05', 35), (5, '2026-07-06', 36);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 2026-07-02, 33` nghĩa là "bản ghi số 2, ngày 2/7, nhiệt độ 33 độ".

So hôm nay với hôm qua là so hai dòng của **cùng một bảng**: lại là self join.

Cái bẫy: ngày 5/7 nóng hơn dòng ngay trên nó (3/7), nhưng ngày 4/7 **không có dữ liệu**. Không có "hôm qua" để so thì không tính. Vì vậy phải ghép theo **ngày**, không ghép theo `id`.

## 3. Đáp án

```sql
SELECT today.id
FROM Weather AS today
JOIN Weather AS yesterday ON DATEDIFF(today.recordDate, yesterday.recordDate) = 1
WHERE today.temperature > yesterday.temperature;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `Weather AS today` | Bản thứ nhất của bảng, vai **hôm nay** |
| `Weather AS yesterday` | Bản thứ hai, vai **hôm qua** |
| `DATEDIFF(today.recordDate, yesterday.recordDate) = 1` | Hai ngày cách nhau đúng một ngày |
| `today.temperature > yesterday.temperature` | Hôm nay nóng hơn |

Đọc thành lời: "Ghép mỗi ngày với ngày ngay trước nó, giữ những ngày nóng hơn."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Weather AS today`:** 5 ngày.

**Bước 2. `JOIN ... yesterday`:** chỉ 3 ngày có hôm qua trong bảng.

**Bước 3. `WHERE`:** so nhiệt độ từng cặp.

**Bước 4. `SELECT today.id`:** in mã của ngày **sau** trong cặp.

`DATEDIFF(a, b)` trả về số ngày từ `b` tới `a`. Bằng 1 nghĩa là `a` ngay sau `b`.

| id | hôm nay | nhiệt độ | hôm qua | nhiệt độ hôm qua | giữ lại? |
| ---: | :--- | ---: | :--- | ---: | :--- |
| 2 | 2026-07-02 | 33 | 2026-07-01 | 30 | Có |
| 3 | 2026-07-03 | 31 | 2026-07-02 | 33 | Không |
| 5 | 2026-07-06 | 36 | 2026-07-05 | 35 | Có |

Dòng `id = 4` (5/7) không ghép được với ai, nên không xuất hiện.

### Lỗi hay gặp

**1. Ghép bằng `today.id = yesterday.id + 1`.** `id` liền nhau không có nghĩa là ngày liền nhau. Ở đây sẽ ra thừa `id = 4`.

**2. Trừ thẳng hai ngày:** `today.recordDate - yesterday.recordDate = 1`. MySQL đổi ngày thành số `20260801 - 20260731 = 70`, nên sai mỗi khi sang tháng mới.

**3. Đảo thứ tự trong `DATEDIFF`.** Ra `-1`, không khớp dòng nào, hoặc tệ hơn là ra kết quả ngược.
