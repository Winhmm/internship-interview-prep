# Bài 1: Hàm không tên (Lambda Expression)

> **Java Core · Lambda và Stream · Bài 1/9**
>
> Mở bất kỳ dự án Spring Boot nào ra, bạn sẽ gặp dấu `->` ở khắp nơi. Người mới thường chép lại mà không hiểu, rồi sợ mỗi khi phải sửa. Thật ra lambda chỉ là một ý rất đơn giản: **gói một việc cần làm lại, rồi đưa nó cho người khác**, giống như đưa một con số hay một chuỗi. Bài này đi từ chỗ chưa có lambda, để bạn thấy vì sao nó phải ra đời.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu lambda là gì, và nó thay thế cho cái gì
- [x] Viết được mọi dạng lambda, từ đầy đủ tới gọn nhất
- [x] Biết lambda có kiểu gì, và chạy vào lúc nào
- [x] Giải thích lỗi `must be final or effectively final`
- [x] Dùng lambda với `List` và `Map`: `removeIf`, `sort`, `computeIfAbsent`
- [x] Phân biệt lambda với lớp vô danh

**Bản đồ bài học:**

```mermaid
mindmap
  root((Lambda))
    Là gì
      Một việc cần làm
      Đưa đi như dữ liệu
    Cú pháp
      Tham số
      Mũi tên
      Thân hàm
    Kiểu
      Nhìn vào nơi nhận
      Functional interface
    Khi nào chạy
      Tạo ra chưa chạy
      Người nhận gọi mới chạy
    Biến bên ngoài
      Chỉ được đọc
      effectively final
    Dùng ngay
      removeIf
      sort
      computeIfAbsent
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tờ giấy dặn việc**: bạn không tự làm, bạn ghi cách làm lên giấy rồi đưa cho người khác. Người đó làm lúc nào là việc của họ.
> 2. Khi dạy, viết hàm đầy đủ lên bảng, rồi **xóa dần** từng phần mà máy tự đoán được. Phần còn lại chính là lambda.
> 3. Khi đọc, tập đọc `->` thành chữ "**thì cho ra**": `x -> x * 2` là "đưa `x` vào thì cho ra `x * 2`".

> [!NOTE]
> **Kiến thức cần có trước:** [Interface](../oop/08-interface.md) và [ArrayList](../collections/03-array-list.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao cần lambda?](#1-vì-sao-cần-lambda)
2. [Cú pháp](#2-cú-pháp)
3. [Lambda có kiểu gì?](#3-lambda-có-kiểu-gì)
4. [Lambda chạy lúc nào?](#4-lambda-chạy-lúc-nào)
5. [Dùng biến bên ngoài](#5-dùng-biến-bên-ngoài)
6. [Dùng ngay với List và Map](#6-dùng-ngay-với-list-và-map)
7. [Lambda và lớp vô danh](#7-lambda-và-lớp-vô-danh)
8. [Bên trong máy ảo Java](#8-bên-trong-máy-ảo-java)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Ví dụ tổng hợp: máy tính bằng Map](#10-ví-dụ-tổng-hợp-máy-tính-bằng-map)
11. [Lộ trình 9 bài Lambda và Stream](#11-lộ-trình-9-bài-lambda-và-stream)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Cô Hạnh có một xưởng phân loại trái cây với một cái máy rất tốt. Máy chỉ biết làm một việc: lấy từng quả, **hỏi xem có giữ lại không**, rồi bỏ vào thùng.

Hôm thứ hai, khách muốn quả **nặng trên 200 gam**. Hôm thứ ba, khách khác muốn quả **màu đỏ**. Hôm thứ tư, quả **không bị dập**.

**Cách thứ nhất:** mỗi yêu cầu mua một cái máy mới. Ba khách, ba máy, giống hệt nhau trừ đúng một chỗ: câu hỏi.

**Cách thứ hai:** thuê hẳn một nhân viên cho mỗi yêu cầu, có tên tuổi, hợp đồng, bàn làm việc. Mà việc của họ chỉ là trả lời một câu hỏi, đúng một buổi sáng.

**Cách thứ ba:** ghi câu hỏi lên **một tờ giấy** rồi dán vào máy. *"Nặng trên 200 gam thì giữ."* Hôm sau thay tờ khác.

- Mua ba cái máy là **chép code ba lần**.
- Thuê nhân viên có hợp đồng là viết một **lớp có tên**, hoặc **lớp vô danh**.
- Tờ giấy là **lambda**.

![Một cái máy phân loại, ba tờ giấy dặn việc khác nhau dán vào cùng một chỗ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Lambda** | Một hàm nhỏ không có tên, viết ngay tại chỗ cần | Tờ giấy dặn việc |
| **Functional interface** | Interface có đúng một phương thức trừu tượng | Chỗ dán giấy, chỉ vừa một tờ |
| **Lớp vô danh (anonymous class)** | Lớp viết tại chỗ, không đặt tên | Nhân viên thời vụ, vẫn phải làm hồ sơ |
| **Truyền hành vi** | Đưa một việc cần làm vào hàm khác | Đưa giấy cho người khác làm |
| **Effectively final** | Biến không ghi `final` nhưng chẳng ai gán lại lần nào | Số nhà: không ai cấm đổi, nhưng chưa từng đổi |
| **Capture (chụp lại)** | Lambda ghi nhớ biến ở bên ngoài | Chép con số lên tờ giấy |
| **Callback** | Việc đưa trước, sẽ được gọi lại sau | "Khi nào xong thì gọi số này" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4.1, 6, 11 | Đọc hiểu và viết được lambda |
| **Lần hai** | 3, 4.2, 5, 10 | Hiểu kiểu của lambda, và lỗi hay gặp nhất |
| **Khi ôn phỏng vấn** | 7, 8, 9 | Trả lời câu hỏi so sánh và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao cần lambda?

### 1.1. Ba hàm giống nhau gần hết

```java
import java.util.ArrayList;
import java.util.List;

