# Bài 5: Các trạm trên băng chuyền (Intermediate Operations)

> **Java Core · Lambda và Stream · Bài 5/9**
>
> `filter` và `map` đã giải quyết được nhiều việc. Nhưng rồi bạn gặp danh sách nằm trong danh sách, cần bỏ trùng, cần phân trang, cần lấy "cho tới khi". Bài này học nốt các trạm còn lại, trong đó `flatMap` là trạm khó nhất và cũng hay bị hỏi nhất. Bạn cũng sẽ thấy: **cùng những trạm đó, đổi thứ tự là đổi kết quả**, hoặc chạy chậm đi hàng chục lần.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu `flatMap` bằng hình ảnh, và biết khi nào cần nó
- [x] Bỏ trùng, sắp xếp, cắt bớt, phân trang
- [x] Phân biệt `filter` với `takeWhile` và `dropWhile`
- [x] Dùng `peek` để dò lỗi, và biết vì sao nó không đáng tin
- [x] Sắp thứ tự các trạm cho đúng và cho nhanh
- [x] Phân biệt trạm "đi thẳng" và trạm "phải gom"

**Bản đồ bài học:**

```mermaid
mindmap
  root((Thao tác trung gian))
    Giữ hay bỏ
      filter
      distinct
      takeWhile
      dropWhile
    Biến đổi
      map
      flatMap
    Sắp và cắt
      sorted
      limit
      skip
    Dò lỗi
      peek
    Thứ tự
      Lọc sớm
      Cắt trước hay sau
    Hai loại trạm
      Không nhớ gì
      Phải gom hết
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ `flatMap` là **mở hộp**: vào ba cái hộp, ra tất cả kẹo trong ba hộp, không còn cái hộp nào.
> 2. Khi dạy, dùng kẹo thật và ba cái hộp. `map` thì đếm được ba hộp, `flatMap` thì đếm được từng viên kẹo.
> 3. Trước khi viết `limit`, hỏi: "cắt **trước** hay **sau** khi lọc?". Hai câu trả lời cho hai kết quả khác nhau.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 4: Stream căn bản](./04-stream-basics.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bản đồ các trạm](#1-bản-đồ-các-trạm)
2. [flatMap: mở hộp](#2-flatmap-mở-hộp)
3. [distinct và sorted](#3-distinct-và-sorted)
4. [Cắt bớt](#4-cắt-bớt)
5. [Đặt trạm theo thứ tự nào?](#5-đặt-trạm-theo-thứ-tự-nào)
6. [peek: nhìn mà không đụng](#6-peek-nhìn-mà-không-đụng)
7. [Hai loại trạm](#7-hai-loại-trạm)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: tìm kiếm khóa học](#9-ví-dụ-tổng-hợp-tìm-kiếm-khóa-học)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bưu cục của chị Nga nhận hàng từ khắp nơi. Trên băng chuyền có nhiều trạm:

- **Trạm mở thùng.** Có những thùng lớn chứa nhiều gói nhỏ. Trạm này mở thùng, thả **từng gói** lên băng. Vào ba thùng, ra mười bảy gói.
- **Trạm dò trùng.** Có cuốn sổ ghi mã đã thấy. Gói nào trùng mã thì gạt ra.
- **Trạm sắp thứ tự.** Trạm này khác hẳn: nó phải **chờ gói cuối cùng** tới, xếp lại theo mã, rồi mới thả ra. Băng phía sau đứng chờ.
- **Trạm đếm đủ.** Xe chỉ chở được mười gói. Đủ mười là bấm nút dừng cả băng.

Một hôm chị Nga đặt trạm "đếm đủ mười" **trước** trạm "chỉ lấy hàng dễ vỡ". Mười gói đầu tiên chỉ có hai gói dễ vỡ, thế là xe chạy đi với hai gói. Đảo hai trạm lại thì xe đầy.

Không trạm nào hỏng cả. Chỉ là **đặt sai thứ tự**.

![Bưu cục: trạm mở thùng, trạm dò trùng, trạm sắp thứ tự, trạm đếm đủ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/05-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`flatMap`** | Mỗi phần tử nở ra thành nhiều, rồi trải phẳng | Mở thùng, thả từng gói |
| **`distinct`** | Bỏ phần tử trùng | Sổ ghi mã đã thấy |
| **`sorted`** | Sắp xếp | Chờ đủ rồi xếp lại |
| **`limit`, `skip`** | Lấy n phần tử đầu, bỏ n phần tử đầu | Xe chở được mười gói |
| **`takeWhile`** | Lấy cho tới khi điều kiện sai lần đầu | Đi tới khi gặp đèn đỏ |
| **`peek`** | Nhìn phần tử đi ngang, không đụng vào | Camera giám sát |
| **Không trạng thái (stateless)** | Trạm không cần nhớ gì | Trạm dán tem |
| **Có trạng thái (stateful)** | Trạm phải nhớ những gì đã qua | Trạm dò trùng, trạm sắp |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 3, 4.1 | Dùng được các trạm phổ biến |
| **Lần hai** | 2.3, 4.2, 5, 6, 9 | Đặt đúng thứ tự, dò được lỗi |
| **Khi ôn phỏng vấn** | 7, 8 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bản đồ các trạm

| Trạm | Nhận | Số lượng sau trạm | Kiểu sau trạm |
| :--- | :--- | :--- | :--- |
| `filter` | `Predicate` | Bằng hoặc ít hơn | Không đổi |
| `map` | `Function` | Bằng | Có thể đổi |
| `flatMap` | `Function` trả về stream | Nhiều hơn, ít hơn, đều được | Có thể đổi |
| `distinct` | | Bằng hoặc ít hơn | Không đổi |
| `sorted` | Không gì, hoặc `Comparator` | Bằng | Không đổi |
| `limit(n)` | Một số | Nhiều nhất là n | Không đổi |
| `skip(n)` | Một số | Bớt n phần tử đầu | Không đổi |
| `takeWhile`, `dropWhile` | `Predicate` | Bằng hoặc ít hơn | Không đổi |
| `peek` | `Consumer` | Bằng | Không đổi |

`filter` và `map` đã học kỹ ở [bài 4](./04-stream-basics.md#2-hai-thao-tác-đầu-tiên). Bài này đi vào các trạm còn lại.

---

## 2. flatMap: mở hộp

### 2.1. Vấn đề

Mỗi học sinh có nhiều môn yêu thích. Muốn một danh sách **tất cả** các môn. Dùng `map` thử:

```java
import java.util.List;

