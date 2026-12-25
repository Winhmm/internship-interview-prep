# Bài 2: So sánh chuỗi và String Pool (Comparison and String Pool)

> **Java Core · String · Bài 2/7**
>
> Hai chuỗi giống hệt nhau, `==` lúc thì bảo giống, lúc thì bảo khác. Tệ hơn, code chạy thử trên máy bạn thì đúng, lên thật thì sai. Đây là một trong những câu hỏi phỏng vấn Java bị hỏi nhiều nhất, và cũng là lỗi có thật trong rất nhiều dự án. Bài này mở nắp ra cho bạn xem bên trong: `==` hỏi điều gì, `equals` hỏi điều gì, **String Pool** nằm ở đâu, và cách sắp xếp tên tiếng Việt cho đúng.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích được vì sao `==` lúc đúng lúc sai
- [x] So sánh chuỗi mà không bao giờ dính `NullPointerException`
- [x] Hiểu String Pool, `new String(...)`, `intern()`
- [x] Trả lời câu "`new String("abc")` tạo ra mấy đối tượng?"
- [x] Sắp xếp chuỗi: không phân biệt hoa thường, theo tiếng Việt, theo số

**Bản đồ bài học:**

```mermaid
mindmap
  root((So sánh chuỗi))
    Bằng nhau
      == hỏi cùng một vật
      equals hỏi cùng nội dung
      equalsIgnoreCase
      Tránh null
    String Pool
      Literal dùng chung
      new tạo bản riêng
      intern đưa vào kho
    Bên trong
      Mảng byte
      Nhớ sẵn hashCode
    Thứ tự
      compareTo
      Collator cho tiếng Việt
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **kho bảng mẫu** của ông Sáu: ai cần chữ có sẵn trong kho thì dùng chung tấm trong kho, ai nhất quyết đòi "khắc riêng" thì có tấm riêng.
> 2. Khi dạy, đưa ra hai tờ 10 nghìn: "hai tờ này có **bằng** nhau không? Có phải **cùng một tờ** không?". Cả lớp hiểu `equals` và `==` trong mười giây.
> 3. Phần Pool học để **hiểu** và để phỏng vấn. Viết code thì chỉ cần nhớ: luôn dùng `equals`.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Làm quen với chuỗi](./01-string-basics.md) và [Lớp và đối tượng](../oop/01-class-and-object.md), nhất là phần bộ nhớ.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bằng nhau là thế nào?](#1-bằng-nhau-là-thế-nào)
2. [String Pool](#2-string-pool)
3. [Bên trong một chuỗi](#3-bên-trong-một-chuỗi)
4. [So sánh lớn nhỏ và sắp xếp](#4-so-sánh-lớn-nhỏ-và-sắp-xếp)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Đoán kết quả](#6-đoán-kết-quả)
7. [Ví dụ tổng hợp: bảng điểm của lớp](#7-ví-dụ-tổng-hợp-bảng-điểm-của-lớp)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm của ông Sáu có một **kho bảng mẫu**. Những chữ hay dùng như `WELCOME`, `EXIT`, `OPEN` ông chỉ khắc **một tấm** rồi cất trong kho.

Quán cà phê hỏi mượn chữ `OPEN` để chụp hình thực đơn, ông đưa tấm trong kho. Tiệm bánh cũng hỏi chữ `OPEN`, ông chỉ vào **đúng tấm đó**. Dùng chung được, vì bảng đá không ai sửa được, chẳng sợ người này làm hỏng của người kia.

Rồi có một khách khó tính: *"Tôi muốn tấm **khắc riêng** cho tôi, không dùng chung."* Ông khắc một tấm mới tinh. Chữ y hệt, nhưng là **tấm khác**.

Con trai ông Sáu, mới ra phụ, được giao kiểm tra xem các tấm bảng có giống nhau không. Cậu kiểm tra bằng cách hỏi: *"Có phải cùng một tấm không?"* Với quán cà phê và tiệm bánh thì cậu bảo giống. Với ông khách khó tính thì cậu bảo **khác**, dù chữ trên đó giống từng nét. Ông Sáu gõ đầu con: *"Phải **đọc chữ** chứ, ai lại hỏi có phải cùng một tấm!"*

- Kho bảng mẫu là **String Pool**.
- Chữ viết thẳng trong code `"OPEN"` là **literal**, lấy từ kho.
- "Khắc riêng cho tôi" là **`new String("OPEN")`**.
- "Có phải cùng một tấm không?" là **`==`**.
- "Đọc chữ" là **`equals`**.

![Hai khách dùng chung một tấm trong kho, khách thứ ba có tấm khắc riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Tham chiếu (reference)** | Địa chỉ của đối tượng | Ngón tay chỉ vào tấm bảng |
| **`==`** | Hai biến có chỉ cùng một đối tượng không | "Có phải cùng một tấm?" |
| **`equals`** | Nội dung có giống nhau không | Đọc chữ trên bảng |
| **String Pool** | Kho chuỗi dùng chung của Java | Kho bảng mẫu |
| **`intern()`** | Lấy tấm trong kho có cùng chữ, chưa có thì cất vào | "Trong kho có chữ này chưa?" |
| **Thứ tự từ điển** | So từng chữ từ trái sang | Tra từ điển |
| **Collator** | Bộ quy tắc sắp xếp của một ngôn ngữ | Người thủ thư biết tiếng Việt |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2 | Không bao giờ so sánh sai nữa |
| **Lần hai** | 2.3, 4, 7 | Sắp xếp đúng, hiểu Pool |
| **Khi ôn phỏng vấn** | 2.4, 3, 5, 6 | Trả lời các câu xoáy về Pool |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bằng nhau là thế nào?

### 1.1. == và equals

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        String typed = new Scanner("admin").nextLine();        // giả lập người dùng gõ chữ admin
        String role = "admin";

        System.out.println(typed == role);                     // cùng một đối tượng không?
        System.out.println(typed.equals(role));                // cùng nội dung không?
    }
}
```

