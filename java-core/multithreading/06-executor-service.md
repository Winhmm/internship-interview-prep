# Bài 6: Thuê cả đội thay vì từng người (ExecutorService)

> **Java Core · Đa luồng · Bài 6/10**
>
> Từ đầu tới giờ, cần chạy gì ta lại `new Thread(...)`. Trong dự án thật gần như không ai làm vậy. Một nghìn yêu cầu mà tạo một nghìn luồng thì máy kiệt sức. Người ta giữ sẵn một **đội luồng** (thread pool): việc tới thì xếp hàng, ai rảnh thì làm. Spring Boot, Tomcat, trình kết nối database đều chạy trên ý tưởng này. Bài này dạy bạn dùng `ExecutorService`, nhận kết quả bằng `Future`, và trả lời câu hỏi đáng giá nhất: **bao nhiêu luồng là vừa?**

**Sau bài này bạn sẽ nắm được:**

- [x] Giao việc cho đội luồng, nhận kết quả bằng `Future`
- [x] Phân biệt `execute` và `submit`, `Runnable` và `Callable`
- [x] Tắt đội luồng đúng cách
- [x] Dùng `invokeAll`, `invokeAny`, và hẹn giờ
- [x] Hiểu bảy tham số của `ThreadPoolExecutor`, câu hỏi phỏng vấn kinh điển
- [x] Chọn số luồng cho việc tính toán và việc chờ đợi

**Bản đồ bài học:**

