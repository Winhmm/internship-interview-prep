# Bài 13: Sealed class và Pattern Matching

> **Java Core · OOP · Bài 13/15**
>
> Thanh toán chỉ có ba cách: tiền mặt, thẻ, ví điện tử. Làm sao nói cho trình biên dịch biết "chỉ ba, không hơn"? Bằng `sealed`. Và khi nó đã biết, nó trả ơn bạn: `switch` thiếu một trường hợp là không biên dịch được, và mỗi nhánh tự lấy dữ liệu ra cho bạn, không cần ép kiểu. Hai tính năng này sinh ra để đi cùng nhau, và đi cùng [record](./12-record.md).

**Sau bài này bạn sẽ nắm được:**

- [x] Khai báo `sealed`, `permits`, `non-sealed` và biết khi nào cần
- [x] Dùng `instanceof` có mẫu, và hiểu biến mẫu sống ở đâu
- [x] Viết `switch` theo kiểu, có điều kiện `when`, tách record nhiều tầng
- [x] Mô hình hóa "một trong các trường hợp" thay cho `null` và cờ `boolean`
- [x] Chọn giữa đa hình và `switch` theo kiểu

**Bản đồ bài học:**

```mermaid
mindmap
  root((Sealed và mẫu))
    sealed
      permits
      final, sealed, non-sealed
      Biết hết các con
    instanceof
      Kiểm tra và ép kiểu một lần
      Phạm vi của biến
    switch
      Theo kiểu
      when
      Tách record
      Đủ trường hợp
    Mô hình
      Hoặc cái này hoặc cái kia
      Kết quả hoặc lỗi
    So với đa hình
      Thêm loại mới
      Thêm thao tác mới
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **thực đơn đóng khung**: quán chỉ bán đúng ba món ghi trong khung. Bếp chuẩn bị đủ cho ba món là yên tâm, không sợ khách gọi món lạ.
> 2. Khi dạy, viết `switch` đủ ba loại, chạy được. Rồi thêm loại thứ tư vào `permits`, bấm biên dịch. Cả lớp thấy máy chỉ đúng chỗ phải sửa.
> 3. Học theo thứ tự: `instanceof` trước, `switch` sau, `sealed` cuối cùng.

> [!NOTE]
> **Kiến thức cần có trước:** [Kế thừa](./03-inheritance.md), [Đa hình](./06-polymorphism.md), [Record](./12-record.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. `switch` theo kiểu cần Java 21, `sealed` cần Java 17.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [instanceof có mẫu](#1-instanceof-có-mẫu)
2. [switch theo kiểu](#2-switch-theo-kiểu)
3. [sealed: khóa danh sách](#3-sealed-khóa-danh-sách)
4. [Mô hình "hoặc cái này, hoặc cái kia"](#4-mô-hình-hoặc-cái-này-hoặc-cái-kia)
5. [Đa hình hay switch theo kiểu?](#5-đa-hình-hay-switch-theo-kiểu)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Kết hợp với generics](#8-kết-hợp-với-generics)
9. [Ví dụ tổng hợp: đọc file đơn hàng](#9-ví-dụ-tổng-hợp-đọc-file-đơn-hàng)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán cơm chị Bảy treo tấm bảng: "MÓN NÀO CŨNG CÓ". Khách gọi đủ thứ, bếp cứ chạy theo. Phụ bếp hỏi: *"Em chuẩn bị mấy loại dĩa?"* Không ai trả lời được.

Chị Bảy đổi sang **thực đơn đóng khung kính**: *cơm tấm, phở, bún chả*. Không thêm, không bớt nếu chị không tự tay mở khung. Từ đó:

- Phụ bếp chuẩn bị đúng **ba** loại dĩa, chắc chắn đủ.
- Có tờ hướng dẫn: "cơm tấm thì dĩa dẹt, phở thì tô, bún chả thì mẹt". Đọc món nào biết ngay làm gì, **và biết luôn cần lấy gì ra** (phở thì lấy bánh phở và nước, cơm thì lấy sườn).
- Hôm chị thêm món thứ tư vào khung, tờ hướng dẫn thiếu một dòng, phụ bếp **thấy ngay** và hỏi lại trước khi mở cửa.

Đối chiếu sang Java:

- Khung kính là **`sealed`**, danh sách món là **`permits`**.
- Tờ hướng dẫn là **`switch` theo kiểu**.
- "Phở thì lấy bánh phở và nước ra" là **tách record** (record pattern).
- Thấy thiếu dòng trước giờ mở cửa là **lỗi biên dịch vì chưa đủ trường hợp**.

![Thực đơn đóng khung ba món và tờ hướng dẫn có đủ ba dòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/13-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`sealed`** | Chỉ cho phép một danh sách lớp cố định kế thừa | Thực đơn đóng khung |
| **`permits`** | Danh sách được phép đó | Tên các món trong khung |
| **`non-sealed`** | Mở lại cho ai cũng kế thừa được | "Món đặc biệt trong ngày" |
| **Pattern (mẫu)** | Vừa hỏi "có phải loại này không" vừa lấy dữ liệu ra | Nhìn món, lấy đúng nguyên liệu |
| **Guard (`when`)** | Điều kiện thêm sau mẫu | "Phở, **và** khách ăn chay" |
| **Exhaustive** | Đã xử lý đủ mọi trường hợp | Tờ hướng dẫn không thiếu món |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1 | Dùng `instanceof` và `switch` theo kiểu |
| **Lần hai** | 3.2, 3.3, 4, 5, 9 | Mô hình hóa nghiệp vụ bằng sealed interface và record |
| **Khi ôn phỏng vấn** | 6, 7, 8 | Trả lời câu so sánh với đa hình, Visitor |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. instanceof có mẫu

```java
public class Main {
    static String old(Object o) {
        if (o instanceof String) {
            String s = (String) o;                      // hỏi rồi, vẫn phải ép kiểu
            return "text of length " + s.length();
        }
        return "something else";
    }

