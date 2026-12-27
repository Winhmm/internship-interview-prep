# Bài 10: Lớp lồng nhau (Nested Classes)

> **Java Core · OOP · Bài 10/15**
>
> Mở mã nguồn `HashMap` ra, bạn thấy `static class Node`. Mở `ArrayList` thì thấy `private class Itr`. Mở code Android cũ thì thấy `new OnClickListener() { ... }`. Đó là ba trong **bốn** loại lớp viết bên trong lớp khác. Bài này cho bạn biết loại nào dùng khi nào, và vì sao một từ `static` bị quên có thể làm rò rỉ bộ nhớ cả ứng dụng.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt bốn loại: static nested, inner, local, anonymous
- [x] Biết loại nào nên dùng mặc định và vì sao
- [x] Hiểu inner class giữ một sợi dây vô hình tới đối tượng bên ngoài
- [x] Viết Builder, lớp nhỏ phụ trợ và Iterator bằng lớp lồng nhau
- [x] Biết khi nào lambda thay được anonymous class, khi nào không

**Bản đồ bài học:**

```mermaid
mindmap
  root((Lớp lồng nhau))
    static nested
      Độc lập
      Mặc định nên dùng
      Builder, Node
    inner
      Cần đối tượng ngoài
      Có dây nối
      Iterator
    local
      Nằm trong phương thức
      Hiếm dùng
    anonymous
      Không tên
      Dùng một lần
      Thường thay bằng lambda
    Cẩn thận
      Rò rỉ bộ nhớ
      this là ai
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **căn nhà**. Static nested là **căn phòng cho thuê có lối đi riêng**: ở chung địa chỉ nhưng sống độc lập. Inner là **đứa con trong nhà**: lúc nào cũng gắn với gia đình.
> 2. Câu hỏi duy nhất cần hỏi khi viết: *lớp bên trong có cần dùng dữ liệu của một **đối tượng** bên ngoài không?* Không thì thêm `static`.
> 3. Khi dạy, vẽ sợi dây từ đối tượng trong ra đối tượng ngoài. Nhìn sợi dây là hiểu vì sao bộ nhớ không được dọn.

> [!NOTE]
> **Kiến thức cần có trước:** [Lớp và đối tượng](./01-class-and-object.md), [Interface](./08-interface.md), [static và final](../basics/07-static-and-final.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bốn loại trong một bảng](#1-bốn-loại-trong-một-bảng)
2. [Static nested class](#2-static-nested-class)
3. [Inner class](#3-inner-class)
4. [Local class và anonymous class](#4-local-class-và-anonymous-class)
5. [Chọn loại nào?](#5-chọn-loại-nào)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: Builder và Iterator](#8-ví-dụ-tổng-hợp-builder-và-iterator)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Nhà bà Năm ở số 12 có nhiều người ra vào.

**Cô Lan** thuê căn phòng bên hông, có cửa riêng. Địa chỉ của cô là "số 12, phòng A", nhưng cô không cần biết bà Năm hôm nay ăn gì. Bà Năm đi du lịch cả tháng, cô vẫn sống bình thường.

**Thằng Tí** là cháu trong nhà. Nói "Tí" thì phải nói **Tí nhà ai**. Tí mở tủ lạnh của bà tự nhiên như ở nhà mình. Và có một chuyện: hễ Tí còn ở trong nhà thì **không ai phá căn nhà đó được**.

**Bác thợ sửa ống nước** chỉ tới khi bếp hỏng, sửa xong thì về. Ngoài hôm đó ra không ai nhớ tới bác.

**Người giao hàng** thì còn nhanh hơn: ghé cửa, đưa gói hàng, đi. Không ai kịp hỏi tên.

- Cô Lan là **static nested class**: gọi qua tên lớp ngoài, sống độc lập.
- Tí là **inner class**: phải có đối tượng ngoài, dùng được đồ riêng của nó.
- Bác thợ là **local class**: chỉ tồn tại trong một phương thức.
- Người giao hàng là **anonymous class**: dùng một lần, không có tên.

![Bốn người trong căn nhà số 12: người thuê phòng, đứa cháu, thợ sửa ống nước, người giao hàng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/10-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Nested class** | Lớp viết bên trong lớp khác, gọi chung cả bốn loại | Người ở trong nhà |
| **Static nested** | Lớp lồng có chữ `static` | Người thuê phòng có cửa riêng |
| **Inner class** | Lớp lồng **không** có `static` | Con cháu trong nhà |
| **Local class** | Lớp khai báo trong một phương thức | Thợ tới làm rồi về |
| **Anonymous class** | Lớp không tên, viết và tạo cùng lúc | Người giao hàng |
| **Outer class** | Lớp bao bên ngoài | Căn nhà |
| **Capture (bắt giữ)** | Lớp bên trong giữ lại giá trị của biến bên ngoài | Ghi nhớ mang theo |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 5 | Đọc hiểu cả bốn loại, viết được loại hay dùng nhất |
| **Lần hai** | 3, 4, 8 | Dùng inner class đúng chỗ, viết Iterator, Builder |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời câu hỏi về `this`, rò rỉ bộ nhớ, lambda |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bốn loại trong một bảng

| Loại | Viết ở đâu | Cần đối tượng ngoài? | Có tên? | Dùng khi |
| :--- | :--- | :---: | :---: | :--- |
| **Static nested** | Trong lớp, có `static` | Không | Có | Lớp nhỏ phụ trợ cho lớp ngoài. **Mặc định** |
| **Inner** | Trong lớp, không `static` | **Có** | Có | Cần đọc trạng thái của đối tượng ngoài |
| **Local** | Trong phương thức | Tùy | Có | Chỉ một phương thức dùng. Hiếm |
| **Anonymous** | Trong một biểu thức | Tùy | Không | Dùng đúng một lần |

Vì sao phải viết lồng, sao không tách ra file riêng? Vì ba lý do: lớp đó **vô nghĩa khi đứng một mình** (`Node` của `LinkedList`), muốn **giấu nó đi** bằng `private`, hoặc nó cần đụng vào phần `private` của lớp ngoài.

---

## 2. Static nested class

```java
class Order {
    private final String customer;
    private final Item[] items;