```mermaid
mindmap
  root((ExecutorService))
    Vì sao
      Dùng lại luồng
      Giới hạn số luồng
    Giao việc
      execute
      submit
      Future
    Nhiều việc
      invokeAll
      invokeAny
      Hẹn giờ
    Bên trong
      Số luồng thường trực
      Hàng đợi
      Số luồng tối đa
      Từ chối
    Tắt
      shutdown
      try with resources
    Bao nhiêu luồng
      Tính toán bằng số lõi
      Chờ đợi thì nhiều hơn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tiệm cắt tóc**: số thợ cố định, vài cái ghế chờ, đông quá thì gọi thêm thợ thời vụ, hết chỗ thì mời khách về.
> 2. Khi dạy, cho 2 học sinh làm thợ, 5 em làm khách, mỗi em một tờ việc. Cả lớp sẽ thấy hai thợ làm hết năm việc, không ai phải "thuê mới".
> 3. Học kỹ [mục 5](#5-bên-trong-đội-luồng). Đây là phần người đi làm vài năm vẫn trả lời sai, vì thứ tự của nó **ngược với trực giác**.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Thread](./01-threads.md) và [Bài 5: Producer và consumer](./05-producer-consumer.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21 trên máy 2 lõi.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Hai người thợ, năm việc](#1-hai-người-thợ-năm-việc)
2. [Giao việc và nhận kết quả](#2-giao-việc-và-nhận-kết-quả)
3. [Tắt đội luồng](#3-tắt-đội-luồng)
4. [Nhiều việc và hẹn giờ](#4-nhiều-việc-và-hẹn-giờ)
5. [Bên trong đội luồng](#5-bên-trong-đội-luồng)
6. [Bao nhiêu luồng là vừa?](#6-bao-nhiêu-luồng-là-vừa)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: kiểm tra các trang web](#9-ví-dụ-tổng-hợp-kiểm-tra-các-trang-web)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm cắt tóc của anh Phát mới mở, anh nghĩ ra một cách phục vụ "tận tâm": **mỗi khách vào, đi tuyển một thợ mới**. Phỏng vấn, ký hợp đồng, cắt xong thì cho nghỉ việc. Khách đầu tiên chờ hai tiếng. Hôm có ba mươi khách, trong tiệm chật ba mươi người thợ, giành nhau hai cái gương, chẳng ai cắt được.

Anh sửa lại:

- Tiệm có **2 thợ thường trực**. Cắt xong người này thì gọi người kế.
- Có **3 ghế chờ**.
- Ghế kín mà khách vẫn vào thì gọi thêm **thợ thời vụ**, tối đa tiệm có 4 thợ.
- 4 thợ đều bận, ghế cũng kín, thì xin lỗi khách: *"Anh quay lại sau giúp em."*
- Thợ thời vụ ngồi không quá 30 phút thì cho về.

Từ đó tiệm chạy êm. Khách biết trước mình phải chờ bao lâu, và anh Phát không bao giờ phải tuyển người vào lúc đông nhất.

- Đội thợ là **thread pool**, do `ExecutorService` quản lý.
- Ghế chờ là **hàng đợi** (`BlockingQueue`).
- Phiếu hẹn lấy kết quả là **`Future`**.
- "Anh quay lại sau" là **từ chối việc** (rejection).

![Tiệm cắt tóc: 2 thợ thường trực, 3 ghế chờ, tối đa 4 thợ, đông quá thì từ chối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/06-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Thread pool** | Đội luồng làm việc lâu dài, dùng lại nhiều lần | Đội thợ |
| **`ExecutorService`** | Người quản lý đội luồng | Quản lý tiệm |
| **`Callable<T>`** | Việc có trả về kết quả | "Cắt xong chụp cho anh tấm hình" |
| **`Future<T>`** | Phiếu hẹn lấy kết quả | Phiếu hẹn lấy ảnh |
| **`shutdown()`** | Không nhận khách mới, làm nốt rồi nghỉ | Treo biển đóng cửa |
| **Việc tính toán (CPU-bound)** | Luồng bận liên tục | Cắt tóc |
| **Việc chờ đợi (IO-bound)** | Luồng chủ yếu ngồi chờ: mạng, database | Chờ thuốc nhuộm ngấm |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 3, 6 | Dùng được đội luồng, tắt đúng cách, chọn số luồng |
| **Lần hai** | 2.3, 2.4, 4, 9 | Xử lý lỗi, hết giờ, chạy nhiều việc, hẹn giờ |
| **Khi ôn phỏng vấn** | 5, 7, 8 | Trả lời về `ThreadPoolExecutor` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Hai người thợ, năm việc

```java
import java.util.Set;
import java.util.TreeSet;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {
        Set<String> workers = ConcurrentHashMap.newKeySet();
        long start = System.nanoTime();

        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {       // đội 2 luồng
            for (int i = 1; i <= 5; i++) {
                pool.execute(() -> {
                    workers.add(Thread.currentThread().getName());
                    pause(100);
                });
            }
        }                                                                    // chờ làm hết rồi tắt đội

        System.out.println(workers.size() + " workers did 5 jobs: " + new TreeSet<>(workers));
        System.out.println("about " + Math.round((System.nanoTime() - start) / 100_000_000.0) * 100 + " ms");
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
2 workers did 5 jobs: [pool-1-thread-1, pool-1-thread-2]
about 300 ms
```

Năm việc, mỗi việc 100 ms, hai người làm: ba lượt, 300 ms. Chỉ có **hai** luồng được tạo ra, dùng lại nhiều lần. Hai lợi ích lớn:

- **Không tốn công tạo luồng** cho từng việc.
- **Số luồng có giới hạn**, dù việc tới bao nhiêu. Đây mới là lợi ích quan trọng hơn: chương trình không tự giết mình khi đông khách.

---

## 2. Giao việc và nhận kết quả

### 2.1. Callable và Future

`Runnable` không trả về gì. Cần kết quả thì dùng `Callable<T>`, có `T call() throws Exception`:

```java
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class Main {
    static int priceFrom(String shop, int price, int ms) throws InterruptedException {
        Thread.sleep(ms);
        return price;
    }

    public static void main(String[] args) throws InterruptedException, ExecutionException {
        long start = System.nanoTime();
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            Future<Integer> a = pool.submit(() -> priceFrom("A", 120, 300));     // nhận phiếu hẹn ngay
            Future<Integer> b = pool.submit(() -> priceFrom("B", 95, 200));
            System.out.println("main is free to do other things, done yet? " + a.isDone());

            int best = Math.min(a.get(), b.get());                               // giờ mới đứng chờ
            System.out.println("best price " + best);
        }
        System.out.println("about " + Math.round((System.nanoTime() - start) / 100_000_000.0) * 100 + " ms, not 500");
    }
}
```

**Kết quả:**

```text
main is free to do other things, done yet? false
best price 95
about 300 ms, not 500
```

`submit` trả về **ngay** một `Future`, tức là phiếu hẹn. `get()` là đem phiếu tới lấy: có rồi thì nhận luôn, chưa có thì **đứng chờ**.

![submit trả phiếu hẹn ngay, get đứng chờ tới khi có kết quả](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/06-future.png)

> [!WARNING]
> `pool.submit(job).get()` viết liền trong vòng lặp là giao một việc, đứng chờ, rồi mới giao việc kế tiếp. Thành ra chạy tuần tự. Phải **submit hết, rồi mới get hết**, giống `start` và `join` ở bài 1.

### 2.2. execute và submit

| | `execute(Runnable)` | `submit(Callable hoặc Runnable)` |
| :--- | :--- | :--- |
| Trả về | Không gì cả | `Future` |
| Việc bị exception | In ra màn hình, luồng đó chết và được thay bằng luồng mới | **Im lặng**, cất trong `Future` |
| Dùng khi | Giao rồi quên | Cần kết quả, hoặc cần biết có lỗi không |

Dòng giữa là cái bẫy lớn: `submit` mà không bao giờ gọi `get()` thì lỗi **biến mất không dấu vết**. Đã có ví dụ ở [bài 6 của Exceptions](../exceptions/06-best-practices.md#72-executorservice-giữ-lỗi-trong-phong-bì).

### 2.3. Lấy lỗi ra từ Future

Việc chạy ở luồng khác, nên lỗi không tự bay về `main`. Nó nằm chờ trong `Future`, và `get()` sẽ ném nó ra, được **bọc** trong `ExecutionException`:

```java
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        try (ExecutorService pool = Executors.newSingleThreadExecutor()) {
            Future<Integer> f = pool.submit(() -> Integer.parseInt("12k"));
            try {
                System.out.println(f.get());
            } catch (ExecutionException e) {                       // lỗi được bọc lại
                System.out.println("wrapper: " + e.getClass().getSimpleName());
                System.out.println("real   : " + e.getCause());
            }
            Future<Integer> next = pool.submit(() -> 1 + 1);        // đội vẫn làm việc bình thường
            try {
                System.out.println("next job: " + next.get());
            } catch (ExecutionException e) {
                System.out.println("no");
            }
        }
    }
}
```

**Kết quả:**

```text
wrapper: ExecutionException
real   : java.lang.NumberFormatException: For input string: "12k"
next job: 2
```

Vì sao phải bọc? `get()` không biết trước việc của bạn ném loại lỗi nào, nên nó dùng chung một loại là `ExecutionException` và cất lỗi thật vào `getCause()`. Để ý dòng cuối: một việc hỏng **không** làm hỏng đội luồng, việc sau vẫn chạy bình thường.

### 2.4. Không chờ mãi

```java
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;

public class Main {
    public static void main(String[] args) throws InterruptedException, ExecutionException {
        try (ExecutorService pool = Executors.newFixedThreadPool(1)) {
            Future<String> slow = pool.submit(() -> {
                try {
                    Thread.sleep(5000);
                    return "weather from the slow server";
                } catch (InterruptedException e) {
                    System.out.println("  worker: cancelled, cleaning up");
                    throw e;
                }
            });
            String weather;
            try {
                weather = slow.get(200, TimeUnit.MILLISECONDS);     // chờ tối đa 200 ms
            } catch (TimeoutException e) {
                slow.cancel(true);                                  // vỗ vai luồng đang làm
                weather = "unknown";
            }
            System.out.println("weather: " + weather + ", cancelled " + slow.isCancelled());
        }
    }
}
```

**Kết quả:**

```text
  worker: cancelled, cleaning up
