# 595. Big Countries

[Xem đề gốc trên LeetCode](https://leetcode.com/problems/big-countries/)

## Đề bài

Bảng `World`:

| Cột | Ý nghĩa |
| :--- | :--- |
| `name` | Tên nước, khóa chính |
| `continent` | Châu lục |
| `area` | Diện tích (km²) |
| `population` | Dân số |
| `gdp` | Tổng sản phẩm quốc nội |

Một nước là "lớn" nếu diện tích từ 3.000.000 km² trở lên, hoặc dân số từ 25.000.000 người trở lên. Tìm tên, dân số và diện tích của các nước lớn.

## Đáp án

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000 OR population >= 25000000;
```

## Giải thích

- Chỉ cần thỏa một trong hai điều kiện nên dùng `OR`. Nước thỏa cả hai vẫn chỉ hiện một dòng.
- "Từ ... trở lên" gồm cả chính con số đó, nên dùng `>=`, không dùng `>`.
