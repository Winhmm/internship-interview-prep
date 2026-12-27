# Bài 5: Rò rỉ bộ nhớ và bốn loại tham chiếu (Memory Leaks)

> **Java Core · JVM · Bài 5/6**
>
> Java có bộ dọn rác, vậy sao vẫn hết bộ nhớ? Vì GC chỉ dọn thứ **không ai giữ**. Nếu chính code của bạn cứ giữ khư khư những thứ không bao giờ dùng lại, GC bó tay. Đó là rò rỉ bộ nhớ kiểu Java: không phải quên trả, mà là **quên buông**. Bài này chỉ mặt bảy thủ phạm hay gặp, cho bạn xem từng cái rò rỉ thật, rồi giới thiệu bốn mức giữ mà Java cho phép.

**Sau bài này bạn sẽ nắm được:**

- [x] Định nghĩa rò rỉ bộ nhớ trong Java, và phân biệt với "dùng nhiều bộ nhớ"
- [x] Nhận ra bảy khuôn mẫu gây rò rỉ khi đọc code
- [x] Hiểu strong, soft, weak, phantom và khi nào dùng
- [x] Dùng `WeakHashMap` đúng chỗ, không dùng nhầm làm cache
- [x] Có quy trình năm bước khi máy chủ báo hết bộ nhớ

**Bản đồ bài học:**

```mermaid
mindmap
  root((Rò rỉ))
    Là gì
      Vẫn có người giữ
      Nhưng không ai dùng
    Thủ phạm
      static collection
      Cache không giới hạn
      Listener không hủy
      ThreadLocal
      Khóa hỏng của HashMap
      Inner class
      Không close
    Bốn mức giữ
      Strong
      Soft
      Weak
      Phantom
    Tìm ra
      Biểu đồ răng cưa
      Heap dump
      Ai đang giữ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tủ đồ của bà ngoại**: cái gì cũng cất, "biết đâu có lúc cần". Người dọn nhà không dám vứt, vì đồ vẫn **có chủ**.
> 2. Khi dạy, chạy ví dụ ở [mục 2.1](#21-static-collection-chỉ-thêm-không-bớt) với `-Xmx64m`, rồi hỏi: "GC có làm việc không? Vì sao nó không cứu được?".
> 3. Mỗi khi viết `static Map` hoặc `static List`, tự hỏi ngay: **ai sẽ xóa phần tử khỏi đây, và khi nào?** Không trả lời được là đang viết một chỗ rò rỉ.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 4: Garbage Collection](./04-garbage-collection.md), [equals và hashCode](../collections/08-equals-and-hash-code.md), [Lớp lồng nhau](../oop/10-nested-classes.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Rò rỉ là gì?](#1-rò-rỉ-là-gì)
2. [Bảy thủ phạm](#2-bảy-thủ-phạm)
3. [Quy trình năm bước khi hết bộ nhớ](#3-quy-trình-năm-bước-khi-hết-bộ-nhớ)
4. [Bốn mức giữ](#4-bốn-mức-giữ)
5. [WeakHashMap](#5-weakhashmap)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Ví dụ tổng hợp: sửa một lớp rò rỉ ba chỗ](#7-ví-dụ-tổng-hợp-sửa-một-lớp-rò-rỉ-ba-chỗ)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Nhà bà ngoại Tí có một **cái tủ thần kỳ**: chỉ có vào, không có ra.

Túi ni lông, hộp bánh, dây thun, thiệp cưới năm 1998. Bà cất hết. *"Biết đâu có lúc cần."* Tháng nào cô giúp việc cũng dọn nhà rất sạch, nhưng **không đụng tới cái tủ**: đồ trong tủ là đồ có chủ.

Năm đầu, chẳng ai để ý. Năm thứ ba, tủ tràn ra phòng khách. Năm thứ năm, muốn vào nhà phải lách người.

Cô giúp việc không lười. Cô chỉ không có quyền vứt đồ **bà vẫn đang giữ**.

Con gái bà đề nghị dán nhãn, từ chặt tới lỏng:

- **"Của tôi, cấm đụng"**: đồ đang dùng.
- **"Giữ hộ, chật quá thì vứt"**: báo cũ.
- **"Không ai xài nữa thì vứt"**: cái ly của khách, khách về là dọn.
- **"Vứt rồi thì báo tôi một tiếng"**: để bà gạch tên khỏi sổ.

Đối chiếu sang Java:

- Cô giúp việc là **GC**. Cái tủ là **`static List`**.
- Đồ có chủ mà không ai dùng là **rò rỉ bộ nhớ**.
- Bốn loại nhãn là **strong, soft, weak, phantom reference**.

![Tủ của bà ngoại chỉ có vào không có ra, cô giúp việc không dám đụng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/05-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Memory leak** | Đối tượng không còn cần nhưng vẫn bị giữ | Đồ trong tủ bà ngoại |
| **Strong reference** | Tham chiếu bình thường, giữ chặt | "Của tôi, cấm đụng" |
| **`SoftReference`** | GC chỉ dọn khi sắp hết bộ nhớ | "Chật quá thì vứt" |
| **`WeakReference`** | GC dọn ngay lần tới, nếu không còn ai giữ chặt | "Không ai xài nữa thì vứt" |
| **`PhantomReference`** | Không lấy lại được, chỉ để được báo khi đã dọn | "Vứt rồi báo tôi" |
| **Listener** | Đối tượng đăng ký nhận thông báo | Người đăng ký nhận báo |
| **Heap dump** | Ảnh chụp toàn bộ heap ra file | Ảnh chụp cả căn nhà |
| **Retained size** | Bỏ đối tượng này thì thu lại được bao nhiêu | Vứt cái tủ thì rộng ra mấy mét |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 2.3, 3 | Nhận ra và tránh những lỗi rò rỉ phổ biến nhất |
| **Lần hai** | 2.4, 2.5, 2.6, 5, 7 | Biết cách truy tìm trong dự án thật |
| **Khi ôn phỏng vấn** | 4, 6 | Trả lời câu hỏi về bốn loại tham chiếu, `WeakHashMap` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Rò rỉ là gì?

![Biểu đồ răng cưa: khỏe mạnh thì đáy đi ngang, rò rỉ thì đáy dâng dần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/05-sawtooth.png)

Bộ nhớ của ứng dụng khỏe mạnh có hình **răng cưa**: lên dần khi làm việc, tụt xuống sau mỗi lần dọn. Đừng nhìn đỉnh, hãy nhìn **đáy**:

- Đáy đi ngang: khỏe mạnh, dù đỉnh có cao.
- Đáy **dâng dần** qua hàng giờ: rò rỉ.
- Đáy cao ngay từ đầu nhưng đi ngang: không rò rỉ, chỉ là ứng dụng cần nhiều bộ nhớ.

---

## 2. Bảy thủ phạm

### 2.1. static collection chỉ thêm không bớt

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static class AuditLog {
        private static final List<String> ENTRIES = new ArrayList<>();       // sống tới cuối chương trình

        static void record(String line) {
            ENTRIES.add(line);                                               // có vào, không có ra
        }
    }

    public static void main(String[] args) {
        int handled = 0;
        try {
            while (true) {
                AuditLog.record("request " + handled + " " + "x".repeat(1000));
                handled++;
            }
        } catch (OutOfMemoryError e) {
            AuditLog.ENTRIES.clear();
            System.out.println("died after " + (handled > 10_000 ? "tens of thousands of" : "few") + " requests");
        }
    }
}
```

