# Bài 5: Người làm ra, người tiêu thụ (Producer và Consumer)

> **Java Core · Đa luồng · Bài 5/10**
>
> Hai bài trước dạy các luồng **đừng giẫm chân nhau**. Bài này dạy chúng **phối hợp**: luồng này làm xong thì báo cho luồng kia, hết việc thì ngồi chờ chứ không chạy lòng vòng hỏi mãi. Mẫu **producer và consumer** nằm bên dưới gần như mọi hệ thống bạn sẽ gặp: đội luồng của Java, hàng đợi email, Kafka, RabbitMQ. Hiểu nó một lần, dùng cả đời.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu vì sao "hỏi liên tục" là cách chờ tệ nhất
- [x] Dùng `wait` và `notifyAll` đúng ba quy tắc
- [x] Phân biệt `wait` với `sleep`, câu phỏng vấn quen thuộc
- [x] Dùng `Condition` để có nhiều phòng chờ
- [x] Dùng `BlockingQueue`, cách làm nên chọn trong thực tế
- [x] Dừng consumer cho gọn, không bỏ sót việc

**Bản đồ bài học:**

```mermaid
mindmap
  root((Producer và consumer))
    Chờ cho đúng
      Đừng hỏi liên tục
      Ngủ và được gọi dậy
    wait và notify
      Trong synchronized
      Luôn dùng while
      Ưu tiên notifyAll
    Condition
      Nhiều phòng chờ
    BlockingQueue
      put chờ khi đầy
      take chờ khi rỗng
      Có giới hạn
    Dừng lại
      Viên thuốc độc
      interrupt
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **kệ bánh mì ba chỗ**: thợ nướng đặt lên, người bán lấy xuống. Đầy thì thợ nghỉ tay, trống thì người bán chờ.
> 2. Khi dạy, dùng ba cái ghế làm kệ, vài quyển sách làm bánh. Cho một em đặt nhanh, một em lấy chậm, rồi đổi lại. Hỏi: "lúc này ai phải chờ?".
> 3. Học `wait` và `notify` để **hiểu** và để phỏng vấn. Viết code thật thì dùng `BlockingQueue`.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2: synchronized](./02-synchronized.md) và [Queue](../collections/06-queue-and-deque.md). Mục 3 cần [Bài 4](./04-locks-and-deadlock.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21 trên máy 2 lõi.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chờ thế nào cho đúng?](#1-chờ-thế-nào-cho-đúng)
2. [wait và notifyAll](#2-wait-và-notifyall)
3. [Condition: nhiều phòng chờ](#3-condition-nhiều-phòng-chờ)
4. [BlockingQueue: cách nên dùng](#4-blockingqueue-cách-nên-dùng)
5. [Dừng cho gọn](#5-dừng-cho-gọn)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: quán trà sữa giờ cao điểm](#8-ví-dụ-tổng-hợp-quán-trà-sữa-giờ-cao-điểm)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm bánh mì của cô Sáu có **anh Lửa** đứng lò và **chị Bán** đứng quầy. Giữa hai người là một cái **kệ chỉ để được ba ổ**.

Tuần đầu, chị Bán cứ mười giây lại chạy vào hỏi: *"Có bánh chưa?" "Chưa." "Có chưa?" "Chưa."* Cả buổi chị chạy mấy trăm lượt, khách chờ, anh Lửa thì bực.

Tuần sau, chị đổi cách: kệ trống thì chị **ngồi nghỉ**. Anh Lửa đặt ổ bánh lên kệ thì **lắc chuông**. Nghe chuông, chị đứng dậy lấy. Ngược lại, kệ đầy ba ổ thì anh Lửa ngồi nghỉ, chị lấy bớt đi thì lắc chuông cho anh.

Có hôm tiệm thuê thêm một người bán nữa. Chuông reo, **cả hai** cùng đứng dậy, mà trên kệ chỉ có một ổ. Người tới sau thấy kệ trống trơn. Chị rút kinh nghiệm: **nghe chuông rồi vẫn phải nhìn lại kệ**, chưa có thì ngồi xuống chờ tiếp.

- Chạy vào hỏi liên tục là **busy waiting**.
- Ngồi nghỉ chờ chuông là **`wait()`**.
- Lắc chuông là **`notifyAll()`**.
- Nghe chuông vẫn nhìn lại kệ là lý do phải viết **`while`** chứ không phải `if`.
- Cái kệ ba chỗ có sẵn chuông là **`BlockingQueue`**.

![Thợ nướng đặt bánh lên kệ ba chỗ, người bán lấy xuống, có chuông báo hai chiều](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/05-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Producer** | Luồng làm ra việc hoặc dữ liệu | Anh Lửa |
| **Consumer** | Luồng lấy ra để xử lý | Chị Bán |
| **Busy waiting** | Chờ bằng cách hỏi liên tục | "Có chưa? Có chưa?" |
| **`wait()`** | Trả chìa khóa rồi ngồi chờ | Ra ghế ngồi nghỉ |
| **`notifyAll()`** | Gọi mọi người đang chờ dậy | Lắc chuông |
| **`BlockingQueue`** | Hàng đợi biết tự chờ | Kệ có gắn sẵn chuông |
| **Poison pill (thuốc độc)** | Phần tử đặc biệt báo "hết việc rồi" | Tấm biển "Hết bánh, đóng cửa" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 4.1, 4.2, 5.1 | Dùng được `BlockingQueue` |
| **Lần hai** | 2, 4.3, 5.2, 8 | Hiểu cơ chế bên dưới, dừng cho gọn |
| **Khi ôn phỏng vấn** | 3, 6, 7 | Trả lời câu hỏi về `wait`, `notify`, `Condition` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chờ thế nào cho đúng?

```java
import java.util.ArrayDeque;
import java.util.Queue;
import java.util.concurrent.atomic.AtomicLong;

