# Bài 3: Gọi thẳng tên hàm (Method Reference)

> **Java Core · Lambda và Stream · Bài 3/9**
>
> `s -> s.toUpperCase()` và `String::toUpperCase` làm cùng một việc. Dấu `::` trông lạ, nhưng ý của nó rất đời thường: **việc này đã có người làm sẵn rồi, cứ gọi tên người đó**. Bài này giúp bạn đọc được mọi kiểu `::`, và dùng nó vào chỗ đáng giá nhất: sắp xếp theo hai ba tiêu chí chỉ bằng một dòng, đọc như tiếng Anh.

**Sau bài này bạn sẽ nắm được:**

- [x] Đọc `::` và đổi qua lại với lambda
- [x] Nhận ra bốn loại method reference
- [x] Biết khi nào nên dùng `::`, khi nào giữ lambda
- [x] Sắp xếp bằng `Comparator.comparing`, `thenComparing`, `reversed`
- [x] Xử lý giá trị `null` khi sắp xếp
- [x] Hiểu vì sao thêm `reversed()` thì lambda bỗng báo lỗi

**Bản đồ bài học:**

```mermaid
mindmap
  root((Method reference))
    Ý tưởng
      Đã có người làm
      Gọi tên là đủ
    Bốn loại
      Hàm static
      Của một đối tượng cụ thể
      Của phần tử đang xét
      Constructor
    Khi nào không dùng
      Cần thêm tham số
      Tên không rõ nghĩa
    Comparator
      comparing
      thenComparing
      reversed
      nullsLast
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ câu: "**Cứ hỏi chị Lan**". Bạn không cần chép lại cách làm của chị Lan, chỉ cần nói tên.
> 2. Khi dạy, viết 8 lambda lên bảng, cho học sinh đánh dấu lambda nào **chỉ gọi đúng một hàm có sẵn** và không thêm bớt gì. Những cái đó đổi sang `::` được.
> 3. Gặp `X::y` khó hiểu, hãy viết ngược lại thành lambda. Viết được là hiểu.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1](./01-lambda-expressions.md) và [Bài 2](./02-functional-interfaces.md). Mục 4 nối tiếp phần [Comparable và Comparator](../oop/08-interface.md#8-comparable-và-comparator).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Từ lambda tới dấu hai chấm đôi](#1-từ-lambda-tới-dấu-hai-chấm-đôi)
2. [Bốn loại](#2-bốn-loại)
3. [Khi nào giữ lambda?](#3-khi-nào-giữ-lambda)
4. [Comparator: chỗ đáng dùng nhất](#4-comparator-chỗ-đáng-dùng-nhất)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Đoán kết quả](#6-đoán-kết-quả)
7. [Ví dụ tổng hợp: bảng xếp hạng giải bóng](#7-ví-dụ-tổng-hợp-bảng-xếp-hạng-giải-bóng)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Văn phòng có khách tới xin dấu xác nhận. Bạn đang bận nên nhờ nhân viên mới tiếp giúp.

**Cách dặn thứ nhất:** *"Em cầm tờ giấy, đem tới bàn chị Lan, đưa cho chị Lan, chờ chị Lan đóng dấu, rồi cầm về."*

**Cách dặn thứ hai:** *"Đóng dấu thì cứ **chị Lan**."*

Hai câu cùng nghĩa. Câu đầu tả từng bước, nhưng mọi bước chỉ để làm mỗi một việc là **chuyển nguyên tờ giấy** cho chị Lan. Vậy nói tên chị là đủ.

Nhưng nếu phải làm thêm gì đó, như *"photo thành hai bản rồi mới đưa chị Lan"*, thì không nói gọn được nữa. Phải dặn từng bước.

- Cách dặn thứ nhất là **lambda**: `giấy -> chịLan.đóngDấu(giấy)`.
- Cách thứ hai là **method reference**: `chịLan::đóngDấu`.
- Có thêm việc phải làm thì quay về lambda.

![Dặn từng bước hoặc chỉ nói tên người làm, tờ giấy vẫn tới cùng một chỗ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Method reference** | Chỉ tới một phương thức có sẵn bằng `::` | "Cứ chị Lan" |
| **Bộ so sánh (`Comparator`)** | Đối tượng biết trong hai thứ, cái nào đứng trước | Trọng tài xếp hạng |
| **Khóa so sánh (key)** | Thông tin lấy ra để so | So theo chiều cao, hay theo tuổi |
| **Tiêu chí phụ** | So tiếp khi tiêu chí trước bằng nhau | Bằng điểm thì xét hiệu số |
| **Thứ tự tự nhiên** | Thứ tự có sẵn của kiểu dữ liệu | Số nhỏ trước, chữ a trước b |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4.1, 4.2 | Đọc được `::`, sắp xếp theo nhiều tiêu chí |
| **Lần hai** | 3, 4.3, 4.4, 7 | Chọn đúng giữa `::` và lambda, sắp xếp có `null` |
| **Khi ôn phỏng vấn** | 5, 6 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Từ lambda tới dấu hai chấm đôi

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> a = new ArrayList<>(List.of("an", "binh"));
        a.replaceAll(s -> s.toUpperCase());           // lambda
        a.forEach(s -> System.out.println(s));

        List<String> b = new ArrayList<>(List.of("an", "binh"));
        b.replaceAll(String::toUpperCase);            // method reference
        b.forEach(System.out::println);
    }
}
```

