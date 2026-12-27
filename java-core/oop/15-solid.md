# Bài 15: Năm nguyên tắc SOLID

> **Java Core · OOP · Bài 15/15**
>
> Code chạy đúng hôm nay chưa phải là code tốt. Code tốt là code mà **tháng sau sửa** không làm hỏng chỗ khác. SOLID là năm lời khuyên để đạt được điều đó. Đọc định nghĩa thì ai cũng gật gù rồi quên. Bài này làm khác: mỗi nguyên tắc bắt đầu bằng một đoạn code **hay gặp trong đồ án sinh viên**, cho một yêu cầu thay đổi, xem nó vỡ ở đâu, rồi sửa.

**Sau bài này bạn sẽ nắm được:**

- [x] Phát biểu năm nguyên tắc bằng lời của mình, mỗi cái một ví dụ
- [x] Nhìn code và chỉ ra nó đang vi phạm nguyên tắc nào
- [x] Sửa từng vi phạm theo từng bước nhỏ
- [x] Thấy SOLID nằm sẵn trong Spring Boot ở đâu
- [x] Biết khi nào **không** nên áp dụng, để khỏi làm quá tay

**Bản đồ bài học:**

```mermaid
mindmap
  root((SOLID))
    S
      Một lớp một lý do để đổi
    O
      Thêm mới không sửa cũ
    L
      Con thay được cha
    I
      Interface nhỏ
    D
      Phụ thuộc vào trừu tượng
    Dùng vừa đủ
      Đau ở đâu sửa ở đó
      Đừng đoán trước tương lai
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đừng học thuộc năm câu tiếng Anh. Với mỗi nguyên tắc, nhớ **một câu hỏi**: S hỏi "ai sẽ yêu cầu sửa lớp này?", O hỏi "thêm loại mới phải sửa mấy chỗ?", L hỏi "thay con vào chỗ cha có gì bất ngờ không?", I hỏi "có phương thức nào mình không cần không?", D hỏi "muốn viết test thì có tráo được không?".
> 2. Khi dạy, đưa code xấu trước, đưa **yêu cầu thay đổi** sau. Để học sinh tự sửa và tự thấy đau, rồi mới giới thiệu nguyên tắc.
> 3. Đi phỏng vấn, kể một lần bạn đã sửa code của mình theo nguyên tắc nào. Một ví dụ thật hơn năm định nghĩa.

> [!NOTE]
> **Kiến thức cần có trước:** [Đa hình](./06-polymorphism.md), [Interface](./08-interface.md), [Trừu tượng](./09-abstraction.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [S: một lớp, một lý do để thay đổi](#1-s-một-lớp-một-lý-do-để-thay-đổi)
2. [O: thêm mới, không sửa cũ](#2-o-thêm-mới-không-sửa-cũ)
3. [L: con phải thay được cho cha](#3-l-con-phải-thay-được-cho-cha)
4. [I: interface nhỏ, đúng người dùng](#4-i-interface-nhỏ-đúng-người-dùng)
5. [D: phụ thuộc vào trừu tượng](#5-d-phụ-thuộc-vào-trừu-tượng)
6. [SOLID có sẵn trong Spring Boot](#6-solid-có-sẵn-trong-spring-boot)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Dừng ở đâu là vừa?](#8-dừng-ở-đâu-là-vừa)
9. [Ví dụ tổng hợp: sửa một lớp vi phạm cả năm](#9-ví-dụ-tổng-hợp-sửa-một-lớp-vi-phạm-cả-năm)
10. [Đoán xem vi phạm gì](#10-đoán-xem-vi-phạm-gì)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán cơm của chú Hai phát đạt, và bắt đầu rối.

**Chuyện 1.** Anh Ba vừa nấu, vừa thu tiền, vừa giữ xe. Đổi giá món thì gọi anh Ba, đổi cách tính thuế cũng anh Ba, đổi chỗ để xe cũng anh Ba. Một hôm anh ốm, quán nghỉ.

**Chuyện 2.** Cứ thêm một món là phải **đập bếp** ra xây lại. Sau ba lần đập, chú Hai làm bếp có sẵn các ổ cắm: món mới mang bếp riêng tới, cắm vào là nấu.

**Chuyện 3.** Quán đăng tuyển "tài xế giao hàng". Có người tới nhận việc, sáng hôm sau nói: *"Em không biết chạy xe."* Ghi là tài xế mà không làm được việc của tài xế.

**Chuyện 4.** Chú Hai phát cho mọi nhân viên **một cuốn nội quy 200 trang**. Người rửa chén phải đọc cả phần pha chế rượu.

**Chuyện 5.** Bếp chỉ nấu được bằng bếp gas hiệu X, vì ống dẫn hàn chết vào hiệu đó. Hãng X phá sản, quán đứng hình. Về sau chú dùng **đầu nối tiêu chuẩn**, hiệu nào cắm cũng vừa.

| Chuyện | Nguyên tắc | Tên đầy đủ |
| :---: | :---: | :--- |
| 1 | **S** | Single Responsibility: một lớp, một lý do để thay đổi |
| 2 | **O** | Open/Closed: mở để thêm, đóng để sửa |
| 3 | **L** | Liskov Substitution: con thay được cho cha |
| 4 | **I** | Interface Segregation: interface nhỏ, đúng người dùng |
| 5 | **D** | Dependency Inversion: phụ thuộc vào trừu tượng |

![Năm chuyện ở quán cơm ứng với năm chữ S, O, L, I, D](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/15-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Trách nhiệm (responsibility)** | Một lý do khiến lớp phải thay đổi | Một công việc của một người |
| **Coupling (dính nhau)** | Sửa chỗ này kéo theo chỗ kia | Ống hàn chết |
| **Cohesion (gắn kết)** | Những thứ trong một lớp cùng phục vụ một việc | Hộp dụng cụ chỉ có đồ sửa điện |
| **Hợp đồng (contract)** | Điều một phương thức hứa sẽ làm | Bản mô tả công việc |
| **Dependency Injection** | Đưa thứ cần dùng vào từ bên ngoài | Đầu bếp được giao bếp, không tự đi mua |
| **Refactoring** | Sửa cách viết, không đổi kết quả | Sắp lại bếp, món vẫn vậy |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 5 | Hiểu và áp dụng S, O, D, ba nguyên tắc gặp mỗi ngày |
| **Lần hai** | 3, 4, 6, 9 | Tránh kế thừa sai, chia interface, thấy SOLID trong Spring |
| **Khi ôn phỏng vấn** | 7, 8 | Trả lời câu hỏi vặn, biết điểm dừng |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. S: một lớp, một lý do để thay đổi

**Code ban đầu:**

```java
class OrderService {
    void place(String customer, int total) {
        if (customer.isBlank() || total <= 0) {                                   // kiểm tra
            throw new IllegalArgumentException("Bad order");
        }
        int withTax = total + total * 8 / 100;                                    // tính thuế
        System.out.println("INSERT INTO orders VALUES ('" + customer + "', " + withTax + ")");   // lưu
        System.out.println("Email to " + customer + ": you paid " + withTax);     // gửi mail
    }
}
```

**Bốn người có thể gọi bạn sửa lớp này:** kế toán (thuế đổi), quản trị database, phòng marketing (đổi lời mail), bộ phận kiểm duyệt. Bốn lý do, một lớp. Sửa lời mail mà lỡ tay làm hỏng phần tính thuế là chuyện có thật.

**Sửa:** mỗi lý do một lớp. Lớp ban đầu chỉ còn việc **điều phối**:

```java
class TaxCalculator {
    int withTax(int total) {
        return total + total * 8 / 100;
    }
}

