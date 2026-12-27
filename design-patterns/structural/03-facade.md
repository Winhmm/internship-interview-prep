# Bài 3: Facade, một nút bấm giấu cả đống việc

> **Design Patterns · Nhóm cấu trúc (Structural) · Bài 3/4**
>
> Để đặt một đơn hàng, code phải kiểm kho, tính giá, trừ tiền, tạo vận đơn, gửi mail, và phải **đúng thứ tự**. Nếu nơi nào cần đặt hàng cũng tự gọi năm lớp đó thì sớm muộn có nơi quên một bước. **Facade** gom tất cả sau **một phương thức**: `placeOrder(...)`. Đây là pattern đơn giản nhất phần này, và lớp `@Service` bạn viết mỗi ngày trong Spring Boot rất hay chính là nó.

**Sau bài này bạn sẽ nắm được:**

- [x] Nhận ra dấu hiệu cần Facade
- [x] Viết được Facade cho một quy trình nhiều bước, có xử lý khi hỏng giữa chừng
- [x] Hiểu vì sao Facade **không cấm** người khác dùng thẳng các lớp phía sau
- [x] Tránh được cái bẫy "facade phình thành quái vật"
- [x] Phân biệt Facade với Adapter và Mediator

**Bản đồ bài học:**

```mermaid
mindmap
  root((Facade))
    Vấn đề
      Nhiều lớp
      Đúng thứ tự
      Chép nhiều nơi
    Cách viết
      Một lớp
      Vài phương thức
      Chứa các lớp con
    Khi hỏng giữa chừng
      Hoàn tác ngược
    Cẩn thận
      Lớp quái vật
      Nhét nghiệp vụ lạ
    Có sẵn
      Files readString
      JdbcClient
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nghĩ tới **tour trọn gói**. Bạn vẫn tự đặt vé, tự tìm khách sạn được. Chỉ là phần lớn người ta muốn gọi một số điện thoại rồi xong.
> 2. Khi dạy, cho học viên viết quy trình ở hai nơi trước, rồi yêu cầu thêm một bước. Ai cũng sẽ quên một nơi.
> 3. Đừng tìm điều gì cao siêu trong pattern này. Nó đơn giản thật. Cái khó là **giữ cho nó đừng phình to**.

> [!NOTE]
> **Kiến thức cần có trước:** [Đóng gói](../../java-core/oop/02-encapsulation.md), [Exception](../../java-core/exceptions/02-try-catch-finally.md). Đã học [ba lớp controller, service, repository](../../spring-boot/basics/08-layered-architecture.md) thì mục 6 sẽ rất quen.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ có phần kết quả đều đã được biên dịch và chạy thật bằng JDK 21, ví dụ có Spring thì chạy với Spring Framework 7 (muốn tự chạy thì dán vào một project Spring Boot).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bài toán: ai cũng phải biết cả năm lớp](#1-bài-toán-ai-cũng-phải-biết-cả-năm-lớp)
2. [Viết Facade](#2-viết-facade)
3. [Cấu trúc](#3-cấu-trúc)
4. [Hỏng giữa chừng thì sao?](#4-hỏng-giữa-chừng-thì-sao)
5. [Giữ cho Facade đừng phình to](#5-giữ-cho-facade-đừng-phình-to)
6. [Facade có sẵn quanh bạn](#6-facade-có-sẵn-quanh-bạn)
7. [Khi nào dùng, khi nào không?](#7-khi-nào-dùng-khi-nào-không)
8. [Phân biệt với pattern giống nó](#8-phân-biệt-với-pattern-giống-nó)
9. [Ví dụ tổng hợp: xuất video](#9-ví-dụ-tổng-hợp-xuất-video)
10. [Đoán pattern](#10-đoán-pattern)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn muốn đi Đà Lạt ba ngày. Tự làm thì phải: đặt xe khách, gọi khách sạn, thuê xe máy, mua vé tham quan. Còn phải đúng thứ tự: chưa biết ngày xe chạy thì chưa đặt phòng được. Đặt xong hết mà khách sạn báo hết phòng thì phải đi hủy vé xe.

Hoặc bạn gọi một công ty du lịch: *"Cho em tour Đà Lạt 3 ngày 2 đêm."* Hết. Họ lo tất cả, kể cả chuyện khách sạn hết phòng.

![Bên trái khách phải tự gọi bốn nơi, bên phải khách chỉ gọi công ty du lịch và công ty gọi bốn nơi giúp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/facade-story.png)

Hai điều đáng để ý:

- Công ty du lịch **không tự lái xe**, không tự mở khách sạn. Họ chỉ biết gọi ai, theo thứ tự nào.
- Bạn **vẫn được phép** tự gọi khách sạn, nếu muốn phòng nhìn ra hồ mà tour không có.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Facade** | Lớp có vài phương thức đơn giản, phía sau gọi nhiều lớp khác. Đọc là "phơ-sát", gốc tiếng Pháp, nghĩa là mặt tiền | Công ty du lịch |
| **Subsystem (hệ con)** | Nhóm lớp làm việc thật phía sau | Xe khách, khách sạn, vé |
| **Điều phối (orchestrate)** | Gọi đúng người, đúng lúc | Xếp lịch trình |
| **Bù trừ (compensate)** | Làm ngược lại bước đã xong khi bước sau hỏng | Hủy vé xe khi hết phòng |
| **God class (lớp quái vật)** | Lớp biết mọi thứ, làm mọi thứ | Một người ôm hết việc công ty |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết được một Facade |
| **Lần hai** | 4, 5, 7 | Xử lý được khi hỏng giữa chừng, không để Facade phình to |
| **Khi ôn phỏng vấn** | 6, 8 | Nhận ra Facade trong Java và Spring, phân biệt với pattern giống nó |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bài toán: ai cũng phải biết cả năm lớp

### 1.1. Năm lớp nhỏ, mỗi lớp một việc

```java
class Inventory {
    boolean reserve(String item) {
        System.out.println("  1. reserve " + item);
        return true;
    }
}

