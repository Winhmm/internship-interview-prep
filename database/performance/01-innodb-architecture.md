# Bài 1: Chuyện gì xảy ra bên trong khi bạn bấm Enter? (InnoDB Architecture)

> **Database · Hiệu năng · Bài 1/5**
>
> Cùng một câu `SELECT`, lần đầu 800 ms, lần sau 40 ms. Máy chủ 64 GB RAM mà MySQL chỉ dùng 128 MB. `UPDATE` xong mất điện mà dữ liệu vẫn còn. Ba chuyện tưởng không liên quan, cùng một lời giải: cách MySQL dùng bộ nhớ và đĩa.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể lại đường đi của một câu `SELECT` và một câu `UPDATE`
- [x] Hiểu buffer pool, và đo xem nó có đủ lớn không
- [x] Biết trang 16 KB là gì, vì sao dòng nhỏ thì nhanh
- [x] Phân biệt redo log, undo log, binary log
- [x] Chỉnh vài thông số quan trọng nhất

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bên trong MySQL))
    Tầng trên
      Kết nối
      Phân tích câu lệnh
      Optimizer
    InnoDB trong bộ nhớ
      Buffer pool
      Log buffer
    InnoDB trên đĩa
      File dữ liệu
      Redo log
      Undo log
    Ngoài InnoDB
      Binary log
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Vẽ lại hình ở mục 2 bằng tay, không nhìn. Vẽ được là hiểu được hai phần ba câu hỏi về tốc độ.
> 2. Khi dạy, dùng cái bàn học và kệ sách. Bàn nhỏ nhưng với tay là tới, kệ lớn nhưng phải đứng dậy.
> 3. Đo trên máy bạn bằng các câu ở mục 3, đừng chỉ đọc con số trong bài.

