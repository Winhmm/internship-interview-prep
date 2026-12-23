# Bài 3: Những quốc gia lớn (Big Countries)

> **Database · LeetCode · Bài 3**

| Đề gốc | Mức độ | Kiến thức | Học trước |
| :--- | :---: | :--- | :--- |
| [LeetCode 595](https://leetcode.com/problems/big-countries/) | Easy | `WHERE`, `OR`, `>=` | [Toán tử logic AND, OR, NOT](../sql/01-fundamentals.md#42-toán-tử-logic-and-or-not) |

---

## 1. Đề bài

Bảng `World` ghi thông tin các nước. Một nước gọi là **lớn** nếu thỏa **ít nhất một** trong hai điều:

- diện tích từ 3.000.000 km² trở lên
- dân số từ 25.000.000 người trở lên

In ra tên, dân số và diện tích của các nước lớn.

| Cột | Kiểu | Ý nghĩa |
| :--- | :--- | :--- |
| `name` | `VARCHAR` | Tên nước, khóa chính |
| `continent` | `VARCHAR` | Châu lục |
| `area` | `INT` | Diện tích (km²) |
| `population` | `INT` | Dân số |
| `gdp` | `BIGINT` | Tổng sản phẩm quốc nội |

Thứ tự kết quả tùy ý.

## 2. Phân tích

| Đề nói | SQL |
| :--- | :--- |
| Tên, dân số, diện tích | `SELECT name, population, area` |
| **Ít nhất một** trong hai | `OR` |
| **Từ** 3.000.000 **trở lên** | `area >= 3000000` |
| **Từ** 25.000.000 **trở lên** | `population >= 25000000` |

"Từ ... trở lên" gồm cả chính con số đó, nên là `>=`, không phải `>`. Trong SQL viết số liền nhau, không có dấu chấm ngăn cách.

## 3. Lời giải

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000 OR population >= 25000000;
```

## 4. Chạy thử

Dữ liệu mẫu cố ý có những nước nằm **sát ranh giới**. Tên nước là tên đặt ra:

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS World;
CREATE TABLE World (
    name VARCHAR(50) PRIMARY KEY,
    continent VARCHAR(50),
    area INT,
    population INT,
    gdp BIGINT
);

INSERT INTO World (name, continent, area, population, gdp) VALUES
('Alpha', 'Asia', 650000, 25500100, 20000000000),
('Beta', 'Europe', 28000, 2800000, 13000000000),
('Delta', 'Asia', 9000000, 90000000, 500000000000),
('Gamma', 'Africa', 3000000, 24999999, 190000000000),
('Omega', 'Europe', 2999999, 24999999, 40000000000);
```

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000 OR population >= 25000000;
```

**Kết quả:**

```text
+-------+------------+---------+
| name  | population | area    |
+-------+------------+---------+
| Alpha |   25500100 |  650000 |
| Delta |   90000000 | 9000000 |
| Gamma |   24999999 | 3000000 |
+-------+------------+---------+
3 rows in set
```

- Alpha: diện tích nhỏ nhưng đủ dân số.
- Delta: thỏa cả hai, vẫn chỉ in **một** dòng.
- Gamma: diện tích đúng bằng 3.000.000.
- Omega: thiếu đúng 1 km² và 1 người, nên bị loại.

## 5. Lỗi hay gặp

**Viết `>` thay cho `>=`.** Gamma biến mất:

```sql
SELECT name, population, area
FROM World
WHERE area > 3000000 OR population > 25000000;
```

**Kết quả:**

```text
+-------+------------+---------+
| name  | population | area    |
+-------+------------+---------+
| Alpha |   25500100 |  650000 |
| Delta |   90000000 | 9000000 |
+-------+------------+---------+
2 rows in set
```

**Viết sai thứ tự cột.** Đề yêu cầu tên, **dân số**, diện tích. Nên giữ đúng thứ tự đề ghi.

## 6. Cách viết khác

```sql
SELECT name, population, area FROM World WHERE area >= 3000000
UNION
SELECT name, population, area FROM World WHERE population >= 25000000;
```

**Kết quả:**

```text
+-------+------------+---------+
| name  | population | area    |
+-------+------------+---------+
| Delta |   90000000 | 9000000 |
| Gamma |   24999999 | 3000000 |
| Alpha |   25500100 |  650000 |
+-------+------------+---------+
3 rows in set
```

`UNION` gộp hai kết quả và bỏ dòng trùng. Dùng `UNION ALL` thì Delta in **hai lần**, là sai.

Khi nào đáng viết thế này? Khi bảng rất lớn và mỗi cột có index riêng, mỗi nửa dùng được index của mình. MySQL cũng có thể tự làm điều đó với `OR` (gọi là *index merge*), nên hãy xem `EXPLAIN` trước khi đổi. Với bài này, `OR` là đủ.

## 7. Tự hỏi thêm

<details>
<summary><b>Nếu đề đổi thành "thỏa cả hai điều kiện" thì kết quả còn nước nào?</b></summary>

Đổi `OR` thành `AND`, chỉ còn Delta.

</details>

<details>
<summary><b>Tìm nước lớn ở châu Á thì viết thế nào?</b></summary>

`WHERE continent = 'Asia' AND (area >= 3000000 OR population >= 25000000)`. Thiếu cặp ngoặc thì mọi nước đông dân ở châu lục khác cũng lọt vào.

</details>

---

| [« Bài 2: Khách không do người số 2 giới thiệu](./02-find-customer-referee.md) | [Về đầu trang](#bài-3-những-quốc-gia-lớn-big-countries) | [Bài 4: Bài đăng quá dài »](./04-invalid-tweets.md) |
| :--- | :---: | ---: |
