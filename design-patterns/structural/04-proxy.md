# Bài 4: Proxy, người đại diện đứng chặn trước cửa

> **Design Patterns · Nhóm cấu trúc (Structural) · Bài 4/4**
>
> Bạn viết `@Transactional` lên một phương thức, và tự nhiên transaction được mở, được đóng, lỗi thì tự quay lại. Bạn chưa hề viết dòng nào làm chuyện đó. Ai làm? Một **proxy**: một đối tượng đóng giả làm service của bạn, đứng chặn ở trước, làm việc của nó rồi mới cho vào gặp service thật. Hiểu Proxy là hiểu được phần "phép thuật" của Spring, và tránh được cái bẫy nổi tiếng nhất của nó.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu proxy là gì, vì sao nơi gọi không phân biệt được thật và giả
- [x] Viết được bốn loại proxy: hoãn tạo, kiểm tra quyền, nhớ kết quả, ghi log
- [x] Dùng proxy động của Java để viết một lần cho mọi interface
- [x] Giải thích được `@Transactional` hoạt động thế nào, và vì sao **tự gọi** thì mất tác dụng
- [x] Phân biệt Proxy với Decorator khi sơ đồ giống hệt nhau

**Bản đồ bài học:**

```mermaid
mindmap
  root((Proxy))
    Ý tưởng
      Cùng interface
      Đứng trước đối tượng thật
    Bốn loại
      Hoãn tạo
      Kiểm tra quyền
      Nhớ kết quả
      Ghi log
    Proxy động
      Viết một lần
      InvocationHandler
    Trong Spring
      Transactional
      Cacheable
    Bẫy
      Tự gọi chính mình
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **cô thư ký của giám đốc**. Ai gọi tới cũng gặp cô trước. Cô quyết định có nối máy không.
> 2. Khi dạy, cho học viên viết hai proxy tay cho hai interface khác nhau. Họ sẽ tự than "sao chép đi chép lại vậy", đúng lúc giới thiệu proxy động.
> 3. Phần quan trọng nhất cho người học Spring là **mục 6**. Rất nhiều người đi làm hai ba năm vẫn dính bẫy tự gọi.

> [!NOTE]
> **Kiến thức cần có trước:** [Interface](../../java-core/oop/08-interface.md), [Decorator](./02-decorator.md). Mục 5 cần biết sơ về [reflection](../../java-core/annotations-and-reflection/02-reflection.md), chưa biết thì đọc lướt vẫn hiểu ý.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ có phần kết quả đều đã được biên dịch và chạy thật bằng JDK 21, ví dụ có Spring thì chạy với Spring Framework 7 (muốn tự chạy thì dán vào một project Spring Boot).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bài toán: thêm kiểm tra mà không sửa](#1-bài-toán-thêm-kiểm-tra-mà-không-sửa)
2. [Viết Proxy](#2-viết-proxy)
3. [Bốn loại proxy](#3-bốn-loại-proxy)
4. [Vấn đề của proxy viết tay](#4-vấn-đề-của-proxy-viết-tay)
5. [Proxy động: viết một lần cho tất cả](#5-proxy-động-viết-một-lần-cho-tất-cả)
6. [Proxy trong Spring, và cái bẫy tự gọi](#6-proxy-trong-spring-và-cái-bẫy-tự-gọi)
7. [Khi nào dùng, khi nào không?](#7-khi-nào-dùng-khi-nào-không)
8. [Phân biệt Proxy với Decorator](#8-phân-biệt-proxy-với-decorator)
9. [Ví dụ tổng hợp: proxy động đọc annotation](#9-ví-dụ-tổng-hợp-proxy-động-đọc-annotation)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn gọi điện tới công ty, xin gặp giám đốc. Người nhấc máy là **cô thư ký**.

- *"Dạ công ty ABC xin nghe."* Với bạn, đây là "gọi được cho giám đốc rồi".
- Người bán bảo hiểm gọi: cô nói giám đốc đang bận. Giám đốc **không hề biết** có cuộc gọi đó.
- Có người hỏi giờ mở cửa: cô trả lời luôn, không cần làm phiền giám đốc.
- Đối tác quan trọng gọi: cô ghi vào sổ "9 giờ, anh Minh gọi", rồi nối máy.
- Giám đốc chưa tới công ty: cô bảo "anh chờ chút", rồi mới gọi giám đốc tới.

![Mọi cuộc gọi đều qua thư ký: chặn người bán hàng, tự trả lời câu dễ, ghi sổ rồi mới nối máy cho giám đốc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/proxy-story.png)

Cô thư ký là một **proxy**. Cô dùng **cùng số điện thoại**, trả lời **cùng một kiểu**, nên người gọi không cần biết mình đang nói chuyện với ai. Và cô làm được bốn việc: chặn, trả lời thay, ghi sổ, gọi giám đốc tới khi cần. Bốn việc đó chính là bốn loại proxy ở mục 3.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Proxy** | Đối tượng đóng thế, cùng interface, đứng trước đối tượng thật | Cô thư ký |
| **Real Subject (đối tượng thật)** | Đối tượng làm việc chính | Giám đốc |
| **Subject** | Interface chung của cả hai | "Người nghe máy" |
| **Lazy (hoãn lại)** | Chờ tới khi thật sự cần mới làm | Có khách mới gọi giám đốc tới |
| **Dynamic proxy (proxy động)** | Proxy do Java tự sinh ra lúc đang chạy | Thư ký thuê ngoài, công ty nào cũng làm được |
| **Self-invocation (tự gọi)** | Một phương thức gọi phương thức khác của chính đối tượng đó | Giám đốc tự nói chuyện với mình, thư ký không biết |
| **CGLIB** | Công cụ sinh proxy bằng cách tạo lớp con | Người đóng thế giống tới từng chi tiết |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết được bốn loại proxy bằng tay |
| **Lần hai** | 6, 7, 8 | Hiểu @Transactional, tránh bẫy tự gọi, phân biệt với Decorator |
| **Khi ôn phỏng vấn** | 4, 5, 9 | Viết được proxy động |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bài toán: thêm kiểm tra mà không sửa

Có `DocumentStore` đang chạy tốt. Yêu cầu mới: chỉ quản lý mới được xóa. Cách nghĩ tới đầu tiên là thêm `if` vào `delete`:

```java
class DocumentStore {
    void delete(String user, String name) {
        if (!user.equals("boss")) {
            throw new SecurityException("...");
        }
        System.out.println("deleted " + name);
    }
}
```

Được, nhưng:

- Lớp lưu tài liệu giờ phải biết ai là quản lý. Hai chuyện không liên quan nằm chung.
- Mười lớp khác cũng cần kiểm tra quyền thì chép mười lần.
- Nếu đây là lớp của thư viện thì không sửa được.

Điều ta muốn: đặt một **người gác cửa** ở trước, còn `DocumentStore` không hay biết gì.

---

## 2. Viết Proxy

```java
interface DocumentStore {                                          // Subject
    String read(String name);