**Kết quả:**

```text
false
true
```

Chữ người dùng gõ vào là một đối tượng **mới**, tạo ra lúc chạy. Nội dung giống, nhưng không phải cùng một đối tượng. Mọi chuỗi đọc từ bàn phím, từ file, từ database, từ JSON đều như vậy.

> [!IMPORTANT]
> So sánh nội dung chuỗi: **luôn luôn `equals`**. Không có ngoại lệ nào đáng nhớ cả.

### 1.2. Không phân biệt hoa thường

Email, mã giảm giá, câu trả lời "yes" hay "YES": nhiều khi hoa hay thường cũng như nhau. Khi đó dùng `equalsIgnoreCase`:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Mai@Gmail.com".equals("mai@gmail.com"));
        System.out.println("Mai@Gmail.com".equalsIgnoreCase("mai@gmail.com"));
        System.out.println("TRẦN".equalsIgnoreCase("trần"));
    }
}
```

**Kết quả:**

```text
false
true
true
```

Dòng cuối cho thấy nó hiểu cả chữ tiếng Việt có dấu. Nhưng nó **không** bỏ qua dấu: `"TRẦN"` và `"tran"` vẫn là hai chuỗi khác nhau. Muốn tìm kiếm không dấu thì xem [bài 6](./06-unicode-and-encoding.md).

### 1.3. Tránh null

```java
import java.util.Objects;

public class Main {
    public static void main(String[] args) {
        String role = null;

        System.out.println("admin".equals(role));              // chuỗi chắc chắn có thật đứng trước
        System.out.println(Objects.equals(role, "admin"));     // cả hai bên đều có thể null
        System.out.println(Objects.equals(null, null));
        try {
            System.out.println(role.equals("admin"));
        } catch (NullPointerException e) {
            System.out.println("role is null, cannot call a method on it");
        }
    }
}
```

**Kết quả:**

```text
false
false
true
role is null, cannot call a method on it
```

Hai cách an toàn: đặt **hằng số đứng trước**, hoặc dùng `Objects.equals` khi cả hai bên đều có thể là `null`.

---

## 2. String Pool

### 2.1. Vì sao == lúc đúng lúc sai?

```java
public class Main {
    public static void main(String[] args) {
        String a = "OPEN";                         // lấy từ kho
        String b = "OPEN";                         // cũng tấm đó
        String c = new String("OPEN");             // khắc riêng

        System.out.println("a == b      : " + (a == b));
        System.out.println("a == c      : " + (a == c));
        System.out.println("a.equals(c) : " + a.equals(c));
    }
}
```

**Kết quả:**

```text
a == b      : true
a == c      : false
a.equals(c) : true
```

![a và b chỉ cùng một chuỗi trong String Pool, c chỉ một chuỗi riêng ngoài Pool](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/02-pool.png)

Mỗi chuỗi viết thẳng trong code (**literal**) được Java cất vào **String Pool**, mỗi nội dung **một bản**. Nhờ bất biến nên dùng chung thoải mái, vừa đỡ tốn bộ nhớ.

Đây chính là lý do lỗi `==` nguy hiểm: khi bạn thử nhanh bằng hai literal trong `main` thì `==` cho kết quả **đúng**. Tới lúc dữ liệu đến từ người dùng thì nó sai.

### 2.2. Vậy new String() dùng khi nào?

Gần như **không bao giờ**. `new String("OPEN")` chỉ tạo thêm một bản thừa. Bạn chỉ gặp nó khi tạo chuỗi từ thứ khác: `new String(chars)` từ mảng ký tự, `new String(bytes, StandardCharsets.UTF_8)` từ mảng byte.

### 2.3. Ghép chuỗi: lúc biên dịch hay lúc chạy?

```java
public class Main {
    public static void main(String[] args) {
        String full = "OPENING";

        String a = "OPEN" + "ING";                 // hai literal: trình biên dịch ghép sẵn
        System.out.println(full == a);

        String open = "OPEN";
        String b = open + "ING";                   // có biến: ghép lúc CHẠY, ra đối tượng mới
        System.out.println(full == b);

        final String fixed = "OPEN";
        String c = fixed + "ING";                  // final và là literal: coi như hằng số
        System.out.println(full == c);
    }
}
```

**Kết quả:**

```text
true
false
true
```

Quy tắc: trình biên dịch tính được ngay thì nằm trong kho. Phải chờ tới lúc chạy mới biết thì là đối tượng mới.

### 2.4. intern(): hỏi kho

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
public class Main {
    public static void main(String[] args) {
        String a = "OPEN";
        String c = new String("OPEN");
        System.out.println(a == c.intern());       // trả về tấm trong kho có cùng chữ
        System.out.println(a == c);                // bản thân c thì không đổi
    }
}
```

