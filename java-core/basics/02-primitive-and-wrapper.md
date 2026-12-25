# Bài 2: Kiểu nguyên thủy và lớp bọc (Primitive & Wrapper)

> **Java Core · Nhập môn · Bài 2/9**
>
> `int` và `Integer` trông như nhau, dùng thay nhau được gần như mọi lúc. Rồi một ngày `a == b` trả về `true` với số 100 và `false` với số 1000. Hoặc một dòng `int x = map.get("tea");` ném `NullPointerException` dù bạn không hề gọi phương thức nào. Bài này giải thích hai "thế giới" dữ liệu của Java, cầu nối tự động giữa chúng, và những cái hố nằm ngay trên cây cầu đó.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể được tám kiểu nguyên thủy, kích thước và giới hạn của từng kiểu
- [x] Giải thích vì sao Java cần thêm `Integer`, `Double`, `Boolean`...
- [x] Hiểu autoboxing và unboxing: máy tự làm gì sau lưng bạn
- [x] Trả lời câu phỏng vấn kinh điển: vì sao `Integer` 127 bằng nhau còn 128 thì không
- [x] Tránh ba cái bẫy: so sánh bằng `==`, mở hộp `null`, và cộng dồn bằng `Long`

**Bản đồ bài học:**

```mermaid
mindmap
  root((int và Integer))
    Nguyên thủy
      8 kiểu
      Chứa thẳng giá trị
      Không có null
    Lớp bọc
      8 lớp tương ứng
      Là đối tượng
      Có thể null
    Cầu nối
      Boxing
      Unboxing
    Bẫy
      So bằng ==
      Kho từ -128 tới 127
      Mở hộp null
      Chậm khi cộng dồn
    Chọn
      Tính toán thì int
      Collection thì Integer
      Có thể thiếu thì Integer
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tiền mặt và phong bì**. `int` là tờ tiền cầm trên tay. `Integer` là tờ tiền bỏ trong phong bì: gửi đi được, nhưng phải mở ra mới tiêu được, và phong bì **có thể rỗng**.
> 2. Khi dạy, đưa hai học sinh mỗi em một phong bì đựng 50 nghìn rồi hỏi "hai cái này có bằng nhau không?". Có em nói bằng (nhìn tiền), có em nói không (nhìn phong bì). Đó chính là `equals` và `==`.
> 3. Chạy ví dụ ở [mục 4.1](#41-127-thì-bằng-128-thì-không) trước khi đọc lời giải thích. Đoán sai rồi mới nhớ lâu.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Nhập môn Java](./01-java-basics.md), nhất là mục biến và kiểu dữ liệu. Biết thêm [Lớp và đối tượng](../oop/01-class-and-object.md) thì mục 2 sẽ dễ hơn.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Tám kiểu nguyên thủy](#1-tám-kiểu-nguyên-thủy)
2. [Vì sao cần thêm lớp bọc?](#2-vì-sao-cần-thêm-lớp-bọc)
3. [Autoboxing và unboxing](#3-autoboxing-và-unboxing)
4. [Bốn cái bẫy](#4-bốn-cái-bẫy)
5. [Dùng cái nào?](#5-dùng-cái-nào)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: bảng điểm có người vắng thi](#8-ví-dụ-tổng-hợp-bảng-điểm-có-người-vắng-thi)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm tạp hóa bà Năm nhận **tiền mặt**. Khách đưa tờ 50 nghìn, bà bỏ vào ngăn kéo, thối lại, xong. Nhanh, gọn, không ai phải nghĩ.

Một hôm bà cần gửi tiền về quê cho ba đứa cháu. Xe đò **không nhận tiền rời**, chỉ nhận **phong bì có ghi tên**. Bà đành bỏ tiền vào phong bì. Tiền vẫn là tiền đó, chỉ thêm một lớp giấy bên ngoài.

Từ đó tiệm bà có vài chuyện lạ:

- Hai phong bì cùng đựng 50 nghìn. Thằng Tí hỏi: *"Hai cái này có giống nhau không bà?"* Nhìn **tiền** thì giống. Nhìn **phong bì** thì rõ ràng là hai cái khác nhau.
- Bà hay gửi những số nhỏ như 10, 20, 50 nghìn, nên **chuẩn bị sẵn** một xấp phong bì cho các số đó. Ai cần 50 nghìn thì bà đưa **đúng cái đã làm sẵn**.
- Có hôm bà vội, dán một phong bì **rỗng**. Đứa cháu mở ra định tiêu, không có gì, khóc um lên.

Và đây là phần tương ứng:

- Tiền mặt là **kiểu nguyên thủy** (`int`, `double`...).
- Phong bì là **lớp bọc** (`Integer`, `Double`...).
- Xe đò chỉ nhận phong bì là **`List`, `Map`, generics**: chỉ nhận đối tượng.
- Xấp phong bì làm sẵn là **Integer cache**, từ -128 tới 127.
- Mở phong bì rỗng là **unboxing `null`**, ra `NullPointerException`.

![Tiền mặt đưa thẳng qua quầy, còn gửi xe đò thì phải bỏ phong bì, và có phong bì rỗng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Kiểu nguyên thủy (primitive)** | Kiểu có sẵn của ngôn ngữ, biến chứa thẳng giá trị | Tiền mặt trên tay |
| **Lớp bọc (wrapper)** | Lớp gói một giá trị nguyên thủy thành đối tượng | Phong bì đựng tiền |
| **Boxing** | Từ `int` thành `Integer` | Bỏ tiền vào phong bì |
| **Unboxing** | Từ `Integer` về `int` | Mở phong bì lấy tiền ra |
| **Autoboxing** | Java tự làm hai việc trên cho bạn | Có người đứng cạnh bỏ phong bì giúp |
| **Bit, byte** | 1 bit là một chữ số 0 hoặc 1. 8 bit là 1 byte | Công tắc bật tắt, và một dãy 8 công tắc |
| **Cache** | Kho làm sẵn để dùng lại | Xấp phong bì chuẩn bị trước |
| **`null`** | "Không trỏ tới đối tượng nào" | Phong bì rỗng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1.1, 2, 3.1, 4.1, 4.2 | Phân biệt được `int` và `Integer`, tránh hai lỗi hay gặp nhất |
| **Lần hai** | 1.2, 1.3, 3.2, 5, 8 | Chọn đúng kiểu trong từng tình huống |
| **Khi ôn phỏng vấn** | 4.3, 4.4, 6 | Giải thích được cache, chi phí bộ nhớ, thứ tự chọn phương thức |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Tám kiểu nguyên thủy

### 1.1. Bảng cần nhớ

| Kiểu | Kích thước | Giá trị nhỏ nhất và lớn nhất | Mặc định | Dùng cho |
| :--- | :---: | :--- | :---: | :--- |
| `byte` | 1 byte | -128 tới 127 | `0` | Dữ liệu thô: file, mạng |
| `short` | 2 byte | -32.768 tới 32.767 | `0` | Hầu như không dùng |
| **`int`** | 4 byte | khoảng -2,1 tỷ tới 2,1 tỷ | `0` | **Số nguyên mặc định** |
| **`long`** | 8 byte | khoảng 9,2 tỷ tỷ hai phía | `0L` | Mã số, mili giây, tiền đồng lớn |
| `float` | 4 byte | chính xác khoảng 7 chữ số | `0.0f` | Đồ họa |
| **`double`** | 8 byte | chính xác khoảng 15 chữ số | `0.0` | **Số thực mặc định** |
| `char` | 2 byte | `'\u0000'` tới `'\uffff'` | `'\u0000'` | Một ký tự |
| **`boolean`** | JVM tự quyết | `true` hoặc `false` | `false` | Đúng, sai |

Bốn kiểu in đậm chiếm hơn 95% code bạn sẽ gặp. Cột "mặc định" chỉ áp dụng cho **thuộc tính** của đối tượng và **phần tử mảng**. Biến cục bộ thì phải tự gán trước khi dùng, không gán là không biên dịch được.

`String` **không** có trong bảng này. Nó là một lớp, dù được Java ưu ái cho viết trong dấu nháy kép.

### 1.2. Tự hỏi máy

Không cần thuộc các con số giới hạn, vì lớp bọc cất sẵn chúng:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("byte  " + Byte.MIN_VALUE + " .. " + Byte.MAX_VALUE + "  (" + Byte.BYTES + " byte)");
        System.out.println("int   " + Integer.MIN_VALUE + " .. " + Integer.MAX_VALUE + "  (" + Integer.BYTES + " bytes)");
        System.out.println("long  " + Long.MIN_VALUE + " .. " + Long.MAX_VALUE + "  (" + Long.BYTES + " bytes)");
        System.out.println("char  " + (int) Character.MIN_VALUE + " .. " + (int) Character.MAX_VALUE);
        System.out.println("double max " + Double.MAX_VALUE);
        System.out.println("double min " + Double.MIN_VALUE + "   <- not a negative number!");
    }
}
```