```console
$ java -Xmx64m Main
died after tens of thousands of requests
```

Chạy thử vài trăm yêu cầu trên máy mình thì chẳng thấy gì. Lên thật, vài ngày sau mới sập. **Sửa:** ghi ra file hoặc database, hoặc chỉ giữ `n` dòng gần nhất.

### 2.2. Cache không giới hạn

`Map<Long, User> cache` cứ thêm mãi cũng chính là trường hợp trên, chỉ khác là có tên đẹp hơn. Cache thật phải có **số phần tử tối đa** và **hạn dùng**. Dùng Caffeine hoặc [cache của Spring](../../spring-boot/advanced/08-caching-async-and-scheduling.md), hoặc tự viết LRU như [bài 4](./04-garbage-collection.md#123-khó-cache-có-giới-hạn).

### 2.3. Đăng ký mà không hủy đăng ký

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    interface Listener {
        void onPrice(int price);
    }

    static class Market {                                       // sống suốt chương trình
        final List<Listener> listeners = new ArrayList<>();

        void subscribe(Listener l) {
            listeners.add(l);
        }

        void unsubscribe(Listener l) {
            listeners.remove(l);
        }
    }

    static class Screen implements AutoCloseable {
        private final Market market;
        private final Listener listener = price -> { };

        Screen(Market market) {
            this.market = market;
            market.subscribe(listener);
        }

        @Override
        public void close() {
            market.unsubscribe(listener);                       // có vào thì có ra
        }
    }

    public static void main(String[] args) {
        Market market = new Market();
        for (int i = 0; i < 100; i++) {
            new Screen(market);                                 // người dùng mở rồi đóng, quên close
        }
        System.out.println("leaked listeners: " + market.listeners.size());
        market.listeners.clear();
        for (int i = 0; i < 100; i++) {
            try (Screen s = new Screen(market)) {
                s.hashCode();
            }
        }
        System.out.println("after closing properly: " + market.listeners.size());
    }
}
```

**Kết quả:**

```text
leaked listeners: 100
after closing properly: 0
```

Một lưu ý nhỏ: phải giữ listener trong một biến để hủy. Viết `unsubscribe(price -> { })` là đưa một lambda **khác**, không xóa được cái cũ.

### 2.4. ThreadLocal trong thread pool

`ThreadLocal` cất dữ liệu riêng cho từng luồng. Trong [thread pool](../multithreading/06-executor-service.md), luồng **không bao giờ chết**, nên dữ liệu cũng vậy:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    static final ThreadLocal<String> USER = new ThreadLocal<>();

    static void handle(String user, boolean cleanUp) {
        if (user != null) {
            USER.set(user);
        }
        try {
            System.out.println("current user: " + USER.get());
        } finally {
            if (cleanUp) {
                USER.remove();
            }
        }
    }

    public static void main(String[] args) throws Exception {
        try (ExecutorService pool = Executors.newFixedThreadPool(1)) {
            pool.submit(() -> handle("An", false)).get();
            pool.submit(() -> handle(null, true)).get();         // khách chưa đăng nhập
            pool.submit(() -> handle(null, true)).get();
        }
    }
}
```