weather: unknown, cancelled true
```

`get` hết giờ **không** tự dừng việc kia: nó vẫn chạy và vẫn chiếm một luồng của đội. Phải gọi `cancel(true)`, tức là [ngắt](./01-threads.md#5-dừng-một-luồng) luồng đó. Việc nào không nghe ngắt thì cancel cũng vô ích.

> [!TIP]
> Trong ứng dụng thật, **luôn** đặt thời hạn cho `get`. Một máy chủ bên ngoài bị treo có thể giữ hết luồng của bạn, và làm cả ứng dụng treo theo.

---

## 3. Tắt đội luồng

Đội luồng không tự nghỉ. Quên tắt thì chương trình **không bao giờ kết thúc**, vì các luồng còn ngồi chờ việc.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.RejectedExecutionException;
import java.util.concurrent.TimeUnit;

public class Main {
    static void job(String name) {
        try {
            Thread.sleep(100);
            System.out.println("  " + name + " finished");
        } catch (InterruptedException e) {
            System.out.println("  " + name + " interrupted");
        }
    }

    public static void main(String[] args) throws InterruptedException {
        ExecutorService polite = Executors.newFixedThreadPool(1);
        polite.execute(() -> job("a"));
        polite.execute(() -> job("b"));
        polite.shutdown();                                          // không nhận thêm, làm nốt
        try {
            polite.execute(() -> job("c"));
        } catch (RejectedExecutionException e) {
            System.out.println("no new job after shutdown");
        }
        System.out.println("all done in time: " + polite.awaitTermination(2, TimeUnit.SECONDS));

        ExecutorService urgent = Executors.newFixedThreadPool(1);
        urgent.execute(() -> job("d"));
        urgent.execute(() -> job("e"));
        Thread.sleep(30);
        System.out.println("never started: " + urgent.shutdownNow().size());    // ngắt việc đang làm, trả lại việc chưa làm
        urgent.awaitTermination(2, TimeUnit.SECONDS);
    }
}
```

**Kết quả:**

```text
no new job after shutdown
  a finished
  b finished
all done in time: true
never started: 1
  d interrupted
```

| | `shutdown()` | `shutdownNow()` |
| :--- | :--- | :--- |
| Nhận việc mới | Không | Không |
| Việc trong hàng đợi | Làm hết | Bỏ, trả về danh sách |
| Việc đang làm | Làm nốt | Bị ngắt |
| Có đứng chờ không | Không | Không, muốn chờ thì `awaitTermination` |

Từ Java 19, `ExecutorService` là `AutoCloseable`. Đặt nó trong **`try (...)`** thì khi ra khỏi khối, nó tự `shutdown` và chờ mọi việc xong. Đây là cách gọn nhất cho những đoạn code ngắn, và là cách bài này dùng.

> [!NOTE]
> Trong ứng dụng chạy lâu dài, đội luồng được tạo **một lần** khi khởi động và dùng chung. Đừng tạo đội mới cho mỗi yêu cầu: vậy là quay lại chuyện tuyển thợ cho từng khách.

---

## 4. Nhiều việc và hẹn giờ

### 4.1. invokeAll và invokeAny

```java
import java.util.List;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class Main {
    static Callable<String> ask(String server, int ms) {
        return () -> {
            Thread.sleep(ms);
            return server + " answered";
        };
    }

    public static void main(String[] args) throws InterruptedException, ExecutionException {
        List<Callable<String>> jobs = List.of(ask("Hanoi", 300), ask("Hue", 100), ask("Saigon", 200));
        try (ExecutorService pool = Executors.newFixedThreadPool(3)) {
            for (Future<String> f : pool.invokeAll(jobs)) {        // chờ TẤT CẢ xong
                System.out.println(f.get());
            }
            System.out.println("fastest: " + pool.invokeAny(jobs));  // chỉ cần MỘT cái xong
        }
    }
}
```

**Kết quả:**

```text
Hanoi answered
Hue answered
Saigon answered
fastest: Hue answered
```

- `invokeAll` trả kết quả **đúng thứ tự đưa vào**, dù Huế xong trước.
- `invokeAny` lấy kết quả đầu tiên thành công rồi hủy những việc còn lại. Hợp khi hỏi cùng một điều ở nhiều nơi.

### 4.2. Hẹn giờ

```java
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger good = new AtomicInteger();
        AtomicInteger bad = new AtomicInteger();
        ScheduledExecutorService clock = Executors.newScheduledThreadPool(2);

        clock.schedule(() -> System.out.println("once, after 100 ms"), 100, TimeUnit.MILLISECONDS);
        clock.scheduleAtFixedRate(good::incrementAndGet, 0, 50, TimeUnit.MILLISECONDS);
        clock.scheduleAtFixedRate(() -> {
            if (bad.incrementAndGet() == 2) {
                throw new IllegalStateException("oops");           // hỏng ở lần thứ hai
            }
        }, 0, 50, TimeUnit.MILLISECONDS);

        Thread.sleep(520);
        clock.shutdownNow();
        System.out.println("healthy job ran about 10 times: " + (good.get() >= 9 && good.get() <= 12));
        System.out.println("broken job ran " + bad.get() + " times, then silence");
    }
}
```

**Kết quả:**

```text
once, after 100 ms
healthy job ran about 10 times: true
broken job ran 2 times, then silence
```

Cái bẫy nằm ở dòng cuối: việc lặp lại mà ném exception **một lần** là bị hủy **vĩnh viễn**, không báo gì. Việc định kỳ thì luôn phải tự bắt exception bên trong. (`@Scheduled` của Spring đã làm sẵn việc này cho bạn.)

`scheduleAtFixedRate` tính từ lúc **bắt đầu** lần trước. `scheduleWithFixedDelay` tính từ lúc lần trước **kết thúc**, nên luôn có khoảng nghỉ.

---

## 5. Bên trong đội luồng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Những tham số

`Executors.newFixedThreadPool(2)` chỉ là viết tắt. Bên dưới là `ThreadPoolExecutor`:

| Tham số | Ở tiệm cắt tóc | Nghĩa |
| :--- | :--- | :--- |
| `corePoolSize` | 2 thợ thường trực | Số luồng luôn giữ lại |
| `maximumPoolSize` | Tối đa 4 thợ | Trần của số luồng |
| `keepAliveTime`, `unit` | 30 phút | Luồng thời vụ ngồi không bao lâu thì cho về |
| `workQueue` | 3 ghế chờ | Hàng đợi việc |
| `threadFactory` | Phòng nhân sự | Cách tạo luồng, chỗ đặt tên |
| `handler` | Câu xin lỗi | Làm gì khi quá tải |

### 5.2. Thứ tự nhận việc

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.RejectedExecutionException;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;

public class Main {
    public static void main(String[] args) {
        ThreadPoolExecutor shop = new ThreadPoolExecutor(
                2, 4, 30, TimeUnit.SECONDS, new ArrayBlockingQueue<>(3));
        for (int i = 1; i <= 8; i++) {
            try {
                shop.execute(() -> {
                    try {
                        Thread.sleep(300);
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }
                });
                System.out.println("customer " + i + ": workers " + shop.getPoolSize() + ", waiting " + shop.getQueue().size());
            } catch (RejectedExecutionException e) {
                System.out.println("customer " + i + ": sorry, we are full");
            }
        }
        shop.shutdown();
    }
}
```

**Kết quả:**

```text
customer 1: workers 1, waiting 0
customer 2: workers 2, waiting 0
customer 3: workers 2, waiting 1
customer 4: workers 2, waiting 2
customer 5: workers 2, waiting 3
customer 6: workers 3, waiting 3
customer 7: workers 4, waiting 3
customer 8: sorry, we are full
```

Đọc thật chậm bốn bước:

1. Chưa đủ thợ thường trực (khách 1, 2): thêm luồng.
2. Đủ rồi (khách 3, 4, 5): **cho vào hàng đợi**, chưa gọi thêm ai.
3. Hàng đợi **đầy** (khách 6, 7): lúc này mới thêm luồng thời vụ, tới tối đa.
4. Tối đa cũng hết (khách 8): **từ chối**.

![Bốn bước nhận việc: thêm thợ thường trực, xếp hàng, thêm thợ thời vụ, từ chối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/06-pool-steps.png)

Hầu hết mọi người đoán là "thêm luồng tới tối đa rồi mới xếp hàng". **Ngược lại.** Hệ quả: hàng đợi vô hạn thì bước 3 không bao giờ tới, và `maximumPoolSize` là con số vô nghĩa.

### 5.3. Quá tải thì làm gì?

| Chính sách | Hành động |
| :--- | :--- |
| `AbortPolicy` (mặc định) | Ném `RejectedExecutionException` |
| `CallerRunsPolicy` | Ai giao việc thì **tự làm lấy**. Người giao bận nên tự động giao chậm lại |
| `DiscardPolicy` | Lặng lẽ bỏ việc |
| `DiscardOldestPolicy` | Bỏ việc chờ lâu nhất, nhận việc mới |

`CallerRunsPolicy` rất hay dùng, vì nó là [backpressure](./05-producer-consumer.md#43-chọn-loại-nào) có sẵn.

### 5.4. Các đội luồng làm sẵn

| Tạo bằng | Bên trong | Coi chừng |
| :--- | :--- | :--- |
| `newFixedThreadPool(n)` | n luồng, hàng đợi **vô hạn** | Việc dồn tới hết bộ nhớ |
| `newSingleThreadExecutor()` | 1 luồng, hàng đợi vô hạn. Các việc chạy đúng thứ tự | Như trên |
| `newCachedThreadPool()` | Không giới hạn số luồng, không hàng đợi | Đông quá thì tạo hàng nghìn luồng |
| `newScheduledThreadPool(n)` | Có hẹn giờ | Việc ném lỗi là bị hủy |
| `newVirtualThreadPerTaskExecutor()` | Mỗi việc một luồng ảo | Học ở [bài 9](./09-virtual-threads.md) |

Vì hai chữ "vô hạn" đó, nhiều công ty yêu cầu tự tạo `ThreadPoolExecutor` với hàng đợi **có giới hạn** thay vì dùng `Executors`.

---

## 6. Bao nhiêu luồng là vừa?

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    static volatile long sink;

    static void compute() {                                  // bận tay liên tục
        long x = 1;
        for (int i = 0; i < 60_000_000; i++) {
            x = x * 31 + i;
        }
        sink = x;
    }

    static void waitForServer() {                            // chỉ ngồi chờ
        try {
            Thread.sleep(50);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    static long time(int threads, Runnable job) {
        long start = System.nanoTime();
        try (ExecutorService pool = Executors.newFixedThreadPool(threads)) {
            for (int i = 0; i < 16; i++) {
                pool.execute(job);
            }
        }
        return (System.nanoTime() - start) / 1_000_000;
    }

    public static void main(String[] args) {
        compute();                                           // khởi động cho máy ảo quen việc
        compute();
        long wait2 = time(2, Main::waitForServer);
        long wait16 = time(16, Main::waitForServer);
        long cpu2 = time(2, Main::compute);
        long cpu16 = time(16, Main::compute);
        System.out.println("waiting job  : 16 threads at least 5x faster than 2: " + (wait16 * 5 < wait2));
        System.out.println("computing job: 16 threads at least 1.5x faster than 2: " + (cpu16 * 1.5 < cpu2));
    }
}
```

**Kết quả:**

```text
waiting job  : 16 threads at least 5x faster than 2: true
computing job: 16 threads at least 1.5x faster than 2: false
```

Trên máy 2 lõi này, 16 luồng làm việc **chờ đợi** nhanh hơn hẳn, còn việc **tính toán** thì không ăn thua.

| Loại việc | Số luồng nên thử trước | Vì sao |
| :--- | :--- | :--- |
| Tính toán: nén ảnh, mã hóa, thống kê | **Số lõi CPU**, có khi cộng 1 | Thêm người mà không thêm bếp |
| Chờ đợi: gọi API, đọc file, database | Nhiều hơn, theo công thức dưới | Người đang chờ thì không chiếm bếp |