**Kết quả:**

```text
AN
BINH
AN
BINH
```

Nhìn lại hai lambda ở trên: chúng nhận `s` rồi **chuyển nguyên** `s` cho một phương thức có sẵn, không làm gì thêm. Khi đó biến `s` chỉ là người đưa thư. Bỏ người đưa thư đi, còn lại tên phương thức.

Hai điều cần nhớ:

- Sau `::` là **tên**, không có ngoặc tròn: `String::toUpperCase`, không phải `String::toUpperCase()`. Có ngoặc là **gọi ngay**, không có ngoặc là **chỉ tới**.
- Method reference vẫn chỉ gán được cho functional interface, và vẫn **chưa chạy** cho tới khi có người gọi, y như lambda.

---

## 2. Bốn loại

### 2.1. Bảng tổng quát

| Loại | Viết | Lambda tương đương |
| :--- | :--- | :--- |
| 1. Hàm `static` | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| 2. Của **một đối tượng cụ thể** | `System.out::println` | `x -> System.out.println(x)` |
| 3. Của **chính phần tử đang xét** | `String::length` | `s -> s.length()` |
| 4. Constructor | `ArrayList::new` | `() -> new ArrayList<>()` |

![Bốn loại method reference, và tham số đi vào đâu ở mỗi loại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/03-four-kinds.png)

### 2.2. Loại 1 và 2: tham số đi vào trong ngoặc

```java
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;

public class Main {
    static boolean isShort(String s) {                      // hàm static do mình viết
        return s.length() <= 3;
    }

    public static void main(String[] args) {
        Function<String, Integer> parse = Integer::parseInt;     // loại 1: static có sẵn
        Predicate<String> shortWord = Main::isShort;             // loại 1: static của mình

        String banned = "sugar, salt";
        Predicate<String> isBanned = banned::contains;           // loại 2: của đối tượng banned

        System.out.println(parse.apply("42") + 1);
        for (String s : List.of("tea", "salt")) {
            System.out.println(s + " short=" + shortWord.test(s) + " banned=" + isBanned.test(s));
        }
    }
}
```

**Kết quả:**

```text
43
tea short=true banned=false
salt short=false banned=true
```

`Main::isShort` là cách rất tốt để dọn một lambda dài: đưa phần thân ra thành phương thức **có tên**, rồi chỉ tới nó. Trong phương thức thường của một lớp, bạn cũng hay gặp `this::isShort`.

### 2.3. Loại 3: tham số đứng ra làm chủ

Đây là loại gây bối rối nhất. `String::length` có tên lớp ở đầu, trông y như static, nhưng `length()` **không phải** static:

```java
import java.util.function.BiPredicate;
import java.util.function.Function;

public class Main {
    public static void main(String[] args) {
        Function<String, Integer> length = String::length;             // s -> s.length()
        BiPredicate<String, String> same = String::equalsIgnoreCase;   // (a, b) -> a.equalsIgnoreCase(b)

        System.out.println(length.apply("lambda"));
        System.out.println(same.test("Java", "JAVA"));
    }
}
```

**Kết quả:**

```text
6
true
```

Quy tắc: với loại 3, **tham số đầu tiên trở thành đối tượng đứng trước dấu chấm**, những tham số còn lại đi vào ngoặc.

- `length` có một tham số: nó đứng trước dấu chấm, trong ngoặc trống.
- `equalsIgnoreCase` có hai: cái đầu đứng trước dấu chấm, cái sau vào ngoặc.

Cách phân biệt loại 1 và loại 3: nhìn xem phương thức đó có `static` không. IntelliJ in nghiêng tên phương thức `static`.

### 2.4. Loại 4: constructor

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;
import java.util.function.Supplier;

record User(String name) { }

public class Main {
    public static void main(String[] args) {
        Supplier<List<String>> newList = ArrayList::new;        // () -> new ArrayList<>()
        Function<String, User> newUser = User::new;             // s -> new User(s)

        List<String> names = newList.get();
        names.add("An");
        names.add("Binh");

        List<User> users = new ArrayList<>();
        names.forEach(n -> users.add(newUser.apply(n)));
        System.out.println(users);

        String[] array = names.toArray(String[]::new);          // n -> new String[n]
        System.out.println(array.length + " " + array[1]);
    }
}
```

**Kết quả:**

```text
[User[name=An], User[name=Binh]]
2 Binh
```

Lớp có nhiều constructor thì Java nhìn nơi nhận để chọn: `Supplier` thì lấy cái không tham số, `Function` thì lấy cái một tham số.

---

## 3. Khi nào giữ lambda?

### 3.1. Khi phải làm thêm bất cứ điều gì

| Lambda | Đổi sang `::` được không? | Vì sao |
| :--- | :---: | :--- |
| `s -> s.trim()` | Có | Chuyển nguyên |
| `s -> s.substring(1)` | Không | Có thêm số 1 |
| `s -> !s.isEmpty()` | Không | Có thêm phủ định. Dùng `Predicate.not(String::isEmpty)` |
| `s -> s.trim().length()` | Không | Hai lời gọi |
| `s -> System.out.println("- " + s)` | Không | Có ghép chuỗi |
| `(a, b) -> Math.max(a, b)` | Có | `Math::max` |
| `(a, b) -> b.compareTo(a)` | Không | Đảo thứ tự tham số |
| `() -> new Random()` | Có | `Random::new` |

### 3.2. Khi lambda dễ đọc hơn

`::` ngắn hơn không có nghĩa là luôn rõ hơn. Trong lớp có tên dài, `OrderProcessingService::calculateShipping` chưa chắc dễ đọc hơn `o -> calculateShipping(o)`. IntelliJ hay gợi ý đổi, nhưng **bạn** quyết định.

### 3.3. Khi Java không biết chọn cái nào

```java
import java.util.function.Function;

