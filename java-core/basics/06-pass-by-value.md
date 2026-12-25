# Bài 6: Truyền tham trị (Pass by Value)

> **Java Core · Nhập môn · Bài 6/9**
>
> "Java truyền tham trị hay tham chiếu?" Câu hỏi phỏng vấn nào cũng gặp, và rất nhiều người trả lời: *"kiểu nguyên thủy thì tham trị, đối tượng thì tham chiếu"*. Câu trả lời đó **sai**. Java **luôn luôn** truyền tham trị. Bài này giúp bạn hiểu chính xác điều đó nghĩa là gì, để không bao giờ phải học thuộc nữa, và đoán đúng mọi đoạn code truyền đối tượng vào phương thức.

**Sau bài này bạn sẽ nắm được:**

- [x] Trả lời đúng câu hỏi "Java truyền tham trị hay tham chiếu", kèm bằng chứng
- [x] Đoán được khi nào phương thức thay đổi được dữ liệu bên ngoài, khi nào không
- [x] Hiểu vì sao `swap(a, b)` không chạy trong Java
- [x] Hiểu vì sao `String` và `Integer` có vẻ "khác thường"
- [x] Thiết kế phương thức không gây bất ngờ cho người gọi

**Bản đồ bài học:**

```mermaid
mindmap
  root((Truyền tham trị))
    Luật duy nhất
      Chép giá trị của biến
      Biến gốc không đổi
    Nguyên thủy
      Chép con số
    Đối tượng
      Chép địa chỉ
      Hai người cùng một nhà
    Hai hành động khác nhau
      Sửa bên trong đối tượng
      Gán biến sang chỗ khác
    Bất biến
      String
      Integer
    Thiết kế
      Trả về kết quả mới
      Hoặc nói rõ là có sửa
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tờ giấy ghi địa chỉ nhà**. Truyền đối tượng là **photo tờ giấy** đưa cho người khác. Họ tới nhà bạn sơn lại cửa được. Họ gạch địa chỉ trên tờ photo, ghi nhà khác, thì tờ của bạn vẫn y nguyên.
> 2. Khi dạy, làm thật: viết địa chỉ lên giấy, photo cho một học sinh. Cho em đó "sơn cửa" (vẽ lên bảng, nơi cả lớp thấy), rồi "gạch địa chỉ" (trên tờ photo).
> 3. Với mỗi dòng code trong phương thức, hỏi đúng một câu: *đây là **đi tới nhà** (có dấu chấm hoặc dấu ngoặc vuông), hay **ghi lại tờ giấy** (có dấu bằng ngay sau tên biến)?*

> [!NOTE]
> **Kiến thức cần có trước:** [Lớp và đối tượng](../oop/01-class-and-object.md), nhất là phần bộ nhớ. [Bài 5: Mảng](./05-arrays.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Với kiểu nguyên thủy](#1-với-kiểu-nguyên-thủy)
2. [Với đối tượng](#2-với-đối-tượng)
3. [Phân biệt hai hành động](#3-phân-biệt-hai-hành-động)
4. [Những trường hợp gây bối rối](#4-những-trường-hợp-gây-bối-rối)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Thiết kế phương thức không gây bất ngờ](#6-thiết-kế-phương-thức-không-gây-bất-ngờ)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: áp mã giảm giá](#8-ví-dụ-tổng-hợp-áp-mã-giảm-giá)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bà Năm có căn nhà ở số 12 hẻm Hoa Sữa. Bà giữ một **tờ giấy** ghi địa chỉ đó.

Bà nhờ hai người thợ. Mỗi người được đưa một **tờ photo**.

**Thợ sơn** cầm tờ photo, đi tới số 12, sơn cửa thành màu xanh, rồi về. Bà Năm về nhà, thấy **cửa màu xanh**. Đương nhiên: chỉ có một căn nhà.

**Thợ xây** thì hiểu nhầm ý bà. Anh ta xây hẳn một căn nhà mới ở số 99, rồi **gạch số 12 trên tờ photo, ghi số 99** vào. Xong việc anh báo: *"Con đổi nhà cho bà rồi đó!"* Bà nhìn tờ giấy của mình: vẫn số 12. Bà về số 12: vẫn nhà cũ. Căn nhà số 99 thì chẳng ai biết ở đâu.

- Tờ giấy của bà là **biến** ở nơi gọi.
- Tờ photo là **tham số** của phương thức.
- Sơn cửa là **sửa bên trong đối tượng**: `house.setColor("green")`. Bà thấy.
- Gạch địa chỉ là **gán lại tham số**: `house = new House()`. Bà không thấy.

Java không bao giờ đưa tờ giấy gốc. Nó **luôn photo**. Đó là toàn bộ bài học.

![Hai người thợ cầm tờ photo địa chỉ: một người sơn cửa căn nhà thật, một người chỉ sửa chữ trên tờ photo](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/06-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Tham số (parameter)** | Biến khai báo trong ngoặc của phương thức | Tờ photo |
| **Đối số (argument)** | Giá trị đưa vào lúc gọi | Tờ giấy đem đi photo |
| **Truyền tham trị** | Phương thức nhận một **bản sao** của giá trị | Photo rồi mới đưa |
| **Truyền tham chiếu** | Phương thức nhận **chính biến** của người gọi | Đưa luôn tờ giấy gốc (Java không có) |
| **Tham chiếu (reference)** | Giá trị cho biết đối tượng nằm ở đâu | Địa chỉ nhà |
| **Tác dụng phụ (side effect)** | Phương thức làm thay đổi thứ gì đó bên ngoài nó | Sơn cửa nhà người ta |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Đoán đúng mọi đoạn code truyền đối tượng |
| **Lần hai** | 4, 6 | Viết phương thức không gây bất ngờ |
| **Khi ôn phỏng vấn** | 5 | Trả lời các câu hỏi vặn thêm |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Với kiểu nguyên thủy

```java
public class Main {
    static void addBonus(int salary) {
        salary += 500;                                  // cộng vào tờ photo
        System.out.println("inside:  " + salary);
    }