**Kết quả:**

```text
byte  -128 .. 127  (1 byte)
int   -2147483648 .. 2147483647  (4 bytes)
long  -9223372036854775808 .. 9223372036854775807  (8 bytes)
char  0 .. 65535
double max 1.7976931348623157E308
double min 4.9E-324   <- not a negative number!
```

> [!WARNING]
> `Double.MIN_VALUE` là số **dương nhỏ nhất** (gần bằng 0), không phải số âm nhỏ nhất. Đi tìm giá trị lớn nhất mà khởi tạo `max = Double.MIN_VALUE` thì với danh sách toàn số âm sẽ ra kết quả sai. Muốn "nhỏ hơn mọi số" thì dùng `Double.NEGATIVE_INFINITY`.

### 1.3. Viết số trong code

```java
public class Main {
    public static void main(String[] args) {
        long population = 8_200_000_000L;     // vượt int nên phải có chữ L, dấu _ chỉ để dễ đọc
        float ratio = 1.5f;                   // không có f thì là double
        int hex = 0xFF;                       // hệ 16
        int binary = 0b1010;                  // hệ 2
        int octal = 010;                      // hệ 8: bắt đầu bằng số 0!
        char letter = 'A';
        System.out.println(population + " " + ratio + " " + hex + " " + binary + " " + octal);
        System.out.println(letter + 1);              // char + int ra int
        System.out.println((char) (letter + 1));
    }
}
```

**Kết quả:**

```text
8200000000 1.5 255 10 8
66
B
```

Hai điều hay làm người ta bất ngờ: `010` là **tám** chứ không phải mười, và `'A' + 1` là `66`. Vì sao số quá lớn lại bị tràn, vì sao `0.1 + 0.2` không ra `0.3`? Đó là chủ đề của [bài 3](./03-numbers-and-big-decimal.md).

---

## 2. Vì sao cần thêm lớp bọc?

### 2.1. Biến chứa gì?

