# 1211. Queries Quality and Percentage

> **Mức độ:** Easy · **Kiến thức:** `AVG`, `ROUND`, tỷ lệ phần trăm · **Ôn lại:** [truy vấn báo cáo](../../sql/15-analytical-queries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/queries-quality-and-percentage/)

## 1. Đề bài

### Bối cảnh

Công cụ tìm kiếm ghi lại mỗi lần một kết quả được bấm: nó đứng thứ mấy, và người dùng chấm mấy sao.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `query_name` | `VARCHAR` | Từ khóa tìm |
| `result` | `VARCHAR` | Kết quả được bấm |
| `position` | `INT` | Đứng thứ mấy (từ 1) |
| `rating` | `INT` | Số sao, 1 tới 5. Dưới 3 là **kém** |

### Yêu cầu

Với mỗi từ khóa, tính, làm tròn 2 chữ số:

- `quality`: trung bình của `rating / position`.
- `poor_query_percentage`: phần trăm số dòng có `rating` dưới 3.

### Ví dụ

**Bảng `Queries`:**

| query_name | result | position | rating |
| :--- | :--- | ---: | ---: |
| Chó | Golden | 1 | 5 |
| Chó | Béc giê | 2 | 5 |
| Chó | Lừa | 200 | 1 |
| Mèo | Mèo mướp | 5 | 2 |
| Mèo | Mèo tam thể | 3 | 3 |
| Mèo | Hổ | 7 | 4 |

**Kết quả cần in ra:**

| query_name | quality | poor_query_percentage |
| :--- | ---: | ---: |
| Chó | 2.50 | 33.33 |
| Mèo | 0.66 | 33.33 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Queries;
CREATE TABLE Queries (query_name VARCHAR(30), result VARCHAR(50), position INT, rating INT);

INSERT INTO Queries VALUES ('Chó', 'Golden', 1, 5), ('Chó', 'Béc giê', 2, 5), ('Chó', 'Lừa', 200, 1), ('Mèo', 'Mèo mướp', 5, 2), ('Mèo', 'Mèo tam thể', 3, 3), ('Mèo', 'Hổ', 7, 4);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `Chó, Lừa, 200, 1` nghĩa là "có người tìm từ 'Chó', bấm vào kết quả 'Lừa' đứng thứ 200, và chấm 1 sao".

`quality` là trung bình của **các tỷ số**, không phải tỷ số của hai trung bình. Tính `rating / position` cho từng dòng trước, rồi mới lấy `AVG`.

Phần trăm thì dùng mẹo quen thuộc: trung bình của 1 và 0, nhân 100.

## 3. Đáp án

```sql
SELECT query_name,
       ROUND(AVG(rating / position), 2) AS quality,
       ROUND(100 * AVG(rating < 3), 2) AS poor_query_percentage
FROM Queries
GROUP BY query_name;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `rating / position` | Tỷ số của **một dòng**. Sao cao và đứng đầu thì tỷ số lớn |
| `AVG(rating / position)` | Trung bình các tỷ số của cùng một từ khóa |
| `rating < 3` | Kết quả kém thì ra 1, không kém thì ra 0 |
| `100 * AVG(rating < 3)` | Phần trăm số dòng kém |
| `GROUP BY query_name` | Mỗi từ khóa một nhóm |

Đọc thành lời: "Với mỗi từ khóa, lấy trung bình của tỷ số sao chia vị trí, và phần trăm số lần bị chấm dưới 3 sao."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Queries`:** 6 dòng.

**Bước 2. `GROUP BY query_name`:** 2 nhóm.

**Bước 3. `rating / position` và `rating < 3`:** tính trên từng dòng.

**Bước 4. `AVG` rồi `ROUND`:** tính trên từng nhóm.

| từ khóa | rating | position | rating / position | kém |
| :--- | ---: | ---: | ---: | ---: |
| Chó | 5 | 1 | 5.0000 | 0 |
| Chó | 5 | 2 | 2.5000 | 0 |
| Chó | 1 | 200 | 0.0050 | 1 |
| Mèo | 2 | 5 | 0.4000 | 1 |
| Mèo | 3 | 3 | 1.0000 | 0 |
| Mèo | 4 | 7 | 0.5714 | 0 |

- Chó: (5 + 2,5 + 0,005) / 3 = 2,50. Kém: 1 trên 3 là 33,33%.
- Mèo: (0,4 + 1 + 0,5714) / 3 = 0,66. Kém: 1 trên 3.

### Lỗi hay gặp

**1. `AVG(rating) / AVG(position)`.** Một con số khác hẳn: với Chó là 3,67 / 67,67 = 0,05.

**2. Làm tròn từng bước.** Làm tròn `rating / position` trước rồi mới lấy trung bình thì sai số cộng dồn. Chỉ `ROUND` **một lần ở cuối**.

**3. Quên khả năng `query_name` là `NULL`.** Đề trên LeetCode có thể có dòng như vậy. Nếu bài nộp bị báo sai ở một test có `null`, thêm `WHERE query_name IS NOT NULL`.
