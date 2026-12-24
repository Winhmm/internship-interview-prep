# Bài 4: Dây chuyền xử lý dữ liệu (Stream căn bản)

> **Java Core · Lambda và Stream · Bài 4/9**
>
> "Lấy những đơn đã thanh toán, đổi sang tên khách, bỏ trùng, sắp theo bảng chữ cái." Câu này bạn nói trong ba giây, nhưng viết bằng vòng `for` thì mất mười mấy dòng với hai ba danh sách tạm. **Stream** cho phép viết code gần giống câu nói đó. Bài này xây nền: stream là gì, vì sao nó "lười", và vì sao chỉ dùng được một lần.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu stream là gì, và khác collection ở đâu
- [x] Chỉ ra ba phần của mọi dây chuyền: nguồn, trung gian, kết thúc
- [x] Giải thích được "stream lười" bằng ví dụ chạy thật
- [x] Tạo stream từ `List`, `Map`, mảng, chuỗi, dãy số, file
- [x] Tránh lỗi `stream has already been operated upon or closed`
- [x] Đổi một vòng `for` thành stream theo bốn bước

**Bản đồ bài học:**

```mermaid
mindmap
  root((Stream))
    Ba phần
      Nguồn
      Thao tác trung gian
      Thao tác kết thúc
    Tính chất
      Không chứa dữ liệu
      Không sửa nguồn
      Lười
      Dùng một lần
    Tạo từ đâu
      Collection
      Mảng
      Dãy số
      File
      iterate và generate
    Hai thao tác đầu tiên
      filter
      map
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **băng chuyền trong nhà máy**: trái cây đi qua từng trạm. Trạm không cất gì cả, chỉ xử lý thứ đang đi ngang.
> 2. Khi dạy, cho bốn học sinh đứng thành hàng làm bốn trạm, chuyền tay từng tấm thẻ số. Cả lớp sẽ thấy **từng thẻ đi hết dây chuyền** rồi thẻ sau mới vào.
> 3. Phải tự chạy [mục 3.2](#32-từng-phần-tử-đi-hết-dây-chuyền). Hiểu thứ tự in ở đó là hiểu stream.

> [!NOTE]
> **Kiến thức cần có trước:** ba bài đầu của phần này, và [Collections](../collections/01-overview.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Stream là gì?](#1-stream-là-gì)
2. [Hai thao tác đầu tiên](#2-hai-thao-tác-đầu-tiên)
3. [Stream lười](#3-stream-lười)
4. [Chỉ dùng được một lần](#4-chỉ-dùng-được-một-lần)
5. [Tạo stream từ đâu?](#5-tạo-stream-từ-đâu)
6. [Không đụng vào nguồn](#6-không-đụng-vào-nguồn)
7. [Đổi vòng for thành stream](#7-đổi-vòng-for-thành-stream)
8. [Bên trong dây chuyền](#8-bên-trong-dây-chuyền)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Ví dụ tổng hợp: đọc nhật ký máy chủ](#10-ví-dụ-tổng-hợp-đọc-nhật-ký-máy-chủ)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Xưởng nước cam của anh Vinh ngày trước làm thế này: đổ hết cam ra sàn, nhặt quả hỏng, xếp quả tốt vào **thùng thứ nhất**. Rửa hết thùng thứ nhất, xếp vào **thùng thứ hai**. Ép hết thùng thứ hai, đổ vào **thùng thứ ba**. Sàn xưởng lúc nào cũng đầy thùng.

Anh lắp một **băng chuyền**. Quả cam lăn qua trạm kiểm tra, trạm rửa, trạm ép, rồi rơi thẳng vào chai. Không còn thùng trung gian nào.

Chạy vài hôm, anh nhận ra ba điều thú vị:

1. **Băng chuyền không chứa cam.** Cam nằm ở kho. Băng chỉ chở đi.
2. **Chưa có ai đặt chai ở cuối thì băng không chạy.** Lắp xong đủ các trạm mà chưa ai cần nước cam, thì chẳng quả nào nhúc nhích.
3. **Khách chỉ mua hai chai** thì băng dừng sau hai chai. Không cần rửa cả tấn cam.

Đó là ba tính chất của stream.

![Băng chuyền: cam từ kho đi qua trạm lọc, trạm rửa, trạm ép, rồi vào chai](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/04-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Stream** | Dây chuyền xử lý từng phần tử | Băng chuyền |
| **Nguồn (source)** | Nơi lấy dữ liệu | Kho cam |
| **Thao tác trung gian (intermediate)** | Nhận stream, trả về stream mới | Một trạm trên băng |
| **Thao tác kết thúc (terminal)** | Lấy kết quả ra, và khởi động băng | Người đặt chai ở cuối |
| **Đường ống (pipeline)** | Cả chuỗi từ nguồn tới kết thúc | Toàn bộ dây chuyền |
| **Lười (lazy)** | Chưa ai cần thì chưa làm | Chưa có chai thì băng chưa chạy |
| **Dừng sớm (short-circuit)** | Đủ rồi thì thôi | Đủ hai chai thì tắt máy |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 5.1, 7 | Viết được stream đơn giản |
| **Lần hai** | 3, 4, 5.2, 6, 10 | Hiểu cách stream chạy, tạo stream từ mọi nguồn |
| **Khi ôn phỏng vấn** | 8, 9 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Stream là gì?

### 1.1. Cùng một việc, hai cách viết

*Lấy tên những món dưới 40 nghìn, viết hoa, xếp theo bảng chữ cái.*

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

record Drink(String name, int price) { }

public class Main {
    public static void main(String[] args) {
        List<Drink> menu = List.of(new Drink("matcha", 45), new Drink("tea", 15),
                new Drink("coffee", 25), new Drink("latte", 40), new Drink("juice", 35));

        // Cách 1: vòng for, nói rõ TỪNG BƯỚC máy phải làm
        List<String> cheap = new ArrayList<>();
        for (Drink d : menu) {
            if (d.price() < 40) {
                cheap.add(d.name().toUpperCase());
            }
        }
        Collections.sort(cheap);
        System.out.println(cheap);

        // Cách 2: stream, nói mình MUỐN GÌ
        List<String> result = menu.stream()
                .filter(d -> d.price() < 40)
                .map(d -> d.name().toUpperCase())
                .sorted()
                .toList();
        System.out.println(result);
    }
}
```