**Kết quả:**

```text
true
false
```

`intern()` có ích khi có **rất nhiều chuỗi trùng nhau**. Ví dụ đọc một file mười nghìn dòng, cột "thành phố" chỉ có vài giá trị:

```java
import java.util.Collections;
import java.util.IdentityHashMap;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        String[] lines = new String[10_000];
        String[] cities = {"Hanoi", "Hue", "Saigon", "Dalat"};
        for (int i = 0; i < lines.length; i++) {
            lines[i] = i + "," + cities[i % 4];                       // giả lập file CSV
        }

        Set<String> objects = Collections.newSetFromMap(new IdentityHashMap<>());     // đếm theo ĐỐI TƯỢNG, không theo nội dung
        Set<String> interned = Collections.newSetFromMap(new IdentityHashMap<>());
        for (String line : lines) {
            String city = line.split(",")[1];
            objects.add(city);
            interned.add(city.intern());
        }
        System.out.println("without intern: " + objects.size() + " objects for 4 city names");
        System.out.println("with intern   : " + interned.size() + " objects");
    }
}
```

**Kết quả:**

```text
without intern: 10000 objects for 4 city names
with intern   : 4 objects
```

Trong thực tế bạn hiếm khi cần tới nó. Dùng một `HashMap<String, String>` của riêng mình cũng được kết quả tương tự, và dễ kiểm soát hơn.

---

## 3. Bên trong một chuỗi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 3.1. Ba thứ một chuỗi mang theo

*Từ Java 9 trở đi:*

| Trường | Để làm gì |
| :--- | :--- |
| `byte[] value` | Nội dung |
| `byte coder` | Mỗi ký tự dùng 1 byte hay 2 byte |
| `int hash` | Kết quả `hashCode()`, tính một lần rồi nhớ |

Trước Java 9, mỗi ký tự luôn tốn 2 byte. Từ Java 9, nếu mọi ký tự đều thuộc bảng Latin cơ bản (chữ tiếng Anh, số, dấu câu) thì mỗi ký tự chỉ tốn **1 byte**. Chỉ cần một chữ như `ế` là cả chuỗi chuyển sang 2 byte mỗi ký tự. Tính năng này tên là **Compact Strings**, bạn không phải làm gì cả.

### 3.2. Nhớ sẵn hashCode

`HashMap` gọi `hashCode()` liên tục. Vì chuỗi không đổi, Java chỉ tính ở lần gọi đầu tiên rồi cất lại. Đây là một lý do nữa khiến `String` là [khóa tốt nhất cho HashMap](../collections/14-hash-map.md).

Hai chuỗi khác nhau vẫn có thể trùng `hashCode`:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Aa".hashCode() + " " + "BB".hashCode());
        System.out.println("Aa".equals("BB"));
    }
}
```

**Kết quả:**

```text
2112 2112
false
```

Vì vậy đừng bao giờ dùng `a.hashCode() == b.hashCode()` thay cho `equals`.

---

## 4. So sánh lớn nhỏ và sắp xếp

### 4.1. compareTo

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("apple".compareTo("banana"));       // âm: đứng trước
        System.out.println("banana".compareTo("apple"));       // dương: đứng sau
        System.out.println("apple".compareTo("apple"));        // 0: bằng nhau
        System.out.println("app".compareTo("apple"));          // giống phần đầu thì chuỗi ngắn đứng trước
        System.out.println("Zoo".compareTo("apple"));          // chữ HOA đứng trước mọi chữ thường
        System.out.println("10".compareTo("9"));               // so chữ '1' với '9'
    }
}
```

**Kết quả:**

```text
-1
1
0
-2
-7
-8
```