Công thức ước lượng cho việc chờ đợi:

> **số luồng = số lõi × (1 + thời gian chờ / thời gian tính)**

Máy 4 lõi, mỗi yêu cầu chờ database 90 ms và tính toán 10 ms: `4 × (1 + 90/10) = 40` luồng. Đây chỉ là điểm bắt đầu. Con số cuối cùng phải **đo**, và không được vượt quá sức chịu của bên kia: database chỉ cho 20 kết nối thì 40 luồng cũng chỉ 20 luồng làm việc được.

Hai loại việc thì nên có **hai đội riêng**, để việc chờ lâu không chiếm hết chỗ của việc cần nhanh.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Đội luồng tự khóa mình

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;

public class Main {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(1);
        Future<String> outer = pool.submit(() -> {
            Future<String> inner = pool.submit(() -> "inner result");    // giao cho CHÍNH đội này
            return "outer needs " + inner.get();                         // rồi đứng chờ
        });
        try {
            System.out.println(outer.get(1, TimeUnit.SECONDS));
        } catch (TimeoutException e) {
            System.out.println("stuck: the only worker is waiting for a job in its own queue");
        }
        pool.shutdownNow();
    }
}
```

**Kết quả:**

```text
stuck: the only worker is waiting for a job in its own queue
```

Người thợ duy nhất ngồi chờ một việc nằm trong hàng đợi, mà chỉ có chính anh ta làm được việc đó. `jstack` không báo deadlock ở đây, vì không có khóa nào cả. Quy tắc: **đừng đứng chờ một việc của cùng đội luồng** từ bên trong đội.

### 7.2. Đặt tên cho luồng

Trong thread dump, `pool-3-thread-7` chẳng nói lên điều gì: đội này gửi email hay xuất báo cáo? Truyền một `ThreadFactory` để đặt tên, sau này tìm lỗi sẽ nhanh hơn nhiều:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ThreadFactory;

public class Main {
    public static void main(String[] args) {
        ThreadFactory names = Thread.ofPlatform().name("email-", 1).factory();
        try (ExecutorService pool = Executors.newSingleThreadExecutor(names)) {
            pool.execute(() -> System.out.println(Thread.currentThread().getName()));
        }
    }
}
```

**Kết quả:**

```text
email-1
```

Số `1` là số bắt đầu, nên các luồng sẽ tên là `email-1`, `email-2`, `email-3`. Với luồng ảo thì đổi `ofPlatform()` thành `ofVirtual()`. (`Thread.ofPlatform()` có từ Java 21. Bản cũ hơn thì tự viết `r -> new Thread(r, "email")`.)

### 7.3. ForkJoinPool

Một loại đội luồng đặc biệt cho việc **chia nhỏ rồi gộp lại**. Mỗi luồng có hàng đợi riêng, ai hết việc thì sang **lấy trộm** (work stealing) việc của người khác. `parallelStream()` và `CompletableFuture` dùng chung một `ForkJoinPool` của cả chương trình, tên là common pool.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Có in lỗi không?

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {
        try (ExecutorService pool = Executors.newFixedThreadPool(1)) {
            pool.submit(() -> {
                System.out.println("before");
                Object o = null;
                o.hashCode();
                System.out.println("after");
            });
        }
        System.out.println("end");
    }
}
```

**Kết quả:**

```text
before
end
```

Không có `after`, và cũng **không có dòng đỏ nào**. `submit` cất lỗi vào `Future` mà không ai đọc. Đổi thành `execute` thì lỗi hiện ra ngay.

### 8.2. Mất bao lâu?

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class Main {
    static int slow(int x) throws InterruptedException {
        Thread.sleep(100);
        return x;
    }

    public static void main(String[] args) throws Exception {
        try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
            long t = System.nanoTime();
            int a = 0;
            for (int i = 1; i <= 4; i++) {
                int x = i;
                a += pool.submit(() -> slow(x)).get();
            }
            System.out.println(a + " in about " + Math.round((System.nanoTime() - t) / 1e8) * 100 + " ms");

            t = System.nanoTime();
            List<Future<Integer>> futures = new ArrayList<>();
            for (int i = 1; i <= 4; i++) {
                int x = i;
                futures.add(pool.submit(() -> slow(x)));
            }
            int b = 0;
            for (Future<Integer> f : futures) {
                b += f.get();
            }
            System.out.println(b + " in about " + Math.round((System.nanoTime() - t) / 1e8) * 100 + " ms");
        }
    }
}
```

**Kết quả:**

```text
10 in about 400 ms
10 in about 100 ms
```

Cùng đội bốn luồng. Cách đầu giao xong là đứng chờ ngay, nên ba người thợ kia ngồi chơi.

