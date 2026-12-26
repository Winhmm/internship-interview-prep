# Bài 4: Đổi cấu trúc bảng khi hệ thống đang chạy (Schema Changes)

> **Database · Vận hành · Bài 4/4**
>
> Trên máy bạn, `ALTER TABLE` chạy trong một cái chớp mắt. Trên máy thật, bảng 80 triệu dòng, cùng câu đó làm trang đặt hàng đứng 40 phút. Có câu `ALTER` nhanh như chớp dù bảng to cỡ nào, có câu thì không bao giờ được chạy ban ngày. Bài này chỉ cách phân biệt.

**Sau bài này bạn sẽ nắm được:**

- [x] Biết trước một câu `ALTER` có chặn người dùng hay không
- [x] Bắt MySQL từ chối, thay vì âm thầm khóa bảng
- [x] Thêm, đổi tên, xóa cột mà không dừng hệ thống
- [x] Đổi kiểu dữ liệu của bảng rất lớn
- [x] Viết migration mà bản code cũ và mới đều chạy được

**Bản đồ bài học:**

```mermaid
mindmap
  root((Đổi cấu trúc))
    Ba cách MySQL làm
      INSTANT tức thì
      INPLACE vẫn ghi được
      COPY chặn ghi
    Nở rồi co
      Thêm mới
      Chạy song song
      Bỏ cũ
    Bảng rất lớn
      Bảng bóng
      gh-ost
    An toàn
      lock_wait_timeout
      Từng bước nhỏ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ một thói quen: luôn ghi `ALGORITHM=..., LOCK=...` vào câu `ALTER`. Không cần nhớ cả bảng.
> 2. Mục 4 (nở rồi co) là phần quan trọng nhất, dùng cho mọi database, mọi ngôn ngữ.
> 3. Khi dạy, cho lớp đóng vai: hai bạn là "code cũ", hai bạn là "code mới", cùng dùng một bảng trên giấy.

> [!NOTE]
> **Kiến thức cần có trước:** [CREATE và ALTER](../sql/01-fundamentals.md), [khóa cấu trúc bảng](./03-monitoring-and-troubleshooting.md#31-khóa-cấu-trúc-bảng-cả-hệ-thống-đứng-vì-một-câu-select).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Đo thử: ai chặn ai?](#1-đo-thử-ai-chặn-ai)
2. [Ba cách MySQL thực hiện ALTER](#2-ba-cách-mysql-thực-hiện-alter)
3. [Đừng nhớ bảng trên, hãy bắt MySQL trả lời](#3-đừng-nhớ-bảng-trên-hãy-bắt-mysql-trả-lời)
4. [Nở rồi co: đổi tên cột mà không ai hay](#4-nở-rồi-co-đổi-tên-cột-mà-không-ai-hay)
5. [Migration viết sao cho lành](#5-migration-viết-sao-cho-lành)
6. [Bảng rất lớn mà bắt buộc phải COPY](#6-bảng-rất-lớn-mà-bắt-buộc-phải-copy)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán cà phê nhà Trang muốn đổi quầy pha chế từ bên trái sang bên phải. Có ba kiểu việc:

- **Dán thêm một tấm bảng tên món.** Leo lên dán, mười giây, khách không ai để ý.
- **Đóng thêm một cái kệ mới.** Thợ gõ cả buổi, hơi ồn, nhưng quán **vẫn bán**.
- **Đổi mặt quầy đá.** Phải dọn hết đồ xuống, không pha được ly nào. Quán **đóng cửa** nửa ngày.

Còn chuyện dời hẳn quầy sang bên phải thì sao? Đóng cửa một tuần?

Ba Trang làm khác. Ông dựng một quầy **mới** bên phải trong khi quầy cũ vẫn bán. Xong, cả hai quầy chạy **song song** hai ngày cho nhân viên quen. Rồi khách chuyển dần sang quầy mới. Khi không còn ai đứng ở quầy cũ, ông mới **tháo** nó. Quán không đóng cửa phút nào.

![Dán bảng tên, đóng kệ, đổi mặt đá, và hai quầy chạy song song](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-administration/04-story.png)

Đối chiếu sang MySQL:

- Dán bảng tên: `ALGORITHM=INSTANT`.
- Đóng kệ khi vẫn bán: `ALGORITHM=INPLACE, LOCK=NONE`.
- Đổi mặt đá: `ALGORITHM=COPY`, không ai ghi được.
- Hai quầy song song: mẫu **nở rồi co** (expand and contract).

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **DDL** | Câu lệnh đổi cấu trúc: `CREATE`, `ALTER`, `DROP` | Sửa quầy, không phải pha cà phê |
| **Online DDL** | Đổi cấu trúc mà bảng vẫn dùng được | Đóng kệ khi quán vẫn bán |
| **INSTANT / INPLACE / COPY** | Ba cách MySQL thực hiện | Dán bảng, đóng kệ, đổi mặt đá |
| **Migration** | File ghi lại từng bước đổi cấu trúc | Sổ ghi các lần sửa quán |
| **Backfill** | Điền dữ liệu cho cột mới | Chuyển ly tách sang quầy mới |
| **Expand and contract** | Thêm cái mới, chạy song song, rồi bỏ cái cũ | Hai quầy hai ngày |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Biết câu nào an toàn, và cách tự bảo vệ |
| **Lần hai** | 4, 5 | Đổi tên, bỏ cột không dừng hệ thống |
| **Khi ôn phỏng vấn** | 6, 7 | Bảng cực lớn, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Đo thử: ai chặn ai?

Bảng `orders` 400 nghìn dòng. Trong lúc `ALTER` chạy, một "khách hàng" liên tục thêm đơn mới. Ta đo hai thứ: `ALTER` mất bao lâu, và khách phải chờ lâu nhất bao nhiêu:

**Kết quả đo:**

```text
Thay đổi                          Cách        ALTER mất   Khách chờ lâu nhất
Thêm cột note                     INSTANT         15 ms                14 ms
Thêm index (customer_id)          INPLACE        355 ms                 5 ms
Đổi total từ INT sang BIGINT      COPY          1283 ms              1280 ms
```

Hai dòng đầu: khách gần như không biết gì, dù thêm index cũng mất một lúc. Dòng cuối: khách chờ **suốt thời gian** `ALTER` chạy. Bảng này chỉ 400 nghìn dòng. Nhân lên 200 lần thì con số đó thành vài chục phút.

---

## 2. Ba cách MySQL thực hiện ALTER

| Cách | Làm gì | Đọc | Ghi | Thời gian |
| :--- | :--- | :---: | :---: | :--- |
| `INSTANT` | Chỉ sửa thông tin mô tả bảng | Có | Có | Tức thì, bảng to cỡ nào cũng vậy |
| `INPLACE` | Dựng thêm phần mới ngay trong bảng | Có | Có, đa số trường hợp | Theo kích thước bảng |
| `COPY` | Tạo bảng mới, chép từng dòng sang | Có | **Không** | Lâu nhất |

Những việc hay gặp, trên MySQL 8.0.29 trở lên:

| Việc | Cách tốt nhất |
| :--- | :--- |
| Thêm cột, xóa cột | `INSTANT` |
| Đổi tên cột, đổi giá trị mặc định | `INSTANT` |
| Thêm giá trị vào **cuối** `ENUM` | `INSTANT` |
| Thêm index, `UNIQUE` | `INPLACE`, `LOCK=NONE` |
| Nới `VARCHAR(20)` thành `VARCHAR(50)` | `INPLACE`, gần như tức thì |
| Cho cột từ `NULL` thành `NOT NULL` | `INPLACE`, dựng lại bảng |
| Đổi `INT` thành `BIGINT`, đổi bảng mã | **`COPY`** |
| Nới `VARCHAR` vượt mốc 255 byte | **`COPY`** |

Mốc 255 **byte**, không phải ký tự. Với `utf8mb4`, một ký tự chiếm tối đa 4 byte, nên mốc nằm ở `VARCHAR(63)`.

![INSTANT, INPLACE, COPY: ai còn dùng được bảng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-administration/04-algorithms.png)

---

## 3. Đừng nhớ bảng trên, hãy bắt MySQL trả lời

Không ghi gì thì MySQL **tự chọn** cách, và nếu chỉ có `COPY` thì nó lặng lẽ khóa ghi. Ghi rõ điều bạn chấp nhận, nó sẽ **từ chối** khi không làm được:

```sql
ALTER TABLE orders MODIFY customer_id BIGINT NOT NULL, ALGORITHM=INPLACE, LOCK=NONE;
```

**Lỗi:**

```text
ERROR 1846 (HY000): ALGORITHM=INPLACE is not supported. Reason: Cannot change column type INPLACE. Try ALGORITHM=COPY.
```

Lỗi hiện ra **ngay lập tức**, chưa đụng tới dòng nào. Tốt hơn nhiều so với phát hiện lúc điện thoại reo.

**Mẫu dùng hằng ngày:**

```sql
SET SESSION lock_wait_timeout = 5;