    static String modern(Object o) {
        if (o instanceof String s && !s.isBlank()) {    // hỏi, ép, đặt tên: một lần
            return "text of length " + s.length();
        }
        return "something else";
    }

    static String early(Object o) {
        if (!(o instanceof String s)) {
            return "something else";
        }
        return "text of length " + s.length();          // s dùng được ở ĐÂY
    }

    public static void main(String[] args) {
        System.out.println(old("tea") + ", " + modern("tea") + ", " + modern("  ") + ", " + early("tea"));
    }
}
```

**Kết quả:**

```text
text of length 3, text of length 3, something else, text of length 3
```

Biến `s` chỉ tồn tại ở **nơi chắc chắn nó là `String`**. Trong `early`, chưa `return` thì tức là đã qua cửa kiểm tra, nên `s` dùng được cho tới cuối phương thức. Còn `o instanceof String s || s.isBlank()` thì không biên dịch được: vế phải chạy khi `o` **không** phải `String`.

Dạng này rất gọn khi viết `equals`: `return o instanceof Item i && i.id == id;`. Với `null`, `instanceof` luôn là `false`.

---

## 2. switch theo kiểu

```java
import java.util.Arrays;
import java.util.List;

public class Main {
    static String describe(Object o) {
        return switch (o) {
            case null -> "nothing";
            case Integer n when n < 0 -> "negative " + n;
            case Integer n -> "number " + n;
            case String s -> "text '" + s + "'";
            case int[] a -> "array of " + a.length;
            case List<?> list -> "list of " + list.size();
            default -> o.getClass().getSimpleName();
        };
    }

    public static void main(String[] args) {
        for (Object o : Arrays.asList(5, -5, "tea", new int[3], List.of(1, 2), 2.5, null)) {
            System.out.println(describe(o));
        }
    }
}
```

**Kết quả:**

```text
number 5
negative -5
text 'tea'
array of 3
list of 2
Double
nothing
```

Ba luật:

1. Xét **từ trên xuống**, trúng nhánh nào dừng ở nhánh đó.
2. Nhánh **hẹp phải đứng trước** nhánh rộng. Đặt `case Integer n` trước `case Integer n when n < 0` thì nhánh sau không bao giờ tới lượt, và trình biên dịch báo lỗi "dominated".
3. Phải **đủ mọi trường hợp**. Với `Object` thì cần `default`.

Không viết `case null` mà gặp `null` thì vẫn là `NullPointerException` như xưa.

---

## 3. sealed: khóa danh sách

### 3.1. Khai báo

```java
sealed interface Payment permits Cash, Card, Wallet {
}

record Cash(int amount) implements Payment {
}

record Card(String number, int amount) implements Payment {
}

record Wallet(String phone, int amount) implements Payment {
}

public class Main {
    static String receipt(Payment p) {
        return switch (p) {                              // không cần default!
            case Cash c -> "cash " + c.amount();
            case Card c -> "card ending " + c.number().substring(c.number().length() - 4);
            case Wallet w -> "wallet " + w.phone();
        };
    }

