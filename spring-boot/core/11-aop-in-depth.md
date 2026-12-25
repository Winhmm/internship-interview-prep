# Bài 11: AOP chuyên sâu (Advice & Pointcut)

> **Spring Boot · Core · Bài 11/11**
>
> [Phần căn bản](../basics/11-filters-interceptors-and-aop.md) đã cho bạn dùng thử `@Around`. Bài này đi hết phần còn lại: **năm loại advice** chạy ở năm thời điểm khác nhau, và **ngôn ngữ pointcut** để chỉ đúng chỗ cần chen vào. Học xong, bạn đọc được aspect của bất kỳ dự án nào, và hiểu vì sao có lúc nó im lặng không chạy.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt `@Before`, `@AfterReturning`, `@AfterThrowing`, `@After`, `@Around`
- [x] Viết pointcut theo package, tên phương thức, tham số, nhãn
- [x] Lấy thông tin lời gọi qua `JoinPoint`
- [x] Xếp thứ tự nhiều aspect và đoán đúng ai chạy trước
- [x] Chọn loại advice yếu nhất mà vẫn đủ việc

**Bản đồ bài học:**

```mermaid
mindmap
  root((AOP))
    Từ vựng
      Aspect
      Advice
      Pointcut
      Join point
    Năm advice
      Before
      AfterReturning
      AfterThrowing
      After
      Around
    Pointcut
      execution
      within
      annotation
      Kết hợp
    Thứ tự
      Order
      Vòng củ hành
    Giới hạn
      Gọi nội bộ
      final và private
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Vẽ phương thức gốc thành một ô vuông. Mỗi loại advice là một mũi tên chỉ vào trước ô, sau ô, hoặc bọc quanh ô.
> 2. Khi dạy pointcut, đọc thành lời từ trái qua phải: "phương thức trả về **gì cũng được**, trong **class nào**, tên **gì**, nhận **tham số nào**".
> 3. Viết xong pointcut, luôn thử với một phương thức **không** nên khớp. Pointcut quá rộng nguy hiểm hơn quá hẹp.

> [!NOTE]
> **Kiến thức cần có trước:** [Filter, Interceptor và AOP](../basics/11-filters-interceptors-and-aop.md), [Bài 9: Container Startup](./09-container-startup.md) (phần proxy).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần thêm starter `spring-boot-starter-aspectj`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Năm loại advice](#1-năm-loại-advice)
2. [Pointcut: chỉ đúng chỗ](#2-pointcut-chỉ-đúng-chỗ)
3. [JoinPoint: ai đang được gọi, với gì?](#3-joinpoint-ai-đang-được-gọi-với-gì)
4. [Dùng lại và kết hợp pointcut](#4-dùng-lại-và-kết-hợp-pointcut)
5. [Nhiều aspect: ai chạy trước?](#5-nhiều-aspect-ai-chạy-trước)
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

FitZone có nhiều phòng: phòng yoga, phòng boxing, hồ bơi. Huấn luyện viên chỉ lo **dạy**. Nhưng ở mỗi buổi học lại có những việc giống hệt nhau, do người khác làm:

- **Bảo vệ** đứng trước cửa: kiểm tra thẻ rồi mới cho vào.
- **Lễ tân** đứng sau cửa: học **xong xuôi** thì phát phiếu khảo sát.
- **Y tá**: chỉ xuất hiện khi có người **bị thương**.
- **Lao công**: học xong hay bị thương gì cũng vào **dọn phòng**.
- **Quản lý ca**: đi theo suốt buổi. Bấm giờ lúc đầu, bấm giờ lúc cuối, và có quyền **hủy buổi học**.

Không huấn luyện viên nào phải tự làm những việc đó. Trên bảng phân công có ghi rõ: "Bảo vệ: **mọi phòng ở tầng 2**", "Y tá: **chỉ phòng boxing**".

![Năm người làm việc phụ quanh một buổi học: bảo vệ, lễ tân, y tá, lao công, quản lý ca](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/11-story.png)

Đối chiếu sang Spring:

- Buổi học là **phương thức gốc**.
- Bảo vệ là **`@Before`**, lễ tân là **`@AfterReturning`**, y tá là **`@AfterThrowing`**, lao công là **`@After`**, quản lý ca là **`@Around`**.
- Bảng phân công là **pointcut**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Aspect** | Class gom các việc phụ cùng một chủ đề | Bộ phận bảo vệ |
| **Advice** | Việc cần làm, kèm thời điểm làm | "Kiểm tra thẻ, trước giờ học" |
| **Join point** | Một lời gọi phương thức có thể chen vào | Một buổi học cụ thể |
| **Pointcut** | Biểu thức chọn ra những lời gọi nào | Dòng "mọi phòng ở tầng 2" |
| **Weaving** | Việc gắn advice vào phương thức | Cử người tới đứng ở cửa |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Dùng đúng năm loại advice, viết được pointcut cơ bản |
| **Lần hai** | 4, 5 | Kết hợp pointcut, xếp thứ tự nhiều aspect |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về giới hạn của proxy, AspectJ, hiệu năng |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Năm loại advice

### 1.1. Chạy cả năm cùng lúc

```java
// YogaClass.java
package com.example.demo;

import org.springframework.stereotype.Service;

