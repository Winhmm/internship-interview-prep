# Bài 6: Công cụ và tinh chỉnh JVM (Tools & Tuning)

> **Java Core · JVM · Bài 6/6**
>
> Hai giờ sáng, máy chủ chậm như rùa. Bạn không có IntelliJ ở đó, không đặt được breakpoint, và không được tắt nó đi. May là JDK đã để sẵn trên máy một bộ đồ nghề: hỏi được JVM đang chạy đủ thứ mà **không cần dừng, không cần sửa code**. Bài này dạy bạn dùng bộ đồ nghề đó theo từng triệu chứng: **CPU cao**, **bị treo**, **hết bộ nhớ**, và cách đo tốc độ cho đàng hoàng.

**Sau bài này bạn sẽ nắm được:**

- [x] Dùng `jcmd` để hỏi một JVM đang chạy
- [x] Đọc thread dump, tìm ra deadlock và luồng ngốn CPU
- [x] Chụp heap và tìm lớp chiếm nhiều bộ nhớ nhất
- [x] Biết dùng JFR, VisualVM, JMH vào lúc nào
- [x] Có một bộ tham số JVM hợp lý để chạy thật, và biết vì sao chọn từng cái

**Bản đồ bài học:**

```mermaid
mindmap
  root((Công cụ JVM))
    Hỏi JVM
      jps
      jcmd
      jstat
    Bị treo
      Thread dump
      Deadlock
    Bộ nhớ
      Class histogram
      Heap dump
    CPU
      Luồng nào nóng
      JFR
    Đo
      JMH
      Đừng tự đo
    Tham số
      Heap
      GC log
      Dump khi sập
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **bác sĩ khám bệnh**: hỏi triệu chứng trước, đo rồi mới kê đơn. Không ai uống thuốc theo toa của người khác.
> 2. Làm thật từng lệnh trên một chương trình **cố tình** bị treo, bị rò rỉ. Lần đầu dùng mà là lúc máy chủ thật đang cháy thì muộn rồi.
> 3. Học thuộc đúng hai lệnh là đủ sống: `jcmd <pid> Thread.print` và `jcmd <pid> GC.heap_dump`.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 3](./03-memory-areas.md), [Bài 4](./04-garbage-collection.md), [Bài 5](./05-memory-leaks.md). Phần treo cần [Khóa và deadlock](../multithreading/04-locks-and-deadlock.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. Các lệnh đi kèm JDK đã chạy thật trên Linux, số pid và địa chỉ sẽ khác ở máy bạn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Khám theo triệu chứng](#1-khám-theo-triệu-chứng)
2. [jcmd: một công cụ thay cho năm](#2-jcmd-một-công-cụ-thay-cho-năm)
3. [Bị treo: đọc thread dump](#3-bị-treo-đọc-thread-dump)
4. [CPU cao: luồng nào?](#4-cpu-cao-luồng-nào)
5. [JFR: hộp đen máy bay](#5-jfr-hộp-đen-máy-bay)
6. [Bộ tham số để chạy thật](#6-bộ-tham-số-để-chạy-thật)
7. [Đo tốc độ cho đàng hoàng](#7-đo-tốc-độ-cho-đàng-hoàng)
8. [Ví dụ tổng hợp: truy tìm một chỗ rò rỉ](#8-ví-dụ-tổng-hợp-truy-tìm-một-chỗ-rò-rỉ)
9. [Những chi tiết hay bị hỏi](#9-những-chi-tiết-hay-bị-hỏi)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bác sĩ Hạnh có một phòng khám nhỏ. Bệnh nhân tới, câu đầu tiên của cô luôn là: *"Anh thấy thế nào?"*

Người thì **sốt cao** (CPU 100%). Người thì **đứng đơ**, gọi không thưa (bị treo). Người thì **phình bụng** (bộ nhớ tăng mãi). Ba bệnh, ba cách khám khác hẳn nhau.

Cô có ống nghe, nhiệt kế, máy chụp. Ống nghe thì áp vào là nghe ngay, bệnh nhân vẫn ngồi nói chuyện. Máy chụp thì phải **đứng yên vài giây**, nhưng nhìn thấy hết bên trong.

Có anh kia vào phòng khám đưa ra một toa thuốc: *"Tôi đọc trên mạng, người ta uống cái này khỏe lắm."* Cô Hạnh lắc đầu: *"Anh bị gì đã?"*

- Triệu chứng là **CPU cao, treo, hết bộ nhớ**.
- Ống nghe là **`jcmd`, `jstat`**: nhẹ, dùng lúc nào cũng được.
- Máy chụp là **heap dump**: chương trình phải dừng một lúc.
- Toa thuốc trên mạng là **tham số JVM chép từ bài blog**.

![Bác sĩ hỏi triệu chứng trước: sốt là CPU, đứng đơ là treo, phình bụng là bộ nhớ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/06-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **pid** | Mã số của một chương trình đang chạy | Số thứ tự bệnh nhân |
| **`jcmd`** | Công cụ hỏi và ra lệnh cho JVM đang chạy | Ống nghe đa năng |
| **Thread dump** | Bản ghi mọi luồng đang làm gì ngay lúc này | Chụp ảnh cả văn phòng: ai đang ngồi đâu |
| **Heap dump** | Bản sao toàn bộ heap ra file | Chụp X quang |
| **Histogram** | Bảng đếm: lớp nào có bao nhiêu đối tượng | Bảng thống kê |
| **JFR** | Máy ghi hoạt động của JVM, rất nhẹ | Hộp đen máy bay |
| **Profiler** | Công cụ cho biết thời gian đi vào đâu | Máy đo nhịp tim cả ngày |
| **Benchmark** | Phép đo tốc độ có kiểm soát | Cân thuốc trong phòng thí nghiệm |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Biết khám theo triệu chứng, đọc thread dump |
| **Lần hai** | 4, 5, 6 | Tìm chỗ rò rỉ, tìm luồng ngốn CPU, đặt tham số chạy thật |
| **Khi ôn phỏng vấn** | 7, 8, 9 | Dùng JMH, làm trọn một ca truy tìm |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Khám theo triệu chứng

![Bảng chẩn đoán: mỗi triệu chứng một lệnh đầu tiên và thứ cần tìm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/06-diagnose.png)

| Triệu chứng | Lệnh đầu tiên | Tìm gì |
| :--- | :--- | :--- |
| **Treo**, không trả lời, CPU thấp | `jcmd <pid> Thread.print` | `BLOCKED`, "Found one Java-level deadlock", mọi luồng cùng chờ database |
| **CPU cao** | `top -H -p <pid>` rồi `Thread.print` | Luồng nào nóng, đang ở phương thức nào. Có phải luồng GC không |
| **Bộ nhớ tăng mãi** | `jcmd <pid> GC.class_histogram` hai lần | Lớp nào tăng |
| **Sập vì hết heap** | Mở file heap dump tự chụp | Lớp có retained size lớn nhất, ai giữ nó |
| **Thỉnh thoảng khựng** | Xem GC log | Các dòng `Pause` dài |
| **Chậm nói chung** | JFR | Phương thức nóng, chờ khóa, chờ đọc ghi |

---

## 2. jcmd: một công cụ thay cho năm

Chương trình mẫu, chạy và ngồi chờ:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    record Order(int id, String item) {
    }

    static final List<Order> ORDERS = new ArrayList<>();

    public static void main(String[] args) throws InterruptedException {
        for (int i = 0; i < 50_000; i++) {
            ORDERS.add(new Order(i, "item " + i));
        }
        Thread.sleep(8_000);
    }
}
```

