# Bài 1: Lớp generic (Generic Classes)

> **Java Core · Generics · Bài 1/6**
>
> `List<String>`, `Map<String, Integer>`, `Optional<User>`: bạn đã gõ dấu `<>` hàng trăm lần, nhưng có bao giờ tự hỏi nó từ đâu ra, và làm sao để **tự viết** một lớp như vậy? **Generics** là cách nói với Java: "lớp này làm việc với **một kiểu nào đó**, kiểu gì thì lúc dùng tôi sẽ nói". Nhờ nó, một lớp viết một lần dùng cho mọi kiểu, mà bỏ nhầm đồ vào là trình biên dịch chặn ngay, không đợi tới lúc chạy.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu generics giải quyết chuyện gì, bằng một lỗi có thật
- [x] Tự viết lớp, record và interface generic
- [x] Đọc được `T`, `E`, `K`, `V`, `R` mà không sợ
- [x] Dùng dấu `<>` rỗng (diamond) đúng chỗ
- [x] Biết vì sao không viết được `List<int>`
- [x] Tránh **raw type**, cái bẫy cũ nhất của generics

**Bản đồ bài học:**

```mermaid
mindmap
  root((Lớp generic))
    Vì sao có
      Hộp chứa Object
      Ép kiểu sai lúc chạy
      Chặn từ lúc biên dịch
    Viết
      class Box của T
      Nhiều tham số kiểu
      record và interface
    Dùng
      Điền kiểu thật vào
      Dấu <> rỗng
      Integer thay cho int
    Tránh
      Raw type
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **cái hộp có dán nhãn**. Hộp thì cùng một khuôn, nhãn thì mỗi hộp một khác.
> 2. Khi dạy, mang ra hai cái hộp kín: một hộp không nhãn, một hộp ghi "BÚT". Hỏi: "thò tay vào hộp nào mà không sợ?". Cả bài nằm trong câu hỏi đó.
> 3. Mỗi khi thấy chữ `T` trong code, hãy **đọc thành "kiểu gì đó"**. `Box<T>` là "hộp đựng kiểu gì đó". Đọc vậy là hết sợ.

> [!NOTE]
> **Kiến thức cần có trước:** [Lớp và đối tượng](../oop/01-class-and-object.md), [Kế thừa](../oop/03-inheritance.md), và đã dùng qua [List](../collections/02-list.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21, kể cả những ví dụ cố tình sai.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuyện gì xảy ra khi không có generics?](#1-chuyện-gì-xảy-ra-khi-không-có-generics)
2. [Tự viết lớp generic](#2-tự-viết-lớp-generic)
3. [Dùng cho đúng](#3-dùng-cho-đúng)
4. [Raw type: bóc nhãn khỏi hộp](#4-raw-type-bóc-nhãn-khỏi-hộp)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Đoán kết quả](#6-đoán-kết-quả)
7. [Ví dụ tổng hợp: lịch sử hoàn tác](#7-ví-dụ-tổng-hợp-lịch-sử-hoàn-tác)
8. [Lộ trình 6 bài về Generics](#8-lộ-trình-6-bài-về-generics)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Cô Tư có một **xưởng làm hộp**. Ban đầu cô chỉ làm một loại hộp giấy trơn, **không ghi gì**, đựng gì cũng được. Khách khen tiện lắm.

Rồi có hôm, tiệm bánh nhận về mười cái hộp từ kho. Người thợ thò tay vào hộp thứ bảy lấy bánh, và lôi ra... **một chiếc giày**. Ai bỏ vào? Bỏ lúc nào? Không ai biết. Chuyện xảy ra ở kho từ tuần trước, mà tới hôm nay, ngay trước mặt khách, mới vỡ lở.

Cô Tư sửa lại quy trình. Khuôn hộp vẫn **một khuôn duy nhất**, nhưng trên nắp in sẵn một chỗ trống: `Hộp đựng: ________`. Khách đặt hộp thì **điền nhãn**. Hộp ghi "BÁNH" mà ai bỏ giày vào là **chú bảo vệ ở cửa kho chặn lại ngay**, khỏi đợi tới tiệm bánh.

- Hộp trơn, đựng gì cũng được là hộp chứa **`Object`**.
- Chỗ trống trên nắp là **tham số kiểu** `T`.
- Điền chữ "BÁNH" là viết **`Box<Cake>`**.
- Chú bảo vệ ở cửa kho là **trình biên dịch**.
- Chiếc giày lòi ra trước mặt khách là **`ClassCastException`** lúc chạy.

![Hộp không nhãn lòi ra chiếc giày trước mặt khách, hộp có nhãn thì bị chặn ngay ở cửa kho](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Generics** | Cho phép lớp và phương thức làm việc với "kiểu gì đó" | Khuôn hộp có chỗ trống trên nắp |
| **Tham số kiểu (type parameter)** | Chữ `T` lúc **viết** lớp | Chỗ trống chưa điền |
| **Đối số kiểu (type argument)** | Kiểu thật điền vào lúc **dùng**: `Box<String>` | Chữ "BÁNH" ghi trên nhãn |
| **Diamond** | Cặp `<>` rỗng, để Java tự điền | "Giống tờ đơn bên trái, khỏi ghi lại" |
| **Raw type** | Dùng lớp generic mà bỏ luôn dấu `<>` | Bóc nhãn khỏi hộp |
| **Ép kiểu (cast)** | Tự cam đoan với Java đây là kiểu gì | "Tin tôi đi, trong đó là bánh" |
| **`ClassCastException`** | Cam đoan sai, vỡ lở lúc chạy | Lôi ra chiếc giày |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3, 8 | Hiểu generics để làm gì, viết được lớp đầu tiên |
| **Lần hai** | 2.2, 2.3, 2.4, 7 | Viết được lớp nhiều tham số, record, interface |
| **Khi ôn phỏng vấn** | 4, 5, 6 | Trả lời về raw type và các chi tiết hay bị hỏi |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuyện gì xảy ra khi không có generics?

### 1.1. Hộp đựng gì cũng được

Trước Java 5, muốn viết một lớp đựng được mọi thứ thì chỉ có một cách: đựng **`Object`**, vì mọi lớp đều là con của `Object`.

```java
class Box {
    private Object item;

