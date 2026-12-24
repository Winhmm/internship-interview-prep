# Bài 8: So sánh đối tượng (equals và hashCode)

> **Java Core · Collections · Bài 8/17**
>
> Hai đối tượng thế nào thì được coi là **giống nhau**? Câu hỏi nghe đơn giản này quyết định `contains` có tìm thấy không, `HashSet` có loại được phần tử trùng không, `HashMap` có trả đúng giá trị không. Bạn đã gặp `equals` và `hashCode` ở [bài ghi đè phương thức](../oop/04-method-overriding.md#7-ghi-đè-tostring-equals-và-hashcode). Bài này đi tới tận gốc, vì mọi bài về `Set` và `Map` phía sau đều đứng trên nó.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt "cùng một đối tượng" với "cùng nội dung"
- [x] Viết `equals` đúng, từng bước một
- [x] Năm quy tắc của `equals`, và chuyện gì xảy ra khi vi phạm
- [x] `hashCode` là gì, và vì sao luôn phải đi đôi với `equals`
- [x] Va chạm băm là gì, có đáng lo không
- [x] Dùng `record` để khỏi phải tự viết
- [x] Tránh các bẫy: sửa khóa, so khác kiểu, mảng, kế thừa

**Bản đồ bài học:**

```mermaid
mindmap
  root((equals và hashCode))
    Giống nhau
      Cùng đối tượng
      Cùng nội dung
    equals
      Bốn bước viết
      Năm quy tắc
    hashCode
      Số khu
      Hai bước tìm
      Va chạm
    Luôn đi đôi
      Bằng thì cùng mã
      Cùng mã chưa chắc bằng
    Cách viết nhanh
      record
      Objects.hash
    Bẫy
      Sửa khóa
      Khác kiểu
      Mảng
      Kế thừa
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **bãi giữ xe**: `hashCode` cho biết xe nằm ở **khu nào**, `equals` cho biết **đúng xe đó** hay không.
> 2. Khi dạy, đưa ra hai tờ 50 nghìn đồng và hỏi: "hai tờ này có giống nhau không?". Lớp sẽ chia làm hai phe, và cả hai đều đúng: khác tờ giấy, cùng giá trị. Đó là `==` và `equals`.
> 3. Cho chạy [mục 4.4](#44-quên-hashcode-thì-sao) trước khi giảng quy tắc. Thấy `HashSet` chứa hai người y hệt nhau, ai cũng muốn biết vì sao.

> [!NOTE]
> **Kiến thức cần có trước:** [Ghi đè phương thức](../oop/04-method-overriding.md), [tham chiếu](../oop/01-class-and-object.md#49-gán-tham-chiếu-không-tạo-bản-sao), và [Tổng quan Collections](./01-overview.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Hai kiểu giống nhau](#1-hai-kiểu-giống-nhau)
2. [Viết equals](#2-viết-equals)
3. [Năm quy tắc của equals](#3-năm-quy-tắc-của-equals)
4. [hashCode](#4-hashcode)
5. [Viết hashCode cho tốt](#5-viết-hashcode-cho-tốt)
6. [Để máy viết giúp](#6-để-máy-viết-giúp)
7. [Những cái bẫy với collection](#7-những-cái-bẫy-với-collection)
8. [equals và kế thừa](#8-equals-và-kế-thừa)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Ví dụ tổng hợp: gộp khách hàng trùng](#10-ví-dụ-tổng-hợp-gộp-khách-hàng-trùng)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bãi giữ xe của một trung tâm thương mại có 10 khu, đánh số từ 0 tới 9. Quy định: xe có biển số tận cùng bằng số nào thì vào khu đó. Xe `59-X1 234.57` vào **khu 7**.

Bạn quay lại lấy xe. Người giữ xe **không** đi dò cả bãi 2.000 chiếc. Anh nhìn số cuối, đi thẳng tới khu 7, nơi chỉ có khoảng 200 chiếc. Ở đó anh **đọc cả biển số** của từng xe cho tới khi thấy đúng chiếc của bạn.

Hai bước đó có tên trong Java:

- **Số khu** là `hashCode`: tính rất nhanh, giúp bỏ qua phần lớn bãi xe.
- **Đọc cả biển số** là `equals`: chính xác tuyệt đối, dùng để chốt kết quả.

Nhiều xe cùng khu là bình thường. Nhưng nếu hôm gửi xe vào khu 7 mà hôm lấy lại bảo "khu 3", thì dù xe vẫn nằm đó, bạn cũng **không bao giờ tìm thấy**. Đó là điều xảy ra khi viết `equals` mà quên `hashCode`.

![Bãi giữ xe: số cuối biển số chỉ ra khu, rồi trong khu mới đọc cả biển số](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/08-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Cùng đối tượng (identity)** | Đúng là một thứ duy nhất | Chính tờ tiền này, không phải tờ khác |
| **Cùng nội dung (equality)** | Hai thứ có giá trị như nhau | Hai tờ cùng mệnh giá |
| **`equals`** | Phương thức trả lời "có cùng nội dung không?" | Đọc cả biển số để đối chiếu |
| **Mã băm (hash code)** | Một số `int` rút gọn từ nội dung | Số khu trong bãi xe |
| **Ngăn (bucket)** | Nơi chứa các phần tử có mã băm gần nhau | Một khu của bãi xe |
| **Va chạm (collision)** | Hai đối tượng khác nhau mà cùng mã băm | Hai biển số cùng số cuối |
| **Quy tắc (contract)** | Những điều phải giữ khi viết `equals`, `hashCode` | Nội quy bãi xe |
| **Đối tượng giá trị** | Đối tượng mà điều quan trọng là *nội dung* | Số tiền, ngày tháng, tọa độ |
| **Bất biến (immutable)** | Tạo xong không đổi được | Biển số đã dập vào kim loại |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 4, 6.1 | Hiểu vì sao cần cả hai, viết được bằng `record` |
| **Lần hai** | 2.3, 2.4, 3, 5, 6.2, 7, 10 | Tự viết đúng, tránh được các bẫy |
| **Khi ôn phỏng vấn** | 8, 9 | Trả lời câu hỏi về kế thừa và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Hai kiểu giống nhau

### 1.1. == và equals

```java
public class Main {
    public static void main(String[] args) {
        String a = new String("tea");
        String b = new String("tea");
        String c = a;

        System.out.println(a == b);          // hai đối tượng khác nhau
        System.out.println(a.equals(b));     // nhưng cùng nội dung
        System.out.println(a == c);          // hai biến, một đối tượng
    }
}
```

**Kết quả:**

```text
false
true
true
```

![a và c trỏ cùng một đối tượng, b trỏ đối tượng khác có cùng nội dung](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/08-identity-equality.png)

| | `==` | `equals` |
| :--- | :--- | :--- |
| Câu hỏi | Có phải **cùng một đối tượng** không? | Có **cùng nội dung** không? |
| So cái gì | Tham chiếu (địa chỉ) | Do lớp tự quyết định |
| Với kiểu nguyên thủy | So giá trị, dùng được | Không gọi được |
| Đổi được cách so không | Không | Có, bằng cách ghi đè |

### 1.2. Nếu không ghi đè thì sao?

Mọi lớp đều thừa hưởng `equals` từ `Object`, và bản có sẵn chỉ làm đúng một việc: `return this == o`. Lớp bạn tự viết mà không ghi đè thì `equals` **giống hệt** `==`:

```java
import java.util.ArrayList;
import java.util.List;

class Student {
    final String id;

    Student(String id) {
        this.id = id;
    }
}

public class Main {
    public static void main(String[] args) {
        Student a = new Student("SV01");
        Student b = new Student("SV01");
        System.out.println(a.equals(b));

        List<Student> list = new ArrayList<>(List.of(a));
        System.out.println(list.contains(b));
        System.out.println(list.indexOf(b));
    }
}
```

**Kết quả:**

```text
false
false
-1
```

Với con người, hai sinh viên cùng mã `SV01` là một. Với Java thì chưa, vì **chưa ai nói cho Java biết** điều gì làm nên một sinh viên.

### 1.3. Lớp nào đã ghi đè sẵn?

| Đã ghi đè, so theo nội dung | Chưa ghi đè, so theo địa chỉ |
| :--- | :--- |
| `String`, `Integer`, `Double` và các kiểu bọc | Lớp bạn tự viết |
| `LocalDate`, `LocalDateTime` | Mảng: `int[]`, `String[]` |
| `ArrayList`, `HashSet`, `HashMap` | `ArrayDeque`, `PriorityQueue` |
| Mọi `record` | `StringBuilder` |
| `BigDecimal` (có một bẫy, xem [mục 7.3](#73-khi-equals-và-compareto-không-đồng-ý-với-nhau)) | Mọi `enum` (nhưng mỗi hằng chỉ có một đối tượng, nên vẫn đúng) |

---

## 2. Viết equals

### 2.1. Khi nào cần viết?

Hãy hỏi: *hai đối tượng có nội dung như nhau thì có nên coi là một không?*

| Loại lớp | Ví dụ | Có viết không |
| :--- | :--- | :---: |
| **Đối tượng giá trị** | `Money`, `Point`, `PhoneNumber` | Có, so mọi thuộc tính |
| **Đối tượng có mã riêng** | `Student`, `Product`, `Book` | Có, so theo mã |
| **Đối tượng làm việc** | `OrderService`, `Scanner` | Không, để mặc định |

### 2.2. Bốn bước

![Ba câu hỏi của equals theo thứ tự: có phải chính tôi, có cùng loại không, có cùng mã không, mỗi câu có thể dừng ngay](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/08-equals-steps.png)

```java
class Student {
    private final String id;
    private final String name;

    Student(String id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) {                          // 1. cùng một đối tượng: khỏi so tiếp
            return true;
        }
        if (!(o instanceof Student other)) {      // 2. khác loại, hoặc null: chắc chắn không bằng
            return false;
        }
        return id.equals(other.id);               // 3. so những gì làm nên danh tính
    }

    @Override
    public int hashCode() {                       // 4. luôn viết kèm, xem mục 4
        return id.hashCode();
    }
}

