# Bài 3: Proxy động (Dynamic Proxy) và mini Spring

> **Java Core · Annotation và Reflection · Bài 3/3**
>
> Bạn viết `@Transactional` lên một phương thức, và Spring tự mở rồi đóng transaction quanh nó. Bạn viết `interface UserRepository` mà **không viết lớp nào cài đặt**, vậy mà gọi được `findAll()`. Cả hai đều nhờ một thứ: **proxy động**, một đối tượng đứng thay, do Java tạo ra lúc đang chạy. Bài này giải thích proxy, rồi ghép với annotation và reflection để tự làm một **Spring tí hon** chạy được thật.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu proxy là gì và giải quyết chuyện gì
- [x] Tạo proxy động bằng `Proxy.newProxyInstance` và `InvocationHandler`
- [x] Viết log, đo giờ, thử lại, cache mà không sửa code nghiệp vụ
- [x] Hiểu vì sao `@Transactional` không chạy khi tự gọi `this.save()`
- [x] Tự viết một container DI: quét annotation, tạo Bean, tiêm phụ thuộc

**Bản đồ bài học:**

```mermaid
mindmap
  root((Proxy động))
    Ý tưởng
      Người đứng thay
      Việc chung ở ngoài
    Cách tạo
      Proxy newProxyInstance
      InvocationHandler
    Dùng để
      Log và đo giờ
      Thử lại
      Cache
      Transaction
    Giới hạn
      Chỉ interface
      Tự gọi this
      final và private
    Mini Spring
      Component
      Inject
      Container
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **cô thư ký đứng trước cửa phòng giám đốc**. Mọi người gặp cô trước. Cô ghi sổ, kiểm tra lịch hẹn, rồi mới cho vào.
> 2. Khi dạy, cho hai học sinh đóng vai: một em là "đối tượng thật", một em là "proxy". Cả lớp chỉ được nói chuyện với em proxy.
> 3. Chạy xong mini Spring ở mục 6, hãy mở lại một project Spring Boot. Những chữ `@` ở đó sẽ hết bí ẩn.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Annotation](./01-annotations.md), [Bài 2: Reflection](./02-reflection.md), [Interface](../oop/08-interface.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vấn đề: việc chung lặp lại khắp nơi](#1-vấn-đề-việc-chung-lặp-lại-khắp-nơi)
2. [Proxy động: viết một lần](#2-proxy-động-viết-một-lần)
3. [Ba ứng dụng thật](#3-ba-ứng-dụng-thật)
4. [Bẫy tự gọi (self-invocation)](#4-bẫy-tự-gọi-self-invocation)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Ví dụ tổng hợp: Spring tí hon](#6-ví-dụ-tổng-hợp-spring-tí-hon)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Giám đốc Hùng rất giỏi ký hợp đồng. Nhưng mỗi lần ký, ông phải tự ghi sổ, tự xem khách có hẹn không, tự bấm giờ. Việc ký thì năm phút, việc linh tinh thì mười phút.

Công ty thuê **cô Thảo** ngồi trước cửa phòng. Khách gặp cô Thảo, cô ghi sổ giờ tới, hỏi có hẹn không, rồi mới mở cửa. Khách ra, cô ghi giờ về. Với khách thì gặp cô Thảo **cũng như gặp giám đốc**: xin chữ ký là có chữ ký. Còn ông Hùng chỉ còn đúng một việc là ký.

Phòng kế toán, phòng nhân sự thấy hay, cũng thuê cô Thảo. Công việc của cô ở phòng nào cũng y hệt.

Chỉ có một chuyện lạ. Hôm nọ ông Hùng **đang ngồi trong phòng** thì nhớ ra còn một hợp đồng, ông tự lấy bút ký luôn. Cuối ngày sổ của cô Thảo **thiếu một dòng**. Cô có lỗi gì đâu: ông có đi qua cửa đâu mà cô ghi.

- Cô Thảo là **proxy**. Giám đốc là **đối tượng thật** (target).
- Ghi sổ, hỏi lịch hẹn là **việc chung** (cross-cutting concern): log, đo giờ, kiểm tra quyền, transaction.
- "Gặp cô cũng như gặp giám đốc" là vì proxy **cài đặt cùng interface**.
- Ông tự ký trong phòng là **tự gọi** (`this.sign()`): không đi qua proxy.

![Khách gặp thư ký trước cửa, thư ký ghi sổ rồi mới cho vào gặp giám đốc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/annotations-and-reflection/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Proxy** | Đối tượng đứng thay, chặn mọi lời gọi tới đối tượng thật | Cô thư ký |
| **Target** | Đối tượng thật làm việc chính | Giám đốc |
| **Dynamic proxy** | Proxy do Java sinh ra lúc chạy, không cần viết lớp | Công ty cho thuê thư ký, phòng nào cũng dùng được |
| **`InvocationHandler`** | Nơi mọi lời gọi tới proxy đổ về | Quyển nội quy của cô thư ký |
| **Cross-cutting concern** | Việc chung lặp lại ở khắp nơi | Ghi sổ, bấm giờ |
| **AOP** | Lập trình hướng khía cạnh: tách việc chung ra ngoài | Chính sách "phòng nào cũng có thư ký" |
| **DI container** | Nơi tạo và nối các đối tượng với nhau | Phòng hành chính sắp người vào đúng chỗ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1 | Hiểu proxy, tự tạo một proxy ghi log |
| **Lần hai** | 3, 6 | Viết thử lại, cache, và mini Spring |
| **Khi ôn phỏng vấn** | 4, 5 | Trả lời câu hỏi về CGLIB, tự gọi, `@Transactional` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vấn đề: việc chung lặp lại khắp nơi

Muốn đo giờ mọi phương thức của `OrderService` thì sao? Cách viết tay: một lớp bọc.

```java
interface OrderService {
    String place(String item);

