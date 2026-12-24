# Bài 9: Một triệu người phục vụ (Virtual Thread)

> **Java Core · Đa luồng · Bài 9/10**
>
> Trong tám bài trước, luồng là thứ **đắt**: phải gom thành đội, phải đếm từng cái. Java 21 đổi hẳn chuyện đó với **virtual thread** (luồng ảo): rẻ tới mức mỗi việc một luồng, mở một trăm nghìn luồng trên máy tính xách tay cũng được. Bạn viết code tuần tự, dễ đọc, mà máy chủ vẫn phục vụ được hàng chục nghìn người cùng lúc. Đây là thay đổi lớn nhất của Java trong nhiều năm, và là câu hỏi phỏng vấn ngày càng phổ biến.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu luồng ảo khác luồng thường (platform thread) ở đâu
- [x] Tạo luồng ảo theo ba cách
- [x] Tự đo: 100.000 luồng cùng chờ
- [x] Biết khi nào luồng ảo **không** giúp gì
- [x] Hiểu "pinning" và vì sao Java 21 với Java 24 trở đi khác nhau
- [x] Bật luồng ảo trong Spring Boot bằng một dòng

**Bản đồ bài học:**

```mermaid
mindmap
  root((Virtual thread))
    Là gì
      Luồng do Java quản lý
      Chạy nhờ luồng thật
      Lúc chờ thì xuống xe
    Dùng thế nào
      Mỗi việc một luồng
      Không gom thành đội
    Hợp
      Chờ mạng
      Chờ database
    Không hợp
      Tính toán nặng
    Coi chừng
      Pinning ở Java 21
      ThreadLocal to
      Quá tải bên kia
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **người phục vụ và phiếu gọi món**: thay vì đứng chờ bếp nấu cho bàn 1, người phục vụ ghim phiếu lại rồi đi phục vụ bàn 2.
> 2. Khi dạy, cho 2 em làm "luồng thật", 8 tờ giấy là "luồng ảo". Tờ nào ghi "đang chờ" thì đặt xuống bàn, cầm tờ khác lên. Cả lớp sẽ thấy hai người lo được tám việc.
> 3. Câu cần nhớ nhất: luồng ảo giúp **chờ được nhiều hơn**, không giúp **tính nhanh hơn**.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Thread](./01-threads.md) và [Bài 6: ExecutorService](./06-executor-service.md).
>
> **Cần Java 21 trở lên.** Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21 trên máy 2 lõi. Mỗi ví dụ lưu thành một file `Main.java` riêng.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Đo thử trước đã](#1-đo-thử-trước-đã)
2. [Tạo luồng ảo](#2-tạo-luồng-ảo)
3. [Vì sao rẻ vậy?](#3-vì-sao-rẻ-vậy)
4. [Khi nào dùng, khi nào không?](#4-khi-nào-dùng-khi-nào-không)
5. [Thói quen mới](#5-thói-quen-mới)
6. [Pinning: dính vào luồng thật](#6-pinning-dính-vào-luồng-thật)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: máy chủ nhỏ](#9-ví-dụ-tổng-hợp-máy-chủ-nhỏ)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Nhà hàng của chị Hoa có 2 người phục vụ. Quy định cũ: *mỗi người phục vụ theo **một bàn** từ đầu tới cuối.* Khách gọi món, người phục vụ chạy vào bếp, **đứng chờ 20 phút** cho món chín, bưng ra, rồi mới được sang bàn khác. Hai người phục vụ thì cả nhà hàng chỉ phục vụ được hai bàn, trong khi cả hai gần như **đứng không** suốt buổi. Muốn nhận 200 bàn thì phải thuê 200 người, tiền đâu mà trả.

Chị đổi cách: mỗi bàn có một **tờ phiếu**. Người phục vụ ghi món, đưa phiếu cho bếp, rồi **đi luôn sang bàn khác**. Bếp nấu xong thì bấm chuông, ai rảnh thì cầm phiếu đó lên làm tiếp. Vẫn 2 người phục vụ, mà phục vụ được 200 bàn.

- Người phục vụ là **luồng thật** của hệ điều hành (platform thread). Ít, và đắt.
- Tờ phiếu là **luồng ảo** (virtual thread). Bao nhiêu tờ cũng được.
- Ghim phiếu lại khi chờ bếp là **xuống xe** (unmount): lúc chờ thì trả luồng thật cho người khác dùng.
- Nhưng nếu việc là **nhào bột bằng tay** thì 2 người vẫn chỉ nhào được 2 cục bột. In thêm phiếu không làm bột chín nhanh hơn.

![Kiểu cũ mỗi người phục vụ đứng chờ một bàn, kiểu mới hai người lo hai trăm tờ phiếu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/09-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Platform thread** | Luồng thường, gắn với một luồng của hệ điều hành | Người phục vụ |
| **Virtual thread** | Luồng nhẹ do Java tự quản lý | Tờ phiếu |
| **Carrier thread** | Luồng thật đang cõng một luồng ảo | Người đang cầm tờ phiếu |
| **Mount, unmount** | Lên xe, xuống xe | Cầm phiếu lên, ghim phiếu lại |
| **Blocking** | Đứng chờ mạng, đĩa, database | Chờ bếp nấu |
| **Pinning** | Luồng ảo dính chặt vào luồng thật, chờ mà không xuống được | Tay dính keo vào tờ phiếu |
| **Throughput** | Số việc làm xong trong một giây | Số bàn phục vụ được mỗi giờ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Hiểu và tạo được luồng ảo |
| **Lần hai** | 4, 5, 9 | Dùng đúng chỗ, bật trong Spring Boot |
| **Khi ôn phỏng vấn** | 6, 7, 8 | Trả lời về pinning và cách hoạt động |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Đo thử trước đã

Mười nghìn việc, mỗi việc **chờ** 100 ms (giả lập gọi database). So đội 200 luồng thường với luồng ảo:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    static long time(ExecutorService pool, int jobs) {
        long start = System.nanoTime();
        try (pool) {
            for (int i = 0; i < jobs; i++) {
                pool.submit(() -> {
                    Thread.sleep(100);                       // chờ database
                    return null;
                });
            }
        }
        return (System.nanoTime() - start) / 1_000_000;
    }

    public static void main(String[] args) {
        long oldWay = time(Executors.newFixedThreadPool(200), 10_000);
        long newWay = time(Executors.newVirtualThreadPerTaskExecutor(), 10_000);
        System.out.println("200 platform threads: about " + Math.round(oldWay / 1000.0) + " s");
        System.out.println("virtual threads under 1 s : " + (newWay < 1000));
    }
}
```