**Kết quả:**

```text
current user: An
current user: An
current user: null
```

Không chỉ rò rỉ bộ nhớ mà còn **rò rỉ thông tin**: khách chưa đăng nhập được coi là An. Luôn `remove()` trong `finally`. `SecurityContextHolder` của Spring Security cũng dùng `ThreadLocal`, và có một filter chuyên dọn sau mỗi yêu cầu.

### 2.5. Khóa của HashMap bị đổi, hoặc thiếu equals

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static class BadKey {                                    // không có equals và hashCode
        final String name;

        BadKey(String name) {
            this.name = name;
        }
    }

    record GoodKey(String name) {
    }

    public static void main(String[] args) {
        Map<BadKey, String> bad = new HashMap<>();
        Map<GoodKey, String> good = new HashMap<>();
        for (int i = 0; i < 1000; i++) {
            bad.put(new BadKey("An"), "x");                  // tưởng là ghi đè
            good.put(new GoodKey("An"), "x");
        }
        System.out.println(bad.size() + " " + good.size());
    }
}
```

**Kết quả:**

```text
1000 1
```

Mỗi lần `put` là một khóa mới, và không bao giờ lấy ra được. Dùng `record` làm khóa là hết.

### 2.6. Inner class và tài nguyên không đóng

- **Inner class** giữ sợi dây `this$0` tới đối tượng ngoài. Ví dụ đo được ở [Lớp lồng nhau mục 6.1](../oop/10-nested-classes.md#61-inner-class-làm-rò-rỉ-bộ-nhớ-thế-nào). Sửa: thêm `static`.
- **Kết nối, file, stream** không `close()`: giữ cả bộ nhớ trong Java lẫn tài nguyên bên ngoài. Sửa: [try-with-resources](../exceptions/05-try-with-resources.md).

### 2.7. Bảng nhận diện nhanh

| Thấy trong code | Hỏi ngay |
| :--- | :--- |
| `static Map`, `static List` có `add`, `put` | Ai `remove`? Khi nào? |
| `addListener`, `subscribe`, `register` | `remove`, `unsubscribe` ở đâu? |
| `ThreadLocal.set` | `remove()` trong `finally` chưa? |
| `map.put(obj, ...)` với lớp tự viết | Có `equals`, `hashCode` không? |
| `scheduleAtFixedRate(...)` | Có hủy khi không cần nữa không? |
| `new FileInputStream`, `getConnection` | Nằm trong `try (...)` chưa? |

---

## 3. Quy trình năm bước khi hết bộ nhớ

![Năm bước: xác nhận, chụp, xem lớp nhiều nhất, tìm người giữ, sửa và theo dõi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/05-steps.png)

1. **Xác nhận** là rò rỉ: xem đáy của biểu đồ, hoặc chạy `jcmd <pid> GC.class_histogram` hai lần cách nhau mười phút.
2. **Chụp heap**: `jcmd <pid> GC.heap_dump /tmp/heap.hprof`. Bật sẵn `-XX:+HeapDumpOnOutOfMemoryError` thì có luôn ảnh lúc sập.
3. **Xem cái gì chiếm nhiều nhất**, bằng Eclipse MAT hoặc VisualVM. Nhìn cột *retained size*.
4. **Tìm ai đang giữ**: chức năng "Path to GC Roots". Đi ngược lên sẽ gặp một `static`, một luồng, hoặc một danh sách listener.
5. **Sửa, rồi theo dõi lại** cùng khoảng thời gian như trước.

Làm thử trọn quy trình này ở [bài 6](./06-tools-and-tuning.md#8-ví-dụ-tổng-hợp-truy-tìm-một-chỗ-rò-rỉ).

Ứng dụng Spring Boot mà nghi rò rỉ thì xem trước ba nơi: cache tự viết trong `@Service` (bean là singleton nên `Map` trong đó cũng như `static`), `ThreadLocal`, và tác vụ `@Async` xếp hàng dài trong hàng đợi không giới hạn.

---

## 4. Bốn mức giữ

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.lang.ref.SoftReference;
import java.lang.ref.WeakReference;

public class Main {
    public static void main(String[] args) {
        Object strong = new Object();
        WeakReference<Object> weakButHeld = new WeakReference<>(strong);
        WeakReference<Object> weak = new WeakReference<>(new Object());
        SoftReference<Object> soft = new SoftReference<>(new Object());
        System.gc();
        System.out.println("someone still holds it strongly: " + (weakButHeld.get() != null));
        System.out.println("only weak:                       " + (weak.get() != null));
        System.out.println("only soft, plenty of memory:     " + (soft.get() != null));
        System.out.println(strong.hashCode() != 0);
    }
}
```

