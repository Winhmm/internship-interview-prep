# Bài 9: Quy tắc thực tế (Best Practices)

> **Java Core · Lambda và Stream · Bài 9/9**
>
> Học xong Stream, ai cũng có một giai đoạn muốn viết **mọi thứ** bằng stream, càng dài càng tự hào. Vài tháng sau mở lại, chính mình đọc không ra. Bài cuối này nói về phần khó hơn cú pháp: khi nào **nên** và khi nào **đừng**, viết sao cho người khác đọc được, stream có chậm không, và vì sao thêm chữ `parallel` có thể làm chương trình sai. Cuối bài là bộ công thức hay dùng và mười câu phỏng vấn.

**Sau bài này bạn sẽ nắm được:**

- [x] Chọn giữa stream và vòng `for` có lý do
- [x] Viết stream không đụng vào thứ gì bên ngoài
- [x] Giữ cho dây chuyền dễ đọc, dễ dò lỗi
- [x] Xử lý exception giữa dây chuyền
- [x] Trả lời "stream có chậm không?" bằng số đo
- [x] Hiểu stream song song, và những cái bẫy của nó
- [x] Có sẵn bộ công thức cho những bài hay gặp

**Bản đồ bài học:**

```mermaid
mindmap
  root((Quy tắc thực tế))
    Chọn
      Stream cho biến đổi dữ liệu
      for cho bước sau phụ thuộc bước trước
    Trong sạch
      Không sửa thứ bên ngoài
      Không sửa phần tử
    Dễ đọc
      Mỗi dòng một thao tác
      Đặt tên cho điều kiện
      Không lồng nhau
    Tốc độ
      Chậm hơn một chút
      Hiếm khi quan trọng
    Song song
      Dữ liệu lớn
      Việc nặng
      Không dùng chung gì
    Công thức
      Đếm tần suất
      Top N
      Bỏ trùng theo khóa
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ câu: "**stream để nói cái gì, `for` để nói làm thế nào**".
> 2. Khi dạy, đưa một đoạn stream 15 dòng khó đọc và một vòng `for` làm cùng việc, cho lớp bỏ phiếu. Rồi cùng nhau tách đoạn stream ra cho dễ đọc, bỏ phiếu lại.
> 3. [Mục 8](#8-bộ-công-thức) là phần để tra lại nhiều lần. Nên tự gõ từng công thức một lần.

> [!NOTE]
> **Kiến thức cần có trước:** tám bài trước của phần này.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Stream hay vòng for?](#1-stream-hay-vòng-for)
2. [Đừng đụng ra bên ngoài](#2-đừng-đụng-ra-bên-ngoài)
3. [Viết cho người đọc](#3-viết-cho-người-đọc)
4. [Lỗi giữa dây chuyền](#4-lỗi-giữa-dây-chuyền)
5. [Stream có chậm không?](#5-stream-có-chậm-không)
6. [Stream song song](#6-stream-song-song)
7. [Stream và database](#7-stream-và-database)
8. [Bộ công thức](#8-bộ-công-thức)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Ví dụ tổng hợp: phân tích đơn hàng](#10-ví-dụ-tổng-hợp-phân-tích-đơn-hàng)
11. [Nhìn lại cả 9 bài](#11-nhìn-lại-cả-9-bài)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Ông Lâm mới mua một chiếc **máy cưa điện**. Máy rất tốt. Cưa cây làm củi, trước mất cả buổi, giờ mười phút.

Mê quá, ông dùng nó cho mọi việc. Cưa thanh gỗ nhỏ làm khung ảnh: nát. Cắt cành hồng: gãy cả khóm. Gọt bút chì cho cháu: bà Lâm giật lại kịp.

Ông thợ mộc bên cạnh cũng có máy cưa điện. Nhưng trên tường nhà ông còn treo cưa tay, kéo, dao, giũa. Thấy việc gì, ông nhìn một cái rồi lấy đúng món. Có người hỏi: *"Sao có máy rồi mà vẫn dùng cưa tay?"* Ông cười: *"Tại việc này, cưa tay **nhanh hơn**, mà lại **đẹp hơn**."*

Rồi ông Lâm nghĩ ra cách khác: nhờ **bốn người cùng cưa một khúc gỗ**. Khúc gỗ to thì xong nhanh thật. Khúc gỗ nhỏ thì bốn người va vào nhau, cãi nhau xem ai cưa chỗ nào, lâu hơn một người làm.

- Máy cưa điện là **stream**.
- Cưa tay là **vòng `for`**.
- Bốn người cùng cưa là **stream song song**.

![Tường dụng cụ: máy cưa điện, cưa tay, và bốn người cùng cưa một khúc gỗ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/09-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Tác dụng phụ (side effect)** | Hàm làm thay đổi thứ ở bên ngoài nó | Cưa gỗ mà làm sứt cả cái bàn |
| **Hàm thuần (pure function)** | Cùng đầu vào thì cùng đầu ra, không đụng gì bên ngoài | Máy tính bỏ túi |
| **Song song (parallel)** | Chia việc cho nhiều luồng làm cùng lúc | Bốn người cùng cưa |
| **Tranh chấp (race condition)** | Nhiều luồng cùng sửa một thứ, kết quả thất thường | Bốn người cùng ghi vào một dòng |
| **ForkJoinPool** | Đội thợ dùng chung của cả chương trình | Đội bốc xếp của cả chợ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3, 8, 11 | Chọn đúng công cụ, có bộ công thức trong tay |
| **Lần hai** | 2.2, 4, 7, 10 | Xử lý lỗi, dùng đúng với database |
| **Khi ôn phỏng vấn** | 5, 6, 9 | Trả lời câu hỏi về tốc độ và song song |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Stream hay vòng for?

### 1.1. Bảng quyết định

| Việc | Nên dùng | Vì sao |
| :--- | :--- | :--- |
| Lọc, đổi, gom, nhóm, thống kê | **Stream** | Đọc như câu yêu cầu |
| Bước sau cần kết quả của bước trước | **`for`** | Stream không có chỗ nhớ tự nhiên |
| Cần chỉ số, nhìn sang phần tử kế bên | **`for`** | Stream không có vị trí |
| Cần `break`, `continue`, `return` ở giữa theo nhiều điều kiện | **`for`** | Lambda không thoát được vòng ngoài |
| Cần ném checked exception | **`for`** | Xem [bài 3 của Exceptions](../exceptions/03-checked-and-unchecked.md#7-checked-exception-và-lambda) |
| Làm việc với phần tử, không tạo ra gì: in, gửi | **`for`** hoặc `list.forEach` | Không có gì để "xử lý dữ liệu" |
| Sửa thẳng danh sách đang có | `removeIf`, `replaceAll`, `sort` | Ngắn hơn cả hai |

### 1.2. Một trường hợp for thắng rõ ràng

*Số dư sau từng giao dịch.* Mỗi con số phụ thuộc con số trước nó:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    public static void main(String[] args) {
        List<Integer> moves = List.of(100, -30, 50, -80);

        List<Integer> balances = new ArrayList<>();
        int balance = 0;
        for (int m : moves) {
            balance += m;
            balances.add(balance);
        }
        System.out.println(balances);

        AtomicInteger soFar = new AtomicInteger();                    // cố dùng stream
        System.out.println(moves.stream().map(soFar::addAndGet).toList());
    }
}
```

