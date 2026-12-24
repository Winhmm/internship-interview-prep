# Bài 2: Mỗi lúc một người (synchronized)

> **Java Core · Đa luồng · Bài 2/10**
>
> Hai luồng, mỗi luồng cộng 1 đúng một triệu lần. Kết quả phải là 2.000.000. Chạy thử: 1.748.983. Chạy lại: 1.836.465. Không có exception, không có cảnh báo, chỉ có con số **sai mỗi lần một kiểu**. Lỗi này tên là **race condition**, loại lỗi khó tìm nhất của lập trình, vì trên máy bạn thì đúng, lên máy chủ thì sai. Bài này cho bạn thấy nó tận mắt, hiểu vì sao, rồi sửa bằng `synchronized`.

**Sau bài này bạn sẽ nắm được:**

- [x] Tự tay tạo ra một race condition và giải thích từng bước
- [x] Nhận ra hai kiểu hay gặp: đọc rồi ghi, và kiểm tra rồi làm
- [x] Dùng `synchronized` với phương thức và với khối lệnh
- [x] Biết đang khóa **đối tượng nào**, và vì sao khóa nhầm thì vô dụng
- [x] Giữ khóa ngắn để chương trình không chậm đi
- [x] Biết khi nào không cần khóa

**Bản đồ bài học:**

```mermaid
mindmap
  root((synchronized))
    Vấn đề
      Đọc rồi ghi
      Kiểm tra rồi làm
      Khe hở ở giữa
    Cách khóa
      Phương thức
      Khối lệnh
      Khóa gắn với đối tượng
    Khóa cho đúng
      Cùng một chìa
      Cả đọc lẫn ghi
      private final
    Khóa cho nhanh
      Giữ thật ngắn
    Không cần khóa
      Biến cục bộ
      Bất biến
      Mỗi luồng một phần
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **phòng thay đồ có một chìa khóa**: ai cầm chìa thì vào, người khác đứng chờ ngoài cửa.
> 2. Khi dạy, viết số 100 lên bảng, gọi hai học sinh cùng lên: "đọc số, về chỗ cộng thêm 10, rồi lên ghi lại". Nếu cả hai đọc trước khi có ai ghi, bảng ghi 110 thay vì 120. Cả lớp hiểu ngay trong một phút.
> 3. Khi đọc code, đừng hỏi "chỗ này có chạy đúng không?", hãy hỏi "nếu có người **chen vào giữa hai dòng này** thì sao?".

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Thread](./01-threads.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21 trên máy 2 lõi. Những ví dụ cố tình sai sẽ cho **con số khác nhau mỗi lần chạy**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Lỗi nằm ở đâu?](#1-lỗi-nằm-ở-đâu)
2. [synchronized](#2-synchronized)
3. [Khóa cho đúng](#3-khóa-cho-đúng)
4. [Khóa cho nhanh](#4-khóa-cho-nhanh)
5. [Không dùng chung thì khỏi khóa](#5-không-dùng-chung-thì-khỏi-khóa)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: đặt ghế xem phim](#8-ví-dụ-tổng-hợp-đặt-ghế-xem-phim)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán phở của chú Bình có một **cuốn sổ quỹ**. Trang cuối ghi: *"Trong két: 1.000.000đ"*.

Mười hai giờ trưa, quán đông. Cô Lan thu của bàn 3 được 100.000đ. Anh Tú thu của bàn 7 được 50.000đ. Cả hai cùng chạy tới quầy.

- Cô Lan nhìn sổ: 1.000.000. Quay ra lấy bút, nhẩm: thành 1.100.000.
- Anh Tú nhìn sổ: vẫn 1.000.000. Nhẩm: thành 1.050.000.
- Cô Lan ghi: **1.100.000**.
- Anh Tú ghi đè: **1.050.000**.

Trong két có 1.150.000, trên sổ chỉ có 1.050.000. **Mất 100.000 trên giấy tờ.** Không ai làm sai việc của mình. Không ai gian lận. Tối đó chú Bình đếm lại ba lần mà không hiểu vì sao.

Hôm sau, chú treo cuốn sổ trong một phòng nhỏ có **một chìa khóa duy nhất**. Ai muốn ghi thì cầm chìa vào, đọc, tính, ghi xong mới ra và trả chìa. Người khác chờ ngoài cửa. Từ đó sổ không lệch đồng nào.

- Hai người cùng đọc rồi cùng ghi đè là **race condition**.
- Chiếc chìa khóa là **lock**.
- "Cầm chìa mới được vào" là **`synchronized`**.

![Hai người cùng đọc 1.000.000 rồi ghi đè lên nhau, và cách sửa bằng một chìa khóa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Race condition** | Kết quả phụ thuộc ai nhanh hơn ai | Hai người cùng ghi sổ |
| **Tài nguyên dùng chung** | Dữ liệu nhiều luồng cùng đụng tới | Cuốn sổ quỹ |
| **Vùng tới hạn (critical section)** | Đoạn code chỉ được một luồng vào mỗi lúc | Phòng để sổ |
| **Khóa (lock, monitor)** | Thứ phải cầm mới được vào | Chìa khóa phòng |
| **Nguyên tử (atomic)** | Làm trọn vẹn, không ai chen vào giữa được | Bấm máy đếm một cái "tách" |
| **An toàn với nhiều luồng (thread-safe)** | Nhiều luồng cùng dùng mà vẫn đúng | Cây ATM |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1.1, 1.2, 2.1, 2.2 | Hiểu race condition và sửa được |
| **Lần hai** | 1.3, 1.4, 2.3, 2.4, 3, 4, 5, 8 | Khóa đúng chỗ, đúng chìa, giữ ngắn |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Lỗi nằm ở đâu?

### 1.1. Đếm thiếu

```java
class Counter {
    private int count = 0;

