# Bài 4: Ghi đè phương thức (Method Overriding)

> **Java Core · OOP · Bài 4/15**
>
> [Bài 3](./03-inheritance.md#5-ghi-đè-phương-thức-override) đã giới thiệu ghi đè như một phần của kế thừa. Bài này đi sâu vào riêng chủ đề đó: JVM chọn phương thức để chạy như thế nào, **vì sao** có từng quy tắc, cách ghi đè đúng `equals`, `hashCode`, `toString` (việc bạn sẽ làm hằng ngày), và các đoạn code "đoán kết quả" hay gặp khi phỏng vấn. Hiểu chắc bài này thì bài đa hình tiếp theo gần như chỉ còn là gọi tên lại những gì đã biết.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích vì sao `Animal a = new Dog()` mà `a.makeSound()` lại chạy bản của `Dog`
- [x] Phân biệt việc trình biên dịch làm và việc JVM làm khi gọi một phương thức
- [x] Đủ các quy tắc ghi đè: tham số, kiểu trả về, mức truy cập, ngoại lệ, và lý do đằng sau
- [x] Ghi đè đúng bộ ba `toString`, `equals`, `hashCode`
- [x] Ghi đè phương thức của lớp trừu tượng, interface, và lớp vô danh
- [x] Nhận ra những trường hợp **trông giống** ghi đè nhưng không phải
- [x] Thiết kế lớp cha sao cho việc ghi đè an toàn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Override))
    Bản chất
      Cùng chữ ký
      Chọn bản lúc chạy
      Bảng phương thức
    Quy tắc
      Tham số
      Kiểu trả về
      Mức truy cập
      Exception
    Dùng super
      Mở rộng
      Thay thế
    Bộ ba của Object
      toString
      equals
      hashCode
    Nguồn để ghi đè
      Lớp thường
      Lớp trừu tượng
      Interface
      Lớp vô danh
    Không phải ghi đè
      Overload
      static
      private
      Khác package
    Thiết kế
      Template Method
      final
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ một câu duy nhất: **"trình biên dịch hỏi kiểu của biến, JVM hỏi đối tượng thật"**. Hầu hết câu đố về ghi đè giải được bằng câu này.
> 2. Các quy tắc ở [mục 4](#4-các-quy-tắc-ghi-đè) không cần học thuộc lòng. Chúng đều xuất phát từ một lý do: **nơi nào dùng được lớp cha thì phải dùng được lớp con**.
> 3. Với mỗi đoạn code, đoán kết quả trước rồi mới xem. [Mục 11](#11-đoán-kết-quả) gom sẵn các câu đố để dùng khi ôn nhóm.
> 4. Khi dạy, hãy cho người học tự tạo lỗi: đổi `public` thành `private`, đổi kiểu trả về, bỏ `hashCode`. Tự thấy lỗi nhớ lâu hơn nghe giảng.

> [!NOTE]
> **Kiến thức cần có trước:** [Inheritance](./03-inheritance.md), đặc biệt là `extends`, `super` và upcasting.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Ví dụ ở [mục 9.4](#94-phương-thức-default-khi-khác-package) gồm nhiều file, có ghi đường dẫn từng file. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Khái niệm](#1-khái-niệm)
2. [JVM chọn phương thức như thế nào?](#2-jvm-chọn-phương-thức-như-thế-nào)
3. [Annotation @Override](#3-annotation-override)
4. [Các quy tắc ghi đè](#4-các-quy-tắc-ghi-đè)
5. [Gọi lại bản của lớp cha bằng super](#5-gọi-lại-bản-của-lớp-cha-bằng-super)
6. [Lớp cha gọi phương thức đã bị ghi đè](#6-lớp-cha-gọi-phương-thức-đã-bị-ghi-đè)
7. [Ghi đè toString, equals và hashCode](#7-ghi-đè-tostring-equals-và-hashcode)
8. [Ghi đè từ lớp trừu tượng, interface và lớp vô danh](#8-ghi-đè-từ-lớp-trừu-tượng-interface-và-lớp-vô-danh)
9. [Những thứ trông giống ghi đè](#9-những-thứ-trông-giống-ghi-đè)
10. [Ghi đè với generics và bridge method](#10-ghi-đè-với-generics-và-bridge-method)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Ví dụ tổng hợp: hệ thống gửi thông báo](#12-ví-dụ-tổng-hợp-hệ-thống-gửi-thông-báo)
13. [Thiết kế để ghi đè an toàn](#13-thiết-kế-để-ghi-đè-an-toàn)
14. [Lỗi thường gặp](#14-lỗi-thường-gặp)
15. [Tóm tắt nhanh](#15-tóm-tắt-nhanh)
16. [Bài tập thực hành](#16-bài-tập-thực-hành)
17. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Một chuỗi quán cà phê phát cho mọi chi nhánh cùng một cuốn sách công thức. Chi nhánh Huế thấy khách thích uống đậm hơn, nên **dán một trang mới đè lên** đúng trang "cà phê sữa". Các trang khác giữ nguyên.

Khách bước vào quán nào cũng chỉ gọi "cho ly cà phê sữa". Ở Huế thì nhận ly pha kiểu Huế, nơi khác thì nhận ly pha kiểu chuẩn. Khách không cần biết có trang nào bị dán đè.

"Dán đè" chính là nghĩa đen của **ghi đè**. Câu hỏi thú vị của bài này là: khi chương trình chạy, Java lật trang nào?

![Sách công thức chung ghi món cà phê sữa, chi nhánh Huế dán trang mới đè lên đúng trang đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/04-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Ghi đè (override)** | Lớp con viết lại phần thân của phương thức đã có ở lớp cha | Dán trang mới đè lên trang cũ |
| **Chữ ký (signature)** | Tên phương thức cộng với kiểu và thứ tự tham số | Tên món và nguyên liệu |
| `@Override` | Ghi chú nhờ Java kiểm tra xem có đúng là đang ghi đè không | Nhờ bạn soát lại số trang trước khi dán |
| **Kiểu khai báo** | Kiểu ghi khi tạo biến: `Animal a` | Biển hiệu ngoài cửa |
| **Kiểu thật** | Đối tượng thật sự được tạo: `new Dog()` | Người đang đứng sau quầy |
| **Lúc biên dịch** | Khi Java dịch và soát lỗi code | Duyệt kịch bản |
| **Lúc chạy (runtime)** | Khi chương trình đang hoạt động | Diễn trên sân khấu |
| **Mã băm (hash code)** | Con số đại diện cho đối tượng, dùng để tìm nhanh | Số thứ tự ngăn tủ gửi đồ |
| **Bytecode** | Dạng code sau khi biên dịch, JVM đọc được | Bản dịch cho máy |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3, 4.1 đến 4.3, 5 | Ghi đè đúng cách, luôn dùng `@Override` |
| **Lần hai** | 6, 7, 8, 9, 12 | Ghi đè `equals`, `hashCode`; phân biệt với nạp chồng |
| **Khi ôn phỏng vấn** | 2.2, 2.3, 4.4, 4.5, 10, 11, 13 | Cơ chế bên trong JVM và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#16-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Khái niệm

### 1.1. Ghi đè là gì?

**Ghi đè** (override) là việc lớp con **cung cấp cách làm riêng** cho một phương thức đã có ở lớp cha, giữ nguyên tên và danh sách tham số.

> [!TIP]
> **Hình dung dễ nhớ:** một chuỗi cà phê có sách hướng dẫn chung, trong đó mục "pha cà phê sữa" ghi cách làm chuẩn. Chi nhánh Huế viết lại **đúng mục đó** theo khẩu vị địa phương. Khách vẫn gọi "cà phê sữa" như mọi nơi, nhưng ở Huế thì được ly pha kiểu Huế. Tên món (chữ ký) không đổi, cách pha (phần thân) thay đổi, và nhận được ly nào là tùy **bạn đang ở chi nhánh nào** (đối tượng thật).

![Khách gọi cùng một món, mỗi chi nhánh pha theo cách riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/04-idea.png)

```java
class CoffeeShop {
    void makeMilkCoffee() {
        System.out.println("Standard recipe");
    }

    void open() {
        System.out.println("Open at 7:00");
    }
}

class HueShop extends CoffeeShop {
    @Override
    void makeMilkCoffee() {
        System.out.println("Hue recipe");
    }
}

public class Main {
    public static void main(String[] args) {
        CoffeeShop shop = new HueShop();
        shop.makeMilkCoffee();
        shop.open();
    }
}
```

**Kết quả:**

```text
Hue recipe
Open at 7:00
```

`makeMilkCoffee()` được ghi đè nên chạy công thức Huế. `open()` không ghi đè nên giữ nguyên bản của lớp cha.

### 1.2. Ghi đè để làm gì?

- **Mỗi loại có cách làm riêng** cho cùng một yêu cầu: chó kêu "Woof", mèo kêu "Meow".
- **Bổ sung** cho cách làm có sẵn: quản lý được tính lương như nhân viên, cộng thêm phụ cấp.
- **Thay hành vi mặc định** của thư viện: `toString()`, `equals()`, `hashCode()`, hay `run()` của `Thread`.
- **Để nơi gọi không cần biết loại cụ thể.** Vòng lặp trên `List<Animal>` chỉ gọi `makeSound()`, mỗi con vật tự kêu đúng tiếng của mình, không cần `if` kiểm tra từng loại.

### 1.3. Ba điều kiện để là ghi đè

1. Có quan hệ **kế thừa** (hoặc `implements` một interface).
2. Phương thức của lớp cha **được lớp con nhìn thấy**: không phải `private`, và không phải `default` ở package khác.
3. **Chữ ký** (signature) giống nhau.

**Chữ ký** gồm **tên phương thức** và **kiểu, thứ tự các tham số**. Kiểu trả về, tên tham số, mức truy cập và `throws` **không** thuộc chữ ký.

| Phương thức ở lớp cha | Phương thức ở lớp con | Cùng chữ ký? |
| :--- | :--- | :---: |
| `void add(int a, String b)` | `void add(int x, String y)` | Có, tên tham số không tính |
| `void add(int a, String b)` | `void add(String b, int a)` | Không, khác thứ tự |
| `void add(int a)` | `void add(long a)` | Không, khác kiểu |
| `void add(int a)` | `void add(Integer a)` | Không, `int` và `Integer` là hai kiểu |

---

## 2. JVM chọn phương thức như thế nào?

### 2.1. Hai giai đoạn

Dòng `a.makeSound()` được xử lý qua **hai giai đoạn**, ở hai thời điểm khác nhau, bởi hai "người" khác nhau:

![Trình biên dịch kiểm tra theo kiểu Animal của biến, JVM chọn bản theo đối tượng thật là Dog](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/04-two-phases.png)

| | Lúc biên dịch (`javac`) | Lúc chạy (JVM) |
| :--- | :--- | :--- |
| Dựa vào | **Kiểu khai báo** của biến | **Đối tượng thật** trên heap |
| Câu hỏi | Kiểu này có phương thức như vậy không? Tham số hợp lệ không? | Lớp thật của đối tượng dùng bản nào? |
| Quyết định | Được gọi hay không, và **chữ ký** nào | **Bản** nào của chữ ký đó sẽ chạy |
| Sai thì | Lỗi biên dịch | |

Việc JVM chọn bản để chạy theo đối tượng thật gọi là **dynamic method dispatch** (liên kết động). Trình biên dịch không thể làm việc này, vì đối tượng thật có khi chỉ biết lúc chạy:

```java
class Animal {
    void makeSound() {
        System.out.println("Some sound");
    }
}

class Dog extends Animal {
    @Override
    void makeSound() {
        System.out.println("Woof!");
    }
}

class Cat extends Animal {
    @Override
    void makeSound() {
        System.out.println("Meow!");
    }
}

public class Main {
    static Animal choose(int hour) {
        if (hour < 12) {
            return new Dog();
        }
        return new Cat();
    }

    public static void main(String[] args) {
        for (int hour : new int[]{8, 20}) {
            Animal a = choose(hour);
            a.makeSound();       // cùng một dòng code, hai kết quả
        }
    }
}
```

**Kết quả:**

```text
Woof!
Meow!
```

### 2.2. Nhìn vào bytecode

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Có thể thấy tận mắt sự khác biệt bằng lệnh `javap -c`, nó cho xem những lệnh mà trình biên dịch tạo ra:

```java
interface Runner {
    void run();
}

class Animal {
    void makeSound() { }
    static void info() { }
}

class Dog extends Animal implements Runner {
    @Override
    void makeSound() {
        super.makeSound();
    }

    @Override
    public void run() { }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.makeSound();
        Animal.info();
        Runner r = new Dog();
        r.run();
    }
}
```

**Các lệnh gọi trong bytecode (đã lược bớt):**

```text
invokevirtual Method Animal.makeSound:()V
invokestatic  Method Animal.info:()V
invokeinterface InterfaceMethod Runner.run:()V
invokespecial Method Animal.makeSound:()V
```

Ba dòng đầu nằm trong `main`, dòng cuối nằm trong `Dog.makeSound()`. Dòng đầu tiên ghi `Animal.makeSound`, **không phải** `Dog.makeSound`: trình biên dịch chỉ biết kiểu khai báo. Tên lệnh mới nói lên cách chọn:

| Lệnh | Dùng cho | Chọn bản khi nào |
| :--- | :--- | :--- |
| `invokevirtual` | Phương thức thường của đối tượng | **Lúc chạy**, theo đối tượng thật |
| `invokeinterface` | Gọi qua kiểu interface | **Lúc chạy**, theo đối tượng thật |
| `invokespecial` | `super.method()`, constructor | Cố định, đúng lớp đã ghi |
| `invokestatic` | Phương thức `static` | Cố định, đúng lớp đã ghi |

Đây là lời giải thích gốc rễ cho nhiều điều: `static` không ghi đè được vì dùng `invokestatic`, còn `super.makeSound()` luôn chạy đúng bản của cha vì dùng `invokespecial`.

### 2.3. Bảng phương thức

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Nếu mỗi lần gọi đều phải dò từ lớp con ngược lên lớp cha thì rất chậm. JVM (HotSpot) chuẩn bị sẵn cho mỗi lớp một **bảng phương thức** (virtual method table, viết tắt **vtable**) khi nạp lớp:

![Bảng phương thức của Dog giữ nguyên vị trí của Animal, chỉ ô makeSound được thay bằng bản của Dog](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/04-vtable.png)

- Bảng của lớp con bắt đầu bằng **bản sao bảng của lớp cha**, cùng thứ tự.
- Ghi đè phương thức nào thì **ô đó được thay** bằng địa chỉ bản mới. Không ghi đè thì ô vẫn trỏ về bản của cha.
- Phương thức mới của lớp con được thêm vào cuối.

Khi gọi `a.makeSound()`, JVM đi từ đối tượng tới lớp thật của nó, lấy đúng ô dành cho `makeSound` trong bảng, rồi chạy. Ở `Animal` hay `Dog` thì `makeSound` cũng nằm ở **cùng một vị trí**, nên chỉ mất vài bước cố định, không phụ thuộc cây kế thừa sâu bao nhiêu. Vì vậy **không cần lo ghi đè làm chương trình chậm**.

---

## 3. Annotation @Override

### 3.1. @Override làm gì?

`@Override` **không làm cho** phương thức thành ghi đè. Có hay không có nó, chương trình chạy y như nhau. Nó chỉ là lời nhờ trình biên dịch: "tôi tin là đang ghi đè, hãy **kiểm tra giúp** và báo lỗi nếu không phải".

### 3.2. Lỗi âm thầm khi thiếu @Override

Đoạn code sau định so sánh hai điểm theo tọa độ, thiếu `@Override` và viết tham số là `Point` thay vì `Object`:

```java
import java.util.ArrayList;
import java.util.List;

class Point {
    private final int x, y;

    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public boolean equals(Point other) {
        return x == other.x && y == other.y;
    }
}

public class Main {
    public static void main(String[] args) {
        Point a = new Point(1, 2);
        Point b = new Point(1, 2);
        System.out.println(a.equals(b));

        List<Point> points = new ArrayList<>();
        points.add(a);
        System.out.println(points.contains(b));
    }
}
```

**Kết quả:**

```text
true
false
```

Gọi trực tiếp thì đúng, nhưng `contains` lại không tìm thấy. Lý do: `equals(Point)` có tham số khác với `equals(Object)` của lớp `Object`, nên đây là **nạp chồng**. Bên trong, `contains` gọi `equals(Object)`, là bản mặc định so sánh tham chiếu. Thêm `@Override` là lỗi lộ ra ngay:

```java
class Point {
    private int x, y;

    @Override
    public boolean equals(Point other) {
        return x == other.x && y == other.y;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Point().equals(new Point()));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:4: error: method does not override or implement a method from a supertype
    @Override
    ^
```

> [!IMPORTANT]
> **Luôn viết `@Override`** khi có ý định ghi đè, kể cả khi cài đặt phương thức của interface. Một lợi ích nữa: khi ai đó đổi tên phương thức ở lớp cha, mọi lớp con có `@Override` sẽ báo lỗi, thay vì âm thầm ngừng ghi đè.

---

## 4. Các quy tắc ghi đè

> [!IMPORTANT]
> Mọi quy tắc dưới đây đều suy ra từ một ý: người cầm biến kiểu `Animal` chỉ biết **những gì `Animal` hứa**. Đối tượng thật có là `Dog` thì cũng phải **giữ đúng lời hứa đó**. Lớp con được **hứa nhiều hơn**, không được **hứa ít hơn**.

![Kiểu trả về được hẹp lại, mức truy cập được mở rộng ra, exception được bớt đi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/04-rules.png)

### 4.1. Danh sách tham số phải giống hệt

Khác một chút là thành nạp chồng. Đây là quy tắc duy nhất mà vi phạm **không báo lỗi** (nếu thiếu `@Override`), nên cũng nguy hiểm nhất.

### 4.2. Kiểu trả về

| Kiểu trả về ở cha | Lớp con được trả về |
| :--- | :--- |
| `void` | Chỉ `void` |
| Kiểu nguyên thủy (`int`, `double`...) | **Đúng kiểu đó**, không đổi sang `long` hay `Integer` |
| Kiểu tham chiếu (`Animal`) | Kiểu đó, hoặc **lớp con** của nó (`Dog`), gọi là **covariant return** |

```java
class Counter {
    int count() {
        return 1;
    }
}

class BigCounter extends Counter {
    @Override
    long count() {
        return 1L;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new BigCounter().count());
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:9: error: count() in BigCounter cannot override count() in Counter
    long count() {
         ^
  return type long is not compatible with int
Main.java:8: error: method does not override or implement a method from a supertype
    @Override
    ^
```

Covariant return thường gặp nhất ở `clone()`: `Object` khai báo trả về `Object`, còn lớp của ta trả về đúng kiểu của mình để nơi gọi khỏi ép kiểu.

### 4.3. Mức truy cập không được hẹp hơn

| Ở lớp cha | Lớp con được dùng |
| :--- | :--- |
| `public` | `public` |
| `protected` | `protected`, `public` |
| `default` (không ghi gì) | `default`, `protected`, `public` |
| `private` | Không ghi đè được |

Lỗi hay gặp nhất là khi cài đặt interface: phương thức trong interface **mặc định là `public`**, nên ở lớp phải ghi rõ `public`:

```java
interface Greeting {
    void hello();
}

class English implements Greeting {
    @Override
    void hello() {
        System.out.println("Hello");
    }
}

public class Main {
    public static void main(String[] args) {
        new English().hello();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: hello() in English cannot implement hello() in Greeting
    void hello() {
         ^
  attempting to assign weaker access privileges; was public
```

### 4.4. Exception

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Quy tắc chỉ áp dụng cho **checked exception** (loại bắt buộc phải xử lý, như `IOException`):

| Lớp cha khai báo `throws IOException` | Lớp con được viết |
| :--- | :--- |
| `throws IOException` | Được |
| `throws FileNotFoundException` (lớp con của `IOException`) | Được, hẹp hơn |
| Không `throws` gì | Được |
| `throws IllegalStateException` (unchecked) | Được, loại này không bị giới hạn |
| `throws Exception` (rộng hơn) | **Không** |
| `throws SQLException` (checked, không liên quan) | **Không** |

```java
import java.io.IOException;

class FileReader {
    String read() throws IOException {
        return "data";
    }
}

class NetworkReader extends FileReader {
    @Override
    String read() throws Exception {
        return "network data";
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        System.out.println(new NetworkReader().read());
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:11: error: read() in NetworkReader cannot override read() in FileReader
    String read() throws Exception {
           ^
  overridden method does not throw Exception
```

**Vì sao?** Nơi gọi cầm biến `FileReader` chỉ viết `catch (IOException e)`. Nếu lớp con ném thêm loại khác thì sẽ lọt qua mà không ai bắt.

Chiều ngược lại rất tiện: lớp con **không ném gì** thì khi gọi qua đúng kiểu lớp con, không phải viết `try/catch`:

```java
import java.io.IOException;

class FileReader {
    String read() throws IOException {
        throw new IOException("File not found");
    }
}

class MemoryReader extends FileReader {
    @Override
    String read() {
        return "from memory";
    }
}

public class Main {
    public static void main(String[] args) {
        MemoryReader memory = new MemoryReader();
        System.out.println(memory.read());       // không cần try/catch

        FileReader reader = memory;
        try {
            System.out.println(reader.read());   // bắt buộc, vì kiểu khai báo là FileReader
        } catch (IOException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
from memory
from memory
```

Cùng một đối tượng, nhưng trình biên dịch đòi `try/catch` hay không là tùy **kiểu khai báo**, đúng như mục 2.

### 4.5. Phương thức nào không ghi đè được?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Loại | Chuyện gì xảy ra khi lớp con viết cùng chữ ký |
| :--- | :--- |
| `final` | Lỗi biên dịch: `overridden method is final` |
| `static` | Nếu lớp con cũng `static`: **che khuất**, không phải ghi đè. Nếu lớp con không `static`: lỗi biên dịch |
| `private` | Thành phương thức mới, không liên quan tới bản của cha |
| `default` ở **package khác** | Thành phương thức mới, xem [mục 9.4](#94-phương-thức-default-khi-khác-package) |
| Constructor | Không được kế thừa nên không có khái niệm ghi đè |

Các từ khóa `synchronized`, `final`, `abstract` thì lớp con được thêm hoặc bỏ tự do. Ví dụ lớp con có thể đặt `final` cho bản ghi đè để chặn các lớp cháu.

---

## 5. Gọi lại bản của lớp cha bằng super

### 5.1. Thay thế hay mở rộng?

Khi ghi đè, hãy tự hỏi: muốn **thay hẳn** cách làm cũ, hay **làm thêm** trên nền cách cũ?

```java
class Order {
    private final long price;

    Order(long price) {
        this.price = price;
    }

    long total() {
        return price;
    }

    void print() {
        System.out.println("Price: " + price);
    }
}

class GiftOrder extends Order {
    private static final long WRAP_FEE = 20;

    GiftOrder(long price) {
        super(price);
    }

    @Override
    long total() {
        return super.total() + WRAP_FEE;      // mở rộng
    }

    @Override
    void print() {
        super.print();                        // làm phần cũ trước
        System.out.println("Gift wrap: " + WRAP_FEE);
        System.out.println("Total: " + total());
    }
}

public class Main {
    public static void main(String[] args) {
        new GiftOrder(100).print();
    }
}
```

**Kết quả:**

```text
Price: 100
Gift wrap: 20
Total: 120
```

Dùng `super.total()` thay vì chép lại công thức của cha thì khi lớp cha đổi cách tính (thêm thuế chẳng hạn), lớp con tự đúng theo.

![Không gọi super thì mất dòng giá, gọi super thì phần cũ vẫn do lớp cha in ra](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/04-super-extend.png)

### 5.2. Gọi super ở đầu, ở cuối, hay ở giữa?

Khác với `super(...)` của constructor, `super.method()` đặt ở **bất kỳ đâu** trong phương thức. Chọn theo ý nghĩa:

| Vị trí | Khi nào | Ví dụ |
| :--- | :--- | :--- |
| Đầu | Chuẩn bị xong phần nền rồi mới làm phần riêng | Khởi tạo, vẽ nền trước rồi vẽ chi tiết |
| Cuối | Dọn phần của mình trước, rồi tới phần chung | Đóng tài nguyên |
| Có điều kiện | Chỉ dùng cách cũ trong một số trường hợp | `return isVip() ? 0 : super.shippingFee();` |

`super` chỉ gọi được bản của **lớp cha gần nhất có phương thức đó**. Không có `super.super`.

---

## 6. Lớp cha gọi phương thức đã bị ghi đè

Đây là điểm khiến nhiều người bất ngờ. Code viết **trong lớp cha**, gọi phương thức của **chính nó**, vẫn có thể chạy bản của lớp con:

```java
class Report {
    void generate() {
        System.out.println("== Start ==");
        body();                       // tức là this.body()
        System.out.println("== End ==");
    }

    void body() {
        System.out.println("Empty report");
    }
}

class SalesReport extends Report {
    @Override
    void body() {
        System.out.println("Sales: 1500");
    }
}

public class Main {
    public static void main(String[] args) {
        new Report().generate();
        new SalesReport().generate();
    }
}
```

**Kết quả:**

```text
== Start ==
Empty report
== End ==
== Start ==
Sales: 1500
== End ==
```

![generate viết ở Report nhưng this là SalesReport nên body chạy bản của SalesReport](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/04-self-call.png)

**Giải thích:** `body()` là viết tắt của `this.body()`. Khi gọi từ `new SalesReport()`, `this` là một đối tượng `SalesReport`, dù dòng code đang nằm trong lớp `Report`. JVM hỏi đối tượng thật, nên chạy bản của `SalesReport`.

Tính chất này có hai mặt:

- **Mặt tốt:** lớp cha viết khung, lớp con điền chi tiết. Đây là mẫu thiết kế **Template Method**, dùng ở [mục 12](#12-ví-dụ-tổng-hợp-hệ-thống-gửi-thông-báo).
- **Mặt nguy hiểm:** nếu lời gọi nằm trong **constructor của lớp cha**, bản của lớp con sẽ chạy khi lớp con chưa khởi tạo xong ([bài 3, mục 4.4](./03-inheritance.md#44-bẫy-gọi-phương-thức-bị-ghi-đè-trong-constructor)). Còn nếu tác giả lớp con không biết lớp cha tự gọi chính nó thì dễ tính sai, như ví dụ `CountingSet` ở [bài 3, mục 11.1](./03-inheritance.md#111-kế-thừa-tạo-ra-sự-phụ-thuộc-rất-chặt).

---

## 7. Ghi đè toString, equals và hashCode

Đây là ba phương thức bạn ghi đè nhiều nhất trong thực tế, vì mọi lớp đều nhận chúng từ `Object`.

### 7.1. toString

Mặc định trả về tên lớp kèm mã băm, gần như vô dụng khi đọc log. Ghi đè để in ra trạng thái:

```java
class Student {
    private final String code;
    private final String name;

    Student(String code, String name) {
        this.code = code;
        this.name = name;
    }

    @Override
    public String toString() {
        return "Student{code='" + code + "', name='" + name + "'}";
    }
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student("SV01", "An");
        System.out.println(s);              // println tự gọi toString()
        System.out.println("Hello " + s);   // nối chuỗi cũng tự gọi
    }
}
```

**Kết quả:**

```text
Student{code='SV01', name='An'}
Hello Student{code='SV01', name='An'}
```

> [!WARNING]
> Đừng đưa mật khẩu, token, số thẻ vào `toString()`. Chúng sẽ theo log đi khắp nơi.

### 7.2. equals

Mặc định `equals` so sánh **tham chiếu**, giống `==`. Ghi đè khi hai đối tượng **khác nhau trên heap** nhưng **cùng nội dung** cần được coi là bằng nhau: hai đồng tiền cùng mệnh giá, hai sinh viên cùng mã.

Khuôn mẫu chuẩn:

```java
@Override
public boolean equals(Object o) {              // tham số phải là Object
    if (this == o) {
        return true;                           // cùng đối tượng, khỏi so tiếp
    }
    if (o == null || getClass() != o.getClass()) {
        return false;                          // null hoặc khác lớp
    }
    Student other = (Student) o;
    return Objects.equals(code, other.code);   // so các thuộc tính cần thiết
}
```

- `Objects.equals(a, b)` xử lý luôn trường hợp `null`.
- Với `double`, `float` nên dùng `Double.compare(a, b) == 0` thay cho `==`.
- So theo thuộc tính nào là do **nghiệp vụ**: sinh viên thì chỉ cần mã, tọa độ thì cần cả `x` và `y`.

> [!NOTE]
> Các ví dụ bên dưới dùng `o instanceof Student s` cho gọn: vừa kiểm tra kiểu, vừa loại `null`, vừa ép kiểu. Cách này coi đối tượng lớp con cũng có thể bằng đối tượng lớp cha, còn `getClass()` thì bắt buộc đúng cùng lớp. Khi lớp con thêm thuộc tính vào `equals`, `instanceof` dễ làm mất tính đối xứng, xem [bài 3, mục 8.2](./03-inheritance.md#82-equals-khi-có-kế-thừa).

**Năm tính chất** mà `equals` phải có (tài liệu Java quy định):

| Tính chất | Nghĩa là |
| :--- | :--- |
| Phản xạ | `a.equals(a)` luôn đúng |
| Đối xứng | `a.equals(b)` thì `b.equals(a)` |
| Bắc cầu | `a` bằng `b`, `b` bằng `c` thì `a` bằng `c` |
| Nhất quán | Gọi nhiều lần mà dữ liệu không đổi thì kết quả không đổi |
| Với `null` | `a.equals(null)` luôn sai, không ném lỗi |

### 7.3. Vì sao phải ghi đè hashCode cùng với equals?

Thử chỉ ghi đè `equals`:

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

class Student {
    private final String code;

    Student(String code) {
        this.code = code;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Student s && Objects.equals(code, s.code);
    }
}

public class Main {
    public static void main(String[] args) {
        Student a = new Student("SV01");
        Student b = new Student("SV01");
        System.out.println("equals: " + a.equals(b));

        Set<Student> set = new HashSet<>();
        set.add(a);
        set.add(b);
        System.out.println("size: " + set.size());
    }
}
```

**Kết quả:**

```text
equals: true
size: 2
```

Hai sinh viên **bằng nhau** nhưng `HashSet` vẫn giữ cả hai. `HashSet` và `HashMap` tìm phần tử qua hai bước: dùng `hashCode()` để biết **vào ngăn nào**, rồi mới dùng `equals()` so với các phần tử **trong ngăn đó**. Hai đối tượng có mã băm khác nhau thường rơi vào hai ngăn. Mà dù tình cờ chung ngăn, `HashSet` cũng so mã băm trước, thấy khác là bỏ qua, nên `equals()` không bao giờ được gọi tới.

![Thiếu hashCode thì hai sinh viên bằng nhau rơi vào hai ngăn, có hashCode thì cùng ngăn và được so bằng equals](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/04-equals-hashcode.png)

> [!IMPORTANT]
> **Giao ước:** `a.equals(b)` là `true` thì `a.hashCode() == b.hashCode()` **bắt buộc**. Chiều ngược lại thì **không**: mã băm bằng nhau chưa chắc đối tượng bằng nhau, vì số giá trị `int` có hạn (gọi là đụng độ).

Sửa bằng `Objects.hash`, dùng **đúng những thuộc tính** đã dùng trong `equals`:

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

class Student {
    private final String code;

    Student(String code) {
        this.code = code;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Student s && Objects.equals(code, s.code);
    }

    @Override
    public int hashCode() {
        return Objects.hash(code);
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Student> set = new HashSet<>();
        set.add(new Student("SV01"));
        set.add(new Student("SV01"));
        System.out.println("size: " + set.size());
        System.out.println("contains: " + set.contains(new Student("SV01")));
    }
}
```

**Kết quả:**

```text
size: 1
contains: true
```

### 7.4. Bẫy: sửa thuộc tính sau khi đã cho vào HashSet

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

class Student {
    private String code;

    Student(String code) {
        this.code = code;
    }

    void setCode(String code) {
        this.code = code;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Student s && Objects.equals(code, s.code);
    }

    @Override
    public int hashCode() {
        return Objects.hash(code);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student("SV01");
        Set<Student> set = new HashSet<>();
        set.add(s);

        s.setCode("SV99");
        System.out.println("contains: " + set.contains(s));
        System.out.println("size: " + set.size());
    }
}
```

**Kết quả:**

```text
contains: false
size: 1
```

Đối tượng vẫn nằm trong `set` nhưng **tìm không ra**: nó đang ở ngăn của mã băm cũ, còn `contains` đi tìm ở ngăn của mã băm mới. Vì vậy các thuộc tính dùng trong `equals` và `hashCode` nên là **`final`**.

> [!TIP]
> Trong thực tế ít khi viết tay: IntelliJ sinh sẵn bằng `Alt + Insert`, và **`record`** tự có đủ `toString`, `equals`, `hashCode` theo mọi thành phần. Nhưng khi phỏng vấn bạn vẫn phải giải thích được chúng làm gì.

---

## 8. Ghi đè từ lớp trừu tượng, interface và lớp vô danh

### 8.1. Phương thức trừu tượng: bắt buộc phải ghi đè

![Khi lớp cha trả về 0 thì quên ghi đè không ai báo, khi lớp cha dùng abstract thì trình biên dịch báo lỗi ngay](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/04-abstract-must.png)

Phương thức `abstract` chỉ có chữ ký, không có phần thân. Lớp con (không trừu tượng) **bắt buộc** cung cấp cách làm, quên là lỗi biên dịch:

```java
abstract class Shape {
    abstract double area();

    void print() {
        System.out.println("Area: " + area());
    }
}

class Circle extends Shape {
}

public class Main {
    public static void main(String[] args) {
        new Circle().print();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:9: error: Circle is not abstract and does not override abstract method area() in Shape
class Circle extends Shape {
^
```

Đây là cách tốt hơn việc cho lớp cha trả về giá trị giả như `return 0`, vì lỗi được phát hiện ngay lúc biên dịch. Với phương thức trừu tượng, người ta hay nói **"cài đặt"** (implement) thay cho "ghi đè", nhưng quy tắc hoàn toàn giống nhau.

### 8.2. Interface và phương thức default

- Phương thức **trừu tượng** của interface: lớp phải cài đặt, và phải ghi `public`.
- Phương thức **`default`**: đã có sẵn phần thân, lớp ghi đè hay không tùy ý.

Khi một lớp vừa nhận phương thức từ **lớp cha**, vừa nhận từ **interface**, có quy tắc: **lớp cha thắng**.

```java
class Parent {
    public void hello() {
        System.out.println("Hello from class");
    }
}

interface Greeting {
    default void hello() {
        System.out.println("Hello from interface");
    }
}

class Child extends Parent implements Greeting {
}

public class Main {
    public static void main(String[] args) {
        new Child().hello();
    }
}
```

**Kết quả:**

```text
Hello from class
```

Nếu **hai interface** cùng có `default` trùng nhau thì lớp buộc phải tự ghi đè ([bài 3, mục 7](./03-inheritance.md#7-các-kiểu-kế-thừa)).

### 8.3. Lớp vô danh và lambda

Chỉ cần ghi đè **một lần, dùng một chỗ** thì không cần đặt tên cho lớp con. **Lớp vô danh** (anonymous class) vừa khai báo vừa tạo đối tượng:

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

class Animal {
    void makeSound() {
        System.out.println("Some sound");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal duck = new Animal() {
            @Override
            void makeSound() {
                System.out.println("Quack!");
            }
        };
        duck.makeSound();
        System.out.println(duck.getClass() == Animal.class);

        List<String> names = new ArrayList<>(List.of("Cuong", "An", "Binh"));
        names.sort(new Comparator<String>() {
            @Override
            public int compare(String a, String b) {
                return a.length() - b.length();
            }
        });
        System.out.println(names);

        names.sort((a, b) -> b.length() - a.length());   // lambda, cùng ý nghĩa
        System.out.println(names);
    }
}
```

**Kết quả:**

```text
Quack!
false
[An, Binh, Cuong]
[Cuong, Binh, An]
```

- `duck` là đối tượng của một **lớp con không tên** của `Animal`, nên `getClass()` không phải `Animal.class`.
- Với interface chỉ có **một** phương thức trừu tượng (functional interface), viết bằng **lambda** gọn hơn. Lambda chính là phần thân của phương thức được cài đặt đó.

---

## 9. Những thứ trông giống ghi đè

### 9.1. Nạp chồng (overload)

Nạp chồng được nói kỹ ở [bài 5](./05-method-overloading.md). Phân biệt override và overload đã có bảng ở [bài 3, mục 5.5](./03-inheritance.md#55-ghi-đè-override-và-nạp-chồng-overload). Điều cần nhớ thêm: khi hai thứ xuất hiện cùng lúc, trình biên dịch **chọn chữ ký trước** (overload), rồi JVM mới **chọn bản** của đúng chữ ký đó (override):

```java
class Animal {
    void eat(Object food) {
        System.out.println("Animal eats object");
    }
}

class Dog extends Animal {
    @Override
    void eat(Object food) {
        System.out.println("Dog eats object");
    }

    void eat(String food) {
        System.out.println("Dog eats string");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.eat("bone");

        Dog d = new Dog();
        d.eat("bone");
    }
}
```

**Kết quả:**

```text
Dog eats object
Dog eats string
```

![Trình biên dịch chốt chữ ký eat(Object) theo kiểu Animal, rồi JVM chọn bản eat(Object) của Dog](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/04-overload-override.png)

**Giải thích `a.eat("bone")`:**

1. Trình biên dịch nhìn kiểu `Animal`, chỉ thấy **một** phương thức `eat(Object)`. Chốt chữ ký `eat(Object)`.
2. JVM nhìn đối tượng thật là `Dog`, tìm bản `eat(Object)` của `Dog`, chạy ra `Dog eats object`.

`eat(String)` của `Dog` hợp hơn với `"bone"`, nhưng trình biên dịch **không hề biết nó tồn tại**, và JVM thì không chọn lại chữ ký.

### 9.2. Che khuất phương thức static

Cùng chữ ký, cùng `static`: chọn theo kiểu khai báo, không theo đối tượng ([bài 3, mục 6.2](./03-inheritance.md#62-phương-thức-static-bị-che-khuất)). Hai bên không thống nhất `static` thì lỗi biên dịch.

### 9.3. Phương thức private

```java
class Parent {
    private void show() {
        System.out.println("Parent");
    }

    void call() {
        show();
    }
}

class Child extends Parent {
    void show() {
        System.out.println("Child");
    }
}

public class Main {
    public static void main(String[] args) {
        Child c = new Child();
        c.call();
        c.show();
    }
}
```

**Kết quả:**

```text
Parent
Child
```

`call()` chạy bản của `Parent`, khác hẳn ví dụ `Report` ở mục 6. Vì `show()` của `Parent` là `private`, lớp con không thấy nó, nên `Child.show()` là **một phương thức khác**, chỉ tình cờ trùng tên.

### 9.4. Phương thức default khi khác package

Đây là trường hợp ít người biết. Phương thức mức `default` (không ghi gì) chỉ nhìn thấy trong cùng package, nên lớp con ở **package khác không ghi đè được**:

```java
// File: animal/Animal.java
package animal;

public class Animal {
    void makeSound() {                 // mức default
        System.out.println("Some sound");
    }

    public void perform() {
        makeSound();
    }
}
// File: pet/Dog.java
package pet;

import animal.Animal;

public class Dog extends Animal {
    void makeSound() {                 // không ghi đè, là phương thức mới
        System.out.println("Woof!");
    }
}
// File: app/Main.java
package app;

import pet.Dog;

public class Main {
    public static void main(String[] args) {
        new Dog().perform();
    }
}
```

**Kết quả:**

```text
Some sound
```

Thêm `@Override` vào `Dog.makeSound()` sẽ báo lỗi ngay. Phương thức muốn cho lớp con ở nơi khác ghi đè thì khai báo **`protected`** hoặc `public`.

> [!NOTE]
> Biên dịch và chạy ví dụ này: `javac animal/Animal.java pet/Dog.java app/Main.java` rồi `java app.Main`.

### 9.5. Bảng nhận diện nhanh

| Tình huống | Là gì? | Chọn bản theo |
| :--- | :--- | :--- |
| Cùng chữ ký, cha con, phương thức thường | **Override** | Đối tượng thật |
| Cùng tên, khác tham số | Overload | Kiểu khai báo của tham số |
| Cùng chữ ký, cả hai `static` | Hiding (che khuất) | Kiểu khai báo của biến |
| Bản của cha là `private` | Hai phương thức riêng | Nơi viết lời gọi |
| Bản của cha là `default`, khác package | Hai phương thức riêng | Nơi viết lời gọi |
| Thuộc tính trùng tên | Hiding | Kiểu khai báo của biến |

---

## 10. Ghi đè với generics và bridge method

*Phần nâng cao, lần đầu học có thể bỏ qua.*

> [!NOTE]
> Mục này là phần nâng cao, có thể đọc lướt ở lần đầu.

Lớp `Box<T>` có phương thức `set(T)`. Lớp con `StringBox extends Box<String>` ghi đè bằng `set(String)`. Nhưng sau khi biên dịch, Java **xóa** thông tin generics (type erasure), bản ở lớp cha thành `set(Object)`. Hai chữ ký khác nhau thì sao gọi là ghi đè được?

Trình biên dịch lặng lẽ sinh thêm một phương thức cầu nối, gọi là **bridge method**:

```java
import java.lang.reflect.Method;
import java.util.Arrays;
import java.util.Comparator;

class Box<T> {
    void set(T value) {
        System.out.println("Box: " + value);
    }
}

class StringBox extends Box<String> {
    @Override
    void set(String value) {
        System.out.println("StringBox: " + value);
    }
}

public class Main {
    public static void main(String[] args) {
        Box<String> box = new StringBox();
        box.set("hi");

        Method[] methods = StringBox.class.getDeclaredMethods();
        Arrays.sort(methods, Comparator.comparing(Method::isBridge));
        for (Method m : methods) {
            System.out.println(m + "  bridge=" + m.isBridge());
        }
    }
}
```

**Kết quả:**

```text
StringBox: hi
void StringBox.set(java.lang.String)  bridge=false
void StringBox.set(java.lang.Object)  bridge=true
```

Ta chỉ viết một phương thức nhưng lớp có **hai**. Bản `set(Object)` ghi đè đúng chữ ký của lớp cha sau khi xóa kiểu, bên trong chỉ ép kiểu rồi gọi `set(String)`. Covariant return ở [mục 4.2](#42-kiểu-trả-về) cũng hoạt động nhờ cơ chế này.

---

## 11. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Các đoạn code sau hay được dùng khi phỏng vấn. Hãy tự ghi ra giấy kết quả trước khi mở đáp án.

### 11.1. Phương thức chỉ có ở lớp con

```java
class Animal { }

class Dog extends Animal {
    void bark() { System.out.println("Woof!"); }
}

// trong main
Animal a = new Dog();
a.bark();
```

<details>
<summary><b>Xem đáp án</b></summary>

**Lỗi biên dịch**, không phải in ra `Woof!`. Trình biên dịch hỏi kiểu khai báo là `Animal`, mà `Animal` không có `bark()`. JVM chưa có cơ hội xét đối tượng thật.

</details>

### 11.2. Thuộc tính và phương thức cùng lúc

```java
class Parent {
    int x = 10;

    int getX() {
        return x;
    }
}

class Child extends Parent {
    int x = 20;

    @Override
    int getX() {
        return x;
    }
}

public class Main {
    public static void main(String[] args) {
        Child c = new Child();
        Parent p = c;
        System.out.println(p.x);
        System.out.println(p.getX());
        System.out.println(((Parent) c).getX());
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
10
20
20
```

`p.x` là thuộc tính nên chọn theo kiểu khai báo `Parent`, ra 10. `p.getX()` là phương thức nên chạy bản của `Child`, và `x` bên trong bản đó là `x` của `Child`, ra 20. `((Parent) c).getX()` vẫn ra 20, vì ép kiểu **không đổi đối tượng**.

</details>

### 11.3. Ba tầng kế thừa và super

```java
class A {
    void m() {
        System.out.println("A.m");
        n();
    }

    void n() {
        System.out.println("A.n");
    }
}

class B extends A {
    @Override
    void m() {
        System.out.println("B.m");
        super.m();
    }
}

class C extends B {
    @Override
    void n() {
        System.out.println("C.n");
    }
}

public class Main {
    public static void main(String[] args) {
        A a = new C();
        a.m();
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
B.m
A.m
C.n
```

`C` không ghi đè `m()`, nên dùng bản của `B`. `super.m()` trong bản đó cố định là bản của `A`. Bản của `A` gọi `n()`, tức là `this.n()`, mà `this` là đối tượng `C`, nên chạy `n()` của `C`.

</details>

### 11.4. Nạp chồng với null

```java
public class Main {
    static void print(Object o) {
        System.out.println("Object");
    }

    static void print(String s) {
        System.out.println("String");
    }

    public static void main(String[] args) {
        print(null);
        Object o = "text";
        print(o);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
String
Object
```

`null` hợp với cả `Object` lẫn `String`. Trình biên dịch chọn kiểu **cụ thể nhất** là `String`. Dòng thứ hai có biến khai báo kiểu `Object` nên chọn `print(Object)`, dù đối tượng thật là chuỗi: nạp chồng chỉ nhìn kiểu khai báo.

</details>

### 11.5. Phương thức static gọi qua biến null

```java
class Animal {
    static void hello() {
        System.out.println("Hello");
    }

    void eat() {
        System.out.println("Eating");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = null;
        a.hello();
        try {
            a.eat();
        } catch (NullPointerException e) {
            System.out.println("NullPointerException");
        }
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
Hello
NullPointerException
```

Dòng đầu **không** ném `NullPointerException`. `hello()` là `static` nên trình biên dịch đổi `a.hello()` thành `Animal.hello()`, không cần đối tượng. Dòng thứ hai là phương thức thường, phải hỏi đối tượng thật, mà không có đối tượng nào.

</details>

---

## 12. Ví dụ tổng hợp: hệ thống gửi thông báo

**Yêu cầu:** ứng dụng gửi thông báo qua email, SMS và thông báo đẩy.

- Quy trình chung cho mọi loại: kiểm tra người nhận, định dạng nội dung, gửi, ghi nhật ký. **Không loại nào được bỏ bước**.
- Email có thêm tiêu đề. SMS cắt còn 20 ký tự. Thông báo đẩy dùng định dạng mặc định.
- Mỗi loại kiểm tra người nhận theo cách riêng.
- Hai thông báo cùng loại, cùng người nhận, cùng nội dung được coi là trùng, chỉ gửi một lần.

```mermaid
classDiagram
    class Notification {
        <<abstract>>
        -String recipient
        -String message
        +send() void
        #isValidRecipient(String recipient) boolean
        #format(String message) String
        #deliver(String recipient, String content) void
        +equals(Object o) boolean
        +hashCode() int
        +toString() String
    }
    class EmailNotification {
        #isValidRecipient(String recipient) boolean
        #format(String message) String
        #deliver(String recipient, String content) void
    }
    class SmsNotification {
        -int MAX_LENGTH$
        #isValidRecipient(String recipient) boolean
        #format(String message) String
        #deliver(String recipient, String content) void
    }
    class PushNotification {
        #deliver(String recipient, String content) void
    }
    Notification <|-- EmailNotification
    Notification <|-- SmsNotification
    Notification <|-- PushNotification
```

```java
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Objects;
import java.util.Set;

abstract class Notification {
    private final String recipient;
    private final String message;

    protected Notification(String recipient, String message) {
        this.recipient = Objects.requireNonNull(recipient);
        this.message = Objects.requireNonNull(message);
    }

    // Khung cố định: final nên lớp con không đổi được quy trình
    public final void send() {
        if (!isValidRecipient(recipient)) {
            System.out.println("[SKIP] " + this);
            return;
        }
        deliver(recipient, format(message));
        System.out.println("[LOG ] " + this);
    }

    // Có sẵn cách làm, lớp con ghi đè nếu cần
    protected boolean isValidRecipient(String recipient) {
        return !recipient.isBlank();
    }

    protected String format(String message) {
        return message.strip();
    }

    // Bắt buộc lớp con cung cấp
    protected abstract void deliver(String recipient, String content);

    @Override
    public final boolean equals(Object o) {
        if (this == o) {
            return true;
        }
        if (o == null || getClass() != o.getClass()) {
            return false;
        }
        Notification other = (Notification) o;
        return recipient.equals(other.recipient) && message.equals(other.message);
    }

    @Override
    public final int hashCode() {
        return Objects.hash(getClass(), recipient, message);
    }

    @Override
    public String toString() {
        return getClass().getSimpleName() + " to " + recipient;
    }
}

class EmailNotification extends Notification {
    EmailNotification(String recipient, String message) {
        super(recipient, message);
    }

    @Override
    protected boolean isValidRecipient(String recipient) {
        return super.isValidRecipient(recipient) && recipient.contains("@");
    }

    @Override
    protected String format(String message) {
        return "Subject: Notice | " + super.format(message);
    }

    @Override
    protected void deliver(String recipient, String content) {
        System.out.println("Email -> " + recipient + ": " + content);
    }
}

class SmsNotification extends Notification {
    private static final int MAX_LENGTH = 20;

    SmsNotification(String recipient, String message) {
        super(recipient, message);
    }

    @Override
    protected boolean isValidRecipient(String recipient) {
        return recipient.matches("0\\d{9}");
    }

    @Override
    protected String format(String message) {
        String text = super.format(message);
        return text.length() <= MAX_LENGTH ? text : text.substring(0, MAX_LENGTH - 3) + "...";
    }

    @Override
    protected void deliver(String recipient, String content) {
        System.out.println("SMS   -> " + recipient + ": " + content);
    }
}

class PushNotification extends Notification {
    PushNotification(String recipient, String message) {
        super(recipient, message);
    }

    @Override
    protected void deliver(String recipient, String content) {
        System.out.println("Push  -> " + recipient + ": " + content);
    }
}

public class Main {
    public static void main(String[] args) {
        String message = "Your order has been shipped";
        Set<Notification> queue = new LinkedHashSet<>(List.of(
                new EmailNotification("an@example.com", message),
                new SmsNotification("0901234567", message),
                new PushNotification("device-01", message),
                new EmailNotification("wrong-address", message)));

        queue.add(new EmailNotification("an@example.com", message));   // trùng
        System.out.println("Queue size: " + queue.size());

        for (Notification n : queue) {
            n.send();
        }
    }
}
```

**Kết quả:**

```text
Queue size: 4
Email -> an@example.com: Subject: Notice | Your order has been shipped
[LOG ] EmailNotification to an@example.com
SMS   -> 0901234567: Your order has be...
[LOG ] SmsNotification to 0901234567
Push  -> device-01: Your order has been shipped
[LOG ] PushNotification to device-01
[SKIP] EmailNotification to wrong-address
```

![send là khung cố định ở lớp cha, các bước bên trong do từng lớp con ghi đè](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/04-template.png)

**Các kỹ thuật được dùng:**

| Kỹ thuật | Ở đâu | Mục |
| :--- | :--- | :---: |
| Lớp cha gọi phương thức bị ghi đè (Template Method) | `send()` gọi `format()`, `deliver()` | 6 |
| Chặn ghi đè bằng `final` | `send()`, `equals()`, `hashCode()` | 4.5 |
| Bắt buộc ghi đè | `deliver()` là `abstract` | 8.1 |
| Ghi đè tùy chọn, có sẵn mặc định | `PushNotification` không ghi đè `format()` | 5 |
| Mở rộng bằng `super` | `super.format(message)`, `super.isValidRecipient(...)` | 5 |
| Thay thế hẳn | `isValidRecipient()` của `SmsNotification` | 5 |
| `equals` và `hashCode` đi cùng nhau | Loại thông báo trùng trong `LinkedHashSet` | 7 |

- `this` trong `"[LOG ] " + this` gọi `toString()`. `getClass()` trả về lớp thật nên lớp cha viết một lần mà in đúng tên từng loại.
- Email sai địa chỉ bị bỏ qua, vì bước kiểm tra nằm trong khung `send()`, không loại nào né được.
- Thêm kênh Zalo chỉ cần viết một lớp mới có `deliver()`.

---

## 13. Thiết kế để ghi đè an toàn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Khi viết một lớp cho người khác kế thừa, hãy chủ động quyết định từng phương thức thuộc loại nào:

| Ý định | Khai báo | Ví dụ |
| :--- | :--- | :--- |
| Lớp con **phải** tự làm | `protected abstract` | `deliver()` |
| Lớp con **có thể** làm khác | `protected`, có sẵn phần thân | `format()` |
| **Không ai** được đổi | `final` | `send()` |
| Chuyện nội bộ | `private` | Phương thức phụ |

**Nguyên tắc cho người viết lớp cha:**

- Đừng gọi phương thức có thể bị ghi đè trong **constructor**.
- Ghi rõ trong Javadoc: phương thức nào **được gọi từ đâu**, lớp con có cần gọi `super` không.
- Lớp không định cho kế thừa thì để `final`.

**Nguyên tắc cho người viết lớp con:**

- Giữ đúng **ý nghĩa** của phương thức, không chỉ đúng chữ ký. Trình biên dịch không kiểm tra được chuyện `size()` trả về số âm hay `save()` không lưu gì cả. Đây là [nguyên tắc Liskov](./03-inheritance.md#113-nguyên-tắc-thay-thế-liskov).
- Đừng ghi đè chỉ để ném `UnsupportedOperationException`. Đó là dấu hiệu không nên kế thừa.
- Đọc tài liệu của lớp cha trước khi quyết định có gọi `super` hay không.

---

## 14. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Viết `equals(Point p)` thay vì `equals(Object o)` | Thành nạp chồng, `contains`, `HashSet` hoạt động sai. Luôn viết `@Override` |
| 2 | Ghi đè `equals` mà quên `hashCode` | `HashSet` chứa phần tử trùng, `HashMap` tìm không ra khóa |
| 3 | `hashCode` dùng thuộc tính mà `equals` không dùng | Hai đối tượng bằng nhau có mã băm khác nhau, vi phạm giao ước |
| 4 | Sửa thuộc tính tham gia `hashCode` sau khi cho vào `HashSet` | Đối tượng bị "lạc", để thuộc tính `final` |
| 5 | Quên `public` khi cài đặt phương thức interface | Lỗi biên dịch, vì hẹp hơn `public` |
| 6 | Đổi kiểu trả về `int` thành `long` hoặc `Integer` | Lỗi biên dịch, kiểu nguyên thủy phải giữ nguyên |
| 7 | Ném thêm checked exception mới | Lỗi biên dịch, bọc vào `RuntimeException` hoặc xử lý tại chỗ |
| 8 | Viết `method()` thay vì `super.method()` | Đệ quy vô hạn, `StackOverflowError` |
| 9 | Quên gọi `super.method()` khi lớp cha cần | Mất phần xử lý chung, thường không có lỗi rõ ràng |
| 10 | Tưởng ghi đè được phương thức `static`, `private` | Chạy bản của lớp cha |
| 11 | Ghi đè phương thức `default` từ package khác | Không phải ghi đè, khai báo `protected` ở lớp cha |
| 12 | Gọi phương thức bị ghi đè trong constructor của cha | Chạy khi lớp con chưa khởi tạo |
| 13 | Tưởng ép kiểu lên cha thì gọi được bản của cha | Vẫn chạy bản của lớp con, chỉ `super` mới gọi được bản cha |
| 14 | In mật khẩu trong `toString()` | Lộ thông tin qua log |

---

## 15. Tóm tắt nhanh

> [!NOTE]
> - Ghi đè là lớp con viết lại phần thân của phương thức **cùng tên, cùng danh sách tham số**.
> - **Trình biên dịch hỏi kiểu của biến** (được gọi không, chữ ký nào), **JVM hỏi đối tượng thật** (chạy bản nào).
> - JVM dùng **bảng phương thức** nên việc chọn rất nhanh. `super.method()`, `static` thì cố định, không chọn lúc chạy.
> - `@Override` không tạo ra ghi đè, chỉ nhờ trình biên dịch **kiểm tra**. Luôn viết.
> - Quy tắc: tham số **giống hệt**, kiểu trả về giống hoặc là **lớp con**, mức truy cập **không hẹp hơn**, checked exception **không rộng hơn**.
> - Không ghi đè được `final`, `static`, `private`, constructor, và `default` ở package khác.
> - `this.method()` viết trong lớp cha vẫn chạy **bản của lớp con**. Đó là nền của mẫu **Template Method**.
> - Ghi đè **`equals`** thì phải ghi đè **`hashCode`**, dùng cùng các thuộc tính, và nên để chúng `final`.
> - Overload chọn **chữ ký** lúc biên dịch, override chọn **bản** lúc chạy. Overload luôn xảy ra trước.
> - Thiết kế lớp cha: `abstract` cho phần bắt buộc, `protected` cho phần tùy chọn, `final` cho phần không được đổi.

---

## 16. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 16.1. Dễ: Dòng nào là ghi đè?

Lớp cha có bốn phương thức. Với mỗi phương thức ở lớp con, hãy trả lời: ghi đè, nạp chồng, hay lỗi biên dịch?

```java
class Parent {
    void a(int x) { }
    protected Object b() { return null; }
    public void c() { }
    static void d() { }
}

class Child extends Parent {
    void a(long x) { }               // 1
    public String b() { return ""; } // 2
    void c() { }                     // 3
    static void d() { }              // 4
}
```

<details>
<summary><b>Gợi ý</b></summary>

So từng thứ một: danh sách tham số có giống hệt không, kiểu trả về có giống hoặc là con không, mức truy cập có bị hẹp lại không, có phải `static` không.

</details>

<details>
<summary><b>Lời giải</b></summary>

| Dòng | Kết luận | Vì sao |
| :---: | :--- | :--- |
| 1 | Nạp chồng | Tham số khác nhau (`long` và `int`), nên `Child` có cả hai phương thức |
| 2 | Ghi đè, hợp lệ | `String` là con của `Object`, và `public` rộng hơn `protected` |
| 3 | **Lỗi biên dịch** | Cha là `public`, con để mặc định là hẹp hơn |
| 4 | Che khuất, không phải ghi đè | Phương thức `static` không ghi đè được |

Nếu đặt `@Override` lên cả bốn dòng thì trình biên dịch sẽ báo lỗi ở dòng 1, 3 và 4. Đó là lý do nên **luôn** viết `@Override`: để máy kiểm tra giúp.

</details>

### 16.2. Vừa: Thông báo qua nhiều kênh

Viết lớp `Notification` có phương thức `send(String message)` in ra nội dung. Lớp `EmailNotification` thêm dòng tiêu đề **trước**, lớp `SmsNotification` cắt nội dung còn 10 ký tự rồi mới gửi. Cả hai phải dùng lại bản của cha.

**Kết quả cần in ra** khi gửi `Your order has shipped` lần lượt qua hai kênh:

```text
Subject: Hello
Sending: Your order has shipped
Sending: Your order...
```

<details>
<summary><b>Gợi ý</b></summary>

Email: làm việc của mình trước rồi gọi `super.send(message)`. SMS: đổi tham số rồi đưa bản đã cắt cho `super.send(...)`. Cẩn thận khi chuỗi ngắn hơn 10 ký tự.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;

class Notification {
    void send(String message) {
        System.out.println("Sending: " + message);
    }
}

class EmailNotification extends Notification {
    @Override
    void send(String message) {
        System.out.println("Subject: Hello");
        super.send(message);
    }
}

class SmsNotification extends Notification {
    private static final int LIMIT = 10;

    @Override
    void send(String message) {
        String text = message.length() > LIMIT ? message.substring(0, LIMIT) + "..." : message;
        super.send(text);
    }
}

public class Main {
    public static void main(String[] args) {
        for (Notification n : List.of(new EmailNotification(), new SmsNotification())) {
            n.send("Your order has shipped");
        }
    }
}
```

Quên chữ `super.` trong `send` là gọi lại chính mình mãi mãi, tới khi tràn stack (`StackOverflowError`). Hãy thử xóa một lần để thấy lỗi trông ra sao.

</details>

### 16.3. Khó: Lỗi giấu trong constructor

Đoạn code dưới đây chạy được nhưng in ra `null`. Giải thích vì sao, rồi sửa lại.

```java
class Page {
    Page() {
        System.out.println("Title: " + title());
    }

    String title() {
        return "Untitled";
    }
}

class HomePage extends Page {
    private String title = "Home";

    @Override
    String title() {
        return title;
    }
}

public class Main {
    public static void main(String[] args) {
        new HomePage();
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Viết ra giấy thứ tự khởi tạo: constructor của cha, rồi thuộc tính của con, rồi constructor của con. Khi `title()` được gọi thì đang ở bước mấy?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
Title: null
```

`Page()` chạy **trước** khi dòng `title = "Home"` được thực hiện. Nó gọi `title()`, và vì đối tượng thật là `HomePage` nên bản của con chạy, đọc phải thuộc tính còn trống.

Cách sửa: constructor của cha không gọi phương thức mà lớp con ghi đè được. Hãy đưa giá trị vào qua tham số.

```java
class Page {
    private final String title;

    Page(String title) {
        this.title = title;
        System.out.println("Title: " + title);
    }
}

class HomePage extends Page {
    HomePage() {
        super("Home");
    }
}

public class Main {
    public static void main(String[] args) {
        new HomePage();
    }
}
```

**Kết quả:**

```text
Title: Home
```

</details>

---

## 17. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Bản chất

<details>
<summary><b>Câu 1:</b> Ghi đè (override) là gì? Cần những điều kiện nào?</summary>

Là lớp con viết lại phần thân của một phương thức đã có ở lớp cha. Cần có quan hệ kế thừa (hoặc cài đặt interface), phương thức của cha phải được lớp con nhìn thấy, và chữ ký phải giống nhau.

</details>

<details>
<summary><b>Câu 2:</b> Chữ ký của phương thức gồm những gì? Kiểu trả về có thuộc chữ ký không?</summary>

Gồm tên phương thức và kiểu, thứ tự các tham số. Kiểu trả về, tên tham số, mức truy cập và `throws` không thuộc chữ ký.

</details>

<details>
<summary><b>Câu 3:</b> <code>Animal a = new Dog(); a.makeSound();</code> Trình biên dịch và JVM mỗi bên làm gì?</summary>

Trình biên dịch nhìn kiểu khai báo `Animal`, kiểm tra có `makeSound()` không và chốt chữ ký. Lúc chạy, JVM nhìn đối tượng thật là `Dog` và chạy bản của `Dog`. Việc chọn lúc chạy gọi là dynamic method dispatch.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao trình biên dịch không tự chọn luôn bản để chạy?</summary>

Vì đối tượng thật có khi chỉ biết lúc chạy, ví dụ phương thức trả về `Dog` hoặc `Cat` tùy điều kiện, hoặc duyệt một `List<Animal>` gồm nhiều loại.

</details>

<details>
<summary><b>Câu 5:</b> Bảng phương thức (vtable) là gì? Ghi đè có làm chương trình chậm đi đáng kể không?</summary>

Là bảng JVM chuẩn bị cho mỗi lớp, mỗi ô trỏ tới bản phương thức sẽ chạy. Lớp con sao bảng của cha rồi thay ô của phương thức bị ghi đè. Khi gọi chỉ cần lấy đúng ô nên rất nhanh, không phải dò ngược cây kế thừa. Vì vậy không đáng lo về tốc độ.

</details>

<details>
<summary><b>Câu 6:</b> <code>@Override</code> có bắt buộc không? Bỏ đi thì chương trình có chạy khác không?</summary>

Không bắt buộc, và bỏ đi thì chương trình chạy như cũ nếu phương thức đúng là ghi đè. Tác dụng của nó là nhờ trình biên dịch kiểm tra, báo lỗi khi gõ sai tên, sai tham số, hoặc khi lớp cha đổi phương thức.

</details>

### Quy tắc

<details>
<summary><b>Câu 7:</b> Nêu các quy tắc về kiểu trả về khi ghi đè.</summary>

`void` thì phải là `void`. Kiểu nguyên thủy phải giữ đúng kiểu đó. Kiểu tham chiếu được giữ nguyên hoặc đổi thành lớp con của nó (covariant return).

</details>

<details>
<summary><b>Câu 8:</b> Lớp cha trả về <code>int</code>, lớp con ghi đè trả về <code>Integer</code> được không?</summary>

Không, lỗi biên dịch. `Integer` không phải kiểu con của `int`, covariant return chỉ áp dụng cho kiểu tham chiếu.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không được thu hẹp mức truy cập khi ghi đè?</summary>

Vì nơi nào dùng được lớp cha thì phải dùng được lớp con. Nếu cha hứa phương thức là `public` mà con thu lại thành `private`, code đang gọi qua kiểu cha sẽ gọi vào thứ không được phép.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao cài đặt phương thức của interface mà quên <code>public</code> lại báo lỗi?</summary>

Phương thức trong interface mặc định là `public`. Không ghi gì ở lớp nghĩa là mức `default`, hẹp hơn `public`, vi phạm quy tắc không được thu hẹp.

</details>

<details>
<summary><b>Câu 11:</b> Lớp cha khai báo <code>throws IOException</code>. Lớp con được ném những gì?</summary>

Được ném `IOException`, lớp con của nó như `FileNotFoundException`, hoặc không ném gì. Được ném mọi unchecked exception. Không được ném checked exception rộng hơn như `Exception` hoặc loại không liên quan như `SQLException`.

</details>

<details>
<summary><b>Câu 12:</b> Những phương thức nào không ghi đè được?</summary>

`final`, `static` (chỉ che khuất), `private`, constructor, và phương thức mức `default` khi lớp con ở package khác.

</details>

### super và lời gọi từ lớp cha

<details>
<summary><b>Câu 13:</b> Khi nào dùng <code>super.method()</code>, khi nào viết lại hoàn toàn?</summary>

Dùng `super.method()` khi muốn làm thêm trên nền cách cũ, để không phải chép lại code và tự đúng khi lớp cha thay đổi. Viết lại hoàn toàn khi cách làm của lớp con khác hẳn.

</details>

<details>
<summary><b>Câu 14:</b> Đối tượng thật là <code>Dog</code>, ép kiểu <code>((Animal) dog).makeSound()</code> có chạy bản của <code>Animal</code> không?</summary>

Không, vẫn chạy bản của `Dog`. Ép kiểu chỉ đổi kiểu của tham chiếu, không đổi đối tượng. Chỉ có `super.makeSound()` viết bên trong lớp `Dog` mới gọi được bản của `Animal`.

</details>

<details>
<summary><b>Câu 15:</b> Lớp <code>Report</code> có <code>generate()</code> gọi <code>body()</code>. Lớp con chỉ ghi đè <code>body()</code>. Gọi <code>generate()</code> trên đối tượng lớp con thì <code>body()</code> nào chạy?</summary>

Bản của lớp con. `body()` là `this.body()`, và `this` là đối tượng lớp con, dù dòng code nằm trong lớp cha.

</details>

<details>
<summary><b>Câu 16:</b> Cũng câu trên, nếu <code>body()</code> ở lớp cha là <code>private</code> thì sao?</summary>

Chạy bản của lớp cha. Phương thức `private` không bị ghi đè, phương thức cùng tên ở lớp con là một phương thức riêng.

</details>

<details>
<summary><b>Câu 17:</b> Mẫu Template Method là gì?</summary>

Lớp cha viết một phương thức khung, thường là `final`, gọi lần lượt các bước. Các bước đó là phương thức `abstract` hoặc `protected` để lớp con ghi đè. Quy trình chung được bảo đảm, chi tiết thì mỗi lớp con một khác.

</details>

### toString, equals, hashCode

<details>
<summary><b>Câu 18:</b> Mặc định <code>equals</code> của <code>Object</code> so sánh gì? Khi nào cần ghi đè?</summary>

So sánh tham chiếu, giống `==`. Ghi đè khi hai đối tượng khác nhau trên heap nhưng cùng nội dung cần được coi là bằng nhau.

</details>

<details>
<summary><b>Câu 19:</b> Viết <code>public boolean equals(Student s)</code> sai ở đâu?</summary>

Tham số phải là `Object`. Viết `Student` thì thành nạp chồng, các lớp như `ArrayList`, `HashSet` gọi `equals(Object)` nên vẫn dùng bản mặc định. Thêm `@Override` thì trình biên dịch báo lỗi ngay.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao ghi đè <code>equals</code> thì phải ghi đè <code>hashCode</code>?</summary>

Giao ước của Java yêu cầu hai đối tượng bằng nhau phải có cùng mã băm. `HashSet`, `HashMap` dùng mã băm để chọn ngăn trước, rồi mới dùng `equals` trong ngăn. Thiếu `hashCode` thì hai đối tượng bằng nhau rơi vào hai ngăn khác nhau và không bao giờ được so.

</details>

<details>
<summary><b>Câu 21:</b> Hai đối tượng có cùng <code>hashCode</code> thì có chắc bằng nhau không?</summary>

Không. Số giá trị `int` có hạn nên các đối tượng khác nhau có thể trùng mã băm, gọi là đụng độ. Vì vậy vẫn cần `equals` để kết luận.

</details>

<details>
<summary><b>Câu 22:</b> Nêu năm tính chất của <code>equals</code>.</summary>

Phản xạ, đối xứng, bắc cầu, nhất quán, và `a.equals(null)` luôn là `false`.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao nên để các thuộc tính dùng trong <code>hashCode</code> là <code>final</code>?</summary>

Nếu chúng thay đổi sau khi đối tượng đã vào `HashSet`, mã băm đổi theo và việc tìm kiếm sẽ vào nhầm ngăn, đối tượng vẫn nằm trong tập nhưng không tìm ra được.

</details>

<details>
<summary><b>Câu 24:</b> <code>System.out.println(student)</code> gọi phương thức nào?</summary>

Gọi `toString()` của đối tượng thật. Chưa ghi đè thì in ra tên lớp kèm mã băm. Nếu `student` là `null` thì in chữ `null`, không ném lỗi.

</details>

### Trường hợp đặc biệt

<details>
<summary><b>Câu 25:</b> Phân biệt override, overload và hiding.</summary>

Override: cùng chữ ký, cha và con, chọn bản lúc chạy theo đối tượng thật. Overload: cùng tên khác tham số, chọn lúc biên dịch theo kiểu khai báo của tham số. Hiding: phương thức `static` hoặc thuộc tính trùng tên giữa cha và con, chọn lúc biên dịch theo kiểu khai báo của biến.

</details>

<details>
<summary><b>Câu 26:</b> <code>Animal</code> có <code>eat(Object)</code>. <code>Dog</code> ghi đè <code>eat(Object)</code> và thêm <code>eat(String)</code>. <code>Animal a = new Dog(); a.eat("bone")</code> chạy bản nào?</summary>

Chạy `eat(Object)` của `Dog`. Trình biên dịch nhìn kiểu `Animal` chỉ thấy `eat(Object)` nên chốt chữ ký đó. JVM sau đó chọn bản của `Dog` cho đúng chữ ký ấy, không chọn lại `eat(String)`.

</details>

<details>
<summary><b>Câu 27:</b> Phương thức mức <code>default</code> ở lớp cha có được ghi đè bởi lớp con ở package khác không?</summary>

Không, vì lớp con không nhìn thấy nó. Phương thức cùng tên ở lớp con là phương thức mới. Muốn cho ghi đè thì khai báo `protected` hoặc `public`.

</details>

<details>
<summary><b>Câu 28:</b> Lớp cha và interface cùng có phương thức <code>hello()</code> (ở interface là <code>default</code>). Lớp con kế thừa cả hai thì dùng bản nào?</summary>

Dùng bản của lớp cha. Quy tắc là lớp thắng interface. Nếu hai interface trùng nhau thì lớp con phải tự ghi đè.

</details>

<details>
<summary><b>Câu 29:</b> Lớp vô danh liên quan gì tới ghi đè?</summary>

`new Animal() { ... }` tạo một lớp con không tên và ghi đè phương thức ngay tại chỗ. Với interface chỉ có một phương thức trừu tượng thì viết gọn bằng lambda.

</details>

<details>
<summary><b>Câu 30:</b> Khi thiết kế lớp cha, khi nào dùng <code>abstract</code>, <code>protected</code>, <code>final</code>, <code>private</code> cho phương thức?</summary>

`abstract` cho việc lớp con bắt buộc phải tự làm, `protected` có sẵn phần thân cho việc lớp con có thể làm khác, `final` cho quy trình không được đổi, `private` cho chuyện nội bộ.

</details>

---

| [« Bài 3: Tính kế thừa](./03-inheritance.md) | [Về đầu trang](#bài-4-ghi-đè-phương-thức-method-overriding) | [Bài 5: Nạp chồng phương thức »](./05-method-overloading.md) |
| :--- | :---: | ---: |
