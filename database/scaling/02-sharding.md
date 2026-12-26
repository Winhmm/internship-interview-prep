# Bài 2: Khi một máy không chứa nổi (Sharding)

> **Database · Mở rộng · Bài 2/2**
>
> Replica chia được việc đọc, nhưng máy nào cũng phải làm lại **toàn bộ** việc ghi, và chứa **toàn bộ** dữ liệu. Khi một máy không còn ghi kịp, chỉ còn cách cắt dữ liệu ra, mỗi máy giữ một phần. Đó là sharding. Nó mạnh, và nó lấy đi của bạn gần như mọi thứ dễ chịu của SQL. Vì vậy phần đầu bài này dạy cách **khỏi phải dùng** nó.

**Sau bài này bạn sẽ nắm được:**

- [x] Đi hết các bước rẻ hơn trước khi nghĩ tới sharding
- [x] Chọn khóa chia, quyết định quan trọng nhất và khó sửa nhất
- [x] Viết bộ định tuyến, hỏi một máy, hỏi mọi máy rồi gộp
- [x] Thêm máy mà không phải chuyển nhà ba phần tư dữ liệu
- [x] Sinh mã không trùng, và xử lý giao dịch nằm trên hai máy

**Bản đồ bài học:**

```mermaid
mindmap
  root((Sharding))
    Trước khi chia
      Index
      Máy mạnh hơn
      Cache
      Replica
    Khóa chia
      Đều
      Hay có trong WHERE
      Không đổi
    Cái mất
      JOIN khắp nơi
      Transaction
      AUTO_INCREMENT
    Lớn thêm
      Vòng băm
      Shard ảo
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đọc mục 1 hai lần. Phỏng vấn hỏi sharding, câu trả lời hay thường bắt đầu bằng "trước tiên em sẽ thử...".
> 2. Lấy bộ bài 52 lá, chia cho 3 người theo số dư. Rồi thêm người thứ tư, đếm xem bao nhiêu lá phải đổi chủ.
> 3. Khi dạy, cho mỗi nhóm chọn khóa chia cho một ứng dụng quen, rồi nhóm khác tìm câu truy vấn làm nó khổ sở.

> [!NOTE]
> **Kiến thức cần có trước:** [Replication](./01-replication.md), [Partition](../performance/05-partitioning.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. Ba shard là ba MySQL ở cổng 3321, 3322, 3323. Code Java chạy trên JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chưa cần sharding đâu](#1-chưa-cần-sharding-đâu)
2. [Chọn khóa chia](#2-chọn-khóa-chia)
3. [Định tuyến: hỏi máy nào?](#3-định-tuyến-hỏi-máy-nào)
4. [Những gì bạn vừa đánh mất](#4-những-gì-bạn-vừa-đánh-mất)
5. [Sinh mã không trùng](#5-sinh-mã-không-trùng)
6. [Thêm máy thứ tư](#6-thêm-máy-thứ-tư)
7. [Một giao dịch nằm trên hai máy](#7-một-giao-dịch-nằm-trên-hai-máy)
8. [Những chi tiết hay bị hỏi](#8-những-chi-tiết-hay-bị-hỏi)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Thư viện tỉnh có một tòa nhà. Sách nhiều lên, người ta kê thêm kệ, xây thêm tầng. Tới lúc không xây thêm được nữa, thư viện mở **ba tòa nhà** ở ba nơi.

Chia sách thế nào? Có ba ý kiến:

- **Theo chữ cái đầu tên tác giả.** Tòa 1 giữ A tới H. Nhưng tác giả họ Nguyễn chiếm gần một nửa: tòa 2 chật cứng, tòa 3 vắng tanh.
- **Theo năm nhập sách.** Đều đấy, nhưng ai cũng tìm **sách mới**, nên tòa mới nhất ngày nào cũng đông nghẹt.
- **Theo mã thẻ của người mượn.** Mỗi bạn đọc thuộc về một tòa, sách bạn ấy mượn, lịch sử của bạn ấy đều ở đó. Tới một nơi là đủ.

Họ chọn cách ba. Rồi chuyện khó tới. Giám đốc hỏi: "Cuốn nào được mượn nhiều nhất **toàn tỉnh**?". Phải gọi cả ba tòa, ghi lại, cộng tay.

Hai năm sau mở tòa thứ tư. Quy tắc "mã thẻ chia 3 lấy dư" đổi thành "chia 4 lấy dư". Ba phần tư số bạn đọc phải **chuyển hồ sơ**. Xe tải chạy cả tháng.

![Ba tòa thư viện, chia theo chữ cái thì lệch, theo mã thẻ thì đều](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-scaling/02-story.png)

Đối chiếu sang database:

- Mỗi tòa nhà là một **shard**.
- Mã thẻ là **khóa chia** (shard key).
- Tòa đông nghẹt là **hot shard**.
- Gọi cả ba tòa rồi cộng tay là **hỏi mọi shard rồi gộp**.
- Xe tải chạy cả tháng là **chia lại** (resharding).

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Shard** | Một máy giữ một phần dữ liệu | Một tòa thư viện |
| **Shard key** | Cột quyết định dòng nằm ở máy nào | Mã thẻ bạn đọc |
| **Router** | Nơi tính xem phải hỏi máy nào | Người chỉ đường ở cổng |
| **Scatter-gather** | Hỏi mọi máy rồi gộp kết quả | Gọi cả ba tòa, cộng lại |
| **Hot shard** | Một máy gánh nhiều hơn hẳn các máy khác | Tòa giữ sách mới |
| **Consistent hashing** | Cách băm để thêm máy chỉ phải chuyển ít | Thêm tòa mà ít người đổi chỗ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Biết khi nào mới cần, chọn khóa chia, định tuyến |
| **Lần hai** | 4, 5 | Hiểu những gì bị mất, sinh mã không trùng |
| **Khi ôn phỏng vấn** | 6, 7, 8 | Thêm máy, giao dịch hai máy, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chưa cần sharding đâu

Theo thứ tự rẻ trước, đắt sau:

| Bước | Làm gì | Thường được bao nhiêu |
| :---: | :--- | :--- |
| 1 | [Tối ưu truy vấn, index](../performance/03-query-optimization.md) | Gấp 10 tới 100 lần, tốn vài ngày |
| 2 | Máy mạnh hơn: thêm RAM, ổ NVMe | Gấp 2 tới 10, tốn một buổi tối |
| 3 | [Cache](../nosql/02-redis.md) cho dữ liệu đọc nhiều | Bớt 80 tới 95% lượt đọc |
| 4 | [Replica](./01-replication.md) cho phần đọc còn lại | Đọc tăng theo số máy |
| 5 | Dọn dữ liệu cũ, [partition](../performance/05-partitioning.md) | Bảng nhỏ lại |
| 6 | Tách theo chức năng: log một máy, đơn hàng một máy | Mỗi phần có trọn một máy |
| 7 | **Sharding** | Ghi tăng theo số máy. Tốn vài tháng, và phức tạp mãi mãi |

Một MySQL trên máy tốt chịu được vài nghìn tới vài chục nghìn lượt ghi mỗi giây, chứa vài TB. Đa số ứng dụng **không bao giờ** tới bước 7.

---

## 2. Chọn khóa chia

Ba tiêu chuẩn. Khóa chia tốt phải:

1. **Đều:** nhiều giá trị khác nhau, không giá trị nào chiếm quá nhiều.
2. **Có trong hầu hết câu truy vấn**, để chỉ phải hỏi một máy.
3. **Không bao giờ đổi**, vì đổi là phải chuyển dòng sang máy khác.

| Ứng dụng | Khóa tốt | Khóa tệ | Vì sao tệ |
| :--- | :--- | :--- | :--- |
| Bán hàng | `customer_id` | `status` | Chỉ vài giá trị, `DONE` chiếm 95% |
| Phần mềm cho nhiều công ty | `company_id` | `created_at` | Mọi lượt ghi hôm nay dồn vào một máy |
| Nhắn tin | `conversation_id` | `sender_id` | Mở một cuộc trò chuyện phải hỏi nhiều máy |

Kể cả khóa tốt cũng có ngoại lệ. Chia theo `customer_id` mà có một khách doanh nghiệp đặt 40% số đơn: đó là **khách nổi tiếng**, máy chứa họ thành hot shard. Cách xử lý: cho khách đó một máy riêng, hoặc chia nhỏ thêm riêng khách đó.

**Dữ liệu đi cùng nhau thì để cùng nhau.** `orders`, `order_items`, `payments` đều chia theo `customer_id`, dù `order_items` vốn không có cột đó: thêm vào. Nhờ vậy `JOIN` và transaction của **một khách** vẫn nằm trọn trên một máy.

Bảng nhỏ, ít đổi (`provinces`, `categories`) thì chép nguyên sang **mọi** shard.

![Các bảng của một khách nằm cùng một shard, bảng nhỏ chép khắp nơi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-scaling/02-shard-key.png)

---

## 3. Định tuyến: hỏi máy nào?

```java
static int shardOf(long customerId) {
    return (int) (customerId % SHARDS.size());
}
```

Chỉ có vậy. Mọi câu ghi, câu đọc đều đi qua nó:

```java
static void addOrder(long id, long customerId, int total) throws SQLException {
    Connection c = SHARDS.get(shardOf(customerId));                 // chọn đúng máy
    try (PreparedStatement ps = c.prepareStatement("INSERT INTO orders (id, customer_id, total) VALUES (?, ?, ?)")) {
        ps.setLong(1, id);
        ps.setLong(2, customerId);
        ps.setInt(3, total);
        ps.executeUpdate();
    }
}
```

Đổ 3000 đơn của 1000 khách vào ba MySQL:

**Kết quả:**

```text
Shard 0 (cổng 3321): 999 đơn của 333 khách
Shard 1 (cổng 3322): 1002 đơn của 334 khách
Shard 2 (cổng 3323): 999 đơn của 333 khách
```

### 3.1. Có khóa chia và không có khóa chia

Đơn của **một khách**: tính ra shard, hỏi một máy. Nhanh như chưa hề chia.

"Ba đơn lớn nhất **toàn hệ thống**": không biết nằm đâu, phải hỏi **cả ba**, mỗi máy lấy 3 đơn lớn nhất của nó, rồi gộp 9 đơn và chọn lại 3:

```java
static List<Order> top(int n) throws SQLException {
    List<Order> all = new ArrayList<>();
    for (Connection c : SHARDS)
        all.addAll(read(c, "SELECT id, customer_id, total FROM orders ORDER BY total DESC, id LIMIT ?", n));
    return all.stream()
              .sorted(Comparator.comparingInt(Order::total).reversed().thenComparingLong(Order::id))
              .limit(n).toList();
}
```

**Kết quả:**

```text
Đơn của khách 42 (hỏi shard 0): 3 đơn
Ba đơn lớn nhất toàn hệ thống (hỏi cả 3 shard):
    Order[id=2027, customerId=814, total=5049]
    Order[id=1081, customerId=440, total=5047]
    Order[id=135, customerId=66, total=5045]
