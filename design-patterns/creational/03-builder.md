# Bài 3: Builder, tạo đối tượng qua từng bước có tên

> **Design Patterns · Nhóm khởi tạo (Creational) · Bài 3/3**
>
> `new MilkTea("oolong", 700, 50, 0, true, false, true)`. Số `50` là đường hay đá? `true` thứ hai là gì? Không ai đọc được, kể cả người viết ra nó tuần trước. **Builder** cho bạn tạo đối tượng bằng những bước **có tên**, bỏ qua cái không cần, và chỉ nhận được đối tượng khi mọi thứ đã **hợp lệ**. Đây là pattern bạn sẽ dùng nhiều nhất trong nhóm này.

**Sau bài này bạn sẽ nắm được:**

- [x] Thấy được hai cái bẫy của constructor nhiều tham số và của setter
- [x] Viết được Builder từ đầu, hiểu vì sao phương thức nào cũng `return this`
- [x] Biết kiểm tra hợp lệ ở đâu, và vì sao phải chép danh sách trong `build()`
- [x] Viết `toBuilder()` để tạo bản sửa đổi
- [x] Biết khi nào `record` hoặc constructor thường là đủ

**Bản đồ bài học:**

```mermaid
mindmap
  root((Builder))
    Vấn đề
      Constructor dài
      Setter nửa vời
    Cách viết
      return this
      build
      Kiểm tra hợp lệ
    Cẩn thận
      Chép danh sách
      Dùng lại builder
    Mở rộng
      toBuilder
      Director
    Trong thực tế
      HttpRequest
      Lombok
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Che phần khai báo constructor, chỉ nhìn dòng `new MilkTea(...)` rồi thử đoán từng tham số. Đoán không ra là đã hiểu vì sao cần Builder.
> 2. Khi dạy, cho lớp gọi món trà sữa thật. "Oolong, size L, ít đường, thêm trân châu". Không ai gọi món kiểu "oolong, 700, 30, 100, có, không".
> 3. Tự gõ lại Builder một lần từ trang trắng. Sau đó hãy để IDE hoặc Lombok sinh giúp.

> [!NOTE]
> **Kiến thức cần có trước:** [Đóng gói](../../java-core/oop/02-encapsulation.md), [Lớp lồng nhau](../../java-core/oop/10-nested-classes.md), [`static` và `final`](../../java-core/basics/07-static-and-final.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ có phần kết quả đều đã được biên dịch và chạy thật bằng JDK 21, ví dụ có Spring thì chạy với Spring Framework 7 (muốn tự chạy thì dán vào một project Spring Boot).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bài toán: hai cách cũ đều có bẫy](#1-bài-toán-hai-cách-cũ-đều-có-bẫy)
2. [Viết Builder từng bước](#2-viết-builder-từng-bước)
3. [Cấu trúc và cách chạy](#3-cấu-trúc-và-cách-chạy)
4. [Những chỗ dễ sai](#4-những-chỗ-dễ-sai)
5. [Biến thể](#5-biến-thể)
6. [Builder có sẵn trong Java và Spring](#6-builder-có-sẵn-trong-java-và-spring)
7. [Khi nào dùng, khi nào không?](#7-khi-nào-dùng-khi-nào-không)
8. [Ví dụ tổng hợp: dựng câu SQL](#8-ví-dụ-tổng-hợp-dựng-câu-sql)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán trà sữa có một tờ phiếu gọi món:

- Loại trà: *bắt buộc chọn*
- Size: mặc định M
- Đường: mặc định 100%
- Đá: mặc định 100%
- Topping: muốn bao nhiêu cũng được

Bạn chỉ đánh dấu vào ô mình quan tâm. Không ghi gì thì quán làm theo mặc định. Bạn có thể sửa thoải mái trên tờ phiếu. Chỉ khi bạn **đưa phiếu cho quầy**, nhân viên mới nhìn lại một lượt ("bạn chưa chọn loại trà"), rồi mới pha. Ly trà đã pha xong thì không đổi được nữa.

![Phiếu gọi món có từng ô, đưa cho quầy kiểm tra rồi mới ra ly trà sữa hoàn chỉnh](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/builder-story.png)

- Tờ phiếu là **builder**: sửa được, có thể còn thiếu.
- Lúc đưa phiếu cho quầy là **`build()`**: kiểm tra rồi mới làm.
- Ly trà là **đối tượng thật**: hoàn chỉnh, không đổi nữa.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Builder** | Đối tượng tạm, gom dần các lựa chọn | Tờ phiếu gọi món |
| **`build()`** | Kiểm tra rồi tạo ra đối tượng thật | Đưa phiếu cho quầy |
| **Tham số tùy chọn** | Có thể không đưa, đã có giá trị mặc định | Ô không đánh dấu |
| **Fluent (gọi nối)** | Viết `a.b().c().d()` liền một mạch | Nói một hơi: "size L, ít đường, thêm trân châu" |
| **Telescoping constructor** | Nhiều constructor, cái sau dài hơn cái trước một tham số | Kính viễn vọng kéo dài ra từng khúc |
| **Bất biến (immutable)** | Tạo xong thì không đổi được | Ly trà đã pha |
| **Sao chép phòng vệ** | Chép danh sách ra bản riêng để người ngoài không sửa được | Photo tờ phiếu, giữ lại một bản |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết được Builder và giải thích từng dòng |
| **Lần hai** | 4, 6, 7 | Viết Builder an toàn, biết khi nào không cần |
| **Khi ôn phỏng vấn** | 5, 8 | Dùng được toBuilder, Director, builder có sẵn trong Java |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bài toán: hai cách cũ đều có bẫy

### 1.1. Constructor dài dần ra

Lúc đầu chỉ có loại trà và size. Rồi thêm đường, đá, topping. Để không phải truyền hết mọi thứ, người ta viết nhiều constructor nối nhau:

```java
class MilkTea {
    private final String tea;
    private final int size;
    private final int sugar;
    private final int ice;
    private final boolean pearl;

