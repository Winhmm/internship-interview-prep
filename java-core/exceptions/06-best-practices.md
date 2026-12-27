# Bài 6: Quy tắc thực tế (Best Practices)

> **Java Core · Exceptions · Bài 6/6**
>
> Năm bài qua bạn đã biết mọi cú pháp. Nhưng biết cú pháp chưa phải là biết dùng. Phần lớn sự cố nghiêm trọng không đến từ việc **thiếu** `try/catch`, mà từ những `catch` viết sai: giấu lỗi, bắt quá rộng, ghi log mà không nói được gì. Bài cuối này gom lại những quy tắc mà các nhóm làm việc chuyên nghiệp đều theo, mỗi quy tắc kèm một ví dụ chạy thật cho thấy **vì sao**.

**Sau bài này bạn sẽ nắm được:**

- [x] Nhận ra và sửa những kiểu `catch` gây hại
- [x] Ghi log đúng cách: một lần, đủ dấu vết
- [x] Biết nên bắt ở đâu trong một ứng dụng nhiều tầng
- [x] Viết lời nhắn mà đồng nghiệp đọc là sửa được ngay
- [x] Xử lý exception trong luồng khác, và `InterruptedException`
- [x] Trả lời "exception có chậm không?" bằng con số
- [x] Nhìn lại cả 6 bài và mười câu phỏng vấn hay gặp nhất

**Bản đồ bài học:**

```mermaid
mindmap
  root((Quy tắc thực tế))
    Đừng giấu
      Không catch trống
      Không trả về null
    Bắt đúng
      Loại cụ thể
      Đúng tầng
    Ghi log
      Một lần
      Kèm exception
    Lời nhắn
      Quy định và giá trị
      Không lộ bí mật
    Dữ liệu
      Kiểm tra trước đổi sau
    Nhiều luồng
      Luồng khác không ném về main
      Future giữ lỗi
      Trả lại cờ ngắt
    Tốc độ
      Vào try gần như miễn phí
      Tạo exception mới tốn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **đèn báo dầu trên xe**: đèn sáng thì đi kiểm tra dầu, đừng dán băng keo đen lên đèn.
> 2. Khi dạy, phát cho mỗi nhóm một đoạn `catch` xấu trong [mục 12](#12-lỗi-thường-gặp), hỏi: "ba tháng sau có sự cố, bạn mất bao lâu để tìm ra?".
> 3. Mở một dự án cũ của mình, tìm chữ `catch`, soi từng cái theo bài này. Đó là bài tập tốt nhất.

> [!NOTE]
> **Kiến thức cần có trước:** cả năm bài trước, nhất là [Bài 3](./03-checked-and-unchecked.md) và [Bài 4](./04-custom-exceptions.md). Mục 7 có dùng luồng (thread), chưa học thì cứ đọc lướt.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21, trừ hai đoạn có ghi "minh họa".

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Đừng giấu lỗi](#1-đừng-giấu-lỗi)
2. [Bắt đúng thứ cần bắt](#2-bắt-đúng-thứ-cần-bắt)
3. [Ghi log](#3-ghi-log)
4. [Bắt ở đâu?](#4-bắt-ở-đâu)
5. [Lời nhắn tốt](#5-lời-nhắn-tốt)
6. [Hỏng thì trả về như cũ](#6-hỏng-thì-trả-về-như-cũ)
7. [Exception và nhiều luồng](#7-exception-và-nhiều-luồng)
8. [Exception có chậm không?](#8-exception-có-chậm-không)
9. [Kiểm thử đường hỏng](#9-kiểm-thử-đường-hỏng)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Ví dụ tổng hợp: nhập kho từ file](#11-ví-dụ-tổng-hợp-nhập-kho-từ-file)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Nhìn lại cả 6 bài](#14-nhìn-lại-cả-6-bài)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Anh Hải chạy xe tải. Một hôm, đèn báo dầu trên bảng đồng hồ sáng đỏ. Đang vội giao hàng, anh lấy miếng **băng keo đen** dán lên cái đèn.

Đèn hết sáng. Xe vẫn chạy. Anh thấy mình thật thông minh.

Hai tuần sau, máy xe bó cứng giữa đèo. Thợ hỏi: *"Trước đó xe có báo gì không anh?"* Anh Hải im lặng. Thay dầu mất hai trăm nghìn. Thay máy mất bốn mươi triệu.

Một khối `catch` trống chính là miếng băng keo đó:

```java
try {
    checkOil();
} catch (Exception e) {
    // xong, hết đỏ rồi
}
```

Người thợ giỏi không phải người có chiếc xe không bao giờ sáng đèn. Đó là người **thấy đèn sáng là biết phải làm gì**.

![Dán băng keo lên đèn báo dầu thì đèn tắt nhưng máy vẫn hỏng, giống như catch để trống](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/06-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Nuốt lỗi (swallow)** | Bắt rồi không làm gì | Dán băng keo lên đèn |
| **Log** | Nhật ký chương trình ghi lại để xem sau | Sổ trực của bảo vệ |
| **Tầng biên (boundary)** | Nơi chương trình tiếp xúc bên ngoài: controller, `main` | Quầy lễ tân |
| **Bắt toàn cục (global handler)** | Một chỗ bắt mọi thứ lọt lưới | Người trực tổng đài |
| **Cờ ngắt (interrupt flag)** | Dấu hiệu "hãy dừng lại" gửi tới một luồng | Vỗ vai người đang ngủ |
| **`Future`** | Phiếu hẹn lấy kết quả của việc chạy ở luồng khác | Phiếu hẹn lấy ảnh |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 5, 14 | Tránh được những lỗi gây hại nhất |
| **Lần hai** | 3, 4, 6, 9, 11 | Viết xử lý lỗi như trong dự án thật |
| **Khi ôn phỏng vấn** | 7, 8, 10 | Trả lời câu hỏi về luồng và tốc độ |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Đừng giấu lỗi

### 1.1. Miếng băng keo

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static final List<String> DATABASE = new ArrayList<>();

    static void saveOrder(String order) {
        try {
            if (order.contains("'")) {
                throw new IllegalStateException("bad character in: " + order);
            }
            DATABASE.add(order);
        } catch (IllegalStateException e) {
            // TODO: handle later
        }
    }

    public static void main(String[] args) {
        for (String order : List.of("matcha", "Lay's", "coffee")) {
            saveOrder(order);
            System.out.println("Thank you! Your " + order + " is on the way");
        }
        System.out.println("really saved: " + DATABASE);
    }
}
```

**Kết quả:**

```text
Thank you! Your matcha is on the way
Thank you! Your Lay's is on the way
Thank you! Your coffee is on the way
really saved: [matcha, coffee]
```

