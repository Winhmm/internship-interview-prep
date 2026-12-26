# 3374. First Letter Capitalization II

> **Mức độ:** Hard · **Kiến thức:** CTE đệ quy, `SUBSTRING`, `GROUP_CONCAT`, `REGEXP` · **Ôn lại:** [hàm chuỗi](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/first-letter-capitalization-ii/)

## 1. Đề bài

### Bối cảnh

Bảng `user_content` chứa những đoạn văn bản viết hoa viết thường lung tung. Cần sửa lại cho ngay ngắn: chữ cái đầu mỗi từ viết hoa, phần còn lại viết thường.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `content_id` | `INT` | Mã đoạn văn bản, không trùng nhau |
| `content_text` | `VARCHAR` | Nội dung |

### Yêu cầu

Một **từ** là một chuỗi ký tự liền nhau không chứa dấu cách. Với mỗi từ:

1. Bắt đầu bằng ký tự **không phải chữ cái tiếng Anh**: giữ nguyên cả từ.
2. Gồm từ hai phần **toàn chữ cái** nối nhau bằng dấu gạch nối (như `top-rated`): viết hoa chữ đầu của **từng phần**, `FR-ONT-end` thành `Fr-Ont-End`.
3. Còn lại: viết hoa chữ đầu của từ, viết thường mọi chữ còn lại. Ký tự đặc biệt giữ nguyên.

Dấu cách giữ nguyên. In ba cột `content_id`, `original_text`, `converted_text`.

### Ví dụ

**Bảng `user_content`:**

| content_id | content_text |
| ---: | :--- |
| 1 | hello world of SQL |
| 2 | the QUICK-brown fox |
| 3 | web-based 3D-model iPHONE |
| 4 | covid-19  NEWS |

**Kết quả cần in ra:**

| content_id | original_text | converted_text |
| ---: | :--- | :--- |
| 1 | hello world of SQL | Hello World Of Sql |
| 2 | the QUICK-brown fox | The Quick-Brown Fox |
| 3 | web-based 3D-model iPHONE | Web-Based 3D-model Iphone |
| 4 | covid-19  NEWS | Covid-19  News |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS user_content;
CREATE TABLE user_content (content_id INT PRIMARY KEY, content_text VARCHAR(200));

INSERT INTO user_content VALUES (1, 'hello world of SQL'), (2, 'the QUICK-brown fox'), (3, 'web-based 3D-model iPHONE'), (4, 'covid-19  NEWS');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, the QUICK-brown fox` nghĩa là "đoạn số 2 có ba từ: `the`, `QUICK-brown`, `fox`". Từ ở giữa có gạch nối.

Xét vài từ trong ví dụ:

| Từ | Thuộc luật nào | Thành |
| :--- | :--- | :--- |
| `SQL` | 3 | `Sql` |
| `QUICK-brown` | 2: hai phần đều toàn chữ | `Quick-Brown` |
| `3D-model` | 1: bắt đầu bằng số | `3D-model` (y nguyên) |
| `covid-19` | 3: phần sau là số nên **không** thuộc luật 2 | `Covid-19` |

MySQL không có hàm "viết hoa chữ đầu mỗi từ". Ta phải tự đi qua **từng ký tự** và hỏi: ký tự này nên viết hoa, viết thường, hay để nguyên?

Câu trả lời phụ thuộc vào ba điều: từ đang chứa nó là từ gì, nó có đứng **đầu từ** không, và nó có đứng ngay **sau dấu gạch nối** không.

## 3. Đáp án

```sql
WITH RECURSIVE chars AS (
    SELECT content_id, content_text, 1 AS i
    FROM user_content
    UNION ALL
    SELECT content_id, content_text, i + 1
    FROM chars
    WHERE i < CHAR_LENGTH(content_text)
),
pieces AS (
    SELECT content_id, content_text, i,
           SUBSTRING(content_text, i, 1) AS c,
           SUBSTRING_INDEX(LEFT(content_text, i), ' ', -1) AS up_to_c,
           CONCAT(SUBSTRING_INDEX(LEFT(content_text, i), ' ', -1),
                  SUBSTRING_INDEX(SUBSTRING(content_text, i + 1), ' ', 1)) AS word
    FROM chars
)
SELECT content_id,
       content_text AS original_text,
       GROUP_CONCAT(
           CASE
               WHEN c = ' ' OR word NOT REGEXP '^[A-Za-z]' THEN c
               WHEN CHAR_LENGTH(up_to_c) = 1 THEN UPPER(c)
               WHEN word REGEXP '^[A-Za-z]+(-[A-Za-z]+)+$' AND up_to_c LIKE '%-_' THEN UPPER(c)
               ELSE LOWER(c)
           END
           ORDER BY i SEPARATOR ''
       ) AS converted_text
