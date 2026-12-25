# Bài 5: Biểu thức chính quy (Regular Expressions)

> **Java Core · String · Bài 5/7**
>
> "Số điện thoại phải có 10 chữ số, bắt đầu bằng 0." Viết bằng `if` và vòng lặp thì mất mười dòng. Viết bằng **biểu thức chính quy** (regex) thì là `0\d{9}`. Nhìn lần đầu ai cũng thấy như chữ của người ngoài hành tinh, nhưng thật ra chỉ có khoảng mười lăm ký hiệu, mỗi ký hiệu một ý. Bài này dạy từng ký hiệu một, kèm hình, để bạn kiểm tra dữ liệu, tìm và thay thế, rồi đọc được file log của máy chủ.

**Sau bài này bạn sẽ nắm được:**

- [x] Đọc và viết được những mẫu regex hay gặp
- [x] Kiểm tra dữ liệu bằng `matches`, tìm bằng `Pattern` và `Matcher`
- [x] Lấy từng phần ra bằng **nhóm** (group)
- [x] Thay thế thông minh bằng `replaceAll`
- [x] Hiểu "tham lam" và "lười"
- [x] Biết khi nào **không** nên dùng regex, và vì sao một mẫu xấu có thể làm treo máy chủ

**Bản đồ bài học:**

```mermaid
mindmap
  root((Regex))
    Một ký tự
      Chữ thường là chính nó
      Dấu chấm là bất kỳ
      Ngoặc vuông là một trong
      \d \w \s
    Bao nhiêu lần
      * + ?
      Ngoặc nhọn
      Tham lam và lười
    Nhóm
      Ngoặc tròn
      Đặt tên
    Trong Java
      matches cả chuỗi
      find từng chỗ
      replaceAll
    Coi chừng
      Hai dấu gạch chéo
      Mẫu làm treo máy
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **bác bảo vệ cầm tờ mô tả vé**: "chữ hoa, rồi hai số, rồi gạch, rồi bốn số". Vé nào đúng mô tả thì cho vào.
> 2. Khi dạy, viết mẫu lên bảng và **đọc thành lời từ trái sang phải**, mỗi ký hiệu một nhịp. Đọc được là viết được.
> 3. Đừng học thuộc các mẫu dài trên mạng. Viết mẫu ngắn, thử trên regex101.com (chọn kiểu Java), rồi thêm dần.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1](./01-string-basics.md) và [Bài 4](./04-formatting-and-parsing.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Mẫu đầu tiên](#1-mẫu-đầu-tiên)
2. [Bảng ký hiệu](#2-bảng-ký-hiệu)
3. [Dùng trong Java](#3-dùng-trong-java)
4. [Nhóm: lấy từng phần ra](#4-nhóm-lấy-từng-phần-ra)
5. [Tham lam và lười](#5-tham-lam-và-lười)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: đọc log máy chủ](#8-ví-dụ-tổng-hợp-đọc-log-máy-chủ)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Rạp chiếu phim đầu chợ thuê **bác Tư** gác cổng. Vé của rạp có mã như `A12-0457`. Bác Tư không thể nhớ hết hàng nghìn mã vé, nên quản lý đưa bác một **tờ mô tả**:

> Một chữ cái in hoa, rồi hai chữ số, rồi dấu gạch ngang, rồi bốn chữ số. Hết.

Khách đưa vé `B07-1234`: đúng mô tả, mời vào. Khách đưa `b7-1234`: chữ thường, lại thiếu số, xin lỗi. Khách đưa `A12-0457 VIP`: phần đầu đúng, nhưng tờ mô tả ghi "**Hết**", nên cũng không được.

Hôm sau quản lý giao thêm việc: *"Trong thùng giấy vụn này, bác **tìm** giúp mọi mã vé còn sót lại."* Lần này bác không cần cả tờ giấy đúng mô tả, chỉ cần tìm **chỗ nào** trong tờ giấy khớp.

- Tờ mô tả là **biểu thức chính quy**: `[A-Z]\d{2}-\d{4}`.
- Soát vé ở cổng là **`matches`**: cả chuỗi phải khớp.
- Tìm trong giấy vụn là **`find`**: khớp chỗ nào thì lấy chỗ đó.

![Bác bảo vệ so tấm vé với tờ mô tả, từng phần một](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/05-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Regex** | Mẫu mô tả hình dạng của chuỗi | Tờ mô tả vé |
| **Khớp (match)** | Chuỗi đúng với mẫu | Vé hợp lệ |
| **`Pattern`** | Mẫu đã được Java đọc hiểu sẵn | Tờ mô tả ép nhựa, dùng nhiều lần |
| **`Matcher`** | Người đang cầm mẫu dò trên một chuỗi cụ thể | Bác Tư với một tờ giấy |
| **Nhóm (group)** | Phần được ngoặc tròn lại để lấy ra | Khoanh bút đỏ số ghế |
| **Tham lam (greedy)** | Lấy càng nhiều càng tốt | Múc đầy tô |
| **Lười (lazy)** | Lấy càng ít càng tốt | Múc vừa đủ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1 | Viết được mẫu kiểm tra dữ liệu |
| **Lần hai** | 3.2, 3.3, 4, 8 | Tìm, lấy từng phần, thay thế |
| **Khi ôn phỏng vấn** | 5, 6, 7 | Hiểu tham lam, và mẫu nào nguy hiểm |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Mẫu đầu tiên

```java
public class Main {
    public static void main(String[] args) {
        String ticket = "[A-Z]\\d{2}-\\d{4}";
        for (String s : new String[]{"A12-0457", "B07-1234", "b7-1234", "A12-0457 VIP"}) {
            System.out.println(s + " -> " + s.matches(ticket));
        }
    }
}
```

**Kết quả:**

```text
A12-0457 -> true
B07-1234 -> true
b7-1234 -> false
A12-0457 VIP -> false
```

Đọc mẫu `[A-Z]\d{2}-\d{4}` thành lời, từ trái sang phải:

![Mẫu mã vé được tách thành bốn phần, mỗi phần có lời giải thích](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/05-anatomy.png)

> [!IMPORTANT]
> **Vì sao có hai dấu gạch chéo?** Regex cần `\d`. Nhưng trong chuỗi Java, dấu `\` có nghĩa riêng, muốn có một dấu `\` thật thì phải viết `\\`. Nên `\d` viết trong code thành `"\\d"`. Trong bài này, khi nói về mẫu thì viết một gạch, trong code thì hai gạch.

---

## 2. Bảng ký hiệu

### 2.1. Một ký tự là gì?

| Ký hiệu | Khớp với | Ví dụ khớp |
| :--- | :--- | :--- |
| `a` | Chính chữ `a` | `a` |
| `.` | **Bất kỳ** ký tự nào, trừ xuống dòng | `x`, `7`, `?` |
| `[abc]` | **Một** trong các chữ `a`, `b`, `c` | `b` |
| `[a-z]` | Một chữ thường | `m` |
| `[^abc]` | Một ký tự **không phải** `a`, `b`, `c` | `z`, `9` |
| `\d` | Một chữ số, như `[0-9]` | `7` |
| `\w` | Chữ cái tiếng Anh, chữ số, hoặc `_` | `a`, `7`, `_` |
| `\s` | Một khoảng trắng | dấu cách, tab, xuống dòng |
| `\D` `\W` `\S` | Ngược lại của ba cái trên | `\D` khớp `x` |
| `\.` | Dấu chấm thật | `.` |
| `\p{L}` | Một chữ cái của **bất kỳ** ngôn ngữ nào | `ế`, `đ` |

Cặp ngoặc vuông, dù dài bao nhiêu, cũng chỉ khớp **đúng một** ký tự.

### 2.2. Bao nhiêu lần?

Đặt **ngay sau** thứ muốn lặp:

| Ký hiệu | Số lần | Đọc là |
| :--- | :--- | :--- |
| `?` | 0 hoặc 1 | có cũng được, không có cũng được |
| `*` | 0 trở lên | bao nhiêu cũng được |
| `+` | 1 trở lên | ít nhất một |
| `{3}` | Đúng 3 | ba lần, không hơn không kém |
| `{2,5}` | Từ 2 tới 5 | hai tới năm lần |
| `{2,}` | Từ 2 trở lên | ít nhất hai |

```java
public class Main {
    static void test(String regex, String... inputs) {
        StringBuilder sb = new StringBuilder(regex).append("  ");
        for (String s : inputs) {
            sb.append(s.isEmpty() ? "(empty)" : s).append('=').append(s.matches(regex)).append("  ");
        }
        System.out.println(sb.toString().strip());
    }

