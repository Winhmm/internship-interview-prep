# Bài 3: Database đang chậm, năm phút đầu làm gì? (Monitoring and Troubleshooting)

> **Database · Vận hành · Bài 3/4**
>
> Ba giờ chiều, web quay vòng vòng, điện thoại reo. Người mới sẽ khởi động lại máy chủ và cầu may. Người có kinh nghiệm hỏi database năm câu, và thường trong năm phút là biết ai đang chặn ai.

**Sau bài này bạn sẽ nắm được:**

- [x] Bật nhật ký truy vấn chậm, đọc ra câu đáng sửa nhất
- [x] Xem ngay lúc này database đang làm gì
- [x] Tìm đúng transaction đang giữ khóa, và xử lý nó
- [x] Đọc báo cáo deadlock
- [x] Biết vài con số cần theo dõi trước khi có chuyện

**Bản đồ bài học:**

```mermaid
mindmap
  root((Tìm lỗi))
    Ngay lúc này
      PROCESSLIST
      Ai giữ khóa
      KILL
    Nhìn lại
      Slow query log
      Thống kê theo câu lệnh
      Báo cáo deadlock
    Phòng trước
      Kết nối
      Bộ nhớ
      Ổ đĩa
      Replica trễ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở **ba** cửa sổ MySQL. Hai cửa sổ tự gây ra sự cố, cửa sổ thứ ba đi tìm.
> 2. In phần "năm phút đầu" ở mục 1, dán cạnh màn hình.
> 3. Khi dạy, giảng viên lén tạo một transaction giữ khóa, cả lớp thi xem ai tìm ra trước.

> [!NOTE]
> **Kiến thức cần có trước:** [Transaction và khóa](../sql/08-transactions.md), [Đọc EXPLAIN](../performance/02-execution-plans.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. Mã tiến trình, thời gian trên máy bạn sẽ khác.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Năm phút đầu](#1-năm-phút-đầu)
2. [Database đang làm gì ngay lúc này?](#2-database-đang-làm-gì-ngay-lúc-này)
3. [Gỡ khóa](#3-gỡ-khóa)
4. [Câu nào đáng tối ưu nhất?](#4-câu-nào-đáng-tối-ưu-nhất)
5. [Đọc báo cáo deadlock](#5-đọc-báo-cáo-deadlock)
6. [Theo dõi trước khi có chuyện](#6-theo-dõi-trước-khi-có-chuyện)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Chín giờ sáng, hàng người trước quầy bưu điện dài ra tận cửa. Ai cũng nói: "Bưu điện chậm quá, thêm quầy đi!".

Chị quản lý không thêm quầy. Chị đi dọc hàng, nhìn, và thấy: người **đầu hàng** đang điền tờ khai, điền nửa chừng thì... ra ngoài nghe điện thoại, để giấy tờ chiếm chỗ. Hai mươi ba người phía sau đứng chờ một người **không có mặt**.

Chị mời người kia sang bàn bên. Hàng tan trong năm phút.

Tối, chị xem lại camera cả tuần. Hóa ra chuyện này xảy ra mỗi ngày, và có một loại tờ khai làm ai cũng mất mười phút. Chị cho in lại tờ đó, bỏ bớt sáu ô.

![Hàng dài chờ một người đi nghe điện thoại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-administration/03-story.png)

Đối chiếu sang MySQL:

- "Thêm quầy đi" là phản xạ **nâng cấp máy chủ**.
- Đi dọc hàng nhìn là `SHOW PROCESSLIST`.
- Người bỏ ra ngoài mà vẫn giữ chỗ là transaction **mở mà không làm gì** (`Sleep`), vẫn giữ khóa.
- Mời sang bàn bên là `KILL`.
- Xem lại camera cả tuần là **slow query log**. Bớt sáu ô là tối ưu câu hay chạy.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Processlist** | Danh sách kết nối và việc chúng đang làm | Nhìn dọc hàng |
| **Slow query log** | Nhật ký các câu chạy lâu hơn mức đặt ra | Camera cả tuần |
| **Blocking** | Transaction này chờ khóa của transaction khác | Hai mươi ba người chờ một người |
| **KILL** | Ngắt một kết nối, hủy transaction của nó | Mời sang bàn bên |
| **Digest** | Dạng chung của câu lệnh, bỏ giá trị cụ thể | "Loại tờ khai", không phải từng tờ |
| **Metadata lock** | Khóa cấu trúc bảng | Không ai được sửa quầy khi còn khách |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Biết làm gì trong năm phút đầu, tìm và gỡ khóa |
| **Lần hai** | 4, 5 | Tìm câu đáng tối ưu, đọc deadlock |
| **Khi ôn phỏng vấn** | 6, 7 | Theo dõi trước khi có chuyện, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Năm phút đầu

| Câu hỏi | Lệnh | Thấy gì thì nghi gì |
| :--- | :--- | :--- |
| 1. Có vào được không? | `mysql -u ... ` | Không vào được: hết kết nối, hết ổ đĩa, máy chết |
| 2. Đang chạy những gì? | `SHOW FULL PROCESSLIST` | Nhiều câu giống nhau, `Time` lớn: một câu chậm |
| 3. Có ai chờ ai không? | `sys.innodb_lock_waits` | Có dòng: đang nghẽn vì khóa |
| 4. Có transaction nào mở quá lâu? | `information_schema.INNODB_TRX` | Vài phút trở lên là bất thường |
| 5. Máy còn sức không? | CPU, RAM, ổ đĩa, `df -h` | Ổ đầy 100% thì mọi việc ghi đứng lại |

Và câu hỏi thứ sáu, hỏi **người** chứ không hỏi máy: *"Mười phút trước có ai triển khai gì, chạy gì không?"* Đa số sự cố bắt đầu từ một thay đổi.

> [!IMPORTANT]
> Đừng khởi động lại ngay. Nó xóa hết dấu vết, làm lạnh [buffer pool](../performance/01-innodb-architecture.md), và nếu nguyên nhân còn đó thì mười phút sau lại y như cũ. **Chụp lại kết quả năm câu trên trước.**

---

## 2. Database đang làm gì ngay lúc này?

<details>
<summary><b>Bấm để mở script tạo dữ liệu</b> (chép toàn bộ và chạy một lần)</summary>

```sql
CREATE TABLE accounts (id INT PRIMARY KEY, name VARCHAR(20), balance INT);
INSERT INTO accounts VALUES (1, 'An', 1000), (2, 'Bình', 1000), (3, 'Chi', 1000);
```

</details>

Ta tự gây sự cố. Cửa sổ 1 mở transaction, sửa tài khoản 1, rồi **đi ăn trưa**. Cửa sổ 2 và 3 cần tài khoản đó:

```text
Cửa sổ 1:  START TRANSACTION;  UPDATE accounts SET balance = 900 WHERE id = 1;   -- chưa COMMIT
Cửa sổ 2:  UPDATE accounts SET balance = balance + 10 WHERE id = 1;              -- chờ
Cửa sổ 3:  UPDATE accounts SET balance = balance + 20 WHERE id = 1;              -- chờ
```

**Cửa sổ 4, người đi tìm lỗi:**

```text
mysql> SELECT id, command, time, state, info FROM information_schema.PROCESSLIST WHERE db = 'ops_demo';
+-----+---------+------+----------+---------------------------------------------------------+
| id  | command | time | state    | info                                                    |
+-----+---------+------+----------+---------------------------------------------------------+
| 174 | Sleep   | 5    |          | NULL                                                    |
| 175 | Query   | 2    | updating | UPDATE accounts SET balance = balance + 10 WHERE id = 1 |
| 176 | Query   | 2    | updating | UPDATE accounts SET balance = balance + 20 WHERE id = 1 |
+-----+---------+------+----------+---------------------------------------------------------+