class OrderRepository {
    void save(String customer, int total) {
        System.out.println("saved " + customer + " " + total);
    }
}

class Mailer {
    void thank(String customer, int total) {
        System.out.println("mail to " + customer + ": " + total);
    }
}

class OrderService {
    private final TaxCalculator tax = new TaxCalculator();
    private final OrderRepository repository = new OrderRepository();
    private final Mailer mailer = new Mailer();

    void place(String customer, int total) {
        int amount = tax.withTax(total);
        repository.save(customer, amount);
        mailer.thank(customer, amount);
    }
}

public class Main {
    public static void main(String[] args) {
        new OrderService().place("An", 100_000);
    }
}
```

**Kết quả:**

```text
saved An 108000
mail to An: 108000
```

![Một lớp ôm bốn việc được tách thành bốn lớp, OrderService chỉ điều phối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/15-srp.png)

**Hiểu lầm hay gặp:** "một lớp chỉ được có một phương thức". Không phải. `TaxCalculator` có mười phương thức vẫn ổn, miễn là chúng cùng thay đổi vì **một lý do**: luật thuế.

---

## 2. O: thêm mới, không sửa cũ

**Yêu cầu:** thêm cách giảm giá "khách sinh nhật".

```java
class DiscountService {
    int apply(String type, int total) {
        if (type.equals("VIP")) {
            return total * 80 / 100;
        } else if (type.equals("STUDENT")) {
            return total - 10_000;
        }
        return total;                      // thêm loại mới: mở lớp này ra sửa, lần nào cũng vậy
    }
}
```

Mỗi lần thêm là một lần mở lại code đang chạy tốt, và có nguy cơ làm hỏng những loại cũ.

**Sửa:** biến điều hay thay đổi thành một interface.

```java
import java.util.List;

