# Bài 7: Xong thì gọi tôi (CompletableFuture)

> **Java Core · Đa luồng · Bài 7/10**
>
> `Future` ở bài trước có một điểm yếu: muốn lấy kết quả thì phải **đứng chờ**. `CompletableFuture` cho bạn dặn trước: *"xong bước này thì tự làm bước kia, hỏng thì làm theo cách này"*, rồi đi làm việc khác. Trang sản phẩm phải gọi giá, tồn kho, đánh giá từ ba nơi cùng lúc? Đây là công cụ cho việc đó, và là câu hỏi rất hay gặp khi phỏng vấn Java backend.

**Sau bài này bạn sẽ nắm được:**

- [x] Tạo và nối các bước bằng `supplyAsync`, `thenApply`, `thenAccept`
- [x] Phân biệt `thenApply` với `thenCompose`, giống `map` với `flatMap`
- [x] Chạy nhiều việc cùng lúc rồi gộp lại bằng `thenCombine`, `allOf`
- [x] Xử lý lỗi và hết giờ ngay trong chuỗi
- [x] Biết mỗi bước chạy trên luồng nào, và khi nào phải đưa đội luồng riêng

**Bản đồ bài học:**

```mermaid
mindmap
  root((CompletableFuture))
    Bắt đầu
      supplyAsync
      runAsync
    Nối tiếp
      thenApply
      thenCompose
      thenAccept
    Gộp lại
      thenCombine
      allOf
      anyOf
    Khi hỏng
      exceptionally
      handle
      orTimeout
    Chạy ở đâu
      Common pool
      Đội luồng riêng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **đặt đồ ăn qua điện thoại**: đặt xong thì đi tắm, có đồ ăn thì chuông reo. Không ai đứng trước cửa quán chờ cả.
> 2. Khi dạy, vẽ mỗi việc là một cái hộp, nối bằng mũi tên. Hộp nào không có mũi tên nối nhau thì chạy cùng lúc được. Vẽ xong hình thì viết code chỉ là chép lại.
> 3. Học 5 phương thức trước: `supplyAsync`, `thenApply`, `thenCombine`, `exceptionally`, `join`. Từng đó đủ cho phần lớn công việc.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 6: ExecutorService](./06-executor-service.md) và [Lambda](../lambda-and-streams/01-lambda-expressions.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21 trên máy 2 lõi.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Dặn trước thay vì đứng chờ](#1-dặn-trước-thay-vì-đứng-chờ)
2. [Nối tiếp](#2-nối-tiếp)
3. [Gộp nhiều việc](#3-gộp-nhiều-việc)
4. [Khi có việc hỏng](#4-khi-có-việc-hỏng)
5. [Chạy trên luồng nào?](#5-chạy-trên-luồng-nào)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: trang sản phẩm](#8-ví-dụ-tổng-hợp-trang-sản-phẩm)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tối thứ bảy, Mai mời bạn tới nhà ăn. Cần ba thứ: **pizza** (30 phút), **trà sữa** (20 phút), và **bánh kem** (40 phút).

Mai của năm ngoái chạy tới tiệm pizza, đứng chờ 30 phút, rồi tới quán trà sữa đứng chờ 20 phút, rồi tiệm bánh thêm 40 phút. Tổng cộng **90 phút**.

Mai của năm nay ngồi nhà gọi ba cuộc điện thoại và **dặn luôn**:

- *"Pizza xong thì giao tới nhà em, tới nơi thì cắt sẵn tám miếng giúp em."*
- *"Trà sữa hết trân châu thì đổi sang thạch cũng được."*
- *"Bánh kem mà quá một tiếng chưa xong thì thôi, em ăn trái cây."*
- *"Đủ cả ba món thì cả nhà ngồi vào bàn."*

Rồi cô đi dọn phòng. **40 phút** sau đủ món. Trong lúc đó không ai phải đứng chờ ở đâu cả.

- Gọi điện đặt món là **`supplyAsync`**.
- "Tới nơi thì cắt sẵn" là **`thenApply`**.
- "Hết trân châu thì đổi thạch" là **`exceptionally`**.
- "Quá một tiếng thì thôi" là **`completeOnTimeout`**.
- "Đủ cả ba thì ngồi vào bàn" là **`allOf`**.

![Đặt ba món cùng lúc rồi dặn sẵn việc tiếp theo, tổng thời gian bằng món lâu nhất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/07-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Bất đồng bộ (async)** | Giao việc rồi đi làm việc khác | Đặt hàng qua điện thoại |
| **Callback** | Đoạn code dặn trước, chạy khi việc xong | "Tới nơi thì gọi em" |
| **Chuỗi (pipeline)** | Các bước nối nhau | Làm bánh, giao, cắt |
| **Gộp (combine)** | Chờ nhiều việc rồi làm một việc | Đủ món thì ngồi vào bàn |
| **`join()`** | Đứng chờ kết quả cuối cùng | Ra mở cửa |
| **Common pool** | Đội luồng dùng chung của cả chương trình | Shipper công cộng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3.1, 3.2, 4.1 | Gọi nhiều nơi cùng lúc rồi gộp, có xử lý lỗi |
| **Lần hai** | 2.2, 3.3, 4.2, 5, 8 | Nối việc phụ thuộc nhau, đặt thời hạn, chọn đội luồng |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời các câu hay bị hỏi |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Dặn trước thay vì đứng chờ

```java
import java.util.concurrent.CompletableFuture;