public class Main {
    public static void main(String[] args) {
        Student a = new Student("SV01", "An");
        System.out.println(a.equals(new Student("SV01", "Tran An")));
        System.out.println(a.equals(new Student("SV02", "An")));
        System.out.println(a.equals(null));
        System.out.println(a.equals("SV01"));
    }
}
```

**Kết quả:**

```text
true
false
false
false
```

`instanceof` trả về `false` khi `o` là `null`, nên bước 2 bắt được cả hai trường hợp cùng lúc.

Ở bước 3, `name` **không** được so. Một người đổi cách viết tên thì vẫn là sinh viên đó. Chọn thuộc tính nào để so là **quyết định nghiệp vụ**, không phải chuyện cú pháp.

### 2.3. So từng loại thuộc tính

| Kiểu thuộc tính | Cách so |
| :--- | :--- |
| `int`, `long`, `boolean`, `char` | `a == b` |
| `double`, `float` | `Double.compare(a, b) == 0` |
| Đối tượng không bao giờ `null` | `a.equals(b)` |
| Đối tượng có thể `null` | `Objects.equals(a, b)` |
| Mảng | `Arrays.equals(a, b)` |

```java
import java.util.Arrays;
import java.util.Objects;

public class Main {
    public static void main(String[] args) {
        String x = null;
        System.out.println(Objects.equals(x, "a") + " " + Objects.equals(x, null));   // không ném lỗi

        System.out.println(Double.NaN == Double.NaN);
        System.out.println(Double.compare(Double.NaN, Double.NaN) == 0);

        int[] p = {1, 2};
        int[] q = {1, 2};
        System.out.println(p.equals(q) + " " + Arrays.equals(p, q));
    }
}
```

**Kết quả:**

```text
false true
false
true
false true
```

`NaN` ("không phải số", kết quả của `0.0 / 0.0`) là số duy nhất không bằng chính nó khi dùng `==`. Nếu so `double` bằng `==`, một đối tượng chứa `NaN` sẽ không bằng bản sao của chính nó.

### 2.4. Bẫy: viết nhầm kiểu tham số

```java
import java.util.ArrayList;
import java.util.List;

class Point {
    final int x;
    final int y;

    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public boolean equals(Point other) {          // sai: phải là Object
        return x == other.x && y == other.y;
    }
}

public class Main {
    public static void main(String[] args) {
        Point a = new Point(1, 2);
        Point b = new Point(1, 2);
        System.out.println(a.equals(b));

        List<Point> list = new ArrayList<>(List.of(a));
        System.out.println(list.contains(b));
    }
}
```

**Kết quả:**

```text
true
false
```

Gọi trực tiếp thì đúng, đưa vào danh sách thì sai. Vì đây là **nạp chồng** chứ không phải ghi đè: lớp giờ có hai phương thức `equals`, và `contains` gọi bản `equals(Object)` cũ của `Object`. Viết `@Override` thì trình biên dịch báo ngay. Chuyện này đã học ở [bài ghi đè phương thức, mục 3.2](../oop/04-method-overriding.md#32-lỗi-âm-thầm-khi-thiếu-override).

---

## 3. Năm quy tắc của equals

Tài liệu Java yêu cầu mọi `equals` phải giữ năm quy tắc. Chúng đều là lẽ thường của chữ "bằng":

| Quy tắc | Nghĩa là | Nói theo đời thường |
| :--- | :--- | :--- |
| **Phản xạ** | `a.equals(a)` luôn đúng | Tôi giống chính tôi |
| **Đối xứng** | `a.equals(b)` thì `b.equals(a)` | Tôi giống bạn thì bạn giống tôi |
| **Bắc cầu** | `a` bằng `b`, `b` bằng `c` thì `a` bằng `c` | A cao bằng B, B cao bằng C |
| **Nhất quán** | Không ai thay đổi thì hỏi bao nhiêu lần cũng ra một kết quả | Hôm nay giống, mai vẫn giống |
| **Khác `null`** | `a.equals(null)` luôn sai | Không ai giống "không có ai" |

Quy tắc hay bị phạm nhất là **đối xứng**. Ví dụ một lớp muốn "thân thiện" bằng cách chấp nhận so với `String`:

```java
import java.util.List;

