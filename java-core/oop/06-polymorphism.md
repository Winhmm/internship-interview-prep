# Bài 6: Tính đa hình (Polymorphism)

> **Java Core · OOP · Bài 6/15**
>
> Đây là tính chất thứ ba trong bốn tính chất của OOP, và là nơi các bài trước gặp nhau: [kế thừa](./03-inheritance.md) cho phép coi con như cha, [ghi đè](./04-method-overriding.md) cho phép mỗi lớp con làm theo cách riêng. Ghép hai thứ đó lại, ta có **đa hình**. Hai bài trước trả lời câu hỏi *Java hoạt động như thế nào*. Bài này trả lời câu hỏi quan trọng hơn khi đi làm: **dùng nó để viết code dễ mở rộng ra sao**, và khi nào thì không nên dùng.

**Sau bài này bạn sẽ nắm được:**

- [x] Định nghĩa đa hình, hai loại đa hình và ba điều kiện để có đa hình lúc chạy
- [x] Biến một chuỗi `if/else` theo loại thành code đa hình, và giải thích vì sao tốt hơn
- [x] Biết thứ gì đa hình, thứ gì không (thuộc tính, `static`, `private`)
- [x] Dùng đa hình qua interface: "lập trình với interface, không với lớp cụ thể"
- [x] Chọn giữa đa hình và `switch` theo kiểu với lớp `sealed`
- [x] Giải thích vì sao `List<Dog>` không phải là `List<Animal>`
- [x] Thay đổi hành vi lúc chạy bằng mẫu Strategy, và liên hệ với Spring

**Bản đồ bài học:**

```mermaid
mindmap
  root((Đa hình))
    Khái niệm
      Một lời gọi
      Nhiều cách làm
      Ba điều kiện
    Hai loại
      Lúc biên dịch
      Lúc chạy
    Ở đâu
      Tham số
      Kiểu trả về
      Danh sách
      Thuộc tính
    Qua interface
      Nhiều vai trò
      Lập trình với interface
    Ép kiểu
      instanceof
      switch theo kiểu
      sealed
    Generics
      List Dog và List Animal
      Wildcard
    Thiết kế
      Open Closed
      Strategy
      Dependency Injection
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ một câu: **nơi gọi chỉ nói "làm việc này", đối tượng tự biết làm thế nào**.
> 2. Bắt đầu từ [mục 2](#2-vì-sao-cần-đa-hình), không phải từ định nghĩa. Cho người học viết chuỗi `if/else` trước, rồi yêu cầu thêm một loại mới. Khi họ thấy phiền vì phải sửa nhiều chỗ, đa hình tự nhiên có lý do tồn tại.
> 3. Mỗi khi thấy tham số hay thuộc tính, tập hỏi: *kiểu này là lớp cụ thể hay kiểu chung? Có cần cụ thể đến vậy không?*
> 4. Khi phỏng vấn, đừng dừng ở ví dụ chó mèo. Hãy nói về `List` và `ArrayList`, hoặc cổng thanh toán ở [mục 13](#13-ví-dụ-tổng-hợp-thanh-toán-đơn-hàng).

> [!NOTE]
> **Kiến thức cần có trước:** [Inheritance](./03-inheritance.md) (upcasting, `instanceof`), [Override](./04-method-overriding.md). Interface có [bài riêng](./08-interface.md), ở đây chỉ cần biết: interface là bản cam kết "lớp này làm được những việc gì", lớp nào `implements` thì phải viết đủ các việc đó.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Khái niệm](#1-khái-niệm)
2. [Vì sao cần đa hình?](#2-vì-sao-cần-đa-hình)
3. [Kiểu khai báo và kiểu thật](#3-kiểu-khai-báo-và-kiểu-thật)
4. [Đa hình xuất hiện ở đâu?](#4-đa-hình-xuất-hiện-ở-đâu)
5. [Đa hình qua interface](#5-đa-hình-qua-interface)
6. [instanceof và switch theo kiểu](#6-instanceof-và-switch-theo-kiểu)
7. [Đa hình hay switch?](#7-đa-hình-hay-switch)
8. [Đa hình với mảng và generics](#8-đa-hình-với-mảng-và-generics)
9. [Thay đổi hành vi lúc chạy: Strategy](#9-thay-đổi-hành-vi-lúc-chạy-strategy)
10. [Dependency Injection và viết test](#10-dependency-injection-và-viết-test)
11. [Double dispatch](#11-double-dispatch)
12. [Đoán kết quả](#12-đoán-kết-quả)
13. [Ví dụ tổng hợp: thanh toán đơn hàng](#13-ví-dụ-tổng-hợp-thanh-toán-đơn-hàng)
14. [Lợi ích và cái giá](#14-lợi-ích-và-cái-giá)
15. [Lỗi thường gặp](#15-lỗi-thường-gặp)
16. [Tóm tắt nhanh](#16-tóm-tắt-nhanh)
17. [Bài tập thực hành](#17-bài-tập-thực-hành)
18. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Nhà bạn có tivi, loa và robot hút bụi, tất cả dùng chung **một chiếc điều khiển** có nút "Bắt đầu". Bấm nút khi trỏ vào tivi thì tivi chiếu phim. Trỏ vào loa thì loa phát nhạc. Trỏ vào robot thì robot đi hút bụi.

Chiếc điều khiển **không biết** nó đang điều khiển cái gì. Nó chỉ gửi đúng một tín hiệu "Bắt đầu", còn làm gì là việc của từng thiết bị. Mai bạn mua thêm quạt thông minh, chiếc điều khiển cũ vẫn dùng được, không phải sửa.

Một tín hiệu, nhiều cách phản ứng. Đó là **đa hình**.

![Một nút Play trên điều khiển, tivi chiếu phim, loa phát nhạc, máy hút bụi bắt đầu chạy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Đa hình (polymorphism)** | Cùng một lời gọi, mỗi đối tượng làm một kiểu | Nút "Bắt đầu" của điều khiển |
| **Kiểu chung** | Lớp cha hoặc interface dùng để khai báo biến | "Thiết bị điện" |
| **Upcasting** | Coi đối tượng cụ thể như kiểu chung, tự động và an toàn | "Tivi là một thiết bị" |
| **Downcasting** | Coi kiểu chung như kiểu cụ thể, phải kiểm tra | "Thiết bị này có phải tivi không?" |
| `instanceof` | Câu hỏi "có phải loại này không?" | Nhìn nhãn trên hộp |
| **Open/Closed** | Thêm tính năng bằng code mới, không sửa code cũ | Cắm thêm thiết bị, không đục lại ổ điện |
| **Strategy** | Tháo lắp được cách làm trong lúc chạy | Thay đầu mũi khoan |
| **Dependency Injection** | Đưa thứ cần dùng từ ngoài vào, không tự tạo bên trong | Quán được giao cà phê tới, không tự trồng |
| **Factory** | Nơi duy nhất quyết định tạo đối tượng nào | Quầy nhận đơn trong bếp |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 5.1 đến 5.3 | Thay được chuỗi `if/else` bằng đa hình |
| **Lần hai** | 5.4, 6, 8.1, 9, 10, 13 | Dùng Strategy, hiểu vì sao Spring cần interface |
| **Khi ôn phỏng vấn** | 7, 8.2, 8.3, 11, 12 | So sánh với `switch`, generics, câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#17-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Khái niệm

### 1.1. Đa hình là gì?

**Đa hình** (polymorphism, tiếng Hy Lạp: *poly* là nhiều, *morph* là hình dạng) là khả năng **cùng một lời gọi** cho ra **hành vi khác nhau**, tùy đối tượng nhận lời gọi.

> [!TIP]
> **Hình dung dễ nhớ:** ổ cắm điện trên tường. Ổ cắm chỉ biết "cấp điện", không cần biết bạn cắm quạt, đèn hay nồi cơm. Mỗi thiết bị nhận cùng một nguồn điện nhưng làm việc của riêng nó. Mua thêm máy xay sinh tố thì **không phải sửa lại ổ cắm**.

![Một lời gọi draw() cho ba đối tượng, mỗi đối tượng vẽ theo cách riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-idea.png)

```java
abstract class Shape {
    abstract void draw();
}

class Circle extends Shape {
    @Override
    void draw() {
        System.out.println("Draw a circle");
    }
}

class Square extends Shape {
    @Override
    void draw() {
        System.out.println("Draw a square");
    }
}

class Triangle extends Shape {
    @Override
    void draw() {
        System.out.println("Draw a triangle");
    }
}