**Kết quả:**

```text
someone still holds it strongly: true
only weak:                       false
only soft, plenty of memory:     true
true
```

| Loại | GC dọn khi nào | Dùng để | Gặp ở đâu |
| :--- | :--- | :--- | :--- |
| **Strong** | Khi không còn ai giữ chặt | Mọi biến bình thường | Khắp nơi |
| **Soft** | Khi sắp hết bộ nhớ | Cache "có thì tốt" | Ít dùng, khó đoán |
| **Weak** | Ngay lần dọn tới | Gắn thêm thông tin cho đối tượng mà không giữ nó sống | `WeakHashMap`, `ThreadLocal`, khóa trong thư viện |
| **Phantom** | Đã dọn xong mới báo | Dọn tài nguyên ngoài Java | `Cleaner`, bộ đệm trực tiếp |

![Bốn sợi dây từ chặt tới lỏng nối tới đối tượng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/05-references.png)

Với soft và weak, `get()` có thể trả về `null` bất cứ lúc nào, nên phải lấy ra biến rồi mới kiểm tra:

```java
Object value = ref.get();        // giờ có tham chiếu chặt, không mất nữa
if (value != null) { ... }
```

Viết `if (ref.get() != null) use(ref.get());` là sai: giữa hai lần gọi, GC có thể đã dọn.

---

## 5. WeakHashMap

Khóa được giữ **lỏng**: không còn ai giữ khóa thì cả cặp tự biến mất.

```java
import java.util.Map;
import java.util.WeakHashMap;

public class Main {
    static class Window {
    }

    static int sizeAfterGc(Map<?, ?> map) throws InterruptedException {
        for (int i = 0; i < 20 && map.size() > 1; i++) {
            System.gc();
            Thread.sleep(20);
        }
        return map.size();
    }

    public static void main(String[] args) throws InterruptedException {
        Map<Window, String> titles = new WeakHashMap<>();
        Window main = new Window();
        titles.put(main, "Main window");
        titles.put(new Window(), "Popup");                   // không ai giữ khóa này
        System.out.println("before " + titles.size());
        System.out.println("after  " + sizeAfterGc(titles) + " " + titles.get(main));
    }
}
```

**Kết quả:**

```text
before 2
after  1 Main window
```

Hai cái bẫy:

- Khóa là chuỗi viết sẵn `"abc"` hay số nhỏ thì **không bao giờ** bị dọn, vì String Pool và kho Integer giữ chặt.
- Giá trị trỏ ngược lại khóa thì cũng không bao giờ được dọn.

**Đừng dùng `WeakHashMap` làm cache.** Khóa thường là đối tượng tạm, lần dọn rác kế tiếp là cache trống trơn. Nó sinh ra để **gắn thông tin thêm** cho đối tượng của người khác.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Rò rỉ trong Java khác trong C thế nào?

Trong C, rò rỉ là mất địa chỉ, không ai trả được nữa. Trong Java, rò rỉ là **vẫn còn địa chỉ**, chỉ là không ai dùng. Vì vậy trong Java luôn **tìm được thủ phạm**: có người đang giữ, chỉ cần đi ngược lên.

### 6.2. ArrayList.clear() rồi có còn chiếm chỗ không?

Các phần tử được thả ra. Nhưng mảng bên trong vẫn **giữ nguyên kích thước lớn nhất** từng có. Danh sách từng chứa mười triệu phần tử, sau `clear()` vẫn giữ mảng 40 MB. Muốn trả lại thì tạo danh sách mới, hoặc gọi `trimToSize()`.

### 6.3. subList và substring có giữ bản gốc không?

`list.subList(0, 10)` là khung nhìn, giữ **cả** danh sách gốc. Cất lâu dài thì chép ra: `new ArrayList<>(list.subList(0, 10))`. Còn `substring` thì từ Java 7 đã chép riêng, không giữ chuỗi gốc nữa.

### 6.4. Cleaner là gì?

