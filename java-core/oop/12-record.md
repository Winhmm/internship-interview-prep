# Bài 12: Record

> **Java Core · OOP · Bài 12/15**
>
> Một lớp chỉ để chứa tên và giá của món hàng, viết đủ constructor, getter, `equals`, `hashCode`, `toString` thì dài hơn bốn mươi dòng. Với `record`, nó là **một dòng**: `record Item(String name, int price) {}`. Nhưng record không phải là "class viết tắt". Nó là một **lời cam kết**: dữ liệu này không đổi, và hai cái có cùng nội dung là như nhau. Hiểu lời cam kết đó thì biết ngay lúc nào nên dùng, lúc nào không.

**Sau bài này bạn sẽ nắm được:**

- [x] Khai báo record và biết trình biên dịch tặng kèm những gì
- [x] Kiểm tra dữ liệu bằng compact constructor
- [x] Biết vì sao record có `List` vẫn có thể bị sửa, và cách chặn
- [x] Tách record bằng pattern matching
- [x] Chọn đúng giữa record, class thường và Lombok

**Bản đồ bài học:**

```mermaid
mindmap
  root((Record))
    Tặng kèm
      Constructor
      Hàm đọc
      equals và hashCode
      toString
    Tùy biến
      Compact constructor
      Phương thức thêm
      Phương thức static
    Bất biến
      Trường final
      Cẩn thận với List
      withX trả bản mới
    Giới hạn
      Không kế thừa lớp
      Không có setter
      Không làm entity JPA
    Dùng ở đâu
      DTO
      Trả nhiều giá trị
      Khóa của Map
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tờ hóa đơn đã in**: đọc được, photo được, so hai tờ được, nhưng không ai tẩy xóa. Sai thì in tờ mới.
> 2. Khi dạy, cho học sinh viết lớp `Item` đầy đủ bằng tay trước (đủ `equals`, `hashCode`), bấm giờ. Rồi mới cho xem một dòng record.
> 3. Tự hỏi trước khi chọn: *hai đối tượng có cùng nội dung thì có phải là **cùng một thứ** không?* Hai tọa độ (3, 5) thì phải. Hai khách hàng cùng tên An thì không.

> [!NOTE]
> **Kiến thức cần có trước:** [Đóng gói](./02-encapsulation.md), nhất là phần lớp bất biến, và [equals và hashCode](../collections/08-equals-and-hash-code.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Từ bốn mươi dòng còn một dòng](#1-từ-bốn-mươi-dòng-còn-một-dòng)
2. [Thêm phương thức](#2-thêm-phương-thức)
3. [Kiểm tra dữ liệu](#3-kiểm-tra-dữ-liệu)
4. [Bất biến thật sự](#4-bất-biến-thật-sự)
5. [Tách record](#5-tách-record)
6. [Dùng record ở đâu?](#6-dùng-record-ở-đâu)
7. [Record, class hay Lombok?](#7-record-class-hay-lombok)
8. [Những chi tiết hay bị hỏi](#8-những-chi-tiết-hay-bị-hỏi)
9. [Ví dụ tổng hợp: báo cáo bán hàng](#9-ví-dụ-tổng-hợp-báo-cáo-bán-hàng)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm bà Năm có hai loại giấy tờ.

Loại một là **cuốn sổ nợ**. Tên bác Tám ở trang 5, hôm nay nợ 50 nghìn, mai trả 20, mốt mượn thêm. Nội dung đổi liên tục, nhưng vẫn là **sổ của bác Tám**. Hai người cùng nợ 50 nghìn thì vẫn là hai trang khác nhau.

Loại hai là **tờ hóa đơn in từ máy**: "Trà sữa, 30.000". In ra rồi thì không sửa. In nhầm thì xé, in tờ khác. Và hai tờ hóa đơn cùng ghi "Trà sữa, 30.000" thì cầm tờ nào cũng như nhau.

Trước đây muốn có hóa đơn, bà phải tự kẻ khung, tự viết tiêu đề, tự ghi cách đọc, cách so hai tờ. Có máy in rồi thì bà chỉ cần nói: *"hóa đơn gồm **tên** và **giá**"*.

- Sổ nợ là **class** thường: có danh tính, thay đổi theo thời gian.
- Hóa đơn in là **record**: chỉ là dữ liệu, không đổi, so bằng nội dung.
- Câu "gồm tên và giá" là `record Item(String name, int price) {}`.

![Cuốn sổ nợ tẩy xóa được và tờ hóa đơn in sẵn không sửa được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/12-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Record** | Lớp bất biến chỉ để chứa dữ liệu | Tờ hóa đơn in sẵn |
| **Component** | Một thành phần trong ngoặc của record | Một dòng trên hóa đơn |
| **Accessor** | Hàm đọc, trùng tên component: `item.price()` | Nhìn vào dòng giá |
| **Compact constructor** | Constructor viết gọn, dùng để kiểm tra | Người soát lại trước khi bấm in |
| **Bất biến (immutable)** | Tạo xong không đổi được | Giấy đã in |
| **DTO** | Đối tượng chỉ để chở dữ liệu giữa các tầng | Tờ phiếu chuyển từ quầy vào bếp |
| **Boilerplate** | Code lặp đi lặp lại, không mang ý tưởng gì | Kẻ khung hóa đơn bằng tay |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 6 | Dùng record thay cho lớp dữ liệu |
| **Lần hai** | 3.2, 4, 5, 9 | Kiểm tra dữ liệu, làm bất biến thật sự, dùng làm DTO |
| **Khi ôn phỏng vấn** | 7, 8 | Trả lời câu so sánh với class, Lombok, entity |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Từ bốn mươi dòng còn một dòng

```java
record Item(String name, int price) {
}