ALTER TABLE orders ADD COLUMN coupon VARCHAR(20) NULL, ALGORITHM=INSTANT;
ALTER TABLE orders ADD INDEX idx_created (created_at), ALGORITHM=INPLACE, LOCK=NONE;
```

Vì sao cần `lock_wait_timeout = 5`? Kể cả `INSTANT` cũng cần khóa cấu trúc bảng trong một khoảnh khắc. Nếu có một transaction cũ đang mở, `ALTER` đứng chờ, và [kéo cả hàng người phía sau đứng theo](./03-monitoring-and-troubleshooting.md#31-khóa-cấu-trúc-bảng-cả-hệ-thống-đứng-vì-một-câu-select). Mặc định nó chờ... **một năm**. Đặt 5 giây: không được thì bỏ cuộc, lát sau thử lại.

---

## 4. Nở rồi co: đổi tên cột mà không ai hay

### 4.1. Vì sao không đổi thẳng?

Đổi `total` thành `total_amount` bằng `RENAME COLUMN` là `INSTANT`. Nhưng lúc triển khai, luôn có một khoảng thời gian **bản code cũ và mới cùng chạy**: máy 1 đã cập nhật, máy 2 chưa. Đổi tên xong là bản cũ lỗi `Unknown column 'total'` ngay. Muốn quay lại bản trước cũng không được.

**Nguyên tắc:** ở mọi thời điểm, cấu trúc bảng phải chạy được với **cả bản code trước và bản code sau**.

### 4.2. Năm bước

| Bước | Database | Ứng dụng |
| :---: | :--- | :--- |
| 1. Nở | Thêm cột `total_amount`, cho phép `NULL` | Vẫn dùng `total` |
| 2. Ghi hai nơi | | Bản mới ghi cả hai cột, vẫn **đọc** `total` |
| 3. Điền cũ | Backfill từng lô cho các dòng cũ | |
| 4. Đổi chỗ đọc | | Đọc `total_amount`, vẫn ghi cả hai |
| 5. Co | Khi chắc chắn không ai dùng `total` nữa: xóa | Chỉ dùng `total_amount` |

Bước nào cũng **quay lại được**. Có thể dừng ở bước 4 cả tuần để theo dõi.

```sql
ALTER TABLE orders ADD COLUMN total_amount BIGINT NULL, ALGORITHM=INSTANT;          -- bước 1