    int count();
}

class RealOrderService implements OrderService {
    private int count = 0;

    public String place(String item) {
        count++;
        return "order for " + item;
    }

    public int count() {
        return count;
    }
}

class LoggingOrderService implements OrderService {                  // proxy viết tay
    private final OrderService target;

    LoggingOrderService(OrderService target) {
        this.target = target;
    }

    public String place(String item) {
        System.out.println("-> place");
        return target.place(item);
    }

    public int count() {
        System.out.println("-> count");
        return target.count();
    }
}

public class Main {
    public static void main(String[] args) {
        OrderService service = new LoggingOrderService(new RealOrderService());
        System.out.println(service.place("tea"));
        System.out.println(service.count());
    }
}
```

**Kết quả:**

```text
-> place
order for tea
-> count
1
```

Chạy đúng, và `RealOrderService` không bị sửa dòng nào. Nhưng phương thức nào cũng phải viết lại một lần. Mười interface, mỗi cái mười phương thức, là **một trăm** phương thức bọc gần như giống nhau. Đó là chỗ của proxy động.

---

## 2. Proxy động: viết một lần

```java
import java.lang.reflect.InvocationHandler;
import java.lang.reflect.Proxy;
import java.util.List;

interface OrderService {
    String place(String item);

    int count();
}

class RealOrderService implements OrderService {
    private int count = 0;

    public String place(String item) {
        count++;
        return "order for " + item;
    }

    public int count() {
        return count;
    }
}

public class Main {
    @SuppressWarnings("unchecked")                                     // proxy luôn cài đặt type
    static <T> T withLog(T target, Class<T> type) {
        InvocationHandler handler = (proxy, method, args) -> {        // MỌI lời gọi đều vào đây
            System.out.println("-> " + method.getName() + (args == null ? "[]" : List.of(args)));
            Object result = method.invoke(target, args);              // chuyển tiếp cho đối tượng thật
            System.out.println("<- " + result);
            return result;
        };
        return (T) Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type}, handler);
    }

    public static void main(String[] args) {
        OrderService service = withLog(new RealOrderService(), OrderService.class);
        service.place("tea");
        service.count();
        System.out.println(service.getClass().getSimpleName() + " " + Proxy.isProxyClass(service.getClass())
                + " " + (service instanceof RealOrderService));

        Comparable<String> c = withLog("b", Comparable.class);        // dùng cho interface nào cũng được
        c.compareTo("a");
    }
}
```

**Kết quả:**

```text
-> place[tea]
<- order for tea
-> count[]
<- 1
$Proxy0 true false
-> compareTo[a]
<- 1
```

![Mọi lời gọi tới proxy đổ về một chỗ là InvocationHandler, rồi mới tới đối tượng thật](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/annotations-and-reflection/03-flow.png)

`Proxy.newProxyInstance` nhận ba thứ:

1. **Class loader**: nơi đặt lớp mới sinh ra.
2. **Danh sách interface** mà proxy phải cài đặt.
3. **`InvocationHandler`**: một phương thức `invoke(proxy, method, args)` nhận **mọi** lời gọi.

Để ý `service instanceof RealOrderService` là `false`. Proxy cài đặt **interface**, không phải là con của lớp thật. Vì vậy trong Spring, khi Bean được bọc bằng proxy kiểu này mà bạn khai báo biến kiểu lớp cụ thể thì sẽ bị lỗi kiểu.

---

## 3. Ba ứng dụng thật

### 3.1. Thử lại khi lỗi, bật bằng annotation

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Proxy;

@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.METHOD)
@interface Retry { int times() default 3; }

interface ShippingClient {
    @Retry(times = 3)
    String fee(String city);

    String cancel(int id);
}

class FlakyClient implements ShippingClient {
    private int calls = 0;

    public String fee(String city) {
        if (++calls < 3) {
            throw new IllegalStateException("timeout #" + calls);
        }
        return "30000 to " + city;
    }

    public String cancel(int id) {
        throw new IllegalStateException("cannot cancel " + id);
    }
}

public class Main {
    @SuppressWarnings("unchecked")
    static <T> T withRetry(T target, Class<T> type) {
        return (T) Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type}, (proxy, method, args) -> {
            Retry retry = method.getAnnotation(Retry.class);
            int left = retry == null ? 1 : retry.times();
            while (true) {
                try {
                    return method.invoke(target, args);
                } catch (InvocationTargetException e) {
                    if (--left == 0) {
                        throw e.getCause();                          // ném lỗi THẬT, không ném vỏ bọc
                    }
                    System.out.println("retry after: " + e.getCause().getMessage());
                }
            }
        });
    }

    public static void main(String[] args) {
        ShippingClient client = withRetry(new FlakyClient(), ShippingClient.class);
        System.out.println(client.fee("Hue"));
        try {
            client.cancel(5);
        } catch (IllegalStateException e) {
            System.out.println("no retry: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
retry after: timeout #1
retry after: timeout #2
30000 to Hue
no retry: cannot cancel 5
```

