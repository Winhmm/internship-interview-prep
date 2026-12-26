# 178. Rank Scores

> **Mức độ:** Medium · **Kiến thức:** `DENSE_RANK` · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/rank-scores/)

## 1. Đề bài

### Bối cảnh

Bảng `Scores` ghi điểm các ván chơi. Cần làm bảng xếp hạng.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã ván, **khóa chính** |
| `score` | `DECIMAL(3,2)` | Điểm |

### Yêu cầu

Xếp hạng điểm từ cao xuống. Điểm bằng nhau thì **cùng hạng**, và hạng kế tiếp **không bị nhảy số**.

### Ví dụ

**Bảng `Scores`:**

| id | score |
| ---: | ---: |
| 1 | 3.50 |
| 2 | 3.65 |
| 3 | 4.00 |
| 4 | 3.85 |
| 5 | 4.00 |
| 6 | 3.65 |

**Kết quả cần in ra:**

| score | rank |
| ---: | ---: |
| 4.00 | 1 |
| 4.00 | 1 |
| 3.85 | 2 |
| 3.65 | 3 |
| 3.65 | 3 |
| 3.50 | 4 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Scores;
CREATE TABLE Scores (id INT PRIMARY KEY, score DECIMAL(3,2));

INSERT INTO Scores VALUES (1, 3.50), (2, 3.65), (3, 4.00), (4, 3.85), (5, 4.00), (6, 3.65);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 3.65` nghĩa là "ván số 2 được 3,65 điểm".

"Cùng hạng" loại `ROW_NUMBER`. "Không nhảy số" loại `RANK`. Còn lại `DENSE_RANK`.

## 3. Đáp án

```sql
SELECT score, DENSE_RANK() OVER (ORDER BY score DESC) AS `rank`
FROM Scores
ORDER BY score DESC;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `DENSE_RANK()` | Hàm xếp hạng, bằng nhau thì cùng hạng và không nhảy số |
| `OVER (ORDER BY score DESC)` | Xếp hạng theo điểm từ cao xuống |
| `` AS `rank` `` | Đặt tên cột. `rank` là từ khóa nên phải bọc trong dấu `` ` `` |
| `ORDER BY score DESC` ở cuối | Xếp các dòng in ra. Nó khác với `ORDER BY` bên trong `OVER` |

Đọc thành lời: "Gắn hạng cho từng điểm từ cao xuống, bằng nhau thì cùng hạng, rồi in theo thứ tự điểm."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Scores`:** 6 ván.

**Bước 2. `DENSE_RANK() OVER (...)`:** gắn hạng cho từng dòng, không gộp dòng nào.

**Bước 3. `ORDER BY score DESC`:** xếp các dòng để in.

So ba hàm trên cùng dữ liệu:

| score | ROW_NUMBER | RANK | DENSE_RANK |
| ---: | ---: | ---: | ---: |
| 4.00 | 1 | 1 | 1 |
| 4.00 | 2 | 1 | 1 |
| 3.85 | 3 | 3 | 2 |
| 3.65 | 4 | 4 | 3 |
| 3.65 | 5 | 4 | 3 |
| 3.50 | 6 | 6 | 4 |

**Trước MySQL 8** không có window function. Hạng của một điểm chính là "có bao nhiêu mức điểm **khác nhau** từ điểm này trở lên":

```sql
SELECT s.score,
       (SELECT COUNT(DISTINCT t.score) FROM Scores AS t WHERE t.score >= s.score) AS `rank`
FROM Scores AS s
ORDER BY s.score DESC;
```

### Lỗi hay gặp

**1. Quên dấu `` ` `` quanh `rank`.** Lỗi cú pháp 1064.

**2. Tưởng `ORDER BY` trong `OVER` sẽ xếp luôn kết quả.** Nó chỉ quyết định cách **tính hạng**. Muốn in ra theo thứ tự thì cần thêm `ORDER BY` ở cuối câu.
