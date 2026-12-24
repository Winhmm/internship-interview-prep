# Bài 3: Ghép chuỗi cho nhanh (StringBuilder)

> **Java Core · String · Bài 3/7**
>
> Ghép 160.000 ký tự bằng dấu `+` trong vòng lặp mất hơn một giây. Cũng việc đó với `StringBuilder` thì chưa tới một phần nghìn giây. Không phải máy yếu, mà vì chuỗi **bất biến**: mỗi lần ghép là chép lại toàn bộ từ đầu. Bài này cho bạn thấy tận mắt chuyện gì xảy ra, dạy bạn dùng `StringBuilder` thành thạo, và chỉ ra khi nào dấu `+` vẫn hoàn toàn ổn.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích vì sao ghép bằng `+` trong vòng lặp lại chậm
- [x] Dùng `StringBuilder`: `append`, `insert`, `reverse`, `deleteCharAt`, `setLength`
- [x] Hiểu bên trong nó hoạt động ra sao, vì sao nhanh
- [x] Phân biệt `String`, `StringBuilder`, `StringBuffer`, câu phỏng vấn kinh điển
- [x] Biết khi nào dùng `+`, `String.join`, hay `StringBuilder`

**Bản đồ bài học:**

```mermaid
mindmap
  root((StringBuilder))
    Vì sao cần
      Ghép trong vòng lặp
      Mỗi lần chép lại hết
    Dùng
      append
      insert và reverse
      deleteCharAt
      setLength
    Bên trong
      Mảng có chỗ trống
      Đầy thì tăng gấp đôi
    Anh em
      String không đổi
      StringBuffer có khóa
    Chọn
      Một dòng thì dùng +
      Có dấu ngăn thì join
      Vòng lặp thì builder
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **bảng viết phấn**: viết thêm, xóa, sửa thoải mái. Ưng ý rồi mới khắc lên đá (`toString()`).
> 2. Khi dạy, cho một em chép câu "Hôm nay trời đẹp" theo luật bất biến: mỗi lần thêm một chữ phải **chép lại cả câu** ra tờ giấy mới. Em khác viết tiếp trên một tờ. Cả lớp cười là hiểu.
> 3. Chạy ví dụ đo thời gian ở [mục 1](#1-vì-sao-dấu--trong-vòng-lặp-lại-chậm) trên chính máy bạn, rồi tăng gấp đôi số lần.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Làm quen với chuỗi](./01-string-basics.md). Đã học [ArrayList](../collections/03-array-list.md) thì mục 3 sẽ rất quen.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21 trên máy 2 lõi.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao dấu + trong vòng lặp lại chậm?](#1-vì-sao-dấu--trong-vòng-lặp-lại-chậm)
2. [Dùng StringBuilder](#2-dùng-stringbuilder)
3. [Bên trong: vì sao nó nhanh?](#3-bên-trong-vì-sao-nó-nhanh)
4. [Dùng cái nào?](#4-dùng-cái-nào)
5. [StringBuffer là gì?](#5-stringbuffer-là-gì)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: in hóa đơn](#8-ví-dụ-tổng-hợp-in-hóa-đơn)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Có người đặt ông Sáu khắc một bài thơ dài, nhưng khách lại **đọc từng chữ một**, đọc tới đâu đòi khắc tới đó.

Chữ thứ nhất: khắc một tấm có một chữ. Chữ thứ hai: đá không viết thêm được, ông phải khắc **tấm mới** có hai chữ. Chữ thứ ba: tấm mới có ba chữ, hai chữ đầu phải khắc lại. Tới chữ thứ một trăm, ông đã khắc hơn **năm nghìn** chữ, và sân sau chất chín mươi chín tấm bảng bỏ đi.

Hôm sau ông mua một **tấm bảng đen**. Khách đọc, ông viết phấn. Khách đổi ý, ông lau đi viết lại. Khách đọc xong cả bài, gật đầu, ông mới khắc lên đá **một lần duy nhất**.

- Khắc lại từ đầu cho mỗi chữ là **`+` trong vòng lặp**.
- Tấm bảng đen là **`StringBuilder`**.
- Viết thêm là **`append`**, lau đi là **`deleteCharAt`** hay `setLength`.
- Khắc lên đá lần cuối là **`toString()`**.

![Khắc lại cả câu cho mỗi chữ mới, so với viết phấn một lần rồi khắc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`StringBuilder`** | Chuỗi sửa được | Bảng viết phấn |
| **`append`** | Viết thêm vào cuối | Viết tiếp |
| **Capacity (sức chứa)** | Số ký tự chứa được trước khi phải đổi bảng to hơn | Kích thước tấm bảng |
| **`toString()`** | Chốt lại thành `String` | Khắc lên đá |
| **`StringBuffer`** | Bản cũ của `StringBuilder`, có khóa cho nhiều luồng | Bảng đen có ổ khóa |
| **Nối dây (chaining)** | Gọi liền nhau: `.append(a).append(b)` | Đọc một hơi |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 4 | Biết khi nào dùng gì, dùng được ngay |
| **Lần hai** | 2.2, 2.3, 8 | Dùng thành thạo |
| **Khi ôn phỏng vấn** | 3, 5, 6, 7 | Giải thích bên trong, phân biệt với `StringBuffer` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao dấu + trong vòng lặp lại chậm?

```java
public class Main {
    static long withPlus(int n) {
        long start = System.nanoTime();
        String s = "";
        for (int i = 0; i < n; i++) {
            s += "x";                                  // mỗi vòng: chép lại TOÀN BỘ s
        }
        return (System.nanoTime() - start) / 1_000_000;
    }