> [!NOTE]
> **Kiến thức cần có trước:** [Index](../sql/07-indexes.md), [ACID](../sql/09-acid.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [MySQL gồm hai tầng](#1-mysql-gồm-hai-tầng)
2. [Buffer pool: cái bàn](#2-buffer-pool-cái-bàn)
3. [Trang 16 KB](#3-trang-16-kb)
4. [Ghi: sửa trên bàn, ghi sổ, cất sau](#4-ghi-sửa-trên-bàn-ghi-sổ-cất-sau)
5. [Ba loại log, đừng lẫn](#5-ba-loại-log-đừng-lẫn)
6. [Vài thông số đáng chỉnh](#6-vài-thông-số-đáng-chỉnh)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Văn phòng luật sư Bách có một nhà kho đầy hồ sơ ở tầng hầm, và **một cái bàn lớn** trên phòng làm việc.

Khách hỏi hồ sơ số 512. Cô Vy xuống hầm, ôm lên cả **kẹp giấy** chứa hồ sơ từ 500 tới 520, vì đằng nào cũng xuống. Để lên bàn. Lát sau khách hỏi số 515: nó đã ở trên bàn rồi, năm giây.

Bàn đầy, cô cất bớt những kẹp **lâu không ai đụng** xuống hầm.

Khách sửa hồ sơ 512. Cô Vy sửa ngay **trên bàn**, chưa đem xuống hầm. Lỡ cháy phòng thì sao? Nên trước đó cô ghi một dòng vào **cuốn sổ chống cháy** đặt ngay cửa: "512, đổi địa chỉ thành...". Ghi một dòng vào sổ nhanh hơn nhiều so với xuống hầm tìm đúng ngăn. Cuối ngày rảnh, cô mới mang các kẹp đã sửa xuống cất.

Anh Bách mua cái bàn to gấp bốn. Cô Vy gần như không phải xuống hầm nữa.

![Bàn làm việc, tầng hầm, và cuốn sổ chống cháy ở cửa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/01-story.png)

Đối chiếu sang MySQL:

- Tầng hầm là **đĩa**. Cái bàn là **buffer pool** trong bộ nhớ. Cái kẹp giấy là **trang 16 KB**.
- Cất kẹp lâu không dùng là thuật toán **LRU**.
- Kẹp đã sửa mà chưa cất là **trang bẩn** (dirty page).
- Cuốn sổ chống cháy là **redo log**.
- Mua bàn to hơn là tăng `innodb_buffer_pool_size`, cách tăng tốc dễ nhất.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Page (trang)** | Đơn vị đọc ghi nhỏ nhất, 16 KB | Một kẹp giấy |
| **Buffer pool** | Vùng bộ nhớ giữ các trang hay dùng | Cái bàn |
| **Dirty page** | Trang đã sửa trong bộ nhớ, chưa ghi xuống đĩa | Kẹp sửa rồi chưa cất |
| **Checkpoint** | Mốc "tới đây đã cất hết xuống kho" | Gạch ngang trong sổ |
| **Optimizer** | Bộ phận chọn cách chạy câu lệnh | Người tính đường đi |
| **Storage engine** | Bộ phận lo việc cất và lấy dữ liệu | Kiểu nhà kho |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Kể được đường đi của câu lệnh, đo buffer pool |
| **Lần hai** | 4, 5 | Hiểu ghi dữ liệu và ba loại log |
| **Khi ôn phỏng vấn** | 6, 7 | Chỉnh thông số, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. MySQL gồm hai tầng

| Tầng | Lo việc gì |
| :--- | :--- |
| **Server** | Nhận kết nối, kiểm tra quyền, đọc hiểu câu SQL, chọn cách chạy |
| **Storage engine** (InnoDB) | Cất và lấy dòng, index, khóa, transaction, phục hồi sau sự cố |

Đường đi của `SELECT name FROM users WHERE id = 5`:

```text
kết nối → phân tích cú pháp → kiểm tra quyền, tên bảng → optimizer chọn index
        → InnoDB: trang chứa id 5 có trong buffer pool không?
             có    → trả về ngay
             không → đọc trang từ đĩa, đặt vào buffer pool, trả về
```

(MySQL 5.7 còn có query cache: nhớ luôn kết quả. Bản 8 đã **bỏ hẳn**, vì một dòng thay đổi là phải xóa mọi kết quả của bảng đó.)

InnoDB là mặc định từ 2010. Bài cũ nhắc **MyISAM**: không transaction, không khóa ngoại, khóa cả bảng khi ghi. Đừng dùng nữa.

---

## 2. Buffer pool: cái bàn

![Trang được đọc từ đĩa lên buffer pool, sửa trong bộ nhớ, ghi sổ redo, rồi mới cất xuống](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/01-architecture.png)

Đĩa SSD đọc một trang mất khoảng 100 micro giây. Bộ nhớ: khoảng 0,1 micro giây. **Nghìn lần**. Vì vậy câu hỏi về tốc độ thường là: *dữ liệu cần dùng đã nằm trong bộ nhớ chưa?*

Tạo một bảng để thử:

```sql
CREATE TABLE people (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(30) NOT NULL,
    note CHAR(200) NOT NULL
);

SET SESSION cte_max_recursion_depth = 300000;

INSERT INTO people (name, note)
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 300000)
SELECT CONCAT('user', i), REPEAT('x', 200) FROM n;

ANALYZE TABLE people;
```

Khởi động lại MySQL để bàn trống trơn, rồi đếm hai lần liên tiếp, xem số trang phải **đọc từ đĩa**:

**Kết quả:**

```text
lần 1: đọc từ đĩa 4708 trang, 102 ms
lần 2: đọc từ đĩa 0 trang, 56 ms
```

(Số trang là hiệu của biến `Innodb_pages_read` trước và sau câu lệnh.) Lần hai **không phải đọc đĩa trang nào**, mọi trang đã nằm trên bàn. Chênh lệch thời gian ở đây không lớn, vì đĩa của máy thử rất nhanh và hệ điều hành cũng nhớ hộ. Trên máy chủ thật với đĩa mạng và bảng lớn hơn bộ nhớ, khoảng cách là hàng chục lần.

> **Hệ quả khi đo:** chạy một lần rồi kết luận là sai. Chạy vài lần, bỏ lần đầu. Và khi khởi động lại máy chủ, vài phút đầu chậm là bình thường.

---

## 3. Trang 16 KB

InnoDB không đọc từng dòng, nó đọc **cả trang**. Một trang chứa được bao nhiêu dòng thì một lần đọc được bấy nhiêu:

```sql
SELECT table_rows AS approx_rows, ROUND(data_length / 1024 / 1024) AS data_mb, avg_row_length AS row_bytes,
       ROUND(16384 / avg_row_length) AS rows_per_page
FROM information_schema.tables
WHERE table_schema = 'engine_demo' AND table_name = 'people';
```

**Kết quả:**

```text
+-------------+---------+-----------+---------------+
| approx_rows | data_mb | row_bytes | rows_per_page |
+-------------+---------+-----------+---------------+
|      295452 |      74 |       261 |            63 |
+-------------+---------+-----------+---------------+
1 row in set
```

Bỏ cột `note` 200 byte ra khỏi bảng thì mỗi trang chứa gấp nhiều lần số dòng, quét cả bảng đọc ít trang hơn hẳn. Từ đó có mấy lời khuyên quen thuộc:

- Chọn kiểu dữ liệu **vừa đủ**. `INT` thay `BIGINT`, `VARCHAR` thay `CHAR` rộng.
- Đừng `SELECT *` khi chỉ cần ba cột.
- Cột to (`TEXT`, `JSON` lớn) mà ít đọc thì **tách sang bảng khác**.
- Khóa chính tăng dần để trang được lấp đầy, không bị [tách đôi](../sql/07-indexes.md#33-thêm-dữ-liệu-và-tách-nút).

---

## 4. Ghi: sửa trên bàn, ghi sổ, cất sau

`UPDATE users SET city = 'Huế' WHERE id = 5; COMMIT;`

| Bước | Việc | Ở đâu |
| :---: | :--- | :--- |
| 1 | Lấy trang chứa id 5 lên buffer pool nếu chưa có | Bộ nhớ |
| 2 | Ghi giá trị **cũ** vào undo log | Bộ nhớ, sau đó xuống đĩa |
| 3 | Sửa dòng ngay trong trang. Trang thành **bẩn** | Bộ nhớ |
| 4 | Ghi "trang X, chỗ Y, đổi thành Huế" vào redo log | Bộ đệm log |
| 5 | `COMMIT`: đẩy redo log **xuống đĩa**, rồi mới báo thành công | Đĩa |
| 6 | Lúc rảnh, cất trang bẩn xuống file dữ liệu | Đĩa |

**Vì sao không cất luôn trang ở bước 5?** Mỗi trang 16 KB nằm rải rác khắp đĩa. Redo log thì chỉ vài chục byte, ghi **nối đuôi** vào một chỗ. Nhanh hơn rất nhiều, mà vẫn đủ để dựng lại nếu mất điện.

Sửa cùng một dòng một nghìn lần: một nghìn dòng redo, nhưng trang chỉ phải cất **một lần**.

---

## 5. Ba loại log, đừng lẫn

| | Redo log | Undo log | Binary log |
| :--- | :--- | :--- | :--- |
| Của ai | InnoDB | InnoDB | Tầng server |
| Ghi gì | Thay đổi **mới**, ở mức trang | Giá trị **cũ** của dòng | Thay đổi ở mức **dòng hoặc câu lệnh** |
| Để làm gì | Phục hồi sau khi mất điện | `ROLLBACK`, và cho người khác đọc bản cũ (MVCC) | [Replication](../scaling/01-replication.md), [khôi phục tới một thời điểm](../administration/02-backup-and-recovery.md) |
| Sống bao lâu | Ghi xoay vòng, cũ thì bị đè | Tới khi không ai cần bản cũ | Theo cấu hình, mặc định 30 ngày |

> **Câu nhớ:** redo để **làm lại**, undo để **quay lại**, binlog để **kể lại cho máy khác**.

Transaction chạy hàng giờ thì undo log phình ra, vì phải giữ bản cũ cho nó đọc. Đó là một lý do nữa để [tránh transaction dài](../sql/08-transactions.md#12-transaction-dài).

![Ba loại log và công việc của từng loại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/01-logs.png)

---

## 6. Vài thông số đáng chỉnh

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```sql
SHOW VARIABLES WHERE Variable_name IN
    ('innodb_buffer_pool_size', 'innodb_redo_log_capacity', 'innodb_flush_log_at_trx_commit', 'max_connections', 'sync_binlog');
```

**Kết quả:**

```text
+--------------------------------+-----------+
| Variable_name                  | Value     |
+--------------------------------+-----------+
| innodb_buffer_pool_size        | 134217728 |
| innodb_flush_log_at_trx_commit | 1         |
| innodb_redo_log_capacity       | 104857600 |
| max_connections                | 151       |
| sync_binlog                    | 1         |
+--------------------------------+-----------+
5 rows in set
```

| Thông số | Mặc định | Nên đặt |
| :--- | :--- | :--- |
| `innodb_buffer_pool_size` | **128 MB** | 50 tới 70% RAM nếu máy chỉ chạy MySQL |
| `innodb_redo_log_capacity` | 100 MB | 1 tới 4 GB khi ghi nhiều |
| `innodb_flush_log_at_trx_commit` | 1 | Giữ 1. Số 2 nhanh hơn nhưng [có thể mất giây cuối](../sql/09-acid.md#63-nới-lỏng-chữ-d-thì-mất-gì) |
| `max_connections` | 151 | Tăng vừa phải, và dùng connection pool ở ứng dụng |

**Buffer pool đã đủ chưa?** Tính tỷ lệ tìm thấy ngay trên bàn:

```sql
SELECT ROUND(100 * (1 - r.v / q.v), 2) AS hit_percent
FROM (SELECT VARIABLE_VALUE AS v FROM performance_schema.global_status WHERE VARIABLE_NAME = 'Innodb_buffer_pool_reads') AS r,
     (SELECT VARIABLE_VALUE AS v FROM performance_schema.global_status WHERE VARIABLE_NAME = 'Innodb_buffer_pool_read_requests') AS q;
```

**Kết quả:**

```text
+-------------+
| hit_percent |
+-------------+
|       96.73 |
+-------------+
1 row in set
```

Máy chủ chạy ổn định nên trên 99%. Con số tính từ lúc khởi động, nên máy mới bật thì thấp là bình thường.

Đổi thông số lâu dài thì ghi vào `my.cnf`, hoặc `SET PERSIST innodb_buffer_pool_size = 4294967296;`.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Có nên cho buffer pool 90% RAM?

Không. Hệ điều hành, từng kết nối, bộ nhớ sắp xếp đều cần chỗ. Hết bộ nhớ thì hệ điều hành giết đúng tiến trình to nhất: MySQL.

### 7.2. LRU của InnoDB có gì đặc biệt?

Trang mới đọc được đặt ở **giữa** danh sách, không phải ở đầu. Nhờ vậy một câu quét cả bảng (như `mysqldump`) không đẩy hết trang đang dùng ra ngoài. Phải được đụng lại sau một giây mới lên đầu.

### 7.3. Doublewrite buffer là gì?

Mất điện đúng lúc đang ghi trang, đĩa mới có 4 KB trong 16 KB: trang **rách**, redo log cũng không cứu được. InnoDB ghi trang ra một chỗ phụ trước, rồi mới ghi vào chỗ thật.

### 7.4. Xóa nửa bảng mà file không nhỏ lại?

Đúng vậy. Chỗ trống được giữ để dùng lại. Muốn trả đĩa thì `OPTIMIZE TABLE`, nó dựng lại cả bảng, nên làm lúc vắng.

### 7.5. Mỗi kết nối tốn bao nhiêu?

Một thread và vài MB khi chạy. 5000 kết nối cùng làm việc trên máy 8 nhân thì chủ yếu là tranh nhau. Pool ở ứng dụng thường chỉ cần 10 tới 20.

---

## 8. Đoán kết quả

### 8.1. Nhanh hay chậm?

`SELECT COUNT(*) FROM people` chạy 300 ms. Thêm index trên cột `name` (nhỏ hơn nhiều so với cả dòng). Câu lệnh có nhanh hơn không?

<details>
<summary><b>Xem đáp án</b></summary>

Có thể. Đếm dòng thì đọc index nào cũng ra cùng số, optimizer chọn index **nhỏ nhất**: mỗi trang index chứa nhiều mục hơn, phải đọc ít trang hơn. InnoDB không lưu sẵn số dòng, vì mỗi transaction có thể thấy một con số khác nhau.

</details>

### 8.2. Mất gì?

`COMMIT` báo thành công, 0,1 giây sau mất điện, trang bẩn chưa kịp cất. Khởi động lại thì dữ liệu còn không?

<details>
<summary><b>Xem đáp án</b></summary>

**Còn.** Redo log đã nằm trên đĩa trước khi báo thành công. Khi khởi động, InnoDB đọc sổ và làm lại các thay đổi. Bài [ACID](../sql/09-acid.md#61-tắt-ngang-máy-chủ-sau-khi-commit) có thí nghiệm tắt ngang máy chủ.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Máy chủ nhiều RAM mà MySQL đọc đĩa liên tục | Buffer pool để mặc định 128 MB | Tăng lên |
| Vài phút đầu sau khi khởi động rất chậm | Buffer pool còn trống | Bình thường. MySQL tự nạp lại các trang cũ nếu tắt đúng cách |
| MySQL tự chết, log hệ điều hành ghi `Out of memory` | Buffer pool quá lớn, hoặc quá nhiều kết nối | Giảm bớt, đặt giới hạn |
| `Too many connections` | Ứng dụng không trả kết nối, hoặc pool quá lớn | Tìm chỗ rò rỉ trước khi tăng `max_connections` |
| Đĩa đầy vì `binlog.000xxx` | Binary log giữ 30 ngày | Giảm `binlog_expire_logs_seconds` |

---

## 10. Tóm tắt nhanh

- Dữ liệu đọc ghi theo **trang 16 KB**, qua **buffer pool** trong bộ nhớ.
- Nhanh hay chậm phần lớn do trang cần dùng có sẵn trong bộ nhớ hay không.
- Ghi: sửa trong bộ nhớ, đẩy redo log xuống đĩa khi `COMMIT`, cất trang sau.
- Redo làm lại, undo quay lại, binlog kể cho máy khác.
- Thông số đáng chỉnh nhất: `innodb_buffer_pool_size`.
- Dòng gọn thì một trang chứa nhiều dòng, đọc ít hơn.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Tính nhẩm

Bảng 10 triệu dòng, mỗi dòng 500 byte. Khoảng bao nhiêu trang, bao nhiêu GB? Tách cột `description` 400 byte ra bảng khác thì sao?

<details>
<summary><b>Xem đáp án</b></summary>

16 KB / 500 byte khoảng 32 dòng một trang, tức khoảng 310 nghìn trang, gần 5 GB. Còn 100 byte thì khoảng 160 dòng một trang, 62 nghìn trang, 1 GB. Cùng một câu quét bảng, đọc ít hơn năm lần, và **cả bảng nằm vừa** trong buffer pool 2 GB.

</details>

### 11.2. Vừa: Đọc số đo

Máy chủ 16 GB RAM chỉ chạy MySQL. `innodb_buffer_pool_size` 128 MB, dữ liệu 6 GB, tỷ lệ tìm thấy 91%. Người ta định mua máy mới. Bạn đề nghị gì?

<details>
<summary><b>Lời giải</b></summary>

Tăng buffer pool lên 8 tới 10 GB trước. Cả 6 GB dữ liệu sẽ nằm gọn trong bộ nhớ, tỷ lệ lên trên 99%. Không tốn đồng nào. MySQL 8 đổi được khi đang chạy: `SET PERSIST innodb_buffer_pool_size = 8589934592;`.

91% nghe cao, nhưng nghĩa là 9 trên 100 lần phải xuống đĩa, và chính 9 lần đó chiếm gần hết thời gian.

</details>

### 11.3. Khó: Giải thích cho người khác

Đồng nghiệp hỏi: "Sao tắt máy chủ đúng cách mất tới ba phút, còn rút điện thì xong ngay mà cũng không mất dữ liệu?" Trả lời.

<details>
<summary><b>Lời giải</b></summary>

Tắt đúng cách: MySQL **cất hết trang bẩn** xuống đĩa trước khi dừng. Buffer pool lớn, nhiều trang bẩn, nên mất vài phút. Bù lại lần khởi động sau rất nhanh.

Rút điện: không cất gì cả. Dữ liệu không mất nhờ redo log, nhưng lần khởi động sau phải **đọc lại sổ và làm lại** mọi thay đổi kể từ checkpoint cuối, có thể lâu hơn ba phút kia. Công việc không biến mất, nó chỉ dời sang lúc khởi động.

Và rút điện còn rủi ro ở chỗ khác: đĩa báo dối là đã ghi, hoặc cấu hình `innodb_flush_log_at_trx_commit` khác 1.

</details>

---

## 12. Câu hỏi ôn tập

### Tổng quan

<details>
<summary><b>Câu 1:</b> MySQL gồm hai tầng nào?</summary>

Tầng server và storage engine.

</details>

<details>
<summary><b>Câu 2:</b> Optimizer làm gì?</summary>

Chọn cách chạy câu lệnh: dùng index nào, nối bảng theo thứ tự nào.

</details>

<details>
<summary><b>Câu 3:</b> Storage engine mặc định là gì?</summary>

InnoDB.

</details>

<details>
<summary><b>Câu 4:</b> MyISAM thiếu gì?</summary>

Transaction, khóa ngoại, khóa theo dòng.

</details>

<details>
<summary><b>Câu 5:</b> Query cache còn trong MySQL 8 không?</summary>

Không, đã bị bỏ.

</details>

### Bộ nhớ

<details>
<summary><b>Câu 6:</b> Buffer pool là gì?</summary>

Vùng bộ nhớ giữ các trang dữ liệu và index hay dùng.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao câu lệnh lần hai thường nhanh hơn?</summary>

Trang đã có trong buffer pool, không phải đọc đĩa.

</details>

<details>
<summary><b>Câu 8:</b> Kích thước mặc định của buffer pool?</summary>

128 MB, quá nhỏ cho máy chủ thật.

</details>

<details>
<summary><b>Câu 9:</b> Nên đặt bao nhiêu?</summary>

Khoảng 50 tới 70% RAM nếu máy chỉ chạy MySQL.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao không đặt 95%?</summary>

Hệ điều hành và các kết nối cần bộ nhớ, hết thì MySQL bị giết.

</details>

<details>
<summary><b>Câu 11:</b> Tỷ lệ tìm thấy trong buffer pool nên là bao nhiêu?</summary>

Trên 99% khi máy đã chạy ổn định.

</details>

<details>
<summary><b>Câu 12:</b> InnoDB chèn trang mới vào đâu trong danh sách LRU, vì sao?</summary>

Ở giữa, để một câu quét bảng không đẩy hết trang đang dùng ra.

</details>

### Trang

<details>
<summary><b>Câu 13:</b> Một trang InnoDB lớn bao nhiêu?</summary>

16 KB.

</details>

<details>
<summary><b>Câu 14:</b> Đọc một dòng thì đọc bao nhiêu từ đĩa?</summary>

Cả trang chứa dòng đó.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao dòng nhỏ thì nhanh hơn?</summary>

Một trang chứa nhiều dòng hơn nên phải đọc ít trang hơn.

</details>

<details>
<summary><b>Câu 16:</b> Cột to ít đọc nên làm gì?</summary>

Tách sang bảng khác.

</details>

<details>
<summary><b>Câu 17:</b> Xóa nhiều dòng thì file có nhỏ lại không?</summary>

Không, chỗ trống được giữ để dùng lại. `OPTIMIZE TABLE` mới thu nhỏ.

</details>

### Ghi và log

<details>
<summary><b>Câu 18:</b> Dirty page là gì?</summary>

Trang đã sửa trong bộ nhớ mà chưa ghi xuống file dữ liệu.

</details>

<details>
<summary><b>Câu 19:</b> Khi <code>COMMIT</code>, thứ gì phải xuống đĩa?</summary>

Redo log.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao không ghi luôn trang dữ liệu khi <code>COMMIT</code>?</summary>

Trang nằm rải rác, ghi chậm. Redo log ghi nối đuôi, nhỏ và nhanh.

</details>

<details>
<summary><b>Câu 21:</b> Redo log dùng để làm gì?</summary>

Làm lại các thay đổi đã `COMMIT` sau khi mất điện.

</details>

<details>
<summary><b>Câu 22:</b> Undo log dùng để làm gì?</summary>

`ROLLBACK` và cho transaction khác đọc bản cũ.

</details>

<details>
<summary><b>Câu 23:</b> Binary log dùng để làm gì?</summary>

Replication và khôi phục tới một thời điểm.

</details>

<details>
<summary><b>Câu 24:</b> Checkpoint là gì?</summary>

Mốc mà mọi thay đổi trước đó đã nằm trong file dữ liệu.

</details>

<details>
<summary><b>Câu 25:</b> Doublewrite buffer chống chuyện gì?</summary>

Trang bị ghi dở khi mất điện.

</details>

<details>
<summary><b>Câu 26:</b> Transaction dài ảnh hưởng gì tới undo log?</summary>

Undo log phình ra vì phải giữ bản cũ.

</details>

### Thực tế

<details>
<summary><b>Câu 27:</b> Vì sao vừa khởi động lại thì MySQL chậm?</summary>

Buffer pool còn trống, phải đọc từ đĩa.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao tắt MySQL đúng cách có khi lâu?</summary>

Phải ghi hết trang bẩn xuống đĩa.

</details>

<details>
<summary><b>Câu 29:</b> Đo tốc độ câu lệnh thế nào cho công bằng?</summary>

Chạy vài lần, bỏ lần đầu.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao InnoDB không trả lời <code>COUNT(*)</code> ngay lập tức?</summary>

Mỗi transaction có thể thấy số dòng khác nhau, nên phải đếm.

</details>

---

| [« Thiết kế, bài 6: Bài toán tổng hợp](../design/06-case-study.md) | [Về đầu trang](#bài-1-chuyện-gì-xảy-ra-bên-trong-khi-bạn-bấm-enter-innodb-architecture) | [Bài 2: Đọc EXPLAIN »](./02-execution-plans.md) |
| :--- | :---: | ---: |