**Kết quả:**

```text
[100, 70, 120, 40]
[100, 70, 120, 40]
```

Bản stream ngắn hơn một chút, nhưng phải lén giữ một biến bên ngoài. Người đọc tưởng `map` chỉ biến đổi từng phần tử độc lập, không ngờ nó còn cộng dồn. Đổi sang chạy song song là sai ngay. Ở đây, vòng `for` **thành thật** hơn.

> [!NOTE]
> Không có gì "kém chuyên nghiệp" khi dùng `for`. Câu hỏi đúng không phải là "viết được bằng stream không?", mà là "**người khác đọc cái nào hiểu nhanh hơn?**".

---

## 2. Đừng đụng ra bên ngoài

### 2.1. Để stream tự trả kết quả

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("an", "binh", "chi");

        List<String> bad = new ArrayList<>();
        names.stream().filter(n -> n.length() > 2).forEach(n -> bad.add(n.toUpperCase()));    // đổ ra ngoài

        List<String> good = names.stream().filter(n -> n.length() > 2).map(String::toUpperCase).toList();
        System.out.println(bad + " " + good);
    }
}
```

**Kết quả:**

```text
[BINH, CHI] [BINH, CHI]
```

Hai kết quả giống nhau, nên nhiều người không thấy có gì sai. Nhưng bản đầu là vòng `for` **đội lốt** stream: vẫn danh sách tạm, vẫn `add`, chỉ khó đọc hơn. Và chỉ cần ai đó thêm `parallel`, nó hỏng, như bạn sẽ thấy ở [mục 6](#6-stream-song-song).

Quy tắc: lambda trong stream **chỉ nhận vào và trả ra**. Dấu hiệu vi phạm: có `add`, `put`, `+=`, `count++`, hay gọi `set...` ở trong.

### 2.2. Đừng sửa chính phần tử

```java
import java.util.List;

class Product {
    String name;
    int price;

    Product(String name, int price) {
        this.name = name;
        this.price = price;
    }
}

record Priced(String name, int price) {
    Priced discount(int percent) {
        return new Priced(name, price * (100 - percent) / 100);
    }
}

public class Main {
    public static void main(String[] args) {
        List<Product> shop = List.of(new Product("pen", 100));
        List<Product> sale = shop.stream().map(p -> {
            p.price = p.price * 90 / 100;                  // sửa luôn hàng trong kho
            return p;
        }).toList();
        System.out.println("sale " + sale.get(0).price + ", shop " + shop.get(0).price);

        List<Priced> shop2 = List.of(new Priced("pen", 100));
        List<Priced> sale2 = shop2.stream().map(p -> p.discount(10)).toList();
        System.out.println("sale " + sale2.get(0).price() + ", shop " + shop2.get(0).price());
    }
}
```

**Kết quả:**

```text
sale 90, shop 90
sale 90, shop 100
```

Người viết chỉ muốn tính giá khuyến mãi để hiển thị, vậy mà giá gốc cũng bị đổi. Chạy lần nữa thì giảm thêm lần nữa. `map` nên trả về **đối tượng mới**. Dùng `record` thì không thể phạm lỗi này.

---

## 3. Viết cho người đọc

### 3.1. Từ khó đọc tới dễ đọc

```java
import java.util.Comparator;
import java.util.List;

record Order(String customer, int total, boolean paid, int daysAgo) {
    boolean isRecent() {
        return daysAgo <= 30;
    }

    boolean isBig() {
        return total >= 500;
    }
}

public class Main {
    static final Comparator<Order> BIGGEST_FIRST = Comparator.comparingInt(Order::total).reversed();

    static List<String> before(List<Order> l) {
        return l.stream().filter(o -> o.paid() && o.daysAgo() <= 30 && o.total() >= 500).sorted((a, b) -> b.total() - a.total()).map(o -> o.customer()).distinct().limit(3).toList();
    }

    static List<String> topCustomers(List<Order> orders) {
        return orders.stream()
                .filter(Order::paid)
                .filter(Order::isRecent)
                .filter(Order::isBig)
                .sorted(BIGGEST_FIRST)
                .map(Order::customer)
                .distinct()
                .limit(3)
                .toList();
    }

    public static void main(String[] args) {
        List<Order> orders = List.of(new Order("An", 900, true, 3), new Order("Binh", 700, false, 1),
                new Order("Chi", 1200, true, 20), new Order("An", 650, true, 5), new Order("Dung", 5000, true, 90));
        System.out.println(before(orders));
        System.out.println(topCustomers(orders));
    }
}
```

**Kết quả:**

```text
[Chi, An]
[Chi, An]
```

Năm việc đã làm:

1. **Mỗi thao tác một dòng**, dấu chấm thẳng hàng.
2. **Đặt tên cho điều kiện**: `isRecent`, `isBig` nằm trong `Order`, nơi khác cũng dùng lại được.
3. **Đặt tên cho bộ so sánh**.
4. Dùng **method reference** khi đã có tên rõ.
5. Hàm có **tên nói lên kết quả**: `topCustomers`.

### 3.2. Dài quá thì tách

| Dấu hiệu | Cách sửa |
| :--- | :--- |
| Quá 7, 8 thao tác | Tách thành hai đoạn, đặt tên cho kết quả giữa chừng |
| Lambda có `{ }` quá ba dòng | Đưa ra thành phương thức có tên |
| Stream nằm trong lambda của stream khác | Tách phần trong thành phương thức |
| Phải cuộn ngang | Xuống dòng |
| Phải viết chú thích để giải thích một dòng | Đặt tên lại, hoặc dùng `for` |

> [!TIP]
> Biến trung gian không hề có tội. `List<Order> recentOrders = ...` rồi `recentOrders.stream()...` cho người đọc một chỗ để nghỉ, và cho bạn một chỗ để đặt breakpoint.

---

## 4. Lỗi giữa dây chuyền

Một phần tử hỏng làm dừng **cả** dây chuyền. Có ba cách đối xử:

```java
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.stream.Collectors;

record Result(String input, Integer value, String error) {
    static Result of(String s) {
        try {
            return new Result(s, Integer.parseInt(s), null);
        } catch (NumberFormatException e) {
            return new Result(s, null, "not a number");
        }
    }

