# Bài 4: Nhiều bean cùng kiểu, chọn ai? (@Qualifier & @Primary)

> **Spring Boot · Core · Bài 4/11**
>
> Một interface có ba, bốn class thực hiện là chuyện bình thường: gửi tin qua SMS, email, Zalo; thanh toán qua thẻ, ví, tiền mặt. Khi tất cả đều là bean, Spring không tự đoán bạn muốn cái nào. Bài này dạy hai cách trả lời: **gọi đích danh** bằng `@Qualifier`, hoặc **chọn sẵn mặc định** bằng `@Primary`.

**Sau bài này bạn sẽ nắm được:**

- [x] Đọc hiểu lỗi `required a single bean, but 4 were found`
- [x] Dùng `@Qualifier` ở constructor, setter và `@Bean`
- [x] Dùng `@Primary` và biết giới hạn "chỉ một"
- [x] Biết ai thắng khi có cả hai
- [x] Tự tạo nhãn qualifier riêng để tránh gõ sai chuỗi

**Bản đồ bài học:**

```mermaid
mindmap
  root((Chọn bean))
    Vấn đề
      Nhiều bean một kiểu
      Đọc thông báo lỗi
    Qualifier
      Gọi đích danh
      Tên bean
      Constructor và setter
      Nhãn riêng
    Primary
      Chọn mặc định
      Chỉ một
    Kết hợp
      Qualifier thắng
      Fallback
      Theo tên tham số
    Chọn lúc chạy
      Map
      List
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh quán ăn: `@Qualifier` là gọi **đích danh món**, `@Primary` là **món mặc định** khi khách nói "cho như mọi khi".
> 2. Khi dạy, để cả lớp tạo bốn huấn luyện viên rồi chạy, xem lỗi thật. Đọc to từng dòng thông báo, vì chính nó gợi ý cách sửa.
> 3. Trước khi dùng nhãn nào, hãy hỏi: "Chọn **lúc viết code** hay **lúc đang chạy**?" Nếu là lúc đang chạy thì cả hai nhãn đều không phải câu trả lời.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1](./01-constructor-injection.md) và [Bài 3](./03-setter-and-field-injection.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Tạo ra vấn đề](#1-tạo-ra-vấn-đề)
2. [@Qualifier: gọi đích danh](#2-qualifier-gọi-đích-danh)
3. [@Primary: chọn sẵn mặc định](#3-primary-chọn-sẵn-mặc-định)
4. [Dùng cái nào?](#4-dùng-cái-nào)
5. [Có cả hai thì ai thắng?](#5-có-cả-hai-thì-ai-thắng)
6. [Chọn bean lúc đang chạy](#6-chọn-bean-lúc-đang-chạy)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp](#9-ví-dụ-tổng-hợp)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

FitZone giờ có bốn huấn luyện viên: Hà dạy bơi, Tú dạy chạy, Mai dạy yoga, Long dạy boxing.

Sáng thứ Hai, An tới quầy và nói: "Cho em **một huấn luyện viên**".

Chị lễ tân nhìn bốn người, rồi nhìn An: "Em muốn ai?". Chị **không tự chọn hộ**. Lỡ chọn boxing cho người đang đau vai thì sao?

Có hai cách để không bị hỏi lại:

- An nói rõ: "Cho em **cô Mai, dạy yoga**". Gọi đích danh, không thể nhầm.
- Phòng tập treo bảng: "Ai không nói gì thì **mặc định là anh Tú**". Khách mới cứ thế mà vào, khách nào muốn người khác thì tự nói.

Và phòng tập có một luật: trên bảng chỉ được ghi **một** cái tên mặc định. Ghi hai người thì cũng như không ghi.

![Lễ tân hỏi An muốn ai trong bốn huấn luyện viên, và bảng ghi người mặc định](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/04-story.png)

Đối chiếu sang Spring:

- "Em muốn ai?" là lỗi **`required a single bean, but 4 were found`**.
- Gọi đích danh là **`@Qualifier("yogaCoach")`**.
- Bảng mặc định là **`@Primary`**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Ambiguity (mơ hồ)** | Có nhiều ứng viên, không biết chọn ai | Bốn huấn luyện viên đứng xếp hàng |
| **`@Qualifier`** | Nhãn chỉ đích danh bean cần tiêm | Gọi tên một người |
| **`@Primary`** | Đánh dấu bean được ưu tiên khi không ai nói gì | Tên ghi trên bảng mặc định |
| **`@Fallback`** | Đánh dấu bean chỉ dùng khi không còn ai khác | Người trực thay |
| **Bean name** | Tên của bean trong container | Tên trong sổ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Tự sửa lỗi thừa bean bằng một trong hai nhãn |
| **Lần hai** | 5, 6 | Kết hợp hai nhãn, chọn bean theo yêu cầu lúc đang chạy |
| **Khi ôn phỏng vấn** | 7 | Trả lời câu hỏi về nhãn riêng, `@Fallback`, tên tham số |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Tạo ra vấn đề

Bốn huấn luyện viên cùng thực hiện một interface. Mỗi file một class như thường lệ, ở đây gộp lại cho gọn:

```java
// Coach.java
package com.example.demo;

