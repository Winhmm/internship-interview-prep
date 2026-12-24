# Bài 2: Bốn khuôn hàm có sẵn (Functional Interface)

> **Java Core · Lambda và Stream · Bài 2/9**
>
> Ở bài 1, muốn có chỗ dán tờ giấy dặn việc, ta phải tự viết `interface Rule`, `interface Doubler`, `interface Task`. Dự án nào cũng tự viết thì loạn. Java đã làm sẵn hơn 40 cái trong gói `java.util.function`. Nghe nhiều, nhưng chỉ cần hiểu **bốn** cái, phần còn lại suy ra được từ cái tên. Toàn bộ Stream được xây từ bốn cái này.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt `Predicate`, `Function`, `Consumer`, `Supplier`
- [x] Suy ra công dụng của `BiFunction`, `UnaryOperator`, `ToIntFunction`... từ tên gọi
- [x] Ghép nhiều hàm nhỏ thành một: `and`, `or`, `negate`, `andThen`, `compose`
- [x] Viết hàm nhận hàm, và hàm trả về hàm
- [x] Biết khi nào nên tự tạo functional interface
- [x] Đọc được chữ ký như `Predicate<? super T>` mà không hoảng

**Bản đồ bài học:**

```mermaid
mindmap
  root((Functional interface))
    Bốn khuôn
      Predicate hỏi có hay không
      Function biến đổi
      Consumer nhận rồi làm
      Supplier cung cấp
    Biến thể
      Bi là hai tham số
      Operator là cùng kiểu
      Int Long Double tránh đóng hộp
    Ghép hàm
      and or negate
      andThen compose
      identity
    Hàm bậc cao
      Nhận hàm
      Trả về hàm
    Tự tạo
      Ba tham số
      Ném checked
      Cần cái tên rõ nghĩa
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ bốn nhân viên trong tiệm bánh: **người kiểm tra**, **thợ làm bánh**, **người giao hàng**, **người cung cấp nguyên liệu**.
> 2. Khi dạy, hỏi hai câu: "có **nhận vào** gì không?" và "có **đưa ra** gì không?". Bốn tổ hợp trả lời chính là bốn khuôn.
> 3. Thấy kiểu lạ như `ToIntBiFunction`, đừng tra. Tách tên ra mà đọc: To-Int (ra `int`), Bi (hai tham số), Function (biến đổi).

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Lambda](./01-lambda-expressions.md) và [Generics](../generics/01-generic-classes.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bốn khuôn chính](#1-bốn-khuôn-chính)
2. [Đọc tên là hiểu: các biến thể](#2-đọc-tên-là-hiểu-các-biến-thể)
3. [Bản dành cho số nguyên thủy](#3-bản-dành-cho-số-nguyên-thủy)
4. [Ghép hàm nhỏ thành hàm lớn](#4-ghép-hàm-nhỏ-thành-hàm-lớn)
5. [Hàm nhận hàm, hàm trả về hàm](#5-hàm-nhận-hàm-hàm-trả-về-hàm)
6. [Khi nào tự tạo?](#6-khi-nào-tự-tạo)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: bộ kiểm tra dữ liệu](#9-ví-dụ-tổng-hợp-bộ-kiểm-tra-dữ-liệu)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm bánh của chú Tâm có bốn người, mỗi người đúng một việc:

- **Chị Hỏi** đứng ở cửa kho. Đưa cho chị một quả trứng, chị nói "được" hoặc "không". Chị không làm gì quả trứng cả.
- **Anh Biến** là thợ bánh. Đưa anh bột, anh trả lại bánh. Đưa vào một thứ, nhận về **thứ khác**.
- **Cô Nhận** giao hàng. Đưa cô cái bánh, cô mang đi. Cô không trả lại bạn gì hết.
- **Bác Cấp** ở vườn. Bạn chẳng đưa bác thứ gì, chỉ gọi là bác đưa ra một rổ trứng.

Chú Tâm nhận ra: **việc nào trong tiệm cũng chỉ thuộc một trong bốn kiểu này**. Muốn thuê người thay ca, chú chỉ cần nói "tôi cần một người kiểu chị Hỏi", không cần viết bản mô tả công việc mới.

- Chị Hỏi là **`Predicate`**.
- Anh Biến là **`Function`**.
- Cô Nhận là **`Consumer`**.
- Bác Cấp là **`Supplier`**.

![Bốn nhân viên tiệm bánh: người kiểm tra, thợ làm bánh, người giao hàng, người cung cấp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`Predicate<T>`** | Nhận `T`, trả về `boolean` | Chị Hỏi |
| **`Function<T, R>`** | Nhận `T`, trả về `R` | Anh Biến |
| **`Consumer<T>`** | Nhận `T`, không trả về | Cô Nhận |
| **`Supplier<T>`** | Không nhận, trả về `T` | Bác Cấp |
| **Đóng hộp (boxing)** | Bọc `int` thành `Integer` | Cho đồng xu vào phong bì |
| **Ghép hàm (composition)** | Đầu ra hàm này là đầu vào hàm kia | Dây chuyền hai thợ |
| **Hàm bậc cao** | Hàm nhận hoặc trả về hàm khác | Quản lý, người giao việc cho người khác |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4.1, 4.2 | Dùng được bốn khuôn và ghép chúng lại |
| **Lần hai** | 3, 4.3, 5, 6, 9 | Viết được hàm nhận hàm, tránh đóng hộp thừa |
| **Khi ôn phỏng vấn** | 7, 8 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bốn khuôn chính

### 1.1. Hai câu hỏi, bốn kiểu

| | **Có đưa ra** | **Không đưa ra** |
| :--- | :--- | :--- |
| **Có nhận vào** | `Function` (hoặc `Predicate` nếu đưa ra `boolean`) | `Consumer` |
| **Không nhận vào** | `Supplier` | `Runnable` |

![Bảng hai chiều: nhận vào hay không, đưa ra hay không](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/02-table.png)

```java
import java.util.function.Consumer;
import java.util.function.Function;
import java.util.function.Predicate;
import java.util.function.Supplier;

