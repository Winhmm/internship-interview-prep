# 1757. Recyclable and Low Fat Products

[Xem đề gốc trên LeetCode](https://leetcode.com/problems/recyclable-and-low-fat-products/)

## Đề bài

Bảng `Products`:

| Cột | Ý nghĩa |
| :--- | :--- |
| `product_id` | Mã sản phẩm, khóa chính |
| `low_fats` | `'Y'` là ít béo, `'N'` là không |
| `recyclable` | `'Y'` là tái chế được, `'N'` là không |

Tìm mã các sản phẩm vừa ít béo, vừa tái chế được.

## Đáp án

```sql
SELECT product_id
FROM Products
WHERE low_fats = 'Y' AND recyclable = 'Y';
```

## Giải thích

- "Vừa ... vừa ..." nghĩa là cả hai điều kiện phải đúng, nên dùng `AND`.
- Dùng `OR` là sai: sản phẩm chỉ ít béo hoặc chỉ tái chế được cũng lọt vào.