Khách mua gói khoai Lay's nhận được lời cảm ơn, đã trả tiền, và **không bao giờ có hàng**. Không dòng log nào, không ai biết, cho tới khi khách gọi điện mắng.

Khi viết `catch`, bạn chỉ có bốn lựa chọn tử tế:

| Lựa chọn | Khi nào |
| :--- | :--- |
| **Xử lý thật**: thử lại, dùng phương án dự phòng | Bạn biết cách giải quyết |
| **Dịch rồi ném tiếp**, kèm nguyên nhân | Tầng trên mới quyết định được |
| **Ghi log rồi trả lời tử tế** | Bạn là tầng cuối cùng |
| **Không bắt** | Ba điều trên đều không |

Hiếm hoi mới có lúc bỏ qua là đúng, ví dụ xóa một file tạm mà nó đã biến mất. Khi đó phải **viết chú thích vì sao**, và đặt tên biến là `ignored` cho người đọc yên tâm.

### 1.2. Trả về null cũng là giấu

```java
public class Main {
    static Integer findPrice(String text) {
        try {
            return Integer.parseInt(text);
        } catch (NumberFormatException e) {
            return null;                             // đẩy rắc rối đi chỗ khác
        }
    }

    public static void main(String[] args) {
        Integer price = findPrice("35k");
        // ... một trăm dòng code sau ...
        System.out.println(price * 2);
    }
}
```

**Kết quả:**

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because "price" is null
	at Main.main(Main.java:13)
```

Lỗi thật là `"35k"`, nhưng thứ người ta nhìn thấy là `NullPointerException` ở một nơi khác, không có `35k` nào trong đó. Giấu một lỗi dễ thì sinh ra một lỗi khó.

Muốn nói "có thể không có" thì dùng `Optional<Integer>`: người gọi nhìn kiểu trả về là biết phải kiểm tra. Còn dữ liệu sai thì cứ để exception bay lên.

---

## 2. Bắt đúng thứ cần bắt

### 2.1. catch (Exception e) là tấm lưới quá to

```java
import java.util.Map;

public class Main {
    static final Map<String, Integer> PRICES = Map.of("matcha", 35000);

    static void order(String item, String quantity) {
        try {
            int total = PRICES.get(item) * Integer.parseInt(quantity);
            System.out.println("total " + total);
        } catch (Exception e) {
            System.out.println("Quantity must be a number");      // tưởng chỉ có một kiểu hỏng
        }
    }

    public static void main(String[] args) {
        order("matcha", "2");
        order("matcha", "two");
        order("peach tea", "2");
    }
}
```

**Kết quả:**

```text
total 70000
Quantity must be a number
Quantity must be a number
```

Khách thứ ba gõ số lượng `2` hoàn toàn đúng mà bị mắng là "phải nhập số". Lỗi thật là **không có món đó trong bảng giá**, `get` trả về `null`, sinh `NullPointerException`, và bị tấm lưới to hốt luôn. Đổi thành `catch (NumberFormatException e)` thì lỗi thật lộ ra ngay lần chạy đầu tiên.

**Vậy có bao giờ được `catch (Exception e)` không?** Có, ở **tầng biên**: nơi cuối cùng trước khi ra khỏi chương trình, như ở [mục 4](#4-bắt-ở-đâu). Còn `catch (Throwable t)` thì gần như không bao giờ, vì nó ôm cả `OutOfMemoryError`.

### 2.2. Đừng dùng exception thay cho if

```java
public class Main {
    static int sumBad(int[] a) {
        int sum = 0;
        int i = 0;
        try {
            while (true) {
                sum += a[i++];                        // chạy tới khi văng ra ngoài mảng
            }
        } catch (ArrayIndexOutOfBoundsException e) {
            return sum;
        }
    }

    static int sumGood(int[] a) {
        int sum = 0;
        for (int x : a) {
            sum += x;
        }
        return sum;
    }

    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        System.out.println(sumBad(a) + " " + sumGood(a));
    }
}
```

**Kết quả:**

```text
6 6
```

Cùng kết quả, nhưng cách trên đánh lừa người đọc: hết mảng là chuyện **bình thường**, sao lại gọi là ngoại lệ? Nó còn chậm hơn và che mất lỗi thật nếu thân vòng lặp cũng vượt chỉ số.

Quy tắc: **chuyện xảy ra mỗi ngày thì dùng `if`. Chuyện đáng lẽ không nên xảy ra mới dùng exception.** Kiểm tra trước được thì kiểm tra: `it.hasNext()`, `map.containsKey()`, `list.isEmpty()`.

Ngoại lệ của quy tắc: `Integer.parseInt`. Java không có hàm "có phải số không", nên bắt `NumberFormatException` là cách làm bình thường.

---

## 3. Ghi log

### 3.1. Một lỗi, một lần

Kiểu "bắt, ghi log, ném tiếp" ở mỗi tầng rất phổ biến, và rất phiền:

```java
public class Main {
    static void log(String where, Exception e) {
        System.out.println("ERROR [" + where + "] " + e.getMessage());
    }

    static void repository() {
        try {
            throw new IllegalStateException("connection lost");
        } catch (IllegalStateException e) {
            log("repository", e);
            throw e;
        }
    }

    static void service() {
        try {
            repository();
        } catch (IllegalStateException e) {
            log("service", e);
            throw e;
        }
    }

