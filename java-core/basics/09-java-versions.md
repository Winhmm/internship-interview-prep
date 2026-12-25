# Bài 9: Các phiên bản Java (Java Versions)

> **Java Core · Nhập môn · Bài 9/9**
>
> "Em dùng Java mấy? Java 8 có gì mới? Khác gì Java 17?" Câu hỏi khởi động quen thuộc của mọi buổi phỏng vấn. Học thuộc danh sách thì mau quên. Bài này đi theo cách khác: lấy **một bài toán duy nhất**, viết bằng Java 7, rồi viết lại qua từng thời kỳ, để bạn thấy mỗi phiên bản sinh ra để bớt đi nỗi khổ nào.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu chu kỳ phát hành, LTS là gì, nên chọn bản nào
- [x] Kể được điểm chính của Java 8, 11, 17, 21, 25 kèm ví dụ
- [x] Đọc được code viết theo phong cách cũ và mới
- [x] Biết điều gì thay đổi khi nâng cấp phiên bản
- [x] Trả lời gọn gàng câu "Java 8 có gì mới?"

**Bản đồ bài học:**

```mermaid
mindmap
  root((Phiên bản Java))
    Chu kỳ
      6 tháng một bản
      LTS 2 năm một bản
    Java 8
      Lambda và Stream
      Optional
      java.time
      default method
    Java 11
      var
      List.of
      Hàm mới của String
      HttpClient
    Java 17
      Record
      Text block
      switch trả giá trị
      Sealed
    Java 21
      Virtual thread
      Pattern matching
      Sequenced collections
    Java 25
      main gọn
      Scoped values
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ mỗi bản **một chữ**: 8 là *lambda*, 11 là *dọn dẹp*, 17 là *record*, 21 là *virtual thread*, 25 là *gọn*.
> 2. Khi dạy, đưa bản Java 7 ở [mục 2.1](#21-java-7-điểm-xuất-phát) cho học sinh đọc trước, hỏi "chỗ nào thừa?". Các em sẽ tự phát minh lại gần hết những tính năng mới.
> 3. Đi phỏng vấn, đừng liệt kê. Kể hai ba tính năng bạn **đã dùng thật**, kèm lý do.

> [!NOTE]
> **Kiến thức cần có trước:** không bắt buộc, nhưng đã học [Lambda và Stream](../lambda-and-streams/01-lambda-expressions.md) thì dễ theo hơn. Bài này là bản đồ, mỗi tính năng có liên kết tới bài học riêng.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. Phần về Java 22 trở lên được đối chiếu với tài liệu chính thức, không chạy trên JDK 21 được.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chu kỳ phát hành](#1-chu-kỳ-phát-hành)
2. [Một bài toán, sáu thời kỳ](#2-một-bài-toán-sáu-thời-kỳ)
3. [Phong cách cũ và mới đặt cạnh nhau](#3-phong-cách-cũ-và-mới-đặt-cạnh-nhau)
4. [Nâng cấp phiên bản](#4-nâng-cấp-phiên-bản)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Đoán kết quả](#6-đoán-kết-quả)
7. [Ví dụ tổng hợp: làm mới một đoạn code cũ](#7-ví-dụ-tổng-hợp-làm-mới-một-đoạn-code-cũ)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Nhà bà Năm nấu cơm qua ba đời.

Đời bà cố nấu bằng **bếp củi**: nhóm lửa, canh lửa, vần nồi. Cơm ngon, nhưng phải ngồi canh cả tiếng.

Đời bà Năm có **bếp gas**. Vẫn nồi đó, gạo đó, chỉ khỏi nhóm lửa.

Tới đời Tí là **nồi cơm điện**: bấm nút, đi làm việc khác.

Có hai điều đáng để ý. Một, **cách nấu cũ vẫn dùng được**: hôm cúp điện, cả nhà lại nhóm bếp củi, cơm vẫn chín. Hai, sang nhà người khác, có khi họ **vẫn đang dùng bếp gas**, và bạn phải biết dùng.

Java cũng vậy. Code viết từ năm 2004 hầu như vẫn chạy trên JDK mới nhất. Và công ty bạn vào làm có thể vẫn dùng Java 8. Hiểu mỗi đời khác nhau ở đâu thì vào bếp nào cũng nấu được.

![Bếp củi, bếp gas, nồi cơm điện: ba đời cùng nấu một nồi cơm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/09-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **JDK** | Bộ công cụ để viết và chạy Java | Cả gian bếp |
| **LTS** | Long-Term Support, bản được vá lỗi nhiều năm | Mẫu bếp hãng cam kết bảo hành lâu |
| **Preview** | Tính năng cho dùng thử, có thể còn đổi | Hàng trưng bày, chưa bán |
| **Tương thích ngược** | Code cũ chạy được trên bản mới | Nồi cũ đặt vừa bếp mới |
| **Deprecated** | Bị khuyên đừng dùng nữa, có thể bị gỡ | Phụ tùng sắp ngừng sản xuất |
| **JEP** | Bản đề xuất của một tính năng mới | Bản vẽ thiết kế |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 2.3 | Hiểu chu kỳ và hai cột mốc 8, 11 |
| **Lần hai** | 2.4, 2.5, 3 | Viết được code theo phong cách hiện đại |
| **Khi ôn phỏng vấn** | 2.6, 4, 5 | Trả lời câu hỏi về phiên bản và nâng cấp |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chu kỳ phát hành

Từ Java 9 (2017), cứ **sáu tháng** có một bản mới, vào tháng 3 và tháng 9. Trong đó, một số bản được đánh dấu **LTS**, được các hãng vá lỗi bảo mật trong nhiều năm:

| Bản | Năm | LTS | Nhớ một chữ |
| :---: | :---: | :---: | :--- |
| **8** | 2014 | Có | Lambda, Stream |
| 9 tới 10 | 2017, 2018 | Không | Module, `var` |
| **11** | 2018 | Có | Dọn dẹp, tiện ích nhỏ |
| 12 tới 16 | 2019 tới 2021 | Không | Ra dần record, text block |
| **17** | 2021 | Có | Record, sealed |
| 18 tới 20 | 2022, 2023 | Không | UTF-8 mặc định |
| **21** | 2023 | Có | Virtual thread, pattern matching |
| 22 tới 24 | 2024, 2025 | Không | Biến không tên, Stream Gatherers |
| **25** | 9/2025 | Có | Viết gọn, scoped values |
| 26 | 3/2026 | Không | HTTP/3 cho `HttpClient` |
| 27 | 9/2026 | Không | Đối tượng nhỏ hơn, G1 là mặc định ở mọi máy |

Từ bản 17, cứ **hai năm** có một LTS, nên bản LTS kế tiếp dự kiến là 29 vào tháng 9/2027.

![Dòng thời gian các bản LTS: 8, 11, 17, 21, 25](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/09-timeline.png)

**Chọn bản nào?** Dự án mới: LTS mới nhất mà framework hỗ trợ, tức là 21 hoặc 25. Spring Boot 3 và 4 cần ít nhất Java 17. Dự án cũ: theo dự án. Công ty hiếm khi dùng bản không phải LTS, vì chỉ sáu tháng là hết được vá.

---

## 2. Một bài toán, sáu thời kỳ

**Đề:** cho danh sách đơn hàng, lấy tên khách của những đơn trên 50.000 đồng, sắp theo giá giảm dần.

### 2.1. Java 7: điểm xuất phát

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;

public class Main {
    static class Order {
        private final String customer;
        private final int total;

        Order(String customer, int total) {
            this.customer = customer;
            this.total = total;
        }

        String getCustomer() {
            return customer;
        }

        int getTotal() {
            return total;
        }
    }

    public static void main(String[] args) {
        List<Order> orders = Arrays.asList(new Order("An", 90000), new Order("Binh", 30000), new Order("Chi", 120000));
        List<Order> big = new ArrayList<Order>();
        for (Order o : orders) {
            if (o.getTotal() > 50000) {
                big.add(o);
            }
        }
        Collections.sort(big, new Comparator<Order>() {
            @Override
            public int compare(Order a, Order b) {
                return Integer.compare(b.getTotal(), a.getTotal());
            }
        });
        List<String> names = new ArrayList<String>();
        for (Order o : big) {
            names.add(o.getCustomer());
        }
        System.out.println(names);
    }
}
```