@Service
public class YogaClass {

    public String teach(String member) {
        System.out.println("      đang dạy " + member);
        if (member.isBlank()) {
            throw new IllegalArgumentException("thiếu tên hội viên");
        }
        return member + " tập xong";
    }
}
```

```java
// FrontDeskAspect.java
package com.example.demo;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.AfterReturning;
import org.aspectj.lang.annotation.AfterThrowing;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class FrontDeskAspect {

    private static final String TEACH = "execution(* com.example.demo.YogaClass.teach(..))";

    @Around(TEACH)
    public Object shiftManager(ProceedingJoinPoint call) throws Throwable {
        System.out.println("@Around: bắt đầu bấm giờ");
        try {
            return call.proceed();
        } finally {
            System.out.println("@Around: dừng đồng hồ");
        }
    }

    @Before(TEACH)
    public void guard() {
        System.out.println("  @Before: kiểm tra thẻ");
    }

    @AfterReturning(pointcut = TEACH, returning = "result")
    public void receptionist(Object result) {
        System.out.println("  @AfterReturning: phát khảo sát, kết quả = " + result);
    }

    @AfterThrowing(pointcut = TEACH, throwing = "error")
    public void nurse(Exception error) {
        System.out.println("  @AfterThrowing: xử lý sự cố, " + error.getMessage());
    }

    @After(TEACH)
    public void cleaner() {
        System.out.println("  @After: dọn phòng");
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        YogaClass yoga = SpringApplication.run(DemoApplication.class, args).getBean(YogaClass.class);
        yoga.teach("An");
        System.out.println("---------------");
        try {
            yoga.teach("");
        } catch (IllegalArgumentException e) {
            System.out.println("nơi gọi vẫn nhận lỗi: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
@Around: bắt đầu bấm giờ
  @Before: kiểm tra thẻ
      đang dạy An
  @AfterReturning: phát khảo sát, kết quả = An tập xong
  @After: dọn phòng
@Around: dừng đồng hồ
---------------
@Around: bắt đầu bấm giờ
  @Before: kiểm tra thẻ
      đang dạy
  @AfterThrowing: xử lý sự cố, thiếu tên hội viên
  @After: dọn phòng
@Around: dừng đồng hồ
nơi gọi vẫn nhận lỗi: thiếu tên hội viên
```

### 1.2. Đọc kết quả

```mermaid
flowchart TD
    A["@Around phần đầu"] --> B["@Before"] --> C[Phương thức gốc]
    C -->|thành công| D["@AfterReturning"]
    C -->|ném lỗi| E["@AfterThrowing"]
    D --> F["@After"]
    E --> F
    F --> G["@Around phần cuối"]
```

| Advice | Chạy khi | Làm được gì | Giống từ khóa Java |
| :--- | :--- | :--- | :--- |
| `@Before` | Trước phương thức | Kiểm tra, ghi log. Ném lỗi để **chặn** | Dòng đầu tiên |
| `@AfterReturning` | Xong **không lỗi** | Xem kết quả, **không đổi** được kết quả | Dòng ngay trước `return` |
| `@AfterThrowing` | Ném ngoại lệ | Xem lỗi, báo động. **Không nuốt** được lỗi | `catch` rồi ném lại |
| `@After` | Phương thức xong, dù thành công hay lỗi | Dọn dẹp | `finally` |
| `@Around` | Bao quanh | **Mọi thứ**: đổi tham số, đổi kết quả, nuốt lỗi, không gọi luôn | Tự viết cả khối |

### 1.3. Chọn loại nào?

**Chọn loại yếu nhất mà vẫn đủ việc.** Chỉ cần ghi log trước khi chạy thì dùng `@Before`, đừng dùng `@Around`. Lý do rất thực tế: với `@Around`, bạn có ba cơ hội làm hỏng ứng dụng:

```java
// DemoApplication.java
package com.example.demo;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        PriceService service = SpringApplication.run(DemoApplication.class, args).getBean(PriceService.class);
        System.out.println("giá trà: " + service.priceOf("trà"));
    }
}

@Service
class PriceService {
    public Integer priceOf(String item) { return 20_000; }
}

@Aspect
@Component
class LogAspect {
    @Around("execution(* com.example.demo.PriceService.*(..))")
    public Object log(ProceedingJoinPoint call) throws Throwable {
        System.out.println("gọi " + call.getSignature().getName());
        call.proceed();                 // QUÊN return
        return null;
    }
}
```

**Kết quả:**

```text
gọi priceOf
giá trà: null
```

Quên `return`, quên gọi `proceed()`, hoặc nuốt mất ngoại lệ: cả ba đều **không có thông báo lỗi nào**, chỉ thấy dữ liệu sai.

---

## 2. Pointcut: chỉ đúng chỗ

### 2.1. Mổ xẻ `execution`

![Biểu thức execution tách thành các phần: kiểu trả về, class, tên phương thức, tham số](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/11-pointcut.png)

```text
execution( [phạm vi]  kiểu-trả-về  [package.Class.]tên-phương-thức(tham-số)  [throws] )
           tùy chọn   bắt buộc     tùy chọn         bắt buộc                  tùy chọn
```

| Ký hiệu | Nghĩa |
| :--- | :--- |
| `*` | Một phần bất kỳ: một kiểu, một cái tên, một tham số |
| `..` trong package | Package đó **và mọi package con** |
| `..` trong tham số | Số tham số bất kỳ, kể cả không có |
| `()` | Đúng là không có tham số |

| Biểu thức | Đọc thành lời |
| :--- | :--- |
| `execution(* save(..))` | Mọi phương thức tên `save` |
| `execution(public * *(..))` | Mọi phương thức `public` |
| `execution(void add*(..))` | Tên bắt đầu bằng `add`, trả về `void` |
| `execution(* com.shop.service.*.*(..))` | Mọi phương thức của mọi class trong package `service` |
| `execution(* com.shop..*Service.*(..))` | Mọi class tên kết thúc bằng `Service`, ở mọi package con |
| `execution(* *(String, ..))` | Tham số đầu là `String`, sau đó gì cũng được |

### 2.2. Thử khớp

```java
// DemoApplication.java
package com.example.demo;

import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        AccountService service = SpringApplication.run(DemoApplication.class, args).getBean(AccountService.class);
        service.addAccount();
        service.addMember("An");
        service.addMember("An", 20);
        service.removeAccount(7L);
    }
}

