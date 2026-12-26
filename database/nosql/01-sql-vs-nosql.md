# Bài 1: SQL hay NoSQL, chọn thế nào cho đúng? (SQL vs NoSQL)

> **Database · NoSQL · Bài 1/3**
>
> "Dự án mới, mình dùng MongoDB đi, nhanh hơn MySQL mà". Câu này sai ở hai chỗ, và cũng có một phần đúng. Bài này không cổ vũ bên nào. Nó cho bạn bốn câu hỏi, trả lời xong là biết nên dùng gì, và giải thích được vì sao.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể được bốn họ NoSQL và mỗi họ giỏi việc gì
- [x] Thấy cùng một bài toán viết theo kiểu bảng và kiểu tài liệu
- [x] Hiểu CAP mà không học vẹt
- [x] Trả lời "SQL hay NoSQL" bằng lý lẽ, không bằng cảm tính
- [x] Biết khi nào nên dùng nhiều loại cùng lúc

**Bản đồ bài học:**

```mermaid
mindmap
  root((SQL và NoSQL))
    Bốn họ NoSQL
      Khóa và giá trị
      Tài liệu
      Cột rộng
      Đồ thị
    Khác ở đâu
      Cấu trúc
      Quan hệ
      Giao dịch
      Cách lớn lên
    CAP
      Khi đứt mạng
      Chọn đúng hay chọn sống
    Chọn
      Hỏi câu truy vấn trước
      Dùng nhiều loại
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đọc mục 2 (cùng một bài viết, hai cách lưu) thật kỹ. Phần còn lại đều suy ra từ đó.
> 2. Với mỗi ứng dụng bạn hay dùng, đoán xem họ lưu thứ gì ở đâu.
> 3. Khi dạy, chia lớp làm hai phe tranh luận. Rồi đổi phe.

> [!NOTE]
> **Kiến thức cần có trước:** [JOIN](../sql/05-joins.md), [ACID](../sql/09-acid.md), [chuẩn hóa](../design/03-normalization.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. Các ví dụ MongoDB chạy bằng `mingo`, một thư viện JavaScript hiểu cú pháp truy vấn của MongoDB, **không phải** máy chủ MongoDB thật.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bốn họ NoSQL](#1-bốn-họ-nosql)
2. [Cùng một bài viết, hai cách lưu](#2-cùng-một-bài-viết-hai-cách-lưu)
3. [Bốn câu hỏi để chọn](#3-bốn-câu-hỏi-để-chọn)
4. [CAP, nói cho dễ hiểu](#4-cap-nói-cho-dễ-hiểu)
5. [Sáu lời đồn](#5-sáu-lời-đồn)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Nhà Hân có hai người giữ đồ.

**Mẹ** cất đồ theo loại. Áo một ngăn, quần một ngăn, tất một ngăn, có nhãn. Muốn đi học, Hân mở ba ngăn, lấy ba thứ. Nhưng hỏi "nhà mình còn mấy đôi tất?" thì mẹ trả lời ngay. Đổi hết nhãn áo thì sửa ở **một** ngăn.

**Ba** cất đồ theo dịp. Một túi "đi học thứ Hai": áo, quần, tất, đủ bộ. Xách túi là đi, năm giây. Nhưng hỏi "còn mấy đôi tất?" thì ba phải mở **từng túi** ra đếm. Và khi trường đổi mẫu áo, ba phải thay áo trong **mọi** túi, sót một túi là có hôm mặc sai.

Hỏi ai cất đồ giỏi hơn thì vô nghĩa. Phải hỏi: **mỗi sáng bạn làm gì nhiều nhất?**

![Mẹ xếp theo ngăn, ba xếp theo túi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-nosql/01-story.png)

Đối chiếu sang database:

- Cách của mẹ là **SQL**: mỗi thứ một bảng, cần thì `JOIN`.
- Cách của ba là **tài liệu** (document): những thứ dùng cùng nhau thì để cùng nhau.
- "Mở từng túi ra đếm" là câu truy vấn mà tài liệu **không được thiết kế** cho nó.
- "Sót một túi" là dữ liệu lặp lại, dễ lệch nhau.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **NoSQL** | Nhóm database không dùng mô hình bảng quan hệ | Mọi cách cất đồ không phải "theo ngăn" |
| **Schema** | Khuôn cố định của dữ liệu | Nhãn dán trên ngăn |
| **Document (tài liệu)** | Một cục dữ liệu JSON trọn vẹn | Một cái túi đủ bộ |
| **Embed (nhúng)** | Để dữ liệu con nằm trong dữ liệu cha | Bỏ tất vào túi |
| **CAP** | Khi đứt mạng, chọn đúng hay chọn sống | Hai nhà mất điện thoại, có dám quyết không? |
| **Eventual consistency** | Tạm thời lệch, rồi sẽ khớp | Chiều về thì cả nhà mới biết |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Biết bốn họ, so sánh hai cách lưu, chọn được |
| **Lần hai** | 5 | Hiểu những lời đồn sai |
| **Khi ôn phỏng vấn** | 4, 6 | Trả lời CAP và các câu phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bốn họ NoSQL

NoSQL không phải một thứ. Nó là tên gọi chung cho nhiều loại rất khác nhau:

| Họ | Lưu kiểu gì | Giỏi nhất việc gì | Đại diện |
| :--- | :--- | :--- | :--- |
| **Khóa và giá trị** | Một khóa, một giá trị | Cache, phiên đăng nhập, đếm | Redis, DynamoDB |
| **Tài liệu** | JSON lồng nhau | Dữ liệu mỗi món một kiểu, đọc trọn cục | MongoDB, Firestore |
| **Cột rộng** | Hàng tỷ dòng, chia sẵn theo khóa | Ghi cực nhiều: tin nhắn, số đo, log | Cassandra, ScyllaDB |
| **Đồ thị** | Điểm và đường nối | "Bạn của bạn của tôi", gợi ý, gian lận | Neo4j |

Ngoài bốn họ chính còn hai loại hay đi kèm: **công cụ tìm kiếm** (Elasticsearch: tìm theo từ, gần đúng, xếp hạng) và **vector** (tìm theo nghĩa, dùng với AI).

Mỗi loại bỏ bớt vài khả năng của SQL để cực giỏi một việc. **Không loại nào thay được SQL ở mọi việc.**

![Bốn họ NoSQL và việc mỗi họ giỏi nhất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-nosql/01-families.png)

---

## 2. Cùng một bài viết, hai cách lưu

Trang blog: mỗi bài có tác giả, vài nhãn, nhiều bình luận.

### 2.1. Kiểu bảng

<details>
<summary><b>Bấm để mở script tạo dữ liệu</b> (chép toàn bộ và chạy một lần)</summary>

```sql
CREATE TABLE authors (id INT PRIMARY KEY, name VARCHAR(30) NOT NULL);
CREATE TABLE posts (id INT PRIMARY KEY, author_id INT NOT NULL, title VARCHAR(100) NOT NULL, FOREIGN KEY (author_id) REFERENCES authors (id));
CREATE TABLE post_tags (post_id INT, tag VARCHAR(20), PRIMARY KEY (post_id, tag), FOREIGN KEY (post_id) REFERENCES posts (id));
CREATE TABLE comments (id INT PRIMARY KEY AUTO_INCREMENT, post_id INT NOT NULL, author_id INT NOT NULL, body VARCHAR(200) NOT NULL, FOREIGN KEY (post_id) REFERENCES posts (id), FOREIGN KEY (author_id) REFERENCES authors (id));