```console
$ jcmd
12345 Main
$ jcmd 12345 GC.class_histogram | head -8
12345:
 num     #instances         #bytes  class name (module)
-------------------------------------------------------
   1:         58078        1945248  [B (java.base@21.0.13.1)
   2:         57997        1391928  java.lang.String (java.base@21.0.13.1)
   3:         50000        1200000  Main$Order
   4:          1033         416312  [Ljava.lang.Object; (java.base@21.0.13.1)
   5:          1508         186536  java.lang.Class (java.base@21.0.13.1)
$ jcmd 12345 VM.flags
12345:
-XX:InitialHeapSize=100663296 -XX:MaxHeapSize=134217728 -XX:SoftMaxHeapSize=134217728 -XX:+UseG1GC ...
```

`jcmd` không có tham số thì liệt kê các JVM đang chạy (giống lệnh cũ `jps`). Số đứng đầu là **pid**, ở đây ghi là 12345, máy bạn sẽ khác. Dùng tên lớp chính thay cho pid cũng được. `jcmd <pid> help` in ra mọi câu hỏi được phép hỏi.

Bảng histogram đọc từ trên xuống: `#instances` là số đối tượng, `#bytes` là dung lượng. Thấy ngay 50.000 `Main$Order`, và gần 60.000 `String` cùng `byte[]` đi kèm, vì mỗi đơn có một chuỗi tên. Dòng đầu gần như lúc nào cũng là `[B` (mảng byte, ruột của `String`), đó là bình thường.