    Order(String customer, Item... items) {
        this.customer = customer;
        this.items = items;
    }

    static class Item {                                  // nhỏ, chỉ có nghĩa bên cạnh Order
        private final String name;
        private final int price;

        Item(String name, int price) {
            this.name = name;
            this.price = price;
        }
    }

    int total() {
        int sum = 0;
        for (Item i : items) {
            sum += i.price;                              // lớp ngoài thấy cả private của lớp trong
        }
        return sum;
    }
}

public class Main {
    public static void main(String[] args) {
        Order.Item tea = new Order.Item("tea", 30_000);  // không cần đối tượng Order nào
        Order order = new Order("An", tea, new Order.Item("cake", 50_000));
        System.out.println(order.total());
    }
}
```

**Kết quả:**

```text
80000
```

Về mọi mặt, nó là một lớp bình thường, chỉ có **tên dài hơn** là `Order.Item`. `Map.Entry` bạn vẫn dùng là một kiểu lồng như vậy.

Lớp ngoài và lớp trong nhìn thấy phần `private` của nhau, dù ở hai đối tượng khác nhau. `record`, `enum`, `interface` viết bên trong lớp khác thì **tự động là `static`**, khỏi ghi.

---

## 3. Inner class

### 3.1. Đứa con trong nhà

```java
class Playlist {
    private final String name;
    private final String[] songs;

    Playlist(String name, String... songs) {
        this.name = name;
        this.songs = songs;
    }

    class Player {                                       // không có static
        private int position = 0;

        String next() {
            String song = songs[position];               // dùng thẳng thuộc tính của Playlist
            position = (position + 1) % songs.length;
            return name + ": " + song;
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Playlist rock = new Playlist("Rock", "R1", "R2");
        Playlist jazz = new Playlist("Jazz", "J1");
        Playlist.Player phone = rock.new Player();       // Player CỦA rock
        Playlist.Player laptop = rock.new Player();      // máy khác, vị trí riêng
        Playlist.Player tv = jazz.new Player();
        System.out.println(phone.next() + " | " + phone.next() + " | " + phone.next());
        System.out.println(laptop.next() + " | " + tv.next());
    }
}
```

**Kết quả:**

```text
Rock: R1 | Rock: R2 | Rock: R1
Rock: R1 | Jazz: J1
```

Cú pháp `rock.new Player()` trông lạ, nhưng nói đúng ý: tạo một `Player` **thuộc về** `rock`. Bên trong lớp `Playlist` thì chỉ cần viết `new Player()`.

![Mỗi Player giữ một sợi dây tới Playlist đã tạo ra nó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/10-hidden-reference.png)

### 3.2. Sợi dây nằm ở đâu?

```java
public class Main {
    private int value = 1;