    public static void main(String[] args) {
        int salary = 1000;
        addBonus(salary);
        System.out.println("outside: " + salary);
    }
}
```

**Kết quả:**

```text
inside:  1500
outside: 1000
```

Hai biến cùng tên `salary` nhưng là **hai biến khác nhau**, ở hai phương thức khác nhau. Lúc gọi, số 1000 được **chép** sang. Phần này hầu như ai cũng hiểu.

---

## 2. Với đối tượng

Luật không đổi: **chép giá trị của biến**. Chỉ khác là giá trị nằm trong biến lúc này là một **địa chỉ**.

```java
class House {
    String color;

    House(String color) {
        this.color = color;
    }
}

public class Main {
    static void paint(House h) {
        h.color = "green";                  // đi tới căn nhà, sơn cửa
    }

    static void replace(House h) {
        h = new House("red");               // ghi địa chỉ khác lên tờ photo
        h.color = "yellow";                 // sơn căn nhà MỚI
    }

    public static void main(String[] args) {
        House home = new House("white");
        paint(home);
        System.out.println(home.color);
        replace(home);
        System.out.println(home.color);
    }
}
```

**Kết quả:**

```text
green
green
```

![Trong paint, h và home cùng chỉ một nhà. Trong replace, h chuyển sang nhà khác còn home vẫn ở chỗ cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/06-memory.png)

Đi từng bước:

| Dòng | `home` (ở `main`) | `h` (trong phương thức) | Nhà cũ | Nhà mới |
| :--- | :---: | :---: | :---: | :---: |
| Gọi `paint(home)` | #12 | #12 | white | |
| `h.color = "green"` | #12 | #12 | **green** | |
| Gọi `replace(home)` | #12 | #12 | green | |
| `h = new House("red")` | #12 | **#99** | green | red |
| `h.color = "yellow"` | #12 | #99 | green | **yellow** |

Nếu Java truyền **tham chiếu** thật sự (như `ref` trong C#, `&` trong C++) thì `h = new House(...)` đã làm `home` đổi theo. Nó không đổi. Đó là **bằng chứng** Java truyền tham trị.

---

## 3. Phân biệt hai hành động

Cả bài gói trong một bảng:

| Trong phương thức | Ví dụ | Bên ngoài có thấy không? |
| :--- | :--- | :---: |
| **Đi tới đối tượng và sửa** | `h.color = "x"`, `list.add(1)`, `arr[0] = 9`, `sb.append("!")` | **Có** |
| **Gán lại tham số** | `h = new House()`, `list = new ArrayList<>()`, `n = 5`, `s += "!"` | Không |

Mẹo nhìn nhanh: có **dấu chấm** hoặc **ngoặc vuông** sau tên biến là đi tới đối tượng. **Dấu bằng ngay sau tên biến** là ghi lại tờ photo.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static void a(List<String> list) {
        list.add("tea");
    }

    static void b(List<String> list) {
        list = new ArrayList<>();
        list.add("cake");
    }

    static void c(List<String> list) {
        list.clear();
        list.add("milk");
    }

    public static void main(String[] args) {
        List<String> menu = new ArrayList<>();
        a(menu);
        System.out.println(menu);
        b(menu);
        System.out.println(menu);
        c(menu);
        System.out.println(menu);
    }
}
```

