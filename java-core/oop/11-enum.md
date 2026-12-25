# Bài 11: Enum

> **Java Core · OOP · Bài 11/15**
>
> Trạng thái đơn hàng lưu bằng chữ `"PAID"`. Rồi có người gõ `"Paid"`, người khác gõ `"PIAD"`. Không ai báo lỗi, chỉ có vài đơn hàng biến mất khỏi báo cáo. `enum` sinh ra để chặn đúng chuyện này: **chỉ những giá trị trong danh sách mới tồn tại**, gõ sai là không biên dịch được. Nhưng enum của Java không chỉ là danh sách tên. Nó là một lớp thật sự, có thuộc tính, có phương thức, và thay được cả một rừng `if`.

**Sau bài này bạn sẽ nắm được:**

- [x] Thay chuỗi và số "ma thuật" bằng enum
- [x] Thêm thuộc tính, phương thức, hành vi riêng cho từng giá trị
- [x] Dùng `values`, `valueOf`, `switch`, `EnumMap`, `EnumSet`
- [x] Viết máy trạng thái cho đơn hàng
- [x] Lưu enum vào database và JSON mà không gài bẫy cho mình

**Bản đồ bài học:**

```mermaid
mindmap
  root((Enum))
    Vì sao
      Danh sách cố định
      Gõ sai là lỗi biên dịch
    Có sẵn
      name và ordinal
      values
      valueOf
    Là một lớp
      Thuộc tính
      Constructor
      Phương thức riêng từng giá trị
    Công cụ
      switch
      EnumMap
      EnumSet
    Dự án thật
      Máy trạng thái
      Lưu database
      Singleton
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **đèn giao thông**: chỉ có đỏ, vàng, xanh. Không ai thấy đèn tím, và không ai tự chế thêm màu được.
> 2. Khi dạy, viết `String status = "PIAD";` lên bảng, hỏi "máy có báo lỗi không?". Rồi viết `Status.PIAD`.
> 3. Mỗi lần định viết `if (type.equals("..."))` lần thứ hai, hãy dừng lại nghĩ tới enum.

> [!NOTE]
> **Kiến thức cần có trước:** [Lớp và đối tượng](./01-class-and-object.md), [static và final](../basics/07-static-and-final.md). Mục 4 cần [Đa hình](./06-polymorphism.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao cần enum?](#1-vì-sao-cần-enum)
2. [Những thứ có sẵn](#2-những-thứ-có-sẵn)
3. [Enum là một lớp](#3-enum-là-một-lớp)
4. [Mỗi giá trị một hành vi](#4-mỗi-giá-trị-một-hành-vi)
5. [switch, EnumMap, EnumSet](#5-switch-enummap-enumset)
6. [Máy trạng thái: đơn hàng](#6-máy-trạng-thái-đơn-hàng)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: chương trình khách hàng thân thiết](#9-ví-dụ-tổng-hợp-chương-trình-khách-hàng-thân-thiết)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán trà sữa ghi size bằng tay lên ly: "M", "L". Nhân viên mới ghi "m". Người khác ghi "Vừa". Hôm đông khách có người ghi "size cũ". Tới quầy pha, bạn pha chế cầm cái ly ghi "XM", đứng hình.

Chủ quán làm một việc đơn giản: đặt in **ba xấp nhãn dán** S, M, L. Muốn ghi size thì **bóc nhãn mà dán**. Không có nhãn "XM" để mà bóc nhầm.

Rồi chủ quán nghĩ thêm: mỗi nhãn in luôn **dung tích** và **giá cộng thêm** ở góc dưới. Người pha nhìn nhãn là biết đổ bao nhiêu, thu ngân nhìn nhãn là biết tính tiền. Không ai phải nhớ, không cần tờ bảng giá dán tường.

- Ghi tay là dùng **`String`**: ghi gì cũng được, kể cả sai.
- Nhãn in sẵn là **`enum`**: chỉ có những giá trị đã khai báo.
- Dung tích và giá in trên nhãn là **thuộc tính của enum**.

![Ly ghi tay đủ kiểu chữ, so với ba xấp nhãn S, M, L in sẵn dung tích và giá](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/11-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Enum** | Kiểu dữ liệu với một danh sách giá trị cố định | Bộ nhãn in sẵn |
| **Constant (giá trị enum)** | Một phần tử trong danh sách: `Size.M` | Một cái nhãn |
| **`ordinal`** | Số thứ tự trong danh sách, từ 0 | Vị trí xấp nhãn trên kệ |
| **`values()`** | Mảng mọi giá trị | Cả bộ nhãn |
| **Magic string** | Chuỗi viết thẳng trong code, không ai kiểm tra | Chữ viết tay |
| **State machine** | Quy định từ trạng thái nào được sang trạng thái nào | Đèn xanh, vàng, đỏ theo đúng thứ tự |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 5 | Thay chuỗi bằng enum, dùng trong `switch` |
| **Lần hai** | 3.2, 4, 6, 9 | Gắn hành vi vào enum, làm máy trạng thái, lưu database |
| **Khi ôn phỏng vấn** | 7, 8 | Trả lời câu hỏi về bên trong enum và Singleton |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao cần enum?

```java
public class Main {
    static int extra(String size) {
        if (size.equals("L")) {
            return 10_000;
        }
        if (size.equals("M")) {
            return 5_000;
        }
        return 0;                              // S, và mọi thứ gõ sai
    }