`compareTo` so mã của từng ký tự từ trái sang phải. Chỉ nên quan tâm **dấu** của kết quả, đừng dựa vào con số cụ thể.

Hai dòng cuối là hai cái bẫy: chữ hoa đứng trước **toàn bộ** chữ thường, và chuỗi `"10"` nhỏ hơn `"9"`.

### 4.2. Sắp xếp không phân biệt hoa thường

Cùng một danh sách, ba cách sắp: theo mã ký tự, bỏ qua hoa thường, và theo độ dài (bằng nhau thì mới xét bảng chữ cái):

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> fruits = new ArrayList<>(List.of("banana", "Cherry", "apple", "Avocado"));

        fruits.sort(null);                                      // thứ tự tự nhiên
        System.out.println(fruits);

        fruits.sort(String.CASE_INSENSITIVE_ORDER);
        System.out.println(fruits);

        fruits.sort(Comparator.comparingInt(String::length).thenComparing(Comparator.naturalOrder()));
        System.out.println(fruits);
    }
}
```

**Kết quả:**

```text
[Avocado, Cherry, apple, banana]
[apple, Avocado, banana, Cherry]
[apple, Cherry, banana, Avocado]
```

Dòng 1: mọi chữ hoa đứng trước mọi chữ thường, nên `Cherry` đứng trước `apple`, trông rất lạ với người dùng. Dòng 2: đúng thứ tự như trong từ điển. Dòng 3: `apple` 5 chữ đứng đầu, `Cherry` và `banana` cùng 6 chữ nên phải xét tiếp thứ tự tự nhiên, và chữ hoa `C` thắng chữ thường `b`.

### 4.3. Sắp xếp tên tiếng Việt

```java
import java.text.Collator;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

public class Main {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("Vy", "Ánh", "Đạt", "Bình", "Dung", "An", "Ân", "Oanh"));

        names.sort(null);
        System.out.println(names);

        names.sort(Collator.getInstance(Locale.forLanguageTag("vi")));
        System.out.println(names);
    }
}
```

**Kết quả:**

```text
[An, Bình, Dung, Oanh, Vy, Ánh, Ân, Đạt]
[An, Ánh, Ân, Bình, Dung, Đạt, Oanh, Vy]
```

Sắp theo mã ký tự thì `Ánh` và `Đạt` bị đẩy xuống tận sau `Vy`, vì chữ có dấu có mã lớn hơn mọi chữ tiếng Anh. **`Collator`** biết quy tắc của từng ngôn ngữ, đặt `Đ` ngay sau `D`.

![Sắp theo mã ký tự thì Ánh và Đạt rơi xuống cuối, sắp bằng Collator thì đúng bảng chữ cái](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/02-collator.png)

Trong database cũng có đúng chuyện này, gọi là **collation**.

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. new String("abc") tạo ra mấy đối tượng?

Câu trả lời đầy đủ: **một hoặc hai**.

- Literal `"abc"`: nếu trong kho chưa có thì tạo **một** đối tượng trong kho.
- `new`: luôn tạo thêm **một** đối tượng ngoài kho.

Nếu `"abc"` đã được dùng ở đâu đó trước rồi thì chỉ có một đối tượng mới.

### 5.2. String Pool nằm ở đâu?

Trên **heap**, từ Java 7. Trước đó nó nằm trong vùng PermGen có kích thước cố định và nhỏ, dùng `intern()` nhiều là hết chỗ. Vì nằm trên heap, chuỗi trong kho mà không còn ai dùng thì vẫn được [bộ thu gom rác](../oop/01-class-and-object.md) dọn đi.

### 5.3. Vì sao người ta khuyên cất mật khẩu trong char[]?

`String` không xóa được: nó nằm trong bộ nhớ cho tới khi được dọn, và bạn không biết lúc nào. Ai lấy được ảnh chụp bộ nhớ (heap dump) thì đọc được mật khẩu. Mảng `char[]` thì dùng xong có thể ghi đè ngay:

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        char[] password = {'s', 'e', 'c', 'r', 'e', 't'};
        System.out.println("length " + password.length);
        Arrays.fill(password, '*');                     // xóa dấu vết
        System.out.println(new String(password));
    }
}
```

**Kết quả:**

```text
length 6
******
```

Trong ứng dụng web, mật khẩu đi qua JSON nên đã thành `String` từ trước. Điều quan trọng hơn nhiều là **không ghi nó ra log**, và lưu bản đã băm: xem [Security và JWT](../../spring-boot/basics/10-security-and-jwt.md).

### 5.4. contentEquals

`"abc".equals(new StringBuilder("abc"))` là `false`, vì khác lớp. Muốn so nội dung với `StringBuilder` thì dùng `"abc".contentEquals(builder)`.

---

## 6. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 6.1. Ba phép so sánh

