# Bài 1: Singleton, cả chương trình chỉ có một

> **Design Patterns · Nhóm khởi tạo (Creational) · Bài 1/3**
>
> Có những thứ mà tạo ra **hai cái là hỏng**: hai máy phát số thứ tự sẽ phát trùng số, hai bộ đếm sẽ đếm lệch nhau. **Singleton** bảo đảm một lớp chỉ có **đúng một đối tượng**, và ai cần cũng lấy được. Đây là pattern dễ viết nhất, bị hỏi nhiều nhất khi phỏng vấn, và cũng bị **dùng sai** nhiều nhất. Bài này dạy cả ba mặt đó.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết được Singleton từ con số không, hiểu lý do của từng chữ `private`, `static`
- [x] Chỉ ra vì sao bản "lười" hỏng khi có nhiều luồng, và bốn cách sửa
- [x] Biết Singleton có thể bị phá như thế nào, và cách chống
- [x] Phân biệt Singleton tự viết với bean singleton của Spring
- [x] Nói được vì sao nhiều người khuyên tránh Singleton, và nên thay bằng gì

**Bản đồ bài học:**

```mermaid
mindmap
  root((Singleton))
    Cách viết
      Constructor private
      Một ô static
      Phương thức lấy ra
    Nhiều luồng
      synchronized
      Khóa hai lần
      Holder
      Enum
    Bị phá
      Reflection
      Serialization
    Mặt trái
      Khó viết test
      Phụ thuộc ngầm
      Thay bằng tiêm vào
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Xóa thử **từng** từ khóa: bỏ `private` ở constructor thì chuyện gì xảy ra? Bỏ `static` thì sao? Hiểu vì sao cần từng chữ thì khỏi phải học thuộc.
> 2. Khi dạy, cho hai bạn cầm hai xấp số thứ tự riêng, cùng phát cho cả lớp. Chưa tới một phút sẽ có hai người cầm số 5.
> 3. Đi phỏng vấn, đừng dừng ở chỗ viết được code. Nói thêm một câu về **mặt trái** của nó là bạn đã hơn phần lớn ứng viên.

> [!NOTE]
> **Kiến thức cần có trước:** [`static` và `final`](../../java-core/basics/07-static-and-final.md), [Đóng gói](../../java-core/oop/02-encapsulation.md). Mục 4 cần biết luồng là gì ([bài Thread](../../java-core/multithreading/01-threads.md)). Chưa học thì đọc lướt mục đó.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ có phần kết quả đều đã được biên dịch và chạy thật bằng JDK 21, ví dụ có Spring thì chạy với Spring Framework 7 (muốn tự chạy thì dán vào một project Spring Boot).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bài toán: hai cái là hỏng](#1-bài-toán-hai-cái-là-hỏng)
2. [Viết Singleton trong ba bước](#2-viết-singleton-trong-ba-bước)
3. [Nhìn lại cấu trúc](#3-nhìn-lại-cấu-trúc)
4. [Tạo muộn, và rắc rối với nhiều luồng](#4-tạo-muộn-và-rắc-rối-với-nhiều-luồng)
5. [Singleton bị phá thế nào?](#5-singleton-bị-phá-thế-nào)
6. [Singleton trong Java và Spring](#6-singleton-trong-java-và-spring)
7. [Mặt trái của Singleton](#7-mặt-trái-của-singleton)
8. [Khi nào dùng, khi nào không?](#8-khi-nào-dùng-khi-nào-không)
9. [Ví dụ tổng hợp: phòng khám ba cửa](#9-ví-dụ-tổng-hợp-phòng-khám-ba-cửa)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Phòng khám nhỏ có một máy phát số thứ tự. Khách vào bấm nút, nhận số 1, 2, 3...

Phòng khám đông lên, giám đốc mua **thêm một máy** đặt ở cửa sau. Hai máy không nối với nhau. Sáng hôm đó:

- Bác Tư vào cửa trước, nhận số **5**.
- Cô Năm vào cửa sau, cũng nhận số **5**.
- Cô y tá gọi "số 5", hai người cùng đứng lên, và cãi nhau.

Lỗi không nằm ở cái máy. Máy nào cũng chạy đúng. Lỗi nằm ở chỗ **có hai cái**.

![Hai máy phát số độc lập phát trùng số 5, còn một máy dùng chung cho cả hai cửa thì không bao giờ trùng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/singleton-story.png)

Cách sửa: cả phòng khám chỉ có **một** máy, đặt ở giữa, cửa nào cũng tới đó lấy số. Muốn chắc chắn thì phải làm sao để **không ai mua thêm máy thứ hai được**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Instance (thể hiện)** | Một đối tượng được tạo ra từ lớp | Một cái máy cụ thể |
| **`getInstance()`** | Phương thức trả về đối tượng duy nhất | "Máy phát số ở đâu ạ?" |
| **Eager (tạo sớm)** | Tạo ngay khi lớp được nạp | Máy bật sẵn từ sáng |
| **Lazy (tạo muộn)** | Có người cần mới tạo | Có khách đầu tiên mới bật máy |
| **Thread-safe** | Nhiều luồng dùng cùng lúc vẫn đúng | Hai người bấm cùng lúc vẫn ra hai số |
| **Trạng thái toàn cục** | Dữ liệu mà bất kỳ đâu cũng đọc và sửa được | Cái bảng giữa sảnh, ai cũng viết lên được |
| **Dependency Injection** | Đưa thứ cần dùng vào từ bên ngoài | Người ta mang máy tới cho mình |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết được Singleton và biết vì sao viết như vậy |
| **Lần hai** | 4, 6, 7 | Viết đúng khi có nhiều luồng, hiểu Spring, biết mặt trái |
| **Khi ôn phỏng vấn** | 5, 8, 9 | Trả lời câu hỏi vặn về cách phá Singleton |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bài toán: hai cái là hỏng

Máy phát số viết như một lớp bình thường:

```java
class TicketMachine {
    private int last = 0;