UPDATE orders SET total_amount = total WHERE id BETWEEN 1 AND 5000;                 -- bước 3, từng lô
UPDATE orders SET total_amount = total WHERE id BETWEEN 5001 AND 10000;

SELECT COUNT(*) AS not_filled FROM orders WHERE total_amount IS NULL;               -- còn bao nhiêu
```

**Kết quả:**

```text
Query OK, 5000 rows affected

Query OK, 5000 rows affected

+------------+
| not_filled |
+------------+
|     390988 |
+------------+
1 row in set
```

Để ý: cách này cũng giải quyết luôn chuyện đổi `INT` sang `BIGINT` mà không cần `COPY`.

![Năm bước nở rồi co, cả hai bản code đều chạy được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-administration/04-expand-contract.png)

### 4.3. Thêm cột NOT NULL cho bảng đang có dữ liệu

`ADD COLUMN phone VARCHAR(15) NOT NULL` không có `DEFAULT`: các dòng cũ nhận **chuỗi rỗng**, và bản code cũ không biết cột đó nên `INSERT` sẽ lỗi `Field 'phone' doesn't have a default value`. Thứ tự đúng: thêm cho phép `NULL`, code mới bắt đầu ghi, điền dòng cũ, cuối cùng mới đổi sang `NOT NULL`.

