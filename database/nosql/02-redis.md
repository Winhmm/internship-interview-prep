# Bài 2: Redis, trí nhớ ngắn hạn của hệ thống (Redis)

> **Database · NoSQL · Bài 2/3**
>
> MySQL trả lời trong vài mili giây. Redis trả lời trong vài phần mười mili giây, và một nhân CPU phục vụ cả trăm nghìn yêu cầu mỗi giây. Bí quyết không có gì bí ẩn: nó để **mọi thứ trong RAM**. Bài này dạy Redis từ dòng lệnh, và dạy cả những cách dùng sai làm sập cả hệ thống.

**Sau bài này bạn sẽ nắm được:**

- [x] Dùng năm kiểu dữ liệu, chọn đúng kiểu cho từng bài toán
- [x] Đặt hạn sử dụng, hiểu cache-aside và cách xóa cache
- [x] Phòng ba tai nạn nổi tiếng của cache
- [x] Viết bộ giới hạn lượt gọi và khóa phân tán cho đúng
- [x] Biết Redis có thể mất gì khi tắt, và khi đầy bộ nhớ

**Bản đồ bài học:**

```mermaid
mindmap
  root((Redis))
    Kiểu dữ liệu
      String
      Hash
      List
      Set
      Sorted Set
    Cache
      TTL
      Cache aside
      Ba tai nạn
    Bài toán
      Đếm và giới hạn
      Khóa
      Xếp hạng
    Vận hành
      RDB và AOF
      Đầy bộ nhớ
      Cấm KEYS
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở `redis-cli`, gõ theo từng dòng. Redis là database dễ thử nhất: không cần tạo bảng.
> 2. Với mỗi kiểu dữ liệu, nghĩ ra một tính năng trong ứng dụng bạn đang dùng.
> 3. Khi dạy, cho lớp đoán kết quả trước khi Enter, nhất là các lệnh có hạn sử dụng.

> [!NOTE]
> **Kiến thức cần có trước:** [SQL và NoSQL](./01-sql-vs-nosql.md).
>
> Mọi lệnh trong bài đã chạy thật trên **Redis 7.0.15**. Dùng Redis từ Java thì xem [bài Redis của Spring](../../spring-boot/data/11-redis.md), bài này nói về chính Redis.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Lệnh đầu tiên](#1-lệnh-đầu-tiên)
2. [Năm kiểu dữ liệu](#2-năm-kiểu-dữ-liệu)
3. [Cache cho đúng](#3-cache-cho-đúng)
4. [Ba tai nạn nổi tiếng](#4-ba-tai-nạn-nổi-tiếng)
5. [Khi một lệnh là không đủ](#5-khi-một-lệnh-là-không-đủ)
6. [Vận hành](#6-vận-hành)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bác Sáu bán tạp hóa, trong nhà có kho, ngoài quầy có mặt bàn.

Mặt bàn nhỏ, chỉ để được vài chục món **hay bán nhất**: mì gói, trứng, nước mắm. Khách hỏi là với tay lấy, hai giây. Món lạ thì vào kho, ba phút.

Mặt bàn đầy thì sao? Cất bớt món **lâu rồi không ai hỏi**. Bánh mì thì dán giấy "bán tới tối", quá giờ là bỏ.

Rồi vài chuyện xảy ra. Bảng giá trong kho đổi mà quên đổi trên bàn, bác bán giá cũ cả buổi. Có đứa nhỏ nghịch, cứ hỏi món **không tồn tại**, lần nào bác cũng phải vào kho tìm. Và một sáng, trứng trên bàn vừa hết, hai mươi người cùng hỏi trứng, bác chạy vào kho... hai mươi lần.

Tối cúp điện, dọn bàn sạch trơn. Không sao cả, vì **mọi thứ trong kho vẫn còn**.

![Mặt bàn ngoài quầy và nhà kho](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-nosql/02-story.png)

Đối chiếu sang Redis:

- Mặt bàn là **RAM**, kho là **MySQL**.
- Cất món lâu không ai hỏi là **đuổi dữ liệu** (eviction). Giấy "bán tới tối" là **TTL**.
- Bán giá cũ là **cache lệch với database**.
- Hỏi món không có là **cache penetration**. Hai mươi người cùng hỏi trứng là **cache stampede**.
- Cúp điện: đừng bao giờ để món **chỉ có** trên bàn.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Key và value** | Tên và giá trị, như một `Map` khổng lồ | Tên món và món hàng |
| **TTL** | Thời gian sống còn lại của một khóa | "Bán tới tối" |
| **Cache hit / miss** | Có sẵn trong cache / không có | Có trên bàn / phải vào kho |
| **Eviction** | Tự bỏ bớt khi đầy | Cất món lâu không ai hỏi |
| **Atomic (nguyên tử)** | Chạy trọn vẹn, không ai chen giữa | Bác chỉ phục vụ một người một lúc |
| **Persistence** | Ghi xuống đĩa để không mất khi tắt | Chép danh sách trên bàn ra giấy |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Dùng được năm kiểu, làm cache đúng cách |
| **Lần hai** | 4, 5 | Phòng tai nạn, đếm, giới hạn, khóa |
| **Khi ôn phỏng vấn** | 6, 7 | Vận hành, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Lệnh đầu tiên

```bash
docker run -d --name redis -p 6379:6379 redis:7
docker exec -it redis redis-cli
```

```text
> SET user:42:name "An"
OK
> GET user:42:name
"An"
> GET user:99:name
(nil)
> SET otp:0901 "731905" EX 120
OK
> TTL otp:0901
(integer) 120
> TTL user:42:name
(integer) -1
> EXISTS user:42:name otp:0901
(integer) 2
> DEL user:42:name
(integer) 1
```

- Tên khóa dùng dấu `:` để chia nhóm: `loai:ma:truong`. Redis không hiểu dấu đó, nhưng người đọc hiểu.
- `(nil)` là không có.
- `EX 120`: tự xóa sau 120 giây. `TTL` trả về số giây còn lại, `-1` là không có hạn, `-2` là không tồn tại.

---

## 2. Năm kiểu dữ liệu

### 2.1. String: chữ, số, cả một cục JSON

```text
> SET views:post:7 0
OK
> INCR views:post:7
(integer) 1
> INCR views:post:7
(integer) 2
> INCRBY views:post:7 10
(integer) 12
```

`INCR` là **nguyên tử**: nghìn người cùng bấm cũng không sót lượt nào. Lý do: Redis chạy lệnh bằng **một luồng duy nhất**, từng lệnh một. Không có hai lệnh chạy cùng lúc nên không có [race condition](../../system-design/01-race-condition.md) trong một lệnh.

### 2.2. Hash: một đối tượng có nhiều trường

```text
> HSET cart:42 pen 2 book 1
(integer) 2
> HINCRBY cart:42 pen 3
(integer) 5
> HGETALL cart:42
1) "pen"
2) "5"
3) "book"
4) "1"
> HDEL cart:42 book
(integer) 1
```

Sửa một trường không phải đọc cả cục rồi ghi lại.

### 2.3. List: hàng đợi, "gần đây nhất"

```text
> LPUSH recent:42 p1 p2 p3 p4
(integer) 4
> LTRIM recent:42 0 2
OK
> LRANGE recent:42 0 -1
1) "p4"
2) "p3"
3) "p2"
```

Thêm vào đầu rồi cắt còn 3: luôn có đúng ba món vừa xem.

### 2.4. Set: không trùng, phép toán tập hợp

```text
> SADD likes:7 an binh chi
(integer) 3
> SADD likes:7 an
(integer) 0
> SCARD likes:7
(integer) 3
> SADD likes:8 chi dung an
(integer) 3
> SINTER likes:7 likes:8
1) "chi"
2) "an"
```

Lần thứ hai `an` bấm thích trả về `0`: đã có rồi. `SINTER` là "ai thích cả hai bài".

### 2.5. Sorted Set: tự xếp hạng

```text
> ZADD board 120 an 95 binh 200 chi
(integer) 3
> ZINCRBY board 100 binh
"195"
> ZREVRANGE board 0 1 WITHSCORES
1) "chi"
2) "200"
3) "binh"
4) "195"
> ZREVRANK board an
(integer) 2
```

Thứ hạng luôn đúng, tính ngay kể cả khi có một triệu người. `ZREVRANK` đếm từ 0, nên `2` là hạng ba.

![Năm kiểu dữ liệu và bài toán của từng kiểu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-nosql/02-types.png)

| Cần làm | Kiểu |
| :--- | :--- |
| Cache kết quả, OTP, đếm lượt | String |
| Giỏ hàng, hồ sơ, đếm theo nhóm | Hash |
| 10 mục gần nhất, hàng đợi đơn giản | List |
| Ai đã làm gì, chống trùng, bạn chung | Set |
| Xếp hạng, hẹn giờ, "20 mục mới nhất theo điểm" | Sorted Set |
| Đếm gần đúng hàng triệu người khác nhau bằng 12 KB | HyperLogLog (`PFADD`, `PFCOUNT`) |
| Hàng đợi tin nhắn có xác nhận | Stream (`XADD`, `XREADGROUP`) |

---

## 3. Cache cho đúng

### 3.1. Cache-aside: mẫu dùng nhiều nhất

```text
Đọc:  hỏi Redis -> có thì trả về luôn
                -> không có: hỏi MySQL, cất vào Redis kèm hạn, trả về
