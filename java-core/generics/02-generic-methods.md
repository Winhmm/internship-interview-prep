# Bài 2: Phương thức generic (Generic Methods)

> **Java Core · Generics · Bài 2/6**
>
> `public static <T> List<T> asList(T... a)`: lần đầu nhìn thấy `<T> List<T>`, ai cũng hỏi "sao viết hai lần?". Đó là **phương thức generic**: bản thân phương thức có chỗ trống riêng, không cần cả lớp phải generic. Đây là thứ bạn sẽ dùng nhiều nhất khi viết hàm tiện ích, và cũng là chìa khóa để đọc hiểu chữ ký của các hàm trong JDK.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu vì sao có `<T>` đứng trước kiểu trả về
- [x] Phân biệt `T` của lớp với `T` của phương thức
- [x] Hiểu Java tự suy ra `T` thế nào, và khi nào phải ghi rõ
- [x] Viết hàm nhận lambda như `map`, `filter`, `groupBy`
- [x] Biết khi nào phương thức **không** cần generic

**Bản đồ bài học:**

```mermaid
mindmap
  root((Phương thức generic))
    Cú pháp
      Khai báo trước kiểu trả về
      Dùng trong tham số
      Dùng trong kết quả
    Suy luận kiểu
      Nhìn đối số
      Nhìn bên trái
      Ghi rõ khi cần
    T của ai
      T của lớp
      T của phương thức
      static phải tự khai báo
    Với lambda
      Function từ T sang R
      Tự viết map và filter
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **máy gói quà**: đưa cái gì vào, ra đúng cái đó có thêm nơ. Máy không cần biết trước bạn sẽ đưa gì.
> 2. Khi dạy, đọc chữ ký thành câu: `<T> T firstOf(List<T> list)` là "với kiểu T nào đó, đưa vào danh sách T, nhận về một T". Bắt học sinh đọc to mười chữ ký, không cần viết.
> 3. Bí mật để khỏi lẫn: `<T>` đứng **trước kiểu trả về** là **khai báo**. Mọi chữ `T` còn lại là **dùng**.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Lớp generic](./01-generic-classes.md) và [Lambda](../lambda-and-streams/01-lambda-expressions.md) cho mục 4.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21, kể cả những ví dụ cố tình sai.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao cần và cách viết](#1-vì-sao-cần-và-cách-viết)
2. [Java đoán T bằng cách nào?](#2-java-đoán-t-bằng-cách-nào)
3. [T của ai?](#3-t-của-ai)
4. [Kết hợp với lambda](#4-kết-hợp-với-lambda)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [So sánh ba cách viết một hàm](#6-so-sánh-ba-cách-viết-một-hàm)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: hộp dụng cụ cho danh sách](#8-ví-dụ-tổng-hợp-hộp-dụng-cụ-cho-danh-sách)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Xưởng hộp của cô Tư mua thêm một **cái máy gói quà**. Đặt lên băng chuyền một quyển sách, đầu kia ra **quyển sách** có thắt nơ. Đặt con gấu bông, ra **con gấu bông** có thắt nơ.

Người bán máy cam đoan một câu, và cô Tư thích nhất câu này: *"Cô đưa **cái gì** vào thì nhận lại **đúng cái đó**."* Không có chuyện đưa sách vào mà nhận về "một món đồ nào đó, tự mở ra coi".

Cô Tư từng có cái máy cũ, cũng gói được mọi thứ, nhưng đầu ra dán tem **"HÀNG HÓA"** cho tất cả. Quyển sách vào, "hàng hóa" ra. Muốn biết là sách thì phải bóc ra xem.

Điều hay nữa: máy gói quà là của chung, để ngoài sân. Ai trong xóm cũng dùng được, **không cần phải là chủ xưởng**. Còn cái hộp thì phải đặt làm riêng, đặt xong mới có.

- Máy gói quà là **phương thức generic**: `<T> T wrap(T gift)`.
- Câu cam đoan "đưa gì ra nấy" là chữ `T` xuất hiện ở **cả đầu vào lẫn đầu ra**.
- Máy cũ dán tem "HÀNG HÓA" là phương thức nhận và trả về **`Object`**.
- "Không cần là chủ xưởng" là phương thức **`static`**, nằm trong một lớp bình thường.

![Máy gói quà đưa sách ra sách, đưa gấu ra gấu, còn máy cũ thì mọi thứ thành hàng hóa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Phương thức generic** | Phương thức có tham số kiểu của riêng nó | Máy gói quà |
| **Suy luận kiểu (type inference)** | Java tự đoán `T` từ thứ bạn đưa vào | Máy nhìn là biết đây là sách |
| **Chữ ký (signature)** | Dòng khai báo của phương thức | Tờ hướng dẫn dán trên máy |
| **Type witness** | Tự ghi rõ `T`: `Main.<String>empty()` | Dán giấy "đây là sách" lên máy |
| **Che khuất (shadowing)** | `T` của phương thức trùng tên và che mất `T` của lớp | Hai người cùng tên trong một phòng |
| **Varargs** | Tham số nhận nhiều giá trị: `T... items` | Băng chuyền nhận cả chồng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3.1 | Đọc và viết được phương thức generic |
| **Lần hai** | 2.2, 3.2, 4, 8 | Ghi rõ kiểu khi cần, viết hàm nhận lambda |
| **Khi ôn phỏng vấn** | 5, 6, 7 | Trả lời về varargs, suy luận kiểu và các bẫy |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao cần và cách viết

### 1.1. Đưa gì ra nấy

```java
import java.util.List;