public class Main {
    public static void main(String[] args) {
        Shape[] shapes = {new Circle(), new Square(), new Triangle()};
        for (Shape s : shapes) {
            s.draw();            // một dòng code, ba kết quả
        }
    }
}
```

**Kết quả:**

```text
Draw a circle
Draw a square
Draw a triangle
```

### 1.2. Ba điều kiện

Đa hình lúc chạy cần đủ ba điều kiện:

1. Có quan hệ **kế thừa** (`extends`) hoặc **cài đặt interface** (`implements`).
2. Lớp con **ghi đè** phương thức.
3. Gọi phương thức qua **biến kiểu chung** (lớp cha hoặc interface) đang trỏ tới đối tượng lớp con.

Trong ví dụ trên: `Circle extends Shape`, `Circle` ghi đè `draw()`, và gọi qua biến `Shape s`. Thiếu điều kiện thứ ba, ví dụ viết `new Circle().draw()`, thì chương trình vẫn chạy đúng, nhưng bạn chưa tận dụng được gì.

![Ba mảnh ghép của đa hình: quan hệ cha con, ghi đè, và gọi qua kiểu chung](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-three-conditions.png)

### 1.3. Hai loại đa hình

| | Đa hình lúc biên dịch | Đa hình lúc chạy |
| :--- | :--- | :--- |
| Tên khác | Static polymorphism, compile-time | Dynamic polymorphism, runtime |
| Thực hiện bằng | [Nạp chồng](./05-method-overloading.md) (overload) | [Ghi đè](./04-method-overriding.md) (override) |
| Ai chọn bản để chạy | Trình biên dịch, theo kiểu khai báo của tham số | JVM, theo đối tượng thật |
| Cần kế thừa | Không | Có |
| Ví dụ | `println(int)`, `println(String)` | `shape.draw()` |

Khi người ta chỉ nói "đa hình", gần như luôn là **đa hình lúc chạy**. Từ đây tới cuối bài cũng vậy.

> [!NOTE]
> Generics đôi khi được gọi là loại thứ ba, *đa hình tham số*: một lớp `ArrayList<E>` làm việc được với mọi kiểu `E`. Khi phỏng vấn cho vị trí thực tập, trả lời hai loại ở trên là đủ.

---

## 2. Vì sao cần đa hình?

### 2.1. Cách không dùng đa hình

Tính phí giao hàng theo loại. Cách nghĩ ra đầu tiên thường là dùng một biến đánh dấu loại, rồi `if/else`:

```java
class Delivery {
    String type;
    double weight;

    Delivery(String type, double weight) {
        this.type = type;
        this.weight = weight;
    }
}

public class Main {
    static double fee(Delivery d) {
        if (d.type.equals("STANDARD")) {
            return 20 + d.weight * 2;
        } else if (d.type.equals("EXPRESS")) {
            return 50 + d.weight * 5;
        }
        return 0;
    }

    static int days(Delivery d) {
        if (d.type.equals("STANDARD")) {
            return 4;
        } else if (d.type.equals("EXPRESS")) {
            return 1;
        }
        return 0;
    }

    public static void main(String[] args) {
        System.out.println(fee(new Delivery("EXPRESS", 3)));
        System.out.println(fee(new Delivery("DRONE", 3)));
    }
}
```

**Kết quả:**

```text
65.0
0.0
```

Chạy được, nhưng có ba vấn đề:

- **Thêm loại `DRONE` phải sửa mọi hàm** có chuỗi `if`: `fee`, `days`, và mọi chỗ khác trong dự án. Quên một chỗ là lỗi.
- **Quên thì không ai báo.** Dòng cuối in ra `0.0`, tức là giao hàng miễn phí, chứ không báo lỗi gì.
- Quy định của một loại bị **xé lẻ** ra nhiều hàm. Muốn biết "giao nhanh" hoạt động thế nào phải đọc khắp nơi.

### 2.2. Cách dùng đa hình

Mỗi loại thành một lớp, tự biết cách tính của mình:

```java
import java.util.List;

abstract class Delivery {
    protected final double weight;

    protected Delivery(double weight) {
        this.weight = weight;
    }

    abstract double fee();

    abstract int days();
}

class StandardDelivery extends Delivery {
    StandardDelivery(double weight) {
        super(weight);
    }

    @Override
    double fee() {
        return 20 + weight * 2;
    }

    @Override
    int days() {
        return 4;
    }
}

class ExpressDelivery extends Delivery {
    ExpressDelivery(double weight) {
        super(weight);
    }

    @Override
    double fee() {
        return 50 + weight * 5;
    }

    @Override
    int days() {
        return 1;
    }
}

class DroneDelivery extends Delivery {          // loại mới: chỉ thêm lớp này
    DroneDelivery(double weight) {
        super(weight);
    }

    @Override
    double fee() {
        return 100;
    }

    @Override
    int days() {
        return 0;
    }
}

public class Main {
    static void printAll(List<Delivery> deliveries) {        // không phải sửa
        for (Delivery d : deliveries) {
            System.out.println(d.getClass().getSimpleName() + ": " + d.fee() + ", " + d.days() + " day(s)");
        }
    }

    public static void main(String[] args) {
        printAll(List.of(new StandardDelivery(3), new ExpressDelivery(3), new DroneDelivery(3)));
    }
}
```

**Kết quả:**

```text
StandardDelivery: 26.0, 4 day(s)
ExpressDelivery: 65.0, 1 day(s)
DroneDelivery: 100.0, 0 day(s)
```

![Dùng if thì thêm một loại phải sửa mọi hàm, dùng đa hình thì chỉ thêm một lớp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-if-vs-poly.png)

| | Chuỗi `if/else` | Đa hình |
| :--- | :--- | :--- |
| Thêm loại mới | Sửa mọi hàm có `if` | Thêm **một lớp**, không sửa code cũ |
| Quên xử lý một loại | Chạy sai âm thầm | **Lỗi biên dịch**, vì phương thức `abstract` chưa được viết |
| Quy định của một loại | Nằm rải rác | Nằm gọn trong một lớp |
| Gõ sai tên loại | `"EXPRES"` vẫn biên dịch được | Sai tên lớp là lỗi biên dịch |

### 2.3. Nguyên tắc Open/Closed

Điều vừa đạt được có tên: **Open/Closed Principle**, chữ **O** trong SOLID: *mở cho việc mở rộng, đóng với việc sửa đổi*. Thêm tính năng bằng cách **viết code mới**, không phải bằng cách **sửa code đang chạy tốt**. Code cũ không bị đụng tới thì không thể hỏng vì tính năng mới.

> [!WARNING]
> Đa hình không làm cho `if` biến mất hoàn toàn. Vẫn cần **một chỗ** quyết định tạo đối tượng nào, ví dụ đọc chữ `"EXPRESS"` từ form rồi tạo `ExpressDelivery`. Khác biệt là chỉ còn một chỗ, thay vì rải khắp dự án. Chỗ đó thường được gọi là **factory**, xem [mục 4.2](#42-kiểu-trả-về).

---

## 3. Kiểu khai báo và kiểu thật

### 3.1. Hai câu hỏi

![Biến Shape s trỏ tới Circle: trình biên dịch nhìn Shape để biết được gọi gì, JVM nhìn Circle để chọn bản chạy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-two-questions.png)

Với `Shape s = new Circle();`, luôn tách ra hai câu hỏi (chi tiết ở [bài 4, mục 2](./04-method-overriding.md#2-jvm-chọn-phương-thức-như-thế-nào)):

| Câu hỏi | Ai trả lời | Dựa vào |
| :--- | :--- | :--- |
| **Được gọi** những phương thức nào? | Trình biên dịch | Kiểu khai báo `Shape` |
| Gọi rồi thì **chạy bản nào**? | JVM | Kiểu thật `Circle` |

Vì vậy, phương thức chỉ có ở lớp con thì không gọi được qua biến kiểu cha:

```java
class Shape {
    void draw() {
        System.out.println("Draw");
    }
}

class Circle extends Shape {
    double radius() {
        return 5;
    }
}