    public static void main(String[] args) {
        try {
            service();
        } catch (IllegalStateException e) {
            log("controller", e);
        }
    }
}
```

**Kết quả:**

```text
ERROR [repository] connection lost
ERROR [service] connection lost
ERROR [controller] connection lost
```

Một sự cố, ba dòng `ERROR`. Thực tế mỗi dòng còn kèm năm chục dòng dấu vết. Người trực đêm nhìn vào tưởng có ba sự cố khác nhau.

Quy tắc: **hoặc ghi log, hoặc ném tiếp, không làm cả hai.** Người **cuối cùng** nhận exception là người ghi. Dấu vết đã có đủ đường đi nên không mất gì cả.

### 3.2. Đưa cả exception cho log

Với SLF4J, thư viện ghi log mà Spring Boot dùng sẵn:

```java
// minh họa, cần thư viện SLF4J
log.error("payment failed");                              // mất cả loại lỗi lẫn dấu vết
log.error("payment failed: " + e.getMessage());           // có khi ra: "payment failed: null"
log.error("payment failed for order {}", orderId, e);     // đúng: e là tham số CUỐI, không có {} cho nó
```

Dòng thứ hai trông ổn nhưng rất tệ. Nhớ lại [bài 1](./01-overview.md#51-tám-exception-phổ-biến): nhiều exception có lời nhắn là `null`. Dòng thứ ba in đủ loại lỗi, dấu vết và mọi `Caused by`.

`e.printStackTrace()` thì in thẳng ra màn hình, không có giờ, không có mức độ, không vào file log. Dùng lúc học thì được, trong dự án thì không.

---

## 4. Bắt ở đâu?

![Bốn tầng: repository dịch lỗi kỹ thuật, service ném lỗi nghiệp vụ, controller không bắt, nơi bắt toàn cục ghi log và trả lời](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/06-where.png)

| Tầng | Thường làm gì với exception |
| :--- | :--- |
| Repository | Dịch lỗi kỹ thuật thành loại chung. Spring Data đã lo |
| Service | **Ném** lỗi nghiệp vụ. Hiếm khi bắt, trừ khi có phương án dự phòng |
| Controller | Không bắt |
| Nơi bắt toàn cục | Bắt tất cả. Lỗi nghiệp vụ thì trả lời rõ ràng, lỗi lạ thì ghi log và trả lời chung chung |

Điều làm người mới bất ngờ: **đa số các hàm không có `try/catch` nào**. Code sạch là code mà phần chính đọc như một câu chuyện, còn chuyện chẳng lành được gom về một chỗ.

Chương trình không dùng Spring cũng có "nơi bắt toàn cục", đặt bằng một dòng:

```java
public class Main {
    public static void main(String[] args) {
        Thread.setDefaultUncaughtExceptionHandler((thread, e) ->
                System.out.println("[" + thread.getName() + "] please call support, reason: " + e));

        System.out.println("working");
        String s = null;
        s.length();
        System.out.println("never here");
    }
}
```

**Kết quả:**

```text
working
[main] please call support, reason: java.lang.NullPointerException: Cannot invoke "String.length()" because "s" is null
```

Chương trình vẫn dừng, nhưng bạn có cơ hội cuối cùng để ghi lại và nói lời tử tế.

---

## 5. Lời nhắn tốt

Người đọc lời nhắn của bạn là đồng nghiệp lúc nửa đêm, và rất có thể **chính là bạn** ba tháng sau.

| Tệ | Tốt | Khác nhau ở |
| :--- | :--- | :--- |
| `"error"` | `"cannot send invoice 17"` | Nói **việc gì** đang làm |
| `"invalid age"` | `"age must be 0 to 150, got -5"` | Có **quy định** và **giá trị** |
| `"file not found"` | `"config file not found: /app/config.yml"` | Có **đường dẫn** cụ thể |
| `"login failed: an / Abc@123"` | `"login failed for user an"` | Không lộ mật khẩu |

Phân biệt hai người nghe:

- **Đồng nghiệp**, qua log: càng cụ thể càng tốt, có mã đơn, giá trị, đường dẫn.
- **Khách hàng**, qua màn hình: nói họ **nên làm gì tiếp**. Đừng cho họ thấy tên lớp, câu SQL hay đường dẫn máy chủ. Kẻ xấu rất thích những thứ đó.

---

## 6. Hỏng thì trả về như cũ

Exception ném ra giữa chừng, đối tượng có thể bị bỏ lại trong trạng thái **nửa nạc nửa mỡ**:

```java
import java.util.ArrayList;
import java.util.List;

class Cart {
    final List<String> items = new ArrayList<>();
    int total = 0;

    void addBad(String name, String price) {
        items.add(name);                          // đã đổi
        total += Integer.parseInt(price);         // rồi mới hỏng
    }

    void addGood(String name, String price) {
        int value = Integer.parseInt(price);      // việc có thể hỏng: làm trước
        items.add(name);                          // chắc chắn rồi mới đổi
        total += value;
    }
}

public class Main {
    public static void main(String[] args) {
        Cart bad = new Cart();
        Cart good = new Cart();
        try {
            bad.addBad("tea", "15k");
        } catch (NumberFormatException e) {
            System.out.println("bad : " + bad.items + " total " + bad.total);
        }
        try {
            good.addGood("tea", "15k");
        } catch (NumberFormatException e) {
            System.out.println("good: " + good.items + " total " + good.total);
        }
    }
}
```

**Kết quả:**

```text
bad : [tea] total 0
good: [] total 0
```

Giỏ thứ nhất có một ly trà giá 0 đồng. Bắt được exception rồi mà dữ liệu vẫn hỏng, và sẽ gây ra lỗi khác về sau.

Ba cách, từ dễ tới khó:

1. **Tính trước, đổi sau**, như `addGood`. Dùng được trong đa số trường hợp.
2. **Làm trên bản sao**, xong xuôi thì thay bản cũ bằng bản mới.
3. **Để database lo** bằng [transaction](../../database/sql/08-transactions.md): hỏng là hoàn tác tất cả.

---

## 7. Exception và nhiều luồng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Muốn học luồng từ đầu, xem [phần Đa luồng](../multithreading/01-threads.md).

### 7.1. Luồng khác hỏng, main không biết

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        try {
            Thread worker = new Thread(() -> {
                throw new IllegalStateException("printer on fire");
            }, "printer");
            worker.start();
            worker.join();
            System.out.println("main: everything looks fine");
        } catch (IllegalStateException e) {
            System.out.println("main caught it");
        }
    }
}
```

**Kết quả:**

```text
Exception in thread "printer" java.lang.IllegalStateException: printer on fire
	at Main.lambda$main$0(Main.java:5)
	at java.base/java.lang.Thread.run(Thread.java:1583)
main: everything looks fine
```

`catch` trong `main` **không** bắt được. Mỗi luồng có call stack riêng, exception đi lên tới đáy của **chồng nó đang ở**, rồi luồng đó chết. Luồng `main` chạy tiếp như không có gì.

### 7.2. ExecutorService giữ lỗi trong phong bì

```java
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        try (ExecutorService pool = Executors.newFixedThreadPool(1)) {
            Future<Integer> price = pool.submit(() -> Integer.parseInt("35k"));
            Thread.sleep(200);
            System.out.println("submitted, no error printed");
            try {
                System.out.println(price.get());
            } catch (ExecutionException e) {                    // mở phong bì
                System.out.println("real reason: " + e.getCause());
            }
        }
    }
}
```

**Kết quả:**

```text
submitted, no error printed
real reason: java.lang.NumberFormatException: For input string: "35k"
```

Việc đã hỏng từ lâu mà **không có dòng đỏ nào**. `submit` cất exception vào `Future`, chỉ khi bạn gọi `get()` nó mới hiện ra, bọc trong `ExecutionException`. Quên gọi `get()` là lỗi biến mất hoàn toàn. Đây là một trong những kiểu "tự dưng không chạy" khó tìm nhất.