**Kết quả:**

```text
[tea]
[tea]
[milk]
```

Muốn "thay toàn bộ nội dung" cho người gọi thấy thì phải như `c`: **đi vào** danh sách, dọn sạch, rồi thêm. Gán danh sách mới như `b` là vô ích.

---

## 4. Những trường hợp gây bối rối

### 4.1. String và Integer

```java
public class Main {
    static void shout(String s) {
        s = s.toUpperCase() + "!";
    }

    static void increase(Integer n) {
        n++;
    }

    static void shout(StringBuilder sb) {
        sb.append("!");
    }

    public static void main(String[] args) {
        String s = "hello";
        Integer n = 5;
        StringBuilder sb = new StringBuilder("hello");
        shout(s);
        increase(n);
        shout(sb);
        System.out.println(s + " " + n + " " + sb);
    }
}
```

**Kết quả:**

```text
hello 5 hello!
```

`String` và `Integer` là đối tượng, địa chỉ cũng được chép như mọi đối tượng khác. Chỉ là chúng **bất biến**: không có phương thức nào sửa được bên trong. Cách duy nhất để "đổi" là gán sang đối tượng mới, mà gán lại tham số thì bên ngoài không thấy. Không có luật riêng nào cho `String` cả.

### 4.2. Vì sao swap không chạy?

```java
public class Main {
    static void swap(int x, int y) {
        int tmp = x;
        x = y;
        y = tmp;
    }

    static void swap(int[] arr, int i, int j) {
        int tmp = arr[i];
        arr[i] = arr[j];
        arr[j] = tmp;
    }

    public static void main(String[] args) {
        int a = 1;
        int b = 2;
        swap(a, b);
        System.out.println(a + " " + b);
        int[] arr = {1, 2};
        swap(arr, 0, 1);
        System.out.println(arr[0] + " " + arr[1]);
    }
}
```

**Kết quả:**

```text
1 2
2 1
```

Bản đầu tráo hai tờ photo rồi vứt đi. Bản hai đi vào mảng thật nên chạy. Hàm sắp xếp nào cũng nhận mảng và vị trí, chính vì lý do này.

