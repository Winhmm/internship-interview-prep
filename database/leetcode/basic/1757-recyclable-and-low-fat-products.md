# 1757. Recyclable and Low Fat Products

> **Mức độ:** Easy · **Kiến thức:** `WHERE`, `AND` · [Đề gốc trên LeetCode](https://leetcode.com/problems/recyclable-and-low-fat-products/)

## Đề bài

Bảng `Products` lưu thông tin sản phẩm của một cửa hàng:

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm, khóa chính |
| `low_fats` | `ENUM('Y', 'N')` | `'Y'` là ít béo, `'N'` là không |
| `recyclable` | `ENUM('Y', 'N')` | `'Y'` là tái chế được, `'N'` là không |

**Yêu cầu:** tìm mã của các sản phẩm **vừa ít béo, vừa tái chế được**. Thứ tự kết quả tùy ý.

**Ví dụ:**

Bảng `Products`:

| product_id | low_fats | recyclable |
| ---: | :--- | :--- |
| 1 | Y | N |
| 2 | Y | Y |
| 3 | N | Y |
| 4 | Y | Y |
| 5 | N | N |

Kết quả cần in ra:

| product_id |
| ---: |
| 2 |
| 4 |

## Đáp án

```sql
SELECT product_id
FROM Products
WHERE low_fats = 'Y' AND recyclable = 'Y';
```

## Giải thích

1. `FROM Products`: lấy dữ liệu từ bảng `Products`.
2. `WHERE low_fats = 'Y' AND recyclable = 'Y'`: xét từng dòng, chỉ giữ dòng thỏa **cả hai** điều kiện. Đề nói "vừa ... vừa ..." nên phải nối bằng `AND`.
3. `SELECT product_id`: chỉ in cột mã sản phẩm, vì đề chỉ hỏi mã.

Áp vào ví dụ:

| Sản phẩm | Ít béo? | Tái chế được? | Kết luận |
| :---: | :---: | :---: | :--- |
| 1 | Có | Không | Loại |
| 2 | Có | Có | **Lấy** |
| 3 | Không | Có | Loại |
| 4 | Có | Có | **Lấy** |
| 5 | Không | Không | Loại |

**Lỗi hay gặp:** dùng `OR` thay cho `AND`. `OR` chỉ cần đúng một điều kiện, nên sản phẩm 1 và 3 cũng lọt vào kết quả.