public class Main {
    public static void main(String[] args) {
        Function<Integer, String> f = Integer::toString;
        System.out.println(f.apply(5));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:5: error: incompatible types: invalid method reference
        Function<Integer, String> f = Integer::toString;
                                      ^
    reference to toString is ambiguous
      both method toString(int) in Integer and method toString() in Integer match
```

`Integer` có **hai** `toString` cùng khớp: `static toString(int i)` là loại 1, và `toString()` của đối tượng là loại 3. Java không đoán bừa. Viết `i -> i.toString()`, hoặc dùng `String::valueOf`.

---

## 4. Comparator: chỗ đáng dùng nhất

### 4.1. comparing: so theo cái gì?

Trước đây ta viết `(a, b) -> Integer.compare(a.score(), b.score())`. Phải nhắc `score()` hai lần, và viết ngược `a` với `b` là sai chiều. `Comparator.comparing` chỉ cần biết **lấy thông tin nào ra so**:

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

record Student(String name, int score, int age) { }

public class Main {
    static void show(String label, List<Student> list) {
        System.out.print(label + ": ");
        list.forEach(s -> System.out.print(s.name() + "(" + s.score() + "," + s.age() + ") "));
        System.out.println();
    }

    public static void main(String[] args) {
        List<Student> list = new ArrayList<>(List.of(new Student("Dung", 8, 21), new Student("An", 9, 20),
                new Student("Chi", 8, 19), new Student("Binh", 9, 22)));

        list.sort(Comparator.comparing(Student::name));
        show("by name      ", list);

        list.sort(Comparator.comparingInt(Student::score));
        show("score up     ", list);

        list.sort(Comparator.comparingInt(Student::score).reversed());
        show("score down   ", list);
    }
}
```

**Kết quả:**

```text
by name      : An(9,20) Binh(9,22) Chi(8,19) Dung(8,21)
score up     : Chi(8,19) Dung(8,21) An(9,20) Binh(9,22)
score down   : An(9,20) Binh(9,22) Chi(8,19) Dung(8,21)
```

`comparingInt` dành cho số `int`, đỡ phải đóng hộp. Có cả `comparingDouble` và `comparingLong`.

Để ý hai dòng cuối: An và Binh cùng 9 điểm, ai đứng trước? `sort` giữ nguyên **thứ tự có từ trước** của những phần tử bằng nhau (gọi là sắp xếp ổn định). Lần sắp thứ nhất xếp theo tên, nên trong mỗi nhóm điểm, tên vẫn theo thứ tự a, b, c.

### 4.2. thenComparing: bằng nhau thì xét tiếp

Đừng trông vào may mắn ở trên. Hãy nói rõ: *điểm cao trước, bằng điểm thì trẻ trước, vẫn bằng nữa thì theo tên*.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

record Student(String name, int score, int age) { }

public class Main {
    public static void main(String[] args) {
        List<Student> list = new ArrayList<>(List.of(new Student("Dung", 8, 21), new Student("Binh", 9, 20),
                new Student("Chi", 8, 19), new Student("An", 9, 20)));

        list.sort(Comparator.comparingInt(Student::score).reversed()
                .thenComparingInt(Student::age)
                .thenComparing(Student::name));

        list.forEach(System.out::println);
    }
}
```

**Kết quả:**

```text
Student[name=An, score=9, age=20]
Student[name=Binh, score=9, age=20]
Student[name=Chi, score=8, age=19]
Student[name=Dung, score=8, age=21]
```

Đọc thẳng từ trên xuống, đúng như câu yêu cầu. Trong SQL, đây là `ORDER BY score DESC, age, name`.

![So lần lượt từng tiêu chí, bằng nhau mới xét tiêu chí sau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/03-then-comparing.png)

> [!WARNING]
> `reversed()` đảo **toàn bộ những gì đứng trước nó**. `comparing(điểm).thenComparing(tuổi).reversed()` đảo cả điểm lẫn tuổi. Chỉ muốn đảo tiêu chí phụ thì viết: `.thenComparing(Student::age, Comparator.reverseOrder())`.

### 4.3. Sắp xếp khi có null

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;

record Task(String name, Integer priority) { }

public class Main {
    public static void main(String[] args) {
        List<Task> tasks = new ArrayList<>(Arrays.asList(new Task("mail", 2), new Task("nap", null), new Task("code", 1)));

        try {
            tasks.sort(Comparator.comparing(Task::priority));
        } catch (NullPointerException e) {
            System.out.println("NullPointerException");
        }

        tasks.sort(Comparator.comparing(Task::priority, Comparator.nullsLast(Comparator.naturalOrder())));
        tasks.forEach(System.out::println);
    }
}
```

**Kết quả:**

```text
NullPointerException
Task[name=code, priority=1]
Task[name=mail, priority=2]
Task[name=nap, priority=null]
```

Đọc tham số thứ hai từ trong ra: "thứ tự tự nhiên, nhưng `null` xếp cuối". Muốn `null` lên đầu thì dùng `nullsFirst`.

| Có sẵn | Cho gì |
| :--- | :--- |
| `Comparator.naturalOrder()` | Thứ tự tự nhiên: 1, 2, 3 hoặc a, b, c |
| `Comparator.reverseOrder()` | Ngược lại |
| `String.CASE_INSENSITIVE_ORDER` | Không phân biệt hoa thường |
| `Map.Entry.comparingByKey()`, `comparingByValue()` | So các cặp trong `Map` |

### 4.4. Cái bẫy reversed với lambda

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> words = new ArrayList<>(List.of("kiwi", "fig", "banana"));
        words.sort(Comparator.comparing(w -> w.length()).reversed());
        System.out.println(words);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:8: error: cannot find symbol
        words.sort(Comparator.comparing(w -> w.length()).reversed());
                                              ^
  symbol:   method length()
  location: variable w of type Object
```

Bỏ `.reversed()` thì chạy, thêm vào thì lỗi. Vì sao? Không có `reversed()`, máy nhìn ra ngoài thấy `words.sort` cần `Comparator<String>` nên suy ra `w` là `String`. Có thêm một lời gọi nối sau, máy phải tính xong `comparing(...)` **trước**, mà lúc đó chưa có manh mối nào về `w`, nên coi là `Object`.

Ba cách sửa:

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> words = new ArrayList<>(List.of("kiwi", "fig", "banana"));

        words.sort(Comparator.comparing(String::length).reversed());               // 1. method reference tự cho biết kiểu
        System.out.println(words);

        words.sort(Comparator.comparing((String w) -> w.length()).reversed());     // 2. ghi kiểu ra
        words.sort(Comparator.comparing(w -> w.length(), Comparator.reverseOrder()));   // 3. đưa chiều vào trong
        System.out.println(words);
    }
}
```

**Kết quả:**

```text
[banana, kiwi, fig]
[banana, kiwi, fig]
```

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Đối tượng được tính lúc nào?

`x::method` và `() -> x.method()` không hoàn toàn giống nhau. Bên trái dấu `::` được **tính ngay** lúc tạo:

```java
import java.util.function.Supplier;

public class Main {
    static String nothing = null;

    public static void main(String[] args) {
        Supplier<Integer> lambda = () -> nothing.length();       // chưa đụng tới nothing
        System.out.println("lambda created");

        try {
            Supplier<Integer> reference = nothing::length;       // tính nothing ngay bây giờ
            System.out.println("reference created");
        } catch (NullPointerException e) {
            System.out.println("NullPointerException while creating the reference");
        }

        nothing = "now I exist";
        System.out.println(lambda.get());
    }
}
```

**Kết quả:**

```text
lambda created
NullPointerException while creating the reference
11
```

Lambda ghi "đi tìm `nothing` rồi hỏi độ dài", tới lúc chạy mới tìm. Method reference ghi "hỏi **đúng người này**", nên phải biết người đó là ai ngay lúc ghi.

### 5.2. Method reference có nhanh hơn không?

Không đáng kể. Cả hai đều được dựng bằng `invokedynamic`. Khác biệt nhỏ là lambda sinh thêm một phương thức `lambda$...`, còn method reference tới phương thức có sẵn thường không cần. Chọn theo **độ dễ đọc**, đừng chọn theo tốc độ.

### 5.3. Comparator phải công bằng

Bộ so sánh viết tay mà không nhất quán, ví dụ nói `a` đứng trước `b` và đồng thời `b` đứng trước `a`, thì `sort` có thể sắp sai, hoặc ném `IllegalArgumentException: Comparison method violates its general contract!`. Dùng `comparing` và `thenComparing` thì luôn nhất quán, vì chúng dựa trên thứ tự có sẵn của từng khóa.

---

## 6. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 6.1. Thuộc loại nào?

```java
import java.util.function.BiFunction;
import java.util.function.Function;

public class Main {
    public static void main(String[] args) {
        BiFunction<String, String, Integer> a = String::compareTo;
        Function<String, Integer> b = "b"::compareTo;
        System.out.println(a.apply("a", "c") + " " + b.apply("a"));
    }
}
```

**Kết quả:**

```text
-2 1
```

`a` là loại 3: `"a".compareTo("c")` ra -2. `b` là loại 2, đối tượng đã định sẵn là `"b"`: `"b".compareTo("a")` ra 1.

### 6.2. reversed đảo cái gì?

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> w = new ArrayList<>(List.of("bb", "a", "aa", "b"));
        w.sort(Comparator.comparing(String::length).thenComparing(Comparator.naturalOrder()).reversed());
        System.out.println(w);
        w.sort(Comparator.comparing(String::length).reversed().thenComparing(Comparator.naturalOrder()));
        System.out.println(w);
    }
}
```

**Kết quả:**

```text
[bb, aa, b, a]
[aa, bb, a, b]
```

Dòng đầu: `reversed` đứng cuối nên đảo cả độ dài lẫn chữ cái. Dòng sau: chỉ đảo độ dài, trong nhóm cùng độ dài thì chữ cái vẫn xuôi.

### 6.3. Cộng vào đối tượng nào?

```java
import java.util.List;