    class Inner {
        int read() {
            return value;
        }
    }

    static class Nested {
    }

    public static void main(String[] args) {
        System.out.println(new Main().new Inner().read() + " " + new Nested().getClass().getSimpleName());
    }
}
```

```console
$ ls *.class
Main$Inner.class
Main$Nested.class
Main.class
$ javap -p 'Main$Inner.class' | grep -E 'this|Inner\('
  final Main this$0;
  Main$Inner(Main);
$ javap -p 'Main$Nested.class' | grep -E 'this|Nested\('
  Main$Nested();
```

Mỗi lớp lồng thành một file `.class` riêng, tên có dấu `$`. Trình biên dịch lén thêm vào `Inner` một thuộc tính **`this$0`** chứa địa chỉ đối tượng ngoài, và thêm một tham số vào constructor. `Nested` thì sạch sẽ.

Đó là toàn bộ khác biệt giữa có và không có chữ `static`. (Từ Java 18, nếu `Inner` không hề dùng tới thứ gì của đối tượng ngoài thì trình biên dịch tự bỏ `this$0` đi. Đừng dựa vào điều đó: thêm một dòng code là sợi dây quay lại.)

---

## 4. Local class và anonymous class

### 4.1. Local class

```java
import java.util.List;

public class Main {
    static String longest(List<String> words) {
        record Scored(String word, int length) {              // chỉ phương thức này cần
        }
        return words.stream()
                .map(w -> new Scored(w, w.replace(" ", "").length()))
                .max((a, b) -> Integer.compare(a.length(), b.length()))
                .map(Scored::word)
                .orElse("");
    }