public class Main {
    static final Queue<String> SHELF = new ArrayDeque<>();
    static final AtomicLong questions = new AtomicLong();

    static String askForever() {
        while (true) {
            questions.incrementAndGet();
            synchronized (SHELF) {
                if (!SHELF.isEmpty()) {
                    return SHELF.poll();
                }
            }                                       // chưa có, hỏi lại ngay lập tức
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread seller = new Thread(() -> System.out.println("got " + askForever()));
        seller.start();
        Thread.sleep(300);                          // 300 ms sau mới có bánh
        synchronized (SHELF) {
            SHELF.add("bread");
        }
        seller.join();
        System.out.println("asked more than 100000 times: " + (questions.get() > 100_000));
    }
}
```

**Kết quả:**

```text
got bread
asked more than 100000 times: true
```

Chỉ để chờ 0,3 giây mà hỏi **hơn một trăm nghìn lần**, chiếm trọn một lõi CPU. Đó là **busy waiting**.

Thêm `Thread.sleep(100)` vào giữa hai lần hỏi thì đỡ tốn, nhưng lại sinh ra trễ: bánh ra lò ngay sau khi vừa hỏi thì phải đợi gần 100 ms mới biết. Ngủ ngắn thì tốn CPU, ngủ dài thì chậm.

Điều ta muốn là: **ngủ hẳn, và được đánh thức đúng lúc**.

---

## 2. wait và notifyAll

### 2.1. Cái kệ biết chờ

```java
import java.util.ArrayDeque;
import java.util.Queue;
import java.util.concurrent.Callable;

class Shelf {
    private final Queue<String> items = new ArrayDeque<>();
    private final int capacity;

    Shelf(int capacity) {
        this.capacity = capacity;
    }

    synchronized void put(String item) throws InterruptedException {
        while (items.size() == capacity) {
            System.out.println("    shelf is full, baker waits");
            wait();                                 // trả khóa, ngồi chờ
        }
        items.add(item);
        System.out.println("+ " + item + " " + items);
        notifyAll();                                // lắc chuông: có bánh rồi
    }

    synchronized String take() throws InterruptedException {
        while (items.isEmpty()) {
            System.out.println("    shelf is empty, seller waits");
            wait();
        }
        String item = items.poll();
        System.out.println("- " + item + " " + items);
        notifyAll();                                // lắc chuông: có chỗ trống rồi
        return item;
    }
}

public class Main {
    static Thread start(String name, int pause, int times, Callable<?> step) {
        Thread t = new Thread(() -> {
            try {
                for (int i = 0; i < times; i++) {
                    step.call();
                    Thread.sleep(pause);
                }
            } catch (Exception e) {
                Thread.currentThread().interrupt();
            }
        }, name);
        t.start();
        return t;
    }

