# Bài 10: Viết code nhiều luồng cho đúng (Best Practices)

> **Java Core · Đa luồng · Bài 10/10**
>
> Chín bài trước cho bạn công cụ. Bài này trả lời ba câu khó hơn: **làm sao để ít phải dùng đến chúng**, làm sao **kiểm tra** code nhiều luồng khi lỗi chỉ xuất hiện một lần trong một nghìn, và khi chương trình **đứng im** lúc hai giờ sáng thì nhìn vào đâu. Cuối bài là phần ôn lại cả mười bài và mười câu phỏng vấn hay gặp nhất.

**Sau bài này bạn sẽ nắm được:**

- [x] Chọn cách an toàn theo thứ tự: không dùng chung, bất biến, đồ có sẵn, rồi mới tới khóa
- [x] Viết lớp bất biến và hiểu vì sao nó an toàn tuyệt đối
- [x] Dùng `ThreadLocal` đúng cách, không để lộ dữ liệu người này sang người kia
- [x] Tránh lỗi nhiều luồng phổ biến nhất trong Spring Boot
- [x] Viết test cố tình gây tranh chấp
- [x] Đọc triệu chứng để đoán ra bệnh

**Bản đồ bài học:**

```mermaid
mindmap
  root((Quy tắc thực tế))
    Bốn bậc an toàn
      Không dùng chung
      Bất biến
      Công cụ có sẵn
      Khóa
    ThreadLocal
      Mỗi luồng một bản
      Luôn remove
    Spring Boot
      Bean dùng chung
      Không cất trạng thái
    Kiểm tra
      Xuất phát cùng lúc
      Lặp nhiều lần
    Tìm lỗi
      Thread dump
      Triệu chứng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **bếp chung của khu trọ**: đồ riêng thì khỏi tranh, đồ dùng một lần thì khỏi rửa, còn cái bếp gas thì phải có lịch.
> 2. Khi dạy, đưa một đoạn code và hỏi đúng một câu: "có dữ liệu nào **vừa dùng chung, vừa bị sửa** không?". Không có thì an toàn, khỏi bàn tiếp.
> 3. Đọc kỹ [mục 4](#4-trong-spring-boot). Rất nhiều lập trình viên mới viết Spring Boot nhiều tháng mà không biết code mình đang chạy nhiều luồng.

> [!NOTE]
> **Kiến thức cần có trước:** chín bài đầu của phần Đa luồng, nhất là [bài 2](./02-synchronized.md) và [bài 6](./06-executor-service.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21 trên máy 2 lõi, trừ đoạn có ghi "minh họa".

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bốn bậc an toàn](#1-bốn-bậc-an-toàn)
2. [Bất biến: an toàn mà không cần làm gì](#2-bất-biến-an-toàn-mà-không-cần-làm-gì)
3. [ThreadLocal: mỗi luồng một bản riêng](#3-threadlocal-mỗi-luồng-một-bản-riêng)
4. [Trong Spring Boot](#4-trong-spring-boot)
5. [Kiểm tra code nhiều luồng](#5-kiểm-tra-code-nhiều-luồng)
6. [Khi chương trình có vấn đề](#6-khi-chương-trình-có-vấn-đề)
7. [Ôn lại mười bài trong một bảng](#7-ôn-lại-mười-bài-trong-một-bảng)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: bán vé hòa nhạc](#9-ví-dụ-tổng-hợp-bán-vé-hòa-nhạc)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Mười câu phỏng vấn hay gặp nhất](#12-mười-câu-phỏng-vấn-hay-gặp-nhất)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Khu trọ có mười phòng và **một căn bếp chung**. Tháng đầu, ngày nào cũng cãi nhau: ai lấy cái chảo của tôi, sao nồi canh đang nấu lại tắt lửa, muối hết mà không ai mua.

Bà chủ họp mọi người, đưa ra bốn quy định, **theo đúng thứ tự này**:

1. **Cái gì để riêng được thì để riêng.** Chén, đũa, chảo: mỗi phòng một bộ.
2. **Cái gì dùng chung thì dùng loại không thay đổi được.** Tờ nội quy ép nhựa dán tường: ai cũng đọc, không ai sửa.
3. **Cái gì phải thay đổi thì mua loại có sẵn cơ chế.** Bình nước tự ngắt khi đầy, tủ lạnh chia ngăn có khóa.
4. **Còn lại mới phải xếp lịch.** Chỉ có bếp gas, ghi lịch lên bảng, dùng nhanh rồi trả.

Sau đó, cả khu chỉ còn phải canh **đúng một thứ**. Người mới tới nhìn là hiểu.

- Đồ riêng là **không dùng chung** (biến cục bộ, `ThreadLocal`).
- Tờ nội quy ép nhựa là **bất biến** (`record`, `final`).
- Đồ có sẵn cơ chế là **`ConcurrentHashMap`, `BlockingQueue`, `Atomic`**.
- Lịch bếp gas là **khóa**.

![Bếp chung khu trọ: đồ riêng, nội quy ép nhựa, đồ có sẵn cơ chế, chỉ bếp gas phải xếp lịch](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/10-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Thread-safe** | Nhiều luồng dùng cùng lúc vẫn luôn đúng | Bếp không ai cãi nhau |
| **Immutable (bất biến)** | Tạo xong thì không đổi được nữa | Nội quy ép nhựa |
| **Confinement (giam trong một luồng)** | Dữ liệu chỉ một luồng nhìn thấy | Chảo để trong phòng |
| **`ThreadLocal`** | Biến mà mỗi luồng có một bản riêng | Mỗi phòng một bộ chén |
| **Stateless** | Đối tượng không giữ dữ liệu riêng của từng yêu cầu | Người phục vụ không nhớ khách, chỉ đọc phiếu |
| **Thread dump** | Ảnh chụp mọi luồng đang làm gì | Mở camera xem cả căn bếp |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4 | Biết cách nghĩ, tránh được lỗi hay gặp nhất |
| **Lần hai** | 3, 5, 6, 9 | Dùng `ThreadLocal`, viết test, tìm lỗi |
| **Khi ôn phỏng vấn** | 7, 8, 12 | Ôn lại cả phần Đa luồng |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bốn bậc an toàn

Lỗi nhiều luồng cần **đủ ba điều kiện**: có dữ liệu **dùng chung**, dữ liệu đó **bị sửa**, và **không ai điều phối**. Phá một trong ba là hết lỗi. Thử từ trên xuống, dừng ở bậc đầu tiên dùng được:

| Bậc | Cách | Phá điều kiện | Ví dụ |
| :---: | :--- | :--- | :--- |
| 1 | **Không dùng chung** | Dùng chung | Biến cục bộ, mỗi việc trả kết quả riêng rồi gộp |
| 2 | **Bất biến** | Bị sửa | `record`, `String`, `List.of` |
| 3 | **Công cụ có sẵn** | Không điều phối | `ConcurrentHashMap`, `AtomicLong`, `BlockingQueue` |
| 4 | **Khóa** | Không điều phối | `synchronized`, `ReentrantLock` |

![Bốn bậc an toàn: càng lên cao càng ít việc phải lo](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/10-ladder.png)

Cùng một bài toán, cộng tổng của một triệu số, viết theo bậc 4 và bậc 1:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class Main {
    static long total = 0;

    static synchronized void add(long x) {                       // bậc 4: khóa một triệu lần
        total += x;
    }

    static long sumRange(int from, int to) {                     // bậc 1: chỉ dùng biến của riêng mình
        long sum = 0;
        for (int i = from; i <= to; i++) {
            sum += i;
        }
        return sum;
    }

    public static void main(String[] args) throws Exception {
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            List<Future<?>> locked = new ArrayList<>();
            List<Future<Long>> parts = new ArrayList<>();
            for (int t = 0; t < 2; t++) {
                int from = t * 500_000 + 1;
                int to = from + 499_999;
                locked.add(pool.submit(() -> {
                    for (int i = from; i <= to; i++) {
                        add(i);
                    }
                }));
                parts.add(pool.submit(() -> sumRange(from, to)));
            }
            for (Future<?> f : locked) {
                f.get();
            }
            long sum = 0;
            for (Future<Long> f : parts) {
                sum += f.get();                                  // gộp ở một luồng duy nhất
            }
            System.out.println(total + " = " + sum);
        }
    }
}
```