    static long withBuilder(int n) {
        long start = System.nanoTime();
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < n; i++) {
            sb.append("x");                            // chỉ viết thêm một chữ
        }
        String s = sb.toString();
        return (System.nanoTime() - start) / 1_000_000;
    }

    public static void main(String[] args) {
        withPlus(20_000);                              // chạy nháp cho máy ảo quen việc
        withBuilder(20_000);
        long small = withPlus(40_000);
        long big = withPlus(160_000);
        long builder = withBuilder(160_000);
        System.out.println("4 times more characters, more than 8 times slower: " + (big > small * 8));
        System.out.println("builder is more than 50 times faster: " + (big > builder * 50));
    }
}
```

**Kết quả:**

```text
4 times more characters, more than 8 times slower: true
builder is more than 50 times faster: true
```

Trên máy thử nghiệm: 40.000 ký tự mất khoảng 0,1 giây, 160.000 ký tự mất khoảng **1,5 giây**, còn `StringBuilder` thì dưới một phần nghìn giây. Dữ liệu tăng 4 lần mà thời gian tăng hơn 10 lần, vì số chữ phải chép là:

> 1 + 2 + 3 + ... + n, tức khoảng **n² / 2**

![Hình tam giác các lần chép của dấu cộng, so với một đường thẳng của StringBuilder](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/03-triangle.png)

Đây là thuật toán O(n²) nấp trong một dấu `+` vô hại. Với 100 ký tự thì chẳng ai nhận ra. Với một báo cáo vài trăm nghìn dòng thì máy chủ đứng hình.

---

## 2. Dùng StringBuilder

### 2.1. Ba bước

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder();            // 1. lấy bảng đen
        for (int i = 1; i <= 5; i++) {
            sb.append(i).append(' ');                      // 2. viết: chuỗi, số, ký tự, gì cũng được
        }
        String result = sb.toString();                     // 3. khắc lên đá
        System.out.println("[" + result + "]");
        System.out.println("[" + result.strip() + "]");
    }
}
```

**Kết quả:**

```text
[1 2 3 4 5 ]
[1 2 3 4 5]
```

`append` trả về chính cái builder đó, nên nối dây được: `.append(i).append(' ')`.

### 2.2. Sửa, xóa, đảo

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("pho ngon");

        sb.insert(0, "quan ");             System.out.println(sb);      // chèn vào vị trí 0
        sb.setCharAt(0, 'Q');              System.out.println(sb);      // đổi một ký tự
        sb.replace(5, 8, "bun");           System.out.println(sb);      // thay đoạn từ 5 tới trước 8
        sb.delete(8, sb.length());         System.out.println(sb);      // xóa từ 8 tới hết
        sb.deleteCharAt(sb.length() - 1);  System.out.println(sb);      // xóa ký tự cuối
        sb.reverse();                      System.out.println(sb);      // đảo ngược
        System.out.println(sb.length() + " " + sb.charAt(0) + " " + sb.indexOf("Q"));
    }
}
```

**Kết quả:**

```text
quan pho ngon
Quan pho ngon
Quan bun ngon
Quan bun
Quan bu
ub nauQ
7 u 6
```

Khác hẳn `String`: **không cần gán lại**, vì chính cái bảng đen bị sửa. Các con số vị trí vẫn theo quy tắc cũ: lấy đầu, không lấy cuối.

### 2.3. Ba mẹo hay dùng

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> items = List.of("tea", "cake", "milk");

        StringBuilder a = new StringBuilder();             // mẹo 1: thêm dấu ngăn TRƯỚC, trừ lần đầu
        for (String item : items) {
            if (!a.isEmpty()) {
                a.append(", ");
            }
            a.append(item);
        }
        System.out.println(a);

        StringBuilder b = new StringBuilder();             // mẹo 2: thêm dư rồi cắt đuôi
        for (String item : items) {
            b.append(item).append(", ");
        }
        b.setLength(b.length() - 2);
        System.out.println(b);

        a.setLength(0);                                    // mẹo 3: lau sạch để dùng lại
        a.append("again");
        System.out.println(a + ", length " + a.length());
    }
}
```

