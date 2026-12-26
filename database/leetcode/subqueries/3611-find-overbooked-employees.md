# 3611. Find Overbooked Employees

> **Mức độ:** Medium · **Kiến thức:** Gom nhóm **hai lần**, `YEARWEEK` · **Ôn lại:** [truy vấn con](../../sql/06-subqueries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-overbooked-employees/)

## 1. Đề bài

### Bối cảnh

Công ty nghi rằng một số nhân viên họp quá nhiều, không còn thì giờ làm việc. Bảng `meetings` ghi mỗi cuộc họp của mỗi người.

### Bảng dữ liệu

**`employees`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `employee_id` | `INT` | Mã nhân viên, không trùng nhau |
| `employee_name` | `VARCHAR` | Tên |
| `department` | `VARCHAR` | Phòng ban |

**`meetings`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `meeting_id` | `INT` | Mã cuộc họp, không trùng nhau |
| `employee_id` | `INT` | Ai họp |
| `meeting_date` | `DATE` | Ngày |
| `meeting_type` | `VARCHAR` | `Team`, `Client` hoặc `Training` |
| `duration_hours` | `DECIMAL` | Họp mấy giờ |

### Yêu cầu

Một tuần làm việc 40 giờ, tính từ **thứ hai tới chủ nhật**. Tuần nào một người họp **hơn 20 giờ** thì gọi là tuần **nặng họp**.

Tìm những người có **ít nhất 2 tuần** nặng họp, in thông tin và số tuần đó (`meeting_heavy_weeks`). Xếp số tuần giảm dần, rồi tên tăng dần.

### Ví dụ

**Bảng `employees`:**

| employee_id | employee_name | department |
| ---: | :--- | :--- |
| 1 | An | Kỹ thuật |
| 2 | Bình | Tiếp thị |
| 3 | Chi | Bán hàng |

**Bảng `meetings`:**

| meeting_id | employee_id | meeting_date | meeting_type | duration_hours |
| ---: | ---: | :--- | :--- | ---: |
| 1 | 1 | 2026-06-01 | Team | 8.0 |
| 2 | 1 | 2026-06-02 | Client | 6.0 |
| 3 | 1 | 2026-06-07 | Training | 7.0 |
| 4 | 1 | 2026-06-08 | Team | 12.0 |
| 5 | 1 | 2026-06-09 | Client | 9.0 |
| 6 | 2 | 2026-06-01 | Team | 15.0 |
| 7 | 2 | 2026-06-03 | Client | 8.0 |
| 8 | 3 | 2026-06-01 | Team | 10.0 |
| 9 | 3 | 2026-06-02 | Team | 10.0 |
| 10 | 3 | 2026-06-08 | Client | 22.0 |

**Kết quả cần in ra:**

| employee_id | employee_name | department | meeting_heavy_weeks |
| ---: | :--- | :--- | ---: |
| 1 | An | Kỹ thuật | 2 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS employees, meetings;
CREATE TABLE employees (employee_id INT PRIMARY KEY, employee_name VARCHAR(30), department VARCHAR(20));
CREATE TABLE meetings (meeting_id INT PRIMARY KEY, employee_id INT, meeting_date DATE, meeting_type VARCHAR(20), duration_hours DECIMAL(4,1));

INSERT INTO employees VALUES (1, 'An', 'Kỹ thuật'), (2, 'Bình', 'Tiếp thị'), (3, 'Chi', 'Bán hàng');
INSERT INTO meetings VALUES
(1, 1, '2026-06-01', 'Team', 8), (2, 1, '2026-06-02', 'Client', 6), (3, 1, '2026-06-07', 'Training', 7),
(4, 1, '2026-06-08', 'Team', 12), (5, 1, '2026-06-09', 'Client', 9),
(6, 2, '2026-06-01', 'Team', 15), (7, 2, '2026-06-03', 'Client', 8),
(8, 3, '2026-06-01', 'Team', 10), (9, 3, '2026-06-02', 'Team', 10), (10, 3, '2026-06-08', 'Client', 22);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `5, 1, 2026-06-09, Client, 9` trong `meetings` nghĩa là "ngày 9/6, An họp với khách hàng 9 tiếng".

