# 1148. Article Views I

> **Mức độ:** Easy · **Kiến thức:** `DISTINCT`, so sánh hai cột, `ORDER BY` · [Đề gốc trên LeetCode](https://leetcode.com/problems/article-views-i/)

## Đề bài

Bảng `Views` lưu lượt xem bài viết. Mỗi dòng nghĩa là một người đã xem một bài viết vào một ngày:

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `article_id` | `INT` | Mã bài viết |
| `author_id` | `INT` | Mã tác giả của bài viết |
| `viewer_id` | `INT` | Mã người xem |
| `view_date` | `DATE` | Ngày xem |

Bảng không có khóa chính nên có thể có dòng trùng nhau. Nếu `author_id` và `viewer_id` bằng nhau thì đó là cùng một người.

**Yêu cầu:** tìm mã của những tác giả đã tự xem **ít nhất một** bài viết của chính mình. Cột kết quả đặt tên là `id`, xếp **tăng dần**.

**Ví dụ:**

Bảng `Views`:

| article_id | author_id | viewer_id | view_date |
| ---: | ---: | ---: | :--- |
| 1 | 7 | 3 | 2024-05-01 |
| 2 | 7 | 7 | 2024-05-01 |
| 2 | 7 | 7 | 2024-05-02 |
| 3 | 4 | 4 | 2024-05-03 |
| 4 | 5 | 6 | 2024-05-03 |

Kết quả cần in ra:

| id |
| ---: |
| 4 |
| 7 |

## Đáp án

```sql
SELECT
    DISTINCT author_id AS id
FROM Views
WHERE author_id = viewer_id
ORDER BY author_id;
```

## Giải thích

1. `WHERE author_id = viewer_id`: giữ những dòng mà người xem cũng là tác giả. Điều kiện này so sánh **hai cột trong cùng một dòng** với nhau, không phải so với một con số.
2. `DISTINCT`: một tác giả có thể tự xem nhiều lần, mỗi người chỉ cần in một lần.
3. `AS id`: đặt lại tên cột đúng như đề yêu cầu.
4. `ORDER BY author_id`: xếp tăng dần. Tăng dần là mặc định nên không cần ghi `ASC`.

Áp vào ví dụ:

| Bài viết | Tác giả | Người xem | Kết luận |
| :---: | :---: | :---: | :--- |
| 1 | 7 | 3 | Loại, người khác xem |
| 2 | 7 | 7 | **Lấy** |
| 2 | 7 | 7 | Trùng tác giả 7, `DISTINCT` bỏ bớt |
| 3 | 4 | 4 | **Lấy** |
| 4 | 5 | 6 | Loại, người khác xem |

**Lỗi hay gặp:**

- Quên `DISTINCT`: số 7 bị in hai lần.
- Quên `AS id`: tên cột không khớp với đề.
- Quên `ORDER BY`: thứ tự kết quả không được bảo đảm.