![submit cất exception vào phong bì Future, chỉ khi gọi get mới thấy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/06-future.png)

`CompletableFuture` và `@Async` của Spring với kiểu trả về `CompletableFuture` cũng cất lỗi tương tự.

### 7.3. InterruptedException: đừng nuốt cái vỗ vai

Muốn dừng một luồng, Java không giết nó mà **vỗ vai**: đặt cờ ngắt. Luồng đang ngủ thì `sleep` ném `InterruptedException`, và **xóa cờ**. Nuốt exception này là coi như không ai vỗ vai:

```java
public class Main {
    static Thread start(String name, boolean restore) {
        Thread t = new Thread(() -> {
            int rounds = 0;
            while (!Thread.currentThread().isInterrupted() && rounds < 5) {
                rounds++;
                try {
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    if (restore) {
                        Thread.currentThread().interrupt();     // dựng lại cờ
                    }
                }
            }
            System.out.println(name + " stopped after " + rounds + " rounds");
        });
        t.start();
        return t;
    }

    public static void main(String[] args) throws InterruptedException {
        Thread good = start("good", true);
        Thread bad = start("bad ", false);
        Thread.sleep(150);
        good.interrupt();
        bad.interrupt();
        good.join();
        bad.join();
    }
}
```

**Kết quả:**

```text
good stopped after 2 rounds
bad  stopped after 5 rounds
```

Luồng `good` dừng ngay. Luồng `bad` nuốt mất tín hiệu, chạy hết cả 5 vòng (ví dụ này có giới hạn, còn trong thực tế là chạy mãi, và máy chủ tắt không nổi).

Với `InterruptedException`, chỉ có hai cách đúng: khai báo `throws` để nó đi tiếp, hoặc gọi `Thread.currentThread().interrupt()` rồi thoát.

---

## 8. Exception có chậm không?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đo trên JDK 21, thời gian trung bình cho một lần gọi. "Độ sâu" là số hàm nằm giữa nơi ném và nơi bắt. Mỗi máy một khác, hãy nhìn **tỉ lệ** chứ đừng nhớ con số:

| Độ sâu | Trả về `-1` | Ném, không có dấu vết | Ném bình thường |
| ---: | ---: | ---: | ---: |
| 5 | khoảng 0,004 µs | khoảng 0,1 µs | khoảng 0,8 µs |
| 50 | khoảng 0,04 µs | khoảng 2 µs | khoảng 4 µs |
| 500 | khoảng 0,6 µs | khoảng 20 µs | khoảng 30 µs |

(1 µs là một phần triệu giây.)

![Biểu đồ so sánh thời gian: trả về giá trị, ném không dấu vết và ném bình thường ở ba độ sâu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/06-speed.png)

Đọc bảng này thế nào?

- **Vào `try` mà không có lỗi: gần như miễn phí.** Đo có `try` và không có `try` không thấy khác biệt.
- **Ném một exception tốn cỡ một tới vài chục phần triệu giây.** Nghe như chậm hơn cả trăm lần, nhưng một câu truy vấn database thường tốn cỡ phần nghìn giây, tức là còn lâu hơn nhiều.
- Phần tốn nhất là **chụp call stack** và **đi ngược lên**, nên càng sâu càng tốn.

**Kết luận:** một yêu cầu ném một hai exception thì đừng bận tâm. Ném hàng trăm nghìn lần trong một vòng lặp thì có chuyện, và đó cũng là dấu hiệu bạn đang dùng exception thay cho `if`.

---

## 9. Kiểm thử đường hỏng

Đa số người chỉ thử trường hợp êm. Lỗi thật lại nằm ở những nhánh `catch` chưa ai chạy bao giờ. Với JUnit:

```java
// minh họa, cần thư viện JUnit 5
@Test
void withdrawTooMuchKeepsBalance() {
    Account account = new Account("An", 100);

    InsufficientBalanceException e = assertThrows(
            InsufficientBalanceException.class,
            () -> account.withdraw(300));

    assertEquals(200, e.getShortage());          // đúng dữ liệu
    assertEquals(100, account.getBalance());     // và không đổi gì
}
```

`assertThrows` thật ra rất đơn giản, tự viết cũng được:

```java
public class Main {
    static <T extends Throwable> T assertThrows(Class<T> expected, Runnable action) {
        try {
            action.run();
        } catch (Throwable t) {
            if (expected.isInstance(t)) {
                return expected.cast(t);
            }
            throw new AssertionError("expected " + expected.getSimpleName() + " but got " + t);
        }
        throw new AssertionError("expected " + expected.getSimpleName() + " but nothing was thrown");
    }

    public static void main(String[] args) {
        var e = assertThrows(NumberFormatException.class, () -> Integer.parseInt("x"));
        System.out.println("1. pass: " + e.getMessage());
        try {
            assertThrows(NumberFormatException.class, () -> Integer.parseInt("5"));
        } catch (AssertionError error) {
            System.out.println("2. fail: " + error.getMessage());
        }
    }
}
```

**Kết quả:**

```text
1. pass: For input string: "x"
2. fail: expected NumberFormatException but nothing was thrown
```

Để ý lời hứa thứ hai: hàm **đáng lẽ phải ném mà không ném** cũng là hỏng. Viết test bằng `try/catch` tay rất hay quên trường hợp này. Chi tiết hơn có ở [bài Kiểm thử](../../spring-boot/basics/19-testing.md) của Spring Boot.

---

## 10. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 10.1. Một phần tử hỏng

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        try {
            List.of("1", "2", "x", "4").forEach(s -> System.out.print(Integer.parseInt(s) * 10 + " "));
        } catch (NumberFormatException e) {
            System.out.print("stop ");
        }
        System.out.println("end");
    }
}
```

**Kết quả:**

```text
10 20 stop end
```

`forEach` không bỏ qua phần tử hỏng, nó dừng cả vòng. Số 4 không bao giờ được xử lý. Muốn bỏ qua thì đặt `try` **bên trong** lambda.

### 10.2. Stream chưa chạy

```java
import java.util.List;
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        Stream<Integer> numbers = null;
        try {
            numbers = List.of("1", "x").stream().map(Integer::parseInt);
            System.out.println("A");
        } catch (NumberFormatException e) {
            System.out.println("B");
        }
        try {
            numbers.toList();
            System.out.println("C");
        } catch (NumberFormatException e) {
            System.out.println("D");
        }
    }
}
```

**Kết quả:**

```text
A
D
```

`map` chỉ **ghi lại** việc cần làm, chưa làm. Tới `toList()` mới chạy thật và mới hỏng. `try` phải bọc quanh nơi **chạy**, không phải nơi khai báo.

### 10.3. Khối static hỏng

```java
class Config {
    static final int PORT = Integer.parseInt("80a");
}

