# 620. Not Boring Movies

> **Mức độ:** Easy · **Kiến thức:** `MOD`, `<>`, `ORDER BY ... DESC` · [Đề gốc trên LeetCode](https://leetcode.com/problems/not-boring-movies/)

## Đề bài

Bảng `Cinema` lưu các phim đang chiếu ở một rạp:

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã phim, khóa chính |
| `movie` | `VARCHAR` | Tên phim |
| `description` | `VARCHAR` | Mô tả, ví dụ `boring` là phim chán |
| `rating` | `FLOAT` | Điểm đánh giá, từ 0 tới 10 |

**Yêu cầu:** tìm các phim có mã là **số lẻ** và mô tả **không phải** `boring`. In đủ các cột, xếp theo điểm đánh giá **giảm dần**.

**Ví dụ:**

Bảng `Cinema`:

| id | movie | description | rating |
| ---: | :--- | :--- | :--- |
| 1 | Sky War | great 3D | 8.9 |
| 2 | Deep Sea | fiction | 8.5 |
| 3 | Slow Day | boring | 6.2 |
| 4 | Ice Land | fantasy | 8.6 |
| 5 | Card House | interesting | 9.1 |

Kết quả cần in ra:

| id | movie | description | rating |
| ---: | :--- | :--- | :--- |
| 5 | Card House | interesting | 9.1 |
| 1 | Sky War | great 3D | 8.9 |

## Đáp án

```sql
SELECT *
FROM Cinema
WHERE description <> 'boring' AND MOD(id, 2) = 1
ORDER BY rating DESC;
```

## Giải thích

1. `description <> 'boring'`: mô tả khác `boring`. Dấu `<>` nghĩa là "khác", giống hệt `!=`.
2. `MOD(id, 2) = 1`: `MOD(a, b)` trả về **số dư** khi chia `a` cho `b`. Số lẻ chia 2 dư 1, số chẵn chia 2 dư 0. Viết `id % 2 = 1` cũng được.
3. Hai điều kiện phải cùng đúng nên nối bằng `AND`.
4. `ORDER BY rating DESC`: xếp điểm từ cao xuống thấp.
5. `SELECT *`: dùng được ở đây vì đề yêu cầu in tất cả các cột.

Áp vào ví dụ:

| Mã | Mã lẻ? | Không chán? | Kết luận |
| :---: | :---: | :---: | :--- |
| 1 | Có | Có | **Lấy** |
| 2 | Không | Có | Loại |
| 3 | Có | Không | Loại |
| 4 | Không | Có | Loại |
| 5 | Có | Có | **Lấy**, điểm 9.1 cao hơn nên đứng trước |

**Lỗi hay gặp:**

- Quên `DESC`: mặc định là tăng dần, phim 1 sẽ đứng trước phim 5.
- Viết `boring` không có nháy đơn: SQL tưởng đó là tên cột và báo lỗi.
