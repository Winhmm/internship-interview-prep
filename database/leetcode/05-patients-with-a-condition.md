# Bài 5: Bệnh nhân mắc tiểu đường loại 1 (Patients With a Condition)

> **Database · LeetCode · Bài 5**

| Đề gốc | Mức độ | Kiến thức | Học trước |
| :--- | :---: | :--- | :--- |
| [LeetCode 1527](https://leetcode.com/problems/patients-with-a-condition/) | Easy | `LIKE`, `%`, `OR` | [Toán tử LIKE](../sql/02-data-manipulation.md#6-toán-tử-like) |

---

## 1. Đề bài

Bảng `Patients` ghi các mã bệnh của mỗi bệnh nhân, nhiều mã thì cách nhau bằng **dấu cách**. Mã của tiểu đường loại 1 luôn **bắt đầu bằng** `DIAB1`. Tìm mã bệnh nhân, tên và các mã bệnh của những người mắc bệnh này.

| Cột | Kiểu | Ý nghĩa |
| :--- | :--- | :--- |
| `patient_id` | `INT` | Mã bệnh nhân, khóa chính |
| `patient_name` | `VARCHAR` | Tên |
| `conditions` | `VARCHAR` | Các mã bệnh, ví dụ `ACNE DIAB100` |

Thứ tự kết quả tùy ý.

## 2. Phân tích

Một mã bắt đầu bằng `DIAB1` có thể đứng ở **hai** vị trí:

| Vị trí | Ví dụ | Mẫu `LIKE` |
| :--- | :--- | :--- |
| Ngay **đầu chuỗi** | `DIAB100 MYOP` | `'DIAB1%'` |
| **Sau một dấu cách** | `ACNE DIAB100` | `'% DIAB1%'` |

Dấu `%` nghĩa là "bất kỳ chuỗi nào, kể cả rỗng". Dấu cách trước `DIAB1` ở mẫu thứ hai chính là chỗ quyết định: nó bảo đảm `DIAB1` là **đầu của một mã**, không phải khúc giữa của mã khác.

![Bốn chuỗi mã bệnh: DIAB100 ở đầu và DIAB100 sau dấu cách được nhận, SADIAB100 và DIAB201 bị loại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/leetcode/05-word-start.png)

## 3. Lời giải

```sql
SELECT patient_id, patient_name, conditions
FROM Patients
WHERE conditions LIKE 'DIAB1%'
   OR conditions LIKE '% DIAB1%';
```

## 4. Chạy thử

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Patients;
CREATE TABLE Patients (
    patient_id INT PRIMARY KEY,
    patient_name VARCHAR(30),
    conditions VARCHAR(100)
);

INSERT INTO Patients (patient_id, patient_name, conditions) VALUES
(1, 'An', 'YFEV COUGH'),
(2, 'Bình', ''),
(3, 'Chi', 'DIAB100 MYOP'),
(4, 'Dũng', 'ACNE DIAB100'),
(5, 'Em', 'DIAB201'),
(6, 'Giang', 'SADIAB100');
```

```sql
SELECT patient_id, patient_name, conditions
FROM Patients
WHERE conditions LIKE 'DIAB1%'
   OR conditions LIKE '% DIAB1%';
```

**Kết quả:**

```text
+------------+--------------+--------------+
| patient_id | patient_name | conditions   |
+------------+--------------+--------------+
|          3 | Chi          | DIAB100 MYOP |
|          4 | Dũng         | ACNE DIAB100 |
+------------+--------------+--------------+
2 rows in set
```

Em có `DIAB201`, là loại 2. Giang có `SADIAB100`, chứa chữ `DIAB1` nhưng đó là một mã khác.

## 5. Lỗi hay gặp

**Gộp thành `'%DIAB1%'` cho gọn.** Giang bị nhận nhầm:

```sql
SELECT patient_id, patient_name, conditions
FROM Patients
WHERE conditions LIKE '%DIAB1%';
```

**Kết quả:**

```text
+------------+--------------+--------------+
| patient_id | patient_name | conditions   |
+------------+--------------+--------------+
|          3 | Chi          | DIAB100 MYOP |
|          4 | Dũng         | ACNE DIAB100 |
|          6 | Giang        | SADIAB100    |
+------------+--------------+--------------+
3 rows in set
```

**Chỉ viết `'DIAB1%'`.** Bỏ sót Dũng, người có mã đứng thứ hai.

## 6. Cách viết khác

**Cách 1:** thêm một dấu cách vào đầu, khi đó mã nào cũng đứng sau dấu cách, chỉ còn một mẫu:

```sql
SELECT patient_id, patient_name, conditions
FROM Patients
WHERE CONCAT(' ', conditions) LIKE '% DIAB1%';
```

**Kết quả:**

```text
+------------+--------------+--------------+
| patient_id | patient_name | conditions   |
+------------+--------------+--------------+
|          3 | Chi          | DIAB100 MYOP |
|          4 | Dũng         | ACNE DIAB100 |
+------------+--------------+--------------+
2 rows in set
```

**Cách 2:** `REGEXP`, đọc là "đầu chuỗi **hoặc** dấu cách, rồi tới DIAB1":

```sql
SELECT patient_id, patient_name, conditions
FROM Patients
WHERE conditions REGEXP '(^| )DIAB1';
```

**Kết quả:**

```text
+------------+--------------+--------------+
| patient_id | patient_name | conditions   |
+------------+--------------+--------------+
|          3 | Chi          | DIAB100 MYOP |
|          4 | Dũng         | ACNE DIAB100 |
+------------+--------------+--------------+
2 rows in set
```

## 7. Tự hỏi thêm

<details>
<summary><b>Thiết kế bảng này có gì chưa ổn?</b></summary>

Một ô chứa nhiều mã bệnh, nên phải dò chữ bằng `LIKE`, dễ nhầm và chậm. Nên tách ra bảng `patient_conditions (patient_id, condition_code)`, mỗi mã một dòng. Khi đó chỉ cần `WHERE condition_code LIKE 'DIAB1%'`.

</details>

<details>
<summary><b>Mẫu nào trong hai mẫu ở lời giải có thể dùng index để tìm?</b></summary>

`'DIAB1%'`, vì biết chữ đầu tiên. `'% DIAB1%'` bắt đầu bằng `%` nên phải xem từng dòng ([bài Index, mục 10.3](../sql/07-indexes.md#103-like-và-ký-tự-đại-diện)). Hai mẫu nối bằng `OR` thì cả câu vẫn phải quét hết bảng.

</details>

---

| [« Bài 4: Bài đăng quá dài](./04-invalid-tweets.md) | [Về đầu trang](#bài-5-bệnh-nhân-mắc-tiểu-đường-loại-1-patients-with-a-condition) |   |
| :--- | :---: | ---: |