### 4.3. Trong vòng lặp và biến khác

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        StringBuilder first = new StringBuilder("A");
        StringBuilder second = first;           // phép gán cũng là chép địa chỉ
        second.append("B");
        second = new StringBuilder("C");
        System.out.println(first + " " + second);

        for (StringBuilder sb : List.of(first)) {
            sb.append("!");                     // sửa được đối tượng
            sb = null;                          // chỉ đổi biến lặp
        }
        System.out.println(first);
    }
}
```

**Kết quả:**

```text
AB C
AB!
```

Phép gán `second = first` và biến lặp của for-each theo **đúng luật đó**: chép giá trị của biến. Hiểu một lần, dùng được ở mọi nơi.

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Trả lời phỏng vấn thế nào cho gọn?

> *"Java luôn truyền tham trị. Với kiểu nguyên thủy, giá trị được chép là con số. Với đối tượng, giá trị được chép là địa chỉ. Vì vậy phương thức sửa được trạng thái của đối tượng, nhưng gán tham số sang đối tượng khác thì không ảnh hưởng tới biến của người gọi."*

Ba câu, có cả bằng chứng. Nếu còn thời gian thì vẽ hai mũi tên cùng chỉ vào một đối tượng.

### 5.2. final ở tham số có ngăn được sửa không?

`void paint(final House h)` chỉ cấm **gán lại** `h`. Vẫn `h.color = "red"` được. `final` khóa tờ giấy, không khóa căn nhà. Chi tiết ở [bài 7](./07-static-and-final.md).

### 5.3. Muốn trả về nhiều giá trị thì sao?

Vì không có truyền tham chiếu, Java không có kiểu "tham số đầu ra". Hãy gói kết quả vào một `record`: `record MinMax(int min, int max) {}` rồi trả về nó. Xem [bài Record](../oop/12-record.md).

### 5.4. Lambda có liên quan không?

Có họ hàng. Lambda cũng **chép** giá trị của biến cục bộ mà nó dùng, nên Java bắt biến đó không được đổi (effectively final). Xem [Lambda](../lambda-and-streams/01-lambda-expressions.md).

---

## 6. Thiết kế phương thức không gây bất ngờ

Biết phương thức **có thể** sửa đối tượng của người gọi, câu hỏi tiếp theo là: có **nên** không?

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Main {
    static int medianSneaky(List<Integer> scores) {       // tên không hề nói là sẽ sắp xếp lại
        Collections.sort(scores);
        return scores.get(scores.size() / 2);
    }

    static int median(List<Integer> scores) {
        List<Integer> sorted = new ArrayList<>(scores);   // làm trên bản sao
        Collections.sort(sorted);
        return sorted.get(sorted.size() / 2);
    }

    public static void main(String[] args) {
        List<Integer> byStudent = new ArrayList<>(List.of(9, 5, 7));      // thứ tự: An, Bình, Chi
        System.out.println(median(byStudent) + " " + byStudent);
        System.out.println(medianSneaky(byStudent) + " " + byStudent);
    }
}
```

**Kết quả:**

```text
7 [9, 5, 7]
7 [5, 7, 9]
```

Sau khi gọi `medianSneaky`, điểm của An thành 5. Hàm "tính trung vị" đã âm thầm phá bảng điểm. Lỗi loại này rất khó tìm vì nó xảy ra ở **nơi khác** với nơi lộ ra.

**Ba quy tắc:**

1. Mặc định: **đừng sửa** thứ được đưa vào. Cần biến đổi thì tạo kết quả mới và trả về.
2. Phải sửa thì để **tên nói lên điều đó** (`sortInPlace`, `applyDiscountTo`), và trả về `void`.
3. Đừng vừa sửa vừa trả về giá trị. Người đọc sẽ không biết phải tin vào cái nào.

---

## 7. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Sửa rồi gán

```java
public class Main {
    static class Dog {
        String name;

        Dog(String name) {
            this.name = name;
        }
    }

    static void rename(Dog d) {
        d.name = "Max";
        d = new Dog("Rex");
        d.name = "Bella";
    }

    public static void main(String[] args) {
        Dog dog = new Dog("Lucky");
        rename(dog);
        System.out.println(dog.name);
    }
}
```

**Kết quả:**

```text
Max
```

Dòng đầu tới đúng nhà, đổi tên. Từ dòng hai trở đi `d` ở nhà khác.

### 7.2. Trả về để lấy kết quả

```java
public class Main {
    static int twice(int n) {
        n = n * 2;
        return n;
    }

    public static void main(String[] args) {
        int n = 4;
        twice(n);
        System.out.println(n);
        n = twice(n);
        System.out.println(n);
    }
}
```