Khác biệt gốc rễ giữa hai loại nằm ở **thứ nằm trong biến**:

- `int a = 5;` thì trong `a` là chính **số 5**.
- `Integer b = 5;` thì trong `b` là **địa chỉ** của một đối tượng, và trong đối tượng đó mới có số 5.

![Biến int chứa thẳng số 5, biến Integer chứa mũi tên chỉ tới đối tượng có số 5 bên trong](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/02-memory.png)

Từ đó suy ra được mọi khác biệt còn lại:

| | `int` | `Integer` |
| :--- | :--- | :--- |
| Là gì | Giá trị | Đối tượng |
| Có thể `null` | Không | Có |
| Gọi phương thức được | Không | Có: `b.compareTo(c)` |
| Bỏ vào `List`, `Map` | Không | Có |
| `==` so sánh | Giá trị | **Địa chỉ** |
| Giá trị mặc định của thuộc tính | `0` | `null` |
| Bộ nhớ | 4 byte | Khoảng 16 byte, cộng thêm địa chỉ |

### 2.2. Ba lúc bắt buộc dùng lớp bọc

**Một, collection và generics.** `List<int>` không biên dịch được, phải là `List<Integer>`. Lý do nằm ở [xóa kiểu](../generics/05-type-erasure.md): bên trong, danh sách chỉ biết chứa đối tượng.

**Hai, cần phân biệt "bằng 0" với "không có".** Bạn An thi được 0 điểm khác hẳn bạn Bình **chưa thi**. `int score` không nói được chuyện "chưa thi", `Integer score` thì được: `null`. Đó là lý do cột cho phép `NULL` trong database luôn được ánh xạ sang `Integer`, `Long`, không phải `int`.

**Ba, cần các hàm tiện ích.** Lớp bọc là nơi để những phương thức như đổi chữ thành số:

```java
public class Main {
    public static void main(String[] args) {
        int n = Integer.parseInt("42");                 // chữ thành int
        Integer boxed = Integer.valueOf("42");          // chữ thành Integer
        System.out.println(n + 1);
        System.out.println(boxed.equals(n));
        System.out.println(Integer.toBinaryString(10) + " " + Integer.toHexString(255));
        System.out.println(Integer.max(3, 9) + " " + Integer.compare(3, 9));
        System.out.println(Character.isDigit('7') + " " + Character.toUpperCase('b'));
        System.out.println(Boolean.parseBoolean("TRUE") + " " + Boolean.parseBoolean("yes"));
    }
}
```

**Kết quả:**

```text
43
true
1010 ff
9 -1
true B
true false
```

`parseInt` trả về `int`, `valueOf` trả về `Integer`. Và `Boolean.parseBoolean` chỉ nhận đúng chữ "true" (không phân biệt hoa thường). Mọi thứ khác, kể cả `"yes"` và `"1"`, đều là `false`, **không** báo lỗi.

Tám lớp bọc: `Byte`, `Short`, `Integer`, `Long`, `Float`, `Double`, `Character`, `Boolean`. Chỉ có hai cái tên không viết hoa chữ đầu là xong: `int` thành `Integer`, `char` thành `Character`.

---

## 3. Autoboxing và unboxing

