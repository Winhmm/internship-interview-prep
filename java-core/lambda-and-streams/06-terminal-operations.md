# Bài 6: Lấy kết quả ra (Terminal Operations)

> **Java Core · Lambda và Stream · Bài 6/9**
>
> Băng chuyền đã lắp xong, giờ cần người đứng ở cuối. Họ muốn gì? Cả danh sách, một con số, một câu trả lời có hay không, hay chỉ phần tử đầu tiên? Mỗi mong muốn là một **thao tác kết thúc**. Bài này học đủ các loại, trong đó có `reduce`, thứ nghe rất hàn lâm nhưng thật ra chỉ là **lăn một quả cầu tuyết**.

**Sau bài này bạn sẽ nắm được:**

- [x] Chọn đúng thao tác kết thúc cho từng câu hỏi
- [x] Dùng `anyMatch`, `allMatch`, `noneMatch`, và biết kết quả với danh sách rỗng
- [x] Dùng `findFirst`, `min`, `max` cùng `Optional`
- [x] Hiểu `reduce` và giá trị khởi đầu
- [x] Tính tổng, trung bình, thống kê bằng stream số
- [x] Tránh bẫy tràn số và chia số nguyên

**Bản đồ bài học:**

```mermaid
mindmap
  root((Thao tác kết thúc))
    Lấy hết
      toList
      toArray
      forEach
    Đếm
      count
    Có hay không
      anyMatch
      allMatch
      noneMatch
    Một phần tử
      findFirst
      min max
    Gộp lại
      reduce
      sum average
      summaryStatistics
    Stream số
      mapToInt
      boxed
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ `reduce` là **quả cầu tuyết**: bắt đầu bằng một nắm tuyết, lăn qua từng phần tử, mỗi lần dính thêm một ít.
> 2. Khi dạy, cho học sinh đứng thành hàng, mỗi em cầm một số. Người đầu nói số của mình, người sau **cộng thêm** rồi nói to kết quả. Người cuối cùng nói ra tổng. Đó là `reduce`.
> 3. Trước khi viết stream, hỏi: "mình muốn cầm **cái gì** về?". Câu trả lời quyết định thao tác cuối cùng.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 4](./04-stream-basics.md) và [Bài 5](./05-intermediate-operations.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Muốn cầm gì về?](#1-muốn-cầm-gì-về)
2. [Lấy hết và đếm](#2-lấy-hết-và-đếm)
3. [Hỏi và tìm](#3-hỏi-và-tìm)
4. [reduce: quả cầu tuyết](#4-reduce-quả-cầu-tuyết)
5. [Stream của số](#5-stream-của-số)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: báo cáo điểm của lớp](#8-ví-dụ-tổng-hợp-báo-cáo-điểm-của-lớp)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Cuối ngày, năm người tới cửa hàng của bà Sáu, ai cũng hỏi về **cùng một chồng hóa đơn**:

- **Kế toán:** "Cho con xin **cả chồng**, con mang về nhập máy."
- **Anh thuế vụ:** "Hôm nay **mấy cái** hóa đơn?"
- **Ông chủ nhà:** "Có hóa đơn nào **trên một triệu** không?" Bà Sáu lật tới tờ thứ ba thì thấy, trả lời "có", khỏi lật tiếp.
- **Con gái:** "Khách nào mua **nhiều nhất** vậy má?"
- **Bà Sáu tự hỏi:** "**Tổng cộng** được bao nhiêu?" Bà bấm máy tính: số 0, cộng tờ một, cộng tờ hai, cộng tờ ba...

Năm câu hỏi, năm loại câu trả lời: một danh sách, một số đếm, một chữ có hoặc không, một tờ hóa đơn, một con số gộp lại.

- Kế toán là **`toList`**.
- Thuế vụ là **`count`**.
- Chủ nhà là **`anyMatch`**, và ông được trả lời sớm.
- Con gái là **`max`**.
- Bà Sáu bấm máy là **`reduce`**.

![Năm người hỏi năm câu về cùng một chồng hóa đơn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/06-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`reduce`** | Gộp dần nhiều phần tử thành một | Lăn quả cầu tuyết |
| **Giá trị khởi đầu (identity)** | Điểm xuất phát, không ảnh hưởng tới kết quả | Số 0 khi cộng, số 1 khi nhân |
| **Bộ tích lũy (accumulator)** | Kết quả tạm đang giữ trong tay | Con số đang hiện trên máy tính |
| **Stream nguyên thủy** | `IntStream`, `LongStream`, `DoubleStream` | Băng chuyền chỉ chở số |
| **Đóng hộp (`boxed`)** | Đổi `IntStream` thành `Stream<Integer>` | Cho đồng xu vào phong bì |
| **`Optional`** | Hộp có thể rỗng | "Khách mua nhiều nhất" của một ngày ế |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 5.1, 5.2 | Lấy được danh sách, số đếm, tổng, câu trả lời có hay không |
| **Lần hai** | 3.2, 3.3, 4, 5.3, 5.4, 8 | Hiểu `reduce`, tránh bẫy với số |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Muốn cầm gì về?

| Muốn | Dùng | Trả về | Dừng sớm? |
| :--- | :--- | :--- | :---: |
| Cả danh sách | `toList()` | `List<T>` | Không |
| Một mảng | `toArray(String[]::new)` | `T[]` | Không |
| Làm gì đó với từng phần tử | `forEach` | `void` | Không |
| Số lượng | `count()` | `long` | Không |
| Có cái nào thỏa không | `anyMatch` | `boolean` | Có |
| Tất cả đều thỏa không | `allMatch` | `boolean` | Có |
| Không cái nào thỏa phải không | `noneMatch` | `boolean` | Có |
| Phần tử đầu tiên | `findFirst()` | `Optional<T>` | Có |
| Lớn nhất, nhỏ nhất | `max`, `min` | `Optional<T>` | Không |
| Gộp thành một | `reduce` | `T` hoặc `Optional<T>` | Không |
| Gom vào `Map`, nhóm, nối chuỗi | `collect` | Tùy | Không |

`collect` lớn tới mức cần một bài riêng, là [bài 7](./07-collectors.md).

---

## 2. Lấy hết và đếm

```java
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("an", "binh", "chi");

        List<String> list = names.stream().map(String::toUpperCase).toList();
        String[] array = names.stream().map(String::toUpperCase).toArray(String[]::new);
        long howMany = names.stream().filter(n -> n.length() > 2).count();

        System.out.println(list);
        System.out.println(Arrays.toString(array));
        System.out.println(howMany);
        names.stream().map(n -> "- " + n).forEach(System.out::println);
    }
}
```

**Kết quả:**

```text
[AN, BINH, CHI]
[AN, BINH, CHI]
2
- an
- binh
- chi
```

- `count()` trả về **`long`**, không phải `int`.
- `toArray()` không tham số trả về `Object[]`, nên hầu như luôn cần `String[]::new`.
- `forEach` là điểm cuối của **việc hiển thị**. Đừng dùng nó để `add` vào một danh sách khác, vì đã có `toList()`.

---

## 3. Hỏi và tìm

### 3.1. anyMatch, allMatch, noneMatch

```java
import java.util.List;