public class Main {
    public static void main(String[] args) {
        Item a = new Item("tea", 30_000);
        Item b = new Item("tea", 30_000);
        System.out.println(a);                                 // toString có sẵn
        System.out.println(a.name() + " " + a.price());        // hàm đọc: name(), không phải getName()
        System.out.println(a.equals(b) + " " + (a == b));      // equals so nội dung
        System.out.println(a.hashCode() == b.hashCode());
    }
}
```

**Kết quả:**

```text
Item[name=tea, price=30000]
tea 30000
true false
true
```

![Một dòng record được trình biên dịch mở ra thành trường final, constructor, hàm đọc, equals, hashCode, toString](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/12-generated.png)

Dòng khai báo đó tương đương với một lớp `final` có:

| Tự có | Chi tiết |
| :--- | :--- |
| Trường | `private final String name; private final int price;` |
| Constructor | Nhận đủ các thành phần, theo đúng thứ tự |
| Hàm đọc | `name()`, `price()` |
| `equals`, `hashCode` | So **mọi** thành phần |
| `toString` | `Item[name=tea, price=30000]` |

Không có setter, vì trường là `final`.

---

## 2. Thêm phương thức

Record vẫn là lớp, nên thêm phương thức thoải mái:

```java
record Rectangle(int width, int height) {
    static final Rectangle UNIT = new Rectangle(1, 1);        // hằng số: được

    static Rectangle square(int side) {                       // phương thức tạo
        return new Rectangle(side, side);
    }

    int area() {
        return width * height;
    }

    boolean fitsIn(Rectangle other) {
        return width <= other.width && height <= other.height;
    }
}

