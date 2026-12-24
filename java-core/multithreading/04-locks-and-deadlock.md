# Bài 4: Khóa linh hoạt và khóa chết (Lock và Deadlock)

> **Java Core · Đa luồng · Bài 4/10**
>
> `synchronized` rất tốt, nhưng cứng nhắc: đã đứng chờ là chờ mãi, không hỏi được "chờ 1 giây thôi có được không?". Java có loại khóa thứ hai, `ReentrantLock`, làm được những việc đó. Rồi khi chương trình có từ hai khóa trở lên, bạn sẽ gặp tình huống đáng sợ nhất của đa luồng: hai luồng **chờ nhau mãi mãi**, chương trình đứng im, không báo lỗi gì. Bài này dạy cách dùng khóa mới, cách nhận ra deadlock, và cách viết để nó không bao giờ xảy ra.

**Sau bài này bạn sẽ nắm được:**

- [x] Dùng `ReentrantLock` đúng khuôn, luôn trả khóa trong `finally`
- [x] Dùng `tryLock` để không phải chờ mãi
- [x] Dùng `ReadWriteLock` khi đọc nhiều ghi ít
- [x] Tạo ra một deadlock, và tìm ra nó bằng `jstack`
- [x] Kể bốn điều kiện của deadlock, và ba cách tránh
- [x] Phân biệt deadlock, livelock và starvation

**Bản đồ bài học:**

```mermaid
mindmap
  root((Lock và deadlock))
    ReentrantLock
      lock rồi unlock
      unlock trong finally
      tryLock có hạn chờ
    ReadWriteLock
      Nhiều người đọc
      Một người ghi
    Deadlock
      Chờ nhau thành vòng
      Bốn điều kiện
      Tìm bằng jstack
    Tránh deadlock
      Lấy khóa theo thứ tự
      Chờ có hạn
      Dùng một khóa
    Họ hàng
      Livelock
      Starvation
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **hai thợ sơn, một cây cọ, một cái thang**: mỗi người giữ một món và chờ món kia.
> 2. Khi dạy, cho hai học sinh, mỗi em cầm một món và chỉ được buông ra khi đã có cả hai. Để cả lớp nhìn hai em đứng im. Rồi hỏi: "sửa luật thế nào để không kẹt nữa?".
> 3. Hãy tự chạy ví dụ deadlock rồi mở `jstack` xem một lần. Sau này gặp chương trình treo, bạn sẽ biết phải làm gì trong ba phút đầu.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2: synchronized](./02-synchronized.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21 trên máy 2 lõi.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [ReentrantLock](#1-reentrantlock)
2. [Những gì synchronized không làm được](#2-những-gì-synchronized-không-làm-được)
3. [ReadWriteLock: nhiều người đọc, một người ghi](#3-readwritelock-nhiều-người-đọc-một-người-ghi)
4. [Deadlock](#4-deadlock)
5. [Ba cách tránh deadlock](#5-ba-cách-tránh-deadlock)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: ngân hàng nhỏ](#8-ví-dụ-tổng-hợp-ngân-hàng-nhỏ)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán của chú Bình cần sơn lại. Có hai thợ, nhưng chỉ có **một cây cọ** và **một cái thang**. Muốn sơn thì phải có **cả hai**.

Sáng thứ hai:

- Anh Nam vớ lấy **cây cọ**, rồi đi tìm cái thang.
- Anh Bắc vớ lấy **cái thang**, rồi đi tìm cây cọ.

Nam nói: *"Đưa thang đây, tôi xong tôi đưa cọ."* Bắc nói: *"Đưa cọ đây, tôi xong tôi đưa thang."* Cả hai đều có lý. Cả hai đều chờ. Chiều chú Bình về, tường chưa có vệt sơn nào, và hai anh vẫn đứng nhìn nhau.

Không ai lười. Không ai làm sai. Họ chỉ **lấy đồ theo thứ tự khác nhau**.

Sáng thứ ba, chú dán tờ giấy lên cửa kho: ***"Ai cũng phải lấy THANG trước, rồi mới lấy CỌ."*** Nam tới trước, lấy thang, lấy cọ, sơn. Bắc tới sau, thấy hết thang thì ngồi uống trà. Nam xong thì tới Bắc. Chiều về, cả hai mặt tường đều xong.

Tình cảnh sáng thứ hai là **deadlock**. Tờ giấy trên cửa kho là cách sửa phổ biến nhất trong lập trình.

![Hai thợ sơn, một người giữ cọ chờ thang, một người giữ thang chờ cọ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/04-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`ReentrantLock`** | Khóa lấy và trả bằng lệnh | Chìa khóa phải tự tay trả |
| **`tryLock`** | Thử lấy, không được thì thôi | Vặn thử tay nắm cửa |
| **`ReadWriteLock`** | Nhiều người đọc cùng lúc, ghi thì một mình | Bảng thông báo: ai cũng đọc được, lúc sửa thì che lại |
| **Deadlock (khóa chết)** | Các luồng chờ nhau thành vòng, mãi mãi | Hai thợ sơn |
| **Livelock** | Cứ nhường nhau mãi, không ai đi được | Hai người gặp nhau ở hành lang hẹp, cùng né một bên |
| **Starvation (đói)** | Một luồng mãi không tới lượt | Xếp hàng mà cứ bị chen |
| **Thread dump** | Ảnh chụp mọi luồng đang làm gì | Camera an ninh |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1.1, 1.2, 4.1, 5.1 | Dùng được `ReentrantLock`, hiểu và tránh deadlock |
| **Lần hai** | 2, 3, 4.2, 4.3, 5.2, 5.3, 8 | Chờ có hạn, tìm deadlock trong chương trình đang chạy |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. ReentrantLock

### 1.1. Khuôn bắt buộc

```java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