record Bill(String customer, int total, boolean paid) { }

public class Main {
    public static void main(String[] args) {
        List<Bill> bills = List.of(new Bill("An", 300, true), new Bill("Binh", 1200, true), new Bill("Chi", 80, false));

        System.out.println("any over 1000? " + bills.stream().anyMatch(b -> b.total() > 1000));
        System.out.println("all paid?      " + bills.stream().allMatch(Bill::paid));
        System.out.println("none is free?  " + bills.stream().noneMatch(b -> b.total() == 0));
    }
}
```

**Kết quả:**

```text
any over 1000? true
all paid?      false
none is free?  true
```

Cả ba đều dừng ngay khi biết chắc câu trả lời. `anyMatch` dừng ở cái đúng đầu tiên, `allMatch` dừng ở cái sai đầu tiên.

> [!TIP]
> Đừng viết `filter(...).count() > 0` để hỏi "có không". Cách đó đếm hết cả danh sách. `anyMatch` thấy một cái là trả lời.

### 3.2. Với danh sách rỗng

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> empty = List.of();
        System.out.println("any : " + empty.stream().anyMatch(n -> n > 0));
        System.out.println("all : " + empty.stream().allMatch(n -> n > 0));
        System.out.println("none: " + empty.stream().noneMatch(n -> n > 0));
    }
}
```

**Kết quả:**

```text
any : false
all : true
none: true
```

`allMatch` của danh sách rỗng là **`true`**. Nghe lạ, nhưng hợp lý: "tất cả hóa đơn đã trả tiền chưa?", không có hóa đơn nào thì cũng chẳng có cái nào chưa trả. Trong code thật, đây là một cái bẫy: `items.stream().allMatch(Item::inStock)` cho phép đặt một đơn hàng **không có món nào**. Nhớ kiểm tra rỗng riêng.

### 3.3. findFirst, min, max

```java
import java.util.Comparator;
import java.util.List;
import java.util.Optional;

record Bill(String customer, int total) { }

public class Main {
    public static void main(String[] args) {
        List<Bill> bills = List.of(new Bill("An", 300), new Bill("Binh", 1200), new Bill("Chi", 80));

        Optional<Bill> biggest = bills.stream().max(Comparator.comparingInt(Bill::total));
        System.out.println(biggest);
        System.out.println(biggest.map(Bill::customer).orElse("nobody"));

        System.out.println(bills.stream().filter(b -> b.total() < 500).findFirst());
        System.out.println(bills.stream().filter(b -> b.total() > 9999).findFirst());
    }
}
```

**Kết quả:**

```text
Optional[Bill[customer=Binh, total=1200]]
Binh
Optional[Bill[customer=An, total=300]]
Optional.empty
```

Kết quả là `Optional` vì **có thể không có gì**: danh sách rỗng thì ai là lớn nhất? Java bắt bạn nghĩ tới chuyện đó. Cách mở hộp này học kỹ ở [bài 8](./08-optional.md). Tạm thời, `.orElse(giá trị khác)` là đủ dùng.

`max` và `min` **phải** nhận một `Comparator`: "lớn" theo tiêu chí nào? Với số thì viết `max(Comparator.naturalOrder())`, hoặc dùng `IntStream` ở mục 5.