    public static void main(String[] args) throws InterruptedException {
        Shelf shelf = new Shelf(2);
        int[] n = {0};
        Thread seller = start("seller", 150, 5, shelf::take);          // bán chậm
        Thread.sleep(50);
        Thread baker = start("baker", 20, 5, () -> {                   // nướng nhanh
            shelf.put("bread" + ++n[0]);
            return null;
        });
        seller.join();
        baker.join();
        System.out.println("closed");
    }
}
```

**Kết quả:**

```text
    shelf is empty, seller waits
+ bread1 [bread1]
- bread1 []
+ bread2 [bread2]
+ bread3 [bread2, bread3]
    shelf is full, baker waits
- bread2 [bread3]
+ bread4 [bread3, bread4]
    shelf is full, baker waits
- bread3 [bread4]
+ bread5 [bread4, bread5]
- bread4 [bread5]
- bread5 []
closed
```

Đọc từ trên xuống: người bán tới trước, kệ trống nên chờ. Bánh đầu tiên ra là lấy ngay. Rồi thợ nướng nhanh hơn, kệ đầy, tới lượt thợ chờ. Không ai hỏi liên tục, không ai tốn CPU.

`wait()` làm **ba việc liền một lúc**: trả khóa, ngủ, và khi được gọi dậy thì **lấy lại khóa** rồi mới chạy tiếp. Nếu nó không trả khóa thì thợ nướng không bao giờ vào đặt bánh được.

![Luồng gọi wait thì ra phòng chờ, notifyAll đưa mọi người về lại hàng xin khóa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/05-wait-notify.png)

### 2.2. Ba quy tắc

1. **Phải đang giữ khóa** của đúng đối tượng đó mới được gọi `wait`, `notify`, `notifyAll`.
2. **Luôn đặt `wait()` trong vòng `while`**, không bao giờ dùng `if`.
3. **Dùng `notifyAll()`**, trừ khi bạn chứng minh được `notify()` là đủ.

Vi phạm quy tắc 1 thì biết ngay:

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Object bell = new Object();
        try {
            bell.notifyAll();
        } catch (IllegalMonitorStateException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
current thread is not owner
```

Quy tắc 2 và 3 thì không có exception nào nhắc bạn cả: vi phạm vẫn chạy đúng hầu hết thời gian, rồi một ngày hàng đợi rỗng mà vẫn lấy, hoặc cả đội đứng im. Vì vậy hai quy tắc đó phải nhớ bằng thói quen, và [mục 2.3](#23-vì-sao-phải-là-while) cho bạn thấy tận mắt chuyện gì xảy ra khi bỏ quy tắc 2.

### 2.3. Vì sao phải là while?

Cho hai người bán cùng chờ, chỉ có một ổ bánh, và chuông gọi cả hai dậy:

```java
import java.util.ArrayDeque;
import java.util.Arrays;
import java.util.Queue;

class CarelessShelf {
    private final Queue<String> items = new ArrayDeque<>();

    synchronized void put(String item) {
        items.add(item);
        notifyAll();
    }

    synchronized String take() throws InterruptedException {
        if (items.isEmpty()) {                      // SAI: dậy rồi không nhìn lại
            wait();
        }
        return items.poll();
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        CarelessShelf shelf = new CarelessShelf();
        String[] got = new String[2];
        Thread[] sellers = new Thread[2];
        for (int i = 0; i < 2; i++) {
            int me = i;
            sellers[i] = new Thread(() -> {
                try {
                    got[me] = "got " + shelf.take();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
            sellers[i].start();
        }
        Thread.sleep(100);                          // cả hai đang ngồi chờ
        shelf.put("the only bread");
        sellers[0].join();
        sellers[1].join();
        Arrays.sort(got);
        System.out.println(got[0]);
        System.out.println(got[1]);
    }
}
```

**Kết quả:**

```text
got null
got the only bread
```

Người dậy sau lấy được **không khí**. Đổi `if` thành `while` thì người thứ hai thấy kệ trống và ngồi xuống chờ tiếp.

Còn lý do thứ hai: Java cho phép một luồng thỉnh thoảng tự thức dậy **dù không ai gọi** (spurious wakeup). `while` lo luôn cả chuyện đó.

### 2.4. wait và sleep

| | `wait()` | `Thread.sleep()` |
| :--- | :--- | :--- |
| Thuộc lớp | `Object` | `Thread` |
| Có trả khóa không | **Có** | **Không** |
| Phải ở trong `synchronized` | Có | Không |
| Dậy khi nào | Được gọi, hết hạn, hoặc bị ngắt | Hết giờ, hoặc bị ngắt |
| Dùng để | Chờ một **điều kiện** | Chờ một **khoảng thời gian** |

---

## 3. Condition: nhiều phòng chờ

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Với `wait`, thợ nướng và người bán ngồi **chung một phòng**. Lắc chuông "có bánh" thì cả thợ nướng cũng giật mình dậy, nhìn quanh, rồi ngồi xuống lại. `Condition` của [`ReentrantLock`](./04-locks-and-deadlock.md) cho mỗi nhóm một phòng riêng:

```java
import java.util.ArrayDeque;
import java.util.Queue;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

class Shelf<T> {
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull = lock.newCondition();       // phòng chờ của producer
    private final Condition notEmpty = lock.newCondition();      // phòng chờ của consumer
    private final Queue<T> items = new ArrayDeque<>();
    private final int capacity;

    Shelf(int capacity) {
        this.capacity = capacity;
    }

    void put(T item) throws InterruptedException {
        lock.lock();
        try {
            while (items.size() == capacity) {
                notFull.await();
            }
            items.add(item);
            notEmpty.signal();                                   // chỉ gọi MỘT người ở phòng consumer
        } finally {
            lock.unlock();
        }
    }

    T take() throws InterruptedException {
        lock.lock();
        try {
            while (items.isEmpty()) {
                notEmpty.await();
            }
            T item = items.poll();
            notFull.signal();
            return item;
        } finally {
            lock.unlock();
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Shelf<Integer> shelf = new Shelf<>(3);
        int[] sum = new int[2];
        Thread[] consumers = new Thread[2];
        for (int i = 0; i < 2; i++) {
            int me = i;
            consumers[i] = new Thread(() -> {
                try {
                    for (int k = 0; k < 500; k++) {
                        sum[me] += shelf.take();
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
            consumers[i].start();
        }
        for (int i = 1; i <= 1000; i++) {
            shelf.put(i);
        }
        consumers[0].join();
        consumers[1].join();
        System.out.println("total " + (sum[0] + sum[1]));
    }
}
```

**Kết quả:**

```text
total 500500
```

`await`, `signal`, `signalAll` tương ứng với `wait`, `notify`, `notifyAll`. Vì biết chắc trong phòng `notEmpty` chỉ có consumer, và mỗi món chỉ cần một người, nên `signal()` là đủ. Đây chính là cách `ArrayBlockingQueue` của Java được viết.

---

## 4. BlockingQueue: cách nên dùng

### 4.1. Cái kệ có sẵn

Toàn bộ mục 2 và 3 đã được Java làm sẵn:

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<String> shelf = new ArrayBlockingQueue<>(2);

        Thread baker = new Thread(() -> {
            try {
                for (int i = 1; i <= 5; i++) {
                    shelf.put("bread" + i);         // đầy thì tự chờ
                }
                System.out.println("baker is done");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        baker.start();

        for (int i = 0; i < 5; i++) {
            Thread.sleep(50);
            System.out.println("sold " + shelf.take());     // rỗng thì tự chờ
        }
        baker.join();
    }
}
```

**Kết quả:**

```text
sold bread1
sold bread2
sold bread3
baker is done
sold bread4
sold bread5
```

Không `synchronized`, không `wait`, không `while`, không quên được gì. Thợ nướng xong sớm nhưng không thể xong trước khi có người lấy đi ba ổ, vì kệ chỉ có hai chỗ.

### 4.2. Bốn kiểu phản ứng

Khi đầy hoặc rỗng, bạn chọn cách phản ứng bằng cách chọn phương thức:

| | Ném lỗi | Trả về `false` hoặc `null` | **Chờ mãi** | Chờ có hạn |
| :--- | :--- | :--- | :--- | :--- |
| Thêm vào | `add(e)` | `offer(e)` | **`put(e)`** | `offer(e, 1, SECONDS)` |
| Lấy ra | `remove()` | `poll()` | **`take()`** | `poll(1, SECONDS)` |

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.TimeUnit;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<String> q = new ArrayBlockingQueue<>(1);
        System.out.println(q.offer("a") + " " + q.offer("b"));
        try {
            q.add("c");
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
        System.out.println(q.poll() + " " + q.poll());
        System.out.println(q.poll(100, TimeUnit.MILLISECONDS));
    }
}
```

**Kết quả:**

```text
true false
Queue full
a null
null
```

`offer` rất hữu ích ở máy chủ: hàng đợi đầy thì trả lời ngay "hệ thống đang quá tải", thay vì bắt người dùng treo máy chờ.

### 4.3. Chọn loại nào?

| Lớp | Đặc điểm | Dùng khi |
| :--- | :--- | :--- |
| `ArrayBlockingQueue` | Có giới hạn, bên trong là mảng | **Mặc định** |
| `LinkedBlockingQueue` | Không ghi số thì coi như **vô hạn** | Nhớ truyền giới hạn vào |
| `PriorityBlockingQueue` | Lấy theo ưu tiên, không giới hạn | Việc gấp làm trước |
| `DelayQueue` | Chỉ lấy ra được khi tới giờ | Hẹn giờ |
| `SynchronousQueue` | Không có chỗ chứa, trao tận tay | Bên trong một số đội luồng |

**Vì sao giới hạn quan trọng?** Producer nhanh hơn consumer mà hàng đợi vô hạn thì nó cứ dài ra, tới khi hết bộ nhớ và chương trình sập. Có giới hạn thì producer **tự bị kéo chậm lại** cho bằng consumer. Hiện tượng này có tên là **backpressure** (áp lực ngược).

![Hàng đợi có giới hạn kéo producer chậm lại, hàng đợi vô hạn phình ra tới khi hết bộ nhớ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/05-backpressure.png)

---

## 5. Dừng cho gọn

### 5.1. Viên thuốc độc

Consumer đang ngủ trong `take()`. Hết việc rồi thì ai báo cho nó? Bỏ vào hàng đợi một phần tử đặc biệt nghĩa là "hết rồi":

```java
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static final String STOP = "<stop>";

    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<String> emails = new LinkedBlockingQueue<>(10);
        AtomicInteger sent = new AtomicInteger();

        int workers = 3;
        Thread[] threads = new Thread[workers];
        for (int i = 0; i < workers; i++) {
            threads[i] = new Thread(() -> {
                try {
                    while (true) {
                        String mail = emails.take();
                        if (mail.equals(STOP)) {
                            return;                          // uống thuốc rồi nghỉ
                        }
                        Thread.sleep(5);
                        sent.incrementAndGet();
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
            threads[i].start();
        }

        for (int i = 0; i < 40; i++) {
            emails.put("mail" + i);
        }
        for (int i = 0; i < workers; i++) {
            emails.put(STOP);                                // MỖI consumer một viên
        }
        for (Thread t : threads) {
            t.join();
        }
        System.out.println("sent " + sent.get() + ", left in the queue " + emails.size());
    }
}
```

**Kết quả:**

```text
sent 40, left in the queue 0
```

Vì hàng đợi vào trước ra trước, thuốc nằm **sau** mọi email, nên việc nào đã nhận cũng được làm xong. Có ba consumer thì phải có ba viên: một viên chỉ dừng được một người.

### 5.2. Dừng ngay

Không cần làm nốt thì `interrupt()` các consumer. `take()` và `put()` đều ném `InterruptedException` khi bị ngắt, nên luồng dậy và thoát ngay.

| | Viên thuốc độc | `interrupt()` |
| :--- | :--- | :--- |
| Việc đang chờ trong hàng | Làm hết | Bỏ lại |
| Dùng khi | Tắt bình thường | Phải tắt gấp |

Trong thực tế bạn hiếm khi tự làm việc này, vì đội luồng ở [bài 6](./06-executor-service.md) có sẵn `shutdown()` và `shutdownNow()`, đúng hai ý nghĩa đó.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. notify và notifyAll

`notify()` chỉ gọi **một** người bất kỳ dậy, và bạn không chọn được ai. Nếu người bán lấy bánh xong lắc chuông mà chuông lại đánh thức **một người bán khác** thay vì thợ nướng, người đó thấy kệ trống, ngồi xuống lại, và thợ nướng không bao giờ được gọi. Cả tiệm đứng im. `notifyAll()` tốn hơn một chút nhưng không gặp chuyện này.

### 6.2. Vì sao wait nằm trong lớp Object?

Vì khóa trong Java gắn với **đối tượng**, không gắn với luồng. Phòng chờ thuộc về cái khóa, nên phương thức nằm ở đối tượng làm khóa.

### 6.3. Chuông reo trước khi có người chờ

`notify` không được ghi nhớ. Lắc chuông lúc chưa có ai chờ thì tiếng chuông mất luôn. Vì vậy không bao giờ được `wait()` mà không **kiểm tra điều kiện trước**: có thể việc đã xong rồi, và chuông đã reo từ lâu.

### 6.4. BlockingQueue và Kafka, RabbitMQ

Cùng một ý tưởng, khác phạm vi. `BlockingQueue` nằm **trong bộ nhớ một chương trình**: tắt máy là mất sạch. Kafka và RabbitMQ là **chương trình riêng**, lưu xuống đĩa, nhiều máy chủ cùng dùng. Việc không được phép mất, như gửi hóa đơn, thì đừng để trong `BlockingQueue`.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Ai vào được?

```java
public class Main {
    static final Object ROOM = new Object();

    public static void main(String[] args) throws InterruptedException {
        Thread a = new Thread(() -> {
            synchronized (ROOM) {
                System.out.print("a1 ");
                try {
                    ROOM.wait();
                } catch (InterruptedException e) {
                    return;
                }
                System.out.print("a2 ");
            }
        });
        a.start();
        Thread.sleep(100);
        synchronized (ROOM) {                       // a chưa ra khỏi khối synchronized mà vẫn vào được
            System.out.print("m1 ");
            ROOM.notifyAll();
            System.out.print("m2 ");
        }
        a.join();
        System.out.println();
    }
}
```

**Kết quả:**

```text
a1 m1 m2 a2
```

`wait()` đã trả khóa nên `main` vào được. Nhưng `notifyAll()` **không** trả khóa: `a` được gọi dậy rồi vẫn phải đợi `main` ra khỏi khối, nên `m2` luôn in trước `a2`.

### 7.2. Còn mấy phần tử?

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<Integer> q = new ArrayBlockingQueue<>(3);
        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 10; i++) {
                    q.put(i);
                }
            } catch (InterruptedException e) {
                System.out.println("interrupted, queue has " + q.size());
            }
        });
        producer.start();
        Thread.sleep(100);
        System.out.println(producer.getState());
        q.take();
        Thread.sleep(100);
        System.out.println(q);
        producer.interrupt();
        producer.join();
    }
}
```

**Kết quả:**

```text
WAITING
[2, 3, 4]
interrupted, queue has 3
```

Sau ba lần `put`, producer đứng chờ ở số 4. Lấy một phần tử ra thì số 4 vào ngay. Bị ngắt lúc đang chờ thì `put` ném exception, và số 5 không vào được.

### 7.3. null

```java
import java.util.concurrent.LinkedBlockingQueue;