class Pricing {
    int priceOf(String item) {
        System.out.println("  2. price of " + item);
        return 120;
    }
}

class Payment {
    void charge(String customer, int amount) {
        System.out.println("  3. charge " + customer + " " + amount);
    }
}

class Shipping {
    String createLabel(String customer) {
        System.out.println("  4. create label for " + customer);
        return "SHIP-77";
    }
}

class Mail {
    void send(String customer, String text) {
        System.out.println("  5. mail " + customer + ": " + text);
    }
}

class WebPage {
    void onBuyClicked(String customer, String item) {               // phải biết cả năm lớp, và thứ tự
        Inventory inventory = new Inventory();
        if (!inventory.reserve(item)) {
            return;
        }
        int price = new Pricing().priceOf(item);
        new Payment().charge(customer, price);
        String label = new Shipping().createLabel(customer);
        new Mail().send(customer, "Your parcel is " + label);
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("web:");
        new WebPage().onBuyClicked("An", "teapot");
    }
}
```

**Kết quả:**

```text
web:
  1. reserve teapot
  2. price of teapot
  3. charge An 120
  4. create label for An
  5. mail An: Your parcel is SHIP-77
```

Các lớp nhỏ này được viết **tốt**. Mỗi lớp một việc. Vấn đề nằm ở `WebPage`.

### 1.2. Rồi có thêm app điện thoại, và tổng đài

Ba nơi cùng chép đoạn trên. Tháng sau có luật mới: phải **xuất hóa đơn** sau khi trừ tiền. Bạn sửa web, sửa app, quên tổng đài. Khách gọi điện đặt hàng không có hóa đơn suốt hai tháng.

| Dấu hiệu | Trong ví dụ |
| :--- | :--- |
| Một việc phải gọi nhiều lớp | 5 lớp |
| Thứ tự quan trọng, sai là hỏng | Trừ tiền trước khi giữ hàng thì sao? |
| Đoạn đó bị chép ở nhiều nơi | Web, app, tổng đài |
| Nơi gọi chỉ muốn **kết quả**, không quan tâm từng bước | "Mua cái ấm trà" |

---

## 2. Viết Facade

Lấy các bước đó, cho vào một lớp, đặt tên theo **điều người gọi muốn**. Bản dưới đã thêm bước xuất hóa đơn, và bỏ bước gửi mail cho ngắn:

```java
class Inventory {
    boolean reserve(String item) {
        return !item.equals("rare vase");
    }
}

class Pricing {
    int priceOf(String item) {
        return 120;
    }
}

class Payment {
    void charge(String customer, int amount) {
        System.out.println("  charge " + customer + " " + amount);
    }
}

class Invoice {
    void issue(String customer, int amount) {
        System.out.println("  invoice for " + customer);
    }
}

class Shipping {
    String createLabel(String customer) {
        return "SHIP-77";
    }
}

class OrderFacade {                                                // mặt tiền
    private final Inventory inventory;
    private final Pricing pricing;
    private final Payment payment;
    private final Invoice invoice;
    private final Shipping shipping;

    OrderFacade(Inventory inventory, Pricing pricing, Payment payment, Invoice invoice, Shipping shipping) {
        this.inventory = inventory;
        this.pricing = pricing;
        this.payment = payment;
        this.invoice = invoice;
        this.shipping = shipping;
    }

    String placeOrder(String customer, String item) {              // MỘT nút bấm
        if (!inventory.reserve(item)) {
            return "Sorry, " + item + " is sold out";
        }
        int price = pricing.priceOf(item);
        payment.charge(customer, price);
        invoice.issue(customer, price);                            // bước mới: thêm đúng một nơi
        return "Done, tracking " + shipping.createLabel(customer);
    }
}

public class Main {
    public static void main(String[] args) {
        OrderFacade orders = new OrderFacade(
                new Inventory(), new Pricing(), new Payment(), new Invoice(), new Shipping());

        System.out.println("web:   " + orders.placeOrder("An", "teapot"));          // mỗi nơi một dòng
        System.out.println("phone: " + orders.placeOrder("Binh", "teapot"));
        System.out.println("app:   " + orders.placeOrder("Chi", "rare vase"));
    }
}
```

**Kết quả:**

```text
  charge An 120
  invoice for An