record Fruit(String name, int weight, String color) { }

public class Main {
    static List<Fruit> heavy(List<Fruit> all) {
        List<Fruit> result = new ArrayList<>();
        for (Fruit f : all) {
            if (f.weight() > 200) {                  // chỉ khác dòng này
                result.add(f);
            }
        }
        return result;
    }

    static List<Fruit> red(List<Fruit> all) {
        List<Fruit> result = new ArrayList<>();
        for (Fruit f : all) {
            if (f.color().equals("red")) {           // và dòng này
                result.add(f);
            }
        }
        return result;
    }

    public static void main(String[] args) {
        List<Fruit> all = List.of(new Fruit("apple", 180, "red"), new Fruit("mango", 350, "yellow"),
                new Fruit("plum", 60, "red"), new Fruit("pomelo", 900, "green"));
        System.out.println("heavy: " + heavy(all).stream().map(Fruit::name).toList());
        System.out.println("red  : " + red(all).stream().map(Fruit::name).toList());
    }
}
```

**Kết quả:**

```text
heavy: [mango, pomelo]
red  : [apple, plum]
```

(Đoạn `.stream().map(...).toList()` ở `main` chỉ để in tên cho gọn, bạn sẽ học ở [bài 4](./04-stream-basics.md).)

Hai hàm giống hệt nhau trừ **một câu hỏi**. Thêm "quả vàng và nặng trên 300" là thêm mười dòng nữa. Ta muốn viết cái máy **một lần**, còn câu hỏi thì đưa từ ngoài vào.

Nhưng làm sao đưa một **câu hỏi** vào hàm? Tham số từ trước tới giờ toàn là số, chuỗi, đối tượng.

### 1.2. Đưa câu hỏi vào bằng interface

Java trả lời: gói câu hỏi vào một đối tượng.

```java
import java.util.ArrayList;
import java.util.List;

record Fruit(String name, int weight, String color) { }

interface Rule {
    boolean keep(Fruit f);                           // câu hỏi: có giữ quả này không?
}

public class Main {
    static List<String> sort(List<Fruit> all, Rule rule) {
        List<String> result = new ArrayList<>();
        for (Fruit f : all) {
            if (rule.keep(f)) {                      // hỏi
                result.add(f.name());
            }
        }
        return result;
    }

    public static void main(String[] args) {
        List<Fruit> all = List.of(new Fruit("apple", 180, "red"), new Fruit("mango", 350, "yellow"),
                new Fruit("plum", 60, "red"), new Fruit("pomelo", 900, "green"));

        System.out.println(sort(all, new Rule() {    // lớp vô danh
            @Override
            public boolean keep(Fruit f) {
                return f.weight() > 200;
            }
        }));
    }
}
```

**Kết quả:**

```text
[mango, pomelo]
```

Máy `sort` giờ chỉ còn một cái. Nhưng nhìn chỗ gọi: sáu dòng, trong đó chỉ có `f.weight() > 200` là có ý nghĩa. Phần còn lại là thủ tục giấy tờ.

### 1.3. Bỏ hết giấy tờ

Trình biên dịch biết những gì về đoạn trên?

- Tham số thứ hai của `sort` là `Rule`. Vậy `new Rule()` là thừa.
- `Rule` chỉ có **một** phương thức trừu tượng. Vậy tên `keep` cũng thừa.
- `keep` nhận `Fruit`, trả về `boolean`. Vậy ghi kiểu ra cũng thừa.

Bỏ hết những gì thừa:

```java
import java.util.ArrayList;
import java.util.List;

record Fruit(String name, int weight, String color) { }

interface Rule {
    boolean keep(Fruit f);
}

public class Main {
    static List<String> sort(List<Fruit> all, Rule rule) {
        List<String> result = new ArrayList<>();
        for (Fruit f : all) {
            if (rule.keep(f)) {
                result.add(f.name());
            }
        }
        return result;
    }

    public static void main(String[] args) {
        List<Fruit> all = List.of(new Fruit("apple", 180, "red"), new Fruit("mango", 350, "yellow"),
                new Fruit("plum", 60, "red"), new Fruit("pomelo", 900, "green"));

        System.out.println(sort(all, f -> f.weight() > 200));
        System.out.println(sort(all, f -> f.color().equals("red")));
        System.out.println(sort(all, f -> f.color().equals("yellow") && f.weight() > 300));
    }
}
```

**Kết quả:**

```text
[mango, pomelo]
[apple, plum]
[mango]
```

`f -> f.weight() > 200` đọc là: "đưa vào một `f`, cho ra câu trả lời `f` có nặng trên 200 không". Đó chính là tờ giấy của cô Hạnh.

> [!NOTE]
> **Lambda** là cách viết gọn một đối tượng cài đặt interface có đúng một phương thức trừu tượng. Nó không cho Java thêm khả năng mới, nhưng làm cho việc **truyền hành vi** dễ tới mức ai cũng muốn dùng.

---

## 2. Cú pháp

### 2.1. Ba phần

![Lambda gồm tham số, mũi tên và thân hàm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/01-syntax.png)

| Phần | Ví dụ | Trả lời câu |
| :--- | :--- | :--- |
| Tham số | `(a, b)` | Nhận vào những gì? |
| Mũi tên | `->` | |
| Thân | `a + b` | Làm gì, cho ra gì? |

### 2.2. Từ dài tới ngắn

Bốn dòng dưới đây **cùng một nghĩa**, mỗi dòng bỏ bớt một thứ:

```java
interface Doubler {
    int apply(int x);
}

