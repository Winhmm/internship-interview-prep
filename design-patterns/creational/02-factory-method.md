# Bài 2: Factory Method, ai quyết định tạo cái gì?

> **Design Patterns · Nhóm khởi tạo (Creational) · Bài 2/3**
>
> Chữ `new` trông vô hại, nhưng mỗi lần viết `new Truck()` là code của bạn **dính chặt** vào lớp `Truck`. Viết ở hai mươi chỗ thì dính ở hai mươi chỗ. Nhóm pattern "nhà máy" (factory) gom việc tạo đối tượng về **một nơi**, để phần còn lại chỉ cần nói "cho tôi một phương tiện", không cần biết đó là xe gì. Bài này đi từ mức đơn giản nhất tới bản Factory Method đầy đủ, và chỉ rõ mức nào thì đủ dùng.

**Sau bài này bạn sẽ nắm được:**

- [x] Chỉ ra vì sao `new` rải rác khắp nơi là vấn đề
- [x] Viết được Simple Factory, và bản dùng `Map` để thêm mới không phải sửa `if`
- [x] Viết được Factory Method đúng nghĩa, hiểu vì sao lại cần lớp con
- [x] Phân biệt bốn thứ hay bị gọi chung là "factory"
- [x] Kể được factory có sẵn trong Java và Spring

**Bản đồ bài học:**

```mermaid
mindmap
  root((Factory))
    Vấn đề
      new rải khắp nơi
      if else chọn lớp
    Simple Factory
      Một lớp chuyên tạo
      Bản dùng Map
    Factory Method
      Lớp cha có quy trình
      Lớp con chọn đối tượng
    Họ hàng
      Static factory method
      Abstract Factory
    Trong thực tế
      iterator
      Bean trong Spring
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đi đúng theo từng nấc: `new` khắp nơi → Simple Factory → `Map` → Factory Method. Ở mỗi nấc hãy dừng lại hỏi "tới đây đủ dùng chưa?". Phần lớn trường hợp là đủ ở nấc 2 hoặc 3.
> 2. Khi dạy, đừng mở đầu bằng sơ đồ bốn ô. Hãy bắt đầu bằng câu "quên một chỗ thì sao?".
> 3. Mẹo nhớ tên: **Simple Factory** là một **lớp** chuyên tạo. **Factory Method** là một **phương thức** để lớp con ghi đè.

> [!NOTE]
> **Kiến thức cần có trước:** [Interface](../../java-core/oop/08-interface.md), [Abstract class](../../java-core/oop/07-abstract-class.md), [Ghi đè](../../java-core/oop/04-method-overriding.md), biết sơ về [lambda](../../java-core/lambda-and-streams/01-lambda-expressions.md) cho mục 3.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ có phần kết quả đều đã được biên dịch và chạy thật bằng JDK 21, ví dụ có Spring thì chạy với Spring Framework 7 (muốn tự chạy thì dán vào một project Spring Boot).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bài toán: new rải khắp nơi](#1-bài-toán-new-rải-khắp-nơi)
2. [Nấc 1: Simple Factory](#2-nấc-1-simple-factory)
3. [Nấc 2: thay if bằng bảng đăng ký](#3-nấc-2-thay-if-bằng-bảng-đăng-ký)
4. [Nấc 3: Factory Method đúng nghĩa](#4-nấc-3-factory-method-đúng-nghĩa)
5. [Bốn thứ hay bị gọi chung là "factory"](#5-bốn-thứ-hay-bị-gọi-chung-là-factory)
6. [Khi nào dùng, khi nào không?](#6-khi-nào-dùng-khi-nào-không)
7. [Factory có sẵn trong Java và Spring](#7-factory-có-sẵn-trong-java-và-spring)
8. [Ví dụ tổng hợp: đọc file danh bạ](#8-ví-dụ-tổng-hợp-đọc-file-danh-bạ)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn gửi một gói hàng. Ở quầy, bạn chỉ nói: *"Gửi giúp em gói này ra Hà Nội."* Bạn không nói "lấy xe tải biển số này", "gọi anh tài xế kia".

Phía sau quầy, người **điều phối** nhìn gói hàng và quyết định:

- Trong thành phố, gói nhỏ: **xe máy**.
- Đi tỉnh: **xe tải**.
- Ra đảo: **tàu**.

Sang năm công ty mua thêm máy bay. Bạn vẫn tới quầy, vẫn nói đúng câu cũ. Chỉ **người điều phối** phải biết thêm một điều.

![Khách chỉ nói gửi gói hàng, người điều phối ở giữa chọn xe máy, xe tải hoặc tàu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/factory-story.png)

Giờ tưởng tượng công ty **không có** người điều phối. Hai mươi quầy, quầy nào cũng tự nhớ quy tắc chọn xe. Mua thêm máy bay thì phải đi dặn cả hai mươi quầy, và chắc chắn có quầy quên.

Factory chính là người điều phối đó.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Factory (nhà máy)** | Nơi chuyên lo việc tạo đối tượng | Người điều phối |
| **Product (sản phẩm)** | Đối tượng được tạo ra, nhìn qua một interface | Một phương tiện |
| **Creator** | Lớp có quy trình cần dùng sản phẩm, và có một phương thức để tạo nó | Công ty giao hàng |
| **Simple Factory** | Một lớp, một phương thức, nhận loại, trả về đối tượng | Bảng tra ở quầy điều phối |
| **Factory Method** | Phương thức tạo đối tượng mà lớp con ghi đè | Mỗi chi nhánh tự chọn xe của mình |
| **Static factory method** | Phương thức `static` trả về đối tượng, thay cho constructor | `List.of(...)` |
| **Registry (bảng đăng ký)** | Một `Map` từ tên tới cách tạo | Danh bạ các loại xe |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 6 | Viết được Simple Factory và biết khi nào nó đủ dùng |
| **Lần hai** | 4, 7, 8 | Viết đúng Factory Method, biết khi nào cần |
| **Khi ôn phỏng vấn** | 5, 9 | Phân biệt được cả họ factory, đọc được code Spring |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bài toán: `new` rải khắp nơi

### 1.1. Code ban đầu

```java
interface Transport {
    String deliver(String item);
}