`findAny` giống `findFirst`, nhưng không hứa trả về phần tử đầu tiên. Chỉ khác biệt khi chạy song song.

---

## 4. reduce: quả cầu tuyết

### 4.1. Từ vòng for tới reduce

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> bills = List.of(300, 1200, 80);

        int sum = 0;                                  // 1. điểm xuất phát
        for (int b : bills) {
            sum = sum + b;                            // 2. cách gộp: (đang có, cái mới) -> kết quả mới
        }
        System.out.println(sum);

        int same = bills.stream().reduce(0, (soFar, b) -> {
            System.out.println("  " + soFar + " + " + b);
            return soFar + b;
        });
        System.out.println(same);
    }
}
```

**Kết quả:**

```text
1580
  0 + 300
  300 + 1200
  1500 + 80
1580
```

`reduce` cần đúng hai thứ đã đánh số ở trên: **điểm xuất phát**, và **cách gộp** kết quả đang có với phần tử mới.

![Quả cầu tuyết lăn: 0, rồi 300, rồi 1500, rồi 1580](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/06-reduce.png)

### 4.2. Đổi cách gộp là đổi câu hỏi

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> n = List.of(3, 7, 2);
        System.out.println("sum     " + n.stream().reduce(0, Integer::sum));
        System.out.println("product " + n.stream().reduce(1, (a, b) -> a * b));
        System.out.println("max     " + n.stream().reduce(Integer.MIN_VALUE, Integer::max));
        System.out.println("no start value: " + n.stream().reduce(Integer::sum));
        System.out.println("empty list    : " + List.<Integer>of().stream().reduce(Integer::sum));
    }
}
```

**Kết quả:**

```text
sum     12
product 42
max     7
no start value: Optional[12]
empty list    : Optional.empty
```

Điểm xuất phát phải là giá trị **không ảnh hưởng** tới kết quả: cộng thì 0, nhân thì **1**, tìm lớn nhất thì số nhỏ nhất có thể, nối chuỗi thì `""`. Nhân mà bắt đầu bằng 0 thì ra 0 mãi mãi.

Không đưa điểm xuất phát thì `reduce` lấy phần tử đầu tiên làm nắm tuyết đầu, và trả về `Optional`, vì danh sách rỗng thì không có gì để lấy.

### 4.3. Khi nào dùng reduce?

Ít hơn bạn tưởng. Tổng, lớn nhất, nhỏ nhất, đếm đều đã có sẵn và dễ đọc hơn. `reduce` hợp khi bạn gộp những **đối tượng của riêng mình**:

```java
import java.util.List;

record Money(long amount, String currency) {
    Money plus(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("cannot add " + currency + " and " + other.currency);
        }
        return new Money(amount + other.amount, currency);
    }
}

public class Main {
    public static void main(String[] args) {
        List<Money> cart = List.of(new Money(35_000, "VND"), new Money(20_000, "VND"), new Money(15_000, "VND"));
        System.out.println(cart.stream().reduce(new Money(0, "VND"), Money::plus));
    }
}
```

**Kết quả:**

```text
Money[amount=70000, currency=VND]
```

`BigDecimal` cũng vậy: `prices.stream().reduce(BigDecimal.ZERO, BigDecimal::add)`. Đây là chỗ dùng `reduce` nhiều nhất trong dự án thật, vì tiền bạc không nên tính bằng `double`.

> [!WARNING]
> Đừng dùng `reduce` để nối nhiều chuỗi. Mỗi bước tạo ra một chuỗi mới, chép lại toàn bộ phần cũ, nên càng dài càng chậm. Dùng `Collectors.joining` ở bài 7.

---

## 5. Stream của số

### 5.1. Vì sao có IntStream?

`Stream<Integer>` không có `sum()`, vì `Stream` dùng cho mọi kiểu, mà không phải kiểu nào cũng cộng được. `mapToInt` chuyển sang `IntStream`, một băng chuyền **chỉ chở `int`**, có đủ các phép tính, và không phải đóng hộp.

```java
import java.util.List;

record Item(String name, int price, int quantity) { }

public class Main {
    public static void main(String[] args) {
        List<Item> cart = List.of(new Item("pen", 5, 10), new Item("book", 90, 2), new Item("bag", 250, 1));

        System.out.println("total   " + cart.stream().mapToInt(i -> i.price() * i.quantity()).sum());
        System.out.println("average " + cart.stream().mapToInt(Item::price).average());
        System.out.println("max     " + cart.stream().mapToInt(Item::price).max().getAsInt());
        System.out.println("empty   " + List.<Item>of().stream().mapToInt(Item::price).sum());
        System.out.println("empty   " + List.<Item>of().stream().mapToInt(Item::price).average());
    }
}
```

**Kết quả:**

```text
total   480
average OptionalDouble[115.0]
max     250
empty   0
empty   OptionalDouble.empty
```

- `sum()` của rỗng là 0. `average()`, `max()`, `min()` của rỗng thì không có câu trả lời, nên trả về `OptionalDouble`, `OptionalInt`.
- `max()` ở đây **không cần** `Comparator`, vì số thì ai cũng biết so thế nào.