public class Main {
    public static void main(String[] args) {
        Doubler a = (int x) -> { return x * 2; };    // đầy đủ
        Doubler b = (x) -> { return x * 2; };        // bỏ kiểu
        Doubler c = (x) -> x * 2;                    // bỏ ngoặc nhọn và return
        Doubler d = x -> x * 2;                      // một tham số thì bỏ luôn ngoặc tròn

        System.out.println(a.apply(5) + " " + b.apply(5) + " " + c.apply(5) + " " + d.apply(5));
    }
}
```

**Kết quả:**

```text
10 10 10 10
```

Quy tắc bỏ bớt:

- **Kiểu tham số**: bỏ được khi máy tự đoán ra. Bỏ thì bỏ **hết**, không được `(int a, b)`.
- **Ngoặc tròn**: chỉ bỏ được khi có **đúng một** tham số và không ghi kiểu.
- **Ngoặc nhọn, `return`, dấu chấm phẩy**: bỏ được khi thân chỉ là **một biểu thức**. Bỏ thì bỏ cả ba.

### 2.3. Không có tham số, và thân nhiều dòng

```java
interface Task {
    void run();
}

interface Discount {
    int apply(int price, int quantity);
}

public class Main {
    public static void main(String[] args) {
        Task hello = () -> System.out.println("hello");          // không tham số: vẫn phải có ()
        hello.run();

        Discount rule = (price, quantity) -> {                   // nhiều dòng: phải có { } và return
            int total = price * quantity;
            if (quantity >= 10) {
                return total * 90 / 100;
            }
            return total;
        };
        System.out.println(rule.apply(20_000, 3));
        System.out.println(rule.apply(20_000, 10));
    }
}
```

**Kết quả:**

```text
hello
60000
180000
```

> [!TIP]
> Thân dài quá ba dòng thì hãy tách ra thành một phương thức có tên. Tờ giấy dặn việc mà dài hai trang thì không ai muốn đọc.

### 2.4. Lỗi cú pháp hay gặp

Mở ngoặc nhọn mà quên `return`:

```java
interface Doubler {
    int apply(int x);
}