**Kết quả:**

```text
200 platform threads: about 5 s
virtual threads under 1 s : true
```

Đội 200 luồng: 10.000 việc chia 200 là 50 lượt, mỗi lượt 100 ms, thành 5 giây. Với luồng ảo, cả mười nghìn việc cùng chờ một lúc, nên chỉ mất khoảng hai phần mười giây trên máy này.

Phần code thì gần như **không đổi**, chỉ thay cách tạo đội.

---

## 2. Tạo luồng ảo

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread a = Thread.startVirtualThread(() -> System.out.println("1. quick way"));     // chạy ngay
        a.join();

        Thread b = Thread.ofVirtual().name("order-7").start(                                // đặt được tên
                () -> System.out.println("2. " + Thread.currentThread().getName()
                        + ", virtual " + Thread.currentThread().isVirtual()
                        + ", daemon " + Thread.currentThread().isDaemon()));
        b.join();

        try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {          // hay dùng nhất
            pool.submit(() -> System.out.println("3. one new virtual thread per task"));
        }
    }
}
```

**Kết quả:**

```text
1. quick way
2. order-7, virtual true, daemon true
3. one new virtual thread per task
```

Vẫn là lớp `Thread` quen thuộc: `join`, `interrupt`, `sleep` dùng y như cũ. Vài khác biệt:

- **Luôn là daemon**, không đổi được. `main` xong là chương trình tắt, nên nhớ `join` hoặc dùng `try (...)`.
- Không đặt tên thì tên là **chuỗi rỗng**.
- Tên "executor" nhưng **không phải là một đội**: mỗi việc một luồng mới, xong thì bỏ.

---

## 3. Vì sao rẻ vậy?

| | Platform thread | Virtual thread |
| :--- | :--- | :--- |
| Ai quản lý | Hệ điều hành | Máy ảo Java |
| Bộ nhớ ngăn xếp | Dành sẵn một khoảng lớn, thường cỡ 1 MB | Nằm trong heap, bắt đầu rất nhỏ, cần thì lớn lên |
| Số lượng hợp lý | Vài nghìn | Hàng trăm nghìn |
| Lúc đứng chờ | Chiếm luôn một luồng hệ điều hành | **Trả** luồng thật cho luồng ảo khác |
| Nên gom thành đội | Có | **Không** |

Cách hoạt động từng bước:

1. Java giữ một đội nhỏ luồng thật, bằng số lõi CPU. Gọi là **carrier**.
2. Luồng ảo muốn chạy thì **lên** một carrier.
3. Tới lúc phải chờ (`sleep`, đọc mạng, `queue.take()`, `lock.lock()`), nó **xuống xe**: phần đang làm dở được cất vào heap, carrier rảnh tay đi cõng luồng ảo khác.
4. Có dữ liệu rồi thì nó xếp hàng, lên một carrier bất kỳ, có thể khác cái cũ, và làm tiếp **như chưa có gì xảy ra**.

![Luồng ảo lên carrier để chạy, xuống xe khi chờ, rồi lên lại một carrier bất kỳ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/09-mount.png)

Một trăm nghìn luồng cùng tồn tại:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger finished = new AtomicInteger();
        List<Thread> threads = new ArrayList<>();
        for (int i = 0; i < 100_000; i++) {
            threads.add(Thread.startVirtualThread(() -> {
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    return;
                }
                finished.incrementAndGet();
            }));
        }
        for (Thread t : threads) {
            t.join();
        }
        System.out.println(finished.get() + " threads slept one second each");
    }
}
```

