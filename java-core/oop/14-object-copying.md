# Bài 14: Sao chép đối tượng (Object Copying)

> **Java Core · OOP · Bài 14/15**
>
> Bạn nhân bản một đơn hàng cũ để khách sửa rồi đặt lại. Khách sửa đơn mới, và... **đơn cũ cũng đổi theo**. Bạn đã sao chép, nhưng chép **nông**. Bài này cho bạn thấy ba mức sao chép, vì sao `clone()` của Java bị chê suốt hai mươi năm, và nên dùng cách nào trong dự án thật.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt gán, sao chép nông và sao chép sâu
- [x] Viết copy constructor và phương thức `copyOf`
- [x] Hiểu `clone()` và `Cloneable`, đủ để đọc code cũ và trả lời phỏng vấn
- [x] Sao chép danh sách, `Map` và cấu trúc lồng nhau
- [x] Biết khi nào **không cần** sao chép gì cả

**Bản đồ bài học:**

```mermaid
mindmap
  root((Sao chép))
    Ba mức
      Gán
      Nông
      Sâu
    Cách làm
      Copy constructor
      copyOf
      clone
      Qua JSON
    Collection
      new ArrayList
      List.copyOf
      Từng phần tử
    Khỏi sao chép
      Đối tượng bất biến
    Dùng khi
      Bảo vệ dữ liệu
      Chụp lại trạng thái
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **chìa khóa nhà**. Gán là đánh thêm chìa của cùng một nhà. Chép nông là xây nhà mới nhưng **dùng chung cái tủ lạnh** với nhà cũ. Chép sâu là nhà mới, đồ cũng mới.
> 2. Khi dạy, vẽ ô vuông và mũi tên. Sai hay đúng nhìn hình là thấy, đừng cãi bằng lời.
> 3. Mỗi khi định sao chép, hỏi trước: *thứ này có sửa được không?* Không sửa được thì dùng chung, khỏi chép.

> [!NOTE]
> **Kiến thức cần có trước:** [Lớp và đối tượng](./01-class-and-object.md) phần bộ nhớ, [Truyền tham trị](../basics/06-pass-by-value.md), [Đóng gói](./02-encapsulation.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Ba mức, nhìn tận mắt](#1-ba-mức-nhìn-tận-mắt)
2. [Copy constructor](#2-copy-constructor)
3. [Chép sâu tới đâu là đủ?](#3-chép-sâu-tới-đâu-là-đủ)
4. [clone() và Cloneable](#4-clone-và-cloneable)
5. [Sao chép collection](#5-sao-chép-collection)
6. [Khỏi phải sao chép](#6-khỏi-phải-sao-chép)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Ví dụ tổng hợp: lưu nháp và hoàn tác](#8-ví-dụ-tổng-hợp-lưu-nháp-và-hoàn-tác)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Hai vợ chồng anh Tư thuê nhà. Tới ngày ra riêng, ba người con làm ba kiểu.

**Con cả** xin cha mẹ thêm một **chìa khóa**. "Con có nhà rồi!" Thật ra vẫn là nhà cũ. Con sơn tường tím thì cha mẹ về cũng thấy tường tím.

**Con giữa** xây hẳn một căn nhà mới, y hệt nhà cha mẹ. Chỉ có điều để tiết kiệm, trong bếp đặt tờ giấy ghi: *"tủ lạnh: xem bên nhà cha mẹ"*. Con dọn sạch tủ lạnh, tối đó cha mẹ mở tủ, không còn gì.

**Con út** xây nhà mới, mua tủ lạnh mới, đồ trong tủ cũng mua mới. Từ đó hai nhà không ai ảnh hưởng ai.

- Con cả là phép **gán**: `b = a`.
- Con giữa là **sao chép nông** (shallow copy): vỏ mới, bên trong dùng chung.
- Con út là **sao chép sâu** (deep copy): mới hoàn toàn.

Còn cái **đồng hồ treo tường** thì sao? Nó chỉ để xem giờ, không ai chỉnh được. Dùng chung một cái cũng chẳng sao. Đó là **đối tượng bất biến**.

![Ba người con: thêm chìa khóa, nhà mới dùng chung tủ lạnh, nhà mới đồ mới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/14-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Tham chiếu** | Địa chỉ của đối tượng | Chìa khóa nhà |
| **Shallow copy (nông)** | Đối tượng mới, các thứ bên trong dùng chung | Nhà mới, chung tủ lạnh |
| **Deep copy (sâu)** | Đối tượng mới, bên trong cũng mới | Nhà mới, đồ mới |
| **Copy constructor** | Constructor nhận một đối tượng cùng loại để chép | Bản vẽ "xây y như nhà kia" |
| **Defensive copy** | Chép để không ai sửa được bản của mình | Giữ bản photo, trả bản gốc |
| **Bất biến** | Không sửa được sau khi tạo | Đồng hồ treo tường |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Nhận ra lỗi chép nông, viết copy constructor |
| **Lần hai** | 5, 6, 8 | Sao chép collection và cấu trúc lồng nhau trong dự án |
| **Khi ôn phỏng vấn** | 4, 7 | Trả lời câu hỏi về `clone()` và `Cloneable` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Ba mức, nhìn tận mắt

```java
import java.util.ArrayList;
import java.util.List;

