# Bài 2: Gọi API bằng HttpClient (HTTP Client)

> **Java Core · Lập trình mạng · Bài 2/2**
>
> Ứng dụng của bạn cần tính phí giao hàng, gửi tin nhắn, thu tiền qua ví điện tử, hỏi thời tiết. Tất cả đều là **gọi API của người khác** qua HTTP. Java có sẵn `HttpClient` từ phiên bản 11, không cần thư viện nào. Gọi được thì dễ. Gọi cho **đúng khi bên kia chậm, lỗi, hoặc chết** mới là phần đáng học, và là phần phỏng vấn hay hỏi.

**Sau bài này bạn sẽ nắm được:**

- [x] Gửi `GET`, `POST` với JSON và header
- [x] Hiểu vì sao mã 404, 500 không ném exception
- [x] Đặt timeout, gọi song song bằng `sendAsync`
- [x] Thử lại đúng cách, và biết khi nào **không được** thử lại
- [x] Ghép URL an toàn với tiếng Việt và ký tự đặc biệt

**Bản đồ bài học:**

```mermaid
mindmap
  root((HttpClient))
    Ba lớp
      HttpClient
      HttpRequest
      HttpResponse
    Gửi
      GET
      POST JSON
      Header
    Nhận
      statusCode
      BodyHandlers
      Jackson
    Song song
      sendAsync
      CompletableFuture
    Khi bên kia có vấn đề
      Timeout
      Thử lại
      Idempotency key
      Phương án dự phòng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **gọi shipper đi lấy hàng**: viết phiếu, giao cho anh shipper, anh mang về một gói hàng kèm tờ trạng thái.
> 2. Khi dạy, bật máy chủ thử ở mục 1 rồi cho học sinh **cố tình làm hỏng**: tắt máy chủ, gọi sai đường dẫn, bắt nó ngủ 5 giây. Xem mỗi lần chương trình phản ứng ra sao.
> 3. Với mỗi lời gọi ra ngoài, tự hỏi ba câu: chờ tối đa bao lâu? hỏng thì làm gì? gọi hai lần có sao không?

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Socket](./01-sockets.md), [HTTP và JSON](../../spring-boot/basics/06-http-and-rest.md), [CompletableFuture](../multithreading/07-completable-future.md).
>
> **Cách chạy thử code:** lưu lớp `FakeApi` ở mục 1 thành `FakeApi.java`, đặt cùng folder với `Main.java`. Mọi ví dụ gọi vào máy chủ thử này nên không cần internet, và đã được chạy thật bằng JDK 21. Ví dụ ở mục 2.3 và mục 7 cần thêm thư viện Jackson.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Máy chủ để thử](#1-máy-chủ-để-thử)
2. [Gửi và nhận](#2-gửi-và-nhận)
3. [Timeout](#3-timeout)
4. [Gọi song song](#4-gọi-song-song)
5. [Thử lại](#5-thử-lại)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Ví dụ tổng hợp: CatalogClient](#7-ví-dụ-tổng-hợp-catalogclient)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm bánh của cô Tư lấy hàng từ nhiều nơi. Cô không tự đi, mà nhờ **anh shipper**.

Cô viết **phiếu**: đi đâu, lấy gì, ghi chú gì. Anh đi, mang về **gói hàng** kèm **tờ trạng thái**: *"200: đủ hàng"*, *"404: không có món này"*, *"500: kho bên đó đang cháy"*. Dù là tờ nào thì anh **vẫn về tới nơi**, chuyến đi vẫn thành công. Đọc tờ giấy là việc của cô.

Dần dần cô có thêm luật:

- **Chờ tối đa ba mươi phút.** Không về thì coi như hủy, bán món khác. Trước đây có hôm cô đứng ngóng cả buổi, khách đứng đầy tiệm.
- Cần lấy hàng ở năm nơi thì gọi **năm anh cùng lúc**, không đợi anh này về mới gọi anh kia.
- Kho báo *"bận, quay lại sau"* thì chờ một chút rồi gọi lại, mỗi lần chờ **lâu hơn**. Gọi dồn dập chỉ làm kho bận thêm.
- Có lần anh shipper mang tiền đi trả, trên đường về **mất điện thoại**. Đã trả chưa? Cô không biết. Cô nhờ anh khác đi trả lại, thành ra trả hai lần. Từ đó phiếu trả tiền nào cũng ghi **mã số**: kho thấy mã trùng thì không thu nữa.

Đối chiếu sang Java:

- Anh shipper là **`HttpClient`**. Phiếu là **`HttpRequest`**. Gói hàng là **`HttpResponse`**.
- Ba mươi phút là **timeout**. Năm anh cùng lúc là **`sendAsync`**.
- Mã số trên phiếu là **idempotency key**.

![Cô chủ tiệm đưa phiếu cho shipper, shipper mang về gói hàng kèm tờ trạng thái](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/networking/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`HttpClient`** | Người gửi. Tạo một lần, dùng mãi | Đội shipper |
| **`HttpRequest`** | Yêu cầu: địa chỉ, phương thức, header, thân | Phiếu lấy hàng |
| **`HttpResponse<T>`** | Phản hồi: mã trạng thái, header, thân kiểu `T` | Gói hàng và tờ trạng thái |
| **`BodyHandler`** | Cách biến byte nhận về thành `String`, file, luồng | Cách mở gói hàng |
| **Status code** | Kết quả: 2xx tốt, 4xx lỗi phía mình, 5xx lỗi phía họ | Tờ trạng thái |
| **Backoff** | Mỗi lần thử lại chờ lâu hơn lần trước | "Lát quay lại" |
| **Idempotent** | Gọi nhiều lần cũng như một lần | Bấm nút gọi thang máy |
| **Fallback** | Phương án khi bên kia không trả lời được | Bán món khác |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 3 | Gọi được một API, có timeout |
| **Lần hai** | 2.3, 4, 5, 7 | Viết một lớp gọi API dùng được trong dự án |
| **Khi ôn phỏng vấn** | 5.2, 6 | Trả lời câu hỏi về retry, idempotency, HTTP/2 |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Máy chủ để thử

Java có sẵn một máy chủ HTTP nhỏ (`com.sun.net.httpserver`), rất tiện để thử. Lưu file này lại, các ví dụ sau đều dùng nó:

```java
import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpServer;
import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.charset.StandardCharsets;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