| Lệnh | Để làm gì | Lệnh cũ tương đương |
| :--- | :--- | :--- |
| `jcmd <pid> Thread.print` | Thread dump | `jstack` |
| `jcmd <pid> GC.class_histogram` | Đếm đối tượng theo lớp | `jmap -histo` |
| `jcmd <pid> GC.heap_dump file.hprof` | Chụp heap | `jmap -dump` |
| `jcmd <pid> VM.flags` | Tham số đang dùng | `jinfo` |
| `jcmd <pid> VM.native_memory` | Bộ nhớ ngoài heap | (phải bật trước) |
| `jcmd <pid> JFR.start` | Bắt đầu ghi hộp đen | |

Trong Docker: `docker exec <container> jcmd 1 Thread.print`. Pid trong container thường là 1. Lưu ý image bản `jre` **không có** `jcmd`.

---

## 3. Bị treo: đọc thread dump

### 3.1. Bắt quả tang một deadlock

```java
public class Main {
    static final Object CASHIER = new Object();
    static final Object KITCHEN = new Object();

    static void lockBoth(Object first, Object second) {
        synchronized (first) {
            try {
                Thread.sleep(200);
            } catch (InterruptedException e) {
                return;
            }
            synchronized (second) {
                System.out.println("done");
            }
        }
    }

    public static void main(String[] args) {
        Thread a = new Thread(() -> lockBoth(CASHIER, KITCHEN), "waiter-1");
        Thread b = new Thread(() -> lockBoth(KITCHEN, CASHIER), "waiter-2");
        a.setDaemon(true);
        b.setDaemon(true);
        a.start();
        b.start();
        try {
            Thread.sleep(8_000);
        } catch (InterruptedException e) {
            return;
        }
    }
}
```

```console
$ jcmd 12345 Thread.print
"waiter-1" #18 [28736] daemon prio=5 ... waiting for monitor entry
   java.lang.Thread.State: BLOCKED (on object monitor)
	at Main.lockBoth(Main.java:13)
	- waiting to lock <0x...> (a java.lang.Object)
	- locked <0x...> (a java.lang.Object)
...
Found one Java-level deadlock:
=============================
"waiter-1":
  waiting to lock monitor 0x... (object 0x..., a java.lang.Object),
  which is held by "waiter-2"

"waiter-2":
  waiting to lock monitor 0x... (object 0x..., a java.lang.Object),
  which is held by "waiter-1"
```

JVM **tự tìm ra deadlock** và viết thẳng: `waiter-1` chờ thứ `waiter-2` đang giữ, và ngược lại. Phần stack trace bên dưới cho biết đúng dòng code. Cách sửa ở [Khóa và deadlock](../multithreading/04-locks-and-deadlock.md).

### 3.2. Đọc trạng thái của luồng

| Trạng thái | Nghĩa | Có đáng lo? |
| :--- | :--- | :--- |
| `RUNNABLE` | Đang chạy, hoặc đang chờ đọc ghi mạng | Xem nó ở phương thức nào |
| `BLOCKED` | Chờ khóa `synchronized` | Nhiều luồng cùng `BLOCKED` một chỗ là nút cổ chai |
| `WAITING` | Chờ vô hạn: `wait`, `join`, `park` | Luồng rảnh trong pool luôn như vậy, bình thường |
| `TIMED_WAITING` | Chờ có hạn: `sleep`, chờ có timeout | Thường bình thường |

**Mẹo quan trọng nhất:** chụp **ba lần**, cách nhau năm giây. Luồng nào đứng yên ở cùng một dòng cả ba lần thì chính là chỗ kẹt.

Ca hay gặp nhất với Spring Boot: gần hai trăm luồng `http-nio-8080-exec-...` cùng `TIMED_WAITING` ở `HikariPool.getConnection`. Nghĩa là **hết kết nối database**. Lỗi không nằm ở luồng, mà ở chỗ nào đó giữ kết nối quá lâu. Xem [JDBC và connection pool](../jdbc/03-transactions-and-connection-pool.md).

---

## 4. CPU cao: luồng nào?

Trên Linux, đi ba bước:

1. `top -H -p <pid>` liệt kê từng **luồng**, xem luồng nào ăn CPU nhiều nhất, ghi lại số của nó, ví dụ `4711`.
2. Đổi sang hệ 16: `printf '%x\n' 4711` ra `1267`.
3. Trong thread dump, tìm `nid=0x1267`: thấy tên luồng và dòng code đang chạy.

Từ JDK 19, thread dump in `nid` theo hệ 10 (dạng `[4711]`), nên bỏ được bước 2.

Hai khả năng:

- Luồng của bạn: vòng lặp vô tận, regex tệ, sắp xếp trong vòng lặp.
- Luồng tên `GC Thread` hoặc `G1 ...`: CPU cao vì **dọn rác liên tục**, tức là vấn đề bộ nhớ đội lốt CPU. Quay lại [bài 5](./05-memory-leaks.md).

Cách nhẹ hơn, không cần Linux: hỏi thẳng từ trong Java.

```java
import java.lang.management.ManagementFactory;
import java.lang.management.ThreadMXBean;
import java.util.Arrays;
import java.util.Comparator;

public class Main {
    static volatile long sink;

    public static void main(String[] args) throws InterruptedException {
        Thread busy = new Thread(() -> {
            while (true) {
                sink++;
            }
        }, "price-calculator");
        busy.setDaemon(true);
        busy.start();
        Thread lazy = new Thread(() -> {
            try {
                Thread.sleep(60_000);
            } catch (InterruptedException e) {
                return;
            }
        }, "mail-sender");
        lazy.setDaemon(true);
        lazy.start();
        Thread.sleep(1_000);

        ThreadMXBean mx = ManagementFactory.getThreadMXBean();
        long hottest = Arrays.stream(mx.getAllThreadIds()).boxed()
                .max(Comparator.comparingLong(mx::getThreadCpuTime)).orElseThrow();
        System.out.println("hottest thread: " + mx.getThreadInfo(hottest).getThreadName());
    }
}
```

**Kết quả:**

```text
hottest thread: price-calculator
```

**Bài học kèm theo:** luôn đặt tên cho luồng và thread pool của bạn. Đọc `price-calculator` dễ hơn đọc `pool-7-thread-3` rất nhiều.

---

## 5. JFR: hộp đen máy bay

**Java Flight Recorder** ghi lại mọi thứ JVM làm (phương thức nóng, GC, chờ khóa, đọc ghi) với chi phí rất thấp, thường khoảng 1%, nên bật được cả trên máy chủ thật.

```java
public class Main {
    static double slow(int n) {
        double s = 0;
        for (int i = 1; i < n; i++) {
            s += Math.sqrt(i) / Math.log(i + 1);
        }
        return s;
    }

    public static void main(String[] args) {
        long end = System.currentTimeMillis() + 3_000;
        double total = 0;
        while (System.currentTimeMillis() < end) {
            total += slow(100_000);
        }
        System.out.println(total > 0);
    }
}
```

```console
$ java -XX:StartFlightRecording=filename=rec.jfr Main
true
$ jfr view hot-methods rec.jfr
                      Java Methods that Executes the Most
Method                                                          Samples Percent
--------------------------------------------------------------- ------- -------
Main.slow(int)                                                       75 100.00%
```

Lệnh `jfr view` in sẵn bảng phương thức nóng nhất. Mở file `.jfr` bằng **JDK Mission Control** hoặc IntelliJ thì có biểu đồ **flame graph**: thanh nào rộng là phương thức đó tốn nhiều thời gian. Bật trên máy đang chạy: `jcmd <pid> JFR.start duration=60s filename=/tmp/rec.jfr`.

---

## 6. Bộ tham số để chạy thật

```bash
java \
  -XX:MaxRAMPercentage=70 \
  -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps \
  -XX:+ExitOnOutOfMemoryError \
  -Xlog:gc*:file=/logs/gc.log:time:filecount=5,filesize=10M \
  -jar app.jar
```

