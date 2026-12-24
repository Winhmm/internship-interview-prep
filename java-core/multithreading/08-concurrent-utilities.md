# Bài 8: Collection nhiều luồng và công cụ phối hợp (Concurrent Utilities)

> **Java Core · Đa luồng · Bài 8/10**
>
> `HashMap` cho nhiều luồng dùng chung là một trong những lỗi có thật và khó tìm nhất trong Java. Bài này cho bạn những thứ thay thế đúng: `ConcurrentHashMap`, `CopyOnWriteArrayList`. Rồi tới bốn công cụ phối hợp nhỏ gọn: chờ đủ người rồi đi, chờ nhau ở mỗi chặng, giới hạn số người vào. Biết chúng thì gần như không bao giờ phải tự viết `wait` và `notify`.

**Sau bài này bạn sẽ nắm được:**

- [x] Vì sao `HashMap` và `ArrayList` hỏng khi nhiều luồng cùng ghi
- [x] Dùng `ConcurrentHashMap` đúng cách, với `merge` và `computeIfAbsent`
- [x] Biết khi nào `CopyOnWriteArrayList` là lựa chọn tốt, khi nào là tai họa
- [x] Dùng `CountDownLatch`, `CyclicBarrier`, `Semaphore`
- [x] Chọn đúng công cụ cho từng tình huống

**Bản đồ bài học:**

```mermaid
mindmap
  root((Công cụ nhiều luồng))
    Map
      ConcurrentHashMap
      merge
      computeIfAbsent
    List và Set
      CopyOnWriteArrayList
      newKeySet
    Chờ nhau
      CountDownLatch
      CyclicBarrier
    Giới hạn
      Semaphore
    Đồ cũ nên tránh
      Vector
      Hashtable
      synchronizedMap
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ ba hình ảnh: **siêu thị nhiều quầy** (`ConcurrentHashMap`), **xe đợi đủ khách** (`CountDownLatch`), **bãi giữ xe** (`Semaphore`).
> 2. Khi dạy, cho 5 em ra hành lang, dặn "đủ 5 em thì cả lớp mới bắt đầu". Đó là `CountDownLatch`. Rồi cho 3 cái ghế với 6 em, đó là `Semaphore`.
> 3. Không cần thuộc hết. Nhớ được bảng ở [mục 6](#6-chọn-công-cụ-nào) là đủ để biết đi tìm cái gì.

> [!NOTE]
> **Kiến thức cần có trước:** [HashMap](../collections/14-hash-map.md), [Bài 2: synchronized](./02-synchronized.md) và [Bài 6: ExecutorService](./06-executor-service.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21 trên máy 2 lõi.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Collection thường hỏng thế nào?](#1-collection-thường-hỏng-thế-nào)
2. [ConcurrentHashMap](#2-concurrenthashmap)
3. [List và Set](#3-list-và-set)
4. [Chờ nhau](#4-chờ-nhau)
5. [Semaphore: giới hạn số người vào](#5-semaphore-giới-hạn-số-người-vào)
6. [Chọn công cụ nào?](#6-chọn-công-cụ-nào)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: thu thập trang web](#9-ví-dụ-tổng-hợp-thu-thập-trang-web)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

**Siêu thị.** Siêu thị cũ có một cửa và một người gác: mỗi lúc chỉ **một** khách được vào, mua xong ra thì người khác mới vào. An toàn tuyệt đối, và vắng tanh. Siêu thị mới bỏ người gác, chia thành **nhiều quầy**. Người mua rau và người mua sữa không liên quan gì nhau thì cứ mua cùng lúc, chỉ khi hai người cùng tới **một quầy** mới phải xếp hàng.

**Xe đi Đà Lạt.** Bác tài dặn: *"Đủ 5 khách thì chạy."* Mỗi khách lên xe, bác bấm đồng hồ lùi một số: 4, 3, 2, 1, 0. Về 0 là nổ máy.

**Đoàn leo núi.** Cả nhóm hẹn: tới mỗi trạm dừng thì **chờ đủ người** rồi mới đi tiếp chặng sau. Người nhanh tới trước thì ngồi chờ.

**Bãi giữ xe.** Bãi có 3 chỗ. Xe vào lấy một tấm thẻ, xe ra trả thẻ. Hết thẻ thì xe sau chờ ngoài cổng.

- Siêu thị một người gác là **`Collections.synchronizedMap`**, nhiều quầy là **`ConcurrentHashMap`**.
- Đồng hồ đếm lùi là **`CountDownLatch`**.
- Trạm dừng chờ đủ người là **`CyclicBarrier`**.
- Bãi xe với số thẻ có hạn là **`Semaphore`**.

![Siêu thị nhiều quầy, xe đợi đủ khách, trạm dừng leo núi, bãi giữ xe ba chỗ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/08-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Thread-safe** | Nhiều luồng dùng cùng lúc vẫn đúng | Siêu thị có quy củ |
| **Thao tác nguyên tử** | Làm trọn một hơi, không ai chen vào giữa | Trả tiền và lấy hàng cùng lúc |
| **Check-then-act** | Xem rồi mới làm, có khe hở ở giữa | Thấy còn chỗ, đi vòng lại thì mất |
| **Copy on write** | Mỗi lần sửa thì chép ra bản mới | In lại thực đơn thay vì gạch xóa |
| **Latch** | Cái chốt, mở một lần rồi thôi | Đồng hồ đếm lùi |
| **Barrier** | Hàng rào, chờ đủ người thì mở, dùng lại được | Trạm dừng leo núi |
| **Permit** | Giấy phép vào, có số lượng | Thẻ giữ xe |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 6 | Dùng đúng `ConcurrentHashMap`, biết có những công cụ gì |
| **Lần hai** | 2.3, 3, 4, 5, 9 | Dùng các công cụ phối hợp |
| **Khi ôn phỏng vấn** | 7, 8 | Trả lời về bên trong `ConcurrentHashMap` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Collection thường hỏng thế nào?

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {
        Map<Integer, Integer> map = new HashMap<>();
        List<Integer> list = new ArrayList<>();
        try (ExecutorService pool = Executors.newFixedThreadPool(8)) {
            for (int t = 0; t < 4; t++) {
                int base = t * 200_000;
                pool.submit(() -> {
                    for (int i = 0; i < 200_000; i++) {
                        map.put(base + i, i);               // các key KHÁC NHAU hoàn toàn
                    }
                });
                pool.submit(() -> {
                    for (int i = 0; i < 200_000; i++) {
                        list.add(i);
                    }
                });
            }
        }
        System.out.println("map has all 800000 entries : " + (map.size() == 800_000));
        System.out.println("list has all 800000 entries: " + (list.size() == 800_000));
    }
}
```

