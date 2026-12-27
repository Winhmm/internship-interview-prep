# Bài 3: Tiêm qua setter và qua field (Setter & Field Injection)

> **Spring Boot · Core · Bài 3/11**
>
> Constructor là lựa chọn mặc định, nhưng bạn sẽ gặp hai kiểu còn lại trong code cũ, trong khóa học và trong bài test. Bài này giải thích cách chúng hoạt động, khi nào setter hợp lý, và **vì sao đội ngũ Spring khuyên đừng dùng field injection** cho code mới, dù nó ngắn nhất.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết setter injection và kể được Spring gọi gì trước, gì sau
- [x] Biết khi nào setter hợp hơn constructor
- [x] Hiểu field injection làm gì phía sau, và bốn cái giá phải trả
- [x] Xử lý phụ thuộc **có cũng được, không có cũng được** bằng ba cách
- [x] Chọn đúng kiểu trong ba kiểu, và giải thích được lý do

**Bản đồ bài học:**

```mermaid
mindmap
  root((Setter và Field))
    Setter
      Gọi sau constructor
      Phương thức bất kỳ
      Phụ thuộc tùy chọn
    Field
      Gán bằng reflection
      Bốn cái giá
      Còn dùng ở đâu
    Tùy chọn
      required false
      Optional
      ObjectProvider
    So sánh
      Thứ tự
      Bảng chọn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ **thứ tự**: constructor chạy trước, field được gán kế tiếp, setter chạy sau cùng. Phần lớn lỗi `null` đến từ việc quên thứ tự này.
> 2. Khi dạy, viết cùng một class theo ba kiểu, đặt cạnh nhau trên bảng rồi hỏi: "Muốn test class này thì làm sao đưa đồ giả vào?"
> 3. Gặp `@Autowired` trên field trong code cũ thì đừng vội chê. Hãy tập đổi sang constructor, mục 5 có hướng dẫn từng bước.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Constructor Injection](./01-constructor-injection.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Setter injection](#1-setter-injection)
2. [Field injection](#2-field-injection)
3. [Phụ thuộc tùy chọn](#3-phụ-thuộc-tùy-chọn)
4. [Thứ tự: constructor, field, setter](#4-thứ-tự-constructor-field-setter)
5. [Đổi code cũ từ field sang constructor](#5-đổi-code-cũ-từ-field-sang-constructor)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp](#8-ví-dụ-tổng-hợp)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

FitZone có ba cách nhận đồ cho hội viên mới.

**Cách một, tại quầy.** Tờ khai có ô bắt buộc "huấn luyện viên". Chưa có người thì chưa phát thẻ. Đây là cách ở bài 1.

**Cách hai, giao tới tủ.** An đã có thẻ, đã vào phòng tập. Sau đó nhân viên gõ tủ: "Khăn của bạn đây". Không có khăn thì An vẫn tập được, chỉ hơi bất tiện. Hôm khác đổi khăn mới cũng được.

**Cách ba, mở tủ lén bỏ vào.** Nhân viên có chìa khóa vạn năng, **tự mở tủ An** rồi nhét đồ vào. Không gõ cửa, không ghi giấy tờ. Nhanh thật. Nhưng An không biết trong tủ mình có gì, từ đâu ra. Người ngoài nhìn tờ khai cũng không biết An cần những gì. Và nếu An tập ở nơi **không có** nhân viên cầm chìa vạn năng thì tủ trống trơn.

![Ba cách nhận đồ: tại quầy lúc làm thẻ, giao tới tủ sau đó, và mở tủ lén bỏ vào](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/03-story.png)

Đối chiếu sang Spring:

- Cách một là **constructor injection**.
- Cách hai là **setter injection**: có object rồi mới gọi `setXxx` để đưa vào.
- Cách ba là **field injection**: gán thẳng vào thuộc tính `private` bằng reflection, chính là chìa khóa vạn năng.
- Nơi không có nhân viên là **bài test không chạy Spring**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Setter injection** | Spring gọi phương thức `setXxx` để đưa phụ thuộc vào | Gõ tủ giao khăn |
| **Field injection** | Spring gán thẳng vào thuộc tính | Mở tủ lén bỏ vào |
| **Reflection** | Khả năng nhìn và sửa bên trong class lúc đang chạy, kể cả phần `private` | Chìa khóa vạn năng |
| **Phụ thuộc bắt buộc** | Không có thì class không làm được việc | Huấn luyện viên |
| **Phụ thuộc tùy chọn** | Không có thì vẫn chạy, chỉ thiếu một tính năng | Khăn |
| **`ObjectProvider`** | "Phiếu hẹn" để xin bean khi cần, có thể không có | Phiếu gửi đồ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 5 | Viết được setter injection, đổi field injection sang constructor |
| **Lần hai** | 3, 4 | Xử lý phụ thuộc tùy chọn, giải thích thứ tự chạy |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về vòng tròn, `@Resource`, `final` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Setter injection

### 1.1. Viết ra sao?

Ba bước: tạo phương thức `setXxx`, dán `@Autowired` lên nó, xong.

```java
// Coach.java
package com.example.demo;