public class Main {
    public static void main(String[] args) {
        Doubler d = x -> { x * 2; };
        System.out.println(d.apply(5));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: not a statement
        Doubler d = x -> { x * 2; };
                             ^
```

Trong ngoặc nhọn, `x * 2;` không phải là một câu lệnh. Hoặc viết `x -> x * 2`, hoặc viết `x -> { return x * 2; }`.

| Viết | Được không? | Vì sao |
| :--- | :---: | :--- |
| `() -> 42` | Có | Không tham số |
| `x -> x + 1` | Có | |
| `(x, y) -> x + y` | Có | |
| `(int x, int y) -> x + y` | Có | Ghi kiểu cho cả hai |
| `(int x, y) -> x + y` | Không | Ghi kiểu thì ghi hết |
| `x, y -> x + y` | Không | Hai tham số phải có ngoặc |
| `int x -> x + 1` | Không | Ghi kiểu thì phải có ngoặc |
| `x -> return x + 1` | Không | `return` phải nằm trong `{ }` |

---

## 3. Lambda có kiểu gì?

### 3.1. Nhìn vào nơi nhận

Bản thân lambda **không có kiểu cố định**. Nơi nhận nó mong đợi interface nào thì nó thành interface đó. Cùng một dòng chữ, hai kiểu khác nhau:

```java
interface Rule {
    boolean check(String s);
}

interface Filter {
    boolean accept(String s);
}

public class Main {
    public static void main(String[] args) {
        Rule rule = s -> s.isEmpty();
        Filter filter = s -> s.isEmpty();                 // chữ giống hệt, kiểu khác

        System.out.println(rule.check(""));
        System.out.println(filter.accept("java"));
    }
}
```

**Kết quả:**

```text
true
false
```

Điều kiện duy nhất: nơi nhận phải là **functional interface**, và tham số cùng kiểu trả về phải khớp.

### 3.2. Không có nơi nhận thì không đoán được

```java
public class Main {
    public static void main(String[] args) {
        var twice = x -> x * 2;
        System.out.println(twice);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:3: error: cannot infer type for local variable twice
        var twice = x -> x * 2;
            ^
  (lambda expression needs an explicit target-type)
```

`var` bảo máy "nhìn vế phải mà đoán kiểu", còn lambda thì bảo "nhìn vế trái mà đoán kiểu". Hai bên chờ nhau, nên máy chịu thua. Phải ghi kiểu ra. Java có sẵn mấy chục kiểu dùng cho việc này, là nội dung của [bài 2](./02-functional-interfaces.md).

---

## 4. Lambda chạy lúc nào?

### 4.1. Viết ra chưa phải là chạy

```java
interface Task {
    void run();
}

public class Main {
    static void twice(Task task) {
        System.out.println("twice: begin");
        task.run();
        task.run();
        System.out.println("twice: end");
    }

    public static void main(String[] args) {
        Task t = () -> System.out.println("  ding!");
        System.out.println("the note is written");
        twice(t);
    }
}
```

**Kết quả:**

```text
the note is written
twice: begin
  ding!
  ding!
twice: end
```

Dòng `Task t = ...` chỉ **ghi tờ giấy**. Chữ `ding!` chưa hề in ra. Tới khi `twice` gọi `task.run()`, việc mới được làm, và làm hai lần vì gọi hai lần.

![Dòng tạo lambda chỉ ghi giấy, người nhận gọi run thì việc mới chạy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/01-when.png)

Đây là chỗ người mới nhầm nhiều nhất. **Tạo lambda** và **chạy lambda** là hai thời điểm khác nhau, có thể cách nhau vài giây, hoặc không bao giờ chạy.

### 4.2. Trì hoãn có ích gì?

Vì chưa chạy ngay, ta có thể **bỏ qua** một việc tốn kém khi không cần:

```java
interface Message {
    String build();
}

public class Main {
    static boolean debug = false;

    static String expensiveReport() {
        System.out.println("  ... counting one million rows ...");
        return "report";
    }

    static void logEager(String message) {
        if (debug) {
            System.out.println(message);
        }
    }

    static void logLazy(Message message) {
        if (debug) {
            System.out.println(message.build());
        }
    }

    public static void main(String[] args) {
        System.out.println("eager:");
        logEager(expensiveReport());                  // tính xong rồi mới biết là không cần
        System.out.println("lazy:");
        logLazy(() -> expensiveReport());             // chưa tính gì cả
        System.out.println("done");
    }
}
```

**Kết quả:**

```text
eager:
  ... counting one million rows ...
lazy:
done
```

`logEager` phải có chuỗi trước khi được gọi, nên báo cáo bị tính dù không ai xem. `logLazy` chỉ nhận **cách làm** báo cáo, thấy không cần thì thôi. Bạn sẽ gặp lại ý này ở `orElseGet` ([bài 8](./08-optional.md)) và ở toàn bộ Stream.

---

## 5. Dùng biến bên ngoài

### 5.1. Đọc thì được, sửa thì không

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        int limit = 100;                                          // không ai gán lại
        List<Integer> numbers = new ArrayList<>(List.of(50, 150, 250));
        numbers.removeIf(n -> n > limit);                         // đọc limit: được
        System.out.println(numbers);
    }
}
```

**Kết quả:**

```text
[50]
```

Giờ thử đếm bằng một biến bên ngoài:

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        int count = 0;
        List.of("a", "b", "c").forEach(s -> count++);
        System.out.println(count);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:6: error: local variables referenced from a lambda expression must be final or effectively final
        List.of("a", "b", "c").forEach(s -> count++);
                                            ^
```

Đây là lỗi lambda nổi tiếng nhất. **Effectively final** nghĩa là: không cần ghi chữ `final`, nhưng biến phải **không bao giờ bị gán lại**, kể cả ở ngoài lambda, trước hay sau đều tính.

### 5.2. Vì sao Java cấm?

Biến cục bộ sống trong khung hàm trên stack, hàm xong là mất. Còn lambda có thể được cất đi và chạy **rất lâu sau đó**. Vì vậy khi tạo lambda, Java **chép giá trị** của biến lên tờ giấy.

![Lambda giữ một bản chép của biến limit, không phải chính biến đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/01-capture.png)

Đã là bản chép thì sửa một bên, bên kia không biết. Để khỏi có hai con số khác nhau cùng tên gây hiểu lầm, Java yêu cầu: chép rồi thì đừng ai sửa nữa.

Biến kiểu đối tượng thì cái được chép là **địa chỉ**. Vì thế không được gán lại biến, nhưng **thay đổi bên trong** đối tượng thì được:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> basket = new ArrayList<>();
        List.of("tea", "cake").forEach(item -> basket.add(item.toUpperCase()));    // được: không gán lại basket
        System.out.println(basket);
    }
}
```

**Kết quả:**

```text
[TEA, CAKE]
```

### 5.3. Vậy muốn đếm thì sao?

Cách tốt nhất là **đừng đếm bằng tay**: Stream có `count()`, `sum()`. Đôi khi vòng `for` thường là rõ nhất. Còn khi thật sự cần, dùng một đối tượng giữ số:

```java
import java.util.List;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    public static void main(String[] args) {
        List<String> words = List.of("an", "binh", "chi", "dung");

        long longWords = words.stream().filter(w -> w.length() > 2).count();    // nên dùng
        System.out.println(longWords);

        AtomicInteger index = new AtomicInteger();                              // khi bất đắc dĩ
        words.forEach(w -> System.out.print(index.incrementAndGet() + "." + w + " "));
        System.out.println();
    }
}
```

**Kết quả:**

```text
3
1.an 2.binh 3.chi 4.dung
```

Còn **thuộc tính** của đối tượng thì lambda đọc và sửa thoải mái, vì nó sống trên heap, không mất theo hàm.

---

## 6. Dùng ngay với List và Map

Không cần học gì thêm, bạn đã dùng được những phương thức này:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("dung", "an", "", "chi", "binh"));

        names.removeIf(n -> n.isEmpty());                                  // xóa theo điều kiện
        names.replaceAll(n -> n.substring(0, 1).toUpperCase() + n.substring(1));   // thay từng phần tử
        names.sort((a, b) -> a.compareTo(b));                              // sắp xếp
        System.out.println(names);

        names.sort((a, b) -> a.length() - b.length());                     // ngắn trước, dài sau
        names.forEach(n -> System.out.print(n + " "));
        System.out.println();
    }
}
```

**Kết quả:**

```text
[An, Binh, Chi, Dung]
An Chi Binh Dung
```

`removeIf` thay cho cả đoạn dùng `Iterator` để xóa an toàn ở [bài Iterator](../collections/17-iterator.md). Còn `sort` nhận một lambda hai tham số, trả về số âm nếu `a` đứng trước, dương nếu `b` đứng trước, 0 nếu bằng nhau.

> [!WARNING]
> `a.length() - b.length()` an toàn vì độ dài chuỗi nhỏ và không âm. Với số bất kỳ, phép trừ có thể tràn và sắp sai. Hãy dùng `Integer.compare(a, b)`, hoặc tốt hơn là `Comparator.comparing` ở [bài 3](./03-method-references.md).

Với [Map](../collections/13-map.md):

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        String[] words = {"tea", "cake", "tea", "coffee", "tea"};

        Map<String, Integer> count = new TreeMap<>();
        for (String w : words) {
            count.merge(w, 1, (old, one) -> old + one);                         // có rồi thì cộng thêm
        }
        System.out.println(count);

        Map<Integer, List<String>> byLength = new TreeMap<>();
        for (String w : words) {
            byLength.computeIfAbsent(w.length(), k -> new ArrayList<>()).add(w);   // chưa có thì tạo danh sách
        }
        byLength.forEach((length, list) -> System.out.println(length + " -> " + list));
    }
}
```

**Kết quả:**

```text
{cake=1, coffee=1, tea=3}
3 -> [tea, tea, tea]
4 -> [cake]
6 -> [coffee]
```

| Phương thức | Lambda nhận | Lambda cho ra |
| :--- | :--- | :--- |
| `list.forEach(...)` | phần tử | không gì cả |
| `list.removeIf(...)` | phần tử | `boolean`: có xóa không |
| `list.replaceAll(...)` | phần tử cũ | phần tử mới |
| `list.sort(...)` | hai phần tử | `int`: ai trước |
| `map.forEach(...)` | khóa, giá trị | không gì cả |
| `map.computeIfAbsent(k, ...)` | khóa | giá trị mới |
| `map.merge(k, v, ...)` | giá trị cũ, giá trị thêm vào | giá trị gộp |

---

## 7. Lambda và lớp vô danh

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Chữ this chỉ ai?

```java
interface Task {
    void run();
}

public class Main {
    private final String name = "Main object";

    void demo() {
        Task anonymous = new Task() {
            private final String name = "anonymous object";

            @Override
            public void run() {
                System.out.println("anonymous: " + this.name);
            }
        };
        Task lambda = () -> System.out.println("lambda   : " + this.name);

        anonymous.run();
        lambda.run();
    }

    public static void main(String[] args) {
        new Main().demo();
    }
}
```

**Kết quả:**

```text
anonymous: anonymous object
lambda   : Main object
```

Lớp vô danh là một đối tượng riêng, nên `this` là chính nó. Lambda không tạo ra "căn phòng" mới, nên `this` vẫn là đối tượng **bên ngoài**.

### 7.2. Tham số không được trùng tên

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        String name = "An";
        List.of("Binh", "Chi").forEach(name -> System.out.println(name));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:6: error: variable name is already defined in method main(String[])
        List.of("Binh", "Chi").forEach(name -> System.out.println(name));
                                       ^
```

Cũng vì lambda ở **chung phòng** với code xung quanh. Trong một phòng không thể có hai biến cùng tên. Lớp vô danh thì được, vì nó có phòng riêng.

### 7.3. Bảng so sánh

| | Lambda | Lớp vô danh |
| :--- | :--- | :--- |
| Cài đặt được | Chỉ functional interface | Interface bất kỳ, lớp trừu tượng, lớp thường |
| Số phương thức | Một | Bao nhiêu cũng được |
| Có thuộc tính riêng | Không | Có |
| `this` là | Đối tượng bên ngoài | Chính nó |
| File `.class` riêng | Không | Có, dạng `Main$1.class` |
| Biến cục bộ bên ngoài | Phải effectively final | Cũng vậy |

---

## 8. Bên trong máy ảo Java

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.util.function.IntUnaryOperator;

public class Main {
    public static void main(String[] args) {
        IntUnaryOperator twice = x -> x * 2;
        IntUnaryOperator old = new IntUnaryOperator() {
            @Override
            public int applyAsInt(int x) {
                return x * 2;
            }
        };
        System.out.println(twice.applyAsInt(21) + " " + old.applyAsInt(21));
    }
}
```

```console
$ java Main
42 42
$ ls *.class
Main$1.class
Main.class
$ javap -p Main.class | grep lambda
  private static int lambda$main$0(int);
$ javap -c -p Main.class | grep 'InvokeDynamic #0'
       0: invokedynamic #7,  0              // InvokeDynamic #0:applyAsInt:()Ljava/util/function/IntUnaryOperator;
```

Đọc kết quả:

- Lớp vô danh sinh ra một file riêng là `Main$1.class`. Lambda thì **không**.
- Thân lambda được cất thành một phương thức `private static` tên `lambda$main$0` ngay trong lớp `Main`. Bạn sẽ thấy cái tên này trong stack trace.
- Chỗ tạo lambda dùng lệnh `invokedynamic`: lần đầu chạy tới, máy ảo mới dựng ra đối tượng cài đặt interface. Lambda không chụp biến nào thì thường chỉ được dựng một lần rồi dùng lại.

Vì vậy câu "lambda chỉ là cách viết tắt của lớp vô danh" đúng về **ý nghĩa**, nhưng không đúng về **cách máy thực hiện**.

---

## 9. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 9.1. Ghi giấy lúc nào, đọc lúc nào

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Runnable> tasks = new ArrayList<>();
        for (int i = 1; i <= 3; i++) {
            int copy = i;
            tasks.add(() -> System.out.print(copy + " "));
        }
        System.out.print("start ");
        tasks.forEach(t -> t.run());
        System.out.println("end");
    }
}
```

**Kết quả:**

```text
start 1 2 3 end
```

Mỗi vòng lặp có một biến `copy` **mới**, nên mỗi tờ giấy chép một số khác nhau. Dùng thẳng `i` thì không biên dịch được, vì `i++` gán lại nó.

### 9.2. Đối tượng thay đổi sau khi chụp

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("one");
        Runnable show = () -> System.out.println(sb);
        sb.append(" two");
        show.run();
    }
}
```