web:   Done, tracking SHIP-77
  charge Binh 120
  invoice for Binh
phone: Done, tracking SHIP-77
app:   Sorry, rare vase is sold out
```

Nơi gọi từ chỗ phải biết năm lớp, giờ chỉ biết **một** lớp và **một** phương thức.

```mermaid
sequenceDiagram
    participant W as Web
    participant F as OrderFacade
    participant I as Inventory
    participant P as Payment
    participant V as Invoice
    participant S as Shipping
    W->>F: placeOrder("An", "teapot")
    F->>I: reserve
    I-->>F: true
    F->>P: charge
    F->>V: issue
    F->>S: createLabel
    S-->>F: "SHIP-77"
    F-->>W: "Done, tracking SHIP-77"
```

---

## 3. Cấu trúc

```mermaid
classDiagram
    direction TB
    class OrderFacade {
        +placeOrder(customer, item) String
    }
    WebPage --> OrderFacade
    MobileApp --> OrderFacade
    CallCenter --> OrderFacade
    OrderFacade --> Inventory
    OrderFacade --> Pricing
    OrderFacade --> Payment
    OrderFacade --> Invoice
    OrderFacade --> Shipping
```

Đếm mũi tên cho dễ thấy: ba nơi gọi, năm lớp phía sau.

- **Không có Facade:** 3 nhân 5 bằng **15** mũi tên.
- **Có Facade:** 3 cộng 5 bằng **8** mũi tên.

![Không có facade thì mười lăm đường nối chằng chịt, có facade thì chỉ còn tám đường gọn gàng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/facade-lines.png)

Hai điều hay bị hiểu nhầm:

1. **Facade không có interface bắt buộc nào.** Khác với Adapter, Decorator, Proxy, nó chỉ là một lớp bình thường. Vì vậy nhiều người viết Facade mà không biết.
2. **Facade không khóa cửa phía sau.** Trang quản lý kho vẫn gọi thẳng `Inventory` được. Facade là **lối đi tắt**, không phải lối đi duy nhất.

---

## 4. Hỏng giữa chừng thì sao?

### 4.1. Vấn đề

Giữ hàng xong, trừ tiền thì thẻ bị từ chối. Cái ấm trà vẫn đang bị **giữ**, không ai mua được nữa. Khi quy trình nằm ở ba nơi, mỗi nơi phải tự nhớ chuyện này. Khi nằm trong Facade, chỉ cần viết đúng **một lần**.

### 4.2. Làm ngược lại

Mỗi bước làm xong thì ghi vào sổ "cách làm ngược". Có lỗi thì lật sổ, làm từ cuối lên đầu:

```java
import java.util.ArrayDeque;
import java.util.Deque;

class Inventory {
    void reserve(String item) {
        System.out.println("  reserve " + item);
    }

    void release(String item) {
        System.out.println("  undo: release " + item);
    }
}

class Coupon {
    void use(String code) {
        System.out.println("  use coupon " + code);
    }

    void giveBack(String code) {
        System.out.println("  undo: give back coupon " + code);
    }
}

class Payment {
    void charge(String customer) {
        if (customer.equals("Binh")) {
            throw new IllegalStateException("card declined");
        }
        System.out.println("  charge " + customer);
    }
}

class OrderFacade {
    private final Inventory inventory = new Inventory();
    private final Coupon coupon = new Coupon();
    private final Payment payment = new Payment();

    boolean placeOrder(String customer, String item, String code) {
        Deque<Runnable> undo = new ArrayDeque<>();                  // cuốn sổ, dùng như ngăn xếp
        try {
            inventory.reserve(item);
            undo.push(() -> inventory.release(item));

            coupon.use(code);
            undo.push(() -> coupon.giveBack(code));

            payment.charge(customer);
            return true;
        } catch (IllegalStateException e) {
            System.out.println("  problem: " + e.getMessage());
            while (!undo.isEmpty()) {
                undo.pop().run();                                   // cái làm sau thì gỡ trước
            }
            return false;
        }
    }
}

public class Main {
    public static void main(String[] args) {
        OrderFacade orders = new OrderFacade();
        System.out.println("An:");
        System.out.println("  success = " + orders.placeOrder("An", "teapot", "TET10"));
        System.out.println("Binh:");
        System.out.println("  success = " + orders.placeOrder("Binh", "teapot", "TET10"));
    }
}
```

**Kết quả:**

```text
An:
  reserve teapot
  use coupon TET10
  charge An
  success = true
Binh:
  reserve teapot
  use coupon TET10
  problem: card declined
  undo: give back coupon TET10
  undo: release teapot
  success = false