public class FakeApi implements AutoCloseable {
    private final HttpServer server = HttpServer.create(new InetSocketAddress("localhost", 0), 0);
    private final AtomicInteger flakyCalls = new AtomicInteger();
    private final Set<String> paidKeys = ConcurrentHashMap.newKeySet();
    public final AtomicInteger charged = new AtomicInteger();         // số lần thật sự trừ tiền

    public FakeApi() throws IOException {
        server.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
        server.createContext("/products/1", ex -> reply(ex, 200, "{\"id\":1,\"name\":\"Phở\",\"price\":55000}"));
        server.createContext("/products", ex -> {
            if (ex.getRequestMethod().equals("POST")) {
                String body = new String(ex.getRequestBody().readAllBytes(), StandardCharsets.UTF_8);
                ex.getResponseHeaders().add("Location", "/products/2");
                reply(ex, 201, "{\"id\":2,\"received\":" + body + "}");
            } else {
                reply(ex, 404, "{\"error\":\"not found\"}");
            }
        });
        server.createContext("/echo", ex -> reply(ex, 200, ex.getRequestURI().getRawQuery() + " | " + ex.getRequestHeaders().getFirst("X-Token")));
        server.createContext("/slow", ex -> {
            pause(500);
            reply(ex, 200, "finally");
        });
        server.createContext("/flaky", ex -> reply(ex, flakyCalls.incrementAndGet() % 3 == 0 ? 200 : 503, "call " + flakyCalls.get()));
        server.createContext("/pay", ex -> {
            String key = ex.getRequestHeaders().getFirst("Idempotency-Key");
            if (key == null || paidKeys.add(key)) {                   // mã mới (hoặc không có mã): trừ tiền
                charged.incrementAndGet();
            }
            reply(ex, 200, "paid");
        });
        server.createContext("/old", ex -> {
            ex.getResponseHeaders().add("Location", "/products/1");
            reply(ex, 302, "");
        });
        server.start();
    }

    public String url(String path) {
        return "http://localhost:" + server.getAddress().getPort() + path;
    }

    private static void reply(HttpExchange ex, int status, String body) throws IOException {
        byte[] data = body.getBytes(StandardCharsets.UTF_8);
        ex.getResponseHeaders().add("Content-Type", "application/json; charset=utf-8");
        ex.sendResponseHeaders(status, data.length == 0 ? -1 : data.length);
        if (data.length > 0) {
            ex.getResponseBody().write(data);
        }
        ex.close();
    }