**Kết quả:**

```text
tea, cake, milk
tea, cake, milk
again, length 5
```

> [!WARNING]
> Mẹo 2 hỏng khi danh sách **rỗng**: `setLength(-2)` ném lỗi. Mẹo 1 thì không. Và nếu chỉ cần nối có dấu ngăn, `String.join(", ", items)` là đủ, xem mục 4. (`isEmpty()` của `StringBuilder` có từ Java 15, bản cũ hơn thì viết `a.length() > 0`.)

---

## 3. Bên trong: vì sao nó nhanh?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Giống hệt `ArrayList`: bên trong là một mảng **có sẵn chỗ trống**. Viết thêm thì điền vào chỗ trống. Hết chỗ thì xin mảng lớn hơn, chép sang.

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder();
        int last = -1;
        for (int i = 0; i <= 150; i++) {
            if (sb.capacity() != last) {
                last = sb.capacity();
                System.out.println("length " + sb.length() + " -> capacity " + last);
            }
            sb.append('x');
        }
    }
}
```

**Kết quả:**

```text
length 0 -> capacity 16
length 17 -> capacity 34
length 35 -> capacity 70
length 71 -> capacity 142
length 143 -> capacity 286
```

Mặc định có 16 chỗ, mỗi lần đầy thì tăng thành **gấp đôi cộng 2**. Từ 0 tới 150 ký tự chỉ phải đổi bảng bốn lần. Tới một triệu ký tự cũng chỉ khoảng mười sáu lần. Trung bình mỗi `append` là O(1).

![Bảng 16 chỗ đầy thì đổi sang bảng 34 chỗ rồi viết tiếp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/03-capacity.png)

Biết trước độ dài thì cho luôn: `new StringBuilder(10_000)`. Đỡ được vài lần chép, nhưng chỉ đáng làm khi chuỗi rất dài.

---

## 4. Dùng cái nào?

| Tình huống | Dùng | Ví dụ |
| :--- | :--- | :--- |
| Ghép vài thứ trong **một biểu thức** | Dấu `+` | `"Hi " + name + "!"` |
| Nối danh sách có dấu ngăn | `String.join` | `String.join(", ", names)` |
| Nối từ stream | `Collectors.joining` | `.collect(joining(", ", "[", "]"))` |
| Theo mẫu, canh cột | `formatted` | [bài 4](./04-formatting-and-parsing.md) |
| Lặp lại một chuỗi | `repeat` | `"-".repeat(20)` |
| **Vòng lặp**, có điều kiện, cần sửa | `StringBuilder` | `sb.append(x)` |

```java
import java.util.List;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("An", "Binh", "Chi");
        System.out.println(String.join(" - ", names));
        System.out.println(names.stream()
                .map(String::toUpperCase)
                .collect(Collectors.joining(", ", "[", "]")));
    }
}
```

**Kết quả:**

```text
An - Binh - Chi
[AN, BINH, CHI]
```

**Đừng đi quá đà.** `new StringBuilder().append("Hi ").append(name).append("!").toString()` vừa dài vừa khó đọc, mà không nhanh hơn `"Hi " + name + "!"`. Trong một biểu thức, trình biên dịch đã lo việc ghép sao cho chỉ chép một lần.

Dấu `+` chỉ có hại khi nó nằm trong **vòng lặp và cộng dồn vào cùng một biến**. Thấy `s +=` bên trong `for` là lúc đổi.

---

## 5. StringBuffer là gì?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

`StringBuffer` có từ Java 1.0, `StringBuilder` có từ Java 5. Hai lớp có **cùng các phương thức**. Khác nhau đúng một điểm: mọi phương thức của `StringBuffer` đều có [`synchronized`](../multithreading/02-synchronized.md).

```java
public class Main {
    interface Board {
        void write(char c);
    }

    static void twoThreads(Board board) throws InterruptedException {
        Runnable job = () -> {
            for (int i = 0; i < 2_000_000; i++) {
                board.write('x');
            }
        };
        Thread a = new Thread(job);
        Thread b = new Thread(job);
        a.setUncaughtExceptionHandler((t, e) -> { });       // builder có thể ném lỗi giữa chừng
        b.setUncaughtExceptionHandler((t, e) -> { });
        a.start();
        b.start();
        a.join();
        b.join();
    }