interface Discount {
    boolean appliesTo(String customerType);

    int apply(int total);
}

class VipDiscount implements Discount {
    public boolean appliesTo(String type) {
        return type.equals("VIP");
    }

    public int apply(int total) {
        return total * 80 / 100;
    }
}

class BirthdayDiscount implements Discount {              // THÊM MỚI: chỉ viết lớp này
    public boolean appliesTo(String type) {
        return type.equals("BIRTHDAY");
    }

    public int apply(int total) {
        return total / 2;
    }
}

class DiscountService {                                   // không bao giờ phải sửa nữa
    private final List<Discount> discounts;

    DiscountService(List<Discount> discounts) {
        this.discounts = discounts;
    }

    int apply(String type, int total) {
        return discounts.stream()
                .filter(d -> d.appliesTo(type))
                .findFirst()
                .map(d -> d.apply(total))
                .orElse(total);
    }
}

public class Main {
    public static void main(String[] args) {
        DiscountService service = new DiscountService(List.of(new VipDiscount(), new BirthdayDiscount()));
        System.out.println(service.apply("VIP", 100_000) + " " + service.apply("BIRTHDAY", 100_000)
                + " " + service.apply("NORMAL", 100_000));
    }
}
```

**Kết quả:**

```text
80000 50000 100000
```

Trong Spring, `List<Discount>` được **tự gom** từ mọi bean cài đặt interface đó. Thêm một lớp `@Component` là xong, không đụng vào dòng code cũ nào.

> [!NOTE]
> Bảng giảm giá có đúng hai loại và ba năm nay không đổi thì `if` là đủ. Nguyên tắc này đáng tiền khi bạn **đã thấy** loại mới được thêm tới lần thứ ba.

---

## 3. L: con phải thay được cho cha

**Quy tắc:** chỗ nào dùng kiểu cha, đưa đối tượng con vào thì mọi thứ vẫn phải đúng.

```java
class Rectangle {
    protected int width;
    protected int height;

    void setWidth(int w) {
        width = w;
    }

    void setHeight(int h) {
        height = h;
    }

    int area() {
        return width * height;
    }
}

class Square extends Rectangle {                       // toán học nói: hình vuông LÀ hình chữ nhật
    @Override
    void setWidth(int w) {
        width = height = w;
    }

    @Override
    void setHeight(int h) {
        width = height = h;
    }
}

public class Main {
    static void stretch(Rectangle r) {
        r.setWidth(5);
        r.setHeight(4);
        System.out.println(r.getClass().getSimpleName() + " expected 20, got " + r.area());
    }

    public static void main(String[] args) {
        stretch(new Rectangle());
        stretch(new Square());
    }
}
```

**Kết quả:**

```text
Rectangle expected 20, got 20
Square expected 20, got 16
```

`Rectangle` hứa: đổi chiều rộng thì chiều cao **giữ nguyên**. `Square` phá lời hứa. Quan hệ "là một" trong lập trình không phải về **tên gọi**, mà về **hành vi**.

![Square đặt vào chỗ của Rectangle thì phép tính diện tích sai](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/15-lsp.png)

**Sửa:** đừng cho chúng là cha con. Cả hai cùng cài đặt `Shape` có `area()`, và là record bất biến. Không có `setWidth` thì không có lời hứa nào để phá.

**Dấu hiệu vi phạm** dễ nhận ra khi đọc code:

- Lớp con ném `UnsupportedOperationException` cho một phương thức của cha.
- Lớp con để trống phương thức, hoặc đòi điều kiện khắt khe hơn cha.
- Bên ngoài phải viết `if (shape instanceof Square)` để xử lý riêng.

---

## 4. I: interface nhỏ, đúng người dùng

```java
interface Worker {
    void cook();

    void serve();

    void driveTruck();
}

class Waiter implements Worker {
    public void cook() {
        throw new UnsupportedOperationException();      // không biết nấu
    }

    public void serve() {
        System.out.println("serving");
    }

    public void driveTruck() {
        throw new UnsupportedOperationException();      // không biết lái
    }
}
```

`Waiter` bị ép nhận những việc không phải của mình. Tách interface to thành nhiều interface nhỏ:

```java
import java.util.List;

interface Cook {
    void cook();
}

interface Server {
    void serve();
}

class Waiter implements Server {
    public void serve() {
        System.out.println("waiter serves");
    }
}

