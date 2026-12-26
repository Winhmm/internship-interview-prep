# 3482. Analyze Organization Hierarchy

> **Mức độ:** Hard · **Kiến thức:** CTE đệ quy, đi cây từ trên xuống · **Ôn lại:** [CTE đệ quy](../../sql/11-common-table-expressions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/analyze-organization-hierarchy/)

## 1. Đề bài

### Bối cảnh

Bảng `Employees` ghi mỗi nhân viên báo cáo cho ai. Giám đốc đứng trên cùng nên không báo cáo cho ai cả. Ghép lại, cả công ty thành một **cây**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `employee_id` | `INT` | Mã nhân viên, không trùng nhau |
| `employee_name` | `VARCHAR` | Tên |
| `manager_id` | `INT` | Mã người quản lý, `NULL` với giám đốc |
| `salary` | `INT` | Lương |
| `department` | `VARCHAR` | Phòng ban |

### Yêu cầu

Với **mỗi** nhân viên, tính:

- `level`: cấp bậc. Giám đốc là 1, người báo cáo thẳng cho giám đốc là 2, cứ thế tiếp.
- `team_size`: số người dưới quyền, tính **cả gián tiếp** (cấp dưới của cấp dưới).
- `budget`: tổng lương của mọi người dưới quyền **cộng lương của chính mình**.

Xếp theo `level` tăng, `budget` giảm, rồi tên tăng.

### Ví dụ

**Bảng `Employees`:**

| employee_id | employee_name | manager_id | salary | department |
| ---: | :--- | ---: | ---: | :--- |
| 1 | An | `NULL` | 1000 | Ban giám đốc |
| 2 | Bình | 1 | 800 | Bán hàng |
| 3 | Chi | 1 | 700 | Kỹ thuật |
| 4 | Dũng | 2 | 400 | Bán hàng |
| 5 | Em | 2 | 300 | Bán hàng |
| 6 | Giang | 4 | 200 | Bán hàng |

**Kết quả cần in ra:**

| employee_id | employee_name | level | team_size | budget |
| ---: | :--- | ---: | ---: | ---: |
| 1 | An | 1 | 5 | 3400 |
| 2 | Bình | 2 | 3 | 1700 |
| 3 | Chi | 2 | 0 | 700 |
| 4 | Dũng | 3 | 1 | 600 |
| 5 | Em | 3 | 0 | 300 |
| 6 | Giang | 4 | 0 | 200 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employees;
CREATE TABLE Employees (employee_id INT PRIMARY KEY, employee_name VARCHAR(30), manager_id INT, salary INT, department VARCHAR(20));

INSERT INTO Employees VALUES
(1, 'An', NULL, 1000, 'Ban giám đốc'),
(2, 'Bình', 1, 800, 'Bán hàng'), (3, 'Chi', 1, 700, 'Kỹ thuật'),
(4, 'Dũng', 2, 400, 'Bán hàng'), (5, 'Em', 2, 300, 'Bán hàng'),
(6, 'Giang', 4, 200, 'Bán hàng');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `4, Dũng, 2, 400, Bán hàng` nghĩa là "Dũng có mã 4, báo cáo cho người mã 2 (Bình), lương 400".

Vẽ cây ra trước:

```mermaid
flowchart TD
    A["An, 1000<br/>cấp 1"] --> B["Bình, 800<br/>cấp 2"]
    A --> C["Chi, 700<br/>cấp 2"]
    B --> D["Dũng, 400<br/>cấp 3"]
    B --> E["Em, 300<br/>cấp 3"]
    D --> G["Giang, 200<br/>cấp 4"]
```

Lấy Bình làm ví dụ. Dưới quyền Bình có Dũng, Em, và cả Giang (cấp dưới của Dũng): **3 người**. Ngân sách: 800 + 400 + 300 + 200 = **1700**.

Cái khó: không biết cây **sâu bao nhiêu tầng**. Nối bảng với chính nó một lần chỉ xuống được một tầng. Công cụ để đi tới hết cây là **CTE đệ quy**: một truy vấn dùng chính kết quả của mình làm đầu vào cho lượt sau, cho tới khi không còn gì mới.

