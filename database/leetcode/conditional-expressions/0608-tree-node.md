# 608. Tree Node

> **Mức độ:** Medium · **Kiến thức:** `CASE`, `IN`, `EXISTS`, `NOT EXISTS` · **Ôn lại:** [CASE, IF](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/tree-node/)

## 1. Đề bài

### Bối cảnh

Một cái cây được lưu trong bảng: mỗi nút ghi mã của **nút cha**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã nút, **khóa chính** |
| `p_id` | `INT` | Mã nút cha, `NULL` nếu là gốc |

### Yêu cầu

Phân loại từng nút: `Root` (gốc, không có cha), `Leaf` (lá, không có con), `Inner` (ở giữa: có cha và có con).

### Ví dụ

**Bảng `Tree`:**

| id | p_id |
| ---: | ---: |
| 1 | `NULL` |
| 2 | 1 |
| 3 | 1 |
| 4 | 2 |
| 5 | 2 |

**Kết quả cần in ra:**

| id | type |
| ---: | :--- |
| 1 | Root |
| 2 | Inner |
| 3 | Leaf |
| 4 | Leaf |
| 5 | Leaf |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Tree;
CREATE TABLE Tree (id INT PRIMARY KEY, p_id INT);

INSERT INTO Tree VALUES (1, NULL), (2, 1), (3, 1), (4, 2), (5, 2);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `4, 2` nghĩa là "nút 4 có cha là nút 2".

Làm sao biết một nút **có con**? Khi mã của nó xuất hiện ở cột `p_id` của ai đó.

Hỏi theo thứ tự:

1. Không có cha? Là gốc.
2. Có con? Là nút giữa.
3. Còn lại: lá.

## 3. Đáp án

```sql
SELECT id,
       CASE
           WHEN p_id IS NULL THEN 'Root'
           WHEN id IN (SELECT p_id FROM Tree) THEN 'Inner'
           ELSE 'Leaf'
       END AS type
FROM Tree;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `WHEN p_id IS NULL THEN 'Root'` | Không có cha: là gốc |
| `WHEN id IN (SELECT p_id FROM Tree) THEN 'Inner'` | Mã của nút xuất hiện trong cột cha của ai đó, tức là có con |
| `ELSE 'Leaf'` | Còn lại: có cha mà không có con |
| `END AS type` | Kết thúc `CASE` và đặt tên cột |

Đọc thành lời: "Không có cha thì là gốc, có con thì là nút giữa, còn lại là lá."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Tree`:** 5 nút.

**Bước 2. Truy vấn con:** danh sách các nút đang làm cha là `NULL, 1, 1, 2, 2`.

**Bước 3. `CASE`:** với từng nút, hỏi lần lượt từ trên xuống, dừng ở câu đúng đầu tiên.

**Bước 4. `SELECT`:** in mã và loại.

```mermaid
graph TD
    1((1 gốc)) --> 2((2 giữa))
    1 --> 3((3 lá))
    2 --> 4((4 lá))
    2 --> 5((5 lá))
```

`CASE` dừng ở nhánh **đầu tiên** đúng. Nút 1 vừa không có cha vừa có con, nhưng đã dừng ở `Root`.

Danh sách `p_id` là `NULL, 1, 1, 2, 2`. `IN` với danh sách có `NULL` vẫn tìm thấy 1 và 2 bình thường.

### Cách 2: dùng `EXISTS`

```sql
SELECT t.id,
       CASE
           WHEN t.p_id IS NULL THEN 'Root'
           WHEN EXISTS (SELECT 1 FROM Tree AS c WHERE c.p_id = t.id) THEN 'Inner'
           ELSE 'Leaf'
       END AS type
FROM Tree AS t;
```

Cùng một bảng được dùng hai lần với hai vai: `t` là **nút đang xét**, `c` (child) là **nút con** cần tìm.

| Đoạn | Làm gì |
| :--- | :--- |
| `WHERE c.p_id = t.id` | Tìm những nút nhận nút đang xét làm cha, tức là các con của nó |
| `EXISTS (...)` | Đúng khi tìm thấy **ít nhất một** con |
| `SELECT 1` | Chỉ cần biết có dòng hay không, nên chọn gì cũng được |

Đọc thành lời: "Không có cha thì là gốc. Tồn tại một nút con thì là nút giữa. Còn lại là lá."

### Cách 3: dùng `NOT EXISTS`

```sql
SELECT t.id,
       CASE
           WHEN t.p_id IS NULL THEN 'Root'
           WHEN NOT EXISTS (SELECT 1 FROM Tree AS c WHERE c.p_id = t.id) THEN 'Leaf'
           ELSE 'Inner'
       END AS type
FROM Tree AS t;
```

Truy vấn con giữ nguyên, chỉ **đảo câu hỏi**: thay vì "có con không?" thì hỏi "không có con phải không?". Vì vậy `Leaf` lên trước, còn `Inner` xuống `ELSE`.

Hai cách xét từng nút như sau:

| Nút | `p_id` | Các con tìm được | `EXISTS` | `NOT EXISTS` | Kết quả |
| ---: | ---: | :--- | :---: | :---: | :--- |
| 1 | `NULL` | Không cần tìm, đã dừng ở nhánh đầu | | | Root |
| 2 | 1 | 4, 5 | Đúng | Sai | Inner |
| 3 | 1 | Không có | Sai | Đúng | Leaf |
| 4 | 2 | Không có | Sai | Đúng | Leaf |
| 5 | 2 | Không có | Sai | Đúng | Leaf |

**So với `NOT IN`:** `NOT EXISTS` không bị bẫy `NULL`. Dòng của nút gốc có `p_id` là `NULL` thì `NULL = t.id` không đúng, nên dòng đó chỉ bị bỏ qua, không làm hỏng cả kết quả. Vì vậy ở đây không phải thêm `WHERE p_id IS NOT NULL` như khi dùng `NOT IN`.

### Lỗi hay gặp

**1. Đảo cách hỏi thành `NOT IN`:** `WHEN id NOT IN (SELECT p_id FROM Tree) THEN 'Leaf'`. Danh sách có `NULL` nên `NOT IN` **không bao giờ đúng**: không nút nào là lá. Đây là bẫy chính của bài. Phải thêm `WHERE p_id IS NOT NULL`.

**2. Đặt nhánh "có con" lên đầu.** Nút gốc bị gọi là `Inner`.

**3. Viết ngược điều kiện nối:** `WHERE c.id = t.p_id`. Câu này hỏi "nút này có **cha** không?" chứ không phải "có con không?". Mọi nút trừ gốc đều có cha, nên nút 3, 4, 5 bị gọi nhầm là `Inner`.

**4. Quên đặt tên bảng trong truy vấn con:** `EXISTS (SELECT 1 FROM Tree WHERE p_id = id)`. MySQL hiểu cả `p_id` và `id` đều của bảng **bên trong**, tức là tìm nút tự làm cha của chính mình. Không có nút nào như vậy, nên nút 2 bị gọi nhầm là `Leaf`. Câu lệnh không báo lỗi.