### 8.3. Đội một luồng

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    static int count = 0;                                    // không volatile, không khóa

    public static void main(String[] args) {
        try (ExecutorService pool = Executors.newSingleThreadExecutor()) {
            for (int i = 0; i < 100_000; i++) {
                pool.execute(() -> count++);
            }
        }
        System.out.println(count);
    }
}
```

**Kết quả:**

```text
100000
```

Luôn đúng. Chỉ có **một** luồng đụng tới `count`, nên không có ai để tranh. Giao mọi việc sửa một dữ liệu cho một luồng duy nhất là một cách hay để khỏi cần khóa.

---

## 9. Ví dụ tổng hợp: kiểm tra các trang web

Kiểm tra sáu trang, tối đa ba trang cùng lúc, mỗi trang chờ tối đa 300 ms **tính từ lúc nó bắt đầu chạy**. Trang hỏng hay chậm không ảnh hưởng trang khác. Báo cáo theo đúng thứ tự.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.Future;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;

record Site(String name, int millis, boolean broken) { }

record Report(String site, String status) { }

class HealthChecker implements AutoCloseable {
    private final ThreadPoolExecutor pool = new ThreadPoolExecutor(3, 3, 0, TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(100),
            Thread.ofPlatform().name("checker-", 1).factory(),
            new ThreadPoolExecutor.CallerRunsPolicy());

    private Report visit(Site s) throws InterruptedException {
        int limit = 300;
        Thread.sleep(Math.min(s.millis(), limit));               // giả lập: thư viện HTTP có sẵn thời hạn
        if (s.millis() > limit) {
            return new Report(s.name(), "SLOW, gave up after " + limit + " ms");
        }
        if (s.broken()) {
            throw new IllegalStateException("HTTP 500");
        }
        return new Report(s.name(), "ok in " + s.millis() + " ms");
    }

    List<Report> check(List<Site> sites) throws InterruptedException {
        List<Future<Report>> futures = new ArrayList<>();
        for (Site s : sites) {
            futures.add(pool.submit(() -> visit(s)));            // giao hết
        }
        List<Report> reports = new ArrayList<>();
        for (int i = 0; i < futures.size(); i++) {               // rồi mới lấy hết
            try {
                reports.add(futures.get(i).get());
            } catch (ExecutionException e) {
                reports.add(new Report(sites.get(i).name(), "DOWN, " + e.getCause().getMessage()));
            }
        }
        return reports;
    }

    @Override
    public void close() {
        pool.close();
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        List<Site> sites = List.of(new Site("home", 100, false), new Site("shop", 200, false), new Site("blog", 9000, false),
                new Site("api", 50, true), new Site("docs", 100, false), new Site("chat", 100, false));
        long start = System.nanoTime();
        try (HealthChecker checker = new HealthChecker()) {
            checker.check(sites).forEach(r -> System.out.printf("%-5s %s%n", r.site(), r.status()));
        }
        System.out.println("about " + Math.round((System.nanoTime() - start) / 1e8) * 100 + " ms");
    }
}
```

**Kết quả:**

```text
home  ok in 100 ms
shop  ok in 200 ms
blog  SLOW, gave up after 300 ms
api   DOWN, HTTP 500
docs  ok in 100 ms
chat  ok in 100 ms
about 300 ms
```

Thời hạn được đặt **bên trong** việc, không phải ở `future.get(300 ms)`. Lý do: thời gian của `get` tính từ lúc bạn **gọi** `get`, không phải từ lúc việc bắt đầu, và hết giờ thì việc kia vẫn chiếm luồng. Thư viện HTTP nào cũng cho đặt thời hạn, hãy dùng nó.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên tắt đội luồng | Chương trình không kết thúc |
| 2 | Tạo đội mới cho mỗi yêu cầu | Số luồng tăng vô hạn. Tạo một lần, dùng chung |
| 3 | `submit(...)` rồi không đọc `Future` | Lỗi biến mất. Dùng `execute`, hoặc bắt lỗi bên trong |
| 4 | `submit(...).get()` trong vòng lặp | Chạy tuần tự |
| 5 | `get()` không có thời hạn | Bên kia treo thì mình treo theo |
| 6 | `newFixedThreadPool` cho hệ thống đông khách | Hàng đợi vô hạn. Tự tạo `ThreadPoolExecutor` |
| 7 | Tưởng luồng tăng tới tối đa rồi mới xếp hàng | Ngược lại: xếp đầy hàng rồi mới tăng |
| 8 | Chờ một việc của cùng đội từ bên trong đội | Đội tự kẹt |
| 9 | Việc hẹn giờ không tự bắt exception | Một lần hỏng là dừng vĩnh viễn |
| 10 | 200 luồng cho việc tính toán trên máy 4 lõi | Chậm hơn 4 luồng |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Đội luồng** dùng lại luồng và **giới hạn** số luồng. Đừng `new Thread` trong ứng dụng thật.
> - `execute` giao rồi quên. `submit` trả về **`Future`**, lấy kết quả bằng `get()`, nên có thời hạn.
> - Lỗi trong `submit` nằm trong `ExecutionException`, chỉ thấy khi gọi `get()`.
> - Giao hết rồi mới lấy hết.
> - Tắt: `shutdown()` làm nốt, `shutdownNow()` ngắt. Hoặc `try (...)` từ Java 19.
> - Thứ tự nhận việc: **luồng thường trực, hàng đợi, luồng thời vụ, từ chối**.
> - Việc tính toán: khoảng bằng số lõi. Việc chờ đợi: nhiều hơn, rồi đo.
> - Hàng đợi phải có giới hạn.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Khách thứ mấy bị từ chối?

`new ThreadPoolExecutor(3, 5, 60, SECONDS, new ArrayBlockingQueue<>(10))`, mọi việc đều rất lâu. Trả lời:

1. Có mấy luồng khi đã nhận 8 việc?
2. Việc thứ mấy làm xuất hiện luồng thứ tư?
3. Việc thứ mấy bị từ chối đầu tiên?
4. Đổi hàng đợi thành `new LinkedBlockingQueue<>()` thì tối đa có mấy luồng?

<details>
<summary><b>Gợi ý</b></summary>

Bốn bước theo đúng thứ tự: 3 thường trực, 10 chỗ chờ, thêm 2 thời vụ, rồi từ chối.

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **3 luồng**, 5 việc nằm trong hàng đợi.
2. Việc thứ **14**: 3 việc đang làm, 10 việc chờ, việc kế tiếp thấy hàng đã đầy.
3. Việc thứ **16**: 5 đang làm, 10 đang chờ là hết 15 chỗ.
4. Chỉ **3**. Hàng đợi vô hạn không bao giờ đầy, nên số 5 không có tác dụng.

</details>

### 12.2. Vừa: Cộng một mảng lớn

Viết `long parallelSum(int[] a, ExecutorService pool, int parts)`: chia mảng thành `parts` đoạn, mỗi đoạn một `Callable<Long>`, gộp kết quả. Phải đúng kể cả khi mảng rỗng hoặc ít phần tử hơn số đoạn.

**Kết quả cần in ra:**

```text
500000500000
11
0
```

<details>
<summary><b>Gợi ý</b></summary>

Đoạn thứ `i` từ `(long) i * n / parts` tới `(long) (i + 1) * n / parts`. Công thức này tự chia đều phần lẻ, và cho đoạn rỗng khi mảng ngắn. Dùng `invokeAll`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.stream.IntStream;