Ta đi cây hai lần:

1. Lần một, từ giám đốc đi xuống, vừa đi vừa đếm tầng. Ra `level`.
2. Lần hai, từ **mỗi** người đi xuống, ghi lại ai nằm trong đội của ai. Ra `team_size` và `budget`.

## 3. Đáp án

```sql
WITH RECURSIVE levels AS (
    SELECT employee_id, employee_name, 1 AS level
    FROM Employees
    WHERE manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, e.employee_name, l.level + 1
    FROM levels AS l
    JOIN Employees AS e ON e.manager_id = l.employee_id
),
team AS (
    SELECT employee_id AS boss_id, employee_id AS member_id, salary
    FROM Employees
    UNION ALL
    SELECT t.boss_id, e.employee_id, e.salary
    FROM team AS t
    JOIN Employees AS e ON e.manager_id = t.member_id
)
SELECT l.employee_id,
       l.employee_name,
       l.level,
       COUNT(*) - 1 AS team_size,
       SUM(t.salary) AS budget
FROM levels AS l
JOIN team AS t ON t.boss_id = l.employee_id
GROUP BY l.employee_id, l.employee_name, l.level
ORDER BY l.level, budget DESC, l.employee_name;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `WITH RECURSIVE` | Báo rằng có CTE tự gọi lại chính nó |
| Phần trên `UNION ALL` | Điểm xuất phát, chỉ chạy một lần |
| Phần dưới `UNION ALL` | Chạy lặp lại, mỗi lượt dùng những dòng lượt trước vừa tạo ra |
| `e.manager_id = l.employee_id` | Tìm những người báo cáo cho người vừa tìm được |
| `level + 1` | Xuống một tầng thì cộng thêm 1 |
| Bảng `team` | Mỗi dòng nghĩa là "`member_id` nằm trong đội của `boss_id`" |
| `COUNT(*) - 1` | Số người trong đội, trừ đi chính mình |
| `SUM(t.salary)` | Tổng lương cả đội, có cả mình |

Đọc thành lời: "Đi cây từ giám đốc xuống để biết cấp bậc, đi từ từng người xuống để biết đội của họ, rồi đếm và cộng lương."

### Câu lệnh chạy từng bước

**Bước 1. CTE `levels`:** bắt đầu với An (cấp 1), lượt 2 tìm ra Bình và Chi, lượt 3 ra Dũng và Em, lượt 4 ra Giang, lượt 5 không còn ai nên dừng.

**Bước 2. CTE `team`:** bắt đầu với 6 dòng "ai cũng ở trong đội của chính mình", rồi mỗi lượt thêm cấp dưới.

**Bước 3. `JOIN team`:** mỗi người ghép với mọi thành viên trong đội của họ.

**Bước 4. `GROUP BY`:** gom về mỗi người một dòng, đếm và cộng.

**Bước 5. `ORDER BY`:** xếp theo ba cột.

Các dòng của `team` thuộc về Bình (`boss_id = 2`):

| lượt | boss_id | member_id | tên | salary |
| ---: | ---: | ---: | :--- | ---: |
| 1 | 2 | 2 | Bình | 800 |
| 2 | 2 | 4 | Dũng | 400 |
| 2 | 2 | 5 | Em | 300 |
| 3 | 2 | 6 | Giang | 200 |

4 dòng, trừ chính Bình còn 3 người. Tổng lương 1700. Khớp với cách tính tay ở trên.

Vì sao cho mỗi người vào đội của chính mình? Để `SUM(salary)` có sẵn lương của họ, và để người không có cấp dưới vẫn còn một dòng, không bị mất khi `JOIN`.

Chưa quen với CTE đệ quy thì đọc thêm [bài CTE](../../sql/11-common-table-expressions.md).

### Lỗi hay gặp

**1. Chỉ đếm cấp dưới trực tiếp.** `GROUP BY manager_id` cho Bình 2 người, thiếu Giang.

**2. Quên trừ 1 ở `team_size`.** Người không có cấp dưới sẽ ra 1 thay vì 0.

**3. Quên chữ `RECURSIVE`.** MySQL báo không có bảng `levels`.