### 5.2. Một lần duyệt, năm con số

Cần cả lớn nhất, nhỏ nhất, trung bình thì đừng viết ba stream. `summaryStatistics()` đi qua dữ liệu **một lần** và ghi lại đủ năm thứ: số lượng, tổng, nhỏ nhất, trung bình, lớn nhất.

```java
import java.util.IntSummaryStatistics;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        IntSummaryStatistics s = List.of(8, 5, 10, 7).stream().mapToInt(Integer::intValue).summaryStatistics();
        System.out.println(s);
        System.out.println(s.getMax() - s.getMin());
        System.out.printf("%.1f%n", s.getAverage());
    }
}
```

**Kết quả:**

```text
IntSummaryStatistics{count=4, sum=30, min=5, average=7.500000, max=10}
5
7.5
```

Với danh sách rỗng, `getAverage()` là 0, còn `getMax()` là `Integer.MIN_VALUE`, một con số vô nghĩa. Hãy xem `getCount()` trước khi đem in ra.

### 5.3. Đi qua đi lại

![mapToInt sang băng số, boxed hoặc mapToObj quay về băng đối tượng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/06-int-stream.png)

| Từ | Sang | Dùng |
| :--- | :--- | :--- |
| `Stream<T>` | `IntStream` | `mapToInt(...)` |
| `IntStream` | `Stream<Integer>` | `boxed()` |
| `IntStream` | `Stream<R>` | `mapToObj(...)` |
| `IntStream` | `DoubleStream` | `asDoubleStream()`, `mapToDouble(...)` |

Quên đổi về thì gặp lỗi này:

```java
import java.util.List;
import java.util.stream.IntStream;

public class Main {
    public static void main(String[] args) {
        List<String> labels = IntStream.range(0, 3).map(i -> "#" + i).toList();
        System.out.println(labels);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:6: error: incompatible types: bad return type in lambda expression
        List<String> labels = IntStream.range(0, 3).map(i -> "#" + i).toList();
                                                                 ^
    String cannot be converted to int
```

`map` của `IntStream` chỉ biến `int` thành `int`. Muốn ra chuỗi thì phải `mapToObj`.

### 5.4. Hai cái bẫy với số

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> salaries = List.of(1_500_000_000, 1_500_000_000);
        System.out.println("int : " + salaries.stream().mapToInt(s -> s).sum());
        System.out.println("long: " + salaries.stream().mapToLong(s -> s).sum());

        List<Integer> scores = List.of(7, 8);
        System.out.println("wrong average: " + scores.stream().mapToInt(s -> s).sum() / scores.size());
        System.out.println("right average: " + scores.stream().mapToInt(s -> s).average().orElse(0));
    }
}
```

**Kết quả:**

```text
int : -1294967296
long: 3000000000
wrong average: 7
right average: 7.5
```

- `IntStream.sum()` cộng bằng `int`, **tràn trong im lặng** và ra số âm. Tiền, số lượt xem, dung lượng thì dùng `mapToLong`.
- Tự chia `sum() / size()` là chia số nguyên, mất phần lẻ. Dùng `average()`.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. reduce ba tham số

Khi kết quả **khác kiểu** với phần tử, `reduce` có bản ba tham số:

```java
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        int total = Stream.of("an", "binh", "chi")
                .reduce(0, (soFar, s) -> soFar + s.length(), Integer::sum);
        System.out.println(total);
    }
}
```

**Kết quả:**

```text
9
```

Tham số thứ ba, `combiner`, để gộp hai kết quả tạm khi chạy **song song**. Chạy bình thường thì không dùng tới, nhưng vẫn phải viết. `mapToInt(String::length).sum()` dễ đọc hơn nhiều.

### 6.2. reduce và collect khác nhau ở đâu?

| | `reduce` | `collect` |
| :--- | :--- | :--- |
| Mỗi bước | Tạo ra **giá trị mới** | **Bỏ thêm** vào cùng một chỗ chứa |
| Hợp với | Số, `BigDecimal`, đối tượng bất biến | `List`, `Map`, chuỗi dài |

Dùng `reduce` để gom vào một `ArrayList` là sai cách: hoặc tạo lại cả danh sách ở mỗi bước, hoặc sửa đối tượng dùng chung, và hỏng khi chạy song song.

### 6.3. Cách gộp phải thế nào?

Hàm gộp cần có tính **kết hợp**: gộp cặp nào trước cũng ra cùng kết quả, tức là `(a, b), c` giống `a, (b, c)`. Phép cộng thì được. Phép trừ thì không: `(10 - 5) - 2 = 3`, còn `10 - (5 - 2) = 7`. Chạy tuần tự thì chưa thấy sai, chạy song song thì kết quả nhảy lung tung.

### 6.4. forEach và forEachOrdered

Chạy tuần tự thì như nhau. Với stream song song, `forEach` không giữ thứ tự, còn `forEachOrdered` thì có.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Hỏi mấy lần?

```java
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        boolean all = Stream.of(2, 4, 5, 6, 8).allMatch(n -> {
            System.out.print(n + " ");
            return n % 2 == 0;
        });
        System.out.println(all);
    }
}
```

**Kết quả:**

```text
2 4 5 false
```

Gặp số 5 là đủ biết "không phải tất cả", khỏi hỏi 6 và 8.

### 7.2. Điểm xuất phát sai

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> temperatures = List.of(-5, -12, -3);
        System.out.println(temperatures.stream().reduce(0, Integer::max));
        System.out.println(temperatures.stream().reduce(Integer::max).get());
    }
}
```