**Kết quả:**

```text
[COFFEE, JUICE, TEA]
[COFFEE, JUICE, TEA]
```

Đọc cách 2 từ trên xuống, mỗi dòng một ý, đúng thứ tự của câu yêu cầu. Không có danh sách tạm, không có biến thay đổi.

### 1.2. Mọi dây chuyền đều có ba phần

![Nguồn, các thao tác trung gian, thao tác kết thúc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/04-pipeline.png)

| Phần | Số lượng | Ở ví dụ trên | Đặc điểm |
| :--- | :--- | :--- | :--- |
| **Nguồn** | Đúng một | `menu.stream()` | Lấy dữ liệu từ đâu |
| **Trung gian** | Không, một, hoặc nhiều | `filter`, `map`, `sorted` | Trả về một **stream khác**, nên nối tiếp được |
| **Kết thúc** | Đúng một | `toList()` | Trả về **thứ không phải stream**, và khởi động dây chuyền |

Cách nhận ra: phương thức trả về `Stream` là trung gian. Trả về `List`, `long`, `Optional`, hoặc `void` là kết thúc.

### 1.3. Stream không phải là collection

| | Collection (`List`, `Set`...) | Stream |
| :--- | :--- | :--- |
| Để làm gì | **Cất** dữ liệu | **Xử lý** dữ liệu |
| Có chứa phần tử không | Có | Không, chỉ chở đi |
| Lấy phần tử thứ 3 | `list.get(2)` | Không có |
| Thêm, xóa | Được | Không |
| Duyệt nhiều lần | Được | **Một lần** |
| Có thể vô hạn không | Không | Được |

> [!NOTE]
> Đừng nhầm với `InputStream`, `FileInputStream` trong `java.io`. Đó là dòng **byte** đọc từ file, một chuyện khác, chỉ trùng chữ.

---

## 2. Hai thao tác đầu tiên

### 2.1. filter: giữ lại hay bỏ đi

`filter` nhận một [`Predicate`](./02-functional-interfaces.md). `true` thì cho đi tiếp, `false` thì rơi ra. **Số lượng có thể giảm, kiểu không đổi.**

### 2.2. map: đổi thành thứ khác

`map` nhận một `Function`. Vào một phần tử thì ra đúng một phần tử. **Số lượng giữ nguyên, kiểu có thể đổi.**

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> words = List.of("lambda", "is", "really", "fun");

        List<String> longWords = words.stream()
                .filter(w -> w.length() > 3)      // String vào, String ra, còn 2 phần tử
                .toList();

        List<Integer> lengths = words.stream()
                .map(String::length)              // String vào, Integer ra, vẫn 4 phần tử
                .toList();

        List<String> both = words.stream()
                .filter(w -> w.length() > 3)
                .map(w -> w + ":" + w.length())
                .toList();

        System.out.println(longWords);
        System.out.println(lengths);
        System.out.println(both);
    }
}
```

**Kết quả:**

```text
[lambda, really]
[6, 2, 6, 3]
[lambda:6, really:6]
```

![filter làm giảm số lượng, map làm đổi hình dạng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/04-filter-map.png)

> [!NOTE]
> Chữ `map` ở đây là động từ "ánh xạ", tức là đổi cái này thành cái kia. Không liên quan gì tới `Map` khóa và giá trị.

Chỉ với hai thao tác này, bạn đã viết lại được hơn nửa số vòng `for` trong code hằng ngày. Bài 5 sẽ học đủ bộ còn lại.

---

## 3. Stream lười

### 3.1. Chưa ai cần thì chưa làm

```java
import java.util.List;
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        Stream<Integer> line = List.of(1, 2, 3).stream()
                .map(n -> {
                    System.out.println("  working on " + n);
                    return n * 10;
                });
        System.out.println("the line is built");
        System.out.println("now someone wants the result");
        System.out.println(line.toList());
    }
}
```

**Kết quả:**

```text
the line is built
now someone wants the result
  working on 1
  working on 2
  working on 3