class Counter {
    private final Lock lock = new ReentrantLock();
    private int count = 0;

    void increase() {
        lock.lock();                                // lấy khóa, đặt NGAY TRƯỚC try
        try {
            count++;
        } finally {
            lock.unlock();                          // luôn luôn trả
        }
    }

    int get() {
        lock.lock();
        try {
            return count;
        } finally {
            lock.unlock();
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Counter c = new Counter();
        Runnable job = () -> {
            for (int i = 0; i < 100_000; i++) {
                c.increase();
            }
        };
        Thread a = new Thread(job);
        Thread b = new Thread(job);
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println(c.get());
    }
}
```

**Kết quả:**

```text
200000
```

Cùng tác dụng như `synchronized`, cũng cho luồng đang giữ khóa vào lại. Khác ở chỗ: `synchronized` **tự** trả khóa, còn `Lock` thì **bạn** phải trả. Vì vậy `finally` là bắt buộc.

### 1.2. Quên finally thì sao?

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

public class Main {
    static final ReentrantLock LOCK = new ReentrantLock();

    static void careless(String text) {
        LOCK.lock();
        Integer.parseInt(text);                     // hỏng ở đây
        LOCK.unlock();                              // không bao giờ tới
    }

    public static void main(String[] args) throws InterruptedException {
        Thread first = new Thread(() -> {
            try {
                careless("x");
            } catch (NumberFormatException e) {
                System.out.println("first: bad number, leaving");
            }
        });
        first.start();
        first.join();

        boolean ok = LOCK.tryLock(1, TimeUnit.SECONDS);
        System.out.println("someone else can get the lock: " + ok);
        System.out.println("still locked, owner thread is " + first.getState());
    }
}
```

**Kết quả:**

```text
first: bad number, leaving
someone else can get the lock: false
still locked, owner thread is TERMINATED
```

Người giữ chìa đã **chết** mà chìa vẫn chưa trả. Từ nay không ai vào được nữa. `synchronized` không bao giờ gặp chuyện này. Đó là cái giá của sự linh hoạt.

---

## 2. Những gì synchronized không làm được

### 2.1. Chờ có hạn

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

public class Main {
    static final ReentrantLock PRINTER = new ReentrantLock();