public class Main {
    public static void main(String[] args) {
        try {
            new LinkedBlockingQueue<String>().offer(null);
        } catch (NullPointerException e) {
            System.out.println("no null allowed");
        }
    }
}
```

**Kết quả:**

```text
no null allowed
```

`poll()` trả về `null` nghĩa là "không có gì". Nếu cho cất `null` thì không ai phân biệt được. Vì vậy viên thuốc độc phải là một đối tượng thật.

---

## 8. Ví dụ tổng hợp: quán trà sữa giờ cao điểm

Dây chuyền **hai công đoạn**: thu ngân nhận đơn, hai người pha, một người giao. Giữa các công đoạn là hàng đợi có giới hạn. Đơn hỏng không được làm chết người pha. Cuối ngày mọi đơn phải được xử lý hết rồi mới đóng cửa.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.atomic.AtomicInteger;

record Order(int id, String drink) {
    static final Order END = new Order(-1, "");
}

class TeaShop {
    private final BlockingQueue<Order> toMake = new ArrayBlockingQueue<>(3);
    private final BlockingQueue<Order> toDeliver = new ArrayBlockingQueue<>(3);
    private final AtomicInteger failed = new AtomicInteger();
    private final List<Integer> delivered = new ArrayList<>();       // chỉ một luồng giao đụng tới
    private final List<Thread> baristas = new ArrayList<>();
    private final Thread courier = new Thread(this::deliver, "courier");

    void open(int baristaCount) {
        for (int i = 0; i < baristaCount; i++) {
            Thread t = new Thread(this::make, "barista-" + i);
            baristas.add(t);
            t.start();
        }
        courier.start();
    }

    void accept(Order o) throws InterruptedException {
        toMake.put(o);
    }

    private void make() {
        try {
            for (Order o = toMake.take(); o != Order.END; o = toMake.take()) {
                try {
                    if (o.drink().isBlank()) {
                        throw new IllegalArgumentException("order " + o.id() + " has no drink");
                    }
                    Thread.sleep(5);
                    toDeliver.put(o);
                } catch (IllegalArgumentException e) {               // một đơn hỏng, làm đơn tiếp theo
                    failed.incrementAndGet();
                }
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    private void deliver() {
        try {
            for (Order o = toDeliver.take(); o != Order.END; o = toDeliver.take()) {
                delivered.add(o.id());
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    void close() throws InterruptedException {
        for (int i = 0; i < baristas.size(); i++) {
            toMake.put(Order.END);
        }
        for (Thread t : baristas) {
            t.join();                                                // công đoạn 1 xong HẲN
        }
        toDeliver.put(Order.END);                                    // rồi mới báo công đoạn 2
        courier.join();
        System.out.println("delivered " + delivered.size() + ", failed " + failed.get());
        System.out.println("nothing lost: " + (delivered.stream().distinct().count() + failed.get() == 50));
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        TeaShop shop = new TeaShop();
        shop.open(2);
        for (int i = 1; i <= 50; i++) {
            shop.accept(new Order(i, i % 10 == 0 ? " " : "tea"));
        }
        shop.close();
    }
}
```