    public static void main(String[] args) {
        System.out.println(longest(List.of("a b c d", "tea", "hello")));
    }
}
```

**Kết quả:**

```text
hello
```

Local `class` ít gặp, nhưng **local record** thì ngày càng phổ biến: gói tạm hai ba giá trị trong một chuỗi stream mà không phải tạo thêm file.

### 4.2. Anonymous class

```java
import java.util.Arrays;
import java.util.Comparator;

public class Main {
    public static void main(String[] args) {
        String[] words = {"banana", "fig", "apple"};
        Arrays.sort(words, new Comparator<String>() {         // vừa khai báo lớp, vừa tạo đối tượng
            @Override
            public int compare(String a, String b) {
                return a.length() - b.length();
            }
        });
        System.out.println(Arrays.toString(words));

        Arrays.sort(words, (a, b) -> b.length() - a.length());   // lambda: cùng ý, một dòng
        System.out.println(Arrays.toString(words));
    }
}
```

**Kết quả:**

```text
[fig, apple, banana]
[banana, apple, fig]
```

Đọc `new Comparator<String>() { ... }` là: tạo một đối tượng của một lớp **không tên**, lớp đó cài đặt `Comparator<String>`, nội dung nằm trong ngoặc nhọn. Trước Java 8 đây là cách duy nhất để "đưa một hành động" cho phương thức khác.

---

## 5. Chọn loại nào?

![Cây quyết định: dùng một lần thì lambda hoặc anonymous, cần đối tượng ngoài thì inner, còn lại static nested](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/10-choose.png)

1. Interface chỉ có **một** phương thức, dùng một lần: **lambda**.
2. Có nhiều phương thức, hoặc phải kế thừa một lớp, dùng một lần: **anonymous class**.
3. Lớp phụ trợ, không đụng tới dữ liệu của đối tượng ngoài: **static nested**.
4. Lớp phụ trợ, cần đọc dữ liệu của **đúng** đối tượng ngoài: **inner**.
5. Lớp có ý nghĩa riêng, nơi khác cũng dùng: tách ra **file riêng**.

IntelliJ có sẵn cảnh báo "Inner class may be static". Thấy nó thì gần như luôn nên nghe theo.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Inner class làm rò rỉ bộ nhớ thế nào?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static final List<Object> LONG_LIVED = new ArrayList<>();      // sống suốt chương trình

    static class Screen {
        private final byte[] image = new byte[20_000_000];         // 20 MB

        class InnerTask {
            int size() {
                return image.length;                       // có dùng tới Screen
            }
        }

        static class NestedTask {
        }

        Object inner() {
            return new InnerTask();
        }

        Object nested() {
            return new NestedTask();
        }
    }

    static long usedMb() {
        System.gc();
        Runtime rt = Runtime.getRuntime();
        return (rt.totalMemory() - rt.freeMemory()) / 1_000_000;
    }

    public static void main(String[] args) {
        long start = usedMb();
        for (int i = 0; i < 5; i++) {
            LONG_LIVED.add(new Screen().nested());
        }
        System.out.println("nested keeps more than 90 MB: " + (usedMb() - start > 90));
        for (int i = 0; i < 5; i++) {
            LONG_LIVED.add(new Screen().inner());
        }
        System.out.println("inner  keeps more than 90 MB: " + (usedMb() - start > 90));
    }
}
```

**Kết quả:**

```text
nested keeps more than 90 MB: false
inner  keeps more than 90 MB: true
```

Ta chỉ giữ lại những `Task` bé xíu, không giữ `Screen` nào. Nhưng `InnerTask` có sợi dây `this$0`, kéo theo cả `Screen` 20 MB. Bộ dọn rác thấy vẫn còn người trỏ tới nên không dọn. Thêm một chữ `static` là hết. Đây là lỗi kinh điển trong ứng dụng Android. Đọc thêm ở [Rò rỉ bộ nhớ](../jvm/05-memory-leaks.md).

### 6.2. this trong inner class là ai?

```java
public class Main {
    String name = "outer";

    class Inner {
        String name = "inner";

        void show(String name) {
            System.out.println(name + " " + this.name + " " + Main.this.name);
        }
    }

    public static void main(String[] args) {
        new Main().new Inner().show("parameter");
    }
}
```

**Kết quả:**

```text
parameter inner outer
```

`this` là đối tượng trong cùng. Muốn gọi đối tượng ngoài thì viết `TênLớpNgoài.this`.

### 6.3. Lambda có phải chỉ là cách viết gọn của anonymous class?

**Không hẳn.** Ba khác biệt:

| | Anonymous class | Lambda |
| :--- | :--- | :--- |
| `this` là | Đối tượng của lớp vô danh | Đối tượng **bên ngoài** |
| Cài đặt được | Interface nhiều phương thức, hoặc kế thừa lớp | Chỉ interface có **một** phương thức |
| Có thuộc tính riêng | Có | Không |
| Tạo file `.class` | Có, tên `Main$1.class` | Không |

### 6.4. Vì sao biến cục bộ phải "effectively final"?

Lớp local, anonymous và lambda **chép** giá trị của biến cục bộ mang theo, vì biến đó biến mất khi phương thức kết thúc. Nếu biến còn đổi được thì hai bản sẽ lệch nhau, nên Java cấm. Thuộc tính của đối tượng ngoài thì không bị cấm, vì được đọc qua sợi dây.

### 6.5. Lớp ngoài có static được không?

Lớp ở ngoài cùng **không** đặt `static` được, và cũng không cần: nó đã độc lập rồi. Chỉ lớp lồng mới có lựa chọn đó.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. this trong hai cách viết

```java
public class Main {
    @Override
    public String toString() {
        return "Main";
    }

    void run() {
        Runnable a = new Runnable() {
            @Override
            public void run() {
                System.out.println("anonymous: " + this.toString().startsWith("Main$1"));
            }
        };
        Runnable b = () -> System.out.println("lambda: " + this);
        a.run();
        b.run();
    }

    public static void main(String[] args) {
        new Main().run();
    }
}
```

**Kết quả:**

```text
anonymous: true
lambda: Main
```

### 7.2. Mỗi đối tượng ngoài một trạng thái

```java
public class Main {
    private int count = 0;

    class Button {
        void click() {
            count++;
        }
    }

    public static void main(String[] args) {
        Main a = new Main();
        Main b = new Main();
        Button x = a.new Button();
        Button y = a.new Button();
        x.click();
        y.click();
        b.new Button().click();
        System.out.println(a.count + " " + b.count);
    }
}
```

**Kết quả:**

```text
2 1
```

`x` và `y` cùng nối tới `a`, nên cùng tăng một `count`.

### 7.3. Khối khởi tạo lạ mắt

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>() {{
            add("a");
            add("b");
        }};
        System.out.println(list + " " + (list.getClass() == ArrayList.class));
    }
}
```

**Kết quả:**

```text
[a, b] false
```

Đây là "double brace initialization": một lớp vô danh kế thừa `ArrayList`, bên trong có một khối khởi tạo. Trông gọn, nhưng tạo thêm một lớp mỗi chỗ dùng, và có thể giữ sợi dây tới đối tượng ngoài. Dùng `List.of("a", "b")`.

---

## 8. Ví dụ tổng hợp: Builder và Iterator

Hai chỗ mà lớp lồng nhau thật sự tỏa sáng, trong cùng một lớp `Menu` (học kỹ về Builder ở [bài Builder](../../design-patterns/creational/03-builder.md)):

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.NoSuchElementException;

class Menu implements Iterable<Menu.Dish> {
    record Dish(String name, int price, boolean soldOut) {          // tự động static
    }

    private final String title;
    private final List<Dish> dishes;

    private Menu(Builder b) {                                       // chỉ Builder tạo được
        this.title = b.title;
        this.dishes = List.copyOf(b.dishes);
    }

    static Builder named(String title) {
        return new Builder(title);
    }

    static class Builder {                                          // static: chưa có Menu nào để gắn vào
        private final String title;
        private final List<Dish> dishes = new ArrayList<>();

        private Builder(String title) {
            this.title = title;
        }

        Builder dish(String name, int price) {
            dishes.add(new Dish(name, price, false));
            return this;
        }

        Builder soldOut(String name, int price) {
            dishes.add(new Dish(name, price, true));
            return this;
        }

        Menu build() {
            if (dishes.isEmpty()) {
                throw new IllegalStateException("Empty menu");
            }
            return new Menu(this);
        }
    }

    private class AvailableIterator implements Iterator<Dish> {     // inner: cần đọc dishes của đúng Menu này
        private int next = advance(0);

        private int advance(int from) {
            int i = from;
            while (i < dishes.size() && dishes.get(i).soldOut()) {
                i++;
            }
            return i;
        }

        @Override
        public boolean hasNext() {
            return next < dishes.size();
        }

        @Override
        public Dish next() {
            if (!hasNext()) {
                throw new NoSuchElementException();
            }
            Dish d = dishes.get(next);
            next = advance(next + 1);
            return d;
        }
    }

    @Override
    public Iterator<Dish> iterator() {
        return new AvailableIterator();
    }

    String title() {
        return title;
    }
}

public class Main {
    public static void main(String[] args) {
        Menu menu = Menu.named("Lunch")
                .dish("Pho", 45_000)
                .soldOut("Bun cha", 50_000)
                .dish("Com tam", 40_000)
                .build();
        System.out.println(menu.title());
        for (Menu.Dish d : menu) {
            System.out.println("- " + d.name() + " " + d.price());
        }
    }
}
```