public class Main {
    private int count = 0;

    void add(String s) {
        count += s.length();
    }

    public static void main(String[] args) {
        Main one = new Main();
        List.of("aa", "bbb").forEach(one::add);
        List.of("c").forEach(new Main()::add);
        System.out.println(one.count);
    }
}
```

**Kết quả:**

```text
5
```

`one::add` luôn làm việc trên đúng đối tượng `one`: 2 + 3 = 5. Chữ `"c"` được cộng vào một `Main` khác, không ai giữ lại.

---

## 7. Ví dụ tổng hợp: bảng xếp hạng giải bóng

Luật xếp hạng: điểm cao trước, bằng điểm thì hiệu số cao trước, vẫn bằng thì bàn thắng nhiều trước, cuối cùng theo tên. Đội bỏ giải xếp dưới cùng.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.function.Function;

record Team(String name, int won, int drawn, int goalsFor, int goalsAgainst, boolean withdrawn) {
    int points() {
        return won * 3 + drawn;
    }

    int difference() {
        return goalsFor - goalsAgainst;
    }

    static Team parse(String line) {
        String[] p = line.split(",");
        return new Team(p[0], Integer.parseInt(p[1]), Integer.parseInt(p[2]),
                Integer.parseInt(p[3]), Integer.parseInt(p[4]), p.length > 5);
    }
}

public class Main {
    static final Comparator<Team> RANKING = Comparator.comparing(Team::withdrawn)       // false đứng trước true
            .thenComparing(Team::points, Comparator.reverseOrder())
            .thenComparing(Team::difference, Comparator.reverseOrder())
            .thenComparing(Team::goalsFor, Comparator.reverseOrder())
            .thenComparing(Team::name);

    static <T, R> List<R> convert(List<T> list, Function<T, R> f) {
        List<R> result = new ArrayList<>();
        list.forEach(t -> result.add(f.apply(t)));
        return result;
    }

    public static void main(String[] args) {
        List<Team> teams = convert(List.of("Lions,3,1,9,4", "Tigers,3,1,8,3", "Bears,2,4,7,5",
                "Eagles,5,0,12,2,out", "Wolves,4,0,6,6", "Foxes,3,1,9,4"), Team::parse);

        teams.sort(RANKING);

        for (int i = 0; i < teams.size(); i++) {
            Team t = teams.get(i);
            System.out.printf("%d. %-7s %2d pts  %+d  %d goals%s%n", i + 1, t.name(), t.points(),
                    t.difference(), t.goalsFor(), t.withdrawn() ? "  (withdrawn)" : "");
        }
    }
}
```

