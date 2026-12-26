# Bài 3: MongoDB, lưu cả cục JSON (MongoDB)

> **Database · NoSQL · Bài 3/3**
>
> Bạn đã biết SQL. Vậy học MongoDB không phải học từ đầu, mà là học **hai điều khác**: cách viết câu truy vấn bằng JSON, và cách quyết định thứ gì nhét chung vào một tài liệu. Điều thứ nhất mất một buổi chiều. Điều thứ hai mới là thứ quyết định dự án của bạn sống hay chết.

**Sau bài này bạn sẽ nắm được:**

- [x] Thêm, tìm, sửa, xóa bằng cú pháp của MongoDB
- [x] Dịch qua lại giữa SQL và MongoDB
- [x] Viết aggregation pipeline thay cho `GROUP BY` và `JOIN`
- [x] Quyết định nhúng hay tham chiếu, có quy tắc rõ ràng
- [x] Biết index, transaction và độ an toàn khi ghi trong MongoDB

**Bản đồ bài học:**

```mermaid
mindmap
  root((MongoDB))
    CRUD
      insert
      find
      update
      delete
    Pipeline
      match
      group
      unwind
      lookup
    Thiết kế
      Nhúng
      Tham chiếu
      Mảng không giới hạn
    Vận hành
      Index
      Transaction
      Replica set
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Cài MongoDB bằng Docker, mở `mongosh`, gõ lại từng câu.
> 2. Với mỗi câu, tự nói ra câu SQL tương đương trước khi xem bảng ở mục 2.
> 3. Mục 4 (nhúng hay tham chiếu) là phần đáng thảo luận nhất. Mỗi nhóm thiết kế một ứng dụng rồi phản biện nhau.

> [!NOTE]
> **Kiến thức cần có trước:** [SQL và NoSQL](./01-sql-vs-nosql.md), JSON.
>
> **Nói rõ về cách kiểm chứng:** kết quả các câu `insert`, `find`, `update`, `delete`, `aggregate` trong bài được chạy bằng `mingo` 7.2, một thư viện JavaScript cài đặt lại ngôn ngữ truy vấn của MongoDB. Phần index, transaction, replica set (mục 5, 6) cần máy chủ MongoDB thật nên **chỉ trình bày, chưa chạy ở đây**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Thêm, tìm, sửa, xóa](#1-thêm-tìm-sửa-xóa)
2. [Dịch từ SQL sang MongoDB](#2-dịch-từ-sql-sang-mongodb)
3. [Aggregation pipeline](#3-aggregation-pipeline)
4. [Nhúng hay tham chiếu?](#4-nhúng-hay-tham-chiếu)
5. [Index](#5-index)
6. [An toàn dữ liệu](#6-an-toàn-dữ-liệu)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Phòng khám của bác sĩ Lam có hai kiểu hồ sơ.

Kiểu cũ: một tủ "thông tin bệnh nhân", một tủ "lần khám", một tủ "đơn thuốc", một tủ "xét nghiệm". Bệnh nhân tới, cô y tá đi **bốn tủ**, ghép lại.

Kiểu mới: mỗi bệnh nhân **một bìa hồ sơ**, trong đó có mọi thứ. Rút một bìa là xong. Khoa mắt có thêm tờ đo thị lực, khoa răng có sơ đồ hàm: mỗi bìa một khác, không sao.

Chạy tốt được hai năm, rồi gặp bác Tám. Bác khám mỗi tuần, bìa dày bằng viên gạch, mỗi lần lấy ra phải bê bằng hai tay. Bác sĩ chỉ cần xem **ba lần khám gần nhất**.

Và khi thuốc X bị thu hồi, câu hỏi "những ai đang uống thuốc X?" làm cả phòng khám phải mở **từng bìa**.

Cô y tá đặt luật: bìa giữ thông tin chính và **3 lần khám gần nhất**. Các lần cũ cất ở tủ riêng, ghi mã bệnh nhân. Và làm một **cuốn mục lục thuốc**.

![Bìa hồ sơ gọn, và bìa hồ sơ dày như viên gạch](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-nosql/03-story.png)

Đối chiếu sang MongoDB:

- Một bìa hồ sơ là một **document**, cả tủ là một **collection**.
- Bìa dày như gạch là **mảng lớn không giới hạn**.
- Tủ riêng ghi mã bệnh nhân là **tham chiếu**.
- Cuốn mục lục thuốc là **index** trên mảng.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Document** | Một bản ghi dạng JSON | Một bìa hồ sơ |
| **Collection** | Tập hợp các document, gần như "bảng" | Cả tủ hồ sơ |
| **`_id`** | Khóa chính, luôn có | Mã bệnh nhân |
| **Pipeline** | Chuỗi các bước xử lý, ra của bước này là vào của bước sau | Dây chuyền |
| **Embed / Reference** | Nhúng vào trong / chỉ ghi mã | Để trong bìa / cất tủ riêng |
| **BSON** | JSON dạng nhị phân, có thêm kiểu ngày, số thập phân | Bản hồ sơ đánh máy gọn |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4 | Thêm, tìm, sửa được, và biết khi nào nhúng |
| **Lần hai** | 3, 5 | Viết pipeline, đánh index |
| **Khi ôn phỏng vấn** | 6, 7 | Transaction, an toàn khi ghi, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Thêm, tìm, sửa, xóa

```bash
docker run -d --name mongo -p 27017:27017 mongo:8
docker exec -it mongo mongosh shop
```

Không cần `CREATE DATABASE`, không cần `CREATE TABLE`. Thêm là có:

```js
db.products.insertMany([
  { _id: 1, name: 'Bút bi', price: 5, stock: 100, tags: ['văn phòng', 'rẻ'] },
  { _id: 2, name: 'Balo', price: 350, stock: 8, tags: ['đi học'], colors: ['đen', 'xanh'] },
  { _id: 3, name: 'Đèn bàn', price: 220, stock: 0, tags: ['văn phòng'], spec: { watt: 9, usb: true } },
  { _id: 4, name: 'Vở', price: 12, stock: 60, tags: ['đi học', 'rẻ'] }
]);
```

Balo có `colors`, đèn có `spec`, bút thì không. Không ai phàn nàn.

### 1.1. Tìm

```js
db.products.find({ price: { $lt: 100 }, stock: { $gt: 0 } }, { name: 1, price: 1 }).sort({ price: -1 });
db.products.find({ tags: 'văn phòng' }, { name: 1 });
db.products.find({ 'spec.usb': true }, { name: 1 });
db.products.find({ colors: { $exists: false } }, { _id: 0, name: 1 });
```

**Kết quả:**

```text
[ { _id: 4, name: 'Vở', price: 12 }, { _id: 1, name: 'Bút bi', price: 5 } ]