[10, 20, 30]
```

Gọi `map` chỉ là **lắp thêm một trạm**. Không dòng `working on` nào hiện ra cho tới khi `toList()` xuất hiện ở cuối. Quên thao tác kết thúc thì chương trình không báo lỗi, chỉ là **không có gì xảy ra**.

### 3.2. Từng phần tử đi hết dây chuyền

Nhiều người tưởng stream lọc xong **tất cả** rồi mới đổi **tất cả**. Hãy xem thứ tự thật:

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> result = List.of("an", "binh", "chi", "dung").stream()
                .filter(s -> {
                    System.out.println("filter " + s);
                    return s.length() > 2;
                })
                .map(s -> {
                    System.out.println("   map " + s);
                    return s.toUpperCase();
                })
                .toList();
        System.out.println(result);
    }
}
```

**Kết quả:**

```text
filter an
filter binh
   map binh
filter chi
   map chi
filter dung
   map dung
[BINH, CHI, DUNG]
```

`binh` qua `filter` rồi đi **ngay** sang `map`, sau đó mới tới lượt `chi`. Giống quả cam lăn qua hết các trạm, chứ không phải chờ cả tấn cam được lọc xong. Vì vậy không cần thùng trung gian nào.

![Vòng for theo từng công đoạn cần thùng tạm, stream cho từng phần tử đi hết dây chuyền](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/04-lazy.png)

### 3.3. Đủ rồi thì dừng

Hai tính chất trên cộng lại cho một thứ rất hay:

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        String first = List.of("an", "binh", "chi", "dung", "giang").stream()
                .filter(s -> {
                    System.out.println("filter " + s);
                    return s.length() > 2;
                })
                .map(s -> {
                    System.out.println("   map " + s);
                    return s.toUpperCase();
                })
                .findFirst()
                .orElse("nobody");
        System.out.println(first);
    }
}
```

**Kết quả:**

```text
filter an
filter binh
   map binh
BINH
```

Chỉ hai người được xét, dù danh sách có năm. Tìm thấy `BINH` là băng chuyền dừng. Nhờ vậy ta còn làm được cả với nguồn **vô hạn**:

```java
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        System.out.println(Stream.iterate(1, n -> n * 2)       // 1, 2, 4, 8, ... không bao giờ hết
                .filter(n -> n > 100)
                .limit(3)                                      // nhưng chỉ xin ba số
                .toList());
    }
}
```

**Kết quả:**

```text
[128, 256, 512]
```

Bỏ dòng `limit(3)` đi thì chương trình chạy mãi, không bao giờ có kết quả.

---

## 4. Chỉ dùng được một lần

```java
import java.util.List;
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        Stream<String> names = List.of("an", "binh").stream();
        System.out.println(names.count());
        System.out.println(names.toList());
    }
}
```

**Kết quả:**

```text
2
Exception in thread "main" java.lang.IllegalStateException: stream has already been operated upon or closed
	at java.base/java.util.stream.AbstractPipeline.evaluateToArrayNode(AbstractPipeline.java:246)
	at java.base/java.util.stream.ReferencePipeline.toArray(ReferencePipeline.java:616)
...
```

Cam đã đi hết băng chuyền thì không quay lại được. Muốn làm hai việc thì **tạo stream mới** từ nguồn, việc này rất rẻ:

```java
import java.util.List;
import java.util.function.Supplier;
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("an", "binh", "chi");
        System.out.println(names.stream().count());                   // cất List, đừng cất Stream
        System.out.println(names.stream().map(String::length).toList());

        Supplier<Stream<String>> longNames = () -> names.stream().filter(n -> n.length() > 2);
        System.out.println(longNames.get().count() + " " + longNames.get().toList());   // dùng chung phần đầu
    }
}
```

**Kết quả:**

```text
3
[2, 4, 3]
2 [binh, chi]
```

> [!TIP]
> Đừng cất stream vào thuộc tính hay truyền lung tung. Quy tắc dễ nhớ: tạo ra, nối tiếp, kết thúc, **trong cùng một câu lệnh**. Hàm cần trả kết quả thì trả về `List`.

---

## 5. Tạo stream từ đâu?

### 5.1. Những nguồn hay dùng nhất

```java
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.IntStream;
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        System.out.println(List.of("a", "b").stream().toList());                    // List, Set, Queue

        String[] array = {"x", "y", "z"};
        System.out.println(Arrays.stream(array).toList());                          // mảng

        System.out.println(Stream.of(3, 1, 2).sorted().toList());                   // vài giá trị rời

        Map<String, Integer> prices = new TreeMap<>(Map.of("tea", 15, "latte", 40));
        System.out.println(prices.entrySet().stream()                               // Map: đi qua entrySet
                .map(e -> e.getKey() + "=" + e.getValue() + "k").toList());

        System.out.println(IntStream.range(1, 5).boxed().toList());                 // 1 tới 4
        System.out.println(IntStream.rangeClosed(1, 5).boxed().toList());           // 1 tới 5
    }
}
```

**Kết quả:**

```text
[a, b]
[x, y, z]
[1, 2, 3]
[latte=40k, tea=15k]
[1, 2, 3, 4]
[1, 2, 3, 4, 5]
```

`Map` không có `stream()`. Phải đi qua `entrySet()`, `keySet()` hoặc `values()`.

`IntStream.range` thay cho `for (int i = ...)`, khi bạn cần chỉ số:

```java
import java.util.List;
import java.util.stream.IntStream;

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("An", "Binh", "Chi");
        IntStream.range(0, names.size())
                .mapToObj(i -> (i + 1) + ". " + names.get(i))
                .forEach(System.out::println);
    }
}
```

**Kết quả:**

```text
1. An
2. Binh
3. Chi
```

### 5.2. Những nguồn khác

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) throws IOException {
        System.out.println("java".chars().mapToObj(c -> String.valueOf((char) c)).toList());   // từng ký tự
        System.out.println("one\ntwo\n\nthree".lines().filter(s -> !s.isEmpty()).toList());    // từng dòng
        System.out.println(Stream.of("a b c".split(" ")).toList());                            // từng từ

        System.out.println(Stream.iterate(10, n -> n > 0, n -> n - 3).toList());               // giống vòng for
        System.out.println(Stream.generate(() -> "hi").limit(3).toList());                     // lặp một việc
        System.out.println(Stream.concat(Stream.of(1, 2), Stream.of(3)).toList());             // nối hai stream

        Path file = Files.write(Path.of("menu.txt"), List.of("tea 15", "latte 40"));
        try (Stream<String> lines = Files.lines(file)) {                                       // file: phải đóng
            System.out.println(lines.map(String::toUpperCase).toList());
        }
    }
}
```