public interface Coach {
    String dailyWorkout();
}
```

```java
// Coaches.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
class SwimCoach implements Coach {
    public String dailyWorkout() { return "Bơi ếch 500 m"; }
}

@Component
class RunningCoach implements Coach {
    public String dailyWorkout() { return "Chạy bền 5 km"; }
}

@Component
class YogaCoach implements Coach {
    public String dailyWorkout() { return "Chào mặt trời 5 lượt"; }
}

@Component
class BoxingCoach implements Coach {
    public String dailyWorkout() { return "Đấm bao cát 3 hiệp"; }
}
```

```java
// DemoController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    private final Coach trainer;

    public DemoController(Coach trainer) {
        this.trainer = trainer;
    }

    @GetMapping("/workout")
    public String workout() {
        return trainer.dailyWorkout();
    }
}
```

**Ứng dụng không khởi động được:**

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

Parameter 0 of constructor in com.example.demo.DemoController required a single bean, but 4 were found:
	- boxingCoach: defined in file [target/classes/com/example/demo/BoxingCoach.class]
	- runningCoach: defined in file [target/classes/com/example/demo/RunningCoach.class]
	- swimCoach: defined in file [target/classes/com/example/demo/SwimCoach.class]
	- yogaCoach: defined in file [target/classes/com/example/demo/YogaCoach.class]

This may be due to missing parameter name information

Action:

Consider marking one of the beans as @Primary, updating the consumer to accept multiple beans, or using @Qualifier to identify the bean that should be consumed

Ensure that your compiler is configured to use the '-parameters' flag.
You may need to update both your build tool settings as well as your IDE.
(See https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-6.1-Release-Notes#parameter-name-retention)
```

Đọc kỹ, thông báo này rất tử tế:

- **Ai đang thắc mắc**: `Parameter 0 of constructor in DemoController`.
- **Có những ai**: liệt kê đủ bốn bean.
- **Sửa thế nào**: phần `Action` gợi ý luôn `@Primary` và `@Qualifier`.

Đoạn nhắc tới `-parameters` ở cuối liên quan tới việc chọn theo **tên tham số**, nói ở mục 7.3. Lần đầu gặp thì cứ bỏ qua.

---

## 2. `@Qualifier`: gọi đích danh

### 2.1. Trên constructor

Đặt `@Qualifier` **ngay trước tham số**, bên trong ghi tên bean. Tên bean mặc định là tên class viết thường chữ đầu:

```java
// DemoController.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    private final Coach trainer;

    public DemoController(@Qualifier("yogaCoach") Coach trainer) {
        this.trainer = trainer;
    }

    @GetMapping("/workout")
    public String workout() {
        return trainer.dailyWorkout();
    }
}
```

```console
$ curl localhost:8080/workout
Chào mặt trời 5 lượt
```

### 2.2. Trên setter và field

Cùng một ý, chỉ khác chỗ đặt:

```java
@Autowired
public void setTrainer(@Qualifier("yogaCoach") Coach trainer) {
    this.trainer = trainer;
}
```

```java
@Autowired
@Qualifier("yogaCoach")
private Coach trainer;
```

### 2.3. Gõ sai tên thì sao?

```java
// DemoController.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    private final Coach trainer;

    public DemoController(@Qualifier("YogaCoach") Coach trainer) {   // chữ Y hoa
        this.trainer = trainer;
    }
}
```

**Ứng dụng không khởi động được:**

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

Parameter 0 of constructor in com.example.demo.DemoController required a bean of type 'com.example.demo.Coach' that could not be found.

The injection point has the following annotations:
	- @org.springframework.beans.factory.annotation.Qualifier("YogaCoach")

The following candidates were found but could not be injected:
	- User-defined bean
	- User-defined bean
	- User-defined bean
	- User-defined bean
```

Chỉ sai một chữ hoa. Chuỗi thì trình biên dịch không kiểm tra được, nhưng ít ra lỗi hiện **lúc khởi động**, không phải lúc khách bấm nút. Mục 7.1 có cách tránh gõ sai.

![Qualifier gọi đích danh, Primary là mặc định](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/04-qualifier-primary.png)

---

## 3. `@Primary`: chọn sẵn mặc định

Nếu **hầu hết** nơi trong dự án đều dùng cùng một bean thì ghi `@Qualifier` khắp nơi rất mệt. Đánh dấu bean đó là mặc định, một lần duy nhất:

```java
// Coach.java
package com.example.demo;

public interface Coach {
    String dailyWorkout();
}
```

```java
// Coaches.java
package com.example.demo;

import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Component
class SwimCoach implements Coach {
    public String dailyWorkout() { return "Bơi ếch 500 m"; }
}