record Student(String name, List<String> subjects) { }

public class Main {
    public static void main(String[] args) {
        List<Student> students = List.of(
                new Student("An", List.of("math", "art")),
                new Student("Binh", List.of("music")),
                new Student("Chi", List.of("math", "sport", "music")));

        List<List<String>> boxes = students.stream()
                .map(Student::subjects)                      // mỗi học sinh ra MỘT danh sách
                .toList();
        System.out.println(boxes.size() + " " + boxes);

        List<String> subjects = students.stream()
                .flatMap(s -> s.subjects().stream())         // mỗi học sinh ra MỘT DÒNG môn học, rồi nhập chung
                .toList();
        System.out.println(subjects.size() + " " + subjects);
    }
}
```

**Kết quả:**

```text
3 [[math, art], [music], [math, sport, music]]
6 [math, art, music, math, sport, music]
```

`map` cho ba cái hộp. `flatMap` mở hộp, thả hết môn học lên **cùng một** băng.

![map ra ba chiếc hộp, flatMap mở hộp và trải tất cả lên băng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/05-flat-map.png)

Hàm đưa cho `flatMap` phải trả về một **stream**. Vì vậy mới có `.stream()` ở trong: `s -> s.subjects().stream()`.

### 2.2. Nhận ra lúc nào cần flatMap

Dấu hiệu: **một phần tử sinh ra nhiều phần tử**, và bạn không cần biết cái nào từ đâu ra.

```java
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> lines = List.of("the cat sat", "the dog ran", "");

        System.out.println(lines.stream()
                .flatMap(line -> Arrays.stream(line.split(" ")))    // một dòng ra nhiều từ
                .filter(w -> !w.isEmpty())
                .distinct()
                .toList());

        System.out.println(List.of(1, 2, 3).stream()                // thay cho hai vòng for lồng nhau
                .flatMap(a -> List.of("x", "y").stream().map(b -> a + b))
                .toList());
    }
}
```

**Kết quả:**

```text
[the, cat, sat, dog, ran]
[1x, 1y, 2x, 2y, 3x, 3y]
```

| Tình huống | Vì sao là `flatMap` |
| :--- | :--- |
| Đơn hàng, mỗi đơn nhiều món | Muốn danh sách mọi món |
| Dòng văn bản, mỗi dòng nhiều từ | Muốn danh sách mọi từ |
| Hai vòng `for` lồng nhau | Muốn mọi cặp |
| Danh sách `Optional`, có cái rỗng | Muốn chỉ những cái có giá trị: `flatMap(Optional::stream)` |

### 2.3. Giữ lại thông tin của phần tử cha

Khi cần biết món này thuộc đơn nào, hãy ghép thông tin **bên trong** `flatMap`, lúc cả hai còn nhìn thấy nhau:

```java
import java.util.List;

record Item(String product, int quantity) { }

record Order(int id, String customer, List<Item> items) { }

public class Main {
    public static void main(String[] args) {
        List<Order> orders = List.of(
                new Order(1, "An", List.of(new Item("pen", 2), new Item("book", 1))),
                new Order(2, "Binh", List.of(new Item("pen", 5))));

        orders.stream()
                .flatMap(o -> o.items().stream()
                        .map(i -> "#" + o.id() + " " + o.customer() + ": " + i.quantity() + " " + i.product()))
                .forEach(System.out::println);
    }
}
```

**Kết quả:**

```text
#1 An: 2 pen
#1 An: 1 book
#2 Binh: 5 pen
```

Ra khỏi `flatMap` rồi thì trên băng chỉ còn món hàng, không ai biết nó từ đơn nào. Giống hệt phép `JOIN` giữa bảng đơn hàng và bảng chi tiết trong [SQL](../../database/sql/05-joins.md).

---

## 3. distinct và sorted

### 3.1. distinct dựa vào equals

```java
import java.util.List;

record Tag(String name) { }

class OldTag {
    final String name;