**Kết quả:**

```text
map has all 800000 entries : false
list has all 800000 entries: false
```

`false` nghĩa là **có phần tử bị mất** (thỉnh thoảng bạn có thể gặp may và thấy `true`).

Đáng chú ý: các luồng ghi vào `HashMap` những **key hoàn toàn khác nhau** mà vẫn mất dữ liệu. Vì bên trong chúng dùng chung một mảng, chung biến `size`, và cùng lúc [phình to mảng](../collections/14-hash-map.md) thì ghi đè lên nhau. `ArrayList` còn có thể ném `ArrayIndexOutOfBoundsException` từ bên trong `add`.

Tệ nhất là phần lớn thời gian nó **không báo gì**. Chạy thử một mình thì đúng, đông khách mới sai.

---

## 2. ConcurrentHashMap

### 2.1. Thay thế cho HashMap

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {
        Map<Integer, Integer> map = new ConcurrentHashMap<>();
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            for (int t = 0; t < 2; t++) {
                int base = t * 200_000;
                pool.submit(() -> {
                    for (int i = 0; i < 200_000; i++) {
                        map.put(base + i, i);
                    }
                });
            }
        }
        System.out.println(map.size());
    }
}
```

**Kết quả:**

```text
400000
```

Chỉ đổi đúng một chữ. Khác với việc khóa cả map, nó chỉ khóa **đúng ngăn** (bucket) đang ghi, còn **đọc thì không cần khóa**. Hai người ở hai quầy khác nhau không chờ nhau.

![HashMap bọc synchronized khóa cả map, ConcurrentHashMap chỉ khóa ngăn đang ghi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/08-buckets.png)

### 2.2. Cái bẫy: từng bước an toàn, cả chuỗi thì không

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.function.Consumer;

public class Main {
    static int count(Consumer<ConcurrentHashMap<String, Integer>> addOne) {
        ConcurrentHashMap<String, Integer> votes = new ConcurrentHashMap<>();
        votes.put("Mai", 0);
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            for (int t = 0; t < 2; t++) {
                pool.submit(() -> {
                    for (int i = 0; i < 300_000; i++) {
                        addOne.accept(votes);
                    }
                });
            }
        }
        return votes.get("Mai");
    }

    public static void main(String[] args) {
        int wrong = count(v -> v.put("Mai", v.get("Mai") + 1));          // đọc, cộng, ghi: BA bước
        int right = count(v -> v.merge("Mai", 1, Integer::sum));         // MỘT bước
        System.out.println("get then put is correct: " + (wrong == 600_000));
        System.out.println("merge: " + right);
    }
}
```

**Kết quả:**

```text
get then put is correct: false
merge: 600000
```

`ConcurrentHashMap` bảo đảm **từng phương thức** là trọn vẹn, chứ không bảo đảm chuỗi hai phương thức do bạn ghép. Vẫn là lỗi [cập nhật bị mất ở bài 2](./02-synchronized.md). Cách sửa là dùng những phương thức **làm trọn một hơi**:

| Muốn | Đừng viết | Hãy viết |
| :--- | :--- | :--- |
| Đếm | `put(k, get(k) + 1)` | `merge(k, 1, Integer::sum)` |
| Có rồi thì thôi | `if (!containsKey(k)) put(k, v)` | `putIfAbsent(k, v)` |
| Chưa có thì tạo | `if (get(k) == null) put(k, new ...)` | `computeIfAbsent(k, x -> new ...)` |
| Sửa cái đang có | `put(k, f(get(k)))` | `computeIfPresent(k, (k, v) -> ...)` |
| Chỉ xóa nếu còn đúng giá trị cũ | `if (get(k).equals(v)) remove(k)` | `remove(k, v)` |

### 2.3. computeIfAbsent: bộ nhớ đệm một dòng

Mười luồng cùng hỏi một thứ chưa có. Chỉ **một** luồng được đi tính, chín luồng kia chờ rồi dùng chung:

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static final AtomicInteger databaseCalls = new AtomicInteger();
    static final ConcurrentHashMap<Integer, String> CACHE = new ConcurrentHashMap<>();

    static String loadFromDatabase(int id) {
        databaseCalls.incrementAndGet();
        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        return "user" + id;
    }

    public static void main(String[] args) {
        try (ExecutorService pool = Executors.newFixedThreadPool(10)) {
            for (int i = 0; i < 10; i++) {
                pool.submit(() -> CACHE.computeIfAbsent(7, Main::loadFromDatabase));
            }
        }
        System.out.println(CACHE + ", database calls " + databaseCalls.get());
    }
}
```

**Kết quả:**

```text
{7=user7}, database calls 1
```

> [!WARNING]
> Hàm bên trong `computeIfAbsent` đang **giữ khóa của một ngăn**. Giữ nó ngắn, và **không** được đụng tới chính cái map đó bên trong hàm: Java sẽ ném `IllegalStateException: Recursive update`, hoặc tệ hơn là đứng im.

---

## 3. List và Set

### 3.1. CopyOnWriteArrayList

Mỗi lần sửa thì **chép cả mảng** ra bản mới. Người đang đọc cứ đọc bản cũ, không cần khóa và không bao giờ gặp `ConcurrentModificationException`:

```java
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