class Motorbike implements Transport {
    public String deliver(String item) {
        return "Motorbike carries " + item;
    }
}

class Truck implements Transport {
    public String deliver(String item) {
        return "Truck carries " + item;
    }
}

class OrderScreen {
    void order(String item, int km) {
        Transport transport;
        if (km < 30) {
            transport = new Motorbike();
        } else {
            transport = new Truck();
        }
        System.out.println("order:  " + transport.deliver(item));
    }
}

class RefundScreen {
    void refund(String item, int km) {
        Transport transport;
        if (km < 30) {                                   // chép lại y nguyên
            transport = new Motorbike();
        } else {
            transport = new Truck();
        }
        System.out.println("refund: " + transport.deliver(item));
    }
}

public class Main {
    public static void main(String[] args) {
        new OrderScreen().order("a book", 5);
        new RefundScreen().refund("a table", 200);
    }
}
```

**Kết quả:**

```text
order:  Motorbike carries a book
refund: Truck carries a table
```

Đã viết theo interface `Transport` rồi, vậy mà vẫn chưa ổn. Đoạn `if` chọn xe nằm ở hai nơi.

### 1.2. Yêu cầu mới

"Trên 1.000 km thì đi máy bay." Bạn sửa `OrderScreen`, chạy thử, đúng, đưa lên. Hai tuần sau có khách khiếu nại: hàng **trả lại** từ xa mất cả tuần mới tới. Bạn quên `RefundScreen`.

Vấn đề không phải là `new`. Vấn đề là **quyết định "tạo lớp nào" bị chép ra nhiều nơi**.

| Triệu chứng | Nguyên nhân |
| :--- | :--- |
| Thêm một loại xe phải sửa nhiều file | Quyết định nằm rải rác |
| Quên một chỗ thì không ai báo | Trình biên dịch không biết hai đoạn `if` là "một" |
| `OrderScreen` phải `import` mọi loại xe | Nó dính vào lớp cụ thể, dù chỉ cần `deliver` |

---

## 2. Nấc 1: Simple Factory

### 2.1. Gom quyết định về một chỗ

Lấy nguyên đoạn `if` đó, cho vào một lớp riêng:

```java
interface Transport {
    String deliver(String item);
}

class Motorbike implements Transport {
    public String deliver(String item) {
        return "Motorbike carries " + item;
    }
}

class Truck implements Transport {
    public String deliver(String item) {
        return "Truck carries " + item;
    }
}

class Plane implements Transport {                            // xe mới
    public String deliver(String item) {
        return "Plane carries " + item;
    }
}

class TransportFactory {                                      // nơi DUY NHẤT biết quy tắc chọn
    Transport forDistance(int km) {
        if (km < 30) {
            return new Motorbike();
        }
        if (km <= 1_000) {
            return new Truck();
        }
        return new Plane();                                   // chỉ sửa ở đây
    }
}

class OrderScreen {
    private final TransportFactory factory;

    OrderScreen(TransportFactory factory) {
        this.factory = factory;
    }

    void order(String item, int km) {
        System.out.println("order:  " + factory.forDistance(km).deliver(item));
    }
}

class RefundScreen {
    private final TransportFactory factory;

    RefundScreen(TransportFactory factory) {
        this.factory = factory;
    }

    void refund(String item, int km) {
        System.out.println("refund: " + factory.forDistance(km).deliver(item));
    }
}

public class Main {
    public static void main(String[] args) {
        TransportFactory factory = new TransportFactory();
        new OrderScreen(factory).order("a book", 5);
        new RefundScreen(factory).refund("a table", 200);
        new RefundScreen(factory).refund("a phone", 1_700);
    }
}
```

**Kết quả:**

```text
order:  Motorbike carries a book
refund: Truck carries a table
refund: Plane carries a phone
```

Thêm máy bay chỉ sửa **một** nơi, và cả hai màn hình cùng đúng. Hơn nữa, trong `OrderScreen` không còn chữ `Motorbike` hay `Truck` nào.

### 2.2. Sơ đồ

```mermaid
classDiagram
    direction LR
    class Transport {
        <<interface>>
        +deliver(String item) String
    }
    class TransportFactory {
        +forDistance(int km) Transport
    }
    OrderScreen o--> TransportFactory
    RefundScreen o--> TransportFactory
    TransportFactory ..> Transport : tạo
    Transport <|.. Motorbike
    Transport <|.. Truck
    Transport <|.. Plane
```

Tìm mũi tên bị thiếu: `OrderScreen` **không** có mũi tên tới `Truck`. Factory đã đứng chắn ở giữa.

### 2.3. Đừng coi thường Simple Factory

Simple Factory **không** nằm trong 23 pattern của GoF, vì nó quá đơn giản. Nhưng ở công ty, khi ai đó nói "viết cái factory đi" thì chín phần mười là nói tới cái này. Nó giải quyết được phần lớn nỗi đau với chi phí rất nhỏ.

---

## 3. Nấc 2: thay `if` bằng bảng đăng ký

Khi loại được chọn bằng **tên** (`"TRUCK"`, `"PLANE"`), chuỗi `if` có thể thay bằng một `Map`: bên trái là tên, bên phải là **cách tạo**.

```java
import java.util.Map;
import java.util.TreeMap;
import java.util.function.Supplier;

interface Transport {
    String deliver(String item);
}

class Motorbike implements Transport {
    public String deliver(String item) {
        return "Motorbike carries " + item;
    }
}

class Truck implements Transport {
    public String deliver(String item) {
        return "Truck carries " + item;
    }
}

