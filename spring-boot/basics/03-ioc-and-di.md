# Bài 3: IoC và Dependency Injection, trái tim của Spring

> **Spring Boot · Căn bản · Bài 3/20**
>
> Đây là bài quan trọng nhất của cả khóa. Mọi thứ sau này, từ controller, database tới bảo mật, đều đứng trên hai ý trong bài này: **IoC** và **DI**. Chúng nghe rất kêu nhưng thật ra đơn giản tới bất ngờ. Để chắc chắn bạn hiểu **bản chất**, ta sẽ không bắt đầu bằng định nghĩa. Ta bắt đầu từ một đoạn code bình thường, thấy nó đau ở đâu, tự chữa bằng tay, rồi **tự viết một "Spring" nhỏ trong 40 dòng**. Tới lúc đó, Spring thật không còn gì bí ẩn nữa.

**Sau bài này bạn sẽ nắm được:**

- [x] Chỉ ra vì sao viết `new` bên trong class lại gây khổ về sau
- [x] Giải thích Dependency Injection bằng một câu, và làm được bằng tay
- [x] Tự viết một container biết tạo và nối object
- [x] Hiểu Spring làm việc theo hai giai đoạn: đọc bản thiết kế, rồi mới xây
- [x] Đọc được lỗi `required a bean of type ... that could not be found`
- [x] Thêm chức năng tính phí giao hàng vào project `shop`

**Bản đồ bài học:**

```mermaid
mindmap
  root((IoC và DI))
    Nỗi đau
      new trói chặt
      Khó đổi
      Khó kiểm thử
    DI bằng tay
      Đưa vào constructor
      Một nơi lắp ráp
    Container
      Tự viết 40 dòng
      Quét
      Tạo
      Nối
    Spring thật
      ApplicationContext
      Bean definition
    Shop
      ShippingPolicy
      Đọc lỗi thiếu bean
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đừng nhảy qua mục 4. Gõ lại bốn mươi dòng đó bằng tay. Sau khi gõ xong, phần lớn câu hỏi "vì sao Spring lại thế" sẽ tự có câu trả lời.
> 2. Khi dạy, cho hai học viên đóng vai: một người "tự đi mua dụng cụ", một người "ngồi yên chờ quản lý phát". Đổi loại dụng cụ thì ai khổ hơn?
> 3. Mỗi khi gặp chữ *inject*, hãy dịch thành "**đưa vào**". *Dependency Injection* là "đưa thứ mình cần vào". Hết.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2](./02-project-setup.md), [Interface](../../java-core/oop/08-interface.md), [Đa hình](../../java-core/oop/06-polymorphism.md). Mục 4 dùng một chút [reflection](../../java-core/annotations-and-reflection/02-reflection.md), có giải thích tại chỗ.
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Nỗi đau: new nằm bên trong](#1-nỗi-đau-new-nằm-bên-trong)
2. [Chữa bằng tay: Dependency Injection](#2-chữa-bằng-tay-dependency-injection)
3. [IoC và container](#3-ioc-và-container)
4. [Tự viết một container](#4-tự-viết-một-container)
5. [Container thật của Spring](#5-container-thật-của-spring)
6. [Thực hành: phí giao hàng cho shop](#6-thực-hành-phí-giao-hàng-cho-shop)
7. [Ba cách tiêm, và vì sao chọn constructor](#7-ba-cách-tiêm-và-vì-sao-chọn-constructor)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Cửa hàng của An thuê Bình làm thu ngân. Bình cần một cái máy tính tiền.

**Cách một, Bình tự lo.** Sáng ra Bình chạy đi mua máy hiệu A. Bình phải biết tiệm nào bán, giá bao nhiêu, cắm điện thế nào. Tháng sau An muốn đổi sang máy hiệu B. An phải tới dặn Bình bỏ máy cũ, dặn Bình cách mua máy mới. Cửa hàng có năm thu ngân thì dặn năm lần.

**Cách hai, An phát.** Bình chỉ nói lúc vào làm: *"em cần một cái máy tính tiền"*. An đặt máy lên quầy. Muốn đổi hiệu, An chỉ việc đặt máy khác. Bình không phải thay đổi gì, vì với Bình, máy nào cũng có nút "Tính tiền".

![Cách một: Bình tự đi mua máy và dính chặt vào hiệu A. Cách hai: An là người phát, Bình chỉ nói mình cần gì](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-03-story.png)

- Cái máy là **dependency**: thứ Bình cần để làm việc.
- An đưa máy cho Bình là **injection**: đưa vào.
- Quyền quyết định dùng máy nào chuyển **từ Bình sang An**: đó là **đảo ngược quyền điều khiển**, IoC.

Trong project của chúng ta, Bình là các class, còn An chính là Spring.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Dependency (phụ thuộc)** | Object mà một class cần để làm việc | Máy tính tiền của thu ngân |
| **Inject (tiêm)** | Đưa dependency vào từ bên ngoài | Quản lý phát máy |
| **DI** | Dependency Injection: class không tự tạo, mà được đưa cho | "Em cần cái máy", và được phát |
| **IoC** | Inversion of Control: quyền tạo và nối object chuyển sang nơi khác | Quản lý quyết định, không phải thu ngân |
| **Container** | Nơi tạo, nối và giữ các object | Người quản lý cùng cái kho của họ |
| **Bean** | Object do container quản lý | Nhân viên có tên trong danh sách |
| **ApplicationContext** | Tên class của container trong Spring | Văn phòng quản lý |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Có `/api/info` |
| **Sau bài này** | Thêm `/api/shipping/fee`: tính phí giao hàng, miễn phí cho đơn từ 500.000 đồng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 6 | Hiểu DI là gì và dùng được trong project |
| **Lần hai** | 4, 5, 7 | Hiểu container làm việc thế nào ở bên trong |
| **Khi ôn phỏng vấn** | 8, 9, 10 | Đọc được lỗi thiếu bean, trả lời trọn vẹn câu "IoC là gì?" |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Nỗi đau: `new` nằm bên trong

### 1.1. Đoạn code bình thường

Shop cần tính tổng tiền của một đơn: tiền hàng cộng phí giao. Cách viết ai cũng nghĩ ra đầu tiên:

```java
class StandardShipping {
    long fee(long subtotal) {
        return subtotal >= 500_000 ? 0 : 30_000;          // đơn từ 500 nghìn thì miễn phí
    }
}