    public static void main(String[] args) {
        test("ab*", "a", "ab", "abbb", "b");
        test("ab+", "a", "ab", "abbb");
        test("colou?r", "color", "colour");
        test("(ab)+", "ab", "abab", "abb");           // ngoặc tròn: lặp cả cụm
        test("cat|dog", "cat", "dog", "catdog");      // hoặc
        test("\\w*", "", "hello_1", "xin chào");
        test("[\\p{L} ]+", "xin chào", "room 5");
    }
}
```

**Kết quả:**

```text
ab*  a=true  ab=true  abbb=true  b=false
ab+  a=false  ab=true  abbb=true
colou?r  color=true  colour=true
(ab)+  ab=true  abab=true  abb=false
cat|dog  cat=true  dog=true  catdog=false
\w*  (empty)=true  hello_1=true  xin chào=false
[\p{L} ]+  xin chào=true  room 5=false
```

Chú ý `ab+`: dấu `+` chỉ áp dụng cho chữ `b` đứng ngay trước nó. Muốn lặp cả `ab` thì phải ngoặc lại.

### 2.3. Vị trí

| Ký hiệu | Nghĩa |
| :--- | :--- |
| `^` | Đầu chuỗi |
| `$` | Cuối chuỗi |
| `\b` | Ranh giới của một từ |

Chúng không khớp ký tự nào cả, chỉ khớp **vị trí**. Với `matches` thì không cần `^` và `$`, vì nó đã đòi cả chuỗi. Với `find` thì có.

---

## 3. Dùng trong Java

### 3.1. Kiểm tra dữ liệu

```java
import java.util.regex.Pattern;