    void delete(String name);
}

class RealDocumentStore implements DocumentStore {                 // đối tượng thật, không biết gì về quyền
    public String read(String name) {
        return "content of " + name;
    }

    public void delete(String name) {
        System.out.println("   (real store) deleted " + name);
    }
}

class SecuredDocumentStore implements DocumentStore {              // proxy: CÙNG interface
    private final DocumentStore real;                              // giữ đối tượng thật
    private final String user;

    SecuredDocumentStore(DocumentStore real, String user) {
        this.real = real;
        this.user = user;
    }

    public String read(String name) {
        return real.read(name);                                    // ai đọc cũng được: cho qua
    }

    public void delete(String name) {
        if (!user.equals("boss")) {
            throw new SecurityException(user + " cannot delete");  // chặn lại, đối tượng thật không hay biết
        }
        real.delete(name);
    }
}

public class Main {
    static void cleanUp(DocumentStore store) {                     // không biết mình cầm thật hay giả
        System.out.println(store.read("plan.txt"));
        try {
            store.delete("plan.txt");
        } catch (SecurityException e) {
            System.out.println("blocked: " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        cleanUp(new SecuredDocumentStore(new RealDocumentStore(), "intern"));
        cleanUp(new SecuredDocumentStore(new RealDocumentStore(), "boss"));
    }
}
```

**Kết quả:**

```text
content of plan.txt
blocked: intern cannot delete
content of plan.txt
   (real store) deleted plan.txt
```

Khung của mọi proxy:

```mermaid
classDiagram
    direction LR
    class DocumentStore {
        <<interface>>
        +read(name) String
        +delete(name)
    }
    class RealDocumentStore
    class SecuredDocumentStore {
        -DocumentStore real
        -String user
    }
    Main --> DocumentStore
    DocumentStore <|.. RealDocumentStore
    DocumentStore <|.. SecuredDocumentStore
    SecuredDocumentStore o--> DocumentStore : đứng trước
```

Có thấy quen không? Đúng, sơ đồ này **giống hệt** Decorator. Khác nhau ở đâu thì xem mục 8.

---

## 3. Bốn loại proxy

### 3.1. Hoãn tạo (virtual proxy)

Đối tượng thật rất nặng, mà có khi không ai dùng. Proxy nhẹ đứng thay, tới khi thật sự cần mới tạo:

```java
interface Photo {
    String title();

    void show();
}

class RealPhoto implements Photo {
    private final String file;

    RealPhoto(String file) {
        this.file = file;
        System.out.println("   loading 20 MB from " + file + " ...");
    }

    public String title() {
        return file;
    }

    public void show() {
        System.out.println("   showing " + file);
    }
}

class LazyPhoto implements Photo {
    private final String file;
    private RealPhoto real;                                 // chưa có gì

    LazyPhoto(String file) {
        this.file = file;
    }

    public String title() {
        return file;                                        // biết sẵn, không cần tải ảnh
    }

    public void show() {
        if (real == null) {
            real = new RealPhoto(file);                     // tới lúc này mới tải
        }
        real.show();
    }
}

public class Main {
    public static void main(String[] args) {
        Photo[] album = {new LazyPhoto("beach.jpg"), new LazyPhoto("cat.jpg"), new LazyPhoto("food.jpg")};
        System.out.println("album opened, titles:");
        for (Photo photo : album) {
            System.out.println("   " + photo.title());
        }
        System.out.println("user taps cat.jpg:");
        album[1].show();
        System.out.println("user taps cat.jpg again:");
        album[1].show();
    }
}
```

**Kết quả:**

```text
album opened, titles:
   beach.jpg
   cat.jpg
   food.jpg
user taps cat.jpg:
   loading 20 MB from cat.jpg ...
   showing cat.jpg
user taps cat.jpg again:
   showing cat.jpg
```

Mở album ba ảnh mà chỉ tải **một** ảnh, đúng cái người dùng bấm. Hibernate dùng chính cách này cho `FetchType.LAZY`: `order.getCustomer()` trả về một proxy, tới khi gọi `getName()` mới chạy câu `SELECT`.

### 3.2. Kiểm tra quyền (protection proxy)

Chính là ví dụ ở mục 2. `@PreAuthorize("hasRole('ADMIN')")` của Spring Security làm theo cách này.

### 3.3. Nhớ kết quả (caching proxy)

Câu hỏi cũ thì trả lời luôn, không phiền đối tượng thật:

```java
import java.util.HashMap;
import java.util.Map;

interface ExchangeRate {
    int vndPer(String currency);
}

class SlowBankRate implements ExchangeRate {
    public int vndPer(String currency) {
        System.out.println("   calling the bank for " + currency + "...");
        return currency.equals("USD") ? 25_000 : 27_000;
    }
}

class CachingRate implements ExchangeRate {
    private final ExchangeRate real;
    private final Map<String, Integer> known = new HashMap<>();

    CachingRate(ExchangeRate real) {
        this.real = real;
    }

    public int vndPer(String currency) {
        return known.computeIfAbsent(currency, real::vndPer);     // có rồi thì khỏi hỏi
    }
}

public class Main {
    public static void main(String[] args) {
        ExchangeRate rate = new CachingRate(new SlowBankRate());
        System.out.println(rate.vndPer("USD"));
        System.out.println(rate.vndPer("USD"));
        System.out.println(rate.vndPer("EUR"));
    }
}
```

**Kết quả:**

```text
   calling the bank for USD...
25000
25000
   calling the bank for EUR...
27000
```

Bản này nhớ **mãi mãi**, mà tỷ giá thì đổi mỗi ngày. Cache thật phải có thời hạn ([bài caching](../../system-design/02-caching.md)). `@Cacheable` của Spring là proxy loại này.

### 3.4. Ghi log, đo giờ (logging proxy)

Ghi lại ai gọi gì, lúc nào, mất bao lâu, rồi cho qua. `@Transactional` cùng họ với loại này: làm một việc **trước**, cho gọi, rồi làm một việc **sau**.

### 3.5. Và loại ở xa (remote proxy)

Đối tượng thật nằm ở **máy khác**. Proxy ở máy này nhận lời gọi, gửi qua mạng, chờ trả lời, rồi đưa lại kết quả, nên code gọi trông như gọi một đối tượng ngay trong máy. Interface có `@HttpExchange` của Spring và `@FeignClient` của Spring Cloud làm như vậy.

![Bốn loại proxy và câu hỏi mỗi loại trả lời: đã cần chưa, có được phép không, hỏi rồi thì trả lời luôn, ghi lại rồi cho qua](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/proxy-kinds.png)

| Loại | Câu proxy tự hỏi | Cho đi tiếp khi nào? |
| :--- | :--- | :--- |
| Hoãn tạo | "Đã thật sự cần chưa?" | Lần đầu cần tới |
| Kiểm tra quyền | "Người này được phép không?" | Có quyền |
| Nhớ kết quả | "Câu này trả lời rồi mà?" | Chưa từng hỏi |
| Ghi log | "Ai vừa gọi?" | Luôn luôn |

---

## 4. Vấn đề của proxy viết tay

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Muốn ghi log cho `DocumentStore` thì viết `LoggingDocumentStore`. Cho `UserService` thì viết `LoggingUserService`. Mỗi interface một lớp, và **mỗi phương thức** đều lặp lại đúng ba dòng: ghi, gọi, ghi.

20 interface, mỗi cái 8 phương thức là 160 phương thức gần như giống hệt nhau. Thêm một tính năng (đo giờ) là thêm 160 nữa.

Cái cần viết chỉ là **một** ý: "với *bất kỳ* phương thức nào, hãy ghi lại rồi cho qua". Java làm được đúng điều này.

---

## 5. Proxy động: viết một lần cho tất cả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

`Proxy.newProxyInstance` nhờ Java **tự sinh** ra một lớp cài đặt interface bạn đưa, ngay lúc chương trình đang chạy. Mọi lời gọi, bất kể phương thức nào, đều đổ về **một** chỗ là `InvocationHandler`:

```java
import java.lang.reflect.InvocationHandler;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Proxy;
import java.util.Arrays;

interface Greeter {
    String greet(String name);
}

interface Calculator {
    int add(int a, int b);

    int divide(int a, int b);
}

public class Main {
    @SuppressWarnings("unchecked")
    static <T> T withLog(T real, Class<T> type) {
        InvocationHandler handler = (proxy, method, args) -> {                 // MỌI lời gọi vào đây
            System.out.println("-> " + method.getName() + Arrays.toString(args));
            try {
                Object result = method.invoke(real, args);                     // gọi đối tượng thật
                System.out.println("<- " + result);
                return result;
            } catch (InvocationTargetException e) {
                System.out.println("<- error: " + e.getCause().getMessage());
                throw e.getCause();                                            // ném lỗi thật, không phải lỗi bọc
            }
        };
        return (T) Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type}, handler);
    }