[ { _id: 1, name: 'Bút bi' }, { _id: 3, name: 'Đèn bàn' } ]

[ { _id: 3, name: 'Đèn bàn' } ]

[ { name: 'Bút bi' }, { name: 'Đèn bàn' }, { name: 'Vở' } ]
```

- Điều kiện là một object. Nhiều trường nằm cạnh nhau nghĩa là **AND**.
- `tags: 'văn phòng'` khớp khi mảng **có chứa** giá trị đó.
- Trường lồng nhau dùng dấu chấm, phải để trong dấu nháy.
- Object thứ hai là các cột muốn lấy. `_id` luôn đi kèm trừ khi ghi `_id: 0`.

### 1.2. Sửa

```js
db.products.updateOne({ _id: 2 }, { $set: { price: 320 }, $inc: { stock: -1 }, $push: { tags: 'giảm giá' } });
db.products.updateMany({ tags: 'rẻ' }, { $set: { free_ship: false } });
db.products.findOne({ _id: 2 });
```

**Kết quả:**

```text
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}

{
  acknowledged: true,
  insertedId: null,
  matchedCount: 2,
  modifiedCount: 2,
  upsertedCount: 0
}

{
  _id: 2,
  name: 'Balo',
  price: 320,
  stock: 7,
  tags: [ 'đi học', 'giảm giá' ],
  colors: [ 'đen', 'xanh' ]
}
```

`$set` sửa vài trường, `$inc` cộng trừ, `$push` thêm vào mảng, `$pull` bỏ khỏi mảng, `$unset` bỏ hẳn trường. Mỗi lần sửa **một document** là nguyên tử, dù sửa mười trường.

> [!WARNING]
> Quên `$set`, viết `replaceOne({ _id: 2 }, { price: 320 })`, là **thay cả tài liệu**: tên, kho, nhãn biến mất, chỉ còn giá.

Trừ kho mà không âm, không cần khóa: gộp điều kiện vào chính câu sửa.

```js
db.products.updateOne({ _id: 3, stock: { $gte: 1 } }, { $inc: { stock: -1 } });
```

**Kết quả:**

```text
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 0,
  modifiedCount: 0,
  upsertedCount: 0
}
```

`matchedCount: 0`: đèn hết hàng, không sửa gì cả. Đây đúng là cách "sửa có điều kiện" trong [bài race condition](../../system-design/01-race-condition.md).

### 1.3. Xóa

```js
db.products.deleteOne({ _id: 4 });
db.products.countDocuments();
```

**Kết quả:**

```text
{ acknowledged: true, deletedCount: 1 }