mysql> SELECT waiting_pid, waiting_query, blocking_pid, blocking_query, wait_age FROM sys.innodb_lock_waits;
+-------------+--------------------------------------------------+--------------+---------------------------------------------------------+----------+
| waiting_pid | waiting_query                                    | blocking_pid | blocking_query                                          | wait_age |
+-------------+--------------------------------------------------+--------------+---------------------------------------------------------+----------+
| 175         | UPDATE accounts SET balance = balance + 10 WHERE | 174          | NULL                                                    | 0:00:02  |
| 176         | UPDATE accounts SET balance = balance + 20 WHERE | 174          | NULL                                                    | 0:00:02  |
| 176         | UPDATE accounts SET balance = balance + 20 WHERE | 175          | UPDATE accounts SET balance = balance + 10 WHERE id = 1 | 0:00:02  |
+-------------+--------------------------------------------------+--------------+---------------------------------------------------------+----------+

mysql> SELECT trx_mysql_thread_id AS pid, trx_state, TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS seconds, trx_rows_modified FROM information_schema.INNODB_TRX;
+-----+-----------+---------+-------------------+
| pid | trx_state | seconds | trx_rows_modified |
+-----+-----------+---------+-------------------+
| 174 | RUNNING   | 5       | 1                 |
| 176 | LOCK WAIT | 2       | 0                 |
| 175 | LOCK WAIT | 2       | 0                 |
+-----+-----------+---------+-------------------+
```

Đọc từng bảng:

1. **PROCESSLIST**: hai câu `UPDATE` đang ở trạng thái `updating`, đã vài giây. Còn thủ phạm ở trạng thái **`Sleep`**, cột `info` là `NULL`: nhìn thì vô hại.
2. **`sys.innodb_lock_waits`** chỉ thẳng: ai chờ (`waiting_pid`), chờ ai (`blocking_pid`). `blocking_query` là `NULL` vì thủ phạm **không chạy câu nào cả**, chỉ quên `COMMIT`. Cửa sổ 3 chờ cả hai người phía trước.
3. **INNODB_TRX**: transaction mở lâu nhất đứng đầu, và nó là gốc.

---

## 3. Gỡ khóa

Lấy số ở cột `blocking_pid` của người đứng **đầu chuỗi**, người không chờ ai:

```sql
KILL 1234;          -- ngắt kết nối, transaction của nó bị ROLLBACK
KILL QUERY 1234;    -- chỉ dừng câu đang chạy, giữ kết nối
```

Ngắt cửa sổ 1 xong, hai câu đang chờ chạy ngay. Số dư từ 1000 thành 1030: lần sửa thành 900 đã bị hủy.

Trước khi `KILL`, dừng lại một nhịp: transaction đã sửa **bao nhiêu dòng** (`trx_rows_modified`)? Mười triệu dòng thì `ROLLBACK` có thể lâu hơn cả lúc chạy, và trong lúc đó khóa **vẫn còn giữ**.

**Chữa gốc**, để không phải `KILL` mỗi tuần:

- Không gọi API, không gửi email **bên trong** transaction. Xem [transaction trong Spring](../../spring-boot/data/08-transactions-in-depth.md).
- Đặt giới hạn chờ khóa ngắn hơn: `innodb_lock_wait_timeout` mặc định 50 giây, web thì 5 tới 10 giây là vừa.
- Người thao tác tay trên dữ liệu thật: `COMMIT` hoặc `ROLLBACK` trước khi rời bàn phím.

![Một transaction ngủ quên giữ khóa, hai người chờ, KILL đúng gốc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-administration/03-locks.png)

### 3.1. Khóa cấu trúc bảng: cả hệ thống đứng vì một câu SELECT

Một báo cáo đang `SELECT` trên bảng `orders`. Bạn chạy `ALTER TABLE orders ADD COLUMN ...`. `ALTER` phải chờ báo cáo xong. Và **mọi câu đến sau** phải chờ `ALTER`. Trong `PROCESSLIST` thấy hàng loạt dòng `Waiting for table metadata lock`:

| Bước | Session A | Session B | Session C |
| :---: | :--- | :--- | :--- |
| 1 | `START TRANSACTION` |  |  |
| 2 | `SELECT COUNT(*) FROM accounts`<br>→ 3 |  |  |
| 3 |  | `ALTER TABLE accounts ADD COLUMN note VARCHAR(10)`<br>→ **đang chờ...** |  |
| 4 |  |  | `SELECT balance FROM accounts WHERE id = 1`<br>→ **đang chờ...** |
| 5 | `COMMIT` | → hết chờ: xong | → hết chờ: 1030 |

Câu `SELECT` đơn giản của session C bị kẹt vì đứng sau `ALTER`. Gỡ: hủy câu `ALTER` trước, mọi thứ chạy lại ngay. Cách phòng: đặt `lock_wait_timeout` vài giây trước khi `ALTER`, xem bài [đổi cấu trúc bảng](./04-schema-changes.md).

---

## 4. Câu nào đáng tối ưu nhất?

### 4.1. Slow query log

```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL slow_query_log_file = '/var/lib/mysql/slow.log';
SET GLOBAL long_query_time = 0.01;        -- 10 ms để thử, thực tế hay đặt 0.5 hoặc 1
```

Chạy vài câu của ứng dụng, rồi gom nhật ký lại bằng công cụ có sẵn:

```bash
mysqldumpslow -s t -t 2 /var/lib/mysql/slow.log
```

**Kết quả:**

```text