    public static void main(String[] args) {
        Greeter greeter = withLog(name -> "Hello " + name, Greeter.class);
        greeter.greet("An");

        Calculator calc = withLog(new Calculator() {
            public int add(int a, int b) {
                return a + b;
            }

            public int divide(int a, int b) {
                return a / b;
            }
        }, Calculator.class);
        calc.add(2, 3);
        try {
            calc.divide(1, 0);
        } catch (ArithmeticException e) {
            System.out.println("caller sees: " + e.getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
-> greet[An]
<- Hello An
-> add[2, 3]
<- 5
-> divide[1, 0]
<- error: / by zero
caller sees: ArithmeticException
```

Một phương thức `withLog` dùng cho mọi interface. Cách này được mổ xẻ kỹ, có cả bản Spring tí hon, ở bài [Dynamic proxy](../../java-core/annotations-and-reflection/03-dynamic-proxy.md).

Giới hạn: proxy của Java **chỉ làm được với interface**. Lớp không có interface thì phải dùng CGLIB, tức là sinh ra một **lớp con** rồi ghi đè phương thức. Vì là lớp con nên lớp `final` và phương thức `final`, `private` thì nó bó tay.

---

## 6. Proxy trong Spring, và cái bẫy tự gọi

### 6.1. Bean bạn nhận được không phải lớp bạn viết

Để thấy rõ, ta tự làm một annotation `@Tx` thay cho `@Transactional`, chỉ in chữ ra màn hình (cần thêm starter `spring-boot-starter-aspectj`):

```java
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.EnableAspectJAutoProxy;
import org.springframework.stereotype.Component;

import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
@interface Tx {                                                    // đóng vai @Transactional
}

@Aspect
@Component
@EnableAspectJAutoProxy
class TxAspect {
    @Around("@annotation(Tx)")
    Object around(ProceedingJoinPoint call) throws Throwable {
        System.out.println("   BEGIN");
        try {
            Object result = call.proceed();                        // gọi vào đối tượng thật
            System.out.println("   COMMIT");
            return result;
        } catch (Throwable e) {
            System.out.println("   ROLLBACK");
            throw e;
        }
    }
}

@Component
class OrderService {
    @Tx
    public void pay() {
        System.out.println("   ...paying...");
    }

    public void payAll() {                                         // không có @Tx
        pay();                                                     // tự gọi: this.pay()
    }
}

public class Main {
    public static void main(String[] args) {
        try (var spring = new AnnotationConfigApplicationContext(TxAspect.class, OrderService.class)) {
            OrderService service = spring.getBean(OrderService.class);
            System.out.println("my class?   " + (service.getClass() == OrderService.class));
            System.out.println("a subclass? " + (service.getClass().getSuperclass() == OrderService.class));

            System.out.println("pay():");
            service.pay();
            System.out.println("payAll():");
            service.payAll();
        }
    }
}
```

**Kết quả:**

```text
my class?   false
a subclass? true
pay():
   BEGIN
   ...paying...
   COMMIT
payAll():
   ...paying...
```

Hai dòng đầu cho thấy: thứ Spring đưa cho bạn là một **lớp con** của `OrderService`, do CGLIB sinh ra. Đó là proxy.

### 6.2. Vì sao `payAll()` không có BEGIN?

Nhìn kết quả: gọi thẳng `pay()` thì có `BEGIN`, `COMMIT`. Gọi `payAll()`, mà bên trong nó cũng gọi `pay()`, thì **không có gì cả**.

![Gọi từ ngoài thì đi qua proxy nên có transaction, còn payAll gọi pay bên trong đối tượng thật nên không đi qua proxy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/proxy-self-call.png)

```mermaid
sequenceDiagram
    participant C as Controller
    participant P as Proxy
    participant S as OrderService thật
    C->>P: pay()
    Note over P: BEGIN
    P->>S: pay()
    S-->>P: xong
    Note over P: COMMIT
    C->>P: payAll()
    Note over P: payAll không có @Tx, cho qua
    P->>S: payAll()
    S->>S: this.pay()
    Note over S: this là đối tượng THẬT<br/>không đi qua proxy
```

`pay()` viết trong `payAll()` thật ra là `this.pay()`. Và `this` là **đối tượng thật**, không phải proxy. Giám đốc tự nói chuyện với chính mình thì thư ký làm sao biết mà ghi sổ.

Điều này đúng cho **mọi** annotation chạy bằng proxy: `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize`.

### 6.3. Cách sửa

| Cách | Khi nào |
| :--- | :--- |
| Đặt annotation lên phương thức **được gọi từ ngoài** (`payAll`) | Hay dùng nhất, thường cũng đúng ý nghĩa nhất |
| Tách `pay()` sang một `@Service` khác rồi gọi qua nó | Khi hai việc thật sự cần hai cách xử lý khác nhau |
| Tự quản lý bằng `TransactionTemplate` | Khi chỉ một đoạn nhỏ cần transaction |

> [!CAUTION]
> Bẫy này **không báo lỗi gì**. Code chạy bình thường, chỉ là không có transaction. Tới khi lỗi giữa chừng, dữ liệu bị lưu một nửa, mới phát hiện. Cũng vì proxy là lớp con nên `@Transactional` đặt trên phương thức `private` hoặc `final` là vô tác dụng.

---

## 7. Khi nào dùng, khi nào không?

| Nên dùng | Không nên |
| :--- | :--- |
| Kiểm soát việc gọi: quyền, giới hạn, cache | Chỉ một chỗ cần: viết `if` thẳng vào cho dễ đọc |
| Đối tượng tạo tốn kém, có khi không dùng | Đối tượng nhẹ |
| Cùng một việc cho **rất nhiều** phương thức (proxy động, AOP) | Việc chính của nghiệp vụ: đừng giấu vào proxy |
| Không sửa được lớp gốc | Cần tốc độ tuyệt đối trong vòng lặp cực nóng |

**Được gì:** đối tượng thật chỉ lo việc của nó, việc phụ viết một nơi, bật tắt dễ.

**Mất gì:** khó thấy. Đọc `service.pay()` không biết có gì chạy trước đó. Vết lỗi dài thêm. Và có bẫy tự gọi.

---

## 8. Phân biệt Proxy với Decorator

Sơ đồ giống nhau, code giống nhau. Khác nhau ở ba câu hỏi:

| | Proxy | Decorator |
| :--- | :--- | :--- |
| **Để làm gì?** | **Kiểm soát** đường tới đối tượng thật | **Thêm** tính năng, thêm kết quả |
| **Ai tạo ra đối tượng thật?** | Proxy thường tự tạo, hoặc hệ thống lắp sẵn | Nơi dùng tạo rồi đưa vào |
| **Nơi dùng có biết không?** | Thường **không** | Có, chính nó bọc |
| **Đối tượng thật có được gọi không?** | Có thể **không bao giờ** (bị chặn, trúng cache) | Gần như luôn |
| **Xếp chồng nhiều lớp?** | Ít | Thường xuyên |
| **Ví dụ** | Thư ký, `@Transactional` | Phở thêm trứng, `BufferedReader` |

Mẹo thử nhanh: hỏi *"kết quả trả về có khác đi vì lớp bọc này không?"* Thêm trứng thì giá **khác**: Decorator. Kiểm tra quyền thì nội dung tài liệu **vẫn vậy**, chỉ là có được đọc hay không: Proxy.

Còn với **Adapter**: Adapter **đổi** interface, Proxy **giữ nguyên**.

---

## 9. Ví dụ tổng hợp: proxy động đọc annotation

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Viết công cụ nhỏ: phương thức nào gắn `@Role("...")` thì tự kiểm tra quyền, gắn `@Remember` thì tự nhớ kết quả. Service thật không có dòng nào về hai chuyện đó. Đây chính là cách `@PreAuthorize` và `@Cacheable` làm việc, thu nhỏ lại:

```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Proxy;
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

@Retention(RetentionPolicy.RUNTIME)
@interface Role {
    String value();
}

@Retention(RetentionPolicy.RUNTIME)
@interface Remember {
}

interface SalaryService {
    @Remember
    int total(String department);

    @Role("BOSS")
    void raise(String employee, int amount);
}

class RealSalaryService implements SalaryService {
    public int total(String department) {
        System.out.println("   computing " + department + "...");
        return department.length() * 1_000;
    }

    public void raise(String employee, int amount) {
        System.out.println("   " + employee + " gets +" + amount);
    }
}

class CurrentUser {
    static String role = "STAFF";                                       // dự án thật: lấy từ phiên đăng nhập
}

class Guard {
    @SuppressWarnings("unchecked")
    static <T> T protect(T real, Class<T> type) {
        Map<String, Object> memory = new HashMap<>();
        return (T) Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type}, (proxy, method, args) -> {
            Role role = method.getAnnotation(Role.class);
            if (role != null && !role.value().equals(CurrentUser.role)) {
                throw new SecurityException(method.getName() + " needs " + role.value());
            }
            String key = method.getName() + Arrays.toString(args);
            boolean remember = method.isAnnotationPresent(Remember.class);
            if (remember && memory.containsKey(key)) {
                return memory.get(key);                                 // không gọi đối tượng thật
            }
            try {
                Object result = method.invoke(real, args);
                if (remember) {
                    memory.put(key, result);
                }
                return result;
            } catch (InvocationTargetException e) {
                throw e.getCause();
            }
        });
    }
}

public class Main {
    public static void main(String[] args) {
        SalaryService service = Guard.protect(new RealSalaryService(), SalaryService.class);
        System.out.println(service.total("IT"));
        System.out.println(service.total("IT"));
        try {
            service.raise("An", 500);
        } catch (SecurityException e) {
            System.out.println("blocked: " + e.getMessage());
        }
        CurrentUser.role = "BOSS";
        service.raise("An", 500);
    }
}
```

**Kết quả:**

```text
   computing IT...
2000
2000
blocked: raise needs BOSS
   An gets +500
```

`RealSalaryService` không có một chữ nào về quyền hay cache. Thêm luật cho phương thức mới chỉ là thêm một annotation.

---

## 10. Đoán kết quả

### 10.1. Có tải ảnh không?

Ở mục 3.1, tạo `new LazyPhoto("sea.jpg")`, gọi `title()` ba lần, không gọi `show()`. Ảnh được tải mấy lần?

<details>
<summary><b>Xem đáp án</b></summary>

**Không lần nào.** `title()` trả về tên có sẵn trong proxy. Chỉ `show()` mới cần đối tượng thật.

</details>

### 10.2. Cache kiểu này có đúng không?

```java
@Service
class ProductService {
    @Cacheable("products")
    public Product find(long id) { ... }

    public Product findOrDefault(long id) {
        Product p = find(id);
        return p != null ? p : Product.EMPTY;
    }
}
```

Controller gọi `findOrDefault(1)` một trăm lần. Database bị hỏi mấy lần?

<details>
<summary><b>Xem đáp án</b></summary>

**Một trăm lần.** `find(id)` bên trong là tự gọi, không đi qua proxy, nên `@Cacheable` không có tác dụng. Sửa bằng cách đặt `@Cacheable` lên `findOrDefault`, hoặc tách `find` sang lớp khác.

</details>

### 10.3. Proxy hay Decorator?

Một lớp bọc `HttpClient`, mỗi giây chỉ cho gọi tối đa 5 lần, quá thì ném lỗi.

<details>
<summary><b>Xem đáp án</b></summary>

**Proxy.** Nó kiểm soát việc có được gọi hay không, kết quả trả về không đổi. Đây là loại bảo vệ. Nhưng nếu ai đó gọi nó là "rate limiting decorator" thì cũng không ai cãi, miễn là hiểu nó làm gì.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Gọi phương thức có `@Transactional` từ cùng lớp | Không có transaction, không báo lỗi. Xem mục 6 |
| 2 | Đặt `@Transactional`, `@Cacheable` lên phương thức `private` hoặc `final` | Proxy không ghi đè được, vô tác dụng |
| 3 | Tự `new OrderService()` thay vì nhận bean | Cầm đối tượng thật, không có proxy nào |
| 4 | Proxy động quên bắt `InvocationTargetException` | Nơi gọi nhận một lỗi lạ, bọc mất lỗi thật |
| 5 | Proxy hoãn tạo dùng ở nhiều luồng mà không khóa | Tạo hai lần. Cùng bệnh với Singleton bản lười |
| 6 | Cache trong proxy không có thời hạn | Dữ liệu cũ mãi, và bộ nhớ phình ra |
| 7 | Giấu nghiệp vụ chính vào proxy | Người đọc service không hiểu vì sao kết quả như vậy |
| 8 | Ép kiểu bean về lớp cụ thể khi proxy theo interface | `ClassCastException`. Khai báo theo interface |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Proxy** là đối tượng đóng thế, **cùng interface**, đứng trước để **kiểm soát** đường tới đối tượng thật.
> - **Bốn loại hay gặp:** hoãn tạo, kiểm tra quyền, nhớ kết quả, ghi log. Thêm loại ở xa cho gọi qua mạng.
> - **Proxy động** (`Proxy.newProxyInstance`) viết một lần cho mọi interface. Lớp không có interface thì dùng CGLIB, tức là tạo lớp con.
> - **Spring** dùng proxy cho `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize`.
> - **Bẫy tự gọi:** gọi trong cùng lớp là gọi `this`, không đi qua proxy, annotation mất tác dụng.
> - **Khác Decorator** ở mục đích: Proxy kiểm soát, Decorator thêm tính năng.

**Trả lời phỏng vấn trong 30 giây:** *"Proxy là đối tượng đại diện có cùng interface với đối tượng thật và đứng trước để kiểm soát việc truy cập, ví dụ kiểm tra quyền, hoãn tạo, cache hay ghi log. Spring dùng rất nhiều: khi có @Transactional, bean em nhận được là một proxy, nó mở transaction, gọi vào đối tượng thật rồi commit hoặc rollback. Vì vậy nếu một phương thức gọi phương thức @Transactional khác trong cùng lớp thì không đi qua proxy và annotation không có tác dụng."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Chỉ được đọc

Có `interface Account { int balance(); void withdraw(int amount); }`. Viết `ReadOnlyAccount`: xem số dư thì được, rút tiền thì ném `UnsupportedOperationException`.

<details>
<summary><b>Gợi ý</b></summary>

Cùng interface, giữ đối tượng thật, một phương thức cho qua, một phương thức chặn.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
interface Account {
    int balance();

    void withdraw(int amount);
}

class RealAccount implements Account {
    private int balance = 500;

    public int balance() {
        return balance;
    }

    public void withdraw(int amount) {
        balance -= amount;
    }
}

class ReadOnlyAccount implements Account {
    private final Account real;

    ReadOnlyAccount(Account real) {
        this.real = real;
    }

    public int balance() {
        return real.balance();
    }

    public void withdraw(int amount) {
        throw new UnsupportedOperationException("read only");
    }
}

public class Main {
    public static void main(String[] args) {
        Account real = new RealAccount();
        Account view = new ReadOnlyAccount(real);
        real.withdraw(100);
        System.out.println(view.balance());                  // vẫn thấy số dư mới nhất
        try {
            view.withdraw(100);
        } catch (UnsupportedOperationException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
400
read only
```

</details>

### 13.2. Vừa: Hoãn tạo mà an toàn với nhiều luồng

Viết `LazyReport` cho `interface Report { String text(); }`. Bản thật được tạo qua một `Supplier<Report>`, chỉ tạo **một lần** dù mười luồng cùng gọi `text()`.

<details>
<summary><b>Gợi ý</b></summary>

Đơn giản nhất là đặt `synchronized` lên phương thức lấy bản thật.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.concurrent.atomic.AtomicInteger;
import java.util.function.Supplier;

interface Report {
    String text();
}

class LazyReport implements Report {
    private final Supplier<Report> maker;
    private Report real;

    LazyReport(Supplier<Report> maker) {
        this.maker = maker;
    }

    private synchronized Report real() {
        if (real == null) {
            real = maker.get();
        }
        return real;
    }

    public String text() {
        return real().text();
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger made = new AtomicInteger();
        Report report = new LazyReport(() -> {
            made.incrementAndGet();
            return () -> "monthly report";
        });
        System.out.println("made before use: " + made.get());

        Thread[] threads = new Thread[10];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = new Thread(report::text);
            threads[i].start();
        }
        for (Thread t : threads) {
            t.join();
        }
        System.out.println("made after 10 threads: " + made.get());
        System.out.println(report.text());
    }
}
```

**Kết quả:**

```text
made before use: 0
made after 10 threads: 1
monthly report
```

</details>

### 13.3. Khó: Proxy động tự thử lại

Viết `Retry.wrap(T real, Class<T> type, int times)`: phương thức nào ném `IllegalStateException` thì gọi lại, tối đa `times` lần. Lỗi loại khác thì ném ra ngay.

<details>
<summary><b>Gợi ý</b></summary>

`method.invoke` ném `InvocationTargetException` bọc lỗi thật. Lấy `getCause()` ra để xem là loại nào.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Proxy;

interface PriceApi {
    int price(String item);
}

class Retry {
    @SuppressWarnings("unchecked")
    static <T> T wrap(T real, Class<T> type, int times) {
        return (T) Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type}, (proxy, method, args) -> {
            for (int attempt = 1; ; attempt++) {
                try {
                    return method.invoke(real, args);
                } catch (InvocationTargetException e) {
                    Throwable cause = e.getCause();
                    System.out.println("  attempt " + attempt + ": " + cause.getMessage());
                    if (!(cause instanceof IllegalStateException) || attempt == times) {
                        throw cause;
                    }
                }
            }
        });
    }
}

public class Main {
    public static void main(String[] args) {
        int[] calls = {0};
        PriceApi unstable = item -> {
            calls[0]++;
            if (item.isEmpty()) {
                throw new IllegalArgumentException("empty item");       // lỗi của người gọi: thử lại vô ích
            }
            if (calls[0] < 3) {
                throw new IllegalStateException("timeout");
            }
            return 40;
        };
        PriceApi api = Retry.wrap(unstable, PriceApi.class, 5);
        System.out.println("price = " + api.price("pho"));
        try {
            api.price("");
        } catch (IllegalArgumentException e) {
            System.out.println("gave up at once: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
  attempt 1: timeout
  attempt 2: timeout
price = 40
  attempt 1: empty item
gave up at once: empty item
```

Phân biệt được "lỗi nên thử lại" với "lỗi thử lại cũng vô ích" là điểm quan trọng nhất. Và chỉ tự thử lại những việc **làm hai lần cũng không sao**: hỏi giá thì được, trừ tiền thì không.

</details>

---

## 14. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Proxy là gì?</summary>

Là đối tượng đại diện có cùng interface với đối tượng thật, đứng trước để kiểm soát việc gọi tới nó.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao proxy phải cùng interface với đối tượng thật?</summary>

Để nơi gọi dùng như bình thường, không cần biết mình đang cầm proxy hay đối tượng thật.

</details>

<details>
<summary><b>Câu 3:</b> Ví proxy với ai ngoài đời?</summary>

Cô thư ký của giám đốc: ai gọi cũng gặp cô trước, cô chặn, trả lời thay, ghi sổ hoặc nối máy.

</details>

<details>
<summary><b>Câu 4:</b> Ba vai trong Proxy là gì?</summary>

Subject là interface chung, Real Subject là đối tượng thật, Proxy là người đứng trước.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao không viết thẳng việc kiểm tra quyền vào lớp thật?</summary>

Lớp thật sẽ phải lo hai chuyện không liên quan, đoạn kiểm tra bị chép ở nhiều lớp, và lớp của thư viện thì không sửa được.

</details>

### Các loại

<details>
<summary><b>Câu 6:</b> Virtual proxy làm gì?</summary>

Hoãn việc tạo đối tượng nặng tới khi thật sự cần.

</details>

<details>
<summary><b>Câu 7:</b> Protection proxy làm gì?</summary>

Kiểm tra quyền trước, không đủ quyền thì chặn lại, đối tượng thật không hề được gọi.

</details>

<details>
<summary><b>Câu 8:</b> Caching proxy làm gì?</summary>

Nhớ kết quả cũ, câu nào đã hỏi thì trả lời luôn mà không gọi đối tượng thật.

</details>

<details>
<summary><b>Câu 9:</b> Remote proxy làm gì?</summary>

Đại diện cho một đối tượng ở máy khác, lo việc gửi lời gọi qua mạng và nhận kết quả.

</details>

<details>
<summary><b>Câu 10:</b> <code>FetchType.LAZY</code> của Hibernate liên quan gì tới Proxy?</summary>

Hibernate trả về một virtual proxy, tới khi đọc dữ liệu bên trong mới chạy câu truy vấn.

</details>

<details>
<summary><b>Câu 11:</b> Proxy hoãn tạo dùng trong nhiều luồng cần chú ý gì?</summary>

Phải khóa phần kiểm tra và tạo, nếu không hai luồng có thể cùng tạo ra hai đối tượng.

</details>

### Proxy động

<details>
<summary><b>Câu 12:</b> Proxy viết tay có nhược điểm gì?</summary>

Mỗi interface phải viết một lớp, và mỗi phương thức lặp lại cùng một đoạn.

</details>

<details>
<summary><b>Câu 13:</b> Proxy động của Java là gì?</summary>

Là lớp do Java tự sinh lúc chạy, cài đặt các interface đưa vào, và chuyển mọi lời gọi về một `InvocationHandler`.

</details>

<details>
<summary><b>Câu 14:</b> <code>InvocationHandler</code> nhận được những gì?</summary>

Chính proxy đó, phương thức đang được gọi, và mảng tham số.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao phải bắt <code>InvocationTargetException</code> trong proxy động?</summary>

Vì `method.invoke` bọc lỗi thật trong đó. Phải lấy `getCause()` ném ra để nơi gọi nhận đúng lỗi.

</details>

<details>
<summary><b>Câu 16:</b> Proxy động của Java có giới hạn gì?</summary>

Chỉ làm được với interface.

</details>

<details>
<summary><b>Câu 17:</b> CGLIB làm proxy thế nào?</summary>

Sinh ra một lớp con của lớp gốc và ghi đè các phương thức.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao CGLIB không xử lý được phương thức <code>final</code> hoặc <code>private</code>?</summary>

Vì lớp con không ghi đè được những phương thức đó.

</details>

### Trong Spring

<details>
<summary><b>Câu 19:</b> <code>@Transactional</code> hoạt động nhờ đâu?</summary>

Spring đưa ra một proxy thay cho bean thật. Proxy mở transaction, gọi vào bean thật, rồi commit hoặc rollback.

</details>

<details>
<summary><b>Câu 20:</b> Bean lấy từ Spring có đúng là lớp mình viết không?</summary>

Khi có annotation chạy bằng proxy thì không hẳn, nó là một lớp con hoặc một lớp cài đặt cùng interface được sinh ra.

</details>

<details>
<summary><b>Câu 21:</b> Bẫy tự gọi (self-invocation) là gì?</summary>

Một phương thức gọi phương thức khác trong cùng lớp là gọi trên `this`, không đi qua proxy, nên annotation trên phương thức kia không có tác dụng.

</details>

<details>
<summary><b>Câu 22:</b> Bẫy tự gọi ảnh hưởng những annotation nào?</summary>

Mọi annotation chạy bằng proxy, như `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize`.

</details>

<details>
<summary><b>Câu 23:</b> Sửa bẫy tự gọi thế nào?</summary>

Đặt annotation lên phương thức được gọi từ ngoài, hoặc tách phương thức kia sang một bean khác.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao tự <code>new</code> một service thì <code>@Transactional</code> không chạy?</summary>

Vì cầm thẳng đối tượng thật, Spring không có cơ hội đặt proxy ở trước.

</details>

### So sánh và đánh giá

<details>
<summary><b>Câu 25:</b> Proxy khác Decorator ở điểm nào?</summary>

Cấu trúc giống nhau, khác mục đích: Proxy kiểm soát việc truy cập, Decorator thêm tính năng.

</details>

<details>
<summary><b>Câu 26:</b> Mẹo thử nhanh để phân biệt Proxy với Decorator?</summary>

Hỏi kết quả có khác đi vì lớp bọc không. Khác thì là Decorator, không khác mà chỉ là có được gọi hay không thì là Proxy.

</details>

<details>
<summary><b>Câu 27:</b> Proxy khác Adapter ở điểm nào?</summary>

Proxy giữ nguyên interface, Adapter đổi interface.

</details>

<details>
<summary><b>Câu 28:</b> Nhược điểm của Proxy là gì?</summary>

Khó thấy vì có việc chạy ngầm, vết lỗi dài hơn, và có bẫy tự gọi.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào không nên dùng Proxy?</summary>

Khi chỉ một chỗ cần, hoặc khi việc đó là nghiệp vụ chính mà người đọc cần nhìn thấy.

</details>

<details>
<summary><b>Câu 30:</b> Tự động thử lại bằng proxy thì phải cẩn thận điều gì?</summary>

Chỉ thử lại lỗi tạm thời, và chỉ với việc làm hai lần không gây hại. Trừ tiền thì không được tự thử lại.

</details>

---

| [« Bài 3: Facade](./03-facade.md) | [Về đầu trang](#bài-4-proxy-người-đại-diện-đứng-chặn-trước-cửa) | [Nhóm hành vi: Strategy »](../behavioral/01-strategy.md) |
| :--- | :---: | ---: |
