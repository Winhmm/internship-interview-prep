# 1757. Recyclable and Low Fat Products

> **Mức độ:** Easy · **Kiến thức:** `SELECT`, `FROM`, `WHERE`, `AND` · **Ôn lại:** [WHERE, ORDER BY](../../sql/01-fundamentals.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/recyclable-and-low-fat-products/)

## 1. Đề bài

### Bối cảnh

Một cửa hàng lưu danh sách sản phẩm trong bảng `Products`. Với mỗi sản phẩm, cửa hàng ghi lại hai điều: có **ít béo** không, và bao bì có **tái chế được** không.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` (số nguyên) | Mã sản phẩm. Là **khóa chính**, tức là mỗi sản phẩm một mã, không trùng nhau |
| `low_fats` | `ENUM('Y', 'N')` (chỉ nhận `Y` hoặc `N`) | `Y` (Yes) là ít béo, `N` (No) là không |
| `recyclable` | `ENUM('Y', 'N')` | `Y` là tái chế được, `N` là không |

### Yêu cầu

Tìm **mã** của những sản phẩm **vừa ít béo, vừa tái chế được**. In theo thứ tự nào cũng được.

### Ví dụ

**Dữ liệu trong bảng `Products`:**

| product_id | low_fats | recyclable |
| ---: | :--- | :--- |
| 1 | Y | N |
| 2 | Y | Y |
| 3 | N | Y |
| 4 | Y | Y |
| 5 | N | N |

**Kết quả cần in ra:**

| product_id |
| ---: |
| 2 |
| 4 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Products;
CREATE TABLE Products (
    product_id INT PRIMARY KEY,
    low_fats ENUM('Y', 'N'),
    recyclable ENUM('Y', 'N')
);

INSERT INTO Products (product_id, low_fats, recyclable) VALUES
(1, 'Y', 'N'),
(2, 'Y', 'Y'),
(3, 'N', 'Y'),
(4, 'Y', 'Y'),
(5, 'N', 'N');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** mỗi dòng là một sản phẩm. Dòng đầu tiên `1, Y, N` đọc là: "Sản phẩm số 1 ít béo, nhưng không tái chế được."

**Thử làm bằng tay trước.** Tưởng tượng bạn cầm danh sách này và một cây bút. Bạn đi từ trên xuống, với mỗi sản phẩm hỏi hai câu:

1. Có ít béo không? (cột `low_fats` có phải là `Y`?)
2. Có tái chế được không? (cột `recyclable` có phải là `Y`?)

Cả hai câu đều trả lời "có" thì khoanh tròn mã sản phẩm. Câu SQL làm đúng việc đó, chỉ là viết cho máy hiểu.

**Dịch từng phần của đề sang SQL:**

| Đề nói | SQL viết |
| :--- | :--- |
| Tìm **mã** sản phẩm | `SELECT product_id` |
| Trong bảng `Products` | `FROM Products` |
| **Ít béo** | `low_fats = 'Y'` |
| **Tái chế được** | `recyclable = 'Y'` |
| **Vừa ... vừa ...** | `AND` |

## 3. Đáp án

```sql
SELECT product_id
FROM Products
WHERE low_fats = 'Y' AND recyclable = 'Y';
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Từ | Nghĩa | Giống như nói |
| :--- | :--- | :--- |
| `SELECT` | Chọn cột muốn in ra | "Cho tôi xem mã sản phẩm..." |
| `FROM` | Lấy dữ liệu từ bảng nào | "...trong bảng Products..." |
| `WHERE` | Điều kiện để giữ lại một dòng | "...với điều kiện..." |
| `AND` | Và: **cả hai** điều kiện phải đúng | "...ít béo **và** tái chế được" |

Chữ `Y` phải đặt trong dấu nháy đơn `'Y'` vì nó là **chữ**. Không có nháy, SQL tưởng `Y` là tên một cột.

Đọc thành lời: "Lấy mã những sản phẩm vừa ít béo vừa tái chế được."

### Câu lệnh chạy từng bước

Ta viết `SELECT` đầu tiên, nhưng máy lại làm `FROM` trước:

**Bước 1. `FROM Products`:** mở bảng, có 5 dòng.

**Bước 2. `WHERE low_fats = 'Y' AND recyclable = 'Y'`:** xét từng dòng, chỉ giữ dòng thỏa cả hai điều kiện:

| Sản phẩm | Ít béo? | Tái chế được? | Kết luận |
| :---: | :---: | :---: | :--- |
| 1 | Có | Không | Loại |
| 2 | Có | Có | **Giữ** |
| 3 | Không | Có | Loại |
| 4 | Có | Có | **Giữ** |
| 5 | Không | Không | Loại |

Sau bước này còn lại:

| product_id | low_fats | recyclable |
| ---: | :--- | :--- |
| 2 | Y | Y |
| 4 | Y | Y |

**Bước 3. `SELECT product_id`:** từ hai dòng còn lại, chỉ in cột mã sản phẩm. Kết quả là 2 và 4.

> **Dễ nhớ:** `WHERE` chọn **dòng**, `SELECT` chọn **cột**.

### Lỗi hay gặp

**1. Dùng `OR` thay cho `AND`.** `OR` nghĩa là "hoặc", chỉ cần **một** điều kiện đúng là được giữ. Kết quả sẽ thừa sản phẩm 1 và 3:

| product_id |
| ---: |
| 1 |
| 2 |
| 3 |
| 4 |

**2. Viết `SELECT *`.** Dấu `*` nghĩa là "mọi cột". Lọc đúng dòng rồi nhưng in thừa cột, đề chỉ hỏi mã sản phẩm.

**3. Viết hai chữ `WHERE`.** Một câu lệnh chỉ có một `WHERE`. Nhiều điều kiện thì nối bằng `AND` hoặc `OR`.