**Kết quả:**

```text
1. Wolves  12 pts  +0  6 goals
2. Foxes   10 pts  +5  9 goals
3. Lions   10 pts  +5  9 goals
4. Tigers  10 pts  +5  8 goals
5. Bears   10 pts  +2  7 goals
6. Eagles  15 pts  +10  12 goals  (withdrawn)
```

- `RANKING` là **luật giải đấu viết thành code**. Ban tổ chức đổi luật thì đổi thứ tự các dòng.
- Đặt nó làm hằng số `static final` để dùng lại ở mọi nơi, kể cả trong `TreeSet` hay `PriorityQueue`.
- `Team::parse` là loại 1, `Team::points` là loại 3. Cùng nằm trong một lớp, chỉ khác chữ `static`.

---

## 8. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Viết `String::length()` | Không biên dịch được. Bỏ ngoặc |
| 2 | Cố nhét thêm tham số vào `::` | Không được. Quay về lambda |
| 3 | `comparing(w -> w.length()).reversed()` | Mất kiểu của `w`. Dùng `String::length` |
| 4 | Đặt `reversed()` ở cuối mà chỉ muốn đảo một tiêu chí | Đảo hết. Dùng `Comparator.reverseOrder()` cho riêng tiêu chí đó |
| 5 | Sắp theo khóa có thể `null` | `NullPointerException`. Bọc `nullsLast` |
| 6 | Sắp nhiều lần liên tiếp thay cho `thenComparing` | Chậm và khó hiểu. Gộp một bộ so sánh |
| 7 | `obj::method` khi `obj` có thể `null` | Nổ ngay lúc tạo, trước cả khi dùng |
| 8 | `(a, b) -> a.price() - b.price()` | Có thể tràn số. Dùng `comparingInt` |

---

## 9. Tóm tắt nhanh

