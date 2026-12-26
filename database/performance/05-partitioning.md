# Bài 5: Chia một bảng khổng lồ thành nhiều ngăn (Partitioning)

> **Database · Hiệu năng · Bài 5/5**
>
> Bảng log có 500 triệu dòng, chỉ cần giữ ba tháng gần nhất. Mỗi đêm xóa một ngày dữ liệu cũ mất bốn tiếng, và trong bốn tiếng đó cả hệ thống ì ạch. Có một cách để bỏ cả tháng dữ liệu trong chưa đầy nửa giây.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu partition là gì, và **không** phải là gì
- [x] Chia bảng theo tháng, xem MySQL chỉ mở đúng ngăn cần
- [x] Bỏ dữ liệu cũ bằng cách bỏ cả ngăn
- [x] Biết ba điều luật ngặt nghèo của partition trong MySQL
- [x] Quyết định được khi nào **không** nên dùng

**Bản đồ bài học:**

```mermaid
mindmap
  root((Partition))
    Kiểu chia
      RANGE theo thời gian
      LIST theo nhóm
      HASH chia đều
    Lợi ích
      Bỏ dữ liệu cũ tức thì
      Chỉ mở đúng ngăn
    Cái giá
      Khóa chính phải chứa cột chia
      Không có khóa ngoại
      Phải thêm ngăn mới đều đặn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy phép so sánh ở mục 3: xóa bằng `DELETE` và bỏ cả ngăn. Đó là lý do số một để dùng partition.
> 2. Đọc kỹ mục 5 (khi nào không nên dùng). Đa số bảng **không** cần partition.
> 3. Khi dạy, dùng một xấp hóa đơn thật và mười hai phong bì.

> [!NOTE]
> **Kiến thức cần có trước:** [Index](../sql/07-indexes.md), [Đọc EXPLAIN](./02-execution-plans.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. Thời gian trên máy bạn sẽ khác, hãy so **tỷ lệ**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Tạo bảng chia theo tháng](#1-tạo-bảng-chia-theo-tháng)
2. [Pruning: chỉ mở đúng ngăn](#2-pruning-chỉ-mở-đúng-ngăn)
3. [Lý do số một: bỏ dữ liệu cũ](#3-lý-do-số-một-bỏ-dữ-liệu-cũ)
4. [Ba điều luật ngặt nghèo](#4-ba-điều-luật-ngặt-nghèo)
5. [Khi nào KHÔNG nên dùng?](#5-khi-nào-không-nên-dùng)
6. [Vận hành: thêm ngăn mới mỗi tháng](#6-vận-hành-thêm-ngăn-mới-mỗi-tháng)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Chú Bình giữ xe ở một chung cư lớn. Mỗi lượt xe ra vào là một phiếu giấy. Quy định: giữ phiếu **ba tháng**, cũ hơn thì hủy.

Năm đầu, chú bỏ hết vào **một thùng**. Cuối tháng phải hủy phiếu cũ: đổ cả thùng ra sàn, nhặt từng tờ, xem ngày, tờ nào cũ thì bỏ. Mất nguyên ngày chủ nhật.

Năm sau, con gái chú mua mười hai **phong bì lớn**, ghi tên từng tháng. Phiếu ngày nào bỏ vào phong bì tháng đó. Cuối tháng, chú cầm phong bì cũ nhất, **vứt cả phong bì**. Mười giây.

Tìm phiếu ngày 15 tháng 8 cũng dễ: lấy đúng phong bì tháng 8, mười một cái kia không đụng tới.

Nhưng có người hỏi: "Chú tìm giúp mọi phiếu của xe biển số 1234". Lần này phong bì chẳng giúp gì, chú phải mở **cả mười hai cái**.

![Một thùng phiếu lẫn lộn, và mười hai phong bì theo tháng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/05-story.png)

Đối chiếu sang MySQL:

- Mỗi phong bì là một **partition**. Nhìn từ ngoài vẫn là "sổ giữ xe", một bảng duy nhất.
- Vứt cả phong bì là `DROP PARTITION`.
- Chỉ mở phong bì tháng 8 là **partition pruning**.
- Tìm theo biển số phải mở hết: câu truy vấn **không có cột chia**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Partition** | Một ngăn chứa một phần số dòng của bảng | Một phong bì |
| **Partition key** | Cột quyết định dòng vào ngăn nào | Ngày trên phiếu |
| **Pruning** | Bỏ qua các ngăn chắc chắn không có dữ liệu cần | Không mở mười một phong bì kia |
| **RANGE** | Chia theo khoảng giá trị | Theo tháng |
| **HASH** | Chia đều theo phép chia lấy dư | Chia phiếu đều cho bốn thùng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Tạo bảng có partition, bỏ dữ liệu cũ trong tích tắc |
| **Lần hai** | 4, 5 | Biết các giới hạn, biết khi nào không dùng |
| **Khi ôn phỏng vấn** | 6, 7 | Vận hành ngăn mới, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Tạo bảng chia theo tháng

```sql
CREATE TABLE access_logs (
    id BIGINT NOT NULL AUTO_INCREMENT,
    user_id INT NOT NULL,
    path VARCHAR(50) NOT NULL,
    created_at DATETIME NOT NULL,
    PRIMARY KEY (id, created_at),
    INDEX idx_user (user_id)
)
PARTITION BY RANGE COLUMNS (created_at) (
    PARTITION p202609 VALUES LESS THAN ('2026-10-01'),
    PARTITION p202610 VALUES LESS THAN ('2026-11-01'),
    PARTITION p202611 VALUES LESS THAN ('2026-12-01'),
    PARTITION p202612 VALUES LESS THAN ('2027-01-01'),
    PARTITION pmax    VALUES LESS THAN (MAXVALUE)
);
```

- `VALUES LESS THAN` là **nhỏ hơn**, không bao gồm mốc. Ngăn `p202609` chứa mọi thứ trước ngày 1/10.
- `pmax` là ngăn hứng: dòng nào không vào đâu thì vào đây. Không có nó, tới tháng 1/2027 mà quên thêm ngăn mới thì `INSERT` **báo lỗi**.
- Khóa chính là `(id, created_at)`, không phải mình `id`. Lý do ở mục 4.

Đổ vào 600 nghìn dòng trải đều bốn tháng, rồi đếm từng ngăn:

```sql
SET SESSION cte_max_recursion_depth = 1000000;