**Kết quả:**

```text
one two
```

Lambda chép **địa chỉ**, không chép nội dung. Lúc chạy, nó nhìn vào đối tượng và thấy nội dung **mới nhất**.

### 9.3. Lambda trả về lambda

```java
interface Op {
    int apply(int x);
}

public class Main {
    static Op add(int n) {
        return x -> x + n;
    }

    public static void main(String[] args) {
        Op plus5 = add(5);
        Op plus10 = add(10);
        System.out.println(plus5.apply(1) + " " + plus10.apply(1) + " " + plus5.apply(plus10.apply(0)));
    }
}
```

**Kết quả:**

```text
6 11 15
```

Hàm `add` đã chạy xong từ lâu, biến `n` của nó đã mất, nhưng mỗi lambda vẫn giữ bản chép của riêng mình: 5 và 10. Đây là lý do Java phải **chép**.

---

## 10. Ví dụ tổng hợp: máy tính bằng Map

Thay một chuỗi `if / else` dài bằng một bảng tra: khóa là ký hiệu, giá trị là **việc phải làm**.

```java
import java.util.LinkedHashMap;
import java.util.Map;

interface Operation {
    double apply(double a, double b);
}

class Calculator {
    private final Map<String, Operation> table = new LinkedHashMap<>();

    Calculator() {
        table.put("+", (a, b) -> a + b);
        table.put("-", (a, b) -> a - b);
        table.put("*", (a, b) -> a * b);
        table.put("/", (a, b) -> {
            if (b == 0) {
                throw new IllegalArgumentException("cannot divide by zero");
            }
            return a / b;
        });
    }

    void register(String symbol, Operation op) {         // thêm phép tính từ bên ngoài
        table.put(symbol, op);
    }

    double run(String line) {
        String[] p = line.split(" ");
        Operation op = table.get(p[1]);
        if (op == null) {
            throw new IllegalArgumentException("unknown operator " + p[1] + ", use one of " + table.keySet());
        }
        return op.apply(Double.parseDouble(p[0]), Double.parseDouble(p[2]));
    }
}

public class Main {
    static void show(Calculator c, String line) {
        try {
            System.out.println(line + " = " + c.run(line));
        } catch (IllegalArgumentException e) {
            System.out.println(line + " -> " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        Calculator c = new Calculator();
        show(c, "6 * 7");
        show(c, "6 / 0");
        show(c, "2 ^ 10");
        c.register("^", (a, b) -> Math.pow(a, b));
        show(c, "2 ^ 10");
    }
}
```