### 3.1. Java tự bỏ phong bì giúp bạn

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        Integer a = 5;                 // boxing:   Integer.valueOf(5)
        int b = a;                     // unboxing: a.intValue()
        List<Integer> scores = new ArrayList<>();
        scores.add(9);                 // boxing
        int first = scores.get(0);     // unboxing
        int sum = a + b + first;       // a được mở ra để cộng
        System.out.println(sum);
    }
}
```

**Kết quả:**

```text
19
```

Bạn viết gọn, còn trình biên dịch chèn thêm lời gọi. Nhìn tận mắt bằng `javap`:

```java
public class Main {
    public static void main(String[] args) {
        Integer a = 5;
        int b = a;
        System.out.println(b);
    }
}
```

```console
$ javap -c Main.class | grep -oE 'Integer\.(valueOf|intValue).*'
Integer.valueOf:(I)Ljava/lang/Integer;
Integer.intValue:()I
```

Hãy nhớ đúng hai cái tên này: **`valueOf`** khi đóng, **`intValue`** khi mở. Mọi cái bẫy ở mục 4 đều giải thích được bằng chúng.

### 3.2. Khi nào Java tự đổi, khi nào không

| Tình huống | Kết quả |
| :--- | :--- |
| `Integer a = 5;` | Đóng hộp |
| `a + 1`, `a > 3`, `a++` | Mở hộp để tính |
| `a == 5` (một bên là `int`) | Mở hộp, so **giá trị** |
| `a == b` (cả hai là `Integer`) | **Không** mở, so **địa chỉ** |
| `Long x = 5;` | **Không biên dịch được**. Phải viết `5L` |
| `long y = a;` | Được: mở ra `int`, rồi nới thành `long` |

Dòng thứ năm đáng nhớ: Java không vừa đổi kiểu số vừa đóng hộp trong một bước.

```java
public class Main {
    public static void main(String[] args) {
        Long id = 5;
        System.out.println(id);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:3: error: incompatible types: int cannot be converted to Long
        Long id = 5;
                  ^
```

---

## 4. Bốn cái bẫy

### 4.1. 127 thì bằng, 128 thì không

```java
public class Main {
    public static void main(String[] args) {
        Integer a = 127;
        Integer b = 127;
        Integer c = 128;
        Integer d = 128;
        System.out.println(a == b);
        System.out.println(c == d);
        System.out.println(c.equals(d));
    }
}
```

**Kết quả:**

```text
true
false
true
```

Có lẽ đây là câu hỏi phỏng vấn Java nổi tiếng nhất. Giải thích bằng hai ý:

1. `==` giữa hai `Integer` so **địa chỉ**, không so số.
2. `Integer.valueOf` có một **kho làm sẵn** cho các số từ **-128 tới 127**. Hỏi số nằm trong kho thì luôn nhận về **cùng một đối tượng**. Ngoài kho thì mỗi lần hỏi là một đối tượng mới.

![Số trong khoảng -128 tới 127 lấy chung một đối tượng trong kho, số ngoài khoảng thì tạo đối tượng mới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/02-cache.png)

Nguy hiểm ở chỗ: thử với số nhỏ thì **chạy đúng**. Code so sánh mã đơn hàng bằng `==` qua hết mọi bài kiểm thử (mã 1, 2, 3...), lên môi trường thật tới đơn thứ 128 thì hỏng.

**Quy tắc:** so hai lớp bọc thì **luôn** dùng `equals`. Có thể `null` thì `Objects.equals(a, b)`.

### 4.2. Mở phong bì rỗng

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> stock = new HashMap<>();
        stock.put("tea", 10);
        try {
            int coffee = stock.get("coffee");       // get trả về null
            System.out.println(coffee);
        } catch (NullPointerException e) {
            System.out.println(e.getMessage());
        }
        System.out.println(stock.getOrDefault("coffee", 0));
    }
}
```

**Kết quả:**

```text
Cannot invoke "java.lang.Integer.intValue()" because the return value of "java.util.Map.get(Object)" is null
0
```

Dòng bị lỗi không có dấu chấm nào trên một biến `null`, nên người mới rất khó nhìn ra. Thật ra có: `stock.get("coffee")`**`.intValue()`**, do máy chèn vào.

Cách tránh: `getOrDefault`, hoặc giữ kết quả ở kiểu `Integer` rồi kiểm tra `null` trước.

### 4.3. Cộng dồn bằng Long

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
public class Main {
    public static void main(String[] args) {
        int n = 20_000_000;
        for (int round = 0; round < 3; round++) {      // hai vòng đầu cho máy ảo quen việc
            long t1 = System.nanoTime();
            Long slow = 0L;
            for (int i = 0; i < n; i++) {
                slow += i;                             // mở ra, cộng, đóng hộp mới
            }
            long t2 = System.nanoTime();
            long fast = 0L;
            for (int i = 0; i < n; i++) {
                fast += i;
            }
            long t3 = System.nanoTime();
            if (round == 2) {
                System.out.println("same result: " + slow.equals(fast));
                System.out.println("Long is more than 3 times slower: " + ((t2 - t1) > 3 * (t3 - t2)));
            }
        }
    }
}
```

**Kết quả:**

```text
same result: true
Long is more than 3 times slower: true
```

Khác nhau đúng **một chữ L viết hoa**. Với `Long`, mỗi vòng lặp tạo một đối tượng mới, hai mươi triệu vòng là khoảng hai mươi triệu phong bì. Biến dùng để tính toán thì luôn để kiểu nguyên thủy.

### 4.4. Toán tử ba ngôi âm thầm mở hộp

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
public class Main {
    static Integer find(boolean found) {
        return found ? 1 : null;
    }

    public static void main(String[] args) {
        Integer missing = null;
        boolean useDefault = false;
        try {
            Integer result = useDefault ? 0 : missing;     // 0 là int, missing là Integer
            System.out.println(result);
        } catch (NullPointerException e) {
            System.out.println("NullPointerException at the ternary");
        }
        System.out.println(find(false));
    }
}
```

**Kết quả:**

```text
NullPointerException at the ternary
null
```

Một bên là `int`, một bên là `Integer` thì Java quyết định kiểu chung là **`int`**, nên mở hộp `missing` và nổ. Còn ở `find`, một bên là `int`, một bên là chữ `null` (không phải biến kiểu `Integer`), nên kiểu chung là `Integer`, không sao cả. Cách tránh: cho hai bên **cùng kiểu**, hoặc viết hẳn `if`.

---

## 5. Dùng cái nào?

![Cây quyết định: tính toán thì dùng int, bỏ vào collection hoặc có thể thiếu thì dùng Integer](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/02-choose.png)

| Tình huống | Chọn | Vì sao |
| :--- | :--- | :--- |
| Biến cục bộ, vòng lặp, phép tính | `int`, `long`, `double` | Nhanh, không thể `null` |
| Phần tử của `List`, `Map`, `Set` | `Integer`, `Long`... | Bắt buộc |
| Thuộc tính **luôn có** giá trị | `int` | Không ai phải kiểm tra `null` |
| Thuộc tính **có thể thiếu** (cột cho phép `NULL`) | `Integer` | `null` nghĩa là chưa có |
| `id` của entity trong Spring Data JPA | `Long` | Đối tượng mới chưa có id, `null` nói lên điều đó |
| Mảng lớn các con số | `int[]` | Đỡ khoảng 4 tới 5 lần bộ nhớ so với `Integer[]` |
| Stream nhiều số | `IntStream` | Không đóng hộp từng phần tử |

Mặc định cứ chọn kiểu nguyên thủy. Chỉ đổi sang lớp bọc khi rơi vào một trong các dòng có lý do rõ ràng.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Kho Integer nằm ở đâu, đổi được không?

Kho được tạo trong lớp `Integer.IntegerCache`, một lần, lúc JVM khởi động. Cận dưới luôn là -128. Cận **trên** nới được bằng tham số `-XX:AutoBoxCacheMax=1000`. `Byte`, `Short`, `Long` cũng có kho -128 tới 127, `Character` có kho 0 tới 127, `Boolean` có đúng hai đối tượng. `Float` và `Double` **không có kho**.

### 6.2. new Integer(5) thì sao?

Cách viết cũ `new Integer(5)` luôn tạo đối tượng mới, kể cả số nhỏ, nên `new Integer(5) == new Integer(5)` là `false`. Các constructor này bị đánh dấu bỏ từ Java 9 và sẽ bị gỡ hẳn. Dùng `Integer.valueOf(5)` hoặc viết `5`.

### 6.3. Lớp bọc là bất biến

`Integer` không có phương thức nào đổi giá trị bên trong. `a++` với `a` là `Integer` thật ra là: mở ra, cộng 1, đóng vào **phong bì mới**, rồi cho `a` chỉ sang đó. Vì vậy truyền `Integer` vào phương thức rồi tăng lên thì bên ngoài không thấy gì, xem [bài 6](./06-pass-by-value.md).

### 6.4. remove(1) xóa cái gì?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(List.of(3, 2, 1));
        list.remove(1);                        // int: xóa ở VỊ TRÍ 1
        System.out.println(list);
        list.remove(Integer.valueOf(1));       // Integer: xóa PHẦN TỬ 1
        System.out.println(list);
    }
}
```

**Kết quả:**

```text
[3, 1]
[3]
```

`List` có hai bản `remove`: theo vị trí (`int`) và theo phần tử (`Object`). Java chọn bản khớp **không cần đóng hộp** trước. Thứ tự chọn đầy đủ nằm ở bài [Nạp chồng](../oop/05-method-overloading.md#4-chuyển-kiểu-khi-gọi-phương-thức).

### 6.5. equals cũng có thể đánh lừa

`Long.valueOf(5).equals(5)` là **`false`**: `5` được đóng thành `Integer`, mà `Long.equals` chỉ nhận `Long`. Viết `equals(5L)` mới đúng. Lỗi này hay gặp khi tìm trong `Map<Long, User>` bằng `map.get(5)`: luôn ra `null`, không báo lỗi gì.

---

## 7. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Ba phép so sánh

```java
public class Main {
    public static void main(String[] args) {
        Integer a = 1000;
        int b = 1000;
        Integer c = 1000;
        System.out.println((a == b) + " " + (a == c) + " " + (a <= c && a >= c));
    }
}
```

**Kết quả:**

```text
true false true
```

`a == b` có một bên là `int` nên mở hộp, so giá trị. `a == c` hai bên đều là đối tượng nên so địa chỉ. `<=` và `>=` không áp dụng được cho địa chỉ nên luôn mở hộp. Kết quả nghe vô lý: `a` không bằng `c`, nhưng cũng không lớn hơn, không nhỏ hơn.

### 7.2. Tìm trong tập hợp

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<Short> set = new HashSet<>();
        for (short i = 0; i < 100; i++) {
            set.add(i);
            set.remove(i - 1);
        }
        System.out.println(set.size());
    }
}
```