Thay thế hiện đại cho `finalize`, dựa trên phantom reference: đăng ký một việc để làm sau khi đối tượng bị dọn. Dùng như **lưới an toàn** khi người dùng thư viện quên `close()`, không thay thế cho `close()`.

### 6.5. Rò rỉ khi triển khai lại nhiều lần

Trên Tomcat, bỏ ứng dụng cũ mà còn một luồng của nó đang chạy thì cả class loader cũ bị giữ, kéo theo hàng nghìn lớp. Lặp vài lần là hết metaspace. Chạy bằng container, mỗi lần triển khai một tiến trình mới, thì không gặp chuyện này.

---

## 7. Ví dụ tổng hợp: sửa một lớp rò rỉ ba chỗ

Lớp quản lý phiên đăng nhập, sau khi sửa ba chỗ rò rỉ:

```java
import java.util.Iterator;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.function.LongSupplier;

class SessionStore {
    record Session(String user, long lastUsed) {
    }

    private final Map<String, Session> sessions = new LinkedHashMap<>(16, 0.75f, true);
    private final int maxSessions;                                   // 1. có giới hạn số lượng
    private final long ttlMillis;                                    // 2. có hạn dùng
    private final LongSupplier clock;                                // nhận đồng hồ để kiểm thử được

    SessionStore(int maxSessions, long ttlMillis, LongSupplier clock) {
        this.maxSessions = maxSessions;
        this.ttlMillis = ttlMillis;
        this.clock = clock;
    }

    synchronized void login(String token, String user) {
        evictExpired();
        sessions.put(token, new Session(user, clock.getAsLong()));
        if (sessions.size() > maxSessions) {
            Iterator<String> oldest = sessions.keySet().iterator();
            oldest.next();
            oldest.remove();
        }
    }

    synchronized String userOf(String token) {
        evictExpired();
        Session s = sessions.get(token);
        if (s == null) {
            return null;
        }
        sessions.put(token, new Session(s.user(), clock.getAsLong()));
        return s.user();
    }

    synchronized void logout(String token) {                         // 3. có đường ra rõ ràng
        sessions.remove(token);
    }

    private void evictExpired() {
        long limit = clock.getAsLong() - ttlMillis;
        sessions.values().removeIf(s -> s.lastUsed() < limit);
    }

    synchronized int size() {
        return sessions.size();
    }
}

public class Main {
    static long now = 0;

    public static void main(String[] args) {
        SessionStore store = new SessionStore(1000, 30 * 60_000, () -> now);
        for (int i = 0; i < 50_000; i++) {
            store.login("token" + i, "user" + i);
        }
        System.out.println("after 50000 logins: " + store.size());
        System.out.println(store.userOf("token49999"));
        now += 31 * 60_000;                                          // 31 phút trôi qua
        System.out.println(store.userOf("token49999") + ", size " + store.size());
    }
}
```

**Kết quả:**

```text
after 50000 logins: 1000
user49999
null, size 0
```

Bản cũ chỉ có `login` thêm vào một `static HashMap`. Người dùng đóng trình duyệt chứ ít ai bấm "Đăng xuất", nên phiên cứ chất đống. Ba câu hỏi cho mọi nơi cất dữ liệu trong bộ nhớ: **tối đa bao nhiêu, giữ bao lâu, ra bằng đường nào**.

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Khóa là chuỗi viết sẵn

```java
import java.util.Map;
import java.util.WeakHashMap;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Map<String, Integer> map = new WeakHashMap<>();
        map.put("literal", 1);
        map.put(new String("temporary"), 2);
        for (int i = 0; i < 20 && map.size() > 1; i++) {
            System.gc();
            Thread.sleep(20);
        }
        System.out.println(map);
    }
}
```

**Kết quả:**

```text
{literal=1}
```

`"literal"` nằm trong String Pool, có người giữ chặt. Chuỗi tạo bằng `new` thì không.

### 8.2. Ai giữ ai?

```java
import java.lang.ref.WeakReference;
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> big = new ArrayList<>();
        for (int i = 0; i < 1000; i++) {
            big.add(i);
        }
        WeakReference<List<Integer>> tag = new WeakReference<>(big);
        List<Integer> firstThree = big.subList(0, 3);
        big = null;
        System.gc();
        System.out.println(firstThree + " big alive: " + (tag.get() != null));
    }
}
```

**Kết quả:**

```text
[0, 1, 2] big alive: true
```

Giữ ba phần tử mà kéo theo cả nghìn, vì `subList` là khung nhìn.