    OldTag(String name) {
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(List.of(3, 1, 3, 2, 1).stream().distinct().toList());
        System.out.println(List.of(new Tag("java"), new Tag("java")).stream().distinct().count());
        System.out.println(List.of(new OldTag("java"), new OldTag("java")).stream().distinct().count());
    }
}
```

**Kết quả:**

```text
[3, 1, 2]
1
2
```

`distinct` giữ **lần xuất hiện đầu tiên** và giữ nguyên thứ tự. `record` có sẵn `equals` nên hai thẻ giống nhau được gộp. Lớp thường mà quên viết [`equals` và `hashCode`](../collections/08-equals-and-hash-code.md) thì coi như không trùng.

### 3.2. sorted

```java
import java.util.Comparator;
import java.util.List;

record Drink(String name, int price) { }

public class Main {
    public static void main(String[] args) {
        System.out.println(List.of("tea", "Water", "latte").stream().sorted().toList());
        System.out.println(List.of("tea", "Water", "latte").stream()
                .sorted(String.CASE_INSENSITIVE_ORDER).toList());

        List<Drink> menu = List.of(new Drink("tea", 15), new Drink("latte", 40), new Drink("juice", 40));
        System.out.println(menu.stream()
                .sorted(Comparator.comparingInt(Drink::price).reversed().thenComparing(Drink::name))
                .map(Drink::name)
                .toList());
        try {
            menu.stream().sorted().toList();                 // Drink chưa biết tự so sánh
        } catch (ClassCastException e) {
            System.out.println("ClassCastException: Drink is not Comparable");
        }
    }
}
```

**Kết quả:**

```text
[Water, latte, tea]
[latte, tea, Water]
[juice, latte, tea]
ClassCastException: Drink is not Comparable
```

`sorted()` không tham số cần phần tử là `Comparable`. Với đối tượng của bạn, hãy đưa `Comparator` như ở [bài 3](./03-method-references.md#4-comparator-chỗ-đáng-dùng-nhất). Để ý hai dòng đầu: nếu không nói gì thêm thì **mọi chữ hoa đứng trước mọi chữ thường**, nên `Water` lên đầu.

---

## 4. Cắt bớt

### 4.1. limit và skip: phân trang

```java
import java.util.List;
import java.util.stream.IntStream;

public class Main {
    static List<Integer> page(List<Integer> all, int page, int size) {     // page đếm từ 0
        return all.stream()
                .skip((long) page * size)
                .limit(size)
                .toList();
    }

    public static void main(String[] args) {
        List<Integer> all = IntStream.rangeClosed(1, 23).boxed().toList();
        System.out.println(page(all, 0, 10));
        System.out.println(page(all, 2, 10));
        System.out.println(page(all, 5, 10));
    }
}
```

**Kết quả:**

```text
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
[21, 22, 23]
[]
```

Xin nhiều hơn số đang có thì được bao nhiêu nhận bấy nhiêu, không báo lỗi. Công thức `skip(trang * cỡ).limit(cỡ)` chính là `OFFSET` và `LIMIT` trong SQL.

> [!WARNING]
> Đừng lấy hết bảng từ database lên rồi mới `skip` và `limit`. Hãy để database cắt trang, như ở [bài Spring Data JPA](../../spring-boot/basics/14-searching-and-reporting.md).

### 4.2. takeWhile và dropWhile: cho tới khi

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> temperatures = List.of(20, 24, 28, 35, 29, 22);

        System.out.println("filter   : " + temperatures.stream().filter(t -> t < 30).toList());
        System.out.println("takeWhile: " + temperatures.stream().takeWhile(t -> t < 30).toList());
        System.out.println("dropWhile: " + temperatures.stream().dropWhile(t -> t < 30).toList());
    }
}
```

**Kết quả:**

```text
filter   : [20, 24, 28, 29, 22]
takeWhile: [20, 24, 28]
dropWhile: [35, 29, 22]
```

- `filter` hỏi **từng** phần tử, tới hết.
- `takeWhile` lấy từ đầu, gặp phần tử sai **đầu tiên** thì dừng hẳn. Số 29 và 22 phía sau không được xét.
- `dropWhile` bỏ từ đầu, gặp phần tử sai đầu tiên thì lấy **tất cả** từ đó về sau.

![filter xét từng phần tử, takeWhile dừng ở phần tử sai đầu tiên, dropWhile bắt đầu lấy từ đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/05-take-while.png)

Hai trạm này hợp nhất với dữ liệu **đã sắp thứ tự**, ví dụ "lấy các giao dịch từ mới nhất tới khi gặp ngày hôm qua". Có từ Java 9.

---

## 5. Đặt trạm theo thứ tự nào?

### 5.1. Thứ tự đổi kết quả

```java
import java.util.List;

record Parcel(int id, boolean fragile) { }

public class Main {
    public static void main(String[] args) {
        List<Parcel> parcels = List.of(new Parcel(1, false), new Parcel(2, true), new Parcel(3, false),
                new Parcel(4, true), new Parcel(5, true), new Parcel(6, true));

        System.out.println("limit first : " + parcels.stream()
                .limit(3).filter(Parcel::fragile).map(Parcel::id).toList());
        System.out.println("filter first: " + parcels.stream()
                .filter(Parcel::fragile).limit(3).map(Parcel::id).toList());
    }
}
```