@Service
class AccountService {
    public void addAccount() { System.out.println("addAccount()"); }
    public boolean addMember(String name) { System.out.println("addMember(String)"); return true; }
    public void addMember(String name, int age) { System.out.println("addMember(String, int)"); }
    public void removeAccount(Long id) { System.out.println("removeAccount(Long)"); }
}

@Aspect
@Component
class MatchAspect {
    @Before("execution(void add*(..))")
    public void a() { System.out.print("[void add*] "); }

    @Before("execution(* *(String, ..)) && within(com.example.demo.AccountService)")
    public void b() { System.out.print("[tham số đầu là String] "); }

    @Before("execution(* com.example.demo.AccountService.*(Long))")
    public void c() { System.out.print("[đúng một Long] "); }
}
```

**Kết quả:**

```text
[void add*] addAccount()
[tham số đầu là String] addMember(String)
[void add*] [tham số đầu là String] addMember(String, int)
[đúng một Long] removeAccount(Long)
```

`addMember(String)` trả về `boolean` nên **không** khớp `void add*`.

### 2.3. Những cách chọn khác

| Từ khóa | Chọn theo | Ví dụ |
| :--- | :--- | :--- |
| `within` | Class hoặc package | `within(com.shop.service..*)` |
| `@annotation` | Nhãn trên **phương thức** | `@annotation(com.shop.Audited)` |
| `@within` | Nhãn trên **class** | `@within(org.springframework.stereotype.Service)` |
| `args` | Kiểu tham số lúc chạy, lấy được giá trị | `args(name, ..)` |
| `bean` | Tên bean, riêng của Spring | `bean(*Repository)` |

> [!TIP]
> Trong dự án thật, chọn theo **nhãn tự tạo** thường tốt nhất. Người đọc nhìn vào phương thức là biết có aspect, đổi tên package cũng không hỏng.

---

## 3. `JoinPoint`: ai đang được gọi, với gì?

Mọi advice đều nhận được `JoinPoint` ở tham số đầu tiên:

```java
// DemoApplication.java
package com.example.demo;

import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.AfterReturning;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.reflect.MethodSignature;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.util.Arrays;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).getBean(OrderService.class).place("An", 3);
    }
}

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@interface Audited { String value(); }

@Service
class OrderService {
    @Audited("đặt hàng")
    public String place(String customer, int quantity) { return "DH-101"; }
}

@Aspect
@Component
class AuditAspect {

    @AfterReturning(pointcut = "@annotation(audited)", returning = "orderId")
    public void write(JoinPoint call, Audited audited, String orderId) {
        MethodSignature signature = (MethodSignature) call.getSignature();
        System.out.println("việc      : " + audited.value());
        System.out.println("phương thức: " + signature.toShortString());
        System.out.println("tên tham số: " + Arrays.toString(signature.getParameterNames()));
        System.out.println("giá trị   : " + Arrays.toString(call.getArgs()));
        System.out.println("kết quả   : " + orderId);
    }
}
```

**Kết quả:**

```text
việc      : đặt hàng
phương thức: OrderService.place(..)
tên tham số: [customer, quantity]
giá trị   : [An, 3]
kết quả   : DH-101
```

Để ý `@annotation(audited)` viết **tên tham số** chứ không viết tên class. Spring thấy tham số `Audited audited` nên hiểu phải tìm nhãn `@Audited`, và đưa luôn cái nhãn vào để bạn đọc `value()`.

> [!WARNING]
> In `getArgs()` ra log rất tiện và rất nguy hiểm: phương thức `login(email, password)` sẽ đưa mật khẩu vào file log. Hãy chọn đích danh thứ cần ghi.

---

## 4. Dùng lại và kết hợp pointcut

Biểu thức lặp lại nhiều lần thì đặt tên cho nó bằng `@Pointcut`. Kết hợp bằng `&&`, `||`, `!`:

```java
// CustomerDao.java
package com.example.demo;

import org.springframework.stereotype.Repository;

@Repository
public class CustomerDao {
    private String name = "mặc định";

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public void save() { System.out.println("  lưu " + name); }
    public void delete() { System.out.println("  xóa " + name); }
}
```

```java
// DaoPointcuts.java
package com.example.demo;

