# Bài 3: Nhìn thấy nhau, và đếm không cần khóa (volatile và Atomic)

> **Java Core · Đa luồng · Bài 3/10**
>
> Luồng A đổi `stop = true`. Luồng B đang chạy `while (!stop)`. B sẽ dừng, đúng không? Hãy chạy thử: B **chạy mãi mãi**. Không phải vì B chậm, mà vì B **không bao giờ nhìn thấy** thay đổi đó. Đây là loại lỗi kỳ lạ nhất của đa luồng, và là câu hỏi ưa thích của nhà tuyển dụng. Bài này giải thích vì sao, rồi học hai công cụ nhẹ hơn khóa: `volatile` để nhìn thấy nhau, và các lớp `Atomic` để đếm đúng.

**Sau bài này bạn sẽ nắm được:**

- [x] Tận mắt thấy một luồng không nhìn thấy thay đổi của luồng khác
- [x] Hiểu `volatile` hứa gì, và **không** hứa gì
- [x] Dùng `AtomicInteger`, `AtomicReference`, `LongAdder`
- [x] Giải thích được CAS, cơ chế đằng sau các lớp Atomic
- [x] Viết singleton an toàn với nhiều luồng
- [x] Chọn đúng giữa `volatile`, Atomic và `synchronized`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Nhìn thấy nhau))
    Vấn đề
      Mỗi luồng một bản nháp
      Đổi mà không ai biết
    volatile
      Luôn đọc bản mới nhất
      Không làm count cộng an toàn
      Hợp với cờ hiệu
    Atomic
      AtomicInteger
      AtomicReference
      LongAdder
    CAS
      So sánh rồi thay
      Hỏng thì thử lại
    Chọn cái nào
      Một cờ thì volatile
      Một con số thì Atomic
      Nhiều biến thì khóa
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hai hình ảnh: **bảng thông báo** (ai cũng nhìn cùng một chỗ) và **tờ giấy chép trong túi** (có thể đã cũ).
> 2. Khi dạy, viết "MỞ CỬA" lên bảng, cho một học sinh chép vào giấy rồi quay lưng lại. Lẳng lặng sửa bảng thành "ĐÓNG CỬA". Hỏi em đó cửa đang thế nào. Đó là lỗi tầm nhìn.
> 3. Hỏi hai câu tách riêng: "có **nhìn thấy** không?" và "có **ai chen vào giữa** không?". `volatile` chỉ trả lời câu đầu.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2: synchronized](./02-synchronized.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21 trên máy 2 lõi.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Đổi rồi mà không ai thấy](#1-đổi-rồi-mà-không-ai-thấy)
2. [volatile](#2-volatile)
3. [Các lớp Atomic](#3-các-lớp-atomic)
4. [Cái nào nhanh hơn?](#4-cái-nào-nhanh-hơn)
5. [Singleton an toàn](#5-singleton-an-toàn)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Chọn cái nào?](#7-chọn-cái-nào)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: bảng thống kê của máy chủ](#9-ví-dụ-tổng-hợp-bảng-thống-kê-của-máy-chủ)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán phở của chú Bình có tấm bảng ở cửa bếp ghi các món **còn bán**. Buổi sáng, anh Tú chép tấm bảng vào **mảnh giấy bỏ túi** cho tiện, khỏi chạy vào nhìn.

Mười một giờ, hết gầu. Đầu bếp xóa chữ "Gầu" trên bảng. Anh Tú thì vẫn nhìn mảnh giấy của mình, vẫn mời khách: *"Gầu hôm nay ngon lắm anh!"*. Tới trưa anh vẫn còn mời.

Đầu bếp đã làm đúng: xóa bảng rồi. Anh Tú cũng không sai: đọc giấy cho nhanh, sáng giờ có ai nói gì đâu. Chỉ là **hai người nhìn hai chỗ**.

Chú Bình ra luật mới: *"Món còn hay hết thì **cấm chép**, phải nhìn lên bảng."*

Rồi tới chuyện đếm khách. Hai cửa ra vào, hai người đếm, cộng chung vào một con số trên bảng. Luôn nhìn bảng mà vẫn sai, vì cả hai cùng nhìn thấy 50 rồi cùng viết 51. Chú mua cái **máy bấm**: ấn một cái "tách", số tự tăng, không ai chen vào giữa được.

- Luật cấm chép là **`volatile`**.
- Máy bấm là **`AtomicInteger`**.

![Mảnh giấy chép trong túi đã cũ, tấm bảng thì luôn mới, và chiếc máy bấm đếm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Tầm nhìn (visibility)** | Luồng này đổi thì luồng kia có thấy không | Đọc bảng hay đọc giấy trong túi |
| **`volatile`** | Biến luôn được đọc ghi ở chỗ chung | "Cấm chép" |
| **Bộ nhớ đệm CPU (cache)** | Bản sao gần CPU để đọc cho nhanh | Mảnh giấy trong túi |
| **CAS** | So sánh rồi thay: "nếu vẫn là 5 thì đổi thành 6" | "Nếu ghế còn trống thì tôi ngồi" |
| **Happens-before** | Lời hứa của Java: việc này xong thì việc kia chắc chắn thấy | Ký nhận bàn giao ca |
| **Singleton** | Cả chương trình chỉ có một đối tượng của lớp đó | Con dấu của công ty |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1.1, 2.1, 2.2, 3.1, 7 | Dùng đúng `volatile` và `AtomicInteger` |
| **Lần hai** | 1.2, 1.3, 2.3, 3.2, 3.3, 3.4, 4, 9 | Hiểu vì sao, và chọn đúng công cụ |
| **Khi ôn phỏng vấn** | 5, 6, 8 | Trả lời câu hỏi về CAS, singleton |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Đổi rồi mà không ai thấy

### 1.1. Vòng lặp không chịu dừng

```java
public class Main {
    static boolean stop = false;

    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            long rounds = 0;
            while (!stop) {                          // chờ tín hiệu
                rounds++;
            }
            System.out.println("worker stopped");
        });
        worker.setDaemon(true);                      // để chương trình thử này còn tắt được
        worker.start();

        Thread.sleep(500);
        stop = true;                                 // ra lệnh dừng
        System.out.println("main: stop = " + stop);

        worker.join(2000);                           // chờ hai giây
        System.out.println("two seconds later, still running: " + worker.isAlive());
    }
}
```

**Kết quả:**

```text
main: stop = true
two seconds later, still running: true
```

`main` đã đổi `stop` thành `true` từ lâu, mà `worker` vẫn quay. Không có `setDaemon` thì chương trình này **không bao giờ tắt**. Dòng `worker stopped` không hề xuất hiện.

### 1.2. Vì sao lại thế?

Đọc ghi bộ nhớ chính chậm hơn CPU rất nhiều, nên cả máy ảo lẫn CPU đều tìm cách đi tắt:

- **Máy ảo Java** thấy trong vòng lặp không có gì đổi `stop`, nên đọc nó **một lần** rồi nhớ luôn. Vòng lặp thành `while (true)`.
- **CPU** giữ bản sao dữ liệu ở bộ nhớ đệm riêng của mỗi lõi.
- Cả hai còn được phép **đảo thứ tự** các câu lệnh, miễn là **trong một luồng** nhìn vào vẫn đúng.

Với chương trình một luồng, mọi mẹo này đều vô hại và làm code nhanh hơn nhiều. Với nhiều luồng, nó thành chuyện của anh Tú: đọc mảnh giấy trong túi.

![Mỗi luồng đọc một bản sao riêng, volatile buộc đọc ghi ở chỗ chung](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/03-visibility.png)

### 1.3. Happens-before: khi nào chắc chắn thấy?

Java không hứa bạn luôn thấy thay đổi của luồng khác. Nó chỉ hứa trong những trường hợp cụ thể, gọi là quan hệ **happens-before**:

| Luồng A làm | Luồng B làm sau đó | B chắc chắn thấy mọi thứ A đã ghi trước đó |
| :--- | :--- | :---: |
| Trả khóa `synchronized` | Lấy **cùng** khóa đó | Có |
| Ghi biến `volatile` | Đọc biến đó | Có |
| Gọi `b.start()` | Bắt đầu chạy | Có |
| Kết thúc | Gọi `a.join()` xong | Có |
| Ghi một biến thường | Đọc biến đó | **Không hứa** |

Dòng cuối là ví dụ ở mục 1.1. Nhờ dòng thứ tư mà các ví dụ dùng `join()` ở hai bài trước luôn đọc đúng kết quả.

---

## 2. volatile

### 2.1. Một từ sửa được lỗi

```java
public class Main {
    static volatile boolean stop = false;            // thêm đúng một từ

    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            long rounds = 0;
            while (!stop) {
                rounds++;
            }
            System.out.println("worker stopped");
        });
        worker.setDaemon(true);
        worker.start();

        Thread.sleep(500);
        stop = true;
        worker.join(2000);
        System.out.println("still running: " + worker.isAlive());
    }
}
```

**Kết quả:**

```text
worker stopped
still running: false
```

`volatile` nói với máy ảo: biến này **luôn phải đọc và ghi ở chỗ chung**, cấm nhớ, cấm đảo thứ tự qua nó.

### 2.2. Nhìn thấy không có nghĩa là an toàn

```java
public class Main {
    static volatile int count = 0;

    public static void main(String[] args) throws InterruptedException {
        Runnable job = () -> {
            for (int i = 0; i < 5_000_000; i++) {
                count++;                             // vẫn là đọc, cộng, ghi
            }
        };
        Thread a = new Thread(job);
        Thread b = new Thread(job);
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println("expected 10000000, lost some: " + (count < 10_000_000));
    }
}
```

**Kết quả:**

```text
expected 10000000, lost some: true
```

(Ra `false` thì chạy lại: hai luồng tình cờ không chạy cùng lúc.)

Cả hai luồng luôn thấy giá trị **mới nhất**, nhưng vẫn có thể cùng thấy 50 rồi cùng ghi 51. `volatile` sửa chuyện **nhìn**, không sửa chuyện **chen vào giữa**.

| | `volatile` | `synchronized` |
| :--- | :---: | :---: |
| Thấy giá trị mới nhất | Có | Có |
| Không ai chen vào giữa | **Không** | Có |
| Có luồng phải đứng chờ | Không | Có |
| Dùng được cho | Biến | Đoạn code |

### 2.3. Khi nào dùng volatile là đủ?

Khi việc ghi **không phụ thuộc** giá trị cũ, và biến đứng một mình:

- **Cờ hiệu**: `running`, `shutdownRequested`. Chỉ có bật và tắt.
- **Một người ghi, nhiều người đọc**: nhiệt độ mới nhất từ cảm biến.
- **Thay cả đối tượng bất biến**: `volatile Config config`, khi cấu hình đổi thì gán một `Config` mới hoàn toàn.

Để ý trường hợp cuối: `volatile` áp dụng cho **biến**, không áp dụng cho những gì bên trong đối tượng. `volatile List<String> list` rồi `list.add(...)` thì không được bảo vệ gì cả.

---

## 3. Các lớp Atomic

### 3.1. AtomicInteger: máy bấm

```java
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger count = new AtomicInteger();
        Runnable job = () -> {
            for (int i = 0; i < 500_000; i++) {
                count.incrementAndGet();             // một cú bấm trọn vẹn
            }
        };
        Thread a = new Thread(job);
        Thread b = new Thread(job);
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println(count.get());
    }
}
```

**Kết quả:**

```text
1000000
```

Đúng, mà không có khóa nào. Các phương thức hay dùng:

| Phương thức | Làm gì | Trả về |
| :--- | :--- | :--- |
| `get()`, `set(v)` | Đọc, ghi, có tầm nhìn như `volatile` | |
| `incrementAndGet()` | Cộng 1 | Giá trị **mới** |
| `getAndIncrement()` | Cộng 1 | Giá trị **cũ** |
| `addAndGet(n)` | Cộng `n` | Giá trị mới |
| `updateAndGet(x -> ...)` | Tính giá trị mới bằng một hàm | Giá trị mới |
| `compareAndSet(cũ, mới)` | Nếu vẫn là `cũ` thì đổi thành `mới` | Đổi được hay không |

Mẹo đọc tên: chữ nào đứng trước thì xảy ra trước. `getAndIncrement` là lấy rồi mới tăng, giống `i++`. `incrementAndGet` giống `++i`.

### 3.2. CAS: so sánh rồi thay

Không khóa thì làm sao không ai chen vào? CPU có sẵn một lệnh đặc biệt tên là **compare-and-swap**: *"nếu ô nhớ này **vẫn** là 5 thì đổi thành 6, và báo cho tôi biết có đổi được không"*. Cả câu đó là **một** lệnh, không chia nhỏ được.

Thử tự viết phép cộng bằng CAS để thấy nó hoạt động:

```java
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static final AtomicInteger value = new AtomicInteger();
    static final AtomicInteger retries = new AtomicInteger();

    static void increase() {
        while (true) {
            int seen = value.get();                          // 1. nhìn: đang là 5
            if (value.compareAndSet(seen, seen + 1)) {       // 2. nếu VẪN là 5 thì đổi thành 6
                return;
            }
            retries.incrementAndGet();                       // 3. có người nhanh hơn, nhìn lại từ đầu
        }
    }

    public static void main(String[] args) throws InterruptedException {
        System.out.println(value.compareAndSet(99, 100) + " " + value.get());    // không phải 99 nên không đổi
        Runnable job = () -> {
            for (int i = 0; i < 5_000_000; i++) {
                increase();
            }
        };
        Thread a = new Thread(job);
        Thread b = new Thread(job);
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println(value.get() + ", someone was faster at least once: " + (retries.get() > 0));
    }
}
```

**Kết quả:**

```text
false 0
10000000, someone was faster at least once: true
```

![Hai luồng cùng nhìn thấy 5, một luồng đổi được, luồng kia thất bại và thử lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/03-cas.png)

Hai cách nghĩ khác nhau:

- **Khóa là bi quan**: "chắc sẽ có người chen vào, chặn cửa trước đã".
- **CAS là lạc quan**: "chắc không ai chen đâu, cứ làm, lỡ có thì làm lại".

Cột `version` trong [database](../../system-design/01-race-condition.md) cũng là cách nghĩ lạc quan này.

### 3.3. Kiểm tra rồi làm, bằng Atomic

Bán vé mà không khóa. Đừng viết `if (tickets.get() > 0) tickets.decrementAndGet()`: hai lời gọi, khe hở vẫn còn. Phải gói cả kiểm tra lẫn thay đổi vào **một** lần CAS:

```java
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static boolean buy(AtomicInteger tickets) {
        int before = tickets.getAndUpdate(t -> t > 0 ? t - 1 : 0);    // còn thì trừ, hết thì thôi
        return before > 0;                                            // trước đó còn vé nghĩa là mình mua được
    }

    public static void main(String[] args) throws InterruptedException {
        AtomicInteger tickets = new AtomicInteger(5);
        AtomicInteger sold = new AtomicInteger();
        Thread[] fans = new Thread[50];
        for (int i = 0; i < fans.length; i++) {
            fans[i] = new Thread(() -> {
                if (buy(tickets)) {
                    sold.incrementAndGet();
                }
            });
            fans[i].start();
        }
        for (Thread f : fans) {
            f.join();
        }
        System.out.println("sold " + sold.get() + ", left " + tickets.get());
    }
}
```

**Kết quả:**

```text
sold 5, left 0
```

Hàm đưa cho `getAndUpdate` có thể bị gọi **nhiều lần** khi phải thử lại, nên nó chỉ được tính toán, không được in, không gửi email, không đổi gì bên ngoài.

### 3.4. AtomicReference: đổi cả một đối tượng

Cần đổi **hai** con số cùng lúc thì hai `AtomicInteger` không giúp được. Gói chúng vào một `record` bất biến rồi đổi cả gói:

```java
import java.util.concurrent.atomic.AtomicReference;

record Stats(int count, int max) {
    Stats add(int x) {
        return new Stats(count + 1, Math.max(max, x));
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        AtomicReference<Stats> stats = new AtomicReference<>(new Stats(0, 0));
        Thread[] t = new Thread[4];
        for (int i = 0; i < t.length; i++) {
            int base = i * 1000;
            t[i] = new Thread(() -> {
                for (int k = 1; k <= 1000; k++) {
                    int x = base + k;
                    stats.updateAndGet(s -> s.add(x));
                }
            });
            t[i].start();
        }
        for (Thread x : t) {
            x.join();
        }
        System.out.println(stats.get());
    }
}
```

**Kết quả:**

```text
Stats[count=4000, max=4000]
```

Người đọc luôn thấy một cặp `count` và `max` **khớp nhau**, không bao giờ thấy cái mới cái cũ.

---

## 4. Cái nào nhanh hơn?

Đo 8 triệu lần cộng, chia cho các luồng, JDK 21, máy 2 lõi, lấy lần nhanh nhất trong năm lần. Mỗi máy một khác, và riêng `synchronized` dao động rất mạnh giữa các lần đo, nên chỉ nhìn **xu hướng**:

| Số luồng | `synchronized` | `AtomicLong` | `LongAdder` |
| ---: | ---: | ---: | ---: |
| 1 | khoảng 35 ms | khoảng 53 ms | khoảng 65 ms |
| 2 | 120 đến 490 ms | khoảng 67 ms | khoảng 35 ms |
| 8 | 330 đến 510 ms | khoảng 155 ms | khoảng 40 ms |

![Biểu đồ thời gian cộng 8 triệu lần bằng synchronized, AtomicLong và LongAdder](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/03-speed.png)

- **Một luồng**: chẳng ai giành với ai, khóa rất rẻ.
- **Nhiều luồng cùng giành một con số**: Atomic nhanh hơn khóa, vì không ai phải đứng chờ.
- **`LongAdder`** nhanh nhất khi đông: nó giữ **nhiều ô**, mỗi luồng cộng vào ô của mình, khi hỏi `sum()` thì mới cộng lại.

Vì vậy `LongAdder` hợp với **thống kê** (đếm lượt truy cập). Nó không hợp khi mỗi lần cộng phải biết ngay kết quả, ví dụ phát số thứ tự. Lúc đó dùng `AtomicLong`.

---

## 5. Singleton an toàn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Bản sai và bản đúng

Singleton là lớp chỉ được có **một** đối tượng. Bản đơn giản nhất bị đúng lỗi "kiểm tra rồi làm":

```java
import java.util.concurrent.atomic.AtomicInteger;

class Config {
    static final AtomicInteger created = new AtomicInteger();
    private static Config instance;

    private Config() {
        created.incrementAndGet();
        try {
            Thread.sleep(50);                        // đọc cấu hình mất một lúc
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    static Config get() {
        if (instance == null) {                      // nhiều luồng cùng thấy null
            instance = new Config();
        }
        return instance;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread[] t = new Thread[5];
        for (int i = 0; i < t.length; i++) {
            t[i] = new Thread(Config::get);
            t[i].start();
        }
        for (Thread x : t) {
            x.join();
        }
        System.out.println("only one object: " + (Config.created.get() == 1));
    }
}
```

**Kết quả:**

```text
only one object: false
```

Cách viết tốt nhất dựa vào một lời hứa có sẵn của Java: **mỗi lớp chỉ được nạp một lần**, và việc nạp lớp an toàn với nhiều luồng.

```java
import java.util.concurrent.atomic.AtomicInteger;

class Config {
    static final AtomicInteger created = new AtomicInteger();

    private Config() {
        created.incrementAndGet();
    }

    private static class Holder {                    // chỉ được nạp khi có người gọi get()
        static final Config INSTANCE = new Config();
    }

    static Config get() {
        return Holder.INSTANCE;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("before anyone asks: " + Config.created.get());
        Thread[] t = new Thread[20];
        for (int i = 0; i < t.length; i++) {
            t[i] = new Thread(Config::get);
            t[i].start();
        }
        for (Thread x : t) {
            x.join();
        }
        System.out.println("after 20 threads  : " + Config.created.get());
    }
}
```

**Kết quả:**

```text
before anyone asks: 0
after 20 threads  : 1
```

Không khóa, không `volatile`, chỉ tạo khi cần. Còn ngắn hơn nữa là dùng `enum` có một hằng số.

### 5.2. Double-checked locking

Bản này hay bị hỏi khi phỏng vấn, không phải vì nên dùng, mà vì nó kiểm tra bạn có hiểu `volatile` không:

```java
// minh họa
private static volatile Config instance;        // thiếu volatile là sai

static Config get() {
    if (instance == null) {                     // kiểm tra lần 1, không khóa, cho nhanh
        synchronized (Config.class) {
            if (instance == null) {             // kiểm tra lần 2, trong khóa, cho đúng
                instance = new Config();
            }
        }
    }
    return instance;
}
```

Vì sao cần `volatile`? `instance = new Config()` gồm nhiều bước, và Java được phép đảo thứ tự: **gán địa chỉ trước, chạy constructor sau**. Luồng khác ở lần kiểm tra đầu có thể thấy `instance` khác `null` nhưng đối tượng bên trong còn **chưa dựng xong**. `volatile` cấm việc đảo này.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Vấn đề ABA

CAS chỉ hỏi "có **vẫn là** A không?". Nếu giữa chừng có người đổi A thành B rồi đổi lại A, CAS không biết. Với con số đếm thì không sao. Với các cấu trúc dữ liệu tự viết bằng con trỏ thì có thể sai. Cách sửa: gắn thêm số phiên bản, bằng `AtomicStampedReference`.

### 6.2. long và double

Với biến `long` và `double` thường, Java cho phép ghi thành **hai nửa** 32 bit. Về lý thuyết, luồng khác có thể đọc được nửa cũ nửa mới. Thêm `volatile` thì bảo đảm trọn vẹn. Trên máy 64 bit ngày nay hiếm khi gặp, nhưng vẫn là câu hỏi phỏng vấn.

### 6.3. final cũng là một lời hứa

Đối tượng có mọi thuộc tính `final`, và constructor không để lộ `this` ra ngoài, thì mọi luồng thấy nó đều thấy các thuộc tính đó **đã được gán đầy đủ**, không cần `volatile`. Đây là lý do `String` và `record` an toàn khi chia sẻ.

---

## 7. Chọn cái nào?

| Tình huống | Dùng |
| :--- | :--- |
| Cờ bật tắt, một người ghi nhiều người đọc | `volatile` |
| Một con số tăng giảm, phát số thứ tự | `AtomicInteger`, `AtomicLong` |
| Đếm thống kê, rất đông người ghi | `LongAdder` |
| Vài giá trị phải đổi cùng nhau, gói được vào đối tượng bất biến | `AtomicReference` |
| Nhiều biến, nhiều bước, hoặc cả một danh sách | `synchronized`, hoặc `Lock` ở [bài 4](./04-locks-and-deadlock.md) |
| Không ai sửa | Không cần gì cả: `final` |

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Trước hay sau?

```java
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    public static void main(String[] args) {
        AtomicInteger n = new AtomicInteger(5);
        System.out.print(n.getAndIncrement() + " ");
        System.out.print(n.incrementAndGet() + " ");
        System.out.print(n.getAndAdd(10) + " ");
        System.out.print(n.updateAndGet(x -> x * 2) + " ");
        System.out.println(n.compareAndSet(5, 0) + " " + n.get());
    }
}
```

**Kết quả:**

```text
5 7 7 34 false 34
```

5 (rồi thành 6), 7, 7 (rồi thành 17), 34. Lần cuối không phải 5 nên không đổi.

### 8.2. Hai số atomic có khớp nhau không?

```java
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static void pause() {
        try {
            Thread.sleep(2);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        AtomicInteger left = new AtomicInteger(100);
        AtomicInteger right = new AtomicInteger(0);
        AtomicBoolean sawWrongTotal = new AtomicBoolean();

        Thread mover = new Thread(() -> {
            for (int i = 0; i < 20; i++) {
                left.decrementAndGet();
                pause();                             // khe hở giữa hai thao tác
                right.incrementAndGet();
            }
        });
        Thread watcher = new Thread(() -> {
            while (mover.isAlive()) {
                if (left.get() + right.get() != 100) {
                    sawWrongTotal.set(true);
                }
            }
        });
        mover.start();                               // mover chạy trước, nếu không watcher thấy nó chưa sống và thoát ngay
        watcher.start();
        mover.join();
        watcher.join();
        System.out.println("final total " + (left.get() + right.get()));
        System.out.println("someone saw a wrong total: " + sawWrongTotal.get());
    }
}
```

**Kết quả:**

```text
final total 100
someone saw a wrong total: true
```

Từng thao tác thì trọn vẹn, nhưng **giữa** hai thao tác vẫn có lúc tổng chỉ là 99. Người xem nhìn đúng lúc đó sẽ thấy mất một đồng. Muốn hai số luôn khớp thì gói vào một `record`, hoặc khóa.

### 8.3. volatile và mảng

```java
public class Main {
    static volatile int[] data = {1, 2, 3};

    public static void main(String[] args) {
        data[0] = 99;                                // không phải là ghi vào biến volatile
        int[] copy = data.clone();
        copy[1] = 88;
        data = copy;                                 // đây mới là ghi vào biến volatile
        System.out.println(data[0] + " " + data[1]);
    }
}
```

**Kết quả:**

```text
99 88
```

Một luồng thì kết quả dĩ nhiên đúng. Điều cần nhớ là hai dòng chú thích: `volatile` chỉ bảo vệ **biến** `data`, không bảo vệ từng ô bên trong. Muốn an toàn từng ô thì dùng `AtomicIntegerArray`.

---

## 9. Ví dụ tổng hợp: bảng thống kê của máy chủ

Nhiều luồng phục vụ khách, cuối cùng `main` in báo cáo. Mỗi con số dùng đúng công cụ của nó:

```java
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.atomic.AtomicReference;
import java.util.concurrent.atomic.LongAdder;

record Limits(int maxActive, String message) { }

class ServerStats {
    private final LongAdder requests = new LongAdder();              // đếm đông người: LongAdder
    private final AtomicInteger active = new AtomicInteger();        // cần biết giá trị ngay: AtomicInteger
    private final AtomicLong slowest = new AtomicLong();             // giữ số lớn nhất
    private final AtomicReference<Limits> limits = new AtomicReference<>(new Limits(3, "normal"));
    private final LongAdder refused = new LongAdder();
    private volatile boolean open = true;                            // cờ hiệu: volatile

    boolean enter() {
        if (!open) {
            return false;
        }
        int max = limits.get().maxActive();
        int before = active.getAndUpdate(a -> a < max ? a + 1 : a);  // còn chỗ thì vào
        boolean ok = before < max;
        (ok ? requests : refused).increment();
        return ok;
    }

    void leave(long millis) {
        active.decrementAndGet();
        slowest.accumulateAndGet(millis, Math::max);
    }

    void change(Limits newLimits) {
        limits.set(newLimits);                                       // thay cả gói một lần
    }

    void close() {
        open = false;
    }

    String report() {
        return "served " + requests.sum() + ", active " + active.get() + ", slowest " + slowest.get() + " ms, mode " + limits.get().message();
    }

    long total() {
        return requests.sum() + refused.sum();
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        ServerStats stats = new ServerStats();
        AtomicInteger tooMany = new AtomicInteger();
        AtomicInteger inside = new AtomicInteger();

        Thread[] users = new Thread[8];
        for (int i = 0; i < users.length; i++) {
            int me = i;
            users[i] = new Thread(() -> {
                for (int k = 0; k < 20; k++) {
                    if (stats.enter()) {
                        if (inside.incrementAndGet() > 5) {
                            tooMany.incrementAndGet();
                        }
                        try {
                            Thread.sleep(2);
                        } catch (InterruptedException e) {
                            Thread.currentThread().interrupt();
                        }
                        inside.decrementAndGet();
                        stats.leave(10 + me);
                    }
                }
            });
            users[i].start();
        }
        Thread.sleep(10);
        stats.change(new Limits(5, "busy evening"));
        for (Thread u : users) {
            u.join();
        }
        stats.close();
        System.out.println("counted every visit: " + (stats.total() == 160));
        System.out.println("limit was broken   : " + (tooMany.get() > 0));
        System.out.println("after closing      : " + stats.enter());
        System.out.println("nobody left inside : " + stats.report().contains("active 0"));
    }
}
```

**Kết quả:**

```text
counted every visit: true
limit was broken   : false
after closing      : false
nobody left inside : true
```

Không có một chữ `synchronized` nào, và không ai phải chờ ai. Nhưng để ý: làm được như vậy vì mỗi con số **đứng độc lập**. Nếu luật là "tổng số khách và doanh thu phải luôn khớp nhau" thì hãy quay về dùng khóa.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Cờ dừng không có `volatile` | Vòng lặp chạy mãi, chỉ xảy ra khi chạy lâu |
| 2 | `volatile int count; count++` | Vẫn mất cập nhật. Dùng `AtomicInteger` |
| 3 | `if (a.get() > 0) a.decrementAndGet()` | Khe hở ở giữa. Dùng `getAndUpdate` |
| 4 | Hai `AtomicInteger` phải khớp nhau | Có lúc lệch. Gói vào `AtomicReference<record>` |
| 5 | Hàm trong `updateAndGet` có tác dụng phụ | Có thể chạy nhiều lần |
| 6 | `volatile` cho `List` rồi `add` vào | Chỉ biến được bảo vệ. Dùng danh sách an toàn, hoặc thay cả danh sách |
| 7 | Double-checked locking thiếu `volatile` | Có thể thấy đối tượng chưa dựng xong |
| 8 | Dùng `LongAdder` để phát số thứ tự | Không trả về giá trị sau khi cộng. Dùng `AtomicLong` |
| 9 | Thêm `sleep` hay `println` thấy hết lỗi, tưởng đã sửa | Chỉ làm lỗi trốn đi |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Luồng này đổi một biến thường, luồng kia **có thể không bao giờ thấy**.
> - **`volatile`**: luôn đọc ghi ở chỗ chung. Giải quyết **tầm nhìn**, không giải quyết `count++`.
> - **Atomic**: đọc, tính, ghi thành một bước trọn vẹn, không cần khóa.
> - **CAS**: "nếu vẫn là giá trị tôi đã thấy thì đổi, không thì làm lại".
> - Nhiều giá trị phải khớp nhau: gói vào `record` rồi dùng `AtomicReference`, hoặc khóa.
> - Đếm thống kê đông người: `LongAdder`.
> - Singleton: dùng lớp `Holder` hoặc `enum`.
> - `synchronized`, `volatile`, `start`, `join` đều tạo quan hệ **happens-before**.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Chọn công cụ

Chọn `volatile`, `AtomicInteger`, `LongAdder`, `AtomicReference`, `synchronized`, hoặc "không cần gì":

1. Biến `maintenanceMode`, quản trị viên bật tắt, mọi yêu cầu đọc.
2. Phát mã đơn hàng 1, 2, 3...
3. Đếm số lần trang chủ được xem, hàng nghìn lần mỗi giây.
4. Chuyển tiền: trừ bên này, cộng bên kia.
5. Tỉ giá gồm `mua`, `bán`, `giờ cập nhật`, được thay mới mỗi phút.
6. Hằng số thuế suất.

<details>
<summary><b>Gợi ý</b></summary>

Hỏi: giá trị mới có phụ thuộc giá trị cũ không? Có mấy giá trị phải khớp nhau?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `volatile boolean`. Chỉ ghi đè, không phụ thuộc giá trị cũ.
2. `AtomicInteger` hoặc `AtomicLong`, dùng `incrementAndGet()` vì cần biết số vừa phát.
3. `LongAdder`.
4. `synchronized`, vì là hai tài khoản khác nhau và có điều kiện đủ tiền.
5. `volatile Rate rate` với `Rate` là `record`. Ghi đè cả gói thì `volatile` là đủ, không cần `AtomicReference`.
6. Không cần gì: `static final`.

</details>

### 12.2. Vừa: Số lớn nhất và bộ phát mã

(a) Viết `MaxTracker` có `offer(int)` và `max()` dùng **CAS tự viết** (`compareAndSet` trong vòng lặp), không dùng `accumulateAndGet`. (b) Viết `IdGenerator` phát mã dạng `HD-0001`, nhiều luồng cùng xin mà không trùng, không sót số nào.

**Kết quả cần in ra:**

```text
max 999
unique ids 2000, has first true, has last true
```

<details>
<summary><b>Gợi ý</b></summary>

(a) Nếu số đưa vào không lớn hơn số đang giữ thì thoát luôn, khỏi CAS. (b) Gom mọi mã vào một `Set` an toàn với nhiều luồng, `ConcurrentHashMap.newKeySet()`, rồi đếm.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

class MaxTracker {
    private final AtomicInteger max = new AtomicInteger(Integer.MIN_VALUE);

    void offer(int x) {
        while (true) {
            int seen = max.get();
            if (x <= seen || max.compareAndSet(seen, x)) {
                return;
            }
        }
    }

    int max() {
        return max.get();
    }
}

class IdGenerator {
    private final AtomicInteger next = new AtomicInteger();

    String next() {
        return "HD-%04d".formatted(next.incrementAndGet());
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        MaxTracker tracker = new MaxTracker();
        IdGenerator ids = new IdGenerator();
        Set<String> seen = ConcurrentHashMap.newKeySet();
        Thread[] t = new Thread[4];
        for (int i = 0; i < t.length; i++) {
            int me = i;
            t[i] = new Thread(() -> {
                for (int k = 0; k < 500; k++) {
                    tracker.offer((k * 37 + me * 101) % 1000);
                    seen.add(ids.next());
                }
            });
            t[i].start();
        }
        for (Thread x : t) {
            x.join();
        }
        System.out.println("max " + tracker.max());
        System.out.println("unique ids " + seen.size() + ", has first " + seen.contains("HD-0001") + ", has last " + seen.contains("HD-2000"));
    }
}
```

`IdGenerator` chỉ đúng trong một chương trình. Khởi động lại là đếm lại từ 1, và hai máy chủ thì phát trùng. Mã thật nên để database sinh ra.

</details>

### 12.3. Khó: Ngăn xếp không khóa

Viết `LockFreeStack<T>` có `push` và `pop` (trả về `Optional<T>`) bằng `AtomicReference` trỏ tới đỉnh, không dùng khóa. Cho 4 luồng cùng đẩy vào 1000 số, rồi 4 luồng cùng lấy ra, kiểm tra không mất và không trùng.

**Kết quả cần in ra:**

```text
popped 4000, unique 4000, empty now true
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi nút là một `record Node<T>(T value, Node<T> next)`. `push`: đọc đỉnh, tạo nút trỏ tới đỉnh đó, CAS đỉnh. Hỏng thì làm lại từ bước đọc. Giống [Stack bằng danh sách liên kết](../collections/05-stack.md).

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Optional;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.atomic.AtomicReference;
import java.util.function.IntConsumer;

class LockFreeStack<T> {
    private record Node<T>(T value, Node<T> next) { }

    private final AtomicReference<Node<T>> top = new AtomicReference<>();

    void push(T value) {
        Node<T> seen;
        do {
            seen = top.get();
        } while (!top.compareAndSet(seen, new Node<>(value, seen)));
    }

    Optional<T> pop() {
        while (true) {
            Node<T> seen = top.get();
            if (seen == null) {
                return Optional.empty();
            }
            if (top.compareAndSet(seen, seen.next())) {
                return Optional.of(seen.value());
            }
        }
    }
}

public class Main {
    static void runFour(IntConsumer job) throws InterruptedException {
        Thread[] t = new Thread[4];
        for (int i = 0; i < 4; i++) {
            int me = i;
            t[i] = new Thread(() -> job.accept(me));
            t[i].start();
        }
        for (Thread x : t) {
            x.join();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        LockFreeStack<Integer> stack = new LockFreeStack<>();
        runFour(me -> {
            for (int k = 0; k < 1000; k++) {
                stack.push(me * 1000 + k);
            }
        });

        Set<Integer> seen = ConcurrentHashMap.newKeySet();
        AtomicInteger popped = new AtomicInteger();
        runFour(me -> {
            Optional<Integer> x;
            while ((x = stack.pop()).isPresent()) {
                seen.add(x.get());
                popped.incrementAndGet();
            }
        });
        System.out.println("popped " + popped.get() + ", unique " + seen.size() + ", empty now " + stack.pop().isEmpty());
    }
}
```

`ConcurrentLinkedQueue` và `ConcurrentLinkedDeque` của Java được viết theo tinh thần này. Vì `Node` bất biến và luôn được tạo mới, ở đây không gặp vấn đề ABA.

</details>

---

## 13. Câu hỏi ôn tập

### Tầm nhìn

<details>
<summary><b>Câu 1:</b> Vấn đề tầm nhìn (visibility) là gì?</summary>

Luồng này đổi một biến nhưng luồng khác không thấy, vì đang dùng bản đã nhớ sẵn.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao <code>while (!stop)</code> với biến thường có thể chạy mãi?</summary>

Máy ảo thấy vòng lặp không đổi `stop` nên đọc một lần rồi nhớ luôn.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao Java và CPU không luôn đọc giá trị mới nhất?</summary>

Vì đọc bộ nhớ chính rất chậm. Nhớ sẵn và đảo thứ tự làm chương trình một luồng nhanh hơn.

</details>

<details>
<summary><b>Câu 4:</b> Happens-before là gì?</summary>

Quan hệ bảo đảm rằng những gì luồng này ghi trước một mốc sẽ được luồng kia thấy sau mốc đó.

</details>

<details>
<summary><b>Câu 5:</b> Kể ba thứ tạo ra happens-before.</summary>

Trả rồi lấy cùng một khóa, ghi rồi đọc cùng biến `volatile`, `start()` và `join()`.

</details>

### volatile

<details>
<summary><b>Câu 6:</b> <code>volatile</code> bảo đảm điều gì?</summary>

Mọi lần đọc thấy giá trị ghi gần nhất, và không đảo thứ tự lệnh qua nó.

</details>

<details>
<summary><b>Câu 7:</b> <code>volatile int count</code> rồi <code>count++</code> có an toàn không?</summary>

Không. Vẫn là ba bước đọc, cộng, ghi. `volatile` giúp hai luồng cùng đọc thấy số 5 mới nhất, nhưng cả hai vẫn cùng ghi 6. Dùng `AtomicInteger`.

</details>

<details>
<summary><b>Câu 8:</b> <code>volatile</code> khác <code>synchronized</code> ở đâu?</summary>

`volatile` chỉ lo tầm nhìn và không làm luồng nào chờ. `synchronized` lo cả tầm nhìn lẫn loại trừ nhau.

</details>

<details>
<summary><b>Câu 9:</b> Khi nào <code>volatile</code> là đủ?</summary>

Khi ghi không phụ thuộc giá trị cũ, như cờ hiệu, hoặc thay cả một đối tượng bất biến.

</details>

<details>
<summary><b>Câu 10:</b> <code>volatile List&lt;String&gt; list</code> rồi <code>list.add(...)</code> có an toàn không?</summary>

Không. `volatile` chỉ áp dụng cho biến `list`, không cho nội dung danh sách.

</details>

### Atomic

<details>
<summary><b>Câu 11:</b> <code>AtomicInteger</code> giải quyết vấn đề gì?</summary>

Cho phép đọc, tính, ghi một số nguyên thành một bước trọn vẹn mà không cần khóa.

</details>

<details>
<summary><b>Câu 12:</b> <code>getAndIncrement</code> khác <code>incrementAndGet</code> thế nào?</summary>

Cái đầu trả về giá trị trước khi tăng. Cái sau trả về giá trị sau khi tăng.

</details>

<details>
<summary><b>Câu 13:</b> CAS là gì?</summary>

Compare-and-swap: nếu ô nhớ vẫn là giá trị mong đợi thì đổi sang giá trị mới, trong một lệnh CPU duy nhất.

</details>

<details>
<summary><b>Câu 14:</b> CAS thất bại thì làm gì?</summary>

Đọc lại giá trị mới nhất, tính lại, rồi thử lại. Vòng lặp này nằm sẵn trong `incrementAndGet()` và `updateAndGet(...)`, bạn không phải tự viết.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao gọi khóa là bi quan, CAS là lạc quan?</summary>

Khóa chặn trước vì cho rằng sẽ có tranh chấp. CAS cứ làm, có tranh chấp thì làm lại.

</details>

<details>
<summary><b>Câu 16:</b> <code>if (n.get() &gt; 0) n.decrementAndGet();</code> sai ở đâu?</summary>

Giữa hai lời gọi có khe hở. Dùng `getAndUpdate(x -> x > 0 ? x - 1 : 0)`.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao hàm đưa vào <code>updateAndGet</code> không được có tác dụng phụ?</summary>

Nó có thể bị gọi nhiều lần khi CAS thất bại. Ví dụ in ra màn hình hay gửi email trong đó thì có thể bị làm hai, ba lần. Hàm chỉ nên tính từ giá trị cũ ra giá trị mới.

</details>

<details>
<summary><b>Câu 18:</b> Khi nào dùng <code>AtomicReference</code>?</summary>

Khi muốn đổi trọn một đối tượng bất biến, ví dụ nhiều giá trị phải khớp nhau gói trong `record`.

</details>

<details>
<summary><b>Câu 19:</b> Hai <code>AtomicInteger</code> có bảo đảm luôn khớp nhau không?</summary>

Không. Từng cái thì trọn vẹn, nhưng giữa hai lần đổi vẫn có lúc lệch.

</details>

<details>
<summary><b>Câu 20:</b> <code>LongAdder</code> khác <code>AtomicLong</code> thế nào?</summary>

`LongAdder` chia ra nhiều ô nên nhanh hơn khi nhiều luồng cùng cộng, nhưng không trả về giá trị sau mỗi lần cộng.

</details>

<details>
<summary><b>Câu 21:</b> Atomic có luôn nhanh hơn <code>synchronized</code> không?</summary>

Không. Khi chỉ một luồng dùng thì khóa cũng rất rẻ. Atomic có lợi khi nhiều luồng cùng tranh một giá trị.

</details>

### Singleton

<details>
<summary><b>Câu 22:</b> Vì sao singleton viết <code>if (instance == null) instance = new X();</code> không an toàn?</summary>

Nhiều luồng cùng thấy `null` và cùng tạo đối tượng. Khi đó có hai kho dữ liệu, hai hồ kết nối, dữ liệu ghi vào cái này mà đọc ở cái kia.

</details>

<details>
<summary><b>Câu 23:</b> Cách viết singleton nào nên dùng?</summary>

Lớp `Holder` tĩnh lồng bên trong, hoặc `enum`. `enum` ngắn nhất và còn chống được cả reflection lẫn serialization. Trong Spring thì khỏi viết, mỗi bean mặc định đã là một đối tượng duy nhất.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao cách <code>Holder</code> an toàn?</summary>

Java bảo đảm mỗi lớp chỉ được khởi tạo một lần, dù nhiều luồng cùng dùng.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao double-checked locking cần <code>volatile</code>?</summary>

Để cấm đảo thứ tự, tránh việc luồng khác thấy đối tượng chưa chạy xong constructor.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao phải kiểm tra <code>null</code> hai lần?</summary>

Lần đầu để khỏi khóa khi đã có. Lần sau, trong khóa, để chắc không ai vừa tạo trước.

</details>

### Đào sâu

<details>
<summary><b>Câu 27:</b> Vấn đề ABA là gì?</summary>

Giá trị đổi từ A sang B rồi về A, CAS không nhận ra là đã có thay đổi.

</details>

<details>
<summary><b>Câu 28:</b> Ghi biến <code>long</code> thường có trọn vẹn không?</summary>

Java không bảo đảm, có thể ghi thành hai nửa. Thêm `volatile` thì trọn vẹn.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao <code>record</code> an toàn khi chia sẻ giữa các luồng?</summary>

Thuộc tính đều `final` nên không ai sửa, và mọi luồng thấy chúng đã được gán đầy đủ.

</details>

<details>
<summary><b>Câu 30:</b> Thêm <code>System.out.println</code> vào vòng lặp thì lỗi biến mất, vậy đã sửa xong chưa?</summary>

Chưa. `println` có khóa bên trong nên tình cờ làm mới giá trị. Lỗi vẫn còn đó, phải dùng `volatile` hoặc khóa.

</details>

---

| [« Bài 2: synchronized](./02-synchronized.md) | [Về đầu trang](#bài-3-nhìn-thấy-nhau-và-đếm-không-cần-khóa-volatile-và-atomic) | [Bài 4: Lock và deadlock »](./04-locks-and-deadlock.md) |
| :--- | :---: | ---: |