public class Main {
    private static final Pattern PHONE = Pattern.compile("0\\d{9}");
    private static final Pattern EMAIL = Pattern.compile("[\\w.+-]+@[\\w-]+(\\.[\\w-]+)+");
    private static final Pattern USERNAME = Pattern.compile("[a-z][a-z0-9_]{2,19}");

    public static void main(String[] args) {
        System.out.println(PHONE.matcher("0901234567").matches() + " " + PHONE.matcher("901234567").matches());
        System.out.println(EMAIL.matcher("mai.tran+shop@school.edu.vn").matches() + " " + EMAIL.matcher("mai@school").matches());
        System.out.println(USERNAME.matcher("mai_99").matches() + " " + USERNAME.matcher("9mai").matches());
    }
}
```

**Kết quả:**

```text
true false
true false
true false
```

`s.matches(regex)` tiện, nhưng mỗi lần gọi lại phải **đọc hiểu mẫu từ đầu**. Mẫu dùng nhiều lần thì tạo sẵn một `Pattern` `static final`. `Pattern` bất biến, nhiều luồng dùng chung được.

> [!NOTE]
> Đừng cố viết regex kiểm tra email thật chặt. Mẫu đúng chuẩn dài hàng trăm ký tự, mà vẫn không biết hộp thư có tồn tại hay không. Kiểm tra hình dạng cơ bản, rồi **gửi thư xác nhận**. Trong Spring Boot thì dùng [`@Email`, `@Pattern`](../../spring-boot/basics/07-validation-and-error-handling.md).

### 3.2. Tìm mọi chỗ khớp

```java
import java.util.List;
import java.util.regex.MatchResult;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Main {
    public static void main(String[] args) {
        String text = "Lost: A12-0457 near gate 3, and B07-1234 (torn).";
        Pattern ticket = Pattern.compile("[A-Z]\\d{2}-\\d{4}");

        System.out.println("matches: " + ticket.matcher(text).matches());      // cả câu không phải là mã vé

        Matcher m = ticket.matcher(text);
        while (m.find()) {                                                     // mỗi lần gọi: đi tới chỗ khớp kế tiếp
            System.out.println("found " + m.group() + " at " + m.start());
        }

        List<String> all = ticket.matcher(text).results().map(MatchResult::group).toList();
        System.out.println(all);
    }
}
```

**Kết quả:**

```text
matches: false
found A12-0457 at 6
found B07-1234 at 32
[A12-0457, B07-1234]
```

| | `matches()` | `find()` |
| :--- | :--- | :--- |
| Câu hỏi | **Cả chuỗi** có đúng mẫu không? | **Có chỗ nào** đúng mẫu không? |
| Dùng để | Kiểm tra dữ liệu nhập | Tìm, trích, thay |

### 3.3. Thay thế

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("0901 234-567".replaceAll("\\D", ""));                    // bỏ mọi thứ không phải số
        System.out.println("too   many    spaces".replaceAll("\\s+", " "));
        System.out.println("2026-12-24".replaceAll("(\\d+)-(\\d+)-(\\d+)", "$3/$2/$1"));   // đảo thứ tự các nhóm
        System.out.println("card 4111222233334444".replaceAll("\\d(?=\\d{4})", "*"));       // che, chừa 4 số cuối
    }
}
```

**Kết quả:**

```text
0901234567
too many spaces
24/12/2026
card ************4444
```

`$1`, `$2` là nội dung của nhóm ngoặc tròn thứ nhất, thứ hai. Dòng cuối dùng `(?=...)`, nghĩa là "phía sau **phải có** 4 chữ số nữa, nhưng đừng lấy chúng".

> [!WARNING]
> `replace("a", "b")` thay **chuỗi thường**, mọi chỗ. `replaceAll("a", "b")` cũng thay mọi chỗ, nhưng tham số đầu là **regex**. Tên gọi rất dễ gây hiểu nhầm: khác nhau ở regex, không phải ở "All". Không cần regex thì dùng `replace`.

---

## 4. Nhóm: lấy từng phần ra

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Main {
    private static final Pattern URL =
            Pattern.compile("(?<scheme>https?)://(?<host>[^/:]+)(:(?<port>\\d+))?(?<path>/.*)?");

    public static void main(String[] args) {
        for (String s : new String[]{"https://shop.vn/items/7", "http://localhost:8080", "not a url"}) {
            Matcher m = URL.matcher(s);
            if (m.matches()) {                                          // phải gọi matches hoặc find TRƯỚC
                System.out.println(m.group("scheme") + " | " + m.group("host")
                        + " | " + m.group("port") + " | " + m.group("path"));
            } else {
                System.out.println("no match: " + s);
            }
        }
    }
}
```

**Kết quả:**

```text
https | shop.vn | null | /items/7
http | localhost | 8080 | null
no match: not a url
```

- `( )` tạo một nhóm, đánh số từ 1 theo thứ tự dấu mở ngoặc. `group(0)` là cả đoạn khớp.
- `(?<name> )` là nhóm **có tên**. Mẫu dài thì luôn đặt tên, vì thêm một nhóm ở giữa là mọi con số phía sau lệch hết.
- Nhóm nằm trong phần tùy chọn mà không khớp thì `group` trả về **`null`**.
- `(?: )` là ngoặc để gộp mà không tạo nhóm.

---

## 5. Tham lam và lười

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
public class Main {
    public static void main(String[] args) {
        String html = "<b>one</b> and <b>two</b>";
        System.out.println(html.replaceAll("<b>.*</b>", "X"));         // tham lam
        System.out.println(html.replaceAll("<b>.*?</b>", "X"));        // lười
        System.out.println(html.replaceAll("<b>[^<]*</b>", "X"));      // nói rõ: mọi thứ trừ dấu <
    }
}
```