**Kết quả:**

```text
[Chi, An]
```

Bốn mươi dòng cho một câu nói. Chỉ có ba ý thật sự: *lọc, sắp, lấy tên*. Phần còn lại là nghi thức.

### 2.2. Java 8: bước ngoặt

Bản quan trọng nhất trong hai mươi năm. Có **lambda** và **Stream**, ba ý thành ba dòng:

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.stream.Collectors;

public class Main {
    static class Order {
        private final String customer;
        private final int total;

        Order(String customer, int total) {
            this.customer = customer;
            this.total = total;
        }

        String getCustomer() {
            return customer;
        }

        int getTotal() {
            return total;
        }
    }

    public static void main(String[] args) {
        List<Order> orders = Arrays.asList(new Order("An", 90000), new Order("Binh", 30000), new Order("Chi", 120000));
        List<String> names = orders.stream()
                .filter(o -> o.getTotal() > 50000)
                .sorted(Comparator.comparingInt(Order::getTotal).reversed())
                .map(Order::getCustomer)
                .collect(Collectors.toList());
        System.out.println(names);
    }
}
```

**Kết quả:**

```text
[Chi, An]
```

| Có gì mới | Giải quyết nỗi khổ nào | Học ở |
| :--- | :--- | :--- |
| **Lambda** | Lớp vô danh dài dòng | [Lambda](../lambda-and-streams/01-lambda-expressions.md) |
| **Stream** | Vòng lặp lồng nhau | [Stream](../lambda-and-streams/04-stream-basics.md) |
| **`Optional`** | `NullPointerException` | [Optional](../lambda-and-streams/08-optional.md) |
| **`java.time`** | `Date` và `Calendar` khó dùng, hay sai | [Ngày giờ](../date-time/01-local-date-and-time.md) |
| **`default` method** | Thêm phương thức vào interface mà không phá code cũ | [Interface](../oop/08-interface.md#5-phương-thức-default-static-và-private) |
| `CompletableFuture` | Ghép nhiều việc chạy nền | [CompletableFuture](../multithreading/07-completable-future.md) |

### 2.3. Java 9 tới 11: dọn dẹp

```java
import java.util.List;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        var prices = Map.of("tea", 30_000, "cake", 50_000);       // var (10), Map.of (9)
        var items = List.of("tea", "cake");                       // List.of (9): bất biến
        for (var item : items) {
            System.out.println(item + " " + prices.get(item));
        }
        System.out.println("  ".isBlank() + " " + "  hi ".strip() + " " + "ab".repeat(3));     // 11
        System.out.println("a\nb\nc".lines().count());                                         // 11
    }
}
```

**Kết quả:**

```text
tea 30000
cake 50000
true hi ababab
3
```

Ngoài ra: `Files.readString` ([File I/O](../file-io/01-paths-and-files.md)), `HttpClient` mới ([HTTP Client](../networking/02-http-client.md)), chạy thẳng `java Main.java` không cần `javac`, công cụ thử nhanh `jshell`. Java 9 còn chia JDK thành **module**.

**`var` không phải kiểu động.** Trình biên dịch vẫn biết chắc kiểu, chỉ là bạn khỏi viết ra. `var x = 5; x = "a";` vẫn là lỗi. Chỉ dùng cho biến cục bộ, và chỉ khi nhìn vế phải là biết ngay kiểu gì.

### 2.4. Java 12 tới 17: viết dữ liệu cho gọn

```java
import java.util.Comparator;
import java.util.List;