public class Main {
    static long parallelSum(int[] a, ExecutorService pool, int parts) throws InterruptedException, ExecutionException {
        List<Callable<Long>> jobs = new ArrayList<>();
        for (int i = 0; i < parts; i++) {
            int from = (int) ((long) i * a.length / parts);
            int to = (int) ((long) (i + 1) * a.length / parts);
            jobs.add(() -> {
                long sum = 0;
                for (int k = from; k < to; k++) {
                    sum += a[k];
                }
                return sum;
            });
        }
        long total = 0;
        for (Future<Long> f : pool.invokeAll(jobs)) {
            total += f.get();
        }
        return total;
    }

    public static void main(String[] args) throws Exception {
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            System.out.println(parallelSum(IntStream.rangeClosed(1, 1_000_000).toArray(), pool, 7));
            System.out.println(parallelSum(new int[]{5, 6}, pool, 7));
            System.out.println(parallelSum(new int[0], pool, 7));
        }
    }
}
```

Mỗi việc cộng vào biến `sum` **của riêng nó**, nên không cần khóa hay Atomic nào.

</details>

### 12.3. Khó: Tự viết đội luồng

Viết `MiniPool(int workers, int queueSize)` có `Future<T> submit(Callable<T>)` và `close()` (làm hết việc rồi tắt). Dùng `BlockingQueue` và viên thuốc độc ở bài 5. Việc ném exception không được làm chết luồng.

**Kết quả cần in ra:**

```text
20
40
failed: For input string: "x"
60
```

<details>
<summary><b>Gợi ý</b></summary>

`FutureTask<T>` vừa là `Runnable` vừa là `Future`, và tự bắt exception. `submit` tạo `FutureTask`, `put` vào hàng đợi, trả về chính nó. Mỗi luồng lặp: `take()`, gặp viên thuốc thì nghỉ, không thì `run()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.Future;
import java.util.concurrent.FutureTask;

class MiniPool implements AutoCloseable {
    private static final Runnable STOP = () -> { };

    private final BlockingQueue<Runnable> queue;
    private final List<Thread> workers = new ArrayList<>();

    MiniPool(int size, int queueSize) {
        this.queue = new ArrayBlockingQueue<>(queueSize);
        for (int i = 1; i <= size; i++) {
            Thread t = new Thread(this::loop, "mini-" + i);
            workers.add(t);
            t.start();
        }
    }