**Kết quả:**

```text
[j, a, v, a]
[one, two, three]
[a, b, c]
[10, 7, 4, 1]
[hi, hi, hi]
[1, 2, 3]
[TEA 15, LATTE 40]
```

- `chars()` trả về `IntStream` vì ký tự được xem là số. Phải đổi lại bằng `(char) c`.
- `Stream.iterate` có ba tham số: bắt đầu, **điều kiện đi tiếp**, bước nhảy. Đúng ba phần của vòng `for`. Bản hai tham số thì vô hạn.
- `Files.lines` giữ file đang mở, nên phải nằm trong [try-with-resources](../exceptions/05-try-with-resources.md). Nó đọc từng dòng, xử lý được file vài gigabyte mà không đưa hết vào bộ nhớ.

---

## 6. Không đụng vào nguồn

```java
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        List<Integer> numbers = new ArrayList<>(List.of(3, 1, 2));
        List<Integer> sorted = numbers.stream().sorted().toList();
        System.out.println("source " + numbers + ", result " + sorted);

        try {
            sorted.add(4);
        } catch (UnsupportedOperationException e) {
            System.out.println("toList() gives a list that cannot be changed");
        }

        List<Integer> editable = numbers.stream().sorted().collect(Collectors.toCollection(ArrayList::new));
        editable.add(4);
        System.out.println(editable);
    }
}
```

**Kết quả:**

```text
source [3, 1, 2], result [1, 2, 3]
toList() gives a list that cannot be changed
[1, 2, 3, 4]
```

Stream luôn cho ra kết quả **mới**, danh sách gốc y nguyên. Khác với `list.sort(...)`, vốn đổi thẳng danh sách.

| Lấy danh sách bằng | Sửa được không? | Ghi chú |
| :--- | :--- | :--- |
| `.toList()` | Không | Từ Java 16. Dùng mặc định |
| `.collect(Collectors.toList())` | Hiện tại thì được, nhưng tài liệu **không hứa** | Gặp trong code cũ |
| `.collect(Collectors.toCollection(ArrayList::new))` | Được, chắc chắn | Khi cần sửa tiếp |

---

## 7. Đổi vòng for thành stream

### 7.1. Bốn câu hỏi

Nhìn vào vòng `for`, hỏi lần lượt:

1. **Duyệt cái gì?** Đó là nguồn.
2. **Có `if` bỏ qua phần tử không?** Đó là `filter`.
3. **Có đổi phần tử thành thứ khác không?** Đó là `map`.
4. **Cuối cùng lấy ra cái gì?** Đó là thao tác kết thúc.

```java
import java.util.ArrayList;
import java.util.List;

record Order(String customer, int total, boolean paid) { }

public class Main {
    static List<String> before(List<Order> orders) {
        List<String> result = new ArrayList<>();
        for (Order o : orders) {                              // 1. nguồn
            if (o.paid() && o.total() > 100) {                // 2. filter
                String line = o.customer() + " " + o.total();  // 3. map
                result.add(line);                             // 4. toList
            }
        }
        return result;
    }

    static List<String> after(List<Order> orders) {
        return orders.stream()
                .filter(Order::paid)
                .filter(o -> o.total() > 100)
                .map(o -> o.customer() + " " + o.total())
                .toList();
    }

    public static void main(String[] args) {
        List<Order> orders = List.of(new Order("An", 150, true), new Order("Binh", 300, false),
                new Order("Chi", 80, true), new Order("Dung", 220, true));
        System.out.println(before(orders));
        System.out.println(after(orders));
    }
}
```

**Kết quả:**

```text
[An 150, Dung 220]
[An 150, Dung 220]
```

Hai `filter` liên tiếp cũng được, tương đương `&&`, và mỗi dòng một điều kiện thì dễ đọc hơn.

### 7.2. Bảng tra nhanh

| Vòng `for` làm gì | Thao tác |
| :--- | :--- |
| `if (...) continue;` hoặc `if (...) { ... }` | `filter` |
| Tạo thứ mới từ phần tử | `map` |
| `result.add(...)` | `toList()` |
| `count++` | `count()` |
| `sum += ...` | `mapToInt(...).sum()` |
| `if (...) return true;` | `anyMatch` |
| `if (...) return x;` | `filter(...).findFirst()` |
| Tìm lớn nhất, nhỏ nhất | `max`, `min` |
| Hai vòng `for` lồng nhau | `flatMap` |
| Gom vào `Map` theo nhóm | `collect(groupingBy(...))` |