public class Main {
    public static void main(String[] args) {
        for (int i = 1; i <= 2; i++) {
            try {
                System.out.println(Config.PORT);
            } catch (Throwable t) {                      // chỉ để xem mặt
                System.out.println(i + ". " + t.getClass().getSimpleName());
            }
        }
    }
}
```

**Kết quả:**

```text
1. ExceptionInInitializerError
2. NoClassDefFoundError
```

Lần đầu, lớp `Config` nạp hỏng: `ExceptionInInitializerError`. Từ lần hai trở đi, Java coi lớp này là **hỏng vĩnh viễn** và ném `NoClassDefFoundError`, một cái tên rất dễ hiểu nhầm là thiếu thư viện. Gặp nó thì đọc kỹ phần `Caused by`, và tìm ngược lên trong log xem lần **đầu tiên** báo gì.

---

## 11. Ví dụ tổng hợp: nhập kho từ file

Dùng hết kiến thức của sáu bài: exception riêng, nguyên nhân gốc, `try-with-resources`, gom lỗi, tính trước đổi sau, và một nơi bắt cuối cùng.

**Yêu cầu:** nhập hàng từ file CSV. File có dòng sai thì **không nhập dòng nào cả**, và báo hết mọi dòng sai trong một lần.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

class ImportException extends RuntimeException {
    private final List<String> problems;

    ImportException(String message, List<String> problems) {
        super(message);
        this.problems = List.copyOf(problems);
    }

    ImportException(String message, Throwable cause) {
        super(message, cause);
        this.problems = List.of();
    }

    List<String> getProblems() {
        return problems;
    }
}

record Item(String name, int quantity) {
    Item {                                                           // gác cổng ngay khi tạo
        if (name.isBlank()) {
            throw new IllegalArgumentException("name is blank");
        }
        if (quantity <= 0) {
            throw new IllegalArgumentException("quantity must be positive, got " + quantity);
        }
    }

    static Item parse(String line) {
        String[] p = line.split(",", -1);
        if (p.length != 2) {
            throw new IllegalArgumentException("expected 2 columns, got " + p.length);
        }
        try {
            return new Item(p[0].trim(), Integer.parseInt(p[1].trim()));
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException("quantity is not a number: " + p[1].trim(), e);
        }
    }
}

class Warehouse {
    private final Map<String, Integer> stock = new TreeMap<>();

    void importFile(Path file) {
        List<Item> items = readAll(file);                            // có thể hỏng: làm trước
        for (Item i : items) {                                       // chắc chắn rồi mới đổi kho
            stock.merge(i.name(), i.quantity(), Integer::sum);
        }
    }

    private List<Item> readAll(Path file) {
        List<Item> items = new ArrayList<>();
        List<String> problems = new ArrayList<>();
        try (BufferedReader reader = Files.newBufferedReader(file)) {
            String line;
            for (int n = 1; (line = reader.readLine()) != null; n++) {
                try {
                    items.add(Item.parse(line));
                } catch (IllegalArgumentException e) {
                    problems.add("line " + n + ": " + e.getMessage());
                }
            }
        } catch (IOException e) {
            throw new ImportException("cannot read " + file, e);     // dịch, giữ nguyên nhân
        }
        if (!problems.isEmpty()) {
            throw new ImportException(problems.size() + " bad lines in " + file, problems);
        }
        return items;
    }

    @Override
    public String toString() {
        return stock.toString();
    }
}

public class Main {
    public static void main(String[] args) throws IOException {
        Files.writeString(Path.of("monday.csv"), "pen,100\nbook,20\npen,50\n");
        Files.writeString(Path.of("tuesday.csv"), "pen,10\nbook,abc\n,5\nruler,-1\nbag\n");

        Warehouse warehouse = new Warehouse();
        for (String name : List.of("monday.csv", "tuesday.csv", "sunday.csv")) {
            try {                                                    // nơi bắt cuối cùng
                warehouse.importFile(Path.of(name));
                System.out.println(name + ": imported");
            } catch (ImportException e) {
                System.out.println(name + ": FAILED, " + e.getMessage());
                e.getProblems().forEach(p -> System.out.println("    " + p));
                if (e.getCause() != null) {
                    System.out.println("    cause: " + e.getCause());
                }
            }
            System.out.println("  stock " + warehouse);
        }
    }
}
```

**Kết quả:**

```text
monday.csv: imported
  stock {book=20, pen=150}
tuesday.csv: FAILED, 4 bad lines in tuesday.csv
    line 2: quantity is not a number: abc
    line 3: name is blank
    line 4: quantity must be positive, got -1
    line 5: expected 2 columns, got 1
  stock {book=20, pen=150}
sunday.csv: FAILED, cannot read sunday.csv
    cause: java.nio.file.NoSuchFileException: sunday.csv
  stock {book=20, pen=150}
```

Kiểm lại từng quy tắc:

- `tuesday.csv` có dòng đầu `pen,10` **hợp lệ**, nhưng kho không tăng thêm cây bút nào. Hoặc nhập tất cả, hoặc không gì cả.
- Người dùng thấy cả bốn dòng sai trong một lần.
- `Item` không bao giờ tồn tại ở trạng thái vô lý, vì constructor đã gác cổng.
- Chỉ có `main` nói chuyện với người dùng. Các lớp khác chỉ ném.

---

## 12. Lỗi thường gặp