    private static void pause(long ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    @Override
    public void close() {
        server.stop(0);
    }
}
```

---

## 2. Gửi và nhận

### 2.1. GET, và chuyện mã 404 không ném lỗi

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class Main {
    static final HttpClient CLIENT = HttpClient.newHttpClient();              // một cái cho cả chương trình

    public static void main(String[] args) throws Exception {
        try (FakeApi api = new FakeApi()) {
            for (String path : new String[]{"/products/1", "/products/99"}) {
                HttpRequest request = HttpRequest.newBuilder(URI.create(api.url(path))).build();       // mặc định là GET
                HttpResponse<String> response = CLIENT.send(request, HttpResponse.BodyHandlers.ofString());
                System.out.println(response.statusCode() + " " + response.headers().firstValue("content-type").orElse("?"));
                System.out.println("  " + response.body());
            }
        }
    }
}
```

**Kết quả:**

```text
200 application/json; charset=utf-8
  {"id":1,"name":"Phở","price":55000}
404 application/json; charset=utf-8
  {"error":"not found"}
```

![HttpClient gửi HttpRequest đi, nhận HttpResponse về, mã trạng thái nằm trong đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/networking/02-flow.png)

`404` **không** ném exception. Với `HttpClient`, có phản hồi về là chuyến đi thành công. `IOException` chỉ xảy ra khi **không có phản hồi nào**: máy chủ chết, mất mạng, hết giờ. Vì vậy bạn luôn phải tự kiểm tra `statusCode()`.

> [!WARNING]
> Quên kiểm tra mã trạng thái là lỗi hay gặp nhất: chương trình cầm trang báo lỗi HTML đem đi đọc như JSON, và bạn thấy một lỗi khó hiểu ở tận bộ đọc JSON.

### 2.2. POST JSON, thêm header, ghép URL

```java
import java.net.URI;
import java.net.URLEncoder;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.charset.StandardCharsets;

public class Main {
    public static void main(String[] args) throws Exception {
        HttpClient client = HttpClient.newHttpClient();
        try (FakeApi api = new FakeApi()) {
            HttpRequest post = HttpRequest.newBuilder(URI.create(api.url("/products")))
                    .header("Content-Type", "application/json")
                    .POST(HttpRequest.BodyPublishers.ofString("{\"name\":\"Bún chả\"}"))
                    .build();
            HttpResponse<String> created = client.send(post, HttpResponse.BodyHandlers.ofString());
            System.out.println(created.statusCode() + " " + created.headers().firstValue("Location").orElse("") + " " + created.body());

            String keyword = "phở & trà";                                        // có dấu cách và dấu &
            String query = "q=" + URLEncoder.encode(keyword, StandardCharsets.UTF_8) + "&page=1";
            System.out.println(query);
            HttpRequest get = HttpRequest.newBuilder(URI.create(api.url("/echo?" + query))).header("X-Token", "abc").build();
            System.out.println(client.send(get, HttpResponse.BodyHandlers.ofString()).body());

            try {
                URI.create(api.url("/echo?q=" + keyword));                       // quên mã hóa
            } catch (IllegalArgumentException e) {
                System.out.println("illegal character in URL");
            }
        }
    }
}
```

**Kết quả:**

```text
201 /products/2 {"id":2,"received":{"name":"Bún chả"}}
q=ph%E1%BB%9F+%26+tr%C3%A0&page=1
q=ph%E1%BB%9F+%26+tr%C3%A0&page=1 | abc
illegal character in URL
```

- **Mọi** giá trị ghép vào URL phải đi qua `URLEncoder`. Dấu `&` không mã hóa sẽ bị hiểu là "hết tham số này, sang tham số khác".
- Token, mật khẩu đặt trong **header**, không đặt trong URL. URL bị ghi lại ở khắp nơi: nhật ký máy chủ, lịch sử trình duyệt.

### 2.3. JSON thành đối tượng

```java
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class Main {
    record Product(int id, String name, int price) { }

    static final ObjectMapper JSON = new ObjectMapper()
            .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);     // họ thêm trường mới thì mình không vỡ

    public static void main(String[] args) throws Exception {
        try (FakeApi api = new FakeApi()) {
            HttpResponse<String> r = HttpClient.newHttpClient().send(
                    HttpRequest.newBuilder(URI.create(api.url("/products/1"))).build(), HttpResponse.BodyHandlers.ofString());
            Product p = JSON.readValue(r.body(), Product.class);
            System.out.println(p + " " + JSON.writeValueAsString(p));
        }
    }
}
```

**Kết quả:**

```text
Product[id=1, name=Phở, price=55000] {"id":1,"name":"Phở","price":55000}
```

Đừng tự cắt chuỗi JSON bằng `split` hay biểu thức chính quy. `HttpClient` lo phần chở hàng, **Jackson** lo phần mở gói.

---

## 3. Timeout

```java
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.net.http.HttpTimeoutException;
import java.time.Duration;

public class Main {
    static final HttpClient CLIENT = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(2))                               // nối tới máy chủ
            .build();

    static String call(String url) throws InterruptedException {
        HttpRequest request = HttpRequest.newBuilder(URI.create(url))
                .timeout(Duration.ofMillis(200))                                 // chờ phản hồi
                .build();
        try {
            return CLIENT.send(request, HttpResponse.BodyHandlers.ofString()).body();
        } catch (HttpTimeoutException e) {                                       // con của IOException: bắt trước
            return "too slow";
        } catch (IOException e) {
            return "cannot reach: " + e.getClass().getSimpleName();
        }
    }

    public static void main(String[] args) throws Exception {
        String dead;
        try (FakeApi api = new FakeApi()) {
            System.out.println(call(api.url("/products/1")).length() > 0);
            System.out.println(call(api.url("/slow")));
            dead = api.url("/products/1");
        }
        System.out.println(call(dead));                                          // máy chủ đã tắt
    }
}
```

**Kết quả:**

```text
true
too slow
cannot reach: ConnectException
```

Mặc định **không có** timeout nào: bên kia treo thì luồng của bạn treo theo. Hai trăm khách là hai trăm luồng Tomcat cùng đứng chờ, và cả ứng dụng của bạn chết theo một API mà bạn không quản lý. Chọn con số dựa trên thời gian phản hồi bình thường, rồi nhân lên vài lần, đừng để 60 giây.

---

## 4. Gọi song song

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.stream.IntStream;

public class Main {
    public static void main(String[] args) throws Exception {
        HttpClient client = HttpClient.newHttpClient();
        try (FakeApi api = new FakeApi()) {
            HttpRequest slow = HttpRequest.newBuilder(URI.create(api.url("/slow"))).timeout(Duration.ofSeconds(5)).build();   // 500 ms
            client.send(slow, HttpResponse.BodyHandlers.discarding());           // lần đầu để khởi động, không tính

            long t = System.nanoTime();
            for (int i = 0; i < 4; i++) {
                client.send(slow, HttpResponse.BodyHandlers.ofString());
            }
            System.out.println("one by one: about " + round(System.nanoTime() - t) + " ms");

            t = System.nanoTime();
            List<CompletableFuture<String>> futures = IntStream.range(0, 4)
                    .mapToObj(i -> client.sendAsync(slow, HttpResponse.BodyHandlers.ofString())
                            .thenApply(HttpResponse::body)
                            .exceptionally(e -> "default"))                      // một cái hỏng không kéo theo cả nhóm
                    .toList();
            List<String> bodies = futures.stream().map(CompletableFuture::join).toList();
            System.out.println("in parallel: about " + round(System.nanoTime() - t) + " ms, " + bodies);
        }
    }

    static long round(long nanos) {
        return Math.round(nanos / 1_000_000 / 500.0) * 500;                      // làm tròn tới 500 ms
    }
}
```

**Kết quả:**

```text
one by one: about 2000 ms
in parallel: about 500 ms, [finally, finally, finally, finally]
```

![Gọi lần lượt bốn API mất hai giây, gọi cùng lúc chỉ mất bằng cái chậm nhất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/networking/02-parallel.png)

`sendAsync` trả về [`CompletableFuture`](../multithreading/07-completable-future.md) ngay lập tức. Với Java 21 còn một cách nữa: gọi `send` bình thường trong từng [luồng ảo](../multithreading/09-virtual-threads.md), code dễ đọc hơn.

Đừng gọi một nghìn cái cùng lúc vào API của người khác. Họ sẽ chặn bạn bằng mã **429 Too Many Requests**. Dùng `Semaphore` để giới hạn.

---

## 5. Thử lại

### 5.1. Thử lại có chờ

```java
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.concurrent.ThreadLocalRandom;

public class Main {
    static final HttpClient CLIENT = HttpClient.newHttpClient();