**Kết quả:**

```text
Lunch
- Pho 45000
- Com tam 40000
```

Ba lớp lồng, ba lý do: `Dish` là dữ liệu thuần nên là `record`. `Builder` tồn tại **trước khi** có `Menu` nên bắt buộc `static`. `AvailableIterator` cần đọc `dishes` của đúng menu đang duyệt nên là inner, và `private` vì bên ngoài chỉ cần biết nó là một [Iterator](../collections/17-iterator.md).

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên `static` ở lớp lồng không cần đối tượng ngoài | Tốn bộ nhớ, có thể rò rỉ. Mặc định thêm `static` |
| 2 | `new Inner()` trong `main` | "non-static variable this cannot be referenced". Viết `outer.new Inner()` hoặc thêm `static` |
| 3 | Jackson không đọc được JSON vào lớp lồng | Inner class không tạo được khi chưa có đối tượng ngoài. Thêm `static` |
| 4 | Sửa biến cục bộ bên trong lambda hay lớp vô danh | Không biên dịch. Biến phải effectively final |
| 5 | Dùng `this` trong lớp vô danh, tưởng là đối tượng ngoài | Viết `Outer.this` |
| 6 | Dùng `new ArrayList<>() {{ add(...); }}` | Sinh lớp thừa. Dùng `List.of` |
| 7 | Lồng ba bốn tầng | Không ai đọc nổi. Tách ra |
| 8 | Lớp lồng `public` mà cả dự án dùng | Nó xứng đáng có file riêng |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Bốn loại: **static nested**, **inner**, **local**, **anonymous**.
> - Static nested độc lập. Inner giữ sợi dây `this$0` tới đối tượng ngoài.
> - Mặc định thêm **`static`**. Bỏ đi chỉ khi thật sự cần dữ liệu của đối tượng ngoài.
> - Tạo inner từ bên ngoài: `outer.new Inner()`. Gọi đối tượng ngoài: `Outer.this`.
> - `record`, `enum`, `interface` lồng thì tự là `static`.
> - Interface một phương thức thì dùng **lambda** thay cho anonymous class.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Thêm static hay không?