public class Main {
    record Order(String customer, int total) {                              // record (16)
    }

    static String level(int total) {
        return switch (total / 50_000) {                                    // switch trả giá trị (14)
            case 0 -> "small";
            case 1 -> "medium";
            default -> "large";
        };
    }

    public static void main(String[] args) {
        var orders = List.of(new Order("An", 90_000), new Order("Binh", 30_000), new Order("Chi", 120_000));
        var names = orders.stream()
                .filter(o -> o.total() > 50_000)
                .sorted(Comparator.comparingInt(Order::total).reversed())
                .map(Order::customer)
                .toList();                                                  // toList (16)
        System.out.println(names);
        String json = """
                {
                  "customer": "%s",
                  "level": "%s"
                }""".formatted(orders.get(0).customer(), level(90_000));    // text block (15)
        System.out.println(json);
        Object o = orders.get(0);
        if (o instanceof Order order && order.total() > 0) {                // pattern matching (16)
            System.out.println(order);
        }
    }
}
```

**Kết quả:**

```text
[Chi, An]
{
  "customer": "An",
  "level": "medium"
}
Order[customer=An, total=90000]
```

Lớp `Order` từ 18 dòng còn **một dòng**. Học ở: [Record](../oop/12-record.md), [Sealed và pattern matching](../oop/13-sealed-and-pattern-matching.md), [Chuỗi](../strings/01-string-basics.md). Thêm một quà nhỏ rất đáng giá (có từ Java 14, bật sẵn từ 15): thông báo `NullPointerException` nói rõ **cái gì** đang `null`.

### 2.5. Java 18 tới 21: đồng thời và mẫu

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.Executors;

public class Main {
    sealed interface Payment permits Cash, Card {
    }

    record Cash(int amount) implements Payment {
    }

    record Card(String number, int amount) implements Payment {
    }

    static String describe(Payment p) {
        return switch (p) {                                                  // switch theo kiểu (21)
            case Cash(int amount) when amount > 1_000_000 -> "big cash";     // tách record (21)
            case Cash c -> "cash " + c.amount();
            case Card(var number, var amount) -> "card ending " + number.substring(number.length() - 4);
        };
    }

    public static void main(String[] args) throws Exception {
        System.out.println(describe(new Cash(20_000)) + ", " + describe(new Card("9704000012345678", 5)));

        List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
        System.out.println(list.getLast() + " " + list.reversed());          // sequenced collections (21)

        try (var pool = Executors.newVirtualThreadPerTaskExecutor()) {       // virtual thread (21)
            var future = pool.submit(() -> Thread.currentThread().isVirtual());
            System.out.println("virtual " + future.get());
        }
    }
}
```