**Kết quả:**

```text
4
8
```

Kết quả trả về mà không ai hứng thì mất. Phải gán lại.

### 7.3. Hai tham số, một đối tượng

```java
public class Main {
    static void mix(int[] a, int[] b) {
        a[0] = 10;
        b[0] = b[0] + a[0];
        a = b;
        a[1] = 99;
    }

    public static void main(String[] args) {
        int[] data = {1, 2};
        mix(data, data);
        System.out.println(data[0] + " " + data[1]);
    }
}
```

**Kết quả:**

```text
20 99
```

`a` và `b` là hai tờ photo của **cùng một** địa chỉ. `a[0] = 10` thì `b[0]` cũng là 10, cộng thành 20.

---

## 8. Ví dụ tổng hợp: áp mã giảm giá

Một lỗi có thật: khách **xem thử** mã giảm giá, chưa bấm dùng, mà giá trong giỏ đã đổi.

```java
import java.util.ArrayList;
import java.util.List;

class Item {
    final String name;
    int price;

    Item(String name, int price) {
        this.name = name;
        this.price = price;
    }

    @Override
    public String toString() {
        return name + " " + price;
    }
}

class PriceService {
    static List<Item> previewBroken(List<Item> cart, int percent) {
        List<Item> result = new ArrayList<>(cart);             // chép danh sách, nhưng Item vẫn dùng chung!
        for (Item item : result) {
            item.price = item.price * (100 - percent) / 100;
        }
        return result;
    }

    static List<Item> preview(List<Item> cart, int percent) {
        List<Item> result = new ArrayList<>();
        for (Item item : cart) {
            result.add(new Item(item.name, item.price * (100 - percent) / 100));    // món mới
        }
        return result;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Item> cart = List.of(new Item("tea", 30_000), new Item("cake", 50_000));
        System.out.println("preview " + PriceService.preview(cart, 10));
        System.out.println("cart    " + cart);
        System.out.println("preview " + PriceService.previewBroken(cart, 10));
        System.out.println("cart    " + cart + "   <- changed!");
    }
}
```

**Kết quả:**

```text
preview [tea 27000, cake 45000]
cart    [tea 30000, cake 50000]
preview [tea 27000, cake 45000]
cart    [tea 27000, cake 45000]   <- changed!
```

Người viết `previewBroken` đã cẩn thận sao chép danh sách, nhưng chỉ chép **tờ giấy ghi các địa chỉ**, còn các căn nhà vẫn là một. Cách phòng ngừa tốt nhất: cho `Item` thành `record` bất biến, khi đó dòng gây lỗi không biên dịch được.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nói "đối tượng thì truyền tham chiếu" | Sai thuật ngữ. Luôn tham trị, giá trị là địa chỉ |
| 2 | Gán `list = new ArrayList<>()` để làm sạch danh sách của người gọi | Vô ích. Dùng `list.clear()` |
| 3 | Viết `swap(int a, int b)` | Không có tác dụng. Truyền mảng và vị trí |
| 4 | Gọi `s.trim();` hay `twice(n);` không hứng kết quả | Mất kết quả. Gán lại |
| 5 | Sắp xếp, xóa phần tử trong danh sách được truyền vào | Phá dữ liệu người gọi. Làm trên bản sao |
| 6 | Chép danh sách rồi sửa các phần tử | Phần tử dùng chung. Tạo phần tử mới |
| 7 | Tưởng tham số `final` là đối tượng không sửa được | Chỉ cấm gán lại biến |
| 8 | Dùng mảng một phần tử để "trả về" thêm giá trị | Khó đọc. Trả về một `record` |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Java **luôn truyền tham trị**: chép giá trị của biến vào tham số.
> - Biến đối tượng chứa **địa chỉ**, nên thứ được chép là địa chỉ.
> - **Đi tới đối tượng và sửa** (dấu chấm, ngoặc vuông): bên ngoài thấy.
> - **Gán lại tham số** (dấu bằng sau tên biến): bên ngoài không thấy.
> - `String`, `Integer` bất biến nên chỉ có thể gán lại, vì vậy trông như "không truyền được".
> - Mặc định đừng sửa thứ người khác đưa cho mình.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Bên ngoài có thấy không?