### 8.3. remove có xóa được không?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Runnable> listeners = new ArrayList<>();
        listeners.add(() -> System.out.println("hi"));
        listeners.remove((Runnable) () -> System.out.println("hi"));
        System.out.println(listeners.size());
        Runnable same = () -> System.out.println("hi");
        listeners.add(same);
        listeners.remove(same);
        System.out.println(listeners.size());
    }
}
```

**Kết quả:**

```text
1
1
```

Hai lambda viết giống hệt nhau vẫn là hai đối tượng khác nhau.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `static Map` làm cache không giới hạn | Dùng Caffeine hoặc LRU có hạn |
| 2 | `ThreadLocal` không `remove()` | Rò rỉ và lẫn dữ liệu người dùng |
| 3 | Quên hủy đăng ký listener | Đối tượng cũ sống mãi, còn bị gọi nhiều lần |
| 4 | Dùng `WeakHashMap` làm cache | Mất sạch sau mỗi lần dọn |
| 5 | `if (ref.get() != null) ref.get().run()` | Có thể `null` giữa hai lần gọi. Lấy ra biến trước |
| 6 | Tăng `-Xmx` thay vì tìm chỗ rò | Sập muộn hơn, và GC lâu hơn |
| 7 | Kết luận rò rỉ khi thấy heap 80% | Phải nhìn đáy sau khi dọn, không nhìn đỉnh |
| 8 | Khóa của `Map` là lớp không có `equals` | Thêm mãi không trùng. Dùng record |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Rò rỉ trong Java: **vẫn có người giữ, nhưng không ai dùng**.
> - Dấu hiệu: **đáy** của biểu đồ răng cưa dâng dần.
> - Thủ phạm: `static` collection, cache không giới hạn, listener, `ThreadLocal`, khóa thiếu `equals`, inner class, tài nguyên không đóng.
> - Bốn mức: **strong**, **soft** (sắp hết mới dọn), **weak** (dọn ngay), **phantom** (chỉ để biết đã dọn).
> - `WeakHashMap` để gắn thêm thông tin, không phải để làm cache.
> - Mỗi nơi cất dữ liệu phải trả lời: tối đa bao nhiêu, giữ bao lâu, ra đường nào.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chỉ mặt thủ phạm

Mỗi đoạn dưới rò rỉ vì sao?

```java
// (a)
@Service
class ReportService {
    private final Map<String, byte[]> generated = new HashMap<>();
    byte[] get(String id) { return generated.computeIfAbsent(id, this::render); }
}
// (b)
static final ThreadLocal<byte[]> BUFFER = ThreadLocal.withInitial(() -> new byte[10_000_000]);
// (c)
scheduler.scheduleAtFixedRate(() -> refresh(userId), 0, 1, TimeUnit.MINUTES);   // gọi mỗi lần đăng nhập
```

<details>
<summary><b>Gợi ý</b></summary>

Với mỗi đoạn, hỏi: thứ gì được thêm vào, và có bao giờ được lấy ra?

</details>

<details>
<summary><b>Lời giải</b></summary>

- (a) Bean là singleton, nên `generated` sống suốt chương trình và lớn mãi. Dùng `@Cacheable` với cache có giới hạn.
- (b) Mỗi luồng trong pool giữ 10 MB mãi mãi. 200 luồng là 2 GB. Tạo mảng khi cần, hoặc dùng bộ đệm nhỏ.
- (c) Mỗi lần đăng nhập thêm một tác vụ không bao giờ hủy. Giữ `ScheduledFuture` và `cancel` khi đăng xuất, hoặc dùng một tác vụ chung duyệt mọi người đang online.

</details>

### 11.2. Vừa: Giữ n dòng gần nhất

Sửa `AuditLog` ở mục 2.1 để chỉ giữ 3 dòng gần nhất, an toàn với nhiều luồng.

**Kết quả cần in ra** sau khi ghi 1 tới 5:

```text
[line 3, line 4, line 5]
```

<details>
<summary><b>Gợi ý</b></summary>

`ArrayDeque`, thêm vào cuối, quá giới hạn thì `removeFirst`. Đặt `synchronized` cho cả ghi và đọc.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.List;

public class Main {
    static class AuditLog {
        private final int max;
        private final Deque<String> entries = new ArrayDeque<>();

        AuditLog(int max) {
            this.max = max;
        }

        synchronized void record(String line) {
            entries.addLast(line);
            if (entries.size() > max) {
                entries.removeFirst();
            }
        }

        synchronized List<String> recent() {
            return List.copyOf(entries);
        }
    }

    public static void main(String[] args) {
        AuditLog log = new AuditLog(3);
        for (int i = 1; i <= 5; i++) {
            log.record("line " + i);
        }
        System.out.println(log.recent());
    }
}
```

</details>

### 11.3. Khó: Listener tự gỡ

Viết `EventBus` giữ listener bằng `WeakReference`: chủ của listener biến mất thì listener tự bị gỡ, không cần gọi `unsubscribe`.

**Kết quả cần in ra:** số listener nhận được tin trước và sau khi một chủ biến mất:

```text
2
1 true
```

<details>
<summary><b>Gợi ý</b></summary>

