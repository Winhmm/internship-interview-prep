# 1683. Invalid Tweets

> **Mức độ:** Easy · **Kiến thức:** `WHERE`, `CHAR_LENGTH` · **Ôn lại:** [hàm chuỗi](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/invalid-tweets/)

## 1. Đề bài

### Bối cảnh

Một mạng xã hội chỉ cho mỗi bài đăng dài tối đa 15 ký tự. Bảng `Tweets` lưu các bài đăng, và ta cần tìm những bài đã vượt quá giới hạn.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `tweet_id` | `INT` (số nguyên) | Mã bài đăng. Là **khóa chính**, không trùng nhau |
| `content` | `VARCHAR` (chữ) | Nội dung. Chỉ gồm chữ cái, chữ số, dấu cách và dấu `!` |

### Yêu cầu

Một bài đăng là **không hợp lệ** nếu nội dung dài **hơn 15 ký tự**.

Tìm **mã** của các bài đăng không hợp lệ. In theo thứ tự nào cũng được.

### Ví dụ

**Dữ liệu trong bảng `Tweets`:**

| tweet_id | content |
| ---: | :--- |
| 1 | Hello everyone |
| 2 | I love learning SQL |
| 3 | 123456789012345 |
| 4 | SQL is fun! |

**Kết quả cần in ra:**

| tweet_id |
| ---: |
| 2 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Tweets;
CREATE TABLE Tweets (
    tweet_id INT PRIMARY KEY,
    content VARCHAR(50)
);

INSERT INTO Tweets (tweet_id, content) VALUES
(1, 'Hello everyone'),
(2, 'I love learning SQL'),
(3, '123456789012345'),
(4, 'SQL is fun!');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng đầu tiên nghĩa là "Bài đăng số 1 có nội dung `Hello everyone`".

**Ký tự là gì?** Mỗi chữ cái, chữ số, dấu câu và **cả dấu cách** đều là một ký tự. Đếm thử `SQL is fun!`:

| S | Q | L | (cách) | i | s | (cách) | f | u | n | ! |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |

Bài này dài 11 ký tự.

**"Hơn 15" nghĩa là gì?** Là 16, 17, 18... Bài dài **đúng** 15 ký tự vẫn hợp lệ. Vì vậy dùng `>`, không dùng `>=`.

**Đề hỏi bài không hợp lệ**, tức là tìm bài **sai** luật, không phải bài đúng luật. Đọc nhanh rất dễ làm ngược.

## 3. Đáp án

```sql
SELECT tweet_id
FROM Tweets
WHERE CHAR_LENGTH(content) > 15;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Từ | Nghĩa |
| :--- | :--- |
| `SELECT tweet_id` | Chỉ in cột mã bài đăng |
| `FROM Tweets` | Lấy dữ liệu từ bảng `Tweets` |
| `WHERE` | Điều kiện để giữ lại một dòng |
| `CHAR_LENGTH(content)` | Đếm số ký tự trong cột `content` |
| `>` | Lớn hơn |

`CHAR_LENGTH` là một **hàm**. Hàm giống một cái máy: đưa vào một thứ, nhận lại một kết quả. Đưa `'SQL is fun!'` vào máy `CHAR_LENGTH` thì nhận lại số `11`. Thứ đưa vào được viết trong cặp ngoặc tròn.

Đọc thành lời: "Lấy mã những bài đăng có nhiều hơn 15 ký tự."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Tweets`:** mở bảng, có 4 dòng.

**Bước 2. `WHERE CHAR_LENGTH(content) > 15`:** với mỗi dòng, đếm ký tự rồi so với 15:

| Bài | Nội dung | Số ký tự | Hơn 15? | Kết luận |
| :---: | :--- | :---: | :---: | :--- |
| 1 | `Hello everyone` | 14 | Không | Loại |
| 2 | `I love learning SQL` | 19 | Có | **Giữ** |
| 3 | `123456789012345` | 15 | Không, chỉ bằng | Loại |
| 4 | `SQL is fun!` | 11 | Không | Loại |

**Bước 3. `SELECT tweet_id`:** in mã của dòng còn lại, là 2.

> **Mẹo khi dạy:** muốn thấy hàm đếm ra bao nhiêu, đưa nó lên `SELECT`:
>
> `SELECT tweet_id, content, CHAR_LENGTH(content) FROM Tweets;`

### Lỗi hay gặp

**1. Dùng `>= 15`.** Bài 3 dài đúng 15 ký tự bị lấy nhầm:

| tweet_id |
| ---: |
| 2 |
| 3 |

**2. Viết `WHERE content > 15`.** Câu này so sánh **nội dung** với số 15, không phải so độ dài. Phải đếm bằng `CHAR_LENGTH` trước.

**3. Nhầm `CHAR_LENGTH` với `LENGTH`.** `LENGTH` đếm **byte** (đơn vị lưu trữ của máy), không phải ký tự. Chữ không dấu tốn 1 byte nên hai hàm ra giống nhau, và với đề này dùng hàm nào cũng đúng. Nhưng chữ tiếng Việt có dấu tốn nhiều byte hơn:

| text_value | char_length | byte_length |
| :--- | ---: | ---: |
| pho | 3 | 3 |
| phở | 3 | 5 |

Đề nói "ký tự" thì dùng `CHAR_LENGTH` là luôn đúng.
