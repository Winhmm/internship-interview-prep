# 1341. Movie Rating

> **Mức độ:** Medium · **Kiến thức:** `UNION ALL`, `ORDER BY ... LIMIT` trong ngoặc · **Ôn lại:** [UNION](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/movie-rating/)

## 1. Đề bài

### Bối cảnh

Trang đánh giá phim có ba bảng: phim, người dùng, lượt chấm điểm.

### Bảng dữ liệu

**`Movies`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `movie_id` | `INT` | Mã phim, **khóa chính** |
| `title` | `VARCHAR` | Tên phim |

**`Users`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Mã người dùng, **khóa chính** |
| `name` | `VARCHAR` | Tên, không trùng nhau |

**`MovieRating`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `movie_id` | `INT` | Phim nào |
| `user_id` | `INT` | Ai chấm. Hai cột đầu cùng nhau là **khóa chính** |
| `rating` | `INT` | Điểm |
| `created_at` | `DATE` | Ngày chấm |

### Yêu cầu

In **hai dòng** trong một cột `results`:

1. Tên người chấm **nhiều phim nhất**. Bằng nhau thì lấy tên nhỏ hơn theo bảng chữ cái.
2. Tên phim có **điểm trung bình cao nhất trong tháng 2/2020**. Bằng nhau thì lấy tên phim nhỏ hơn.

### Ví dụ

**Bảng `Movies`:**

| movie_id | title |
| ---: | :--- |
| 1 | Mùa hè |
| 2 | Bến xe |
| 3 | Cánh đồng |

**Bảng `Users`:**

| user_id | name |
| ---: | :--- |
| 1 | Dũng |
| 2 | Mai |
| 3 | Hà |
| 4 | An |

**Bảng `MovieRating`:**

| movie_id | user_id | rating | created_at |
| ---: | ---: | ---: | :--- |
| 1 | 1 | 3 | 2020-01-12 |
| 1 | 2 | 4 | 2020-02-11 |
| 1 | 3 | 2 | 2020-02-12 |
| 1 | 4 | 1 | 2020-01-01 |
| 2 | 1 | 5 | 2020-02-17 |
| 2 | 2 | 2 | 2020-02-01 |
| 2 | 3 | 2 | 2020-03-01 |
| 3 | 1 | 3 | 2020-02-22 |
| 3 | 2 | 4 | 2020-02-25 |

**Kết quả cần in ra:**

| results |
| :--- |
| Dũng |
| Bến xe |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Movies, Users, MovieRating;
CREATE TABLE Movies (movie_id INT PRIMARY KEY, title VARCHAR(30));
CREATE TABLE Users (user_id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE MovieRating (movie_id INT, user_id INT, rating INT, created_at DATE, PRIMARY KEY (movie_id, user_id));

INSERT INTO Movies VALUES (1, 'Mùa hè'), (2, 'Bến xe'), (3, 'Cánh đồng');
INSERT INTO Users VALUES (1, 'Dũng'), (2, 'Mai'), (3, 'Hà'), (4, 'An');
INSERT INTO MovieRating VALUES
(1, 1, 3, '2020-01-12'), (1, 2, 4, '2020-02-11'), (1, 3, 2, '2020-02-12'), (1, 4, 1, '2020-01-01'),
(2, 1, 5, '2020-02-17'), (2, 2, 2, '2020-02-01'), (2, 3, 2, '2020-03-01'), (3, 1, 3, '2020-02-22'), (3, 2, 4, '2020-02-25');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 1, 5, 2020-02-17` trong `MovieRating` nghĩa là "ngày 17/2/2020, người dùng 1 (Dũng) chấm phim 2 (Bến xe) 5 điểm".

Đây là **hai bài hoàn toàn độc lập** dán lại với nhau. Viết và thử riêng từng câu, đúng cả hai rồi mới ghép bằng `UNION ALL`.

## 3. Đáp án

```sql
(
    SELECT u.name AS results
    FROM MovieRating AS r
    JOIN Users AS u ON u.user_id = r.user_id
    GROUP BY u.user_id, u.name
    ORDER BY COUNT(*) DESC, u.name
    LIMIT 1
)
UNION ALL
(
    SELECT m.title
    FROM MovieRating AS r
    JOIN Movies AS m ON m.movie_id = r.movie_id
    WHERE r.created_at >= '2020-02-01' AND r.created_at < '2020-03-01'
    GROUP BY m.movie_id, m.title
    ORDER BY AVG(r.rating) DESC, m.title
    LIMIT 1
);
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| Câu trên: `ORDER BY COUNT(*) DESC, u.name LIMIT 1` | Người chấm nhiều nhất, bằng nhau thì tên đứng trước |
| Câu dưới: `WHERE r.created_at >= ... AND < ...` | Chỉ tính điểm chấm trong tháng 2/2020 |
| Câu dưới: `ORDER BY AVG(r.rating) DESC, m.title LIMIT 1` | Phim điểm trung bình cao nhất, bằng nhau thì tên đứng trước |
| `( ... ) UNION ALL ( ... )` | Dán kết quả hai câu. Ngoặc giữ cho `ORDER BY` và `LIMIT` thuộc về từng câu |
| `AS results` | Tên cột lấy theo câu đầu tiên |

Đọc thành lời: "Tìm người chấm nhiều phim nhất, tìm phim điểm cao nhất trong tháng 2, rồi đặt hai kết quả thành hai dòng."

### Câu lệnh chạy từng bước

**Bước 1. Câu trên:** gom 9 lần chấm theo người, xếp, lấy Dũng.

**Bước 2. Câu dưới:** lọc còn 6 lần chấm trong tháng 2, gom theo phim, xếp, lấy Bến xe.

**Bước 3. `UNION ALL`:** ghép thành hai dòng.

**Câu trên**, trước khi `LIMIT`:

| tên | số phim đã chấm |
| :--- | ---: |
| Dũng | 3 |
| Mai | 3 |
| Hà | 2 |
| An | 1 |

Dũng và Mai cùng 3 phim, "Dũng" đứng trước theo bảng chữ cái.

**Câu dưới**, trước khi `LIMIT`:

| phim | trung bình tháng 2 |
| :--- | ---: |
| Bến xe | 3.5000 |
| Cánh đồng | 3.5000 |
| Mùa hè | 3.0000 |

"Bến xe" và "Cánh đồng" cùng 3,5, "Bến xe" đứng trước.

### Lỗi hay gặp

**1. Thiếu dấu ngoặc.** Lỗi cú pháp, hoặc `LIMIT` áp lên cả kết quả ghép.

**2. Dùng `UNION`.** Nếu có tên người trùng với tên phim thì mất một dòng.

**3. `GROUP BY u.name`.** Đề nói tên không trùng nên vẫn đúng, nhưng thói quen tốt là gom theo mã.