Annotation nói **muốn gì**, proxy lo **làm thế nào**. Chỉ `throw e.getCause()` thì người gọi mới bắt được `IllegalStateException` như bình thường. Quên bước này, họ nhận `UndeclaredThrowableException` khó hiểu.

### 3.2. Nhớ lại kết quả

```java
import java.lang.reflect.Proxy;
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

interface PriceService {
    int price(String product, int quantity);
}

public class Main {
    @SuppressWarnings("unchecked")
    static <T> T cached(T target, Class<T> type) {
        Map<List<Object>, Object> cache = new HashMap<>();           // bản học: chưa an toàn nhiều luồng, không có hạn dùng
        return (T) Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type}, (proxy, method, args) -> {
            List<Object> key = List.of(method, args == null ? List.of() : Arrays.asList(args));
            if (!cache.containsKey(key)) {
                cache.put(key, method.invoke(target, args));
            }
            return cache.get(key);
        });
    }

    public static void main(String[] args) {
        PriceService slow = (p, q) -> {
            System.out.println("  computing " + p + " x" + q);
            return p.length() * 1000 * q;
        };
        PriceService fast = cached(slow, PriceService.class);
        System.out.println(fast.price("tea", 2));
        System.out.println(fast.price("tea", 2));
        System.out.println(fast.price("tea", 3));
    }
}
```

**Kết quả:**

```text
  computing tea x2
6000
6000
  computing tea x3
9000
```

`@Cacheable` của Spring là ý tưởng này, thêm chỗ lưu thật (Redis, Caffeine) và hạn dùng.

### 3.3. Interface không có lớp cài đặt

Proxy không bắt buộc phải có đối tượng thật phía sau. Handler có thể **tự trả lời**, dựa vào tên phương thức:

```java
import java.lang.reflect.Proxy;
import java.util.List;

interface StudentRepository {
    List<String> findByCity(String city);

    List<String> findByNameAndCity(String name, String city);
}

public class Main {
    @SuppressWarnings("unchecked")
    static <T> T repository(Class<T> type, String table) {
        return (T) Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type}, (proxy, method, args) -> {
            String[] columns = method.getName().substring("findBy".length()).split("And");
            StringBuilder sql = new StringBuilder("SELECT * FROM " + table + " WHERE ");
            for (int i = 0; i < columns.length; i++) {
                sql.append(i == 0 ? "" : " AND ").append(columns[i].toLowerCase()).append(" = ?");
            }
            System.out.println(sql + "  <- " + List.of(args));
            return List.of();                                       // bản thật: chạy câu SQL rồi trả kết quả
        });
    }

    public static void main(String[] args) {
        StudentRepository repo = repository(StudentRepository.class, "students");
        repo.findByCity("Hue");
        repo.findByNameAndCity("An", "Hue");
    }
}
```

**Kết quả:**

```text
SELECT * FROM students WHERE city = ?  <- [Hue]
SELECT * FROM students WHERE name = ? AND city = ?  <- [An, Hue]
```

Đây là lời giải cho câu hỏi của gần như ai mới học Spring Data JPA: *"Tôi chỉ viết interface, ai viết phần cài đặt?"* Không ai cả. Một proxy đọc **tên phương thức** rồi dựng câu truy vấn. OpenFeign, MyBatis Mapper, Retrofit cũng vậy.

---

## 4. Bẫy tự gọi (self-invocation)

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.lang.reflect.Proxy;

interface ReportService {
    void exportAll();

    void exportOne(String name);
}

class RealReportService implements ReportService {
    public void exportAll() {
        exportOne("A");                                              // thật ra là this.exportOne
        exportOne("B");
    }

    public void exportOne(String name) {
        System.out.println("     export " + name);
    }
}

public class Main {
    public static void main(String[] args) {
        ReportService target = new RealReportService();
        ReportService service = (ReportService) Proxy.newProxyInstance(Main.class.getClassLoader(),
                new Class<?>[]{ReportService.class}, (proxy, method, a) -> {
                    System.out.println("BEGIN " + method.getName());
                    Object r = method.invoke(target, a);
                    System.out.println("COMMIT");
                    return r;
                });
        service.exportAll();
        System.out.println("---");
        service.exportOne("C");
    }
}
```

**Kết quả:**

```text
BEGIN exportAll
     export A
     export B
COMMIT
---
BEGIN exportOne
     export C