class TransportFactory {
    private final Map<String, Supplier<Transport>> makers = new TreeMap<>();

    TransportFactory register(String type, Supplier<Transport> maker) {
        makers.put(type, maker);
        return this;
    }

    Transport create(String type) {
        Supplier<Transport> maker = makers.get(type);
        if (maker == null) {
            throw new IllegalArgumentException("Unknown type '" + type + "', known: " + makers.keySet());
        }
        return maker.get();                                      // tới lúc này mới thật sự new
    }
}

public class Main {
    public static void main(String[] args) {
        TransportFactory factory = new TransportFactory()
                .register("MOTORBIKE", Motorbike::new)           // "cách tạo", chưa tạo
                .register("TRUCK", Truck::new)
                .register("BOAT", () -> item -> "Boat carries " + item);

        System.out.println(factory.create("TRUCK").deliver("a table"));
        System.out.println(factory.create("BOAT").deliver("fish"));
        System.out.println("New object each time? " + (factory.create("TRUCK") != factory.create("TRUCK")));
        try {
            factory.create("ROCKET");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Truck carries a table
Boat carries fish
New object each time? true
Unknown type 'ROCKET', known: [BOAT, MOTORBIKE, TRUCK]
```

- `Supplier<Transport>` là "một việc, khi gọi `get()` thì cho ra một `Transport`". `Truck::new` chính là "gọi constructor của `Truck`".
- **Vì sao không để thẳng `new Truck()` vào `Map`?** Vì khi đó mọi nơi dùng **chung một** chiếc xe tải. Có khi đó là điều bạn muốn (đối tượng không có trạng thái), nhưng phải là lựa chọn có chủ ý.
- Thêm loại mới chỉ là thêm một dòng `register`. Lớp `TransportFactory` **không phải sửa** nữa.
- Báo lỗi có kèm danh sách tên hợp lệ. Người gõ sai sẽ cảm ơn bạn.

> **Dừng ở đây được chưa?** Nếu bạn chỉ cần "đưa tên, nhận đối tượng" thì **được rồi**. Nấc tiếp theo dành cho bài toán khác: có một **quy trình** dùng chung, trong đó có một bước là tạo đối tượng.

---

## 4. Nấc 3: Factory Method đúng nghĩa

### 4.1. Bài toán khác một chút

Công ty có hai chi nhánh. Quy trình giao hàng **giống hệt nhau**: đóng gói, lấy phương tiện, giao, ghi sổ. Chỉ có **phương tiện** là khác: chi nhánh thành phố dùng xe máy, chi nhánh miền biển dùng tàu.

Nếu mỗi chi nhánh viết lại cả quy trình thì bị lặp. Vậy: quy trình viết **một lần** ở lớp cha, còn bước "lấy phương tiện" để trống cho lớp con điền.

```java
interface Transport {
    String deliver(String item);
}

class Motorbike implements Transport {
    public String deliver(String item) {
        return "Motorbike carries " + item;
    }
}

class Boat implements Transport {
    public String deliver(String item) {
        return "Boat carries " + item;
    }
}

abstract class DeliveryBranch {                              // Creator
    protected abstract Transport createTransport();          // FACTORY METHOD: con quyết định tạo gì

    void send(String item) {                                 // quy trình chung, viết một lần
        System.out.println("  pack " + item);
        Transport transport = createTransport();             // không biết sẽ nhận được gì
        System.out.println("  " + transport.deliver(item));
        System.out.println("  write to the log book");
    }
}

class CityBranch extends DeliveryBranch {
    @Override
    protected Transport createTransport() {
        return new Motorbike();
    }
}

class IslandBranch extends DeliveryBranch {
    @Override
    protected Transport createTransport() {
        return new Boat();
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("City branch:");
        new CityBranch().send("a book");
        System.out.println("Island branch:");
        new IslandBranch().send("rice");
    }
}
```

**Kết quả:**

```text
City branch:
  pack a book
  Motorbike carries a book
  write to the log book
Island branch:
  pack rice
  Boat carries rice
  write to the log book
```

Phương thức `createTransport()` được gọi là **factory method**: nó tạo đối tượng, và lớp con quyết định tạo cái gì.

### 4.2. Đi theo từng dòng

Gọi `new IslandBranch().send("rice")`:

```mermaid
sequenceDiagram
    participant M as main
    participant D as DeliveryBranch.send
    participant I as IslandBranch.createTransport
    participant B as Boat
    M->>D: send("rice")
    Note over D: in "pack rice"
    D->>I: createTransport()
    Note over D,I: đa hình: đối tượng thật là IslandBranch
    I-->>D: một Boat, nhìn qua kiểu Transport
    D->>B: deliver("rice")
    B-->>D: "Boat carries rice"
    Note over D: in "write to the log book"
```

Điểm mấu chốt: trong `send`, dòng `createTransport()` được viết ở lớp **cha**, nhưng khi chạy thì nhảy vào lớp **con**. Đó là đa hình, không có gì mới. Factory Method chỉ là đa hình **dùng cho việc tạo đối tượng**.

### 4.3. Bốn vai

```mermaid
classDiagram
    class DeliveryBranch {
        <<abstract>>
        +send(String item)
        #createTransport()* Transport
    }
    class Transport {
        <<interface>>
        +deliver(String item) String
    }
    DeliveryBranch <|-- CityBranch
    DeliveryBranch <|-- IslandBranch
    Transport <|.. Motorbike
    Transport <|.. Boat
    DeliveryBranch ..> Transport : dùng
    CityBranch ..> Motorbike : tạo
    IslandBranch ..> Boat : tạo
```

| Vai | Trong ví dụ | Việc |
| :--- | :--- | :--- |
| **Product** | `Transport` | Mô tả sản phẩm làm được gì |
| **Concrete Product** | `Motorbike`, `Boat` | Sản phẩm thật |
| **Creator** | `DeliveryBranch` | Có quy trình chung, khai báo factory method |
| **Concrete Creator** | `CityBranch`, `IslandBranch` | Quyết định tạo sản phẩm nào |

Hai cây lớp đi song song: một cây chi nhánh, một cây phương tiện. `DeliveryBranch` chỉ biết `Transport`, không biết xe nào cả.

### 4.4. Hiểu lầm hay gặp nhất

> **Creator không phải là "lớp chỉ để tạo đối tượng".** `DeliveryBranch` có việc chính là **giao hàng**. Tạo phương tiện chỉ là một bước nhỏ trong đó. Nếu lớp của bạn chỉ có mỗi phương thức tạo, không có quy trình gì, thì thứ bạn cần là Simple Factory.

Factory method cũng có thể có **bản mặc định**, thay vì `abstract`. Lớp con nào thấy hợp thì khỏi ghi đè:

```java
protected Transport createTransport() {
    return new Truck();                       // mặc định, con muốn khác thì ghi đè
}
```

---

## 5. Bốn thứ hay bị gọi chung là "factory"

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Static factory method

Đây là phương thức `static` trả về đối tượng, dùng **thay cho constructor**. Tên giống Factory Method nhưng **không phải** cùng một thứ: không có lớp con, không có ghi đè.

```java
import java.util.List;

final class Temperature {
    private final double celsius;

    private Temperature(double celsius) {
        this.celsius = celsius;
    }

    static Temperature ofCelsius(double value) {              // tên nói rõ đơn vị
        return new Temperature(value);
    }

    static Temperature ofFahrenheit(double value) {           // cùng kiểu tham số, constructor không làm được
        return new Temperature((value - 32) * 5 / 9);
    }

    @Override
    public String toString() {
        return celsius + " C";
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Temperature.ofCelsius(37));
        System.out.println(Temperature.ofFahrenheit(212));
        System.out.println(List.of(1, 2).getClass() == List.of(1, 2, 3).getClass());
    }
}
```

**Kết quả:**

```text
37.0 C
100.0 C
false
```

Ba điều constructor không làm được:

1. **Có tên.** `ofFahrenheit(212)` rõ hơn `new Temperature(212)`.
2. **Hai cách tạo cùng kiểu tham số.** Constructor chỉ có một `Temperature(double)`.
3. **Không bắt buộc trả về đúng một lớp.** `List.of` trả về hai lớp khác nhau tùy số phần tử (dòng `false` ở trên), và bạn không cần biết.

### 5.2. Abstract Factory

Factory Method tạo **một** sản phẩm. Abstract Factory tạo **cả bộ** sản phẩm phải đi cùng nhau.

Ví dụ quán ăn bán theo bộ: bộ miền Bắc gồm phở và trà nóng, bộ miền Nam gồm hủ tiếu và trà đá. Không được trộn:

```java
interface Food {
    String name();
}

interface Drink {
    String name();
}

interface MealFactory {                       // một factory tạo CẢ BỘ
    Food food();

    Drink drink();
}

class NorthernMeal implements MealFactory {
    public Food food() {
        return () -> "pho";
    }

    public Drink drink() {
        return () -> "hot tea";
    }
}

class SouthernMeal implements MealFactory {
    public Food food() {
        return () -> "hu tieu";
    }

    public Drink drink() {
        return () -> "iced tea";
    }
}

public class Main {
    static void serve(MealFactory factory) {                    // không thể lỡ tay trộn hai miền
        System.out.println(factory.food().name() + " + " + factory.drink().name());
    }

    public static void main(String[] args) {
        serve(new NorthernMeal());
        serve(new SouthernMeal());
    }
}
```

**Kết quả:**

```text
pho + hot tea
hu tieu + iced tea
```

### 5.3. Bảng phân biệt

| | Simple Factory | Static factory method | **Factory Method** | Abstract Factory |
| :--- | :--- | :--- | :--- | :--- |
| Là gì? | Một **lớp** chuyên tạo | Một phương thức `static` | Một **phương thức** để con ghi đè | Một **interface** gồm nhiều phương thức tạo |
| Ai quyết định? | `if` hoặc `Map` trong lớp đó | Thân phương thức | **Lớp con** | Lớp cài đặt interface |
| Cần kế thừa không? | Không | Không | **Có** | Có (cài đặt interface) |
| Tạo mấy thứ? | Một | Một | Một | **Cả bộ** |
| Có trong GoF? | Không | Không | Có | Có |
| Ví dụ | `TransportFactory` | `List.of`, `LocalDate.of` | `collection.iterator()` | Bộ giao diện sáng, bộ giao diện tối |

![Bốn loại factory xếp theo độ phức tạp: static factory method, simple factory, factory method, abstract factory](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/factory-family.png)

---

## 6. Khi nào dùng, khi nào không?

| Tình huống | Chọn |
| :--- | :--- |
| Chỉ một lớp, tạo ở một nơi | Cứ `new` |
| Constructor khó hiểu, cần cái tên | Static factory method |
| Nhiều lớp, chọn theo loại hoặc điều kiện, dùng ở nhiều nơi | **Simple Factory** |
| Hay thêm loại mới | Simple Factory kiểu `Map` |
| Có quy trình chung, một bước là tạo thứ khác nhau tùy lớp con | **Factory Method** |
| Các sản phẩm phải đi theo bộ | Abstract Factory |
| Dự án Spring | Thường không phải viết, Spring làm rồi (mục 7) |

**Được gì:**

- Quy tắc chọn lớp nằm ở **một** nơi.
- Nơi dùng chỉ biết interface, thêm loại mới không ảnh hưởng.
- Test dễ: đưa vào một factory trả về đồ giả.

**Mất gì:**

- Thêm lớp. Với Factory Method, thêm một sản phẩm thường kéo theo thêm một lớp con.
- Đọc `factory.create(type)` không biết ngay sẽ ra lớp nào, phải mở factory ra xem.

> `new` không xấu. `new ArrayList<>()`, `new StringBuilder()` cứ viết thẳng. Chỉ nên nghĩ tới factory khi **việc chọn lớp nào** là một quyết định, và quyết định đó có thể đổi.

---

## 7. Factory có sẵn trong Java và Spring

### 7.1. `iterator()` là Factory Method

`Collection` khai báo `iterator()`. Mỗi loại danh sách tự tạo ra người đi duyệt của riêng mình. Vòng `for` là quy trình chung, chỉ biết `Iterator`:

```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.LinkedList;
import java.util.List;
import java.util.TreeSet;

public class Main {
    static void walk(Collection<String> items) {
        for (String item : items) {                              // for gọi items.iterator()
            System.out.print(item + " ");
        }
        System.out.println(" <- " + items.iterator().getClass().getName());
    }

    public static void main(String[] args) {
        List<String> source = List.of("b", "a", "c");
        walk(new ArrayList<>(source));
        walk(new LinkedList<>(source));
        walk(new TreeSet<>(source));
    }
}
```

**Kết quả:**

```text
b a c  <- java.util.ArrayList$Itr
b a c  <- java.util.LinkedList$ListItr
a b c  <- java.util.TreeMap$KeyIterator
```

Ba lớp `Iterator` khác nhau, mà bạn chưa bao giờ phải biết tên chúng. Đó là factory method làm đúng việc.

### 7.2. Static factory method: gặp mỗi ngày

`List.of`, `Map.of`, `LocalDate.of`, `Optional.of`, `Integer.valueOf`, `Path.of`, `Executors.newFixedThreadPool`. Quy ước tên hay gặp: `of`, `from`, `valueOf` để tạo, `getInstance` để lấy cái có thể dùng chung, `newXxx` cam kết luôn là cái mới.

### 7.3. Spring là một nhà máy khổng lồ

Thứ bên trong Spring giữ mọi bean có tên là **`BeanFactory`**. Phương thức có `@Bean` chính là chỗ bạn dặn nó cách tạo:

```java
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

interface Transport {
    String deliver(String item);
}

@Configuration
class DeliveryConfig {
    @Bean
    Transport transport() {                                      // Spring gọi phương thức này để tạo bean
        String branch = "ISLAND";                                // dự án thật: đọc từ file cấu hình
        if (branch.equals("ISLAND")) {
            return item -> "Boat carries " + item;
        }
        return item -> "Motorbike carries " + item;
    }
}

public class Main {
    public static void main(String[] args) {
        try (var spring = new AnnotationConfigApplicationContext(DeliveryConfig.class)) {
            Transport transport = spring.getBean(Transport.class);
            System.out.println(transport.deliver("rice"));
        }
    }
}
```

**Kết quả:**

```text
Boat carries rice
```

Mọi `@Service` cần `Transport` chỉ khai báo ở constructor, không ai `new`. Vì vậy trong dự án Spring, bạn ít khi viết factory để tạo service. Bạn vẫn cần nó khi loại chỉ biết **lúc đang chạy**, ví dụ theo lựa chọn của khách. Cách làm gọn trong Spring là nhận vào một `Map<String, Transport>`, xem ở bài [Strategy](../behavioral/01-strategy.md).

---

## 8. Ví dụ tổng hợp: đọc file danh bạ

Ứng dụng nhận file danh bạ. File `.csv` thì cách nhau dấu phẩy, `.txt` thì mỗi dòng `tên=số`, sắp tới có thêm loại khác. Factory nhìn **đuôi file** để chọn người đọc:

```java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.function.Supplier;

record Contact(String name, String phone) {
}

interface ContactReader {
    List<Contact> read(String content);
}

class SeparatorReader implements ContactReader {                  // một lớp dùng cho nhiều kiểu
    private final String separator;

    SeparatorReader(String separator) {
        this.separator = separator;
    }

    public List<Contact> read(String content) {
        List<Contact> result = new ArrayList<>();
        for (String line : content.lines().toList()) {
            if (line.isBlank()) {
                continue;
            }
            String[] parts = line.split(separator, 2);
            result.add(new Contact(parts[0].strip(), parts[1].strip()));
        }
        return result;
    }
}

class ContactReaderFactory {
    private final Map<String, Supplier<ContactReader>> byExtension = new LinkedHashMap<>();

    ContactReaderFactory() {
        byExtension.put("csv", () -> new SeparatorReader(","));
        byExtension.put("txt", () -> new SeparatorReader("="));
    }

    void register(String extension, Supplier<ContactReader> maker) {
        byExtension.put(extension, maker);
    }

    ContactReader forFile(String fileName) {
        int dot = fileName.lastIndexOf('.');
        String extension = dot < 0 ? "" : fileName.substring(dot + 1).toLowerCase(Locale.ROOT);
        Supplier<ContactReader> maker = byExtension.get(extension);
        if (maker == null) {
            throw new IllegalArgumentException("Cannot read '" + fileName + "', supported: " + byExtension.keySet());
        }
        return maker.get();
    }
}

class ImportService {                                             // không biết có những loại file nào
    private final ContactReaderFactory factory;

    ImportService(ContactReaderFactory factory) {
        this.factory = factory;
    }

    void importFile(String fileName, String content) {
        try {
            List<Contact> contacts = factory.forFile(fileName).read(content);
            System.out.println(fileName + ": " + contacts);
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}

public class Main {
    public static void main(String[] args) {
        ContactReaderFactory factory = new ContactReaderFactory();
        ImportService service = new ImportService(factory);
        service.importFile("friends.csv", "An, 0901\nBinh, 0902\n");
        service.importFile("OLD.TXT", "Chi = 0903");
        service.importFile("family.vcf", "...");

        factory.register("vcf", () -> content -> List.of(new Contact("from vcf", "0904")));
        service.importFile("family.vcf", "...");
    }
}
```

**Kết quả:**

```text
friends.csv: [Contact[name=An, phone=0901], Contact[name=Binh, phone=0902]]
OLD.TXT: [Contact[name=Chi, phone=0903]]
Error: Cannot read 'family.vcf', supported: [csv, txt]
family.vcf: [Contact[name=from vcf, phone=0904]]
```

Ba điểm đáng học:

- `ImportService` không đổi một chữ khi thêm `.vcf`.
- Factory lo luôn chuyện lặt vặt: chữ hoa chữ thường, file không có đuôi.
- Loại lạ thì báo lỗi **ngay tại factory**, có gợi ý, thay vì trả về `null` để nổ `NullPointerException` ở đâu đó phía sau.

---

## 9. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. Con quyết định

```java
abstract class Shop {
    String open() {
        return "Welcome to " + createSign();
    }

    protected String createSign() {
        return "a shop";
    }
}

class TeaShop extends Shop {
    @Override
    protected String createSign() {
        return "a tea shop";
    }
}

public class Main {
    public static void main(String[] args) {
        Shop shop = new TeaShop();
        System.out.println(shop.open());
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

In ra `Welcome to a tea shop`. `open()` viết ở lớp cha, nhưng đối tượng thật là `TeaShop`, nên `createSign()` chạy bản của `TeaShop`. Kiểu khai báo `Shop` không ảnh hưởng gì.

</details>

### 9.2. Một hay hai xe?

```java
Truck truck = new Truck();
factory.register("TRUCK", () -> truck);
```

Gọi `factory.create("TRUCK")` hai lần thì được mấy chiếc xe?

<details>
<summary><b>Xem đáp án</b></summary>

**Một.** Lambda trả về cùng một biến `truck` đã tạo sẵn. Muốn mỗi lần một chiếc mới thì viết `() -> new Truck()` hoặc `Truck::new`. Nếu `Truck` có dữ liệu thay đổi (như hàng đang chở), hai nơi dùng chung một xe sẽ giẫm lên nhau.

</details>

### 9.3. Có phải Factory Method không?

`LocalDate.of(2026, 12, 27)` có phải pattern Factory Method của GoF không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** Đó là *static factory method*, một phương thức `static` thay cho constructor. Factory Method của GoF cần lớp con ghi đè để quyết định tạo gì, mà phương thức `static` thì không ghi đè được. Đây là câu bẫy hay gặp khi phỏng vấn.

</details>

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Factory trả về kiểu cụ thể: `Truck create()` | Nơi dùng lại dính vào `Truck`. Trả về interface |
| 2 | Loại lạ thì trả về `null` | Nổ `NullPointerException` ở nơi khác. Ném lỗi ngay, kèm tên các loại hợp lệ |
| 3 | Đã có factory mà vài nơi vẫn tự `new` | Quy tắc lại bị rải ra. Để constructor chỉ dùng được trong package |
| 4 | Viết factory cho lớp chỉ có một loại | Thêm file mà không được gì |
| 5 | Factory vừa tạo vừa làm việc khác (lưu, gửi mail) | Factory chỉ nên tạo |
| 6 | Gọi factory method trong **constructor** của lớp cha | Bản của lớp con chạy khi lớp con chưa khởi tạo xong ([Ghi đè](../../java-core/oop/04-method-overriding.md)) |
| 7 | Gọi `List.of` là Factory Method | Đó là static factory method |
| 8 | Dùng Factory Method khi không có quy trình chung | Simple Factory là đủ, khỏi cần cây kế thừa |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Vấn đề:** quyết định "tạo lớp nào" bị chép ra nhiều nơi.
> - **Simple Factory:** một lớp giữ quy tắc chọn. Đủ dùng cho phần lớn trường hợp.
> - **Bản dùng `Map<String, Supplier<...>>`:** thêm loại mới chỉ thêm một dòng đăng ký.
> - **Factory Method:** lớp cha có quy trình chung, chừa một phương thức tạo cho lớp con ghi đè.
> - **Abstract Factory:** tạo cả bộ sản phẩm đi cùng nhau.
> - **Static factory method:** phương thức `static` có tên, thay cho constructor. Không phải pattern GoF.
> - **Luôn trả về interface**, và loại lạ thì **ném lỗi** chứ đừng trả `null`.

**Trả lời phỏng vấn trong 30 giây:** *"Factory Method khai báo một phương thức tạo đối tượng ở lớp cha và để lớp con quyết định tạo lớp cụ thể nào, nhờ vậy quy trình ở lớp cha chỉ phụ thuộc vào interface. Ví dụ có sẵn là phương thức iterator của Collection. Trong thực tế em hay dùng bản đơn giản hơn là Simple Factory: một lớp nhận vào loại rồi trả về đối tượng, thường làm bằng Map từ tên sang Supplier để thêm loại mới không phải sửa code cũ."*

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Nhà máy hình vẽ

Viết `Shape` có `double area()`, hai lớp `Circle` và `Square`, và `ShapeFactory.create(String type, double size)`. Loại lạ thì ném `IllegalArgumentException`.

<details>
<summary><b>Gợi ý</b></summary>

Dùng `switch` kiểu mới, nhánh `default` ném lỗi.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
interface Shape {
    double area();
}

record Circle(double radius) implements Shape {
    public double area() {
        return Math.PI * radius * radius;
    }
}

record Square(double side) implements Shape {
    public double area() {
        return side * side;
    }
}

class ShapeFactory {
    static Shape create(String type, double size) {
        return switch (type) {
            case "circle" -> new Circle(size);
            case "square" -> new Square(size);
            default -> throw new IllegalArgumentException("Unknown shape: " + type);
        };
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.printf("%.2f%n", ShapeFactory.create("circle", 1).area());
        System.out.printf("%.2f%n", ShapeFactory.create("square", 3).area());
        try {
            ShapeFactory.create("star", 1);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
3.14
9.00
Unknown shape: star
```

</details>

### 12.2. Vừa: Factory Method cho báo cáo

Quy trình xuất báo cáo luôn là: lấy dữ liệu, định dạng, in ra `--- end ---`. Có báo cáo chữ thường và báo cáo dạng Markdown (mỗi dòng thêm `- ` ở đầu). Viết lớp cha `Report` có `export(List<String>)` và factory method `createFormatter()`.

<details>
<summary><b>Gợi ý</b></summary>

`Formatter` là interface một phương thức `String line(String text)`. Lớp con trả về một lambda là đủ.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;

interface Formatter {
    String line(String text);
}

abstract class Report {
    protected abstract Formatter createFormatter();              // factory method

    void export(List<String> rows) {
        Formatter formatter = createFormatter();
        for (String row : rows) {
            System.out.println(formatter.line(row));
        }
        System.out.println("--- end ---");
    }
}

class PlainReport extends Report {
    protected Formatter createFormatter() {
        return text -> text;
    }
}

class MarkdownReport extends Report {
    protected Formatter createFormatter() {
        return text -> "- " + text;
    }
}

public class Main {
    public static void main(String[] args) {
        List<String> rows = List.of("tea: 12", "cake: 7");
        new PlainReport().export(rows);
        new MarkdownReport().export(rows);
    }
}
```

**Kết quả:**

```text
tea: 12
cake: 7
--- end ---
- tea: 12
- cake: 7
--- end ---
```

</details>

### 12.3. Khó: Factory tự báo trùng, và dùng chung khi được phép

Viết `Registry<T>`:

- `register(name, supplier)`: mỗi lần `create` ra một đối tượng mới. Đăng ký trùng tên thì ném lỗi.
- `registerShared(name, supplier)`: chỉ tạo **một lần**, vào lúc có người cần lần đầu, các lần sau trả về cái cũ.

<details>
<summary><b>Gợi ý</b></summary>

`registerShared` chỉ là `register` với một `Supplier` khôn hơn: nó nhớ kết quả lần đầu trong một mảng một ô (lambda không sửa được biến cục bộ).

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashMap;
import java.util.Map;
import java.util.function.Supplier;

class Registry<T> {
    private final Map<String, Supplier<? extends T>> makers = new HashMap<>();

    void register(String name, Supplier<? extends T> maker) {
        if (makers.putIfAbsent(name, maker) != null) {
            throw new IllegalStateException("Already registered: " + name);
        }
    }

    void registerShared(String name, Supplier<? extends T> maker) {
        Object[] cache = new Object[1];
        register(name, () -> {
            if (cache[0] == null) {
                cache[0] = maker.get();
            }
            @SuppressWarnings("unchecked")
            T value = (T) cache[0];
            return value;
        });
    }

    T create(String name) {
        Supplier<? extends T> maker = makers.get(name);
        if (maker == null) {
            throw new IllegalArgumentException("Unknown: " + name);
        }
        return maker.get();
    }
}

public class Main {
    public static void main(String[] args) {
        Registry<StringBuilder> registry = new Registry<>();
        registry.register("note", StringBuilder::new);
        registry.registerShared("log", () -> {
            System.out.println("(creating log)");
            return new StringBuilder();
        });

        System.out.println("note same? " + (registry.create("note") == registry.create("note")));
        System.out.println("log same?  " + (registry.create("log") == registry.create("log")));
        try {
            registry.register("log", StringBuilder::new);
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
note same? false
(creating log)
log same?  true
Already registered: log
```

Bạn vừa viết một bản Spring tí hon: `register` giống bean phạm vi `prototype`, `registerShared` giống bean `singleton`. Bản này chưa an toàn với nhiều luồng. Muốn an toàn thì thêm `synchronized` quanh đoạn kiểm tra `cache`.

</details>

---

## 13. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Factory giải quyết vấn đề gì?</summary>

Quyết định tạo lớp nào bị chép ra nhiều nơi. Factory gom quyết định đó về một chỗ.

</details>

<details>
<summary><b>Câu 2:</b> Viết <code>new Truck()</code> ở nhiều nơi thì có hại gì?</summary>

Các nơi đó dính vào lớp `Truck`. Đổi hay thêm loại xe phải sửa hết, quên một chỗ thì không ai báo.

</details>

<details>
<summary><b>Câu 3:</b> Simple Factory là gì?</summary>

Một lớp có phương thức nhận vào loại hoặc điều kiện, chọn lớp phù hợp, tạo rồi trả về qua kiểu interface.

</details>

<details>
<summary><b>Câu 4:</b> Simple Factory có nằm trong 23 pattern GoF không?</summary>

Không, nhưng nó được dùng rất nhiều và thường là đủ.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao factory nên trả về kiểu interface?</summary>

Để nơi dùng không biết lớp cụ thể, nhờ vậy đổi lớp cụ thể không ảnh hưởng tới nơi dùng.

</details>

<details>
<summary><b>Câu 6:</b> Loại không hợp lệ thì factory nên làm gì?</summary>

Ném lỗi ngay, nói rõ tên sai và các tên hợp lệ. Trả về `null` sẽ gây lỗi khó tìm ở nơi khác.

</details>

### Bản dùng Map

<details>
<summary><b>Câu 7:</b> Dùng <code>Map</code> thay cho <code>if else</code> trong factory được lợi gì?</summary>

Thêm loại mới chỉ thêm một dòng đăng ký, không phải sửa phương thức tạo.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao <code>Map</code> giữ <code>Supplier</code> chứ không giữ thẳng đối tượng?</summary>

`Supplier` là cách tạo, mỗi lần gọi `get()` cho một đối tượng mới. Giữ thẳng đối tượng thì mọi nơi dùng chung một cái.

</details>

<details>
<summary><b>Câu 9:</b> <code>Truck::new</code> nghĩa là gì?</summary>

Là tham chiếu tới constructor của `Truck`, dùng được ở chỗ cần một `Supplier` tạo ra `Truck`.

</details>

<details>
<summary><b>Câu 10:</b> Khi nào để sẵn một đối tượng dùng chung trong <code>Map</code> là được?</summary>

Khi đối tượng đó không có dữ liệu thay đổi, nên nhiều nơi dùng chung không ảnh hưởng nhau.

</details>

### Factory Method

<details>
<summary><b>Câu 11:</b> Factory Method là gì?</summary>

Lớp cha khai báo một phương thức tạo đối tượng và dùng nó trong quy trình chung, còn lớp con ghi đè để quyết định tạo cái gì.

</details>

<details>
<summary><b>Câu 12:</b> Bốn vai trong Factory Method là gì?</summary>

Product là interface sản phẩm, Concrete Product là sản phẩm thật, Creator là lớp cha có quy trình, Concrete Creator là lớp con chọn sản phẩm.

</details>

<details>
<summary><b>Câu 13:</b> Khi nào cần Factory Method thay vì Simple Factory?</summary>

Khi có một quy trình dùng chung mà một bước trong đó là tạo đối tượng khác nhau tùy lớp con.

</details>

<details>
<summary><b>Câu 14:</b> Lớp Creator có phải chỉ để tạo đối tượng không?</summary>

Không. Nó có việc chính của mình, việc tạo chỉ là một bước nhỏ bên trong.

</details>

<details>
<summary><b>Câu 15:</b> Factory Method dựa trên tính chất nào của hướng đối tượng?</summary>

Đa hình. Lời gọi viết ở lớp cha nhưng khi chạy thì vào bản của lớp con.

</details>

<details>
<summary><b>Câu 16:</b> Factory method có bắt buộc là <code>abstract</code> không?</summary>

Không. Có thể viết sẵn bản mặc định, lớp con nào cần khác mới ghi đè.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao không gọi factory method trong constructor của lớp cha?</summary>

Vì bản ghi đè của lớp con sẽ chạy khi các thuộc tính của lớp con chưa được khởi tạo.

</details>

### Họ hàng

<details>
<summary><b>Câu 18:</b> Static factory method là gì?</summary>

Phương thức `static` trả về đối tượng, dùng thay cho constructor, ví dụ `List.of` hay `LocalDate.of`.

</details>

<details>
<summary><b>Câu 19:</b> Static factory method hơn constructor ở điểm nào?</summary>

Có tên rõ nghĩa, có thể có nhiều cách tạo với cùng kiểu tham số, và được phép trả về lớp con hoặc đối tượng có sẵn.

</details>

<details>
<summary><b>Câu 20:</b> <code>LocalDate.of(...)</code> có phải Factory Method của GoF không?</summary>

Không. Phương thức `static` không ghi đè được, còn Factory Method cần lớp con ghi đè.

</details>

<details>
<summary><b>Câu 21:</b> Abstract Factory khác Factory Method thế nào?</summary>

Factory Method tạo một sản phẩm. Abstract Factory có nhiều phương thức để tạo cả bộ sản phẩm phải đi cùng nhau.

</details>

<details>
<summary><b>Câu 22:</b> Khi nào nghĩ tới Abstract Factory?</summary>

Khi các đối tượng phải hợp bộ, ví dụ nút bấm và ô nhập cùng giao diện tối, không được trộn với giao diện sáng.

</details>

### Trong Java và Spring

<details>
<summary><b>Câu 23:</b> Vì sao <code>iterator()</code> là ví dụ của Factory Method?</summary>

`Collection` chỉ khai báo, mỗi lớp như `ArrayList`, `TreeSet` tự tạo ra lớp `Iterator` của mình, còn vòng `for` chỉ biết interface.

</details>

<details>
<summary><b>Câu 24:</b> Kể vài static factory method có sẵn trong Java.</summary>

`List.of`, `Optional.of`, `Integer.valueOf`, `Path.of`, `Executors.newFixedThreadPool`.

</details>

<details>
<summary><b>Câu 25:</b> <code>BeanFactory</code> của Spring là gì?</summary>

Là phần lõi chịu trách nhiệm tạo và giữ các bean, một nhà máy cho mọi đối tượng của ứng dụng.

</details>

<details>
<summary><b>Câu 26:</b> Phương thức <code>@Bean</code> đóng vai trò gì?</summary>

Là nơi bạn viết cách tạo một bean, Spring gọi nó khi cần rồi đưa kết quả cho những nơi khác.

</details>

<details>
<summary><b>Câu 27:</b> Trong dự án Spring khi nào vẫn cần tự viết factory?</summary>

Khi loại cần tạo chỉ biết lúc đang chạy, ví dụ theo lựa chọn của người dùng.

</details>

### Đánh giá

<details>
<summary><b>Câu 28:</b> Factory có nhược điểm gì?</summary>

Thêm lớp, và đọc lời gọi không biết ngay sẽ nhận được lớp nào.

</details>

<details>
<summary><b>Câu 29:</b> Có nên thay mọi chữ <code>new</code> bằng factory không?</summary>

Không. Chỉ cần khi việc chọn lớp là một quyết định có thể đổi. `new ArrayList<>()` cứ viết thẳng.

</details>

<details>
<summary><b>Câu 30:</b> Factory giúp viết test thế nào?</summary>

Đưa vào một factory trả về đối tượng giả, nhờ vậy thử được quy trình mà không cần hệ thống thật.

</details>

---

| [« Bài 1: Singleton](./01-singleton.md) | [Về đầu trang](#bài-2-factory-method-ai-quyết-định-tạo-cái-gì) | [Bài 3: Builder »](./03-builder.md) |
| :--- | :---: | ---: |