public class Main {
    public static void main(String[] args) {
        Rectangle r = Rectangle.square(3);
        System.out.println(r + " " + r.area() + " " + Rectangle.UNIT.fitsIn(r));
    }
}
```

**Kết quả:**

```text
Rectangle[width=3, height=3] 9 true
```

Thứ duy nhất không thêm được là **trường thường** (không `static`): mọi dữ liệu của record phải nằm trong dấu ngoặc ở đầu. Nhờ vậy nhìn dòng đầu là biết đủ.

---

## 3. Kiểm tra dữ liệu

### 3.1. Compact constructor

```java
record Item(String name, int price) {
    Item {                                                    // không có dấu ngoặc tham số
        if (price < 0) {
            throw new IllegalArgumentException("Negative price: " + price);
        }
        name = name.strip();                                  // sửa THAM SỐ, trước khi gán
    }                                                         // máy tự gán this.name = name ở đây
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Item("  tea ", 30_000));
        try {
            new Item("cake", -5);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Item[name=tea, price=30000]
Negative price: -5
```

Không cần viết `this.name = name`, và viết cũng không được: máy tự gán ở cuối. Đây là chỗ để kiểm tra và chuẩn hóa. Vì record không sửa được, **đã tạo ra được là đúng mãi mãi**.

### 3.2. Constructor phụ

```java
import java.time.LocalDate;

record Event(String title, LocalDate date, int seats) {
    Event(String title, LocalDate date) {
        this(title, date, 100);                               // phải gọi constructor chính
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Event("Java night", LocalDate.of(2026, 5, 20)));
    }
}
```

**Kết quả:**

```text
Event[title=Java night, date=2026-05-20, seats=100]
```

---

## 4. Bất biến thật sự

### 4.1. Cái bẫy với List

```java
import java.util.ArrayList;
import java.util.List;

record LeakyOrder(String id, List<String> items) {
}

record SafeOrder(String id, List<String> items) {
    SafeOrder {
        items = List.copyOf(items);                           // bản sao không sửa được
    }
}

public class Main {
    public static void main(String[] args) {
        List<String> cart = new ArrayList<>(List.of("tea"));
        LeakyOrder leaky = new LeakyOrder("A1", cart);
        SafeOrder safe = new SafeOrder("A2", cart);
        cart.add("HACKED");
        leaky.items().add("ALSO HACKED");
        System.out.println(leaky);
        System.out.println(safe);
        try {
            safe.items().add("x");
        } catch (UnsupportedOperationException e) {
            System.out.println("cannot change");
        }
    }
}
```

**Kết quả:**

```text
LeakyOrder[id=A1, items=[tea, HACKED, ALSO HACKED]]
SafeOrder[id=A2, items=[tea]]
cannot change
```

Trường là `final`, nhưng [final chỉ khóa biến](../basics/07-static-and-final.md#32-final-khóa-biến-không-khóa-đối-tượng), không khóa nội dung danh sách. Record có `List`, `Map`, mảng thì **luôn sao chép trong compact constructor**.

### 4.2. Muốn "sửa" thì tạo bản mới

```java
record Item(String name, int price) {
    Item withPrice(int newPrice) {
        return new Item(name, newPrice);
    }
}

public class Main {
    public static void main(String[] args) {
        Item tea = new Item("tea", 30_000);
        Item sale = tea.withPrice(25_000);
        System.out.println(tea + " " + sale);
    }
}
```

**Kết quả:**

```text
Item[name=tea, price=30000] Item[name=tea, price=25000]
```

Quy ước đặt tên `withX`, giống `LocalDate.withYear(...)`.

---

## 5. Tách record

```java
import java.util.List;

public class Main {
    record Point(int x, int y) {
    }

    record Line(Point from, Point to) {
    }

    static String describe(Object o) {
        return switch (o) {
            case Line(Point(var x1, var y1), Point(var x2, var y2)) when x1 == x2 -> "vertical, length " + Math.abs(y2 - y1);
            case Line(Point from, Point to) -> "line from " + from + " to " + to;
            case Point(int x, int y) -> "point " + x + "," + y;
            default -> "unknown";
        };
    }