    boolean ok() {
        return error == null;
    }
}

public class Main {
    static Optional<Integer> tryParse(String s) {
        try {
            return Optional.of(Integer.parseInt(s));
        } catch (NumberFormatException e) {
            return Optional.empty();
        }
    }

    public static void main(String[] args) {
        List<String> input = List.of("10", "x", "30", "4o");

        try {                                                                      // 1. dừng hết
            System.out.println(input.stream().map(Integer::parseInt).toList());
        } catch (NumberFormatException e) {
            System.out.println("1. stopped: " + e.getMessage());
        }

        System.out.println("2. skipped: " + input.stream()                         // 2. bỏ qua cái hỏng
                .flatMap(s -> tryParse(s).stream()).toList());

        Map<Boolean, List<Result>> parts = input.stream().map(Result::of)          // 3. giữ lại cả hai
                .collect(Collectors.partitioningBy(Result::ok));
        System.out.println("3. good: " + parts.get(true).stream().map(Result::value).toList());
        System.out.println("   bad : " + parts.get(false).stream().map(r -> r.input() + " " + r.error()).toList());
    }
}
```

**Kết quả:**

```text
1. stopped: For input string: "x"
2. skipped: [10, 30]
3. good: [10, 30]
   bad : [x not a number, 4o not a number]
```

- **Dừng hết**: khi thiếu một phần tử thì cả kết quả vô nghĩa.
- **Bỏ qua**: khi phần tử hỏng không quan trọng. Nhưng nên ghi log, để không [giấu lỗi](../exceptions/06-best-practices.md#1-đừng-giấu-lỗi).
- **Giữ cả hai**: khi cần báo lại cho người dùng. Đây là cách tốt nhất cho việc nhập dữ liệu.

---

## 5. Stream có chậm không?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Bài đo: tổng các số chẵn trong một `ArrayList<Integer>`, JDK 21, máy 2 lõi, lấy lần nhanh nhất sau nhiều lần chạy. Mỗi máy một khác, hãy nhìn **tỉ lệ**:

| Số phần tử | Vòng `for` | Stream | Stream song song |
| ---: | ---: | ---: | ---: |
| 100 | khoảng 0,1 µs | khoảng 0,5 µs | khoảng 1 µs |
| 10.000 | khoảng 30 µs | khoảng 65 µs | khoảng 40 µs |
| 1.000.000 | khoảng 5 ms | khoảng 9 ms | khoảng 5 ms |

![Biểu đồ thời gian của vòng for, stream và stream song song ở ba cỡ dữ liệu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/09-speed.png)

Đọc bảng này thế nào?

- Với việc **rất nhẹ** như cộng số, stream chậm hơn vòng `for` khoảng hai lần, với danh sách nhỏ thì hơn nữa, vì phải lắp dây chuyền trước.
- Nhưng "chậm hơn" ở đây là **vài phần triệu giây**. Một câu truy vấn database thường tốn cỡ phần nghìn giây, tức là lâu hơn hàng trăm lần.
- Khi mỗi phần tử tốn nhiều công hơn, chi phí của dây chuyền chìm hẳn, và hai cách nhanh như nhau.

**Kết luận:** chọn theo độ dễ đọc. Chỉ đổi sang `for` vì tốc độ khi đã **đo** và thấy đúng chỗ đó là nút thắt. Trước khi đổi, hãy thử việc dễ hơn: thay `Stream<Integer>` bằng `IntStream`, đưa `filter` lên trước `sorted`.

---

## 6. Stream song song

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Cách bật

`list.parallelStream()`, hoặc thêm `.parallel()` vào giữa. Java chia dữ liệu thành nhiều phần, giao cho nhiều luồng, rồi gộp kết quả. Nghe như tốc độ miễn phí. Không phải.

### 6.2. Bẫy thứ nhất: sửa thứ dùng chung

```java
import java.util.ArrayList;
import java.util.List;
import java.util.stream.IntStream;

public class Main {
    static boolean goesWrong() {
        List<Integer> shared = new ArrayList<>();
        try {
            IntStream.range(0, 100_000).parallel().forEach(shared::add);     // nhiều luồng cùng add
        } catch (RuntimeException e) {
            return true;
        }
        return shared.size() != 100_000;
    }

    public static void main(String[] args) {
        boolean wrong = false;
        for (int i = 0; i < 20 && !wrong; i++) {
            wrong = goesWrong();
        }
        System.out.println("lost elements or crashed: " + wrong);

        List<Integer> safe = IntStream.range(0, 100_000).parallel().boxed().toList();
        System.out.println("safe size: " + safe.size() + ", in order: " + safe.equals(IntStream.range(0, 100_000).boxed().toList()));
    }
}
```

**Kết quả:**

```text
lost elements or crashed: true
safe size: 100000, in order: true
```

`ArrayList` không dành cho nhiều luồng. Có lúc mất phần tử, có lúc văng `ArrayIndexOutOfBoundsException`, có lúc lại đúng, tùy hôm. Còn `toList()` thì **an toàn và giữ đúng thứ tự**, vì mỗi luồng gom vào chỗ riêng rồi mới gộp. Đây là lý do thật sự của quy tắc ở mục 2.

### 6.3. Bẫy thứ hai: chia nhỏ còn tốn hơn làm

Bảng ở mục 5 cho thấy với 100 phần tử, chạy song song **chậm hơn** cả stream thường. Chia việc, giao việc, gộp kết quả đều tốn công. Đo thêm một việc nặng, là đếm số nguyên tố dưới ba triệu, trên máy 2 lõi dùng chung: tuần tự khoảng 0,51 giây, song song hai lần chạy ra 0,32 và 0,50 giây. Có lần nhanh hơn hẳn, có lần gần như không, tùy lúc đó máy có rảnh lõi nào không.

### 6.4. Bẫy thứ ba: dùng chung đội thợ

Mọi stream song song trong chương trình dùng chung một đội luồng, tên là **common pool**. Trong ứng dụng web, một yêu cầu chiếm hết đội thì những yêu cầu khác phải chờ. Nếu việc bên trong lại là **chờ** (gọi API, đọc database), cả đội đứng chơi mà không ai dùng được.

### 6.5. Vậy khi nào dùng?

Chỉ khi có **đủ cả bốn**:

1. Dữ liệu lớn: từ hàng chục nghìn phần tử trở lên, hoặc mỗi phần tử tốn nhiều công.
2. Việc là **tính toán**, không phải chờ đợi.
3. Các phần tử độc lập, lambda không đụng gì bên ngoài.
4. Đã **đo** và thấy nhanh hơn thật.

Nguồn cũng quan trọng: `ArrayList`, mảng, `IntStream.range` chia đôi dễ dàng. `LinkedList`, `Stream.iterate` thì gần như không chia được.

![Bốn điều kiện để dùng stream song song](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/lambda-and-streams/09-parallel.png)

> [!WARNING]
> Trong ứng dụng Spring Boot thông thường, câu trả lời gần như luôn là **không dùng**. Máy chủ vốn đã song song sẵn: mỗi yêu cầu một luồng.

---

## 7. Stream và database

Stream làm cho việc lọc quá dễ, dễ tới mức quên mất **dữ liệu đang ở đâu**:

```java
// minh họa, trong ứng dụng Spring Data JPA
List<Book> cheap = bookRepository.findAll().stream()        // kéo cả bảng về
        .filter(b -> b.getPrice() < 50_000)
        .sorted(Comparator.comparing(Book::getTitle))
        .limit(10)
        .toList();

