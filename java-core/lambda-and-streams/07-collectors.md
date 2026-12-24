# Bài 7: Gom và phân nhóm (Collectors)

> **Java Core · Lambda và Stream · Bài 7/9**
>
> "Doanh thu theo từng quận." "Mỗi lớp có bao nhiêu học sinh giỏi." "Khách mua nhiều nhất của mỗi tháng." Đây là những câu hỏi mà công ty nào cũng hỏi mỗi ngày. Trong SQL, bạn dùng `GROUP BY`. Trong Java, bạn dùng `collect` cùng với **`Collectors`**. Đây là phần mạnh nhất của Stream, và là phần được hỏi nhiều nhất trong các bài kiểm tra tuyển dụng.

**Sau bài này bạn sẽ nắm được:**

- [x] Gom vào `List`, `Set`, `Map`, và nối chuỗi bằng `joining`
- [x] Tránh lỗi `Duplicate key` khi dùng `toMap`
- [x] Phân nhóm bằng `groupingBy`, đếm, cộng, tìm lớn nhất trong mỗi nhóm
- [x] Chia hai nhóm bằng `partitioningBy`
- [x] Lồng các collector vào nhau như xếp hình
- [x] Đổi một câu `GROUP BY ... HAVING ... ORDER BY` sang stream

**Bản đồ bài học:**

```mermaid
mindmap
  root((Collectors))
    Gom đơn giản
      toList toSet
      joining
    Thành Map
      toMap
      Trùng khóa thì sao
      Giữ thứ tự
    Phân nhóm
      groupingBy
      counting
      summingInt
      mapping
      maxBy
    Chia đôi
      partitioningBy
    Kết hợp
      collectingAndThen
      teeing
      Nhóm trong nhóm
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ `groupingBy` là **dãy hộp thư có dán nhãn**: đọc nhãn trên lá thư, bỏ vào đúng hộp. Hỏi tiếp: "**trong mỗi hộp**, tôi muốn làm gì?".
> 2. Khi dạy, cho cả lớp đứng theo tháng sinh. Đó là `groupingBy(tháng sinh)`. Rồi mỗi nhóm tự đếm: `counting()`. Mỗi nhóm cử người cao nhất: `maxBy`.
> 3. Luôn viết câu SQL trước, ngay cả khi không dùng database. Có câu SQL rồi thì đổi sang stream gần như từng chữ một.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 6](./06-terminal-operations.md) và [Map](../collections/13-map.md). Biết [GROUP BY](../../database/sql/04-sorting-and-grouping.md) thì học rất nhanh.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Gom đơn giản](#1-gom-đơn-giản)
2. [toMap: mỗi phần tử một cặp](#2-tomap-mỗi-phần-tử-một-cặp)
3. [groupingBy: chia ngăn](#3-groupingby-chia-ngăn)
4. [partitioningBy: chia đúng hai ngăn](#4-partitioningby-chia-đúng-hai-ngăn)
5. [Từ SQL sang stream](#5-từ-sql-sang-stream)
6. [Những collector ít gặp hơn](#6-những-collector-ít-gặp-hơn)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: báo cáo quán trà sữa](#8-ví-dụ-tổng-hợp-báo-cáo-quán-trà-sữa)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Mỗi sáng, bưu cục của chị Nga nhận một núi bưu phẩm. Trên tường có **dãy ngăn**, mỗi ngăn dán tên một quận.

Nhân viên cầm từng gói, đọc quận trên nhãn, bỏ vào đúng ngăn. Chưa có ngăn cho quận đó thì dán nhãn một ngăn mới. Hết núi hàng, việc phân loại xong.

Rồi có người gọi điện hỏi. Cùng một dãy ngăn, mà mỗi người muốn một thứ:

- *"Mỗi quận **mấy gói**?"* Chị đếm từng ngăn.
- *"Mỗi quận **thu hộ bao nhiêu tiền**?"* Chị cộng tiền trong từng ngăn.
- *"Mỗi quận **gói nào nặng nhất**?"* Chị tìm trong từng ngăn.
- *"Mỗi quận có **những khách nào**?"* Chị chép tên từ từng ngăn.

Chị Nga nhận ra: **chia ngăn** và **làm gì trong mỗi ngăn** là hai việc tách rời. Chia ngăn chỉ có một cách. Còn việc trong ngăn thì thay thế thoải mái.

`groupingBy(chia theo gì, làm gì trong mỗi ngăn)`. Cả bài này xoay quanh đúng một câu đó.

![Dãy ngăn có dán nhãn quận, mỗi ngăn có thể đếm, cộng, hoặc tìm lớn nhất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/07-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`collect`** | Thao tác kết thúc: gom các phần tử vào một chỗ chứa | Hứng cuối băng chuyền |
| **Collector** | Công thức nói cách gom | Loại thùng đặt ở cuối băng |
| **`groupingBy`** | Chia vào các ngăn theo một khóa | Dãy ngăn dán nhãn |
| **Collector con (downstream)** | Việc phải làm trong mỗi ngăn | Đếm, cộng, tìm lớn nhất |
| **`partitioningBy`** | Chia đúng hai ngăn: đúng và sai | Hai cái rổ |
| **`toMap`** | Mỗi phần tử thành một cặp khóa và giá trị | Danh bạ: tên và số |
| **Hàm gộp (merge function)** | Cách giải quyết khi hai phần tử trùng khóa | Hai người cùng tên trong danh bạ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3.1, 3.2, 4 | Phân nhóm, đếm, cộng theo nhóm |
| **Lần hai** | 2.2, 2.3, 3.3, 3.4, 5, 8 | Lồng collector, sắp kết quả, đổi từ SQL |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Gom đơn giản

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("Chi", "An", "Binh", "An");

        ArrayList<String> editable = names.stream().collect(Collectors.toCollection(ArrayList::new));
        Set<String> sorted = names.stream().collect(Collectors.toCollection(TreeSet::new));
        System.out.println(editable + " " + sorted);

        System.out.println(names.stream().collect(Collectors.joining()));
        System.out.println(names.stream().collect(Collectors.joining(", ")));
        System.out.println(names.stream().distinct().collect(Collectors.joining(" | ", "[ ", " ]")));
    }
}
```