class Order {
    String customer;
    List<String> items;

    Order(String customer, List<String> items) {
        this.customer = customer;
        this.items = items;
    }

    @Override
    public String toString() {
        return customer + items;
    }
}

public class Main {
    public static void main(String[] args) {
        Order original = new Order("An", new ArrayList<>(List.of("tea")));

        Order assigned = original;                                                      // gán
        Order shallow = new Order(original.customer, original.items);                   // nông
        Order deep = new Order(original.customer, new ArrayList<>(original.items));     // sâu

        original.customer = "Binh";
        original.items.add("cake");

        System.out.println("assigned " + assigned);
        System.out.println("shallow  " + shallow);
        System.out.println("deep     " + deep);
    }
}
```

**Kết quả:**

```text
assigned Binh[tea, cake]
shallow  An[tea, cake]
deep     An[tea]
```

![Gán: hai mũi tên một đối tượng. Nông: hai đối tượng chung danh sách. Sâu: tách rời hoàn toàn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/14-levels.png)

Bản nông là bản **nguy hiểm nhất** vì trông như đúng: tên khách không đổi theo, nên ai cũng tưởng đã tách rời. Danh sách món thì vẫn dính nhau.

Vì sao `customer` không sao? Vì `String` bất biến: `original.customer = "Binh"` là **đổi mũi tên**, không phải sửa chữ bên trong.

---

## 2. Copy constructor

Cách rõ ràng nhất, nên dùng mặc định:

```java
import java.util.ArrayList;
import java.util.List;

class Item {
    private final String name;
    private int quantity;

    Item(String name, int quantity) {
        this.name = name;
        this.quantity = quantity;
    }

    Item(Item other) {                                  // copy constructor
        this(other.name, other.quantity);
    }

    void add(int n) {
        quantity += n;
    }

    @Override
    public String toString() {
        return name + "x" + quantity;
    }
}

class Order {
    private final String customer;
    private final List<Item> items;

    Order(String customer, List<Item> items) {
        this.customer = customer;
        this.items = items;
    }

    Order(Order other) {
        this(other.customer, copyItems(other.items));
    }

    private static List<Item> copyItems(List<Item> items) {
        List<Item> result = new ArrayList<>();
        for (Item i : items) {
            result.add(new Item(i));                    // chép TỪNG món
        }
        return result;
    }

    Item first() {
        return items.get(0);
    }

    @Override
    public String toString() {
        return customer + items;
    }
}

