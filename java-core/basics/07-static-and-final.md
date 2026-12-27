# Bài 7: static, final và thứ tự khởi tạo (static & final)

> **Java Core · Nhập môn · Bài 7/9**
>
> `static` và `final` là hai từ khóa bạn đã gõ hàng trăm lần (ngay trong `public static void main`), nhưng ít ai giải thích được trọn vẹn. Vì sao gọi phương thức thường từ `main` thì báo lỗi? `final List` có thêm phần tử được không? Đoạn code có khối `static`, khối thường và constructor thì cái nào chạy trước? Bài này trả lời hết, kèm những lỗi thật mà `static` dùng sai gây ra.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt thành viên của **lớp** và của **đối tượng**
- [x] Giải thích lỗi "non-static method cannot be referenced from a static context"
- [x] Biết `final` khóa cái gì ở biến, phương thức, lớp
- [x] Đoán đúng thứ tự khởi tạo, kể cả khi có kế thừa
- [x] Biết khi nào **không** nên dùng `static`

**Bản đồ bài học:**

```mermaid
mindmap
  root((static và final))
    static
      Thuộc về lớp
      Trường chung
      Phương thức tiện ích
      Khối static
    final
      Biến gán một lần
      Phương thức không ghi đè
      Lớp không kế thừa
    Kết hợp
      Hằng số
      Bất biến
    Thứ tự khởi tạo
      static của cha rồi con
      instance của cha
      instance của con
    Dùng sai
      Trạng thái toàn cục
      Rò rỉ dữ liệu giữa người dùng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **lớp học**: cái bảng đen là `static`, cả lớp dùng chung một cái. Cuốn vở là của từng em. Hỏi "bảng viết gì" thì không cần nói tên học sinh. Hỏi "vở viết gì" thì phải nói **vở của ai**.
> 2. `final` là **mực không tẩy được**: viết một lần, không sửa.
> 3. Khi dạy thứ tự khởi tạo, cho từng em đọc to một dòng `println`, xếp hàng theo đúng thứ tự chạy ở [mục 4](#4-thứ-tự-khởi-tạo).

> [!NOTE]
> **Kiến thức cần có trước:** [Lớp và đối tượng](../oop/01-class-and-object.md). Mục 4.2 cần thêm [Kế thừa](../oop/03-inheritance.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [static: của lớp, không của riêng ai](#1-static-của-lớp-không-của-riêng-ai)
2. [Dùng static thế nào cho đúng](#2-dùng-static-thế-nào-cho-đúng)
3. [final: gán một lần](#3-final-gán-một-lần)
4. [Thứ tự khởi tạo](#4-thứ-tự-khởi-tạo)
5. [Lỗi thật: dữ liệu người này hiện sang người kia](#5-lỗi-thật-dữ-liệu-người-này-hiện-sang-người-kia)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Ví dụ tổng hợp: cấp mã đơn hàng](#7-ví-dụ-tổng-hợp-cấp-mã-đơn-hàng)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Lớp 5A có một **bảng đen** và ba mươi học sinh, mỗi em một **cuốn vở**.

Cô viết lên bảng "Sĩ số: 30". Cả lớp cùng nhìn thấy một con số. Có bạn mới chuyển tới, cô sửa thành 31, ai nhìn lên cũng thấy 31. Không cần sửa ba mươi mốt cuốn vở.

Một hôm thầy hiệu trưởng đứng ở cửa hỏi: *"Trong vở viết gì?"* Cả lớp ngơ ngác: **vở của ai**, thưa thầy? Còn nếu thầy hỏi *"Trên bảng viết gì?"* thì trả lời được ngay, kể cả hôm lớp chưa có học sinh nào.

Trên tường còn có một câu khẩu hiệu **khắc vào gỗ**: "TIÊN HỌC LỄ". Không ai sửa được.

Rồi có chuyện: bạn Nam lười, ghi **điểm kiểm tra của mình lên bảng**. Bạn kế tiếp lên ghi điểm của bạn ấy, đè lên. Cuối giờ cô hỏi điểm của Nam, trên bảng là điểm của người khác.

- Bảng đen là **`static`**: một cái cho cả lớp.
- Vở là **thành viên thường** (instance): mỗi đối tượng một cái.
- Khẩu hiệu khắc gỗ là **`static final`**: hằng số.
- Ghi điểm riêng lên bảng chung là **lỗi hay gặp nhất** của `static`.

![Bảng đen chung cho cả lớp là static, vở của từng em là instance, khẩu hiệu khắc gỗ là static final](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/07-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`static`** | Thuộc về lớp, dùng chung cho mọi đối tượng | Bảng đen |
| **Instance** | Thuộc về từng đối tượng | Vở của từng em |
| **`final`** | Gán một lần, không đổi nữa | Khắc vào gỗ |
| **Hằng số (constant)** | `static final`, giá trị cố định, chung cho mọi nơi | Khẩu hiệu trên tường |
| **Khối `static`** | Đoạn code chạy một lần khi lớp được nạp | Dọn phòng trước ngày khai giảng |
| **Utility class** | Lớp chỉ chứa phương thức `static` | Hộp dụng cụ chung |
| **Ngữ cảnh static** | Nơi không có đối tượng nào để hỏi "của ai" | Thầy đứng ở cửa hỏi vọng vào |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 5 | Dùng đúng `static`, đọc hiểu lỗi quen thuộc |
| **Lần hai** | 2.3, 3, 7 | Viết hằng số, lớp tiện ích, đếm và cấp mã |
| **Khi ôn phỏng vấn** | 4, 6 | Đoán thứ tự khởi tạo, trả lời câu hỏi vặn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. static: của lớp, không của riêng ai

### 1.1. Trường static

```java
class Student {
    static int count = 0;            // một cái cho cả lớp Student
    String name;                     // mỗi học sinh một cái