**Kết quả:**

```text
delivered 45, failed 5
nothing lost: true
```

Để ý thứ tự đóng cửa: phát thuốc cho người pha, **chờ họ xong hẳn**, rồi mới phát thuốc cho người giao. Phát sớm thì những ly pha sau viên thuốc sẽ không ai giao.

`delivered` là `ArrayList` thường mà không cần khóa: chỉ `courier` ghi, và `main` chỉ đọc **sau** `courier.join()`.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Chờ bằng `while (!ready) { }` | Đốt CPU, có khi chạy mãi. Dùng `wait` hoặc `BlockingQueue` |
| 2 | `if` thay cho `while` quanh `wait()` | Dậy mà điều kiện chưa đúng |
| 3 | Gọi `wait`, `notify` ngoài `synchronized` | `IllegalMonitorStateException` |
| 4 | Dùng `notify()` khi có nhiều loại người chờ | Gọi nhầm người, cả hệ thống đứng im |
| 5 | `new LinkedBlockingQueue<>()` không giới hạn | Producer nhanh thì hết bộ nhớ |
| 6 | Quên cách dừng consumer | Chương trình không tắt |
| 7 | Một viên thuốc cho nhiều consumer | Chỉ một người nghỉ |
| 8 | Exception trong vòng lặp của consumer không được bắt | Consumer chết, hàng đợi đầy dần |
| 9 | Dùng `poll()` trong vòng lặp thay cho `take()` | Quay về busy waiting |
| 10 | Để việc quan trọng trong hàng đợi bộ nhớ | Tắt máy là mất. Lưu database hoặc dùng Kafka |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Producer** làm ra, **consumer** lấy đi, ở giữa là một **hàng đợi**. Hai bên không cần biết nhau, không cần nhanh bằng nhau.
> - Đừng chờ bằng cách hỏi liên tục.
> - `wait()` trả khóa rồi ngủ, `notifyAll()` gọi dậy. Phải ở trong `synchronized`, và **luôn dùng `while`**.
> - `wait` trả khóa, `sleep` thì không.
> - `Condition` cho nhiều phòng chờ riêng.
> - Thực tế dùng **`BlockingQueue`**: `put` chờ khi đầy, `take` chờ khi rỗng.
> - Luôn đặt **giới hạn** cho hàng đợi.
> - Dừng gọn bằng viên thuốc độc, mỗi consumer một viên.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Tìm bốn lỗi