public class Main {
    static Object firstOld(List list) {                    // máy cũ: ra "hàng hóa"
        return list.get(0);
    }

    static <T> T first(List<T> list) {                     // máy mới: danh sách T thì ra T
        return list.get(0);
    }

    public static void main(String[] args) {
        List<String> names = List.of("Mai", "Hung");
        String a = (String) firstOld(names);               // phải tự ép kiểu
        String b = first(names);                           // Java biết chắc là String
        int c = first(List.of(10, 20));                    // và ở đây là Integer
        System.out.println(a + " " + b + " " + c);
    }
}
```

**Kết quả:**

```text
Mai Mai 10
```

Lớp `Main` không hề generic. Chỉ riêng phương thức `first` có chỗ trống của nó.

### 1.2. Mổ xẻ chữ ký

![Mổ xẻ chữ ký của phương thức first: một chỗ khai báo T và hai chỗ dùng T](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/02-anatomy.png)

Đọc `static <T> T first(List<T> list)` thành lời: "với kiểu `T` **nào đó**, cho tôi một danh sách `T`, tôi trả về một `T`".

- `<T>` đầu tiên: **khai báo**. Báo cho Java biết `T` là chỗ trống, không phải tên một lớp có thật.
- `T` thứ hai: kiểu trả về.
- `List<T>`: kiểu của tham số.

Quên phần khai báo thì Java đi tìm một lớp tên là `T`, và không thấy:

```java
import java.util.List;