public class Main {
    public static void main(String[] args) {
        List<String> listeners = new CopyOnWriteArrayList<>(List.of("email", "sms"));
        for (String l : listeners) {
            System.out.println("notify " + l);
            if (l.equals("email")) {
                listeners.add("push");                  // vừa duyệt vừa thêm mà không lỗi
            }
        }
        System.out.println(listeners);
    }
}
```

**Kết quả:**

```text
notify email
notify sms
[email, sms, push]
```

Vòng lặp chỉ thấy hai phần tử có từ lúc nó bắt đầu, `push` được thêm vào bản mới.

| Hợp | Không hợp |
| :--- | :--- |
| Đọc rất nhiều, sửa rất hiếm, danh sách ngắn | Ghi thường xuyên hoặc danh sách dài |
| Danh sách nơi nhận thông báo, cấu hình | Nhật ký, giỏ hàng, hàng đợi |

Thêm 100.000 phần tử vào nó là chép mảng 100.000 lần. Cần ghi nhiều thì dùng [`BlockingQueue`](./05-producer-consumer.md) hoặc `ConcurrentLinkedQueue`, hoặc cho mỗi luồng một danh sách riêng rồi gộp.

### 3.2. Set và Map có thứ tự

| Cần | Dùng |
| :--- | :--- |
| `HashSet` cho nhiều luồng | `ConcurrentHashMap.newKeySet()` |
| `TreeMap` cho nhiều luồng | `ConcurrentSkipListMap` |
| `TreeSet` cho nhiều luồng | `ConcurrentSkipListSet` |
| `ArrayDeque` cho nhiều luồng | `ConcurrentLinkedDeque`, `LinkedBlockingDeque` |

### 3.3. Đồ cũ

`Vector`, `Hashtable`, `Collections.synchronizedList(...)`, `Collections.synchronizedMap(...)` đều khóa **cả đối tượng** cho mọi thao tác: đúng từng bước, nhưng chậm khi đông, và duyệt bằng `for` vẫn phải **tự khóa** bên ngoài. Code mới thì không dùng `Vector` và `Hashtable`.

---

## 4. Chờ nhau

### 4.1. CountDownLatch: đủ người thì đi

```java
import java.util.concurrent.CountDownLatch;

public class Main {
    static void startService(String name, int ms, CountDownLatch ready) {
        new Thread(() -> {
            try {
                Thread.sleep(ms);
                System.out.println(name + " is ready");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            } finally {
                ready.countDown();                      // luôn để trong finally
            }
        }).start();
    }

    public static void main(String[] args) throws InterruptedException {
        CountDownLatch ready = new CountDownLatch(3);
        startService("database", 300, ready);
        startService("cache", 100, ready);
        startService("mail", 200, ready);
        System.out.println("waiting for " + ready.getCount());
        ready.await();                                  // đứng đây tới khi về 0
        System.out.println("open the shop");
    }
}
```

**Kết quả:**

```text
waiting for 3
cache is ready
mail is ready
database is ready
open the shop
```

Nếu một luồng chết trước khi `countDown()` thì `await()` chờ **mãi mãi**. Vì vậy đặt nó trong `finally`, và nên dùng `await(10, SECONDS)` để có thời hạn.

Khác `join`: `join` chờ luồng **kết thúc**, latch chờ một **sự kiện**. Các luồng trong đội không bao giờ kết thúc, nên phải dùng latch.

Latch còn dùng ngược lại làm **tiếng súng lệnh**: nhiều luồng cùng `await()` trên một latch 1, `main` gọi `countDown()` là tất cả xuất phát cùng lúc. Đây là mẹo rất hay để **cố tình tạo tranh chấp** khi viết test.

### 4.2. CyclicBarrier: chờ nhau ở mỗi chặng

```java
import java.util.Set;
import java.util.concurrent.ConcurrentSkipListSet;
import java.util.concurrent.CyclicBarrier;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Set<String> arrived = new ConcurrentSkipListSet<>();
        CyclicBarrier camp = new CyclicBarrier(3, () -> {         // chạy mỗi khi ĐỦ người
            System.out.println("everyone is here: " + arrived);
            arrived.clear();
        });
        String[] names = {"An", "Binh", "Chi"};
        Thread[] team = new Thread[3];
        for (int i = 0; i < 3; i++) {
            int speed = (i + 1) * 40;
            String name = names[i];
            team[i] = new Thread(() -> {
                try {
                    for (int stage = 1; stage <= 3; stage++) {
                        Thread.sleep(speed);
                        arrived.add(name + stage);
                        camp.await();                             // chờ đủ 3 người mới đi tiếp
                    }
                } catch (Exception e) {
                    Thread.currentThread().interrupt();
                }
            });
            team[i].start();
        }
        for (Thread t : team) {
            t.join();
        }
    }
}
```

**Kết quả:**

```text
everyone is here: [An1, Binh1, Chi1]
everyone is here: [An2, Binh2, Chi2]
everyone is here: [An3, Binh3, Chi3]
```

An nhanh gấp ba Chi, nhưng không bao giờ có `An2` khi `Chi1` chưa tới.

| | `CountDownLatch` | `CyclicBarrier` |
| :--- | :--- | :--- |
| Ai chờ | Thường là **một** luồng chờ nhiều việc | Các luồng **chờ lẫn nhau** |
| Dùng lại được | Không, về 0 là xong | Có, tự đặt lại sau mỗi chặng |
| Một luồng chết giữa chừng | Người chờ kẹt nếu không `countDown` | Hàng rào vỡ, những người chờ nhận `BrokenBarrierException` nếu người kia bị ngắt hoặc hết giờ |
| Ví dụ | Khởi động xong mọi dịch vụ rồi mở cửa | Tính toán theo từng vòng, vòng sau cần kết quả vòng trước |

---

## 5. Semaphore: giới hạn số người vào

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Semaphore;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    public static void main(String[] args) {
        Semaphore tickets = new Semaphore(3);                    // 3 chỗ
        AtomicInteger inside = new AtomicInteger();
        AtomicInteger most = new AtomicInteger();

        try (ExecutorService cars = Executors.newFixedThreadPool(10)) {
            for (int i = 0; i < 30; i++) {
                cars.submit(() -> {
                    tickets.acquire();                           // hết thẻ thì chờ
                    try {
                        most.accumulateAndGet(inside.incrementAndGet(), Math::max);
                        Thread.sleep(20);
                    } finally {
                        inside.decrementAndGet();
                        tickets.release();                       // trả thẻ
                    }
                    return null;
                });
            }
        }
        System.out.println("30 cars, 10 threads, at most " + most.get() + " inside, tickets back " + tickets.availablePermits());

        System.out.println(tickets.tryAcquire(4) + " " + tickets.tryAcquire(2) + " " + tickets.availablePermits());
    }
}
```