    public static void main(String[] args) throws InterruptedException {
        StringBuilder builder = new StringBuilder();
        StringBuffer buffer = new StringBuffer();
        twoThreads(builder::append);
        twoThreads(buffer::append);
        System.out.println("StringBuilder has 4000000 characters: " + (builder.length() == 4_000_000));
        System.out.println("StringBuffer  has 4000000 characters: " + (buffer.length() == 4_000_000));
    }
}
```

**Kết quả:**

```text
StringBuilder has 4000000 characters: false
StringBuffer  has 4000000 characters: true
```

| | `String` | `StringBuilder` | `StringBuffer` |
| :--- | :--- | :--- | :--- |
| Sửa được | Không | Có | Có |
| An toàn với nhiều luồng | Có (vì bất biến) | **Không** | Có (vì có khóa) |
| Tốc độ khi ghép nhiều | Chậm | **Nhanh nhất** | Nhanh, có thêm chi phí khóa |
| Dùng khi | Mặc định | Ghép trong vòng lặp | Hầu như không còn dùng |

Vì sao `StringBuffer` hầu như bị bỏ? Vì ghép chuỗi gần như luôn xảy ra trong **một phương thức**, với biến cục bộ, chỉ một luồng thấy. Khóa ở đó là thừa. Và ngay cả khi nhiều luồng cùng ghi, khóa từng `append` cũng không đủ: hai câu của hai luồng vẫn bị trộn chữ vào nhau.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. equals của StringBuilder

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder a = new StringBuilder("tea");
        StringBuilder b = new StringBuilder("tea");
        System.out.println(a.equals(b));                          // không so nội dung!
        System.out.println(a.toString().equals(b.toString()));
        System.out.println(a.compareTo(b) == 0);                  // từ Java 11
    }
}
```

**Kết quả:**

```text
false
true
true
```

`StringBuilder` không ghi đè `equals`, nên nó so như `==`. Lý do cũng là vì nó sửa được: dùng làm khóa của `HashMap` thì rất nguy hiểm.

### 6.2. Dấu + được dịch ra thành gì?

Trước Java 9, `a + b + c` được dịch thành `new StringBuilder().append(a).append(b).append(c).toString()`. Từ Java 9, nó dùng một cơ chế khác (`invokedynamic`) tính trước tổng độ dài rồi chép một lần. Cả hai đều chỉ tối ưu trong **một biểu thức**, không gộp được các vòng lặp.

### 6.3. append(char) và append(int)

`sb.append('a')` thêm chữ `a`. `sb.append('a' + 1)` thêm `98`, vì `char + int` ra `int`. Muốn chữ `b` thì `sb.append((char) ('a' + 1))`.

### 6.4. Ghép chuỗi khi ghi log

`log.debug("order " + order)` ghép chuỗi **kể cả khi** mức debug đang tắt. Viết `log.debug("order {}", order)` thì chỉ ghép khi thật sự ghi. Đọc thêm ở [Exceptions bài 6](../exceptions/06-best-practices.md#3-ghi-log).

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Truyền vào phương thức

```java
public class Main {
    static void change(String s, StringBuilder sb) {
        s += "!";
        sb.append("!");
    }

    public static void main(String[] args) {
        String s = "hi";
        StringBuilder sb = new StringBuilder("hi");
        change(s, sb);
        System.out.println(s + " " + sb);
    }
}
```

**Kết quả:**

```text
hi hi!
```

Đề phỏng vấn kinh điển. Với `s`, phương thức chỉ cho biến **của riêng nó** chỉ sang tấm bảng mới. Với `sb`, nó viết lên **chính cái bảng** mà `main` đang cầm.

### 7.2. Số trong constructor

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder a = new StringBuilder(5);
        StringBuilder b = new StringBuilder("5");
        System.out.println(a.length() + " " + a.capacity() + " " + b.length() + " " + b.capacity());
    }
}
```

**Kết quả:**

```text
0 5 1 17
```

Truyền số là truyền **sức chứa**, bảng vẫn trống. Truyền chuỗi thì sức chứa là 16 cộng độ dài chuỗi.

### 7.3. Hai biến, một bảng

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder a = new StringBuilder("ab");
        StringBuilder b = a.append("c").reverse();
        b.append("d");
        System.out.println(a + " " + (a == b));
    }
}
```

**Kết quả:**

```text
cbad true
```

`append` và `reverse` trả về **chính nó**, nên `a` và `b` là một.

---

## 8. Ví dụ tổng hợp: in hóa đơn

Hóa đơn có tiêu đề, các dòng hàng canh thẳng cột, dòng kẻ và tổng tiền. Phần nào cần vòng lặp, cần điều kiện thì dùng builder, phần nào có công cụ gọn hơn thì dùng công cụ đó.