FROM pieces
GROUP BY content_id, content_text;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| CTE `chars` | Đệ quy sinh vị trí `i` từ 1 tới hết độ dài, mỗi ký tự một dòng |
| `SUBSTRING(content_text, i, 1)` | Lấy đúng một ký tự ở vị trí `i` |
| `SUBSTRING_INDEX(LEFT(content_text, i), ' ', -1)` | Phần của từ **tính tới** ký tự này. Với `QUICK`, ở chữ `I` thì là `QUI` |
| Cột `word` | Phần trước ghép với phần sau, ra trọn từ đang chứa ký tự |
| `word NOT REGEXP '^[A-Za-z]'` | Luật 1: từ không bắt đầu bằng chữ cái thì để nguyên |
| `CHAR_LENGTH(up_to_c) = 1` | Ký tự đầu tiên của từ |
| `up_to_c LIKE '%-_'` | Ký tự đứng ngay sau dấu gạch nối |
| `GROUP_CONCAT(... SEPARATOR '')` | Dán các ký tự lại theo đúng thứ tự, không có gì ở giữa |

Đọc thành lời: "Tách văn bản thành từng ký tự, quyết định hoa hay thường cho từng ký tự, rồi dán lại như cũ."

### Câu lệnh chạy từng bước

**Bước 1. CTE `chars`:** đoạn 1 có 18 ký tự nên sinh 18 dòng.

**Bước 2. CTE `pieces`:** mỗi dòng biết thêm ký tự của mình và từ chứa nó.

**Bước 3. `CASE`:** xét lần lượt bốn trường hợp, dừng ở trường hợp đúng đầu tiên.

**Bước 4. `GROUP BY` và `GROUP_CONCAT`:** gom các ký tự của một đoạn, dán lại theo `i`.

Xem kỹ từ `QUICK-brown` ở đoạn 2 (vị trí 5 tới 12):

| i | c | up_to_c | word | quyết định |
| ---: | :--- | :--- | :--- | :--- |
| 5 | Q | Q | QUICK-brown | Đầu từ: hoa |
| 6 | U | QU | QUICK-brown | Thường |
| 7 | I | QUI | QUICK-brown | Thường |
| 8 | C | QUIC | QUICK-brown | Thường |
| 9 | K | QUICK | QUICK-brown | Thường |
| 10 | - | QUICK- | QUICK-brown | Thường |
| 11 | b | QUICK-b | QUICK-brown | Sau gạch nối: hoa |
| 12 | r | QUICK-br | QUICK-brown | Thường |

Trong mẫu `'%-_'`, dấu `%` là "bao nhiêu ký tự cũng được", `-` là chính nó, `_` là "đúng một ký tự". Ghép lại: kết thúc bằng dấu gạch nối và một ký tự.

Đoạn 4 có **hai dấu cách** liền nhau. Vì ta dán lại từng ký tự, kể cả dấu cách, nên khoảng trắng được giữ nguyên.

### Lỗi hay gặp

**1. Viết hoa sau mọi dấu gạch nối.** `web-3d` không thuộc luật 2 vì phần sau không toàn chữ cái. Phải kiểm tra **cả từ** trước.

**2. Tách bằng dấu cách rồi ghép lại bằng một dấu cách.** Hai dấu cách liền nhau bị co thành một, sai yêu cầu "giữ nguyên khoảng trắng".

**3. Quên `ORDER BY i` trong `GROUP_CONCAT`.** Các ký tự có thể bị dán lộn xộn. Không có gì bảo đảm thứ tự nếu không ghi ra.

**4. Văn bản quá dài.** Mặc định CTE đệ quy dừng ở 1000 vòng và `GROUP_CONCAT` cắt ở 1024 byte. Văn bản dài hơn thì phải tăng `cte_max_recursion_depth` và `group_concat_max_len`.