Với mỗi lớp lồng, trả lời nên để `static` hay không:

1. `Node` trong `LinkedList` tự viết, chứa `value` và `next`.
2. `Seat` trong `Bus`, có phương thức `busPlate()` trả về biển số của xe chứa nó.
3. `Address` trong `Customer`, chứa `street`, `city`.
4. `Builder` của `Pizza`.

<details>
<summary><b>Gợi ý</b></summary>

Lớp nào có đọc thuộc tính của **đối tượng** ngoài?

</details>

<details>
<summary><b>Lời giải</b></summary>

| Lớp | `static`? | Vì sao |
| :--- | :---: | :--- |
| `Node` | Có | Không đụng tới danh sách. Hàng triệu nút mà mỗi nút thêm một sợi dây thì rất phí |
| `Seat` | Không | Cần biển số của đúng chiếc xe chứa nó |
| `Address` | Có | Chỉ là dữ liệu. Nên là `record` |
| `Builder` | Có | Có trước khi `Pizza` tồn tại |

</details>

### 11.2. Vừa: Đếm ngược

Viết lớp `Countdown` nhận số `from`, cài đặt `Iterable<Integer>`, duyệt từ `from` về 1. Dùng anonymous class cho Iterator.

**Kết quả cần in ra** cho `new Countdown(3)`, duyệt hai lần:

```text
3 2 1
3 2 1
```

<details>
<summary><b>Gợi ý</b></summary>

`iterator()` trả về `new Iterator<>() { private int current = from; ... }`. Lambda không dùng được vì `Iterator` có hai phương thức và cần biến riêng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Iterator;
import java.util.NoSuchElementException;

class Countdown implements Iterable<Integer> {
    private final int from;

    Countdown(int from) {
        this.from = from;
    }

    @Override
    public Iterator<Integer> iterator() {
        return new Iterator<>() {
            private int current = from;

            @Override
            public boolean hasNext() {
                return current > 0;
            }

            @Override
            public Integer next() {
                if (!hasNext()) {
                    throw new NoSuchElementException();
                }
                return current--;
            }
        };
    }
}

public class Main {
    public static void main(String[] args) {
        Countdown c = new Countdown(3);
        for (int round = 0; round < 2; round++) {
            StringBuilder sb = new StringBuilder();
            for (int n : c) {
                sb.append(n).append(' ');
            }
            System.out.println(sb.toString().strip());
        }
    }
}
```

Mỗi lần gọi `iterator()` là một đối tượng mới với `current` riêng, nên duyệt lại được từ đầu.

</details>

### 11.3. Khó: Tìm chỗ rò rỉ

Ứng dụng chạy vài giờ thì hết bộ nhớ. Tìm nguyên nhân và sửa.

```java
class ReportPage {
    private final byte[] data = new byte[50_000_000];