INSERT INTO access_logs (user_id, path, created_at)
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 600000)
SELECT 1 + (i * 7919) % 20000, CONCAT('/page/', i % 100), '2026-09-01' + INTERVAL i * 17 SECOND FROM n;

ANALYZE TABLE access_logs;

SELECT PARTITION_NAME, TABLE_ROWS, ROUND(DATA_LENGTH / 1024 / 1024, 1) AS mb
FROM information_schema.PARTITIONS
WHERE TABLE_SCHEMA = 'partition_demo' AND TABLE_NAME = 'access_logs';
```

**Kết quả:**

```text
Query OK, 600000 rows affected

+----------------------------+---------+----------+----------+
| Table                      | Op      | Msg_type | Msg_text |
+----------------------------+---------+----------+----------+
| partition_demo.access_logs | analyze | status   | OK       |
+----------------------------+---------+----------+----------+
1 row in set

+----------------+------------+-----+
| PARTITION_NAME | TABLE_ROWS | mb  |
+----------------+------------+-----+
| p202609        |     152353 | 7.5 |
| p202610        |     157316 | 7.5 |
| p202611        |     152286 | 7.5 |
| p202612        |     137705 | 6.5 |
| pmax           |          0 | 0.0 |
+----------------+------------+-----+
5 rows in set
```

Ứng dụng không cần biết gì. `INSERT`, `SELECT` viết như bảng bình thường.

---

## 2. Pruning: chỉ mở đúng ngăn

Cột `partitions` trong `EXPLAIN` cho biết ngăn nào được mở:

```sql
EXPLAIN SELECT COUNT(*) FROM access_logs
WHERE created_at >= '2026-10-10' AND created_at < '2026-10-20';

EXPLAIN SELECT COUNT(*) FROM access_logs WHERE user_id = 777;
```

**Kết quả:**

```text
+----+-------------+-------------+------------+-------+------------------+----------+---------+------+--------+----------+--------------------------+
| id | select_type | table       | partitions | type  | possible_keys    | key      | key_len | ref  | rows   | filtered | Extra                    |
+----+-------------+-------------+------------+-------+------------------+----------+---------+------+--------+----------+--------------------------+
|  1 | SIMPLE      | access_logs | p202610    | index | PRIMARY,idx_user | idx_user | 4       | NULL | 157316 |    11.11 | Using where; Using index |
+----+-------------+-------------+------------+-------+------------------+----------+---------+------+--------+----------+--------------------------+
1 row in set