Count: 12  Time=0.04s (0s)  Lock=0.00s (0s)  Rows=1.0 (12), root[root]@localhost
  SELECT COUNT(*) FROM orders WHERE DATE(created_at) = 'S'

Count: 3  Time=0.12s (0s)  Lock=0.00s (0s)  Rows=5.0 (15), root[root]@localhost
  SELECT city, COUNT(*) FROM customers JOIN orders ON orders.customer_id = customers.id WHERE orders.total > N GROUP BY city ORDER BY N DESC
```

- `Count: 12`: dạng câu này chạy 12 lần. Mười hai ngày khác nhau được **gom lại một**, chữ `S` thay cho giá trị.
- `Time`: thời gian trung bình mỗi lần, trong ngoặc là tổng (làm tròn xuống giây).
- `Rows=1.0`: chỉ trả về một dòng. Trả về một dòng mà mất chừng đó thời gian thì gần như chắc chắn thiếu index hoặc [viết sai điều kiện](../performance/03-query-optimization.md#2-viết-điều-kiện-cho-index-dùng-được).

### 4.2. Không cần bật gì: performance_schema

MySQL 8 luôn đếm sẵn theo từng dạng câu lệnh. Sắp theo **tổng thời gian**, không phải thời gian mỗi lần:

```sql
SELECT LEFT(DIGEST_TEXT, 72) AS query_form,
       COUNT_STAR AS times,
       ROUND(SUM_TIMER_WAIT / 1e12, 2) AS total_sec,
       ROUND(AVG_TIMER_WAIT / 1e9, 1) AS avg_ms,
       ROUND(SUM_ROWS_EXAMINED / COUNT_STAR) AS rows_read,
       ROUND(SUM_ROWS_SENT / COUNT_STAR) AS rows_sent