3
```

---

## 2. Dịch từ SQL sang MongoDB

| SQL | MongoDB |
| :--- | :--- |
| `SELECT * FROM products` | `db.products.find()` |
| `WHERE price > 100 AND stock > 0` | `{ price: { $gt: 100 }, stock: { $gt: 0 } }` |
| `WHERE a = 1 OR b = 2` | `{ $or: [{ a: 1 }, { b: 2 }] }` |
| `WHERE id IN (1, 2)` | `{ _id: { $in: [1, 2] } }` |
| `WHERE name LIKE 'Bút%'` | `{ name: /^Bút/ }` |
| `WHERE x IS NULL` | `{ x: null }`, khớp cả khi **không có** trường `x` |
| `SELECT name, price` | tham số thứ hai: `{ name: 1, price: 1 }` |
| `ORDER BY price DESC LIMIT 5 OFFSET 10` | `.sort({ price: -1 }).skip(10).limit(5)` |
| `UPDATE ... SET price = 5 WHERE ...` | `updateMany({...}, { $set: { price: 5 } })` |
| `GROUP BY`, `HAVING`, `JOIN` | `aggregate([...])` |

`skip` lớn cũng chậm y như `OFFSET`, nên [phân trang bằng con trỏ](../performance/04-pagination.md) vẫn đúng ở đây.

---

## 3. Aggregation pipeline

Dữ liệu qua từng bước, như dây chuyền. Đầu ra của bước này là đầu vào của bước sau.

```js
db.orders.insertMany([
  { _id: 1, customer: 'An',   status: 'PAID', at: ISODate('2026-12-01T08:00:00Z'), items: [{ sku: 'BUT', qty: 10, price: 5 }, { sku: 'VO', qty: 5, price: 12 }] },
  { _id: 2, customer: 'Bình', status: 'PAID', at: ISODate('2026-12-02T09:00:00Z'), items: [{ sku: 'BALO', qty: 1, price: 350 }] },
  { _id: 3, customer: 'An',   status: 'CANCELLED', at: ISODate('2026-12-02T10:00:00Z'), items: [{ sku: 'BALO', qty: 1, price: 350 }] },
  { _id: 4, customer: 'Chi',  status: 'PAID', at: ISODate('2026-12-03T11:00:00Z'), items: [{ sku: 'BUT', qty: 20, price: 5 }, { sku: 'BALO', qty: 2, price: 350 }] }
]);
```

**Doanh thu theo sản phẩm, chỉ tính đơn đã trả tiền, từ cao xuống:**

```js
db.orders.aggregate([
  { $match: { status: 'PAID' } },
  { $unwind: '$items' },
  { $group: { _id: '$items.sku', sold: { $sum: '$items.qty' }, revenue: { $sum: { $multiply: ['$items.qty', '$items.price'] } } } },
  { $sort: { revenue: -1 } }
]);
```

**Kết quả:**

```text
[
  { _id: 'BALO', sold: 3, revenue: 1050 },
  { _id: 'BUT', sold: 30, revenue: 150 },
  { _id: 'VO', sold: 5, revenue: 60 }
]
```

| Bước | Giống trong SQL | Sau bước này còn gì |
| :--- | :--- | :--- |
| `$match` | `WHERE` | 3 đơn |
| `$unwind` | Tách mảng, như `JOIN order_items` | 5 dòng, mỗi dòng một món |
| `$group` | `GROUP BY sku` | 3 nhóm |
| `$sort` | `ORDER BY` | 3 nhóm đã xếp |

`$match` đặt **đầu tiên**, vì chỉ ở đó nó mới dùng được index. `$match` đặt sau `$group` thì đóng vai `HAVING`.

![Dây chuyền: lọc, tách mảng, gom, xếp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-nosql/03-pipeline.png)

### 3.1. $lookup: JOIN của MongoDB

```js
db.customers.insertMany([{ _id: 'An', city: 'Huế' }, { _id: 'Chi', city: 'Đà Nẵng' }]);
db.orders.aggregate([
  { $match: { status: 'PAID' } },
  { $lookup: { from: 'customers', localField: 'customer', foreignField: '_id', as: 'info' } },
  { $project: { customer: 1, info: 1 } }
]);
```

**Kết quả:**

```text
{ acknowledged: true, insertedIds: { '0': 'An', '1': 'Chi' } }