```java
public class Main {
    public static void main(String[] args) {
        String a = "hello";
        String b = "hel" + "lo";
        String c = "hel";
        c += "lo";
        System.out.println((a == b) + " " + (a == c) + " " + a.equals(c));
    }
}
```

**Kết quả:**

```text
true false true
```

`b` được ghép sẵn lúc biên dịch. `c` được ghép lúc chạy.

### 6.2. Dấu ngoặc biến mất

```java
public class Main {
    public static void main(String[] args) {
        String a = "x";
        String b = "x";
        System.out.println("same? " + a == b);
    }
}
```

**Kết quả:**

```text
false
```

Dấu `+` được tính **trước** `==`. Nên Java so `"same? x"` với `"x"`, và in ra đúng một chữ `false`. Phải viết `"same? " + (a == b)`.

### 6.3. Phương thức không đổi gì

```java
public class Main {
    public static void main(String[] args) {
        String s = "abc";
        System.out.println(s == s.toLowerCase());
        System.out.println(s == s.toUpperCase().toLowerCase());
        System.out.println(s == s.strip());
    }
}
```

**Kết quả:**

```text
true
false
true
```

Khi không có gì để đổi, nhiều phương thức trả về **chính chuỗi cũ** cho đỡ tốn. Đó là chi tiết bên trong của Java, đừng viết code dựa vào nó.

---

## 7. Ví dụ tổng hợp: bảng điểm của lớp

Sắp danh sách lớp theo đúng cách nhà trường làm: theo **tên** trước, rồi tới họ, theo thứ tự tiếng Việt. Và tìm học sinh mà không phân biệt hoa thường, không sợ `null`.

```java
import java.text.Collator;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Locale;

record Student(String fullName, double score) {
    String firstName() {                                              // tên nằm ở cuối
        return fullName.substring(fullName.lastIndexOf(' ') + 1);
    }
}

class ClassBook {
    private final List<Student> students = new ArrayList<>();

    void add(String name, double score) {
        students.add(new Student(name, score));
    }

    List<Student> sorted() {
        Collator vietnamese = Collator.getInstance(Locale.forLanguageTag("vi"));
        List<Student> copy = new ArrayList<>(students);
        copy.sort(Comparator.comparing(Student::firstName, vietnamese)
                .thenComparing(Student::fullName, vietnamese));
        return copy;
    }

    List<Student> search(String keyword) {
        if (keyword == null || keyword.isBlank()) {
            return List.of();
        }
        String key = keyword.strip().toLowerCase();
        return students.stream()
                .filter(s -> s.fullName().toLowerCase().contains(key))
                .toList();
    }
}

public class Main {
    public static void main(String[] args) {
        ClassBook book = new ClassBook();
        book.add("Trần Văn Đạt", 7.5);
        book.add("Lê Thị Ánh", 9.0);
        book.add("Phạm Quốc Dũng", 6.5);
        book.add("Nguyễn Văn An", 8.0);
        book.add("Đỗ Văn An", 7.0);

        book.sorted().forEach(s -> System.out.println(s.fullName() + " " + s.score()));
        System.out.println("search: " + book.search("  VĂN a").size() + ", " + book.search(null).size());
    }
}
```

**Kết quả:**

```text
Đỗ Văn An 7.0
Nguyễn Văn An 8.0
Lê Thị Ánh 9.0
Phạm Quốc Dũng 6.5
Trần Văn Đạt 7.5
search: 2, 0
```

`lastIndexOf(' ') + 1` có một điểm hay: tên chỉ có một chữ thì `lastIndexOf` trả về `-1`, cộng 1 thành 0, và lấy nguyên cả chuỗi. Không cần viết riêng trường hợp đó.

---

## 8. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `if (role == "admin")` | Chạy thử thì đúng, lên thật thì sai. Dùng `"admin".equals(role)` |
| 2 | `role.equals("admin")` khi `role` có thể `null` | `NullPointerException`. Đặt hằng số đứng trước |
| 3 | `"same? " + a == b` | Luôn so sánh cả câu. Thêm ngoặc |
| 4 | Viết `new String("abc")` | Tạo đối tượng thừa. Viết `"abc"` |
| 5 | So sánh `hashCode` thay cho `equals` | Hai chuỗi khác nhau có thể trùng mã |
| 6 | So sánh số dưới dạng chuỗi | `"10"` nhỏ hơn `"9"`. Đổi sang số trước |
| 7 | Sắp tên tiếng Việt bằng `sort(null)` | Chữ có dấu rơi xuống cuối. Dùng `Collator` |
| 8 | So `String` với `StringBuilder` bằng `equals` | Luôn `false`. Dùng `contentEquals` |
| 9 | Dựa vào giá trị cụ thể của `compareTo` như `== 1` | Chỉ có dấu âm dương là đáng tin |

---