    public static void main(String[] args) {
        System.out.println(receipt(new Cash(50_000)));
        System.out.println(receipt(new Card("9704123456789999", 50_000)));
    }
}
```

**Kết quả:**

```text
cash 50000
card ending 9999
```

![Sealed interface Payment chỉ cho ba record bên trong khung, lớp thứ tư ở ngoài bị chặn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/13-sealed.png)

Lớp con của một kiểu `sealed` phải chọn một trong ba:

| Từ khóa | Nghĩa |
| :--- | :--- |
| `final` (record thì tự có) | Dừng ở đây, không ai kế thừa nữa |
| `sealed` | Lại có danh sách riêng của nó |
| `non-sealed` | Mở cửa lại, ai kế thừa cũng được |

Các lớp nằm **cùng một file** thì bỏ được phần `permits`, trình biên dịch tự nhìn. Khác file thì phải cùng package (hoặc cùng module).

### 3.2. Phần thưởng: máy nhắc khi thiếu

Thêm cách thanh toán mới mà quên sửa `receipt`:

```java
sealed interface Payment {
}

record Cash(int amount) implements Payment {
}

record Transfer(String bank, int amount) implements Payment {
}

public class Main {
    static String receipt(Payment p) {
        return switch (p) {
            case Cash c -> "cash " + c.amount();
        };
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:12: error: the switch expression does not cover all possible input values
        return switch (p) {
               ^
```

Dự án có hai mươi `switch` như vậy thì máy chỉ ra đủ hai mươi chỗ. Vì thế **đừng viết `default`** cho kiểu `sealed`: có `default` là bạn tự tắt chuông báo.

### 3.3. Tách record ngay trong case

```java
import java.util.List;

public class Main {
    record Address(String city, String street) {
    }

    record Customer(String name, Address address) {
    }

    sealed interface Delivery {
    }

    record Pickup(String shop) implements Delivery {
    }

    record Ship(Customer to, int weight) implements Delivery {
    }

    static int fee(Delivery d) {
        return switch (d) {
            case Pickup(var shop) -> 0;
            case Ship(Customer(var name, Address(var city, var street)), var w) when city.equals("HCM") && w <= 5 -> 15_000;
            case Ship(var to, var w) when w > 20 -> 100_000;
            case Ship s -> 40_000;
        };
    }

    public static void main(String[] args) {
        Customer an = new Customer("An", new Address("HCM", "Hoa Sua"));
        Customer binh = new Customer("Binh", new Address("Hue", "Le Loi"));
        for (Delivery d : List.of(new Pickup("Q1"), new Ship(an, 2), new Ship(binh, 2), new Ship(an, 30))) {
            System.out.println(fee(d));
        }
    }
}
```

**Kết quả:**

```text
0
15000
40000
100000
```

![Mẫu lồng nhau mở từng lớp hộp Ship, Customer, Address để lấy city ra ngay](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/13-record-pattern.png)

Một dòng `case` thay cho ba lần gọi `s.to().address().city()` và hai lần kiểm tra. Đừng mở sâu quá hai tầng, đọc sẽ mệt.

---

## 4. Mô hình "hoặc cái này, hoặc cái kia"

Lớp kết quả viết theo kiểu quen tay:

```java
class PaymentResult {
    boolean success;
    String transactionId;     // chỉ có khi thành công
    String errorCode;         // chỉ có khi thất bại
    Integer retryAfter;       // chỉ có khi máy bận
}
```

Bốn trường, mười sáu tổ hợp có hoặc không, mà chỉ **ba** tổ hợp có nghĩa. Người đọc phải đoán, người dùng phải kiểm tra `null`. Viết lại:

```java
sealed interface PaymentResult {
    record Success(String transactionId) implements PaymentResult {
    }

    record Declined(String reason) implements PaymentResult {
    }

    record Busy(int retryAfterSeconds) implements PaymentResult {
    }
}

public class Main {
    static PaymentResult charge(int amount) {
        if (amount > 1_000_000) {
            return new PaymentResult.Declined("over the limit");
        }
        return amount % 2 == 0 ? new PaymentResult.Success("TX" + amount) : new PaymentResult.Busy(30);
    }

    public static void main(String[] args) {
        for (int amount : new int[]{500, 501, 2_000_000}) {
            String message = switch (charge(amount)) {
                case PaymentResult.Success(var id) -> "Paid, code " + id;
                case PaymentResult.Declined(var reason) -> "Declined: " + reason;
                case PaymentResult.Busy(var s) -> "Try again in " + s + "s";
            };
            System.out.println(message);
        }
    }
}
```

**Kết quả:**

```text
Paid, code TX500
Try again in 30s
Declined: over the limit
```

Mã giao dịch chỉ tồn tại trong `Success`. **Trạng thái sai không viết ra được.** Đây là ý tưởng đáng giá nhất của cả bài, trong sách gọi là *algebraic data types*.

---

## 5. Đa hình hay switch theo kiểu?

Cùng một bài toán, hai cách đặt code:

| | Đa hình | `sealed` + `switch` |
| :--- | :--- | :--- |
| Code nằm ở | Trong từng lớp con | Trong một phương thức bên ngoài |
| Thêm **loại** mới | Dễ: viết thêm một lớp | Phải sửa mọi `switch` (máy chỉ chỗ) |
| Thêm **thao tác** mới | Phải sửa mọi lớp con | Dễ: viết thêm một phương thức |
| Ai được thêm loại mới | Bất cứ ai | Chỉ người giữ `sealed` |
| Hợp với | Plugin, chiến lược, thứ còn mở rộng | Dữ liệu có số loại cố định: kết quả, sự kiện, cú pháp |

![Thêm loại mới thì đa hình dễ, thêm thao tác mới thì switch dễ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/13-choose.png)

Hỏi: *thứ gì hay thêm hơn, **loại** hay **thao tác**?* Hình học trong phần mềm vẽ: loại hình cố định, thao tác thêm liên tục (tính diện tích, xuất SVG, xoay...), hợp với `switch`. Cổng thanh toán: cứ vài tháng thêm một nhà cung cấp, hợp với đa hình. So thêm ở [Đa hình mục 7](./06-polymorphism.md#7-đa-hình-hay-switch).

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. sealed khác final thế nào?

`final`: **không ai** kế thừa. `sealed`: **vài người có tên** được kế thừa. Không ghi gì: **ai cũng** được.

### 6.2. Thêm lớp mới mà không biên dịch lại switch cũ thì sao?

Lúc chạy, `switch` gặp loại không có trong danh sách thì ném `MatchException`. Chỉ xảy ra khi build từng phần. Build lại cả dự án là thấy lỗi biên dịch.

### 6.3. Có thay được mẫu thiết kế Visitor không?

Hầu như có. Visitor sinh ra để thêm thao tác mà không sửa lớp con, đúng việc của `sealed` và `switch`, nhưng dài và khó hiểu hơn nhiều. Code mới thì dùng `sealed`. Gặp Visitor trong thư viện cũ thì biết nó đang giải bài toán này.

### 6.4. Enum hay sealed?

Các trường hợp **không mang dữ liệu riêng**, hoặc mang cùng một loại dữ liệu: [enum](./11-enum.md). Mỗi trường hợp mang dữ liệu **khác nhau**: `sealed` với record.

### 6.5. Jackson, JPA có hiểu sealed không?

Jackson cần biết JSON ứng với loại nào, thường bằng `@JsonTypeInfo` và một trường `type`. Từ Jackson 3, nó tự nhận danh sách lớp con từ `permits`. JPA thì dùng chiến lược kế thừa riêng, ít khi đi với `sealed`.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Thứ tự nhánh

```java
public class Main {
    static String f(Object o) {
        return switch (o) {
            case CharSequence cs when cs.length() > 3 -> "long";
            case String s -> "string";
            case CharSequence cs -> "chars";
            default -> "other";
        };
    }

    public static void main(String[] args) {
        System.out.println(f("abcd") + " " + f("ab") + " " + f(new StringBuilder("ab")) + " " + f('a'));
    }
}
```

**Kết quả:**

```text
long string chars other
```

`"abcd"` vừa là `CharSequence` vừa là `String`, trúng nhánh đầu nên dừng ở đó. `'a'` là `Character`, không phải `CharSequence`.

### 7.2. Biến mẫu sống ở đâu?

```java
public class Main {
    static int len(Object o) {
        if (!(o instanceof String s) || s.isEmpty()) {
            return -1;
        }
        return s.length();
    }

    public static void main(String[] args) {
        System.out.println(len(5) + " " + len("") + " " + len("tea"));
    }
}
```

**Kết quả:**

```text
-1 -1 3
```

Vế phải của `||` chỉ chạy khi vế trái sai, tức là khi `o` **đúng là** `String`, nên `s` dùng được ở đó.

### 7.3. null rơi vào đâu?

```java
public class Main {
    sealed interface Shape {
    }

    record Circle(int r) implements Shape {
    }

    static String name(Shape s) {
        return switch (s) {
            case Circle c -> "circle";
        };
    }

    public static void main(String[] args) {
        System.out.println(name(new Circle(1)));
        try {
            name(null);
        } catch (NullPointerException e) {
            System.out.println("null is not a circle");
        }
    }
}
```

**Kết quả:**

```text
circle
null is not a circle
```

"Đủ mọi trường hợp" không gồm `null`. Muốn xử lý thì viết `case null`.

---

## 8. Kết hợp với generics

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.util.function.Function;

sealed interface Result<T> {
    record Ok<T>(T value) implements Result<T> {
    }

    record Err<T>(String message) implements Result<T> {
    }

    default <R> Result<R> map(Function<T, R> f) {
        return switch (this) {
            case Ok<T>(var v) -> new Ok<>(f.apply(v));
            case Err<T>(var m) -> new Err<>(m);
        };
    }

    default T orElse(T other) {
        return this instanceof Ok<T>(var v) ? v : other;
    }
}

public class Main {
    static Result<Integer> parse(String s) {
        try {
            return new Result.Ok<>(Integer.parseInt(s));
        } catch (NumberFormatException e) {
            return new Result.Err<>("not a number: " + s);
        }
    }

    public static void main(String[] args) {
        System.out.println(parse("20").map(n -> n * 2));
        System.out.println(parse("abc").map(n -> n * 2));
        System.out.println(parse("abc").orElse(0));
    }
}
```

**Kết quả:**

```text
Ok[value=40]
Err[message=not a number: abc]
0
```

Giống [Optional](../lambda-and-streams/08-optional.md) nhưng khi không có giá trị thì còn biết **vì sao**. Trong dự án Spring, phần lớn trường hợp dùng exception là hợp lý hơn. `Result` hợp với việc xử lý hàng loạt, nơi một dòng lỗi không nên làm hỏng cả lô.

---

## 9. Ví dụ tổng hợp: đọc file đơn hàng

Mỗi dòng của file có thể là đơn hàng, ghi chú, dòng trống hoặc dòng hỏng. Mỗi loại mang dữ liệu khác nhau.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    sealed interface Row {
        record Order(String item, int quantity) implements Row {
        }

        record Comment(String text) implements Row {
        }

        record Blank() implements Row {
        }

        record Broken(int lineNumber, String raw, String why) implements Row {
        }
    }

    static Row parse(int number, String raw) {
        String line = raw.strip();
        if (line.isEmpty()) {
            return new Row.Blank();
        }
        if (line.startsWith("#")) {
            return new Row.Comment(line.substring(1).strip());
        }
        String[] parts = line.split(",");
        if (parts.length != 2) {
            return new Row.Broken(number, raw, "expected 2 columns, got " + parts.length);
        }
        try {
            return new Row.Order(parts[0].strip(), Integer.parseInt(parts[1].strip()));
        } catch (NumberFormatException e) {
            return new Row.Broken(number, raw, "bad quantity");
        }
    }

    public static void main(String[] args) {
        String file = """
                # morning orders
                tea, 3

                cake, two
                milk, 5
                just a line""";
        int items = 0;
        List<String> problems = new ArrayList<>();
        int number = 0;
        for (String raw : file.split("\n")) {
            switch (parse(++number, raw)) {
                case Row.Order(var item, var q) when q > 4 -> {
                    items += q;
                    System.out.println("big order: " + item);
                }
                case Row.Order(var item, var q) -> items += q;
                case Row.Comment c -> System.out.println("note: " + c.text());
                case Row.Blank b -> { }
                case Row.Broken(var n, var text, var why) -> problems.add("line " + n + ": " + why + " [" + text + "]");
            }
        }
        System.out.println("total items " + items);
        problems.forEach(System.out::println);
    }
}
```

**Kết quả:**

```text
note: morning orders
big order: milk
total items 8
line 4: bad quantity [cake, two]
line 6: expected 2 columns, got 1 [just a line]
```

Phần **đọc** (`parse`) không biết gì về việc cộng tiền hay in lỗi. Phần **xử lý** không biết gì về dấu phẩy. Ở giữa là `Row`, nói rõ có bốn khả năng, không hơn.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Viết `default` cho `switch` trên kiểu `sealed` | Thêm loại mới không ai nhắc. Bỏ `default` |
| 2 | Đặt nhánh rộng trước nhánh hẹp | Lỗi "this case label is dominated". Đảo lại |
| 3 | Lớp con quên `final`, `sealed` hoặc `non-sealed` | Không biên dịch. Dùng record cho gọn |
| 4 | Lớp con ở package khác | Không được, trừ khi dùng module |
| 5 | Quên rằng `null` vẫn làm `switch` nổ | Thêm `case null` hoặc chặn từ trước |
| 6 | Dùng `sealed` cho thứ bên thứ ba cần mở rộng | Họ không thêm được. Dùng interface thường |
| 7 | Mẫu lồng ba bốn tầng | Khó đọc. Tách ra phương thức nhỏ |
| 8 | Thay toàn bộ đa hình bằng `switch` | Mất lợi thế thêm loại mới. Xem bảng ở mục 5 |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - `o instanceof String s`: kiểm tra và ép kiểu trong một bước.
> - `switch` theo kiểu: xét từ trên xuống, hẹp trước rộng sau, thêm điều kiện bằng `when`.
> - `case Point(int x, int y)`: tách record, lồng nhiều tầng được.
> - **`sealed ... permits`**: danh sách lớp con cố định. Lớp con phải `final`, `sealed` hoặc `non-sealed`.
> - `sealed` và không `default`: thêm loại mới là máy chỉ ra mọi chỗ cần sửa.
> - Mỗi trường hợp mang dữ liệu khác nhau thì dùng `sealed` và record, thay cho cờ và `null`.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Diện tích

`sealed interface Shape` gồm `Circle(double r)`, `Rect(double w, double h)`, `Square(double side)`. Viết `area(Shape)` bằng `switch`.

**Kết quả cần in ra** cho hình tròn 1, chữ nhật 2x3, vuông 4:

```text
3.14
6.00
16.00
```

<details>
<summary><b>Gợi ý</b></summary>

`case Rect(var w, var h) -> w * h;`. Không viết `default`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;

public class Main {
    sealed interface Shape {
    }

    record Circle(double r) implements Shape {
    }

    record Rect(double w, double h) implements Shape {
    }

    record Square(double side) implements Shape {
    }

    static double area(Shape s) {
        return switch (s) {
            case Circle(var r) -> Math.PI * r * r;
            case Rect(var w, var h) -> w * h;
            case Square(var a) -> a * a;
        };
    }

    public static void main(String[] args) {
        for (Shape s : List.of(new Circle(1), new Rect(2, 3), new Square(4))) {
            System.out.printf("%.2f%n", area(s));
        }
    }
}
```

</details>

### 12.2. Vừa: Thông báo

`Notification` gồm `Email(String to, String subject)`, `Sms(String phone, String text)`, `Push(String device)`. Viết `cost`: email miễn phí, SMS 300 đồng cho mỗi 160 ký tự (làm tròn lên), push 10 đồng.

**Kết quả cần in ra** cho một email, SMS 5 ký tự, SMS 200 ký tự, push:

```text
Email 0
Sms 300
Sms 600
Push 10
```

<details>
<summary><b>Gợi ý</b></summary>

Làm tròn lên bằng số nguyên: `(length + 159) / 160`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;

public class Main {
    sealed interface Notification {
    }

    record Email(String to, String subject) implements Notification {
    }

    record Sms(String phone, String text) implements Notification {
    }

    record Push(String device) implements Notification {
    }

    static int cost(Notification n) {
        return switch (n) {
            case Email e -> 0;
            case Sms(var phone, var text) -> (text.length() + 159) / 160 * 300;
            case Push p -> 10;
        };
    }

    public static void main(String[] args) {
        for (Notification n : List.of(new Email("a@b.c", "Hi"), new Sms("090", "Hello"),
                new Sms("090", "x".repeat(200)), new Push("phone"))) {
            System.out.println(n.getClass().getSimpleName() + " " + cost(n));
        }
    }
}
```

</details>

### 12.3. Khó: Máy tính biểu thức

Biểu diễn biểu thức `(2 + 3) * 4` bằng `sealed interface Expr` gồm `Num`, `Add`, `Mul`. Viết `eval(Expr)` tính giá trị và `show(Expr)` in ra chuỗi có ngoặc.

**Kết quả cần in ra:**

```text
(2 + 3) * 4 = 20
```

<details>
<summary><b>Gợi ý</b></summary>

Cả hai là **đệ quy**: giá trị của `Add(l, r)` là `eval(l) + eval(r)`. `Num` là chỗ dừng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    sealed interface Expr {
    }

    record Num(int value) implements Expr {
    }

    record Add(Expr left, Expr right) implements Expr {
    }

    record Mul(Expr left, Expr right) implements Expr {
    }

    static int eval(Expr e) {
        return switch (e) {
            case Num(var v) -> v;
            case Add(var l, var r) -> eval(l) + eval(r);
            case Mul(var l, var r) -> eval(l) * eval(r);
        };
    }

    static String show(Expr e) {
        return switch (e) {
            case Num(var v) -> String.valueOf(v);
            case Add(var l, var r) -> "(" + show(l) + " + " + show(r) + ")";
            case Mul(var l, var r) -> show(l) + " * " + show(r);
        };
    }

    public static void main(String[] args) {
        Expr e = new Mul(new Add(new Num(2), new Num(3)), new Num(4));
        System.out.println(show(e) + " = " + eval(e));
    }
}
```

Đây là cách trình biên dịch và máy chủ database hiểu câu lệnh của bạn: biến chữ thành một cái cây rồi đi trên cây. Loại nút cố định, thao tác thêm liên tục, đúng sở trường của `sealed`.

</details>

---

## 13. Câu hỏi ôn tập

### instanceof

<details>
<summary><b>Câu 1:</b> <code>o instanceof String s</code> làm những việc gì?</summary>

Kiểm tra `o` có phải `String` không, nếu phải thì tạo sẵn biến `s` đúng kiểu. Bỏ được dòng ép kiểu.

</details>

<details>
<summary><b>Câu 2:</b> <code>null instanceof String s</code> ra gì?</summary>

`false`. Vì vậy không cần kiểm tra `null` riêng trước đó.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao <code>o instanceof String s &amp;&amp; s.isEmpty()</code> được, mà đổi thành <code>||</code> thì không?</summary>

Với `&&`, vế phải chỉ chạy khi `o` là `String`. Với `||`, vế phải chạy khi `o` không phải `String`, lúc đó `s` không tồn tại.

</details>

<details>
<summary><b>Câu 4:</b> Sau <code>if (!(o instanceof String s)) return;</code> thì dùng <code>s</code> được không?</summary>

Được. Qua được dòng đó tức là `o` chắc chắn là `String`.

</details>

<details>
<summary><b>Câu 5:</b> Viết <code>equals</code> ngắn gọn bằng mẫu thế nào?</summary>

`return o instanceof Item i && i.id == id;`. Một dòng gồm cả kiểm tra `null` và kiểu.

</details>

### switch theo kiểu

<details>
<summary><b>Câu 6:</b> <code>switch</code> theo kiểu có từ bản Java nào?</summary>

Chính thức từ Java 21, cùng với mẫu tách record.

</details>

<details>
<summary><b>Câu 7:</b> <code>when</code> trong <code>case</code> dùng để làm gì?</summary>

Thêm điều kiện: `case Integer n when n < 0`. Kiểu đúng mà điều kiện sai thì xét nhánh tiếp theo.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao nhánh hẹp phải đứng trước nhánh rộng?</summary>

Xét từ trên xuống, nhánh rộng đứng trước sẽ hứng hết. Trình biên dịch báo lỗi "dominated".

</details>

<details>
<summary><b>Câu 9:</b> <code>switch</code> gặp <code>null</code> thì sao?</summary>

Ném `NullPointerException`, trừ khi có `case null`.

</details>

<details>
<summary><b>Câu 10:</b> Khi nào <code>switch</code> theo kiểu không cần <code>default</code>?</summary>

Khi kiểu là `sealed` (hoặc enum) và các nhánh đã phủ hết lớp con.

</details>

<details>
<summary><b>Câu 11:</b> <code>case Ship(Customer(var name, var addr), var w)</code> nghĩa là gì?</summary>

Mở `Ship`, rồi mở tiếp `Customer` bên trong, lấy ra `name`, `addr`, `w` cùng lúc.

</details>

<details>
<summary><b>Câu 12:</b> Dùng <code>var</code> trong mẫu record có ý nghĩa gì?</summary>

Để trình biên dịch tự suy ra kiểu của thành phần, đỡ phải ghi lại.

</details>

### sealed

<details>
<summary><b>Câu 13:</b> <code>sealed</code> nghĩa là gì?</summary>

Chỉ những lớp ghi trong `permits` mới được kế thừa hoặc cài đặt.

</details>

<details>
<summary><b>Câu 14:</b> Lớp con của kiểu <code>sealed</code> phải khai báo thêm gì?</summary>

Một trong ba: `final`, `sealed`, `non-sealed`. Record thì đã `final` sẵn.

</details>

<details>
<summary><b>Câu 15:</b> Khi nào bỏ được phần <code>permits</code>?</summary>

Khi mọi lớp con nằm cùng một file với kiểu `sealed`.

</details>

<details>
<summary><b>Câu 16:</b> <code>sealed</code>, <code>final</code> và không ghi gì khác nhau ra sao?</summary>

`final` không ai kế thừa, `sealed` chỉ vài lớp có tên, không ghi gì thì ai cũng được.

</details>

<details>
<summary><b>Câu 17:</b> <code>non-sealed</code> dùng khi nào?</summary>

Khi một nhánh cần mở lại cho người khác mở rộng, trong khi các nhánh khác vẫn đóng.

</details>

<details>
<summary><b>Câu 18:</b> Lợi ích lớn nhất của <code>sealed</code> khi đi với <code>switch</code>?</summary>

Thêm lớp con mới thì mọi `switch` thiếu nhánh đều báo lỗi biên dịch, không sót chỗ nào.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao không nên viết <code>default</code> khi <code>switch</code> trên kiểu <code>sealed</code>?</summary>

`default` hứng luôn loại mới, trình biên dịch không còn nhắc bạn nữa.

</details>

<details>
<summary><b>Câu 20:</b> <code>MatchException</code> xảy ra khi nào?</summary>

Khi thêm lớp con mới mà chỗ chứa `switch` chưa được biên dịch lại.

</details>

### Thiết kế

<details>
<summary><b>Câu 21:</b> Vì sao lớp có <code>success</code>, <code>transactionId</code>, <code>errorCode</code> là thiết kế chưa tốt?</summary>

Có nhiều tổ hợp vô nghĩa, như thành công mà có mã lỗi. Người dùng phải đoán trường nào có giá trị.

</details>

<details>
<summary><b>Câu 22:</b> Thay bằng gì?</summary>

Một `sealed interface` với mỗi trường hợp là một record chỉ chứa dữ liệu của nó.

</details>

<details>
<summary><b>Câu 23:</b> "Trạng thái sai không viết ra được" nghĩa là gì?</summary>

Kiểu dữ liệu được thiết kế sao cho không thể tạo ra đối tượng vô lý, nên khỏi phải kiểm tra lúc chạy.

</details>

<details>
<summary><b>Câu 24:</b> Khi nào chọn enum, khi nào chọn <code>sealed</code>?</summary>

Các trường hợp không mang dữ liệu riêng thì enum. Mỗi trường hợp mang dữ liệu khác nhau thì `sealed` với record.

</details>

<details>
<summary><b>Câu 25:</b> Hay thêm loại mới thì chọn đa hình hay <code>switch</code>?</summary>

Đa hình: viết thêm một lớp, không sửa code cũ.

</details>

<details>
<summary><b>Câu 26:</b> Hay thêm thao tác mới thì sao?</summary>

`sealed` và `switch`: viết thêm một phương thức, không đụng các lớp dữ liệu.

</details>

<details>
<summary><b>Câu 27:</b> <code>sealed</code> có thay được Visitor không?</summary>

Gần như có. Cùng giải bài toán thêm thao tác mà không sửa lớp con, nhưng ngắn và dễ đọc hơn.

</details>

<details>
<summary><b>Câu 28:</b> Kiểu <code>Result&lt;T&gt;</code> khác <code>Optional&lt;T&gt;</code> ở đâu?</summary>

Khi không có giá trị, `Result` còn cho biết lý do.

</details>

<details>
<summary><b>Câu 29:</b> Dự án Spring nên dùng <code>Result</code> hay exception?</summary>

Thường là exception, vì đã có nơi xử lý chung. `Result` hợp khi xử lý hàng loạt và cần gom mọi lỗi.

</details>

<details>
<summary><b>Câu 30:</b> Thư viện công khai có nên để interface chính là <code>sealed</code> không?</summary>

Chỉ khi không muốn người dùng tự cài đặt. Nếu họ cần mở rộng thì để interface thường.

</details>

---

| [« Bài 12: Record](./12-record.md) | [Về đầu trang](#bài-13-sealed-class-và-pattern-matching) | [Bài 14: Sao chép đối tượng »](./14-object-copying.md) |
| :--- | :---: | ---: |