```java
class Mailbox {
    private String mail;

    void put(String m) {
        mail = m;
        notify();
    }

    synchronized String take() throws InterruptedException {
        if (mail == null) {
            Thread.sleep(1000);
        }
        return mail;
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Soi lần lượt: ai đang giữ khóa? `sleep` có trả khóa không? dậy rồi có nhìn lại không? lấy xong thì hộp thư ra sao?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `put` không `synchronized`, nên `notify()` ném `IllegalMonitorStateException`.
2. `Thread.sleep` **không trả khóa**, và không nghe được `notify`. Phải là `wait()`.
3. `if` phải là `while`.
4. Lấy thư xong không xóa (`mail = null`), nên lần sau lấy lại đúng lá thư cũ. Và nếu `put` hai lần liên tiếp thì lá đầu bị đè mất: `put` cũng phải chờ khi hộp còn thư.

```java
synchronized void put(String m) throws InterruptedException {
    while (mail != null) {
        wait();
    }
    mail = m;
    notifyAll();
}

synchronized String take() throws InterruptedException {
    while (mail == null) {
        wait();
    }
    String result = mail;
    mail = null;
    notifyAll();
    return result;
}
```

</details>

### 11.2. Vừa: In lần lượt

Hai luồng, một luồng chỉ in số lẻ, một luồng chỉ in số chẵn. Phối hợp để in ra đúng thứ tự từ 1 tới 10. Đây là đề phỏng vấn rất hay gặp.

**Kết quả cần in ra:**

```text
odd1 even2 odd3 even4 odd5 even6 odd7 even8 odd9 even10
```

<details>
<summary><b>Gợi ý</b></summary>

Dùng chung một biến `next` và một khóa. Mỗi luồng chờ (`while` + `wait`) tới khi `next` đúng loại của mình, in, tăng, rồi `notifyAll`. Coi chừng luồng kia chờ mãi sau khi đã hết số.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static final Object LOCK = new Object();
    static final int MAX = 10;
    static int next = 1;                            // guarded by LOCK

    static void print(int remainder) {
        synchronized (LOCK) {
            while (true) {
                while (next <= MAX && next % 2 != remainder) {
                    try {
                        LOCK.wait();
                    } catch (InterruptedException e) {
                        return;
                    }
                }
                if (next > MAX) {
                    return;
                }
                System.out.print((remainder == 1 ? "odd" : "even") + next + " ");
                next++;
                LOCK.notifyAll();
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread even = new Thread(() -> print(0));
        Thread odd = new Thread(() -> print(1));
        even.start();                               // cố tình cho số chẵn chạy trước
        odd.start();
        even.join();
        odd.join();
        System.out.println();
    }
}
```

Điều kiện chờ có thêm `next <= MAX`. Thiếu nó, luồng chẵn in xong số 10, luồng lẻ thức dậy thấy số 11 là lẻ và in lố, hoặc một trong hai ngủ mãi không ai gọi.