**Kết quả:**

```text
500000500000 = 500000500000
```

Cả hai đều đúng. Nhưng cách thứ hai không có gì để quên, không có gì để kẹt, và nhanh hơn. Đây cũng là cách `parallelStream()` làm bên trong.

---

## 2. Bất biến: an toàn mà không cần làm gì

Không ai sửa được thì không có gì để tranh. Một lớp bất biến:

1. Mọi trường là `private final`.
2. Không có setter, không có phương thức nào sửa bên trong.
3. Lớp là `final`, hoặc là `record`, để không ai kế thừa rồi thêm phần sửa được.
4. Trường nào là collection hay mảng thì **sao chép** khi nhận vào.

Bước 4 là chỗ hay quên nhất:

```java
import java.util.ArrayList;
import java.util.List;

record LeakyOrder(String id, List<String> items) { }

record SafeOrder(String id, List<String> items) {
    SafeOrder {
        items = List.copyOf(items);                              // chép ra bản không sửa được
    }

    SafeOrder with(String item) {                                // muốn "sửa" thì tạo bản mới
        List<String> more = new ArrayList<>(items);
        more.add(item);
        return new SafeOrder(id, more);
    }
}

public class Main {
    public static void main(String[] args) {
        List<String> basket = new ArrayList<>(List.of("tea"));
        LeakyOrder leaky = new LeakyOrder("A", basket);
        SafeOrder safe = new SafeOrder("B", basket);
        basket.add("something else");                            // người ngoài vẫn giữ danh sách gốc

        System.out.println(leaky);
        System.out.println(safe);
        System.out.println(safe.with("cake") + " and the old one: " + safe.items());
    }
}
```

**Kết quả:**

```text
LeakyOrder[id=A, items=[tea, something else]]
SafeOrder[id=B, items=[tea]]
SafeOrder[id=B, items=[tea, cake]] and the old one: [tea]
```

`record` **không** tự động bất biến khi bên trong có danh sách. Đã nói kỹ ở bài [đóng gói](../oop/02-encapsulation.md).

**Mẫu thay cả gói.** Cần cập nhật cấu hình khi chương trình đang chạy? Giữ một tham chiếu `volatile` tới một đối tượng bất biến, rồi thay cả đối tượng:

```java
import java.util.Map;

record Config(int maxUsers, Map<String, String> texts) {
    Config {
        texts = Map.copyOf(texts);
    }
}

class Settings {
    private volatile Config current = new Config(100, Map.of("hello", "Xin chao"));

    Config get() {
        return current;
    }

    void reload(Config fresh) {
        current = fresh;                                         // một phép gán: ai cũng thấy đủ bộ cũ hoặc đủ bộ mới
    }
}

public class Main {
    public static void main(String[] args) {
        Settings settings = new Settings();
        Config c = settings.get();                               // lấy MỘT lần rồi dùng suốt
        settings.reload(new Config(500, Map.of("hello", "Hello")));
        System.out.println(c.maxUsers() + " " + c.texts().get("hello"));
        System.out.println(settings.get().maxUsers() + " " + settings.get().texts().get("hello"));
    }
}
```

**Kết quả:**

```text
100 Xin chao
500 Hello
```

Không khóa, mà không bao giờ có ai thấy cảnh "nửa cũ nửa mới". Điều kiện: chỉ **một** nơi được quyền cập nhật.

---

## 3. ThreadLocal: mỗi luồng một bản riêng

### 3.1. Dùng để làm gì?

```java
public class Main {
    static final ThreadLocal<String> USER = new ThreadLocal<>();

    static void saveOrder() {                                    // không cần tham số user
        System.out.println("order saved by " + USER.get());
    }

    public static void main(String[] args) throws InterruptedException {
        for (String name : new String[]{"An", "Binh"}) {
            Thread t = new Thread(() -> {
                USER.set(name);
                try {
                    saveOrder();
                } finally {
                    USER.remove();
                }
            });
            t.start();
            t.join();
        }
        System.out.println("main sees " + USER.get());
    }
}
```

**Kết quả:**

```text
order saved by An
order saved by Binh
main sees null
```

Một biến `static`, nhưng mỗi luồng nhìn thấy giá trị của riêng nó. Dùng cho hai việc:

- **Mang theo thông tin của yêu cầu hiện tại** mà không phải truyền qua mười hàm: người đang đăng nhập, mã theo dõi trong log. Spring Security cất người dùng hiện tại theo cách này, giao dịch của `@Transactional` cũng vậy.
- **Giữ một đối tượng không an toàn** nhưng tốn công tạo, như `SimpleDateFormat`. (Với ngày tháng thì hãy dùng `DateTimeFormatter`, nó bất biến sẵn.)

### 3.2. Cái bẫy nghiêm trọng