    Student(String name) {
        this.name = name;
        count++;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Student.count);           // chưa có học sinh nào vẫn hỏi được
        Student a = new Student("An");
        Student b = new Student("Binh");
        System.out.println(Student.count);
        System.out.println(a.name + " " + b.name);
        b.count = 100;                               // viết được, nhưng gây hiểu lầm
        System.out.println(a.count);
    }
}
```

**Kết quả:**

```text
0
2
An Binh
100
```

![Hai đối tượng Student mỗi cái có name riêng, cùng nhìn lên một ô count của lớp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/07-memory.png)

Gọi qua **tên lớp** (`Student.count`), đừng gọi qua đối tượng (`b.count`). Máy chấp nhận cách sau, nhưng người đọc sẽ tưởng `count` là của riêng `b`.

### 1.2. Phương thức static

Phương thức `static` gọi được mà không cần tạo đối tượng: `Math.max(3, 5)`, `Integer.parseInt("7")`, `List.of(1, 2)`. Hợp với những việc chỉ phụ thuộc vào tham số đưa vào.

---

## 2. Dùng static thế nào cho đúng

### 2.1. Lỗi ai cũng từng gặp

```java
public class Main {
    String shop = "Tea House";

    void open() {
        System.out.println(shop + " is open");
    }

    public static void main(String[] args) {
        open();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:9: error: non-static method open() cannot be referenced from a static context
        open();
        ^
```

`main` là `static`, tức là chạy khi **chưa có đối tượng nào**. Gọi `open()` thì máy hỏi: mở quán **nào**? Đây chính là thầy hiệu trưởng đứng ở cửa hỏi "trong vở viết gì".

Sửa bằng cách tạo đối tượng:

```java
public class Main {
    String shop = "Tea House";

    void open() {
        System.out.println(shop + " is open");
    }

    public static void main(String[] args) {
        Main app = new Main();
        app.open();
    }
}
```

**Kết quả:**

```text
Tea House is open
```

> [!WARNING]
> Cách sửa mà IDE hay gợi ý là "Make `open` static", rồi `shop` cũng phải thành `static`, rồi mọi thứ đều `static`. Chương trình chạy, nhưng bạn vừa bỏ mất lập trình hướng đối tượng: không thể có hai quán được nữa.

Luật đầy đủ:

| Từ | Dùng trực tiếp thành viên static | Dùng trực tiếp thành viên instance |
| :--- | :---: | :---: |
| Phương thức `static` | Có | **Không**, phải có đối tượng |
| Phương thức thường | Có | Có |

Trong phương thức `static` cũng không có `this` và `super`, cùng lý do.

### 2.2. Khi nào nên dùng static?

| Nên | Ví dụ |
| :--- | :--- |
| Hằng số | `static final int MAX = 10;` |
| Hàm tính toán thuần: cùng đầu vào thì cùng đầu ra | `Math.max`, `StringUtils.isBlank` |
| Phương thức tạo đối tượng | `List.of(...)`, `LocalDate.now()` |
| Logger | `private static final Logger log = ...` |

| **Không** nên | Vì sao |
| :--- | :--- |
| Dữ liệu của từng người dùng | Mọi người dùng chung một ô, xem mục 5 |
| Danh sách cứ thêm mãi | Không bao giờ được dọn: [rò rỉ bộ nhớ](../jvm/05-memory-leaks.md) |
| Gọi database, gọi mạng | Không thay được bằng đồ giả khi viết test |
| Để đỡ phải gõ `new` | Mất đa hình, mất khả năng thay thế |

### 2.3. Lớp tiện ích

```java
final class Prices {                                    // final: không ai kế thừa
    private static final int VAT_PERCENT = 8;

    private Prices() {                                  // private: không ai tạo đối tượng
    }

    static int withVat(int price) {
        return price + price * VAT_PERCENT / 100;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Prices.withVat(50_000));
    }
}
```

**Kết quả:**

```text
54000
```

`java.lang.Math` và `java.util.Collections` được viết đúng theo khuôn này. Dùng nhiều có thể viết `import static java.lang.Math.max;` ở đầu file rồi gọi thẳng `max(3, 5)`. Hợp với `assertEquals` trong kiểm thử, còn trong code thường thì dùng ít thôi, vì người đọc không biết hàm từ đâu ra.

---

## 3. final: gán một lần

### 3.1. Ba chỗ đặt final

| Đặt ở | Nghĩa |
| :--- | :--- |
| **Biến** | Chỉ gán được **một lần** |
| **Phương thức** | Lớp con không [ghi đè](../oop/04-method-overriding.md) được |
| **Lớp** | Không ai [kế thừa](../oop/03-inheritance.md) được. `String`, `Integer` là như vậy |

```java
public class Main {
    public static void main(String[] args) {
        final int limit = 10;
        limit = 20;
        System.out.println(limit);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:4: error: cannot assign a value to final variable limit
        limit = 20;
        ^
```

### 3.2. final khóa biến, không khóa đối tượng

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        final List<String> menu = new ArrayList<>();
        menu.add("tea");                              // được: sửa BÊN TRONG đối tượng
        menu.add("cake");
        System.out.println(menu);
        // menu = new ArrayList<>();                  // không được: gán lại biến
        final List<String> fixed = List.copyOf(menu); // muốn khóa nội dung thì dùng danh sách bất biến
        try {
            fixed.add("milk");
        } catch (UnsupportedOperationException e) {
            System.out.println("cannot change");
        }
    }
}
```

**Kết quả:**

```text
[tea, cake]
cannot change
```

![final khóa mũi tên từ biến tới đối tượng, còn bên trong đối tượng vẫn sửa được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/07-final.png)

Đây là câu phỏng vấn hay gặp. Nhớ: `final` khóa **mũi tên**, không khóa **căn nhà**.

### 3.3. Thuộc tính final

Thuộc tính `final` phải được gán xong **trước khi constructor kết thúc**, ở chỗ khai báo hoặc trong constructor. Quên thì không biên dịch được:

```java
class Order {
    private final int id;
    private final String customer;

    Order(int id) {
        this.id = id;
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: variable customer might not have been initialized
    }
    ^
```

Đó là lợi ích lớn: đối tượng không bao giờ ở trạng thái thiếu dữ liệu. Vì vậy tiêm phụ thuộc trong [Spring](../../spring-boot/basics/03-ioc-and-di.md) luôn dùng thuộc tính `private final` với constructor.

**Thói quen tốt:** thuộc tính nào không cần đổi thì cứ để `final`. Khi thật sự cần đổi mới bỏ.

### 3.4. Hằng số

`public static final double VAT = 0.08;`: chung cho mọi đối tượng, không đổi, viết HOA_CÓ_GẠCH_DƯỚI. Đặt hằng số ở lớp **liên quan tới nó**, đừng gom tất cả vào một lớp `Constants` khổng lồ. Một nhóm giá trị cố định thuộc cùng một loại (trạng thái đơn hàng, thứ trong tuần) thì dùng [enum](../oop/11-enum.md).

---

## 4. Thứ tự khởi tạo

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 4.1. Trong một lớp

```java
class Shop {
    static String brand = log("1. static field");
    String name = log("3. instance field");

    static {
        log("2. static block");
    }

    {
        log("4. instance block");
    }

    Shop() {
        log("5. constructor");
    }

    static String log(String s) {
        System.out.println(s);
        return s;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("main starts");
        new Shop();
        System.out.println("--- second object");
        new Shop();
    }
}
```

**Kết quả:**

```text
main starts
1. static field
2. static block
3. instance field
4. instance block
5. constructor
--- second object
3. instance field
4. instance block
5. constructor
```

Ba luật:

1. Phần **`static`** chạy **một lần duy nhất**, lúc lớp được dùng lần đầu. Để ý "main starts" in ra trước.
2. Phần **instance** (trường và khối) chạy **mỗi lần** `new`, trước thân constructor.
3. Trong mỗi phần, chạy từ **trên xuống dưới** theo thứ tự viết.

### 4.2. Khi có kế thừa

```java
class Parent {
    static {
        System.out.println("1. Parent static");
    }

    {
        System.out.println("3. Parent instance");
    }

    Parent() {
        System.out.println("4. Parent constructor");
    }
}

class Child extends Parent {
    static {
        System.out.println("2. Child static");
    }

    {
        System.out.println("5. Child instance");
    }

    Child() {
        System.out.println("6. Child constructor");
    }
}

public class Main {
    public static void main(String[] args) {
        new Child();
        System.out.println("---");
        new Child();
    }
}
```

**Kết quả:**

```text
1. Parent static
2. Child static
3. Parent instance
4. Parent constructor
5. Child instance
6. Child constructor
---
3. Parent instance
4. Parent constructor
5. Child instance
6. Child constructor
```

![Thứ tự sáu bước: static của cha, static của con, rồi instance và constructor của cha, rồi của con](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/07-order.png)

Mẹo nhớ: **static trước, cha trước**. Xây móng (cha) xong mới xây tầng (con).

---

## 5. Lỗi thật: dữ liệu người này hiện sang người kia

```java
class Cart {
    static String owner;                              // SAI: một ô chung cho mọi giỏ hàng
    String safeOwner;                                 // ĐÚNG: mỗi giỏ một ô

    Cart(String name) {
        owner = name;
        safeOwner = name;
    }
}

public class Main {
    public static void main(String[] args) {
        Cart an = new Cart("An");
        Cart binh = new Cart("Binh");                 // Bình vừa đăng nhập
        System.out.println("An sees: " + an.owner);
        System.out.println("An sees: " + an.safeOwner);
    }
}
```

**Kết quả:**

```text
An sees: Binh
An sees: An
```

Trên máy của lập trình viên, chỉ có một người dùng nên **chạy đúng**. Lên thật, hai người cùng vào là An thấy giỏ hàng của Bình. Đây là một trong những lỗi nghiêm trọng nhất mà `static` gây ra.

Trong web, "mỗi đối tượng một ô" vẫn chưa đủ: bean của Spring mặc định là **singleton**, một đối tượng phục vụ mọi người dùng. Vì vậy cũng đừng cất dữ liệu người dùng vào thuộc tính thường của `@Service`.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Ghi đè phương thức static được không?

**Không.** Lớp con viết lại phương thức `static` cùng tên thì gọi là **che khuất** (hiding): gọi theo kiểu khai báo của biến, không theo đối tượng thật. Ví dụ ở [Kế thừa mục 6](../oop/03-inheritance.md#6-che-khuất-thuộc-tính-và-phương-thức-static).

### 6.2. Hằng số bị chép thẳng vào nơi dùng

`static final int MAX = 10;` là hằng số biên dịch. Lớp khác dùng `Config.MAX` thì trong file `.class` của nó ghi thẳng số `10`. Đổi `MAX` thành `20` mà chỉ biên dịch lại `Config` thì lớp kia vẫn dùng 10. Vì vậy khi thấy lạ, hãy build lại **toàn bộ** project.

### 6.3. final, finally, finalize

Ba từ chẳng liên quan gì nhau, hay bị hỏi chung: `final` là từ khóa của bài này. [`finally`](../exceptions/02-try-catch-finally.md) là khối luôn chạy sau `try`. `finalize()` là phương thức cũ được gọi trước khi dọn rác, **đã bị đánh dấu gỡ bỏ**, không dùng nữa.

### 6.4. Lỗi trong khối static

Khối `static` ném lỗi thì lớp đó **hỏng luôn** cho tới khi khởi động lại: lần đầu là `ExceptionInInitializerError`, từ lần sau là `NoClassDefFoundError`. Thấy lỗi thứ hai thì tìm ngược lên trong log xem lỗi thứ nhất. Chi tiết ở [Nạp lớp](../jvm/02-class-loading.md).

### 6.5. final có làm chương trình nhanh hơn không?

Hầu như không. Trình biên dịch JIT tự nhận ra biến không đổi. Dùng `final` là để **người đọc yên tâm** và để máy bắt lỗi giúp, và trong đa luồng, thuộc tính `final` được bảo đảm mọi luồng nhìn thấy đúng giá trị sau khi constructor xong.

---

## 7. Ví dụ tổng hợp: cấp mã đơn hàng

```java
import java.util.concurrent.atomic.AtomicInteger;

final class Order {
    private static final String PREFIX = "OD";                         // hằng số
    private static final AtomicInteger NEXT = new AtomicInteger(1);    // bộ đếm chung, an toàn với nhiều luồng

    private final String id;                                           // mỗi đơn một mã, không đổi
    private final int total;

    private Order(String id, int total) {
        this.id = id;
        this.total = total;
    }

    static Order create(int total) {                                   // phương thức tạo
        if (total <= 0) {
            throw new IllegalArgumentException("Total must be positive");
        }
        return new Order(PREFIX + String.format("%04d", NEXT.getAndIncrement()), total);
    }

    static int issued() {
        return NEXT.get() - 1;
    }

    @Override
    public String toString() {
        return id + " " + total;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Order.create(50_000));
        System.out.println(Order.create(120_000));
        try {
            Order.create(0);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
        System.out.println(Order.create(30_000));
        System.out.println("issued " + Order.issued());
    }
}
```

**Kết quả:**

```text
OD0001 50000
OD0002 120000
Total must be positive
OD0003 30000
issued 3
```

Mỗi từ khóa có mặt vì một lý do: `PREFIX` không đổi, `NEXT` chung cho mọi đơn, `id` riêng từng đơn. Bộ đếm này về 1 khi khởi động lại chương trình, nên ứng dụng thật để database cấp mã (`AUTO_INCREMENT`).

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Thứ tự viết có quan trọng

```java
public class Main {
    static int a = compute();
    static int b = 5;

    static int compute() {
        return b + 1;
    }

    public static void main(String[] args) {
        System.out.println(a + " " + b);
    }
}
```

**Kết quả:**

```text
1 5
```

Lúc `a` được tính, `b` chưa tới lượt gán nên vẫn là mặc định **0**. Đổi `b` thành `static final int b = 5` thì ra `6 5`, vì hằng số được điền từ lúc biên dịch.

### 8.2. Gọi static qua null

```java
public class Main {
    static void hello() {
        System.out.println("hello");
    }

    public static void main(String[] args) {
        Main m = null;
        m.hello();
    }
}
```

**Kết quả:**

```text
hello
```

Không có `NullPointerException`. Máy chỉ nhìn **kiểu** của `m` rồi gọi `Main.hello()`, không đụng tới đối tượng. Một lý do nữa để đừng gọi `static` qua biến.

### 8.3. Đếm bao nhiêu lần?

```java
class Counter {
    static int shared = 0;
    int own = 0;

    Counter hit() {
        shared++;
        own++;
        return this;
    }
}

public class Main {
    public static void main(String[] args) {
        Counter a = new Counter().hit().hit();
        Counter b = new Counter().hit();
        System.out.println(a.own + " " + b.own + " " + Counter.shared);
    }
}
```

**Kết quả:**

```text
2 1 3
```

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Gọi phương thức thường trực tiếp từ `main` | Lỗi "non-static...". Tạo đối tượng trước |
| 2 | Sửa lỗi trên bằng cách cho mọi thứ thành `static` | Mất hướng đối tượng. Dùng `new` |
| 3 | Cất dữ liệu người dùng vào trường `static` | Người này thấy dữ liệu người kia |
| 4 | Nghĩ `final List` là danh sách không sửa được | Chỉ khóa biến. Dùng `List.copyOf` |
| 5 | `static List` thêm mãi không xóa | Rò rỉ bộ nhớ |
| 6 | `static int count++` với nhiều luồng | Đếm thiếu. Dùng `AtomicInteger` |
| 7 | Gọi static qua đối tượng: `b.count` | Gây hiểu lầm. Viết `Student.count` |
| 8 | Gọi phương thức ghi đè được bên trong constructor của cha | Trường của lớp con chưa được gán |
| 9 | Quên `private` constructor ở lớp tiện ích | Người khác tạo được đối tượng vô nghĩa |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **`static`**: thuộc về **lớp**, có một bản duy nhất, gọi qua tên lớp.
> - Phương thức `static` không có `this`, không dùng trực tiếp thành viên thường.
> - **`final`** ở biến: gán một lần. Ở phương thức: không ghi đè. Ở lớp: không kế thừa.
> - `final` khóa **biến**, không khóa nội dung đối tượng.
> - `static final` là hằng số.
> - Thứ tự: **static của cha, static của con** (một lần), rồi **instance và constructor của cha, rồi của con** (mỗi lần `new`).
> - Không cất dữ liệu người dùng vào `static`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: static hay không?

Lớp `Employee` có các thành viên sau. Cái nào nên `static`, cái nào nên `final`, cái nào cả hai?

`name`, `companyName`, `MAX_VACATION_DAYS`, `salary`, `employeeId`, `totalEmployees`

<details>
<summary><b>Gợi ý</b></summary>

Hỏi hai câu: "có phải mọi nhân viên dùng chung không?" và "có bao giờ đổi không?".

</details>

<details>
<summary><b>Lời giải</b></summary>

| Thành viên | Chọn | Vì sao |
| :--- | :--- | :--- |
| `name` | Không cái nào | Riêng từng người, có thể đổi |
| `companyName` | `static` | Chung. Thêm `final` nếu không bao giờ đổi |
| `MAX_VACATION_DAYS` | `static final` | Hằng số |
| `salary` | Không cái nào | Riêng, thay đổi |
| `employeeId` | `final` | Riêng từng người, cấp một lần |
| `totalEmployees` | `static` | Chung, thay đổi |

</details>

### 11.2. Vừa: Singleton

Viết lớp `Settings` chỉ có **đúng một** đối tượng trong cả chương trình, lấy bằng `Settings.getInstance()`.

**Kết quả cần in ra:**

```text
created once
en
true
```

<details>
<summary><b>Gợi ý</b></summary>

Constructor `private`, một trường `private static final` giữ đối tượng duy nhất, một phương thức `static` trả về nó.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Settings {
    private static final Settings INSTANCE = new Settings();
    private String language = "vi";

    private Settings() {
        System.out.println("created once");
    }

    static Settings getInstance() {
        return INSTANCE;
    }

    String language() {
        return language;
    }

    void language(String value) {
        language = value;
    }
}

public class Main {
    public static void main(String[] args) {
        Settings.getInstance().language("en");
        System.out.println(Settings.getInstance().language());
        System.out.println(Settings.getInstance() == Settings.getInstance());
    }
}
```

JVM bảo đảm phần `static` chỉ chạy một lần, kể cả khi nhiều luồng cùng gọi, nên cách này an toàn mà không cần khóa. Trong Spring, bạn không phải tự viết: bean mặc định đã là singleton. Các cách viết khác và mặt trái của mẫu này nằm ở [bài Singleton](../../design-patterns/creational/01-singleton.md).

</details>

### 11.3. Khó: Bẫy gọi phương thức trong constructor

Đoán đoạn code dưới in ra gì, giải thích, rồi sửa.

```java
class Base {
    Base() {
        print();
    }

    void print() {
        System.out.println("base");
    }
}

class Derived extends Base {
    private String name = "derived";

    @Override
    void print() {
        System.out.println(name.length());
    }
}
```

**Kết quả khi gọi `new Derived()`, sau khi sửa:**

```text
7
```

<details>
<summary><b>Gợi ý</b></summary>

Dùng thứ tự ở mục 4.2: constructor của `Base` chạy ở bước 4, `name = "derived"` chạy ở bước 5.

</details>

<details>
<summary><b>Lời giải</b></summary>

Code gốc ném `NullPointerException`: `print()` của `Derived` được gọi khi `name` vẫn còn là `null`. Sửa: không gọi phương thức ghi đè được trong constructor, để người tạo đối tượng gọi sau khi xong.

```java
class Base {
    void print() {
        System.out.println("base");
    }
}

class Derived extends Base {
    private final String name = "derived";

    @Override
    void print() {
        System.out.println(name.length());
    }
}

public class Main {
    public static void main(String[] args) {
        Derived d = new Derived();
        d.print();
    }
}
```

</details>

---

## 12. Câu hỏi ôn tập

### static

<details>
<summary><b>Câu 1:</b> <code>static</code> nghĩa là gì?</summary>

Thành viên thuộc về lớp, chỉ có một bản dùng chung, không gắn với đối tượng nào. Gọi được mà không cần `new`.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao <code>main</code> là <code>static</code>?</summary>

JVM gọi `main` lúc chương trình vừa bắt đầu, khi chưa có đối tượng nào.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao phương thức <code>static</code> không dùng trực tiếp được thuộc tính thường?</summary>

Thuộc tính thường nằm trong từng đối tượng. Không có đối tượng thì không biết lấy của ai.

</details>

<details>
<summary><b>Câu 4:</b> Sửa lỗi "non-static method cannot be referenced" thế nào cho đúng?</summary>

Tạo đối tượng rồi gọi trên đó. Đừng đổi mọi thứ thành `static`.

</details>

<details>
<summary><b>Câu 5:</b> Phương thức thường có gọi được phương thức <code>static</code> không?</summary>

Có. Đối tượng luôn biết lớp của nó. Chiều ngược lại mới không được.

</details>

<details>
<summary><b>Câu 6:</b> Trong phương thức <code>static</code> có <code>this</code> không?</summary>

Không, vì không có đối tượng hiện tại.

</details>

<details>
<summary><b>Câu 7:</b> Tạo 5 đối tượng thì có mấy bản của một trường <code>static</code>?</summary>

Một. Trường thường thì có 5 bản.

</details>

<details>
<summary><b>Câu 8:</b> Lớp tiện ích nên viết thế nào?</summary>

Lớp `final`, constructor `private`, mọi phương thức `static`. `Math` và `Collections` viết như vậy.

</details>

<details>
<summary><b>Câu 9:</b> Phương thức <code>static</code> có ghi đè được không?</summary>

Không, chỉ bị che khuất. Bản nào chạy phụ thuộc kiểu khai báo của biến, không phải đối tượng thật.

</details>

<details>
<summary><b>Câu 10:</b> Cất người dùng đang đăng nhập vào trường <code>static</code> có hại gì?</summary>

Mọi người dùng chung một ô, người đăng nhập sau đè lên người trước. An sẽ thấy dữ liệu của Bình.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao lỗi đó khó phát hiện khi tự thử?</summary>

Trên máy mình chỉ có một người dùng, nên luôn chạy đúng.

</details>

<details>
<summary><b>Câu 12:</b> Đếm bằng <code>static int count++</code> với nhiều luồng thì sao?</summary>

Đếm thiếu, vì `++` gồm ba bước đọc, cộng, ghi. Dùng `AtomicInteger`.

</details>

### final

<details>
<summary><b>Câu 13:</b> <code>final</code> ở biến, phương thức, lớp nghĩa là gì?</summary>

Biến chỉ gán một lần, phương thức không ghi đè được, lớp không kế thừa được.

</details>

<details>
<summary><b>Câu 14:</b> <code>final List&lt;String&gt; menu</code> có gọi <code>menu.add("tea")</code> được không?</summary>

Được. `final` chỉ cấm gán `menu` sang danh sách khác. Muốn khóa nội dung thì dùng `List.copyOf`.

</details>

<details>
<summary><b>Câu 15:</b> Thuộc tính <code>final</code> được gán ở đâu?</summary>

Ngay chỗ khai báo, trong khối khởi tạo, hoặc trong constructor. Hết constructor mà chưa gán là lỗi biên dịch.

</details>

<details>
<summary><b>Câu 16:</b> Lợi ích của thuộc tính <code>final</code>?</summary>

Không thể quên gán, không bị đổi sau khi tạo, và an toàn hơn khi nhiều luồng cùng đọc.

</details>

<details>
<summary><b>Câu 17:</b> Hằng số khai báo thế nào?</summary>

`public static final int MAX_SIZE = 10;`. Tên viết hoa, cách nhau bằng gạch dưới.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao <code>String</code> là lớp <code>final</code>?</summary>

Để không ai tạo lớp con phá tính bất biến của nó, điều mà String Pool và bảo mật dựa vào.

</details>

<details>
<summary><b>Câu 19:</b> <code>final</code>, <code>finally</code>, <code>finalize</code> khác nhau thế nào?</summary>

`final` khóa biến, phương thức, lớp. `finally` là khối luôn chạy sau `try`. `finalize` là phương thức cũ trước khi dọn rác, đã bị bỏ.

</details>

<details>
<summary><b>Câu 20:</b> <code>final</code> có làm chương trình nhanh hơn không?</summary>

Gần như không, JIT tự tối ưu. Giá trị của nó là giúp người đọc và bắt lỗi khi biên dịch.

</details>

<details>
<summary><b>Câu 21:</b> Đổi một hằng số mà nơi khác vẫn dùng giá trị cũ, vì sao?</summary>

Hằng số biên dịch được chép thẳng vào file `.class` của nơi dùng. Phải biên dịch lại cả những lớp đó.

</details>

### Thứ tự khởi tạo

<details>
<summary><b>Câu 22:</b> Khối <code>static</code> chạy khi nào, mấy lần?</summary>

Khi lớp được dùng lần đầu, đúng một lần cho cả chương trình.

</details>

<details>
<summary><b>Câu 23:</b> Khối khởi tạo thường chạy khi nào?</summary>

Mỗi lần `new`, trước thân constructor.

</details>

<details>
<summary><b>Câu 24:</b> Thứ tự đầy đủ khi <code>new Child()</code> lần đầu?</summary>

Static của cha, static của con, trường và khối của cha, constructor của cha, trường và khối của con, constructor của con.

</details>

<details>
<summary><b>Câu 25:</b> <code>new Child()</code> lần thứ hai thì khác gì?</summary>

Bỏ hai bước static, bốn bước còn lại chạy như cũ.

</details>

<details>
<summary><b>Câu 26:</b> <code>static int a = compute(); static int b = 5;</code> với <code>compute()</code> trả về <code>b + 1</code> thì <code>a</code> bằng mấy?</summary>

`1`. Lúc đó `b` vẫn là 0 vì các trường được gán từ trên xuống.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao không nên gọi phương thức ghi đè được trong constructor?</summary>

Bản của lớp con sẽ chạy khi thuộc tính của lớp con chưa được gán, thường ra `NullPointerException`.

</details>

<details>
<summary><b>Câu 28:</b> Khối <code>static</code> ném lỗi thì hậu quả là gì?</summary>

Lần đầu là `ExceptionInInitializerError`, các lần sau là `NoClassDefFoundError`. Lớp đó không dùng được nữa cho tới khi khởi động lại.

</details>

### Vận dụng

<details>
<summary><b>Câu 29:</b> Biến <code>m</code> đang <code>null</code>, gọi <code>m.hello()</code> với <code>hello</code> là <code>static</code> thì sao?</summary>

Vẫn chạy, vì máy chỉ dùng kiểu của `m`. Nhưng đừng viết vậy, hãy gọi `Main.hello()`.

</details>

<details>
<summary><b>Câu 30:</b> Cách viết Singleton đơn giản và an toàn nhất?</summary>

Constructor `private` và `private static final Settings INSTANCE = new Settings()`. JVM bảo đảm chỉ khởi tạo một lần.

</details>

---

| [« Bài 6: Truyền tham trị](./06-pass-by-value.md) | [Về đầu trang](#bài-7-static-final-và-thứ-tự-khởi-tạo-static--final) | [Bài 8: Package và Maven »](./08-packages-and-maven.md) |
| :--- | :---: | ---: |