</details>

### 11.3. Khó: Gom việc theo lô

Ghi log xuống đĩa từng dòng một thì chậm. Viết `BatchWriter`: nhận từng dòng bằng `write(String)`, một luồng nền gom lại và ghi **mỗi lần tối đa 5 dòng**, nhưng không để dòng nào chờ quá 100 ms. `close()` phải ghi hết những gì còn lại.

**Kết quả cần in ra** khi các dòng tới thưa thớt:

```text
disk <- [start]
disk <- [line1]
disk <- [line2]
disk <- [line3]
closed, nothing left
```

<details>
<summary><b>Gợi ý</b></summary>

`poll(100, MILLISECONDS)` để chờ dòng đầu tiên, rồi `drainTo(batch, 4)` để vét thêm những gì có sẵn mà không chờ. Dùng một cờ `volatile` để báo đóng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.TimeUnit;

class BatchWriter implements AutoCloseable {
    private final BlockingQueue<String> queue = new ArrayBlockingQueue<>(100);
    private final Thread worker = new Thread(this::loop, "batch-writer");
    private volatile boolean closing = false;

    BatchWriter() {
        worker.start();
    }

    void write(String line) throws InterruptedException {
        queue.put(line);
    }

    private void loop() {
        try {
            while (!closing || !queue.isEmpty()) {
                String first = queue.poll(100, TimeUnit.MILLISECONDS);
                if (first == null) {
                    continue;                                   // chưa có gì, xem lại cờ
                }
                List<String> batch = new ArrayList<>();
                batch.add(first);
                queue.drainTo(batch, 4);                        // vét thêm tối đa 4 dòng có sẵn
                System.out.println("disk <- " + batch);
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    @Override
    public void close() throws InterruptedException {
        closing = true;
        worker.join();
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        try (BatchWriter log = new BatchWriter()) {
            log.write("start");
            Thread.sleep(250);
            for (int i = 1; i <= 3; i++) {
                log.write("line" + i);
                Thread.sleep(150);
            }
        }
        System.out.println("closed, nothing left");
    }
}
```

Lúc vắng thì mỗi dòng được ghi ngay. Lúc đông, nhiều dòng tới cùng lúc sẽ tự gom thành lô lớn. Thư viện ghi log và trình ghi vào database đều dùng mẹo này.

</details>

---

## 12. Câu hỏi ôn tập

### Ý tưởng

<details>
<summary><b>Câu 1:</b> Mẫu producer và consumer là gì?</summary>

Một bên làm ra dữ liệu, một bên xử lý, giao tiếp qua một hàng đợi ở giữa.

</details>

<details>
<summary><b>Câu 2:</b> Lợi ích của hàng đợi ở giữa là gì?</summary>

Hai bên không cần biết nhau, chạy nhanh chậm khác nhau được, và dễ thêm bớt số luồng mỗi bên.

</details>

<details>
<summary><b>Câu 3:</b> Busy waiting là gì? Vì sao tệ?</summary>

Chờ bằng cách kiểm tra liên tục. Nó chiếm CPU mà không làm được việc gì.

</details>

<details>
<summary><b>Câu 4:</b> Thêm <code>sleep</code> vào vòng hỏi có phải là cách tốt không?</summary>

Đỡ tốn CPU nhưng sinh ra độ trễ. Nên dùng cơ chế được đánh thức.

</details>

### wait và notify

<details>
<summary><b>Câu 5:</b> <code>wait()</code> làm những gì?</summary>

Trả khóa, đưa luồng vào phòng chờ, khi được gọi dậy thì lấy lại khóa rồi chạy tiếp.

</details>

<details>
<summary><b>Câu 6:</b> Gọi <code>wait()</code> ngoài <code>synchronized</code> thì sao?</summary>

Ném `IllegalMonitorStateException`. `notify()` và `notifyAll()` cũng vậy. Phải đang giữ khóa của **đúng** đối tượng đó, giữ khóa của đối tượng khác cũng không được.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao phải đặt <code>wait()</code> trong vòng <code>while</code>?</summary>

Khi thức dậy điều kiện có thể vẫn chưa đúng, do luồng khác nhanh tay hơn hoặc do tự thức dậy vô cớ.

</details>

<details>
<summary><b>Câu 8:</b> Spurious wakeup là gì?</summary>

Luồng thức dậy từ `wait()` dù không có ai gọi `notify`. Hiếm, nhưng tài liệu Java nói rõ là có thể xảy ra. Đặt `wait()` trong `while` là đủ để an toàn.

</details>

<details>
<summary><b>Câu 9:</b> <code>wait()</code> khác <code>sleep()</code> thế nào?</summary>

`wait()` trả khóa, thuộc `Object`, dùng trong `synchronized` và chờ điều kiện. `sleep()` không trả khóa và chờ thời gian.

</details>

<details>
<summary><b>Câu 10:</b> <code>notify()</code> khác <code>notifyAll()</code> thế nào?</summary>

`notify()` gọi một luồng bất kỳ. `notifyAll()` gọi tất cả luồng đang chờ trên đối tượng đó.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao thường nên dùng <code>notifyAll()</code>?</summary>

`notify()` có thể gọi nhầm luồng không làm được gì, khiến cả hệ thống đứng im.

</details>

<details>
<summary><b>Câu 12:</b> Gọi <code>notifyAll()</code> xong thì các luồng chờ chạy ngay không?</summary>

Không. Chúng phải đợi luồng hiện tại trả khóa rồi mới lần lượt lấy lại khóa.

</details>

<details>
<summary><b>Câu 13:</b> <code>notify()</code> khi chưa ai chờ thì sao?</summary>

Không có tác dụng gì và không được ghi nhớ. Luồng tới sau vẫn sẽ ngủ. Vì vậy phải kiểm tra điều kiện trước khi `wait()`, đừng dựa vào tiếng gọi.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao <code>wait</code> nằm ở lớp <code>Object</code>?</summary>

Vì khóa và phòng chờ gắn với đối tượng, không gắn với luồng.

</details>

### Condition

<details>
<summary><b>Câu 15:</b> <code>Condition</code> hơn <code>wait</code> và <code>notify</code> ở đâu?</summary>

Một khóa có thể có nhiều phòng chờ riêng, nên gọi đúng nhóm cần gọi.

</details>

<details>
<summary><b>Câu 16:</b> Các phương thức của <code>Condition</code> là gì?</summary>

`await()`, `signal()`, `signalAll()`. Chúng tương ứng với `wait`, `notify`, `notifyAll`. Gọi nhầm `condition.wait()` vẫn biên dịch được, vì đối tượng nào cũng có `wait()`, nhưng chạy là lỗi.

</details>

<details>
<summary><b>Câu 17:</b> Tạo <code>Condition</code> từ đâu?</summary>

Từ `lock.newCondition()` của một `ReentrantLock`. Ví dụ `Condition notFull = lock.newCondition();` và `Condition notEmpty = lock.newCondition();`. Muốn gọi `await()` thì phải đang giữ `lock`.

</details>

### BlockingQueue

<details>
<summary><b>Câu 18:</b> <code>BlockingQueue</code> là gì?</summary>

Hàng đợi an toàn với nhiều luồng, có phương thức tự chờ khi đầy hoặc rỗng.

</details>

<details>
<summary><b>Câu 19:</b> <code>put</code> và <code>offer</code> khác nhau thế nào?</summary>

Khi đầy, `put` chờ còn `offer` trả về `false` ngay. `offer(x, 2, SECONDS)` là bản ở giữa: chờ tối đa hai giây. Còn `add` thì ném `IllegalStateException` khi đầy.

</details>

<details>
<summary><b>Câu 20:</b> <code>take</code> và <code>poll</code> khác nhau thế nào?</summary>

Khi rỗng, `take` chờ còn `poll` trả về `null` ngay. `poll(2, SECONDS)` chờ tối đa hai giây. Consumer cần thỉnh thoảng làm việc khác thì dùng bản này.

</details>

<details>
<summary><b>Câu 21:</b> <code>ArrayBlockingQueue</code> và <code>LinkedBlockingQueue</code> khác nhau ở điểm nào cần nhớ?</summary>

`ArrayBlockingQueue` bắt buộc có giới hạn. `LinkedBlockingQueue` không truyền số thì gần như vô hạn.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao hàng đợi phải có giới hạn?</summary>

Để producer nhanh không làm hàng đợi phình ra tới hết bộ nhớ.

</details>

<details>
<summary><b>Câu 23:</b> Backpressure là gì?</summary>

Consumer chậm khiến hàng đợi đầy, và producer tự bị kéo chậm lại theo.

</details>

<details>
<summary><b>Câu 24:</b> <code>BlockingQueue</code> có cho cất <code>null</code> không?</summary>

Không, vì `null` được dùng để báo không có phần tử. Cất vào là bị `NullPointerException` ngay.

</details>

<details>
<summary><b>Câu 25:</b> Cần lấy việc gấp trước thì dùng loại nào?</summary>

`PriorityBlockingQueue`. Phần tử phải là `Comparable`, hoặc đưa vào một `Comparator`. Loại này không có giới hạn, nên `put` không bao giờ chờ.

</details>

### Dừng và mở rộng

<details>
<summary><b>Câu 26:</b> Poison pill là gì?</summary>

Một phần tử đặc biệt bỏ vào hàng đợi để báo cho consumer dừng lại.

</details>

<details>
<summary><b>Câu 27:</b> Có 4 consumer thì cần mấy viên?</summary>

Bốn, mỗi consumer một viên. Bỏ ít hơn thì sẽ có consumer chờ mãi và chương trình không tắt. Bỏ thuốc **sau** khi mọi producer đã xong.

</details>

<details>
<summary><b>Câu 28:</b> Muốn dừng ngay, bỏ việc còn lại thì làm thế nào?</summary>

`interrupt()` các consumer. `take()` sẽ ném `InterruptedException`.

</details>

<details>
<summary><b>Câu 29:</b> Consumer gặp một phần tử hỏng và ném exception thì phải làm gì?</summary>

Bắt bên trong vòng lặp, ghi log, rồi xử lý phần tử tiếp theo, không để luồng chết.

</details>

<details>
<summary><b>Câu 30:</b> <code>BlockingQueue</code> khác Kafka ở đâu?</summary>

`BlockingQueue` nằm trong bộ nhớ của một chương trình. Kafka là hệ thống riêng, lưu xuống đĩa và nhiều máy chủ cùng dùng.

</details>

---

| [« Bài 4: Lock và deadlock](./04-locks-and-deadlock.md) | [Về đầu trang](#bài-5-người-làm-ra-người-tiêu-thụ-producer-và-consumer) | [Bài 6: ExecutorService »](./06-executor-service.md) |
| :--- | :---: | ---: |