    static HttpResponse<String> sendWithRetry(HttpRequest request, int maxAttempts) throws IOException, InterruptedException {
        long wait = 50;
        for (int attempt = 1; ; attempt++) {
            String problem;
            try {
                HttpResponse<String> r = CLIENT.send(request, HttpResponse.BodyHandlers.ofString());
                boolean temporary = r.statusCode() == 429 || r.statusCode() >= 500;
                if (!temporary || attempt == maxAttempts) {
                    return r;                                                    // 2xx, 4xx: thử lại cũng vô ích
                }
                problem = "status " + r.statusCode();
            } catch (IOException e) {
                if (attempt == maxAttempts) {
                    throw e;
                }
                problem = e.getClass().getSimpleName();
            }
            System.out.println("attempt " + attempt + ": " + problem);
            Thread.sleep(wait + ThreadLocalRandom.current().nextLong(wait / 2));  // cộng chút ngẫu nhiên
            wait *= 2;                                                           // lần sau chờ gấp đôi
        }
    }

    public static void main(String[] args) throws Exception {
        try (FakeApi api = new FakeApi()) {
            HttpRequest flaky = HttpRequest.newBuilder(URI.create(api.url("/flaky"))).timeout(Duration.ofSeconds(1)).build();
            HttpResponse<String> r = sendWithRetry(flaky, 4);
            System.out.println(r.statusCode() + " " + r.body());
            HttpRequest missing = HttpRequest.newBuilder(URI.create(api.url("/products/99"))).build();
            System.out.println(sendWithRetry(missing, 4).statusCode() + " without retry");
        }
    }
}
```

**Kết quả:**

```text
attempt 1: status 503
attempt 2: status 503
200 call 3
404 without retry
```

| Kết quả | Thử lại? | Vì sao |
| :--- | :---: | :--- |
| 2xx | Không | Xong rồi |
| 400, 401, 403, 404, 422 | Không | Lỗi phía mình. Gửi lại y vậy thì vẫn sai y vậy |
| 429 | Có, sau khi chờ | Xem header `Retry-After` nếu có |
| 500, 502, 503, 504 | Có, vài lần | Có thể chỉ trục trặc tạm thời |
| Timeout, mất kết nối | **Tùy** | Xem mục 5.2 |

Cộng thêm chút **ngẫu nhiên** (jitter) để một nghìn máy khách không cùng gọi lại đúng một thời điểm và đánh sập máy chủ lần nữa.

### 5.2. Khi nào không được thử lại?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Hết giờ chờ **không** có nghĩa là bên kia chưa làm. Có thể tiền đã trừ, chỉ là câu trả lời bị lạc.

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.UUID;

public class Main {
    static final HttpClient CLIENT = HttpClient.newHttpClient();

    static void pay(FakeApi api, String key) throws Exception {
        HttpRequest.Builder b = HttpRequest.newBuilder(URI.create(api.url("/pay"))).POST(HttpRequest.BodyPublishers.noBody());
        if (key != null) {
            b.header("Idempotency-Key", key);
        }
        CLIENT.send(b.build(), HttpResponse.BodyHandlers.discarding());
    }

    public static void main(String[] args) throws Exception {
        try (FakeApi api = new FakeApi()) {
            pay(api, null);
            pay(api, null);                                      // tưởng lần đầu hỏng nên gửi lại
            System.out.println("without key: charged " + api.charged.getAndSet(0) + " times");

            String key = UUID.randomUUID().toString();           // một đơn hàng, một mã, dùng lại khi thử lại
            pay(api, key);
            pay(api, key);
            System.out.println("with key:    charged " + api.charged.get() + " time");
        }
    }
}
```

**Kết quả:**

```text
without key: charged 2 times
with key:    charged 1 time
```

![Câu trả lời bị lạc, thử lại không có mã thì trừ tiền hai lần, có mã thì máy chủ nhận ra](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/networking/02-idempotency.png)

`GET`, `PUT`, `DELETE` theo đúng thiết kế là **idempotent**, gọi lại được. `POST` thì không, trừ khi có **idempotency key** mà bên kia hỗ trợ. Mã phải tạo **một lần cho mỗi việc**, tạo mới ở mỗi lần thử là vô nghĩa.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Có nên tạo HttpClient mới cho mỗi lời gọi không?

Không. Mỗi `HttpClient` có sẵn bể kết nối và luồng riêng. Tạo **một cái** rồi dùng chung cho cả ứng dụng, nó an toàn với nhiều luồng. Tạo mới liên tục thì mất hết lợi ích giữ kết nối, và tốn luồng.

### 6.2. Chuyển hướng (301, 302) có tự đi theo không?

Mặc định là **không**. Bật bằng `followRedirects(HttpClient.Redirect.NORMAL)`.

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class Main {
    public static void main(String[] args) throws Exception {
        try (FakeApi api = new FakeApi()) {
            HttpRequest request = HttpRequest.newBuilder(URI.create(api.url("/old"))).build();
            HttpClient strict = HttpClient.newHttpClient();
            HttpClient follow = HttpClient.newBuilder().followRedirects(HttpClient.Redirect.NORMAL).build();
            System.out.println(strict.send(request, HttpResponse.BodyHandlers.ofString()).statusCode());
            HttpResponse<String> r = follow.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println(r.statusCode() + " " + r.uri().getPath());
        }
    }
}
```

**Kết quả:**

```text
302
200 /products/1
```

### 6.3. HTTP/1.1, HTTP/2, HTTP/3 khác nhau thế nào?

HTTP/1.1 mỗi kết nối phục vụ một yêu cầu tại một lúc. **HTTP/2** cho nhiều yêu cầu chạy xen kẽ trên một kết nối. **HTTP/3** chạy trên QUIC (UDP), đỡ khựng khi mạng rớt gói. `HttpClient` tự chọn giữa HTTP/2 và HTTP/1.1. HTTP/3 có từ JDK 26, phải tự bật.

### 6.4. HttpURLConnection, RestTemplate, RestClient, WebClient, OpenFeign là gì?

`HttpURLConnection` là lớp cũ của Java, khó dùng. Trong Spring: `RestTemplate` (cũ, vẫn gặp nhiều), **`RestClient`** (từ Spring Boot 3.2, nên dùng), `WebClient` (kiểu bất đồng bộ), và OpenFeign (chỉ viết interface). Bên dưới chúng có thể dùng chính `HttpClient` của Java. Xem [bài gọi API ngoài trong Spring Boot](../../spring-boot/advanced/09-files-email-and-external-apis.md).

### 6.5. Tải file lớn về thì sao?

Đừng dùng `ofString()`, cả file sẽ nằm trong bộ nhớ. Dùng `BodyHandlers.ofFile(path)` ghi thẳng xuống đĩa, hoặc `ofLines()`, `ofInputStream()` để đọc dần.

### 6.6. PKIX path building failed là lỗi gì?

Java không tin chứng chỉ HTTPS của máy chủ: chứng chỉ tự ký, hết hạn, hoặc thiếu chứng chỉ trung gian. Cách đúng là sửa chứng chỉ hoặc thêm nó vào truststore. **Đừng** chép đoạn code "tin mọi chứng chỉ" trên mạng: nó tắt luôn lớp bảo vệ của HTTPS.

---

## 7. Ví dụ tổng hợp: CatalogClient

Một lớp gọi API đủ dùng cho dự án: timeout, thử lại, đọc JSON, phân biệt loại lỗi, nhớ kết quả gần nhất và phương án dự phòng.

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;

record Product(int id, String name, int price) { }

class RemoteException extends RuntimeException {
    RemoteException(String message, Throwable cause) {
        super(message, cause);
    }
}

class CatalogClient {
    private static final int MAX_ATTEMPTS = 3;
    private final HttpClient http = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(1)).build();
    private final ObjectMapper json = new ObjectMapper();
    private final Map<Integer, Product> lastKnown = new ConcurrentHashMap<>();
    private final String baseUrl;

    CatalogClient(String baseUrl) {
        this.baseUrl = baseUrl;
    }

    /** Rỗng: không có sản phẩm này. RemoteException: không hỏi được, và cũng không có bản cũ. */
    Optional<Product> find(int id) {
        try {
            Optional<Product> found = fetch("/products/" + id);
            found.ifPresent(p -> lastKnown.put(id, p));
            return found;
        } catch (RemoteException e) {
            Product old = lastKnown.get(id);
            if (old == null) {
                throw e;
            }
            System.out.println("[warn] " + e.getMessage() + ", using last known value");
            return Optional.of(old);
        }
    }

    private Optional<Product> fetch(String path) {
        HttpRequest request = HttpRequest.newBuilder(URI.create(baseUrl + path)).timeout(Duration.ofSeconds(2)).build();
        IOException last = null;
        for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
            try {
                HttpResponse<String> r = http.send(request, HttpResponse.BodyHandlers.ofString());
                if (r.statusCode() == 200) {
                    return Optional.of(json.readValue(r.body(), Product.class));
                }
                if (r.statusCode() == 404) {
                    return Optional.empty();                                  // câu trả lời hợp lệ, không phải lỗi
                }
                if (r.statusCode() < 500) {
                    throw new RemoteException("catalog rejected request: " + r.statusCode(), null);
                }
                last = new IOException("status " + r.statusCode());
            } catch (IOException e) {
                last = e;
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();                           // giữ lại tín hiệu ngắt
                throw new RemoteException("interrupted", e);
            }
            pause(50L * attempt);
        }
        throw new RemoteException("catalog unavailable after " + MAX_ATTEMPTS + " attempts", last);
    }

    private static void pause(long ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        CatalogClient client;
        try (FakeApi api = new FakeApi()) {
            client = new CatalogClient(api.url(""));
            System.out.println(client.find(1));
            System.out.println(client.find(99));
        }                                                                     // API chết từ đây
        System.out.println(client.find(1));
        try {
            client.find(2);
        } catch (RemoteException e) {
            System.out.println(e.getMessage() + " | " + e.getCause().getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
Optional[Product[id=1, name=Phở, price=55000]]
Optional.empty
[warn] catalog unavailable after 3 attempts, using last known value
Optional[Product[id=1, name=Phở, price=55000]]
catalog unavailable after 3 attempts | ConnectException
```

Lớp này trả lời đủ ba câu hỏi đầu bài: chờ tối đa bao lâu (2 giây, 3 lần), hỏng thì làm gì (dùng bản cũ, không có thì báo lỗi rõ ràng), gọi lại có sao không (`GET` nên không sao).

Dự án thật thường dùng thư viện **Resilience4j** cho phần này. Nó có thêm **circuit breaker**: API kia hỏng liên tục thì ngừng gọi một lúc, khỏi bắt khách của mình đứng chờ.

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Lỗi 500 có vào catch không?

```java
import com.sun.net.httpserver.HttpServer;
import java.io.IOException;
import java.net.InetSocketAddress;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class Main {
    public static void main(String[] args) throws Exception {
        HttpServer server = HttpServer.create(new InetSocketAddress("localhost", 0), 0);
        server.createContext("/", ex -> {
            ex.sendResponseHeaders(500, -1);
            ex.close();
        });
        server.start();
        try {
            var r = HttpClient.newHttpClient().send(
                    HttpRequest.newBuilder(URI.create("http://localhost:" + server.getAddress().getPort())).build(),
                    HttpResponse.BodyHandlers.ofString());
            System.out.println("got " + r.statusCode() + ", body empty: " + r.body().isEmpty());
        } catch (IOException e) {
            System.out.println("exception");
        }
        server.stop(0);
    }
}
```

**Kết quả:**

```text
got 500, body empty: true
```

### 8.2. Hết giờ rồi thì máy chủ có dừng không?

```java
import com.sun.net.httpserver.HttpServer;
import java.net.InetSocketAddress;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.net.http.HttpTimeoutException;
import java.time.Duration;
import java.util.concurrent.CountDownLatch;

public class Main {
    public static void main(String[] args) throws Exception {
        CountDownLatch done = new CountDownLatch(1);
        HttpServer server = HttpServer.create(new InetSocketAddress("localhost", 0), 0);
        server.createContext("/", ex -> {
            try {
                Thread.sleep(300);                                  // đang trừ tiền...
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            System.out.println("server: money charged");
            done.countDown();
            ex.close();
        });
        server.start();
        try {
            HttpClient.newHttpClient().send(HttpRequest.newBuilder(
                    URI.create("http://localhost:" + server.getAddress().getPort())).timeout(Duration.ofMillis(100)).build(),
                    HttpResponse.BodyHandlers.ofString());
        } catch (HttpTimeoutException e) {
            System.out.println("client: gave up");
        }
        done.await();
        server.stop(0);
    }
}
```

**Kết quả:**

```text
client: gave up
server: money charged
```

Máy khách bỏ cuộc, nhưng máy chủ **vẫn làm tới cùng**. Đây là lý do mục 5.2 quan trọng.

### 8.3. sendAsync và main

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class Main {
    public static void main(String[] args) throws Exception {
        try (FakeApi api = new FakeApi()) {
            var future = HttpClient.newHttpClient().sendAsync(
                    HttpRequest.newBuilder(URI.create(api.url("/slow"))).build(), HttpResponse.BodyHandlers.ofString());
            System.out.println("done right after sending: " + future.isDone());
            System.out.println(future.join().body());
        }
    }
}
```

**Kết quả:**

```text
done right after sending: false
finally
```

Không có `join()` thì `main` chạy hết, và bạn không bao giờ thấy kết quả.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Không kiểm tra `statusCode()` | Xử lý trang báo lỗi như dữ liệu thật |
| 2 | Không đặt timeout | Bên kia treo, mình treo theo |
| 3 | Thử lại `POST` thanh toán không có mã | Trừ tiền hai lần |
| 4 | Thử lại cả lỗi 400, 401 | Vô ích, chỉ tốn thời gian |
| 5 | Thử lại liên tục, không chờ | Làm máy chủ đang yếu sập hẳn. Dùng backoff |
| 6 | Ghép tham số vào URL không mã hóa | Lỗi ký tự, hoặc sai nghĩa khi có `&` |
| 7 | Tạo `HttpClient` mới mỗi lần | Tốn luồng, mất giữ kết nối |
| 8 | Gọi API trong transaction | Cạn connection pool, xem [JDBC bài 3](../jdbc/03-transactions-and-connection-pool.md#5-đừng-gọi-mạng-bên-trong-transaction) |
| 9 | Ghi cả token vào nhật ký | Lộ bí mật. Che đi trước khi ghi |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Ba lớp: **`HttpClient`** (dùng chung một cái), **`HttpRequest`**, **`HttpResponse`**.
> - Có phản hồi là không ném lỗi, kể cả 500. **Luôn kiểm tra `statusCode()`.**
> - Đặt **`connectTimeout`** cho client và **`timeout`** cho từng yêu cầu.
> - `sendAsync` để gọi song song.
> - Thử lại: chỉ với 429, 5xx, lỗi mạng. Có chờ, chờ lâu dần, có giới hạn.
> - `POST` chỉ thử lại khi có **idempotency key**.
> - Ghép URL qua `URLEncoder`. Đọc JSON bằng Jackson.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Ghép tham số

Viết `buildUrl(String base, Map<String, String> params)` ghép tham số đã mã hóa, đúng thứ tự của `Map`.

**Kết quả cần in ra** cho `q = cà phê`, `sort = a&b`:

```text
https://shop.vn/search?q=c%C3%A0+ph%C3%AA&sort=a%26b
https://shop.vn/search
```

<details>
<summary><b>Gợi ý</b></summary>

`map.entrySet().stream().map(e -> mã hóa(khóa) + "=" + mã hóa(giá trị)).collect(Collectors.joining("&"))`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.stream.Collectors;

public class Main {
    static String encode(String s) {
        return URLEncoder.encode(s, StandardCharsets.UTF_8);
    }

    static String buildUrl(String base, Map<String, String> params) {
        if (params.isEmpty()) {
            return base;
        }
        return base + "?" + params.entrySet().stream()
                .map(e -> encode(e.getKey()) + "=" + encode(e.getValue()))
                .collect(Collectors.joining("&"));
    }

    public static void main(String[] args) {
        Map<String, String> params = new LinkedHashMap<>();
        params.put("q", "cà phê");
        params.put("sort", "a&b");
        System.out.println(buildUrl("https://shop.vn/search", params));
        System.out.println(buildUrl("https://shop.vn/search", Map.of()));
    }
}
```

`URLEncoder` đổi dấu cách thành `+`, đúng cho phần tham số sau dấu `?`. Trong phần đường dẫn thì phải là `%20`.

</details>

### 11.2. Vừa: Kiểm tra sức khỏe nhiều dịch vụ

Cho danh sách địa chỉ, gọi **song song**, mỗi cái chờ tối đa 200 mili giây. In `UP`, `SLOW` hoặc `DOWN` cho từng cái, đúng thứ tự ban đầu.

**Kết quả cần in ra:**

```text
catalog: UP
report: SLOW
payment: DOWN
mail: DOWN (503)
```

<details>
<summary><b>Gợi ý</b></summary>

`sendAsync(...).handle((response, error) -> ...)`. Lỗi trong `CompletableFuture` thường bị bọc trong `CompletionException`, hãy xem `getCause()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.net.http.HttpTimeoutException;
import java.time.Duration;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;

public class Main {
    static final HttpClient CLIENT = HttpClient.newHttpClient();

    static CompletableFuture<String> check(String url) {
        HttpRequest request = HttpRequest.newBuilder(URI.create(url)).timeout(Duration.ofMillis(200)).build();
        return CLIENT.sendAsync(request, HttpResponse.BodyHandlers.discarding()).handle((r, error) -> {
            if (error == null) {
                return r.statusCode() < 500 ? "UP" : "DOWN (" + r.statusCode() + ")";
            }
            Throwable real = error instanceof CompletionException ? error.getCause() : error;
            return real instanceof HttpTimeoutException ? "SLOW" : "DOWN";
        });
    }

    public static void main(String[] args) throws Exception {
        String dead;
        try (FakeApi temp = new FakeApi()) {
            dead = temp.url("/products/1");
        }
        try (FakeApi api = new FakeApi()) {
            List<String> urls = List.of(api.url("/products/1"), api.url("/slow"), dead, api.url("/flaky"));
            List<String> names = List.of("catalog", "report", "payment", "mail");
            List<CompletableFuture<String>> results = urls.stream().map(Main::check).toList();
            for (int i = 0; i < names.size(); i++) {
                System.out.println(names.get(i) + ": " + results.get(i).join());
            }
        }
    }
}
```

</details>

### 11.3. Khó: Bộ ngắt mạch

Viết `CircuitBreaker`: sau 3 lần hỏng **liên tiếp** thì "ngắt", mọi lời gọi tiếp theo bị từ chối ngay mà không gọi thật. Sau một khoảng thời gian thì cho thử **một** lần, tốt thì đóng mạch lại, hỏng thì ngắt tiếp.

**Kết quả cần in ra:**

```text
call 1: 503 (real calls: 1)
call 2: 503 (real calls: 2)
call 3: 503 (real calls: 3)
call 4: circuit is OPEN (real calls: 3)
call 5: circuit is OPEN (real calls: 3)
call 6: 503 (real calls: 4)
call 7: ok (real calls: 5)
call 8: ok (real calls: 6)
```

<details>
<summary><b>Gợi ý</b></summary>

Ba trạng thái: `CLOSED` (bình thường), `OPEN` (đang ngắt), `HALF_OPEN` (cho thử). Nhận `LongSupplier` làm đồng hồ để chạy thử không phải chờ thật.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.concurrent.Callable;
import java.util.function.LongSupplier;

class CircuitBreaker {
    enum State { CLOSED, OPEN, HALF_OPEN }