public interface Coach {
    String dailyWorkout();
}
```

```java
// SwimCoach.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class SwimCoach implements Coach {
    @Override
    public String dailyWorkout() {
        return "Bơi ếch 500 m";
    }
}
```

```java
// DemoController.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    private Coach coach;                       // không còn final được nữa

    @Autowired
    public void setCoach(Coach coach) {
        this.coach = coach;
    }

    @GetMapping("/workout")
    public String workout() {
        return coach.dailyWorkout();
    }
}
```

```console
$ curl localhost:8080/workout
Bơi ếch 500 m
```

Khác với constructor, ở setter **bắt buộc** phải có `@Autowired`. Thiếu nó, Spring không biết phương thức này để làm gì, `coach` là `null` và lỗi chỉ lộ ra khi có người gọi `/workout`.

### 1.2. Phía sau hậu trường

Nếu tự làm, bạn sẽ viết:

```java
Coach coach = new SwimCoach();
DemoController controller = new DemoController();   // có object trước
controller.setCoach(coach);                         // rồi mới đưa vào
```

Giữa dòng hai và dòng ba, có một khoảnh khắc `controller` **đã tồn tại nhưng chưa dùng được**. Đây là khác biệt lớn nhất so với constructor.

### 1.3. Phương thức không cần tên là `set`

Spring không quan tâm tên. Phương thức nào có `@Autowired` cũng được gọi, và có thể nhận nhiều tham số:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Component
class SwimCoach { }

@Component
class Locker { }

@Component
class Member {

    @Autowired
    void prepare(SwimCoach coach, Locker locker) {
        System.out.println("nhận " + coach.getClass().getSimpleName() + " và " + locker.getClass().getSimpleName());
    }
}
```

**Kết quả:**

```text
nhận SwimCoach và Locker
```

Dù vậy, đặt tên `setXxx` thì người khác đọc vào hiểu ngay.

---

## 2. Field injection

### 2.1. Ngắn nhất trong ba kiểu

```java
// SwimCoach.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class SwimCoach {
    public String dailyWorkout() {
        return "Bơi ếch 500 m";
    }
}
```

```java
// DemoController.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    @Autowired
    private SwimCoach coach;

    @GetMapping("/workout")
    public String workout() {
        return coach.dailyWorkout();
    }
}
```

```console
$ curl localhost:8080/workout
Bơi ếch 500 m
```

Không constructor, không setter. Nhìn gọn, nên từng rất phổ biến. IntelliJ IDEA cảnh báo ngay dưới dòng `@Autowired`: **"Field injection is not recommended"**.

### 2.2. Làm sao gán được vào thuộc tính `private`?

Bằng reflection. Đoạn dưới làm đúng việc Spring làm, viết bằng Java thuần:

```java
// DemoApplication.java
package com.example.demo;

import java.lang.reflect.Field;

public class DemoApplication {
    public static void main(String[] args) throws Exception {
        Member member = new Member();
        System.out.println("Vừa tạo: " + member.coach());

        Field field = Member.class.getDeclaredField("coach");
        field.setAccessible(true);              // mở khóa phần private
        field.set(member, "thầy Hà");

        System.out.println("Sau khi gán: " + member.coach());
    }
}

class Member {
    private String coach;

    String coach() {
        return coach;
    }
}
```

**Kết quả:**

```text
Vừa tạo: null
Sau khi gán: thầy Hà
```

`setAccessible(true)` chính là chìa khóa vạn năng trong câu chuyện.

### 2.3. Bốn cái giá phải trả

![Field injection: ngắn hơn nhưng trả bốn cái giá](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/03-field-cost.png)

**Giá thứ nhất: không test được nếu thiếu Spring.** Tự `new` ra thì bên trong rỗng, và không có cửa nào để đưa đồ giả vào:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;

public class DemoApplication {
    public static void main(String[] args) {
        DemoController controller = new DemoController();
        try {
            System.out.println(controller.workout());
        } catch (NullPointerException e) {
            System.out.println("NullPointerException: " + e.getMessage());
        }
    }
}

class SwimCoach {
    String dailyWorkout() { return "Bơi"; }
}

class DemoController {
    @Autowired
    private SwimCoach coach;