import org.aspectj.lang.annotation.Pointcut;

public class DaoPointcuts {

    @Pointcut("within(com.example.demo.CustomerDao)")
    public void anyDaoMethod() { }

    @Pointcut("execution(* get*(..))")
    public void getter() { }

    @Pointcut("execution(* set*(..))")
    public void setter() { }

    @Pointcut("anyDaoMethod() && !(getter() || setter())")
    public void realWork() { }
}
```

```java
// DaoLogAspect.java
package com.example.demo;

import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class DaoLogAspect {

    @Before("com.example.demo.DaoPointcuts.realWork()")
    public void log(JoinPoint call) {
        System.out.println("ghi log: " + call.getSignature().getName());
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        CustomerDao dao = SpringApplication.run(DemoApplication.class, args).getBean(CustomerDao.class);
        dao.setName("An");
        dao.getName();
        dao.save();
        dao.delete();
    }
}
```

**Kết quả:**

```text
ghi log: save
  lưu An
ghi log: delete
  xóa An
```

`getName` và `setName` không bị ghi log. Phương thức mang `@Pointcut` luôn **rỗng**, nó chỉ là cái tên để gọi lại. Gom chúng vào một class riêng thì nhiều aspect dùng chung được.

---

## 5. Nhiều aspect: ai chạy trước?

Đặt `@Order` trên **class** aspect. Số nhỏ đứng **ngoài cùng**, giống các lớp vỏ củ hành: vào trước, ra sau.

```java
// DemoApplication.java
package com.example.demo;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).getBean(PayService.class).pay();
    }
}

@Service
class PayService {
    public void pay() { System.out.println("      trả tiền"); }
}

@Aspect @Component @Order(1)
class SecurityAspect {
    @Around("bean(payService)")
    public Object check(ProceedingJoinPoint call) throws Throwable {
        System.out.println("bảo mật: vào");
        Object result = call.proceed();
        System.out.println("bảo mật: ra");
        return result;
    }
}

@Aspect @Component @Order(2)
class TimingAspect {
    @Around("bean(payService)")
    public Object time(ProceedingJoinPoint call) throws Throwable {
        System.out.println("   đo giờ: vào");
        Object result = call.proceed();
        System.out.println("   đo giờ: ra");
        return result;
    }
}
```

**Kết quả:**

```text
bảo mật: vào
   đo giờ: vào
      trả tiền
   đo giờ: ra
bảo mật: ra
```

![Các aspect bọc nhau như vỏ củ hành, số nhỏ ở ngoài cùng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/11-order.png)

Không ghi `@Order` thì thứ tự **không được bảo đảm**. Kiểm tra quyền nên ở ngoài cùng, để không tốn công làm việc khác cho một lời gọi sẽ bị từ chối.

> [!NOTE]
> `@Transactional` cũng là một lớp vỏ, mặc định ở **trong cùng** (số thứ tự lớn nhất). Aspect có ghi `@Order` vì vậy nằm ngoài transaction: khi `@AfterReturning` của nó chạy thì dữ liệu đã được commit.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Khi nào aspect im lặng không chạy?

Spring AOP dựa vào **proxy**, nên chỉ thấy lời gọi **từ ngoài đi qua proxy**:

```java
// DemoApplication.java
package com.example.demo;

import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ReportService service = SpringApplication.run(DemoApplication.class, args).getBean(ReportService.class);
        System.out.println("-- gọi từ ngoài");
        service.one();
        System.out.println("-- gọi qua phương thức khác trong cùng class");
        service.all();
        System.out.println("-- tự new");
        new ReportService().one();
    }
}

@Service
class ReportService {
    public void one() { System.out.println("   làm một báo cáo"); }
    public void all() { one(); }
}

@Aspect @Component
class CountAspect {
    @Before("execution(* com.example.demo.ReportService.one())")
    public void count() { System.out.println("   [aspect] đếm 1"); }
}
```

**Kết quả:**

```text
-- gọi từ ngoài
   [aspect] đếm 1
   làm một báo cáo
-- gọi qua phương thức khác trong cùng class
   làm một báo cáo
-- tự new
   làm một báo cáo