**Kết quả:**

```text
X
X and X
X and X
```

![Tham lam nuốt tới thẻ đóng cuối cùng, lười dừng ở thẻ đóng đầu tiên](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/05-greedy.png)

`*` và `+` mặc định là **tham lam**: nuốt tới cuối rồi mới lùi dần cho tới khi khớp. Nên nó lấy luôn tới `</b>` **cuối cùng**. Thêm `?` phía sau (`*?`, `+?`) thì thành **lười**: lấy ít nhất có thể.

Cách tốt nhất thường là cách thứ ba: **nói rõ không được vượt qua cái gì**. Vừa đúng, vừa nhanh.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Mẫu làm treo máy chủ

Yêu cầu: dòng CSV có cột thứ 12 bắt đầu bằng chữ `P`. Hai mẫu dưới đây trả lời giống nhau, nhưng hãy xem thời gian:

```java
import java.util.regex.Pattern;

public class Main {
    static long millis(String regex, String line) {
        long start = System.nanoTime();
        Pattern.compile(regex).matcher(line).lookingAt();
        return (System.nanoTime() - start) / 1_000_000;
    }

    public static void main(String[] args) {
        String line = "1,".repeat(25);                                 // 25 cột, không cột nào bắt đầu bằng P
        long bad = millis("(.*?,){11}P", line);
        long good = millis("([^,]*,){11}P", line);
        System.out.println("bad pattern took more than 100 ms : " + (bad > 100));
        System.out.println("good pattern took less than 50 ms : " + (good < 50));
    }
}
```

**Kết quả:**

```text
bad pattern took more than 100 ms : true
good pattern took less than 50 ms : true
```

Dòng dữ liệu chỉ dài **50 ký tự**. Lỗi nằm ở chỗ dấu `.` khớp được cả **dấu phẩy**, nên có hàng triệu cách chia 25 cột thành 11 phần, và khi không khớp thì máy phải thử **hết**. Hiện tượng này tên là **catastrophic backtracking** (lùi lại thảm họa). Đo trên máy thử nghiệm: 25 cột mất 0,2 giây, 30 cột mất 1,7 giây, 35 cột mất hơn **11 giây**.

Kẻ xấu biết mẫu của bạn thì chỉ cần gửi một chuỗi ngắn là máy chủ đứng. Kiểu tấn công này có tên là **ReDoS**. Cách phòng:

- Thay `.*` bằng tập ký tự rõ ràng như `[^,]*`.
- Tránh lặp lồng nhau như `(a+)+`, `(.*)*`.
- **Giới hạn độ dài** chuỗi nhập vào trước khi đem đi khớp.

### 6.2. Khi nào không nên dùng regex?

| Việc | Dùng |
| :--- | :--- |
| Chứa, bắt đầu, kết thúc | `contains`, `startsWith`, `endsWith` |
| Thay một chuỗi cố định | `replace` |
| Đọc HTML, JSON, XML | Thư viện (Jsoup, Jackson) |
| Kiểm tra ngày tháng có thật | `LocalDate.parse`, regex không biết tháng 2 có 28 ngày |

### 6.3. Các cờ hay dùng

```java
import java.util.regex.Pattern;

public class Main {
    public static void main(String[] args) {
        System.out.println(Pattern.compile("trần", Pattern.CASE_INSENSITIVE).matcher("TRẦN").matches());
        System.out.println(Pattern.compile("trần", Pattern.CASE_INSENSITIVE | Pattern.UNICODE_CASE).matcher("TRẦN").matches());
        System.out.println(Pattern.compile("^b", Pattern.MULTILINE).matcher("a\nb").find());    // ^ khớp đầu MỖI dòng
        System.out.println(Pattern.compile("a.b", Pattern.DOTALL).matcher("a\nb").matches());   // dấu chấm khớp cả xuống dòng
    }
}
```

**Kết quả:**

```text
false
true
true
true
```

`CASE_INSENSITIVE` một mình chỉ hiểu chữ tiếng Anh. Có tiếng Việt thì thêm `UNICODE_CASE`.

### 6.4. Chuỗi người dùng nhập nằm trong mẫu

Tìm từ khóa `C++` mà ghép thẳng vào regex là lỗi, vì `+` có nghĩa riêng. Dùng **`Pattern.quote(keyword)`** để biến nó thành chữ thường.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Bốn phép kiểm tra

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("abc".matches("b"));
        System.out.println("abc".matches(".b."));
        System.out.println("3.14".matches("3.14") + " " + "3914".matches("3.14"));
        System.out.println("".matches("\\d*"));
    }
}
```

**Kết quả:**

```text
false
true
true true
true
```

`matches` đòi cả chuỗi. Dấu `.` không được thoát thì khớp cả số 9. Dấu `*` cho phép **không có gì**, nên chuỗi rỗng cũng hợp lệ: đây là lỗi hay gặp khi kiểm tra dữ liệu bắt buộc.

### 7.2. replaceAll với dấu đô la

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("price: X".replace("X", "$5"));
        try {
            System.out.println("price: X".replaceAll("X", "$5"));
        } catch (IndexOutOfBoundsException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
price: $5
No group 5
```