class CheckoutService {
    private final StandardShipping shipping = new StandardShipping();      // tự tạo thứ mình cần

    long total(long subtotal) {
        return subtotal + shipping.fee(subtotal);
    }
}

public class Main {
    public static void main(String[] args) {
        CheckoutService checkout = new CheckoutService();
        System.out.println(checkout.total(200_000));
        System.out.println(checkout.total(600_000));
    }
}
```

**Kết quả:**

```text
230000
600000
```

Chạy đúng, dễ đọc. Với một chương trình nhỏ thì **không có gì sai cả**. Vấn đề chỉ hiện ra khi có thay đổi.

### 1.2. Ba yêu cầu làm nó gãy

**Yêu cầu 1:** *"Tháng này khuyến mãi, miễn phí giao hàng cho mọi đơn."* Phải mở `CheckoutService` ra, sửa chữ `StandardShipping` thành `FreeShipping`. Nhưng `CheckoutService` lo chuyện tính tổng, sao lại phải sửa nó vì chuyện giao hàng? Và nếu có thêm `InvoiceService`, `CartService` cũng tự `new StandardShipping()`, bạn phải tìm sửa hết.

**Yêu cầu 2:** *"Phí giao lấy từ hệ thống của công ty vận chuyển."* `StandardShipping` giờ cần địa chỉ máy chủ, mật khẩu:

```java
private final StandardShipping shipping =
        new StandardShipping("https://api.vanchuyen.example", "mat-khau", new HttpClient());
```

`CheckoutService` tự nhiên phải biết mật khẩu của công ty vận chuyển. Vô lý.

**Yêu cầu 3:** *"Viết test cho `CheckoutService`."* Chạy test là gọi thật sang công ty vận chuyển. Mạng hỏng thì test đỏ, dù phép cộng của bạn hoàn toàn đúng. Không có cách nào nhét một bản giả vào, vì chữ `new` nằm **bên trong**.

Cả ba đều từ một gốc:

> **Một class tự `new` thứ nó cần thì dính chặt vào thứ đó.** Nó phải biết tạo thế nào, tạo cái nào, và không ai bên ngoài đổi được.

---

## 2. Chữa bằng tay: Dependency Injection

### 2.1. Đưa vào thay vì tự tạo

Hai thay đổi nhỏ:

1. `CheckoutService` chỉ nói nó cần **cái gì đó tính được phí giao**: một interface.
2. Nó nhận thứ đó qua **constructor**, không tự `new`.

```java
interface ShippingPolicy {                                  // "một cách tính phí giao hàng"
    long fee(long subtotal);
}

class StandardShipping implements ShippingPolicy {
    public long fee(long subtotal) {
        return subtotal >= 500_000 ? 0 : 30_000;
    }
}

class FreeShipping implements ShippingPolicy {
    public long fee(long subtotal) {
        return 0;
    }
}

class CheckoutService {
    private final ShippingPolicy shipping;                  // chỉ biết interface

    CheckoutService(ShippingPolicy shipping) {              // ai tạo tôi thì đưa cho tôi
        this.shipping = shipping;
    }

    long total(long subtotal) {
        return subtotal + shipping.fee(subtotal);
    }
}

public class Main {
    public static void main(String[] args) {
        CheckoutService normal = new CheckoutService(new StandardShipping());
        CheckoutService promotion = new CheckoutService(new FreeShipping());      // yêu cầu 1: không sửa CheckoutService
        System.out.println(normal.total(200_000));
        System.out.println(promotion.total(200_000));

        CheckoutService underTest = new CheckoutService(subtotal -> 1);           // yêu cầu 3: bản giả, một dòng
        System.out.println(underTest.total(100) == 101 ? "test passed" : "test failed");
    }
}
```

**Kết quả:**

```text
230000
200000
test passed
```

**Đó chính là Dependency Injection.** Không có Spring, không có annotation. Chỉ là: *đừng tự tạo thứ mình cần, hãy nhận nó qua constructor.*

| Yêu cầu | Trước | Sau |
| :--- | :--- | :--- |
| Đổi cách tính phí | Sửa `CheckoutService` | Đưa object khác vào |
| Phí giao cần mật khẩu | `CheckoutService` phải biết | Nó không biết, người tạo lo |
| Viết test | Không nhét bản giả vào được | Đưa một lambda |

### 2.2. Vậy ai viết `new`?

Chữ `new` không biến mất. Nó **dồn về một chỗ**: hàm `main`. Với hai object thì nhẹ nhàng. Nhưng ứng dụng thật có vài trăm class, mỗi class cần vài thứ, và phải tạo **đúng thứ tự** (thứ được cần phải tạo trước):

```java
DataSource dataSource = new HikariDataSource(config);
ProductRepository products = new ProductRepository(dataSource);
OrderRepository orders = new OrderRepository(dataSource);
ShippingPolicy shipping = new StandardShipping();
MailSender mail = new MailSender(smtpConfig);
CheckoutService checkout = new CheckoutService(shipping);
OrderService orderService = new OrderService(orders, products, checkout, mail);
OrderController orderController = new OrderController(orderService);
// ... còn 200 dòng nữa
```

Đoạn này rất nhàm, và hoàn toàn **máy móc**. Nhìn constructor là biết cần gì. Việc nào máy móc thì để máy làm.

---

## 3. IoC và container

Người ta viết một chương trình lo giúp đoạn lắp ráp đó. Nó được gọi là **IoC container**. Phân biệt ba chữ hay bị dùng lẫn:

| Chữ | Là gì | Trả lời câu hỏi |
| :--- | :--- | :--- |
| **IoC** | Một **ý tưởng**: quyền tạo và nối object không còn nằm trong class nữa | Ai nắm quyền? |
| **DI** | Một **cách làm** cụ thể để có IoC: đưa vào qua constructor, setter hoặc field | Làm bằng cách nào? |
| **Container** | Một **chương trình** làm DI tự động | Ai làm? |

![Trước: mỗi class tự tạo thứ nó cần. Sau: container đứng giữa, tạo mọi thứ và đưa vào từng class](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-03-ioc.png)

Chữ *đảo ngược* nghĩa là gì? Bình thường, `CheckoutService` **điều khiển**: nó quyết định dùng `StandardShipping`, lúc nào tạo. Giờ thì ngược lại, nó ngồi yên và **được** đưa cho. Quyền điều khiển đã đảo từ trong ra ngoài.

---

## 4. Tự viết một container

Đây là mục đáng giá nhất bài. Một container cần biết làm ba việc:

1. Biết class nào thuộc quyền quản lý của mình (nhìn **nhãn**).
2. Muốn tạo một object thì xem **constructor** cần gì, tạo những thứ đó trước.
3. **Nhớ** object đã tạo, lần sau đưa lại đúng cái đó.

Để "xem constructor cần gì" lúc chương trình đang chạy, Java có sẵn **reflection**: khả năng hỏi một class *"mày có constructor nào, nhận tham số kiểu gì?"*.

```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.reflect.Constructor;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

