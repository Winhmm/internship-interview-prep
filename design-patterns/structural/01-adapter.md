# Bài 1: Adapter, cục chuyển đổi giữa hai bên không khớp

> **Design Patterns · Nhóm cấu trúc (Structural) · Bài 1/4**
>
> Bạn có một thư viện chạy rất tốt, nhưng tên hàm khác, đơn vị khác, cách báo lỗi khác với phần còn lại của dự án. Sửa thư viện thì không được, sửa cả dự án thì không nên. **Adapter** là một lớp nhỏ đứng ở giữa, nói tiếng của bên này và dịch sang tiếng của bên kia. Đây là pattern dễ hiểu nhất nhóm cấu trúc, và cũng là cái bạn sẽ viết ngay trong tháng đầu đi làm.

**Sau bài này bạn sẽ nắm được:**

- [x] Nhận ra tình huống cần Adapter chỉ qua một câu
- [x] Viết được Adapter, dịch cả **tên hàm**, **dữ liệu** lẫn **lỗi**
- [x] Phân biệt object adapter với class adapter, biết vì sao nên dùng cái đầu
- [x] Thấy được Adapter đang có sẵn trong Java: `InputStreamReader`, `Arrays.asList`
- [x] Phân biệt Adapter với Decorator, Facade, Proxy

**Bản đồ bài học:**

```mermaid
mindmap
  root((Adapter))
    Vấn đề
      Hai bên không khớp
      Không sửa được bên nào
    Cách viết
      Cài đặt interface của mình
      Chứa đối tượng bên kia
    Dịch cái gì
      Tên hàm
      Dữ liệu và đơn vị
      Lỗi
    Hai kiểu
      Object adapter
      Class adapter
    Có sẵn
      InputStreamReader
      Arrays asList
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ đúng một hình ảnh: **cục chuyển phích cắm**. Nó không tạo ra điện, không làm quạt chạy nhanh hơn. Nó chỉ làm cho hai thứ cắm được vào nhau.
> 2. Khi dạy, phát hai mẫu giấy ghi hai interface khác nhau, để học viên tự viết lớp ở giữa. Bài này rất hợp để tự khám phá.
> 3. Khi viết xong một adapter, tự hỏi ba câu: đã dịch **tên** chưa, đã dịch **đơn vị** chưa, đã dịch **lỗi** chưa? Người mới hay quên câu thứ ba.

> [!NOTE]
> **Kiến thức cần có trước:** [Interface](../../java-core/oop/08-interface.md), [Exception](../../java-core/exceptions/03-checked-and-unchecked.md). Nên đọc [bài mở đầu](../01-overview.md) để biết cách đọc sơ đồ lớp.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ có phần kết quả đều đã được biên dịch và chạy thật bằng JDK 21, ví dụ có Spring thì chạy với Spring Framework 7 (muốn tự chạy thì dán vào một project Spring Boot).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bài toán: đổi cổng thanh toán](#1-bài-toán-đổi-cổng-thanh-toán)
2. [Viết Adapter](#2-viết-adapter)
3. [Cấu trúc](#3-cấu-trúc)
4. [Dịch cho đủ: tên, dữ liệu, lỗi](#4-dịch-cho-đủ-tên-dữ-liệu-lỗi)
5. [Object adapter và class adapter](#5-object-adapter-và-class-adapter)
6. [Adapter có sẵn trong Java và Spring](#6-adapter-có-sẵn-trong-java-và-spring)
7. [Khi nào dùng, khi nào không?](#7-khi-nào-dùng-khi-nào-không)
8. [Phân biệt với pattern giống nó](#8-phân-biệt-với-pattern-giống-nó)
9. [Ví dụ tổng hợp: gửi SMS qua nhiều nhà mạng](#9-ví-dụ-tổng-hợp-gửi-sms-qua-nhiều-nhà-mạng)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn mua một chiếc quạt nhỏ từ Anh về. Phích cắm của nó có **ba chân dẹt**. Ổ điện nhà bạn có **hai lỗ tròn**. Quạt không hỏng. Ổ điện cũng không hỏng. Chúng chỉ **không khớp nhau**.

Có ba cách:

1. Cắt dây quạt, thay phích khác. Hỏng bảo hành.
2. Đục tường, thay hết ổ điện trong nhà. Quá tốn, và mọi thứ khác đang cắm lại không dùng được.
3. Mua **cục chuyển** giá vài chục nghìn. Một đầu ba lỗ dẹt cho quạt, một đầu hai chân tròn cho ổ điện.

![Quạt có phích ba chân dẹt, ổ điện hai lỗ tròn, và cục chuyển ở giữa làm cho hai bên cắm được vào nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/adapter-story.png)

Ai cũng chọn cách 3. Trong code thì nhiều người lại chọn cách 2: đi sửa cả dự án cho vừa với thư viện mới.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Target (đích)** | Interface mà code của mình đang dùng | Ổ điện hai lỗ tròn |
| **Adaptee (bên cần chuyển)** | Lớp có sẵn, làm được việc nhưng sai kiểu | Quạt ba chân dẹt |
| **Adapter** | Lớp đứng giữa: cài đặt Target, gọi Adaptee | Cục chuyển |
| **Client** | Code dùng Target, không biết có adapter | Người cắm quạt |
| **Object adapter** | Adapter **chứa** adaptee | Cục chuyển rời |
| **Class adapter** | Adapter **kế thừa** adaptee | Hàn dính luôn vào phích |
| **Legacy code** | Code cũ còn chạy tốt nhưng không ai muốn đụng vào | Đường dây điện cũ trong tường |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết được một Adapter và đọc được sơ đồ |
| **Lần hai** | 4, 6, 7 | Dịch đủ tên, dữ liệu, lỗi. Biết khi nào dùng |
| **Khi ôn phỏng vấn** | 5, 8 | Nhận ra Adapter trong thư viện Java, phân biệt với pattern giống nó |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bài toán: đổi cổng thanh toán

### 1.1. Dự án đang chạy tốt

Dự án của bạn đã có interface thanh toán, tính bằng **đồng**, lỗi thì **ném exception**:

```java
interface PaymentGateway {
    String pay(String orderId, long amountVnd);      // trả về mã giao dịch, lỗi thì ném PaymentException
}