COMMIT
```

![Lời gọi từ ngoài đi qua proxy, còn this.exportOne thì ở trong nhà, không qua cửa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/annotations-and-reflection/03-self-call.png)

`exportAll` có `BEGIN` và `COMMIT`, nhưng hai lời gọi `exportOne` **bên trong** thì không. `this` là đối tượng thật, không phải proxy.

Trong Spring, đây là lỗi kinh điển: phương thức không có `@Transactional` gọi `this.save()` có `@Transactional`, và **không có transaction nào cả**. Không báo lỗi, chỉ tới khi hỏng giữa chừng mới thấy dữ liệu dở dang. Cách sửa: chuyển phương thức kia sang một Bean khác, hoặc đặt `@Transactional` ở phương thức ngoài cùng. Chi tiết ở [Spring Boot bài 11](../../spring-boot/basics/11-filters-interceptors-and-aop.md).

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Lớp không có interface thì sao?

`java.lang.reflect.Proxy` **chỉ** làm được với interface. Với lớp thường, các framework dùng thư viện sinh **lớp con** lúc chạy: **CGLIB** (Spring), **ByteBuddy** (Hibernate, Mockito). Lớp con ghi đè từng phương thức để chen vào.

| | Proxy của JDK | CGLIB, ByteBuddy |
| :--- | :--- | :--- |
| Cách làm | Cài đặt cùng interface | Sinh lớp con |
| Cần interface | Có | Không |
| Không chen vào được | Phương thức ngoài interface | `final`, `private`, `static`, và lớp `final` |

Spring Boot mặc định dùng CGLIB cho cả hai trường hợp. Đó là lý do phương thức `final` mang `@Transactional` không có tác dụng, và lớp `@Configuration` không được là `final`.

### 5.2. Proxy khác Decorator chỗ nào?

Cấu trúc y hệt: cùng interface, giữ đối tượng bên trong. Khác ở **mục đích**: Decorator **thêm chức năng** (`BufferedInputStream`), Proxy **kiểm soát việc truy cập** (quyền, transaction, tải chậm). Thực tế ranh giới khá mờ. So sánh kỹ hơn ở [bài Proxy trong phần Design Patterns](../../design-patterns/structural/04-proxy.md#8-phân-biệt-proxy-với-decorator).

### 5.3. toString, equals, hashCode của proxy đi đâu?

Cũng đi vào `InvocationHandler`. In proxy trong chính handler (`System.out.println(proxy)`) là gọi `toString`, lại vào handler, thành đệ quy vô tận. Còn `getClass()` thì không đi qua handler.

### 5.4. Lazy loading của Hibernate là gì?

`order.getCustomer()` trả về một **proxy rỗng** chỉ biết `id`. Tới khi bạn gọi `getName()` nó mới chạy câu SQL. Nếu lúc đó phiên làm việc với database đã đóng: `LazyInitializationException`.

### 5.5. Proxy có chậm không?

Mỗi lời gọi thêm một lớp trung gian, cỡ vài chục nano giây. So với một câu SQL thì không đáng kể.

---

## 6. Ví dụ tổng hợp: Spring tí hon

Ghép cả ba bài lại. Container này biết: nhận danh sách lớp, tìm lớp có `@Component`, tạo đối tượng, **tiêm phụ thuộc qua constructor**, chọn đúng lớp cài đặt interface, phát hiện vòng lặp, và bọc proxy cho phương thức có `@Transactional`.

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.Constructor;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Parameter;
import java.lang.reflect.Proxy;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.LinkedHashMap;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.TYPE)
@interface Component { }

@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.METHOD)
@interface Transactional { }

class MiniContainer {
    private final List<Class<?>> components;
    private final Map<Class<?>, Object> singletons = new LinkedHashMap<>();
    private final Set<Class<?>> creating = new LinkedHashSet<>();          // đang tạo dở: để phát hiện vòng lặp

    MiniContainer(Class<?>... scanned) {
        components = Arrays.stream(scanned).filter(c -> c.isAnnotationPresent(Component.class)).toList();
    }

    <T> T getBean(Class<T> type) {
        List<Class<?>> matches = components.stream().filter(type::isAssignableFrom).toList();
        if (matches.size() != 1) {
            throw new IllegalStateException("expected 1 bean of " + type.getSimpleName() + ", found " + matches.size());
        }
        Class<?> impl = matches.get(0);
        if (!singletons.containsKey(impl)) {
            singletons.put(impl, create(impl));
        }
        return type.cast(singletons.get(impl));
    }

    private Object create(Class<?> impl) {
        if (!creating.add(impl)) {
            throw new IllegalStateException("circular dependency: " + creating.stream().map(Class::getSimpleName).toList());
        }
        try {
            Constructor<?> constructor = impl.getDeclaredConstructors()[0];
            constructor.setAccessible(true);
            List<Object> dependencies = new ArrayList<>();
            for (Parameter p : constructor.getParameters()) {
                dependencies.add(getBean(p.getType()));                    // đệ quy: tạo phụ thuộc trước
            }
            Object bean = constructor.newInstance(dependencies.toArray());
            System.out.println("[container] created " + impl.getSimpleName());
            return wrapIfNeeded(bean);
        } catch (ReflectiveOperationException e) {
            throw new IllegalStateException("cannot create " + impl.getName(), e);
        } finally {
            creating.remove(impl);
        }
    }

    private Object wrapIfNeeded(Object bean) {
        Class<?> impl = bean.getClass();
        boolean needed = Arrays.stream(impl.getDeclaredMethods()).anyMatch(m -> m.isAnnotationPresent(Transactional.class));
        if (!needed) {
            return bean;
        }
        return Proxy.newProxyInstance(impl.getClassLoader(), impl.getInterfaces(), (proxy, method, args) -> {
            boolean tx = impl.getMethod(method.getName(), method.getParameterTypes()).isAnnotationPresent(Transactional.class);
            if (tx) {
                System.out.println("  BEGIN");
            }
            try {
                Object result = method.invoke(bean, args);
                if (tx) {
                    System.out.println("  COMMIT");
                }
                return result;
            } catch (InvocationTargetException e) {
                if (tx) {
                    System.out.println("  ROLLBACK");
                }
                throw e.getCause();
            }
        });
    }
}

// ----- từ đây xuống là code của người dùng: không có chữ new nào giữa các lớp -----
interface OrderRepository { void save(String order); }

interface OrderService { void place(String item, int quantity); }

@Component
class InMemoryOrderRepository implements OrderRepository {
    public void save(String order) {
        System.out.println("  INSERT " + order);
    }
}

@Component
class DefaultOrderService implements OrderService {
    private final OrderRepository repository;

    DefaultOrderService(OrderRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void place(String item, int quantity) {
        repository.save(item);
        if (quantity <= 0) {
            throw new IllegalArgumentException("quantity must be positive");
        }
    }
}

@Component
class OrderController {
    private final OrderService service;

    OrderController(OrderService service) {
        this.service = service;
    }

    void handle(String item, int quantity) {
        try {
            service.place(item, quantity);
            System.out.println("201 Created");
        } catch (IllegalArgumentException e) {
            System.out.println("400 " + e.getMessage());
        }
    }
}

public class Main {
    public static void main(String[] args) {
        MiniContainer container = new MiniContainer(OrderController.class, DefaultOrderService.class,
                InMemoryOrderRepository.class, String.class);
        OrderController controller = container.getBean(OrderController.class);
        controller.handle("tea", 2);
        controller.handle("cake", 0);
        System.out.println(container.getBean(OrderController.class) == controller);
    }
}
```