+----+-------------+-------------+--------------------------------------+------+---------------+----------+---------+-------+------+----------+-------------+
| id | select_type | table       | partitions                           | type | possible_keys | key      | key_len | ref   | rows | filtered | Extra       |
+----+-------------+-------------+--------------------------------------+------+---------------+----------+---------+-------+------+----------+-------------+
|  1 | SIMPLE      | access_logs | p202609,p202610,p202611,p202612,pmax | ref  | idx_user      | idx_user | 4       | const |   30 |      100 | Using index |
+----+-------------+-------------+--------------------------------------+------+---------------+----------+---------+-------+------+----------+-------------+
1 row in set
```

Câu đầu chỉ mở `p202610`. Câu sau không nhắc tới `created_at`, nên phải mở **cả năm ngăn**: năm lần tra index thay vì một. Với câu đó, bảng có partition còn **chậm hơn** bảng thường một chút.

Bao cột chia trong một hàm cũng làm mất pruning:

```sql
EXPLAIN SELECT COUNT(*) FROM access_logs WHERE DATE_FORMAT(created_at, '%Y-%m') = '2026-10';
```

**Kết quả:**

```text
+----+-------------+-------------+--------------------------------------+-------+---------------+----------+---------+------+--------+----------+--------------------------+
| id | select_type | table       | partitions                           | type  | possible_keys | key      | key_len | ref  | rows   | filtered | Extra                    |
+----+-------------+-------------+--------------------------------------+-------+---------------+----------+---------+------+--------+----------+--------------------------+
|  1 | SIMPLE      | access_logs | p202609,p202610,p202611,p202612,pmax | index | NULL          | idx_user | 4       | NULL | 599660 |      100 | Using where; Using index |
+----+-------------+-------------+--------------------------------------+-------+---------------+----------+---------+------+--------+----------+--------------------------+
1 row in set
```

![Có điều kiện theo cột chia thì mở một ngăn, không có thì mở cả năm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/05-pruning.png)

---

## 3. Lý do số một: bỏ dữ liệu cũ

Cần xóa toàn bộ tháng 9. Đo hai cách trên cùng dữ liệu:

**Xóa một tháng dữ liệu:**

```text
DELETE ... WHERE created_at < '2026-10-01'         696 ms
ALTER TABLE ... DROP PARTITION p202609              54 ms
```

```sql
DELETE FROM access_logs WHERE created_at < '2026-10-01';       -- cách 1
ALTER TABLE access_logs DROP PARTITION p202609;                -- cách 2
```

`DELETE` phải ghi undo log cho **từng dòng**, sửa từng index, và chỗ trống để lại không tự trả về ổ đĩa. `DROP PARTITION` chỉ xóa **một file**. Bảng càng lớn thì `DELETE` càng lâu, còn `DROP PARTITION` gần như không đổi.

> [!CAUTION]
> `DROP PARTITION` xóa cả ngăn lẫn dữ liệu, **không** `ROLLBACK` được, không kích hoạt trigger. Xem lại tên ngăn hai lần trước khi Enter. Muốn làm rỗng nhưng giữ ngăn thì dùng `TRUNCATE PARTITION`.

---

## 4. Ba điều luật ngặt nghèo

### 4.1. Mọi khóa duy nhất phải chứa cột chia

```sql
CREATE TABLE bad_logs (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    created_at DATETIME NOT NULL
)
PARTITION BY RANGE COLUMNS (created_at) (PARTITION p1 VALUES LESS THAN ('2027-01-01'));
```

**Lỗi:**

```text
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

Vì sao? Để biết `id = 5` đã tồn tại chưa, MySQL phải xem **mọi ngăn**. Nó không chịu làm vậy. Khi cột chia nằm trong khóa, hai dòng trùng nhau chắc chắn ở cùng một ngăn, xem một ngăn là đủ.

Cái giá: `PRIMARY KEY (id, created_at)` **không còn bảo đảm `id` là duy nhất**. Cần `UNIQUE (email)` thật sự thì đừng chia bảng đó theo ngày.

### 4.2. Không có khóa ngoại

```sql
CREATE TABLE log_details (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    log_id BIGINT NOT NULL,
    log_time DATETIME NOT NULL,
    FOREIGN KEY (log_id, log_time) REFERENCES access_logs (id, created_at)
);
```