INSERT INTO authors VALUES (1, 'An'), (2, 'Bình'), (3, 'Chi');
INSERT INTO posts VALUES (10, 1, 'Học SQL'), (11, 2, 'Học Redis');
INSERT INTO post_tags VALUES (10, 'database'), (10, 'sql'), (11, 'database');
INSERT INTO comments (post_id, author_id, body) VALUES (10, 2, 'Hay quá'), (10, 3, 'Cảm ơn bạn'), (11, 1, 'Đợi mãi');
```

</details>

Hiện một trang bài viết: ba câu truy vấn, bốn bảng.

```sql
SELECT p.title, a.name AS author FROM posts AS p JOIN authors AS a ON a.id = p.author_id WHERE p.id = 10;

SELECT tag FROM post_tags WHERE post_id = 10;

SELECT a.name, c.body FROM comments AS c JOIN authors AS a ON a.id = c.author_id WHERE c.post_id = 10;
```

**Kết quả:**

```text
+---------+--------+
| title   | author |
+---------+--------+
| Học SQL | An     |
+---------+--------+
1 row in set

+----------+
| tag      |
+----------+
| database |
| sql      |
+----------+
2 rows in set

+------+------------+
| name | body       |
+------+------------+
| Bình | Hay quá    |
| Chi  | Cảm ơn bạn |
+------+------------+
2 rows in set
```

### 2.2. Kiểu tài liệu

```js
db.posts.insertMany([
  {
    _id: 10,
    title: 'Học SQL',
    author: { id: 1, name: 'An' },
    tags: ['database', 'sql'],
    comments: [
      { by: 'Bình', body: 'Hay quá' },
      { by: 'Chi', body: 'Cảm ơn bạn' }
    ]
  },
  {
    _id: 11,
    title: 'Học Redis',
    author: { id: 2, name: 'Bình' },
    tags: ['database'],
    comments: [{ by: 'An', body: 'Đợi mãi' }]
  }
]);
```

Hiện một trang: **một** câu, có đủ mọi thứ.

```js
db.posts.findOne({ _id: 10 });
```

**Kết quả:**

```text
{
  _id: 10,
  title: 'Học SQL',
  author: { id: 1, name: 'An' },
  tags: [ 'database', 'sql' ],
  comments: [ { by: 'Bình', body: 'Hay quá' }, { by: 'Chi', body: 'Cảm ơn bạn' } ]
}
```

### 2.3. Giờ đổi câu hỏi

**"Bình đã viết những bình luận nào?"**

SQL: thêm một điều kiện, có index là nhanh:

```sql
SELECT p.title, c.body FROM comments AS c JOIN posts AS p ON p.id = c.post_id WHERE c.author_id = 2;
```

**Kết quả:**

```text
+---------+---------+
| title   | body    |
+---------+---------+
| Học SQL | Hay quá |
+---------+---------+
1 row in set
```

Tài liệu: phải bới trong mảng của từng bài, tách ra, rồi lọc:

```js
db.posts.aggregate([
  { $unwind: '$comments' },
  { $match: { 'comments.by': 'Bình' } },
  { $project: { _id: 0, title: 1, body: '$comments.body' } }
]);
```

**Kết quả:**

```text
[ { title: 'Học SQL', body: 'Hay quá' } ]
```

**"An đổi tên thành An Nguyễn."**

SQL: sửa **một** dòng. Tài liệu: sửa ở mọi bài An viết, và mọi bình luận của An. Sót là lệch.

![Trang bài viết thì tài liệu thắng, câu hỏi ngược thì bảng thắng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-nosql/01-two-ways.png)

**Đây là toàn bộ câu chuyện SQL và NoSQL:**

> SQL tổ chức theo **dữ liệu là gì**, câu hỏi nào cũng trả lời được, tương đối nhanh.
> NoSQL tổ chức theo **câu hỏi bạn sẽ hỏi**, câu đó cực nhanh, câu khác thì vất vả.

---

## 3. Bốn câu hỏi để chọn

| Câu hỏi | Nghiêng về SQL | Nghiêng về NoSQL |
| :--- | :--- | :--- |
| 1. Đã biết hết các câu truy vấn chưa? | Chưa, còn thay đổi | Rồi, vài câu cố định, gọi rất nhiều |
| 2. Dữ liệu liên quan chằng chịt? | Có, cần `JOIN`, cần tổng hợp | Ít, mỗi cục gần như độc lập |
| 3. Sai một đồng có được không? | Không: tiền, vé, kho | Lệch vài giây chấp nhận được |
| 4. Một máy có gánh nổi không? | Nổi, và thường là vậy | Không, cần hàng chục máy ghi |

**Mặc định hợp lý cho đa số dự án: bắt đầu bằng MySQL hoặc PostgreSQL.** Lý do rất đời thường: lúc mới làm, bạn chưa biết ngày mai khách sẽ hỏi gì, mà SQL trả lời được câu chưa biết trước. Cần chỗ linh hoạt thì có [cột JSON](../sql/14-json-data.md).

Khi nào chọn khác ngay từ đầu:

- Cache, phiên đăng nhập, bảng xếp hạng: **Redis**, đứng **bên cạnh** SQL.
- Danh mục sản phẩm mỗi loại vài chục thuộc tính khác nhau: **MongoDB** hợp, SQL + JSON cũng ổn.
- Hàng tỷ tin nhắn, số đo cảm biến: **Cassandra**.
- Ô tìm kiếm gõ sai chính tả vẫn ra: **Elasticsearch**.

**Dùng nhiều loại cùng lúc** là chuyện bình thường (polyglot persistence): đơn hàng ở MySQL, cache ở Redis, tìm kiếm ở Elasticsearch. Quy tắc giữ cho khỏi rối: **chỉ một nơi là gốc**, các nơi khác chép từ đó và dựng lại được.

---

## 4. CAP, nói cho dễ hiểu

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Hai máy cùng giữ dữ liệu, ở hai thành phố. **Đường mạng giữa chúng đứt.** Một khách tới máy A đổi địa chỉ. Máy A làm gì?

| Chọn | Máy A làm | Được | Mất |
| :--- | :--- | :--- | :--- |
| **CP** (đúng) | Từ chối: "xin thử lại sau" | Không bao giờ có hai sự thật | Khách không dùng được |
| **AP** (sống) | Nhận, chừng nào nối lại thì đồng bộ | Khách luôn dùng được | Tạm thời hai máy nói khác nhau, có thể xung đột |

C là **Consistency** (đọc ở đâu cũng thấy bản mới nhất), A là **Availability** (hỏi là có trả lời), P là **Partition tolerance** (đứt mạng vẫn chạy).

Hai điều hay bị nói sai:

1. **Không phải "chọn 2 trong 3".** Mạng chắc chắn sẽ có lúc đứt, nên P là bắt buộc. Lựa chọn thật chỉ có một: **khi đứt mạng**, chọn C hay A.
2. **Chữ C này không phải chữ C trong [ACID](../sql/09-acid.md).** C của ACID là "dữ liệu không vi phạm luật". C của CAP là "mọi máy thấy cùng một thứ".

Lúc mạng bình thường, vẫn còn một đánh đổi nữa: **chờ** máy kia chép xong rồi mới trả lời (chậm mà chắc), hay trả lời luôn (nhanh mà có thể cũ). Đúng là chuyện đồng bộ và không đồng bộ ở bài [replication](../scaling/01-replication.md). Phần bổ sung này có tên là **PACELC**.

**BASE** là cách nói ngược lại với ACID: *Basically Available, Soft state, Eventually consistent*. Dịch nôm na: luôn trả lời, tạm thời có thể lệch, rồi sẽ khớp. Số lượt thích thì BASE là đủ. Số dư thì không.

---

## 5. Sáu lời đồn

| Lời đồn | Thật ra |
| :--- | :--- |
| "NoSQL nhanh hơn SQL" | Đọc **một cục theo khóa** thì nhanh. MySQL đọc theo khóa chính cũng dưới 1 ms. Khác biệt lớn thường tới từ index |
| "NoSQL không có schema" | Có, chỉ là nó **nằm trong code** của bạn. Bản ghi cũ thiếu trường thì code phải tự lo |
| "SQL không mở rộng được" | Một máy tốt gánh được phần lớn ứng dụng. Cần hơn thì có Vitess, Citus, TiDB |
| "NoSQL không có transaction" | MongoDB có transaction nhiều tài liệu từ bản 4.0. Redis có `MULTI`, có Lua |
| "Dữ liệu dạng JSON thì phải dùng MongoDB" | MySQL và PostgreSQL đều có cột JSON, đánh index được |
| "Công ty lớn dùng thì mình cũng nên dùng" | Họ có bài toán của họ và một đội ngũ vận hành. Bạn có 200 người dùng |

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. NoSQL viết tắt của gì?

"Not **Only** SQL". Nhiều loại giờ còn có ngôn ngữ truy vấn rất giống SQL, như CQL của Cassandra.

### 6.2. MySQL là CP hay AP?

Một máy thì CAP không áp dụng. Với replica không đồng bộ: ghi chỉ ở một máy, đọc ở replica có thể cũ. Chuyển máy khi hỏng có thể mất vài giao dịch. Gắn cho nó một chữ cái là quá đơn giản hóa, và nói được điều này khi phỏng vấn là một điểm cộng.

### 6.3. NewSQL là gì?

Database vẫn dùng SQL và transaction đầy đủ, nhưng tự chia dữ liệu ra nhiều máy: Google Spanner, CockroachDB, TiDB. Đổi lại mỗi giao dịch chậm hơn vì các máy phải hỏi ý kiến nhau.

### 6.4. Chuyển từ MongoDB sang SQL (hoặc ngược lại) có khó không?

Khó hơn tưởng. Không phải vì chép dữ liệu, mà vì **mọi câu truy vấn** trong code đều phải viết lại. Vì vậy quyết định này đáng để suy nghĩ vài ngày.

---

## 7. Đoán kết quả

### 7.1. Chọn gì?

(a) Phần mềm kế toán. (b) Giỏ hàng tạm của khách chưa đăng nhập. (c) Vị trí của 100.000 tài xế, cập nhật 5 giây một lần. (d) Gợi ý "người bạn có thể quen".

<details>
<summary><b>Xem đáp án</b></summary>

(a) SQL, không bàn cãi. (b) Redis có hạn sử dụng, hoặc lưu ngay ở trình duyệt. (c) Vị trí **hiện tại**: Redis (có lệnh về tọa độ). **Lịch sử** di chuyển: Cassandra hoặc bảng có partition theo ngày. (d) Quy mô nhỏ thì SQL tự nối là đủ, lớn và đi sâu nhiều bậc thì đồ thị.

</details>

### 7.2. CP hay AP?

Hệ thống bán vé xem phim, hai trung tâm dữ liệu mất liên lạc với nhau. Trung tâm A có nên tiếp tục bán ghế không?

<details>
<summary><b>Xem đáp án</b></summary>

Bán tiếp thì có thể **hai người một ghế**. Với vé, thường chọn CP: tạm ngừng bán ở bên thiểu số. Hoặc chia trước: mỗi trung tâm được giao riêng một nửa số ghế, đứt mạng thì ai bán phần nấy. Thiết kế khéo thì khỏi phải chọn.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Dùng MongoDB mà code đầy `$lookup` | Dữ liệu vốn là quan hệ | Đáng lẽ dùng SQL. Hoặc nhúng lại cho đúng |
| Tên người dùng mỗi nơi một kiểu | Chép dữ liệu nhiều chỗ mà không có cách đồng bộ | Chỉ một nơi là gốc, sự kiện báo cho nơi khác |
| Tài liệu cũ thiếu trường, code lỗi `null` | "Không có schema" | Bật kiểm tra schema, điền dữ liệu cũ |
| Dự án nhỏ mà 5 loại database | Chọn công nghệ trước, bài toán sau | Bắt đầu với một, thêm khi có lý do đo được |
| Redis khởi động lại, mất giỏ hàng | Dùng cache làm nơi lưu chính | Dữ liệu quan trọng phải có ở nơi bền vững |

---

## 9. Tóm tắt nhanh

- NoSQL có bốn họ: khóa và giá trị, tài liệu, cột rộng, đồ thị.
- SQL tổ chức theo dữ liệu. NoSQL tổ chức theo câu hỏi.
- Mặc định chọn SQL. Thêm loại khác khi có lý do rõ ràng.
- CAP: khi đứt mạng, chọn đúng hay chọn sống.
- "Không có schema" nghĩa là schema nằm trong code.
- Dùng nhiều loại thì chỉ một nơi là gốc.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Ghép đôi

Ghép: Redis, MongoDB, Cassandra, Neo4j, Elasticsearch với: (1) tìm "điện thoai samsum" vẫn ra kết quả, (2) mã OTP hết hạn sau 2 phút, (3) phát hiện vòng chuyển tiền qua 6 tài khoản, (4) hồ sơ khám bệnh mỗi khoa một mẫu, (5) 2 triệu số đo nhiệt độ mỗi phút.

<details>
<summary><b>Xem đáp án</b></summary>

(1) Elasticsearch, (2) Redis, (3) Neo4j, (4) MongoDB, (5) Cassandra.

</details>

### 10.2. Vừa: Viết thành tài liệu

Chuyển đơn hàng này sang kiểu tài liệu: đơn 501 của khách Lan (0901...), gồm 2 bút giá 5, 1 balo giá 350. Cái gì nhúng, cái gì chỉ lưu mã? Vì sao?

<details>
<summary><b>Lời giải</b></summary>

```js
db.orders.insertOne({
  _id: 501,
  customer: { id: 42, name: 'Lan', phone: '0901000000' },
  items: [
    { product_id: 1, name: 'Bút', price: 5, quantity: 2 },
    { product_id: 9, name: 'Balo', price: 350, quantity: 1 }
  ],
  total: 360,
  status: 'NEW'
});

