# Bài 3: Để Spring lắp ráp giúp bạn (IoC, DI and Beans)

> **Spring Boot · Căn bản · Bài 3/15**
>
> Ở bài 1, bạn chưa từng viết `new HelloController()`, vậy mà nó vẫn chạy. Ai đã tạo ra nó? Câu trả lời là **trái tim của Spring**. Đây cũng là câu hỏi phỏng vấn gần như chắc chắn gặp. Bài này đi chậm: từ Java thuần, tới tự viết một "Spring tí hon" 20 dòng, rồi mới tới Spring thật.

**Sau bài này bạn sẽ nắm được:**

- [x] Chỉ ra vì sao `new` khắp nơi làm code khó sửa
- [x] Giải thích DI, IoC, Bean bằng lời của chính bạn
- [x] Dùng `@Component`, `@Service`, `@Bean` và inject qua constructor
- [x] Tự sửa ba lỗi kinh điển: thiếu bean, thừa bean, phụ thuộc vòng tròn
- [x] Biết vì sao không được để dữ liệu riêng của khách trong một bean

**Bản đồ bài học:**

```mermaid
mindmap
  root((IoC và DI))
    Vấn đề
      new khắp nơi
      Khó thay
      Khó kiểm thử
    Ý tưởng
      Đưa từ ngoài vào
      Container lắp ráp
    Trong Spring
      Component
      Bean
      Constructor
    Rắc rối
      Thiếu bean
      Hai bean
      Vòng tròn
    Vòng đời
      Singleton
      Prototype
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đừng bỏ qua mục 1 và 2 dù chưa có Spring. Hiểu được **nỗi khổ** thì mới thấy Spring đáng giá.
> 2. Khi dạy, dùng ổ cắm điện: cái đèn không tự phát điện, nó chỉ có **phích cắm**. Ai cấp điện cũng được.
> 3. Mỗi khi thấy chữ `new` trong một class, hãy hỏi: "class này có nên **tự tạo** thứ đó không, hay nên **được đưa cho**?"

> [!NOTE]
> **Kiến thức cần có trước:** `interface`, đa hình, constructor ([phần OOP, bài Interface](../../java-core/oop/08-interface.md)). Đã tạo được project ở [bài 1](./01-overview.md).
>
> **Cách thử code:** trong project `demo`, tạo package `com.example.lab` (**ngoài** package `com.example.demo`, để không lẫn với ứng dụng web), chép các class vào rồi chạy hàm `main` của class `Lab`.
>
> **Về kết quả trong bài:** mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Rắc rối của chữ new](#1-rắc-rối-của-chữ-new)
2. [DI bằng tay](#2-di-bằng-tay)
3. [Tự viết một Spring tí hon](#3-tự-viết-một-spring-tí-hon)
4. [Spring thật](#4-spring-thật)
5. [Ba cách inject](#5-ba-cách-inject)
6. [Các nhãn: @Component và anh em](#6-các-nhãn-component-và-anh-em)
7. [Ba lỗi kinh điển](#7-ba-lỗi-kinh-điển)
8. [Tạo bean bằng @Bean](#8-tạo-bean-bằng-bean)
9. [Một bean, dùng chung cho tất cả](#9-một-bean-dùng-chung-cho-tất-cả)
10. [Trong Spring Boot thì sao?](#10-trong-spring-boot-thì-sao)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán của An thuê một đầu bếp rất giỏi nhưng có tật lạ: muốn nấu gì, anh **tự đi trồng**. Cần sữa thì nuôi bò, cần cà phê thì lên rẫy. Hôm An bảo đổi sang sữa yến mạch, anh phải bán con bò và học trồng yến mạch từ đầu.

An đổi quy định: đầu bếp chỉ việc **ghi ra cần gì**: "tôi cần sữa, tôi cần cà phê". Có một **quản lý kho** lo mua và đặt sẵn lên bàn. Hôm nào đổi loại sữa, An chỉ báo quản lý kho. Đầu bếp vẫn nấu y như cũ, không cần biết sữa từ đâu ra.

![Đầu bếp tự nuôi bò trồng cà phê, so với đầu bếp ghi giấy cần gì rồi quản lý kho mang tới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/03-story.png)

Đầu bếp là **class của bạn**. Sữa và cà phê là **các object nó cần dùng**. Quản lý kho là **Spring**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Dependency (phụ thuộc)** | Object mà class của bạn cần để làm việc | Sữa, cà phê |
| **DI (Dependency Injection)** | Đưa phụ thuộc **từ ngoài vào**, thay vì tự tạo | Mang nguyên liệu tới tận bàn |
| **IoC (Inversion of Control)** | Đảo quyền: không tự lo nữa, để người khác lo | Giao việc mua sắm cho quản lý kho |
| **Container** | Phần của Spring chuyên tạo và lắp ráp object | Quản lý kho |
| **Bean** | Object do Spring tạo và quản lý | Món đồ có trong sổ kho |
| **Inject (tiêm)** | Hành động đưa phụ thuộc vào | Đặt hộp sữa lên bàn bếp |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4, 5, 6 | Hiểu DI, dùng được `@Component`, `@Service` và constructor |
| **Lần hai** | 7, 8, 9, 10 | Tự sửa lỗi thiếu bean, thừa bean, dùng `@Bean`, tránh bẫy singleton |
| **Khi ôn phỏng vấn** | 3 | Giải thích được bên trong container làm gì |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Rắc rối của chữ new

### 1.1. Đoạn code trông rất bình thường

Cửa hàng gửi email cho khách sau khi đặt hàng:

```java
public class EmailSender {
    public void send(String to, String text) {
        System.out.println("[EMAIL] to " + to + ": " + text);
    }
}
```

```java
public class OrderService {
    private EmailSender sender = new EmailSender();      // tự tạo thứ mình cần

