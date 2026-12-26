# Bài 2: Lỡ tay xóa rồi, cứu bằng cách nào? (Backup and Recovery)

> **Database · Vận hành · Bài 2/4**
>
> Mười giờ sáng thứ Hai, có người gõ `DELETE FROM orders` và quên `WHERE`. Đã `COMMIT`. Bản sao lưu gần nhất là hai giờ sáng. Tám tiếng đơn hàng đi đâu? Bài này cho bạn cứu lại **từng đơn một**, tới đúng giây trước khi lệnh đó chạy.

**Sau bài này bạn sẽ nắm được:**

- [x] Sao lưu bằng `mysqldump` mà không làm hệ thống đứng lại
- [x] Khôi phục cả database, hoặc chỉ một bảng
- [x] Dùng binlog để quay về đúng thời điểm trước tai nạn
- [x] Đặt câu hỏi đúng: được mất bao nhiêu, được dừng bao lâu
- [x] Hiểu vì sao bản sao lưu chưa thử khôi phục thì coi như không có

**Bản đồ bài học:**

```mermaid
mindmap
  root((Sao lưu))
    Hai câu hỏi
      RPO mất bao nhiêu
      RTO dừng bao lâu
    Công cụ
      mysqldump
      Bản chép vật lý
      Binlog
    Quay về một thời điểm
      Khôi phục bản đêm qua
      Chạy lại binlog
      Bỏ qua lệnh gây họa
    Kỷ luật
      3 2 1
      Thử khôi phục định kỳ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Làm trọn phần diễn tập ở mục 4: tạo dữ liệu, sao lưu, xóa sạch, cứu lại. Làm một lần khi bình tĩnh thì lúc có chuyện mới không run tay.
> 2. Bấm giờ phần khôi phục. Con số đó là thứ sếp sẽ hỏi.
> 3. Khi dạy, chia đôi lớp: một bên phá, một bên cứu.

> [!NOTE]
> **Kiến thức cần có trước:** [Transaction](../sql/08-transactions.md), [redo log và binlog](../performance/01-innodb-architecture.md), biết dùng dòng lệnh.
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Hai câu hỏi phải trả lời trước](#1-hai-câu-hỏi-phải-trả-lời-trước)
2. [mysqldump: xuất ra file SQL](#2-mysqldump-xuất-ra-file-sql)
3. [Khôi phục](#3-khôi-phục)
4. [Diễn tập: quay về đúng trước lúc tai nạn](#4-diễn-tập-quay-về-đúng-trước-lúc-tai-nạn)
5. [Lập kế hoạch sao lưu thật](#5-lập-kế-hoạch-sao-lưu-thật)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Luận văn của Khoa nằm trong một cái USB. Khoa cẩn thận lắm, tối nào cũng chép thêm một bản sang... **thư mục khác trong chính USB đó**.

Một tuần trước hạn nộp, USB hỏng. Cả hai bản cùng mất.

May là Khoa còn gửi thầy một bản qua email từ ba tuần trước. Mở ra, viết lại ba tuần công sức trong bốn ngày. Nhưng có một thứ giúp Khoa viết lại rất nhanh: cuốn sổ tay ghi **từng thay đổi** mỗi ngày. "Thứ Ba: thêm bảng 3.2, sửa đoạn mở đầu chương 4..." Cứ lấy bản ba tuần trước, làm lại từng dòng trong sổ, là ra bản hôm qua.

Tốt nghiệp xong, Khoa giữ ảnh cưới theo cách khác: một bản trong máy, một bản ổ cứng ở nhà ba mẹ, một bản trên mạng. Và mỗi năm mở thử một lần xem còn xem được không.

![Hai bản sao trong cùng một USB hỏng, bản trong email và cuốn sổ ghi thay đổi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-administration/02-story.png)

Đối chiếu sang MySQL:

- Hai bản trong cùng USB là bản sao lưu để **cùng máy chủ**. Máy hỏng là mất cả.
- Bản gửi thầy là **bản sao lưu đầy đủ** đêm qua.
- Sổ ghi từng thay đổi là **binlog**.
- "Làm lại từng dòng trong sổ" là **khôi phục tới một thời điểm** (point-in-time recovery).
- Mở thử mỗi năm là **diễn tập khôi phục**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Backup (sao lưu)** | Bản chép dữ liệu tại một thời điểm | Bản gửi thầy ba tuần trước |
| **Restore (khôi phục)** | Dựng lại dữ liệu từ bản chép | Mở bản đó ra dùng |
| **Binlog** | Sổ ghi mọi thay đổi dữ liệu theo thứ tự | Sổ tay ghi từng thay đổi |
| **PITR** | Khôi phục tới đúng một thời điểm | Làm lại tới dòng chiều hôm qua |
| **RPO** | Được phép mất tối đa bao nhiêu dữ liệu | "Mất ba tuần công thì chết" |
| **RTO** | Được phép dừng tối đa bao lâu | "Bốn ngày nữa phải nộp" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Sao lưu và khôi phục được một database |
| **Lần hai** | 4 | Cứu dữ liệu tới đúng trước lúc tai nạn |
| **Khi ôn phỏng vấn** | 5, 6 | Lập kế hoạch sao lưu, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Hai câu hỏi phải trả lời trước

| Câu hỏi | Tên | Ví dụ | Quyết định điều gì |
| :--- | :---: | :--- | :--- |
| Mất tối đa bao nhiêu dữ liệu thì chịu được? | **RPO** | 5 phút | Sao lưu **bao lâu một lần**, có giữ binlog không |
| Dừng tối đa bao lâu thì chịu được? | **RTO** | 1 giờ | Dùng **cách nào** để khôi phục cho kịp |

Blog cá nhân: RPO một ngày, RTO một ngày, `mysqldump` mỗi đêm là đủ. Hệ thống bán hàng: RPO vài phút, phải có binlog. Ngân hàng: RPO bằng 0, phải có [bản sao](../scaling/01-replication.md) đồng bộ ở nơi khác.

---

## 2. mysqldump: xuất ra file SQL

<details>
<summary><b>Bấm để mở script tạo dữ liệu</b> (chép toàn bộ và chạy một lần)</summary>

```sql
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30) NOT NULL);
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    total INT NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers (id)
);

