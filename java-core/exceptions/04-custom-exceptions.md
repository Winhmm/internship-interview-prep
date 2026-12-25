# Bài 4: Tự tạo ngoại lệ (Custom Exception)

> **Java Core · Exceptions · Bài 4/6**
>
> `RuntimeException: error`. Nhìn dòng này trong log lúc 2 giờ sáng, bạn biết phải làm gì không? Java có sẵn hàng trăm loại exception, nhưng không loại nào tên là "không đủ tiền" hay "sách đã hết". Bài này dạy bạn đặt tên riêng cho lỗi của mình, cho nó mang theo dữ liệu, nối nó với nguyên nhân gốc, và sắp thành một cây gọn gàng như trong dự án thật.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết một exception riêng trong 5 dòng, đặt tên đúng kiểu
- [x] Cho exception mang theo dữ liệu, để nơi bắt dùng được ngay
- [x] Nối nguyên nhân gốc, không bao giờ làm mất `Caused by`
- [x] Dịch lỗi kỹ thuật thành lỗi nghiệp vụ giữa các tầng
- [x] Thiết kế cây exception cho một ứng dụng, có mã lỗi
- [x] Biết khi nào **không** nên tạo mới

**Bản đồ bài học:**

```mermaid
mindmap
  root((Tự tạo exception))
    Vì sao
      Tên nói lên chuyện gì
      Bắt đúng loại
    Cách viết
      extends RuntimeException
      Tên kết thúc bằng Exception
      Mang theo dữ liệu
    Nguyên nhân gốc
      Truyền cause
      Dịch qua từng tầng
    Cây của ứng dụng
      Một lớp cha chung
      Mã lỗi
    Đừng lạm dụng
      Có sẵn thì dùng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **phòng khám**: "tôi thấy mệt" thì bác sĩ chịu. "Sốt xuất huyết, ngày thứ 3, tiểu cầu 90" thì ai cũng biết phải làm gì.
> 2. Khi dạy, đưa cả lớp một chức năng quen thuộc, ví dụ đặt vé xem phim, và cho các em **đặt tên** mọi chuyện có thể hỏng. Danh sách tên đó chính là danh sách exception.
> 3. Luôn tự hỏi: *"Người bắt được cái này sẽ cần biết gì?"* Câu trả lời là các thuộc tính của nó.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 3: Checked và unchecked](./03-checked-and-unchecked.md) và [Kế thừa](../oop/03-inheritance.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao cần tên riêng?](#1-vì-sao-cần-tên-riêng)
2. [Mang theo dữ liệu](#2-mang-theo-dữ-liệu)
3. [Nối nguyên nhân gốc](#3-nối-nguyên-nhân-gốc)
4. [Cây exception của một ứng dụng](#4-cây-exception-của-một-ứng-dụng)
5. [Khi nào không nên tự tạo?](#5-khi-nào-không-nên-tự-tạo)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: đặt vé xem phim](#8-ví-dụ-tổng-hợp-đặt-vé-xem-phim)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Hai bệnh nhân được chuyển từ trạm xá xã lên bệnh viện tỉnh.

**Người thứ nhất** cầm tờ giấy ghi: *"Bệnh nhân bị bệnh."* Bác sĩ tuyến trên phải hỏi lại từ đầu, xét nghiệm lại từ đầu.

**Người thứ hai** cầm tờ giấy ghi:

> **Chẩn đoán:** sốt xuất huyết.
> **Số liệu:** sốt ngày thứ 3, tiểu cầu 90.
> **Đính kèm:** kết quả xét nghiệm gốc của trạm xá.

Vừa đọc tên bệnh, bác sĩ biết ngay phải chuyển khoa nào. Nhìn số liệu, biết nặng nhẹ. Nghi ngờ thì mở tờ xét nghiệm gốc.

Một exception tốt có đủ ba phần đó:

- **Tên lớp** là chẩn đoán: `InsufficientBalanceException`.
- **Thuộc tính** là số liệu: số dư bao nhiêu, cần bao nhiêu.
- **Nguyên nhân** (cause) là tờ xét nghiệm gốc đính kèm.

Còn `throw new RuntimeException("error")` chính là tờ giấy "bệnh nhân bị bệnh".

![Hai tờ giấy chuyển viện: một tờ ghi chung chung, một tờ có tên bệnh, số liệu và kết quả gốc đính kèm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/04-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Custom exception** | Lớp exception do bạn viết | Tên bệnh cụ thể |
| **Cause (nguyên nhân)** | Exception gốc được gắn bên trong | Kết quả xét nghiệm đính kèm |
| **Exception chaining** | Nối các exception thành chuỗi nguyên nhân | Hồ sơ chuyển viện qua nhiều tuyến |
| **Dịch exception (translation)** | Đổi lỗi kỹ thuật thành lỗi mà tầng trên hiểu | Dịch thuật ngữ y khoa cho người nhà |
| **Lỗi nghiệp vụ** | Chuyện bình thường của việc kinh doanh, không phải code hỏng | Hết hàng, hết tiền |
| **Mã lỗi (error code)** | Chuỗi ngắn, cố định, để máy đọc | Mã bệnh |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 5 | Tự viết được exception mang theo dữ liệu |
| **Lần hai** | 3.2, 4, 8 | Thiết kế exception cho cả một ứng dụng |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao cần tên riêng?

### 1.1. Khi mọi lỗi đều cùng một tên

```java
public class Main {
    static void buy(int balance, int stock, int price) {
        if (stock == 0) {
            throw new RuntimeException("Out of stock");
        }
        if (balance < price) {
            throw new RuntimeException("Not enough money");
        }
        System.out.println("bought");
    }