**Kết quả:**

```text
0
-3
```

Toàn số âm mà "lớn nhất" lại ra 0, một nhiệt độ **không hề có** trong danh sách. Số 0 không phải giá trị trung tính của phép tìm lớn nhất.

### 7.3. Phép trừ

```java
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        System.out.println(Stream.of(1, 2, 3).reduce(10, (a, b) -> a - b));
        System.out.println(Stream.of("a", "b", "c").reduce("", (a, b) -> b + a));
    }
}
```

**Kết quả:**

```text
4
cba
```

Dòng đầu: 10 - 1 - 2 - 3 = 4. Dòng hai: mỗi chữ mới được đặt **lên trước**, nên chuỗi bị đảo ngược.

---

## 8. Ví dụ tổng hợp: báo cáo điểm của lớp

```java
import java.util.Comparator;
import java.util.IntSummaryStatistics;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.IntStream;

record Student(String name, int math, int english) {
    double average() {
        return (math + english) / 2.0;
    }
}

public class Main {
    static String bar(int count) {
        return "#".repeat(count);
    }

    static void report(String className, List<Student> list) {
        System.out.println("== " + className);
        if (list.isEmpty()) {
            System.out.println("no students");
            return;
        }

        IntSummaryStatistics math = list.stream().mapToInt(Student::math).summaryStatistics();
        System.out.printf("math: min %d, max %d, average %.2f%n", math.getMin(), math.getMax(), math.getAverage());

        System.out.println("best: " + list.stream()
                .max(Comparator.comparingDouble(Student::average).thenComparing(Student::name, Comparator.reverseOrder()))
                .map(s -> s.name() + " " + s.average())
                .orElseThrow());

        System.out.println("everyone passed math: " + list.stream().allMatch(s -> s.math() >= 5));
        System.out.println("someone got 10      : " + list.stream().anyMatch(s -> s.math() == 10 || s.english() == 10));

        System.out.println("need help: " + list.stream()
                .filter(s -> s.average() < 5)
                .map(Student::name)
                .collect(Collectors.joining(", ")));

        IntStream.of(0, 5, 7, 9).forEach(from -> {
            int to = from == 0 ? 5 : from == 9 ? 11 : from + 2;
            long count = list.stream().mapToInt(Student::math).filter(m -> m >= from && m < to).count();
            System.out.printf("%2d-%-2d %s%n", from, to - 1, bar((int) count));
        });
    }

    public static void main(String[] args) {
        report("12A", List.of(new Student("An", 9, 8), new Student("Binh", 4, 5), new Student("Chi", 7, 10),
                new Student("Dung", 8, 6), new Student("Giang", 5, 7), new Student("Hoa", 7, 7)));
        report("12B", List.of());
    }
}
```

**Kết quả:**

```text
== 12A
math: min 4, max 9, average 6.67
best: An 8.5
everyone passed math: false
someone got 10      : true
need help: Binh
 0-4  #
 5-6  #
 7-8  ###
 9-10 #
== 12B
no students
```

Đáng chú ý:

- An và Chi cùng 8,5 điểm. `max` lấy phần tử **lớn nhất**, nên muốn tên đứng trước trong bảng chữ cái thắng thì phải đảo chiều so tên.
- Kiểm tra danh sách rỗng một lần ở đầu. Sau đó `orElseThrow()` là an toàn, và nói rõ: "chắc chắn phải có".
- Mỗi câu hỏi một stream. Duyệt sáu lần một danh sách vài chục phần tử không đáng kể gì so với việc code dễ đọc.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `filter(...).count() > 0` | Đếm hết. Dùng `anyMatch` |
| 2 | Quên rằng `allMatch` của rỗng là `true` | Đơn hàng rỗng lọt qua. Kiểm tra rỗng riêng |
| 3 | `forEach(x -> list.add(x))` | Dùng `toList()` |
| 4 | `sum()` của `IntStream` với số lớn | Tràn trong im lặng. Dùng `mapToLong` |
| 5 | `sum() / size()` | Chia số nguyên. Dùng `average()` |
| 6 | `reduce(0, Integer::max)` | Sai khi toàn số âm |
| 7 | `reduce` để nối chuỗi hoặc gom danh sách | Chậm. Dùng `collect` |
| 8 | `.max().get()` khi có thể rỗng | `NoSuchElementException`. Dùng `orElse` |
| 9 | `IntStream.map(i -> "#" + i)` | Không biên dịch được. Dùng `mapToObj` |
| 10 | Dùng `double` cho tiền | Sai số lẻ. Dùng `long` hoặc `BigDecimal` với `reduce` |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Thao tác kết thúc quyết định **cầm gì về**: danh sách, số đếm, có hay không, một phần tử, hay một giá trị gộp.
> - `anyMatch`, `allMatch`, `noneMatch`, `findFirst` **dừng sớm**. Danh sách rỗng thì `allMatch` là `true`.
> - `max`, `min`, `findFirst` trả về **`Optional`** vì có thể không có gì.
> - **`reduce(khởi đầu, cách gộp)`**: lăn quả cầu tuyết. Khởi đầu phải trung tính: 0 cho cộng, 1 cho nhân.
> - Tính toán với số thì `mapToInt`, `mapToLong`, `mapToDouble` rồi `sum`, `average`, `summaryStatistics`.
> - Coi chừng tràn số với `mapToInt(...).sum()`.
> - Số và đối tượng bất biến thì `reduce`. Danh sách, `Map`, chuỗi thì `collect`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chọn thao tác kết thúc