**Kết quả:**

```text
limit first : [2]
filter first: [2, 4, 5]
```

- `limit(3).filter(...)`: trong **ba gói đầu**, gói nào dễ vỡ?
- `filter(...).limit(3)`: cho tôi **ba gói dễ vỡ**.

Cả hai đều là câu hỏi hợp lệ, nhưng là hai câu khác nhau. Tương tự: `sorted().limit(3)` là ba phần tử **nhỏ nhất**, còn `limit(3).sorted()` là ba phần tử **đầu tiên**, xếp lại.

### 5.2. Thứ tự đổi tốc độ

Khi kết quả như nhau, hãy cho trạm **bỏ bớt** đứng trước trạm **tốn công**. Đếm số lần so sánh:

```java
import java.util.List;
import java.util.Random;
import java.util.stream.IntStream;

public class Main {
    static long comparisons = 0;

    static int compare(Integer a, Integer b) {
        comparisons++;
        return a.compareTo(b);
    }

    public static void main(String[] args) {
        Random random = new Random(1);
        List<Integer> numbers = IntStream.range(0, 100_000).mapToObj(i -> random.nextInt(1000)).toList();

        List<Integer> a = numbers.stream().sorted(Main::compare).filter(n -> n >= 990).toList();
        System.out.printf("sorted then filter: %,d comparisons%n", comparisons);

        comparisons = 0;
        List<Integer> b = numbers.stream().filter(n -> n >= 990).sorted(Main::compare).toList();
        System.out.printf("filter then sorted: %,d comparisons%n", comparisons);
        System.out.println("same result: " + a.equals(b));
    }
}
```

**Kết quả:**

```text
sorted then filter: 1,366,290 comparisons
filter then sorted: 7,287 comparisons
same result: true
```

Cùng kết quả, chênh nhau hơn trăm lần công việc, chỉ vì đổi chỗ hai dòng.

> [!TIP]
> Thứ tự nên theo: **`filter` trước, rồi `distinct`, rồi `sorted`, rồi `limit`, rồi `map` ra thứ cần hiển thị.** Trừ khi yêu cầu nói khác.

---

## 6. peek: nhìn mà không đụng

### 6.1. Dò lỗi

Dây chuyền cho kết quả sai mà không biết sai từ trạm nào? Đặt camera:

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> result = List.of("5", " 12", "7 ", "40").stream()
                .map(String::trim)
                .peek(s -> System.out.println("after trim  : [" + s + "]"))
                .map(Integer::parseInt)
                .filter(n -> n > 6)
                .peek(n -> System.out.println("after filter: " + n))
                .toList();
        System.out.println(result);
    }
}
```

**Kết quả:**

```text
after trim  : [5]
after trim  : [12]
after filter: 12
after trim  : [7]
after filter: 7
after trim  : [40]
after filter: 40
[12, 7, 40]
```

IntelliJ còn có nút **Trace Current Stream Chain** khi đang dừng ở breakpoint, vẽ ra từng trạm và phần tử nào đi đâu. Nên dùng thử một lần.

### 6.2. Vì sao không nên dựa vào peek

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        long count = List.of(1, 2, 3).stream()
                .peek(n -> System.out.println("peek " + n))
                .count();
        System.out.println(count);
    }
}
```

**Kết quả:**

```text
3
```

Không dòng `peek` nào cả! `List` biết sẵn mình có ba phần tử, mà `peek` thì không làm đổi số lượng, nên Java trả lời ngay 3, **bỏ qua cả dây chuyền**. Vì vậy đừng bao giờ đặt việc quan trọng, như lưu database hay cộng dồn, vào `peek`. Nó chỉ để nhìn.

---

## 7. Hai loại trạm

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Đi thẳng và phải gom

```java
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        Stream.of("c", "a", "b")
                .peek(s -> System.out.println("in  " + s))
                .sorted()
                .peek(s -> System.out.println("out " + s))
                .forEach(s -> { });
    }
}
```

**Kết quả:**

```text
in  c
in  a
in  b
out a
out b
out c
```

Không còn đan xen `in`, `out` nữa. `sorted` phải thấy **phần tử cuối cùng** mới biết ai đứng đầu, nên nó gom hết vào bộ nhớ.

| | Không trạng thái | Có trạng thái |
| :--- | :--- | :--- |
| Gồm | `filter`, `map`, `flatMap`, `peek` | `distinct`, `sorted`, `limit`, `skip` |
| Phải nhớ gì | Không gì cả | Đã thấy những gì, hoặc đã qua bao nhiêu |
| Bộ nhớ | Không đáng kể | `sorted` và `distinct` có thể giữ **toàn bộ** phần tử |
| Với nguồn vô hạn | Được | `sorted` thì **không bao giờ xong** |

### 7.2. Vài trạm ít gặp