    private final int threshold;
    private final long openMillis;
    private final LongSupplier clock;
    private State state = State.CLOSED;
    private int failures = 0;
    private long openedAt;

    CircuitBreaker(int threshold, long openMillis, LongSupplier clock) {
        this.threshold = threshold;
        this.openMillis = openMillis;
        this.clock = clock;
    }

    <T> T call(Callable<T> action) throws Exception {
        beforeCall();
        try {
            T result = action.call();                                // không giữ khóa trong lúc gọi mạng
            onSuccess();
            return result;
        } catch (Exception e) {
            onFailure();
            throw e;
        }
    }

    private synchronized void beforeCall() {
        if (state == State.OPEN && clock.getAsLong() - openedAt >= openMillis) {
            state = State.HALF_OPEN;                                 // cho đúng một người đi thử
        } else if (state != State.CLOSED) {
            throw new IllegalStateException("circuit is " + state);
        }
    }

    private synchronized void onSuccess() {
        failures = 0;
        state = State.CLOSED;
    }

    private synchronized void onFailure() {
        if (state == State.HALF_OPEN || ++failures >= threshold) {
            state = State.OPEN;
            openedAt = clock.getAsLong();
        }
    }
}

public class Main {
    static long now = 0;
    static int realCalls = 0;
    static boolean healthy = false;

