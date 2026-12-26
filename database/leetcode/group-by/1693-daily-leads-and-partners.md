# 1693. Daily Leads and Partners

> **Mức độ:** Easy · **Kiến thức:** `COUNT(DISTINCT)`, `GROUP BY` hai cột · **Ôn lại:** [GROUP BY](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/daily-leads-and-partners/)

## 1. Đề bài

### Bối cảnh

Bảng `DailySales` ghi mỗi ngày, mỗi hãng, sản phẩm được bán cho **khách tiềm năng** (lead) nào và **đối tác** (partner) nào.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `date_id` | `DATE` | Ngày |
| `make_name` | `VARCHAR` | Tên hãng, chỉ gồm chữ thường |
| `lead_id` | `INT` | Mã khách tiềm năng |
| `partner_id` | `INT` | Mã đối tác. Bảng không có khóa chính, **có thể có dòng trùng** |

### Yêu cầu

Với mỗi **ngày và mỗi hãng**, đếm số `lead_id` **khác nhau** và số `partner_id` **khác nhau**.

### Ví dụ

**Bảng `DailySales`:**

| date_id | make_name | lead_id | partner_id |
| :--- | :--- | ---: | ---: |
| 2026-12-08 | toyota | 0 | 1 |
| 2026-12-08 | toyota | 1 | 0 |
| 2026-12-08 | toyota | 1 | 2 |
| 2026-12-07 | toyota | 0 | 2 |
| 2026-12-07 | toyota | 0 | 1 |
| 2026-12-08 | honda | 1 | 2 |
| 2026-12-08 | honda | 1 | 2 |

**Kết quả cần in ra:**

| date_id | make_name | unique_leads | unique_partners |
| :--- | :--- | ---: | ---: |
| 2026-12-07 | toyota | 1 | 2 |
| 2026-12-08 | honda | 1 | 1 |
| 2026-12-08 | toyota | 2 | 3 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS DailySales;
CREATE TABLE DailySales (date_id DATE, make_name VARCHAR(20), lead_id INT, partner_id INT);

INSERT INTO DailySales VALUES ('2026-12-08', 'toyota', 0, 1), ('2026-12-08', 'toyota', 1, 0), ('2026-12-08', 'toyota', 1, 2), ('2026-12-07', 'toyota', 0, 2), ('2026-12-07', 'toyota', 0, 1), ('2026-12-08', 'honda', 1, 2), ('2026-12-08', 'honda', 1, 2);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2026-12-08, toyota, 1, 2` nghĩa là "ngày 8/12, hãng toyota có bán cho khách tiềm năng số 1, qua đối tác số 2".

"Mỗi ngày và mỗi hãng" là gom nhóm theo **hai cột**. "Khác nhau" là phải bỏ trùng trước khi đếm.

Nhóm (8/12, toyota) có ba dòng, `lead_id` là 0, 1, 1. Đếm thường ra 3, đếm khác nhau ra 2.

## 3. Đáp án

```sql
SELECT date_id,
       make_name,
       COUNT(DISTINCT lead_id) AS unique_leads,
       COUNT(DISTINCT partner_id) AS unique_partners
FROM DailySales
GROUP BY date_id, make_name;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY date_id, make_name` | Mỗi cặp (ngày, hãng) là một nhóm |
| `COUNT(DISTINCT lead_id)` | Bỏ các mã trùng trong nhóm rồi mới đếm |
| `COUNT(DISTINCT partner_id)` | Tương tự cho đối tác, tính độc lập với cột kia |

Đọc thành lời: "Với mỗi ngày và mỗi hãng, đếm có bao nhiêu khách khác nhau và bao nhiêu đối tác khác nhau."

### Câu lệnh chạy từng bước

**Bước 1. `FROM DailySales`:** 7 dòng.

**Bước 2. `GROUP BY`:** chia thành 3 nhóm.

**Bước 3. `COUNT(DISTINCT ...)`:** hai phép đếm chạy riêng trên từng nhóm.

| ngày | hãng | các lead | lead khác nhau | các partner | partner khác nhau |
| :--- | :--- | :--- | ---: | :--- | ---: |
| 2026-12-07 | toyota | 0,0 | 1 | 1,2 | 2 |
| 2026-12-08 | honda | 1,1 | 1 | 2,2 | 1 |
| 2026-12-08 | toyota | 0,1,1 | 2 | 0,1,2 | 3 |

### Lỗi hay gặp

**1. Quên `DISTINCT`.** Cả hai cột đều ra đúng bằng số dòng của nhóm.

**2. Viết `SELECT DISTINCT ... COUNT(lead_id)`.** `DISTINCT` ở đầu chỉ bỏ các **dòng kết quả** trùng nhau, không ảnh hưởng tới phép đếm bên trong.

**3. Chỉ `GROUP BY date_id`.** Các hãng bị cộng chung với nhau.