FROM performance_schema.events_statements_summary_by_digest
WHERE SCHEMA_NAME = 'shop_big' AND DIGEST_TEXT LIKE 'SELECT%'
ORDER BY SUM_TIMER_WAIT DESC
LIMIT 2;
```

**Kết quả:**

```text
+--------------------------------------------------------------------------+-------+-----------+--------+-----------+-----------+
| query_form                                                               | times | total_sec | avg_ms | rows_read | rows_sent |
+--------------------------------------------------------------------------+-------+-----------+--------+-----------+-----------+
| SELECT COUNT ( * ) FROM `orders` WHERE DATE ( `created_at` ) = ?         |    12 |      0.46 |   38.6 |    400000 |         1 |
| SELECT `city` , COUNT ( * ) FROM `customers` JOIN `orders` ON `orders` . |     3 |      0.35 |  118.2 |    483845 |         5 |
+--------------------------------------------------------------------------+-------+-----------+--------+-----------+-----------+
2 rows in set
```

Hai cột cuối là dấu hiệu nhạy nhất: đọc 400 nghìn dòng để trả về 1 dòng.

---

## 5. Đọc báo cáo deadlock

Khi hai transaction chờ nhau thành vòng, MySQL tự hủy một bên ([bài transaction](../sql/08-transactions.md) có ví dụ). Bên bị hủy nhận lỗi 1213. Lần gần nhất được ghi lại:

**Phần `LATEST DETECTED DEADLOCK` của `SHOW ENGINE INNODB STATUS`, rút gọn:**

```text
*** (1) TRANSACTION:
UPDATE accounts SET balance = balance + 100 WHERE id = 2
*** (1) HOLDS THE LOCK(S):
    index PRIMARY of table `ops_demo`.`accounts` | lock_mode X locks rec but not gap
