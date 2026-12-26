# 3475. DNA Pattern Recognition

> **Mức độ:** Medium · **Kiến thức:** `LIKE`, kết quả so sánh là 1 hoặc 0 · **Ôn lại:** [LIKE](../../sql/02-data-manipulation.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/dna-pattern-recognition/)

## 1. Đề bài

### Bối cảnh

Nhà sinh học lưu các chuỗi DNA, mỗi chuỗi là một dãy chữ `A`, `T`, `G`, `C`. Họ muốn đánh dấu chuỗi nào có những **đoạn mẫu** quen thuộc.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `sample_id` | `INT` | Mã mẫu, không trùng nhau |
| `dna_sequence` | `VARCHAR` | Chuỗi DNA |
| `species` | `VARCHAR` | Loài |

### Yêu cầu

In mọi cột có sẵn và thêm bốn cột, giá trị là 1 nếu có, 0 nếu không:

- `has_start`: **bắt đầu** bằng `ATG`.
- `has_stop`: **kết thúc** bằng `TAA`, `TAG` hoặc `TGA`.
- `has_atat`: **chứa** `ATAT`.
- `has_ggg`: chứa **từ 3 chữ `G` liền nhau** trở lên.

Xếp theo `sample_id`.

### Ví dụ

**Bảng `Samples`:**

| sample_id | dna_sequence | species |
| ---: | :--- | :--- |
| 1 | ATGCTAGCTAGCTAA | Human |
| 2 | GGGTCAATCATC | Human |
| 3 | ATATATCGTAGCTA | Human |
| 4 | ATGGGGTCATCATAA | Mouse |

**Kết quả cần in ra:**

| sample_id | dna_sequence | species | has_start | has_stop | has_atat | has_ggg |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: |
| 1 | ATGCTAGCTAGCTAA | Human | 1 | 1 | 0 | 0 |
| 2 | GGGTCAATCATC | Human | 0 | 0 | 0 | 1 |
| 3 | ATATATCGTAGCTA | Human | 0 | 0 | 1 | 0 |
| 4 | ATGGGGTCATCATAA | Mouse | 1 | 1 | 0 | 1 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Samples;
CREATE TABLE Samples (sample_id INT PRIMARY KEY, dna_sequence VARCHAR(50), species VARCHAR(20));

INSERT INTO Samples VALUES (1, 'ATGCTAGCTAGCTAA', 'Human'), (2, 'GGGTCAATCATC', 'Human'), (3, 'ATATATCGTAGCTA', 'Human'), (4, 'ATGGGGTCATCATAA', 'Mouse');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, GGGTCAATCATC, Human` nghĩa là "mẫu số 2 lấy từ người, chuỗi DNA là GGGTCAATCATC". Chuỗi này mở đầu bằng ba chữ G.

Không cần biết gì về sinh học. Đây là bốn câu hỏi về **vị trí** của một đoạn chữ, và `LIKE` trả lời được cả bốn nhờ chỗ đặt dấu `%`:

| Câu hỏi | Mẫu `LIKE` |
| :--- | :--- |
| Bắt đầu bằng | `'ATG%'` |
| Kết thúc bằng | `'%TAA'` |
| Có chứa | `'%ATAT%'` |

"Từ 3 chữ G liền nhau trở lên" thì sao? Chuỗi có 4 chữ G liền nhau chắc chắn có chứa 3 chữ G liền nhau. Vì vậy chỉ cần tìm `GGG`.

## 3. Đáp án

```sql
SELECT sample_id,
       dna_sequence,
       species,
       dna_sequence LIKE 'ATG%' AS has_start,
       (dna_sequence LIKE '%TAA' OR dna_sequence LIKE '%TAG' OR dna_sequence LIKE '%TGA') AS has_stop,
       dna_sequence LIKE '%ATAT%' AS has_atat,
       dna_sequence LIKE '%GGG%' AS has_ggg
FROM Samples
ORDER BY sample_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `LIKE 'ATG%'` | Mở đầu là `ATG`, sau đó là gì cũng được |
| `LIKE '%TAA' OR LIKE '%TAG' OR LIKE '%TGA'` | Kết thúc bằng một trong ba đuôi |
| `LIKE '%ATAT%'` | Có `ATAT` ở bất cứ đâu |
| `... AS has_start` | Kết quả của phép so sánh được in ra như một cột |

Đọc thành lời: "In mọi mẫu, kèm bốn câu trả lời có hay không cho bốn đoạn mẫu."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Samples`:** 4 mẫu, không lọc bỏ mẫu nào.

**Bước 2. `SELECT`:** với từng mẫu, tính bốn phép so sánh.

**Bước 3. `ORDER BY sample_id`:** xếp theo mã.

Trong MySQL, một phép so sánh đứng một mình là một **con số**: đúng là 1, sai là 0. Nhờ vậy không cần viết `CASE WHEN ... THEN 1 ELSE 0 END`. Ở PostgreSQL thì nó ra `true`, `false`, và phải tự đổi sang số.

**Viết gọn `has_stop` bằng regex:** `dna_sequence REGEXP '(TAA|TAG|TGA)$'`. Dấu `$` là "kết thúc chuỗi".

### Lỗi hay gặp

**1. Đặt điều kiện vào `WHERE`.** Đề không bảo bỏ mẫu nào, chỉ bảo **đánh dấu**.

**2. Viết `LIKE '%TAA%'` cho đuôi.** Mẫu có `TAA` nằm ở giữa cũng bị tính là kết thúc.

**3. Quên lặp lại tên cột sau `OR`.** `dna_sequence LIKE '%TAA' OR '%TAG'` không báo lỗi: MySQL đổi `'%TAG'` thành số 0, tức là sai, nên mẫu kết thúc bằng `TAG` bị bỏ sót.

