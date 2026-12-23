# 595. Big Countries

> **Mức độ:** Easy · **Kiến thức:** `WHERE`, `OR`, `>=` · [Đề gốc trên LeetCode](https://leetcode.com/problems/big-countries/)

## Đề bài

Bảng `World` lưu thông tin các quốc gia:

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `name` | `VARCHAR` | Tên quốc gia, khóa chính |
| `continent` | `VARCHAR` | Châu lục |
| `area` | `INT` | Diện tích, tính bằng km² |
| `population` | `INT` | Dân số |
| `gdp` | `BIGINT` | Tổng sản phẩm quốc nội |

Một quốc gia được gọi là **lớn** nếu thỏa **ít nhất một** trong hai điều kiện:

- Diện tích từ 3.000.000 km² trở lên.
- Dân số từ 25.000.000 người trở lên.

**Yêu cầu:** tìm tên, dân số và diện tích của các quốc gia lớn. Thứ tự kết quả tùy ý.

**Ví dụ:**

Bảng `World`:

| name | continent | area | population | gdp |
| :--- | :--- | ---: | ---: | ---: |
| Alpha | Asia | 650000 | 25500100 | 20000000000 |
| Beta | Europe | 28000 | 2800000 | 13000000000 |
| Delta | Asia | 9000000 | 90000000 | 500000000000 |
| Gamma | Africa | 3000000 | 24999999 | 190000000000 |

Kết quả cần in ra:

| name | population | area |
| :--- | ---: | ---: |
| Alpha | 25500100 | 650000 |
| Delta | 90000000 | 9000000 |
| Gamma | 24999999 | 3000000 |

## Đáp án

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000 OR population >= 25000000;
```

## Giải thích

1. `area >= 3000000`: diện tích **từ** 3 triệu trở lên. Chữ "từ" gồm cả chính con số đó nên dùng `>=`, không dùng `>`.
2. `population >= 25000000`: dân số từ 25 triệu trở lên.
3. Đề nói "ít nhất một trong hai" nên nối bằng `OR`.
4. `SELECT name, population, area`: in đúng ba cột, đúng thứ tự đề yêu cầu.

Áp vào ví dụ:

| Quốc gia | Đủ diện tích? | Đủ dân số? | Kết luận |
| :--- | :---: | :---: | :--- |
| Alpha | Không | Có | **Lấy** |
| Beta | Không | Không | Loại |
| Delta | Có | Có | **Lấy**, vẫn chỉ in một dòng |
| Gamma | Có, đúng bằng 3.000.000 | Không | **Lấy** |

**Lỗi hay gặp:**

- Dùng `>` thay cho `>=`: Gamma bị loại nhầm.
- Dùng `AND` thay cho `OR`: chỉ còn Delta.
- Viết số có dấu chấm như `3.000.000`: SQL không hiểu, phải viết liền `3000000`.