- **`mapMulti`** (Java 16): giống `flatMap` nhưng không phải tạo stream con cho từng phần tử. Dùng khi mỗi phần tử chỉ nở ra rất ít.
- **`gather`** (Java 24): cho phép **tự viết trạm** của mình, ví dụ gom mỗi ba phần tử thành một nhóm. JDK 21 trong tài liệu này chưa có.
- **`boxed`**, **`mapToInt`**, **`mapToObj`**: đi qua lại giữa stream số và stream đối tượng, học ở [bài 6](./06-terminal-operations.md#5-stream-của-số).

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. flatMap với hộp rỗng

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<List<Integer>> boxes = List.of(List.of(1, 2), List.of(), List.of(3));
        System.out.println(boxes.stream().map(List::size).toList());
        System.out.println(boxes.stream().flatMap(List::stream).toList());
    }
}
```

**Kết quả:**

```text
[2, 0, 1]
[1, 2, 3]
```

Hộp rỗng mở ra không có gì, nên nó biến mất. Không có `null` hay phần tử trống nào để lại.

### 8.2. takeWhile gặp ngay phần tử sai

```java
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        System.out.println(Stream.of(5, 1, 2, 9).takeWhile(n -> n < 5).toList());
        System.out.println(Stream.of(5, 1, 2, 9).dropWhile(n -> n < 5).toList());
        System.out.println(Stream.of(1, 2, 9, 1).dropWhile(n -> n < 5).toList());
    }
}
```

**Kết quả:**

```text
[]
[5, 1, 2, 9]
[9, 1]
```

Phần tử đầu tiên đã sai: `takeWhile` lấy được 0 phần tử, `dropWhile` không bỏ được gì. Ở dòng ba, số 1 cuối cùng vẫn còn, vì `dropWhile` đã ngừng xét từ số 9.

### 8.3. distinct trước hay sau map?

```java
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        System.out.println(Stream.of("a", "A", "b").distinct().map(String::toUpperCase).toList());
        System.out.println(Stream.of("a", "A", "b").map(String::toUpperCase).distinct().toList());
    }
}
```

**Kết quả:**

```text
[A, A, B]
[A, B]
```

Trước khi viết hoa, `a` và `A` khác nhau nên không bị gộp. Muốn bỏ trùng không phân biệt hoa thường thì đổi trước, bỏ trùng sau.

---

## 9. Ví dụ tổng hợp: tìm kiếm khóa học

Trang web có ô tìm kiếm, bộ lọc theo thẻ, sắp xếp và phân trang. Gom tất cả vào một dây chuyền:

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;

record Course(String title, List<String> tags, int price, int students) { }

public class Main {
    static final List<Course> COURSES = List.of(
            new Course("Java Core", List.of("java", "basic"), 0, 900),
            new Course("Spring Boot", List.of("java", "web"), 300, 750),
            new Course("React", List.of("web", "javascript"), 250, 820),
            new Course("Java Stream", List.of("java"), 100, 400),
            new Course("SQL Basic", List.of("database", "basic"), 0, 640),
            new Course("Advanced Java", List.of("java", "advanced"), 500, 120));

    static List<String> search(String keyword, String tag, Integer maxPrice, int page, int size) {
        return COURSES.stream()
                .filter(c -> keyword.isBlank() || c.title().toLowerCase().contains(keyword.toLowerCase()))
                .filter(c -> tag == null || c.tags().contains(tag))
                .filter(c -> maxPrice == null || c.price() <= maxPrice)
                .sorted(Comparator.comparingInt(Course::students).reversed())
                .skip((long) page * size)
                .limit(size)
                .map(c -> c.title() + " (" + c.students() + ")")
                .toList();
    }

    static List<String> allTags() {                            // cho bộ lọc bên cạnh
        return COURSES.stream()
                .flatMap(c -> c.tags().stream())
                .distinct()
                .sorted()
                .toList();
    }

    static List<String> suggest(String text) {                 // gợi ý khi đang gõ
        return COURSES.stream()
                .flatMap(c -> Arrays.stream(c.title().split(" ")))
                .filter(w -> w.toLowerCase().startsWith(text.toLowerCase()))
                .distinct()
                .limit(3)
                .toList();
    }

    public static void main(String[] args) {
        System.out.println("tags    " + allTags());
        System.out.println("all     " + search("", null, null, 0, 3));
        System.out.println("page 2  " + search("", null, null, 1, 3));
        System.out.println("java    " + search("JAVA", null, 200, 0, 10));
        System.out.println("web     " + search("", "web", null, 0, 10));
        System.out.println("suggest " + suggest("s"));
    }
}
```

**Kết quả:**

```text
tags    [advanced, basic, database, java, javascript, web]
all     [Java Core (900), React (820), Spring Boot (750)]
page 2  [SQL Basic (640), Java Stream (400), Advanced Java (120)]
java    [Java Core (900), Java Stream (400)]
web     [React (820), Spring Boot (750)]
suggest [Spring, Stream, SQL]
```