**Kết quả:**

```text
cash 20000, card ending 5678
3 [3, 2, 1]
virtual true
```

Ngôi sao của 21 là [virtual thread](../multithreading/09-virtual-threads.md): mở hàng trăm nghìn luồng mà máy vẫn nhẹ. Từ Java 18, mọi thao tác đọc ghi chữ mặc định dùng **UTF-8**, tiếng Việt trên Windows bớt lỗi hẳn ([Unicode](../strings/06-unicode-and-encoding.md)).

### 2.6. Java 22 tới 27: bớt nghi thức

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Chương trình đầu tiên, viết bằng Java 25:

```text
void main() {
    IO.println("Hello");
}
```

Không `public class`, không `static`, không `String[] args`. Tính năng này tên là *compact source files*, giúp người mới đỡ phải nghe "cái này em cứ chép, mai mốt sẽ hiểu".

| Từ bản | Tính năng | Nói đơn giản |
| :---: | :--- | :--- |
| 22 | Biến không tên `_` | `catch (Exception _)`: nói rõ là không dùng tới |
| 24 | Stream Gatherers | Tự viết thao tác trung gian cho Stream |
| 24 | `synchronized` không còn ghim virtual thread | Bớt một cái bẫy lớn của bản 21 |
| 25 | Viết lệnh trước `super(...)` | Kiểm tra tham số trước khi gọi constructor cha |
| 25 | Scoped values | Chia sẻ dữ liệu trong một luồng, an toàn hơn `ThreadLocal` |
| 25 | `import module java.base;` | Một dòng import cả một nhóm package |
| 26 | `HttpClient` hỗ trợ HTTP/3 | |
| 27 | Đầu đối tượng gọn hơn là mặc định | Mỗi đối tượng bớt vài byte, tự động |

---

## 3. Phong cách cũ và mới đặt cạnh nhau

| Việc | Hay gặp trong code cũ | Nên viết bây giờ |
| :--- | :--- | :--- |
| Lớp chứa dữ liệu | 40 dòng getter, equals, hashCode | `record` |
| Danh sách cố định | `Arrays.asList(...)` | `List.of(...)` |
| Stream ra danh sách | `.collect(Collectors.toList())` | `.toList()` |
| Chuỗi nhiều dòng | `"a\n" + "b\n"` | Text block |
| Kiểm tra kiểu | `instanceof` rồi ép kiểu | `instanceof Order o` |
| Ngày giờ | `new Date()`, `SimpleDateFormat` | `LocalDate`, `DateTimeFormatter` |
| Đọc file | `BufferedReader` với vòng `while` | `Files.readString`, `Files.lines` |
| Đóng tài nguyên | `finally { if (x != null) x.close(); }` | try-with-resources |
| Rẽ nhánh nhiều | `switch` với `break` | `switch` với `->` |

> [!NOTE]
> `.toList()` trả về danh sách **không sửa được**, còn `Collectors.toList()` thường trả về `ArrayList` sửa được. Thay hàng loạt mà không để ý thì có thể gặp `UnsupportedOperationException`.

---

## 4. Nâng cấp phiên bản

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 4.1. Trình biên dịch giữ giúp bạn

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        var items = List.of("tea");
        System.out.println(items);
    }
}
```

```console
$ javac --release 8 Main.java 2>&1 | grep error
Main.java:5: error: cannot find symbol
Main.java:5: error: cannot find symbol
2 errors
$ javac --release 11 Main.java && java Main
[tea]
$ javap -v Main.class | grep major
  major version: 55