Với `List<Order> orders`, mỗi `Order` có `total()`, `customer()`, `cancelled()`, chọn thao tác kết thúc và viết trọn câu lệnh:

1. Có đơn nào bị hủy không?
2. Tổng tiền, có thể lên tới hàng chục tỉ.
3. Đơn có giá trị thấp nhất.
4. Tên khách của đơn đầu tiên trên 500.
5. Có đúng là không đơn nào có tổng âm không?

<details>
<summary><b>Gợi ý</b></summary>

Hỏi kiểu của câu trả lời: `boolean`, số, hay một đơn hàng có thể không tồn tại?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `orders.stream().anyMatch(Order::cancelled)`
2. `orders.stream().mapToLong(Order::total).sum()`
3. `orders.stream().min(Comparator.comparingLong(Order::total))`, ra `Optional<Order>`
4. `orders.stream().filter(o -> o.total() > 500).map(Order::customer).findFirst()`
5. `orders.stream().noneMatch(o -> o.total() < 0)`

</details>

### 11.2. Vừa: Kiểm tra mật khẩu và dãy số

Chỉ dùng stream: (a) `isStrong(String)`: từ 8 ký tự, có chữ hoa, có chữ số, không có khoảng trắng; (b) `isPrime(int)`; (c) `isSorted(List<Integer>)`: danh sách có tăng dần không; (d) `factorial(int)` kiểu `BigInteger` bằng `reduce`.

**Kết quả cần in ra:**

```text
true false false
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
true false true
1 15511210043330985984000000
```

<details>
<summary><b>Gợi ý</b></summary>

(b) là số nguyên tố nếu **không có** ước nào từ 2 tới căn bậc hai. (c) so mỗi vị trí với vị trí kế tiếp bằng `IntStream.range(0, size - 1)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.math.BigInteger;
import java.util.List;
import java.util.stream.IntStream;

public class Main {
    static boolean isStrong(String p) {
        return p.length() >= 8
                && p.chars().anyMatch(Character::isUpperCase)
                && p.chars().anyMatch(Character::isDigit)
                && p.chars().noneMatch(Character::isWhitespace);
    }

    static boolean isPrime(int n) {
        return n >= 2 && IntStream.rangeClosed(2, (int) Math.sqrt(n)).noneMatch(d -> n % d == 0);
    }

    static boolean isSorted(List<Integer> a) {
        return IntStream.range(0, a.size() - 1).allMatch(i -> a.get(i) <= a.get(i + 1));
    }

    static BigInteger factorial(int n) {
        return IntStream.rangeClosed(1, n).mapToObj(BigInteger::valueOf).reduce(BigInteger.ONE, BigInteger::multiply);
    }

    public static void main(String[] args) {
        System.out.println(isStrong("Secret2026") + " " + isStrong("Secret 2026") + " " + isStrong("secret2026"));
        System.out.println(IntStream.rangeClosed(1, 30).filter(Main::isPrime).boxed().toList());
        System.out.println(isSorted(List.of(1, 2, 2, 5)) + " " + isSorted(List.of(3, 1)) + " " + isSorted(List.of()));
        System.out.println(factorial(0) + " " + factorial(25));
    }
}
```

Danh sách rỗng được coi là đã sắp xếp, vì `range(0, -1)` rỗng và `allMatch` của rỗng là `true`. Lần này tính chất đó lại đúng ý ta. `0!` ra 1 nhờ điểm xuất phát của phép nhân.

</details>

### 11.3. Khó: Cổ phiếu

Cho giá theo ngày. Chỉ dùng stream: (a) lợi nhuận lớn nhất khi mua một ngày và bán một ngày **sau đó**, không có lời thì 0; (b) chuỗi ngày tăng giá liên tiếp dài nhất; (c) các ngày giá cao hơn trung bình của hai ngày liền trước.

**Kết quả cần in ra:**

```text
best profit 18, falling market 0
longest rise 3
days [3, 4, 6]
```

<details>
<summary><b>Gợi ý</b></summary>

(a) với mỗi ngày bán `j`, tìm giá mua nhỏ nhất trong `0..j-1`. (b) dùng `reduce` hoặc mảng nhỏ giữ hai số: chuỗi hiện tại và dài nhất. Thử viết một `record Run(int now, int best)` bất biến rồi `reduce` ba tham số.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;
import java.util.stream.IntStream;

record Run(int now, int best) {
    Run next(boolean up) {
        int n = up ? now + 1 : 0;
        return new Run(n, Math.max(best, n));
    }
}