*** (1) WAITING FOR THIS LOCK TO BE GRANTED:
    index PRIMARY of table `ops_demo`.`accounts` | lock_mode X locks rec but not gap waiting
*** (2) TRANSACTION:
UPDATE accounts SET balance = balance + 50 WHERE id = 1
*** (2) HOLDS THE LOCK(S):
    index PRIMARY of table `ops_demo`.`accounts` | lock_mode X locks rec but not gap
*** (2) WAITING FOR THIS LOCK TO BE GRANTED:
    index PRIMARY of table `ops_demo`.`accounts` | lock_mode X locks rec but not gap waiting
*** WE ROLL BACK TRANSACTION (2)
```

Đọc như một câu chuyện: (1) đang giữ khóa dòng này và chờ dòng kia, (2) thì ngược lại. `WE ROLL BACK TRANSACTION (2)` cho biết ai bị hủy.

**Cách chữa gần như luôn là:** mọi nơi trong code khóa các dòng **theo cùng một thứ tự** (ví dụ `id` nhỏ trước), transaction ngắn lại, và có thử lại khi gặp lỗi 1213. Muốn ghi mọi deadlock vào nhật ký lỗi: `SET GLOBAL innodb_print_all_deadlocks = ON`.

---

## 6. Theo dõi trước khi có chuyện

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```sql
SELECT VARIABLE_NAME AS name, VARIABLE_VALUE AS value
FROM performance_schema.global_status
WHERE VARIABLE_NAME IN ('Threads_connected', 'Threads_running', 'Max_used_connections', 'Slow_queries', 'Innodb_row_lock_waits', 'Aborted_connects');
```

**Kết quả:**

```text
+-----------------------+-------+
| name                  | value |
+-----------------------+-------+
| Aborted_connects      | 2     |
| Innodb_row_lock_waits | 12    |
| Max_used_connections  | 7     |
| Slow_queries          | 39    |
| Threads_connected     | 4     |
| Threads_running       | 2     |
+-----------------------+-------+
6 rows in set
```

| Theo dõi | Báo động khi | Vì sao |
| :--- | :--- | :--- |
| Ổ đĩa còn trống | Dưới 20% | Đầy là mọi việc ghi đứng lại, kể cả `DELETE` |
| `Threads_running` | Lớn hơn vài lần số nhân CPU | Đang nghẽn, câu lệnh xếp hàng |
| `Threads_connected` / `max_connections` | Trên 80% | Sắp gặp `Too many connections` |
| Transaction lâu nhất | Trên 1 phút | Giữ khóa, undo log phình |
| Replica trễ | Trên vài giây | Người dùng đọc dữ liệu cũ |
| Tỷ lệ trúng buffer pool | Dưới 95% | Thiếu RAM, hoặc có câu quét bảng lớn |
| Lần sao lưu gần nhất | Quá 26 tiếng | Việc sao lưu đã hỏng mà không ai biết |

`Threads_running` là con số nhạy nhất. Bình thường nó rất nhỏ, dù có hàng trăm kết nối đang mở. Công cụ hay dùng: `mysqld_exporter` + Prometheus + Grafana, đã gặp ở [bài giám sát Spring](../../spring-boot/advanced/10-monitoring-and-deployment.md).

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. `Too many connections` thì tăng `max_connections` được không?

Tạm thời được. Nhưng hỏi vì sao đầy: thường là câu lệnh chậm giữ kết nối lâu, hoặc ứng dụng không trả kết nối về pool. Mười máy ứng dụng, mỗi máy pool 50 là 500 kết nối, trong khi MySQL 8 nhân chỉ chạy tốt vài chục câu cùng lúc.

### 7.2. `Sleep` nhiều có sao không?

Kết nối trong pool đang rảnh thì hiện `Sleep`, vô hại. Chỉ đáng lo khi nó nằm trong một transaction còn mở: kiểm tra bằng `INNODB_TRX`.

### 7.3. `Lock wait timeout` khác `Deadlock` thế nào?

Lỗi 1205: chờ quá lâu, người kia **vẫn đang giữ**. Lỗi 1213: chờ thành vòng, MySQL phát hiện ngay và hủy một bên. Mặc định, lỗi 1205 chỉ hủy **câu lệnh**, transaction vẫn mở. Lỗi 1213 hủy **cả transaction**.

### 7.4. CPU 100% thì nghi gì?

Gần như luôn là vài câu lệnh quét rất nhiều dòng **trong bộ nhớ**. Xem mục 4.2. CPU thấp mà vẫn chậm thì nghi chờ khóa hoặc chờ ổ đĩa.

---

## 8. Đoán kết quả

### 8.1. Ngắt ai?

`innodb_lock_waits` cho: 11 chờ 8, 15 chờ 11, 15 chờ 8, 20 chờ 15. Ngắt tiến trình nào?

<details>
<summary><b>Xem đáp án</b></summary>

**8.** Nó chặn người khác mà không chờ ai. Ngắt 11 hay 15 chỉ làm chuỗi ngắn đi một người, rồi vẫn kẹt.

</details>

### 8.2. Vì sao tự hết?

Web chậm 50 giây, rồi hàng loạt lỗi 1205, rồi bình thường trở lại, và lặp lại mỗi giờ. Đoán xem.

<details>
<summary><b>Xem đáp án</b></summary>

50 giây là đúng `innodb_lock_wait_timeout` mặc định. Có một việc chạy **mỗi giờ** mở transaction giữ khóa lâu hơn 50 giây. Tìm trong danh sách việc hẹn giờ.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `ERROR 1205: Lock wait timeout exceeded` | Có transaction giữ khóa lâu | `innodb_lock_waits`, tìm gốc |
| `ERROR 1213: Deadlock found` | Hai bên khóa ngược thứ tự | Khóa cùng thứ tự, thử lại |
| `ERROR 1040: Too many connections` | Câu chậm, hoặc rò rỉ kết nối | Sửa câu chậm, giới hạn pool |
| Hàng loạt `Waiting for table metadata lock` | `ALTER` chờ một transaction mở lâu | Hủy `ALTER`, tìm transaction đó |
| `KILL` rồi mà vẫn còn khóa | Đang `ROLLBACK` rất nhiều dòng | Chờ, theo dõi `trx_rows_modified` giảm dần |
| Slow log lớn hàng chục GB | `long_query_time` quá nhỏ, không xoay file | Đặt lại, dùng `logrotate` |

---

## 10. Tóm tắt nhanh

- Năm phút đầu: vào được không, đang chạy gì, ai chờ ai, transaction nào mở lâu, máy còn sức không. Và: ai vừa đổi gì?
- Đừng khởi động lại trước khi chụp hiện trường.
- `sys.innodb_lock_waits` chỉ thẳng thủ phạm. `KILL` đúng người đầu chuỗi.
- Tối ưu theo **tổng thời gian**. So `rows_read` với `rows_sent`.
- Deadlock: khóa cùng thứ tự, thử lại.
- Theo dõi ổ đĩa, `Threads_running`, transaction lâu nhất.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Tìm transaction bị bỏ quên

Viết câu liệt kê các transaction đã mở hơn 60 giây, kèm mã tiến trình và số dòng đã sửa.

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT trx_mysql_thread_id AS pid, trx_started, trx_rows_modified, trx_query
FROM information_schema.INNODB_TRX
WHERE trx_started < NOW() - INTERVAL 60 SECOND
ORDER BY trx_started;
```