public class Main {
    public static void main(String[] args) {
        Order old = new Order("An", new ArrayList<>(List.of(new Item("tea", 1))));
        Order reorder = new Order(old);
        reorder.first().add(5);
        System.out.println(old + " " + reorder);
    }
}
```

**Kết quả:**

```text
An[teax1] An[teax6]
```

Mỗi lớp tự biết cách chép mình, lớp ngoài gọi lớp trong. Nếu viết `new ArrayList<>(items)` thì danh sách mới nhưng các `Item` vẫn chung, `old` sẽ thành `teax6`.

Muốn tên rõ hơn thì viết phương thức `static Order copyOf(Order other)`, giống `List.copyOf`, `Set.copyOf` của JDK.

---

## 3. Chép sâu tới đâu là đủ?

Đi từng trường, hỏi một câu:

| Trường | Sửa được bên trong không? | Cần chép không? |
| :--- | :---: | :--- |
| `int`, `double`, `boolean` | | Không, giá trị tự được chép |
| `String`, `Integer`, `BigDecimal`, `LocalDate`, enum, record bất biến | Không | **Không**, dùng chung an toàn |
| `List`, `Map`, `Set`, mảng | Có | Có, và xét tiếp từng phần tử |
| `Date`, `StringBuilder`, lớp của bạn có setter | Có | Có |
| Thứ dùng chung có chủ ý: `Customer` của đơn hàng, service, logger | | **Không** |

Dòng cuối hay bị quên. Nhân bản đơn hàng **không** có nghĩa là nhân bản luôn khách hàng. Đơn mới vẫn của **chính** khách đó. "Sâu" không phải là chép tất cả, mà là chép **những gì thuộc về đối tượng này**.

---

## 4. clone() và Cloneable

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 4.1. Nó hoạt động thế nào

```java
import java.util.ArrayList;
import java.util.List;

class Cart implements Cloneable {                       // 1. phải ghi interface này
    String owner;
    List<String> items = new ArrayList<>();

    Cart(String owner) {
        this.owner = owner;
    }

    @Override
    public Cart clone() {                               // 2. ghi đè, nới thành public
        try {
            Cart copy = (Cart) super.clone();           // 3. chép từng trường: NÔNG
            copy.items = new ArrayList<>(items);        // 4. tự tay chép sâu phần cần thiết
            return copy;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);                // không thể xảy ra
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Cart a = new Cart("An");
        a.items.add("tea");
        Cart b = a.clone();
        b.items.add("cake");
        System.out.println(a.items + " " + b.items);
    }
}
```

**Kết quả:**

```text
[tea] [tea, cake]
```

### 4.2. Vì sao bị chê?

1. `Cloneable` là interface **rỗng**, không có phương thức `clone` nào. Nó chỉ là một cái cờ: có cờ thì `Object.clone()` làm việc, không có thì ném lỗi.
2. `Object.clone()` là `protected` và ném checked exception, dùng rất vướng.
3. Nó chép **nông**, dễ quên bước 4.
4. Nó tạo đối tượng mà **không chạy constructor**, nên bỏ qua mọi kiểm tra.
5. Trường `final` thì không gán lại được ở bước 4.

Chính các tác giả Java cũng khuyên tránh. Ngoại lệ duy nhất đáng dùng: **mảng**. `arr.clone()` gọn, nhanh, đúng kiểu.

---

## 5. Sao chép collection

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        List<String> a = new ArrayList<>(List.of("tea"));
        List<String> editable = new ArrayList<>(a);        // bản sao sửa được
        List<String> frozen = List.copyOf(a);              // bản sao không sửa được
        List<String> view = java.util.Collections.unmodifiableList(a);   // KHÔNG phải bản sao
        a.add("cake");
        System.out.println(editable + " " + frozen + " " + view);

        Map<String, List<Integer>> scores = new TreeMap<>();
        scores.put("An", new ArrayList<>(List.of(9)));
        Map<String, List<Integer>> shallow = new TreeMap<>(scores);
        Map<String, List<Integer>> deep = new TreeMap<>();
        scores.forEach((k, v) -> deep.put(k, new ArrayList<>(v)));
        scores.get("An").add(10);
        System.out.println(shallow + " " + deep);
    }
}
```

**Kết quả:**

```text
[tea] [tea] [tea, cake]
{An=[9, 10]} {An=[9]}
```