public class Main {
    static T first(List<T> list) {
        return list.get(0);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:4: error: cannot find symbol
    static T first(List<T> list) {
                        ^
  symbol:   class T
  location: class Main
Main.java:4: error: cannot find symbol
    static T first(List<T> list) {
           ^
  symbol:   class T
  location: class Main
```

### 1.3. Vài ví dụ để quen mắt

Ba phương thức dưới đây cho thấy ba tình huống: không trả về gì, trả về danh sách `T`, và hai tham số cùng dính tới một `T`. Với mỗi cái, hãy thử đọc chữ ký thành lời trước khi xem thân hàm:

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class Main {
    static <T> void swap(T[] array, int i, int j) {              // không trả về gì
        T temp = array[i];
        array[i] = array[j];
        array[j] = temp;
    }

    static <T> List<T> repeat(T value, int times) {              // trả về danh sách T
        List<T> result = new ArrayList<>();
        for (int i = 0; i < times; i++) {
            result.add(value);
        }
        return result;
    }

    static <T> int count(List<T> list, T target) {               // hai tham số cùng dính tới T
        int count = 0;
        for (T item : list) {
            if (item.equals(target)) {
                count++;
            }
        }
        return count;
    }

    public static void main(String[] args) {
        String[] words = {"a", "b", "c"};
        swap(words, 0, 2);
        System.out.println(Arrays.toString(words));
        System.out.println(repeat("ha", 3) + " " + repeat(7, 2));
        System.out.println(count(List.of(1, 2, 1, 1), 1));
    }
}
```

**Kết quả:**

```text
[c, b, a]
[ha, ha, ha] [7, 7]
3
```

---

## 2. Java đoán T bằng cách nào?

### 2.1. Nhìn đối số, rồi nhìn bên trái

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static <T> T same(T value) {
        return value;
    }

    static <T> List<T> emptyList() {                       // không có đối số nào để nhìn
        return new ArrayList<>();
    }

    public static void main(String[] args) {
        String s = same("tea");                            // đối số là String, vậy T là String
        List<Integer> numbers = emptyList();               // nhìn bên trái: T là Integer
        numbers.add(5);
        System.out.println(s.length() + numbers.get(0));
    }
}
```

**Kết quả:**

```text
8
```

Bạn hầu như không bao giờ phải nói `T` là gì. Java nhìn **đối số** trước, chưa đủ thì nhìn **chỗ nhận kết quả**.

Hai đối số khác kiểu thì sao? Java tìm kiểu **chung gần nhất**:

```java
import java.util.List;

public class Main {
    static <T> T pick(boolean firstOne, T a, T b) {
        return firstOne ? a : b;
    }

    public static void main(String[] args) {
        Number n = pick(true, 1, 2.5);                     // Integer và Double: cùng là Number
        System.out.println(n);
        Object o = pick(false, "tea", 42);                 // String và Integer: chung nhau rất ít
        System.out.println(o);
        List<Number> list = List.of(1, 2.5, 3L);
        System.out.println(list);
    }
}
```

**Kết quả:**

```text
1
42
[1, 2.5, 3]
```

Điều này thường gây ngạc nhiên: `pick("tea", 42)` **không báo lỗi**. Một chữ `T` dùng cho hai tham số không ép được hai bên phải cùng kiểu, nó chỉ ép có một kiểu chung.

### 2.2. Khi phải ghi rõ

```java
import java.util.Collections;
import java.util.List;

public class Main {
    static int total(List<Integer> list) {
        int sum = 0;
        for (int n : list) {
            sum += n;
        }
        return sum;
    }

    public static void main(String[] args) {
        System.out.println(total(Collections.emptyList()));                  // Java đoán được từ tham số của total

        var names = Collections.<String>emptyList();                         // var không cho gợi ý: phải ghi rõ
        System.out.println(names.size());

        System.out.println(List.<Object>of("tea", 42).size());
    }
}
```

**Kết quả:**

```text
0
0
2
```

Cú pháp là `TênLớp.<Kiểu>phươngThức()`, dấu `<>` đứng **sau dấu chấm**. Cần tới nó chủ yếu trong hai trường hợp: dùng với `var`, và ở giữa một chuỗi gọi nối nhau dài.

---

## 3. T của ai?

### 3.1. T của lớp và T của phương thức

```java
import java.util.function.Function;

class Box<T> {                                             // T của LỚP: cố định khi tạo hộp
    private final T item;

    Box(T item) {
        this.item = item;
    }

    T get() {                                              // KHÔNG phải phương thức generic, chỉ dùng T của lớp
        return item;
    }

    <R> Box<R> map(Function<T, R> converter) {             // R của PHƯƠNG THỨC: mỗi lần gọi một khác
        return new Box<>(converter.apply(item));
    }

    static <E> Box<E> of(E item) {                         // static: không thấy T của lớp, phải tự khai báo
        return new Box<>(item);
    }
}

public class Main {
    public static void main(String[] args) {
        Box<String> word = Box.of("coffee");
        Box<Integer> length = word.map(String::length);
        Box<Boolean> isLong = length.map(n -> n > 5);
        System.out.println(word.get() + " " + length.get() + " " + isLong.get());
    }
}
```

**Kết quả:**

```text
coffee 6 true
```

| | Khai báo ở | Điền khi nào | Đổi được giữa các lần gọi không |
| :--- | :--- | :--- | :--- |
| `T` của lớp | `class Box<T>` | Lúc `new Box<String>()` | Không |
| `R` của phương thức | `<R> Box<R> map(...)` | Mỗi lần gọi | Có |

![T của lớp gắn với cả cái hộp, R của phương thức chỉ sống trong một lần gọi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/02-class-vs-method.png)

Phương thức `static` không gắn với cái hộp nào nên không có `T` của lớp để dùng ([bài 1, mục 5.1](./01-generic-classes.md#51-biến-static-không-dùng-được-t)). Muốn generic thì phải tự khai báo. `List.of`, `Optional.of`, `Map.entry` đều như vậy.

### 3.2. Cái bẫy trùng tên

```java
class Box<T> {
    private T item;

    <T> void put(T item) {                                 // thừa <T>: tạo ra một T MỚI, che mất T của lớp
        this.item = item;
    }
}

public class Main {
}
```

**Lỗi biên dịch:**

```text
Main.java:5: error: incompatible types: T#1 cannot be converted to T#2
        this.item = item;
                    ^
  where T#1,T#2 are type-variables:
    T#1 extends Object declared in method <T#1>put(T#1)
    T#2 extends Object declared in class Box
```

Lời báo lỗi trông vô lý: "T không đổi được thành T". Lý do: có **hai** chữ `T` khác nhau. Trong lớp generic, phương thức dùng `T` của lớp thì **đừng** viết `<T>` nữa. Cần chỗ trống riêng thì đặt tên khác, như `R` hay `E`.

---

## 4. Kết hợp với lambda

Phương thức generic phát huy hết sức mạnh khi nhận vào một hàm. Tự viết lại ba thao tác quen thuộc của Stream:

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.function.Function;
import java.util.function.Predicate;

public class Main {
    static <T, R> List<R> map(List<T> list, Function<T, R> converter) {         // T vào, R ra
        List<R> result = new ArrayList<>();
        for (T item : list) {
            result.add(converter.apply(item));
        }
        return result;
    }

    static <T> List<T> filter(List<T> list, Predicate<T> condition) {           // vào ra cùng kiểu
        List<T> result = new ArrayList<>();
        for (T item : list) {
            if (condition.test(item)) {
                result.add(item);
            }
        }
        return result;
    }

    static <T, K> Map<K, List<T>> groupBy(List<T> list, Function<T, K> keyOf) {
        Map<K, List<T>> groups = new HashMap<>();
        for (T item : list) {
            groups.computeIfAbsent(keyOf.apply(item), k -> new ArrayList<>()).add(item);
        }
        return groups;
    }

    public static void main(String[] args) {
        List<String> drinks = List.of("tea", "milk", "cola", "coffee");
        List<Integer> lengths = map(drinks, String::length);
        System.out.println(lengths);
        System.out.println(filter(drinks, d -> d.startsWith("c")));
        System.out.println(new TreeMap<>(groupBy(drinks, String::length)));
    }
}
```

**Kết quả:**

```text
[3, 4, 4, 6]
[cola, coffee]
{3=[tea], 4=[milk, cola], 6=[coffee]}
```

Đọc chữ ký `<T, R> List<R> map(List<T> list, Function<T, R> converter)`: "cho tôi danh sách `T`, và cách biến một `T` thành một `R`, tôi trả bạn danh sách `R`". Chỉ cần đọc chữ ký là đoán được hàm làm gì. Đó là điểm rất đẹp của generics.

Trong thư viện thật, tham số thường viết `Function<? super T, ? extends R>` để linh hoạt hơn. Dấu `?` đó học ở [bài 4](./04-wildcards.md).

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Khi nào không cần generic?

```java
static <T> void printAll(List<T> list) {                   // T chỉ xuất hiện MỘT lần
    for (T item : list) {
        System.out.println(item);
    }
}
```

`T` ở đây không nối cái gì với cái gì. Viết `static void printAll(List<?> list)` là đủ và rõ hơn. Quy tắc dễ nhớ:

> **Tham số kiểu phải xuất hiện ít nhất hai lần** (không tính chỗ khai báo): hai tham số, hoặc một tham số và kiểu trả về. Chỉ một lần thì thường là thừa.

### 5.2. Varargs và generics

`List.of(1, 2, 3)` hay `Arrays.asList(...)` dùng tham số `T...`. Tự viết thì trình biên dịch nhắc:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static <T> List<T> join(List<T>... lists) {
        List<T> result = new ArrayList<>();
        for (List<T> list : lists) {
            result.addAll(list);
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(join(List.of(1, 2), List.of(3)));
    }
}
```

```console
$ javac -Xlint:unchecked Main.java
Main.java:5: warning: [unchecked] Possible heap pollution from parameterized vararg type List<T>
    static <T> List<T> join(List<T>... lists) {
                                       ^
  where T is a type-variable:
    T extends Object declared in method <T>join(List<T>...)
Main.java:14: warning: [unchecked] unchecked generic array creation for varargs parameter of type List<Integer>[]
        System.out.println(join(List.of(1, 2), List.of(3)));
                               ^
2 warnings
$ java Main
[1, 2, 3]
```

`T...` thật ra là một **mảng**, mà mảng và generics không hợp nhau (lý do ở [bài 5](./05-type-erasure.md)). Nếu phương thức chỉ **đọc** từ mảng đó, không ghi vào và không đưa nó ra ngoài, thì thêm **`@SafeVarargs`** để cam đoan là an toàn. Chú thích này chỉ đặt được lên phương thức `static`, `final`, `private` hoặc constructor, tức là những thứ không bị ghi đè.

### 5.3. Arrays.asList với mảng int

```java
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        int[] raw = {1, 2, 3};
        Integer[] boxed = {1, 2, 3};
        System.out.println(Arrays.asList(raw).size());
        System.out.println(Arrays.asList(boxed).size());

        List<Integer> good = Arrays.stream(raw).boxed().toList();
        System.out.println(good);
    }
}
```

**Kết quả:**

```text
1
3
[1, 2, 3]
```

`T` không thể là `int`, nên Java hiểu `T` là **`int[]`**: một danh sách có đúng một phần tử, chính là cái mảng.

### 5.4. Interface có một phương thức generic thì viết lambda được không?

Không. Lambda không có chỗ để khai báo `<T>`. Nếu cần thì để `T` ở **interface** (`interface Converter<T, R>`), như `Function` đã làm.

---

## 6. So sánh ba cách viết một hàm

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Cách viết | Đọc là | Mất gì |
| :--- | :--- | :--- |
| `Object first(List list)` | Nhận gì cũng được, trả về "thứ gì đó" | Phải ép kiểu, không ai kiểm tra |
| `<T> T first(List<T> list)` | Nhận danh sách gì, trả về đúng thứ đó | Không mất gì |
| `String first(List<String> list)` | Chỉ nhận danh sách chuỗi | Phải viết lại cho mỗi kiểu |

Bắt đầu từ cách thứ ba (cụ thể) là ổn nhất. Khi thật sự có **kiểu thứ hai** cần dùng cùng logic, hãy đổi sang cách thứ hai. Đừng viết generic "phòng khi cần".

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Có biên dịch được không?

```java
import java.util.List;

public class Main {
    static <T> boolean contains(List<T> list, T target) {
        return list.contains(target);
    }

    public static void main(String[] args) {
        List<Integer> numbers = List.of(1, 2, 3);
        System.out.println(contains(numbers, 2));
        System.out.println(contains(List.of(1, 2, 3), "2"));
    }
}
```

**Kết quả:**

```text
true
false
```

Cả hai đều biên dịch được. Ở dòng sau, `List.of(1, 2, 3)` viết ngay tại chỗ nên Java đoán `T` là một kiểu chung của `Integer` và `String`. Nếu truyền biến `numbers` cùng với `"2"` thì mới báo lỗi, vì kiểu của `numbers` đã chốt là `List<Integer>`.

### 7.2. Chọn bản nào?

```java
public class Main {
    static <T> String show(T value) {
        return "generic";
    }

    static String show(String value) {
        return "string";
    }

    public static void main(String[] args) {
        System.out.println(show("tea") + " " + show(42));
        System.out.println(Main.<String>show("tea"));
    }
}
```

**Kết quả:**

```text
string generic
string
```

Hai bản cùng khớp thì Java chọn bản **cụ thể hơn**. Dòng cuối ghi rõ `<String>`, mà bản thứ hai vẫn nhận được: Java **bỏ qua** đối số kiểu thừa khi phương thức không generic. Bản cụ thể vẫn thắng.

### 7.3. null

```java
public class Main {
    static <T> T orElse(T value, T fallback) {
        return value != null ? value : fallback;
    }

    public static void main(String[] args) {
        String name = null;
        System.out.println(orElse(name, "guest").toUpperCase());
        System.out.println(orElse(5, 9) + 1);
    }
}
```

**Kết quả:**

```text
GUEST
6
```

`T` là `String` ở dòng đầu, `Integer` ở dòng sau. Không có ép kiểu nào.

---

## 8. Ví dụ tổng hợp: hộp dụng cụ cho danh sách

Những hàm nhỏ mà dự án nào cũng cần: chia trang, ghép đôi, tách hai nhóm, tìm cái lớn nhất theo một tiêu chí. Viết một lần, dùng cho mọi kiểu.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.function.BiFunction;
import java.util.function.Predicate;
import java.util.function.ToIntFunction;

final class Lists {
    private Lists() { }

    record Split<T>(List<T> yes, List<T> no) { }

    static <T> List<List<T>> chunk(List<T> list, int size) {                  // chia thành từng nhóm size phần tử
        if (size <= 0) {
            throw new IllegalArgumentException("size must be positive: " + size);
        }
        List<List<T>> result = new ArrayList<>();
        for (int i = 0; i < list.size(); i += size) {
            result.add(List.copyOf(list.subList(i, Math.min(i + size, list.size()))));
        }
        return result;
    }

    static <A, B, R> List<R> zip(List<A> a, List<B> b, BiFunction<A, B, R> combine) {     // ba kiểu khác nhau
        List<R> result = new ArrayList<>();
        for (int i = 0; i < Math.min(a.size(), b.size()); i++) {
            result.add(combine.apply(a.get(i), b.get(i)));
        }
        return result;
    }

    static <T> Split<T> split(List<T> list, Predicate<T> condition) {
        List<T> yes = new ArrayList<>();
        List<T> no = new ArrayList<>();
        for (T item : list) {
            (condition.test(item) ? yes : no).add(item);
        }
        return new Split<>(yes, no);
    }

    static <T> Optional<T> maxBy(List<T> list, ToIntFunction<T> score) {
        T best = null;
        for (T item : list) {
            if (best == null || score.applyAsInt(item) > score.applyAsInt(best)) {
                best = item;
            }
        }
        return Optional.ofNullable(best);
    }
}

record Product(String name, int price) { }

public class Main {
    public static void main(String[] args) {
        System.out.println(Lists.chunk(List.of(1, 2, 3, 4, 5, 6, 7), 3));

        List<Product> products = Lists.zip(List.of("Tea", "Cake", "Pen"), List.of(20, 90, 5), Product::new);
        System.out.println(products);

        Lists.Split<Product> bySize = Lists.split(products, p -> p.price() >= 20);
        System.out.println(bySize.yes().size() + " expensive, " + bySize.no().size() + " cheap");

        System.out.println(Lists.maxBy(products, Product::price).map(Product::name).orElse("nothing"));
        System.out.println(Lists.maxBy(List.<String>of(), String::length));
    }
}
```

**Kết quả:**

```text
[[1, 2, 3], [4, 5, 6], [7]]
[Product[name=Tea, price=20], Product[name=Cake, price=90], Product[name=Pen, price=5]]
2 expensive, 1 cheap
Cake
Optional.empty
```

`zip` có tới ba tham số kiểu mà gọi vẫn gọn: `A` là `String`, `B` là `Integer`, `R` là `Product`, Java tự suy ra hết. Constructor `Product::new` vừa khớp hình dạng "nhận `String` và `Integer`, trả về `Product`".

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên `<T>` trước kiểu trả về | `cannot find symbol: class T` |
| 2 | Viết `<T>` ở phương thức trong khi muốn dùng `T` của lớp | Hai chữ `T` khác nhau, `T cannot be converted to T` |
| 3 | Phương thức `static` dùng `T` của lớp | Không biên dịch. Tự khai báo `<T>` |
| 4 | Tưởng `<T> f(T a, T b)` ép `a`, `b` cùng kiểu | Java tìm kiểu chung, thường là `Object` |
| 5 | Tham số kiểu chỉ xuất hiện một lần | Thừa. Dùng `?` hoặc bỏ generic |
| 6 | `Arrays.asList(intArray)` | Danh sách một phần tử kiểu `int[]` |
| 7 | Trả về `Object` rồi bắt người gọi ép kiểu | Dùng `<T> T` |
| 8 | Viết `<T> T load()` rồi ép `(T)` bên trong cho xong | Người gọi điền kiểu gì cũng được, lỗi nổ ở chỗ khác. Nhận thêm `Class<T>`, xem [bài 5](./05-type-erasure.md) |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - `<T>` đứng **trước kiểu trả về** là khai báo chỗ trống của riêng phương thức.
> - Lớp không cần generic, phương thức vẫn generic được.
> - Java tự suy ra `T` từ đối số và chỗ nhận kết quả. Cần ghi rõ thì `Lớp.<Kiểu>hàm()`.
> - `T` của lớp cố định khi tạo đối tượng, tham số kiểu của phương thức đổi theo mỗi lần gọi.
> - Phương thức `static` phải tự khai báo tham số kiểu.
> - Tham số kiểu nên xuất hiện từ hai lần trở lên, không thì thừa.
> - Kết hợp với `Function<T, R>` để viết những hàm rất linh hoạt.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Đọc và sửa chữ ký

Mỗi dòng sai hoặc thừa ở đâu?

```java
class Tools<T> {
    static T last(List<T> list) { ... }                    // 1
    <T> void add(T item) { ... }                           // 2  (muốn thêm vào danh sách của lớp)
    <T> int size(List<T> list) { ... }                     // 3
    <T> Object choose(List<T> list) { ... }                // 4  (trả về một phần tử của danh sách)
    <T, R> List<T> convert(List<T> list, Function<T, R> f) { ... }   // 5
}
```

<details>
<summary><b>Gợi ý</b></summary>

Với mỗi chữ `T`, hỏi: nó được khai báo ở đâu? Nó nối cái gì với cái gì?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `static` không thấy `T` của lớp. Phải là `static <E> E last(List<E> list)`.
2. Thừa `<T>`, tạo ra một `T` mới. Phải là `void add(T item)`.
3. `T` chỉ xuất hiện một lần. Viết `int size(List<?> list)`.
4. Trả về `Object` là vứt mất thông tin. Phải là `<E> E choose(List<E> list)`.
5. Hàm `f` biến `T` thành `R` thì kết quả phải là `List<R>`.

</details>

### 11.2. Vừa: Đếm số lần xuất hiện

Viết `countBy(List<T> list, Function<T, K> keyOf)` trả về `Map<K, Integer>` giữ thứ tự gặp lần đầu. Rồi viết `topKeys(Map<K, Integer> counts, int n)` trả về `n` khóa có số đếm lớn nhất, bằng nhau thì giữ thứ tự ban đầu.

**Kết quả cần in ra:**

```text
{t=3, a=2, b=1} [t, a]
{false=3, true=1} [false]
```

<details>
<summary><b>Gợi ý</b></summary>

`LinkedHashMap` và `merge(key, 1, Integer::sum)`. Phần sau: stream các entry, sắp theo giá trị giảm dần. `sorted` của stream là **ổn định**, nên bằng nhau thì giữ nguyên thứ tự.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.function.Function;

public class Main {
    static <T, K> Map<K, Integer> countBy(List<T> list, Function<T, K> keyOf) {
        Map<K, Integer> counts = new LinkedHashMap<>();
        for (T item : list) {
            counts.merge(keyOf.apply(item), 1, Integer::sum);
        }
        return counts;
    }

    static <K> List<K> topKeys(Map<K, Integer> counts, int n) {
        return counts.entrySet().stream()
                .sorted((a, b) -> Integer.compare(b.getValue(), a.getValue()))
                .limit(n)
                .map(Map.Entry::getKey)
                .toList();
    }

    public static void main(String[] args) {
        List<String> words = List.of("tea", "apple", "tie", "ant", "boat", "top");
        Map<Character, Integer> byLetter = countBy(words, w -> w.charAt(0));
        System.out.println(byLetter + " " + topKeys(byLetter, 2));

        Map<Boolean, Integer> even = countBy(List.of(1, 2, 3, 5), n -> n % 2 == 0);
        System.out.println(even + " " + topKeys(even, 1));
    }
}
```

`topKeys` không có `T`, vì nó không cần biết những phần tử ban đầu là gì.

</details>

### 11.3. Khó: Nối các bước

Viết lớp `Pipeline<I, O>` biểu diễn một chuỗi xử lý nhận `I` và trả về `O`:

- `Pipeline.start(Function<A, B> first)` tạo chuỗi đầu tiên.
- `then(...)` nối thêm một bước, trả về chuỗi mới có đầu ra khác.
- `run(I input)` chạy.
- `runAll(List<I>)` trả về `List<O>`.

Nối sai kiểu thì phải **không biên dịch được**.

**Kết quả cần in ra:**

```text
1100 VND
[55 VND, 220 VND]
```

<details>
<summary><b>Gợi ý</b></summary>

Bên trong chỉ giữ một `Function<I, O>`. `then` có tham số kiểu riêng `<R>`: nhận `Function<O, R>`, trả về `Pipeline<I, R>`. Đầu vào `I` giữ nguyên, đầu ra đổi từ `O` thành `R`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;

final class Pipeline<I, O> {
    private final Function<I, O> step;

    private Pipeline(Function<I, O> step) {
        this.step = step;
    }

    static <A, B> Pipeline<A, B> start(Function<A, B> first) {
        return new Pipeline<>(first);
    }

    <R> Pipeline<I, R> then(Function<O, R> next) {
        return new Pipeline<>(input -> next.apply(step.apply(input)));
    }

    O run(I input) {
        return step.apply(input);
    }

    List<O> runAll(List<I> inputs) {
        List<O> result = new ArrayList<>();
        for (I input : inputs) {
            result.add(run(input));
        }
        return result;
    }
}

public class Main {
    public static void main(String[] args) {
        Pipeline<String, String> priceTag = Pipeline.start((String s) -> s.strip())
                .then(Integer::parseInt)                       // String thành Integer
                .then(n -> n * 1.1)                            // Integer thành Double
                .then(d -> Math.round(d) + " VND");            // Double thành String
        System.out.println(priceTag.run(" 1000 "));
        System.out.println(priceTag.runAll(List.of("50", " 200")));
    }
}
```

Đổi chỗ hai bước giữa là trình biên dịch báo lỗi ngay, vì `n * 1.1` không làm được với `String`. Các bước bắt buộc phải **khớp mối nối**.

</details>

---

## 12. Câu hỏi ôn tập

### Cú pháp

<details>
<summary><b>Câu 1:</b> Phương thức generic là gì?</summary>

Phương thức tự khai báo tham số kiểu của riêng nó. Kiểu được chọn lại ở từng lần gọi: gọi lần này `T` là `String`, lần sau là `Integer`.

</details>

<details>
<summary><b>Câu 2:</b> Tham số kiểu của phương thức khai báo ở đâu?</summary>

Ngay trước kiểu trả về, như `<T> T first(...)`. `<T>` ở đó nghĩa là "tôi sắp dùng một chỗ trống tên `T`". Kiểu trả về đứng ngay sau nó.

</details>

<details>
<summary><b>Câu 3:</b> Đọc <code>static &lt;T&gt; T first(List&lt;T&gt; list)</code> thành lời.</summary>

Với kiểu `T` nào đó, nhận một danh sách `T` và trả về một `T`.

</details>

<details>
<summary><b>Câu 4:</b> Quên <code>&lt;T&gt;</code> thì lỗi gì?</summary>

`cannot find symbol`, vì Java đi tìm một lớp tên `T`. Thông báo đầy đủ có dòng `symbol: class T`. Thêm `<T>` vào trước kiểu trả về là hết.

</details>

<details>
<summary><b>Câu 5:</b> Phương thức generic có cần nằm trong lớp generic không?</summary>

Không. Phương thức tiện ích kiểu này thường là `static`, nằm trong một lớp bình thường như `Collections` hay `Arrays`.

</details>

<details>
<summary><b>Câu 6:</b> Hơn gì so với phương thức trả về <code>Object</code>?</summary>

Người gọi nhận đúng kiểu, không phải ép kiểu, và trình biên dịch kiểm tra được.

</details>

### Suy luận

<details>
<summary><b>Câu 7:</b> Java suy ra <code>T</code> từ đâu?</summary>

Từ đối số truyền vào, và từ chỗ nhận kết quả nếu cần. `first(List.of("tea"))` có đối số là `List<String>`, vậy `T` là `String`. Còn `List<String> x = List.of();` thì nhìn sang bên trái để biết.

</details>

<details>
<summary><b>Câu 8:</b> <code>pick("tea", 42)</code> với <code>&lt;T&gt; T pick(T a, T b)</code> có lỗi không?</summary>

Không. Java chọn một kiểu chung của hai đối số. Kiểu chung đó gồm những gì `String` và `Integer` cùng có, như `Object`, `Comparable`, `Serializable`. Vì vậy muốn bắt buộc hai đối số cùng kiểu thì chỉ `T` là chưa đủ.

</details>

<details>
<summary><b>Câu 9:</b> Muốn ghi rõ kiểu thì viết thế nào?</summary>

`Collections.<String>emptyList()`, đặt `<>` sau dấu chấm. Phải có tên lớp hoặc `this` đứng trước dấu chấm, viết trần `<String>emptyList()` là lỗi cú pháp.

</details>

<details>
<summary><b>Câu 10:</b> Khi nào hay phải ghi rõ?</summary>

Khi dùng với `var`, hoặc giữa một chuỗi gọi dài mà Java không đủ thông tin.

</details>

<details>
<summary><b>Câu 11:</b> <code>var x = Collections.emptyList();</code> ra kiểu gì?</summary>

`List<Object>`. Không có gì cho Java suy ra nên nó lấy `Object`. Viết `List<String> x = Collections.emptyList();` thì ra đúng kiểu.

</details>

### T của ai

<details>
<summary><b>Câu 12:</b> <code>T</code> của lớp và <code>R</code> của phương thức khác nhau thế nào?</summary>

`T` của lớp cố định khi tạo đối tượng. `R` của phương thức được chọn lại mỗi lần gọi.

</details>

<details>
<summary><b>Câu 13:</b> Trong lớp <code>Box&lt;T&gt;</code>, phương thức <code>T get()</code> có phải là phương thức generic không?</summary>

Không. Nó chỉ dùng `T` của lớp. Dấu hiệu nhận biết là có `<...>` đứng ngay trước kiểu trả về hay không.

</details>

<details>
<summary><b>Câu 14:</b> Viết <code>&lt;T&gt; void put(T item)</code> trong <code>class Box&lt;T&gt;</code> thì sao?</summary>

Tạo ra một `T` mới che mất `T` của lớp, thường dẫn tới lỗi `T cannot be converted to T`.

</details>

<details>
<summary><b>Câu 15:</b> Phương thức <code>static</code> có dùng được <code>T</code> của lớp không?</summary>

Không. Phải tự khai báo tham số kiểu. Phương thức `static` gọi được khi chưa có đối tượng nào, lúc đó `T` của lớp chưa được điền. Vì vậy hay thấy `static <T> Box<T> of(T value)`.

</details>

<details>
<summary><b>Câu 16:</b> Kể ba phương thức <code>static</code> generic trong JDK.</summary>

`List.of`, `Optional.of`, `Collections.emptyList`. Bạn đã dùng chúng từ lâu mà không phải ghi kiểu, nhờ Java tự suy ra.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao <code>map</code> của <code>Optional&lt;T&gt;</code> cần thêm <code>&lt;U&gt;</code>?</summary>

Vì kết quả của hàm biến đổi có thể thuộc kiểu khác với `T`. Ví dụ đi từ `Optional<User>` sang `Optional<String>`: `T` là `User`, `U` là `String`.

</details>

### Lambda

<details>
<summary><b>Câu 18:</b> Đọc <code>&lt;T, R&gt; List&lt;R&gt; map(List&lt;T&gt; list, Function&lt;T, R&gt; f)</code>.</summary>

Nhận danh sách `T` và cách biến `T` thành `R`, trả về danh sách `R`.

</details>

<details>
<summary><b>Câu 19:</b> <code>filter</code> cần mấy tham số kiểu?</summary>

Một, vì vào ra cùng kiểu. Nhận `List<T>`, trả `List<T>`, chỉ bớt phần tử chứ không đổi loại. `map` đổi loại nên cần hai.

</details>

<details>
<summary><b>Câu 20:</b> Chữ ký của hàm nhóm theo khóa là gì?</summary>

`<T, K> Map<K, List<T>> groupBy(List<T> list, Function<T, K> keyOf)`.

</details>

<details>
<summary><b>Câu 21:</b> Viết lambda cho interface có phương thức generic được không?</summary>

Không, vì lambda không khai báo được tham số kiểu. Khi đó phải viết lớp ẩn danh, hoặc truyền method reference.

</details>

### Chi tiết

<details>
<summary><b>Câu 22:</b> Tham số kiểu chỉ xuất hiện một lần thì nên làm gì?</summary>

Bỏ đi, dùng `?` thay thế. Ví dụ `<T> void printAll(List<T> list)` viết thành `void printAll(List<?> list)` ngắn hơn mà nghĩa không đổi. Xem [bài 4](./04-wildcards.md).

</details>

<details>
<summary><b>Câu 23:</b> <code>Arrays.asList(new int[]{1, 2, 3}).size()</code> ra mấy?</summary>

1, vì `T` là `int[]`. Cả mảng bị coi là **một** phần tử, vì `T` không thể là `int`. Mảng `Integer[]` thì ra 3.

</details>

<details>
<summary><b>Câu 24:</b> Đổi <code>int[]</code> thành <code>List&lt;Integer&gt;</code> thế nào?</summary>

`Arrays.stream(array).boxed().toList()`. `boxed()` gói từng `int` thành `Integer`. Danh sách nhận được từ `toList()` không sửa được.

</details>

<details>
<summary><b>Câu 25:</b> <code>T...</code> thật ra là gì?</summary>

Một mảng `T[]`. Nên gọi `max(1, 2, 3)` thật ra là tạo một mảng ba phần tử rồi truyền vào. Truyền thẳng một mảng có sẵn cũng được.

</details>

<details>
<summary><b>Câu 26:</b> <code>@SafeVarargs</code> có nghĩa là gì?</summary>

Người viết cam đoan phương thức không làm gì nguy hiểm với mảng varargs generic.

</details>

<details>
<summary><b>Câu 27:</b> <code>@SafeVarargs</code> đặt được ở đâu?</summary>

Phương thức `static`, `final`, `private` và constructor. Điểm chung là không ai ghi đè được chúng, nên lời cam đoan không bị lớp con phá vỡ. (`private` có từ Java 9.)

</details>

<details>
<summary><b>Câu 28:</b> Có bản generic và bản nhận <code>String</code>, gọi <code>show("tea")</code> thì chạy bản nào?</summary>

Bản nhận `String`, vì cụ thể hơn. Bản generic chỉ được gọi khi không có bản nào vừa hơn, ví dụ `show(42)`.

</details>

### Thiết kế

<details>
<summary><b>Câu 29:</b> Khi nào nên đổi một phương thức cụ thể thành generic?</summary>

Khi có kiểu thứ hai thật sự cần dùng cùng logic. Mới có một kiểu mà đã viết generic thì chỉ thêm khó đọc. Có kiểu thứ hai rồi đổi cũng chưa muộn.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao <code>&lt;T&gt; T load()</code> ép kiểu bên trong là thiết kế xấu?</summary>

Người gọi điền `T` tùy ý mà không ai kiểm tra, sai thì lỗi nổ ở chỗ khác.

</details>

---

| [« Bài 1: Lớp generic](./01-generic-classes.md) | [Về đầu trang](#bài-2-phương-thức-generic-generic-methods) | [Bài 3: Giới hạn kiểu »](./03-bounded-types.md) |
| :--- | :---: | ---: |