    public void placeOrder(String customer) {
        System.out.println("Order saved for " + customer);
        sender.send(customer, "Your order is confirmed");
    }
}
```

**Kết quả:**

```text
Order saved for An
[EMAIL] to An: Your order is confirmed
```

Chạy tốt. Rồi ba yêu cầu ập tới:

1. **"Đổi sang gửi SMS."** Phải mở `OrderService` ra sửa, dù việc đặt hàng không đổi gì.
2. **"Khách trong nước gửi SMS, khách nước ngoài gửi email."** Lại sửa `OrderService`.
3. **"Viết test cho phần đặt hàng."** Mỗi lần chạy test là một email thật bay tới khách.

### 1.2. Gốc của vấn đề

![OrderService tự tạo EmailSender nên dính chặt vào nó, muốn đổi phải mở OrderService ra sửa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/03-tight-coupling.png)

`OrderService` đang làm **hai** việc: đặt hàng, và quyết định *dùng cái gì để gửi tin, tạo nó ra sao*. Chữ `new` đã hàn chết hai class vào nhau. Người ta gọi là **phụ thuộc chặt** (tight coupling).

---

## 2. DI bằng tay

### 2.1. Hai bước sửa

**Bước 1:** nói ra mình cần **gì**, không nói cần **ai**. Tạo một interface:

```java
public interface MessageSender {
    void send(String to, String text);
}
```

```java
public class EmailSender implements MessageSender {
    public void send(String to, String text) {
        System.out.println("[EMAIL] to " + to + ": " + text);
    }
}
```

```java
public class SmsSender implements MessageSender {
    public void send(String to, String text) {
        System.out.println("[SMS] to " + to + ": " + text);
    }
}
```

**Bước 2:** không tự tạo nữa, mà **nhận qua constructor**:

```java
public class OrderService {
    private final MessageSender sender;

    public OrderService(MessageSender sender) {          // ai tạo tôi thì đưa cho tôi
        this.sender = sender;
    }

    public void placeOrder(String customer) {
        System.out.println("Order saved for " + customer);
        sender.send(customer, "Your order is confirmed");
    }
}
```

Giờ người gọi quyết định dùng cái nào:

```java
public class Lab {
    public static void main(String[] args) {
        OrderService byEmail = new OrderService(new EmailSender());
        byEmail.placeOrder("An");

        OrderService bySms = new OrderService(new SmsSender());
        bySms.placeOrder("Binh");
    }
}
```

**Kết quả:**

```text
Order saved for An
[EMAIL] to An: Your order is confirmed
Order saved for Binh
[SMS] to Binh: Your order is confirmed
```

Đổi cách gửi mà **không sửa một chữ nào** trong `OrderService`. Đó chính là **Dependency Injection**: phụ thuộc được *đưa từ ngoài vào*.

![OrderService chỉ biết interface MessageSender, cắm EmailSender hay SmsSender vào đều chạy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/03-loose-coupling.png)

> [!IMPORTANT]
> **DI không phải là của riêng Spring.** Nó chỉ là một cách viết code: nhận thứ mình cần qua constructor. Spring chỉ giúp làm việc đó **tự động**.

### 2.2. Kiểm thử dễ hẳn

Khi test, đưa vào một "người gửi giả", chỉ ghi nhớ chứ không gửi thật:

```java
import java.util.ArrayList;
import java.util.List;

public class TestLab {
    static class FakeSender implements MessageSender {
        List<String> sent = new ArrayList<>();
        public void send(String to, String text) { sent.add(to); }
    }

    public static void main(String[] args) {
        FakeSender fake = new FakeSender();
        new OrderService(fake).placeOrder("Chi");
        System.out.println("sent to: " + fake.sent);
    }
}
```

**Kết quả:**

```text
Order saved for Chi
sent to: [Chi]
```

Không có email nào bay đi, mà vẫn kiểm tra được là đã gửi đúng người.

### 2.3. Nhưng ai sẽ lắp ráp?

Ứng dụng thật có hàng trăm class. Muốn có một `OrderController` thì cần `OrderService`, muốn có `OrderService` thì cần `MessageSender` và `OrderRepository`, muốn có `OrderRepository` thì cần `DataSource`...

```java
new OrderController(new OrderService(new EmailSender(new MailConfig(...)), new OrderRepository(new DataSource(...))));
```

Viết tay thế này rất mệt và rất dễ sai. Cần một **quản lý kho**.

---

## 3. Tự viết một Spring tí hon

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Container nghe bí ẩn, nhưng ý tưởng rất đơn giản: **muốn tạo một object thì nhìn constructor của nó xem cần gì, tạo những thứ đó trước, rồi đưa vào**. Khoảng 20 dòng Java là làm được:

```java
import java.lang.reflect.Constructor;
import java.util.HashMap;
import java.util.Map;

public class MiniContainer {
    private final Map<Class<?>, Object> beans = new HashMap<>();          // sổ kho
    private final Class<?>[] known;                                       // các class được quản lý

    public MiniContainer(Class<?>... known) { this.known = known; }