    public static void main(String[] args) {
        System.out.println(extra("L") + " " + extra("l") + " " + extra("size lớn"));
    }
}
```

**Kết quả:**

```text
10000 0 0
```

Khách gọi ly lớn mà tính giá ly nhỏ, không ai hay biết. Đổi sang enum:

```java
enum Size { S, M, L }

public class Main {
    static int extra(Size size) {
        return switch (size) {
            case S -> 0;
            case M -> 5_000;
            case L -> 10_000;
        };
    }

    public static void main(String[] args) {
        System.out.println(extra(Size.L));
        System.out.println(extra(Size.XL));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:14: error: cannot find symbol
        System.out.println(extra(Size.XL));
                                     ^
  symbol:   variable XL
  location: class Size
```

Lỗi được bắt **trước khi chạy**. Thêm hai cái lợi: gõ `Size.` là IDE gợi ý đủ danh sách, và `switch` trả giá trị mà thiếu một trường hợp thì cũng không biên dịch được.

---

## 2. Những thứ có sẵn

```java
enum Day { MONDAY, TUESDAY, WEDNESDAY }

public class Main {
    public static void main(String[] args) {
        Day d = Day.TUESDAY;
        System.out.println(d + " " + d.name() + " " + d.ordinal());
        for (Day x : Day.values()) {
            System.out.print(x + " ");
        }
        System.out.println();
        System.out.println(Day.valueOf("MONDAY") == Day.MONDAY);          // chữ thành enum
        System.out.println(d.compareTo(Day.WEDNESDAY) < 0);               // theo thứ tự khai báo
        try {
            Day.valueOf("monday");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
TUESDAY TUESDAY 1
MONDAY TUESDAY WEDNESDAY
true
true
No enum constant Day.monday
```

- **So sánh bằng `==`** là đúng và nên dùng: mỗi giá trị chỉ có **một** đối tượng trong cả chương trình. `==` còn an toàn với `null`.
- `valueOf` phân biệt hoa thường, sai thì ném lỗi. Dữ liệu từ người dùng thì `valueOf(s.strip().toUpperCase())` trong `try`, hoặc tự viết hàm tìm.
- Đừng viết logic dựa trên `ordinal()`. Thêm một giá trị vào giữa danh sách là mọi số phía sau đổi hết.

---

## 3. Enum là một lớp

### 3.1. Thuộc tính và constructor

```java
enum Size {
    S(350, 0),
    M(500, 5_000),
    L(700, 10_000);                               // dấu chấm phẩy bắt buộc khi có phần bên dưới

    private final int ml;
    private final int extra;

    Size(int ml, int extra) {                     // luôn là private, không cần ghi
        this.ml = ml;
        this.extra = extra;
    }

    int priceOf(int basePrice) {
        return basePrice + extra;
    }

    int ml() {
        return ml;
    }
}

public class Main {
    public static void main(String[] args) {
        for (Size s : Size.values()) {
            System.out.println(s + " " + s.ml() + "ml " + s.priceOf(30_000));
        }
    }
}
```

**Kết quả:**

```text
S 350ml 30000
M 500ml 35000
L 700ml 40000
```

![Mỗi giá trị enum là một đối tượng có sẵn thuộc tính riêng, được tạo một lần khi lớp nạp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/11-constants.png)

`S(350, 0)` thật ra là một lời gọi constructor. Ba đối tượng được tạo **một lần** lúc lớp được nạp, và không ai tạo thêm được nữa. Cả hàm `extra` với `switch` ở mục 1 biến mất: thông tin nằm ngay trên cái nhãn.

Thuộc tính của enum nên luôn là `private final`. Enum dùng chung cho cả chương trình, sửa ở một nơi là đổi ở mọi nơi.

### 3.2. Tìm theo mã riêng

Đối tác gửi mã `"01"`, `"02"` chứ không gửi tên enum:

```java
import java.util.Arrays;
import java.util.Map;
import java.util.Optional;
import java.util.function.Function;
import java.util.stream.Collectors;

enum PaymentStatus {
    PENDING("01"), SUCCESS("02"), FAILED("99");

    private static final Map<String, PaymentStatus> BY_CODE = Arrays.stream(values())
            .collect(Collectors.toMap(PaymentStatus::code, Function.identity()));

    private final String code;

    PaymentStatus(String code) {
        this.code = code;
    }

    String code() {
        return code;
    }

    static Optional<PaymentStatus> fromCode(String code) {
        return Optional.ofNullable(BY_CODE.get(code));
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(PaymentStatus.fromCode("02"));
        System.out.println(PaymentStatus.fromCode("77"));
    }
}
```

**Kết quả:**

```text
Optional[SUCCESS]
Optional.empty
```

---

## 4. Mỗi giá trị một hành vi

```java
import java.util.function.IntBinaryOperator;

enum Operation {
    ADD("+") {
        @Override
        int apply(int a, int b) {
            return a + b;
        }
    },
    DIVIDE("/") {
        @Override
        int apply(int a, int b) {
            if (b == 0) {
                throw new ArithmeticException("Cannot divide by zero");
            }
            return a / b;
        }
    };

    final String symbol;

    Operation(String symbol) {
        this.symbol = symbol;
    }

    abstract int apply(int a, int b);                    // mỗi giá trị BẮT BUỘC phải tự viết
}

enum ShortOperation {                                    // gọn hơn: truyền lambda
    ADD((a, b) -> a + b), MULTIPLY((a, b) -> a * b);

    private final IntBinaryOperator op;

    ShortOperation(IntBinaryOperator op) {
        this.op = op;
    }

    int apply(int a, int b) {
        return op.applyAsInt(a, b);
    }
}

public class Main {
    public static void main(String[] args) {
        for (Operation o : Operation.values()) {
            System.out.println("12 " + o.symbol + " 4 = " + o.apply(12, 4));
        }
        System.out.println(ShortOperation.MULTIPLY.apply(12, 4));
    }
}
```

**Kết quả:**

```text
12 + 4 = 16
12 / 4 = 3
48
```

Đây là đa hình bên trong enum. Thêm phép tính mới mà quên viết `apply` thì không biên dịch được. So với `switch` rải ở nhiều nơi, cách này gom mọi thứ về **một chỗ**. Hành vi ngắn thì truyền lambda cho gọn.

Enum không kế thừa lớp nào được (nó đã ngầm kế thừa `java.lang.Enum`), nhưng **cài đặt interface** thì được.

---

## 5. switch, EnumMap, EnumSet

```java
import java.util.EnumMap;
import java.util.EnumSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

enum Size { S, M, L }

enum Role { VIEW, SELL, REFUND, ADMIN }

public class Main {
    public static void main(String[] args) {
        Map<Size, Integer> sold = new EnumMap<>(Size.class);
        for (Size s : List.of(Size.L, Size.S, Size.L)) {
            sold.merge(s, 1, Integer::sum);
        }
        System.out.println(sold);                                     // theo thứ tự khai báo

        Set<Role> cashier = EnumSet.of(Role.VIEW, Role.SELL);
        Set<Role> everything = EnumSet.allOf(Role.class);
        Set<Role> missing = EnumSet.complementOf(EnumSet.copyOf(cashier));
        System.out.println(cashier.contains(Role.REFUND) + " " + everything.size() + " " + missing);
    }
}
```

**Kết quả:**

```text
{S=1, L=2}
false 4 [REFUND, ADMIN]
```

| Cần | Dùng | Vì sao hơn bản thường |
| :--- | :--- | :--- |
| Map có khóa là enum | `EnumMap` | Bên trong là mảng đánh số theo `ordinal`, không cần băm |
| Tập hợp các enum | `EnumSet` | Bên trong là một số `long`, mỗi giá trị một [bit](../basics/04-operators.md#42-cờ-nhiều-câu-trả-lời-trong-một-số) |

![EnumSet cất bốn quyền trong bốn bit của một số long](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/11-enumset.png)

---

## 6. Máy trạng thái: đơn hàng

Đơn đã giao thì không được quay về "mới". Quy định đó nên nằm **trong enum**, không rải khắp nơi:

```java
import java.util.Set;

enum OrderStatus {
    NEW, PAID, SHIPPED, DELIVERED, CANCELLED;

    Set<OrderStatus> next() {
        return switch (this) {
            case NEW -> Set.of(PAID, CANCELLED);
            case PAID -> Set.of(SHIPPED, CANCELLED);
            case SHIPPED -> Set.of(DELIVERED);
            case DELIVERED, CANCELLED -> Set.of();
        };
    }

    boolean canMoveTo(OrderStatus target) {
        return next().contains(target);
    }

    boolean isFinal() {
        return next().isEmpty();
    }
}

public class Main {
    static OrderStatus move(OrderStatus from, OrderStatus to) {
        if (!from.canMoveTo(to)) {
            throw new IllegalStateException("Cannot go from " + from + " to " + to);
        }
        System.out.println(from + " -> " + to);
        return to;
    }

    public static void main(String[] args) {
        OrderStatus s = OrderStatus.NEW;
        s = move(s, OrderStatus.PAID);
        s = move(s, OrderStatus.SHIPPED);
        try {
            move(s, OrderStatus.CANCELLED);
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
        System.out.println(s.isFinal() + " " + OrderStatus.DELIVERED.isFinal());
    }
}
```

**Kết quả:**

```text
NEW -> PAID
PAID -> SHIPPED
Cannot go from SHIPPED to CANCELLED
false true
```

![Sơ đồ trạng thái đơn hàng: mới, đã trả tiền, đang giao, đã giao, và nhánh hủy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/11-state-machine.png)

Thêm trạng thái `RETURNED` thì `switch` báo thiếu ngay lúc biên dịch, buộc bạn phải nghĩ nó đi tới đâu.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Lưu enum vào database thế nào?

```java
// Trong entity JPA
@Enumerated(EnumType.STRING)      // lưu chữ "PAID"
private OrderStatus status;
```

Mặc định của JPA là `ORDINAL`, lưu **số thứ tự**. Hôm nay `PAID` là 1. Tháng sau có người chèn `CONFIRMED` vào trước `PAID`, thế là mọi đơn "đã trả tiền" cũ biến thành "đã xác nhận". Luôn ghi `EnumType.STRING`. Đổi tên giá trị enum thì nhớ cập nhật dữ liệu cũ trong bảng.

### 7.2. Enum là cách viết Singleton tốt nhất?

`enum Config { INSTANCE; ... }` cho một đối tượng duy nhất, an toàn với nhiều luồng, và chống sẵn được cả [reflection](../annotations-and-reflection/02-reflection.md) lẫn [serialization](../file-io/04-serialization.md). Sách *Effective Java* khuyên cách này. Trong dự án Spring thì để Spring lo, bean vốn là singleton.

### 7.3. Enum có tạo được bằng new hay reflection không?

Không. `new Size(...)` không biên dịch được. Dùng reflection thì ném `IllegalArgumentException: Cannot reflectively create enum objects`.

### 7.4. equals hay ==?

Cả hai cho cùng kết quả. `==` hơn ở hai điểm: không nổ khi biến là `null`, và so nhầm hai enum khác loại thì trình biên dịch báo lỗi ngay, còn `equals` âm thầm trả về `false`.

### 7.5. switch gặp enum null thì sao?

`NullPointerException`. Từ Java 21 viết được `case null -> ...`. Tốt hơn là đừng để `null` tới được đó.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Constructor chạy mấy lần?

```java
enum Light {
    RED, GREEN;

    Light() {
        System.out.println("created " + name());
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("start");
        Light a = Light.RED;
        Light b = Light.RED;
        System.out.println(a == b);
    }
}
```

**Kết quả:**

```text
start
created RED
created GREEN
true
```

Dùng tới `RED` thì **cả lớp** được nạp, nên mọi giá trị đều được tạo, mỗi cái đúng một lần.

### 8.2. In ra tên gì?

```java
enum Size {
    S, M;

    @Override
    public String toString() {
        return "size " + name().toLowerCase();
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Size.S + " | " + Size.S.name());
        System.out.println(Size.valueOf("S") == Size.S);
    }
}
```

**Kết quả:**

```text
size s | S
true
```

`toString` đổi được, `name` thì không. `valueOf` luôn tìm theo `name`. Cần hiển thị cho người dùng thì tạo thuộc tính `label` riêng, đừng ghi đè `toString`.

### 8.3. Thêm khóa vào EnumMap

```java
import java.util.EnumMap;
import java.util.Map;

public class Main {
    enum Day { MON, TUE, WED }

    public static void main(String[] args) {
        Map<Day, String> m = new EnumMap<>(Day.class);
        m.put(Day.WED, "c");
        m.put(Day.MON, "a");
        System.out.println(m);
        try {
            m.put(null, "x");
        } catch (NullPointerException e) {
            System.out.println("no null key");
        }
    }
}
```

**Kết quả:**

```text
{MON=a, WED=c}
no null key
```

---

## 9. Ví dụ tổng hợp: chương trình khách hàng thân thiết

Mỗi hạng thẻ có ngưỡng chi tiêu, phần trăm giảm giá, và cách tính điểm riêng.

```java
import java.util.function.IntUnaryOperator;

enum Tier {
    BRONZE("Đồng", 0, 0, total -> total / 10_000),
    SILVER("Bạc", 2_000_000, 5, total -> total / 10_000 * 2),
    GOLD("Vàng", 10_000_000, 10, total -> total / 10_000 * 3 + 50);       // thưởng thêm 50 điểm mỗi đơn

    private final String label;
    private final int threshold;
    private final int discountPercent;
    private final IntUnaryOperator points;

    Tier(String label, int threshold, int discountPercent, IntUnaryOperator points) {
        this.label = label;
        this.threshold = threshold;
        this.discountPercent = discountPercent;
        this.points = points;
    }

    static Tier of(int totalSpent) {
        Tier result = BRONZE;
        for (Tier t : values()) {                      // khai báo từ thấp tới cao
            if (totalSpent >= t.threshold) {
                result = t;
            }
        }
        return result;
    }

    int pay(int amount) {
        return amount - amount / 100 * discountPercent;
    }

    int pointsFor(int amount) {
        return points.applyAsInt(amount);
    }

    String label() {
        return label;
    }
}

public class Main {
    public static void main(String[] args) {
        int order = 500_000;
        for (int spent : new int[]{0, 3_500_000, 12_000_000}) {
            Tier t = Tier.of(spent);
            System.out.println(t.label() + ": trả " + t.pay(order) + ", được " + t.pointsFor(order) + " điểm");
        }
    }
}
```

**Kết quả:**

```text
Đồng: trả 500000, được 50 điểm
Bạc: trả 475000, được 100 điểm
Vàng: trả 450000, được 200 điểm
```

Thêm hạng Kim Cương là **thêm một dòng**. Không sửa `if` nào, không đi tìm `switch` ở mười file khác.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Dùng `String` hay `int` cho trạng thái | Gõ sai không ai báo. Dùng enum |
| 2 | Lưu database bằng `ORDINAL` | Chèn thêm giá trị là hỏng dữ liệu cũ. `EnumType.STRING` |
| 3 | `valueOf` với dữ liệu người dùng mà không bắt lỗi | `IllegalArgumentException`, API trả lỗi 500 |
| 4 | Viết logic theo `ordinal()` | Đổi thứ tự khai báo là sai. Dùng thuộc tính riêng |
| 5 | Thuộc tính enum không `final` | Trạng thái toàn cục, ai cũng sửa được |
| 6 | Ghi đè `toString` rồi lưu kết quả vào database | `valueOf` không đọc lại được. Dùng `name()` |
| 7 | `switch` theo enum lặp ở nhiều nơi | Đưa hành vi vào trong enum |
| 8 | Dùng enum cho thứ hay thay đổi: danh mục sản phẩm, tỉnh thành | Mỗi lần thêm phải sửa code. Đưa vào bảng database |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Enum: **danh sách giá trị cố định**, gõ sai là lỗi biên dịch.
> - Mỗi giá trị là **một đối tượng duy nhất**: so bằng `==`.
> - Có sẵn `name()`, `ordinal()`, `values()`, `valueOf()`.
> - Có thể có thuộc tính, constructor, phương thức, kể cả phương thức `abstract`.
> - `EnumMap`, `EnumSet` nhanh và gọn.
> - Lưu database bằng **`EnumType.STRING`**.
> - Danh sách hay thay đổi thì để trong database, đừng dùng enum.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Hành tinh

Viết enum `Planet` với `EARTH(9.8)` và `MOON(1.6)` là gia tốc trọng trường. Phương thức `weightOf(double massKg)` trả về trọng lượng.

**Kết quả cần in ra** cho người nặng 60 kg:

```text
EARTH 588.0 N
MOON 96.0 N
```

<details>
<summary><b>Gợi ý</b></summary>

Trọng lượng bằng khối lượng nhân gia tốc. In bằng `printf("%s %.1f N%n", ...)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    enum Planet {
        EARTH(9.8), MOON(1.6);

        private final double gravity;

        Planet(double gravity) {
            this.gravity = gravity;
        }

        double weightOf(double massKg) {
            return massKg * gravity;
        }
    }

    public static void main(String[] args) {
        for (Planet p : Planet.values()) {
            System.out.printf("%s %.1f N%n", p, p.weightOf(60));
        }
    }
}
```

</details>

### 12.2. Vừa: Đọc an toàn

Viết `static Optional<Size> parse(String text)` nhận `" m "`, `"L"`, `null`, `"XXL"`, không bao giờ ném lỗi.

**Kết quả cần in ra:**

```text
Optional[M]
Optional[L]
Optional.empty
Optional.empty
```

<details>
<summary><b>Gợi ý</b></summary>

Duyệt `values()`, so `name().equalsIgnoreCase(text.strip())`. Xử lý `null` trước.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Arrays;
import java.util.Optional;

public class Main {
    enum Size { S, M, L }

    static Optional<Size> parse(String text) {
        if (text == null) {
            return Optional.empty();
        }
        return Arrays.stream(Size.values())
                .filter(s -> s.name().equalsIgnoreCase(text.strip()))
                .findFirst();
    }

    public static void main(String[] args) {
        for (String t : new String[]{" m ", "L", null, "XXL"}) {
            System.out.println(parse(t));
        }
    }
}
```

Trả về `Optional` thì người gọi tự quyết định: báo lỗi 400, hay dùng size mặc định.

</details>

### 12.3. Khó: Đèn giao thông

Viết enum `Light` với thời gian sáng `RED(30)`, `GREEN(25)`, `YELLOW(5)`, và phương thức `next()`. Rồi viết `at(int second)` cho biết giây thứ mấy (tính từ lúc bắt đầu đèn đỏ) đang là đèn gì, lặp lại mãi.

**Kết quả cần in ra** cho giây 0, 29, 30, 57, 60, 125:

```text
0 RED
29 RED
30 GREEN
57 YELLOW
60 RED
125 RED
```

<details>
<summary><b>Gợi ý</b></summary>

Một chu kỳ dài 60 giây: `second % 60`. Rồi trừ dần thời gian của từng đèn tới khi rơi vào đèn nào.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    enum Light {
        RED(30), GREEN(25), YELLOW(5);

        private final int seconds;

        Light(int seconds) {
            this.seconds = seconds;
        }

        Light next() {
            return switch (this) {
                case RED -> GREEN;
                case GREEN -> YELLOW;
                case YELLOW -> RED;
            };
        }

        static Light at(int second) {
            int cycle = 0;
            for (Light l : values()) {
                cycle += l.seconds;
            }
            int left = second % cycle;
            Light current = RED;
            while (left >= current.seconds) {
                left -= current.seconds;
                current = current.next();
            }
            return current;
        }
    }

    public static void main(String[] args) {
        for (int s : new int[]{0, 29, 30, 57, 60, 125}) {
            System.out.println(s + " " + Light.at(s));
        }
    }
}
```

`next()` viết bằng `switch` rõ ràng hơn mẹo `values()[(ordinal() + 1) % 3]`, và không sai khi ai đó đổi thứ tự khai báo.

</details>

---

## 13. Câu hỏi ôn tập

### Cơ bản

<details>
<summary><b>Câu 1:</b> Enum dùng khi nào?</summary>

Khi một biến chỉ được nhận một trong vài giá trị cố định đã biết trước: trạng thái, size, thứ trong tuần, vai trò.

</details>

<details>
<summary><b>Câu 2:</b> Enum hơn hằng số <code>String</code> ở điểm nào?</summary>

Gõ sai là lỗi biên dịch, IDE gợi ý được, và `switch` kiểm tra đủ trường hợp. Với `String` thì `"PIAD"` vẫn chạy.

</details>

<details>
<summary><b>Câu 3:</b> So sánh hai giá trị enum bằng gì?</summary>

`==`. Mỗi giá trị chỉ có một đối tượng. `==` còn an toàn khi biến là `null`.

</details>

<details>
<summary><b>Câu 4:</b> <code>values()</code> trả về gì?</summary>

Mảng mọi giá trị theo thứ tự khai báo. Mỗi lần gọi là một mảng mới, nên sửa mảng đó không ảnh hưởng enum.

</details>

<details>
<summary><b>Câu 5:</b> <code>valueOf("paid")</code> với giá trị <code>PAID</code> thì sao?</summary>

Ném `IllegalArgumentException`, vì phân biệt hoa thường.

</details>

<details>
<summary><b>Câu 6:</b> <code>name()</code> và <code>toString()</code> khác nhau thế nào?</summary>

`name()` luôn là tên khai báo, không ghi đè được. `toString()` mặc định giống `name()` nhưng ghi đè được.

</details>

<details>
<summary><b>Câu 7:</b> <code>ordinal()</code> là gì, vì sao nên tránh dùng?</summary>

Số thứ tự từ 0. Thêm hay đổi chỗ giá trị là số đổi theo, logic và dữ liệu cũ sai hết.

</details>

### Enum là một lớp

<details>
<summary><b>Câu 8:</b> Constructor của enum có mức truy cập gì?</summary>

Luôn là `private`, dù có ghi hay không. Không ai tạo thêm giá trị từ bên ngoài được.

</details>

<details>
<summary><b>Câu 9:</b> Constructor của enum chạy mấy lần?</summary>

Mỗi giá trị một lần, tất cả cùng lúc lớp được nạp.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao thuộc tính của enum nên là <code>final</code>?</summary>

Giá trị enum dùng chung cho cả chương trình. Sửa thuộc tính ở một nơi là đổi ở mọi nơi.

</details>

<details>
<summary><b>Câu 11:</b> Mỗi giá trị enum có hành vi khác nhau thì viết thế nào?</summary>

Khai báo phương thức `abstract` rồi mỗi giá trị tự cài đặt, hoặc truyền lambda vào constructor.

</details>

<details>
<summary><b>Câu 12:</b> Enum có kế thừa lớp khác được không?</summary>

Không, vì đã ngầm kế thừa `java.lang.Enum`. Nhưng cài đặt interface thì được.

</details>

<details>
<summary><b>Câu 13:</b> Ai kế thừa được enum?</summary>

Không ai. Riêng các giá trị có thân riêng thì trình biên dịch tự tạo lớp con cho chúng.

</details>

<details>
<summary><b>Câu 14:</b> Tìm enum theo mã riêng như <code>"02"</code> thế nào?</summary>

Tạo `Map` tĩnh từ mã sang giá trị, dựng một lần từ `values()`, rồi tra bằng `fromCode`.

</details>

### Công cụ

<details>
<summary><b>Câu 15:</b> <code>EnumMap</code> khác <code>HashMap</code> thế nào?</summary>

Khóa phải là enum, bên trong là mảng theo `ordinal` nên nhanh và gọn hơn, duyệt theo thứ tự khai báo.

</details>

<details>
<summary><b>Câu 16:</b> <code>EnumSet</code> lưu dữ liệu ra sao?</summary>

Dùng các bit của một số `long`, mỗi giá trị một bit (trên 64 giá trị thì dùng mảng `long`).

</details>

<details>
<summary><b>Câu 17:</b> <code>switch</code> trả giá trị với enum mà thiếu một trường hợp thì sao?</summary>

Không biên dịch được. Đây là cách máy nhắc bạn khi có người thêm giá trị mới.

</details>

<details>
<summary><b>Câu 18:</b> Có nên thêm <code>default</code> vào <code>switch</code> theo enum không?</summary>

Thường là không. Có `default` thì thêm giá trị mới sẽ không được báo thiếu.

</details>

<details>
<summary><b>Câu 19:</b> <code>switch</code> với biến enum đang <code>null</code> thì sao?</summary>

`NullPointerException`. Từ Java 21 có thể viết `case null`.

</details>

### Dự án thật

<details>
<summary><b>Câu 20:</b> Lưu enum vào database nên dùng <code>STRING</code> hay <code>ORDINAL</code>?</summary>

`STRING`. `ORDINAL` lưu số thứ tự, chèn thêm giá trị vào giữa là dữ liệu cũ mang nghĩa khác.

</details>

<details>
<summary><b>Câu 21:</b> Mặc định của JPA khi không ghi <code>@Enumerated</code> là gì?</summary>

`ORDINAL`. Vì vậy phải nhớ ghi `@Enumerated(EnumType.STRING)`.

</details>

<details>
<summary><b>Câu 22:</b> Đổi tên một giá trị enum đã lưu <code>STRING</code> thì phải làm gì thêm?</summary>

Cập nhật dữ liệu cũ trong bảng bằng `UPDATE`, nếu không thì đọc lên sẽ lỗi.

</details>

<details>
<summary><b>Câu 23:</b> Máy trạng thái là gì?</summary>

Quy định từ trạng thái nào được chuyển sang trạng thái nào. Đặt trong enum thì mọi nơi dùng chung một luật.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao nên đặt <code>canMoveTo</code> trong enum thay vì trong service?</summary>

Luật ở một chỗ, không service nào quên kiểm tra hoặc kiểm tra khác nhau.

</details>

<details>
<summary><b>Câu 25:</b> Danh sách tỉnh thành có nên là enum không?</summary>

Không nên. Nó thay đổi theo thời gian, để trong bảng database thì sửa được mà không cần triển khai lại.

</details>

<details>
<summary><b>Câu 26:</b> Hiển thị tên tiếng Việt cho enum thì làm sao?</summary>

Thêm thuộc tính `label`. Đừng đặt tên giá trị bằng tiếng Việt có dấu, cũng đừng ghi đè `toString`.

</details>

### Nâng cao

<details>
<summary><b>Câu 27:</b> Vì sao enum là cách viết Singleton tốt?</summary>

JVM bảo đảm chỉ có một đối tượng, an toàn với nhiều luồng, và không bị reflection hay serialization tạo thêm bản nữa.

</details>

<details>
<summary><b>Câu 28:</b> Tạo giá trị enum bằng reflection được không?</summary>

Không, ném `IllegalArgumentException`.

</details>

<details>
<summary><b>Câu 29:</b> <code>==</code> hơn <code>equals</code> ở điểm nào khi so enum?</summary>

Không lỗi khi `null`, và so hai enum khác loại thì trình biên dịch chặn lại.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao có dấu <code>;</code> sau giá trị cuối cùng?</summary>

Để ngăn danh sách giá trị với phần thuộc tính và phương thức. Enum chỉ có danh sách thì không cần.

</details>

---

| [« Bài 10: Lớp lồng nhau](./10-nested-classes.md) | [Về đầu trang](#bài-11-enum) | [Bài 12: Record »](./12-record.md) |
| :--- | :---: | ---: |
