# Bài 1: Tranh chấp dữ liệu (Race Condition)

> **System Design · Bài 1**
>
> Cửa hàng có 100 đôi giày, nhưng bán ra 200 đơn. Code không báo lỗi nào, chạy thử trên máy thì đúng, lên hệ thống thật thì sai. Thủ phạm là **race condition**. Bài này đi theo một cửa hàng lớn dần: từ một server, tới nhiều server, tới có cache và hàng đợi. Mỗi lần hệ thống lớn thêm, lỗi cũ lại quay về ở một chỗ mới, và cách sửa của tầng trước không còn đủ.

**Sau bài này bạn sẽ nắm được:**

- [x] Nhận ra race condition khi đọc code, trước khi nó xảy ra
- [x] Sửa được race trong một server bằng `synchronized` và `AtomicInteger`
- [x] Giải thích vì sao thêm server thứ hai thì `synchronized` hết tác dụng
- [x] Biết để database làm trọng tài, bằng một câu lệnh
- [x] Hiểu khóa phân tán với Redis, và ba cái bẫy của nó
- [x] Xử lý race giữa cache và database, và chuyện bấm nút hai lần
- [x] Trình bày một thiết kế flash sale khi phỏng vấn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Race condition))
    Nguyên nhân
      Đọc rồi ghi
      Kiểm tra rồi làm
    Một server
      synchronized
      Atomic
    Nhiều server
      Database làm trọng tài
      Khóa phân tán
      Hàng đợi
    Chỗ khác
      Cache
      Bấm hai lần
    Thiết kế
      Flash sale
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Với mỗi đoạn code, hãy đóng vai **kẻ phá đám**: "nếu tôi dừng người này đúng ở dòng này, rồi cho người khác chạy vào thì sao?".
> 2. Khi dạy, gọi hai bạn lên bảng, mỗi bạn cầm một tờ giấy ghi ba bước *đọc, tính, ghi*. Cả lớp ra lệnh ai được đi bước nào. Lớp sẽ tự tìm ra cách làm mất dữ liệu.
> 3. Luôn hỏi "**có mấy server?**" trước khi chọn cách sửa. Câu hỏi này loại ngay một nửa số đáp án sai.