    public <T> T get(Class<T> wanted) throws Exception {
        for (Class<?> type : known) {
            if (!wanted.isAssignableFrom(type)) continue;                 // tìm class phù hợp
            if (!beans.containsKey(type)) {                               // chưa có trong kho thì tạo
                Constructor<?> constructor = type.getConstructors()[0];
                Object[] args = new Object[constructor.getParameterCount()];
                for (int i = 0; i < args.length; i++)
                    args[i] = get(constructor.getParameterTypes()[i]);    // cần gì thì đi lấy cái đó trước
                System.out.println("creating " + type.getSimpleName());
                beans.put(type, constructor.newInstance(args));
            }
            return wanted.cast(beans.get(type));
        }
        throw new IllegalStateException("No bean of type " + wanted.getSimpleName());
    }

    public static void main(String[] args) throws Exception {
        MiniContainer container = new MiniContainer(OrderService.class, EmailSender.class);
        container.get(OrderService.class).placeOrder("An");
        System.out.println(container.get(OrderService.class) == container.get(OrderService.class));
    }
}
```

**Kết quả:**

```text
creating EmailSender
creating OrderService
Order saved for An
[EMAIL] to An: Your order is confirmed
true
```

![Container nhìn constructor của OrderService thấy cần MessageSender, tạo EmailSender trước rồi mới tạo OrderService](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/03-container.png)

Đọc kết quả:

- Bạn chỉ xin `OrderService`, container **tự biết** phải tạo `EmailSender` trước.
- Dòng `true`: xin hai lần vẫn là **cùng một** object. Container giữ lại trong kho để dùng chung.

Spring thật cũng làm đúng hai việc này, cộng thêm rất nhiều tiện ích.

---

## 4. Spring thật

### 4.1. Dán nhãn

Cùng các class ở mục 2, giờ chỉ cần dán nhãn `@Component` để Spring biết mà quản lý:

```java
package com.example.lab;

public interface MessageSender {
    void send(String to, String text);
}
```

```java
package com.example.lab;

import org.springframework.stereotype.Component;

@Component
public class EmailSender implements MessageSender {
    public void send(String to, String text) {
        System.out.println("[EMAIL] to " + to + ": " + text);
    }
}
```

```java
package com.example.lab;

import org.springframework.stereotype.Component;

@Component
public class OrderService {
    private final MessageSender sender;

    public OrderService(MessageSender sender) {
        this.sender = sender;
    }

    public void placeOrder(String customer) {
        System.out.println("Order saved for " + customer);
        sender.send(customer, "Your order is confirmed");
    }
}
```

Để ý ba điều:

- Interface `MessageSender` **không** dán nhãn. Spring chỉ tạo được object từ class thật.
- Không có chữ `new` nào trong `OrderService`. Nó chỉ nói "tôi cần một `MessageSender`" qua constructor.
- Không có dòng nào nói "đưa `EmailSender` cho `OrderService`". Spring tự ghép: nhìn kiểu của tham số, tìm bean nào cài đặt kiểu đó.

### 4.2. Mở kho ra lấy

```java
package com.example.lab;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Lab {
    public static void main(String[] args) {
        // mở container, quét package com.example.lab để tìm các class có nhãn
        AnnotationConfigApplicationContext context =
                new AnnotationConfigApplicationContext("com.example.lab");

        OrderService service = context.getBean(OrderService.class);
        service.placeOrder("An");

        context.close();
    }
}
```

**Kết quả:**

```text
Order saved for An
[EMAIL] to An: Your order is confirmed
```

Không có `new OrderService`, không có `new EmailSender`. Spring đã:

```mermaid
flowchart LR
    A["Quét package"] --> B["Thấy EmailSender<br/>và OrderService<br/>có @Component"]
    B --> C["Nhìn constructor:<br/>OrderService cần<br/>một MessageSender"]
    C --> D["Tạo EmailSender"]
    D --> E["Tạo OrderService,<br/>đưa EmailSender vào"]
```

- `ApplicationContext` là tên của **container** trong Spring.
- Mỗi object trong đó gọi là một **bean**.
- Bạn không điều khiển việc tạo object nữa, mà **giao quyền** đó cho Spring. Đảo ngược quyền điều khiển như vậy gọi là **IoC**.

> **Phân biệt cho khỏi nhầm:** **IoC** là ý tưởng "để người khác lo". **DI** là cách làm cụ thể: đưa phụ thuộc vào qua constructor. **Container** là người thực hiện.

---

## 5. Ba cách inject

| Cách | Trông thế nào | Nên dùng? |
| :--- | :--- | :--- |
| **Constructor** | Nhận qua constructor | **Luôn ưu tiên** |
| Setter | `@Autowired` trên phương thức `setX` | Khi phụ thuộc là tùy chọn |
| Field | `@Autowired` thẳng trên thuộc tính | **Tránh**, dù rất hay gặp trên mạng |

`@Autowired` nghĩa là "Spring, đưa cái này cho tôi". Class chỉ có **một** constructor thì **không cần** viết nó.

**Vì sao field injection ngắn gọn mà lại nên tránh?**

```java
@Component
public class OrderService {
    @Autowired
    private MessageSender sender;       // ngắn, nhưng...
}
```

Thử tạo object này bằng tay, như khi viết test:

```java
new OrderService().placeOrder("An");
```

**Kết quả:**

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "com.example.lab.MessageSender.send(String, String)" because "this.sender" is null
```

Java vẫn cho tạo một object **thiếu bộ phận**, và nó nổ lúc đang chạy. Với constructor thì `new OrderService()` còn **không biên dịch được**. Constructor còn cho phép dùng `final`, và một constructor dài 8 tham số sẽ tự tố cáo rằng class đang ôm quá nhiều việc.

---

## 6. Các nhãn: @Component và anh em