List<Book> better = bookRepository
        .findTop10ByPriceLessThanOrderByTitle(50_000);      // database chỉ gửi về 10 dòng
```

Với 50 cuốn sách trên máy bạn, hai cách như nhau. Với một triệu cuốn trên máy chủ, cách đầu làm hết bộ nhớ.

| Việc | Làm ở đâu |
| :--- | :--- |
| Lọc, sắp, phân trang, nhóm trên bảng lớn | Database |
| Đổi entity thành DTO | Stream |
| Ghép dữ liệu từ hai nguồn khác nhau | Stream, `toMap` |
| Xử lý dữ liệu đã có sẵn trong bộ nhớ | Stream |

Một cái bẫy nữa: gọi `order.getItems()` trong `map` có thể khiến mỗi phần tử chạy thêm một câu SQL, gọi là **N+1**. Xem [bài Spring Data JPA](../../spring-boot/basics/11-relationships-and-flyway.md#5-n1-căn-bệnh-âm-thầm).

---

## 8. Bộ công thức

### 8.1. Mười công thức hay dùng

```java
import java.util.Collections;
import java.util.Comparator;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.TreeMap;
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.stream.IntStream;

public class Main {
    public static void main(String[] args) {
        List<String> w = List.of("tea", "milk", "tea", "cake", "milk", "tea");
        List<Integer> n = List.of(5, 3, 9, 1, 7);

        // 1. Đếm tần suất
        Map<String, Long> count = w.stream()
                .collect(Collectors.groupingBy(Function.identity(), TreeMap::new, Collectors.counting()));
        System.out.println("1  " + count);

        // 2. Phần tử xuất hiện nhiều nhất
        System.out.println("2  " + count.entrySet().stream().max(Map.Entry.comparingByValue()).orElseThrow().getKey());

        // 3. Những phần tử bị trùng
        System.out.println("3  " + count.entrySet().stream().filter(e -> e.getValue() > 1).map(Map.Entry::getKey).toList());

        // 4. Top 3 lớn nhất
        System.out.println("4  " + n.stream().sorted(Comparator.reverseOrder()).limit(3).toList());

        // 5. Số lớn thứ hai (không tính trùng)
        System.out.println("5  " + n.stream().distinct().sorted(Comparator.reverseOrder()).skip(1).findFirst().orElseThrow());

        // 6. Phần tử chung của hai danh sách
        Set<Integer> other = new HashSet<>(List.of(9, 5, 100));
        System.out.println("6  " + n.stream().filter(other::contains).toList());

        // 7. Kèm số thứ tự
        System.out.println("7  " + IntStream.range(0, n.size()).mapToObj(i -> i + ":" + n.get(i)).toList());

        // 8. Chia thành từng nhóm 2 phần tử
        System.out.println("8  " + IntStream.iterate(0, i -> i < n.size(), i -> i + 2)
                .mapToObj(i -> n.subList(i, Math.min(i + 2, n.size()))).toList());

        // 9. Ghép hai danh sách theo vị trí
        List<String> letters = List.of("a", "b", "c");
        System.out.println("9  " + IntStream.range(0, Math.min(n.size(), letters.size()))
                .mapToObj(i -> letters.get(i) + n.get(i)).toList());

        // 10. Đảo ngược chuỗi
        System.out.println("10 " + "lambda".chars().mapToObj(c -> (char) c)
                .collect(Collectors.collectingAndThen(Collectors.toList(), l -> {
                    Collections.reverse(l);
                    return l.stream().map(String::valueOf).collect(Collectors.joining());
                })));
    }
}
```

**Kết quả:**

```text
1  {cake=1, milk=2, tea=3}
2  tea
3  [milk, tea]
4  [9, 7, 5]
5  7
6  [5, 9]
7  [0:5, 1:3, 2:9, 3:1, 4:7]
8  [[5, 3], [9, 1], [7]]
9  [a5, b3, c9]
10 adbmal
```

Công thức 10 là đề hay gặp khi phỏng vấn ("đảo chuỗi bằng stream"), nhưng trong thực tế hãy viết `new StringBuilder(s).reverse().toString()`. Nói được câu đó khi phỏng vấn còn ghi điểm hơn.

### 8.2. Bỏ trùng theo một trường

`distinct` so cả đối tượng. Muốn "mỗi email chỉ giữ người đầu tiên":

```java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.stream.Collectors;

record User(String name, String email) { }

public class Main {
    public static void main(String[] args) {
        List<User> users = List.of(new User("An", "a@mail.vn"), new User("Binh", "b@mail.vn"), new User("An 2", "a@mail.vn"));

        List<User> unique = new ArrayList<>(users.stream()
                .collect(Collectors.toMap(User::email, u -> u, (first, second) -> first, LinkedHashMap::new))
                .values());
        System.out.println(unique);
    }
}
```

**Kết quả:**

```text
[User[name=An, email=a@mail.vn], User[name=Binh, email=b@mail.vn]]
```

Khóa của `Map` tự bỏ trùng, hàm gộp quyết định giữ ai, và `LinkedHashMap` giữ thứ tự.

---

## 9. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 9.1. return trong lambda

```java
import java.util.List;

public class Main {
    static void find(List<Integer> list) {
        list.forEach(n -> {
            if (n == 2) {
                return;
            }
            System.out.print(n + " ");
        });
        System.out.println("end");
    }

    public static void main(String[] args) {
        find(List.of(1, 2, 3));
    }
}
```

**Kết quả:**

```text
1 3 end
```

`return` trong lambda chỉ thoát khỏi **lambda**, tức là lần gọi hiện tại, giống `continue`. Không có cách nào `break` khỏi `forEach`.

### 9.2. Sửa đối tượng qua stream

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<StringBuilder> a = List.of(new StringBuilder("x"), new StringBuilder("y"));
        List<StringBuilder> b = a.stream().map(s -> s.append("!")).toList();
        System.out.println(a + " " + (a.get(0) == b.get(0)));
    }
}
```

**Kết quả:**

```text
[x!, y!] true
```