    void increase() {
        count++;
    }

    int get() {
        return count;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        for (int round = 1; round <= 4; round++) {
            Counter counter = new Counter();
            Runnable job = () -> {
                for (int i = 0; i < 1_000_000; i++) {
                    counter.increase();
                    Thread.onSpinWait();            // giả làm một việc nhỏ khác
                }
            };
            Thread a = new Thread(job);
            Thread b = new Thread(job);
            a.start();
            b.start();
            a.join();
            b.join();
            System.out.println("expected 2000000, got " + counter.get());
        }
    }
}
```

**Kết quả:**

```text
expected 2000000, got 1831626
expected 2000000, got 1466280
expected 2000000, got 1791013
expected 2000000, got 1745576
```

Mỗi lần một con số, và lần nào cũng thiếu. Bạn chạy trên máy mình sẽ ra số khác nữa.

Thử bỏ dòng `Thread.onSpinWait()`: trên máy mình, nhiều vòng lại ra **đúng** 2.000.000, vì vòng lặp quá đơn giản nên máy ảo gộp nó lại. Code vẫn sai y nguyên, chỉ là lỗi trốn đi. Đó mới là điều đáng sợ: chạy thử thấy đúng không chứng minh được gì.

### 1.2. Một dòng code, ba bước

`count++` trông như một việc. Hãy hỏi máy ảo Java xem nó thật sự làm gì:

```java
class Counter {
    int count = 0;

    void increase() {
        count++;
    }
}

public class Main {
    public static void main(String[] args) {
        new Counter().increase();
        System.out.println("ok");
    }
}
```

```console
$ javap -c Counter.class | sed -n '/void increase/,/return/p'
  void increase();
    Code:
       0: aload_0
       1: dup
       2: getfield      #7                  // Field count:I
       5: iconst_1
       6: iadd
       7: putfield      #7                  // Field count:I
      10: return
```

Bỏ qua những dòng chuẩn bị, có ba bước chính: `getfield` **đọc** giá trị, `iadd` **cộng** 1, `putfield` **ghi** lại. Giữa ba bước đó, luồng khác có thể chen vào bất cứ lúc nào:

| Thời điểm | Luồng A | Luồng B | `count` |
| :---: | :--- | :--- | :---: |
| 1 | đọc: 5 | | 5 |
| 2 | | đọc: 5 | 5 |
| 3 | cộng: 6 | cộng: 6 | 5 |
| 4 | ghi: 6 | | 6 |
| 5 | | ghi: 6 | **6** |

![Hai luồng cùng đọc 5, cùng ghi 6, mất một lần cộng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/02-lost-update.png)

Cộng hai lần mà chỉ tăng một. Kiểu lỗi này tên là **mất cập nhật** (lost update), đúng chuyện của cô Lan và anh Tú.

### 1.3. Kiểm tra rồi làm

Kiểu thứ hai còn hay gặp hơn: nhìn thấy điều kiện đúng, rồi hành động. Nhưng lúc hành động thì điều kiện đã **hết đúng**:

```java
class TicketOffice {
    private int tickets = 1;                       // còn đúng một vé

    boolean buy(String who) {
        if (tickets > 0) {                         // 1. kiểm tra
            Thread.yield();                        // khe hở: người khác chen vào đây
            pause();
            tickets--;                             // 2. làm
            System.out.println("  " + who + " got a ticket");
            return true;
        }
        return false;
    }

