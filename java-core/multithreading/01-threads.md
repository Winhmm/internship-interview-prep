# Bài 1: Làm nhiều việc cùng lúc (Thread)

> **Java Core · Đa luồng · Bài 1/10**
>
> Bạn bấm "Xuất báo cáo" và cả ứng dụng đứng hình ba mươi giây. Trong khi đó, một máy chủ phục vụ hàng trăm người cùng lúc mà không ai phải chờ ai. Khác nhau ở chỗ: ứng dụng kia chỉ có **một người làm mọi việc**, còn máy chủ có nhiều người. "Người làm" trong Java gọi là **luồng** (thread). Bài này đi từ con số 0: luồng là gì, tạo ra sao, chờ nhau thế nào, và dừng lại cho đúng cách.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu luồng là gì, khác tiến trình ở đâu
- [x] Tạo luồng bằng `Runnable` và `Thread`
- [x] Phân biệt `start()` và `run()`, câu phỏng vấn kinh điển
- [x] Chờ luồng khác bằng `join()`, nghỉ bằng `sleep()`
- [x] Kể được sáu trạng thái trong đời một luồng
- [x] Dừng một luồng tử tế bằng `interrupt()`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Thread))
    Là gì
      Người làm việc trong chương trình
      Chung bộ nhớ với luồng khác
    Tạo
      Runnable
      start không phải run
    Điều khiển
      join chờ nhau
      sleep nghỉ
      daemon chạy nền
    Vòng đời
      NEW
      RUNNABLE
      Đang chờ
      TERMINATED
    Dừng
      interrupt là vỗ vai
      Không giết ngang
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **quán phở**: luồng là nhân viên, việc cần làm (`Runnable`) là tờ phiếu giao việc, CPU là số cái bếp.
> 2. Khi dạy, cho ba học sinh cùng lúc viết số 1 tới 5 lên bảng. Chạy lại vài lần để cả lớp thấy: thứ tự các số **trộn lẫn** mỗi lần một khác, nhưng số của từng em thì luôn đúng thứ tự.
> 3. Đa luồng không học bằng mắt được. Mỗi ví dụ hãy chạy **ít nhất năm lần** và so kết quả.