Với mỗi phương thức, trả lời: gọi xong thì biến của người gọi có gì thay đổi không?

```java
static void m1(int[] a) { a = new int[]{9}; }
static void m2(int[] a) { a[0]++; }
static void m3(String s) { s.concat("!"); }
static void m4(java.util.Map<String, Integer> m) { m.put("x", 1); }
static void m5(StringBuilder sb) { sb = sb.append("!"); }
```

<details>
<summary><b>Gợi ý</b></summary>

Tìm dấu chấm hoặc ngoặc vuông. Cẩn thận với `m5`: có cả hai thứ.

</details>

<details>
<summary><b>Lời giải</b></summary>

| Phương thức | Có đổi không | Vì sao |
| :--- | :---: | :--- |
| `m1` | Không | Chỉ gán lại tham số |
| `m2` | Có | Đi vào mảng |
| `m3` | Không | `concat` tạo chuỗi mới, và không ai hứng |
| `m4` | Có | Đi vào `Map` |
| `m5` | Có | `append` đã sửa đối tượng trước. Phép gán sau đó gán lại đúng địa chỉ cũ |

</details>

### 11.2. Vừa: Tìm nhỏ nhất và lớn nhất

Viết **một** phương thức trả về cả giá trị nhỏ nhất và lớn nhất của mảng, không sắp xếp, không sửa mảng.

**Kết quả cần in ra** cho `{4, -2, 9, 0}`:

```text
MinMax[min=-2, max=9]
11
```

<details>
<summary><b>Gợi ý</b></summary>

Khai báo `record MinMax(int min, int max) {}` làm kiểu trả về.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    record MinMax(int min, int max) {
    }

    static MinMax find(int[] a) {
        int min = a[0];
        int max = a[0];
        for (int x : a) {
            min = Math.min(min, x);
            max = Math.max(max, x);
        }
        return new MinMax(min, max);
    }

    public static void main(String[] args) {
        MinMax r = find(new int[]{4, -2, 9, 0});
        System.out.println(r);
        System.out.println(r.max() - r.min());
    }
}
```

Trước khi có `record`, người ta hay trả về `int[]{min, max}`. Chạy được, nhưng người gọi phải nhớ ô nào là gì.

</details>

### 11.3. Khó: Nối danh sách liên kết

Cho lớp `Node { int value; Node next; }`. Phương thức `append` dưới đây chạy đúng khi danh sách đã có phần tử, nhưng **không làm gì** khi danh sách rỗng. Giải thích và sửa.

```java
static void append(Node head, int value) {
    if (head == null) {
        head = new Node(value);
        return;
    }
    Node cur = head;
    while (cur.next != null) {
        cur = cur.next;
    }
    cur.next = new Node(value);
}
```

**Kết quả cần in ra** khi thêm lần lượt 1, 2, 3 vào danh sách rỗng:

```text
1 2 3
```

<details>
<summary><b>Gợi ý</b></summary>

`head = new Node(value)` là gạch tờ photo. Làm sao để người gọi nhận được địa chỉ mới?

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static class Node {
        int value;
        Node next;

        Node(int value) {
            this.value = value;
        }
    }

    static Node append(Node head, int value) {         // trả về đầu danh sách
        Node added = new Node(value);
        if (head == null) {
            return added;
        }
        Node cur = head;
        while (cur.next != null) {
            cur = cur.next;
        }
        cur.next = added;
        return head;
    }

    public static void main(String[] args) {
        Node head = null;
        for (int i = 1; i <= 3; i++) {
            head = append(head, i);                    // người gọi tự ghi lại tờ giấy của mình
        }
        StringBuilder sb = new StringBuilder();
        for (Node n = head; n != null; n = n.next) {
            sb.append(n.value).append(' ');
        }
        System.out.println(sb.toString().strip());
    }
}
```