public class Main {
    public static void main(String[] args) {
        Supplier<String> farm = () -> "egg";                      // không nhận, đưa ra String
        Predicate<String> check = s -> s.startsWith("e");         // nhận String, đưa ra boolean
        Function<String, Integer> weigh = s -> s.length() * 20;   // nhận String, đưa ra Integer
        Consumer<Integer> deliver = g -> System.out.println("deliver " + g + " grams");

        String item = farm.get();
        System.out.println(item + " ok? " + check.test(item));
        int grams = weigh.apply(item);
        deliver.accept(grams);
    }
}
```

**Kết quả:**

```text
egg ok? true
deliver 60 grams
```

Mỗi khuôn có một tên phương thức riêng, đây là thứ cần nhớ:

| Khuôn | Gọi bằng | Nghĩa đen |
| :--- | :--- | :--- |
| `Predicate<T>` | `test(t)` | thử |
| `Function<T, R>` | `apply(t)` | áp dụng |
| `Consumer<T>` | `accept(t)` | nhận lấy |
| `Supplier<T>` | `get()` | lấy ra |
| `Runnable` | `run()` | chạy |

### 1.2. Bạn đã dùng chúng rồi

Nhìn lại những phương thức ở bài 1, giờ bạn đọc được chữ ký thật:

| Phương thức | Tham số thật sự | Vì sao là khuôn đó |
| :--- | :--- | :--- |
| `list.removeIf` | `Predicate` | Hỏi: xóa không? |
| `list.forEach` | `Consumer` | Nhận phần tử, làm gì đó |
| `list.replaceAll` | `UnaryOperator` | Đổi phần tử thành phần tử cùng kiểu |
| `map.computeIfAbsent` | `Function` | Từ khóa làm ra giá trị |
| `optional.orElseGet` | `Supplier` | Không có gì để đưa, chỉ xin một giá trị |

Từ nay gặp phương thức lạ trong IntelliJ, chỉ cần nhìn kiểu tham số là biết phải viết lambda dạng nào.

### 1.3. Nhớ thứ tự của Function

`Function<String, Integer>`: chữ **trước** là đầu vào, chữ **sau** là đầu ra. Viết ngược thì sao?

```java
import java.util.function.Function;