Điều kiện nào không dùng thì cho `true` (`tag == null || ...`), nên chỉ cần **một** hàm cho mọi tổ hợp. Lọc trước, sắp sau, cắt trang, cuối cùng mới đổi sang chữ để hiển thị.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Dùng `map` khi hàm trả về danh sách | Ra `List<List<...>>`. Dùng `flatMap` |
| 2 | `flatMap(o -> o.items())` | Không biên dịch được. Phải trả về stream: `o.items().stream()` |
| 3 | `distinct` trên lớp chưa có `equals` | Không bỏ được trùng |
| 4 | `sorted()` với lớp không phải `Comparable` | `ClassCastException` lúc chạy. Đưa `Comparator` |
| 5 | `limit` đặt trước `filter` | Ít kết quả hơn mong đợi |
| 6 | Nhầm `takeWhile` với `filter` | `takeWhile` dừng hẳn ở phần tử sai đầu tiên |
| 7 | Đặt việc quan trọng trong `peek` | Có thể không chạy. `peek` chỉ để nhìn |
| 8 | `sorted` trước `filter` | Đúng nhưng chậm. Lọc trước |
| 9 | `sorted` hoặc `distinct` trên nguồn vô hạn rồi mới `limit` | `sorted` không bao giờ xong. Đặt `limit` trước |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **`flatMap`**: một phần tử nở ra nhiều phần tử, rồi trải phẳng. Hàm bên trong phải trả về **stream**.
> - **`distinct`** dựa vào `equals`. **`sorted`** dựa vào `Comparable` hoặc `Comparator`.
> - Phân trang: `skip(trang * cỡ).limit(cỡ)`.
> - **`takeWhile`** lấy cho tới phần tử sai đầu tiên, **`dropWhile`** bỏ cho tới đó. Khác với `filter`.
> - **Thứ tự quan trọng**: `limit` trước hay sau `filter` cho kết quả khác nhau. Lọc sớm thì nhanh.
> - **`peek`** chỉ để dò lỗi, có thể bị bỏ qua.
> - `sorted` và `distinct` phải nhớ phần tử, còn `filter`, `map` thì không.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Chọn trạm

Với mỗi yêu cầu, viết các trạm trung gian theo đúng thứ tự:

1. Ba sản phẩm đắt nhất.
2. Tên các thành phố khác nhau của khách hàng, theo bảng chữ cái.
3. Tất cả số điện thoại của mọi khách, mỗi khách có một `List<String> phones`.
4. Bỏ dòng tiêu đề đầu tiên của file CSV, rồi lấy các dòng không rỗng.
5. Các lần đo từ đầu cho tới trước khi máy báo lỗi lần đầu.

<details>
<summary><b>Gợi ý</b></summary>

Câu 1: sắp rồi mới cắt. Câu 3: một khách sinh ra nhiều số.

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `.sorted(Comparator.comparingInt(Product::price).reversed()).limit(3)`
2. `.map(Customer::city).distinct().sorted()`
3. `.flatMap(c -> c.phones().stream())`
4. `.skip(1).filter(line -> !line.isBlank())`
5. `.takeWhile(m -> !m.isError())`

</details>

### 12.2. Vừa: Mười từ khóa của bài viết

Cho nhiều dòng văn bản. Lấy ra các từ khóa: đổi thường, bỏ dấu câu, bỏ từ ngắn hơn 4 chữ và các từ trong danh sách bỏ qua, không trùng, từ dài trước, cùng độ dài thì theo bảng chữ cái, lấy 5 từ đầu.

**Kết quả cần in ra:**

```text
[operations, pipeline, through, source, stream]
```

<details>
<summary><b>Gợi ý</b></summary>

`line.toLowerCase().split("[^a-z]+")` vừa bỏ dấu câu vừa tách từ. Danh sách bỏ qua nên là `Set` để `contains` nhanh.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.Set;

public class Main {
    static final Set<String> STOP_WORDS = Set.of("this", "that", "with", "from", "when");

    static List<String> keywords(List<String> lines, int howMany) {
        return lines.stream()
                .flatMap(line -> Arrays.stream(line.toLowerCase().split("[^a-z]+")))
                .filter(w -> w.length() >= 4)
                .filter(w -> !STOP_WORDS.contains(w))
                .distinct()
                .sorted(Comparator.comparingInt(String::length).reversed().thenComparing(Comparator.naturalOrder()))
                .limit(howMany)
                .toList();
    }

    public static void main(String[] args) {
        System.out.println(keywords(List.of(
                "A stream is a pipeline. This pipeline moves data!",
                "Data flows from the source, through operations;",
                "when the source is empty, the stream is empty."), 5));
    }
}
```

`split` có thể cho ra một chuỗi rỗng ở đầu dòng. Ở đây không sao, vì điều kiện độ dài đã loại nó.

</details>

### 12.3. Khó: Lịch trống chung

Mỗi người có danh sách khung giờ rảnh (số nguyên, ví dụ 9 là 9 giờ tới 10 giờ). Tìm **ba khung giờ sớm nhất từ 10 giờ trở đi** mà **mọi người đều rảnh**. Rồi liệt kê mọi cặp có thể xếp lịch, dạng `An-Binh`, mỗi cặp một lần, kèm giờ chung sớm nhất, bỏ cặp không có giờ chung.

**Kết quả cần in ra:**

```text
[14, 15, 16]
An-Chi at 9
An-Dung at 8
```

<details>
<summary><b>Gợi ý</b></summary>

Giờ chung của mọi người: lấy giờ của người đầu tiên, `filter` những giờ mà **tất cả** người còn lại đều có. Tìm mọi cặp: `flatMap` hai tầng chỉ số `i < j`. Cặp nào không có giờ chung thì trả về stream rỗng, tự nó biến mất.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;
import java.util.stream.IntStream;
import java.util.stream.Stream;

record Person(String name, List<Integer> free) { }

public class Main {
    static List<Integer> common(List<Person> people) {
        return people.get(0).free().stream()
                .filter(h -> people.stream().allMatch(p -> p.free().contains(h)))
                .sorted()
                .dropWhile(h -> h < 10)
                .limit(3)
                .toList();
    }

    static Stream<String> pair(Person a, Person b) {
        return a.free().stream()
                .filter(b.free()::contains)
                .sorted()
                .limit(1)
                .map(h -> a.name() + "-" + b.name() + " at " + h);
    }

    public static void main(String[] args) {
        List<Person> people = List.of(
                new Person("An", List.of(8, 9, 14, 10, 15, 16)),
                new Person("Binh", List.of(9, 10, 14, 15, 16, 19)),
                new Person("Chi", List.of(16, 15, 14, 9)));
        System.out.println(common(people));

        List<Person> more = List.of(people.get(0), people.get(2), new Person("Dung", List.of(20, 8)));
        IntStream.range(0, more.size()).boxed()
                .flatMap(i -> IntStream.range(i + 1, more.size()).boxed()
                        .flatMap(j -> pair(more.get(i), more.get(j))))
                .forEach(System.out::println);
    }
}
```