**Kết quả:**

```text
[container] created InMemoryOrderRepository
[container] created DefaultOrderService
[container] created OrderController
  BEGIN
  INSERT tea
  COMMIT
201 Created
  BEGIN
  INSERT cake
  ROLLBACK
400 quantity must be positive
true
```

![Container tạo repository trước, rồi service được bọc proxy, cuối cùng là controller](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/annotations-and-reflection/03-container.png)

Đối chiếu với Spring:

| Mini container | Spring |
| :--- | :--- |
| Danh sách lớp truyền vào | `@ComponentScan` quét package |
| `getBean` tìm lớp cài đặt interface | Tiêm theo kiểu. Tìm thấy hai thì báo `NoUniqueBeanDefinitionException`, cần `@Primary` hoặc `@Qualifier` |
| `singletons` | Bean mặc định là singleton |
| `creating` phát hiện vòng lặp | `BeanCurrentlyInCreationException` |
| `wrapIfNeeded` | `BeanPostProcessor` tạo proxy AOP |
| In `BEGIN`, `COMMIT` | `PlatformTransactionManager` làm thật với database |

Spring thật có thêm rất nhiều thứ, nhưng **bộ khung ý tưởng** chỉ có chừng này. Đọc tiếp ở [Spring Boot bài 3: IoC và DI](../../spring-boot/basics/03-ioc-and-di.md).

---

## 7. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Handler trả về null

```java
import java.lang.reflect.Proxy;

interface Counter {
    int count();

    Integer boxed();
}

public class Main {
    public static void main(String[] args) {
        Counter c = (Counter) Proxy.newProxyInstance(Main.class.getClassLoader(), new Class<?>[]{Counter.class},
                (proxy, method, a) -> null);
        System.out.println(c.boxed());
        try {
            System.out.println(c.count());
        } catch (NullPointerException e) {
            System.out.println("NullPointerException");
        }
    }
}
```

**Kết quả:**

```text
null
NullPointerException
```

Phương thức trả về `int` không nhận `null` được. Mock của Mockito trả về `0` cho kiểu số chính vì lý do này.

### 7.2. Proxy có phải là lớp thật không?

```java
import java.lang.reflect.Proxy;

interface Walk { void walk(); }

class Dog implements Walk {
    public void walk() { }

    public void bark() { }
}

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog();
        Object p = Proxy.newProxyInstance(Main.class.getClassLoader(), new Class<?>[]{Walk.class}, (x, m, a) -> m.invoke(dog, a));
        System.out.println((p instanceof Walk) + " " + (p instanceof Dog));
        try {
            ((Dog) p).bark();
        } catch (ClassCastException e) {
            System.out.println("ClassCastException");
        }
    }
}
```

**Kết quả:**

```text
true false
ClassCastException
```

### 7.3. Hai lớp proxy lồng nhau