**Kết quả:**

```text
[Chi, An, Binh, An] [An, Binh, Chi]
ChiAnBinhAn
Chi, An, Binh, An
[ Chi | An | Binh ]
```

- Cần danh sách thường thì `toList()` ở bài trước là đủ. `toCollection` dùng khi bạn muốn **chọn loại** chỗ chứa.
- `Collectors.toSet()` cho một `Set` không hứa thứ tự. Muốn có thứ tự thì `toCollection(TreeSet::new)` hoặc `LinkedHashSet::new`.
- `joining` có ba bản: không gì cả, dấu ngăn, và dấu ngăn kèm phần đầu, phần cuối. Nó tự lo việc **không thừa dấu phẩy** ở cuối. Phần tử phải là chuỗi, nên thường có `.map(...)` đứng trước.

---

## 2. toMap: mỗi phần tử một cặp

### 2.1. Khóa và giá trị

`toMap` cần hai hàm: lấy **khóa** ở đâu, lấy **giá trị** ở đâu.

```java
import java.util.List;
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;

record Book(int id, String title, int price) { }

public class Main {
    public static void main(String[] args) {
        List<Book> books = List.of(new Book(1, "Java", 90), new Book(2, "SQL", 70), new Book(3, "Git", 50));

        Map<String, Integer> priceByTitle = books.stream()
                .collect(Collectors.toMap(Book::title, Book::price));
        System.out.println(priceByTitle.get("SQL"));

        Map<Integer, Book> byId = books.stream()
                .collect(Collectors.toMap(Book::id, Function.identity()));     // giá trị là chính cuốn sách
        System.out.println(byId.get(3));
    }
}
```

**Kết quả:**

```text
70
Book[id=3, title=Git, price=50]
```

