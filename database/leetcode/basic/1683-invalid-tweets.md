# 1683. Invalid Tweets

> **Mức độ:** Easy · **Kiến thức:** `CHAR_LENGTH` · [Đề gốc trên LeetCode](https://leetcode.com/problems/invalid-tweets/)

## Đề bài

Bảng `Tweets` lưu các bài đăng trên một mạng xã hội:

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `tweet_id` | `INT` | Mã bài đăng, khóa chính |
| `content` | `VARCHAR` | Nội dung bài đăng |

Một bài đăng là **không hợp lệ** nếu nội dung dài **hơn 15 ký tự**.

**Yêu cầu:** tìm mã của các bài đăng không hợp lệ. Thứ tự kết quả tùy ý.

**Ví dụ:**

Bảng `Tweets`:

| tweet_id | content |
| ---: | :--- |
| 1 | Hello everyone |
| 2 | I love learning SQL |
| 3 | 123456789012345 |
| 4 | Tối nay ăn phở |

Kết quả cần in ra:

| tweet_id |
| ---: |
| 2 |

## Đáp án

```sql
SELECT tweet_id
FROM Tweets
WHERE CHAR_LENGTH(content) > 15;
```

## Giải thích

1. `CHAR_LENGTH(content)`: đếm số **ký tự** của nội dung. Dấu cách cũng tính là một ký tự.
2. `> 15`: đề nói "hơn 15", nên bài đúng 15 ký tự vẫn hợp lệ.

Áp vào ví dụ:

| Bài | Số ký tự | Kết luận |
| :---: | :---: | :--- |
| 1 | 14 | Hợp lệ |
| 2 | 19 | **Không hợp lệ, lấy** |
| 3 | 15 | Hợp lệ |
| 4 | 14 | Hợp lệ |

**Phân biệt `CHAR_LENGTH` và `LENGTH`:**

| Hàm | Đếm gì | `'pho'` | `'phở'` | `'Tối nay ăn phở'` |
| :--- | :--- | :---: | :---: | :---: |
| `CHAR_LENGTH` | Ký tự | 3 | 3 | 14 |
| `LENGTH` | Byte | 3 | 5 | 19 |

Chữ có dấu tiếng Việt tốn nhiều hơn 1 byte.

**Lỗi hay gặp:**

- Dùng `LENGTH`: bài 4 bị coi là quá dài, dù chỉ có 14 ký tự.
- Dùng `>= 15`: bài 3 bị lấy nhầm.
