# Bài 3: Giới hạn kiểu (Bounded Types)

> **Java Core · Generics · Bài 3/6**
>
> `T` là "kiểu gì cũng được". Nhưng chính vì gì cũng được nên bạn gần như **không làm gì được** với nó: không so sánh, không cộng, không gọi phương thức nào. Bài này dạy cách nói với Java: "kiểu gì cũng được, **miễn là** so sánh được", hay "**miễn là** số". Đó là ý nghĩa của `<T extends Comparable<T>>`, dòng chữ làm nhiều người bỏ cuộc nhất khi học generics. Đọc xong bài này bạn sẽ thấy nó rất hợp lý.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu vì sao `T` trần trụi hầu như không làm được gì
- [x] Dùng `extends` để giới hạn kiểu, kể cả nhiều giới hạn cùng lúc
- [x] Viết `max`, `sort` cho mọi kiểu so sánh được
- [x] Hiểu `<T extends Comparable<? super T>>` dài thêm để làm gì
- [x] Đọc được kiểu tự nhắc tới mình như `Enum<E extends Enum<E>>`
- [x] Biết khi nào chỉ cần đa hình, không cần generics

**Bản đồ bài học:**

```mermaid
mindmap
  root((Giới hạn kiểu))
    Vì sao
      T trần chỉ có Object
      Cần gọi phương thức
    Cú pháp
      T extends Number
      Interface cũng extends
      Nhiều giới hạn nối bằng dấu &
    So sánh
      Comparable
      Comparator
    Trên lớp
      Repository của Entity
    Tự nhắc mình
      Enum
      Builder kế thừa
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tấm biển trước cửa**: "Chỉ nhận đồ ăn". Nhờ tấm biển, người bên trong **yên tâm** bật bếp hâm bất cứ thứ gì được đưa vào.
> 2. Khi dạy, nhấn mạnh hai mặt của giới hạn: người **gọi** bị hạn chế hơn, người **viết** được làm nhiều hơn. Đây là sự đánh đổi.
> 3. Đọc `T extends X` thành "**T, miễn là X**". `<T extends Comparable<T>>` là "T, miễn là so sánh được với T khác".

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2: Phương thức generic](./02-generic-methods.md), [Interface](../oop/08-interface.md) và [Kế thừa](../oop/03-inheritance.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21, kể cả những ví dụ cố tình sai.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [T trần thì làm được gì?](#1-t-trần-thì-làm-được-gì)
2. [Cú pháp](#2-cú-pháp)
3. [So sánh: ứng dụng hay gặp nhất](#3-so-sánh-ứng-dụng-hay-gặp-nhất)
4. [Giới hạn trên lớp](#4-giới-hạn-trên-lớp)
5. [Kiểu tự nhắc tới chính mình](#5-kiểu-tự-nhắc-tới-chính-mình)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: bảng xếp hạng](#8-ví-dụ-tổng-hợp-bảng-xếp-hạng)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Xưởng của cô Tư nhận làm thêm **hộp giữ nhiệt**. Hộp này có nút "hâm nóng" ở đáy.

Tuần đầu, cô vẫn để nhãn "đựng gì cũng được". Khách bỏ vào đó sách, áo, có người bỏ cả cục pin. Thợ của cô không dám bấm nút hâm: lỡ bên trong là cục pin thì sao? Thế là cái nút có đó mà **không ai dám dùng**.

Cô Tư treo thêm một tấm biển: **"Chỉ nhận ĐỒ ĂN"**. Phở được, cháo được, bánh bao được. Sách thì chú bảo vệ trả lại.

Từ đó thợ **bấm nút hâm thoải mái**, chẳng cần mở hộp ra xem. Đã qua được cửa thì chắc chắn là đồ ăn, mà đồ ăn thì hâm được.

Khách bị hạn chế hơn một chút. Đổi lại, xưởng làm được nhiều việc hơn hẳn.

- "Đựng gì cũng được" là **`T`** trần.
- Tấm biển "Chỉ nhận đồ ăn" là **`T extends Food`**.
- Dám bấm nút hâm là **gọi được phương thức của `Food`** trên `T`.
- Trả lại quyển sách là **lỗi biên dịch**.

![Hộp giữ nhiệt không có biển thì không ai dám bấm nút, có biển chỉ nhận đồ ăn thì bấm thoải mái](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Giới hạn trên (upper bound)** | `T extends X`: T phải là X hoặc con của X | Tấm biển "Chỉ nhận đồ ăn" |
| **`Comparable<T>`** | Interface nói "tôi so sánh được với một T khác" | Hai món cùng có số cân |
| **`Comparator<T>`** | Người trọng tài đứng ngoài so sánh hai T | Cái cân |
| **Nhiều giới hạn** | `T extends A & B`: phải thỏa cả hai | "Đồ ăn **và** có hạn sử dụng" |
| **Kiểu tự tham chiếu** | Giới hạn nhắc tới chính `T` | "So được với đồ cùng loại với mình" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3.1 | Hiểu `extends` trong generics, viết được `max` |
| **Lần hai** | 2.2, 2.3, 3.2, 4, 8 | Nhiều giới hạn, giới hạn trên lớp, `Comparator` |
| **Khi ôn phỏng vấn** | 3.3, 5, 6, 7 | Giải thích kiểu tự tham chiếu và các câu khó |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. T trần thì làm được gì?

Viết hàm tìm phần tử lớn nhất, dùng cho mọi kiểu:

```java
import java.util.List;

