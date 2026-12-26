# 620. Not Boring Movies

> **Mức độ:** Easy · **Kiến thức:** `<>`, `MOD`, `ORDER BY ... DESC` · **Ôn lại:** [WHERE, ORDER BY](../../sql/01-fundamentals.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/not-boring-movies/)

## 1. Đề bài

### Bối cảnh

Một rạp phim mới mở, có bảng `Cinema` ghi các phim đang chiếu, kèm một lời mô tả và điểm đánh giá.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` (số nguyên) | Mã phim. Là **khóa chính**, không trùng nhau |
| `movie` | `VARCHAR` (chữ) | Tên phim |
| `description` | `VARCHAR` | Mô tả. Phim chán được ghi là `boring` |
| `rating` | `FLOAT` (số có phần lẻ) | Điểm đánh giá, từ 0 tới 10 |

### Yêu cầu

Tìm những phim thỏa **cả hai** điều kiện:

- Mã phim là **số lẻ**.
- Mô tả **không phải** là `boring`.

In **tất cả các cột**, xếp theo điểm đánh giá **giảm dần** (điểm cao đứng trước).

### Ví dụ

**Dữ liệu trong bảng `Cinema`:**

| id | movie | description | rating |
| ---: | :--- | :--- | ---: |
| 1 | Sky War | great 3D | 8.9 |
| 2 | Deep Sea | fiction | 8.5 |
| 3 | Slow Day | boring | 6.2 |
| 4 | Ice Land | fantasy | 8.6 |
| 5 | Card House | interesting | 9.1 |

**Kết quả cần in ra:**

| id | movie | description | rating |
| ---: | :--- | :--- | ---: |
| 5 | Card House | interesting | 9.1 |
| 1 | Sky War | great 3D | 8.9 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Cinema;
CREATE TABLE Cinema (
    id INT PRIMARY KEY,
    movie VARCHAR(50),
    description VARCHAR(50),
    rating FLOAT
);

INSERT INTO Cinema (id, movie, description, rating) VALUES
(1, 'Sky War', 'great 3D', 8.9),
(2, 'Deep Sea', 'fiction', 8.5),
(3, 'Slow Day', 'boring', 6.2),
(4, 'Ice Land', 'fantasy', 8.6),
(5, 'Card House', 'interesting', 9.1);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng đầu tiên nghĩa là "Phim số 1 tên Sky War, được mô tả là `great 3D`, được 8.9 điểm".

**Làm sao để máy biết một số là lẻ?** Mắt người nhìn là biết, còn máy thì phải tính. Lấy số đó **chia cho 2** rồi xem **số dư**:

| Số | Chia cho 2 | Dư | Kết luận |
| :---: | :---: | :---: | :--- |
| 4 | được 2 | 0 | Chẵn |
| 5 | được 2 | 1 | **Lẻ** |
| 8 | được 4 | 0 | Chẵn |
| 9 | được 4 | 1 | **Lẻ** |

Vậy "số lẻ" dịch thành "chia 2 dư 1".

**Dịch từng phần của đề sang SQL:**

| Đề nói | SQL viết |
| :--- | :--- |
| In tất cả các cột | `SELECT *` |
| Mã là số lẻ | `MOD(id, 2) = 1` |
| Mô tả không phải `boring` | `description <> 'boring'` |
| Thỏa cả hai | `AND` |
| Điểm cao đứng trước | `ORDER BY rating DESC` |

## 3. Đáp án

```sql
SELECT *
FROM Cinema
WHERE description <> 'boring' AND MOD(id, 2) = 1
ORDER BY rating DESC;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Từ | Nghĩa |
| :--- | :--- |
| `SELECT *` | In mọi cột |
| `FROM Cinema` | Lấy dữ liệu từ bảng `Cinema` |
| `WHERE` | Điều kiện để giữ lại một dòng |
| `<>` | Khác. Giống hệt `!=` |
| `MOD(a, b)` | Số dư khi chia `a` cho `b`. Ví dụ `MOD(5, 2)` là 1 |
| `AND` | Và: **cả hai** điều kiện phải đúng |
| `ORDER BY ... DESC` | Sắp xếp từ **lớn tới nhỏ**. Bỏ `DESC` thì xếp từ nhỏ tới lớn |

Đọc thành lời: "Lấy những phim có mã lẻ và mô tả khác "boring", xếp điểm cao lên trước."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Cinema`:** mở bảng, có 5 dòng.

**Bước 2. `WHERE`:** xét từng dòng:

| Mã | Mô tả | Khác `boring`? | `MOD(id, 2)` | Mã lẻ? | Kết luận |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | great 3D | Có | 1 | Có | **Giữ** |
| 2 | fiction | Có | 0 | Không | Loại |
| 3 | boring | Không | 1 | Có | Loại |
| 4 | fantasy | Có | 0 | Không | Loại |
| 5 | interesting | Có | 1 | Có | **Giữ** |

**Bước 3. `SELECT *`:** lấy đủ bốn cột của phim 1 và phim 5.

**Bước 4. `ORDER BY rating DESC`:** phim 5 được 9.1 điểm, cao hơn 8.9 của phim 1, nên phim 5 đứng trước.

### Lỗi hay gặp

**1. Quên `DESC`.** Thứ tự bị ngược, phim điểm thấp đứng trước:

| id | movie | description | rating |
| ---: | :--- | :--- | ---: |
| 1 | Sky War | great 3D | 8.9 |
| 5 | Card House | interesting | 9.1 |

**2. Viết `boring` không có nháy đơn.** SQL tưởng đó là tên một cột và báo lỗi `Unknown column 'boring'`.

**3. Viết `MOD(id, 2) = 0`.** Đó là số **chẵn**, ra kết quả ngược với đề.

**4. Đặt `ORDER BY` trước `WHERE`.** Báo lỗi cú pháp. Thứ tự viết luôn là: `SELECT`, `FROM`, `WHERE`, `ORDER BY`.
