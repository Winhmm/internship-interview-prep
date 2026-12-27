# Bài 1: Strategy, tháo lắp được cách làm

> **Design Patterns · Nhóm hành vi (Behavioral) · Bài 1/3**
>
> Cùng một việc mà có nhiều cách làm: đi từ nhà tới trường bằng xe buýt, xe máy hay đi bộ; trả tiền bằng thẻ, ví hay tiền mặt. Nhét hết vào một chuỗi `if/else` thì chuỗi đó chỉ có dài ra. **Strategy** cho mỗi cách làm một "khối" riêng, cùng một kiểu ổ cắm, muốn đổi thì rút ra cắm cái khác vào. Đây là pattern **đáng học nhất** cho người mới: dễ hiểu, dùng được ngay, và Java hiện đại viết nó chỉ bằng một lambda.

**Sau bài này bạn sẽ nắm được:**

- [x] Nhận ra chuỗi `if/else` nào nên đổi thành Strategy, chuỗi nào nên để yên
- [x] Viết được Strategy bằng lớp, rồi viết gọn bằng lambda
- [x] Chọn strategy theo tên bằng `Map`, enum, và bằng Spring
- [x] Phân biệt Strategy với State, Template Method, Factory
- [x] Thấy rằng `list.sort(comparator)` chính là Strategy

**Bản đồ bài học:**

```mermaid
mindmap
  root((Strategy))
    Vấn đề
      if else dài ra
      Cùng việc, nhiều cách
    Cách viết
      Interface cách làm
      Mỗi cách một lớp
      Context giữ một cách
    Viết gọn
      Lambda
      Enum
    Chọn cách nào
      Map theo tên
      Spring đưa vào
    Có sẵn
      Comparator
      PasswordEncoder
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Học mục 1 và 2 rồi **tự làm lại** với đề khác: tính cước taxi, tính điểm, nén file. Làm được ba đề là thuộc.
> 2. Khi dạy, hỏi: "Việc là gì? Cách làm là gì?". Việc là *tới trường*. Cách làm là *xe buýt*. Tách được hai chữ đó là đã tìm ra interface.
> 3. Nếu người học đã biết `Comparator`, hãy bắt đầu từ mục 5. Họ sẽ ngạc nhiên vì đã dùng Strategy từ lâu.

> [!NOTE]
> **Kiến thức cần có trước:** [Interface](../../java-core/oop/08-interface.md), [Đa hình](../../java-core/oop/06-polymorphism.md), [Lambda](../../java-core/lambda-and-streams/01-lambda-expressions.md) cho mục 4 trở đi.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ có phần kết quả đều đã được biên dịch và chạy thật bằng JDK 21, ví dụ có Spring thì chạy với Spring Framework 7 (muốn tự chạy thì dán vào một project Spring Boot).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bài toán: chuỗi if cứ dài ra](#1-bài-toán-chuỗi-if-cứ-dài-ra)
2. [Viết Strategy](#2-viết-strategy)
3. [Cấu trúc và cách chạy](#3-cấu-trúc-và-cách-chạy)
4. [Viết gọn bằng lambda](#4-viết-gọn-bằng-lambda)
5. [Chọn strategy theo tên](#5-chọn-strategy-theo-tên)
6. [Strategy có sẵn quanh bạn](#6-strategy-có-sẵn-quanh-bạn)
7. [Khi nào dùng, khi nào không?](#7-khi-nào-dùng-khi-nào-không)
8. [Phân biệt với pattern giống nó](#8-phân-biệt-với-pattern-giống-nó)
9. [Ví dụ tổng hợp: thanh toán](#9-ví-dụ-tổng-hợp-thanh-toán)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Sáng nào Lan cũng phải làm một việc: **tới trường**. Cách làm thì mỗi hôm mỗi khác:

- Trời đẹp, dư giờ: **đi bộ**, không tốn tiền.
- Trời mưa: **xe buýt**.
- Dậy trễ: **xe máy**.

Đích tới không đổi. Lan cũng không đổi. Chỉ **cách đi** là thay ra thay vào được. Hôm nay đi bộ, mai đi xe buýt, Lan không cần trở thành một người khác.

Mở ứng dụng bản đồ ra cũng thấy y vậy: chọn điểm đi, điểm đến, rồi bấm vào biểu tượng ô tô, xe máy, đi bộ. Cùng một câu hỏi, mỗi biểu tượng là một **cách tính** khác.

![Lan cần tới trường, có ba cách đi cắm vào cùng một chỗ: đi bộ, xe buýt, xe máy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/strategy-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Strategy (chiến lược)** | Một cách làm, gói trong một đối tượng | "Đi bằng xe buýt" |
| **Context (ngữ cảnh)** | Nơi cần làm việc đó, giữ một strategy | Lan |
| **Client** | Nơi quyết định dùng cách nào | Mẹ Lan nhìn trời rồi dặn |
| **Ủy thác (delegate)** | Không tự làm mà nhờ đối tượng khác làm | Lan không tự chạy, xe buýt chở |
| **Lambda** | Cách viết gọn một interface có đúng một phương thức | Ghi cách đi lên một mẩu giấy |
| **Registry** | Bảng tra từ tên ra strategy | Danh sách các tuyến |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Đổi được một chuỗi if/else thành Strategy |
| **Lần hai** | 4, 5, 6 | Viết gọn bằng lambda, chọn strategy theo tên, dùng trong Spring |
| **Khi ôn phỏng vấn** | 7, 8 | Biết khi nào không nên, phân biệt với State và Template Method |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bài toán: chuỗi `if` cứ dài ra

### 1.1. Code ban đầu

```java
class RoutePlanner {
    String plan(String mode, int km) {
        if (mode.equals("WALK")) {
            return km * 12 + " min, free";
        } else if (mode.equals("BUS")) {
            return (10 + km * 4) + " min, 7000 VND";                 // 10 phút chờ xe
        } else if (mode.equals("MOTORBIKE")) {
            return km * 3 + " min, " + km * 1_500 + " VND";
        }
        throw new IllegalArgumentException(mode);
    }
}