**Lỗi:**

```text
ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
```

Bảng có partition không được chứa khóa ngoại, cũng không được làm đích của khóa ngoại. Vì vậy partition hợp với bảng **đứng một mình**: log, sự kiện, số đo, lịch sử.

### 4.3. Không quá 8192 ngăn

Và thực tế nên dưới vài trăm. Chia theo ngày trong ba năm là hơn một nghìn ngăn: mỗi câu truy vấn không pruning được sẽ mở hơn một nghìn index.

---

## 5. Khi nào KHÔNG nên dùng?

| Tình huống | Nên làm gì |
| :--- | :--- |
| Bảng vài triệu dòng, truy vấn chậm | Thêm **index** đúng. Partition không thay được index |
| Truy vấn không bao giờ lọc theo cột chia | Đừng chia, sẽ chậm hơn |
| Bảng có khóa ngoại quan trọng | Đừng chia |
| Muốn ghi nhanh hơn trên nhiều máy | Đó là [sharding](../scaling/02-sharding.md), partition vẫn ở **một máy** |
| Bảng log, sự kiện, có thời hạn giữ | **Nên chia theo tháng hoặc ngày** |

Hiểu nhầm phổ biến nhất: "chia nhỏ ra thì tìm nhanh hơn". Tìm một dòng bằng index trên 100 triệu dòng là 4 tầng. Trên một ngăn 8 triệu dòng cũng là 3 hoặc 4 tầng. Không khác gì. Partition nhanh ở chỗ **bỏ dữ liệu**, và ở các câu **quét lớn** có giới hạn thời gian.

---

## 6. Vận hành: thêm ngăn mới mỗi tháng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Tách ngăn tháng 1/2027 ra khỏi `pmax`:

```sql
ALTER TABLE access_logs REORGANIZE PARTITION pmax INTO (
    PARTITION p202701 VALUES LESS THAN ('2027-02-01'),
    PARTITION pmax    VALUES LESS THAN (MAXVALUE)
);

SELECT PARTITION_NAME, PARTITION_DESCRIPTION
FROM information_schema.PARTITIONS
WHERE TABLE_SCHEMA = 'partition_demo' AND TABLE_NAME = 'access_logs'
ORDER BY PARTITION_ORDINAL_POSITION;
```

**Kết quả:**

```text
+----------------+-----------------------+
| PARTITION_NAME | PARTITION_DESCRIPTION |
+----------------+-----------------------+
| p202610        | '2026-11-01'          |
| p202611        | '2026-12-01'          |
| p202612        | '2027-01-01'          |
| p202701        | '2027-02-01'          |
| pmax           | MAXVALUE              |
+----------------+-----------------------+
5 rows in set
```

Làm khi `pmax` **còn rỗng** thì xong ngay. Để tới lúc `pmax` có 50 triệu dòng rồi mới tách thì MySQL phải chép lại từng dòng. Vì vậy hãy tạo sẵn ngăn cho vài tháng tới, bằng một việc hẹn giờ, và **cảnh báo** nếu `pmax` có dòng nào.

Hai kiểu chia khác, ít gặp hơn:

```sql
PARTITION BY LIST COLUMNS (region) (                     -- theo nhóm
    PARTITION p_north VALUES IN ('HN', 'HP'),
    PARTITION p_south VALUES IN ('HCM', 'CT')
)

PARTITION BY HASH (user_id) PARTITIONS 8                 -- chia đều theo số dư
```

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Partition và sharding khác nhau thế nào?

Partition: một bảng, nhiều ngăn, **một máy chủ**, database tự lo. Sharding: dữ liệu nằm ở **nhiều máy chủ**, ứng dụng hoặc một lớp trung gian phải biết hỏi máy nào.

### 7.2. Bảng đang chạy thì đổi sang partition được không?

Được, bằng `ALTER TABLE ... PARTITION BY ...`, nhưng MySQL dựng lại toàn bộ bảng và **chặn ghi** trong lúc đó. Bảng lớn thì dùng công cụ như ở bài [đổi cấu trúc bảng](../administration/04-schema-changes.md).

### 7.3. Mỗi ngăn có index riêng không?

Có. Index của MySQL là **cục bộ** theo từng ngăn, nên tra theo cột không phải cột chia sẽ phải tra mọi ngăn.

### 7.4. Ngăn cũ muốn giữ lại ở chỗ khác thì sao?