Trong phần thay thế của `replaceAll`, `$5` là "nhóm thứ 5". Muốn dấu `$` thật thì viết `\\$` hoặc dùng `Matcher.quoteReplacement`.

### 7.3. find hai lần

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Main {
    public static void main(String[] args) {
        Matcher m = Pattern.compile("\\d+").matcher("a1b22");
        if (m.find()) {
            System.out.println(m.group());
        }
        System.out.println(m.find() + " " + m.group());
        System.out.println(m.find());
    }
}
```

**Kết quả:**

```text
1
true 22
false
```

`Matcher` **có trí nhớ**: mỗi lần `find` đi tiếp từ chỗ vừa dừng. Vì vậy một `Matcher` không dùng chung cho nhiều luồng được, còn `Pattern` thì được.

---

## 8. Ví dụ tổng hợp: đọc log máy chủ

Từ file log, thống kê số yêu cầu theo mã trả về, tìm trang chậm nhất, và những dòng không đọc được.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.TreeMap;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

record Hit(String ip, String method, String path, int status, int millis) {
    private static final Pattern LINE = Pattern.compile("""
            (?<ip>\\d{1,3}(?:\\.\\d{1,3}){3})   # 10.0.0.7
            \\s+\\[[^\\]]*]                       # [24/Dec/2026 10:15:01]
            \\s+"(?<method>[A-Z]+)              # "GET
            \\s+(?<path>[^\\s?"]+)[^"]*"        # /items?page=2"
            \\s+(?<status>\\d{3})               # 200
            \\s+(?<millis>\\d+)ms               # 35ms
            """, Pattern.COMMENTS);

    static Optional<Hit> parse(String line) {
        Matcher m = LINE.matcher(line.strip());
        if (!m.matches()) {
            return Optional.empty();
        }
        return Optional.of(new Hit(m.group("ip"), m.group("method"), m.group("path"),
                Integer.parseInt(m.group("status")), Integer.parseInt(m.group("millis"))));
    }
}

public class Main {
    static final String LOG = """
            10.0.0.7 [24/Dec/2026 10:15:01] "GET /items?page=2" 200 35ms
            10.0.0.9 [24/Dec/2026 10:15:02] "POST /orders" 201 120ms
            10.0.0.7 [24/Dec/2026 10:15:02] "GET /items/999" 404 8ms
            server restarted
            10.0.0.3 [24/Dec/2026 10:15:09] "GET /report" 200 2450ms
            10.0.0.9 [24/Dec/2026 10:15:10] "POST /orders" 500 31ms
            """;

    public static void main(String[] args) {
        List<Hit> hits = new ArrayList<>();
        int unreadable = 0;
        for (String line : LOG.lines().toList()) {
            Optional<Hit> hit = Hit.parse(line);
            if (hit.isPresent()) {
                hits.add(hit.get());
            } else {
                unreadable++;
            }
        }
        Map<Integer, Integer> byStatus = new TreeMap<>();
        hits.forEach(h -> byStatus.merge(h.status(), 1, Integer::sum));

        System.out.println("status  : " + byStatus);
        System.out.println("slowest : " + hits.stream().max(Comparator.comparingInt(Hit::millis)).orElseThrow());
        System.out.println("errors  : " + hits.stream().filter(h -> h.status() >= 500).map(Hit::path).toList());
        System.out.println("skipped : " + unreadable);
    }
}
```

**Kết quả:**

```text
status  : {200=2, 201=1, 404=1, 500=1}
slowest : Hit[ip=10.0.0.3, method=GET, path=/report, status=200, millis=2450]
errors  : [/orders]
skipped : 1
```

Mẹo hay ở đây là cờ **`Pattern.COMMENTS`**: khoảng trắng trong mẫu bị bỏ qua, và viết được chú thích sau dấu `#`. Kết hợp với text block, một mẫu dài trở nên đọc được. Khi cần khoảng trắng thật thì viết `\\s`.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Viết `"\d"` trong Java | Không biên dịch. Phải là `"\\d"` |
| 2 | Dùng `matches` để tìm một phần | Luôn `false`. Dùng `find` |
| 3 | Quên thoát dấu chấm | `shop.vn` khớp cả `shopxvn` |
| 4 | Gọi `group()` khi chưa gọi `find()` hay `matches()` | `IllegalStateException: No match found` |
| 5 | Dùng `*` cho dữ liệu bắt buộc | Chuỗi rỗng lọt qua. Dùng `+` |
| 6 | `.*` tham lam | Nuốt quá nhiều. Dùng `[^x]*` hoặc `.*?` |
| 7 | Dùng `\w` hoặc `[a-z]` cho tên tiếng Việt | Không khớp `ế`, `đ`. Dùng `\p{L}` |
| 8 | Gọi `s.matches(...)` trong vòng lặp triệu lần | Đọc lại mẫu mỗi lần. Tạo sẵn `Pattern` |
| 9 | Ghép chuỗi người dùng nhập vào mẫu | Vỡ mẫu. Dùng `Pattern.quote` |
| 10 | Lặp lồng nhau `(a+)+` | Có thể treo máy |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Regex là **tờ mô tả hình dạng** của chuỗi, đọc từ trái sang phải.
> - Một ký tự: `.`, `[a-z]`, `[^,]`, `\d`, `\w`, `\s`, `\p{L}`.
> - Bao nhiêu lần: `?`, `*`, `+`, `{n}`, `{n,m}`.
> - Trong Java phải viết **hai** dấu gạch chéo.
> - `matches` là **cả chuỗi**, `find` là **một chỗ nào đó**.
> - Ngoặc tròn để gộp và lấy ra, đặt tên bằng `(?<name>...)`.
> - Mặc định tham lam, thêm `?` thì lười.
> - Dùng nhiều lần thì `Pattern.compile` một lần.
> - Đừng dùng regex cho việc mà `contains`, `replace`, hay thư viện làm được.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Viết sáu mẫu