Câu hỏi có hai tầng, mỗi tầng là một lần gom nhóm:

1. Gom theo **(người, tuần)**: cộng giờ họp, giữ tuần nào hơn 20 giờ.
2. Gom theo **người**: đếm số tuần còn lại, giữ ai có từ 2 tuần.

| Người | Tuần 1/6 tới 7/6 | Tuần 8/6 tới 14/6 | Tuần nặng họp |
| :--- | :---: | :---: | :---: |
| An | 21 | 21 | 2 |
| Bình | 23 | 0 | 1 |
| Chi | **20**, không tính vì phải **hơn** 20 | 22 | 1 |

Ngày 7/6/2026 là **chủ nhật**, thuộc cùng tuần với ngày 1/6. Vì vậy phải bảo MySQL tính tuần bắt đầu từ thứ hai.

## 3. Đáp án

```sql
WITH heavy_weeks AS (
    SELECT employee_id, YEARWEEK(meeting_date, 1) AS week_no
    FROM meetings
    GROUP BY employee_id, week_no
    HAVING SUM(duration_hours) > 20
)
SELECT e.employee_id, e.employee_name, e.department,
       COUNT(*) AS meeting_heavy_weeks
FROM heavy_weeks AS h
JOIN employees AS e ON e.employee_id = h.employee_id
GROUP BY e.employee_id, e.employee_name, e.department
HAVING COUNT(*) >= 2
ORDER BY meeting_heavy_weeks DESC, e.employee_name;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `YEARWEEK(meeting_date, 1)` | Năm và số tuần ghép lại, như `202623`. Số 1 là "tuần bắt đầu từ thứ hai" |
| `GROUP BY employee_id, week_no` | Gom lần một: mỗi người mỗi tuần |
| `HAVING SUM(duration_hours) > 20` | Chỉ giữ tuần nặng họp |
| `GROUP BY e.employee_id, ...` | Gom lần hai: mỗi người một dòng |
| `COUNT(*)` ở câu ngoài | Đếm số **tuần**, vì mỗi dòng của `heavy_weeks` là một tuần |

Đọc thành lời: "Tìm những tuần mà mỗi người họp hơn 20 giờ, rồi đếm số tuần như vậy của từng người."

### Câu lệnh chạy từng bước

**Bước 1. CTE `heavy_weeks`:** 10 cuộc họp gom thành 5 cặp (người, tuần), còn lại 4 tuần nặng họp.

**Bước 2. `JOIN employees`:** lấy tên và phòng ban.

**Bước 3. `GROUP BY` lần hai:** gom về từng người.

**Bước 4. `HAVING COUNT(*) >= 2`:** chỉ còn An.

Giờ họp theo từng tuần:

| người | tuần | giờ họp | nặng họp? |
| ---: | ---: | ---: | :--- |
| 1 | 202623 | 21.0 | Có |
| 1 | 202624 | 21.0 | Có |
| 2 | 202623 | 23.0 | Có |
| 3 | 202623 | 20.0 | Không |
| 3 | 202624 | 22.0 | Có |

### Lỗi hay gặp

**1. Dùng `YEARWEEK(meeting_date)` không có số 1.** Mặc định tuần bắt đầu từ **chủ nhật**, nên ngày 7/6 bị đẩy sang tuần sau. Tuần đầu của An chỉ còn 14 giờ.

**2. Dùng `WEEK()`.** Chỉ có số tuần, không có năm. Tuần 23 của năm nay và năm ngoái bị cộng chung.

**3. Gom một lần rồi đếm.** `COUNT(*)` ở lần gom đầu là số **cuộc họp**, không phải số tuần.
