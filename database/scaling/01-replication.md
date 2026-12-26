# Bài 1: Một database không đủ, thì hai (Replication)

> **Database · Mở rộng · Bài 1/2**
>
> Chín phần mười số truy vấn của bạn là **đọc**. Vậy sao không cho nhiều máy cùng đọc? Đó là replication: một máy nhận ghi, các máy khác chép theo. Nghe đơn giản, cho tới khi khách đổi ảnh đại diện xong, tải lại trang, và thấy **ảnh cũ**.

**Sau bài này bạn sẽ nắm được:**

- [x] Tự dựng một source và một replica, thấy dữ liệu tự chép sang
- [x] Hiểu độ trễ, và ba cách để người dùng không thấy dữ liệu cũ
- [x] Chuyển máy khi máy chính hỏng, và biết có thể mất gì
- [x] Chia đọc, ghi trong Spring Boot, tránh cái bẫy hay gặp
- [x] Phân biệt chép không đồng bộ, bán đồng bộ, và cụm nhiều máy

**Bản đồ bài học:**

```mermaid
mindmap
  root((Replication))
    Cách chạy
      Source ghi binlog
      Replica chép về
      Replica làm lại
    Được gì
      Chia tải đọc
      Dự phòng
      Báo cáo riêng
    Độ trễ
      Đọc từ source
      Chờ GTID
    Khi hỏng
      Chuyển máy
      Mất vài giao dịch
      Bán đồng bộ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Dựng hai MySQL bằng Docker Compose (mục 1), mở hai cửa sổ cạnh nhau, ghi bên này, xem bên kia.
> 2. Tự làm hỏng: ghi thẳng vào replica, tắt source. Hai việc đó dạy nhiều hơn mười trang lý thuyết.
> 3. Khi dạy, cho một bạn đọc chính tả, ba bạn chép. Rồi hỏi bạn chép chậm nhất: "câu vừa rồi là gì?".

> [!NOTE]
> **Kiến thức cần có trước:** [Binlog](../administration/02-backup-and-recovery.md), [Transaction](../sql/08-transactions.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. Hai MySQL chạy cùng một máy ở hai cổng 3311 và 3312, nên độ trễ ở đây **nhỏ hơn nhiều** so với hai máy thật.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Dựng một source và một replica](#1-dựng-một-source-và-một-replica)
2. [Độ trễ: vừa ghi xong, đọc không thấy](#2-độ-trễ-vừa-ghi-xong-đọc-không-thấy)
3. [Không bao giờ ghi vào replica](#3-không-bao-giờ-ghi-vào-replica)
4. [Chia đọc, ghi trong Spring Boot](#4-chia-đọc-ghi-trong-spring-boot)
5. [Máy chính hỏng thì sao?](#5-máy-chính-hỏng-thì-sao)
6. [Chọn mô hình nào?](#6-chọn-mô-hình-nào)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Ông Tư giữ cuốn sổ đăng ký của phường. Ai ghi thêm, ai tra cứu, đều phải chờ ông. Mà chín trên mười người tới chỉ để **hỏi**.

Phường tuyển ba cô thư ký. Luật mới:

- Muốn **ghi**, vẫn phải gặp ông Tư. Ông ghi vào sổ, rồi đọc to dòng vừa ghi.
- Ba cô nghe, chép vào sổ của mình.
- Muốn **hỏi** thì gặp cô nào cũng được.

Hàng người tan hẳn. Rồi vài chuyện xảy ra.

Chú Sáu vừa đổi địa chỉ với ông Tư, quay sang hỏi cô Ba: "Địa chỉ tôi là gì?". Cô đọc địa chỉ **cũ**. Cô chưa kịp chép tới dòng đó.

Hôm khác, cô Hai tiện tay sửa thẳng vào sổ của **mình** một dòng. Từ đó sổ cô khác sổ ông Tư, và khi ông đọc tới dòng ấy, cô không biết phải chép vào đâu.

Rồi ông Tư ốm. Cô chép nhanh nhất lên thay. Nhưng câu cuối ông vừa ghi, chưa kịp đọc to, thì... **không ai có**.

![Ông Tư ghi và đọc to, ba cô thư ký chép, mỗi cô nhanh chậm khác nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-scaling/01-story.png)

Đối chiếu sang MySQL:

- Ông Tư là **source**, ba cô là **replica**.
- Đọc to là gửi **binlog**.
- Địa chỉ cũ là **độ trễ** (replication lag).
- Cô Hai tự sửa sổ là **ghi vào replica**: chép bị gãy.
- Cô lên thay là **failover**. Câu chưa kịp đọc là **giao dịch bị mất**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Source (primary, master)** | Máy duy nhất nhận ghi | Ông Tư |
| **Replica (secondary, slave)** | Máy chép theo, chỉ cho đọc | Ba cô thư ký |
| **Replication lag** | Replica chậm hơn source bao lâu | Cô chưa chép tới |
| **GTID** | Mã số riêng của từng transaction | Số thứ tự của từng dòng trong sổ |
| **Failover** | Đưa một replica lên làm source | Cô lên thay ông Tư |
| **Semi-sync** | Source chờ ít nhất một replica nhận được | Ghi xong, chờ một cô gật đầu |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Dựng được replica, hiểu độ trễ |
| **Lần hai** | 4, 5, 6 | Chia đọc ghi trong Spring, xử lý khi hỏng |
| **Khi ôn phỏng vấn** | 7, 8 | Chọn mô hình, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Dựng một source và một replica

### 1.1. Hai máy MySQL

```yaml
# compose.yaml
services:
  source:
    image: mysql:8.0
    command: --server-id=1 --log-bin=binlog --gtid-mode=ON --enforce-gtid-consistency=ON
    environment: { MYSQL_ROOT_PASSWORD: root }
    ports: ["3311:3306"]
  replica:
    image: mysql:8.0
    command: --server-id=2 --log-bin=binlog --gtid-mode=ON --enforce-gtid-consistency=ON
    environment: { MYSQL_ROOT_PASSWORD: root }
    ports: ["3312:3306"]