```

### 4.3. Trong dự án Spring

Nếu mọi bước chỉ đụng tới **một database**, bạn không cần tự làm ngược. Đặt `@Transactional` lên `placeOrder`, có lỗi thì database tự trả mọi thứ về như cũ. Chỉ những bước ra **ngoài** database (trừ tiền ở ngân hàng, gửi mail) mới cần tự lo cách làm ngược.

> **Mẹo xếp thứ tự:** việc **khó làm ngược** nhất thì để cuối cùng. Mail đã gửi thì không lấy lại được, nên phải gửi sau khi chắc chắn mọi thứ đã xong.

---

## 5. Giữ cho Facade đừng phình to

Facade bắt đầu với một phương thức. Rồi ai cũng thấy tiện, thêm vào đó. Một năm sau:

```java
class ShopFacade {                          // 45 phương thức, chứa 23 lớp
    void placeOrder() { }
    void cancelOrder() { }
    void registerCustomer() { }
    void changePassword() { }
    void exportMonthlyReport() { }
    void uploadAvatar() { }
    // ...
}
```

Lúc này nó là một **lớp quái vật**: sửa gì cũng đụng vào nó, và ai cũng phải phụ thuộc vào nó.

| Quy tắc | Cụ thể |
| :--- | :--- |
| Một facade cho một **nhóm việc** | `OrderFacade`, `AccountFacade`, `ReportFacade` |
| Facade chỉ **gọi**, không tính toán | Công thức giảm giá nằm ở `Pricing`, không nằm trong facade |
| Đặt tên phương thức theo điều người dùng muốn | `placeOrder`, không phải `reserveAndChargeAndShip` |
| Constructor quá khoảng 6, 7 thứ | Dấu hiệu nên tách |

---

## 6. Facade có sẵn quanh bạn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Trong Java

Đọc hết một file chữ. Bên dưới là mở luồng byte, chuyển byte thành chữ, đọc từng khối, ghép lại, và đóng. Bạn chỉ gọi một dòng:

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    static String longWay(Path path) throws IOException {
        StringBuilder text = new StringBuilder();
        try (BufferedReader in = new BufferedReader(
                new InputStreamReader(Files.newInputStream(path), StandardCharsets.UTF_8))) {
            char[] buffer = new char[1024];
            int count;
            while ((count = in.read(buffer)) != -1) {
                text.append(buffer, 0, count);
            }
        }
        return text.toString();
    }

    public static void main(String[] args) throws IOException {
        Path path = Files.createTempFile("menu", ".txt");
        Files.writeString(path, "Phở bò: 40\n");
        System.out.println(longWay(path).equals(Files.readString(path)));      // một dòng, cùng kết quả
        Files.delete(path);
    }
}
```

**Kết quả:**

```text
true
```

Và đúng tinh thần Facade: `Files.newInputStream` vẫn còn đó cho ai cần đọc file 10 GB từng khối một.

### 6.2. Trong Spring

- **`JdbcClient`, `JdbcTemplate`**: giấu chuyện mở kết nối, tạo câu lệnh, duyệt kết quả, đóng kết nối, đổi exception ([bài JDBC của Spring](../../spring-boot/data/09-jdbc-client.md)).
- **`RestClient`**: giấu chuyện mở kết nối HTTP, ghi JSON, đọc JSON.
- **SLF4J** có chữ F là **Facade**: bạn gọi `log.info(...)`, còn phía sau là Logback hay Log4j thì tùy.
- **Lớp `@Service` của bạn**: controller chỉ gọi `orderService.placeOrder(...)`. Service gọi repository, gọi cổng thanh toán, gọi mail. Đó là Facade.

---

## 7. Khi nào dùng, khi nào không?

| Nên dùng | Không nên |
| :--- | :--- |
| Một việc phải gọi nhiều lớp theo thứ tự | Chỉ có một lớp phía sau: facade thành trạm chuyển thư vô ích |
| Nhiều nơi cùng cần quy trình đó | Mỗi nơi cần một quy trình khác nhau |
| Muốn che một thư viện to và khó dùng | Người dùng thật sự cần mọi tùy chọn của thư viện |
| Muốn chia hệ thống thành từng khối, mỗi khối một cửa | |

**Được gì:** nơi gọi đơn giản, quy trình ở một chỗ, đổi bên trong mà bên ngoài không hay.

**Mất gì:** facade che bớt lựa chọn; dễ phình to; thêm một lớp phải mở ra khi tìm lỗi.

---

## 8. Phân biệt với pattern giống nó

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| | Facade | Adapter | Mediator |
| :--- | :--- | :--- | :--- |
| Che bao nhiêu lớp? | **Nhiều** | Thường một | Nhiều |
| Interface | **Mới**, đơn giản hơn | Có sẵn, phải khớp theo | Mới |
| Mục đích | Dễ dùng | Dùng được | Các lớp khỏi nói chuyện trực tiếp với nhau |
| Các lớp phía sau có biết nó không? | **Không** | Không | **Có**, chúng gửi tin cho nó |
| Chiều đi | Một chiều: ngoài vào trong | Một chiều | Hai chiều |
| Ví như | Công ty du lịch | Cục chuyển phích cắm | Đài kiểm soát không lưu |