Ghi:  sửa MySQL trước -> rồi XÓA khóa trong Redis
```

Vì sao **xóa** mà không **ghi đè** giá trị mới? Hai người cùng sửa: A sửa trước, B sửa sau. Nhưng lệnh ghi cache của A tới Redis **sau** lệnh của B. Cache giữ giá trị của A, database giữ của B, lệch nhau tới khi hết hạn. Xóa thì không sao: lần đọc sau sẽ lấy bản mới nhất.

Vẫn còn một khe hở rất hẹp, nên **luôn đặt TTL**: lệch cỡ nào thì vài phút sau cũng tự khỏi.

### 3.2. Cái gì nên cache?

Đọc nhiều, sửa ít, và **cũ vài phút không chết ai**: danh mục, trang chủ, hồ sơ công khai. Đừng cache số dư, số vé còn lại lúc quyết định bán.

> **Muốn hiểu kỹ về cache:** đặt ở đâu, vì sao trả lời sai, đo tai nạn bằng số thật, và thiết kế cache cho một trang sản phẩm, xem [bài Caching](../../system-design/02-caching.md) ở phần System Design.

---

## 4. Ba tai nạn nổi tiếng

| Tên | Chuyện gì xảy ra | Cách phòng |
| :--- | :--- | :--- |
| **Penetration** (xuyên thủng) | Hỏi thứ **không tồn tại**, cache không bao giờ có, lần nào cũng xuống database | Cache cả kết quả "không có" với hạn ngắn. Hoặc Bloom filter |
| **Stampede** (giẫm đạp) | Một khóa **rất nóng** hết hạn, nghìn người cùng xuống database hỏi một câu | Chỉ một người được đi hỏi, người khác chờ hoặc dùng bản cũ |
| **Avalanche** (tuyết lở) | **Rất nhiều khóa** hết hạn cùng lúc, hoặc Redis chết | Cộng thêm vài phút **ngẫu nhiên** vào hạn. Chuẩn bị cho lúc không có Redis |

"Chỉ một người được đi hỏi" làm bằng một khóa ngắn hạn:

```text
> SET lock:home "may-1" NX EX 5
OK
> SET lock:home "may-2" NX EX 5
(nil)
```

`NX`: chỉ đặt khi **chưa có**. Máy 1 được `OK`, đi hỏi database. Máy 2 nhận `(nil)`, chờ 50 ms rồi đọc cache lại.

![Ba tai nạn: xuyên thủng, giẫm đạp, tuyết lở](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-nosql/02-accidents.png)

---

## 5. Khi một lệnh là không đủ

### 5.1. Giới hạn 5 lần mỗi phút

Đếm bằng `INCR`, đặt hạn 60 giây cho khóa. Hai lệnh này phải đi **liền nhau**: nếu ứng dụng chết ngay sau `INCR`, khóa không có hạn, và người đó bị chặn **mãi mãi**.

Đoạn Lua chạy trọn vẹn trong Redis, không ai chen vào được:

```bash
cat > limit.lua <<'LUA'
local n = redis.call('INCR', KEYS[1])
if n == 1 then redis.call('EXPIRE', KEYS[1], ARGV[2]) end
return n <= tonumber(ARGV[1]) and 1 or 0
LUA
for i in 1 2 3 4 5 6 7; do redis-cli --eval limit.lua rate:login:an , 5 60; done | xargs
```

**Gọi 7 lần liên tiếp (1 là cho qua, 0 là chặn):**

```text
1 1 1 1 1 0 0
```

Đây là cách đơn giản nhất trong năm cách. Bốn cách còn lại, và lúc nào dùng cách nào, có ở [bài Rate limiting](../../system-design/03-rate-limiting.md).

### 5.2. Khóa phân tán

Hai máy chủ cùng chạy việc gửi email lúc 8 giờ. Chỉ một máy được làm:

```text
> SET job:email "token-a1" NX PX 30000
OK
```

Làm xong thì mở khóa. Cái bẫy: việc chạy **lâu hơn 30 giây**, khóa tự hết hạn, máy khác lấy được khóa. Rồi máy đầu xong việc, `DEL` một phát, **xóa nhầm khóa của máy khác**. Vì vậy phải kiểm tra "có phải khóa của mình không" rồi mới xóa, trong cùng một đoạn Lua:

```bash
cat > unlock.lua <<'LUA'
if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) end
return 0
LUA
redis-cli --eval unlock.lua job:email , token-b2
redis-cli --eval unlock.lua job:email , token-a1
```

**Máy khác thử xóa, rồi chủ khóa xóa:**

```text
0
1
```

> [!WARNING]
> Khóa Redis hợp để **tránh làm việc thừa**. Đừng dùng nó làm lớp bảo vệ duy nhất cho tiền: khóa có thể hết hạn giữa chừng, Redis có thể chuyển máy và mất khóa. Lớp cuối cùng phải nằm ở database: `UNIQUE`, khóa dòng, cột phiên bản.

### 5.3. Gửi nhiều lệnh một lượt (pipeline)

10.000 lệnh `SET`, từng lệnh một so với gửi chung:

**Thời gian:**

```text
Từng lệnh một:     658 ms
Pipeline:           51 ms
```

Đây là cùng một máy. Qua mạng 0,5 ms một vòng thì từng lệnh một mất hơn **5 giây**. Redis nhanh, nhưng **đường đi** mới là thứ tốn thời gian.

---

## 6. Vận hành

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Tắt máy có mất dữ liệu không?

| Cách ghi đĩa | Hoạt động | Mất tối đa | Khởi động lại |
| :--- | :--- | :--- | :--- |
| Không ghi | Chỉ RAM | Tất cả | Tức thì, trống trơn |
| **RDB** | Chụp ảnh toàn bộ, mỗi vài phút | Vài phút | Nhanh |
| **AOF** (`everysec`) | Ghi nối từng lệnh | Khoảng 1 giây | Chậm hơn |
| Cả hai | Khuyên dùng khi dữ liệu quan trọng | Khoảng 1 giây | Dùng AOF |

Thử: bật AOF, ghi, rồi **giết** Redis không báo trước:

**Diễn biến:**

```text
đã ghi order:1, giết tiến trình bằng kill -9
Could not connect to Redis at 127.0.0.1:6379: Connection refused
bật lại, GET order:1 -> da thanh toan
```

(Ở đây dùng `appendfsync always`, ghi đĩa sau **mỗi** lệnh, chậm nhưng không mất. Mặc định `everysec` có thể mất giây cuối cùng.)

### 6.2. Đầy bộ nhớ thì sao?

Mặc định Redis **từ chối ghi**. Đặt giới hạn 3 MB và thử, trước tiên là để mặc định, sau đó bật tự đuổi khóa ít dùng:

**Ghi 50.000 khóa vào Redis chỉ có 3 MB:**

```text
noeviction   ghi được  16600 khóa, đang giữ  16600   command not allowed when used memory > 'maxmemory'.
allkeys-lru  ghi được  50000 khóa, đang giữ  16394
```

Dùng làm cache thì đặt `maxmemory` và `allkeys-lru` (bỏ khóa lâu không dùng) hoặc `allkeys-lfu` (bỏ khóa ít dùng). Dùng làm nơi lưu chính thì giữ `noeviction`, thà báo lỗi còn hơn lặng lẽ mất.

### 6.3. Lệnh cấm trên máy thật

Redis chỉ có một luồng: **một lệnh chậm chặn tất cả**.

| Đừng | Vì sao | Thay bằng |
| :--- | :--- | :--- |
| `KEYS user:*` | Duyệt mọi khóa, triệu khóa là đứng cả giây | `SCAN 0 MATCH user:* COUNT 100` |
| `HGETALL`, `SMEMBERS` trên khóa khổng lồ | Trả về hàng trăm nghìn phần tử một lượt | `HSCAN`, `SSCAN`, hoặc chia nhỏ khóa |
| `DEL` một khóa có triệu phần tử | Giải phóng bộ nhớ mất lâu | `UNLINK`, làm ở luồng nền |
| `FLUSHALL` | Xóa sạch, không hỏi lại | Đổi tên hoặc cấm lệnh này bằng ACL |

Tìm lệnh chậm: `SLOWLOG GET 10`. Tìm khóa to: `redis-cli --bigkeys`.

### 6.4. Không để Redis hở ra Internet

Redis mở cổng, không mật khẩu là một trong những cách bị chiếm máy phổ biến nhất. Chỉ nghe trong mạng nội bộ, đặt `requirepass`, chặn cổng 6379.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Một luồng thì sao nhanh được?

Vì mọi thứ trong RAM, mỗi lệnh chỉ mất vài micro giây. Thứ chậm là mạng, và Redis dùng một luồng lắng nghe hàng nghìn kết nối cùng lúc (I/O multiplexing). Từ bản 6 có thêm luồng phụ đọc ghi mạng, nhưng **chạy lệnh** vẫn chỉ một luồng.

### 7.2. `MULTI` / `EXEC` có giống transaction SQL không?

Chỉ giống một nửa. Các lệnh chạy liền nhau, không ai chen vào. Nhưng một lệnh lỗi thì các lệnh khác **vẫn chạy**, không có `ROLLBACK`:

**Trong một `MULTI`, lệnh giữa bị lỗi:**

```text
> MULTI
OK
> SET a 1
QUEUED
> INCR name
QUEUED
> SET b 2
QUEUED
> EXEC
1) OK
2) (error) ERR value is not an integer or out of range
3) OK
> MGET a b
1) "1"
2) "2"
```

### 7.3. Pub/Sub khác Stream thế nào?

Pub/Sub: ai đang nghe thì nhận, không ai nghe thì tin **mất luôn**. Stream: tin được giữ lại, có nhóm người nhận, có xác nhận đã xử lý. Cần nặng hơn nữa thì [Kafka](../../spring-boot/advanced/02-kafka.md).

### 7.4. Sentinel và Cluster khác nhau thế nào?

**Sentinel**: một máy chính, vài máy sao, tự chuyển khi máy chính chết. Dữ liệu vẫn phải vừa một máy. **Cluster**: chia 16.384 phần ra nhiều máy, cho dữ liệu lớn hơn. Trong Cluster, lệnh đụng nhiều khóa chỉ chạy khi các khóa ở cùng phần: dùng `{user:42}:cart`, `{user:42}:recent` để ép chúng ở chung.

### 7.5. Valkey là gì?

Bản tách ra từ Redis 7.2 vào năm 2024, sau khi Redis đổi giấy phép. Lệnh trong bài này dùng được trên cả hai.

---

## 8. Đoán kết quả

### 8.1. Khóa còn hạn không?

`SET a 1 EX 100`, rồi `SET a 2`. `TTL a` là bao nhiêu?

<details>
<summary><b>Xem đáp án</b></summary>

```text
> SET a 1 EX 100
OK
> SET a 2
OK
> TTL a
(integer) -1
```

`-1`: **mất hạn**. `SET` ghi đè cả giá trị lẫn hạn. Muốn giữ thì `SET a 2 KEEPTTL`. Còn `INCR` thì không làm mất hạn.

</details>

### 8.2. Đọc rồi ghi

Hai máy cùng làm: `GET stock` được 1, thấy còn hàng, `SET stock 0`, bán. Redis chỉ có một luồng, vậy có an toàn không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** Mỗi lệnh thì nguyên tử, nhưng **khoảng giữa** `GET` và `SET` thì ai cũng chen vào được. Cả hai cùng thấy 1 và cùng bán. Dùng `DECR` rồi xem kết quả có âm không, hoặc Lua.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `WRONGTYPE Operation against a key...` | Dùng lệnh của kiểu này cho khóa kiểu khác | `TYPE khoa`, đặt tên khóa rõ hơn |
| `OOM command not allowed` | Đầy `maxmemory`, chính sách `noeviction` | Đổi chính sách, đặt TTL, thêm RAM |
| Người dùng thấy dữ liệu cũ cả ngày | Khóa không có hạn, quên xóa khi sửa | TTL cho mọi khóa cache |
| Redis khựng vài giây mỗi giờ | Có việc chạy `KEYS *` | `SCAN` |
| Database sập đúng 0 giờ | Mọi khóa cache hết hạn cùng lúc | Thêm vài phút ngẫu nhiên |
| Người dùng bị chặn vĩnh viễn | `INCR` xong chưa kịp `EXPIRE` | Gộp trong Lua |

---

## 10. Tóm tắt nhanh

- Redis nhanh vì ở trong RAM, mỗi lệnh nguyên tử vì chỉ có một luồng.
- Năm kiểu: String, Hash, List, Set, Sorted Set.
- Cache-aside: sửa database trước, rồi **xóa** cache. Luôn có TTL.
- Ba tai nạn: xuyên thủng, giẫm đạp, tuyết lở.
- Nhiều lệnh phải đi liền nhau thì dùng Lua.
- Cấm `KEYS`. Đặt `maxmemory`. Đừng để thứ quan trọng **chỉ có** ở Redis.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chọn kiểu

(a) 100 bài hát nghe nhiều nhất tuần. (b) Danh sách máy đang đăng nhập của một người. (c) Đếm số lần nhập sai mật khẩu. (d) Cài đặt của người dùng, sửa từng mục.

<details>
<summary><b>Xem đáp án</b></summary>

(a) Sorted Set, `ZINCRBY` mỗi lần nghe. (b) Set, hoặc Hash nếu cần kèm thông tin máy. (c) String với `INCR` và hạn. (d) Hash.

</details>

### 11.2. Vừa: Bảng xếp hạng tuần

Mỗi tuần một bảng, tự dọn sau hai tuần. Cho xem top 3, và "tôi hạng mấy". Viết các lệnh.

<details>
<summary><b>Lời giải</b></summary>

```text
> ZINCRBY board:2026-w52 30 an
"30"
> ZINCRBY board:2026-w52 50 binh
"50"
> ZINCRBY board:2026-w52 45 chi
"45"
> ZINCRBY board:2026-w52 25 an
"55"
> EXPIRE board:2026-w52 1209600
(integer) 1
> ZREVRANGE board:2026-w52 0 2 WITHSCORES
1) "an"
2) "55"
3) "binh"
4) "50"
5) "chi"
6) "45"
> ZREVRANK board:2026-w52 chi
(integer) 2
```

Tên khóa có số tuần nên sang tuần mới là bảng mới, không phải xóa gì. `ZREVRANK` trả về 2, hiện cho người dùng là hạng 3.

</details>

### 11.3. Khó: Giảm giá chớp nhoáng

100 chiếc áo, mở bán 12 giờ trưa, 50.000 người bấm trong 10 giây đầu. Mỗi người một chiếc. Dùng Redis chặn phía trước MySQL. Viết đoạn Lua, và nói rõ phần còn lại.

<details>
<summary><b>Gợi ý</b></summary>

Một đoạn Lua phải làm ba việc liền nhau: người này mua chưa, còn hàng không, ghi nhận.

</details>

<details>
<summary><b>Lời giải</b></summary>

```bash
cat > buy.lua <<'LUA'
-- KEYS: số còn lại, tập người đã mua. ARGV: mã người mua
if redis.call('SISMEMBER', KEYS[2], ARGV[1]) == 1 then return 'da mua roi' end
if redis.call('DECR', KEYS[1]) < 0 then
    redis.call('INCR', KEYS[1])
    return 'het hang'