public class Main {
    public static void main(String[] args) {
        Function<Integer, String> length = s -> s.length();
        System.out.println(length.apply("java"));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:5: error: cannot find symbol
        Function<Integer, String> length = s -> s.length();
                                                 ^
  symbol:   method length()
  location: variable s of type Integer
Main.java:6: error: incompatible types: String cannot be converted to Integer
        System.out.println(length.apply("java"));
                                        ^
```

Máy tưởng `s` là `Integer`, mà `Integer` không có `length()`. Khi gặp lỗi `cannot find symbol` khó hiểu trong lambda, hãy kiểm tra thứ tự này trước.

---

## 2. Đọc tên là hiểu: các biến thể

### 2.1. Hai tham số: thêm chữ Bi

```java
import java.util.function.BiConsumer;
import java.util.function.BiFunction;
import java.util.function.BiPredicate;

public class Main {
    public static void main(String[] args) {
        BiFunction<String, Integer, String> repeat = (s, n) -> s.repeat(n);
        BiPredicate<String, Integer> longer = (s, n) -> s.length() > n;
        BiConsumer<String, Integer> print = (name, age) -> System.out.println(name + " is " + age);

        System.out.println(repeat.apply("ha", 3));
        System.out.println(longer.test("java", 10));
        print.accept("An", 20);
    }
}
```

**Kết quả:**

```text
hahaha
false
An is 20
```

`map.forEach((k, v) -> ...)` nhận một `BiConsumer`. Không có `BiSupplier`, vì một hàm chỉ trả về được một thứ.

### 2.2. Vào ra cùng kiểu: chữ Operator

```java
import java.util.function.BinaryOperator;
import java.util.function.UnaryOperator;

public class Main {
    public static void main(String[] args) {
        UnaryOperator<String> shout = s -> s.toUpperCase() + "!";       // là Function<String, String>
        BinaryOperator<Integer> max = (a, b) -> a > b ? a : b;          // là BiFunction<Integer, Integer, Integer>

        System.out.println(shout.apply("hello"));
        System.out.println(max.apply(3, 8));
    }
}
```

**Kết quả:**

```text
HELLO!
8
```

`UnaryOperator` là con của `Function`, `BinaryOperator` là con của `BiFunction`. Chúng chỉ giúp khỏi viết lặp lại cùng một kiểu hai ba lần. `reduce` ở [bài 6](./06-terminal-operations.md) dùng `BinaryOperator`.

---

## 3. Bản dành cho số nguyên thủy

### 3.1. Vì sao có thêm mấy chục cái?

Generics không nhận `int`, chỉ nhận `Integer`. Vậy `Predicate<Integer>` phải **đóng hộp** từng con số. Vài con thì không sao, vài chục triệu con thì thấy ngay:

```java
import java.util.function.IntPredicate;
import java.util.function.Predicate;

public class Main {
    static int countBoxed(int n, Predicate<Integer> p) {
        int count = 0;
        for (int i = 0; i < n; i++) {
            if (p.test(i)) {                       // mỗi lần gọi: bọc i thành Integer
                count++;
            }
        }
        return count;
    }

    static int countPrimitive(int n, IntPredicate p) {
        int count = 0;
        for (int i = 0; i < n; i++) {
            if (p.test(i)) {                       // đưa thẳng int
                count++;
            }
        }
        return count;
    }

    public static void main(String[] args) {
        System.out.println(countBoxed(1000, i -> i % 7 == 0));
        System.out.println(countPrimitive(1000, i -> i % 7 == 0));
    }
}
```

**Kết quả:**

```text
143
143
```

Lambda viết **giống hệt nhau**, chỉ khác kiểu của tham số. Kết quả cũng giống nhau. Khác ở chỗ bản thứ hai không tạo ra đối tượng `Integer` nào.

### 3.2. Quy tắc đặt tên

| Dạng tên | Nghĩa | Ví dụ |
| :--- | :--- | :--- |
| `Int...` đứng đầu | **Nhận vào** `int` | `IntPredicate`, `IntFunction<R>`, `IntConsumer` |
| `ToInt...` | **Trả ra** `int` | `ToIntFunction<T>`: từ `T` ra `int` |
| `IntTo...` | Từ `int` ra kiểu khác | `IntToDoubleFunction` |
| `Int...Operator` | Vào ra đều là `int` | `IntUnaryOperator`, `IntBinaryOperator` |

`Long` và `Double` cũng có đủ bộ như vậy. Tên phương thức có thêm đuôi: `applyAsInt`, `getAsInt`.

```java
import java.util.function.IntBinaryOperator;
import java.util.function.IntFunction;
import java.util.function.IntSupplier;
import java.util.function.ToIntFunction;

public class Main {
    public static void main(String[] args) {
        ToIntFunction<String> length = s -> s.length();
        IntFunction<String> stars = n -> "*".repeat(n);
        IntBinaryOperator add = (a, b) -> a + b;
        IntSupplier dice = () -> 4;

        System.out.println(length.applyAsInt("java"));
        System.out.println(stars.apply(5));
        System.out.println(add.applyAsInt(2, 3) + dice.getAsInt());
    }
}
```

**Kết quả:**

```text
4
*****
9
```

**Không cần học thuộc danh sách này.** Hiểu quy tắc đặt tên là đủ. Dùng nhiều nhất là `ToIntFunction`, trong `mapToInt` và `comparingInt`.

---

## 4. Ghép hàm nhỏ thành hàm lớn

### 4.1. Ghép điều kiện: and, or, negate

```java
import java.util.List;
import java.util.function.Predicate;

record Book(String title, int price, boolean inStock) { }

public class Main {
    static void show(String label, List<Book> books, Predicate<Book> rule) {
        System.out.print(label + ": ");
        for (Book b : books) {
            if (rule.test(b)) {
                System.out.print(b.title() + " ");
            }
        }
        System.out.println();
    }

    public static void main(String[] args) {
        List<Book> books = List.of(new Book("Java", 120, true), new Book("SQL", 80, false),
                new Book("Docker", 200, true), new Book("Git", 50, true));

        Predicate<Book> cheap = b -> b.price() <= 100;
        Predicate<Book> available = b -> b.inStock();

        show("cheap and available", books, cheap.and(available));
        show("cheap or available ", books, cheap.or(available));
        show("not cheap          ", books, cheap.negate());
        show("java or cheap      ", books, available.and(cheap).or(b -> b.title().equals("Java")));
    }
}
```

**Kết quả:**

```text
cheap and available: Git
cheap or available : Java SQL Docker Git
not cheap          : Java Docker
java or cheap      : Java Git
```

Mỗi điều kiện có **một cái tên**, đọc như câu nói. Ghép kiểu này không cần viết lại điều kiện nào.

- `and` và `or` **dừng sớm** giống `&&` và `||`: vế trái đã đủ quyết định thì vế phải không chạy.
- `a.and(b).or(c)` được tính từ trái sang phải: `(a và b) hoặc c`. Muốn khác thì tự tách ra.

### 4.2. Ghép biến đổi: andThen

```java
import java.util.function.Function;

public class Main {
    public static void main(String[] args) {
        Function<String, String> trim = s -> s.trim();
        Function<String, String> lower = s -> s.toLowerCase();
        Function<String, String> dash = s -> s.replace(' ', '-');

        Function<String, String> slug = trim.andThen(lower).andThen(dash);

        System.out.println(slug.apply("  Lambda Expression  "));
        System.out.println(slug.andThen(s -> s.length()).apply(" Java Core "));
    }
}
```

**Kết quả:**

```text
lambda-expression
9
```

`a.andThen(b)`: làm `a` trước, đưa kết quả cho `b`. Điều kiện là **đầu ra của `a` khớp với đầu vào của `b`**. Ở dòng cuối, hàm ghép nhận `String` và cho ra `Integer`.

### 4.3. compose, identity và Consumer.andThen

```java
import java.util.function.Consumer;
import java.util.function.Function;

public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> plus1 = x -> x + 1;
        Function<Integer, Integer> times10 = x -> x * 10;

        System.out.println(plus1.andThen(times10).apply(2));         // (2 + 1) * 10
        System.out.println(plus1.compose(times10).apply(2));         // (2 * 10) + 1
        System.out.println(Function.<Integer>identity().apply(2));   // đưa gì trả nấy

        Consumer<String> save = s -> System.out.println("save " + s);
        Consumer<String> mail = s -> System.out.println("mail " + s);
        save.andThen(mail).accept("order 7");                        // hai việc trên cùng một thứ
    }
}
```

**Kết quả:**

```text
30
21
2
save order 7
mail order 7
```

![andThen làm mình trước rồi tới bạn, compose làm bạn trước rồi tới mình](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/02-compose.png)

- `a.andThen(b)`: **a trước**, b sau. Đọc xuôi, nên dùng cái này.
- `a.compose(b)`: **b trước**, a sau.
- `Function.identity()` là `x -> x`. Tưởng vô dụng, nhưng rất hay gặp ở [bài 7](./07-collectors.md), chỗ cần một hàm mà bạn không muốn đổi gì cả.

---

## 5. Hàm nhận hàm, hàm trả về hàm

### 5.1. Tự viết filter và map

Để hiểu Stream ở bài sau, hãy tự viết hai phương thức quan trọng nhất của nó:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;

public class Main {
    static <T> List<T> filter(List<T> list, Predicate<T> rule) {
        List<T> result = new ArrayList<>();
        for (T t : list) {
            if (rule.test(t)) {
                result.add(t);
            }
        }
        return result;
    }

    static <T, R> List<R> map(List<T> list, Function<T, R> change) {
        List<R> result = new ArrayList<>();
        for (T t : list) {
            result.add(change.apply(t));
        }
        return result;
    }

    public static void main(String[] args) {
        List<String> words = List.of("lambda", "is", "very", "useful");
        List<String> longWords = filter(words, w -> w.length() > 3);
        System.out.println(longWords);
        System.out.println(map(longWords, w -> w.length()));
        System.out.println(map(filter(List.of(1, 2, 3, 4), n -> n % 2 == 0), n -> "#" + n));
    }
}
```

