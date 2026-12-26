# 3793. Find Users with High Token Usage

> **Mức độ:** Easy · **Kiến thức:** `HAVING`, so `MAX` với `AVG` · **Ôn lại:** [HAVING](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-users-with-high-token-usage/)

## 1. Đề bài

### Bối cảnh

Mỗi lần người dùng gửi câu hỏi cho một công cụ AI thì tốn một số **token** (đơn vị đo độ dài văn bản). Bảng `prompts` ghi lại từng câu.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Người dùng nào |
| `prompt` | `VARCHAR` | Nội dung câu hỏi. Hai cột đầu cùng nhau là **khóa chính** |
| `tokens` | `INT` | Số token đã dùng |

### Yêu cầu

Với mỗi người, tính số câu đã gửi (`prompt_count`) và số token trung bình mỗi câu (`avg_tokens`, làm tròn 2 chữ số). Chỉ giữ người:

- Đã gửi ít nhất **3 câu**.
- Có ít nhất một câu tốn **nhiều hơn mức trung bình của chính họ**.

Xếp `avg_tokens` giảm dần, rồi `user_id` tăng dần.

### Ví dụ

**Bảng `prompts`:**

| user_id | prompt | tokens |
| ---: | :--- | ---: |
| 1 | Tóm tắt bài báo | 200 |
| 1 | Viết câu SQL | 80 |
| 1 | Viết dàn ý | 120 |
| 2 | Sửa CV | 60 |
| 2 | Viết giới thiệu | 70 |
| 3 | Dịch chú thích | 100 |
| 3 | Dịch đoạn văn | 100 |
| 3 | Dịch tiêu đề | 100 |

**Kết quả cần in ra:**

| user_id | prompt_count | avg_tokens |
| ---: | ---: | ---: |
| 1 | 3 | 133.33 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS prompts;
CREATE TABLE prompts (user_id INT, prompt VARCHAR(100), tokens INT, PRIMARY KEY (user_id, prompt));

INSERT INTO prompts VALUES
(1, 'Viết dàn ý', 120), (1, 'Viết câu SQL', 80), (1, 'Tóm tắt bài báo', 200),
(2, 'Sửa CV', 60), (2, 'Viết giới thiệu', 70),
(3, 'Dịch đoạn văn', 100), (3, 'Dịch tiêu đề', 100), (3, 'Dịch chú thích', 100);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, Viết câu SQL, 80` nghĩa là "người dùng 1 gửi câu hỏi 'Viết câu SQL', tốn 80 token".

Điều kiện thứ hai nghe rắc rối, nhưng suy ra được một cách viết rất gọn. "Có **ít nhất một** câu trên trung bình" cũng là "câu **tốn nhất** nằm trên trung bình". Nếu câu tốn nhất mà không vượt trung bình thì chẳng câu nào vượt.

Vậy chỉ cần so `MAX(tokens)` với `AVG(tokens)`.

Người 3 gửi ba câu tốn bằng nhau: cao nhất 100, trung bình 100, không câu nào vượt. Loại.

## 3. Đáp án

```sql
SELECT user_id,
       COUNT(*) AS prompt_count,
       ROUND(AVG(tokens), 2) AS avg_tokens
FROM prompts
GROUP BY user_id
HAVING COUNT(*) >= 3
   AND MAX(tokens) > AVG(tokens)
ORDER BY avg_tokens DESC, user_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `COUNT(*)` | Số câu người đó đã gửi |
| `ROUND(AVG(tokens), 2)` | Số token trung bình, làm tròn 2 chữ số |
| `HAVING COUNT(*) >= 3` | Ít nhất 3 câu |
| `MAX(tokens) > AVG(tokens)` | Có câu vượt mức trung bình của chính họ |

Đọc thành lời: "Với mỗi người gửi từ 3 câu trở lên, giữ lại nếu câu tốn nhất vượt mức trung bình của họ."

### Câu lệnh chạy từng bước

**Bước 1. `FROM prompts`:** 8 câu hỏi.

**Bước 2. `GROUP BY user_id`:** 3 người.

**Bước 3. `HAVING`:** người 2 mới gửi 2 câu, người 3 không có câu nào vượt trung bình.

**Bước 4. `SELECT`:** tính số câu và trung bình.

| người | số câu | nhiều nhất | trung bình | giữ lại? |
| ---: | ---: | ---: | ---: | :--- |
| 1 | 3 | 200 | 133.33 | Có |
| 2 | 2 | 70 | 65.00 | Không |
| 3 | 3 | 100 | 100.00 | Không |

Khi mọi câu tốn số token như nhau thì câu tốn nhất đúng bằng trung bình. Chỉ cần có hai câu khác nhau là câu tốn nhất sẽ vượt trung bình. Vậy điều kiện thứ hai thật ra là "không phải câu nào cũng tốn như câu nào".

### Lỗi hay gặp

**1. Viết `WHERE tokens > AVG(tokens)`.** Không dùng được hàm tổng hợp trong `WHERE`.

**2. So với trung bình của mọi người.** Đề nói trung bình của **chính họ**.

**3. So `MAX(tokens)` với số đã làm tròn.** Trung bình 133,333 làm tròn thành 133,33 thì không sao, nhưng ở những con số sát nhau kết quả có thể lệch. Để nguyên khi so sánh, chỉ làm tròn khi in.