Câu phân biệt nhanh Facade với Adapter: *"Không có nó thì có dùng được không?"* Không có Adapter thì **không cắm vào được**. Không có Facade thì **vẫn dùng được, chỉ là cực**.

---

## 9. Ví dụ tổng hợp: xuất video

Phần mềm chỉnh sửa video có bộ thư viện rất chi tiết: đọc file, tách tiếng, nén hình, ghép lại. Người dùng bình thường chỉ muốn "xuất cho Facebook". Người dùng chuyên nghiệp thì muốn chỉnh từng thứ.

```java
import java.util.List;

record Clip(String name, int width, int seconds) {
}

class ClipReader {
    Clip read(String fileName) {
        if (!fileName.endsWith(".mov")) {
            throw new IllegalArgumentException("not a video: " + fileName);
        }
        return new Clip(fileName, 3840, 90);
    }
}

class Resizer {
    Clip resize(Clip clip, int width) {
        return width >= clip.width() ? clip : new Clip(clip.name(), width, clip.seconds());
    }
}

class Trimmer {
    Clip trim(Clip clip, int maxSeconds) {
        return new Clip(clip.name(), clip.width(), Math.min(clip.seconds(), maxSeconds));
    }
}

class Encoder {
    String encode(Clip clip, String format, int quality) {
        String base = clip.name().substring(0, clip.name().lastIndexOf('.'));
        return base + "." + format + " (" + clip.width() + "px, " + clip.seconds() + "s, quality " + quality + ")";
    }
}

class VideoExporter {                                              // facade: đặt tên theo ý người dùng
    private final ClipReader reader = new ClipReader();
    private final Resizer resizer = new Resizer();
    private final Trimmer trimmer = new Trimmer();
    private final Encoder encoder = new Encoder();

    String forFacebook(String fileName) {
        return export(fileName, 1080, 60, 80);
    }

    String forEmail(String fileName) {
        return export(fileName, 480, 30, 50);
    }

    private String export(String fileName, int width, int maxSeconds, int quality) {
        Clip clip = reader.read(fileName);
        clip = trimmer.trim(clip, maxSeconds);                     // cắt ngắn trước, đỡ công thu nhỏ phần bỏ đi
        clip = resizer.resize(clip, width);
        return encoder.encode(clip, "mp4", quality);
    }
}

public class Main {
    public static void main(String[] args) {
        VideoExporter exporter = new VideoExporter();
        for (String result : List.of(exporter.forFacebook("beach.mov"), exporter.forEmail("beach.mov"))) {
            System.out.println(result);
        }

        Clip clip = new ClipReader().read("beach.mov");            // dân chuyên: đi thẳng vào trong
        System.out.println(new Encoder().encode(clip, "webm", 100));
    }
}
```

**Kết quả:**

```text
beach.mp4 (1080px, 60s, quality 80)
beach.mp4 (480px, 30s, quality 50)
beach.webm (3840px, 90s, quality 100)
```

- Kiến thức "Facebook thì nên rộng 1080, tối đa 60 giây" nằm trong facade. Đó chính là **giá trị** của nó: không chỉ gom lời gọi, mà còn chọn giúp những con số hợp lý. (Các con số này chỉ để minh họa.)
- Dòng cuối: người cần nhiều hơn vẫn đi thẳng vào `Encoder` được, facade không cấm.

---

## 10. Đoán pattern

### 10.1. Nút nguồn máy tính

Bạn bấm một nút. Máy cấp điện cho bo mạch, kiểm tra RAM, đọc ổ cứng, nạp hệ điều hành. Là pattern nào?

<details>
<summary><b>Xem đáp án</b></summary>

**Facade.** Một thao tác đơn giản, phía sau là nhiều bộ phận làm việc theo thứ tự.

</details>

### 10.2. Lớp này có phải Facade không?