    MilkTea(String tea) {
        this(tea, 500);
    }

    MilkTea(String tea, int size) {
        this(tea, size, 100);
    }

    MilkTea(String tea, int size, int sugar) {
        this(tea, size, sugar, 100);
    }

    MilkTea(String tea, int size, int sugar, int ice) {
        this(tea, size, sugar, ice, false);
    }

    MilkTea(String tea, int size, int sugar, int ice, boolean pearl) {
        this.tea = tea;
        this.size = size;
        this.sugar = sugar;
        this.ice = ice;
        this.pearl = pearl;
    }

    @Override
    public String toString() {
        return tea + " " + size + "ml, sugar " + sugar + "%, ice " + ice + "%" + (pearl ? ", pearl" : "");
    }
}

public class Main {
    public static void main(String[] args) {
        // Khách dặn: 30% đường, KHÔNG đá
        MilkTea tea = new MilkTea("oolong", 700, 0, 30, true);
        System.out.println(tea);
    }
}
```

**Kết quả:**

```text
oolong 700ml, sugar 0%, ice 30%, pearl
```

Có thấy lỗi không? Người viết **đảo nhầm** đường và đá. Cả hai đều là `int`, nên trình biên dịch im lặng, chương trình chạy bình thường, và khách nhận ly trà không đường nhiều đá.

Ba nỗi đau:

- Đọc `700, 0, 30, true` không hiểu gì.
- Nhầm thứ tự hai tham số cùng kiểu, không ai báo.
- Muốn chỉ thêm trân châu thì vẫn phải ghi đủ size, đường, đá.

### 1.2. Dùng setter thì đọc được, nhưng…

```java
class MilkTea {
    private String tea;
    private int size = 500;
    private int sugar = 100;

    void setTea(String tea) {
        this.tea = tea;
    }

    void setSize(int size) {
        this.size = size;
    }

    void setSugar(int sugar) {
        this.sugar = sugar;
    }

    String label() {
        return tea.toUpperCase() + " " + size + "ml, sugar " + sugar + "%";
    }
}