    private static void pause() {
        try {
            Thread.sleep(20);                      // làm khe hở rộng ra cho dễ thấy
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    int left() {
        return tickets;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        TicketOffice office = new TicketOffice();
        Thread a = new Thread(() -> office.buy("fan"));
        Thread b = new Thread(() -> office.buy("fan"));
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println("tickets left: " + office.left());
    }
}
```

**Kết quả:**

```text
  fan got a ticket
  fan got a ticket
tickets left: -1
```

Một vé, hai người mua, còn lại **âm một** vé. (Thỉnh thoảng bạn sẽ thấy số 0: khi đó hai phép trừ lại còn đè lên nhau như ở mục 1.1.) Cả hai đều đã kiểm tra đàng hoàng. Lỗi nằm ở **khe hở** giữa kiểm tra và hành động. Ở đây ta cố tình làm khe rộng ra bằng `sleep`. Trong thực tế nó chỉ rộng vài phần triệu giây, nên một triệu lượt mua mới trúng vài lần, đủ để không ai tái hiện được.

### 1.4. Ba điều kiện để có lỗi

Race condition chỉ xảy ra khi có **đủ cả ba**:

1. Có dữ liệu **dùng chung**.
2. Có ít nhất một luồng **sửa** nó.
3. Việc đọc và sửa **không được bảo vệ**.

Bỏ được một trong ba là hết lỗi. Khóa là cách bỏ điều thứ ba. Mục 5 nói về cách bỏ hai điều đầu, thường còn tốt hơn.

---

## 2. synchronized

### 2.1. Khóa cả phương thức

```java
class Counter {
    private int count = 0;

    synchronized void increase() {                 // cầm chìa mới vào được
        count++;
    }

    synchronized int get() {
        return count;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        for (int round = 1; round <= 4; round++) {
            Counter counter = new Counter();
            Runnable job = () -> {
                for (int i = 0; i < 1_000_000; i++) {
                    counter.increase();
                    Thread.onSpinWait();            // giả làm một việc nhỏ khác
                }
            };
            Thread a = new Thread(job);
            Thread b = new Thread(job);
            a.start();
            b.start();
            a.join();
            b.join();
            System.out.println("expected 2000000, got " + counter.get());
        }
    }
}
```

**Kết quả:**

```text
expected 2000000, got 2000000
expected 2000000, got 2000000
expected 2000000, got 2000000
expected 2000000, got 2000000
```

Thêm một từ, lần nào cũng đúng. Từ nay, đọc, cộng, ghi là **một khối không ai chen vào được**.

### 2.2. Khóa một đoạn

Thường chỉ vài dòng trong phương thức cần bảo vệ. Dùng khối `synchronized (đối tượng) { ... }`:

```java
class TicketOffice {
    private final Object lock = new Object();      // chiếc chìa khóa
    private int tickets = 1;

    boolean buy() {
        // chuẩn bị giấy tờ ở ngoài, không cần khóa
        synchronized (lock) {
            if (tickets > 0) {
                Thread.yield();
                tickets--;
                return true;
            }
            return false;
        }                                          // ra khỏi đây là trả chìa, kể cả khi có exception
    }

    int left() {
        synchronized (lock) {
            return tickets;
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        TicketOffice office = new TicketOffice();
        boolean[] got = new boolean[20];
        Thread[] fans = new Thread[20];
        for (int i = 0; i < fans.length; i++) {
            int me = i;
            fans[i] = new Thread(() -> got[me] = office.buy());
            fans[i].start();
        }
        int winners = 0;
        for (int i = 0; i < fans.length; i++) {
            fans[i].join();
            winners += got[i] ? 1 : 0;
        }
        System.out.println("winners: " + winners + ", tickets left: " + office.left());
    }
}
```

**Kết quả:**

```text
winners: 1, tickets left: 0
```

Kiểm tra và hành động giờ nằm **trong cùng một lần cầm chìa**. Khe hở vẫn còn đó, nhưng không ai vào được để lợi dụng.

![Các luồng xếp hàng ngoài cửa, mỗi lúc một luồng cầm chìa vào vùng tới hạn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/02-lock.png)

### 2.3. Chìa khóa là đối tượng nào?

Trong Java, **mỗi đối tượng** đều có sẵn một chiếc khóa đi kèm. `synchronized` luôn khóa theo một đối tượng cụ thể:

| Viết | Chìa khóa là |
| :--- | :--- |
| `synchronized void f()` | `this`, tức là đối tượng đang gọi |
| `static synchronized void f()` | Đối tượng `Class`, ví dụ `Counter.class` |
| `synchronized (lock) { }` | Đối tượng `lock` |
| `synchronized (this) { }` | `this`, giống dòng đầu |

Hai hệ quả:

- Hai luồng gọi phương thức `synchronized` trên **hai đối tượng khác nhau** thì không chờ nhau. Hai phòng, hai chìa.
- Phương thức `synchronized` thường và phương thức `static synchronized` dùng **hai chìa khác nhau**, nên không loại trừ nhau.

### 2.4. Người đang cầm chìa thì vào thoải mái

```java
class Account {
    private int balance = 100;

    synchronized void withdraw(int amount) {
        balance -= amount;
        log("withdraw " + amount);                  // gọi tiếp một phương thức cũng cần chìa
    }

    synchronized void log(String what) {
        System.out.println(what + ", balance " + balance);
    }
}

public class Main {
    public static void main(String[] args) {
        new Account().withdraw(30);
    }
}
```

**Kết quả:**

```text
withdraw 30, balance 70
```

`withdraw` đang giữ khóa, gọi `log` cũng cần đúng khóa đó. Nó không tự khóa mình ở ngoài, vì Java cho phép luồng **đang giữ khóa** vào lại. Tính chất này gọi là **reentrant** (vào lại được).

---

## 3. Khóa cho đúng

### 3.1. Phải cùng một chìa

```java
class Broken {
    int count = 0;

    void increase() {
        synchronized (new Object()) {               // mỗi lần một chìa mới
            count++;
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        boolean everWrong = false;
        for (int round = 0; round < 20 && !everWrong; round++) {
            Broken b = new Broken();
            Runnable job = () -> {
                for (int i = 0; i < 5_000_000; i++) {
                    b.increase();
                }
            };
            Thread x = new Thread(job);
            Thread y = new Thread(job);
            x.start();
            y.start();
            x.join();
            y.join();
            everWrong = b.count != 10_000_000;
        }
        System.out.println("still loses updates: " + everWrong);
    }
}
```

**Kết quả:**

```text
still loses updates: true
```

(Máy đang rất bận hoặc chỉ có một lõi thì thỉnh thoảng ra `false`, cứ chạy lại vài lần.)

Có chữ `synchronized` mà vẫn sai. Mỗi người tự cầm một chìa riêng thì cánh cửa coi như không khóa. **Mọi luồng đụng tới cùng một dữ liệu phải dùng cùng một đối tượng khóa.**

### 3.2. Đọc cũng phải khóa

Nhiều người chỉ khóa chỗ ghi. Nhưng nếu đọc mà không khóa thì có thể thấy dữ liệu **đang dở dang**, ví dụ tiền đã trừ bên này mà chưa cộng bên kia, hoặc thấy giá trị **cũ** ([bài 3](./03-volatile-and-atomic.md) giải thích vì sao).

Quy tắc: **một dữ liệu, một chìa, mọi lần đọc và ghi.** Nên ghi chú ngay cạnh thuộc tính: `// guarded by lock`.

### 3.3. Đối tượng nào không nên dùng làm khóa?

| Khóa | Vì sao không nên |
| :--- | :--- |
| Chuỗi, ví dụ `synchronized ("lock")` | Java dùng chung các chuỗi giống nhau, nên bạn có thể đang tranh khóa với một thư viện xa lạ |
| `Integer`, `Boolean` | Cũng được dùng chung, và `count++` làm nó thành đối tượng khác |
| Biến có thể bị gán lại | Đổi đối tượng là đổi chìa |
| `this` trong lớp cho người khác dùng | Người ngoài cũng khóa được trên đối tượng của bạn, làm bạn kẹt |

Cách an toàn nhất: `private final Object lock = new Object();`. Của riêng, không đổi, không ai đụng tới.

### 3.4. Hai việc an toàn ghép lại chưa chắc an toàn

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Main {
    static void addIfAbsent(List<String> list, String s) {
        if (!list.contains(s)) {                    // tự nó an toàn
            Thread.yield();
            list.add(s);                            // tự nó cũng an toàn
        }
    }

    static boolean duplicates(boolean guarded) throws InterruptedException {
        for (int round = 0; round < 2000; round++) {
            List<String> list = Collections.synchronizedList(new ArrayList<>());
            Runnable job = () -> {
                if (guarded) {
                    synchronized (list) {           // gộp cả hai vào một lần cầm chìa
                        addIfAbsent(list, "an");
                    }
                } else {
                    addIfAbsent(list, "an");
                }
            };
            Thread a = new Thread(job);
            Thread b = new Thread(job);
            a.start();
            b.start();
            a.join();
            b.join();
            if (list.size() > 1) {
                return true;
            }
        }
        return false;
    }

    public static void main(String[] args) throws InterruptedException {
        System.out.println("synchronizedList alone, duplicates found: " + duplicates(false));
        System.out.println("one lock around both, duplicates found : " + duplicates(true));
    }
}
```

**Kết quả:**

```text
synchronizedList alone, duplicates found: true
one lock around both, duplicates found : false
```

`synchronizedList` khóa từng phương thức một. Giữa `contains` và `add`, chìa đã được trả lại, và khe hở xuất hiện. Dùng lớp "thread-safe" **không** tự động làm code của bạn thread-safe.

---

## 4. Khóa cho nhanh

Khóa làm các luồng xếp hàng. Giữ khóa càng lâu, hàng càng dài:

```java
public class Main {
    static final Object LOCK = new Object();
    static int saved = 0;

    static void slowNetworkCall() {
        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    static void bad() {
        synchronized (LOCK) {
            slowNetworkCall();                      // ôm chìa đi gọi điện thoại
            saved++;
        }
    }

    static void good() {
        slowNetworkCall();                          // gọi xong rồi
        synchronized (LOCK) {                       // mới vào ghi
            saved++;
        }
    }

    static long run(Runnable job) throws InterruptedException {
        long start = System.nanoTime();
        Thread[] t = new Thread[5];
        for (int i = 0; i < t.length; i++) {
            t[i] = new Thread(job);
            t[i].start();
        }
        for (Thread x : t) {
            x.join();
        }
        return Math.round((System.nanoTime() - start) / 100_000_000.0) * 100;
    }

    public static void main(String[] args) throws InterruptedException {
        System.out.println("lock held during the call: about " + run(Main::bad) + " ms");
        System.out.println("lock held only to save   : about " + run(Main::good) + " ms");
        System.out.println("saved " + saved);
    }
}
```

**Kết quả:**

```text
lock held during the call: about 500 ms
lock held only to save   : about 100 ms
saved 10
```

Cùng kết quả, nhanh gấp năm lần. Có năm luồng mà cách đầu chạy như một luồng.

> [!TIP]
> Trong vùng khóa chỉ nên có **đọc và ghi dữ liệu dùng chung**. Đừng gọi API, đọc file, truy vấn database, hay gọi vào code lạ (lambda người khác đưa) khi đang giữ khóa.

---

## 5. Không dùng chung thì khỏi khóa

Khóa giống thuốc: đúng bệnh thì tốt, nhưng khỏe mạnh vẫn hơn. Trước khi khóa, hãy thử bỏ một trong hai điều kiện đầu ở mục 1.4:

| Cách | Vì sao an toàn | Ví dụ |
| :--- | :--- | :--- |
| Biến cục bộ | Nằm trên stack riêng của mỗi luồng | Đếm vào biến `int c` rồi mới gộp |
| Mỗi luồng một phần | Không ai đụng ô của ai | Mảng kết quả ở [bài 1](./01-threads.md#9-ví-dụ-tổng-hợp-tải-nhiều-file-cùng-lúc) |
| Đối tượng bất biến | Không ai sửa được thì không cần bảo vệ | `record`, `String`, `List.of` |
| Giao cho lớp có sẵn | Người viết ra nó đã lo việc khóa | `AtomicInteger`, `ConcurrentHashMap` |

Đếm vào biến riêng rồi gộp một lần:

```java
class Counter {
    private int count = 0;

    synchronized void add(int n) {
        count += n;
    }

    synchronized int get() {
        return count;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Counter counter = new Counter();
        Runnable job = () -> {
            int mine = 0;                           // biến cục bộ, không ai thấy
            for (int i = 0; i < 100_000; i++) {
                mine++;
            }
            counter.add(mine);                      // chỉ khóa một lần
        };
        Thread a = new Thread(job);
        Thread b = new Thread(job);
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println(counter.get());
    }
}
```

**Kết quả:**

```text
200000
```

Hai lần khóa thay vì hai trăm nghìn lần. Khi chỉ cần **tổng cuối cùng**, đây là cách nhanh nhất.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Có exception thì khóa có được trả không?

Có. Ra khỏi khối `synchronized` bằng cách nào, chạy hết, `return` hay ném lỗi, khóa đều được trả. Nhưng **dữ liệu** thì có thể đang dở dang, nên vẫn phải theo quy tắc tính trước, đổi sau ở [bài 6 của Exceptions](../exceptions/06-best-practices.md#6-hỏng-thì-trả-về-như-cũ).

### 6.2. synchronized làm hai việc

1. **Loại trừ nhau**: mỗi lúc một luồng.
2. **Nhìn thấy nhau**: người vào sau thấy mọi thứ người trước đã ghi trước khi trả khóa.

Phỏng vấn thường chỉ nghe được ý đầu. Nói thêm ý sau là ghi điểm.

### 6.3. Khóa của Java không ra khỏi được một chương trình

`synchronized` chỉ có tác dụng **trong một máy ảo Java**. Ứng dụng chạy trên hai máy chủ thì có hai máy ảo, hai chiếc chìa khóa không liên quan gì nhau. Muốn không bán lố vé khi có nhiều máy chủ, phải chặn ở **database**: khóa dòng, cột version, hay ràng buộc. Xem [Tranh chấp dữ liệu trong database](../../system-design/01-race-condition.md).

### 6.4. StringBuffer và StringBuilder, Vector và ArrayList

`StringBuffer`, `Vector`, `Hashtable` là đồ cũ, mọi phương thức đều `synchronized`. Dùng một luồng thì tốn khóa vô ích, dùng nhiều luồng thì vẫn hở ở giữa hai lời gọi như mục 3.4. Vì vậy ngày nay người ta dùng `StringBuilder`, `ArrayList`, và khi cần nhiều luồng thì dùng các lớp ở [bài 8](./08-concurrent-utilities.md).

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Hai chìa khóa

```java
class Printer {
    synchronized void one() {
        hold("one");
    }

    static synchronized void two() {
        hold("two");
    }

    private static void hold(String name) {
        System.out.println(name + " enters");
        try {
            Thread.sleep(200);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        System.out.println(name + " leaves");
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Printer p = new Printer();
        Thread a = new Thread(p::one);
        Thread b = new Thread(Printer::two);
        a.start();
        Thread.sleep(50);
        b.start();
        a.join();
        b.join();
    }
}
```

**Kết quả:**

```text
one enters
two enters
one leaves
two leaves
```

`two` vào được khi `one` chưa ra. Một bên khóa trên đối tượng `p`, một bên khóa trên `Printer.class`. Hai chìa khác nhau.

### 7.2. Phương thức không khóa

```java
class Room {
    synchronized void clean() {
        System.out.println("cleaning");
        try {
            Thread.sleep(200);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        System.out.println("clean");
    }

    void walkThrough() {                            // không có synchronized
        System.out.println("someone walks in");
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Room room = new Room();
        Thread cleaner = new Thread(room::clean);
        cleaner.start();
        Thread.sleep(50);
        room.walkThrough();
        cleaner.join();
    }
}
```

**Kết quả:**

```text
cleaning
someone walks in
clean
```

Khóa chỉ chặn những ai **cũng đi hỏi chìa**. Phương thức không có `synchronized` thì đi thẳng vào, không cần biết ai đang ở trong.

### 7.3. sleep có trả chìa không?

```java
public class Main {
    static final Object LOCK = new Object();

    static void work(String name) {
        synchronized (LOCK) {
            System.out.print(name + "-in ");
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            System.out.print(name + "-out ");
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread a = new Thread(() -> work("A"));
        Thread b = new Thread(() -> work("B"));
        a.start();
        Thread.sleep(30);
        b.start();
        a.join();
        b.join();
        System.out.println();
    }
}
```

**Kết quả:**

```text
A-in A-out B-in B-out
```

`sleep` **không** trả khóa. A ngủ trong phòng mà vẫn cầm chìa, B đứng ngoài chờ. Muốn vừa chờ vừa nhường chìa thì phải dùng `wait`, ở [bài 5](./05-producer-consumer.md).

---

## 8. Ví dụ tổng hợp: đặt ghế xem phim

Mười hai khách cùng lúc giành bốn ghế. Mỗi khách muốn một **cặp** ghế. Quy tắc: hoặc được cả hai ghế, hoặc không được ghế nào.

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

class SeatMap {
    private final Object lock = new Object();
    private final Map<String, String> owner = new TreeMap<>();      // guarded by lock

    boolean reserve(String customer, List<String> seats) {
        synchronized (lock) {
            for (String s : seats) {                                // kiểm tra HẾT trước
                if (owner.containsKey(s)) {
                    return false;
                }
            }
            for (String s : seats) {                                // rồi mới ghi hết
                owner.put(s, customer);
            }
            return true;
        }
    }

    Map<String, String> snapshot() {
        synchronized (lock) {
            return new TreeMap<>(owner);                            // trả bản sao, không đưa map thật ra ngoài
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        SeatMap cinema = new SeatMap();
        List<List<String>> wishes = List.of(List.of("A1", "A2"), List.of("A2", "A3"), List.of("A3", "A4"), List.of("A4", "A1"));

        String[] answers = new String[12];
        List<Thread> threads = new ArrayList<>();
        for (int i = 0; i < answers.length; i++) {
            int me = i;
            List<String> want = wishes.get(i % wishes.size());
            Thread t = new Thread(() -> answers[me] = cinema.reserve("customer" + me, want) ? "yes" : "no");
            threads.add(t);
            t.start();
        }
        for (Thread t : threads) {
            t.join();
        }

        long yes = Arrays.stream(answers).filter("yes"::equals).count();
        Map<String, String> result = cinema.snapshot();
        long owners = result.values().stream().distinct().count();
        System.out.println("customers served: " + yes);
        System.out.println("seats sold      : " + result.size());
        System.out.println("every customer has exactly 2 seats: " + (result.size() == owners * 2 && owners == yes));
    }
}
```

**Kết quả:**

```text
customers served: 2
seats sold      : 4
every customer has exactly 2 seats: true
```

Luôn có đúng hai khách được ghế, nhưng **là ai** thì mỗi lần chạy một khác: có thể là cặp `A1 A2` với `A3 A4`, cũng có thể là `A2 A3` với `A4 A1`. Dù ai tới trước, **luật không bao giờ bị phá**: không ghế nào hai chủ, không ai được nửa cặp.

Ba điều làm nên sự an toàn:

- Kiểm tra và ghi nằm trong **một** lần giữ khóa.
- Kiểm tra **hết** rồi mới ghi, để không phải hoàn tác giữa chừng.
- `snapshot()` trả về **bản sao**. Đưa thẳng `owner` ra thì người ngoài đọc ghi mà không cần chìa.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nghĩ `count++` là một bước | Mất cập nhật. Khóa lại hoặc dùng `AtomicInteger` |
| 2 | Kiểm tra ngoài khóa, làm trong khóa | Khe hở còn nguyên. Đưa cả hai vào trong |
| 3 | Khóa trên hai đối tượng khác nhau | Như không khóa |
| 4 | Chỉ khóa chỗ ghi | Chỗ đọc thấy dữ liệu cũ hoặc dở dang |
| 5 | Khóa trên `String`, `Integer`, biến gán lại được | Khóa nhầm. Dùng `private final Object lock` |
| 6 | Gọi mạng, đọc file khi giữ khóa | Cả chương trình xếp hàng |
| 7 | Trả thẳng `List`, `Map` nội bộ ra ngoài | Người khác sửa không qua khóa. Trả bản sao |
| 8 | "Chạy thử thấy đúng" | Không chứng minh gì. Phải lý luận được |
| 9 | Dùng `synchronized` để chống bán lố khi có nhiều máy chủ | Mỗi máy một khóa. Chặn ở database |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Race condition**: nhiều luồng cùng đụng một dữ liệu, có người sửa, không ai bảo vệ. Kết quả tùy ai nhanh hơn.
> - Hai kiểu hay gặp: **đọc rồi ghi** (`count++`) và **kiểm tra rồi làm** (`if (tickets > 0) tickets--`).
> - `synchronized` cho mỗi lúc **một** luồng vào, và bảo đảm người sau thấy những gì người trước đã ghi.
> - Khóa gắn với **một đối tượng**. Cùng dữ liệu thì phải cùng khóa, cả đọc lẫn ghi.
> - Dùng `private final Object lock = new Object()`.
> - Giữ khóa **thật ngắn**, không gọi mạng hay đọc file bên trong.
> - Tốt nhất là không dùng chung: biến cục bộ, đối tượng bất biến, mỗi luồng một phần.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Có an toàn không?

Mỗi lớp được nhiều luồng dùng chung một đối tượng. Nói an toàn hay không, vì sao:

```java
// A
class Tax { int of(int price) { int t = price * 8 / 100; return t; } }

// B
class Stats { private int sum; synchronized void add(int x) { sum += x; } int get() { return sum; } }

// C
class Session { private final Map<String, String> data = new HashMap<>();
    void put(String k, String v) { synchronized (k) { data.put(k, v); } } }

// D
record Point(int x, int y) { }
```

<details>
<summary><b>Gợi ý</b></summary>

Với mỗi lớp, hỏi ba câu: có gì dùng chung không? có ai sửa không? mọi nơi đụng tới có cùng một chìa không?

</details>

<details>
<summary><b>Lời giải</b></summary>

- **A: an toàn.** `price` và `t` đều là biến cục bộ, không có gì dùng chung.
- **B: không.** `get()` đọc mà không khóa, có thể thấy giá trị cũ. Thêm `synchronized` cho `get()`.
- **C: không.** Mỗi khóa `k` là một đối tượng khác nhau, nên hai luồng với hai khóa khác nhau cùng sửa một `HashMap`. Lại còn khóa trên chuỗi. Dùng một `lock` chung, hoặc `ConcurrentHashMap`.
- **D: an toàn.** Bất biến, không ai sửa được.

</details>

### 11.2. Vừa: Kho hàng

Viết lớp `Stock` có `add(product, n)`, `take(product, n)` trả về `boolean`, và `total()`. Cho 4 luồng nhập và 4 luồng xuất chạy cùng lúc. Kho không bao giờ âm, và cuối cùng số nhập trừ số xuất thành công phải đúng bằng số còn lại.

**Kết quả cần in ra:**

```text
matches: true
ever negative: false
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi luồng tự đếm số đã nhập và xuất thành công vào ô riêng, cuối cùng so với `total()`. Nhớ rằng `total()` cũng phải khóa.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashMap;
import java.util.Map;

class Stock {
    private final Object lock = new Object();
    private final Map<String, Integer> items = new HashMap<>();     // guarded by lock
    private boolean everNegative = false;                           // guarded by lock

    void add(String product, int n) {
        synchronized (lock) {
            items.merge(product, n, Integer::sum);
        }
    }

    boolean take(String product, int n) {
        synchronized (lock) {
            int left = items.getOrDefault(product, 0);
            if (left < n) {
                return false;
            }
            items.put(product, left - n);
            everNegative |= left - n < 0;
            return true;
        }
    }

    int total() {
        synchronized (lock) {
            return items.values().stream().mapToInt(x -> x).sum();
        }
    }

    boolean everNegative() {
        synchronized (lock) {
            return everNegative;
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Stock stock = new Stock();
        int[] balance = new int[8];
        Thread[] threads = new Thread[8];
        for (int i = 0; i < 8; i++) {
            int me = i;
            threads[i] = new Thread(() -> {
                for (int k = 0; k < 10_000; k++) {
                    String product = "P" + k % 5;
                    if (me < 4) {
                        stock.add(product, 2);
                        balance[me] += 2;
                    } else if (stock.take(product, 3)) {
                        balance[me] -= 3;
                    }
                }
            });
            threads[i].start();
        }
        int expected = 0;
        for (int i = 0; i < 8; i++) {
            threads[i].join();
            expected += balance[i];
        }
        System.out.println("matches: " + (expected == stock.total()));
        System.out.println("ever negative: " + stock.everNegative());
    }
}
```

Bài kiểm thử này không biết trước con số cuối cùng, nhưng biết một **điều luôn phải đúng** (bất biến): còn lại = nhập - xuất. Với đa luồng, kiểm tra bất biến là cách kiểm thử tốt nhất.

</details>

### 11.3. Khó: Khóa theo từng khóa

Một kho có hàng nghìn sản phẩm. Dùng một khóa chung thì khách mua bút phải chờ khách mua sách. Viết `KeyedLock` có `run(String key, Runnable job)`: việc **cùng khóa** thì lần lượt, việc **khác khóa** thì chạy song song.

**Kết quả cần in ra:**

```text
same key      : about 600 ms
different keys: about 200 ms
```

<details>
<summary><b>Gợi ý</b></summary>

Giữ một `ConcurrentHashMap<String, Object>` từ khóa tới đối tượng khóa. `computeIfAbsent` của nó bảo đảm mỗi khóa chỉ có một đối tượng, dù nhiều luồng cùng hỏi.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.concurrent.ConcurrentHashMap;

class KeyedLock {
    private final ConcurrentHashMap<String, Object> locks = new ConcurrentHashMap<>();

    void run(String key, Runnable job) {
        Object lock = locks.computeIfAbsent(key, k -> new Object());
        synchronized (lock) {
            job.run();
        }
    }
}

public class Main {
    static void slow() {
        try {
            Thread.sleep(200);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    static long time(String... keys) throws InterruptedException {
        KeyedLock lock = new KeyedLock();
        Thread[] t = new Thread[keys.length];
        long start = System.nanoTime();
        for (int i = 0; i < keys.length; i++) {
            String key = keys[i];
            t[i] = new Thread(() -> lock.run(key, Main::slow));
            t[i].start();
        }
        for (Thread x : t) {
            x.join();
        }
        return Math.round((System.nanoTime() - start) / 100_000_000.0) * 100;
    }

    public static void main(String[] args) throws InterruptedException {
        System.out.println("same key      : about " + time("pen", "pen", "pen") + " ms");
        System.out.println("different keys: about " + time("pen", "book", "bag") + " ms");
    }
}
```

Khóa càng nhỏ thì càng ít người phải chờ. Đổi lại, `locks` không bao giờ được dọn, nên chỉ hợp khi số khóa có giới hạn. Database cũng khóa theo từng dòng thay vì cả bảng, vì cùng lý do.

</details>

---

## 12. Câu hỏi ôn tập

### Race condition

<details>
<summary><b>Câu 1:</b> Race condition là gì?</summary>

Tình huống kết quả phụ thuộc vào thứ tự chạy ngẫu nhiên của các luồng, do nhiều luồng cùng đụng một dữ liệu mà không được bảo vệ.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao <code>count++</code> không an toàn với nhiều luồng?</summary>

Nó gồm ba bước: đọc, cộng, ghi. Luồng khác có thể chen vào giữa và làm mất một lần cộng.

</details>

<details>
<summary><b>Câu 3:</b> Mất cập nhật là gì?</summary>

Hai luồng cùng đọc một giá trị rồi cùng ghi, lần ghi sau đè mất lần ghi trước.

</details>

<details>
<summary><b>Câu 4:</b> "Kiểm tra rồi làm" có gì nguy hiểm?</summary>

Giữa lúc kiểm tra và lúc làm có khe hở, điều kiện có thể đã đổi do luồng khác.

</details>

<details>
<summary><b>Câu 5:</b> Ba điều kiện để xảy ra race condition là gì?</summary>

Có dữ liệu dùng chung, có ít nhất một luồng sửa, và việc truy cập không được bảo vệ.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao race condition khó tìm?</summary>

Nó chỉ xảy ra khi thời điểm trùng nhau, không báo lỗi, và thường không tái hiện được trên máy cá nhân.

</details>

<details>
<summary><b>Câu 7:</b> Chạy thử nhiều lần thấy đúng có chứng minh code an toàn không?</summary>

Không. Phải lý luận được rằng mọi truy cập đều được bảo vệ. Chạy đúng một nghìn lần chỉ nói rằng một nghìn lần đó may mắn. Đổi máy, đổi số lõi, tăng tải là lỗi có thể hiện ra.

</details>

### synchronized

<details>
<summary><b>Câu 8:</b> <code>synchronized</code> làm gì?</summary>

Chỉ cho một luồng tại một thời điểm vào đoạn code cùng khóa, và bảo đảm luồng vào sau thấy những gì luồng trước đã ghi.

</details>

<details>
<summary><b>Câu 9:</b> <code>synchronized</code> trên phương thức thường khóa đối tượng nào?</summary>

`this`. Vì vậy hai phương thức `synchronized` khác nhau của cùng một đối tượng cũng chờ nhau.

</details>

<details>
<summary><b>Câu 10:</b> <code>static synchronized</code> khóa đối tượng nào?</summary>

Đối tượng `Class` của lớp đó. Đây là khóa khác với `this`, nên một phương thức `static synchronized` và một phương thức `synchronized` thường không chặn nhau.

</details>

<details>
<summary><b>Câu 11:</b> Hai luồng gọi phương thức <code>synchronized</code> trên hai đối tượng khác nhau có chờ nhau không?</summary>

Không, vì là hai khóa khác nhau. Nếu hai đối tượng đó cùng sửa một biến `static` thì vẫn bị race condition, vì mỗi bên cầm một chìa riêng.

</details>

<details>
<summary><b>Câu 12:</b> Khối <code>synchronized</code> hơn phương thức <code>synchronized</code> ở đâu?</summary>

Khóa được đoạn ngắn hơn và chọn được đối tượng khóa. Phần chuẩn bị không đụng tới dữ liệu chung thì để ngoài, các luồng khác đỡ phải chờ.

</details>

<details>
<summary><b>Câu 13:</b> Reentrant nghĩa là gì?</summary>

Luồng đang giữ khóa có thể vào lại đoạn code cùng khóa mà không bị chặn.

</details>

<details>
<summary><b>Câu 14:</b> Có exception trong khối <code>synchronized</code> thì khóa có được trả không?</summary>

Có, khóa luôn được trả khi ra khỏi khối. Java tự làm việc này, khác với `ReentrantLock` phải tự gọi `unlock()` trong `finally`. Nhưng dữ liệu có thể đang dở dang, nên hãy tính xong rồi mới gán.

</details>

<details>
<summary><b>Câu 15:</b> <code>Thread.sleep</code> trong khối <code>synchronized</code> có trả khóa không?</summary>

Không. Luồng ngủ mà vẫn giữ khóa. Mọi luồng khác cần khóa đó phải chờ hết giấc ngủ. Muốn chờ mà nhả khóa ra thì dùng `wait()`, xem [bài 5](./05-producer-consumer.md).

</details>

### Khóa đúng

<details>
<summary><b>Câu 16:</b> Vì sao khóa trên <code>new Object()</code> tạo ngay tại chỗ là vô dụng?</summary>

Mỗi luồng khóa trên một đối tượng riêng nên không ai chặn ai.

</details>

<details>
<summary><b>Câu 17:</b> Chỉ khóa chỗ ghi mà không khóa chỗ đọc thì có sao không?</summary>

Có. Chỗ đọc có thể thấy giá trị cũ hoặc dữ liệu đang dở dang.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao không nên khóa trên một chuỗi?</summary>

Chuỗi giống nhau được dùng chung trong cả máy ảo, nên có thể tranh khóa với code không liên quan.

</details>

<details>
<summary><b>Câu 19:</b> Đối tượng khóa nên khai báo thế nào?</summary>

`private final Object lock = new Object();`. `private` để bên ngoài không khóa ké, `final` để không ai đổi sang một ổ khóa khác giữa chừng.

</details>

<details>
<summary><b>Câu 20:</b> Phương thức không <code>synchronized</code> có bị chặn khi luồng khác đang giữ khóa không?</summary>

Không. Khóa chỉ chặn những ai cũng xin khóa đó. Vì vậy chỉ cần một chỗ quên khóa là cả công trình bảo vệ mất tác dụng.

</details>

<details>
<summary><b>Câu 21:</b> <code>Collections.synchronizedList</code> có làm cho "chưa có thì thêm" an toàn không?</summary>

Không. Nó khóa từng lời gọi, giữa `contains` và `add` vẫn có khe hở.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao nên trả bản sao thay vì trả thẳng <code>Map</code> nội bộ?</summary>

Nếu trả thẳng, bên ngoài đọc và sửa mà không qua khóa. Ví dụ trả về `new HashMap<>(map)` hoặc `Map.copyOf(map)`, và việc chép cũng phải làm khi đang giữ khóa.

</details>

### Hiệu năng

<details>
<summary><b>Câu 23:</b> Vì sao phải giữ khóa thật ngắn?</summary>

Trong lúc một luồng giữ khóa, mọi luồng khác cần khóa đó phải chờ.

</details>

<details>
<summary><b>Câu 24:</b> Những việc nào không nên làm khi đang giữ khóa?</summary>

Gọi mạng, đọc ghi file, truy vấn database, và gọi vào code lạ.

</details>

<details>
<summary><b>Câu 25:</b> Dùng nhiều khóa nhỏ thay cho một khóa lớn được lợi gì?</summary>

Những việc không liên quan không phải chờ nhau. Ví dụ đặt vé suất 7 giờ không cần chờ người đặt vé suất 9 giờ. Đổi lại, cần nhiều khóa cùng lúc thì phải cẩn thận deadlock.

</details>

### Tránh khóa

<details>
<summary><b>Câu 26:</b> Biến cục bộ có cần khóa không?</summary>

Không, vì nằm trên stack riêng của mỗi luồng. Nhưng đối tượng nó trỏ tới có thể được dùng chung.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao đối tượng bất biến an toàn với nhiều luồng?</summary>

Không ai sửa được nó, nên không có race condition. `String`, `Integer`, `LocalDate`, `record` chỉ chứa các kiểu đó đều thuộc loại này.

</details>

<details>
<summary><b>Câu 28:</b> Kể ba cách tránh phải dùng khóa.</summary>

Dùng biến cục bộ, chia cho mỗi luồng một phần riêng, dùng đối tượng bất biến hoặc lớp có sẵn như `AtomicInteger`.

</details>

<details>
<summary><b>Câu 29:</b> <code>synchronized</code> có chống được bán lố khi ứng dụng chạy trên nhiều máy chủ không?</summary>

Không. Khóa chỉ có tác dụng trong một máy ảo. Phải chặn ở database.

</details>

<details>
<summary><b>Câu 30:</b> <code>StringBuffer</code> khác <code>StringBuilder</code> thế nào?</summary>

`StringBuffer` có phương thức `synchronized` nên chậm hơn khi chỉ một luồng dùng. Thường nên dùng `StringBuilder`.

</details>

---

| [« Bài 1: Thread](./01-threads.md) | [Về đầu trang](#bài-2-mỗi-lúc-một-người-synchronized) | [Bài 3: volatile và Atomic »](./03-volatile-and-atomic.md) |
| :--- | :---: | ---: |