| Cách | Bản mới? | Sửa được? | Thấy thay đổi của gốc? |
| :--- | :---: | :---: | :---: |
| `new ArrayList<>(a)` | Có | Có | Không |
| `List.copyOf(a)` | Có | Không | Không |
| `Collections.unmodifiableList(a)` | **Không** | Không | **Có** |

Cả ba đều **nông**: các phần tử vẫn dùng chung. Phần tử bất biến thì không sao.

---

## 6. Khỏi phải sao chép

Bản sao tốt nhất là bản sao **không cần làm**. Đối tượng bất biến thì chia cho ai cũng được:

```java
import java.util.List;

public class Main {
    record Item(String name, int quantity) {
        Item withQuantity(int q) {
            return new Item(name, q);
        }
    }

    record Order(String customer, List<Item> items) {
        Order {
            items = List.copyOf(items);
        }

        Order withItems(List<Item> newItems) {
            return new Order(customer, newItems);
        }
    }

    public static void main(String[] args) {
        Order old = new Order("An", List.of(new Item("tea", 1), new Item("cake", 2)));
        Order reorder = old.withItems(old.items().stream()
                .map(i -> i.name().equals("tea") ? i.withQuantity(6) : i)
                .toList());
        System.out.println(old);
        System.out.println(reorder);
        System.out.println(old.items().get(1) == reorder.items().get(1));      // cake dùng chung, vẫn an toàn
    }
}
```

**Kết quả:**

```text
Order[customer=An, items=[Item[name=tea, quantity=1], Item[name=cake, quantity=2]]]
Order[customer=An, items=[Item[name=tea, quantity=6], Item[name=cake, quantity=2]]]
true
```

`cake` là cùng một đối tượng ở cả hai đơn. Không ai sửa được nó nên không ai làm hỏng của ai. Vừa an toàn, vừa **ít tốn bộ nhớ hơn** chép sâu.

![Hai đơn hàng dùng chung món cake bất biến, chỉ món tea là khác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/14-sharing.png)

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Sao chép phòng thủ (defensive copy)