`trx_query` là `NULL` nghĩa là nó đang không chạy gì: đúng kiểu "bỏ đi nghe điện thoại".

</details>

### 11.2. Vừa: Câu nào sửa trước?

| Câu | Số lần / giờ | Mỗi lần | Dòng đọc | Dòng trả về |
| :---: | ---: | ---: | ---: | ---: |
| A | 2 | 40 giây | 90 triệu | 30 |
| B | 180.000 | 25 ms | 12.000 | 1 |
| C | 500.000 | 0,4 ms | 1 | 1 |

<details>
<summary><b>Lời giải</b></summary>

Tổng thời gian mỗi giờ: A là 80 giây, B là **4500 giây**, C là 200 giây.

Sửa **B** trước: đọc 12.000 dòng để trả về 1 dòng, thêm đúng một index là xuống dưới 1 ms. C đã tối ưu, muốn giảm nữa chỉ có cache. A là báo cáo, chuyển sang chạy trên replica hoặc ban đêm.

</details>

### 11.3. Khó: Viết biên bản sự cố

Web đứng 14 phút lúc 15:02. Bạn tìm ra: một lập trình viên chạy `UPDATE` tay trên máy thật, quên `COMMIT`, đi họp. Viết phần "nguyên nhân" và "việc cần làm" cho biên bản, mà không đổ lỗi cho người đó.