```

| Trường hợp | Vì sao không chạy | Cách sửa |
| :--- | :--- | :--- |
| Gọi `this.one()` trong cùng class | Không đi qua proxy | Tách `one` sang class khác |
| Object tự `new` | Không phải bean | Lấy từ Spring |
| Phương thức `private` | Proxy là class con, không ghi đè được | Để mức package trở lên |
| Phương thức hoặc class `final` | Như trên | Bỏ `final` |
| Aspect thiếu `@Component` | `@Aspect` **không** làm nó thành bean | Thêm `@Component` |
| Pointcut viết sai tên | Không có gì để khớp, và **không báo lỗi** | Viết test, hoặc dùng nhãn |

### 6.2. Spring AOP và AspectJ khác gì?

| | Spring AOP | AspectJ đầy đủ |
| :--- | :--- | :--- |
| Cách gắn | Proxy, lúc chạy | Sửa bytecode, lúc biên dịch hoặc nạp class |
| Chen vào đâu được | Phương thức của bean | Cả constructor, thuộc tính, phương thức `private`, gọi nội bộ |
| Cài đặt | Thêm starter | Thêm bộ biên dịch hoặc agent |
| Dùng khi | **99% dự án** | Có nhu cầu rất đặc biệt |

Spring AOP **mượn** cách viết nhãn và pointcut của AspectJ, nên hai cái tên hay bị lẫn.

### 6.3. JDK proxy và CGLIB

Spring Boot mặc định dùng **CGLIB** (tạo class con), kể cả khi class có interface. Nhờ vậy tiêm theo class cụ thể hay theo interface đều được. Với Spring thuần, class có interface sẽ dùng JDK proxy, khi đó tiêm theo class cụ thể sẽ lỗi.

### 6.4. AOP có làm chậm không?

Mỗi lần đi qua proxy tốn khoảng dưới một phần triệu giây, không đáng kể so với một câu SQL. Cái làm chậm là **việc bạn làm trong advice**, như ghi database đồng bộ ở mỗi lời gọi.

### 6.5. Khi nào không nên dùng AOP?

Khi đó là **nghiệp vụ**. "Đặt hàng xong thì trừ kho" phải viết rõ trong service. Giấu vào aspect thì người đọc `OrderService` không bao giờ biết kho bị trừ ở đâu.

---

## 7. Đoán kết quả

### 7.1. Kết quả có đổi không?

```java
// DemoApplication.java
package com.example.demo;

import org.aspectj.lang.annotation.AfterReturning;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        NameService service = SpringApplication.run(DemoApplication.class, args).getBean(NameService.class);
        System.out.println(service.one());
        System.out.println(service.many());
    }
}

@Service
class NameService {
    public String one() { return "an"; }
    public List<String> many() { return new ArrayList<>(List.of("an", "chi")); }
}

@Aspect @Component
class UpperAspect {
    @AfterReturning(pointcut = "execution(String com.example.demo.NameService.*())", returning = "result")
    public void one(String result) { result = result.toUpperCase(); }

    @AfterReturning(pointcut = "execution(java.util.List com.example.demo.NameService.*())", returning = "result")
    public void many(List<String> result) { result.replaceAll(String::toUpperCase); }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
an
[AN, CHI]
```

`@AfterReturning` không thay được **object trả về**, nên `one` vẫn là `an`. Nhưng nó sửa được **bên trong** object, như danh sách. Muốn thay hẳn kết quả thì phải dùng `@Around`. (Java truyền tham trị, xem [bài này](../../java-core/basics/06-pass-by-value.md).)

</details>

### 7.2. In ra gì?

```java
// DemoApplication.java
package com.example.demo;

import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        Door door = SpringApplication.run(DemoApplication.class, args).getBean(Door.class);
        try {
            door.open();
        } catch (IllegalStateException e) {
            System.out.println("nhận: " + e.getMessage());
        }
    }
}

@Service
class Door {
    public void open() { System.out.println("cửa mở"); }
}

@Aspect @Component
class Guard {
    @Before("bean(door)")
    public void check() { throw new IllegalStateException("không có thẻ"); }

    @After("bean(door)")
    public void clean() { System.out.println("dọn"); }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
nhận: không có thẻ
```

`@Before` ném lỗi thì phương thức gốc **không chạy**, nên không có "cửa mở". Điều bất ngờ là "dọn" cũng không in. Trong cùng một aspect, `@Before` nằm **ngoài** `@After`: bảo vệ chặn ngay từ cửa thì lao công chưa vào ca. `@After` chỉ giống `finally` tính từ lúc đã qua được `@Before`.

</details>

---

## 8. Ví dụ tổng hợp

Ba aspect cho dịch vụ đặt lịch, mỗi cái một nhãn riêng: kiểm tra quyền, chống bấm hai lần, và tự thử lại khi lỗi tạm thời.

```java
// support/RequiresRole.java
package com.example.demo.support;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RequiresRole { String value(); }
```

```java
// support/Idempotent.java
package com.example.demo.support;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Idempotent { }
```

```java
// support/RetryOnFailure.java
package com.example.demo.support;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RetryOnFailure { int times() default 3; }
```

```java
// support/RoleAspect.java
package com.example.demo.support;

import jakarta.servlet.http.HttpServletRequest;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.core.annotation.Order;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Component;
import org.springframework.web.server.ResponseStatusException;

@Aspect
@Component
@Order(1)
public class RoleAspect {

    private final HttpServletRequest request;

    public RoleAspect(HttpServletRequest request) {
        this.request = request;                          // proxy, luôn trỏ tới request hiện tại
    }

    @Before("@annotation(required)")
    public void check(RequiresRole required) {
        if (!required.value().equals(request.getHeader("X-Role"))) {
            throw new ResponseStatusException(HttpStatus.FORBIDDEN);
        }
    }
}
```

```java
// support/IdempotentAspect.java
package com.example.demo.support;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@Aspect
@Component
@Order(2)
public class IdempotentAspect {

    private final Map<List<Object>, Object> done = new ConcurrentHashMap<>();