**Kết quả:**

```text
[lambda, very, useful]
[6, 4, 6]
[#2, #4]
```

Hai cái máy này dùng được cho **mọi kiểu dữ liệu và mọi điều kiện**. Dòng cuối lồng vào nhau, đọc từ trong ra ngoài, hơi mỏi mắt. Stream giải quyết đúng chuyện đó bằng cách viết xuôi.

### 5.2. Hàm trả về hàm

```java
import java.util.List;
import java.util.function.Predicate;

public class Main {
    static Predicate<String> longerThan(int n) {
        return s -> s.length() > n;
    }

    static Predicate<String> startsWith(String prefix) {
        return s -> s.startsWith(prefix);
    }

    public static void main(String[] args) {
        Predicate<String> rule = longerThan(3).and(startsWith("d").negate());
        for (String s : List.of("java", "docker", "git", "spring")) {
            System.out.println(s + " " + rule.test(s));
        }
    }
}
```

**Kết quả:**

```text
java true
docker false
git false
spring true
```

`longerThan` là một **xưởng sản xuất điều kiện**. Dòng tạo `rule` đọc gần như tiếng Anh: "dài hơn 3 và không bắt đầu bằng d". Spring Data dùng đúng cách này cho `Specification`, để ghép điều kiện tìm kiếm.

### 5.3. Dấu ? super T là gì?

Mở mã nguồn `List.removeIf`, bạn thấy `Predicate<? super E>` chứ không phải `Predicate<E>`. Đó là để cho dùng được cả điều kiện viết cho **lớp cha**:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Predicate;

public class Main {
    public static void main(String[] args) {
        Predicate<Object> isBlankText = o -> o.toString().isBlank();     // viết cho mọi đối tượng

        List<String> words = new ArrayList<>(List.of("a", " ", "b"));
        words.removeIf(isBlankText);                                     // dùng cho String vẫn được
        System.out.println(words);
    }
}
```

**Kết quả:**

```text
[a, b]
```

Ai kiểm tra được **mọi đối tượng** thì dĩ nhiên kiểm tra được chuỗi. Quy tắc khi viết thư viện: thứ **nhận vào** `T` thì ghi `? super T`, thứ **cho ra** `T` thì ghi `? extends T`. Trong code hằng ngày, viết `Predicate<T>` là đủ.

---

## 6. Khi nào tự tạo?

Ưu tiên dùng cái có sẵn, vì ai cũng biết, và có sẵn `and`, `andThen`. Tự tạo khi:

| Lý do | Ví dụ |
| :--- | :--- |
| Cần ba tham số trở lên | Java không có `TriFunction` |
| Cần ném checked exception | `Function.apply` không khai báo `throws`, xem [bài 3 của Exceptions](../exceptions/03-checked-and-unchecked.md#7-checked-exception-và-lambda) |
| Cái tên mang ý nghĩa nghiệp vụ | `DiscountPolicy` rõ hơn `BiFunction<Integer, Integer, Integer>` |

```java
@FunctionalInterface
interface DiscountPolicy {
    int finalPrice(int price, int quantity, boolean member);

    default DiscountPolicy atLeast(int floor) {                       // thêm phương thức ghép của riêng mình
        return (p, q, m) -> Math.max(floor, finalPrice(p, q, m));
    }
}

public class Main {
    public static void main(String[] args) {
        DiscountPolicy policy = (price, quantity, member) -> {
            int total = price * quantity;
            return member ? total - 50_000 : total;
        };
        System.out.println(policy.finalPrice(30_000, 1, true));             // giảm quá tay, ra số âm
        System.out.println(policy.atLeast(0).finalPrice(30_000, 1, true));
    }
}
```

**Kết quả:**

```text
-20000
0
```

`@FunctionalInterface` không bắt buộc nhưng nên ghi. Mai có người thêm phương thức trừu tượng thứ hai, trình biên dịch sẽ chặn lại ngay tại đây, thay vì làm hỏng mọi lambda khắp dự án.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Lambda có trả về mà nơi nhận không cần

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Consumer;

public class Main {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        Consumer<String> add = s -> list.add(s);        // add trả về boolean, Consumer không trả về gì
        add.accept("ok");
        System.out.println(list);
    }
}
```