**Kết quả:**

```text
30 cars, 10 threads, at most 3 inside, tickets back 3
false true 1
```

Mười luồng nhưng không bao giờ quá ba luồng ở bên trong. Dùng khi bên kia có sức chịu giới hạn: API chỉ cho 5 cuộc gọi cùng lúc, máy in chỉ in 2 bản. `tryAcquire()` không lấy được thì trả về `false` ngay, hợp để trả lời "hệ thống bận".

`Semaphore(1)` trông giống khóa, nhưng khác một điểm: nó **không có chủ**. Luồng nào cũng `release()` được, kể cả luồng chưa từng `acquire()`, và số thẻ sẽ tăng vượt mức ban đầu.

![Mười xe, ba thẻ: xe có thẻ vào bãi, xe khác chờ ngoài cổng, xe ra thì trả thẻ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/08-semaphore.png)

---

## 6. Chọn công cụ nào?

| Tình huống | Công cụ |
| :--- | :--- |
| Bộ nhớ đệm, đếm theo tên, bảng tra dùng chung | `ConcurrentHashMap` |
| Danh sách ít đổi, đọc liên tục | `CopyOnWriteArrayList` |
| Giao việc từ luồng này sang luồng khác | `BlockingQueue` |
| Đếm một con số | `AtomicInteger`, `LongAdder` ([bài 3](./03-volatile-and-atomic.md)) |
| Chờ N việc xong rồi đi tiếp, một lần | `CountDownLatch`, hoặc `invokeAll`, `allOf` |
| Nhiều luồng đi theo từng vòng | `CyclicBarrier` |
| Tối đa N luồng cùng làm một việc | `Semaphore` |
| Sửa vài biến liên quan với nhau | `synchronized` hoặc `Lock` |

```mermaid
flowchart TD
    A[Nhiều luồng dùng chung] --> B{Chung cái gì?}
    B -->|Bảng tra theo khóa| C[ConcurrentHashMap]
    B -->|Hàng việc| D[BlockingQueue]
    B -->|Danh sách ít sửa| E[CopyOnWriteArrayList]
    B -->|Một con số| F[Atomic hoặc LongAdder]
    A --> G{Cần chờ hay giới hạn?}
    G -->|Chờ một lần| H[CountDownLatch]
    G -->|Chờ từng vòng| I[CyclicBarrier]
    G -->|Giới hạn số người| K[Semaphore]
```

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Bên trong ConcurrentHashMap

- **Java 7**: chia map thành nhiều **đoạn** (segment), mặc định 16, mỗi đoạn một khóa.
- **Từ Java 8**: bỏ đoạn. Ngăn đang trống thì đặt phần tử vào bằng [CAS](./03-volatile-and-atomic.md), không cần khóa. Ngăn đã có phần tử thì `synchronized` trên **phần tử đầu tiên của ngăn đó**. Ngăn quá dài thì thành cây, như `HashMap`.
- Đọc (`get`) không khóa, nhờ các ô được đọc theo kiểu `volatile`.

### 7.2. Vì sao không cho null?

`map.get(k)` trả về `null` nghĩa là "không có key" hay "có, giá trị là null"? Với `HashMap` thì gọi thêm `containsKey` là biết. Với nhiều luồng, giữa hai lời gọi có người chen vào, nên không bao giờ biết chắc. Vì vậy cấm luôn cả key lẫn value `null`.

### 7.3. size() có chính xác không?

Khi không ai đang ghi thì chính xác. Khi đang có người ghi thì chỉ là con số **gần đúng tại một lúc nào đó**, vì đếm xong thì nó đã đổi rồi. Đừng viết `if (map.size() < 100) map.put(...)` để giới hạn số lượng.

### 7.4. Duyệt có bị lỗi không?