public class Main {
    public static void main(String[] args) {
        Shape s = new Circle();
        s.draw();
        System.out.println(s.radius());
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:17: error: cannot find symbol
        System.out.println(s.radius());
                            ^
  symbol:   method radius()
  location: variable s of type Shape
```

Đây không phải là hạn chế khó chịu, mà là cái giá hợp lý: nơi gọi **hứa** chỉ dùng những gì mọi `Shape` đều có, nhờ đó nó chạy được với **mọi** `Shape`, kể cả những lớp chưa ra đời.

### 3.2. Những thứ không đa hình

Chỉ **phương thức thường** (không `static`, không `private`) mới đa hình:

```java
class Parent {
    String name = "parent field";

    static String type() {
        return "parent static";
    }

    String describe() {
        return "parent method";
    }
}

class Child extends Parent {
    String name = "child field";

    static String type() {
        return "child static";
    }

    @Override
    String describe() {
        return "child method";
    }
}

public class Main {
    public static void main(String[] args) {
        Parent p = new Child();
        System.out.println(p.name);
        System.out.println(p.type());
        System.out.println(p.describe());
    }
}
```

**Kết quả:**

```text
parent field
parent static
child method
```

| Thành phần | Chọn theo | Đa hình? |
| :--- | :--- | :---: |
| Phương thức thường | Đối tượng thật | **Có** |
| Thuộc tính | Kiểu khai báo | Không |
| Phương thức `static` | Kiểu khai báo | Không |
| Phương thức `private` | Lớp chứa lời gọi | Không |
| Constructor | Lớp ghi sau `new` | Không |
| Phương thức `final` | Không ghi đè được, chỉ có một bản | Không có gì để chọn |
| Tham số khi nạp chồng | Kiểu khai báo của tham số | Không |

Đây là thêm một lý do để thuộc tính luôn `private` và truy cập qua phương thức: phương thức thì đa hình, thuộc tính thì không.

---

## 4. Đa hình xuất hiện ở đâu?

Bất cứ chỗ nào ghi được một **kiểu**, bạn có thể ghi kiểu chung thay cho lớp cụ thể.

### 4.1. Tham số

Một phương thức phục vụ mọi lớp con:

```java
class Employee {
    double salary() {
        return 1000;
    }
}

class Manager extends Employee {
    @Override
    double salary() {
        return super.salary() + 500;
    }
}

public class Main {
    static void pay(Employee e) {                // nhận mọi loại nhân viên
        System.out.println("Pay " + e.salary());
    }

    public static void main(String[] args) {
        pay(new Employee());
        pay(new Manager());
    }
}
```

**Kết quả:**

```text
Pay 1000.0
Pay 1500.0
```

**Đọc code:** `pay` được viết **một lần** với tham số kiểu `Employee`. Đưa `Manager` vào vẫn được, vì quản lý *cũng là* một nhân viên. Lúc chạy, `e.salary()` gọi đúng bản của đối tượng thật: nhân viên 1000, quản lý 1000 + 500. Mai kia có thêm lớp `Intern`, `pay` không phải sửa chữ nào.

### 4.2. Kiểu trả về

Phương thức khai báo trả về kiểu chung, còn bên trong tự quyết định tạo lớp nào. Nơi gọi không cần biết tên lớp cụ thể. Mẫu này gọi là **factory method**:

```java
interface Notifier {
    void send(String message);
}

class EmailNotifier implements Notifier {
    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

class SmsNotifier implements Notifier {
    @Override
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}

class NotifierFactory {
    static Notifier create(String channel) {
        return switch (channel) {
            case "EMAIL" -> new EmailNotifier();
            case "SMS" -> new SmsNotifier();
            default -> throw new IllegalArgumentException("Unknown channel: " + channel);
        };
    }
}

public class Main {
    public static void main(String[] args) {
        Notifier n = NotifierFactory.create("SMS");
        n.send("Your order has been shipped");
    }
}
```

**Kết quả:**

```text
SMS: Your order has been shipped
```

Đây là "chỗ duy nhất" còn `switch` đã nhắc ở mục 2.3. Để ý nhánh `default` **ném lỗi** chứ không trả về `null` hay một giá trị giả.

### 4.3. Danh sách và mảng

`List<Shape>` chứa lẫn `Circle` và `Square`, duyệt bằng một vòng lặp như ở mục 1.1. Đây là dạng gặp nhiều nhất.

### 4.4. Thuộc tính

Một đối tượng **giữ** một đối tượng khác qua kiểu chung. Đây là dạng quan trọng nhất trong thiết kế, vì cho phép **thay** phần bên trong mà không sửa lớp bên ngoài. [Mục 9](#9-thay-đổi-hành-vi-lúc-chạy-strategy) nói kỹ về dạng này.

---

## 5. Đa hình qua interface

### 5.1. Những lớp không liên quan gì nhau

Kế thừa đòi hỏi quan hệ "là một". Chim, máy bay và siêu nhân không có cha chung hợp lý nào, nhưng đều **bay được**. Interface cho phép đa hình dựa trên **khả năng**:

![Bird và Airplane thuộc hai cây kế thừa khác nhau nhưng cùng cài đặt Flyable](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-interface.png)

```java
import java.util.List;

interface Flyable {
    void fly();
}

class Animal {
}

class Bird extends Animal implements Flyable {
    @Override
    public void fly() {
        System.out.println("Bird flaps its wings");
    }
}

class Vehicle {
}

class Airplane extends Vehicle implements Flyable {
    @Override
    public void fly() {
        System.out.println("Airplane starts its engines");
    }
}

public class Main {
    public static void main(String[] args) {
        List<Flyable> flyers = List.of(new Bird(), new Airplane());
        for (Flyable f : flyers) {
            f.fly();
        }
    }
}
```

**Kết quả:**

```text
Bird flaps its wings
Airplane starts its engines
```

**Đọc code:** danh sách `flyers` chứa một con chim và một chiếc máy bay, hai thứ chẳng họ hàng gì. Chúng đứng chung được vì cùng hứa "tôi biết `fly()`". Vòng lặp chỉ dựa vào lời hứa đó, mỗi đối tượng bay theo cách của mình.

### 5.2. Một đối tượng, nhiều vai trò

Lớp chỉ `extends` được một lớp, nhưng `implements` được nhiều interface. Cùng một đối tượng `Bird` có thể được nhìn như `Bird`, `Animal`, `Flyable` hay `Object`, tùy nơi dùng cần vai trò nào:

```java
interface Flyable {
    void fly();
}

interface Swimmable {
    void swim();
}

class Duck implements Flyable, Swimmable {
    @Override
    public void fly() {
        System.out.println("Duck flies");
    }

    @Override
    public void swim() {
        System.out.println("Duck swims");
    }
}

public class Main {
    static void crossRiver(Swimmable s) {
        s.swim();
    }

    static void crossMountain(Flyable f) {
        f.fly();
    }

    public static void main(String[] args) {
        Duck duck = new Duck();
        crossRiver(duck);
        crossMountain(duck);
    }
}
```

**Kết quả:**

```text
Duck swims
Duck flies
```

`crossRiver` chỉ thấy phần "biết bơi", không biết và không cần biết con vịt còn bay được.

### 5.3. Lập trình với interface, không với lớp cụ thể

Bạn đã dùng nguyên tắc này mỗi ngày:

```java
List<String> names = new ArrayList<>();      // nên
ArrayList<String> names = new ArrayList<>(); // không nên, trừ khi thật sự cần
```

Khai báo là `List` thì sau này đổi sang `LinkedList` hay `List.of(...)` chỉ sửa **một chỗ** sau chữ `new`. Quan trọng hơn là ở **tham số**:

```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.List;
import java.util.Set;

public class Main {
    static int sumStrict(ArrayList<Integer> numbers) {        // chỉ nhận ArrayList
        int total = 0;
        for (int n : numbers) {
            total += n;
        }
        return total;
    }

    static int sum(Collection<Integer> numbers) {             // nhận List, Set, Queue...
        int total = 0;
        for (int n : numbers) {
            total += n;
        }
        return total;
    }

    public static void main(String[] args) {
        System.out.println(sum(new ArrayList<>(List.of(1, 2, 3))));
        System.out.println(sum(List.of(4, 5)));
        System.out.println(sum(Set.of(6, 7)));
        System.out.println(sumStrict(new ArrayList<>(List.of(1, 2, 3))));
    }
}
```

**Kết quả:**

```text
6
9
13
6
```

**Quy tắc thực tế:** khai báo kiểu **chung nhất mà vẫn đủ dùng**. Chỉ cần duyệt qua thì `Collection`. Cần lấy theo vị trí thì `List`. Đừng chung tới mức thành `Object`, vì khi đó không gọi được gì.

### 5.4. Đa hình có sẵn trong Java

| Bạn viết | Đa hình ở đâu |
| :--- | :--- |
| `System.out.println(obj)` | Gọi `obj.toString()` của đối tượng thật |
| `list.contains(x)` | Gọi `equals()` của đối tượng thật |
| `Collections.sort(list)` | Gọi `compareTo()` của từng phần tử |
| `Map<K, V> m = new HashMap<>()` | `HashMap`, `TreeMap`, `LinkedHashMap` cùng là `Map` |
| `Connection conn = DriverManager.getConnection(...)` | Driver MySQL hay PostgreSQL đều trả về đối tượng cài đặt `Connection` |
| `try (...) { }` | Tự gọi `close()` của bất kỳ đối tượng `AutoCloseable` nào |

Người viết `println` từ những năm 1990 không hề biết tới lớp `Student` của bạn, nhưng nó vẫn in đúng. Đó là sức mạnh của đa hình: **code cũ gọi được code mới**.

---

## 6. instanceof và switch theo kiểu

### 6.1. Khi cần thứ chỉ lớp con mới có

Cách dùng cơ bản của `instanceof` và ép kiểu đã có ở [bài 3, mục 9](./03-inheritance.md#9-ép-kiểu-và-instanceof). Điều cần nhớ ở đây là: `instanceof` **đi ngược lại** đa hình. Đa hình là "không cần biết loại nào", còn `instanceof` là "phải biết loại nào". Trước khi viết, hãy hỏi: *có thể đưa việc này thành một phương thức ghi đè không?*

`instanceof` vẫn hợp lý khi:

- Viết `equals(Object o)`.
- Không sửa được các lớp đó (của thư viện).
- Việc cần làm **không thuộc trách nhiệm** của lớp, ví dụ vẽ giao diện cho một đối tượng nghiệp vụ.

Biến kiểu chung giống một chiếc hộp dán nhãn chung chung. Cần thứ cụ thể bên trong thì phải nhìn nhãn trước khi mở:

![Ép kiểu bừa gây ClassCastException, kiểm tra bằng instanceof trước thì an toàn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-casting.png)

### 6.2. switch theo kiểu

Từ **Java 21**, `switch` xét được theo kiểu, gọn hơn chuỗi `instanceof`:

```java
public class Main {
    static String describe(Object o) {
        return switch (o) {
            case null -> "nothing";
            case Integer i when i < 0 -> "negative number";
            case Integer i -> "number " + i;
            case String s -> "text of length " + s.length();
            default -> "something else";
        };
    }

    public static void main(String[] args) {
        System.out.println(describe(-5));
        System.out.println(describe(42));
        System.out.println(describe("Java"));
        System.out.println(describe(null));
        System.out.println(describe(3.14));
    }
}
```

**Kết quả:**

```text
negative number
number 42
text of length 4
nothing
something else
```

- `when` thêm điều kiện cho một nhánh.
- Không có `case null` thì gặp `null` sẽ ném `NullPointerException`.
- Nhánh **cụ thể** phải đứng trước nhánh **chung**. Viết ngược lại thì trình biên dịch báo lỗi:

```java
class Animal { }

class Dog extends Animal { }

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        String name = switch (a) {
            case Animal x -> "animal";
            case Dog d -> "dog";
        };
        System.out.println(name);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:10: error: this case label is dominated by a preceding case label
            case Dog d -> "dog";
                 ^
```

**Cách sửa:** đưa `case Dog d` lên trước `case Animal x`. Mọi con chó đều là động vật, nên nếu nhánh `Animal` đứng trước thì nhánh `Dog` không bao giờ được chạy tới, và Java báo ngay cho bạn biết.

### 6.3. Kết hợp với sealed

Interface `sealed` liệt kê sẵn toàn bộ lớp con ([bài 3, mục 10.2](./03-inheritance.md#102-lớp-sealed-java-17)), nên trình biên dịch biết `switch` đã đủ hay chưa. Quên một loại là **lỗi biên dịch**:

```java
sealed interface Shape permits Circle, Square, Triangle { }

record Circle(double radius) implements Shape { }

record Square(double side) implements Shape { }

record Triangle(double base, double height) implements Shape { }

public class Main {
    static double area(Shape s) {
        return switch (s) {
            case Circle c -> Math.PI * c.radius() * c.radius();
            case Square q -> q.side() * q.side();
        };
    }

    public static void main(String[] args) {
        System.out.println(area(new Square(3)));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:11: error: the switch expression does not cover all possible input values
        return switch (s) {
               ^
```

Nhờ vậy không cần nhánh `default`. Và cũng **đừng** thêm `default` ở đây: có nó thì khi thêm loại mới, trình biên dịch sẽ không nhắc bạn nữa.

---

## 7. Đa hình hay switch?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Vậy `switch` trên lớp `sealed` cũng an toàn, có phải lúc nào cũng nên dùng đa hình? Không. Hai cách mạnh ở hai chiều **ngược nhau**:

![Đa hình xếp code theo loại nên dễ thêm loại, switch xếp code theo việc nên dễ thêm việc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-two-axes.png)

| | Đa hình (ghi đè) | `switch` trên `sealed` |
| :--- | :--- | :--- |
| Code được xếp theo | **Loại**: mỗi lớp chứa mọi việc của nó | **Việc**: mỗi hàm chứa cách làm cho mọi loại |
| Thêm **loại** mới | Dễ: thêm một lớp | Phải sửa mọi `switch` (trình biên dịch chỉ ra chỗ) |
| Thêm **việc** mới | Phải sửa mọi lớp | Dễ: thêm một hàm |
| Người khác thêm loại được không | Được | Không, danh sách đã đóng |
| Hợp với | Danh sách loại **còn mở rộng**: cổng thanh toán, kênh thông báo | Danh sách loại **đã cố định**: trạng thái đơn hàng, kết quả thành công hoặc thất bại |

**Cách chọn nhanh:** hỏi xem tương lai dễ thêm thứ gì hơn.

- Hay thêm **loại**: dùng đa hình.
- Loại đã cố định, hay thêm **việc**: dùng `sealed` và `switch`.
- Hành vi **thuộc về** đối tượng (hình tự biết diện tích của nó): nghiêng về đa hình.
- Chưa rõ: bắt đầu bằng đa hình, vì đó là cách quen thuộc hơn trong code Java.

> [!NOTE]
> Chỉ có hai trường hợp và chỉ dùng ở **một chỗ** thì `if/else` đơn giản là đủ. Tạo ba lớp và một interface cho việc đó là làm phức tạp quá mức.

---

## 8. Đa hình với mảng và generics

Mục này là phần tóm tắt. Bài đầy đủ, có hình và bài tập, là [Wildcard](../generics/04-wildcards.md) trong phần Generics.

### 8.1. List\<Dog\> không phải là List\<Animal\>

`Dog` là `Animal`, nên nhiều người nghĩ `List<Dog>` cũng là `List<Animal>`. **Không phải**:

```java
import java.util.ArrayList;
import java.util.List;

class Animal { }

class Dog extends Animal { }

public class Main {
    public static void main(String[] args) {
        List<Dog> dogs = new ArrayList<>();
        List<Animal> animals = dogs;
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:11: error: incompatible types: List<Dog> cannot be converted to List<Animal>
        List<Animal> animals = dogs;
                               ^
```

![Nếu cho phép gán, ta có thể thêm mèo vào danh sách chó qua biến animals](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-list-animal.png)

**Vì sao Java cấm?** Giả sử cho phép. Khi đó `animals` và `dogs` cùng trỏ tới **một** danh sách, và dòng `animals.add(new Cat())` hoàn toàn hợp lệ. Thế là trong danh sách chó có một con mèo, và `Dog d = dogs.get(0)` sẽ hỏng.

Phân biệt cho rõ:

| Viết | Được không? |
| :--- | :---: |
| `List<Animal> list = new ArrayList<Animal>();` rồi `list.add(new Dog())` | Được |
| `List<Animal> list = new ArrayList<Dog>();` | Không |
| `List<Dog> list = new ArrayList<Dog>();` | Được, `ArrayList` là `List`, còn phần trong `<>` giống nhau |

### 8.2. Wildcard: khi chỉ cần đọc

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Muốn viết một phương thức nhận cả `List<Dog>` lẫn `List<Cat>`, dùng `? extends Animal`, nghĩa là "danh sách của **một loại nào đó** thuộc `Animal`":

```java
import java.util.List;

class Animal {
    String sound() {
        return "...";
    }
}

class Dog extends Animal {
    @Override
    String sound() {
        return "Woof!";
    }
}

class Cat extends Animal {
    @Override
    String sound() {
        return "Meow!";
    }
}

public class Main {
    static void makeAllSound(List<? extends Animal> animals) {
        for (Animal a : animals) {
            System.out.println(a.sound());
        }
    }

    public static void main(String[] args) {
        List<Dog> dogs = List.of(new Dog(), new Dog());
        List<Cat> cats = List.of(new Cat());
        makeAllSound(dogs);
        makeAllSound(cats);
    }
}
```

**Kết quả:**

```text
Woof!
Woof!
Meow!
```

Đổi lại, bên trong `makeAllSound` **không thêm được** phần tử vào danh sách, vì không biết nó là danh sách của loại nào. Đọc thì an toàn, ghi thì không, nên Java chỉ cho đọc.

### 8.3. Mảng thì khác

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Mảng ra đời trước generics và **cho phép** gán, đổi lại là lỗi lúc chạy:

```java
class Animal { }

class Dog extends Animal { }

class Cat extends Animal { }

public class Main {
    public static void main(String[] args) {
        Animal[] animals = new Dog[2];
        animals[0] = new Dog();
        System.out.println("Dog added");
        animals[1] = new Cat();
    }
}
```

**Kết quả:**

```text
Dog added
Exception in thread "main" java.lang.ArrayStoreException: Cat
	at Main.main(Main.java:12)
```

JVM nhớ mảng này thật ra là `Dog[]` nên từ chối con mèo. Generics chuyển lỗi này từ lúc chạy sang lúc biên dịch, đó là một lý do nên dùng `List` thay cho mảng.

---

## 9. Thay đổi hành vi lúc chạy: Strategy

### 9.1. Kế thừa thì cố định, thuộc tính thì thay được

Đã là `ExpressDelivery` thì mãi là `ExpressDelivery`. Nếu cách làm cần **đổi trong lúc chạy**, hoặc có nhiều phần cùng thay đổi, thì đưa phần đó ra thành một interface, và giữ nó trong **thuộc tính**. Mẫu này tên là **Strategy** (chiến lược, học kỹ ở [bài Strategy](../../design-patterns/behavioral/01-strategy.md)):

![Cart giữ một DiscountPolicy trong thuộc tính, có thể thay bằng chính sách khác lúc chạy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-strategy.png)

```java
interface DiscountPolicy {
    long apply(long price);
}

class NoDiscount implements DiscountPolicy {
    @Override
    public long apply(long price) {
        return price;
    }
}

class PercentDiscount implements DiscountPolicy {
    private final int percent;

    PercentDiscount(int percent) {
        this.percent = percent;
    }

    @Override
    public long apply(long price) {
        return price * (100 - percent) / 100;
    }
}

class Cart {
    private final long price;
    private DiscountPolicy policy = new NoDiscount();

    Cart(long price) {
        this.price = price;
    }

    void setPolicy(DiscountPolicy policy) {
        this.policy = policy;
    }

    long total() {
        return policy.apply(price);           // không biết đang dùng chính sách nào
    }
}

public class Main {
    public static void main(String[] args) {
        Cart cart = new Cart(200000);
        System.out.println(cart.total());

        cart.setPolicy(new PercentDiscount(10));
        System.out.println(cart.total());
    }
}
```

**Kết quả:**

```text
200000
180000
```

`Cart` không có một chữ `if` nào về khuyến mãi. Tết này thêm chính sách mới thì viết thêm một lớp.

> [!TIP]
> Giá trị mặc định là `NoDiscount` thay vì `null`. Nhờ vậy `total()` không phải kiểm tra `if (policy != null)`. Một đối tượng "không làm gì cả" như vậy gọi là **Null Object**.

### 9.2. Viết gọn bằng lambda

`DiscountPolicy` chỉ có một phương thức trừu tượng, nên không cần tạo lớp cho những chính sách đơn giản:

```java
interface DiscountPolicy {
    long apply(long price);
}

public class Main {
    static void checkout(long price, DiscountPolicy policy) {
        System.out.println("Pay " + policy.apply(price));
    }

    public static void main(String[] args) {
        checkout(200000, price -> price);
        checkout(200000, price -> price - 30000);
        checkout(200000, price -> price >= 100000 ? price / 2 : price);
    }
}
```

**Kết quả:**

```text
Pay 200000
Pay 170000
Pay 100000
```

Mỗi lambda là một đối tượng cài đặt `DiscountPolicy`. Đây vẫn là đa hình: `checkout` gọi `policy.apply(...)` mà không biết phần thân là gì. `list.sort(comparator)` cũng chính là Strategy: thuật toán sắp xếp cố định, còn cách so sánh thì bạn đưa vào.

---

## 10. Dependency Injection và viết test

### 10.1. Nhận từ ngoài vào, không tự tạo

Ở mục 9, `Cart` nhận chính sách từ bên ngoài. Cách làm này có tên là **Dependency Injection** (DI, tiêm phụ thuộc): lớp chỉ khai báo **cần gì**, qua kiểu interface, còn đưa cái gì vào là việc của bên ngoài.

```java
// Khó thay, khó test
class OrderService {
    private final EmailSender sender = new GmailSender();
}

// Dễ thay, dễ test
class OrderService {
    private final EmailSender sender;

    OrderService(EmailSender sender) {
        this.sender = sender;
    }
}
```

**Khác nhau ở đâu?** Bản trên tự `new GmailSender()`, nên muốn đổi sang SMS hay chạy thử mà không gửi thật thì phải **mở lớp ra sửa**. Bản dưới nhận từ constructor, nên ai tạo `OrderService` thì người đó quyết định: `new OrderService(new GmailSender())` hay `new OrderService(new FakeSender())`.

### 10.2. Lợi ích rõ nhất: viết test

Khi test, ta không muốn gửi email thật. Nhờ đa hình, chỉ cần đưa vào một bản **giả**:

![OrderService chỉ biết interface EmailSender, khi chạy thật nhận GmailSender, khi test nhận FakeSender](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-di.png)

```java
import java.util.ArrayList;
import java.util.List;

interface EmailSender {
    void send(String to, String content);
}

class OrderService {
    private final EmailSender sender;

    OrderService(EmailSender sender) {
        this.sender = sender;
    }

    void placeOrder(String customer) {
        // ... lưu đơn hàng ...
        sender.send(customer, "Order confirmed");
    }
}

class FakeSender implements EmailSender {          // chỉ ghi lại, không gửi thật
    final List<String> sent = new ArrayList<>();

    @Override
    public void send(String to, String content) {
        sent.add(to + ": " + content);
    }
}

public class Main {
    public static void main(String[] args) {
        FakeSender fake = new FakeSender();
        new OrderService(fake).placeOrder("an@example.com");

        System.out.println(fake.sent);
        System.out.println(fake.sent.size() == 1 ? "TEST PASSED" : "TEST FAILED");
    }
}
```

**Kết quả:**

```text
[an@example.com: Order confirmed]
TEST PASSED
```

**Đọc code:** `OrderService` không hề biết mình đang cầm bản giả, nó chỉ gọi `send` như thường. Bản giả thay vì gửi email thì ghi vào danh sách `sent`. Test chỉ cần mở danh sách đó ra xem: có đúng một thư, đúng người nhận, đúng nội dung. Không cần mạng, không cần tài khoản email, chạy xong trong tích tắc.

### 10.3. Liên hệ với Spring

Spring Boot làm đúng việc này thay bạn. Bạn khai báo interface trong constructor, Spring tìm lớp cài đặt phù hợp và đưa vào:

```java
@Service
class OrderService {
    private final EmailSender sender;

    OrderService(EmailSender sender) {      // Spring tự truyền GmailSender vào đây
        this.sender = sender;
    }
}

@Component
class GmailSender implements EmailSender { ... }
```

Khi học Spring, nhiều người thuộc cú pháp nhưng không trả lời được "vì sao phải tách interface". Câu trả lời nằm ở bài này: để **thay được phần cài đặt** (đổi nhà cung cấp, hoặc bản giả khi test) mà không sửa `OrderService`.

> [!NOTE]
> Nếu có **hai** lớp cùng cài đặt `EmailSender`, Spring không biết chọn lớp nào và báo lỗi khi khởi động. Khi đó dùng `@Primary` hoặc `@Qualifier` để chỉ rõ.

---

## 11. Double dispatch

*Phần nâng cao, lần đầu học có thể bỏ qua.*

> [!NOTE]
> Mục nâng cao, có thể bỏ qua ở lần đọc đầu.

Đa hình của Java chỉ xét **một** đối tượng: đối tượng đứng trước dấu chấm. **Tham số** thì không, vì tham số thuộc về [nạp chồng](./05-method-overloading.md#7-chọn-theo-kiểu-khai-báo-không-theo-đối-tượng-thật), chọn theo kiểu khai báo. Muốn kết quả phụ thuộc vào kiểu thật của **cả hai** đối tượng (ví dụ kéo, búa, bao) thì dùng mẹo **gọi hai lần**, đổi vai người nhận:

```java
abstract class Hand {
    abstract String against(Hand other);       // lần 1: chọn theo this

    abstract String againstRock();             // lần 2: chọn theo other

    abstract String againstPaper();
}

class Rock extends Hand {
    @Override
    String against(Hand other) {
        return other.againstRock();
    }

    @Override
    String againstRock() {
        return "draw";
    }

    @Override
    String againstPaper() {
        return "Paper beats Rock";
    }
}

class Paper extends Hand {
    @Override
    String against(Hand other) {
        return other.againstPaper();
    }

    @Override
    String againstRock() {
        return "Paper beats Rock";
    }

    @Override
    String againstPaper() {
        return "draw";
    }
}

public class Main {
    public static void main(String[] args) {
        Hand a = new Rock();
        Hand b = new Paper();
        System.out.println(a.against(b));
        System.out.println(b.against(a));
        System.out.println(a.against(a));
    }
}
```

**Kết quả:**

```text
Paper beats Rock
Paper beats Rock
draw
```

`a.against(b)` chọn bản của `Rock` theo `a`. Bên trong, `other.againstRock()` chọn bản của `Paper` theo `b`. Hai lần đa hình, xét được cả hai. Mẫu thiết kế **Visitor** xây trên ý tưởng này. Ngày nay, `switch` theo kiểu với `sealed` thường dễ đọc hơn.

---

## 12. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Hãy tự ghi ra giấy trước khi mở đáp án.

### 12.1. Đa hình trong danh sách

```java
import java.util.List;

class Animal {
    String sound() {
        return "...";
    }
}

class Dog extends Animal {
    @Override
    String sound() {
        return "Woof!";
    }
}

class Puppy extends Dog {
}

public class Main {
    public static void main(String[] args) {
        for (Animal a : List.of(new Animal(), new Dog(), new Puppy())) {
            System.out.println(a.sound());
        }
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
...
Woof!
Woof!
```

`Puppy` không ghi đè `sound()` nên dùng bản gần nhất phía trên là của `Dog`. Kiểu khai báo của biến `a` không ảnh hưởng gì tới việc chọn bản.

</details>

### 12.2. toString trong lớp cha

```java
class Item {
    int price() {
        return 100;
    }

    @Override
    public String toString() {
        return "Price: " + price();
    }
}

class SaleItem extends Item {
    @Override
    int price() {
        return super.price() / 2;
    }
}

public class Main {
    public static void main(String[] args) {
        Item item = new SaleItem();
        System.out.println(item);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
Price: 50
```

`toString()` viết ở `Item`, nhưng bên trong gọi `this.price()`. `this` là đối tượng `SaleItem`, nên chạy bản của `SaleItem`. Đa hình hoạt động cả với lời gọi từ bên trong lớp cha.

</details>

### 12.3. Thuộc tính và phương thức

```java
class Account {
    int level = 1;

    int getLevel() {
        return level;
    }
}

class VipAccount extends Account {
    int level = 10;

    @Override
    int getLevel() {
        return level;
    }
}

public class Main {
    public static void main(String[] args) {
        Account a = new VipAccount();
        System.out.println(a.level);
        System.out.println(a.getLevel());
        System.out.println(((VipAccount) a).level);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
1
10
10
```

`a.level` là thuộc tính nên theo kiểu khai báo `Account`, ra 1. `a.getLevel()` là phương thức nên chạy bản của `VipAccount`, ra 10. Sau khi ép kiểu, biểu thức có kiểu khai báo là `VipAccount`, nên thuộc tính ra 10.

</details>

### 12.4. Truyền đối tượng vào phương thức

```java
class Shape {
    String name() {
        return "Shape";
    }
}

class Circle extends Shape {
    @Override
    String name() {
        return "Circle";
    }
}

class Square extends Shape {
    @Override
    String name() {
        return "Square";
    }
}

public class Main {
    static void replace(Shape s) {
        s = new Square();
        System.out.println(s.name());
    }

    public static void main(String[] args) {
        Shape shape = new Circle();
        replace(shape);
        System.out.println(shape.name());
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
Square
Circle
```

Trong `replace`, tham số `s` là **bản sao của tham chiếu**. Gán `s = new Square()` chỉ đổi bản sao, biến `shape` bên ngoài vẫn trỏ tới `Circle`. Đa hình không làm thay đổi quy tắc truyền tham số của Java.

</details>

### 12.5. Ép kiểu sai

```java
class Animal { }

class Dog extends Animal { }

class Cat extends Animal { }

public class Main {
    public static void main(String[] args) {
        Animal a = new Cat();
        if (a instanceof Dog d) {
            System.out.println("It is a dog");
        } else {
            System.out.println("Not a dog");
        }
        try {
            Dog d = (Dog) a;
            System.out.println("Cast OK");
        } catch (ClassCastException e) {
            System.out.println("Cannot cast");
        }
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
Not a dog
Cannot cast
```

`(Dog) a` biên dịch được vì `Dog` là lớp con của `Animal`, nhưng đối tượng thật là `Cat` nên JVM ném `ClassCastException`. `a instanceof Dog d` thì an toàn: sai kiểu chỉ trả về `false`.

</details>

---

## 13. Ví dụ tổng hợp: thanh toán đơn hàng

**Yêu cầu:** một cửa hàng cần phần thanh toán.

- Nhiều **phương thức thanh toán**: tiền mặt, thẻ (phí 2%), ví điện tử (phải đủ số dư). Sẽ còn thêm nữa.
- Nhiều **chính sách giảm giá**, thay được lúc chạy.
- Kết quả thanh toán chỉ có hai loại, thành công hoặc thất bại, và **cố định**. Nơi gọi phải xử lý cả hai.
- Phần xử lý chính không được sửa khi thêm phương thức hay chính sách mới.

```mermaid
classDiagram
    class PaymentMethod {
        <<interface>>
        +name() String
        +fee(long amount) long
        +pay(long amount) PaymentResult
    }
    class DiscountPolicy {
        <<interface>>
        +apply(long price) long
    }
    class PaymentResult {
        <<sealed interface>>
    }
    class Checkout {
        -DiscountPolicy discount
        +process(long price, PaymentMethod method) void
    }
    PaymentMethod <|.. Cash
    PaymentMethod <|.. Card
    PaymentMethod <|.. EWallet
    PaymentResult <|.. Success
    PaymentResult <|.. Failure
    Checkout --> DiscountPolicy : giữ
    Checkout ..> PaymentMethod : nhận qua tham số
    PaymentMethod ..> PaymentResult : trả về
```

```java
import java.util.List;
import java.util.Objects;

// Kết quả: danh sách loại đã cố định nên dùng sealed
sealed interface PaymentResult permits Success, Failure { }

record Success(String code, long paid) implements PaymentResult { }

record Failure(String reason) implements PaymentResult { }

// Phương thức thanh toán: còn mở rộng nên dùng interface thường
interface PaymentMethod {
    String name();

    PaymentResult pay(long amount);

    default long fee(long amount) {         // mặc định không tính phí
        return 0;
    }
}

class Cash implements PaymentMethod {
    @Override
    public String name() {
        return "Cash";
    }

    @Override
    public PaymentResult pay(long amount) {
        return new Success("CASH", amount);
    }
}

class Card implements PaymentMethod {
    private final String lastDigits;

    Card(String lastDigits) {
        this.lastDigits = lastDigits;
    }

    @Override
    public String name() {
        return "Card *" + lastDigits;
    }

    @Override
    public long fee(long amount) {
        return amount * 2 / 100;
    }

    @Override
    public PaymentResult pay(long amount) {
        return new Success("CARD-" + lastDigits, amount);
    }
}

class EWallet implements PaymentMethod {
    private long balance;

    EWallet(long balance) {
        this.balance = balance;
    }

    @Override
    public String name() {
        return "E-Wallet";
    }

    @Override
    public PaymentResult pay(long amount) {
        if (amount > balance) {
            return new Failure("Need " + amount + " but only have " + balance);
        }
        balance -= amount;
        return new Success("WALLET", amount);
    }
}

interface DiscountPolicy {
    long apply(long price);
}

class Checkout {
    private final DiscountPolicy discount;

    Checkout(DiscountPolicy discount) {
        this.discount = Objects.requireNonNull(discount);
    }

    void process(long price, PaymentMethod method) {
        long discounted = discount.apply(price);
        long total = discounted + method.fee(discounted);
        PaymentResult result = method.pay(total);

        String message = switch (result) {
            case Success s -> "OK, paid " + s.paid() + " (" + s.code() + ")";
            case Failure f -> "FAILED, " + f.reason();
        };
        System.out.println(method.name() + ": " + message);
    }
}

public class Main {
    public static void main(String[] args) {
        EWallet wallet = new EWallet(150000);
        List<PaymentMethod> methods = List.of(new Cash(), new Card("4417"), wallet, wallet);

        System.out.println("--- normal day ---");
        Checkout normal = new Checkout(price -> price);
        for (PaymentMethod m : methods) {
            normal.process(100000, m);
        }

        System.out.println("--- sale day: 50% off ---");
        Checkout sale = new Checkout(price -> price / 2);
        sale.process(100000, new Card("4417"));
        sale.process(100000, wallet);
    }
}
```

**Kết quả:**

```text
--- normal day ---
Cash: OK, paid 100000 (CASH)
Card *4417: OK, paid 102000 (CARD-4417)
E-Wallet: OK, paid 100000 (WALLET)
E-Wallet: FAILED, Need 100000 but only have 50000
--- sale day: 50% off ---
Card *4417: OK, paid 51000 (CARD-4417)
E-Wallet: OK, paid 50000 (WALLET)
```

![Checkout gọi pay qua interface PaymentMethod, bốn lần thanh toán cho ra ba kết quả OK và một kết quả FAILED](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/06-checkout.png)

**Các kỹ thuật được dùng:**

| Kỹ thuật | Ở đâu | Mục |
| :--- | :--- | :---: |
| Đa hình qua interface | `PaymentMethod` với ba lớp | 5 |
| Danh sách kiểu chung | `List<PaymentMethod>` | 4.3 |
| Strategy, đưa vào qua constructor | `DiscountPolicy` trong `Checkout` | 9, 10 |
| Lambda làm chiến lược | `price -> price / 2` | 9.2 |
| `sealed` và `switch`, không cần `default` | Xử lý `PaymentResult` | 6.3 |
| Hành vi mặc định, ghi đè khi cần | `fee()` là `default`, chỉ `Card` ghi đè | 5 |

- Ví xuất hiện hai lần trong danh sách và là **cùng một đối tượng**: lần đầu còn 150.000 nên trả được 100.000, lần sau còn 50.000 nên thất bại. Tới ngày giảm giá thì vừa đủ.
- Thêm phương thức mới như chuyển khoản: viết một lớp `BankTransfer implements PaymentMethod`. `Checkout` không đổi một dòng.
- Thêm loại kết quả mới, ví dụ `Pending`: trình biên dịch chỉ ra đúng chỗ `switch` cần bổ sung.
- Thất bại do không đủ tiền là chuyện bình thường nên được **trả về** như một kết quả, không ném exception.

---

## 14. Lợi ích và cái giá

| Lợi ích | Giải thích |
| :--- | :--- |
| Dễ mở rộng | Thêm loại mới bằng cách thêm lớp, không sửa code cũ |
| Ít `if/else` | Mỗi loại tự lo phần của mình |
| Thay thế được | Đổi `MySQL` sang `PostgreSQL`, `Gmail` sang bản giả khi test |
| Giảm phụ thuộc | Nơi gọi chỉ biết kiểu chung, không biết lớp cụ thể |
| Dùng lại được | Một `sort` dùng cho mọi kiểu dữ liệu |

| Cái giá | Giải thích |
| :--- | :--- |
| Khó lần theo code | Đọc `method.pay()` không biết ngay bản nào chạy. Trong IntelliJ, `Ctrl + Alt + B` liệt kê các lớp cài đặt |
| Nhiều lớp, nhiều file | Không đáng khi chỉ có hai trường hợp ở một chỗ |
| Dễ trừu tượng hóa quá sớm | Interface chỉ có một lớp cài đặt, và không dự định có thêm hay cần thay khi test, thì chưa cần |
| Lớp con có thể phá cam kết | Ghi đè sai ý nghĩa thì nơi gọi hỏng. Xem [nguyên tắc Liskov](./03-inheritance.md#113-nguyên-tắc-thay-thế-liskov) |

Về tốc độ thì không phải lo: JVM dùng [bảng phương thức](./04-method-overriding.md#23-bảng-phương-thức) nên việc chọn bản để chạy rất nhanh.

---

## 15. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Chuỗi `instanceof` để chọn hành vi | Thêm loại mới phải sửa nhiều chỗ. Đưa thành phương thức ghi đè |
| 2 | Tưởng thuộc tính cũng đa hình | `p.name` theo kiểu khai báo. Để `private` và dùng phương thức |
| 3 | Gọi phương thức riêng của lớp con qua biến kiểu cha | Lỗi biên dịch. Xem lại thiết kế, hoặc kiểm tra bằng `instanceof` |
| 4 | Ép kiểu mà không kiểm tra | `ClassCastException`. Dùng `if (a instanceof Dog d)` |
| 5 | Khai báo `ArrayList<String> list` ở tham số | Chỉ nhận đúng `ArrayList`. Dùng `List` hoặc `Collection` |
| 6 | Gán `List<Dog>` cho `List<Animal>` | Lỗi biên dịch. Dùng `List<? extends Animal>` khi chỉ đọc |
| 7 | Tự `new` lớp cụ thể bên trong service | Khó thay, khó test. Nhận qua constructor |
| 8 | Thêm `default` vào `switch` trên `sealed` | Mất lời nhắc của trình biên dịch khi thêm loại mới |
| 9 | Lớp con ghi đè để ném `UnsupportedOperationException` | Phá cam kết của lớp cha. Tách interface nhỏ hơn |
| 10 | Dùng `Object` làm kiểu chung cho mọi thứ | Không gọi được gì, phải ép kiểu khắp nơi |
| 11 | Tạo interface cho mọi lớp "phòng khi cần" | Rối thêm mà không có lợi. Tạo khi có lý do thật |
| 12 | Quên `@Override`, gõ sai tên phương thức | Không có đa hình, âm thầm chạy bản của lớp cha |

---

## 16. Tóm tắt nhanh

> [!NOTE]
> - **Đa hình:** cùng một lời gọi, mỗi đối tượng làm theo cách riêng.
> - Hai loại: **lúc biên dịch** (nạp chồng) và **lúc chạy** (ghi đè). Nói "đa hình" thường là loại thứ hai.
> - Ba điều kiện: kế thừa hoặc `implements`, có ghi đè, gọi qua biến **kiểu chung**.
> - **Kiểu khai báo** quyết định được gọi gì, **đối tượng thật** quyết định chạy bản nào.
> - Chỉ phương thức thường đa hình. Thuộc tính, `static`, `private` thì không.
> - Lợi ích lớn nhất: **thêm loại mới mà không sửa code cũ** (Open/Closed).
> - Khai báo kiểu chung nhất mà vẫn đủ dùng: `List` thay cho `ArrayList`.
> - Hay thêm **loại** thì dùng đa hình. Loại cố định, hay thêm **việc** thì dùng `sealed` với `switch`.
> - `List<Dog>` **không phải** `List<Animal>`. Chỉ đọc thì dùng `List<? extends Animal>`.
> - Giữ kiểu interface trong thuộc tính và nhận qua constructor: thay được lúc chạy (**Strategy**), dễ test, và là nền của **Dependency Injection** trong Spring.

---

## 17. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 17.1. Dễ: Đoán kết quả: cái gì đa hình, cái gì không?

```java
class Phone {
    String brand = "generic";

    String ring() {
        return "ring";
    }

    static String kind() {
        return "phone";
    }

    void call() {
        System.out.println(brand + " " + ring());
    }
}

class SmartPhone extends Phone {
    String brand = "smart";

    @Override
    String ring() {
        return "music";
    }

    static String kind() {
        return "smartphone";
    }
}

public class Main {
    public static void main(String[] args) {
        Phone p = new SmartPhone();
        p.call();
        System.out.println(p.brand);
        System.out.println(((SmartPhone) p).brand);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Chỉ phương thức thường mới đa hình. `call()` được viết trong lớp `Phone`, nên chữ `brand` trong đó là `brand` của ai?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
generic music
generic
smart
```

`ring()` đa hình nên ra `music`. Còn `brand` là thuộc tính: chọn theo **kiểu khai báo** ở nơi viết code. Ép kiểu thành `SmartPhone` thì mới nhìn thấy `brand` thứ hai. Phương thức `static kind()` cũng không đa hình, nên hãy luôn gọi bằng tên lớp: `Phone.kind()`.

</details>

### 17.2. Vừa: Xóa chuỗi if

Đoạn code này tính phí giao hàng. Mỗi lần thêm hãng vận chuyển lại phải sửa hàm. Viết lại bằng đa hình, để thêm hãng mới chỉ cần thêm một lớp.

```java
static int fee(String type, int km) {
    if (type.equals("bike")) {
        return 10 + km * 2;
    } else if (type.equals("truck")) {
        return 50 + km;
    } else {
        return 0;               // tự đến lấy
    }
}
```

**Kết quả cần in ra** với quãng đường 20 km:

```text
Bike: 50
Truck: 70
Pickup: 0
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi nhánh `if` thành một lớp cài đặt chung một interface `Shipping` có `name()` và `fee(int km)`. Nơi gọi chỉ còn một vòng lặp trên `List<Shipping>`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;

interface Shipping {
    String name();

    int fee(int km);
}

class BikeShipping implements Shipping {
    @Override
    public String name() {
        return "Bike";
    }

    @Override
    public int fee(int km) {
        return 10 + km * 2;
    }
}

class TruckShipping implements Shipping {
    @Override
    public String name() {
        return "Truck";
    }

    @Override
    public int fee(int km) {
        return 50 + km;
    }
}

class StorePickup implements Shipping {
    @Override
    public String name() {
        return "Pickup";
    }

    @Override
    public int fee(int km) {
        return 0;
    }
}

public class Main {
    public static void main(String[] args) {
        for (Shipping s : List.of(new BikeShipping(), new TruckShipping(), new StorePickup())) {
            System.out.println(s.name() + ": " + s.fee(20));
        }
    }
}
```

Bản mới dài hơn, đổi lại có hai lợi ích. Gõ nhầm `"bkie"` ở bản cũ thì phí thành 0 mà không ai báo, ở bản mới thì không biên dịch được. Và người thêm hãng thứ tư không phải mở lại code của ba hãng cũ.

</details>

### 17.3. Khó: Máy tính biểu thức

Biểu diễn biểu thức `(2 + 3) * 4` bằng các đối tượng lồng nhau. Mỗi đối tượng biết tự tính giá trị (`eval`) và tự in ra (`toString`).

```java
Expr e = new Multiply(new Add(new Num(2), new Num(3)), new Num(4));
System.out.println(e + " = " + e.eval());
```

**Kết quả cần in ra:**

```text
((2 + 3) * 4) = 20
```

<details>
<summary><b>Gợi ý</b></summary>

`Num` trả về con số nó giữ. `Add` không cần biết hai vế là số hay là biểu thức khác, chỉ cần gọi `left.eval() + right.eval()`. Dùng `record` cho gọn.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
interface Expr {
    int eval();
}

record Num(int value) implements Expr {
    @Override
    public int eval() {
        return value;
    }

    @Override
    public String toString() {
        return String.valueOf(value);
    }
}

record Add(Expr left, Expr right) implements Expr {
    @Override
    public int eval() {
        return left.eval() + right.eval();
    }

    @Override
    public String toString() {
        return "(" + left + " + " + right + ")";
    }
}

record Multiply(Expr left, Expr right) implements Expr {
    @Override
    public int eval() {
        return left.eval() * right.eval();
    }

    @Override
    public String toString() {
        return "(" + left + " * " + right + ")";
    }
}

public class Main {
    public static void main(String[] args) {
        Expr e = new Multiply(new Add(new Num(2), new Num(3)), new Num(4));
        System.out.println(e + " = " + e.eval());
    }
}
```

Không có câu `if` nào, nhưng tính được biểu thức lồng sâu bao nhiêu tầng cũng được. Mỗi nút chỉ lo việc của mình rồi nhờ hai nút con. Trình biên dịch và máy tính bỏ túi thật cũng dựa trên ý tưởng này. Tự làm thêm: viết `Subtract`, và để ý rằng ba lớp cũ không phải sửa.

</details>

---

## 18. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Khái niệm

<details>
<summary><b>Câu 1:</b> Đa hình là gì? Cho một ví dụ không dùng chó mèo.</summary>

Là cùng một lời gọi nhưng mỗi đối tượng làm theo cách riêng. Ví dụ `List` có thể là `ArrayList` hay `LinkedList`: gọi `list.add(x)` giống nhau, bên trong mỗi lớp thêm theo cách riêng. Hoặc `paymentMethod.pay()` với tiền mặt, thẻ, ví điện tử.

</details>

<details>
<summary><b>Câu 2:</b> Có mấy loại đa hình trong Java?</summary>

Hai loại. Đa hình lúc biên dịch thực hiện bằng nạp chồng, trình biên dịch chọn theo kiểu khai báo của tham số. Đa hình lúc chạy thực hiện bằng ghi đè, JVM chọn theo đối tượng thật.

</details>

<details>
<summary><b>Câu 3:</b> Nêu ba điều kiện để có đa hình lúc chạy.</summary>

Có kế thừa hoặc cài đặt interface, lớp con ghi đè phương thức, và gọi phương thức qua biến kiểu cha hoặc interface đang trỏ tới đối tượng lớp con.

</details>

<details>
<summary><b>Câu 4:</b> Đa hình khác kế thừa thế nào?</summary>

Kế thừa là quan hệ giữa các lớp, giúp dùng lại code và coi con như cha. Đa hình là hành vi khi gọi phương thức: cùng lời gọi mà kết quả khác nhau theo đối tượng. Kế thừa hoặc interface là điều kiện để có đa hình lúc chạy.

</details>

<details>
<summary><b>Câu 5:</b> <code>Shape s = new Circle();</code> Kiểu khai báo và kiểu thật quyết định những gì?</summary>

Kiểu khai báo `Shape` quyết định được gọi những phương thức nào, trình biên dịch kiểm tra. Kiểu thật `Circle` quyết định chạy bản nào, JVM chọn lúc chạy.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không gọi được <code>s.radius()</code> khi <code>s</code> khai báo kiểu <code>Shape</code>, dù đối tượng thật là <code>Circle</code>?</summary>

Vì trình biên dịch chỉ biết kiểu khai báo, mà `Shape` không có `radius()`. Đổi lại, code dùng `Shape` chạy được với mọi hình.

</details>

<details>
<summary><b>Câu 7:</b> Thuộc tính có tính đa hình không? Phương thức <code>static</code> và <code>private</code> thì sao?</summary>

Đều không. Thuộc tính và `static` được chọn theo kiểu khai báo, `private` thì theo lớp chứa lời gọi. Chỉ phương thức thường mới đa hình.

</details>

### Lợi ích và thiết kế

<details>
<summary><b>Câu 8:</b> Vì sao đa hình tốt hơn chuỗi <code>if/else</code> theo loại?</summary>

Thêm loại mới chỉ cần thêm một lớp, không sửa code cũ. Quên viết phương thức thì trình biên dịch báo lỗi, thay vì chạy sai âm thầm. Quy định của mỗi loại nằm gọn trong một lớp.

</details>

<details>
<summary><b>Câu 9:</b> Nguyên tắc Open/Closed là gì? Liên quan gì tới đa hình?</summary>

Mở cho việc mở rộng, đóng với việc sửa đổi: thêm tính năng bằng cách viết code mới, không sửa code đang chạy. Đa hình là công cụ chính để đạt được, vì nơi gọi chỉ phụ thuộc kiểu chung.

</details>

<details>
<summary><b>Câu 10:</b> Dùng đa hình rồi thì có hết <code>if</code> hay <code>switch</code> không?</summary>

Không hẳn. Vẫn cần một chỗ quyết định tạo đối tượng nào, thường là factory. Khác biệt là chỉ còn một chỗ thay vì rải khắp dự án.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao nên viết <code>List&lt;String&gt; list = new ArrayList&lt;&gt;()</code> thay vì <code>ArrayList&lt;String&gt; list</code>?</summary>

Phần còn lại của code chỉ phụ thuộc vào `List`, nên đổi sang lớp khác chỉ sửa một chỗ. Ở tham số thì càng quan trọng: nhận `List` thì mọi loại danh sách đều truyền vào được.

</details>

<details>
<summary><b>Câu 12:</b> Nên khai báo kiểu chung tới mức nào?</summary>

Chung nhất mà vẫn đủ dùng. Chỉ duyệt thì `Collection`, cần truy cập theo vị trí thì `List`. Không nên dùng `Object`, vì không gọi được gì hữu ích.

</details>

<details>
<summary><b>Câu 13:</b> Nêu nhược điểm của đa hình.</summary>

Khó lần theo code vì không biết ngay bản nào chạy, nhiều lớp và file hơn, dễ trừu tượng hóa quá sớm, và lớp con ghi đè sai ý nghĩa thì làm hỏng nơi gọi.

</details>

### Interface, ép kiểu và switch

<details>
<summary><b>Câu 14:</b> Đa hình qua interface khác đa hình qua lớp cha ở điểm nào?</summary>

Các lớp không cần có quan hệ 'là một' hay cha chung, chỉ cần cùng khả năng. Một lớp cài đặt được nhiều interface nên đóng được nhiều vai trò, còn lớp cha thì chỉ có một.

</details>

<details>
<summary><b>Câu 15:</b> Khi nào dùng <code>instanceof</code> là hợp lý, khi nào là dấu hiệu thiết kế chưa tốt?</summary>

Hợp lý trong `equals`, khi không sửa được các lớp, hoặc khi việc cần làm không thuộc trách nhiệm của lớp. Chưa tốt khi là chuỗi dài chọn hành vi theo loại, vốn nên là phương thức ghi đè.

</details>

<details>
<summary><b>Câu 16:</b> Upcasting và downcasting khác nhau thế nào?</summary>

Upcasting từ con lên cha, tự động và luôn an toàn. Downcasting từ cha xuống con, phải ghi rõ và có thể ném `ClassCastException`, nên kiểm tra bằng `instanceof` trước.

</details>

<details>
<summary><b>Câu 17:</b> Trong <code>switch</code> theo kiểu, vì sao phải đặt <code>case Dog</code> trước <code>case Animal</code>?</summary>

`Animal` khớp với mọi `Dog`, nên nếu đứng trước thì nhánh `Dog` không bao giờ chạy tới. Trình biên dịch báo lỗi `dominated`.

</details>

<details>
<summary><b>Câu 18:</b> <code>switch</code> trên kiểu <code>sealed</code> có gì đặc biệt?</summary>

Trình biên dịch biết toàn bộ lớp con nên kiểm tra được đã đủ trường hợp chưa. Thiếu một loại là lỗi biên dịch, không cần `default`, và không nên thêm `default` để còn được nhắc khi có loại mới.

</details>

<details>
<summary><b>Câu 19:</b> Khi nào chọn đa hình, khi nào chọn <code>sealed</code> với <code>switch</code>?</summary>

Danh sách loại còn mở rộng thì dùng đa hình, vì thêm loại chỉ là thêm lớp. Danh sách loại cố định mà hay thêm việc mới thì dùng `sealed` với `switch`, vì thêm việc chỉ là thêm hàm.

</details>

### Mảng và generics

<details>
<summary><b>Câu 20:</b> <code>Dog</code> là lớp con của <code>Animal</code>. <code>List&lt;Dog&gt;</code> có phải là <code>List&lt;Animal&gt;</code> không? Vì sao?</summary>

Không. Nếu được phép thì có thể thêm `Cat` vào danh sách chó qua biến kiểu `List<Animal>`, làm hỏng danh sách. Java chặn ngay lúc biên dịch.

</details>

<details>
<summary><b>Câu 21:</b> <code>List&lt;Animal&gt;</code> có chứa được đối tượng <code>Dog</code> không?</summary>

Có. Điều bị cấm là gán cả danh sách `List<Dog>` cho biến `List<Animal>`, còn thêm từng con chó vào `List<Animal>` thì bình thường.

</details>

<details>
<summary><b>Câu 22:</b> <code>List&lt;? extends Animal&gt;</code> nghĩa là gì? Có thêm phần tử vào được không?</summary>

Là danh sách của một loại nào đó thuộc `Animal`, nhận được cả `List<Dog>` lẫn `List<Cat>`. Đọc ra được dưới dạng `Animal`, nhưng không thêm được, vì không biết chính xác là danh sách loại nào.

</details>

<details>
<summary><b>Câu 23:</b> <code>Animal[] a = new Dog[2]; a[0] = new Cat();</code> chuyện gì xảy ra?</summary>

Biên dịch được nhưng khi chạy ném `ArrayStoreException`, vì mảng thật là `Dog[]`. Generics thì phát hiện lỗi này ngay lúc biên dịch.

</details>

### Strategy, DI và tình huống

<details>
<summary><b>Câu 24:</b> Mẫu Strategy là gì?</summary>

Tách phần hay thay đổi ra một interface, và giữ nó trong thuộc tính. Lớp chính gọi qua interface, nên thay được cách làm lúc chạy mà không sửa lớp chính. Ví dụ `DiscountPolicy` trong giỏ hàng, `Comparator` trong `sort`.

</details>

<details>
<summary><b>Câu 25:</b> Khi nào dùng Strategy thay cho tạo lớp con?</summary>

Khi hành vi cần đổi lúc chạy, hoặc khi có nhiều phần thay đổi độc lập. Dùng kế thừa thì loại bị cố định từ lúc tạo, và số lớp tăng theo số tổ hợp.

</details>

<details>
<summary><b>Câu 26:</b> Lambda có liên quan gì tới đa hình?</summary>

Lambda tạo ra một đối tượng cài đặt interface có một phương thức trừu tượng. Nơi nhận gọi qua interface mà không biết phần thân, nên đó vẫn là đa hình.

</details>

<details>
<summary><b>Câu 27:</b> Dependency Injection là gì? Vì sao cần interface?</summary>

Là lớp nhận các đối tượng nó cần từ bên ngoài, thường qua constructor, thay vì tự `new`. Khai báo bằng interface thì thay được phần cài đặt mà không sửa lớp, ví dụ đổi nhà cung cấp email hoặc dùng bản giả khi test.

</details>

<details>
<summary><b>Câu 28:</b> Trong Spring, một interface có hai lớp cài đặt đều là bean thì chuyện gì xảy ra?</summary>

Spring không biết đưa bean nào vào và báo lỗi khi khởi động. Dùng `@Primary` để chọn mặc định hoặc `@Qualifier` để chỉ rõ.

</details>

<details>
<summary><b>Câu 29:</b> Hệ thống có thanh toán bằng thẻ, sắp thêm ví điện tử và chuyển khoản. Thiết kế thế nào?</summary>

Tạo interface `PaymentMethod` với `pay(amount)`, mỗi cách là một lớp. Phần thanh toán nhận `PaymentMethod`, không biết lớp cụ thể. Một factory chọn lớp theo lựa chọn của người dùng. Thêm cách mới chỉ thêm một lớp và một dòng trong factory.

</details>

<details>
<summary><b>Câu 30:</b> Phương thức ở lớp cha gọi <code>this.price()</code>, lớp con ghi đè <code>price()</code>. Gọi qua đối tượng lớp con thì chạy bản nào?</summary>

Bản của lớp con. `this` là đối tượng thật, dù dòng code nằm trong lớp cha. Đây là nền của mẫu Template Method.

</details>

---

| [« Bài 5: Nạp chồng phương thức](./05-method-overloading.md) | [Về đầu trang](#bài-6-tính-đa-hình-polymorphism) | [Bài 7: Lớp trừu tượng »](./07-abstract-class.md) |
| :--- | :---: | ---: |