**Kết quả:**

```text
[ok]
```

Vẫn biên dịch được. Thân lambda là một **lời gọi phương thức**, và ở Java lời gọi nào cũng đứng riêng thành câu lệnh được, kết quả bị bỏ đi. Nhưng `Consumer<String> c = s -> s.length() + 1;` thì không, vì `s.length() + 1` không đứng riêng thành câu lệnh được.

### 7.2. Hai lambda giống nhau có bằng nhau không?

```java
import java.util.function.Predicate;

public class Main {
    public static void main(String[] args) {
        Predicate<String> a = s -> s.isEmpty();
        Predicate<String> b = s -> s.isEmpty();
        System.out.println(a.equals(b));
    }
}
```

**Kết quả:**

```text
false
```

Java không so nội dung của hàm. Đừng dùng lambda làm khóa trong `Map`, và nếu sau này cần **gỡ bỏ** một việc đã đăng ký thì phải giữ lại đúng biến đó.

### 7.3. Vì sao ToIntFunction không phải là Function?

`Function<T, Integer>` và `ToIntFunction<T>` không có quan hệ cha con. Vì vậy có `map` và `mapToInt` là hai phương thức riêng: một cái ra `Stream<Integer>`, một cái ra `IntStream`. Chuyện này học ở [bài 6](./06-terminal-operations.md).

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Ai được hỏi?

```java
import java.util.function.Predicate;

public class Main {
    static Predicate<Integer> say(String name, Predicate<Integer> p) {
        return n -> {
            System.out.print(name + " ");
            return p.test(n);
        };
    }

    public static void main(String[] args) {
        Predicate<Integer> positive = say("positive", n -> n > 0);
        Predicate<Integer> even = say("even", n -> n % 2 == 0);
        System.out.println(positive.and(even).test(4));
        System.out.println(positive.and(even).test(-4));
        System.out.println(positive.or(even).test(3));
    }
}
```

**Kết quả:**

```text
positive even true
positive false
positive true
```

Với -4, `positive` đã sai nên `even` không được hỏi. Với 3, `positive` đã đúng nên `or` cũng dừng luôn.

### 8.2. Thứ tự ghép

```java
import java.util.function.Function;

public class Main {
    public static void main(String[] args) {
        Function<String, String> a = s -> s + "A";
        Function<String, String> b = s -> s + "B";
        Function<String, String> c = s -> s + "C";
        System.out.println(a.andThen(b).compose(c).apply("-"));
    }
}
```

**Kết quả:**

```text
-CAB
```

`a.andThen(b)` là "A rồi B". Gọi `.compose(c)` là "làm C **trước** cả cụm đó". Vậy thứ tự là C, A, B.

### 8.3. Supplier được gọi mấy lần?

```java
import java.util.function.Supplier;

public class Main {
    static int made = 0;

    public static void main(String[] args) {
        Supplier<Integer> machine = () -> ++made;
        int a = machine.get();
        int b = machine.get();
        System.out.println(a + " " + b + " " + (machine.get() + machine.get()));
    }
}
```

**Kết quả:**

```text
1 2 7
```

`Supplier` không nhớ kết quả cũ. Mỗi lần `get()` là một lần làm lại: 1, 2, rồi 3 + 4 = 7. Lambda **sửa được** `made` vì nó là thuộc tính, không phải biến cục bộ.

---

## 9. Ví dụ tổng hợp: bộ kiểm tra dữ liệu

Kiểm tra đơn đăng ký bằng danh sách luật. Mỗi luật là một điều kiện kèm lời nhắn. Thêm luật mới không phải sửa code cũ.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;

record SignUp(String username, String password, int age) { }

class Validator<T> {
    private record Rule<T>(Predicate<T> ok, Function<T, String> message) { }

    private final List<Rule<T>> rules = new ArrayList<>();

    Validator<T> require(Predicate<T> ok, Function<T, String> message) {
        rules.add(new Rule<>(ok, message));
        return this;                                          // trả về chính mình để gọi nối tiếp
    }

    <F> Validator<T> field(Function<T, F> getter, Predicate<F> ok, String message) {
        return require(t -> ok.test(getter.apply(t)), t -> message + ", got " + getter.apply(t));
    }

    List<String> check(T target) {
        List<String> problems = new ArrayList<>();
        rules.forEach(r -> {
            if (r.ok().negate().test(target)) {
                problems.add(r.message().apply(target));      // lời nhắn chỉ được dựng khi cần
            }
        });
        return problems;
    }
}

public class Main {
    static Predicate<String> length(int min, int max) {
        return s -> s.length() >= min && s.length() <= max;
    }