    @Around("@annotation(com.example.demo.support.Idempotent)")
    public Object once(ProceedingJoinPoint call) throws Throwable {
        List<Object> key = List.of(call.getSignature().toLongString(), List.of(call.getArgs()));
        Object old = done.get(key);
        if (old != null) {
            System.out.println("đã làm rồi, trả lại kết quả cũ");
            return old;
        }
        Object result = call.proceed();
        done.put(key, result);
        return result;
    }
}
```

```java
// support/RetryAspect.java
package com.example.demo.support;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;

@Aspect
@Component
@Order(3)
public class RetryAspect {

    @Around("@annotation(retry)")
    public Object again(ProceedingJoinPoint call, RetryOnFailure retry) throws Throwable {
        for (int attempt = 1; ; attempt++) {
            try {
                return call.proceed();
            } catch (IllegalStateException e) {
                System.out.println("lần " + attempt + " lỗi: " + e.getMessage());
                if (attempt == retry.times()) {
                    throw e;
                }
            }
        }
    }
}
```

```java
// BookingService.java
package com.example.demo;

import com.example.demo.support.Idempotent;
import com.example.demo.support.RequiresRole;
import com.example.demo.support.RetryOnFailure;
import org.springframework.stereotype.Service;

import java.util.concurrent.atomic.AtomicInteger;

@Service
public class BookingService {

    private final AtomicInteger calls = new AtomicInteger();

    @RequiresRole("MEMBER")
    @Idempotent
    @RetryOnFailure(times = 3)
    public String book(String slot, String member) {
        if (calls.incrementAndGet() == 1) {
            throw new IllegalStateException("máy chủ lịch đang bận");
        }
        System.out.println("đặt " + slot + " cho " + member);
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
{"timestamp":"2026-12-25T20:12:06.435Z","status":403,"error":"Forbidden","path":"/bookings"}
$ curl -H "X-Role: MEMBER" -X POST "localhost:8080/bookings?slot=7h&member=An"
Đã đặt 7h
$ curl -H "X-Role: MEMBER" -X POST "localhost:8080/bookings?slot=7h&member=An"
Đã đặt 7h
```

**Cửa sổ chạy ứng dụng in ra:**

```text
lần 1 lỗi: máy chủ lịch đang bận
đặt 7h cho An
đã làm rồi, trả lại kết quả cũ
```

Đọc `BookingService` chỉ thấy đúng việc đặt lịch, kèm ba nhãn nói rõ nó được bảo vệ thế nào. Trong dự án thật: quyền dùng `@PreAuthorize` của Spring Security, thử lại dùng `@Retryable` của Spring Framework 7, còn chống trùng thì phải lưu ở database hoặc Redis thay vì `Map` trong bộ nhớ.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Aspect không chạy, không báo lỗi | Thiếu `@Component`, thiếu starter, hoặc pointcut sai | Kiểm tra lần lượt ba thứ đó |
| Phương thức trả về `null` sau khi thêm aspect | `@Around` quên `return` | `return call.proceed();` |
| `NullPointerException` khi phương thức trả về `int` | `@Around` trả về `null` cho kiểu nguyên thủy | Như trên |
| Lỗi biến mất, người dùng thấy thành công | `@Around` bắt ngoại lệ rồi không ném lại | Ném lại, hoặc dùng `@AfterThrowing` |
| `error at ::0 can't find referenced pointcut` | Gọi sai tên phương thức `@Pointcut` | Ghi đủ `package.Class.tên()` |
| `warning no match for this type name` | Sai package hoặc tên class trong pointcut | Sửa, hoặc chuyển sang nhãn |
| Ứng dụng khởi động lỗi lạ sau khi viết `execution(* *(..))` | Chen vào cả bean của Spring | Giới hạn bằng package của mình |

---

## 10. Tóm tắt nhanh

- **Aspect** gom việc phụ. **Advice** là việc và thời điểm. **Pointcut** là chỗ áp dụng.
- `@Before` chặn được. `@AfterReturning` xem kết quả. `@AfterThrowing` xem lỗi. `@After` như `finally`. `@Around` làm được tất cả.
- Chọn loại **yếu nhất** đủ dùng. Với `@Around`, nhớ `return call.proceed()`.
- `execution(kiểu-trả-về package.Class.tên(tham-số))`, `*` là một phần, `..` là tùy ý.
- Pointcut theo **nhãn tự tạo** dễ đọc và bền nhất.
- `@Order` trên class: số nhỏ ở ngoài cùng.
- Chỉ chạy khi lời gọi **đi qua proxy** từ bên ngoài.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Đọc pointcut

Mỗi biểu thức khớp với phương thức nào của class `com.shop.CartService`?

```java
public int total() { }
public void add(String item) { }
public void addAll(List<String> items) { }
int count() { }
```

1. `execution(public * com.shop.CartService.*(..))`
2. `execution(* com.shop.CartService.add(..))`
3. `execution(int com.shop..*.*())`
4. `execution(* com.shop.CartService.add*(*))`

<details>
<summary><b>Xem đáp án</b></summary>

1. `total`, `add`, `addAll`. `count` không `public`.
2. Chỉ `add`. Không có dấu `*` sau tên nên `addAll` không khớp.
3. `total` và `count`: trả về `int`, không tham số.
4. `add` và `addAll`: dấu `*` trong ngoặc là **đúng một** tham số bất kỳ.

</details>

### 11.2. Vừa: Cảnh báo phương thức chậm

Viết nhãn `@SlowWarning(millis = 100)`. Phương thức nào chạy quá ngưỡng thì in cảnh báo. Phương thức nhanh thì không in gì. Kết quả vẫn phải trả về đúng:

```text
nhanh
CẢNH BÁO: slow quá 100 ms
chậm
```

<details>
<summary><b>Gợi ý</b></summary>

Cần đo trước và sau, nên phải dùng `@Around`. Dừng đồng hồ trong `finally` để lỗi cũng được đo.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SearchService service = SpringApplication.run(DemoApplication.class, args).getBean(SearchService.class);
        System.out.println(service.quick());
        System.out.println(service.slow());
    }
}

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@interface SlowWarning { long millis(); }

@Service
class SearchService {
    @SlowWarning(millis = 100)
    public String quick() { return "nhanh"; }