db.orders.findOne({ _id: 501 }, { 'items.name': 1, total: 1 });
```

**Kết quả:**

```text
{ acknowledged: true, insertedId: 501 }

{ _id: 501, items: [ { name: 'Bút' }, { name: 'Balo' } ], total: 360 }
```

Nhúng món hàng: luôn đọc cùng đơn, số lượng có hạn. Chép cả **tên và giá** lúc mua: đơn cũ không được đổi khi sản phẩm tăng giá, nên đây không phải dữ liệu thừa. Giữ `product_id`, `customer.id` để tra ngược khi cần.

</details>

### 10.3. Khó: Bảo vệ lựa chọn

Khởi nghiệp giao đồ ăn, 3 lập trình viên, dự kiến 5000 đơn một ngày sau một năm. Trưởng nhóm muốn: MongoDB cho đơn hàng, Cassandra cho lịch sử, Neo4j cho gợi ý. Viết ý kiến của bạn.

<details>
<summary><b>Lời giải</b></summary>

**Con số:** 5000 đơn một ngày là chưa tới 1 đơn mỗi giây, giờ cao điểm cỡ 1 tới 2. Một MySQL nhỏ gánh được gấp hàng nghìn lần thế.

**Bản chất dữ liệu:** khách, quán, món, đơn, tài xế, thanh toán, khuyến mãi: liên quan chằng chịt, có tiền. Báo cáo sẽ đổi mỗi tuần. Cả bốn câu hỏi ở mục 3 đều nghiêng về SQL.

**Chi phí thật:** ba loại database là ba thứ phải sao lưu, theo dõi, nâng cấp, học. Với 3 người, đó là một phần ba sức lực.

**Đề xuất:** PostgreSQL hoặc MySQL cho tất cả. Redis cho phiên đăng nhập và vị trí tài xế hiện tại. Gợi ý món: một câu SQL "món hay được đặt cùng nhau", tính mỗi đêm. Đặt mốc để xem lại: khi ghi vượt 2000 lượt mỗi giây, hoặc bảng vượt 500 GB.

**Giữ đường lui:** truy cập dữ liệu qua lớp repository, để sau này tách riêng phần nào cũng được.

</details>

---

## 11. Câu hỏi ôn tập

### NoSQL

<details>
<summary><b>Câu 1:</b> NoSQL là gì?</summary>

Nhóm database không dùng mô hình bảng quan hệ, viết tắt của "Not Only SQL".

</details>

<details>
<summary><b>Câu 2:</b> Bốn họ NoSQL chính?</summary>

Khóa và giá trị, tài liệu, cột rộng, đồ thị.

</details>

<details>
<summary><b>Câu 3:</b> Redis thuộc họ nào, giỏi việc gì?</summary>

Khóa và giá trị. Cache, phiên đăng nhập, đếm, xếp hạng.

</details>

<details>
<summary><b>Câu 4:</b> MongoDB thuộc họ nào?</summary>

Tài liệu.

</details>

<details>
<summary><b>Câu 5:</b> Cassandra hợp với loại dữ liệu nào?</summary>

Ghi cực nhiều, đọc theo khóa: tin nhắn, số đo, log.

</details>

<details>
<summary><b>Câu 6:</b> Khi nào nên nghĩ tới database đồ thị?</summary>

Khi câu hỏi đi qua nhiều bậc quan hệ, như bạn của bạn.

</details>

<details>
<summary><b>Câu 7:</b> Tìm kiếm gần đúng, sai chính tả thì dùng gì?</summary>

Công cụ tìm kiếm như Elasticsearch.

</details>

### So sánh

<details>
<summary><b>Câu 8:</b> Khác biệt gốc giữa SQL và NoSQL?</summary>

SQL tổ chức theo dữ liệu, NoSQL tổ chức theo câu hỏi sẽ hỏi.

</details>

<details>
<summary><b>Câu 9:</b> Ưu điểm lớn của kiểu tài liệu?</summary>

Đọc một cục là đủ, không phải `JOIN`.

</details>

<details>
<summary><b>Câu 10:</b> Nhược điểm của việc nhúng dữ liệu?</summary>

Dữ liệu lặp lại, đổi một chỗ phải sửa nhiều nơi.

</details>

<details>
<summary><b>Câu 11:</b> "Không có schema" nghĩa là gì trong thực tế?</summary>

Schema nằm trong code, code phải tự lo bản ghi cũ.

</details>

<details>
<summary><b>Câu 12:</b> NoSQL có luôn nhanh hơn SQL không?</summary>

Không, chỉ nhanh ở đúng câu hỏi nó được thiết kế.

</details>

<details>
<summary><b>Câu 13:</b> MongoDB có transaction không?</summary>

Có, nhiều tài liệu từ bản 4.0.

</details>

<details>
<summary><b>Câu 14:</b> Dữ liệu JSON có bắt buộc phải dùng MongoDB không?</summary>

Không, MySQL và PostgreSQL có cột JSON đánh index được.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao đơn hàng nên chép tên và giá sản phẩm lúc mua?</summary>

Đơn cũ không được thay đổi khi sản phẩm đổi giá.

</details>

### CAP

<details>
<summary><b>Câu 16:</b> C, A, P là gì?</summary>

Mọi máy thấy cùng dữ liệu, luôn có trả lời, vẫn chạy khi đứt mạng.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao nói "chọn 2 trong 3" là không chính xác?</summary>

Đứt mạng là chắc chắn xảy ra, nên chỉ chọn giữa C và A khi đó.

</details>

<details>
<summary><b>Câu 18:</b> Hệ thống CP làm gì khi đứt mạng?</summary>

Từ chối phục vụ ở một bên để không có hai sự thật.

</details>

<details>
<summary><b>Câu 19:</b> Hệ thống AP làm gì khi đứt mạng?</summary>

Vẫn nhận, rồi đồng bộ khi nối lại.

</details>

<details>
<summary><b>Câu 20:</b> Chữ C trong CAP và ACID có giống nhau không?</summary>

Không. Một bên là mọi máy thấy như nhau, một bên là không vi phạm ràng buộc.

</details>

<details>
<summary><b>Câu 21:</b> Eventual consistency nghĩa là gì?</summary>

Tạm thời có thể lệch, sau một lúc sẽ khớp.

</details>

<details>
<summary><b>Câu 22:</b> BASE là gì?</summary>

Luôn sẵn sàng, trạng thái mềm, cuối cùng sẽ nhất quán.

</details>

<details>
<summary><b>Câu 23:</b> PACELC bổ sung điều gì cho CAP?</summary>

Lúc mạng bình thường vẫn phải chọn giữa nhanh và nhất quán.

</details>

### Lựa chọn

<details>
<summary><b>Câu 24:</b> Bốn câu hỏi để chọn loại database?</summary>

Đã biết hết truy vấn chưa, dữ liệu liên quan nhiều không, sai được không, một máy gánh nổi không.

</details>

<details>
<summary><b>Câu 25:</b> Mặc định nên bắt đầu bằng gì?</summary>

Một database SQL.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao SQL hợp với dự án mới?</summary>

Trả lời được cả những câu hỏi chưa biết trước.

</details>

<details>
<summary><b>Câu 27:</b> Polyglot persistence là gì?</summary>

Dùng nhiều loại database, mỗi loại cho việc nó giỏi.

</details>

<details>
<summary><b>Câu 28:</b> Quy tắc khi dùng nhiều loại cùng lúc?</summary>

Chỉ một nơi là gốc, các nơi khác chép và dựng lại được.

</details>

<details>
<summary><b>Câu 29:</b> NewSQL là gì?</summary>

Database có SQL và transaction đầy đủ, tự chia dữ liệu ra nhiều máy.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao đổi loại database giữa chừng rất tốn công?</summary>

Phải viết lại mọi câu truy vấn trong code.

</details>

---

| [« Sharding](../scaling/02-sharding.md) | [Về đầu trang](#bài-1-sql-hay-nosql-chọn-thế-nào-cho-đúng-sql-vs-nosql) | [Bài 2: Redis »](./02-redis.md) |
| :--- | :---: | ---: |