`ALTER TABLE access_logs EXCHANGE PARTITION p202610 WITH TABLE logs_202610`: đổi chỗ một ngăn với một bảng thường, gần như tức thì. Sau đó xuất bảng kia ra kho lưu trữ.

### 7.5. PostgreSQL có không?

Có, `PARTITION BY RANGE`, và mỗi ngăn là **một bảng thật**, có tên riêng. Từ phiên bản 12, khóa ngoại trỏ tới bảng có partition cũng được.

---

## 8. Đoán kết quả

### 8.1. Dòng này vào ngăn nào?

`created_at = '2026-11-01 00:00:00'`, các ngăn như ở mục 1.

<details>
<summary><b>Xem đáp án</b></summary>

`p202611`. Ngăn `p202610` là **nhỏ hơn** `2026-11-01`, không bao gồm chính mốc đó.

</details>

### 8.2. Câu nào pruning được?

(a) `WHERE created_at > '2026-12-15'`. (b) `WHERE YEAR(created_at) = 2026`. (c) `WHERE id = 5`. (d) `WHERE id = 5 AND created_at = '2026-10-02 08:00:00'`.

<details>
<summary><b>Xem đáp án</b></summary>

(a) và (d). Câu (b) bao cột trong hàm. Câu (c) không nhắc tới cột chia nên phải mở mọi ngăn.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `ERROR 1503: A PRIMARY KEY must include all columns...` | Khóa chính thiếu cột chia | Thêm cột chia vào khóa |
| `ERROR 1526: Table has no partition for value` | Hết ngăn, không có `pmax` | Thêm ngăn mới, thêm `pmax` |
| Chia xong truy vấn chậm hơn | Câu lệnh không lọc theo cột chia | Thêm điều kiện, hoặc bỏ partition |
| Tách `pmax` rất lâu | `pmax` đã có nhiều dòng | Tạo ngăn trước khi cần |
| `id` bị trùng giữa hai ngăn | Khóa chính là `(id, created_at)` | Dùng `AUTO_INCREMENT`, đừng tự gán `id` |

---

## 10. Tóm tắt nhanh

- Partition chia một bảng thành nhiều ngăn, vẫn trên một máy, nhìn ngoài vẫn là một bảng.
- Lợi ích lớn nhất: bỏ dữ liệu cũ bằng `DROP PARTITION`, trong tích tắc.
- Pruning chỉ có khi `WHERE` nhắc tới cột chia, không bọc hàm.
- Mọi khóa duy nhất phải chứa cột chia. Không có khóa ngoại.
- Partition **không** thay index, cũng **không** phải sharding.
- Luôn có `pmax`, và tạo sẵn ngăn cho các tháng tới.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Nên hay không?

Bảng nào nên chia? (a) `users` 2 triệu dòng, tìm theo email. (b) `sensor_data` mỗi ngày 5 triệu dòng, giữ 30 ngày. (c) `orders` 10 triệu dòng, có khóa ngoại tới `customers`, giữ mãi mãi.

<details>
<summary><b>Xem đáp án</b></summary>

Chỉ (b): theo ngày, mỗi đêm bỏ một ngăn. (a) chỉ cần `UNIQUE (email)`. (c) có khóa ngoại, không có nhu cầu bỏ dữ liệu cũ, index là đủ.

</details>

### 11.2. Vừa: Chia theo ngày

Viết `CREATE TABLE` cho bảng `sensor_data` (mã cảm biến, nhiệt độ, thời điểm), chia theo ngày cho 3 ngày 1, 2, 3 tháng 1/2027. Câu hay chạy: số đo của một cảm biến trong một ngày.

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE TABLE sensor_data (
    sensor_id INT NOT NULL,
    measured_at DATETIME NOT NULL,
    temperature DECIMAL(4,1) NOT NULL,
    PRIMARY KEY (sensor_id, measured_at)
)
PARTITION BY RANGE COLUMNS (measured_at) (
    PARTITION p20270101 VALUES LESS THAN ('2027-01-02'),
    PARTITION p20270102 VALUES LESS THAN ('2027-01-03'),
    PARTITION p20270103 VALUES LESS THAN ('2027-01-04'),
    PARTITION pmax VALUES LESS THAN (MAXVALUE)
);

INSERT INTO sensor_data VALUES (7, '2027-01-02 08:00', 31.5), (7, '2027-01-02 09:00', 32.0), (7, '2027-01-03 08:00', 30.0);