Luồng trong đội được **dùng lại**. Quên dọn là người sau thấy dữ liệu của người trước:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    static final ThreadLocal<String> USER = new ThreadLocal<>();

    static void handle(String loggedInUser, boolean cleanUp) {
        try {
            if (loggedInUser != null) {
                USER.set(loggedInUser);
            }
            System.out.println("  request sees " + USER.get());
        } finally {
            if (cleanUp) {
                USER.remove();
            }
        }
    }

    public static void main(String[] args) {
        for (boolean cleanUp : new boolean[]{false, true}) {
            System.out.println("remove() called: " + cleanUp);
            try (ExecutorService pool = Executors.newFixedThreadPool(1)) {
                pool.execute(() -> handle("admin", cleanUp));
                pool.execute(() -> handle(null, cleanUp));       // khách chưa đăng nhập
            }
        }
    }
}
```

**Kết quả:**

```text
remove() called: false
  request sees admin
  request sees admin
remove() called: true
  request sees admin
  request sees null
```

Ở lượt đầu, một người **chưa đăng nhập** bị hệ thống tưởng là **admin**. Đây là lỗ hổng bảo mật thật, không chỉ là lỗi nhỏ. Quy tắc: `set` trong `try`, **`remove()` trong `finally`**, luôn luôn.

> [!WARNING]
> `ThreadLocal` **không đi theo** việc sang luồng khác. Trong `@Async` hay `supplyAsync`, người dùng hiện tại sẽ là `null`. Hãy lấy giá trị ra **trước**, rồi truyền vào như một tham số bình thường.

---

## 4. Trong Spring Boot

Tomcat xử lý mỗi yêu cầu bằng một luồng, và mỗi bean (`@Service`, `@RestController`) chỉ có **một** đối tượng dùng chung cho **mọi** yêu cầu. Nghĩa là code Spring Boot của bạn **luôn chạy nhiều luồng**, dù bạn chưa viết chữ `Thread` nào.

Giả lập lại bằng Java thuần:

```java
import java.util.List;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

class CartService {                                              // như @Service: chỉ có MỘT đối tượng
    private int total;                                           // SAI: dữ liệu của từng người nằm trong trường

    int wrongTotal(List<Integer> prices) throws InterruptedException {
        total = 0;
        for (int p : prices) {
            total += p;
            Thread.sleep(10);
        }
        return total;
    }

    int rightTotal(List<Integer> prices) throws InterruptedException {
        int sum = 0;                                             // ĐÚNG: biến cục bộ, mỗi luồng một bản
        for (int p : prices) {
            sum += p;
            Thread.sleep(10);
        }
        return sum;
    }
}

public class Main {
    static String both(ExecutorService tomcat, Callable<Integer> an, Callable<Integer> binh) throws Exception {
        Future<Integer> a = tomcat.submit(an);
        Future<Integer> b = tomcat.submit(binh);
        return a.get() == 30 && b.get() == 3000 ? "both correct" : "somebody got a wrong bill";
    }

    public static void main(String[] args) throws Exception {
        CartService service = new CartService();
        List<Integer> an = List.of(10, 10, 10);
        List<Integer> binh = List.of(1000, 1000, 1000);
        try (ExecutorService tomcat = Executors.newFixedThreadPool(2)) {
            System.out.println("field: " + both(tomcat, () -> service.wrongTotal(an), () -> service.wrongTotal(binh)));
            System.out.println("local: " + both(tomcat, () -> service.rightTotal(an), () -> service.rightTotal(binh)));
        }
    }
}
```

**Kết quả:**

```text
field: somebody got a wrong bill
local: both correct
```

Khi bạn tự thử một mình trên máy thì luôn đúng. Lên thật, hai người bấm cùng lúc thì hóa đơn trộn vào nhau.

| Được để trong trường của bean | Không được để trong trường của bean |
| :--- | :--- |
| Các bean khác (repository, client), `final` | Người dùng hiện tại, giỏ hàng, tổng tiền |
| Cấu hình đọc một lần, `final` | Kết quả tạm giữa hai phương thức |
| `ConcurrentHashMap`, `AtomicLong` khi thật sự cần dùng chung | `HashMap`, `ArrayList`, `int` đếm lượt |

> [!IMPORTANT]
> Khóa của Java chỉ có tác dụng **trong một chương trình**. Chạy hai máy chủ thì `synchronized` ở máy A không cản được máy B. Trừ kho, trừ tiền thì phải khóa ở **database**: xem [bài Race condition](../../system-design/01-race-condition.md).

---

## 5. Kiểm tra code nhiều luồng

Test chạy một lần rồi xanh không nói lên điều gì. Ba mẹo để lỗi lộ ra:

1. **Xuất phát cùng lúc** bằng `CountDownLatch`, để tăng khả năng đụng nhau.
2. **Lặp nhiều vòng.**
3. Kiểm tra **điều luôn phải đúng** (tổng tiền không đổi, không có số âm), không kiểm tra thứ tự.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.function.Supplier;

interface Coupon {
    boolean use();                                               // chỉ được dùng MỘT lần
}

class NaiveCoupon implements Coupon {
    private boolean used;

    public boolean use() {
        if (used) {
            return false;
        }
        Thread.yield();                                          // giả lập vài việc ở giữa
        used = true;
        return true;
    }
}

class SafeCoupon implements Coupon {
    private final AtomicBoolean used = new AtomicBoolean();

    public boolean use() {
        return used.compareAndSet(false, true);
    }
}

public class Main {
    static int brokenRounds(Supplier<Coupon> factory) throws InterruptedException {
        int broken = 0;
        for (int round = 0; round < 1_000; round++) {            // mẹo 2: lặp nhiều vòng
            Coupon coupon = factory.get();
            CountDownLatch start = new CountDownLatch(1);
            AtomicInteger wins = new AtomicInteger();
            List<Thread> threads = new ArrayList<>();
            for (int i = 0; i < 4; i++) {
                Thread t = new Thread(() -> {
                    try {
                        start.await();                           // mẹo 1: đứng ở vạch xuất phát
                    } catch (InterruptedException e) {
                        return;
                    }
                    if (coupon.use()) {
                        wins.incrementAndGet();
                    }
                });
                t.start();
                threads.add(t);
            }
            start.countDown();
            for (Thread t : threads) {
                t.join();
            }
            if (wins.get() != 1) {                               // mẹo 3: điều luôn phải đúng
                broken++;
            }
        }
        return broken;
    }

    public static void main(String[] args) throws InterruptedException {
        System.out.println("naive coupon has a bug: " + (brokenRounds(NaiveCoupon::new) > 0));
        System.out.println("safe coupon broken rounds: " + brokenRounds(SafeCoupon::new));
    }
}
```