public class Main {
    public static void main(String[] args) {
        RoutePlanner planner = new RoutePlanner();
        System.out.println(planner.plan("WALK", 3));
        System.out.println(planner.plan("BUS", 3));
        System.out.println(planner.plan("MOTORBIKE", 3));
    }
}
```

**Kết quả:**

```text
36 min, free
22 min, 7000 VND
9 min, 4500 VND
```

### 1.2. Sáu tháng sau

- Thêm xe đạp, tàu điện.
- Xe buýt có giờ cao điểm. Xe máy tính thêm tiền gửi xe. Mỗi nhánh dài thành 30 dòng.
- Màn hình "so sánh" cũng cần **phút** để sắp xếp, thế là chép chuỗi `if` ra phương thức thứ hai.

| Nỗi đau | Vì sao |
| :--- | :--- |
| Sửa cách tính xe buýt mà làm hỏng xe máy | Mọi cách nằm chung một phương thức |
| Muốn test riêng xe buýt | Phải đi qua cả `RoutePlanner` |
| Hai người cùng sửa là đụng nhau | Cùng một file, cùng một đoạn |
| Thêm cách mới phải mở code cũ ra sửa | Dễ làm hỏng thứ đang chạy tốt |

---

## 2. Viết Strategy

### 2.1. Ba bước

1. Tìm **việc**: "cho biết đi mất bao lâu, tốn bao nhiêu". Viết thành interface.
2. Mỗi **cách làm** thành một lớp.
3. Nơi cần làm việc đó **giữ một** strategy và nhờ nó.

```java
interface TravelMode {                                       // Strategy: "một cách đi"
    int minutes(int km);

    int cost(int km);
}

class Walk implements TravelMode {
    public int minutes(int km) {
        return km * 12;
    }

    public int cost(int km) {
        return 0;
    }
}

class Bus implements TravelMode {                            // mọi thứ về xe buýt nằm ở đây
    private static final int WAITING = 10;

    public int minutes(int km) {
        return WAITING + km * 4;
    }

    public int cost(int km) {
        return 7_000;
    }
}

class Motorbike implements TravelMode {
    public int minutes(int km) {
        return km * 3;
    }

    public int cost(int km) {
        return km * 1_500;
    }
}

class Student {                                              // Context
    private final String name;
    private TravelMode mode;                                 // cắm cách nào vào cũng được

    Student(String name, TravelMode mode) {
        this.name = name;
        this.mode = mode;
    }

    void change(TravelMode mode) {                           // đổi được lúc đang chạy
        this.mode = mode;
    }

    void goToSchool(int km) {
        System.out.println(name + ": " + mode.minutes(km) + " min, " + mode.cost(km) + " VND");
    }
}

public class Main {
    public static void main(String[] args) {
        Student lan = new Student("Lan", new Walk());
        lan.goToSchool(3);

        System.out.println("it rains...");
        lan.change(new Bus());                               // vẫn là Lan, chỉ đổi cách đi
        lan.goToSchool(3);

        System.out.println("late!");
        lan.change(new Motorbike());
        lan.goToSchool(3);
    }
}
```

**Kết quả:**

```text
Lan: 36 min, 0 VND
it rains...
Lan: 22 min, 7000 VND
late!
Lan: 9 min, 4500 VND
```

Trong `goToSchool` **không còn chữ `if` nào**, và không có chữ `Bus` hay `Walk`. Thêm xe đạp chỉ là viết thêm một lớp.

### 2.2. `if` biến đi đâu?

Người học hay thắc mắc: *"Vẫn phải có chỗ quyết định dùng cách nào chứ?"* Đúng. Strategy **không xóa** quyết định đó. Nó **tách** hai việc vốn dính vào nhau:

- **Chọn** cách nào: một lần, ở một nơi (mục 5).
- **Làm** thế nào: nằm trong từng strategy.

Trước đây mỗi phương thức đều vừa chọn vừa làm, nên chuỗi `if` lặp lại ở từng phương thức. Giờ chọn xong thì cầm đối tượng đó đi khắp nơi, không cần hỏi lại nữa.

---

## 3. Cấu trúc và cách chạy

```mermaid
classDiagram
    direction LR
    class Student {
        -TravelMode mode
        +change(TravelMode mode)
        +goToSchool(int km)
    }
    class TravelMode {
        <<interface>>
        +minutes(int km) int
        +cost(int km) int
    }
    Student o--> TravelMode : nhờ
    TravelMode <|.. Walk
    TravelMode <|.. Bus
    TravelMode <|.. Motorbike