> [!NOTE]
> - `X::y` nghĩa là "dùng phương thức `y` có sẵn". Dùng khi lambda chỉ **chuyển nguyên** tham số.
> - Bốn loại: `Lớp::hàmStatic`, `đốiTượng::hàm`, `Lớp::hàmThường` (tham số đầu làm chủ), `Lớp::new`.
> - Không có ngoặc sau tên. Có thêm việc gì thì quay về lambda.
> - Sắp xếp: `comparing(khóa)`, bằng nhau thì `thenComparing(khóa)`, ngược chiều thì `reversed()` hoặc `reverseOrder()`.
> - `reversed()` đảo mọi thứ đứng trước nó.
> - Khóa có thể `null` thì bọc bằng `nullsFirst` hoặc `nullsLast`.
> - Vế trái của `::` được tính ngay lúc tạo.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Đổi qua đổi lại

Đổi lambda thành method reference nếu được, và ghi loại nào. Không được thì nói lý do.

1. `s -> Double.parseDouble(s)`
2. `u -> u.getEmail()`
3. `x -> list.add(x)`
4. `() -> new HashMap<>()`
5. `s -> s.charAt(0)`
6. `(a, b) -> a.concat(b)`
7. `n -> n * 2`
8. `s -> new StringBuilder(s)`

<details>
<summary><b>Gợi ý</b></summary>

Hỏi: "có đúng một lời gọi không?" và "tham số có được chuyển nguyên, đúng thứ tự, không thêm gì không?".

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `Double::parseDouble`, loại 1 (static).
2. `User::getEmail`, loại 3 (của phần tử).
3. `list::add`, loại 2 (của đối tượng `list`).
4. `HashMap::new`, loại 4.
5. Không. Có thêm số 0.
6. `String::concat`, loại 3. `a` làm chủ, `b` vào ngoặc.
7. Không. Phép nhân không phải là phương thức.
8. `StringBuilder::new`, loại 4, constructor nhận một chuỗi.

</details>

### 10.2. Vừa: Kệ sách

Cho `record Book(String title, String author, int year, Double rating)`, trong đó `rating` có thể `null`. Viết ba bộ so sánh: (a) tác giả không phân biệt hoa thường, rồi năm mới trước; (b) điểm cao trước, chưa có điểm xếp cuối, bằng nhau thì theo tên; (c) tên ngắn trước, cùng độ dài thì theo bảng chữ cái.

**Kết quả cần in ra:**

```text
author: Java Streams SQL Git
rating: SQL Java Streams Git
title : Git SQL Java Streams
```

<details>
<summary><b>Gợi ý</b></summary>

`comparing` có bản nhận hai tham số: khóa, và cách so khóa đó. Với (b), cách so là `nullsLast(reverseOrder())`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

record Book(String title, String author, int year, Double rating) { }

public class Main {
    static void show(String label, List<Book> books, Comparator<Book> order) {
        List<Book> copy = new ArrayList<>(books);
        copy.sort(order);
        System.out.print(label + ":");
        copy.forEach(b -> System.out.print(" " + b.title()));
        System.out.println();
    }

    public static void main(String[] args) {
        List<Book> books = List.of(new Book("Streams", "an", 2020, 4.5), new Book("Git", "Binh", 2019, null),
                new Book("SQL", "binh", 2024, 4.8), new Book("Java", "An", 2023, 4.5));

        show("author", books, Comparator.comparing(Book::author, String.CASE_INSENSITIVE_ORDER)
                .thenComparing(Book::year, Comparator.reverseOrder()));
        show("rating", books, Comparator.comparing(Book::rating, Comparator.nullsLast(Comparator.reverseOrder()))
                .thenComparing(Book::title));
        show("title ", books, Comparator.comparing((Book b) -> b.title().length())
                .thenComparing(Book::title));
    }
}
```

Ở bộ thứ ba, phải ghi rõ `(Book b)` vì sau đó còn nối thêm `thenComparing`, đúng cái bẫy ở mục 4.4. `show` sắp trên **bản sao**, nên danh sách gốc không đổi.

</details>

### 10.3. Khó: Sắp xếp theo yêu cầu người dùng

Trang web gửi lên chuỗi như `"-price,title"`: dấu trừ là giảm dần, dấu phẩy ngăn cách tiêu chí. Viết `Comparator<Product> parse(String spec)`. Tên cột lạ thì ném `IllegalArgumentException` có liệt kê các cột cho phép.

**Kết quả cần in ra:**

```text
title -> bag book cap pen
-price,title -> bag book pen cap
-sold,price -> pen cap bag book
color -> unknown column color, allowed: [price, sold, title]
```

<details>
<summary><b>Gợi ý</b></summary>

Dùng `Map<String, Comparator<Product>>` cất sẵn bộ so sánh của từng cột. Lần lượt nối bằng `thenComparing(Comparator)`, cột nào có dấu trừ thì `reversed()` riêng nó trước khi nối.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

record Product(String title, int price, int sold) { }

public class Main {
    static final Map<String, Comparator<Product>> COLUMNS = new TreeMap<>(Map.of(
            "title", Comparator.comparing(Product::title),
            "price", Comparator.comparingInt(Product::price),
            "sold", Comparator.comparingInt(Product::sold)));

    static Comparator<Product> parse(String spec) {
        Comparator<Product> result = null;
        for (String part : spec.split(",")) {
            boolean down = part.startsWith("-");
            String name = down ? part.substring(1) : part;
            Comparator<Product> c = COLUMNS.get(name);
            if (c == null) {
                throw new IllegalArgumentException("unknown column " + name + ", allowed: " + COLUMNS.keySet());
            }
            c = down ? c.reversed() : c;
            result = result == null ? c : result.thenComparing(c);
        }
        return result;
    }

    public static void main(String[] args) {
        List<Product> products = List.of(new Product("pen", 60, 500), new Product("book", 90, 40),
                new Product("bag", 90, 75), new Product("cap", 45, 75));

        for (String spec : List.of("title", "-price,title", "-sold,price", "color")) {
            try {
                List<Product> copy = new ArrayList<>(products);
                copy.sort(parse(spec));
                System.out.print(spec + " ->");
                copy.forEach(p -> System.out.print(" " + p.title()));
                System.out.println();
            } catch (IllegalArgumentException e) {
                System.out.println(spec + " -> " + e.getMessage());
            }
        }
    }
}
```