```java
import java.lang.reflect.Proxy;

public class Main {
    static Runnable wrap(String name, Runnable target) {
        return (Runnable) Proxy.newProxyInstance(Main.class.getClassLoader(), new Class<?>[]{Runnable.class}, (p, m, a) -> {
            System.out.print(name + "( ");
            Object r = m.invoke(target, a);
            System.out.print(") ");
            return r;
        });
    }

    public static void main(String[] args) {
        wrap("log", wrap("tx", () -> System.out.print("work "))).run();
        System.out.println();
    }
}
```

**Kết quả:**

```text
log( tx( work ) )
```

Lớp bọc ngoài cùng vào trước, ra sau. `@Order` của Spring quyết định thứ tự này.

---

## 8. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Gọi `this.method()` rồi chờ `@Transactional`, `@Async`, `@Cacheable` chạy | Không đi qua proxy. Tách sang Bean khác |
| 2 | `method.invoke(proxy, args)` trong handler | Gọi lại chính proxy: đệ quy vô tận. Phải dùng `target` |
| 3 | Không gỡ `InvocationTargetException` | Người gọi nhận `UndeclaredThrowableException` |
| 4 | Ép proxy về lớp cụ thể | `ClassCastException`. Khai báo biến bằng interface |
| 5 | Tạo proxy của JDK cho một lớp | `IllegalArgumentException: ... is not an interface` |
| 6 | `@Transactional` trên phương thức `private` hoặc `final` | Im lặng không có tác dụng |
| 7 | `List.of(args)` khi `args` là `null` | `NullPointerException`. Phương thức không tham số thì `args` là `null` |
| 8 | Tự viết container trong dự án thật | Dùng Spring. Bài này để hiểu |

---

## 9. Tóm tắt nhanh

> [!NOTE]
> - **Proxy** đứng trước đối tượng thật, cùng interface, chen việc chung vào trước và sau.
> - `Proxy.newProxyInstance(loader, interfaces, handler)`. Mọi lời gọi vào `handler.invoke(proxy, method, args)`.
> - Proxy của JDK chỉ cho **interface**. Với lớp thì CGLIB, ByteBuddy sinh lớp con.
> - **Tự gọi `this.x()` không đi qua proxy.**
> - Gỡ lỗi bằng `e.getCause()`.
> - Spring = annotation (khai báo) + reflection (tạo và nối) + proxy (chen việc chung).

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Proxy chỉ đọc

Viết `readOnly(List<T>)` bằng proxy động: các phương thức tên bắt đầu bằng `add`, `remove`, `set`, `clear` thì ném `UnsupportedOperationException`, còn lại chuyển tiếp.

**Kết quả cần in ra:**

```text
2 b
blocked: add
```

<details>
<summary><b>Gợi ý</b></summary>

Kiểm tra `method.getName().startsWith(...)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.reflect.Proxy;
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Stream;

public class Main {
    @SuppressWarnings("unchecked")
    static <T> List<T> readOnly(List<T> target) {
        return (List<T>) Proxy.newProxyInstance(Main.class.getClassLoader(), new Class<?>[]{List.class}, (p, m, a) -> {
            if (Stream.of("add", "remove", "set", "clear").anyMatch(m.getName()::startsWith)) {
                throw new UnsupportedOperationException(m.getName());
            }
            return m.invoke(target, a);
        });
    }

    public static void main(String[] args) {
        List<String> list = readOnly(new ArrayList<>(List.of("a", "b")));
        System.out.println(list.size() + " " + list.get(1));
        try {
            list.add("c");
        } catch (UnsupportedOperationException e) {
            System.out.println("blocked: " + e.getMessage());
        }
    }
}
```

Bài tập để hiểu thôi. Danh sách cấm này còn sót `sort`, `replaceAll`, `iterator().remove()`... Trong dự án hãy dùng `Collections.unmodifiableList` hoặc `List.copyOf`.

</details>

### 10.2. Vừa: Kiểm tra quyền

Viết `@RequireRole("ADMIN")` và proxy `secured(target, type, currentRole)`: sai quyền thì ném `SecurityException`, không gọi tới đối tượng thật.

**Kết quả cần in ra:**

```text
user 1
deleted 1
STAFF cannot call delete
```

<details>
<summary><b>Gợi ý</b></summary>

Đọc annotation từ `method` (annotation đặt trên interface). Không có annotation thì ai cũng gọi được.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.reflect.Proxy;

@Retention(RetentionPolicy.RUNTIME)
@interface RequireRole { String value(); }

interface UserAdmin {
    String view(int id);

    @RequireRole("ADMIN")
    String delete(int id);
}

class RealUserAdmin implements UserAdmin {
    public String view(int id) { return "user " + id; }

    public String delete(int id) { return "deleted " + id; }
}