    String workout() {
        return coach.dailyWorkout();
    }
}
```

**Kết quả:**

```text
NullPointerException: Cannot invoke "com.example.demo.SwimCoach.dailyWorkout()" because "this.coach" is null
```

Chữ `@Autowired` chỉ là nhãn. Không có Spring đứng ra đọc nhãn thì nó **không làm gì cả**.

**Giá thứ hai: không dùng được `final`.** Thuộc tính có thể bị gán lại ở bất kỳ đâu.

**Giá thứ ba: giấu phụ thuộc.** Nhìn constructor `DemoController()` rỗng, ai cũng tưởng class không cần gì. Muốn biết phải lội vào đọc từng thuộc tính.

**Giá thứ tư: class phình to lúc nào không hay.** Thêm một dòng `@Autowired` quá dễ, tới lúc nhìn lại thì có 12 cái.

### 2.4. Vẫn còn dùng ở đâu?

- **Class test.** `@Autowired private MockMvc mockMvc;` trong test là chuyện bình thường, vì JUnit tự tạo object test chứ không phải bạn.
- **Code cũ.** Đọc hiểu và để yên nếu nó đang chạy tốt, chỉ đổi khi bạn sửa class đó.

---

## 3. Phụ thuộc tùy chọn

Đây mới là đất diễn của setter: bean **có thể không tồn tại**.

### 3.1. `@Autowired(required = false)`

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Service;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        context.getBean(OrderService.class).place("An");
    }
}

interface SmsSender {
    void send(String to);
}

@Service
class OrderService {

    private SmsSender smsSender = to -> System.out.println("(không gửi SMS cho " + to + ")");

    @Autowired(required = false)
    void setSmsSender(SmsSender smsSender) {
        System.out.println("setter được gọi");
        this.smsSender = smsSender;
    }

    void place(String customer) {
        System.out.println("Đã đặt đơn cho " + customer);
        smsSender.send(customer);
    }
}
```

**Kết quả:**

```text
Đã đặt đơn cho An
(không gửi SMS cho An)
```

Không có bean `SmsSender` nào, nên setter **không hề được gọi**, giá trị mặc định được giữ nguyên. Ứng dụng vẫn khởi động. Hôm nào thêm một `@Component class ViettelSms implements SmsSender`, setter tự được gọi và tin nhắn được gửi thật.

### 3.2. Làm việc đó ngay trong constructor

Constructor cũng nhận được phụ thuộc tùy chọn, bằng `Optional` hoặc `ObjectProvider`:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.ObjectProvider;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Service;

import java.util.Optional;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

interface SmsSender {
    void send(String to);
}

@Service
class WithOptional {
    WithOptional(Optional<SmsSender> smsSender) {
        System.out.println("Optional có gì không? " + smsSender.isPresent());
    }
}

@Service
class WithProvider {
    WithProvider(ObjectProvider<SmsSender> smsSender) {
        SmsSender sender = smsSender.getIfAvailable(() -> to -> System.out.println("(bỏ qua " + to + ")"));
        sender.send("An");
    }
}
```

**Kết quả:**

```text
Optional có gì không? false
(bỏ qua An)
```

| Cách | Khi không có bean | Dùng khi |
| :--- | :--- | :--- |
| `@Autowired(required = false)` trên setter | Setter không được gọi | Có sẵn giá trị mặc định trong class |
| `Optional<X>` | Nhận `Optional` rỗng | Đơn giản, muốn giữ `final` |
| `ObjectProvider<X>` | `getIfAvailable()` trả về `null` hoặc giá trị thay thế | Muốn hoãn việc lấy bean, hoặc bean là `prototype` |
| `@Nullable X` | Nhận `null` | Ít dùng, dễ quên kiểm tra |

> [!TIP]
> Trong code mới, cách gọn nhất thường là `ObjectProvider` ở constructor: vừa có `final`, vừa có giá trị thay thế.

---

## 4. Thứ tự: constructor, field, setter

Chạy một class dùng cả ba kiểu để thấy thứ tự:

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Component
class SwimCoach { }

@Component
class Locker { }

@Component
class Towel { }

@Component
class Member {

    @Autowired
    private Locker locker;

    Member(SwimCoach coach) {
        System.out.println("constructor: coach có, locker " + (locker == null ? "CHƯA có" : "có"));
    }

    @Autowired
    void setTowel(Towel towel) {
        System.out.println("setter: locker " + (locker == null ? "CHƯA có" : "có"));
    }

    @PostConstruct
    void ready() {
        System.out.println("@PostConstruct: mọi thứ đã đủ");
    }
}
```

**Kết quả:**

```text
constructor: coach có, locker CHƯA có
setter: locker có
@PostConstruct: mọi thứ đã đủ
```