Danh sách cột cho phép không chỉ để báo lỗi đẹp. Nếu ghép thẳng chữ người dùng gửi vào câu SQL `ORDER BY`, đó là một lỗ hổng bảo mật. Chỉ nhận những cột có trong bảng là cách làm đúng.

</details>

---

## 11. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Method reference là gì?</summary>

Cách viết gọn của lambda khi thân chỉ gọi đúng một phương thức có sẵn và chuyển nguyên tham số.

</details>

<details>
<summary><b>Câu 2:</b> <code>String::length</code> và <code>String::length()</code> khác nhau thế nào?</summary>

Có ngoặc là cú pháp sai. Sau `::` chỉ có tên phương thức. Tên không có ngoặc nghĩa là "chỉ vào phương thức đó", còn có ngoặc nghĩa là "chạy nó ngay".

</details>

<details>
<summary><b>Câu 3:</b> Tạo một method reference có chạy phương thức đó không?</summary>

Không. Phương thức chỉ chạy khi functional interface được gọi.

</details>

<details>
<summary><b>Câu 4:</b> Mọi method reference có đổi thành lambda được không? Ngược lại thì sao?</summary>

Đổi thành lambda thì luôn được. Ngược lại chỉ khi lambda là một lời gọi duy nhất, không thêm bớt gì.

</details>

### Bốn loại

<details>
<summary><b>Câu 5:</b> Kể bốn loại method reference.</summary>

Hàm static, phương thức của một đối tượng cụ thể, phương thức của chính phần tử, và constructor.

</details>

<details>
<summary><b>Câu 6:</b> <code>Integer::parseInt</code> thuộc loại nào?</summary>

Hàm static, tương đương `s -> Integer.parseInt(s)`. Bên trái `::` là tên lớp, và `parseInt` là phương thức `static` của lớp đó.

</details>

<details>
<summary><b>Câu 7:</b> <code>System.out::println</code> thuộc loại nào?</summary>

Phương thức của một đối tượng cụ thể là `System.out`. Tương đương `x -> System.out.println(x)`. Đối tượng đứng trước dấu `::` được chốt từ lúc tạo.

</details>

<details>
<summary><b>Câu 8:</b> <code>String::toUpperCase</code> thuộc loại nào dù viết giống static?</summary>

Phương thức của chính phần tử, tương đương `s -> s.toUpperCase()`.

</details>

<details>
<summary><b>Câu 9:</b> Với <code>BiPredicate&lt;String, String&gt; p = String::startsWith</code>, tham số nào đứng trước dấu chấm?</summary>

Tham số đầu tiên: `(a, b) -> a.startsWith(b)`. Vì vậy `p.test("hello", "he")` hỏi `"hello".startsWith("he")`, ra `true`. Đảo hai tham số thì ra `false`.

</details>

<details>
<summary><b>Câu 10:</b> <code>ArrayList::new</code> dùng làm <code>Supplier</code> nghĩa là gì?</summary>

`() -> new ArrayList<>()`. Dùng cho `Function<Integer, List<String>>` thì cũng viết y như vậy, nhưng lần này nó là `n -> new ArrayList<>(n)`. Nơi nhận quyết định constructor nào được gọi.

</details>

<details>
<summary><b>Câu 11:</b> <code>String[]::new</code> nghĩa là gì?</summary>

`n -> new String[n]`, hay dùng với `toArray`. `list.toArray(String[]::new)` trả về `String[]`, còn `list.toArray()` trần trả về `Object[]`.

</details>

<details>
<summary><b>Câu 12:</b> <code>this::check</code> nghĩa là gì?</summary>

Gọi phương thức `check` của đối tượng hiện tại, tương đương `x -> this.check(x)`.

</details>

### Chọn lựa

<details>
<summary><b>Câu 13:</b> <code>s -&gt; s.substring(1)</code> có đổi sang <code>::</code> được không?</summary>

