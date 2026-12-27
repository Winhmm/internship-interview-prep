# Bài 2: Không hỏi lại điều vừa hỏi (Caching)

> **System Design · Bài 2**
>
> Trang chủ của một cửa hàng hỏi database cùng một câu hàng nghìn lần mỗi phút, và lần nào câu trả lời cũng y như nhau. **Cache** là chỗ cất câu trả lời để lần sau khỏi hỏi lại. Thêm cache thì dễ. Khó là giữ cho nó không trả lời **sai**, và không làm sập hệ thống vào lúc đông nhất. Bài này dạy cả ba việc.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích cache giúp gì, và khi nào **không** nên dùng
- [x] Kể được sáu nơi đặt cache, từ trình duyệt tới database
- [x] Viết đúng mẫu cache-aside: đọc, cất, xóa, đặt hạn
- [x] Hiểu vì sao cache trả lời sai, và năm cách giữ cho nó đúng
- [x] Phòng bốn tai nạn của cache, có số đo thật
- [x] Thiết kế cache cho một trang sản phẩm, trình bày được khi phỏng vấn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Caching))
    Vì sao
      Nhanh hơn
      Đỡ tải cho database
      Tỷ lệ trúng
    Đặt ở đâu
      Trình duyệt và CDN
      Reverse proxy
      Trong ứng dụng
      Redis
    Đọc và ghi
      Cache aside
      Write through
      Write behind
    Giữ cho đúng
      TTL
      Xóa sau khi sửa
      Phiên bản
    Tai nạn
      Xuyên thủng
      Giẫm đạp
      Tuyết lở
      Khóa nóng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở hai cửa sổ cạnh nhau: một bên `mysql`, một bên `redis-cli`. Gõ theo từng bước để thấy hai nơi **lệch nhau** thế nào.
> 2. Khi dạy, cho một bạn đóng vai database (trả lời chậm, luôn đúng), một bạn đóng vai cache (trả lời nhanh, có thể cũ). Cả lớp lần lượt hỏi giá, rồi bất ngờ đổi giá.
> 3. Với mỗi thứ định đem cache, tập hỏi một câu: "**nếu nó cũ mất một phút thì ai bị thiệt?**"