> [!NOTE]
> **Kiến thức cần có trước:** [Lambda](../lambda-and-streams/01-lambda-expressions.md) và [Exceptions](../exceptions/01-overview.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21 trên máy 2 lõi. Với đa luồng, **kết quả của bạn có thể khác** ở những chỗ bài có nói rõ.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Luồng là gì?](#1-luồng-là-gì)
2. [Tạo luồng](#2-tạo-luồng)
3. [Điều khiển luồng](#3-điều-khiển-luồng)
4. [Một đời luồng](#4-một-đời-luồng)
5. [Dừng một luồng](#5-dừng-một-luồng)
6. [Exception trong luồng](#6-exception-trong-luồng)
7. [Bao nhiêu luồng là vừa?](#7-bao-nhiêu-luồng-là-vừa)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: tải nhiều file cùng lúc](#9-ví-dụ-tổng-hợp-tải-nhiều-file-cùng-lúc)
10. [Lộ trình 10 bài Đa luồng](#10-lộ-trình-10-bài-đa-luồng)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán phở của chú Bình lúc mới mở chỉ có một mình chú. Khách vào, chú ghi món, vào bếp nấu, bưng ra, tính tiền, rồi mới quay sang khách thứ hai. Khách thứ hai chờ mười phút chỉ để được hỏi "anh ăn gì?".

Chú thuê thêm người. Giờ có ba nhân viên: người ghi món, người nấu, người tính tiền. Ba việc diễn ra **cùng lúc**. Khách vào là có người hỏi ngay.

Nhưng có nhiều người thì nảy ra những chuyện mà hồi làm một mình không hề có:

- Người bưng phải **chờ** người nấu xong.
- Hai người cùng thò tay lấy **một cái tô cuối cùng**.
- Cuối ngày, chú muốn đóng cửa, nhưng phải đợi mọi người **làm nốt việc đang dở**, không thể tắt đèn ngang.

Nhân viên là **luồng**. Cả quán là **chương trình**. Và gần như toàn bộ phần đa luồng này là để trả lời ba câu hỏi trên: chờ nhau thế nào, dùng chung đồ ra sao, và nghỉ cho đúng cách.

![Quán một người thì khách xếp hàng chờ, quán ba người thì ba việc diễn ra cùng lúc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Tiến trình (process)** | Một chương trình đang chạy, có bộ nhớ riêng | Cả một quán |
| **Luồng (thread)** | Một dòng công việc bên trong chương trình | Một nhân viên |
| **`Runnable`** | Việc cần làm | Phiếu giao việc |
| **`start()`** | Thuê người và giao việc | "Bắt đầu làm đi" |
| **`join()`** | Đứng chờ luồng kia làm xong | Chờ bếp nấu xong mới bưng |
| **Bộ lập lịch (scheduler)** | Phần của hệ điều hành quyết định ai được chạy lúc nào | Người chia bếp |
| **Daemon** | Luồng phụ, quán đóng cửa thì tự nghỉ theo | Cái quạt trần |
| **Ngắt (interrupt)** | Tín hiệu xin dừng lại | Vỗ vai |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1.1, 2, 3.1, 3.2, 10 | Tạo được luồng và chờ nó xong |
| **Lần hai** | 1.2, 3.3, 3.4, 4, 5, 9 | Hiểu vòng đời, dừng luồng đúng cách |
| **Khi ôn phỏng vấn** | 6, 7, 8 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Luồng là gì?

### 1.1. Một người và ba người

Mỗi việc dưới đây mất 300 mili giây. Làm lần lượt, rồi làm cùng lúc:

```java
public class Main {
    static void work(String name) {
        try {
            Thread.sleep(300);                              // giả làm một việc mất 300 ms
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        System.out.println("  " + name + " done");
    }

    static long timed(long start) {                         // làm tròn tới 100 ms cho dễ nhìn
        return Math.round((System.nanoTime() - start) / 100_000_000.0) * 100;
    }

    public static void main(String[] args) throws InterruptedException {
        long start = System.nanoTime();
        work("take order");
        work("cook");
        work("bill");
        System.out.println("one worker   : about " + timed(start) + " ms");

        start = System.nanoTime();
        Thread a = new Thread(() -> work("take order"));
        Thread b = new Thread(() -> work("cook"));
        Thread c = new Thread(() -> work("bill"));
        a.start();
        b.start();
        c.start();
        a.join();                                           // chờ cả ba xong
        b.join();
        c.join();
        System.out.println("three workers: about " + timed(start) + " ms");
    }
}
```

**Kết quả:**

```text
  take order done
  cook done
  bill done
one worker   : about 900 ms
  take order done
  cook done
  bill done
three workers: about 300 ms
```

Ba lần 300 thành 900, còn làm cùng lúc thì chỉ mất bằng việc **lâu nhất**. Thứ tự ba dòng `done` ở lần sau có thể đổi mỗi lần chạy, vì ba người xong gần như đồng thời.

Chương trình nào cũng có ít nhất một luồng. Từ bài đầu tiên tới giờ, mọi code của bạn chạy trong luồng tên là **`main`**.

### 1.2. Tiến trình và luồng

| | Tiến trình (process) | Luồng (thread) |
| :--- | :--- | :--- |
| Là gì | Một chương trình đang chạy: Chrome, IntelliJ | Một dòng công việc **bên trong** chương trình |
| Bộ nhớ | Riêng, không ai thấy của ai | **Dùng chung heap** với các luồng khác, stack thì riêng |
| Hỏng thì | Chương trình khác không sao | Có thể ảnh hưởng cả chương trình |
| Tạo ra | Tốn nhiều | Tốn ít hơn |

Dòng thứ hai là quan trọng nhất. Mọi luồng **nhìn thấy cùng những đối tượng**. Nhờ vậy chúng phối hợp dễ dàng, và cũng vì vậy mà chúng giẫm chân nhau. [Bài 2](./02-synchronized.md) nói về mặt trái đó.

![Các luồng dùng chung heap, mỗi luồng có stack riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/01-memory.png)

Hai từ nữa hay bị lẫn:

- **Đồng thời (concurrency)**: nhiều việc cùng **dang dở**. Một đầu bếp, ba nồi, chạy qua chạy lại. Một lõi CPU cũng làm được.
- **Song song (parallelism)**: nhiều việc thật sự chạy **cùng một khoảnh khắc**. Ba đầu bếp, ba bếp. Cần nhiều lõi CPU.

---

## 2. Tạo luồng

### 2.1. Việc và người làm việc

Tách riêng hai thứ: **`Runnable`** là việc cần làm, **`Thread`** là người làm.

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Runnable job = () -> System.out.println("I am " + Thread.currentThread().getName());

        Thread t = new Thread(job, "chef");        // người tên chef, cầm phiếu job
        t.start();                                 // bắt đầu làm
        t.join();

        job.run();                                 // tự main làm
    }
}
```

**Kết quả:**

```text
I am chef
I am main
```

Cùng một phiếu việc, ai cầm thì người đó làm. `Thread.currentThread()` cho biết **ai đang chạy dòng này**, câu lệnh hữu ích nhất khi tìm lỗi đa luồng. Nên đặt tên cho luồng: đọc log thấy `chef` dễ hơn nhiều so với `Thread-7`.

Cách thứ hai là kế thừa `Thread` rồi ghi đè `run()`. Vẫn chạy được, nhưng ít ai dùng:

| | `implements Runnable` (hoặc lambda) | `extends Thread` |
| :--- | :--- | :--- |
| Còn kế thừa lớp khác được không | Được | Không, Java chỉ cho một lớp cha |
| Việc tách khỏi người làm | Có | Không |
| Dùng với đội luồng ở [bài 6](./06-executor-service.md) | Được | Lãng phí |

### 2.2. start và run

```java
public class Main {
    static void who() {
        System.out.println("running in " + Thread.currentThread().getName());
    }

    public static void main(String[] args) throws InterruptedException {
        Thread t = new Thread(Main::who, "worker");
        t.run();                                   // gọi như hàm bình thường
        t.start();                                 // luồng mới gọi run
        t.join();
    }
}
```

**Kết quả:**

```text
running in main
running in worker
```

- `run()` chỉ là một **lời gọi hàm**. Không có luồng nào được tạo ra, `main` tự làm lấy.
- `start()` nhờ hệ điều hành mở một luồng mới, và **luồng mới** đó gọi `run()`. Lệnh `start()` trả về ngay, không chờ.

![Gọi run thì main tự làm, gọi start thì có người mới làm song song](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/01-start-run.png)

> [!WARNING]
> Gọi nhầm `run()` thì chương trình vẫn đúng kết quả, chỉ là **chạy tuần tự**. Không có lỗi nào báo cho bạn biết, nên rất dễ bỏ sót.

### 2.3. Mỗi luồng chỉ dùng một lần

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread t = new Thread(() -> System.out.println("hello"));
        t.start();
        t.join();
        try {
            t.start();
        } catch (IllegalThreadStateException e) {
            System.out.println("cannot start twice: " + e.getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
hello
cannot start twice: IllegalThreadStateException
```

Luồng làm xong việc là hết đời. Muốn làm lại thì tạo luồng mới với cùng `Runnable`, hoặc dùng đội luồng làm việc lâu dài ở bài 6.

---

## 3. Điều khiển luồng

### 3.1. Không ai hứa về thứ tự

```java
public class Main {
    static void count(String name) {
        for (int i = 1; i <= 4; i++) {
            System.out.print(name + i + " ");
            Thread.yield();                         // nhường lượt, cho dễ thấy xen kẽ
        }
    }

    public static void main(String[] args) throws InterruptedException {
        for (int round = 1; round <= 3; round++) {
            Thread a = new Thread(() -> count("a"));
            Thread b = new Thread(() -> count("b"));
            a.start();
            b.start();
            a.join();
            b.join();
            System.out.println();
        }
    }
}
```

**Kết quả:**

```text
a1 b1 a2 a3 b2 a4 b3 b4
a1 a2 a3 a4 b1 b2 b3 b4
a1 a2 a3 a4 b1 b2 b3 b4
```

Đây là kết quả của **một** lần chạy, máy bạn sẽ ra khác. Hệ điều hành chia lượt theo cách của nó. Hai điều chắc chắn:

- Trong **một** luồng, thứ tự luôn đúng: `a1` trước `a2`, `a2` trước `a3`.
- **Giữa** hai luồng, không có gì được hứa cả, trừ khi bạn dùng `join`, khóa, hay các công cụ ở những bài sau.

Code mà chỉ đúng khi "may mắn a chạy trước b" là code sai, dù có chạy đúng một nghìn lần.

### 3.2. join: chờ cho xong

```java
public class Main {
    static int total = 0;

    static void sum() {
        for (int i = 1; i <= 1000; i++) {
            total += i;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread t = new Thread(Main::sum);
        t.start();
        t.join();                                   // bỏ dòng này thì có thể in ra 0
        System.out.println("total = " + total);
    }
}
```

**Kết quả:**

```text
total = 500500
```

`main` đứng lại ở `t.join()` cho tới khi `t` xong. Ngoài việc chờ, `join` còn bảo đảm mọi thứ `t` đã ghi đều được `main` **nhìn thấy**. Lời bảo đảm thứ hai này tưởng là hiển nhiên, nhưng không phải, và là chủ đề của [bài 3](./03-volatile-and-atomic.md).

`join(500)` chờ tối đa 500 mili giây rồi đi tiếp, dù bên kia chưa xong.

### 3.3. sleep: nghỉ một lúc

`Thread.sleep(300)` cho luồng **hiện tại** nghỉ ít nhất 300 mili giây. Trong lúc nghỉ, nó không tốn CPU, người khác dùng.

Hai điều hay nhầm:

- Đó là hàm `static`. Viết `t.sleep(300)` thì người ngủ là **luồng đang chạy dòng đó**, không phải `t`.
- Đừng dùng `sleep` để "chờ cho chắc" luồng khác xong. Hôm nay 300 ms là đủ, ngày mai máy bận thì không đủ. Dùng `join`.

### 3.4. Luồng nền (daemon)

```java
public class Main {
    static void forever() {
        while (true) {
            System.out.println("  fan is spinning");
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                return;
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread fan = new Thread(Main::forever, "fan");
        fan.setDaemon(true);                        // phải đặt TRƯỚC khi start
        fan.start();
        Thread.sleep(250);
        System.out.println("shop closed");
    }
}
```

**Kết quả:**

```text
  fan is spinning
  fan is spinning
  fan is spinning
shop closed
```

Chương trình Java kết thúc khi **không còn luồng thường nào**. Luồng daemon không được tính, nên nó bị cắt ngang khi `main` xong. Bỏ dòng `setDaemon(true)` thì chương trình chạy mãi.

Vì bị cắt ngang, kể cả `finally` cũng không chạy, nên đừng giao cho daemon những việc như ghi file hay lưu database.

---

## 4. Một đời luồng

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Object key = new Object();
        Thread sleeper = new Thread(() -> {
            try {
                Thread.sleep(300);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            synchronized (key) {                    // cần chìa khóa mới vào được, học ở bài 2
                System.out.println("  got the key");
            }
        });

        System.out.println("created      : " + sleeper.getState());
        sleeper.start();
        System.out.println("started      : " + sleeper.getState());
        Thread.sleep(100);
        System.out.println("sleeping     : " + sleeper.getState());
        synchronized (key) {                        // main đang giữ chìa
            Thread.sleep(400);
            System.out.println("wants the key: " + sleeper.getState());
        }
        sleeper.join();
        System.out.println("finished     : " + sleeper.getState());
    }
}
```

**Kết quả:**

```text
created      : NEW
started      : RUNNABLE
sleeping     : TIMED_WAITING
wants the key: BLOCKED
  got the key
finished     : TERMINATED
```

![Vòng đời luồng: NEW, RUNNABLE, ba trạng thái chờ, TERMINATED](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/01-lifecycle.png)

| Trạng thái | Nghĩa là | Ở quán phở |
| :--- | :--- | :--- |
| `NEW` | Đã tạo, chưa `start` | Vừa ký hợp đồng |
| `RUNNABLE` | Đang chạy, hoặc sẵn sàng chờ tới lượt CPU | Đang làm, hoặc đứng chờ bếp trống |
| `BLOCKED` | Chờ lấy một cái khóa | Đứng ngoài cửa kho, người khác đang giữ chìa |
| `WAITING` | Chờ vô thời hạn: `join()`, `wait()` | Chờ bếp gọi |
| `TIMED_WAITING` | Chờ có hạn: `sleep(300)`, `join(500)` | Nghỉ giải lao 5 phút |
| `TERMINATED` | Đã xong | Ra về |

Java **không có** trạng thái tên `RUNNING`. Đang chạy thật hay chờ tới lượt CPU đều là `RUNNABLE`. Đây là chi tiết hay bị hỏi.

---

## 5. Dừng một luồng

### 5.1. Vỗ vai, không giết

Không có cách nào **ép** một luồng dừng ngay. Ngày xưa có `Thread.stop()`, nhưng nó cắt ngang giữa chừng, để lại dữ liệu dở dang, nên đã bị vô hiệu hóa. Cách đúng là **gửi tín hiệu** và để luồng tự dừng ở chỗ an toàn:

```java
public class Main {
    static void cook() {
        int bowls = 0;
        while (!Thread.currentThread().isInterrupted()) {     // có ai vỗ vai chưa?
            try {
                Thread.sleep(100);                            // nấu một tô
                bowls++;
            } catch (InterruptedException e) {                // bị vỗ vai lúc đang chờ
                System.out.println("  asked to stop while waiting");
                Thread.currentThread().interrupt();           // dựng lại cờ để vòng lặp thấy
            }
        }
        System.out.println("  clean the kitchen, " + bowls + " bowls today");
    }

    public static void main(String[] args) throws InterruptedException {
        Thread chef = new Thread(Main::cook);
        chef.start();
        Thread.sleep(350);
        chef.interrupt();                                     // vỗ vai
        chef.join();                                          // chờ dọn dẹp xong
        System.out.println("closed");
    }
}
```

**Kết quả:**

```text
  asked to stop while waiting
  clean the kitchen, 3 bowls today
closed
```

`interrupt()` làm đúng hai việc:

- Bật một lá cờ. Luồng tự hỏi bằng `isInterrupted()`.
- Nếu luồng đang ngủ hoặc chờ (`sleep`, `join`, `wait`), nó **thức dậy ngay** với `InterruptedException`, và lá cờ bị **hạ xuống**.

Vì cờ bị hạ, phải dựng lại, nếu không vòng lặp không biết và chạy tiếp. Lý do chi tiết đã có ở [bài 6 của Exceptions](../exceptions/06-best-practices.md#73-interruptedexception-đừng-nuốt-cái-vỗ-vai).

### 5.2. Luồng không chịu nghe

Vòng lặp tính toán mà không bao giờ hỏi `isInterrupted()` thì vỗ vai bao nhiêu cũng vô ích. Vì vậy, viết một việc chạy lâu thì phải **chừa sẵn chỗ để dừng**: kiểm tra cờ ở mỗi vòng lặp.

---

## 6. Exception trong luồng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread t = new Thread(() -> {
            throw new IllegalStateException("the stove is broken");
        }, "chef");
        t.setUncaughtExceptionHandler((who, e) ->
                System.out.println("[" + who.getName() + "] " + e.getMessage()));
        t.start();
        t.join();
        System.out.println("main continues, chef is " + t.getState());
    }
}
```

**Kết quả:**

```text
[chef] the stove is broken
main continues, chef is TERMINATED
```

Mỗi luồng có call stack riêng, nên `try/catch` ở `main` **không** bắt được exception của luồng khác. Luồng đó chết, còn những luồng khác vẫn chạy. Vì thế, một luồng nền quan trọng có thể đã chết từ hôm qua mà không ai biết. Hãy bắt exception **ngay trong việc** được giao, và ghi log.

---

## 7. Bao nhiêu luồng là vừa?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Luồng không miễn phí

```java
public class Main {
    static volatile int blackHole;

    public static void main(String[] args) throws InterruptedException {
        System.out.println("CPU cores: " + Runtime.getRuntime().availableProcessors());

        int n = 10_000;
        long start = System.nanoTime();
        for (int i = 0; i < n; i++) {
            blackHole++;                                      // tự làm
        }
        long direct = (System.nanoTime() - start) / 1000;

        start = System.nanoTime();
        for (int i = 0; i < n; i++) {
            Thread t = new Thread(() -> blackHole++);         // mỗi việc thuê một người mới
            t.start();
            t.join();
        }
        long threads = (System.nanoTime() - start) / 1000;
        System.out.println("creating a thread for each tiny job is over 100x slower: " + (threads > direct * 100));
    }
}
```

**Kết quả:**

```text
CPU cores: 2
creating a thread for each tiny job is over 100x slower: true
```

Tạo một luồng phải nhờ hệ điều hành và cần một vùng nhớ riêng cho stack (thường dành sẵn khoảng 1 MB). Với một việc bé tí, thuê người tốn hơn làm. Vì vậy người ta giữ một **đội luồng** làm hết việc này tới việc khác, là nội dung của [bài 6](./06-executor-service.md).

### 7.2. Thêm người có nhanh hơn không?

Tùy việc:

- **Việc tính toán** (nén ảnh, mã hóa): số luồng vượt quá số lõi CPU thì không nhanh hơn, chỉ thêm cảnh giành bếp.
- **Việc chờ đợi** (gọi API, đọc database): luồng chủ yếu đứng chờ, nên nhiều luồng hơn số lõi vẫn có lợi. Mục 1.1 cho thấy ba việc chờ chạy cùng lúc trên hai lõi vẫn chỉ mất 300 ms.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Có mấy luồng?

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread a = new Thread(() -> System.out.print(Thread.currentThread().getName() + " "), "A");
        Thread b = new Thread(() -> System.out.print(Thread.currentThread().getName() + " "), "B");
        a.run();
        b.start();
        b.join();
        a.start();
        a.join();
        System.out.println("end");
    }
}
```

**Kết quả:**

```text
main B A end
```

`a.run()` do `main` làm nên in `main`. Đó không phải là `start`, nên sau đó `a.start()` vẫn hợp lệ. Có hai `join` xen giữa nên thứ tự ở đây luôn cố định.

### 8.2. join đặt sai chỗ

```java
public class Main {
    static void work() {
        try {
            Thread.sleep(200);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        long start = System.nanoTime();
        for (int i = 0; i < 3; i++) {
            Thread t = new Thread(Main::work);
            t.start();
            t.join();                               // chờ ngay trong vòng lặp
        }
        System.out.println("about " + Math.round((System.nanoTime() - start) / 100_000_000.0) * 100 + " ms");
    }
}
```

**Kết quả:**

```text
about 600 ms
```

Thuê người thứ nhất, đứng chờ anh ta xong rồi mới thuê người thứ hai. Có ba luồng mà vẫn chạy **tuần tự**. Phải `start` hết, rồi mới `join` hết, thành hai vòng lặp.

### 8.3. main xong trước

```java
public class Main {
    public static void main(String[] args) {
        Thread t = new Thread(() -> {
            try {
                Thread.sleep(200);
            } catch (InterruptedException e) {
                return;
            }
            System.out.println("worker still finishes");
        });
        t.start();
        System.out.println("main ends");
    }
}
```

**Kết quả:**

```text
main ends
worker still finishes
```

`main` kết thúc không kéo theo các luồng khác. Chương trình chỉ tắt khi mọi luồng **không phải daemon** đã xong.

---

## 9. Ví dụ tổng hợp: tải nhiều file cùng lúc

Tải năm file, mỗi file một thời gian khác nhau. Yêu cầu: tải cùng lúc, có file hỏng thì những file khác vẫn xong, cuối cùng in báo cáo **đúng thứ tự ban đầu**.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    record Download(String name, int millis, boolean broken) { }

    static String fetch(Download d) throws InterruptedException {
        Thread.sleep(d.millis());                               // giả lập mạng
        if (d.broken()) {
            throw new IllegalStateException("404 not found");
        }
        return d.millis() * 2 + " KB";
    }

    public static void main(String[] args) throws InterruptedException {
        List<Download> list = List.of(new Download("a.png", 300, false), new Download("b.pdf", 100, false),
                new Download("c.zip", 400, false), new Download("d.txt", 50, true), new Download("e.mp3", 200, false));

        String[] result = new String[list.size()];              // mỗi luồng một ô riêng
        List<Thread> threads = new ArrayList<>();
        long start = System.nanoTime();

        for (int i = 0; i < list.size(); i++) {
            int slot = i;
            Download d = list.get(i);
            Thread t = new Thread(() -> {
                try {
                    result[slot] = "ok, " + fetch(d);
                } catch (InterruptedException e) {
                    result[slot] = "cancelled";
                } catch (RuntimeException e) {
                    result[slot] = "FAILED, " + e.getMessage();
                }
            }, "download-" + d.name());
            threads.add(t);
            t.start();                                          // bắt đầu hết
        }
        for (Thread t : threads) {
            t.join();                                           // rồi mới chờ hết
        }

        for (int i = 0; i < list.size(); i++) {
            System.out.println(list.get(i).name() + ": " + result[i]);
        }
        System.out.println("about " + Math.round((System.nanoTime() - start) / 100_000_000.0) * 100 + " ms instead of 1050");
    }
}
```

**Kết quả:**

```text
a.png: ok, 600 KB
b.pdf: ok, 200 KB
c.zip: ok, 800 KB
d.txt: FAILED, 404 not found
e.mp3: ok, 400 KB
about 400 ms instead of 1050
```

Bốn quyết định đáng học:

1. **Hai vòng lặp riêng** cho `start` và `join`.
2. **Mỗi luồng ghi vào ô của riêng mình**, không ai đụng ai, nên không cần khóa gì cả. Đây là cách an toàn nhất để nhiều luồng cùng trả kết quả.
3. Exception được bắt **bên trong** việc, đổi thành kết quả.
4. Luồng có tên, để khi treo còn biết file nào.

Viết thế này được, nhưng dài. Từ [bài 6](./06-executor-service.md) bạn sẽ làm lại trong vài dòng.

---

## 10. Lộ trình 10 bài Đa luồng

![Lộ trình mười bài: hiểu luồng, giữ an toàn, giao việc, và làm thật](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/multithreading/01-roadmap.png)

| Bài | Bạn sẽ trả lời được |
| :--- | :--- |
| **1. Thread** | Luồng là gì, `start` khác `run` ở đâu? |
| [2. synchronized](./02-synchronized.md) | Vì sao đếm hai triệu lần lại ra thiếu? |
| [3. volatile và Atomic](./03-volatile-and-atomic.md) | Vì sao luồng này đổi mà luồng kia không thấy? |
| [4. Lock và deadlock](./04-locks-and-deadlock.md) | Hai luồng chờ nhau mãi mãi thì sao? |
| [5. Producer và consumer](./05-producer-consumer.md) | Người làm ra và người tiêu thụ phối hợp thế nào? |
| [6. ExecutorService](./06-executor-service.md) | Dùng đội luồng ra sao, bao nhiêu luồng là vừa? |
| [7. CompletableFuture](./07-completable-future.md) | Nối các việc chạy nền mà không phải đứng chờ? |
| [8. Bộ công cụ có sẵn](./08-concurrent-utilities.md) | `ConcurrentHashMap`, `CountDownLatch`, `Semaphore` dùng khi nào? |
| [9. Virtual thread](./09-virtual-threads.md) | Mở một trăm nghìn luồng được không? |
| [10. Quy tắc thực tế](./10-best-practices.md) | Viết sao cho an toàn, và lỗi thì tìm thế nào? |

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Gọi `run()` thay cho `start()` | Chạy tuần tự, không báo lỗi |
| 2 | `start()` hai lần | `IllegalThreadStateException` |
| 3 | `start` rồi `join` ngay trong cùng vòng lặp | Nhiều luồng mà vẫn lần lượt. Tách hai vòng |
| 4 | Dùng `sleep` để chờ luồng khác | Lúc được lúc không. Dùng `join` |
| 5 | Dựa vào thứ tự chạy giữa các luồng | Không ai hứa. Phải đồng bộ |
| 6 | `catch (InterruptedException e) { }` | Luồng không dừng được. Dựng lại cờ rồi thoát |
| 7 | Bọc `try/catch` quanh `start()` để bắt lỗi của luồng | Không bắt được. Bắt bên trong việc |
| 8 | Quên `setDaemon` cho việc chạy mãi | Chương trình không bao giờ tắt |
| 9 | Mỗi việc nhỏ tạo một luồng mới | Tốn hơn cả việc cần làm. Dùng đội luồng |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Luồng** là một dòng công việc trong chương trình. Các luồng **dùng chung heap**, stack thì riêng.
> - `Runnable` là việc, `Thread` là người làm. **`start()`** tạo luồng mới, **`run()`** chỉ là gọi hàm.
> - Giữa các luồng **không có thứ tự** nào được hứa. Muốn chờ thì `join()`.
> - `start` hết rồi mới `join` hết.
> - Sáu trạng thái: `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING`, `TERMINATED`.
> - Dừng bằng `interrupt()`: gửi tín hiệu, luồng tự dừng. Bắt `InterruptedException` thì dựng lại cờ.
> - Luồng tốn tài nguyên. Việc tính toán thì đừng nhiều hơn số lõi, việc chờ đợi thì nhiều hơn được.

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Đọc và sửa

Đoạn này muốn chạy ba việc cùng lúc rồi in `all done`. Có **ba** lỗi, tìm và sửa:

```java
// có lỗi
for (String name : List.of("a", "b", "c")) {
    Thread t = new Thread(() -> work(name));
    t.run();
}
Thread.sleep(1000);      // chắc là đủ
System.out.println("all done");
```

<details>
<summary><b>Gợi ý</b></summary>

`run` hay `start`? Một giây có chắc đủ không? Muốn `join` thì phải giữ lại cái gì?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `t.run()` chạy tuần tự trong `main`. Phải là `t.start()`.
2. `Thread.sleep(1000)` là chờ hú họa. Phải `join`.
3. Biến `t` mất sau mỗi vòng, nên không có gì để `join`. Phải cất vào danh sách.

```java
List<Thread> threads = new ArrayList<>();
for (String name : List.of("a", "b", "c")) {
    Thread t = new Thread(() -> work(name));
    t.start();
    threads.add(t);
}
for (Thread t : threads) {
    t.join();
}
System.out.println("all done");
```

</details>

### 13.2. Vừa: Chia nhau đếm số nguyên tố

Đếm số nguyên tố trong khoảng 1 tới 200.000 bằng `k` luồng, mỗi luồng một đoạn. Kết quả phải giống hệt khi làm một mình. In số đếm của từng luồng và tổng, với `k` bằng 1 và bằng 4.

**Kết quả cần in ra:**

```text
1 threads [17984] total 17984
4 threads [5133, 4459, 4256, 4136] total 17984
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi luồng ghi vào một ô riêng của mảng `int[] found`, `main` cộng lại sau khi `join`. Đoạn cuối phải gánh cả phần lẻ khi chia không hết.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Arrays;

public class Main {
    static boolean isPrime(int n) {
        if (n < 2) {
            return false;
        }
        for (int d = 2; (long) d * d <= n; d++) {
            if (n % d == 0) {
                return false;
            }
        }
        return true;
    }

    static int[] count(int max, int k) throws InterruptedException {
        int[] found = new int[k];
        Thread[] threads = new Thread[k];
        int size = max / k;
        for (int i = 0; i < k; i++) {
            int slot = i;
            int from = i * size + 1;
            int to = i == k - 1 ? max : (i + 1) * size;
            threads[i] = new Thread(() -> {
                int c = 0;                              // đếm vào biến riêng trước
                for (int n = from; n <= to; n++) {
                    if (isPrime(n)) {
                        c++;
                    }
                }
                found[slot] = c;                        // xong mới ghi một lần
            });
            threads[i].start();
        }
        for (Thread t : threads) {
            t.join();
        }
        return found;
    }

    public static void main(String[] args) throws InterruptedException {
        for (int k : new int[]{1, 4}) {
            int[] found = count(200_000, k);
            System.out.println(k + " threads " + Arrays.toString(found) + " total " + Arrays.stream(found).sum());
        }
    }
}
```

Đoạn đầu có nhiều số nguyên tố hơn, nhưng đoạn cuối mới là đoạn **tốn công nhất**, vì số lớn phải thử nhiều ước hơn. Chia đều **số lượng** không có nghĩa là chia đều **công việc**.

</details>

### 13.3. Khó: Đồng hồ đếm ngược có nút hủy

Viết lớp `Countdown` nhận số giây và hai việc: `onTick` (mỗi nhịp) và `onFinish`. Có `start()`, `cancel()` và `await()` để chờ kết thúc. Hủy giữa chừng thì `onFinish` **không** chạy, và đồng hồ dừng ngay, không chờ hết nhịp hiện tại. Để thử nhanh, mỗi nhịp là 100 ms.

**Kết quả cần in ra:**

```text
3... 2... 1... liftoff!
9... 8... 7... cancelled
bye
```

<details>
<summary><b>Gợi ý</b></summary>

`cancel()` gọi `thread.interrupt()`. Trong luồng, `sleep` ném `InterruptedException` thì `return` luôn.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.function.IntConsumer;

class Countdown {
    private final Thread thread;

    Countdown(int from, IntConsumer onTick, Runnable onFinish) {
        this.thread = new Thread(() -> {
            try {
                for (int i = from; i > 0; i--) {
                    onTick.accept(i);
                    Thread.sleep(100);
                }
            } catch (InterruptedException e) {
                System.out.println("cancelled");
                return;
            }
            onFinish.run();
        }, "countdown");
    }

    Countdown start() {
        thread.start();
        return this;
    }

    void cancel() {
        thread.interrupt();
    }

    void await() throws InterruptedException {
        thread.join();
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        IntConsumer tick = i -> System.out.print(i + "... ");

        new Countdown(3, tick, () -> System.out.println("liftoff!")).start().await();

        Countdown second = new Countdown(9, tick, () -> System.out.println("never printed")).start();
        Thread.sleep(250);
        second.cancel();
        second.await();
        System.out.println("bye");
    }
}
```

Luồng thức dậy ngay khi bị vỗ vai, giữa lúc đang ngủ. Nếu dùng một biến `boolean` thay cho `interrupt`, nó phải ngủ hết nhịp rồi mới xem được biến.

</details>

---

## 14. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Luồng là gì?</summary>

Một dòng công việc chạy bên trong chương trình. Một chương trình có thể có nhiều luồng chạy đồng thời.

</details>

<details>
<summary><b>Câu 2:</b> Luồng khác tiến trình thế nào?</summary>

Tiến trình có bộ nhớ riêng. Các luồng trong cùng tiến trình dùng chung heap, chỉ có stack riêng.

</details>

<details>
<summary><b>Câu 3:</b> Code trong hàm <code>main</code> chạy ở luồng nào?</summary>

Luồng tên là `main`, do máy ảo Java tạo sẵn. Bạn đã viết chương trình có luồng ngay từ bài Hello World. Bộ dọn rác cũng chạy trên những luồng riêng của nó.

</details>

<details>
<summary><b>Câu 4:</b> Đồng thời và song song khác nhau thế nào?</summary>

Đồng thời là nhiều việc cùng dang dở, một lõi CPU cũng làm được. Song song là nhiều việc thật sự chạy cùng một lúc, cần nhiều lõi.

</details>

<details>
<summary><b>Câu 5:</b> Các luồng dùng chung những gì, riêng những gì?</summary>

Chung các đối tượng trên heap và biến `static`. Riêng stack, tức là biến cục bộ và tham số.

</details>

### Tạo luồng

<details>
<summary><b>Câu 6:</b> Có mấy cách tạo luồng cơ bản? Nên dùng cách nào?</summary>

Đưa `Runnable` cho `Thread`, hoặc kế thừa `Thread`. Nên dùng `Runnable` vì tách việc khỏi người làm và không mất quyền kế thừa.

</details>

<details>
<summary><b>Câu 7:</b> <code>start()</code> và <code>run()</code> khác nhau thế nào?</summary>

`start()` tạo luồng mới rồi luồng đó gọi `run()`. Gọi thẳng `run()` thì chạy ngay trong luồng hiện tại.

</details>

<details>
<summary><b>Câu 8:</b> Gọi <code>start()</code> hai lần trên cùng một <code>Thread</code> thì sao?</summary>

Ném `IllegalThreadStateException`. Luồng đã chạy xong cũng không khởi động lại được. Muốn làm lại việc đó thì tạo một `Thread` mới.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao nên đặt tên cho luồng?</summary>

Để đọc log và thread dump biết luồng đó làm việc gì. `Thread-7` không nói lên điều gì, còn `invoice-sender` thì biết ngay phải tìm ở đâu.

</details>

<details>
<summary><b>Câu 10:</b> Lấy tên luồng đang chạy bằng cách nào?</summary>

`Thread.currentThread().getName()`. Rất tiện để in thử xem đoạn code nào chạy trên luồng nào.

</details>

### Điều khiển

<details>
<summary><b>Câu 11:</b> Hai luồng cùng chạy thì luồng nào in trước?</summary>

Không xác định. Hệ điều hành quyết định, mỗi lần chạy có thể khác.

</details>

<details>
<summary><b>Câu 12:</b> <code>join()</code> làm gì?</summary>

Làm luồng hiện tại chờ cho tới khi luồng kia kết thúc, và bảo đảm thấy được mọi thứ luồng kia đã ghi.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao <code>start</code> rồi <code>join</code> ngay trong cùng một vòng lặp là sai?</summary>

Vì phải chờ luồng này xong mới tạo luồng kế tiếp, nên thành ra chạy tuần tự.

</details>

<details>
<summary><b>Câu 14:</b> <code>t.sleep(100)</code> làm luồng nào ngủ?</summary>

Luồng đang chạy dòng lệnh đó, vì `sleep` là phương thức `static`.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao không nên dùng <code>sleep</code> để chờ luồng khác làm xong?</summary>

Không biết trước cần bao lâu. Máy bận thì thời gian đó không đủ. Dùng `join`.

</details>

<details>
<summary><b>Câu 16:</b> Luồng daemon là gì?</summary>

Luồng chạy nền. Khi chỉ còn luồng daemon thì chương trình kết thúc và chúng bị cắt ngang.

</details>

<details>
<summary><b>Câu 17:</b> <code>setDaemon(true)</code> phải gọi lúc nào?</summary>

Trước `start()`. Gọi sau khi luồng đã chạy thì ném `IllegalThreadStateException`.

</details>

### Vòng đời

<details>
<summary><b>Câu 18:</b> Kể sáu trạng thái của luồng.</summary>

`NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING`, `TERMINATED`.

</details>

<details>
<summary><b>Câu 19:</b> <code>BLOCKED</code> và <code>WAITING</code> khác nhau thế nào?</summary>

`BLOCKED` là chờ lấy khóa `synchronized`. `WAITING` là chờ luồng khác báo hiệu hoặc kết thúc, ví dụ `join()` hay `wait()`.

</details>

<details>
<summary><b>Câu 20:</b> Đang ngủ bằng <code>sleep(300)</code> thì ở trạng thái nào?</summary>

`TIMED_WAITING`. Chữ `TIMED` nghĩa là có hạn giờ, tới giờ thì tự dậy. `join()` không có hạn thì là `WAITING`.

</details>

<details>
<summary><b>Câu 21:</b> Có trạng thái <code>RUNNING</code> không?</summary>

Không. Đang chạy hay chờ tới lượt CPU đều là `RUNNABLE`. Java không phân biệt hai chuyện này, vì việc chia CPU là của hệ điều hành và đổi hàng nghìn lần mỗi giây.

</details>

### Dừng luồng

<details>
<summary><b>Câu 22:</b> Làm sao dừng một luồng cho đúng?</summary>

Gọi `interrupt()` để gửi tín hiệu, và viết luồng sao cho nó kiểm tra tín hiệu rồi tự dừng.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao không dùng <code>Thread.stop()</code>?</summary>

Nó cắt ngang giữa chừng, để lại dữ liệu dở dang. Nó đã bị vô hiệu hóa.

</details>

<details>
<summary><b>Câu 24:</b> <code>interrupt()</code> một luồng đang <code>sleep</code> thì chuyện gì xảy ra?</summary>

Luồng thức dậy ngay với `InterruptedException`, và cờ ngắt bị hạ xuống.

</details>

<details>
<summary><b>Câu 25:</b> Bắt <code>InterruptedException</code> xong nên làm gì?</summary>

Dựng lại cờ bằng `Thread.currentThread().interrupt()` rồi dọn dẹp và thoát, hoặc ném tiếp.

</details>

### Đào sâu

<details>
<summary><b>Câu 26:</b> <code>try/catch</code> ở <code>main</code> có bắt được exception của luồng khác không?</summary>

Không. Mỗi luồng có call stack riêng. Phải bắt ngay bên trong `run()`, hoặc đặt `setUncaughtExceptionHandler` cho luồng đó.

</details>

<details>
<summary><b>Câu 27:</b> <code>main</code> kết thúc thì các luồng khác có dừng không?</summary>

Không, trừ các luồng daemon. Chương trình chờ mọi luồng thường làm xong.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao không nên tạo luồng mới cho mỗi việc nhỏ?</summary>

Tạo luồng tốn thời gian và bộ nhớ, có khi hơn cả việc cần làm.

</details>

<details>
<summary><b>Câu 29:</b> Việc tính toán thì bao nhiêu luồng là hợp lý?</summary>

Khoảng bằng số lõi CPU. Nhiều hơn không nhanh hơn. Máy 8 lõi thì cùng lúc chỉ có 8 phép tính thật sự chạy. Thêm nữa chỉ tốn công đổi qua đổi lại. Lấy số lõi bằng `Runtime.getRuntime().availableProcessors()`.

</details>

<details>
<summary><b>Câu 30:</b> Cách an toàn nhất để nhiều luồng cùng trả kết quả là gì?</summary>

Mỗi luồng ghi vào một chỗ riêng, rồi gộp lại sau khi `join`.

</details>

---

| [« Phần Lambda và Stream: Quy tắc thực tế](../lambda-and-streams/09-best-practices.md) | [Về đầu trang](#bài-1-làm-nhiều-việc-cùng-lúc-thread) | [Bài 2: synchronized »](./02-synchronized.md) |
| :--- | :---: | ---: |