public class Main {
    static <T> T max(List<T> list) {
        T best = list.get(0);
        for (T item : list) {
            if (item.compareTo(best) > 0) {
                best = item;
            }
        }
        return best;
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: cannot find symbol
            if (item.compareTo(best) > 0) {
                    ^
  symbol:   method compareTo(T)
  location: variable item of type T
  where T is a type-variable:
    T extends Object declared in method <T>max(List<T>)
```

Java từ chối, và nó có lý. `T` có thể là `String`, có thể là `Thread`, có thể là `Object`. Đâu phải thứ gì cũng có `compareTo`. Với `T` trần, chỉ gọi được những gì **mọi** đối tượng đều có: `equals`, `hashCode`, `toString`.

Thêm một lời hứa là xong:

```java
import java.util.List;

public class Main {
    static <T extends Comparable<T>> T max(List<T> list) {       // T, miễn là so sánh được với T
        T best = list.get(0);
        for (T item : list) {
            if (item.compareTo(best) > 0) {
                best = item;
            }
        }
        return best;
    }

    public static void main(String[] args) {
        System.out.println(max(List.of(3, 9, 5)));
        System.out.println(max(List.of("tea", "milk", "water")));
    }
}
```

**Kết quả:**

```text
9
water
```

Và ai không giữ lời hứa thì không qua cửa:

```java
import java.util.List;

class Cat { }

public class Main {
    static <T extends Comparable<T>> T max(List<T> list) {
        return list.get(0);
    }

    public static void main(String[] args) {
        List<Cat> cats = List.of(new Cat(), new Cat());
        max(cats);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:12: error: method max in class Main cannot be applied to given types;
        max(cats);
        ^
  required: List<T>
  found:    List<Cat>
  reason: inference variable T has incompatible bounds
    equality constraints: Cat
    upper bounds: Comparable<T>
  where T is a type-variable:
    T extends Comparable<T> declared in method <T>max(List<T>)
```

Thông báo dài, nhưng chỉ cần đọc phần `reason`: Java suy ra `T` là `Cat`, mà `Cat` **không thỏa giới hạn** `Comparable<Cat>`.

---

## 2. Cú pháp

### 2.1. extends nghĩa là "là một loại của"

```java
import java.util.List;

public class Main {
    static <N extends Number> double average(List<N> numbers) {
        if (numbers.isEmpty()) {
            throw new IllegalArgumentException("no numbers");
        }
        double sum = 0;
        for (N n : numbers) {
            sum += n.doubleValue();                        // gọi được, vì N chắc chắn là Number
        }
        return sum / numbers.size();
    }

    public static void main(String[] args) {
        System.out.println(average(List.of(1, 2, 3, 4)));            // Integer
        System.out.println(average(List.of(1.5, 2.5)));              // Double
        System.out.println(average(List.of(10L, 20L)));              // Long
    }
}
```

**Kết quả:**

```text
2.5
2.0
15.0
```

Hai điều cần nhớ:

- Trong generics, chữ `extends` dùng cho **cả lớp lẫn interface**. `Comparable` là interface mà vẫn viết `extends`, không có `implements`.
- `T extends Number` bao gồm **cả chính `Number`**.

![Không giới hạn thì T là cả cây, extends Number thì T chỉ còn nhánh Number trở xuống](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/03-bound-tree.png)

### 2.2. Nhiều giới hạn

```java
import java.util.List;

interface Priced {
    int price();
}

interface Named {
    String name();
}

record Book(String name, int price) implements Named, Priced { }

record Ticket(String name, int price, String seat) implements Named, Priced { }

public class Main {
    static <T extends Named & Priced> String cheapest(List<T> items) {      // phải thỏa CẢ HAI
        T best = items.get(0);
        for (T item : items) {
            if (item.price() < best.price()) {                              // phương thức của Priced
                best = item;
            }
        }
        return best.name();                                                 // phương thức của Named
    }

    public static void main(String[] args) {
        System.out.println(cheapest(List.of(new Book("Java", 90), new Book("SQL", 70))));
        System.out.println(cheapest(List.of(new Ticket("Movie", 80, "A1"), new Ticket("Show", 200, "B2"))));
    }
}
```

**Kết quả:**

```text
SQL
Movie
```

Nối bằng dấu `&`. Nếu trong đó có một **lớp** thì lớp phải đứng **đầu tiên**, và chỉ được một lớp: `<T extends Animal & Runnable & Named>`. Lý do giống hệt kế thừa: Java chỉ có [đơn kế thừa](../oop/03-inheritance.md).

### 2.3. Không có T super

`<T super Integer>` **không tồn tại**. Biết "T là cha của Integer" thì bên trong hàm vẫn không gọi được gì hơn `Object`, nên Java không cho viết. Chữ `super` chỉ dùng với dấu `?`, học ở [bài 4](./04-wildcards.md).

---

## 3. So sánh: ứng dụng hay gặp nhất

### 3.1. Đọc `Comparable<T>`

`Comparable<T>` là lời hứa "tôi biết tự so sánh với một `T`". Vì vậy `<T extends Comparable<T>>` đọc là: "`T`, miễn là một `T` biết so sánh với một `T` khác".

```java
import java.util.ArrayList;
import java.util.List;

record Version(int major, int minor) implements Comparable<Version> {
    @Override
    public int compareTo(Version other) {
        return major != other.major ? Integer.compare(major, other.major) : Integer.compare(minor, other.minor);
    }
}

public class Main {
    static <T extends Comparable<T>> boolean isSorted(List<T> list) {
        for (int i = 1; i < list.size(); i++) {
            if (list.get(i - 1).compareTo(list.get(i)) > 0) {
                return false;
            }
        }
        return true;
    }

    static <T extends Comparable<T>> T clamp(T value, T low, T high) {       // ép vào trong khoảng
        if (value.compareTo(low) < 0) {
            return low;
        }
        return value.compareTo(high) > 0 ? high : value;
    }

    public static void main(String[] args) {
        System.out.println(isSorted(List.of(new Version(1, 2), new Version(1, 10), new Version(2, 0))));
        System.out.println(isSorted(List.of("b", "a")) + " " + isSorted(new ArrayList<Integer>()));
        System.out.println(clamp(150, 0, 100) + " " + clamp(new Version(0, 9), new Version(1, 0), new Version(3, 0)));
    }
}
```

**Kết quả:**

```text
true
false true
100 Version[major=1, minor=0]
```

Đọc từng dòng kết quả:

- Dòng 1: 1.2, 1.10, 2.0 đúng là tăng dần, vì so số phụ bằng **số** (10 lớn hơn 2). Nếu so bằng chuỗi thì `"10"` lại đứng trước `"2"`.
- Dòng 2: `b` đứng trước `a` nên sai. Danh sách rỗng thì không có cặp nào sai thứ tự, nên được coi là đã sắp xếp.
- Dòng 3: 150 bị ép xuống 100, bản 0.9 bị kéo lên 1.0. Cùng một phương thức `clamp` dùng được cho cả `Integer` lẫn `Version`, vì nó chỉ đòi đúng một thứ là biết so sánh.

### 3.2. Comparator: khi T không tự so được

Không phải lớp nào cũng là `Comparable`, và nhiều khi cần so theo tiêu chí khác. Khi đó đừng giới hạn `T`, mà nhận thêm một **trọng tài**:

```java
import java.util.Comparator;
import java.util.List;

record Cat(String name, double weight) { }

public class Main {
    static <T> T max(List<T> list, Comparator<T> judge) {            // T là gì cũng được
        T best = list.get(0);
        for (T item : list) {
            if (judge.compare(item, best) > 0) {
                best = item;
            }
        }
        return best;
    }

    static <T extends Comparable<T>> T max(List<T> list) {           // bản tiện dụng cho kiểu tự so được
        return max(list, Comparator.naturalOrder());
    }

    public static void main(String[] args) {
        List<Cat> cats = List.of(new Cat("Tom", 4.5), new Cat("Miu", 6.1), new Cat("Kit", 3.0));
        System.out.println(max(cats, Comparator.comparingDouble(Cat::weight)).name());
        System.out.println(max(cats, Comparator.comparing(Cat::name)).name());
        System.out.println(max(List.of(3, 9, 5)));
    }
}
```

**Kết quả:**

```text
Miu
Tom
9
```

JDK cũng làm đúng như vậy: `Collections.max(list)` và `Collections.max(list, comparator)`, `list.sort(null)` và `list.sort(comparator)`.

### 3.3. Vì sao người ta viết `Comparable<? super T>`?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Xem chữ ký thật trong JDK: `<T extends Comparable<? super T>> void sort(List<T> list)`. Phần `? super` thêm vào để làm gì?

```java
import java.util.ArrayList;
import java.util.List;

abstract class Animal implements Comparable<Animal> {        // so sánh được viết ở lớp CHA
    final int age;

    Animal(int age) {
        this.age = age;
    }

    @Override
    public int compareTo(Animal other) {
        return Integer.compare(age, other.age);
    }
}

class Dog extends Animal {
    Dog(int age) {
        super(age);
    }
}

public class Main {
    static <T extends Comparable<T>> T strictMax(List<T> list) {
        return list.get(0);
    }

    static <T extends Comparable<? super T>> T max(List<T> list) {
        T best = list.get(0);
        for (T item : list) {
            if (item.compareTo(best) > 0) {
                best = item;
            }
        }
        return best;
    }

    public static void main(String[] args) {
        List<Dog> dogs = new ArrayList<>(List.of(new Dog(3), new Dog(7), new Dog(5)));
        Dog oldest = max(dogs);
        System.out.println(oldest.age);
        Dog oops = strictMax(dogs);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:42: error: method strictMax in class Main cannot be applied to given types;
        Dog oops = strictMax(dogs);
                   ^
  required: List<T>
  found:    List<Dog>
  reason: inference variable T has incompatible equality constraints Animal,Dog
  where T is a type-variable:
    T extends Comparable<T> declared in method <T>strictMax(List<T>)
```

`Dog` là `Comparable<Animal>`, **không phải** `Comparable<Dog>`. Bản `strictMax` đòi đúng `Comparable<Dog>` nên từ chối, dù rõ ràng hai con chó so tuổi với nhau được.

`Comparable<? super T>` nói rộng hơn: "`T` so được với `T` **hoặc với cha của `T`**". Chó so được với mọi con vật thì đương nhiên so được với chó.

![Việc so sánh viết ở lớp Animal, lớp Dog thừa hưởng nên là Comparable của Animal](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/03-comparable-super.png)

> [!TIP]
> Viết hàm cho thư viện, nhiều người dùng: `<T extends Comparable<? super T>>`. Viết cho dự án của mình: `<T extends Comparable<T>>` là đủ, gặp trường hợp trên thì sửa sau.

---

## 4. Giới hạn trên lớp

Lớp generic cũng giới hạn được. Rất hay gặp trong dự án thật: kho lưu trữ chỉ nhận những thứ **có mã số**.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

interface Entity {
    long id();
}

record User(long id, String name) implements Entity { }

record Order(long id, int total) implements Entity { }

class Store<T extends Entity> {                            // chỉ nhận thứ có id
    private final List<T> items = new ArrayList<>();

    void save(T item) {
        items.removeIf(old -> old.id() == item.id());      // gọi được id() nhờ giới hạn
        items.add(item);
    }

    Optional<T> find(long id) {
        return items.stream().filter(i -> i.id() == id).findFirst();
    }

    int size() {
        return items.size();
    }
}

public class Main {
    public static void main(String[] args) {
        Store<User> users = new Store<>();
        users.save(new User(1, "Mai"));
        users.save(new User(2, "Hung"));
        users.save(new User(1, "Mai Tran"));               // trùng id: thay thế
        System.out.println(users.size() + " " + users.find(1).map(User::name).orElse("nobody"));

        Store<Order> orders = new Store<>();
        orders.save(new Order(10, 500));
        System.out.println(orders.find(10).get().total() + " " + orders.find(99).isPresent());
    }
}
```

**Kết quả:**

```text
2 Mai Tran
500 false
```

`Store<String>` thì không biên dịch được, vì `String` không phải `Entity`. `find` trả về đúng `Optional<User>` hay `Optional<Order>`, gọi `name()` hay `total()` được ngay.

---

## 5. Kiểu tự nhắc tới chính mình

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Enum

Mở mã nguồn JDK sẽ thấy: `public abstract class Enum<E extends Enum<E>>`. Đọc từ từ: "`E`, miễn là một `Enum` **của chính `E`**".

Khi bạn viết `enum Size { S, M, L }`, trình biên dịch tạo ra lớp `Size extends Enum<Size>`. Nhờ vậy `compareTo` của nó nhận đúng `Size`, và `Size.M.compareTo(Color.RED)` không biên dịch được.

```java
import java.util.Arrays;

enum Size { S, M, L }

enum Color { RED, GREEN }

public class Main {
    static <E extends Enum<E>> E next(E value, E[] all) {        // nhận mọi enum, và chỉ enum
        return all[(value.ordinal() + 1) % all.length];
    }

    static <E extends Enum<E>> E parse(Class<E> type, String text) {
        for (E e : type.getEnumConstants()) {
            if (e.name().equalsIgnoreCase(text.strip())) {
                return e;
            }
        }
        throw new IllegalArgumentException(text + " is not one of " + Arrays.toString(type.getEnumConstants()));
    }

    public static void main(String[] args) {
        System.out.println(next(Size.M, Size.values()) + " " + next(Color.GREEN, Color.values()));
        System.out.println(parse(Size.class, " m "));
        try {
            parse(Color.class, "blue");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
L RED
M
blue is not one of [RED, GREEN]
```

### 5.2. Builder kế thừa được

Một ứng dụng khác: lớp cha có các phương thức nối dây (`return this`), mà lớp con gọi xong vẫn muốn nhận về **lớp con**.

```java
abstract class Shape<S extends Shape<S>> {                       // S: chính lớp con
    private String color = "black";

    S color(String color) {
        this.color = color;
        return self();
    }

    String color() {
        return color;
    }

    protected abstract S self();
}

class Circle extends Shape<Circle> {
    private int radius;

    Circle radius(int radius) {
        this.radius = radius;
        return this;
    }

    @Override
    protected Circle self() {
        return this;
    }

    @Override
    public String toString() {
        return color() + " circle, radius " + radius;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Circle().color("red").radius(5));       // color() trả về Circle, gọi tiếp radius() được
    }
}
```

**Kết quả:**

```text
red circle, radius 5
```

Không có `S`, `color("red")` trả về `Shape`, và `.radius(5)` không biên dịch được. Kỹ thuật này hay gặp trong thư viện. Trong dự án thường ngày thì hiếm khi cần, biết đọc là đủ.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Khi nào chỉ cần đa hình?

```java
static <T extends Animal> void feed(T animal) { animal.eat(); }       // generic thừa
static void feed(Animal animal) { animal.eat(); }                     // đủ rồi
```

Hai cách làm được y như nhau. `T` chỉ xuất hiện một lần, không nối gì với gì, nên bỏ. Generics chỉ cần khi phải **nhớ lại kiểu cụ thể**:

```java
static <T extends Animal> T older(T a, T b) { ... }        // đưa hai Dog, nhận về Dog
static Animal older(Animal a, Animal b) { ... }            // đưa hai Dog, nhận về Animal, phải ép kiểu
```

Mẹo kiểm tra nhanh: đếm xem `T` xuất hiện mấy lần sau phần khai báo `<T ...>`. Chỉ một lần thì gần như chắc chắn là thừa.

### 6.2. T extends Number có cộng được bằng dấu + không?

Không. Dấu `+` chỉ dùng cho kiểu nguyên thủy, `String`, và các lớp bọc cụ thể như `Integer`. Với `Number` phải gọi `doubleValue()`, `longValue()`. Vì vậy các hàm tính tổng generic thường trả về `double` hoặc `long`.

### 6.3. Giới hạn và xóa kiểu

Lúc chạy, `T` trần bị thay bằng `Object`, còn `T extends Number` bị thay bằng **`Number`**, tức là giới hạn **đầu tiên**. Chi tiết ở [bài 5](./05-type-erasure.md).

### 6.4. Giới hạn bằng một tham số kiểu khác

Viết được: `<T, S extends T> void copy(List<S> from, List<T> to)`. Đọc là "S, miễn là con của T". Thường thì dùng `?` sẽ gọn hơn, xem [bài 4](./04-wildcards.md).

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Biên dịch được không?

```java
public class Main {
    static <T extends Comparable<T>> int compare(T a, T b) {
        return a.compareTo(b);
    }

    public static void main(String[] args) {
        System.out.println(compare(1, 2) + " " + compare("b", "a"));
        System.out.println(compare(1, 2.0));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:8: error: method compare in class Main cannot be applied to given types;
        System.out.println(compare(1, 2.0));
                           ^
  required: T,T
  found:    int,double
  reason: inference variable T has incompatible bounds
    equality constraints: Integer,Double
    lower bounds: Double,Integer
  where T is a type-variable:
    T extends Comparable<T> declared in method <T>compare(T,T)
```

Dòng đầu ổn. Dòng sau: `Integer` và `Double` có kiểu chung là `Number` (và `Comparable` của "cái gì đó"), nhưng không có kiểu nào **vừa** chứa cả hai **vừa** so sánh được với chính nó. Khác với `pick(1, 2.0)` ở bài trước, giờ có giới hạn nên Java phát hiện được.

### 7.2. Gọi phương thức nào?

```java
class Animal {
    String sound() {
        return "...";
    }
}

class Dog extends Animal {
    @Override
    String sound() {
        return "woof";
    }

    String fetch() {
        return "ball";
    }
}

public class Main {
    static <T extends Animal> T speak(T animal) {
        System.out.print(animal.sound() + " ");
        return animal;
    }

    public static void main(String[] args) {
        System.out.println(speak(new Dog()).fetch());
        Animal a = new Dog();
        System.out.println(speak(a).sound());
    }
}
```

**Kết quả:**

```text
woof ball
woof woof
```

Bên trong `speak`, chỉ gọi được phương thức của `Animal`, nhưng chạy bản của `Dog` nhờ [đa hình](../oop/06-polymorphism.md). Kiểu trả về là `Dog` nên gọi tiếp `fetch()` được. Ở dòng cuối, `T` là `Animal` theo kiểu của **biến**, nên `speak(a).fetch()` sẽ không biên dịch.

### 7.3. Danh sách rỗng

```java
import java.util.Collections;
import java.util.List;
import java.util.NoSuchElementException;

public class Main {
    public static void main(String[] args) {
        System.out.println(Collections.max(List.of("a", "B")));
        try {
            Collections.max(List.<Integer>of());
        } catch (NoSuchElementException e) {
            System.out.println("no maximum in an empty list");
        }
    }
}
```

**Kết quả:**

```text
a
no maximum in an empty list
```

`"a"` lớn hơn `"B"` vì [chữ thường có mã lớn hơn](../strings/02-string-comparison-and-pool.md). Generics bảo đảm **kiểu** đúng, còn danh sách rỗng thì bạn vẫn phải tự nghĩ tới. Hàm của bạn nên trả về `Optional<T>`.

---

## 8. Ví dụ tổng hợp: bảng xếp hạng

Một bảng xếp hạng dùng được cho điểm số nguyên, cho thời gian chạy, hay cho bất cứ thứ gì **so sánh được**. Mỗi người chỉ giữ thành tích tốt nhất.

```java
import java.time.Duration;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;

class Leaderboard<S extends Comparable<S>> {                     // S: điểm, miễn là so sánh được
    record Row<S>(int rank, String player, S score) { }

    private final Map<String, S> best = new HashMap<>();
    private final Comparator<S> betterFirst;

    private Leaderboard(Comparator<S> betterFirst) {
        this.betterFirst = betterFirst;
    }

    static <S extends Comparable<S>> Leaderboard<S> highestWins() {
        return new Leaderboard<>(Comparator.<S>reverseOrder());
    }

    static <S extends Comparable<S>> Leaderboard<S> lowestWins() {
        return new Leaderboard<>(Comparator.<S>naturalOrder());
    }

    boolean submit(String player, S score) {                     // true nếu là kỷ lục mới của người này
        S old = best.get(player);
        if (old != null && betterFirst.compare(old, score) <= 0) {
            return false;
        }
        best.put(player, score);
        return true;
    }

    Optional<S> record() {
        return best.values().stream().min(betterFirst);
    }

    List<Row<S>> top(int n) {
        List<Map.Entry<String, S>> entries = new ArrayList<>(best.entrySet());
        entries.sort(Map.Entry.<String, S>comparingByValue(betterFirst).thenComparing(Map.Entry.comparingByKey()));
        List<Row<S>> rows = new ArrayList<>();
        for (int i = 0; i < Math.min(n, entries.size()); i++) {
            S score = entries.get(i).getValue();
            boolean tie = i > 0 && score.compareTo(rows.get(i - 1).score()) == 0;       // bằng điểm thì đồng hạng
            rows.add(new Row<>(tie ? rows.get(i - 1).rank() : i + 1, entries.get(i).getKey(), score));
        }
        return rows;
    }
}

public class Main {
    public static void main(String[] args) {
        Leaderboard<Integer> quiz = Leaderboard.highestWins();
        quiz.submit("Mai", 80);
        quiz.submit("Hung", 95);
        quiz.submit("Lan", 80);
        System.out.println(quiz.submit("Mai", 70) + " " + quiz.submit("Hung", 99));
        quiz.top(3).forEach(r -> System.out.println(r.rank() + ". " + r.player() + " " + r.score()));

        Leaderboard<Duration> race = Leaderboard.lowestWins();
        race.submit("Mai", Duration.ofSeconds(75));
        race.submit("Hung", Duration.ofSeconds(68));
        System.out.println("race record: " + race.record().map(Duration::toSeconds).orElse(0L) + " s");
    }
}
```

**Kết quả:**

```text
false true
1. Hung 99
2. Lan 80
2. Mai 80
race record: 68 s
```

Lớp này không biết điểm là số nguyên hay thời gian. Nó chỉ cần một điều: **so sánh được**. `Duration` của JDK đã là `Comparable<Duration>` nên dùng được ngay, không phải sửa gì.

Hai chỗ `Comparator.<S>reverseOrder()` phải **ghi rõ** `<S>` như [bài 2, mục 2.2](./02-generic-methods.md#22-khi-phải-ghi-rõ). Bỏ đi thì Java không tự suy ra nổi và báo `cannot infer type arguments`. Gặp lời báo lỗi đó, cách chữa đầu tiên nên thử luôn là ghi rõ kiểu.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Viết `<T implements Comparable<T>>` | Không có cú pháp này. Luôn là `extends` |
| 2 | Viết `<T extends Comparable>` | Raw type, có cảnh báo. Phải `Comparable<T>` |
| 3 | Viết `<T super Dog>` | Không tồn tại. `super` chỉ đi với `?` |
| 4 | Đặt interface trước lớp: `<T extends Named & Animal>` | Lớp phải đứng đầu |
| 5 | Dùng `a > b` với `T` | Chỉ dùng được cho kiểu nguyên thủy. Gọi `compareTo` |
| 6 | Dùng `a + b` với `N extends Number` | Gọi `doubleValue()` |
| 7 | Generic mà `T` chỉ xuất hiện một lần | Dùng luôn kiểu cha: `void feed(Animal a)` |
| 8 | Bắt `T` phải là `Comparable` trong khi nhiều nơi cần tiêu chí khác | Nhận thêm `Comparator<T>` |
| 9 | Giới hạn quá chặt ngay từ đầu | Người dùng bị kẹt. Chỉ đòi đúng thứ mình thật sự gọi |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - `T` trần chỉ gọi được phương thức của `Object`.
> - `T extends X` đọc là "**T, miễn là X**". Dùng `extends` cho cả lớp lẫn interface.
> - Người gọi bị hạn chế hơn, đổi lại người viết gọi được phương thức của `X`.
> - Nhiều giới hạn: `T extends A & B`, lớp đứng đầu.
> - `<T extends Comparable<T>>`: T so sánh được với T. Viết cho thư viện thì `Comparable<? super T>`.
> - Không tự so được thì nhận `Comparator<T>`.
> - Lớp cũng giới hạn được: `Store<T extends Entity>`.
> - `T` chỉ xuất hiện một lần thì đa hình là đủ.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chọn chữ ký

Chọn chữ ký hợp nhất cho mỗi việc:

1. In tên của một con vật bất kỳ.
2. Nhận hai con vật cùng loại, trả về con nặng hơn (vẫn giữ đúng loại).
3. Tính tổng một danh sách số bất kỳ.
4. Tìm phần tử nhỏ nhất của danh sách, phần tử tự so sánh được.
5. Tìm phần tử nhỏ nhất theo tiêu chí người gọi đưa vào.
6. Lớp hàng đợi ưu tiên, phần tử phải tự so sánh được.

<details>
<summary><b>Gợi ý</b></summary>

Hỏi hai câu: có cần nhớ lại kiểu cụ thể không? Bên trong cần gọi phương thức gì trên nó?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `static void printName(Animal a)`. Không cần generic.
2. `static <T extends Animal> T heavier(T a, T b)`
3. `static <N extends Number> double sum(List<N> list)`, hoặc `List<? extends Number>`.
4. `static <T extends Comparable<T>> T min(List<T> list)`
5. `static <T> T min(List<T> list, Comparator<T> order)`
6. `class SortedQueue<E extends Comparable<E>>`

</details>

### 11.2. Vừa: Khoảng giá trị

Viết `record Range<T extends Comparable<T>>(T low, T high)`: tạo mà `low > high` thì ném lỗi, `contains(T)` tính cả hai đầu, `intersect(Range<T>)` trả về `Optional<Range<T>>`. Phải dùng được cho số, chữ và ngày.

**Kết quả cần in ra:**

```text
true false
Optional[Range[low=5, high=10]] Optional.empty
true
z is after a
```

<details>
<summary><b>Gợi ý</b></summary>

Phần giao có đầu dưới là cái **lớn hơn** trong hai đầu dưới, đầu trên là cái **nhỏ hơn** trong hai đầu trên. Nếu đầu dưới lớn hơn đầu trên thì không giao nhau. `LocalDate` là `Comparable<ChronoLocalDate>` chứ không phải `Comparable<LocalDate>`, vậy giới hạn phải viết thế nào?

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.LocalDate;
import java.util.Optional;

record Range<T extends Comparable<? super T>>(T low, T high) {
    Range {
        if (low.compareTo(high) > 0) {
            throw new IllegalArgumentException(low + " is after " + high);
        }
    }

    boolean contains(T value) {
        return low.compareTo(value) <= 0 && value.compareTo(high) <= 0;
    }

    Optional<Range<T>> intersect(Range<T> other) {
        T newLow = low.compareTo(other.low) >= 0 ? low : other.low;
        T newHigh = high.compareTo(other.high) <= 0 ? high : other.high;
        return newLow.compareTo(newHigh) > 0 ? Optional.empty() : Optional.of(new Range<>(newLow, newHigh));
    }
}

public class Main {
    public static void main(String[] args) {
        Range<Integer> a = new Range<>(1, 10);
        System.out.println(a.contains(10) + " " + a.contains(11));
        System.out.println(a.intersect(new Range<>(5, 20)) + " " + a.intersect(new Range<>(11, 20)));

        Range<LocalDate> tet = new Range<>(LocalDate.of(2027, 2, 5), LocalDate.of(2027, 2, 11));
        System.out.println(tet.contains(LocalDate.of(2027, 2, 6)));
        try {
            new Range<>("z", "a");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

`LocalDate` thừa hưởng việc so sánh từ một interface cha, đúng tình huống `Dog` và `Animal` ở mục 3.3. Viết `Comparable<T>` thì `Range<LocalDate>` không biên dịch được.

</details>

### 11.3. Khó: Thống kê

Viết lớp `Stats<N extends Number & Comparable<N>>`: `add(N)`, `min()`, `max()` trả về đúng kiểu `N`, `average()` trả về `double`, `median()` trả về `double`. Chưa có số nào thì `min`, `max` trả về `Optional.empty()`, còn `average`, `median` trả về `OptionalDouble.empty()`.

**Kết quả cần in ra:**

```text
9 4 7.0 7.5
9.0 2.5
Optional.empty OptionalDouble.empty
```

<details>
<summary><b>Gợi ý</b></summary>

Cần `Number` để gọi `doubleValue()`, cần `Comparable` để sắp xếp: đó là lý do có hai giới hạn. Trung vị là số đứng giữa sau khi sắp, số lượng chẵn thì lấy trung bình hai số giữa.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Optional;
import java.util.OptionalDouble;

class Stats<N extends Number & Comparable<N>> {
    private final List<N> values = new ArrayList<>();

    Stats<N> add(N value) {
        values.add(value);
        return this;
    }

    Optional<N> min() {
        return values.isEmpty() ? Optional.empty() : Optional.of(Collections.min(values));
    }

    Optional<N> max() {
        return values.isEmpty() ? Optional.empty() : Optional.of(Collections.max(values));
    }

    OptionalDouble average() {
        return values.stream().mapToDouble(Number::doubleValue).average();
    }

    OptionalDouble median() {
        if (values.isEmpty()) {
            return OptionalDouble.empty();
        }
        List<N> sorted = new ArrayList<>(values);
        Collections.sort(sorted);
        int mid = sorted.size() / 2;
        double high = sorted.get(mid).doubleValue();
        return OptionalDouble.of(sorted.size() % 2 == 1 ? high : (sorted.get(mid - 1).doubleValue() + high) / 2);
    }
}

public class Main {
    public static void main(String[] args) {
        Stats<Integer> scores = new Stats<Integer>().add(7).add(9).add(4).add(8);
        int best = scores.max().orElseThrow();                       // đúng Integer, không phải Number
        System.out.println(best + " " + scores.min().get() + " " + scores.average().getAsDouble()
                + " " + scores.median().getAsDouble());

        Stats<Double> prices = new Stats<Double>().add(1.5).add(9.0).add(2.5);
        System.out.println(prices.max().get() + " " + prices.median().getAsDouble());

        System.out.println(new Stats<Long>().min() + " " + new Stats<Long>().median());
    }
}
```

`Collections.sort(sorted)` trên **bản sao**, để không làm xáo trộn thứ tự người dùng đã thêm vào.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Vì sao với <code>T</code> trần không gọi được <code>compareTo</code>?</summary>

`T` có thể là bất cứ kiểu gì, mà không phải kiểu nào cũng có phương thức đó.

</details>

<details>
<summary><b>Câu 2:</b> <code>T extends Number</code> đọc là gì?</summary>

`T`, miễn là `Number` hoặc lớp con của `Number`. `Integer`, `Double`, `Long`, `BigDecimal` đều được, `String` thì không. Đổi lại, bên trong gọi được `doubleValue()`, `intValue()`.

</details>

<details>
<summary><b>Câu 3:</b> Giới hạn bằng interface thì dùng <code>extends</code> hay <code>implements</code>?</summary>

Luôn dùng `extends`. Trong ngoặc nhọn, `extends` mang nghĩa "thuộc loại", dùng chung cho cả lớp lẫn interface. Viết `implements` ở đó là lỗi cú pháp.

</details>

<details>
<summary><b>Câu 4:</b> <code>T extends Number</code> có nhận chính <code>Number</code> không?</summary>

Có. Chữ `extends` ở đây bao gồm cả chính nó, khác với `class A extends B` ngoài đời thường.

</details>

<details>
<summary><b>Câu 5:</b> Giới hạn làm người gọi và người viết thay đổi thế nào?</summary>

Người gọi bị hạn chế kiểu hơn, người viết gọi được phương thức của kiểu giới hạn.

</details>

<details>
<summary><b>Câu 6:</b> Truyền kiểu không thỏa giới hạn thì sao?</summary>

Lỗi biên dịch. Lời báo có dạng `inference variable T has incompatible bounds`, dòng `upper bounds` là giới hạn cần có, dòng `lower bounds` là kiểu bạn đã truyền.

</details>

### Nhiều giới hạn

<details>
<summary><b>Câu 7:</b> Viết "T vừa là Named vừa là Priced" thế nào?</summary>

`<T extends Named & Priced>`. Dấu `&` nghĩa là phải thỏa cả hai cùng lúc. Bên trong gọi được phương thức của cả hai interface.

</details>

<details>
<summary><b>Câu 8:</b> Trong nhiều giới hạn, lớp đứng ở đâu?</summary>

Đầu tiên, và chỉ được có một lớp. Vì một lớp Java chỉ kế thừa được một lớp cha. Viết interface trước rồi mới tới lớp thì lỗi `interface expected here`.

</details>

<details>
<summary><b>Câu 9:</b> Có viết được <code>&lt;T super Dog&gt;</code> không?</summary>

Không. `super` chỉ dùng với `?`. Biết `T` là cha của `Dog` thì bên trong cũng không gọi thêm được phương thức nào, nên Java không cho viết.

</details>

<details>
<summary><b>Câu 10:</b> Giới hạn bằng một tham số kiểu khác có được không?</summary>

Được, như `<T, S extends T>`. Nghĩa là `S` phải là `T` hoặc con của `T`. Hay gặp khi chép từ danh sách kiểu con sang danh sách kiểu cha.

</details>

### So sánh

<details>
<summary><b>Câu 11:</b> Đọc <code>&lt;T extends Comparable&lt;T&gt;&gt;</code> thành lời.</summary>

`T`, miễn là một `T` biết so sánh với một `T` khác. Nhờ câu này mà gọi được `a.compareTo(b)`, và Java chặn việc so `String` với `Integer`.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao không viết được <code>a &gt; b</code> với <code>T</code>?</summary>

Toán tử `>` chỉ dùng cho kiểu số nguyên thủy. Phải gọi `a.compareTo(b)`.

</details>

<details>
<summary><b>Câu 13:</b> Kiểu không phải <code>Comparable</code> thì tìm max bằng cách nào?</summary>

Nhận thêm một `Comparator<T>`. Ví dụ `max(products, Comparator.comparing(Product::price))`. Cách này còn cho phép so theo nhiều tiêu chí mà không phải sửa lớp.

</details>

<details>
<summary><b>Câu 14:</b> <code>Comparable</code> và <code>Comparator</code> khác nhau thế nào?</summary>

`Comparable` là đối tượng tự so sánh. `Comparator` là một đối tượng khác đứng ra so sánh hai phần tử.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao JDK viết <code>Comparable&lt;? super T&gt;</code>?</summary>

Để nhận cả những lớp mà việc so sánh được viết ở lớp cha. Ví dụ `Dog` thừa hưởng cách so sánh từ `Animal`. Đòi đúng `Comparable<Dog>` thì `Dog` bị loại oan.

</details>

<details>
<summary><b>Câu 16:</b> <code>Dog extends Animal</code>, <code>Animal implements Comparable&lt;Animal&gt;</code>: <code>Dog</code> có phải <code>Comparable&lt;Dog&gt;</code> không?</summary>

Không, nó là `Comparable<Animal>`. Vì vậy gọi `max(dogs)` với `<T extends Comparable<T>>` thì không ra được `Dog`. Đổi thành `Comparable<? super T>` là xong.

</details>

<details>
<summary><b>Câu 17:</b> <code>compare(1, 2.0)</code> với <code>&lt;T extends Comparable&lt;T&gt;&gt;</code> có biên dịch không?</summary>

Không, vì không có kiểu chung nào so sánh được với chính nó.

</details>

### Trên lớp

<details>
<summary><b>Câu 18:</b> <code>class Store&lt;T extends Entity&gt;</code> có lợi gì?</summary>

Bên trong gọi được phương thức của `Entity`, và không ai tạo được kho cho kiểu không có mã số.

</details>

<details>
<summary><b>Câu 19:</b> <code>Store&lt;String&gt;</code> có hợp lệ không khi <code>String</code> không phải <code>Entity</code>?</summary>

Không, lỗi biên dịch. Lỗi hiện ngay ở chỗ khai báo biến, chưa cần gọi phương thức nào.

</details>

<details>
<summary><b>Câu 20:</b> Ví dụ lớp nào cần hai giới hạn <code>Number &amp; Comparable&lt;N&gt;</code>?</summary>

Lớp thống kê vừa cần tính toán vừa cần sắp xếp. Tính trung bình cần `doubleValue()` của `Number`, tìm trung vị cần xếp thứ tự bằng `compareTo`. Riêng `Number` không có `compareTo`.

</details>

### Tự tham chiếu

<details>
<summary><b>Câu 21:</b> <code>Enum&lt;E extends Enum&lt;E&gt;&gt;</code> nghĩa là gì?</summary>

`E` phải là một enum của chính nó, nhờ vậy `compareTo` chỉ nhận đúng loại enum đó.

</details>

<details>
<summary><b>Câu 22:</b> Viết hàm nhận mọi enum và chỉ enum thế nào?</summary>

`<E extends Enum<E>>`. Khi đó bên trong gọi được `name()`, `ordinal()`, và nhận `Class<E>` để lấy mọi giá trị bằng `getEnumConstants()`.

</details>

<details>
<summary><b>Câu 23:</b> Kiểu tự tham chiếu giúp gì cho builder kế thừa?</summary>

Phương thức nối dây ở lớp cha trả về đúng kiểu lớp con. Nếu lớp cha trả về kiểu cha, gọi `name("x")` xong là không gọi tiếp được phương thức riêng của lớp con nữa.

</details>

### Thiết kế

<details>
<summary><b>Câu 24:</b> <code>&lt;T extends Animal&gt; void feed(T a)</code> có cần generic không?</summary>

Không. `void feed(Animal a)` là đủ. Mọi `Dog`, `Cat` đều truyền vào được nhờ đa hình. Generic chỉ có ích khi kiểu cụ thể phải xuất hiện lại ở kết quả hoặc ở tham số khác.

</details>

<details>
<summary><b>Câu 25:</b> Khi nào thì cần <code>&lt;T extends Animal&gt;</code> thay vì <code>Animal</code>?</summary>

Khi phải nhớ lại kiểu cụ thể, ví dụ trả về đúng `T`, hoặc `List<T>`.

</details>

<details>
<summary><b>Câu 26:</b> Cộng hai <code>N extends Number</code> thế nào?</summary>

Đổi sang kiểu nguyên thủy bằng `doubleValue()` hoặc `longValue()`.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao hàm tổng generic thường trả về <code>double</code>?</summary>

Vì không cộng trực tiếp trên `N` được, phải đổi sang một kiểu số cụ thể.

</details>

<details>
<summary><b>Câu 28:</b> Viết <code>&lt;T extends Comparable&gt;</code> có vấn đề gì?</summary>

Đó là raw type, mất kiểm tra kiểu và có cảnh báo. Viết đủ thành `<T extends Comparable<T>>`, hoặc `<T extends Comparable<? super T>>` cho rộng rãi hơn.

</details>

<details>
<summary><b>Câu 29:</b> <code>T extends Number</code> bị xóa kiểu thành gì lúc chạy?</summary>

Thành `Number`, tức là giới hạn đầu tiên. Vì vậy trong file `.class`, phương thức nhận `T` thành nhận `Number`. Không có giới hạn thì thành `Object`.

</details>

<details>
<summary><b>Câu 30:</b> Nên giới hạn chặt tới mức nào?</summary>

Chỉ đòi đúng những gì bên trong thật sự dùng tới. Chỉ gọi `name()` thì đòi `Named` là đủ, đừng đòi `Product`. Giới hạn càng rộng thì càng nhiều nơi dùng lại được.

</details>

---

| [« Bài 2: Phương thức generic](./02-generic-methods.md) | [Về đầu trang](#bài-3-giới-hạn-kiểu-bounded-types) | [Bài 4: Wildcard »](./04-wildcards.md) |
| :--- | :---: | ---: |