**Kết quả:**

```text
100
```

`i - 1` có kiểu **`int`**, nên được đóng thành `Integer`. Trong tập chỉ có `Short`, không bao giờ bằng `Integer`, nên chẳng xóa được phần tử nào. Đây là câu đố nổi tiếng trong sách *Java Puzzlers*.

### 7.3. Chữ hay số?

```java
public class Main {
    static void show(Object o) {
        System.out.println(o.getClass().getSimpleName() + " " + o);
    }

    public static void main(String[] args) {
        show('a');
        show('a' + 1);
        show((char) ('a' + 1));
        show(1 + 2L);
        show(1 / 2.0f);
    }
}
```

**Kết quả:**

```text
Character a
Integer 98
Character b
Long 3
Float 0.5
```

Phép tính giữa hai kiểu khác nhau cho ra kiểu **rộng hơn**, rồi mới đóng hộp theo kiểu đó. `char + int` ra `int`, `int + long` ra `long`, `int / float` ra `float`.

---

## 8. Ví dụ tổng hợp: bảng điểm có người vắng thi

Lớp có bạn thi được 0 điểm, có bạn **vắng**. Hai chuyện đó phải tính khác nhau: 0 điểm thì kéo trung bình xuống, vắng thì không tính.

```java
import java.util.LinkedHashMap;
import java.util.Map;

class ScoreBoard {
    private final Map<String, Integer> scores = new LinkedHashMap<>();   // Integer: null là vắng thi

    void record(String name, Integer score) {
        if (score != null && (score < 0 || score > 10)) {                // kiểm tra null TRƯỚC khi so sánh
            throw new IllegalArgumentException("Bad score: " + score);
        }
        scores.put(name, score);
    }

    double average() {                                                   // tính toán: kiểu nguyên thủy
        int sum = 0;
        int count = 0;
        for (Integer s : scores.values()) {
            if (s != null) {
                sum += s;
                count++;
            }
        }
        return count == 0 ? 0.0 : (double) sum / count;
    }

    boolean sameScore(String a, String b) {
        Integer x = scores.get(a);
        Integer y = scores.get(b);
        return x != null && x.equals(y);                                 // equals, không phải ==
    }

    void print() {
        scores.forEach((name, s) -> System.out.println(name + ": " + (s == null ? "absent" : s.toString())));
    }
}

public class Main {
    public static void main(String[] args) {
        ScoreBoard board = new ScoreBoard();
        board.record("An", 9);
        board.record("Binh", 0);
        board.record("Chi", null);
        board.record("Dung", 9);
        board.print();
        System.out.println("average = " + board.average());
        System.out.println("An and Dung same: " + board.sameScore("An", "Dung"));
        System.out.println("Chi and nobody same: " + board.sameScore("Chi", "Nobody"));
    }
}
```