## 9. Tóm tắt nhanh

> [!NOTE]
> - `==` hỏi **cùng một đối tượng**, `equals` hỏi **cùng nội dung**. Với chuỗi, luôn dùng `equals`.
> - Tránh `null`: hằng số đứng trước, hoặc `Objects.equals(a, b)`.
> - **String Pool** giữ mỗi literal một bản, nằm trên heap.
> - `new String("x")` luôn tạo bản riêng ngoài kho.
> - Hai literal ghép nhau thì tính lúc biên dịch. Có biến tham gia thì ra đối tượng mới lúc chạy.
> - `intern()` trả về bản trong kho.
> - `compareTo`: âm là đứng trước, dương là đứng sau, 0 là bằng.
> - Tiếng Việt: sắp bằng `Collator`.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Đoán sáu dòng

```java
String a = "tea";
String b = "tea";
String c = new String("tea");
String d = c.intern();
String e = "te" + "a";
String f = a.substring(0, 2) + "a";
```

Cho biết `true` hay `false`: `a == b`, `a == c`, `a == d`, `a == e`, `a == f`, `a.equals(f)`.

<details>
<summary><b>Gợi ý</b></summary>

Với mỗi biến, hỏi: chuỗi này có trong kho không, hay được tạo ra lúc chạy?

</details>

<details>
<summary><b>Lời giải</b></summary>

| Phép so sánh | Kết quả | Vì sao |
| :--- | :--- | :--- |
| `a == b` | `true` | Hai literal giống nhau, cùng một bản trong kho |
| `a == c` | `false` | `new` tạo bản riêng |
| `a == d` | `true` | `intern()` trả về bản trong kho |
| `a == e` | `true` | Ghép sẵn lúc biên dịch |
| `a == f` | `false` | Ghép lúc chạy |
| `a.equals(f)` | `true` | Cùng nội dung |

</details>

### 10.2. Vừa: Sắp tên file như con người

Máy sắp `file10.txt` đứng trước `file2.txt`. Viết một `Comparator<String>` sắp các file dạng `chữ + số + đuôi` theo phần chữ, rồi tới **giá trị** của phần số.

**Kết quả cần in ra:**

```text
[File1.txt, file10.txt, file2.txt, file20.txt, note3.txt]
[File1.txt, file2.txt, file10.txt, file20.txt, note3.txt]
```

<details>
<summary><b>Gợi ý</b></summary>

Viết hai hàm nhỏ: một hàm lấy phần chữ đứng trước chữ số đầu tiên, một hàm lấy phần số rồi `Integer.parseInt`. Không có số thì coi là `-1`. Ghép bằng `comparing(...).thenComparingInt(...)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {
    static int firstDigit(String s) {
        int i = 0;
        while (i < s.length() && !Character.isDigit(s.charAt(i))) {
            i++;
        }
        return i;
    }

    static String prefix(String s) {
        return s.substring(0, firstDigit(s)).toLowerCase();
    }

    static int number(String s) {
        int from = firstDigit(s);
        int to = from;
        while (to < s.length() && Character.isDigit(s.charAt(to))) {
            to++;
        }
        return from == to ? -1 : Integer.parseInt(s.substring(from, to));
    }

    public static void main(String[] args) {
        List<String> files = new ArrayList<>(List.of("file10.txt", "file2.txt", "File1.txt", "note3.txt", "file20.txt"));
        files.sort(null);
        System.out.println(files);
        files.sort(Comparator.comparing(Main::prefix).thenComparingInt(Main::number));
        System.out.println(files);
    }
}
```

Cách sắp này có tên là **natural sort**, giống cách Windows Explorer hiện file.

</details>

### 10.3. Khó: Kho chuỗi của riêng bạn

Tự viết lớp `StringPool` có `intern(String s)`: lần đầu gặp một nội dung thì cất, những lần sau trả về **đúng đối tượng** đã cất. Thêm `size()` và `saved()`: số đối tượng thừa đã tránh được.

**Kết quả cần in ra:**

```text
same object: true
size 3, saved 4
```

<details>
<summary><b>Gợi ý</b></summary>

`HashMap<String, String>` với key và value là cùng một chuỗi. `putIfAbsent(s, s)` trả về giá trị cũ, hoặc `null` nếu chưa có.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashMap;
import java.util.Map;

class StringPool {
    private final Map<String, String> pool = new HashMap<>();
    private int saved = 0;

    String intern(String s) {
        String existing = pool.putIfAbsent(s, s);
        if (existing == null) {
            return s;                                 // lần đầu gặp: chính nó thành tấm mẫu
        }
        if (existing != s) {
            saved++;                                  // có bản khác cùng nội dung: bỏ được một bản
        }
        return existing;
    }

    int size() {
        return pool.size();
    }

    int saved() {
        return saved;
    }
}