Danh sách `List<WeakReference<Consumer<String>>>`. Khi phát tin, `removeIf(ref -> ref.get() == null)` rồi gọi những cái còn lại. Người đăng ký phải tự giữ listener trong một biến.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.ref.WeakReference;
import java.util.ArrayList;
import java.util.List;
import java.util.function.Consumer;

public class Main {
    static class EventBus {
        private final List<WeakReference<Consumer<String>>> listeners = new ArrayList<>();

        void subscribe(Consumer<String> l) {
            listeners.add(new WeakReference<>(l));
        }

        int publish(String event) {
            listeners.removeIf(r -> r.get() == null);
            int delivered = 0;
            for (WeakReference<Consumer<String>> r : listeners) {
                Consumer<String> l = r.get();              // lấy ra biến rồi mới dùng
                if (l != null) {
                    l.accept(event);
                    delivered++;
                }
            }
            return delivered;
        }
    }

    static class Screen {
        private int received = 0;
        private final Consumer<String> listener = e -> received++;     // chủ giữ chặt listener

        Screen(EventBus bus) {
            bus.subscribe(listener);
        }
    }

    public static void main(String[] args) throws InterruptedException {
        EventBus bus = new EventBus();
        Screen a = new Screen(bus);
        Screen b = new Screen(bus);
        System.out.println(bus.publish("one"));
        b = null;
        int delivered = 2;
        for (int i = 0; i < 20 && delivered == 2; i++) {
            System.gc();
            Thread.sleep(20);
            delivered = bus.publish("two");
        }
        System.out.println(delivered + " " + (a.received > 0));
    }
}
```

Tiện, nhưng có mặt trái: thời điểm gỡ không đoán được, và nếu ai đó viết `bus.subscribe(e -> ...)` không giữ lại thì listener biến mất bất ngờ. Vì vậy cách rõ ràng nhất vẫn là `close()`.

</details>

---

## 12. Câu hỏi ôn tập

### Rò rỉ là gì

<details>
<summary><b>Câu 1:</b> Có GC rồi sao Java vẫn rò rỉ bộ nhớ?</summary>

GC chỉ dọn thứ không ai giữ. Code giữ những đối tượng không còn dùng thì GC không được phép dọn.

</details>

<details>
<summary><b>Câu 2:</b> Rò rỉ trong Java khác trong C thế nào?</summary>

Trong C là mất địa chỉ nên không trả được. Trong Java là vẫn có tham chiếu, nên luôn tìm được ai đang giữ.

</details>

<details>
<summary><b>Câu 3:</b> Nhìn biểu đồ bộ nhớ thế nào để biết có rò rỉ?</summary>

Nhìn đáy sau mỗi lần dọn. Đáy dâng dần qua thời gian là rò rỉ. Đỉnh cao thì không nói lên gì.

</details>

<details>
<summary><b>Câu 4:</b> Heap luôn ở 70% nhưng đáy đi ngang thì sao?</summary>

Không phải rò rỉ. Ứng dụng cần chừng đó bộ nhớ.

</details>

### Thủ phạm

<details>
<summary><b>Câu 5:</b> Vì sao <code>static List</code> nguy hiểm?</summary>

Nó là GC root, sống tới cuối chương trình. Thêm mà không bớt thì chỉ có lớn lên.

</details>

<details>
<summary><b>Câu 6:</b> Một <code>Map</code> là thuộc tính thường của <code>@Service</code> có rò rỉ được không?</summary>

Có. Bean là singleton, sống suốt chương trình, nên `Map` đó cũng như `static`.

</details>

<details>
<summary><b>Câu 7:</b> Cache cần hai giới hạn nào?</summary>

Số phần tử tối đa và hạn dùng. Thiếu cả hai thì nó là rò rỉ có tên đẹp.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao phải hủy đăng ký listener?</summary>

Nơi phát sự kiện giữ listener, listener giữ đối tượng chủ. Không hủy thì chủ không bao giờ được dọn.

</details>

<details>
<summary><b>Câu 9:</b> Hủy đăng ký bằng một lambda viết lại y hệt có được không?</summary>

Không, đó là đối tượng khác. Phải giữ lambda trong biến và dùng lại đúng biến đó.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao <code>ThreadLocal</code> hay rò rỉ trong máy chủ web?</summary>

Luồng trong pool không chết, nên dữ liệu gắn với luồng cũng còn mãi. Phải `remove()` trong `finally`.

</details>

<details>
<summary><b>Câu 11:</b> Ngoài bộ nhớ, quên <code>ThreadLocal.remove()</code> còn gây chuyện gì?</summary>

Yêu cầu sau chạy trên cùng luồng đọc được dữ liệu của người trước, có thể lộ thông tin.

</details>

<details>
<summary><b>Câu 12:</b> Khóa của <code>HashMap</code> không có <code>equals</code> thì sao?</summary>

Mỗi lần `put` là một phần tử mới, không ghi đè, và không lấy ra được. Map lớn mãi.

</details>

<details>
<summary><b>Câu 13:</b> Inner class gây rò rỉ bằng cách nào?</summary>

Nó giữ tham chiếu ẩn tới đối tượng ngoài. Ai giữ inner thì giữ luôn đối tượng ngoài. Thêm `static` là hết.

</details>

<details>
<summary><b>Câu 14:</b> <code>list.subList(0, 3)</code> giữ bao nhiêu phần tử trong bộ nhớ?</summary>

Cả danh sách gốc, vì nó chỉ là khung nhìn. Muốn giữ lâu thì chép ra danh sách mới.

</details>

<details>
<summary><b>Câu 15:</b> Sau <code>list.clear()</code>, bộ nhớ của <code>ArrayList</code> có được trả hết không?</summary>

Phần tử thì được thả. Mảng bên trong vẫn giữ kích thước lớn nhất từng có.

</details>

### Bốn mức giữ

<details>
<summary><b>Câu 16:</b> Kể bốn loại tham chiếu, từ chặt tới lỏng?</summary>

Strong, soft, weak, phantom.

</details>

<details>
<summary><b>Câu 17:</b> Soft và weak khác nhau thế nào?</summary>

Soft chỉ bị dọn khi sắp hết bộ nhớ. Weak bị dọn ngay lần GC tới nếu không ai giữ chặt.

</details>

<details>
<summary><b>Câu 18:</b> Phantom reference dùng để làm gì?</summary>

Để biết đối tượng đã bị dọn và dọn tiếp tài nguyên ngoài Java. `get()` của nó luôn trả về `null`.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao phải lấy <code>ref.get()</code> ra biến trước khi dùng?</summary>

Giữa hai lần gọi, GC có thể dọn mất. Có biến giữ chặt thì yên tâm dùng.

</details>

<details>
<summary><b>Câu 20:</b> <code>WeakHashMap</code> giữ lỏng khóa hay giá trị?</summary>

Khóa. Không ai giữ khóa nữa thì cả cặp bị gỡ. Giá trị thì vẫn được giữ chặt.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao không dùng <code>WeakHashMap</code> làm cache?</summary>

Khóa thường là đối tượng tạm, lần dọn rác kế tiếp là mất sạch. Cache cần giới hạn rõ ràng, không cần may rủi.

</details>

<details>
<summary><b>Câu 22:</b> Khóa <code>WeakHashMap</code> là chuỗi viết sẵn thì sao?</summary>

Không bao giờ bị dọn, vì String Pool giữ chặt chuỗi đó.

</details>

<details>
<summary><b>Câu 23:</b> <code>ThreadLocal</code> dùng loại tham chiếu nào bên trong?</summary>

Khóa là weak reference, nhưng giá trị là strong. Vì vậy vẫn phải `remove()`.

</details>

<details>
<summary><b>Câu 24:</b> <code>Cleaner</code> có thay cho <code>close()</code> được không?</summary>

Không. Nó chỉ là lưới an toàn khi người dùng quên đóng, không biết khi nào mới chạy.

</details>

### Truy tìm

<details>
<summary><b>Câu 25:</b> Bước đầu tiên khi nghi rò rỉ là gì?</summary>

Xác nhận: xem đáy biểu đồ, hoặc so hai lần `GC.class_histogram` cách nhau vài phút.

</details>

<details>
<summary><b>Câu 26:</b> Chụp heap bằng lệnh gì?</summary>

`jcmd <pid> GC.heap_dump /tmp/heap.hprof`.

</details>

<details>
<summary><b>Câu 27:</b> Mở file heap dump bằng công cụ gì?</summary>

Eclipse MAT, VisualVM, hoặc IntelliJ. Xem lớp có retained size lớn nhất.

</details>

<details>
<summary><b>Câu 28:</b> "Path to GC Roots" cho biết điều gì?</summary>

Chuỗi tham chiếu từ root tới đối tượng, tức là ai đang giữ nó. Đó chính là chỗ cần sửa.

</details>

<details>
<summary><b>Câu 29:</b> Retained size khác shallow size thế nào?</summary>

Shallow là kích thước riêng của đối tượng. Retained là tổng sẽ được giải phóng nếu bỏ nó đi.

</details>

<details>
<summary><b>Câu 30:</b> Ba câu hỏi cho mọi nơi cất dữ liệu trong bộ nhớ?</summary>

Tối đa bao nhiêu, giữ bao lâu, ra bằng đường nào.

</details>

---

| [« Bài 4: Garbage Collection](./04-garbage-collection.md) | [Về đầu trang](#bài-5-rò-rỉ-bộ-nhớ-và-bốn-loại-tham-chiếu-memory-leaks) | [Bài 6: Công cụ và tinh chỉnh »](./06-tools-and-tuning.md) |
| :--- | :---: | ---: |