[
  { _id: 1, customer: 'An', info: [ { _id: 'An', city: 'Huế' } ] },
  { _id: 2, customer: 'Bình', info: [] },
  { _id: 4, customer: 'Chi', info: [ { _id: 'Chi', city: 'Đà Nẵng' } ] }
]
```

Kết quả là một **mảng** `info`, và Bình không có trong `customers` thì mảng rỗng: đây là `LEFT JOIN`. Có `$lookup` không có nghĩa là nên dùng nhiều. Trang nào cũng cần nó thì dữ liệu của bạn vốn là quan hệ.

---

## 4. Nhúng hay tham chiếu?

Đây là quyết định thiết kế quan trọng nhất.

| Câu hỏi | Nhúng | Tham chiếu |
| :--- | :--- | :--- |
| Có **luôn đọc cùng nhau** không? | Có | Không |
| Số lượng con | Ít, **có giới hạn** (địa chỉ, món trong đơn) | Nhiều, tăng mãi (bình luận, log) |
| Con có bị hỏi **riêng** không? | Không | Có |
| Con có được dùng chung bởi nhiều cha không? | Không | Có |
| Con có hay đổi không? | Ít | Nhiều |

**Ba quy mô của quan hệ một nhiều:**

```js
// Một và vài: nhúng thẳng
{ _id: 1, name: 'An', addresses: [{ city: 'Huế' }, { city: 'Đà Nẵng' }] }

// Một và nhiều: cha giữ danh sách mã
{ _id: 7, title: 'Khóa Java', lesson_ids: [101, 102, 103] }

// Một và vô số: con giữ mã của cha
{ _id: 55012, post_id: 7, by: 'An', body: 'Hay quá' }
```

**Giới hạn cứng: một document tối đa 16 MB.** Nhưng đừng đợi tới đó. Mảng vài nghìn phần tử là đã chậm, vì mỗi lần thêm một phần tử cũng có thể phải ghi lại cả tài liệu.

**Mẫu tập con** (cách của cô y tá): nhúng 3 bình luận mới nhất vào bài viết, còn toàn bộ bình luận ở collection riêng. Thêm một câu là giữ được đúng 3:

```js
db.posts.insertOne({ _id: 7, title: 'Học MongoDB', comment_count: 3, recent: [{ by: 'C', body: '3' }, { by: 'B', body: '2' }, { by: 'A', body: '1' }] });
db.posts.updateOne({ _id: 7 }, {
  $push: { recent: { $each: [{ by: 'D', body: '4' }], $position: 0, $slice: 3 } },
  $inc: { comment_count: 1 }
});
db.posts.findOne({ _id: 7 });
```

**Kết quả:**

```text
{ acknowledged: true, insertedId: 7 }

{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}

{
  _id: 7,
  title: 'Học MongoDB',
  comment_count: 4,
  recent: [ { by: 'D', body: '4' }, { by: 'C', body: '3' }, { by: 'B', body: '2' } ]
}
```

![Nhúng khi ít và đọc cùng, tham chiếu khi nhiều và hỏi riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-nosql/03-embed.png)

---

## 5. Index

Ý tưởng y như [index trong MySQL](../sql/07-indexes.md), cũng là cây B+, cũng có quy tắc cột đầu.

```js
db.orders.createIndex({ customer: 1, at: -1 });                          // index gộp
db.users.createIndex({ email: 1 }, { unique: true });                    // không cho trùng
db.products.createIndex({ tags: 1 });                                    // mảng: mỗi phần tử một mục
db.sessions.createIndex({ last_seen: 1 }, { expireAfterSeconds: 1800 }); // tự xóa sau 30 phút