Những dòng dưới sẽ học ở ba bài tiếp theo.

---

## 8. Bên trong dây chuyền

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Các trạm được nối thế nào?

Mỗi thao tác trung gian tạo một đối tượng nhớ hai thứ: **trạm đứng trước nó**, và **việc nó phải làm**. Tới thao tác kết thúc, Java đi ngược từ cuối về đầu, gói các việc lại thành một chuỗi "làm xong thì gọi người kế tiếp", rồi đẩy từng phần tử vào đầu chuỗi. Vì vậy cả dây chuyền mười trạm vẫn chỉ là **một vòng lặp**.

`sorted` là ngoại lệ: nó không thể cho phần tử nào đi tiếp trước khi thấy hết, nên phải gom lại. Chuyện này học ở [bài 5](./05-intermediate-operations.md).

### 8.2. Sửa nguồn lúc đang chạy

```java
import java.util.ArrayList;
import java.util.ConcurrentModificationException;
import java.util.List;
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(List.of("a", "b"));
        Stream<String> line = list.stream();
        list.add("c");                                     // sửa TRƯỚC khi băng chạy
        System.out.println(line.toList());

        try {
            list.stream().forEach(s -> list.remove(s));    // sửa TRONG khi băng chạy
        } catch (ConcurrentModificationException | NullPointerException e) {
            System.out.println(e.getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
[a, b, c]
ConcurrentModificationException
```

Lần đầu, `c` có mặt trong kết quả, vì stream chỉ nhìn vào nguồn khi thao tác kết thúc chạy. Lần sau, đang chạy mà sửa nguồn thì hỏng. Muốn xóa theo điều kiện, dùng `list.removeIf(...)`.

---

## 9. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 9.1. In ra mấy dòng?

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List.of("a", "b", "c").stream().map(s -> {
            System.out.println(s);
            return s;
        });
        System.out.println("done");
    }
}
```

**Kết quả:**

```text
done
```

Không có thao tác kết thúc, nên `map` không chạy lần nào.

### 9.2. Thứ tự

```java
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        Stream.of(1, 2, 3)
                .filter(n -> {
                    System.out.print("F" + n + " ");
                    return n != 2;
                })
                .map(n -> {
                    System.out.print("M" + n + " ");
                    return n;
                })
                .forEach(n -> System.out.print("E" + n + " "));
        System.out.println();
    }
}
```

**Kết quả:**

```text
F1 M1 E1 F2 F3 M3 E3
```

Từng phần tử đi hết đường. Số 2 rơi ra ở `filter` nên không có `M2`, `E2`.

### 9.3. Có vô hạn không?

```java
import java.util.stream.IntStream;

public class Main {
    public static void main(String[] args) {
        System.out.println(IntStream.iterate(1, i -> i + 1)
                .map(i -> i * i)
                .anyMatch(i -> i > 50));
    }
}
```

**Kết quả:**

```text
true
```

Nguồn vô hạn, nhưng `anyMatch` dừng ngay khi gặp 64. Nếu hỏi một điều **không bao giờ đúng** thì chương trình sẽ chạy mãi.

---

## 10. Ví dụ tổng hợp: đọc nhật ký máy chủ

Từ một file log, tìm ba lỗi đầu tiên: chỉ lấy dòng `ERROR`, đổi thành đối tượng, và dừng ngay khi đủ ba lỗi, không đọc hết file.

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.stream.IntStream;
import java.util.stream.Stream;

record LogLine(int number, String time, String level, String message) {
    static LogLine parse(int number, String raw) {
        String[] p = raw.split(" ", 3);
        return new LogLine(number, p[0], p[1], p[2]);
    }
}

public class Main {
    static int read = 0;

    static List<String> firstErrors(Path file, int howMany) throws IOException {
        try (Stream<String> lines = Files.lines(file)) {
            return lines
                    .map(raw -> LogLine.parse(++read, raw))
                    .filter(line -> line.level().equals("ERROR"))
                    .map(line -> "line " + line.number() + " at " + line.time() + ": " + line.message())
                    .limit(howMany)
                    .toList();
        }
    }

    public static void main(String[] args) throws IOException {
        List<String> fake = IntStream.rangeClosed(1, 10_000)
                .mapToObj(i -> "08:%02d:%02d ".formatted(i / 60 % 60, i % 60)
                        + (i % 40 == 0 ? "ERROR payment timeout, order " + i : "INFO request ok"))
                .toList();
        Path file = Files.write(Path.of("server.log"), fake);

        firstErrors(file, 3).forEach(System.out::println);
        System.out.println("lines read: " + read + " of " + fake.size());
    }
}
```

**Kết quả:**

```text
line 40 at 08:00:40: payment timeout, order 40
line 80 at 08:01:20: payment timeout, order 80
line 120 at 08:02:00: payment timeout, order 120
lines read: 120 of 10000
```

File có 10.000 dòng nhưng chỉ 120 dòng được xử lý. Đủ ba lỗi là dừng, và `try-with-resources` đóng file lại. Viết bằng `readAllLines` thì cả file đã nằm trong bộ nhớ từ đầu.