class PaymentException extends RuntimeException {
    PaymentException(String message) {
        super(message);
    }
}
```

Hàng chục nơi đang gọi `gateway.pay("ORD-1", 250_000)`.

### 1.2. Bên đối tác

Sếp ký hợp đồng với một ngân hàng nước ngoài. Họ gửi thư viện, bạn chỉ có file `.jar`, không sửa được:

```java
class OldBankApi {
    /** Trả về: số dương là mã giao dịch, -1 là hết tiền, -2 là mất kết nối. */
    int makeTransfer(double usd, String note) {
        if (usd > 1_000) {
            return -1;
        }
        return 90_017;
    }
}
```

So từng điểm:

| | Dự án của mình | Ngân hàng |
| :--- | :--- | :--- |
| Tên | `pay` | `makeTransfer` |
| Thứ tự tham số | mã đơn, số tiền | số tiền, ghi chú |
| Đơn vị | đồng, số nguyên | đô la, số lẻ |
| Kết quả | chuỗi | số nguyên |
| Báo lỗi | ném exception | trả về số âm |

Không khớp ở **năm** điểm. Mà hai bên đều đúng, theo cách riêng của mình.

### 1.3. Cách dễ nghĩ ra nhất, và vì sao nó tệ

Vào từng nơi đang gọi `pay`, sửa thành:

```java
int code = bank.makeTransfer(250_000 / 25_000.0, "ORD-1");
if (code == -1) {
    // ...
} else if (code == -2) {
    // ...
}
```

Chục nơi, mỗi nơi tự đổi đô la, tự nhớ `-1` là gì. Tỷ giá đổi thì sửa chục nơi. Sang năm đổi ngân hàng khác thì làm lại từ đầu. Và chỉ cần một nơi quên kiểm tra số âm là đơn hàng chưa trả tiền vẫn được giao.

---

## 2. Viết Adapter

### 2.1. Hai việc phải làm

Adapter luôn làm đúng hai việc:

1. **Cài đặt** interface của mình (để cắm vừa ổ điện nhà mình).
2. **Chứa** đối tượng của bên kia (để cắm được cái quạt vào).

Bên trong là phần dịch.

```java
interface PaymentGateway {
    String pay(String orderId, long amountVnd);
}

class PaymentException extends RuntimeException {
    PaymentException(String message) {
        super(message);
    }
}

class OldBankApi {                                                // thư viện của người ta, không sửa được
    int makeTransfer(double usd, String note) {
        System.out.printf("   [bank] transfer %.2f USD, note '%s'%n", usd, note);
        return usd > 1_000 ? -1 : 90_017;
    }
}

class BankPaymentAdapter implements PaymentGateway {              // (1) nói tiếng của mình
    private static final double VND_PER_USD = 25_000.0;

    private final OldBankApi bank;                                // (2) chứa bên kia

    BankPaymentAdapter(OldBankApi bank) {
        this.bank = bank;
    }

    @Override
    public String pay(String orderId, long amountVnd) {
        double usd = amountVnd / VND_PER_USD;                     // dịch đơn vị
        int code = bank.makeTransfer(usd, orderId);               // dịch tên, thứ tự tham số
        return switch (code) {                                    // dịch lỗi
            case -1 -> throw new PaymentException("not enough money for " + orderId);
            case -2 -> throw new PaymentException("bank is unreachable");
            default -> "BANK-" + code;                            // dịch kết quả
        };
    }
}

class CheckoutService {                                           // code cũ, không đổi một chữ
    private final PaymentGateway gateway;

    CheckoutService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    void checkout(String orderId, long amountVnd) {
        try {
            System.out.println(orderId + " paid, transaction " + gateway.pay(orderId, amountVnd));
        } catch (PaymentException e) {
            System.out.println(orderId + " failed: " + e.getMessage());
        }
    }
}