> [!NOTE]
> **Kiến thức cần có trước:** `SELECT`, `UPDATE` ([bài SQL số 1](../database/sql/01-fundamentals.md), [số 2](../database/sql/02-data-manipulation.md)), và vài lệnh Redis `GET`, `SET`, `DEL`, `EXPIRE` ([bài Redis, mục 1](../database/nosql/02-redis.md#1-lệnh-đầu-tiên)).
>
> **Môi trường:** mọi kết quả trong bài đều chạy thật trên MySQL 8.0, Redis 7.0 và Nginx 1.24. Vài chương trình đo viết bằng Python cho ngắn. Không cần biết Python, chỉ cần đọc kết quả. Muốn viết cache bằng Java thì xem [cache trong Spring Boot](../spring-boot/advanced/08-caching-async-and-scheduling.md) và [Redis trong Spring](../spring-boot/data/11-redis.md).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị](#1-chuẩn-bị)
2. [Cache giúp được gì?](#2-cache-giúp-được-gì)
3. [Cache nằm ở đâu?](#3-cache-nằm-ở-đâu)
4. [Cache-aside: mẫu dùng nhiều nhất](#4-cache-aside-mẫu-dùng-nhiều-nhất)
5. [Các mẫu đọc và ghi khác](#5-các-mẫu-đọc-và-ghi-khác)
6. [Vì sao cache trả lời sai?](#6-vì-sao-cache-trả-lời-sai)
7. [Bốn tai nạn của cache](#7-bốn-tai-nạn-của-cache)
8. [Cần bao nhiêu bộ nhớ?](#8-cần-bao-nhiêu-bộ-nhớ)
9. [Khi Redis chết](#9-khi-redis-chết)
10. [Theo dõi cache](#10-theo-dõi-cache)
11. [Ví dụ tổng hợp: thiết kế cache cho trang sản phẩm](#11-ví-dụ-tổng-hợp-thiết-kế-cache-cho-trang-sản-phẩm)
12. [Đoán kết quả](#12-đoán-kết-quả)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Lan trực quầy thông tin của một trường đại học. Sinh viên hỏi nhiều nhất một câu: "Phòng đào tạo mở cửa mấy giờ?"

- **Tuần đầu**, mỗi lần có người hỏi, Lan gọi điện lên phòng đào tạo rồi trả lời. Mỗi lần mất năm phút. Phòng đào tạo thì bực vì điện thoại reo cả ngày.
- **Tuần hai**, Lan ghi câu trả lời lên **giấy nhớ**, dán trước mặt. Từ đó trả lời trong hai giây. Phòng đào tạo cũng yên tĩnh.
- **Tuần ba**, phòng đào tạo đổi giờ. Không ai báo cho Lan. Tờ giấy vẫn ghi giờ cũ, và Lan tự tin chỉ sai cho cả trăm người.

![Lan gọi điện hỏi phòng đào tạo rất lâu, sau đó dán giấy nhớ trả lời ngay, rồi giờ mở cửa đổi mà giấy nhớ vẫn ghi giờ cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/02-story.png)

Phòng đào tạo là **database**: chậm, nhưng luôn đúng. Tờ giấy nhớ là **cache**: nhanh, nhưng có thể cũ. Cả bài học này là chuyện của tờ giấy đó: ghi cái gì lên, dán ở đâu, và **lúc nào phải bóc đi**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Cache** | Chỗ cất câu trả lời để lần sau dùng lại | Tờ giấy nhớ |
| **Nguồn gốc (source of truth)** | Nơi giữ dữ liệu đúng, thường là database | Phòng đào tạo |
| **Hit (trúng)** | Tìm thấy trong cache | Nhìn giấy là có |
| **Miss (trượt)** | Không có trong cache, phải đi hỏi | Phải gọi điện |
| **TTL (hạn dùng)** | Cất bao lâu thì tự bỏ | "Giấy này chỉ dùng trong hôm nay" |
| **Invalidation (làm mất hiệu lực)** | Xóa bản cất vì đã cũ | Bóc tờ giấy khi giờ thay đổi |
| **Stale (cũ)** | Giá trị trong cache khác với database | Giấy ghi giờ của tháng trước |
| **Eviction (đuổi bớt)** | Cache đầy, bỏ bớt thứ ít dùng | Hết chỗ dán, gỡ tờ ít ai hỏi |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Hiểu cache là gì, đặt ở đâu, và viết đúng mẫu cache-aside |
| **Lần hai** | 5, 6, 7, 13 | Giữ cho cache không trả lời sai, phòng bốn tai nạn |
| **Khi ôn phỏng vấn** | 8, 9, 10, 11, 12 | Tính bộ nhớ, xử lý khi Redis chết, trình bày một thiết kế |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị

Cả bài dùng một cửa hàng có 10.000 sản phẩm và 500.000 dòng bán hàng.

<details>
<summary><b>Bấm để mở script tạo CSDL shop_cache</b> (chép toàn bộ và chạy một lần)</summary>

```sql
DROP DATABASE IF EXISTS shop_cache;
CREATE DATABASE shop_cache CHARACTER SET utf8mb4;
USE shop_cache;

CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    price INT NOT NULL
);

CREATE TABLE order_items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    KEY idx_items_product (product_id)
);

SET SESSION cte_max_recursion_depth = 1000000;

INSERT INTO products (id, name, price)
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 10000)
SELECT i, CONCAT('Sản phẩm ', i), 10000 + (i * 7919 % 490) * 1000 FROM n;

INSERT INTO order_items (product_id, quantity)
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 500000)
SELECT 1 + FLOOR(10000 * POW(RAND(i), 3)), 1 + i % 3 FROM n;

UPDATE products SET name = 'Trà sữa', price = 30000 WHERE id = 1;
UPDATE products SET name = 'Bánh mì', price = 20000 WHERE id = 2;
UPDATE products SET name = 'Cà phê', price = 25000 WHERE id = 3;

DROP USER IF EXISTS 'shop'@'localhost';
CREATE USER 'shop'@'localhost' IDENTIFIED BY 'shop123';
GRANT ALL ON shop_cache.* TO 'shop'@'localhost';
```

</details>

Redis thì chỉ cần chạy lên là dùng được: `docker run -d --name redis -p 6379:6379 redis:7`, rồi mở `docker exec -it redis redis-cli`.

Muốn tự chạy các chương trình đo thì cài `pip install pymysql cryptography redis`, tạo file `common.py` dưới đây và để mọi file `.py` của bài vào cùng một thư mục. Không muốn chạy thì bỏ qua.

<details>
<summary><b>Bấm để mở file common.py</b></summary>

```python
import json, random, threading, time
import pymysql, redis

r = redis.Redis(decode_responses=True)

def connect():
    return pymysql.connect(host="127.0.0.1", user="shop", password="shop123",
                           database="shop_cache", autocommit=True)

# Năm món bán chạy nhất, dùng cho trang chủ
TOP = """SELECT p.id, p.name, p.price, t.sold
         FROM (SELECT product_id, SUM(quantity) AS sold FROM order_items
               GROUP BY product_id ORDER BY sold DESC LIMIT 5) AS t
         JOIN products AS p ON p.id = t.product_id ORDER BY t.sold DESC"""

def query(conn, sql, args=()):
    with conn.cursor() as cur:
        cur.execute(sql, args)
        return cur.fetchall()
```

</details>

---

## 2. Cache giúp được gì?

### 2.1. Đo thử

Hai câu hỏi rất khác nhau, mỗi câu hỏi MySQL rồi hỏi Redis:

- **Câu nặng:** năm món bán chạy nhất. MySQL phải cộng 500.000 dòng.
- **Câu nhẹ:** thông tin một sản phẩm theo `id`. MySQL tra khóa chính là ra.

<details>
<summary><b>Bấm để mở chương trình đo latency.py</b></summary>

```python
from common import *
import statistics

def measure(name, job, times):
    ms = []
    for _ in range(times):
        start = time.perf_counter()
        job()
        ms.append((time.perf_counter() - start) * 1000)
    print(f"{name:<34}{statistics.median(ms):>9.2f} ms")

conn = connect()
r.set("home:top5", json.dumps([list(map(str, row)) for row in query(conn, TOP)]))
r.set("product:1", '{"id":1,"name":"Trà sữa","price":30000}')

measure("Câu nặng, hỏi MySQL", lambda: query(conn, TOP), 9)
measure("Câu nặng, hỏi Redis", lambda: r.get("home:top5"), 2000)
measure("Câu nhẹ,  hỏi MySQL", lambda: query(conn, "SELECT * FROM products WHERE id = 1"), 2000)
measure("Câu nhẹ,  hỏi Redis", lambda: r.get("product:1"), 2000)
```

</details>

**Thời gian một lần hỏi (lấy số ở giữa của nhiều lần đo):**

```text
Câu nặng, hỏi MySQL                  765.34 ms
Câu nặng, hỏi Redis                    0.06 ms
Câu nhẹ,  hỏi MySQL                    0.10 ms
Câu nhẹ,  hỏi Redis                    0.06 ms
```

Đọc kỹ bốn con số này, vì chúng nói lên gần hết bài học:

- Với **câu nặng**, cache nhanh hơn hàng nghìn lần. Đáng làm.
- Với **câu nhẹ**, chỉ nhanh hơn vài phần trăm của một mili giây. Không ai nhận ra, mà bạn phải gánh thêm nguy cơ trả lời sai.
- Redis trả lời hai câu nhanh **như nhau**. Nó không tính toán gì, chỉ lấy đồ đã cất ra.

### 2.2. Sửa câu truy vấn trước, cache sau

Gần một giây cho năm món bán chạy là chậm bất thường. Trước khi nghĩ tới cache, hãy hỏi: **câu này có đang thiếu index không?** Index hiện tại chỉ có `product_id`, nên với mỗi dòng MySQL phải quay lại bảng để lấy `quantity`. Thêm cột đó vào index:

```sql
ALTER TABLE order_items
    DROP KEY idx_items_product,
    ADD KEY idx_items_product (product_id, quantity);
```

**Đo lại bằng chương trình cũ:**

```text
Câu nặng, hỏi MySQL                   56.48 ms
Câu nặng, hỏi Redis                    0.06 ms
```

Một dòng `ALTER TABLE` đã nhanh hơn trên mười lần, và **không có rủi ro dữ liệu cũ nào**. Từ đây trở đi bài dùng index mới.

> [!IMPORTANT]
> Cache không chữa được câu truy vấn viết dở, nó chỉ **giấu** đi. Tới lúc cache trống, câu chậm đó hiện nguyên hình, đúng lúc đông khách nhất. Thứ tự đúng là: đo, sửa truy vấn và index ([bài tối ưu truy vấn](../database/performance/03-query-optimization.md)), rồi mới cache.

### 2.3. Tỷ lệ trúng: con số quan trọng nhất

Cache chỉ có ích khi **trúng**. Trượt thì còn chậm hơn không có cache, vì phải hỏi cả hai nơi.

> **Tỷ lệ trúng (hit ratio)** = số lần tìm thấy trong cache / tổng số lần hỏi.

Giả sử hỏi cache mất 1 ms, hỏi database mất 100 ms, và có 1.000 lượt hỏi mỗi giây:

| Tỷ lệ trúng | Thời gian trung bình | Số lượt xuống database mỗi giây |
| ---: | :--- | ---: |
| 0% (không cache) | 100 ms | 1.000 |
| 50% | 1 + 50% × 100 = 51 ms | 500 |
| 90% | 1 + 10% × 100 = 11 ms | 100 |
| 99% | 1 + 1% × 100 = 2 ms | **10** |

![Một nghìn lượt hỏi đi vào cache, chín trăm lượt trúng được trả lời ngay, một trăm lượt trượt mới xuống database](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/02-hit-miss.png)

Để ý hai dòng cuối. Từ 90% lên 99% nghe như chỉ tăng chút ít, nhưng số lượt xuống database giảm **mười lần**. Ngược lại, đang 99% mà tụt xuống 90% thì database phải gánh gấp mười, và có thể gục.

### 2.4. Khi nào nên, khi nào không?

Nên cache khi có đủ **ba điều**: đọc **nhiều**, sửa **ít**, và **cũ một chút cũng không sao**.

| Dữ liệu | Cache? | Vì sao |
| :--- | :---: | :--- |
| Năm món bán chạy trên trang chủ | Có | Tính nặng, ai cũng xem, cũ 5 phút không ai để ý |
| Tên, mô tả, ảnh sản phẩm | Có | Đọc rất nhiều, mấy tuần mới sửa |
| Số dư tài khoản lúc chuyển tiền | Không | Cũ một giây cũng thành mất tiền |
| Số vé còn lại lúc **quyết định bán** | Không | Phải hỏi database, xem [bài race condition](./01-race-condition.md) |
| Lịch sử mua hàng của một người | Thường là không | Chỉ một người xem, vài lần một tháng, gần như không bao giờ trúng |

---

## 3. Cache nằm ở đâu?

### 3.1. Sáu nơi trên đường đi

Một lần mở trang web đi qua nhiều chặng. Chặng nào cũng có thể cất sẵn câu trả lời, và càng gần người dùng thì càng nhanh:

![Đường đi của một yêu cầu: trình duyệt, CDN, reverse proxy, bộ nhớ ứng dụng, Redis, MySQL, nơi nào cũng có thể cache](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/02-layers.png)

| Nơi | Cất gì hợp | Ai dùng chung | Khó nhất là |
| :--- | :--- | :--- | :--- |
| **Trình duyệt** | Ảnh, CSS, JavaScript | Một người | Không thể sang máy khách mà xóa |
| **CDN** (máy chủ đặt gần người dùng, ở nhiều nước) | Ảnh, video, trang ai xem cũng giống nhau | Cả một vùng | Lỡ cất trang riêng của người này rồi đưa cho người khác |
| **Reverse proxy** (Nginx đứng trước ứng dụng) | Cả trang HTML, kết quả API công khai | Mọi khách | Như CDN |
| **Bộ nhớ ứng dụng** | Cấu hình, danh mục nhỏ, khóa rất nóng | Một máy chủ | Mỗi máy một bản, dễ lệch nhau |
| **Redis** | Kết quả truy vấn, phiên đăng nhập | Mọi máy chủ | Thêm một thứ phải trông coi |
| **Trong database** (buffer pool) | Các trang dữ liệu hay đọc | Mọi truy vấn | Tự động, bạn chỉ chỉnh được kích thước |

Bạn không cần dùng cả sáu. Phần lớn hệ thống bắt đầu với **trình duyệt** cho file tĩnh và **Redis** cho dữ liệu.

### 3.2. Trình duyệt: hai câu hỏi khác nhau

Máy chủ điều khiển cache của trình duyệt bằng header. Đây là một file CSS do Nginx trả về:

```console
$ curl -sI localhost:8080/static/style.css
HTTP/1.1 200 OK
ETag: "6b0e1c10-17"
Cache-Control: public, max-age=3600
$ curl -sI -H 'If-None-Match: "6b0e1c10-17"' localhost:8080/static/style.css
HTTP/1.1 304 Not Modified
ETag: "6b0e1c10-17"
Cache-Control: public, max-age=3600
```

- **`Cache-Control: max-age=3600`** trả lời câu "**dùng lại được bao lâu?**". Trong một giờ, trình duyệt lấy bản đã cất, **không gửi gì** lên máy chủ. Nhanh nhất có thể.
- **`ETag`** trả lời câu "**bản tôi đang giữ còn đúng không?**". Hết một giờ, trình duyệt gửi lại dấu vân tay của bản cũ trong `If-None-Match`. Chưa đổi thì máy chủ đáp `304 Not Modified` và **không gửi lại nội dung**.

Bốn giá trị hay gặp của `Cache-Control`:

| Giá trị | Nghĩa |
| :--- | :--- |
| `public, max-age=31536000` | Ai cũng cất được, dùng cả năm. Cho file có mã trong tên |
| `private, max-age=60` | Chỉ trình duyệt của người này được cất, CDN thì không |
| `no-cache` | **Được cất**, nhưng lần nào cũng phải hỏi lại xem còn đúng không |
| `no-store` | Không được cất. Cho trang có thông tin nhạy cảm |

> [!WARNING]
> Đã trả `max-age` một năm thì **không có cách nào** gọi về từng máy khách để xóa. Vì vậy người ta đặt mã nội dung vào tên file: `style.8f3a.css`. Sửa file thì tên đổi, trình duyệt coi là file mới.

### 3.3. Nginx đứng trước ứng dụng

Ứng dụng mất 300 ms để tạo trang chủ. Để Nginx giữ hộ kết quả trong 3 giây:

```nginx
proxy_cache_path /var/cache/nginx keys_zone=pages:10m;

server {
    listen 8080;
    location / {
        proxy_pass http://127.0.0.1:9000;          # ứng dụng thật
        proxy_cache pages;
        proxy_cache_valid 200 3s;                  # giữ 3 giây
        proxy_cache_lock on;                       # nhiều người cùng hỏi thì chỉ một người đi
        add_header X-Cache $upstream_cache_status; # in ra để biết trúng hay trượt
    }
}
```

**Hỏi ba lần liền, rồi chờ 5 giây hỏi lại:**

```text
lần 1: MISS, 0.301581 giây
lần 2: HIT, 0.000268 giây
lần 3: HIT, 0.000219 giây
lần 4: EXPIRED, 0.301637 giây
```

`MISS` là trượt, `HIT` là trúng, `EXPIRED` là có nhưng đã quá hạn. Chỉ 3 giây thôi, nhưng nếu có 1.000 người xem mỗi giây thì ứng dụng chỉ phải làm việc khoảng một lần mỗi 3 giây thay vì 3.000 lần. Kiểu này gọi là **micro-caching**.

### 3.4. Trong ứng dụng hay Redis?

Cất trong bộ nhớ của ứng dụng thì nhanh nhất, vì không phải đi qua mạng. Nhưng chạy hai máy chủ là có hai tờ giấy nhớ:

```mermaid
flowchart LR
    U1["Khách 1"] --> A["Máy chủ A<br/>giấy nhớ: 30.000"]
    U2["Khách 2"] --> B["Máy chủ B<br/>giấy nhớ: 35.000"]
    A --> R[("Redis<br/>một bản chung")]
    B --> R
    R --> D[("MySQL<br/>giá đúng: 35.000")]
```

Máy B vừa đổi giá và tự sửa giấy của mình. Máy A không biết. Khách tải lại trang, lúc thấy 30.000, lúc thấy 35.000.

| | Bộ nhớ ứng dụng | Redis |
| :--- | :--- | :--- |
| Tốc độ | Nhanh nhất, không qua mạng | Thêm một vòng mạng, thường dưới 1 ms |
| Nhiều máy chủ | Mỗi máy một bản | Một bản chung |
| Khởi động lại ứng dụng | Mất hết | Vẫn còn |
| Hợp cho | Thứ gần như không đổi, khóa cực nóng | Phần còn lại |

Hệ thống lớn dùng **cả hai**: hỏi bộ nhớ trước (hạn vài giây), rồi Redis, rồi mới tới MySQL. Hạn ở tầng đầu phải rất ngắn, để lệch cũng chỉ lệch vài giây.

---

## 4. Cache-aside: mẫu dùng nhiều nhất

### 4.1. Đọc

"Aside" là để bên cạnh: ứng dụng tự hỏi cache, tự hỏi database, tự cất. Cache và database **không biết gì về nhau**.

```mermaid
flowchart TD
    A["Cần giá sản phẩm 1"] --> B{"Redis có<br/>price:1 không?"}
    B -- "Có (hit)" --> C["Trả về luôn"]
    B -- "Không (miss)" --> D["Hỏi MySQL"]
    D --> E["Cất vào Redis<br/>kèm hạn dùng"]
    E --> C
```

Hai khách cùng xem giá trà sữa, người trước người sau:

| Bước | Khách 1 | Khách 2 |
| :---: | :--- | :--- |
| 1 | Redis: `GET price:1`<br>→ (nil) |  |
| 2 | MySQL: `SELECT price FROM products WHERE id = 1;`<br>→ 30000 |  |
| 3 | Redis: `SET price:1 30000 EX 600`<br>→ OK |  |
| 4 |  | Redis: `GET price:1`<br>→ "30000" |

Khách 1 phải đi cả vòng. Khách 2 chỉ tốn một bước, và MySQL không hề biết khách 2 tồn tại.

(Ví dụ chỉ cất một con số cho dễ nhìn. Thực tế người ta hay cất cả cục JSON của sản phẩm.)

### 4.2. Ghi

Đổi giá thì làm đúng thứ tự này: **sửa database trước, xóa cache sau**.

| Bước | Người sửa giá | Khách |
| :---: | :--- | :--- |
| 1 | MySQL: `UPDATE products SET price = 35000 WHERE id = 1;`<br>→ 1 row |  |
| 2 | Redis: `DEL price:1`<br>→ (integer) 1 |  |
| 3 |  | Redis: `GET price:1`<br>→ (nil) |
| 4 |  | MySQL: `SELECT price FROM products WHERE id = 1;`<br>→ 35000 |
| 5 |  | Redis: `SET price:1 35000 EX 600`<br>→ OK |

Để ý: người sửa giá **không ghi giá mới** vào cache, chỉ xóa. Khách kế tiếp sẽ tự lấy bản mới. Vì sao phải thế thì mục 6 giải thích.

### 4.3. Luôn đặt hạn

`EX 600` là tự xóa sau 600 giây. Đây là **lưới an toàn**: lỡ có chỗ nào quên xóa cache, thì chậm nhất 10 phút sau mọi thứ cũng tự đúng lại.

Đặt bao lâu? Hỏi ngược lại: "dữ liệu này cũ **tối đa bao lâu** thì vẫn chấp nhận được?" Câu trả lời chính là TTL.

| Dữ liệu | TTL hợp lý | Lý do |
| :--- | :--- | :--- |
| Danh mục, tỉnh thành | Vài giờ tới một ngày | Gần như không đổi |
| Thông tin sản phẩm | 5 tới 30 phút | Có xóa khi sửa, TTL chỉ là lưới đỡ |
| Bảng xếp hạng, món bán chạy | 1 tới 5 phút | Ai cũng biết nó chỉ gần đúng |
| Kết quả "không tìm thấy" | 30 tới 60 giây | Thứ đó có thể sắp được tạo ra |

### 4.4. Đặt tên khóa

Tên khóa phải chứa **mọi thứ làm cho câu trả lời khác đi**. Thiếu một thứ là người này nhận câu trả lời của người khác:

| Khóa | Có ổn không? |
| :--- | :--- |
| `product:1` | Ổn |
| `products:page=2:sort=price:category=5` | Ổn, có đủ trang, cách xếp và danh mục |
| `products:page=2` | **Không.** Người xếp theo giá và người xếp theo tên nhận cùng một danh sách |
| `cart` | **Không, và rất nguy hiểm.** Mọi người dùng chung một giỏ hàng |
| `cart:user=42` | Ổn |

---

## 5. Các mẫu đọc và ghi khác

Cache-aside để ứng dụng tự lo mọi việc. Có vài cách phân công khác:

![Bốn mẫu: cache-aside, write-through, write-behind và refresh-ahead, khác nhau ở chỗ ai ghi vào đâu trước](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/02-patterns.png)

| Mẫu | Làm thế nào | Được gì | Mất gì |
| :--- | :--- | :--- | :--- |
| **Cache-aside** | Trượt thì ứng dụng tự hỏi database rồi cất | Đơn giản, Redis chết vẫn chạy được | Lần đầu luôn chậm |
| **Read-through** | Như trên, nhưng **thư viện cache** tự đi hỏi giúp | Code gọn | Phụ thuộc thư viện |
| **Write-through** | Ghi vào cache và database **cùng lúc**, xong cả hai mới báo thành công | Đọc lại là có ngay bản mới | Ghi chậm hơn, cất cả thứ không ai đọc |
| **Write-behind** | Ghi vào cache, báo xong ngay, **lát sau** mới gom lại ghi xuống database | Ghi cực nhanh, gom được nhiều lần sửa thành một | Cache chết trước khi kịp ghi là **mất dữ liệu** |
| **Refresh-ahead** | Làm mới **trước khi** hết hạn, thường bằng một công việc chạy nền tính sẵn | Người dùng không bao giờ phải chờ | Tính cả những lúc không ai xem |

**Write-behind hợp cho lượt xem.** Mỗi lượt xem là một lần `UPDATE` thì database chịu không nổi. Cộng trong Redis, mỗi phút ghi xuống một lần:

```text
> INCR views:1
(integer) 1
> INCR views:1
(integer) 2
> INCRBY views:1 40
(integer) 42
> SET views:1 0 GET
"42"
```

`SET ... GET` lấy ra 42 và đặt về 0 trong **một** lệnh, không sót lượt nào chen vào giữa. Rồi chạy một câu `UPDATE ... SET views = views + 42`. 42 lần ghi thành một.

Mất vài chục lượt xem khi Redis chết thì chấp nhận được. Mất vài chục **đơn hàng** thì không, nên đừng dùng write-behind cho đơn hàng.

**Refresh-ahead hợp cho trang chủ.** Cứ mỗi phút, một công việc hẹn giờ tính năm món bán chạy rồi cất. Mọi khách đều trúng, kể cả người đầu tiên.

> **Mặc định nên chọn:** cache-aside, kèm TTL và xóa khi sửa. Chỉ đổi sang mẫu khác khi có lý do rõ ràng.

---

## 6. Vì sao cache trả lời sai?

Trong ngành có câu nói đùa rằng hai việc khó nhất là **đặt tên** và **xóa cache đúng lúc**. Mục này là việc thứ hai. Mỗi bảng dưới đây được chạy thật từng bước.

### 6.1. Quên xóa

| Bước | Người sửa giá | Khách |
| :---: | :--- | :--- |
| 1 | MySQL: `UPDATE products SET price = 35000 WHERE id = 1;`<br>→ 1 row |  |
| 2 |  | Redis: `GET price:1`<br>→ "30000" |
| 3 |  | Redis: `TTL price:1`<br>→ (integer) 600 |

Khách sẽ thấy giá cũ thêm gần 10 phút nữa. Đây là lỗi hay gặp nhất, thường do có **nhiều chỗ** cùng sửa một bảng: trang quản trị nhớ xóa cache, còn công việc chạy ban đêm hay người gõ SQL tay thì quên.

**Cách tránh:** gom việc sửa sản phẩm về **một** hàm duy nhất, và hàm đó luôn xóa cache.

### 6.2. Ghi đè thay vì xóa

Nghe hợp lý: đổi giá xong thì ghi luôn giá mới vào cache, khỏi mất công hỏi lại. Nhưng hai người cùng sửa thì sao?

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | MySQL: `UPDATE products SET price = 35000 WHERE id = 1;`<br>→ 1 row |  |
| 2 |  | MySQL: `UPDATE products SET price = 40000 WHERE id = 1;`<br>→ 1 row |
| 3 |  | Redis: `SET price:1 40000 EX 600`<br>→ OK |
| 4 | Redis: `SET price:1 35000 EX 600`<br>→ OK |  |
| 5 | MySQL: `SELECT price FROM products WHERE id = 1;`<br>→ 40000 |  |
| 6 |  | Redis: `GET price:1`<br>→ "35000" |

Database là 40.000, cache là 35.000. Lệnh của A bị trễ trên mạng một chút là đủ sai. Nếu cả hai **chỉ xóa** thì xóa trước hay xóa sau đều như nhau, không thể sai kiểu này.

### 6.3. Xóa trước, sửa sau

Đảo thứ tự: xóa cache trước cho chắc, rồi mới sửa database.

| Bước | Người sửa giá | Khách |
| :---: | :--- | :--- |
| 1 | Redis: `DEL price:1`<br>→ (integer) 1 |  |
| 2 |  | Redis: `GET price:1`<br>→ (nil) |
| 3 |  | MySQL: `SELECT price FROM products WHERE id = 1;`<br>→ 30000 |
| 4 |  | Redis: `SET price:1 30000 EX 600`<br>→ OK |
| 5 | MySQL: `UPDATE products SET price = 35000 WHERE id = 1;`<br>→ 1 row |  |
| 6 |  | Redis: `GET price:1`<br>→ "30000" |

Khách chen vào giữa, đọc giá cũ rồi **cất lại** giá cũ. Sửa xong mà cache vẫn sai. Trang càng đông khách thì càng dễ có người chen vào.

![Xóa cache trước rồi mới sửa database, khách chen vào giữa và cất lại giá cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/02-stale-race.png)

### 6.4. Xóa khi chưa COMMIT

Đúng thứ tự rồi, nhưng việc xóa nằm **bên trong** transaction:

| Bước | Người sửa giá | Khách |
| :---: | :--- | :--- |
| 1 | MySQL: `START TRANSACTION;` |  |
| 2 | MySQL: `UPDATE products SET price = 35000 WHERE id = 1;`<br>→ 1 row |  |
| 3 | Redis: `DEL price:1`<br>→ (integer) 1 |  |
| 4 |  | Redis: `GET price:1`<br>→ (nil) |
| 5 |  | MySQL: `SELECT price FROM products WHERE id = 1;`<br>→ 30000 |
| 6 |  | Redis: `SET price:1 30000 EX 600`<br>→ OK |
| 7 | MySQL: `COMMIT;` |  |
| 8 |  | Redis: `GET price:1`<br>→ "30000" |

Trước khi `COMMIT`, người khác chưa thấy giá mới ([bài transaction](../database/sql/08-transactions.md)). Khách đọc giá cũ là đúng luật, nhưng cất lại thì thành sai. **Phải xóa sau khi `COMMIT`.**

### 6.5. Đúng thứ tự vẫn còn khe hở

`COMMIT` rồi mới xóa là cách tốt nhất trong các cách đơn giản. Nhưng vẫn còn một khe rất hẹp:

| Bước | Người sửa giá | Khách |
| :---: | :--- | :--- |
| 1 |  | Redis: `GET price:1`<br>→ (nil) |
| 2 |  | MySQL: `SELECT price FROM products WHERE id = 1;`<br>→ 30000 |
| 3 | MySQL: `UPDATE products SET price = 35000 WHERE id = 1;`<br>→ 1 row |  |
| 4 | Redis: `DEL price:1`<br>→ (integer) 0 |  |
| 5 |  | Redis: `SET price:1 30000 EX 600`<br>→ OK |
| 6 | Redis: `GET price:1`<br>→ "30000" |  |

Cần ba chuyện xảy ra cùng lúc: cache **đang trống**, khách đọc **trước** khi sửa, và khách cất **sau** khi xóa. Bình thường khách đọc rồi cất ngay trong một phần nghìn giây, nên hiếm khi trúng. Hiếm chứ không phải không bao giờ.

### 6.6. Năm cách giữ cho đúng

Từ đơn giản tới phức tạp. Phần lớn hệ thống chỉ cần hai cách đầu:

| Cách | Làm gì | Còn sai tối đa |
| :--- | :--- | :--- |
| **1. TTL** | Mọi khóa đều có hạn | Đúng bằng TTL |
| **2. Xóa sau `COMMIT`** | Như mục 4.2 | Gần như không, trừ khe hở ở 6.5 |
| **3. Xóa lần hai** | Xóa ngay, rồi xóa thêm lần nữa sau khoảng một giây | Khoảng một giây |
| **4. So phiên bản** | Chỉ cho cất khi bản của mình **mới hơn** bản đang có | Không cất đè bản cũ lên bản mới |
| **5. Nghe nhật ký của database** | Một chương trình đọc binlog của MySQL, thấy dòng nào đổi thì xóa khóa đó (gọi là **CDC**) | Rất ngắn, bằng độ trễ khi đọc nhật ký. Không ai quên xóa được, kể cả người gõ SQL tay |

**Cách 4** cần một cột `version` tăng dần trong bảng, như cột `version` ở [bài race condition](./01-race-condition.md#6-cách-3-cột-version). Đoạn Lua so và ghi liền một mạch:

```bash
cat > /tmp/cachelab/set_newer.lua <<'LUA'
-- KEYS[1]: khóa    ARGV: phiên bản, giá trị, hạn dùng (giây)
local current = tonumber(redis.call('HGET', KEYS[1], 'version') or -1)
if tonumber(ARGV[1]) <= current then return 'bo qua, da co ban ' .. current end
redis.call('HSET', KEYS[1], 'version', ARGV[1], 'data', ARGV[2])
redis.call('EXPIRE', KEYS[1], ARGV[3])
return 'da cat ban ' .. ARGV[1]
LUA
redis-cli --eval /tmp/cachelab/set_newer.lua p:1 , 8 35000 600
redis-cli --eval /tmp/cachelab/set_newer.lua p:1 , 7 30000 600
redis-cli HGET p:1 data
```

**Cất bản 8 trước, rồi một người chậm chân mang bản 7 tới:**

```text
da cat ban 8
bo qua, da co ban 8
35000
```

Dùng cách này thì khi sửa phải **ghi bản mới** kèm phiên bản, chứ không xóa. Xóa đi là mất luôn số phiên bản để so.

### 6.7. Một sản phẩm nằm trong nhiều khóa

Giá trà sữa không chỉ có ở `price:1`. Nó còn nằm trong trang chủ, trong trang 1 của danh mục đồ uống, trong kết quả tìm "trà". Đổi giá thì xóa những khóa nào? Liệt kê cho đủ là việc rất dễ sót.

**Mẹo: đưa số phiên bản của cả nhóm vào tên khóa.** Muốn bỏ hết thì chỉ cần tăng số:

```text
> SET ver:drinks 7
OK
> SET drinks:v7:page1 "danh sách cũ" EX 600
OK
> INCR ver:drinks
(integer) 8
> GET drinks:v8:page1
(nil)
```

Đọc thì hỏi `ver:drinks` trước, rồi ghép vào tên khóa. Tăng lên 8 là mọi khóa `drinks:v7:...` không còn ai hỏi tới, và tự hết hạn. Không phải đi tìm từng cái để xóa.

---

## 7. Bốn tai nạn của cache

Bốn chuyện này không xảy ra lúc bạn thử trên máy mình. Chúng xảy ra lúc **đông khách nhất**.

### 7.1. Xuyên thủng (penetration)

Ai đó liên tục hỏi sản phẩm số 99999, một mã **không tồn tại**. Redis không có. MySQL cũng không có, nên chẳng có gì để cất. Lần sau hỏi lại y như vậy. Cache trở thành vô dụng.

**Cách phòng: nhớ cả câu trả lời "không có"**, với hạn ngắn.

<details>
<summary><b>Bấm để mở chương trình đo penetration.py</b></summary>

```python
from common import *

conn, db_calls = connect(), 0

def get_product(pid, remember_missing):
    global db_calls
    key = f"product:{pid}"
    data = r.get(key)
    if data == "none":
        return None
    if data is not None:
        return data
    db_calls += 1
    rows = query(conn, "SELECT id, name, price FROM products WHERE id = %s", (pid,))
    if not rows:
        if remember_missing:
            r.set(key, "none", ex=30)               # nhớ cả câu trả lời "không có"
        return None
    data = json.dumps(rows[0], ensure_ascii=False)
    r.set(key, data, ex=600)
    return data

for remember in (False, True):
    r.flushdb()
    db_calls = 0
    for i in range(1000):
        get_product(99999, remember)
    print("Có nhớ 'không có':   " if remember else "Không nhớ 'không có':", "hỏi MySQL", db_calls, "lần")
```

</details>

**1.000 lượt hỏi một mã không tồn tại:**

```text
Không nhớ 'không có': hỏi MySQL 1000 lần
Có nhớ 'không có':    hỏi MySQL 1 lần
```

Nếu kẻ phá mỗi lần hỏi **một mã khác nhau** thì cách này không đủ, vì mã nào cũng là lần đầu. Khi đó cần thêm:

- **Kiểm tra đầu vào:** mã phải là số dương, đúng định dạng. Sai thì từ chối ngay.
- **Giới hạn số lượt gọi** của mỗi người, học ở [bài 3](./03-rate-limiting.md).
- **Bloom filter:** một cấu trúc rất nhỏ, trả lời được "mã này **chắc chắn không có**" hoặc "**có thể** có". Chắc chắn không có thì khỏi hỏi database.

### 7.2. Giẫm đạp (stampede)

Khóa `home:top5` hết hạn lúc 12 giờ trưa. Đúng lúc đó có 100 người mở trang chủ. Cả 100 cùng thấy cache trống, và cùng xuống MySQL hỏi **một câu y hệt nhau**.

![Khóa nóng vừa hết hạn: không phòng thì tất cả cùng xuống MySQL, có khóa thì một người đi còn lại chờ, dùng bản cũ thì không ai phải chờ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/02-stampede.png)

Có hai cách phòng, thử cả hai với 100 người thật sự bấm cùng lúc:

- **Khóa:** ai đặt được khóa `lock:home:top5` thì đi hỏi MySQL. Những người còn lại chờ một chút rồi đọc cache.
- **Trả bản cũ trước:** ghi kèm một "hạn mềm". Quá hạn mềm thì **một** người đi lấy bản mới, những người khác vẫn nhận bản cũ ngay lập tức.

<details>
<summary><b>Bấm để mở chương trình đo stampede.py</b></summary>

```python
from common import *

KEY, PEOPLE = "home:top5", 100
db_calls = 0

def load():
    global db_calls
    db_calls += 1
    conn = connect()
    data = json.dumps([list(map(str, row)) for row in query(conn, TOP)])
    conn.close()
    return data

def plain():                                        # không phòng gì
    data = r.get(KEY)
    if data is None:
        data = load()
        r.set(KEY, data, ex=60)
    return data

def with_lock():                                    # một người đi hỏi, người khác chờ
    while True:
        data = r.get(KEY)
        if data is not None:
            return data
        if r.set("lock:" + KEY, "1", nx=True, ex=5):
            data = r.get(KEY)                       # có thể người trước vừa cất xong
            if data is None:
                data = load()
                r.set(KEY, data, ex=60)
            r.delete("lock:" + KEY)
            return data
        time.sleep(0.02)

def stale():                                        # một người đi hỏi, người khác dùng bản cũ
    box = json.loads(r.get(KEY + ":soft"))
    if box["fresh_until"] < time.time() and r.set("lock:" + KEY, "1", nx=True, ex=5):
        box = {"data": load(), "fresh_until": time.time() + 60}
        r.set(KEY + ":soft", json.dumps(box), ex=600)
        r.delete("lock:" + KEY)
    return box["data"]

def run(name, job):
    global db_calls
    db_calls = 0
    r.delete(KEY, "lock:" + KEY)                    # khóa nóng vừa hết hạn
    r.set(KEY + ":soft", json.dumps({"data": "bản cũ", "fresh_until": 0}))
    waits, gate = [], threading.Barrier(PEOPLE)
    def person():
        gate.wait()
        start = time.perf_counter()
        job()
        waits.append((time.perf_counter() - start) * 1000)
    people = [threading.Thread(target=person) for _ in range(PEOPLE)]
    [p.start() for p in people]
    [p.join() for p in people]
    waits.sort()
    print(f"{name:<22} hỏi MySQL {db_calls:>3} lần | nửa số người chờ dưới {waits[PEOPLE // 2]:>5.0f} ms | lâu nhất {waits[-1]:>5.0f} ms")

run("Không phòng", plain)
run("Khóa, người khác chờ", with_lock)
run("Trả bản cũ trước", stale)
```

</details>

**100 người mở trang chủ đúng lúc khóa vừa hết hạn:**

```text
Không phòng            hỏi MySQL  85 lần | nửa số người chờ dưới  4754 ms | lâu nhất  4875 ms
Khóa, người khác chờ   hỏi MySQL   1 lần | nửa số người chờ dưới   130 ms | lâu nhất   145 ms
Trả bản cũ trước       hỏi MySQL   1 lần | nửa số người chờ dưới    21 ms | lâu nhất    95 ms
```

Câu truy vấn bình thường chưa tới một phần mười giây. Nhưng mấy chục người cùng hỏi thì MySQL phải làm chừng ấy lần **cùng lúc**, và ai cũng phải chờ vài giây. Chỉ cần một khóa nhỏ là số lần hỏi về đúng 1.

> Khóa trong ví dụ viết gọn cho dễ đọc. Khóa dùng thật phải có mã riêng để không xóa nhầm khóa của người khác, xem [bài Redis, mục 5.2](../database/nosql/02-redis.md#52-khóa-phân-tán).

### 7.3. Tuyết lở (avalanche)

Lúc khởi động, hệ thống nạp sẵn 10.000 sản phẩm vào cache, tất cả cùng TTL 10 phút. Đúng 10 phút sau, chúng **cùng hết hạn**.

**Cách phòng:** cộng thêm một khoảng ngẫu nhiên vào TTL (gọi là **jitter**).

<details>
<summary><b>Bấm để mở chương trình mô phỏng avalanche.py</b></summary>

```python
import random
from collections import Counter

random.seed(1)
loaded = [random.uniform(0, 5) for _ in range(10_000)]     # lúc nạp của từng khóa

def busiest_second(ttl):
    return max(Counter(int(at + ttl()) for at in loaded).values())

print("TTL đúng 600 giây:             giây đông nhất có", busiest_second(lambda: 600), "khóa hết hạn")
print("TTL 600 cộng ngẫu nhiên 0-300: giây đông nhất có", busiest_second(lambda: 600 + random.uniform(0, 300)), "khóa hết hạn")
```

</details>

**Mô phỏng 10.000 khóa được nạp trong 5 giây:**

```text
TTL đúng 600 giây:             giây đông nhất có 2058 khóa hết hạn
TTL 600 cộng ngẫu nhiên 0-300: giây đông nhất có 49 khóa hết hạn
```

Tuyết lở còn một dạng nặng hơn: **cả Redis chết**. Mục 9 nói về chuyện đó.

### 7.4. Khóa nóng (hot key)

Một ca sĩ đăng bài mới, và 200.000 người mỗi giây cùng đọc **một** khóa. Redis chạy lệnh bằng một luồng, và khóa đó chỉ nằm trên một máy. Thêm máy Redis cũng vô ích, vì mọi người vẫn hỏi đúng máy đó.

**Cách phòng:**

- Cất thêm trong **bộ nhớ của ứng dụng** với hạn 1 tới 5 giây. Có 20 máy chủ thì Redis chỉ còn nhận khoảng 20 lượt hỏi mỗi vài giây.
- Hoặc **chép ra nhiều khóa**: `post:9:copy1` tới `post:9:copy10`, mỗi lượt đọc chọn ngẫu nhiên một bản.

### 7.5. Bốn tai nạn trong một bảng

| Tai nạn | Dấu hiệu | Phòng bằng |
| :--- | :--- | :--- |
| **Xuyên thủng** | Hỏi thứ không tồn tại, lần nào cũng trượt | Nhớ câu "không có", kiểm tra đầu vào, Bloom filter |
| **Giẫm đạp** | Một khóa nóng hết hạn | Khóa, trả bản cũ trước, tính sẵn |
| **Tuyết lở** | Rất nhiều khóa cùng hết hạn, hoặc Redis chết | TTL ngẫu nhiên, chuẩn bị đường lui |
| **Khóa nóng** | Một khóa được đọc quá nhiều | Cache trong ứng dụng, chép ra nhiều bản |

---

## 8. Cần bao nhiêu bộ nhớ?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Tính nhẩm

Một sản phẩm cất trong Redis tốn bao nhiêu?

```text
> SET product:1 "{\"id\":1,\"name\":\"Trà sữa trân châu đường đen\",\"price\":35000,\"image\":\"/img/1.8f3a.jpg\",\"stars\":4.8}" EX 600
OK
> STRLEN product:1
(integer) 107
> MEMORY USAGE product:1
(integer) 168
```

Nội dung hơn 100 byte, nhưng Redis dùng nhiều hơn: tên khóa, hạn dùng, và phần sổ sách cho mỗi khóa. Khi ước lượng thì lấy kích thước nội dung cộng thêm khoảng 100 byte cho chắc.

Ví dụ một triệu sản phẩm, mỗi cái 1 KB nội dung: khoảng **1,1 GB**. Một máy Redis bình thường thừa sức.

### 8.2. Không cần cất hết

Người ta không xem đều mọi sản phẩm. Vài món được xem rất nhiều, phần lớn gần như không ai xem. Thử mô phỏng 300.000 lượt xem trên 10.000 sản phẩm, với cache chỉ đủ chỗ cho một phần:

<details>
<summary><b>Bấm để mở chương trình mô phỏng hitratio.py</b></summary>

```python
import random
from collections import OrderedDict

random.seed(1)
PRODUCTS, VIEWS = 10_000, 300_000
weights = [1 / rank for rank in range(1, PRODUCTS + 1)]     # món hạng 1 được xem gấp đôi hạng 2, gấp ba hạng 3...
views = random.choices(range(PRODUCTS), weights, k=VIEWS)

for percent in (1, 5, 10, 20, 50):
    size, cache, hits = PRODUCTS * percent // 100, OrderedDict(), 0
    for p in views:
        if p in cache:
            hits += 1
            cache.move_to_end(p)                    # vừa dùng thì về cuối hàng
        else:
            cache[p] = True
            if len(cache) > size:
                cache.popitem(last=False)           # đầy thì bỏ món lâu nhất chưa dùng
    print(f"Cache chứa {percent:>2}% số sản phẩm: trúng {hits / VIEWS:.0%}")
```

</details>

**Tỷ lệ trúng theo kích thước cache:**

```text
Cache chứa  1% số sản phẩm: trúng 39%
Cache chứa  5% số sản phẩm: trúng 59%
Cache chứa 10% số sản phẩm: trúng 67%
Cache chứa 20% số sản phẩm: trúng 77%
Cache chứa 50% số sản phẩm: trúng 89%
```

Cất **1%** số sản phẩm mà đã trúng gần 40%. Cất 20% thì trúng hơn ba phần tư. Từ đó trở đi, thêm bộ nhớ thì được thêm rất ít.

### 8.3. Đầy thì bỏ ai?

Đặt `maxmemory` cho Redis và chọn cách đuổi bớt:

| Cách | Bỏ khóa nào | Hợp khi |
| :--- | :--- | :--- |
| `noeviction` (mặc định) | Không bỏ, **từ chối ghi** | Redis là nơi lưu chính |
| `allkeys-lru` | Lâu nhất **chưa được dùng** | Cache thông thường |
| `allkeys-lfu` | **Ít được dùng** nhất | Có vài món nổi tiếng lâu dài |
| `volatile-ttl` | Sắp hết hạn nhất | Khóa nào cũng có hạn |

**LRU** nghĩ như dọn tủ quần áo: cái lâu nhất chưa mặc thì bỏ. Thử bằng tay, cache chỉ chứa được 3 món:

| Lượt xem | Trong cache (trái là lâu nhất chưa dùng) | Trúng? |
| :---: | :--- | :---: |
| A | A | Không |
| B | A, B | Không |
| C | A, B, C | Không |
| A | B, C, **A** | Có |
| D | C, A, D (bỏ **B**) | Không |
| B | A, D, B (bỏ **C**) | Không |

A vừa được dùng lại nên thoát, còn B bị bỏ dù vào sau A. Cách tự viết LRU bằng Java có ở [bài LinkedHashMap](../java-core/collections/15-linked-hash-map.md).

---

## 9. Khi Redis chết

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đang trúng 95% mà Redis chết thì MySQL đột ngột nhận **gấp 20 lần** bình thường. Cache vốn để đỡ tải, giờ vắng nó thì cả hệ thống theo nhau gục.

Bốn việc nên chuẩn bị trước:

1. **Hạn chờ ngắn.** Redis bình thường trả lời dưới 1 ms, nên chờ 50 ms mà chưa có thì bỏ qua, coi như trượt. Đừng để mỗi khách đứng chờ một Redis đã chết 30 giây.
2. **Lỗi cache không được làm hỏng trang.** Cache là thứ giúp nhanh hơn, không phải thứ bắt buộc phải có. Bắt lỗi rồi đi hỏi MySQL.
3. **Cầu dao.** Lỗi liên tiếp thì ngừng hỏi Redis hẳn trong vài chục giây, thử lại sau.
4. **Chặn bớt ở cửa.** MySQL chỉ gánh được một lượng nhất định. Thà từ chối bớt khách còn hơn để tất cả cùng không vào được. Cách chặn là nội dung của [bài 3](./03-rate-limiting.md).

```python
from common import *

dead = redis.Redis(port=6390, socket_connect_timeout=0.05, socket_timeout=0.05, decode_responses=True)

def get_price(pid):
    try:
        price = dead.get(f"price:{pid}")
        if price is not None:
            return price, "Redis"
    except redis.RedisError as e:
        print("Bỏ qua cache:", type(e).__name__)
    return query(connect(), "SELECT price FROM products WHERE id = %s", (pid,))[0][0], "MySQL"

print("Giá %s, lấy từ %s" % get_price(2))
```

**Redis ở cổng 6390 không hề chạy, trang vẫn ra:**

```text
Bỏ qua cache: ConnectionError
Giá 20000, lấy từ MySQL
```

> [!NOTE]
> Để Redis không chết một mình, hệ thống thật chạy thêm **máy dự phòng** và Sentinel để tự chuyển, hoặc Redis Cluster. Xem [bài Redis, mục 7.4](../database/nosql/02-redis.md#74-sentinel-và-cluster-khác-nhau-thế-nào).

---

## 10. Theo dõi cache

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Thêm cache mà không đo thì không biết nó có ích hay không. Redis tự đếm sẵn số lần trúng và trượt:

```bash
redis-cli CONFIG RESETSTAT > /dev/null
redis-cli SET price:2 20000 > /dev/null
for i in 1 2 3 4 5 6 7 8; do redis-cli GET price:2 > /dev/null; done
redis-cli GET price:777 > /dev/null; redis-cli GET price:888 > /dev/null
redis-cli INFO stats | grep -E "keyspace_(hits|misses)|expired_keys|evicted_keys"
```

**Hỏi 10 lần, trong đó 2 lần hỏi khóa không có:**

```text
expired_keys:0
evicted_keys:0
keyspace_hits:8
keyspace_misses:2
```

Tỷ lệ trúng = 8 / (8 + 2) = 80%.

| Con số | Bình thường | Có chuyện khi |
| :--- | :--- | :--- |
| **Tỷ lệ trúng** | Ổn định, thường trên 80% | Tụt đột ngột: vừa sửa tên khóa, hoặc TTL quá ngắn |
| **`evicted_keys`** | Gần 0, tăng chậm | Tăng nhanh: thiếu bộ nhớ |
| **Bộ nhớ đã dùng** | Dưới `maxmemory` | Chạm trần liên tục |
| **Thời gian trả lời** | Dưới 1 ms | Vài chục ms: có lệnh nặng như `KEYS`, hoặc giá trị quá to |
| **Số câu hỏi vào MySQL** | Thấp hơn hẳn trước khi có cache | Không giảm: đang cache nhầm chỗ |

---

## 11. Ví dụ tổng hợp: thiết kế cache cho trang sản phẩm

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đề phỏng vấn: *"Sàn bán hàng có 10 triệu sản phẩm. Trang chi tiết sản phẩm được xem 50.000 lượt mỗi giây. Giá có thể đổi bất cứ lúc nào. Hãy thiết kế phần cache."*

### 11.1. Hỏi cho rõ

| Câu hỏi | Giả sử được trả lời |
| :--- | :--- |
| Giá trên trang được phép cũ bao lâu? | Tối đa 1 phút. Lúc **thanh toán** thì phải đúng |
| Bao nhiêu lần sửa mỗi giây? | Khoảng 100 |
| Người xem có dồn vào vài món không? | Có, 20% số món chiếm phần lớn lượt xem |
| Mọi người thấy trang giống nhau không? | Giống, trừ giỏ hàng và phần gợi ý |

Đọc 50.000, ghi 100: **đọc gấp 500 lần ghi**. Đúng kiểu bài toán của cache.

### 11.2. Tính nhẩm

- **Bộ nhớ:** cất 20% của 10 triệu là 2 triệu món. Mỗi món khoảng 2 KB: **4 GB**. Một máy Redis chứa được, thêm một máy dự phòng.
- **Tải xuống MySQL:** trúng 95% thì còn 5% của 50.000 là **2.500** lượt mỗi giây. Nếu quá sức thì thêm máy đọc phụ ([replication](../database/scaling/01-replication.md)), hoặc nâng tỷ lệ trúng lên 98% để còn 1.000.
- **Tải vào Redis:** 50.000 lượt mỗi giây, một máy vẫn làm được.

### 11.3. Chia trang ra từng phần

Đừng cất cả trang vào một khóa. Mỗi phần thay đổi với tốc độ khác nhau:

| Phần | Cất ở đâu | TTL | Khi sửa |
| :--- | :--- | :--- | :--- |
| Ảnh | CDN | 1 năm | Đổi tên file |
| Tên, mô tả | Redis `product:{id}` | 30 phút + ngẫu nhiên | Xóa khóa |
| Giá | Redis `price:{id}` | 60 giây | Xóa khóa |
| Số sao, số đánh giá | Redis `rating:{id}` | 10 phút | Để tự hết hạn |
| "Còn hàng" hay "hết hàng" | Redis `stock:{id}` | 5 giây | Để tự hết hạn |
| Giỏ hàng, giá lúc thanh toán | **Không cache** | | Hỏi thẳng MySQL |

### 11.4. Đường đi của một lượt xem

```mermaid
sequenceDiagram
    participant K as Khách
    participant C as CDN
    participant A as Ứng dụng
    participant R as Redis
    participant M as MySQL
    K->>C: ảnh sản phẩm
    C-->>K: có sẵn, trả ngay
    K->>A: mở trang sản phẩm 1
    A->>R: MGET product:1 price:1 rating:1 stock:1
    R-->>A: có 3 phần, thiếu price:1
    A->>M: hỏi giá của sản phẩm 1
    M-->>A: 35.000
    A->>R: SET price:1 35000 EX 60
    A-->>K: trang đầy đủ
```

`MGET` hỏi bốn khóa trong **một** vòng mạng, thay vì đi bốn lần.

### 11.5. Khi người bán đổi giá

1. `UPDATE` trong MySQL, rồi `COMMIT`.
2. `DEL price:1`.
3. Nếu bước 2 lỗi (Redis bận, mất mạng) thì sao? Giá cũ sống thêm tối đa 60 giây nhờ TTL, vẫn trong mức cho phép.

Muốn chắc hơn nữa thì dùng CDC như mục 6.6: đọc binlog rồi xóa khóa. Người gõ SQL tay cũng không gây lệch được.

### 11.6. Lúc trả tiền

Trang có thể hiện giá cũ vài chục giây. Lúc trả tiền thì không được. Khách bấm mua với giá **đang nhìn thấy** là 30.000, trong khi giá thật đã là 35.000:

```sql
SELECT id, price, price = 30000 AS dung_gia_khach_thay FROM products WHERE id = 1;
```

**Kết quả:**

```text
+----+-------+---------------------+
| id | price | dung_gia_khach_thay |
+----+-------+---------------------+
|  1 | 35000 |                   0 |
+----+-------+---------------------+
1 row in set
```

Kết quả 0: không khớp. Ứng dụng báo "Giá vừa đổi thành 35.000, bạn có muốn mua tiếp không?" thay vì lặng lẽ tính giá khác. **Cache dùng để hiển thị, database dùng để quyết định.**

### 11.7. Chống tai nạn

| Tai nạn | Trong thiết kế này |
| :--- | :--- |
| Xuyên thủng | Nhớ "không có" 30 giây. Mã sản phẩm sai định dạng thì từ chối ngay |
| Giẫm đạp | Món đang được quảng cáo: trả bản cũ trước, một người đi lấy bản mới |
| Tuyết lở | Mọi TTL đều cộng ngẫu nhiên. Redis có máy dự phòng |
| Khóa nóng | Cache thêm trong ứng dụng 2 giây cho vài trăm món nóng nhất |

### 11.8. Nói về giới hạn

Kết thúc bằng một câu: *"Thiết kế này chấp nhận trang hiện giá cũ tối đa một phút để đổi lấy tốc độ, và luôn kiểm tra lại giá trong database lúc thanh toán. Nếu nghiệp vụ không cho phép lệch dù một giây, em sẽ bỏ cache phần giá, và tăng số máy đọc của database."*

---

## 12. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 12.1. Tăng thêm một chút

Tỷ lệ trúng đang là 90%. Bạn chỉnh lại được 95%. Số câu hỏi xuống database giảm bao nhiêu?

<details>
<summary><b>Xem đáp án</b></summary>

Giảm **một nửa**. Trượt từ 10% xuống còn 5%. Nhìn vào tỷ lệ **trượt** mới thấy đúng tác dụng của cache.

</details>

### 12.2. `no-cache` nghĩa là gì?

Máy chủ trả `Cache-Control: no-cache`. Trình duyệt có cất file đó không?

<details>
<summary><b>Xem đáp án</b></summary>

**Có.** Tên gọi dễ gây hiểu nhầm. `no-cache` là "được cất, nhưng trước khi dùng phải hỏi lại máy chủ". Chưa đổi thì nhận 304, không tải lại nội dung. Cấm cất hẳn là `no-store`.

</details>

### 12.3. Còn sai ở đâu?

```text
START TRANSACTION
UPDATE products SET price = 35000 WHERE id = 1
DEL product:1                      (lệnh Redis)
INSERT INTO price_history ...
COMMIT
```

<details>
<summary><b>Xem đáp án</b></summary>

Xóa cache khi **chưa `COMMIT`**. Giữa `DEL` và `COMMIT`, một khách có thể đọc giá cũ rồi cất lại, như mục 6.4. Chuyển `DEL` xuống sau `COMMIT`.

</details>

---

## 13. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Cache để che một câu truy vấn thiếu index | Cache trống là lộ ra. Sửa truy vấn trước |
| 2 | Cache cả câu vốn đã rất nhanh | Thêm rủi ro dữ liệu cũ mà không nhanh hơn bao nhiêu |
| 3 | Không đặt TTL | Lệch một lần là sai mãi mãi |
| 4 | Sửa database mà quên xóa cache ở một chỗ | Gom việc sửa về một hàm duy nhất |
| 5 | Ghi giá trị mới vào cache thay vì xóa | Hai người cùng sửa thì có thể lệch. Nên xóa |
| 6 | Xóa cache trước khi sửa, hoặc trước khi `COMMIT` | Khách chen vào cất lại bản cũ |
| 7 | Tên khóa thiếu mã người dùng | Người này thấy dữ liệu của người kia |
| 8 | Để CDN cất trang cá nhân | Lộ thông tin. Dùng `private` hoặc `no-store` |
| 9 | Mọi khóa cùng một TTL | Cùng hết hạn, tuyết lở. Cộng thêm ngẫu nhiên |
| 10 | Redis lỗi là cả trang lỗi | Bắt lỗi, đi hỏi database, đặt hạn chờ ngắn |
| 11 | Dùng số trong cache để quyết định trừ kho, trừ tiền | Bán lố. Quyết định phải ở database |
| 12 | Không theo dõi tỷ lệ trúng | Không biết cache đang giúp hay chỉ tốn tiền |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - **Cache** là chỗ cất câu trả lời để khỏi hỏi lại. Nhanh, nhưng có thể **cũ**.
> - **Nên cache** thứ đọc nhiều, sửa ít, cũ một chút không sao. Sửa truy vấn trước, cache sau.
> - **Tỷ lệ trúng** từ 90% lên 99% làm tải xuống database giảm mười lần.
> - **Sáu nơi:** trình duyệt, CDN, reverse proxy, bộ nhớ ứng dụng, Redis, buffer pool của database.
> - **Cache-aside:** đọc cache, trượt thì hỏi database rồi cất kèm TTL. Sửa thì `COMMIT` rồi **xóa** khóa.
> - **Đừng ghi đè, đừng xóa sớm.** Cả hai đều để lại giá trị cũ.
> - **Bốn tai nạn:** xuyên thủng (nhớ "không có"), giẫm đạp (khóa hoặc trả bản cũ), tuyết lở (TTL ngẫu nhiên), khóa nóng (cache trong ứng dụng).
> - **Cache để hiển thị, database để quyết định.**

**Trả lời phỏng vấn trong 30 giây:** *"Cache là lớp cất sẵn kết quả để giảm thời gian trả lời và giảm tải cho database. Em thường dùng cache-aside với Redis: đọc cache trước, trượt thì đọc database rồi cất kèm TTL, còn khi sửa thì commit xong mới xóa khóa. Em xóa chứ không ghi đè để tránh hai lần ghi tới sai thứ tự. Ba thứ em luôn phòng là hỏi thứ không tồn tại, khóa nóng hết hạn và nhiều khóa hết hạn cùng lúc. Dữ liệu quyết định như giá lúc thanh toán hay số vé còn lại thì em luôn đọc từ database."*

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 15.1. Dễ: Có cache không, bao lâu?

Với mỗi thứ sau, trả lời: có nên cache không, ở đâu, TTL bao lâu, khi sửa thì làm gì?

1. Logo của trang web
2. Danh sách tỉnh thành trong form địa chỉ
3. Số tiền trong ví điện tử
4. Mười bài viết đọc nhiều nhất hôm nay
5. Thông báo chưa đọc của từng người

<details>
<summary><b>Gợi ý</b></summary>

Hỏi ba câu: đọc có nhiều không, sửa có ít không, cũ một chút có ai thiệt không?

</details>

<details>
<summary><b>Lời giải</b></summary>

| Thứ | Cache? | Ở đâu, bao lâu | Khi sửa |
| :--- | :---: | :--- | :--- |
| 1. Logo | Có | Trình duyệt và CDN, một năm | Đổi tên file |
| 2. Tỉnh thành | Có | Bộ nhớ ứng dụng, một ngày | Khởi động lại, hoặc chờ hết hạn |
| 3. Số dư ví | Không | | Luôn hỏi database |
| 4. Mười bài hot | Có | Redis, 1 tới 5 phút, tính sẵn | Để tự hết hạn |
| 5. Thông báo chưa đọc | Tùy | Redis `unread:{user}`, đếm bằng `INCR` | Đọc rồi thì đặt về 0 |

Số 5 đáng cache nếu **trang nào** cũng hiện con số đó. Nếu chỉ hiện ở trang thông báo thì không cần.

</details>

### 15.2. Vừa: Số bình luận

Mỗi bài viết hiện số bình luận. Đếm bằng `COUNT(*)` mỗi lần xem thì chậm. Viết các lệnh Redis cho ba việc: (a) khách xem bài 9 lần đầu, database trả về 57, (b) khách khác xem bài 9, (c) có người thêm một bình luận. Khi thêm bình luận, nên `INCR` hay `DEL`?

<details>
<summary><b>Gợi ý</b></summary>

Nếu khóa đã hết hạn mà vẫn `INCR` thì Redis tạo ra một khóa mới, bắt đầu từ mấy?

</details>

<details>
<summary><b>Lời giải</b></summary>

```text
> GET comments:9
(nil)
> SET comments:9 57 EX 300
OK
> GET comments:9
"57"
> DEL comments:9
(integer) 1
> INCR comments:9
(integer) 1
```

- (a) Trượt, hỏi database ra 57, cất kèm hạn. (b) Trúng. (c) `INSERT` bình luận, rồi `DEL`.
- Dòng cuối cho thấy cái bẫy của `INCR`: khóa đã mất thì nó tạo khóa mới bằng **1**, không phải 58, và khóa đó **không có hạn**. Bài viết hiện "1 bình luận" mãi mãi.
- `DEL` luôn an toàn. Muốn dùng `INCR` thì phải kiểm tra khóa còn tồn tại trong cùng một đoạn Lua.

</details>

### 15.3. Khó: Trang nhất của báo điện tử

Trang nhất có 20.000 lượt xem mỗi giây, cần 4 câu truy vấn, tổng cộng 800 ms. Tin nóng phải lên trang trong vòng 30 giây. Người dùng **không bao giờ** được chờ 800 ms. Hãy thiết kế, và nói rõ chuyện gì xảy ra khi công việc chạy nền bị chết.

<details>
<summary><b>Gợi ý</b></summary>

Nếu để người dùng đi lấy bản mới thì luôn có ai đó phải chờ. Ai khác có thể đi lấy thay?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Dùng refresh-ahead.** Một công việc hẹn giờ chạy mỗi 15 giây, tính cả trang rồi cất. Người dùng chỉ đọc, không bao giờ đụng tới MySQL:

```text
> SET front:page "{\"tin\":[1,2,3]}" EX 3600
OK
> SET front:built_at 1798300800 EX 3600
OK
> MGET front:page front:built_at
1) "{\"tin\":[1,2,3]}"
2) "1798300800"
```

- **TTL dài (1 giờ) dù tính lại mỗi 15 giây.** Công việc nền chết thì khách vẫn thấy tin cũ, thay vì cùng lao xuống MySQL.
- **`front:built_at`** ghi lúc tính xong. Hệ thống theo dõi thấy quá 2 phút chưa đổi thì báo động cho người trực.
- **Nhiều máy chủ** thì chỉ một máy được chạy công việc đó, dùng khóa `SET ... NX EX` như [bài Redis, mục 5.2](../database/nosql/02-redis.md#52-khóa-phân-tán).
- **20.000 lượt mỗi giây vào một khóa** là khóa nóng. Đặt thêm Nginx giữ trang 2 giây như mục 3.3: Redis gần như không còn việc gì để làm.
- **Tin nóng** lên sau tối đa 15 + 2 = 17 giây, trong mức 30 giây.

</details>

---

## 16. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Cache là gì?</summary>

Là chỗ cất sẵn câu trả lời của một việc tốn thời gian, để lần sau dùng lại mà không phải làm lại từ đầu.

</details>

<details>
<summary><b>Câu 2:</b> Cache giúp hai việc gì?</summary>

Trả lời nhanh hơn, và giảm số câu hỏi mà database phải gánh.

</details>

<details>
<summary><b>Câu 3:</b> Hit và miss là gì?</summary>

Hit là tìm thấy trong cache. Miss là không có, phải đi hỏi nơi giữ dữ liệu gốc.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao tăng tỷ lệ trúng từ 90% lên 99% lại đáng giá?</summary>

Tỷ lệ trượt giảm từ 10% xuống 1%, nên số câu hỏi xuống database giảm mười lần.

</details>

<details>
<summary><b>Câu 5:</b> Dữ liệu nào nên cache?</summary>

Đọc nhiều, sửa ít, và cũ một chút cũng không ai bị thiệt.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao nên sửa câu truy vấn trước khi thêm cache?</summary>

Cache chỉ giấu câu chậm. Khi cache trống, câu chậm đó hiện ra đúng lúc đông khách nhất.

</details>

### Nơi đặt cache

<details>
<summary><b>Câu 7:</b> Kể ít nhất bốn nơi có thể đặt cache.</summary>

Trình duyệt, CDN, reverse proxy như Nginx, bộ nhớ của ứng dụng, Redis, và buffer pool bên trong database.

</details>

<details>
<summary><b>Câu 8:</b> <code>max-age</code> và <code>ETag</code> khác nhau thế nào?</summary>

`max-age` cho trình duyệt dùng lại mà không hỏi ai. `ETag` dùng để hỏi máy chủ xem bản đang giữ còn đúng không.

</details>

<details>
<summary><b>Câu 9:</b> Mã <code>304 Not Modified</code> nghĩa là gì?</summary>

Nội dung chưa đổi, trình duyệt cứ dùng bản đang giữ, máy chủ không gửi lại nội dung.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao tên file CSS thường có thêm một đoạn mã như <code>style.8f3a.css</code>?</summary>

Để cất được rất lâu. Khi sửa file thì tên đổi, trình duyệt tự tải bản mới.

</details>

<details>
<summary><b>Câu 11:</b> Cache trong bộ nhớ ứng dụng có nhược điểm gì khi chạy nhiều máy chủ?</summary>

Mỗi máy giữ một bản riêng nên dễ lệch nhau, khách tải lại trang có thể thấy hai giá khác nhau.

</details>

### Đọc và ghi

<details>
<summary><b>Câu 12:</b> Cache-aside đọc dữ liệu thế nào?</summary>

Hỏi cache trước. Không có thì hỏi database, cất kết quả vào cache kèm hạn dùng, rồi trả về.

</details>

<details>
<summary><b>Câu 13:</b> Khi sửa dữ liệu thì làm theo thứ tự nào?</summary>

Sửa database, `COMMIT`, rồi mới xóa khóa trong cache.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao xóa khóa mà không ghi giá trị mới vào?</summary>

Hai người cùng sửa thì hai lệnh ghi có thể tới cache sai thứ tự, để lại giá trị cũ. Xóa thì thứ tự nào cũng như nhau.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao không được xóa cache trước khi sửa database?</summary>

Khách có thể chen vào giữa, đọc giá trị cũ rồi cất lại, và cache tiếp tục sai sau khi sửa xong.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao khóa nào cũng nên có TTL?</summary>

Đó là lưới an toàn: lỡ quên xóa ở đâu đó thì dữ liệu cũng tự đúng lại sau một thời gian.

</details>

<details>
<summary><b>Câu 17:</b> Write-behind nhanh hơn ở chỗ nào, và nguy hiểm ở chỗ nào?</summary>

Báo xong ngay sau khi ghi vào cache, gom nhiều lần sửa thành một lần ghi database. Cache chết trước khi kịp ghi thì mất dữ liệu.

</details>

<details>
<summary><b>Câu 18:</b> Refresh-ahead là gì?</summary>

Làm mới cache trước khi nó hết hạn, thường bằng một công việc chạy nền, nên người dùng không bao giờ phải chờ.

</details>

<details>
<summary><b>Câu 19:</b> Một sản phẩm nằm trong rất nhiều khóa danh sách thì xóa thế nào cho đủ?</summary>

Đưa số phiên bản của nhóm vào tên khóa. Tăng số đó lên là mọi khóa cũ không còn ai hỏi tới.

</details>

### Tai nạn

<details>
<summary><b>Câu 20:</b> Cache penetration là gì, phòng thế nào?</summary>

Liên tục hỏi thứ không tồn tại nên lần nào cũng trượt. Phòng bằng cách nhớ cả câu "không có", kiểm tra đầu vào, hoặc dùng Bloom filter.

</details>

<details>
<summary><b>Câu 21:</b> Cache stampede là gì?</summary>

Một khóa được đọc nhiều vừa hết hạn, rất nhiều người cùng xuống database hỏi một câu giống nhau.

</details>

<details>
<summary><b>Câu 22:</b> Kể hai cách phòng stampede.</summary>

Dùng khóa để chỉ một người đi hỏi, hoặc trả bản cũ cho mọi người trong lúc một người đi lấy bản mới.

</details>

<details>
<summary><b>Câu 23:</b> Cache avalanche là gì, phòng thế nào?</summary>

Rất nhiều khóa hết hạn cùng lúc, hoặc cả Redis chết. Phòng bằng TTL cộng ngẫu nhiên và máy dự phòng.

</details>

<details>
<summary><b>Câu 24:</b> Khóa nóng là gì, vì sao thêm máy Redis không giúp được?</summary>

Là một khóa được đọc quá nhiều. Khóa chỉ nằm trên một máy, nên thêm máy thì mọi người vẫn hỏi đúng máy đó.

</details>

### Vận hành và thiết kế

<details>
<summary><b>Câu 25:</b> LRU bỏ khóa nào khi cache đầy?</summary>

Khóa lâu nhất chưa được dùng tới.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không cần cất toàn bộ dữ liệu vào cache?</summary>

Lượt xem dồn vào một phần nhỏ dữ liệu. Cất phần đó đã đủ cho tỷ lệ trúng cao.

</details>

<details>
<summary><b>Câu 27:</b> Redis chết thì ứng dụng nên làm gì?</summary>

Coi như trượt và đi hỏi database, với hạn chờ rất ngắn, đồng thời giới hạn số lượt để database không gục theo.

</details>

<details>
<summary><b>Câu 28:</b> Làm sao biết cache có đang giúp ích không?</summary>

Xem tỷ lệ trúng từ `keyspace_hits` và `keyspace_misses`, và xem số câu hỏi vào database có giảm không.

</details>

<details>
<summary><b>Câu 29:</b> Trang sản phẩm hiện giá cũ thì lúc thanh toán xử lý sao?</summary>

Đọc lại giá trong database. Khác với giá khách đang thấy thì báo cho khách biết trước khi trả tiền.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao nên cất giá và mô tả sản phẩm ở hai khóa khác nhau?</summary>

Hai thứ thay đổi với tốc độ khác nhau, nên cần TTL và lúc xóa khác nhau.

</details>

---

| [« Bài 1: Race condition](./01-race-condition.md) | [Về đầu trang](#bài-2-không-hỏi-lại-điều-vừa-hỏi-caching) | [Bài 3: Rate limiting »](./03-rate-limiting.md) |
| :--- | :---: | ---: |