### 4.4. Xóa cột

Ngược lại: **bỏ khỏi code trước**, triển khai xong hết, đợi vài ngày, rồi mới xóa khỏi bảng. Xóa trước là bản cũ chết ngay. Trước khi xóa hẳn có thể thử giấu đi: với index, dùng [index ẩn](../sql/07-indexes.md).

---

## 5. Migration viết sao cho lành

Mỗi thay đổi là một file có số thứ tự, chạy tự động lúc triển khai. Với Spring Boot: [Flyway](../../spring-boot/data/10-flyway-migrations.md). Vài quy tắc riêng cho database lớn:

- **Một file, một việc.** MySQL không `ROLLBACK` được `ALTER`: mỗi câu tự `COMMIT`. File có ba câu mà câu thứ hai lỗi thì câu đầu vẫn còn đó, phải dọn tay.
- **Tách đổi cấu trúc khỏi điền dữ liệu.** Điền 80 triệu dòng để trong file migration thì ứng dụng khởi động mất hai tiếng. Viết thành một việc chạy riêng.
- **Không sửa file đã chạy.** Muốn đổi ý thì viết file mới.
- **Thử trên bản sao có kích thước thật**, ghi lại thời gian.

---

## 6. Bảng rất lớn mà bắt buộc phải COPY

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đổi khóa chính `INT` sang `BIGINT` trên bảng 2 tỷ dòng thì không né được. Công cụ như `gh-ost` hay `pt-online-schema-change` làm đúng như ba Trang:

1. Tạo **bảng bóng** `_orders_new` với cấu trúc mới.
2. Chép dữ liệu cũ sang, từng lô nhỏ, tự chậm lại khi database bận.
3. Trong lúc đó, mọi thay đổi trên bảng thật được chép theo: `pt-osc` dùng trigger, `gh-ost` đọc binlog.
4. Hai bảng khớp nhau: đổi tên trong một câu `RENAME TABLE orders TO _orders_old, _orders_new TO orders`. Nguyên tử, dưới một giây.

Có thể mất vài ngày, nhưng người dùng không biết gì. Muốn dừng lúc nào cũng được.

> **Chuyện thật hay gặp:** khóa chính `INT` hết số ở 2.147.483.647, `INSERT` báo lỗi trùng khóa, cả hệ thống ngừng nhận đơn. Theo dõi `AUTO_INCREMENT` và bắt đầu đổi khi mới dùng 50%.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. `INSTANT` có giới hạn gì không?

Mỗi bảng tối đa 64 lần thêm, xóa cột kiểu `INSTANT`. Hết thì phải dựng lại bảng một lần (`OPTIMIZE TABLE`), rồi đếm lại từ đầu. Xem ở `information_schema.INNODB_TABLES`, cột `TOTAL_ROW_VERSIONS`.

### 7.2. Thêm index có làm chậm hệ thống không?

Vẫn đọc, ghi được, nhưng tốn CPU và ổ đĩa, và **replica** phải làm lại đúng việc đó nên có thể trễ đúng bằng thời gian ấy. Làm lúc vắng khách vẫn hơn.

### 7.3. Thêm khóa ngoại cho bảng lớn thì sao?

Mặc định là `COPY`, vì MySQL phải kiểm tra mọi dòng. Đặt `foreign_key_checks = 0` thì `INPLACE` được, nhưng MySQL **không kiểm tra** dữ liệu cũ. Phải tự tìm dòng mồ côi trước.

### 7.4. PostgreSQL thì khác gì?

`ALTER` nằm trong transaction được, lỗi thì `ROLLBACK` sạch sẽ. Thêm index không chặn ghi phải viết `CREATE INDEX CONCURRENTLY`. Thêm cột có `DEFAULT` là tức thì từ bản 11.

---

## 8. Đoán kết quả

### 8.1. Có chặn ghi không?