public class Main {
    public static void main(String[] args) {
        PaymentGateway gateway = new BankPaymentAdapter(new OldBankApi());      // chỉ đổi đúng dòng này
        CheckoutService service = new CheckoutService(gateway);
        service.checkout("ORD-1", 250_000);
        service.checkout("ORD-2", 90_000_000);
    }
}
```

**Kết quả:**

```text
   [bank] transfer 10.00 USD, note 'ORD-1'
ORD-1 paid, transaction BANK-90017
   [bank] transfer 3600.00 USD, note 'ORD-2'
ORD-2 failed: not enough money for ORD-2
```

`CheckoutService` không hề biết có đô la, có số `-1`, có `OldBankApi`. Mọi điều kỳ lạ của ngân hàng bị **nhốt** trong một lớp.

### 2.2. Đi theo từng dòng

![Lời gọi pay bằng tiếng của dự án đi vào adapter, được dịch từng phần thành makeTransfer của ngân hàng, rồi kết quả được dịch ngược lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/adapter-translate.png)

| Bước | Ở đâu | Chuyện gì |
| :---: | :--- | :--- |
| 1 | `CheckoutService` | Gọi `gateway.pay("ORD-1", 250_000)`, tưởng đang nói chuyện với một cổng thanh toán bình thường |
| 2 | Adapter | 250.000 đồng chia 25.000 thành 10 đô la |
| 3 | Adapter | Gọi `bank.makeTransfer(10.0, "ORD-1")` |
| 4 | Ngân hàng | Trả về `90017` |
| 5 | Adapter | Không âm, vậy là thành công. Đổi thành `"BANK-90017"` |
| 6 | `CheckoutService` | Nhận chuỗi, in ra |

---

## 3. Cấu trúc

```mermaid
classDiagram
    direction LR
    class PaymentGateway {
        <<interface>>
        +pay(orderId, amountVnd) String
    }
    class BankPaymentAdapter {
        -OldBankApi bank
        +pay(orderId, amountVnd) String
    }
    class OldBankApi {
        +makeTransfer(usd, note) int
    }
    CheckoutService o--> PaymentGateway
    PaymentGateway <|.. BankPaymentAdapter
    BankPaymentAdapter o--> OldBankApi
```

| Vai | Trong ví dụ | Được sửa không? |
| :--- | :--- | :--- |
| **Client** | `CheckoutService` | Không cần sửa |
| **Target** | `PaymentGateway` | Không cần sửa |
| **Adapter** | `BankPaymentAdapter` | **Lớp duy nhất phải viết** |
| **Adaptee** | `OldBankApi` | Không sửa được |

Tìm mũi tên bị thiếu: `CheckoutService` không có mũi tên tới `OldBankApi`. Đổi ngân hàng thì viết một adapter khác, sửa một dòng ở nơi lắp ráp.

---

## 4. Dịch cho đủ: tên, dữ liệu, lỗi

### 4.1. Ba tầng của việc dịch

Người mới thường chỉ dịch tầng đầu tiên:

| Tầng | Ví dụ | Quên thì sao |
| :--- | :--- | :--- |
| **Tên** | `pay` thành `makeTransfer` | Không biên dịch, biết ngay |
| **Dữ liệu** | đồng thành đô la, `90017` thành `"BANK-90017"` | Chạy được, **số sai** |
| **Lỗi** | `-1` thành `PaymentException` | Chạy được, **tưởng thành công** |

Hai tầng dưới nguy hiểm hơn, vì trình biên dịch không giúp gì được.

### 4.2. Đừng để lỗi của bên kia lọt ra

Giả sử thư viện mới không trả số âm mà ném `BankIoException` của riêng nó. Nếu adapter để lỗi đó lọt ra ngoài, `CheckoutService` sẽ phải `catch BankIoException`, tức là lại dính vào ngân hàng. Bắt và gói lại:

```java
class BankIoException extends RuntimeException {
    BankIoException(String message) {
        super(message);
    }
}

class PaymentException extends RuntimeException {
    PaymentException(String message, Throwable cause) {
        super(message, cause);
    }
}

class NewBankApi {
    void send(long cents) {
        throw new BankIoException("socket closed by peer 10.2.3.4");
    }
}

class NewBankAdapter {
    private final NewBankApi bank = new NewBankApi();

    void pay(long cents) {
        try {
            bank.send(cents);
        } catch (BankIoException e) {
            throw new PaymentException("bank is unreachable", e);        // gói lại, GIỮ lỗi gốc
        }
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            new NewBankAdapter().pay(1_000);
        } catch (PaymentException e) {
            System.out.println("App sees:  " + e.getMessage());
            System.out.println("Log keeps: " + e.getCause().getMessage());
        }
    }
}
```

**Kết quả:**

```text
App sees:  bank is unreachable
Log keeps: socket closed by peer 10.2.3.4
```

Tham số thứ hai (`e`) rất quan trọng: thiếu nó thì mất dấu vết lỗi thật ([bài custom exception](../../java-core/exceptions/04-custom-exceptions.md)).

### 4.3. Adapter nên mỏng

Adapter chỉ **dịch**. Tính giảm giá, kiểm tra tồn kho, gửi mail đều không phải việc của nó. Nếu adapter dài hơn vài chục dòng, có lẽ bạn đang nhét nghiệp vụ vào nhầm chỗ.

---

## 5. Object adapter và class adapter

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Ở mục 2, adapter **chứa** `OldBankApi`. Đó là **object adapter**. Còn một cách nữa: **kế thừa** luôn nó.

```java
interface PaymentGateway {
    String pay(String orderId, long amountVnd);
}

