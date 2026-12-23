# 584. Find Customer Referee

> **Mức độ:** Easy · **Kiến thức:** `IS NULL`, `OR` · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-customer-referee/)

## Đề bài

Bảng `Customer` lưu khách hàng và người đã giới thiệu họ tới cửa hàng:

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã khách hàng, khóa chính |
| `name` | `VARCHAR` | Tên khách hàng |
| `referee_id` | `INT` | Mã của người giới thiệu, `NULL` nếu không có ai giới thiệu |

**Yêu cầu:** tìm tên các khách hàng **không** do khách có mã `2` giới thiệu. Khách không do ai giới thiệu cũng được tính. Thứ tự kết quả tùy ý.

**Ví dụ:**

Bảng `Customer`:

| id | name | referee_id |
| ---: | :--- | ---: |
| 1 | An | NULL |
| 2 | Bình | NULL |
| 3 | Chi | 2 |
| 4 | Dũng | 1 |
| 5 | Em | 2 |

Kết quả cần in ra:

| name |
| :--- |
| An |
| Bình |
| Dũng |

## Đáp án

```sql
SELECT name
FROM Customer
WHERE referee_id != 2 OR referee_id IS NULL;
```

## Giải thích

Đề muốn lấy hai nhóm khách, nên cần hai điều kiện nối bằng `OR`:

1. `referee_id != 2`: khách do **người khác** giới thiệu.
2. `referee_id IS NULL`: khách **không do ai** giới thiệu.

**Vì sao không thể bỏ điều kiện thứ hai?** `NULL` nghĩa là "không biết". Khi so sánh `NULL != 2`, SQL không trả lời đúng hay sai mà trả lời `UNKNOWN` (không biết). `WHERE` chỉ giữ những dòng trả lời **đúng**, nên dòng có `NULL` bị bỏ qua mà không báo lỗi.

Áp vào ví dụ:

| Khách | `referee_id` | `referee_id != 2` | `referee_id IS NULL` | Kết luận |
| :--- | :---: | :---: | :---: | :--- |
| An | `NULL` | Không biết | Đúng | **Lấy** |
| Bình | `NULL` | Không biết | Đúng | **Lấy** |
| Chi | 2 | Sai | Sai | Loại |
| Dũng | 1 | Đúng | Sai | **Lấy** |
| Em | 2 | Sai | Sai | Loại |

**Lỗi hay gặp:**

- Chỉ viết `referee_id != 2`: kết quả còn mỗi Dũng, mất An và Bình.
- Viết `referee_id = NULL`: luôn ra "không biết", không lấy được dòng nào. Phải viết `IS NULL`.