@Component
@Primary
class RunningCoach implements Coach {
    public String dailyWorkout() { return "Chạy bền 5 km"; }
}

@Component
class YogaCoach implements Coach {
    public String dailyWorkout() { return "Chào mặt trời 5 lượt"; }
}
```

```java
// DemoController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    private final Coach trainer;

    public DemoController(Coach trainer) {      // không cần ghi gì thêm
        this.trainer = trainer;
    }

    @GetMapping("/workout")
    public String workout() {
        return trainer.dailyWorkout();
    }
}
```

```console
$ curl localhost:8080/workout
Chạy bền 5 km
```

### 3.1. Chỉ được một `@Primary`

Hai người cùng là "mặc định" thì lại quay về vấn đề cũ:

```java
// Coaches.java
package com.example.demo;

import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Component
class SwimCoach implements Coach {
    public String dailyWorkout() { return "Bơi ếch 500 m"; }
}

@Component
@Primary
class RunningCoach implements Coach {
    public String dailyWorkout() { return "Chạy bền 5 km"; }
}

@Component
@Primary
class YogaCoach implements Coach {
    public String dailyWorkout() { return "Chào mặt trời 5 lượt"; }
}
```

**Ứng dụng không khởi động được:**

```text
org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'demoController' defined in file [target/classes/com/example/demo/DemoController.class]: Unsatisfied dependency expressed through constructor parameter 0: No qualifying bean of type 'com.example.demo.Coach' available: more than one 'primary' bean found among candidates: [runningCoach, swimCoach, yogaCoach]
Caused by: org.springframework.beans.factory.NoUniqueBeanDefinitionException: No qualifying bean of type 'com.example.demo.Coach' available: more than one 'primary' bean found among candidates: [runningCoach, swimCoach, yogaCoach]
```

Để ý thông báo: `more than one 'primary' bean found among candidates`.

---

## 4. Dùng cái nào?

| | `@Qualifier` | `@Primary` |
| :--- | :--- | :--- |
| Đặt ở đâu | Nơi **cần dùng** bean | Trên **chính bean** đó |
| Ý nghĩa | "Tôi muốn đúng cái này" | "Không ai nói gì thì lấy tôi" |
| Số lượng | Bao nhiêu cũng được | Một cho mỗi kiểu |
| Rủi ro | Gõ sai chuỗi | Đổi mặc định là đổi cho **cả dự án**, có nơi không ngờ tới |
| Hợp khi | Mỗi nơi cần một loại khác nhau | Có một loại dùng ở hầu hết mọi nơi |

Nhiều tài liệu khuyên ưu tiên `@Qualifier` vì **đọc ngay tại chỗ dùng** là biết đang lấy gì. Trong thực tế, hai nhãn hay đi cùng nhau: một `@Primary` cho trường hợp phổ biến, `@Qualifier` cho vài chỗ đặc biệt.

---

## 5. Có cả hai thì ai thắng?

**`@Qualifier` thắng.** Khách nói rõ thì nghe khách, không nhìn bảng nữa:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

interface Coach { }

@Component
@Primary
class RunningCoach implements Coach { }

@Component
class YogaCoach implements Coach { }

@Component
class Member {
    Member(Coach usual, @Qualifier("yogaCoach") Coach special) {
        System.out.println("không nói gì: " + usual.getClass().getSimpleName());
        System.out.println("gọi đích danh: " + special.getClass().getSimpleName());
    }
}
```

**Kết quả:**

```text
không nói gì: RunningCoach
gọi đích danh: YogaCoach
```

Toàn bộ quá trình Spring chọn bean cho một tham số:

```mermaid
flowchart TD
    A[Tìm mọi bean đúng kiểu] --> B{Có mấy cái?}
    B -->|0| X[Lỗi: could not be found]
    B -->|1| OK[Dùng luôn]
    B -->|Nhiều| Q{Có Qualifier?}
    Q -->|Có| Q1[Giữ lại bean khớp]
    Q1 --> OK
    Q -->|Không| P{Có đúng một Primary?}
    P -->|Có| OK
    P -->|Không| F{Bỏ các Fallback ra, còn đúng một?}
    F -->|Có| OK
    F -->|Không| N{Tên tham số trùng tên bean?}
    N -->|Có| OK
    N -->|Không| Y[Lỗi: required a single bean]
```

---

## 6. Chọn bean lúc đang chạy

`@Qualifier` và `@Primary` chốt lựa chọn **khi khởi động**. Nhưng khách bấm "thanh toán bằng ví" hay "bằng thẻ" thì chỉ lúc đó mới biết. Trường hợp này dùng `Map` hoặc `List`:

```java
// PaymentMethod.java
package com.example.demo;

public interface PaymentMethod {
    String code();
    String pay(int amount);
}
```