class OldBankApi {
    int makeTransfer(double usd, String note) {
        return 90_017;
    }
}

class BankClassAdapter extends OldBankApi implements PaymentGateway {      // kế thừa thay vì chứa
    @Override
    public String pay(String orderId, long amountVnd) {
        return "BANK-" + makeTransfer(amountVnd / 25_000.0, orderId);
    }
}

public class Main {
    public static void main(String[] args) {
        BankClassAdapter adapter = new BankClassAdapter();
        System.out.println(adapter.pay("ORD-1", 250_000));
        System.out.println(adapter.makeTransfer(9_999, "oops"));           // lối cũ vẫn mở toang
    }
}
```

**Kết quả:**

```text
BANK-90017
90017
```

| | Object adapter (chứa) | Class adapter (kế thừa) |
| :--- | :--- | :--- |
| Lớp bên kia là `final` | Vẫn được | **Không được** |
| Che giấu hàm gốc | Có | Không, ai cũng gọi được `makeTransfer` |
| Dùng cho cả lớp con của adaptee | Có, đưa vào qua constructor | Không |
| Thay bằng đồ giả khi test | Dễ | Khó |
| Java chỉ cho kế thừa một lớp | Không ảnh hưởng | Mất luôn suất kế thừa |

> **Gần như luôn chọn object adapter.** Đây là ví dụ rất rõ của ý "chứa thay vì kế thừa".

---

## 6. Adapter có sẵn trong Java và Spring

### 6.1. `InputStreamReader`: từ byte sang chữ

`InputStream` chỉ biết đọc **byte**. `BufferedReader` thì cần `Reader`, tức là **chữ**. `InputStreamReader` đứng giữa, dịch byte thành chữ theo bảng mã:

```java
import java.io.BufferedReader;
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.Reader;
import java.nio.charset.StandardCharsets;

public class Main {
    public static void main(String[] args) throws IOException {
        InputStream bytes = new ByteArrayInputStream("Phở bò".getBytes(StandardCharsets.UTF_8));
        System.out.println("bytes: " + bytes.available());

        Reader chars = new InputStreamReader(bytes, StandardCharsets.UTF_8);    // adapter
        System.out.println("text:  " + new BufferedReader(chars).readLine());
    }
}
```

**Kết quả:**

```text
bytes: 9
text:  Phở bò
```

Đúng khung Adapter: nó **là** một `Reader` (Target), và **chứa** một `InputStream` (Adaptee).

### 6.2. `Arrays.asList`: mảng đội lốt danh sách

```java
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        String[] seats = {"A1", "A2", "A3"};
        List<String> view = Arrays.asList(seats);       // không chép, chỉ khoác áo List lên mảng

        view.set(0, "VIP");
        System.out.println("array now: " + seats[0]);
        try {
            view.add("A4");                             // mảng không dài ra được
        } catch (UnsupportedOperationException e) {
            System.out.println("add: not supported");
        }
    }
}
```

**Kết quả:**

```text
array now: VIP
add: not supported
```

Hiểu nó là adapter thì hết thắc mắc vì sao `set` được mà `add` không được: phía sau vẫn là **cái mảng**.

### 6.3. Trong Spring

- **`HandlerAdapter`**: Spring MVC có nhiều kiểu viết controller. `DispatcherServlet` chỉ biết nói chuyện với `HandlerAdapter`, còn adapter lo cách gọi từng kiểu.
- **`HttpMessageConverter`**: hai bên là đối tượng Java và JSON, tinh thần cũng là chuyển đổi.
- Trong dự án của bạn: mọi lớp tên kiểu `VnpayPaymentGateway`, `S3FileStorage`, `SendGridMailSender` bọc quanh thư viện của bên thứ ba đều là adapter, dù tên không có chữ Adapter.

---

## 7. Khi nào dùng, khi nào không?

| Nên dùng | Không nên |
| :--- | :--- |
| Dùng thư viện của người khác, không sửa được | Sửa được cả hai bên một cách dễ dàng: sửa cho khớp luôn |
| Có khả năng đổi nhà cung cấp (thanh toán, SMS, lưu file) | Chỉ dùng một lần ở một chỗ |
| Nối code cũ vào hệ thống mới | Hai bên khác nhau về **ý nghĩa**, không chỉ khác kiểu |
| Muốn test mà không gọi dịch vụ thật | |

**Được gì:** chỗ rắc rối nằm gọn trong một lớp, code của mình sạch, thay nhà cung cấp chỉ viết thêm một lớp.

**Mất gì:** thêm một lớp ở giữa. Nếu bên kia có tính năng hay mà interface của mình không có, thì bạn không dùng được nó qua adapter.

> **Mẹo thiết kế:** hãy viết interface theo thứ **mình cần**, không phải chép lại các hàm của thư viện. Nếu interface của bạn có tham số `double usd` và trả về `-1` thì adapter chẳng che được gì.

---

## 8. Phân biệt với pattern giống nó

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Bốn pattern sau đều là "một lớp bọc quanh lớp khác". Hỏi hai câu là phân biệt được:

| Pattern | Interface sau khi bọc | Mục đích |
| :--- | :--- | :--- |
| **Adapter** | **Khác** với bên trong | Cho khớp nhau |
| [Decorator](./02-decorator.md) | Giống bên trong | Thêm tính năng |
| [Proxy](./04-proxy.md) | Giống bên trong | Kiểm soát việc gọi |
| [Facade](./03-facade.md) | Mới, đơn giản hơn | Giấu **nhiều** lớp phía sau |

Câu để nhớ:

- **Adapter:** "Tôi **đổi** ổ cắm cho vừa."
- **Decorator:** "Tôi **thêm** vào, dùng vẫn như cũ."
- **Proxy:** "Muốn gặp ông ấy thì **qua tôi**."
- **Facade:** "Cứ bấm **một nút**, còn lại để tôi lo."

---

## 9. Ví dụ tổng hợp: gửi SMS qua nhiều nhà mạng

Hai nhà cung cấp, hai kiểu khác hẳn nhau. Ứng dụng chỉ muốn "gửi tin, được hay không". Nếu nhà thứ nhất hỏng thì thử nhà thứ hai:

```java
import java.util.List;
import java.util.Map;