    public static void main(String[] args) {
        for (Object o : List.of(new Line(new Point(1, 2), new Point(1, 9)), new Point(3, 4),
                new Line(new Point(0, 0), new Point(5, 5)))) {
            System.out.println(describe(o));
        }
    }
}
```

**Kết quả:**

```text
vertical, length 7
point 3,4
line from Point[x=0, y=0] to Point[x=5, y=5]
```

Từ Java 21, `case Line(Point(var x1, var y1), ...)` mở hộp nhiều tầng trong một dòng. Học kỹ ở [bài 13](./13-sealed-and-pattern-matching.md).

---

## 6. Dùng record ở đâu?

| Tình huống | Ví dụ |
| :--- | :--- |
| **DTO** của REST API | `record CreateOrderRequest(@NotBlank String item, @Min(1) int quantity) {}` |
| Trả về nhiều giá trị | `record MinMax(int min, int max) {}` |
| **Khóa của Map** gồm nhiều phần | `Map<StudentSubject, Integer>`, xem dưới đây |
| Gói tạm trong stream | Local record ([bài 10](./10-nested-classes.md#41-local-class)) |
| Giá trị trong nghiệp vụ | `Money`, `Email`, `DateRange` |
| Cấu hình Spring Boot | `@ConfigurationProperties("app") record AppProperties(...) {}` |

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    record Key(String student, String subject) {
    }

    public static void main(String[] args) {
        Map<Key, Integer> scores = new HashMap<>();
        scores.put(new Key("An", "Math"), 9);
        scores.put(new Key("An", "English"), 7);
        System.out.println(scores.get(new Key("An", "Math")));       // tạo khóa mới vẫn tìm thấy
    }
}
```

**Kết quả:**

```text
9
```

Trước đây người ta hay ghép chuỗi `"An" + "_" + "Math"` làm khóa. Cách đó sai khi tên có dấu gạch dưới, và phải tách ra lại khi đọc.

---

## 7. Record, class hay Lombok?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

![Bảng chọn: dữ liệu không đổi thì record, có danh tính và thay đổi thì class](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/12-choose.png)

| | Record | Class thường | Lombok `@Data` |
| :--- | :---: | :---: | :---: |
| Số dòng | 1 | Nhiều | Ít |
| Bất biến | Có | Tự lo | Không |
| Kế thừa lớp khác | Không | Có | Có |
| Cần thêm thư viện | Không | Không | Có |
| Làm entity JPA | **Không** | Có | Cẩn thận |
| Hàm đọc | `name()` | `getName()` | `getName()` |

**Vì sao record không làm entity JPA được?** Hibernate cần constructor không tham số, cần gán từng trường sau khi tạo, và cần tạo lớp con để tải dữ liệu lười. Record cấm cả ba. Hơn nữa, entity có **danh tính** (khóa chính) và thay đổi theo thời gian: nó là cuốn sổ nợ, không phải tờ hóa đơn. Dùng record cho **DTO**, class cho **entity**.

---

## 8. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Record kế thừa được gì?

Record ngầm kế thừa `java.lang.Record` nên không kế thừa lớp khác được, và luôn `final` nên không ai kế thừa nó. **Cài đặt interface** thì được, kể cả `Comparable`.

### 8.2. equals so sánh thế nào?

Từng thành phần: đối tượng dùng `equals`, số nguyên thủy so giá trị (với `double` thì theo `Double.compare`). Với **mảng**, nó so **địa chỉ**: `record R(int[] a)` có hai mảng cùng nội dung vẫn khác nhau. Dùng `List<Integer>` thay cho mảng.

### 8.3. Ghi đè được không?

Được: `toString` (ví dụ để che mật khẩu), hàm đọc, `equals`. Ghi đè hàm đọc thì cẩn thận: `new Item(a.name(), a.price())` phải bằng `a`.

### 8.4. Jackson có đọc được record không?

Có, từ Jackson 2.12. JSON được đưa thẳng vào constructor, nên kiểm tra trong compact constructor chạy luôn. Validation như `@NotBlank` đặt trước từng thành phần, như trong [bài Validation](../../spring-boot/basics/07-validation-and-error-handling.md).

### 8.5. Record có nhanh hơn class không?

Gần như bằng nhau. Lợi ích nằm ở người đọc và ở việc ít chỗ để sai.

---

## 9. Ví dụ tổng hợp: báo cáo bán hàng