```java
// PaymentMethods.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
class CardPayment implements PaymentMethod {
    public String code() { return "card"; }
    public String pay(int amount) { return "Quẹt thẻ " + amount; }
}

@Component
class WalletPayment implements PaymentMethod {
    public String code() { return "wallet"; }
    public String pay(int amount) { return "Trừ ví " + amount; }
}
```

```java
// PaymentService.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.web.server.ResponseStatusException;

import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

@Service
public class PaymentService {

    private final Map<String, PaymentMethod> byCode;

    public PaymentService(List<PaymentMethod> methods) {
        this.byCode = methods.stream().collect(Collectors.toMap(PaymentMethod::code, m -> m));
    }

    public String pay(String code, int amount) {
        PaymentMethod method = byCode.get(code);
        if (method == null) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Không hỗ trợ " + code);
        }
        return method.pay(amount);
    }
}
```

```java
// PaymentController.java
package com.example.demo;

import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class PaymentController {

    private final PaymentService paymentService;

    public PaymentController(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    @PostMapping("/payments/{code}")
    public String pay(@PathVariable String code, @RequestParam int amount) {
        return paymentService.pay(code, amount);
    }
}
```

```console
$ curl -X POST "localhost:8080/payments/card?amount=50000"
Quẹt thẻ 50000
$ curl -X POST "localhost:8080/payments/wallet?amount=50000"
Trừ ví 50000
$ curl -X POST "localhost:8080/payments/bitcoin?amount=50000"
{"timestamp":"2026-12-25T19:52:25.313Z","status":400,"error":"Bad Request","path":"/payments/bitcoin"}
```

Đây là mẫu thiết kế **Strategy**, và là cách thay cho chuỗi `if (code.equals("card")) ... else if ...`. Thêm cách thanh toán mới là thêm một class, không sửa `PaymentService`. Học kỹ ở [bài Strategy](../../design-patterns/behavioral/01-strategy.md).

> [!TIP]
> Dùng thẳng `Map<String, PaymentMethod>` do Spring đưa vào thì khóa là **tên bean** (`cardPayment`). Tên bean là chuyện nội bộ, đổi tên class là đổi luôn khóa. Tự khai báo `code()` như trên thì mã gửi từ ngoài vào không phụ thuộc tên class.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Nhãn qualifier riêng