```java
class UserFacade {
    private final UserRepository repository = new UserRepository();

    User findById(long id) {
        return repository.findById(id);
    }

    void save(User user) {
        repository.save(user);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

Hình thức thì giống, nhưng **không có ích gì**: chỉ có một lớp phía sau, và mỗi phương thức chỉ chuyển thư. Không giấu được sự phức tạp nào. Xóa nó đi, gọi thẳng repository. Khi nào thật sự có nhiều bước thì hãy viết.

</details>

### 10.3. Thứ tự nào đúng?

Facade đăng ký tài khoản có ba bước: lưu vào database, gửi mail chào mừng, kiểm tra tên đã tồn tại chưa. Nên xếp thế nào?

<details>
<summary><b>Xem đáp án</b></summary>

**Kiểm tra tên, lưu database, gửi mail.** Kiểm tra trước để khỏi làm rồi phải bỏ. Gửi mail cuối cùng vì không làm ngược được: gửi trước mà lưu hỏng thì khách nhận thư chào mừng cho một tài khoản không tồn tại.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Một facade cho cả hệ thống | Lớp quái vật. Chia theo nhóm việc |
| 2 | Viết công thức nghiệp vụ trong facade | Khó dùng lại, khó test. Đưa về lớp chuyên trách |
| 3 | Facade chỉ bọc một lớp | Thêm tầng vô ích |
| 4 | Không nghĩ tới chuyện hỏng giữa chừng | Hàng bị giữ mãi, coupon mất oan |
| 5 | Gửi mail, trừ tiền ở những bước đầu | Khó làm ngược. Để sau cùng |
| 6 | Trả về đối tượng của hệ con: `StripeCharge placeOrder()` | Nơi gọi lại dính vào thứ đang cố che |
| 7 | Tự `new` các lớp con bên trong facade | Khó thay bằng đồ giả. Nhận qua constructor |
| 8 | Cấm hẳn việc dùng thẳng hệ con | Facade là lối tắt, không phải bức tường |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Facade** cho một lối vào đơn giản tới một nhóm lớp phức tạp.
> - **Dấu hiệu cần:** một việc phải gọi nhiều lớp, đúng thứ tự, ở nhiều nơi.
> - **Facade chỉ điều phối**, việc thật vẫn do các lớp phía sau làm.
> - **Hỏng giữa chừng** thì phải làm ngược các bước đã xong, từ cuối lên đầu. Việc khó làm ngược để cuối.
> - **Không cấm** gọi thẳng các lớp phía sau.
> - **Đừng để phình to:** mỗi nhóm việc một facade.
> - **Có sẵn:** `Files.readString`, `JdbcClient`, SLF4J, và lớp `@Service` của bạn.

**Trả lời phỏng vấn trong 30 giây:** *"Facade cung cấp một interface đơn giản cho một nhóm lớp phức tạp phía sau. Ví dụ đặt hàng cần giữ kho, trừ tiền, xuất hóa đơn, tạo vận đơn thì em gom vào một phương thức placeOrder, nơi gọi không cần biết các bước và thứ tự. Lớp service trong Spring thường đóng vai này. Cần chú ý xử lý khi hỏng giữa chừng và không để facade phình thành lớp làm mọi thứ. Nó khác Adapter ở chỗ Adapter làm cho khớp interface có sẵn, còn Facade tạo interface mới dễ dùng hơn."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Rạp phim tại nhà

Có `Light` (`dim()`), `Screen` (`down()`), `Speaker` (`volume(int)`), `Player` (`play(String)`). Viết `HomeTheater.watch(String movie)`.

<details>
<summary><b>Gợi ý</b></summary>

Nhận bốn thứ qua constructor. `watch` chỉ gọi lần lượt.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Light {
    void dim() {
        System.out.println("lights dim");
    }
}

class Screen {
    void down() {
        System.out.println("screen down");
    }
}

class Speaker {
    void volume(int level) {
        System.out.println("volume " + level);
    }
}

class Player {
    void play(String movie) {
        System.out.println("playing " + movie);
    }
}

class HomeTheater {
    private final Light light;
    private final Screen screen;
    private final Speaker speaker;
    private final Player player;

    HomeTheater(Light light, Screen screen, Speaker speaker, Player player) {
        this.light = light;
        this.screen = screen;
        this.speaker = speaker;
        this.player = player;
    }

    void watch(String movie) {
        light.dim();
        screen.down();
        speaker.volume(12);
        player.play(movie);
    }
}

public class Main {
    public static void main(String[] args) {
        new HomeTheater(new Light(), new Screen(), new Speaker(), new Player()).watch("Space Cats");
    }
}
```

**Kết quả:**

```text
lights dim
screen down
volume 12
playing Space Cats
```

</details>

### 13.2. Vừa: Đăng ký tài khoản

Viết `SignUpFacade.signUp(email, password)` trả về thông báo. Các bước: kiểm tra email đã có chưa, kiểm tra mật khẩu dài ít nhất 8 ký tự, lưu, gửi mail chào mừng. Gửi mail hỏng thì **vẫn** đăng ký thành công, chỉ ghi lại để gửi sau.

<details>
<summary><b>Gợi ý</b></summary>

Không phải bước nào hỏng cũng phải làm ngược. Bọc riêng bước gửi mail bằng `try catch`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

class UserStore {
    private final Map<String, String> users = new HashMap<>();

    boolean exists(String email) {
        return users.containsKey(email);
    }

    void save(String email, String password) {
        users.put(email, "hashed:" + password.hashCode());        // dự án thật: BCrypt
    }
}

class PasswordRule {
    boolean ok(String password) {
        return password.length() >= 8;
    }
}

class Mailer {
    void welcome(String email) {
        if (email.endsWith("@slow.vn")) {
            throw new IllegalStateException("mail server timeout");
        }
        System.out.println("  mail to " + email);
    }
}

class SignUpFacade {
    private final UserStore store;
    private final PasswordRule rule;
    private final Mailer mailer;
    final List<String> mailLater = new ArrayList<>();

    SignUpFacade(UserStore store, PasswordRule rule, Mailer mailer) {
        this.store = store;
        this.rule = rule;
        this.mailer = mailer;
    }