INSERT INTO customers VALUES (1, 'An'), (2, 'Bình');
INSERT INTO orders (customer_id, total, created_at) VALUES (1, 100, '2026-12-25 20:00'), (2, 250, '2026-12-25 21:00'), (1, 80, '2026-12-25 22:00');
```

</details>

```console
$ mysqldump -u root -p --single-transaction --source-data=2 --routines --triggers --events shop_backup > shop_night.sql
$ ls -lh shop_night.sql | awk '{print $5, $9}'
3.1K shop_night.sql
$ grep -E "^(CREATE|INSERT|-- CHANGE)" shop_night.sql
-- CHANGE MASTER TO MASTER_LOG_FILE='binlog.000001', MASTER_LOG_POS=157;
CREATE TABLE `customers` (
INSERT INTO `customers` VALUES (1,'An'),(2,'Bình');
CREATE TABLE `orders` (
INSERT INTO `orders` VALUES (1,1,100,'2026-12-25 20:00:00'),(2,2,250,'2026-12-25 21:00:00'),(3,1,80,'2026-12-25 22:00:00');
```

File `.sql` chỉ là một loạt câu `CREATE` và `INSERT`. Mở ra đọc được, sửa được, chạy được ở máy khác.

| Tùy chọn | Vì sao cần |
| :--- | :--- |
| `--single-transaction` | Đọc trong **một transaction**, nhờ [MVCC](../sql/08-transactions.md) mà thấy dữ liệu nhất quán, **không khóa** ai. Chỉ đúng với bảng InnoDB |
| `--source-data=2` | Ghi chú vào file: lúc sao lưu, binlog đang ở **file nào, vị trí nào**. Mục 4 cần con số này |
| `--routines --triggers --events` | Mang theo procedure, trigger, việc hẹn giờ. `--routines` và `--events` mặc định **không có** |

> [!WARNING]
> Quên `--single-transaction` thì `mysqldump` **khóa** các bảng trong lúc chạy. Đêm khuya không ai để ý, tới khi bảng lớn dần và việc sao lưu kéo dài tới sáng.

---

## 3. Khôi phục

### 3.1. Cả database

```console
$ mysql -u root -p -e "CREATE DATABASE shop_check"
$ mysql -u root -p shop_check < shop_night.sql
$ mysql -u root -p shop_check -e "SELECT COUNT(*) AS so_don, SUM(total) AS tong FROM orders"
+--------+------+
| so_don | tong |
+--------+------+
|      3 |  430 |
+--------+------+
```

Khôi phục vào database **tên khác** để kiểm tra trước. Đừng đổ thẳng lên bản đang chạy: file có sẵn câu `DROP TABLE IF EXISTS`.

### 3.2. Chỉ một bảng

```bash
mysqldump -u root -p --single-transaction shop_backup orders > orders_only.sql
```

Từ bản kiểm tra ở trên, cũng có thể chép ngược vài dòng: `INSERT INTO shop_backup.orders SELECT * FROM shop_check.orders WHERE id = 3;`.

### 3.3. Mất bao lâu?

Đo với database `shop_big` của [bài hiệu năng](../performance/02-execution-plans.md#1-dữ-liệu-đủ-lớn-để-thấy-khác-biệt), hơn một triệu dòng:

**Sao lưu, nén, khôi phục:**

```text
mysqldump                    0.4 giây
nén bằng gzip                1.5 giây
khôi phục                   19.7 giây
big.sql                      39M
big.sql.gz                  8.8M
```

Khôi phục **chậm hơn** sao lưu nhiều lần, vì phải dựng lại index, ghi redo log. Một triệu dòng thì vài chục giây. Một tỷ dòng thì **nhiều giờ**. Đó là lúc cần bản chép vật lý (mục 5).

---

## 4. Diễn tập: quay về đúng trước lúc tai nạn

### 4.1. Ngày thứ Hai xui xẻo

Bản sao lưu đêm qua có 3 đơn. Sáng nay:

```sql
INSERT INTO orders (customer_id, total) VALUES (2, 500);   -- 08:15, đơn 4
INSERT INTO orders (customer_id, total) VALUES (1, 320);   -- 09:40, đơn 5

DELETE FROM orders;                                        -- 10:02, quên WHERE

INSERT INTO customers VALUES (3, 'Chi');                   -- 10:05, vẫn có người đăng ký
```

**Kết quả:**

```text
Query OK, 1 row affected

Query OK, 1 row affected

Query OK, 5 rows affected

Query OK, 1 row affected
```

Khôi phục bản đêm qua thì mất đơn 4, đơn 5 và khách Chi. Ta muốn: **mọi thứ, trừ câu `DELETE`**.

![Bản đêm qua, chạy lại binlog, dừng trước lệnh xóa, nhảy qua, chạy tiếp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-administration/02-pitr.png)

### 4.2. Bước 1: Đóng file binlog đang ghi

```console
$ mysql -u root -p -e "FLUSH BINARY LOGS; SHOW BINARY LOGS"
+---------------+-----------+-----------+
| Log_name      | File_size | Encrypted |
+---------------+-----------+-----------+
| binlog.000001 |      4652 | No        |
| binlog.000002 |       157 | No        |
+---------------+-----------+-----------+
```

Mọi chuyện sáng nay nằm trong `binlog.000001`. Từ giờ MySQL ghi sang file mới, nên việc khôi phục không lẫn vào file cũ. **Chép file đó ra nơi khác** ngay.

### 4.3. Bước 2: Tìm câu lệnh gây họa

Binlog ghi **từng dòng** thay đổi, không ghi câu SQL. `mysqlbinlog -v` dịch ra cho dễ đọc:

```bash
cp /var/lib/mysql/binlog.000001 .
mysqlbinlog -v --base64-output=DECODE-ROWS binlog.000001 | grep -E "^BEGIN|^COMMIT|^### (INSERT|DELETE)|^# at|Xid" | grep -B6 -A11 "DELETE"
```

**Đoạn quanh câu DELETE:**

```text
COMMIT/*!*/;
# at 3920
# at 3999
BEGIN
# at 4081
# at 4144
### DELETE FROM `shop_backup`.`orders`
### DELETE FROM `shop_backup`.`orders`
### DELETE FROM `shop_backup`.`orders`
### DELETE FROM `shop_backup`.`orders`
### DELETE FROM `shop_backup`.`orders`
# at 4269
#261226 10:11:16 server id 1  end_log_pos 4300 CRC32 0xedb4d3ff 	Xid = 42528
COMMIT/*!*/;
# at 4300
# at 4379
BEGIN
# at 4463
# at 4533
### INSERT INTO `shop_backup`.`customers`
...
```

Mỗi `# at N` là một **vị trí**. Một transaction bắt đầu ở hai vị trí **trước** chữ `BEGIN` và kết thúc ngay sau `COMMIT`. Ta cần ba con số:

**Ba vị trí:**

```text
157   lúc sao lưu xong (đọc trong shop_night.sql, dòng CHANGE MASTER)
3920   ngay trước transaction chứa DELETE
4300   ngay sau transaction đó
```

### 4.4. Bước 3: Dựng lại

Khôi phục bản đêm qua, chạy lại binlog **tới trước** tai nạn, nhảy qua, chạy tiếp phần **sau**:

```text
$ mysql -u root -p shop_backup < shop_night.sql
$ mysqlbinlog --database=shop_backup --start-position=157 --stop-position=3920 binlog.000001 | mysql -u root -p
$ mysqlbinlog --database=shop_backup --start-position=4300 binlog.000001 | mysql -u root -p
$ mysql -u root -p shop_backup -e "SELECT id, customer_id, total FROM orders; SELECT * FROM customers"
+----+-------------+-------+
| id | customer_id | total |
+----+-------------+-------+
|  1 |           1 |   100 |
|  2 |           2 |   250 |
|  3 |           1 |    80 |
|  4 |           2 |   500 |
|  5 |           1 |   320 |
+----+-------------+-------+
+----+-------+
| id | name  |
+----+-------+
|  1 | An    |
|  2 | Bình  |
|  3 | Chi   |
+----+-------+
```

Đủ 5 đơn, đủ 3 khách. Câu `DELETE` coi như chưa từng xảy ra.

> [!IMPORTANT]
> Binlog chỉ giúp được khi nó **còn đó**. Mặc định MySQL 8.0 giữ 30 ngày (`binlog_expire_logs_seconds`). Và nó phải được chép ra **máy khác** đều đặn, vì ổ đĩa hỏng thì binlog mất theo.

---

## 5. Lập kế hoạch sao lưu thật

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Quy tắc 3-2-1

**3** bản, trên **2** loại nơi chứa khác nhau, **1** bản ở địa điểm khác. Thời nay thêm một điều: ít nhất một bản mà **tài khoản của máy chủ không xóa được**, để mã độc tống tiền không xóa luôn bản sao lưu.

### 5.2. Chép logic hay chép vật lý?

| | Logic (`mysqldump`, `mydumper`) | Vật lý (Percona XtraBackup, ảnh chụp ổ đĩa) |
| :--- | :--- | :--- |
| Chép cái gì | Câu lệnh SQL | Chính các file dữ liệu |
| Tốc độ khôi phục | Chậm | Nhanh, chép file về là chạy |
| Chuyển sang phiên bản khác | Được | Thường phải cùng phiên bản |
| Lấy ra một bảng | Dễ | Khó hơn |
| Hợp với | Dưới vài chục GB | Lớn hơn |

Chép tay thư mục `/var/lib/mysql` khi MySQL **đang chạy** thì ra một mớ hỏng, vì các file đang thay đổi giữa lúc chép.

### 5.3. Một script đêm tối giản

```bash
#!/bin/bash
set -euo pipefail                                   # có lỗi là dừng, kể cả lỗi giữa dấu |
F=/backup/shop_$(date +%F).sql.gz

mysqldump --login-path=backup --single-transaction --source-data=2 \
          --routines --triggers --events shop | gzip > "$F"

gzip -t "$F"                                        # file nén có nguyên vẹn không
[ "$(stat -c %s "$F")" -gt 1000000 ]                # nhỏ bất thường là có chuyện
rclone copy "$F" cloud:shop-backup/                 # đưa ra nơi khác
find /backup -name 'shop_*.sql.gz' -mtime +14 -delete
curl -fsS https://hc.example.com/shop-backup        # báo "tôi đã xong"
```

`set -o pipefail` là dòng hay bị quên: không có nó, `mysqldump` hỏng giữa chừng mà `gzip` vẫn thành công, script báo tốt, còn file thì rỗng. Dòng cuối dùng kiểu **báo khi còn sống**: tới giờ mà không nghe báo thì có cảnh báo.

### 5.4. Diễn tập

Mỗi tháng, khôi phục bản mới nhất lên một máy trống, đếm số dòng, so tổng tiền với bản thật, **ghi lại thời gian**. Rất nhiều công ty phát hiện bản sao lưu hỏng đúng vào ngày cần tới nó.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Có bản sao (replica) rồi thì cần sao lưu không?

**Có.** `DELETE` nhầm trên máy chính thì chưa tới một giây sau replica cũng xóa. Replica chống **hỏng máy**, sao lưu chống **hỏng dữ liệu**.

### 6.2. Lỡ `DELETE` mà chưa `COMMIT` thì sao?

`ROLLBACK` là xong. Thói quen tốt: việc sửa tay trên dữ liệu thật luôn mở đầu bằng `START TRANSACTION`, xem số dòng bị ảnh hưởng rồi mới `COMMIT`.

### 6.3. Có cách nào chặn `DELETE` quên `WHERE`?

Bật `sql_safe_updates` khi thao tác tay:

```sql
SET SESSION sql_safe_updates = 1;

DELETE FROM orders;
```

**Lỗi:**

```text
ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column. 
```

### 6.4. MySQL chạy trong Docker thì sao lưu thế nào?

```bash
docker exec shop-db sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction shop' > shop.sql
```

[Volume](../../devops/docker/04-volumes.md) giữ dữ liệu qua các lần tạo lại container, nhưng volume **không phải** bản sao lưu.

### 6.5. File sao lưu có cần bảo mật không?

Cần như chính database. Nó chứa toàn bộ dữ liệu khách hàng, mà thường bị quên trong một thư mục ai cũng đọc được. Mã hóa trước khi đưa ra ngoài.

---

## 7. Đoán kết quả

### 7.1. Mất bao nhiêu?

Sao lưu lúc 2 giờ sáng mỗi đêm, không giữ binlog. Ổ đĩa hỏng lúc 23 giờ. Mất bao nhiêu dữ liệu?

<details>
<summary><b>Xem đáp án</b></summary>

21 tiếng. RPO trong trường hợp xấu nhất là 24 tiếng. Muốn nhỏ hơn thì chép binlog ra máy khác mỗi vài phút.

</details>

### 7.2. Script này có gì sai?

`mysqldump shop | gzip > shop.sql.gz && echo OK`

<details>
<summary><b>Xem đáp án</b></summary>

In `OK` cả khi `mysqldump` thất bại, vì kết quả của một chuỗi `|` là kết quả của lệnh **cuối**. Thêm `set -o pipefail`. Ngoài ra file luôn trùng tên, nên bản hỏng đêm nay **đè lên** bản tốt đêm qua.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Ứng dụng đứng lúc 2 giờ sáng | `mysqldump` khóa bảng | `--single-transaction` |
| Khôi phục xong thiếu procedure | Quên `--routines` | Thêm vào script |
| File sao lưu 20 byte | Lệnh lỗi mà script vẫn báo thành công | `pipefail`, kiểm tra kích thước |
| Khôi phục báo `Access denied; you need SUPER` | File có `DEFINER` của tài khoản không tồn tại | Tạo tài khoản đó, hoặc bỏ phần `DEFINER` |
| Không quay về được giữa ngày | Tắt binlog, hoặc binlog đã bị dọn | Giữ đủ ngày, chép ra ngoài |

---

## 9. Tóm tắt nhanh

- Trả lời RPO và RTO trước, rồi mới chọn công cụ.
- `mysqldump --single-transaction --source-data=2 --routines --triggers --events`.
- Khôi phục vào tên khác, kiểm tra, rồi mới dùng.
- Quay về một thời điểm: bản đầy đủ + binlog, bỏ qua đoạn gây họa.
- 3 bản, 2 nơi chứa, 1 bản ở xa. Replica không thay sao lưu.
- Chưa thử khôi phục thì coi như chưa có bản sao lưu.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Chọn tùy chọn

Viết lệnh sao lưu **chỉ cấu trúc** (không dữ liệu) của database `shop`, và lệnh sao lưu **chỉ dữ liệu** của bảng `products`.

<details>
<summary><b>Lời giải</b></summary>

```bash
mysqldump -u root -p --no-data shop > schema.sql
mysqldump -u root -p --single-transaction --no-create-info shop products > products_data.sql
```

</details>

### 10.2. Vừa: Tự diễn tập

Làm lại toàn bộ mục 4 với tai nạn khác: `UPDATE orders SET total = 0` quên `WHERE`. Cần tìm chữ gì trong binlog thay cho `### DELETE`?

<details>
<summary><b>Lời giải</b></summary>

`### UPDATE`. Với mỗi dòng, binlog ghi cả giá trị **trước** (`### WHERE`) và **sau** (`### SET`). Nhờ vậy ngoài cách ở mục 4, còn có thể đọc các giá trị cũ ra và viết câu `UPDATE` trả lại, không phải khôi phục cả database.

</details>

### 10.3. Khó: Kế hoạch cho một cửa hàng

Cửa hàng online, database 40 GB, khoảng 2000 đơn một ngày, giờ cao điểm 19 đến 22 giờ. Chủ nói: "mất 5 phút đơn hàng thì chịu được, web chết 2 tiếng thì chịu được". Lên kế hoạch, kèm cách chứng minh kế hoạch đạt yêu cầu.

<details>
<summary><b>Lời giải</b></summary>

**Bản đầy đủ:** mỗi đêm lúc 4 giờ. 40 GB bằng `mysqldump` có thể khôi phục mất hơn 2 tiếng, nên dùng XtraBackup hoặc ảnh chụp ổ đĩa. Vẫn giữ thêm một bản `mysqldump` mỗi tuần để dễ lấy lẻ một bảng.

**RPO 5 phút:** chép binlog liên tục sang máy khác bằng `mysqlbinlog --read-from-remote-server --raw --stop-never`, hoặc mỗi 5 phút một lần.

**RTO 2 tiếng:** khôi phục bản đầy đủ (khoảng 30 phút) cộng chạy lại tối đa 24 tiếng binlog (đo thật). Nếu không kịp, thêm một replica: máy chính hỏng thì chuyển sang trong vài phút, còn sao lưu dành cho trường hợp xóa nhầm.

**Nơi chứa:** một bản ở máy khác cùng chỗ, một bản trên đám mây với quyền chỉ ghi thêm, không xóa. Giữ 14 bản ngày, 8 bản tuần, 12 bản tháng.

**Chứng minh:** mỗi tháng khôi phục lên một máy trống tới một thời điểm ngẫu nhiên, so số đơn và tổng tiền với bản thật, bấm giờ. Ghi vào một trang mà cả nhóm xem được. Người làm lần sau phải là **người khác** với lần trước.

</details>

---

## 11. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> RPO là gì?</summary>

Lượng dữ liệu tối đa chấp nhận mất, tính theo thời gian.

</details>

<details>
<summary><b>Câu 2:</b> RTO là gì?</summary>

Thời gian tối đa chấp nhận hệ thống dừng.

</details>

<details>
<summary><b>Câu 3:</b> Sao lưu mỗi đêm, không giữ binlog thì RPO xấu nhất là bao nhiêu?</summary>

24 tiếng.

</details>

<details>
<summary><b>Câu 4:</b> Quy tắc 3-2-1 là gì?</summary>

3 bản, 2 loại nơi chứa, 1 bản ở địa điểm khác.

</details>

<details>
<summary><b>Câu 5:</b> Có replica rồi thì cần sao lưu không?</summary>

Có, lệnh xóa nhầm cũng chạy trên replica.

</details>

<details>
<summary><b>Câu 6:</b> Volume của Docker có phải bản sao lưu không?</summary>

Không, nó chỉ giữ dữ liệu qua các lần tạo lại container.

</details>

### mysqldump

<details>
<summary><b>Câu 7:</b> <code>mysqldump</code> tạo ra cái gì?</summary>

File chứa các câu SQL để dựng lại cấu trúc và dữ liệu.

</details>

<details>
<summary><b>Câu 8:</b> <code>--single-transaction</code> để làm gì?</summary>

Đọc dữ liệu nhất quán mà không khóa bảng.

</details>

<details>
<summary><b>Câu 9:</b> Tùy chọn đó có tác dụng với bảng MyISAM không?</summary>

Không, chỉ với InnoDB.

</details>

<details>
<summary><b>Câu 10:</b> <code>--source-data=2</code> ghi thêm gì?</summary>

Tên file và vị trí binlog tại lúc sao lưu.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao cần <code>--routines</code> và <code>--events</code>?</summary>

Mặc định `mysqldump` không mang theo procedure và việc hẹn giờ.

</details>

<details>
<summary><b>Câu 12:</b> Chỉ xuất cấu trúc thì dùng gì?</summary>

`--no-data`.

</details>

<details>
<summary><b>Câu 13:</b> Khôi phục từ file <code>.sql</code> bằng lệnh nào?</summary>

`mysql ten_db < file.sql`.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao nên khôi phục vào database tên khác trước?</summary>

Để kiểm tra, vì file có `DROP TABLE` sẽ xóa bảng đang dùng.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao khôi phục chậm hơn sao lưu?</summary>

Phải ghi lại dữ liệu, dựng lại index, ghi log.

</details>

### Binlog và PITR

<details>
<summary><b>Câu 16:</b> Binlog ghi gì?</summary>

Mọi thay đổi dữ liệu và cấu trúc, theo thứ tự `COMMIT`.

</details>

<details>
<summary><b>Câu 17:</b> PITR gồm mấy bước chính?</summary>

Khôi phục bản đầy đủ, rồi chạy lại binlog tới đúng thời điểm.

</details>

<details>
<summary><b>Câu 18:</b> Đọc binlog bằng công cụ nào?</summary>

`mysqlbinlog -v`.

</details>

<details>
<summary><b>Câu 19:</b> Bỏ qua câu lệnh gây họa bằng cách nào?</summary>

Dừng ở vị trí ngay trước nó, rồi chạy tiếp từ vị trí ngay sau.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao phải <code>FLUSH BINARY LOGS</code> trước khi cứu?</summary>

Để đóng file đang ghi, việc khôi phục không lẫn vào đó.

</details>

<details>
<summary><b>Câu 21:</b> MySQL 8.0 mặc định giữ binlog bao lâu?</summary>

30 ngày.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao phải chép binlog ra máy khác?</summary>

Hỏng ổ đĩa thì mất cả dữ liệu lẫn binlog.

</details>

### Thực tế

<details>
<summary><b>Câu 23:</b> Bản logic và bản vật lý khác nhau thế nào?</summary>

Logic là câu SQL, vật lý là chính các file dữ liệu.

</details>

<details>
<summary><b>Câu 24:</b> Khi nào nên dùng bản vật lý?</summary>

Khi dữ liệu lớn, cần khôi phục nhanh.

</details>

<details>
<summary><b>Câu 25:</b> Chép thư mục dữ liệu khi MySQL đang chạy có được không?</summary>

Không, các file thay đổi giữa lúc chép nên bản chép bị hỏng.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao script sao lưu cần <code>pipefail</code>?</summary>

Để lỗi của `mysqldump` không bị `gzip` che mất.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao phải diễn tập khôi phục?</summary>

Để biết bản sao lưu dùng được và biết mất bao lâu.

</details>

<details>
<summary><b>Câu 28:</b> <code>sql_safe_updates</code> làm gì?</summary>

Từ chối `UPDATE`, `DELETE` không có điều kiện theo khóa.

</details>

<details>
<summary><b>Câu 29:</b> Lỡ <code>DELETE</code> nhưng chưa <code>COMMIT</code> thì làm gì?</summary>

`ROLLBACK`.

</details>

<details>
<summary><b>Câu 30:</b> File sao lưu có cần mã hóa không?</summary>

Có, nó chứa toàn bộ dữ liệu như database thật.

</details>

---

| [« Bài 1: Phân quyền](./01-users-and-permissions.md) | [Về đầu trang](#bài-2-lỡ-tay-xóa-rồi-cứu-bằng-cách-nào-backup-and-recovery) | [Bài 3: Theo dõi và tìm lỗi »](./03-monitoring-and-troubleshooting.md) |
| :--- | :---: | ---: |