```java
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

record Money(long amount) implements Comparable<Money> {
    static final Money ZERO = new Money(0);

    Money {
        if (amount < 0) {
            throw new IllegalArgumentException("Negative money");
        }
    }

    Money plus(Money other) {
        return new Money(Math.addExact(amount, other.amount));
    }

    Money times(int n) {
        return new Money(Math.multiplyExact(amount, n));
    }

    @Override
    public int compareTo(Money other) {
        return Long.compare(amount, other.amount);
    }

    @Override
    public String toString() {
        return String.format("%,d", amount);
    }
}

record Sale(String shop, String item, int quantity, Money price) {
    Money total() {
        return price.times(quantity);
    }
}

record ShopReport(String shop, int orders, Money revenue) {
    static ShopReport of(String shop, List<Sale> sales) {
        Money sum = sales.stream().map(Sale::total).reduce(Money.ZERO, Money::plus);
        return new ShopReport(shop, sales.size(), sum);
    }
}

public class Main {
    public static void main(String[] args) {
        List<Sale> sales = List.of(
                new Sale("Q1", "tea", 3, new Money(30_000)),
                new Sale("Q5", "cake", 1, new Money(250_000)),
                new Sale("Q1", "milk", 2, new Money(20_000)));

        Map<String, List<Sale>> byShop = sales.stream()
                .collect(Collectors.groupingBy(Sale::shop, TreeMap::new, Collectors.toList()));

        byShop.entrySet().stream()
                .map(e -> ShopReport.of(e.getKey(), e.getValue()))
                .sorted(Comparator.comparing(ShopReport::revenue).reversed())
                .forEach(System.out::println);
    }
}
```

**Kết quả:**

```text
ShopReport[shop=Q5, orders=1, revenue=250,000]
ShopReport[shop=Q1, orders=2, revenue=130,000]
```

`Money` là ví dụ đẹp về *value object*: không ai lỡ tay cộng tiền với số lượng, vì đó là hai kiểu khác nhau, và không bao giờ có số tiền âm.

---

## 10. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 10.1. Bằng nhau hay không?

```java
import java.util.List;

public class Main {
    record A(int[] data) {
    }

    record B(List<Integer> data) {
    }

    public static void main(String[] args) {
        System.out.println(new A(new int[]{1}).equals(new A(new int[]{1})));
        System.out.println(new B(List.of(1)).equals(new B(List.of(1))));
    }
}
```

**Kết quả:**

```text
false
true
```

Mảng so theo địa chỉ, `List` so theo nội dung. Record chỉ chuyển câu hỏi `equals` xuống cho từng thành phần.

### 10.2. Trong tập hợp

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    record Point(int x, int y) {
    }

    public static void main(String[] args) {
        Set<Point> set = new HashSet<>();
        set.add(new Point(1, 2));
        set.add(new Point(1, 2));
        set.add(new Point(2, 1));
        System.out.println(set.size());
    }
}
```

**Kết quả:**

```text
2
```

Hai `(1, 2)` là một, vì cùng nội dung. `(2, 1)` thì khác, thứ tự thành phần có ý nghĩa.

### 10.3. Hàm đọc bị ghi đè

```java
public class Main {
    record User(String name, String password) {
        @Override
        public String password() {
            return "***";
        }
    }