class Email {
    final String value;

    Email(String value) {
        this.value = value;
    }

    @Override
    public boolean equals(Object o) {
        if (o instanceof Email e) {
            return value.equalsIgnoreCase(e.value);
        }
        if (o instanceof String s) {                    // cố tỏ ra thân thiện với String
            return value.equalsIgnoreCase(s);
        }
        return false;
    }

    @Override
    public int hashCode() {
        return value.toLowerCase().hashCode();
    }
}

public class Main {
    public static void main(String[] args) {
        Email email = new Email("An@mail.com");
        String text = "an@mail.com";
        System.out.println(email.equals(text));
        System.out.println(text.equals(email));

        System.out.println(List.of(email).contains(text) + " " + List.of(text).contains(email));
    }
}
```

**Kết quả:**

```text
true
false
false true
```

![Email nói mình bằng String, nhưng String không công nhận, kết quả tùy vào ai hỏi ai](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/08-symmetry.png)

`Email` biết về `String`, nhưng `String` không hề biết `Email` là gì. Cùng một câu hỏi, đổi chiều thì đổi câu trả lời, và `contains` cho kết quả **tùy vào cách JDK gọi bên trong**.

**Cách tránh:** chỉ so với **cùng loại** với mình. Muốn so với chuỗi thì để người gọi viết rõ: `email.value.equalsIgnoreCase(text)`.

---

## 4. hashCode

### 4.1. hashCode là gì?

`hashCode()` trả về một số `int` **rút gọn** từ nội dung đối tượng. Nó không phải là mã định danh, không phải địa chỉ, chỉ là **gợi ý để tìm nhanh**: "tìm tôi ở khu này nhé".

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        System.out.println("tea".hashCode());
        System.out.println(new String("tea").hashCode());     // cùng nội dung, cùng mã
        System.out.println("tee".hashCode());                 // khác một chữ, mã khác
        System.out.println(Integer.valueOf(42).hashCode());
        System.out.println(List.of(1, 2).hashCode());
    }
}
```

**Kết quả:**

```text
114704
114704
114708
42
994
```

**Đọc kết quả:** hai chữ `tea` là hai đối tượng khác nhau nhưng nội dung giống nên mã giống: 114704. Chỉ đổi một chữ thành `tee` là mã đổi. `Integer` thì mã là chính con số đó. Danh sách tính mã từ các phần tử bên trong. Bạn không cần nhớ những con số này, chỉ cần nhớ: **nội dung giống thì mã phải giống**.

### 4.2. HashSet tìm bằng hai bước

![Bước 1: hashCode chọn ngăn. Bước 2: equals so với từng phần tử trong ngăn đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/08-two-steps.png)

1. **Tính `hashCode`** để biết phải mở ngăn nào. Các ngăn khác bị bỏ qua hoàn toàn.
2. Trong ngăn đó, so mã băm rồi gọi **`equals`** với từng phần tử có mã giống.

Nhờ bước 1, tìm trong một triệu phần tử cũng chỉ phải so với một vài phần tử. Đó là lý do `HashSet.contains` trung bình là `O(1)`. Chi tiết của các ngăn sẽ học ở [bài 10](./10-hash-set.md) và [bài 14](./14-hash-map.md).

### 4.3. Quy tắc bắt buộc

> [!IMPORTANT]
> **Hai đối tượng `equals` nhau thì PHẢI có cùng `hashCode`.**

Chiều ngược lại thì **không** bắt buộc:

![Bằng nhau thì chắc chắn cùng mã băm, cùng mã băm thì chưa chắc bằng nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/08-contract.png)

| Tình huống | Có được phép không |
| :--- | :--- |
| `equals` nhau, cùng `hashCode` | Đúng quy tắc |
| `equals` nhau, **khác** `hashCode` | **Sai, làm hỏng `HashSet` và `HashMap`** |
| Không `equals`, khác `hashCode` | Lý tưởng |
| Không `equals`, cùng `hashCode` | Được, gọi là va chạm |

### 4.4. Quên hashCode thì sao?

```java
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Student {
    final String id;

    Student(String id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Student s && s.id.equals(id);
    }
    // quên hashCode
}

public class Main {
    public static void main(String[] args) {
        Student a = new Student("SV01");
        Student b = new Student("SV01");
        System.out.println("equals:           " + a.equals(b));

        Set<Student> set = new HashSet<>();
        set.add(a);
        set.add(b);
        System.out.println("set size:         " + set.size());
        System.out.println("set contains:     " + set.contains(new Student("SV01")));

        List<Student> list = new ArrayList<>(set);
        System.out.println("list contains:    " + list.contains(new Student("SV01")));
    }
}
```

**Kết quả:**

```text
equals:           true
set size:         2
set contains:     false
list contains:    true
```

![Hai sinh viên bằng nhau nhưng mã băm khác nhau nên nằm ở hai ngăn, HashSet không bao giờ so chúng với nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/08-missing-hashcode.png)

`hashCode` mặc định cho mỗi đối tượng một số gần như ngẫu nhiên. Hai sinh viên bằng nhau bị đưa vào **hai khu khác nhau**, nên `equals` không bao giờ có cơ hội được gọi.

`ArrayList` thì vẫn đúng, vì nó dò từng phần tử, không cần khu nào cả. Chính vì "lúc đúng lúc sai" mà lỗi này rất khó tìm.

Sửa bằng ba dòng:

```java
@Override
public int hashCode() {
    return id.hashCode();
}
```

### 4.5. Va chạm băm

`int` chỉ có khoảng 4,3 tỉ giá trị, còn số chuỗi có thể có là vô hạn. Vì vậy chắc chắn có những chuỗi khác nhau mà cùng mã:

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        System.out.println("Aa".hashCode() + " " + "BB".hashCode());
        System.out.println("Aa".equals("BB"));

        Set<String> set = new HashSet<>();
        set.add("Aa");
        set.add("BB");
        System.out.println(set.size() + " " + set.contains("Aa") + " " + set.contains("BB"));
    }
}
```

**Kết quả:**

```text
2112 2112
false
2 true true
```

Mã băm giống hệt nhau, `HashSet` vẫn **hoạt động đúng**: hai chuỗi nằm chung một ngăn, và `equals` phân biệt chúng. Va chạm chỉ làm **chậm** đi một chút, không làm **sai**.

---

## 5. Viết hashCode cho tốt

### 5.1. Ba cách viết

```java
import java.util.Objects;

class Address {
    final String street;
    final int number;

    Address(String street, int number) {
        this.street = street;
        this.number = number;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Address a && a.number == number && a.street.equals(street);
    }