@Retention(RetentionPolicy.RUNTIME)                                   // giữ nhãn lại tới lúc chạy để còn đọc
@interface Component {
}

class MiniContainer {
    private final List<Class<?>> managed = new ArrayList<>();         // những class tôi quản lý
    private final Map<Class<?>, Object> beans = new LinkedHashMap<>();// những object đã tạo

    MiniContainer(Class<?>... candidates) {
        for (Class<?> c : candidates) {                               // giai đoạn 1: đọc nhãn, ghi tên
            if (c.isAnnotationPresent(Component.class)) {
                managed.add(c);
            }
        }
        for (Class<?> c : managed) {                                  // giai đoạn 2: tạo
            getBean(c);
        }
    }

    <T> T getBean(Class<T> wanted) {
        Class<?> impl = managed.stream().filter(wanted::isAssignableFrom).findFirst()      // ai đáp ứng được kiểu này?
                .orElseThrow(() -> new IllegalStateException("No bean of type " + wanted.getSimpleName()));
        if (!beans.containsKey(impl)) {
            beans.put(impl, create(impl));                            // chưa có thì tạo, rồi nhớ lại
        }
        return wanted.cast(beans.get(impl));
    }

    private Object create(Class<?> impl) {
        try {
            Constructor<?> constructor = impl.getDeclaredConstructors()[0];
            Class<?>[] needs = constructor.getParameterTypes();       // constructor cần những gì?
            Object[] args = new Object[needs.length];
            for (int i = 0; i < needs.length; i++) {
                args[i] = getBean(needs[i]);                          // đi lấy từng thứ, chưa có thì lại tạo
            }
            System.out.println("  create " + impl.getSimpleName() + " with " + args.length + " dependency");
            return constructor.newInstance(args);
        } catch (ReflectiveOperationException e) {
            throw new IllegalStateException(e);
        }
    }
}

interface ShippingPolicy {
    long fee(long subtotal);
}

@Component
class StandardShipping implements ShippingPolicy {
    public long fee(long subtotal) {
        return subtotal >= 500_000 ? 0 : 30_000;
    }
}

@Component
class CheckoutService {
    private final ShippingPolicy shipping;

    CheckoutService(ShippingPolicy shipping) {
        this.shipping = shipping;
    }

    long total(long subtotal) {
        return subtotal + shipping.fee(subtotal);
    }
}

@Component
class OrderPage {
    private final CheckoutService checkout;

    OrderPage(CheckoutService checkout) {
        this.checkout = checkout;
    }

    String show(long subtotal) {
        return "Total: " + checkout.total(subtotal);
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("starting...");
        MiniContainer box = new MiniContainer(OrderPage.class, CheckoutService.class, StandardShipping.class);
        System.out.println("started");
        System.out.println(box.getBean(OrderPage.class).show(200_000));
        System.out.println("same object? " + (box.getBean(CheckoutService.class) == box.getBean(CheckoutService.class)));
    }
}
```

**Kết quả:**

```text
starting...
  create StandardShipping with 0 dependency
  create CheckoutService with 1 dependency
  create OrderPage with 1 dependency
started
Total: 230000
same object? true
```

**Hãy nhìn thật kỹ thứ tự.** Danh sách đưa vào là `OrderPage` trước, `StandardShipping` sau cùng. Vậy mà `StandardShipping` lại được tạo **đầu tiên**. Vì sao? Đi theo từng bước:

| Bước | Container nghĩ gì |
| :---: | :--- |
| 1 | Tạo `OrderPage`. Constructor cần `CheckoutService`. Chưa có, đi tạo nó |
| 2 | Tạo `CheckoutService`. Constructor cần `ShippingPolicy`. Ai là một `ShippingPolicy`? `StandardShipping`. Chưa có, đi tạo nó |
| 3 | Tạo `StandardShipping`. Không cần gì cả. **Tạo xong đầu tiên** |
| 4 | Quay lại bước 2, giờ có đủ rồi, tạo `CheckoutService` |
| 5 | Quay lại bước 1, tạo `OrderPage` |
| 6 | Tới lượt `CheckoutService` và `StandardShipping` trong danh sách: có rồi, bỏ qua |

Thứ tự lắp ráp mà ta phải tự nghĩ ở mục 2.2, giờ nó **tự suy ra** từ constructor. Bạn vừa viết ra phần lõi của Spring.

> **Spring thật chỉ khác ở chỗ nào?** Nó tự quét package thay vì phải đưa danh sách, báo lỗi rõ ràng hơn, xử lý được nhiều trường hợp hơn (nhiều bean cùng kiểu, vòng đời, proxy). Nhưng **ý tưởng thì y hệt** bốn mươi dòng ở trên.

---

## 5. Container thật của Spring

### 5.1. Thay `MiniContainer` bằng Spring

Giữ nguyên các class, chỉ đổi nhãn thành `@Component` của Spring và đổi cái hộp:

```java
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.stereotype.Component;