end
redis.call('SADD', KEYS[2], ARGV[1])
return 'giu duoc'
LUA
redis-cli SET sale:stock 2 > /dev/null; redis-cli DEL sale:buyers > /dev/null
for u in an binh an chi; do echo "$u: $(redis-cli --eval buy.lua sale:stock sale:buyers , $u)"; done
```

**An, Bình, An lần nữa, Chi (kho có 2 chiếc):**

```text
an: giu duoc
binh: giu duoc
an: da mua roi
chi: het hang
```

**Phần còn lại:**

1. Người "giữ được" thì đẩy vào hàng đợi, một việc khác tạo đơn trong MySQL từ từ. 49.900 người còn lại được trả lời ngay mà không chạm tới database.
2. MySQL vẫn có `UNIQUE (sale_id, user_id)` và cột kho không âm. Redis là **người gác cổng**, MySQL là **sổ cái**.
3. Không trả tiền trong 10 phút: hủy đơn, `INCR` lại kho, `SREM` người đó.
4. Redis chết giữa chừng: dựng lại số còn lại từ MySQL trước khi mở bán tiếp.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Vì sao Redis nhanh?</summary>

Dữ liệu nằm trong RAM, cấu trúc đơn giản, một luồng nên không phải tranh khóa.

</details>

<details>
<summary><b>Câu 2:</b> <code>TTL</code> trả về <code>-1</code> và <code>-2</code> nghĩa là gì?</summary>

Không có hạn, và không tồn tại.

</details>

<details>
<summary><b>Câu 3:</b> Đặt khóa kèm hạn 60 giây bằng lệnh nào?</summary>

`SET k v EX 60`.

</details>

<details>
<summary><b>Câu 4:</b> <code>INCR</code> có bị mất lượt khi nhiều người gọi cùng lúc không?</summary>

Không, mỗi lệnh Redis chạy nguyên tử.

</details>

<details>
<summary><b>Câu 5:</b> Ghi đè bằng <code>SET</code> thì hạn cũ còn không?</summary>

Mất, trừ khi thêm `KEEPTTL`.

</details>

### Kiểu dữ liệu

<details>
<summary><b>Câu 6:</b> Kể năm kiểu dữ liệu chính?</summary>

String, Hash, List, Set, Sorted Set.

</details>

<details>
<summary><b>Câu 7:</b> Giỏ hàng nên dùng kiểu nào?</summary>

Hash, mỗi món là một trường.

</details>

<details>
<summary><b>Câu 8:</b> Bảng xếp hạng dùng kiểu nào?</summary>

Sorted Set.

</details>

<details>
<summary><b>Câu 9:</b> Giữ đúng 10 mục gần nhất bằng cách nào?</summary>

`LPUSH` rồi `LTRIM 0 9`.

</details>

<details>
<summary><b>Câu 10:</b> Tìm bạn chung của hai người bằng lệnh nào?</summary>

`SINTER` trên hai Set.

</details>

<details>
<summary><b>Câu 11:</b> HyperLogLog dùng để làm gì?</summary>

Đếm gần đúng số phần tử khác nhau với rất ít bộ nhớ.

</details>

### Cache

<details>
<summary><b>Câu 12:</b> Cache-aside đọc thế nào?</summary>

Hỏi cache trước, không có thì hỏi database rồi cất vào cache.

</details>

<details>
<summary><b>Câu 13:</b> Khi sửa dữ liệu nên làm gì với cache?</summary>

Sửa database trước, rồi xóa khóa trong cache.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao xóa mà không ghi đè?</summary>

Hai lần ghi có thể tới cache sai thứ tự, để lại giá trị cũ.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao khóa cache nào cũng nên có TTL?</summary>

Có lệch thì cũng tự hết sau một thời gian.

</details>

<details>
<summary><b>Câu 16:</b> Cache penetration là gì?</summary>

Liên tục hỏi thứ không tồn tại, lần nào cũng xuống database.

</details>

<details>
<summary><b>Câu 17:</b> Cache stampede là gì?</summary>

Một khóa nóng hết hạn, rất nhiều yêu cầu cùng xuống database.

</details>

<details>
<summary><b>Câu 18:</b> Cache avalanche là gì?</summary>

Rất nhiều khóa hết hạn cùng lúc, hoặc cả Redis chết.

</details>

<details>
<summary><b>Câu 19:</b> Chống avalanche đơn giản nhất bằng cách nào?</summary>

Cộng thêm một khoảng ngẫu nhiên vào hạn.

</details>

### Lua và khóa

<details>
<summary><b>Câu 20:</b> Vì sao <code>INCR</code> và <code>EXPIRE</code> nên nằm trong một đoạn Lua?</summary>

Chết giữa hai lệnh thì khóa không có hạn, người dùng bị chặn mãi.

</details>

<details>
<summary><b>Câu 21:</b> <code>SET k v NX PX 30000</code> làm gì?</summary>

Đặt khóa chỉ khi chưa có, tự hết hạn sau 30 giây.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao khi mở khóa phải so mã của mình?</summary>

Để không xóa nhầm khóa mà máy khác vừa lấy được.

</details>

<details>
<summary><b>Câu 23:</b> Có nên bảo vệ tiền chỉ bằng khóa Redis không?</summary>

Không, lớp cuối cùng phải ở database.

</details>

<details>
<summary><b>Câu 24:</b> <code>MULTI</code>/<code>EXEC</code> có <code>ROLLBACK</code> không?</summary>

Không, lệnh lỗi thì các lệnh khác vẫn chạy.

</details>

<details>
<summary><b>Câu 25:</b> Pipeline giúp gì?</summary>

Gửi nhiều lệnh một lượt, bớt số vòng mạng.

</details>

### Vận hành

<details>
<summary><b>Câu 26:</b> RDB và AOF khác nhau thế nào?</summary>

RDB chụp ảnh định kỳ, AOF ghi nối từng lệnh.

</details>

<details>
<summary><b>Câu 27:</b> Đầy bộ nhớ với <code>noeviction</code> thì sao?</summary>

Lệnh ghi báo lỗi.

</details>

<details>
<summary><b>Câu 28:</b> Chính sách nào hợp cho cache?</summary>

`allkeys-lru` hoặc `allkeys-lfu`.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao cấm <code>KEYS</code> trên máy thật?</summary>

Nó duyệt mọi khóa và chặn mọi lệnh khác. Dùng `SCAN`.

</details>

<details>
<summary><b>Câu 30:</b> Sentinel và Cluster khác nhau thế nào?</summary>

Sentinel tự chuyển máy khi hỏng, Cluster chia dữ liệu ra nhiều máy.

</details>

---

| [« Bài 1: SQL và NoSQL](./01-sql-vs-nosql.md) | [Về đầu trang](#bài-2-redis-trí-nhớ-ngắn-hạn-của-hệ-thống-redis) | [Bài 3: MongoDB »](./03-mongodb.md) |
| :--- | :---: | ---: |