| Nhãn | Dán lên class | Vai trò |
| :--- | :--- | :--- |
| `@Component` | Bất kỳ | Nhãn chung |
| `@Controller`, `@RestController` | Nhận yêu cầu từ web | Tiếp tân |
| `@Service` | Xử lý nghiệp vụ | Đầu bếp |
| `@Repository` | Đọc, ghi database | Thủ kho |
| `@Configuration` | Chứa cấu hình | Bản vẽ của quán |

![Controller gọi Service, Service gọi Repository, mỗi lớp một việc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/03-layers.png)

Bốn nhãn dưới thực chất cũng là `@Component`, chỉ thêm ý nghĩa cho người đọc (và `@Repository`, `@RestController` có thêm vài tiện ích). Dùng đúng nhãn thì nhìn vào là biết class làm gì.

**Cái gì nên là bean?** Class **làm việc**: service, repository, controller, bộ gửi email. **Cái gì không nên?** Class **chứa dữ liệu**: `Book`, `Order`, `User`. Mỗi cuốn sách là một object riêng, cứ `new Book(...)` như bình thường.

---

## 7. Ba lỗi kinh điển

### 7.1. Thiếu bean

Xóa nhãn `@Component` của `EmailSender` rồi chạy lại:

**Kết quả:**

```text
UnsatisfiedDependencyException: Error creating bean with name 'orderService' ...: Unsatisfied dependency
expressed through constructor parameter 0: No qualifying bean of type 'com.example.lab.MessageSender' available: ...
```

(Dấu `...` là phần được lược bớt. Thông báo gốc rất dài, chỗ cần đọc nằm ở **cuối câu**.)

*Không có bean nào thuộc kiểu `MessageSender`.* Trong Spring Boot, khung `APPLICATION FAILED TO START` ghi dễ hiểu hơn, dạng: *"Parameter 0 of constructor in ...OrderService required a bean of type '...MessageSender' that could not be found."*