(a) Thêm cột `note` cho phép `NULL`. (b) Đổi `VARCHAR(50)` thành `VARCHAR(100)`, bảng mã `utf8mb4`. (c) Thêm `UNIQUE (email)`.

<details>
<summary><b>Xem đáp án</b></summary>

(a) Không, `INSTANT`. (b) **Có**: 50 × 4 = 200 byte, 100 × 4 = 400 byte, vượt mốc 255 nên phải `COPY`. (c) Không, `INPLACE`, nhưng sẽ lỗi nếu có hai email trùng, kể cả dòng trùng được thêm vào **trong lúc** đang dựng.

</details>

Kiểm chứng câu (b):

```sql
CREATE TABLE people (id INT PRIMARY KEY, bio VARCHAR(50));
ALTER TABLE people MODIFY bio VARCHAR(60), ALGORITHM=INPLACE, LOCK=NONE;    -- 240 byte, được
ALTER TABLE people MODIFY bio VARCHAR(100), ALGORITHM=INPLACE, LOCK=NONE;   -- 400 byte, bị từ chối
```

**Lỗi:**

```text
ERROR 1846 (HY000): ALGORITHM=INPLACE is not supported. Reason: Cannot change column type INPLACE. Try ALGORITHM=COPY.
```

### 8.2. Triển khai theo thứ tự nào?

Bản mới **bỏ** cột `fax` và **thêm** cột `zalo`. Chạy migration trước hay cập nhật code trước?

<details>
<summary><b>Xem đáp án</b></summary>

Phải tách làm hai lần. Thêm `zalo`: **migration trước**, code sau. Bỏ `fax`: **code trước**, migration sau. Gộp cả hai vào một migration thì chọn thứ tự nào cũng có lúc một bản code bị lỗi.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `ALGORITHM=INPLACE is not supported... Try ALGORITHM=COPY` | Thay đổi này buộc chép cả bảng | Nở rồi co, hoặc `gh-ost`. Đừng vội đổi thành `COPY` |
| `ALTER` treo, mọi câu khác treo theo | Có transaction cũ đang mở | Hủy `ALTER`, đặt `lock_wait_timeout` |
| `Unknown column` lúc đang triển khai | Đổi tên hoặc xóa cột quá sớm | Nở rồi co |
| Migration hỏng giữa chừng, chạy lại báo cột đã tồn tại | Nhiều câu `ALTER` trong một file | Dọn tay, rồi mỗi file một việc |
| Ổ đĩa đầy khi `ALTER` | `COPY`, `INPLACE` cần thêm chỗ bằng cả bảng | Kiểm tra dung lượng trống trước |

---

## 10. Tóm tắt nhanh

- `INSTANT` tức thì, `INPLACE` lâu nhưng vẫn ghi được, `COPY` chặn ghi.
- Luôn ghi `ALGORITHM` và `LOCK`, để MySQL từ chối thay vì âm thầm khóa.
- `lock_wait_timeout = 5` trước mọi câu `ALTER` trên máy thật.
- Nở rồi co: mọi thời điểm, cấu trúc bảng chạy được với cả code cũ và mới.
- Thêm thì migration trước, code sau. Xóa thì code trước, migration sau.
- Điền dữ liệu theo lô, tách khỏi migration.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Viết cho an toàn

Viết lại cho an toàn: `ALTER TABLE users ADD COLUMN avatar VARCHAR(200);`

<details>
<summary><b>Xem đáp án</b></summary>

```sql
SET SESSION lock_wait_timeout = 5;
ALTER TABLE users ADD COLUMN avatar VARCHAR(200) NULL, ALGORITHM=INSTANT;
```

</details>

### 11.2. Vừa: Tách một cột thành hai

Bảng `users` có `full_name`. Cần tách thành `first_name` và `last_name`, hệ thống không dừng. Viết các bước.

<details>
<summary><b>Lời giải</b></summary>