**Kết quả:**

```text
100000 threads slept one second each
```

Trên máy thử nghiệm, cả đoạn này mất chưa tới hai giây. Đừng thử đổi thành `new Thread` với số lượng đó: máy có thể treo, hoặc ném `OutOfMemoryError: unable to create native thread`.

---

## 4. Khi nào dùng, khi nào không?

| Việc | Luồng ảo có giúp không | Vì sao |
| :--- | :--- | :--- |
| Gọi API, truy vấn database, đọc file | **Có**, rất nhiều | Phần lớn thời gian là chờ |
| Máy chủ web phục vụ nhiều người | **Có** | Mỗi yêu cầu chủ yếu là chờ |
| Nén ảnh, mã hóa, tính toán | **Không** | Số lõi không tăng lên |
| Một việc duy nhất | Không | Nó không nhanh hơn chút nào |

Tự kiểm chứng dòng tính toán:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    static volatile long sink;

    static void compute() {
        long x = 1;
        for (int i = 0; i < 50_000_000; i++) {
            x = x * 31 + i;
        }
        sink = x;
    }

    static long time(ExecutorService pool) {
        long start = System.nanoTime();
        try (pool) {
            for (int i = 0; i < 40; i++) {
                pool.submit(Main::compute);
            }
        }
        return (System.nanoTime() - start) / 1_000_000;
    }

    public static void main(String[] args) {
        compute();
        compute();
        int cores = Runtime.getRuntime().availableProcessors();
        long platform = time(Executors.newFixedThreadPool(cores));
        long virtual = time(Executors.newVirtualThreadPerTaskExecutor());
        System.out.println("virtual threads are 1.5x faster at computing: " + (virtual * 1.5 < platform));
    }
}
```

**Kết quả:**

```text
virtual threads are 1.5x faster at computing: false
```

> [!IMPORTANT]
> Luồng ảo tăng **số việc cùng lúc** (throughput), không giảm **thời gian của từng việc** (latency). Một truy vấn chậm 2 giây thì vẫn chậm 2 giây.

---

## 5. Thói quen mới

### 5.1. Đừng gom luồng ảo thành đội

Đội luồng sinh ra để dùng lại thứ **đắt**. Luồng ảo rẻ, cứ tạo mới rồi bỏ. `newFixedThreadPool(200, Thread.ofVirtual().factory())` là trộn hai thói quen trái ngược.

### 5.2. Giới hạn bằng Semaphore

Đội 20 luồng trước đây có một tác dụng phụ rất tốt: tối đa 20 truy vấn cùng lúc. Bỏ đội đi là mười nghìn luồng cùng lao vào database. Muốn giới hạn thì nói rõ ra bằng [`Semaphore`](./08-concurrent-utilities.md#5-semaphore-giới-hạn-số-người-vào):

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Semaphore;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static final Semaphore DATABASE = new Semaphore(20);
    static final AtomicInteger busy = new AtomicInteger();
    static final AtomicInteger most = new AtomicInteger();

    static void query() throws InterruptedException {
        DATABASE.acquire();
        try {
            most.accumulateAndGet(busy.incrementAndGet(), Math::max);
            Thread.sleep(5);
        } finally {
            busy.decrementAndGet();
            DATABASE.release();
        }
    }

    public static void main(String[] args) {
        try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 2_000; i++) {
                pool.submit(() -> {
                    query();
                    return null;
                });
            }
        }
        System.out.println("2000 threads, at most " + most.get() + " queries at once");
    }
}
```

**Kết quả:**

```text
2000 threads, at most 20 queries at once
```

Nút cổ chai **chuyển chỗ**: trước là số luồng, giờ là số kết nối database.

### 5.3. Viết tuần tự cho dễ đọc

Trước đây muốn đỡ tốn luồng thì phải viết chuỗi [`CompletableFuture`](./07-completable-future.md). Giờ mỗi yêu cầu có luồng riêng, đứng chờ thoải mái, nên viết thẳng từ trên xuống. Lỗi có dấu vết đầy đủ, chạy từng dòng để tìm lỗi cũng được. Hai việc cần chạy cùng lúc thì `submit` hai cái rồi `get()`.

### 5.4. Bật trong Spring Boot

Từ Spring Boot 3.2, trên Java 21, thêm một dòng vào `application.properties`:

```properties
spring.threads.virtual.enabled=true
```

Từ đó Tomcat xử lý mỗi yêu cầu bằng một luồng ảo, không còn giới hạn 200 luồng mặc định, và controller của bạn không phải sửa gì. Nhớ xem lại số kết nối database (HikariCP mặc định 10), vì nó sẽ thành chỗ nghẽn mới.

---

