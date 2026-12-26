# 175. Combine Two Tables

> **Mức độ:** Easy · **Kiến thức:** `LEFT JOIN` · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/combine-two-tables/)

## 1. Đề bài

### Bối cảnh

Thông tin một người nằm ở hai bảng: tên ở `Person`, địa chỉ ở `Address`. Không phải ai cũng đã khai địa chỉ.

### Bảng dữ liệu

**`Person`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `personId` | `INT` | Mã người, **khóa chính** |
| `lastName` | `VARCHAR` | Họ |
| `firstName` | `VARCHAR` | Tên |

**`Address`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `addressId` | `INT` | Mã địa chỉ, **khóa chính** |
| `personId` | `INT` | Địa chỉ này của ai |
| `city` | `VARCHAR` | Thành phố |
| `state` | `VARCHAR` | Bang, tỉnh |

### Yêu cầu

In ra **tên, họ, thành phố, bang** của **mọi** người. Ai chưa có địa chỉ thì hai cột sau là `NULL`. Thứ tự tùy ý.

### Ví dụ

**Bảng `Person`:**

| personId | lastName | firstName |
| ---: | :--- | :--- |
| 1 | Nguyễn | An |
| 2 | Trần | Bình |
| 3 | Lê | Chi |

**Bảng `Address`:**

| addressId | personId | city | state |
| ---: | ---: | :--- | :--- |
| 10 | 2 | Huế | Thừa Thiên Huế |
| 11 | 9 | Đà Lạt | Lâm Đồng |

**Kết quả cần in ra:**

| firstName | lastName | city | state |
| :--- | :--- | :--- | :--- |
| An | Nguyễn | `NULL` | `NULL` |
| Bình | Trần | Huế | Thừa Thiên Huế |
| Chi | Lê | `NULL` | `NULL` |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Person, Address;
CREATE TABLE Person (personId INT PRIMARY KEY, lastName VARCHAR(30), firstName VARCHAR(30));
CREATE TABLE Address (addressId INT PRIMARY KEY, personId INT, city VARCHAR(30), state VARCHAR(30));

INSERT INTO Person VALUES (1, 'Nguyễn', 'An'), (2, 'Trần', 'Bình'), (3, 'Lê', 'Chi');
INSERT INTO Address VALUES (10, 2, 'Huế', 'Thừa Thiên Huế'), (11, 9, 'Đà Lạt', 'Lâm Đồng');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `10, 2, Huế, Thừa Thiên Huế` trong `Address` nghĩa là "địa chỉ số 10 là của người mã 2 (Bình), ở Huế".

Hai chữ quan trọng nhất là **"mọi người"**. An và Chi chưa có địa chỉ, nhưng vẫn phải có mặt trong kết quả.

| Kiểu nối | Ai có mặt? |
| :--- | :--- |
| `JOIN` | Chỉ người **có** địa chỉ: mỗi Bình |
| `LEFT JOIN` | Mọi người ở bảng bên trái, thiếu thì điền `NULL` |

Địa chỉ số 11 của người mã 9, mà bảng `Person` không có người này. Đề chỉ hỏi về người trong `Person`, nên bỏ qua.

## 3. Đáp án

```sql
SELECT p.firstName, p.lastName, a.city, a.state
FROM Person AS p
LEFT JOIN Address AS a ON a.personId = p.personId;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `FROM Person AS p` | Bảng muốn **giữ đủ** thì đặt bên trái. `AS p` là đặt tên gọi tắt |
| `LEFT JOIN Address AS a` | Ghép thêm địa chỉ nếu có, không có thì điền `NULL` |
| `ON a.personId = p.personId` | Hai dòng ghép được với nhau khi cùng một mã người |
| `p.firstName, p.lastName` | Tên và họ lấy từ `Person` |
| `a.city, a.state` | Thành phố và bang lấy từ `Address` |

Đọc thành lời: "Lấy mọi người, ghép thêm địa chỉ của họ nếu có, rồi in tên, họ, thành phố, bang."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Person`:** đọc 3 người.

**Bước 2. `LEFT JOIN Address`:** với từng người, tìm địa chỉ có cùng mã.

**Bước 3. `SELECT`:** chọn 4 cột cần in.

Bước ghép diễn ra như sau:

| Người | Tìm trong `Address` | `city`, `state` |
| :--- | :--- | :--- |
| An (1) | Không có dòng nào | `NULL`, `NULL` |
| Bình (2) | Địa chỉ 10 | Huế, Thừa Thiên Huế |
| Chi (3) | Không có dòng nào | `NULL`, `NULL` |

### Lỗi hay gặp

**1. Dùng `JOIN` thường.** Mất An và Chi. Thấy đề có chữ "mọi", "kể cả khi không có" thì nghĩ tới `LEFT JOIN` ngay.

**2. Đảo ngược hai bảng.** `Address LEFT JOIN Person` giữ đủ **địa chỉ**, không phải đủ người.

**3. Lọc thêm ở `WHERE`.** Thêm `WHERE a.city = 'Huế'` thì các dòng `NULL` bị loại, `LEFT JOIN` coi như thành `JOIN`. Muốn lọc bảng bên phải mà vẫn giữ đủ người thì đặt điều kiện trong `ON`.