public class Main {
    static int bestProfit(List<Integer> p) {
        return IntStream.range(1, p.size())
                .map(j -> p.get(j) - p.subList(0, j).stream().mapToInt(x -> x).min().orElseThrow())
                .filter(profit -> profit > 0)
                .max()
                .orElse(0);
    }

    static int longestRise(List<Integer> p) {
        return IntStream.range(1, p.size()).boxed()
                .reduce(new Run(0, 0), (run, i) -> run.next(p.get(i) > p.get(i - 1)), (a, b) -> {
                    throw new UnsupportedOperationException("sequential only");
                })
                .best();
    }

    static List<Integer> aboveAverage(List<Integer> p) {
        return IntStream.range(2, p.size())
                .filter(i -> p.get(i) > (p.get(i - 1) + p.get(i - 2)) / 2.0)
                .boxed()
                .toList();
    }

    public static void main(String[] args) {
        List<Integer> prices = List.of(70, 62, 65, 71, 74, 68, 80);
        System.out.println("best profit " + bestProfit(prices) + ", falling market " + bestProfit(List.of(9, 7, 3)));
        System.out.println("longest rise " + longestRise(prices));
        System.out.println("days " + aboveAverage(prices));
    }
}
```

Câu (b) làm được, nhưng hãy thật lòng: một vòng `for` với hai biến ở đây **dễ đọc hơn**. Những bài toán mà bước sau phụ thuộc bước trước không phải sở trường của stream. [Bài 9](./09-best-practices.md) sẽ bàn kỹ chuyện khi nào nên thôi.

</details>

---

## 12. Câu hỏi ôn tập

### Tổng quan

<details>
<summary><b>Câu 1:</b> Thao tác kết thúc làm hai việc gì?</summary>

Khởi động dây chuyền và trả về kết quả không phải stream. Mỗi stream có đúng một thao tác kết thúc. Sau nó stream coi như đã dùng xong.

</details>

<details>
<summary><b>Câu 2:</b> <code>count()</code> trả về kiểu gì?</summary>

`long`. Gán vào `int` thì phải ép kiểu: `(int) stream.count()`, hoặc `Math.toIntExact(...)` để được báo khi số quá lớn.

</details>

<details>
<summary><b>Câu 3:</b> Lấy kết quả ra mảng <code>String[]</code> thế nào?</summary>

`toArray(String[]::new)`. Viết `toArray()` trần thì nhận về `Object[]`.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao không nên <code>forEach(x -&gt; list.add(x))</code>?</summary>

Đã có `toList()`. Cách kia thay đổi thứ bên ngoài, dài hơn và hỏng khi chạy song song.

</details>

<details>
<summary><b>Câu 5:</b> Kể các thao tác kết thúc có dừng sớm.</summary>

`anyMatch`, `allMatch`, `noneMatch`, `findFirst`, `findAny`.

</details>

### Hỏi và tìm

<details>
<summary><b>Câu 6:</b> Hỏi "có phần tử nào thỏa không" thì dùng gì?</summary>

`anyMatch`. Không nên dùng `filter(...).count() > 0` vì phải duyệt hết.

</details>

<details>
<summary><b>Câu 7:</b> <code>allMatch</code> với danh sách rỗng cho kết quả gì?</summary>

`true`, vì không có phần tử nào vi phạm. Hỏi "mọi học sinh trong lớp đều đậu?" với lớp không có ai thì không tìm ra ai rớt. Vì vậy khi cần, hãy kiểm tra thêm danh sách có rỗng không.

</details>

<details>
<summary><b>Câu 8:</b> <code>anyMatch</code> với danh sách rỗng cho kết quả gì?</summary>

`false`. Không có phần tử nào thì cũng không có ai thỏa điều kiện. Còn `noneMatch` với danh sách rỗng thì là `true`.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao <code>findFirst</code> trả về <code>Optional</code>?</summary>

Vì có thể không có phần tử nào. Hộp `Optional` buộc bạn phải nghĩ tới trường hợp đó, ví dụ `.orElse(...)` hoặc `.orElseThrow()`.

</details>

<details>
<summary><b>Câu 10:</b> <code>max</code> của <code>Stream&lt;T&gt;</code> cần gì? Của <code>IntStream</code> thì sao?</summary>

`Stream<T>` cần một `Comparator`. `IntStream` không cần gì. Ví dụ `max(Comparator.comparing(Book::price))`. `IntStream` chỉ có số nên tự biết số nào lớn hơn, và trả về `OptionalInt`.

</details>

<details>
<summary><b>Câu 11:</b> <code>findFirst</code> và <code>findAny</code> khác nhau khi nào?</summary>

Khi chạy song song. `findAny` có thể trả về phần tử bất kỳ. Khi chạy tuần tự, thực tế `findAny` cũng trả về phần tử đầu tiên, nhưng Java không hứa điều đó.

</details>

### reduce

<details>
<summary><b>Câu 12:</b> <code>reduce</code> làm gì?</summary>

Gộp dần các phần tử thành một giá trị, mỗi bước kết hợp kết quả đang có với phần tử mới.

</details>

<details>
<summary><b>Câu 13:</b> Điểm xuất phát của <code>reduce</code> phải thỏa điều kiện gì?</summary>

Là giá trị trung tính: gộp với nó không làm đổi kết quả. Phép cộng là 0, phép nhân là 1, nối chuỗi là `""`. Chọn sai thì kết quả luôn lệch đi.

</details>

<details>
<summary><b>Câu 14:</b> Phép nhân thì điểm xuất phát là mấy?</summary>

1. Bắt đầu từ 0 thì nhân với gì cũng ra 0.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao <code>reduce(0, Integer::max)</code> sai?</summary>

Danh sách toàn số âm sẽ cho ra 0, giá trị không có trong danh sách.

</details>

<details>
<summary><b>Câu 16:</b> <code>reduce</code> không có điểm xuất phát trả về gì?</summary>

`Optional`, vì danh sách rỗng thì không có kết quả. Ví dụ `reduce(Integer::max)` trên danh sách rỗng cho hộp rỗng, đúng hơn là bịa ra số 0.

</details>

<details>
<summary><b>Câu 17:</b> Tính tổng một danh sách <code>BigDecimal</code> thế nào?</summary>

`reduce(BigDecimal.ZERO, BigDecimal::add)`. `BigDecimal` không có `sum()` sẵn. Nếu là tiền nằm trong đối tượng thì thêm `map(Order::total)` ở trước.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao không nên nối chuỗi bằng <code>reduce</code>?</summary>

Mỗi bước tạo chuỗi mới và chép lại toàn bộ phần cũ. Dùng `Collectors.joining`.

</details>

<details>
<summary><b>Câu 19:</b> Khi nào dùng <code>reduce</code>, khi nào dùng <code>collect</code>?</summary>

`reduce` cho giá trị bất biến như số. `collect` khi gom vào chỗ chứa như `List`, `Map`, chuỗi.

</details>

<details>
<summary><b>Câu 20:</b> Tham số thứ ba của <code>reduce</code> để làm gì?</summary>

Gộp các kết quả tạm khi chạy song song. Mỗi luồng cộng phần của mình, rồi hàm này cộng các phần lại với nhau. Chạy tuần tự thì nó không được gọi.

</details>

### Stream số

<details>
<summary><b>Câu 21:</b> Vì sao <code>Stream&lt;Integer&gt;</code> không có <code>sum()</code>?</summary>

Vì `Stream<T>` dùng cho mọi kiểu, không phải kiểu nào cũng cộng được. Phải `mapToInt` trước.

</details>

<details>
<summary><b>Câu 22:</b> <code>mapToInt</code> có lợi gì ngoài <code>sum()</code>?</summary>

Không phải đóng hộp, và có sẵn `average`, `max`, `min`, `summaryStatistics`.

</details>

<details>
<summary><b>Câu 23:</b> Đổi <code>IntStream</code> về <code>Stream&lt;Integer&gt;</code> thế nào?</summary>

`boxed()`. Cần thiết khi muốn gom vào danh sách: `IntStream.range(0, 5).boxed().toList()`.

</details>

<details>
<summary><b>Câu 24:</b> <code>map</code> và <code>mapToObj</code> của <code>IntStream</code> khác nhau thế nào?</summary>

`map` biến `int` thành `int`. `mapToObj` biến `int` thành đối tượng.

</details>

<details>
<summary><b>Câu 25:</b> <code>average()</code> trả về gì?</summary>

`OptionalDouble`, vì danh sách rỗng không có trung bình. Lấy giá trị bằng `orElse(0)` hoặc `getAsDouble()`. Khác với `sum()`, vì tổng của không có gì là 0, còn trung bình thì chia cho 0.

</details>

<details>
<summary><b>Câu 26:</b> <code>sum()</code> của stream số rỗng là bao nhiêu?</summary>

0. Đây là giá trị trung tính của phép cộng, nên không cần `Optional`.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao tổng của nhiều số lớn lại ra số âm?</summary>

`IntStream.sum()` cộng bằng `int` và bị tràn. Dùng `mapToLong`.

</details>

<details>
<summary><b>Câu 28:</b> Lấy tổng, trung bình, lớn nhất, nhỏ nhất, số lượng trong một lần duyệt thế nào?</summary>

`summaryStatistics()`. Nó trả về `IntSummaryStatistics`, gọi `getSum()`, `getAverage()`, `getMax()`, `getMin()`, `getCount()`. Danh sách rỗng thì `getMax()` là `Integer.MIN_VALUE`, đừng in thẳng ra màn hình.

</details>

### Đào sâu

<details>
<summary><b>Câu 29:</b> Hàm gộp có tính kết hợp nghĩa là gì?</summary>

Nhóm cặp nào trước cũng cho cùng kết quả. Cộng thì có, trừ thì không.

</details>

<details>
<summary><b>Câu 30:</b> <code>forEach</code> và <code>forEachOrdered</code> khác nhau khi nào?</summary>

Khi chạy song song: `forEach` không giữ thứ tự, `forEachOrdered` giữ.

</details>

---

| [« Bài 5: Thao tác trung gian](./05-intermediate-operations.md) | [Về đầu trang](#bài-6-lấy-kết-quả-ra-terminal-operations) | [Bài 7: Collectors »](./07-collectors.md) |
| :--- | :---: | ---: |