    public static void main(String[] args) {
        Predicate<String> hasDigit = s -> s.chars().anyMatch(c -> Character.isDigit(c));

        Validator<SignUp> validator = new Validator<SignUp>()
                .field(s -> s.username(), length(3, 10), "username must have 3 to 10 characters")
                .field(s -> s.age(), a -> a >= 16, "age must be at least 16")
                .require(s -> length(8, 50).and(hasDigit).test(s.password()),
                        s -> "password must have 8 characters and a digit")
                .require(s -> !s.password().contains(s.username()),
                        s -> "password must not contain " + s.username());

        for (SignUp form : List.of(new SignUp("phong", "secret2026", 20), new SignUp("an", "an12", 12))) {
            System.out.println(form.username() + ": " + validator.check(form));
        }
    }
}
```

**Kết quả:**

```text
phong: []
an: [username must have 3 to 10 characters, got an, age must be at least 16, got 12, password must have 8 characters and a digit, password must not contain an]
```

Để ý cách phối hợp:

- `Predicate` quyết định đúng sai, `Function` lấy trường ra và dựng lời nhắn.
- `length(3, 10)` là hàm trả về hàm, dùng lại cho cả tên lẫn mật khẩu.
- Lời nhắn về mật khẩu **không in mật khẩu ra**, vì ta dùng `require` với lời nhắn tự viết.

Đây là ý tưởng phía sau những thư viện kiểm tra dữ liệu mà bạn sẽ gặp trong dự án thật.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Viết ngược `Function<đầu ra, đầu vào>` | Lỗi `cannot find symbol` khó hiểu. Vào trước, ra sau |
| 2 | Gọi nhầm tên phương thức: `predicate.apply` | `test`, `apply`, `accept`, `get` là của bốn khuôn khác nhau |
| 3 | Tự viết `interface Checker { boolean check(...) }` | Đã có `Predicate`, lại có sẵn `and`, `or` |
| 4 | Dùng `Function<T, Boolean>` để lọc | Không đưa được vào `filter`, `removeIf`. Dùng `Predicate` |
| 5 | Nhầm `andThen` với `compose` | `andThen` đọc xuôi: mình trước, bạn sau |
| 6 | Dùng `Function<Integer, Integer>` trong vòng lặp lớn | Đóng hộp liên tục. Dùng `IntUnaryOperator` |
| 7 | Nghĩ `Supplier` nhớ kết quả | Mỗi `get()` làm lại từ đầu |
| 8 | So sánh hai lambda bằng `equals` | Luôn khác nhau dù viết giống hệt |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Bốn khuôn: **`Predicate`** hỏi có hay không (`test`), **`Function`** biến đổi (`apply`), **`Consumer`** nhận rồi làm (`accept`), **`Supplier`** cung cấp (`get`).
> - `Bi` là hai tham số. `UnaryOperator`, `BinaryOperator` là vào ra cùng kiểu.
> - `IntPredicate`, `ToIntFunction`... giúp khỏi đóng hộp. `Int` đứng đầu là nhận `int`, `ToInt` là trả ra `int`.
> - Ghép điều kiện bằng `and`, `or`, `negate`. Ghép biến đổi bằng `andThen`.
> - Hàm có thể **nhận** hàm và **trả về** hàm. Đó là nền của Stream.
> - Dùng cái có sẵn trước. Tự tạo khi cần ba tham số, ném checked, hoặc cần cái tên nghiệp vụ.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Chọn đúng khuôn

Mỗi việc dưới đây hợp với kiểu nào trong `java.util.function`? Viết cả tham số kiểu.

1. Lấy email từ một `User`.
2. Kiểm tra một `Order` đã thanh toán chưa.
3. Gửi một `Mail` đi.
4. Tạo một `ArrayList<String>` mới.
5. Tính tổng tiền (`int`) từ một `Order`.
6. Gộp hai `Report` thành một `Report`.
7. Tính phí vận chuyển (`Double`) từ thành phố (`String`) và cân nặng (`Integer`).

<details>
<summary><b>Gợi ý</b></summary>

Hỏi lần lượt: nhận mấy thứ? ra thứ gì? vào và ra có cùng kiểu không? có số nguyên thủy không?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `Function<User, String>`
2. `Predicate<Order>`
3. `Consumer<Mail>`
4. `Supplier<List<String>>`
5. `ToIntFunction<Order>`. `Function<Order, Integer>` vẫn đúng nhưng phải đóng hộp.
6. `BinaryOperator<Report>`
7. `BiFunction<String, Integer, Double>`

</details>

### 12.2. Vừa: Dây chuyền xử lý văn bản

Viết hàm `pipeline(List<UnaryOperator<String>> steps)` ghép mọi bước thành **một** `Function<String, String>`, chạy theo thứ tự trong danh sách. Danh sách rỗng thì trả lại nguyên văn. Dùng nó để làm sạch bình luận: cắt khoảng trắng hai đầu, gộp nhiều khoảng trắng thành một, che từ `ngu` thành `***`, viết hoa chữ đầu.

**Kết quả cần in ra:**

```text
[Sao *** vậy]
[Nguyên cuốn rất hay]
[]
[  raw ]
```

<details>
<summary><b>Gợi ý</b></summary>

Bắt đầu với `Function.identity()`, rồi mỗi vòng lặp gán `result = result.andThen(step)`. Gộp khoảng trắng: `s.replaceAll("\\s+", " ")`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;
import java.util.function.Function;
import java.util.function.UnaryOperator;

public class Main {
    static Function<String, String> pipeline(List<UnaryOperator<String>> steps) {
        Function<String, String> result = Function.identity();
        for (UnaryOperator<String> step : steps) {
            result = result.andThen(step);
        }
        return result;
    }

    public static void main(String[] args) {
        Function<String, String> clean = pipeline(List.of(
                s -> s.trim(),
                s -> s.replaceAll("\\s+", " "),
                s -> s.replaceAll("\\bngu\\b", "***"),
                s -> s.isEmpty() ? s : s.substring(0, 1).toUpperCase() + s.substring(1)));

        System.out.println("[" + clean.apply("   sao    ngu    vậy  ") + "]");
        System.out.println("[" + clean.apply("nguyên  cuốn   rất hay") + "]");
        System.out.println("[" + clean.apply("    ") + "]");
        System.out.println("[" + pipeline(List.of()).apply("  raw ") + "]");
    }
}
```