Chép ở **hai cửa**: cửa vào (constructor, setter) và cửa ra (getter), để không ai giữ được mũi tên vào danh sách bên trong. Chi tiết và ví dụ ở [Đóng gói mục 6](./02-encapsulation.md#6-đóng-gói-thuộc-tính-kiểu-tham-chiếu).

### 7.2. Chép bằng JSON hay serialization

`mapper.readValue(mapper.writeValueAsString(order), Order.class)` chép sâu mọi thứ trong một dòng. Đổi lại: chậm hơn nhiều, mất những trường bị đánh dấu bỏ qua, vỡ khi có vòng tròn tham chiếu. Chỉ hợp với kiểm thử hoặc dữ liệu cấu hình.

### 7.3. BeanUtils.copyProperties và MapStruct

Trong dự án Spring, `BeanUtils.copyProperties(entity, dto)` chép các thuộc tính **trùng tên**, và chép **nông**. Đổi tên một trường là nó im lặng bỏ qua. MapStruct sinh code lúc biên dịch, an toàn hơn. Dự án nhỏ thì tự viết phương thức `from(entity)` trong record DTO là rõ nhất.

### 7.4. Nhân bản entity JPA

Chép entity thì phải **bỏ `id`**, nếu không, lưu xuống là ghi đè bản cũ. Và cẩn thận với quan hệ: chép `OrderItem` nhưng giữ nguyên `Product`.

### 7.5. Đối tượng trỏ vòng

`Parent` trỏ `Child`, `Child` trỏ lại `Parent`. Chép sâu ngây thơ sẽ gọi nhau mãi tới `StackOverflowError`. Cách xử lý: truyền theo một `Map` từ bản gốc sang bản đã chép, gặp lại thì lấy ra dùng.

---

## 8. Ví dụ tổng hợp: lưu nháp và hoàn tác

Trình soạn thực đơn cho phép sửa thoải mái, bấm "lưu mốc", rồi quay về mốc bất kỳ. Mốc phải **độc lập** với bản đang sửa.

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;

class Dish {
    private final String name;
    private int price;

    Dish(String name, int price) {
        this.name = name;
        this.price = price;
    }

    Dish(Dish other) {
        this(other.name, other.price);
    }

    void price(int price) {
        this.price = price;
    }

    @Override
    public String toString() {
        return name + " " + price;
    }
}

class MenuEditor {
    private List<Dish> dishes = new ArrayList<>();
    private final Deque<List<Dish>> history = new ArrayDeque<>();

    void add(String name, int price) {
        dishes.add(new Dish(name, price));
    }

    void changePrice(int index, int price) {
        dishes.get(index).price(price);
    }

    void checkpoint() {
        history.push(deepCopy(dishes));             // chụp lại, tách rời hoàn toàn
    }

    void restore() {
        if (!history.isEmpty()) {
            dishes = history.pop();
        }
    }

    private static List<Dish> deepCopy(List<Dish> source) {
        List<Dish> copy = new ArrayList<>(source.size());
        source.forEach(d -> copy.add(new Dish(d)));
        return copy;
    }

    @Override
    public String toString() {
        return dishes.toString();
    }
}

public class Main {
    public static void main(String[] args) {
        MenuEditor editor = new MenuEditor();
        editor.add("Pho", 45_000);
        editor.checkpoint();
        editor.changePrice(0, 99_000);
        editor.add("Mistake", 1);
        System.out.println(editor);
        editor.restore();
        System.out.println(editor);
    }
}
```

**Kết quả:**

```text
[Pho 99000, Mistake 1]
[Pho 45000]
```

Đổi `deepCopy` thành `new ArrayList<>(source)` rồi chạy lại: món "Mistake" biến mất đúng ý, nhưng giá phở vẫn là 99.000. Lỗi chép nông **luôn đúng một nửa**, vì vậy mới khó phát hiện.

---

## 9. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 9.1. Danh sách chứa mảng

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<int[]> a = new ArrayList<>();
        a.add(new int[]{1});
        List<int[]> b = new ArrayList<>(a);
        b.get(0)[0] = 9;
        b.add(new int[]{2});
        System.out.println(Arrays.toString(a.get(0)) + " " + a.size() + " " + b.size());
    }
}
```

**Kết quả:**

```text
[9] 1 2
```

Danh sách tách rời (kích thước khác nhau), mảng bên trong thì chung.

### 9.2. Quên implements Cloneable

```java
public class Main {
    static class Box {
        Object copy() throws CloneNotSupportedException {
            return super.clone();
        }
    }

    public static void main(String[] args) {
        try {
            new Box().copy();
        } catch (CloneNotSupportedException e) {
            System.out.println("not cloneable: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
not cloneable: Main$Box
```

### 9.3. Đổi trường String

```java
public class Main {
    static class User implements Cloneable {
        String name = "An";
        StringBuilder note = new StringBuilder("hi");

        User copy() {
            try {
                return (User) super.clone();
            } catch (CloneNotSupportedException e) {
                throw new AssertionError(e);
            }
        }
    }

    public static void main(String[] args) {
        User a = new User();
        User b = a.copy();
        b.name = "Binh";
        b.note.append("!");
        System.out.println(a.name + " " + a.note);
    }
}
```

**Kết quả:**

```text
An hi!
```

`name` là đổi mũi tên của riêng `b`. `note` là đi vào đối tượng chung.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Tưởng `b = a` là sao chép | Vẫn là một đối tượng |
| 2 | `new ArrayList<>(items)` rồi sửa từng phần tử | Phần tử dùng chung. Chép từng phần tử |
| 3 | `super.clone()` rồi thôi | Bản nông. Chép tiếp trường sửa được |
| 4 | Tưởng `unmodifiableList` là bản sao | Gốc đổi là nó đổi. Dùng `List.copyOf` |
| 5 | Chép sâu cả khách hàng, sản phẩm | Tạo ra bản trùng vô nghĩa. Chỉ chép thứ thuộc về mình |
| 6 | Chép entity mà giữ `id` | Ghi đè bản cũ trong database |
| 7 | Thêm trường mới mà quên thêm vào copy constructor | Bản sao thiếu dữ liệu. Viết test so sánh |
| 8 | Chép sâu trong vòng lặp nóng | Tốn bộ nhớ. Chuyển sang bất biến |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Gán**: thêm một biến cùng chỉ. **Nông**: vỏ mới, ruột chung. **Sâu**: tách rời.
> - Mặc định viết **copy constructor** hoặc `copyOf`.
> - Trường bất biến (`String`, `LocalDate`, record) thì khỏi chép.
> - `clone()` chép nông, không chạy constructor, thiết kế dở. Chỉ dùng cho **mảng**.
> - `new ArrayList<>(x)` và `List.copyOf(x)` đều nông.
> - Dùng đối tượng bất biến thì hầu như không cần chép sâu nữa.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Nông hay sâu?

Với `class Team { String name; int[] scores; List<Player> players; LocalDate founded; }`, bản sao tạo bằng copy constructor chỉ gán từng trường. Trường nào dùng chung mà **nguy hiểm**, trường nào dùng chung mà **an toàn**?

<details>
<summary><b>Gợi ý</b></summary>

Hỏi: thứ bên trong có sửa được không?

</details>

<details>
<summary><b>Lời giải</b></summary>

- An toàn: `name` và `founded`, vì `String` và `LocalDate` bất biến.
- Nguy hiểm: `scores` (mảng sửa được) và `players` (danh sách sửa được, từng `Player` có thể cũng sửa được).

Bản sao đúng: `scores.clone()`, và một danh sách mới. Có chép từng `Player` hay không thì tùy nghĩa: cầu thủ thuộc riêng đội này, hay là người thật được dùng chung?

</details>

### 12.2. Vừa: Chép ma trận

Viết `copy(int[][] m)` chép sâu, chạy đúng cả khi các hàng dài khác nhau và có hàng `null`.

**Kết quả cần in ra:**

```text
[[99, 2, 3], null, [4]]
[[1, 2, 3], null, [4]]
```

<details>
<summary><b>Gợi ý</b></summary>

Tạo `new int[m.length][]`, rồi từng hàng `m[i] == null ? null : m[i].clone()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Arrays;

public class Main {
    static int[][] copy(int[][] m) {
        int[][] result = new int[m.length][];
        for (int i = 0; i < m.length; i++) {
            result[i] = m[i] == null ? null : m[i].clone();
        }
        return result;
    }

    public static void main(String[] args) {
        int[][] a = {{1, 2, 3}, null, {4}};
        int[][] b = copy(a);
        a[0][0] = 99;
        System.out.println(Arrays.deepToString(a));
        System.out.println(Arrays.deepToString(b));
    }
}
```

</details>

### 12.3. Khó: Chép danh sách có con trỏ ngẫu nhiên

Mỗi nút có `value`, `next` và `random` (chỉ tới một nút bất kỳ hoặc `null`). Chép sâu cả danh sách (LeetCode 138).

**Kết quả cần in ra** cho danh sách 7, 13, 11, với `random` của 13 chỉ về 7, của 11 chỉ về 13:

```text
7 random null
13 random 7
11 random 13
```

<details>
<summary><b>Gợi ý</b></summary>

Dùng `Map<Node, Node>` từ nút cũ sang nút mới. Lượt một tạo mọi nút, lượt hai nối `next` và `random` bằng cách tra `Map`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.IdentityHashMap;
import java.util.Map;

public class Main {
    static class Node {
        int value;
        Node next;
        Node random;

        Node(int value) {
            this.value = value;
        }
    }

    static Node copy(Node head) {
        Map<Node, Node> map = new IdentityHashMap<>();
        for (Node n = head; n != null; n = n.next) {
            map.put(n, new Node(n.value));
        }
        for (Node n = head; n != null; n = n.next) {
            map.get(n).next = map.get(n.next);              // get(null) trả về null, đúng ý
            map.get(n).random = map.get(n.random);
        }
        return map.get(head);
    }

    public static void main(String[] args) {
        Node a = new Node(7);
        Node b = new Node(13);
        Node c = new Node(11);
        a.next = b;
        b.next = c;
        b.random = a;
        c.random = b;
        Node copy = copy(a);
        a.value = 999;                                       // phá bản gốc
        for (Node n = copy; n != null; n = n.next) {
            System.out.println(n.value + " random " + (n.random == null ? "null" : n.random.value));
        }
    }
}
```

Đây chính là cách giải bài toán "đối tượng trỏ vòng" ở mục 7.5: tra bảng để mỗi nút chỉ được chép một lần.

</details>

---

## 13. Câu hỏi ôn tập

### Ba mức

<details>
<summary><b>Câu 1:</b> <code>Order b = a;</code> có tạo đối tượng mới không?</summary>

Không. Hai biến cùng chỉ một đối tượng, sửa qua biến này thì biến kia thấy.

</details>

<details>
<summary><b>Câu 2:</b> Sao chép nông là gì?</summary>

Tạo đối tượng mới, chép giá trị từng trường. Trường kiểu tham chiếu thì hai bản cùng chỉ tới một thứ.

</details>

<details>
<summary><b>Câu 3:</b> Sao chép sâu là gì?</summary>

Đối tượng mới, và những đối tượng sửa được bên trong cũng được chép mới. Hai bản độc lập.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao lỗi chép nông khó phát hiện?</summary>

Vì đúng một nửa: đổi trường đơn giản thì tách rời, chỉ danh sách bên trong mới dính nhau.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao trường <code>String</code> không cần chép sâu?</summary>

`String` bất biến. Không ai sửa được bên trong nên dùng chung vẫn an toàn.

</details>

<details>
<summary><b>Câu 6:</b> Kể vài kiểu không cần chép?</summary>

Kiểu nguyên thủy, `String`, `Integer`, `BigDecimal`, `LocalDate`, enum, record bất biến.

</details>

<details>
<summary><b>Câu 7:</b> Nhân bản đơn hàng có nên nhân bản luôn khách hàng không?</summary>

Không. Đơn mới vẫn thuộc về chính khách đó. Chỉ chép những thứ thuộc riêng đơn hàng.

</details>

### Cách làm

<details>
<summary><b>Câu 8:</b> Copy constructor là gì?</summary>

Constructor nhận một đối tượng cùng loại và chép từ nó: `Order(Order other)`.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao copy constructor được khuyên dùng hơn <code>clone()</code>?</summary>

Rõ ràng, không ép kiểu, không checked exception, chạy qua constructor bình thường, làm việc với trường `final`.

</details>

<details>
<summary><b>Câu 10:</b> <code>copyOf</code> khác copy constructor ở đâu?</summary>

Chỉ khác cách viết: phương thức `static` có tên rõ nghĩa. JDK dùng cho `List.copyOf`, `Set.copyOf`.

</details>

<details>
<summary><b>Câu 11:</b> <code>new ArrayList&lt;&gt;(items)</code> là nông hay sâu?</summary>

Nông. Danh sách mới, phần tử cũ.

</details>

<details>
<summary><b>Câu 12:</b> Chép sâu một <code>List&lt;Item&gt;</code> có <code>Item</code> sửa được thế nào?</summary>

Duyệt và chép từng phần tử: `items.stream().map(Item::new).toList()`, với `Item::new` là copy constructor.

</details>

<details>
<summary><b>Câu 13:</b> Chép sâu <code>Map&lt;String, List&lt;Integer&gt;&gt;</code> thế nào?</summary>

Tạo `Map` mới, với mỗi khóa bỏ vào `new ArrayList<>(giá trị cũ)`.

</details>

<details>
<summary><b>Câu 14:</b> <code>Collections.unmodifiableList(a)</code> có phải bản sao không?</summary>

Không, chỉ là khung nhìn. Danh sách gốc đổi thì nó đổi theo. `List.copyOf` mới là bản sao.

</details>

<details>
<summary><b>Câu 15:</b> Mảng hai chiều <code>m.clone()</code> có đủ không?</summary>

Không, các hàng vẫn dùng chung. Phải `clone` từng hàng.

</details>

### clone

<details>
<summary><b>Câu 16:</b> <code>Cloneable</code> có phương thức nào?</summary>

Không có phương thức nào. Nó là cờ hiệu cho phép `Object.clone()` làm việc.

</details>

<details>
<summary><b>Câu 17:</b> Gọi <code>super.clone()</code> mà lớp không <code>implements Cloneable</code> thì sao?</summary>

Ném `CloneNotSupportedException`.

</details>

<details>
<summary><b>Câu 18:</b> <code>Object.clone()</code> chép nông hay sâu?</summary>

Nông. Phần sâu phải tự viết thêm.

</details>

<details>
<summary><b>Câu 19:</b> <code>clone()</code> có gọi constructor không?</summary>

Không, nên mọi kiểm tra trong constructor bị bỏ qua.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao trường <code>final</code> gây khó cho <code>clone()</code>?</summary>

Sau khi `super.clone()`, bạn cần gán bản sao mới cho trường đó, mà `final` thì không gán lại được.

</details>

<details>
<summary><b>Câu 21:</b> Khi nào vẫn nên dùng <code>clone()</code>?</summary>

Với mảng. `arr.clone()` gọn, nhanh và trả về đúng kiểu.

</details>

### Thực tế

<details>
<summary><b>Câu 22:</b> Sao chép phòng thủ là gì?</summary>

Chép dữ liệu khi nhận vào và khi đưa ra, để bên ngoài không giữ được tham chiếu tới phần bên trong.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao đối tượng bất biến giảm nhu cầu sao chép?</summary>

Không ai sửa được nên chia sẻ thoải mái. Muốn khác thì tạo bản mới, phần không đổi vẫn dùng chung.

</details>

<details>
<summary><b>Câu 24:</b> Chép sâu bằng JSON có nhược điểm gì?</summary>

Chậm, mất trường bị bỏ qua, vỡ khi có vòng tham chiếu, có thể mất kiểu thật của đối tượng.

</details>

<details>
<summary><b>Câu 25:</b> <code>BeanUtils.copyProperties</code> cần cẩn thận điều gì?</summary>

Chỉ chép thuộc tính trùng tên và chép nông. Đổi tên trường thì nó bỏ qua, không báo lỗi.

</details>

<details>
<summary><b>Câu 26:</b> Nhân bản entity JPA thì phải nhớ gì?</summary>

Bỏ `id` để database cấp mã mới, và chép các dòng con chứ không chép thứ dùng chung như sản phẩm.

</details>

<details>
<summary><b>Câu 27:</b> Đối tượng trỏ vòng thì chép sâu thế nào?</summary>

Giữ một `Map` từ bản gốc sang bản đã chép. Gặp lại đối tượng đã chép thì lấy ra dùng, không chép lần nữa.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao dùng <code>IdentityHashMap</code> cho việc đó?</summary>

Nó so khóa bằng `==`, nên hai nút có nội dung bằng nhau vẫn được coi là hai nút.

</details>

<details>
<summary><b>Câu 29:</b> Lưu mốc để hoàn tác mà chép nông thì sao?</summary>

Danh sách quay về đúng, nhưng từng phần tử bị sửa thì vẫn mang giá trị mới.

</details>

<details>
<summary><b>Câu 30:</b> Thêm trường mới vào lớp thì có rủi ro gì với copy constructor?</summary>

Dễ quên chép trường đó. Nên có kiểm thử so bản sao với bản gốc.

</details>

---

| [« Bài 13: Sealed và pattern matching](./13-sealed-and-pattern-matching.md) | [Về đầu trang](#bài-14-sao-chép-đối-tượng-object-copying) | [Bài 15: SOLID »](./15-solid.md) |
| :--- | :---: | ---: |
