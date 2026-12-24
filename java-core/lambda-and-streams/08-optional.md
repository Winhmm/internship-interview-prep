# Bài 8: Chiếc hộp có thể rỗng (Optional)

> **Java Core · Lambda và Stream · Bài 8/9**
>
> Hàm `findUser(7)` trả về `null`. Ai gọi hàm cũng phải **nhớ** kiểm tra, mà chữ ký hàm thì không nhắc gì. Quên một chỗ là `NullPointerException`, thường vào lúc khách đang dùng. **`Optional`** biến lời dặn miệng "coi chừng không có nhé" thành một thứ nằm ngay trong kiểu trả về, không ai lờ đi được. Bài này dạy cách mở hộp cho đúng, và cả những chỗ **không nên** dùng hộp.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu `Optional` giải quyết chuyện gì
- [x] Tạo bằng `of`, `ofNullable`, `empty`, và biết khác nhau ở đâu
- [x] Lấy giá trị ra an toàn: `orElse`, `orElseGet`, `orElseThrow`
- [x] Nối các bước bằng `map`, `flatMap`, `filter` mà không cần `if`
- [x] Tránh cái bẫy `orElse` luôn chạy
- [x] Biết những chỗ không nên dùng `Optional`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Optional))
    Vì sao
      null không nói gì
      Kiểu trả về nói thay
    Tạo
      of
      ofNullable
      empty
    Mở hộp
      orElse
      orElseGet
      orElseThrow
      ifPresent
    Làm việc trong hộp
      map
      flatMap
      filter
      or
    Đừng dùng
      Thuộc tính
      Tham số
      Bọc danh sách
      Gọi get bừa
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **hộp quà**: cầm hộp trên tay chưa chắc có quà. Phải nghĩ trước: rỗng thì sao?
> 2. Khi dạy, chuẩn bị hai cái hộp giống hệt, một có kẹo, một rỗng. Yêu cầu học sinh nói **trước khi mở**: "nếu rỗng thì em sẽ...". Câu nói đó chính là `orElse`.
> 3. Thấy mình gõ `.get()`, hãy dừng tay. Gần như luôn có cách khác tốt hơn.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2](./02-functional-interfaces.md) và [Bài 4](./04-stream-basics.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuyện gì xảy ra với null?](#1-chuyện-gì-xảy-ra-với-null)
2. [Tạo một Optional](#2-tạo-một-optional)
3. [Mở hộp](#3-mở-hộp)
4. [Làm việc mà không cần mở hộp](#4-làm-việc-mà-không-cần-mở-hộp)
5. [Optional và Stream](#5-optional-và-stream)
6. [Khi nào không nên dùng?](#6-khi-nào-không-nên-dùng)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: xác định giá bán](#8-ví-dụ-tổng-hợp-xác-định-giá-bán)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Anh Khoa nhận chuyển đồ giúp người ta. Có hai kiểu khách gửi.

**Khách thứ nhất** đưa một cái túi đen: *"Chuyển cho chị Mai giúp tôi."* Anh chạy mười cây số tới nơi. Chị Mai thò tay vào túi. **Không có gì cả.** Chị giận, anh Khoa ngơ ngác. Người gửi thì tỉnh bơ: *"Ờ, có nói là lúc có lúc không mà."* Có nói đâu.

**Khách thứ hai** đưa một cái hộp, trên nắp in chữ to: **"CÓ THỂ RỖNG"**. Nhìn thấy, anh Khoa hỏi ngay: *"Rỗng thì tôi nói sao với chị Mai?"* Khách đáp: *"Thì gửi chị ấy cái phiếu quà tặng."* Dù hộp có gì hay không, chị Mai vẫn vui.

Quà bên trong thì vẫn vậy. Khác nhau chỉ là **dòng chữ trên nắp**: nó buộc người cầm hộp phải nghĩ trước.

- Túi đen là hàm trả về `User`, thỉnh thoảng lại là `null`.
- Cái hộp là hàm trả về **`Optional<User>`**.
- "Gửi phiếu quà tặng" là **`orElse`**.

![Túi đen không ghi gì và chiếc hộp ghi rõ có thể rỗng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/08-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`Optional<T>`** | Hộp chứa một `T`, hoặc rỗng | Hộp ghi "có thể rỗng" |
| **`empty`** | Hộp rỗng | Không có quà |
| **Giá trị thay thế (default)** | Dùng khi hộp rỗng | Phiếu quà tặng |
| **Mở hộp (unwrap)** | Lấy giá trị ra khỏi `Optional` | Mở nắp |
| **`OptionalInt`, `OptionalDouble`** | Hộp dành riêng cho số | Hộp nhỏ đựng tiền xu |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 3.3, 4.1 | Nhận và mở được `Optional` |
| **Lần hai** | 3.2, 4.2, 4.3, 5, 8 | Viết gọn những đoạn kiểm tra `null` lồng nhau |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuyện gì xảy ra với null?

```java
import java.util.Map;

record User(String name, String email) { }

public class Main {
    static final Map<Integer, User> USERS = Map.of(1, new User("An", "an@mail.vn"));

    static User find(int id) {                       // chữ ký không hề nói "có thể null"
        return USERS.get(id);
    }

    public static void main(String[] args) {
        System.out.println(find(1).name());
        System.out.println(find(7).name());
    }
}
```

**Kết quả:**

```text
An
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "User.name()" because the return value of "Main.find(int)" is null
	at Main.main(Main.java:14)
```

Người viết `find` biết nó có thể trả về `null`. Người gọi thì không. Thông tin quan trọng nhất lại **không nằm ở đâu cả**.

Đổi kiểu trả về:

```java
import java.util.Map;
import java.util.Optional;

record User(String name, String email) { }

public class Main {
    static final Map<Integer, User> USERS = Map.of(1, new User("An", "an@mail.vn"));

    static Optional<User> find(int id) {             // "có thể không có", ghi rõ trong kiểu
        return Optional.ofNullable(USERS.get(id));
    }

    public static void main(String[] args) {
        System.out.println(find(1));
        System.out.println(find(7));
        System.out.println(find(7).map(User::name).orElse("guest"));
    }
}
```

**Kết quả:**

```text
Optional[User[name=An, email=an@mail.vn]]
Optional.empty
guest
```

Giờ thì `find(7).name()` **không biên dịch được**: `Optional` không có phương thức `name()`. Trình biên dịch buộc bạn phải mở hộp, và lúc mở thì phải nghĩ "rỗng thì sao". Lỗi chuyển từ lúc khách đang dùng về lúc bạn đang gõ code.

---

## 2. Tạo một Optional

```java
import java.util.Optional;

public class Main {
    public static void main(String[] args) {
        String name = "An";
        String nothing = null;

        System.out.println(Optional.of(name));                 // chắc chắn có
        System.out.println(Optional.ofNullable(nothing));      // có thể null
        System.out.println(Optional.empty());                  // chắc chắn rỗng
        try {
            Optional.of(nothing);
        } catch (NullPointerException e) {
            System.out.println("of(null) throws NullPointerException");
        }
    }
}
```

**Kết quả:**

```text
Optional[An]
Optional.empty
Optional.empty
of(null) throws NullPointerException
```

| Dùng | Khi |
| :--- | :--- |
| `Optional.of(x)` | Bạn **chắc chắn** `x` khác `null`. Nhầm thì nổ ngay, và đó là điều tốt |
| `Optional.ofNullable(x)` | `x` đến từ nơi có thể trả `null`: `Map.get`, thư viện cũ |
| `Optional.empty()` | Trả về "không có" |

Phần lớn thời gian bạn không tự tạo mà **nhận** `Optional` từ nơi khác: `findFirst`, `max` của stream, hay `findById` của Spring Data.

> [!WARNING]
> Hàm trả về `Optional` thì **không bao giờ** được `return null`. Hộp ghi "có thể rỗng" mà bản thân cái hộp lại không tồn tại thì còn tệ hơn túi đen.

---

## 3. Mở hộp

### 3.1. Ba cách trả lời câu "rỗng thì sao?"

```java
import java.util.Optional;

public class Main {
    static void open(Optional<String> box) {
        System.out.println(box.orElse("default"));                             // 1. dùng giá trị khác
        System.out.println(box.orElseGet(() -> "made at " + 9 + " o'clock"));  // 2. tạo ra giá trị khác
        try {
            System.out.println(box.orElseThrow(() -> new IllegalStateException("must have a name")));   // 3. báo lỗi
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
    }

    public static void main(String[] args) {
        open(Optional.of("An"));
        System.out.println("---");
        open(Optional.empty());
    }
}
```

**Kết quả:**

```text
An
An
An
---
default
made at 9 o'clock
must have a name
```

![Ba cửa ra của chiếc hộp rỗng: giá trị khác, tạo mới, hoặc báo lỗi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/08-open.png)

Trong ứng dụng web, cách 3 gặp nhiều nhất: `repository.findById(id).orElseThrow(() -> new BookNotFoundException(id))`. Một dòng, kèm [exception riêng](../exceptions/04-custom-exceptions.md), và người dùng nhận mã 404.

### 3.2. orElse luôn chạy

Hai cách đầu trông như nhau. Nhưng:

```java
import java.util.Optional;

public class Main {
    static String createUser() {
        System.out.println("  ... inserting a new user into the database ...");
        return "new user";
    }

    public static void main(String[] args) {
        Optional<String> found = Optional.of("An");

        System.out.println("orElse:");
        System.out.println(found.orElse(createUser()));

        System.out.println("orElseGet:");
        System.out.println(found.orElseGet(() -> createUser()));
    }
}
```

**Kết quả:**

```text
orElse:
  ... inserting a new user into the database ...
An
orElseGet:
An
```

Đã tìm thấy An rồi mà `orElse` **vẫn thêm một người dùng mới** vào database! Vì `createUser()` là một tham số bình thường, Java phải tính xong tham số rồi mới gọi được `orElse`. Còn `orElseGet` nhận một [`Supplier`](./02-functional-interfaces.md), tờ giấy dặn việc, hộp rỗng thì mới đọc.

> [!IMPORTANT]
> Quy tắc: giá trị **có sẵn** như `""`, `0`, một hằng số thì `orElse`. Phải **gọi hàm** thì `orElseGet`.

### 3.3. ifPresent: có thì làm

```java
import java.util.Optional;

public class Main {
    static void greet(Optional<String> name) {
        name.ifPresent(n -> System.out.println("hello " + n));
        name.ifPresentOrElse(
                n -> System.out.println("  last visit loaded for " + n),
                () -> System.out.println("  please sign in"));
    }

    public static void main(String[] args) {
        greet(Optional.of("An"));
        greet(Optional.empty());
    }
}
```

**Kết quả:**

```text
hello An
  last visit loaded for An
  please sign in
```

`ifPresent` cho trường hợp "rỗng thì thôi, không cần làm gì". `ifPresentOrElse` có từ Java 9.

---

## 4. Làm việc mà không cần mở hộp

### 4.1. map: đổi thứ bên trong

```java
import java.util.Optional;

public class Main {
    public static void main(String[] args) {
        Optional<String> name = Optional.of("  an ");
        Optional<String> none = Optional.empty();

        System.out.println(name.map(String::trim).map(String::toUpperCase).map(String::length));
        System.out.println(none.map(String::trim).map(String::toUpperCase).map(String::length));
    }
}
```

**Kết quả:**

```text
Optional[2]
Optional.empty
```

Có gì bên trong thì đổi, rỗng thì **bỏ qua hết** và vẫn rỗng. Không một câu `if`. Hãy hình dung `Optional` là một stream có **nhiều nhất một phần tử**: `map`, `filter`, `flatMap` đều hoạt động y như bạn đã biết.

Nếu hàm đưa cho `map` trả về `null` thì kết quả là hộp rỗng, không nổ.

### 4.2. Dọn những câu if lồng nhau

Lấy tên thành phố của người nhận, mà bước nào cũng có thể `null`:

```java
import java.util.Optional;

record City(String name) { }

record Address(City city) { }

record Customer(Address address) { }

record Order(Customer customer) { }

public class Main {
    static String before(Order order) {
        if (order != null) {
            Customer c = order.customer();
            if (c != null) {
                Address a = c.address();
                if (a != null) {
                    City city = a.city();
                    if (city != null) {
                        return city.name();
                    }
                }
            }
        }
        return "unknown";
    }

    static String after(Order order) {
        return Optional.ofNullable(order)
                .map(Order::customer)
                .map(Customer::address)
                .map(Address::city)
                .map(City::name)
                .orElse("unknown");
    }

    public static void main(String[] args) {
        Order full = new Order(new Customer(new Address(new City("Hue"))));
        Order noAddress = new Order(new Customer(null));
        System.out.println(before(full) + " " + before(noAddress) + " " + before(null));
        System.out.println(after(full) + " " + after(noAddress) + " " + after(null));
    }
}
```

**Kết quả:**

```text
Hue unknown unknown
Hue unknown unknown
```

![Đứt ở bước nào thì các bước sau được bỏ qua, ra thẳng orElse](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/08-chain.png)

### 4.3. flatMap, filter, or

```java
import java.util.Map;
import java.util.Optional;

record User(String name, Optional<String> phone) { }

public class Main {
    static final Map<String, String> CACHE = Map.of("a", "from cache");
    static final Map<String, String> DATABASE = Map.of("a", "from database", "b", "from database");

    static Optional<String> cache(String k) {
        return Optional.ofNullable(CACHE.get(k));
    }

    static Optional<String> database(String k) {
        System.out.print("(asking the database) ");
        return Optional.ofNullable(DATABASE.get(k));
    }

    public static void main(String[] args) {
        Optional<User> user = Optional.of(new User("An", Optional.of("0901")));
        System.out.println(user.map(User::phone));              // hộp trong hộp
        System.out.println(user.flatMap(User::phone));          // một lớp hộp

        System.out.println(Optional.of(15).filter(age -> age >= 18));

        for (String k : new String[]{"a", "b", "c"}) {
            System.out.println(k + " " + cache(k).or(() -> database(k)).orElse("not found"));
        }
    }
}
```

**Kết quả:**

```text
Optional[Optional[0901]]
Optional[0901]
Optional.empty
a from cache
(asking the database) b from database
(asking the database) c not found
```

- Hàm đưa vào **tự nó** đã trả về `Optional` thì dùng `flatMap`, để khỏi bị hộp trong hộp.
- `filter`: có mà không đạt thì thành rỗng.
- `or` (Java 9): rỗng thì thử nguồn khác. Khác với `orElseGet`, nó trả về một `Optional`, nên nối tiếp được nhiều nguồn. Với `a`, database không hề bị hỏi.

---

## 5. Optional và Stream

```java
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.OptionalDouble;

public class Main {
    static final Map<Integer, String> USERS = Map.of(1, "An", 3, "Chi");

    static Optional<String> find(int id) {
        return Optional.ofNullable(USERS.get(id));
    }

    public static void main(String[] args) {
        System.out.println(List.of(1, 2, 3, 4).stream().map(Main::find).toList());
        System.out.println(List.of(1, 2, 3, 4).stream().flatMap(id -> find(id).stream()).toList());

        OptionalDouble average = List.<Integer>of().stream().mapToInt(n -> n).average();
        System.out.println(average.isPresent() ? "average " + average.getAsDouble() : "no data");
    }
}
```

**Kết quả:**

```text
[Optional[An], Optional.empty, Optional[Chi], Optional.empty]
[An, Chi]
no data
```

`optional.stream()` cho stream có một hoặc không phần tử. Kết hợp với `flatMap`, những hộp rỗng tự biến mất.

`OptionalInt`, `OptionalLong`, `OptionalDouble` giữ thẳng số, khỏi đóng hộp hai lần. Đổi lại, chúng **không có** `map` hay `filter`, và lấy giá trị bằng `getAsInt()`, `getAsDouble()`.

---

## 6. Khi nào không nên dùng?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

`Optional` được thiết kế cho **một** việc: làm **kiểu trả về** của hàm có thể không có kết quả. Dùng ra ngoài phạm vi đó thường phản tác dụng:

| Chỗ dùng | Vì sao không nên | Thay bằng |
| :--- | :--- | :--- |
| Thuộc tính của lớp | Tốn thêm đối tượng, không `Serializable`, JPA không hiểu | Để thuộc tính thường, cho **getter** trả về `Optional` |
| Tham số của hàm | Người gọi phải bọc lại, và vẫn có thể đưa `null` | Viết hai hàm nạp chồng |
| `Optional<List<T>>` | Có hai kiểu "không có gì": hộp rỗng và danh sách rỗng | Trả về **danh sách rỗng** |
| Bọc chỉ để kiểm tra `null` một lần | `Optional.ofNullable(x).isPresent()` dài hơn `x != null` | Dùng `if` thường |
| Giá trị của `Map`, phần tử của `List` | Rối, tốn bộ nhớ | Đừng cất cái không có |

Và ba kiểu viết nên bỏ:

```java
// minh họa những cách nên tránh
if (user.isPresent()) {                       // chỉ là "if != null" viết dài hơn
    System.out.println(user.get().name());
}
user.get();                                   // không kiểm tra gì, rỗng là nổ
user.orElse(null);                            // mở hộp ra lại cất null vào túi đen
```

Thay bằng `ifPresent`, `map`, `orElseThrow()`. Khi bạn **chắc chắn** phải có, hãy viết `orElseThrow()` không tham số thay cho `get()`: hai cái chạy giống nhau, nhưng tên của nó nói rõ là có thể ném.

`orElse(null)` chỉ chấp nhận được khi phải đưa giá trị cho một thư viện cũ đòi `null`.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Rỗng ở đâu?

```java
import java.util.Optional;

public class Main {
    public static void main(String[] args) {
        System.out.println(Optional.of("java")
                .filter(s -> s.length() > 10)
                .map(s -> {
                    System.out.println("mapping");
                    return s.toUpperCase();
                })
                .or(() -> Optional.of("plan B"))
                .map(String::length)
                .orElse(-1));
    }
}
```

**Kết quả:**

```text
6
```

`filter` làm hộp rỗng, `map` đầu bị bỏ qua nên không in `mapping`. `or` đặt vào `plan B`, và `map` thứ hai lại hoạt động: 6 ký tự.

### 7.2. map trả về null

```java
import java.util.Map;
import java.util.Optional;

public class Main {
    public static void main(String[] args) {
        Map<String, String> phones = Map.of("An", "0901");
        System.out.println(Optional.of("Binh").map(phones::get));
        System.out.println(Optional.of("Binh").map(phones::get).isEmpty());
        System.out.println(Optional.of("An").equals(Optional.of("An")));
    }
}
```

**Kết quả:**

```text
Optional.empty
true
true
```

Tra không thấy, `get` trả `null`, `map` biến thành hộp rỗng. Hai `Optional` bằng nhau khi thứ bên trong `equals` nhau.

### 7.3. Bên trong orElse

```java
import java.util.Optional;

public class Main {
    static int calls = 0;

    static int next() {
        return ++calls;
    }

    public static void main(String[] args) {
        Optional<Integer> full = Optional.of(100);
        int a = full.orElse(next());
        int b = full.orElseGet(Main::next);
        int c = Optional.<Integer>empty().orElseGet(Main::next);
        System.out.println(a + " " + b + " " + c + " calls=" + calls);
    }
}
```

**Kết quả:**

```text
100 100 2 calls=2
```

`orElse(next())` đã gọi `next` một lần dù không cần. `orElseGet` với hộp đầy thì không gọi. Lần cuối hộp rỗng nên gọi, và nhận được 2.

---

## 8. Ví dụ tổng hợp: xác định giá bán

Giá một món có thể đến từ nhiều nơi, theo thứ tự ưu tiên: giá riêng của khách, giá khuyến mãi còn hạn, giá niêm yết. Món không tồn tại thì báo lỗi. Có mã giảm giá thì trừ thêm, mã sai thì bỏ qua.

```java
import java.util.Map;
import java.util.Optional;

record Promotion(int price, int lastDay) { }

class PriceService {
    private final Map<String, Integer> listPrice = Map.of("pen", 10, "book", 90, "bag", 250);
    private final Map<String, Promotion> promotions = Map.of("book", new Promotion(70, 20), "bag", new Promotion(199, 5));
    private final Map<String, Integer> customerPrice = Map.of("An/bag", 180);
    private final Map<String, Integer> coupons = Map.of("SALE10", 10);

    private Optional<Integer> forCustomer(String customer, String product) {
        return Optional.ofNullable(customerPrice.get(customer + "/" + product));
    }

    private Optional<Integer> onPromotion(String product, int today) {
        return Optional.ofNullable(promotions.get(product))
                .filter(p -> today <= p.lastDay())
                .map(Promotion::price);
    }

    private Optional<Integer> listed(String product) {
        return Optional.ofNullable(listPrice.get(product));
    }

    int price(String customer, String product, int today, String coupon) {
        int base = forCustomer(customer, product)
                .or(() -> onPromotion(product, today))
                .or(() -> listed(product))
                .orElseThrow(() -> new IllegalArgumentException("unknown product " + product));

        int percent = Optional.ofNullable(coupon)
                .map(String::trim)
                .map(String::toUpperCase)
                .map(coupons::get)
                .orElse(0);

        return base * (100 - percent) / 100;
    }
}

public class Main {
    public static void main(String[] args) {
        PriceService s = new PriceService();
        System.out.println("An buys a bag            " + s.price("An", "bag", 10, null));
        System.out.println("Binh, bag, promo is over " + s.price("Binh", "bag", 10, null));
        System.out.println("Binh, book, promo is on  " + s.price("Binh", "book", 10, null));
        System.out.println("book with a coupon       " + s.price("Binh", "book", 10, " sale10 "));
        System.out.println("book with a wrong coupon " + s.price("Binh", "book", 10, "HELLO"));
        try {
            s.price("Binh", "car", 10, null);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
An buys a bag            180
Binh, bag, promo is over 250
Binh, book, promo is on  70
book with a coupon       63
book with a wrong coupon 70
unknown product car
```

Đoạn tính `base` đọc đúng như lời mô tả: "giá riêng, **hoặc** khuyến mãi, **hoặc** niêm yết, không có nữa thì báo lỗi". Đổi thứ tự ưu tiên là đổi chỗ hai dòng.

Để ý hai loại "không có" được đối xử khác nhau: không có món hàng là **lỗi**, không có mã giảm giá là **chuyện bình thường**.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Gọi `get()` không kiểm tra | `NoSuchElementException`. Dùng `orElse`, `orElseThrow` |
| 2 | `orElse(gọiHàm())` | Hàm luôn chạy. Dùng `orElseGet(() -> gọiHàm())` |
| 3 | `Optional.of(x)` khi `x` có thể `null` | `NullPointerException`. Dùng `ofNullable` |
| 4 | Hàm trả về `Optional` mà `return null` | Phản bội lời hứa. Trả về `Optional.empty()` |
| 5 | `if (o.isPresent()) o.get()` | Dài dòng. Dùng `map`, `ifPresent` |
| 6 | `map` với hàm trả về `Optional` | Hộp trong hộp. Dùng `flatMap` |
| 7 | `Optional<List<T>>` | Trả về danh sách rỗng |
| 8 | `Optional` làm thuộc tính, tham số | Chỉ nên làm kiểu trả về |
| 9 | So sánh hai `Optional` bằng `==` | So địa chỉ. Dùng `equals` |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **`Optional`** là chiếc hộp có một giá trị hoặc rỗng, dùng làm **kiểu trả về** để nói "có thể không có".
> - Tạo: `of` (chắc chắn có), `ofNullable` (có thể `null`), `empty`.
> - Mở: `orElse` (giá trị có sẵn), `orElseGet` (phải tính), `orElseThrow` (phải có), `ifPresent` (có thì làm).
> - `orElse(f())` **luôn** gọi `f`. `orElseGet(() -> f())` thì chỉ khi rỗng.
> - `map`, `flatMap`, `filter`, `or` làm việc trong hộp. Rỗng thì tự bỏ qua.
> - Đừng `get()` bừa, đừng `return null`, đừng dùng cho thuộc tính, tham số, hay bọc danh sách.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Viết lại cho gọn

Viết lại mỗi đoạn bằng **một** biểu thức, không dùng `isPresent` hay `get`:

```java
// A
String name;
if (user.isPresent()) { name = user.get().name(); } else { name = "guest"; }
// B
if (order.isPresent()) { ship(order.get()); }
// C
if (!book.isPresent()) { throw new BookNotFoundException(id); }
Book b = book.get();
// D
Config c = cached.isPresent() ? cached.get() : loadFromDisk();
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi đoạn là một câu trả lời khác nhau cho "rỗng thì sao?": giá trị khác, không làm gì, báo lỗi, đi tính.

</details>

<details>
<summary><b>Lời giải</b></summary>

- **A:** `String name = user.map(User::name).orElse("guest");`
- **B:** `order.ifPresent(this::ship);`
- **C:** `Book b = book.orElseThrow(() -> new BookNotFoundException(id));`
- **D:** `Config c = cached.orElseGet(this::loadFromDisk);`. Dùng `orElse` ở đây thì ổ đĩa bị đọc mỗi lần, dù đã có sẵn.

</details>

### 11.2. Vừa: Đọc cấu hình

Viết lớp `Settings` bọc một `Map<String, String>` với: `Optional<String> text(key)` (chuỗi trắng coi như không có); `Optional<Integer> number(key)` (không phải số thì coi như không có, và in cảnh báo); `int port()` lấy `server.port`, không có thì `PORT`, không có nữa thì 8080, và chỉ nhận từ 1 tới 65535.

**Kết quả cần in ra:**

```text
9090
7000
warning: server.port is not a number: 80a
8080
Optional.empty
```

<details>
<summary><b>Gợi ý</b></summary>

`number` là `text(key).flatMap(...)` với một hàm trả về `Optional<Integer>`. Trong `port`, đặt `filter` ngay sau mỗi nguồn, để giá trị ngoài phạm vi thì chuyển sang nguồn kế tiếp.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Map;
import java.util.Optional;

class Settings {
    private final Map<String, String> values;

    Settings(Map<String, String> values) {
        this.values = values;
    }

    Optional<String> text(String key) {
        return Optional.ofNullable(values.get(key)).map(String::trim).filter(s -> !s.isEmpty());
    }

    Optional<Integer> number(String key) {
        return text(key).flatMap(s -> parse(key, s));
    }

    private static Optional<Integer> parse(String key, String s) {
        try {
            return Optional.of(Integer.parseInt(s));
        } catch (NumberFormatException e) {
            System.out.println("warning: " + key + " is not a number: " + s);
            return Optional.empty();
        }
    }

    private Optional<Integer> validPort(String key) {
        return number(key).filter(p -> p >= 1 && p <= 65535);
    }

    int port() {
        return validPort("server.port").or(() -> validPort("PORT")).orElse(8080);
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Settings(Map.of("server.port", " 9090 ", "PORT", "1")).port());
        System.out.println(new Settings(Map.of("server.port", "99999", "PORT", "7000")).port());
        System.out.println(new Settings(Map.of("server.port", "80a")).port());
        System.out.println(new Settings(Map.of("name", "   ")).text("name"));
    }
}
```

Ở dòng đầu, `PORT` không hề bị đọc, vì `or` chỉ chạy khi rỗng. Spring Boot cũng tìm cấu hình qua nhiều nguồn theo thứ tự ưu tiên như vậy.

</details>

### 11.3. Khó: Tự viết Optional

Viết lớp `Box<T>` bất biến có `of`, `ofNullable`, `empty`, `map`, `flatMap`, `filter`, `or`, `orElseGet`, `toString`. Quy định thêm: mọi hộp rỗng là **cùng một đối tượng**. Rồi viết `static <A, B, R> Box<R> both(Box<A> a, Box<B> b, BiFunction<A, B, R> f)`: chỉ có kết quả khi cả hai đều có.

**Kết quả cần in ra:**

```text
Box[20]
Box.empty
Box[1m]
true
0
```

<details>
<summary><b>Gợi ý</b></summary>

`map` viết được bằng `flatMap`, `both` cũng vậy: `a.flatMap(x -> b.map(y -> ...))`. Hộp rỗng dùng chung thì phải ép kiểu, và an toàn vì bên trong không có gì.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Objects;
import java.util.function.BiFunction;
import java.util.function.Function;
import java.util.function.Predicate;
import java.util.function.Supplier;

final class Box<T> {
    private static final Box<?> EMPTY = new Box<>(null);

    private final T value;

    private Box(T value) {
        this.value = value;
    }

    @SuppressWarnings("unchecked")
    static <T> Box<T> empty() {
        return (Box<T>) EMPTY;
    }

    static <T> Box<T> of(T value) {
        return new Box<>(Objects.requireNonNull(value));
    }

    static <T> Box<T> ofNullable(T value) {
        return value == null ? empty() : new Box<>(value);
    }

    <R> Box<R> flatMap(Function<T, Box<R>> f) {
        return value == null ? empty() : f.apply(value);
    }

    <R> Box<R> map(Function<T, R> f) {
        return flatMap(v -> ofNullable(f.apply(v)));
    }

    Box<T> filter(Predicate<T> p) {
        return flatMap(v -> p.test(v) ? this : empty());
    }

    Box<T> or(Supplier<Box<T>> other) {
        return value == null ? other.get() : this;
    }

    T orElseGet(Supplier<T> other) {
        return value == null ? other.get() : value;
    }

    @Override
    public String toString() {
        return value == null ? "Box.empty" : "Box[" + value + "]";
    }
}

public class Main {
    static <A, B, R> Box<R> both(Box<A> a, Box<B> b, BiFunction<A, B, R> f) {
        return a.flatMap(x -> b.map(y -> f.apply(x, y)));
    }

    public static void main(String[] args) {
        Box<Integer> width = Box.of(4);
        Box<Integer> height = Box.of(5);
        System.out.println(both(width, height, (w, h) -> w * h));
        System.out.println(both(width, Box.<Integer>empty(), (w, h) -> w * h));
        System.out.println(width.filter(w -> w > 10).or(() -> Box.of(1)).map(w -> w + "m"));
        System.out.println(Box.empty() == Box.ofNullable(null));
        System.out.println(Box.<String>empty().map(String::length).orElseGet(() -> 0));
    }
}
```

Cả lớp chỉ có một chỗ quyết định "rỗng thì bỏ qua" là `flatMap`, những phương thức khác dựa vào nó. `Optional` thật của Java cũng nhỏ gọn cỡ này, và cũng dùng chung một hộp rỗng.

</details>

---

## 12. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> <code>Optional</code> là gì?</summary>

Một hộp chứa đúng một giá trị hoặc rỗng, dùng để nói rõ rằng kết quả có thể không có.

</details>

<details>
<summary><b>Câu 2:</b> <code>Optional</code> hơn việc trả về <code>null</code> ở đâu?</summary>

Kiểu trả về nói rõ có thể không có, và trình biên dịch buộc người gọi phải mở hộp, không lờ đi được.

</details>

<details>
<summary><b>Câu 3:</b> <code>Optional</code> có làm biến mất hoàn toàn <code>NullPointerException</code> không?</summary>

Không. Nó chỉ giảm những chỗ quên kiểm tra. Bản thân biến `Optional` vẫn có thể bị gán `null` nếu viết ẩu.

</details>

<details>
<summary><b>Câu 4:</b> <code>Optional</code> nên dùng ở đâu?</summary>

Làm kiểu trả về của phương thức có thể không có kết quả. Ví dụ `Optional<User> findByEmail(String email)`. Người gọi nhìn kiểu là biết có thể không tìm thấy.

</details>

### Tạo

<details>
<summary><b>Câu 5:</b> <code>of</code> và <code>ofNullable</code> khác nhau thế nào?</summary>

`of(null)` ném `NullPointerException`. `ofNullable(null)` cho hộp rỗng.

</details>

<details>
<summary><b>Câu 6:</b> Hàm trả về <code>Optional</code> mà không có kết quả thì trả về gì?</summary>

`Optional.empty()`, không bao giờ trả về `null`. Trả về `null` thì người gọi viết `.map(...)` là nổ `NullPointerException`, tệ hơn cả khi không dùng `Optional`.

</details>

<details>
<summary><b>Câu 7:</b> Kể vài nơi trong thư viện Java trả về <code>Optional</code>.</summary>

`findFirst`, `findAny`, `max`, `min`, và `reduce` không có điểm xuất phát.

</details>

### Mở hộp

<details>
<summary><b>Câu 8:</b> <code>orElse</code> và <code>orElseGet</code> khác nhau thế nào?</summary>

Tham số của `orElse` luôn được tính, kể cả khi không cần. `orElseGet` nhận `Supplier`, chỉ gọi khi rỗng.

</details>

<details>
<summary><b>Câu 9:</b> Khi nào dùng <code>orElse</code> là hợp lý?</summary>

Khi giá trị thay thế đã có sẵn, như hằng số hay chuỗi rỗng. Ví dụ `name.orElse("guest")`. Cần gọi hàm, đọc database hay tạo đối tượng nặng thì chuyển sang `orElseGet`.

</details>

<details>
<summary><b>Câu 10:</b> <code>orElseThrow(...)</code> dùng khi nào?</summary>

Khi không có giá trị là một lỗi, ví dụ không tìm thấy bản ghi theo mã.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao nên tránh <code>get()</code>?</summary>

Rỗng thì ném `NoSuchElementException`, và tên phương thức không cảnh báo điều đó.

</details>

<details>
<summary><b>Câu 12:</b> <code>orElseThrow()</code> không tham số khác <code>get()</code> thế nào?</summary>

Chạy giống nhau, nhưng tên nói rõ là có thể ném. `orElseThrow()` có từ Java 10 và là cách được khuyên dùng thay cho `get()`.

</details>

<details>
<summary><b>Câu 13:</b> <code>ifPresent</code> và <code>ifPresentOrElse</code> làm gì?</summary>

Cái đầu chạy một việc khi có giá trị. Cái sau có thêm việc cho trường hợp rỗng.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao không nên viết <code>if (o.isPresent()) { o.get()... }</code>?</summary>

Nó chỉ là kiểm tra `null` viết dài hơn. Dùng `map`, `ifPresent` hoặc `orElse`.

</details>

### Làm việc trong hộp

<details>
<summary><b>Câu 15:</b> <code>map</code> trên hộp rỗng cho kết quả gì?</summary>

Hộp rỗng, và hàm không được gọi. Nhờ vậy nối nhiều `map` liên tiếp mà không phải kiểm tra gì ở giữa.

</details>

<details>
<summary><b>Câu 16:</b> Hàm đưa cho <code>map</code> trả về <code>null</code> thì sao?</summary>

Kết quả là hộp rỗng. Không ném lỗi, cũng không tạo ra hộp chứa `null`. Vì vậy `map(User::phone)` an toàn dù khách chưa có số điện thoại.

</details>

<details>
<summary><b>Câu 17:</b> Khi nào dùng <code>flatMap</code> thay cho <code>map</code>?</summary>

Khi hàm đưa vào đã trả về `Optional`, để tránh `Optional<Optional<T>>`.

</details>

<details>
<summary><b>Câu 18:</b> <code>filter</code> trên <code>Optional</code> làm gì?</summary>

Có giá trị mà không thỏa điều kiện thì thành rỗng. Ví dụ `findUser(id).filter(User::active)`: tìm thấy mà tài khoản đã khóa thì coi như không có.

</details>

<details>
<summary><b>Câu 19:</b> <code>or</code> khác <code>orElseGet</code> thế nào?</summary>

`or` trả về một `Optional` nên nối tiếp được. `orElseGet` trả về giá trị.

</details>

<details>
<summary><b>Câu 20:</b> Lấy tên thành phố qua ba tầng có thể <code>null</code> thì viết thế nào?</summary>

`Optional.ofNullable(order).map(Order::customer).map(Customer::address).map(Address::city).orElse("unknown")`.

</details>

### Với stream và số

<details>
<summary><b>Câu 21:</b> Bỏ các <code>Optional</code> rỗng trong một stream thế nào?</summary>

`flatMap(Optional::stream)`. Có từ Java 9. Hộp rỗng thành stream không có phần tử nào nên tự biến mất.

</details>

<details>
<summary><b>Câu 22:</b> <code>OptionalInt</code> khác <code>Optional&lt;Integer&gt;</code> thế nào?</summary>

Giữ thẳng `int`, không đóng hộp, lấy bằng `getAsInt()`, nhưng không có `map` hay `filter`.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao có thể xem <code>Optional</code> như một stream?</summary>

Nó giống stream có nhiều nhất một phần tử, cùng có `map`, `filter`, `flatMap`.

</details>

### Khi nào không dùng

<details>
<summary><b>Câu 24:</b> Vì sao không nên dùng <code>Optional</code> làm thuộc tính?</summary>

Tốn thêm đối tượng, không `Serializable`, và các thư viện như JPA không hỗ trợ.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao không nên dùng <code>Optional</code> làm tham số?</summary>

Người gọi phải bọc giá trị, và vẫn có thể truyền `null`. Nên viết hàm nạp chồng.

</details>

<details>
<summary><b>Câu 26:</b> Hàm trả về danh sách có thể không có phần tử thì nên trả về gì?</summary>

Danh sách rỗng, không phải `Optional<List<T>>` hay `null`. Danh sách rỗng đã nói đủ ý "không có gì", và người gọi viết vòng `for` luôn được, khỏi mở hộp.

</details>

<details>
<summary><b>Câu 27:</b> <code>orElse(null)</code> có nên dùng không?</summary>

Không, trừ khi phải đưa cho thư viện cũ đòi `null`. Nó đưa `null` quay lại, đúng thứ mà `Optional` muốn tránh.

</details>

<details>
<summary><b>Câu 28:</b> So sánh hai <code>Optional</code> thế nào?</summary>

Bằng `equals`, sẽ so giá trị bên trong. Không dùng `==`. `Optional.of("a").equals(Optional.of("a"))` là `true`, còn `==` so địa chỉ nên ra `false`.

</details>

<details>
<summary><b>Câu 29:</b> Trong Spring Data, <code>findById</code> trả về gì và thường xử lý thế nào?</summary>

Trả về `Optional<T>`, thường nối với `orElseThrow(() -> new XNotFoundException(id))`.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao <code>Optional.empty()</code> luôn là cùng một đối tượng?</summary>

Hộp rỗng không giữ gì và không đổi được, nên dùng chung cho mọi kiểu để tiết kiệm bộ nhớ.

</details>

---

| [« Bài 7: Collectors](./07-collectors.md) | [Về đầu trang](#bài-8-chiếc-hộp-có-thể-rỗng-optional) | [Bài 9: Quy tắc thực tế »](./09-best-practices.md) |
| :--- | :---: | ---: |