interface ShippingPolicy {
    long fee(long subtotal);
}

@Component
class StandardShipping implements ShippingPolicy {
    StandardShipping() {
        System.out.println("  create StandardShipping");
    }

    public long fee(long subtotal) {
        return subtotal >= 500_000 ? 0 : 30_000;
    }
}

@Component
class CheckoutService {
    private final ShippingPolicy shipping;

    CheckoutService(ShippingPolicy shipping) {
        System.out.println("  create CheckoutService with " + shipping.getClass().getSimpleName());
        this.shipping = shipping;
    }

    long total(long subtotal) {
        return subtotal + shipping.fee(subtotal);
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("starting...");
        var box = new AnnotationConfigApplicationContext(CheckoutService.class, StandardShipping.class);
        System.out.println("started");
        System.out.println(box.getBean(CheckoutService.class).total(200_000));
        box.close();
    }
}
```

**Kết quả:**

```text
starting...
  create StandardShipping
  create CheckoutService with StandardShipping
started
230000
```

Giống hệt. Kiểu của `box` là một **`ApplicationContext`**, tên chính thức của cái hộp. Trong ứng dụng Spring Boot, bạn không tạo nó: `SpringApplication.run` tạo giúp, chính là giá trị nó trả về mà ta đã mở ra xem ở [bài 2](./02-project-setup.md#71-mở-hộp-ra-xem).

### 5.2. Hai giai đoạn

Giống `MiniContainer`, Spring làm việc theo **hai giai đoạn tách biệt**:

```mermaid
flowchart LR
    subgraph P1["Giai đoạn 1: đọc bản thiết kế"]
        A["Quét class có nhãn"] --> B["Ghi mỗi class thành một<br/>BeanDefinition<br/>(tên, class, cần gì)"]
    end
    subgraph P2["Giai đoạn 2: xây"]
        C["Lấy từng bản thiết kế"] --> D["Tạo thứ nó cần trước"] --> E["Tạo bean, cất vào hộp"]
    end
    B --> C
```

**BeanDefinition** là tờ giấy ghi "sẽ có một bean tên này, thuộc class này, cần những thứ kia". Ở giai đoạn 1 **chưa có object nào** được tạo.

Vì sao phải tách ra? Vì khi tạo bean đầu tiên, Spring phải **biết hết** mọi ứng viên rồi mới chọn đúng được. Và ở khoảng giữa hai giai đoạn, nó có cơ hội xem lại, sửa các bản thiết kế: tự cấu hình của Spring Boot (bài 5) chen vào chính chỗ này.

### 5.3. Vì sao lỗi hiện ngay lúc khởi động?

Mặc định Spring tạo **mọi** bean ngay lúc khởi động, không đợi ai cần. Thiếu một thứ gì là ứng dụng không lên. Nghe khó chịu, nhưng đó là điều tốt: thà hỏng lúc **bạn** đang ngồi trước máy, còn hơn hỏng lúc 2 giờ sáng khi khách bấm vào một trang ít người dùng.

---

## 6. Thực hành: phí giao hàng cho shop

Giờ đưa vào project thật. Làm từng bước, chạy sau mỗi bước.

### 6.1. Bước 1: interface

Chuột phải vào package `com.example.shop`, **New**, **Java Class**, chọn loại **Interface**, gõ `shipping.ShippingPolicy`:

**Tạo file** `src/main/java/com/example/shop/shipping/ShippingPolicy.java`:

```java
package com.example.shop.shipping;

/** Một cách tính phí giao hàng. */
public interface ShippingPolicy {

    /**
     * @param subtotal tiền hàng, tính bằng đồng
     * @return phí giao, tính bằng đồng
     */
    long fee(long subtotal);
}
```

**Vì sao dùng `long` cho tiền, không dùng `double`?** `double` không giữ được chính xác số lẻ: `0.1 + 0.2` ra `0.30000000000000004`. Tiền Việt Nam không có số lẻ, nên một số nguyên tính bằng đồng là vừa gọn vừa đúng. Với tiền có số lẻ như đô la, người ta dùng `BigDecimal` ([bài về số](../../java-core/basics/03-numbers-and-big-decimal.md)).

### 6.2. Bước 2: một cách tính cụ thể

**Tạo file** `src/main/java/com/example/shop/shipping/StandardShippingPolicy.java`:

```java
package com.example.shop.shipping;

import org.springframework.stereotype.Component;

@Component                                              // "Spring ơi, quản lý class này giúp"
public class StandardShippingPolicy implements ShippingPolicy {

    private static final long FEE = 30_000;
    private static final long FREE_FROM = 500_000;