public class Main {
    static String bakePizza() {
        pause(300);
        return "pizza";
    }

    static void pause(int ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    public static void main(String[] args) {
        CompletableFuture<Void> dinner = CompletableFuture
                .supplyAsync(() -> bakePizza())                         // chạy ở luồng khác
                .thenApply(p -> p + " cut into 8 pieces")               // xong thì biến đổi
                .thenAccept(p -> System.out.println("ready: " + p));    // rồi dùng

        System.out.println("main: cleaning the room meanwhile");
        dinner.join();                                                  // chờ cả chuỗi xong
        System.out.println("main: dinner time");
    }
}
```

**Kết quả:**

```text
main: cleaning the room meanwhile
ready: pizza cut into 8 pieces
main: dinner time
```

So với `Future`:

| | `Future` | `CompletableFuture` |
| :--- | :--- | :--- |
| Lấy kết quả | Phải đứng chờ `get()` | Dặn trước việc tiếp theo |
| Nối nhiều bước | Tự viết | `thenApply`, `thenCompose` |
| Gộp nhiều việc | Tự viết | `thenCombine`, `allOf` |
| Xử lý lỗi | `try/catch` quanh `get()` | `exceptionally`, `handle` trong chuỗi |

> [!WARNING]
> Bỏ dòng `dinner.join()` thì có thể **không in gì cả**. Trên máy từ 3 lõi trở lên, `supplyAsync` chạy trên luồng nền (daemon), `main` kết thúc là chương trình tắt. Trong ứng dụng web thì không gặp chuyện này vì máy chủ luôn chạy, nhưng khi tập trong `main` thì luôn nhớ `join`.

---

## 2. Nối tiếp

### 2.1. thenApply, thenAccept, thenRun

Đặt tên theo đúng kiểu hàm mà nó nhận:

| Phương thức | Nhận | Trả về | Dùng khi |
| :--- | :--- | :--- | :--- |
| `thenApply` | `Function` | Kết quả mới | Biến đổi |
| `thenAccept` | `Consumer` | Không | Dùng kết quả: in, lưu |
| `thenRun` | `Runnable` | Không | Chỉ cần biết là xong rồi |

Bắt đầu chuỗi cũng có hai cách: `supplyAsync` khi việc **có** kết quả, `runAsync` khi không.

### 2.2. thenCompose: khi bước sau cũng bất đồng bộ

Lấy người dùng xong mới biết mã để lấy đơn hàng. Cả hai hàm đều trả về `CompletableFuture`:

```java
import java.util.concurrent.CompletableFuture;

public class Main {
    static CompletableFuture<Integer> findUserId(String name) {
        return CompletableFuture.supplyAsync(() -> name.length());
    }

    static CompletableFuture<String> lastOrder(int userId) {
        return CompletableFuture.supplyAsync(() -> "order #" + userId * 100);
    }

    public static void main(String[] args) {
        CompletableFuture<CompletableFuture<String>> nested = findUserId("Mai").thenApply(id -> lastOrder(id));
        System.out.println(nested.join().join());                  // hộp trong hộp, mở hai lần

        CompletableFuture<String> flat = findUserId("Mai").thenCompose(id -> lastOrder(id));
        System.out.println(flat.join());                           // phẳng
    }
}
```

**Kết quả:**

```text
order #300
order #300
```

Đúng câu chuyện [`map` và `flatMap`](../lambda-and-streams/05-intermediate-operations.md): hàm trả về **giá trị thường** thì `thenApply`, trả về **`CompletableFuture`** thì `thenCompose`.

![thenApply bọc hai lớp hộp, thenCompose cho ra một lớp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/07-compose.png)

---

## 3. Gộp nhiều việc

### 3.1. thenCombine: hai việc độc lập

```java
import java.util.concurrent.CompletableFuture;

public class Main {
    static int slow(int value, int ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        return value;
    }