    String signUp(String email, String password) {
        if (store.exists(email)) {
            return "email already used";
        }
        if (!rule.ok(password)) {
            return "password too short";
        }
        store.save(email, password);
        try {
            mailer.welcome(email);
        } catch (IllegalStateException e) {                        // không quan trọng tới mức phải hủy
            mailLater.add(email);
        }
        return "welcome " + email;
    }
}

public class Main {
    public static void main(String[] args) {
        SignUpFacade facade = new SignUpFacade(new UserStore(), new PasswordRule(), new Mailer());
        System.out.println(facade.signUp("an@mail.vn", "12345678"));
        System.out.println(facade.signUp("an@mail.vn", "12345678"));
        System.out.println(facade.signUp("binh@mail.vn", "123"));
        System.out.println(facade.signUp("chi@slow.vn", "abcdefgh"));
        System.out.println("mail later: " + facade.mailLater);
    }
}
```

**Kết quả:**

```text
  mail to an@mail.vn
welcome an@mail.vn
email already used
password too short
welcome chi@slow.vn
mail later: [chi@slow.vn]
```

</details>

### 13.3. Khó: Khung hoàn tác dùng lại được

Viết lớp `Steps` để mọi facade dùng chung: `run(Runnable action, Runnable undo)` chạy một bước, `rollback()` làm ngược tất cả. Một bước làm ngược bị lỗi thì **vẫn phải làm tiếp** các bước còn lại.

<details>
<summary><b>Gợi ý</b></summary>

Bọc từng `undo.run()` trong `try catch` riêng. Chỉ `push` cách làm ngược **sau khi** bước đó chạy xong.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayDeque;
import java.util.Deque;

class Steps {
    private final Deque<Runnable> undos = new ArrayDeque<>();

    void run(Runnable action, Runnable undo) {
        action.run();                                             // hỏng ở đây thì chưa có gì để làm ngược
        undos.push(undo);
    }

    void rollback() {
        while (!undos.isEmpty()) {
            try {
                undos.pop().run();
            } catch (RuntimeException e) {
                System.out.println("  undo failed: " + e.getMessage() + " (continue)");
            }
        }
    }
}

public class Main {
    static Runnable say(String text) {
        return () -> System.out.println("  " + text);
    }

    static Runnable fail(String text) {
        return () -> {
            throw new IllegalStateException(text);
        };
    }

    public static void main(String[] args) {
        Steps steps = new Steps();
        try {
            steps.run(say("book bus"), say("cancel bus"));
            steps.run(say("book hotel"), fail("hotel phone is busy"));
            steps.run(say("rent motorbike"), say("return motorbike"));
            steps.run(fail("tickets sold out"), say("never happens"));
        } catch (IllegalStateException e) {
            System.out.println("  problem: " + e.getMessage());
            steps.rollback();
        }
    }
}
```

**Kết quả:**

```text
  book bus
  book hotel
  rent motorbike
  problem: tickets sold out
  return motorbike
  undo failed: hotel phone is busy (continue)
  cancel bus
```

Ý tưởng này trong hệ thống nhiều service có tên là **Saga**. Bước làm ngược bị lỗi trong thực tế phải được ghi lại để thử lại sau, vì phòng khách sạn vẫn đang bị giữ.

</details>

---

## 14. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Facade là gì?</summary>

Là lớp cung cấp một lối vào đơn giản cho một nhóm nhiều lớp phức tạp phía sau.

</details>

<details>
<summary><b>Câu 2:</b> Ví Facade với thứ gì ngoài đời?</summary>

Công ty du lịch: khách gọi một nơi, công ty lo gọi xe, khách sạn, vé theo đúng thứ tự.

</details>

<details>
<summary><b>Câu 3:</b> Dấu hiệu nào cho thấy cần Facade?</summary>

Một việc phải gọi nhiều lớp theo thứ tự, và đoạn đó bị chép ở nhiều nơi.

</details>

<details>
<summary><b>Câu 4:</b> Hệ con (subsystem) là gì?</summary>

Là nhóm lớp làm việc thật nằm sau Facade.

</details>

<details>
<summary><b>Câu 5:</b> Facade có tự làm việc của các lớp phía sau không?</summary>

Không. Nó chỉ gọi đúng lớp, đúng thứ tự, còn việc thật vẫn do các lớp đó làm.

</details>

<details>
<summary><b>Câu 6:</b> Có Facade rồi thì có được gọi thẳng lớp phía sau không?</summary>

Được. Facade là lối tắt cho phần đông, ai cần chi tiết hơn vẫn đi thẳng vào.

</details>

<details>
<summary><b>Câu 7:</b> 3 nơi gọi, 5 lớp phía sau: có và không có Facade thì bao nhiêu đường nối?</summary>

Không có là 15, có là 8.

</details>

### Cách viết

<details>
<summary><b>Câu 8:</b> Facade có bắt buộc phải cài đặt interface nào không?</summary>

Không. Nó là một lớp bình thường, nên nhiều người viết mà không biết đó là Facade.

</details>

<details>
<summary><b>Câu 9:</b> Nên đặt tên phương thức của Facade thế nào?</summary>