<details>
<summary><b>Lời giải</b></summary>

**Nguyên nhân trực tiếp:** một transaction mở từ 14:58 giữ khóa trên bảng `orders`, mọi thao tác tạo đơn phải chờ. Kết nối của ứng dụng cạn trong 4 phút.

**Nguyên nhân gốc:** hệ thống **cho phép** điều này xảy ra. Không có giới hạn thời gian cho transaction mở, không có cảnh báo, và việc sửa dữ liệu tay cần tài khoản có toàn quyền ghi.

**Việc cần làm**, có người phụ trách và hạn:

1. Cảnh báo khi có transaction mở quá 60 giây. (Trong tuần)
2. Tài khoản thao tác tay có `wait_timeout` ngắn, để kết nối bỏ quên tự ngắt. (Trong tuần)
3. Giảm `innodb_lock_wait_timeout` của ứng dụng xuống 5 giây, để lỗi sớm thay vì giữ hết kết nối. (Tuần sau)
4. Sửa dữ liệu thật đi qua script được người khác xem trước. (Tháng này)

Nếu biên bản chỉ ghi "nhắc nhở nhân viên cẩn thận hơn" thì tháng sau sẽ có người khác đi họp.

</details>

---

## 12. Câu hỏi ôn tập

### Năm phút đầu

<details>
<summary><b>Câu 1:</b> Database chậm, việc đầu tiên nên làm là gì?</summary>

Xem nó đang làm gì: `PROCESSLIST`, khóa, transaction mở lâu.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao không nên khởi động lại ngay?</summary>

Mất dấu vết, làm lạnh bộ nhớ, mà nguyên nhân có thể còn đó.

</details>

<details>
<summary><b>Câu 3:</b> Lệnh nào xem các câu đang chạy?</summary>

`SHOW FULL PROCESSLIST`.

</details>

<details>
<summary><b>Câu 4:</b> Câu hỏi nào nên hỏi con người?</summary>

Vừa rồi có ai triển khai hay chạy gì không.

</details>

<details>
<summary><b>Câu 5:</b> Ổ đĩa đầy thì chuyện gì xảy ra?</summary>

Mọi thao tác ghi đứng lại.

</details>

### Khóa

<details>
<summary><b>Câu 6:</b> Tìm ai đang chặn ai bằng gì?</summary>

View `sys.innodb_lock_waits`.

</details>

<details>
<summary><b>Câu 7:</b> Kết nối đang <code>Sleep</code> có thể gây nghẽn không?</summary>

Có, nếu nó còn một transaction chưa kết thúc.

</details>

<details>
<summary><b>Câu 8:</b> Nên <code>KILL</code> ai trong một chuỗi chờ?</summary>

Người đứng đầu chuỗi, chặn người khác mà không chờ ai.

</details>

<details>
<summary><b>Câu 9:</b> <code>KILL</code> và <code>KILL QUERY</code> khác nhau thế nào?</summary>

Ngắt cả kết nối, hoặc chỉ dừng câu đang chạy.

</details>

<details>
<summary><b>Câu 10:</b> Sau khi <code>KILL</code>, transaction ra sao?</summary>