    public static void main(String[] args) {
        User u = new User("An", "secret");
        System.out.println(u.password());
        System.out.println(u);
    }
}
```

**Kết quả:**

```text
***
User[name=An, password=secret]
```

Lộ mật khẩu! `toString` tự sinh đọc thẳng **trường**, không đi qua hàm đọc. Muốn che thì phải ghi đè cả `toString`.

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Gọi `item.getName()` | Không có. Viết `item.name()` |
| 2 | Record chứa `List` mà không `List.copyOf` | Bên ngoài sửa được nội dung |
| 3 | Dùng record làm entity JPA | Hibernate không làm việc được. Dùng class |
| 4 | Viết `this.name = name` trong compact constructor | Không biên dịch. Gán vào tham số `name` |
| 5 | Record chứa mảng rồi so `equals` | So địa chỉ. Đổi sang `List` |
| 6 | Record chứa mật khẩu rồi ghi log | `toString` in hết ra. Ghi đè `toString` |
| 7 | Record có 12 thành phần | Gọi constructor dễ nhầm thứ tự. Chia nhỏ thành nhiều record |
| 8 | Thêm trường thường vào thân record | Không được. Phải nằm trong dấu ngoặc |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - `record Item(String name, int price) {}` tự có constructor, hàm đọc, `equals`, `hashCode`, `toString`.
> - **Bất biến**, `final`, không setter. Hàm đọc là `name()`.
> - **Compact constructor** để kiểm tra và chuẩn hóa.
> - Có `List`, `Map` thì `copyOf`.
> - "Sửa" bằng cách tạo bản mới: `withPrice(...)`.
> - Hợp với DTO, khóa của `Map`, giá trị trả về. **Không** hợp với entity JPA.

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Khoảng ngày

Viết record `DateRange(LocalDate from, LocalDate to)`, không cho `to` đứng trước `from`, có phương thức `contains(LocalDate)`.

**Kết quả cần in ra:**

```text
true false
to is before from
```

<details>
<summary><b>Gợi ý</b></summary>

`to.isBefore(from)` thì ném `IllegalArgumentException`. "Nằm trong" nghĩa là không trước `from` và không sau `to`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.LocalDate;

public class Main {
    record DateRange(LocalDate from, LocalDate to) {
        DateRange {
            if (to.isBefore(from)) {
                throw new IllegalArgumentException("to is before from");
            }
        }

        boolean contains(LocalDate d) {
            return !d.isBefore(from) && !d.isAfter(to);
        }
    }

    public static void main(String[] args) {
        DateRange tet = new DateRange(LocalDate.of(2026, 2, 14), LocalDate.of(2026, 2, 22));
        System.out.println(tet.contains(LocalDate.of(2026, 2, 17)) + " " + tet.contains(LocalDate.of(2026, 3, 1)));
        try {
            new DateRange(LocalDate.of(2026, 5, 2), LocalDate.of(2026, 5, 1));
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

</details>

### 13.2. Vừa: Đếm cặp

Cho danh sách lượt mua `"An:tea"`, `"Binh:tea"`, `"An:tea"`, `"An:cake"`. Đếm mỗi người mua mỗi món mấy lần, khóa là một record.

**Kết quả cần in ra:**

```text
An bought tea x2
Binh bought tea x1
An bought cake x1
```

<details>
<summary><b>Gợi ý</b></summary>

`record Purchase(String who, String item)`, tách bằng `split(":")`, rồi `merge(key, 1, Integer::sum)`. Dùng `LinkedHashMap` để giữ thứ tự gặp.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public class Main {
    record Purchase(String who, String item) {
        static Purchase parse(String line) {
            String[] parts = line.split(":");
            return new Purchase(parts[0], parts[1]);
        }
    }

    public static void main(String[] args) {
        Map<Purchase, Integer> counts = new LinkedHashMap<>();
        for (String line : List.of("An:tea", "Binh:tea", "An:tea", "An:cake")) {
            counts.merge(Purchase.parse(line), 1, Integer::sum);
        }
        counts.forEach((p, n) -> System.out.println(p.who() + " bought " + p.item() + " x" + n));
    }
}
```

</details>

### 13.3. Khó: Giỏ hàng bất biến

Viết record `Cart(List<Item> items)` với `add(Item)` và `remove(String name)`, mỗi thao tác trả về giỏ **mới**, giỏ cũ không đổi.

**Kết quả cần in ra:**

```text
0 30000 80000 50000
```

<details>
<summary><b>Gợi ý</b></summary>