`Chi-Dung` không có giờ chung nên `pair` trả về stream rỗng, và `flatMap` làm nó biến mất, không cần một câu `if` nào.

</details>

---

## 13. Câu hỏi ôn tập

### flatMap

<details>
<summary><b>Câu 1:</b> <code>flatMap</code> khác <code>map</code> thế nào?</summary>

`map` cho mỗi phần tử ra đúng một kết quả. `flatMap` cho mỗi phần tử ra một stream, rồi nhập tất cả vào một stream chung.

</details>

<details>
<summary><b>Câu 2:</b> Khi nào cần <code>flatMap</code>?</summary>

Khi một phần tử sinh ra nhiều phần tử, ví dụ đơn hàng có nhiều món, dòng chữ có nhiều từ.

</details>

<details>
<summary><b>Câu 3:</b> Hàm đưa cho <code>flatMap</code> phải trả về gì?</summary>

Một stream. Có `List` thì gọi thêm `.stream()`. Mảng thì dùng `Arrays.stream(...)`, ví dụ `flatMap(line -> Arrays.stream(line.split(" ")))`.

</details>

<details>
<summary><b>Câu 4:</b> <code>flatMap</code> xử lý danh sách con rỗng thế nào?</summary>

Nó không đóng góp phần tử nào, tức là biến mất. Nhờ vậy khách chưa có đơn hàng nào tự biến mất khỏi kết quả, không cần `filter` riêng.

</details>

<details>
<summary><b>Câu 5:</b> Dùng <code>map</code> với hàm trả về <code>List&lt;String&gt;</code> thì kết quả có kiểu gì?</summary>

`Stream<List<String>>`, các danh sách vẫn nằm riêng. Gọi tiếp `.toList()` thì ra danh sách của danh sách. Đổi `map` thành `flatMap` và thêm `.stream()` là phẳng.

</details>

<details>
<summary><b>Câu 6:</b> Cần giữ thông tin đơn hàng khi trải ra từng món thì làm thế nào?</summary>

Ghép thông tin ngay bên trong `flatMap`, bằng một `map` trên stream con.

</details>

<details>
<summary><b>Câu 7:</b> <code>flatMap(Optional::stream)</code> làm gì?</summary>

Bỏ các `Optional` rỗng và lấy giá trị ra khỏi những cái còn lại.

</details>

### distinct và sorted

<details>
<summary><b>Câu 8:</b> <code>distinct</code> dựa vào đâu để biết trùng?</summary>

Dựa vào `equals` và `hashCode`. Vì vậy lớp tự viết mà quên ghi đè hai phương thức này thì `distinct` không bỏ được cái nào. `record` thì có sẵn.

</details>

<details>
<summary><b>Câu 9:</b> <code>distinct</code> có giữ thứ tự không?</summary>

Có, giữ lần xuất hiện đầu tiên. Ví dụ `B, A, B, C, A` thành `B, A, C`.

</details>

<details>
<summary><b>Câu 10:</b> <code>sorted()</code> không tham số yêu cầu gì?</summary>

Phần tử phải là `Comparable`, nếu không sẽ có `ClassCastException` lúc chạy.

</details>

<details>
<summary><b>Câu 11:</b> <code>list.stream().sorted()</code> khác <code>list.sort(...)</code> thế nào?</summary>

Cái đầu cho kết quả mới, danh sách gốc giữ nguyên. Cái sau đổi thẳng danh sách.

</details>

<details>
<summary><b>Câu 12:</b> Bỏ trùng không phân biệt hoa thường thì đặt các trạm thế nào?</summary>

Đổi về cùng kiểu chữ bằng `map` trước, rồi mới `distinct`. `Stream.of("An", "AN").map(String::toLowerCase).distinct()` ra đúng một phần tử. Đặt ngược lại thì vẫn còn hai.

</details>

### Cắt bớt

<details>
<summary><b>Câu 13:</b> Lấy trang thứ <code>p</code> (đếm từ 0), mỗi trang <code>n</code> phần tử thì viết thế nào?</summary>