    @SlowWarning(millis = 100)
    public String slow() {
        try { Thread.sleep(300); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        return "chậm";
    }
}

@Aspect
@Component
class SlowWarningAspect {
    @Around("@annotation(warning)")
    public Object watch(ProceedingJoinPoint call, SlowWarning warning) throws Throwable {
        long start = System.nanoTime();
        try {
            return call.proceed();
        } finally {
            long millis = (System.nanoTime() - start) / 1_000_000;
            if (millis > warning.millis()) {
                System.out.println("CẢNH BÁO: " + call.getSignature().getName() + " quá " + warning.millis() + " ms");
            }
        }
    }
}
```

</details>

### 11.3. Khó: Che dữ liệu nhạy cảm khi ghi log

Viết aspect ghi log tham số của mọi phương thức có nhãn `@LogCall`. Tham số nào có nhãn `@Sensitive` thì in `***`. Gọi `login("an@shop.vn", "bi-mat-123")`:

```text
login(email=an@shop.vn, password=***)
```

<details>
<summary><b>Gợi ý</b></summary>

`((MethodSignature) call.getSignature()).getMethod().getParameters()` cho mảng `Parameter`. Mỗi `Parameter` có `isAnnotationPresent(...)`, cùng vị trí với `call.getArgs()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.aspectj.lang.reflect.MethodSignature;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.Parameter;
import java.util.ArrayList;
import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).getBean(LoginService.class).login("an@shop.vn", "bi-mat-123");
    }
}

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@interface LogCall { }

@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
@interface Sensitive { }

@Service
class LoginService {
    @LogCall
    public boolean login(String email, @Sensitive String password) { return true; }
}