**Kết quả:**

```text
naive coupon has a bug: true
safe coupon broken rounds: 0
```

Test xanh **không chứng minh** được code đúng, chỉ là chưa thấy sai. Vì vậy đọc code và lập luận vẫn quan trọng nhất: hỏi "luồng khác chen vào đúng dòng này thì sao?". Muốn đi xa hơn thì có công cụ chuyên dụng **jcstress** của nhóm phát triển OpenJDK.

> [!TIP]
> Trong test, đừng `Thread.sleep(1000)` rồi mong việc nền đã xong. Máy chậm thì test đỏ oan, máy nhanh thì phí một giây. Hãy chờ bằng `join`, `latch.await(...)`, `future.get(...)`, luôn có thời hạn.

---

## 6. Khi chương trình có vấn đề

### 6.1. Triệu chứng và bệnh

| Triệu chứng | Nghi ngờ | Nhìn vào đâu |
| :--- | :--- | :--- |
| Số liệu thỉnh thoảng sai, chạy lại thì đúng | Race condition | Tìm dữ liệu dùng chung bị sửa |
| Đứng im, CPU gần 0 | Deadlock, hoặc cả đội đang chờ thứ gì đó | Thread dump, tìm `BLOCKED`, `WAITING` |
| Đứng im, CPU 100% | Vòng lặp vô tận | Thread dump vài lần, luồng nào luôn `RUNNABLE` ở cùng một chỗ |
| Chậm dần khi đông | Tranh nhau một khóa, hoặc hết luồng, hết kết nối | Thread dump, thấy rất nhiều luồng dừng ở cùng một dòng |
| Bộ nhớ tăng dần | Hàng đợi không giới hạn, `ThreadLocal` không dọn, tạo đội luồng liên tục | Đếm số luồng, xem heap |
| Chạy xong mà chương trình không tắt | Quên tắt đội luồng | Thread dump, tìm luồng `pool-...` |
| Việc nền không chạy mà không có lỗi | Exception bị nuốt trong `submit` | Bắt và ghi log bên trong việc |

### 6.2. Chụp thread dump

```bash
jps                          # tìm mã tiến trình
jstack 12345 > dump1.txt     # chụp, lặp lại 3 lần, cách nhau vài giây
```

Chụp một lần chỉ là một khoảnh khắc. Chụp **ba lần**: luồng nào đứng nguyên một chỗ ở cả ba ảnh mới đáng nghi.

