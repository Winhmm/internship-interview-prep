# 3808. Find Emotionally Consistent Users

> **Mức độ:** Medium · **Kiến thức:** `SUM(COUNT(*)) OVER`, tỷ lệ trên tổng của nhóm · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-emotionally-consistent-users/)

## 1. Đề bài

### Bối cảnh

Người dùng mạng xã hội thả cảm xúc vào bài viết: thích, thương, buồn, ngạc nhiên. Có người gần như lúc nào cũng thả **một loại**. Đề gọi đó là người có cảm xúc nhất quán.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Ai |
| `content_id` | `INT` | Bài viết nào. Hai cột đầu cùng nhau là **khóa chính** |
| `reaction` | `VARCHAR` | Loại cảm xúc |

### Yêu cầu

Chỉ xét người đã thả cảm xúc ở **ít nhất 5 bài**. Tìm người có một loại cảm xúc chiếm **từ 60%** trở lên. In loại đó (`dominant_reaction`) và tỷ lệ (`reaction_ratio`, làm tròn 2 chữ số). Xếp tỷ lệ giảm dần, rồi `user_id` tăng dần.

### Ví dụ

**Bảng `reactions`:**

| user_id | content_id | reaction |
| ---: | ---: | :--- |
| 1 | 101 | like |
| 1 | 102 | like |
| 1 | 103 | like |
| 1 | 104 | wow |
| 1 | 105 | like |
| 2 | 201 | like |
| 2 | 202 | wow |
| 2 | 203 | sad |
| 2 | 204 | like |
| 2 | 205 | wow |
| 3 | 301 | love |
| 3 | 302 | love |
| 3 | 303 | love |

**Kết quả cần in ra:**

| user_id | dominant_reaction | reaction_ratio |
| ---: | :--- | ---: |
| 1 | like | 0.80 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS reactions;
CREATE TABLE reactions (user_id INT, content_id INT, reaction VARCHAR(20), PRIMARY KEY (user_id, content_id));

INSERT INTO reactions VALUES
(1, 101, 'like'), (1, 102, 'like'), (1, 103, 'like'), (1, 104, 'wow'), (1, 105, 'like'),
(2, 201, 'like'), (2, 202, 'wow'), (2, 203, 'sad'), (2, 204, 'like'), (2, 205, 'wow'),
(3, 301, 'love'), (3, 302, 'love'), (3, 303, 'love');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 104, wow` nghĩa là "người dùng 1 thả cảm xúc wow vào bài 104".

Tỷ lệ của một loại = **số lần thả loại đó** chia cho **tổng số lần thả của người đó**. Hai con số nằm ở hai mức gom nhóm khác nhau:

- Tử số: gom theo (người, loại).
- Mẫu số: gom theo người.

| Người | Theo loại | Tổng | Tỷ lệ cao nhất |
| :---: | :--- | :---: | :--- |
| 1 | like 4, wow 1 | 5 | 80% |
| 2 | like 2, wow 2, sad 1 | 5 | 40%, chưa đủ |
| 3 | love 3 | **3**, chưa đủ 5 | |

Cách làm: gom theo mức nhỏ trước, rồi dùng hàm cửa sổ cộng các nhóm nhỏ của cùng một người lại để có tổng.

Vì từ 60% đã là quá nửa, mỗi người có **nhiều nhất một** loại như vậy. Không cần xếp hạng để chọn.

## 3. Đáp án

```sql
WITH counts AS (
    SELECT user_id,
           reaction,
           COUNT(*) AS cnt,
           SUM(COUNT(*)) OVER (PARTITION BY user_id) AS total
    FROM reactions
    GROUP BY user_id, reaction
)
SELECT user_id,
       reaction AS dominant_reaction,
       ROUND(cnt / total, 2) AS reaction_ratio
FROM counts
WHERE total >= 5
  AND cnt / total >= 0.6
ORDER BY reaction_ratio DESC, user_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY user_id, reaction` | Mỗi người, mỗi loại cảm xúc một dòng |
| `COUNT(*) AS cnt` | Số lần thả loại đó |
| `SUM(COUNT(*)) OVER (PARTITION BY user_id)` | Cộng các `COUNT(*)` của cùng một người, ra tổng số lần thả |
| `cnt / total >= 0.6` | Loại này chiếm từ 60% |
| `WHERE total >= 5` | Người đó thả ở ít nhất 5 bài |

Đọc thành lời: "Đếm số lần thả từng loại của mỗi người, chia cho tổng số lần của họ, giữ loại nào chiếm từ 60%."

### Câu lệnh chạy từng bước

**Bước 1. `GROUP BY`:** 13 lần thả gom thành 6 dòng (người, loại).

**Bước 2. `SUM(COUNT(*)) OVER`:** chạy **sau** khi gom nhóm, ghi tổng của từng người vào mỗi dòng.

**Bước 3. `WHERE`:** loại người 3 vì mới 3 bài, loại các dòng dưới 60%.

**Bước 4. `SELECT`:** làm tròn tỷ lệ.

Bảng `counts`:

| user_id | reaction | cnt | total | tỷ lệ |
| ---: | :--- | ---: | ---: | ---: |
| 1 | like | 4 | 5 | 0.80 |
| 1 | wow | 1 | 5 | 0.20 |
| 2 | like | 2 | 5 | 0.40 |
| 2 | wow | 2 | 5 | 0.40 |
| 2 | sad | 1 | 5 | 0.20 |
| 3 | love | 3 | 3 | 1.00 |

`SUM(COUNT(*)) OVER` trông lạ nhưng hợp lệ: `COUNT(*)` là hàm tổng hợp, tính lúc gom nhóm. `SUM ... OVER` là hàm cửa sổ, chạy sau đó, trên các dòng đã gom.

### Lỗi hay gặp

**1. Viết `SUM(COUNT(*))` không có `OVER`.** Hai hàm tổng hợp lồng nhau, báo lỗi.

**2. Lấy loại nhiều nhất rồi in luôn, quên kiểm tra 60%.** Người 2 lọt vào với 40%.