**Kết quả:**

```text
An: 9
Binh: 0
Chi: absent
Dung: 9
average = 6.0
An and Dung same: true
Chi and nobody same: false
```

Ba quyết định đáng để ý: dữ liệu **cất giữ** dùng `Integer` vì có thể thiếu, biến **tính toán** dùng `int`, và so sánh dùng `equals`. Nếu dùng `int` cho điểm thì bạn Chi sẽ bị 0 điểm, trung bình cả lớp thành 4.5, và không ai hiểu vì sao.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | So hai `Integer` bằng `==` | Đúng với số nhỏ, sai từ 128 trở lên. Dùng `equals` |
| 2 | `int x = map.get(key)` khi có thể không có khóa | `NullPointerException`. Dùng `getOrDefault` |
| 3 | `Long sum = 0L` rồi cộng dồn trong vòng lặp | Chậm, tạo rác. Dùng `long` |
| 4 | `List<int>` | Không biên dịch. `List<Integer>` |
| 5 | `Long id = 5;` | Không biên dịch. Viết `5L` |
| 6 | `mapOfLong.get(5)` | Luôn `null`, vì `5` là `Integer`. Viết `5L` |
| 7 | `max = Double.MIN_VALUE` | Đó là số dương rất nhỏ. Dùng `NEGATIVE_INFINITY` |
| 8 | Viết `int code = 010;` | Ra 8, vì số 0 đứng đầu nghĩa là hệ 8 |
| 9 | Thuộc tính `int` cho cột cho phép `NULL` | Không phân biệt được 0 với chưa có. Dùng `Integer` |
| 10 | `list.remove(1)` với ý xóa số 1 | Xóa phần tử ở vị trí 1. Dùng `Integer.valueOf(1)` |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Tám kiểu nguyên thủy: `byte short int long float double char boolean`. Biến chứa **thẳng giá trị**.
> - Mỗi kiểu có một **lớp bọc**: là đối tượng, có thể `null`, bỏ được vào collection.
> - Đóng hộp gọi `valueOf`, mở hộp gọi `intValue`. Java tự chèn.
> - Kho sẵn từ **-128 tới 127** nên `==` lúc đúng lúc sai. Luôn dùng **`equals`**.
> - Mở hộp `null` thì **`NullPointerException`**.
> - Tính toán dùng nguyên thủy. Collection, hoặc giá trị có thể thiếu, thì dùng lớp bọc.
> - Lớp bọc **bất biến**.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Tìm ba lỗi

Đoạn code dưới đây biên dịch được nhưng có **ba** chỗ sẽ gây lỗi hoặc sai khi chạy thật. Tìm và sửa.

```java
static boolean canOrder(Map<String, Integer> stock, String item, Integer wanted, Integer limit) {
    int available = stock.get(item);
    if (wanted == limit) {
        System.out.println("reached the limit");
    }
    Integer total = 0;
    for (Integer quantity : stock.values()) {
        total += quantity;
    }
    return available >= wanted && total > 0;
}
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi lỗi ứng với một mục nhỏ trong mục 4: có dòng mở hộp `null`, có dòng so địa chỉ, có dòng đóng hộp trong vòng lặp.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
static boolean canOrder(Map<String, Integer> stock, String item, Integer wanted, Integer limit) {
    int available = stock.getOrDefault(item, 0);      // 1. không có hàng thì là 0, không nổ
    if (wanted.equals(limit)) {                       // 2. so giá trị
        System.out.println("reached the limit");
    }
    int total = 0;                                    // 3. tính toán thì dùng int
    for (Integer quantity : stock.values()) {
        total += quantity;
    }
    return available >= wanted && total > 0;
}
```

Tốt hơn nữa là đổi `wanted` và `limit` thành `int`, vì hai tham số này không bao giờ được phép thiếu. Khi đó `==` lại đúng.

</details>

### 11.2. Vừa: Đếm số lần xuất hiện

Cho mảng `{1000, 5, 1000, 7, 5, 1000}`. Dùng `Map<Integer, Integer>` đếm số lần xuất hiện, rồi in ra số xuất hiện nhiều nhất. Không được dùng `==` giữa hai `Integer`.

**Kết quả cần in ra:**

```text
{5=2, 7=1, 1000=3}
1000 appears 3 times
```

<details>
<summary><b>Gợi ý</b></summary>

