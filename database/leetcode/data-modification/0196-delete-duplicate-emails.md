# 196. Delete Duplicate Emails

> **Mức độ:** Easy · **Kiến thức:** `DELETE` với `JOIN` · **Ôn lại:** [UPDATE, DELETE](../../sql/02-data-manipulation.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/delete-duplicate-emails/)

## 1. Đề bài

### Bối cảnh

Tiếp theo [bài 182](../having/0182-duplicate-emails.md): đã biết email nào bị trùng, giờ phải **xóa** bớt.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã dòng, **khóa chính** |
| `email` | `VARCHAR` | Email |

### Yêu cầu

Với mỗi email bị trùng, **chỉ giữ dòng có `id` nhỏ nhất**, xóa các dòng còn lại. Phải dùng câu `DELETE`, không phải `SELECT`.

### Ví dụ

**Bảng `Person`:**

| id | email |
| ---: | :--- |
| 1 | an@mail.com |
| 2 | binh@mail.com |
| 3 | an@mail.com |
| 4 | an@mail.com |

**Bảng `Person` sau khi chạy:**

| id | email |
| ---: | :--- |
| 1 | an@mail.com |
| 2 | binh@mail.com |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Person;
CREATE TABLE Person (id INT PRIMARY KEY, email VARCHAR(50));

INSERT INTO Person VALUES (1, 'an@mail.com'), (2, 'binh@mail.com'), (3, 'an@mail.com'), (4, 'an@mail.com');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `4, an@mail.com` nghĩa là "dòng có mã 4 ghi email an@mail.com". Email này đã có ở dòng 1 và 3.

Một dòng **bị xóa** khi nào? Khi có một dòng khác **cùng email** mà **`id` nhỏ hơn**. Nói được câu đó là viết được `DELETE`.

Dòng 1 không có ai cùng email mà nhỏ hơn, nên an toàn.

## 3. Đáp án

```sql
DELETE p
FROM Person AS p
JOIN Person AS keeper
  ON keeper.email = p.email
 AND keeper.id < p.id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `Person AS p` | Dòng đang xét xem có bị xóa không |
| `Person AS keeper` | Một dòng khác trong cùng bảng, đứng ra làm "người được giữ" |
| `keeper.email = p.email` | Hai dòng trùng email |
| `keeper.id < p.id` | Dòng kia có mã nhỏ hơn |
| `DELETE p` | Chỉ xóa dòng của `p`, không đụng tới `keeper` |

Đọc thành lời: "Xóa mọi dòng mà có một dòng khác cùng email nhưng mã nhỏ hơn."

### Câu lệnh chạy từng bước

**Bước 1. `FROM ... JOIN`:** MySQL tìm mọi cặp trùng email có mã lớn nhỏ khác nhau, được 3 cặp.

**Bước 2. Gom lại:** các dòng đóng vai `p` là 3 và 4.

**Bước 3. `DELETE p`:** xóa dòng 3 và 4, còn dòng 1 và 2.

Các cặp ghép được trước khi xóa:

| `p.id` (bị xóa) | `keeper.id` (nhỏ hơn) | Email |
| :---: | :---: | :--- |
| 3 | 1 | `an@mail.com` |
| 4 | 1 | `an@mail.com` |
| 4 | 3 | `an@mail.com` |

Dòng 4 ghép được hai lần, vẫn chỉ xóa một lần.

**Thói quen an toàn:** đổi `DELETE p` thành `SELECT p.*` chạy trước, xem đúng những dòng muốn xóa rồi mới xóa thật.

### Lỗi hay gặp

**1. Đảo dấu thành `keeper.id > p.id`.** Giữ lại dòng `id` **lớn** nhất.

**2. Dùng `NOT IN` với chính bảng đó:**

```sql
DELETE FROM Person
WHERE id NOT IN (SELECT MIN(id) FROM Person GROUP BY email);
```

Lỗi 1093 `You can't specify target table 'Person' for update in FROM clause`. MySQL không cho vừa đọc vừa xóa một bảng như vậy. Bọc truy vấn con thêm một lớp nữa thì được: `(SELECT id FROM (SELECT MIN(id) AS id FROM Person GROUP BY email) AS t)`.

**3. Quên `id < `.** Mỗi dòng ghép với chính nó, và **xóa sạch bảng**.