```

Hỏi mọi máy thì câu trả lời **chậm bằng máy chậm nhất**, và một máy chết là cả câu hỏng. Phân trang còn tệ hơn: muốn trang 1000 thì mỗi máy phải gửi về **toàn bộ** 1000 trang đầu.

---

## 4. Những gì bạn vừa đánh mất

| Trước khi chia | Sau khi chia |
| :--- | :--- |
| `JOIN` bảng nào cũng được | Chỉ trong cùng một shard |
| Transaction bao trùm mọi thứ | Chỉ trong cùng một shard (mục 7) |
| `AUTO_INCREMENT` | Trùng số giữa các máy (mục 5) |
| `UNIQUE (email)` | Chỉ duy nhất **trong từng shard** |
| Khóa ngoại | Chỉ trong cùng một shard |
| `COUNT`, `SUM`, `ORDER BY` toàn bảng | Hỏi mọi máy rồi tự gộp |
| Một `ALTER TABLE` | Chạy trên từng máy, có máy xong máy chưa |
| Một bản sao lưu | Nhiều bản, và phải **cùng một thời điểm** |

Trung bình cũng là một cái bẫy: trung bình của ba trung bình **không phải** trung bình chung. Phải lấy `SUM` và `COUNT` từ từng máy rồi mới chia.

Cần báo cáo toàn hệ thống thì chép dữ liệu từ mọi shard về **một kho phân tích** riêng, đừng bắt các shard gánh.

---

## 5. Sinh mã không trùng

Ba máy đều có `AUTO_INCREMENT` thì cả ba đều có đơn số 1.

| Cách | Ưu | Nhược |
| :--- | :--- | :--- |
| Mỗi máy một bước nhảy: máy 1 sinh 1, 4, 7..., máy 2 sinh 2, 5, 8... | Rất dễ (`auto_increment_increment`) | Thêm máy thứ tư là rối |
| UUID ngẫu nhiên (v4) | Không cần phối hợp | 16 byte, không theo thứ tự nên [làm chậm khóa chính](../performance/01-innodb-architecture.md) |
| UUIDv7 | Không cần phối hợp, tăng dần theo giờ | 16 byte |
| **Snowflake** | 8 byte, tăng dần, không cần hỏi ai | Mỗi máy cần một số riêng, đồng hồ phải đúng |

Snowflake ghép ba thứ vào một số `long`:

```java
synchronized long next() {
    long now = System.currentTimeMillis();
    if (now == last) {
        seq = (seq + 1) & 4095;                                             // tối đa 4096 mã mỗi mili giây
        if (seq == 0) while ((now = System.currentTimeMillis()) <= last) { }   // hết thì chờ sang mili giây sau
    } else {
        seq = 0;
    }
    last = now;
    return (now - EPOCH) << 22 | machine << 12 | seq;                       // 41 bit giờ, 10 bit máy, 12 bit đếm
}
```

**Kết quả:**

```text
Máy 1: 130148326891851776
Máy 2: 130148326942187520
Máy 1: 130148326967349248   (5 ms sau, lớn hơn)
Một triệu mã, số mã khác nhau: 1000000
```

Số này lớn hơn 2^53, nên trả về cho JavaScript thì phải gửi dạng **chuỗi**, không thì vài chữ số cuối bị làm tròn.

---

## 6. Thêm máy thứ tư

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Với `customer_id % 3` đổi thành `% 4`, bao nhiêu khách phải chuyển sang máy khác? Đếm thử 100.000 khách, so với **vòng băm nhất quán**:

**Kết quả:**

```text
Chia lấy dư, 3 lên 4 shard:        75.0% khách phải chuyển nhà
Vòng băm nhất quán, 3 lên 4 shard: 20.4% khách phải chuyển nhà
Sau khi thêm D, mỗi shard giữ: {A=26726, B=26498, C=26367, D=20409}
```

**Vòng băm** hoạt động thế nào? Tưởng tượng một mặt đồng hồ. Mỗi máy được đặt ở **nhiều điểm** quanh vòng (ở đây là 200 điểm). Muốn tìm máy của một khách: băm mã khách ra một điểm, đi theo chiều kim đồng hồ, gặp máy nào trước thì thuộc máy đó. Thêm máy D chỉ là cắm thêm 200 điểm: chỉ những khách nằm ngay trước các điểm mới là đổi chủ.

```java
String of(long key) {
    var e = ring.ceilingEntry(hash("k" + key));             // ring là TreeMap: điểm đầu tiên từ đây trở đi
    return (e != null ? e : ring.firstEntry()).getValue();  // hết vòng thì quay lại đầu
}
```

[`TreeMap`](../../java-core/collections/16-tree-map.md) trong Java có sẵn đúng phép "tìm phần tử kế tiếp" này.

![Vòng băm: thêm một máy chỉ lấy đi vài cung nhỏ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-scaling/02-ring.png)

**Cách nhiều công ty chọn: shard ảo.** Chia sẵn thành 1024 phần từ ngày đầu (`customer_id % 1024`), và giữ một **bảng ánh xạ** phần nào ở máy nào. Lúc đầu 3 máy, mỗi máy giữ hơn 340 phần. Thêm máy thì chuyển vài trăm phần sang và sửa bảng ánh xạ. Công thức băm không bao giờ đổi. Redis Cluster làm đúng như vậy với 16.384 phần.

---

## 7. Một giao dịch nằm trên hai máy

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Khách 1 (shard 1) chuyển 300 cho khách 2 (shard 2). Trừ bên này xong, máy bên kia chết. Tiền biến mất.

### 7.1. Commit hai pha (2PC, XA)

Hỏi cả hai bên: "chuẩn bị xong chưa?". Cả hai nói xong rồi thì mới ra lệnh `COMMIT`.

**Trên máy giữ khách 1:**

```sql
XA START 'transfer-77';
UPDATE shop.wallets SET balance = balance - 300 WHERE customer_id = 1;
XA END 'transfer-77';
XA PREPARE 'transfer-77';        -- pha 1: hứa chắc chắn COMMIT được
```

**Trên máy giữ khách 2:**

```sql
XA START 'transfer-77';
UPDATE shop.wallets SET balance = balance + 300 WHERE customer_id = 2;
XA END 'transfer-77';
XA PREPARE 'transfer-77';
```

Cả hai đã hứa. Lúc này nếu người điều phối chết, hai máy **ngồi chờ, vẫn giữ khóa**. Danh sách các lời hứa đang treo:

```sql
XA RECOVER;
```

**Kết quả:**

```text
+----------+--------------+--------------+-------------+
| formatID | gtrid_length | bqual_length | data        |
+----------+--------------+--------------+-------------+
|        1 |           11 |            0 | transfer-77 |
+----------+--------------+--------------+-------------+
1 row in set
```

**Pha 2, trên cả hai máy:**

```sql
XA COMMIT 'transfer-77';