    static void print(String who, int millis) {
        try {
            if (!PRINTER.tryLock(200, TimeUnit.MILLISECONDS)) {        // chờ tối đa 200 ms
                System.out.println(who + ": printer is busy, try again later");
                return;
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return;
        }
        try {
            System.out.println(who + ": printing");
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            PRINTER.unlock();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread a = new Thread(() -> print("An  ", 500));
        Thread b = new Thread(() -> print("Binh", 100));
        a.start();
        Thread.sleep(50);
        b.start();
        a.join();
        b.join();
        print("Binh", 100);
    }
}
```

**Kết quả:**

```text
An  : printing
Binh: printer is busy, try again later
Binh: printing
```

Bình được trả lời sau 200 ms thay vì đứng chờ không biết tới bao giờ. Với người dùng, "đang bận, thử lại sau" tốt hơn nhiều so với màn hình đứng im. `tryLock()` không tham số thì không chờ chút nào.

Để ý `tryLock` nằm **ngoài** khối `try/finally` thứ hai: chưa lấy được khóa thì không được trả. Trả khóa mà mình không giữ sẽ bị `IllegalMonitorStateException`.

### 2.2. So sánh

| | `synchronized` | `ReentrantLock` |
| :--- | :--- | :--- |
| Trả khóa | Tự động | Phải tự gọi trong `finally` |
| Chờ có hạn | Không | `tryLock(thời gian)` |
| Đang chờ mà bị ngắt thì dừng | Không | `lockInterruptibly()` |
| Lấy ở hàm này, trả ở hàm khác | Không | Được |
| Công bằng, ai tới trước vào trước | Không | `new ReentrantLock(true)`, đổi lại chậm hơn |
| Nhiều hàng chờ riêng | Một | Nhiều `Condition`, ở [bài 5](./05-producer-consumer.md) |
| Dễ viết sai | Khó | Dễ |

**Mặc định hãy dùng `synchronized`.** Chỉ chuyển sang `ReentrantLock` khi cần một trong những dòng ở giữa.

---

## 3. ReadWriteLock: nhiều người đọc, một người ghi

Đọc cùng lúc thì chẳng ai làm phiền ai. Chỉ khi có người **ghi** mới cần đứng một mình:

```java
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

class PriceList {
    private final Lock read;
    private final Lock write;
    private final Map<String, Integer> prices = new HashMap<>();

    PriceList(Lock read, Lock write) {
        this.read = read;
        this.write = write;
    }

    Integer get(String item) {
        read.lock();
        try {
            pause();                                // giả làm việc đọc mất một lúc
            return prices.get(item);
        } finally {
            read.unlock();
        }
    }

    void set(String item, int price) {
        write.lock();
        try {
            prices.put(item, price);
        } finally {
            write.unlock();
        }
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
    static long tenReaders(PriceList list) throws InterruptedException {
        list.set("tea", 15);
        Thread[] t = new Thread[10];
        long start = System.nanoTime();
        for (int i = 0; i < t.length; i++) {
            t[i] = new Thread(() -> list.get("tea"));
            t[i].start();
        }
        for (Thread x : t) {
            x.join();
        }
        return Math.round((System.nanoTime() - start) / 100_000_000.0) * 100;
    }

    public static void main(String[] args) throws InterruptedException {
        Lock one = new ReentrantLock();
        System.out.println("one plain lock  : about " + tenReaders(new PriceList(one, one)) + " ms");
        ReadWriteLock rw = new ReentrantReadWriteLock();
        System.out.println("read-write lock : about " + tenReaders(new PriceList(rw.readLock(), rw.writeLock())) + " ms");
    }
}
```

**Kết quả:**

```text
one plain lock  : about 1000 ms
read-write lock : about 100 ms
```

| Đang có | Người khác xin đọc | Người khác xin ghi |
| :--- | :---: | :---: |
| Không ai | Được | Được |
| Người đang đọc | Được | Chờ |
| Người đang ghi | Chờ | Chờ |

Chỉ có lợi khi **đọc rất nhiều, ghi rất ít, và mỗi lần đọc khá lâu**. Đọc nhanh như lấy một phần tử từ `Map` thì chi phí của khóa đọc ghi còn lớn hơn phần lợi, và `ConcurrentHashMap` ở [bài 8](./08-concurrent-utilities.md) là lựa chọn tốt hơn.

> [!WARNING]
> Đang giữ khóa **đọc** mà xin khóa **ghi** thì tự kẹt mãi mãi: khóa ghi chờ mọi người đọc ra hết, mà người đọc đó là chính bạn. Phải trả khóa đọc trước.

---

## 4. Deadlock

### 4.1. Tạo ra một deadlock

```java
public class Main {
    static final Object BRUSH = new Object();
    static final Object LADDER = new Object();

    static void paint(String who, Object first, Object second) {
        synchronized (first) {
            System.out.println(who + " has the first tool");
            try {
                Thread.sleep(100);                  // đủ để người kia lấy món còn lại
            } catch (InterruptedException e) {
                return;
            }
            synchronized (second) {
                System.out.println(who + " is painting");
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread nam = new Thread(() -> paint("Nam", BRUSH, LADDER), "Nam");
        Thread bac = new Thread(() -> paint("Bac", LADDER, BRUSH), "Bac");       // thứ tự ngược lại
        nam.setDaemon(true);                        // để chương trình thử này còn tắt được
        bac.setDaemon(true);
        nam.start();
        bac.start();
        nam.join(2000);
        System.out.println("2 seconds later: Nam is " + nam.getState() + ", Bac is " + bac.getState());
    }
}
```

**Kết quả:**

```text
Nam has the first tool
Bac has the first tool
2 seconds later: Nam is BLOCKED, Bac is BLOCKED
```

Không ai `is painting`. Không exception, không dòng đỏ nào, CPU rảnh rỗi. Chương trình chỉ **đứng im**.

![Vòng tròn chờ đợi: Nam giữ cọ chờ thang, Bắc giữ thang chờ cọ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/04-cycle.png)

### 4.2. Tìm deadlock trong chương trình đang treo

Đi kèm JDK có lệnh `jstack`, chụp lại mọi luồng của một chương trình đang chạy. Nó còn **tự tìm** deadlock giúp bạn:

```java
public class Main {
    static final Object BRUSH = new Object();
    static final Object LADDER = new Object();

    static void paint(Object first, Object second) {
        synchronized (first) {
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                return;
            }
            synchronized (second) {
                System.out.println("painting");
            }
        }
    }

    public static void main(String[] args) {
        new Thread(() -> paint(BRUSH, LADDER), "Nam").start();
        new Thread(() -> paint(LADDER, BRUSH), "Bac").start();
    }
}
```

```console
$ java Main > /dev/null 2>&1 & sleep 2; jstack $! | sed -n '/Java-level deadlock/,/^Found 1/p'; kill -9 $!
Found one Java-level deadlock:
=============================
"Nam":
  waiting to lock monitor 0x00007fe0f8058df0 (object 0x00000000a5f13530, a java.lang.Object),
  which is held by "Bac"

"Bac":
  waiting to lock monitor 0x00007fe1040015b0 (object 0x00000000a5f13520, a java.lang.Object),
  which is held by "Nam"

Java stack information for the threads listed above:
===================================================
"Nam":
	at Main.paint(Main.java:13)
	- waiting to lock <0x00000000a5f13530> (a java.lang.Object)
	- locked <0x00000000a5f13520> (a java.lang.Object)
	at Main.lambda$main$0(Main.java:19)
	at Main$$Lambda/0x00007fe124000a08.run(Unknown Source)
	at java.lang.Thread.runWith(java.base@21.0.13.1/Thread.java:1596)
	at java.lang.Thread.run(java.base@21.0.13.1/Thread.java:1583)
"Bac":
	at Main.paint(Main.java:13)
	- waiting to lock <0x00000000a5f13520> (a java.lang.Object)
	- locked <0x00000000a5f13530> (a java.lang.Object)
	at Main.lambda$main$1(Main.java:20)
	at Main$$Lambda/0x00007fe124000c28.run(Unknown Source)
	at java.lang.Thread.runWith(java.base@21.0.13.1/Thread.java:1596)
	at java.lang.Thread.run(java.base@21.0.13.1/Thread.java:1583)

Found 1 deadlock.
```

Đọc được ngay: `Nam` chờ khóa do `Bac` giữ, `Bac` chờ khóa do `Nam` giữ, kèm **đúng số dòng**. Trên Windows, gõ `jps` để lấy số hiệu tiến trình, rồi `jstack <số>`. IntelliJ có nút hình máy ảnh tên **Get Thread Dump** làm cùng việc.

> [!TIP]
> Chương trình treo thì **đừng vội tắt đi mở lại**. Tắt là mất hiện trường. Chụp thread dump trước, rồi mới khởi động lại.

### 4.3. Bốn điều kiện

Deadlock cần **đủ cả bốn**, thiếu một là không xảy ra:

| Điều kiện | Ở câu chuyện sơn tường | Phá bằng cách |
| :--- | :--- | :--- |
| **Độc chiếm** | Một cây cọ, một người cầm | Dùng thứ chia sẻ được: đối tượng bất biến |
| **Giữ và chờ** | Cầm cọ mà đòi thêm thang | Lấy tất cả một lúc, hoặc chỉ dùng một khóa |
| **Không giành lại được** | Không ai giật được cọ của Nam | `tryLock` có hạn, không được thì buông hết ra |
| **Chờ thành vòng** | Nam chờ Bắc, Bắc chờ Nam | **Lấy khóa theo cùng một thứ tự** |

---

## 5. Ba cách tránh deadlock

### 5.1. Luôn lấy khóa theo cùng thứ tự

Ví dụ kinh điển: chuyển tiền giữa hai tài khoản. An chuyển cho Bình, **cùng lúc** Bình chuyển cho An:

```java
class Account {
    final int id;
    private int balance;

    Account(int id, int balance) {
        this.id = id;
        this.balance = balance;
    }

    static boolean transfer(Account from, Account to, int amount) {
        if (from == to) {
            return false;
        }
        Account first = from.id < to.id ? from : to;          // số nhỏ khóa trước, LUÔN LUÔN
        Account second = from.id < to.id ? to : from;
        synchronized (first) {
            synchronized (second) {
                if (from.balance < amount) {
                    return false;
                }
                from.balance -= amount;
                to.balance += amount;
                return true;
            }
        }
    }

    synchronized int balance() {
        return balance;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Account an = new Account(1, 1000);
        Account binh = new Account(2, 1000);
        Thread a = new Thread(() -> {
            for (int i = 0; i < 100_000; i++) {
                Account.transfer(an, binh, 3);
            }
        });
        Thread b = new Thread(() -> {
            for (int i = 0; i < 100_000; i++) {
                Account.transfer(binh, an, 3);
            }
        });
        a.start();
        b.start();
        a.join(10_000);
        b.join(10_000);
        System.out.println("finished: " + (!a.isAlive() && !b.isAlive()));
        System.out.println("total money: " + (an.balance() + binh.balance()));
    }
}
```

**Kết quả:**

```text
finished: true
total money: 2000
```

Hai trăm nghìn lần chuyển ngược chiều nhau, không kẹt lần nào, tổng tiền còn nguyên. Bí quyết nằm ở hai dòng chọn `first` và `second`: thứ tự khóa dựa vào **số tài khoản**, không dựa vào ai chuyển cho ai.

Nếu khóa `from` trước rồi `to` thì hai chiều chuyển sẽ khóa ngược nhau, đúng cảnh sáng thứ hai.

### 5.2. Chờ có hạn, không được thì buông

```java
import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

public class Main {
    static final ReentrantLock BRUSH = new ReentrantLock();
    static final ReentrantLock LADDER = new ReentrantLock();

    static void paint(String who, ReentrantLock first, ReentrantLock second) throws InterruptedException {
        while (true) {
            if (first.tryLock(50, TimeUnit.MILLISECONDS)) {
                try {
                    Thread.sleep(20);
                    if (second.tryLock(50, TimeUnit.MILLISECONDS)) {
                        try {
                            System.out.println(who + " painted the wall");
                            return;
                        } finally {
                            second.unlock();
                        }
                    }
                } finally {
                    first.unlock();                                 // không có món thứ hai thì trả cả món đầu
                }
            }
            Thread.sleep(ThreadLocalRandom.current().nextInt(10, 60));   // nghỉ một lúc NGẪU NHIÊN rồi thử lại
        }
    }

    static Thread start(String who, ReentrantLock first, ReentrantLock second) {
        Thread t = new Thread(() -> {
            try {
                paint(who, first, second);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        t.start();
        return t;
    }

    public static void main(String[] args) throws InterruptedException {
        Thread nam = start("Nam", BRUSH, LADDER);
        Thread bac = start("Bac", LADDER, BRUSH);
        nam.join();
        bac.join();
        System.out.println("both are done");
    }
}
```

**Kết quả:**

```text
Bac painted the wall
Nam painted the wall
both are done
```

Lấy ngược thứ tự mà vẫn xong, vì không ai **ôm khư khư**. Ai xong trước thì mỗi lần chạy một khác. Khoảng nghỉ phải **ngẫu nhiên**: nếu cả hai nghỉ bằng nhau rồi cùng thử lại thì lại đụng nhau.

### 5.3. Đừng giữ hai khóa cùng lúc

Cách tốt nhất, khi làm được:

- Gom dữ liệu liên quan vào **một** khóa.
- Làm xong việc với khóa thứ nhất, **trả nó**, rồi mới lấy khóa thứ hai.
- **Đừng gọi vào code lạ** khi đang giữ khóa. Bạn không biết nó sẽ xin khóa gì.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Livelock và starvation

| | Trạng thái | Chuyện gì xảy ra |
| :--- | :--- | :--- |
| **Deadlock** | Đứng im | Chờ nhau thành vòng |
| **Livelock** | Vẫn chạy, CPU bận | Cứ nhường nhau rồi lại đụng nhau, việc không tiến |
| **Starvation** | Một luồng đứng, những luồng khác chạy tốt | Mãi không tới lượt, vì luôn có người chen trước |

Livelock sửa bằng khoảng nghỉ ngẫu nhiên. Starvation sửa bằng khóa công bằng `new ReentrantLock(true)`, hoặc giữ khóa ngắn lại.

### 6.2. Deadlock không chỉ có ở khóa

- **Đội luồng**: việc A chạy trong đội có 1 luồng, A giao việc B cho chính đội đó rồi đứng chờ B. Không còn ai làm B. Xem [bài 6](./06-executor-service.md).
- **Database**: hai transaction khóa hai dòng theo thứ tự ngược nhau. Database tự phát hiện và hủy một bên. Xem [mục Deadlock](../../system-design/01-race-condition.md#111-deadlock).

### 6.3. Khóa công bằng có nên bật không?

Thường là không. Khóa công bằng bắt đúng người đứng đầu hàng thức dậy, kể cả khi có người khác đang tỉnh và sẵn sàng vào ngay. Nó chậm hơn khá nhiều. Chỉ bật khi thật sự thấy có luồng bị bỏ đói.

### 6.4. StampedLock

Có từ Java 8, cho phép **đọc lạc quan**: đọc không khóa, đọc xong kiểm tra xem có ai vừa ghi không, có thì đọc lại. Rất nhanh khi đọc nhiều, nhưng **không** cho vào lại, và rất dễ viết sai. Biết tên là đủ.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Vào lại mấy lần thì ra mấy lần

```java
import java.util.concurrent.locks.ReentrantLock;

public class Main {
    public static void main(String[] args) {
        ReentrantLock lock = new ReentrantLock();
        lock.lock();
        lock.lock();
        System.out.println(lock.getHoldCount());
        lock.unlock();
        System.out.println(lock.isLocked());
        lock.unlock();
        System.out.println(lock.isLocked());
        try {
            lock.unlock();
        } catch (IllegalMonitorStateException e) {
            System.out.println("not my lock");
        }
    }
}
```

**Kết quả:**

```text
2
true
false
not my lock
```

Khóa hai lần thì phải mở hai lần. Mở thêm lần nữa là trả thứ mình không giữ.

### 7.2. Có deadlock không?

```java
public class Main {
    static final Object A = new Object();
    static final Object B = new Object();

    static void use(Object first, Object second, String who) {
        synchronized (first) {
            System.out.print(who + "1 ");
        }                                           // đã trả first
        synchronized (second) {
            System.out.print(who + "2 ");
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread x = new Thread(() -> use(A, B, "x"));
        Thread y = new Thread(() -> use(B, A, "y"));
        x.start();
        x.join();
        y.start();
        y.join();
        System.out.println("done");
    }
}
```

**Kết quả:**

```text
x1 x2 y1 y2 done
```

Không bao giờ có deadlock, kể cả khi bỏ các `join` cho chạy cùng lúc. Hai khối `synchronized` nằm **nối tiếp**, không **lồng nhau**, nên không lúc nào một luồng giữ hai khóa.

### 7.3. Chờ chính mình

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        ReentrantReadWriteLock rw = new ReentrantReadWriteLock();
        rw.readLock().lock();
        System.out.println("upgrade: " + rw.writeLock().tryLock(300, TimeUnit.MILLISECONDS));
        rw.readLock().unlock();

        rw.writeLock().lock();
        System.out.println("downgrade: " + rw.readLock().tryLock(300, TimeUnit.MILLISECONDS));
    }
}
```

**Kết quả:**

```text
upgrade: false
downgrade: true
```

Từ đọc **lên** ghi thì không được, nếu dùng `lock()` thường thì kẹt mãi. Từ ghi **xuống** đọc thì được, vì người đang ghi vốn đã độc chiếm rồi.

---

## 8. Ví dụ tổng hợp: ngân hàng nhỏ

Năm tài khoản, tám luồng chuyển tiền ngẫu nhiên giữa chúng, trong lúc đó một kiểm toán viên liên tục cộng tổng số tiền. Yêu cầu: không kẹt, không mất đồng nào, và kiểm toán viên **không bao giờ** thấy tổng sai, kể cả khi đang có người chuyển dở.

```java
import java.util.List;
import java.util.Random;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;
import java.util.stream.IntStream;

class Account {
    final int id;
    final Lock lock = new ReentrantLock();
    int balance;                                                    // guarded by lock

    Account(int id, int balance) {
        this.id = id;
        this.balance = balance;
    }
}

class Bank {
    private final List<Account> accounts;                           // luôn xếp theo id tăng dần

    Bank(int n, int each) {
        this.accounts = IntStream.range(0, n).mapToObj(i -> new Account(i, each)).toList();
    }

    boolean transfer(int from, int to, int amount) {
        if (from == to) {
            return false;
        }
        Account a = accounts.get(Math.min(from, to));               // luật chung: id nhỏ khóa trước
        Account b = accounts.get(Math.max(from, to));
        a.lock.lock();
        try {
            b.lock.lock();
            try {
                Account source = accounts.get(from);
                if (source.balance < amount) {
                    return false;
                }
                source.balance -= amount;
                accounts.get(to).balance += amount;
                return true;
            } finally {
                b.lock.unlock();
            }
        } finally {
            a.lock.unlock();
        }
    }

    int total() {
        accounts.forEach(x -> x.lock.lock());                       // khóa HẾT, cũng theo id tăng dần
        try {
            return accounts.stream().mapToInt(x -> x.balance).sum();
        } finally {
            accounts.forEach(x -> x.lock.unlock());
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Bank bank = new Bank(5, 1000);
        AtomicInteger moved = new AtomicInteger();
        AtomicInteger refused = new AtomicInteger();
        Thread[] clerks = new Thread[8];
        for (int i = 0; i < clerks.length; i++) {
            Random random = new Random(i);
            clerks[i] = new Thread(() -> {
                for (int k = 0; k < 20_000; k++) {
                    boolean ok = bank.transfer(random.nextInt(5), random.nextInt(5), random.nextInt(1, 400));
                    (ok ? moved : refused).incrementAndGet();
                }
            }, "clerk-" + i);
            clerks[i].start();
        }

        int audits = 0;
        int wrong = 0;
        while (clerks[0].isAlive() || audits < 100) {
            audits++;
            wrong += bank.total() == 5000 ? 0 : 1;
        }
        for (Thread c : clerks) {
            c.join(10_000);
        }
        System.out.println("requests handled: " + (moved.get() + refused.get()));
        System.out.println("wrong audits    : " + wrong);
        System.out.println("money in bank   : " + bank.total());
    }
}
```

**Kết quả:**

```text
requests handled: 160000
wrong audits    : 0
money in bank   : 5000
```

- **Không kẹt** vì ai cũng theo cùng một luật: id nhỏ trước. Kiểm toán viên khóa cả năm tài khoản, và cũng theo đúng thứ tự đó.
- **Kiểm toán đúng** vì khi đã giữ cả năm khóa thì không ai đang chuyển dở.
- Cái giá: mỗi lần kiểm toán, cả ngân hàng dừng lại. Với database, đây chính là lúc người ta dùng [transaction](../../database/sql/08-transactions.md) và để nó lo chuyện này.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `unlock()` không nằm trong `finally` | Có exception là khóa vĩnh viễn |
| 2 | Đặt `lock()` bên trong `try` | Lấy khóa hỏng mà `finally` vẫn trả, gây lỗi khác. Đặt ngay **trước** `try` |
| 3 | Lấy hai khóa theo thứ tự tùy tình huống | Deadlock. Chọn một thứ tự cố định |
| 4 | Gọi `tryLock` rồi không xem kết quả | Vào vùng tới hạn mà không có khóa |
| 5 | Giữ khóa mà gọi lambda, listener của người khác | Không biết nó xin khóa gì |
| 6 | Khởi động lại ngay khi treo | Mất hiện trường. Chụp `jstack` trước |
| 7 | Giữ khóa đọc rồi xin khóa ghi | Tự kẹt |
| 8 | Dùng `ReadWriteLock` cho việc đọc cực nhanh | Chậm hơn. Dùng `ConcurrentHashMap` |
| 9 | Dùng `ReentrantLock` khi `synchronized` là đủ | Thêm chỗ để sai mà không được gì |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **`ReentrantLock`**: `lock.lock(); try { ... } finally { lock.unlock(); }`. Không có ngoại lệ.
> - Hơn `synchronized` ở chỗ: chờ có hạn (`tryLock`), ngắt được khi đang chờ, công bằng, nhiều hàng chờ. Không cần những thứ đó thì cứ dùng `synchronized`.
> - **`ReadWriteLock`**: nhiều người đọc cùng lúc, ghi thì một mình.
> - **Deadlock**: các luồng giữ khóa và chờ nhau thành vòng. Chương trình đứng im, không báo lỗi.
> - Bốn điều kiện: độc chiếm, giữ và chờ, không giành lại được, chờ thành vòng.
> - Tránh bằng cách: **lấy khóa theo một thứ tự cố định**, chờ có hạn rồi buông, hoặc chỉ dùng một khóa.
> - Tìm bằng **`jstack`**.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Có thể kẹt không?

Mỗi tình huống có thể deadlock không? Nếu có, sửa thế nào?

1. Luồng 1 khóa A rồi B. Luồng 2 khóa A rồi B.
2. Luồng 1 khóa A rồi B. Luồng 2 khóa B rồi C. Luồng 3 khóa C rồi A.
3. Một phương thức `synchronized` gọi một phương thức `synchronized` khác của cùng đối tượng.
4. Luồng 1 giữ khóa A rồi gọi `t2.join()`. Luồng `t2` cần khóa A để làm xong việc.

<details>
<summary><b>Gợi ý</b></summary>

Vẽ mũi tên "đang chờ". Có thành vòng tròn không?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **Không.** Cùng thứ tự, ai lấy được A trước thì người kia chờ ngay ở A.
2. **Có**, vòng ba người. Sửa: ai cũng theo thứ tự A, B, C, nên luồng 3 phải khóa A rồi mới tới C.
3. **Không.** Khóa cho phép vào lại.
4. **Có.** Luồng 1 chờ `t2` xong, `t2` chờ luồng 1 trả A. Sửa: trả A trước khi `join`. Bài học: đừng chờ luồng khác khi đang giữ khóa.

</details>

### 11.2. Vừa: Năm triết gia ăn tối

Năm người ngồi quanh bàn tròn, giữa hai người có một chiếc nĩa, tổng cộng năm chiếc. Muốn ăn phải cầm cả nĩa trái lẫn nĩa phải. Viết chương trình cho mỗi người ăn 100 lần mà không kẹt.

**Kết quả cần in ra:**

```text
meals eaten: 500
```

<details>
<summary><b>Gợi ý</b></summary>

Nếu ai cũng cầm nĩa trái trước thì cả năm cùng cầm trái và cùng chờ phải. Đánh số nĩa từ 0 tới 4 và áp dụng luật "số nhỏ trước". Khi đó người cuối cùng sẽ cầm ngược với bốn người kia.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        int n = 5;
        Object[] forks = new Object[n];
        for (int i = 0; i < n; i++) {
            forks[i] = new Object();
        }
        AtomicInteger meals = new AtomicInteger();
        Thread[] people = new Thread[n];
        for (int i = 0; i < n; i++) {
            int left = i;
            int right = (i + 1) % n;
            Object first = forks[Math.min(left, right)];
            Object second = forks[Math.max(left, right)];
            people[i] = new Thread(() -> {
                for (int k = 0; k < 100; k++) {
                    synchronized (first) {
                        Thread.yield();
                        synchronized (second) {
                            meals.incrementAndGet();
                        }
                    }
                }
            });
            people[i].start();
        }
        for (Thread p : people) {
            p.join(10_000);
        }
        System.out.println("meals eaten: " + meals.get());
    }
}
```

Chỉ một người cầm khác chiều là vòng tròn bị cắt đứt. Đây là bài toán kinh điển của khoa học máy tính, từ năm 1965, và vẫn được hỏi khi phỏng vấn.

</details>

### 11.3. Khó: Bộ nhớ đệm có khóa đọc ghi

Viết `Cache<K, V>` với `get(key, loader)`: có sẵn thì trả ngay bằng khóa đọc, chưa có thì nạp bằng khóa ghi. Nhiều luồng cùng hỏi một khóa chưa có thì `loader` chỉ được chạy **một lần**.

**Kết quả cần in ra:**

```text
loaded 2 times for 20 requests, sum 90
```

<details>
<summary><b>Gợi ý</b></summary>

Không nâng từ khóa đọc lên khóa ghi được. Trả khóa đọc, lấy khóa ghi, rồi **kiểm tra lại lần nữa**, vì trong khe hở đó có thể người khác vừa nạp xong. Giống double-checked locking ở [bài 3](./03-volatile-and-atomic.md#52-double-checked-locking).

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;
import java.util.function.Function;

class Cache<K, V> {
    private final ReadWriteLock rw = new ReentrantReadWriteLock();
    private final Map<K, V> map = new HashMap<>();

    V get(K key, Function<K, V> loader) {
        rw.readLock().lock();
        try {
            V v = map.get(key);
            if (v != null) {
                return v;
            }
        } finally {
            rw.readLock().unlock();
        }

        rw.writeLock().lock();
        try {
            V v = map.get(key);                     // kiểm tra lại
            if (v == null) {
                v = loader.apply(key);
                map.put(key, v);
            }
            return v;
        } finally {
            rw.writeLock().unlock();
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Cache<String, Integer> cache = new Cache<>();
        AtomicInteger loads = new AtomicInteger();
        AtomicInteger sum = new AtomicInteger();
        Thread[] t = new Thread[20];
        for (int i = 0; i < t.length; i++) {
            String key = i % 2 == 0 ? "tea" : "coffee";
            t[i] = new Thread(() -> sum.addAndGet(cache.get(key, k -> {
                loads.incrementAndGet();
                return k.length();
            })));
            t[i].start();
        }
        for (Thread x : t) {
            x.join();
        }
        System.out.println("loaded " + loads.get() + " times for 20 requests, sum " + sum.get());
    }
}
```

Bản này có một điểm yếu: `loader` chạy khi đang giữ khóa ghi, nên nạp `tea` chậm thì `coffee` cũng phải chờ. `ConcurrentHashMap.computeIfAbsent` ở bài 8 làm tốt hơn, và chỉ mất một dòng.

</details>

---

## 12. Câu hỏi ôn tập

### ReentrantLock

<details>
<summary><b>Câu 1:</b> Viết khuôn dùng <code>ReentrantLock</code> đúng.</summary>

`lock.lock(); try { ... } finally { lock.unlock(); }`, với `lock()` đặt ngay trước `try`.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao <code>unlock()</code> phải nằm trong <code>finally</code>?</summary>

Để khóa luôn được trả, kể cả khi có exception. Không thì không ai lấy được khóa nữa.

</details>

<details>
<summary><b>Câu 3:</b> <code>ReentrantLock</code> làm được gì mà <code>synchronized</code> không làm được?</summary>

Chờ có hạn, dừng chờ khi bị ngắt, chọn chế độ công bằng, lấy và trả ở hai nơi khác nhau, có nhiều `Condition`.

</details>

<details>
<summary><b>Câu 4:</b> Khi nào nên dùng <code>synchronized</code> thay vì <code>ReentrantLock</code>?</summary>

Khi không cần tính năng đặc biệt nào. Nó ngắn hơn và không quên trả khóa được.

</details>

<details>
<summary><b>Câu 5:</b> <code>tryLock()</code> và <code>tryLock(1, SECONDS)</code> khác nhau thế nào?</summary>

Cái đầu trả lời ngay. Cái sau chờ tối đa một giây. Cả hai trả về `true` hoặc `false`, và phải kiểm tra kết quả đó. Bỏ qua rồi cứ `unlock()` là gặp lỗi ở câu sau.

</details>

<details>
<summary><b>Câu 6:</b> Gọi <code>unlock()</code> khi không giữ khóa thì sao?</summary>

Ném `IllegalMonitorStateException`. Hay xảy ra khi `tryLock()` trả về `false` mà `finally` vẫn gọi `unlock()`.

</details>

<details>
<summary><b>Câu 7:</b> Khóa hai lần thì phải mở mấy lần?</summary>

Hai lần. Bên trong có một bộ đếm: mỗi `lock()` cộng một, mỗi `unlock()` trừ một, về 0 thì mới thật sự nhả ra.

</details>

<details>
<summary><b>Câu 8:</b> Khóa công bằng là gì? Có nên bật không?</summary>

Ai chờ lâu nhất được vào trước. Thường không nên bật vì chậm hơn.

</details>

### ReadWriteLock

<details>
<summary><b>Câu 9:</b> <code>ReadWriteLock</code> hoạt động thế nào?</summary>

Nhiều luồng cùng giữ khóa đọc được. Khóa ghi thì chỉ một luồng, và không ai đọc trong lúc đó.

</details>

<details>
<summary><b>Câu 10:</b> Khi nào <code>ReadWriteLock</code> có lợi?</summary>

Khi đọc nhiều, ghi ít, và mỗi lần đọc tương đối lâu. Ví dụ bảng cấu hình, danh mục sản phẩm. Đọc chỉ mất vài nano giây thì công quản lý khóa còn lớn hơn, dùng `ConcurrentHashMap` tốt hơn.

</details>

<details>
<summary><b>Câu 11:</b> Đang giữ khóa đọc mà xin khóa ghi thì sao?</summary>

Tự kẹt mãi mãi. Phải trả khóa đọc trước. Khóa ghi chờ mọi người đọc ra hết, mà chính bạn là một người đọc chưa ra. Cách đúng: trả khóa đọc, lấy khóa ghi, rồi **kiểm tra lại** điều kiện.

</details>

<details>
<summary><b>Câu 12:</b> Đang giữ khóa ghi mà xin khóa đọc thì sao?</summary>

Được. Gọi là hạ cấp khóa. Hữu ích khi vừa ghi xong và muốn đọc lại đúng thứ mình vừa ghi trước khi ai khác sửa.

</details>

### Deadlock

<details>
<summary><b>Câu 13:</b> Deadlock là gì?</summary>

Hai hay nhiều luồng giữ khóa và chờ khóa của nhau thành vòng tròn, không luồng nào đi tiếp được.

</details>

<details>
<summary><b>Câu 14:</b> Kể bốn điều kiện của deadlock.</summary>

Độc chiếm, giữ và chờ, không giành lại được, và chờ thành vòng.

</details>

<details>
<summary><b>Câu 15:</b> Cần phá mấy điều kiện để hết deadlock?</summary>

Chỉ cần một. Bốn điều kiện phải có đủ cùng lúc, thiếu một là không thành vòng. Trong thực tế, dễ phá nhất là điều kiện "chờ thành vòng".

</details>

<details>
<summary><b>Câu 16:</b> Cách phổ biến nhất để tránh deadlock là gì?</summary>

Mọi luồng lấy các khóa theo cùng một thứ tự cố định. Ai cũng lấy khóa A trước rồi mới tới B thì không thể có người cầm B mà chờ A.

</details>

<details>
<summary><b>Câu 17:</b> Chuyển tiền giữa hai tài khoản thì khóa theo thứ tự nào?</summary>

Theo mã tài khoản, ví dụ mã nhỏ trước, không phụ thuộc ai chuyển cho ai.

</details>

<details>
<summary><b>Câu 18:</b> Deadlock có ném exception không?</summary>

Không. Chương trình chỉ đứng im, nên rất khó nhận ra. Người dùng chỉ thấy trang quay mãi. CPU thì gần như bằng 0, vì mọi luồng liên quan đều đang chờ.

</details>

<details>
<summary><b>Câu 19:</b> Làm sao tìm deadlock trong chương trình đang treo?</summary>

Chụp thread dump bằng `jstack`. Nó tự chỉ ra các luồng và khóa trong vòng chờ.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao không nên khởi động lại ngay khi chương trình treo?</summary>

Mất hiện trường. Phải chụp thread dump trước. Lệnh là `jstack <pid> > dump.txt`, mất vài giây. Khởi động lại trước thì lỗi sẽ quay lại mà bạn vẫn không biết vì sao.

</details>

<details>
<summary><b>Câu 21:</b> Dùng <code>tryLock</code> tránh deadlock thế nào?</summary>

Không lấy được khóa thứ hai trong thời hạn thì trả khóa thứ nhất, nghỉ một lúc rồi thử lại.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao khoảng nghỉ trước khi thử lại phải ngẫu nhiên?</summary>

Để hai luồng không cùng thử lại một lúc rồi đụng nhau mãi. Giống hai người gặp nhau ở hành lang hẹp, cùng né sang trái rồi cùng né sang phải.

</details>

<details>
<summary><b>Câu 23:</b> Một luồng gọi hai phương thức <code>synchronized</code> lồng nhau của cùng đối tượng có bị deadlock không?</summary>

Không, vì khóa cho phép vào lại. Đây là tính chất reentrant: luồng đã cầm chìa thì mở được mọi cửa dùng chìa đó.

</details>

<details>
<summary><b>Câu 24:</b> Hai khối <code>synchronized</code> nối tiếp, không lồng nhau, có gây deadlock không?</summary>

Không, vì không lúc nào giữ hai khóa cùng một lúc. Trả khóa thứ nhất xong rồi mới xin khóa thứ hai thì điều kiện "giữ và chờ" không còn.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao không nên gọi code lạ khi đang giữ khóa?</summary>

Không biết nó xin khóa gì hay chạy bao lâu, nên có thể gây deadlock hoặc làm mọi người chờ.

</details>

### Họ hàng

<details>
<summary><b>Câu 26:</b> Livelock khác deadlock thế nào?</summary>

Livelock vẫn chạy và tốn CPU, nhưng cứ nhường và đụng nhau nên việc không tiến. Deadlock thì đứng im.

</details>

<details>
<summary><b>Câu 27:</b> Starvation là gì?</summary>

Một luồng mãi không được tới lượt vì luôn có luồng khác chen trước.

</details>

<details>
<summary><b>Câu 28:</b> Hai transaction trong database có deadlock được không?</summary>

Có, khi khóa các dòng theo thứ tự ngược nhau. Database tự phát hiện và hủy một transaction.

</details>

<details>
<summary><b>Câu 29:</b> Đang giữ khóa mà gọi <code>join()</code> thì có nguy cơ gì?</summary>

Nếu luồng kia cần đúng khóa đó để làm xong thì cả hai kẹt. `future.get()` hay `latch.await()` trong lúc giữ khóa cũng nguy hiểm y như vậy.

</details>

<details>
<summary><b>Câu 30:</b> Trạng thái của các luồng đang bị deadlock bởi <code>synchronized</code> là gì?</summary>

`BLOCKED`. Nếu dùng `ReentrantLock` thì là `WAITING`. `jstack` nhận ra được cả hai kiểu và in dòng `Found one Java-level deadlock`.

</details>

---

| [« Bài 3: volatile và Atomic](./03-volatile-and-atomic.md) | [Về đầu trang](#bài-4-khóa-linh-hoạt-và-khóa-chết-lock-và-deadlock) | [Bài 5: Producer và consumer »](./05-producer-consumer.md) |
| :--- | :---: | ---: |