`append` trả về **chính nó**, nên `a` và `b` cùng chứa những đối tượng đã bị sửa. Danh sách mới, nhưng phần tử thì cũ.

### 9.3. Song song và thứ tự

```java
import java.util.stream.IntStream;

public class Main {
    public static void main(String[] args) {
        System.out.println(IntStream.rangeClosed(1, 8).parallel().map(n -> n * n).boxed().toList());
        System.out.println(IntStream.rangeClosed(1, 100).parallel().sum());
    }
}
```

**Kết quả:**

```text
[1, 4, 9, 16, 25, 36, 49, 64]
5050
```

`toList()` giữ đúng thứ tự của nguồn dù các luồng xong trước sau khác nhau. Phép cộng nhóm cách nào cũng ra 5050. Chỉ `forEach` mới in lộn xộn.

---

## 10. Ví dụ tổng hợp: phân tích đơn hàng

Gom kiến thức của cả chín bài: đọc dữ liệu thô có dòng hỏng, tách tốt xấu, tra cứu bằng `Map`, nhóm, xếp hạng, và trả lời câu hỏi có thể không có đáp án.

```java
import java.util.Comparator;
import java.util.IntSummaryStatistics;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.TreeMap;
import java.util.function.Function;
import java.util.stream.Collectors;

record Product(String code, String name, String category, int price) { }

record Sale(int day, String customer, Product product, int quantity) {
    int amount() {
        return quantity * product.price();
    }
}

record Parsed(String raw, Optional<Sale> sale) { }

class SalesReport {
    private final Map<String, Product> catalog;
    private final List<Sale> sales;
    private final List<String> rejected;

    SalesReport(List<Product> products, String csv) {
        this.catalog = products.stream().collect(Collectors.toMap(Product::code, Function.identity()));

        Map<Boolean, List<Parsed>> parts = csv.lines()
                .filter(line -> !line.isBlank())
                .map(line -> new Parsed(line, parse(line)))
                .collect(Collectors.partitioningBy(p -> p.sale().isPresent()));

        this.sales = parts.get(true).stream().flatMap(p -> p.sale().stream()).toList();
        this.rejected = parts.get(false).stream().map(Parsed::raw).toList();
    }

    private Optional<Sale> parse(String line) {
        String[] p = line.split(",");
        if (p.length != 4) {
            return Optional.empty();
        }
        try {
            int day = Integer.parseInt(p[0].trim());
            int quantity = Integer.parseInt(p[3].trim());
            return Optional.ofNullable(catalog.get(p[2].trim()))
                    .filter(product -> quantity > 0)
                    .map(product -> new Sale(day, p[1].trim(), product, quantity));
        } catch (NumberFormatException e) {
            return Optional.empty();
        }
    }

    List<String> rejected() {
        return rejected;
    }

    Map<String, IntSummaryStatistics> byCategory() {
        return sales.stream().collect(Collectors.groupingBy(s -> s.product().category(), TreeMap::new,
                Collectors.summarizingInt(Sale::amount)));
    }

    List<String> topCustomers(int howMany) {
        return sales.stream()
                .collect(Collectors.groupingBy(Sale::customer, Collectors.summingInt(Sale::amount)))
                .entrySet().stream()
                .sorted(Map.Entry.<String, Integer>comparingByValue().reversed().thenComparing(Map.Entry.comparingByKey()))
                .limit(howMany)
                .map(e -> e.getKey() + " " + e.getValue())
                .toList();
    }

    Optional<Sale> biggest(String category) {
        return sales.stream()
                .filter(s -> s.product().category().equals(category))
                .max(Comparator.comparingInt(Sale::amount));
    }

    List<String> neverSold() {
        var sold = sales.stream().map(s -> s.product().code()).collect(Collectors.toSet());
        return catalog.values().stream()
                .filter(p -> !sold.contains(p.code()))
                .map(Product::name)
                .sorted()
                .toList();
    }
}

public class Main {
    public static void main(String[] args) {
        SalesReport r = new SalesReport(
                List.of(new Product("P1", "pen", "office", 10), new Product("P2", "bag", "travel", 250),
                        new Product("P3", "book", "office", 90), new Product("P4", "tent", "travel", 900)),
                """
                1, An, P1, 20
                1, Binh, P2, 1
                2, An, P3, 3
                2, Chi, P9, 1
                3, Binh, P1, five

                3, Chi, P2, 2
                4, An, P3
                4, Dung, P1, -2
                """);

        System.out.println("rejected: " + String.join(" | ", r.rejected()));
        r.byCategory().forEach((category, s) -> System.out.printf("%-7s total %4d, average %.1f, %d sales%n",
                category, s.getSum(), s.getAverage(), s.getCount()));
        System.out.println("top: " + r.topCustomers(2));
        System.out.println("biggest travel sale: " + r.biggest("travel")
                .map(s -> s.customer() + " bought " + s.quantity() + " " + s.product().name())
                .orElse("none"));
        System.out.println("biggest food sale  : " + r.biggest("food").map(Sale::customer).orElse("none"));
        System.out.println("never sold: " + r.neverSold());
    }
}
```

**Kết quả:**

```text
rejected: 2, Chi, P9, 1 | 3, Binh, P1, five | 4, An, P3 | 4, Dung, P1, -2
office  total  470, average 235.0, 2 sales
travel  total  750, average 375.0, 2 sales
top: [Chi 500, An 470]
biggest travel sale: Chi bought 2 bag
biggest food sale  : none
never sold: [tent]
```

Mỗi phương thức trả lời **một** câu hỏi, dài không quá mười dòng, đọc tên là biết làm gì. `parse` không ném lỗi mà trả về `Optional`, nên dòng hỏng tự rơi vào rổ bên trái, không làm dừng cả bản báo cáo.

---

## 11. Nhìn lại cả 9 bài

### 11.1. Quy trình viết một stream

```mermaid
flowchart TD
    A["Nói yêu cầu bằng một câu"] --> B{"Bước sau có cần<br/>kết quả bước trước?"}
    B -- Có --> C["Dùng vòng for"]
    B -- Không --> D["Nguồn là gì?"]
    D --> E["Bỏ phần tử nào? filter"]
    E --> F["Một phần tử ra nhiều? flatMap<br/>Đổi thành thứ khác? map"]
    F --> G["Thứ tự? sorted<br/>Bao nhiêu? limit"]
    G --> H{"Muốn cầm gì về?"}
    H --> I["Danh sách: toList"]
    H --> J["Con số: sum, count"]
    H --> K["Theo nhóm: groupingBy"]
    H --> L["Một phần tử: findFirst, max<br/>rồi mở Optional"]
```

### 11.2. Mỗi bài một câu