## 6. Pinning: dính vào luồng thật

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Ở **Java 21**, nếu luồng ảo chờ bên trong khối `synchronized` thì nó **không xuống xe được**: carrier phải đứng chờ theo. Đó là **pinning**.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.locks.ReentrantLock;

public class Main {
    interface Job {
        void run() throws InterruptedException;
    }

    static long time(Job job) {
        long start = System.nanoTime();
        try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 20; i++) {
                pool.submit(() -> {
                    job.run();
                    return null;
                });
            }
        }
        return Math.round((System.nanoTime() - start) / 1e8) * 100;
    }

    public static void main(String[] args) {
        System.out.println("java " + Runtime.version().feature() + ", cores " + Runtime.getRuntime().availableProcessors());
        long pinned = time(() -> {
            synchronized (new Object()) {                // mỗi việc một khóa RIÊNG, không ai tranh ai
                Thread.sleep(100);
            }
        });
        long free = time(() -> {
            ReentrantLock lock = new ReentrantLock();
            lock.lock();
            try {
                Thread.sleep(100);
            } finally {
                lock.unlock();
            }
        });
        System.out.println("sleep inside synchronized : about " + pinned + " ms");
        System.out.println("sleep inside ReentrantLock: about " + free + " ms");
    }
}
```

**Kết quả:**

```text
java 21, cores 2
sleep inside synchronized : about 1000 ms
sleep inside ReentrantLock: about 100 ms
```

Hai mươi việc, mỗi việc có khóa **riêng**, đáng lẽ chỉ mất 100 ms. Với `synchronized` trên Java 21 thì chỉ có 2 carrier, cả hai đều bị dính, nên phải làm từng cặp một: 10 lượt, một giây.

![Pinning: chờ trong synchronized ở Java 21 thì carrier phải đứng chờ theo](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/09-pinning.png)

> [!NOTE]
> **Từ Java 24, chuyện này đã được sửa** ([JEP 491](https://openjdk.org/jeps/491)): luồng ảo chờ trong `synchronized` vẫn xuống xe được. Chỉ còn vài trường hợp hiếm, như đang gọi xuống mã máy (native). Bạn dùng Java 25 thì gần như không cần nghĩ tới pinning nữa. Đoạn code trên được chạy bằng JDK 21, nên bạn chạy bằng bản mới hơn sẽ ra con số khác.

Còn kẹt ở Java 21 thì làm gì? Chỉ cần để ý những chỗ **vừa `synchronized` vừa chờ lâu** (gọi mạng, database) và chạy thường xuyên: đổi sang `ReentrantLock`. Khối `synchronized` ngắn, chỉ sửa vài biến, thì **để nguyên**, không hại gì. Thêm `-Djdk.tracePinnedThreads=short` khi chạy bằng Java 21 để máy ảo in ra chỗ nào bị dính.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Có còn race condition không?

**Còn nguyên.** Luồng ảo vẫn là luồng. Mọi thứ về [`synchronized`](./02-synchronized.md), `Atomic`, `ConcurrentHashMap` vẫn đúng. Thậm chí lỗi còn dễ lộ hơn, vì giờ có hàng nghìn luồng cùng chạy.

### 7.2. ThreadLocal thì sao?

Vẫn chạy, nhưng coi chừng số lượng: cất một vật nặng 1 MB trong `ThreadLocal` để dùng lại thì ổn với 200 luồng, còn với 100.000 luồng là 100 GB. Kiểu "mỗi luồng giữ một cái để dùng lại" không còn hợp, vì luồng ảo không được dùng lại. Bài sau nói kỹ về `ThreadLocal`.

### 7.3. Có chia lượt giữa các luồng ảo không?

Luồng ảo chỉ nhường chỗ khi nó **chờ**. Một luồng ảo tính toán liên tục 10 giây sẽ giữ carrier suốt 10 giây. Đây là một lý do nữa để không giao việc tính toán nặng cho luồng ảo.

### 7.4. Khác gì goroutine của Go hay async/await?

Cùng ý tưởng với goroutine. So với `async/await` của JavaScript hay C#: luồng ảo không cần từ khóa đặc biệt, không chia code thành hai loại hàm "đồng bộ" và "bất đồng bộ". Hàm cũ viết kiểu chờ bình thường vẫn dùng được ngay.

### 7.5. Nhìn thấy nhau thế nào?

Trong thread dump bằng `jstack`, luồng ảo **không** hiện ra. Dùng `jcmd <pid> Thread.dump_to_file -format=json threads.json`.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Có in ra không?

```java
public class Main {
    public static void main(String[] args) {
        Thread.startVirtualThread(() -> {
            try {
                Thread.sleep(200);
            } catch (InterruptedException e) {
                return;
            }
            System.out.println("hello from a virtual thread");
        });
        System.out.println("main ends");
    }
}
```

**Kết quả:**

```text
main ends
```

Không. Luồng ảo luôn là daemon, `main` kết thúc thì chương trình tắt.

### 8.2. Đổi được không?

```java
public class Main {
    public static void main(String[] args) {
        Thread t = Thread.ofVirtual().unstarted(() -> { });
        System.out.println("[" + t.getName() + "] " + t.getState() + " priority " + t.getPriority());
        t.setPriority(10);
        System.out.println(t.getPriority());
        try {
            t.setDaemon(false);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
[] NEW priority 5
5
'false' not legal for virtual threads
```

Tên rỗng, độ ưu tiên luôn là 5 (đặt cũng bị bỏ qua), và không tắt được daemon.

### 8.3. Đếm bằng luồng ảo

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static int plain = 0;

    public static void main(String[] args) {
        AtomicInteger atomic = new AtomicInteger();
        try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 1_000; i++) {
                pool.submit(() -> {
                    for (int k = 0; k < 1_000; k++) {
                        int old = plain;
                        Thread.onSpinWait();
                        plain = old + 1;
                        atomic.incrementAndGet();
                    }
                });
            }
        }
        System.out.println("atomic " + atomic.get() + ", plain is correct: " + (plain == 1_000_000));
    }
}
```

**Kết quả:**

```text
atomic 1000000, plain is correct: false
```

Luồng ảo không chữa được race condition. Máy có từ 2 lõi trở lên là vẫn có hai luồng ảo chạy cùng một lúc.

---

## 9. Ví dụ tổng hợp: máy chủ nhỏ

Một máy chủ thật, nghe ở một cổng mạng thật, viết bằng Java thuần. Mỗi người kết nối được phục vụ bằng **một luồng ảo**. Mỗi yêu cầu chờ "database" 200 ms. Rồi cho **500 người** vào cùng lúc.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.InetAddress;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

class PriceServer implements AutoCloseable {
    private final ServerSocket server;
    private final ExecutorService handlers = Executors.newVirtualThreadPerTaskExecutor();

    PriceServer() throws IOException {
        server = new ServerSocket(0, 1000, InetAddress.getLoopbackAddress());      // cổng 0: tự chọn cổng trống
        Thread.ofPlatform().name("acceptor").start(this::acceptLoop);
    }

    int port() {
        return server.getLocalPort();
    }

    private void acceptLoop() {
        try {
            while (true) {
                Socket client = server.accept();
                handlers.submit(() -> serve(client));                              // mỗi khách một luồng ảo
            }
        } catch (IOException e) {
            // cổng đã đóng: nghỉ
        }
    }

    private Void serve(Socket client) throws IOException, InterruptedException {
        try (client;
             BufferedReader in = new BufferedReader(new InputStreamReader(client.getInputStream()));
             PrintWriter out = new PrintWriter(client.getOutputStream(), true)) {
            String product = in.readLine();                                        // viết tuần tự, dễ đọc
            Thread.sleep(200);                                                     // chờ database
            out.println(product + " costs " + product.length() * 10);
        }
        return null;
    }

    @Override
    public void close() throws IOException {
        server.close();
        handlers.close();
    }
}

public class Main {
    static String ask(int port, String product) throws IOException {
        try (Socket s = new Socket(InetAddress.getLoopbackAddress(), port);
             PrintWriter out = new PrintWriter(s.getOutputStream(), true);
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream()))) {
            out.println(product);
            return in.readLine();
        }
    }

    public static void main(String[] args) throws Exception {
        try (PriceServer server = new PriceServer();
             ExecutorService customers = Executors.newVirtualThreadPerTaskExecutor()) {
            System.out.println(ask(server.port(), "tea"));

            long start = System.nanoTime();
            List<Future<String>> answers = new ArrayList<>();
            for (int i = 0; i < 500; i++) {
                answers.add(customers.submit(() -> ask(server.port(), "coffee")));
            }
            int ok = 0;
            for (Future<String> a : answers) {
                if (a.get().equals("coffee costs 60")) {
                    ok++;
                }
            }
            long ms = (System.nanoTime() - start) / 1_000_000;
            System.out.println(ok + " customers served, one by one would take 100 s, took under 2 s: " + (ms < 2000));
        }
    }
}
```

**Kết quả:**

```text
tea costs 30
500 customers served, one by one would take 100 s, took under 2 s: true
```

Hàm `serve` đọc như một câu chuyện: đọc yêu cầu, chờ database, trả lời. Không callback, không chuỗi `then...`. Đó là lý do chính người ta mong đợi luồng ảo.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Dùng luồng ảo cho việc tính toán | Không nhanh hơn. Dùng đội bằng số lõi |
| 2 | Gom luồng ảo thành đội cố định | Mất hết lợi ích |
| 3 | Bỏ đội luồng mà không giới hạn gì | Database hoặc API bên kia quá tải. Dùng `Semaphore` |
| 4 | Quên `join`, `main` kết thúc sớm | Luồng ảo là daemon, bị tắt theo |
| 5 | Java 21, gọi mạng bên trong `synchronized` | Pinning. Đổi sang `ReentrantLock` hoặc lên Java mới |
| 6 | Đổi hết mọi `synchronized` vì sợ pinning | Không cần. Chỉ đổi chỗ chờ lâu và chạy nhiều |
| 7 | Cất vật nặng trong `ThreadLocal` | Nhân lên theo số luồng |
| 8 | Tưởng luồng ảo làm mỗi yêu cầu nhanh hơn | Nó chỉ giúp nhận được nhiều yêu cầu hơn |
| 9 | Tưởng hết race condition | Vẫn phải khóa như cũ |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Virtual thread** (Java 21) là luồng do Java quản lý, rẻ, mở hàng trăm nghìn cái được.
> - Lúc **chờ** thì nó xuống khỏi luồng thật, nhường chỗ cho luồng ảo khác.
> - Tạo: `Thread.startVirtualThread(...)` hoặc `Executors.newVirtualThreadPerTaskExecutor()`.
> - Hợp với việc **chờ đợi**. Không giúp gì cho việc **tính toán**.
> - Mỗi việc một luồng, **không gom thành đội**. Giới hạn bằng `Semaphore`.
> - Java 21: chờ trong `synchronized` là bị dính. Từ Java 24 đã sửa.
> - Spring Boot 3.2 trở lên: `spring.threads.virtual.enabled=true`.
> - Race condition vẫn còn nguyên.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Chọn loại luồng

Chọn luồng ảo, hay đội luồng thường bằng số lõi?

1. Gửi 5.000 email qua máy chủ thư.
2. Đổi kích thước 5.000 tấm ảnh.
3. Máy chủ chat, 20.000 người kết nối, phần lớn im lặng.
4. Tìm số nguyên tố tới một tỉ.
5. Đọc 300 file nhỏ rồi gửi lên kho lưu trữ đám mây.
6. Gọi một API chỉ cho 10 cuộc gọi cùng lúc, có 1.000 việc.

<details>
<summary><b>Gợi ý</b></summary>

Hỏi: phần lớn thời gian, nó đang **chờ** hay đang **tính**?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. Luồng ảo, nên kèm `Semaphore` để máy chủ thư không chặn bạn.
2. Đội luồng thường bằng số lõi.
3. Luồng ảo. Mỗi người một luồng đang ngồi chờ, gần như không tốn gì.
4. Đội luồng thường bằng số lõi.
5. Luồng ảo.
6. Luồng ảo kèm `Semaphore(10)`.

</details>

### 12.2. Vừa: Tải nhiều nơi, có thứ tự

Viết `<T> List<T> inParallel(List<Callable<T>> jobs)`: chạy mỗi việc trên một luồng ảo, trả kết quả đúng thứ tự. Một việc hỏng thì ném lỗi **thật** của nó, không phải `ExecutionException`.

**Kết quả cần in ra:**

```text
[slow, fast, medium]
real error: For input string: "x"
did not wait 5 s: true
```

<details>
<summary><b>Gợi ý</b></summary>

`submit` hết, rồi `get` hết. Bắt `ExecutionException`, xem `getCause()`: nếu là `RuntimeException` thì ném lại, không thì bọc vào `IllegalStateException`.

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

public class Main {
    static <T> List<T> inParallel(List<Callable<T>> jobs) throws InterruptedException {
        try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
            List<Future<T>> futures = new ArrayList<>();
            for (Callable<T> job : jobs) {
                futures.add(pool.submit(job));
            }
            List<T> results = new ArrayList<>();
            for (Future<T> f : futures) {
                try {
                    results.add(f.get());
                } catch (ExecutionException e) {
                    pool.shutdownNow();                                // hỏng một việc thì ngắt phần còn lại
                    if (e.getCause() instanceof RuntimeException real) {
                        throw real;
                    }
                    throw new IllegalStateException(e.getCause());
                }
            }
            return results;
        }
    }

    static Callable<String> page(String name, int ms) {
        return () -> {
            Thread.sleep(ms);
            return name;
        };
    }

    public static void main(String[] args) throws InterruptedException {
        System.out.println(inParallel(List.of(page("slow", 200), page("fast", 10), page("medium", 100))));
        long start = System.nanoTime();
        try {
            inParallel(List.<Callable<Object>>of(() -> Integer.parseInt("x"), () -> {
                Thread.sleep(5000);
                return 1;
            }));
        } catch (NumberFormatException e) {
            System.out.println("real error: " + e.getMessage());
        }
        System.out.println("did not wait 5 s: " + ((System.nanoTime() - start) / 1_000_000 < 2000));
    }
}
```

`pool.shutdownNow()` quan trọng: không có nó, `try (...)` khi đóng sẽ chờ hết việc 5 giây rồi mới chịu ném lỗi ra. (Java đang phát triển **structured concurrency** để làm chuyện này gọn hơn, nhưng ở Java 21 còn là bản thử nghiệm.)

</details>

### 12.3. Khó: Tự tay quan sát

Chứng minh bằng code: 1.000 luồng ảo, mỗi luồng chờ vài lần, chỉ được cõng bởi **rất ít** luồng thật. In ra "số luồng thật không vượt quá số lõi".

**Kết quả cần in ra:**

```text
1000 virtual threads finished
carriers not more than cores: true
```

<details>
<summary><b>Gợi ý</b></summary>

`Thread.currentThread().toString()` của luồng ảo có dạng `VirtualThread[#21]/runnable@ForkJoinPool-1-worker-1`. Lấy phần sau dấu `@` cho vào một `Set` an toàn.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static String carrier() {
        String s = Thread.currentThread().toString();
        return s.substring(s.indexOf('@') + 1);
    }