> [!NOTE]
> Biến `read` tăng ngay trong `map` là để **chứng minh** tính lười. Trong code thật, đừng thay đổi thứ gì bên ngoài từ trong stream. Lý do có ở [bài 9](./09-best-practices.md).

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên thao tác kết thúc | Không có gì xảy ra, cũng không báo lỗi |
| 2 | Dùng lại một stream | `IllegalStateException`. Tạo mới từ nguồn |
| 3 | Cất `Stream` vào thuộc tính | Lần gọi thứ hai là hỏng. Cất `List` |
| 4 | Gọi `map.stream()` | Không có. Dùng `map.entrySet().stream()` |
| 5 | Sửa danh sách gốc trong lúc chạy | `ConcurrentModificationException`. Dùng `removeIf` |
| 6 | `add` vào kết quả của `toList()` | `UnsupportedOperationException`. Dùng `toCollection(ArrayList::new)` |
| 7 | Nguồn vô hạn mà không có `limit` | Chạy mãi |
| 8 | Quên đóng `Files.lines` | File bị giữ. Đặt trong `try (...)` |
| 9 | `list.stream().forEach(...)` chỉ để in | Thừa. `list.forEach(...)` là đủ |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - Stream là **dây chuyền xử lý**, không phải chỗ chứa dữ liệu. Nguồn không bị thay đổi.
> - Ba phần: **nguồn**, các thao tác **trung gian** (trả về stream), một thao tác **kết thúc** (trả về kết quả).
> - `filter` giữ hay bỏ, `map` đổi thành thứ khác.
> - **Lười**: chưa có thao tác kết thúc thì chưa làm gì. Từng phần tử đi hết dây chuyền, đủ rồi thì dừng.
> - Mỗi stream dùng **một lần**. Muốn nữa thì tạo lại.
> - Tạo từ `list.stream()`, `Arrays.stream`, `Stream.of`, `IntStream.range`, `map.entrySet().stream()`, `Files.lines`.
> - `toList()` cho danh sách **không sửa được**.

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Ba câu hỏi nhanh

Cho `List<String> words = List.of("sun", "moon", "star", "sky", "planet")`. Viết stream cho từng câu, mỗi câu một dòng:

1. Danh sách độ dài của các từ.
2. Các từ bắt đầu bằng `s`, viết hoa.
3. Có bao nhiêu từ dài hơn 3 chữ.

**Kết quả cần in ra:**

```text
[3, 4, 4, 3, 6]
[SUN, STAR, SKY]
3
```

<details>
<summary><b>Gợi ý</b></summary>

Câu 1 chỉ cần `map`. Câu 2 là `filter` rồi `map`. Câu 3 kết thúc bằng `count()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> words = List.of("sun", "moon", "star", "sky", "planet");

        System.out.println(words.stream().map(String::length).toList());
        System.out.println(words.stream().filter(w -> w.startsWith("s")).map(String::toUpperCase).toList());
        System.out.println(words.stream().filter(w -> w.length() > 3).count());
    }
}
```

</details>

### 13.2. Vừa: Bảng cửu chương và số hoàn hảo

Chỉ dùng stream, không dùng `for` hay `while`: (a) in bảng nhân 7 từ 1 tới 5; (b) tìm các **số hoàn hảo** từ 2 tới 1000, là số bằng tổng các ước nhỏ hơn nó, ví dụ 6 = 1 + 2 + 3.

**Kết quả cần in ra:**

```text
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
7 x 4 = 28
7 x 5 = 35
[6, 28, 496]
```

<details>
<summary><b>Gợi ý</b></summary>

Bắt đầu bằng `IntStream.rangeClosed`. Với câu (b), viết riêng hàm `sumOfDivisors(int n)`, bên trong cũng là một `IntStream` kết thúc bằng `sum()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.stream.IntStream;

public class Main {
    static int sumOfDivisors(int n) {
        return IntStream.rangeClosed(1, n / 2).filter(d -> n % d == 0).sum();
    }

    public static void main(String[] args) {
        IntStream.rangeClosed(1, 5)
                .mapToObj(i -> "7 x " + i + " = " + 7 * i)
                .forEach(System.out::println);

        System.out.println(IntStream.rangeClosed(2, 1000)
                .filter(n -> sumOfDivisors(n) == n)
                .boxed()
                .toList());
    }
}
```

Ước lớn nhất nhỏ hơn `n` không thể vượt quá `n / 2`, nên chỉ cần xét tới đó.

</details>

### 13.3. Khó: Tự viết một dây chuyền lười

Để hiểu tận gốc, viết lớp `Mini<T>` có `of(List)`, `filter`, `map`, `limit`, `toList`. Yêu cầu: lười thật sự (chưa gọi `toList` thì không làm gì), từng phần tử đi hết dây chuyền, và `limit` làm dừng sớm.

**Kết quả cần in ra** với `1..6`, lọc số chẵn, nhân 10, lấy 2 phần tử:

```text
built, nothing has run
filter 1
filter 2
  map 2
filter 3
filter 4
  map 4
[20, 40]
```

<details>
<summary><b>Gợi ý</b></summary>

Dựa trên [`Iterator`](../collections/17-iterator.md): mỗi trạm là một `Iterator` bọc `Iterator` của trạm trước. `hasNext()` của `filter` phải tìm sẵn phần tử hợp lệ kế tiếp.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;

class Mini<T> {
    private final Iterator<T> source;

    private Mini(Iterator<T> source) {
        this.source = source;
    }

