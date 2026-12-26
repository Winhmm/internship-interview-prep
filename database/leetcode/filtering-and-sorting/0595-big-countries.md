# 595. Big Countries

> **Mức độ:** Easy · **Kiến thức:** `WHERE`, `OR`, `>=` · **Ôn lại:** [WHERE, ORDER BY](../../sql/01-fundamentals.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/big-countries/)

## 1. Đề bài

### Bối cảnh

Bảng `World` lưu thông tin các quốc gia: thuộc châu lục nào, rộng bao nhiêu, có bao nhiêu người.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `name` | `VARCHAR` (chữ) | Tên quốc gia. Là **khóa chính**, không trùng nhau |
| `continent` | `VARCHAR` | Châu lục |
| `area` | `INT` (số nguyên) | Diện tích, tính bằng km² |
| `population` | `INT` | Dân số |
| `gdp` | `BIGINT` (số nguyên rất lớn) | Tổng sản phẩm quốc nội |

### Yêu cầu

Một quốc gia được gọi là **lớn** nếu thỏa **ít nhất một** trong hai điều kiện:

- Diện tích từ 3.000.000 km² **trở lên**.
- Dân số từ 25.000.000 người **trở lên**.

Tìm **tên, dân số và diện tích** của các quốc gia lớn. In theo thứ tự nào cũng được.

### Ví dụ

Tên các nước dưới đây là tên đặt ra:

**Dữ liệu trong bảng `World`:**

| name | continent | area | population | gdp |
| :--- | :--- | ---: | ---: | ---: |
| Alpha | Asia | 650000 | 25500100 | 20000000000 |
| Beta | Europe | 28000 | 2800000 | 13000000000 |
| Delta | Asia | 9000000 | 90000000 | 500000000000 |
| Gamma | Africa | 3000000 | 24999999 | 190000000000 |

**Kết quả cần in ra:**

| name | population | area |
| :--- | ---: | ---: |
| Alpha | 25500100 | 650000 |
| Delta | 90000000 | 9000000 |
| Gamma | 24999999 | 3000000 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS World;
CREATE TABLE World (
    name VARCHAR(50) PRIMARY KEY,
    continent VARCHAR(50),
    area INT,
    population INT,
    gdp BIGINT
);

INSERT INTO World (name, continent, area, population, gdp) VALUES
('Alpha', 'Asia', 650000, 25500100, 20000000000),
('Beta', 'Europe', 28000, 2800000, 13000000000),
('Delta', 'Asia', 9000000, 90000000, 500000000000),
('Gamma', 'Africa', 3000000, 24999999, 190000000000);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng đầu tiên nghĩa là "Nước Alpha ở châu Á, rộng 650.000 km², có 25.500.100 người".

**Hai chữ cần chú ý trong đề:**

- **"Ít nhất một trong hai"**: rộng cũng được, đông cũng được, không cần cả hai. Đây là `OR` (hoặc).
- **"Từ ... trở lên"**: gồm cả chính con số đó. Nước rộng **đúng** 3.000.000 km² vẫn được tính. Đây là `>=` (lớn hơn hoặc bằng).

**Thông tin thừa:** bảng có cột `continent` và `gdp`, nhưng đề không hỏi tới. Không phải cột nào trong bảng cũng cần dùng.

**Dịch từng phần của đề sang SQL:**

| Đề nói | SQL viết |
| :--- | :--- |
| Tên, dân số, diện tích | `SELECT name, population, area` |
| Trong bảng `World` | `FROM World` |
| Diện tích từ 3.000.000 trở lên | `area >= 3000000` |
| Dân số từ 25.000.000 trở lên | `population >= 25000000` |
| Ít nhất một trong hai | `OR` |

## 3. Đáp án

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000 OR population >= 25000000;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Từ | Nghĩa |
| :--- | :--- |
| `SELECT name, population, area` | In ba cột này, theo đúng thứ tự viết. Các cột cách nhau bằng dấu phẩy |
| `FROM World` | Lấy dữ liệu từ bảng `World` |
| `WHERE` | Điều kiện để giữ lại một dòng |
| `>=` | Lớn hơn hoặc bằng |
| `OR` | Hoặc: chỉ cần **một** điều kiện đúng là giữ |

Số trong SQL viết **liền nhau**, không có dấu chấm hay dấu phẩy ngăn cách, và không đặt trong nháy.

Đọc thành lời: "Lấy tên, dân số và diện tích của những nước đủ rộng hoặc đủ đông dân."

### Câu lệnh chạy từng bước

**Bước 1. `FROM World`:** mở bảng, có 4 dòng.

**Bước 2. `WHERE`:** xét từng dòng:

| Quốc gia | Đủ diện tích? | Đủ dân số? | Kết luận |
| :--- | :--- | :--- | :--- |
| Alpha | Không (650.000) | Có (25.500.100) | **Giữ** |
| Beta | Không (28.000) | Không (2.800.000) | Loại |
| Delta | Có (9.000.000) | Có (90.000.000) | **Giữ** |
| Gamma | Có (đúng bằng 3.000.000) | Không (24.999.999) | **Giữ** |

Delta đúng cả hai điều kiện nhưng vẫn chỉ in **một** dòng. `WHERE` chỉ quyết định giữ hay bỏ một dòng, không nhân dòng đó lên.

**Bước 3. `SELECT name, population, area`:** in ba cột của ba dòng còn lại.

### Lỗi hay gặp

**1. Dùng `>` thay cho `>=`.** Gamma rộng đúng 3.000.000 km² nên bị loại nhầm:

| name | population | area |
| :--- | ---: | ---: |
| Alpha | 25500100 | 650000 |
| Delta | 90000000 | 9000000 |

**2. Dùng `AND` thay cho `OR`.** Khi đó phải vừa rộng vừa đông, chỉ còn Delta:

| name | population | area |
| :--- | ---: | ---: |
| Delta | 90000000 | 9000000 |

**3. Viết `3.000.000`.** SQL không hiểu và báo lỗi. Phải viết `3000000`. Đếm lại cho đủ 6 số 0.
