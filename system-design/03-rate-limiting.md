# Bài 3: Mỗi người một lượt vừa phải (Rate Limiting)

> **System Design · Bài 3**
>
> Một người viết vòng lặp gọi API của bạn 5.000 lần mỗi giây. Máy chủ quá tải, và mọi khách khác không vào được, dù họ chẳng làm gì sai. **Rate limiting** là đặt giới hạn số lượt gọi cho mỗi người, quá thì lịch sự mời quay lại sau. Bài này dạy năm cách đếm, từ dễ tới khó, và cách đặt chúng vào một hệ thống có nhiều máy chủ.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích rate limiting bảo vệ hệ thống khỏi những gì
- [x] Trả lời đúng cách khi từ chối: mã `429` và `Retry-After`
- [x] Viết được bốn thuật toán bằng Lua trên Redis, cấu hình được thuật toán thứ năm bằng Nginx
- [x] Nhận ra lỗi đếm sai khi có nhiều người gọi cùng lúc, hoặc nhiều máy chủ
- [x] Chọn khóa đếm, chọn thuật toán, và quyết định làm gì khi Redis chết
- [x] Thiết kế bộ giới hạn cho một API thật, trình bày được khi phỏng vấn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Rate limiting))
    Vì sao
      Quá tải
      Dò mật khẩu
      Tốn tiền
      Công bằng
    Đếm theo ai
      Người dùng
      Địa chỉ IP
      API key
    Năm cách
      Fixed window
      Sliding window log
      Sliding window counter
      Token bucket
      Leaky bucket
    Triển khai
      Nhiều máy chủ
      Redis chết
      429 và Retry-After
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chép từng file `.lua` ra máy và gọi bằng `redis-cli`. Mọi đoạn đều nhận **giờ giả** làm tham số, nên bạn "tua" thời gian được, không phải ngồi chờ hết một phút.
> 2. Khi dạy token bucket, dùng kẹo thật: một cái hộp chứa được 5 viên, cứ 12 giây thầy bỏ thêm một viên, ai muốn hỏi thì lấy một viên.
> 3. Với mỗi cách đếm, tập hỏi một câu: "**kẻ phá phải canh lúc nào để gọi được nhiều nhất?**"

