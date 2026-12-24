# Bài 4: Dấu hỏi trong generics (Wildcards)

> **Java Core · Generics · Bài 4/6**
>
> Chó là động vật. Vậy **danh sách chó** có phải là **danh sách động vật** không? Ai cũng trả lời "có", và trình biên dịch trả lời "không". Hiểu được vì sao nó đúng là qua được cửa ải khó nhất của generics. Bài này đi từ câu hỏi đó tới ba dấu hỏi `?`, `? extends`, `? super`, và quy tắc **PECS** giúp bạn chọn đúng mà không cần đoán.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích vì sao `List<Dog>` không phải là `List<Animal>`
- [x] Dùng `? extends T` khi **lấy ra**, `? super T` khi **bỏ vào**
- [x] Nhớ và áp dụng quy tắc PECS
- [x] Phân biệt `List<?>`, `List<Object>` và `List<T>`
- [x] Đọc được những chữ ký như `Comparator<? super T>`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Wildcard))
    Bất biến
      Thùng táo khác thùng trái cây
      Mảng thì cho rồi vỡ
    ? extends T
      Chỉ lấy ra
      Không bỏ vào được
    ? super T
      Bỏ vào được
      Lấy ra chỉ là Object
    PECS
      Producer thì extends
      Consumer thì super
    Dấu ? trần
      Không cần biết kiểu
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **thùng trái cây**. Mọi quy tắc trong bài đều suy ra được bằng cách hỏi: "lỡ bên trong là thùng táo thì sao?".
> 2. Khi dạy, để một thùng ghi "TÁO" lên bàn, nói: "tôi gọi nó là thùng trái cây nhé", rồi giả vờ bỏ quả cam vào. Học sinh sẽ la lên. Đó chính là trình biên dịch.
> 3. Đừng học thuộc PECS trước. Hiểu mục 2 và 3 rồi, PECS chỉ còn là cách gọi tên.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2](./02-generic-methods.md), [Bài 3](./03-bounded-types.md) và [Đa hình](../oop/06-polymorphism.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21, kể cả những ví dụ cố tình sai.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Danh sách chó không phải danh sách động vật](#1-danh-sách-chó-không-phải-danh-sách-động-vật)
2. [? extends: chỉ lấy ra](#2--extends-chỉ-lấy-ra)
3. [? super: chỉ bỏ vào](#3--super-chỉ-bỏ-vào)
4. [PECS: câu thần chú](#4-pecs-câu-thần-chú)
5. [Dấu ? đứng một mình](#5-dấu--đứng-một-mình)
6. [Dùng T hay dùng dấu hỏi?](#6-dùng-t-hay-dùng-dấu-hỏi)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: trại cứu hộ động vật](#9-ví-dụ-tổng-hợp-trại-cứu-hộ-động-vật)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Xưởng cô Tư giao thùng cho vựa trái cây. Có **thùng táo**, **thùng cam**, và **thùng trái cây** (loại nào bỏ chung cũng được).

Một hôm, tài xế chở nhầm một **thùng táo** tới chỗ đang cần **thùng trái cây**. Anh lý luận: *"Táo là trái cây, vậy thùng táo cũng là thùng trái cây chứ gì."* Chủ vựa gật gù, bỏ thêm vào đó vài quả cam. Chiều, tiệm nước ép tới nhận **thùng táo** của họ, ép ra một mẻ nước táo... có vị cam.

Từ đó cô Tư đặt ra quy định:

- *"Đưa thùng táo cho người cần thùng trái cây: **không được**."*
- *"Nhưng người ta chỉ cần **lấy trái cây ra ăn** thôi thì sao?"* Vậy thì thùng nào cũng được, táo hay cam đều ăn được. Miễn là **hứa không bỏ gì vào**. Cô dán tem xanh: **CHỈ LẤY RA**.
- *"Còn người ta có một mớ táo cần **chỗ để bỏ vào**?"* Vậy thùng táo được, thùng trái cây cũng được, thùng "đồ gì cũng đựng" cũng được. Cô dán tem vàng: **CHỈ BỎ VÀO**.

Và sau này:

- Thùng táo không phải thùng trái cây là `List<Apple>` **không phải** `List<Fruit>`.
- Tem xanh là **`? extends Fruit`**.
- Tem vàng là **`? super Apple`**.

![Ba tình huống: đưa nhầm thùng táo bị trộn cam, tem xanh chỉ lấy ra, tem vàng chỉ bỏ vào](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/04-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Bất biến (invariant)** | `List<Dog>` và `List<Animal>` không có quan hệ cha con | Thùng táo không phải thùng trái cây |
| **Wildcard** | Dấu `?`: một kiểu nào đó mà tôi không biết | Cái thùng bị mờ nhãn |
| **`? extends T`** | Kiểu nào đó là `T` hoặc **con** của `T` | Tem xanh: chỉ lấy ra |
| **`? super T`** | Kiểu nào đó là `T` hoặc **cha** của `T` | Tem vàng: chỉ bỏ vào |
| **Producer** | Nguồn cung cấp dữ liệu cho bạn | Thùng để lấy ra |
| **Consumer** | Nơi nhận dữ liệu từ bạn | Thùng để bỏ vào |
| **PECS** | Producer Extends, Consumer Super | Câu thần chú để nhớ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 5 | Hiểu vì sao bị báo lỗi, viết được hàm chỉ đọc |
| **Lần hai** | 3, 4, 9 | Dùng `super`, áp dụng PECS |
| **Khi ôn phỏng vấn** | 6, 7, 8 | Chọn giữa `T` và `?`, đọc chữ ký của JDK |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Danh sách chó không phải danh sách động vật

### 1.1. Trình biên dịch nói không

```java
import java.util.ArrayList;
import java.util.List;

class Animal { }

class Dog extends Animal { }

class Cat extends Animal { }

public class Main {
    public static void main(String[] args) {
        Animal animal = new Dog();                         // bình thường: chó là động vật
        List<Dog> dogs = new ArrayList<>();
        List<Animal> animals = dogs;                       // nhưng cái này thì không
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:14: error: incompatible types: List<Dog> cannot be converted to List<Animal>
        List<Animal> animals = dogs;                       // nhưng cái này thì không
                               ^
```

Giả sử Java **cho phép**, xem chuyện gì xảy ra ở hai dòng tiếp theo:

```java
animals.add(new Cat());          // hợp lệ: animals là danh sách động vật, mèo là động vật
Dog d = dogs.get(0);             // dogs có một con MÈO bên trong
```

`dogs` và `animals` là **cùng một** danh sách. Cho mèo vào qua cửa `animals` thì nó nằm trong `dogs`. Java chặn ngay từ phép gán đầu tiên để chuyện này không bao giờ xảy ra.

![Chó là con của động vật, nhưng danh sách chó và danh sách động vật không có quan hệ cha con](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/04-invariance.png)

Tính chất này gọi là **bất biến** (invariant): `Dog` là con của `Animal`, nhưng `List<Dog>` **không** là con của `List<Animal>`. Hai thứ ngang hàng, không liên quan.

(Đừng nhầm với chiều khác: `ArrayList<Dog>` **vẫn là** con của `List<Dog>`. Phần bên trong `<>` giống hệt nhau thì quan hệ của lớp bên ngoài giữ nguyên.)

### 1.2. Mảng thì cho, rồi vỡ

```java
class Animal { }

class Dog extends Animal { }

class Cat extends Animal { }

public class Main {
    public static void main(String[] args) {
        Animal[] animals = new Dog[2];                     // mảng thì Java cho phép
        try {
            animals[0] = new Cat();                        // biên dịch qua, chạy mới vỡ
        } catch (ArrayStoreException e) {
            System.out.println("too late: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
too late: Cat
```

Mảng có từ ngày đầu của Java, và cách thiết kế này bị nhiều người coi là một sai lầm. Mảng **nhớ** nó chứa kiểu gì lúc chạy nên còn phát hiện được. Generics thì không nhớ ([bài 5](./05-type-erasure.md)), nên phải chặn từ lúc biên dịch.

### 1.3. Nhưng như vậy thì bất tiện

```java
import java.util.List;

public class Main {
    static double sum(List<Number> numbers) {
        double total = 0;
        for (Number n : numbers) {
            total += n.doubleValue();
        }
        return total;
    }

    public static void main(String[] args) {
        List<Integer> scores = List.of(7, 8, 9);
        System.out.println(sum(scores));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:14: error: incompatible types: List<Integer> cannot be converted to List<Number>
        System.out.println(sum(scores));
                               ^
```

Hàm `sum` **chỉ đọc**, không bỏ gì vào, nên đưa `List<Integer>` cho nó hoàn toàn vô hại. Ta cần một cách để hứa với Java: "tôi chỉ lấy ra thôi".

---

## 2. ? extends: chỉ lấy ra

```java
import java.util.List;

public class Main {
    static double sum(List<? extends Number> numbers) {    // danh sách của Number, hoặc con nào đó của Number
        double total = 0;
        for (Number n : numbers) {                         // lấy ra: chắc chắn ít nhất là Number
            total += n.doubleValue();
        }
        return total;
    }

    public static void main(String[] args) {
        System.out.println(sum(List.of(7, 8, 9)));         // List<Integer>
        System.out.println(sum(List.of(1.5, 2.5)));        // List<Double>
        List<Number> mixed = List.of(1, 2.5, 3L);
        System.out.println(sum(mixed));                    // List<Number>
    }
}
```

**Kết quả:**

```text
24.0
4.0
6.5
```

Đọc `List<? extends Number>` là "danh sách của **một kiểu nào đó** thuộc nhà `Number`". Bù lại, không bỏ gì vào được:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> scores = new ArrayList<>();
        List<? extends Number> numbers = scores;
        numbers.add(3.14);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:8: error: incompatible types: double cannot be converted to CAP#1
        numbers.add(3.14);
                    ^
  where CAP#1 is a fresh type-variable:
    CAP#1 extends Number from capture of ? extends Number
```

Vì sao? `numbers` **có thể** là danh sách `Integer`, có thể là `Double`, không ai biết. Bỏ `3.14` vào danh sách `Integer` là hỏng. Kể cả `numbers.add(5)` cũng bị cấm, vì lỡ nó là danh sách `Double`. Thứ duy nhất bỏ vào được là `null`.

> [!NOTE]
> Không `add` được, nhưng `remove`, `clear`, hay sắp xếp bằng `Comparator` thì **vẫn được**. `? extends` không biến danh sách thành bất biến. Nó chỉ ngăn bạn bỏ nhầm kiểu.

---

## 3. ? super: chỉ bỏ vào

Chiều ngược lại. Có một mớ `Integer`, cần **chỗ chứa**:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static void addOneToFive(List<? super Integer> target) {      // danh sách của Integer, hoặc cha nào đó của Integer
        for (int i = 1; i <= 5; i++) {
            target.add(i);                                        // bỏ Integer vào: luôn an toàn
        }
    }

    public static void main(String[] args) {
        List<Integer> integers = new ArrayList<>();
        List<Number> numbers = new ArrayList<>(List.of(0.5));
        List<Object> anything = new ArrayList<>(List.of("start"));

        addOneToFive(integers);
        addOneToFive(numbers);                                    // danh sách số thì chứa Integer được
        addOneToFive(anything);                                   // danh sách mọi thứ thì đương nhiên
        System.out.println(integers + "\n" + numbers + "\n" + anything);
    }
}
```

**Kết quả:**

```text
[1, 2, 3, 4, 5]
[0.5, 1, 2, 3, 4, 5]
[start, 1, 2, 3, 4, 5]
```

`List<? super Integer>` là "danh sách của **một kiểu nào đó** đứng trên `Integer`": `Integer`, `Number`, hay `Object`. Dù là cái nào, bỏ `Integer` vào cũng hợp lệ.

Bù lại, **lấy ra** thì chỉ biết đó là `Object`:

```java
import java.util.List;

public class Main {
    static void read(List<? super Integer> list) {
        Object anything = list.get(0);
        Integer number = list.get(0);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:6: error: incompatible types: CAP#1 cannot be converted to Integer
        Integer number = list.get(0);
                                 ^
  where CAP#1 is a fresh type-variable:
    CAP#1 extends Object super: Integer from capture of ? super Integer
```

Hợp lý: lỡ nó là `List<Object>` đang chứa chữ `"start"` thì sao?

![? extends Number nhận các danh sách ở nhánh dưới, ? super Integer nhận các danh sách ở nhánh trên](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/04-extends-super.png)

---

## 4. PECS: câu thần chú

**P**roducer **E**xtends, **C**onsumer **S**uper. Đứng ở phía **bên trong phương thức** của bạn mà nhìn tham số:

| Tham số đó... | Vai trò | Viết |
| :--- | :--- | :--- |
| **đưa** dữ liệu cho tôi (tôi lấy ra) | Producer | `? extends T` |
| **nhận** dữ liệu từ tôi (tôi bỏ vào) | Consumer | `? super T` |
| vừa lấy ra vừa bỏ vào | Cả hai | `T`, không dùng `?` |

Ví dụ kinh điển có cả hai vai:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static <T> void copy(List<? extends T> from, List<? super T> to) {
        for (T item : from) {                              // from: producer
            to.add(item);                                  // to: consumer
        }
    }

    public static void main(String[] args) {
        List<Integer> integers = List.of(1, 2, 3);
        List<Object> box = new ArrayList<>(List.of("tea"));
        copy(integers, box);                               // từ Integer sang Object
        System.out.println(box);

        List<Number> numbers = new ArrayList<>();
        copy(integers, numbers);
        copy(List.of(0.5, 1.5), numbers);                  // hai nguồn khác kiểu, đổ vào cùng một chỗ
        System.out.println(numbers);
    }
}
```

**Kết quả:**

```text
[tea, 1, 2, 3]
[1, 2, 3, 0.5, 1.5]
```

Viết `<T> void copy(List<T> from, List<T> to)` thì hai bên phải **cùng kiểu y hệt**: đưa biến `integers` (kiểu `List<Integer>`) cùng với `box` hay `numbers` là không biên dịch được.

![Phương thức copy đứng giữa: lấy ra từ from là producer, bỏ vào to là consumer](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/04-pecs.png)

Áp dụng cho interface hàm cũng vậy:

- `Comparator<? super T>`: trọng tài **nhận** hai `T` để so. Consumer. Trọng tài chấm được mọi động vật thì chấm chó cũng được.
- `Function<? super T, ? extends R>`: **nhận** `T` (super), **đưa ra** `R` (extends).
- `Supplier<? extends T>`: chỉ đưa ra.
- `Consumer<? super T>`, `Predicate<? super T>`: chỉ nhận vào.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.function.Predicate;

record Animal(String name, int age) { }

public class Main {
    static <T> List<T> pick(List<? extends T> source, Predicate<? super T> rule, Comparator<? super T> order) {
        List<T> result = new ArrayList<>();
        for (T item : source) {
            if (rule.test(item)) {
                result.add(item);
            }
        }
        result.sort(order);
        return result;
    }

    public static void main(String[] args) {
        Predicate<Object> notNull = o -> o != null;                       // viết cho Object
        Comparator<Animal> byAge = Comparator.comparingInt(Animal::age);
        List<Animal> pets = List.of(new Animal("Tom", 5), new Animal("Rex", 2));
        System.out.println(pick(pets, notNull, byAge));                   // vẫn dùng được cho Animal
    }
}
```

**Kết quả:**

```text
[Animal[name=Rex, age=2], Animal[name=Tom, age=5]]
```

---

## 5. Dấu ? đứng một mình

`List<?>` là "danh sách của một kiểu nào đó, tôi **không cần biết**". Dùng khi công việc không đụng tới kiểu phần tử:

```java
import java.util.Collection;
import java.util.List;
import java.util.Map;

public class Main {
    static String describe(Collection<?> c) {
        return c.isEmpty() ? "nothing" : c.size() + " items, first is " + c.iterator().next();
    }

    static int totalSize(Map<?, ? extends Collection<?>> map) {
        int sum = 0;
        for (Collection<?> c : map.values()) {
            sum += c.size();
        }
        return sum;
    }

    public static void main(String[] args) {
        System.out.println(describe(List.of("tea", "milk")));
        System.out.println(describe(List.of()));
        System.out.println(totalSize(Map.of("a", List.of(1, 2), "b", List.of("x"))));
    }
}
```

**Kết quả:**

```text
2 items, first is tea
nothing
3
```

`?` là viết tắt của `? extends Object`. Lấy ra thì được `Object`, bỏ vào thì không được gì (trừ `null`).

| | Nhận được danh sách nào | Lấy ra được gì | Bỏ vào được gì |
| :--- | :--- | :--- | :--- |
| `List<Object>` | Chỉ đúng `List<Object>` | `Object` | Mọi thứ |
| `List<?>` | Mọi danh sách | `Object` | Không gì cả |
| `List<? extends Animal>` | `Animal` và các con | `Animal` | Không gì cả |
| `List<? super Dog>` | `Dog` và các cha | `Object` | `Dog` và các con của nó |
| `List<Animal>` | Chỉ đúng `List<Animal>` | `Animal` | `Animal` và các con |
| `List` (raw) | Mọi thứ | `Object` | Mọi thứ, **không ai kiểm tra** |

---

## 6. Dùng T hay dùng dấu hỏi?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Hai cách viết sau làm được như nhau:

```java
static double sum(List<? extends Number> list) { ... }
static <N extends Number> double sum(List<N> list) { ... }
```

Quy tắc chọn, gần như luôn đúng:

- Kiểu đó chỉ xuất hiện **một lần** trong chữ ký: dùng **`?`**, ngắn và rõ.
- Kiểu đó **nối** nhiều chỗ với nhau (hai tham số, hay tham số với kết quả): phải dùng **`T`**, vì `?` không có tên để nhắc lại.

```java
static <T> T first(List<T> list) { ... }           // phải có T: kết quả liên quan tới tham số
static void shuffle(List<?> list) { ... }          // không cần tên
```

**Đừng trả về wildcard.** Phương thức trả về `List<? extends Animal>` bắt mọi người gọi phải mang theo dấu `?` đó khắp nơi, và không ai `add` được gì vào. Wildcard dành cho **tham số**, không dành cho kết quả.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Hoán đổi hai phần tử của `List<?>`

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static void swap(List<?> list, int i, int j) {
        swapHelper(list, i, j);                            // Java đặt tên tạm cho dấu ? là T
    }

    private static <T> void swapHelper(List<T> list, int i, int j) {
        T temp = list.get(i);
        list.set(i, list.get(j));
        list.set(j, temp);
    }

    public static void main(String[] args) {
        List<String> words = new ArrayList<>(List.of("a", "b", "c"));
        swap(words, 0, 2);
        System.out.println(words);
    }
}
```

**Kết quả:**

```text
[c, b, a]
```

Viết thẳng `list.set(i, list.get(j))` với `List<?>` thì không biên dịch: Java quên mất rằng thứ vừa lấy ra cũng thuộc đúng danh sách đó. Chuyển qua một phương thức có `T` thì nó nhớ được. Kỹ thuật này gọi là **wildcard capture**, và đó là lý do các lời báo lỗi hay có chữ `CAP#1`.

### 7.2. Đọc chữ ký của Collections.max

```java
public static <T extends Object & Comparable<? super T>> T max(Collection<? extends T> coll)
```

Tách ra từng miếng, bạn đã biết hết rồi:

- `Collection<? extends T>`: ta chỉ lấy ra, producer.
- `Comparable<? super T>`: T so được với T hoặc cha của T ([bài 3, mục 3.3](./03-bounded-types.md#33-vì-sao-người-ta-viết-comparable-super-t)).
- `Object &` đứng đầu: để lúc chạy phương thức vẫn mang kiểu trả về `Object` như trước Java 5, cho code cũ chạy được. Bạn không cần viết phần này.

### 7.3. Kotlin, C# thì sao?

Các ngôn ngữ đó cho khai báo ngay **ở lớp**: "lớp này chỉ đưa ra" (`out T`) hay "chỉ nhận vào" (`in T`). Java chọn khai báo **ở chỗ dùng**. Cùng một ý tưởng, PECS vẫn đúng.

### 7.4. `List<? extends Animal>` có phải là cha của `List<Dog>` không?

Có. Dấu `?` chính là cách khôi phục lại quan hệ cha con đã mất ở mục 1, với cái giá là không bỏ vào được nữa.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Dòng nào sai?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<? extends Number> a = new ArrayList<Integer>();
        List<? super Integer> b = new ArrayList<Number>();
        Number x = a.isEmpty() ? null : a.get(0);
        b.add(5);
        Object y = b.get(0);
        a.add(null);
        b.add(2.5);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:12: error: incompatible types: double cannot be converted to CAP#1
        b.add(2.5);
              ^
  where CAP#1 is a fresh type-variable:
    CAP#1 extends Object super: Integer from capture of ? super Integer
```

Chỉ có dòng cuối. `b` có thể là `List<Integer>`, nên bỏ `2.5` vào là không an toàn. `a.add(null)` thì được, vì `null` thuộc về mọi kiểu.

### 8.2. Xóa trong danh sách "chỉ lấy ra"

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static void clean(List<? extends Number> list) {
        list.removeIf(n -> n.intValue() < 0);
    }

    public static void main(String[] args) {
        List<Integer> data = new ArrayList<>(List.of(3, -1, 4, -5));
        clean(data);
        System.out.println(data);
    }
}
```

**Kết quả:**

```text
[3, 4]
```

`? extends` cấm bỏ vào, **không** cấm xóa. Muốn người khác không sửa được danh sách của mình thì đưa `List.copyOf(...)`.

### 8.3. Danh sách của danh sách

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static int count(List<List<?>> lists) {
        return lists.size();
    }

    static int countAny(List<? extends List<?>> lists) {
        return lists.size();
    }

    public static void main(String[] args) {
        List<List<String>> names = new ArrayList<>();
        names.add(List.of("tea"));
        System.out.println(countAny(names));
        System.out.println(count(names));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:17: error: incompatible types: List<List<String>> cannot be converted to List<List<?>>
        System.out.println(count(names));
                                 ^
```

`List<String>` là con của `List<?>`, nhưng `List<List<String>>` **không** là con của `List<List<?>>`. Vẫn là quy tắc thùng táo, áp dụng ở lớp ngoài. Phải thêm `? extends` ở ngoài như `countAny`.

---

## 9. Ví dụ tổng hợp: trại cứu hộ động vật

Chuyển động vật giữa các khu, chăm sóc, và lập báo cáo. Mỗi phương thức chọn `T`, `extends` hay `super` theo đúng vai trò của tham số.

```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.Comparator;
import java.util.List;
import java.util.function.Consumer;
import java.util.function.Predicate;

abstract class Animal {
    private final String name;
    private int health;

    Animal(String name, int health) {
        this.name = name;
        this.health = health;
    }

    String name() {
        return name;
    }

    int health() {
        return health;
    }

    void heal(int points) {
        health = Math.min(100, health + points);
    }

    @Override
    public String toString() {
        return name + "(" + health + ")";
    }
}

class Dog extends Animal {
    Dog(String name, int health) {
        super(name, health);
    }
}

class Cat extends Animal {
    Cat(String name, int health) {
        super(name, health);
    }
}

final class Shelter {
    private Shelter() { }

    // from: lấy ra VÀ xóa đi, to: bỏ vào. from phải là T vì iterator lấy ra đúng T
    static <T> int move(Collection<T> from, Collection<? super T> to, Predicate<? super T> rule) {
        int moved = 0;
        for (var it = from.iterator(); it.hasNext(); ) {
            T item = it.next();
            if (rule.test(item)) {
                to.add(item);
                it.remove();
                moved++;
            }
        }
        return moved;
    }

    static void careForAll(Collection<? extends Animal> animals, Consumer<? super Animal> care) {
        animals.forEach(care);
    }

    static double averageHealth(Collection<? extends Animal> animals) {              // chỉ đọc
        return animals.stream().mapToInt(Animal::health).average().orElse(0);
    }

    static <T extends Animal> List<T> weakest(Collection<? extends T> animals, int n) {     // trả về đúng loại
        return animals.stream()
                .<T>map(a -> a)                                       // từ "kiểu nào đó" gọi lại đúng tên là T
                .sorted(Comparator.comparingInt(Animal::health))
                .limit(n)
                .toList();
    }
}

public class Main {
    public static void main(String[] args) {
        List<Dog> dogs = new ArrayList<>(List.of(new Dog("Rex", 90), new Dog("Bo", 30), new Dog("Ki", 55)));
        List<Cat> cats = new ArrayList<>(List.of(new Cat("Tom", 20), new Cat("Miu", 95)));
        List<Animal> clinic = new ArrayList<>();                                      // khu y tế nhận mọi loài

        Predicate<Animal> sick = a -> a.health() < 60;                                // một luật cho mọi loài
        System.out.println(Shelter.move(dogs, clinic, sick) + " dogs, "
                + Shelter.move(cats, clinic, sick) + " cats moved");
        System.out.println("clinic " + clinic + ", average " + Shelter.averageHealth(clinic));

        Shelter.careForAll(clinic, a -> a.heal(50));
        System.out.println("after care " + clinic);

        Dog dog = Shelter.weakest(dogs, 1).get(0);                                    // nhận về Dog, không phải Animal
        System.out.println("dogs left " + dogs + ", weakest " + dog.name());
    }
}
```

**Kết quả:**

```text
2 dogs, 1 cats moved
clinic [Bo(30), Ki(55), Tom(20)], average 35.0
after care [Bo(80), Ki(100), Tom(70)]
dogs left [Rex(90)], weakest Rex
```

Phương thức `move` là chỗ đáng suy nghĩ nhất: chó đi từ `List<Dog>` sang `List<Animal>` được, nhờ `to` là `? super T`. Còn `sick` viết cho `Animal` mà áp dụng cho `Dog` lẫn `Cat` được, nhờ `Predicate<? super T>`. Thử chuyển `dogs` sang `cats`: không biên dịch được, đúng như ta muốn.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Truyền `List<Dog>` vào chỗ cần `List<Animal>` | Không biên dịch. Đổi tham số thành `List<? extends Animal>` |
| 2 | `add` vào `List<? extends T>` | Không được. Cần bỏ vào thì `? super T` hoặc `T` |
| 3 | Lấy ra từ `List<? super T>` rồi mong được `T` | Chỉ là `Object` |
| 4 | Dùng `List<Object>` để "nhận mọi danh sách" | Chỉ nhận đúng `List<Object>`. Dùng `List<?>` |
| 5 | Trả về `List<? extends T>` | Người gọi khổ. Trả về `List<T>` |
| 6 | Thêm `?` ở khắp nơi cho "linh hoạt" | Khó đọc. Chỉ cần ở phương thức dùng chung |
| 7 | Tưởng `? extends` là danh sách không sửa được | Vẫn xóa, sắp xếp được. Dùng `List.copyOf` |
| 8 | Ép kiểu `(List<Animal>) (List<?>) dogs` cho qua | Qua được trình biên dịch, rồi mèo lẫn vào chó |
| 9 | Quên `? extends` ở lớp ngoài: `List<List<?>>` | `List<? extends List<?>>` |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - `Dog` là `Animal`, nhưng `List<Dog>` **không phải** `List<Animal>`: nếu cho phép, mèo sẽ lọt vào danh sách chó.
> - **`? extends T`**: lấy ra được `T`, không bỏ vào được.
> - **`? super T`**: bỏ `T` vào được, lấy ra chỉ là `Object`.
> - **PECS**: Producer Extends, Consumer Super. Vừa lấy vừa bỏ thì dùng `T`.
> - `List<?>`: không cần biết kiểu gì. Khác hẳn `List<Object>`.
> - Kiểu xuất hiện một lần thì dùng `?`, nối nhiều chỗ thì dùng `T`.
> - Wildcard dành cho tham số, không dành cho kiểu trả về.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Điền vào chỗ trống

Điền `T`, `? extends T`, `? super T` hoặc `?`:

1. `static <T> void fill(List<____> list, T value)` ghi `value` vào mọi vị trí.
2. `static <T> T last(List<____> list)` trả về phần tử cuối.
3. `static int size(Collection<____> c)`
4. `static <T> void sortBy(List<____> list, Comparator<____> order)`
5. `static <T> void addAll(Collection<____> target, Collection<____> source)`
6. `static <T, R> List<R> map(List<____> list, Function<____, ____> f)` (với `R` thì điền tương tự)

<details>
<summary><b>Gợi ý</b></summary>

Với mỗi tham số, đứng bên trong phương thức và hỏi: tôi lấy ra từ nó, hay bỏ vào nó, hay cả hai?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `? super T`: chỉ bỏ vào.
2. `? extends T`: chỉ lấy ra. (Viết `List<T>` ở đây cũng dùng được y hệt cho hầu hết trường hợp.)
3. `?`
4. `List<T>` vì sắp xếp vừa đọc vừa ghi, `Comparator<? super T>` vì nó nhận vào.
5. `target` là `? super T`, `source` là `? extends T`.
6. `List<? extends T>`, `Function<? super T, ? extends R>`.

</details>

### 12.2. Vừa: Gộp nhiều nguồn

Viết `mergeSorted(a, b, order)`: nhận hai danh sách **đã sắp xếp**, trả về một `List<T>` mới đã sắp xếp, chạy O(n + m). Phải gộp được `List<Integer>` với `List<Double>` thành `List<Number>`.

**Kết quả cần in ra:**

```text
[0.5, 1, 4, 4.5, 5.0, 9, 10.0]
[a, bb, ccc]
```

<details>
<summary><b>Gợi ý</b></summary>

`static <T> List<T> mergeSorted(List<? extends T> a, List<? extends T> b, Comparator<? super T> order)`. Hai con trỏ, mỗi lần lấy phần tử nhỏ hơn. Hết một bên thì đổ phần còn lại của bên kia.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {
    static <T> List<T> mergeSorted(List<? extends T> a, List<? extends T> b, Comparator<? super T> order) {
        List<T> result = new ArrayList<>(a.size() + b.size());
        int i = 0;
        int j = 0;
        while (i < a.size() && j < b.size()) {
            if (order.compare(a.get(i), b.get(j)) <= 0) {         // bằng nhau thì lấy bên a trước
                result.add(a.get(i++));
            } else {
                result.add(b.get(j++));
            }
        }
        result.addAll(a.subList(i, a.size()));
        result.addAll(b.subList(j, b.size()));
        return result;
    }

    public static void main(String[] args) {
        List<Integer> whole = List.of(1, 4, 9);
        List<Double> parts = List.of(0.5, 4.5, 5.0, 10.0);
        List<Number> all = mergeSorted(whole, parts, Comparator.comparingDouble(Number::doubleValue));
        System.out.println(all);

        System.out.println(mergeSorted(List.of("a", "ccc"), List.of("bb"), Comparator.comparingInt(CharSequence::length)));
    }
}
```

Ở lời gọi thứ hai, trọng tài được viết cho `CharSequence` (interface mà `String` cài đặt), vẫn dùng được cho `String` nhờ `? super T`.

</details>

### 12.3. Khó: Bộ phát sự kiện

Viết `Publisher<E>`: `subscribe(...)` nhận một người nghe, `publish(E)` báo cho mọi người nghe theo thứ tự đăng ký, `pipeTo(...)` chuyển mọi sự kiện sang một `Publisher` khác. Người nghe viết cho kiểu **cha** của `E` phải đăng ký được. `Publisher<OrderPaid>` phải nối được vào `Publisher<Event>`.

**Kết quả cần in ra:**

```text
log: order 1 paid
log: Mai joined
  got a UserJoined
log: order 2 paid
revenue 800
```

<details>
<summary><b>Gợi ý</b></summary>

`subscribe(Consumer<? super E> listener)`: người nghe nhận vào, nên là consumer. `pipeTo(Publisher<? super E> target)`: ta bỏ sự kiện vào đó, cũng là consumer.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Consumer;

interface Event {
    String describe();
}

record OrderPaid(int id, int amount) implements Event {
    public String describe() {
        return "order " + id + " paid";
    }
}

record UserJoined(String name) implements Event {
    public String describe() {
        return name + " joined";
    }
}

class Publisher<E> {
    private final List<Consumer<? super E>> listeners = new ArrayList<>();

    void subscribe(Consumer<? super E> listener) {
        listeners.add(listener);
    }

    void publish(E event) {
        for (Consumer<? super E> listener : List.copyOf(listeners)) {      // bản sao: người nghe có đăng ký thêm cũng không sao
            listener.accept(event);
        }
    }

    void pipeTo(Publisher<? super E> target) {
        subscribe(target::publish);
    }
}

public class Main {
    public static void main(String[] args) {
        Publisher<Event> everything = new Publisher<>();
        Publisher<OrderPaid> orders = new Publisher<>();
        Publisher<UserJoined> users = new Publisher<>();
        orders.pipeTo(everything);
        users.pipeTo(everything);

        Consumer<Event> log = e -> System.out.println("log: " + e.describe());
        everything.subscribe(log);

        int[] revenue = {0};
        orders.subscribe(o -> revenue[0] += o.amount());                   // o là OrderPaid, gọi amount() được
        Consumer<Object> counter = o -> System.out.println("  got a " + o.getClass().getSimpleName());
        users.subscribe(counter);                                          // người nghe viết cho Object

        orders.publish(new OrderPaid(1, 500));
        users.publish(new UserJoined("Mai"));
        orders.publish(new OrderPaid(2, 300));
        System.out.println("revenue " + revenue[0]);
    }
}
```

Thử `everything.pipeTo(orders)`: không biên dịch được, vì không phải sự kiện nào cũng là `OrderPaid`. Hệ thống sự kiện của Spring và các thư viện nhắn tin đều theo ý tưởng này.

</details>

---

## 13. Câu hỏi ôn tập

### Bất biến

<details>
<summary><b>Câu 1:</b> <code>List&lt;Dog&gt;</code> có phải là <code>List&lt;Animal&gt;</code> không?</summary>

Không, dù `Dog` là con của `Animal`. Một thùng "chỉ đựng chó" không phải là thùng "đựng mọi con vật", vì thùng thứ hai còn cho bỏ mèo vào.

</details>

<details>
<summary><b>Câu 2:</b> Nếu Java cho phép thì chuyện gì sẽ xảy ra?</summary>

Có thể bỏ một con mèo vào danh sách chó qua biến kiểu `List<Animal>`.

</details>

<details>
<summary><b>Câu 3:</b> <code>ArrayList&lt;Dog&gt;</code> có phải là <code>List&lt;Dog&gt;</code> không?</summary>

Có, vì phần trong `<>` giống nhau và `ArrayList` cài đặt `List`.

</details>

<details>
<summary><b>Câu 4:</b> Tính chất này của generics gọi là gì?</summary>

Bất biến (invariant). Đối lập với nó là hiệp biến (covariant) như mảng: `Dog[]` được coi là một `Animal[]`.

</details>

<details>
<summary><b>Câu 5:</b> Mảng <code>Dog[]</code> gán cho <code>Animal[]</code> được không?</summary>

Được, nhưng bỏ sai kiểu vào thì ném `ArrayStoreException` lúc chạy.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao generics phải chặn từ lúc biên dịch?</summary>

Vì lúc chạy danh sách không còn nhớ nó chứa kiểu gì. Mảng thì nhớ, nên nó tự kiểm tra lúc ghi và ném `ArrayStoreException`. Danh sách không nhớ nên phải chặn sớm hơn.

</details>

### extends

<details>
<summary><b>Câu 7:</b> <code>List&lt;? extends Number&gt;</code> nghĩa là gì?</summary>

Danh sách của một kiểu nào đó là `Number` hoặc con của `Number`.

</details>

<details>
<summary><b>Câu 8:</b> Lấy phần tử ra từ <code>List&lt;? extends Number&gt;</code> thì được kiểu gì?</summary>

`Number`. Dù danh sách thật là `List<Integer>` hay `List<Double>`, phần tử nào cũng chắc chắn là một `Number`.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không <code>add(5)</code> vào <code>List&lt;? extends Number&gt;</code> được?</summary>

Vì danh sách thật có thể là `List<Double>`. Trình biên dịch chỉ biết "một kiểu con nào đó của `Number`", không biết là kiểu nào, nên từ chối mọi thứ.

</details>

<details>
<summary><b>Câu 10:</b> Bỏ được thứ gì vào <code>List&lt;? extends T&gt;</code>?</summary>

Chỉ `null`. Vì `null` gán được cho mọi kiểu tham chiếu. Trên thực tế, cứ coi danh sách này là để đọc.

</details>

<details>
<summary><b>Câu 11:</b> <code>? extends</code> có làm danh sách thành không sửa được không?</summary>

Không. Vẫn xóa và sắp xếp được. `list.clear()`, `list.remove(0)`, `Collections.reverse(list)` đều chạy được, vì chúng không đưa phần tử lạ nào vào. Muốn cấm sửa thật thì dùng `List.copyOf`.

</details>

### super

<details>
<summary><b>Câu 12:</b> <code>List&lt;? super Integer&gt;</code> nhận được những danh sách nào?</summary>

`List<Integer>`, `List<Number>`, `List<Object>`. Tức là `Integer` và mọi kiểu cha của nó, kể cả các interface như `List<Comparable<Integer>>`. `List<Double>` thì không.

</details>

<details>
<summary><b>Câu 13:</b> Bỏ <code>Integer</code> vào <code>List&lt;? super Integer&gt;</code> có an toàn không?</summary>

Có, danh sách nào trong số đó cũng chứa được `Integer`. Thùng "đựng số nguyên", thùng "đựng số", thùng "đựng gì cũng được" đều nhận được số 5.

</details>

<details>
<summary><b>Câu 14:</b> Lấy ra từ <code>List&lt;? super Integer&gt;</code> thì được kiểu gì?</summary>

`Object`. Danh sách thật có thể là `List<Object>` và đang chứa một chuỗi, nên Java chỉ dám hứa điều chắc chắn nhất.

</details>

### PECS

<details>
<summary><b>Câu 15:</b> PECS viết tắt của gì?</summary>

Producer Extends, Consumer Super. Nơi **cho ra** dữ liệu thì `extends`, nơi **nhận vào** dữ liệu thì `super`. Nhìn từ phía cái danh sách, không nhìn từ phía phương thức của bạn.

</details>

<details>
<summary><b>Câu 16:</b> Tham số mà ta chỉ đọc từ đó thì viết thế nào?</summary>

`? extends T`. Danh sách đó là bên cho ra (producer). Ví dụ `double sum(List<? extends Number> list)`.

</details>

<details>
<summary><b>Câu 17:</b> Tham số mà ta chỉ ghi vào đó thì viết thế nào?</summary>

`? super T`. Danh sách đó là bên nhận vào (consumer). Ví dụ `void fill(List<? super Integer> list)`.

</details>

<details>
<summary><b>Câu 18:</b> Vừa đọc vừa ghi thì sao?</summary>

Dùng `T`, không dùng dấu hỏi. Vừa đọc vừa ghi thì cần biết chính xác một kiểu, ví dụ `<T> void swap(List<T> list, int i, int j)`.

</details>

<details>
<summary><b>Câu 19:</b> Chữ ký của hàm <code>copy</code> theo PECS là gì?</summary>

`<T> void copy(List<? extends T> from, List<? super T> to)`.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao <code>Comparator</code> thường viết là <code>Comparator&lt;? super T&gt;</code>?</summary>

Trọng tài nhận `T` vào để so, và trọng tài viết cho lớp cha cũng dùng được.

</details>

<details>
<summary><b>Câu 21:</b> <code>Function</code> theo PECS viết thế nào?</summary>

`Function<? super T, ? extends R>`. Hàm **nhận** `T` nên `super`, và **cho ra** `R` nên `extends`. Đây đúng là chữ ký tham số của `Stream.map`.

</details>

### Dấu hỏi trần

<details>
<summary><b>Câu 22:</b> <code>List&lt;?&gt;</code> và <code>List&lt;Object&gt;</code> khác nhau thế nào?</summary>

`List<?>` nhận mọi danh sách nhưng không bỏ vào được. `List<Object>` chỉ nhận đúng `List<Object>` và bỏ gì vào cũng được.

</details>

<details>
<summary><b>Câu 23:</b> <code>List&lt;?&gt;</code> và <code>List</code> khác nhau thế nào?</summary>

`List<?>` vẫn được kiểm tra kiểu. `List` là raw type, không ai kiểm tra.

</details>

<details>
<summary><b>Câu 24:</b> Khi nào dùng <code>List&lt;?&gt;</code>?</summary>

Khi công việc không phụ thuộc vào kiểu phần tử, như đếm hay xáo trộn.

</details>

### Chọn

<details>
<summary><b>Câu 25:</b> Khi nào dùng <code>T</code>, khi nào dùng <code>?</code>?</summary>

Kiểu cần nhắc lại ở nhiều chỗ thì dùng `T`. Chỉ xuất hiện một lần thì dùng `?`.

</details>

<details>
<summary><b>Câu 26:</b> Có nên trả về <code>List&lt;? extends Animal&gt;</code> không?</summary>

Không nên. Trả về `List<Animal>` hoặc `List<T>`. Người gọi nhận về một danh sách không bỏ thêm gì vào được, và phải viết dấu `?` lan khắp code của họ.

</details>

<details>
<summary><b>Câu 27:</b> Wildcard capture là gì?</summary>

Java gán một tên tạm cho dấu `?`, thường nhờ chuyển qua một phương thức phụ có `T`.

</details>

<details>
<summary><b>Câu 28:</b> <code>List&lt;List&lt;String&gt;&gt;</code> có truyền vào <code>List&lt;List&lt;?&gt;&gt;</code> được không?</summary>

Không. Phải là `List<? extends List<?>>`. Tính bất biến áp dụng ở mọi tầng: `List<String>` và `List<?>` là hai kiểu khác nhau, nên danh sách của chúng cũng khác nhau.

</details>

<details>
<summary><b>Câu 29:</b> <code>List&lt;? extends Animal&gt;</code> có phải là cha của <code>List&lt;Dog&gt;</code> không?</summary>

Có. Nhờ vậy một phương thức nhận `List<? extends Animal>` dùng được với `List<Dog>`, `List<Cat>` lẫn `List<Animal>`.

</details>

<details>
<summary><b>Câu 30:</b> Ép kiểu <code>(List&lt;Animal&gt;) (List&lt;?&gt;) dogs</code> có an toàn không?</summary>

Không. Nó chỉ bịt miệng trình biên dịch. Bỏ một con mèo vào qua biến mới thì danh sách `dogs` bị bẩn, và lỗi nổ ở chỗ lấy con chó ra. Nếu chỉ cần đọc thì đổi tham số thành `List<? extends Animal>`.

</details>

---

| [« Bài 3: Giới hạn kiểu](./03-bounded-types.md) | [Về đầu trang](#bài-4-dấu-hỏi-trong-generics-wildcards) | [Bài 5: Xóa kiểu »](./05-type-erasure.md) |
| :--- | :---: | ---: |