    @Override
    public long fee(long subtotal) {
        return subtotal >= FREE_FROM ? 0 : FEE;
    }
}
```

`@Component` là nhãn cơ bản nhất, nghĩa là "hãy tạo và giữ một object của class này". `@RestController` ở bài trước thật ra cũng là một `@Component` có thêm ý nghĩa "nhận request".

### 6.3. Bước 3: controller xin thứ nó cần

**Tạo file** `src/main/java/com/example/shop/shipping/ShippingController.java`:

```java
package com.example.shop.shipping;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ShippingController {

    private final ShippingPolicy shippingPolicy;                    // (1)

    public ShippingController(ShippingPolicy shippingPolicy) {      // (2)
        this.shippingPolicy = shippingPolicy;
    }

    record Quote(long subtotal, long fee, long total) {
    }

    @GetMapping("/api/shipping/fee")
    public Quote fee(@RequestParam long subtotal) {                 // (3)
        long fee = shippingPolicy.fee(subtotal);
        return new Quote(subtotal, fee, subtotal + fee);
    }
}
```

| Số | Giải thích |
| :---: | :--- |
| 1 | Kiểu là **interface**. Controller không biết có class nào tên `StandardShippingPolicy`. `final` để chắc chắn không ai đổi nó sau khi tạo |
| 2 | Lời nhắn cho Spring: "muốn tạo tôi thì phải đưa một `ShippingPolicy`". Chỉ có **một** constructor nên không cần thêm nhãn gì |
| 3 | `@RequestParam` lấy phần sau dấu `?` trên địa chỉ, tự đổi từ chữ sang số |

### 6.4. Bước 4: chạy thử

```http
GET http://localhost:8080/api/shipping/fee?subtotal=200000
```

**Trả về `200 OK`:**

```json
{"subtotal": 200000, "fee": 30000, "total": 230000}
```

```http
GET http://localhost:8080/api/shipping/fee?subtotal=600000
```

**Trả về `200 OK`:**

```json
{"subtotal": 600000, "fee": 0, "total": 600000}
```

Tìm trong ba class trên: có chữ `new StandardShippingPolicy()` nào không? Không. Vậy mà nó chạy. Bạn đã biết vì sao: Spring đọc constructor của `ShippingController`, thấy cần một `ShippingPolicy`, tìm trong danh sách, thấy `StandardShippingPolicy` đáp ứng được, tạo nó trước, rồi đưa vào.

### 6.5. Bước 5: nhìn tận mắt thứ tự

Thêm tạm một dòng in ra vào mỗi constructor:

Thêm vào `StandardShippingPolicy.java`, ngay sau dòng `private static final long FREE_FROM = 500_000;`:

```java
    public StandardShippingPolicy() {
        System.out.println(">>> tạo StandardShippingPolicy");
    }
```

Trong `ShippingController.java`, thay:

```java
        this.shippingPolicy = shippingPolicy;
```

thành:

```java
        this.shippingPolicy = shippingPolicy;
        System.out.println(">>> tạo ShippingController, nhận được " + shippingPolicy);
```

Chạy lại, đọc log:

```text
INFO  o.s.boot.tomcat.TomcatWebServer : Tomcat initialized with port 8080 (http)
>>> tạo StandardShippingPolicy
>>> tạo ShippingController, nhận được com.example.shop.shipping.StandardShippingPolicy@5a2d131d
INFO  o.s.boot.tomcat.TomcatWebServer : Tomcat started on port 8080 (http) with context path '/'
INFO  com.example.shop.ShopApplication : Started ShopApplication in 2.21 seconds (process running for 2.455)
```

Ba điều thấy được bằng mắt:

1. `ShippingController` được tạo **sau** thứ nó cần. (Xét theo bảng chữ cái thì `ShippingController` được quét thấy trước.)
2. Cả hai được tạo **trước** khi Tomcat mở cửa. Khách đầu tiên tới thì mọi thứ đã sẵn sàng.
3. Gọi API bao nhiêu lần đi nữa, hai dòng này cũng **không in thêm**. Mỗi class chỉ có một object, dùng cho mọi khách.

Xem xong thì xóa hai dòng in đó đi (`git restore .` nếu bạn đã commit sau bước 4).

### 6.6. Bước 6: cố tình làm hỏng

Xóa nhãn `@Component` trên `StandardShippingPolicy` rồi chạy lại. **Đoán trước** chuyện gì xảy ra.

Trong `StandardShippingPolicy.java`, thay:

```java
@Component                                              // "Spring ơi, quản lý class này giúp"
```

thành:

```java

```

```text
APPLICATION FAILED TO START
Description:
Parameter 0 of constructor in com.example.shop.shipping.ShippingController required a bean of type 'com.example.shop.shipping.ShippingPolicy' that could not be found.
Action:
Consider defining a bean of type 'com.example.shop.shipping.ShippingPolicy' in your configuration.
```

Dịch ra: *"Tham số thứ 0 của constructor `ShippingController` cần một bean kiểu `ShippingPolicy`, mà tôi tìm không thấy."* Rồi gợi ý: *"hãy khai báo một bean kiểu đó"*.

Đây là lỗi bạn sẽ gặp **nhiều nhất** khi học Spring. Bốn nguyên nhân, kiểm tra theo thứ tự:

1. Quên `@Component` (hoặc `@Service`, `@Repository`) trên class cài đặt.
2. Class nằm ngoài package `com.example.shop`.
3. Có interface nhưng chưa viết class nào cài đặt.
4. Class đó thuộc thư viện, mà thư viện chưa được thêm vào hoặc chưa cấu hình.

Trả nhãn lại. (`Ctrl + Z`.)

### 6.7. Bước 7: lợi ích thấy ngay, test không cần Spring

`ShippingController` giờ là một class Java bình thường, nên thử nó không cần khởi động gì cả:

```java
ShippingController controller = new ShippingController(subtotal -> 1_000);     // phí giả
System.out.println(controller.fee(5_000).total());                             // 6000
```

Đó là lý do người ta nói **DI làm code dễ kiểm thử**. Bài 19 sẽ viết test đàng hoàng theo cách này.

### 6.8. Lưu lại

```text
src/main/java/com/example/shop/
├── info/
│   └── InfoController.java
├── shipping/
│   ├── ShippingController.java      # mới, GET /api/shipping/fee
│   ├── ShippingPolicy.java          # mới, interface: một cách tính phí
│   └── StandardShippingPolicy.java  # mới, 30.000, miễn phí từ 500.000
└── ShopApplication.java
```

```bash
git add .
git commit -m "Bài 3: phí giao hàng, dependency injection"
```

---

## 7. Ba cách tiêm, và vì sao chọn constructor

Spring đưa dependency vào được bằng ba lối:

```java
// 1. Qua constructor: NÊN DÙNG
public ShippingController(ShippingPolicy shippingPolicy) {
    this.shippingPolicy = shippingPolicy;
}

// 2. Qua setter: dùng cho thứ có cũng được, không có cũng được
@Autowired
public void setShippingPolicy(ShippingPolicy shippingPolicy) {
    this.shippingPolicy = shippingPolicy;
}