    static <T> Mini<T> of(List<T> list) {
        return new Mini<>(list.iterator());
    }

    <R> Mini<R> map(Function<T, R> f) {
        return new Mini<>(new Iterator<R>() {
            public boolean hasNext() {
                return source.hasNext();
            }

            public R next() {
                return f.apply(source.next());
            }
        });
    }

    Mini<T> filter(Predicate<T> p) {
        return new Mini<>(new Iterator<T>() {
            private T ready;
            private boolean found;

            public boolean hasNext() {
                while (!found && source.hasNext()) {
                    ready = source.next();
                    found = p.test(ready);
                }
                return found;
            }

            public T next() {
                hasNext();
                found = false;
                return ready;
            }
        });
    }

    Mini<T> limit(int n) {
        return new Mini<>(new Iterator<T>() {
            private int left = n;

            public boolean hasNext() {
                return left > 0 && source.hasNext();
            }

            public T next() {
                left--;
                return source.next();
            }
        });
    }

    List<T> toList() {
        List<T> result = new ArrayList<>();
        source.forEachRemaining(result::add);
        return result;
    }
}

public class Main {
    public static void main(String[] args) {
        Mini<Integer> line = Mini.of(List.of(1, 2, 3, 4, 5, 6))
                .filter(n -> {
                    System.out.println("filter " + n);
                    return n % 2 == 0;
                })
                .map(n -> {
                    System.out.println("  map " + n);
                    return n * 10;
                })
                .limit(2);
        System.out.println("built, nothing has run");
        System.out.println(line.toList());
    }
}
```

Số 5 và 6 không hề được đụng tới. Bản thật của Java đẩy phần tử từ đầu xuống thay vì kéo từ cuối lên, nhưng tính lười và dừng sớm thì đúng như bạn vừa viết.

</details>

---

## 14. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Stream là gì?</summary>

Một dây chuyền xử lý lần lượt các phần tử lấy từ một nguồn. Nó không chứa dữ liệu.

</details>

<details>
<summary><b>Câu 2:</b> Stream khác <code>List</code> ở những điểm nào?</summary>

Stream không cất phần tử, không lấy theo chỉ số, không thêm xóa được, chỉ duyệt một lần, và có thể vô hạn.

</details>

<details>
<summary><b>Câu 3:</b> Một dây chuyền gồm những phần nào?</summary>

Một nguồn, không hoặc nhiều thao tác trung gian, và một thao tác kết thúc.

</details>

<details>
<summary><b>Câu 4:</b> Làm sao biết một phương thức là trung gian hay kết thúc?</summary>

Nhìn kiểu trả về. Trả về stream là trung gian. Trả về thứ khác hoặc `void` là kết thúc.

</details>

<details>
<summary><b>Câu 5:</b> Stream có làm thay đổi danh sách gốc không?</summary>

Không. Kết quả luôn là thứ mới. Muốn giữ kết quả thì phải nhận lấy: `List<String> names = ...toList();`. Riêng khi `map` sửa thuộc tính của chính phần tử thì đối tượng gốc vẫn bị đổi, nên đừng làm vậy.

</details>

<details>
<summary><b>Câu 6:</b> <code>Stream</code> có liên quan tới <code>InputStream</code> không?</summary>

Không. `InputStream` là dòng byte để đọc dữ liệu, chỉ trùng chữ.

</details>

### filter và map

<details>
<summary><b>Câu 7:</b> <code>filter</code> nhận gì và làm gì?</summary>

Nhận một `Predicate`. Giữ những phần tử cho `true`, bỏ những phần tử cho `false`.

</details>

<details>
<summary><b>Câu 8:</b> <code>map</code> có làm thay đổi số lượng phần tử không?</summary>

Không. Vào một thì ra đúng một, nhưng kiểu có thể đổi. Ví dụ 5 quyển sách qua `map(Book::title)` thì ra 5 tên sách. Muốn số lượng thay đổi thì dùng `filter` (bớt đi) hoặc `flatMap` (nở ra).

</details>

<details>
<summary><b>Câu 9:</b> Chữ <code>map</code> trong stream có liên quan tới <code>Map</code> không?</summary>

Không. Nó nghĩa là ánh xạ, đổi thứ này thành thứ khác. `Map` là lớp lưu cặp khóa và giá trị. Hai thứ chỉ tình cờ trùng một từ tiếng Anh.

</details>

<details>
<summary><b>Câu 10:</b> Hai <code>filter</code> liên tiếp có giống <code>&amp;&amp;</code> không?</summary>

Có, cho cùng kết quả. Viết tách ra thì mỗi điều kiện một dòng, dễ đọc hơn khi điều kiện dài. Tốc độ gần như không khác nhau.

</details>

### Tính lười

<details>
<summary><b>Câu 11:</b> "Stream lười" nghĩa là gì?</summary>

Các thao tác trung gian chỉ được ghi nhớ. Chúng chỉ chạy khi có thao tác kết thúc.

</details>

<details>
<summary><b>Câu 12:</b> Quên thao tác kết thúc thì chuyện gì xảy ra?</summary>

Không có gì chạy, và cũng không có lỗi nào được báo. Đây là một trong những lỗi khó chịu nhất, vì nhìn code thấy đầy đủ mà kết quả thì trống không. Hãy soát xem cuối dây chuyền có `toList()`, `forEach`, `count()` hay chưa.

</details>

<details>
<summary><b>Câu 13:</b> Stream lọc hết rồi mới <code>map</code> hết, hay từng phần tử?</summary>

Từng phần tử đi hết dây chuyền rồi mới tới phần tử sau. Vì vậy khi thêm `peek` để in, bạn thấy các dòng của `filter` và `map` đan xen nhau.

</details>

<details>
<summary><b>Câu 14:</b> Dừng sớm là gì? Cho ví dụ.</summary>

Không xét hết nguồn khi đã đủ kết quả, ví dụ `findFirst`, `anyMatch`, `limit`.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao stream làm việc được với nguồn vô hạn?</summary>

Vì nó lười và biết dừng sớm. Chỉ lấy đúng số phần tử cần dùng.

</details>

### Dùng một lần

<details>
<summary><b>Câu 16:</b> Gọi hai thao tác kết thúc trên cùng một stream thì sao?</summary>

Lần thứ hai ném `IllegalStateException`. Lời nhắn là `stream has already been operated upon or closed`.

</details>

<details>
<summary><b>Câu 17:</b> Muốn dùng lại thì làm thế nào?</summary>

Gọi `list.stream()` lần nữa, hoặc dùng `Supplier<Stream<T>>`.

</details>

<details>
<summary><b>Câu 18:</b> Có nên cất stream làm thuộc tính của lớp không?</summary>

Không, vì nó chỉ dùng được một lần. Hãy cất `List`. Muốn tiện cho người gọi thì viết một phương thức trả về stream mới mỗi lần: `Stream<Book> books() { return list.stream(); }`.

</details>

### Tạo stream

<details>
<summary><b>Câu 19:</b> Tạo stream từ mảng bằng cách nào?</summary>

`Arrays.stream(array)` hoặc `Stream.of(array)` với mảng đối tượng.

</details>

<details>
<summary><b>Câu 20:</b> Tạo stream từ <code>Map</code> thế nào?</summary>

Qua `entrySet().stream()`, `keySet().stream()` hoặc `values().stream()`.

</details>

<details>
<summary><b>Câu 21:</b> <code>IntStream.range(1, 5)</code> gồm những số nào?</summary>

1, 2, 3, 4. Muốn có cả 5 thì dùng `rangeClosed`. Quy tắc "lấy đầu, bỏ cuối" này giống hệt `substring` và vòng `for (int i = 1; i < 5; i++)`.

</details>

<details>
<summary><b>Câu 22:</b> <code>"abc".chars()</code> trả về gì?</summary>

Một `IntStream` gồm mã số của từng ký tự. Muốn in ra chữ thì đổi lại: `"abc".chars().mapToObj(c -> (char) c)`. Quên bước này thì màn hình hiện 97, 98, 99.

</details>

<details>
<summary><b>Câu 23:</b> <code>Stream.iterate</code> hai tham số và ba tham số khác nhau thế nào?</summary>

Hai tham số thì vô hạn. Ba tham số có thêm điều kiện đi tiếp nên tự dừng.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao <code>Files.lines</code> phải nằm trong <code>try (...)</code>?</summary>

Vì nó giữ file đang mở cho tới khi stream được đóng. Các stream mở từ `List` thì không cần đóng, vì chúng không giữ tài nguyên nào của hệ điều hành.

</details>

<details>
<summary><b>Câu 25:</b> Cần chỉ số của phần tử thì làm thế nào?</summary>

Dùng `IntStream.range(0, list.size())` rồi `mapToObj`. Ví dụ `IntStream.range(0, list.size()).mapToObj(i -> (i + 1) + ". " + list.get(i))`.

</details>

### Kết quả và đào sâu

<details>
<summary><b>Câu 26:</b> <code>toList()</code> trả về danh sách sửa được không?</summary>

Không. Gọi `add` sẽ ném `UnsupportedOperationException`. Có từ Java 16. Bản cũ hơn phải viết `collect(Collectors.toList())`.

</details>

<details>
<summary><b>Câu 27:</b> Cần danh sách sửa được thì viết thế nào?</summary>

`collect(Collectors.toCollection(ArrayList::new))`. Hoặc ngắn hơn là bọc lại: `new ArrayList<>(stream.toList())`.

</details>

<details>
<summary><b>Câu 28:</b> Thêm phần tử vào danh sách sau khi gọi <code>stream()</code> nhưng trước thao tác kết thúc thì có được tính không?</summary>

Với `ArrayList` thì có, vì nguồn chỉ được đọc khi thao tác kết thúc chạy.

</details>

<details>
<summary><b>Câu 29:</b> Xóa phần tử của danh sách gốc ngay trong <code>forEach</code> thì sao?</summary>

Hỏng, thường là `ConcurrentModificationException`. Dùng `removeIf`.

</details>

<details>
<summary><b>Câu 30:</b> Dây chuyền mười thao tác có phải là mười vòng lặp không?</summary>

Không. Các việc được nối lại và chạy trong một lượt duyệt, trừ những thao tác như `sorted` phải gom hết trước.

</details>

---

| [« Bài 3: Method reference](./03-method-references.md) | [Về đầu trang](#bài-4-dây-chuyền-xử-lý-dữ-liệu-stream-căn-bản) | [Bài 5: Thao tác trung gian »](./05-intermediate-operations.md) |
| :--- | :---: | ---: |
