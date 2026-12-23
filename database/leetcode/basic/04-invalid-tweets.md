# 1683. Invalid Tweets

[Xem đề gốc trên LeetCode](https://leetcode.com/problems/invalid-tweets/)

## Đề bài

Bảng `Tweets`:

| Cột | Ý nghĩa |
| :--- | :--- |
| `tweet_id` | Mã bài đăng, khóa chính |
| `content` | Nội dung bài đăng |

Bài đăng không hợp lệ nếu nội dung dài hơn 15 ký tự. Tìm mã các bài đăng không hợp lệ.

## Đáp án

```sql
SELECT tweet_id
FROM Tweets
WHERE CHAR_LENGTH(content) > 15;
```

## Giải thích

- `CHAR_LENGTH` đếm số **ký tự**, tính cả dấu cách.
- `LENGTH` đếm số **byte**, chữ có dấu tốn nhiều hơn 1 byte: `'phở'` có 3 ký tự nhưng 5 byte. Đề hỏi ký tự nên dùng `CHAR_LENGTH`.
- "Hơn 15" là `> 15`, đúng 15 ký tự vẫn hợp lệ.