```

`--release 8` nghĩa là "chỉ cho dùng những gì có ở Java 8, và tạo file `.class` chạy được trên Java 8". File `.class` ghi số phiên bản: 52 là Java 8, 55 là 11, 61 là 17, 65 là 21, 69 là 25. Công thức: trừ đi 44.

Đem file biên dịch bằng JDK mới sang máy có Java cũ thì gặp lỗi rất nổi tiếng: **`UnsupportedClassVersionError`**. Cách sửa: cài JRE mới hơn trên máy chạy, hoặc hạ `release` trong `pom.xml`.

### 4.2. Lên từ Java 8 hay vướng gì?

| Vướng | Vì sao | Cách xử lý |
| :--- | :--- | :--- |
| `javax.xml.bind` không tìm thấy | Java 11 gỡ các gói Java EE khỏi JDK | Thêm thư viện vào `pom.xml` |
| `InaccessibleObjectException` | Từ 16, JDK chặn thư viện chọc vào phần bên trong bằng reflection | Nâng phiên bản thư viện |
| `javax.*` thành `jakarta.*` | Do Spring Boot 3, không phải do Java | Đổi import |
| Biểu tượng khác khi in ngày, số | Từ 9, dữ liệu vùng miền dùng bộ CLDR | Chỉ định rõ mẫu định dạng |

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. "Java 8 có gì mới?" trả lời ra sao?

> *"Quan trọng nhất là lambda và Stream, cho phép xử lý danh sách bằng cách nói muốn gì thay vì viết vòng lặp. Kèm theo là `Optional` để nói rõ kết quả có thể không có, `java.time` thay cho `Date`, và phương thức `default` trong interface. Trong dự án em hay dùng Stream để chuyển entity sang DTO."*

Câu cuối là câu ghi điểm.

### 5.2. Oracle JDK hay OpenJDK?

OpenJDK là mã nguồn mở. Oracle JDK, Eclipse Temurin, Amazon Corretto, Azul Zulu đều **build từ cùng mã nguồn đó**, khác nhau ở giấy phép và thời gian vá lỗi. Học và làm dự án thì Temurin là lựa chọn an toàn, miễn phí.

### 5.3. Preview là gì, có dùng được không?

Tính năng hoàn chỉnh nhưng còn chờ phản hồi, phải bật bằng `--enable-preview`. Có thể đổi hoặc bị gỡ ở bản sau (String Templates từng có ở 21, 22 rồi bị rút). Không dùng trong sản phẩm thật.

### 5.4. Java 1.8 với Java 8 có khác nhau không?

Là một. Trước đây tên nội bộ có số `1.` đứng trước. Từ Java 9 thì bỏ.

---

## 6. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 6.1. var và kiểu thật

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        var list = new ArrayList<>();
        list.add(1);
        list.add("a");
        var n = 5 / 2.0;
        System.out.println(list + " " + n);
    }
}
```

**Kết quả:**

```text
[1, a] 2.5
```

`new ArrayList<>()` không có gì để suy ra kiểu phần tử, nên thành `ArrayList<Object>`, bỏ gì vào cũng được. Dùng `var` thì phải ghi rõ: `new ArrayList<String>()`.

### 6.2. toList cũ và mới

```java
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        List<String> a = Stream.of("x").collect(Collectors.toList());
        a.add("y");
        List<String> b = Stream.of("x").toList();
        try {
            b.add("y");
        } catch (UnsupportedOperationException e) {
            System.out.println(a + " " + b);
        }
    }
}
```

**Kết quả:**

```text
[x, y] [x]
```

### 6.3. switch mới có rơi xuống không?

```java
public class Main {
    public static void main(String[] args) {
        int day = 1;
        switch (day) {
            case 1:
                System.out.print("old1 ");
            case 2:
                System.out.print("old2 ");
        }
        switch (day) {
            case 1 -> System.out.print("new1 ");
            case 2 -> System.out.print("new2 ");
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
old1 old2 new1
```

Kiểu `:` thiếu `break` thì **rơi xuống** case sau. Kiểu `->` thì không bao giờ.

---

## 7. Ví dụ tổng hợp: làm mới một đoạn code cũ

Chức năng in bảng hóa đơn. Viết theo phong cách Java 7 thì cần getter, constructor dài, `Calendar`, `StringBuilder`, `switch` có `break`. Viết bằng Java 21:

```java
import java.time.LocalDate;
import java.util.List;
import java.util.stream.Collectors;

public class Main {
    enum Status { NEW, PAID, CANCELLED }

    record Invoice(String customer, int amount, Status status, LocalDate date) {
        Invoice {                                                     // kiểm tra ngay khi tạo
            if (amount < 0) {
                throw new IllegalArgumentException("Negative amount");
            }
        }

        String label() {
            return switch (status) {                                  // đủ mọi trường hợp, không cần default
                case NEW -> "waiting";
                case PAID -> "done";
                case CANCELLED -> "cancelled";
            };
        }
    }

    static String report(List<Invoice> invoices) {
        var rows = invoices.stream()
                .filter(i -> i.status() != Status.CANCELLED)
                .map(i -> "%s | %-5s | %,d | %s".formatted(i.date(), i.customer(), i.amount(), i.label()))
                .collect(Collectors.joining("\n"));
        int total = invoices.stream().filter(i -> i.status() == Status.PAID).mapToInt(Invoice::amount).sum();
        return """
                INVOICES
                %s
                Paid: %,d""".formatted(rows, total);
    }

    public static void main(String[] args) {
        System.out.println(report(List.of(
                new Invoice("An", 90_000, Status.PAID, LocalDate.of(2026, 3, 1)),
                new Invoice("Binh", 30_000, Status.CANCELLED, LocalDate.of(2026, 3, 2)),
                new Invoice("Chi", 120_000, Status.NEW, LocalDate.of(2026, 3, 5)))));
    }
}
```