    private void loop() {
        try {
            for (Runnable job = queue.take(); job != STOP; job = queue.take()) {
                job.run();
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    <T> Future<T> submit(Callable<T> job) throws InterruptedException {
        FutureTask<T> task = new FutureTask<>(job);
        queue.put(task);
        return task;
    }

    @Override
    public void close() throws InterruptedException {
        for (int i = 0; i < workers.size(); i++) {
            queue.put(STOP);
        }
        for (Thread t : workers) {
            t.join();
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        List<Future<Integer>> results = new ArrayList<>();
        try (MiniPool pool = new MiniPool(2, 3)) {
            for (String s : List.of("10", "20", "x", "30")) {
                results.add(pool.submit(() -> Integer.parseInt(s) * 2));
            }
        }
        for (Future<Integer> f : results) {
            try {
                System.out.println(f.get());
            } catch (ExecutionException e) {
                System.out.println("failed: " + e.getCause().getMessage());
            }
        }
    }
}
```

Khoảng bốn mươi dòng, và nó hoạt động đúng như `newFixedThreadPool`, chỉ thiếu phần luồng thời vụ và từ chối. Đội luồng chính là **producer và consumer** của bài 5: người gọi `submit` là producer, các luồng là consumer.

</details>

---

## 13. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Thread pool là gì? Lợi ích?</summary>

Đội luồng có sẵn, làm hết việc này tới việc khác. Đỡ công tạo luồng và giới hạn được số luồng.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao không nên <code>new Thread</code> cho mỗi yêu cầu?</summary>

Tạo luồng tốn kém, và số luồng không giới hạn sẽ làm máy cạn bộ nhớ khi đông.

</details>

<details>
<summary><b>Câu 3:</b> <code>Runnable</code> và <code>Callable</code> khác nhau thế nào?</summary>

`Callable` trả về kết quả và được ném checked exception. `Runnable` thì không.

</details>

<details>
<summary><b>Câu 4:</b> <code>execute</code> và <code>submit</code> khác nhau thế nào?</summary>

`execute` không trả về gì, lỗi in ra màn hình. `submit` trả về `Future`, lỗi được cất trong đó.

</details>

<details>
<summary><b>Câu 5:</b> <code>Future</code> là gì?</summary>

Đại diện cho kết quả sẽ có trong tương lai. Lấy bằng `get()`, hủy bằng `cancel()`.

</details>

<details>
<summary><b>Câu 6:</b> <code>get()</code> làm gì khi việc chưa xong?</summary>

Luồng gọi nó đứng chờ cho tới khi có kết quả. Vì vậy hãy giao hết mọi việc trước, rồi mới gọi `get()` từng cái. Nên dùng bản có thời hạn `get(2, SECONDS)`.

</details>

<details>
<summary><b>Câu 7:</b> Việc bị exception thì <code>get()</code> ném gì?</summary>

`ExecutionException`, lỗi thật nằm ở `getCause()`. Không gọi `get()` thì lỗi nằm im trong `Future`, không ai biết việc đã hỏng.

</details>

<details>
<summary><b>Câu 8:</b> <code>get(200, MILLISECONDS)</code> hết giờ thì việc kia có dừng không?</summary>

Không. Phải gọi `cancel(true)`. `cancel(true)` gửi tín hiệu ngắt. Việc đó chỉ dừng nếu nó đang chờ, hoặc tự kiểm tra cờ ngắt.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao <code>submit(...).get()</code> trong vòng lặp là chạy tuần tự?</summary>

Vì giao xong là đứng chờ ngay, việc sau chưa được giao. Mười việc mỗi việc một giây thì vẫn mất mười giây. Tách thành hai vòng: vòng đầu `submit`, vòng sau `get`.

</details>

### Tắt

<details>
<summary><b>Câu 10:</b> <code>shutdown()</code> và <code>shutdownNow()</code> khác nhau thế nào?</summary>

`shutdown()` không nhận thêm và làm hết việc đang có. `shutdownNow()` ngắt việc đang làm và trả lại danh sách việc chưa làm.

</details>

<details>
<summary><b>Câu 11:</b> <code>shutdown()</code> có đứng chờ các việc xong không?</summary>

Không. Muốn chờ thì gọi `awaitTermination`. Khuôn đầy đủ là `shutdown()`, rồi `awaitTermination(10, SECONDS)`, chưa xong thì `shutdownNow()`.

</details>

<details>
<summary><b>Câu 12:</b> Quên tắt đội luồng thì sao?</summary>

Chương trình không kết thúc vì các luồng còn chờ việc. Dấu hiệu là mọi thứ đã in ra hết mà dấu nhắc lệnh không quay lại. Luồng trong đội mặc định không phải daemon.

</details>

<details>
<summary><b>Câu 13:</b> Từ Java 19 có cách tắt nào gọn hơn?</summary>

Đặt trong `try (...)`, `close()` sẽ `shutdown` và chờ mọi việc xong.

</details>

### Nhiều việc

<details>
<summary><b>Câu 14:</b> <code>invokeAll</code> làm gì?</summary>

Chạy một danh sách việc, chờ tất cả xong, trả về các `Future` theo đúng thứ tự đưa vào.

</details>

<details>
<summary><b>Câu 15:</b> <code>invokeAny</code> làm gì?</summary>

Trả về kết quả của việc thành công đầu tiên và hủy các việc còn lại.

</details>

<details>
<summary><b>Câu 16:</b> <code>scheduleAtFixedRate</code> và <code>scheduleWithFixedDelay</code> khác nhau thế nào?</summary>

Cái đầu tính từ lúc bắt đầu lần trước. Cái sau tính từ lúc lần trước kết thúc.

</details>

<details>
<summary><b>Câu 17:</b> Việc hẹn giờ ném exception thì sao?</summary>

Các lần sau bị hủy và không có thông báo. Phải tự bắt exception bên trong.

</details>

### ThreadPoolExecutor

<details>
<summary><b>Câu 18:</b> Kể các tham số của <code>ThreadPoolExecutor</code>.</summary>

Số luồng thường trực, số luồng tối đa, thời gian giữ luồng thừa và đơn vị, hàng đợi, cách tạo luồng, cách từ chối.

</details>

<details>
<summary><b>Câu 19:</b> Một việc mới tới được xử lý theo thứ tự nào?</summary>

Chưa đủ luồng thường trực thì thêm luồng, đủ rồi thì vào hàng đợi, hàng đầy thì thêm luồng tới tối đa, hết nữa thì từ chối.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao <code>maximumPoolSize</code> vô nghĩa khi hàng đợi không giới hạn?</summary>

Vì hàng không bao giờ đầy nên không bao giờ thêm luồng ngoài số thường trực.

</details>

<details>
<summary><b>Câu 21:</b> Kể các chính sách từ chối.</summary>

`AbortPolicy` ném lỗi, `CallerRunsPolicy` cho người gọi tự làm, `DiscardPolicy` bỏ việc, `DiscardOldestPolicy` bỏ việc cũ nhất.

</details>

<details>
<summary><b>Câu 22:</b> <code>CallerRunsPolicy</code> có lợi gì?</summary>

Không mất việc, và người giao việc tự chậm lại vì phải làm lấy.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao nhiều nơi không cho dùng <code>Executors.newFixedThreadPool</code>?</summary>

Hàng đợi của nó không giới hạn, việc dồn lại có thể làm hết bộ nhớ.

</details>

<details>
<summary><b>Câu 24:</b> <code>newCachedThreadPool</code> có nguy cơ gì?</summary>

Số luồng không giới hạn, đông việc thì tạo hàng nghìn luồng.

</details>

### Số luồng

<details>
<summary><b>Câu 25:</b> Việc tính toán nên dùng bao nhiêu luồng?</summary>

Khoảng bằng số lõi CPU. Nhiều hơn thì các luồng chỉ thay nhau dùng CPU, tổng thời gian không giảm mà còn tốn công chuyển đổi.

</details>

<details>
<summary><b>Câu 26:</b> Việc chờ đợi nên dùng bao nhiêu luồng?</summary>

Nhiều hơn số lõi. Ước lượng: số lõi × (1 + thời gian chờ / thời gian tính), rồi đo lại.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao nên tách hai đội cho hai loại việc?</summary>

Để việc chờ lâu không chiếm hết luồng của việc cần nhanh. Ví dụ gửi email chậm 5 giây mỗi cái chiếm hết đội, thì việc tính giá chỉ mất 1 mili giây cũng phải xếp hàng.

</details>

### Đào sâu

<details>
<summary><b>Câu 28:</b> Đội luồng tự kẹt trong trường hợp nào?</summary>

Khi một việc đang chạy đứng chờ một việc khác nằm trong hàng đợi của chính đội đó, mà không còn luồng rảnh.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao nên đặt tên cho luồng trong đội?</summary>

Để đọc log và thread dump biết luồng thuộc nhóm việc nào. Truyền một `ThreadFactory`, ví dụ `Thread.ofPlatform().name("mail-", 1).factory()`.

</details>

<details>
<summary><b>Câu 30:</b> Work stealing là gì?</summary>

Trong `ForkJoinPool`, luồng hết việc sẽ lấy việc từ hàng đợi của luồng khác.

</details>

---

| [« Bài 5: Producer và consumer](./05-producer-consumer.md) | [Về đầu trang](#bài-6-thuê-cả-đội-thay-vì-từng-người-executorservice) | [Bài 7: CompletableFuture »](./07-completable-future.md) |
| :--- | :---: | ---: |