Không, vì có thêm tham số 1. Method reference chỉ chuyển nguyên tham số nhận được, không có chỗ nào để viết thêm số 1.

</details>

<details>
<summary><b>Câu 14:</b> Phủ định <code>String::isEmpty</code> bằng cách nào?</summary>

`Predicate.not(String::isEmpty)`. Viết `!String::isEmpty` là lỗi cú pháp, vì `!` chỉ dùng được với giá trị `boolean`.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao <code>Function&lt;Integer, String&gt; f = Integer::toString</code> báo lỗi?</summary>

Vì có hai `toString` cùng khớp, một static và một không, Java không biết chọn cái nào.

</details>

<details>
<summary><b>Câu 16:</b> Lambda dài nên làm gì cho gọn?</summary>

Tách thân thành một phương thức có tên, rồi dùng method reference tới nó.

</details>

### Comparator

<details>
<summary><b>Câu 17:</b> <code>Comparator.comparing(Student::name)</code> làm gì?</summary>

Tạo bộ so sánh lấy `name` của hai phần tử ra so theo thứ tự tự nhiên.

</details>

<details>
<summary><b>Câu 18:</b> Sắp giảm dần theo điểm viết thế nào?</summary>

`Comparator.comparingInt(Student::score).reversed()`. Hoặc `comparing(Student::score, Comparator.reverseOrder())`, tiện khi còn nối thêm tiêu chí phụ.

</details>

<details>
<summary><b>Câu 19:</b> <code>thenComparing</code> được dùng khi nào?</summary>

Khi tiêu chí trước cho kết quả bằng nhau. Ví dụ xếp theo điểm, bằng điểm mới xét tới tên: `comparingInt(Student::score).thenComparing(Student::name)`.

</details>

<details>
<summary><b>Câu 20:</b> <code>comparing(A).thenComparing(B).reversed()</code> đảo những gì?</summary>

Đảo cả A lẫn B. Vì `reversed()` lật cả bộ so sánh đã ghép trước nó. Muốn đảo riêng một tiêu chí thì đặt `reverseOrder()` vào đúng tiêu chí đó.

</details>

<details>
<summary><b>Câu 21:</b> Chỉ đảo tiêu chí phụ thì viết thế nào?</summary>

`.thenComparing(khóa, Comparator.reverseOrder())`. Ví dụ `comparing(Student::city).thenComparing(Student::name, Comparator.reverseOrder())`: thành phố xếp xuôi, tên xếp ngược.

</details>

<details>
<summary><b>Câu 22:</b> Khóa có thể <code>null</code> thì xử lý thế nào?</summary>

Đưa thêm `Comparator.nullsLast(Comparator.naturalOrder())` làm cách so khóa.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao dùng <code>comparingInt</code> thay cho <code>comparing</code> với số <code>int</code>?</summary>

Để không phải đóng hộp thành `Integer` ở mỗi lần so. Xếp một triệu phần tử cần khoảng hai mươi triệu lần so, mỗi lần gói hai số thì tốn đáng kể.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao <code>comparing(w -&gt; w.length()).reversed()</code> không biên dịch được?</summary>

Vì phải tính xong `comparing` trước khi gọi `reversed`, lúc đó chưa biết kiểu của `w`.

</details>

<details>
<summary><b>Câu 25:</b> Sửa lỗi đó thế nào?</summary>

Dùng `String::length`, hoặc ghi kiểu `(String w) -> w.length()`.

</details>

<details>
<summary><b>Câu 26:</b> Sắp xếp ổn định nghĩa là gì?</summary>

Những phần tử bằng nhau giữ nguyên thứ tự trước đó. `List.sort` là ổn định.

</details>

### Đào sâu

<details>
<summary><b>Câu 27:</b> <code>obj::method</code> với <code>obj</code> đang <code>null</code> thì nổ lúc nào?</summary>

Ngay lúc tạo, vì vế trái được tính ngay. Vì vậy `Runnable r = obj::run;` ném `NullPointerException` ngay ở dòng này, dù chưa ai gọi `r.run()`.

</details>

<details>
<summary><b>Câu 28:</b> <code>() -&gt; obj.method()</code> với <code>obj</code> đang <code>null</code> thì sao?</summary>

Lúc tạo không sao. Chỉ nổ khi được gọi. Vì `obj` chỉ được nhìn tới khi thân lambda chạy. Đây là một trong số ít chỗ lambda và method reference khác nhau thật sự.

</details>

<details>
<summary><b>Câu 29:</b> Method reference có nhanh hơn lambda không?</summary>

Không đáng kể. Chọn theo độ dễ đọc. Cả hai đều được dịch bằng `invokedynamic`.

</details>

<details>
<summary><b>Câu 30:</b> Lỗi <code>Comparison method violates its general contract</code> do đâu?</summary>

Bộ so sánh viết tay không nhất quán, ví dụ hai phần tử cùng nói mình đứng trước nhau.

</details>

---

| [« Bài 2: Functional interface](./02-functional-interfaces.md) | [Về đầu trang](#bài-3-gọi-thẳng-tên-hàm-method-reference) | [Bài 4: Stream căn bản »](./04-stream-basics.md) |
| :--- | :---: | ---: |