class Owner implements Cook, Server {                    // làm được nhiều việc thì ký nhiều bản
    public void cook() {
        System.out.println("owner cooks");
    }

    public void serve() {
        System.out.println("owner serves");
    }
}

public class Main {
    static void lunchTime(List<Server> servers) {        // chỉ đòi đúng thứ mình cần
        servers.forEach(Server::serve);
    }

    public static void main(String[] args) {
        lunchTime(List.of(new Waiter(), new Owner()));
    }
}
```

**Kết quả:**

```text
waiter serves
owner serves
```

I và L hay đi cùng nhau: interface quá to thì lớp cài đặt phải ném `UnsupportedOperationException`, và thế là vi phạm luôn L.

---

## 5. D: phụ thuộc vào trừu tượng

**Code ban đầu:** muốn kiểm thử `OrderService` thì phải có MySQL thật và máy chủ mail thật.

```java
class OrderService {
    private final MySqlOrderRepository repository = new MySqlOrderRepository();    // hàn chết
    private final GmailSender mailer = new GmailSender();                           // hàn chết
}
```

**Sửa hai việc:** dùng interface, và **nhận từ bên ngoài** thay vì tự `new`.

```java
import java.util.ArrayList;
import java.util.List;

interface OrderRepository {
    void save(String order);
}

interface Notifier {
    void send(String message);
}

class OrderService {                                              // không biết MySQL hay Gmail là gì
    private final OrderRepository repository;
    private final Notifier notifier;

    OrderService(OrderRepository repository, Notifier notifier) { // tiêm vào qua constructor
        this.repository = repository;
        this.notifier = notifier;
    }

    void place(String order) {
        repository.save(order);
        notifier.send("Got it: " + order);
    }
}

class MySqlOrderRepository implements OrderRepository {
    public void save(String order) {
        System.out.println("MySQL <- " + order);
    }
}

public class Main {
    public static void main(String[] args) {
        new OrderService(new MySqlOrderRepository(), m -> System.out.println("SMS: " + m)).place("tea x2");

        List<String> saved = new ArrayList<>();                   // kiểm thử: đồ giả, không cần máy chủ nào
        List<String> sent = new ArrayList<>();
        new OrderService(saved::add, sent::add).place("cake x1");
        System.out.println("test passed: " + (saved.equals(List.of("cake x1")) && sent.size() == 1));
    }
}
```

**Kết quả:**

```text
MySQL <- tea x2
SMS: Got it: tea x2
test passed: true
```

![Trước: OrderService trỏ thẳng vào MySQL và Gmail. Sau: cả hai phía cùng trỏ vào interface](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/15-dip.png)

Chữ "đảo ngược" nằm ở **chiều mũi tên**: trước đây nghiệp vụ phụ thuộc vào chi tiết kỹ thuật. Bây giờ chi tiết kỹ thuật phải làm theo interface do **nghiệp vụ** đặt ra.

Phân biệt ba thuật ngữ hay lẫn:

| Thuật ngữ | Là gì |
| :--- | :--- |
| Dependency **Inversion** | Nguyên tắc: phụ thuộc vào interface |
| Dependency **Injection** | Kỹ thuật: đưa đối tượng vào từ bên ngoài |
| **IoC container** | Công cụ làm việc đó tự động, ví dụ Spring |

---

## 6. SOLID có sẵn trong Spring Boot

| Nguyên tắc | Nhìn thấy ở đâu |
| :---: | :--- |
| S | Chia `Controller`, `Service`, `Repository`, mỗi tầng một việc |
| O | Thêm một `@Component` cài đặt interface là được gom vào `List` |
| L | `UserRepository` thật và bản giả của Mockito thay nhau được |
| I | `CrudRepository`, `PagingAndSortingRepository`, `JpaRepository`: cần bao nhiêu kế thừa bấy nhiêu |
| D | Constructor injection, xem [bài IoC và DI](../../spring-boot/basics/03-ioc-and-di.md) |

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Nguyên tắc nào quan trọng nhất?

Không có đáp án chuẩn. Một câu trả lời tốt: *"Với em là S và D. S giúp biết sửa ở đâu, D giúp viết được test. Có hai cái đó thì ba cái kia dễ theo hơn."*

### 7.2. DRY, KISS, YAGNI là gì?

- **DRY** (Don't Repeat Yourself): đừng viết một **kiến thức** ở hai nơi. Hai đoạn code giống nhau tình cờ thì không cần gộp.
- **KISS** (Keep It Simple): chọn cách đơn giản nhất giải quyết được vấn đề.
- **YAGNI** (You Aren't Gonna Need It): chưa cần thì đừng làm.

Ba cái này là **cái phanh** của SOLID.

### 7.3. Composition over inheritance liên quan gì?

Nhiều vi phạm L đến từ việc kế thừa để dùng lại code. Chuyển sang **chứa** đối tượng kia thì hết. Xem [Kế thừa mục 11](./03-inheritance.md#11-khi-nào-không-nên-dùng-kế-thừa).

### 7.4. java.util.List có vi phạm L và I không?

Có tranh cãi. `List.of(1).add(2)` ném `UnsupportedOperationException`, dù `List` khai báo `add`. Các tác giả chọn vậy để khỏi có quá nhiều interface, và ghi rõ trong tài liệu là "thao tác tùy chọn". Đây là ví dụ hay để cho thấy nguyên tắc là để **cân nhắc**, không phải luật tuyệt đối.

---

## 8. Dừng ở đâu là vừa?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

SOLID quá tay cũng là một bệnh: mười interface, mỗi cái đúng một lớp cài đặt, muốn hiểu một dòng phải mở tám file.

| Tình huống | Nên |
| :--- | :--- |
| Interface chỉ có một lớp cài đặt, và không cần tráo khi test | Bỏ interface, dùng thẳng lớp |
| `if` với hai nhánh, chưa từng thay đổi | Giữ nguyên |
| Lớp 40 dòng làm hai việc nhỏ dính nhau | Giữ nguyên |
| Lớp 800 dòng, ai cũng sợ mở | Tách ngay |
| Lần thứ ba phải sửa cùng một chỗ để thêm loại mới | Áp dụng O |

**Đau ở đâu sửa ở đó.** Đừng xây sẵn cho một tương lai chưa chắc tới.

---

## 9. Ví dụ tổng hợp: sửa một lớp vi phạm cả năm

Lớp xuất báo cáo, sau khi viết lại:

```java
import java.util.List;
import java.util.stream.Collectors;