```

| Vai | Trong ví dụ | Biết gì? |
| :--- | :--- | :--- |
| **Strategy** | `TravelMode` | Khai báo việc cần làm |
| **Concrete Strategy** | `Walk`, `Bus`, `Motorbike` | Biết **làm** thế nào |
| **Context** | `Student` | Biết **khi nào** cần làm, không biết làm thế nào |
| **Client** | `main` | Biết **chọn** cách nào |

![Student giữ một ô cắm kiểu TravelMode, ba khối Walk, Bus, Motorbike cùng kiểu chân cắm nên thay nhau được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/strategy-slot.png)

Mũi tên bị thiếu: `Student` không có đường nối tới `Bus`. Đó là lý do sửa `Bus` không bao giờ làm hỏng `Student`.

---

## 4. Viết gọn bằng lambda

Khi strategy chỉ có **một** phương thức và cách làm ngắn, không cần viết lớp. Một lambda **chính là** một strategy:

```java
import java.util.function.IntUnaryOperator;

class Cart {
    private final int total;

    Cart(int total) {
        this.total = total;
    }

    int pay(IntUnaryOperator discount) {                     // nhận vào một CÁCH giảm giá
        return Math.max(0, discount.applyAsInt(total));
    }
}

public class Main {
    static IntUnaryOperator percent(int p) {                 // tạo ra strategy có tham số
        return total -> total * (100 - p) / 100;
    }

    public static void main(String[] args) {
        Cart cart = new Cart(200);
        System.out.println(cart.pay(total -> total));                              // không giảm
        System.out.println(cart.pay(percent(10)));                                 // giảm 10%
        System.out.println(cart.pay(total -> total - 50));                         // giảm 50
        System.out.println(cart.pay(total -> total >= 150 ? total - 30 : total));  // giảm có điều kiện
        System.out.println(cart.pay(percent(10).andThen(total -> total - 50)));    // ghép hai cách
    }
}
```

**Kết quả:**

```text
200
180
150
170
130
```

| Nên dùng lambda | Nên viết lớp |
| :--- | :--- |
| Một phương thức, vài dòng | Nhiều phương thức |
| Dùng ở một chỗ | Dùng lại nhiều nơi, cần tên rõ ràng |
| Không giữ gì bên trong | Cần thứ khác để làm việc (repository, cấu hình) |
| | Cần test riêng |

Nên tự khai báo interface có tên (`DiscountPolicy`) thay vì `IntUnaryOperator`, nếu nó đi xa hơn một phương thức. Đọc `DiscountPolicy` thì hiểu, đọc `IntUnaryOperator` thì phải đoán.

---

## 5. Chọn strategy theo tên

Ngoài đời, cách làm thường tới dưới dạng **chữ**: khách bấm nút `"MOMO"`, file cấu hình ghi `bus`. Phải có chỗ đổi chữ thành strategy.

### 5.1. Dùng `Map`

```java
import java.util.Map;
import java.util.TreeMap;

interface TravelMode {
    int minutes(int km);
}

public class Main {
    private static final Map<String, TravelMode> MODES = new TreeMap<>(Map.of(
            "WALK", km -> km * 12,
            "BUS", km -> 10 + km * 4,
            "MOTORBIKE", km -> km * 3));

    static TravelMode find(String name) {
        TravelMode mode = MODES.get(name);
        if (mode == null) {
            throw new IllegalArgumentException("Unknown mode '" + name + "', choose one of " + MODES.keySet());
        }
        return mode;
    }