Không. Bộ duyệt của `ConcurrentHashMap` **không bao giờ** ném `ConcurrentModificationException`. Đổi lại, phần tử thêm vào lúc đang duyệt thì có thể thấy, có thể không. Người ta gọi là **weakly consistent**.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. putIfAbsent trả về gì?

```java
import java.util.concurrent.ConcurrentHashMap;

public class Main {
    public static void main(String[] args) {
        ConcurrentHashMap<String, Integer> m = new ConcurrentHashMap<>();
        System.out.println(m.putIfAbsent("a", 1));
        System.out.println(m.putIfAbsent("a", 2));
        System.out.println(m.computeIfAbsent("b", k -> 3));
        System.out.println(m.merge("a", 10, Integer::sum) + " " + m);
    }
}
```

**Kết quả:**

```text
null
1
3
11 {a=11, b=3}
```

`putIfAbsent` trả về giá trị **cũ**, nên lần đầu là `null`. `computeIfAbsent` trả về giá trị **đang có sau khi gọi**. Hai cái rất hay bị nhầm.

### 8.2. Đếm lùi quá số

```java
import java.util.concurrent.CountDownLatch;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        CountDownLatch latch = new CountDownLatch(1);
        latch.countDown();
        latch.countDown();
        System.out.println(latch.getCount());
        latch.await();
        System.out.println("passed");
    }
}
```

**Kết quả:**

```text
0
passed
```

Về 0 thì dừng ở 0, và mọi `await()` sau đó đi qua ngay.

### 8.3. Trả thẻ mà chưa lấy

```java
import java.util.concurrent.Semaphore;

public class Main {
    public static void main(String[] args) {
        Semaphore s = new Semaphore(2);
        s.release();
        System.out.println(s.availablePermits());
    }
}
```

**Kết quả:**

```text
3
```

Số thẻ tăng lên **3**. Viết `acquire()` bên trong `try`, rồi `release()` trong `finally`, thì khi `acquire()` bị ngắt bạn vẫn trả một tấm thẻ mình chưa từng lấy. Vì vậy `acquire()` phải đứng **trước** `try`, giống `lock()`.

---

## 9. Ví dụ tổng hợp: thu thập trang web

Bắt đầu từ một trang, đi theo mọi liên kết, **không vào trang nào hai lần**, tối đa **2** cuộc gọi mạng cùng lúc, và biết lúc nào thì đi hết.

```java
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.TreeMap;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Semaphore;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

class Crawler {
    private final Map<String, List<String>> web;                              // giả lập Internet
    private final Set<String> seen = ConcurrentHashMap.newKeySet();
    private final Map<Integer, Integer> pagesByDepth = new ConcurrentHashMap<>();
    private final Semaphore network = new Semaphore(2);
    private final AtomicInteger pending = new AtomicInteger();                // số trang chưa xử lý xong
    private final CountDownLatch done = new CountDownLatch(1);
    private final AtomicInteger downloads = new AtomicInteger();
    private final ExecutorService pool = Executors.newFixedThreadPool(4);

    Crawler(Map<String, List<String>> web) {
        this.web = web;
    }

    private void visit(String url, int depth) {
        if (!seen.add(url)) {                                                 // add trả về false: đã có người nhận
            return;
        }
        pending.incrementAndGet();
        pool.submit(() -> {
            try {
                for (String link : download(url)) {
                    visit(link, depth + 1);
                }
                pagesByDepth.merge(depth, 1, Integer::sum);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            } finally {
                if (pending.decrementAndGet() == 0) {
                    done.countDown();                                         // trang cuối cùng tắt đèn
                }
            }
        });
    }

    private List<String> download(String url) throws InterruptedException {
        network.acquire();
        try {
            downloads.incrementAndGet();
            Thread.sleep(20);
            return web.getOrDefault(url, List.of());
        } finally {
            network.release();
        }
    }

    void crawl(String start) throws InterruptedException {
        visit(start, 0);
        System.out.println("finished in time: " + done.await(5, TimeUnit.SECONDS));
        pool.shutdown();
        System.out.println("pages " + seen.size() + ", downloads " + downloads.get());
        System.out.println("total by depth " + pagesByDepth.values().stream().mapToInt(Integer::intValue).sum()
                + ", at depth 0: " + new TreeMap<>(pagesByDepth).firstEntry().getValue());
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        new Crawler(Map.of(
                "home", List.of("news", "shop", "about"),
                "news", List.of("home", "post1", "post2"),
                "shop", List.of("home", "cart"),
                "post1", List.of("post2", "news"),
                "post2", List.of("post1"))).crawl("home");
    }
}
```

**Kết quả:**

```text
finished in time: true
pages 7, downloads 7
total by depth 7, at depth 0: 1
```

Ba chi tiết đáng học:

- `if (!seen.add(url))` gộp "xem đã có chưa" và "ghi vào" thành **một** bước. Viết `if (!seen.contains(url)) seen.add(url)` thì hai luồng có thể cùng vào một trang.
- `pending` được tăng **trước khi** giao việc, và các trang con được tăng trước khi trang cha giảm. Nhờ vậy nó không bao giờ chạm 0 giữa chừng.
- Số trang theo từng tầng có thể khác nhau giữa các lần chạy (`post2` có thể được tìm thấy qua đường dài hơn), nên đoạn code chỉ in những con số luôn đúng.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `HashMap`, `ArrayList` cho nhiều luồng ghi | Mất dữ liệu trong im lặng |
| 2 | `get` rồi `put` trên `ConcurrentHashMap` | Vẫn mất cập nhật. Dùng `merge`, `compute` |
| 3 | `containsKey` rồi `put` | Hai luồng cùng vào. Dùng `putIfAbsent`, `computeIfAbsent` |
| 4 | Sửa `ArrayList` nằm **bên trong** một `ConcurrentHashMap` | Map an toàn, danh sách bên trong thì không |
| 5 | Gọi lại chính map đó trong `computeIfAbsent` | `Recursive update` |
| 6 | `CopyOnWriteArrayList` cho danh sách ghi nhiều | Chép mảng liên tục, rất chậm |
| 7 | `countDown()` không nằm trong `finally` | Một việc hỏng là người chờ kẹt mãi |
| 8 | `await()` không có thời hạn | Như trên |
| 9 | `acquire()` nằm trong `try` có `finally release()` | Dư thẻ khi bị ngắt |
| 10 | Dùng `Vector`, `Hashtable` trong code mới | Có lựa chọn tốt hơn cho mọi trường hợp |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - `HashMap`, `ArrayList` **không** dùng chung cho nhiều luồng ghi được, kể cả khi mỗi luồng ghi key khác nhau.
> - **`ConcurrentHashMap`** chỉ khóa ngăn đang ghi, đọc không khóa, không nhận `null`.
> - Từng phương thức an toàn, **chuỗi phương thức thì không**. Dùng `merge`, `putIfAbsent`, `computeIfAbsent`.
> - `CopyOnWriteArrayList`: đọc nhiều, sửa hiếm.
> - `CountDownLatch`: chờ N việc, dùng một lần. `CyclicBarrier`: chờ lẫn nhau, dùng nhiều vòng.
> - `Semaphore`: tối đa N luồng cùng vào.
> - `countDown()` và `release()` luôn nằm trong `finally`.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Sửa ba dòng

```java
class Stats {
    private final Map<String, Integer> visits = new ConcurrentHashMap<>();
    private final Map<String, List<String>> tags = new ConcurrentHashMap<>();

    void visit(String page) {
        visits.put(page, visits.getOrDefault(page, 0) + 1);
    }

    void tag(String page, String tag) {
        if (!tags.containsKey(page)) {
            tags.put(page, new ArrayList<>());
        }
        tags.get(page).add(tag);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`ConcurrentHashMap` có mặt không có nghĩa là đã an toàn. Đếm số bước của mỗi thao tác, rồi nhìn xem cái gì nằm **bên trong** map.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
void visit(String page) {
    visits.merge(page, 1, Integer::sum);
}

void tag(String page, String tag) {
    tags.computeIfAbsent(page, p -> new CopyOnWriteArrayList<>()).add(tag);
}
```

- `getOrDefault` rồi `put` là hai bước.
- `containsKey` rồi `put` là hai bước: luồng thứ hai có thể đè mất danh sách vừa tạo, cùng với thẻ đã thêm vào đó.
- `ArrayList` bên trong map bị nhiều luồng `add`. Ghi nhiều thì thay `CopyOnWriteArrayList` bằng `ConcurrentLinkedQueue`.

</details>

### 12.2. Vừa: Đếm từ bằng nhiều luồng

Đếm số lần xuất hiện của mỗi từ trong nhiều đoạn văn, mỗi đoạn một việc. Rồi in ba từ nhiều nhất, bằng nhau thì theo bảng chữ cái.

**Kết quả cần in ra:**

```text
tea 3000
and 2000
bread 1000
```

<details>
<summary><b>Gợi ý</b></summary>

`ConcurrentHashMap<String, LongAdder>`, dùng `computeIfAbsent(w, k -> new LongAdder()).increment()`. Hoặc `merge` với `Integer`, cũng đúng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Collections;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.LongAdder;

public class Main {
    static Map<String, LongAdder> count(List<String> texts) {
        Map<String, LongAdder> counts = new ConcurrentHashMap<>();
        try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
            for (String text : texts) {
                pool.submit(() -> {
                    for (String w : text.toLowerCase().split("\\W+")) {
                        if (!w.isEmpty()) {
                            counts.computeIfAbsent(w, k -> new LongAdder()).increment();
                        }
                    }
                });
            }
        }
        return counts;
    }

    public static void main(String[] args) {
        List<String> texts = Collections.nCopies(1000, "Tea, coffee and tea. Bread and TEA!");
        count(texts).entrySet().stream()
                .sorted(Comparator.comparing((Map.Entry<String, LongAdder> e) -> -e.getValue().sum())
                        .thenComparing(Map.Entry::getKey))
                .limit(3)
                .forEach(e -> System.out.println(e.getKey() + " " + e.getValue().sum()));
    }
}
```

`LongAdder` ở đây nhanh hơn `merge` khi nhiều luồng cùng đếm một từ phổ biến.

</details>

### 12.3. Khó: Bộ nhớ đệm có hạn sử dụng

Viết `ExpiringCache<K, V>(Function<K, V> loader, long maxAgeMillis)`: `get(key)` trả về giá trị còn hạn, hết hạn thì tải lại. Nhiều luồng cùng hỏi một key thì chỉ tải **một** lần.

**Kết quả cần in ra:**

```text
rate v1, loads 1
rate v2, loads 2
```

<details>
<summary><b>Gợi ý</b></summary>

Cất vào map một `record Entry(V value, long loadedAt)`. `compute(key, (k, old) -> old còn hạn ? old : tải mới)` làm trọn việc "kiểm tra rồi tải" trong một bước. Lấy giờ bằng `System.nanoTime()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.function.Function;

class ExpiringCache<K, V> {
    private record Entry<V>(V value, long loadedAt) { }

    private final ConcurrentHashMap<K, Entry<V>> map = new ConcurrentHashMap<>();
    private final Function<K, V> loader;
    private final long maxAge;

    ExpiringCache(Function<K, V> loader, long maxAgeMillis) {
        this.loader = loader;
        this.maxAge = maxAgeMillis * 1_000_000;
    }