**Kết quả:**

```text
6 * 7 = 42.0
6 / 0 -> cannot divide by zero
2 ^ 10 -> unknown operator ^, use one of [+, -, *, /]
2 ^ 10 = 1024.0
```

Thêm phép lũy thừa mà **không sửa một dòng nào** trong `Calculator`. Mỗi dòng của bảng là một tờ giấy dặn việc. Nhiều thư viện, kể cả Spring, dùng đúng kiểu "đăng ký việc" này.

---

## 11. Lộ trình 9 bài Lambda và Stream

![Lộ trình chín bài: ba bài về hàm, ba bài về stream, ba bài về gom kết quả và dùng cho đúng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/01-roadmap.png)

| Bài | Bạn sẽ trả lời được |
| :--- | :--- |
| **1. Lambda** | Dấu `->` nghĩa là gì? |
| [2. Functional interface](./02-functional-interfaces.md) | `Predicate`, `Function`, `Consumer`, `Supplier` khác nhau ra sao? |
| [3. Method reference](./03-method-references.md) | Dấu `::` nghĩa là gì? Sắp xếp theo nhiều tiêu chí thế nào? |
| [4. Stream căn bản](./04-stream-basics.md) | Stream là gì, vì sao "lười"? |
| [5. Thao tác trung gian](./05-intermediate-operations.md) | Lọc, đổi, trải phẳng, sắp xếp, cắt bớt? |
| [6. Thao tác kết thúc](./06-terminal-operations.md) | Lấy kết quả ra bằng cách nào? `reduce` là gì? |
| [7. Collectors](./07-collectors.md) | Gom nhóm, thống kê như `GROUP BY` trong SQL? |
| [8. Optional](./08-optional.md) | Làm sao để bớt `NullPointerException`? |
| [9. Quy tắc thực tế](./09-best-practices.md) | Khi nào dùng stream, khi nào dùng `for`? Stream song song có nhanh hơn không? |

---

## 12. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Tưởng viết lambda là nó chạy | Mới chỉ ghi giấy. Người nhận gọi thì mới chạy |
| 2 | Mở `{ }` mà quên `return` | Không biên dịch được. Bỏ `{ }`, hoặc thêm `return` |
| 3 | `count++` trong lambda | Biến ngoài phải effectively final. Dùng `count()`, `sum()` |
| 4 | Dùng thẳng biến `i` của vòng `for` | `i++` là gán lại. Chép sang biến mới trong thân vòng |
| 5 | `var f = x -> x + 1` | Không đoán được kiểu. Ghi kiểu ra |
| 6 | Đặt tên tham số trùng biến bên ngoài | Cùng một phòng, không được trùng |
| 7 | Lambda dài mười mấy dòng | Khó đọc, khó kiểm thử. Tách thành phương thức có tên |
| 8 | Tưởng `this` trong lambda là chính lambda | Là đối tượng bên ngoài |
| 9 | So sánh bằng phép trừ với số bất kỳ | Có thể tràn số. Dùng `Integer.compare` |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - **Lambda** là một hàm nhỏ không tên, để đưa **việc cần làm** vào hàm khác.
> - Cú pháp: `(tham số) -> thân`. Thân một biểu thức thì không cần `{ }` và `return`.
> - Lambda chỉ gán được cho **functional interface**. Kiểu của nó do **nơi nhận** quyết định.
> - **Tạo** chưa phải là **chạy**. Người nhận gọi phương thức thì nó mới chạy.
> - Biến cục bộ bên ngoài phải **effectively final**, vì lambda giữ một **bản chép**. Đối tượng thì đổi bên trong được, gán lại thì không.
> - `this` trong lambda là đối tượng bên ngoài, khác với lớp vô danh.
> - Dùng ngay: `removeIf`, `replaceAll`, `sort`, `computeIfAbsent`, `merge`.

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 14.1. Dễ: Xóa dần cho gọn

Viết lại từng lambda cho **gọn nhất** có thể. Dòng nào không gọn hơn được thì nói vì sao.

```java
// A
(String s) -> { return s.length(); }
// B
(int a, int b) -> { return a > b; }
// C
() -> { System.out.println("hi"); }
// D
(x) -> { int y = x + 1; return y * y; }
```

<details>
<summary><b>Gợi ý</b></summary>

Thân có một biểu thức thì bỏ được `{ }` và `return`. Mấy tham số thì bỏ được ngoặc tròn?

</details>

<details>
<summary><b>Lời giải</b></summary>

