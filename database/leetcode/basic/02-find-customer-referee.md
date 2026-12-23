# 584. Find Customer Referee

[Xem đề gốc trên LeetCode](https://leetcode.com/problems/find-customer-referee/)

## Đề bài

Bảng `Customer`:

| Cột | Ý nghĩa |
| :--- | :--- |
| `id` | Mã khách hàng, khóa chính |
| `name` | Tên khách hàng |
| `referee_id` | Mã người giới thiệu, `NULL` nếu không có ai |

Tìm tên các khách hàng không do khách có mã 2 giới thiệu, tính cả khách không do ai giới thiệu.

## Đáp án

```sql
SELECT name
FROM Customer
WHERE referee_id != 2 OR referee_id IS NULL;
```

## Giải thích

- `referee_id != 2` lấy những khách do người khác giới thiệu.
- So sánh `NULL != 2` không ra đúng mà ra "không biết" (`UNKNOWN`), còn `WHERE` chỉ giữ dòng nào đúng. Vì vậy phải thêm `OR referee_id IS NULL`, nếu không sẽ mất các khách không do ai giới thiệu.
- Kiểm tra `NULL` phải viết `IS NULL`, không viết `= NULL`.