```java
import java.util.List;

record Line(String name, int quantity, int price) {
    int total() {
        return quantity * price;
    }
}

class Receipt {
    private static final int WIDTH = 30;

    private static String padRight(String s, int width) {
        return s.length() >= width ? s.substring(0, width) : s + " ".repeat(width - s.length());
    }

    private static String padLeft(String s, int width) {
        return " ".repeat(Math.max(0, width - s.length())) + s;
    }

    private static String center(String s) {
        return " ".repeat((WIDTH - s.length()) / 2) + s;
    }

    private static String money(int amount) {                       // 1250000 thành 1.250.000
        StringBuilder sb = new StringBuilder(String.valueOf(amount));
        for (int i = sb.length() - 3; i > 0; i -= 3) {
            sb.insert(i, '.');
        }
        return sb.toString();
    }

    static String print(String shop, List<Line> lines, int discount) {
        StringBuilder sb = new StringBuilder();
        String rule = "-".repeat(WIDTH);
        sb.append(center(shop)).append('\n').append(rule).append('\n');

        int sum = 0;
        for (Line line : lines) {
            sb.append(padRight(line.name(), 14))
                    .append(padLeft("x" + line.quantity(), 4))
                    .append(padLeft(money(line.total()), 12))
                    .append('\n');
            sum += line.total();
        }
        sb.append(rule).append('\n');
        if (discount > 0) {                                          // chỉ in khi có giảm giá
            sb.append(padRight("Discount", 18)).append(padLeft("-" + money(discount), 12)).append('\n');
        }
        sb.append(padRight("TOTAL", 18)).append(padLeft(money(sum - discount), 12));
        return sb.toString();
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Receipt.print("TEA SHOP", List.of(
                new Line("Milk tea", 2, 35_000),
                new Line("Birthday cake for 20", 1, 1_250_000),
                new Line("Straw", 10, 90)), 50_000));
    }
}
```

**Kết quả:**

```text
           TEA SHOP
------------------------------
Milk tea        x2      70.000
Birthday cake   x1   1.250.000
Straw          x10         900
------------------------------
Discount               -50.000
TOTAL                1.270.900
```

Hàm `money` chèn dấu chấm từ **phải sang trái**. Chèn từ trái sang thì mỗi lần chèn làm lệch vị trí của những lần sau. Ở [bài 4](./04-formatting-and-parsing.md), các hàm `pad` và `money` này sẽ được thay bằng một dòng `formatted`.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `s += x` trong vòng lặp dài | O(n²). Dùng `StringBuilder` |
| 2 | Tạo `new StringBuilder()` **bên trong** vòng lặp để cộng dồn | Mỗi vòng một bảng mới, mất hết nội dung cũ |
| 3 | So sánh hai builder bằng `equals` | Luôn so như `==`. Đổi `toString()` trước |
| 4 | `setLength(length() - 2)` khi builder rỗng | Ném lỗi. Kiểm tra `isEmpty()` |
| 5 | `sb.append('a' + 1)` | Ra `98`. Ép kiểu `(char)` |
| 6 | Dùng `StringBuffer` vì "cho an toàn" | Khóa thừa. Biến cục bộ thì dùng `StringBuilder` |
| 7 | Thay mọi dấu `+` bằng builder | Khó đọc, không nhanh hơn. Chỉ thay trong vòng lặp |
| 8 | `sb.insert(0, x)` trong vòng lặp dài | Mỗi lần đẩy cả bảng sang phải, lại O(n²). `append` rồi `reverse` một lần |
| 9 | Dùng chung một builder cho nhiều luồng | Mất chữ, hoặc ném lỗi |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - `+` trong vòng lặp chép lại toàn bộ mỗi lần: **O(n²)**.
> - **`StringBuilder`** sửa ngay trên bảng: `append`, `insert`, `delete`, `reverse`, `setCharAt`, `setLength`.
> - Xong thì `toString()`.
> - Bên trong là mảng có chỗ trống, đầy thì tăng gấp đôi.
> - Một biểu thức thì cứ dùng `+`. Có dấu ngăn thì `String.join`.
> - `StringBuffer` giống hệt nhưng có khóa, ngày nay hầu như không dùng.
> - `StringBuilder` **không** so nội dung bằng `equals`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Sửa cho nhanh

Hàm dưới đây đúng nhưng chậm với dữ liệu lớn. Có **hai** chỗ O(n²). Tìm và sửa.

```java
static String onlyDigitsReversed(String text) {
    String result = "";
    for (int i = 0; i < text.length(); i++) {
        if (Character.isDigit(text.charAt(i))) {
            result += text.charAt(i);
        }
    }
    StringBuilder reversed = new StringBuilder();
    for (int i = 0; i < result.length(); i++) {
        reversed.insert(0, result.charAt(i));
    }
    return reversed.toString();
}
```