Viết mẫu cho:

1. Đúng 6 chữ số (mã xác nhận).
2. Biển số xe dạng `59A-123.45` hoặc `59A1-123.45`.
3. Giờ từ `00:00` tới `23:59`.
4. Số nguyên, có thể âm.
5. Tên tiếng Việt: chỉ gồm chữ cái và dấu cách, bắt đầu bằng chữ cái.
6. Màu dạng `#ff8800` hoặc `#f80`.

**Kết quả cần in ra:**

```text
\d{6}   012345=true   12345=false
\d{2}[A-Z]\d?-\d{3}\.\d{2}   59A1-123.45=true   59A-12345=false
([01]\d|2[0-3]):[0-5]\d   23:59=true   24:00=false
-?\d+   -42=true   4.2=false
\p{L}[\p{L} ]*   Trần Thị Mai=true   Mai 2=false
#([0-9a-fA-F]{3}){1,2}   #f80=true   #ff88=false
```

<details>
<summary><b>Gợi ý</b></summary>

Câu 3 khó nhất: giờ có hai trường hợp, `[01]\d` hoặc `2[0-3]`. Câu 6: 3 ký tự, lặp 1 hoặc 2 lần.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static void test(String regex, String good, String bad) {
        System.out.println(regex + "   " + good + "=" + good.matches(regex) + "   " + bad + "=" + bad.matches(regex));
    }

    public static void main(String[] args) {
        test("\\d{6}", "012345", "12345");
        test("\\d{2}[A-Z]\\d?-\\d{3}\\.\\d{2}", "59A1-123.45", "59A-12345");
        test("([01]\\d|2[0-3]):[0-5]\\d", "23:59", "24:00");
        test("-?\\d+", "-42", "4.2");
        test("\\p{L}[\\p{L} ]*", "Trần Thị Mai", "Mai 2");
        test("#([0-9a-fA-F]{3}){1,2}", "#f80", "#ff88");
    }
}
```

</details>

### 11.2. Vừa: Tìm hashtag

Lấy mọi hashtag trong một bài đăng, kể cả tiếng Việt, không phân biệt hoa thường, không trùng, xếp theo bảng chữ cái, bỏ dấu `#`.

**Kết quả cần in ra:**

```text
[1, học_tập, java, springboot3]
```

<details>
<summary><b>Gợi ý</b></summary>

Mẫu `#([\p{L}\d_]+)`, lấy nhóm 1. Bỏ vào `TreeSet` sau khi `toLowerCase()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Set;
import java.util.TreeSet;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

public class Main {
    private static final Pattern TAG = Pattern.compile("#([\\p{L}\\d_]+)");

    static Set<String> tags(String post) {
        return TAG.matcher(post).results()
                .map(r -> r.group(1).toLowerCase())
                .collect(Collectors.toCollection(TreeSet::new));
    }

    public static void main(String[] args) {
        System.out.println(tags("Hoc #Java that vui! #java #SpringBoot3, #học_tập... #1 # nothing"));
    }
}
```

Dấu `#` đứng một mình không được lấy, vì `+` đòi ít nhất một ký tự phía sau.

</details>

### 11.3. Khó: Bộ máy điền mẫu

Viết `render(String template, Map<String, String> values)`: thay mỗi `{{name}}` bằng giá trị tương ứng, cho phép có khoảng trắng như `{{ name }}`. Thiếu giá trị thì ném lỗi nói rõ thiếu gì. Giá trị có chứa dấu `$` vẫn phải đúng.

**Kết quả cần in ra:**

```text
Hi Mai, your bill is $15. Bye Mai!
missing value: total
```

<details>
<summary><b>Gợi ý</b></summary>