public class Main {
    public static void main(String[] args) {
        MilkTea tea = new MilkTea();
        tea.setSugar(30);
        tea.setSize(700);
        // quên setTea, không ai nhắc
        System.out.println("Order accepted");
        try {
            System.out.println(tea.label());
        } catch (NullPointerException e) {
            System.out.println("Broken later: " + e.getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
Order accepted
Broken later: NullPointerException
```

Tên thì rõ rồi, nhưng:

- Từ lúc `new` tới lúc gọi xong mọi setter, đối tượng ở trạng thái **nửa vời**. Quên một cái thì nó cứ nửa vời mãi, và nổ ở một nơi khác, xa chỗ quên.
- Thuộc tính không thể là `final`. Ai cầm được đối tượng cũng sửa được, bất cứ lúc nào.

| | Constructor dài | Setter | **Builder** |
| :--- | :---: | :---: | :---: |
| Đọc hiểu ngay | Không | Có | **Có** |
| Bỏ qua cái không cần | Khó | Có | **Có** |
| Luôn hợp lệ khi có trong tay | Có | Không | **Có** |
| Không đổi được sau khi tạo | Có | Không | **Có** |

Builder lấy phần tốt của cả hai.

---

## 2. Viết Builder từng bước

### 2.1. Ý tưởng

Tách làm **hai** lớp:

- `MilkTea`: đối tượng thật. Mọi thuộc tính `final`, không có setter.
- `MilkTea.Builder`: tờ phiếu. Sửa thoải mái, có giá trị mặc định.

### 2.2. Code đầy đủ

```java
import java.util.ArrayList;
import java.util.List;

final class MilkTea {
    private final String tea;                                   // đối tượng thật: tất cả final
    private final int size;
    private final int sugar;
    private final int ice;
    private final List<String> toppings;

    private MilkTea(Builder builder) {                          // (1) private: chỉ Builder gọi được
        this.tea = builder.tea;
        this.size = builder.size;
        this.sugar = builder.sugar;
        this.ice = builder.ice;
        this.toppings = List.copyOf(builder.toppings);          // (2) chép ra bản riêng
    }

    static Builder builder(String tea) {                        // (3) thứ bắt buộc đòi ngay từ đầu
        return new Builder(tea);
    }

    @Override
    public String toString() {
        return tea + " " + size + "ml, sugar " + sugar + "%, ice " + ice + "%, toppings " + toppings;
    }

    static final class Builder {
        private final String tea;
        private int size = 500;                                 // (4) mặc định nằm ở đây
        private int sugar = 100;
        private int ice = 100;
        private final List<String> toppings = new ArrayList<>();

        private Builder(String tea) {
            this.tea = tea;
        }

        Builder size(int size) {
            this.size = size;
            return this;                                        // (5) trả về chính mình để gọi nối
        }

        Builder sugar(int percent) {
            this.sugar = percent;
            return this;
        }

        Builder ice(int percent) {
            this.ice = percent;
            return this;
        }

        Builder topping(String name) {
            this.toppings.add(name);
            return this;
        }

        MilkTea build() {                                       // (6) kiểm tra, rồi mới tạo
            if (tea == null || tea.isBlank()) {
                throw new IllegalStateException("tea is required");
            }
            if (sugar < 0 || sugar > 100 || ice < 0 || ice > 100) {
                throw new IllegalStateException("sugar and ice must be 0..100");
            }
            if (toppings.size() > 3) {
                throw new IllegalStateException("at most 3 toppings, got " + toppings.size());
            }
            return new MilkTea(this);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        MilkTea first = MilkTea.builder("oolong")
                .size(700)
                .sugar(30)
                .ice(0)
                .topping("pearl")
                .topping("pudding")
                .build();
        System.out.println(first);

        MilkTea simple = MilkTea.builder("green tea").build();        // mọi thứ khác theo mặc định
        System.out.println(simple);

        try {
            MilkTea.builder("oolong").sugar(300).build();
        } catch (IllegalStateException e) {
            System.out.println("Rejected: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
oolong 700ml, sugar 30%, ice 0%, toppings [pearl, pudding]
green tea 500ml, sugar 100%, ice 100%, toppings []
Rejected: sugar and ice must be 0..100
```

### 2.3. Giải thích sáu điểm

| Số | Vì sao |
| :---: | :--- |
| 1 | Constructor `private` nên **chỉ có một lối** tạo `MilkTea`, và lối đó luôn đi qua kiểm tra |
| 2 | Nếu giữ thẳng danh sách của builder, sau này builder thêm topping là ly trà đã pha cũng đổi theo (mục 4.1) |
| 3 | Thứ **bắt buộc** thì đòi ngay ở đầu. Quên là không biên dịch được, tốt hơn là chờ tới `build()` mới báo |
| 4 | Giá trị mặc định nằm ở một chỗ, nhìn là biết |
| 5 | Xem mục 2.4 |
| 6 | Kiểm tra những điều cần nhìn **nhiều** thuộc tính cùng lúc. Lúc này mới có đủ thông tin |

`Builder` nằm **bên trong** `MilkTea` nên hai lớp đọc được phần `private` của nhau. Và nó phải là `static`, vì phải có builder trước khi có ly trà nào.

### 2.4. `return this` làm được gì?

Đây là chỗ người mới hay lúng túng nhất. Hai cách viết sau **giống hệt nhau**:

```java
// Cách dài
MilkTea.Builder b = MilkTea.builder("oolong");
b.size(700);
b.sugar(30);
MilkTea tea = b.build();

// Cách nối
MilkTea tea = MilkTea.builder("oolong").size(700).sugar(30).build();
```

Đi từng khúc của cách nối:

![Chuỗi gọi nối: mỗi lời gọi trả về đúng builder đó, cho tới build thì ra MilkTea](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/builder-chain.png)

| Khúc | Kết quả là |
| :--- | :--- |
| `MilkTea.builder("oolong")` | Một `Builder` |
| `.size(700)` | Ghi 700, rồi trả về **chính** `Builder` đó |
| `.sugar(30)` | Ghi 30, rồi lại trả về chính nó |
| `.build()` | Một `MilkTea`. Hết là builder |

Nếu `size` là `void` thì sau `.size(700)` không còn gì để chấm tiếp.

---

## 3. Cấu trúc và cách chạy

```mermaid
classDiagram
    direction LR
    class MilkTea {
        -String tea
        -int size
        -List toppings
        -MilkTea(Builder builder)
        +builder(String tea)$ Builder
    }
    class Builder {
        -String tea
        -int size
        -List toppings
        +size(int) Builder
        +sugar(int) Builder
        +topping(String) Builder
        +build() MilkTea
    }
    Main ..> Builder : điền phiếu
    Builder ..> MilkTea : build() tạo ra
```

```mermaid
sequenceDiagram
    participant M as main
    participant B as Builder
    participant T as MilkTea
    M->>B: builder("oolong")
    M->>B: size(700)
    B-->>M: this
    M->>B: topping("pearl")
    B-->>M: this
    M->>B: build()
    B->>B: kiểm tra hợp lệ
    B->>T: new MilkTea(this)
    T-->>B: chép từng giá trị sang
    B-->>M: ly trà hoàn chỉnh, không đổi nữa
```

**Đọc hình:** giữa `builder(...)` và `build()` chưa hề có `MilkTea` nào. Vì vậy không ai có thể cầm phải một ly trà nửa vời.

---

## 4. Những chỗ dễ sai

### 4.1. Quên chép danh sách

Bỏ `List.copyOf`, giữ thẳng danh sách của builder:

```java
import java.util.ArrayList;
import java.util.List;

final class Box {
    final List<String> items;

    private Box(Builder builder) {
        this.items = builder.items;                 // SAI: dùng chung danh sách với builder
    }

    static class Builder {
        private final List<String> items = new ArrayList<>();

        Builder add(String item) {
            items.add(item);
            return this;
        }

        Box build() {
            return new Box(this);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Box.Builder builder = new Box.Builder().add("pen");
        Box first = builder.build();
        System.out.println("first before: " + first.items);

        Box second = builder.add("ruler").build();       // dùng lại builder để làm hộp thứ hai
        System.out.println("second:       " + second.items);
        System.out.println("first after:  " + first.items);
    }
}
```

**Kết quả:**

```text
first before: [pen]
second:       [pen, ruler]
first after:  [pen, ruler]
```

Hộp thứ nhất đã đóng rồi mà tự nhiên có thêm thước kẻ. Chữ `final` không cứu được: nó chỉ cấm **đổi sang danh sách khác**, không cấm sửa bên trong danh sách. Dùng `List.copyOf` thì hộp có bản riêng, và bản đó cũng không ai sửa được.

### 4.2. Kiểm tra ở đâu?

| Kiểm tra | Đặt ở |
| :--- | :--- |
| Một giá trị tự nó đã sai (`sugar = 300`) | Trong phương thức `sugar(...)` hoặc trong `build()`, đều được. Trong phương thức thì lỗi chỉ đúng dòng sai |
| Cần nhìn nhiều giá trị (ngày về phải sau ngày đi) | **Trong `build()`**. Lúc khác chưa đủ thông tin |
| Thiếu thứ bắt buộc | Tham số của `builder(...)`. Nhiều quá thì kiểm tra trong `build()` |

### 4.3. Quên gọi `build()`

```java
class Mail {
    static class Builder {
        Builder to(String address) {
            return this;
        }

        Mail build() {
            return new Mail();
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Mail mail = new Mail.Builder().to("an@example.com");
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:15: error: incompatible types: Builder cannot be converted to Mail
        Mail mail = new Mail.Builder().to("an@example.com");
                                         ^
```

May mắn là trình biên dịch bắt được: tờ phiếu không phải là ly trà. Nhưng nếu bạn không gán vào biến nào thì sẽ không có lỗi, và cũng không có gì xảy ra.

---

## 5. Biến thể

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. `toBuilder()`: làm bản mới từ bản cũ

Đối tượng không đổi được, vậy muốn "như ly cũ nhưng không đá" thì sao? Đổ ngược ly trà ra phiếu, sửa phiếu, pha ly mới:

```java
final class Coffee {
    private final String bean;
    private final int shots;
    private final boolean milk;

    private Coffee(Builder b) {
        this.bean = b.bean;
        this.shots = b.shots;
        this.milk = b.milk;
    }

    static Builder builder() {
        return new Builder();
    }

    Builder toBuilder() {                                     // đổ giá trị hiện có ra một phiếu mới
        return new Builder().bean(bean).shots(shots).milk(milk);
    }

    @Override
    public String toString() {
        return bean + ", " + shots + " shot, " + (milk ? "milk" : "black");
    }

    static final class Builder {
        private String bean = "robusta";
        private int shots = 1;
        private boolean milk = false;

        Builder bean(String bean) {
            this.bean = bean;
            return this;
        }

        Builder shots(int shots) {
            this.shots = shots;
            return this;
        }

        Builder milk(boolean milk) {
            this.milk = milk;
            return this;
        }

        Coffee build() {
            return new Coffee(this);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Coffee mine = Coffee.builder().bean("arabica").shots(2).milk(true).build();
        Coffee yours = mine.toBuilder().milk(false).build();       // giống hệt, chỉ khác một chỗ
        System.out.println("mine:  " + mine);
        System.out.println("yours: " + yours);
    }
}
```

**Kết quả:**

```text
mine:  arabica, 2 shot, milk
yours: arabica, 2 shot, black
```

### 5.2. Bản trong sách GoF, có Director

Builder trong cuốn sách gốc hơi khác: nó nhấn mạnh **cùng một chuỗi bước, ra nhiều loại kết quả**. Có thêm vai **Director** là người biết thứ tự các bước:

```java
interface DocumentBuilder {                               // các bước
    void title(String text);

    void paragraph(String text);

    String result();
}

class MarkdownBuilder implements DocumentBuilder {
    private final StringBuilder out = new StringBuilder();

    public void title(String text) {
        out.append("# ").append(text).append("\n");
    }

    public void paragraph(String text) {
        out.append(text).append("\n");
    }

    public String result() {
        return out.toString();
    }
}

class HtmlBuilder implements DocumentBuilder {
    private final StringBuilder out = new StringBuilder();

    public void title(String text) {
        out.append("<h1>").append(text).append("</h1>\n");
    }

    public void paragraph(String text) {
        out.append("<p>").append(text).append("</p>\n");
    }

    public String result() {
        return out.toString();
    }
}

class InvitationDirector {                                // biết THỨ TỰ, không biết ra dạng gì
    String make(DocumentBuilder builder) {
        builder.title("Birthday party");
        builder.paragraph("Saturday, 6 PM");
        return builder.result();
    }
}

public class Main {
    public static void main(String[] args) {
        InvitationDirector director = new InvitationDirector();
        System.out.print(director.make(new MarkdownBuilder()));
        System.out.print(director.make(new HtmlBuilder()));
    }
}
```

**Kết quả:**

```text
# Birthday party
Saturday, 6 PM
<h1>Birthday party</h1>
<p>Saturday, 6 PM</p>
```

Hai bản khác nhau về **trọng tâm**:

| | Builder ở mục 2 (hay gặp nhất) | Builder trong sách GoF |
| :--- | :--- | :--- |
| Chữa nỗi đau | Constructor quá nhiều tham số | Cùng các bước, nhiều dạng kết quả |
| Có Director? | Không | Có |
| Khi người ta nói "viết builder" | **Thường là cái này** | Hiếm hơn |

### 5.3. Lombok viết hộ

Trong dự án Spring Boot, bạn sẽ thấy annotation `@Builder` của thư viện Lombok đặt trên lớp. Lúc biên dịch, nó tự sinh ra lớp builder y như mục 2:

```java
@Builder(toBuilder = true)
class MilkTea {
    private final String tea;
    @Builder.Default
    private final int size = 500;              // quên @Builder.Default thì mặc định thành 0
    @Singular
    private final List<String> toppings;       // sinh ra phương thức thêm từng topping
}
```

Đoạn này cần thư viện Lombok nên không chạy riêng được. Hai điều nên nhớ: nó **không tự kiểm tra hợp lệ**, và quên `@Builder.Default` thì giá trị mặc định bị bỏ qua.

---

## 6. Builder có sẵn trong Java và Spring

`java.net.http.HttpRequest` là một Builder mẫu mực:

```java
import java.net.URI;
import java.net.http.HttpRequest;
import java.time.Duration;

public class Main {
    public static void main(String[] args) {
        HttpRequest request = HttpRequest.newBuilder(URI.create("https://example.com/tea"))
                .timeout(Duration.ofSeconds(5))
                .header("Accept", "application/json")
                .POST(HttpRequest.BodyPublishers.ofString("{\"sugar\":30}"))
                .build();
        System.out.println(request.method() + " " + request.uri());
        System.out.println(request.headers().map());

        try {
            HttpRequest.newBuilder().build();                       // quên địa chỉ
        } catch (IllegalStateException e) {
            System.out.println("build() refused: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
POST https://example.com/tea
{Accept=[application/json]}
build() refused: uri is null
```

Nó cũng kiểm tra trong `build()`, giống hệt mục 2.

| Nơi gặp | Ví dụ |
| :--- | :--- |
| Java | `HttpClient.newBuilder()`, `Calendar.Builder`, `Locale.Builder`, `Stream.builder()` |
| Spring Web | `ResponseEntity.status(201).header(...).body(...)`, `UriComponentsBuilder` |
| Spring Security | `http.authorizeHttpRequests(...).csrf(...).build()` |
| Spring Data | Lombok `@Builder` trên entity, DTO |

**`StringBuilder` thì sao?** Nó có tên Builder, có gọi nối, gom dần rồi `toString()` ra kết quả. Tinh thần giống, nhưng nó sinh ra để nối chuỗi cho nhanh, không phải để chữa constructor dài.

---

## 7. Khi nào dùng, khi nào không?

| Nên dùng Builder | Không cần |
| :--- | :--- |
| Từ khoảng 4 tham số trở lên, nhất là có nhiều cái tùy chọn | 2, 3 tham số, cái nào cũng bắt buộc |
| Nhiều tham số **cùng kiểu**, dễ đảo nhầm | Các tham số khác kiểu, tên rõ |
| Cần đối tượng không đổi được | Đối tượng vốn phải sửa thường xuyên |
| Có quy tắc hợp lệ giữa nhiều thuộc tính | Chỉ là gói dữ liệu đơn giản: dùng `record` |

`record` ngắn hơn Builder rất nhiều, và cũng kiểm tra được trong constructor rút gọn:

```java
record Point(int x, int y) {
    Point {
        if (x < 0 || y < 0) {
            throw new IllegalArgumentException("negative");
        }
    }
}
```

Hai tham số như vậy mà viết Builder là thừa 20 dòng.

**Mất gì khi dùng Builder:** phải viết gấp đôi số thuộc tính (một bản ở lớp chính, một bản ở builder), thêm một thuộc tính là sửa ba chỗ. Vì vậy nhiều nhóm để Lombok hoặc IDE sinh ra.

**Phân biệt với Factory:**

| | Factory | Builder |
| :--- | :--- | :--- |
| Trả lời câu hỏi | Tạo **lớp nào**? | Tạo một lớp đã biết với **những lựa chọn nào**? |
| Số lời gọi | Một | Nhiều bước rồi `build()` |
| Ví như | Người điều phối chọn xe | Phiếu gọi trà sữa |

---

## 8. Ví dụ tổng hợp: dựng câu SQL

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Trang tìm kiếm có nhiều bộ lọc, người dùng chọn cái nào thì mới thêm cái đó. Ghép chuỗi bằng tay thì rối chuyện khi nào có `WHERE`, khi nào có `AND`. Builder lo việc đó:

```java
import java.util.ArrayList;
import java.util.List;

final class Query {
    private final String sql;
    private final List<Object> params;

    private Query(String sql, List<Object> params) {
        this.sql = sql;
        this.params = List.copyOf(params);
    }

    static Builder from(String table) {
        return new Builder(table);
    }

    @Override
    public String toString() {
        return sql + "\n   params " + params;
    }

    static final class Builder {
        private final String table;
        private final List<String> conditions = new ArrayList<>();
        private final List<Object> params = new ArrayList<>();
        private String orderBy;
        private int limit = 20;                                     // luôn có giới hạn, khỏi lỡ lấy cả bảng

        private Builder(String table) {
            this.table = table;
        }

        Builder where(String condition, Object value) {
            conditions.add(condition);
            params.add(value);
            return this;
        }

        Builder whereIfPresent(String condition, Object value) {    // người dùng không lọc thì bỏ qua
            return value == null ? this : where(condition, value);
        }

        Builder orderBy(String column) {
            this.orderBy = column;
            return this;
        }

        Builder limit(int limit) {
            if (limit < 1 || limit > 100) {
                throw new IllegalArgumentException("limit must be 1..100");
            }
            this.limit = limit;
            return this;
        }

        Query build() {
            StringBuilder sql = new StringBuilder("SELECT * FROM ").append(table);
            if (!conditions.isEmpty()) {
                sql.append(" WHERE ").append(String.join(" AND ", conditions));
            }
            if (orderBy != null) {
                sql.append(" ORDER BY ").append(orderBy);
            }
            sql.append(" LIMIT ").append(limit);
            return new Query(sql.toString(), params);
        }
    }
}

public class Main {
    static Query search(String name, Integer maxPrice) {
        return Query.from("products")
                .whereIfPresent("name LIKE ?", name == null ? null : "%" + name + "%")
                .whereIfPresent("price <= ?", maxPrice)
                .orderBy("price")
                .limit(10)
                .build();
    }

    public static void main(String[] args) {
        System.out.println(search("tea", 50_000));
        System.out.println(search(null, 50_000));
        System.out.println(search(null, null));
    }
}
```

**Kết quả:**

```text
SELECT * FROM products WHERE name LIKE ? AND price <= ? ORDER BY price LIMIT 10
   params [%tea%, 50000]
SELECT * FROM products WHERE price <= ? ORDER BY price LIMIT 10
   params [50000]
SELECT * FROM products ORDER BY price LIMIT 10
   params []
```

- Ba trường hợp, một đoạn code, không có `if` nào ở nơi gọi.
- Giá trị người dùng nhập đi vào `params`, còn câu SQL chỉ có dấu `?`. Nối thẳng vào chuỗi là mở cửa cho SQL Injection.
- Tên bảng và tên cột thì nối thẳng, vì SQL không cho dùng `?` ở đó. Vậy nên **chúng phải do lập trình viên viết**, không bao giờ lấy từ người dùng.

---

## 9. Đoán kết quả

### 9.1. Gọi hai lần

`MilkTea.builder("oolong").sugar(30).sugar(70).build()` ra bao nhiêu đường?

<details>
<summary><b>Xem đáp án</b></summary>

**70%.** Mỗi lần gọi là ghi đè lên ô cũ của phiếu. Nhưng `topping("pearl").topping("pearl")` thì ra **hai** phần trân châu, vì phương thức đó **thêm** vào danh sách. Khi viết builder, hãy đặt tên cho người gọi phân biệt được: `size` là gán, `addTopping` là thêm.

</details>

### 9.2. Dùng lại phiếu

```java
import java.util.List;
import java.util.ArrayList;

public class Main {
    static class Order {
        final List<String> items;

        Order(List<String> items) {
            this.items = List.copyOf(items);
        }
    }

    public static void main(String[] args) {
        List<String> draft = new ArrayList<>();
        draft.add("tea");
        Order first = new Order(draft);
        draft.add("cake");
        Order second = new Order(draft);
        System.out.println(first.items.size() + " " + second.items.size());
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

In ra `1 2`. `List.copyOf` chép ra bản riêng tại thời điểm tạo, nên đơn thứ nhất không bị ảnh hưởng. So với ví dụ ở mục 4.1, chỉ khác đúng một chữ `copyOf`.

</details>

### 9.3. Có chạy không?

Bên trong `Builder`, phương thức `size` viết là `Builder size(int size) { size = size; return this; }`. Gọi `.size(700)` thì ly trà bao nhiêu ml?

<details>
<summary><b>Xem đáp án</b></summary>

**500**, giá trị mặc định. Thiếu `this.` nên dòng đó gán tham số cho chính nó. Trình biên dịch không báo lỗi, chỉ IDE cảnh báo. Trong builder có rất nhiều dòng như vậy nên lỗi này rất dễ gặp.

</details>

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên `return this` | Không gọi nối được, hoặc không biên dịch |
| 2 | Quên `this.` trong phương thức của builder | Giá trị không được ghi, âm thầm dùng mặc định |
| 3 | Không chép danh sách trong constructor | Đối tượng đã tạo bị đổi theo builder |
| 4 | Để constructor của lớp chính là `public` | Có lối vòng qua, bỏ qua kiểm tra |
| 5 | Không kiểm tra gì trong `build()` | Builder chỉ còn là setter viết đẹp |
| 6 | Vẫn để setter trên lớp chính | Mất tính không đổi, mất luôn lý do dùng Builder |
| 7 | Viết Builder cho lớp hai thuộc tính | Thừa. Dùng constructor hoặc `record` |
| 8 | Lombok: quên `@Builder.Default` | Giá trị mặc định bị thành `0` hoặc `null` |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Builder** gom dần các lựa chọn bằng những bước có tên, rồi `build()` ra đối tượng hoàn chỉnh.
> - Chữa hai nỗi đau: **constructor dài** dễ nhầm thứ tự, và **setter** để lại đối tượng nửa vời.
> - **Khung:** lớp chính toàn `final` với constructor `private`, lớp `static Builder` bên trong, mỗi bước `return this`.
> - **Bắt buộc** thì đòi ở đầu, **tùy chọn** thì có mặc định, **kiểm tra** trong `build()`.
> - **Chép danh sách** bằng `List.copyOf`.
> - **`toBuilder()`** để làm bản mới gần giống bản cũ.
> - Ít tham số thì dùng constructor hoặc `record`.

**Trả lời phỏng vấn trong 30 giây:** *"Builder tách việc tạo một đối tượng nhiều tùy chọn thành các bước có tên, kết thúc bằng build. Em dùng khi constructor có nhiều tham số, nhất là nhiều cái tùy chọn hoặc cùng kiểu dễ nhầm. Lợi ích là code dễ đọc, kiểm tra hợp lệ được ở một chỗ, và đối tượng tạo ra không đổi được. Trong Java có HttpRequest.newBuilder, còn trong dự án Spring em hay dùng @Builder của Lombok. Nhược điểm là nhiều code lặp nên với lớp ít thuộc tính em dùng record."*

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Builder cho email

Viết `Email` có `to` (bắt buộc), `subject` (mặc định `"(no subject)"`), `body` (mặc định rỗng). Tạo một email chỉ có người nhận, và một email đầy đủ.

<details>
<summary><b>Gợi ý</b></summary>

`to` truyền vào `Email.to(...)`, trả về `Builder`. Hai cái còn lại là phương thức `return this`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
final class Email {
    private final String to;
    private final String subject;
    private final String body;

    private Email(Builder b) {
        this.to = b.to;
        this.subject = b.subject;
        this.body = b.body;
    }

    static Builder to(String address) {
        return new Builder(address);
    }

    @Override
    public String toString() {
        return "to " + to + " | " + subject + " | " + body;
    }

    static final class Builder {
        private final String to;
        private String subject = "(no subject)";
        private String body = "";

        private Builder(String to) {
            this.to = to;
        }

        Builder subject(String subject) {
            this.subject = subject;
            return this;
        }

        Builder body(String body) {
            this.body = body;
            return this;
        }

        Email build() {
            return new Email(this);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Email.to("an@example.com").build());
        System.out.println(Email.to("binh@example.com").subject("Party").body("6 PM").build());
    }
}
```

**Kết quả:**

```text
to an@example.com | (no subject) |
to binh@example.com | Party | 6 PM
```

</details>

### 12.2. Vừa: Đặt phòng có quy tắc

Viết `Booking` với `room` (bắt buộc), `checkIn`, `checkOut`, `guests` (mặc định 1). `build()` phải từ chối khi thiếu ngày, khi ngày trả không sau ngày nhận, hoặc khi số khách ngoài khoảng 1 tới 4.

<details>
<summary><b>Gợi ý</b></summary>

Quy tắc về ngày cần cả hai giá trị nên chỉ kiểm tra được trong `build()`. Dùng `LocalDate` và `isAfter`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.LocalDate;
import java.time.temporal.ChronoUnit;

final class Booking {
    private final String room;
    private final LocalDate checkIn;
    private final LocalDate checkOut;
    private final int guests;

    private Booking(Builder b) {
        this.room = b.room;
        this.checkIn = b.checkIn;
        this.checkOut = b.checkOut;
        this.guests = b.guests;
    }

    static Builder room(String room) {
        return new Builder(room);
    }

    @Override
    public String toString() {
        return room + ", " + ChronoUnit.DAYS.between(checkIn, checkOut) + " nights, " + guests + " guests";
    }

    static final class Builder {
        private final String room;
        private LocalDate checkIn;
        private LocalDate checkOut;
        private int guests = 1;

        private Builder(String room) {
            this.room = room;
        }

        Builder from(LocalDate day) {
            this.checkIn = day;
            return this;
        }

        Builder to(LocalDate day) {
            this.checkOut = day;
            return this;
        }

        Builder guests(int guests) {
            this.guests = guests;
            return this;
        }

        Booking build() {
            if (checkIn == null || checkOut == null) {
                throw new IllegalStateException("both dates are required");
            }
            if (!checkOut.isAfter(checkIn)) {
                throw new IllegalStateException("check-out must be after check-in");
            }
            if (guests < 1 || guests > 4) {
                throw new IllegalStateException("guests must be 1..4");
            }
            return new Booking(this);
        }
    }
}

public class Main {
    static void tryBuild(Booking.Builder builder) {
        try {
            System.out.println("OK: " + builder.build());
        } catch (IllegalStateException e) {
            System.out.println("Rejected: " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        LocalDate day = LocalDate.of(2026, 12, 30);
        tryBuild(Booking.room("A101").from(day).to(day.plusDays(3)).guests(2));
        tryBuild(Booking.room("A101").from(day).to(day));
        tryBuild(Booking.room("A101").from(day));
        tryBuild(Booking.room("A101").from(day).to(day.plusDays(1)).guests(9));
    }
}
```

**Kết quả:**

```text
OK: A101, 3 nights, 2 guests
Rejected: check-out must be after check-in
Rejected: both dates are required
Rejected: guests must be 1..4
```

</details>

### 12.3. Khó: Bắt người dùng đi đúng thứ tự

Làm sao để quên `to` là **không biên dịch được**, dù có nhiều thứ bắt buộc? Viết builder cho lệnh chuyển tiền: bắt buộc `from`, rồi `to`, rồi `amount`, sau đó mới được `note` (tùy chọn) và `build`.

<details>
<summary><b>Gợi ý</b></summary>

Mỗi bước trả về một **interface khác nhau**, interface đó chỉ có đúng phương thức của bước kế. Một lớp cài đặt tất cả interface.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
record Transfer(String from, String to, long amount, String note) {
    interface NeedTo {
        NeedAmount to(String account);
    }

    interface NeedAmount {
        Ready amount(long vnd);
    }

    interface Ready {
        Ready note(String text);

        Transfer build();
    }

    static NeedTo from(String account) {
        return new Steps(account);
    }

    private static final class Steps implements NeedTo, NeedAmount, Ready {
        private final String from;
        private String to;
        private long amount;
        private String note = "";

        Steps(String from) {
            this.from = from;
        }

        public NeedAmount to(String account) {
            this.to = account;
            return this;
        }

        public Ready amount(long vnd) {
            this.amount = vnd;
            return this;
        }

        public Ready note(String text) {
            this.note = text;
            return this;
        }

        public Transfer build() {
            return new Transfer(from, to, amount, note);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Transfer.from("A").to("B").amount(50_000).note("lunch").build());
        System.out.println(Transfer.from("A").to("C").amount(20_000).build());
        // Transfer.from("A").amount(1).build();     không biên dịch: NeedTo không có amount
    }
}
```

**Kết quả:**

```text
Transfer[from=A, to=B, amount=50000, note=lunch]
Transfer[from=A, to=C, amount=20000, note=]
```

Cách này tên là **step builder**. IDE chỉ gợi ý đúng bước kế tiếp, người dùng không thể sai thứ tự. Đổi lại phải viết nhiều interface, nên chỉ đáng làm khi nhiều người khác sẽ dùng lớp của bạn.

</details>

---

## 13. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Builder là gì?</summary>

Là pattern tạo một đối tượng phức tạp qua từng bước có tên, kết thúc bằng `build()` trả về đối tượng hoàn chỉnh.

</details>

<details>
<summary><b>Câu 2:</b> Builder chữa nỗi đau nào?</summary>

Constructor có quá nhiều tham số, khó đọc, dễ đảo nhầm, và phải truyền cả những thứ không quan tâm.

</details>

<details>
<summary><b>Câu 3:</b> Telescoping constructor là gì?</summary>

Là viết nhiều constructor, cái sau thêm một tham số so với cái trước, để người gọi bỏ bớt được tham số.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao đảo nhầm hai tham số cùng kiểu là lỗi nguy hiểm?</summary>

Trình biên dịch không phát hiện được, chương trình vẫn chạy và cho ra kết quả sai âm thầm.

</details>

<details>
<summary><b>Câu 5:</b> Dùng constructor rỗng rồi gọi setter thì có gì không ổn?</summary>

Đối tượng ở trạng thái nửa vời cho tới khi gọi đủ setter, và ai cũng sửa được nó về sau.

</details>

<details>
<summary><b>Câu 6:</b> Builder kết hợp ưu điểm của hai cách nào?</summary>

Dễ đọc và bỏ qua được cái không cần như setter, luôn hoàn chỉnh và không đổi như constructor.

</details>

### Cách viết

<details>
<summary><b>Câu 7:</b> Khung của một Builder gồm những gì?</summary>

Lớp chính có thuộc tính `final` và constructor `private`, một lớp `static Builder` bên trong, các phương thức `return this`, và `build()`.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao mỗi phương thức của builder <code>return this</code>?</summary>

Để kết quả vẫn là builder đó, nhờ vậy chấm tiếp được phương thức kế.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao lớp Builder phải là <code>static</code>?</summary>

Vì cần có builder trước khi có đối tượng chính. Lớp lồng không `static` thì đòi phải có đối tượng ngoài trước.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao constructor của lớp chính nên <code>private</code>?</summary>

Để chỉ có một lối tạo là qua builder, và lối đó luôn đi qua phần kiểm tra.

</details>

<details>
<summary><b>Câu 11:</b> Thứ bắt buộc nên xử lý thế nào?</summary>

Truyền ngay khi tạo builder, để quên thì không biên dịch được. Nếu nhiều quá thì kiểm tra trong `build()`.

</details>

<details>
<summary><b>Câu 12:</b> Giá trị mặc định đặt ở đâu?</summary>

Ở thuộc tính của lớp Builder.

</details>

<details>
<summary><b>Câu 13:</b> Nên kiểm tra hợp lệ ở đâu?</summary>

Trong `build()`, nhất là các quy tắc cần nhìn nhiều giá trị cùng lúc. Giá trị đơn lẻ có thể kiểm tra ngay trong phương thức của nó.

</details>

### Bẫy

<details>
<summary><b>Câu 14:</b> Vì sao phải chép danh sách khi <code>build()</code>?</summary>

Nếu không, đối tượng và builder dùng chung một danh sách, builder thêm phần tử thì đối tượng đã tạo cũng đổi theo.

</details>

<details>
<summary><b>Câu 15:</b> <code>final</code> trên một danh sách bảo vệ được gì?</summary>

Chỉ cấm trỏ sang danh sách khác. Nội dung bên trong vẫn sửa được.

</details>

<details>
<summary><b>Câu 16:</b> <code>List.copyOf</code> cho ra thứ gì?</summary>

Một bản sao riêng và không sửa được.

</details>

<details>
<summary><b>Câu 17:</b> Quên <code>this.</code> trong phương thức của builder thì sao?</summary>

Tham số được gán cho chính nó, ô của builder giữ giá trị mặc định, và không có lỗi biên dịch.

</details>

<details>
<summary><b>Câu 18:</b> Dùng lại một builder để tạo hai đối tượng có được không?</summary>

Được nếu lớp chính chép dữ liệu ra bản riêng. Nếu không thì hai đối tượng ảnh hưởng nhau.

</details>

### Biến thể

<details>
<summary><b>Câu 19:</b> <code>toBuilder()</code> dùng để làm gì?</summary>

Đổ giá trị của một đối tượng ra builder mới, sửa vài chỗ rồi tạo đối tượng khác, vì đối tượng cũ không đổi được.

</details>

<details>
<summary><b>Câu 20:</b> Director là gì?</summary>

Là vai trong bản Builder của GoF, biết thứ tự gọi các bước, còn từng builder quyết định ra dạng kết quả nào.

</details>

<details>
<summary><b>Câu 21:</b> Step builder là gì?</summary>

Mỗi bước trả về một interface khác, chỉ có phương thức của bước kế, nên thiếu bước là không biên dịch được.

</details>

<details>
<summary><b>Câu 22:</b> <code>@Builder</code> của Lombok làm gì?</summary>

Sinh ra lớp builder lúc biên dịch, khỏi phải viết tay.

</details>

<details>
<summary><b>Câu 23:</b> Hai điều cần nhớ khi dùng <code>@Builder</code>?</summary>

Nó không tự kiểm tra hợp lệ, và giá trị mặc định cần `@Builder.Default` mới có tác dụng.

</details>

### So sánh và thực tế

<details>
<summary><b>Câu 24:</b> Builder khác Factory thế nào?</summary>

Factory trả lời tạo lớp nào, thường một lời gọi. Builder tạo một lớp đã biết với nhiều lựa chọn, qua nhiều bước.

</details>

<details>
<summary><b>Câu 25:</b> Khi nào không cần Builder?</summary>

Khi lớp chỉ có hai ba thuộc tính đều bắt buộc. Constructor hoặc `record` gọn hơn nhiều.

</details>

<details>
<summary><b>Câu 26:</b> Nhược điểm của Builder là gì?</summary>

Phải viết lặp các thuộc tính ở hai lớp, thêm một thuộc tính phải sửa nhiều chỗ.

</details>

<details>
<summary><b>Câu 27:</b> Kể builder có sẵn trong Java.</summary>

`HttpRequest.newBuilder()`, `HttpClient.newBuilder()`, `Locale.Builder`, `Stream.builder()`.

</details>

<details>
<summary><b>Câu 28:</b> <code>StringBuilder</code> có phải Builder pattern không?</summary>

Tinh thần giống vì gom dần rồi cho ra kết quả, nhưng mục đích chính là nối chuỗi nhanh, không phải chữa constructor dài.

</details>

<details>
<summary><b>Câu 29:</b> Trong Spring gặp Builder ở đâu?</summary>

`ResponseEntity.status(...).header(...).body(...)`, `UriComponentsBuilder`, cấu hình `HttpSecurity`.

</details>

<details>
<summary><b>Câu 30:</b> Khi dựng câu SQL bằng builder, giá trị người dùng nhập nên đặt ở đâu?</summary>

Trong danh sách tham số ứng với dấu `?`, không nối thẳng vào chuỗi, để tránh SQL Injection.

</details>

---

| [« Bài 2: Factory Method](./02-factory-method.md) | [Về đầu trang](#bài-3-builder-tạo-đối-tượng-qua-từng-bước-có-tên) | [Nhóm cấu trúc: Adapter »](../structural/01-adapter.md) |
| :--- | :---: | ---: |