db.orders.find({ customer: 'An' }).explain('executionStats');
```

Trong kết quả `explain`, nhìn hai chỗ:

| Thấy | Nghĩa |
| :--- | :--- |
| `stage: 'COLLSCAN'` | Đọc cả collection, như `type: ALL` |
| `stage: 'IXSCAN'` | Dùng index |
| `totalDocsExamined` lớn hơn nhiều `nReturned` | Đọc nhiều, trả ít: thiếu index hợp |

Thứ tự trường trong index gộp, quy tắc **ESR**: **E**quality (so bằng), **S**ort (sắp xếp), **R**ange (khoảng). Đúng là công thức ở [bài tối ưu](../performance/03-query-optimization.md#3-index-phục-vụ-cả-lọc-lẫn-sắp-xếp).

---

## 6. An toàn dữ liệu

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Transaction

Sửa một document thì luôn nguyên tử. Vì vậy nhúng dữ liệu khéo là **khỏi cần** transaction. Khi thật sự phải sửa nhiều document cùng lúc:

```js
const session = db.getMongo().startSession();
session.withTransaction(() => {
  const accounts = session.getDatabase('bank').accounts;
  accounts.updateOne({ _id: 'A' }, { $inc: { balance: -100 } });
  accounts.updateOne({ _id: 'B' }, { $inc: { balance: 100 } });
});
```

Cần chạy dưới dạng **replica set** (một máy thì cũng phải bật replica set một thành viên). Nếu trang nào cũng cần transaction thì hãy xem lại: có lẽ nên dùng SQL.

### 6.2. Ghi xong đã chắc chưa?

| Cài đặt | Nghĩa |
| :--- | :--- |
| `w: 1` | Máy chính nhận là xong. Máy chính chết thì có thể mất |
| `w: 'majority'` | Đa số máy đã nhận. **Mặc định từ bản 5.0** |
| `readPreference: 'secondary'` | Đọc từ máy sao, có thể thấy dữ liệu cũ |

Replica set thường có **3 máy**, máy chính chết thì các máy còn lại tự bầu máy mới, thường trong khoảng mười giây.

### 6.3. Bắt dữ liệu theo khuôn

"Không có schema" không có nghĩa là để mặc:

```js
db.createCollection('users', {
  validator: { $jsonSchema: {
    bsonType: 'object',
    required: ['email', 'name'],
    properties: { email: { bsonType: 'string' }, age: { bsonType: 'int', minimum: 0 } }
  } }
});
```

Tài liệu thiếu `email` sẽ bị từ chối. Bật ngay từ đầu dễ hơn dọn dẹp sau hai năm.

### 6.4. Từ Spring Boot

```java
@Document("products")
public record Product(@Id String id, String name, int price, List<String> tags) { }