// 3. Thẳng vào field: gặp rất nhiều trong code cũ, nên tránh
@Autowired
private ShippingPolicy shippingPolicy;
```

`@Autowired` nghĩa là "chỗ này cần Spring đưa vào". Với constructor duy nhất thì khỏi ghi.

| | Constructor | Setter | Field |
| :--- | :---: | :---: | :---: |
| Dùng được `final` | Có | Không | Không |
| Tạo xong là đủ đồ, không bao giờ `null` | Có | Không | Không |
| `new` bằng tay trong test | Dễ | Được | Phải dùng reflection |
| Nhìn vào biết ngay class cần gì | Có | Khó | Khó |
| Class cần quá nhiều thứ thì lộ ra | Có, constructor dài ngoằng | Không | Không, nên dễ phình to |

Dòng cuối là lợi ích ít người để ý: constructor có tám tham số là tiếng chuông báo **class này ôm quá nhiều việc**, nên tách ra.

> Đào sâu hơn: [Constructor injection](../core/01-constructor-injection.md), [Setter và field injection](../core/03-setter-and-field-injection.md).

---

## 8. Đoán kết quả

### 8.1. Tự `new` thì sao?

```java
@RestController
public class TestController {

    @GetMapping("/test")
    public long test() {
        ShippingController c = new ShippingController(null);
        return c.fee(100).total();
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

Lỗi `NullPointerException`, khách nhận mã 500. Object do **bạn** `new` ra thì Spring không hề biết, nên không ai đưa gì vào. Chỉ những object do container tạo mới được nối dây. Muốn dùng `ShippingController` (hay bất kỳ bean nào) thì **xin qua constructor**, đừng `new`.

</details>

### 8.2. Mấy object?

Mười class khác nhau đều xin `ShippingPolicy` qua constructor. Có bao nhiêu object `StandardShippingPolicy` được tạo?

<details>
<summary><b>Xem đáp án</b></summary>

**Một.** Container tạo một lần, nhớ lại, rồi đưa đúng cái đó cho cả mười class. Giống `beans.containsKey(impl)` trong `MiniContainer`. Kiểu "mỗi class một object dùng chung" này gọi là *singleton*, mặc định của Spring. Bài 4 sẽ nói về cái bẫy đi kèm.

</details>

### 8.3. Hai người cùng đáp ứng

Thêm class `FreeShippingPolicy implements ShippingPolicy`, cũng gắn `@Component`. Giờ có **hai** ứng viên. Spring chọn ai?

<details>
<summary><b>Xem đáp án</b></summary>

Không chọn ai cả. Ứng dụng **không khởi động**, báo tìm thấy hai bean trong khi chỉ cần một. Spring không đoán bừa, vì đoán sai chuyện tiền bạc thì hậu quả lớn. Cách chỉ định là nội dung chính của bài 4.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `required a bean of type '...' that could not be found` | Thiếu nhãn, sai package, hoặc chưa có class cài đặt | Bốn nguyên nhân ở mục 6.6 |
| `required a single bean, but 2 were found` | Có nhiều class cùng cài đặt interface | Bài 4 |
| `NullPointerException` ở dependency | Bạn tự `new` class đó | Xin qua constructor |
| `NullPointerException` ngay trong constructor khi dùng `@Autowired` trên field | Field được đưa vào **sau khi** constructor chạy xong | Chuyển sang constructor injection |
| Đặt `@Component` lên interface | Interface không tạo object được | Đặt lên class cài đặt |
| Class có hai constructor, Spring báo không tìm thấy constructor mặc định | Nó không biết dùng cái nào | Chỉ để một, hoặc gắn `@Autowired` lên cái cần dùng |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Class tự `new` thứ nó cần thì **dính chặt**: khó đổi, khó cấu hình, khó test.
> - **Dependency Injection:** nhận thứ mình cần từ bên ngoài, thường qua constructor.
> - **IoC:** quyền tạo và nối object chuyển từ class sang nơi khác.
> - **Container** làm việc đó tự động: đọc nhãn, xem constructor, tạo thứ được cần trước, nhớ lại.
> - Spring làm theo **hai giai đoạn**: đọc hết bản thiết kế (BeanDefinition), rồi mới tạo bean.
> - Mọi bean được tạo **lúc khởi động**, nên thiếu gì là biết ngay.
> - Dùng **constructor injection** với field `final`.
> - Chỉ object do Spring tạo mới được tiêm. Đừng tự `new` một bean.

**Trả lời phỏng vấn trong 30 giây:** *"IoC là nguyên tắc đảo ngược quyền điều khiển: class không tự tạo thứ nó phụ thuộc mà giao cho bên ngoài. DI là cách hiện thực nguyên tắc đó, đưa phụ thuộc vào qua constructor, setter hoặc field. Trong Spring, ApplicationContext là container: nó quét các class có annotation, tạo bean definition, rồi tạo bean theo đúng thứ tự phụ thuộc. Lợi ích là các class chỉ phụ thuộc vào interface nên dễ thay thế và dễ kiểm thử. Em dùng constructor injection vì field để final được và nhìn vào biết ngay class cần gì."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Bỏ chữ `new`

Đoạn code sau có hai chỗ trói chặt. Sửa lại theo DI bằng tay, chưa cần Spring:

```java
class WelcomeService {
    private final EmailSender sender = new EmailSender("smtp.example.com");

    void welcome(String customer) {
        String time = java.time.LocalTime.now().getHour() < 12 ? "Chào buổi sáng " : "Chào ";
        sender.send(time + customer);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Chỗ thứ nhất dễ thấy. Chỗ thứ hai kín hơn: `LocalTime.now()` cũng là một thứ lấy từ bên ngoài, khiến không thể test "buổi sáng" vào buổi chiều.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.Clock;
import java.time.Instant;
import java.time.LocalTime;
import java.time.ZoneId;

interface MessageSender {
    void send(String text);
}

class WelcomeService {
    private final MessageSender sender;
    private final Clock clock;                                     // cái đồng hồ cũng được đưa vào

    WelcomeService(MessageSender sender, Clock clock) {
        this.sender = sender;
        this.clock = clock;
    }

    void welcome(String customer) {
        String greeting = LocalTime.now(clock).getHour() < 12 ? "Chào buổi sáng " : "Chào ";
        sender.send(greeting + customer);
    }
}

public class Main {
    public static void main(String[] args) {
        ZoneId vn = ZoneId.of("Asia/Ho_Chi_Minh");
        Clock eightAm = Clock.fixed(Instant.parse("2026-12-28T01:00:00Z"), vn);      // 8 giờ sáng ở Việt Nam
        Clock threePm = Clock.fixed(Instant.parse("2026-12-28T08:00:00Z"), vn);
        new WelcomeService(System.out::println, eightAm).welcome("An");
        new WelcomeService(System.out::println, threePm).welcome("Bình");
    }
}
```

**Kết quả:**

```text
Chào buổi sáng An
Chào Bình
```

`Clock` là class có sẵn của Java cho đúng mục đích này. Project `shop` cũng sẽ có một bean `Clock` ở bài 4.

</details>

### 11.2. Vừa: Phí theo quận

Thêm vào project một `DistrictSurcharge` (`@Component`) có phương thức `long surcharge(String district)`: quận `"Can Gio"` cộng 20.000, còn lại 0. Cho `/api/shipping/fee` nhận thêm tham số `district` (không bắt buộc) và cộng vào phí. Vẽ ra giấy: controller giờ cần mấy thứ?

<details>
<summary><b>Gợi ý</b></summary>

Constructor nhận **hai** tham số, Spring đưa cả hai. Tham số không bắt buộc: `@RequestParam(defaultValue = "")`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/shipping/DistrictSurcharge.java`:

```java
package com.example.shop.shipping;

import org.springframework.stereotype.Component;

@Component
public class DistrictSurcharge {

    public long surcharge(String district) {
        return district.equalsIgnoreCase("Can Gio") ? 20_000 : 0;
    }
}
```

**Sửa file** `src/main/java/com/example/shop/shipping/ShippingController.java`, nội dung đầy đủ:

```java
package com.example.shop.shipping;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ShippingController {

    private final ShippingPolicy shippingPolicy;
    private final DistrictSurcharge districtSurcharge;

    public ShippingController(ShippingPolicy shippingPolicy, DistrictSurcharge districtSurcharge) {
        this.shippingPolicy = shippingPolicy;
        this.districtSurcharge = districtSurcharge;
    }

    record Quote(long subtotal, long fee, long total) {
    }

    @GetMapping("/api/shipping/fee")
    public Quote fee(@RequestParam long subtotal, @RequestParam(defaultValue = "") String district) {
        long fee = shippingPolicy.fee(subtotal) + districtSurcharge.surcharge(district);
        return new Quote(subtotal, fee, subtotal + fee);
    }
}
```

```http
GET http://localhost:8080/api/shipping/fee?subtotal=200000&district=Can Gio
```

**Trả về `200 OK`:**

```json
{"subtotal": 200000, "fee": 50000, "total": 250000}
```

(Trên thanh địa chỉ, trình duyệt tự đổi dấu cách thành `%20`.) Bạn chỉ khai báo thêm một tham số ở constructor. Không có dòng nào phải sửa ở chỗ "lắp ráp", vì chỗ đó là Spring lo. Thử xong thì `git restore .` và xóa file mới, vì các bài sau không dùng tới.

</details>

### 11.3. Khó: Bắt vòng lặp

Trong `MiniContainer`, nếu `A` cần `B` mà `B` lại cần `A` thì sao? Sửa container để nó báo lỗi rõ ràng, ghi cả đường đi, thay vì chạy tới khi tràn bộ nhớ.

<details>
<summary><b>Gợi ý</b></summary>

Giữ một danh sách những class **đang được tạo dở**. Sắp tạo một class mà thấy nó đã nằm trong danh sách đó thì là vòng lặp.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.reflect.Constructor;
import java.util.HashMap;
import java.util.LinkedHashSet;
import java.util.Map;
import java.util.Set;

class MiniContainer {
    private final Map<Class<?>, Object> beans = new HashMap<>();
    private final Set<Class<?>> creating = new LinkedHashSet<>();          // đang tạo dở, giữ thứ tự

    <T> T getBean(Class<T> type) {
        if (!beans.containsKey(type)) {
            if (!creating.add(type)) {                                     // đã có trong danh sách: quay vòng
                StringBuilder path = new StringBuilder();
                creating.forEach(c -> path.append(c.getSimpleName()).append(" -> "));
                throw new IllegalStateException("Circular dependency: " + path + type.getSimpleName());
            }
            beans.put(type, create(type));
            creating.remove(type);
        }
        return type.cast(beans.get(type));
    }

    private Object create(Class<?> type) {
        try {
            Constructor<?> constructor = type.getDeclaredConstructors()[0];
            Object[] args = new Object[constructor.getParameterCount()];
            for (int i = 0; i < args.length; i++) {
                args[i] = getBean(constructor.getParameterTypes()[i]);
            }
            return constructor.newInstance(args);
        } catch (ReflectiveOperationException e) {
            throw new IllegalStateException(e);
        }
    }
}

class OrderService {
    OrderService(CustomerService customers) {
    }
}

class CustomerService {
    CustomerService(OrderService orders) {
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            new MiniContainer().getBean(OrderService.class);
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Circular dependency: OrderService -> CustomerService -> OrderService
```

Spring thật cũng giữ một danh sách "đang tạo dở" như vậy, và cũng báo lỗi kèm hình vẽ vòng lặp. Cách gỡ sẽ có ở bài 4.

</details>

---

## 12. Câu hỏi ôn tập

### Nỗi đau

<details>
<summary><b>Câu 1:</b> Dependency là gì?</summary>

Là object mà một class cần để làm được việc của nó, ví dụ `CheckoutService` cần một cách tính phí giao.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao tự <code>new</code> dependency bên trong class là không tốt?</summary>

Class đó dính chặt vào một cách cài đặt, phải biết cách tạo, và bên ngoài không thay được, nên khó đổi và khó test.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao nên khai báo kiểu là interface?</summary>

Class chỉ biết "làm được gì", không biết "ai làm", nên thay cách cài đặt mà không phải sửa nó.

</details>

<details>
<summary><b>Câu 4:</b> Chữ <code>new</code> có biến mất khi dùng DI không?</summary>

Không, nó được dồn về một chỗ: hàm `main` nếu làm bằng tay, hoặc container nếu dùng Spring.

</details>

### IoC và DI

<details>
<summary><b>Câu 5:</b> Dependency Injection là gì, nói một câu?</summary>

Class không tự tạo thứ nó cần mà được đưa vào từ bên ngoài.

</details>

<details>
<summary><b>Câu 6:</b> Không có Spring thì làm DI được không?</summary>

Được. Chỉ cần nhận dependency qua constructor và tạo chúng ở hàm `main`.

</details>

<details>
<summary><b>Câu 7:</b> IoC khác DI thế nào?</summary>

IoC là ý tưởng chuyển quyền tạo và nối object ra bên ngoài. DI là cách làm cụ thể để đạt điều đó.

</details>

<details>
<summary><b>Câu 8:</b> "Đảo ngược" trong IoC là đảo cái gì?</summary>

Đảo quyền quyết định: trước đây class tự chọn và tự tạo, giờ nó ngồi yên và được đưa cho.

</details>

<details>
<summary><b>Câu 9:</b> IoC container là gì?</summary>

Là chương trình tự tạo, nối và giữ các object. Trong Spring nó là `ApplicationContext`.

</details>

### Bên trong container

<details>
<summary><b>Câu 10:</b> Container tự viết trong bài làm ba việc gì?</summary>

Biết class nào mình quản lý nhờ nhãn, xem constructor để tạo thứ được cần trước, và nhớ object đã tạo để dùng lại.

</details>

<details>
<summary><b>Câu 11:</b> Container biết constructor cần gì bằng cách nào?</summary>

Dùng reflection để hỏi class về constructor và kiểu các tham số lúc chương trình đang chạy.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao thứ tự tạo bean không theo thứ tự quét thấy?</summary>

Vì bean nào cần thứ khác thì thứ đó phải được tạo trước. Thứ tự được suy ra từ constructor.

</details>

<details>
<summary><b>Câu 13:</b> BeanDefinition là gì?</summary>

Bản mô tả một bean: tên, class, cần những gì. Nó có trước khi object thật được tạo.

</details>

<details>
<summary><b>Câu 14:</b> Hai giai đoạn làm việc của Spring là gì?</summary>

Giai đoạn một đọc hết các bản thiết kế, giai đoạn hai mới tạo và nối các bean.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao phải đọc hết bản thiết kế rồi mới tạo?</summary>

Để biết đủ mọi ứng viên mà chọn đúng, và để phần tự cấu hình có cơ hội thêm bớt trước khi tạo.

</details>

<details>
<summary><b>Câu 16:</b> Các bean được tạo lúc nào?</summary>

Mặc định là lúc khởi động, trước khi Tomcat mở cửa nhận khách.

</details>

<details>
<summary><b>Câu 17:</b> Tạo mọi bean lúc khởi động có lợi gì?</summary>

Thiếu hay sai cấu hình là biết ngay lúc bật, không đợi tới khi khách bấm vào mới hỏng.

</details>

### Dùng trong project

<details>
<summary><b>Câu 18:</b> <code>@Component</code> có nghĩa gì?</summary>

Dặn Spring tạo và quản lý một object của class này.

</details>

<details>
<summary><b>Câu 19:</b> <code>@RestController</code> có phải là <code>@Component</code> không?</summary>

Có, nó là một `@Component` thêm ý nghĩa nhận request và trả dữ liệu.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao <code>ShippingController</code> nhận được <code>StandardShippingPolicy</code> dù chỉ khai báo <code>ShippingPolicy</code>?</summary>

Vì trong container chỉ có một bean thuộc kiểu `ShippingPolicy`, chính là nó.

</details>

<details>
<summary><b>Câu 21:</b> Mười class cùng xin một bean thì có mấy object?</summary>

Một. Mặc định Spring dùng chung một object cho cả ứng dụng.

</details>

<details>
<summary><b>Câu 22:</b> Lỗi <code>required a bean of type ... could not be found</code> thường do đâu?</summary>

Quên nhãn trên class, class nằm ngoài package gốc, chưa viết class cài đặt, hoặc thiếu thư viện hay cấu hình.

</details>

<details>
<summary><b>Câu 23:</b> Có hai bean cùng cài đặt một interface thì sao?</summary>

Spring báo lỗi lúc khởi động vì không biết chọn cái nào, phải chỉ định rõ.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao object tự <code>new</code> lại không được tiêm gì?</summary>

Container chỉ lo cho object do nó tạo ra, không biết tới object của người khác.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao trong project tiền được lưu bằng <code>long</code>?</summary>

Tiền Việt Nam không có số lẻ, số nguyên thì chính xác tuyệt đối. `double` làm tròn sai số lẻ.

</details>

### Cách tiêm

<details>
<summary><b>Câu 26:</b> Kể ba cách tiêm.</summary>

Qua constructor, qua setter, và thẳng vào field bằng `@Autowired`.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao nên dùng constructor injection?</summary>

Field để `final` được, tạo xong là đủ đồ, dễ `new` trong test, và nhìn vào biết class cần gì.

</details>

<details>
<summary><b>Câu 28:</b> Khi nào phải viết <code>@Autowired</code> trên constructor?</summary>

Khi class có nhiều constructor và cần chỉ rõ cái nào. Chỉ có một thì không cần.

</details>

<details>
<summary><b>Câu 29:</b> Constructor có quá nhiều tham số nói lên điều gì?</summary>

Class đang ôm quá nhiều việc, nên tách ra.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao DI làm code dễ kiểm thử?</summary>

Có thể đưa vào một bản giả, thử riêng phần logic mà không cần database, mạng hay cả Spring.

</details>

---

| [« Bài 2: Tạo project](./02-project-setup.md) | [Về đầu trang](#bài-3-ioc-và-dependency-injection-trái-tim-của-spring) | [Bài 4: Bean từ A tới Z »](./04-beans.md) |
| :--- | :---: | ---: |