    public static void main(String[] args) {
        System.out.println(find("BUS").minutes(3));
        MODES.forEach((name, mode) -> System.out.println("  " + name + " " + mode.minutes(3)));   // so sánh hết
        try {
            find("BOAT");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
22
  BUS 22
  MOTORBIKE 9
  WALK 36
Unknown mode 'BOAT', choose one of [BUS, MOTORBIKE, WALK]
```

Được thêm một món quà: vì mọi cách nằm trong một `Map`, màn hình "so sánh tất cả" chỉ là một vòng lặp. Với `if/else` thì không làm được như vậy.

### 5.2. Dùng enum

Khi danh sách cách làm **cố định** và biết trước, enum gọn nhất, và gõ sai tên là không biên dịch:

```java
import java.util.function.IntUnaryOperator;

enum TravelMode {
    WALK(km -> km * 12),
    BUS(km -> 10 + km * 4),
    MOTORBIKE(km -> km * 3);

    private final IntUnaryOperator time;

    TravelMode(IntUnaryOperator time) {
        this.time = time;
    }

    int minutes(int km) {
        return time.applyAsInt(km);
    }
}

public class Main {
    public static void main(String[] args) {
        for (TravelMode mode : TravelMode.values()) {
            System.out.println(mode + ": " + mode.minutes(3));
        }
        System.out.println(TravelMode.valueOf("BUS").minutes(10));
    }
}
```

**Kết quả:**

```text
WALK: 36
BUS: 22
MOTORBIKE: 9
50
```

Điểm trừ: thêm cách mới là phải sửa enum, và mỗi cách không nhận được đối tượng khác (repository, HTTP client) vào. Cách làm phức tạp thì quay lại dùng lớp.

### 5.3. Trong Spring: để Spring gom giúp

Đánh dấu mỗi strategy là `@Component`. Nơi nào khai báo cần `Map<String, TravelMode>`, Spring tự đưa vào **mọi** bean kiểu đó, với khóa là tên bean:

```java
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.stereotype.Component;

import java.util.Map;
import java.util.TreeSet;

interface TravelMode {
    int minutes(int km);
}

@Component("walk")
class Walk implements TravelMode {
    public int minutes(int km) {
        return km * 12;
    }
}

@Component("bus")
class Bus implements TravelMode {
    public int minutes(int km) {
        return 10 + km * 4;
    }
}

@Component
class RouteService {
    private final Map<String, TravelMode> modes;

    RouteService(Map<String, TravelMode> modes) {                 // Spring gom hết vào đây
        this.modes = modes;
    }

    int minutes(String mode, int km) {
        TravelMode found = modes.get(mode);
        if (found == null) {
            throw new IllegalArgumentException("choose one of " + new TreeSet<>(modes.keySet()));
        }
        return found.minutes(km);
    }
}

public class Main {
    public static void main(String[] args) {
        try (var spring = new AnnotationConfigApplicationContext(Walk.class, Bus.class, RouteService.class)) {
            RouteService service = spring.getBean(RouteService.class);
            System.out.println("walk " + service.minutes("walk", 3));
            System.out.println("bus  " + service.minutes("bus", 3));
            try {
                service.minutes("rocket", 3);
            } catch (IllegalArgumentException e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

**Kết quả:**

```text
walk 36
bus  22
choose one of [bus, walk]
```

Thêm xe đạp: tạo file `Bike.java`, gắn `@Component("bike")`. **Không sửa một file nào khác.** Đây là cách dùng Strategy hay gặp nhất trong dự án Spring Boot, và là câu trả lời rất ghi điểm khi phỏng vấn.

---

## 6. Strategy có sẵn quanh bạn

`Comparator` là ví dụ kinh điển nhất. `sort` là Context: nó biết **sắp xếp**, nhưng không biết thế nào là "nhỏ hơn". Bạn đưa vào **cách so sánh**:

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {
    record Dish(String name, int price) {
    }

    public static void main(String[] args) {
        List<Dish> menu = new ArrayList<>(List.of(new Dish("pho", 40), new Dish("banh mi", 20), new Dish("com", 35)));

        menu.sort(Comparator.comparing(Dish::name));                       // cách 1
        System.out.println(menu.stream().map(Dish::name).toList());

        menu.sort(Comparator.comparingInt(Dish::price).reversed());        // cách 2, sort không đổi một chữ
        System.out.println(menu.stream().map(Dish::name).toList());
    }
}
```

**Kết quả:**

```text
[banh mi, com, pho]
[pho, com, banh mi]
```

| Nơi gặp | Context | Strategy |
| :--- | :--- | :--- |
| `list.sort(...)`, `TreeSet` | Thuật toán sắp xếp | `Comparator` |
| `stream.filter(...)` | Dòng chảy | `Predicate` |
| `ThreadPoolExecutor` | Bể luồng | `RejectedExecutionHandler`: hết chỗ thì làm gì |
| Spring Security | Việc đăng nhập | `PasswordEncoder` |
| Spring Cache | `@Cacheable` | `KeyGenerator`: đặt khóa thế nào |

---

## 7. Khi nào dùng, khi nào không?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Nên dùng | Không nên |
| :--- | :--- |
| Cùng một việc, từ ba cách trở lên, còn thêm nữa | Hai nhánh, nhiều năm không đổi: để `if` |
| Chuỗi `if` theo **cùng một điều kiện** lặp ở nhiều phương thức | `if` xuất hiện đúng một lần |
| Cách làm cần đổi lúc đang chạy | Các nhánh làm những việc **khác hẳn nhau** |
| Mỗi cách phức tạp, cần test riêng | Mỗi nhánh một dòng: `switch` dễ đọc hơn |

**Được gì:** thêm cách mới không sửa code cũ; mỗi cách đọc và test riêng; đổi được lúc chạy.

**Mất gì:** nhiều lớp hơn; nơi chọn phải biết có những cách nào; interface phải vừa cho **mọi** cách, nên có cách nhận vào tham số mà nó không dùng (như `Walk.cost(km)`).

> **Phép thử:** mọi nhánh có trả lời **cùng một câu hỏi** không? "Đi mất bao lâu?" thì có. Nhưng nếu nhánh một gửi mail, nhánh hai xóa file, thì đó không phải các chiến lược của cùng một việc. Ép vào Strategy chỉ thêm rối.

---

## 8. Phân biệt với pattern giống nó

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Strategy và State

Sơ đồ **giống hệt nhau**. Khác ở chỗ ai đổi, và các cách có biết nhau không:

| | Strategy | State |
| :--- | :--- | :--- |
| Trả lời | **Làm thế nào**? | **Đang ở đâu**, vậy được làm gì? |
| Ai đổi? | Bên ngoài chọn | Tự đổi khi có việc xảy ra |
| Các cách có biết nhau không? | Không | Có: "đã giao" chỉ đi sau "đang giao" |
| Ví dụ | Cách thanh toán | Đơn hàng: mới, đã trả tiền, đang giao, đã giao |

### 8.2. Strategy và Template Method

| | Strategy | [Template Method](./03-template-method.md) |
| :--- | :--- | :--- |
| Thay phần nào? | **Cả** cách làm | **Vài bước** trong quy trình |
| Dùng gì? | Chứa đối tượng khác | Kế thừa |
| Đổi lúc chạy | Được | Không |

### 8.3. Strategy và Factory

Hai cái hay đi chung nên hay bị lẫn. **Factory** trả lời "**tạo ra** cái nào?". **Strategy** trả lời "**làm** cách nào?". Mục 5.1 có cả hai: phương thức `find` là một factory nhỏ, thứ nó trả về là strategy.

---

## 9. Ví dụ tổng hợp: thanh toán

Trang thanh toán có ba cách trả tiền. Mỗi cách có phí riêng và điều kiện riêng. Yêu cầu: hiện ra những cách **dùng được** cho đơn này, và trả tiền theo cách khách chọn:

```java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

record Order(String id, int amount, boolean delivery) {
}

interface PaymentMethod {
    String code();

    default boolean supports(Order order) {                    // mặc định: đơn nào cũng nhận
        return true;
    }

    int fee(Order order);

    String pay(Order order);
}

class CashOnDelivery implements PaymentMethod {
    public String code() {
        return "COD";
    }

    @Override
    public boolean supports(Order order) {
        return order.delivery() && order.amount() <= 2_000;    // phải có giao hàng, và không quá lớn
    }

    public int fee(Order order) {
        return 15;
    }

    public String pay(Order order) {
        return "collect " + (order.amount() + fee(order)) + " at the door";
    }
}

class Card implements PaymentMethod {
    public String code() {
        return "CARD";
    }

    public int fee(Order order) {
        return order.amount() * 2 / 100;
    }

    public String pay(Order order) {
        return "card charged " + (order.amount() + fee(order));
    }
}

class Wallet implements PaymentMethod {
    private int balance;

    Wallet(int balance) {
        this.balance = balance;
    }

    public String code() {
        return "WALLET";
    }

    @Override
    public boolean supports(Order order) {
        return balance >= order.amount();
    }

    public int fee(Order order) {
        return 0;
    }

    public String pay(Order order) {
        balance -= order.amount();
        return "wallet left " + balance;
    }
}

class Checkout {                                               // không có tên cách thanh toán nào ở đây
    private final Map<String, PaymentMethod> methods = new LinkedHashMap<>();

    Checkout(List<PaymentMethod> all) {
        all.forEach(m -> methods.put(m.code(), m));
    }

    List<String> options(Order order) {
        return methods.values().stream()
                .filter(m -> m.supports(order))
                .map(m -> m.code() + " (fee " + m.fee(order) + ")")
                .toList();
    }

    String pay(Order order, String code) {
        PaymentMethod method = methods.get(code);
        if (method == null || !method.supports(order)) {       // kiểm tra lại, đừng tin trình duyệt
            return "rejected: " + code + " is not available for " + order.id();
        }
        return method.pay(order);
    }
}

public class Main {
    public static void main(String[] args) {
        Checkout checkout = new Checkout(List.of(new CashOnDelivery(), new Card(), new Wallet(600)));

        Order small = new Order("A1", 500, true);
        System.out.println("A1 options: " + checkout.options(small));
        System.out.println("A1: " + checkout.pay(small, "WALLET"));

        Order big = new Order("A2", 5_000, true);
        System.out.println("A2 options: " + checkout.options(big));
        System.out.println("A2: " + checkout.pay(big, "COD"));
        System.out.println("A2: " + checkout.pay(big, "CARD"));
    }
}
```

**Kết quả:**

```text
A1 options: [COD (fee 15), CARD (fee 10), WALLET (fee 0)]
A1: wallet left 100
A2 options: [CARD (fee 100)]
A2: rejected: COD is not available for A2
A2: card charged 5100
```

- Mỗi cách tự biết mình **dùng được khi nào** (`supports`). Điều kiện của COD nằm trong lớp COD, không nằm trong `Checkout`.
- Thêm ví điện tử mới: một lớp, một dòng khi lắp ráp. Màn hình lựa chọn **tự có** thêm nút.
- `pay` kiểm tra lại `supports`, vì khách có thể gửi lên mã mà màn hình không hề hiện.

---

## 10. Đoán kết quả

### 10.1. Đổi giữa chừng

```java
interface Voice {
    String say();
}

class Robot {
    private Voice voice = () -> "beep";

    void learn(Voice voice) {
        this.voice = voice;
    }

    void talk() {
        System.out.print(voice.say() + " ");
    }
}

public class Main {
    public static void main(String[] args) {
        Robot a = new Robot();
        Robot b = a;
        a.talk();
        b.learn(() -> "hello");
        a.talk();
        new Robot().talk();
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

In ra `beep hello beep`. `a` và `b` là cùng một robot, nên dạy `b` thì `a` cũng nói khác. Robot mới thì vẫn dùng giọng mặc định.

</details>

### 10.2. Dùng chung strategy

Một `TravelMode` nằm trong `Map` tĩnh, được hàng trăm luồng dùng cùng lúc. Có an toàn không?

<details>
<summary><b>Xem đáp án</b></summary>

**An toàn nếu nó không nhớ gì.** Lambda `km -> km * 12` chỉ tính trên tham số, trăm luồng gọi cũng không sao. Nhưng lớp `Wallet` ở mục 9 giữ `balance` và **sửa** nó, nên nhiều luồng dùng chung sẽ sai. Quy tắc: strategy nên không có trạng thái. Cần dữ liệu gì thì nhận qua tham số.

</details>

### 10.3. Có nên dùng không?

```java
String greeting(boolean morning) {
    return morning ? "Good morning" : "Good evening";
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** Hai nhánh, một dòng, không có dấu hiệu sẽ thêm. Tách thành `MorningGreeting`, `EveningGreeting` là xây cầu vượt ở đường làng.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Context vẫn hỏi `if (mode instanceof Bus)` | Mất hết lợi ích. Đưa phần khác biệt vào interface |
| 2 | Strategy giữ dữ liệu của từng lần gọi | Hỏng khi dùng chung. Truyền qua tham số |
| 3 | Mỗi strategy kiểm tra một kiểu, trả về một kiểu lỗi | Interface nên ghi rõ khi nào trả gì, lỗi thì sao |
| 4 | Tên không có trong `Map` thì trả về `null` | `NullPointerException` ở nơi khác. Ném lỗi kèm danh sách tên |
| 5 | Không có mặc định cho Context | Quên cắm strategy là hỏng. Nhận qua constructor |
| 6 | Interface phình ra vì một cách cần thêm tham số riêng | Đưa tham số đó vào constructor của riêng cách ấy |
| 7 | Dùng cho hai nhánh cố định | Thừa lớp. `if` là đủ |
| 8 | Tin tên strategy do trình duyệt gửi lên | Luôn kiểm tra lại cách đó có hợp lệ không |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Strategy** gói mỗi cách làm thành một đối tượng cùng interface, để thay ra thay vào được.
> - **Ba vai:** Strategy (việc cần làm), Concrete Strategy (từng cách), Context (nơi cần và nhờ).
> - **Không xóa** quyết định chọn cách nào, mà tách **chọn** ra khỏi **làm**.
> - **Viết gọn:** lambda khi có một phương thức; enum khi danh sách cố định.
> - **Chọn theo tên:** `Map<String, Strategy>`. Trong Spring, Spring tự gom bean vào `Map`.
> - **Nên không có trạng thái** để dùng chung an toàn.
> - **Ví dụ sẵn có:** `Comparator`.

**Trả lời phỏng vấn trong 30 giây:** *"Strategy tách từng cách làm của cùng một việc thành các lớp riêng cùng interface, nơi dùng chỉ giữ interface nên đổi cách làm lúc chạy được. Em dùng khi có chuỗi if else chọn cách tính mà ngày càng dài. Ví dụ quen nhất là Comparator truyền vào sort. Trong Spring Boot, em khai báo mỗi cách thanh toán là một bean rồi nhận Map từ tên bean sang strategy, nên thêm cách mới chỉ cần thêm một lớp, không sửa code cũ."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Kiểm tra mật khẩu

Viết `PasswordChecker` nhận một `Rule` (interface có `boolean ok(String password)`). Thử với ba luật bằng lambda: dài từ 8 ký tự, có chữ số, và cả hai.

<details>
<summary><b>Gợi ý</b></summary>

Luật thứ ba dùng lại hai luật đầu: `p -> longEnough.ok(p) && hasDigit.ok(p)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
interface Rule {
    boolean ok(String password);
}

class PasswordChecker {
    private final Rule rule;

    PasswordChecker(Rule rule) {
        this.rule = rule;
    }

    void check(String password) {
        System.out.println(password + ": " + (rule.ok(password) ? "ok" : "too weak"));
    }
}

public class Main {
    public static void main(String[] args) {
        Rule longEnough = p -> p.length() >= 8;
        Rule hasDigit = p -> p.chars().anyMatch(Character::isDigit);
        Rule both = p -> longEnough.ok(p) && hasDigit.ok(p);

        new PasswordChecker(longEnough).check("abcdefgh");
        new PasswordChecker(hasDigit).check("abcdefgh");
        new PasswordChecker(both).check("abcdefg8");
    }
}
```

**Kết quả:**

```text
abcdefgh: ok
abcdefgh: too weak
abcdefg8: ok
```

</details>

### 13.2. Vừa: Chọn mức giảm tốt nhất cho khách

Có danh sách `DiscountPolicy` (`int apply(int total)`): giảm 10%, giảm thẳng 30, và "mua từ 300 giảm 25%". Viết phương thức trả về **số tiền thấp nhất** khách phải trả, kèm tên chương trình. Thử với 200, 300 và 400.

<details>
<summary><b>Gợi ý</b></summary>

Dùng `Map<String, DiscountPolicy>` giữ thứ tự (`LinkedHashMap`), duyệt và giữ cái nhỏ nhất.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.LinkedHashMap;
import java.util.Map;

interface DiscountPolicy {
    int apply(int total);
}

public class Main {
    static String best(Map<String, DiscountPolicy> policies, int total) {
        String bestName = "none";
        int bestPrice = total;
        for (var entry : policies.entrySet()) {
            int price = entry.getValue().apply(total);
            if (price < bestPrice) {
                bestPrice = price;
                bestName = entry.getKey();
            }
        }
        return total + " -> " + bestPrice + " (" + bestName + ")";
    }

    public static void main(String[] args) {
        Map<String, DiscountPolicy> policies = new LinkedHashMap<>();
        policies.put("10 percent", total -> total * 90 / 100);
        policies.put("minus 30", total -> total - 30);
        policies.put("big order", total -> total >= 300 ? total * 75 / 100 : total);

        for (int total : new int[]{200, 300, 400}) {
            System.out.println(best(policies, total));
        }
    }
}
```

**Kết quả:**

```text
200 -> 170 (minus 30)
300 -> 225 (big order)
400 -> 300 (big order)
```

Vì mọi cách nằm trong một `Map`, câu "cách nào tốt nhất" chỉ là một vòng lặp. Viết bằng `if/else` thì phải tính tay từng tổ hợp.

</details>

### 13.3. Khó: Sửa một service thật

Service này chọn cách xuất báo cáo bằng `if`. Sửa thành Strategy để: thêm loại mới không sửa `ReportService`; hỏi được danh sách loại hỗ trợ; và mỗi loại tự khai báo đuôi file của mình.

```java
class ReportService {
    String export(String type, List<String> rows) {
        if (type.equals("csv")) {
            return String.join(",", rows);
        } else if (type.equals("json")) {
            return "[\"" + String.join("\",\"", rows) + "\"]";
        }
        throw new IllegalArgumentException(type);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Interface có hai phương thức: `extension()` và `write(rows)`. Service nhận `List<ReportWriter>` rồi tự dựng `Map`. Nếu hai loại trùng đuôi thì sao?

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

interface ReportWriter {
    String extension();

    String write(List<String> rows);
}

class CsvWriter implements ReportWriter {
    public String extension() {
        return "csv";
    }

    public String write(List<String> rows) {
        return String.join(",", rows);
    }
}

class JsonWriter implements ReportWriter {
    public String extension() {
        return "json";
    }

    public String write(List<String> rows) {
        return "[\"" + String.join("\",\"", rows) + "\"]";
    }
}

class ReportService {
    private final Map<String, ReportWriter> writers = new TreeMap<>();

    ReportService(List<ReportWriter> all) {                       // trong Spring: List này do Spring đưa vào
        for (ReportWriter writer : all) {
            if (writers.put(writer.extension(), writer) != null) {
                throw new IllegalStateException("two writers for ." + writer.extension());
            }
        }
    }

    String export(String fileName, List<String> rows) {
        String extension = fileName.substring(fileName.lastIndexOf('.') + 1);
        ReportWriter writer = writers.get(extension);
        if (writer == null) {
            throw new IllegalArgumentException("supported: " + writers.keySet());
        }
        return writer.write(rows);
    }
}

public class Main {
    public static void main(String[] args) {
        ReportService service = new ReportService(List.of(new CsvWriter(), new JsonWriter()));
        List<String> rows = List.of("tea", "cake");
        System.out.println(service.export("menu.csv", rows));
        System.out.println(service.export("menu.json", rows));
        try {
            service.export("menu.pdf", rows);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
        try {
            new ReportService(List.of(new CsvWriter(), new CsvWriter()));
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
tea,cake
["tea","cake"]
supported: [csv, json]
two writers for .csv
```

Trùng đuôi thì báo lỗi **ngay lúc khởi động**, thay vì cái sau âm thầm đè cái trước.

</details>

---

## 14. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Strategy là gì?</summary>

Là pattern gói mỗi cách làm của cùng một việc thành một đối tượng cùng interface, để thay đổi qua lại được.

</details>

<details>
<summary><b>Câu 2:</b> Strategy chữa nỗi đau nào?</summary>

Chuỗi `if else` chọn cách làm cứ dài ra và lặp lại ở nhiều phương thức.

</details>

<details>
<summary><b>Câu 3:</b> Kể một ví dụ Strategy ngoài đời.</summary>

Đi tới trường bằng đi bộ, xe buýt hoặc xe máy: cùng một đích, khác cách đi.

</details>

<details>
<summary><b>Câu 4:</b> Ba vai chính trong Strategy là gì?</summary>

Strategy là interface của việc cần làm, Concrete Strategy là từng cách, Context là nơi cần việc đó và nhờ strategy làm.

</details>

<details>
<summary><b>Câu 5:</b> Context có biết đang dùng cách nào không?</summary>

Không, nó chỉ biết interface.

</details>

<details>
<summary><b>Câu 6:</b> Dùng Strategy rồi thì quyết định chọn cách nào nằm ở đâu?</summary>

Ở client, nơi lắp ráp hoặc nơi tra bảng. Strategy tách việc chọn ra khỏi việc làm chứ không xóa nó.

</details>

<details>
<summary><b>Câu 7:</b> Strategy đổi được lúc nào?</summary>

Bất cứ lúc nào khi chương trình đang chạy, chỉ cần đưa một strategy khác vào Context.

</details>

### Viết gọn

<details>
<summary><b>Câu 8:</b> Khi nào dùng lambda làm strategy?</summary>

Khi interface có đúng một phương thức, cách làm ngắn và không cần giữ gì bên trong.

</details>

<details>
<summary><b>Câu 9:</b> Khi nào nên viết thành lớp?</summary>

Khi có nhiều phương thức, cần đối tượng khác để làm việc, dùng lại nhiều nơi hoặc cần test riêng.

</details>

<details>
<summary><b>Câu 10:</b> Dùng enum làm strategy có ưu và nhược điểm gì?</summary>

Gọn và không gõ sai tên được, nhưng thêm cách mới phải sửa enum và khó đưa đối tượng khác vào.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao nên đặt tên interface như <code>DiscountPolicy</code> thay vì dùng <code>IntUnaryOperator</code>?</summary>

Tên riêng nói rõ ý nghĩa, người đọc không phải đoán hàm đó dùng để làm gì.

</details>

<details>
<summary><b>Câu 12:</b> Hai strategy có ghép lại được không?</summary>

Được, ví dụ viết một strategy gọi hai strategy khác, hoặc dùng `andThen` với các hàm có sẵn.

</details>

### Chọn strategy

<details>
<summary><b>Câu 13:</b> Chọn strategy theo một chuỗi thì làm thế nào?</summary>

Giữ một `Map` từ tên tới strategy rồi tra, không có thì ném lỗi kèm danh sách tên hợp lệ.

</details>

<details>
<summary><b>Câu 14:</b> Đặt mọi strategy vào một <code>Map</code> được thêm lợi ích gì?</summary>

Duyệt được tất cả, ví dụ để hiện danh sách lựa chọn hoặc tìm cách tốt nhất.

</details>

<details>
<summary><b>Câu 15:</b> Trong Spring, khai báo <code>Map&lt;String, TravelMode&gt;</code> ở constructor thì nhận được gì?</summary>

Tất cả bean kiểu `TravelMode`, với khóa là tên bean.

</details>

<details>
<summary><b>Câu 16:</b> Với cách đó, thêm một strategy mới phải sửa những gì?</summary>

Chỉ thêm một lớp có `@Component`, không sửa file nào khác.

</details>

<details>
<summary><b>Câu 17:</b> Hai strategy trùng tên thì nên làm gì?</summary>

Báo lỗi ngay lúc khởi động, không để cái sau âm thầm đè cái trước.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao vẫn phải kiểm tra lại tên strategy do người dùng gửi lên?</summary>

Vì họ có thể gửi một giá trị mà màn hình không hiện, hoặc cách không áp dụng cho đơn hàng đó.

</details>

### Có sẵn trong Java

<details>
<summary><b>Câu 19:</b> Vì sao <code>Comparator</code> là Strategy?</summary>

Việc sắp xếp không đổi, còn cách so sánh hai phần tử được đưa vào từ ngoài và thay được.

</details>

<details>
<summary><b>Câu 20:</b> Kể thêm hai Strategy có sẵn.</summary>

`PasswordEncoder` của Spring Security và `RejectedExecutionHandler` của `ThreadPoolExecutor`.

</details>

<details>
<summary><b>Câu 21:</b> <code>Predicate</code> truyền vào <code>filter</code> có phải Strategy không?</summary>

Có, nó là cách quyết định giữ hay bỏ một phần tử.

</details>

### So sánh

<details>
<summary><b>Câu 22:</b> Strategy khác State ở điểm nào?</summary>

Strategy do bên ngoài chọn và các cách không biết nhau. State tự chuyển theo sự kiện và biết trạng thái kế tiếp.

</details>

<details>
<summary><b>Câu 23:</b> Strategy khác Template Method ở điểm nào?</summary>

Strategy thay cả cách làm bằng việc chứa đối tượng khác. Template Method thay vài bước bằng kế thừa.

</details>

<details>
<summary><b>Câu 24:</b> Strategy khác Factory ở điểm nào?</summary>

Factory lo tạo ra đối tượng nào, Strategy lo làm việc theo cách nào. Hai cái hay đi chung.

</details>

<details>
<summary><b>Câu 25:</b> Strategy khác Decorator ở điểm nào?</summary>

Strategy thay phần bên trong, thường một cái tại một lúc. Decorator bọc thêm bên ngoài, chồng được nhiều lớp.

</details>

### Đánh giá

<details>
<summary><b>Câu 26:</b> Khi nào không nên dùng Strategy?</summary>

Khi chỉ có hai nhánh ổn định, mỗi nhánh một dòng, hoặc các nhánh làm những việc không liên quan.

</details>

<details>
<summary><b>Câu 27:</b> Phép thử nào cho biết các nhánh có hợp làm Strategy không?</summary>

Hỏi mọi nhánh có trả lời cùng một câu hỏi không.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao strategy nên không có trạng thái?</summary>

Để nhiều nơi, nhiều luồng dùng chung một đối tượng mà không ảnh hưởng nhau.

</details>

<details>
<summary><b>Câu 29:</b> Context có <code>if (mode instanceof Bus)</code> thì sai ở đâu?</summary>

Context lại biết từng cách cụ thể, thêm cách mới phải sửa Context. Phần khác biệt đó nên đưa vào interface.

</details>

<details>
<summary><b>Câu 30:</b> Strategy thể hiện nguyên tắc SOLID nào?</summary>

Mở để mở rộng, đóng để sửa đổi, và phụ thuộc vào interface thay vì lớp cụ thể.

</details>

---

| [« Nhóm cấu trúc: Proxy](../structural/04-proxy.md) | [Về đầu trang](#bài-1-strategy-tháo-lắp-được-cách-làm) | [Bài 2: Observer »](./02-observer.md) |
| :--- | :---: | ---: |