record Sale(String item, int amount) {
}

interface SalesSource {                                          // D, I: chỉ đúng một việc
    List<Sale> load();
}

interface ReportFormat {                                         // O: thêm định dạng = thêm lớp
    String render(List<Sale> sales, int total);
}

class TextFormat implements ReportFormat {
    public String render(List<Sale> sales, int total) {
        return sales.stream().map(s -> s.item() + ": " + s.amount()).collect(Collectors.joining("\n"))
                + "\ntotal: " + total;
    }
}

class CsvFormat implements ReportFormat {
    public String render(List<Sale> sales, int total) {
        return "item,amount\n" + sales.stream().map(s -> s.item() + "," + s.amount())
                .collect(Collectors.joining("\n"));
    }
}

class ReportService {                                            // S: chỉ điều phối và tính tổng
    private final SalesSource source;

    ReportService(SalesSource source) {
        this.source = source;
    }

    String create(ReportFormat format) {
        List<Sale> sales = source.load();
        int total = sales.stream().mapToInt(Sale::amount).sum();
        return format.render(sales, total);                      // L: định dạng nào đưa vào cũng đúng
    }
}

public class Main {
    public static void main(String[] args) {
        SalesSource memory = () -> List.of(new Sale("tea", 30), new Sale("cake", 50));
        ReportService service = new ReportService(memory);
        System.out.println(service.create(new TextFormat()));
        System.out.println("---");
        System.out.println(service.create(new CsvFormat()));
    }
}
```

**Kết quả:**

```text
tea: 30
cake: 50
total: 80
---
item,amount
tea,30
cake,50
```

Bản đầu thường là **một** phương thức `export(String type)` làm hết: mở kết nối MySQL, cộng tiền, `if (type.equals("csv"))`, ghi file, gửi mail. Bản mới không ít dòng hơn, chỉ là mỗi thứ có chỗ của nó. Muốn thêm định dạng JSON: viết `JsonFormat`, không đụng gì khác.

---

## 10. Đoán xem vi phạm gì

Đọc đoạn code, nói tên nguyên tắc bị vi phạm, rồi mở đáp án.

### 10.1. Chim cánh cụt

```java
class Bird {
    void fly() { }
}