Không muốn gõ chuỗi, bạn tạo nhãn của mình. Gõ sai là trình biên dịch báo ngay:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Target({ElementType.TYPE, ElementType.PARAMETER, ElementType.FIELD, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
@interface Gentle { }

interface Coach { }

@Component
class BoxingCoach implements Coach { }

@Component
@Gentle
class YogaCoach implements Coach { }

@Component
class Member {
    Member(@Gentle Coach coach) {
        System.out.println("Người đau vai nhận: " + coach.getClass().getSimpleName());
    }
}
```

**Kết quả:**

```text
Người đau vai nhận: YogaCoach
```

`@Gentle` nói lên **đặc điểm** ("nhẹ nhàng") chứ không nói tên class. Sau này đổi yoga thành thiền, `Member` không phải sửa.

### 7.2. Qualifier khác với tên bean

Đặt `@Qualifier` **trên bean** là gắn thêm một thẻ. Nhiều bean có thể mang cùng thẻ, rồi lấy ra cả nhóm:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

interface Coach { }

@Component @Qualifier("indoor")
class YogaCoach implements Coach { }

@Component @Qualifier("indoor")
class BoxingCoach implements Coach { }

@Component @Qualifier("outdoor")
class RunningCoach implements Coach { }

@Component
class RainyDayPlan {
    RainyDayPlan(@Qualifier("indoor") List<Coach> coaches) {
        System.out.println("Trời mưa còn: " + coaches.stream().map(c -> c.getClass().getSimpleName()).toList());
    }
}
```

**Kết quả:**

```text
Trời mưa còn: [BoxingCoach, YogaCoach]
```

Spring tìm theo **thẻ qualifier trước**, không có thẻ thì so với **tên bean**. Vì thế `@Qualifier("yogaCoach")` ở mục 2 vẫn chạy dù class không ghi `@Qualifier`.

### 7.3. Tên tham số trùng tên bean

Không có nhãn nào, nhưng tên tham số trùng tên một bean thì Spring chọn bean đó:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

interface Coach { }

@Component
class RunningCoach implements Coach { }

@Component
class YogaCoach implements Coach { }

@Component
class Member {
    Member(Coach yogaCoach) {
        System.out.println(yogaCoach.getClass().getSimpleName());
    }
}
```

**Kết quả:**

```text
YogaCoach
```

Biết để đọc code người khác, nhưng **đừng cố tình dựa vào nó**: có người đổi tên tham số cho đẹp là bean bị đổi theo, hoặc ứng dụng hết khởi động. Tính năng này còn cần biên dịch với tham số `-parameters`, Maven và Gradle của Spring Boot đã bật sẵn.

### 7.4. `@Fallback`

Từ Spring 6.2 có thêm `@Fallback`, ngược với `@Primary`: "chỉ dùng tôi khi không còn ai khác". Rất hợp cho bản giả lập:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Fallback;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

interface SmsSender { }

@Component
@Fallback
class ConsoleSmsSender implements SmsSender { }

@Component
class RealSmsSender implements SmsSender { }

@Component
class OrderService {
    OrderService(SmsSender sender) {
        System.out.println("Đang dùng " + sender.getClass().getSimpleName());
    }
}
```

**Kết quả:**

```text
Đang dùng RealSmsSender
```

Xóa `RealSmsSender` đi thì tự động quay về `ConsoleSmsSender`, không phải sửa gì.

### 7.5. `@Primary` có ảnh hưởng khi tiêm `List` không?

Không. `List<Coach>` luôn nhận **đủ mọi** bean. Thứ tự do `@Order` quyết định, không phải `@Primary`.

---

## 8. Đoán kết quả

### 8.1. Có khởi động không?

```java
interface Coach { }

@Component class SwimCoach implements Coach { }

@Component class KidSwimCoach extends SwimCoach { }

@Component class Member { Member(SwimCoach coach) { } }
```

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** `KidSwimCoach` cũng **là một** `SwimCoach`, nên có hai ứng viên đúng kiểu. Tên tham số là `coach`, không trùng `swimCoach`, nên cũng không cứu được. Sửa: `@Qualifier("swimCoach")`.

</details>

### 8.2. Ai được chọn?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

interface Coach { }

@Component @Primary
class RunningCoach implements Coach { }

@Component
class YogaCoach implements Coach { }

@Component
class Member {
    Member(Coach yogaCoach) {
        System.out.println(yogaCoach.getClass().getSimpleName());
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
RunningCoach
```

`@Primary` được xét **trước** tên tham số. Tham số tên là `yogaCoach` mà lại nhận `RunningCoach`: một lý do nữa để không dựa vào tên.

</details>

---

## 9. Ví dụ tổng hợp

Cửa hàng gửi thông báo cho khách. Mặc định gửi email. Mã xác thực bắt buộc gửi SMS. Khách tự chọn kênh nhận khuyến mãi. Cả ba tình huống nằm trong một dự án:

```java
// Notifier.java
package com.example.demo;

public interface Notifier {
    String channel();
    void send(String to, String text);
}
```

```java
// Urgent.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target({ElementType.TYPE, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
public @interface Urgent { }
```

```java
// Notifiers.java
package com.example.demo;

import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Component
@Primary
class EmailNotifier implements Notifier {
    public String channel() { return "email"; }
    public void send(String to, String text) { System.out.println("[email] " + to + ": " + text); }
}

@Component
@Urgent
class SmsNotifier implements Notifier {
    public String channel() { return "sms"; }
    public void send(String to, String text) { System.out.println("[sms] " + to + ": " + text); }
}

@Component
class ZaloNotifier implements Notifier {
    public String channel() { return "zalo"; }
    public void send(String to, String text) { System.out.println("[zalo] " + to + ": " + text); }
}
```

```java
// CustomerMessageService.java
package com.example.demo;

import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

@Service
public class CustomerMessageService {

    private final Notifier usual;
    private final Notifier urgent;
    private final Map<String, Notifier> byChannel;

    public CustomerMessageService(Notifier usual, @Urgent Notifier urgent, List<Notifier> all) {
        this.usual = usual;
        this.urgent = urgent;
        this.byChannel = all.stream().collect(Collectors.toMap(Notifier::channel, n -> n));
    }

    public void orderPlaced(String customer) {
        usual.send(customer, "Đã nhận đơn hàng");
    }

    public void loginCode(String customer) {
        urgent.send(customer, "Mã đăng nhập 482913");
    }

    public void promotion(String customer, String preferredChannel) {
        byChannel.getOrDefault(preferredChannel, usual).send(customer, "Giảm 20% cuối tuần");
    }
}
```

```java
// MessageController.java
package com.example.demo;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class MessageController {

    private final CustomerMessageService messages;

    public MessageController(CustomerMessageService messages) {
        this.messages = messages;
    }

    @PostMapping("/demo")
    public String demo() {
        messages.orderPlaced("An");
        messages.loginCode("An");
        messages.promotion("An", "zalo");
        messages.promotion("Chi", "fax");
        return "xong";
    }
}
```

```console
$ curl -X POST localhost:8080/demo
xong
```

**Cửa sổ chạy ứng dụng in ra:**

```text
[email] An: Đã nhận đơn hàng
[sms] An: Mã đăng nhập 482913
[zalo] An: Giảm 20% cuối tuần
[email] Chi: Giảm 20% cuối tuần
```

Ba kiểu chọn trong một constructor: **mặc định** (`usual`), **đích danh theo đặc điểm** (`@Urgent`), và **theo yêu cầu lúc chạy** (`byChannel`).

---

## 10. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `required a single bean, but 4 were found` | Nhiều bean cùng kiểu, chưa chọn | `@Qualifier` hoặc `@Primary` |
| `more than one 'primary' bean found` | Hai bean cùng `@Primary` | Giữ một |
| Có `@Qualifier` mà vẫn `could not be found` | Sai chữ hoa thường, hoặc sai tên | Tên bean mặc định viết thường chữ đầu, hoặc dùng nhãn riêng |
| Thêm một class mới thì chỗ khác hỏng | Trước đó chỉ có một bean nên không ai ghi qualifier | Đánh dấu bean cũ là `@Primary` |
| Lombok `@RequiredArgsConstructor` làm mất `@Qualifier` đặt trên field | Lombok không tự chép nhãn sang tham số constructor | Tự viết constructor, hoặc thêm vào `lombok.config`: `lombok.copyableAnnotations += org.springframework.beans.factory.annotation.Qualifier` |
| Chuỗi `if else` dài để chọn class | Đang cố chọn lúc chạy bằng tay | Tiêm `List`, dựng `Map` như mục 6 |

---

## 11. Tóm tắt nhanh

- Nhiều bean cùng kiểu mà không chỉ rõ thì ứng dụng **không khởi động**.
- `@Qualifier("yogaCoach")`: đặt ở **nơi dùng**, ghi tên bean, viết thường chữ đầu.
- `@Primary`: đặt trên **bean**, mỗi kiểu chỉ một.
- Có cả hai thì `@Qualifier` thắng.
- `@Fallback` là đồ dự phòng, chỉ dùng khi không còn ai.
- Chọn **lúc đang chạy** thì tiêm `List` hoặc `Map`, không dùng hai nhãn trên.
- Muốn tránh gõ sai chuỗi thì tự tạo nhãn mang `@Qualifier`.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Quán nước

Có interface `Drink` với `String name()`, hai bean `Coffee` ("Cà phê sữa") và `Tea` ("Trà đào"). Class `Morning` muốn cà phê, class `Evening` muốn trà. Dùng `@Qualifier`, in ra trong constructor:

```text
Tối: Trà đào
Sáng: Cà phê sữa
```

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

interface Drink { String name(); }

@Component
class Coffee implements Drink { public String name() { return "Cà phê sữa"; } }

@Component
class Tea implements Drink { public String name() { return "Trà đào"; } }

@Component
class Morning {
    Morning(@Qualifier("coffee") Drink drink) { System.out.println("Sáng: " + drink.name()); }
}

@Component
class Evening {
    Evening(@Qualifier("tea") Drink drink) { System.out.println("Tối: " + drink.name()); }
}
```

Hai dòng có thể in theo thứ tự khác, vì `Morning` và `Evening` không phụ thuộc nhau, Spring tạo theo thứ tự quét được.

</details>

### 12.2. Vừa: Đổi mặc định mà không vỡ chỗ cũ

Dự án có 20 class đang nhận `PriceRule`, và chỉ có một bean `NormalPrice`. Giờ thêm `SalePrice` dùng riêng cho `FlashSaleService`. Làm sao để 20 class kia **không phải sửa**? Viết phiên bản thu nhỏ, in ra:

```text
Giỏ hàng: 100000
Giờ vàng: 50000
```

<details>
<summary><b>Gợi ý</b></summary>

Hai mươi class kia không ghi gì, tức là chúng cần một **mặc định**.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

interface PriceRule { int apply(int price); }

@Component
@Primary
class NormalPrice implements PriceRule { public int apply(int price) { return price; } }

@Component
class SalePrice implements PriceRule { public int apply(int price) { return price / 2; } }

@Component
class CartService {
    CartService(PriceRule rule) { System.out.println("Giỏ hàng: " + rule.apply(100_000)); }
}

@Component
class FlashSaleService {
    FlashSaleService(@Qualifier("salePrice") PriceRule rule) { System.out.println("Giờ vàng: " + rule.apply(100_000)); }
}
```

Đây là công dụng thực tế nhất của `@Primary`: thêm lựa chọn mới mà không làm hỏng code cũ.

</details>

### 12.3. Khó: Chuỗi kiểm tra đơn hàng

Có interface `OrderRule` với `Optional<String> check(int total, int items)`. Viết ba luật: đơn phải trên 20 000, không quá 10 món, và ban đêm không nhận đơn trên 500 000. Đánh dấu luật ban đêm bằng nhãn riêng `@NightOnly`. `DayChecker` dùng mọi luật **trừ** luật ban đêm, `NightChecker` dùng tất cả. Kiểm tra đơn 600 000 với 12 món:

```text
Ngày: [quá 10 món]
Đêm:  [quá 10 món, ban đêm không nhận trên 500.000]
```

<details>
<summary><b>Gợi ý</b></summary>

`List<OrderRule>` nhận tất cả. Để loại nhóm ban đêm, có thể tiêm thêm `@NightOnly List<OrderRule>` rồi lọc ra.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.util.List;
import java.util.Optional;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println("Ngày: " + context.getBean(DayChecker.class).check(600_000, 12));
        System.out.println("Đêm:  " + context.getBean(NightChecker.class).check(600_000, 12));
    }
}

@Target({ElementType.TYPE, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
@interface NightOnly { }

interface OrderRule {
    Optional<String> check(int total, int items);

    static List<String> run(List<OrderRule> rules, int total, int items) {
        return rules.stream().flatMap(rule -> rule.check(total, items).stream()).toList();
    }
}

@Component @Order(1)
class MinimumRule implements OrderRule {
    public Optional<String> check(int total, int items) {
        return total > 20_000 ? Optional.empty() : Optional.of("đơn quá nhỏ");
    }
}

@Component @Order(2)
class ItemLimitRule implements OrderRule {
    public Optional<String> check(int total, int items) {
        return items <= 10 ? Optional.empty() : Optional.of("quá 10 món");
    }
}

@Component @Order(3) @NightOnly
class NightLimitRule implements OrderRule {
    public Optional<String> check(int total, int items) {
        return total <= 500_000 ? Optional.empty() : Optional.of("ban đêm không nhận trên 500.000");
    }
}

@Component
class DayChecker {
    private final List<OrderRule> rules;

    DayChecker(List<OrderRule> all, @NightOnly List<OrderRule> nightOnly) {
        this.rules = all.stream().filter(rule -> !nightOnly.contains(rule)).toList();
    }

    List<String> check(int total, int items) { return OrderRule.run(rules, total, items); }
}

@Component
class NightChecker {
    private final List<OrderRule> rules;

    NightChecker(List<OrderRule> all) { this.rules = all; }

    List<String> check(int total, int items) { return OrderRule.run(rules, total, items); }
}
```

</details>

---

## 13. Câu hỏi ôn tập

### Vấn đề

<details>
<summary><b>Câu 1:</b> Khi nào Spring báo <code>required a single bean, but 4 were found</code>?</summary>

Khi một tham số cần đúng một bean mà có bốn bean cùng kiểu, và không có gì chỉ ra nên chọn cái nào.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao Spring không tự chọn đại một bean?</summary>

Chọn đại sẽ cho kết quả khác nhau tùy lúc, gây lỗi rất khó tìm. Báo lỗi ngay khi khởi động an toàn hơn.

</details>

<details>
<summary><b>Câu 3:</b> Lỗi này xuất hiện lúc nào?</summary>

Lúc khởi động ứng dụng, không phải lúc biên dịch hay lúc có request.

</details>

<details>
<summary><b>Câu 4:</b> Class con của một bean cũng là bean. Tiêm theo kiểu class cha thì sao?</summary>

Có hai ứng viên, vì class con cũng là kiểu cha. Cần chỉ rõ bằng `@Qualifier`.

</details>

### `@Qualifier`

<details>
<summary><b>Câu 5:</b> <code>@Qualifier</code> đặt ở đâu với constructor injection?</summary>

Ngay trước tham số: `DemoController(@Qualifier("yogaCoach") Coach coach)`.

</details>

<details>
<summary><b>Câu 6:</b> Tên trong <code>@Qualifier</code> mặc định lấy từ đâu?</summary>

Từ tên bean, tức tên class viết thường chữ đầu: `YogaCoach` thành `yogaCoach`.

</details>

<details>
<summary><b>Câu 7:</b> Ghi <code>@Qualifier("YogaCoach")</code> thì sao?</summary>

Không tìm thấy bean, ứng dụng không khởi động, vì tên phân biệt chữ hoa chữ thường.

</details>

<details>
<summary><b>Câu 8:</b> <code>@Qualifier</code> dùng được với setter và field không?</summary>

Được. Setter thì đặt trước tham số, field thì đặt cùng `@Autowired`.

</details>

<details>
<summary><b>Câu 9:</b> Đặt <code>@Qualifier("indoor")</code> lên nhiều bean thì có lỗi không?</summary>

Không. Đó là thẻ nhóm, có thể tiêm `@Qualifier("indoor") List<Coach>` để lấy cả nhóm.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao nên tự tạo nhãn như <code>@Urgent</code>?</summary>

Gõ sai là lỗi biên dịch, và nhãn mô tả đặc điểm thay vì tên class nên đổi class không ảnh hưởng nơi dùng.

</details>

<details>
<summary><b>Câu 11:</b> Nhãn qualifier riêng cần có những gì?</summary>

Mang `@Qualifier`, `@Retention(RUNTIME)`, và `@Target` phù hợp với class và tham số.

</details>

### `@Primary`

<details>
<summary><b>Câu 12:</b> <code>@Primary</code> đặt ở đâu?</summary>

Trên chính bean muốn làm mặc định, không phải ở nơi dùng.

</details>

<details>
<summary><b>Câu 13:</b> Được có mấy <code>@Primary</code> cho một kiểu?</summary>

Một. Có hai thì báo `more than one 'primary' bean found`.

</details>

<details>
<summary><b>Câu 14:</b> Thêm cách thực hiện thứ hai mà không muốn sửa 20 class cũ thì làm gì?</summary>

Đánh dấu bean cũ là `@Primary`, còn nơi cần bean mới thì ghi `@Qualifier`.

</details>

<details>
<summary><b>Câu 15:</b> Nhược điểm của <code>@Primary</code>?</summary>

Đổi nó là đổi cho cả dự án, người đọc ở nơi dùng không thấy đang lấy bean nào.

</details>

<details>
<summary><b>Câu 16:</b> <code>@Primary</code> có ảnh hưởng tới <code>List&lt;Coach&gt;</code> không?</summary>

Không. `List` nhận mọi bean, thứ tự do `@Order`.

</details>

### Kết hợp và thứ tự ưu tiên

<details>
<summary><b>Câu 17:</b> Có cả <code>@Primary</code> và <code>@Qualifier</code> thì ai thắng?</summary>

`@Qualifier`, vì nó nói rõ hơn.

</details>

<details>
<summary><b>Câu 18:</b> Thứ tự Spring xét khi có nhiều ứng viên?</summary>

Qualifier, rồi `@Primary`, rồi loại các `@Fallback`, cuối cùng là tên tham số trùng tên bean.

</details>

<details>
<summary><b>Câu 19:</b> <code>Member(Coach yogaCoach)</code> không có nhãn nào. Có thể khởi động không?</summary>

Có, nếu có bean tên `yogaCoach` và không bean nào là `@Primary`. Nhưng không nên dựa vào cách này.

</details>

<details>
<summary><b>Câu 20:</b> Tham số tên <code>yogaCoach</code> nhưng <code>RunningCoach</code> có <code>@Primary</code>. Nhận ai?</summary>

`RunningCoach`, vì `@Primary` được xét trước tên tham số.

</details>

<details>
<summary><b>Câu 21:</b> <code>@Fallback</code> để làm gì?</summary>

Đánh dấu bean dự phòng, chỉ dùng khi không còn bean nào khác cùng kiểu. Có từ Spring 6.2.

</details>

<details>
<summary><b>Câu 22:</b> Ví dụ thực tế của <code>@Fallback</code>?</summary>

Bộ gửi SMS giả in ra màn hình: có bộ gửi thật thì dùng bộ thật, không có thì dùng bộ giả.

</details>

### Chọn lúc đang chạy

<details>
<summary><b>Câu 23:</b> Khách chọn cách thanh toán trên giao diện. Dùng <code>@Qualifier</code> được không?</summary>

Không, vì `@Qualifier` chốt lúc khởi động. Hãy tiêm `List` hoặc `Map` rồi chọn theo mã.

</details>

<details>
<summary><b>Câu 24:</b> Tiêm <code>Map&lt;String, PaymentMethod&gt;</code> thì khóa là gì?</summary>

Tên bean, ví dụ `cardPayment`.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao nên tự khai báo <code>code()</code> thay vì dùng tên bean làm khóa?</summary>

Tên bean theo tên class. Đổi tên class sẽ làm hỏng mã mà bên ngoài đang gửi vào.

</details>

<details>
<summary><b>Câu 26:</b> Mẫu thiết kế nào đứng sau cách chọn này?</summary>

Strategy: nhiều cách làm cùng một việc, chọn cách phù hợp theo tình huống.

</details>

<details>
<summary><b>Câu 27:</b> Thêm cách thanh toán mới cần sửa <code>PaymentService</code> không?</summary>

Không. Thêm một class có `@Component` là danh sách tự có nó.

</details>

### Chi tiết

<details>
<summary><b>Câu 28:</b> Lombok <code>@RequiredArgsConstructor</code> và <code>@Qualifier</code> trên field có vấn đề gì?</summary>

Lombok mặc định không chép `@Qualifier` sang tham số. Cần cấu hình `lombok.copyableAnnotations` hoặc tự viết constructor.

</details>

<details>
<summary><b>Câu 29:</b> <code>@Qualifier</code> có dùng được với phương thức <code>@Bean</code> không?</summary>

Có. Vừa đặt được lên phương thức `@Bean` để gắn thẻ, vừa đặt trước tham số của nó.

</details>

<details>
<summary><b>Câu 30:</b> Nên ưu tiên nhãn nào trong hai nhãn?</summary>

Mỗi nơi cần loại khác nhau thì `@Qualifier`. Có một loại dùng hầu hết mọi nơi thì `@Primary`, chỗ đặc biệt ghi thêm `@Qualifier`.

</details>

---

| [« Bài 3: Setter và Field Injection](./03-setter-and-field-injection.md) | [Về đầu trang](#bài-4-nhiều-bean-cùng-kiểu-chọn-ai-qualifier--primary) | [Bài 5: Lazy Initialization »](./05-lazy-initialization.md) |
| :--- | :---: | ---: |