    private boolean fresh(Entry<V> e) {
        return e != null && System.nanoTime() - e.loadedAt() < maxAge;
    }

    V get(K key) {
        Entry<V> e = map.get(key);
        if (fresh(e)) {
            return e.value();                                         // đường nhanh: không khóa
        }
        return map.compute(key, (k, old) ->
                fresh(old) ? old : new Entry<>(loader.apply(k), System.nanoTime())).value();
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger loads = new AtomicInteger();
        ExpiringCache<String, String> cache = new ExpiringCache<>(k -> k + " v" + loads.incrementAndGet(), 200);

        try (ExecutorService pool = Executors.newFixedThreadPool(8)) {
            for (int i = 0; i < 100; i++) {
                pool.submit(() -> cache.get("rate"));
            }
        }
        System.out.println(cache.get("rate") + ", loads " + loads.get());
        Thread.sleep(300);
        System.out.println(cache.get("rate") + ", loads " + loads.get());
    }
}
```

Bên trong `compute` phải **kiểm tra lại** `fresh(old)`: có thể luồng khác vừa tải xong trong lúc ta chờ. Đây là kiểu "kiểm tra hai lần" quen thuộc ở [bài 3](./03-volatile-and-atomic.md). Trong dự án thật hãy dùng thư viện Caffeine, vì nó còn lo chuyện giới hạn số lượng và dọn đồ cũ.

</details>

---

## 13. Câu hỏi ôn tập

### Collection

<details>
<summary><b>Câu 1:</b> Vì sao <code>HashMap</code> không dùng chung cho nhiều luồng ghi được?</summary>

Các luồng dùng chung mảng và biến đếm bên trong, ghi cùng lúc thì mất phần tử hoặc hỏng cấu trúc, kể cả khi key khác nhau.

</details>

<details>
<summary><b>Câu 2:</b> <code>ConcurrentHashMap</code> khác <code>Collections.synchronizedMap</code> thế nào?</summary>

`ConcurrentHashMap` chỉ khóa ngăn đang ghi và đọc không khóa. `synchronizedMap` khóa cả map cho mọi thao tác.

</details>

<details>
<summary><b>Câu 3:</b> <code>put(k, get(k) + 1)</code> trên <code>ConcurrentHashMap</code> có đúng không?</summary>

Không, vì là nhiều bước. Dùng `merge(k, 1, Integer::sum)`. Từng lời gọi thì an toàn, nhưng giữa `get` và `put` luồng khác kịp chen vào. `merge` làm trọn trong một bước.

</details>

<details>
<summary><b>Câu 4:</b> <code>putIfAbsent</code> trả về gì?</summary>

Giá trị đang có từ trước, hoặc `null` nếu chưa có. Nhận về `null` nghĩa là bạn chính là người vừa đặt vào. Đây là cách biết mình có phải người đầu tiên không.

</details>

<details>
<summary><b>Câu 5:</b> <code>computeIfAbsent</code> hơn <code>putIfAbsent</code> ở đâu?</summary>

Chỉ tạo giá trị khi thật sự cần, và trả về giá trị đang dùng.

</details>

<details>
<summary><b>Câu 6:</b> Nhiều luồng cùng <code>computeIfAbsent</code> một key thì hàm chạy mấy lần?</summary>

Một lần. Các luồng khác chờ rồi dùng kết quả đó. Điều này chỉ đúng với `ConcurrentHashMap`. Với `HashMap` thì hàm có thể chạy nhiều lần, và map còn có thể hỏng.

</details>

<details>
<summary><b>Câu 7:</b> Trong hàm của <code>computeIfAbsent</code> không được làm gì?</summary>

Không sửa chính map đó, và không làm việc quá lâu. Trong lúc hàm chạy, ngăn đó đang bị khóa. Sửa chính map đó thì có thể bị `IllegalStateException: Recursive update` hoặc kẹt.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao <code>ConcurrentHashMap</code> không cho <code>null</code>?</summary>

Vì `get` trả về `null` sẽ không phân biệt được không có key với giá trị `null`, mà kiểm tra thêm thì có luồng khác chen vào.

</details>

<details>
<summary><b>Câu 9:</b> <code>ConcurrentHashMap</code> từ Java 8 khóa cái gì khi ghi?</summary>

Ngăn trống thì dùng CAS, ngăn có phần tử thì khóa phần tử đầu của ngăn đó.

</details>

<details>
<summary><b>Câu 10:</b> <code>size()</code> của <code>ConcurrentHashMap</code> có đáng tin không?</summary>

Chỉ chính xác khi không có ai đang ghi. Dùng để hiển thị hay theo dõi thì được. Đừng viết `if (map.size() < 100) map.put(...)` để giới hạn số phần tử.

</details>

<details>
<summary><b>Câu 11:</b> Duyệt <code>ConcurrentHashMap</code> trong khi luồng khác sửa thì sao?</summary>

Không ném lỗi. Có thể thấy hoặc không thấy những thay đổi mới.

</details>

<details>
<summary><b>Câu 12:</b> Map an toàn chứa <code>ArrayList</code> bên trong thì <code>ArrayList</code> có an toàn không?</summary>

Không. Phải dùng danh sách an toàn, hoặc khóa riêng. Ví dụ `map.computeIfAbsent(k, x -> new CopyOnWriteArrayList<>()).add(v)`, hoặc sửa danh sách ngay bên trong `compute`.

</details>

### List và Set

<details>
<summary><b>Câu 13:</b> <code>CopyOnWriteArrayList</code> hoạt động thế nào?</summary>

Mỗi lần sửa thì chép mảng ra bản mới. Người đang đọc vẫn đọc bản cũ.

</details>

<details>
<summary><b>Câu 14:</b> Khi nào nên dùng <code>CopyOnWriteArrayList</code>?</summary>

Khi đọc rất nhiều, sửa rất hiếm và danh sách ngắn. Ví dụ danh sách người đăng ký nhận thông báo. Danh sách 10.000 phần tử mà cứ thêm liên tục thì mỗi lần thêm là chép 10.000 ô.

</details>

<details>
<summary><b>Câu 15:</b> Tạo một <code>Set</code> an toàn cho nhiều luồng thế nào?</summary>

`ConcurrentHashMap.newKeySet()`. Kết quả là một `Set` dùng đủ `add`, `contains`, `remove`. Tương tự `Collections.newSetFromMap(new ConcurrentHashMap<>())` ở code cũ.

</details>

<details>
<summary><b>Câu 16:</b> Bản nhiều luồng của <code>TreeMap</code> là gì?</summary>

`ConcurrentSkipListMap`. Nó giữ khóa theo thứ tự, có đủ `firstKey`, `ceilingKey`, và nhiều luồng dùng chung được. Bản `Set` là `ConcurrentSkipListSet`.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao không dùng <code>Vector</code> và <code>Hashtable</code> nữa?</summary>

Chúng khóa cả đối tượng cho mọi thao tác nên chậm, và đã có những lớp tốt hơn.

</details>

### Chờ nhau

<details>
<summary><b>Câu 18:</b> <code>CountDownLatch</code> dùng để làm gì?</summary>

Cho một hoặc nhiều luồng chờ tới khi đủ N sự kiện xảy ra. Bên làm gọi `countDown()`, bên chờ gọi `await()`. Nên dùng bản có hạn `await(10, SECONDS)` để không chờ mãi.

</details>

<details>
<summary><b>Câu 19:</b> <code>CountDownLatch</code> có dùng lại được không?</summary>

Không. Về 0 rồi thì mọi `await()` đi qua ngay. Cần nhiều vòng thì dùng `CyclicBarrier`, hoặc tạo một latch mới cho mỗi vòng.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao <code>countDown()</code> nên nằm trong <code>finally</code>?</summary>

Để việc bị lỗi vẫn đếm lùi, không làm người chờ kẹt mãi. Chỉ cần một việc ném exception trước khi đếm là con số không bao giờ về 0.

</details>

<details>
<summary><b>Câu 21:</b> <code>CountDownLatch</code> khác <code>join</code> thế nào?</summary>

`join` chờ luồng kết thúc. Latch chờ một sự kiện, dùng được với đội luồng.

</details>

<details>
<summary><b>Câu 22:</b> <code>CyclicBarrier</code> dùng khi nào?</summary>

Khi một nhóm luồng phải chờ lẫn nhau ở cuối mỗi vòng rồi mới sang vòng sau.

</details>

<details>
<summary><b>Câu 23:</b> Khác nhau chính giữa <code>CyclicBarrier</code> và <code>CountDownLatch</code>?</summary>

Barrier là các luồng chờ lẫn nhau và dùng lại được. Latch là chờ sự kiện và dùng một lần.

</details>

<details>
<summary><b>Câu 24:</b> Làm sao cho nhiều luồng xuất phát cùng lúc?</summary>

Cho chúng `await()` trên một `CountDownLatch(1)`, rồi gọi `countDown()`.

</details>

### Giới hạn

<details>
<summary><b>Câu 25:</b> <code>Semaphore</code> dùng để làm gì?</summary>

Giới hạn số luồng cùng dùng một tài nguyên. Giống bãi xe có N thẻ: vào lấy thẻ, ra trả thẻ, hết thẻ thì chờ ở cổng.

</details>

<details>
<summary><b>Câu 26:</b> <code>Semaphore(1)</code> khác khóa ở điểm nào?</summary>

Nó không có chủ: luồng nào cũng `release()` được, và không vào lại được như khóa.

</details>

<details>
<summary><b>Câu 27:</b> <code>release()</code> khi chưa <code>acquire()</code> thì sao?</summary>

Số thẻ tăng vượt mức ban đầu. Nó không kiểm tra bạn có thẻ hay không. Vì vậy phải gọi `acquire()` **trước** khối `try`, và `release()` trong `finally`.

</details>

<details>
<summary><b>Câu 28:</b> <code>tryAcquire()</code> dùng khi nào?</summary>

Khi không muốn chờ, hết chỗ thì trả lời ngay là đang bận. Ví dụ trả về mã 503 "hệ thống đang bận" ngay lập tức, tốt hơn là để khách chờ rồi hết giờ.

</details>

### Tình huống

<details>
<summary><b>Câu 29:</b> API bên ngoài chỉ cho 5 cuộc gọi cùng lúc thì dùng gì?</summary>

`Semaphore(5)`. `acquire()` trước khi gọi, `release()` trong `finally`. Chạy nhiều máy chủ thì mỗi máy một `Semaphore` riêng, phải chia hạn mức hoặc dùng Redis.

</details>

<details>
<summary><b>Câu 30:</b> Kiểm tra "đã xử lý chưa" cho nhiều luồng bằng một bước thế nào?</summary>

`if (set.add(x))` với một set an toàn: `add` trả về `true` chỉ cho luồng đầu tiên.

</details>

---

| [« Bài 7: CompletableFuture](./07-completable-future.md) | [Về đầu trang](#bài-8-collection-nhiều-luồng-và-công-cụ-phối-hợp-concurrent-utilities) | [Bài 9: Virtual thread »](./09-virtual-threads.md) |
| :--- | :---: | ---: |