interface SmsSender {                                               // thứ MÌNH cần
    /** true nếu nhà mạng đã nhận tin. */
    boolean send(String phone, String text);
}

class AlphaSms {                                                    // kiểu 1: nhận Map, trả về chuỗi
    String post(Map<String, String> form) {
        return form.get("msisdn").startsWith("84") ? "OK" : "ERR_FORMAT";
    }
}

class BetaSms {                                                     // kiểu 2: void, lỗi thì ném
    void push(String text, String... phones) {
        throw new IllegalStateException("beta is under maintenance");
    }
}

record AlphaSmsAdapter(AlphaSms api) implements SmsSender {
    public boolean send(String phone, String text) {
        String international = phone.startsWith("0") ? "84" + phone.substring(1) : phone;   // 09.. thành 849..
        return "OK".equals(api.post(Map.of("msisdn", international, "content", text)));
    }
}

record BetaSmsAdapter(BetaSms api) implements SmsSender {
    public boolean send(String phone, String text) {
        try {
            api.push(text, phone);
            return true;
        } catch (IllegalStateException e) {
            System.out.println("   beta: " + e.getMessage());
            return false;
        }
    }
}

class OtpService {
    private final List<SmsSender> senders;

    OtpService(List<SmsSender> senders) {
        this.senders = senders;
    }

    boolean sendCode(String phone, String code) {
        for (int i = 0; i < senders.size(); i++) {                  // như nhau cả, cứ thử lần lượt
            if (senders.get(i).send(phone, "Your code is " + code)) {
                System.out.println("sent by sender #" + (i + 1));
                return true;
            }
        }
        System.out.println("all senders failed");
        return false;
    }
}

public class Main {
    public static void main(String[] args) {
        SmsSender beta = new BetaSmsAdapter(new BetaSms());
        SmsSender alpha = new AlphaSmsAdapter(new AlphaSms());
        new OtpService(List.of(beta, alpha)).sendCode("0901234567", "4821");
        new OtpService(List.of(beta)).sendCode("0901234567", "4821");

        SmsSender fake = (phone, text) -> {                         // test: chẳng cần nhà mạng nào
            System.out.println("   fake sms: " + text);
            return true;
        };
        new OtpService(List.of(fake)).sendCode("0901234567", "1111");
    }
}
```

**Kết quả:**

```text
   beta: beta is under maintenance
sent by sender #2
   beta: beta is under maintenance
all senders failed
   fake sms: Your code is 1111
sent by sender #1
```

Nhờ hai adapter mà hai thư viện khác hẳn nhau, và cả bản giả để test, nằm chung được trong một `List<SmsSender>`. Vòng lặp thử lần lượt không cần biết đang gọi nhà nào.

---

## 10. Đoán kết quả

### 10.1. Sai đơn vị

```java
class Thermometer {                              // thư viện Mỹ, trả về độ F
    double read() {
        return 98.6;
    }
}

interface Celsius {
    double now();
}