public interface ProductRepository extends MongoRepository<Product, String> {
    List<Product> findByTagsAndPriceLessThan(String tag, int price);
}
```

Nhìn y như Spring Data JPA, nhưng **không có** quản lý thực thể: sửa đối tượng xong phải tự gọi `save`, mà `save` thì ghi đè **cả tài liệu**. Muốn sửa một trường, dùng `MongoTemplate` với `Update().set(...)`.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. `_id` mặc định là gì?

`ObjectId`: 12 byte gồm 4 byte thời gian, 5 byte ngẫu nhiên theo tiến trình, 3 byte đếm. Tự tăng dần theo giờ, sinh được ở máy khách, không cần hỏi máy chủ.

### 7.2. Lưu tiền bằng kiểu nào?

`Decimal128` (`NumberDecimal('19.99')`), hoặc số nguyên tính theo đơn vị nhỏ nhất. Số thường trong `mongosh` là `double`, và `0.1 + 0.2` vẫn ra `0.30000000000000004`.

### 7.3. Bản ghi trùng tên trường nhưng khác kiểu thì sao?

`{ price: 5 }` và `{ price: '5' }` cùng tồn tại được. Tìm `{ price: 5 }` chỉ ra bản đầu. Lỗi này rất khó thấy, và là lý do nên bật kiểm tra khuôn.

### 7.4. MongoDB chia dữ liệu ra nhiều máy thế nào?

Có sẵn [sharding](../scaling/02-sharding.md): chọn khóa chia, `mongos` làm bộ định tuyến, dữ liệu tự cân bằng giữa các máy. Mọi điều về chọn khóa chia vẫn đúng y nguyên.

---

## 8. Đoán kết quả

### 8.1. Hai điều kiện trên một mảng

```js
db.exams.insertMany([
  { _id: 1, results: [{ subject: 'Toán', score: 9 }, { subject: 'Văn', score: 4 }] },
  { _id: 2, results: [{ subject: 'Toán', score: 5 }, { subject: 'Văn', score: 9 }] }
]);
```

Tìm học sinh có điểm **Toán từ 8 trở lên**. Câu này trả về ai? `find({ 'results.subject': 'Toán', 'results.score': { $gte: 8 } })`

<details>
<summary><b>Xem đáp án</b></summary>

```js
db.exams.find({ 'results.subject': 'Toán', 'results.score': { $gte: 8 } }, { _id: 1 });
db.exams.find({ results: { $elemMatch: { subject: 'Toán', score: { $gte: 8 } } } }, { _id: 1 });
```

**Kết quả:**

```text
[ { _id: 1 }, { _id: 2 } ]

[ { _id: 1 } ]
```

Câu đầu trả về **cả hai**, sai: học sinh 2 có Toán, và có **một môn nào đó** từ 8. Muốn hai điều kiện áp vào **cùng một phần tử** thì dùng `$elemMatch`.

</details>

### 8.2. Tìm null

`{ colors: null }` trả về balo, bút, hay đèn (dữ liệu ở mục 1)?

<details>
<summary><b>Xem đáp án</b></summary>

Bút và đèn: chúng **không có** trường `colors`, và MongoDB coi không có cũng là `null`. Chỉ muốn trường có thật mà giá trị là `null` thì dùng `{ colors: { $type: 'null' } }`.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Sửa một trường mà mất hết trường khác | Dùng `replaceOne` hoặc `save` với đối tượng thiếu | `updateOne` với `$set` |
| `E11000 duplicate key error` | Trùng `_id` hoặc trường `unique` | Bắt lỗi, hoặc `upsert` |
| `BSONObjectTooLarge` | Tài liệu quá 16 MB | Tách mảng ra collection riêng |
| Tìm không ra dù thấy rõ trong dữ liệu | Khác kiểu: `'5'` và `5`, chuỗi và `ObjectId` | Kiểm tra kiểu, bật validator |
| `Transaction numbers are only allowed on a replica set` | Đang chạy một máy đơn | Bật replica set một thành viên |
| Truy vấn chậm dần | Không có index, `COLLSCAN` | `explain`, `createIndex` |

---

## 10. Tóm tắt nhanh

- Document là một cục JSON, collection là tập các document.
- Tìm bằng object điều kiện, sửa bằng `$set`, `$inc`, `$push`.
- Pipeline: `$match` trước, rồi `$unwind`, `$group`, `$sort`.
- Nhúng khi đọc cùng, ít, có giới hạn. Tham chiếu khi nhiều, tăng mãi, hỏi riêng.
- Không để mảng lớn mãi. Tối đa 16 MB một document.
- Index, chọn khóa chia, phân trang: giống SQL. Bật validator từ đầu.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Viết truy vấn

Trên `orders` ở mục 3: (a) đơn của An đã trả tiền, (b) đơn có món `BALO`, (c) số đơn theo trạng thái.

<details>
<summary><b>Lời giải</b></summary>

```js
db.orders.find({ customer: 'An', status: 'PAID' }, { _id: 1, customer: 1 });
db.orders.find({ 'items.sku': 'BALO' }, { _id: 1, customer: 1 });
db.orders.aggregate([{ $group: { _id: '$status', total: { $sum: 1 } } }, { $sort: { _id: 1 } }]);
```

**Kết quả:**

```text
[ { _id: 1, customer: 'An' } ]

[ { _id: 2, customer: 'Bình' }, { _id: 3, customer: 'An' }, { _id: 4, customer: 'Chi' } ]