`cur.next = added` có dấu chấm nên người gọi thấy. `head = ...` không có nên không thấy. Mọi bài danh sách liên kết trên LeetCode đều trả về `head` mới chính vì lý do này.

</details>

---

## 12. Câu hỏi ôn tập

### Luật chung

<details>
<summary><b>Câu 1:</b> Java truyền tham trị hay tham chiếu?</summary>

Luôn luôn tham trị. Phương thức nhận bản sao giá trị của biến. Với đối tượng, giá trị đó là địa chỉ.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao nhiều người tưởng đối tượng được truyền tham chiếu?</summary>

Vì phương thức sửa được bên trong đối tượng. Nhưng đó là do hai biến cùng chứa một địa chỉ, không phải vì nhận được chính biến gốc.

</details>

<details>
<summary><b>Câu 3:</b> Bằng chứng nào cho thấy Java không truyền tham chiếu?</summary>

Gán `h = new House()` trong phương thức thì biến của người gọi không đổi. Ngôn ngữ truyền tham chiếu thật sự như `ref` của C# thì biến đó sẽ đổi.

</details>

<details>
<summary><b>Câu 4:</b> Tham số và đối số khác nhau thế nào?</summary>

Tham số là biến khai báo trong phương thức. Đối số là giá trị đưa vào khi gọi.

</details>

<details>
<summary><b>Câu 5:</b> Hai biến cùng tên ở hai phương thức có phải là một không?</summary>

Không. Mỗi phương thức có vùng nhớ riêng trên stack, tên giống nhau chỉ là trùng hợp.

</details>

### Nguyên thủy và đối tượng

<details>
<summary><b>Câu 6:</b> Phương thức <code>addBonus(int salary)</code> cộng thêm 500 thì bên ngoài có thấy không?</summary>

Không, nó cộng vào bản sao. Muốn thấy thì trả về kết quả và gán lại.

</details>

<details>
<summary><b>Câu 7:</b> Khi truyền một <code>List</code>, cái gì được chép?</summary>

Địa chỉ của danh sách. Các phần tử không hề được chép.

</details>

<details>
<summary><b>Câu 8:</b> <code>list.add(x)</code> trong phương thức thì bên ngoài có thấy không?</summary>

Có, vì cả hai biến cùng chỉ tới một danh sách.

</details>

<details>
<summary><b>Câu 9:</b> <code>list = new ArrayList&lt;&gt;()</code> trong phương thức thì sao?</summary>

Bên ngoài không thấy gì. Chỉ biến tham số chuyển sang danh sách mới.

</details>

<details>
<summary><b>Câu 10:</b> Muốn làm rỗng danh sách của người gọi thì viết gì?</summary>

`list.clear()`. Đi vào đối tượng chứ không gán lại biến.

</details>

<details>
<summary><b>Câu 11:</b> <code>arr[0] = 9</code> và <code>arr = new int[]{9}</code> khác nhau thế nào?</summary>

Cái đầu sửa mảng thật, bên ngoài thấy. Cái sau chỉ đổi tham số.

</details>

<details>
<summary><b>Câu 12:</b> Mẹo nhìn nhanh để biết bên ngoài có thấy thay đổi không?</summary>

Có dấu chấm hoặc ngoặc vuông sau tên biến thì thấy. Dấu bằng ngay sau tên biến thì không.

</details>

### Trường hợp đặc biệt

<details>
<summary><b>Câu 13:</b> Vì sao phương thức không đổi được <code>String</code> truyền vào?</summary>

`String` bất biến nên không sửa được bên trong. `s += "!"` là gán lại tham số, bên ngoài không thấy.

</details>

<details>
<summary><b>Câu 14:</b> <code>StringBuilder</code> thì khác gì?</summary>

Nó sửa được. `sb.append("!")` đi vào chính đối tượng, nên bên ngoài thấy.

</details>