`skip(p * n).limit(n)`. Trang 0 bỏ 0 phần tử, trang 1 bỏ `n` phần tử. Dữ liệu nằm trong database thì hãy phân trang bằng SQL (`LIMIT`, `OFFSET`), đừng kéo cả bảng về.

</details>

<details>
<summary><b>Câu 14:</b> <code>limit(10)</code> khi chỉ có 3 phần tử thì sao?</summary>

Trả về 3 phần tử, không báo lỗi. `skip` cũng vậy: bỏ nhiều hơn số đang có thì ra stream rỗng. Nhờ thế lấy trang cuối không cần kiểm tra trước.

</details>

<details>
<summary><b>Câu 15:</b> <code>takeWhile</code> khác <code>filter</code> thế nào?</summary>

`takeWhile` dừng hẳn khi gặp phần tử sai đầu tiên. `filter` xét tới hết.

</details>

<details>
<summary><b>Câu 16:</b> <code>dropWhile</code> làm gì?</summary>

Bỏ các phần tử đầu khi điều kiện còn đúng, từ phần tử sai đầu tiên trở đi thì lấy tất cả.

</details>

<details>
<summary><b>Câu 17:</b> <code>takeWhile</code> hợp nhất với loại dữ liệu nào?</summary>

Dữ liệu đã có thứ tự theo chính điều kiện đang xét. Ví dụ log xếp theo giờ, lấy tới 9 giờ sáng thì dừng, khỏi đọc phần còn lại. Dữ liệu lộn xộn thì nó dừng quá sớm và bỏ sót.

</details>

### Thứ tự các trạm

<details>
<summary><b>Câu 18:</b> <code>limit(3).filter(p)</code> và <code>filter(p).limit(3)</code> khác nhau thế nào?</summary>

Cái đầu lọc trong ba phần tử đầu tiên. Cái sau lấy ba phần tử đầu tiên thỏa điều kiện.

</details>

<details>
<summary><b>Câu 19:</b> <code>sorted().limit(3)</code> cho gì?</summary>

Ba phần tử nhỏ nhất. Đảo thành `limit(3).sorted()` thì ra ba phần tử **đầu tiên** của danh sách, xếp lại cho gọn. Hai kết quả hoàn toàn khác nhau.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao nên đặt <code>filter</code> trước <code>sorted</code>?</summary>

Để chỉ phải sắp những phần tử còn lại, giảm rất nhiều phép so sánh.

</details>

<details>
<summary><b>Câu 21:</b> Thứ tự các trạm nên theo hướng nào?</summary>

Lọc trước, bỏ trùng, sắp xếp, cắt bớt, rồi đổi sang dạng hiển thị.

</details>

### peek

<details>
<summary><b>Câu 22:</b> <code>peek</code> dùng để làm gì?</summary>

Nhìn các phần tử đi qua một điểm, chủ yếu để dò lỗi. Ví dụ `.peek(x -> System.out.println("after filter: " + x))`. Tìm ra lỗi rồi thì xóa đi.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao <code>list.stream().peek(...).count()</code> có thể không in gì?</summary>

Java biết sẵn số phần tử của danh sách nên trả lời luôn, không chạy dây chuyền.

</details>

<details>
<summary><b>Câu 24:</b> Có nên lưu database trong <code>peek</code> không?</summary>

Không. Nó có thể không được gọi. Việc có tác dụng thật thì đặt ở thao tác kết thúc như `forEach`, hoặc dùng vòng `for`.

</details>

<details>
<summary><b>Câu 25:</b> <code>peek</code> và <code>forEach</code> khác nhau thế nào?</summary>

`peek` là trung gian, stream đi tiếp được. `forEach` là kết thúc.

</details>

### Đào sâu

<details>
<summary><b>Câu 26:</b> Thao tác không trạng thái là gì? Kể ví dụ.</summary>

Xử lý từng phần tử mà không cần nhớ phần tử khác: `filter`, `map`, `flatMap`, `peek`.

</details>

<details>
<summary><b>Câu 27:</b> Thao tác có trạng thái là gì? Kể ví dụ.</summary>

Phải nhớ những gì đã qua: `distinct`, `sorted`, `limit`, `skip`.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao <code>sorted</code> không dùng được với stream vô hạn?</summary>

Nó phải thấy hết phần tử mới biết cái nào đứng đầu. Phải cắt bớt trước: `Stream.iterate(1, x -> x * 3).limit(5).sorted()`.

</details>

<details>
<summary><b>Câu 29:</b> Các phần tử có đan xen giữa trạm trước và trạm sau <code>sorted</code> không?</summary>

Không. Trạm trước chạy hết mọi phần tử, rồi trạm sau mới bắt đầu.

</details>

<details>
<summary><b>Câu 30:</b> <code>mapMulti</code> khác <code>flatMap</code> ở đâu?</summary>

Nó không tạo stream con cho mỗi phần tử, nên đỡ tốn khi mỗi phần tử chỉ nở ra rất ít.

</details>

---

| [« Bài 4: Stream căn bản](./04-stream-basics.md) | [Về đầu trang](#bài-5-các-trạm-trên-băng-chuyền-intermediate-operations) | [Bài 6: Thao tác kết thúc »](./06-terminal-operations.md) |
| :--- | :---: | ---: |