    @Override
    public int hashCode() {
        return Objects.hash(street, number);          // liệt kê đúng những gì equals đã so
    }

    int handWritten() {
        int result = 1;
        result = 31 * result + street.hashCode();
        result = 31 * result + number;
        return result;
    }
}

public class Main {
    public static void main(String[] args) {
        Address a = new Address("Le Loi", 5);
        System.out.println(a.hashCode() == new Address("Le Loi", 5).hashCode());
        System.out.println(a.hashCode() == a.handWritten());
    }
}
```

**Kết quả:**

```text
true
true
```

| Cách | Khi nào dùng |
| :--- | :--- |
| `thuocTinh.hashCode()` | Chỉ so một thuộc tính |
| `Objects.hash(a, b, c)` | Nhiều thuộc tính, dùng cách này là đủ |
| Tự nhân với 31 | Khi gọi hàng trăm triệu lần và đã **đo** thấy chậm |

> [!IMPORTANT]
> `hashCode` chỉ được dùng những thuộc tính **có mặt trong `equals`**. Thêm một thuộc tính ngoài vào là hai đối tượng bằng nhau có thể ra hai mã khác nhau, phạm đúng quy tắc ở [mục 4.3](#43-quy-tắc-bắt-buộc).

### 5.2. Vì sao lại nhân với 31?

Nếu chỉ **cộng** mã của các chữ thì `"tea"`, `"eat"`, `"ate"` ra cùng một số. Nhân với 31 trước mỗi lần cộng làm cho **thứ tự** có ý nghĩa. `String` cũng dùng đúng công thức này:

![Tính mã của tea: bắt đầu từ 0, mỗi chữ thì nhân 31 rồi cộng mã của chữ đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/08-thirty-one.png)

```java
public class Main {
    static int sumOnly(String s) {
        int h = 0;
        for (char c : s.toCharArray()) {
            h += c;
        }
        return h;
    }

    static int times31(String s) {
        int h = 0;
        for (char c : s.toCharArray()) {
            h = 31 * h + c;
        }
        return h;
    }

    public static void main(String[] args) {
        for (String s : new String[]{"tea", "eat", "ate"}) {
            System.out.println(s + ": sum " + sumOnly(s) + ", times 31 " + times31(s) + ", Java " + s.hashCode());
        }
    }
}
```

**Kết quả:**

```text
tea: sum 314, times 31 114704, Java 114704
eat: sum 314, times 31 100184, Java 100184
ate: sum 314, times 31 96914, Java 96914
```

31 là số lẻ và là số nguyên tố, trải các mã khá đều trong thực tế. Bộ xử lý cũng tính `31 * h` rất nhanh. Bạn không cần chọn số khác.

### 5.3. hashCode đúng luật nhưng tệ

`return 1;` có hợp lệ không? **Có.** Bằng nhau thì cùng mã, đúng quy tắc. Nhưng nó giống như bãi xe dồn hết 2.000 chiếc vào **một khu**:

![Mã băm tốt rải đều các ngăn, mã băm luôn bằng 1 dồn tất cả vào một ngăn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/08-distribution.png)

Đo thật khi thêm 20.000 phần tử vào `HashSet`:

| `hashCode` | Số lần gọi `equals` | Thời gian |
| :--- | ---: | ---: |
| `return id;` | 0 | Dưới 2 mili giây |
| `return 1;` | Khoảng 200 triệu | Khoảng 1.400 mili giây |

---

## 6. Để máy viết giúp

### 6.1. record

`record` tự có `equals` và `hashCode` so theo **mọi** thành phần. Với đối tượng giá trị, đây là lựa chọn tốt nhất:

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;

record Point(int x, int y) { }

public class Main {
    public static void main(String[] args) {
        System.out.println(new Point(1, 2).equals(new Point(1, 2)));

        Set<Point> visited = new HashSet<>(List.of(new Point(0, 0), new Point(1, 2)));
        System.out.println(visited.contains(new Point(1, 2)));
        System.out.println(visited.add(new Point(0, 0)) + " " + visited.size());
    }
}
```

**Kết quả:**

```text
true
true
false 2
```

Một dòng thay cho khoảng 20 dòng, và không thể quên `hashCode`.

**Khi nào không dùng `record` được?** Khi chỉ muốn so **một phần** thuộc tính (như `Student` so theo mã), khi đối tượng cần thay đổi, hoặc khi có thuộc tính là mảng. Hai trường hợp đầu thì tự viết, hoặc ghi đè `equals` và `hashCode` ngay trong `record`.

### 6.2. record chứa mảng

```java
import java.util.List;

record WithArray(int[] scores) { }

record WithList(List<Integer> scores) { }

public class Main {
    public static void main(String[] args) {
        System.out.println(new WithArray(new int[]{1, 2}).equals(new WithArray(new int[]{1, 2})));
        System.out.println(new WithList(List.of(1, 2)).equals(new WithList(List.of(1, 2))));
    }
}
```

**Kết quả:**

```text
false
true
```

`record` gọi `equals` của từng thành phần, mà mảng thì so theo địa chỉ. Hãy dùng `List` thay cho mảng.

> [!TIP]
> IntelliJ tự sinh được hai phương thức này: bấm **Alt + Insert** rồi chọn **equals() and hashCode()**. Trong dự án Spring, bạn cũng sẽ gặp `@EqualsAndHashCode` của Lombok. Dù ai viết thì bạn vẫn phải tự quyết định **so những thuộc tính nào**.

---

## 7. Những cái bẫy với collection

### 7.1. Sửa đối tượng sau khi bỏ vào HashSet

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

class Car {
    String plate;

    Car(String plate) {
        this.plate = plate;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Car c && Objects.equals(c.plate, plate);
    }