```mermaid
flowchart LR
    A[Constructor] --> B[Gán field] --> C[Gọi setter] --> D["@PostConstruct"] --> E[Bean sẵn sàng]
```

Từ đây suy ra lỗi rất hay gặp: **dùng field được inject bên trong constructor**. Lúc constructor chạy thì field chưa được gán, nên là `null`:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Component
class PriceList {
    int count() { return 12; }
}

@Component
class Menu {
    @Autowired
    private PriceList prices;

    Menu() {
        System.out.println("Có " + prices.count() + " món");
    }
}
```

**Ứng dụng không khởi động được:**

```text
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'menu' defined in file [target/classes/com/example/demo/Menu.class]: Failed to instantiate [com.example.demo.Menu]: Constructor threw exception
Caused by: org.springframework.beans.BeanInstantiationException: Failed to instantiate [com.example.demo.Menu]: Constructor threw exception
Caused by: java.lang.NullPointerException: Cannot invoke "com.example.demo.PriceList.count()" because "this.prices" is null
```

Cách sửa tốt nhất: đưa `PriceList` vào **constructor**. Nếu cần chạy việc gì đó khi mọi thứ đã sẵn sàng thì dùng `@PostConstruct`, học ở [bài 7](./07-bean-lifecycle.md).

---

## 5. Đổi code cũ từ field sang constructor

Bạn nhận một class thế này:

```java
@Service
public class OrderService {
    @Autowired private OrderRepository orderRepository;
    @Autowired private PriceCalculator priceCalculator;
    @Autowired private MailSender mailSender;
}
```

Làm theo thứ tự, mỗi bước đều chạy lại được:

1. Xóa mọi `@Autowired`, thêm `final` cho từng thuộc tính. Lúc này IDE báo đỏ.
2. Để con trỏ ở tên class, nhấn `Alt + Enter` (macOS: `Option + Enter`), chọn **Add constructor parameters**.
3. Chạy ứng dụng. Nếu báo `form a cycle` thì xin chúc mừng: field injection đã giấu một vòng tròn, giờ bạn mới thấy.
4. Đếm tham số. Quá 6 thì nghĩ tới việc tách class.

```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;
    private final PriceCalculator priceCalculator;
    private final MailSender mailSender;

    public OrderService(OrderRepository orderRepository, PriceCalculator priceCalculator, MailSender mailSender) {
        this.orderRepository = orderRepository;
        this.priceCalculator = priceCalculator;
        this.mailSender = mailSender;
    }
}
```

Dài hơn vài dòng, nhưng đó là những dòng IDE gõ hộ, và đổi lại là mọi ưu điểm ở [bài 1](./01-constructor-injection.md).

### Bảng chọn nhanh

![Chọn kiểu tiêm: bắt buộc thì constructor, tùy chọn thì setter hoặc ObjectProvider, trong test thì field cũng được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/03-choose.png)

| | Constructor | Setter | Field |
| :--- | :--- | :--- | :--- |
| Dùng `final` | Có | Không | Không |
| Thiếu bean thì báo lúc khởi động | Có | Có (trừ khi `required = false`) | Có |
| Test không cần Spring | Dễ | Được, nhưng dễ quên gọi setter | Phải dùng reflection |
| Nhìn vào biết cần gì | Rõ | Khá rõ | Không rõ |
| Đổi được phụ thuộc sau khi tạo | Không | Có | Không nên |
| Cần viết `@Autowired` | Không (nếu một constructor) | Có | Có |
| Nên dùng khi | **Mặc định** | Phụ thuộc tùy chọn | Trong class test |

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Setter "chữa" được vòng tròn?

Với setter hoặc field, Spring có thể tạo hai object trước rồi mới nối lại với nhau, nên **về kỹ thuật** thì vòng tròn chạy được. Nhưng từ Spring Boot 2.6, việc này bị **cấm mặc định**, dùng setter vẫn báo lỗi:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Component
class Gym {
    @Autowired
    void setCoach(Coach coach) { }
}

@Component
class Coach {
    @Autowired
    void setGym(Gym gym) { }
}
```

**Ứng dụng không khởi động được:**

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

The dependencies of some of the beans in the application context form a cycle:

┌─────┐
|  coach
↑     ↓
|  gym
└─────┘
```

Bật `spring.main.allow-circular-references=true` thì chạy được, nhưng đó là che bệnh chứ không chữa bệnh.

### 6.2. `@Resource` và `@Inject`

| Nhãn | Của ai | Tìm theo |
| :--- | :--- | :--- |
| `@Autowired` | Spring | **Kiểu** trước, trùng kiểu thì theo tên |
| `@Resource` | Jakarta (có sẵn khi dùng Spring Boot) | **Tên** trước, không thấy mới theo kiểu |
| `@Inject` | Jakarta, phải thêm thư viện `jakarta.inject` | Giống `@Autowired`, không có `required` |

Ba nhãn đều dùng được. Trong dự án Spring, hãy thống nhất dùng `@Autowired` hoặc constructor.

### 6.3. `@Autowired` lên thuộc tính `static` được không?

Không. Spring **bỏ qua** và chỉ in một dòng log, thuộc tính vẫn là `null`:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        System.out.println(Member.coach);
    }
}

@Component
class SwimCoach { }

@Component
class Member {
    @Autowired
    static SwimCoach coach;
}
```

**Kết quả:**

```text
null
```

Thuộc tính `static` thuộc về class, không thuộc về bean nào, nên không phải chỗ để tiêm.

---

## 7. Đoán kết quả

### 7.1. Setter được gọi mấy lần?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        Member member = SpringApplication.run(DemoApplication.class, args).getBean(Member.class);
        member.setCoach(null);
        System.out.println(member.coach);
    }
}

@Component
class SwimCoach { public String toString() { return "thầy bơi"; } }

@Component
class Member {
    SwimCoach coach;