| Bài | Một câu để nhớ |
| :--- | :--- |
| [1. Lambda](./01-lambda-expressions.md) | Tờ giấy dặn việc: viết ra chưa phải là chạy |
| [2. Functional interface](./02-functional-interfaces.md) | Người hỏi, thợ làm bánh, người giao, người cấp |
| [3. Method reference](./03-method-references.md) | Đã có chị Lan thì cứ gọi tên chị Lan |
| [4. Stream căn bản](./04-stream-basics.md) | Băng chuyền không chứa cam, và chưa có chai thì chưa chạy |
| [5. Thao tác trung gian](./05-intermediate-operations.md) | Đặt sai thứ tự trạm là ra kết quả khác |
| [6. Thao tác kết thúc](./06-terminal-operations.md) | Hỏi trước: muốn cầm gì về? |
| [7. Collectors](./07-collectors.md) | Chia ngăn theo gì, trong mỗi ngăn làm gì |
| [8. Optional](./08-optional.md) | Hộp có thể rỗng: rỗng thì sao? |
| [9. Quy tắc thực tế](./09-best-practices.md) | Có máy cưa điện vẫn cần cưa tay |

### 11.3. Mười câu phỏng vấn nên trả lời được

| # | Câu hỏi | Xem lại |
| :---: | :--- | :--- |
| 1 | Lambda khác lớp vô danh thế nào? | [Bài 1, mục 7](./01-lambda-expressions.md#7-lambda-và-lớp-vô-danh) |
| 2 | Vì sao biến dùng trong lambda phải effectively final? | [Bài 1, mục 5](./01-lambda-expressions.md#5-dùng-biến-bên-ngoài) |
| 3 | Kể bốn functional interface chính. | [Bài 2, mục 1](./02-functional-interfaces.md#1-bốn-khuôn-chính) |
| 4 | Có mấy loại method reference? | [Bài 3, mục 2](./03-method-references.md#2-bốn-loại) |
| 5 | Stream khác Collection thế nào? "Lười" là gì? | [Bài 4, mục 1 và 3](./04-stream-basics.md#3-stream-lười) |
| 6 | `map` và `flatMap`? | [Bài 5, mục 2](./05-intermediate-operations.md#2-flatmap-mở-hộp) |
| 7 | `reduce` là gì? Khác `collect` ra sao? | [Bài 6, mục 4](./06-terminal-operations.md#4-reduce-quả-cầu-tuyết) |
| 8 | Nhóm và đếm bằng stream? | [Bài 7, mục 3](./07-collectors.md#3-groupingby-chia-ngăn) |
| 9 | `orElse` và `orElseGet`? | [Bài 8, mục 3.2](./08-optional.md#32-orelse-luôn-chạy) |
| 10 | Khi nào dùng stream song song? | [Mục 6 của bài này](#6-stream-song-song) |

---

## 12. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Dùng stream cho mọi thứ | Khó đọc. Bước sau phụ thuộc bước trước thì dùng `for` |
| 2 | `forEach` rồi `add` vào danh sách ngoài | Vòng `for` đội lốt. Dùng `toList()` |
| 3 | Sửa phần tử trong `map` | Dữ liệu gốc bị đổi. Trả về đối tượng mới |
| 4 | Thêm `parallel` cho nhanh mà không đo | Thường chậm hơn, có khi sai |
| 5 | Gọi API, database trong stream song song | Làm nghẽn đội luồng dùng chung |
| 6 | `findAll().stream().filter(...)` | Kéo cả bảng về. Lọc bằng SQL |
| 7 | Dây chuyền 15 thao tác | Tách ra, đặt tên |
| 8 | Nghĩ `return` trong `forEach` là `break` | Chỉ như `continue` |
| 9 | Lồng ba tầng stream | Tách phần trong thành phương thức |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - **Stream** cho lọc, đổi, gom, nhóm. **`for`** khi bước sau cần bước trước, cần chỉ số, cần thoát giữa chừng.
> - Lambda trong stream chỉ **nhận vào và trả ra**, không `add`, không `+=`, không sửa phần tử.
> - Mỗi dòng một thao tác, đặt tên cho điều kiện, dài thì tách.
> - Phần tử hỏng: chọn dừng hết, bỏ qua, hay giữ cả tốt lẫn xấu bằng `partitioningBy`.
> - Stream chậm hơn `for` một chút với việc nhẹ, hiếm khi đáng quan tâm. **Đo trước khi tối ưu.**
> - **Song song** chỉ khi dữ liệu lớn, việc nặng về tính toán, không dùng chung gì, và đã đo.
> - Dữ liệu trong database thì để database lọc.

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 14.1. Dễ: Bắt lỗi

Mỗi đoạn có một vấn đề. Chỉ ra và sửa:

```java
// A
int[] total = {0};
orders.stream().forEach(o -> total[0] += o.amount());

// B
List<User> active = userRepository.findAll().stream().filter(User::isActive).toList();

// C
products.parallelStream().map(p -> callShippingApi(p)).toList();

// D
users.stream().map(u -> { u.setName(u.getName().trim()); return u; }).toList();

// E
boolean found = names.stream().filter(n -> n.equals("An")).count() > 0;
```

<details>
<summary><b>Gợi ý</b></summary>

Tìm lần lượt: thứ gì bên ngoài bị sửa, dữ liệu đang ở đâu, đội luồng dùng chung, phần tử bị sửa, và dừng sớm.

</details>

<details>
<summary><b>Lời giải</b></summary>

- **A** sửa thứ bên ngoài, dùng mảng để lách luật effectively final. Sửa: `orders.stream().mapToInt(Order::amount).sum()`.
- **B** kéo cả bảng về. Sửa: `userRepository.findByActiveTrue()`.
- **C** bắt đội luồng dùng chung ngồi chờ mạng. Dùng `ExecutorService` riêng cho việc chờ đợi, hoặc gọi API một lần cho nhiều sản phẩm.
- **D** sửa chính đối tượng gốc. Trả về đối tượng mới, hoặc nếu **cố ý** sửa thì dùng vòng `for` cho rõ ý định.
- **E** đếm hết danh sách. Sửa: `names.contains("An")`, hoặc `anyMatch` với điều kiện phức tạp hơn.

</details>

### 14.2. Vừa: Năm câu phỏng vấn trên một danh sách

Cho danh sách số nguyên và danh sách chuỗi. Viết mỗi câu một biểu thức: (a) tổng bình phương các số lẻ; (b) hai số có tổng bằng 10, mỗi cặp một lần, số nhỏ trước; (c) ký tự **đầu tiên không lặp lại** của `"swiss"`; (d) nhóm các từ là đảo chữ của nhau (`tea`, `eat`, `ate`), chỉ lấy nhóm từ 2 từ; (e) có số nào xuất hiện hai lần không.

**Kết quả cần in ra:**

```text
a 165
b [1+9, 3+7, 4+6]
c w
d [[tea, eat, ate], [code, deco]]
e false
```

<details>
<summary><b>Gợi ý</b></summary>

(c) đếm vào `LinkedHashMap` để giữ thứ tự. (d) hai từ là đảo chữ khi **sắp các chữ cái** lại thì giống nhau: dùng chuỗi đã sắp làm khóa nhóm. (e) so `distinct().count()` với `size()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

public class Main {
    static String sortLetters(String s) {
        return s.chars().sorted().mapToObj(c -> String.valueOf((char) c)).collect(Collectors.joining());
    }

    public static void main(String[] args) {
        List<Integer> n = List.of(1, 9, 3, 7, 4, 6, 5);
        List<String> words = List.of("tea", "code", "eat", "java", "ate", "deco");

        System.out.println("a " + n.stream().filter(x -> x % 2 != 0).mapToInt(x -> x * x).sum());

        System.out.println("b " + n.stream().distinct().filter(x -> x < 10 - x && n.contains(10 - x))
                .sorted().map(x -> x + "+" + (10 - x)).toList());

        Map<Character, Long> letters = "swiss".chars().mapToObj(c -> (char) c)
                .collect(Collectors.groupingBy(c -> c, LinkedHashMap::new, Collectors.counting()));
        System.out.println("c " + letters.entrySet().stream().filter(e -> e.getValue() == 1)
                .map(Map.Entry::getKey).findFirst().orElse('?'));

        Map<String, List<String>> anagrams = words.stream()
                .collect(Collectors.groupingBy(Main::sortLetters, TreeMap::new, Collectors.toList()));
        System.out.println("d " + anagrams.values().stream().filter(g -> g.size() > 1).toList());

        System.out.println("e " + (n.stream().distinct().count() < n.size()));
    }
}
```

Số 5 không ghép với chính nó, nhờ điều kiện `x < 10 - x`. Điều kiện đó cũng làm mỗi cặp chỉ hiện một lần.

</details>

### 14.3. Khó: Bộ truy vấn thu nhỏ

Viết lớp `Query<T>` bất biến để ghép yêu cầu dần dần: `from(List<T>)`, `where(Predicate)`, `orderBy(Comparator)`, `page(int number, int size)`, rồi `fetch()` và `count()`. `where` gọi nhiều lần thì phải thỏa **tất cả**. `count()` đếm tổng, **không tính** phân trang. Dùng lại một truy vấn nhiều lần được, dù stream chỉ dùng một lần.

**Kết quả cần in ra:**

```text
[Git, Linux, Java, Docker] of 4
[Git, Linux] of 3
[Java] of 3
[Git, Linux, Java, Docker] of 4
```

<details>
<summary><b>Gợi ý</b></summary>

Đừng cất `Stream`, hãy cất **công thức**: một `Predicate` đã ghép bằng `and`, một `Comparator`, hai con số. Mỗi lần `fetch` mới gọi `source.stream()`. Mỗi phương thức trả về một `Query` mới.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Comparator;
import java.util.List;
import java.util.function.Predicate;

record Query<T>(List<T> source, Predicate<T> rule, Comparator<T> order, int skip, int size) {

    static <T> Query<T> from(List<T> source) {
        return new Query<>(source, t -> true, null, 0, Integer.MAX_VALUE);
    }

    Query<T> where(Predicate<T> more) {
        return new Query<>(source, rule.and(more), order, skip, size);
    }

    Query<T> orderBy(Comparator<T> newOrder) {
        return new Query<>(source, rule, newOrder, skip, size);
    }

    Query<T> page(int number, int newSize) {
        return new Query<>(source, rule, order, number * newSize, newSize);
    }

    List<T> fetch() {
        var stream = source.stream().filter(rule);
        if (order != null) {
            stream = stream.sorted(order);
        }
        return stream.skip(skip).limit(size).toList();
    }

    long count() {
        return source.stream().filter(rule).count();
    }
}

record Book(String title, int price, int year) { }

public class Main {
    static String titles(Query<Book> q) {
        return q.fetch().stream().map(Book::title).toList() + " of " + q.count();
    }

    public static void main(String[] args) {
        List<Book> books = List.of(new Book("Java", 90, 2023), new Book("SQL", 70, 2019), new Book("Git", 50, 2024),
                new Book("Docker", 120, 2022), new Book("Linux", 60, 2024));

        Query<Book> recent = Query.from(books).where(b -> b.year() >= 2022).orderBy(Comparator.comparingInt(Book::price));
        System.out.println(titles(recent));
        System.out.println(titles(recent.where(b -> b.price() < 100).page(0, 2)));
        System.out.println(titles(recent.where(b -> b.price() < 100).page(1, 2)));
        System.out.println(titles(recent));
    }
}
```

Dòng cuối giống hệt dòng đầu: `recent` không bị những lần gọi sau làm thay đổi, vì mỗi phương thức trả về một `Query` **mới**. `Pageable` và `Specification` của Spring Data cũng dựa trên ý tưởng này, chỉ khác là cuối cùng chúng dịch ra câu SQL.

</details>

---

## 15. Câu hỏi ôn tập

### Chọn công cụ

<details>
<summary><b>Câu 1:</b> Khi nào nên dùng stream?</summary>

Khi lọc, biến đổi, gom, nhóm hoặc thống kê dữ liệu, và các phần tử độc lập với nhau.

</details>

<details>
<summary><b>Câu 2:</b> Khi nào nên dùng vòng <code>for</code>?</summary>

Khi bước sau phụ thuộc bước trước, cần chỉ số, cần thoát giữa chừng, hoặc cần ném checked exception.

</details>

<details>
<summary><b>Câu 3:</b> Muốn xóa phần tử khỏi danh sách đang có thì dùng gì?</summary>

`removeIf`, gọn hơn cả stream lẫn vòng `for`. Ví dụ `cart.removeIf(item -> item.quantity() == 0)`. Nó sửa thẳng danh sách và không bị `ConcurrentModificationException`.

</details>

<details>
<summary><b>Câu 4:</b> <code>return</code> trong lambda của <code>forEach</code> có dừng cả vòng không?</summary>

Không. Nó chỉ kết thúc lần gọi hiện tại, giống `continue`. Phần tử tiếp theo vẫn được xử lý. Muốn dừng hẳn thì dùng vòng `for` với `break`.

</details>

<details>
<summary><b>Câu 5:</b> Có <code>break</code> được khỏi <code>forEach</code> không?</summary>

Không. Dùng vòng `for`, hoặc `takeWhile`, `anyMatch`, `findFirst`.

</details>

### Tác dụng phụ

<details>
<summary><b>Câu 6:</b> Tác dụng phụ là gì?</summary>

Hàm làm thay đổi thứ ở bên ngoài nó, ví dụ thêm vào danh sách ngoài hay tăng biến đếm.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao lambda trong stream không nên có tác dụng phụ?</summary>

Khó đọc, khó kiểm thử, và cho kết quả sai khi chạy song song.

</details>

<details>
<summary><b>Câu 8:</b> Hàm thuần là gì?</summary>

Cùng đầu vào luôn cho cùng đầu ra, và không thay đổi gì bên ngoài.

</details>

<details>
<summary><b>Câu 9:</b> Sửa thuộc tính của phần tử trong <code>map</code> gây ra chuyện gì?</summary>

Đối tượng trong danh sách gốc cũng bị đổi, vì cả hai danh sách chứa cùng đối tượng.

</details>

<details>
<summary><b>Câu 10:</b> Tính giá khuyến mãi bằng <code>map</code> thế nào cho đúng?</summary>

Trả về một đối tượng mới với giá mới, giữ nguyên đối tượng cũ.

</details>

### Dễ đọc

<details>
<summary><b>Câu 11:</b> Kể ba cách làm cho dây chuyền dễ đọc.</summary>

Mỗi thao tác một dòng, đặt tên cho điều kiện và bộ so sánh, tách đoạn dài thành phương thức hoặc biến trung gian.

</details>

<details>
<summary><b>Câu 12:</b> Lambda dài quá ba dòng nên làm gì?</summary>

Đưa thành phương thức có tên rồi dùng method reference. Ví dụ `map(this::toInvoice)`. Tên phương thức nói thay cho cả đoạn code, và còn viết test riêng được.

</details>

<details>
<summary><b>Câu 13:</b> Stream lồng trong stream nên xử lý thế nào?</summary>

Tách phần bên trong thành phương thức riêng. Người đọc chỉ phải theo một dây chuyền ở mỗi lúc. Hai tầng lambda lồng nhau thì rất dễ nhầm biến nào thuộc tầng nào.

</details>

### Lỗi

<details>
<summary><b>Câu 14:</b> Một phần tử ném exception giữa dây chuyền thì sao?</summary>

Cả dây chuyền dừng, exception đi ra ngoài thao tác kết thúc.

</details>

<details>
<summary><b>Câu 15:</b> Muốn bỏ qua phần tử hỏng thì làm thế nào?</summary>

Dùng hàm trả về `Optional` rồi `flatMap(s -> tryParse(s).stream())`.

</details>

<details>
<summary><b>Câu 16:</b> Muốn giữ cả phần tử tốt lẫn danh sách lỗi thì làm thế nào?</summary>

Đổi mỗi phần tử thành một kết quả có ghi thành công hay lỗi, rồi `partitioningBy`.

</details>

### Tốc độ

<details>
<summary><b>Câu 17:</b> Stream có chậm hơn vòng <code>for</code> không?</summary>

Với việc rất nhẹ thì chậm hơn khoảng hai lần trong bài đo, nhưng chỉ là phần triệu giây. Việc nặng hơn thì khác biệt không đáng kể.

</details>

<details>
<summary><b>Câu 18:</b> Khi nào nên lo về tốc độ của stream?</summary>

Khi đã đo và thấy chính đoạn đó là nút thắt. Hầu hết ứng dụng web chờ database và mạng lâu gấp hàng nghìn lần thời gian chạy stream. Trước đó cứ chọn cách dễ đọc nhất.

</details>

<details>
<summary><b>Câu 19:</b> Kể hai cách làm stream nhanh hơn mà không bỏ stream.</summary>

Dùng `IntStream` thay `Stream<Integer>`, và đặt `filter` trước các thao tác tốn công như `sorted`.

</details>

### Song song

<details>
<summary><b>Câu 20:</b> Bật stream song song thế nào?</summary>

`parallelStream()` hoặc `.parallel()`. Chỉ thêm một chữ là xong, nên rất dễ bật bừa. Hãy soát đủ bốn điều kiện ở câu sau rồi mới dùng.

</details>

<details>
<summary><b>Câu 21:</b> Bốn điều kiện để dùng stream song song là gì?</summary>

Dữ liệu lớn hoặc việc nặng, là tính toán chứ không phải chờ đợi, các phần tử độc lập, và đã đo thấy nhanh hơn.

</details>

<details>
<summary><b>Câu 22:</b> <code>parallel().forEach(list::add)</code> với <code>ArrayList</code> có gì sai?</summary>

Nhiều luồng cùng sửa một `ArrayList`, có thể mất phần tử hoặc ném lỗi.

</details>

<details>
<summary><b>Câu 23:</b> <code>parallel()...toList()</code> có giữ thứ tự không?</summary>

Có, theo thứ tự của nguồn. `forEach` thì không giữ, phải dùng `forEachOrdered`.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao không nên gọi API trong stream song song?</summary>

Các luồng của common pool phải ngồi chờ, làm nghẽn mọi stream song song khác trong chương trình.

</details>

<details>
<summary><b>Câu 25:</b> Nguồn nào chia nhỏ dễ, nguồn nào khó?</summary>

Dễ: mảng, `ArrayList`, `IntStream.range`. Khó: `LinkedList`, `Stream.iterate`.

</details>

### Thực tế

<details>
<summary><b>Câu 26:</b> <code>repository.findAll().stream().filter(...)</code> có vấn đề gì?</summary>

Kéo cả bảng vào bộ nhớ rồi mới lọc. Nên để database lọc. Bảng một triệu dòng thì chậm và có thể hết bộ nhớ. Viết `findByActiveTrue()` hoặc thêm điều kiện vào câu truy vấn.

</details>

<details>
<summary><b>Câu 27:</b> Đếm tần suất các từ thế nào?</summary>

`groupingBy(Function.identity(), Collectors.counting())`. Kết quả là `Map<String, Long>`. Muốn xem từ nào nhiều nhất thì mở stream trên `entrySet()` rồi sắp theo giá trị giảm dần.

</details>

<details>
<summary><b>Câu 28:</b> Tìm số lớn thứ hai thế nào?</summary>

`distinct().sorted(Comparator.reverseOrder()).skip(1).findFirst()`.

</details>

<details>
<summary><b>Câu 29:</b> Bỏ trùng theo email và giữ người đầu tiên thế nào?</summary>

`toMap(User::email, u -> u, (a, b) -> a, LinkedHashMap::new)` rồi lấy `values()`.

</details>

<details>
<summary><b>Câu 30:</b> Đảo chuỗi trong thực tế nên viết thế nào?</summary>

`new StringBuilder(s).reverse().toString()`, đơn giản hơn dùng stream.

</details>

---

| [« Bài 8: Optional](./08-optional.md) | [Về đầu trang](#bài-9-quy-tắc-thực-tế-best-practices) | [Phần Đa luồng: Thread »](../multithreading/01-threads.md) |
| :--- | :---: | ---: |