**Kết quả:**

```text
INVOICES
2026-03-01 | An    | 90,000 | done
2026-03-05 | Chi   | 120,000 | waiting
Paid: 90,000
```

Ngắn hơn chỉ là phần nổi. Quan trọng hơn là **khó viết sai hơn**: hóa đơn không sửa được sau khi tạo, thêm một trạng thái mới mà quên xử lý thì không biên dịch được.

---

## 8. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `UnsupportedClassVersionError` | Chạy bằng Java cũ hơn bản đã biên dịch |
| 2 | `release version 21 not supported` | JDK đang dùng thấp hơn 21. Kiểm tra `java -version` và cài đặt IDE |
| 3 | Dùng `var` khắp nơi | Khó đọc: `var x = process(y);` là kiểu gì? |
| 4 | Thay `Collectors.toList()` bằng `toList()` hàng loạt | Danh sách không sửa được nữa |
| 5 | `List.of(null)` | `NullPointerException`. `List.of` không nhận `null` |
| 6 | Dùng tính năng preview cho sản phẩm thật | Bản sau có thể đổi |
| 7 | Học thuộc danh sách tính năng để đi phỏng vấn | Bị hỏi sâu là lộ. Chọn vài cái đã dùng thật |
| 8 | Cài nhiều JDK, terminal và IDE dùng khác bản | Kiểm tra `JAVA_HOME` |

---

## 9. Tóm tắt nhanh

> [!NOTE]
> - Sáu tháng một bản, LTS hiện nay: **8, 11, 17, 21, 25**.
> - **8**: lambda, Stream, Optional, `java.time`, `default` method.
> - **9 tới 11**: `var`, `List.of`, hàm mới của `String`, `HttpClient`, module.
> - **12 tới 17**: record, text block, `switch` trả giá trị, sealed, `instanceof` có mẫu.
> - **18 tới 21**: virtual thread, `switch` theo kiểu, sequenced collections, UTF-8 mặc định.
> - **22 tới 25**: `main` gọn, biến `_`, scoped values.
> - Code cũ chạy được trên bản mới. Chiều ngược lại thì `UnsupportedClassVersionError`.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Tính năng này từ bản nào?

Sắp vào đúng nhóm 8, 11, 17, 21: `Optional`, `record`, `"a".repeat(3)`, virtual thread, `List.of`, text block, `LocalDate`, `list.getLast()`, `sealed`, lambda.

<details>
<summary><b>Gợi ý</b></summary>

Nhóm 11 gồm những gì có từ 9 tới 11, nhóm 17 gồm từ 12 tới 17, và tương tự.

</details>

<details>
<summary><b>Lời giải</b></summary>

| Nhóm | Tính năng |
| :---: | :--- |
| 8 | `Optional`, `LocalDate`, lambda |
| 11 | `"a".repeat(3)`, `List.of` |
| 17 | `record`, text block, `sealed` |
| 21 | Virtual thread, `list.getLast()` |

</details>

### 10.2. Vừa: Viết lại cho hiện đại

Viết lại bằng Java 21, ngắn nhất có thể mà vẫn dễ đọc:

```java
static String shape(Object o) {
    if (o instanceof Circle) {
        Circle c = (Circle) o;
        return "circle " + c.getRadius();
    } else if (o instanceof Square) {
        Square s = (Square) o;
        return "square " + s.getSide();
    }
    return "unknown";
}
```

**Kết quả cần in ra** cho hình tròn 2, hình vuông 3 và chuỗi "x":

```text
circle 2, square 3, unknown
```

<details>
<summary><b>Gợi ý</b></summary>

