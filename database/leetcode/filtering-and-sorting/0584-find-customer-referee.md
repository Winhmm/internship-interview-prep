# 584. Find Customer Referee

> **Mức độ:** Easy · **Kiến thức:** `NULL`, `IS NULL`, `OR` · **Ôn lại:** [WHERE, ORDER BY](../../sql/01-fundamentals.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-customer-referee/)

## 1. Đề bài

### Bối cảnh

Một cửa hàng cho khách cũ giới thiệu khách mới. Bảng `Customer` ghi lại mỗi khách hàng và **ai đã giới thiệu** họ tới. Có người tự tìm tới, không do ai giới thiệu.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` (số nguyên) | Mã khách hàng. Là **khóa chính**, không trùng nhau |
| `name` | `VARCHAR` (chữ) | Tên khách hàng |
| `referee_id` | `INT` | Mã của người đã giới thiệu khách này. Để `NULL` nếu không có ai |

### Yêu cầu

Tìm **tên** của những khách hàng thuộc một trong hai nhóm:

- Được giới thiệu bởi một khách có mã **khác 2**.
- **Không** được ai giới thiệu.

In theo thứ tự nào cũng được.

### Ví dụ

**Dữ liệu trong bảng `Customer`:**

| id | name | referee_id |
| ---: | :--- | ---: |
| 1 | An | `NULL` |
| 2 | Bình | `NULL` |
| 3 | Chi | 2 |
| 4 | Dũng | 1 |
| 5 | Em | 2 |

**Kết quả cần in ra:**

| name |
| :--- |
| An |
| Bình |
| Dũng |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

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

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:**

- Dòng `3, Chi, 2`: "Chi do khách số **2** (Bình) giới thiệu."
- Dòng `4, Dũng, 1`: "Dũng do khách số **1** (An) giới thiệu."
- Dòng `1, An, NULL`: "An **không do ai** giới thiệu."

**`NULL` là gì?** `NULL` nghĩa là ô đó **trống, không có thông tin**. Nó không phải số 0, cũng không phải chữ rỗng. Giống một tờ phiếu mà dòng "người giới thiệu" bị bỏ trống.

**Chia khách thành ba loại**, rồi hỏi đề có muốn lấy không:

| Loại khách | `referee_id` | Đề muốn lấy? | Trong ví dụ |
| :--- | :---: | :---: | :--- |
| Do khách số 2 giới thiệu | `2` | Không | Chi, Em |
| Do khách khác giới thiệu | `1`, `3`... | Có | Dũng |
| Không do ai giới thiệu | `NULL` | Có | An, Bình |

Đề muốn lấy loại thứ hai **hoặc** loại thứ ba, nên cần hai điều kiện nối bằng `OR`.

## 3. Đáp án

```sql
SELECT name
FROM Customer
WHERE referee_id != 2 OR referee_id IS NULL;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Từ | Nghĩa |
| :--- | :--- |
| `SELECT name` | Chỉ in cột tên |
| `FROM Customer` | Lấy dữ liệu từ bảng `Customer` |
| `WHERE` | Điều kiện để giữ lại một dòng |
| `!=` | Khác. Viết `<>` cũng được |
| `IS NULL` | Ô này đang trống |
| `OR` | Hoặc: chỉ cần **một** điều kiện đúng là giữ |

Đọc thành lời: "Lấy tên những khách không phải do khách số 2 giới thiệu, kể cả người không ai giới thiệu."

### Điểm mấu chốt: so sánh với NULL

Nhìn qua, ta nghĩ `referee_id != 2` là đủ: An có người giới thiệu là "trống", mà trống thì khác 2. Nhưng SQL không nghĩ vậy.

Hãy tưởng tượng một chiếc hộp đóng kín. Có người hỏi: "Số trong hộp có khác 2 không?" Câu trả lời đúng nhất là **"không biết"**, vì ta chưa thấy bên trong. `NULL` là chiếc hộp đó.

Vậy một điều kiện trong SQL có **ba** câu trả lời: đúng, sai, và **không biết** (`UNKNOWN`). `WHERE` chỉ giữ dòng nào trả lời **đúng**. "Không biết" cũng bị loại như "sai".

Vì thế phải hỏi riêng một câu dành cho ô trống: `referee_id IS NULL`.

### Câu lệnh chạy từng bước

**Bước 1. `FROM Customer`:** mở bảng, có 5 dòng.

**Bước 2. `WHERE`:** xét từng dòng. Chỉ cần một trong hai cột ở giữa là "Đúng" thì giữ:

| Khách | `referee_id` | `referee_id != 2` | `referee_id IS NULL` | Kết luận |
| :--- | :---: | :---: | :---: | :--- |
| An | `NULL` | Không biết | Đúng | **Giữ** |
| Bình | `NULL` | Không biết | Đúng | **Giữ** |
| Chi | 2 | Sai | Sai | Loại |
| Dũng | 1 | Đúng | Sai | **Giữ** |
| Em | 2 | Sai | Sai | Loại |

**Bước 3. `SELECT name`:** in tên của ba khách còn lại: An, Bình, Dũng.

### Lỗi hay gặp

**1. Quên `OR referee_id IS NULL`.** Đây là cái bẫy của đề. Kết quả chỉ còn một người, và SQL **không báo lỗi gì**:

| name |
| :--- |
| Dũng |

**2. Viết `referee_id = NULL`.** Dùng dấu `=` với `NULL` thì câu trả lời luôn là "không biết", kể cả khi ô đó đang trống. Phải viết `IS NULL`.

**3. Viết `referee_id = 'NULL'`.** Đặt trong nháy thì nó thành chữ "NULL", không còn là ô trống.