Compact constructor `items = List.copyOf(items)`. Trong `add`, tạo `ArrayList` từ `items`, thêm vào, rồi `new Cart(...)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    record Item(String name, int price) {
    }

    record Cart(List<Item> items) {
        static final Cart EMPTY = new Cart(List.of());

        Cart {
            items = List.copyOf(items);
        }

        Cart add(Item item) {
            List<Item> next = new ArrayList<>(items);
            next.add(item);
            return new Cart(next);
        }

        Cart remove(String name) {
            return new Cart(items.stream().filter(i -> !i.name().equals(name)).toList());
        }

        int total() {
            return items.stream().mapToInt(Item::price).sum();
        }
    }

    public static void main(String[] args) {
        Cart one = Cart.EMPTY.add(new Item("tea", 30_000));
        Cart two = one.add(new Item("cake", 50_000));
        Cart three = two.remove("tea");
        System.out.println(Cart.EMPTY.total() + " " + one.total() + " " + two.total() + " " + three.total());
    }
}
```

Mọi phiên bản cũ còn nguyên, nên làm nút "hoàn tác" chỉ là giữ lại giỏ trước đó. React và nhiều thư viện giao diện quản lý trạng thái đúng theo cách này.

</details>

---

## 14. Câu hỏi ôn tập

### Cơ bản

<details>
<summary><b>Câu 1:</b> Record là gì?</summary>

Một loại lớp đặc biệt, bất biến, chỉ để chứa dữ liệu. Chính thức từ Java 16.

</details>

<details>
<summary><b>Câu 2:</b> Trình biên dịch tự sinh ra những gì?</summary>

Trường `private final`, constructor đầy đủ, hàm đọc, `equals`, `hashCode`, `toString`.

</details>

<details>
<summary><b>Câu 3:</b> Đọc giá trị <code>price</code> của record thế nào?</summary>

`item.price()`. Không có tiền tố `get`.

</details>

<details>
<summary><b>Câu 4:</b> Record có setter không?</summary>

Không, vì các trường là `final`. Muốn đổi thì tạo đối tượng mới.

</details>

<details>
<summary><b>Câu 5:</b> Hai record cùng nội dung thì <code>equals</code> ra gì?</summary>

`true`, vì so từng thành phần. Còn `==` là `false` nếu là hai đối tượng khác nhau.

</details>

<details>
<summary><b>Câu 6:</b> Thêm phương thức vào record được không?</summary>

Được, cả phương thức thường và `static`. Chỉ không thêm được trường thường.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao không cho thêm trường thường?</summary>

Để mọi dữ liệu đều hiện ở dòng khai báo, và `equals`, `toString` luôn đầy đủ.

</details>

### Constructor

<details>
<summary><b>Câu 8:</b> Compact constructor là gì?</summary>

Constructor không ghi tham số, chạy trước khi gán trường. Dùng để kiểm tra và chuẩn hóa.

</details>

<details>
<summary><b>Câu 9:</b> Trong compact constructor viết <code>this.name = name</code> được không?</summary>

Không. Chỉ gán vào tham số `name`, máy tự gán vào trường ở cuối.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao kiểm tra ở constructor của record rất có giá trị?</summary>

Vì không sửa được sau khi tạo, nên đối tượng đã tồn tại thì chắc chắn hợp lệ.

</details>

<details>
<summary><b>Câu 11:</b> Thêm constructor phụ thì có luật gì?</summary>

Phải gọi constructor chính bằng `this(...)`, nên không né được phần kiểm tra.

</details>

### Bất biến

<details>
<summary><b>Câu 12:</b> Record chứa <code>List</code> có thật sự bất biến không?</summary>

Chưa chắc. Trường không gán lại được, nhưng nội dung danh sách vẫn sửa được từ bên ngoài.

</details>

<details>
<summary><b>Câu 13:</b> Làm sao để record chứa <code>List</code> bất biến thật?</summary>

Trong compact constructor viết `items = List.copyOf(items)`.

</details>

<details>
<summary><b>Câu 14:</b> Muốn đổi giá của một record thì viết gì?</summary>

Phương thức `withPrice(int p)` trả về `new Item(name, p)`.