| # | Đoạn code | Vấn đề | Sửa |
| :---: | :--- | :--- | :--- |
| 1 | `catch (Exception e) { }` | Dán băng keo | Xử lý, ném tiếp, hoặc đừng bắt |
| 2 | `catch (Exception e) { return null; }` | Biến lỗi dễ thành lỗi khó | Ném ra, hoặc trả về `Optional` |
| 3 | `catch (Exception e)` ở giữa hàm nghiệp vụ | Hốt luôn cả lỗi code | Bắt loại cụ thể |
| 4 | `log.error(e.getMessage())` | Có thể chỉ ra `null` | `log.error("...", e)` |
| 5 | `log.error("...", e); throw e;` | Một lỗi ghi nhiều lần | Chọn một trong hai |
| 6 | `throw new AppException("failed")` trong `catch` | Mất nguyên nhân | Truyền thêm `e` |
| 7 | `catch (InterruptedException e) { }` | Luồng không dừng được | Gọi lại `interrupt()` rồi thoát |
| 8 | `pool.submit(...)` mà không gọi `get()` | Lỗi biến mất | Gọi `get()`, hoặc bắt bên trong việc đó |
| 9 | `return "Error: " + e` cho khách | Lộ chi tiết bên trong | Lời chung chung, chi tiết vào log |
| 10 | Đổi dữ liệu rồi mới kiểm tra | Trạng thái dở dang | Tính trước, đổi sau |
| 11 | Dùng `catch` để kết thúc vòng lặp | Khó đọc, chậm | Dùng điều kiện |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - **Đừng giấu lỗi**: không `catch` trống, không đổi lỗi thành `null`.
> - Bắt loại **cụ thể**. `catch (Exception e)` chỉ dành cho tầng biên.
> - Chuyện bình thường dùng `if`, chuyện bất thường dùng exception.
> - **Ghi log hoặc ném tiếp**, không làm cả hai. Khi ghi thì đưa cả `e`.
> - Đa số hàm không cần `try/catch`. Gom về **một nơi bắt cuối cùng**.
> - Lời nhắn: việc gì, quy định gì, giá trị nào. Không lộ bí mật.
> - **Tính trước, đổi sau**, để hỏng giữa chừng không để lại rác.
> - Exception không nhảy sang luồng khác. `Future` giữ lỗi tới khi gọi `get()`. `InterruptedException` thì dựng lại cờ.
> - Vào `try` gần như miễn phí, tạo exception mới tốn, nhưng chỉ đáng lo khi ném hàng trăm nghìn lần.

---

## 14. Nhìn lại cả 6 bài

### 14.1. Sơ đồ quyết định

Khi gặp một chỗ có thể hỏng:

```mermaid
flowchart TD
    A["Có thể hỏng ở đây"] --> B{"Kiểm tra trước<br/>bằng if được không?"}
    B -- "Được, và là chuyện thường ngày" --> C["Dùng if"]
    B -- Không --> D{"Lỗi do người gọi<br/>đưa dữ liệu vô lý?"}
    D -- Có --> E["Ném IllegalArgumentException<br/>ngay đầu hàm"]
    D -- Không --> F{"Mình biết cách<br/>xử lý không?"}
    F -- Có --> G["Bắt loại cụ thể<br/>và xử lý thật"]
    F -- Không --> H{"Đổi tên có nói thêm<br/>được điều gì không?"}
    H -- Có --> I["Bọc thành exception riêng<br/>kèm nguyên nhân"]
    H -- Không --> J["Để nó đi lên"]
```

### 14.2. Mỗi bài một câu

| Bài | Một câu để nhớ |
| :--- | :--- |
| [1. Làm quen](./01-overview.md) | Exception đi ngược lên tới khi có người bắt |
| [2. try, catch, finally](./02-try-catch-finally.md) | `finally` luôn chạy, và đừng `return` trong đó |
| [3. Checked và unchecked](./03-checked-and-unchecked.md) | Bão thì phải ký, quên giấy tờ thì tự sửa |
| [4. Tự tạo exception](./04-custom-exceptions.md) | Tên, số liệu, và tờ xét nghiệm gốc |
| [5. try-with-resources](./05-try-with-resources.md) | Mượn thì trả, mở sau đóng trước |
| [6. Quy tắc thực tế](./06-best-practices.md) | Đèn đỏ thì xem dầu, đừng dán băng keo |

### 14.3. Mười câu phỏng vấn nên trả lời được