[ { _id: 'CANCELLED', total: 1 }, { _id: 'PAID', total: 3 } ]
```

</details>

### 11.2. Vừa: Khách chi nhiều nhất

Tổng tiền từng khách (đơn `PAID`), chỉ lấy khách trên 200, xếp giảm dần.

<details>
<summary><b>Lời giải</b></summary>

```js
db.orders.aggregate([
  { $match: { status: 'PAID' } },
  { $unwind: '$items' },
  { $group: { _id: '$customer', spent: { $sum: { $multiply: ['$items.qty', '$items.price'] } } } },
  { $match: { spent: { $gt: 200 } } },
  { $sort: { spent: -1 } }
]);
```

**Kết quả:**

```text
[ { _id: 'Chi', spent: 800 }, { _id: 'Bình', spent: 350 } ]
```

Có hai `$match`: cái đầu là `WHERE`, cái sau là `HAVING`.

</details>

### 11.3. Khó: Thiết kế sàn tuyển dụng

Tin tuyển dụng (mỗi ngành một bộ thuộc tính), công ty, hồ sơ ứng viên (học vấn, kinh nghiệm, kỹ năng), đơn ứng tuyển (đổi trạng thái nhiều lần). Thiết kế collection, nói rõ nhúng gì, tham chiếu gì.

<details>
<summary><b>Lời giải</b></summary>

**`jobs`**: nhúng `requirements` (khác nhau theo ngành), nhúng một phần nhỏ của công ty: `company: { id, name, logo }`. Đó là chép dữ liệu có chủ đích, vì danh sách tin nào cũng hiện tên và logo. Công ty đổi tên thì chạy một `updateMany`, chuyện hiếm.

**`companies`**: riêng, vì có trang riêng và hàng trăm tin trỏ tới.

**`candidates`**: nhúng học vấn, kinh nghiệm, kỹ năng: luôn đọc cùng nhau, số lượng ít. Index trên `skills`.

**`applications`**: riêng, vì được hỏi từ **hai phía**: "đơn của tôi" và "ứng viên của tin này". Giữ `job_id`, `candidate_id`, và **ảnh chụp** hồ sơ lúc nộp. Nhúng `history: [{ status, at, by }]`: ít khi quá mười phần tử. Hai index: `{ job_id: 1, status: 1, applied_at: -1 }` và `{ candidate_id: 1, applied_at: -1 }`. Thêm `unique` trên `(job_id, candidate_id)`.

**Tự hỏi lại:** bốn collection trỏ qua trỏ lại, có trạng thái, có báo cáo cho nhà tuyển dụng. PostgreSQL với một cột JSON cho `requirements` cũng làm tốt, có khi dễ hơn. Trả lời được "vì sao không dùng SQL" quan trọng không kém bản thiết kế.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Document và collection tương ứng với gì trong SQL?</summary>

Gần như dòng và bảng.

</details>

<details>
<summary><b>Câu 2:</b> <code>_id</code> có bắt buộc không?</summary>

Có, không tự ghi thì MongoDB tạo `ObjectId`.

</details>

<details>
<summary><b>Câu 3:</b> Tìm sản phẩm giá dưới 100 viết thế nào?</summary>

`db.products.find({ price: { $lt: 100 } })`.

</details>

<details>
<summary><b>Câu 4:</b> Nhiều điều kiện trong một object nghĩa là gì?</summary>

AND. Muốn OR thì dùng `$or`.

</details>

<details>
<summary><b>Câu 5:</b> Tìm theo trường lồng nhau viết thế nào?</summary>

Dùng dấu chấm trong dấu nháy: `'spec.usb'`.

</details>

<details>
<summary><b>Câu 6:</b> <code>{ tags: 'a' }</code> khớp gì khi <code>tags</code> là mảng?</summary>

Tài liệu có mảng chứa `'a'`.

</details>

<details>
<summary><b>Câu 7:</b> Hai điều kiện trên cùng một phần tử của mảng thì dùng gì?</summary>

`$elemMatch`.

</details>

<details>
<summary><b>Câu 8:</b> <code>updateOne</code> khác <code>replaceOne</code> thế nào?</summary>

Sửa vài trường, so với thay cả tài liệu.

</details>

<details>
<summary><b>Câu 9:</b> <code>$inc</code>, <code>$push</code>, <code>$unset</code> làm gì?</summary>

Cộng trừ, thêm vào mảng, bỏ hẳn một trường.

</details>

<details>
<summary><b>Câu 10:</b> <code>upsert: true</code> nghĩa là gì?</summary>

Có thì sửa, chưa có thì thêm.

</details>

### Pipeline

<details>
<summary><b>Câu 11:</b> Aggregation pipeline là gì?</summary>

Chuỗi các bước, đầu ra bước này là đầu vào bước sau.

</details>

<details>
<summary><b>Câu 12:</b> <code>$match</code> nên đặt ở đâu?</summary>

Đầu tiên, để lọc sớm và dùng được index.

</details>

<details>
<summary><b>Câu 13:</b> <code>$unwind</code> làm gì?</summary>

Tách mỗi phần tử của mảng thành một tài liệu riêng.

</details>

<details>
<summary><b>Câu 14:</b> <code>HAVING</code> viết thế nào?</summary>

Một `$match` đặt sau `$group`.

</details>

<details>
<summary><b>Câu 15:</b> <code>$lookup</code> giống loại <code>JOIN</code> nào?</summary>

`LEFT JOIN`, kết quả là một mảng.

</details>

### Thiết kế

<details>
<summary><b>Câu 16:</b> Khi nào nên nhúng?</summary>

Luôn đọc cùng nhau, số lượng ít và có giới hạn.

</details>

<details>
<summary><b>Câu 17:</b> Khi nào nên tham chiếu?</summary>

Số lượng tăng mãi, bị hỏi riêng, hoặc dùng chung bởi nhiều nơi.

</details>

<details>
<summary><b>Câu 18:</b> Một document tối đa bao nhiêu?</summary>

16 MB.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao tránh mảng lớn không giới hạn?</summary>

Đọc, ghi đều nặng dần, và có thể vượt giới hạn.

</details>

<details>
<summary><b>Câu 20:</b> Mẫu tập con là gì?</summary>

Nhúng vài phần tử hay dùng nhất, phần còn lại để collection riêng.

</details>

<details>
<summary><b>Câu 21:</b> Bình luận của bài viết nổi tiếng nên lưu ở đâu?</summary>

Collection riêng, mỗi bình luận giữ mã bài viết.

</details>

### Index và an toàn

<details>
<summary><b>Câu 22:</b> <code>COLLSCAN</code> nghĩa là gì?</summary>

Đọc cả collection, không dùng index.

</details>

<details>
<summary><b>Câu 23:</b> Quy tắc ESR là gì?</summary>

Thứ tự trong index gộp: so bằng, sắp xếp, khoảng.

</details>

<details>
<summary><b>Câu 24:</b> Index TTL dùng để làm gì?</summary>

Tự xóa tài liệu sau một thời gian.

</details>

<details>
<summary><b>Câu 25:</b> Sửa một document có nguyên tử không?</summary>

Có, dù sửa nhiều trường cùng lúc.

</details>

<details>
<summary><b>Câu 26:</b> Transaction nhiều document cần điều kiện gì?</summary>

Chạy trên replica set hoặc cụm đã chia.

</details>

<details>
<summary><b>Câu 27:</b> <code>w: 'majority'</code> nghĩa là gì?</summary>

Đa số máy đã nhận dữ liệu thì mới báo thành công.

</details>

<details>
<summary><b>Câu 28:</b> "Không có schema" thì bắt dữ liệu đúng khuôn bằng gì?</summary>

Validator với `$jsonSchema`.

</details>

<details>
<summary><b>Câu 29:</b> Lưu tiền trong MongoDB bằng kiểu nào?</summary>

`Decimal128`, hoặc số nguyên theo đơn vị nhỏ nhất.

</details>

<details>
<summary><b>Câu 30:</b> <code>save</code> trong Spring Data MongoDB có gì khác JPA?</summary>

Ghi đè cả tài liệu, và không tự phát hiện thay đổi.

</details>

---

| [« Bài 2: Redis](./02-redis.md) | [Về đầu trang](#bài-3-mongodb-lưu-cả-cục-json-mongodb) | [System Design: Race condition »](../../system-design/01-race-condition.md) |
| :--- | :---: | ---: |