    @Autowired
    void setCoach(SwimCoach coach) {
        System.out.println("setCoach(" + coach + ")");
        this.coach = coach;
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
setCoach(thầy bơi)
setCoach(null)
null
```

Spring gọi một lần, bạn gọi một lần. Setter mở cửa cho **ai cũng đổi được** phụ thuộc, kể cả đổi thành `null`. Với `final` trong constructor thì chuyện này không thể xảy ra.

</details>

### 7.2. Có in gì không?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("xong");
    }
}

class YogaCoach { }

@Component
class Member {
    @Autowired(required = false)
    void prepare(YogaCoach coach) {
        System.out.println("nhận " + coach);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
xong
```

`YogaCoach` không có nhãn nên không phải bean. Vì `required = false`, Spring **bỏ qua cả phương thức**, không gọi với `null`.

</details>

---

## 8. Ví dụ tổng hợp

Dịch vụ đặt lịch tập. Kho lịch là **bắt buộc**, còn gửi tin nhắn và ghi thống kê là **tùy chọn**, có thì dùng, không có thì thôi.

```java
// BookingStore.java
package com.example.demo;

import org.springframework.stereotype.Repository;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@Repository
public class BookingStore {
    private final Map<String, String> bySlot = new ConcurrentHashMap<>();

    public boolean save(String slot, String member) {
        return bySlot.putIfAbsent(slot, member) == null;
    }
}
```

```java
// MessageSender.java
package com.example.demo;

public interface MessageSender {
    void send(String member, String text);
}
```

```java
// BookingListener.java
package com.example.demo;

public interface BookingListener {
    void onBooked(String slot, String member);
}
```

```java
// ConsoleStatistics.java
package com.example.demo;

import org.springframework.stereotype.Component;

import java.util.concurrent.atomic.AtomicInteger;

@Component
public class ConsoleStatistics implements BookingListener {
    private final AtomicInteger total = new AtomicInteger();

    @Override
    public void onBooked(String slot, String member) {
        System.out.println("Thống kê: đã có " + total.incrementAndGet() + " lượt đặt");
    }
}
```

```java
// BookingService.java
package com.example.demo;

import org.springframework.beans.factory.ObjectProvider;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class BookingService {

    private final BookingStore store;                    // bắt buộc
    private final MessageSender sender;                  // tùy chọn, có đồ thay thế
    private final List<BookingListener> listeners;       // 0, 1 hoặc nhiều

    public BookingService(BookingStore store,
                          ObjectProvider<MessageSender> sender,
                          ObjectProvider<BookingListener> listeners) {
        this.store = store;
        this.sender = sender.getIfAvailable(() -> (member, text) -> System.out.println("(chưa bật tin nhắn) " + text));
        this.listeners = listeners.orderedStream().toList();
    }

    public String book(String slot, String member) {
        if (!store.save(slot, member)) {
            return slot + " đã có người đặt";
        }
        sender.send(member, "Hẹn " + member + " lúc " + slot);
        listeners.forEach(listener -> listener.onBooked(slot, member));
        return "Đã đặt " + slot;
    }
}
```

```java
// BookingController.java
package com.example.demo;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class BookingController {

    private final BookingService bookingService;

    public BookingController(BookingService bookingService) {
        this.bookingService = bookingService;
    }

    @PostMapping("/bookings")
    public String book(@RequestParam String slot, @RequestParam String member) {
        return bookingService.book(slot, member);
    }
}
```

```console
$ curl -X POST "localhost:8080/bookings?slot=7h&member=An"
Đã đặt 7h
$ curl -X POST "localhost:8080/bookings?slot=7h&member=Chi"
7h đã có người đặt
$ curl -X POST "localhost:8080/bookings?slot=8h&member=Chi"
Đã đặt 8h
```

**Cửa sổ chạy ứng dụng in ra:**

```text
(chưa bật tin nhắn) Hẹn An lúc 7h
Thống kê: đã có 1 lượt đặt
(chưa bật tin nhắn) Hẹn Chi lúc 8h
Thống kê: đã có 2 lượt đặt
```

Mọi thứ đều đi qua constructor, đều `final`, mà vẫn xử lý gọn phụ thuộc tùy chọn. Muốn bật tin nhắn thật, chỉ cần thêm một class `@Component` thực hiện `MessageSender`. `BookingService` không đổi dòng nào.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `NullPointerException` ở phụ thuộc, khởi động không báo gì | Quên `@Autowired` trên setter | Thêm nhãn, hoặc đổi sang constructor |
| `NullPointerException` ngay trong constructor | Dùng field được inject khi nó chưa được gán | Đưa phụ thuộc vào tham số constructor, hoặc dời việc sang `@PostConstruct` |
| Test báo `null` ở mọi phụ thuộc | Class dùng field injection, test tự `new` | Đổi sang constructor |
| `@Autowired` trên `static` luôn là `null` | Spring không tiêm vào `static` | Bỏ `static` |
| Khởi động báo thiếu bean dù phụ thuộc chỉ là tùy chọn | `@Autowired` mặc định `required = true` | `required = false`, `Optional`, hoặc `ObjectProvider` |
| Đổi field sang constructor xong thì báo `form a cycle` | Vòng tròn vốn có sẵn, trước đây bị cấu hình cho phép | Tách phần chung |

---

## 10. Tóm tắt nhanh

- **Setter**: có object trước, đưa đồ vào sau. Bắt buộc có `@Autowired`. Hợp với phụ thuộc **tùy chọn**.
- **Field**: gán bằng reflection. Ngắn, nhưng khó test, không `final`, giấu phụ thuộc, dễ phình.
- Thứ tự: **constructor, field, setter, `@PostConstruct`**.
- Đừng dùng field được inject bên trong constructor.
- Phụ thuộc tùy chọn trong constructor: `Optional<X>` hoặc `ObjectProvider<X>`.
- Quy tắc nhớ: **bắt buộc thì constructor, tùy chọn thì setter hoặc `ObjectProvider`, field chỉ dành cho test.**

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Sửa cho chạy được

Class dưới đây khởi động bình thường nhưng gọi `hello()` thì lỗi. Vì sao? Sửa theo hai cách.

```java
@Component
class Greeter {
    private Clock clock;

    public void setClock(Clock clock) { this.clock = clock; }

    String hello() { return "Bây giờ là " + clock.now(); }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

Setter **thiếu `@Autowired`** nên không ai gọi, `clock` là `null`.

- Cách 1: thêm `@Autowired` lên `setClock`.
- Cách 2, nên chọn: bỏ setter, viết constructor `Greeter(Clock clock)` và để `clock` là `final`. Khi đó quên cũng không quên được.

</details>

### 11.2. Vừa: Đổi sang constructor

Đổi class sau sang constructor injection, rồi viết hàm `main` **không dùng Spring** để thử với đồ giả:

```java
@Service
class PriceService {
    @Autowired private TaxTable taxTable;

    int total(int price) { return price + price * taxTable.percent() / 100; }
}
```

Với thuế giả 10%, giá 50 000 phải ra:

```text
55000
```

<details>
<summary><b>Gợi ý</b></summary>

`TaxTable` nên là interface chỉ có một phương thức, để viết đồ giả bằng lambda.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.stereotype.Service;

public class DemoApplication {
    public static void main(String[] args) {
        PriceService service = new PriceService(() -> 10);
        System.out.println(service.total(50_000));
    }
}

interface TaxTable {
    int percent();
}

@Service
class PriceService {
    private final TaxTable taxTable;

    PriceService(TaxTable taxTable) {
        this.taxTable = taxTable;
    }

    int total(int price) {
        return price + price * taxTable.percent() / 100;
    }
}
```

Nhãn `@Service` vẫn ở đó mà chương trình không cần Spring. Class của bạn chỉ là Java bình thường, đó chính là điều Spring muốn.

</details>

### 11.3. Khó: Bộ gửi tin có dự phòng

Viết `AlertService` nhận **mọi** bean `Channel` (có thể không có cái nào). Khi gửi, thử lần lượt theo thứ tự ưu tiên, kênh nào lỗi thì chuyển sang kênh kế tiếp. Không còn kênh nào thì in ra màn hình. Có hai kênh: `ZaloChannel` (ưu tiên 1, luôn lỗi) và `SmsChannel` (ưu tiên 2). Kết quả:

```text
ZaloChannel lỗi: Zalo đang bảo trì
SMS: Máy chạy số 3 hỏng
```

<details>
<summary><b>Gợi ý</b></summary>

`ObjectProvider<Channel>` có phương thức `orderedStream()`, trả về các bean theo `@Order`. Nếu không có bean nào thì được dòng rỗng, không lỗi. Khác với `List<Channel>`: tiêm `List` mà không có bean nào thì ứng dụng **không khởi động**.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.ObjectProvider;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).getBean(AlertService.class).alert("Máy chạy số 3 hỏng");
    }
}