<details>
<summary><b>Câu 15:</b> <code>Integer n</code> rồi <code>n++</code> trong phương thức, bên ngoài đổi không?</summary>

Không. `n++` tạo đối tượng `Integer` mới rồi gán cho tham số.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao <code>swap(int a, int b)</code> không có tác dụng?</summary>

Nó chỉ tráo hai bản sao. Muốn tráo thật thì truyền mảng và hai vị trí.

</details>

<details>
<summary><b>Câu 17:</b> Phép gán <code>b = a</code> với đối tượng làm gì?</summary>

Chép địa chỉ. Cùng một luật với truyền tham số: hai biến, một đối tượng.

</details>

<details>
<summary><b>Câu 18:</b> Trong for-each, gán <code>x = null</code> có xóa phần tử không?</summary>

Không, `x` chỉ là biến chứa bản sao của địa chỉ.

</details>

<details>
<summary><b>Câu 19:</b> Truyền cùng một mảng cho hai tham số <code>a</code> và <code>b</code> thì sao?</summary>

Hai tham số cùng chỉ một mảng. Sửa qua `a` thì đọc qua `b` thấy ngay.

</details>

### Chi tiết

<details>
<summary><b>Câu 20:</b> Tham số <code>final House h</code> có ngăn được <code>h.color = "red"</code> không?</summary>

Không. `final` chỉ cấm gán `h` sang đối tượng khác.

</details>

<details>
<summary><b>Câu 21:</b> Java có tham số đầu ra như <code>out</code> của C# không?</summary>

Không. Trả về một đối tượng gói nhiều giá trị, thường là `record`.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao lambda chỉ dùng được biến cục bộ không đổi?</summary>

Lambda chép giá trị của biến. Nếu biến còn đổi được thì hai bản sẽ lệch nhau, nên Java cấm.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao hàm <code>append(head, value)</code> phải trả về <code>head</code>?</summary>

Khi danh sách rỗng, nút đầu là nút mới. Gán vào tham số thì người gọi không nhận được, nên phải trả về.

</details>

### Thiết kế

<details>
<summary><b>Câu 24:</b> Tác dụng phụ là gì?</summary>

Phương thức làm thay đổi thứ gì đó bên ngoài nó, như sửa danh sách được đưa vào hay ghi database.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao phương thức tính toán không nên sắp xếp danh sách nhận vào?</summary>

Người gọi có thể đang dựa vào thứ tự cũ. Lỗi lộ ra ở nơi khác, rất khó tìm.

</details>

<details>
<summary><b>Câu 26:</b> Cần sắp xếp mà không ảnh hưởng người gọi thì làm sao?</summary>

Tạo bản sao `new ArrayList<>(list)` rồi sắp trên đó, hoặc dùng `stream().sorted().toList()`.

</details>

<details>
<summary><b>Câu 27:</b> Phương thức cố ý sửa tham số thì nên viết thế nào?</summary>

Đặt tên nói rõ, trả về `void`, và ghi trong tài liệu.

</details>

<details>
<summary><b>Câu 28:</b> <code>new ArrayList&lt;&gt;(cart)</code> có bảo vệ được các món hàng không?</summary>

Không. Chỉ danh sách là mới, các món vẫn dùng chung. Phải tạo từng món mới.

</details>

<details>
<summary><b>Câu 29:</b> Cách phòng ngừa triệt để việc bị sửa lén là gì?</summary>

Dùng đối tượng bất biến như `record`. Không có cách sửa thì không ai sửa lén được.

</details>

<details>
<summary><b>Câu 30:</b> Trả lời câu "tham trị hay tham chiếu" trong ba câu?</summary>

Java luôn truyền tham trị. Với đối tượng, giá trị được chép là địa chỉ. Nên sửa trạng thái thì bên ngoài thấy, gán lại tham số thì không.

</details>

---

| [« Bài 5: Mảng](./05-arrays.md) | [Về đầu trang](#bài-6-truyền-tham-trị-pass-by-value) | [Bài 7: static và final »](./07-static-and-final.md) |
| :--- | :---: | ---: |