1. Thêm hai cột mới, cho phép `NULL`.
2. Code mới: khi ghi thì ghi cả ba cột. Khi đọc vẫn đọc `full_name`.
3. Điền dòng cũ theo lô. Tên tiếng Việt thì chữ **cuối** là tên: `SUBSTRING_INDEX(full_name, ' ', -1)`. Có người chỉ có một chữ, có người nước ngoài: xuất riêng ra xem tay.
4. Code: đọc từ hai cột mới, nếu `NULL` thì lấy `full_name`.
5. Đếm số dòng còn `NULL`. Bằng 0 rồi thì bỏ phần dự phòng, đổi sang `NOT NULL`.
6. Đợi vài ngày, bỏ `full_name` khỏi code, triển khai xong rồi mới xóa cột.

</details>

### 11.3. Khó: INT sắp hết số

Bảng `events` có `id INT AUTO_INCREMENT` đang ở 1,9 tỷ, tăng 5 triệu mỗi ngày. Có ba bảng khác trỏ khóa ngoại tới nó. Còn bao nhiêu ngày? Lên kế hoạch.

<details>
<summary><b>Lời giải</b></summary>

**Còn:** (2.147.483.647 - 1.900.000.000) / 5.000.000 ≈ **49 ngày**.

**Mua thêm thời gian, làm ngay hôm nay:** nếu không có số âm nào trong bảng, `INT UNSIGNED` lên tới 4,29 tỷ, nhưng đổi sang nó cũng là `COPY`, nên không rẻ hơn. Đừng tốn công vào bước tạm này.

**Kế hoạch chính:**

1. Đổi **các cột tham chiếu trước**: `event_id` ở ba bảng con thành `BIGINT`. Cột con rộng hơn cột cha thì lưu được, còn ngược lại sẽ lỗi. MySQL đòi hai đầu khóa ngoại cùng kiểu, nên phải bỏ ba khóa ngoại trước, giữ lại index, và để ứng dụng cùng một câu kiểm tra dòng mồ côi hằng đêm trông tạm.
2. Đổi `events.id` thành `BIGINT` bằng `gh-ost`. Chạy thử trên bản sao để biết mất mấy ngày. Cần ổ đĩa trống bằng cả bảng.
3. Kiểm tra code: Java phải dùng `Long`, không phải `Integer`. JavaScript an toàn tới 2^53.
4. Dựng lại khóa ngoại nếu thật sự cần, sau khi kiểm tra dòng mồ côi.
5. Thêm cảnh báo cho **mọi** bảng: `AUTO_INCREMENT` vượt 50% giới hạn thì báo.

**Mốc thời gian:** xong bước 2 trong 30 ngày, chừa gần 20 ngày phòng khi phải làm lại.

</details>

---

## 12. Câu hỏi ôn tập

### Ba cách thực hiện

<details>
<summary><b>Câu 1:</b> Ba thuật toán của <code>ALTER TABLE</code> trong MySQL?</summary>

`INSTANT`, `INPLACE`, `COPY`.

</details>

<details>
<summary><b>Câu 2:</b> <code>INSTANT</code> nhanh vì sao?</summary>

Chỉ sửa thông tin mô tả bảng, không đụng tới dữ liệu.

</details>

<details>
<summary><b>Câu 3:</b> Cách nào chặn việc ghi?</summary>

`COPY`.

</details>

<details>
<summary><b>Câu 4:</b> Thêm cột cho phép <code>NULL</code> dùng cách nào?</summary>

`INSTANT`.

</details>

<details>
<summary><b>Câu 5:</b> Thêm index dùng cách nào?</summary>

`INPLACE`, vẫn đọc ghi được.

</details>

<details>
<summary><b>Câu 6:</b> Đổi <code>INT</code> thành <code>BIGINT</code> dùng cách nào?</summary>

`COPY`.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao <code>VARCHAR(50)</code> lên <code>VARCHAR(100)</code> lại phải <code>COPY</code> với <code>utf8mb4</code>?</summary>

Vượt mốc 255 byte nên phần ghi độ dài phải rộng hơn.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao nên ghi rõ <code>ALGORITHM</code> và <code>LOCK</code>?</summary>

Để MySQL báo lỗi ngay thay vì âm thầm khóa bảng.

</details>

<details>
<summary><b>Câu 9:</b> <code>INSTANT</code> có cần khóa gì không?</summary>

Có, khóa cấu trúc bảng trong khoảnh khắc.