```

Hai điều bắt buộc: `server-id` **khác nhau**, và `gtid-mode=ON` để mỗi transaction có mã riêng, replica tự biết mình đã chép tới đâu.

### 1.2. Trên source: tạo tài khoản cho replica

```sql
CREATE USER 'repl'@'%' IDENTIFIED BY 'Repl#2026pw';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
```

### 1.3. Trên replica: chỉ cho nó source ở đâu

```sql
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = 'source', SOURCE_PORT = 3306,
    SOURCE_USER = 'repl', SOURCE_PASSWORD = 'Repl#2026pw',
    SOURCE_AUTO_POSITION = 1, GET_SOURCE_PUBLIC_KEY = 1;

START REPLICA;
SET GLOBAL super_read_only = ON;
```

Kiểm tra, vẫn trên replica (chỉ giữ vài dòng quan trọng):

```sql
SHOW REPLICA STATUS;
```

**Kết quả:**

```text
*************************** 1. row ***************************
     Replica_IO_State: Waiting for source to send event
   Replica_IO_Running: Yes
  Replica_SQL_Running: Yes
           Last_Error: 
Seconds_Behind_Source: 0
```

Hai chữ `Yes` là hai luồng đều đang chạy: `IO` tải binlog về, `SQL` làm lại từng thay đổi.

### 1.4. Thử

**Trên source:**

```sql
CREATE DATABASE shop;
CREATE TABLE shop.users (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(30), address VARCHAR(50));
INSERT INTO shop.users (name, address) VALUES ('Sáu', 'Hẻm 12'), ('Bảy', 'Hẻm 40');
```

**Trên replica:**

```sql
SELECT * FROM shop.users;
```

**Kết quả:**

```text
+----+------+---------+
| id | name | address |
+----+------+---------+
|  1 | Sáu  | Hẻm 12  |
|  2 | Bảy  | Hẻm 40  |
+----+------+---------+
2 rows in set
```

Database, bảng, dữ liệu đều tự sang.

![Source ghi binlog, luồng IO tải về relay log, luồng SQL làm lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-scaling/01-flow.png)

---

## 2. Độ trễ: vừa ghi xong, đọc không thấy

Mặc định, source `COMMIT` xong là trả lời ngay, **không chờ** replica. Thử 300 lần: thêm một người trên source, rồi **lập tức** tìm người đó trên replica:

**Ghi ở source, đọc ngay ở replica:**

```text
Đọc ngay mà chưa thấy:   300/300 lần
Độ trễ thường gặp:       0.4 ms
Độ trễ lớn nhất:         1.3 ms
```

Hai MySQL nằm cùng một máy mà lần nào cũng hụt. Hai máy thật trong cùng một trung tâm dữ liệu thường trễ vài mili giây, lúc bận thì vài giây. Còn khi source chạy một câu `UPDATE` lớn hay một `ALTER` mất 10 phút, replica phải **làm lại** đúng việc đó, và trễ 10 phút.

### 2.1. Ba cách để người dùng không thấy dữ liệu cũ

| Cách | Làm thế nào | Hợp khi |
| :--- | :--- | :--- |
| **Đọc từ source** khi cần chính xác | Trang vừa sửa xong, thanh toán, số dư | Đơn giản nhất, hay dùng nhất |
| **Dính vào source** một lúc | Người vừa ghi thì trong 5 giây tới đọc từ source | Mạng xã hội, hồ sơ cá nhân |
| **Chờ replica đuổi kịp** | Hỏi replica: đã tới transaction này chưa? | Cần chính xác mà vẫn muốn giảm tải source |

Cách thứ ba dùng GTID. Trên source, sau khi ghi, lấy vị trí hiện tại. Trên replica, chờ tới vị trí đó rồi mới đọc:

**Lặp lại 300 lần, lần này có chờ:**

```text
Đọc mà chưa thấy:        0/300 lần
Phải chờ trung bình:     0.6 ms
```

```sql
SELECT @@gtid_executed;                                   -- trên source, sau khi COMMIT
SELECT WAIT_FOR_EXECUTED_GTID_SET('...giá trị trên...', 1);   -- trên replica: chờ tối đa 1 giây, trả về 0 là đã tới
```

---

## 3. Không bao giờ ghi vào replica

`super_read_only = ON` chặn mọi tài khoản, kể cả `root`:

```sql
INSERT INTO shop.users (name) VALUES ('Lạc');
```

**Lỗi:**

```text
ERROR 1290 (HY000): The MySQL server is running with the --super-read-only option so it cannot execute this statement
```

Bỏ khóa này rồi lỡ tay ghi thì sao? Ta thử:

```sql
SET GLOBAL super_read_only = OFF;
INSERT INTO shop.users (id, name) VALUES (9001, 'Ghi nhầm vào replica');
SET GLOBAL super_read_only = ON;
```

Chưa thấy gì. Vài hôm sau, source cũng tạo ra người có `id` đó:

```sql
INSERT INTO shop.users (id, name) VALUES (9001, 'Người thật');
```

```sql
SHOW REPLICA STATUS;
```

**Kết quả:**

```text
*************************** 1. row ***************************
   Replica_IO_Running: Yes
  Replica_SQL_Running: No
       Last_SQL_Errno: 1062