    @Override
    public int hashCode() {
        return Objects.hashCode(plate);
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Car> parking = new HashSet<>();
        Car car = new Car("59-X1 11111");
        parking.add(car);

        car.plate = "59-X1 22222";                 // đổi biển số khi xe đang trong bãi
        System.out.println(parking.contains(car));
        System.out.println(parking.remove(car));
        System.out.println(parking.size());
    }
}
```

**Kết quả:**

```text
false
false
1
```

![Xe được gửi theo biển số cũ, đổi biển số thì người giữ xe tìm ở khu khác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/08-mutated-key.png)

Xe vẫn nằm ở khu cũ, còn bạn thì tìm theo khu mới. Đối tượng **có trong tập hợp** mà không tìm được, cũng không xóa được.

**Quy tắc:** thuộc tính dùng trong `hashCode` phải là `final`. Với khóa của `HashMap` cũng y như vậy. Cần đổi thì **lấy ra trước, sửa, rồi thêm lại**.

### 7.2. Tìm bằng khác kiểu

```java
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<Long, String> users = new HashMap<>();
        users.put(1L, "An");
        System.out.println(users.get(1));            // int 1 thành Integer, không phải Long
        System.out.println(users.get(1L));

        System.out.println(Long.valueOf(1).equals(1));
        System.out.println(List.of("a", "b").contains('a'));
    }
}
```

**Kết quả:**

```text
null
An
false
false
```

`get` và `contains` nhận tham số kiểu `Object`, nên trình biên dịch **không cảnh báo**. `Integer` 1 và `Long` 1 là hai lớp khác nhau, `equals` luôn trả về `false`. Lỗi này rất hay gặp trong dự án Spring, khi mã trong database là `Long` mà lại tìm bằng `int`.

### 7.3. Khi equals và compareTo không đồng ý với nhau

`HashSet` dùng `equals` và `hashCode`. `TreeSet` thì **không**: nó dùng `compareTo` và coi kết quả 0 là trùng. Thường hai bên giống nhau, nhưng có một ngoại lệ nổi tiếng:

```java
import java.math.BigDecimal;
import java.util.HashSet;
import java.util.List;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        BigDecimal a = new BigDecimal("2.0");
        BigDecimal b = new BigDecimal("2.00");
        System.out.println(a.equals(b) + " " + a.compareTo(b));
        System.out.println(new HashSet<>(List.of(a, b)).size());
        System.out.println(new TreeSet<>(List.of(a, b)).size());
    }
}
```

**Kết quả:**

```text
false 0
2
1
```

`BigDecimal.equals` so cả **số chữ số sau dấu phẩy**, nên `2.0` khác `2.00`. So hai số tiền thì hãy dùng `compareTo(...) == 0`.

---

## 8. equals và kế thừa

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Vấn đề

Lớp con thêm thuộc tính mới và muốn so cả thuộc tính đó:

```java
class Point {
    final int x;
    final int y;

    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Point p && p.x == x && p.y == y;
    }

    @Override
    public int hashCode() {
        return 31 * x + y;
    }
}

class ColorPoint extends Point {
    final String color;

    ColorPoint(int x, int y, String color) {
        super(x, y);
        this.color = color;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof ColorPoint c && super.equals(c) && c.color.equals(color);
    }
}

public class Main {
    public static void main(String[] args) {
        Point p = new Point(1, 2);
        ColorPoint red = new ColorPoint(1, 2, "red");
        System.out.println(p.equals(red));
        System.out.println(red.equals(p));
    }
}
```

**Kết quả:**

```text
true
false
```

![Điểm thường nói mình bằng điểm đỏ, điểm đỏ thì không đồng ý, phạm quy tắc đối xứng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/08-inheritance.png)

Phạm quy tắc đối xứng. Và không có cách nào sửa trọn vẹn: hễ một lớp con **thêm thuộc tính vào phép so**, thì với `instanceof` ta luôn mất tính đối xứng hoặc bắc cầu.

### 8.2. Ba lối ra

| Cách | Được gì | Mất gì |
| :--- | :--- | :--- |
| Khai báo lớp là `final`, hoặc dùng `record` | Không ai kế thừa được, hết vấn đề | Không mở rộng bằng kế thừa |
| Dùng `getClass() != o.getClass()` thay cho `instanceof` | Luôn đối xứng | Lớp con không bao giờ bằng lớp cha, kể cả khi không thêm gì |
| Dùng **composition**: `ColorPoint` *có một* `Point` | Giữ được mọi quy tắc | Phải viết thêm vài dòng |

Cách thứ ba thường tốt nhất, và lại một lần nữa trùng với lời khuyên ở [bài kế thừa, mục 11](../oop/03-inheritance.md#11-khi-nào-không-nên-dùng-kế-thừa):

```java
record Point(int x, int y) { }

record ColorPoint(Point point, String color) { }

public class Main {
    public static void main(String[] args) {
        ColorPoint a = new ColorPoint(new Point(1, 2), "red");
        ColorPoint b = new ColorPoint(new Point(1, 2), "red");
        System.out.println(a.equals(b));
        System.out.println(a.point().equals(new Point(1, 2)));    // muốn so vị trí thì nói rõ
    }
}
```

**Kết quả:**

```text
true
true
```

### 8.3. getClass hay instanceof?

Đây là câu hỏi phỏng vấn quen thuộc:

| | `instanceof` | `getClass()` |
| :--- | :--- | :--- |
| Lớp con có thể bằng lớp cha | Có | Không |
| Bắt được `null` | Có sẵn | Phải kiểm tra riêng |
| Hợp với | Lớp `final`, `record`, hoặc lớp con không đổi cách so | Lớp có thể bị kế thừa và lớp con thêm thuộc tính vào phép so |

Với thực thể của Hibernate thì cần cẩn thận hơn nữa: Hibernate có thể tạo **lớp con** tự động để tải dữ liệu trễ, nên `getClass()` so trực tiếp sẽ cho kết quả sai. Bạn sẽ gặp lại chuyện này khi học Spring Data JPA.

---

## 9. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 9.1. String và StringBuilder

```java
public class Main {
    public static void main(String[] args) {
        String a = "tea";
        String b = "te" + "a";
        String c = new String("tea");
        StringBuilder d = new StringBuilder("tea");

        System.out.println(a == b);
        System.out.println(a == c);
        System.out.println(a.equals(d));
        System.out.println(a.contentEquals(d));
    }
}
```

**Kết quả:**

```text
true
false
false
true
```

`"te" + "a"` được ghép ngay lúc biên dịch nên cùng một đối tượng trong String Pool. `new` luôn tạo đối tượng mới. `String` không bao giờ `equals` một `StringBuilder`, muốn so nội dung thì dùng `contentEquals`.

### 9.2. Tập hợp chứa mảng và danh sách

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<int[]> arrays = new HashSet<>();
        arrays.add(new int[]{1, 2});
        arrays.add(new int[]{1, 2});

        Set<List<Integer>> lists = new HashSet<>();
        lists.add(List.of(1, 2));
        lists.add(List.of(1, 2));
        lists.add(List.of(2, 1));

        System.out.println(arrays.size() + " " + lists.size());
    }
}
```

**Kết quả:**

```text
2 2
```

Hai mảng so theo địa chỉ nên là hai phần tử. `List` so theo nội dung và **thứ tự**, nên `[1, 2]` trùng nhau, `[2, 1]` là phần tử khác.

### 9.3. Cùng mã băm thì sao?

```java
import java.util.HashMap;
import java.util.Map;

class Key {
    final String name;

    Key(String name) {
        this.name = name;
    }

    @Override
    public int hashCode() {
        return name.hashCode();
    }
    // có hashCode, không có equals
}

public class Main {
    public static void main(String[] args) {
        Map<Key, Integer> map = new HashMap<>();
        map.put(new Key("A"), 1);
        map.put(new Key("A"), 2);
        System.out.println(map.size() + " " + map.get(new Key("A")));
    }
}
```

**Kết quả:**

```text
2 null
```

Có `hashCode` thì tìm đúng ngăn, nhưng thiếu `equals` thì không ai trong ngăn được nhận là "chính nó". Thiếu **một trong hai** đều hỏng.

---

