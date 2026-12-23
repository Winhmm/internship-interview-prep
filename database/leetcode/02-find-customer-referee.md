# Bài 2: Khách không do người số 2 giới thiệu (Find Customer Referee)

> **Database · LeetCode · Bài 2**

| Đề gốc | Mức độ | Kiến thức | Học trước |
| :--- | :---: | :--- | :--- |
| [LeetCode 584](https://leetcode.com/problems/find-customer-referee/) | Easy | `NULL`, `IS NULL`, `OR` | [Giá trị NULL](../sql/02-data-manipulation.md#4-giá-trị-null) |

---

## 1. Đề bài

Bảng `Customer` ghi khách hàng và người đã giới thiệu họ. Tìm **tên** những khách **không** được khách có mã 2 giới thiệu. Khách không do ai giới thiệu cũng tính.

| Cột | Kiểu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã khách, khóa chính |
| `name` | `VARCHAR` | Tên khách |
| `referee_id` | `INT` | Mã người giới thiệu, `NULL` nếu không có ai |

Thứ tự kết quả tùy ý.

## 2. Phân tích

Điểm mấu chốt nằm ở `NULL`. Có ba loại khách:

| Khách | `referee_id` | Đề có muốn lấy? |
| :--- | :---: | :---: |
| Do người số 2 giới thiệu | 2 | Không |
| Do người khác giới thiệu | 1, 3, ... | Có |
| Không do ai giới thiệu | `NULL` | **Có** |

`NULL` nghĩa là **không biết**. Hỏi "không biết có khác 2 không?" thì SQL trả lời là `UNKNOWN` (cũng không biết), không phải "có". Mà `WHERE` chỉ giữ dòng trả lời là **đúng**. Vì vậy nhóm thứ ba phải được hỏi riêng bằng `IS NULL`.

![Ba giá trị referee_id đi qua điều kiện khác 2: số 1 được giữ, số 2 bị loại, NULL cho ra UNKNOWN nên cũng bị loại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/leetcode/02-null-filter.png)

## 3. Lời giải

```sql
SELECT name
FROM Customer
WHERE referee_id != 2 OR referee_id IS NULL;
```

## 4. Chạy thử

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Customer;
CREATE TABLE Customer (
    id INT PRIMARY KEY,
    name VARCHAR(25),
    referee_id INT
);

INSERT INTO Customer (id, name, referee_id) VALUES
(1, 'An', NULL),
(2, 'Bình', NULL),
(3, 'Chi', 2),
(4, 'Dũng', 1),
(5, 'Em', 2);
```

```sql
SELECT name
FROM Customer
WHERE referee_id != 2 OR referee_id IS NULL;
```

**Kết quả:**

```text
+------+
| name |
+------+
| An   |
| Bình |
| Dũng |
+------+
3 rows in set
```

Muốn thấy từng điều kiện trả lời gì, đưa chúng lên `SELECT` (1 là đúng, 0 là sai, `NULL` là không biết):

```sql
SELECT name, referee_id,
       referee_id != 2 AS not_two,
       referee_id IS NULL AS no_referee,
       referee_id != 2 OR referee_id IS NULL AS keep_row
FROM Customer;
```

**Kết quả:**

```text
+------+------------+---------+------------+----------+
| name | referee_id | not_two | no_referee | keep_row |
+------+------------+---------+------------+----------+
| An   | NULL       | NULL    |          1 |        1 |
| Bình | NULL       | NULL    |          1 |        1 |
| Chi  |          2 |       0 |          0 |        0 |
| Dũng |          1 |       1 |          0 |        1 |
| Em   |          2 |       0 |          0 |        0 |
+------+------------+---------+------------+----------+
5 rows in set
```

## 5. Lỗi hay gặp

**Quên `IS NULL`.** Đây là cái bẫy mà bài này đặt ra:

```sql
SELECT name
FROM Customer
WHERE referee_id != 2;
```

**Kết quả:**

```text
+------+
| name |
+------+
| Dũng |
+------+
1 row in set
```

An và Bình biến mất, MySQL không báo lỗi gì.

**Viết `referee_id = NULL`.** So sánh `=` với `NULL` luôn ra `UNKNOWN`, nên không lấy được dòng nào. Phải viết `IS NULL`.

## 6. Cách viết khác

```sql
SELECT name
FROM Customer
WHERE IFNULL(referee_id, 0) != 2;
```

**Kết quả:**

```text
+------+
| name |
+------+
| An   |
| Bình |
| Dũng |
+------+
3 rows in set
```

`IFNULL` thay `NULL` bằng 0 rồi mới so. Ngắn hơn, nhưng cột bị bọc trong hàm nên MySQL không dùng được index trên `referee_id` để tìm ([bài Index](../sql/07-indexes.md)). Lời giải ở mục 3 nói rõ ý hơn, nên dùng khi phỏng vấn.

## 7. Tự hỏi thêm

<details>
<summary><b>Vì sao không cần cặp ngoặc quanh hai điều kiện?</b></summary>

Vì chỉ có một `OR`. Nếu thêm một điều kiện nữa bằng `AND`, ví dụ `id > 1`, thì **bắt buộc** có ngoặc: `WHERE (referee_id != 2 OR referee_id IS NULL) AND id > 1`, vì `AND` được tính trước `OR`.

</details>

<details>
<summary><b><code>WHERE NOT (referee_id = 2)</code> có lấy được khách có NULL không?</b></summary>

Không. `NULL = 2` là `UNKNOWN`, và `NOT UNKNOWN` vẫn là `UNKNOWN`.

</details>

---

| [« Bài 1: Sản phẩm ít béo và tái chế được](./01-recyclable-and-low-fat-products.md) | [Về đầu trang](#bài-2-khách-không-do-người-số-2-giới-thiệu-find-customer-referee) | [Bài 3: Những quốc gia lớn »](./03-big-countries.md) |
| :--- | :---: | ---: |
