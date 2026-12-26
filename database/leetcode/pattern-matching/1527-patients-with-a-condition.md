# 1527. Patients With a Condition

> **Mức độ:** Easy · **Kiến thức:** `LIKE`, `%`, `OR` · **Ôn lại:** [LIKE](../../sql/02-data-manipulation.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/patients-with-a-condition/)

## 1. Đề bài

### Bối cảnh

Một bệnh viện ghi các bệnh của mỗi bệnh nhân bằng **mã bệnh**. Người mắc nhiều bệnh thì các mã được viết liền trong cùng một ô, cách nhau bằng dấu cách.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `patient_id` | `INT` (số nguyên) | Mã bệnh nhân. Là **khóa chính**, không trùng nhau |
| `patient_name` | `VARCHAR` (chữ) | Tên bệnh nhân |
| `conditions` | `VARCHAR` | Không có, có một, hoặc có nhiều mã bệnh, cách nhau bằng dấu cách |

### Yêu cầu

Mã của bệnh **tiểu đường loại 1** luôn **bắt đầu bằng** `DIAB1`, ví dụ `DIAB100`.

Tìm **mã, tên và các mã bệnh** của những bệnh nhân mắc tiểu đường loại 1. In theo thứ tự nào cũng được.

### Ví dụ

**Dữ liệu trong bảng `Patients`:**

| patient_id | patient_name | conditions |
| ---: | :--- | :--- |
| 1 | An | YFEV COUGH |
| 2 | Bình |  |
| 3 | Chi | DIAB100 MYOP |
| 4 | Dũng | ACNE DIAB100 |
| 5 | Em | DIAB201 |
| 6 | Giang | SADIAB100 |

**Kết quả cần in ra:**

| patient_id | patient_name | conditions |
| ---: | :--- | :--- |
| 3 | Chi | DIAB100 MYOP |
| 4 | Dũng | ACNE DIAB100 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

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

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:**

- Dòng `4, Dũng, ACNE DIAB100`: "Dũng mắc **hai** bệnh, mã `ACNE` và mã `DIAB100`."
- Dòng `2, Bình,` (ô cuối trống): "Bình không mắc bệnh nào."

**Đề yêu cầu một mã bắt đầu bằng `DIAB1`.** Trong ô `conditions`, mã đó có thể nằm ở hai chỗ:

| Vị trí của mã | Ví dụ | Dấu hiệu nhận ra |
| :--- | :--- | :--- |
| Là mã **đầu tiên** | `DIAB100 MYOP` | Cả ô bắt đầu bằng `DIAB1` |
| Là mã **thứ hai trở đi** | `ACNE DIAB100` | Ngay trước `DIAB1` có một **dấu cách** |

**Hai trường hợp dễ nhầm:**

- Em có `DIAB201`: bắt đầu bằng `DIAB2`, là bệnh khác.
- Giang có `SADIAB100`: có chữ `DIAB1` bên trong, nhưng mã này bắt đầu bằng `SADIAB`, cũng là bệnh khác.

## 3. Đáp án

```sql
SELECT patient_id, patient_name, conditions
FROM Patients
WHERE conditions LIKE 'DIAB1%'
   OR conditions LIKE '% DIAB1%';
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Từ | Nghĩa |
| :--- | :--- |
| `SELECT ...` | In ba cột mã, tên, các mã bệnh |
| `FROM Patients` | Lấy dữ liệu từ bảng `Patients` |
| `WHERE` | Điều kiện để giữ lại một dòng |
| `LIKE` | "Có dạng giống như": so chữ với một **mẫu** |
| `%` | Trong mẫu, nghĩa là "bất kỳ chữ gì, dài bao nhiêu cũng được, kể cả không có gì" |
| `OR` | Hoặc: chỉ cần **một** điều kiện đúng là giữ |

**Vì sao không dùng dấu `=`?** `conditions = 'DIAB1'` đòi cả ô phải **đúng y** là `DIAB1`. Ta chỉ biết phần đầu của mã, nên phải dùng `LIKE`.

**Đọc hai mẫu:**

- `'DIAB1%'`: bắt đầu bằng `DIAB1`, phía sau là gì cũng được.
- `'% DIAB1%'`: phía trước là gì cũng được, rồi tới một **dấu cách**, rồi `DIAB1`, phía sau là gì cũng được.

Dấu cách trong mẫu thứ hai rất nhỏ nhưng rất quan trọng. Nó bảo đảm `DIAB1` là chỗ **bắt đầu một mã mới**.

Đọc thành lời: "Lấy những bệnh nhân có mã bệnh bắt đầu bằng DIAB1, dù nó đứng đầu ô hay đứng sau một dấu cách."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Patients`:** mở bảng, có 6 dòng.

**Bước 2. `WHERE`:** so từng ô với hai mẫu:

| Bệnh nhân | `conditions` | Mẫu 1: `'DIAB1%'` | Mẫu 2: `'% DIAB1%'` | Kết luận |
| :--- | :--- | :---: | :---: | :--- |
| An | `YFEV COUGH` | Không | Không | Loại |
| Bình | (trống) | Không | Không | Loại |
| Chi | `DIAB100 MYOP` | **Khớp** | Không | **Giữ** |
| Dũng | `ACNE DIAB100` | Không | **Khớp** | **Giữ** |
| Em | `DIAB201` | Không | Không | Loại |
| Giang | `SADIAB100` | Không | Không | Loại |

**Bước 3. `SELECT`:** in ba cột của Chi và Dũng.

### Lỗi hay gặp

**1. Gộp thành một mẫu `'%DIAB1%'` cho gọn.** Mẫu này nghĩa là "có chữ `DIAB1` ở **bất kỳ đâu**", nên Giang bị lấy nhầm:

| patient_id | patient_name | conditions |
| ---: | :--- | :--- |
| 3 | Chi | DIAB100 MYOP |
| 4 | Dũng | ACNE DIAB100 |
| 6 | Giang | SADIAB100 |

**2. Chỉ viết mẫu thứ nhất.** Bỏ sót Dũng, vì mã của Dũng đứng thứ hai:

| patient_id | patient_name | conditions |
| ---: | :--- | :--- |
| 3 | Chi | DIAB100 MYOP |

**3. Viết `conditions LIKE 'DIAB1%' OR '% DIAB1%'`.** Phải ghi lại `conditions LIKE` ở **cả hai** vế. SQL không tự hiểu vế sau đang nói về cột nào. MySQL cũng **không báo lỗi**, chỉ âm thầm bỏ qua mẫu thứ hai, nên kết quả thiếu Dũng.