`counts.merge(n, 1, Integer::sum)` cộng thêm 1, chưa có thì đặt là 1. Duyệt `entrySet()`, giữ số đếm lớn nhất trong một biến `int`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        int[] numbers = {1000, 5, 1000, 7, 5, 1000};
        Map<Integer, Integer> counts = new TreeMap<>();
        for (int n : numbers) {
            counts.merge(n, 1, Integer::sum);
        }
        System.out.println(counts);

        int best = 0;
        int bestCount = 0;
        for (Map.Entry<Integer, Integer> e : counts.entrySet()) {
            if (e.getValue() > bestCount) {          // Integer > int: mở hộp, so giá trị
                bestCount = e.getValue();
                best = e.getKey();
            }
        }
        System.out.println(best + " appears " + bestCount + " times");
    }
}
```

`best` và `bestCount` là `int`, nên mỗi lần so sánh đều so giá trị thật.

</details>

### 11.3. Khó: Tự viết lớp bọc

Viết lớp `Money` bọc một số `long` (đơn vị đồng), bất biến, có `of(long)`, `value()`, `plus(Money)`, `equals`, `hashCode`, `toString`. Thêm một kho dùng lại cho các mệnh giá từ 0 tới 100.

**Kết quả cần in ra:**

```text
true
false
true
5000d
```

<details>
<summary><b>Gợi ý</b></summary>

Học theo `Integer`: constructor `private`, phương thức `static of` kiểm tra số có nằm trong kho không, có thì trả phần tử trong mảng `CACHE`. Mảng đó được tạo một lần trong khối `static`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
final class Money {
    private static final Money[] CACHE = new Money[101];

    static {
        for (int i = 0; i < CACHE.length; i++) {
            CACHE[i] = new Money(i);
        }
    }

    private final long value;

    private Money(long value) {
        this.value = value;
    }

    static Money of(long value) {
        return value >= 0 && value < CACHE.length ? CACHE[(int) value] : new Money(value);
    }

    long value() {
        return value;
    }

    Money plus(Money other) {
        return of(Math.addExact(value, other.value));      // đối tượng mới, không sửa cái cũ
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Money m && m.value == value;
    }

    @Override
    public int hashCode() {
        return Long.hashCode(value);
    }

    @Override
    public String toString() {
        return value + "d";
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Money.of(50) == Money.of(50));
        System.out.println(Money.of(5000) == Money.of(5000));
        System.out.println(Money.of(5000).equals(Money.of(5000)));
        System.out.println(Money.of(30).plus(Money.of(4970)));
    }
}
```

Bạn vừa tự viết lại `Integer`: kho dùng lại, bất biến, `equals` so giá trị. Hai dòng đầu lặp lại đúng hiện tượng 127 và 128, lần này do chính tay bạn tạo ra.

</details>

---

## 12. Câu hỏi ôn tập

### Kiểu nguyên thủy

<details>
<summary><b>Câu 1:</b> Java có mấy kiểu nguyên thủy, kể tên?</summary>

Tám: `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`. Mọi thứ còn lại, kể cả `String` và mảng, đều là đối tượng.

</details>

<details>
<summary><b>Câu 2:</b> <code>int</code> và <code>long</code> chiếm bao nhiêu byte?</summary>

`int` 4 byte, `long` 8 byte. Con số này giống nhau trên mọi máy, khác với C, nơi kích thước tùy hệ điều hành.

</details>

<details>
<summary><b>Câu 3:</b> Khi nào phải dùng <code>long</code> thay cho <code>int</code>?</summary>

Khi giá trị có thể vượt khoảng 2,1 tỷ: thời gian tính bằng mili giây, tổng tiền, mã số bản ghi trong bảng lớn.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao phải viết <code>8_200_000_000L</code> có chữ L?</summary>

Số nguyên viết trong code mặc định là `int`, mà số này vượt `int` nên không có `L` là lỗi biên dịch. Dấu `_` chỉ để dễ đọc, máy bỏ qua.

</details>

<details>
<summary><b>Câu 5:</b> <code>String</code> có phải kiểu nguyên thủy không?</summary>

Không. Nó là một lớp, biến `String` chứa địa chỉ và có thể `null`. Java chỉ ưu ái cho viết trong dấu nháy kép và nối bằng `+`.

</details>

<details>
<summary><b>Câu 6:</b> Giá trị mặc định của thuộc tính <code>int</code> và <code>Integer</code> là gì?</summary>

`int` là `0`, `Integer` là `null`. Biến cục bộ thì không có mặc định, chưa gán mà dùng là lỗi biên dịch.

</details>

<details>
<summary><b>Câu 7:</b> <code>int x = 010;</code> thì <code>x</code> bằng mấy?</summary>

Bằng 8. Số 0 đứng đầu báo hiệu hệ 8. Vì vậy đừng thêm số 0 vào trước cho thẳng cột.

</details>

### Lớp bọc

<details>
<summary><b>Câu 8:</b> Lớp bọc là gì, vì sao cần?</summary>

Lớp gói một giá trị nguyên thủy thành đối tượng. Cần vì collection và generics chỉ nhận đối tượng, và vì đôi khi cần `null` để nói "chưa có".

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không viết được <code>List&lt;int&gt;</code>?</summary>

Generics chỉ nhận kiểu tham chiếu. Sau khi xóa kiểu, danh sách chứa `Object`, mà `int` không phải `Object`.

</details>

<details>
<summary><b>Câu 10:</b> Cột trong database cho phép <code>NULL</code> thì dùng <code>int</code> hay <code>Integer</code>?</summary>

`Integer`. Dùng `int` thì `NULL` thành `0`, không còn phân biệt được "0 điểm" với "chưa thi".

</details>

<details>
<summary><b>Câu 11:</b> <code>parseInt</code> khác <code>valueOf</code> thế nào?</summary>

`Integer.parseInt("42")` trả về `int`, `Integer.valueOf("42")` trả về `Integer`. Cả hai ném `NumberFormatException` khi chữ không phải là số.

</details>

<details>
<summary><b>Câu 12:</b> <code>Boolean.parseBoolean("yes")</code> ra gì?</summary>

