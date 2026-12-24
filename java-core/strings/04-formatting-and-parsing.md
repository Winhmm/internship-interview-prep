# Bài 4: Định dạng và tách chuỗi (Formatting and Parsing)

> **Java Core · String · Bài 4/7**
>
> Chương trình nói chuyện với thế giới bên ngoài bằng chuỗi: nhận vào một dòng `"tea,2,35000"`, in ra một hóa đơn thẳng cột. Bài này dạy cả hai chiều. Chiều **ra**: text block, `formatted`, canh cột, dấu phân cách hàng nghìn. Chiều **vào**: `split`, đổi chữ thành số, và ba cái bẫy của `split` mà hầu như ai cũng từng dính. Học xong là bạn đọc được file CSV và in được báo cáo.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết chuỗi nhiều dòng bằng **text block**
- [x] In số lẻ, canh cột, dấu phân cách bằng `formatted`
- [x] Tách chuỗi bằng `split` mà không dính bẫy
- [x] Đổi qua lại giữa chuỗi và số, xử lý khi người dùng gõ bậy
- [x] Hiểu vì sao cùng một dòng code mà máy này in `3.14`, máy kia in `3,14`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Định dạng và tách))
    Ra
      Text block
      formatted
      Canh cột
      Số và tiền
    Vào
      split
      lines
      parseInt
    Bẫy của split
      Nhận regex
      Bỏ ô trống ở cuối
      Khoảng trắng dư
    Locale
      Dấu chấm hay dấu phẩy
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **mẫu giấy mời in sẵn**: `Kính mời ______ tới dự lúc ______`. Chuỗi định dạng là tờ mẫu, `%s`, `%d` là chỗ trống.
> 2. Khi dạy, cho học sinh đoán `"a,b,,".split(",").length` rồi mới chạy. Không ai đoán đúng ở lần đầu.
> 3. Không cần thuộc hết ký hiệu. Nhớ năm cái: `%s`, `%d`, `%.2f`, `%-10s`, `%n`. Còn lại thì tra bảng.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1](./01-string-basics.md), [Bài 3](./03-string-builder.md) và [Exceptions](../exceptions/01-overview.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Text block: chuỗi nhiều dòng](#1-text-block-chuỗi-nhiều-dòng)
2. [Điền vào mẫu](#2-điền-vào-mẫu)
3. [Tách chuỗi](#3-tách-chuỗi)
4. [Chuỗi và số](#4-chuỗi-và-số)
5. [Locale: mỗi nơi viết số một kiểu](#5-locale-mỗi-nơi-viết-số-một-kiểu)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: từ file CSV tới báo cáo](#8-ví-dụ-tổng-hợp-từ-file-csv-tới-báo-cáo)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Xóm có đám cưới, nhờ ông Sáu làm 200 tấm **thiệp mời**. Nếu viết tay từng tấm thì tới Tết mới xong. Ông in sẵn một **tờ mẫu**:

> Kính mời ............ tới dự tiệc lúc ............ tại ............

Rồi chỉ việc điền vào chỗ trống. Chỗ tên thì dài ngắn khác nhau, nên ông chừa **đúng 20 ô** cho đẹp, tên ngắn thì để trống phần còn lại, nhìn cả chồng thiệp vẫn thẳng tắp.

Danh sách khách mời thì nhà trai gửi qua một tờ giấy, mỗi dòng một người, cách nhau bằng dấu phẩy:

> Mai,18:00,ban 5
>
> Hung,,ban 7
>
> Lan,18:30,

Ông phải **cắt** từng dòng theo dấu phẩy. Dòng của Hùng có ô giờ bỏ trống. Dòng của Lan thì chưa xếp bàn, ô cuối trống. Cậu con trai cắt nhanh quá, vứt luôn cái ô trống ở cuối dòng, thành ra dòng của Lan chỉ còn hai mảnh, và cậu cãi: *"Dòng này bị thiếu cột!"*

- Tờ mẫu là **chuỗi định dạng**, điền chỗ trống là **`formatted`**.
- Chừa đúng 20 ô là **độ rộng** `%-20s`.
- Cắt theo dấu phẩy là **`split(",")`**.
- Vứt mất ô trống ở cuối là cái bẫy nổi tiếng nhất của `split`.

![Một tờ mẫu thiệp có chỗ trống, và một dòng dữ liệu được cắt theo dấu phẩy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/04-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Text block** | Chuỗi nhiều dòng, nằm giữa hai cặp ba dấu nháy | Dán cả trang giấy vào |
| **Format (định dạng)** | Điền giá trị vào mẫu | Điền thiệp mời |
| **`%s`, `%d`** | Chỗ trống cho chữ, cho số nguyên | Dấu chấm chấm trên mẫu |
| **Parse (phân tích)** | Đổi chữ thành dữ liệu dùng được | Đọc tờ giấy rồi ghi vào sổ |
| **Delimiter (dấu ngăn)** | Ký tự ngăn cách các phần | Dấu phẩy giữa các cột |
| **CSV** | File mỗi dòng một bản ghi, các cột cách nhau bằng dấu phẩy | Danh sách khách mời |
| **`Locale`** | Quy ước của một vùng: dấu thập phân, ngày tháng | Mỗi nơi viết số một kiểu |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3.1, 3.2, 4.1 | In đẹp và tách được dữ liệu đơn giản |
| **Lần hai** | 2.2, 2.3, 3.3, 4.2, 8 | Canh cột, xử lý dữ liệu xấu |
| **Khi ôn phỏng vấn** | 5, 6, 7 | Hiểu `Locale` và các chi tiết hay bị hỏi |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Text block: chuỗi nhiều dòng

Trước Java 15, một đoạn JSON phải viết như thế này: `"{\n  \"name\": \"Mai\"\n}"`. Bây giờ:

```java
public class Main {
    public static void main(String[] args) {
        String json = """
                {
                  "name": "Mai",
                  "age": 20
                }
                """;
        System.out.print(json);
        System.out.println("lines: " + json.lines().count());
    }
}
```

**Kết quả:**

```text
{
  "name": "Mai",
  "age": 20
}
lines: 4
```

Ba quy tắc:

1. Sau `"""` mở đầu phải **xuống dòng ngay**.
2. Dấu nháy kép bên trong viết thoải mái, không cần `\"`.
3. Phần thụt lề **chung** của mọi dòng (kể cả dòng `"""` đóng) bị bỏ đi. Muốn thụt vào thì đẩy nội dung vào sâu hơn `"""` đóng.

![Phần thụt lề chung của mọi dòng bị cắt bỏ, phần thụt thêm được giữ lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/04-text-block.png)

Rất hợp cho câu lệnh SQL, JSON, HTML. Đặt `"""` đóng ngay sau chữ cuối cùng thì chuỗi **không** có dấu xuống dòng ở cuối.

---

## 2. Điền vào mẫu

### 2.1. formatted

```java
public class Main {
    public static void main(String[] args) {
        String name = "Mai";
        int orders = 3;
        double score = 8.456;

        System.out.println("%s has %d orders, score %.2f".formatted(name, orders, score));
        System.out.printf("%s has %d orders%n", name, orders);                  // in thẳng ra màn hình
        String s = String.format("%s!", name);                                  // cách viết cũ, y hệt
        System.out.println(s);
    }
}
```

**Kết quả:**

```text
Mai has 3 orders, score 8.46
Mai has 3 orders
Mai!
```

| Ký hiệu | Dành cho | Ví dụ |
| :--- | :--- | :--- |
| `%s` | Bất cứ thứ gì, gọi `toString()` | `Mai` |
| `%d` | Số nguyên | `42` |
| `%f` | Số thực, mặc định 6 số lẻ | `3.140000` |
| `%.2f` | Số thực, 2 số lẻ, có làm tròn | `3.14` |
| `%n` | Xuống dòng | (qua dòng mới) |
| `%%` | Dấu phần trăm thật | `%` |

Các giá trị được điền **theo đúng thứ tự**. `printf` không tự xuống dòng, nên phải có `%n`.

### 2.2. Canh cột

```java
public class Main {
    public static void main(String[] args) {
        String row = "|%-10s|%5d|%10.1f|%05d|";
        System.out.println(row.formatted("Milk tea", 2, 70.5, 7));
        System.out.println(row.formatted("Cake", 12, 1250.25, 42));
        System.out.println("%,d".formatted(1_250_000));
        System.out.println("%d%% done".formatted(80));
    }
}
```

**Kết quả:**

```text
|Milk tea  |    2|      70.5|00007|
|Cake      |   12|    1250.3|00042|
1,250,000
80% done
```

Đọc `%-10s` theo từng phần: dấu `%` mở đầu, dấu `-` là canh **trái** (không có thì canh phải), `10` là **độ rộng tối thiểu**, `s` là loại dữ liệu.

![Mổ xẻ ký hiệu %-10.2f thành từng phần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/04-format-spec.png)

| Viết | Nghĩa |
| :--- | :--- |
| `%5d` | Rộng 5 ô, canh phải |
| `%-5d` | Rộng 5 ô, canh trái |
| `%05d` | Rộng 5 ô, thiếu thì thêm số 0 |
| `%,d` | Có dấu phân cách hàng nghìn |
| `%.3s` | Chỉ lấy 3 ký tự đầu |

### 2.3. Sai mẫu thì lỗi lúc chạy

```java
import java.util.IllegalFormatException;

public class Main {
    static void attempt(String template, Object... values) {
        try {
            System.out.println(template.formatted(values));
        } catch (IllegalFormatException e) {
            System.out.println(e.getClass().getSimpleName() + ": " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        attempt("%d", "3");                       // cần số nguyên, đưa chuỗi
        attempt("%d", 3.5);
        attempt("%s and %s", "one");              // thiếu một giá trị
        attempt("%s", "one", "two");              // thừa thì bị lờ đi
        attempt("100%");                          // dấu % lẻ loi
    }
}
```

**Kết quả:**

```text
IllegalFormatConversionException: d != java.lang.String
IllegalFormatConversionException: d != java.lang.Double
MissingFormatArgumentException: Format specifier '%s'
one
UnknownFormatConversionException: Conversion = '%'
```

Trình biên dịch **không kiểm tra** giúp bạn. Mẫu sai chỉ lộ ra khi dòng đó chạy, nên câu thông báo lỗi hiếm khi được dùng tới cũng cần chạy thử một lần.

---

## 3. Tách chuỗi

### 3.1. split căn bản

`split` cắt chuỗi tại mỗi dấu ngăn và trả về một **mảng**. Dấu ngăn biến mất, chỉ còn các phần ở giữa. Muốn cắt theo dòng thì có `lines()`:

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        String line = "tea,2,35000";
        String[] parts = line.split(",");
        System.out.println(parts.length + " parts: " + Arrays.toString(parts));
        System.out.println("name = " + parts[0] + ", quantity = " + parts[1]);

        String text = "one\ntwo\n\nfour";
        text.lines().map(s -> "[" + s + "]").forEach(System.out::print);      // tách theo dòng
        System.out.println();
    }
}
```

**Kết quả:**

```text
3 parts: [tea, 2, 35000]
name = tea, quantity = 2
[one][two][][four]
```

Mọi phần nhận được đều là **chuỗi**, kể cả `"2"` và `"35000"`. Muốn tính tiền thì phải đổi sang số bằng `Integer.parseInt`. Ở dòng cuối, dòng trống giữa `two` và `four` vẫn được giữ lại thành một chuỗi rỗng `[]`.

### 3.2. Bẫy 1: ô trống ở cuối bị vứt đi

```java
import java.util.Arrays;

public class Main {
    static void show(String line) {
        System.out.println(line + "   " + Arrays.toString(line.split(",")) + "   " + Arrays.toString(line.split(",", -1)));
    }

    public static void main(String[] args) {
        show("Mai,18:00,ban 5");
        show("Hung,,ban 7");
        show("Lan,18:30,");
        show("Cuc,,");
    }
}
```

**Kết quả:**

```text
Mai,18:00,ban 5   [Mai, 18:00, ban 5]   [Mai, 18:00, ban 5]
Hung,,ban 7   [Hung, , ban 7]   [Hung, , ban 7]
Lan,18:30,   [Lan, 18:30]   [Lan, 18:30, ]
Cuc,,   [Cuc]   [Cuc, , ]
```

`split(",")` giữ ô trống ở **giữa**, nhưng **vứt hết** ô trống ở **cuối**. Dòng của Lan còn 2 phần, gọi `parts[2]` là `ArrayIndexOutOfBoundsException`.

> [!IMPORTANT]
> Đọc dữ liệu có cột thì luôn viết **`split(",", -1)`**. Số âm nghĩa là "giữ lại hết, đừng vứt gì".

### 3.3. Bẫy 2: split nhận biểu thức chính quy

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        System.out.println(Arrays.toString("192.168.1.10".split(".")));         // rỗng!
        System.out.println(Arrays.toString("192.168.1.10".split("\\.")));       // đúng
        System.out.println(Arrays.toString("a|b|c".split("|")));                // vụn ra từng ký tự
        System.out.println(Arrays.toString("a|b|c".split("\\|")));              // đúng

        System.out.println(Arrays.toString(" one  two ".split(" ")));           // bẫy 3: nhiều dấu cách
        System.out.println(Arrays.toString(" one  two ".strip().split("\\s+")));
    }
}
```

**Kết quả:**

```text
[]
[192, 168, 1, 10]
[a, |, b, |, c]
[a, b, c]
[, one, , two]
[one, two]
```

Trong biểu thức chính quy, `.` nghĩa là "ký tự bất kỳ" và `|` nghĩa là "hoặc". Muốn chúng là ký tự thường thì thêm `\\` phía trước. Những ký tự cần để ý: `. | * + ? ( ) [ ] { } ^ $ \`. Lý do đầy đủ nằm ở [bài 5](./05-regular-expressions.md).

---

## 4. Chuỗi và số

### 4.1. Đổi qua đổi lại

```java
public class Main {
    public static void main(String[] args) {
        int a = Integer.parseInt("42");
        double b = Double.parseDouble("3.5");
        boolean c = Boolean.parseBoolean("TRUE");
        System.out.println(a + 1 + " " + b * 2 + " " + c);

        String s = String.valueOf(42);                    // số thành chuỗi
        System.out.println(s.length());
        System.out.println(Integer.toBinaryString(10) + " " + Integer.toHexString(255)
                + " " + Integer.parseInt("ff", 16));

        for (String bad : new String[]{"12a", " 7", "3.0", "", "99999999999"}) {
            try {
                System.out.println(Integer.parseInt(bad));
            } catch (NumberFormatException e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

**Kết quả:**

```text
43 7.0 true
2
1010 ff 255
For input string: "12a"
For input string: " 7"
For input string: "3.0"
For input string: ""
For input string: "99999999999"
```

`parseInt` rất khó tính: thừa một dấu cách cũng không chịu, số quá lớn cũng không chịu (khoảng hơn 2 tỉ là hết cỡ của `int`). Vì vậy luôn `strip()` trước.

> [!WARNING]
> `Boolean.parseBoolean` thì ngược lại, quá dễ dãi: bất cứ thứ gì không phải chữ `true` đều ra `false`, không báo lỗi. `parseBoolean("yes")` là `false`.

### 4.2. Khi người dùng gõ bậy

```java
import java.util.OptionalInt;

public class Main {
    static OptionalInt toInt(String s) {
        if (s == null) {
            return OptionalInt.empty();
        }
        try {
            return OptionalInt.of(Integer.parseInt(s.strip()));
        } catch (NumberFormatException e) {
            return OptionalInt.empty();
        }
    }

    public static void main(String[] args) {
        System.out.println(toInt(" 15 "));
        System.out.println(toInt("fifteen"));
        System.out.println("quantity: " + toInt("").orElse(1));
    }
}
```

**Kết quả:**

```text
OptionalInt[15]
OptionalInt.empty
quantity: 1
```

Trả về `OptionalInt` để người gọi **phải** nghĩ tới trường hợp hỏng. Đừng trả về `0` hay `-1`: đó là những con số có thật, về sau không ai phân biệt được.

---

## 5. Locale: mỗi nơi viết số một kiểu

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.text.NumberFormat;
import java.util.Locale;

public class Main {
    public static void main(String[] args) {
        Locale vietnam = Locale.forLanguageTag("vi-VN");
        double price = 1_250_000.5;

        System.out.println(String.format(Locale.US, "%,.1f", price));
        System.out.println(String.format(vietnam, "%,.1f", price));
        System.out.println(NumberFormat.getCurrencyInstance(vietnam).format(1_250_000));
    }
}
```

**Kết quả:**

```text
1,250,000.5
1.250.000,5
1.250.000 ₫
```

Ở Mỹ, dấu **phẩy** ngăn hàng nghìn, dấu **chấm** ngăn phần lẻ. Việt Nam thì **ngược lại**. Không nói gì thì `formatted` dùng quy ước của máy đang chạy, nên cùng một dòng code mà máy bạn in `3.14`, máy khác in `3,14`.

Quy tắc đơn giản:

- Cho **người** đọc: dùng `Locale` của người đó.
- Cho **máy** đọc (JSON, CSV, câu lệnh SQL): luôn `Locale.ROOT` hoặc `Locale.US`. Ghi `3,14` vào file CSV là vỡ thành hai cột.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. formatted có chậm không?

Chậm hơn ghép bằng `+` khá nhiều, vì phải đọc tờ mẫu mỗi lần. In vài nghìn dòng báo cáo thì không cảm nhận được. Trong vòng lặp hàng triệu lần thì nên dùng `StringBuilder`.

### 6.2. %s với null và với đối tượng

`%s` gọi `toString()`, gặp `null` thì in chữ `null`, không báo lỗi. Đối tượng không ghi đè `toString()` thì in ra thứ như `Order@1b6d3586`, xem [bài Lớp và đối tượng](../oop/01-class-and-object.md#9-tostring-và-equals).

### 6.3. Có cách nào điền tên biến thẳng vào chuỗi không?

Kiểu `"Hi ${name}"` như JavaScript thì Java **chưa có**. Nó từng xuất hiện dưới dạng thử nghiệm ở Java 21 và 22 (String Templates), rồi bị rút lại để thiết kế lại. Hiện giờ dùng `formatted`.

### 6.4. split chậm vì regex?

Với dấu ngăn một ký tự thường như `","`, Java có đường tắt, không dùng tới bộ máy regex. Dấu ngăn phức tạp mà gọi hàng triệu lần thì nên tạo sẵn `Pattern` rồi gọi `pattern.split(line)`.

### 6.5. Đọc CSV thật

`split(",", -1)` chỉ đúng khi dữ liệu **không** chứa dấu phẩy. Gặp dòng `"Hanoi, Vietnam",5` có dấu nháy bao quanh thì hỏng. File CSV từ Excel hay từ người dùng thì hãy dùng thư viện (OpenCSV, Apache Commons CSV). Bài tập 11.3 sẽ cho bạn tự viết để hiểu.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Mấy phần?

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("a,b,,".split(",").length);
        System.out.println(",a,b".split(",").length);
        System.out.println("".split(",").length);
        System.out.println(",".split(",").length);
    }
}
```

**Kết quả:**

```text
2
3
1
0
```

Ô trống ở cuối bị vứt, ô trống ở **đầu** thì giữ. Chuỗi rỗng tách ra **một** phần (chính là chuỗi rỗng). Còn `","` tách ra hai ô trống, cả hai đều ở cuối, vứt sạch, còn 0.

### 7.2. Làm tròn

```java
import java.util.Locale;

public class Main {
    public static void main(String[] args) {
        System.out.println(String.format(Locale.US, "%.0f %.0f %.1f", 2.5, 3.5, 0.25));
        System.out.println((int) 2.9 + " " + Math.round(2.9));
    }
}
```

**Kết quả:**

```text
3 4 0.3
2 3
```

`%.0f` làm tròn nửa lên. Ép kiểu `(int)` thì **cắt bỏ** phần lẻ, không làm tròn.

### 7.3. Text block

```java
public class Main {
    public static void main(String[] args) {
        String a = """
            one
              two""";
        System.out.println(a.length());
        System.out.println(a.equals("one\n  two"));
    }
}
```

**Kết quả:**

```text
9
true
```

`one` ba ký tự, xuống dòng một, hai dấu cách, `two` ba ký tự: tổng cộng 9. Phần thụt lề chung bị bỏ, phần thụt thêm của `two` được giữ.

---

## 8. Ví dụ tổng hợp: từ file CSV tới báo cáo

Đọc danh sách bán hàng, bỏ qua dòng hỏng nhưng phải **nói rõ** hỏng ở đâu, rồi in báo cáo thẳng cột.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.TreeMap;

record Sale(String product, int quantity, long price, String note) {
    static Sale parse(String line) {
        String[] p = line.split(",", -1);                              // giữ cả ô trống ở cuối
        if (p.length != 4) {
            throw new IllegalArgumentException("expected 4 columns, got " + p.length);
        }
        String product = p[0].strip();
        if (product.isEmpty()) {
            throw new IllegalArgumentException("product is empty");
        }
        try {
            return new Sale(product, Integer.parseInt(p[1].strip()), Long.parseLong(p[2].strip()), p[3].strip());
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException("not a number: " + e.getMessage(), e);
        }
    }

    long total() {
        return quantity * price;
    }
}

public class Main {
    static final String CSV = """
            product,quantity,price,note
            Milk tea,2,35000,less sugar
            Cake,1,250000,
            Milk tea,x,35000,
            Coffee,3,29000
            ,1,1000,
            Milk tea,5,35000,

            """;

    public static void main(String[] args) {
        List<Sale> sales = new ArrayList<>();
        List<String> problems = new ArrayList<>();
        List<String> lines = CSV.lines().toList();
        for (int i = 1; i < lines.size(); i++) {                       // bỏ dòng tiêu đề
            if (lines.get(i).isBlank()) {
                continue;
            }
            try {
                sales.add(Sale.parse(lines.get(i)));
            } catch (IllegalArgumentException e) {
                problems.add("line %d: %s".formatted(i + 1, e.getMessage()));
            }
        }

        Map<String, long[]> byProduct = new TreeMap<>();               // [số lượng, thành tiền]
        for (Sale s : sales) {
            long[] sum = byProduct.computeIfAbsent(s.product(), k -> new long[2]);
            sum[0] += s.quantity();
            sum[1] += s.total();
        }

        Locale vn = Locale.forLanguageTag("vi-VN");
        System.out.println("%-12s %5s %12s".formatted("Product", "Qty", "Total"));
        System.out.println("-".repeat(31));
        byProduct.forEach((name, sum) ->
                System.out.println(String.format(vn, "%-12s %5d %,12d", name, sum[0], sum[1])));
        System.out.println();
        problems.forEach(System.out::println);
    }
}
```

**Kết quả:**

```text
Product        Qty        Total
-------------------------------
Cake             1      250.000
Milk tea         7      245.000

line 4: not a number: For input string: "x"
line 5: expected 4 columns, got 3
line 6: product is empty
```

Ba điều nên bắt chước:

- Việc đọc **một dòng** nằm trong `Sale.parse`, nên dễ kiểm tra riêng.
- Dòng hỏng không làm sập cả file, nhưng cũng không bị giấu: có số dòng và lý do.
- Tiêu đề và nội dung dùng **cùng độ rộng** cột (`-12`, `5`, `12`) nên thẳng hàng.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `split(",")` khi đọc dữ liệu có cột | Mất ô trống ở cuối. Dùng `split(",", -1)` |
| 2 | `split(".")`, `split("\|")` | Là regex. Viết `split("\\.")`, `split("\\|")` |
| 3 | `parseInt` mà không `strip()` | Dư một dấu cách là lỗi |
| 4 | Bắt `NumberFormatException` rồi trả về 0 | Không ai biết dữ liệu hỏng. Dùng `Optional` hoặc báo rõ |
| 5 | `%d` cho số thực, `%f` cho số nguyên | Lỗi lúc chạy |
| 6 | Viết `100%` trong mẫu | Phải là `100%%` |
| 7 | Quên `%n` ở cuối `printf` | Mọi thứ dính một dòng |
| 8 | Ghi số vào file bằng `Locale` của máy | Máy Việt Nam ghi `3,14`, máy khác đọc sai. Dùng `Locale.ROOT` |
| 9 | `parseBoolean("yes")` | Ra `false` trong im lặng |
| 10 | Dùng `split` cho CSV có dấu nháy | Vỡ cột. Dùng thư viện |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Text block** `"""` cho chuỗi nhiều dòng: SQL, JSON.
> - `"...".formatted(...)`: `%s` chữ, `%d` số nguyên, `%.2f` hai số lẻ, `%n` xuống dòng, `%%` dấu phần trăm.
> - Canh cột: `%-10s` trái, `%10s` phải, `%05d` thêm số 0, `%,d` ngăn hàng nghìn.
> - `split(",", -1)` để **giữ ô trống ở cuối**.
> - `split` nhận **regex**: dấu chấm phải viết `"\\."`.
> - `Integer.parseInt(s.strip())`, hỏng thì `NumberFormatException`.
> - Cho người đọc thì dùng `Locale` của họ, cho máy đọc thì `Locale.ROOT`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Thời lượng video

Viết `duration(int seconds)`: dưới một giờ thì `4:05`, từ một giờ trở lên thì `1:02:03`.

**Kết quả cần in ra** cho 0, 65, 245, 3600, 3723:

```text
0:00
1:05
4:05
1:00:00
1:02:03
```

<details>
<summary><b>Gợi ý</b></summary>

Giờ là `seconds / 3600`, phút là `seconds % 3600 / 60`, giây là `seconds % 60`. Dùng `%02d` cho phần luôn cần hai chữ số.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static String duration(int seconds) {
        int h = seconds / 3600;
        int m = seconds % 3600 / 60;
        int s = seconds % 60;
        return h > 0 ? "%d:%02d:%02d".formatted(h, m, s) : "%d:%02d".formatted(m, s);
    }

    public static void main(String[] args) {
        for (int t : new int[]{0, 65, 245, 3600, 3723}) {
            System.out.println(duration(t));
        }
    }
}
```

</details>

### 11.2. Vừa: Đọc file cấu hình

Đọc chuỗi kiểu `application.properties` thành `Map<String, String>`: bỏ dòng trống, bỏ dòng bắt đầu bằng `#`, cắt tại dấu `=` **đầu tiên** (giá trị có thể chứa dấu `=`), bỏ khoảng trắng hai đầu. Dòng không có `=` thì ném lỗi kèm số dòng.

**Kết quả cần in ra:**

```text
{url=jdbc:mysql://localhost/shop?useSSL=false, user=root, password=}
line 2: missing '='
```

<details>
<summary><b>Gợi ý</b></summary>

`split("=", 2)` chỉ cắt tối đa thành hai phần. Hoặc `indexOf('=')` rồi `substring`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public class Main {
    static Map<String, String> read(String text) {
        Map<String, String> result = new LinkedHashMap<>();
        List<String> lines = text.lines().toList();
        for (int i = 0; i < lines.size(); i++) {
            String line = lines.get(i).strip();
            if (line.isEmpty() || line.startsWith("#")) {
                continue;
            }
            String[] pair = line.split("=", 2);
            if (pair.length < 2) {
                throw new IllegalArgumentException("line " + (i + 1) + ": missing '='");
            }
            result.put(pair[0].strip(), pair[1].strip());
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(read("""
                # database
                url = jdbc:mysql://localhost/shop?useSSL=false

                user=root
                password=
                """));
        try {
            read("user=root\nport 8080");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

`split("=", 2)` có số dương nên không vứt ô trống: `password=` cho ra giá trị rỗng, đúng ý.

</details>

### 11.3. Khó: CSV có dấu nháy

Viết `parseCsv(String line)` trả về danh sách các cột, hiểu được dấu nháy: bên trong `"..."` thì dấu phẩy là chữ thường, và `""` là một dấu nháy thật.

**Kết quả cần in ra** cho dòng `Mai,"Hanoi, Vietnam","say ""hi""",,5`:

```text
[Mai]
[Hanoi, Vietnam]
[say "hi"]
[]
[5]
```

<details>
<summary><b>Gợi ý</b></summary>

Đi từng ký tự với một cờ `inQuotes`. Gặp `"` khi đang trong nháy: nếu ký tự kế tiếp cũng là `"` thì thêm một dấu nháy và nhảy qua, không thì tắt cờ. Gặp `,` khi **không** trong nháy thì kết thúc cột. Nhớ cột cuối cùng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static List<String> parseCsv(String line) {
        List<String> columns = new ArrayList<>();
        StringBuilder current = new StringBuilder();
        boolean inQuotes = false;
        for (int i = 0; i < line.length(); i++) {
            char c = line.charAt(i);
            if (inQuotes) {
                if (c != '"') {
                    current.append(c);
                } else if (i + 1 < line.length() && line.charAt(i + 1) == '"') {
                    current.append('"');
                    i++;                                        // nhảy qua dấu nháy thứ hai
                } else {
                    inQuotes = false;
                }
            } else if (c == '"') {
                inQuotes = true;
            } else if (c == ',') {
                columns.add(current.toString());
                current.setLength(0);
            } else {
                current.append(c);
            }
        }
        if (inQuotes) {
            throw new IllegalArgumentException("missing closing quote");
        }
        columns.add(current.toString());
        return columns;
    }

    public static void main(String[] args) {
        for (String column : parseCsv("Mai,\"Hanoi, Vietnam\",\"say \"\"hi\"\"\",,5")) {
            System.out.println("[" + column + "]");
        }
    }
}
```

Kiểu viết "đi từng ký tự và nhớ mình đang ở trạng thái nào" gọi là **máy trạng thái** (state machine). Trình biên dịch và bộ đọc JSON đều bắt đầu từ ý tưởng này.

</details>

---

## 12. Câu hỏi ôn tập

### Text block

<details>
<summary><b>Câu 1:</b> Text block dùng để làm gì?</summary>

Viết chuỗi nhiều dòng mà không cần `\n` và `\"`. Rất hợp để viết JSON, câu SQL, HTML ngay trong code: nhìn sao thì ra vậy.

</details>

<details>
<summary><b>Câu 2:</b> Sau dấu <code>"""</code> mở đầu phải làm gì?</summary>

Xuống dòng ngay. Viết chữ ngay sau `"""` thì lỗi biên dịch. Dòng đầu tiên của nội dung là dòng kế tiếp.

</details>

<details>
<summary><b>Câu 3:</b> Phần thụt lề của text block được xử lý thế nào?</summary>

Phần thụt chung của mọi dòng bị bỏ, phần thụt thêm được giữ.

</details>

<details>
<summary><b>Câu 4:</b> Text block có từ Java mấy?</summary>

Java 15. Dự án còn chạy Java 8 hay Java 11 thì chưa dùng được, phải ghép bằng `+` và `\n`.

</details>

### Định dạng

<details>
<summary><b>Câu 5:</b> <code>%s</code>, <code>%d</code>, <code>%.2f</code> dành cho gì?</summary>

Bất cứ giá trị nào dưới dạng chữ, số nguyên, và số thực với hai số lẻ.

</details>

<details>
<summary><b>Câu 6:</b> <code>%-10s</code> và <code>%10s</code> khác nhau thế nào?</summary>

Cùng rộng 10 ô, cái đầu canh trái, cái sau canh phải. Dấu trừ nghĩa là canh trái. Tên người thường canh trái, còn số tiền thường canh phải để các hàng đơn vị thẳng cột.

</details>

<details>
<summary><b>Câu 7:</b> <code>%05d</code> với số 42 ra gì?</summary>

`00042`. Số 5 là độ rộng, số 0 đứng trước nghĩa là lấp chỗ trống bằng số 0. Hay dùng cho mã đơn hàng, giờ phút (`%02d:%02d`).

</details>

<details>
<summary><b>Câu 8:</b> In dấu phần trăm trong chuỗi định dạng thế nào?</summary>

Viết `%%`. Một dấu `%` đứng một mình bị hiểu là bắt đầu một chỗ trống. `"%d%%".formatted(80)` ra `80%`.

</details>

<details>
<summary><b>Câu 9:</b> <code>%,d</code> làm gì?</summary>

Thêm dấu phân cách hàng nghìn. `1500000` in ra `1,500,000` hoặc `1.500.000` tùy `Locale`. Muốn chắc chắn thì ghi rõ `Locale`.

</details>

<details>
<summary><b>Câu 10:</b> Dùng <code>%d</code> cho chuỗi <code>"3"</code> thì sao?</summary>

Ném `IllegalFormatConversionException` lúc chạy. Trình biên dịch không kiểm tra giúp, vì với nó đây chỉ là một chuỗi bình thường. Đổi sang số trước bằng `Integer.parseInt`, hoặc dùng `%s`.

</details>

<details>
<summary><b>Câu 11:</b> Thừa giá trị so với số chỗ trống thì sao?</summary>

Phần thừa bị bỏ qua, không báo lỗi. Ngược lại, **thiếu** giá trị thì ném `MissingFormatArgumentException`.

</details>

<details>
<summary><b>Câu 12:</b> <code>printf</code> có tự xuống dòng không?</summary>

Không. Thêm `%n`. `%n` là dấu xuống dòng đúng theo hệ điều hành đang chạy, còn `\n` luôn là một ký tự cố định.

</details>

### Tách

<details>
<summary><b>Câu 13:</b> <code>"a,b,,".split(",")</code> ra mấy phần?</summary>

Hai, vì các ô trống ở cuối bị bỏ. Đây là quy tắc mặc định của `split`, và là nguyên nhân đọc file CSV bị thiếu cột cuối.

</details>

<details>
<summary><b>Câu 14:</b> Làm sao giữ lại ô trống ở cuối?</summary>

`split(",", -1)`. Số âm nghĩa là không giới hạn số phần và không vứt ô trống. `"a,b,,".split(",", -1)` ra 4 phần.

</details>

<details>
<summary><b>Câu 15:</b> Ô trống ở giữa và ở đầu có bị bỏ không?</summary>

Không. `",a,,b".split(",")` ra 4 phần: rỗng, `a`, rỗng, `b`. Chỉ các ô trống nằm liền nhau ở **cuối** mới bị bỏ.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao <code>"1.2.3".split(".")</code> ra mảng rỗng?</summary>

`split` nhận regex, dấu chấm là ký tự bất kỳ nên mọi thứ thành dấu ngăn.

</details>

<details>
<summary><b>Câu 17:</b> Tách theo dấu chấm thật thì viết thế nào?</summary>

`split("\\.")`. Trong regex, `\.` là dấu chấm thật. Trong chuỗi Java, dấu `\` phải viết hai lần. Cách khác là `split(Pattern.quote("."))`.

</details>

<details>
<summary><b>Câu 18:</b> Tách theo một hoặc nhiều khoảng trắng thế nào?</summary>

`s.strip().split("\\s+")`. `strip()` trước để khoảng trắng ở đầu không tạo ra một ô rỗng đứng đầu mảng.

</details>

<details>
<summary><b>Câu 19:</b> <code>split("=", 2)</code> nghĩa là gì?</summary>

Cắt tối đa thành 2 phần, tức là chỉ cắt ở dấu `=` đầu tiên. Nhờ vậy `"url=a?b=c".split("=", 2)` ra `url` và `a?b=c`, phần sau còn nguyên dù có thêm dấu `=`.

</details>

<details>
<summary><b>Câu 20:</b> Tách một chuỗi thành các dòng bằng gì?</summary>

`text.lines()`. Nó trả về một `Stream<String>` và hiểu cả `\n` lẫn `\r\n`, nên an toàn hơn `split("\n")` với file soạn trên Windows.

</details>

### Số

<details>
<summary><b>Câu 21:</b> Đổi <code>"42"</code> thành số thế nào?</summary>

`Integer.parseInt("42")`. Kết quả là `int`. Còn `Integer.valueOf("42")` ra `Integer`. Số thực thì dùng `Double.parseDouble`.

</details>

<details>
<summary><b>Câu 22:</b> <code>Integer.parseInt(" 42")</code> thì sao?</summary>

Ném `NumberFormatException` vì có dấu cách. Phải `strip()` trước.

</details>

<details>
<summary><b>Câu 23:</b> Đổi số thành chuỗi thế nào?</summary>

`String.valueOf(n)`. Cách `"" + n` cũng ra kết quả đó, nhưng `String.valueOf(n)` nói rõ ý định hơn.

</details>

<details>
<summary><b>Câu 24:</b> <code>Boolean.parseBoolean("yes")</code> ra gì?</summary>

`false`, không báo lỗi. Chỉ chuỗi `true` (không kể hoa thường) mới ra `true`, mọi thứ khác đều là `false`, kể cả `null`. Vì vậy phải tự kiểm tra dữ liệu nhập.

</details>

<details>
<summary><b>Câu 25:</b> Người dùng nhập số sai thì hàm nên trả về gì?</summary>

`OptionalInt.empty()` hoặc báo lỗi rõ ràng, không trả về 0 hay -1.

</details>

### Locale

<details>
<summary><b>Câu 26:</b> Vì sao cùng một dòng <code>formatted</code> mà hai máy in khác nhau?</summary>

Nó dùng `Locale` mặc định của máy: nơi dùng dấu chấm, nơi dùng dấu phẩy.

</details>

<details>
<summary><b>Câu 27:</b> Ghi số ra file cho máy khác đọc thì dùng <code>Locale</code> nào?</summary>

`Locale.ROOT` hoặc `Locale.US`. Hai cái này luôn dùng dấu chấm cho phần thập phân, chạy ở máy nào cũng ra giống nhau.

</details>

<details>
<summary><b>Câu 28:</b> In tiền Việt Nam bằng gì?</summary>

`NumberFormat.getCurrencyInstance(Locale.forLanguageTag("vi-VN"))`.

</details>

### Thực tế

<details>
<summary><b>Câu 29:</b> Khi nào <code>split(",", -1)</code> không đủ để đọc CSV?</summary>

Khi dữ liệu có dấu phẩy nằm trong dấu nháy. Khi đó dùng thư viện.

</details>

<details>
<summary><b>Câu 30:</b> Đọc file gặp một dòng hỏng thì nên làm gì?</summary>

Bỏ qua dòng đó nhưng ghi lại số dòng và lý do, rồi đọc tiếp.

</details>

---

| [« Bài 3: StringBuilder](./03-string-builder.md) | [Về đầu trang](#bài-4-định-dạng-và-tách-chuỗi-formatting-and-parsing) | [Bài 5: Biểu thức chính quy »](./05-regular-expressions.md) |
| :--- | :---: | ---: |