    int next() {
        last++;
        return last;
    }
}

public class Main {
    public static void main(String[] args) {
        TicketMachine frontDoor = new TicketMachine();       // cửa trước
        TicketMachine backDoor = new TicketMachine();        // cửa sau

        System.out.println("Front door: " + frontDoor.next());
        System.out.println("Front door: " + frontDoor.next());
        System.out.println("Back door:  " + backDoor.next());
        System.out.println("Back door:  " + backDoor.next());
    }
}
```

**Kết quả:**

```text
Front door: 1
Front door: 2
Back door:  1
Back door:  2
```

Mỗi lần `new` là một đối tượng mới, có ô `last` riêng. Hai máy đếm độc lập nên phát trùng.

**Dặn nhau "đừng `new` hai lần" có được không?** Được cho tới khi có người mới vào nhóm. Quy tắc nằm trong đầu người thì sớm muộn cũng bị quên. Tốt hơn là viết sao cho `new` lần thứ hai **không biên dịch được**.

---

## 2. Viết Singleton trong ba bước

### 2.1. Bước 1: khóa cửa, không cho ai `new`

Đặt constructor là `private`:

```java
class TicketMachine {
    private int last = 0;

    private TicketMachine() {
    }
}

public class Main {
    public static void main(String[] args) {
        TicketMachine machine = new TicketMachine();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:10: error: TicketMachine() has private access in TicketMachine
        TicketMachine machine = new TicketMachine();
                                ^
```

Tốt, bên ngoài không tạo được nữa. Nhưng giờ thì **không ai** có máy để dùng.

### 2.2. Bước 2: lớp tự tạo một cái cho mình

`private` nghĩa là "chỉ trong lớp này mới gọi được". Vậy chính lớp đó sẽ tạo:

```java
class TicketMachine {
    private static final TicketMachine INSTANCE = new TicketMachine();

    private TicketMachine() {
    }
}
```

Từng chữ đều có lý do:

| Chữ | Vì sao cần |
| :--- | :--- |
| `private` | Không ai bên ngoài đụng trực tiếp vào ô này |
| `static` | Ô thuộc về **lớp**, không thuộc về đối tượng nào. Cả chương trình chỉ có một ô |
| `final` | Gán một lần rồi thôi, không ai thay bằng cái khác |

Nếu quên `static` thì sao? Mỗi `TicketMachine` sẽ chứa một `TicketMachine` khác, cái đó lại chứa một cái nữa... Tạo cái đầu tiên là tràn stack. Hơn nữa, chưa có đối tượng nào thì cũng chẳng có ô nào để mà đọc.

### 2.3. Bước 3: mở một lối lấy ra

```java
class TicketMachine {
    private static final TicketMachine INSTANCE = new TicketMachine();   // bước 2: tạo sẵn đúng một cái

    private int last = 0;

    private TicketMachine() {                                            // bước 1: khóa cửa
    }

    static TicketMachine getInstance() {                                 // bước 3: lối lấy ra
        return INSTANCE;
    }

    int next() {
        last++;
        return last;
    }
}

public class Main {
    public static void main(String[] args) {
        TicketMachine frontDoor = TicketMachine.getInstance();
        TicketMachine backDoor = TicketMachine.getInstance();

        System.out.println("Front door: " + frontDoor.next());
        System.out.println("Front door: " + frontDoor.next());
        System.out.println("Back door:  " + backDoor.next());
        System.out.println("Same machine? " + (frontDoor == backDoor));
    }
}
```

**Kết quả:**

```text
Front door: 1
Front door: 2
Back door:  3
Same machine? true
```

`getInstance()` phải là `static`, vì muốn gọi phương thức thường thì cần có đối tượng trước, mà đối tượng lại chính là thứ mình đang xin.

Hai biến `frontDoor` và `backDoor` là hai **tờ giấy ghi địa chỉ**, cùng ghi địa chỉ của một cái máy. Vì vậy `==` cho ra `true`.

![Hai biến frontDoor và backDoor cùng trỏ tới một đối tượng TicketMachine duy nhất trên heap](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/singleton-memory.png)

---

## 3. Nhìn lại cấu trúc

```mermaid
classDiagram
    class TicketMachine {
        -TicketMachine INSTANCE$
        -int last
        -TicketMachine()
        +getInstance()$ TicketMachine
        +next() int
    }
    FrontDoor ..> TicketMachine : getInstance()
    BackDoor ..> TicketMachine : getInstance()
```

(Dấu `$`, hiện ra thành gạch chân, là `static`.)

Singleton chỉ có **một** lớp. Mọi thứ nằm trong lớp đó: nó vừa làm việc của mình, vừa tự canh để chỉ có một.

Kiểu viết ở mục 2 gọi là **eager** (tạo sớm): đối tượng được tạo ngay khi lớp được nạp. Nó có ba điểm hay:

- Ngắn nhất, khó viết sai nhất.
- An toàn với nhiều luồng mà không cần làm gì thêm. JVM bảo đảm phần `static` của một lớp chỉ chạy **đúng một lần**, dù mười luồng cùng chạm vào ([bài nạp lớp](../../java-core/jvm/02-class-loading.md)).
- Đọc vào hiểu ngay.

> **Nếu chỉ nhớ một cách viết, hãy nhớ cách này.** Các cách ở mục 4 chỉ cần khi việc tạo đối tượng rất tốn công, và có khả năng không ai dùng tới.

---

## 4. Tạo muộn, và rắc rối với nhiều luồng

### 4.1. Bản lười ngây thơ

Giả sử tạo máy mất 100 ms (đọc cấu hình, mở kết nối). Muốn có người cần mới tạo:

```java
static TicketMachine getInstance() {
    if (instance == null) {                  // chưa có thì tạo
        instance = new TicketMachine();
    }
    return instance;                         // có rồi thì trả về
}
```

Đọc thì rất hợp lý. Thử cho 10 luồng gọi cùng lúc, và đếm xem constructor chạy mấy lần:

```java
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicInteger;

class TicketMachine {
    static final AtomicInteger created = new AtomicInteger();    // đếm số máy đã tạo

    private static TicketMachine instance;

    private TicketMachine() {
        created.incrementAndGet();
        try {
            Thread.sleep(100);                                   // giả lập việc khởi tạo tốn thời gian
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    static TicketMachine getInstance() {
        if (instance == null) {
            instance = new TicketMachine();
        }
        return instance;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        CountDownLatch start = new CountDownLatch(1);            // vạch xuất phát chung
        Thread[] threads = new Thread[10];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = new Thread(() -> {
                try {
                    start.await();
                } catch (InterruptedException e) {
                    return;
                }
                TicketMachine.getInstance();
            });
            threads[i].start();
        }
        start.countDown();                                       // cả 10 luồng cùng chạy
        for (Thread t : threads) {
            t.join();
        }
        System.out.println("Machines created: " + TicketMachine.created.get());
    }
}
```

**Kết quả:**

```text
Machines created: 10
```

Mười máy! (Máy bạn có thể ra số khác một chút, nhưng gần như chắc chắn lớn hơn 1.) Chuyện gì đã xảy ra:

| Thời điểm | Luồng 1 | Luồng 2 |
| :---: | :--- | :--- |
| 1 | `instance == null`? Đúng | |
| 2 | Bắt đầu tạo (mất 100 ms) | `instance == null`? **Vẫn đúng**, vì luồng 1 chưa gán xong |
| 3 | Gán `instance` là máy A | Đang tạo máy B |
| 4 | Dùng máy A | Gán đè `instance` là máy B |

Giữa lúc **kiểm tra** và lúc **gán** có một khe hở, và luồng khác chui vào đó. Đây là lỗi race condition quen thuộc, chỉ khác là lần này nó sinh ra thêm đối tượng.

### 4.2. Cách 1: `synchronized` cả phương thức

```java
static synchronized TicketMachine getInstance() {
    if (instance == null) {
        instance = new TicketMachine();
    }
    return instance;
}
```

Mỗi lúc chỉ một luồng được vào. Đúng, và rất dễ hiểu. Điểm trừ: chỉ **lần đầu tiên** mới cần khóa, vậy mà cả triệu lần gọi sau vẫn phải xin khóa.

### 4.3. Cách 2: kiểm tra hai lần (double-checked locking)

Ý tưởng: đã có rồi thì khỏi khóa. Chưa có thì khóa, và **kiểm tra lại lần nữa** bên trong.

```java
class TicketMachine {
    private static volatile TicketMachine instance;          // volatile là BẮT BUỘC

    private TicketMachine() {
    }

    static TicketMachine getInstance() {
        if (instance == null) {                              // lần 1: có rồi thì đi luôn, không khóa
            synchronized (TicketMachine.class) {
                if (instance == null) {                      // lần 2: có thể luồng trước vừa tạo xong
                    instance = new TicketMachine();
                }
            }
        }
        return instance;
    }
}
```

Hai câu hỏi hay bị vặn:

- **Vì sao phải kiểm tra lần 2?** Luồng 2 có thể đang đứng chờ khóa trong lúc luồng 1 tạo. Vào được bên trong rồi thì máy đã có, không kiểm tra lại là tạo thêm cái nữa.
- **Vì sao cần `volatile`?** `instance = new TicketMachine()` thật ra gồm nhiều bước: xin chỗ, chạy constructor, gán địa chỉ. Máy được phép **đổi thứ tự** hai bước cuối. Không có `volatile`, luồng khác có thể thấy `instance` khác `null` trong khi constructor **chưa chạy xong**, và dùng một đối tượng còn dang dở. Xem kỹ ở [bài volatile](../../java-core/multithreading/03-volatile-and-atomic.md).

Cách này đúng, nhưng dài và dễ sai. Quên một chữ `volatile` là có lỗi mà nhiều năm mới xảy ra một lần.

### 4.4. Cách 3: lớp Holder (nên dùng khi cần tạo muộn)

Nhờ luôn JVM canh hộ:

```java
class TicketMachine {
    private TicketMachine() {
        System.out.println("  (machine is created)");
    }

    private static class Holder {                                    // lớp con này chưa ai đụng tới thì chưa nạp
        static final TicketMachine INSTANCE = new TicketMachine();
    }

    static TicketMachine getInstance() {
        return Holder.INSTANCE;                                      // lần đầu chạm vào Holder: JVM nạp nó
    }

    static String clinicName() {
        return "Happy Clinic";
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(TicketMachine.clinicName());              // dùng lớp, nhưng chưa cần máy
        System.out.println("Asking for the machine...");
        TicketMachine.getInstance();
        TicketMachine.getInstance();
        System.out.println("Done");
    }
}
```

**Kết quả:**

```text
Happy Clinic
Asking for the machine...
  (machine is created)
Done
```

Nhìn kết quả: gọi `clinicName()` thì máy **chưa** được tạo. Tới `getInstance()` lần đầu mới tạo, và chỉ một lần. Không khóa, không `volatile`, mà vẫn muộn và vẫn an toàn.

### 4.5. Cách 4: enum

```java
enum TicketMachine {
    INSTANCE;                                    // đúng một hằng, tức là đúng một đối tượng

    private int last = 0;

    synchronized int next() {
        last++;
        return last;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(TicketMachine.INSTANCE.next());
        System.out.println(TicketMachine.INSTANCE.next());
    }
}
```

**Kết quả:**

```text
1
2
```

Java bảo đảm mỗi hằng của enum chỉ có một đối tượng. Đây là cách **chống phá tốt nhất** (xem mục 5), được Joshua Bloch khuyên dùng trong cuốn *Effective Java*. Điểm trừ: enum không kế thừa lớp khác được, và nhiều người thấy lạ mắt.

### 4.6. So sánh các cách

| Cách | Tạo muộn? | An toàn nhiều luồng? | Nên dùng khi |
| :--- | :---: | :---: | :--- |
| **Eager** (mục 2) | Không | Có | **Mặc định** |
| Lười ngây thơ (4.1) | Có | **Không** | Không bao giờ |
| `synchronized` (4.2) | Có | Có | Ít khi, đơn giản là chính |
| Kiểm tra hai lần (4.3) | Có | Có, nếu có `volatile` | Đọc code cũ, trả lời phỏng vấn |
| **Holder** (4.4) | Có | Có | Cần tạo muộn |
| **Enum** (4.5) | Không | Có | Cần chống phá tuyệt đối |

> [!WARNING]
> "Singleton an toàn với nhiều luồng" chỉ nói về việc **tạo ra**. Còn việc **dùng** thì khác: phương thức `next()` với `last++` vẫn đếm sai nếu nhiều luồng cùng gọi, dù chỉ có một đối tượng. Phải thêm `synchronized` cho `next()`, hoặc dùng `AtomicInteger`.

---

## 5. Singleton bị phá thế nào?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Reflection mở khóa `private`

```java
import java.lang.reflect.Constructor;

class TicketMachine {
    private static final TicketMachine INSTANCE = new TicketMachine();

    private TicketMachine() {
    }

    static TicketMachine getInstance() {
        return INSTANCE;
    }
}

enum SafeMachine {
    INSTANCE
}

public class Main {
    public static void main(String[] args) throws Exception {
        Constructor<TicketMachine> door = TicketMachine.class.getDeclaredConstructor();
        door.setAccessible(true);                                         // cạy cửa
        TicketMachine second = door.newInstance();
        System.out.println("Still one? " + (second == TicketMachine.getInstance()));

        try {
            Constructor<?> enumDoor = SafeMachine.class.getDeclaredConstructors()[0];
            enumDoor.setAccessible(true);
            enumDoor.newInstance("HACK", 1);
        } catch (IllegalArgumentException e) {
            System.out.println("Enum says: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Still one? false
Enum says: Cannot reflectively create enum objects
```

Lớp thường bị cạy ra được. Enum thì Java **cấm hẳn**. Muốn lớp thường cũng chống được thì trong constructor kiểm tra: đã có `INSTANCE` rồi mà còn chạy vào đây thì ném lỗi.

### 5.2. Ghi ra file rồi đọc lại

Nếu Singleton cài đặt `Serializable`, mỗi lần đọc từ file lên là một đối tượng **mới**, không đi qua constructor. Cách chữa là thêm phương thức `readResolve` trả về `INSTANCE`. Enum thì không bị ([bài Serialization](../../java-core/file-io/04-serialization.md)).

### 5.3. Có cần lo không?

Ở ứng dụng bình thường thì không. Người viết `setAccessible(true)` là cố tình, và họ phá được rất nhiều thứ khác nữa. Biết để trả lời phỏng vấn, và để hiểu vì sao enum được khen.

---

## 6. Singleton trong Java và Spring

### 6.1. Trong Java

`Runtime.getRuntime()` là Singleton thật: mỗi chương trình đang chạy chỉ có một môi trường, nên chỉ có một đối tượng `Runtime`.

### 6.2. Bean của Spring thì khác

Trong Spring Boot, mỗi `@Service`, `@Component` mặc định cũng chỉ có một đối tượng. Nhưng **không phải** nhờ `private` constructor. Bạn vẫn `new` thoải mái. Spring chỉ đơn giản là **tự tạo một cái, giữ lại, và đưa đúng cái đó** cho mọi nơi cần:

```java
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.stereotype.Component;

@Component
class TicketMachine {                                  // một lớp hoàn toàn bình thường
}

@Component
class FrontDoor {
    final TicketMachine machine;

    FrontDoor(TicketMachine machine) {
        this.machine = machine;
    }
}

@Component
class BackDoor {
    final TicketMachine machine;

    BackDoor(TicketMachine machine) {
        this.machine = machine;
    }
}

public class Main {
    public static void main(String[] args) {
        try (var spring = new AnnotationConfigApplicationContext(TicketMachine.class, FrontDoor.class, BackDoor.class)) {
            TicketMachine front = spring.getBean(FrontDoor.class).machine;
            TicketMachine back = spring.getBean(BackDoor.class).machine;
            System.out.println("Spring gives the same one? " + (front == back));
            System.out.println("Can we still use new?      " + (new TicketMachine() != front));
        }
    }
}
```

**Kết quả:**

```text
Spring gives the same one? true
Can we still use new?      true
```

| | Singleton tự viết | Bean singleton của Spring |
| :--- | :--- | :--- |
| Ai bảo đảm chỉ có một? | Chính lớp đó | Spring |
| `new` thêm được không? | Không | Được, nhưng không ai làm |
| Một trong phạm vi nào? | Cả chương trình | Một `ApplicationContext` |
| Nơi dùng lấy bằng cách nào? | Tự gọi `getInstance()` | Được **đưa vào** qua constructor |
| Viết test | Khó | Dễ, `new` với đồ giả |

> [!CAUTION]
> Bean chỉ có **một**, mà trăm người dùng cùng gọi. Vì vậy **đừng để dữ liệu của từng người trong thuộc tính của `@Service`**. Người này ghi đè người kia. Xem thêm [phạm vi của bean](../../spring-boot/core/06-bean-scopes.md).

---

## 7. Mặt trái của Singleton

### 7.1. Phụ thuộc ngầm

Nhìn chữ ký này, bạn có biết nó cần gì không?

```java
class Reception {
    String welcome(String patient) {
        return patient + " gets number " + TicketMachine.getInstance().next();
    }
}
```

Từ bên ngoài, `Reception` trông như không cần gì. Bên trong thì lén dùng `TicketMachine`. Phải đọc từng dòng mới biết. Lớp nào cũng lén như vậy thì cả chương trình dính vào nhau mà không ai thấy.

### 7.2. Test này làm hỏng test kia

Singleton sống suốt chương trình, nên trạng thái của nó **còn sót lại**:

```java
class TicketMachine {
    private static final TicketMachine INSTANCE = new TicketMachine();
    private int last = 0;

    private TicketMachine() {
    }

    static TicketMachine getInstance() {
        return INSTANCE;
    }

    int next() {
        return ++last;
    }
}

class Reception {
    String welcome(String patient) {
        return patient + " gets number " + TicketMachine.getInstance().next();
    }
}

public class Main {
    static void check(String name, String actual, String expected) {
        System.out.println(name + ": " + (actual.equals(expected) ? "PASS" : "FAIL, got '" + actual + "'"));
    }

    public static void main(String[] args) {
        check("test 1", new Reception().welcome("An"), "An gets number 1");
        check("test 2", new Reception().welcome("Binh"), "Binh gets number 1");
    }
}
```

**Kết quả:**

```text
test 1: PASS
test 2: FAIL, got 'Binh gets number 2'
```

Hai bài test đều viết đúng. Chạy riêng từng cái thì cả hai đều qua. Chạy chung thì cái sau hỏng, vì cái trước đã lấy mất số 1. Đổi thứ tự thì đổi cái bị hỏng.

### 7.3. Cách thay thế: tạo một cái, rồi đưa vào

"Chỉ cần một" không có nghĩa là "phải dùng Singleton". Cứ tạo **một** cái ở `main`, rồi đưa cho ai cần:

```java
class TicketMachine {                                    // lớp bình thường, không có gì static
    private int last = 0;

    int next() {
        return ++last;
    }
}

class Reception {
    private final TicketMachine machine;

    Reception(TicketMachine machine) {                   // nói rõ: tôi cần một cái máy
        this.machine = machine;
    }

    String welcome(String patient) {
        return patient + " gets number " + machine.next();
    }
}

public class Main {
    static void check(String name, String actual, String expected) {
        System.out.println(name + ": " + (actual.equals(expected) ? "PASS" : "FAIL"));
    }

    public static void main(String[] args) {
        TicketMachine shared = new TicketMachine();                       // chương trình thật: một cái dùng chung
        System.out.println(new Reception(shared).welcome("Front door"));
        System.out.println(new Reception(shared).welcome("Back door"));

        check("test 1", new Reception(new TicketMachine()).welcome("An"), "An gets number 1");     // test: máy mới
        check("test 2", new Reception(new TicketMachine()).welcome("Binh"), "Binh gets number 1"); // sạch sẽ
    }
}
```

**Kết quả:**

```text
Front door gets number 1
Back door gets number 2
test 1: PASS
test 2: PASS
```

Chương trình thật vẫn chỉ có một máy, vẫn không trùng số. Nhưng test thì mỗi bài một máy mới. Đây chính là **Dependency Injection**, và Spring làm giúp bạn phần "tạo ở `main` rồi đưa đi khắp nơi".

---

## 8. Khi nào dùng, khi nào không?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Nên dùng Singleton tự viết | Không nên |
| :--- | :--- |
| Chương trình nhỏ, không có Spring | Đang dùng Spring: cứ để Spring quản lý |
| Thứ đó **thật sự** không thể có hai: máy phát số, một thiết bị phần cứng | Chỉ vì "tiện lấy ở mọi nơi" |
| Không có dữ liệu thay đổi, hoặc rất ít | Có nhiều dữ liệu thay đổi, nhiều nơi cùng sửa |
| Không cần thay bằng đồ giả khi test | Cần test nhiều |

**Phân biệt với lớp toàn `static`** (như `Math`):

| | Singleton | Lớp toàn `static` |
| :--- | :--- | :--- |
| Có đối tượng thật không? | Có | Không |
| Cài đặt interface, truyền làm tham số? | Được | Không |
| Tạo muộn? | Được | Không có gì để tạo |
| Hợp cho | Thứ có trạng thái, có tài nguyên | Vài hàm tính toán, không nhớ gì |

---

## 9. Ví dụ tổng hợp: phòng khám ba cửa

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Máy phát số thật: tạo muộn, an toàn khi nhiều cửa cùng lấy số, sang ngày mới thì quay về 1. Cho ba cửa cùng lấy, tổng cộng 3.000 số, rồi kiểm tra có số nào trùng không:

```java
import java.time.LocalDate;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

final class TicketMachine {                                     // final: không ai kế thừa để lách
    private LocalDate day;
    private int last;

    private TicketMachine() {
        day = LocalDate.of(2026, 12, 27);
    }

    private static class Holder {
        static final TicketMachine INSTANCE = new TicketMachine();
    }

    static TicketMachine getInstance() {
        return Holder.INSTANCE;
    }

    synchronized int next(LocalDate today) {                    // đọc, so, cộng: phải liền một mạch
        if (!today.equals(day)) {
            day = today;
            last = 0;
        }
        return ++last;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        LocalDate sunday = LocalDate.of(2026, 12, 27);
        Set<Integer> numbers = ConcurrentHashMap.newKeySet();
        Runnable door = () -> {
            for (int i = 0; i < 1_000; i++) {
                int number = TicketMachine.getInstance().next(sunday);
                if (!numbers.add(number)) {
                    System.out.println("Duplicate: " + number);
                }
            }
        };
        Thread[] doors = {new Thread(door), new Thread(door), new Thread(door)};
        for (Thread t : doors) {
            t.start();
        }
        for (Thread t : doors) {
            t.join();
        }
        System.out.println("Different numbers: " + numbers.size());
        System.out.println("Next one today:    " + TicketMachine.getInstance().next(sunday));
        System.out.println("Next one tomorrow: " + TicketMachine.getInstance().next(sunday.plusDays(1)));
    }
}
```

**Kết quả:**

```text
Different numbers: 3000
Next one today:    3001
Next one tomorrow: 1
```

- **Holder** lo việc chỉ tạo một máy.
- **`synchronized`** ở `next` lo việc đếm đúng. Hai việc khác nhau, thiếu cái nào cũng hỏng.
- Ngày được **đưa vào** qua tham số, thay vì gọi `LocalDate.now()` bên trong. Nhờ vậy thử được chuyện "sang ngày mới" mà không phải chờ tới mai.

---

## 10. Đoán kết quả

### 10.1. Bao nhiêu lần?

```java
class Config {
    static final Config INSTANCE = new Config();

    Config() {
        System.out.println("created");
    }
}

public class Main {
    public static void main(String[] args) {
        Config a = Config.INSTANCE;
        Config b = new Config();
        System.out.println(a == b);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

In ra `created` **hai lần**, rồi `false`.

Quên `private` ở constructor, nên ai cũng `new` được. Đây không phải Singleton, chỉ là "có sẵn một cái cho ai muốn dùng".

</details>

### 10.2. Sửa một bên

`Settings` là Singleton, có thuộc tính `volume`. Biến `a` và `b` đều lấy từ `getInstance()`. Gọi `a.setVolume(80)`, rồi in `b.getVolume()`. Ra gì?

<details>
<summary><b>Xem đáp án</b></summary>

**80.** `a` và `b` là hai tên gọi của cùng một đối tượng. Đây vừa là lý do dùng Singleton, vừa là lý do nó nguy hiểm: ai cũng sửa được, và không ai biết ai vừa sửa.

</details>

### 10.3. Bỏ một chữ

Trong bản kiểm tra hai lần ở mục 4.3, bỏ chữ `volatile`. Chương trình có báo lỗi không?

<details>
<summary><b>Xem đáp án</b></summary>

Không báo lỗi biên dịch, và chạy thử hầu như luôn đúng. Lỗi chỉ lộ ra **rất hiếm**, khi một luồng thấy `instance` khác `null` nhưng constructor chưa chạy xong. Loại lỗi này gần như không thể dò lại, nên tốt nhất là tránh cách viết này và dùng Holder.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên `private` ở constructor | Ai cũng `new` được, không còn là Singleton |
| 2 | Bản lười không khóa, dùng trong web | Nhiều luồng tạo ra nhiều đối tượng |
| 3 | Kiểm tra hai lần mà thiếu `volatile` | Lỗi cực hiếm, cực khó tìm. Dùng Holder |
| 4 | Tưởng Singleton thì tự động an toàn khi dùng | Phương thức bên trong vẫn phải tự lo `synchronized` hoặc `Atomic` |
| 5 | Dùng Singleton cho tiện, như biến toàn cục | Mọi lớp dính vào nhau, khó test |
| 6 | Viết `getInstance()` trong dự án Spring | Thừa. Bean đã chỉ có một, cứ nhận qua constructor |
| 7 | Để dữ liệu của từng người dùng trong Singleton | Người này thấy dữ liệu của người kia |
| 8 | Singleton có `Map` cứ thêm mà không xóa | Rò rỉ bộ nhớ, vì nó sống suốt chương trình |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Singleton** bảo đảm một lớp chỉ có đúng một đối tượng, và cho một lối chung để lấy nó.
> - **Ba phần:** constructor `private`, một ô `private static final`, một phương thức `static getInstance()`.
> - **Mặc định** viết kiểu eager. Cần tạo muộn thì dùng **Holder**. Cần chống phá thì dùng **enum**.
> - **Bản lười ngây thơ** hỏng khi có nhiều luồng, vì giữa kiểm tra và gán có khe hở.
> - **Kiểm tra hai lần** phải có `volatile`.
> - **Mặt trái:** phụ thuộc ngầm, trạng thái còn sót, khó test. Thay bằng cách tạo một cái rồi đưa vào qua constructor.
> - **Spring** đã bảo đảm mỗi bean chỉ có một, không cần tự viết.

**Trả lời phỏng vấn trong 30 giây:** *"Singleton bảo đảm một lớp chỉ có một đối tượng, bằng cách để constructor private và giữ đối tượng đó trong một biến static. Em thường viết kiểu eager, hoặc dùng lớp Holder nếu muốn tạo muộn mà vẫn an toàn với nhiều luồng. Nhược điểm là nó tạo ra phụ thuộc ngầm và khó viết test, nên trong dự án Spring em không tự viết Singleton mà để Spring quản lý bean, rồi nhận qua constructor."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Nhật ký chung

Viết Singleton `Logger` kiểu eager, có `log(String message)` in ra số thứ tự và nội dung, ví dụ `#1 start`. Gọi từ hai nơi khác nhau, số thứ tự phải nối tiếp.

<details>
<summary><b>Gợi ý</b></summary>

Ba bước ở mục 2, thêm một biến đếm **không** `static`. Vì chỉ có một đối tượng nên biến thường cũng chỉ có một.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Logger {
    private static final Logger INSTANCE = new Logger();
    private int count = 0;

    private Logger() {
    }

    static Logger getInstance() {
        return INSTANCE;
    }

    synchronized void log(String message) {
        count++;
        System.out.println("#" + count + " " + message);
    }
}

public class Main {
    static void openShop() {
        Logger.getInstance().log("shop opened");
    }

    static void sell() {
        Logger.getInstance().log("sold a cake");
    }

    public static void main(String[] args) {
        openShop();
        sell();
        sell();
    }
}
```

**Kết quả:**

```text
#1 shop opened
#2 sold a cake
#3 sold a cake
```

`log` có `synchronized` để hai luồng cùng ghi không bị trùng số.

</details>

### 13.2. Vừa: Tìm ba lỗi

Đoạn code này có ba lỗi. Tìm và sửa:

```java
public class Database {
    public static Database instance;
    private int queries = 0;

    Database() {
        System.out.println("connecting...");
    }

    public static Database getInstance() {
        if (instance == null) {
            instance = new Database();
        }
        return instance;
    }

    public void query(String sql) {
        queries++;
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Ai `new` được? Ai gán lại `instance` được? Hai luồng cùng gọi thì sao?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **Constructor không `private`:** lớp cùng package vẫn `new` được.
2. **`instance` là `public` và không `final`:** ai cũng viết được `Database.instance = null`.
3. **Bản lười không an toàn** với nhiều luồng. Ngoài ra `queries++` cũng vậy.

```java
import java.util.concurrent.atomic.AtomicInteger;

final class Database {
    private final AtomicInteger queries = new AtomicInteger();

    private Database() {
        System.out.println("connecting...");
    }

    private static class Holder {
        static final Database INSTANCE = new Database();
    }

    static Database getInstance() {
        return Holder.INSTANCE;
    }

    void query(String sql) {
        queries.incrementAndGet();
    }

    int queries() {
        return queries.get();
    }
}

public class Main {
    public static void main(String[] args) {
        Database.getInstance().query("SELECT 1");
        Database.getInstance().query("SELECT 2");
        System.out.println(Database.getInstance().queries() + " queries");
    }
}
```

**Kết quả:**

```text
connecting...
2 queries
```

</details>

### 13.3. Khó: Bỏ Singleton đi

Lớp dưới đây dùng Singleton `Clock` nên không test được chuyện "sau 22 giờ thì từ chối". Sửa để test được cả hai trường hợp mà không phải chờ tới tối:

```java
class Shop {
    String order(String item) {
        if (SystemClock.getInstance().hour() >= 22) {
            return "closed";
        }
        return "ok: " + item;
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`Shop` không cần biết giờ lấy từ đâu, chỉ cần **hỏi được giờ**. Interface một phương thức, đưa vào qua constructor.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.LocalTime;

interface HourSource {
    int hour();
}

class Shop {
    private final HourSource clock;

    Shop(HourSource clock) {
        this.clock = clock;
    }

    String order(String item) {
        return clock.hour() >= 22 ? "closed" : "ok: " + item;
    }
}

public class Main {
    public static void main(String[] args) {
        Shop real = new Shop(() -> LocalTime.now().getHour());        // chạy thật
        System.out.println("real shop is ready: " + (real != null));

        System.out.println("at 10h: " + new Shop(() -> 10).order("tea"));      // test: giờ giả
        System.out.println("at 23h: " + new Shop(() -> 23).order("tea"));
    }
}
```

**Kết quả:**

```text
real shop is ready: true
at 10h: ok: tea
at 23h: closed
```

Java có sẵn lớp `java.time.Clock` cho đúng mục đích này. Cả chương trình vẫn có thể dùng chung một `Clock`, nhưng nó được **đưa vào** chứ không phải tự đi lấy.

</details>

---

## 14. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Singleton là gì?</summary>

Là pattern bảo đảm một lớp chỉ có đúng một đối tượng, và cung cấp một lối chung để lấy đối tượng đó.

</details>

<details>
<summary><b>Câu 2:</b> Singleton thuộc nhóm nào?</summary>

Nhóm khởi tạo, vì nó kiểm soát việc tạo đối tượng.

</details>

<details>
<summary><b>Câu 3:</b> Khi nào thật sự cần chỉ một đối tượng?</summary>

Khi có hai cái thì sai, ví dụ hai máy phát số sẽ phát trùng, hoặc khi nó đại diện cho một thứ duy nhất như môi trường đang chạy.

</details>

<details>
<summary><b>Câu 4:</b> Ba phần của một Singleton là gì?</summary>

Constructor `private`, một biến `static` giữ đối tượng duy nhất, và một phương thức `static` để lấy nó ra.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao constructor phải là <code>private</code>?</summary>

Để bên ngoài không `new` được. Chỉ chính lớp đó mới tạo được đối tượng.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao biến giữ đối tượng phải là <code>static</code>?</summary>

Để nó thuộc về lớp, cả chương trình chỉ có một ô, và có sẵn trước khi có đối tượng nào.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao <code>getInstance()</code> phải là <code>static</code>?</summary>

Vì muốn gọi phương thức thường thì phải có đối tượng trước, mà đối tượng chính là thứ đang cần lấy.

</details>

### Các cách viết

<details>
<summary><b>Câu 8:</b> Eager và lazy khác nhau thế nào?</summary>

Eager tạo ngay khi lớp được nạp. Lazy chờ tới lần đầu có người cần mới tạo.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao kiểu eager an toàn với nhiều luồng?</summary>

JVM bảo đảm phần khởi tạo `static` của một lớp chỉ chạy đúng một lần, kể cả khi nhiều luồng cùng chạm vào.

</details>

<details>
<summary><b>Câu 10:</b> Bản lười ngây thơ hỏng ở đâu?</summary>

Giữa lúc kiểm tra `null` và lúc gán có khe hở. Nhiều luồng cùng thấy `null` nên cùng tạo.

</details>

<details>
<summary><b>Câu 11:</b> <code>synchronized</code> cả phương thức <code>getInstance()</code> có nhược điểm gì?</summary>

Chỉ lần đầu mới cần khóa, nhưng mọi lần gọi sau vẫn phải xin khóa.

</details>

<details>
<summary><b>Câu 12:</b> Double-checked locking kiểm tra hai lần để làm gì?</summary>

Lần đầu để khỏi khóa khi đã có. Lần hai, sau khi vào khóa, vì luồng khác có thể vừa tạo xong trong lúc mình chờ.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao double-checked locking phải có <code>volatile</code>?</summary>

Để luồng khác không thấy một đối tượng mà constructor chưa chạy xong, do máy có thể đổi thứ tự các bước.

</details>

<details>
<summary><b>Câu 14:</b> Cách dùng lớp Holder hoạt động ra sao?</summary>

Lớp lồng bên trong chỉ được nạp khi có người chạm vào. Lúc đó JVM tạo đối tượng đúng một lần, nên vừa muộn vừa an toàn mà không cần khóa.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao enum được khen là cách viết Singleton tốt?</summary>

Java bảo đảm mỗi hằng chỉ có một đối tượng, cấm tạo thêm bằng reflection, và đọc lại từ file cũng không sinh ra cái mới.

</details>

<details>
<summary><b>Câu 16:</b> Nên chọn cách viết nào?</summary>

Mặc định dùng eager. Cần tạo muộn thì dùng Holder. Cần chống phá thì dùng enum.

</details>

### Bẫy

<details>
<summary><b>Câu 17:</b> Reflection phá Singleton thế nào?</summary>

Lấy constructor `private` ra, gọi `setAccessible(true)`, rồi tạo thêm đối tượng.

</details>

<details>
<summary><b>Câu 18:</b> Serialization phá Singleton thế nào?</summary>

Mỗi lần đọc từ file lên là một đối tượng mới, không đi qua constructor. Thêm `readResolve` trả về đối tượng sẵn có để chữa.

</details>

<details>
<summary><b>Câu 19:</b> Singleton an toàn khi tạo thì các phương thức của nó có tự an toàn không?</summary>

Không. Nếu phương thức có đọc rồi sửa dữ liệu chung thì vẫn phải dùng `synchronized` hoặc lớp `Atomic`.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao Singleton giữ một <code>Map</code> cứ lớn dần là nguy hiểm?</summary>

Singleton sống suốt chương trình nên mọi thứ trong `Map` không bao giờ được dọn, dẫn tới rò rỉ bộ nhớ.

</details>

### Mặt trái và thay thế

<details>
<summary><b>Câu 21:</b> Vì sao nói Singleton tạo ra phụ thuộc ngầm?</summary>

Lớp dùng nó gọi `getInstance()` ở bên trong, nên nhìn từ ngoài không biết nó cần gì.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao Singleton gây khó cho việc viết test?</summary>

Trạng thái của nó còn sót từ bài test này sang bài test kia, và không thay được bằng đồ giả.

</details>

<details>
<summary><b>Câu 23:</b> Muốn chỉ có một đối tượng mà không dùng Singleton thì làm sao?</summary>

Tạo một cái ở nơi bắt đầu chương trình rồi đưa vào qua constructor cho những lớp cần nó.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao nhiều người gọi Singleton là anti-pattern?</summary>

Vì nó hay bị dùng như biến toàn cục cho tiện, làm các lớp dính chặt vào nhau.

</details>

<details>
<summary><b>Câu 25:</b> Singleton khác lớp toàn phương thức <code>static</code> ở chỗ nào?</summary>

Singleton là đối tượng thật, nên cài đặt được interface, truyền được làm tham số và tạo muộn được. Lớp toàn `static` thì không.

</details>

### Trong Spring

<details>
<summary><b>Câu 26:</b> Bean singleton của Spring khác Singleton tự viết ở điểm nào?</summary>

Spring là người giữ cho chỉ có một, trong phạm vi một `ApplicationContext`. Bản thân lớp vẫn bình thường và vẫn `new` được.

</details>

<details>
<summary><b>Câu 27:</b> Trong dự án Spring có nên viết <code>getInstance()</code> không?</summary>

Không. Đánh dấu lớp là bean rồi nhận qua constructor, vừa chỉ có một vừa dễ test.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao không để dữ liệu riêng của người dùng trong thuộc tính của <code>@Service</code>?</summary>

Bean chỉ có một mà nhiều người cùng dùng, nên người sau ghi đè dữ liệu của người trước.

</details>

<details>
<summary><b>Câu 29:</b> Kể một Singleton có sẵn trong Java.</summary>

`Runtime.getRuntime()`, luôn trả về cùng một đối tượng đại diện cho môi trường đang chạy.

</details>

<details>
<summary><b>Câu 30:</b> Khi phỏng vấn hỏi về Singleton, nên nói thêm điều gì ngoài code?</summary>

Nói về nhiều luồng, về mặt trái là khó test, và cách thay thế bằng Dependency Injection.

</details>

---

| [« Bài mở đầu](../01-overview.md) | [Về đầu trang](#bài-1-singleton-cả-chương-trình-chỉ-có-một) | [Bài 2: Factory Method »](./02-factory-method.md) |
| :--- | :---: | ---: |