> [!NOTE]
> **Kiến thức cần có trước:** Java cơ bản ([bài nhập môn](../java-core/basics/01-java-basics.md)), biết `UPDATE` và `COMMIT` ([bài SQL số 8](../database/sql/08-transactions.md), mục 1 đến 4). Chưa biết gì về luồng (thread) hay Redis cũng không sao, bài sẽ giải thích.
>
> **Môi trường:** mọi thí nghiệm trong bài đã chạy thật trên JDK 21, MySQL 8.0, Redis 7.0. Race condition vốn là may rủi, nên **con số trên máy bạn sẽ khác**, và mỗi lần chạy mỗi khác. Hãy nhìn xem nó đúng hay sai, đừng so từng con số.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Race condition là gì?](#1-race-condition-là-gì)
2. [Một server, nhiều luồng](#2-một-server-nhiều-luồng)
3. [Thêm server thứ hai](#3-thêm-server-thứ-hai)
4. [Để database làm trọng tài](#4-để-database-làm-trọng-tài)
5. [Khóa phân tán với Redis](#5-khóa-phân-tán-với-redis)
6. [Đừng tranh nữa: xếp hàng](#6-đừng-tranh-nữa-xếp-hàng)
7. [Race giữa cache và database](#7-race-giữa-cache-và-database)
8. [Làm hai lần: idempotency](#8-làm-hai-lần-idempotency)
9. [Chọn cách nào?](#9-chọn-cách-nào)
10. [Tìm ra và phòng ngừa](#10-tìm-ra-và-phòng-ngừa)
11. [Ví dụ tổng hợp: thiết kế flash sale](#11-ví-dụ-tổng-hợp-thiết-kế-flash-sale)
12. [Đoán kết quả](#12-đoán-kết-quả)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An và Bình ở chung nhà, chung một tủ lạnh. Quy ước: **thấy hết sữa thì đi mua**.

- 17:00, An mở tủ lạnh, hết sữa. An đi siêu thị.
- 17:05, Bình về nhà, mở tủ lạnh, vẫn hết sữa. Bình cũng đi siêu thị.
- 17:30, hai hộp sữa nằm trong tủ. Thừa một hộp.

Không ai làm sai quy ước. Lỗi nằm ở **khoảng thời gian giữa lúc nhìn và lúc làm xong**: trong khoảng đó, điều Bình nhìn thấy đã cũ mà Bình không biết.

Họ nghĩ ra cách: ai đi mua thì dán **tờ giấy** "đang đi mua" lên tủ, người sau thấy giấy thì thôi. Đó là một chiếc **khóa**. Nhưng rồi lại nảy ra chuyện mới:

- Nhà có **hai tủ lạnh**, mỗi người nhìn một cái. Tờ giấy dán ở tủ này, người nhìn tủ kia không thấy.
- An dán giấy xong thì **kẹt ở ngoài đường tới khuya**. Không ai dám đi mua, cả nhà nhịn sữa.

Ba chuyện này chính là ba phần lớn của bài: khóa trong một server, nhiều server, và khóa có hạn dùng.

![An thấy hết sữa đi mua, Bình về sau cũng thấy hết sữa và đi mua, cuối cùng thừa một hộp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-story.png)

### System design là gì?

**System design** (thiết kế hệ thống) là trả lời câu hỏi: *cần những phần nào, chúng nói chuyện với nhau ra sao, để hệ thống vẫn chạy đúng và chạy nhanh khi có rất nhiều người dùng?* Bài học OOP dạy cách sắp xếp code trong **một** chương trình. System design sắp xếp **nhiều** chương trình.

Vài phần sẽ gặp trong bài, xem hình trước cho quen mặt:

![Khách hàng đi qua bộ chia tải tới hai server, hai server dùng chung một Redis, một MySQL và một hàng đợi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-parts.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Race condition** | Kết quả đúng hay sai tùy ai chạy nhanh hơn | Hai người cùng đi mua sữa |
| **Luồng (thread)** | Một dòng công việc đang chạy trong chương trình | Một nhân viên trong cửa hàng |
| **Server** | Một máy, hoặc một chương trình, phục vụ yêu cầu | Một chi nhánh cửa hàng |
| **Bộ chia tải (load balancer)** | Chia khách về các server | Người đứng cửa chỉ khách vào quầy nào |
| **Vùng nguy hiểm (critical section)** | Đoạn code mỗi lúc chỉ được một người chạy | Phòng thử đồ |
| **Khóa (lock)** | Cách bắt người sau phải chờ | Chốt cửa phòng thử đồ |
| **Nguyên tử (atomic)** | Làm liền một mạch, không ai chen vào giữa được | Quẹt thẻ: hoặc xong, hoặc chưa |
| **Cache** | Bản sao để đọc cho nhanh | Tờ giá dán ở cửa, giá thật nằm trong sổ |
| **Redis** | Kho dữ liệu nằm trong bộ nhớ, rất nhanh, dùng chung cho nhiều server | Tấm bảng trắng ai cũng nhìn thấy |
| **Hàng đợi (queue)** | Chỗ để việc chờ được làm lần lượt | Khay phiếu gọi món trong bếp |
| **Idempotent** | Làm nhiều lần vẫn như làm một lần | Bấm nút thang máy năm lần, thang vẫn tới một lần |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1 đến 2.3, 3.1 đến 3.3, 4 | Hiểu race là gì, và sửa đúng trong phần lớn dự án |
| **Lần hai** | 2.4, 2.5, 3.4, 7, 8, 9, 12 | Tránh được những cái bẫy hay gặp |
| **Khi ôn phỏng vấn** | 5, 6, 10, 11 | Khóa phân tán, hàng đợi, thiết kế flash sale |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Race condition là gì?

### 1.1. Nhiều người cùng làm một lúc

Từ trước tới giờ, chương trình của bạn có **một** luồng: chạy từ trên xuống, xong dòng này mới tới dòng kia. Một server thật thì phục vụ hàng trăm khách cùng lúc, nên có nhiều luồng, giống cửa hàng có nhiều nhân viên.

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread an = new Thread(() -> System.out.println("An is working"));
        Thread binh = new Thread(() -> System.out.println("Binh is working"));

        an.start();                 // bắt đầu làm, main không đứng chờ
        binh.start();

        an.join();                  // main chờ An làm xong
        binh.join();
        System.out.println("Everyone is done");
    }
}
```

**Kết quả:**

```text
An is working
Binh is working
Everyone is done
```

- `new Thread(việc)` thuê một người, `start()` bảo người đó bắt đầu, `join()` là chờ người đó xong.
- Hai dòng đầu có thể **đổi chỗ cho nhau**, vì không ai quy định An xong trước Bình. Dòng cuối thì luôn ở cuối, nhờ `join()`.

Trong Spring Boot bạn không tự tạo luồng, nhưng **mỗi yêu cầu của khách chạy trên một luồng riêng**. Vì vậy code trong service luôn có thể bị nhiều người chạy cùng lúc.

### 1.2. count++ không phải là một bước

Hai người, mỗi người đếm 100.000 lần vào cùng một biến. Kết quả phải là 200.000:

```java
public class Main {
    static int count;

    public static void main(String[] args) throws InterruptedException {
        Runnable work = () -> {
            for (int i = 0; i < 100_000; i++) {
                count++;
            }
        };
        Thread a = new Thread(work);
        Thread b = new Thread(work);
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println(count);
    }
}
```

**Kết quả của mười lần chạy trên máy mình:**

```text
108097  200000  156349  114194  150054
136230  200000  141262  164935  200000
```

Bảy lần thiếu, ba lần đúng. Không có thông báo lỗi nào. Ba lần đúng mới là phần đáng sợ: nếu bạn chỉ chạy thử một lần và gặp đúng lần đó, bạn sẽ tin là code không có vấn đề gì.

`count++` trông như một việc, nhưng máy làm **ba** việc: đọc số cũ, cộng 1, ghi số mới. Nếu hai người xen vào nhau:

![Hai luồng cùng đọc 5, cùng tính ra 6, cùng ghi 6, nên hai lần đếm chỉ tăng một](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-three-steps.png)

Hai lần đếm mà số chỉ tăng 1. Lần đếm của A **bị ghi đè**, nên lỗi này có tên là **lost update** (mất cập nhật).

> [!IMPORTANT]
> **Race condition** là khi kết quả phụ thuộc vào thứ tự chạy tình cờ của nhiều người, và có ít nhất một thứ tự cho ra kết quả **sai**.

### 1.3. Hai khuôn mẫu cần nhớ

Gần như mọi race condition trong thực tế rơi vào một trong hai khuôn:

| Khuôn | Hình dạng | Ví dụ | Hậu quả |
| :--- | :--- | :--- | :--- |
| **Đọc, sửa, ghi** (read-modify-write) | Đọc số cũ, tính số mới, ghi đè | `count++`, `balance = balance - 100` | Mất cập nhật của người khác |
| **Kiểm tra rồi làm** (check-then-act) | Nếu điều kiện đúng thì làm | Còn hàng thì bán, chưa có email thì tạo tài khoản | Làm hai lần, vượt giới hạn |

![Khuôn đọc sửa ghi và khuôn kiểm tra rồi làm, ở giữa đều có một khe hở](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-two-patterns.png)

Cả hai có chung một điểm: **khe hở** giữa lúc nhìn và lúc làm. Mọi cách sửa trong bài đều là một trong ba ý:

1. **Đóng khe hở:** gộp nhìn và làm thành một bước nguyên tử.
2. **Canh khe hở:** dùng khóa, mỗi lúc một người.
3. **Đừng để nhiều người cùng vào:** đưa việc cho một người làm lần lượt.

### 1.4. Khi nào mới có race?

Phải đủ **cả ba** điều kiện. Bỏ được một là hết lỗi:

| Điều kiện | Bỏ đi bằng cách |
| :--- | :--- |
| Dữ liệu **dùng chung** | Mỗi yêu cầu dùng biến riêng (biến cục bộ trong hàm) |
| Có người **ghi** | Dùng đối tượng bất biến, như `record` |
| Chạy **cùng lúc**, không có phối hợp | Khóa, thao tác nguyên tử, hoặc xếp hàng |

> [!TIP]
> Trong Spring, service là **một đối tượng dùng chung cho mọi yêu cầu**. Một thuộc tính như `private int count;` trong service là dữ liệu dùng chung. Biến cục bộ trong phương thức thì không, mỗi luồng có một bản riêng trên stack ([bài OOP số 1, mục 4](../java-core/oop/01-class-and-object.md#4-bộ-nhớ-dữ-liệu-được-lưu-ở-đâu)).

---

## 2. Một server, nhiều luồng

### 2.1. Cửa hàng bán lố

Cửa hàng có 10 đôi giày, 200 khách bấm mua cùng lúc. Code đọc rất hợp lý: còn hàng thì trừ đi một.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

class Shop {
    private int stock = 10;

    boolean buy() {
        if (stock > 0) {            // 1. nhìn
            pause();                // giả lập thời gian xử lý: gọi API, ghi log...
            stock--;                // 2. làm
            return true;
        }
        return false;
    }

    int getStock() {
        return stock;
    }

    static void pause() {
        try {
            Thread.sleep(1);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Shop shop = new Shop();
        AtomicInteger sold = new AtomicInteger();

        ExecutorService staff = Executors.newFixedThreadPool(20);     // 20 nhân viên
        for (int i = 0; i < 200; i++) {                               // 200 khách
            staff.submit(() -> {
                if (shop.buy()) {
                    sold.incrementAndGet();
                }
            });
        }
        staff.shutdown();
        staff.awaitTermination(10, TimeUnit.SECONDS);

        System.out.println("Sold: " + sold);
        System.out.println("Stock: " + shop.getStock());
    }
}
```

**Kết quả:**

```text
Sold: 16
Stock: -6
```

`Executors.newFixedThreadPool(20)` là thuê sẵn 20 nhân viên, việc nào tới thì người rảnh nhận. Đây là cách server thật làm việc, thay vì thuê người mới cho từng khách.

Bán nhiều hơn 10 đôi. Nhiều nhân viên cùng thấy còn 1 đôi, và ai cũng tin là đôi đó của khách mình.

### 2.2. synchronized: chốt cửa phòng thử đồ

`synchronized` bảo Java: đoạn này mỗi lúc chỉ **một** người được vào, người khác đứng chờ ngoài cửa. Chỉ cần thêm một chữ vào `buy()`:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

class Shop {
    private int stock = 10;

    synchronized boolean buy() {        // khóa cả nhìn lẫn làm
        if (stock > 0) {
            stock--;
            return true;
        }
        return false;
    }

    synchronized int getStock() {
        return stock;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Shop shop = new Shop();
        AtomicInteger sold = new AtomicInteger();

        ExecutorService staff = Executors.newFixedThreadPool(20);
        for (int i = 0; i < 200; i++) {
            staff.submit(() -> {
                if (shop.buy()) {
                    sold.incrementAndGet();
                }
            });
        }
        staff.shutdown();
        staff.awaitTermination(10, TimeUnit.SECONDS);

        System.out.println("Sold: " + sold);
        System.out.println("Stock: " + shop.getStock());
    }
}
```

**Kết quả:**

```text
Sold: 10
Stock: 0
```

Ba điều phải nhớ:

- **Khóa phải trùm cả nhìn lẫn làm.** Chỉ khóa phần trừ kho thì khe hở vẫn còn.
- **Mọi nơi đụng tới `stock` phải dùng cùng một khóa.** `synchronized` trên phương thức khóa bằng chính đối tượng `shop`. Có một chỗ quên khóa là cả hệ thống khóa vô nghĩa, như phòng thử đồ có cửa sau.
- **Đừng làm việc chậm trong lúc giữ khóa**, như gọi API hay gửi email. Mọi người khác đang đứng chờ.

Khi cần linh hoạt hơn, ví dụ "chờ tối đa 1 giây, không được thì báo bận", dùng `ReentrantLock` với `tryLock(1, TimeUnit.SECONDS)`. Ý tưởng thì vẫn vậy.

### 2.3. AtomicInteger: không khóa, thử lại nếu lỡ

`AtomicInteger` là một con số biết tự bảo vệ. `incrementAndGet()` làm ba việc đọc, cộng, ghi **liền một mạch**, không ai chen vào giữa được. Bên trong nó dùng một lệnh của CPU tên là **CAS** (compare-and-set, so rồi mới ghi):

> "Nếu số đang là **5** thì ghi **6**. Không còn là 5 nữa thì đừng ghi gì, báo lại cho tôi."

![CAS: A ghi 6 thành công vì số vẫn là 5, B thất bại vì số đã là 6 nên đọc lại rồi thử lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-cas.png)

Người thua không ghi đè, mà **đọc lại rồi thử lại**. Viết lại cửa hàng theo cách này:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

class Shop {
    private final AtomicInteger stock = new AtomicInteger(10);

    boolean buy() {
        while (true) {
            int current = stock.get();
            if (current <= 0) {
                return false;
            }
            if (stock.compareAndSet(current, current - 1)) {   // vẫn là current thì mới trừ
                return true;
            }
            // có người vừa đổi, quay lại đọc số mới
        }
    }

    int getStock() {
        return stock.get();
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Shop shop = new Shop();
        AtomicInteger sold = new AtomicInteger();

        ExecutorService staff = Executors.newFixedThreadPool(20);
        for (int i = 0; i < 200; i++) {
            staff.submit(() -> {
                if (shop.buy()) {
                    sold.incrementAndGet();
                }
            });
        }
        staff.shutdown();
        staff.awaitTermination(10, TimeUnit.SECONDS);

        System.out.println("Sold: " + sold);
        System.out.println("Stock: " + shop.getStock());
    }
}
```

**Kết quả:**

```text
Sold: 10
Stock: 0
```

Hãy nhớ khuôn "**so rồi mới ghi, thua thì thử lại**". Lát nữa bạn sẽ gặp lại y hệt trong database, dưới cái tên optimistic lock.

### 2.4. Bẫy: ghép hai thao tác an toàn vẫn không an toàn

Nhiều người đổi `int` thành `AtomicInteger`, đổi `HashMap` thành `ConcurrentHashMap` rồi yên tâm. Xem thử:

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class Main {
    static void runTwice(Runnable work) throws InterruptedException {
        Thread a = new Thread(work);
        Thread b = new Thread(work);
        a.start();
        b.start();
        a.join();
        b.join();
    }

    public static void main(String[] args) throws InterruptedException {
        Map<String, Integer> views = new ConcurrentHashMap<>();
        views.put("home", 0);
        views.put("cart", 0);

        runTwice(() -> {
            for (int i = 0; i < 100_000; i++) {
                views.put("home", views.get("home") + 1);       // hai thao tác
            }
        });
        runTwice(() -> {
            for (int i = 0; i < 100_000; i++) {
                views.merge("cart", 1, Integer::sum);           // một thao tác
            }
        });

        System.out.println("get then put: " + views.get("home"));
        System.out.println("merge:        " + views.get("cart"));
    }
}
```

**Kết quả:**

```text
get then put: 131481
merge:        200000
```

`get` an toàn, `put` cũng an toàn, nhưng **giữa** hai lệnh vẫn có khe hở. Lớp an toàn chỉ bảo đảm cho **từng phương thức**. Vì vậy hãy tìm một phương thức làm trọn cả việc:

| Đừng viết | Hãy viết |
| :--- | :--- |
| `map.put(k, map.get(k) + 1)` | `map.merge(k, 1, Integer::sum)` |
| `if (!map.containsKey(k)) map.put(k, v)` | `map.putIfAbsent(k, v)` |
| `if (stock.get() > 0) stock.decrementAndGet()` | Vòng lặp `compareAndSet` ở mục 2.3 |

### 2.5. Bẫy: volatile không cứu được count++

Từ khóa `volatile` bảo đảm người này ghi thì người khác **nhìn thấy ngay** bản mới nhất. Nó giải quyết chuyện nhìn thấy, không giải quyết chuyện chen vào giữa:

```java
public class Main {
    static volatile int count;

    public static void main(String[] args) throws InterruptedException {
        Runnable work = () -> {
            for (int i = 0; i < 100_000; i++) {
                count++;
            }
        };
        Thread a = new Thread(work);
        Thread b = new Thread(work);
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println(count == 200_000 ? "Correct" : "Wrong");
    }
}
```

**Kết quả:**

```text
Wrong
```

`volatile` hợp với một lá cờ kiểu `volatile boolean stopped`, khi một người ghi và những người khác chỉ đọc.

### 2.6. So sánh nhanh

| Cách | Hợp khi | Lưu ý |
| :--- | :--- | :--- |
| `synchronized` | Cần sửa nhiều biến cùng lúc | Dễ dùng nhất, giữ khóa thật ngắn |
| `ReentrantLock` | Cần chờ có giới hạn | Nhớ `unlock()` trong `finally` |
| `AtomicInteger` | Chỉ một con số | Tranh nhau quá đông thì thử lại nhiều |
| `ConcurrentHashMap` | Một bảng tra dùng chung | Dùng `merge`, `putIfAbsent`, `computeIfAbsent` |

> [!WARNING]
> Khóa cũng mang theo một căn bệnh mới: **deadlock**. A giữ khóa 1 chờ khóa 2, B giữ khóa 2 chờ khóa 1, cả hai đứng chờ mãi. Cách tránh: ai cũng lấy khóa theo **cùng một thứ tự**. Xem ví dụ ở [bài SQL số 8, mục 11](../database/sql/08-transactions.md#11-deadlock).

Cả bốn cách có chung một giới hạn, và đó là mục tiếp theo.

---

## 3. Thêm server thứ hai

### 3.1. Vì sao lại có nhiều server?

Cửa hàng đông khách, một server không kham nổi. Người ta chạy thêm một bản y hệt trên máy khác, đặt **bộ chia tải** ở trước để chia khách. Thêm nữa, có hai bản thì một bản hỏng vẫn còn bản kia.

Tồn kho lúc này phải nằm ở chỗ **cả hai server đều thấy**, tức là database. Code vẫn giữ `synchronized` như cũ, vì "đã sửa race rồi mà".

### 3.2. Đo thử

Thí nghiệm: 100 đôi giày trong MySQL, 1.000 khách. Mỗi lượt mua chạy đoạn sau bên trong `synchronized`: đọc `stock`, còn thì ghi `stock - 1`, tạo đơn, `COMMIT`. Chạy với 1, 2, 3, rồi 4 server (mỗi server là một chương trình Java riêng):

| Số server | Đơn hàng tạo ra | Đúng ra phải là |
| :---: | ---: | ---: |
| 1 | 100 | 100 |
| 2 | **199** | 100 |
| 3 | **300** | 100 |
| 4 | **402** | 100 |

![Số đơn bán ra tăng theo số server: một server 100, hai server 199, ba server 300, bốn server 402](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-servers-oversell.png)

Có bao nhiêu server thì bán gấp chừng đó lần.

### 3.3. Vì sao khóa hết tác dụng?

![Mỗi server có một chiếc khóa riêng, hai người cầm hai chìa khác nhau cùng vào sửa một dòng trong database](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-two-servers.png)

Khóa của `synchronized` nằm trong **bộ nhớ của một JVM**. Server 1 có khóa của server 1, server 2 có khóa của server 2. Mỗi bên giữ trật tự rất tốt trong nhà mình, nhưng không biết bên kia tồn tại. Đây là chuyện **hai tủ lạnh**.

> [!IMPORTANT]
> **Quy tắc:** khóa phải nằm ở nơi mà **mọi người tranh nhau đều nhìn thấy**. Một server thì trong bộ nhớ. Nhiều server thì ở database, hoặc một kho dùng chung như Redis.

Điều đáng sợ là trên máy của bạn chỉ có một server, nên chạy thử **luôn đúng**. Lỗi chỉ xuất hiện khi đã lên thật.

### 3.4. Bẫy: @Transactional đi cùng synchronized

Kể cả khi chỉ có **một** server, đoạn code Spring rất phổ biến này vẫn sai:

```java
@Transactional
public synchronized void buy(long shoeId, long customerId) {
    // đọc stock, kiểm tra, ghi stock - 1, tạo đơn
}
```

Spring bọc bên ngoài phương thức của bạn: mở transaction, gọi `buy`, rồi mới `COMMIT`. Nghĩa là khóa được nhả **trước** khi `COMMIT`. Người kế tiếp vào ngay, đọc được số cũ vì dữ liệu mới chưa chốt.

![A nhả khóa rồi mới commit, B vào giữa hai thời điểm đó và đọc được số cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-commit-after-unlock.png)

Mình mô phỏng bằng JDBC đúng thứ tự này (nhả khóa rồi mới `COMMIT`), một server, 1.000 khách, chạy ba lần: bán **198**, **196**, **197** đơn cho 100 đôi giày.

---

## 4. Để database làm trọng tài

### 4.1. Ý tưởng

Dù có bao nhiêu server, tất cả đều hỏi **một** database. Vậy hãy để chính nó quyết định ai được mua. Đây là cách nên nghĩ tới **đầu tiên**, vì không cần thêm phần mềm nào.

![Hai server cùng gửi câu UPDATE có điều kiện, MySQL cho một bên 1 row và bên kia 0 rows](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-db-referee.png)

<details>
<summary><b>Bấm để mở script tạo CSDL <code>flash_sale</code></b></summary>

```sql
DROP DATABASE IF EXISTS flash_sale;
CREATE DATABASE flash_sale CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE flash_sale;

CREATE TABLE shoes (
    id INT PRIMARY KEY,
    stock INT NOT NULL,
    version INT NOT NULL DEFAULT 0
);

CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    customer INT NOT NULL
);

INSERT INTO shoes (id, stock) VALUES (1, 100);
```

</details>

### 4.2. Một câu UPDATE là đủ

```sql
START TRANSACTION;

UPDATE shoes SET stock = stock - 1
WHERE id = 1 AND stock > 0;         -- 1 row: mua được, 0 rows: hết hàng

INSERT INTO orders (customer) VALUES (42);     -- chỉ chạy khi câu trên báo 1 row

COMMIT;
```

Kiểm tra `stock > 0` và trừ kho nằm trong **cùng một câu lệnh**. MySQL khóa dòng đó lại, xem bản mới nhất, rồi mới sửa. Không còn khe hở. Trong Java, điều quan trọng nhất là **đọc số dòng** trả về:

```java
int changed = statement.executeUpdate();
if (changed == 0) {
    connection.rollback();
    return false;                   // hết hàng, dừng lại ở đây
}
```

Ba cách khác cũng đúng, học kỹ ở [bài SQL số 8, mục 10.3](../database/sql/08-transactions.md#103-ba-cách-sửa):

- **`SELECT ... FOR UPDATE`**: khóa dòng ngay lúc đọc, người sau chờ.
- **Optimistic lock**: không khóa, lúc ghi thì so cột `version`. Chính là CAS của mục 2.3, nhưng nằm trong database.
- **Ràng buộc `UNIQUE`**: để chặn "tạo hai lần".

### 4.3. Kết quả đo

1.000 khách, 100 đôi giày, **hai server**, mỗi server 25 kết nối:

| Cách | Số đơn | Kho còn | Tổng thời gian | 95% khách chờ không quá |
| :--- | ---: | ---: | ---: | ---: |
| Đọc rồi ghi, không bảo vệ | **1.000** | 79 | 1.470 ms | 118 ms |
| `synchronized` | **199** | 0 | 693 ms | 156 ms |
| `SELECT ... FOR UPDATE` | 100 | 0 | 770 ms | 98 ms |
| `UPDATE ... AND stock > 0` | 100 | 0 | **572 ms** | **89 ms** |
| Optimistic lock, thử lại tới khi được | 100 | 0 | 1.531 ms | 681 ms |

**Đọc bảng:**

- Dòng đầu tệ nhất: **cả 1.000 khách** đều mua được, mà kho vẫn báo còn 79. Vừa kiểm tra sai, vừa mất cập nhật.
- Ba dòng cuối đều đúng. Câu `UPDATE` có điều kiện vừa ngắn nhất, vừa nhanh nhất.
- Optimistic lock chậm vì đây là **điểm nóng**: 1.000 người tranh một dòng, tổng cộng phải thử lại hơn 2.300 lần. Nó hợp với chỗ **ít** tranh nhau, như hai người cùng sửa một bài viết.

> Database ở đây nằm cùng máy với chương trình. Ngoài thực tế có thêm thời gian đi mạng, nên chênh lệch sẽ khác. Hãy nhìn thứ hạng, đừng nhớ con số.

### 4.4. UNIQUE: chặn làm hai lần

"Mỗi người chỉ được mua một đôi" là khuôn kiểm tra rồi làm. Đừng `SELECT` xem đã mua chưa. Hãy khai báo luật, rồi cứ `INSERT`:

```sql
ALTER TABLE orders ADD CONSTRAINT uk_orders_customer UNIQUE (customer);
```

Hai yêu cầu của cùng một khách tới cùng lúc thì một cái thành công, cái kia nhận lỗi **1062** (trùng khóa). Ứng dụng bắt lỗi này và trả lời "bạn đã mua rồi".

> [!TIP]
> Dù đã có khóa ở tầng khác, vẫn nên khai báo `UNIQUE` và `CHECK (stock >= 0)`. Chúng là chốt chặn cuối cùng: code có sai thì database vẫn không nhận dữ liệu sai.

---

## 5. Khóa phân tán với Redis

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Khi nào mới cần?

Mục 4 giải quyết được khi mọi thứ nằm trong **một** database. Có những việc thì không:

- Gọi một API bên ngoài mà mỗi lúc chỉ được một người gọi.
- Việc chạy theo giờ (gửi báo cáo 8 giờ sáng), có 5 server mà chỉ được **một** server chạy.
- Sửa một file dùng chung, hoặc dữ liệu nằm ở hai database khác nhau.

Khi đó cần một tờ giấy dán ở chỗ ai cũng thấy: **khóa phân tán** (distributed lock). Redis hay được chọn vì nhanh và xử lý lệnh **lần lượt từng cái một**.

### 5.2. Dán giấy: SET NX PX

Mở hai cửa sổ, cùng chạy `redis-cli`, đóng vai hai server:

| Bước | Server A | Server B |
| :---: | :--- | :--- |
| 1 | `SET lock:shoes:1 token-A NX PX 1000`<br>→ OK |  |
| 2 |  | `SET lock:shoes:1 token-B NX PX 1000`<br>→ (nil) |

Đọc từng phần của lệnh:

| Phần | Nghĩa | Thiếu nó thì sao? |
| :--- | :--- | :--- |
| `lock:shoes:1` | Tên khóa, mỗi sản phẩm một khóa | Dùng một tên chung thì mua giày phải chờ người mua áo |
| `token-A` | Mã riêng của người cầm khóa, nên dùng `UUID` | Không biết tờ giấy trên tủ là của ai |
| `NX` | Chỉ đặt khi **chưa có** | Người sau đè lên người trước |
| `PX 1000` | Tự xóa sau 1.000 mili giây | Server chết khi đang giữ khóa thì **không ai** vào được nữa |

A được `OK` là cầm khóa. B nhận `(nil)` là chưa được, chờ một chút rồi thử lại, hoặc báo bận.

> [!WARNING]
> Đừng tách thành hai lệnh `SETNX` rồi `EXPIRE`. Server chết đúng giữa hai lệnh thì khóa không bao giờ hết hạn. Một lần nữa, đó là khe hở giữa hai thao tác.

### 5.3. Bẫy thứ nhất: xóa nhầm giấy của người khác

A làm xong thì xóa khóa bằng `DEL`. Nghe rất đúng, cho tới khi A làm **lâu hơn** hạn 1.000 ms:

| Bước | Server A | Server B | Server C |
| :---: | :--- | :--- | :--- |
| 1 | Cầm khóa, làm việc rất lâu |  |  |
| 2 | Khóa **hết hạn** mà A không hay | `SET ... token-B NX PX 1000`<br>→ OK |  |
| 3 | Xong việc, `DEL lock:shoes:1`<br>→ 1 |  |  |
| 4 |  | Vẫn tưởng mình đang cầm khóa | `SET ... token-C NX PX 1000`<br>→ OK |

A xóa nhầm khóa của **B**, nên C vào được trong khi B đang làm dở. Cách sửa: chỉ xóa khi tờ giấy **đúng là của mình**. So mã và xóa phải là một bước, nên dùng script Lua, Redis chạy trọn cả script không cho ai chen vào:

```lua
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
else
    return 0
end
```

Chạy lại tình huống trên, sau khi C đã cầm khóa: A gọi script với `token-A` thì nhận `0`, không xóa gì. C gọi với `token-C` thì nhận `1`.

### 5.4. Bẫy thứ hai: hai người cùng tin mình đang cầm khóa

Script ở trên không xóa nhầm nữa, nhưng nhìn lại bước 2: có lúc **A và B cùng làm việc**. Đặt hạn dài hơn chỉ làm chuyện này hiếm đi. Server có thể đứng hình vài giây vì dọn bộ nhớ (GC), vì mạng nghẽn, vì máy quá tải, và không ai đoán trước được là bao lâu.

![A cầm khóa rồi đứng hình, khóa hết hạn, B cầm khóa và ghi, A tỉnh lại ghi đè lên B](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-lock-expired.png)

Cách chặn triệt để là **fencing token** (số thứ tự hàng rào). Mỗi lần được khóa, lấy kèm một số luôn tăng bằng `INCR fence:shoes:1`. Lúc ghi, đưa số đó cho database, và database **từ chối số cũ hơn số nó từng thấy**:

```sql
UPDATE shoes
SET stock = 99, last_token = 34
WHERE id = 1 AND last_token < 34;
```

| Bước | Ai | Số | Kết quả |
| :---: | :--- | :---: | :--- |
| 1 | A được khóa, rồi đứng hình | 33 |  |
| 2 | B được khóa, ghi vào database | 34 | 1 row |
| 3 | A tỉnh lại, ghi vào database | 33 | **0 rows**, bị từ chối |

Để ý: người bảo vệ cuối cùng vẫn là **database**, không phải Redis.

### 5.5. Bẫy thứ ba: Redis cũng hỏng được

Hệ thống thật thường có một Redis chính và một bản sao. Bản chính ghi nhận khóa của A, chưa kịp chép sang bản sao thì sập. Bản sao lên thay, không biết có khóa nào, và đưa khóa cho B.

Vì vậy, hãy chia rõ hai mục đích:

| Dùng khóa để | Sai một lần thì | Khóa Redis có đủ không? |
| :--- | :--- | :--- |
| **Đỡ tốn công**: khỏi gửi báo cáo hai lần, khỏi tính lại cache | Phí chút công, hơi phiền | Đủ |
| **Giữ dữ liệu đúng**: tiền, tồn kho | Mất tiền thật | **Không đủ một mình.** Cần thêm chốt chặn ở database |

> Trong dự án Java, đừng tự viết khóa. Thư viện **Redisson** lo sẵn việc thử lại, mã riêng, và tự gia hạn khi việc chưa xong. Hiểu ba cái bẫy trên là để biết nó **không** che được gì.

### 5.6. Đo thử

Vẫn bài toán cũ, hai server, bọc đoạn đọc rồi ghi trong khóa Redis: ra **đúng 100 đơn**, nhưng mất **1.605 ms**, chậm gần gấp ba câu `UPDATE` có điều kiện (572 ms). Mỗi lượt mua tốn thêm hai lần đi Redis, và người chờ phải thử lại nhiều lần. Làm được bằng một câu `UPDATE` thì đừng dùng khóa phân tán.

---

## 6. Đừng tranh nữa: xếp hàng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Một người làm lần lượt

Bếp nhà hàng không cho 20 bồi bàn cùng vào nấu. Bồi bàn chỉ **kẹp phiếu** lên dây, một đầu bếp lấy từng phiếu ra làm. Không ai tranh ai, nên không cần khóa.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

class Shop {
    private int stock = 10;         // không khóa, không atomic
    private int sold = 0;

    void handle(int customer) {
        if (stock > 0) {
            stock--;
            sold++;
        }
    }

    @Override
    public String toString() {
        return "Sold: " + sold + ", stock: " + stock;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Shop shop = new Shop();
        ExecutorService waiters = Executors.newFixedThreadPool(20);
        ExecutorService chef = Executors.newSingleThreadExecutor();    // một người, có sẵn hàng đợi

        for (int i = 1; i <= 200; i++) {
            int customer = i;
            waiters.submit(() -> chef.submit(() -> shop.handle(customer)));   // chỉ kẹp phiếu
        }
        waiters.shutdown();
        waiters.awaitTermination(10, TimeUnit.SECONDS);
        chef.shutdown();
        chef.awaitTermination(10, TimeUnit.SECONDS);

        System.out.println(shop);
    }
}
```

**Kết quả:**

```text
Sold: 10, stock: 0
```

`Shop` ở đây là code ngây thơ của mục 2.1, vậy mà luôn đúng. Ta bỏ đi điều kiện thứ ba của race: **chạy cùng lúc**.

Với nhiều server, dây kẹp phiếu là một **hàng đợi tin nhắn** như RabbitMQ hay Kafka, còn đầu bếp là một chương trình riêng gọi là **worker**. Cái giá phải trả: khách không có câu trả lời ngay, chỉ nhận được "đã nhận đơn, đang xử lý".

### 6.2. Nhiều đầu bếp, mỗi người một loại món

Một đầu bếp thì chậm. Nhưng hai khách mua hai món **khác nhau** có tranh nhau đâu. Vậy hãy chia làn: **cùng một sản phẩm thì luôn vào cùng một làn**.

![Đơn hàng được chia vào ba làn theo mã sản phẩm, cùng sản phẩm luôn vào cùng làn và được xử lý lần lượt](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-lanes.png)

```java
import java.util.List;

public class Main {
    static int lane(String product, int lanes) {
        return Math.floorMod(product.hashCode(), lanes);
    }

    public static void main(String[] args) {
        for (String product : List.of("shoes", "bag", "shirt", "shoes", "bag")) {
            System.out.println(product + " -> lane " + lane(product, 3));
        }
    }
}
```

**Kết quả:**

```text
shoes -> lane 0
bag -> lane 1
shirt -> lane 2
shoes -> lane 0
bag -> lane 1
```

Đây là cách chọn ngăn của `HashMap` ([bài Collections số 10](../java-core/collections/10-hash-set.md#3-các-ngăn-hoạt-động-thế-nào)), dùng lại ở quy mô hệ thống. Kafka gọi mỗi làn là một **partition**. Điểm yếu: nếu cả nước cùng mua **một** đôi giày thì mọi đơn dồn vào một làn, các làn khác ngồi chơi. Đó gọi là **khóa nóng** (hot key).

---

## 7. Race giữa cache và database

Trang sản phẩm được xem hàng nghìn lần mỗi giây, nên giá được chép ra cache cho nhanh. Cách làm quen thuộc:

- **Đọc:** hỏi cache trước. Không có thì đọc database, rồi chép vào cache.
- **Ghi:** sửa database, rồi **xóa** bản trong cache để lần sau đọc lại.

Trông kín kẽ, nhưng vẫn có một thứ tự làm sai. Đoạn code dưới đây sắp đúng thứ tự xui xẻo đó, dùng hai `Map` đóng vai database và cache:

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;

public class Main {
    static final Map<String, Integer> database = new ConcurrentHashMap<>(Map.of("shoes", 100));
    static final Map<String, Integer> cache = new ConcurrentHashMap<>();

    public static void main(String[] args) throws InterruptedException {
        CountDownLatch readerHasOldPrice = new CountDownLatch(1);
        CountDownLatch writerIsDone = new CountDownLatch(1);

        Thread reader = new Thread(() -> {
            int price = database.get("shoes");          // cache trống, đọc database: 100
            readerHasOldPrice.countDown();
            await(writerIsDone);                        // xui: bị chậm lại đúng lúc này
            cache.put("shoes", price);                  // chép giá cũ vào cache
        });
        Thread writer = new Thread(() -> {
            await(readerHasOldPrice);
            database.put("shoes", 80);                  // giảm giá
            cache.remove("shoes");                      // xóa cache, nhưng cache đang trống
            writerIsDone.countDown();
        });

        reader.start();
        writer.start();
        reader.join();
        writer.join();
        System.out.println("database = " + database.get("shoes"));
        System.out.println("cache    = " + cache.get("shoes"));
    }

    static void await(CountDownLatch latch) {
        try {
            latch.await();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

**Kết quả:**

```text
database = 80
cache    = 100
```

`CountDownLatch` là một cánh cổng: `await()` đứng chờ, `countDown()` mở cổng. Nhờ nó mà ta **ép** được thứ tự muốn xem, thay vì chờ may rủi.

![Người đọc cầm giá cũ 100, người ghi sửa thành 80 và xóa cache, người đọc chép 100 vào cache](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-cache-race.png)

Khách nhìn thấy giá 100 cho tới khi cache hết hạn. Các cách giảm nhẹ:

| Cách | Làm gì | Còn lại rủi ro gì |
| :--- | :--- | :--- |
| **Luôn đặt hạn dùng (TTL)** cho cache | Sai thì cũng chỉ sai vài phút | Vẫn có lúc sai, nhưng tự lành |
| **Sửa database trước, xóa cache sau** | Khe hở rất hẹp | Chính là trường hợp ở trên, hiếm |
| **Xóa cache lần hai** sau một khoảng ngắn | Dọn bản cũ lỡ chép vào | Khoảng chờ là con số ước lượng |
| **Không tin cache khi ra quyết định** | Lúc trừ tiền thì đọc giá ở database | Không còn sai về tiền |

> [!IMPORTANT]
> Cache dùng để **hiển thị**, database dùng để **quyết định**. Khách thấy giá cũ trong một phút thì khó chịu, tính tiền theo giá cũ thì là sự cố.

Vì sao xóa cache mà không ghi giá mới vào? Hai người cùng sửa giá, database nhận A rồi B, nhưng cache có thể nhận B rồi A, và cache giữ giá của A mãi. Xóa thì thứ tự nào cũng như nhau.

---

## 8. Làm hai lần: idempotency

Mạng chậm, khách sốt ruột bấm "Đặt hàng" lần nữa. Hoặc ứng dụng không nhận được trả lời nên **tự gửi lại**. Server nhận hai yêu cầu giống hệt nhau, có thể cùng lúc, ở hai server khác nhau. Khóa không giúp được: hai yêu cầu chạy lần lượt vẫn tạo hai đơn.

Cách làm: ứng dụng tạo một **mã yêu cầu** khi khách mở màn hình đặt hàng, gửi lại bao nhiêu lần vẫn dùng mã đó. Server ghi nhớ mã đã xử lý.

![Hai yêu cầu cùng mã req-7, yêu cầu đầu tạo đơn, yêu cầu sau nhận lại đúng kết quả cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-idempotency.png)

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

class OrderService {
    private final AtomicInteger nextId = new AtomicInteger(100);
    private final Map<String, Integer> done = new ConcurrentHashMap<>();

    int place(String requestId) {
        // Mã này chưa có thì tạo đơn, có rồi thì trả lại đơn cũ. Một thao tác nguyên tử.
        return done.computeIfAbsent(requestId, id -> nextId.incrementAndGet());
    }
}

public class Main {
    public static void main(String[] args) {
        OrderService service = new OrderService();
        System.out.println("req-7: order " + service.place("req-7"));
        System.out.println("req-7: order " + service.place("req-7"));
        System.out.println("req-8: order " + service.place("req-8"));
    }
}
```

**Kết quả:**

```text
req-7: order 101
req-7: order 101
req-8: order 102
```

Ví dụ trên chỉ đúng cho **một** server, vì `Map` nằm trong bộ nhớ. Nhiều server thì mã phải nằm trong database, với `UNIQUE`, và được ghi **trong cùng transaction** với đơn hàng. Bài làm đầy đủ, có chạy thật, ở [bài SQL số 9, mục 14.3](../database/sql/09-acid.md#143-khó-bấm-nút-hai-lần).

> Khóa nút bấm sau lần bấm đầu là nên làm, nhưng chỉ để đẹp. Nó không chặn được ứng dụng tự gửi lại, hay hai tab cùng mở.

---

## 9. Chọn cách nào?

Đi từ trên xuống, dừng ở câu đầu tiên trả lời "có":

```mermaid
flowchart TD
    A{"Dữ liệu chỉ nằm trong<br/>bộ nhớ của một server?"} -- "Có" --> A1["synchronized, AtomicInteger,<br/>ConcurrentHashMap"]
    A -- "Không" --> B{"Gộp được thành<br/>một câu UPDATE?"}
    B -- "Có" --> B1["UPDATE ... WHERE điều kiện<br/>rồi đọc số dòng"]
    B -- "Không" --> C{"Là chuyện<br/>chỉ được có một bản ghi?"}
    C -- "Có" --> C1["Ràng buộc UNIQUE"]
    C -- "Không" --> D{"Mọi thứ nằm trong<br/>một database?"}
    D -- "Có" --> D1["FOR UPDATE khi hay tranh nhau<br/>version khi ít tranh nhau"]
    D -- "Không" --> E{"Khách chờ<br/>kết quả sau được?"}
    E -- "Có" --> E1["Hàng đợi, chia làn theo khóa"]
    E -- "Không" --> E2["Khóa phân tán<br/>kèm chốt chặn ở nơi ghi"]
```

| Cách | Chạy đúng với nhiều server? | Phải cài thêm gì? | Điểm yếu chính |
| :--- | :---: | :--- | :--- |
| `synchronized`, atomic | Không | Không | Chỉ trong một JVM |
| `UPDATE` có điều kiện | Có | Không | Chỉ hợp khi logic gọn |
| `FOR UPDATE` | Có | Không | Người sau phải chờ |
| Optimistic lock | Có | Không | Đông người tranh thì thử lại nhiều |
| `UNIQUE` | Có | Không | Chỉ chặn trùng |
| Khóa Redis | Có, với ba cái bẫy | Redis | Hết hạn giữa chừng |
| Hàng đợi | Có | RabbitMQ hoặc Kafka | Không trả lời ngay được |

Phần lớn dự án dừng ở câu thứ hai hoặc thứ ba. Thêm Redis hay Kafka là thêm một thứ có thể hỏng lúc 2 giờ sáng.

---

## 10. Tìm ra và phòng ngừa

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 10.1. Vì sao test bình thường không bắt được?

Đoạn code sau tạo một đối tượng khi chưa có, tức là khuôn kiểm tra rồi làm. Test thường gọi nó lần lượt, nên luôn đúng. Muốn thấy lỗi, phải ép hai luồng **xuất phát cùng lúc** và **lặp lại** thật nhiều vòng:

```java
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static final int ROUNDS = 20_000;
    static final AtomicInteger arrived = new AtomicInteger();
    static final AtomicInteger created = new AtomicInteger();
    static volatile Object instance;
    static int bad = 0;

    static void getOrCreate() {                 // đoạn code cần kiểm tra
        if (instance == null) {
            instance = new Object();
            created.incrementAndGet();
        }
    }

    static void meet(int total) {               // điểm hẹn: chờ nhau rồi mới đi tiếp
        arrived.incrementAndGet();
        while (arrived.get() < total) {
            Thread.onSpinWait();
        }
    }

    static void play(boolean judge) {
        for (int i = 0; i < ROUNDS; i++) {
            meet(6 * i + 2);                    // cùng xuất phát
            getOrCreate();
            meet(6 * i + 4);                    // cả hai đã xong
            if (judge) {
                if (created.get() > 1) {
                    bad++;
                }
                created.set(0);                 // dọn bàn cho vòng sau
                instance = null;
            }
            meet(6 * i + 6);
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread a = new Thread(() -> play(true));
        Thread b = new Thread(() -> play(false));
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println(bad > 0 ? "Race found" : "No race this time");
        System.out.println("More than 1% of rounds: " + (bad > ROUNDS / 100));
    }
}
```

**Kết quả:**

```text
Race found
More than 1% of rounds: true
```

Mình chạy bốn lần, số vòng bị lỗi là 3.750, 3.063, 2.773 và 1.008 trên 20.000. Ngay cả khi đã ép xuất phát cùng lúc, phần lớn các vòng vẫn **đúng**. Trong hệ thống thật, hai yêu cầu trùng nhau tới từng phần triệu giây còn hiếm hơn nhiều, nhưng với hàng triệu lượt mỗi ngày thì chuyện hiếm vẫn xảy ra mỗi ngày.

> [!CAUTION]
> Test qua không có nghĩa là hết race, chỉ có nghĩa là lần này chưa gặp. Cách đáng tin nhất vẫn là **đọc code tìm khe hở**.

### 10.2. Danh sách kiểm tra khi đọc code

- [ ] Có `if` nào đọc dữ liệu dùng chung, rồi ghi dựa trên kết quả đó không?
- [ ] Có chỗ nào đọc ra, tính trong Java, rồi ghi đè lại không?
- [ ] Nếu có 2 server thì khóa này còn tác dụng không?
- [ ] Sau `UPDATE` có đọc số dòng không?
- [ ] Yêu cầu này gửi tới hai lần thì sao?
- [ ] Khóa có được nhả trước khi `COMMIT` không?

### 10.3. Lưới an toàn khi đã chạy thật

- **Ràng buộc trong database**: `UNIQUE`, `CHECK (stock >= 0)`.
- **Đối soát định kỳ**: mỗi đêm so *số đơn đã bán + kho còn lại* với *số nhập ban đầu*. Lệch là báo ngay.
- **Theo dõi**: đếm số lần thử lại, số lỗi 1062, thời gian chờ khóa. Con số tự nhiên tăng vọt là có chuyện.

---

## 11. Ví dụ tổng hợp: thiết kế flash sale

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đề phỏng vấn: *"Thiết kế hệ thống mở bán 100 đôi giày lúc 12 giờ trưa. Dự kiến 50.000 người bấm mua trong 10 giây đầu. Mỗi người tối đa một đôi, không được bán lố."*

Đừng vẽ ngay. Đi theo sáu bước, nói to từng bước cho người phỏng vấn nghe.

### 11.1. Hỏi cho rõ và ước lượng

| Hỏi gì | Giả sử trả lời |
| :--- | :--- |
| Khách có cần biết kết quả ngay không? | Có, trong 1 giây |
| Bán thiếu một, hai đôi có sao không? | Chấp nhận được, bán bù sau |
| Bán **lố** một đôi? | Không được |
| Thanh toán ngay hay giữ chỗ? | Giữ chỗ 10 phút |

Ước lượng: 50.000 người chia 10 giây là khoảng **5.000 yêu cầu mỗi giây**. Chỉ 100 người mua được, tức **99,8%** câu trả lời là "hết hàng". Nhận xét này quyết định cả thiết kế: phải làm sao để nói "hết hàng" **thật nhanh và thật rẻ**.

### 11.2. Vẽ đường đi của một yêu cầu

![Yêu cầu qua bộ chia tải, server, cổng Redis chặn phần lớn, MySQL chốt đơn, hàng đợi gửi email](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-flash-sale.png)

1. Khách bấm mua, gửi kèm **mã yêu cầu**. Bộ chia tải đưa tới một server bất kỳ.
2. Server hỏi **cổng Redis**: còn chỗ không? Kiểm tra và trừ trong một script. Hết thì trả lời ngay, **không đụng tới MySQL**.
3. Qua được cổng thì vào **MySQL**: `UPDATE ... AND stock > 0`, rồi `INSERT` đơn hàng có `UNIQUE (customer)`. Bước nào thất bại thì `ROLLBACK`, và cộng trả một chỗ cho cổng Redis.
4. `COMMIT` xong mới báo khách "giữ chỗ thành công".
5. Email xác nhận đi qua **hàng đợi**, gửi chậm vài giây cũng không sao.

Script ở cổng:

```lua
local left = tonumber(redis.call('GET', KEYS[1]) or '0')
if left <= 0 then
    return -1                          -- hết chỗ
end
return redis.call('DECR', KEYS[1])     -- giữ một chỗ
```

Vì sao không dùng thẳng `DECR`? `DECR` là nguyên tử, nhưng nó trừ luôn cả khi đã hết: với kho bằng 1, gọi hai lần ra `0` rồi `-1`. Dùng cũng được nếu coi số âm là "hết", nhưng con số trong Redis sẽ xuống rất sâu và khó cộng trả lại cho đúng.

### 11.3. Đo thử cái cổng

Hai server, 1.000 khách, 100 đôi giày:

| Thiết kế | Số đơn | Yêu cầu tới MySQL | Tổng thời gian |
| :--- | ---: | ---: | ---: |
| Chỉ MySQL, `UPDATE` có điều kiện | 100 | 1.000 | 572 ms |
| Có cổng Redis ở trước | 100 | **100** | **298 ms** |

Cả hai đều đúng. Cổng không làm cho hệ thống **đúng hơn**, nó làm cho hệ thống **nhẹ hơn**. Càng đông người, chênh lệch càng lớn, vì MySQL lúc nào cũng chỉ phải xử lý khoảng 100 yêu cầu.

### 11.4. Chỉ ra race ở từng chỗ

| Chỗ | Race gì | Ai chặn |
| :--- | :--- | :--- |
| Hai khách, một đôi cuối cùng | Kiểm tra rồi làm | Script Redis, rồi `stock > 0` ở MySQL |
| Một khách bấm hai lần | Làm hai lần | `UNIQUE (customer)` |
| Hết 10 phút giữ chỗ đúng lúc khách trả tiền | Hủy đơn và thanh toán cùng sửa một đơn | `UPDATE orders SET status = 'PAID' WHERE id = ? AND status = 'HELD'` |
| Trang sản phẩm hiện "còn hàng" khi đã hết | Cache cũ | Chấp nhận, vì lúc mua sẽ kiểm tra lại |

Dòng thứ ba đáng chú ý: chuyển trạng thái đơn hàng luôn kèm **trạng thái cũ** trong `WHERE`. Bên nào nhận 1 row là thắng, bên kia nhận 0 rows thì dừng.

### 11.5. Nếu hỏng giữa chừng thì sao?

- **Server chết sau khi qua cổng, trước khi ghi MySQL:** Redis đã trừ một chỗ mà không có đơn. Hậu quả là bán **thiếu**, không bán lố. Công việc đối soát chạy mỗi phút sẽ so hai bên và cộng trả lại.
- **Khách quá 10 phút không trả tiền:** hủy đơn, cộng lại `stock` ở MySQL trước, rồi cộng ở Redis.
- **Redis chết:** cho yêu cầu đi thẳng vào MySQL nhưng giới hạn số lượng, hoặc tạm dừng bán. Dữ liệu vẫn đúng vì MySQL mới là nơi quyết định.

### 11.6. Nói về giới hạn

Kết thúc bằng câu mà nhiều ứng viên bỏ qua: *"Nếu chỉ có vài trăm người mua thì em bỏ Redis và hàng đợi, chỉ giữ câu `UPDATE` có điều kiện cùng ràng buộc `UNIQUE`. Hai thứ đó đã đủ đúng, phần còn lại chỉ để chịu tải."*

---

## 12. Đoán kết quả

### 12.1. Hai khóa khác nhau

```java
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static int stock = 1;

    static boolean buy(Object lock) throws InterruptedException {
        synchronized (lock) {
            if (stock > 0) {
                Thread.sleep(50);
                stock--;
                return true;
            }
            return false;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        AtomicInteger sold = new AtomicInteger();
        Runnable customer = () -> {
            try {
                if (buy(new Object())) {
                    sold.incrementAndGet();
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };
        Thread a = new Thread(customer);
        Thread b = new Thread(customer);
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println("sold " + sold + ", stock " + stock);
    }
}
```

**Kết quả:**

```text
sold 2, stock -1
```

Có `synchronized` hẳn hoi mà vẫn bán hai. Mỗi khách tạo một `new Object()`, tức là mỗi người mang một ổ khóa riêng tới. Đây đúng là chuyện hai server ở mục 3, thu nhỏ lại trong một chương trình.

### 12.2. DECR trên Redis

Trong Redis, `stock` đang là 1. Ba khách cùng gọi `DECR stock`. Mỗi người nhận được số mấy, và ai được mua?

<details>
<summary><b>Xem đáp án</b></summary>

Ba số `0`, `-1`, `-2`, mỗi người một số, không ai trùng ai. Người nhận số **từ 0 trở lên** thì mua được. `DECR` vừa trừ vừa trả lời trong một bước, nên kết quả trả về đáng tin hơn nhiều so với `GET` rồi `DECR`.

</details>

### 12.3. Thêm điều kiện ở đâu?

Đoạn này đã dùng `UPDATE` trừ trực tiếp. Còn race không?

```sql
SELECT stock FROM shoes WHERE id = 1;            -- ứng dụng thấy còn 1, đi tiếp
UPDATE shoes SET stock = stock - 1 WHERE id = 1;
```

<details>
<summary><b>Xem đáp án</b></summary>

Còn. Hết **mất cập nhật** (vì trừ trực tiếp), nhưng vẫn **kiểm tra rồi làm**: hai người cùng thấy còn 1, cùng trừ, kho thành **-1**. Điều kiện phải nằm trong chính câu `UPDATE`: `... WHERE id = 1 AND stock > 0`.

</details>

---

## 13. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nghĩ `count++` là một bước | Mất cập nhật. Dùng `AtomicInteger` hoặc khóa |
| 2 | Chỉ khóa phần ghi, để phần kiểm tra ở ngoài | Khe hở còn nguyên. Khóa cả hai |
| 3 | Dùng `synchronized` khi có nhiều server | Bán gấp số lần số server. Để database quyết định |
| 4 | `@Transactional` cùng `synchronized` trên một phương thức | Nhả khóa trước khi `COMMIT` |
| 5 | `UPDATE` có điều kiện nhưng không đọc số dòng | Vẫn tạo đơn cho người không mua được |
| 6 | Gọi `get` rồi `put` trên `ConcurrentHashMap` | Vẫn race. Dùng `merge`, `putIfAbsent` |
| 7 | Dùng `volatile` cho bộ đếm | Nhìn thấy số mới nhưng vẫn ghi đè nhau |
| 8 | Khóa Redis không có hạn dùng | Server chết là kẹt mãi. Luôn có `PX` |
| 9 | Xóa khóa Redis bằng `DEL` không kiểm tra | Xóa nhầm khóa của người khác. So mã bằng script |
| 10 | Tin rằng khóa Redis đủ để giữ tiền | Khóa có thể hết hạn giữa chừng. Thêm chốt chặn ở database |
| 11 | Dùng giá trong cache để tính tiền | Tính theo giá cũ. Đọc database khi ra quyết định |
| 12 | Chỉ khóa nút bấm ở giao diện | Vẫn trùng đơn. Mã yêu cầu cùng `UNIQUE` |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - **Race condition:** kết quả phụ thuộc ai nhanh hơn, và có thứ tự cho ra kết quả sai. Hai khuôn: **đọc, sửa, ghi** và **kiểm tra rồi làm**. Cả hai đều có **khe hở**.
> - **Ba hướng sửa:** đóng khe hở (nguyên tử), canh khe hở (khóa), không để ai tranh (xếp hàng).
> - **Khóa phải nằm ở nơi mọi người tranh nhau đều thấy.** `synchronized` chỉ có tác dụng trong một server.
> - **Mặc định nên chọn:** `UPDATE ... WHERE điều kiện` rồi **đọc số dòng**, cộng với `UNIQUE`.
> - **Khóa Redis:** `SET khóa mã NX PX hạn`, xóa bằng script so mã. Nó có thể hết hạn giữa chừng, nên dữ liệu quan trọng cần thêm **fencing token** hoặc chốt chặn ở database.
> - **Hàng đợi:** một người làm lần lượt, chia làn theo khóa để nhanh hơn. Đổi lại khách không có kết quả ngay.
> - **Cache để hiển thị, database để quyết định.** Luôn có TTL.
> - **Gửi lại là chuyện chắc chắn xảy ra.** Dùng mã yêu cầu để làm nhiều lần vẫn như một lần.

**Trả lời phỏng vấn trong 30 giây:** *"Race condition là khi nhiều luồng hoặc nhiều server cùng sửa một dữ liệu và kết quả phụ thuộc vào thứ tự chạy, thường do đọc rồi mới ghi. Trong một JVM em dùng synchronized hoặc atomic. Nhưng chạy nhiều server thì khóa trong JVM vô hiệu, nên em đưa điều kiện vào câu UPDATE và kiểm tra số dòng, kèm ràng buộc UNIQUE. Khi việc nằm ngoài một database thì em cân nhắc khóa phân tán hoặc hàng đợi, và nhớ rằng khóa Redis có thể hết hạn giữa chừng. Ví dụ với flash sale..."*

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 15.1. Dễ: Tìm khe hở

Với mỗi đoạn, trả lời: có race condition không? Nếu có thì thuộc khuôn nào? Giả sử `views`, `emails`, `total` được mọi yêu cầu dùng chung.

```java
// 1. Trong một service của Spring
private int views = 0;
void open() { views = views + 1; }

// 2. Trong một phương thức
int sum(int[] numbers) {
    int total = 0;
    for (int n : numbers) { total += n; }
    return total;
}

// 3. emails là một ConcurrentHashMap
if (!emails.containsKey(email)) {
    emails.put(email, user);
}

// 4. total là một AtomicInteger
total.addAndGet(5);
```

<details>
<summary><b>Gợi ý</b></summary>

Hỏi hai câu cho từng đoạn: biến này có ai khác đang dùng chung không? Có khe hở nào giữa lúc đọc và lúc ghi không?

</details>

<details>
<summary><b>Lời giải</b></summary>

| Đoạn | Có race? | Vì sao |
| :---: | :---: | :--- |
| 1 | **Có** | Đọc, sửa, ghi. Service là một đối tượng dùng chung cho mọi yêu cầu |
| 2 | Không | `total` ở đây là biến **cục bộ**, mỗi luồng có một bản riêng |
| 3 | **Có** | Kiểm tra rồi làm. Hai người cùng thấy "chưa có", người sau đè người trước. Sửa: `emails.putIfAbsent(email, user)` |
| 4 | Không | Một thao tác nguyên tử duy nhất |

Đoạn 3 dễ bị lừa nhất, vì `ConcurrentHashMap` nghe rất an toàn. Nó an toàn cho từng phương thức, không an toàn cho cả hai gộp lại.

</details>

### 15.2. Vừa: Mỗi người tối đa ba mã giảm giá

Lớp dưới đây phát mã giảm giá, mỗi khách nhận tối đa 3. Một khách bấm liên tục từ 20 luồng. Viết lại `claim` để không bao giờ phát quá 3, chỉ dùng **một** lời gọi trên `ConcurrentHashMap`, không dùng `synchronized`.

```java
boolean claim(String customer) {
    int current = claimed.getOrDefault(customer, 0);
    if (current >= 3) {
        return false;
    }
    claimed.put(customer, current + 1);
    return true;
}
```

**Kết quả cần in ra** khi An bấm 100 lần cùng lúc:

```text
An got 3 vouchers
```

<details>
<summary><b>Gợi ý</b></summary>

`merge(khóa, 1, Integer::sum)` cộng và trả về số mới trong một bước. Ai nhận được số lớn hơn 3 thì là người đến trễ. Không cần giữ con số dừng đúng ở 3, chỉ cần quyết định đúng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

class VoucherService {
    private final Map<String, Integer> claimed = new ConcurrentHashMap<>();

    boolean claim(String customer) {
        return claimed.merge(customer, 1, Integer::sum) <= 3;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        VoucherService service = new VoucherService();
        AtomicInteger success = new AtomicInteger();

        ExecutorService pool = Executors.newFixedThreadPool(20);
        for (int i = 0; i < 100; i++) {
            pool.submit(() -> {
                if (service.claim("An")) {
                    success.incrementAndGet();
                }
            });
        }
        pool.shutdown();
        pool.awaitTermination(10, TimeUnit.SECONDS);
        System.out.println("An got " + success + " vouchers");
    }
}
```

Mỗi lần gọi nhận một con số khác nhau: 1, 2, 3, 4... nên chỉ đúng ba người thấy số không quá 3. Ý tưởng này giống hệt `DECR` của Redis: **làm trước, rồi nhìn số nhận được mà quyết định**, thay vì nhìn trước rồi mới làm.

Câu hỏi thêm: chạy hai server thì sao? An nhận được 6 mã. Khi đó bộ đếm phải nằm trong database hoặc Redis (`INCR voucher:An`).

</details>

### 15.3. Khó: Báo cáo chỉ được gửi một lần

Lúc 8 giờ sáng, hệ thống gửi báo cáo doanh thu cho giám đốc. Có 3 server chạy cùng một code, nên cả ba cùng tới giờ, và giám đốc nhận **ba** email. Hãy thiết kế để chỉ một server gửi.

1. Nêu cách làm chỉ dùng MySQL, không cần Redis.
2. Server được chọn bị chết **trước khi** gửi xong thì sao?
3. Viết mô phỏng bằng Java: ba luồng đóng vai ba server, một `Map` đóng vai bảng trong database.

**Kết quả cần in ra** của phần mô phỏng:

```text
Emails sent: 1
Servers recorded: 1
```

<details>
<summary><b>Gợi ý</b></summary>

Biến câu hỏi "ai được gửi?" thành "ai `INSERT` được trước?". Khóa chính gồm tên công việc và ngày. Trong `Map`, thao tác tương ứng là `putIfAbsent`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Câu 1.** Tạo một bảng ghi nhận, và để khóa chính làm trọng tài:

```sql
CREATE TABLE job_runs (
    job_name VARCHAR(50),
    run_date DATE,
    status VARCHAR(10) NOT NULL DEFAULT 'RUNNING',
    started_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (job_name, run_date)
);

INSERT INTO job_runs (job_name, run_date) VALUES ('daily-report', '2025-03-15');
```

Ai `INSERT` thành công thì gửi. Hai server kia nhận lỗi 1062 và thôi.

**Câu 2.** Bảng còn dòng `RUNNING` mà không ai làm nữa. Cho phép giành lại nếu đã quá lâu, và giành bằng câu `UPDATE` có điều kiện để vẫn chỉ một người thắng:

```sql
UPDATE job_runs SET started_at = NOW()
WHERE job_name = 'daily-report' AND run_date = '2025-03-15'
  AND status = 'RUNNING' AND started_at < NOW() - INTERVAL 10 MINUTE;
```

Nhưng nếu server chết **sau khi** gửi email, trước khi ghi `DONE`? Người giành lại sẽ gửi lần hai. Không có cách nào tuyệt đối với một hệ thống bên ngoài như email. Phải chọn: thà gửi hai lần, hay thà không gửi. Với báo cáo thì gửi hai lần đỡ tệ hơn. Nói được sự đánh đổi này là điểm cộng lớn khi phỏng vấn.

**Câu 3.**

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static final Map<String, String> jobRuns = new ConcurrentHashMap<>();
    static final AtomicInteger emails = new AtomicInteger();

    static void eightOClock(String server) {
        String key = "daily-report 2025-03-15";
        if (jobRuns.putIfAbsent(key, server) == null) {     // null nghĩa là mình là người đầu tiên
            emails.incrementAndGet();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread[] servers = new Thread[3];
        for (int i = 0; i < 3; i++) {
            String name = "server-" + (i + 1);
            servers[i] = new Thread(() -> eightOClock(name));
            servers[i].start();
        }
        for (Thread t : servers) {
            t.join();
        }
        System.out.println("Emails sent: " + emails);
        System.out.println("Servers recorded: " + jobRuns.size());
    }
}
```

Đây là ví dụ cho thấy **không phải lúc nào cũng cần khóa phân tán**. Có sẵn database thì một khóa chính là đủ.

</details>

---

## 16. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Race condition là gì?</summary>

Là khi kết quả phụ thuộc vào thứ tự chạy tình cờ của nhiều luồng hoặc nhiều server, và có ít nhất một thứ tự cho ra kết quả sai.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao <code>count++</code> không an toàn khi có nhiều luồng?</summary>

Vì nó gồm ba bước: đọc, cộng, ghi. Hai luồng cùng đọc một số cũ thì cùng ghi một số mới, và một lần đếm bị mất.

</details>

<details>
<summary><b>Câu 3:</b> Hai khuôn mẫu race condition hay gặp nhất là gì?</summary>

Đọc, sửa, ghi (read-modify-write), ví dụ trừ số dư. Và kiểm tra rồi làm (check-then-act), ví dụ còn hàng thì bán.

</details>

<details>
<summary><b>Câu 4:</b> Race cần đủ ba điều kiện nào?</summary>

Có dữ liệu dùng chung, có ít nhất một người ghi, và chạy cùng lúc mà không phối hợp. Bỏ được một điều kiện là hết race.

</details>

<details>
<summary><b>Câu 5:</b> Vùng nguy hiểm (critical section) là gì?</summary>

Đoạn code đụng tới dữ liệu dùng chung mà mỗi lúc chỉ được một người chạy, thường gồm cả phần kiểm tra lẫn phần ghi.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao race condition khó tìm?</summary>

Nó chỉ xảy ra với vài thứ tự chạy xui xẻo, không báo lỗi, và chạy thử một mình thì luôn đúng.

</details>

### Một server

<details>
<summary><b>Câu 7:</b> <code>synchronized</code> giải quyết race bằng cách nào?</summary>

Mỗi lúc chỉ một luồng giữ khóa được vào đoạn code đó, các luồng khác đứng chờ. Nhờ vậy không ai chen vào giữa lúc kiểm tra và lúc ghi.

</details>

<details>
<summary><b>Câu 8:</b> Chỉ đặt khóa quanh lệnh trừ kho, để <code>if (stock &gt; 0)</code> ở ngoài thì sao?</summary>

Vẫn bán lố. Hai luồng cùng qua được `if` rồi lần lượt vào trừ. Khóa phải trùm cả phần kiểm tra.

</details>

<details>
<summary><b>Câu 9:</b> CAS (compare-and-set) hoạt động thế nào?</summary>

Chỉ ghi giá trị mới nếu giá trị hiện tại vẫn đúng như lúc mình đọc. Không đúng thì báo thất bại, chương trình đọc lại và thử lại.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao <code>map.put(k, map.get(k) + 1)</code> trên <code>ConcurrentHashMap</code> vẫn sai?</summary>

`get` và `put` là hai thao tác, giữa chúng có khe hở. Hãy dùng `map.merge(k, 1, Integer::sum)`.

</details>

<details>
<summary><b>Câu 11:</b> <code>volatile</code> có làm cho <code>count++</code> an toàn không?</summary>

Không. Nó chỉ bảo đảm mọi luồng nhìn thấy giá trị mới nhất, không gộp ba bước đọc, cộng, ghi thành một.

</details>

### Nhiều server

<details>
<summary><b>Câu 12:</b> Vì sao thêm server thứ hai thì <code>synchronized</code> không còn đủ?</summary>

Khóa nằm trong bộ nhớ của từng JVM. Mỗi server có khóa riêng, nên hai luồng ở hai server vẫn cùng vào được.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao đặt <code>@Transactional</code> và <code>synchronized</code> trên cùng một phương thức lại nguy hiểm?</summary>

Spring `COMMIT` sau khi phương thức kết thúc, tức là sau khi khóa đã nhả. Luồng khác vào giữa hai thời điểm đó và đọc được dữ liệu cũ.

</details>

<details>
<summary><b>Câu 14:</b> Cách gọn nhất để không bán lố khi có nhiều server?</summary>

`UPDATE shoes SET stock = stock - 1 WHERE id = 1 AND stock > 0`, rồi đọc số dòng: 1 là mua được, 0 là hết hàng.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao phải đọc số dòng sau câu <code>UPDATE</code> có điều kiện?</summary>

Không dòng nào khớp thì database không báo lỗi, chỉ trả về 0. Không đọc thì ứng dụng vẫn tạo đơn cho người không mua được.

</details>

<details>
<summary><b>Câu 16:</b> Khi nào chọn <code>FOR UPDATE</code>, khi nào chọn optimistic lock?</summary>

Hay tranh nhau thì `FOR UPDATE`, người sau chờ một lần là xong. Ít tranh nhau, hoặc đọc và ghi cách nhau lâu, thì optimistic lock.

</details>

<details>
<summary><b>Câu 17:</b> Ràng buộc <code>UNIQUE</code> chống được loại race nào?</summary>

Loại kiểm tra chưa có rồi mới tạo, ví dụ một khách mua hai lần. Hai lệnh `INSERT` cùng lúc thì chỉ một lệnh thành công.

</details>

### Khóa phân tán và hàng đợi

<details>
<summary><b>Câu 18:</b> Khóa phân tán là gì, khi nào cần?</summary>

Là khóa nằm ở một nơi mọi server đều thấy, như Redis. Cần khi việc không gói gọn trong một database, ví dụ việc chạy theo giờ chỉ được một server làm.

</details>

<details>
<summary><b>Câu 19:</b> Trong <code>SET lock mã NX PX 1000</code>, <code>NX</code> và <code>PX</code> để làm gì?</summary>

`NX` là chỉ đặt khi chưa có, để người sau không đè lên. `PX 1000` là tự hết hạn sau 1.000 ms, để server chết thì khóa không kẹt mãi.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao mỗi lần khóa phải có một mã riêng?</summary>

Để lúc xóa biết khóa còn là của mình không. Khóa có thể đã hết hạn và người khác đang giữ, xóa bừa là mở cửa cho người thứ ba.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao việc so mã rồi xóa khóa phải viết bằng script Lua?</summary>

Vì `GET` rồi `DEL` là hai lệnh, giữa chúng khóa có thể đổi chủ. Redis chạy trọn cả script, không ai chen vào được.

</details>

<details>
<summary><b>Câu 22:</b> Fencing token giải quyết chuyện gì?</summary>

Chuyện người giữ khóa bị đứng hình, khóa hết hạn, rồi tỉnh lại và ghi đè. Mỗi lần khóa có một số tăng dần, nơi lưu dữ liệu từ chối số cũ.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao dùng hàng đợi thì không cần khóa?</summary>

Việc được làm lần lượt bởi một người, nên không có hai người cùng đụng vào dữ liệu một lúc.

</details>

<details>
<summary><b>Câu 24:</b> Muốn hàng đợi chạy nhanh hơn mà vẫn không race thì làm sao?</summary>

Chia nhiều làn theo khóa, ví dụ mã sản phẩm. Cùng khóa vào cùng làn và được xử lý lần lượt, khác khóa thì chạy song song.

</details>

### Cache, gửi lại và thiết kế

<details>
<summary><b>Câu 25:</b> Vì sao cache vẫn có thể giữ giá cũ dù đã xóa cache sau khi sửa database?</summary>

Một người đọc đã lấy giá cũ từ database trước khi sửa, rồi chép vào cache sau khi cache bị xóa.

</details>

<details>
<summary><b>Câu 26:</b> Kể một cách giới hạn hậu quả khi cache bị lệch.</summary>

Luôn đặt hạn dùng (TTL) để tự lành, và đọc database khi ra quyết định về tiền hay tồn kho.

</details>

<details>
<summary><b>Câu 27:</b> Idempotent nghĩa là gì, và làm thế nào?</summary>

Làm nhiều lần vẫn cho kết quả như làm một lần. Gắn mã yêu cầu, lưu mã với ràng buộc `UNIQUE` trong cùng transaction, gặp lại mã thì trả kết quả cũ.

</details>

<details>
<summary><b>Câu 28:</b> Trong flash sale, cổng Redis làm hệ thống đúng hơn hay nhẹ hơn?</summary>

Nhẹ hơn. Nó chặn phần lớn yêu cầu khi đã hết hàng. Việc bảo đảm đúng vẫn là của MySQL.

</details>

<details>
<summary><b>Câu 29:</b> Server chết sau khi trừ chỗ ở Redis nhưng chưa ghi MySQL thì hậu quả là gì?</summary>

Bán thiếu một đôi, không bán lố. Công việc đối soát định kỳ so hai bên rồi cộng trả lại.

</details>

<details>
<summary><b>Câu 30:</b> Viết một test để bắt race condition thế nào?</summary>

Cho nhiều luồng xuất phát cùng lúc bằng một điểm hẹn như `CountDownLatch`, lặp lại hàng nghìn vòng, rồi kiểm tra bất biến, ví dụ số bán cộng số còn bằng số ban đầu.

</details>

---

| [« Phần Database: ACID](../database/sql/09-acid.md) | [Về đầu trang](#bài-1-tranh-chấp-dữ-liệu-race-condition) |   |
| :--- | :---: | ---: |