> [!NOTE]
> **Kiến thức cần có trước:** `INCR`, `EXPIRE`, sorted set trong [bài Redis](../database/nosql/02-redis.md), mã trạng thái HTTP ([bài HTTP và JSON](../spring-boot/basics/02-http-and-json.md)). Nên đọc [bài 2: Caching](./02-caching.md) trước.
>
> **Môi trường:** mọi kết quả trong bài đều chạy thật trên Redis 7.0, Nginx 1.24, MySQL 8.0. Bản viết bằng Java có ở [bài Redis của Spring, mục 4.2](../spring-boot/data/11-redis.md#42-giới-hạn-số-lần-gọi).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị](#1-chuẩn-bị)
2. [Rate limiting là gì?](#2-rate-limiting-là-gì)
3. [Đếm theo ai?](#3-đếm-theo-ai)
4. [Cách 1: Fixed window (cửa sổ cố định)](#4-cách-1-fixed-window-cửa-sổ-cố-định)
5. [Cách 2: Sliding window log (nhật ký trượt)](#5-cách-2-sliding-window-log-nhật-ký-trượt)
6. [Cách 3: Sliding window counter (đếm trượt gần đúng)](#6-cách-3-sliding-window-counter-đếm-trượt-gần-đúng)
7. [Cách 4: Token bucket (xô thẻ)](#7-cách-4-token-bucket-xô-thẻ)
8. [Cách 5: Leaky bucket (xô rò)](#8-cách-5-leaky-bucket-xô-rò)
9. [Đo và chọn](#9-đo-và-chọn)
10. [Khi có nhiều máy chủ](#10-khi-có-nhiều-máy-chủ)
11. [Đặt bộ giới hạn ở đâu?](#11-đặt-bộ-giới-hạn-ở-đâu)
12. [Phía người gọi: thử lại cho đúng](#12-phía-người-gọi-thử-lại-cho-đúng)
13. [Ví dụ tổng hợp: thiết kế bộ giới hạn cho một API](#13-ví-dụ-tổng-hợp-thiết-kế-bộ-giới-hạn-cho-một-api)
14. [Đoán kết quả](#14-đoán-kết-quả)
15. [Lỗi thường gặp](#15-lỗi-thường-gặp)
16. [Tóm tắt nhanh](#16-tóm-tắt-nhanh)
17. [Bài tập thực hành](#17-bài-tập-thực-hành)
18. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Chú Hai bán phở, bếp nấu được 60 tô mỗi giờ. Khách gọi điện đặt trước.

Một hôm, có người gọi đặt 500 tô. Rồi gọi lại đặt thêm. Điện thoại bận suốt, bếp nấu không kịp, còn khách quen gọi mãi không được thì bỏ sang quán khác. Tới trưa, chú Hai mệt lả mà vẫn mất khách.

Hôm sau chú dán một tờ giấy cạnh điện thoại: **mỗi số điện thoại tối đa 5 tô mỗi giờ**. Ai đặt quá thì chú nói: "Anh đặt đủ 5 tô rồi, **20 phút nữa** gọi lại giúp em nhé."

![Một người gọi đặt 500 tô làm quán tắc nghẽn, hôm sau chú Hai giới hạn mỗi số 5 tô một giờ nên ai cũng mua được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/03-story.png)

Để ý ba điều trong câu trả lời của chú Hai, vì đó là ba phần của bài học:

1. Đếm theo **số điện thoại** (đếm theo ai).
2. **5 tô mỗi giờ** (đếm thế nào).
3. **20 phút nữa gọi lại** (từ chối thế nào cho người ta biết đường mà quay lại).

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Rate limiting** | Giới hạn số lượt gọi trong một khoảng thời gian | "Mỗi số 5 tô một giờ" |
| **Cửa sổ (window)** | Khoảng thời gian dùng để đếm | Một giờ |
| **Khóa đếm** | Đếm riêng cho ai | Số điện thoại |
| **Burst** | Nhiều lượt gọi dồn vào một lúc rất ngắn | Đặt 5 tô trong một cuộc gọi |
| **429** | Mã HTTP nghĩa là "bạn gọi quá nhiều" | "Anh đặt đủ rồi" |
| **`Retry-After`** | Header báo bao nhiêu giây nữa hãy gọi lại | "20 phút nữa gọi lại" |
| **Backoff** | Bị từ chối thì chờ, lần sau chờ lâu hơn lần trước | Gọi bận thì lát nữa gọi, chứ không bấm liên tục |
| **Gateway** | Cánh cổng mà mọi lượt gọi phải đi qua | Người trực điện thoại |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 7 | Hiểu vì sao cần, trả lời 429 cho đúng, biết hai cách đếm hay dùng nhất |
| **Lần hai** | 5, 6, 8, 9, 10 | Biết đủ năm cách, chọn được cách phù hợp, chạy đúng trên nhiều máy chủ |
| **Khi ôn phỏng vấn** | 11, 12, 13 | Đặt ở đâu, thử lại thế nào, trình bày một thiết kế |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#17-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị

Chỉ cần Redis: `docker run -d --name redis -p 6379:6379 redis:7`.

Các thuật toán trong bài viết bằng **Lua**, một ngôn ngữ nhỏ mà Redis chạy được. Vì sao không gọi từng lệnh Redis từ ứng dụng? Vì cả đoạn Lua chạy **liền một mạch**, không ai chen vào giữa. Mục 4.2 sẽ cho thấy điều đó quan trọng thế nào.

Cách gọi một file Lua:

```text
redis-cli --eval fixed.lua rate:an , 5 60 100
                 (file)    (khóa)  , (các tham số)
```

Dấu phẩy ngăn khóa với tham số, và **phải có khoảng trắng hai bên**.

---

## 2. Rate limiting là gì?

### 2.1. Bảo vệ khỏi những gì?

> **Rate limiting** là giới hạn số lượt một người được làm một việc trong một khoảng thời gian. Quá giới hạn thì từ chối, và báo khi nào được làm tiếp.

| Tình huống | Không giới hạn thì |
| :--- | :--- |
| Một đối tác viết nhầm vòng lặp, gọi API không ngừng | Máy chủ quá tải, **mọi** khách cùng bị chậm |
| Kẻ xấu dò mật khẩu | Thử được hàng triệu mật khẩu mỗi ngày |
| Ai đó bấm "gửi mã OTP" liên tục | Mỗi tin nhắn tốn tiền, và người nhận bị làm phiền |
| Robot cào sạch giá sản phẩm | Tốn băng thông, database làm việc cho robot thay vì cho khách |
| Bán gói miễn phí và gói trả tiền | Gói miễn phí dùng y như gói trả tiền |

**Thử tính với mã OTP 6 số.** Có 1.000.000 mã. Gọi 1.000 lần mỗi giây thì thử hết trong 1.000 giây, chưa tới **17 phút**. Giới hạn 5 lần cho mỗi mã thì xác suất đoán trúng là 5 trên một triệu. Một dòng giới hạn thay đổi hoàn toàn mức độ an toàn.

### 2.2. Từ chối cho đúng cách

HTTP có mã riêng cho việc này: **`429 Too Many Requests`**. Kèm theo header **`Retry-After`** cho biết bao nhiêu giây nữa hãy quay lại.

Một API nhỏ cho mỗi IP gọi tối đa 3 lần mỗi phút:

<details>
<summary><b>Bấm để mở chương trình api.py</b></summary>

```python
import time, redis
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

LIMIT, WINDOW = 3, 60
r = redis.Redis(decode_responses=True)

class Api(BaseHTTPRequestHandler):
    def do_GET(self):
        now = int(time.time())
        key = f"api:{self.client_address[0]}:{now // WINDOW}"
        count, _ = r.pipeline().incr(key).expire(key, WINDOW * 2).execute()
        reset = WINDOW - now % WINDOW                         # còn bao nhiêu giây nữa tới phút mới
        self.send_response(200 if count <= LIMIT else 429)
        self.send_header("X-RateLimit-Limit", str(LIMIT))
        self.send_header("X-RateLimit-Remaining", str(max(0, LIMIT - count)))
        if count > LIMIT:
            self.send_header("Retry-After", str(reset))
        self.end_headers()
    def log_message(self, *args): pass

ThreadingHTTPServer(("127.0.0.1", 8000), Api).serve_forever()
```

</details>

```bash
for i in 1 2 3 4; do echo "--- lần $i"; curl -si localhost:8000/ | grep -E "^HTTP|RateLimit|Retry"; done
```

**Gọi bốn lần liên tiếp:**

```text
--- lần 1
HTTP/1.0 200 OK
X-RateLimit-Limit: 3
X-RateLimit-Remaining: 2
--- lần 2
HTTP/1.0 200 OK
X-RateLimit-Limit: 3
X-RateLimit-Remaining: 1
--- lần 3
HTTP/1.0 200 OK
X-RateLimit-Limit: 3
X-RateLimit-Remaining: 0
--- lần 4
HTTP/1.0 429 Too Many Requests
X-RateLimit-Limit: 3
X-RateLimit-Remaining: 0
Retry-After: 58
```

- `X-RateLimit-Limit` và `X-RateLimit-Remaining` cho biết giới hạn là bao nhiêu, còn mấy lượt. Người gọi tử tế sẽ nhìn vào đó mà tự chậm lại. Các header này là **thói quen chung**, chưa phải chuẩn chính thức, nên mỗi hãng đặt tên hơi khác nhau.
- `Retry-After` thì là chuẩn HTTP. Đừng quên nó: không có nó, người gọi chỉ còn cách đoán, và thường đoán bằng cách gọi lại ngay.

> [!WARNING]
> Đừng trả `200` kèm chữ "bạn gọi quá nhiều" trong nội dung. Chương trình ở đầu bên kia chỉ nhìn mã trạng thái, và sẽ tưởng là thành công.

### 2.3. Đừng nhầm với

| Khái niệm | Câu hỏi nó trả lời | Ví dụ |
| :--- | :--- | :--- |
| **Đăng nhập, phân quyền** | Bạn là ai, có được làm không? | `401`, `403` |
| **Rate limiting** | Bạn làm việc này **nhanh quá** không? | 100 lượt mỗi phút, `429` |
| **Quota** | Tháng này bạn dùng hết **phần** chưa? | 10.000 lượt mỗi tháng theo gói |
| **Giới hạn đồng thời** | Bạn đang có **mấy việc chạy cùng lúc**? | Tối đa 3 lần tải file song song |
| **Load shedding** | **Hệ thống** có đang quá tải không? | Bỏ bớt việc phụ, trả `503`, không cần biết là ai |

---

## 3. Đếm theo ai?

### 3.1. Chọn khóa

Mỗi người một bộ đếm. "Người" ở đây là ai?

| Đếm theo | Hợp khi | Điểm yếu |
| :--- | :--- | :--- |
| **Mã người dùng** | Đã đăng nhập | Chưa đăng nhập thì chưa có |
| **API key** | API cho đối tác | Lộ key là kẻ khác dùng hết phần |
| **Địa chỉ IP** | Trang đăng nhập, đăng ký, trang công khai | Nhiều người có thể chung một IP |
| **Số điện thoại, email** | Gửi OTP, quên mật khẩu | Kẻ xấu đổi số liên tục |
| **Cả hệ thống** | Bảo vệ một dịch vụ yếu phía sau | Một người dùng hết phần của tất cả |

Thường phải ghép thêm **hành động** vào khóa: `rate:login:ip:1.2.3.4` và `rate:search:user:42` là hai bộ đếm khác nhau. Tìm kiếm nhiều không nên làm người ta mất quyền đăng nhập.

### 3.2. Hai cái bẫy của địa chỉ IP

**Bẫy 1: nhiều người chung một IP.** Cả ký túc xá, cả công ty, hay hàng nghìn thuê bao di động có thể đi ra Internet bằng một địa chỉ. Đặt 5 lượt mỗi phút cho mỗi IP là chặn oan cả tòa nhà. Vì vậy giới hạn theo IP phải **rộng hơn** giới hạn theo người dùng.

**Bẫy 2: IP giả trong header.** Khi có Nginx đứng trước, ứng dụng thấy mọi khách đều có IP của Nginx. IP thật nằm trong header `X-Forwarded-For`. Nhưng header này **ai cũng tự viết được**:

```text
curl -H "X-Forwarded-For: 9.9.9.9" https://api.example.com/login
```

Mỗi lần gọi bịa một IP khác, thế là mỗi lần một bộ đếm mới. Chỉ được tin phần do **chính Nginx của mình** ghi vào, không tin phần khách gửi tới.

### 3.3. Nhiều luật cùng lúc

Một luật thường không đủ. Ví dụ cho API tìm kiếm:

- 10 lượt mỗi **giây**: chặn vòng lặp viết sai.
- 1.000 lượt mỗi **giờ**: chặn robot cào dữ liệu chậm mà đều.

Chỉ có luật thứ nhất thì robot gọi 9 lượt mỗi giây suốt ngày, được 777.600 lượt. Chỉ có luật thứ hai thì ai đó dồn 1.000 lượt vào một giây. Mục 13.5 viết đoạn Lua kiểm tra nhiều luật một lúc.

---

## 4. Cách 1: Fixed window (cửa sổ cố định)

### 4.1. Ý tưởng

Chia thời gian thành từng phút theo đồng hồ. Mỗi phút một tờ giấy đếm. Sang phút mới thì lấy tờ mới, đếm lại từ 0.

```bash
cat > fixed.lua <<'LUA'
-- KEYS[1]: ai đang gọi    ARGV: giới hạn, cửa sổ (giây), bây giờ (giây)
local limit, window, now = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
local key = KEYS[1] .. ':' .. math.floor(now / window)      -- mỗi cửa sổ một bộ đếm riêng
local n = redis.call('INCR', key)
if n == 1 then redis.call('EXPIRE', key, window * 2) end    -- tự dọn khi không cần nữa
return n <= limit and 1 or 0
LUA
for t in 100 100 100 100 100 100 100 120; do echo "giây $t: $(redis-cli --eval fixed.lua rate:an , 5 60 $t)"; done
```

**An gọi 7 lần lúc giây thứ 100, rồi gọi lại lúc giây 120 (1 là cho qua, 0 là chặn):**

```text
giây 100: 1
giây 100: 1
giây 100: 1
giây 100: 1
giây 100: 1
giây 100: 0
giây 100: 0
giây 120: 1
```

`math.floor(100 / 60)` là 1, nên các lượt ở giây 60 tới 119 đều vào bộ đếm `rate:an:1`. Tới giây 120 thì sang bộ đếm `rate:an:2`, đếm lại từ đầu.

> Khi dùng thật, đừng để ứng dụng gửi giờ vào, vì đồng hồ của các máy chủ có thể lệch nhau. Lấy giờ của chính Redis: `local now = tonumber(redis.call('TIME')[1])`. Trong bài truyền giờ vào chỉ để thử cho nhanh.

### 4.2. Vì sao phải là một đoạn Lua?

Cách viết tự nhiên nhất là đọc số đếm, so với giới hạn, rồi ghi lại:

```text
n = GET rate:an
nếu n >= 5 thì từ chối
SET rate:an (n + 1)
```

Nhìn quen không? Đây đúng là khuôn **đọc, sửa, ghi** của [bài race condition](./01-race-condition.md#23-khe-hở-nơi-mọi-lỗi-bắt-đầu). Thử cho 50 lượt gọi tới cùng lúc:

<details>
<summary><b>Bấm để mở chương trình đo race.py</b></summary>

```python
import threading, redis

LIMIT, CALLS = 5, 50
r = redis.Redis(decode_responses=True)
fixed = r.register_script(open("fixed.lua").read())

def read_then_write():
    n = int(r.get("rate:naive") or 0)               # đọc
    if n >= LIMIT:
        return False
    r.set("rate:naive", n + 1, ex=60)               # rồi mới ghi
    return True

def one_script():
    return fixed(keys=["rate:lua"], args=[LIMIT, 60, 0]) == 1

for name, allow in (("GET rồi SET", read_then_write), ("Một đoạn Lua", one_script)):
    r.flushdb()
    passed, gate = [], threading.Barrier(CALLS)
    def call():
        gate.wait()
        if allow():
            passed.append(1)
    calls = [threading.Thread(target=call) for _ in range(CALLS)]
    [c.start() for c in calls]
    [c.join() for c in calls]
    print(f"{name:<13} cho qua {len(passed)} lượt")
```

</details>

**Giới hạn là 5, 50 lượt gọi cùng lúc:**

```text
GET rồi SET   cho qua 22 lượt
Một đoạn Lua  cho qua 5 lượt
```

Kẻ dò mật khẩu không gọi lần lượt từng cái. Họ gọi **cùng lúc**, đúng vào khe hở này. Trong Lua, `INCR` cộng và trả về số mới trong một bước, nên không ai lọt.

Một lỗi khác của cách gọi từng lệnh: ứng dụng chạy `INCR` xong thì chết, chưa kịp `EXPIRE`. Bộ đếm sống mãi không hạn, và người đó bị chặn **vĩnh viễn**. Nằm chung một đoạn Lua thì cả hai cùng chạy.

### 4.3. Điểm yếu: ranh giới giữa hai cửa sổ

Luật là 5 lượt mỗi phút. An canh đồng hồ, gọi 5 lần ở cuối phút này và 5 lần ở đầu phút sau:

```bash
redis-cli FLUSHALL > /dev/null
for t in 55 56 57 58 59 60 61 62 63 64; do echo "giây $t: $(redis-cli --eval fixed.lua rate:an , 5 60 $t)"; done | paste - - - - -
```

**Giây 55 tới 64:**

```text
giây 55: 1	giây 56: 1	giây 57: 1	giây 58: 1	giây 59: 1
giây 60: 1	giây 61: 1	giây 62: 1	giây 63: 1	giây 64: 1
```

Cả 10 lượt đều qua, trong vòng **10 giây**. Gấp đôi giới hạn.

![Hai cửa sổ cạnh nhau, năm lượt dồn cuối cửa sổ trước và năm lượt đầu cửa sổ sau đều qua, thành mười lượt trong mười giây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/03-boundary.png)

Có nghiêm trọng không? Tùy việc. Với API đọc tin tức thì chẳng sao. Fixed window vẫn được dùng rất nhiều vì nó **đơn giản và rẻ nhất**: mỗi người chỉ một con số.

---

## 5. Cách 2: Sliding window log (nhật ký trượt)

### 5.1. Ý tưởng

Đừng nhìn đồng hồ. Ghi lại **giờ của từng lượt gọi**. Mỗi khi có lượt mới, nhìn lại đúng 60 giây vừa qua và đếm xem có bao nhiêu lượt.

Sorted set của Redis hợp với việc này: điểm số là giờ gọi, nên xóa các lượt cũ chỉ bằng một lệnh.

```bash
cat > sliding_log.lua <<'LUA'
-- KEYS[1]: ai đang gọi    ARGV: giới hạn, cửa sổ, bây giờ, mã riêng của lượt gọi
local limit, window, now = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
redis.call('ZREMRANGEBYSCORE', KEYS[1], '-inf', now - window)     -- bỏ các lượt đã quá 60 giây
if redis.call('ZCARD', KEYS[1]) >= limit then return 0 end        -- đếm những lượt còn lại
redis.call('ZADD', KEYS[1], now, ARGV[4])                         -- ghi lượt này vào nhật ký
redis.call('EXPIRE', KEYS[1], window)
return 1
LUA
redis-cli FLUSHALL > /dev/null
for t in 55 56 57 58 59 60 61 62 63 64 114 115 116; do echo "giây $t: $(redis-cli --eval sliding_log.lua rate:an , 5 60 $t luot-$t)"; done | paste - - - - -
```

**Vẫn canh ranh giới như lần trước, thêm lượt ở giây 114, 115 và 116:**

```text
giây 55: 1	giây 56: 1	giây 57: 1	giây 58: 1	giây 59: 1
giây 60: 0	giây 61: 0	giây 62: 0	giây 63: 0	giây 64: 0
giây 114: 0	giây 115: 1	giây 116: 1
```

Năm lượt sau bị chặn đúng. Tới giây 115, lượt ở giây 55 vừa tròn 60 giây nên được bỏ ra khỏi nhật ký, chừa chỗ cho đúng một lượt mới. Giây 116 cũng vậy.

### 5.2. Cái giá phải trả

Cách này **chính xác nhất**, nhưng phải nhớ giờ của **từng** lượt. Giới hạn 1.000 lượt mỗi giờ thì mỗi người tốn tới 1.000 dòng nhật ký. Mục 9 đo xem tốn bao nhiêu.

**Dùng khi:** giới hạn nhỏ và cần chính xác, ví dụ 5 lần nhập mật khẩu mỗi 15 phút.

---

## 6. Cách 3: Sliding window counter (đếm trượt gần đúng)

### 6.1. Ý tưởng

Lấy cái rẻ của cách 1 và cái mượt của cách 2. Chỉ giữ **hai con số**: số lượt của phút trước và phút này. Rồi ước lượng.

Bây giờ là giây 75, tức là đã đi được 15 giây của phút này. Nhìn lại 60 giây vừa qua thì gồm 15 giây của phút này và **45 giây cuối của phút trước**, bằng 45/60 = 75% phút trước.

> **Ước lượng** = số lượt phút trước × 75% + số lượt phút này

![Cửa sổ sáu mươi giây trượt phủ lên bảy mươi lăm phần trăm phút trước và mười lăm giây của phút này](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/03-sliding-counter.png)

Phút trước có 5 lượt, phút này 0 lượt. Ước lượng là 5 × 0,75 + 0 = 3,75. Thêm một lượt là 4,75, chưa vượt 5: **cho qua**. Lượt kế tiếp là 5,75: **chặn**.

```bash
cat > sliding_counter.lua <<'LUA'
local limit, window, now = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
local slot = math.floor(now / window)
local current  = tonumber(redis.call('GET', KEYS[1] .. ':' .. slot) or 0)
local previous = tonumber(redis.call('GET', KEYS[1] .. ':' .. (slot - 1)) or 0)
local passed = (now % window) / window                      -- phút này đã đi được mấy phần
if previous * (1 - passed) + current + 1 > limit then return 0 end
redis.call('INCR', KEYS[1] .. ':' .. slot)
redis.call('EXPIRE', KEYS[1] .. ':' .. slot, window * 2)
return 1
LUA
redis-cli FLUSHALL > /dev/null
for t in 55 56 57 58 59 60 71 72 75 84; do echo "giây $t: $(redis-cli --eval sliding_counter.lua rate:an , 5 60 $t)"; done | paste - - - - -
```

**Năm lượt ở phút trước, rồi thử lại ở giây 60, 71, 72, 75, 84:**

```text
giây 55: 1	giây 56: 1	giây 57: 1	giây 58: 1	giây 59: 1
giây 60: 0	giây 71: 0	giây 72: 1	giây 75: 0	giây 84: 1
```

Cứ 12 giây trôi qua thì phần của phút trước giảm đi một lượt, nên có thêm một chỗ trống: giây 72, rồi giây 84.

### 6.2. Gần đúng ở chỗ nào?

Công thức giả sử các lượt của phút trước **rải đều**. Thực tế có thể dồn vào cuối phút, nên đôi khi cho qua hơi nhiều hoặc hơi ít hơn đúng ra một chút. Với phần lớn API, sai lệch nhỏ đó không đáng kể, đổi lại chỉ tốn hai con số cho mỗi người.

**Dùng khi:** muốn mượt ở ranh giới mà có hàng triệu người dùng.

---

## 7. Cách 4: Token bucket (xô thẻ)

### 7.1. Ý tưởng

Mỗi người có một cái xô chứa **thẻ**:

- Xô chứa tối đa **5 thẻ**. Lúc đầu đầy.
- Cứ **12 giây** rót thêm một thẻ (5 thẻ mỗi phút). Đầy rồi thì thẻ rót thêm bị bỏ.
- Mỗi lượt gọi lấy một thẻ. **Hết thẻ thì bị từ chối.**

![Xô chứa tối đa năm thẻ, mười hai giây rót một thẻ, mỗi lượt gọi lấy một thẻ, hết thẻ thì bị từ chối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/03-token-bucket.png)

Khác với các cách trước ở chỗ nó có **hai con số riêng**:

- **Sức chứa:** được gọi dồn một lúc tối đa bao nhiêu.
- **Tốc độ rót:** về lâu dài được bao nhiêu lượt mỗi phút.

Người dùng thật hay gọi dồn: mở một trang là 8 lượt gọi cùng lúc, rồi đọc cả phút không gọi gì. Token bucket cho phép điều đó, mà vẫn giữ được mức trung bình.

### 7.2. Không cần ai đi rót

Có một triệu người dùng thì chẳng lẽ cứ 12 giây lại đi rót một triệu cái xô? Không cần. Chỉ ghi lại **còn mấy thẻ** và **lúc nào**. Lần sau người đó gọi, tính bù: đã trôi qua 24 giây thì cộng 2 thẻ.

```bash
cat > token_bucket.lua <<'LUA'
-- KEYS[1]: ai đang gọi    ARGV: sức chứa, bao nhiêu giây thì rót đầy từ 0, bây giờ
local capacity, window, now = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
local saved = redis.call('HMGET', KEYS[1], 'tokens', 'at')
local tokens = tonumber(saved[1]) or capacity                         -- người mới thì xô đầy
local at = tonumber(saved[2]) or now
tokens = math.min(capacity, tokens + (now - at) * capacity / window)  -- rót bù cho lúc vắng mặt
local allowed = tokens >= 1
if allowed then tokens = tokens - 1 end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'at', now)
redis.call('EXPIRE', KEYS[1], window * 2)
return (allowed and 'cho qua' or 'CHAN   ') .. '  con ' .. string.format('%.2f', tokens) .. ' the'
LUA
redis-cli FLUSHALL > /dev/null
for t in 0 0 0 0 0 0 11 12 36 37 38 600; do echo "giây $t: $(redis-cli --eval token_bucket.lua rate:an , 5 60 $t)"; done
```

**Gọi 6 lần lúc giây 0, rồi giây 11, 12, 36, 37, 38 và 600:**

```text
giây 0: cho qua  con 4.00 the
giây 0: cho qua  con 3.00 the
giây 0: cho qua  con 2.00 the
giây 0: cho qua  con 1.00 the
giây 0: cho qua  con 0.00 the
giây 0: CHAN     con 0.00 the
giây 11: CHAN     con 0.92 the
giây 12: cho qua  con 0.00 the
giây 36: cho qua  con 1.00 the
giây 37: cho qua  con 0.08 the
giây 38: CHAN     con 0.17 the
giây 600: cho qua  con 4.00 the
```

Đọc từng đoạn:

- **Giây 0:** xô đầy 5 thẻ, dùng hết ngay một lúc. Lượt thứ sáu bị chặn.
- **Giây 11:** mới rót được 0,92 thẻ, chưa đủ một. Giây 12 thì vừa đủ.
- **Giây 36:** 24 giây trôi qua, thêm 2 thẻ. Gọi được 2 lần (giây 36 và 37), lần ba bị chặn.
- **Giây 600:** nghỉ gần 10 phút, nhưng xô chỉ chứa được 5. **Không để dành thêm được.**

**Dùng khi:** API nói chung. Đây là lựa chọn mặc định tốt: cho gọi dồn vừa phải, tốn ít bộ nhớ, dễ giải thích.

---

## 8. Cách 5: Leaky bucket (xô rò)

### 8.1. Ý tưởng

Cũng là một cái xô, nhưng lần này chứa **các lượt gọi đang chờ**. Đáy xô có một lỗ, các lượt rỉ ra **đều đặn** từng cái một. Đổ vào nhanh quá thì tràn, và phần tràn bị từ chối.

![Lượt gọi đổ vào xô lúc nhanh lúc chậm, rỉ ra đều nửa giây một lượt, xô đầy thì tràn và bị từ chối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/03-leaky-bucket.png)

Khác biệt với token bucket: token bucket cho **xử lý dồn**, leaky bucket thì **dàn đều ra**. Hợp khi phía sau là một thứ không chịu được dồn dập, như một dịch vụ cũ, hay một API của bên khác chỉ cho gọi 2 lần mỗi giây.

### 8.2. Nginx đã có sẵn

`limit_req` của Nginx chính là leaky bucket. Cho mỗi IP 2 lượt mỗi giây:

```nginx
limit_req_zone $binary_remote_addr zone=ip:10m rate=2r/s;
limit_req_status 429;                               # mặc định Nginx trả 503

server {
    listen 8081;
    location /strict { limit_req zone=ip;                 proxy_pass http://127.0.0.1:9000; }
    location /queue  { limit_req zone=ip burst=3;         proxy_pass http://127.0.0.1:9000; }
    location /burst  { limit_req zone=ip burst=3 nodelay; proxy_pass http://127.0.0.1:9000; }
}
```

```bash
for path in strict queue burst; do
  sleep 3; echo "--- /$path"
  seq 6 | xargs -P 6 -I{} curl -s -o /dev/null -w "%{http_code} sau %{time_total} giây\n" localhost:8081/$path | sort -k3 -n
done
```

**Mỗi địa chỉ nhận 6 lượt cùng lúc:**

```text
--- /strict
200 sau 0.000440 giây
429 sau 0.000990 giây
429 sau 0.001329 giây
429 sau 0.001887 giây
429 sau 0.003248 giây
429 sau 0.004960 giây
--- /queue
429 sau 0.000274 giây
429 sau 0.002267 giây
200 sau 0.002912 giây
200 sau 0.498072 giây
200 sau 0.995956 giây
200 sau 1.493571 giây
--- /burst
429 sau 0.000090 giây
429 sau 0.000221 giây
200 sau 0.000478 giây
200 sau 0.000905 giây
200 sau 0.002913 giây
200 sau 0.004961 giây
```

- **`/strict`:** một lượt qua, năm lượt bị chặn. Quá gắt, vì hai lượt cách nhau chưa tới nửa giây là bị chặn.
- **`/queue` (`burst=3`):** một lượt qua ngay, ba lượt **xếp hàng**, ra cách nhau nửa giây. Hai lượt còn lại không có chỗ nên bị chặn. Đây là leaky bucket đúng nghĩa.
- **`/burst` (`nodelay`):** bốn lượt qua **ngay lập tức**, không phải xếp hàng. Cách này gần giống token bucket, và thường là thứ người ta muốn.

---

## 9. Đo và chọn

### 9.1. Cùng một kiểu phá

Giới hạn 10 lượt mỗi phút. Kẻ phá dồn 24 lượt trong khoảng 9 giây, canh đúng lúc sang phút mới. Bốn đoạn Lua ở trên, cùng một chuỗi lượt gọi:

<details>
<summary><b>Bấm để mở chương trình đo compare.py</b></summary>

```python
import redis

r = redis.Redis(decode_responses=True)
WAYS = {"fixed": "Fixed window", "sliding_log": "Sliding window log",
        "sliding_counter": "Sliding window counter", "token_bucket": "Token bucket"}

def allowed(script, limit, window, now, i):
    result = script(keys=["rate:x"], args=[limit, window, now, i])
    return result == 1 or str(result).startswith("cho qua")

print(f"{'':<24}{'cho qua':>8}{'bộ nhớ một người':>20}{'một triệu người':>18}")
for name, title in WAYS.items():
    script = r.register_script(open(f"{name}.lua").read())
    r.flushdb()
    attack = [655 + i * 0.4 for i in range(24)]                     # giây 655 tới 664, ranh giới ở 660
    passed = sum(allowed(script, 10, 60, t, i) for i, t in enumerate(attack))
    r.flushdb()
    for i in range(1000):                                           # người dùng hết 1.000 lượt trong một giờ
        allowed(script, 1000, 3600, 1_000_000 + i, i)
    used = sum(r.memory_usage(k) for k in r.keys())
    total = f"{used / 1000:.0f} GB" if used > 10_000 else f"{used} MB"
    print(f"{title:<24}{passed:>8}{used:>15} byte{total:>18}")
```

</details>

**Kết quả:**

```text
                         cho qua    bộ nhớ một người   một triệu người
Fixed window                  20            112 byte            112 MB
Sliding window log            10          92184 byte             92 GB
Sliding window counter        10            112 byte            112 MB
Token bucket                  11             96 byte             96 MB
```

Đọc bảng:

- **Fixed window** cho qua 20 lượt, gấp đôi giới hạn. Đúng điểm yếu ở mục 4.3.
- **Sliding window log** đúng tuyệt đối, nhưng tốn bộ nhớ gấp hàng trăm lần các cách khác.
- **Token bucket** cho qua nhỉnh hơn 10, vì trong lúc gọi, xô vẫn được rót thêm.

### 9.2. Bảng so sánh

| Cách | Nhớ gì cho mỗi người | Gọi dồn được không? | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- | :--- | :--- |
| **Fixed window** | 1 con số | Tới 2 lần giới hạn ở ranh giới | Dễ viết nhất | Hở ở ranh giới |
| **Sliding window log** | Giờ của từng lượt | Không quá giới hạn | Chính xác nhất | Tốn bộ nhớ |
| **Sliding window counter** | 2 con số | Gần như không | Mượt và rẻ | Chỉ gần đúng |
| **Token bucket** | Số thẻ và giờ | Có, tới sức chứa | Tách riêng "dồn" và "trung bình" | Phải chọn hai con số |
| **Leaky bucket** | Hàng chờ | Không, dàn đều ra | Bảo vệ được phía sau yếu | Người gọi phải chờ |

### 9.3. Chọn cách nào?

```mermaid
flowchart TD
    A{"Phía sau chỉ chịu được<br/>nhịp đều đặn?"} -- "Có" --> A1["Leaky bucket"]
    A -- "Không" --> B{"Phải đúng tuyệt đối,<br/>giới hạn nhỏ?"}
    B -- "Có" --> B1["Sliding window log<br/>(mật khẩu, OTP)"]
    B -- "Không" --> C{"Muốn cho gọi dồn<br/>một ít?"}
    C -- "Có" --> C1["Token bucket<br/>(API nói chung)"]
    C -- "Không" --> D{"Gấp đôi ở ranh giới<br/>có sao không?"}
    D -- "Không sao" --> D1["Fixed window"]
    D -- "Có sao" --> D2["Sliding window counter"]
```

> **Không biết chọn gì:** token bucket cho API, sliding window log cho đăng nhập và OTP.

---

## 10. Khi có nhiều máy chủ

### 10.1. Mỗi máy tự đếm là sai

Ứng dụng chạy trên ba máy, mỗi máy tự đếm trong bộ nhớ của mình. Luật là 5 lượt mỗi phút, và lượt gọi được chia đều cho ba máy:

```mermaid
flowchart LR
    U["An gọi 20 lượt"] --> LB["Bộ chia tải"]
    LB --> A["Máy A đếm: 5"]
    LB --> B["Máy B đếm: 5"]
    LB --> C["Máy C đếm: 5"]
    A --> X["Tổng cộng cho qua 15"]
    B --> X
    C --> X
```

```python
import redis

r = redis.Redis(decode_responses=True)
r.flushdb()
fixed = r.register_script(open("fixed.lua").read())
own_count = [0, 0, 0]                               # mỗi máy một bộ đếm riêng
own = shared = 0
for i in range(20):
    server = i % 3                                  # bộ chia tải đưa lần lượt cho từng máy
    own_count[server] += 1
    own += own_count[server] <= 5
    shared += fixed(keys=["rate:an"], args=[5, 60, 0])
print("Mỗi máy tự đếm:  cho qua", own)
print("Đếm chung Redis: cho qua", shared)
```

**Giới hạn 5, ba máy chủ, 20 lượt gọi:**

```text
Mỗi máy tự đếm:  cho qua 15
Đếm chung Redis: cho qua 5
```

Thêm máy thứ mười thì giới hạn thành 50. Bộ đếm phải nằm ở **một nơi chung**, và Redis hợp nhất: nhanh, tự xóa khi hết hạn, chạy Lua liền một mạch.

| Cách | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- |
| **Đếm chung trong Redis** | Đúng | Thêm một vòng mạng cho mỗi lượt gọi |
| **Chia giới hạn cho số máy** (5 / 3 máy) | Không cần Redis | Sai khi thêm bớt máy, hoặc khi tải chia không đều |
| **Đếm tại chỗ, lát sau cộng lại** | Rất nhanh | Có thể lố một ít trong vài giây |

### 10.2. Redis chết thì cho qua hay chặn?

Bộ đếm nằm ở Redis, mà Redis không trả lời. Có hai lựa chọn:

| | **Fail open:** cho qua hết | **Fail closed:** chặn hết |
| :--- | :--- | :--- |
| Được gì | Khách vẫn dùng được | Không ai lợi dụng được |
| Mất gì | Tạm thời không có giới hạn | Redis chết là cả tính năng chết |
| Hợp cho | Xem sản phẩm, tìm kiếm | Đăng nhập, gửi OTP, rút tiền |

Cách dung hòa: Redis chết thì **mỗi máy tự đếm** trong bộ nhớ với giới hạn chặt hơn. Không chính xác, nhưng vẫn hơn là thả hẳn.

### 10.3. Không có Redis thì dùng MySQL

Với những giới hạn **nhỏ và hiếm**, như 3 lần gửi OTP mỗi giờ, MySQL làm tốt:

```sql
CREATE TABLE rate_counters (
    who  VARCHAR(60) NOT NULL,
    slot BIGINT NOT NULL,                  -- giờ thứ mấy
    hits INT NOT NULL,
    PRIMARY KEY (who, slot)
);

INSERT INTO rate_counters VALUES ('otp:0901', 499528, 1) ON DUPLICATE KEY UPDATE hits = hits + 1;
INSERT INTO rate_counters VALUES ('otp:0901', 499528, 1) ON DUPLICATE KEY UPDATE hits = hits + 1;
SELECT hits FROM rate_counters WHERE who = 'otp:0901' AND slot = 499528;
```

**Kết quả:**

```text
Query OK, 1 row affected

Query OK, 2 rows affected

+------+
| hits |
+------+
|    2 |
+------+
1 row in set
```

Chưa có dòng thì thêm, có rồi thì cộng một, tất cả trong **một** câu nên không có khe hở. (MySQL báo `2 rows affected` ở lần sau là cách nó nói "đã sửa dòng cũ".) Chạy thêm một công việc mỗi đêm để xóa các dòng cũ.

Đừng dùng cách này cho API bị gọi hàng nghìn lần mỗi giây: mỗi lượt gọi thành một lần ghi đĩa, và bộ giới hạn lại chính là thứ làm database gục.

---

## 11. Đặt bộ giới hạn ở đâu?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Chặn càng sớm thì càng đỡ tốn. Nhưng càng ở ngoài thì càng biết ít về người gọi:

![Bốn lớp chặn từ ngoài vào trong: CDN, Nginx hoặc gateway, ứng dụng, database, càng vào trong càng biết rõ người gọi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/03-where.png)

| Lớp | Biết gì | Chặn được gì |
| :--- | :--- | :--- |
| **CDN, tường lửa web** | IP, quốc gia | Tấn công số lượng lớn, trước khi chạm máy chủ của bạn |
| **Nginx, API gateway** | IP, API key, đường dẫn | Giới hạn chung cho mọi dịch vụ phía sau |
| **Trong ứng dụng** | Người dùng, gói cước, nội dung gọi | Luật nghiệp vụ: 3 OTP mỗi giờ, 5 lần sai mật khẩu |
| **Trước dịch vụ yếu** | Tổng số lượt đang gọi | Giữ cho database hay API của bên khác không quá tải |

Hệ thống thật dùng **nhiều lớp**: Nginx chặn thô theo IP với giới hạn rộng, ứng dụng chặn kỹ theo người dùng. Trong Spring Boot, chỗ thích hợp là một [filter hoặc interceptor](../spring-boot/basics/11-filters-interceptors-and-aop.md), để mọi controller dùng chung mà không phải viết lại.

> [!NOTE]
> Rate limiting trong ứng dụng **không** chống được tấn công từ chối dịch vụ quy mô lớn (DDoS). Khi hàng trăm nghìn máy cùng gọi, chỉ riêng việc nhận và từ chối cũng đủ làm nghẽn đường truyền. Việc đó phải chặn ở CDN.

---

## 12. Phía người gọi: thử lại cho đúng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Bạn cũng có lúc là người **bị** giới hạn, khi gọi API thanh toán hay bản đồ của bên khác. Nhận `429` thì làm gì?

Tệ nhất là gọi lại ngay. Nếu 1.500 khách cùng bị từ chối rồi cùng gọi lại mỗi giây, máy chủ tốn sức chỉ để nói "không". Mô phỏng ba cách, với máy chủ phục vụ được 100 lượt mỗi giây:

<details>
<summary><b>Bấm để mở chương trình mô phỏng retry.py</b></summary>

```python
import random

random.seed(1)
CLIENTS, CAPACITY, REJECT_COST = 1500, 100, 0.05    # giả sử từ chối một lượt tốn sức bằng 1/20 phục vụ

def simulate(delay):
    calls, second, sent, done = {0: [0] * CLIENTS}, 0, 0, 0     # giây -> số lần đã thử của từng người
    while done < CLIENTS:
        callers = calls.pop(second, [])
        random.shuffle(callers)
        sent += len(callers)
        served = len(callers)
        if served > CAPACITY:                       # quá tải: một phần sức bị tiêu vào việc từ chối
            served = max(0, int((CAPACITY - REJECT_COST * len(callers)) / (1 - REJECT_COST)))
        done += served
        for n in callers[served:]:                  # nhận 429, hẹn lần sau
            calls.setdefault(second + delay(n), []).append(n + 1)
        second += 1
    return sent, second

ways = [("Giây nào cũng thử lại", lambda n: 1),
        ("Chờ gấp đôi: 1, 2, 4, 8...", lambda n: 2 ** min(n, 5)),
        ("Chờ gấp đôi, cộng ngẫu nhiên", lambda n: random.randint(1, 2 ** min(n + 1, 6)))]
for name, delay in ways:
    sent, seconds = simulate(delay)
    print(f"{name:<30} tổng {sent:>6} lượt gọi, xong sau {seconds:>4} giây")
```

</details>

**1.500 người, máy chủ phục vụ được 100 lượt mỗi giây:**

```text
Giây nào cũng thử lại          tổng  25861 lượt gọi, xong sau   28 giây
Chờ gấp đôi: 1, 2, 4, 8...     tổng  25861 lượt gọi, xong sau  736 giây
Chờ gấp đôi, cộng ngẫu nhiên   tổng   5890 lượt gọi, xong sau   41 giây
```

Kết quả ở dòng giữa có thể làm bạn bất ngờ:

- **Giây nào cũng thử lại:** xong nhanh nhất trong mô phỏng này, nhưng bắt máy chủ nhận hơn 25.000 lượt gọi cho 1.500 việc. Máy chủ yếu hơn một chút là gục.
- **Chỉ chờ gấp đôi:** mọi người bị từ chối cùng lúc nên cũng **hẹn quay lại cùng lúc**. Vẫn đông y như cũ, mà lại mất nhiều phút.
- **Chờ gấp đôi, cộng ngẫu nhiên:** mọi người tản ra. Số lượt gọi giảm hơn bốn lần.

Quy tắc đầy đủ:

1. Có `Retry-After` thì **nghe theo nó**, cộng thêm một chút ngẫu nhiên.
2. Không có thì chờ gấp đôi mỗi lần, **cộng ngẫu nhiên**, có mức trần (ví dụ 60 giây).
3. Thử tối đa vài lần rồi **bỏ cuộc** và báo lỗi. Đừng thử mãi.
4. Chỉ tự thử lại những việc làm hai lần cũng không sao. Lượt gọi trả tiền phải có mã chống trùng, xem [bài race condition, mục 7.1](./01-race-condition.md#71-unique-chặn-tạo-trùng).

---

## 13. Ví dụ tổng hợp: thiết kế bộ giới hạn cho một API

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đề phỏng vấn: *"Hãy thiết kế hệ thống rate limiting cho API của một sàn bán hàng: 10 triệu người dùng, 100.000 lượt gọi mỗi giây, chạy trên 20 máy chủ. Mỗi lượt gọi không được chậm thêm quá vài mili giây."*

### 13.1. Hỏi cho rõ

| Câu hỏi | Giả sử được trả lời |
| :--- | :--- |
| Giới hạn theo gì? | Theo người dùng. Chưa đăng nhập thì theo IP |
| Mọi API cùng một giới hạn? | Không. Đăng nhập, OTP chặt hơn nhiều |
| Có được lố một chút không? | API thường thì được. Đăng nhập, OTP thì không |
| Đổi luật có phải cài lại ứng dụng không? | Không muốn |

### 13.2. Tính nhẩm

- **Bộ nhớ:** token bucket tốn khoảng 100 byte cho mỗi bộ đếm. Trong một giờ có 1 triệu người hoạt động, mỗi người 5 bộ đếm: 5 triệu × 100 byte = **500 MB**. Thoải mái.
- **Số lệnh:** 100.000 lượt gọi mỗi giây là 100.000 lần chạy Lua mỗi giây. Một máy Redis bắt đầu căng. Chia ra 3 tới 4 máy theo mã người dùng, vì các bộ đếm **không liên quan gì nhau**.
- **Thời gian:** một vòng tới Redis trong cùng trung tâm dữ liệu thường dưới 1 ms.

### 13.3. Bảng luật

Luật để trong database, ứng dụng nạp vào bộ nhớ và làm mới mỗi 30 giây ([caching](./02-caching.md) đấy). Đổi luật không phải cài lại gì:

| Hành động | Đếm theo | Giới hạn | Cách đếm | Redis chết |
| :--- | :--- | :--- | :--- | :--- |
| Xem sản phẩm | Người dùng, IP | 20 mỗi giây, dồn tối đa 50 | Token bucket | Cho qua |
| Tìm kiếm | Người dùng, IP | 5 mỗi giây **và** 1.000 mỗi giờ | Hai luật | Cho qua |
| Đăng nhập sai | Tài khoản **và** IP | 5 mỗi 15 phút, IP thì 50 | Sliding window log | Đếm tạm tại chỗ |
| Gửi OTP | Số điện thoại | 3 mỗi giờ | Sliding window log | Chặn |

### 13.4. Đường đi của một lượt gọi

```mermaid
flowchart TD
    U["Người gọi"] --> N["Nginx<br/>chặn thô theo IP"]
    N --> F["Bộ giới hạn trong ứng dụng"]
    F --> K{"Chạy Lua<br/>trên Redis"}
    K -- "Còn lượt" --> C["Xử lý bình thường"]
    K -- "Hết lượt" --> X["429 kèm Retry-After"]
    K -- "Redis không trả lời<br/>trong 20 ms" --> Q["Theo cột 'Redis chết'<br/>của bảng luật"]
```

### 13.5. Kiểm tra nhiều luật một lúc

Tìm kiếm có hai luật. Phải kiểm tra **hết** trước, đạt cả hai rồi mới cộng. Vừa kiểm tra vừa cộng thì lượt bị luật thứ hai chặn vẫn ăn mất một lượt của luật thứ nhất:

```bash
cat > many.lua <<'LUA'
-- KEYS[1]: ai đang gọi    ARGV: bây giờ, rồi từng cặp (giới hạn, cửa sổ)
local now, keys = tonumber(ARGV[1]), {}
for i = 2, #ARGV, 2 do
    local limit, window = tonumber(ARGV[i]), tonumber(ARGV[i + 1])
    local key = KEYS[1] .. ':' .. window .. ':' .. math.floor(now / window)
    if tonumber(redis.call('GET', key) or 0) >= limit then
        return 'chan, cho ' .. (window - now % window) .. ' giay'     -- hỏng một luật là dừng, chưa cộng gì
    end
    keys[#keys + 1] = {key, window}
end
for _, k in ipairs(keys) do                                           -- đạt hết rồi mới cộng
    redis.call('INCR', k[1]); redis.call('EXPIRE', k[1], k[2] * 2)
end
return 'cho qua'
LUA
redis-cli FLUSHALL > /dev/null
for t in 100 100 100 101 101 101 102 102 102; do echo "giây $t: $(redis-cli --eval many.lua rate:search:42 , $t 2 1 5 3600)"; done
```

**Luật: 2 mỗi giây và 5 mỗi giờ. Gọi 3 lượt mỗi giây, trong 3 giây:**

```text
giây 100: cho qua
giây 100: cho qua
giây 100: chan, cho 1 giay
giây 101: cho qua
giây 101: cho qua
giây 101: chan, cho 1 giay
giây 102: cho qua
giây 102: chan, cho 3498 giay
giây 102: chan, cho 3498 giay
```

Ở giây 100 và 101, lượt thứ ba bị luật "mỗi giây" chặn, chỉ cần chờ 1 giây. Tới lượt thứ hai của giây 102 thì đã đủ 5 lượt trong giờ, nên phải chờ gần một giờ. Đoạn Lua trả luôn số giây phải chờ, đưa thẳng vào `Retry-After`.

> [!NOTE]
> Trên Redis Cluster, mọi khóa mà một đoạn Lua đụng tới phải nằm **cùng một máy**. Bọc phần chung trong ngoặc nhọn, như `rate:{42}:search`, thì Redis chỉ dùng phần trong ngoặc để chọn máy.

### 13.6. Riêng chuyện đăng nhập

- **Đếm theo cả tài khoản lẫn IP.** Chỉ theo IP thì kẻ xấu dùng nghìn IP để dò một tài khoản. Chỉ theo tài khoản thì một IP thử một mật khẩu phổ biến trên nghìn tài khoản.
- **Chỉ đếm lần sai.** Đăng nhập đúng thì xóa bộ đếm.
- **Đừng khóa cứng tài khoản.** Nếu 5 lần sai là khóa một ngày, kẻ xấu chỉ cần cố tình nhập sai để khóa tài khoản của người khác. Tốt hơn là bắt chờ một lúc, hoặc hỏi thêm một bước xác nhận.
- **Trả lời giống nhau** dù tài khoản có tồn tại hay không, để không lộ ai có tài khoản.

### 13.7. Đưa vào chạy thật

1. **Chạy thử mà không chặn** trong một tuần: chỉ ghi lại "lượt này đáng lẽ bị chặn". Xem có chặn nhầm khách thật không rồi mới bật.
2. **Theo dõi** tỷ lệ `429` theo từng API. Tăng vọt có thể là đang bị phá, mà cũng có thể là ứng dụng của chính bạn vừa có lỗi gọi lặp.
3. **Ghi giới hạn vào tài liệu API** để đối tác biết trước.

### 13.8. Nói về giới hạn

Kết thúc bằng một câu: *"Thiết kế này thêm một vòng mạng tới Redis cho mỗi lượt gọi, và phụ thuộc vào Redis. Nếu cần nhanh hơn nữa, em cho mỗi máy tự giữ sẵn một phần thẻ, dùng hết mới xin Redis thêm. Đổi lại, tổng số lượt có thể lố một ít, điều mà API thường chấp nhận được còn đăng nhập thì không."*

---

## 14. Đoán kết quả

### 14.1. Bao nhiêu lượt lọt qua?

Fixed window, giới hạn 100 lượt mỗi phút, phút tính theo đồng hồ. Trong 2 giây, từ 8:00:59 tới 8:01:01, một người gọi được tối đa bao nhiêu lượt?

<details>
<summary><b>Xem đáp án</b></summary>

**200.** 100 lượt trong giây cuối của phút 8:00, và 100 lượt trong giây đầu của phút 8:01. Mỗi phút một bộ đếm riêng nên cả hai đều hợp lệ.

</details>

### 14.2. Còn mấy thẻ?

Token bucket chứa 10 thẻ, rót 1 thẻ mỗi giây. Xô đang đầy. Một người gọi 10 lượt ngay lập tức, nghỉ 4 giây, gọi 6 lượt. Mấy lượt trong 6 lượt đó bị chặn?

<details>
<summary><b>Xem đáp án</b></summary>

**2 lượt.** Dùng hết 10 thẻ, 4 giây rót được 4 thẻ, nên 4 lượt qua và 2 lượt bị chặn.

</details>

### 14.3. Còn lỗi ở đâu?

```text
n = INCR rate:42
nếu n == 1 thì EXPIRE rate:42 60
nếu n > 100 thì trả 429
```

Ba dòng này được ứng dụng gửi tới Redis thành từng lệnh riêng.

<details>
<summary><b>Xem đáp án</b></summary>

`INCR` thì đúng, không ai lọt. Nhưng nếu ứng dụng chết giữa dòng 1 và dòng 2, khóa không có hạn. Bộ đếm tăng mãi, vượt 100 là người đó bị chặn **vĩnh viễn**. Đưa cả hai lệnh vào một đoạn Lua.

</details>

---

## 15. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `GET` rồi `SET` để đếm | Gọi cùng lúc là lọt hàng chục lượt. Dùng `INCR` hoặc Lua |
| 2 | `INCR` và `EXPIRE` gửi riêng | Chết ở giữa là khóa vĩnh viễn. Gộp vào Lua |
| 3 | Mỗi máy chủ tự đếm trong bộ nhớ | Giới hạn nhân lên theo số máy |
| 4 | Tin `X-Forwarded-For` của khách gửi | Bịa IP mới mỗi lần gọi. Chỉ tin phần do proxy của mình ghi |
| 5 | Giới hạn theo IP quá chặt | Chặn oan cả công ty, cả ký túc xá |
| 6 | Trả `200` hoặc `500` khi quá giới hạn | Người gọi hiểu sai. Trả `429` |
| 7 | Quên `Retry-After` | Người gọi đoán mò, thường là gọi lại ngay |
| 8 | Một bộ đếm chung cho mọi API | Tìm kiếm nhiều thì mất luôn quyền đăng nhập |
| 9 | Không nghĩ tới lúc Redis chết | Hoặc cả trang sập, hoặc mất hết giới hạn |
| 10 | Khóa cứng tài khoản sau vài lần sai | Kẻ xấu cố tình khóa tài khoản người khác |
| 11 | Bật chặn ngay mà không chạy thử | Chặn nhầm khách thật |
| 12 | Thử lại không có ngẫu nhiên | Mọi người cùng quay lại một lúc, lại quá tải |

---

## 16. Tóm tắt nhanh

> [!NOTE]
> - **Rate limiting** giới hạn số lượt của mỗi người trong một khoảng thời gian, để một người không làm hỏng việc của tất cả.
> - **Từ chối** bằng `429`, luôn kèm `Retry-After`.
> - **Khóa đếm** gồm ai và hành động gì. IP thì phải rộng rãi, và đừng tin header của khách.
> - **Fixed window:** dễ nhất, hở ở ranh giới. **Sliding log:** đúng nhất, tốn bộ nhớ. **Sliding counter:** gần đúng, rẻ.
> - **Token bucket:** cho gọi dồn vừa phải, là lựa chọn mặc định. **Leaky bucket:** dàn đều ra, Nginx có sẵn.
> - **Đếm phải liền một mạch:** `INCR` hoặc Lua, không `GET` rồi `SET`.
> - **Nhiều máy chủ** thì đếm chung ở Redis. Nghĩ trước: Redis chết thì cho qua hay chặn?
> - **Người gọi** phải chờ gấp đôi mỗi lần và **cộng ngẫu nhiên**.

**Trả lời phỏng vấn trong 30 giây:** *"Rate limiting giới hạn số lượt gọi của mỗi người dùng, API key hay IP để chống quá tải và chống dò mật khẩu. Em thường chọn token bucket vì cho phép gọi dồn một ít mà vẫn giữ mức trung bình, còn đăng nhập và OTP thì em dùng sliding window log cho chính xác. Bộ đếm đặt ở Redis để nhiều máy chủ dùng chung, viết bằng Lua để đọc và ghi liền một mạch. Quá giới hạn thì trả 429 kèm Retry-After. Redis chết thì API đọc cho qua, còn gửi OTP thì chặn."*

---

## 17. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 17.1. Dễ: Chọn khóa và cách đếm

Với mỗi việc sau, chọn khóa đếm, giới hạn hợp lý, và thuật toán:

1. Gửi mã OTP qua tin nhắn
2. API tra cứu thời tiết cho đối tác, gói miễn phí
3. Gọi sang một dịch vụ in hóa đơn cũ, nó chỉ làm được 2 hóa đơn mỗi giây
4. Đăng bình luận

<details>
<summary><b>Gợi ý</b></summary>

Hỏi ba câu: ai là người cần đếm, lố một chút có sao không, và phía sau có chịu được dồn dập không?

</details>

<details>
<summary><b>Lời giải</b></summary>

| Việc | Khóa đếm | Giới hạn | Thuật toán |
| :--- | :--- | :--- | :--- |
| 1. OTP | Số điện thoại, thêm một luật theo IP | 3 mỗi giờ | Sliding window log: ít lượt, cần đúng |
| 2. Thời tiết | API key | 60 mỗi phút, 1.000 mỗi ngày | Token bucket, cộng một quota theo ngày |
| 3. Hóa đơn | Một khóa chung cho cả hệ thống | 2 mỗi giây | Leaky bucket: xếp hàng, dàn đều |
| 4. Bình luận | Người dùng | 5 mỗi phút | Fixed window là đủ |

Con số của bạn khác cũng không sao, miễn giải thích được vì sao.

</details>

### 17.2. Vừa: Báo số giây phải chờ

Đoạn `fixed.lua` ở mục 4 chỉ trả về 1 hoặc 0. Sửa lại để khi bị chặn thì trả về **số giây phải chờ**, còn khi được qua thì trả về 0. Thử với giới hạn 2 lượt mỗi 60 giây, gọi ở giây 100, 100, 100 và 118.

<details>
<summary><b>Gợi ý</b></summary>

Cửa sổ hiện tại bắt đầu từ giây nào, kết thúc ở giây nào? Phép chia lấy dư `%` cho biết đã đi được bao nhiêu giây trong cửa sổ.

</details>

<details>
<summary><b>Lời giải</b></summary>

```bash
cat > fixed_wait.lua <<'LUA'
local limit, window, now = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
local key = KEYS[1] .. ':' .. math.floor(now / window)
local n = redis.call('INCR', key)
if n == 1 then redis.call('EXPIRE', key, window * 2) end
if n <= limit then return 0 end
return window - now % window                     -- còn bao nhiêu giây tới cửa sổ mới
LUA
for t in 100 100 100 118; do echo "giây $t: chờ $(redis-cli --eval fixed_wait.lua rate:bt , 2 60 $t)"; done
```

**Kết quả:**

```text
giây 100: chờ 0
giây 100: chờ 0
giây 100: chờ 20
giây 118: chờ 2
```

Giây 100 nằm trong cửa sổ từ 60 tới 120, nên còn 20 giây. Giây 118 thì chỉ còn 2 giây. Con số này đưa thẳng vào header `Retry-After`.

</details>

### 17.3. Khó: Hai gói cước

API của bạn có gói **miễn phí** (10 lượt mỗi phút, không cho dồn quá 10) và gói **trả tiền** (600 lượt mỗi phút, dồn tối đa 100). Ngoài ra có loại lượt gọi "nặng" (xuất báo cáo) tốn bằng **5 lượt** thường. Dùng một đoạn Lua cho cả ba yêu cầu.

<details>
<summary><b>Gợi ý</b></summary>

Token bucket có hai con số tách riêng: sức chứa và tốc độ rót. Còn lượt nặng thì sao không lấy nhiều thẻ một lúc?

</details>

<details>
<summary><b>Lời giải</b></summary>

```bash
cat > plan_bucket.lua <<'LUA'
-- ARGV: sức chứa, số thẻ rót mỗi phút, bây giờ (giây), lượt này tốn mấy thẻ
local capacity, per_minute, now, cost = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3]), tonumber(ARGV[4])
local saved = redis.call('HMGET', KEYS[1], 'tokens', 'at')
local tokens, at = tonumber(saved[1]) or capacity, tonumber(saved[2]) or now
tokens = math.min(capacity, tokens + (now - at) * per_minute / 60)
local allowed = tokens >= cost
if allowed then tokens = tokens - cost end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'at', now)
redis.call('EXPIRE', KEYS[1], math.ceil(capacity * 60 / per_minute) * 2)
if allowed then return 'cho qua, con ' .. tokens .. ' the' end
return 'chan, cho ' .. math.ceil((cost - tokens) * 60 / per_minute) .. ' giay'
LUA
call() { redis-cli --eval plan_bucket.lua "$1" , $2 $3 $4 $5; }
echo "miễn phí, báo cáo:        $(call plan:free 10 10 0 5)"
echo "miễn phí, báo cáo:        $(call plan:free 10 10 0 5)"
echo "miễn phí, lượt thường:    $(call plan:free 10 10 0 1)"
echo "miễn phí, 6 giây sau:     $(call plan:free 10 10 6 1)"
echo "trả tiền, báo cáo:        $(call plan:paid 100 600 0 5)"
```

**Kết quả:**

```text
miễn phí, báo cáo:        cho qua, con 5 the
miễn phí, báo cáo:        cho qua, con 0 the
miễn phí, lượt thường:    chan, cho 6 giay
miễn phí, 6 giây sau:     cho qua, con 0 the
trả tiền, báo cáo:        cho qua, con 95 the
```

- Hai gói chỉ khác nhau ở **tham số** truyền vào. Lên gói là có hiệu lực ngay, không đổi dòng code nào.
- Lượt nặng lấy 5 thẻ. Hai lần xuất báo cáo là hết 10 thẻ của gói miễn phí.
- Số giây phải chờ tính từ số thẻ còn thiếu, vì gói miễn phí 6 giây mới có một thẻ.

</details>

---

## 18. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Rate limiting là gì?</summary>

Là giới hạn số lượt một người được làm một việc trong một khoảng thời gian. Quá thì từ chối và báo khi nào làm tiếp được.

</details>

<details>
<summary><b>Câu 2:</b> Kể ba lý do cần rate limiting.</summary>

Chống một người làm quá tải cả hệ thống, chống dò mật khẩu và OTP, và tránh tốn tiền cho những việc như gửi tin nhắn.

</details>

<details>
<summary><b>Câu 3:</b> Quá giới hạn thì trả mã HTTP nào?</summary>

`429 Too Many Requests`, kèm header `Retry-After`.

</details>

<details>
<summary><b>Câu 4:</b> Header <code>Retry-After</code> để làm gì?</summary>

Báo cho người gọi biết bao nhiêu giây nữa hãy quay lại, để họ không gọi lại ngay.

</details>

<details>
<summary><b>Câu 5:</b> Rate limiting khác load shedding ở chỗ nào?</summary>

Rate limiting xét từng người gọi có quá nhanh không. Load shedding xét cả hệ thống có quá tải không, rồi bỏ bớt việc bất kể của ai.

</details>

<details>
<summary><b>Câu 6:</b> Rate limiting trong ứng dụng có chống được DDoS không?</summary>

Không. Khi số lượt gọi quá lớn, chỉ riêng việc nhận và từ chối cũng đủ nghẽn. Phải chặn từ CDN.

</details>

### Đếm theo ai

<details>
<summary><b>Câu 7:</b> Có thể đếm theo những gì?</summary>

Mã người dùng, API key, địa chỉ IP, số điện thoại hoặc email, và cả hệ thống nói chung.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao giới hạn theo IP không nên quá chặt?</summary>

Nhiều người có thể dùng chung một IP, như cả công ty hay cả ký túc xá.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không được tin <code>X-Forwarded-For</code> do khách gửi?</summary>

Ai cũng tự viết được header đó. Mỗi lần bịa một IP mới là có một bộ đếm mới.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao nên ghép tên hành động vào khóa đếm?</summary>

Để mỗi việc có giới hạn riêng. Tìm kiếm nhiều không nên làm mất quyền đăng nhập.

</details>

### Thuật toán

<details>
<summary><b>Câu 11:</b> Fixed window đếm thế nào?</summary>

Chia thời gian thành từng khoảng cố định, mỗi khoảng một bộ đếm, sang khoảng mới thì đếm lại từ 0.

</details>

<details>
<summary><b>Câu 12:</b> Điểm yếu của fixed window là gì?</summary>

Dồn lượt vào cuối cửa sổ trước và đầu cửa sổ sau thì qua được gấp đôi giới hạn trong thời gian rất ngắn.

</details>

<details>
<summary><b>Câu 13:</b> Sliding window log hoạt động ra sao?</summary>

Ghi giờ của từng lượt gọi, bỏ những lượt đã quá cũ, rồi đếm số lượt còn lại.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao sliding window log tốn bộ nhớ?</summary>

Phải nhớ từng lượt một. Giới hạn càng lớn thì nhật ký của mỗi người càng dài.

</details>

<details>
<summary><b>Câu 15:</b> Sliding window counter ước lượng bằng công thức nào?</summary>

Số lượt của cửa sổ trước nhân với phần còn nằm trong 60 giây vừa qua, cộng với số lượt của cửa sổ này.

</details>

<details>
<summary><b>Câu 16:</b> Token bucket hoạt động ra sao?</summary>

Mỗi người có một xô thẻ được rót đều đặn tới khi đầy. Mỗi lượt gọi lấy một thẻ, hết thẻ thì bị từ chối.

</details>

<details>
<summary><b>Câu 17:</b> Hai con số của token bucket là gì?</summary>

Sức chứa cho biết được gọi dồn bao nhiêu, và tốc độ rót cho biết mức trung bình về lâu dài.

</details>

<details>
<summary><b>Câu 18:</b> Token bucket có cần một công việc chạy nền để rót thẻ không?</summary>

Không. Chỉ cần nhớ số thẻ và giờ của lần trước, khi có lượt gọi mới thì tính bù.

</details>

<details>
<summary><b>Câu 19:</b> Leaky bucket khác token bucket ở chỗ nào?</summary>

Leaky bucket cho các lượt ra đều đặn từng cái một. Token bucket cho phép xử lý dồn nhiều lượt cùng lúc.

</details>

<details>
<summary><b>Câu 20:</b> <code>burst</code> và <code>nodelay</code> trong <code>limit_req</code> của Nginx làm gì?</summary>

`burst` cho phép một số lượt vượt mức được xếp hàng. Thêm `nodelay` thì những lượt đó được xử lý ngay thay vì chờ.

</details>

<details>
<summary><b>Câu 21:</b> API nói chung thì nên chọn thuật toán nào trước?</summary>

Token bucket: tốn ít bộ nhớ, cho gọi dồn vừa phải mà vẫn giữ được mức trung bình.

</details>

### Cài đặt

<details>
<summary><b>Câu 22:</b> Vì sao <code>GET</code> rồi <code>SET</code> để đếm là sai?</summary>

Nhiều lượt gọi cùng lúc cùng đọc một con số cũ, nên cùng được cho qua.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao <code>INCR</code> và <code>EXPIRE</code> nên nằm trong một đoạn Lua?</summary>

Nếu ứng dụng chết giữa hai lệnh thì bộ đếm không có hạn, và người đó bị chặn mãi mãi.

</details>

<details>
<summary><b>Câu 24:</b> Mỗi máy chủ tự đếm trong bộ nhớ thì sai thế nào?</summary>

Có bao nhiêu máy thì giới hạn thật nhân lên bấy nhiêu lần.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao nên lấy giờ của Redis thay vì giờ của ứng dụng?</summary>

Đồng hồ các máy chủ có thể lệch nhau. Dùng giờ của Redis thì mọi máy tính theo một đồng hồ.

</details>

<details>
<summary><b>Câu 26:</b> Kiểm tra nhiều luật một lúc thì phải chú ý gì?</summary>

Kiểm tra hết mọi luật trước, đạt cả rồi mới cộng. Nếu không, lượt bị chặn vẫn ăn mất phần của luật khác.

</details>

### Vận hành

<details>
<summary><b>Câu 27:</b> Fail open và fail closed là gì?</summary>

Khi bộ đếm hỏng, fail open là cho qua hết, fail closed là chặn hết.

</details>

<details>
<summary><b>Câu 28:</b> Việc nào nên fail closed?</summary>

Những việc bị lợi dụng thì thiệt hại lớn, như gửi OTP hay rút tiền.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao khi thử lại phải cộng thêm thời gian ngẫu nhiên?</summary>

Những người bị từ chối cùng lúc sẽ hẹn quay lại cùng lúc. Cộng ngẫu nhiên thì họ tản ra.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao không nên khóa cứng tài khoản sau vài lần nhập sai?</summary>

Kẻ xấu có thể cố tình nhập sai để khóa tài khoản của người khác. Nên bắt chờ một lúc hoặc hỏi thêm một bước.

</details>

---

| [« Bài 2: Caching](./02-caching.md) | [Về đầu trang](#bài-3-mỗi-người-một-lượt-vừa-phải-rate-limiting) | [Phần DevOps: Docker »](../devops/docker/01-overview.md) |
| :--- | :---: | ---: |