public class Main {
    public static void main(String[] args) {
        Thermometer device = new Thermometer();
        Celsius adapter = () -> device.read();
        System.out.println(adapter.now() > 38 ? "fever" : "fine");
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

In ra `fever`, và đó là **sai**: 98,6 độ F là 37 độ C, hoàn toàn khỏe mạnh. Adapter này chỉ dịch **tên** (`read` thành `now`) mà quên dịch **đơn vị**. Đúng phải là `(device.read() - 32) * 5 / 9`. Lỗi kiểu này trình biên dịch không giúp được.

</details>

### 10.2. Là pattern nào?

`Collections.unmodifiableList(list)` nhận một `List`, trả về một `List` khác bọc quanh nó, cấm sửa. Có phải Adapter không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** Interface trước và sau đều là `List`, không có gì để "chuyển". Nó kiểm soát việc gọi (cấm `add`, `remove`), nên gần với Proxy bảo vệ, và cũng hay được kể là Decorator. Adapter thì interface phải **khác** nhau.

</details>

### 10.3. Danh sách từ mảng

`List<String> v = Arrays.asList(arr);` rồi gán `arr[1] = "X"`. `v.get(1)` ra gì?

<details>
<summary><b>Xem đáp án</b></summary>

**X.** `Arrays.asList` không chép dữ liệu, nó chỉ chuyển lời gọi `get` thành đọc mảng. Sửa bên nào thì bên kia cũng thấy.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Chỉ dịch tên, quên đơn vị | Số tiền sai mà không ai báo |
| 2 | Mã lỗi của bên kia bị lờ đi | Tưởng đã trả tiền |
| 3 | Để exception của thư viện lọt ra ngoài | Cả dự án lại dính vào thư viện |
| 4 | Gói exception mà quên lỗi gốc | Không tìm được nguyên nhân thật |
| 5 | Interface của mình chép y hệt thư viện | Đổi nhà cung cấp là phải đổi interface |
| 6 | Nhét nghiệp vụ vào adapter | Đổi nhà cung cấp phải viết lại nghiệp vụ |
| 7 | Dùng class adapter không vì lý do gì | Lộ hàm gốc, không thay được đồ giả |
| 8 | Sửa được cả hai bên mà vẫn viết adapter | Thêm lớp thừa |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Adapter** làm cho hai bên không khớp dùng được với nhau, mà **không sửa** bên nào.
> - **Khung:** `implements` interface của mình, **chứa** đối tượng bên kia, bên trong là phần dịch.
> - **Dịch đủ ba tầng:** tên, dữ liệu (đơn vị), lỗi.
> - **Object adapter** (chứa) gần như luôn tốt hơn class adapter (kế thừa).
> - **Adapter nên mỏng:** chỉ dịch, không chứa nghiệp vụ.
> - **Có sẵn:** `InputStreamReader`, `Arrays.asList`, `HandlerAdapter`.
> - Khác Decorator và Proxy ở chỗ: Adapter **đổi interface**.

**Trả lời phỏng vấn trong 30 giây:** *"Adapter là lớp đứng giữa để hai interface không tương thích làm việc được với nhau. Nó cài đặt interface mà code của em cần, bên trong chứa đối tượng có sẵn và chuyển lời gọi. Em hay dùng khi tích hợp dịch vụ bên ngoài như thanh toán hay SMS: phần còn lại của dự án chỉ biết interface của mình, đổi nhà cung cấp chỉ cần viết adapter khác. Trong Java có InputStreamReader là adapter từ InputStream sang Reader."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Máy in cũ

Code của bạn dùng `interface Printer { void print(String text); }`. Có sẵn lớp `OldPrinter` với `void printLine(String text, int copies)`. Viết adapter để in đúng một bản.

<details>
<summary><b>Gợi ý</b></summary>

Hai việc: `implements Printer`, và chứa một `OldPrinter`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
interface Printer {
    void print(String text);
}

class OldPrinter {
    void printLine(String text, int copies) {
        for (int i = 0; i < copies; i++) {
            System.out.println("[old printer] " + text);
        }
    }
}

class OldPrinterAdapter implements Printer {
    private final OldPrinter printer;

    OldPrinterAdapter(OldPrinter printer) {
        this.printer = printer;
    }

    @Override
    public void print(String text) {
        printer.printLine(text, 1);
    }
}

public class Main {
    public static void main(String[] args) {
        Printer printer = new OldPrinterAdapter(new OldPrinter());
        printer.print("Hello");
    }
}
```

**Kết quả:**

```text
[old printer] Hello
```

Vì `Printer` chỉ có một phương thức, viết gọn được bằng lambda: `Printer p = text -> old.printLine(text, 1);`.

</details>

### 13.2. Vừa: Duyệt kiểu cũ bằng vòng for mới

Lớp `Vector` và vài thư viện rất cũ trả về `Enumeration` (có `hasMoreElements`, `nextElement`). Viết phương thức `Iterable<T> each(Enumeration<T> old)` để duyệt được bằng vòng `for`.

<details>
<summary><b>Gợi ý</b></summary>

`Iterable` là interface một phương thức, trả về `Iterator`. `Iterator` cần `hasNext` và `next`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Enumeration;
import java.util.Iterator;
import java.util.List;
import java.util.Vector;

class EnumerationIterator<T> implements Iterator<T> {
    private final Enumeration<T> old;

    EnumerationIterator(Enumeration<T> old) {
        this.old = old;
    }

    @Override
    public boolean hasNext() {
        return old.hasMoreElements();
    }

    @Override
    public T next() {
        return old.nextElement();
    }
}

public class Main {
    static <T> Iterable<T> each(Enumeration<T> old) {
        return () -> new EnumerationIterator<>(old);
    }

    public static void main(String[] args) {
        Vector<String> names = new Vector<>(List.of("An", "Binh"));
        for (String name : each(names.elements())) {
            System.out.println(name);
        }
    }
}
```

**Kết quả:**

```text
An
Binh
```

Java có sẵn `enumeration.asIterator()` từ bản 9, cũng làm đúng việc này. Lưu ý: `Enumeration` chỉ đi được một lượt, nên `each(...)` cũng chỉ duyệt được một lần.

</details>

### 13.3. Khó: Kho file

Ứng dụng cần `FileStorage` với `save(String name, String content)` và `Optional<String> load(String name)`. Có dịch vụ đám mây `CloudBucket` với `int put(byte[] data, String key)` trả về 200 hoặc 507 (hết chỗ), và `byte[] get(String key)` trả về `null` nếu không có. Viết adapter dịch đủ ba tầng.

<details>
<summary><b>Gợi ý</b></summary>

Dữ liệu: `String` thành `byte[]` theo UTF-8, và ngược lại. Lỗi: mã khác 200 thì ném exception của mình. `null` thì thành `Optional.empty()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.nio.charset.StandardCharsets;
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

interface FileStorage {
    void save(String name, String content);

    Optional<String> load(String name);
}

class StorageException extends RuntimeException {
    StorageException(String message) {
        super(message);
    }
}

class CloudBucket {                                       // thư viện của người ta
    private final Map<String, byte[]> objects = new HashMap<>();

    int put(byte[] data, String key) {
        if (data.length > 20) {
            return 507;
        }
        objects.put(key, data);
        return 200;
    }

    byte[] get(String key) {
        return objects.get(key);
    }
}

class CloudStorageAdapter implements FileStorage {
    private final CloudBucket bucket;

    CloudStorageAdapter(CloudBucket bucket) {
        this.bucket = bucket;
    }

    @Override
    public void save(String name, String content) {
        int status = bucket.put(content.getBytes(StandardCharsets.UTF_8), name);
        if (status != 200) {
            throw new StorageException("cannot save " + name + ", status " + status);
        }
    }

    @Override
    public Optional<String> load(String name) {
        return Optional.ofNullable(bucket.get(name))
                .map(data -> new String(data, StandardCharsets.UTF_8));
    }
}

public class Main {
    public static void main(String[] args) {
        FileStorage storage = new CloudStorageAdapter(new CloudBucket());
        storage.save("menu.txt", "Phở, trà đá");
        System.out.println(storage.load("menu.txt"));
        System.out.println(storage.load("ghost.txt"));
        try {
            storage.save("big.txt", "x".repeat(100));
        } catch (StorageException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Optional[Phở, trà đá]
Optional.empty
cannot save big.txt, status 507
```

Ghi rõ `UTF_8` ở cả hai chiều. Chiều này một kiểu, chiều kia một kiểu là tiếng Việt thành ký tự lạ.

</details>

---

## 14. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Adapter là gì?</summary>

Là lớp đứng giữa, chuyển interface của một lớp có sẵn thành interface mà code của mình cần, để hai bên dùng được với nhau.

</details>

<details>
<summary><b>Câu 2:</b> Ví Adapter với thứ gì ngoài đời?</summary>

Cục chuyển phích cắm: không tạo ra điện, không sửa quạt, chỉ làm cho hai bên cắm vừa.

</details>

<details>
<summary><b>Câu 3:</b> Khi nào cần Adapter?</summary>

Khi có một lớp làm đúng việc mình cần nhưng khác tên hàm, kiểu dữ liệu hoặc cách báo lỗi, và không sửa được nó.

</details>

<details>
<summary><b>Câu 4:</b> Bốn vai trong Adapter là gì?</summary>

Client dùng Target, Target là interface mình cần, Adaptee là lớp có sẵn, Adapter cài đặt Target và gọi Adaptee.

</details>

<details>
<summary><b>Câu 5:</b> Adapter luôn làm hai việc nào trong khai báo lớp?</summary>

Cài đặt interface của mình, và chứa một đối tượng của bên kia.

</details>

<details>
<summary><b>Câu 6:</b> Adapter thuộc nhóm nào?</summary>

Nhóm cấu trúc, vì nó nói về cách ghép các lớp lại với nhau.

</details>

### Dịch cho đủ

<details>
<summary><b>Câu 7:</b> Adapter cần dịch những tầng nào?</summary>

Tên và thứ tự tham số, dữ liệu và đơn vị, và cách báo lỗi.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao quên dịch đơn vị nguy hiểm hơn quên dịch tên?</summary>

Quên tên thì không biên dịch được, biết ngay. Quên đơn vị thì chương trình vẫn chạy và cho số sai.

</details>

<details>
<summary><b>Câu 9:</b> Bên kia trả về mã âm khi lỗi, adapter nên làm gì?</summary>

Kiểm tra mã và ném exception theo cách của dự án mình, để nơi gọi không phải nhớ các con số.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao không nên để exception của thư viện lọt ra ngoài adapter?</summary>

Nơi gọi sẽ phải bắt exception đó, tức là lại phụ thuộc vào thư viện mà adapter đang cố che.

</details>

<details>
<summary><b>Câu 11:</b> Khi gói exception phải nhớ điều gì?</summary>

Truyền lỗi gốc vào làm nguyên nhân, nếu không sẽ mất dấu vết để tìm lỗi thật.

</details>

<details>
<summary><b>Câu 12:</b> Bên kia trả về <code>null</code> khi không có dữ liệu, adapter có thể dịch thành gì?</summary>

`Optional.empty()`, nếu interface của mình dùng `Optional`.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao adapter nên mỏng?</summary>

Vì việc của nó chỉ là dịch. Nhét nghiệp vụ vào thì đổi nhà cung cấp phải viết lại cả nghiệp vụ.

</details>

### Hai kiểu

<details>
<summary><b>Câu 14:</b> Object adapter là gì?</summary>

Adapter chứa đối tượng của bên kia trong một thuộc tính rồi gọi nó.

</details>

<details>
<summary><b>Câu 15:</b> Class adapter là gì?</summary>

Adapter kế thừa lớp của bên kia và cài đặt interface của mình.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao object adapter thường tốt hơn?</summary>

Dùng được với lớp `final`, che được hàm gốc, thay được bằng đồ giả, và không tốn suất kế thừa duy nhất của Java.

</details>

<details>
<summary><b>Câu 17:</b> Class adapter để lộ điều gì?</summary>

Mọi phương thức `public` của lớp gốc vẫn gọi được, nên có người đi đường vòng.

</details>

### Có sẵn trong Java và Spring

<details>
<summary><b>Câu 18:</b> <code>InputStreamReader</code> chuyển từ gì sang gì?</summary>

Từ `InputStream` đọc byte sang `Reader` đọc ký tự, dựa theo một bảng mã.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao <code>Arrays.asList</code> cho <code>set</code> mà không cho <code>add</code>?</summary>

Vì phía sau vẫn là mảng. Sửa một ô được, còn dài ra thì mảng không làm được.

</details>

<details>
<summary><b>Câu 20:</b> Sửa mảng gốc thì danh sách từ <code>Arrays.asList</code> có đổi không?</summary>

Có, vì nó không chép dữ liệu mà chỉ chuyển lời gọi sang mảng.

</details>

<details>
<summary><b>Câu 21:</b> <code>HandlerAdapter</code> trong Spring MVC để làm gì?</summary>

Để `DispatcherServlet` gọi được nhiều kiểu controller khác nhau qua cùng một interface.

</details>

<details>
<summary><b>Câu 22:</b> Trong dự án thật, lớp nào hay là adapter dù tên không có chữ Adapter?</summary>

Các lớp bọc thư viện bên thứ ba, như cổng thanh toán, dịch vụ SMS, kho lưu file.

</details>

### So sánh

<details>
<summary><b>Câu 23:</b> Adapter khác Decorator ở điểm nào?</summary>

Adapter đổi interface để cho khớp. Decorator giữ nguyên interface và thêm tính năng.

</details>

<details>
<summary><b>Câu 24:</b> Adapter khác Proxy ở điểm nào?</summary>

Proxy giữ nguyên interface và kiểm soát việc gọi. Adapter đổi interface.

</details>

<details>
<summary><b>Câu 25:</b> Adapter khác Facade ở điểm nào?</summary>

Adapter làm cho khớp với một interface đã có. Facade tạo ra một interface mới, đơn giản hơn, che nhiều lớp phía sau.

</details>

### Đánh giá

<details>
<summary><b>Câu 26:</b> Khi nào không cần Adapter?</summary>

Khi sửa được cả hai bên dễ dàng, hoặc chỉ dùng một lần ở một chỗ.

</details>

<details>
<summary><b>Câu 27:</b> Adapter giúp đổi nhà cung cấp thế nào?</summary>

Viết một adapter mới cho nhà cung cấp mới rồi đổi ở nơi lắp ráp, phần còn lại không đổi.

</details>

<details>
<summary><b>Câu 28:</b> Adapter giúp viết test thế nào?</summary>

Code chỉ biết interface của mình, nên đưa vào một bản giả là thử được mà không gọi dịch vụ thật.

</details>

<details>
<summary><b>Câu 29:</b> Nên thiết kế interface Target theo tiêu chí nào?</summary>

Theo thứ dự án mình cần, không chép lại các hàm của thư viện.

</details>

<details>
<summary><b>Câu 30:</b> Nhược điểm của Adapter là gì?</summary>

Thêm một lớp ở giữa, và tính năng riêng của bên kia không dùng được nếu interface của mình không có.

</details>

---

| [« Nhóm khởi tạo: Builder](../creational/03-builder.md) | [Về đầu trang](#bài-1-adapter-cục-chuyển-đổi-giữa-hai-bên-không-khớp) | [Bài 2: Decorator »](./02-decorator.md) |
| :--- | :---: | ---: |