Seconds_Behind_Source: NULL
```

Luồng `SQL` **dừng hẳn** vì trùng khóa (lỗi 1062). Từ giây phút đó replica đứng yên ở quá khứ, mà ứng dụng vẫn đọc từ nó như không có gì. `Seconds_Behind_Source` lúc này là `NULL`, **không phải** số lớn: cảnh báo kiểu "trễ hơn 60 giây" sẽ không kêu.

Sửa: xóa dòng ghi nhầm trên replica (tắt ghi binlog cho phiên đó), rồi chạy tiếp:

```sql
SET GLOBAL super_read_only = OFF;
SET SESSION sql_log_bin = 0;
DELETE FROM shop.users WHERE id = 9001;
SET SESSION sql_log_bin = 1;
SET GLOBAL super_read_only = ON;
START REPLICA;
DO SLEEP(1);
SHOW REPLICA STATUS;
```

**Kết quả:**

```text
*************************** 1. row ***************************
   Replica_IO_Running: Yes
  Replica_SQL_Running: Yes
       Last_SQL_Errno: 0
Seconds_Behind_Source: 0
```

Không chắc replica còn khác chỗ nào nữa thì đừng vá, dựng lại từ [bản sao lưu](../administration/02-backup-and-recovery.md).

---

## 4. Chia đọc, ghi trong Spring Boot

Ý tưởng: `@Transactional(readOnly = true)` thì đi replica, còn lại đi source. Spring có sẵn lớp để chọn nguồn dữ liệu theo từng lần gọi:

```java
public class ReadWriteDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        return TransactionSynchronizationManager.isCurrentTransactionReadOnly() ? "replica" : "source";
    }
}
```

```java
@Bean
@Primary
DataSource dataSource(@Qualifier("sourceDs") DataSource source, @Qualifier("replicaDs") DataSource replica) {
    var routing = new ReadWriteDataSource();
    routing.setTargetDataSources(Map.of("source", source, "replica", replica));
    routing.setDefaultTargetDataSource(source);
    routing.afterPropertiesSet();
    return new LazyConnectionDataSourceProxy(routing);       // dòng quyết định
}
```

Cho chạy thử, mỗi lần hỏi `SELECT @@port` để biết đang ở máy nào:

**Kết quả:**

```text
@Transactional                                   -> cổng 3311
@Transactional(readOnly = true)                  -> cổng 3312
readOnly = true, thiếu LazyConnection...         -> cổng 3311
```

Dòng cuối là cái bẫy: thiếu `LazyConnectionDataSourceProxy` thì **mọi thứ đều đi source**, không báo lỗi gì. Vì Spring lấy kết nối **trước**, rồi mới đánh dấu transaction là chỉ đọc. Lớp `Lazy...` hoãn việc lấy kết nối tới câu SQL đầu tiên.

> Phần này chạy với `spring-jdbc` 4.3 bằng `TransactionTemplate`. Ba lớp trên có cùng tên, cùng cách dùng trong Spring Boot 4.

Cẩn thận: phương thức `readOnly = true` gọi ngay sau khi ghi sẽ gặp đúng vấn đề ở mục 2. Và dịch vụ gọi lồng nhau: `readOnly` bên trong một transaction ghi thì vẫn đi theo transaction ngoài, tức là source.

---

## 5. Máy chính hỏng thì sao?

### 5.1. Chuyển máy bằng tay

Source chết. Trên replica đã chép được **nhiều nhất**:

```sql
STOP REPLICA;
RESET REPLICA ALL;                    -- quên source cũ
SET GLOBAL super_read_only = OFF;
SET GLOBAL read_only = OFF;           -- bắt đầu nhận ghi
```

Rồi chỉ ứng dụng sang địa chỉ mới, chỉ các replica còn lại sang source mới.

Điều nguy hiểm nhất: source cũ **sống lại** và vẫn tưởng mình là source. Hai máy cùng nhận ghi, dữ liệu tách làm hai nhánh không gộp lại được. Chuyện này có tên: **split brain**. Vì vậy phải bảo đảm máy cũ không nhận ghi nữa (tắt hẳn, chặn mạng) **trước khi** đưa máy mới lên.

### 5.2. Mất bao nhiêu?

Ta làm thật: replica bị chậm mạng một chút (giả lập bằng cách dừng luồng `IO`), source nhận thêm một đơn, trả lời "thành công" cho khách, rồi **chết**:

**Diễn biến:**

```text
source : đã lưu, báo khách thành công
source : mất điện
replica: lên làm source, tìm khách 9100 -> 0 dòng
```

Khách đã nhận thông báo thành công, mà dữ liệu không còn. Chép **không đồng bộ** luôn có rủi ro này.

### 5.3. Bán đồng bộ: chờ ít nhất một người gật đầu

Với **semi-sync**, `COMMIT` chỉ trả lời khi có ít nhất một replica báo "tôi đã **nhận** được". Dựng lại cặp máy, bật lên rồi đo:

**Thời gian một lần COMMIT trên source:**

```text
Không đồng bộ                               0.5 ms
Bán đồng bộ, replica khỏe                   0.6 ms
Bán đồng bộ, replica vừa chết            3001.3 ms   (hết 3 giây chờ thì tự về không đồng bộ)
Lần ghi kế tiếp                             1.1 ms
```

Đổi lại độ an toàn là mỗi lần ghi chậm thêm **một vòng mạng**. Ở đây hai MySQL cùng một máy nên gần như không thấy. Hai máy cùng thành phố thì khoảng 1 ms, khác châu lục thì 200 ms. Hết thời gian chờ thì source tự quay về không đồng bộ, để hệ thống không đứng: vậy nên semi-sync giảm rủi ro chứ không xóa hẳn.

![Không đồng bộ trả lời ngay, bán đồng bộ chờ một replica xác nhận](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-scaling/01-sync.png)

---

## 6. Chọn mô hình nào?

| Mô hình | Mất dữ liệu khi hỏng | Tự chuyển máy | Hợp với |
| :--- | :---: | :---: | :--- |
| Một máy + sao lưu tốt | Tới lần sao lưu cuối | Không | Dự án nhỏ. Đừng xấu hổ vì chọn cái này |
| 1 source + 1, 2 replica | Vài giao dịch | Không, làm tay | Đa số hệ thống vừa |
| Như trên + semi-sync | Gần như không | Cần thêm Orchestrator | Có tiền bạc |
| Cụm (InnoDB Cluster, Galera) | Không | Có, bằng **bỏ phiếu quá bán** | Không được dừng |
| Dịch vụ đám mây (RDS, Cloud SQL) | Gần như không | Có, 1 tới 2 phút | Không có người chuyên vận hành |

Cụm cần **ít nhất ba** máy: hai máy mất liên lạc với nhau thì không ai biết bên nào "chết". Ba máy thì bên nào có hai phiếu là bên đúng.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Replica có giúp ghi nhanh hơn không?

**Không.** Mỗi replica phải làm lại **toàn bộ** việc ghi. Thêm bao nhiêu replica thì sức ghi vẫn bằng một máy. Muốn ghi nhiều hơn thì phải [sharding](./02-sharding.md).

### 7.2. Replica có thay được sao lưu không?

Không. `DROP TABLE` nhầm cũng được chép sang trong chưa tới một giây. Có thể giữ một replica **cố tình chậm 1 giờ** (`SOURCE_DELAY = 3600`) để có thời gian hối hận.

### 7.3. `Seconds_Behind_Source = 0` là chắc chắn không trễ?

Không hẳn. Nó so với những gì replica **đã tải về**. Mạng đứt hay chậm thì con số vẫn có thể là 0. Cách chắc hơn: mỗi giây ghi giờ hiện tại vào một bảng `heartbeat` trên source, đọc nó trên replica và trừ ra.

### 7.4. Binlog kiểu `ROW` và `STATEMENT` khác nhau thế nào?

`STATEMENT` gửi câu SQL, `ROW` gửi từng dòng đã thay đổi. Câu như `UPDATE ... LIMIT 10` hay `UUID()` chạy lại có thể ra kết quả khác, nên `ROW` an toàn hơn và là mặc định.

### 7.5. PostgreSQL có giống không?

Cùng ý tưởng: gửi WAL từ primary sang standby, có cả đồng bộ và không đồng bộ. Standby chỉ đọc được, và khóa sẵn không cho ghi.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Khách thấy gì?

Trang "Đổi địa chỉ" lưu xong thì chuyển hướng sang trang hồ sơ, và trang hồ sơ đọc bằng `@Transactional(readOnly = true)`. Replica trễ 200 ms.

<details>
<summary><b>Xem đáp án</b></summary>

Thường thấy **địa chỉ cũ**, tưởng là lưu hỏng, bấm lưu lần nữa. Trang hồ sơ **ngay sau khi sửa** phải đọc từ source, hoặc hiện luôn dữ liệu vừa gửi.

</details>

### 8.2. Có nên chuyển máy không?

Source không trả lời trong 5 giây. Có một replica. Hệ thống tự động có nên lập tức đưa replica lên không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không vội.** Có thể chỉ là mạng giữa hai máy trục trặc, còn source vẫn sống và vẫn nhận ghi từ ứng dụng. Đưa replica lên lúc đó là split brain. Cần nhiều nơi cùng xác nhận source đã chết, và chặn nó lại trước.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Vừa lưu xong, tải lại thấy dữ liệu cũ | Đọc từ replica đang trễ | Đọc từ source sau khi ghi |
| `Replica_SQL_Running: No`, lỗi 1062, 1032 | Có người ghi vào replica | `super_read_only = ON`, sửa hoặc dựng lại |
| Replica không trễ mà cảnh báo cũng không kêu, dữ liệu vẫn cũ | Luồng SQL dừng, `Seconds_Behind_Source` là `NULL` | Cảnh báo cả khi là `NULL` |
| Chia đọc ghi rồi mà replica không có ai vào | Thiếu `LazyConnectionDataSourceProxy` | Thêm vào |
| Replica trễ dần cả ngày | Ghi quá nhiều so với sức replica, hoặc bảng không có khóa chính | Tăng `replica_parallel_workers`, thêm khóa chính |
| `Fatal error: ... same server UUID` | Chép nguyên thư mục dữ liệu của source | Xóa `auto.cnf` trên replica |

---

## 10. Tóm tắt nhanh

- Một máy ghi, nhiều máy đọc. Source gửi binlog, replica làm lại.
- Chép không đồng bộ nên replica **luôn có thể trễ**. Cần chính xác thì đọc từ source.
- `super_read_only = ON` trên mọi replica.
- Replica không tăng sức ghi, không thay sao lưu.
- Chuyển máy: chặn máy cũ trước, đưa máy mới lên sau.
- Semi-sync đổi một vòng mạng lấy việc gần như không mất giao dịch.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Đọc từ đâu?

Chọn source hay replica: (a) trang chủ liệt kê sản phẩm, (b) kiểm tra số dư trước khi trừ tiền, (c) báo cáo doanh thu tháng trước, (d) trang "đặt hàng thành công" hiện chi tiết đơn vừa tạo.

<details>
<summary><b>Xem đáp án</b></summary>

(a) Replica. (b) **Source**, và phải [khóa dòng](../sql/08-transactions.md). (c) Replica, tốt nhất là một replica riêng cho báo cáo. (d) **Source**, vừa ghi xong.

</details>

### 11.2. Vừa: Tự dựng bằng Docker

Dùng file Compose ở mục 1, dựng cặp source, replica. Rồi trả lời: nếu source đã có sẵn 50 GB dữ liệu và binlog cũ đã bị dọn, `START REPLICA` có đủ không?

<details>
<summary><b>Lời giải</b></summary>

Không đủ. Replica cần **điểm xuất phát**: khôi phục một bản sao lưu của source trước (`mysqldump --single-transaction --source-data` hoặc XtraBackup, trong đó có ghi danh sách GTID đã có), rồi mới `START REPLICA` để đuổi theo phần còn thiếu.

MySQL 8 còn có **Clone Plugin**: một lệnh `CLONE INSTANCE FROM ...` chép toàn bộ dữ liệu từ source qua mạng.

</details>

### 11.3. Khó: Thiết kế cho sàn bán vé

Sàn bán vé: 20.000 lượt đọc mỗi giây lúc mở bán, 500 lượt ghi mỗi giây. Không được bán trùng ghế, không được mất vé đã trả tiền. Đề xuất mô hình.

<details>
<summary><b>Lời giải</b></summary>

**Ghi:** 500 lượt mỗi giây một source gánh được. Giữ ghế và thanh toán luôn ở source, có khóa dòng.

**Đọc:** sơ đồ ghế xem nhiều nhất và **được phép cũ vài giây**, miễn là bước giữ ghế kiểm tra lại ở source. Đặt cache 1 tới 2 giây trước đã, 20.000 lượt chỉ còn vài lượt tới database. Rồi mới tới 2 replica cho phần còn lại.

**Không mất vé đã trả tiền:** semi-sync với hai replica, chờ một. Cặp máy nằm ở hai khu khác nhau cùng thành phố để vòng mạng khoảng 1 ms.

**Tự chuyển máy:** cụm ba máy hoặc dịch vụ đám mây có sẵn. Sự kiện mở bán chỉ kéo dài một giờ, không có thời gian gọi người dậy.

**Giao diện:** nói thật với khách. Bấm vào ghế mà ghế vừa có người giữ thì hiện "ghế vừa được chọn", tốt hơn cố làm cho sơ đồ luôn đúng từng mili giây.

</details>

---

## 12. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Replication là gì?</summary>

Một máy nhận ghi, các máy khác chép lại dữ liệu theo.

</details>

<details>
<summary><b>Câu 2:</b> Vai trò của source và replica?</summary>

Source nhận ghi, replica chép theo và phục vụ đọc.

</details>

<details>
<summary><b>Câu 3:</b> Replica lấy dữ liệu từ đâu?</summary>

Từ binlog của source.

</details>

<details>
<summary><b>Câu 4:</b> Hai luồng trên replica làm gì?</summary>

Luồng IO tải binlog về, luồng SQL làm lại các thay đổi.

</details>

<details>
<summary><b>Câu 5:</b> GTID là gì?</summary>

Mã riêng của mỗi transaction, giúp replica biết đã chép tới đâu.

</details>

<details>
<summary><b>Câu 6:</b> <code>server-id</code> có được trùng nhau không?</summary>

Không.

</details>

<details>
<summary><b>Câu 7:</b> Ba lợi ích chính của replication?</summary>

Chia tải đọc, dự phòng khi hỏng máy, tách riêng báo cáo.

</details>

### Độ trễ

<details>
<summary><b>Câu 8:</b> Vì sao replica có thể trả về dữ liệu cũ?</summary>

Source không chờ replica, nên có độ trễ.

</details>

<details>
<summary><b>Câu 9:</b> Điều gì làm độ trễ tăng vọt?</summary>

Câu ghi rất lớn, `ALTER` lâu, mạng chậm, replica yếu.

</details>

<details>
<summary><b>Câu 10:</b> Người dùng vừa ghi xong thì nên đọc từ đâu?</summary>

Từ source, ít nhất trong vài giây.

</details>

<details>
<summary><b>Câu 11:</b> <code>WAIT_FOR_EXECUTED_GTID_SET</code> làm gì?</summary>

Chờ replica chép tới một transaction cụ thể rồi mới trả lời.

</details>

<details>
<summary><b>Câu 12:</b> <code>Seconds_Behind_Source</code> là <code>NULL</code> nghĩa là gì?</summary>

Việc chép đã dừng.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao <code>Seconds_Behind_Source = 0</code> chưa chắc là không trễ?</summary>

Nó chỉ so với phần đã tải về, mạng chậm thì không thấy.

</details>

<details>
<summary><b>Câu 14:</b> Đo độ trễ chắc chắn hơn bằng cách nào?</summary>

Bảng `heartbeat` ghi giờ mỗi giây trên source.

</details>

### Chỉ đọc

<details>
<summary><b>Câu 15:</b> Vì sao không được ghi vào replica?</summary>

Dữ liệu lệch với source và việc chép có thể gãy.

</details>

<details>
<summary><b>Câu 16:</b> <code>super_read_only</code> khác <code>read_only</code> thế nào?</summary>

Chặn cả tài khoản có quyền quản trị.

</details>

<details>
<summary><b>Câu 17:</b> Lỗi 1062 trên replica thường do đâu?</summary>

Dòng đã có sẵn trên replica do ai đó ghi thẳng vào.

</details>

### Spring

<details>
<summary><b>Câu 18:</b> Dùng gì để chọn nguồn dữ liệu theo từng lần gọi?</summary>

`AbstractRoutingDataSource`.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao cần <code>LazyConnectionDataSourceProxy</code>?</summary>

Để chọn máy sau khi biết transaction có chỉ đọc hay không.

</details>

<details>
<summary><b>Câu 20:</b> Thiếu nó thì sao?</summary>

Mọi truy vấn đều vào source, không báo lỗi.

</details>

### Khi hỏng

<details>
<summary><b>Câu 21:</b> Failover là gì?</summary>

Đưa một replica lên làm source khi source hỏng.

</details>

<details>
<summary><b>Câu 22:</b> Split brain là gì?</summary>

Hai máy cùng nhận ghi, dữ liệu tách làm hai nhánh.

</details>

<details>
<summary><b>Câu 23:</b> Tránh split brain bằng cách nào?</summary>

Chặn hẳn máy cũ trước khi đưa máy mới lên.

</details>

<details>
<summary><b>Câu 24:</b> Chép không đồng bộ có thể mất gì khi source chết?</summary>

Các transaction đã `COMMIT` mà chưa gửi đi.

</details>

<details>
<summary><b>Câu 25:</b> Semi-sync hoạt động thế nào?</summary>

Source chờ ít nhất một replica xác nhận đã nhận rồi mới trả lời.

</details>

<details>
<summary><b>Câu 26:</b> Cái giá của semi-sync?</summary>

Mỗi lần ghi chậm thêm một vòng mạng.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao cụm cần ít nhất ba máy?</summary>

Để có bên chiếm đa số khi mất liên lạc với nhau.

</details>

### Giới hạn

<details>
<summary><b>Câu 28:</b> Thêm replica có tăng sức ghi không?</summary>

Không, máy nào cũng phải làm lại toàn bộ việc ghi.

</details>

<details>
<summary><b>Câu 29:</b> Replica có thay sao lưu không?</summary>

Không, lệnh xóa nhầm cũng được chép sang.

</details>

<details>
<summary><b>Câu 30:</b> Replica cố tình chậm một giờ để làm gì?</summary>

Có thời gian cứu dữ liệu khi lỡ tay xóa.

</details>

---

| [« Đổi cấu trúc bảng](../administration/04-schema-changes.md) | [Về đầu trang](#bài-1-một-database-không-đủ-thì-hai-replication) | [Bài 2: Sharding »](./02-sharding.md) |
| :--- | :---: | ---: |