- **A:** `s -> s.length()`
- **B:** `(a, b) -> a > b`. Hai tham số nên giữ ngoặc tròn.
- **C:** `() -> System.out.println("hi")`. Không có tham số thì vẫn phải có `()`.
- **D:** chỉ bỏ được ngoặc tròn: `x -> { int y = x + 1; return y * y; }`. Thân có hai câu lệnh nên phải giữ `{ }` và `return`. Hoặc viết lại thành một biểu thức: `x -> (x + 1) * (x + 1)`.

</details>

### 14.2. Vừa: Dọn dẹp danh bạ

Cho danh sách tên lộn xộn. Chỉ dùng các phương thức của `List` ở mục 6, không dùng vòng `for`: xóa tên rỗng hoặc toàn khoảng trắng, cắt khoảng trắng hai đầu, viết hoa toàn bộ, sắp theo độ dài rồi theo bảng chữ cái, và in mỗi tên một dòng có gạch đầu dòng.

**Kết quả cần in ra:**

```text
- AN
- BAO
- CHI
- LINH
- PHONG
```

<details>
<summary><b>Gợi ý</b></summary>

Khi so sánh, độ dài khác nhau thì trả về kết quả so độ dài, bằng nhau mới so chữ. Dùng toán tử ba ngôi hoặc thân có `{ }`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("  phong ", "", "an", "   ", "Linh", "chi ", "bao"));

        names.removeIf(n -> n.isBlank());
        names.replaceAll(n -> n.trim().toUpperCase());
        names.sort((a, b) -> {
            int byLength = Integer.compare(a.length(), b.length());
            return byLength != 0 ? byLength : a.compareTo(b);
        });
        names.forEach(n -> System.out.println("- " + n));
    }
}
```

Bài 3 sẽ viết lại phép so sánh này thành một dòng dễ đọc hơn nhiều.

</details>

### 14.3. Khó: Công tắc hẹn việc

Viết lớp `Scheduler` có `at(int minute, Runnable task)` để đăng ký việc, và `run(int from, int to)` chạy các việc theo **đúng thứ tự thời gian**. Cùng một phút có thể có nhiều việc, việc đăng ký trước chạy trước. Một việc hỏng không được làm dừng những việc khác.

**Kết quả cần in ra:**

```text
[5] welcome An
[10] failed: no more tea
[30] serve the cake
[30] sing a song
```

<details>
<summary><b>Gợi ý</b></summary>

`TreeMap<Integer, List<Runnable>>` tự xếp theo phút. Dùng `computeIfAbsent` để thêm việc, `subMap` để lấy khoảng thời gian. Nhớ lại [bài TreeMap](../collections/16-tree-map.md).

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;
import java.util.TreeMap;

class Scheduler {
    private final TreeMap<Integer, List<Runnable>> plan = new TreeMap<>();

    void at(int minute, Runnable task) {
        plan.computeIfAbsent(minute, m -> new ArrayList<>()).add(task);
    }

    void run(int from, int to) {
        plan.subMap(from, true, to, true).forEach((minute, tasks) -> tasks.forEach(task -> {
            System.out.print("[" + minute + "] ");
            try {
                task.run();
            } catch (RuntimeException e) {
                System.out.println("failed: " + e.getMessage());
            }
        }));
    }
}

public class Main {
    public static void main(String[] args) {
        Scheduler s = new Scheduler();
        String guest = "An";
        s.at(30, () -> System.out.println("serve the cake"));
        s.at(5, () -> System.out.println("welcome " + guest));
        s.at(10, () -> {
            throw new IllegalStateException("no more tea");
        });
        s.at(30, () -> System.out.println("sing a song"));
        s.at(90, () -> System.out.println("say goodbye"));
        s.run(0, 60);
    }
}
```

Việc ở phút 90 đã ghi giấy nhưng không ai gọi, nên không bao giờ chạy. Đây là bản thu nhỏ của `@Scheduled` trong Spring.

</details>

---

## 15. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Lambda là gì?</summary>

Một hàm nhỏ không tên, viết ngay tại chỗ, dùng để cài đặt một functional interface.

</details>

<details>
<summary><b>Câu 2:</b> Lambda giải quyết vấn đề gì?</summary>

Cho phép truyền hành vi vào hàm khác một cách gọn gàng, thay vì chép code hoặc viết lớp vô danh dài dòng.

</details>

<details>
<summary><b>Câu 3:</b> Functional interface là gì?</summary>

Interface có đúng một phương thức trừu tượng. Lambda chỉ gán được cho loại này.

</details>

<details>
<summary><b>Câu 4:</b> "Truyền hành vi" nghĩa là gì?</summary>

Đưa vào hàm một việc cần làm, không chỉ dữ liệu. Ví dụ đưa điều kiện lọc cho `removeIf`.

</details>

<details>
<summary><b>Câu 5:</b> Java có lambda từ phiên bản nào?</summary>

Từ Java 8, cùng lúc với Stream. Ra mắt năm 2014, đây là thay đổi lớn nhất về cách viết code Java từ sau generics.

</details>

### Cú pháp

<details>
<summary><b>Câu 6:</b> Lambda gồm mấy phần?</summary>

Ba phần: danh sách tham số, mũi tên `->`, và thân. Ví dụ `(a, b) -> a + b`: `(a, b)` là tham số, `a + b` là thân.

</details>

<details>
<summary><b>Câu 7:</b> Khi nào được bỏ ngoặc tròn quanh tham số?</summary>

Khi có đúng một tham số và không ghi kiểu. `x -> x + 1` được, còn `int x -> x + 1` thì sai. Đã ghi kiểu là phải có ngoặc: `(int x) -> x + 1`.

</details>

<details>
<summary><b>Câu 8:</b> Không có tham số thì viết thế nào?</summary>

Vẫn phải có ngoặc rỗng: `() -> 42`. Cặp ngoặc rỗng báo cho Java biết đây là lambda không nhận gì, giống cách khai báo `void run()`.

</details>

<details>
<summary><b>Câu 9:</b> Khi nào bắt buộc phải có <code>return</code>?</summary>