**Kiểm tra theo thứ tự:** có quên dán nhãn không, class có nằm trong package được quét không ([bài 1, mục 7.2](./01-overview.md#72-bẫy-package)), có lỡ dán nhãn lên interface thay vì class không.

### 7.2. Thừa bean

Dán `@Component` cho **cả hai** `EmailSender` và `SmsSender`:

**Kết quả:**

```text
UnsatisfiedDependencyException: Error creating bean with name 'orderService' ...: No qualifying bean of type
'com.example.lab.MessageSender' available: expected single matching bean but found 2: emailSender,smsSender
```

*Cần một mà tìm thấy hai: `emailSender`, `smsSender`.* Spring không đoán bừa, nó hỏi lại bạn. Hai cách trả lời:

**Cách 1: `@Primary`**, chọn một cái làm mặc định cho cả ứng dụng.

```java
@Component
@Primary
public class EmailSender implements MessageSender { ... }
```

**Cách 2: `@Qualifier`**, chỉ đích danh ở nơi cần dùng.

```java
public OrderService(@Qualifier("smsSender") MessageSender sender) {
    this.sender = sender;
}
```

Tên bean mặc định là tên class với **chữ cái đầu viết thường**: `SmsSender` thành `smsSender`. Chạy với cách 2:

**Kết quả:**

```text
Order saved for An
[SMS] to An: Your order is confirmed
```

**Cần dùng cả hai?** Xin một danh sách, Spring đưa tất cả:

```java
public OrderService(List<MessageSender> senders) { ... }
```

**Kết quả:**

```text
[EMAIL] to An: Your order is confirmed
[SMS] to An: Your order is confirmed
```

### 7.3. Vòng tròn

`OrderService` cần `PaymentService`, mà `PaymentService` lại cần `OrderService`:

**Kết quả:**

```text
UnsatisfiedDependencyException: Error creating bean with name 'orderService' ...: Error creating bean with name
'paymentService' ...: Error creating bean with name 'orderService': Requested bean is currently in creation:
Is there an unresolvable circular reference or an asynchronous initialization dependency?
```

![OrderService chờ PaymentService, PaymentService chờ OrderService, không ai được tạo trước](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/03-circular.png)

Muốn tạo A phải có B, muốn tạo B phải có A. Không ai được tạo trước. Đây là dấu hiệu **thiết kế có vấn đề**: thường hai class đang ôm lẫn việc của nhau. Hãy tách phần chung ra một class thứ ba, để cả hai cùng dùng class đó.

> Trên mạng hay mách bật `spring.main.allow-circular-references=true` hoặc thêm `@Lazy`. Cách đó chỉ giấu bệnh đi, đừng dùng khi mới học.

---

## 8. Tạo bean bằng @Bean

Muốn một class **không phải của bạn** thành bean, ví dụ class trong thư viện? Bạn không mở nó ra để dán nhãn được. Khi đó viết một phương thức có `@Bean` trong class cấu hình:

```java
package com.example.lab;

import java.time.format.DateTimeFormatter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AppConfig {

    @Bean
    public DateTimeFormatter dateFormat() {              // tên bean là "dateFormat"
        return DateTimeFormatter.ofPattern("dd/MM/yyyy");
    }
}
```

```java
package com.example.lab;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import org.springframework.stereotype.Component;

@Component
public class Receipt {
    private final DateTimeFormatter dateFormat;

    public Receipt(DateTimeFormatter dateFormat) {
        this.dateFormat = dateFormat;
    }

    public String print(LocalDate day) {
        return "Receipt date: " + dateFormat.format(day);
    }
}
```

`DateTimeFormatter` là class có sẵn của Java, bạn không thể mở nó ra để dán `@Component`. Nhờ `@Bean`, Spring vẫn đưa được nó vào constructor của `Receipt`. Gọi `print(LocalDate.of(2026, 11, 20))` trên bean `Receipt`:

**Kết quả:**

```text
Receipt date: 20/11/2026
```

> [!NOTE]
> Object tạo bằng `@Bean` cũng dùng chung cho cả ứng dụng, nên hãy chọn loại **an toàn khi nhiều người dùng cùng lúc**. `DateTimeFormatter` an toàn. `SimpleDateFormat` và `NumberFormat` thì **không**, đừng biến chúng thành bean dùng chung. Vì sao dùng chung lại nguy hiểm, mục 9 sẽ nói kỹ.

| | `@Component` | `@Bean` |
| :--- | :--- | :--- |
| Dán lên | Class | Phương thức trong class `@Configuration` |
| Dùng cho | Class **của bạn** | Class của **thư viện**, hoặc khi việc tạo cần nhiều bước |
| Ai viết `new` | Spring | Bạn, bên trong phương thức |

---

## 9. Một bean, dùng chung cho tất cả

### 9.1. Singleton

Mặc định, mỗi bean chỉ có **một object duy nhất**, dùng chung cho cả ứng dụng. Kiểu này gọi là **singleton**. Hợp lý thôi: một ngàn khách cũng chỉ cần một `OrderService`.

Nhưng dùng chung thì có một cái bẫy. Class này lưu tên khách vào thuộc tính:

```java
package com.example.lab;

import org.springframework.stereotype.Component;

@Component
public class CartService {
    private String customer;                 // SAI: dữ liệu riêng của từng khách

    public void login(String customer) {
        this.customer = customer;
    }

    public String checkout() {
        return "Bill for " + customer;
    }
}
```

```java
package com.example.lab;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Lab {
    public static void main(String[] args) {
        AnnotationConfigApplicationContext context =
                new AnnotationConfigApplicationContext("com.example.lab");
        CartService forAn = context.getBean(CartService.class);
        CartService forBinh = context.getBean(CartService.class);

        forAn.login("An");
        forBinh.login("Binh");
        System.out.println("An sees: " + forAn.checkout());
        System.out.println("Same object? " + (forAn == forBinh));
    }
}
```

**Kết quả:**

```text
An sees: Bill for Binh
Same object? true
```

![An và Bình cùng dùng một CartService, Bình đăng nhập sau ghi đè tên nên An thấy hóa đơn của Bình](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/03-singleton-trap.png)

An thấy hóa đơn của Bình! Trên máy bạn, chạy một mình thì không bao giờ thấy lỗi này. Lên máy chủ thật, hai người vào cùng lúc là lộ thông tin.

> [!CAUTION]
> **Quy tắc:** bean không được giữ dữ liệu riêng của từng yêu cầu trong thuộc tính. Dữ liệu đó truyền qua **tham số**, hoặc lưu trong **database**. Thuộc tính của bean chỉ nên là các bean khác và cấu hình, tất cả để `final`.

### 9.2. Các phạm vi khác

| Phạm vi | Bao nhiêu object | Khai báo |
| :--- | :--- | :--- |
| `singleton` | Một cho cả ứng dụng | Mặc định |
| `prototype` | Mỗi lần xin là một cái mới | `@Scope("prototype")` |
| `request` | Mỗi yêu cầu web một cái | `@RequestScope` |
| `session` | Mỗi phiên đăng nhập một cái | `@SessionScope` |

Người mới gần như chỉ dùng `singleton`.

---

## 10. Trong Spring Boot thì sao?

Trong ứng dụng Spring Boot, bạn **không** phải tự mở `ApplicationContext`, cũng gần như không bao giờ gọi `getBean`. `SpringApplication.run` đã mở container và quét package giúp bạn. Bạn chỉ dán nhãn và khai báo constructor:

```java
@Service
public class GreetingService {
    public String greet(String name) {
        return "Chào " + name + "!";
    }
}
```

```java
@RestController
public class GreetingController {
    private final GreetingService greetingService;

    public GreetingController(GreetingService greetingService) {
        this.greetingService = greetingService;
    }

    @GetMapping("/greet")
    public String greet(@RequestParam String name) {
        return greetingService.greet(name);
    }
}
```

Controller chỉ nhận yêu cầu, service lo phần xử lý, và Spring nối hai bên lại.

**Muốn chạy thử một đoạn code lúc khởi động** mà không cần mở trình duyệt? Khai báo một bean kiểu `CommandLineRunner`, Spring Boot tự gọi nó khi đã sẵn sàng:

```java
@Bean
CommandLineRunner demo(GreetingService greetingService) {
    return args -> System.out.println(greetingService.greet("An"));
}
```

(Đặt trong `DemoApplication`. Tham số của phương thức `@Bean` cũng được Spring tự đưa vào.)

> **Lombok:** nhiều project dùng `@RequiredArgsConstructor` để khỏi viết constructor. Nó tự sinh constructor cho mọi thuộc tính `final`. Vẫn là constructor injection, chỉ là viết ngắn hơn.

---

## 11. Đoán kết quả

### 11.1. Tạo bao nhiêu object?

Có ba class đều dán `@Service`: `A`, `B`, `C`. Cả `A` và `B` đều nhận `C` qua constructor. Spring tạo mấy object `C`?

<details>
<summary><b>Xem đáp án</b></summary>

**Một.** Bean mặc định là singleton, `A` và `B` dùng chung một `C`.

</details>

### 11.2. Có chạy không?

```java
@Service
public class ReportService {
    private final OrderService orderService = new OrderService(new EmailSender());
}
```

`OrderService` và `EmailSender` đều đã là bean. Đoạn này chạy được không, và có gì không ổn?

<details>
<summary><b>Xem đáp án</b></summary>

Chạy được, nhưng object tạo bằng `new` **không phải bean**. Spring không quản lý nó: nó là một object riêng, khác cái mọi nơi khác đang dùng, và nếu bên trong có `@Autowired` hay `@Value` thì các thuộc tính đó sẽ là `null`. Hãy nhận `OrderService` qua constructor.

</details>

### 11.3. Ai được chọn?

`EmailSender` có `@Primary`. `OrderService` nhận `@Qualifier("smsSender") MessageSender sender`. Tin nhắn đi bằng đường nào?

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
Order saved for An
[SMS] to An: Your order is confirmed
```

SMS. `@Primary` chỉ là mặc định khi không ai nói gì. `@Qualifier` là chỉ đích danh nên thắng.

</details>

---

## 12. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | `required a bean of type ... that could not be found` | Quên nhãn, sai package, hoặc thiếu dependency trong `pom.xml` |
| 2 | `expected single matching bean but found 2` | Dùng `@Primary` hoặc `@Qualifier` |
| 3 | Vòng tròn phụ thuộc | Tách phần chung ra class thứ ba |
| 4 | `NullPointerException` ở thuộc tính `@Autowired` | Object được tạo bằng `new`, hoặc quên nhãn trên class. Nhận qua constructor |
| 5 | Dán `@Component` lên interface | Dán lên **class cài đặt** nó |
| 6 | Dán `@Service` lên class dữ liệu như `Book` | Class dữ liệu không phải bean, cứ `new` |
| 7 | Lưu dữ liệu của khách vào thuộc tính của bean | Truyền qua tham số, hoặc lưu database |
| 8 | Dùng `@Autowired` trên field vì thấy ngắn | Dùng constructor với `final` |
| 9 | Constructor nhận 8, 9 thứ | Class đang ôm quá nhiều việc, hãy tách ra |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - Tự `new` thứ mình cần làm hai class **dính chặt**: khó thay, khó kiểm thử.
> - **DI:** nhận phụ thuộc từ ngoài, qua **constructor**, khai báo bằng **interface**.
> - **IoC:** giao quyền tạo và lắp ráp object cho **container** (`ApplicationContext`).
> - **Bean** là object do Spring quản lý, tạo bằng `@Component` và anh em, hoặc phương thức `@Bean`.
> - Class **làm việc** thì là bean, class **chứa dữ liệu** thì không.
> - Thiếu bean: xem nhãn và package. Thừa bean: `@Primary`, `@Qualifier`. Vòng tròn: thiết kế lại.
> - Bean mặc định là **singleton**, không được giữ dữ liệu riêng của từng khách.

**Trả lời phỏng vấn trong 30 giây:** *"IoC là đảo ngược quyền điều khiển: thay vì class tự tạo các object nó cần, em giao việc đó cho container của Spring. DI là cách thực hiện, Spring đưa phụ thuộc vào qua constructor. Nhờ vậy các class chỉ phụ thuộc vào interface, dễ thay thế và dễ viết test với đối tượng giả. Object do Spring quản lý gọi là bean, mặc định là singleton nên em không lưu trạng thái riêng của người dùng trong đó. Em ưu tiên constructor injection vì dùng được final và không tạo ra object thiếu phụ thuộc."*

**Học sâu hơn chủ đề này:** [Constructor Injection](../core/01-constructor-injection.md), [Component Scanning](../core/02-component-scanning.md), [Qualifier và Primary](../core/04-qualifier-and-primary.md), [Bean Scopes](../core/06-bean-scopes.md), [Bean Lifecycle](../core/07-bean-lifecycle.md), [Java Config](../core/08-java-config.md).

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** làm trong package `com.example.lab` riêng cho từng bài (`lab1`, `lab2`...), để các bean không lẫn vào nhau.

### 14.1. Dễ: Chữa bệnh dính chặt

Sửa đoạn sau để đổi được cách tính giảm giá mà không phải mở `CheckoutService`. Chưa cần dùng Spring.

```java
public class CheckoutService {
    private StudentDiscount discount = new StudentDiscount();

    public int total(int price) {
        return discount.apply(price);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Hai bước như mục 2: rút ra một interface, rồi nhận qua constructor.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
interface Discount {
    int apply(int price);
}

class StudentDiscount implements Discount {
    public int apply(int price) { return price * 90 / 100; }
}

class NoDiscount implements Discount {
    public int apply(int price) { return price; }
}

class CheckoutService {
    private final Discount discount;

    CheckoutService(Discount discount) { this.discount = discount; }

    int total(int price) { return discount.apply(price); }
}

public class Lab {
    public static void main(String[] args) {
        System.out.println(new CheckoutService(new StudentDiscount()).total(100000));
        System.out.println(new CheckoutService(new NoDiscount()).total(100000));
    }
}
```

**Kết quả:**

```text
90000
100000
```

Thêm kiểu giảm giá ngày lễ? Viết thêm một class, không sửa class nào cả.

</details>

### 14.2. Vừa: Giao cho Spring

Dùng lại bài trên với Spring: có hai kiểu giảm giá đều là bean, `StudentDiscount` là mặc định. Lấy `CheckoutService` ra từ container và tính tổng cho giá 100000.

<details>
<summary><b>Gợi ý</b></summary>

Hai bean cùng kiểu `Discount` thì Spring sẽ hỏi lại. Nhãn nào để chọn cái mặc định?

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.lab2;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

interface Discount {
    int apply(int price);
}

@Component
@Primary
class StudentDiscount implements Discount {
    public int apply(int price) { return price * 90 / 100; }
}

@Component
class NoDiscount implements Discount {
    public int apply(int price) { return price; }
}

@Service
class CheckoutService {
    private final Discount discount;

    CheckoutService(Discount discount) { this.discount = discount; }

    int total(int price) { return discount.apply(price); }
}

public class Lab {
    public static void main(String[] args) {
        AnnotationConfigApplicationContext context =
                new AnnotationConfigApplicationContext("com.example.lab2");
        System.out.println(context.getBean(CheckoutService.class).total(100000));
    }
}
```

**Kết quả:**

```text
90000
```

(Để gọn, các class nằm chung một file. Trong project thật, mỗi class một file.)

</details>

### 14.3. Khó: Chọn theo yêu cầu của khách

Khách tự chọn nhận tin qua `"email"` hoặc `"sms"`, lúc chương trình đang chạy mới biết. Viết `NotifyService` có phương thức `notify(String channel, String to)`. Yêu cầu: **không** dùng `if` hay `switch`, và thêm kênh Zalo sau này thì **không phải sửa** `NotifyService`.

<details>
<summary><b>Gợi ý</b></summary>

Spring đưa được cả một `Map<String, MessageSender>`, với khóa là **tên bean**. Tên bean tự đặt được: `@Component("email")`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.lab3;

import java.util.Map;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

interface MessageSender {
    void send(String to);
}

@Component("email")
class EmailSender implements MessageSender {
    public void send(String to) { System.out.println("[EMAIL] " + to); }
}

@Component("sms")
class SmsSender implements MessageSender {
    public void send(String to) { System.out.println("[SMS] " + to); }
}

@Service
class NotifyService {
    private final Map<String, MessageSender> senders;      // {"email": ..., "sms": ...}

    NotifyService(Map<String, MessageSender> senders) { this.senders = senders; }

    void notify(String channel, String to) {
        MessageSender sender = senders.get(channel);
        if (sender == null) {
            throw new IllegalArgumentException("Unknown channel " + channel + ", use " + senders.keySet());
        }
        sender.send(to);
    }
}

public class Lab {
    public static void main(String[] args) {
        NotifyService service = new AnnotationConfigApplicationContext("com.example.lab3")
                .getBean(NotifyService.class);
        service.notify("sms", "An");
        service.notify("email", "Binh");
        service.notify("zalo", "Chi");
    }
}
```

**Kết quả:**

```text
[SMS] An
[EMAIL] Binh
Exception in thread "main" java.lang.IllegalArgumentException: Unknown channel zalo, use [email, sms]
```

Chữ `if` duy nhất ở đây là để báo lỗi khi gõ sai kênh, không phải để chọn kênh. Thêm Zalo chỉ cần viết `@Component("zalo") class ZaloSender`. `Map` tự có thêm phần tử mới.

Cách làm này là một mẫu thiết kế nổi tiếng tên **Strategy**, và Spring khiến nó gần như miễn phí.

</details>

---

## 15. Câu hỏi ôn tập

### Vấn đề và ý tưởng

<details>
<summary><b>Câu 1:</b> Dependency (phụ thuộc) của một class là gì?</summary>

Là object khác mà class đó cần để làm việc của mình. Ví dụ `OrderService` cần `EmailSender` để báo cho khách. Nhìn vào các tham số của constructor là thấy hết.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao tự <code>new</code> phụ thuộc bên trong class là không tốt?</summary>

Hai class dính chặt vào nhau: muốn thay phải sửa code, và khó viết test.

</details>

<details>
<summary><b>Câu 3:</b> Dependency Injection là gì?</summary>

Là đưa phụ thuộc từ bên ngoài vào, thường qua constructor, thay vì để class tự tạo.

</details>

<details>
<summary><b>Câu 4:</b> DI có phải chỉ dùng được khi có Spring không?</summary>

Không. Nó là một cách viết code, Java thuần cũng làm được. Spring làm giúp phần lắp ráp.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao nên nhận vào một interface thay vì một class cụ thể?</summary>

Để thay được bằng bất kỳ class nào cài đặt interface đó mà không sửa code.

</details>

<details>
<summary><b>Câu 6:</b> DI giúp viết test dễ hơn thế nào?</summary>

Có thể đưa vào một object giả, không gửi email thật hay đụng tới database thật.

</details>

### IoC và bean

<details>
<summary><b>Câu 7:</b> IoC là gì?</summary>

Là đảo ngược quyền điều khiển: class không tự tạo và lắp ráp object nữa mà giao cho container.

</details>

<details>
<summary><b>Câu 8:</b> IoC và DI liên quan với nhau thế nào?</summary>

IoC là ý tưởng, DI là cách phổ biến để thực hiện ý tưởng đó.

</details>

<details>
<summary><b>Câu 9:</b> Container của Spring tên là gì?</summary>

`ApplicationContext`. Nó giống một nhà kho kiêm người lắp ráp: tạo mọi bean lúc khởi động, rồi đưa cho ai cần.

</details>

<details>
<summary><b>Câu 10:</b> Bean là gì?</summary>

Là object do Spring tạo ra và quản lý. Object bạn tự `new` thì không phải bean, dù class của nó có dán nhãn đi nữa.

</details>

<details>
<summary><b>Câu 11:</b> Container biết một class cần những gì bằng cách nào?</summary>

Nhìn vào tham số của constructor (hoặc chỗ có `@Autowired`).

</details>

<details>
<summary><b>Câu 12:</b> Class dữ liệu như <code>Book</code> có nên là bean không?</summary>

Không. Mỗi cuốn sách là một object riêng, cứ tạo bằng `new`.

</details>

### Dán nhãn và inject

<details>
<summary><b>Câu 13:</b> Kể các nhãn dùng để biến class thành bean.</summary>

`@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController`, `@Configuration`.

</details>

<details>
<summary><b>Câu 14:</b> <code>@Service</code> khác <code>@Component</code> ở điểm nào?</summary>

Về cơ bản giống nhau. `@Service` nói rõ đây là lớp xử lý nghiệp vụ.

</details>

<details>
<summary><b>Câu 15:</b> Kể ba cách inject. Nên ưu tiên cách nào?</summary>

Constructor, setter và field. Ưu tiên constructor. Với constructor thì thuộc tính để được `final`, thiếu phụ thuộc là biết ngay lúc khởi động, và viết test chỉ cần `new`.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao nên tránh <code>@Autowired</code> trên field?</summary>

Không dùng được `final`, tạo được object thiếu phụ thuộc, và khó viết test.

</details>

<details>
<summary><b>Câu 17:</b> Class chỉ có một constructor thì có cần <code>@Autowired</code> không?</summary>

Không cần. Có từ hai constructor trở lên thì phải dán nhãn lên cái muốn Spring dùng.

</details>

<details>
<summary><b>Câu 18:</b> Khi nào dùng <code>@Bean</code> thay vì <code>@Component</code>?</summary>

Khi class thuộc thư viện nên không dán nhãn được, hoặc khi việc tạo object cần nhiều bước.

</details>

<details>
<summary><b>Câu 19:</b> Tên mặc định của bean từ class <code>SmsSender</code> là gì?</summary>

`smsSender`. Tức là tên class với chữ cái đầu viết thường. Đặt tên khác thì ghi `@Component("sms")`, tên này dùng được với `@Qualifier`.

</details>

### Rắc rối

<details>
<summary><b>Câu 20:</b> <code>required a bean of type ... could not be found</code> thì kiểm tra gì?</summary>

Class đã có nhãn chưa, có nằm trong package được quét không, có dán nhầm lên interface không.

</details>

<details>
<summary><b>Câu 21:</b> Hai bean cùng một interface, inject một cái thì chuyện gì xảy ra?</summary>

Spring báo lỗi tìm thấy nhiều bean, vì không biết chọn cái nào.

</details>

<details>
<summary><b>Câu 22:</b> <code>@Primary</code> và <code>@Qualifier</code> khác nhau thế nào?</summary>

`@Primary` đặt cái mặc định. `@Qualifier` chỉ đích danh ở nơi dùng, và được ưu tiên hơn.

</details>

<details>
<summary><b>Câu 23:</b> Muốn nhận tất cả bean cùng kiểu thì làm thế nào?</summary>

Inject `List<Kiểu>`, hoặc `Map<String, Kiểu>` với khóa là tên bean.

</details>

<details>
<summary><b>Câu 24:</b> Phụ thuộc vòng tròn là gì, nên xử lý ra sao?</summary>

A cần B và B cần A nên không ai được tạo trước. Nên thiết kế lại, tách phần chung ra class thứ ba.

</details>

<details>
<summary><b>Câu 25:</b> Tạo object bằng <code>new</code> thì <code>@Autowired</code> bên trong có hoạt động không?</summary>

Không. Object đó không do Spring quản lý nên các thuộc tính sẽ là `null`.

</details>

### Phạm vi và Spring Boot

<details>
<summary><b>Câu 26:</b> Phạm vi mặc định của bean là gì?</summary>

Singleton: một object dùng chung cho cả ứng dụng. Xin ở mười chỗ thì cả mười chỗ cầm chung một object. Vì vậy không được để dữ liệu riêng của từng khách trong đó.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao không được lưu tên khách hàng vào thuộc tính của một service?</summary>

Mọi khách dùng chung một object, người sau ghi đè lên dữ liệu của người trước.

</details>

<details>
<summary><b>Câu 28:</b> Phạm vi <code>prototype</code> nghĩa là gì?</summary>

Mỗi lần xin là nhận một object mới. Hiếm khi cần. Lưu ý: đưa bean `prototype` vào một bean singleton thì nó chỉ được tạo một lần, lúc singleton ra đời.

</details>

<details>
<summary><b>Câu 29:</b> Trong Spring Boot, ai mở container và quét package?</summary>

`SpringApplication.run`, dựa vào `@SpringBootApplication`. Dòng này nằm trong hàm `main`. Nó trả về chính cái `ApplicationContext`, nên có thể in ra danh sách bean để xem.

</details>

<details>
<summary><b>Câu 30:</b> <code>CommandLineRunner</code> dùng để làm gì?</summary>

Chạy một đoạn code ngay sau khi ứng dụng khởi động xong. Hay dùng để thêm dữ liệu mẫu hoặc in thử kết quả. Ném lỗi trong đó thì ứng dụng dừng luôn.

</details>

---

| [« Bài 2: HTTP, REST và JSON](./02-http-and-json.md) | [Về đầu trang](#bài-3-để-spring-lắp-ráp-giúp-bạn-ioc-di-and-beans) | [Bài 4: Viết REST API đầu tiên »](./04-rest-controller.md) |
| :--- | :---: | ---: |
