# Bài 4: Bài đăng quá dài (Invalid Tweets)

> **Database · LeetCode · Bài 4**

| Đề gốc | Mức độ | Kiến thức | Học trước |
| :--- | :---: | :--- | :--- |
| [LeetCode 1683](https://leetcode.com/problems/invalid-tweets/) | Easy | `CHAR_LENGTH` | [LENGTH đếm byte, CHAR_LENGTH đếm ký tự](../sql/03-functions-and-set-operations.md#43-length-đếm-byte-char_length-đếm-ký-tự) |

---

## 1. Đề bài

Bảng `Tweets` ghi các bài đăng. Một bài **không hợp lệ** nếu nội dung dài **hơn 15 ký tự**. Tìm mã các bài không hợp lệ.

| Cột | Kiểu | Ý nghĩa |
| :--- | :--- | :--- |
| `tweet_id` | `INT` | Mã bài đăng, khóa chính |
| `content` | `VARCHAR` | Nội dung |

Thứ tự kết quả tùy ý.

## 2. Phân tích

| Đề nói | SQL |
| :--- | :--- |
| Số **ký tự** của nội dung | `CHAR_LENGTH(content)` |
| **Hơn** 15 | `> 15`, đúng 15 thì vẫn hợp lệ |

MySQL có hai hàm đo độ dài, rất dễ lẫn:

| Hàm | Đếm gì | `'pho'` | `'phở'` |
| :--- | :--- | :---: | :---: |
| `CHAR_LENGTH` | Số **ký tự** | 3 | 3 |
| `LENGTH` | Số **byte** | 3 | 5 |

Chữ có dấu tiếng Việt tốn 2 hoặc 3 byte. Đề hỏi ký tự, nên dùng `CHAR_LENGTH`.

## 3. Lời giải

```sql
SELECT tweet_id
FROM Tweets
WHERE CHAR_LENGTH(content) > 15;
```

## 4. Chạy thử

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
(4, 'Tối nay ăn phở');
```

```sql
SELECT tweet_id
FROM Tweets
WHERE CHAR_LENGTH(content) > 15;
```

**Kết quả:**

```text
+----------+
| tweet_id |
+----------+
|        2 |
+----------+
1 row in set
```

Bài 3 dài đúng 15 ký tự nên vẫn hợp lệ. Dấu cách cũng tính là một ký tự.

## 5. Lỗi hay gặp

**Dùng `LENGTH`.** So hai hàm trên cùng dữ liệu:

```sql
SELECT tweet_id, content,
       CHAR_LENGTH(content) AS characters_count,
       LENGTH(content) AS bytes_count
FROM Tweets;
```

**Kết quả:**

```text
+----------+---------------------+------------------+-------------+
| tweet_id | content             | characters_count | bytes_count |
+----------+---------------------+------------------+-------------+
|        1 | Hello everyone      |               14 |          14 |
|        2 | I love learning SQL |               19 |          19 |
|        3 | 123456789012345     |               15 |          15 |
|        4 | Tối nay ăn phở      |               14 |          19 |
+----------+---------------------+------------------+-------------+
4 rows in set
```

Với `LENGTH(content) > 15`, bài 4 bị coi là quá dài dù chỉ có 14 ký tự. Trên LeetCode, dùng `LENGTH` có thể vẫn được chấm đúng nếu dữ liệu chỉ có chữ không dấu. Qua bài nhờ may, rồi mang vào dự án có người dùng Việt Nam là thành lỗi.

**Viết `>= 15`.** Đề nói "hơn 15", không phải "từ 15".

## 6. Tự hỏi thêm

<details>
<summary><b>content là NULL thì bài đăng có bị coi là không hợp lệ không?</b></summary>

Không. `CHAR_LENGTH(NULL)` là `NULL`, so với 15 ra `UNKNOWN`, nên `WHERE` bỏ qua.

</details>

<details>
<summary><b>In thêm 15 ký tự đầu của mỗi bài quá dài thì dùng hàm nào?</b></summary>

`LEFT(content, 15)`. Hàm này đếm theo ký tự nên không cắt đôi chữ có dấu.

</details>

---

| [« Bài 3: Những quốc gia lớn](./03-big-countries.md) | [Về đầu trang](#bài-4-bài-đăng-quá-dài-invalid-tweets) | [Bài 5: Bệnh nhân mắc tiểu đường loại 1 »](./05-patients-with-a-condition.md) |
| :--- | :---: | ---: |