class Penguin extends Bird {
    @Override
    void fly() {
        throw new UnsupportedOperationException("I can't fly");
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**L.** Nơi nào nhận `Bird` và gọi `fly()` sẽ nổ khi gặp `Penguin`. Sửa: `Bird` không có `fly`, tách `interface Flyable`.

</details>

### 10.2. Lớp User

```java
class User {
    String name;
    void save() { /* INSERT ... */ }
    void sendWelcomeEmail() { /* SMTP ... */ }
    String toHtml() { return "<b>" + name + "</b>"; }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**S.** Dữ liệu, lưu trữ, gửi mail và giao diện nằm chung. Đổi giao diện cũng phải sửa lớp `User`.

</details>

### 10.3. Tính phí ship

```java
int fee(Order o) {
    switch (o.getProvider()) {
        case "GHN": return 20_000;
        case "GHTK": return 18_000;
        default: throw new IllegalArgumentException();
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**O**, nếu nhà vận chuyển được thêm thường xuyên. Tách `interface ShippingProvider { int fee(Order o); }`. Nếu chỉ có hai hãng và ổn định thì đoạn này chấp nhận được, chỉ nên đổi `String` thành enum.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Hiểu S là "một phương thức một lớp" | Nát vụn. Gom theo **lý do thay đổi** |
| 2 | Tạo interface cho mọi lớp | Thừa. Chỉ tạo khi có nhiều cài đặt hoặc cần tráo |
| 3 | Kế thừa để dùng lại code | Dễ vi phạm L. Dùng composition |
| 4 | `new` thẳng service bên trong service | Không test được. Nhận qua constructor |
| 5 | Interface đặt theo công nghệ: `MySqlService` | Tên nên nói **việc cần làm**: `OrderRepository` |
| 6 | Tách trước khi thấy đau | Thiết kế cho tương lai tưởng tượng |
| 7 | Học thuộc định nghĩa để đi phỏng vấn | Bị hỏi ví dụ là bí. Chuẩn bị một chuyện thật |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **S**: một lớp chỉ có một lý do để thay đổi.
> - **O**: thêm tính năng bằng cách thêm lớp, không sửa code đang chạy.
> - **L**: đưa lớp con vào chỗ lớp cha mà không ai bất ngờ.
> - **I**: interface nhỏ, không ép ai cài đặt thứ họ không cần.
> - **D**: phụ thuộc vào interface, nhận đối tượng từ bên ngoài.
> - Dùng vừa đủ: đau ở đâu sửa ở đó. KISS và YAGNI là phanh.

SOLID nói **nên** thiết kế thế nào. Muốn xem những cách làm cụ thể để đạt được điều đó, học tiếp phần [Design Patterns](../../design-patterns/01-overview.md).

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Tách lớp

Lớp `Invoice` có các phương thức: `addLine`, `total`, `printToConsole`, `saveToFile`, `sendByEmail`. Phương thức nào nên ở lại, phương thức nào nên chuyển đi, chuyển tới đâu?

<details>
<summary><b>Gợi ý</b></summary>

Hỏi: khi đổi cách in, có nên mở lớp `Invoice` không?

</details>

<details>
<summary><b>Lời giải</b></summary>

Ở lại: `addLine`, `total`, vì là bản chất của hóa đơn. Chuyển đi: `InvoicePrinter`, `InvoiceRepository`, `InvoiceMailer`. Mỗi lớp mới nhận `Invoice` làm tham số.

</details>

### 13.2. Vừa: Mở rộng không sửa

Viết `PasswordChecker` nhận danh sách luật (`Rule`), trả về danh sách lỗi. Có sẵn hai luật: ít nhất 8 ký tự, có chữ số. Thêm luật "có chữ hoa" mà **không sửa** `PasswordChecker`.

**Kết quả cần in ra** cho `"abc"` và `"Abcdefg1"`:

```text
[at least 8 characters, needs a digit, needs an upper case letter]
[]
```

<details>
<summary><b>Gợi ý</b></summary>

`interface Rule { Optional<String> check(String password); }` là functional interface, viết luật bằng lambda được.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;
import java.util.Optional;

public class Main {
    interface Rule {
        Optional<String> check(String password);

        static Rule of(java.util.function.Predicate<String> ok, String message) {
            return p -> ok.test(p) ? Optional.empty() : Optional.of(message);
        }
    }

    record PasswordChecker(List<Rule> rules) {
        List<String> errors(String password) {
            return rules.stream().map(r -> r.check(password)).flatMap(Optional::stream).toList();
        }
    }

    public static void main(String[] args) {
        PasswordChecker checker = new PasswordChecker(List.of(
                Rule.of(p -> p.length() >= 8, "at least 8 characters"),
                Rule.of(p -> p.chars().anyMatch(Character::isDigit), "needs a digit"),
                Rule.of(p -> p.chars().anyMatch(Character::isUpperCase), "needs an upper case letter")));
        System.out.println(checker.errors("abc"));
        System.out.println(checker.errors("Abcdefg1"));
    }
}
```

</details>

### 13.3. Khó: Viết được test

Phương thức dưới không test được vì phụ thuộc vào giờ thật. Sửa theo nguyên tắc D để kiểm tra được cả buổi sáng lẫn buổi tối.

```java
class Greeter {
    String greet(String name) {
        int hour = java.time.LocalTime.now().getHour();
        return (hour < 12 ? "Good morning " : "Good evening ") + name;
    }
}
```

**Kết quả cần in ra** với đồng hồ giả lúc 8 giờ và 20 giờ:

```text
Good morning An
Good evening An
```

<details>
<summary><b>Gợi ý</b></summary>

`java.time` có sẵn lớp trừu tượng cho việc này: `Clock`. `Clock.fixed(...)` là đồng hồ đứng yên.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.Clock;
import java.time.Instant;
import java.time.LocalTime;
import java.time.ZoneOffset;

class Greeter {
    private final Clock clock;

    Greeter(Clock clock) {
        this.clock = clock;
    }

    String greet(String name) {
        return (LocalTime.now(clock).getHour() < 12 ? "Good morning " : "Good evening ") + name;
    }
}

public class Main {
    static Clock at(String time) {
        return Clock.fixed(Instant.parse("2026-01-01T" + time + ":00Z"), ZoneOffset.UTC);
    }

    public static void main(String[] args) {
        System.out.println(new Greeter(at("08:00")).greet("An"));
        System.out.println(new Greeter(at("20:00")).greet("An"));
    }
}
```

Chạy thật thì truyền `Clock.systemDefaultZone()`. Thời gian, số ngẫu nhiên, mạng, database: thứ gì không điều khiển được thì nhận từ bên ngoài.

</details>

---

## 14. Câu hỏi ôn tập

### S và O

<details>
<summary><b>Câu 1:</b> SOLID gồm năm nguyên tắc nào?</summary>

Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion.

</details>

<details>
<summary><b>Câu 2:</b> Mục đích chung của SOLID là gì?</summary>

Để sửa và mở rộng code mà ít làm hỏng chỗ khác. Không phải để code ngắn hơn hay chạy nhanh hơn.

</details>

<details>
<summary><b>Câu 3:</b> Single Responsibility nghĩa là gì?</summary>

Một lớp chỉ có một lý do để thay đổi. Hỏi "ai sẽ yêu cầu sửa lớp này?", ra nhiều người khác nhau là dấu hiệu nên tách.

</details>

<details>
<summary><b>Câu 4:</b> Một lớp có mười phương thức có vi phạm S không?</summary>

Chưa chắc. Nếu cả mười cùng phục vụ một việc và thay đổi vì cùng một lý do thì không sao.

</details>

<details>
<summary><b>Câu 5:</b> Dấu hiệu nào cho thấy lớp ôm quá nhiều việc?</summary>

Tên có chữ "And" hoặc "Manager", file rất dài, constructor nhận bảy tám đối tượng, sửa gì cũng phải mở nó.

</details>

<details>
<summary><b>Câu 6:</b> Open/Closed nghĩa là gì?</summary>

Mở để mở rộng, đóng để sửa đổi: thêm tính năng bằng cách viết lớp mới, không phải sửa code đang chạy tốt.

</details>

<details>
<summary><b>Câu 7:</b> Đạt Open/Closed thường bằng công cụ nào?</summary>

Interface và đa hình. Phần hay thay đổi được đẩy ra các lớp cài đặt.

</details>

<details>
<summary><b>Câu 8:</b> Chuỗi <code>if type.equals(...)</code> có luôn vi phạm O không?</summary>

Không. Chỉ đáng sửa khi danh sách loại được thêm thường xuyên. Hai nhánh ổn định thì để yên.

</details>

<details>
<summary><b>Câu 9:</b> Spring giúp O ở chỗ nào?</summary>

Khai báo `List<Discount>` trong constructor là Spring tự gom mọi bean cài đặt. Thêm bean mới, không sửa gì.

</details>

### L và I

<details>
<summary><b>Câu 10:</b> Liskov Substitution nói gì?</summary>

Đối tượng lớp con phải thay được cho lớp cha mà chương trình vẫn đúng.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao <code>Square extends Rectangle</code> là ví dụ vi phạm kinh điển?</summary>

`Rectangle` cho đổi rộng và cao độc lập. `Square` đổi cái này kéo theo cái kia, nên code dùng `Rectangle` tính sai.

</details>

<details>
<summary><b>Câu 12:</b> Quan hệ "là một" ngoài đời có đủ để kế thừa không?</summary>

Không. Phải xét hành vi: lớp con có giữ đúng mọi lời hứa của lớp cha không.

</details>

<details>
<summary><b>Câu 13:</b> Dấu hiệu vi phạm L khi đọc code?</summary>

Lớp con ném `UnsupportedOperationException`, để trống phương thức, hoặc bên ngoài phải `instanceof` để xử lý riêng.

</details>

<details>
<summary><b>Câu 14:</b> Sửa vi phạm L bằng cách nào?</summary>

Bỏ quan hệ cha con, cho cả hai cài đặt một interface chung nhỏ hơn, hoặc dùng composition.

</details>

<details>
<summary><b>Câu 15:</b> Interface Segregation nói gì?</summary>

Không ép lớp cài đặt những phương thức nó không cần. Nhiều interface nhỏ tốt hơn một cái to.

</details>

<details>
<summary><b>Câu 16:</b> I liên quan tới L thế nào?</summary>

Interface quá to buộc lớp cài đặt ném lỗi ở phương thức không làm được, và đó chính là vi phạm L.

</details>

<details>
<summary><b>Câu 17:</b> Một lớp cài đặt nhiều interface nhỏ có sao không?</summary>

Không sao, đó là cách làm đúng. Ai làm được nhiều việc thì ký nhiều hợp đồng.

</details>

### D

<details>
<summary><b>Câu 18:</b> Dependency Inversion nói gì?</summary>

Phần nghiệp vụ không phụ thuộc trực tiếp vào chi tiết kỹ thuật. Cả hai cùng phụ thuộc vào interface.

</details>

<details>
<summary><b>Câu 19:</b> "Đảo ngược" là đảo cái gì?</summary>

Chiều phụ thuộc. Trước là nghiệp vụ trỏ vào MySQL, sau là lớp MySQL phải làm theo interface của nghiệp vụ.

</details>

<details>
<summary><b>Câu 20:</b> Dependency Inversion khác Dependency Injection thế nào?</summary>

Inversion là nguyên tắc thiết kế. Injection là kỹ thuật đưa đối tượng vào từ bên ngoài, một cách để thực hiện nguyên tắc đó.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao <code>new GmailSender()</code> bên trong service gây khó khi kiểm thử?</summary>

Không tráo được bằng đồ giả, nên mỗi lần chạy test là gửi mail thật.

</details>

<details>
<summary><b>Câu 22:</b> Hàm phụ thuộc vào <code>LocalTime.now()</code> thì làm sao test?</summary>

Nhận `Clock` qua constructor. Khi test truyền `Clock.fixed`.

</details>

<details>
<summary><b>Câu 23:</b> Interface nên đặt tên theo gì?</summary>

Theo việc cần làm, như `OrderRepository`, `Notifier`. Đừng theo công nghệ.

</details>

### Vừa đủ

<details>
<summary><b>Câu 24:</b> DRY, KISS, YAGNI nghĩa là gì?</summary>

Đừng lặp lại kiến thức, giữ cho đơn giản, chưa cần thì đừng làm.

</details>

<details>
<summary><b>Câu 25:</b> Có nên tạo interface cho mọi lớp service không?</summary>

Không bắt buộc. Tạo khi có hơn một cách cài đặt hoặc cần tráo. Mockito tạo đồ giả từ lớp thường cũng được.

</details>

<details>
<summary><b>Câu 26:</b> Áp dụng SOLID quá tay thì hại gì?</summary>

Quá nhiều file và tầng gián tiếp, muốn hiểu một việc phải mở nhiều nơi.

</details>

<details>
<summary><b>Câu 27:</b> Khi nào nên tách, khi nào nên để yên?</summary>

Tách khi đã thấy đau: sửa đi sửa lại một chỗ, sửa chỗ này hỏng chỗ kia, không viết được test. Chưa đau thì để yên.

</details>

<details>
<summary><b>Câu 28:</b> Composition over inheritance là gì?</summary>

Ưu tiên chứa đối tượng khác thay vì kế thừa nó. Linh hoạt hơn và tránh được nhiều vi phạm L.

</details>

<details>
<summary><b>Câu 29:</b> <code>List.of(1).add(2)</code> ném lỗi có phải vi phạm L không?</summary>

Theo nghĩa chặt thì có. JDK chấp nhận đánh đổi này và ghi trong tài liệu là thao tác tùy chọn.

</details>

<details>
<summary><b>Câu 30:</b> Trả lời phỏng vấn về SOLID thế nào cho thuyết phục?</summary>

Nói ngắn định nghĩa, rồi kể một đoạn code của mình đã sửa theo nguyên tắc đó và lợi ích thấy được.

</details>

---

| [« Bài 14: Sao chép đối tượng](./14-object-copying.md) | [Về đầu trang](#bài-15-năm-nguyên-tắc-solid) | [Phần String: Làm quen với chuỗi »](../strings/01-string-basics.md) |
| :--- | :---: | ---: |