## 10. Ví dụ tổng hợp: gộp khách hàng trùng

**Yêu cầu:** hai chi nhánh gửi danh sách khách về. Hãy gộp lại và loại người trùng.

- Hai người là một khi có **cùng số điện thoại**, dù tên ghi khác nhau.
- Số điện thoại được gõ lung tung: `090 123 4567`, `090-123-4567`, `+84901234567` là **cùng một số**.
- Giữ thông tin gặp đầu tiên, và báo cáo những người bị trùng.
- Tính xem khách nào mua ở cả hai chi nhánh.

**Ý tưởng:** chuẩn hóa số điện thoại **ngay lúc tạo đối tượng**. Khi đó `equals` và `hashCode` tự sinh của `record` là đủ dùng, không phải xử lý định dạng ở từng nơi so sánh.

```java
import java.util.ArrayList;
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

record PhoneNumber(String digits) {
    PhoneNumber {                                           // chạy trước khi gán thuộc tính
        digits = digits.replaceAll("[^0-9]", "");           // chỉ giữ chữ số
        if (digits.startsWith("84")) {
            digits = "0" + digits.substring(2);             // +84 thành 0
        }
        if (digits.length() != 10) {
            throw new IllegalArgumentException("Invalid phone number");
        }
    }
}

final class Customer {                                      // final: không ai kế thừa làm hỏng equals
    private final String name;
    private final PhoneNumber phone;

    Customer(String name, String phone) {
        this.name = name;
        this.phone = new PhoneNumber(phone);
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Customer c && c.phone.equals(phone);     // chỉ so số điện thoại
    }

    @Override
    public int hashCode() {
        return phone.hashCode();                                     // đúng thuộc tính equals đã so
    }

    @Override
    public String toString() {
        return name + "(" + phone.digits() + ")";
    }
}

public class Main {
    public static void main(String[] args) {
        List<Customer> branch1 = List.of(
                new Customer("Lan", "090 123 4567"),
                new Customer("Minh", "0912-345-678"));
        List<Customer> branch2 = List.of(
                new Customer("Nguyen Thi Lan", "+84 901 234 567"),
                new Customer("Hoa", "0933.222.111"),
                new Customer("Minh", "0977 000 111"));

        Set<Customer> merged = new LinkedHashSet<>();
        List<Customer> duplicates = new ArrayList<>();
        for (List<Customer> branch : List.of(branch1, branch2)) {
            for (Customer c : branch) {
                if (!merged.add(c)) {                       // false: đã có người bằng c
                    duplicates.add(c);
                }
            }
        }
        System.out.println("merged:     " + merged);
        System.out.println("duplicates: " + duplicates);

        Set<Customer> both = new HashSet<>(branch1);
        both.retainAll(new HashSet<>(branch2));
        System.out.println("in both:    " + both);

        try {
            new Customer("Wrong", "12345");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
merged:     [Lan(0901234567), Minh(0912345678), Hoa(0933222111), Minh(0977000111)]
duplicates: [Nguyen Thi Lan(0901234567)]
in both:    [Lan(0901234567)]
Invalid phone number
```

**Nhìn lại:**

- `Lan` và `Nguyen Thi Lan` được nhận ra là một người, dù tên khác và số điện thoại gõ khác kiểu.
- Hai người cùng tên `Minh` **không** bị gộp nhầm, vì số khác nhau.
- Mỗi lớp lo đúng một việc: `PhoneNumber` lo định dạng, `Customer` lo "ai là ai", `Set` lo việc loại trùng.
- Việc loại trùng chỉ là một dòng `merged.add(c)`. Toàn bộ sức mạnh nằm ở `equals` và `hashCode` viết đúng.

**Tự thử thêm:** khi trùng thì giữ cái tên **dài hơn**. Gợi ý: `Set` không cho lấy phần tử ra để sửa, bạn sẽ cần `Map<PhoneNumber, Customer>`.

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | So chuỗi, so đối tượng bằng `==` | Lúc đúng lúc sai. Dùng `equals` |
| 2 | Ghi đè `equals` mà quên `hashCode` | `HashSet` chứa phần tử trùng, `HashMap` không tìm thấy khóa |
| 3 | Viết `equals(Student s)` thay vì `equals(Object o)` | Là nạp chồng, collection không dùng tới. Luôn ghi `@Override` |
| 4 | `hashCode` dùng thuộc tính không có trong `equals` | Phạm quy tắc, tìm không thấy |
| 5 | Sửa thuộc tính khi đối tượng đang ở trong `HashSet` | Không tìm, không xóa được. Dùng thuộc tính `final` |
| 6 | `a.equals(b)` khi `a` có thể `null` | `NullPointerException`. Dùng `Objects.equals(a, b)` |
| 7 | `map.get(1)` trên `Map<Long, ...>` | Luôn `null`. Viết `1L` |
| 8 | So hai mảng bằng `equals` | So địa chỉ. Dùng `Arrays.equals` |
| 9 | So tiền bằng `BigDecimal.equals` | `2.0` khác `2.00`. Dùng `compareTo` |
| 10 | Dùng `hashCode` để kết luận hai đối tượng bằng nhau | Có thể va chạm. Phải dùng `equals` |
| 11 | Dùng `hashCode` làm mã định danh, lưu vào database | Không duy nhất, và có thể đổi giữa các lần chạy |
| 12 | Đưa số ngẫu nhiên hoặc thời gian vào `hashCode` | Mỗi lần gọi ra một số, không bao giờ tìm lại được |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - `==` hỏi **cùng một đối tượng** không. `equals` hỏi **cùng nội dung** không.
> - Không ghi đè thì `equals` chỉ là `==`.
> - Viết `equals`: kiểm tra `this == o`, `instanceof`, rồi so các thuộc tính làm nên danh tính. Luôn có `@Override` và tham số `Object`.
> - Năm quy tắc: phản xạ, đối xứng, bắc cầu, nhất quán, khác `null`.
> - `hashCode` chọn **ngăn**, `equals` chốt **đúng phần tử**.
> - **Bằng nhau thì phải cùng `hashCode`.** Cùng `hashCode` thì chưa chắc bằng nhau.
> - Va chạm không làm sai, chỉ làm chậm.
> - `hashCode` dùng **đúng những thuộc tính** của `equals`, và chúng nên là `final`.
> - Đối tượng giá trị thì dùng **`record`**: có sẵn cả hai.
> - `TreeSet`, `TreeMap` không dùng `equals`, chúng dùng `compareTo`.

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Lớp nào sẽ mất phần tử?

Ba lớp dưới đây cùng chứa một số `x`, nhưng viết `equals` và `hashCode` khác nhau. Đoán hai dòng kết quả.

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

class A {
    int x = 1;
}

class B {
    int x = 1;

    @Override
    public boolean equals(Object o) {
        return o instanceof B other && x == other.x;
    }
}

record C(int x) {
}