@Aspect
@Component
class LogCallAspect {
    @Before("@annotation(com.example.demo.LogCall)")
    public void log(JoinPoint call) {
        Parameter[] parameters = ((MethodSignature) call.getSignature()).getMethod().getParameters();
        List<String> parts = new ArrayList<>();
        for (int i = 0; i < parameters.length; i++) {
            Object value = parameters[i].isAnnotationPresent(Sensitive.class) ? "***" : call.getArgs()[i];
            parts.add(parameters[i].getName() + "=" + value);
        }
        System.out.println(call.getSignature().getName() + "(" + String.join(", ", parts) + ")");
    }
}
```

</details>

---

## 12. Câu hỏi ôn tập

### Từ vựng

<details>
<summary><b>Câu 1:</b> Aspect, advice và pointcut khác nhau thế nào?</summary>

Aspect là class gom việc phụ, advice là việc cần làm cùng thời điểm, pointcut là biểu thức chọn chỗ áp dụng.

</details>

<details>
<summary><b>Câu 2:</b> Join point trong Spring AOP là gì?</summary>

Một lời gọi phương thức của bean mà advice có thể chen vào.

</details>

<details>
<summary><b>Câu 3:</b> Loại công việc nào hợp với AOP?</summary>

Việc phụ lặp lại ở nhiều nơi: ghi log, đo thời gian, kiểm tra quyền, transaction, cache.

</details>

<details>
<summary><b>Câu 4:</b> Loại công việc nào không nên đặt trong AOP?</summary>

Nghiệp vụ, ví dụ trừ kho khi đặt hàng, vì người đọc service sẽ không thấy.

</details>

### Năm advice

<details>
<summary><b>Câu 5:</b> <code>@Before</code> có ngăn được phương thức gốc chạy không?</summary>

Có, bằng cách ném ngoại lệ.

</details>

<details>
<summary><b>Câu 6:</b> <code>@AfterReturning</code> khác <code>@After</code> thế nào?</summary>

`@AfterReturning` chỉ chạy khi không có lỗi. `@After` chạy dù phương thức gốc thành công hay ném lỗi, giống `finally`.

</details>

<details>
<summary><b>Câu 7:</b> <code>@AfterThrowing</code> có nuốt được ngoại lệ không?</summary>

Không. Nó xem được lỗi nhưng nơi gọi vẫn nhận lỗi đó.

</details>

<details>
<summary><b>Câu 8:</b> Muốn thay hẳn giá trị trả về thì dùng advice nào?</summary>

`@Around`, vì `@AfterReturning` không thay được object trả về.

</details>

<details>
<summary><b>Câu 9:</b> <code>@AfterReturning</code> có sửa được nội dung một <code>List</code> trả về không?</summary>

Có, vì nó giữ tham chiếu tới chính danh sách đó. Nhưng cách này khó đọc, nên tránh.

</details>

<details>
<summary><b>Câu 10:</b> Quên gọi <code>proceed()</code> trong <code>@Around</code> thì sao?</summary>

Phương thức gốc không chạy, và không có thông báo gì.

</details>

<details>
<summary><b>Câu 11:</b> Quên <code>return</code> kết quả của <code>proceed()</code> thì sao?</summary>

Nơi gọi nhận `null`, hoặc bị lỗi nếu kiểu trả về là `int`.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao nên chọn loại advice yếu nhất đủ dùng?</summary>

Ít chỗ để sai hơn. `@Before` không thể làm mất kết quả hay nuốt lỗi, còn `@Around` thì có thể.

</details>

<details>
<summary><b>Câu 13:</b> Thứ tự các advice trong một aspect khi phương thức thành công?</summary>

`@Around` phần đầu, `@Before`, phương thức gốc, `@AfterReturning`, `@After`, `@Around` phần cuối.

</details>

### Pointcut

<details>
<summary><b>Câu 14:</b> <code>execution(* com.shop.service.*.*(..))</code> nghĩa là gì?</summary>

Mọi phương thức, mọi kiểu trả về, mọi tham số, của mọi class nằm ngay trong package `service`.

</details>

<details>
<summary><b>Câu 15:</b> Muốn tính cả package con thì viết thế nào?</summary>

Dùng hai dấu chấm: `com.shop.service..*.*(..)`.

</details>

<details>
<summary><b>Câu 16:</b> <code>(..)</code>, <code>(*)</code> và <code>()</code> khác nhau thế nào?</summary>

`(..)` là số tham số tùy ý, `(*)` là đúng một tham số, `()` là không có tham số.

</details>

<details>
<summary><b>Câu 17:</b> <code>execution(* add(..))</code> có khớp <code>addAll</code> không?</summary>

Không. Phải viết `add*`.

</details>

<details>
<summary><b>Câu 18:</b> <code>@annotation(audited)</code> trong đó <code>audited</code> viết thường nghĩa là gì?</summary>

Là tên tham số của advice. Spring dựa vào kiểu của tham số để biết phải tìm nhãn nào, rồi đưa nhãn đó vào.

</details>

<details>
<summary><b>Câu 19:</b> <code>within</code> dùng khi nào?</summary>

Khi chọn theo class hoặc package mà không quan tâm tên phương thức.

</details>

<details>
<summary><b>Câu 20:</b> <code>@Pointcut</code> để làm gì?</summary>

Đặt tên cho một biểu thức để dùng lại và kết hợp bằng `&&`, `||`, `!`.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao nên chọn theo nhãn tự tạo?</summary>

Nhìn phương thức là biết có aspect, và đổi tên class hay package không làm hỏng.

</details>

### Thứ tự và thông tin lời gọi

<details>
<summary><b>Câu 22:</b> Hai aspect <code>@Order(1)</code> và <code>@Order(2)</code>, cái nào chạy phần đầu trước?</summary>

`@Order(1)`. Nó nằm ngoài cùng nên vào trước và ra sau.

</details>

<details>
<summary><b>Câu 23:</b> Không ghi <code>@Order</code> thì sao?</summary>

Thứ tự không được bảo đảm, có thể đổi giữa các lần chạy.

</details>

<details>
<summary><b>Câu 24:</b> Lấy tên phương thức và tham số đang được gọi bằng gì?</summary>

`JoinPoint`: `getSignature()` và `getArgs()`.

</details>

<details>
<summary><b>Câu 25:</b> Ghi mọi tham số ra log có rủi ro gì?</summary>

Lộ mật khẩu, mã xác thực, thông tin cá nhân trong file log.

</details>

<details>
<summary><b>Câu 26:</b> Aspect của bạn thường nằm trong hay ngoài transaction?</summary>

Ngoài, nếu có ghi `@Order`, vì `@Transactional` mặc định là lớp trong cùng.

</details>

### Giới hạn

<details>
<summary><b>Câu 27:</b> Vì sao gọi phương thức trong cùng class thì aspect không chạy?</summary>

Lời gọi đi thẳng qua `this`, không qua proxy.

</details>

<details>
<summary><b>Câu 28:</b> Phương thức <code>private</code> và <code>final</code> có gắn được aspect không?</summary>

Không, vì proxy là class con, không ghi đè được chúng.

</details>

<details>
<summary><b>Câu 29:</b> <code>@Aspect</code> mà thiếu <code>@Component</code> thì sao?</summary>

Aspect không phải bean nên không có tác dụng, và không có thông báo.

</details>

<details>
<summary><b>Câu 30:</b> Spring AOP khác AspectJ đầy đủ ở điểm nào?</summary>

Spring AOP dùng proxy lúc chạy, chỉ chen vào phương thức của bean. AspectJ sửa bytecode nên chen được vào cả constructor, thuộc tính và lời gọi nội bộ.

</details>

---

| [« Bài 10: Custom Starter](./10-custom-starter.md) | [Về đầu trang](#bài-11-aop-chuyên-sâu-advice--pointcut) | [Spring Data, bài 1: EntityManager »](../data/01-entity-manager-and-persistence-context.md) |
| :--- | :---: | ---: |