    static void screen(int balance, int stock) {
        try {
            buy(balance, stock, 50);
        } catch (RuntimeException e) {
            if (e.getMessage().equals("Not enough money")) {      // phân biệt bằng chữ
                System.out.println("[Top up now]");
            } else {
                System.out.println("[See similar items]");
            }
        }
    }

    public static void main(String[] args) {
        screen(10, 3);
        screen(100, 0);
        String name = null;
        try {
            buy(100, 3, Integer.parseInt(name));
        } catch (RuntimeException e) {
            System.out.println("[See similar items]   <- really? " + e.getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
[Top up now]
[See similar items]
[See similar items]   <- really? NumberFormatException
```

Cách này có hai chỗ hỏng:

1. **Phân biệt bằng lời nhắn.** Ngày mai có người sửa thành `"Insufficient money"` cho hay hơn, nút nạp tiền biến mất. Trình biên dịch không hề báo.
2. **Bắt lẫn cả lỗi code.** `catch (RuntimeException e)` ôm luôn `NumberFormatException`, vốn là lỗi của lập trình viên, và mời khách xem hàng tương tự.

### 1.2. Exception đầu tiên của bạn

```java
class OutOfStockException extends RuntimeException {
    OutOfStockException(String message) {
        super(message);                         // cha lo việc giữ lời nhắn
    }
}

class InsufficientBalanceException extends RuntimeException {
    InsufficientBalanceException(String message) {
        super(message);
    }
}

public class Main {
    static void buy(int balance, int stock, int price) {
        if (stock == 0) {
            throw new OutOfStockException("this item is sold out");
        }
        if (balance < price) {
            throw new InsufficientBalanceException("you need " + (price - balance) + " more");
        }
        System.out.println("bought");
    }

    static void screen(int balance, int stock) {
        try {
            buy(balance, stock, 50);
        } catch (InsufficientBalanceException e) {
            System.out.println(e.getMessage() + " [Top up now]");
        } catch (OutOfStockException e) {
            System.out.println(e.getMessage() + " [See similar items]");
        }
    }

    public static void main(String[] args) {
        screen(10, 3);
        screen(100, 0);
        screen(100, 3);
    }
}
```

**Kết quả:**

```text
you need 40 more [Top up now]
this item is sold out [See similar items]
bought
```

Chỉ là một lớp kế thừa `RuntimeException`, không có gì bí ẩn. Bây giờ:

- Đổi lời nhắn thoải mái, `catch` vẫn đúng, vì nó nhìn vào **loại**.
- Gõ nhầm tên lớp thì trình biên dịch báo ngay.
- Lỗi code như `NullPointerException` không còn bị bắt nhầm.

> [!TIP]
> **Đặt tên:** nói **chuyện gì đã xảy ra** và kết thúc bằng `Exception`. Ví dụ `BookNotFoundException`, `EmailAlreadyUsedException`. Tránh `BookException` (chuyện gì của sách?) và `MyException`.

### 1.3. Kế thừa lớp nào?

| Kế thừa | Kết quả | Chọn khi |
| :--- | :--- | :--- |
| `RuntimeException` | Unchecked | **Mặc định**, nhất là trong ứng dụng Spring |
| `Exception` | Checked | Muốn **ép** người gọi phải xử lý, và họ làm được gì đó có ích |
| `IllegalArgumentException`, `IOException`... | Theo lớp cha | Lỗi của bạn **là một trường hợp riêng** của loại đó |
| `Error`, `Throwable` | | **Không bao giờ** |

---

## 2. Mang theo dữ liệu

Màn hình muốn hiện nút "Nạp thêm 40.000đ". Con số 40.000 nằm trong lời nhắn, chẳng lẽ cắt chuỗi ra? Hãy cho exception **thuộc tính**:

```java
class InsufficientBalanceException extends RuntimeException {
    private final int balance;
    private final int required;

    InsufficientBalanceException(int balance, int required) {
        super("Balance is " + balance + " but " + required + " is required");   // tự dựng lời nhắn
        this.balance = balance;
        this.required = required;
    }

    int getShortage() {
        return required - balance;
    }
}

public class Main {
    static void pay(int balance, int amount) {
        if (balance < amount) {
            throw new InsufficientBalanceException(balance, amount);
        }
        System.out.println("paid");
    }

    public static void main(String[] args) {
        try {
            pay(10_000, 50_000);
        } catch (InsufficientBalanceException e) {
            System.out.println("log   : " + e.getMessage());
            System.out.println("button: Top up " + e.getShortage());
        }
    }
}
```

**Kết quả:**

```text
log   : Balance is 10000 but 50000 is required
button: Top up 40000
```

Ba cái lợi:

- **Nơi ném gọn hơn.** Chỉ đưa số, không phải tự ghép câu. Mọi nơi ném đều có lời nhắn giống nhau.
- **Nơi bắt có số để dùng**, không phải mổ chuỗi.
- **Thuộc tính là `final`**: exception là một biên bản, đã lập thì không sửa.

![Exception mang theo số dư và số cần trả, nơi bắt tính ra số tiền còn thiếu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/04-data.png)

> [!WARNING]
> Exception thường được ghi vào log. Đừng bỏ mật khẩu, số thẻ, mã OTP vào lời nhắn hay thuộc tính.

---

## 3. Nối nguyên nhân gốc

### 3.1. Mất nguyên nhân là mất tất cả

Hai phiên bản, chỉ khác nhau đúng một tham số:

```java
public class Main {
    static int parsePort(String text) {
        return Integer.parseInt(text);
    }

    static void startBad() {
        try {
            parsePort("80a");
        } catch (NumberFormatException e) {
            throw new IllegalStateException("cannot start the server");         // quên e
        }
    }

    static void startGood() {
        try {
            parsePort("80a");
        } catch (NumberFormatException e) {
            throw new IllegalStateException("cannot start the server", e);      // truyền e
        }
    }

    public static void main(String[] args) {
        try {
            startBad();
        } catch (IllegalStateException e) {
            e.printStackTrace();
        }
        System.err.println("==========");
        try {
            startGood();
        } catch (IllegalStateException e) {
            e.printStackTrace();
        }
    }
}
```

**Kết quả:**

```text
java.lang.IllegalStateException: cannot start the server
	at Main.startBad(Main.java:10)
	at Main.main(Main.java:24)
==========
java.lang.IllegalStateException: cannot start the server
	at Main.startGood(Main.java:18)
	at Main.main(Main.java:30)
Caused by: java.lang.NumberFormatException: For input string: "80a"
	at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
	at java.base/java.lang.Integer.parseInt(Integer.java:662)
	at java.base/java.lang.Integer.parseInt(Integer.java:778)
	at Main.parsePort(Main.java:3)
	at Main.startGood(Main.java:16)
	... 1 more
```

Bản trên: "không khởi động được". Vì sao? Không ai biết, và **không có cách nào biết** ngoài việc chạy lại. Bản dưới chỉ thẳng: ai đó ghi cổng là `80a`, hàm `parsePort`, dòng 3.

Vì vậy exception của bạn nên có constructor nhận thêm nguyên nhân:

```java
class ReportException extends RuntimeException {
    ReportException(String message) {
        super(message);
    }

    ReportException(String message, Throwable cause) {
        super(message, cause);
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            try {
                Object o = null;
                o.hashCode();
            } catch (NullPointerException e) {
                throw new ReportException("cannot build the report", e);
            }
        } catch (ReportException e) {
            System.out.println(e.getMessage());
            System.out.println("cause: " + e.getCause().getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
cannot build the report
cause: NullPointerException
```

> [!IMPORTANT]
> Quy tắc vàng: **trong `catch (X e)` mà ném một exception mới, thì `e` phải có mặt trong đó.** Không có `e` là làm mất dấu vết.

### 3.2. Dịch lỗi qua từng tầng

Ứng dụng [chia ba lớp](../../spring-boot/basics/05-layered-architecture.md) thì mỗi lớp nói một "ngôn ngữ". Lớp dưới nói chuyện SQL, lớp giữa nói chuyện đặt hàng, lớp trên nói chuyện với khách. Để `SQLException` bay thẳng tới khách thì vừa khó hiểu, vừa lộ bí mật bên trong.

```java
import java.sql.SQLException;

class DataAccessException extends RuntimeException {
    DataAccessException(String message, Throwable cause) {
        super(message, cause);
    }
}

class OrderFailedException extends RuntimeException {
    OrderFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}

class OrderRepository {
    void save(String book) {
        try {
            throw new SQLException("Connection refused: 10.0.0.5:3306");      // giả lập database chết
        } catch (SQLException e) {
            throw new DataAccessException("insert into orders failed", e);     // dịch lần 1
        }
    }
}

class OrderService {
    private final OrderRepository repository = new OrderRepository();

    void order(String book) {
        try {
            repository.save(book);
        } catch (DataAccessException e) {
            throw new OrderFailedException("Cannot place the order for " + book, e);   // dịch lần 2
        }
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            new OrderService().order("Java Core");
        } catch (OrderFailedException e) {
            System.out.println("customer sees: Sorry, please try again in a few minutes");
            System.out.println("log has:");
            for (Throwable t = e; t != null; t = t.getCause()) {
                System.out.println("  " + t);
            }
        }
    }
}
```

**Kết quả:**

```text
customer sees: Sorry, please try again in a few minutes
log has:
  OrderFailedException: Cannot place the order for Java Core
  DataAccessException: insert into orders failed
  java.sql.SQLException: Connection refused: 10.0.0.5:3306
```

![SQLException được dịch thành DataAccessException rồi OrderFailedException, mỗi tầng giữ nguyên nhân của tầng dưới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/04-translate.png)

Khách không thấy địa chỉ máy chủ. Kỹ thuật viên thì thấy đủ: mất kết nối tới `10.0.0.5:3306`.

**Có phải tầng nào cũng dịch không?** Không. Chỉ dịch khi tên mới **nói thêm được điều gì** hoặc **che được chi tiết không nên lộ**. Dịch cho có thì stack trace dài gấp ba mà không thêm thông tin. Trong Spring, việc dịch lần 1 đã có Spring Data lo sẵn.

---

## 4. Cây exception của một ứng dụng

### 4.1. Một lớp cha chung

Ứng dụng lớn có vài chục loại lỗi. Nơi bắt cuối cùng không thể viết vài chục `catch`. Hãy cho chúng chung một người cha:

```java
abstract class ShopException extends RuntimeException {
    private final String code;
    private final int status;

    protected ShopException(String code, int status, String message) {
        super(message);
        this.code = code;
        this.status = status;
    }

    String getCode() {
        return code;
    }

    int getStatus() {
        return status;
    }
}

class BookNotFoundException extends ShopException {
    BookNotFoundException(long id) {
        super("BOOK_NOT_FOUND", 404, "No book with id " + id);
    }
}

class OutOfStockException extends ShopException {
    OutOfStockException(String title, int left, int wanted) {
        super("OUT_OF_STOCK", 409, title + " has " + left + " left, you asked for " + wanted);
    }
}

public class Main {
    static void order(long bookId, int quantity) {
        if (bookId != 1) {
            throw new BookNotFoundException(bookId);
        }
        if (quantity > 3) {
            throw new OutOfStockException("Java Core", 3, quantity);
        }
        if (quantity == 0) {
            throw new IllegalArgumentException("quantity is 0");      // lỗi của lập trình viên
        }
        System.out.println("201 created");
    }

    static void handle(long bookId, int quantity) {                    // nơi bắt duy nhất
        try {
            order(bookId, quantity);
        } catch (ShopException e) {
            System.out.println(e.getStatus() + " " + e.getCode() + ": " + e.getMessage());
        } catch (RuntimeException e) {
            System.out.println("500 INTERNAL_ERROR: Something went wrong");
        }
    }

    public static void main(String[] args) {
        handle(1, 2);
        handle(9, 1);
        handle(1, 5);
        handle(1, 0);
    }
}
```

**Kết quả:**

```text
201 created
404 BOOK_NOT_FOUND: No book with id 9
409 OUT_OF_STOCK: Java Core has 3 left, you asked for 5
500 INTERNAL_ERROR: Something went wrong
```

![Cây: ShopException là cha của BookNotFoundException, OutOfStockException, nơi bắt chỉ cần nhìn cha](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/04-tree.png)

Một `catch` lo mọi lỗi nghiệp vụ, hiện tại lẫn **tương lai**. Thêm `CouponExpiredException` chỉ là thêm một lớp, `handle` không phải sửa dòng nào. Còn mọi thứ ngoài cây là lỗi code: trả lời chung chung cho khách, chi tiết thì ghi log.

Đây chính là khung của `@RestControllerAdvice` trong [bài Kiểm tra dữ liệu và xử lý lỗi](../../spring-boot/basics/07-validation-and-error-handling.md#5-lỗi-nghiệp-vụ-cũng-về-một-chỗ) của Spring Boot.

### 4.2. Lời nhắn cho người, mã lỗi cho máy

| | Lời nhắn | Mã lỗi |
| :--- | :--- | :--- |
| Ai đọc | Con người | Chương trình: web, ứng dụng điện thoại |
| Ví dụ | `Java Core has 3 left, you asked for 5` | `OUT_OF_STOCK` |
| Đổi được không | Đổi thoải mái, dịch sang tiếng Việt cũng được | **Không đổi**, vì nơi khác đang dựa vào |

Có nhiều mã thì gom vào một `enum`, để không gõ nhầm và nhìn một chỗ là thấy hết:

```java
enum ErrorCode {
    BOOK_NOT_FOUND(404),
    OUT_OF_STOCK(409),
    COUPON_EXPIRED(422);

    final int status;

    ErrorCode(int status) {
        this.status = status;
    }
}

class ShopException extends RuntimeException {
    private final ErrorCode code;

    ShopException(ErrorCode code, String message) {
        super(message);
        this.code = code;
    }

    ErrorCode getCode() {
        return code;
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            throw new ShopException(ErrorCode.COUPON_EXPIRED, "TET2026 expired on 2026-02-28");
        } catch (ShopException e) {
            System.out.println(e.getCode().status + " " + e.getCode() + ": " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
422 COUPON_EXPIRED: TET2026 expired on 2026-02-28
```

Hai kiểu thiết kế, mỗi kiểu một thế mạnh:

| | Mỗi lỗi một lớp | Một lớp + `enum` mã lỗi |
| :--- | :--- | :--- |
| Số file | Nhiều | Ít |
| `catch` riêng từng loại | Dễ | Phải `if` theo mã |
| Mang dữ liệu riêng | Dễ | Khó |
| Hợp với | Lỗi cần xử lý **khác nhau** | Lỗi chỉ cần **báo ra** cho khách |

Dự án thật thường trộn cả hai: lớp cha có `enum`, vài lỗi đặc biệt có lớp riêng.

---

## 5. Khi nào không nên tự tạo?

Java có sẵn những loại mà lập trình viên nào cũng hiểu. Dùng chúng khi lỗi là **chuyện chung**, không thuộc nghiệp vụ riêng của bạn:

| Tình huống | Dùng loại có sẵn |
| :--- | :--- |
| Tham số vô lý | `IllegalArgumentException` |
| Tham số `null` | `NullPointerException` qua `Objects.requireNonNull` |
| Gọi không đúng lúc | `IllegalStateException` |
| Chỉ số ngoài phạm vi | `IndexOutOfBoundsException` qua `Objects.checkIndex` |
| Không hỗ trợ việc này | `UnsupportedOperationException` |
| Hết phần tử | `NoSuchElementException` |

Câu hỏi quyết định: **"Có ai sẽ `catch` riêng loại này không, hoặc tên của nó có nói lên nghiệp vụ không?"** Hai câu đều "không" thì đừng tạo.

> [!NOTE]
> Một dự án có 80 lớp exception, mà 70 lớp chỉ bị bắt chung ở một chỗ, thì đó là 70 file không giúp ích gì.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Vì sao IntelliJ nhắc serialVersionUID?

`Throwable` cài đặt `Serializable`, tức là có thể biến thành byte để gửi qua mạng. `serialVersionUID` là số phiên bản dùng khi đọc ngược lại. Ứng dụng thông thường không gửi exception đi như vậy, nên không khai báo cũng không sao.

### 6.2. Exception không được có tham số kiểu

```java
class DataException<T> extends RuntimeException {
    private T data;
}

public class Main {
    public static void main(String[] args) {
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:1: error: a generic class may not extend java.lang.Throwable
class DataException<T> extends RuntimeException {
                               ^
```

Lúc chạy, Java **xóa** phần `<T>` đi, nên `catch (DataException<String> e)` và `catch (DataException<Integer> e)` không phân biệt được. Java cấm luôn từ đầu.

### 6.3. Exception không cần dấu vết

Việc tốn kém nhất khi tạo exception là chụp lại toàn bộ call stack. Khi exception chỉ là **tín hiệu nghiệp vụ** và được ném rất nhiều lần, có thể tắt việc chụp:

```java
class QuickException extends RuntimeException {
    QuickException(String message) {
        super(message, null, false, false);     // cause, cho phép suppressed, cho phép ghi stack trace
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            throw new QuickException("sold out");
        } catch (QuickException e) {
            System.out.println(e + ", stack trace lines: " + e.getStackTrace().length);
        }
    }
}
```

**Kết quả:**

```text
QuickException: sold out, stack trace lines: 0
```

Đổi lại, bạn không còn biết nó ném từ đâu. Chỉ làm khi đã **đo** và thấy thật sự cần, xem [bài 6](./06-best-practices.md).

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Quên gọi super

```java
class AppException extends RuntimeException {
    private final String message;

    AppException(String message) {
        this.message = message;
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            throw new AppException("disk is full");
        } catch (AppException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
null
```

Lời nhắn được cất vào thuộc tính **của lớp con**, còn `getMessage()` thì đọc thuộc tính của `Throwable`, vốn chưa ai gán. Phải gọi `super(message)`.

### 7.2. Lời nhắn từ đâu ra?

```java
public class Main {
    public static void main(String[] args) {
        Exception root = new IllegalStateException("root");
        System.out.println(new RuntimeException(root).getMessage());
        System.out.println(new RuntimeException("top", root).getMessage());
        System.out.println(new RuntimeException((String) null, root).getMessage());
    }
}
```

**Kết quả:**

```text
java.lang.IllegalStateException: root
top
null
```

Constructor chỉ nhận nguyên nhân thì lời nhắn được lấy từ `toString()` của nguyên nhân, nên có cả tên lớp. Tiện, nhưng dài dòng. Hãy tự viết lời nhắn.

### 7.3. catch nào nhận?

```java
class ShopException extends RuntimeException { }
class OutOfStockException extends ShopException { }

public class Main {
    static void run(RuntimeException problem) {
        try {
            try {
                throw problem;
            } catch (OutOfStockException e) {
                System.out.print("stock ");
                throw new ShopException();
            }
        } catch (ShopException e) {
            System.out.println("shop, cause: " + e.getCause());
        }
    }

    public static void main(String[] args) {
        run(new OutOfStockException());
        run(new ShopException());
    }
}
```

**Kết quả:**

```text
stock shop, cause: null
shop, cause: null
```

Lần đầu: bắt bên trong, ném cái mới, bên ngoài nhận. Nhưng `cause` là `null`, vì người viết **quên truyền `e`**. Chuyện hết hàng biến mất khỏi hồ sơ.

---

## 8. Ví dụ tổng hợp: đặt vé xem phim

Rạp phim có các luật: suất chiếu phải tồn tại, ghế phải còn trống, khách phải đủ tuổi. Mỗi luật một exception mang dữ liệu riêng, và có một nơi duy nhất quyết định nói gì với khách.

```java
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.TreeSet;

abstract class BookingException extends RuntimeException {
    protected BookingException(String message) {
        super(message);
    }

    abstract String advice();                                   // mỗi loại tự biết khuyên gì
}

class ShowNotFoundException extends BookingException {
    ShowNotFoundException(String show) {
        super("no show named " + show);
    }

    @Override
    String advice() {
        return "check the schedule again";
    }
}

class SeatTakenException extends BookingException {
    private final Set<String> freeSeats;

    SeatTakenException(String seat, Set<String> freeSeats) {
        super("seat " + seat + " is taken");
        this.freeSeats = Set.copyOf(freeSeats);                 // chép ra, biên bản không đổi nữa
    }

    @Override
    String advice() {
        return freeSeats.isEmpty() ? "sold out, choose another show" : "still free: " + new TreeSet<>(freeSeats);
    }
}

class AgeRestrictedException extends BookingException {
    private final int minAge;

    AgeRestrictedException(int age, int minAge) {
        super("age " + age + " is below " + minAge);
        this.minAge = minAge;
    }

    @Override
    String advice() {
        return "come back when you are " + minAge;
    }
}

class Cinema {
    private final Map<String, Set<String>> free = Map.of(
            "cartoon", new HashSet<>(List.of("A1", "A2", "A3")),
            "horror", new HashSet<>(List.of("B1")));

    void book(String show, String seat, int age) {
        Set<String> seats = free.get(show);
        if (seats == null) {
            throw new ShowNotFoundException(show);
        }
        if (show.equals("horror") && age < 18) {
            throw new AgeRestrictedException(age, 18);
        }
        if (!seats.remove(seat)) {
            throw new SeatTakenException(seat, seats);
        }
    }
}

public class Main {
    static void request(Cinema cinema, String show, String seat, int age) {
        System.out.print(show + "/" + seat + ": ");
        try {
            cinema.book(show, seat, age);
            System.out.println("booked, enjoy!");
        } catch (BookingException e) {
            System.out.println(e.getMessage() + " -> " + e.advice());
        }
    }

    public static void main(String[] args) {
        Cinema cinema = new Cinema();
        request(cinema, "cartoon", "A2", 8);
        request(cinema, "cartoon", "A2", 9);
        request(cinema, "horror", "B1", 15);
        request(cinema, "horror", "B1", 20);
        request(cinema, "horror", "B1", 30);
        request(cinema, "opera", "C1", 40);
    }
}
```

**Kết quả:**

```text
cartoon/A2: booked, enjoy!
cartoon/A2: seat A2 is taken -> still free: [A1, A3]
horror/B1: age 15 is below 18 -> come back when you are 18
horror/B1: booked, enjoy!
horror/B1: seat B1 is taken -> sold out, choose another show
opera/C1: no show named opera -> check the schedule again
```

Đáng để ý:

- `request` không có một câu `if` nào phân biệt loại lỗi. Mỗi exception tự trả lời `advice()`, đúng tinh thần [đa hình](../oop/06-polymorphism.md).
- `SeatTakenException` mang theo danh sách ghế còn trống, nên khách được gợi ý ngay.
- `Set.copyOf` chụp lại danh sách tại thời điểm xảy ra. Giữ thẳng `seats` thì về sau ghế bán đi, biên bản cũng đổi theo.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `throw new RuntimeException("error")` khắp nơi | Không phân biệt được. Đặt tên riêng cho lỗi nghiệp vụ |
| 2 | So sánh `e.getMessage().equals(...)` | Đổi một chữ là hỏng. Phân biệt bằng loại hoặc mã lỗi |
| 3 | Ném cái mới mà không truyền `e` | Mất nguyên nhân gốc |
| 4 | Quên `super(message)` | `getMessage()` trả về `null` |
| 5 | Kế thừa `Throwable` hoặc `Error` | `catch (Exception e)` không bắt được, làm sập những nơi không ngờ |
| 6 | Tạo lớp mới cho chuyện `IllegalArgumentException` đã đủ | Thêm file, không thêm thông tin |
| 7 | Bỏ mật khẩu, số thẻ vào lời nhắn | Lộ trong log |
| 8 | Để lỗi SQL bay tới màn hình khách | Lộ cấu trúc bên trong. Dịch lỗi |
| 9 | Thuộc tính của exception có setter | Biên bản bị sửa. Để `final` |
| 10 | Tên chung chung: `MyException`, `BookException` | Nói rõ chuyện gì: `BookNotFoundException` |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Exception tốt có ba phần: **tên lớp** nói chuyện gì, **thuộc tính** mang số liệu, **cause** giữ nguyên nhân gốc.
> - Viết: `extends RuntimeException`, gọi `super(message)` hoặc `super(message, cause)`, tên kết thúc bằng `Exception`.
> - Ném cái mới trong `catch (X e)` thì **luôn truyền `e`**.
> - Dịch lỗi kỹ thuật thành lỗi nghiệp vụ khi tên mới nói thêm được điều gì, hoặc che được chi tiết bên trong.
> - Ứng dụng nên có **một lớp cha chung** cho mọi lỗi nghiệp vụ, kèm mã lỗi cố định cho máy đọc.
> - Chuyện chung thì dùng loại có sẵn: `IllegalArgumentException`, `IllegalStateException`...

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Tìm bốn chỗ sai

Đoạn này biên dịch được, nhưng có bốn điểm không ổn. Chỉ ra:

```java
class Error1 extends Exception {
    public String info;
}

class UserService {
    void register(String email, String password) throws Error1 {
        try {
            save(email);
        } catch (RuntimeException e) {
            Error1 x = new Error1();
            x.info = "failed for " + email + " / " + password;
            throw x;
        }
    }

    void save(String email) { }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Xem lại: cái tên, lời nhắn nằm ở đâu, có gì nhạy cảm không, và `e` đã đi đâu?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **Tên** `Error1` không nói lên chuyện gì, lại dễ nhầm với `Error`. Nên là `RegistrationFailedException`.
2. **Lời nhắn** nằm trong thuộc tính `public` sửa được, nên `getMessage()` là `null` và log trống trơn. Phải truyền qua `super(message)`.
3. **Mật khẩu** nằm trong lời nhắn.
4. **Mất nguyên nhân**: `e` không được truyền vào.

Có thể kể thêm: kế thừa `Exception` ép mọi nơi gọi phải xử lý, trong khi họ chẳng làm được gì. `RuntimeException` hợp hơn.

</details>

### 11.2. Vừa: Đăng ký tài khoản

Viết hàm `register(String username, String password)` với ba luật: tên dài từ 3 đến 10 ký tự, mật khẩu ít nhất 8 ký tự, tên chưa ai dùng. Tạo lớp cha `RegistrationException` có **tên trường bị sai** (`field`), và hai lớp con: `InvalidFieldException`, `UsernameTakenException`. Lớp sau mang theo một tên gợi ý. Lời nhắn không được chứa mật khẩu.

**Kết quả cần in ra:**

```text
[username] username must have 3 to 10 characters
[password] password must have at least 8 characters
[username] phong is already used, try phong2
welcome linh
```

<details>
<summary><b>Gợi ý</b></summary>

Tên gợi ý có thể là tên cũ thêm số, tăng dần tới khi chưa ai dùng. Tính ở nơi ném, vì chỉ nơi đó biết danh sách tên.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashSet;
import java.util.Set;

class RegistrationException extends RuntimeException {
    private final String field;

    RegistrationException(String field, String message) {
        super(message);
        this.field = field;
    }

    String getField() {
        return field;
    }
}

class InvalidFieldException extends RegistrationException {
    InvalidFieldException(String field, String rule) {
        super(field, field + " " + rule);
    }
}

class UsernameTakenException extends RegistrationException {
    private final String suggestion;

    UsernameTakenException(String username, String suggestion) {
        super("username", username + " is already used");
        this.suggestion = suggestion;
    }

    String getSuggestion() {
        return suggestion;
    }
}

public class Main {
    static final Set<String> USERS = new HashSet<>(Set.of("phong", "phong1"));

    static void register(String username, String password) {
        if (username.length() < 3 || username.length() > 10) {
            throw new InvalidFieldException("username", "must have 3 to 10 characters");
        }
        if (password.length() < 8) {
            throw new InvalidFieldException("password", "must have at least 8 characters");
        }
        if (!USERS.add(username)) {
            int n = 1;
            while (USERS.contains(username + n)) {
                n++;
            }
            throw new UsernameTakenException(username, username + n);
        }
        System.out.println("welcome " + username);
    }

    public static void main(String[] args) {
        String[][] forms = {{"an", "12345678"}, {"linh", "123"}, {"phong", "12345678"}, {"linh", "12345678"}};
        for (String[] f : forms) {
            try {
                register(f[0], f[1]);
            } catch (UsernameTakenException e) {
                System.out.println("[" + e.getField() + "] " + e.getMessage() + ", try " + e.getSuggestion());
            } catch (RegistrationException e) {
                System.out.println("[" + e.getField() + "] " + e.getMessage());
            }
        }
    }
}
```

Màn hình dùng `getField()` để biết tô đỏ ô nào. Nơi bắt chỉ cần phân biệt `UsernameTakenException`, vì chỉ loại này có gợi ý.

</details>

### 11.3. Khó: Dịch lỗi mà không mất gì

Lớp `ConfigLoader` đọc cấu hình dạng `Map<String, String>`. Viết `int getInt(String key)` ném `ConfigException` trong hai trường hợp: thiếu khóa (không có nguyên nhân) và giá trị không phải số (có nguyên nhân gốc). `ConfigException` có `getKey()`. Rồi viết `validate(String... keys)` kiểm tra **tất cả** các khóa, gom **mọi** lỗi lại và ném một `ConfigException` duy nhất ở cuối, dùng `addSuppressed` để đính kèm từng lỗi.

**Kết quả cần in ra:**

```text
timeout = 30
2 config problems
  - port must be a number, got "80a" (cause: NumberFormatException)
  - pool is missing
```

<details>
<summary><b>Gợi ý</b></summary>

`Throwable` có sẵn `addSuppressed(Throwable)` và `getSuppressed()` để đính kèm nhiều exception, sẽ học kỹ ở [bài 5](./05-try-with-resources.md). Gom vào một danh sách trước, cuối cùng mới ném nếu danh sách không trống.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

class ConfigException extends RuntimeException {
    private final String key;

    ConfigException(String key, String message, Throwable cause) {
        super(message, cause);
        this.key = key;
    }

    String getKey() {
        return key;
    }
}

class ConfigLoader {
    private final Map<String, String> values;

    ConfigLoader(Map<String, String> values) {
        this.values = values;
    }

    int getInt(String key) {
        String raw = values.get(key);
        if (raw == null) {
            throw new ConfigException(key, key + " is missing", null);
        }
        try {
            return Integer.parseInt(raw);
        } catch (NumberFormatException e) {
            throw new ConfigException(key, key + " must be a number, got \"" + raw + "\"", e);
        }
    }

    void validate(String... keys) {
        List<ConfigException> problems = new ArrayList<>();
        for (String key : keys) {
            try {
                getInt(key);
            } catch (ConfigException e) {
                problems.add(e);
            }
        }
        if (!problems.isEmpty()) {
            ConfigException all = new ConfigException("*", problems.size() + " config problems", null);
            problems.forEach(all::addSuppressed);
            throw all;
        }
    }
}

public class Main {
    public static void main(String[] args) {
        ConfigLoader config = new ConfigLoader(Map.of("port", "80a", "timeout", "30"));
        System.out.println("timeout = " + config.getInt("timeout"));
        try {
            config.validate("port", "timeout", "pool");
        } catch (ConfigException e) {
            System.out.println(e.getMessage());
            for (Throwable t : e.getSuppressed()) {
                System.out.println("  - " + t.getMessage() + (t.getCause() == null ? "" : " (cause: " + t.getCause().getClass().getSimpleName() + ")"));
            }
        }
    }
}
```

Báo **hết mọi lỗi trong một lần** giúp người dùng không phải sửa một lỗi, chạy lại, rồi mới thấy lỗi tiếp theo. Spring Boot cũng làm vậy khi kiểm tra dữ liệu bằng `@Valid`.

</details>

---

## 12. Câu hỏi ôn tập

### Vì sao và cách viết

<details>
<summary><b>Câu 1:</b> Vì sao cần tự tạo exception?</summary>

Để tên lớp nói lên chuyện gì đã xảy ra, để bắt đúng loại, và để mang theo dữ liệu riêng của nghiệp vụ.

</details>

<details>
<summary><b>Câu 2:</b> Viết một custom exception tối thiểu cần gì?</summary>

Một lớp kế thừa `RuntimeException` hoặc `Exception`, và constructor gọi `super(message)`.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao không nên phân biệt lỗi bằng <code>getMessage()</code>?</summary>

Lời nhắn dành cho người đọc và có thể đổi bất cứ lúc nào, trình biên dịch không phát hiện được.

</details>

<details>
<summary><b>Câu 4:</b> Đặt tên exception thế nào cho tốt?</summary>

Nói rõ chuyện đã xảy ra và kết thúc bằng `Exception`, ví dụ `BookNotFoundException`.

</details>

<details>
<summary><b>Câu 5:</b> Kế thừa <code>RuntimeException</code> hay <code>Exception</code>?</summary>

Mặc định là `RuntimeException`. Chọn `Exception` khi muốn ép người gọi xử lý và họ thật sự làm được gì đó.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không kế thừa <code>Error</code>?</summary>

`Error` dành cho sự cố của máy ảo, và `catch (Exception e)` sẽ không bắt được nó.

</details>

<details>
<summary><b>Câu 7:</b> Quên <code>super(message)</code> thì chuyện gì xảy ra?</summary>

`getMessage()` trả về `null`, log không có thông tin. Log chỉ còn trơ tên lớp, không biết đơn hàng nào, giá trị nào. Hãy luôn chuyển lời nhắn lên cho lớp cha giữ.

</details>

### Mang theo dữ liệu

<details>
<summary><b>Câu 8:</b> Vì sao nên cho exception thuộc tính riêng?</summary>

Để nơi bắt lấy số liệu dùng ngay, không phải cắt chuỗi lời nhắn.

</details>

<details>
<summary><b>Câu 9:</b> Thuộc tính của exception nên khai báo thế nào?</summary>

`private final`, có getter, không có setter. Nó là một biên bản, không sửa sau khi lập.

</details>

<details>
<summary><b>Câu 10:</b> Những gì không được đưa vào exception?</summary>

Mật khẩu, số thẻ, mã OTP và các dữ liệu nhạy cảm, vì exception thường được ghi vào log.

</details>

<details>
<summary><b>Câu 11:</b> Exception giữ một danh sách đang thay đổi thì nên làm gì?</summary>

Chép ra một bản riêng, ví dụ bằng `List.copyOf`, để biên bản không đổi theo.

</details>

### Nguyên nhân gốc

<details>
<summary><b>Câu 12:</b> Cause là gì?</summary>

Exception gốc đã gây ra exception hiện tại, được gắn bên trong và hiện ra ở dòng `Caused by`.

</details>

<details>
<summary><b>Câu 13:</b> Gắn nguyên nhân bằng cách nào?</summary>

Truyền vào constructor: `super(message, cause)`. Quên `cause` thì mất phần `Caused by`, tức là mất luôn nơi lỗi thật sự bắt đầu. Lớp cha không có constructor phù hợp thì gọi `initCause(cause)`.

</details>

<details>
<summary><b>Câu 14:</b> Bắt <code>e</code> rồi ném <code>new RuntimeException("failed")</code> thì mất gì?</summary>

Mất loại lỗi, lời nhắn và dấu vết ban đầu. Phải viết `new RuntimeException("failed", e)`.

</details>

<details>
<summary><b>Câu 15:</b> Lấy nguyên nhân gốc cuối cùng thế nào?</summary>

Lặp `getCause()` cho tới khi nó trả về `null`. Viết bằng vòng lặp: `while (e.getCause() != null) e = e.getCause();`. Trong Spring có sẵn `NestedExceptionUtils.getRootCause`.

</details>

<details>
<summary><b>Câu 16:</b> Dịch exception là gì?</summary>

Bắt lỗi của tầng dưới và ném một loại mà tầng trên hiểu, kèm lỗi cũ làm nguyên nhân.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao không để <code>SQLException</code> bay tới controller?</summary>

Tầng trên bị phụ thuộc vào chi tiết database, và có nguy cơ lộ thông tin bên trong cho người dùng.

</details>

<details>
<summary><b>Câu 18:</b> Có phải tầng nào cũng nên bọc lại exception không?</summary>

Không. Chỉ bọc khi thêm được thông tin hoặc che được chi tiết không nên lộ.

</details>

### Thiết kế cho ứng dụng

<details>
<summary><b>Câu 19:</b> Lớp cha chung cho mọi lỗi nghiệp vụ có lợi gì?</summary>

Một `catch` xử lý được tất cả, thêm loại mới không phải sửa nơi bắt, và tách rõ khỏi lỗi code.

</details>

<details>
<summary><b>Câu 20:</b> Mã lỗi khác lời nhắn ở điểm nào?</summary>

Mã lỗi cho máy đọc và không đổi. Lời nhắn cho người đọc và đổi thoải mái.

</details>

<details>
<summary><b>Câu 21:</b> Khi nào dùng một lớp kèm <code>enum</code> mã lỗi thay vì nhiều lớp?</summary>

Khi các lỗi chỉ cần báo ra ngoài, không cần xử lý khác nhau hay mang dữ liệu riêng.

</details>

<details>
<summary><b>Câu 22:</b> Lỗi nghiệp vụ và lỗi code nên trả lời khách khác nhau thế nào?</summary>

Lỗi nghiệp vụ thì nói rõ lý do. Lỗi code thì trả lời chung chung và ghi chi tiết vào log.

</details>

<details>
<summary><b>Câu 23:</b> Trong Spring Boot, nơi bắt chung đó là gì?</summary>

Lớp có `@RestControllerAdvice` với các phương thức `@ExceptionHandler`.

</details>

### Khi nào không nên

<details>
<summary><b>Câu 24:</b> Khi nào không cần tự tạo exception?</summary>

Khi lỗi là chuyện chung đã có loại sẵn, và không ai cần bắt riêng nó.

</details>

<details>
<summary><b>Câu 25:</b> Tham số âm thì ném gì?</summary>

`IllegalArgumentException` là đủ. Kèm lời nhắn có giá trị sai: `"amount must be positive, got -5"`. Tạo hẳn một lớp `NegativeAmountException` thì thường là thừa.

</details>

<details>
<summary><b>Câu 26:</b> Kể ba loại có sẵn nên ưu tiên dùng.</summary>

`IllegalArgumentException`, `IllegalStateException`, `UnsupportedOperationException`.

</details>

### Đào sâu

<details>
<summary><b>Câu 27:</b> Vì sao không viết được <code>class MyException&lt;T&gt; extends Exception</code>?</summary>

Vì phần `<T>` bị xóa lúc chạy, `catch` không thể phân biệt các tham số kiểu khác nhau.

</details>

<details>
<summary><b>Câu 28:</b> <code>serialVersionUID</code> trong exception để làm gì?</summary>

Là số phiên bản dùng khi biến đối tượng thành byte và đọc lại. Ứng dụng thông thường không cần quan tâm.

</details>

<details>
<summary><b>Câu 29:</b> Làm sao để một exception không chụp stack trace? Khi nào nên làm?</summary>

Gọi `super(message, cause, false, false)`. Chỉ làm khi nó được ném rất nhiều và đã đo thấy chậm.

</details>

<details>
<summary><b>Câu 30:</b> <code>new RuntimeException(cause)</code> có lời nhắn là gì?</summary>

Là `cause.toString()`, gồm tên lớp và lời nhắn của nguyên nhân.

</details>

---

| [« Bài 3: Checked và unchecked](./03-checked-and-unchecked.md) | [Về đầu trang](#bài-4-tự-tạo-ngoại-lệ-custom-exception) | [Bài 5: try-with-resources »](./05-try-with-resources.md) |
| :--- | :---: | ---: |