    void open(java.util.Timer timer) {
        timer.schedule(new java.util.TimerTask() {
            @Override
            public void run() {
                System.out.println("ping");
            }
        }, 0, 60_000);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`timer` sống suốt chương trình và giữ mọi `TimerTask`. Mỗi `TimerTask` ở đây giữ cái gì?

</details>

<details>
<summary><b>Lời giải</b></summary>

Lớp vô danh viết trong phương thức thường có thể giữ sợi dây tới `ReportPage`. (Từ Java 18, `javac` bỏ sợi dây này nếu thân lớp không dùng tới đối tượng ngoài, nhưng chỉ cần thêm một dòng đọc `data` là nó quay lại.) `timer` giữ task, task giữ trang, trang giữ 50 MB. Người dùng mở trang 100 lần là 5 GB, chưa kể 100 lần "ping" mỗi phút.

Sửa hai việc:

```java
class ReportPage implements AutoCloseable {
    private final byte[] data = new byte[50_000_000];
    private java.util.TimerTask task;

    private static class PingTask extends java.util.TimerTask {      // static: không có dây
        @Override
        public void run() {
            System.out.println("ping");
        }
    }

    void open(java.util.Timer timer) {
        task = new PingTask();
        timer.schedule(task, 0, 60_000);
    }

    @Override
    public void close() {
        task.cancel();                                               // đóng trang thì hủy
    }
}
```

Quan trọng nhất là `close()`: có đăng ký thì phải có hủy đăng ký.

</details>

---

## 12. Câu hỏi ôn tập

### Bốn loại

<details>
<summary><b>Câu 1:</b> Kể bốn loại lớp lồng nhau?</summary>

Static nested, inner, local và anonymous. Ba loại sau không có từ `static` nên có thể gắn với một đối tượng bên ngoài.

</details>

<details>
<summary><b>Câu 2:</b> Khác biệt cốt lõi giữa static nested và inner class?</summary>

Inner class giữ một tham chiếu ẩn tới đối tượng ngoài và chỉ tạo được khi có đối tượng đó. Static nested thì độc lập.

</details>

<details>
<summary><b>Câu 3:</b> Mặc định nên chọn loại nào?</summary>

Static nested. Chỉ bỏ `static` khi cần đọc dữ liệu của đúng đối tượng ngoài.

</details>

<details>
<summary><b>Câu 4:</b> Tạo static nested từ bên ngoài thế nào?</summary>

`new Order.Item("tea", 30000)`. Không cần có `Order` nào.

</details>

<details>
<summary><b>Câu 5:</b> Tạo inner class từ bên ngoài thế nào?</summary>

`playlist.new Player()`. Phải nói rõ thuộc về đối tượng nào.

</details>

<details>
<summary><b>Câu 6:</b> Lớp ngoài có truy cập được thuộc tính <code>private</code> của lớp lồng không?</summary>

Có, và ngược lại cũng được. Chúng được coi là cùng một nhà.

</details>

<details>
<summary><b>Câu 7:</b> <code>record</code> khai báo bên trong lớp khác có cần viết <code>static</code> không?</summary>

Không, nó tự là `static`. `enum` và `interface` lồng cũng vậy.

</details>

<details>
<summary><b>Câu 8:</b> Local class là gì?</summary>

Lớp khai báo trong thân phương thức, chỉ dùng được ở đó. Ngày nay hay gặp nhất ở dạng local record.

</details>

<details>
<summary><b>Câu 9:</b> Anonymous class là gì?</summary>

Lớp không tên, vừa khai báo vừa tạo một đối tượng duy nhất: `new Comparator<String>() { ... }`.

</details>

<details>
<summary><b>Câu 10:</b> Lớp ngoài cùng có đặt <code>static</code> được không?</summary>

Không. Nó vốn đã độc lập nên từ đó vô nghĩa.

</details>

### Bên trong

<details>
<summary><b>Câu 11:</b> <code>this$0</code> là gì?</summary>

Thuộc tính ẩn mà trình biên dịch thêm vào inner class, chứa địa chỉ đối tượng ngoài. Dùng `javap -p` là thấy.

</details>

<details>
<summary><b>Câu 12:</b> Lớp lồng được biên dịch thành file tên gì?</summary>

`Outer$Inner.class`. Lớp vô danh thì đánh số: `Outer$1.class`.

</details>

<details>
<summary><b>Câu 13:</b> Trong inner class, <code>this</code> và <code>Outer.this</code> là ai?</summary>

`this` là đối tượng của inner class, `Outer.this` là đối tượng ngoài mà nó gắn vào.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao biến cục bộ dùng trong lớp vô danh phải effectively final?</summary>

Giá trị được chép vào đối tượng. Nếu biến còn đổi thì hai bản lệch nhau, nên Java cấm.

</details>

<details>
<summary><b>Câu 15:</b> Hai <code>Button</code> tạo từ cùng một <code>Main</code> có dùng chung <code>count</code> của <code>Main</code> không?</summary>

Có, vì cả hai cùng nối tới một đối tượng ngoài.

</details>

### Rò rỉ bộ nhớ

<details>
<summary><b>Câu 16:</b> Vì sao inner class có thể gây rò rỉ bộ nhớ?</summary>

Ai giữ đối tượng inner thì gián tiếp giữ luôn đối tượng ngoài, dù không dùng tới. Bộ dọn rác không dọn được.

</details>

<details>
<summary><b>Câu 17:</b> Khi nào điều đó thành vấn đề thật?</summary>

Khi đối tượng inner được đưa cho thứ sống lâu: danh sách `static`, bộ hẹn giờ, luồng chạy nền, nơi đăng ký sự kiện.

</details>

<details>
<summary><b>Câu 18:</b> Sửa thế nào?</summary>

Đổi thành static nested, và hủy đăng ký khi không cần nữa.

</details>

<details>
<summary><b>Câu 19:</b> Double brace initialization là gì, có nên dùng không?</summary>

`new ArrayList<>() {{ add("a"); }}`, một lớp vô danh kế thừa `ArrayList`. Không nên, dùng `List.of`.

</details>

### Lambda

<details>
<summary><b>Câu 20:</b> Khi nào lambda thay được anonymous class?</summary>

Khi interface chỉ có một phương thức trừu tượng và không cần trạng thái riêng.

</details>

<details>
<summary><b>Câu 21:</b> <code>this</code> trong lambda khác gì trong anonymous class?</summary>

Trong lambda, `this` là đối tượng bên ngoài. Trong lớp vô danh, `this` là chính đối tượng vô danh.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao Iterator thường viết bằng anonymous class chứ không phải lambda?</summary>

`Iterator` có hai phương thức bắt buộc và cần nhớ vị trí hiện tại.

</details>

<details>
<summary><b>Câu 23:</b> Lambda có thể kế thừa một abstract class không?</summary>

Không. Chỉ interface có một phương thức. Abstract class thì phải dùng lớp vô danh hoặc lớp có tên.

</details>

### Vận dụng

<details>
<summary><b>Câu 24:</b> Vì sao <code>Builder</code> phải là static nested?</summary>

Nó tồn tại trước khi đối tượng ngoài được tạo ra, nên không có gì để gắn vào.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao <code>Node</code> trong danh sách liên kết nên là static?</summary>

Nút không cần biết danh sách chứa nó. Mỗi nút bớt được một tham chiếu, nhân với hàng triệu nút là đáng kể.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao <code>Itr</code> trong <code>ArrayList</code> lại là inner class?</summary>

Nó phải đọc mảng và số phần tử của đúng danh sách đang duyệt.

</details>

<details>
<summary><b>Câu 27:</b> Jackson báo lỗi không tạo được lớp lồng khi đọc JSON, vì sao?</summary>

Lớp đó là inner class, không tạo được nếu thiếu đối tượng ngoài. Thêm `static` hoặc đổi thành `record`.

</details>

<details>
<summary><b>Câu 28:</b> Lỗi "non-static variable this cannot be referenced from a static context" ở dòng <code>new Inner()</code> nghĩa là gì?</summary>

Bạn tạo inner class trong `main`, nơi không có đối tượng ngoài. Thêm `static` cho lớp lồng, hoặc tạo đối tượng ngoài trước.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào nên tách lớp lồng ra file riêng?</summary>

Khi nơi khác cũng cần dùng, khi nó dài, hoặc khi nó có ý nghĩa độc lập.

</details>

<details>
<summary><b>Câu 30:</b> Khi nào đặt lớp lồng là <code>private</code>?</summary>

Khi nó chỉ là chi tiết bên trong. Bên ngoài chỉ nên biết interface mà nó cài đặt.

</details>

---

| [« Bài 9: Tính trừu tượng](./09-abstraction.md) | [Về đầu trang](#bài-10-lớp-lồng-nhau-nested-classes) | [Bài 11: Enum »](./11-enum.md) |
| :--- | :---: | ---: |