</details>

<details>
<summary><b>Câu 15:</b> Lợi ích của đối tượng bất biến?</summary>

Không ai sửa lén, dùng chung giữa nhiều luồng an toàn, làm khóa của `Map` không sợ hỏng.

</details>

### Giới hạn

<details>
<summary><b>Câu 16:</b> Record kế thừa lớp khác được không?</summary>

Không, vì đã ngầm kế thừa `java.lang.Record`. Nhưng cài đặt interface được.

</details>

<details>
<summary><b>Câu 17:</b> Có ai kế thừa được record không?</summary>

Không, record luôn là `final`.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao record không dùng làm entity JPA?</summary>

Hibernate cần constructor rỗng, cần gán trường sau khi tạo và tạo lớp con. Record cấm cả ba.

</details>

<details>
<summary><b>Câu 19:</b> Vậy record dùng ở đâu trong Spring Boot?</summary>

DTO của request và response, `@ConfigurationProperties`, và kết quả chiếu của truy vấn.

</details>

<details>
<summary><b>Câu 20:</b> Record chứa mảng thì <code>equals</code> có đúng ý không?</summary>

Không, mảng được so theo địa chỉ. Dùng `List` thay cho mảng.

</details>

<details>
<summary><b>Câu 21:</b> <code>toString</code> của record có nguy hiểm gì?</summary>

In ra mọi thành phần, kể cả mật khẩu. Ghi log là lộ. Phải ghi đè để che.

</details>

<details>
<summary><b>Câu 22:</b> Ghi đè hàm đọc <code>password()</code> trả về <code>***</code> thì <code>toString</code> có che không?</summary>

Không. `toString` đọc thẳng trường, phải ghi đè riêng.

</details>

### Chọn

<details>
<summary><b>Câu 23:</b> Khi nào chọn record, khi nào chọn class?</summary>

Dữ liệu không đổi, so theo nội dung thì record. Có danh tính riêng và thay đổi theo thời gian thì class.

</details>

<details>
<summary><b>Câu 24:</b> Khách hàng nên là record hay class?</summary>

Class, vì hai khách cùng tên vẫn là hai người, và thông tin của họ thay đổi. Tọa độ, số tiền thì là record.

</details>

<details>
<summary><b>Câu 25:</b> Record hơn Lombok <code>@Data</code> ở điểm nào?</summary>

Không cần thư viện, bất biến, và là một phần của ngôn ngữ nên pattern matching hiểu được.

</details>

<details>
<summary><b>Câu 26:</b> Record có làm khóa của <code>HashMap</code> tốt không?</summary>

Rất tốt: có sẵn `equals`, `hashCode` và không đổi sau khi bỏ vào.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao dùng record làm khóa tốt hơn ghép chuỗi <code>a + "_" + b</code>?</summary>

Không nhầm khi dữ liệu có sẵn dấu gạch dưới, và đọc lại từng phần không cần tách chuỗi.

</details>

<details>
<summary><b>Câu 28:</b> Record có 12 thành phần thì nên làm gì?</summary>

Nhóm lại thành vài record nhỏ. Constructor quá dài dễ truyền nhầm thứ tự.

</details>

### Nâng cao

<details>
<summary><b>Câu 29:</b> Pattern <code>case Point(int x, int y)</code> làm gì?</summary>

Kiểm tra đúng kiểu `Point` rồi lấy luôn hai thành phần ra biến `x`, `y`. Có từ Java 21.

</details>

<details>
<summary><b>Câu 30:</b> Jackson đọc JSON vào record có cần cấu hình gì không?</summary>

Không, từ bản 2.12. Nó gọi constructor chính, nên phần kiểm tra trong compact constructor chạy luôn.

</details>

---

| [« Bài 11: Enum](./11-enum.md) | [Về đầu trang](#bài-12-record) | [Bài 13: Sealed và pattern matching »](./13-sealed-and-pattern-matching.md) |
| :--- | :---: | ---: |