public class Main {
    public static void main(String[] args) {
        Set<Object> a = new HashSet<>();
        a.add(new A());
        a.add(new A());

        Set<Object> c = new HashSet<>();
        c.add(new C(1));
        c.add(new C(1));

        System.out.println(a.size() + " " + c.size());
        System.out.println(new B().equals(new B()));
    }
}
```

Câu hỏi thêm: nếu làm tương tự với lớp `B` thì tập hợp có mấy phần tử? Vì sao không dám chắc?

<details>
<summary><b>Gợi ý</b></summary>

`A` không ghi đè gì, `C` là `record` nên có đủ cả hai. `B` chỉ có `equals`, còn mã băm vẫn lấy theo danh tính của từng đối tượng.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
2 1
true
```

Với `B`, tập hợp **gần như chắc chắn** có 2 phần tử, dù `equals` nói hai đối tượng bằng nhau. Hai mã băm khác nhau đưa chúng vào hai ngăn khác nhau, nên `equals` không bao giờ được hỏi. Không dám chắc vì mã băm mặc định không cố định, có thể tình cờ trùng. Lỗi lúc bị lúc không là loại lỗi khó tìm nhất.

</details>

### 13.2. Vừa: Số điện thoại

Người dùng gõ cùng một số theo nhiều kiểu: `0901 234 567`, `0901-234-567`, `0901234567`. Viết lớp `PhoneNumber` sao cho cả ba được coi là một, và dùng được trong `HashSet`.

**Kết quả cần in ra:**

```text
1 [0901234567]
```

<details>
<summary><b>Gợi ý</b></summary>

Đừng cố viết `equals` thông minh. Hãy **chuẩn hóa ngay trong constructor**: bỏ mọi ký tự không phải chữ số, rồi lưu một dạng duy nhất. Khi đó `equals` và `hashCode` chỉ cần so chuỗi đã chuẩn hóa.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashSet;
import java.util.Set;

class PhoneNumber {
    private final String digits;

    PhoneNumber(String text) {
        this.digits = text.replaceAll("\\D", "");     // \\D là mọi ký tự không phải chữ số
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof PhoneNumber other && digits.equals(other.digits);
    }

    @Override
    public int hashCode() {
        return digits.hashCode();
    }

    @Override
    public String toString() {
        return digits;
    }
}

public class Main {
    public static void main(String[] args) {
        Set<PhoneNumber> numbers = new HashSet<>();
        numbers.add(new PhoneNumber("0901 234 567"));
        numbers.add(new PhoneNumber("0901-234-567"));
        numbers.add(new PhoneNumber("0901234567"));
        System.out.println(numbers.size() + " " + numbers);
    }
}
```

Nếu `equals` tự bỏ dấu cách mà `hashCode` vẫn băm chuỗi gốc thì luật bị phá: hai đối tượng bằng nhau nhưng khác mã băm. Chuẩn hóa từ đầu thì không thể quên.

</details>

### 13.3. Khó: Tìm ba lỗi

Lớp dưới đây có **ba** lỗi liên quan tới `equals` và `hashCode`. Tìm ra, giải thích hậu quả của từng lỗi, rồi viết lại.

```java
class Point {
    int x;
    int y;

    Point(int x, int y) { this.x = x; this.y = y; }

    public boolean equals(Point other) {
        return x == other.x && y == other.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y, System.nanoTime());
    }
}
```

**Kết quả cần in ra** sau khi sửa, với ba câu: hai điểm giống nhau có bằng nhau không, so với `null` thì sao, `HashSet` có tìm thấy không:

```text
true
false
true
```

<details>
<summary><b>Gợi ý</b></summary>

Kiểu tham số của `equals` là gì? Hỏi mã băm của cùng một đối tượng hai lần có ra giống nhau không? Điều gì xảy ra khi đổi `x` sau khi đã bỏ vào `HashSet`?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **`equals(Point other)` là nạp chồng**, không phải ghi đè. `HashSet` gọi `equals(Object)` nên vẫn dùng bản mặc định. Viết `@Override` là trình biên dịch báo ngay.
2. **`hashCode` dùng `System.nanoTime()`**, mỗi lần gọi ra một số khác. Bỏ vào ngăn này, tìm ở ngăn khác.
3. **`x`, `y` sửa được.** Đổi `x` sau khi bỏ vào `HashSet` là đối tượng thất lạc trong ngăn cũ.

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

class Point {
    private final int x;
    private final int y;

    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Point other && x == other.x && y == other.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y);
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Point> points = new HashSet<>();
        points.add(new Point(1, 2));
        System.out.println(new Point(1, 2).equals(new Point(1, 2)));
        System.out.println(new Point(1, 2).equals(null));
        System.out.println(points.contains(new Point(1, 2)));
    }
}
```

Hoặc gọn nhất: `record Point(int x, int y) { }`, cả ba lỗi đều không còn chỗ để xảy ra.

</details>

---

## 14. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> <code>==</code> và <code>equals</code> khác nhau thế nào với đối tượng?</summary>

`==` so tham chiếu: có phải cùng một đối tượng không. `equals` so nội dung theo cách lớp đó quy định.

</details>

<details>
<summary><b>Câu 2:</b> Lớp không ghi đè <code>equals</code> thì <code>a.equals(b)</code> cho kết quả gì?</summary>

Giống hệt `a == b`, vì bản trong `Object` chỉ so tham chiếu.

</details>

<details>
<summary><b>Câu 3:</b> Kể vài lớp có sẵn đã ghi đè <code>equals</code>, và vài thứ chưa.</summary>

Đã ghi đè: `String`, `Integer`, `LocalDate`, `ArrayList`, mọi `record`. Chưa: mảng, `StringBuilder`, `ArrayDeque`.

</details>

<details>
<summary><b>Câu 4:</b> Lớp nào nên ghi đè <code>equals</code>, lớp nào không?</summary>

Nên: đối tượng giá trị như tiền, tọa độ, và đối tượng có mã riêng như sinh viên. Không cần: các lớp làm việc như service.

</details>

### Viết equals

<details>
<summary><b>Câu 5:</b> Các bước viết <code>equals</code> là gì?</summary>

Kiểm tra `this == o`, kiểm tra kiểu bằng `instanceof` (bắt luôn `null`), so các thuộc tính quan trọng, và viết kèm `hashCode`.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao tham số phải là <code>Object</code>?</summary>

Để ghi đè đúng `equals(Object)` của lớp `Object`. Viết kiểu khác thì thành nạp chồng, và các collection sẽ không gọi tới.

</details>

<details>
<summary><b>Câu 7:</b> <code>Objects.equals(a, b)</code> hơn <code>a.equals(b)</code> ở điểm nào?</summary>

Không ném `NullPointerException` khi `a` là `null`. Cả hai cùng `null` thì trả về `true`.

</details>

<details>
<summary><b>Câu 8:</b> So hai thuộc tính <code>double</code> trong <code>equals</code> nên viết thế nào?</summary>

`Double.compare(a, b) == 0`, để xử lý đúng `NaN`. Dùng `==` thì `NaN == NaN` ra `false`, nên một đối tượng có thể không bằng chính nó, trái với quy tắc của `equals`.