SELECT * FROM shop.wallets;
```

**Kết quả:**

```text
+-------------+---------+
| customer_id | balance |
+-------------+---------+
|           1 |     700 |
+-------------+---------+
1 row in set
```

```sql
XA COMMIT 'transfer-77';

SELECT * FROM shop.wallets;
```

**Kết quả:**

```text
+-------------+---------+
| customer_id | balance |
+-------------+---------+
|           2 |    1300 |
+-------------+---------+
1 row in set
```

Đúng, nhưng chậm, và kẹt khi người điều phối chết giữa chừng. Vì vậy web thường tránh nó.

### 7.2. Saga: làm từng bước, sai thì làm bù

1. Shard 1: trừ 300, ghi "đang chuyển, mã 77" trong **cùng** một transaction.
2. Gửi tin nhắn "cộng 300, mã 77" (đi qua [Kafka hoặc RabbitMQ](../../spring-boot/advanced/02-kafka.md)).
3. Shard 2: cộng 300, ghi "đã xử lý mã 77". Nhận trùng thì bỏ qua.
4. Không cộng được (tài khoản khóa)? Shard 1 **trả lại** 300.

Trong vài giây, tiền "đang trên đường". Ngân hàng thật cũng hiển thị như vậy. Đổi lại không ai giữ khóa chờ ai.

**Cách tốt nhất vẫn là chọn khóa chia sao cho ít phải làm chuyện này.**

---

## 8. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Có phải tự viết bộ định tuyến không?

Dự án thật thường dùng đồ có sẵn: **Vitess** (đứng trước MySQL, ứng dụng tưởng đang nói chuyện với một MySQL), **ShardingSphere** (thư viện Java hoặc proxy), **Citus** cho PostgreSQL. Hoặc chọn database tự chia từ đầu: TiDB, CockroachDB, MongoDB, Cassandra.

### 8.2. Tìm khách theo email khi chia theo `customer_id`?

Email không cho biết shard nào. Dùng một **bảng tra** riêng: `email → customer_id`, chia theo chính `email`. Hai lần hỏi, mỗi lần một máy. Bảng đó cũng là nơi bảo đảm email không trùng.

### 8.3. Sharding rồi có cần replica không?

Có. Mỗi shard cần replica của riêng nó, không thì có N máy là xác suất hỏng tăng N lần.

### 8.4. Chia theo khoảng hay chia theo băm?

Theo khoảng (`1` tới `1 triệu` ở máy A): đọc theo khoảng nhanh, dễ hiểu, nhưng khách mới dồn hết vào máy cuối. Theo băm: đều, nhưng mất khả năng đọc theo khoảng.

---

## 9. Đoán kết quả

### 9.1. Hỏi mấy máy?

Chia theo `customer_id`, 8 shard. (a) Đơn của khách 5 trong tháng này. (b) Chi tiết đơn số 991, chỉ biết `id`. (c) Tổng doanh thu hôm nay.

<details>
<summary><b>Xem đáp án</b></summary>

(a) 1 máy. (b) **8 máy**, vì không biết đơn đó của khách nào. Cách sửa: gói số shard vào trong mã đơn, hoặc luôn gửi kèm `customer_id`. (c) 8 máy, rồi cộng lại.

</details>

### 9.2. Trung bình

Shard A: 10 đơn, trung bình 100. Shard B: 90 đơn, trung bình 200. Trung bình chung?

<details>
<summary><b>Xem đáp án</b></summary>

(10 × 100 + 90 × 200) / 100 = **190**. Không phải 150.

</details>

---

## 10. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Một shard luôn 100% CPU, các shard khác rảnh | Khóa chia lệch, hoặc có khách nổi tiếng | Đổi khóa, tách khách đó ra riêng |
| Hai đơn cùng mã | `AUTO_INCREMENT` trên từng máy | Snowflake, UUIDv7 |
| Mọi câu đều hỏi tất cả shard | Khóa chia không có trong `WHERE` | Chọn lại khóa theo câu truy vấn thật |
| Thêm máy phải dừng hệ thống cả đêm | Chia lấy dư theo số máy | Shard ảo với bảng ánh xạ |
| Tiền trừ mà không cộng | Ghi hai máy không có giao thức | Saga có làm bù, hoặc 2PC |

---

## 11. Tóm tắt nhanh

- Sharding là bước cuối. Index, máy mạnh hơn, cache, replica, tách chức năng đi trước.
- Khóa chia: đều, có trong hầu hết truy vấn, không bao giờ đổi.
- Dữ liệu đi cùng nhau thì ở cùng shard. Bảng nhỏ thì chép khắp nơi.
- Có khóa chia: hỏi một máy. Không có: hỏi tất cả rồi gộp.
- Đừng chia lấy dư theo số máy. Dùng shard ảo hoặc vòng băm.
- Mất `JOIN`, transaction, `UNIQUE` toàn cục. Bù bằng thiết kế, saga, bảng tra.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Chấm khóa chia

Ứng dụng nghe nhạc, bảng `play_history` (người dùng, bài hát, giờ nghe). Chấm ba khóa: `user_id`, `song_id`, `played_at`.

<details>
<summary><b>Lời giải</b></summary>

`user_id`: tốt. Đều, và câu hay hỏi là "tôi vừa nghe gì". `song_id`: bài đang nổi làm một máy quá tải. `played_at`: mọi lượt ghi lúc này dồn vào một máy. Đếm lượt nghe theo bài thì gom bằng một luồng riêng, không hỏi các shard.

</details>

### 12.2. Vừa: Vì sao 75%?

Chứng minh rằng đổi từ `% 3` sang `% 4` thì 75% khách phải chuyển. Từ `% 4` sang `% 8` thì sao? Rút ra mẹo gì?

<details>
<summary><b>Lời giải</b></summary>

Xét 12 mã liên tiếp (0 tới 11, vì 12 là bội chung của 3 và 4). `k % 3 = k % 4` chỉ đúng với 0, 1, 2. Vậy 3 trên 12 ở lại, **75%** chuyển.

Từ 4 sang 8: `k % 8` hoặc bằng `k % 4`, hoặc bằng `k % 4 + 4`. Đúng **một nửa** ở lại, và nửa còn lại của mỗi máy đi trọn về **một** máy mới. Mẹo: nếu buộc phải dùng số dư thì luôn **gấp đôi** số máy, mỗi máy cũ tách làm hai.

</details>

### 12.3. Khó: Phỏng vấn thiết kế

"Hệ thống nhắn tin, 50 triệu người, 2 tỷ tin mỗi ngày. Thiết kế phần lưu trữ." Trình bày phần database.

<details>
<summary><b>Lời giải</b></summary>

**Con số trước:** 2 tỷ / 86.400 ≈ 23.000 tin mỗi giây, giờ cao điểm gấp 3 là 70.000. Mỗi tin 200 byte thì 400 GB một ngày, gần 150 TB một năm. Một máy không gánh nổi, lần này **thật sự** cần chia.

**Câu truy vấn chính:** mở một cuộc trò chuyện, lấy 50 tin mới nhất. Vậy khóa chia là `conversation_id`, khóa chính `(conversation_id, message_id)` với `message_id` kiểu Snowflake, tăng dần theo giờ. Mở trò chuyện là đọc một đoạn liền nhau trên **một** máy, [phân trang bằng con trỏ](../performance/04-pagination.md).

**Danh sách trò chuyện của tôi:** không có `conversation_id`, nên cần bảng thứ hai `user_conversations` chia theo `user_id`, có tin cuối và số tin chưa đọc. Gửi một tin là ghi hai nơi: tin nhắn ghi trước, bảng danh sách cập nhật sau qua hàng đợi. Trễ một giây không ai để ý.

**Nhóm rất đông:** nhóm 100.000 người thì không cập nhật 100.000 dòng danh sách mỗi tin. Với nhóm lớn, đọc trực tiếp từ nhóm khi người dùng mở ứng dụng.

**Lớn dần:** 4096 shard ảo ngay từ đầu, bảng ánh xạ, mỗi máy có 2 replica ở khu khác.

**Loại database:** ghi nhiều, đọc theo một khóa, không `JOIN`: hợp với Cassandra hoặc ScyllaDB hơn MySQL. Nói ra được đánh đổi này là điểm cộng.

</details>

---

## 13. Câu hỏi ôn tập

### Khi nào

<details>
<summary><b>Câu 1:</b> Sharding là gì?</summary>

Chia dữ liệu ra nhiều máy, mỗi máy giữ một phần.

</details>

<details>
<summary><b>Câu 2:</b> Sharding khác replication thế nào?</summary>

Replication mỗi máy giữ bản đầy đủ, sharding mỗi máy giữ một phần.

</details>

<details>
<summary><b>Câu 3:</b> Sharding giải quyết điều gì mà replica không làm được?</summary>

Tăng sức ghi và sức chứa.

</details>

<details>
<summary><b>Câu 4:</b> Nên thử những gì trước khi sharding?</summary>

Index, máy mạnh hơn, cache, replica, dọn dữ liệu cũ, tách theo chức năng.

</details>

<details>
<summary><b>Câu 5:</b> Sharding khác partition thế nào?</summary>

Partition nằm trên một máy, sharding trên nhiều máy.

</details>

### Khóa chia

<details>
<summary><b>Câu 6:</b> Ba tiêu chuẩn của khóa chia tốt?</summary>

Phân bố đều, có trong hầu hết truy vấn, không đổi giá trị.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao <code>status</code> là khóa chia tệ?</summary>

Quá ít giá trị, một giá trị chiếm gần hết.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao chia theo thời gian làm một máy nóng?</summary>

Mọi lượt ghi hiện tại đều vào máy giữ khoảng thời gian mới nhất.

</details>

<details>
<summary><b>Câu 9:</b> Hot shard là gì?</summary>

Máy phải gánh nhiều hơn hẳn các máy khác.

</details>

<details>
<summary><b>Câu 10:</b> Một khách chiếm 40% dữ liệu thì xử lý sao?</summary>

Cho máy riêng, hoặc chia nhỏ thêm riêng khách đó.

</details>

<details>
<summary><b>Câu 11:</b> Bảng nhỏ ít thay đổi nên để thế nào?</summary>

Chép nguyên sang mọi shard.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao thêm <code>customer_id</code> vào <code>order_items</code>?</summary>

Để chi tiết đơn nằm cùng shard với đơn và khách.

</details>

### Truy vấn

<details>
<summary><b>Câu 13:</b> Câu có khóa chia trong <code>WHERE</code> thì hỏi mấy máy?</summary>

Một máy.

</details>

<details>
<summary><b>Câu 14:</b> Scatter-gather là gì?</summary>

Hỏi mọi shard rồi gộp kết quả ở ứng dụng.

</details>

<details>
<summary><b>Câu 15:</b> Lấy 10 dòng lớn nhất toàn hệ thống thế nào?</summary>

Mỗi máy lấy 10 dòng lớn nhất, gộp lại rồi chọn 10.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao không lấy trung bình của các trung bình?</summary>

Số dòng mỗi máy khác nhau, phải cộng `SUM` và `COUNT` rồi mới chia.

</details>

<details>
<summary><b>Câu 17:</b> Tìm theo email khi chia theo <code>customer_id</code> thì làm sao?</summary>

Bảng tra riêng từ email sang `customer_id`.

</details>

<details>
<summary><b>Câu 18:</b> <code>UNIQUE (email)</code> trên từng shard có đủ không?</summary>

Không, hai shard có thể cùng có một email.

</details>

### Mã

<details>
<summary><b>Câu 19:</b> Vì sao không dùng <code>AUTO_INCREMENT</code> khi sharding?</summary>

Các máy sinh ra số trùng nhau.

</details>

<details>
<summary><b>Câu 20:</b> Mã Snowflake gồm những phần nào?</summary>

Thời gian, số máy, và bộ đếm trong mili giây.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao nên gửi mã Snowflake dạng chuỗi cho JavaScript?</summary>

Số lớn hơn 2^53 bị làm tròn.

</details>

<details>
<summary><b>Câu 22:</b> UUIDv7 hơn UUIDv4 ở điểm nào?</summary>

Tăng dần theo thời gian, thêm vào index nhanh hơn.

</details>

### Thêm máy

<details>
<summary><b>Câu 23:</b> Đổi từ <code>% 3</code> sang <code>% 4</code> thì bao nhiêu dữ liệu phải chuyển?</summary>

Khoảng 75%.

</details>

<details>
<summary><b>Câu 24:</b> Consistent hashing giúp gì?</summary>

Thêm một máy chỉ phải chuyển khoảng một phần N dữ liệu.

</details>

<details>
<summary><b>Câu 25:</b> Shard ảo là gì?</summary>

Chia sẵn thành rất nhiều phần cố định, rồi ánh xạ các phần vào máy.

</details>

<details>
<summary><b>Câu 26:</b> Redis Cluster có bao nhiêu phần?</summary>

16.384.

</details>

### Giao dịch

<details>
<summary><b>Câu 27:</b> Commit hai pha gồm hai pha nào?</summary>

Chuẩn bị ở mọi máy, rồi ra lệnh `COMMIT` cho mọi máy.

</details>

<details>
<summary><b>Câu 28:</b> Nhược điểm lớn của 2PC?</summary>

Người điều phối chết thì các máy giữ khóa ngồi chờ.

</details>

<details>
<summary><b>Câu 29:</b> Saga là gì?</summary>

Chuỗi các bước nhỏ, mỗi bước một transaction, sai thì chạy bước bù.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao bước nhận tin trong saga phải chịu được tin trùng?</summary>

Tin nhắn có thể được gửi lại nhiều lần.

</details>

---

| [« Bài 1: Replication](./01-replication.md) | [Về đầu trang](#bài-2-khi-một-máy-không-chứa-nổi-sharding) | [SQL và NoSQL »](../nosql/01-sql-vs-nosql.md) |
| :--- | :---: | ---: |