Khi thân nằm trong `{ }` và interface yêu cầu trả về giá trị.

</details>

<details>
<summary><b>Câu 10:</b> <code>(int a, b) -&gt; a + b</code> sai ở đâu?</summary>

Đã ghi kiểu thì phải ghi cho tất cả tham số, không thì bỏ hết.

</details>

### Kiểu và thời điểm chạy

<details>
<summary><b>Câu 11:</b> Kiểu của lambda do đâu quyết định?</summary>

Do nơi nhận: kiểu của biến, của tham số, hoặc kiểu trả về của hàm.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao <code>var f = x -&gt; x + 1</code> không biên dịch được?</summary>

`var` cần vế phải cho biết kiểu, còn lambda cần vế trái cho biết kiểu.

</details>

<details>
<summary><b>Câu 13:</b> Dòng tạo lambda có chạy thân của nó không?</summary>

Không. Thân chỉ chạy khi có người gọi phương thức của interface.

</details>

<details>
<summary><b>Câu 14:</b> Trì hoãn việc chạy có lợi gì?</summary>

Bỏ qua được việc tốn kém khi không cần, ví dụ không dựng lời log khi log đang tắt.

</details>

<details>
<summary><b>Câu 15:</b> Một lambda được gọi ba lần thì thân chạy mấy lần?</summary>

Ba lần. Mỗi lần gọi là một lần chạy. Lambda không nhớ kết quả cũ. Nếu thân tốn kém thì hãy cất kết quả vào một biến.

</details>

### Biến bên ngoài

<details>
<summary><b>Câu 16:</b> Effectively final là gì?</summary>

Biến không ghi `final` nhưng chỉ được gán một lần duy nhất. Mẹo kiểm tra: thử thêm chữ `final` vào trước khai báo, nếu vẫn biên dịch được thì nó là effectively final.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao lambda chỉ dùng được biến effectively final?</summary>

Lambda giữ bản chép của biến. Nếu cho sửa thì hai bản sẽ khác nhau và gây hiểu lầm.

</details>

<details>
<summary><b>Câu 18:</b> Lambda có được <code>add</code> vào một danh sách bên ngoài không?</summary>

Được, vì đó là đổi nội dung đối tượng, không phải gán lại biến.

</details>

<details>
<summary><b>Câu 19:</b> Lambda có sửa được thuộc tính của đối tượng không?</summary>

Được. Luật effectively final chỉ áp dụng cho biến cục bộ và tham số.

</details>

<details>
<summary><b>Câu 20:</b> Muốn dùng biến <code>i</code> của vòng <code>for</code> trong lambda thì làm sao?</summary>

Chép sang một biến mới trong thân vòng lặp: `int copy = i;`.

</details>

<details>
<summary><b>Câu 21:</b> Nên thay <code>count++</code> trong <code>forEach</code> bằng gì?</summary>

Bằng `stream().filter(...).count()`, hoặc vòng `for` thường.

</details>

### Dùng với collection

<details>
<summary><b>Câu 22:</b> <code>removeIf</code> nhận lambda dạng nào?</summary>

Nhận một phần tử, trả về `boolean`. Trả về `true` là xóa. Nghĩa là bạn viết điều kiện của những thứ muốn **bỏ đi**, không phải thứ muốn giữ lại. Rất hay viết ngược.

</details>

<details>
<summary><b>Câu 23:</b> <code>replaceAll</code> khác <code>forEach</code> thế nào?</summary>

`replaceAll` thay từng phần tử bằng kết quả của lambda. `forEach` chỉ duyệt, không thay gì.

</details>

<details>
<summary><b>Câu 24:</b> Lambda đưa cho <code>sort</code> phải trả về gì?</summary>

Số âm nếu phần tử đầu đứng trước, dương nếu đứng sau, 0 nếu ngang nhau.

</details>

<details>
<summary><b>Câu 25:</b> <code>computeIfAbsent(k, f)</code> làm gì?</summary>

Nếu khóa chưa có thì gọi `f` để tạo giá trị và cất vào, rồi trả về giá trị của khóa đó.

</details>

<details>
<summary><b>Câu 26:</b> <code>map.merge(k, 1, (a, b) -&gt; a + b)</code> dùng để làm gì?</summary>

Đếm: chưa có khóa thì đặt là 1, có rồi thì cộng thêm 1. `k` là khóa, `1` là giá trị cho lần đầu, `a` là số đang có, `b` là số 1 vừa đưa vào. Viết gọn hơn: `map.merge(k, 1, Integer::sum)`.

</details>

### So sánh và đào sâu

<details>
<summary><b>Câu 27:</b> <code>this</code> trong lambda là ai? Trong lớp vô danh là ai?</summary>

Trong lambda là đối tượng bên ngoài. Trong lớp vô danh là chính đối tượng vô danh.

</details>

<details>
<summary><b>Câu 28:</b> Khi nào vẫn phải dùng lớp vô danh?</summary>

Khi interface có nhiều phương thức trừu tượng, khi kế thừa lớp trừu tượng, hoặc khi cần thuộc tính riêng.

</details>

<details>
<summary><b>Câu 29:</b> Lambda có sinh ra file <code>Main$1.class</code> không?</summary>

Không. Thân lambda thành một phương thức `private` trong lớp hiện tại, và đối tượng được dựng lúc chạy.

</details>

<details>
<summary><b>Câu 30:</b> Lệnh bytecode nào được dùng khi tạo lambda?</summary>

`invokedynamic`. Lệnh này để JVM tự dựng đối tượng lambda ở lần chạy đầu tiên, nhờ vậy không cần file `.class` riêng cho mỗi lambda.

</details>

---

| [« Phần Exceptions: Quy tắc thực tế](../exceptions/06-best-practices.md) | [Về đầu trang](#bài-1-hàm-không-tên-lambda-expression) | [Bài 2: Functional interface »](./02-functional-interfaces.md) |
| :--- | :---: | ---: |