</details>

<details>
<summary><b>Câu 9:</b> Kể năm quy tắc của <code>equals</code>.</summary>

Phản xạ, đối xứng, bắc cầu, nhất quán, và `a.equals(null)` luôn là `false`.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao <code>Email.equals</code> không nên chấp nhận so với <code>String</code>?</summary>

Vì `String.equals` không biết `Email`, nên `email.equals(s)` đúng mà `s.equals(email)` sai, phạm quy tắc đối xứng.

</details>

### hashCode

<details>
<summary><b>Câu 11:</b> <code>hashCode</code> dùng để làm gì?</summary>

Để các collection dùng bảng băm biết phải tìm trong ngăn nào, bỏ qua phần lớn dữ liệu. Nó không phải mã định danh.

</details>

<details>
<summary><b>Câu 12:</b> Quy tắc giữa <code>equals</code> và <code>hashCode</code> là gì?</summary>

Hai đối tượng `equals` nhau phải có cùng `hashCode`. Chiều ngược lại không bắt buộc.

</details>

<details>
<summary><b>Câu 13:</b> Hai đối tượng cùng <code>hashCode</code> thì có chắc bằng nhau không?</summary>

Không. Đó có thể là va chạm, ví dụ `"Aa"` và `"BB"`. Chiều ngược lại thì chắc: đã bằng nhau theo `equals` thì phải cùng `hashCode`.

</details>

<details>
<summary><b>Câu 14:</b> Ghi đè <code>equals</code> mà quên <code>hashCode</code> thì <code>HashSet</code> hoạt động thế nào?</summary>

Hai đối tượng bằng nhau thường rơi vào hai ngăn khác nhau, nên cả hai cùng được thêm vào, và `contains` không tìm thấy.

</details>

<details>
<summary><b>Câu 15:</b> Trong tình huống trên, vì sao <code>ArrayList.contains</code> vẫn đúng?</summary>

Vì `ArrayList` dò từng phần tử bằng `equals`, không dùng `hashCode`.

</details>

<details>
<summary><b>Câu 16:</b> Có <code>hashCode</code> mà quên <code>equals</code> thì sao?</summary>

Tìm đúng ngăn nhưng `equals` mặc định chỉ so tham chiếu, nên vẫn coi là khác nhau. Thiếu một trong hai đều hỏng.

</details>

<details>
<summary><b>Câu 17:</b> <code>HashSet</code> tìm một phần tử qua mấy bước?</summary>

Hai bước: dùng `hashCode` để chọn ngăn, rồi dùng `equals` so với các phần tử có cùng mã băm trong ngăn đó.

</details>

<details>
<summary><b>Câu 18:</b> Va chạm băm có làm <code>HashSet</code> cho kết quả sai không?</summary>

Không, chỉ làm chậm đi, vì phải gọi `equals` nhiều hơn. Kết quả chỉ sai khi `equals` và `hashCode` không khớp nhau, không phải vì va chạm.

</details>

### Viết hashCode

<details>
<summary><b>Câu 19:</b> Viết <code>hashCode</code> cho lớp so theo <code>street</code> và <code>number</code>.</summary>

`return Objects.hash(street, number);` Phải dùng đúng những thuộc tính đã so trong `equals`, không hơn không kém. IntelliJ sinh được cả cặp, còn `record` thì có sẵn.

</details>

<details>
<summary><b>Câu 20:</b> Nên dùng những thuộc tính nào trong <code>hashCode</code>?</summary>

Những thuộc tính có mặt trong `equals`, không thêm thuộc tính nào khác.

</details>

<details>
<summary><b>Câu 21:</b> <code>return 1;</code> có phải <code>hashCode</code> hợp lệ không?</summary>

Hợp lệ về quy tắc nhưng rất tệ: mọi phần tử vào chung một ngăn, `HashSet` mất hết tốc độ.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao công thức nhân với 31 thay vì chỉ cộng?</summary>

Để thứ tự có ý nghĩa. Nếu chỉ cộng thì `tea`, `eat`, `ate` ra cùng một mã.

</details>

### Bẫy

<details>
<summary><b>Câu 23:</b> Vì sao thuộc tính dùng trong <code>hashCode</code> nên là <code>final</code>?</summary>

Vì nếu đổi khi đối tượng đang nằm trong `HashSet` hay làm khóa của `HashMap`, mã băm mới chỉ sang ngăn khác, không tìm và không xóa được nữa.

</details>

<details>
<summary><b>Câu 24:</b> <code>Map&lt;Long, User&gt; m</code>; <code>m.get(1)</code> trả về gì?</summary>

`null`, vì `1` thành `Integer`, mà `Integer` không bao giờ bằng `Long`. Phải viết `m.get(1L)`.

</details>

<details>
<summary><b>Câu 25:</b> <code>new BigDecimal("2.0").equals(new BigDecimal("2.00"))</code> ra gì? So tiền nên dùng gì?</summary>

`false`, vì `equals` so cả số chữ số sau dấu phẩy. Dùng `compareTo(...) == 0`.

</details>

<details>
<summary><b>Câu 26:</b> <code>TreeSet</code> xác định phần tử trùng bằng cách nào?</summary>

Bằng `compareTo` hoặc `Comparator`: kết quả 0 là trùng. Nó không gọi `equals` hay `hashCode`.

</details>

<details>
<summary><b>Câu 27:</b> <code>record</code> có thành phần là mảng thì <code>equals</code> có đúng không?</summary>

Không như mong đợi, vì mảng so theo địa chỉ. Nên dùng `List`, hoặc tự ghi đè với `Arrays.equals` và `Arrays.hashCode`.

</details>

### Nâng cao

<details>
<summary><b>Câu 28:</b> <code>record</code> giúp gì trong việc này?</summary>

Tự sinh `equals` và `hashCode` theo mọi thành phần, và các thành phần là `final`, nên hợp nhất cho đối tượng giá trị.

</details>

<details>
<summary><b>Câu 29:</b> Dùng <code>getClass()</code> hay <code>instanceof</code> trong <code>equals</code>?</summary>

`instanceof` cho lớp `final`, `record`, hoặc khi lớp con không đổi cách so. `getClass()` khi lớp có thể bị kế thừa và lớp con thêm thuộc tính vào phép so.

</details>

<details>
<summary><b>Câu 30:</b> Lớp con thêm thuộc tính vào phép so thì gặp vấn đề gì? Cách giải quyết tốt nhất?</summary>

Mất tính đối xứng hoặc bắc cầu. Nên dùng composition: lớp mới chứa đối tượng cũ thay vì kế thừa.

</details>

---

| [« Bài 7: Hàng đợi ưu tiên (PriorityQueue)](./07-priority-queue.md) | [Về đầu trang](#bài-8-so-sánh-đối-tượng-equals-và-hashcode) | [Bài 9: Tập hợp (Set) »](./09-set.md) |
| :--- | :---: | ---: |
