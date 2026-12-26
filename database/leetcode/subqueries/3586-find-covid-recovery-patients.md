# 3586. Find COVID Recovery Patients

> **Mức độ:** Medium · **Kiến thức:** Hai CTE nối tiếp, `MIN` có điều kiện · **Ôn lại:** [truy vấn con](../../sql/06-subqueries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-covid-recovery-patients/)

## 1. Đề bài

### Bối cảnh

Bảng xét nghiệm ghi nhiều lần thử của mỗi bệnh nhân. Người **khỏi bệnh** là người từng dương tính, rồi sau đó có một lần âm tính.

### Bảng dữ liệu

**`patients`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `patient_id` | `INT` | Mã bệnh nhân, không trùng nhau |
| `patient_name` | `VARCHAR` | Tên |
| `age` | `INT` | Tuổi |

**`covid_tests`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `test_id` | `INT` | Mã xét nghiệm, không trùng nhau |
| `patient_id` | `INT` | Xét nghiệm của ai |
| `test_date` | `DATE` | Ngày |
| `result` | `VARCHAR` | `Positive` (dương tính), `Negative` (âm tính), `Inconclusive` (không rõ) |

### Yêu cầu

Với mỗi người đã khỏi, tính `recovery_time`: số ngày từ lần dương tính **đầu tiên** tới lần âm tính **đầu tiên sau đó**. Xếp `recovery_time` tăng dần, rồi tên tăng dần.

### Ví dụ

**Bảng `patients`:**

| patient_id | patient_name | age |
| ---: | :--- | ---: |
| 1 | An | 28 |
| 2 | Bình | 35 |
| 3 | Chi | 42 |
| 4 | Dũng | 31 |

**Bảng `covid_tests`:**

| test_id | patient_id | test_date | result |
| ---: | ---: | :--- | :--- |
| 1 | 1 | 2023-01-15 | Positive |
| 2 | 1 | 2023-01-25 | Negative |
| 3 | 1 | 2023-02-10 | Negative |
| 4 | 2 | 2023-02-01 | Positive |
| 5 | 2 | 2023-02-05 | Inconclusive |
| 6 | 2 | 2023-02-12 | Negative |
| 7 | 3 | 2023-01-20 | Negative |
| 8 | 3 | 2023-02-10 | Positive |
| 9 | 3 | 2023-02-18 | Negative |
| 10 | 4 | 2023-01-10 | Positive |
| 11 | 4 | 2023-01-18 | Positive |

**Kết quả cần in ra:**

| patient_id | patient_name | age | recovery_time |
| ---: | :--- | ---: | ---: |
| 3 | Chi | 42 | 8 |
| 1 | An | 28 | 10 |
| 2 | Bình | 35 | 11 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS patients, covid_tests;
CREATE TABLE patients (patient_id INT PRIMARY KEY, patient_name VARCHAR(30), age INT);
CREATE TABLE covid_tests (test_id INT PRIMARY KEY, patient_id INT, test_date DATE, result VARCHAR(20));

INSERT INTO patients VALUES (1, 'An', 28), (2, 'Bình', 35), (3, 'Chi', 42), (4, 'Dũng', 31);
INSERT INTO covid_tests VALUES
(1, 1, '2023-01-15', 'Positive'), (2, 1, '2023-01-25', 'Negative'), (3, 1, '2023-02-10', 'Negative'),
(4, 2, '2023-02-01', 'Positive'), (5, 2, '2023-02-05', 'Inconclusive'), (6, 2, '2023-02-12', 'Negative'),
(7, 3, '2023-01-20', 'Negative'), (8, 3, '2023-02-10', 'Positive'), (9, 3, '2023-02-18', 'Negative'),
(10, 4, '2023-01-10', 'Positive'), (11, 4, '2023-01-18', 'Positive');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `7, 3, 2023-01-20, Negative` trong `covid_tests` nghĩa là "ngày 20/1, bệnh nhân 3 (Chi) xét nghiệm âm tính".