<details>
<summary><b>Gợi ý</b></summary>

Chỗ thứ nhất dễ thấy. Chỗ thứ hai có dùng `StringBuilder` nhưng vẫn chậm: chèn vào đầu thì mọi chữ phía sau phải làm gì?

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
static String onlyDigitsReversed(String text) {
    StringBuilder sb = new StringBuilder();
    for (int i = text.length() - 1; i >= 0; i--) {
        if (Character.isDigit(text.charAt(i))) {
            sb.append(text.charAt(i));
        }
    }
    return sb.toString();
}
```

`insert(0, ...)` phải đẩy cả bảng sang phải một ô mỗi lần. Đi ngược từ cuối về đầu thì chỉ cần `append`, một vòng lặp là xong.

</details>

### 11.2. Vừa: Nén chuỗi

Viết `compress("aaabbc")` ra `a3b2c`: ký tự lặp liên tiếp thì ghi số lần, xuất hiện một lần thì không ghi số. Chuỗi nén không ngắn hơn thì trả về chuỗi gốc.

**Kết quả cần in ra** cho `aaabbc`, `abc`, `aabb`, `zzzzzzzzzzzz` và chuỗi rỗng:

```text
[aaabbc] -> [a3b2c]
[abc] -> [abc]
[aabb] -> [aabb]
[zzzzzzzzzzzz] -> [z12]
[] -> []
```

<details>
<summary><b>Gợi ý</b></summary>

Đi bằng một biến `i` ở đầu mỗi nhóm, và một biến `j` chạy tới hết nhóm. `j - i` là số lần lặp. Xong một nhóm thì `i = j`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static String compress(String s) {
        StringBuilder sb = new StringBuilder();
        int i = 0;
        while (i < s.length()) {
            int j = i;
            while (j < s.length() && s.charAt(j) == s.charAt(i)) {
                j++;
            }
            sb.append(s.charAt(i));
            if (j - i > 1) {
                sb.append(j - i);
            }
            i = j;
        }
        return sb.length() < s.length() ? sb.toString() : s;
    }

    public static void main(String[] args) {
        for (String s : new String[]{"aaabbc", "abc", "aabb", "zzzzzzzzzzzz", ""}) {
            System.out.println("[" + s + "] -> [" + compress(s) + "]");
        }
    }
}
```

Hai vòng `while` lồng nhau nhưng vẫn là O(n): mỗi ký tự chỉ được `j` đi qua đúng một lần.

</details>

### 11.3. Khó: Hoàn tác

Viết lớp `Editor` có `type(String text)`, `delete(int count)` xóa `count` ký tự cuối, và `undo()` trở về ngay trước thao tác gần nhất. Không được lưu bản sao của cả văn bản cho mỗi bước.

**Kết quả cần in ra:**

```text
Hello World
Hel
Hello World
Hello
[] false
```

<details>
<summary><b>Gợi ý</b></summary>

Với `type`, chỉ cần nhớ **độ dài trước khi gõ**: hoàn tác là `setLength`. Với `delete`, phải nhớ **đoạn chữ đã xóa**: hoàn tác là `append` lại. Mỗi thao tác cất vào một `Deque<Runnable>` cách làm ngược lại.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayDeque;
import java.util.Deque;

class Editor {
    private final StringBuilder text = new StringBuilder();
    private final Deque<Runnable> undos = new ArrayDeque<>();

    void type(String s) {
        int before = text.length();
        text.append(s);
        undos.push(() -> text.setLength(before));
    }

    void delete(int count) {
        int from = Math.max(0, text.length() - count);
        String removed = text.substring(from);
        text.setLength(from);
        undos.push(() -> text.append(removed));
    }

    boolean undo() {
        if (undos.isEmpty()) {
            return false;
        }
        undos.pop().run();
        return true;
    }

    @Override
    public String toString() {
        return text.toString();
    }
}