interface Channel {
    void send(String text);
}

@Component @Order(1)
class ZaloChannel implements Channel {
    public void send(String text) { throw new IllegalStateException("Zalo đang bảo trì"); }
}

@Component @Order(2)
class SmsChannel implements Channel {
    public void send(String text) { System.out.println("SMS: " + text); }
}

@Service
class AlertService {
    private final List<Channel> channels;

    AlertService(ObjectProvider<Channel> channels) {
        this.channels = channels.orderedStream().toList();
    }

    void alert(String text) {
        for (Channel channel : channels) {
            try {
                channel.send(text);
                return;
            } catch (RuntimeException e) {
                System.out.println(channel.getClass().getSimpleName() + " lỗi: " + e.getMessage());
            }
        }
        System.out.println("Không còn kênh nào: " + text);
    }
}
```

</details>

---

## 12. Câu hỏi ôn tập

### Setter injection

<details>
<summary><b>Câu 1:</b> Setter injection hoạt động thế nào?</summary>

Spring tạo object bằng constructor trước, rồi gọi phương thức có `@Autowired` để đưa phụ thuộc vào.

</details>

<details>
<summary><b>Câu 2:</b> Setter có cần <code>@Autowired</code> không?</summary>

Bắt buộc. Thiếu thì không ai gọi setter, phụ thuộc là `null` và chỉ lỗi khi dùng tới.

</details>

<details>
<summary><b>Câu 3:</b> Phương thức được tiêm có phải tên <code>setXxx</code> không?</summary>

Không. Tên nào cũng được, và có thể nhận nhiều tham số, ví dụ `prepare(Coach coach, Locker locker)`.

</details>

<details>
<summary><b>Câu 4:</b> Khi nào nên dùng setter injection?</summary>

Khi phụ thuộc là tùy chọn, class có giá trị mặc định hợp lý để chạy khi không có nó.

</details>

<details>
<summary><b>Câu 5:</b> Thuộc tính tiêm qua setter có để <code>final</code> được không?</summary>

Không, vì `final` phải gán xong trong constructor.

</details>

<details>
<summary><b>Câu 6:</b> Nhược điểm của việc object tồn tại trước khi có đủ phụ thuộc?</summary>

Có khoảng thời gian object chưa dùng được, gọi phương thức lúc đó dễ bị `NullPointerException`.

</details>

### Field injection

<details>
<summary><b>Câu 7:</b> Field injection là gì?</summary>

Đặt `@Autowired` ngay trên thuộc tính, Spring gán thẳng giá trị vào.

</details>

<details>
<summary><b>Câu 8:</b> Spring gán vào thuộc tính <code>private</code> bằng cách nào?</summary>

Bằng reflection: lấy `Field`, gọi `setAccessible(true)` rồi `set`.

</details>

<details>
<summary><b>Câu 9:</b> Kể bốn nhược điểm của field injection.</summary>

Khó test nếu không có Spring, không dùng được `final`, giấu phụ thuộc, dễ làm class phình to.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao tự <code>new</code> một class dùng field injection thì bị <code>NullPointerException</code>?</summary>

`@Autowired` chỉ là nhãn, không có Spring đọc nhãn thì thuộc tính vẫn là `null`.

</details>

<details>
<summary><b>Câu 11:</b> Field injection còn được chấp nhận ở đâu?</summary>

Trong class test, ví dụ `@Autowired private MockMvc mockMvc`, vì JUnit là bên tạo object test.

</details>

<details>
<summary><b>Câu 12:</b> IDE cảnh báo <code>Field injection is not recommended</code>. Có phải lỗi không?</summary>

Không phải lỗi, code vẫn chạy. Đó là lời khuyên đổi sang constructor.

</details>

### Thứ tự

<details>
<summary><b>Câu 13:</b> Thứ tự constructor, field, setter, <code>@PostConstruct</code>?</summary>

Đúng theo thứ tự đó. Constructor chạy đầu tiên, `@PostConstruct` chạy cuối.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao dùng field được inject trong constructor lại bị <code>null</code>?</summary>

Lúc constructor chạy, Spring chưa có object để gán field vào.

</details>

<details>
<summary><b>Câu 15:</b> Muốn chạy việc chuẩn bị cần mọi phụ thuộc thì đặt ở đâu?</summary>

Ngay trong constructor nếu dùng constructor injection, hoặc trong phương thức `@PostConstruct`.

</details>

<details>
<summary><b>Câu 16:</b> Constructor injection có gặp vấn đề <code>null</code> trong constructor không?</summary>

Không, vì phụ thuộc là tham số, có mặt ngay khi constructor bắt đầu.

</details>

### Phụ thuộc tùy chọn

<details>
<summary><b>Câu 17:</b> <code>@Autowired(required = false)</code> trên setter khi không có bean thì sao?</summary>

Setter không được gọi. Nó không gọi với giá trị `null`.

</details>

<details>
<summary><b>Câu 18:</b> Làm sao nhận phụ thuộc tùy chọn trong constructor?</summary>

Khai báo tham số kiểu `Optional<SmsSender>` hoặc `ObjectProvider<SmsSender>`.

</details>

<details>
<summary><b>Câu 19:</b> <code>ObjectProvider.getIfAvailable(supplier)</code> làm gì?</summary>

Trả về bean nếu có, nếu không thì trả về giá trị do `supplier` tạo ra.

</details>

<details>
<summary><b>Câu 20:</b> Tiêm <code>List&lt;Channel&gt;</code> khi không có bean <code>Channel</code> nào thì sao?</summary>

Ứng dụng không khởi động. Muốn cho phép rỗng thì dùng `ObjectProvider<Channel>`.

</details>

<details>
<summary><b>Câu 21:</b> <code>ObjectProvider</code> còn hợp với tình huống nào ngoài phụ thuộc tùy chọn?</summary>

Khi muốn hoãn việc lấy bean, hoặc cần object mới mỗi lần từ bean `prototype`.

</details>

### So sánh và chuyển đổi

<details>
<summary><b>Câu 22:</b> Trong ba kiểu, kiểu nào nên là mặc định và vì sao?</summary>

Constructor: `final`, đủ phụ thuộc ngay từ đầu, test dễ, nhìn là biết class cần gì.

</details>

<details>
<summary><b>Câu 23:</b> Các bước đổi field sang constructor?</summary>

Xóa `@Autowired`, thêm `final`, để IDE tạo constructor, chạy lại, rồi đếm số tham số.

</details>

<details>
<summary><b>Câu 24:</b> Đổi xong thì báo <code>form a cycle</code>. Ý nghĩa là gì?</summary>

Hai bean vốn đã cần nhau. Constructor chỉ làm lộ ra. Nên tách phần chung.

</details>

<details>
<summary><b>Câu 25:</b> Setter có giải quyết được vòng tròn trong Spring Boot hiện nay không?</summary>

Mặc định là không, vì vòng tròn bị cấm từ Spring Boot 2.6. Phải bật `allow-circular-references`, mà không nên.

</details>

<details>
<summary><b>Câu 26:</b> Trộn constructor và setter trong một class có được không?</summary>

Được. Bắt buộc thì để ở constructor, tùy chọn thì để ở setter.

</details>

### Chi tiết

<details>
<summary><b>Câu 27:</b> <code>@Autowired</code> và <code>@Resource</code> tìm bean khác nhau thế nào?</summary>

`@Autowired` tìm theo kiểu trước, `@Resource` tìm theo tên trước.

</details>

<details>
<summary><b>Câu 28:</b> <code>@Autowired</code> trên thuộc tính <code>static</code> thì sao?</summary>

Spring bỏ qua, thuộc tính vẫn `null`.

</details>

<details>
<summary><b>Câu 29:</b> Setter cho phép đổi phụ thuộc khi đang chạy. Lợi hay hại?</summary>

Thường là hại: bean được nhiều thread dùng chung, đổi giữa chừng gây lỗi khó tìm. `final` tránh được việc này.

</details>

<details>
<summary><b>Câu 30:</b> Lombok <code>@RequiredArgsConstructor</code> giúp gì khi bỏ field injection?</summary>

Sinh constructor cho mọi thuộc tính `final`, nên code gọn như field injection mà vẫn là constructor injection.

</details>

---

| [« Bài 2: Component Scanning](./02-component-scanning.md) | [Về đầu trang](#bài-3-tiêm-qua-setter-và-qua-field-setter--field-injection) | [Bài 4: Qualifier và Primary »](./04-qualifier-and-primary.md) |
| :--- | :---: | ---: |