Hai lớp thành `record`, chuỗi `if` thành `switch` theo kiểu.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    record Circle(int radius) {
    }

    record Square(int side) {
    }

    static String shape(Object o) {
        return switch (o) {
            case Circle(int radius) -> "circle " + radius;
            case Square(int side) -> "square " + side;
            default -> "unknown";
        };
    }

    public static void main(String[] args) {
        System.out.println(shape(new Circle(2)) + ", " + shape(new Square(3)) + ", " + shape("x"));
    }
}
```

</details>

### 10.3. Khó: Máy bạn chạy, máy chủ thì không

Chương trình chạy tốt trên máy bạn. Đưa lên máy chủ thì báo:

```text
java.lang.UnsupportedClassVersionError: Main has been compiled by a more recent version of the Java Runtime
(class file version 65.0), this version of the Java Runtime only recognizes class file versions up to 61.0
```

Máy bạn dùng Java mấy, máy chủ dùng Java mấy? Nêu hai cách sửa, và cách phòng ngừa.

<details>
<summary><b>Gợi ý</b></summary>

Lấy số phiên bản file trừ đi 44.

</details>

<details>
<summary><b>Lời giải</b></summary>

65 trừ 44 là **21** (máy bạn). 61 trừ 44 là **17** (máy chủ).

- Cách 1: cài Java 21 trên máy chủ.
- Cách 2: đặt `<maven.compiler.release>17</maven.compiler.release>` rồi build lại. Code dùng tính năng của 21 thì phải viết lại.
- Phòng ngừa: đóng gói bằng [Docker](../../devops/docker/03-images-and-dockerfile.md), image mang theo luôn phiên bản Java, chạy ở đâu cũng giống nhau.

</details>

---

## 11. Câu hỏi ôn tập

### Chu kỳ

<details>
<summary><b>Câu 1:</b> Java phát hành bản mới bao lâu một lần?</summary>

Sáu tháng, vào tháng 3 và tháng 9, kể từ Java 9. Trước đó phải đợi vài năm một bản.

</details>

<details>
<summary><b>Câu 2:</b> LTS là gì?</summary>

Long-Term Support, bản được vá lỗi và bảo mật nhiều năm. Hiện có 8, 11, 17, 21, 25.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao công ty chỉ dùng bản LTS?</summary>

Bản thường hết được vá sau sáu tháng, khi bản kế tiếp ra. Nâng cấp liên tục thì tốn công và rủi ro.

</details>

<details>
<summary><b>Câu 4:</b> Dự án mới nên chọn Java mấy?</summary>

LTS mới nhất mà framework hỗ trợ, tức 21 hoặc 25. Spring Boot 3 và 4 cần ít nhất 17.

</details>

<details>
<summary><b>Câu 5:</b> Code viết bằng Java 8 có chạy trên Java 21 không?</summary>

Hầu hết là có. Vướng chủ yếu ở các gói Java EE bị gỡ từ bản 11 và thư viện quá cũ.

</details>

<details>
<summary><b>Câu 6:</b> Java 1.8 và Java 8 có khác nhau không?</summary>

Là một. Cách đánh số có `1.` ở trước bị bỏ từ Java 9.

</details>

### Java 8

<details>
<summary><b>Câu 7:</b> Kể năm điểm mới của Java 8?</summary>

Lambda, Stream, `Optional`, `java.time`, phương thức `default` trong interface.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao Java 8 được coi là bước ngoặt?</summary>

Lambda và Stream đổi hẳn cách viết xử lý dữ liệu, từ kể từng bước sang nói mình muốn gì.

</details>

<details>
<summary><b>Câu 9:</b> Phương thức <code>default</code> sinh ra để làm gì?</summary>

Thêm phương thức vào interface có sẵn mà không phá các lớp đang cài đặt nó. Nhờ vậy `List` có thêm được `forEach`, `stream`.

</details>

<details>
<summary><b>Câu 10:</b> <code>java.time</code> thay cho cái gì, vì sao?</summary>

Thay `Date`, `Calendar`, `SimpleDateFormat`. Những lớp cũ sửa được lung tung, tháng đếm từ 0, không an toàn với nhiều luồng.

</details>

### Java 9 tới 11

<details>
<summary><b>Câu 11:</b> <code>var</code> có biến Java thành ngôn ngữ kiểu động không?</summary>

Không. Kiểu vẫn được chốt lúc biên dịch, bạn chỉ khỏi viết ra. Gán giá trị khác kiểu vẫn là lỗi.

</details>

<details>
<summary><b>Câu 12:</b> <code>var</code> dùng được ở đâu?</summary>

Biến cục bộ, biến vòng lặp, tham số lambda. Không dùng cho thuộc tính, tham số phương thức, kiểu trả về.

</details>

<details>
<summary><b>Câu 13:</b> <code>List.of("a")</code> khác <code>Arrays.asList("a")</code> thế nào?</summary>

`List.of` không sửa được gì và không nhận `null`. `Arrays.asList` cho sửa phần tử bằng `set`, chỉ không cho thêm xóa.

</details>

<details>
<summary><b>Câu 14:</b> Kể ba hàm mới của <code>String</code> trong Java 11?</summary>

`isBlank`, `strip`, `repeat`, và `lines`. Trước đó phải tự viết hoặc dùng Apache Commons.

</details>

<details>
<summary><b>Câu 15:</b> Chạy một file Java không cần <code>javac</code> thế nào?</summary>

`java Main.java`, từ Java 11. Máy tự biên dịch trong bộ nhớ rồi chạy.

</details>

### Java 12 tới 17

<details>
<summary><b>Câu 16:</b> <code>record</code> giải quyết việc gì?</summary>

Lớp chỉ chứa dữ liệu còn một dòng, tự có constructor, `equals`, `hashCode`, `toString`, và bất biến.

</details>

<details>
<summary><b>Câu 17:</b> Text block là gì?</summary>

Chuỗi nhiều dòng đặt trong ba dấu nháy kép, khỏi phải viết `\n` và nối bằng `+`. Hợp với JSON, SQL.

</details>

<details>
<summary><b>Câu 18:</b> <code>switch</code> kiểu mới khác kiểu cũ ở điểm nào?</summary>

Trả về giá trị được, dùng `->` nên không rơi xuống case sau, và với enum hay sealed thì trình biên dịch kiểm tra đủ trường hợp.

</details>

<details>
<summary><b>Câu 19:</b> <code>instanceof Order o</code> tiện ở chỗ nào?</summary>

Vừa kiểm tra vừa có sẵn biến `o` đúng kiểu, bỏ được dòng ép kiểu.

</details>

<details>
<summary><b>Câu 20:</b> <code>sealed</code> dùng để làm gì?</summary>

Chỉ cho phép một danh sách lớp cố định kế thừa. Nhờ vậy `switch` biết chắc đã đủ mọi trường hợp.

</details>

<details>
<summary><b>Câu 21:</b> <code>.toList()</code> khác <code>.collect(Collectors.toList())</code> ở điểm nào?</summary>

`.toList()` trả danh sách không sửa được. Bản kia thường là `ArrayList` sửa được.

</details>

### Java 18 tới nay

<details>
<summary><b>Câu 22:</b> Tính năng nổi bật nhất của Java 21?</summary>

Virtual thread: tạo hàng trăm nghìn luồng nhẹ, hợp với ứng dụng web chờ mạng và database nhiều.

</details>

<details>
<summary><b>Câu 23:</b> <code>list.getLast()</code> có từ bản nào, trước đó viết thế nào?</summary>

Java 21. Trước đó là `list.get(list.size() - 1)`.

</details>

<details>
<summary><b>Câu 24:</b> Từ Java 18, bảng mã mặc định là gì?</summary>

UTF-8 trên mọi hệ điều hành. Trước đó Windows có thể dùng bảng mã khác, làm hỏng tiếng Việt.

</details>

<details>
<summary><b>Câu 25:</b> Hello World ở Java 25 có gì khác?</summary>

Chỉ cần `void main() { IO.println("Hello"); }`, không cần khai báo lớp, `static` hay `args`.

</details>

<details>
<summary><b>Câu 26:</b> Preview là gì?</summary>

Tính năng cho dùng thử, phải bật bằng `--enable-preview`, có thể thay đổi hoặc bị rút ở bản sau.

</details>

### Vận hành

<details>
<summary><b>Câu 27:</b> <code>UnsupportedClassVersionError</code> nghĩa là gì?</summary>

File được biên dịch bằng Java mới hơn máy đang chạy. Cài Java mới hơn, hoặc biên dịch lại với `--release` thấp hơn.

</details>

<details>
<summary><b>Câu 28:</b> File <code>.class</code> phiên bản 65 là của Java mấy?</summary>

21. Lấy số đó trừ 44.

</details>

<details>
<summary><b>Câu 29:</b> <code>javac --release 11</code> làm gì?</summary>

Chỉ cho dùng cú pháp và thư viện có ở Java 11, và tạo file chạy được trên Java 11 trở lên.

</details>

<details>
<summary><b>Câu 30:</b> OpenJDK, Temurin, Corretto khác nhau ở đâu?</summary>

Cùng build từ mã nguồn OpenJDK, khác nhà cung cấp, giấy phép và thời gian vá lỗi. Code chạy như nhau.

</details>

---

| [« Bài 8: Package và Maven](./08-packages-and-maven.md) | [Về đầu trang](#bài-9-các-phiên-bản-java-java-versions) | [Phần OOP: Lớp và đối tượng »](../oop/01-class-and-object.md) |
| :--- | :---: | ---: |