Theo điều người gọi muốn, như `placeOrder`, không theo các bước bên trong.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao nên nhận các lớp con qua constructor?</summary>

Để thay được bằng đồ giả khi test, và để việc lắp ráp nằm ở một nơi.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao Facade không nên trả về kiểu của hệ con?</summary>

Vì nơi gọi sẽ phụ thuộc vào đúng thứ mà Facade đang cố che.

</details>

<details>
<summary><b>Câu 12:</b> Công thức tính giá nên đặt ở Facade không?</summary>

Không. Đặt ở lớp chuyên về giá, Facade chỉ gọi nó.

</details>

### Hỏng giữa chừng

<details>
<summary><b>Câu 13:</b> Một bước ở giữa hỏng thì Facade nên làm gì?</summary>

Làm ngược những bước đã xong, theo thứ tự từ cuối lên đầu, rồi báo lỗi.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao phải làm ngược từ cuối lên đầu?</summary>

Vì bước sau thường dựa trên bước trước, nên cái làm sau phải gỡ trước.

</details>

<details>
<summary><b>Câu 15:</b> Cấu trúc dữ liệu nào hợp để nhớ các bước cần làm ngược?</summary>

Ngăn xếp, ví dụ `ArrayDeque`, vì lấy ra theo thứ tự ngược với lúc cho vào.

</details>

<details>
<summary><b>Câu 16:</b> Trong Spring khi nào không cần tự làm ngược?</summary>

Khi mọi bước chỉ đụng tới một database. Đặt `@Transactional` thì database tự trả về như cũ.

</details>

<details>
<summary><b>Câu 17:</b> Việc nào nên để ở bước cuối?</summary>

Việc không làm ngược được, như gửi mail.

</details>

<details>
<summary><b>Câu 18:</b> Gửi mail chào mừng bị lỗi thì có nên hủy đăng ký không?</summary>

Thường là không. Đó là việc phụ, nên ghi lại để gửi sau.

</details>

<details>
<summary><b>Câu 19:</b> Bước làm ngược bị lỗi thì sao?</summary>

Vẫn phải làm tiếp các bước còn lại, và ghi lại bước lỗi để xử lý sau.

</details>

### Có sẵn

<details>
<summary><b>Câu 20:</b> Vì sao <code>Files.readString</code> là ví dụ của Facade?</summary>

Nó giấu việc mở luồng, chuyển byte thành chữ, đọc từng khối và đóng luồng sau một lời gọi.

</details>

<details>
<summary><b>Câu 21:</b> Chữ F trong SLF4J nghĩa là gì?</summary>

Là Facade: một mặt tiền chung cho việc ghi log, phía sau là Logback hoặc Log4j.

</details>

<details>
<summary><b>Câu 22:</b> <code>JdbcClient</code> che giấu những gì?</summary>

Việc lấy kết nối, tạo câu lệnh, duyệt kết quả, đóng tài nguyên và đổi exception.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao nói lớp <code>@Service</code> thường là Facade?</summary>

Controller chỉ gọi một phương thức, còn service gọi repository, thanh toán, mail phía sau.

</details>

### So sánh và đánh giá

<details>
<summary><b>Câu 24:</b> Facade khác Adapter ở điểm nào?</summary>

Facade tạo interface mới đơn giản hơn cho nhiều lớp. Adapter làm một lớp khớp với interface đã có.

</details>

<details>
<summary><b>Câu 25:</b> Câu hỏi nào giúp phân biệt nhanh Facade với Adapter?</summary>

Không có nó thì có dùng được không. Thiếu Adapter thì không dùng được, thiếu Facade thì vẫn dùng được nhưng cực.

</details>

<details>
<summary><b>Câu 26:</b> Facade khác Mediator ở điểm nào?</summary>

Các lớp sau Facade không biết nó tồn tại. Các lớp quanh Mediator thì biết và gửi tin qua nó.

</details>

<details>
<summary><b>Câu 27:</b> God class là gì, liên quan gì tới Facade?</summary>

Là lớp làm mọi thứ. Facade dễ thành như vậy nếu cứ thêm phương thức vào mà không tách.

</details>

<details>
<summary><b>Câu 28:</b> Làm sao để Facade không phình to?</summary>

Mỗi nhóm việc một Facade, không viết nghiệp vụ trong đó, và tách khi constructor cần quá nhiều thứ.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào Facade là thừa?</summary>

Khi phía sau chỉ có một lớp và mỗi phương thức chỉ chuyển tiếp lời gọi.

</details>

<details>
<summary><b>Câu 30:</b> Lợi ích lớn nhất của Facade là gì?</summary>

Quy trình nằm ở một nơi, nên thêm bước mới chỉ sửa một chỗ và nơi gọi không phải biết chi tiết.

</details>

---

| [« Bài 2: Decorator](./02-decorator.md) | [Về đầu trang](#bài-3-facade-một-nút-bấm-giấu-cả-đống-việc) | [Bài 4: Proxy »](./04-proxy.md) |
| :--- | :---: | ---: |