| Tham số | Vì sao |
| :--- | :--- |
| `MaxRAMPercentage=70` | Dùng 70% RAM container cho heap, chừa chỗ cho phần ngoài heap ([bài 3](./03-memory-areas.md#52-container-tính-cho-đủ)) |
| `HeapDumpOnOutOfMemoryError` | Có bằng chứng để điều tra. Thư mục phải là **volume**, không thì container chết là mất |
| `ExitOnOutOfMemoryError` | Chết hẳn để Docker khởi động lại, còn hơn sống dở |
| `-Xlog:gc*` | GC log rất nhẹ, lúc cần mà không có thì tiếc |

**Không có gì thêm.** Danh sách hai mươi tham số trong bài blog cũ phần lớn đã lỗi thời hoặc giải quyết vấn đề của người khác. Quy trình đúng: đo, tìm ra vấn đề, đổi **một** tham số, đo lại.

![Vòng lặp tinh chỉnh: đo, tìm nút cổ chai, đổi một thứ, đo lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/06-tuning-loop.png)

Và nhớ thứ tự này: một câu SQL thiếu index làm chậm gấp trăm lần, còn chỉnh GC giỏi lắm được mươi phần trăm. Kiểm tra [câu truy vấn và index](../../database/sql/07-indexes.md) trước khi đụng vào JVM.

---

## 7. Đo tốc độ cho đàng hoàng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Vì sao không tự đo bằng nanoTime?

Bốn thứ phá phép đo của bạn: chưa nóng, JIT bỏ code thừa, GC chạy đúng lúc đang đo, và chương trình khác trên máy. [Bài 1](./01-overview.md#123-khó-đo-cho-đúng) có ví dụ.

### 7.2. JMH

**JMH** là công cụ chính thức của nhóm làm OpenJDK. Cần thêm thư viện `jmh-core` và `jmh-generator-annprocess`:

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 3)          // chạy nóng, không tính
@Measurement(iterations = 5)     // đo thật
@Fork(2)                         // hai JVM mới tinh, tránh ăn may
@State(Scope.Thread)
public class ConcatBenchmark {
    @Param({"10", "1000"})
    int n;

    @Benchmark
    public String plus() {
        String s = "";
        for (int i = 0; i < n; i++) s += i;
        return s;                // trả về để JIT không bỏ mất
    }

    @Benchmark
    public String builder() {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < n; i++) sb.append(i);
        return sb.toString();
    }
}
```

Kết quả có cột **Error** (sai số). Hai con số chênh nhau ít hơn sai số thì coi như bằng nhau.

### 7.3. Đo cái gì thì đáng?

Vòng lặp nhanh hơn 5 nano giây chẳng ai nhận ra. Hãy đo **thời gian trả lời của API** (trung bình, và **p95, p99**: 95% và 99% yêu cầu nhanh hơn mức này), dưới tải gần giống thật, bằng k6, JMeter hoặc Gatling.

---

## 8. Ví dụ tổng hợp: truy tìm một chỗ rò rỉ

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đi trọn quy trình năm bước của [bài 5](./05-memory-leaks.md#3-quy-trình-năm-bước-khi-hết-bộ-nhớ) trên một chương trình cố tình rò:

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static class Session {
        final byte[] data = new byte[1_000];
    }

    static class SessionRegistry {
        private static final Map<Integer, Session> ALL = new HashMap<>();

        static void open(int id) {
            ALL.put(id, new Session());          // không ai gọi remove
        }
    }

    public static void main(String[] args) throws InterruptedException {
        for (int i = 0; ; i++) {
            SessionRegistry.open(i);
            Thread.sleep(0, 200_000);
        }
    }
}
```

```console
$ jcmd 12345 GC.class_histogram | grep Session
   7:          7937         126992  Main$Session
$ sleep 5
$ jcmd 12345 GC.class_histogram | grep Session
   4:         26361         421776  Main$Session
$ jcmd 12345 GC.heap_dump /tmp/heap.hprof
Heap dump file created
```

1. **Xác nhận**: histogram hai lần, `Main$Session` tăng, các lớp khác thì không.
2. **Chụp**: có file `heap.hprof`.
3. **Lớp lớn nhất**: mở bằng Eclipse MAT, mục *Leak Suspects* chỉ thẳng một `HashMap` chiếm gần hết heap.
4. **Ai giữ**: *Path to GC Roots* ra `class Main$SessionRegistry`, trường `ALL`.
5. **Sửa**: thêm hạn dùng và `remove`, như lớp `SessionStore` ở bài 5. Chạy lại, xem đáy đi ngang.

> [!WARNING]
> Heap dump chứa **mọi thứ** trong bộ nhớ, kể cả mật khẩu, token, thông tin khách hàng. Đừng gửi qua chat, xóa sau khi xem. Lúc chụp, chương trình dừng lại: heap vài GB có thể dừng vài giây tới vài chục giây.

---

## 9. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. Thread dump có làm chết chương trình không?

Không. Nó dừng mọi luồng trong tích tắc rồi chạy tiếp. Chụp thoải mái.

### 9.2. VisualVM dùng khi nào?

Khi ở **máy mình**: giao diện đẹp, xem trực tiếp biểu đồ heap, luồng, chụp dump bằng nút bấm. Trên máy chủ thì thường chỉ có dòng lệnh.

### 9.3. Actuator có thay được không?

Phần lớn. Spring Boot có `/actuator/threaddump`, `/actuator/heapdump`, `/actuator/metrics`. **Không bao giờ** để những đường dẫn này mở ra Internet, xem [Actuator](../../spring-boot/advanced/10-monitoring-and-deployment.md).

### 9.4. p95, p99 là gì, sao không dùng trung bình?

Trung bình che mất người khổ nhất. 99 yêu cầu mất 10 ms và một yêu cầu mất 5 giây thì trung bình là 60 ms, nghe ổn. p99 thì lộ ra con số 5 giây.

### 9.5. Làm sao xem mọi tham số JVM hiện có?

`java -XX:+PrintFlagsFinal -version`. Hơn năm trăm dòng. Nhìn một lần để hiểu vì sao người ta khuyên đừng chỉnh lung tung.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Khởi động lại ngay khi máy chủ treo | Mất hết dấu vết. Chụp thread dump **trước**, mất năm giây |
| 2 | Chép tham số JVM trên mạng | Chữa bệnh của người khác |
| 3 | Chỉ chụp một thread dump | Không biết luồng đang chạy hay đang kẹt. Chụp ba lần |
| 4 | Không đặt tên luồng | `pool-3-thread-7` chẳng nói lên gì |
| 5 | Heap dump ghi vào trong container | Container chết là mất. Dùng volume |
| 6 | Tự đo bằng `nanoTime` rồi kết luận | Dùng JMH |
| 7 | Tối ưu JVM trong khi thiếu index | Sai chỗ. Tìm nút cổ chai thật trước |
| 8 | Mở `/actuator/heapdump` ra ngoài | Ai cũng tải được bộ nhớ của bạn |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Treo**: `jcmd <pid> Thread.print`, chụp ba lần, tìm `BLOCKED` và "deadlock".
> - **CPU cao**: `top -H`, tìm luồng nóng trong thread dump. Coi chừng luồng GC.
> - **Bộ nhớ tăng**: `GC.class_histogram` hai lần, rồi `GC.heap_dump`, mở bằng MAT.
> - **Chậm nói chung**: JFR và flame graph.
> - Luôn bật: `HeapDumpOnOutOfMemoryError`, GC log, giới hạn heap.
> - Đo trước, đổi một thứ, đo lại. Kiểm tra SQL trước khi đụng tới JVM.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Kê lệnh

Chọn lệnh đầu tiên cho mỗi ca: (a) API không trả lời, CPU 2%. (b) CPU 100% suốt mười phút. (c) Container khởi động lại mỗi ngày một lần, log có `Java heap space`. (d) Muốn biết đang chạy với `-Xmx` bao nhiêu.

<details>
<summary><b>Gợi ý</b></summary>

Bảng ở mục 1 và mục 2.

</details>

<details>
<summary><b>Lời giải</b></summary>

- (a) `jcmd <pid> Thread.print`, ba lần.
- (b) `top -H -p <pid>`, rồi thread dump.
- (c) Mở file heap dump tự chụp. Chưa bật thì bật `-XX:+HeapDumpOnOutOfMemoryError` rồi chờ lần sau, đồng thời so histogram.
- (d) `jcmd <pid> VM.flags`.

</details>

### 12.2. Vừa: Đọc thread dump

```text
"http-nio-8080-exec-12" ... java.lang.Thread.State: TIMED_WAITING (parking)
    at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:181)
    at com.shop.OrderRepository.findAll(OrderRepository.java:20)
(... 180 luồng giống hệt ...)

"http-nio-8080-exec-3" ... java.lang.Thread.State: RUNNABLE
    at sun.nio.ch.SocketDispatcher.read0(Native Method)
    at com.shop.PaymentClient.call(PaymentClient.java:44)
    at com.shop.OrderService.checkout(OrderService.java:71)
(... 10 luồng giống hệt ...)
```

`OrderService.checkout` có `@Transactional`. Chuyện gì đang xảy ra?

<details>
<summary><b>Gợi ý</b></summary>

Pool có mười kết nối. Mười luồng kia đang làm gì trong lúc giữ kết nối?

</details>

<details>
<summary><b>Lời giải</b></summary>

Mười luồng đang gọi API thanh toán bên ngoài **bên trong giao dịch**, nên mỗi luồng giữ một kết nối database trong lúc chờ mạng. API thanh toán chậm là hết sạch mười kết nối, và 180 luồng còn lại đứng chờ.

Sửa: đừng gọi mạng bên trong `@Transactional`. Lưu đơn "đang chờ", kết thúc giao dịch, gọi thanh toán, rồi mở giao dịch thứ hai để cập nhật. Đặt timeout cho lời gọi HTTP. Tăng số kết nối chỉ là che triệu chứng.

</details>

### 12.3. Khó: Tự phát hiện deadlock

Viết một luồng canh gác: mỗi giây hỏi JVM có deadlock không, có thì in tên các luồng liên quan.

**Kết quả cần in ra** với chương trình ở mục 3.1:

```text
DEADLOCK: waiter-1
DEADLOCK: waiter-2
```

<details>
<summary><b>Gợi ý</b></summary>

`ManagementFactory.getThreadMXBean().findDeadlockedThreads()` trả về mảng id hoặc `null`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.management.ManagementFactory;
import java.lang.management.ThreadInfo;
import java.lang.management.ThreadMXBean;
import java.util.Arrays;

public class Main {
    static final Object A = new Object();
    static final Object B = new Object();

    static void grab(Object first, Object second) {
        synchronized (first) {
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                return;
            }
            synchronized (second) {
                System.out.println("never printed");
            }
        }
    }

    static Thread daemon(String name, Runnable r) {
        Thread t = new Thread(r, name);
        t.setDaemon(true);
        t.start();
        return t;
    }

    public static void main(String[] args) throws InterruptedException {
        daemon("waiter-1", () -> grab(A, B));
        daemon("waiter-2", () -> grab(B, A));
        ThreadMXBean mx = ManagementFactory.getThreadMXBean();
        for (int i = 0; i < 10; i++) {
            Thread.sleep(200);
            long[] ids = mx.findDeadlockedThreads();
            if (ids != null) {
                Arrays.stream(mx.getThreadInfo(ids)).map(ThreadInfo::getThreadName).sorted()
                        .forEach(n -> System.out.println("DEADLOCK: " + n));
                return;
            }
        }
        System.out.println("all good");
    }
}
```

Trong dự án thật, đưa kiểm tra này vào một health check của Actuator để hệ thống giám sát biết mà báo động.

</details>

---

## 13. Câu hỏi ôn tập

### Công cụ

<details>
<summary><b>Câu 1:</b> Muốn liệt kê các chương trình Java đang chạy thì gõ gì?</summary>

`jcmd` không tham số, hoặc `jps`. Kết quả có pid và tên lớp chính.

</details>

<details>
<summary><b>Câu 2:</b> <code>jcmd</code> hơn các lệnh cũ như <code>jstack</code>, <code>jmap</code> ở điểm nào?</summary>

Một công cụ làm được mọi việc của các lệnh kia, và là cái được khuyên dùng hiện nay.

</details>

<details>
<summary><b>Câu 3:</b> Trong container chỉ có image <code>jre</code> thì có dùng <code>jcmd</code> được không?</summary>

Không, bản `jre` thường không kèm công cụ. Dùng Actuator, hoặc image `jdk` khi cần điều tra.

</details>

<details>
<summary><b>Câu 4:</b> Thread dump là gì?</summary>

Bản ghi mọi luồng đang ở trạng thái nào và đang chạy dòng code nào tại một thời điểm.

</details>

<details>
<summary><b>Câu 5:</b> Heap dump là gì?</summary>

Bản sao toàn bộ đối tượng trong heap ra file `.hprof`, mở bằng Eclipse MAT hoặc VisualVM.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao phải cẩn thận với file heap dump?</summary>

Nó chứa mọi dữ liệu đang có trong bộ nhớ, gồm mật khẩu, token, thông tin khách. Và lúc chụp thì chương trình phải dừng.

</details>

<details>
<summary><b>Câu 7:</b> JFR là gì, có dùng trên máy chủ thật được không?</summary>

Bộ ghi hoạt động của JVM, chi phí khoảng 1%, dùng được trên máy chủ thật.

</details>

<details>
<summary><b>Câu 8:</b> Flame graph đọc thế nào?</summary>

Thanh càng rộng thì phương thức đó và những gì nó gọi càng tốn thời gian.

</details>

### Theo triệu chứng

<details>
<summary><b>Câu 9:</b> Máy chủ treo, CPU thấp thì nghi gì trước?</summary>

Các luồng đang chờ nhau hoặc chờ thứ bên ngoài: deadlock, hết kết nối database, API ngoài chậm.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao nên chụp thread dump ba lần?</summary>

Một lần không phân biệt được luồng đang chạy ngang qua hay đang kẹt. Ba lần cùng một dòng thì là kẹt.

</details>

<details>
<summary><b>Câu 11:</b> JVM có tự phát hiện deadlock không?</summary>

Có. Thread dump ghi "Found one Java-level deadlock" kèm tên luồng và khóa liên quan. Nhưng nó không tự gỡ.

</details>

<details>
<summary><b>Câu 12:</b> <code>BLOCKED</code> khác <code>WAITING</code> thế nào?</summary>

`BLOCKED` là chờ khóa `synchronized` do luồng khác giữ. `WAITING` là chờ được đánh thức, luồng rảnh trong pool luôn như vậy.

</details>

<details>
<summary><b>Câu 13:</b> Hàng trăm luồng cùng đứng ở <code>HikariPool.getConnection</code> nghĩa là gì?</summary>

Hết kết nối database. Có chỗ giữ kết nối quá lâu, thường là gọi mạng bên trong giao dịch.

</details>

<details>
<summary><b>Câu 14:</b> CPU 100% thì tìm luồng thủ phạm thế nào?</summary>

`top -H -p <pid>` xem luồng tốn CPU nhất, rồi tìm nó trong thread dump để biết dòng code.

</details>

<details>
<summary><b>Câu 15:</b> Luồng ngốn CPU nhất là luồng GC thì nghĩa là gì?</summary>

Vấn đề là bộ nhớ: heap sắp đầy nên JVM dọn liên tục. Đi tìm chỗ rò rỉ hoặc dữ liệu quá lớn.

</details>

<details>
<summary><b>Câu 16:</b> Tìm lớp gây rò rỉ nhanh nhất bằng cách nào?</summary>

Chạy `GC.class_histogram` hai lần cách nhau vài phút, so lớp nào tăng.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao không nên khởi động lại ngay khi treo?</summary>

Mất sạch dấu vết, và nó sẽ treo lại. Chụp thread dump trước rồi hãy khởi động lại.

</details>

### Tham số

<details>
<summary><b>Câu 18:</b> Bốn thứ nên có trong lệnh chạy thật?</summary>

Giới hạn heap, tự chụp heap khi hết bộ nhớ, thoát khi hết bộ nhớ, và GC log.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao <code>ExitOnOutOfMemoryError</code> hữu ích trong container?</summary>

Chương trình chết hẳn thì Docker hoặc Kubernetes khởi động lại ngay, thay vì sống dở không phục vụ được ai.

</details>

<details>
<summary><b>Câu 20:</b> <code>HeapDumpPath</code> nên chỉ tới đâu?</summary>

Một thư mục là volume, vì file ghi trong container sẽ mất khi container bị thay.

</details>

<details>
<summary><b>Câu 21:</b> Có nên chép danh sách tham số JVM trên mạng không?</summary>

Không. Nhiều cái đã lỗi thời, và chúng giải quyết vấn đề của người khác. Đo trước đã.

</details>

<details>
<summary><b>Câu 22:</b> Quy trình tinh chỉnh đúng là gì?</summary>

Đo, tìm nút cổ chai, đổi một thứ, đo lại. Đổi nhiều thứ cùng lúc thì không biết cái nào có tác dụng.

</details>

<details>
<summary><b>Câu 23:</b> Trước khi chỉnh JVM nên kiểm tra gì?</summary>

Câu truy vấn database, chỉ mục, lời gọi mạng. Chúng thường chậm hơn JVM hàng trăm lần.

</details>

### Đo

<details>
<summary><b>Câu 24:</b> Vì sao không nên tự đo bằng <code>System.nanoTime</code> quanh một vòng lặp?</summary>

Lúc đầu chưa nóng, JIT có thể bỏ code không dùng kết quả, GC và chương trình khác gây nhiễu.

</details>

<details>
<summary><b>Câu 25:</b> JMH làm gì giúp bạn?</summary>

Tự chạy nóng, lặp nhiều lần, chạy trong JVM mới, tiêu thụ kết quả, và báo sai số.

</details>

<details>
<summary><b>Câu 26:</b> Trong JMH, vì sao phương thức đo nên <code>return</code> kết quả?</summary>

Để JIT không coi phần tính toán là thừa rồi bỏ đi.

</details>

<details>
<summary><b>Câu 27:</b> p99 là gì?</summary>

Mức mà 99% yêu cầu nhanh hơn nó. Nó cho thấy trải nghiệm của những người chậm nhất.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao trung bình dễ gây hiểu lầm?</summary>

Vài yêu cầu rất chậm bị hòa vào nhiều yêu cầu nhanh. Trung bình đẹp mà vẫn có người chờ năm giây.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao nên đặt tên cho luồng và thread pool?</summary>

Để đọc thread dump và log biết ngay luồng nào làm việc gì.

</details>

<details>
<summary><b>Câu 30:</b> Actuator có những đường dẫn nào giúp điều tra, và cần cẩn thận gì?</summary>

`/threaddump`, `/heapdump`, `/metrics`. Không được để lộ ra Internet vì chứa dữ liệu nhạy cảm.

</details>

---

| [« Bài 5: Rò rỉ bộ nhớ](./05-memory-leaks.md) | [Về đầu trang](#bài-6-công-cụ-và-tinh-chỉnh-jvm-tools--tuning) | [Phần File I/O: Đường dẫn và file »](../file-io/01-paths-and-files.md) |
| :--- | :---: | ---: |