`false`. Chỉ chữ "true", không phân biệt hoa thường, mới ra `true`. Nó không báo lỗi nên dễ bị bỏ sót.

</details>

<details>
<summary><b>Câu 13:</b> Lớp bọc có sửa được giá trị bên trong không?</summary>

Không, chúng bất biến. `a++` với `Integer` tạo ra đối tượng mới rồi cho `a` chỉ sang đó.

</details>

### Autoboxing

<details>
<summary><b>Câu 14:</b> Autoboxing là gì?</summary>

Java tự đổi từ nguyên thủy sang lớp bọc, ví dụ `Integer a = 5` thành `Integer.valueOf(5)`. Chiều ngược lại gọi là unboxing, bằng `intValue()`.

</details>

<details>
<summary><b>Câu 15:</b> <code>a == 5</code> với <code>a</code> là <code>Integer</code> so sánh gì?</summary>

So giá trị. Một bên là `int` nên bên kia được mở hộp trước khi so.

</details>

<details>
<summary><b>Câu 16:</b> <code>a == b</code> với cả hai là <code>Integer</code> so sánh gì?</summary>

So địa chỉ hai đối tượng. Đây là lý do phải dùng `equals`.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao <code>Long id = 5;</code> không biên dịch được?</summary>

Java không vừa nới `int` thành `long` vừa đóng hộp trong một bước. Viết `5L` là được.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao <code>long y = a;</code> với <code>a</code> là <code>Integer</code> lại được?</summary>

Mở hộp ra `int`, rồi nới từ `int` sang `long`. Chiều này Java cho phép.

</details>

### Bẫy

<details>
<summary><b>Câu 19:</b> Vì sao hai <code>Integer</code> cùng là 127 thì <code>==</code> cho <code>true</code>, còn 128 thì <code>false</code>?</summary>

`Integer.valueOf` giữ sẵn một kho đối tượng cho các số từ -128 tới 127. Trong kho thì dùng chung một đối tượng, ngoài kho thì mỗi lần tạo cái mới.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao lỗi so <code>Integer</code> bằng <code>==</code> khó phát hiện khi kiểm thử?</summary>

Dữ liệu kiểm thử thường là số nhỏ, nằm trong kho nên chạy đúng. Lên thật, tới số 128 mới hỏng.

</details>

<details>
<summary><b>Câu 21:</b> So hai <code>Integer</code> có thể <code>null</code> thì viết thế nào?</summary>

`Objects.equals(a, b)`. Nó xử lý cả trường hợp một hoặc hai bên là `null`.

</details>

<details>
<summary><b>Câu 22:</b> <code>int x = map.get("coffee")</code> ném lỗi gì khi không có khóa đó?</summary>

`NullPointerException`, vì `get` trả về `null` rồi máy gọi `intValue()` trên đó. Dùng `getOrDefault("coffee", 0)`.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao <code>Long sum = 0L; sum += i;</code> trong vòng lặp lại chậm?</summary>

Mỗi vòng phải mở hộp, cộng, rồi tạo một đối tượng `Long` mới. Đổi thành `long sum` là nhanh hơn nhiều lần.

</details>

<details>
<summary><b>Câu 24:</b> <code>flag ? 0 : missing</code> với <code>missing</code> là <code>Integer</code> đang <code>null</code> thì sao?</summary>

`NullPointerException` khi `flag` là `false`. Một bên `int`, một bên `Integer` thì kiểu chung là `int`, nên `missing` bị mở hộp.

</details>

<details>
<summary><b>Câu 25:</b> <code>Long.valueOf(5).equals(5)</code> ra gì?</summary>

`false`. `5` được đóng thành `Integer`, khác lớp với `Long`. Viết `equals(5L)`.

</details>

<details>
<summary><b>Câu 26:</b> <code>list.remove(1)</code> với <code>List&lt;Integer&gt;</code> xóa gì?</summary>

Phần tử ở vị trí 1. Muốn xóa số 1 thì `list.remove(Integer.valueOf(1))`.

</details>

### Chọn kiểu

<details>
<summary><b>Câu 27:</b> Biến đếm trong vòng lặp nên là <code>int</code> hay <code>Integer</code>?</summary>

`int`. Không thể `null`, không tạo đối tượng, nhanh hơn.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao <code>id</code> của entity thường là <code>Long</code> mà không phải <code>long</code>?</summary>

Đối tượng chưa lưu thì chưa có id, và `null` nói đúng điều đó. Với `long`, giá trị `0` dễ bị nhầm là một id thật.

</details>

<details>
<summary><b>Câu 29:</b> <code>int[]</code> với <code>Integer[]</code> một triệu phần tử khác nhau ra sao?</summary>

`int[]` chỉ chứa số, khoảng 4 MB. `Integer[]` chứa địa chỉ, cộng thêm một triệu đối tượng, tốn gấp khoảng năm lần và đọc chậm hơn.

</details>

<details>
<summary><b>Câu 30:</b> <code>Float</code> và <code>Double</code> có kho dùng lại như <code>Integer</code> không?</summary>

Không. Hai `Double` cùng giá trị luôn là hai đối tượng khác nhau khi đóng hộp, nên `==` giữa chúng cho `false`.

</details>

---

| [« Bài 1: Nhập môn Java](./01-java-basics.md) | [Về đầu trang](#bài-2-kiểu-nguyên-thủy-và-lớp-bọc-primitive--wrapper) | [Bài 3: Số và BigDecimal »](./03-numbers-and-big-decimal.md) |
| :--- | :---: | ---: |