Mẫu thứ hai rất đáng nhớ. Cần tra cứu theo mã hàng nghìn lần thì dựng sẵn một `Map`, mỗi lần tra gần như tức thì, thay vì dò cả danh sách. `Function.identity()` ở [bài 2](./02-functional-interfaces.md#43-compose-identity-và-consumerandthen) giờ đã có đất dụng võ.

### 2.2. Trùng khóa thì sao?

```java
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

record Sale(String product, int amount) { }

public class Main {
    public static void main(String[] args) {
        List<Sale> sales = List.of(new Sale("tea", 15), new Sale("latte", 40), new Sale("tea", 30));
        try {
            sales.stream().collect(Collectors.toMap(Sale::product, Sale::amount));
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }

        Map<String, Integer> total = sales.stream()
                .collect(Collectors.toMap(Sale::product, Sale::amount, Integer::sum));     // trùng thì cộng lại
        System.out.println(total.get("tea"));

        Map<String, Integer> last = sales.stream()
                .collect(Collectors.toMap(Sale::product, Sale::amount, (old, now) -> now)); // trùng thì lấy cái sau
        System.out.println(last.get("tea"));
    }
}
```

**Kết quả:**

```text
Duplicate key tea (attempted merging values 15 and 30)
45
30
```

`toMap` **không đoán bừa**. Hai phần tử cùng khóa mà bạn không nói phải làm gì thì nó ném lỗi. Tham số thứ ba là câu trả lời của bạn.

> [!WARNING]
> Lỗi `Duplicate key` rất hay xuất hiện **sau khi lên máy chủ**: dữ liệu thử thì không trùng, dữ liệu thật thì có. Khi viết `toMap` hai tham số, hãy tự hỏi: "khóa này có chắc là duy nhất không?".

Một điều nữa: **giá trị `null`** trong `toMap` sẽ ném `NullPointerException`, dù `HashMap` cho phép giá trị `null`.

### 2.3. Giữ thứ tự

`toMap` và `groupingBy` mặc định cho `HashMap`, tức là **thứ tự lung tung**. Muốn khác thì đưa thêm loại `Map`:

```java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        List<String> words = List.of("water", "tea", "coffee");

        Map<String, Integer> asListed = words.stream()
                .collect(Collectors.toMap(w -> w, String::length, (a, b) -> a, LinkedHashMap::new));
        Map<String, Integer> alphabetical = words.stream()
                .collect(Collectors.toMap(w -> w, String::length, (a, b) -> a, TreeMap::new));

        System.out.println(asListed);
        System.out.println(alphabetical);
    }
}
```

**Kết quả:**

```text
{water=5, tea=3, coffee=6}
{coffee=6, tea=3, water=5}
```

`LinkedHashMap` giữ đúng thứ tự lúc gặp: `water` trước, `coffee` sau. `TreeMap` xếp theo khóa: `coffee` lên đầu.

Để đưa được loại `Map` vào, bạn phải viết đủ **bốn** tham số, nên hàm gộp ở vị trí thứ ba là bắt buộc, kể cả khi biết chắc không có khóa trùng. Ở đây `(a, b) -> a` nghĩa là "nếu có trùng thì giữ cái đầu".

---

## 3. groupingBy: chia ngăn

### 3.1. Chỉ chia, chưa làm gì

```java
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

record Parcel(int id, String district, int weight, int cash) { }

public class Main {
    public static void main(String[] args) {
        List<Parcel> parcels = List.of(new Parcel(1, "Q1", 5, 100), new Parcel(2, "Q3", 2, 0),
                new Parcel(3, "Q1", 9, 250), new Parcel(4, "Q5", 1, 80), new Parcel(5, "Q3", 7, 60));

        Map<String, List<Parcel>> byDistrict = parcels.stream()
                .collect(Collectors.groupingBy(Parcel::district));

        new TreeMap<>(byDistrict).forEach((district, list) -> System.out.println(district + " " + list));
    }
}
```

**Kết quả:**

```text
Q1 [Parcel[id=1, district=Q1, weight=5, cash=100], Parcel[id=3, district=Q1, weight=9, cash=250]]
Q3 [Parcel[id=2, district=Q3, weight=2, cash=0], Parcel[id=5, district=Q3, weight=7, cash=60]]
Q5 [Parcel[id=4, district=Q5, weight=1, cash=80]]
```

Viết bằng vòng `for` thì đó là `computeIfAbsent(quận, k -> new ArrayList<>()).add(gói)` ở [bài 1](./01-lambda-expressions.md#6-dùng-ngay-với-list-và-map). Kết quả là `Map<Khóa, List<Phần tử>>`: mỗi ngăn chứa **nguyên các gói hàng**.

### 3.2. Trong mỗi ngăn làm gì?

Tham số thứ hai của `groupingBy` là một **collector khác**, áp dụng cho từng ngăn:

```java
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

record Parcel(int id, String district, int weight, int cash) { }

public class Main {
    static final List<Parcel> PARCELS = List.of(new Parcel(1, "Q1", 5, 100), new Parcel(2, "Q3", 2, 0),
            new Parcel(3, "Q1", 9, 250), new Parcel(4, "Q5", 1, 80), new Parcel(5, "Q3", 7, 60));

    static void show(String question, Map<String, ?> answer) {
        System.out.println(question + new TreeMap<>(answer));
    }

    public static void main(String[] args) {
        show("how many?  ", PARCELS.stream()
                .collect(Collectors.groupingBy(Parcel::district, Collectors.counting())));

        show("cash?      ", PARCELS.stream()
                .collect(Collectors.groupingBy(Parcel::district, Collectors.summingInt(Parcel::cash))));

        show("avg kg?    ", PARCELS.stream()
                .collect(Collectors.groupingBy(Parcel::district, Collectors.averagingInt(Parcel::weight))));

        show("which ids? ", PARCELS.stream()
                .collect(Collectors.groupingBy(Parcel::district,
                        Collectors.mapping(Parcel::id, Collectors.toList()))));
    }
}
```

**Kết quả:**

```text
how many?  {Q1=2, Q3=2, Q5=1}
cash?      {Q1=350, Q3=60, Q5=80}
avg kg?    {Q1=7.0, Q3=4.5, Q5=1.0}
which ids? {Q1=[1, 3], Q3=[2, 5], Q5=[4]}
```

![groupingBy chia ngăn, collector con quyết định mỗi ngăn cho ra gì](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/07-downstream.png)

`mapping(đổi thành gì, rồi gom thế nào)` là một `map` thu nhỏ **bên trong từng ngăn**. Muốn khỏi trùng thì đổi `toList()` thành `toSet()`, muốn chuỗi thì đổi thành `joining(", ")`.

| Muốn trong mỗi nhóm | Collector con | Kiểu giá trị |
| :--- | :--- | :--- |
| Nguyên các phần tử | (không ghi gì) | `List<T>` |
| Đếm | `counting()` | `Long` |
| Tổng | `summingInt(...)`, `summingLong(...)` | `Integer`, `Long` |
| Trung bình | `averagingInt(...)`, `averagingDouble(...)` | `Double` |
| Lớn nhất, nhỏ nhất | `maxBy(...)`, `minBy(...)` | `Optional<T>` |
| Đổi rồi mới gom | `mapping(hàm, collector)` | Tùy collector trong |
| Lọc rồi mới gom | `filtering(điều kiện, collector)` | Tùy collector trong |
| Tất cả thống kê | `summarizingInt(...)` | `IntSummaryStatistics` |

### 3.3. Phần tử lớn nhất của mỗi nhóm

`maxBy` trả về `Optional`, dù trong nhóm chắc chắn có ít nhất một phần tử. Hai cách làm gọn:

```java
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.TreeMap;
import java.util.function.BinaryOperator;
import java.util.stream.Collectors;

record Student(String name, String group, int score) { }

public class Main {
    public static void main(String[] args) {
        List<Student> students = List.of(new Student("An", "12A", 8), new Student("Binh", "12B", 6),
                new Student("Chi", "12A", 9), new Student("Dung", "12B", 7));
        Comparator<Student> byScore = Comparator.comparingInt(Student::score);

        Map<String, Optional<Student>> raw = students.stream()
                .collect(Collectors.groupingBy(Student::group, TreeMap::new, Collectors.maxBy(byScore)));
        System.out.println(raw);

        Map<String, String> names = students.stream()                    // cách 1: làm xong thì mở hộp
                .collect(Collectors.groupingBy(Student::group, TreeMap::new,
                        Collectors.collectingAndThen(Collectors.maxBy(byScore), o -> o.orElseThrow().name())));
        System.out.println(names);

        Map<String, Student> best = students.stream()                    // cách 2: toMap, trùng thì giữ người giỏi hơn
                .collect(Collectors.toMap(Student::group, s -> s, BinaryOperator.maxBy(byScore), TreeMap::new));
        System.out.println(best);
    }
}
```

**Kết quả:**

```text
{12A=Optional[Student[name=Chi, group=12A, score=9]], 12B=Optional[Student[name=Dung, group=12B, score=7]]}
{12A=Chi, 12B=Dung}
{12A=Student[name=Chi, group=12A, score=9], 12B=Student[name=Dung, group=12B, score=7]}
```

`collectingAndThen(gom, rồi làm thêm)` là "gom xong thì xử lý kết quả một lần nữa". Để ý `groupingBy` ba tham số: khóa, **loại Map**, collector con. Loại `Map` nằm **ở giữa**.

> [!TIP]
> Hãy gán kết quả vào **một biến có ghi kiểu** như trên. Đặt thẳng cả dây chuyền có `TreeMap::new` vào trong `System.out.println(...)` thì Java không suy ra được kiểu, và báo một lỗi dài hai chục dòng bắt đầu bằng `inference variable R has incompatible bounds`.

### 3.4. Nhóm trong nhóm

Collector con cũng có thể là một `groupingBy`:

```java
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

record Order(String city, String month, int total) { }

record Key(String city, String month) { }

public class Main {
    public static void main(String[] args) {
        List<Order> orders = List.of(new Order("HCM", "01", 100), new Order("HCM", "02", 150),
                new Order("HN", "01", 80), new Order("HCM", "01", 70));

        Map<String, Map<String, Integer>> nested = orders.stream()
                .collect(Collectors.groupingBy(Order::city, TreeMap::new,
                        Collectors.groupingBy(Order::month, TreeMap::new, Collectors.summingInt(Order::total))));
        System.out.println(nested);
        System.out.println(nested.get("HCM").get("01"));

        Map<Key, Integer> flat = orders.stream()                          // một tầng, khóa ghép
                .collect(Collectors.groupingBy(o -> new Key(o.city(), o.month()), Collectors.summingInt(Order::total)));
        System.out.println(flat.get(new Key("HN", "01")));
    }
}
```

**Kết quả:**

```text
{HCM={01=170, 02=150}, HN={01=80}}
170
80
```

Hai tầng thì đọc tốt khi in thành bảng. Còn **khóa ghép bằng `record`** thì gọn hơn khi tra cứu, và đúng nghĩa `GROUP BY city, month`. `record` có sẵn `equals` và `hashCode` nên làm khóa rất an toàn.

---

## 4. partitioningBy: chia đúng hai ngăn

```java
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        List<Integer> scores = List.of(8, 3, 9, 4, 10);

        Map<Boolean, List<Integer>> parts = scores.stream().collect(Collectors.partitioningBy(s -> s >= 5));
        System.out.println("pass " + parts.get(true) + ", fail " + parts.get(false));

        System.out.println(scores.stream().collect(Collectors.partitioningBy(s -> s >= 5, Collectors.counting())));

        System.out.println("partitioning: " + List.of(8, 9).stream().collect(Collectors.partitioningBy(s -> s >= 5)));
        System.out.println("grouping    : " + List.of(8, 9).stream().collect(Collectors.groupingBy(s -> s >= 5)));
    }
}
```

**Kết quả:**

```text
pass [8, 9, 10], fail [3, 4]
{false=2, true=3}
partitioning: {false=[], true=[8, 9]}
grouping    : {true=[8, 9]}
```

Khác với `groupingBy` ở hai dòng cuối: `partitioningBy` **luôn có đủ hai ngăn**, dù một ngăn rỗng. Nhờ vậy `parts.get(false)` không bao giờ là `null`.

---

## 5. Từ SQL sang stream

*Thành phố nào có tổng tiền đơn đã thanh toán trên 100, xếp từ cao xuống thấp, lấy 2 thành phố đầu.*

```sql
SELECT city, SUM(total) AS revenue
FROM orders
WHERE paid = TRUE
GROUP BY city
HAVING SUM(total) > 100
ORDER BY revenue DESC
LIMIT 2;
```

```java
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

record Order(String city, int total, boolean paid) { }

public class Main {
    public static void main(String[] args) {
        List<Order> orders = List.of(new Order("HCM", 90, true), new Order("HN", 200, true),
                new Order("HCM", 60, true), new Order("DN", 500, false), new Order("DN", 40, true),
                new Order("CT", 120, true), new Order("HN", 30, true));

        orders.stream()
                .filter(Order::paid)                                                          // WHERE
                .collect(Collectors.groupingBy(Order::city, Collectors.summingInt(Order::total)))   // GROUP BY, SUM
                .entrySet().stream()                                                          // mở một stream mới
                .filter(e -> e.getValue() > 100)                                              // HAVING
                .sorted(Map.Entry.<String, Integer>comparingByValue().reversed())             // ORDER BY ... DESC
                .limit(2)                                                                     // LIMIT
                .forEach(e -> System.out.println(e.getKey() + " " + e.getValue()));           // SELECT
    }
}
```

**Kết quả:**

```text
HN 230
HCM 150
```

![Từng mệnh đề SQL khớp với một thao tác của stream](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/07-sql.png)

Điểm mấu chốt: `groupingBy` là thao tác **kết thúc**, cho ra một `Map`. Muốn lọc và sắp theo kết quả nhóm thì **mở stream thứ hai** từ `entrySet()`.

`Map.Entry.<String, Integer>comparingByValue().reversed()` phải ghi kiểu ra vì cùng lý do ở [bài 3, mục 4.4](./03-method-references.md#44-cái-bẫy-reversed-với-lambda). Không muốn viết vậy thì: `comparingByValue(Comparator.reverseOrder())`.

> [!WARNING]
> Biết làm bằng stream không có nghĩa là nên làm. Dữ liệu nằm trong database thì hãy để **database nhóm**, chỉ kéo về vài dòng kết quả. Kéo một triệu đơn hàng về Java để `groupingBy` là cách nhanh nhất làm sập máy chủ.

---

## 6. Những collector ít gặp hơn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. teeing: hai câu trả lời trong một lần duyệt

```java
import java.util.List;
import java.util.stream.Collectors;

record Range(int min, int max) { }

public class Main {
    public static void main(String[] args) {
        Range r = List.of(7, 2, 9, 4).stream().collect(Collectors.teeing(
                Collectors.minBy(Integer::compare),
                Collectors.maxBy(Integer::compare),
                (min, max) -> new Range(min.orElseThrow(), max.orElseThrow())));
        System.out.println(r);
    }
}
```

**Kết quả:**

```text
Range[min=2, max=9]
```

Giống ống nước chữ T: mỗi phần tử chảy vào cả hai collector, cuối cùng một hàm gộp hai kết quả. Có từ Java 12.

### 6.2. filtering khác filter đứng ngoài

```java
import java.util.List;
import java.util.TreeMap;
import java.util.stream.Collectors;

record Student(String group, int score) { }

public class Main {
    public static void main(String[] args) {
        List<Student> s = List.of(new Student("12A", 9), new Student("12A", 4), new Student("12B", 3));

        System.out.println("filter outside: " + s.stream().filter(x -> x.score() >= 8)
                .collect(Collectors.groupingBy(Student::group, TreeMap::new, Collectors.counting())));
        System.out.println("filtering     : " + s.stream()
                .collect(Collectors.groupingBy(Student::group, TreeMap::new,
                        Collectors.filtering(x -> x.score() >= 8, Collectors.counting()))));
    }
}
```

**Kết quả:**

```text
filter outside: {12A=1}
filtering     : {12A=1, 12B=0}
```

Lọc trước khi chia ngăn thì lớp 12B **biến mất**. Lọc trong ngăn thì 12B vẫn có mặt với số 0. Báo cáo "mỗi lớp có mấy học sinh giỏi" thường cần cách thứ hai.

### 6.3. Tự viết collector

Mọi collector có bốn phần: tạo chỗ chứa, bỏ một phần tử vào, gộp hai chỗ chứa (khi chạy song song), và hoàn thiện.

```java
import java.util.List;
import java.util.StringJoiner;
import java.util.stream.Collector;

public class Main {
    static final Collector<String, StringJoiner, String> BULLETS = Collector.of(
            () -> new StringJoiner("\n- ", "- ", ""),     // tạo chỗ chứa
            StringJoiner::add,                            // bỏ một phần tử vào
            StringJoiner::merge,                          // gộp hai chỗ chứa
            StringJoiner::toString);                      // hoàn thiện

    public static void main(String[] args) {
        System.out.println(List.of("milk", "eggs", "bread").stream().collect(BULLETS));
    }
}
```

**Kết quả:**

```text
- milk
- eggs
- bread
```

Trong thực tế rất hiếm khi phải tự viết. Biết bốn phần này để hiểu những cái có sẵn hoạt động thế nào.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Đếm ra kiểu gì?

```java
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        Map<String, Long> count = List.of("a", "b", "a").stream()
                .collect(Collectors.groupingBy(s -> s, Collectors.counting()));
        System.out.println(count.get("a").equals(2));
        System.out.println(count.get("a").equals(2L));
        System.out.println(count.get("z"));
    }
}
```

**Kết quả:**

```text
false
true
null
```

`counting()` cho `Long`. So `Long` với `Integer` bằng `equals` luôn là `false`, dù cùng giá trị 2. Khóa không có thì là `null`, không phải 0: hãy dùng `getOrDefault("z", 0L)`.

### 7.2. Nhóm theo độ dài

```java
import java.util.List;
import java.util.TreeMap;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        TreeMap<Integer, String> result = List.of("tea", "milk", "egg", "rice", "tea").stream()
                .collect(Collectors.groupingBy(String::length, TreeMap::new, Collectors.joining("+")));
        System.out.println(result);
    }
}
```

**Kết quả:**

```text
{3=tea+egg+tea, 4=milk+rice}
```

Thứ tự trong mỗi ngăn đúng theo thứ tự xuất hiện. `groupingBy` không bỏ trùng, nên `tea` có hai lần.

### 7.3. joining với danh sách rỗng

```java
import java.util.List;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        System.out.println(List.<String>of().stream().collect(Collectors.joining(", ", "[", "]")));
        System.out.println(List.<String>of().stream().collect(Collectors.joining(", ")).isEmpty());
        System.out.println(List.<Integer>of().stream().collect(Collectors.averagingInt(n -> n)));
    }
}
```

**Kết quả:**

```text
[]
true
0.0
```

Rỗng thì phần đầu và phần cuối vẫn có. `averagingInt` của rỗng là `0.0`, khác với `average()` của `IntStream`, vốn trả về `OptionalDouble` rỗng. Trung bình bằng 0 và **không có dữ liệu** là hai chuyện khác nhau, nên cẩn thận khi làm báo cáo.

---

## 8. Ví dụ tổng hợp: báo cáo quán trà sữa

```java
import java.util.Comparator;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.TreeSet;
import java.util.function.BinaryOperator;
import java.util.stream.Collectors;

record Line(String day, String customer, String drink, int quantity, int price) {
    int amount() {
        return quantity * price;
    }

    static Line parse(String s) {
        String[] p = s.split(",");
        return new Line(p[0], p[1], p[2], Integer.parseInt(p[3]), Integer.parseInt(p[4]));
    }
}

public class Main {
    public static void main(String[] args) {
        List<Line> lines = """
                Mon,An,matcha,2,45
                Mon,Binh,tea,1,15
                Tue,An,tea,3,15
                Tue,Chi,latte,1,40
                Tue,Binh,matcha,1,45
                Wed,Chi,matcha,4,45
                Wed,An,latte,1,40
                """.lines().map(Line::parse).toList();

        System.out.println("1. Revenue per day");
        lines.stream()
                .collect(Collectors.groupingBy(Line::day, LinkedHashMap::new, Collectors.summingInt(Line::amount)))
                .forEach((day, sum) -> System.out.println("   " + day + " " + "#".repeat(sum / 20) + " " + sum));

        System.out.println("2. Best sellers");
        lines.stream()
                .collect(Collectors.groupingBy(Line::drink, Collectors.summingInt(Line::quantity)))
                .entrySet().stream()
                .sorted(Map.Entry.<String, Integer>comparingByValue().reversed().thenComparing(Map.Entry.comparingByKey()))
                .limit(2)
                .forEach(e -> System.out.println("   " + e.getKey() + " x" + e.getValue()));

        System.out.println("3. What each customer drinks");
        lines.stream()
                .collect(Collectors.groupingBy(Line::customer, TreeMap::new,
                        Collectors.mapping(Line::drink, Collectors.toCollection(TreeSet::new))))
                .forEach((c, drinks) -> System.out.println("   " + c + " " + drinks));

        System.out.println("4. Biggest line of each day");
        lines.stream()
                .collect(Collectors.toMap(Line::day, l -> l,
                        BinaryOperator.maxBy(Comparator.comparingInt(Line::amount)), LinkedHashMap::new))
                .values()
                .forEach(l -> System.out.println("   " + l.day() + " " + l.customer() + " " + l.amount()));

        Map<Boolean, Long> vip = lines.stream()
                .collect(Collectors.groupingBy(Line::customer, Collectors.summingInt(Line::amount)))
                .values().stream()
                .collect(Collectors.partitioningBy(total -> total >= 100, Collectors.counting()));
        System.out.println("5. VIP " + vip.get(true) + ", regular " + vip.get(false));
    }
}
```

**Kết quả:**

```text
1. Revenue per day
   Mon ##### 105
   Tue ###### 130
   Wed ########### 220
2. Best sellers
   matcha x7
   tea x4
3. What each customer drinks
   An [latte, matcha, tea]
   Binh [matcha, tea]
   Chi [latte, matcha]
4. Biggest line of each day
   Mon An 90
   Tue An 45
   Wed Chi 180
5. VIP 2, regular 1
```

Năm báo cáo, năm dây chuyền độc lập, cùng một khuôn: **chia theo gì, trong mỗi ngăn làm gì, rồi sắp và in**. Báo cáo 1 và 4 dùng `LinkedHashMap` để các ngày hiện đúng thứ tự xuất hiện, vì xếp theo bảng chữ cái thì `Mon, Tue, Wed` chỉ tình cờ đúng.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `toMap` hai tham số khi khóa có thể trùng | `IllegalStateException: Duplicate key`. Thêm hàm gộp |
| 2 | `toMap` với giá trị `null` | `NullPointerException` |
| 3 | `groupingBy` với khóa `null` | `NullPointerException`. Lọc trước, hoặc đổi `null` thành `"unknown"` |
| 4 | Mong `groupingBy` giữ thứ tự | Mặc định là `HashMap`. Đưa `TreeMap::new` hoặc `LinkedHashMap::new` |
| 5 | Đặt loại `Map` sai chỗ | `groupingBy(khóa, TreeMap::new, collector)`: ở **giữa** |
| 6 | So kết quả `counting()` với `int` bằng `equals` | Luôn `false`. Nó là `Long` |
| 7 | Đặt thẳng `groupingBy(..., TreeMap::new, ...)` vào `println` | Lỗi suy luận kiểu rất dài. Gán vào biến trước |
| 8 | `joining` trên stream không phải chuỗi | Không biên dịch được. `map(String::valueOf)` trước |
| 9 | Lọc trước rồi thắc mắc sao thiếu nhóm | Dùng `filtering` bên trong |
| 10 | Kéo cả bảng từ database về để nhóm | Để SQL làm |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - `collect(collector)` gom phần tử vào một chỗ chứa. `Collectors` là bộ công thức có sẵn.
> - `joining(dấu ngăn)` nối chuỗi. `toCollection(...)` chọn loại chỗ chứa.
> - **`toMap(khóa, giá trị)`**: khóa trùng thì ném lỗi, trừ khi đưa thêm hàm gộp.
> - **`groupingBy(chia theo gì, trong mỗi ngăn làm gì)`**: `counting`, `summingInt`, `averagingInt`, `mapping`, `maxBy`, hay một `groupingBy` nữa.
> - `partitioningBy` chia đúng hai ngăn `true` và `false`, luôn có đủ cả hai.
> - Lọc hoặc sắp theo kết quả nhóm: mở stream mới từ `entrySet()`.
> - Thứ tự: `TreeMap::new` để xếp theo khóa, `LinkedHashMap::new` để giữ thứ tự gặp.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Đếm chữ

Cho một câu. Đếm mỗi chữ cái xuất hiện mấy lần, không phân biệt hoa thường, bỏ khoảng trắng, kết quả theo bảng chữ cái. Rồi in chữ xuất hiện nhiều nhất.

**Kết quả cần in ra** với câu `Banana and Anna`:

```text
{a=6, b=1, d=1, n=5}
a=6
```

<details>
<summary><b>Gợi ý</b></summary>

`chars()` rồi `mapToObj(c -> (char) c)`. Nhiều nhất: mở stream từ `entrySet()` rồi `max(Map.Entry.comparingByValue())`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        Map<Character, Long> count = "Banana and Anna".toLowerCase().chars()
                .filter(c -> c != ' ')
                .mapToObj(c -> (char) c)
                .collect(Collectors.groupingBy(c -> c, TreeMap::new, Collectors.counting()));
        System.out.println(count);
        System.out.println(count.entrySet().stream().max(Map.Entry.comparingByValue()).orElseThrow());
    }
}
```

</details>

### 11.2. Vừa: Phòng ban

Cho `record Employee(String name, String department, int salary, int age)`. Tính: (a) lương trung bình mỗi phòng, làm tròn, phòng cao nhất trước; (b) tên những người lương cao nhất của mỗi phòng (có thể đồng hạng); (c) mỗi phòng, chia tên thành dưới 30 và từ 30 tuổi.

**Kết quả cần in ra:**

```text
IT 40
HR 23
{HR=[Giang], IT=[Binh, Dung]}
{HR={false=[Chi], true=[Giang]}, IT={false=[Binh], true=[An, Dung]}}
```

<details>
<summary><b>Gợi ý</b></summary>

(b) nhóm theo phòng trước, rồi với mỗi danh sách tìm mức lương cao nhất và lọc những ai bằng mức đó. `collectingAndThen(toList(), hàm)` cho phép làm việc đó ngay trong ngăn. (c) là `partitioningBy` nằm trong `groupingBy`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

record Employee(String name, String department, int salary, int age) { }

public class Main {
    static List<String> topPaid(List<Employee> group) {
        int max = group.stream().mapToInt(Employee::salary).max().orElseThrow();
        return group.stream().filter(e -> e.salary() == max).map(Employee::name).toList();
    }

    public static void main(String[] args) {
        List<Employee> all = List.of(new Employee("An", "IT", 30, 25), new Employee("Binh", "IT", 45, 34),
                new Employee("Chi", "HR", 20, 41), new Employee("Dung", "IT", 45, 29), new Employee("Giang", "HR", 25, 28));

        all.stream()
                .collect(Collectors.groupingBy(Employee::department, Collectors.averagingInt(Employee::salary)))
                .entrySet().stream()
                .sorted(Map.Entry.comparingByValue(Comparator.reverseOrder()))
                .forEach(e -> System.out.println(e.getKey() + " " + Math.round(e.getValue())));

        Map<String, List<String>> top = all.stream()
                .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
                        Collectors.collectingAndThen(Collectors.toList(), Main::topPaid)));
        System.out.println(top);

        Map<String, Map<Boolean, List<String>>> under30 = all.stream()
                .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
                        Collectors.partitioningBy(e -> e.age() < 30, Collectors.mapping(Employee::name, Collectors.toList()))));
        System.out.println(under30);
    }
}
```

`maxBy` chỉ giữ **một** người, nên không dùng được khi có đồng hạng. Tách `topPaid` ra thành phương thức có tên làm cho dây chuyền dễ đọc hơn hẳn.

</details>

### 11.3. Khó: Gợi ý mua kèm

Mỗi đơn hàng là một tập sản phẩm. Tìm các **cặp sản phẩm hay được mua cùng nhau nhất**: với mọi đơn, sinh ra mọi cặp (viết theo thứ tự bảng chữ cái để `pen+book` và `book+pen` là một), đếm, bỏ cặp chỉ gặp một lần, xếp theo số lần giảm dần rồi theo tên. Sau đó viết `recommend(String product)` trả về các món đi kèm.

**Kết quả cần in ra:**

```text
[book+pen=3, bag+pen=2]
buying a pen? also see [book, bag]
buying a ruler? also see []
```

<details>
<summary><b>Gợi ý</b></summary>

Sinh cặp: `flatMap` hai tầng với điều kiện `a.compareTo(b) < 0`, chỉ giữ một chiều. Dùng `record Pair(String a, String b)` làm khóa của `groupingBy`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.stream.Collectors;
import java.util.stream.Stream;

record Pair(String a, String b) {
    boolean has(String product) {
        return a.equals(product) || b.equals(product);
    }

    String other(String product) {
        return a.equals(product) ? b : a;
    }

    @Override
    public String toString() {
        return a + "+" + b;
    }
}

public class Main {
    static Stream<Pair> pairs(Set<String> basket) {
        return basket.stream()
                .flatMap(a -> basket.stream().filter(b -> a.compareTo(b) < 0).map(b -> new Pair(a, b)));
    }

    static List<Map.Entry<Pair, Long>> popular(List<Set<String>> baskets) {
        return baskets.stream()
                .flatMap(Main::pairs)
                .collect(Collectors.groupingBy(p -> p, Collectors.counting()))
                .entrySet().stream()
                .filter(e -> e.getValue() > 1)
                .sorted(Map.Entry.<Pair, Long>comparingByValue().reversed()
                        .thenComparing(e -> e.getKey().toString(), Comparator.naturalOrder()))
                .toList();
    }

    static List<String> recommend(List<Set<String>> baskets, String product) {
        return popular(baskets).stream()
                .map(Map.Entry::getKey)
                .filter(p -> p.has(product))
                .map(p -> p.other(product))
                .toList();
    }

    public static void main(String[] args) {
        List<Set<String>> baskets = List.of(Set.of("pen", "book", "bag"), Set.of("book", "pen"),
                Set.of("bag", "pen"), Set.of("pen", "book", "ruler"), Set.of("ruler"));
        System.out.println(popular(baskets));
        System.out.println("buying a pen? also see " + recommend(baskets, "pen"));
        System.out.println("buying a ruler? also see " + recommend(baskets, "ruler"));
    }
}
```

Đây là bản đơn giản nhất của "khách mua món này cũng mua...". Bài này gom đủ `flatMap`, `groupingBy`, `counting`, stream thứ hai và bộ so sánh nhiều tiêu chí.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> <code>collect</code> là thao tác gì? Nó cần gì?</summary>

Là thao tác kết thúc, cần một `Collector` nói cách gom các phần tử.

</details>

<details>
<summary><b>Câu 2:</b> Gom vào <code>TreeSet</code> thế nào?</summary>

`collect(Collectors.toCollection(TreeSet::new))`. Vừa bỏ trùng vừa xếp thứ tự. Đổi thành `LinkedHashSet::new` thì bỏ trùng mà giữ thứ tự gặp trước.

</details>

<details>
<summary><b>Câu 3:</b> <code>joining(", ", "[", "]")</code> cho ra gì?</summary>

Các chuỗi nối bằng dấu phẩy, nằm trong cặp ngoặc vuông. Ví dụ `[An, Binh, Chi]`. Danh sách rỗng thì ra `[]`.

</details>

<details>
<summary><b>Câu 4:</b> <code>joining</code> yêu cầu phần tử kiểu gì?</summary>

Chuỗi (`CharSequence`). Kiểu khác thì `map(String::valueOf)` trước.

</details>

<details>
<summary><b>Câu 5:</b> <code>toList()</code> và <code>Collectors.toList()</code> khác nhau thế nào?</summary>

`toList()` cho danh sách không sửa được. `Collectors.toList()` không hứa gì về việc sửa được hay không, hiện tại là `ArrayList`.

</details>

### toMap

<details>
<summary><b>Câu 6:</b> <code>toMap</code> hai tham số nhận gì?</summary>

Hàm lấy khóa và hàm lấy giá trị. Ví dụ `toMap(Student::id, Student::name)`: mã số là khóa, tên là giá trị.

</details>

<details>
<summary><b>Câu 7:</b> Hai phần tử trùng khóa thì sao?</summary>

Ném `IllegalStateException`, trừ khi có tham số thứ ba là hàm gộp.

</details>

<details>
<summary><b>Câu 8:</b> Dựng <code>Map</code> tra cứu sách theo mã thế nào?</summary>

`toMap(Book::id, Function.identity())`. Có `Map` rồi thì tra một mã là O(1), thay vì duyệt cả danh sách mỗi lần tìm.

</details>

<details>
<summary><b>Câu 9:</b> Trùng khóa thì cộng dồn, viết thế nào?</summary>

`toMap(khóa, giá trị, Integer::sum)`. Ví dụ mỗi khách có nhiều đơn: `toMap(Order::customer, Order::total, Integer::sum)` ra tổng tiền của từng khách.

</details>

<details>
<summary><b>Câu 10:</b> Giá trị <code>null</code> trong <code>toMap</code> thì sao?</summary>

Ném `NullPointerException`. Đây là hạn chế khá bất ngờ, vì bản thân `HashMap` thì cho `null`. Lọc trước, hoặc dùng vòng `for` với `put`.

</details>

<details>
<summary><b>Câu 11:</b> Muốn kết quả của <code>toMap</code> giữ thứ tự thì làm gì?</summary>

Đưa tham số thứ tư là `LinkedHashMap::new`, và phải có hàm gộp ở vị trí thứ ba.

</details>

### groupingBy

<details>
<summary><b>Câu 12:</b> <code>groupingBy(Order::city)</code> trả về kiểu gì?</summary>

`Map<String, List<Order>>`. Khóa là thành phố, giá trị là danh sách đơn ở đó. Bên trong mặc định là `HashMap`, nên thứ tự các thành phố không cố định.

</details>

<details>
<summary><b>Câu 13:</b> Đếm số phần tử mỗi nhóm thế nào?</summary>

`groupingBy(khóa, Collectors.counting())`. Tương đương `SELECT city, COUNT(*) ... GROUP BY city` trong SQL.

</details>

<details>
<summary><b>Câu 14:</b> Kết quả của <code>counting()</code> là kiểu gì?</summary>

`Long`. Vì vậy khai báo `Map<String, Integer>` sẽ lỗi biên dịch. Muốn `Integer` thì dùng `summingInt(x -> 1)`.

</details>

<details>
<summary><b>Câu 15:</b> Tính tổng tiền theo nhóm thế nào?</summary>

`groupingBy(khóa, Collectors.summingInt(Order::total))`. Tiền lớn thì dùng `summingLong` để khỏi tràn số, còn `BigDecimal` thì dùng `reducing(BigDecimal.ZERO, Order::total, BigDecimal::add)`.

</details>

<details>
<summary><b>Câu 16:</b> Muốn mỗi nhóm chỉ chứa tên thay vì cả đối tượng thì dùng gì?</summary>

`mapping(Person::name, toList())` làm collector con. Ví dụ `groupingBy(Person::city, mapping(Person::name, toList()))` ra `Map<String, List<String>>`.

</details>

<details>
<summary><b>Câu 17:</b> Collector con là gì?</summary>

Collector đặt ở tham số cuối của `groupingBy`, quyết định làm gì với các phần tử trong mỗi nhóm.

</details>

<details>
<summary><b>Câu 18:</b> <code>groupingBy</code> ba tham số có thứ tự thế nào?</summary>

Hàm lấy khóa, loại `Map`, collector con. Ví dụ `groupingBy(Order::city, TreeMap::new, counting())` để các thành phố ra theo thứ tự chữ cái. Hay viết nhầm vì loại `Map` nằm ở **giữa**.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao <code>maxBy</code> trong <code>groupingBy</code> trả về <code>Optional</code>?</summary>

Vì nó được viết cho mọi trường hợp, kể cả không có phần tử nào. Dùng `collectingAndThen` để mở ra.

</details>

<details>
<summary><b>Câu 20:</b> Nhóm theo hai trường cùng lúc thì làm thế nào?</summary>

Dùng một `record` làm khóa ghép, hoặc lồng hai `groupingBy`.

</details>

<details>
<summary><b>Câu 21:</b> Khóa nhóm là <code>null</code> thì sao?</summary>

Ném `NullPointerException`. Phải lọc hoặc thay thế trước. Ví dụ `groupingBy(o -> Objects.requireNonNullElse(o.city(), "unknown"))`.

</details>

### partitioningBy và SQL

<details>
<summary><b>Câu 22:</b> <code>partitioningBy</code> khác <code>groupingBy</code> với điều kiện <code>boolean</code> ở đâu?</summary>

`partitioningBy` luôn có đủ hai khóa `true` và `false`, dù một bên rỗng.

</details>

<details>
<summary><b>Câu 23:</b> <code>HAVING</code> trong SQL tương ứng với gì?</summary>

`filter` trên stream mới mở từ `entrySet()` của kết quả nhóm.

</details>

<details>
<summary><b>Câu 24:</b> <code>WHERE</code> tương ứng với gì?</summary>

`filter` đứng trước `collect`. Lọc trước khi nhóm thì đỡ phải gom những phần tử đằng nào cũng bỏ.

</details>

<details>
<summary><b>Câu 25:</b> Sắp một <code>Map</code> theo giá trị giảm dần thế nào?</summary>

`entrySet().stream().sorted(Map.Entry.comparingByValue(Comparator.reverseOrder()))`.

</details>

<details>
<summary><b>Câu 26:</b> Dữ liệu trong database thì nên nhóm ở đâu?</summary>

Trong database bằng `GROUP BY`, chỉ lấy kết quả về. Kéo một triệu dòng về chỉ để đếm vừa chậm vừa tốn bộ nhớ. Stream hợp với dữ liệu đã nằm sẵn trong bộ nhớ.

</details>

### Đào sâu

<details>
<summary><b>Câu 27:</b> <code>filtering</code> bên trong khác <code>filter</code> bên ngoài thế nào?</summary>

Lọc bên ngoài làm mất hẳn những nhóm không còn phần tử. Lọc bên trong vẫn giữ nhóm với kết quả rỗng hoặc 0.

</details>

<details>
<summary><b>Câu 28:</b> <code>collectingAndThen</code> làm gì?</summary>

Gom xong thì áp dụng thêm một hàm lên kết quả. Ví dụ `collectingAndThen(toList(), List::copyOf)` để danh sách ra đời đã không sửa được.

</details>

<details>
<summary><b>Câu 29:</b> <code>teeing</code> làm gì?</summary>

Đưa mỗi phần tử vào hai collector cùng lúc rồi gộp hai kết quả.

</details>

<details>
<summary><b>Câu 30:</b> Một collector tự viết gồm những phần nào?</summary>

Tạo chỗ chứa, thêm phần tử, gộp hai chỗ chứa, và hoàn thiện kết quả.

</details>

---

| [« Bài 6: Thao tác kết thúc](./06-terminal-operations.md) | [Về đầu trang](#bài-7-gom-và-phân-nhóm-collectors) | [Bài 8: Optional »](./08-optional.md) |
| :--- | :---: | ---: |