    void put(Object item) {
        this.item = item;
    }

    Object take() {
        return item;
    }
}

public class Main {
    public static void main(String[] args) {
        Box cakeBox = new Box();
        cakeBox.put("chocolate cake");
        String cake = (String) cakeBox.take();        // phải tự ép kiểu
        System.out.println(cake);

        cakeBox.put(42);                              // bỏ nhầm con số, không ai cản
        try {
            String next = (String) cakeBox.take();    // tới đây mới vỡ
            System.out.println(next);
        } catch (ClassCastException e) {
            System.out.println("surprise at runtime: " + e.getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
chocolate cake
surprise at runtime: ClassCastException
```

Hai cái khổ:

1. Lấy ra lần nào cũng phải **ép kiểu**, vì Java chỉ biết đó là `Object`.
2. Bỏ nhầm thì **không ai báo**. Lỗi nằm ở dòng `put(42)`, nhưng chương trình lại hỏng ở dòng `take()`, có khi cách đó mười file và ba tuần.

### 1.2. Hộp có nhãn

```java
class Box<T> {                                        // T: chỗ trống trên nắp hộp
    private T item;

    void put(T item) {
        this.item = item;
    }

    T take() {
        return item;
    }
}

public class Main {
    public static void main(String[] args) {
        Box<String> cakeBox = new Box<>();            // điền nhãn: String
        cakeBox.put("chocolate cake");
        String cake = cakeBox.take();                 // không cần ép kiểu
        System.out.println(cake.toUpperCase());

        Box<Integer> numberBox = new Box<>();         // cùng một khuôn, nhãn khác
        numberBox.put(42);
        System.out.println(numberBox.take() + 1);
    }
}
```

**Kết quả:**

```text
CHOCOLATE CAKE
43
```

So với lớp cũ, mọi chữ `Object` được thay bằng `T`. Lúc bạn viết `Box<String>`, hãy tưởng tượng Java đọc lại cả lớp và thay `T` thành `String`: `put(String item)`, `String take()`.

![Một khuôn Box của T, điền String thì thành hộp String, điền Integer thì thành hộp Integer](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/01-template.png)

### 1.3. Chú bảo vệ ở cửa kho

```java
class Box<T> {
    private T item;

    void put(T item) {
        this.item = item;
    }
}

public class Main {
    public static void main(String[] args) {
        Box<String> cakeBox = new Box<>();
        cakeBox.put(42);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:12: error: incompatible types: int cannot be converted to String
        cakeBox.put(42);
                    ^
```

Lỗi hiện ra **ngay lúc biên dịch**, đúng dòng bỏ nhầm. Trong IDE thì nó gạch đỏ khi bạn còn chưa gõ xong. Đây là toàn bộ ý nghĩa của generics:

> [!IMPORTANT]
> Generics **dời lỗi từ lúc chạy về lúc biên dịch**. Lỗi phát hiện càng sớm thì càng rẻ.

---

## 2. Tự viết lớp generic

### 2.1. Mổ xẻ cú pháp

![Mổ xẻ dòng class Box của T: chỗ khai báo và các chỗ dùng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/01-anatomy.png)

- Sau tên lớp là `<T>`: đây là chỗ **khai báo** tham số kiểu. Chỉ khai báo một lần.
- Bên trong lớp, `T` dùng được ở hầu hết những chỗ dùng được một kiểu: trường, tham số, kiểu trả về, biến cục bộ.
- Lúc dùng, `<String>` là **điền** kiểu thật vào.

So với phương thức thì dễ nhớ: phương thức có tham số là **giá trị** (`int x`), lớp generic có tham số là **kiểu** (`T`).

### 2.2. Nhiều tham số kiểu

```java
class Pair<A, B> {
    private final A first;
    private final B second;

    Pair(A first, B second) {
        this.first = first;
        this.second = second;
    }

    A first() {
        return first;
    }

    B second() {
        return second;
    }

    Pair<B, A> swap() {                               // đổi chỗ: chú ý thứ tự trong kiểu trả về
        return new Pair<>(second, first);
    }
}

public class Main {
    public static void main(String[] args) {
        Pair<String, Integer> score = new Pair<>("Mai", 9);
        System.out.println(score.first().length() + score.second());

        Pair<Integer, String> swapped = score.swap();
        System.out.println(swapped.first() + " " + swapped.second());
    }
}
```

**Kết quả:**

```text
12
9 Mai
```

Hai chữ thì hai chỗ trống, điền **đúng thứ tự**. `Map<K, V>` chính là một lớp như vậy.

### 2.3. T, E, K, V, R là gì?

Chỉ là **tên**, bạn đặt gì cũng được. Nhưng cả thế giới Java quen dùng một chữ hoa, theo quy ước:

| Chữ | Viết tắt của | Hay gặp ở |
| :--- | :--- | :--- |
| `T` | **T**ype, kiểu bất kỳ | `Optional<T>` |
| `E` | **E**lement, phần tử | `List<E>`, `Set<E>` |
| `K`, `V` | **K**ey, **V**alue | `Map<K, V>` |
| `R` | **R**esult, kết quả | `Function<T, R>` |
| `N` | **N**umber, số | Lớp tính toán |
| `ID` | Kiểu của mã số | `JpaRepository<T, ID>` |

Một chữ hoa giúp phân biệt ngay với lớp thật: thấy `T` là biết "kiểu gì đó", thấy `Order` là biết lớp thật.

### 2.4. Record, interface và kế thừa

```java
import java.util.List;

record Page<T>(List<T> items, int number, int totalPages) {          // record generic
    boolean hasNext() {
        return number < totalPages;
    }
}

interface Formatter<T> {                                             // interface generic
    String format(T value);
}

class MoneyFormatter implements Formatter<Integer> {                 // điền kiểu lúc cài đặt
    public String format(Integer value) {                            // T đã thành Integer
        return value + " VND";
    }
}

class QuotedFormatter<T> implements Formatter<T> {                   // hoặc chuyền tiếp chỗ trống
    public String format(T value) {
        return "\"" + value + "\"";
    }
}

public class Main {
    public static void main(String[] args) {
        Page<String> page = new Page<>(List.of("tea", "cake"), 1, 3);
        System.out.println(page.items().get(0) + " " + page.hasNext());

        System.out.println(new MoneyFormatter().format(35000));
        System.out.println(new QuotedFormatter<String>().format("tea"));
    }
}
```

**Kết quả:**

```text
tea true
35000 VND
"tea"
```

Khi một lớp cài đặt interface generic, nó có hai lựa chọn: **điền luôn** kiểu thật (`implements Formatter<Integer>`), hoặc **chuyền tiếp** chỗ trống cho người dùng lớp mình (`class X<T> implements Formatter<T>`). Kế thừa một lớp generic cũng y như vậy. Bạn đã gặp cách thứ nhất khi viết [`implements Comparable<Student>`](../oop/08-interface.md#9-interface-generic).

---

## 3. Dùng cho đúng

### 3.1. Dấu <> rỗng

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, List<Integer>> oldStyle = new HashMap<String, List<Integer>>();     // trước Java 7
        Map<String, List<Integer>> modern = new HashMap<>();                         // Java tự điền theo bên trái
        var withVar = new HashMap<String, List<Integer>>();                           // var: phải ghi đủ bên phải

        modern.computeIfAbsent("Mai", k -> new ArrayList<>()).add(9);
        System.out.println(oldStyle + " " + modern + " " + withVar);

        var trap = new ArrayList<>();                                                // không ai nói kiểu gì
        trap.add("text");
        trap.add(42);                                                                // thành ArrayList<Object>
        System.out.println(trap);
    }
}
```

**Kết quả:**

```text
{} {Mai=[9]} {}
[text, 42]
```

Quy tắc: kiểu phải được ghi **ít nhất ở một bên**. Ghi bên trái thì bên phải để `<>`. Dùng `var` thì phải ghi bên phải. Bỏ cả hai thì ra `ArrayList<Object>`, tức là quay về cái hộp không nhãn.

### 3.2. Không có List của int

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<int> numbers = List.of(1, 2, 3);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:5: error: unexpected type
        List<int> numbers = List.of(1, 2, 3);
             ^
  required: reference
  found:    int
```

`T` chỉ nhận **kiểu tham chiếu** (lớp, interface, mảng, enum), không nhận kiểu nguyên thủy. Dùng lớp bọc: `Integer`, `Double`, `Boolean`, `Character`. Java tự đổi qua lại giữa `int` và `Integer`:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> numbers = new ArrayList<>();
        numbers.add(5);                               // int tự gói thành Integer
        int first = numbers.get(0);                   // Integer tự mở ra thành int
        System.out.println(first + 1);

        numbers.add(null);                            // Integer thì chứa được null
        try {
            int second = numbers.get(1);              // mở null ra thành int
            System.out.println(second);
        } catch (NullPointerException e) {
            System.out.println("cannot unbox null");
        }
    }
}
```

**Kết quả:**

```text
6
cannot unbox null
```

---

## 4. Raw type: bóc nhãn khỏi hộp

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 4.1. Trông vẫn chạy

Vì phải tương thích với code cũ từ trước Java 5, Java vẫn cho viết `List` trần, không có `<>`. Cách viết đó gọi là **raw type**:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>();
        List raw = names;                             // bóc nhãn
        raw.add(42);                                  // không ai cản nữa
        String first = names.get(0);                  // vỡ ở đây, dòng này nhìn hoàn toàn vô tội
        System.out.println(first);
    }
}
```

```console
$ javac Main.java
Note: Main.java uses unchecked or unsafe operations.
Note: Recompile with -Xlint:unchecked for details.
$ java Main
Exception in thread "main" java.lang.ClassCastException: class java.lang.Integer cannot be cast to class java.lang.String (java.lang.Integer and java.lang.String are in module java.base of loader 'bootstrap')
	at Main.main(Main.java:9)
```

Biên dịch **vẫn qua**, chỉ có một lời nhắc rất dễ bỏ qua. Chạy thì hỏng ở một dòng không hề có dấu ép kiểu nào.

Muốn thấy rõ hơn thì bật cờ `-Xlint:unchecked`:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List raw = new ArrayList<String>();
        raw.add(42);
    }
}
```

```console
$ javac -Xlint:unchecked Main.java
Main.java:7: warning: [unchecked] unchecked call to add(E) as a member of the raw type List
        raw.add(42);
               ^
  where E is a type-variable:
    E extends Object declared in interface List
1 warning
```

> [!WARNING]
> Thấy chữ **unchecked** nghĩa là: "từ đây trở đi tôi không bảo đảm nữa". Đừng làm ngơ. Trong code mới, **không bao giờ** dùng raw type.

### 4.2. `List`, `List<Object>` và `List<?>`

Ba thứ này trông giống nhau nhưng khác hẳn:

| Viết | Nghĩa | Có được bảo vệ không |
| :--- | :--- | :--- |
| `List` | "Tôi không quan tâm generics" | **Không** |
| `List<Object>` | "Hộp này cố ý đựng mọi thứ" | Có |
| `List<?>` | "Hộp có nhãn, nhưng tôi không biết nhãn gì" | Có |

Khi thật sự không cần biết kiểu, dùng `List<?>`, học ở [bài 4](./04-wildcards.md).

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Biến static không dùng được T

```java
class Box<T> {
    static T shared;
}

public class Main {
}
```

**Lỗi biên dịch:**

```text
Main.java:2: error: non-static type variable T cannot be referenced from a static context
    static T shared;
           ^
```

`static` thuộc về **lớp**, mà cả `Box<String>` lẫn `Box<Integer>` chỉ có **một** lớp `Box`. Vậy `shared` là `String` hay `Integer`? Không trả lời được, nên Java cấm.

### 5.2. Box của String và Box của Integer có phải hai lớp không?

```java
class Box<T> {
    static int created = 0;

    Box() {
        created++;
    }
}

public class Main {
    public static void main(String[] args) {
        Box<String> a = new Box<>();
        Box<Integer> b = new Box<>();
        System.out.println(a.getClass() == b.getClass());
        System.out.println(Box.created);
    }
}
```

**Kết quả:**

```text
true
2
```

Không. Chỉ có **một** lớp `Box` duy nhất. Nhãn chỉ tồn tại lúc biên dịch, tới lúc chạy thì bị bóc đi. Đó là **xóa kiểu** (type erasure), cả [bài 5](./05-type-erasure.md) nói về nó.

### 5.3. Trong lớp Box, gọi được phương thức gì trên T?

Chỉ những phương thức của `Object`: `toString`, `equals`, `hashCode`. Java không biết `T` sẽ là gì nên không dám cho gọi `item.length()`. Muốn gọi nhiều hơn thì phải **giới hạn** `T`, học ở [bài 3](./03-bounded-types.md).

### 5.4. Một lớp nên có bao nhiêu tham số kiểu?

Một hoặc hai là bình thường. Từ ba trở lên thì người đọc bắt đầu khổ, thường là dấu hiệu nên tách lớp hoặc tạo một `record` có tên rõ ràng.

---

## 6. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 6.1. Cộng hay nối?

```java
class Box<T> {
    final T item;

    Box(T item) {
        this.item = item;
    }
}

public class Main {
    public static void main(String[] args) {
        Box<Integer> a = new Box<>(1);
        Box<String> b = new Box<>("1");
        System.out.println(a.item + 1);
        System.out.println(b.item + 1);
    }
}
```

**Kết quả:**

```text
2
11
```

Cùng một lớp `Box`, nhưng Java nhớ nhãn của từng hộp nên biết lúc nào là cộng số, lúc nào là nối chuỗi.

### 6.2. Hộp trong hộp

```java
class Box<T> {
    final T item;

    Box(T item) {
        this.item = item;
    }
}

public class Main {
    public static void main(String[] args) {
        Box<Box<String>> gift = new Box<>(new Box<>("ring"));
        System.out.println(gift.item.item.length());
    }
}
```

**Kết quả:**

```text
4
```

`T` có thể là chính một kiểu generic khác. `gift.item` là `Box<String>`, thêm `.item` nữa là `String`.

### 6.3. remove trên List của Integer

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(List.of(10, 20, 30));
        list.remove(1);
        System.out.println(list);
        list.remove(Integer.valueOf(10));
        System.out.println(list);
    }
}
```

**Kết quả:**

```text
[10, 30]
[30]
```

`remove(int)` xóa theo **vị trí**, `remove(Object)` xóa theo **giá trị**. Truyền `1` thì khớp đúng kiểu `int` trước, nên xóa vị trí số 1.

---

## 7. Ví dụ tổng hợp: lịch sử hoàn tác

Trình soạn thảo cần Ctrl+Z cho **văn bản**. Trò chơi cần quay lại **nước cờ** trước. Ứng dụng vẽ cần quay lại **hình** trước. Cùng một ý tưởng, chỉ khác kiểu dữ liệu, nên viết **một lần** cho tất cả:

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.List;
import java.util.function.UnaryOperator;

class History<T> {
    private final Deque<T> past = new ArrayDeque<>();
    private final Deque<T> future = new ArrayDeque<>();
    private final int limit;
    private T current;

    History(T start, int limit) {
        this.current = start;
        this.limit = limit;
    }

    T current() {
        return current;
    }

    void change(UnaryOperator<T> edit) {                 // nhận trạng thái cũ, trả về trạng thái mới
        past.push(current);
        if (past.size() > limit) {
            past.removeLast();                           // chỉ nhớ một số bước nhất định
        }
        current = edit.apply(current);
        future.clear();                                  // sửa mới thì không còn đường "làm lại"
    }

    boolean undo() {
        if (past.isEmpty()) {
            return false;
        }
        future.push(current);
        current = past.pop();
        return true;
    }

    boolean redo() {
        if (future.isEmpty()) {
            return false;
        }
        past.push(current);
        current = future.pop();
        return true;
    }
}

record Point(int x, int y) {
    Point move(int dx, int dy) {
        return new Point(x + dx, y + dy);
    }
}

public class Main {
    public static void main(String[] args) {
        History<String> text = new History<>("", 10);                  // cho văn bản
        for (String word : List.of("I", " like", " tea")) {
            text.change(old -> old + word);
        }
        text.undo();
        text.undo();
        text.redo();
        System.out.println("[" + text.current() + "]");

        History<Point> game = new History<>(new Point(0, 0), 2);       // cho trò chơi, chỉ nhớ 2 bước
        for (int i = 0; i < 5; i++) {
            game.change(p -> p.move(1, 0));
        }
        int steps = 0;
        while (game.undo()) {
            steps++;
        }
        System.out.println(game.current() + " after " + steps + " undos");
    }
}
```

**Kết quả:**

```text
[I like]
Point[x=3, y=0] after 2 undos
```

Lớp `History` không biết gì về văn bản hay trò chơi. Nó chỉ biết "trạng thái kiểu gì đó". Đây là dấu hiệu của một lớp nên viết generic: **phần logic không phụ thuộc vào kiểu dữ liệu**.

(Để ý: cách này an toàn vì `String` và `record` [không sửa được](../strings/01-string-basics.md). Nếu `T` là một đối tượng sửa được, lịch sử sẽ hỏng khi ai đó sửa trạng thái cũ.)

---

## 8. Lộ trình 6 bài về Generics

![Lộ trình sáu bài: viết, giới hạn, linh hoạt, hiểu bên trong, dùng thật](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/01-roadmap.png)

| Bài | Bạn sẽ trả lời được |
| :--- | :--- |
| **1. Lớp generic** | Generics sinh ra để làm gì? |
| [2. Phương thức generic](./02-generic-methods.md) | Chữ `<T>` đứng trước kiểu trả về nghĩa là gì? |
| [3. Giới hạn kiểu](./03-bounded-types.md) | `<T extends Comparable<T>>` đọc thế nào? |
| [4. Wildcard](./04-wildcards.md) | Vì sao `List<Dog>` không phải là `List<Animal>`? |
| [5. Xóa kiểu](./05-type-erasure.md) | Vì sao không viết được `new T()`? |
| [6. Dùng trong dự án thật](./06-best-practices.md) | `ApiResponse<T>`, `Repository<T, ID>` viết ra sao? |

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Viết `List names = new ArrayList();` | Raw type, mất hết bảo vệ. Ghi `List<String>` |
| 2 | Viết `List<int>` | Không biên dịch. Dùng `List<Integer>` |
| 3 | `var list = new ArrayList<>();` | Thành `ArrayList<Object>`. Với `var` phải ghi kiểu bên phải |
| 4 | Dùng `T` cho trường `static` | Không biên dịch |
| 5 | Bỏ qua cảnh báo `unchecked` | Lỗi nổ ở một dòng khác, rất khó tìm |
| 6 | Quên `<>` khi tạo: `new Box("x")` | Vẫn là raw type. Phải `new Box<>("x")` |
| 7 | Đặt tên tham số kiểu trùng tên lớp thật, như `class Box<String>` | `String` bên trong không còn là `java.lang.String` nữa. Dùng một chữ hoa |
| 8 | Biến lớp thành generic trong khi chỉ dùng với một kiểu | Phức tạp vô ích |

Lỗi số 7 trông rất kỳ lạ khi gặp lần đầu:

```java
class Box<String> {                                   // String ở đây là TÊN của tham số kiểu
    int size(String item) {
        return item.length();
    }
}

public class Main {
}
```

**Lỗi biên dịch:**

```text
Main.java:3: error: cannot find symbol
        return item.length();
                   ^
  symbol:   method length()
  location: variable item of type String
  where String is a type-variable:
    String extends Object declared in class Box
```

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Generics** cho phép viết một lần, dùng cho nhiều kiểu, và **bắt lỗi lúc biên dịch**.
> - `class Box<T>`: khai báo chỗ trống. `Box<String>`: điền vào.
> - `T` type, `E` element, `K` `V` key value, `R` result: chỉ là quy ước đặt tên.
> - Ghi kiểu một bên là đủ: `List<String> a = new ArrayList<>();`.
> - Chỉ nhận kiểu tham chiếu: `Integer` chứ không phải `int`.
> - **Raw type** là bóc nhãn khỏi hộp, đừng bao giờ dùng.
> - Lúc chạy chỉ có một lớp `Box`, dù điền bao nhiêu kiểu.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Ngăn kéo

Viết `Drawer<T>`: `put(T)` bỏ vào (đang có đồ thì ném `IllegalStateException`), `take()` lấy ra và ngăn kéo thành trống (đang trống thì trả về `Optional.empty()`), `isEmpty()`.

**Kết quả cần in ra:**

```text
true Optional.empty
drawer already has socks
Optional[socks] true
```

<details>
<summary><b>Gợi ý</b></summary>

Một trường `private T item`, `null` nghĩa là trống. `take()` giữ lại giá trị cũ vào biến cục bộ, gán `item = null`, rồi trả về `Optional.ofNullable(old)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Objects;
import java.util.Optional;

class Drawer<T> {
    private T item;

    void put(T newItem) {
        if (item != null) {
            throw new IllegalStateException("drawer already has " + item);
        }
        item = Objects.requireNonNull(newItem);
    }

    Optional<T> take() {
        T old = item;
        item = null;
        return Optional.ofNullable(old);
    }

    boolean isEmpty() {
        return item == null;
    }
}

public class Main {
    public static void main(String[] args) {
        Drawer<String> d = new Drawer<>();
        System.out.println(d.isEmpty() + " " + d.take());
        d.put("socks");
        try {
            d.put("book");
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
        System.out.println(d.take() + " " + d.isEmpty());
    }
}
```

</details>

### 11.2. Vừa: Ngăn xếp tự viết

Viết `MyStack<E>` bằng các nút nối nhau (không dùng collection có sẵn): `push`, `pop`, `peek`, `size`. Rỗng mà `pop` hay `peek` thì ném `NoSuchElementException`.

**Kết quả cần in ra:**

```text
50, left 1, top 10
stack is empty
```

<details>
<summary><b>Gợi ý</b></summary>

Một `record Node<E>(E value, Node<E> next)` nằm bên trong. `push` là tạo nút mới trỏ tới nút đang ở đỉnh.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.NoSuchElementException;

class MyStack<E> {
    private record Node<E>(E value, Node<E> next) { }

    private Node<E> top;
    private int size;

    void push(E value) {
        top = new Node<>(value, top);
        size++;
    }

    E peek() {
        if (top == null) {
            throw new NoSuchElementException("stack is empty");
        }
        return top.value();
    }

    E pop() {
        E value = peek();
        top = top.next();
        size--;
        return value;
    }

    int size() {
        return size;
    }
}

public class Main {
    public static void main(String[] args) {
        MyStack<Integer> numbers = new MyStack<>();
        for (int i = 1; i <= 3; i++) {
            numbers.push(i * 10);
        }
        int sum = numbers.pop() + numbers.pop();
        System.out.println(sum + ", left " + numbers.size() + ", top " + numbers.peek());

        try {
            new MyStack<String>().pop();
        } catch (NoSuchElementException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

`Node<E>` là record lồng bên trong nên nó là `static`, và chữ `E` của nó là một tham số **riêng**, không phải `E` của `MyStack`. Vì vậy phải khai báo lại `<E>`. Đặt tên khác cũng được.

</details>

### 11.3. Khó: Bộ nhớ đệm có giới hạn

Viết `LimitedCache<K, V>`: tạo với sức chứa và một hàm tải `Function<K, V>`. `get(key)` có sẵn thì trả về ngay, chưa có thì gọi hàm tải. Đầy thì bỏ phần tử **lâu nhất chưa được dùng**. Đếm số lần phải tải.

**Kết quả cần in ra:**

```text
{tea=3, milk=4}, loads 3
### ###, loads 1
```

<details>
<summary><b>Gợi ý</b></summary>

`LinkedHashMap` với `accessOrder = true` tự đưa phần tử vừa dùng về cuối ([bài LinkedHashMap](../collections/15-linked-hash-map.md)). Phần tử đầu tiên là phần tử lâu nhất chưa dùng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Iterator;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.function.Function;

class LimitedCache<K, V> {
    private final Map<K, V> data = new LinkedHashMap<>(16, 0.75f, true);     // true: xếp theo lần dùng gần nhất
    private final int capacity;
    private final Function<K, V> loader;
    private int loads;

    LimitedCache(int capacity, Function<K, V> loader) {
        this.capacity = capacity;
        this.loader = loader;
    }

    V get(K key) {
        V value = data.get(key);
        if (value == null) {
            value = loader.apply(key);
            loads++;
            data.put(key, value);
            if (data.size() > capacity) {
                Iterator<K> oldest = data.keySet().iterator();
                oldest.next();
                oldest.remove();
            }
        }
        return value;
    }

    int loads() {
        return loads;
    }

    @Override
    public String toString() {
        return data.toString();
    }
}

public class Main {
    public static void main(String[] args) {
        LimitedCache<String, Integer> lengths = new LimitedCache<>(2, String::length);
        lengths.get("tea");
        lengths.get("coffee");
        lengths.get("tea");                 // có sẵn, và trở thành "mới dùng"
        lengths.get("milk");                // đầy: bỏ coffee
        System.out.println(lengths + ", loads " + lengths.loads());

        LimitedCache<Integer, String> words = new LimitedCache<>(5, n -> "#".repeat(n));
        System.out.println(words.get(3) + " " + words.get(3) + ", loads " + words.loads());
    }
}
```

Một lớp, dùng được cho `String` sang `Integer` lẫn `Integer` sang `String`. Đó là giá trị của hai chữ `K`, `V`.

</details>

---

## 12. Câu hỏi ôn tập

### Vì sao

<details>
<summary><b>Câu 1:</b> Generics giải quyết vấn đề gì?</summary>

Viết một lớp dùng cho nhiều kiểu mà trình biên dịch vẫn kiểm tra được kiểu, không phải ép kiểu tay.

</details>

<details>
<summary><b>Câu 2:</b> Trước khi có generics, người ta làm lớp "đựng gì cũng được" bằng cách nào?</summary>

Dùng kiểu `Object`, rồi ép kiểu khi lấy ra. Ví dụ `Object o = box.get(); String s = (String) o;`. Trình biên dịch tin lời bạn, nên ép nhầm thì tới lúc chạy mới nổ.

</details>

<details>
<summary><b>Câu 3:</b> Cách dùng <code>Object</code> có hai nhược điểm gì?</summary>

Phải ép kiểu mỗi lần lấy, và bỏ nhầm kiểu thì tới lúc chạy mới lỗi.

</details>

<details>
<summary><b>Câu 4:</b> Bỏ nhầm kiểu vào <code>Box&lt;String&gt;</code> thì lỗi xuất hiện lúc nào?</summary>

Lúc biên dịch. Ví dụ `Box<String> b = new Box<>(42);` bị báo ngay `incompatible types`, chưa chạy dòng nào.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao lỗi lúc biên dịch tốt hơn lỗi lúc chạy?</summary>

Phát hiện ngay tại dòng sai, trước khi tới tay người dùng. Lỗi lúc chạy có thể nằm im nhiều tháng rồi mới nổ trên máy của khách, và nổ ở một dòng khác xa chỗ sai.

</details>

<details>
<summary><b>Câu 6:</b> Generics có từ Java mấy?</summary>

Java 5. Cùng đợt với autoboxing, `enum`, varargs và vòng `for` kiểu `for (String s : list)`.

</details>

### Cú pháp

<details>
<summary><b>Câu 7:</b> Trong <code>class Box&lt;T&gt;</code>, <code>T</code> gọi là gì?</summary>

Tham số kiểu (type parameter). Nó là một chỗ trống, giống ô "tên người nhận" in sẵn trên phiếu gửi hàng, chưa ghi gì vào.

</details>

<details>
<summary><b>Câu 8:</b> Trong <code>Box&lt;String&gt;</code>, <code>String</code> gọi là gì?</summary>

Đối số kiểu (type argument), kiểu thật được điền vào. Hai từ này giống cặp "tham số" và "đối số" của phương thức: cái khai báo và cái truyền vào.

</details>

<details>
<summary><b>Câu 9:</b> <code>E</code>, <code>K</code>, <code>V</code>, <code>R</code> thường là viết tắt của gì?</summary>

Element, Key, Value, Result. Vì vậy đọc `Map<K, V>` là hiểu ngay khóa và giá trị, đọc `List<E>` là danh sách các phần tử.

</details>

<details>
<summary><b>Câu 10:</b> Có bắt buộc phải đặt tên tham số kiểu là một chữ hoa không?</summary>

Không, nhưng đó là quy ước giúp phân biệt với lớp thật. Một vài thư viện dùng tên dài như `TItem`. Đặt tên trùng lớp thật, ví dụ `class Box<String>`, thì hợp lệ nhưng cực kỳ dễ nhầm.

</details>

<details>
<summary><b>Câu 11:</b> Viết lớp có hai tham số kiểu thế nào?</summary>

`class Pair<A, B>`, dùng là `Pair<String, Integer>`. Hai chỗ trống độc lập với nhau, điền cùng một kiểu cũng được: `Pair<String, String>`.

</details>

<details>
<summary><b>Câu 12:</b> Record và interface có generic được không?</summary>

Có, ví dụ `record Page<T>(...)`, `interface Formatter<T>`. Riêng `enum` thì không thể generic, và lớp kế thừa `Throwable` cũng không.

</details>

<details>
<summary><b>Câu 13:</b> Lớp cài đặt <code>Formatter&lt;T&gt;</code> có mấy lựa chọn với <code>T</code>?</summary>

Hai: điền kiểu thật, hoặc chuyền tiếp bằng chính tham số kiểu của mình.

</details>

### Sử dụng

<details>
<summary><b>Câu 14:</b> Diamond là gì?</summary>

Cặp `<>` rỗng ở bên phải, Java tự suy ra kiểu từ bên trái. Có từ Java 7.

</details>

<details>
<summary><b>Câu 15:</b> <code>var list = new ArrayList&lt;&gt;();</code> ra kiểu gì?</summary>

`ArrayList<Object>`. Bên trái không ghi gì, bên phải `<>` để trống, nên Java không có manh mối nào và lấy `Object`. Dùng `var` thì phải ghi kiểu ở bên phải: `new ArrayList<String>()`.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao không viết được <code>List&lt;int&gt;</code>?</summary>

Generics chỉ nhận kiểu tham chiếu. Dùng `List<Integer>`. Lý do sâu hơn: lúc chạy `T` trở thành `Object`, mà `int` không phải là đối tượng.

</details>

<details>
<summary><b>Câu 17:</b> Autoboxing là gì?</summary>

Java tự gói `int` thành `Integer` và ngược lại. Nhờ vậy viết được `list.add(5)` và `int x = list.get(0)`. Tiện, nhưng mỗi lần gói có thể tạo một đối tượng, nên vòng lặp hàng chục triệu lần thì nên dùng `int[]`.

</details>

<details>
<summary><b>Câu 18:</b> Lấy <code>null</code> từ <code>List&lt;Integer&gt;</code> gán vào <code>int</code> thì sao?</summary>

Ném `NullPointerException`. Java âm thầm gọi `intValue()` trên `null`. Hay gặp nhất với `int n = map.get(key)` khi khóa không tồn tại.

</details>

<details>
<summary><b>Câu 19:</b> <code>Box&lt;Box&lt;String&gt;&gt;</code> có hợp lệ không?</summary>

Có. Đối số kiểu có thể là một kiểu generic khác. Đọc từ ngoài vào: hộp chứa một cái hộp chứa chuỗi. Trong thực tế hay gặp `Map<String, List<Order>>`.

</details>

<details>
<summary><b>Câu 20:</b> <code>list.remove(1)</code> trên <code>List&lt;Integer&gt;</code> xóa gì?</summary>

Phần tử ở vị trí số 1. Muốn xóa giá trị 1 thì `remove(Integer.valueOf(1))`.

</details>

### Raw type

<details>
<summary><b>Câu 21:</b> Raw type là gì?</summary>

Dùng lớp generic mà không ghi `<>`, như `List`. Java hiểu là "danh sách không rõ kiểu", tắt hết kiểm tra và lấy phần tử ra luôn là `Object`.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao Java vẫn cho phép raw type?</summary>

Để tương thích với code viết trước Java 5. Hàng triệu dòng code cũ viết `List` trần vẫn phải chạy được trên Java mới. Code mới thì không có lý do gì để viết như vậy.

</details>

<details>
<summary><b>Câu 23:</b> Raw type nguy hiểm ở đâu?</summary>

Bỏ được sai kiểu vào, và lỗi nổ ở chỗ khác lúc chạy. Dòng `list.add(42)` chạy êm, tới dòng `String s = names.get(0)` ở một file khác mới ném `ClassCastException`.

</details>

<details>
<summary><b>Câu 24:</b> Cảnh báo <code>unchecked</code> nghĩa là gì?</summary>

Trình biên dịch không còn bảo đảm được an toàn kiểu ở chỗ đó.

</details>

<details>
<summary><b>Câu 25:</b> <code>List</code> và <code>List&lt;Object&gt;</code> khác nhau thế nào?</summary>

`List` tắt kiểm tra kiểu. `List<Object>` là danh sách cố ý chứa mọi loại, vẫn được kiểm tra.

</details>

<details>
<summary><b>Câu 26:</b> Quên <code>&lt;&gt;</code> trong <code>new Box("x")</code> thì sao?</summary>

Đó là raw type, có cảnh báo và mất bảo vệ. Thêm hai ký tự `<>` là đủ: `new Box<>("x")`.

</details>

### Đào sâu

<details>
<summary><b>Câu 27:</b> Vì sao trường <code>static</code> không dùng được <code>T</code>?</summary>

`static` dùng chung cho cả lớp, mà mỗi đối tượng có thể có `T` khác nhau.

</details>

<details>
<summary><b>Câu 28:</b> <code>new Box&lt;String&gt;().getClass() == new Box&lt;Integer&gt;().getClass()</code> ra gì?</summary>

`true`, vì lúc chạy chỉ có một lớp `Box`. Thông tin `String` hay `Integer` chỉ có lúc biên dịch, sau đó bị xóa đi. [Bài 5](./05-type-erasure.md) nói kỹ chuyện này.

</details>

<details>
<summary><b>Câu 29:</b> Trong lớp <code>Box&lt;T&gt;</code>, gọi được những phương thức nào trên biến kiểu <code>T</code>?</summary>

Chỉ phương thức của `Object`, trừ khi có giới hạn cho `T`. Tức là `equals`, `hashCode`, `toString`, vì kiểu nào cũng có. Muốn gọi thêm thì giới hạn `T`, xem [bài 3](./03-bounded-types.md).

</details>

<details>
<summary><b>Câu 30:</b> Dấu hiệu nào cho thấy một lớp nên viết generic?</summary>

Logic của nó giống hệt nhau cho nhiều kiểu dữ liệu và không phụ thuộc vào kiểu cụ thể.

</details>

---

| [« Phần Collections: Iterator](../collections/17-iterator.md) | [Về đầu trang](#bài-1-lớp-generic-generic-classes) | [Bài 2: Phương thức generic »](./02-generic-methods.md) |
| :--- | :---: | ---: |