    public static void main(String[] args) {
        Set<String> carriers = ConcurrentHashMap.newKeySet();
        AtomicInteger jobs = new AtomicInteger();
        try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 1_000; i++) {
                pool.submit(() -> {
                    for (int k = 0; k < 5; k++) {
                        carriers.add(carrier());
                        Thread.sleep(5);                       // xuống xe, lát nữa lên lại
                    }
                    jobs.incrementAndGet();
                    return null;
                });
            }
        }
        int cores = Runtime.getRuntime().availableProcessors();
        System.out.println(jobs.get() + " virtual threads finished");
        System.out.println("carriers not more than cores: " + (carriers.size() <= cores));
    }
}
```

Chuỗi `toString()` chỉ để quan sát khi học, đừng dựa vào nó trong chương trình thật: dạng của nó có thể đổi ở phiên bản sau.

</details>

---

## 13. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Virtual thread là gì?</summary>

Luồng nhẹ do máy ảo Java quản lý, chạy nhờ một số ít luồng thật của hệ điều hành.

</details>

<details>
<summary><b>Câu 2:</b> Có chính thức từ Java mấy?</summary>

Java 21. Ở Java 19 và 20 nó còn là bản thử nghiệm, phải bật bằng `--enable-preview`.

</details>

<details>
<summary><b>Câu 3:</b> Platform thread là gì?</summary>

Luồng Java truyền thống, mỗi luồng gắn với một luồng của hệ điều hành.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao luồng ảo rẻ?</summary>

Ngăn xếp của nó nằm trong heap và bắt đầu rất nhỏ, và khi chờ thì không chiếm luồng hệ điều hành.

</details>

<details>
<summary><b>Câu 5:</b> Carrier thread là gì?</summary>

Luồng thật đang cõng một luồng ảo. Đó là các luồng trong một `ForkJoinPool` riêng, tách biệt với common pool.

</details>

<details>
<summary><b>Câu 6:</b> Mount và unmount nghĩa là gì?</summary>

Luồng ảo lên carrier để chạy, và rời carrier khi phải chờ. Khi rời đi, ngăn xếp của nó được cất vào heap, và carrier lập tức cõng luồng ảo khác.

</details>

<details>
<summary><b>Câu 7:</b> Mặc định có bao nhiêu carrier?</summary>

Bằng số lõi CPU mà Java thấy. Đổi được bằng `-Djdk.virtualThreadScheduler.parallelism=N`, nhưng hiếm khi cần.

</details>

<details>
<summary><b>Câu 8:</b> Chờ xong thì luồng ảo có quay lại đúng carrier cũ không?</summary>

Không nhất thiết. Carrier nào rảnh thì lên. Code của bạn không nhận ra điều này, vì `Thread.currentThread()` vẫn luôn là luồng ảo đó.

</details>

### Sử dụng

<details>
<summary><b>Câu 9:</b> Kể các cách tạo luồng ảo.</summary>

`Thread.startVirtualThread(...)`, `Thread.ofVirtual().start(...)`, `Executors.newVirtualThreadPerTaskExecutor()`.

</details>

<details>
<summary><b>Câu 10:</b> <code>newVirtualThreadPerTaskExecutor</code> có dùng lại luồng không?</summary>

Không. Mỗi việc một luồng mới. Vì vậy giao 10.000 việc là có 10.000 luồng ảo, không ai phải xếp hàng. Cần giới hạn thì tự thêm `Semaphore`.

</details>

<details>
<summary><b>Câu 11:</b> Luồng ảo có phải daemon không?</summary>

Luôn luôn, và không đổi được. Gọi `setDaemon(false)` sẽ ném `IllegalArgumentException`. Vì vậy `main` phải `join()`, nếu không chương trình tắt trước khi việc xong.

</details>

<details>
<summary><b>Câu 12:</b> Kiểm tra luồng hiện tại có phải luồng ảo bằng gì?</summary>

`Thread.currentThread().isVirtual()`. Dùng khi muốn kiểm tra xem cấu hình bật luồng ảo của Spring Boot đã có tác dụng chưa.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao không nên gom luồng ảo thành đội?</summary>

Đội để dùng lại thứ đắt. Luồng ảo rẻ, tạo mới cho mỗi việc là đúng cách dùng.

</details>

<details>
<summary><b>Câu 14:</b> Bỏ đội luồng thì giới hạn số việc cùng lúc bằng gì?</summary>

`Semaphore`. Ví dụ `Semaphore(20)` quanh chỗ gọi dịch vụ ngoài: có một nghìn luồng ảo nhưng chỉ 20 luồng được gọi cùng lúc.

</details>

### Khi nào

<details>
<summary><b>Câu 15:</b> Luồng ảo hợp với việc gì?</summary>

Việc phần lớn là chờ: mạng, database, file. Trong lúc chờ, nó rời carrier nên máy vẫn làm được việc khác. Đây là hình dạng của hầu hết ứng dụng web.

</details>

<details>
<summary><b>Câu 16:</b> Việc tính toán nặng có nên dùng luồng ảo không?</summary>

Không. Tốc độ bị giới hạn bởi số lõi, và nó giữ carrier suốt lúc tính.

</details>

<details>
<summary><b>Câu 17:</b> Luồng ảo có làm một yêu cầu nhanh hơn không?</summary>

Không. Nó giúp phục vụ được nhiều yêu cầu cùng lúc hơn. Một câu truy vấn mất 200 mili giây thì vẫn là 200 mili giây. Khác ở chỗ một nghìn người cùng hỏi thì không ai phải chờ tới lượt luồng.

</details>

<details>
<summary><b>Câu 18:</b> Dùng luồng ảo thì nút cổ chai thường chuyển đi đâu?</summary>

Sang tài nguyên có giới hạn, như số kết nối database. Trước đây 200 luồng của Tomcat vô tình giữ cho database khỏi quá tải. Bỏ giới hạn đó thì hàng nghìn yêu cầu cùng xin 10 kết nối.

</details>

<details>
<summary><b>Câu 19:</b> Có còn cần <code>CompletableFuture</code> không?</summary>

Ít hơn. Viết tuần tự là đủ cho nhiều trường hợp, nhưng nó vẫn tiện khi gộp nhiều việc có giá trị dự phòng và thời hạn.

</details>

<details>
<summary><b>Câu 20:</b> Có còn race condition không?</summary>

Còn nguyên. Vẫn phải dùng khóa, Atomic và các collection an toàn.

</details>

### Pinning

<details>
<summary><b>Câu 21:</b> Pinning là gì?</summary>

Luồng ảo phải chờ mà không rời được carrier, làm carrier cũng phải chờ theo.

</details>

<details>
<summary><b>Câu 22:</b> Ở Java 21, trường hợp nào hay gây pinning?</summary>

Chờ lâu bên trong khối `synchronized`. Trường hợp thứ hai là đang ở trong một hàm native (viết bằng C). Khối `synchronized` ngắn, không chờ gì thì vô hại.

</details>

<details>
<summary><b>Câu 23:</b> Tránh thế nào trên Java 21?</summary>

Thay `synchronized` bằng `ReentrantLock` ở những chỗ chờ lâu và chạy thường xuyên.

</details>

<details>
<summary><b>Câu 24:</b> Từ Java mấy thì <code>synchronized</code> không còn gây pinning?</summary>

Java 24, theo JEP 491. Chỉ còn vài trường hợp hiếm, như chờ bên trong hàm native. Bản hỗ trợ dài hạn đầu tiên có thay đổi này là Java 25.

</details>

<details>
<summary><b>Câu 25:</b> Có cần đổi mọi <code>synchronized</code> sang <code>ReentrantLock</code> không?</summary>

Không. Khối ngắn chỉ sửa biến trong bộ nhớ thì không ảnh hưởng.

</details>

### Khác

<details>
<summary><b>Câu 26:</b> Bật luồng ảo trong Spring Boot thế nào?</summary>

`spring.threads.virtual.enabled=true`, từ Spring Boot 3.2 và Java 21.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao phải cẩn thận với <code>ThreadLocal</code> khi dùng luồng ảo?</summary>

Số luồng có thể rất lớn, mỗi luồng giữ một bản thì tốn bộ nhớ, và luồng không được dùng lại nên không có lợi.

</details>

<details>
<summary><b>Câu 28:</b> <code>jstack</code> có thấy luồng ảo không?</summary>

Không. Dùng `jcmd <pid> Thread.dump_to_file`. Lệnh đầy đủ là `jcmd <pid> Thread.dump_to_file -format=json threads.json`.

</details>

<details>
<summary><b>Câu 29:</b> Luồng ảo khác <code>async/await</code> ở điểm nào?</summary>

Không cần từ khóa đặc biệt, hàm viết kiểu chờ bình thường dùng được ngay.

</details>

<details>
<summary><b>Câu 30:</b> Đặt độ ưu tiên cho luồng ảo có tác dụng không?</summary>

Không. Độ ưu tiên luôn là 5. Gọi `setPriority` không báo lỗi, chỉ là không có gì thay đổi.

</details>

---

| [« Bài 8: Công cụ phối hợp](./08-concurrent-utilities.md) | [Về đầu trang](#bài-9-một-triệu-người-phục-vụ-virtual-thread) | [Bài 10: Quy tắc thực tế »](./10-best-practices.md) |
| :--- | :---: | ---: |