Vẽ dòng thời gian của từng người:

| Bệnh nhân | Dòng thời gian | Số ngày khỏi |
| :--- | :--- | :--- |
| An | **+ 15/1**, **- 25/1**, - 10/2 | 10 |
| Bình | **+ 1/2**, ? 5/2, **- 12/2** | 11 |
| Chi | - 20/1, **+ 10/2**, **- 18/2** | 8 |
| Dũng | + 10/1, + 18/1 | Chưa có lần âm nào |

Bẫy nằm ở Chi: lần âm tính đầu tiên của Chi là 20/1, **trước** khi bị bệnh. Lần đó không phải là khỏi bệnh. Phải tìm lần âm tính đầu tiên **sau** ngày dương tính.

Vì lần âm tính phụ thuộc vào ngày dương tính, ta làm hai bước: tìm ngày dương tính đầu tiên trước, rồi dùng ngày đó để tìm ngày âm tính.

## 3. Đáp án

```sql
WITH first_positive AS (
    SELECT patient_id, MIN(test_date) AS positive_date
    FROM covid_tests
    WHERE result = 'Positive'
    GROUP BY patient_id
),
first_negative AS (
    SELECT t.patient_id, MIN(t.test_date) AS negative_date
    FROM covid_tests AS t
    JOIN first_positive AS fp ON fp.patient_id = t.patient_id
    WHERE t.result = 'Negative'
      AND t.test_date > fp.positive_date
    GROUP BY t.patient_id
)
SELECT p.patient_id, p.patient_name, p.age,
       DATEDIFF(fn.negative_date, fp.positive_date) AS recovery_time
FROM first_positive AS fp
JOIN first_negative AS fn ON fn.patient_id = fp.patient_id
JOIN patients AS p ON p.patient_id = fp.patient_id
ORDER BY recovery_time, p.patient_name;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| CTE `first_positive` | Ngày dương tính sớm nhất của mỗi người |
| CTE `first_negative` | Ngày âm tính sớm nhất, **tính từ sau** ngày dương tính |
| `t.test_date > fp.positive_date` | Bỏ những lần âm tính trước khi mắc bệnh |
| `JOIN` ở cuối | Người không có đủ hai mốc thì không ghép được, tự rơi ra |
| `DATEDIFF(sau, trước)` | Số ngày giữa hai mốc |

Đọc thành lời: "Tìm ngày dương tính đầu tiên, rồi ngày âm tính đầu tiên sau đó, và tính số ngày ở giữa."

### Câu lệnh chạy từng bước

**Bước 1. CTE `first_positive`:** 4 người đều có ngày dương tính đầu tiên.

**Bước 2. CTE `first_negative`:** chỉ An, Bình, Chi có lần âm tính sau đó.

**Bước 3. `JOIN`:** Dũng không ghép được với `first_negative` nên biến mất.

**Bước 4. `DATEDIFF`:** tính số ngày.

**Bước 5. `ORDER BY`:** xếp người khỏi nhanh lên trước.

Hai mốc của từng người, trước khi tính số ngày:

| tên | dương tính đầu tiên | âm tính đầu tiên sau đó |
| :--- | :--- | :--- |
| An | 2023-01-15 | 2023-01-25 |
| Bình | 2023-02-01 | 2023-02-12 |
| Chi | 2023-02-10 | 2023-02-18 |
| Dũng | 2023-01-10 | `NULL` |

### Lỗi hay gặp

**1. Lấy `MIN` ngày âm tính mà quên điều kiện "sau đó".** Chi ra ngày 20/1, và `recovery_time` là số **âm**.

**2. Viết ngược `DATEDIFF`.** `DATEDIFF(a, b)` là a trừ b. Ngày muộn hơn phải đứng trước.

**3. Tính từ lần dương tính gần nhất.** Đề nói lần dương tính **đầu tiên**.