Bên trong chương trình cũng tự hỏi được. Đoạn này tạo ra cảnh nghẽn rồi tự đọc thread dump của mình:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    static final Object REPORT_LOCK = new Object();

    static void writeReport() {
        synchronized (REPORT_LOCK) {
            try {
                Thread.sleep(500);                               // giữ khóa quá lâu
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        List<Thread> workers = new ArrayList<>();
        for (int i = 1; i <= 5; i++) {
            Thread t = new Thread(Main::writeReport, "web-" + i);
            t.start();
            workers.add(t);
        }
        Thread.sleep(100);

        Map<String, Integer> summary = new TreeMap<>();
        Thread.getAllStackTraces().forEach((thread, stack) -> {
            if (thread.getName().startsWith("web-")) {
                for (StackTraceElement line : stack) {
                    if (line.getClassName().equals("Main")) {    // dòng code CỦA MÌNH gần đỉnh nhất
                        summary.merge(thread.getState() + " in " + line.getMethodName(), 1, Integer::sum);
                        break;
                    }
                }
            }
        });
        System.out.println(summary);
        for (Thread t : workers) {
            t.interrupt();
        }
    }
}
```

**Kết quả:**

```text
{BLOCKED in writeReport=4, TIMED_WAITING in writeReport=1}
```

Đọc như bác sĩ: một luồng đang ngủ trong `writeReport`, bốn luồng `BLOCKED` ở cùng phương thức đó. Kết luận ngay: có người **giữ khóa trong lúc chờ lâu**. Đó là cách đọc thread dump thật, chỉ khác là nó có vài trăm luồng.

---

## 7. Ôn lại mười bài trong một bảng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Cần | Dùng | Bài |
| :--- | :--- | :---: |
| Hiểu luồng, `start`, `join`, `interrupt` | `Thread` | [1](./01-threads.md) |
| Vài bước phải trọn vẹn | `synchronized` | [2](./02-synchronized.md) |
| Một cờ dừng, một con số đếm | `volatile`, `AtomicInteger`, `LongAdder` | [3](./03-volatile-and-atomic.md) |
| Khóa có thời hạn, nhiều người đọc | `ReentrantLock`, `ReadWriteLock` | [4](./04-locks-and-deadlock.md) |
| Giao việc giữa các luồng | `BlockingQueue` | [5](./05-producer-consumer.md) |
| Chạy nhiều việc, giới hạn số luồng | `ExecutorService` | [6](./06-executor-service.md) |
| Nối và gộp nhiều việc bất đồng bộ | `CompletableFuture` | [7](./07-completable-future.md) |
| Bảng tra dùng chung, chờ nhau, giới hạn | `ConcurrentHashMap`, `CountDownLatch`, `Semaphore` | [8](./08-concurrent-utilities.md) |
| Hàng nghìn việc chờ mạng | Virtual thread | [9](./09-virtual-threads.md) |

```mermaid
flowchart TD
    A[Cần làm nhiều việc cùng lúc] --> B{Việc chờ hay việc tính?}
    B -->|Chờ mạng, database| C[Luồng ảo, thêm Semaphore nếu cần giới hạn]
    B -->|Tính toán| D[Đội luồng bằng số lõi]
    A --> E{Có dữ liệu dùng chung bị sửa?}
    E -->|Không| F[An toàn, không cần khóa]
    E -->|Có| G{Tách riêng rồi gộp được không?}
    G -->|Được| H[Mỗi việc trả kết quả riêng]
    G -->|Không| I{Có công cụ sẵn không?}
    I -->|Có| J[Atomic, ConcurrentHashMap, BlockingQueue]
    I -->|Không| K[synchronized, giữ khóa thật ngắn]
```

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. ThreadLocal có giá trị đầu

```java
public class Main {
    static final ThreadLocal<Integer> N = ThreadLocal.withInitial(() -> 10);

    public static void main(String[] args) throws InterruptedException {
        N.set(N.get() + 1);
        Thread t = new Thread(() -> {
            N.set(N.get() + 5);
            System.out.println("other " + N.get());
        });
        t.start();
        t.join();
        System.out.println("main " + N.get());
        N.remove();
        System.out.println("after remove " + N.get());
    }
}
```

**Kết quả:**

```text
other 15
main 11
after remove 10
```

Mỗi luồng bắt đầu từ 10, không ai thấy của ai. `remove()` xong thì lần `get()` sau lấy lại giá trị đầu.

### 8.2. final có làm danh sách an toàn không?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static final List<String> NAMES = new ArrayList<>();

    public static void main(String[] args) {
        NAMES.add("An");
        System.out.println(NAMES);
        List<String> fixed = List.copyOf(NAMES);
        NAMES.add("Binh");
        System.out.println(fixed + " " + NAMES);
        try {
            fixed.add("Chi");
        } catch (UnsupportedOperationException e) {
            System.out.println("fixed cannot change");
        }
    }
}
```

**Kết quả:**

```text
[An]
[An] [An, Binh]
fixed cannot change
```

`final` chỉ nghĩa là biến không trỏ sang danh sách **khác** được. Nội dung bên trong vẫn sửa thoải mái, và vẫn không an toàn với nhiều luồng.

### 8.3. Hai trường volatile

```java
class Range {
    private volatile int low = 0;
    private volatile int high = 10;

    void move(int newLow, int newHigh) {
        low = newLow;
        pause();                                                 // luồng khác có thể nhìn vào đúng lúc này
        high = newHigh;
    }

    String show() {
        return low + ".." + high;
    }

    private static void pause() {
        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Range r = new Range();
        Thread t = new Thread(() -> r.move(50, 60));
        t.start();
        Thread.sleep(50);
        System.out.println(r.show());
        t.join();
        System.out.println(r.show());
    }
}
```

**Kết quả:**

```text
50..10
50..60
```

Có lúc người ta thấy khoảng `50..10`, vô nghĩa. Từng trường `volatile` không làm cho **cặp** trường nhất quán. Gom cả hai vào một `record` rồi thay cả gói như mục 2, hoặc dùng khóa.

---

## 9. Ví dụ tổng hợp: bán vé hòa nhạc

Ghép mọi thứ lại, theo đúng bốn bậc: đơn đặt vé và biên nhận là **bất biến**, kết quả từng việc **trả về** thay vì ghi chung, số vé dùng **công cụ có sẵn**, chỉ có danh sách chỗ ngồi là phải **khóa**. Kết thúc bằng những điều kiện luôn phải đúng.

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.Callable;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.Semaphore;

record Booking(String customer, int seats) { }                              // bậc 2

record Receipt(Booking booking, List<Integer> seatNumbers, String problem) {
    Receipt {
        seatNumbers = List.copyOf(seatNumbers);
    }

    boolean ok() {
        return problem == null;
    }
}

class SeatMap {
    private final Deque<Integer> free = new ArrayDeque<>();                 // guarded by this

    SeatMap(int seats) {
        for (int i = 1; i <= seats; i++) {
            free.add(i);
        }
    }

    synchronized List<Integer> take(int count) {                            // bậc 4: kiểm tra và lấy trong MỘT lần khóa
        if (free.size() < count) {
            return List.of();
        }
        List<Integer> taken = new ArrayList<>();
        for (int i = 0; i < count; i++) {
            taken.add(free.poll());
        }
        return taken;
    }

    synchronized void giveBack(List<Integer> seats) {
        free.addAll(seats);
    }

    synchronized int left() {
        return free.size();
    }
}

class BoxOffice {
    private final SeatMap seatMap;
    private final Semaphore bank = new Semaphore(5);                        // ngân hàng chỉ nhận 5 cuộc gọi
    private final Set<String> served = ConcurrentHashMap.newKeySet();       // bậc 3

    BoxOffice(SeatMap seatMap) {
        this.seatMap = seatMap;
    }

    Receipt book(Booking b) throws InterruptedException {
        if (!served.add(b.customer())) {
            return new Receipt(b, List.of(), "already booked");
        }
        List<Integer> seats = seatMap.take(b.seats());
        if (seats.isEmpty()) {
            return new Receipt(b, List.of(), "sold out");
        }
        if (!pay(b)) {                                                      // chờ ngân hàng: KHÔNG giữ khóa
            seatMap.giveBack(seats);
            return new Receipt(b, List.of(), "payment refused");
        }
        return new Receipt(b, seats, null);
    }

    private boolean pay(Booking b) throws InterruptedException {
        bank.acquire();
        try {
            Thread.sleep(5);
            return !b.customer().endsWith("7");                             // vài thẻ bị từ chối
        } finally {
            bank.release();
        }
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        SeatMap seatMap = new SeatMap(50);
        BoxOffice office = new BoxOffice(seatMap);
        List<Callable<Receipt>> requests = new ArrayList<>();
        for (int i = 0; i < 60; i++) {
            Booking b = new Booking("customer" + i, 1 + i % 3);
            requests.add(() -> office.book(b));
            if (i % 10 == 0) {
                requests.add(() -> office.book(b));                         // bấm nút hai lần
            }
        }

        List<Receipt> receipts = new ArrayList<>();
        try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
            for (Future<Receipt> f : pool.invokeAll(requests)) {
                receipts.add(f.get());                                      // bậc 1: chỉ main đụng vào danh sách này
            }
        }

        List<Integer> sold = receipts.stream().filter(Receipt::ok).flatMap(r -> r.seatNumbers().stream()).toList();
        long doubleClicks = receipts.stream().filter(r -> "already booked".equals(r.problem())).count();
        boolean exactSeats = receipts.stream().filter(Receipt::ok).allMatch(r -> r.seatNumbers().size() == r.booking().seats());
        System.out.println("requests " + receipts.size() + ", double clicks stopped " + doubleClicks);
        System.out.println("no seat sold twice : " + (new HashSet<>(sold).size() == sold.size()));
        System.out.println("sold + left == 50  : " + (sold.size() + seatMap.left() == 50));
        System.out.println("everybody got the seats they paid for: " + exactSeats);
        System.out.println(Map.of("receipt can be changed", canChange(receipts.stream().filter(Receipt::ok).findFirst().orElseThrow())));
    }

    static boolean canChange(Receipt r) {
        try {
            r.seatNumbers().add(99);
            return true;
        } catch (UnsupportedOperationException e) {
            return false;
        }
    }
}
```

**Kết quả:**

```text
requests 66, double clicks stopped 6
no seat sold twice : true
sold + left == 50  : true
everybody got the seats they paid for: true
{receipt can be changed=false}
```

Ai mua được vé thì mỗi lần chạy một khác, và như vậy là đúng. Điều không được khác là bốn dòng kiểm tra phía sau.

Trong hệ thống thật, chỗ ngồi nằm trong database, nên `synchronized` ở `SeatMap` được thay bằng khóa của database. Cách nghĩ thì y nguyên: giữ chỗ trong một bước, trả tiền ở ngoài khóa, hỏng thì trả chỗ lại.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Cất dữ liệu của người dùng trong trường của `@Service` | Người này thấy dữ liệu người kia. Dùng biến cục bộ |
| 2 | Quên `ThreadLocal.remove()` | Lộ dữ liệu giữa các yêu cầu |
| 3 | `record` chứa danh sách sửa được | Tưởng bất biến mà không phải. `List.copyOf` |
| 4 | Gọi mạng, database trong khi giữ khóa | Cả hệ thống xếp hàng |
| 5 | Dùng `synchronized` để chống bán trùng khi có nhiều máy chủ | Khóa ở database |
| 6 | `static SimpleDateFormat` | Không an toàn. Dùng `DateTimeFormatter` |
| 7 | Test bằng một luồng, hoặc bằng `Thread.sleep` | Không lộ lỗi. Dùng `CountDownLatch` và lặp |
| 8 | Bắt `InterruptedException` rồi bỏ qua | Không tắt được. Gọi lại `interrupt()` |
| 9 | Thêm luồng khi chưa đo | Có khi chậm hơn. Đo trước |
| 10 | Tối ưu bằng khóa phức tạp khi `synchronized` đã đủ | Khó đúng, khó đọc |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Lỗi nhiều luồng cần đủ ba thứ: **dùng chung, bị sửa, không điều phối**. Phá một là hết.
> - Bốn bậc: **không dùng chung, bất biến, công cụ có sẵn, khóa**. Thử từ trên xuống.
> - Bất biến: `private final`, không setter, sao chép collection khi nhận vào.
> - `ThreadLocal`: mỗi luồng một bản, **luôn `remove()` trong `finally`**.
> - Bean của Spring dùng chung cho mọi yêu cầu: **không cất trạng thái** trong trường.
> - Khóa của Java chỉ có tác dụng trong một chương trình.
> - Test: xuất phát cùng lúc, lặp nhiều vòng, kiểm tra điều luôn phải đúng.
> - Chương trình đứng: chụp **thread dump ba lần** rồi mới đoán.

---

## 12. Mười câu phỏng vấn hay gặp nhất

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che cột phải, tự trả lời thành tiếng trong một phút mỗi câu, rồi mở bài tương ứng để đối chiếu.

| # | Câu hỏi | Ý chính | Bài |
| :---: | :--- | :--- | :---: |
| 1 | Process và thread khác nhau thế nào? | Process có bộ nhớ riêng, các thread trong một process dùng chung heap | [1](./01-threads.md) |
| 2 | `start()` và `run()`? | `start()` tạo luồng mới, `run()` chỉ là gọi hàm | [1](./01-threads.md) |
| 3 | Race condition là gì? | Kết quả phụ thuộc vào thứ tự các luồng chen nhau | [2](./02-synchronized.md) |
| 4 | `synchronized` và `volatile`? | `volatile` chỉ lo nhìn thấy, `synchronized` lo cả trọn vẹn | [3](./03-volatile-and-atomic.md) |
| 5 | Deadlock là gì, tránh thế nào? | Chờ khóa vòng tròn. Lấy khóa theo một thứ tự cố định | [4](./04-locks-and-deadlock.md) |
| 6 | `wait()` và `sleep()`? | `wait()` trả khóa, `sleep()` thì không | [5](./05-producer-consumer.md) |
| 7 | Đội luồng nhận việc theo thứ tự nào? | Luồng thường trực, hàng đợi, luồng thời vụ, từ chối | [6](./06-executor-service.md) |
| 8 | `Future` và `CompletableFuture`? | `CompletableFuture` nối, gộp và xử lý lỗi không cần đứng chờ | [7](./07-completable-future.md) |
| 9 | `HashMap` và `ConcurrentHashMap`? | Chỉ khóa ngăn đang ghi, đọc không khóa, không cho `null` | [8](./08-concurrent-utilities.md) |
| 10 | Virtual thread giải quyết điều gì? | Chờ được hàng trăm nghìn việc cùng lúc, không giúp tính toán | [9](./09-virtual-threads.md) |

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: An toàn hay không?

Mỗi lớp là một bean dùng chung cho nhiều luồng. Cái nào an toàn?

```java
class A {
    private final PriceRepository repository;
    A(PriceRepository repository) { this.repository = repository; }
    int price(String id) { return repository.find(id) * 2; }
}