</details>

<details>
<summary><b>Câu 10:</b> <code>lock_wait_timeout</code> mặc định bao lâu?</summary>

Một năm, nên phải tự đặt ngắn lại.

</details>

<details>
<summary><b>Câu 11:</b> Bảng to gấp đôi thì <code>INSTANT</code> lâu gấp đôi không?</summary>

Không, thời gian không phụ thuộc kích thước.

</details>

### Nở rồi co

<details>
<summary><b>Câu 12:</b> Expand and contract là gì?</summary>

Thêm cấu trúc mới, chạy song song, rồi mới bỏ cấu trúc cũ.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao không đổi tên cột thẳng?</summary>

Bản code cũ còn đang chạy sẽ lỗi ngay.

</details>

<details>
<summary><b>Câu 14:</b> Nguyên tắc giữ cho mọi thời điểm?</summary>

Cấu trúc bảng chạy được với cả bản code trước và sau.

</details>

<details>
<summary><b>Câu 15:</b> Backfill là gì?</summary>

Điền dữ liệu cho cột mới ở các dòng đã có.

</details>

<details>
<summary><b>Câu 16:</b> Backfill bảng lớn thế nào?</summary>

Từng lô vài nghìn dòng, có nghỉ giữa các lô.

</details>

<details>
<summary><b>Câu 17:</b> Thêm cột thì chạy migration trước hay cập nhật code trước?</summary>

Migration trước.

</details>

<details>
<summary><b>Câu 18:</b> Xóa cột thì sao?</summary>

Bỏ khỏi code trước, xóa trong database sau.

</details>

<details>
<summary><b>Câu 19:</b> Thêm cột <code>NOT NULL</code> cho bảng có dữ liệu làm thế nào?</summary>

Thêm cho phép `NULL`, điền dữ liệu, rồi mới đổi thành `NOT NULL`.

</details>

### Migration

<details>
<summary><b>Câu 20:</b> <code>ALTER TABLE</code> trong MySQL có <code>ROLLBACK</code> được không?</summary>

Không, mỗi câu tự `COMMIT`.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao mỗi file migration nên chỉ có một việc?</summary>

Lỗi giữa chừng thì không bị nửa làm nửa chưa.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao không điền dữ liệu lớn trong migration?</summary>

Ứng dụng khởi động phải chờ rất lâu.

</details>

<details>
<summary><b>Câu 23:</b> File migration đã chạy có được sửa không?</summary>

Không, viết file mới.

</details>

### Bảng lớn

<details>
<summary><b>Câu 24:</b> <code>gh-ost</code> làm việc thế nào?</summary>

Tạo bảng bóng, chép dần, theo binlog, rồi đổi tên.

</details>

<details>
<summary><b>Câu 25:</b> Bước đổi tên cuối cùng có an toàn không?</summary>

Có, `RENAME TABLE` nhiều bảng trong một câu là nguyên tử.

</details>

<details>
<summary><b>Câu 26:</b> Cần kiểm tra gì trước khi dựng lại bảng lớn?</summary>

Dung lượng ổ đĩa trống bằng cả bảng.

</details>

<details>
<summary><b>Câu 27:</b> <code>ALTER</code> ảnh hưởng gì tới replica?</summary>

Replica làm lại đúng việc đó nên có thể bị trễ.

</details>

<details>
<summary><b>Câu 28:</b> Khóa chính <code>INT</code> tối đa bao nhiêu?</summary>

2.147.483.647.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào nên bắt đầu đổi khóa chính sang <code>BIGINT</code>?</summary>

Khi mới dùng khoảng một nửa.

</details>

<details>
<summary><b>Câu 30:</b> PostgreSQL thêm index không chặn ghi bằng lệnh nào?</summary>

`CREATE INDEX CONCURRENTLY`.

</details>

---

| [« Bài 3: Theo dõi và tìm lỗi](./03-monitoring-and-troubleshooting.md) | [Về đầu trang](#bài-4-đổi-cấu-trúc-bảng-khi-hệ-thống-đang-chạy-schema-changes) | [Replication »](../scaling/01-replication.md) |
| :--- | :---: | ---: |
