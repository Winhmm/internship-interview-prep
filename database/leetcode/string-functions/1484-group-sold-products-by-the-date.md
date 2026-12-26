# 1484. Group Sold Products By The Date

> **Mức độ:** Easy · **Kiến thức:** `GROUP_CONCAT` · **Ôn lại:** [hàm chuỗi](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/group-sold-products-by-the-date/)

## 1. Đề bài

### Bối cảnh

Bảng `Activities` ghi mỗi món bán ra và ngày bán. Cần một bản tóm tắt mỗi ngày một dòng.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `sell_date` | `DATE` | Ngày bán |
| `product` | `VARCHAR` | Tên món. Bảng **có thể có dòng trùng** |

### Yêu cầu

Với mỗi ngày: số **món khác nhau** đã bán, và danh sách tên các món đó, **xếp theo bảng chữ cái, cách nhau bằng dấu phẩy**. Xếp kết quả theo ngày.

### Ví dụ

**Bảng `Activities`:**

| sell_date | product |
| :--- | :--- |
| 2026-05-30 | Tai nghe |
| 2026-06-01 | Bút chì |
| 2026-06-02 | Khẩu trang |
| 2026-05-30 | Bóng |
| 2026-06-01 | Sách |
| 2026-06-02 | Khẩu trang |
| 2026-05-30 | Áo |

**Kết quả cần in ra:**

| sell_date | num_sold | products |
| :--- | ---: | :--- |
| 2026-05-30 | 3 | Áo,Bóng,Tai nghe |
| 2026-06-01 | 2 | Bút chì,Sách |
| 2026-06-02 | 1 | Khẩu trang |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Activities;
CREATE TABLE Activities (sell_date DATE, product VARCHAR(20));

INSERT INTO Activities VALUES ('2026-05-30', 'Tai nghe'), ('2026-06-01', 'Bút chì'), ('2026-06-02', 'Khẩu trang'), ('2026-05-30', 'Bóng'), ('2026-06-01', 'Sách'), ('2026-06-02', 'Khẩu trang'), ('2026-05-30', 'Áo');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2026-05-30, Bóng` nghĩa là "ngày 30/5 có bán bóng".

Bình thường một nhóm chỉ ra được một giá trị: tổng, số lượng, lớn nhất. Ở đây cần **nối mọi tên** trong nhóm thành một chuỗi. MySQL có sẵn hàm tổng hợp cho việc đó: `GROUP_CONCAT`.

## 3. Đáp án

```sql
SELECT sell_date,
       COUNT(DISTINCT product) AS num_sold,
       GROUP_CONCAT(DISTINCT product ORDER BY product SEPARATOR ',') AS products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY sell_date` | Mỗi ngày một nhóm |
| `COUNT(DISTINCT product)` | Số món khác nhau |
| `GROUP_CONCAT(...)` | Nối các tên trong nhóm thành một chuỗi |
| `DISTINCT product` (bên trong) | Bỏ tên trùng: 2/6 bán khẩu trang hai lần, ghi một lần |
| `ORDER BY product` (bên trong) | Xếp tên theo bảng chữ cái trong chuỗi |
| `SEPARATOR ','` | Ngăn bằng dấu phẩy, **không có** khoảng trắng |

Đọc thành lời: "Với mỗi ngày, đếm số món khác nhau và nối tên các món thành một chuỗi theo bảng chữ cái."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Activities`:** 7 dòng.

**Bước 2. `GROUP BY sell_date`:** 3 ngày.

**Bước 3. `COUNT(DISTINCT ...)` và `GROUP_CONCAT`:** tính trên từng ngày.

**Bước 4. `ORDER BY sell_date`:** xếp các **dòng kết quả** theo ngày. `ORDER BY` bên trong `GROUP_CONCAT` là chuyện khác, nó xếp các tên trong một chuỗi.

PostgreSQL gọi hàm này là `STRING_AGG(product, ',')`.

Chuỗi do `GROUP_CONCAT` tạo ra mặc định dài tối đa 1024 byte, quá thì bị **cắt bớt**. Cần dài hơn thì tăng `group_concat_max_len`.

### Lỗi hay gặp

**1. Quên `DISTINCT` ở một trong hai chỗ.** Số đếm và danh sách không khớp nhau.

**2. `SEPARATOR ', '`** có dấu cách. LeetCode so từng ký tự nên chấm sai.

**3. Danh sách bị cắt cụt.** Mặc định `GROUP_CONCAT` chỉ giữ 1024 byte đầu và **không báo lỗi**, chỉ cảnh báo. Trong dự án thật, tăng `group_concat_max_len`.