`matcher.replaceAll(m -> ...)` nhận một hàm, chạy cho từng chỗ khớp. Kết quả của hàm vẫn bị hiểu `$` là nhóm, nên bọc bằng `Matcher.quoteReplacement`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Map;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Main {
    private static final Pattern SLOT = Pattern.compile("\\{\\{\\s*(\\w+)\\s*}}");

    static String render(String template, Map<String, String> values) {
        return SLOT.matcher(template).replaceAll(m -> {
            String value = values.get(m.group(1));
            if (value == null) {
                throw new IllegalArgumentException("missing value: " + m.group(1));
            }
            return Matcher.quoteReplacement(value);
        });
    }

    public static void main(String[] args) {
        String template = "Hi {{name}}, your bill is {{ total }}. Bye {{name}}!";
        System.out.println(render(template, Map.of("name", "Mai", "total", "$15")));
        try {
            render(template, Map.of("name", "Mai"));
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

Đây là lõi của mọi công cụ tạo email và trang HTML từ mẫu, như Thymeleaf hay Mustache.

</details>

---

## 12. Câu hỏi ôn tập

### Ký hiệu

<details>
<summary><b>Câu 1:</b> Regex là gì?</summary>

Một mẫu mô tả hình dạng của chuỗi, dùng để kiểm tra, tìm và thay thế.

</details>

<details>
<summary><b>Câu 2:</b> <code>\d</code>, <code>\w</code>, <code>\s</code> khớp với gì?</summary>

Một chữ số, một chữ cái tiếng Anh hoặc số hoặc `_`, và một khoảng trắng.

</details>

<details>
<summary><b>Câu 3:</b> Dấu <code>.</code> khớp với gì?</summary>

Bất kỳ ký tự nào, trừ xuống dòng. Muốn nó khớp cả dấu xuống dòng thì biên dịch mẫu với `Pattern.DOTALL`.

</details>

<details>
<summary><b>Câu 4:</b> Muốn khớp dấu chấm thật thì viết thế nào?</summary>

`\.`, trong code Java là `"\\."`. Quên dấu gạch chéo thì mẫu `file.txt` khớp luôn cả `fileXtxt`.

</details>

<details>
<summary><b>Câu 5:</b> <code>[abc]</code> khớp với mấy ký tự?</summary>

Đúng một ký tự, là `a`, `b` hoặc `c`. Vì vậy `"abc".matches("[abc]")` ra `false`: chuỗi có ba ký tự, mẫu chỉ mô tả một. Muốn nhiều ký tự thì thêm `+` ở sau.

</details>

<details>
<summary><b>Câu 6:</b> <code>[^0-9]</code> nghĩa là gì?</summary>

Một ký tự không phải chữ số. Dấu `^` đứng ngay sau `[` nghĩa là "trừ những thứ này". Đứng ở đầu mẫu thì nó lại nghĩa là "đầu chuỗi".

</details>

<details>
<summary><b>Câu 7:</b> <code>?</code>, <code>*</code>, <code>+</code> khác nhau thế nào?</summary>

0 hoặc 1 lần, 0 lần trở lên, 1 lần trở lên. Ví dụ `\+?` là dấu cộng có cũng được, không có cũng được. Còn `{9}` là đúng 9 lần, `{8,10}` là từ 8 tới 10 lần.

</details>

<details>
<summary><b>Câu 8:</b> <code>ab+</code> và <code>(ab)+</code> khác nhau thế nào?</summary>

Cái đầu lặp chữ `b`, cái sau lặp cả cụm `ab`. `ab+` khớp `abbb`, không khớp `abab`. `(ab)+` khớp `ababab`, không khớp `abbb`.

</details>

<details>
<summary><b>Câu 9:</b> Khớp chữ tiếng Việt có dấu thì dùng gì?</summary>

`\p{L}`. `\w` và `[a-z]` chỉ biết chữ tiếng Anh, nên tên `Nguyễn` bị coi là sai. `\p{L}` là "chữ cái của mọi ngôn ngữ".

</details>

### Trong Java

<details>
<summary><b>Câu 10:</b> Vì sao phải viết <code>"\\d"</code>?</summary>

Trong chuỗi Java, `\\` mới là một dấu gạch chéo thật. Viết `"\d"` thì trình biên dịch báo `illegal escape character`, vì Java không có ký tự đặc biệt nào tên là `\d`.

</details>

<details>
<summary><b>Câu 11:</b> <code>matches</code> và <code>find</code> khác nhau thế nào?</summary>

`matches` đòi cả chuỗi khớp. `find` tìm một chỗ khớp bên trong.

</details>

<details>
<summary><b>Câu 12:</b> <code>"abc".matches("b")</code> ra gì?</summary>

`false`. `matches` đòi mẫu khớp **trọn** cả chuỗi. Muốn hỏi "có chứa không" thì dùng `find()`, hoặc `"abc".contains("b")`.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao nên tạo sẵn <code>Pattern</code>?</summary>

Để không phải đọc hiểu mẫu lại mỗi lần gọi. `s.matches(...)` và `s.replaceAll(...)` biên dịch lại mẫu ở mỗi lần gọi. Trong vòng lặp nhiều triệu dòng, để sẵn một hằng `private static final Pattern` nhanh hơn hẳn.

</details>

<details>
<summary><b>Câu 14:</b> <code>Pattern</code> và <code>Matcher</code>, cái nào dùng chung cho nhiều luồng được?</summary>

`Pattern`. `Matcher` có trạng thái nên không. `Matcher` nhớ mình đang đứng ở đâu trong chuỗi, hai luồng cùng dùng là rối. Mỗi luồng tự gọi `pattern.matcher(s)` để có cái riêng.

</details>

<details>
<summary><b>Câu 15:</b> Lấy tất cả chỗ khớp thành danh sách thế nào?</summary>

`pattern.matcher(s).results().map(MatchResult::group).toList()`.

</details>

<details>
<summary><b>Câu 16:</b> <code>replace</code> và <code>replaceAll</code> khác nhau thế nào?</summary>

Cả hai thay mọi chỗ. `replaceAll` nhận regex, `replace` nhận chuỗi thường.

</details>

<details>
<summary><b>Câu 17:</b> Bỏ mọi ký tự không phải số trong chuỗi thế nào?</summary>

`s.replaceAll("\\D", "")`. `\D` là "không phải chữ số". `0912.345-678` thành `0912345678`, rất tiện để làm sạch số điện thoại.

</details>

### Nhóm

<details>
<summary><b>Câu 18:</b> <code>group(0)</code> là gì?</summary>

Toàn bộ đoạn khớp. Các nhóm trong ngoặc tròn thì đánh số từ 1, đếm theo thứ tự dấu mở ngoặc từ trái sang phải.

</details>

<details>
<summary><b>Câu 19:</b> Đặt tên cho nhóm thế nào?</summary>

`(?<name>...)`, lấy bằng `group("name")`. Mẫu `(?<year>\d{4})` rồi `m.group("year")` dễ đọc hơn `m.group(1)`, và thêm nhóm mới vào giữa cũng không làm lệch số.

</details>

<details>
<summary><b>Câu 20:</b> Nhóm tùy chọn không khớp thì <code>group</code> trả về gì?</summary>

`null`. Vì vậy phải kiểm tra `null` trước khi dùng, nhất là khi định gọi `Integer.parseInt(m.group(3))`.

</details>

<details>
<summary><b>Câu 21:</b> <code>$1</code> trong <code>replaceAll</code> nghĩa là gì?</summary>

Nội dung của nhóm thứ nhất. Ví dụ `"2026-12-25".replaceAll("(\\d+)-(\\d+)-(\\d+)", "$3/$2/$1")` ra `25/12/2026`. Muốn chèn dấu `$` thật thì viết `\\$`.

</details>

<details>
<summary><b>Câu 22:</b> Gọi <code>group()</code> trước <code>find()</code> thì sao?</summary>

Ném `IllegalStateException`. Chưa tìm thì chưa có kết quả nào để lấy. `find()` trả về `false` rồi mà vẫn gọi `group()` cũng bị lỗi này.

</details>

### Tham lam

<details>
<summary><b>Câu 23:</b> Tham lam nghĩa là gì?</summary>

`*` và `+` lấy nhiều ký tự nhất có thể mà mẫu vẫn khớp. Với `<b>x</b><b>y</b>`, mẫu `<b>.*</b>` nuốt trọn cả chuỗi thay vì dừng ở thẻ đóng đầu tiên.

</details>

<details>
<summary><b>Câu 24:</b> Đổi sang lười thế nào?</summary>

Thêm `?` phía sau: `*?`, `+?`. Khi đó nó lấy ít nhất có thể rồi mới lấy thêm. Mẫu `<b>.*?</b>` tìm ra hai đoạn riêng.

</details>

<details>
<summary><b>Câu 25:</b> Cách nào thường tốt hơn <code>.*?</code>?</summary>

Nói rõ ký tự không được vượt qua, ví dụ `[^<]*`. Mẫu này vừa đúng ý vừa nhanh, vì nó không bao giờ đi quá dấu `<` rồi phải quay lại.

</details>

### Coi chừng

<details>
<summary><b>Câu 26:</b> Catastrophic backtracking là gì?</summary>

Mẫu có quá nhiều cách chia chuỗi, khi không khớp phải thử hết nên rất chậm.

</details>

<details>
<summary><b>Câu 27:</b> ReDoS là gì?</summary>

Kiểu tấn công gửi chuỗi đặc biệt làm regex của máy chủ chạy rất lâu.

</details>

<details>
<summary><b>Câu 28:</b> Phòng tránh bằng cách nào?</summary>

Dùng tập ký tự rõ ràng, tránh lặp lồng nhau, giới hạn độ dài dữ liệu.

</details>

<details>
<summary><b>Câu 29:</b> Có nên dùng regex để đọc HTML hay JSON không?</summary>

Không. Dùng thư viện chuyên dụng. Hai loại này lồng nhau nhiều tầng tùy ý, regex không đếm được tầng. JSON thì dùng Jackson, HTML thì dùng jsoup.

</details>

<details>
<summary><b>Câu 30:</b> Đưa từ khóa của người dùng vào mẫu thế nào cho an toàn?</summary>

Bọc bằng `Pattern.quote(keyword)`. Nếu không, người dùng gõ `*` là chương trình ném `PatternSyntaxException`, còn gõ `.` thì khớp mọi thứ.

</details>

---

| [« Bài 4: Định dạng và tách chuỗi](./04-formatting-and-parsing.md) | [Về đầu trang](#bài-5-biểu-thức-chính-quy-regular-expressions) | [Bài 6: Unicode và tiếng Việt »](./06-unicode-and-encoding.md) |
| :--- | :---: | ---: |