public class Main {
    public static void main(String[] args) {
        StringPool pool = new StringPool();
        String first = pool.intern(new String("Hanoi"));
        String second = pool.intern(new String("Hanoi"));
        System.out.println("same object: " + (first == second));

        for (String city : "Hue,Hanoi,Hue,Saigon,Hanoi".split(",")) {
            pool.intern(city);
        }
        System.out.println("size " + pool.size() + ", saved " + pool.saved());
    }
}
```

Đây là một trong những nơi hiếm hoi mà dùng `==` với chuỗi là **đúng ý**: ta thật sự muốn hỏi "có phải cùng một đối tượng không".

</details>

---

## 11. Câu hỏi ôn tập

### Bằng nhau

<details>
<summary><b>Câu 1:</b> <code>==</code> với hai chuỗi hỏi điều gì?</summary>

Hai biến có chỉ tới cùng một đối tượng không. Nói cách khác, nó so hai địa chỉ, không hề đọc chữ bên trong.

</details>

<details>
<summary><b>Câu 2:</b> <code>equals</code> với hai chuỗi hỏi điều gì?</summary>

Nội dung hai chuỗi có giống nhau từng ký tự không. Đây là câu bạn thật sự muốn hỏi trong gần như mọi trường hợp. Hoa và thường được coi là khác nhau.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao lỗi dùng <code>==</code> khó phát hiện khi thử nhanh?</summary>

Vì hai literal giống nhau dùng chung một đối tượng trong kho nên `==` cho ra `true`.

</details>

<details>
<summary><b>Câu 4:</b> Chuỗi người dùng nhập vào so bằng <code>==</code> với literal thì ra gì?</summary>

`false`, vì nó là đối tượng mới tạo lúc chạy. Đây là lý do lỗi chỉ lộ ra khi có người dùng thật: lúc thử bằng literal trong code thì vẫn đúng.

</details>

<details>
<summary><b>Câu 5:</b> So sánh không phân biệt hoa thường thế nào?</summary>

`a.equalsIgnoreCase(b)`. Nó còn an toàn khi tham số là `null` (trả về `false`), nhưng `a` thì không được `null`.

</details>

<details>
<summary><b>Câu 6:</b> Viết <code>"admin".equals(role)</code> có lợi gì hơn <code>role.equals("admin")</code>?</summary>

Không bị `NullPointerException` khi `role` là `null`. Chuỗi `"admin"` viết thẳng trong code thì chắc chắn khác `null`, nên đứng ra gọi phương thức luôn an toàn. `role` là `null` thì kết quả là `false`.

</details>

<details>
<summary><b>Câu 7:</b> Cả hai chuỗi đều có thể <code>null</code> thì so thế nào?</summary>

`Objects.equals(a, b)`. Hai cái cùng `null` ra `true`, một cái `null` ra `false`, còn lại thì gọi `equals`.

</details>

<details>
<summary><b>Câu 8:</b> <code>"same? " + a == b</code> sai ở đâu?</summary>

Dấu `+` được tính trước `==`, nên so cả câu với `b`. Phải có ngoặc.

</details>

### String Pool

<details>
<summary><b>Câu 9:</b> String Pool là gì?</summary>

Kho chuỗi dùng chung của Java, mỗi nội dung literal chỉ giữ một bản.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao dùng chung được mà không sợ?</summary>

Vì chuỗi bất biến, không ai sửa được. Nếu sửa được, chỉ cần một chỗ đổi `"Hanoi"` thành `"Hue"` là mọi chỗ khác dùng chung bản đó cũng đổi theo.

</details>

<details>
<summary><b>Câu 11:</b> <code>"a" == "a"</code> ra gì?</summary>

`true`, vì cùng là một bản trong kho. Nhưng đừng dựa vào điều này trong code thật. Chuỗi tới từ bàn phím, file hay database thì không nằm trong kho.

</details>

<details>
<summary><b>Câu 12:</b> <code>new String("a") == "a"</code> ra gì?</summary>

`false`, vì `new` luôn tạo đối tượng riêng. Dùng `equals` thì vẫn ra `true`, vì nội dung giống nhau.

</details>

<details>
<summary><b>Câu 13:</b> <code>new String("abc")</code> tạo ra mấy đối tượng?</summary>

Một hoặc hai: một ngoài kho, và một trong kho nếu trước đó chưa có.

</details>

<details>
<summary><b>Câu 14:</b> <code>"hel" + "lo" == "hello"</code> ra gì?</summary>

`true`, trình biên dịch ghép sẵn hai literal. Ghép literal với literal thì trong file `.class` chỉ còn đúng một chuỗi `hello`.

</details>

<details>
<summary><b>Câu 15:</b> Ghép literal với một biến thường thì kết quả có nằm trong kho không?</summary>

Không. Nó được tạo lúc chạy. Muốn đưa nó vào kho thì gọi `intern()`. Muốn so nội dung thì dùng `equals`, không cần kho.

</details>

<details>
<summary><b>Câu 16:</b> Biến <code>final</code> được gán literal thì ghép ra sao?</summary>

Trình biên dịch coi nó là hằng số nên vẫn ghép sẵn. Vì vậy `final String a = "hel"; (a + "lo") == "hello"` ra `true`, bỏ chữ `final` đi thì ra `false`.

</details>

<details>
<summary><b>Câu 17:</b> <code>intern()</code> làm gì?</summary>

Trả về chuỗi trong kho có cùng nội dung, chưa có thì đưa vào kho.

</details>

<details>
<summary><b>Câu 18:</b> String Pool nằm ở đâu?</summary>

Trên heap, từ Java 7. Trước đó nó nằm trong vùng PermGen có kích thước cố định, gọi `intern()` nhiều dễ bị đầy.

</details>

<details>
<summary><b>Câu 19:</b> Chuỗi trong kho có được dọn rác không?</summary>

Có, khi không còn ai dùng tới. Riêng literal viết trong code thì còn được lớp chứa nó giữ, nên thường sống tới khi chương trình tắt.

</details>

<details>
<summary><b>Câu 20:</b> Khi nào <code>intern()</code> có ích?</summary>

Khi có rất nhiều chuỗi trùng nội dung được tạo ra lúc chạy, ví dụ đọc file lớn.

</details>

### Bên trong

<details>
<summary><b>Câu 21:</b> Từ Java 9, chuỗi lưu nội dung trong gì?</summary>

Mảng `byte[]`, mỗi ký tự 1 byte nếu toàn chữ Latin cơ bản, không thì 2 byte.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao <code>String</code> tính <code>hashCode</code> nhanh khi gọi nhiều lần?</summary>

Kết quả được nhớ lại sau lần đầu, vì nội dung không đổi. Nhờ vậy `String` làm khóa của `HashMap` rất nhanh: tra 1.000 lần vẫn chỉ tính mã băm một lần.

</details>

<details>
<summary><b>Câu 23:</b> Hai chuỗi trùng <code>hashCode</code> có chắc bằng nhau không?</summary>

Không. Ví dụ `"Aa"` và `"BB"`. Cả hai đều có mã băm `2112`. Vì vậy `HashMap` tìm ngăn bằng `hashCode` xong vẫn phải hỏi `equals`.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao có lời khuyên dùng <code>char[]</code> cho mật khẩu?</summary>

Mảng ghi đè xóa được ngay, còn `String` nằm trong bộ nhớ tới khi được dọn.

</details>

### Thứ tự

<details>
<summary><b>Câu 25:</b> <code>compareTo</code> trả về gì?</summary>

Số âm nếu đứng trước, số dương nếu đứng sau, 0 nếu bằng nhau.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao <code>"Zoo"</code> đứng trước <code>"apple"</code>?</summary>

Mã của chữ hoa nhỏ hơn mã của chữ thường. `'Z'` có mã 90, `'a'` có mã 97. `compareTo` chỉ nhìn mã, không biết thứ tự trong từ điển.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao <code>"10"</code> đứng trước <code>"9"</code>?</summary>

So từng ký tự: `'1'` nhỏ hơn `'9'`. Muốn xếp theo giá trị số thì đổi sang số trước: `list.sort(Comparator.comparingInt(Integer::parseInt))`.

</details>

<details>
<summary><b>Câu 28:</b> Sắp xếp không phân biệt hoa thường thế nào?</summary>

`list.sort(String.CASE_INSENSITIVE_ORDER)`. Đây là một `Comparator` có sẵn, dùng được cả cho `TreeMap` và `TreeSet`.

</details>

<details>
<summary><b>Câu 29:</b> Sắp tên tiếng Việt cho đúng bằng gì?</summary>

`Collator.getInstance(Locale.forLanguageTag("vi"))`. `compareTo` xếp theo mã Unicode nên `"Ánh"` bị đẩy xuống sau `"Yến"`. `Collator` biết thứ tự chữ cái của tiếng Việt.

</details>

<details>
<summary><b>Câu 30:</b> So <code>String</code> với <code>StringBuilder</code> thế nào?</summary>

`text.contentEquals(builder)`. Gọi `text.equals(builder)` luôn ra `false`, vì `equals` của `String` chỉ chấp nhận một `String` khác. Cách khác là `text.equals(builder.toString())`.

</details>

---

| [« Bài 1: Làm quen với chuỗi](./01-string-basics.md) | [Về đầu trang](#bài-2-so-sánh-chuỗi-và-string-pool-comparison-and-string-pool) | [Bài 3: StringBuilder »](./03-string-builder.md) |
| :--- | :---: | ---: |