EXPLAIN SELECT AVG(temperature) FROM sensor_data
WHERE sensor_id = 7 AND measured_at >= '2027-01-02' AND measured_at < '2027-01-03';
```

**Kết quả:**

```text
Query OK, 3 rows affected

+----+-------------+-------------+------------+-------+---------------+---------+---------+------+------+----------+-------------+
| id | select_type | table       | partitions | type  | possible_keys | key     | key_len | ref  | rows | filtered | Extra       |
+----+-------------+-------------+------------+-------+---------------+---------+---------+------+------+----------+-------------+
|  1 | SIMPLE      | sensor_data | p20270102  | range | PRIMARY       | PRIMARY | 9       | NULL |    2 |      100 | Using where |
+----+-------------+-------------+------------+-------+---------------+---------+---------+------+------+----------+-------------+
1 row in set
```

Không cần cột `id`: một cảm biến tại một thời điểm chỉ có một số đo, đó là khóa tự nhiên. Khóa chính này vừa thỏa luật "phải chứa cột chia", vừa là đúng index cần dùng.

</details>

### 11.3. Khó: Bảng log 500 triệu dòng đang chạy

Bảng `logs` thường, 500 triệu dòng, cần chuyển sang partition theo tháng và chỉ giữ 3 tháng. Hệ thống ghi liên tục, không được dừng quá một phút. Lên kế hoạch.

<details>
<summary><b>Lời giải</b></summary>

`ALTER TABLE` trực tiếp chặn ghi nhiều giờ, loại. Cách khôn hơn là **không chuyển dữ liệu cũ**:

1. Tạo `logs_new` có partition, cùng cấu trúc, `AUTO_INCREMENT` bắt đầu cao hơn `id` lớn nhất hiện tại một khoảng.
2. Đổi tên trong **một câu lệnh**: `RENAME TABLE logs TO logs_old, logs_new TO logs;`. Nguyên tử, mất chưa tới một giây. Từ đây dòng mới vào bảng mới.
3. Chép dần 3 tháng gần nhất từ `logs_old` sang, từng lô vài nghìn dòng, chạy ban đêm. Trong thời gian này, trang tra cứu đọc cả hai bảng bằng `UNION ALL` hoặc một view.
4. Chép xong, đối chiếu số dòng, bỏ view, `DROP TABLE logs_old`.
5. Thêm việc hẹn giờ: đầu tháng tạo ngăn mới, bỏ ngăn cũ.

Nếu chấp nhận chờ thì bỏ được cả bước 3: giữ `logs_old` thêm ba tháng rồi xóa nguyên bảng.

</details>

---

## 12. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Partition là gì?</summary>

Một ngăn chứa một phần số dòng của bảng, theo giá trị một cột.

</details>

<details>
<summary><b>Câu 2:</b> Ứng dụng có phải sửa câu lệnh khi bảng được chia không?</summary>

Không, nhìn từ ngoài vẫn là một bảng.

</details>

<details>
<summary><b>Câu 3:</b> Partition khác sharding thế nào?</summary>

Partition trên một máy chủ, sharding trên nhiều máy chủ.

</details>

<details>
<summary><b>Câu 4:</b> <code>RANGE</code>, <code>LIST</code>, <code>HASH</code> khác nhau thế nào?</summary>

Chia theo khoảng, theo danh sách giá trị, và chia đều theo số dư.

</details>

<details>
<summary><b>Câu 5:</b> Kiểu nào hay dùng nhất?</summary>

`RANGE` theo thời gian.

</details>

<details>
<summary><b>Câu 6:</b> <code>VALUES LESS THAN ('2026-10-01')</code> có chứa ngày 1/10 không?</summary>

Không, chỉ nhỏ hơn mốc.

</details>

<details>
<summary><b>Câu 7:</b> <code>pmax</code> để làm gì?</summary>

Hứng các dòng không thuộc ngăn nào, để `INSERT` không lỗi.

</details>

### Pruning

<details>
<summary><b>Câu 8:</b> Pruning là gì?</summary>

MySQL bỏ qua các ngăn chắc chắn không có dữ liệu cần tìm.

</details>

<details>
<summary><b>Câu 9:</b> Kiểm tra pruning ở đâu?</summary>

Cột `partitions` trong `EXPLAIN`.

</details>

<details>
<summary><b>Câu 10:</b> Câu truy vấn không có cột chia thì sao?</summary>

Phải mở mọi ngăn, thường chậm hơn bảng không chia.

</details>

<details>
<summary><b>Câu 11:</b> <code>DATE_FORMAT(created_at, '%Y-%m') = '2026-10'</code> có pruning không?</summary>

Không, vì cột chia bị bọc trong hàm.

</details>

<details>
<summary><b>Câu 12:</b> Index của bảng có partition nằm ở đâu?</summary>

Mỗi ngăn có index riêng của nó.

</details>

### Bỏ dữ liệu

<details>
<summary><b>Câu 13:</b> Vì sao <code>DROP PARTITION</code> nhanh hơn <code>DELETE</code> nhiều?</summary>

Chỉ bỏ một file, không phải ghi undo và sửa index cho từng dòng.

</details>

<details>
<summary><b>Câu 14:</b> <code>DROP PARTITION</code> có <code>ROLLBACK</code> được không?</summary>

Không.

</details>

<details>
<summary><b>Câu 15:</b> Làm rỗng một ngăn mà giữ lại nó thì dùng gì?</summary>

`TRUNCATE PARTITION`.

</details>

<details>
<summary><b>Câu 16:</b> <code>DELETE</code> xong dung lượng file có giảm ngay không?</summary>

Không, chỗ trống được giữ lại để dùng sau.

</details>

<details>
<summary><b>Câu 17:</b> Tách một ngăn cũ thành bảng riêng bằng lệnh nào?</summary>

`EXCHANGE PARTITION ... WITH TABLE`.

</details>

### Giới hạn

<details>
<summary><b>Câu 18:</b> Khóa chính của bảng có partition phải thỏa điều gì?</summary>

Phải chứa cột chia, và mọi khóa `UNIQUE` cũng vậy.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao có luật đó?</summary>

Để kiểm tra trùng chỉ cần xem một ngăn.

</details>

<details>
<summary><b>Câu 20:</b> <code>PRIMARY KEY (id, created_at)</code> có bảo đảm <code>id</code> duy nhất không?</summary>

Không, chỉ cặp hai cột là duy nhất.

</details>

<details>
<summary><b>Câu 21:</b> Bảng có partition dùng khóa ngoại được không?</summary>

Không, cả hai chiều, trong MySQL.

</details>

<details>
<summary><b>Câu 22:</b> Có nên chia một nghìn ngăn không?</summary>

Không nên, câu không pruning được sẽ mở cả nghìn index.

</details>

### Quyết định

<details>
<summary><b>Câu 23:</b> Partition có thay được index không?</summary>

Không. Tìm một dòng vẫn cần index.

</details>

<details>
<summary><b>Câu 24:</b> Loại bảng nào hợp với partition nhất?</summary>

Log, sự kiện, số đo: lớn, theo thời gian, có thời hạn giữ.

</details>

<details>
<summary><b>Câu 25:</b> Bảng 2 triệu dòng tìm theo email có cần chia không?</summary>

Không, `UNIQUE (email)` là đủ.

</details>

<details>
<summary><b>Câu 26:</b> Chia nhỏ bảng có làm tra một dòng nhanh hơn rõ rệt không?</summary>

Không, cây index chỉ thấp hơn nhiều nhất một tầng.

</details>

### Vận hành

<details>
<summary><b>Câu 27:</b> Thêm ngăn mới khi đã có <code>pmax</code> bằng lệnh nào?</summary>

`REORGANIZE PARTITION pmax INTO (...)`.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao phải thêm trước khi cần?</summary>

Khi `pmax` còn rỗng thì tách tức thì, có dữ liệu rồi thì phải chép lại.

</details>

<details>
<summary><b>Câu 29:</b> Nên cảnh báo điều gì?</summary>

`pmax` có dòng, nghĩa là quên tạo ngăn mới.

</details>

<details>
<summary><b>Câu 30:</b> Đổi bảng thường đang chạy sang partition gặp khó gì?</summary>

`ALTER TABLE` dựng lại cả bảng và chặn ghi trong lúc đó.

</details>

---

| [« Bài 4: Phân trang](./04-pagination.md) | [Về đầu trang](#bài-5-chia-một-bảng-khổng-lồ-thành-nhiều-ngăn-partitioning) | [Phân quyền và SQL injection »](../administration/01-users-and-permissions.md) |
| :--- | :---: | ---: |