| # | Câu hỏi | Xem lại |
| :---: | :--- | :--- |
| 1 | Checked và unchecked khác nhau thế nào? Vì sao chia hai? | [Bài 3, mục 2 và 3](./03-checked-and-unchecked.md#2-checked-và-unchecked) |
| 2 | `Error` và `Exception` khác nhau thế nào? | [Bài 1, mục 4](./01-overview.md#4-cây-gia-đình-của-exception) |
| 3 | `finally` có luôn chạy không? | [Bài 2, mục 3](./02-try-catch-finally.md#3-finally-luôn-chạy) |
| 4 | `return` trong `try` và `finally` thì sao? | [Bài 2, mục 4](./02-try-catch-finally.md#4-ba-cái-bẫy-của-finally) |
| 5 | `throw` và `throws`? | [Bài 3, mục 1](./03-checked-and-unchecked.md#1-throw-và-throws) |
| 6 | Vì sao và khi nào tự tạo exception? | [Bài 4, mục 1 và 5](./04-custom-exceptions.md#1-vì-sao-cần-tên-riêng) |
| 7 | Exception chaining là gì? | [Bài 4, mục 3](./04-custom-exceptions.md#3-nối-nguyên-nhân-gốc) |
| 8 | `try-with-resources` hơn `finally` ở đâu? | [Bài 5, mục 2 và 3](./05-try-with-resources.md#2-try-with-resources) |
| 9 | Phương thức ghi đè được `throws` những gì? | [Bài 3, mục 6](./03-checked-and-unchecked.md#6-throws-và-kế-thừa) |
| 10 | Vì sao không nên `catch (Exception e)`? | [Mục 2 của bài này](#2-bắt-đúng-thứ-cần-bắt) |

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 15.1. Dễ: Chấm điểm bốn khối catch

Mỗi khối dưới đây tệ ở đâu? Viết lại từng khối.

```java
// A
try { saveInvoice(); } catch (Exception e) { }

// B
try { saveInvoice(); } catch (IOException e) { throw new RuntimeException("save failed"); }

// C
try { saveInvoice(); } catch (IOException e) { log.error("save failed", e); throw e; }

// D
try { Thread.sleep(1000); } catch (InterruptedException e) { e.printStackTrace(); }
```

<details>
<summary><b>Gợi ý</b></summary>

Hỏi bốn câu: lỗi có bị giấu không? có mất nguyên nhân không? có ghi trùng không? có nuốt tín hiệu dừng không?

</details>

<details>
<summary><b>Lời giải</b></summary>

- **A** giấu lỗi và bắt quá rộng. Không biết xử lý thì bỏ hẳn `try/catch`.
- **B** mất nguyên nhân gốc. Sửa: `throw new RuntimeException("save failed", e);`, tốt hơn nữa là `UncheckedIOException` hoặc một exception riêng.
- **C** vừa ghi log vừa ném, tầng trên sẽ ghi lần nữa. Chọn một.
- **D** nuốt cờ ngắt. Sửa: `Thread.currentThread().interrupt(); return;`.

</details>

### 15.2. Vừa: Gửi thông báo cho cả lớp

Viết `sendAll(List<String> emails)`: gửi cho từng người, một địa chỉ hỏng **không** làm dừng những người khác. Xong hết mà có lỗi thì ném **một** `BulkSendException` cho biết gửi được mấy, hỏng mấy, và đính kèm mọi lỗi gốc.

**Kết quả cần in ra:**

```text
-> an@mail.vn
-> chi@mail.vn
sent 2, failed 2
first : bad address: binh
others: bad address: dung
```

<details>
<summary><b>Gợi ý</b></summary>

Đặt `try` trong vòng lặp, gom exception vào danh sách, cuối cùng dùng `addSuppressed` như bài tập 11.3 của [bài 4](./04-custom-exceptions.md).

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;

class BulkSendException extends RuntimeException {
    private final int sent;

    BulkSendException(int sent, List<RuntimeException> failures) {
        super("sent " + sent + ", failed " + failures.size(), failures.get(0));
        this.sent = sent;
        failures.stream().skip(1).forEach(this::addSuppressed);
    }

    int getSent() {
        return sent;
    }
}

public class Main {
    static void send(String email) {
        if (!email.contains("@")) {
            throw new IllegalArgumentException("bad address: " + email);
        }
        System.out.println("-> " + email);
    }

    static void sendAll(List<String> emails) {
        int sent = 0;
        List<RuntimeException> failures = new ArrayList<>();
        for (String email : emails) {
            try {
                send(email);
                sent++;
            } catch (IllegalArgumentException e) {
                failures.add(e);
            }
        }
        if (!failures.isEmpty()) {
            throw new BulkSendException(sent, failures);
        }
    }

    public static void main(String[] args) {
        try {
            sendAll(List.of("an@mail.vn", "binh", "chi@mail.vn", "dung"));
        } catch (BulkSendException e) {
            System.out.println(e.getMessage());
            System.out.println("first : " + e.getCause().getMessage());
            System.out.println("others: " + e.getSuppressed()[0].getMessage());
        }
    }
}
```

Lỗi đầu tiên làm nguyên nhân, những lỗi còn lại đính kèm. Nhờ vậy `printStackTrace` in đủ tất cả mà không cần thêm code nào.

</details>

### 15.3. Khó: Nơi bắt toàn cục thu nhỏ

Viết lại `@RestControllerAdvice` của Spring trong vài chục dòng: lớp `ErrorHandlers` cho phép đăng ký `on(Class<T> type, Function<T, String> handler)`, và `handle(Throwable t)` chọn cách xử lý theo loại **gần nhất** với exception (tìm chính lớp đó, không có thì tìm lớp cha, rồi ông). Loại lạ thì trả về câu chung chung.

**Kết quả cần in ra:**

```text
409 matcha is sold out
422 coupon expired
400 35k is not a number
500 something went wrong
```

<details>
<summary><b>Gợi ý</b></summary>

Cất vào `Map<Class<?>, Function<...>>`. Khi xử lý, bắt đầu từ `t.getClass()`, mỗi bước đi lên bằng `getSuperclass()`, tới khi tìm thấy hoặc hết cha.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;

class ErrorHandlers {
    private final Map<Class<?>, Function<Throwable, String>> handlers = new HashMap<>();

    <T extends Throwable> ErrorHandlers on(Class<T> type, Function<T, String> handler) {
        handlers.put(type, t -> handler.apply(type.cast(t)));
        return this;
    }

    String handle(Throwable t) {
        for (Class<?> c = t.getClass(); c != null; c = c.getSuperclass()) {
            Function<Throwable, String> h = handlers.get(c);
            if (h != null) {
                return h.apply(t);
            }
        }
        return "500 something went wrong";
    }
}

class ShopException extends RuntimeException {
    ShopException(String message) {
        super(message);
    }
}

class SoldOutException extends ShopException {
    SoldOutException(String item) {
        super(item + " is sold out");
    }
}

public class Main {
    public static void main(String[] args) {
        ErrorHandlers errors = new ErrorHandlers()
                .on(ShopException.class, e -> "422 " + e.getMessage())
                .on(SoldOutException.class, e -> "409 " + e.getMessage())
                .on(IllegalArgumentException.class, e -> "400 " + e.getMessage());

        System.out.println(errors.handle(new SoldOutException("matcha")));
        System.out.println(errors.handle(new ShopException("coupon expired")));
        System.out.println(errors.handle(new NumberFormatException("35k is not a number")));
        System.out.println(errors.handle(new NullPointerException("secret table name")));
    }
}
```

`SoldOutException` dùng cách xử lý của chính nó, `NumberFormatException` mượn của cha. Dòng cuối không để lộ `secret table name`. Khi học tới [Spring Boot bài 12](../../spring-boot/basics/12-validation-and-error-handling.md), bạn sẽ thấy `@ExceptionHandler` chọn theo đúng luật "gần nhất" này.

</details>

---

## 16. Câu hỏi ôn tập

### Đừng giấu lỗi

<details>
<summary><b>Câu 1:</b> Vì sao <code>catch</code> trống nguy hiểm?</summary>

Lỗi biến mất hoàn toàn. Chương trình chạy tiếp với dữ liệu sai và không ai biết.

</details>

<details>
<summary><b>Câu 2:</b> Khi viết <code>catch</code>, có những lựa chọn tử tế nào?</summary>

Xử lý thật, dịch rồi ném tiếp kèm nguyên nhân, ghi log rồi trả lời nếu là tầng cuối. Không làm được thì đừng bắt.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao bắt lỗi rồi trả về <code>null</code> là không tốt?</summary>

Lỗi thật bị thay bằng `NullPointerException` ở một nơi khác, khó tìm hơn nhiều.

</details>

<details>
<summary><b>Câu 4:</b> Muốn nói "có thể không có kết quả" thì trả về gì?</summary>

Trả về `Optional`, để người gọi nhìn kiểu là biết phải kiểm tra.

</details>

<details>
<summary><b>Câu 5:</b> Bỏ qua một exception có bao giờ đúng không?</summary>

Có nhưng hiếm. Khi đó phải viết chú thích vì sao, và đặt tên biến là `ignored`.

</details>

### Bắt đúng

<details>
<summary><b>Câu 6:</b> Vì sao không nên <code>catch (Exception e)</code> giữa hàm nghiệp vụ?</summary>

Vì nó bắt luôn cả lỗi lập trình như `NullPointerException` và xử lý nhầm như lỗi dự kiến.

</details>

<details>
<summary><b>Câu 7:</b> Khi nào được dùng <code>catch (Exception e)</code>?</summary>

Ở tầng biên, nơi cuối cùng trước khi trả lời ra bên ngoài. Ví dụ trong `@RestControllerAdvice`, trong vòng lặp của một luồng nền, hay ở `main`. Ở đó phải ghi log đầy đủ rồi mới trả lời.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao không nên <code>catch (Throwable t)</code>?</summary>

Vì nó bắt cả `Error` như hết bộ nhớ, những thứ không nên chạy tiếp.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không dùng exception để điều khiển luồng chạy thông thường?</summary>

Khó đọc, chậm hơn, và che mất lỗi thật cùng loại. Dùng `if` để hỏi trước, ví dụ `map.containsKey(key)` thay vì cứ gọi rồi bắt `NullPointerException`.

</details>

<details>
<summary><b>Câu 10:</b> Kể một trường hợp bắt exception thay cho <code>if</code> là chấp nhận được.</summary>

`Integer.parseInt`, vì Java không có hàm kiểm tra trước chuỗi có phải số không.

</details>

### Ghi log và lời nhắn

<details>
<summary><b>Câu 11:</b> "Ghi log hoặc ném tiếp, không làm cả hai" nghĩa là gì?</summary>

Ghi ở mỗi tầng rồi ném tiếp sẽ tạo nhiều bản ghi cho một sự cố. Chỉ tầng cuối cùng ghi.

</details>

<details>
<summary><b>Câu 12:</b> <code>log.error(e.getMessage())</code> có gì không ổn?</summary>

Mất loại lỗi, mất dấu vết, và lời nhắn có thể là `null`. Viết `log.error("cannot load order {}", id, e)` thì có đủ cả ba.

</details>

<details>
<summary><b>Câu 13:</b> Ghi exception bằng SLF4J thế nào cho đúng?</summary>

Đưa exception làm tham số cuối: `log.error("payment failed for order {}", id, e)`.

</details>

<details>
<summary><b>Câu 14:</b> Lời nhắn tốt gồm những gì?</summary>

Đang làm việc gì, quy định là gì, và giá trị đã nhận được. Ví dụ `"withdraw: amount must be positive, got -5"` tốt hơn hẳn `"invalid input"`.

</details>

<details>
<summary><b>Câu 15:</b> Nên cho khách hàng thấy những gì khi có lỗi lạ?</summary>

Một câu chung và việc nên làm tiếp. Không cho thấy tên lớp, câu SQL hay đường dẫn.

</details>

### Kiến trúc

<details>
<summary><b>Câu 16:</b> Trong ứng dụng ba lớp, tầng nào thường bắt exception?</summary>

Nơi bắt toàn cục, như `@RestControllerAdvice`. Các tầng khác chủ yếu ném hoặc để nó đi qua.

</details>

<details>
<summary><b>Câu 17:</b> <code>Thread.setDefaultUncaughtExceptionHandler</code> làm gì?</summary>

Đặt một hàm được gọi khi có exception mà không luồng nào bắt.

</details>

<details>
<summary><b>Câu 18:</b> "Tính trước, đổi sau" giải quyết vấn đề gì?</summary>

Khi hỏng giữa chừng, đối tượng vẫn giữ nguyên trạng thái cũ, không bị dở dang.

</details>

<details>
<summary><b>Câu 19:</b> Kể ba cách giữ dữ liệu nguyên vẹn khi có lỗi.</summary>

Tính trước rồi mới đổi, làm trên bản sao rồi thay, hoặc dùng transaction của database.

</details>

<details>
<summary><b>Câu 20:</b> Xử lý một danh sách, khi nào nên gom lỗi thay vì dừng ngay?</summary>

Khi các phần tử độc lập với nhau, hoặc khi người dùng cần thấy mọi lỗi trong một lần.

</details>

### Nhiều luồng

<details>
<summary><b>Câu 21:</b> <code>try/catch</code> trong <code>main</code> có bắt được exception của luồng khác không?</summary>

Không. Mỗi luồng có call stack riêng. Lỗi ở luồng kia chỉ làm luồng đó chết, còn `main` vẫn chạy tiếp như không có gì.

</details>

<details>
<summary><b>Câu 22:</b> Exception trong việc gửi bằng <code>pool.submit</code> đi đâu?</summary>

Được cất trong `Future`. Gọi `get()` thì nó hiện ra, bọc trong `ExecutionException`.

</details>

<details>
<summary><b>Câu 23:</b> Lấy lỗi thật từ <code>ExecutionException</code> thế nào?</summary>

Gọi `getCause()`. Nó có thể là checked, nên thường phải kiểm tra kiểu bằng `instanceof` rồi mới ném tiếp.

</details>

<details>
<summary><b>Câu 24:</b> Xử lý <code>InterruptedException</code> thế nào cho đúng?</summary>

Khai báo `throws` để nó đi tiếp, hoặc gọi `Thread.currentThread().interrupt()` rồi thoát.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao phải dựng lại cờ ngắt?</summary>

Vì `sleep` đã xóa cờ khi ném exception. Không dựng lại thì code phía sau không biết có người yêu cầu dừng.

</details>

### Tốc độ và kiểm thử

<details>
<summary><b>Câu 26:</b> Khối <code>try</code> không có lỗi có làm chậm chương trình không?</summary>

Gần như không. Vì vậy đừng bỏ `try` đi chỉ để cho nhanh. Tốn kém nằm ở lúc **tạo** exception, không phải ở lúc canh.

</details>

<details>
<summary><b>Câu 27:</b> Phần nào của exception tốn thời gian nhất?</summary>

Chụp lại call stack lúc tạo, và đi ngược lên lúc ném. Chồng càng sâu càng tốn.

</details>

<details>
<summary><b>Câu 28:</b> Có cần tránh exception vì sợ chậm không?</summary>

Thường là không, vì mỗi lần chỉ tốn cỡ phần triệu giây. Chỉ đáng lo khi ném hàng trăm nghìn lần trong vòng lặp.

</details>

<details>
<summary><b>Câu 29:</b> <code>assertThrows</code> kiểm tra điều gì?</summary>

Đoạn code phải ném đúng loại đã nêu. Không ném hoặc ném loại khác đều là hỏng.

</details>

<details>
<summary><b>Câu 30:</b> <code>NoClassDefFoundError</code> xuất hiện dù lớp có đủ thì nên nghi ngờ gì?</summary>

Khối `static` của lớp đó đã hỏng ở lần nạp đầu. Tìm `ExceptionInInitializerError` trước đó trong log.

</details>

---

| [« Bài 5: try-with-resources](./05-try-with-resources.md) | [Về đầu trang](#bài-6-quy-tắc-thực-tế-best-practices) | [Phần Lambda và Stream: Hàm không tên »](../lambda-and-streams/01-lambda-expressions.md) |
| :--- | :---: | ---: |
