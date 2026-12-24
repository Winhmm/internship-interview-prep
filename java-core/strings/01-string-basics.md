# Bài 1: Làm quen với chuỗi (String Basics)

> **Java Core · String · Bài 1/7**
>
> Tên người dùng, email, mật khẩu, địa chỉ, câu lệnh SQL, dữ liệu JSON: phần lớn những gì chương trình của bạn cầm trên tay mỗi ngày đều là **chuỗi**. Lớp `String` dùng thì rất dễ, nhưng lại có một tính cách riêng làm người mới bối rối: **đã tạo ra rồi thì không bao giờ thay đổi**. Bài này giúp bạn dùng thành thạo những phương thức hay gặp nhất, và hiểu tận gốc vì sao `String` lại "cứng đầu" như vậy.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu chuỗi là một dãy ký tự được đánh số từ 0
- [x] Đi qua từng ký tự theo ba cách
- [x] Hiểu **bất biến** là gì và không bao giờ quên gán lại kết quả
- [x] Dùng khoảng hai mươi phương thức hay gặp nhất: tìm, cắt, sửa, kiểm tra
- [x] Tính toán được với `char`
- [x] Trả lời câu "vì sao String bất biến?" khi phỏng vấn

**Bản đồ bài học:**

```mermaid
mindmap
  root((String))
    Là gì
      Dãy ký tự
      Đánh số từ 0
      Là một đối tượng
    Bất biến
      Không sửa được
      Chỉ tạo bản mới
      Nhớ gán lại
    Phương thức
      Tìm
      Cắt
      Sửa
      Kiểm tra
    char
      Thật ra là một số
      Cộng trừ được
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tấm bảng khắc đá**: khắc xong là không sửa được. Muốn chữ khác thì khắc tấm mới.
> 2. Khi dạy, viết chữ `HELLO` lên bảng, ghi số 0 tới 4 bên dưới, rồi hỏi: "cắt từ 1 tới 3 thì được gì?". Phần lớn học sinh sẽ trả lời `ELL`. Đáp án là `EL`, và cả lớp sẽ nhớ mãi.
> 3. Đừng học thuộc danh sách phương thức. Nhớ **có những việc nào làm được**, còn tên thì IDE gợi ý cho bạn.

> [!NOTE]
> **Kiến thức cần có trước:** [Java căn bản](../basics/01-java-basics.md). Biết thêm [Lớp và đối tượng](../oop/01-class-and-object.md) thì càng tốt.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuỗi là gì?](#1-chuỗi-là-gì)
2. [Bất biến: đã khắc là không sửa](#2-bất-biến-đã-khắc-là-không-sửa)
3. [Những phương thức dùng mỗi ngày](#3-những-phương-thức-dùng-mỗi-ngày)
4. [Nối chuỗi](#4-nối-chuỗi)
5. [char: ký tự thật ra là một con số](#5-char-ký-tự-thật-ra-là-một-con-số)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: dọn dẹp dữ liệu người dùng nhập](#8-ví-dụ-tổng-hợp-dọn-dẹp-dữ-liệu-người-dùng-nhập)
9. [Lộ trình 7 bài về String](#9-lộ-trình-7-bài-về-string)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Ông Sáu có tiệm **khắc bảng đá** ở đầu chợ. Bảng tên nhà, bảng tên quán, bảng số phòng, ông khắc hết.

Hôm nọ có anh khách đặt tấm bảng `pho ngon`. Khắc xong, anh đổi ý: *"Chú sửa giúp cháu thành chữ in hoa."* Ông Sáu cười: *"Đá khắc rồi, sửa sao được. Chú khắc cho cháu tấm mới."* Ông đưa ra tấm `PHO NGON`. Tấm cũ vẫn nằm đó, y nguyên.

Anh khách trả tiền, vui vẻ ra về, tay cầm... **tấm cũ**. Tấm mới bỏ quên trên quầy.

Tuần sau ông Sáu kể lại chuyện này cho cả xóm, vì tuần nào cũng có một khách như vậy.

- Tấm bảng đá là một **`String`**.
- "Khắc rồi thì không sửa được" là **bất biến** (immutable).
- Khắc tấm mới bằng chữ hoa là **`toUpperCase()`**.
- Ra về với tấm cũ là lỗi **quên gán lại kết quả**, lỗi số một của người mới học `String`.

![Ông Sáu khắc tấm bảng mới, còn anh khách cầm nhầm tấm bảng cũ ra về](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Chuỗi (string)** | Một dãy ký tự nối nhau | Dòng chữ trên bảng |
| **Ký tự (`char`)** | Một chữ, một số, một dấu, hay một khoảng trắng | Một ô chữ |
| **Chỉ số (index)** | Số thứ tự của ký tự, bắt đầu từ **0** | Số ghế trên xe |
| **Literal** | Chuỗi viết thẳng trong code, nằm trong dấu nháy kép | Bảng mẫu có sẵn |
| **Bất biến (immutable)** | Tạo xong thì không thay đổi được | Bảng đá |
| **Chuỗi con (substring)** | Một đoạn cắt ra từ chuỗi | Cắt một khúc bánh mì |
| **Khoảng trắng (whitespace)** | Dấu cách, dấu tab, dấu xuống dòng | Chỗ trống trên bảng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3.1, 3.2, 3.3, 9 | Dùng được chuỗi cho việc hằng ngày |
| **Lần hai** | 2.2, 3.4, 4, 5, 8 | Tránh được các lỗi hay gặp |
| **Khi ôn phỏng vấn** | 2.3, 6, 7 | Giải thích được vì sao `String` bất biến |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuỗi là gì?

### 1.1. Dãy ký tự có đánh số

```java
public class Main {
    public static void main(String[] args) {
        String word = "HELLO";

        System.out.println("length : " + word.length());
        System.out.println("first  : " + word.charAt(0));
        System.out.println("last   : " + word.charAt(word.length() - 1));
    }
}
```

**Kết quả:**

```text
length : 5
first  : H
last   : O
```

![Chữ HELLO với năm ô, đánh số từ 0 tới 4](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/01-index.png)

Có năm ký tự, nhưng ký tự cuối mang số **4**, vì đếm từ 0. Hỏi ký tự số 5 thì Java báo lỗi ngay:

```java
public class Main {
    public static void main(String[] args) {
        String word = "HELLO";
        try {
            System.out.println(word.charAt(5));
        } catch (StringIndexOutOfBoundsException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Index 5 out of bounds for length 5
```

Đọc lời nhắn này là biết sai ở đâu: bạn hỏi số 5, trong khi chuỗi chỉ dài 5, tức là số lớn nhất được hỏi là 4.

### 1.2. Đi qua từng ký tự

```java
public class Main {
    public static void main(String[] args) {
        String word = "Banana";

        int count = 0;
        for (int i = 0; i < word.length(); i++) {        // cách 1: cần biết vị trí
            if (word.charAt(i) == 'a') {
                count++;
            }
        }
        System.out.println("a appears " + count + " times");

        for (char c : word.toCharArray()) {              // cách 2: gọn, không cần vị trí
            System.out.print(c + ".");
        }
        System.out.println();

        long upper = word.chars()                        // cách 3: dùng stream
                .filter(Character::isUpperCase)
                .count();
        System.out.println("uppercase letters: " + upper);
    }
}
```

**Kết quả:**

```text
a appears 3 times
B.a.n.a.n.a.
uppercase letters: 1
```

Chú ý hai loại dấu nháy: `"a"` là **chuỗi** có một ký tự, còn `'a'` là **ký tự**. Viết `word.charAt(i) == "a"` thì không biên dịch được.

### 1.3. String không phải kiểu nguyên thủy

`int`, `double`, `boolean` viết thường. `String` viết **hoa**, vì nó là một **lớp**. Mỗi chuỗi là một đối tượng, nên nó có phương thức (`word.length()`) và có thể là `null`.

Java ưu ái cho `String` hai điều đặc biệt:

- Viết thẳng `"abc"` là ra đối tượng, không cần `new`.
- Dùng được dấu `+` để nối.

---

## 2. Bất biến: đã khắc là không sửa

### 2.1. Lỗi số một của người mới

```java
public class Main {
    public static void main(String[] args) {
        String sign = "pho ngon";

        sign.toUpperCase();                  // khắc tấm mới, rồi bỏ quên trên quầy
        System.out.println(sign);

        sign = sign.toUpperCase();           // cầm tấm mới về
        System.out.println(sign);
    }
}
```

**Kết quả:**

```text
pho ngon
PHO NGON
```

Quy tắc chỉ có một câu: **mọi phương thức "sửa" chuỗi đều trả về chuỗi mới**. Không cất kết quả lại thì coi như chưa làm gì. Trình biên dịch không cảnh báo, chương trình cũng không báo lỗi, chỉ có kết quả là sai.

### 2.2. Biến đổi được, đối tượng thì không

Nhiều người thắc mắc: "Tôi vẫn đổi được `sign` đó thôi, sao gọi là bất biến?"

```java
public class Main {
    public static void main(String[] args) {
        String a = "pho";
        String b = a;                        // a và b cùng chỉ vào một tấm bảng
        a = a + " ngon";                     // khắc tấm mới, a chỉ sang tấm mới

        System.out.println(a);
        System.out.println(b);
    }
}
```

**Kết quả:**

```text
pho ngon
pho
```

![Hai biến cùng chỉ một tấm bảng, sau khi nối thì a chỉ sang tấm mới còn b vẫn chỉ tấm cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/01-reference.png)

Biến giống như **ngón tay chỉ vào tấm bảng**. Ngón tay thì chỉ sang tấm khác lúc nào cũng được. Còn chữ trên tấm bảng thì không ai sửa nổi. Vì vậy `b` vẫn thấy `pho`: tấm bảng cũ chưa bao giờ bị đụng tới.

### 2.3. Vì sao Java chọn như vậy?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

*Đây là câu hỏi phỏng vấn rất hay gặp.* Bốn lý do, mỗi lý do một câu chuyện:

| Lý do | Nếu chuỗi sửa được thì... |
| :--- | :--- |
| **Dùng chung được** ([String Pool](./02-string-comparison-and-pool.md)) | Hai chỗ cùng dùng `"admin"`, một chỗ sửa, chỗ kia đổi theo mà không hay biết |
| **An toàn bảo mật** | Kiểm tra đường dẫn file xong là hợp lệ, ngay trước lúc mở thì có người đổi thành file khác |
| **An toàn với nhiều luồng** | Phải khóa mỗi khi đọc một cái tên. [Bất biến thì khỏi khóa](../multithreading/10-best-practices.md) |
| **Làm khóa của `HashMap` được** | Cất đồ vào ngăn theo chữ `"an"`, sau đó chữ đổi thành `"binh"`, không bao giờ tìm lại được |

Cái giá phải trả: sửa đi sửa lại nhiều lần thì tạo ra rất nhiều chuỗi tạm. Khi đó dùng `StringBuilder`, học ở [bài 3](./03-string-builder.md).

---

## 3. Những phương thức dùng mỗi ngày

### 3.1. Tìm

```java
public class Main {
    public static void main(String[] args) {
        String email = "mai.tran@school.edu.vn";

        System.out.println(email.contains("@"));             // có chứa không
        System.out.println(email.startsWith("mai"));         // bắt đầu bằng
        System.out.println(email.endsWith(".vn"));           // kết thúc bằng
        System.out.println(email.indexOf('.'));              // vị trí ĐẦU tiên
        System.out.println(email.lastIndexOf('.'));          // vị trí CUỐI cùng
        System.out.println(email.indexOf('.', 5));           // tìm từ vị trí 5 trở đi
        System.out.println(email.indexOf('#'));              // không có
    }
}
```

**Kết quả:**

```text
true
true
true
3
19
15
-1
```

`indexOf` không tìm thấy thì trả về **-1**. Luôn kiểm tra trước khi đem con số đó đi cắt.

### 3.2. Cắt

```java
public class Main {
    public static void main(String[] args) {
        String word = "HELLO";
        System.out.println(word.substring(1, 3));            // lấy số 1 và 2, KHÔNG lấy số 3
        System.out.println(word.substring(2));               // từ số 2 tới hết

        String email = "mai.tran@school.edu.vn";
        int at = email.indexOf('@');
        System.out.println("user  : " + email.substring(0, at));
        System.out.println("domain: " + email.substring(at + 1));
    }
}
```

**Kết quả:**

```text
EL
LLO
user  : mai.tran
domain: school.edu.vn
```

![Hai nhát dao ở khe số 1 và khe số 3 lấy ra hai chữ EL](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/01-substring.png)

Mẹo để khỏi bao giờ nhầm: coi các con số là **khe hở giữa các chữ**, không phải là chữ. `substring(1, 3)` là đặt dao ở khe 1 và khe 3. Độ dài lấy được luôn bằng `3 - 1 = 2`.

### 3.3. Sửa (tức là khắc tấm mới)

```java
public class Main {
    public static void main(String[] args) {
        String raw = "  Tea, tea and TEA  ";

        System.out.println("[" + raw.strip() + "]");                 // bỏ khoảng trắng hai đầu
        System.out.println(raw.strip().toLowerCase());
        System.out.println(raw.strip().replace("tea", "coffee"));    // thay MỌI chỗ khớp, phân biệt hoa thường
        System.out.println("ha".repeat(3));
        System.out.println("=".repeat(20));
        System.out.println("  a  b  ".replace(" ", ""));             // xóa hết dấu cách
    }
}
```

**Kết quả:**

```text
[Tea, tea and TEA]
tea, tea and tea
Tea, coffee and TEA
hahaha
====================
ab
```

Các lời gọi nối nhau được, vì mỗi phương thức trả về một chuỗi. `strip()` chỉ bỏ khoảng trắng ở **hai đầu**, không đụng tới bên trong.

### 3.4. Kiểm tra rỗng

```java
public class Main {
    static String check(String s) {
        if (s == null) {
            return "null: there is no string at all";
        }
        if (s.isEmpty()) {
            return "empty: length is 0";
        }
        if (s.isBlank()) {
            return "blank: only whitespace, length " + s.length();
        }
        return "has content";
    }

    public static void main(String[] args) {
        System.out.println(check(null));
        System.out.println(check(""));
        System.out.println(check("   "));
        System.out.println(check(" a "));
    }
}
```

**Kết quả:**

```text
null: there is no string at all
empty: length is 0
blank: only whitespace, length 3
has content
```

Ba thứ khác hẳn nhau: `null` là **không có tấm bảng nào**, `""` là **tấm bảng trống trơn**, `"   "` là **tấm bảng khắc ba dấu cách**. Kiểm tra dữ liệu người dùng nhập thì hầu như lúc nào cũng nên dùng `s == null || s.isBlank()`.

> [!WARNING]
> Phải kiểm tra `null` **trước**. Viết `s.isBlank() || s == null` thì khi `s` là `null`, chương trình đã hỏng từ vế đầu.

---

## 4. Nối chuỗi

```java
public class Main {
    public static void main(String[] args) {
        String name = "Mai";
        int age = 20;
        System.out.println(name + " is " + age);

        System.out.println(1 + 2 + " apples");
        System.out.println("apples: " + 1 + 2);
        System.out.println("apples: " + (1 + 2));

        String nothing = null;
        System.out.println("value: " + nothing);
    }
}
```

**Kết quả:**

```text
Mai is 20
3 apples
apples: 12
apples: 3
value: null
```

Java đọc từ **trái sang phải**. Gặp hai số thì cộng, gặp chuỗi thì từ đó trở đi là nối:

- `1 + 2 + " apples"`: `1 + 2` là hai số, ra `3`, rồi mới nối.
- `"apples: " + 1 + 2`: nối với `1` trước, rồi nối với `2`, ra `12`.
- Nối với `null` không báo lỗi, mà ra chữ `null`. Email bắt đầu bằng "Xin chào null" là từ đây mà ra.

---

## 5. char: ký tự thật ra là một con số

```java
public class Main {
    public static void main(String[] args) {
        char c = 'A';
        System.out.println((int) c);                       // mã của chữ A
        System.out.println(c + 1);                         // char + int ra int
        System.out.println((char) (c + 1));                // ép lại thành char

        char digit = '7';
        System.out.println(digit - '0');                   // chữ '7' thành số 7

        for (char x = 'a'; x <= 'e'; x++) {
            System.out.print(x + " ");
        }
        System.out.println();

        System.out.println(Character.isDigit('7') + " " + Character.isLetter('7')
                + " " + Character.toUpperCase('b'));
    }
}
```

**Kết quả:**

```text
65
66
B
7
a b c d e
true false B
```

Máy tính chỉ biết số, nên mỗi ký tự được gán một mã. Các chữ `'A'` tới `'Z'` liền nhau, `'a'` tới `'z'` liền nhau, `'0'` tới `'9'` cũng liền nhau. Nhờ vậy có hai mẹo dùng suốt đời trong các bài toán về chuỗi:

- `c - '0'`: đổi chữ số thành số.
- `c - 'a'`: đổi chữ cái thành thứ tự, `a` là 0, `b` là 1.

Chữ tiếng Việt có dấu và biểu tượng cảm xúc thì phức tạp hơn, để dành cho [bài 6](./06-unicode-and-encoding.md).

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. length, length() và size()

| Của | Viết |
| :--- | :--- |
| Mảng | `array.length` (không ngoặc, là thuộc tính) |
| Chuỗi | `text.length()` (có ngoặc, là phương thức) |
| List, Set, Map | `list.size()` |

### 6.2. trim() hay strip()?

`trim()` có từ ngày đầu, chỉ hiểu những khoảng trắng đơn giản. `strip()` có từ Java 11, hiểu cả các loại khoảng trắng khác của Unicode. Code mới thì dùng `strip()`. Còn có `stripLeading()` và `stripTrailing()` để bỏ một đầu.

```java
public class Main {
    public static void main(String[] args) {
        String s = "\u2003hello\u2003";                    // khoảng trắng rộng, hay gặp khi copy từ trang web
        System.out.println(s.trim().length() + " " + s.strip().length());
    }
}
```

**Kết quả:**

```text
7 5
```

`trim()` để sót cả hai khoảng trắng nên vẫn dài 7. Ngoài đời, lỗi này hiện ra thành "email đúng mà đăng nhập không được": người dùng copy từ trang web, dính theo một khoảng trắng lạ mà mắt không thấy.

### 6.3. Ký tự đặc biệt

| Viết trong code | Ý nghĩa |
| :--- | :--- |
| `\n` | Xuống dòng |
| `\t` | Tab |
| `\"` | Dấu nháy kép |
| `\\` | Một dấu gạch chéo ngược |

Đường dẫn trên Windows phải viết `"D:\\java\\notes.txt"`. Viết một dấu gạch thì `\j` không có nghĩa gì và không biên dịch được, còn `\n` thì tệ hơn: nó **biên dịch được**, rồi thành dấu xuống dòng.

### 6.4. switch với chuỗi

```java
public class Main {
    static int price(String size) {
        return switch (size.toLowerCase()) {
            case "s", "small" -> 20;
            case "m", "medium" -> 25;
            case "l", "large" -> 30;
            default -> throw new IllegalArgumentException("unknown size: " + size);
        };
    }

    public static void main(String[] args) {
        System.out.println(price("M") + " " + price("large"));
    }
}
```

**Kết quả:**

```text
25 30
```

`switch` so sánh bằng `equals`, nên an toàn. Nhưng chuỗi `null` thì ném `NullPointerException`. Tập giá trị cố định như thế này, về lâu dài nên dùng `enum`.

### 6.5. Vì sao lớp String là final?

Để không ai **kế thừa** rồi viết ra một loại chuỗi "sửa được" đội lốt `String`. Nếu làm được, mọi bảo đảm ở mục 2.3 đều sụp đổ.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Hai lời gọi

```java
public class Main {
    public static void main(String[] args) {
        String s = "java";
        s.concat(" core");
        s.replace('j', 'J');
        System.out.println(s);
        System.out.println(s.replace('j', 'J').concat(" Core"));
    }
}
```

**Kết quả:**

```text
java
Java Core
```

Hai dòng đầu khắc ra hai tấm bảng rồi vứt cả hai.

### 7.2. char và String

```java
public class Main {
    public static void main(String[] args) {
        System.out.println('a' + 'b');
        System.out.println("" + 'a' + 'b');
        System.out.println('a' + "b");
    }
}
```

**Kết quả:**

```text
195
ab
ab
```

`'a' + 'b'` là **cộng hai con số** 97 và 98. Có một chuỗi đứng đầu (kể cả chuỗi rỗng) thì mới thành nối.

### 7.3. substring ở mép

```java
public class Main {
    public static void main(String[] args) {
        String s = "abc";
        System.out.println("[" + s.substring(3) + "]");
        System.out.println("[" + s.substring(1, 1) + "]");
        try {
            s.substring(4);
        } catch (StringIndexOutOfBoundsException e) {
            System.out.println("too far");
        }
    }
}
```

**Kết quả:**

```text
[]
[]
too far
```

Khe số 3 là khe **sau chữ cuối cùng**, vẫn có thật, nên ra chuỗi rỗng. Khe số 4 thì không tồn tại.

---

## 8. Ví dụ tổng hợp: dọn dẹp dữ liệu người dùng nhập

Người dùng gõ tên lung tung, số điện thoại đủ kiểu. Trước khi lưu vào database phải chuẩn hóa, và khi hiện ra màn hình phải che bớt số.

```java
class Cleaner {
    static String fullName(String raw) {
        if (raw == null || raw.isBlank()) {
            throw new IllegalArgumentException("name is required");
        }
        String result = "";
        for (String word : raw.strip().split("\\s+")) {            // cắt theo một hoặc nhiều khoảng trắng
            String fixed = word.substring(0, 1).toUpperCase() + word.substring(1).toLowerCase();
            result = result.isEmpty() ? fixed : result + " " + fixed;
        }
        return result;
    }

    static String phone(String raw) {
        String digits = "";
        for (char c : raw.toCharArray()) {
            if (Character.isDigit(c)) {
                digits += c;                                       // chỉ giữ lại chữ số
            }
        }
        if (digits.startsWith("84")) {
            digits = "0" + digits.substring(2);
        }
        if (digits.length() != 10 || !digits.startsWith("0")) {
            throw new IllegalArgumentException("bad phone number: " + raw);
        }
        return digits;
    }

    static String mask(String phone) {
        int hidden = phone.length() - 3;
        return "*".repeat(hidden) + phone.substring(hidden);
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Cleaner.fullName("   tRẦN   thị  mAI "));
        for (String raw : new String[]{"0901 234 567", "+84 901-234-567", "12345"}) {
            try {
                String phone = Cleaner.phone(raw);
                System.out.println(phone + " shown as " + Cleaner.mask(phone));
            } catch (IllegalArgumentException e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

**Kết quả:**

```text
Trần Thị Mai
0901234567 shown as *******567
0901234567 shown as *******567
bad phone number: 12345
```

Đọc lại từng hàm, bạn sẽ thấy toàn những phương thức ở mục 3. Đoạn `split("\\s+")` là cắt theo khoảng trắng, học kỹ ở [bài 4](./04-formatting-and-parsing.md) và [bài 5](./05-regular-expressions.md). Phần nối bằng `+` trong vòng lặp ở đây rất ngắn nên không sao, còn dữ liệu dài thì phải dùng `StringBuilder` của [bài 3](./03-string-builder.md).

---

## 9. Lộ trình 7 bài về String

![Lộ trình bảy bài: hiểu chuỗi, xử lý chuỗi, và dùng cho việc thật](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/01-roadmap.png)

| Bài | Bạn sẽ trả lời được |
| :--- | :--- |
| **1. Làm quen** | Vì sao `toUpperCase()` không đổi được chuỗi? |
| [2. So sánh và String Pool](./02-string-comparison-and-pool.md) | Vì sao `==` lúc đúng lúc sai? |
| [3. StringBuilder](./03-string-builder.md) | Vì sao nối trong vòng lặp lại chậm? |
| [4. Định dạng và tách](./04-formatting-and-parsing.md) | In bảng cho thẳng cột, đọc file CSV thế nào? |
| [5. Biểu thức chính quy](./05-regular-expressions.md) | Kiểm tra số điện thoại bằng một dòng? |
| [6. Unicode và tiếng Việt](./06-unicode-and-encoding.md) | Vì sao chữ Việt bị vỡ thành ký tự lạ? |
| [7. Bài toán phỏng vấn](./07-interview-problems.md) | Giải các bài về chuỗi hay gặp nhất? |

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `s.toUpperCase();` rồi dùng `s` | Chuỗi không đổi. Phải `s = s.toUpperCase();` |
| 2 | So sánh bằng `==` | Lúc đúng lúc sai. Dùng `equals` |
| 3 | `charAt(s.length())` | Vượt mép. Ký tự cuối là `length() - 1` |
| 4 | Tưởng `substring(1, 3)` lấy cả ký tự số 3 | Chỉ lấy số 1 và 2 |
| 5 | Dùng kết quả `indexOf` mà không kiểm tra `-1` | `substring(0, -1)` ném lỗi |
| 6 | Gọi phương thức trên chuỗi `null` | `NullPointerException`. Kiểm tra `null` trước |
| 7 | `"Tong: " + a + b` khi muốn cộng | Ra hai số dính nhau. Dùng ngoặc `(a + b)` |
| 8 | Dùng `"a"` ở chỗ cần `'a'` | Không biên dịch. Nháy đơn cho `char` |
| 9 | Kiểm tra bằng `isEmpty()` khi người dùng gõ toàn dấu cách | Lọt qua. Dùng `isBlank()` |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Chuỗi là dãy ký tự, đánh số từ **0** tới `length() - 1`.
> - `String` là **đối tượng** và **bất biến**: mọi phương thức "sửa" đều trả về chuỗi **mới**, phải gán lại.
> - Biến đổi được chỗ chỉ, chữ trong chuỗi thì không.
> - Tìm: `contains`, `indexOf`, `startsWith`. Không thấy thì `-1`.
> - Cắt: `substring(from, to)` lấy cả `from`, **không** lấy `to`.
> - Sửa: `strip`, `replace`, `toUpperCase`, `repeat`.
> - Rỗng: kiểm tra `null` trước, rồi `isBlank()`.
> - `char` là một con số: `c - '0'`, `c - 'a'`.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Tên file

Viết `extension(String fileName)`: trả về phần đuôi của file, chữ thường, không có dấu chấm. Không có đuôi thì trả về chuỗi rỗng.

**Kết quả cần in ra** cho `photo.JPG`, `backup.tar.gz`, `README`, `.gitignore`, `note.`:

```text
photo.JPG -> [jpg]
backup.tar.gz -> [gz]
README -> []
.gitignore -> []
note. -> []
```

<details>
<summary><b>Gợi ý</b></summary>

Dùng `lastIndexOf('.')`. Chú ý ba trường hợp: không có dấu chấm (`-1`), dấu chấm đứng đầu tên (`0`), dấu chấm đứng cuối.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static String extension(String fileName) {
        int dot = fileName.lastIndexOf('.');
        if (dot <= 0) {                                    // không có, hoặc đứng đầu như .gitignore
            return "";
        }
        return fileName.substring(dot + 1).toLowerCase();  // đứng cuối thì substring ra chuỗi rỗng
    }

    public static void main(String[] args) {
        for (String f : new String[]{"photo.JPG", "backup.tar.gz", "README", ".gitignore", "note."}) {
            System.out.println(f + " -> [" + extension(f) + "]");
        }
    }
}
```

Trường hợp `note.` không cần xử lý riêng, vì `substring` tại khe cuối cùng trả về chuỗi rỗng, như mục 7.3.

</details>

### 12.2. Vừa: Mật khẩu đủ mạnh

Viết `problems(String password)` trả về danh sách những điều chưa đạt: ít nhất 8 ký tự, có chữ hoa, có chữ thường, có chữ số, không có khoảng trắng.

**Kết quả cần in ra:**

```text
[too short, no uppercase, has whitespace]
[no lowercase]
[]
```

<details>
<summary><b>Gợi ý</b></summary>

Đi qua từng ký tự một lần, bật bốn cái cờ `boolean`. Xong vòng lặp mới xét các cờ. Dùng `Character.isUpperCase`, `isLowerCase`, `isDigit`, `isWhitespace`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static List<String> problems(String password) {
        boolean upper = false;
        boolean lower = false;
        boolean digit = false;
        boolean space = false;
        for (char c : password.toCharArray()) {
            if (Character.isUpperCase(c)) {
                upper = true;
            } else if (Character.isLowerCase(c)) {
                lower = true;
            } else if (Character.isDigit(c)) {
                digit = true;
            } else if (Character.isWhitespace(c)) {
                space = true;
            }
        }
        List<String> result = new ArrayList<>();
        if (password.length() < 8) {
            result.add("too short");
        }
        if (!upper) {
            result.add("no uppercase");
        }
        if (!lower) {
            result.add("no lowercase");
        }
        if (!digit) {
            result.add("no digit");
        }
        if (space) {
            result.add("has whitespace");
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(problems("abc 12"));
        System.out.println(problems("PASSWORD1"));
        System.out.println(problems("GoodPass123"));
    }
}
```

Trả về **danh sách** thay vì `true` hay `false`, để người dùng biết phải sửa gì trong một lần, không phải thử đi thử lại.

</details>

### 12.3. Khó: Mã Caesar

Viết `encrypt(String text, int shift)`: mỗi chữ cái tiếng Anh dịch đi `shift` vị trí trong bảng chữ cái, quá `z` thì vòng lại `a`. Giữ nguyên hoa thường, giữ nguyên các ký tự khác. Dịch với số âm phải giải mã được.

**Kết quả cần in ra:**

```text
Phhw ph dw 9, ABC!
Meet me at 9, XYZ!
```

<details>
<summary><b>Gợi ý</b></summary>

`c - 'a'` cho thứ tự từ 0 tới 25. Cộng `shift`, chia lấy dư cho 26, cộng lại `'a'`. Số âm thì `%` của Java cho ra số âm, nên dùng `Math.floorMod`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static String encrypt(String text, int shift) {
        char[] out = text.toCharArray();
        for (int i = 0; i < out.length; i++) {
            char c = out[i];
            if (c >= 'a' && c <= 'z') {
                out[i] = (char) ('a' + Math.floorMod(c - 'a' + shift, 26));
            } else if (c >= 'A' && c <= 'Z') {
                out[i] = (char) ('A' + Math.floorMod(c - 'A' + shift, 26));
            }
        }
        return new String(out);
    }

    public static void main(String[] args) {
        String secret = encrypt("Meet me at 9, XYZ!", 3);
        System.out.println(secret);
        System.out.println(encrypt(secret, -3));
    }
}
```

Mảng `char[]` thì **sửa được**, nên ta sửa trên mảng rồi mới tạo chuỗi một lần ở cuối. (Mã Caesar chỉ để luyện tập, đừng dùng để bảo vệ thứ gì thật.)

</details>

---

## 13. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> <code>String</code> là kiểu nguyên thủy hay lớp?</summary>

Là lớp. Mỗi chuỗi là một đối tượng, có phương thức và có thể là `null`.

</details>

<details>
<summary><b>Câu 2:</b> Ký tự đầu tiên của chuỗi mang số mấy?</summary>

Số 0. Vì vậy chuỗi dài 5 thì các vị trí là 0, 1, 2, 3, 4. Lấy `s.charAt(1)` là lấy ký tự thứ **hai**.

</details>

<details>
<summary><b>Câu 3:</b> Lấy ký tự cuối của chuỗi <code>s</code> thế nào?</summary>

`s.charAt(s.length() - 1)`, với điều kiện chuỗi không rỗng. Chuỗi rỗng có `length()` bằng 0, `0 - 1` thành `-1` và `charAt(-1)` ném `StringIndexOutOfBoundsException`.

</details>

<details>
<summary><b>Câu 4:</b> <code>"a"</code> và <code>'a'</code> khác nhau thế nào?</summary>

`"a"` là chuỗi có một ký tự. `'a'` là một `char`. Nháy kép là đối tượng, có phương thức. Nháy đơn là kiểu nguyên thủy, bên trong là một con số, nên `'a' + 1` ra `98` còn `"a" + 1` ra `a1`.

</details>

<details>
<summary><b>Câu 5:</b> <code>charAt(5)</code> trên chuỗi dài 5 thì sao?</summary>

Ném `StringIndexOutOfBoundsException`, vì số lớn nhất là 4. Lỗi này hay gặp nhất khi viết vòng `for` với điều kiện `i <= s.length()`. Điều kiện đúng là `i < s.length()`.

</details>

<details>
<summary><b>Câu 6:</b> Kể ba cách đi qua từng ký tự.</summary>

`for` với `charAt(i)`, `for` với `toCharArray()`, và `chars()` của stream.

</details>

### Bất biến

<details>
<summary><b>Câu 7:</b> Chuỗi bất biến nghĩa là gì?</summary>

Nội dung của đối tượng `String` không bao giờ thay đổi sau khi tạo. Các phương thức như `toUpperCase`, `replace`, `trim` đều trả về một chuỗi **mới**, chuỗi cũ giữ nguyên.

</details>

<details>
<summary><b>Câu 8:</b> <code>s.toUpperCase();</code> đứng một mình có tác dụng gì?</summary>

Không có tác dụng gì, vì chuỗi mới trả về bị bỏ đi. Muốn giữ kết quả thì phải nhận lấy nó: `s = s.toUpperCase();`.

</details>

<details>
<summary><b>Câu 9:</b> Đã bất biến thì sao vẫn viết <code>s = s + "x"</code> được?</summary>

Đó là cho biến `s` chỉ sang chuỗi mới. Chuỗi cũ không đổi. Giống như bạn dời ngón tay sang chỉ một tờ giấy khác, còn tờ giấy cũ không bị sửa chữ nào.

</details>

<details>
<summary><b>Câu 10:</b> Kể các lý do <code>String</code> được thiết kế bất biến.</summary>

Dùng chung được trong String Pool, an toàn bảo mật, an toàn với nhiều luồng, và làm khóa của `HashMap` được.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao lớp <code>String</code> là <code>final</code>?</summary>

Để không ai kế thừa và tạo ra loại chuỗi có thể thay đổi. Nếu kế thừa được, ai đó có thể viết một lớp con cho sửa nội dung, rồi đưa vào chỗ đang tin rằng chuỗi không đổi (kiểm tra đường dẫn file, làm khóa của `HashMap`).

</details>

<details>
<summary><b>Câu 12:</b> Nhược điểm của bất biến là gì?</summary>

Sửa nhiều lần thì tạo ra nhiều đối tượng tạm. Khi đó dùng `StringBuilder`. Ví dụ ghép 10.000 lần trong vòng lặp là tạo ra khoảng 10.000 chuỗi rồi bỏ đi gần hết.

</details>

### Phương thức

<details>
<summary><b>Câu 13:</b> <code>indexOf</code> không tìm thấy thì trả về gì?</summary>

Trả về `-1`. Không ném lỗi, nên phải tự kiểm tra trước khi dùng. Đưa thẳng `-1` vào `substring` thì mới bị lỗi.

</details>

<details>
<summary><b>Câu 14:</b> <code>"HELLO".substring(1, 3)</code> ra gì?</summary>

`EL`. Lấy từ vị trí 1, không lấy vị trí 3. Vị trí: `H`0 `E`1 `L`2 `L`3 `O`4. Quy tắc nhớ: đầu thì lấy, cuối thì không.

</details>

<details>
<summary><b>Câu 15:</b> <code>substring(from, to)</code> cho chuỗi dài bao nhiêu?</summary>

`to - from` ký tự. Nhờ quy tắc "không lấy vị trí cuối" mà chỉ cần trừ là ra độ dài, và `substring(0, 3)` với `substring(3)` ghép lại vừa khít chuỗi ban đầu.

</details>

<details>
<summary><b>Câu 16:</b> <code>strip()</code> có bỏ khoảng trắng ở giữa chuỗi không?</summary>

Không, chỉ bỏ ở hai đầu. `"  Le  An  ".strip()` ra `Le  An`, hai dấu cách ở giữa còn nguyên. Muốn gom lại thì thêm `replaceAll("\\s+", " ")`.

</details>

<details>
<summary><b>Câu 17:</b> <code>trim()</code> và <code>strip()</code> khác nhau thế nào?</summary>

`strip()` (Java 11) hiểu các loại khoảng trắng của Unicode, `trim()` thì chỉ hiểu loại đơn giản.

</details>

<details>
<summary><b>Câu 18:</b> <code>replace("a", "b")</code> thay một chỗ hay mọi chỗ?</summary>

Mọi chỗ khớp. Khác với `replaceFirst`, chỉ thay chỗ đầu tiên. Còn `replaceAll` cũng thay mọi chỗ như `replace`, chỉ khác là nó hiểu tham số đầu là biểu thức chính quy.

</details>

<details>
<summary><b>Câu 19:</b> <code>isEmpty()</code> và <code>isBlank()</code> khác nhau thế nào?</summary>

`isEmpty()` là độ dài bằng 0. `isBlank()` là rỗng hoặc chỉ có khoảng trắng.

</details>

<details>
<summary><b>Câu 20:</b> Kiểm tra dữ liệu nhập bị bỏ trống thế nào cho đủ?</summary>

`s == null || s.isBlank()`, kiểm tra `null` trước. Đảo thứ tự lại là `s.isBlank()` chạy trước và ném `NullPointerException`. Toán tử `||` gặp vế trái đúng thì không chạy vế phải nữa, nên viết `null` trước là an toàn.

</details>

<details>
<summary><b>Câu 21:</b> <code>null</code> và <code>""</code> khác nhau thế nào?</summary>

`null` là không có đối tượng nào. `""` là một chuỗi có thật, dài 0.

</details>

### Nối

<details>
<summary><b>Câu 22:</b> <code>1 + 2 + "a"</code> và <code>"a" + 1 + 2</code> ra gì?</summary>

`3a` và `a12`, vì Java tính từ trái sang phải. `1 + 2` gặp nhau trước nên thành 3, rồi mới ghép với `a`. Còn `"a" + 1` đã là chuỗi `a1`, cộng tiếp 2 thành `a12`.

</details>

<details>
<summary><b>Câu 23:</b> Nối một chuỗi với <code>null</code> thì sao?</summary>

Ra chữ `null`, không báo lỗi. `"Hi " + null` ra `Hi null`. Vì không báo lỗi nên chữ `null` hay lọt ra màn hình của người dùng.

</details>

<details>
<summary><b>Câu 24:</b> <code>'a' + 'b'</code> ra gì?</summary>

Số 195, vì `char` được cộng như số. `'a'` là 97, `'b'` là 98. Muốn ra chuỗi `ab` thì viết `"" + 'a' + 'b'`.

</details>

### char

<details>
<summary><b>Câu 25:</b> Đổi ký tự <code>'7'</code> thành số 7 thế nào?</summary>

`'7' - '0'`. Mã của `'0'` tới `'9'` đứng liền nhau, nên lấy mã trừ đi mã của `'0'` là ra đúng con số. `Character.getNumericValue('7')` cũng ra 7.

</details>

<details>
<summary><b>Câu 26:</b> <code>c - 'a'</code> dùng để làm gì?</summary>

Đổi chữ cái thường thành thứ tự từ 0 tới 25. `'a'` ra 0, `'b'` ra 1, `'z'` ra 25, vừa khít để làm chỉ số cho mảng `int[26]` khi đếm chữ cái.

</details>

<details>
<summary><b>Câu 27:</b> <code>(char) ('A' + 1)</code> ra gì?</summary>

`B`. `'A' + 1` là số 66, ép về `char` thì được ký tự mang mã 66 là `B`. Không ép thì in ra `66`.

</details>

### Khác

<details>
<summary><b>Câu 28:</b> <code>length</code>, <code>length()</code> và <code>size()</code> dùng cho gì?</summary>

Mảng, chuỗi, và collection. Mảng viết `arr.length` (không ngoặc, là một thuộc tính), chuỗi viết `s.length()`, còn `List`, `Set`, `Map` viết `size()`.

</details>

<details>
<summary><b>Câu 29:</b> <code>switch</code> trên chuỗi so sánh bằng gì?</summary>

Bằng `equals`. Chuỗi `null` thì ném `NullPointerException`. Nó phân biệt chữ hoa chữ thường, nên thường viết `switch (s.toLowerCase())` nếu dữ liệu do người dùng gõ.

</details>

<details>
<summary><b>Câu 30:</b> Muốn có dấu gạch chéo ngược trong chuỗi thì viết thế nào?</summary>

Viết `\\`. Trong Java, `\` báo rằng ký tự sau nó có nghĩa đặc biệt (`\n`, `\t`), nên chính nó phải viết hai lần. Ví dụ `"C:\\temp"` in ra `C:\temp`.

</details>

---

| [« Java căn bản](../basics/01-java-basics.md) | [Về đầu trang](#bài-1-làm-quen-với-chuỗi-string-basics) | [Bài 2: So sánh và String Pool »](./02-string-comparison-and-pool.md) |
| :--- | :---: | ---: |