public class Main {
    public static void main(String[] args) {
        Editor e = new Editor();
        e.type("Hello");
        e.type(" World");
        System.out.println(e);
        e.delete(8);
        System.out.println(e);
        e.undo();
        System.out.println(e);
        e.undo();
        System.out.println(e);
        e.undo();
        System.out.println("[" + e + "] " + e.undo());
    }
}
```

Mỗi bước chỉ nhớ phần **thay đổi**, không nhớ cả văn bản. Ngăn xếp ([Stack](../collections/05-stack.md)) bảo đảm thao tác cuối cùng được hoàn tác trước.

</details>

---

## 12. Câu hỏi ôn tập

### Vì sao

<details>
<summary><b>Câu 1:</b> Vì sao ghép bằng <code>+</code> trong vòng lặp lại chậm?</summary>

Chuỗi bất biến nên mỗi lần ghép phải chép lại toàn bộ nội dung cũ sang chuỗi mới.

</details>

<details>
<summary><b>Câu 2:</b> Độ phức tạp của cách đó là bao nhiêu?</summary>

O(n²) với n là tổng số ký tự. Lần ghép thứ 1 chép 1 ký tự, lần thứ 2 chép 2, lần thứ n chép n. Cộng lại là khoảng n²/2.

</details>

<details>
<summary><b>Câu 3:</b> <code>StringBuilder</code> nhanh hơn nhờ đâu?</summary>

Nó viết thêm vào mảng có sẵn chỗ trống, không chép lại phần cũ.

</details>

<details>
<summary><b>Câu 4:</b> <code>"Hi " + name + "!"</code> có cần đổi sang <code>StringBuilder</code> không?</summary>

Không. Trong một biểu thức, trình biên dịch đã tối ưu. Viết bằng `+` còn dễ đọc hơn. Chỉ khi ghép lặp đi lặp lại qua nhiều vòng thì mới cần builder.

</details>

<details>
<summary><b>Câu 5:</b> Dấu hiệu nào cho biết cần đổi sang <code>StringBuilder</code>?</summary>

Có `s +=` bên trong một vòng lặp. `s = s + x` trong vòng lặp cũng là nó, chỉ khác cách viết.

</details>

### Sử dụng

<details>
<summary><b>Câu 6:</b> Đổi <code>StringBuilder</code> thành <code>String</code> bằng gì?</summary>

`toString()`. Quên bước này thì hay gặp lỗi biên dịch `StringBuilder cannot be converted to String`.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao gọi được <code>sb.append(a).append(b)</code>?</summary>

`append` trả về chính cái builder đó. Kiểu viết này gọi là nối chuỗi lời gọi (method chaining). Kết quả của lời gọi trước là đối tượng để gọi tiếp lời sau.

</details>

<details>
<summary><b>Câu 8:</b> Gọi <code>sb.reverse()</code> có cần gán lại không?</summary>

Không, vì nó sửa trực tiếp trên builder. Đây là điểm ngược với `String`: chuỗi thì phải `s = s.trim()`, builder thì gọi là đổi ngay.

</details>

<details>
<summary><b>Câu 9:</b> Xóa ký tự cuối thế nào?</summary>

`sb.deleteCharAt(sb.length() - 1)` hoặc `sb.setLength(sb.length() - 1)`.

</details>

<details>
<summary><b>Câu 10:</b> Lau sạch builder để dùng lại thế nào?</summary>

`sb.setLength(0)`. Mảng bên trong được giữ lại nên lần ghép sau không phải xin chỗ mới. `sb.delete(0, sb.length())` cũng được nhưng dài hơn.

</details>

<details>
<summary><b>Câu 11:</b> Đảo ngược một <code>String</code> nhanh nhất bằng cách nào?</summary>

`new StringBuilder(s).reverse().toString()`. Bản thân `String` không có phương thức `reverse()`, nên phải mượn builder.

</details>

<details>
<summary><b>Câu 12:</b> <code>sb.insert(0, x)</code> trong vòng lặp dài có vấn đề gì?</summary>

Mỗi lần phải đẩy toàn bộ nội dung sang phải, thành O(n²). Cách chữa: `append` vào cuối cho nhanh, xong hết mới `reverse()` một lần.

</details>

<details>
<summary><b>Câu 13:</b> <code>sb.append('a' + 1)</code> thêm gì vào?</summary>

Thêm `98`, vì `char + int` là `int`. Java tính `'a' + 1` trước khi gọi `append`. Muốn thêm chữ `b` thì viết `sb.append((char) ('a' + 1))`.

</details>

### Bên trong

<details>
<summary><b>Câu 14:</b> Capacity là gì?</summary>

Số ký tự chứa được trước khi phải xin mảng mới. Giống một cuốn vở 100 trang mới viết 10 trang: capacity là 100, `length()` là 10.

</details>

<details>
<summary><b>Câu 15:</b> Capacity mặc định là bao nhiêu?</summary>

16. Còn `new StringBuilder("abc")` có sẵn 3 ký tự và chừa thêm 16 chỗ, nên capacity là 19.

</details>

<details>
<summary><b>Câu 16:</b> Khi đầy thì tăng thế nào?</summary>

Thành gấp đôi cộng 2, rồi chép nội dung cũ sang. Từ 16 thành 34, rồi 70, rồi 142. Nhờ tăng gấp đôi nên số lần phải chép rất ít, ghép một triệu ký tự chỉ chép khoảng 16 lần.

</details>

<details>
<summary><b>Câu 17:</b> <code>length()</code> và <code>capacity()</code> khác nhau thế nào?</summary>

`length()` là số ký tự đang có. `capacity()` là số chỗ đang có.

</details>

<details>
<summary><b>Câu 18:</b> <code>new StringBuilder(5)</code> có nội dung gì?</summary>

Rỗng, với sức chứa 5. Số 5 là sức chứa, không phải nội dung, nên `length()` là 0. Muốn builder chứa chữ `5` thì viết `new StringBuilder("5")`.

</details>

<details>
<summary><b>Câu 19:</b> Khi nào nên cho trước capacity?</summary>

Khi biết trước chuỗi sẽ rất dài. Khi đó nó xin một mảng đủ lớn ngay từ đầu, khỏi phải chép qua lại. Chuỗi ngắn thì không đáng bận tâm.

</details>

### So sánh

<details>
<summary><b>Câu 20:</b> <code>String</code>, <code>StringBuilder</code>, <code>StringBuffer</code> khác nhau thế nào?</summary>

`String` không sửa được. `StringBuilder` sửa được, không có khóa. `StringBuffer` sửa được, có khóa.

</details>

<details>
<summary><b>Câu 21:</b> Cái nào nhanh nhất khi ghép nhiều trong một luồng?</summary>

`StringBuilder`. Nó sửa tại chỗ như `StringBuffer` mà không tốn công khóa và mở khóa ở mỗi lần gọi.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao <code>StringBuffer</code> ít được dùng?</summary>

Ghép chuỗi thường chỉ xảy ra trong một luồng, nên khóa là thừa.

</details>

<details>
<summary><b>Câu 23:</b> Hai luồng cùng <code>append</code> vào một <code>StringBuilder</code> thì sao?</summary>

Có thể mất ký tự hoặc ném lỗi. Cả hai cùng đọc một `length`, cùng ghi vào một ô rồi cùng tăng `length`, nên một ký tự đè lên ký tự kia. Tệ hơn là ném `ArrayIndexOutOfBoundsException` khi mảng đang được thay.

</details>

<details>
<summary><b>Câu 24:</b> Hai <code>StringBuilder</code> cùng nội dung có <code>equals</code> nhau không?</summary>

Không. Phải so `toString()`, hoặc dùng `compareTo` bằng 0. `StringBuilder` không ghi đè `equals`, nên nó dùng bản của `Object`, chỉ đúng khi là cùng một đối tượng.

</details>

<details>
<summary><b>Câu 25:</b> Có nên dùng <code>StringBuilder</code> làm khóa của <code>HashMap</code> không?</summary>

Không, vì nó sửa được và không so theo nội dung. Dùng `sb.toString()` làm khóa thì an toàn.

</details>

### Chọn

<details>
<summary><b>Câu 26:</b> Nối một danh sách có dấu phẩy ở giữa thì dùng gì?</summary>

`String.join(", ", list)`. Nó tự lo phần khó chịu nhất là không để dư dấu phẩy ở cuối. Danh sách rỗng thì ra chuỗi rỗng.

</details>

<details>
<summary><b>Câu 27:</b> Nối kết quả của stream thì dùng gì?</summary>

`Collectors.joining`. Ví dụ `names.stream().collect(Collectors.joining(", ", "[", "]"))` ra `[An, Binh]`. Bên trong nó cũng dùng cơ chế builder nên không bị chậm.

</details>

<details>
<summary><b>Câu 28:</b> Phương thức nhận <code>String</code> và viết <code>s += "!"</code> thì chuỗi bên ngoài có đổi không?</summary>

Không. Nó chỉ cho biến cục bộ chỉ sang chuỗi mới. Muốn bên ngoài nhận được thì phải `return s` rồi gán lại ở nơi gọi.

</details>

<details>
<summary><b>Câu 29:</b> Phương thức nhận <code>StringBuilder</code> và gọi <code>append</code> thì bên ngoài có thấy không?</summary>

Có, vì cả hai cùng cầm một đối tượng. Nơi gọi và phương thức có hai biến khác nhau nhưng cùng chỉ tới một builder, sửa bên này thì bên kia nhìn thấy.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao nên viết <code>log.debug("order {}", order)</code>?</summary>

Chuỗi chỉ được ghép khi mức log đó đang bật. Viết `log.debug("order " + order)` thì Java ghép chuỗi trước rồi mới gọi `debug`, tốn công cả khi log debug đang tắt.

</details>

---

| [« Bài 2: So sánh và String Pool](./02-string-comparison-and-pool.md) | [Về đầu trang](#bài-3-ghép-chuỗi-cho-nhanh-stringbuilder) | [Bài 4: Định dạng và tách chuỗi »](./04-formatting-and-parsing.md) |
| :--- | :---: | ---: |