class B {
    private int calls;
    int price(String id) { calls++; return calls; }
}

class C {
    private final Map<String, Integer> cache = new HashMap<>();
    int price(String id) { return cache.computeIfAbsent(id, String::length); }
}

class D {
    private static final DateTimeFormatter F = DateTimeFormatter.ofPattern("dd/MM/yyyy");
    String today() { return LocalDate.now().format(F); }
}

class E {
    private String currentUser;
    void login(String u) { currentUser = u; }
    String hello() { return "Hi " + currentUser; }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Câu hỏi duy nhất: có trường nào **vừa dùng chung, vừa bị sửa** mà không có gì bảo vệ không?

</details>

<details>
<summary><b>Lời giải</b></summary>

- **A: an toàn**, miễn là `repository` an toàn. Trường duy nhất là `final` và không bị sửa. Đây là hình dáng chuẩn của một service.
- **B: không.** `calls++` là ba bước. Dùng `AtomicInteger`.
- **C: không.** `computeIfAbsent` của `HashMap` không an toàn. Đổi thành `ConcurrentHashMap`.
- **D: an toàn.** `DateTimeFormatter` bất biến.
- **E: không**, và nguy hiểm nhất: người này được chào bằng tên người kia. Truyền tên vào như tham số.

</details>

### 13.2. Vừa: Mã theo dõi trong log

Mỗi yêu cầu có một mã. Mọi dòng log trong yêu cầu đó phải có mã đi kèm, mà không phải truyền mã qua từng hàm. Viết lớp `Trace` có `run(String id, Runnable job)` và `log(String text)`. Phải đúng khi luồng được dùng lại, và khi `run` lồng nhau.

**Kết quả cần in ra:**

```text
[req-1] start
[req-1/stock] checking stock
[req-1] end
[no trace] background job on the same thread
```

<details>
<summary><b>Gợi ý</b></summary>

`ThreadLocal<String>`. Lồng nhau nghĩa là xong việc bên trong thì phải **trả lại mã cũ**, chứ không chỉ `remove()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

class Trace {
    private static final ThreadLocal<String> ID = new ThreadLocal<>();

    static void run(String id, Runnable job) {
        String previous = ID.get();
        ID.set(id);
        try {
            job.run();
        } finally {
            if (previous == null) {
                ID.remove();
            } else {
                ID.set(previous);
            }
        }
    }

    static void log(String text) {
        String id = ID.get();
        System.out.println("[" + (id == null ? "no trace" : id) + "] " + text);
    }
}

public class Main {
    static void checkStock() {
        Trace.log("checking stock");
    }

    public static void main(String[] args) {
        try (ExecutorService pool = Executors.newFixedThreadPool(1)) {
            pool.execute(() -> Trace.run("req-1", () -> {
                Trace.log("start");
                Trace.run("req-1/stock", Main::checkStock);
                Trace.log("end");
            }));
            pool.execute(() -> Trace.log("background job on the same thread"));
        }
    }
}
```

Thư viện log SLF4J có sẵn thứ này, tên là **MDC**. Bên trong nó cũng là `ThreadLocal`, nên cũng phải dọn.

</details>

### 13.3. Khó: Chuyển tiền, viết lại từ đầu

Viết `Bank` với `transfer(from, to, amount)` cho nhiều luồng, có 5 tài khoản, mỗi tài khoản 1.000. Viết luôn test: 8 luồng xuất phát cùng lúc, mỗi luồng 5.000 lần chuyển ngẫu nhiên. Phải luôn đúng: không âm, tổng không đổi, không deadlock (có thời hạn).

**Kết quả cần in ra:**

```text
no deadlock: true
total 5000, nobody below zero: true
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi tài khoản một khóa, lấy khóa theo **thứ tự số tài khoản** ([bài 4](./04-locks-and-deadlock.md)). Hoặc một khóa cho cả ngân hàng: đơn giản, đúng, và thường là đủ. Test dùng hai latch: một để xuất phát, một để biết đã xong, `await` có thời hạn.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Arrays;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.TimeUnit;

class Account {
    private int balance;                                         // guarded by this

    Account(int balance) {
        this.balance = balance;
    }

    synchronized int balance() {
        return balance;
    }

    synchronized boolean withdraw(int amount) {
        if (balance < amount) {
            return false;
        }
        balance -= amount;
        return true;
    }

    synchronized void deposit(int amount) {
        balance += amount;
    }
}

class Bank {
    private final Account[] accounts;

    Bank(int size, int each) {
        accounts = new Account[size];
        Arrays.setAll(accounts, i -> new Account(each));
    }

    boolean transfer(int from, int to, int amount) {
        if (from == to || amount <= 0) {
            return false;
        }
        Account first = accounts[Math.min(from, to)];            // luôn khóa số nhỏ trước
        Account second = accounts[Math.max(from, to)];
        synchronized (first) {
            synchronized (second) {
                if (!accounts[from].withdraw(amount)) {
                    return false;
                }
                accounts[to].deposit(amount);
                return true;
            }
        }
    }

    int total() {
        return Arrays.stream(accounts).mapToInt(Account::balance).sum();
    }

    int lowest() {
        return Arrays.stream(accounts).mapToInt(Account::balance).min().orElseThrow();
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Bank bank = new Bank(5, 1000);
        CountDownLatch start = new CountDownLatch(1);
        CountDownLatch done = new CountDownLatch(8);
        for (int t = 0; t < 8; t++) {
            Thread.startVirtualThread(() -> {
                try {
                    start.await();
                    ThreadLocalRandom random = ThreadLocalRandom.current();
                    for (int i = 0; i < 5_000; i++) {
                        bank.transfer(random.nextInt(5), random.nextInt(5), random.nextInt(1, 300));
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    done.countDown();
                }
            });
        }
        start.countDown();
        System.out.println("no deadlock: " + done.await(10, TimeUnit.SECONDS));
        System.out.println("total " + bank.total() + ", nobody below zero: " + (bank.lowest() >= 0));
    }
}
```

`total()` ở đây chỉ được gọi khi mọi luồng đã xong. Muốn xem tổng **trong lúc** đang chuyển tiền thì phải khóa hết mọi tài khoản, vì giữa `withdraw` và `deposit` tiền đang "bay" ở giữa.

</details>

---

## 14. Câu hỏi ôn tập

### Cách nghĩ

<details>
<summary><b>Câu 1:</b> Lỗi nhiều luồng cần những điều kiện nào?</summary>

Có dữ liệu dùng chung, dữ liệu đó bị sửa, và không có gì điều phối.

</details>

<details>
<summary><b>Câu 2:</b> Bốn bậc an toàn theo thứ tự ưu tiên là gì?</summary>

Không dùng chung, bất biến, công cụ có sẵn, khóa. Đi từ trái sang phải, bậc nào dùng được thì dừng ở đó. Tự viết khóa là lựa chọn cuối cùng, vì dễ sai nhất.

</details>

<details>
<summary><b>Câu 3:</b> Thread-safe nghĩa là gì?</summary>

Nhiều luồng dùng cùng lúc mà kết quả luôn đúng, người gọi không cần tự khóa.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao biến cục bộ an toàn?</summary>

Nó nằm trên stack của từng luồng, luồng khác không thấy được. (Đối tượng nó trỏ tới thì chỉ an toàn khi không đưa ra ngoài.)

</details>

<details>
<summary><b>Câu 5:</b> Cộng tổng bằng nhiều luồng mà không cần khóa thế nào?</summary>

Mỗi luồng cộng vào biến riêng rồi trả kết quả, một luồng gộp lại.

</details>

### Bất biến

<details>
<summary><b>Câu 6:</b> Vì sao đối tượng bất biến luôn an toàn?</summary>

Không ai sửa được nên không có gì để tranh. Muốn "đổi" thì tạo đối tượng mới, người đang cầm bản cũ vẫn thấy bản cũ nguyên vẹn.

</details>

<details>
<summary><b>Câu 7:</b> Viết lớp bất biến cần những gì?</summary>

Trường `private final`, không setter, không cho kế thừa, sao chép collection và mảng khi nhận vào và khi trả ra.

</details>

<details>
<summary><b>Câu 8:</b> <code>record</code> có luôn bất biến không?</summary>

Không, nếu bên trong có đối tượng sửa được như `ArrayList`. Ví dụ `record Cart(List<String> items)`. Chép lại trong constructor bằng `items = List.copyOf(items)` là ổn.

</details>

<details>
<summary><b>Câu 9:</b> Trường <code>final List</code> có an toàn với nhiều luồng không?</summary>

Không. `final` chỉ khóa tham chiếu, nội dung vẫn sửa được. Hai luồng cùng `add` vào vẫn mất phần tử như thường. Phải thay bằng danh sách an toàn, hoặc `List.copyOf` nếu không cần sửa.

</details>

<details>
<summary><b>Câu 10:</b> Cập nhật cấu hình đang chạy mà không cần khóa thế nào?</summary>

Giữ một tham chiếu `volatile` tới đối tượng bất biến, rồi thay cả đối tượng.

</details>

<details>
<summary><b>Câu 11:</b> Hai trường <code>volatile</code> có thay đổi cùng lúc được không?</summary>

Không. Luồng khác có thể thấy một trường mới, một trường cũ.

</details>

### ThreadLocal

<details>
<summary><b>Câu 12:</b> <code>ThreadLocal</code> là gì?</summary>

Biến mà mỗi luồng có một giá trị riêng. Giống mỗi nhân viên có một ngăn tủ riêng: cùng tên gọi "ngăn tủ của tôi" nhưng mở ra thấy đồ khác nhau.

</details>

<details>
<summary><b>Câu 13:</b> Dùng <code>ThreadLocal</code> khi nào?</summary>

Khi cần mang thông tin của yêu cầu hiện tại xuyên qua nhiều hàm, như người dùng hay mã theo dõi.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao phải gọi <code>remove()</code>?</summary>

Luồng trong đội được dùng lại, yêu cầu sau sẽ thấy dữ liệu của yêu cầu trước, và bộ nhớ không được thu hồi.

</details>

<details>
<summary><b>Câu 15:</b> <code>ThreadLocal</code> có đi theo sang luồng khác trong <code>@Async</code> không?</summary>

Không. Phải lấy giá trị ra trước rồi truyền vào. Trong Spring có thể gắn một `TaskDecorator` để tự chép giá trị sang luồng mới.

</details>

<details>
<summary><b>Câu 16:</b> Trong Spring có gì dùng <code>ThreadLocal</code>?</summary>

Người dùng hiện tại của Spring Security, giao dịch của `@Transactional`, MDC của thư viện log.

</details>

### Spring Boot

<details>
<summary><b>Câu 17:</b> Vì sao code Spring Boot luôn là code nhiều luồng?</summary>

Mỗi yêu cầu chạy trên một luồng, còn mỗi bean chỉ có một đối tượng dùng chung.

</details>

<details>
<summary><b>Câu 18:</b> Không được để gì trong trường của <code>@Service</code>?</summary>

Dữ liệu riêng của từng yêu cầu: người dùng, giỏ hàng, kết quả tạm.

</details>

<details>
<summary><b>Câu 19:</b> <code>synchronized</code> có chống bán trùng khi chạy hai máy chủ không?</summary>

Không. Phải khóa ở database hoặc một hệ thống dùng chung. Mỗi máy chủ là một máy ảo Java riêng, có ổ khóa riêng. Xem [bài về race condition trong database](../../system-design/01-race-condition.md).

</details>

<details>
<summary><b>Câu 20:</b> Vì sao không gọi API khi đang giữ khóa?</summary>

Khóa bị giữ suốt thời gian chờ, mọi luồng khác phải xếp hàng.

</details>

### Kiểm tra

<details>
<summary><b>Câu 21:</b> Vì sao test nhiều luồng chạy xanh một lần chưa nói lên gì?</summary>

Lỗi phụ thuộc vào thứ tự các luồng, có thể chỉ xuất hiện rất hiếm.

</details>

<details>
<summary><b>Câu 22:</b> Ba mẹo để lỗi nhiều luồng lộ ra?</summary>

Cho xuất phát cùng lúc bằng latch, lặp nhiều vòng, kiểm tra điều luôn phải đúng.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao không dùng <code>Thread.sleep</code> để chờ trong test?</summary>

Máy chậm thì sai oan, máy nhanh thì phí thời gian. Chờ bằng `join`, latch hoặc `get` có thời hạn.

</details>

### Tìm lỗi

<details>
<summary><b>Câu 24:</b> Thread dump là gì?</summary>

Ảnh chụp trạng thái và ngăn xếp của mọi luồng tại một thời điểm.

</details>

<details>
<summary><b>Câu 25:</b> Lấy thread dump bằng gì?</summary>

`jstack <pid>` hoặc `jcmd <pid> Thread.print`. Lấy `<pid>` bằng lệnh `jps`. Trong container thì `docker exec TÊN jstack 1`, với điều kiện image có JDK.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao nên chụp nhiều lần?</summary>

Để biết luồng nào thật sự đứng yên một chỗ, không phải tình cờ đi ngang qua.

</details>

<details>
<summary><b>Câu 27:</b> Chương trình đứng, CPU gần 0 thì nghi gì?</summary>

Deadlock, hoặc các luồng đang chờ khóa, mạng, kết nối. Tìm trong thread dump dòng `Found one Java-level deadlock`, rồi tới các luồng `BLOCKED` và `WAITING`.

</details>

<details>
<summary><b>Câu 28:</b> Chương trình đứng, CPU 100% thì nghi gì?</summary>

Vòng lặp vô tận hoặc busy waiting. Chụp vài lần, luồng nào luôn `RUNNABLE` ở cùng một chỗ chính là thủ phạm. Cũng có thể là bộ dọn rác chạy liên tục vì gần hết bộ nhớ.

</details>

<details>
<summary><b>Câu 29:</b> Rất nhiều luồng <code>BLOCKED</code> ở cùng một dòng nghĩa là gì?</summary>

Chúng tranh nhau một khóa, và người giữ khóa đang giữ quá lâu.

</details>

<details>
<summary><b>Câu 30:</b> Nên thêm luồng để tăng tốc khi nào?</summary>

Khi đã đo và biết việc đó chia nhỏ được, hoặc phần lớn thời gian là chờ.

</details>

---

| [« Bài 9: Virtual thread](./09-virtual-threads.md) | [Về đầu trang](#bài-10-viết-code-nhiều-luồng-cho-đúng-best-practices) | [Về lộ trình Đa luồng »](./01-threads.md#10-lộ-trình-10-bài-đa-luồng) |
| :--- | :---: | ---: |