    public static void main(String[] args) {
        CompletableFuture.runAsync(() -> { }).join();                  // đánh thức common pool trước khi bấm giờ
        long start = System.nanoTime();
        CompletableFuture<Integer> price = CompletableFuture.supplyAsync(() -> slow(200, 300));
        CompletableFuture<Integer> discount = CompletableFuture.supplyAsync(() -> slow(20, 200));

        int toPay = price.thenCombine(discount, (p, d) -> p - p * d / 100).join();

        System.out.println("pay " + toPay);
        System.out.println("about " + Math.round((System.nanoTime() - start) / 1e8) * 100 + " ms");
    }
}
```

**Kết quả:**

```text
pay 160
about 300 ms
```

300 ms chứ không phải 500 ms, vì cả hai đã được **khởi động trước**. Nếu bạn viết `supplyAsync` thứ hai bên trong `thenCompose` của cái đầu thì chúng thành ra nối đuôi nhau.

> [!TIP]
> **Phụ thuộc nhau** thì `thenCompose`, **không phụ thuộc** thì `thenCombine`. Nhìn hình vẽ là biết ngay.

### 3.2. allOf: chờ tất cả

`allOf` trả về `CompletableFuture<Void>`, không đưa sẵn kết quả. Công thức quen thuộc để gom thành danh sách:

```java
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    static String fetch(String shop) {
        try {
            Thread.sleep(shop.length() * 50L);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        return shop + ":ok";
    }

    public static void main(String[] args) {
        List<String> shops = List.of("Tiki", "Shopee", "Lazada", "A");
        try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
            long start = System.nanoTime();
            List<CompletableFuture<String>> futures = shops.stream()
                    .map(s -> CompletableFuture.supplyAsync(() -> fetch(s), pool))
                    .toList();                                         // toList(): khởi động HẾT ở đây

            CompletableFuture<List<String>> all = CompletableFuture
                    .allOf(futures.toArray(new CompletableFuture[0]))
                    .thenApply(done -> futures.stream().map(CompletableFuture::join).toList());

            System.out.println(all.join());
            System.out.println("about " + Math.round((System.nanoTime() - start) / 1e8) * 100 + " ms");
        }
    }
}
```

**Kết quả:**

```text
[Tiki:ok, Shopee:ok, Lazada:ok, A:ok]
about 300 ms
```

`join()` bên trong `thenApply` không phải chờ gì, vì tới đó thì tất cả đã xong. Thứ tự kết quả theo thứ tự danh sách, không theo ai xong trước.

> [!WARNING]
> Đừng viết `.map(s -> supplyAsync(...)).map(CompletableFuture::join).toList()` trong cùng một stream. Stream làm **xong từng phần tử** rồi mới tới phần tử sau, nên việc đầu khởi động rồi bị chờ ngay, việc hai mới khởi động. Thành ra tuần tự. Phải có `toList()` ở giữa.

### 3.3. anyOf: ai xong trước

`anyOf(a, b, c)` hoàn thành theo việc xong **đầu tiên**, kể cả khi việc đó **thất bại**. Nó trả về `CompletableFuture<Object>` nên phải ép kiểu. Chỉ có hai việc thì `a.applyToEither(b, fn)` gọn và giữ được kiểu.

---

## 4. Khi có việc hỏng

### 4.1. exceptionally và handle

```java
import java.util.concurrent.CompletableFuture;

public class Main {
    static CompletableFuture<Integer> stock(String id) {
        return CompletableFuture.supplyAsync(() -> {
            if (id.isBlank()) {
                throw new IllegalArgumentException("no id");
            }
            return 7;
        });
    }

    public static void main(String[] args) {
        System.out.println(stock(" ")
                .thenApply(n -> n * 2)                                    // bị bỏ qua
                .exceptionally(e -> 0)                                    // hỏng thì dùng giá trị này
                .thenApply(n -> "stock " + n)                             // chạy tiếp bình thường
                .join());

        System.out.println(stock("p1")
                .handle((n, e) -> e == null ? "stock " + n : "failed: " + e.getMessage())
                .join());
        System.out.println(stock(" ")
                .handle((n, e) -> e == null ? "stock " + n : "failed: " + e.getMessage())
                .join());
    }
}
```

**Kết quả:**

```text
stock 0
stock 7
failed: java.lang.IllegalArgumentException: no id
```

Lỗi xảy ra ở đâu thì chuỗi **nhảy qua** mọi `thenApply` phía sau, tới `exceptionally` hoặc `handle` đầu tiên. Giống `try/catch`: các dòng còn lại trong `try` bị bỏ qua.

![Lỗi đi đường tắt qua các bước thenApply, tới exceptionally thì quay lại đường chính](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/07-error-track.png)

| Phương thức | Chạy khi | Đổi được kết quả không |
| :--- | :--- | :--- |
| `exceptionally(e -> ...)` | Chỉ khi có lỗi | Có, thay bằng giá trị dự phòng |
| `handle((v, e) -> ...)` | Luôn luôn | Có |
| `whenComplete((v, e) -> ...)` | Luôn luôn | **Không**, chỉ để ghi log |

Chú ý dòng cuối của kết quả: thông điệp có dạng `java.lang.IllegalArgumentException: no id`, vì lỗi bị bọc trong **`CompletionException`**. Muốn lấy lỗi thật thì dùng `e.getCause()`.

Còn nếu không xử lý gì cả thì `join()` sẽ ném `CompletionException`. `get()` thì ném `ExecutionException`, là checked exception, nên trong chuỗi lambda người ta thường dùng `join()`.

### 4.2. Đặt thời hạn

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import java.util.concurrent.TimeUnit;

public class Main {
    static CompletableFuture<String> slowReviews() {
        return CompletableFuture.supplyAsync(() -> {
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            return "4.8 stars";
        });
    }

    public static void main(String[] args) {
        System.out.println(slowReviews()
                .completeOnTimeout("no reviews yet", 100, TimeUnit.MILLISECONDS)     // hết giờ: dùng giá trị này
                .join());
        try {
            slowReviews().orTimeout(100, TimeUnit.MILLISECONDS).join();              // hết giờ: coi như lỗi
        } catch (CompletionException e) {
            System.out.println(e.getCause().getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
no reviews yet
TimeoutException
```