    static String remote() throws Exception {
        realCalls++;
        if (!healthy) {
            throw new java.io.IOException("503");
        }
        return "ok";
    }

    public static void main(String[] args) {
        CircuitBreaker breaker = new CircuitBreaker(3, 1_000, () -> now);
        for (int i = 1; i <= 8; i++) {
            if (i == 6) {
                now += 1_000;                                        // một giây sau
            }
            if (i == 7) {
                now += 1_000;
                healthy = true;                                      // bên kia đã sống lại
            }
            String result;
            try {
                result = breaker.call(Main::remote);
            } catch (Exception e) {
                result = e.getMessage();
            }
            System.out.println("call " + i + ": " + result + " (real calls: " + realCalls + ")");
        }
    }
}
```

Lần 4 và 5 bị từ chối ngay, số lời gọi thật không tăng. Khách nhận câu trả lời tức thì thay vì chờ hết giờ, còn dịch vụ kia có thời gian hồi phục.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Ba lớp chính của HTTP client trong Java?</summary>

`HttpClient` để gửi, `HttpRequest` mô tả yêu cầu, `HttpResponse` chứa kết quả.

</details>

<details>
<summary><b>Câu 2:</b> <code>HttpClient</code> có từ Java mấy, trước đó dùng gì?</summary>

Từ Java 11. Trước đó dùng `HttpURLConnection` hoặc thư viện như Apache HttpClient, OkHttp.

</details>

<details>
<summary><b>Câu 3:</b> Nên tạo bao nhiêu <code>HttpClient</code>?</summary>

Một cái dùng chung cho cả ứng dụng. Nó giữ kết nối để dùng lại và an toàn với nhiều luồng.

</details>

<details>
<summary><b>Câu 4:</b> Máy chủ trả về 404 thì <code>send</code> có ném exception không?</summary>

Không. Có phản hồi là thành công về mặt gửi nhận. Phải tự kiểm tra `statusCode()`.

</details>

<details>
<summary><b>Câu 5:</b> Khi nào <code>send</code> ném <code>IOException</code>?</summary>

Khi không có phản hồi: không nối được, mất kết nối giữa chừng, hoặc hết giờ chờ.

</details>

<details>
<summary><b>Câu 6:</b> <code>BodyHandlers</code> để làm gì?</summary>

Chọn cách nhận phần thân: `ofString`, `ofFile`, `ofLines`, `ofInputStream`, `discarding`.

</details>

### Gửi dữ liệu

<details>
<summary><b>Câu 7:</b> Gửi JSON bằng <code>POST</code> cần những gì?</summary>

Header `Content-Type: application/json` và thân qua `BodyPublishers.ofString(json)`.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao phải mã hóa giá trị ghép vào URL?</summary>

Dấu cách, dấu `&`, chữ có dấu làm URL sai cú pháp hoặc bị hiểu thành tham số khác.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không đặt token trong URL?</summary>

URL bị ghi lại trong nhật ký máy chủ, proxy, lịch sử trình duyệt. Đặt trong header `Authorization`.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao nên tắt <code>FAIL_ON_UNKNOWN_PROPERTIES</code> khi đọc JSON của bên khác?</summary>

Họ thêm trường mới thì chương trình của mình vẫn chạy, thay vì hỏng vì một trường không cần dùng.

</details>

<details>
<summary><b>Câu 11:</b> Tải file 2 GB nên dùng gì?</summary>

`BodyHandlers.ofFile(path)`, ghi thẳng xuống đĩa, không giữ trong bộ nhớ.

</details>

### Timeout và song song

<details>
<summary><b>Câu 12:</b> Hai loại timeout của <code>HttpClient</code>?</summary>

`connectTimeout` đặt trên client cho việc nối, và `timeout` đặt trên từng yêu cầu cho việc chờ phản hồi.

</details>

<details>
<summary><b>Câu 13:</b> Không đặt timeout thì sao?</summary>

Bên kia treo thì luồng của mình chờ mãi, dồn lại tới khi cả ứng dụng hết luồng.

</details>

<details>
<summary><b>Câu 14:</b> Gọi 4 API mỗi cái 500 mili giây, lần lượt và song song mất bao lâu?</summary>

Lần lượt khoảng 2 giây, song song khoảng 500 mili giây, bằng cái chậm nhất.

</details>

<details>
<summary><b>Câu 15:</b> <code>sendAsync</code> trả về gì?</summary>

`CompletableFuture<HttpResponse<T>>`, trả về ngay, kết quả tới sau.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao phải giới hạn số lời gọi đồng thời?</summary>

Tránh bị bên kia chặn bằng mã 429, và tránh làm họ quá tải. Có thể dùng `Semaphore`.

</details>

### Thử lại

<details>
<summary><b>Câu 17:</b> Những kết quả nào nên thử lại?</summary>

429, 500, 502, 503, 504 và lỗi mạng tạm thời.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao không thử lại lỗi 400 hay 401?</summary>

Lỗi nằm ở yêu cầu của mình. Gửi lại y hệt thì vẫn nhận đúng lỗi đó.

</details>

<details>
<summary><b>Câu 19:</b> Exponential backoff là gì?</summary>

Mỗi lần thử lại chờ lâu gấp đôi lần trước, cho bên kia có thời gian hồi phục.

</details>

<details>
<summary><b>Câu 20:</b> Jitter để làm gì?</summary>

Cộng thêm khoảng chờ ngẫu nhiên, để nhiều máy khách không cùng gọi lại một lúc.

</details>

<details>
<summary><b>Câu 21:</b> Hết giờ chờ có nghĩa là bên kia chưa xử lý không?</summary>

Không. Máy chủ có thể đã làm xong, chỉ là phản hồi chưa về kịp.

</details>

<details>
<summary><b>Câu 22:</b> Idempotent nghĩa là gì? Phương thức nào có tính chất đó?</summary>

Gọi nhiều lần có kết quả như một lần. `GET`, `PUT`, `DELETE` theo thiết kế là idempotent, `POST` thì không.

</details>

<details>
<summary><b>Câu 23:</b> Idempotency key hoạt động thế nào?</summary>

Máy khách gửi kèm một mã duy nhất cho mỗi việc. Máy chủ thấy mã đã xử lý thì trả kết quả cũ, không làm lại.

</details>

<details>
<summary><b>Câu 24:</b> Mã idempotency nên tạo lúc nào?</summary>

Một lần khi bắt đầu việc đó, rồi dùng lại y nguyên ở mọi lần thử.

</details>

### Chi tiết

<details>
<summary><b>Câu 25:</b> <code>HttpClient</code> có tự đi theo chuyển hướng 302 không?</summary>

Mặc định không. Bật bằng `followRedirects(Redirect.NORMAL)`.

</details>

<details>
<summary><b>Câu 26:</b> HTTP/2 hơn HTTP/1.1 ở điểm nào?</summary>

Nhiều yêu cầu chạy xen kẽ trên cùng một kết nối, không phải chờ nhau.

</details>

<details>
<summary><b>Câu 27:</b> Gặp lỗi chứng chỉ PKIX thì có nên tắt kiểm tra chứng chỉ không?</summary>

Không. Làm vậy là bỏ lớp bảo vệ của HTTPS. Hãy sửa chứng chỉ hoặc thêm vào truststore.

</details>

<details>
<summary><b>Câu 28:</b> Circuit breaker là gì?</summary>

Bộ ngắt mạch: bên kia hỏng liên tiếp thì ngừng gọi một thời gian, trả lỗi hoặc phương án dự phòng ngay.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao không gọi API bên ngoài trong transaction của database?</summary>

Kết nối bị giữ suốt lúc chờ mạng, connection pool cạn, các chức năng khác cũng bị treo.

</details>

<details>
<summary><b>Câu 30:</b> Trong Spring Boot nên dùng gì để gọi API?</summary>

`RestClient` cho code đồng bộ, `WebClient` cho bất đồng bộ, hoặc OpenFeign nếu thích khai báo bằng interface.

</details>

---

| [« Bài 1: Socket](./01-sockets.md) | [Về đầu trang](#bài-2-gọi-api-bằng-httpclient-http-client) | [Phần tiếp theo: Spring Boot »](../../spring-boot/basics/01-overview.md) |
| :--- | :---: | ---: |