public class Main {
    static <T> T secured(T target, Class<T> type, String currentRole) {
        return type.cast(Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type}, (p, m, a) -> {
            RequireRole need = m.getAnnotation(RequireRole.class);
            if (need != null && !need.value().equals(currentRole)) {
                throw new SecurityException(currentRole + " cannot call " + m.getName());
            }
            return m.invoke(target, a);
        }));
    }

    public static void main(String[] args) {
        UserAdmin staff = secured(new RealUserAdmin(), UserAdmin.class, "STAFF");
        UserAdmin admin = secured(new RealUserAdmin(), UserAdmin.class, "ADMIN");
        System.out.println(staff.view(1));
        System.out.println(admin.delete(1));
        try {
            staff.delete(1);
        } catch (SecurityException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

`@PreAuthorize("hasRole('ADMIN')")` của Spring Security hoạt động theo cách này.

</details>

### 10.3. Khó: Bộ giả lập (mini Mockito)

Viết `Mock.of(type)` trả về đối tượng giả: cho phép **đặt sẵn câu trả lời** theo tên phương thức, ghi lại số lần gọi, và phương thức chưa đặt thì trả về giá trị mặc định (`0`, `false`, `null`).

**Kết quả cần in ra:**

```text
paid, called 1
declined, balance 0, name null
```

<details>
<summary><b>Gợi ý</b></summary>

Lớp `Mock<T>` giữ `Map<String, Object> answers` và `Map<String, Integer> calls`. Giá trị mặc định dựa vào `method.getReturnType()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.reflect.Method;
import java.lang.reflect.Proxy;
import java.util.HashMap;
import java.util.Map;

interface PaymentGateway {
    boolean charge(String card, int amount);

    int balance();

    String name();
}

class Mock<T> {
    private final Map<String, Object> answers = new HashMap<>();
    private final Map<String, Integer> calls = new HashMap<>();
    private final T proxy;

    private Mock(Class<T> type) {
        proxy = type.cast(Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type}, (p, m, a) -> {
            calls.merge(m.getName(), 1, Integer::sum);
            return answers.getOrDefault(m.getName(), defaultValue(m));
        }));
    }

    static <T> Mock<T> of(Class<T> type) {
        return new Mock<>(type);
    }

    private static Object defaultValue(Method m) {
        Class<?> r = m.getReturnType();
        if (r == int.class) {
            return 0;
        }
        return r == boolean.class ? false : null;
    }

    Mock<T> when(String method, Object answer) {
        answers.put(method, answer);
        return this;
    }

    T get() {
        return proxy;
    }

    int timesCalled(String method) {
        return calls.getOrDefault(method, 0);
    }
}

class Checkout {
    private final PaymentGateway gateway;

    Checkout(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    String pay(int amount) {
        return gateway.charge("4111", amount) ? "paid" : "declined";
    }
}

public class Main {
    public static void main(String[] args) {
        Mock<PaymentGateway> ok = Mock.of(PaymentGateway.class).when("charge", true);
        System.out.println(new Checkout(ok.get()).pay(100) + ", called " + ok.timesCalled("charge"));
        Mock<PaymentGateway> empty = Mock.of(PaymentGateway.class);
        System.out.println(new Checkout(empty.get()).pay(100) + ", balance " + empty.get().balance() + ", name " + empty.get().name());
    }
}
```

Test được `Checkout` mà không cần cổng thanh toán thật. Mockito thêm khả năng giả lập cả lớp (nhờ ByteBuddy) và so khớp tham số.

</details>

---

## 11. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Proxy là gì?</summary>

Đối tượng đứng thay cho đối tượng thật, cùng interface, chặn lời gọi để làm thêm việc trước hoặc sau.

</details>

<details>
<summary><b>Câu 2:</b> Cross-cutting concern là gì? Cho ví dụ.</summary>

Việc chung lặp lại ở nhiều nơi, không thuộc nghiệp vụ: ghi log, đo giờ, kiểm tra quyền, transaction, cache.

</details>

<details>
<summary><b>Câu 3:</b> Proxy động khác proxy viết tay thế nào?</summary>

Lớp proxy do Java sinh ra lúc chạy. Một `InvocationHandler` dùng được cho mọi phương thức của mọi interface.

</details>

<details>
<summary><b>Câu 4:</b> AOP là gì?</summary>

Lập trình hướng khía cạnh: tách việc chung ra khỏi code nghiệp vụ, rồi áp vào từ bên ngoài, thường bằng proxy.

</details>

### Cách tạo

<details>
<summary><b>Câu 5:</b> <code>Proxy.newProxyInstance</code> nhận những gì?</summary>

Class loader, mảng interface cần cài đặt, và một `InvocationHandler`.

</details>

<details>
<summary><b>Câu 6:</b> Ba tham số của <code>invoke(proxy, method, args)</code>?</summary>

Chính đối tượng proxy, phương thức đang được gọi, và mảng tham số (là `null` nếu không có tham số).

</details>

<details>
<summary><b>Câu 7:</b> Vì sao không được viết <code>method.invoke(proxy, args)</code> trong handler?</summary>

Vì đó là gọi lại chính proxy, lại vào handler, thành đệ quy vô tận. Phải gọi trên `target`.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao phải <code>throw e.getCause()</code> khi bắt <code>InvocationTargetException</code>?</summary>

Để người gọi nhận đúng lỗi thật. Không thì họ thấy `UndeclaredThrowableException`.

</details>

<details>
<summary><b>Câu 9:</b> Handler trả về <code>null</code> cho phương thức kiểu <code>int</code> thì sao?</summary>

Ném `NullPointerException` ở chỗ gọi, vì không mở hộp `null` thành `int` được.

</details>

<details>
<summary><b>Câu 10:</b> Proxy có phải là <code>instanceof</code> lớp thật không?</summary>

Không. Nó chỉ cài đặt interface, nên ép về lớp cụ thể sẽ ném `ClassCastException`.

</details>

### Ứng dụng

<details>
<summary><b>Câu 11:</b> Spring Data JPA cài đặt repository bằng cách nào khi bạn chỉ viết interface?</summary>

Tạo một proxy. Handler đọc tên phương thức hoặc `@Query` để dựng câu truy vấn rồi chạy.

</details>

<details>
<summary><b>Câu 12:</b> <code>@Cacheable</code> hoạt động thế nào?</summary>

Proxy tìm kết quả trong cache theo tham số. Có thì trả luôn, chưa có thì gọi phương thức thật rồi cất lại.

</details>

<details>
<summary><b>Câu 13:</b> <code>@Transactional</code> hoạt động thế nào?</summary>

Proxy mở transaction trước, gọi phương thức thật, rồi commit. Gặp lỗi runtime thì rollback.

</details>

<details>
<summary><b>Câu 14:</b> Lazy loading của Hibernate dùng proxy ra sao?</summary>

Trả về đối tượng chỉ có `id`. Gọi tới trường khác thì nó mới chạy SQL để lấy.

</details>

<details>
<summary><b>Câu 15:</b> Mockito tạo đối tượng giả bằng gì?</summary>

Sinh lớp lúc chạy bằng ByteBuddy, trả lời theo những gì bạn đặt sẵn, và ghi lại lời gọi để `verify`.

</details>

### Giới hạn

<details>
<summary><b>Câu 16:</b> Tự gọi (self-invocation) là gì và gây ra chuyện gì?</summary>

Một phương thức gọi phương thức khác trong cùng đối tượng qua `this`, nên không đi qua proxy: `@Transactional`, `@Async` không chạy.

</details>

<details>
<summary><b>Câu 17:</b> Hai cách sửa lỗi tự gọi?</summary>

Chuyển phương thức sang một Bean khác, hoặc đặt annotation ở phương thức được gọi từ bên ngoài.

</details>

<details>
<summary><b>Câu 18:</b> Proxy của JDK có làm được với lớp không có interface không?</summary>

Không. Phải dùng thư viện sinh lớp con như CGLIB hay ByteBuddy.

</details>

<details>
<summary><b>Câu 19:</b> CGLIB không chen vào được những phương thức nào?</summary>

`final`, `private`, `static`, vì lớp con không ghi đè được chúng.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao lớp <code>@Configuration</code> không được là <code>final</code>?</summary>

Spring phải sinh lớp con của nó, mà lớp `final` thì không cho kế thừa.

</details>

<details>
<summary><b>Câu 21:</b> Proxy và Decorator khác nhau ở đâu?</summary>

Cấu trúc giống nhau. Proxy thiên về kiểm soát truy cập, Decorator thiên về thêm chức năng.

</details>

<details>
<summary><b>Câu 22:</b> In đối tượng proxy ngay trong handler thì sao?</summary>

`toString` cũng đi vào handler, nên thành đệ quy vô tận.

</details>

### Mini Spring

<details>
<summary><b>Câu 23:</b> DI container làm những việc gì?</summary>

Tìm các lớp được đánh dấu, tạo đối tượng, truyền phụ thuộc vào, và giữ chúng để dùng chung.

</details>

<details>
<summary><b>Câu 24:</b> Container biết tạo cái gì trước bằng cách nào?</summary>

Soi tham số constructor bằng reflection, rồi đệ quy tạo các phụ thuộc trước.

</details>

<details>
<summary><b>Câu 25:</b> Phát hiện phụ thuộc vòng tròn thế nào?</summary>

Ghi lại những lớp đang tạo dở. Gặp lại một lớp trong danh sách đó là có vòng.

</details>

<details>
<summary><b>Câu 26:</b> Có hai lớp cùng cài đặt một interface thì Spring làm gì?</summary>

Báo `NoUniqueBeanDefinitionException`, trừ khi có `@Primary` hoặc `@Qualifier` để chọn.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao nên tiêm phụ thuộc qua constructor?</summary>

Trường được để `final`, đối tượng tạo xong là dùng được ngay, và viết test chỉ cần `new` với đồ giả.

</details>

<details>
<summary><b>Câu 28:</b> Annotation, reflection, proxy đóng vai trò gì trong Spring?</summary>

Annotation để khai báo ý định, reflection để tạo và nối đối tượng, proxy để chen việc chung vào quanh lời gọi.

</details>

<details>
<summary><b>Câu 29:</b> Hai proxy lồng nhau thì thứ tự chạy thế nào?</summary>

Lớp ngoài cùng vào trước và ra sau, như hai cái hộp lồng nhau.

</details>

<details>
<summary><b>Câu 30:</b> Có nên tự viết container cho dự án thật không?</summary>

Không. Spring đã xử lý rất nhiều trường hợp khó. Tự viết một lần để hiểu là đủ.

</details>

---

| [« Bài 2: Reflection](./02-reflection.md) | [Về đầu trang](#bài-3-proxy-động-dynamic-proxy-và-mini-spring) | [Phần tiếp theo: JDBC »](../jdbc/01-connecting-and-querying.md) |
| :--- | :---: | ---: |