Bị `ROLLBACK`.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao <code>KILL</code> rồi mà khóa vẫn còn một lúc?</summary>

Đang hoàn tác, sửa nhiều dòng thì hoàn tác lâu.

</details>

<details>
<summary><b>Câu 12:</b> Metadata lock là gì?</summary>

Khóa cấu trúc bảng, bảo đảm bảng không đổi khi đang có người dùng.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao một câu <code>ALTER</code> làm nghẽn cả các câu <code>SELECT</code>?</summary>

`ALTER` chờ transaction cũ, các câu đến sau xếp hàng sau `ALTER`.

</details>

<details>
<summary><b>Câu 14:</b> <code>innodb_lock_wait_timeout</code> mặc định bao lâu?</summary>

50 giây.

</details>

### Câu lệnh chậm

<details>
<summary><b>Câu 15:</b> Slow query log ghi gì?</summary>

Các câu chạy lâu hơn `long_query_time`.

</details>

<details>
<summary><b>Câu 16:</b> Công cụ nào gom slow log lại theo dạng câu?</summary>

`mysqldumpslow`, hoặc `pt-query-digest`.

</details>

<details>
<summary><b>Câu 17:</b> Digest là gì?</summary>

Dạng chung của câu lệnh, bỏ các giá trị cụ thể.

</details>

<details>
<summary><b>Câu 18:</b> Nên sắp theo thời gian mỗi lần hay tổng thời gian?</summary>

Tổng thời gian.

</details>

<details>
<summary><b>Câu 19:</b> Đọc 400 nghìn dòng, trả về 1 dòng, là dấu hiệu gì?</summary>

Thiếu index hoặc điều kiện viết sai.

</details>

<details>
<summary><b>Câu 20:</b> Xem thống kê theo câu lệnh mà không bật slow log ở đâu?</summary>

`performance_schema.events_statements_summary_by_digest`.

</details>

### Deadlock

<details>
<summary><b>Câu 21:</b> Xem deadlock gần nhất ở đâu?</summary>

`SHOW ENGINE INNODB STATUS`.

</details>

<details>
<summary><b>Câu 22:</b> Lỗi 1205 và 1213 khác nhau thế nào?</summary>

Chờ khóa quá lâu, và chờ nhau thành vòng.

</details>

<details>
<summary><b>Câu 23:</b> Cách phòng deadlock chính?</summary>

Khóa các dòng theo cùng một thứ tự, transaction ngắn.

</details>

<details>
<summary><b>Câu 24:</b> Ứng dụng nên làm gì khi gặp lỗi 1213?</summary>

Chạy lại cả transaction.

</details>

### Theo dõi

<details>
<summary><b>Câu 25:</b> <code>Threads_running</code> cao nói lên điều gì?</summary>

Nhiều câu chạy cùng lúc, đang nghẽn.

</details>

<details>
<summary><b>Câu 26:</b> <code>Too many connections</code> thường do đâu?</summary>

Câu chậm giữ kết nối lâu, hoặc ứng dụng không trả kết nối.

</details>

<details>
<summary><b>Câu 27:</b> CPU cao thường do gì?</summary>

Câu lệnh quét rất nhiều dòng trong bộ nhớ.

</details>

<details>
<summary><b>Câu 28:</b> CPU thấp mà vẫn chậm thì nghi gì?</summary>

Chờ khóa hoặc chờ ổ đĩa.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao phải cảnh báo "sao lưu quá 26 tiếng"?</summary>

Việc sao lưu có thể đã hỏng âm thầm.

</details>

<details>
<summary><b>Câu 30:</b> Biên bản sự cố tốt tập trung vào điều gì?</summary>

Vì sao hệ thống cho phép lỗi xảy ra, và cách ngăn lần sau, không đổ lỗi cá nhân.

</details>

---

| [« Bài 2: Sao lưu và khôi phục](./02-backup-and-recovery.md) | [Về đầu trang](#bài-3-database-đang-chậm-năm-phút-đầu-làm-gì-monitoring-and-troubleshooting) | [Bài 4: Đổi cấu trúc bảng »](./04-schema-changes.md) |
| :--- | :---: | ---: |