`Function.identity()` đóng vai trò "số 0 của phép ghép": ghép với nó không thay đổi gì. `\b` là ranh giới từ, nhờ nó mà `nguyên` không bị che oan.

</details>

### 12.3. Khó: Hàm biết nhớ

Viết `static <T, R> Function<T, R> memoize(Function<T, R> f)`: trả về một hàm mới, lần đầu gặp đầu vào nào thì gọi `f`, từ lần sau lấy kết quả đã nhớ. Chứng minh bằng cách đếm số lần `f` thật sự chạy.

**Kết quả cần in ra:**

```text
16 25 16 16 25
asked 5 times, computed 2 times
```

<details>
<summary><b>Gợi ý</b></summary>

Cần một `Map<T, R>` nằm **trong** `memoize` nhưng **ngoài** lambda trả về, để mỗi hàm nhớ có cuốn sổ riêng. `computeIfAbsent` làm gần hết việc.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;

public class Main {
    static int realCalls = 0;

    static <T, R> Function<T, R> memoize(Function<T, R> f) {
        Map<T, R> notebook = new HashMap<>();
        return input -> notebook.computeIfAbsent(input, f);
    }

    static Integer slowSquare(Integer n) {
        realCalls++;
        return n * n;
    }

    public static void main(String[] args) {
        Function<Integer, Integer> fast = memoize(n -> slowSquare(n));
        for (int n : new int[]{4, 5, 4, 4, 5}) {
            System.out.print(fast.apply(n) + " ");
        }
        System.out.println();
        System.out.println("asked 5 times, computed " + realCalls + " times");
    }
}
```

Hàm `memoize` chạy xong rồi mà cuốn sổ `notebook` vẫn sống, vì lambda còn giữ địa chỉ của nó. `@Cacheable` của Spring làm cùng một việc, chỉ khác là cất sổ ở nơi khác. Lưu ý: cuốn sổ này không bao giờ xóa bớt, và `HashMap` không dùng được với nhiều luồng.

</details>

---

## 13. Câu hỏi ôn tập

### Bốn khuôn

<details>
<summary><b>Câu 1:</b> <code>Predicate&lt;T&gt;</code> nhận gì, trả gì, gọi bằng phương thức nào?</summary>

Nhận `T`, trả về `boolean`, gọi bằng `test`. Nó là câu hỏi có hay không. Hay gặp trong `filter`, `removeIf`, `anyMatch`.

</details>

<details>
<summary><b>Câu 2:</b> <code>Function&lt;T, R&gt;</code> nhận gì, trả gì?</summary>

Nhận `T`, trả về `R`, gọi bằng `apply`. Nó biến đổi thứ này thành thứ khác. Hay gặp nhất trong `map` và `computeIfAbsent`.

</details>

<details>
<summary><b>Câu 3:</b> <code>Consumer&lt;T&gt;</code> khác <code>Function&lt;T, R&gt;</code> ở đâu?</summary>

`Consumer` không trả về gì, chỉ làm một việc với phần tử nhận được.

</details>

<details>
<summary><b>Câu 4:</b> <code>Supplier&lt;T&gt;</code> dùng khi nào?</summary>

Khi cần lấy hoặc tạo một giá trị mà không có gì để đưa vào, nhất là khi muốn trì hoãn việc tạo.

</details>

<details>
<summary><b>Câu 5:</b> Không nhận, không trả thì dùng gì?</summary>

`Runnable`, gọi bằng `run`. Đây là interface có từ những ngày đầu của Java để dùng với `Thread`, nên nằm ở `java.lang` chứ không ở `java.util.function`.

</details>

<details>
<summary><b>Câu 6:</b> Trong <code>Function&lt;String, Integer&gt;</code>, đâu là đầu vào?</summary>

`String`. Kiểu đứng trước là đầu vào, đứng sau là đầu ra. Đọc như mũi tên: `String` thành `Integer`, ví dụ `String::length`.

</details>

<details>
<summary><b>Câu 7:</b> <code>removeIf</code>, <code>forEach</code>, <code>computeIfAbsent</code> nhận khuôn nào?</summary>

Lần lượt là `Predicate`, `Consumer`, `Function`. Mẹo suy ra: `removeIf` cần câu trả lời có hay không, `forEach` chỉ cần làm việc, `computeIfAbsent` cần tạo giá trị từ khóa.

</details>

### Biến thể

<details>
<summary><b>Câu 8:</b> Chữ <code>Bi</code> trong tên nghĩa là gì?</summary>

Nhận hai tham số. Ví dụ `BiFunction<T, U, R>` nhận `T` và `U`, trả về `R`. Không có loại nhận ba tham số, cần thì tự viết.

</details>

<details>
<summary><b>Câu 9:</b> <code>UnaryOperator&lt;T&gt;</code> quan hệ thế nào với <code>Function</code>?</summary>

Nó là con của `Function<T, T>`: vào và ra cùng kiểu. Ví dụ `String::trim`, vào chuỗi ra chuỗi. `List.replaceAll` nhận đúng loại này.

</details>

<details>
<summary><b>Câu 10:</b> <code>BinaryOperator&lt;T&gt;</code> tương đương với gì?</summary>

`BiFunction<T, T, T>`: nhận hai giá trị cùng kiểu, trả về một giá trị cũng kiểu đó.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao không có <code>BiSupplier</code>?</summary>

Vì một hàm chỉ trả về được một giá trị. Muốn trả về hai thứ thì gói vào một `record` rồi dùng `Supplier` bình thường.

</details>

<details>
<summary><b>Câu 12:</b> <code>ToIntFunction&lt;T&gt;</code> và <code>IntFunction&lt;R&gt;</code> khác nhau thế nào?</summary>

Cái đầu nhận `T` trả ra `int`. Cái sau nhận `int` trả ra `R`.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao cần <code>IntPredicate</code> khi đã có <code>Predicate&lt;Integer&gt;</code>?</summary>

Để khỏi đóng hộp `int` thành `Integer`, tiết kiệm bộ nhớ và thời gian khi có nhiều phần tử.

</details>

### Ghép hàm

<details>
<summary><b>Câu 14:</b> <code>p.and(q)</code> có luôn gọi <code>q</code> không?</summary>

Không. `p` sai thì dừng, giống `&&`. Vì vậy đặt điều kiện `x != null` ở `p` thì `q` gọi phương thức trên `x` là an toàn.

</details>

<details>
<summary><b>Câu 15:</b> Phủ định một <code>Predicate</code> bằng cách nào?</summary>

Gọi `negate()`, hoặc `Predicate.not(...)`. `Predicate.not` (Java 11) tiện khi dùng method reference: `filter(Predicate.not(String::isBlank))`.

</details>

<details>
<summary><b>Câu 16:</b> <code>a.andThen(b)</code> và <code>a.compose(b)</code> khác nhau thế nào?</summary>

`andThen` làm `a` trước rồi tới `b`. `compose` làm `b` trước rồi tới `a`.

</details>

<details>
<summary><b>Câu 17:</b> Điều kiện để ghép <code>a.andThen(b)</code> là gì?</summary>

Kiểu đầu ra của `a` phải dùng được làm đầu vào của `b`. Ví dụ `Function<String, Integer>` nối được với `Function<Integer, Boolean>`, vì ở giữa cùng là `Integer`.

</details>

<details>
<summary><b>Câu 18:</b> <code>Function.identity()</code> là gì?</summary>

Hàm trả lại chính thứ đưa vào, tương đương `x -> x`. Hay dùng khi một phương thức đòi hàm biến đổi mà bạn không muốn đổi gì, ví dụ `toMap(Function.identity(), String::length)`.

</details>

<details>
<summary><b>Câu 19:</b> <code>consumer1.andThen(consumer2)</code> làm gì?</summary>

Đưa cùng một phần tử cho `consumer1` trước, rồi cho `consumer2`.

</details>

### Hàm bậc cao

<details>
<summary><b>Câu 20:</b> Hàm bậc cao là gì?</summary>

Hàm nhận hàm khác làm tham số, hoặc trả về một hàm. `list.sort(...)`, `stream.map(...)` là loại nhận hàm. `Comparator.comparing(...)` vừa nhận hàm vừa trả về hàm.

</details>

<details>
<summary><b>Câu 21:</b> Cho ví dụ hàm trả về hàm.</summary>

`Predicate<String> longerThan(int n)` trả về `s -> s.length() > n`.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao <code>removeIf</code> nhận <code>Predicate&lt;? super E&gt;</code>?</summary>

Để dùng được cả điều kiện viết cho lớp cha của `E`, ví dụ `Predicate<Object>` cho danh sách `String`.

</details>

<details>
<summary><b>Câu 23:</b> Quy tắc chọn <code>? super</code> và <code>? extends</code> là gì?</summary>

Thứ nhận vào `T` thì dùng `? super T`. Thứ cho ra `T` thì dùng `? extends T`.

</details>

### Tự tạo và đào sâu

<details>
<summary><b>Câu 24:</b> Khi nào nên tự tạo functional interface?</summary>

Khi cần từ ba tham số, cần ném checked exception, hoặc cần cái tên rõ nghĩa nghiệp vụ.

</details>

<details>
<summary><b>Câu 25:</b> <code>@FunctionalInterface</code> có bắt buộc không? Lợi gì?</summary>

Không bắt buộc. Nó khiến trình biên dịch báo lỗi nếu interface không còn đúng một phương thức trừu tượng.

</details>

<details>
<summary><b>Câu 26:</b> Functional interface có được chứa phương thức <code>default</code> không?</summary>

Có, bao nhiêu cũng được. Chỉ phương thức trừu tượng mới bị giới hạn là một.

</details>

<details>
<summary><b>Câu 27:</b> <code>Consumer&lt;String&gt; c = s -&gt; list.add(s)</code> có biên dịch được không dù <code>add</code> trả về <code>boolean</code>?</summary>

Có. Lời gọi phương thức đứng riêng thành câu lệnh được, kết quả bị bỏ đi.

</details>

<details>
<summary><b>Câu 28:</b> Hai lambda viết giống hệt nhau có <code>equals</code> nhau không?</summary>

Không. Java không so nội dung hàm. Chúng là hai đối tượng khác nhau, `equals` chỉ so địa chỉ. Muốn gỡ một listener đã đăng ký thì phải giữ lại đúng biến ban đầu.

</details>

<details>
<summary><b>Câu 29:</b> <code>Supplier</code> có nhớ kết quả lần gọi trước không?</summary>

Không. Mỗi lần `get()` là chạy lại thân lambda. Muốn nhớ thì phải tự cất kết quả vào một biến ở lần gọi đầu, rồi các lần sau trả lại nó.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao không nên dùng <code>Function&lt;T, Boolean&gt;</code> để lọc?</summary>

Các phương thức như `filter` và `removeIf` cần `Predicate`, và `Function` không có `and`, `or`, `negate`.

</details>

---

| [« Bài 1: Lambda](./01-lambda-expressions.md) | [Về đầu trang](#bài-2-bốn-khuôn-hàm-có-sẵn-functional-interface) | [Bài 3: Method reference »](./03-method-references.md) |
| :--- | :---: | ---: |