Có từ Java 9. Giống như ở bài trước, hết giờ **không** làm việc kia dừng lại. `cancel()` của `CompletableFuture` cũng không ngắt luồng đang chạy, khác với `Future` của đội luồng.

---

## 5. Chạy trên luồng nào?

Không nói gì thì `supplyAsync` chạy trên **common pool**, đội luồng dùng chung của cả chương trình, có khoảng (số lõi trừ 1) luồng. Máy 4 lõi chỉ có 3 luồng. (Máy chỉ có 1 hoặc 2 lõi thì ở Java 21, `CompletableFuture` không dùng common pool mà tạo hẳn một luồng mới cho mỗi việc.)

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    static String who(String step) {
        return step + " on " + Thread.currentThread().getName().replaceAll("-\\d+$", "") + "; ";
    }

    public static void main(String[] args) {
        try (ExecutorService io = Executors.newFixedThreadPool(2, Thread.ofPlatform().name("io-", 1).factory())) {
            String log = CompletableFuture
                    .supplyAsync(() -> {
                        pause(100);
                        return who("load");
                    }, io)                                              // chỉ rõ đội luồng
                    .thenApply(s -> s + who("parse"))                   // thường là luồng vừa làm bước trước
                    .thenApplyAsync(s -> s + who("save"), io)           // giao lại cho đội io
                    .join();
            System.out.println(log);
        }
    }

    static void pause(int ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

**Kết quả:**

```text
load on io; parse on io; save on io;
```

| Viết | Bước đó chạy ở đâu |
| :--- | :--- |
| `thenApply(fn)` | Luồng vừa làm xong bước trước, **hoặc chính luồng đang gọi** nếu bước trước đã xong rồi |
| `thenApplyAsync(fn)` | Đội luồng mặc định của chuỗi, thường là common pool |
| `thenApplyAsync(fn, io)` | Đội `io` |

> [!WARNING]
> **Việc chờ mạng, chờ database thì luôn đưa đội luồng riêng vào.** Common pool ít luồng, lại dùng chung với `parallelStream()`. Vài cuộc gọi API chậm là chiếm hết, và mọi chỗ khác trong chương trình đứng theo.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Vì sao có chữ Completable?

Vì bạn có thể **tự tay hoàn thành** nó. Rất tiện để bọc các thư viện kiểu cũ dùng callback:

```java
import java.util.concurrent.CompletableFuture;
import java.util.function.Consumer;

public class Main {
    static void oldSmsLibrary(String phone, Consumer<String> callback) {      // thư viện cũ
        new Thread(() -> callback.accept("sent to " + phone)).start();
    }

    static CompletableFuture<String> sendSms(String phone) {
        CompletableFuture<String> result = new CompletableFuture<>();
        oldSmsLibrary(phone, result::complete);                               // có tin thì hoàn thành
        return result;
    }

    public static void main(String[] args) {
        System.out.println(sendSms("0900").join());
        CompletableFuture<Integer> f = new CompletableFuture<>();
        System.out.println(f.complete(1) + " " + f.complete(2) + " " + f.join());
    }
}
```

**Kết quả:**

```text
sent to 0900
true false 1
```

Chỉ lần `complete` đầu tiên có tác dụng.

### 6.2. Có dùng virtual thread thì còn cần không?

[Virtual thread (bài 9)](./09-virtual-threads.md) cho bạn viết code chờ đợi kiểu tuần tự, dễ đọc hơn hẳn. Nhiều chỗ trước đây phải dùng `CompletableFuture` chỉ để đỡ tốn luồng thì nay không cần nữa. Nhưng chạy vài việc **cùng lúc** rồi gộp, có giá trị dự phòng, có thời hạn, thì `CompletableFuture` vẫn gọn.

### 6.3. Trong Spring Boot

Đánh dấu `@Async` lên phương thức và cho nó trả về `CompletableFuture<T>`. Cách bật và cấu hình đội luồng có ở [bài chạy nền của Spring Boot](../../spring-boot/advanced/08-caching-async-and-scheduling.md).

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Chuỗi nào in ra?

```java
import java.util.concurrent.CompletableFuture;

public class Main {
    public static void main(String[] args) {
        CompletableFuture<String> f = CompletableFuture.completedFuture("a");
        f.thenApply(s -> s + "b");
        System.out.println(f.join());
        System.out.println(f.thenApply(s -> s + "b").thenApply(s -> s + "c").join());
    }
}
```

**Kết quả:**

```text
a
abc
```

Mỗi `thenApply` trả về một đối tượng **mới**. Dòng đầu bỏ đi kết quả mới đó, nên `f` vẫn là `"a"`.

### 7.2. Lỗi ở đâu, bắt ở đâu?

```java
import java.util.concurrent.CompletableFuture;

public class Main {
    public static void main(String[] args) {
        String r = CompletableFuture.supplyAsync(() -> "5")
                .exceptionally(e -> "0")
                .thenApply(Integer::parseInt)
                .thenApply(n -> 10 / (n - 5))
                .thenApply(n -> "value " + n)
                .handle((v, e) -> e == null ? v : e.getCause().getMessage())
                .join();
        System.out.println(r);
    }
}
```

**Kết quả:**

```text
/ by zero
```

`exceptionally` chỉ bắt lỗi của những bước **đứng trước** nó. Phép chia xảy ra sau, nên rơi xuống `handle`.

### 7.3. whenComplete có cứu được không?

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;

public class Main {
    public static void main(String[] args) {
        try {
            CompletableFuture.supplyAsync(() -> Integer.parseInt("x"))
                    .whenComplete((v, e) -> System.out.println("log: failed " + (e != null)))
                    .join();
        } catch (CompletionException e) {
            System.out.println("still an error");
        }
    }
}
```

**Kết quả:**

```text
log: failed true
still an error
```

`whenComplete` chỉ đứng nhìn. Lỗi vẫn đi tiếp.

---

## 8. Ví dụ tổng hợp: trang sản phẩm

Một trang cần bốn thứ từ bốn dịch vụ: thông tin sản phẩm (**bắt buộc**), giá (cần biết loại sản phẩm trước), tồn kho và đánh giá (hỏng hoặc chậm thì vẫn phải hiện trang).

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

record Product(String id, String name, String category) { }

record Page(String name, int price, String stock, String reviews) { }

class ProductPageService {
    private final ExecutorService io;

    ProductPageService(ExecutorService io) {
        this.io = io;
    }

    private static void network(int ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    private Product loadProduct(String id) {
        network(100);
        if (!id.startsWith("p")) {
            throw new IllegalArgumentException("product " + id + " not found");
        }
        return new Product(id, "Keyboard", "tech");
    }

    private int loadPrice(String category) {
        network(100);
        return category.equals("tech") ? 500 : 50;
    }

    private int loadStock(String id) {
        network(50);
        throw new IllegalStateException("stock service is down");
    }

    private String loadReviews(String id) {
        network(3000);
        return "4.8 stars";
    }

    CompletableFuture<Page> page(String id) {
        // ba việc này không cần chờ nhau: khởi động hết
        CompletableFuture<Product> product = CompletableFuture.supplyAsync(() -> loadProduct(id), io);
        CompletableFuture<String> stock = CompletableFuture.supplyAsync(() -> loadStock(id), io)
                .thenApply(n -> n + " left")
                .exceptionally(e -> "ask the shop");                                // hỏng thì có câu thay thế
        CompletableFuture<String> reviews = CompletableFuture.supplyAsync(() -> loadReviews(id), io)
                .completeOnTimeout("loading...", 250, TimeUnit.MILLISECONDS);       // chậm thì thôi

        // giá phụ thuộc vào sản phẩm: nối đuôi
        CompletableFuture<Integer> price = product.thenApplyAsync(p -> loadPrice(p.category()), io);

        return CompletableFuture.allOf(product, price, stock, reviews)
                .thenApply(done -> new Page(product.join().name(), price.join(), stock.join(), reviews.join()));
    }
}

public class Main {
    public static void main(String[] args) {
        ExecutorService io = Executors.newFixedThreadPool(8);
        ProductPageService service = new ProductPageService(io);

        long start = System.nanoTime();
        System.out.println(service.page("p1").join());
        long ms = (System.nanoTime() - start) / 1_000_000;
        System.out.println("under 400 ms: " + (ms < 400));

        try {
            service.page("x9").join();
        } catch (CompletionException e) {
            System.out.println("error page: " + e.getCause().getMessage());
        }
        io.shutdownNow();
    }
}
```

**Kết quả:**

```text
Page[name=Keyboard, price=500, stock=ask the shop, reviews=loading...]
under 400 ms: true
error page: product x9 not found
```

Đọc mã theo hình vẽ: sản phẩm, tồn kho, đánh giá chạy cùng lúc. Giá nối sau sản phẩm. Cuối cùng gộp cả bốn.

![Bốn dịch vụ của trang sản phẩm: ba việc chạy cùng lúc, giá nối sau sản phẩm, gộp lại thành trang](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/07-product-page.png)

Phần quan trọng nhất không phải tốc độ, mà là **quyết định cho từng phần**: cái gì bắt buộc phải có (hỏng thì hiện trang lỗi), cái gì có thể thiếu (hỏng thì hiện câu thay thế).

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên `join()` trong `main` | Chương trình tắt trước khi việc xong |
| 2 | `join()` ngay sau mỗi `supplyAsync` | Chạy tuần tự. Khởi động hết rồi mới chờ |
| 3 | `supplyAsync` và `join` trong cùng một stream | Như trên. Tách bằng `toList()` |
| 4 | `thenApply` với hàm trả về `CompletableFuture` | Hộp trong hộp. Dùng `thenCompose` |
| 5 | Gọi mạng trên common pool | Nghẽn cả chương trình. Đưa đội luồng riêng |
| 6 | Không xử lý lỗi cũng không `join` | Lỗi biến mất trong im lặng |
| 7 | Đặt `exceptionally` trước bước có thể hỏng | Chỉ bắt được các bước đứng trước nó |
| 8 | `e.getMessage()` ra chuỗi có tên lớp phía trước | Lỗi bị bọc, dùng `e.getCause()` |
| 9 | Tưởng hết giờ hoặc `cancel()` là việc kia dừng | Nó vẫn chạy. Đặt thời hạn trong chính việc đó |
| 10 | Sửa một `ArrayList` chung từ nhiều bước | Mất dữ liệu. Cho mỗi việc trả về kết quả rồi gộp |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - `CompletableFuture` là **dặn trước việc tiếp theo** thay vì đứng chờ.
> - Bắt đầu: `supplyAsync` (có kết quả), `runAsync` (không).
> - Nối: `thenApply` biến đổi, `thenCompose` khi bước sau cũng bất đồng bộ, `thenAccept` để dùng.
> - Gộp: `thenCombine` cho hai việc, `allOf` cho nhiều việc.
> - Hỏng: `exceptionally` cho giá trị dự phòng, `handle` xử lý cả hai trường hợp, `whenComplete` chỉ ghi log.
> - Thời hạn: `orTimeout`, `completeOnTimeout`.
> - Việc chờ mạng thì luôn đưa **đội luồng riêng**.
> - Khởi động hết trước, chờ sau.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chọn phương thức

Chọn phương thức hợp nhất:

1. Có tên người dùng, muốn đổi thành chữ hoa.
2. Có mã người dùng, gọi `loadOrders(id)` trả về `CompletableFuture<List<Order>>`.
3. Có thời tiết và tỉ giá, hai việc độc lập, gộp thành một bảng tin.
4. Hỏng thì trả về danh sách rỗng.
5. Ghi log dù thành công hay thất bại, không đổi kết quả.
6. Tải 20 ảnh, tải xong hết thì báo.

<details>
<summary><b>Gợi ý</b></summary>

Hỏi: hàm phía sau trả về giá trị thường hay một `CompletableFuture`? Hai việc có cần nhau không?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `thenApply`
2. `thenCompose`
3. `thenCombine`
4. `exceptionally`
5. `whenComplete`
6. `allOf`

</details>

### 11.2. Vừa: Giá tốt nhất

Hỏi giá từ nhiều cửa hàng cùng lúc. Cửa hàng hỏng hoặc chậm quá 200 ms thì bỏ qua. Trả về giá rẻ nhất, hoặc rỗng nếu không nơi nào trả lời.

**Kết quả cần in ra:**

```text
Optional[95]
Optional.empty
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi cửa hàng là một `CompletableFuture<Optional<Integer>>`: bình thường là `Optional.of`, hỏng hoặc hết giờ là `Optional.empty()`. Rồi `flatMap(Optional::stream)` và `min`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Comparator;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

record Shop(String name, int price, int delay) {
    int ask() {
        try {
            Thread.sleep(delay);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        if (price < 0) {
            throw new IllegalStateException(name + " is closed");
        }
        return price;
    }
}

public class Main {
    static Optional<Integer> best(List<Shop> shops, ExecutorService pool) {
        List<CompletableFuture<Optional<Integer>>> asks = shops.stream()
                .map(s -> CompletableFuture.supplyAsync(() -> Optional.of(s.ask()), pool)
                        .completeOnTimeout(Optional.empty(), 200, TimeUnit.MILLISECONDS)
                        .exceptionally(e -> Optional.empty()))
                .toList();
        return asks.stream()
                .map(CompletableFuture::join)
                .flatMap(Optional::stream)
                .min(Comparator.naturalOrder());
    }

    public static void main(String[] args) {
        ExecutorService pool = Executors.newFixedThreadPool(8);
        System.out.println(best(List.of(new Shop("A", 120, 50), new Shop("B", 95, 100),
                new Shop("C", 10, 5000), new Shop("D", -1, 20)), pool));
        System.out.println(best(List.of(new Shop("D", -1, 20)), pool));
        pool.shutdownNow();
    }
}
```

Shop C rẻ nhất nhưng trả lời quá chậm nên bị bỏ qua. Đó là lựa chọn của người thiết kế: thà có giá 95 ngay còn hơn chờ 5 giây.

</details>

### 11.3. Khó: Thử lại khi hỏng

Viết `<T> CompletableFuture<T> retry(Supplier<CompletableFuture<T>> job, int times)`: chạy, hỏng thì chạy lại, tối đa `times` lần. Hết lượt thì trả về lỗi cuối. Không được `join` bên trong.

**Kết quả cần in ra:**

```text
  attempt 1
  attempt 2
  attempt 3
ok on attempt 3
  attempt 1
  attempt 2
gave up: network error on attempt 2
```

<details>
<summary><b>Gợi ý</b></summary>

`exceptionallyCompose(e -> ...)` (Java 12) giống `exceptionally` nhưng hàm trả về một `CompletableFuture` khác. Còn lượt thì gọi lại `retry(job, times - 1)`, hết lượt thì `CompletableFuture.failedFuture(e)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.function.Supplier;

public class Main {
    static <T> CompletableFuture<T> retry(Supplier<CompletableFuture<T>> job, int times) {
        return job.get().exceptionallyCompose(e ->
                times > 1 ? retry(job, times - 1) : CompletableFuture.failedFuture(e));
    }

    static Supplier<CompletableFuture<String>> failsUntil(int goodAttempt) {
        AtomicInteger attempt = new AtomicInteger();
        return () -> CompletableFuture.supplyAsync(() -> {
            int n = attempt.incrementAndGet();
            System.out.println("  attempt " + n);
            if (n < goodAttempt) {
                throw new IllegalStateException("network error on attempt " + n);
            }
            return "ok on attempt " + n;
        });
    }

    public static void main(String[] args) {
        System.out.println(retry(failsUntil(3), 5).join());
        try {
            retry(failsUntil(10), 2).join();
        } catch (CompletionException e) {
            System.out.println("gave up: " + e.getCause().getMessage());
        }
    }
}
```

Tham số là `Supplier` chứ không phải một `CompletableFuture` có sẵn: cái có sẵn thì đã chạy rồi, không chạy lại được. Trong thực tế nên nghỉ một chút giữa các lần thử (`CompletableFuture.delayedExecutor`), và chỉ thử lại những việc chạy hai lần không gây hại.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> <code>CompletableFuture</code> hơn <code>Future</code> ở đâu?</summary>

Nối được các bước tiếp theo, gộp nhiều việc và xử lý lỗi ngay trong chuỗi, không cần đứng chờ.

</details>

<details>
<summary><b>Câu 2:</b> <code>supplyAsync</code> và <code>runAsync</code> khác nhau thế nào?</summary>

`supplyAsync` có kết quả, `runAsync` thì không. Cái đầu nhận `Supplier<T>` và trả về `CompletableFuture<T>`. Cái sau nhận `Runnable` và trả về `CompletableFuture<Void>`.

</details>

<details>
<summary><b>Câu 3:</b> Bất đồng bộ nghĩa là gì?</summary>

Giao việc rồi làm tiếp việc khác, không đứng chờ kết quả. Giống gọi món rồi về bàn ngồi nói chuyện, món xong thì có người mang ra, thay vì đứng nhìn đầu bếp nấu.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao trong <code>main</code> phải gọi <code>join()</code>?</summary>

Các luồng của common pool là daemon, `main` xong là chương trình tắt.

</details>

<details>
<summary><b>Câu 5:</b> <code>join()</code> và <code>get()</code> khác nhau thế nào?</summary>

`join()` ném `CompletionException` không cần khai báo. `get()` ném `ExecutionException` và `InterruptedException` là checked.

</details>

### Nối

<details>
<summary><b>Câu 6:</b> <code>thenApply</code> làm gì?</summary>

Biến đổi kết quả bằng một hàm và trả về `CompletableFuture` mới.

</details>

<details>
<summary><b>Câu 7:</b> <code>thenAccept</code> và <code>thenRun</code> khác nhau thế nào?</summary>

`thenAccept` nhận kết quả để dùng. `thenRun` không nhận gì, chỉ chạy khi bước trước xong.

</details>

<details>
<summary><b>Câu 8:</b> <code>thenApply</code> và <code>thenCompose</code> khác nhau thế nào?</summary>

`thenApply` cho hàm trả về giá trị thường. `thenCompose` cho hàm trả về `CompletableFuture`, giúp khỏi lồng hai lớp.

</details>

<details>
<summary><b>Câu 9:</b> <code>thenCompose</code> giống phương thức nào của Stream?</summary>

`flatMap`. `thenApply` thì giống `map`. Nhớ cặp này là khỏi nhầm.

</details>

<details>
<summary><b>Câu 10:</b> Gọi <code>f.thenApply(...)</code> mà bỏ kết quả thì <code>f</code> có đổi không?</summary>

Không. `thenApply` trả về đối tượng mới. Vì vậy phải nối tiếp trên kết quả, hoặc gán lại vào một biến.

</details>

### Gộp

<details>
<summary><b>Câu 11:</b> <code>thenCombine</code> dùng khi nào?</summary>

Khi có hai việc độc lập chạy cùng lúc và cần gộp hai kết quả.

</details>

<details>
<summary><b>Câu 12:</b> Khi nào dùng <code>thenCompose</code>, khi nào <code>thenCombine</code>?</summary>

Việc sau cần kết quả việc trước thì `thenCompose`. Hai việc không cần nhau thì `thenCombine`.

</details>

<details>
<summary><b>Câu 13:</b> <code>allOf</code> trả về kiểu gì?</summary>

`CompletableFuture<Void>`. Phải tự lấy kết quả từ từng future.

</details>

<details>
<summary><b>Câu 14:</b> Lấy danh sách kết quả từ <code>allOf</code> thế nào?</summary>

`allOf(...).thenApply(v -> futures.stream().map(CompletableFuture::join).toList())`.

</details>

<details>
<summary><b>Câu 15:</b> <code>join()</code> bên trong <code>thenApply</code> của <code>allOf</code> có phải chờ không?</summary>

Không, vì khi đó mọi việc đã xong. `allOf` chỉ hoàn thành khi mọi future đã hoàn thành, nên `join()` lúc này chỉ là mở hộp lấy kết quả.

</details>

<details>
<summary><b>Câu 16:</b> <code>anyOf</code> làm gì?</summary>

Hoàn thành theo việc xong đầu tiên, kể cả khi việc đó thất bại.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao <code>map(supplyAsync).map(join)</code> trong một stream là chạy tuần tự?</summary>

Stream xử lý xong từng phần tử rồi mới tới phần tử sau, nên việc sau chưa được khởi động khi việc trước đang bị chờ.

</details>

### Lỗi

<details>
<summary><b>Câu 18:</b> <code>exceptionally</code> làm gì?</summary>

Khi các bước trước có lỗi thì cung cấp giá trị thay thế. Ví dụ `.exceptionally(e -> List.of())` để phần gợi ý bị hỏng thì hiện danh sách trống, trang vẫn mở được.

</details>

<details>
<summary><b>Câu 19:</b> <code>handle</code> khác <code>exceptionally</code> thế nào?</summary>

`handle` luôn chạy, nhận cả kết quả lẫn lỗi. Trong hàm `(result, error)`, một trong hai là `null`. Kiểm tra `error != null` để biết đang ở trường hợp nào.

</details>

<details>
<summary><b>Câu 20:</b> <code>whenComplete</code> có đổi được kết quả không?</summary>

Không. Nó chỉ quan sát, thường để ghi log. Lỗi cũng đi xuyên qua nó tới bước sau. Muốn đổi thì dùng `handle`.

</details>

<details>
<summary><b>Câu 21:</b> Bước giữa bị lỗi thì các <code>thenApply</code> phía sau ra sao?</summary>

Bị bỏ qua cho tới `exceptionally` hoặc `handle` đầu tiên. Giống một exception bay qua các hàm cho tới khi gặp `catch`.

</details>

<details>
<summary><b>Câu 22:</b> Lỗi thật nằm ở đâu?</summary>

Trong `getCause()` của `CompletionException`. Lớp bọc này xuất hiện khi lỗi đi qua một bước nối tiếp, nên in thẳng `e` ra thì thấy tên lớp bọc trước, lỗi thật nằm phía sau.

</details>

### Thời hạn

<details>
<summary><b>Câu 23:</b> <code>orTimeout</code> và <code>completeOnTimeout</code> khác nhau thế nào?</summary>

Hết giờ, `orTimeout` coi là lỗi `TimeoutException`. `completeOnTimeout` dùng giá trị cho sẵn.

</details>

<details>
<summary><b>Câu 24:</b> Hết giờ thì việc đang chạy có dừng không?</summary>

Không, nó vẫn chạy tới hết và vẫn chiếm luồng. Đặt thêm thời hạn ở chính lời gọi bên trong, ví dụ thời gian chờ của HTTP client, thì luồng mới thật sự được trả lại.

</details>

### Luồng

<details>
<summary><b>Câu 25:</b> <code>supplyAsync</code> không truyền đội luồng thì chạy ở đâu?</summary>

Trên common pool của `ForkJoinPool`. Máy chỉ có một hoặc hai lõi thì ở Java 21 mỗi việc được cấp một luồng mới. Truyền đội luồng của mình vào tham số thứ hai thì luôn biết chắc nó chạy ở đâu.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không nên gọi mạng trên common pool?</summary>

Nó ít luồng và dùng chung cả chương trình, vài việc chờ lâu là nghẽn.

</details>

<details>
<summary><b>Câu 27:</b> <code>thenApply</code> và <code>thenApplyAsync</code> khác nhau thế nào?</summary>

`thenApply` chạy trên luồng vừa xong bước trước hoặc luồng đang gọi. `thenApplyAsync` giao cho một đội luồng.

</details>

<details>
<summary><b>Câu 28:</b> Làm sao bọc một thư viện dùng callback?</summary>

Tạo `new CompletableFuture<>()` và gọi `complete(...)` trong callback.

</details>

<details>
<summary><b>Câu 29:</b> Gọi <code>complete</code> hai lần thì sao?</summary>

Chỉ lần đầu có tác dụng, lần sau trả về `false`. Vì vậy đua giữa kết quả thật và giá trị hết giờ là an toàn: ai tới trước thì thắng.

</details>

### Thiết kế

<details>
<summary><b>Câu 30:</b> Khi gọi nhiều dịch vụ cho một trang, cần quyết định điều gì cho từng phần?</summary>

Phần nào bắt buộc, hỏng thì báo lỗi. Phần nào có thể thiếu, hỏng hoặc chậm thì dùng giá trị thay thế.

</details>

---

| [« Bài 6: ExecutorService](./06-executor-service.md) | [Về đầu trang](#bài-7-xong-thì-gọi-tôi-completablefuture) | [Bài 8: Công cụ phối hợp »](./08-concurrent-utilities.md) |
| :--- | :---: | ---: |
