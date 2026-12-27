# Bài 7: Lớp trừu tượng (Abstract Class)

> **Java Core · OOP · Bài 7/15**
>
> Đây là tính chất cuối cùng trong bốn tính chất của OOP, sau [đóng gói](./02-encapsulation.md), [kế thừa](./03-inheritance.md) và [đa hình](./06-polymorphism.md). Bài gồm hai phần gắn liền nhau: **trừu tượng** là một cách nghĩ (chỉ giữ lại điều quan trọng, giấu cách làm), còn **abstract class** là công cụ Java cho bạn để viết cách nghĩ đó thành code. Câu hỏi "abstract class khác interface thế nào?" gần như chắc chắn xuất hiện khi phỏng vấn Java, và bài này trả lời đầy đủ.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích trừu tượng là gì, khác đóng gói ở điểm nào
- [x] Khai báo abstract class, abstract method, và đủ các quy tắc đi kèm
- [x] Trả lời: không `new` được thì vì sao abstract class vẫn có constructor?
- [x] Kế thừa abstract class qua nhiều tầng
- [x] So sánh abstract class với interface và chọn đúng cái cần dùng
- [x] Kết hợp cả hai như cách thư viện Java đã làm với `List` và `AbstractList`
- [x] Nhận ra một lớp trừu tượng bị "rò rỉ" và sửa lại

**Bản đồ bài học:**

```mermaid
mindmap
  root((Abstraction))
    Cách nghĩ
      Làm được gì
      Giấu cách làm
      Khác đóng gói
    Abstract class
      Không new được
      Có thuộc tính
      Có constructor
      Có phương thức thường
    Abstract method
      Không có phần thân
      Lớp con phải viết
      Không private static final
    Nhiều tầng
      Viết dần từng phần
    So với interface
      Là một
      Làm được gì
      Dùng cả hai
    Thiết kế
      Template Method
      Rò rỉ trừu tượng
      Đặt tên theo mục đích
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ một câu: **abstract class là bản thiết kế viết dở**. Phần nào giống nhau thì viết sẵn, phần nào mỗi loại một khác thì chừa trống và **bắt buộc** lớp con điền vào.
> 2. Khi dạy, bắt đầu bằng câu hỏi "hãy vẽ cho tôi một *hình*". Không ai vẽ được, vì phải hỏi lại hình gì. Đó chính là lý do `Shape` nên là `abstract`.
> 3. Cho người học tự tạo lỗi: thử `new Shape()`, thử quên viết một phương thức, thử thêm `private abstract`. Thông báo lỗi của Java ở phần này rất rõ ràng.
> 4. [Mục 7](#7-abstract-class-và-interface) là phần hay bị hỏi nhất khi phỏng vấn. Đừng chỉ thuộc bảng so sánh, hãy tập trả lời "khi nào dùng cái nào" kèm ví dụ.

> [!NOTE]
> **Kiến thức cần có trước:** [Inheritance](./03-inheritance.md), [Override](./04-method-overriding.md), [Polymorphism](./06-polymorphism.md). Interface được nhắc tới để so sánh, chi tiết nằm ở [bài 8](./08-interface.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Trừu tượng là gì?](#1-trừu-tượng-là-gì)
2. [Vấn đề: lớp cha không biết trả lời](#2-vấn-đề-lớp-cha-không-biết-trả-lời)
3. [Abstract class](#3-abstract-class)
4. [Abstract method](#4-abstract-method)
5. [Kế thừa abstract class](#5-kế-thừa-abstract-class)
6. [Viết khung ở lớp cha: Template Method](#6-viết-khung-ở-lớp-cha-template-method)
7. [Abstract class và interface](#7-abstract-class-và-interface)
8. [Kết hợp cả hai: bài học từ AbstractList](#8-kết-hợp-cả-hai-bài-học-từ-abstractlist)
9. [Abstract ở những nơi khác](#9-abstract-ở-những-nơi-khác)
10. [Thiết kế mức trừu tượng tốt](#10-thiết-kế-mức-trừu-tượng-tốt)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Ví dụ tổng hợp: tài khoản ngân hàng](#12-ví-dụ-tổng-hợp-tài-khoản-ngân-hàng)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn ra phường xin một tờ đơn. Trên đơn đã **in sẵn** quốc hiệu, tiêu đề, lời cam đoan. Có vài chỗ **chừa trống** ghi "bắt buộc điền": họ tên, lý do, chữ ký.

Tờ đơn trống đó chưa dùng được. Không ai nộp một tờ đơn chưa điền gì. Nhưng nó rất có ích: ai cũng có sẵn phần chung, và **không thể quên** những ô bắt buộc, vì thiếu là bị trả lại ngay tại quầy.

**Abstract class** là tờ đơn đó: phần chung viết sẵn, phần riêng chừa trống, và "cán bộ ở quầy" là trình biên dịch.

![Mẫu đơn in sẵn phần chung và chừa các ô trống bắt buộc phải điền](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/07-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Trừu tượng (abstract)** | Mới có ý tưởng chung, chưa cụ thể | "Một món ăn" (chưa biết món gì) |
| **Lớp trừu tượng (abstract class)** | Lớp viết dở, không tạo đối tượng trực tiếp được | Tờ đơn chưa điền |
| **Phương thức trừu tượng** | Có tên, chưa có cách làm, lớp con phải viết | Ô "bắt buộc điền" |
| **Lớp cụ thể (concrete class)** | Lớp đã viết đủ, tạo đối tượng được | Tờ đơn đã điền xong |
| **Interface** | Danh sách việc phải làm được, học kỹ ở bài 8 | Bản mô tả công việc |
| **Template Method** | Lớp cha viết các bước, lớp con điền chi tiết | Công thức ghi "nêm gia vị tùy khẩu vị" |
| **Hook** | Bước tùy chọn, có sẵn cách làm mặc định | Ô "ghi chú (nếu có)" |
| **Rò rỉ (leaky)** | Chi tiết đáng lẽ phải giấu lại bị lộ ra | Đồng hồ bị hở mặt sau |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4.1, 4.2, 5.1, 5.2 | Viết được abstract class và lớp con |
| **Lần hai** | 6, 7, 12 | Dùng Template Method, chọn giữa abstract class và interface |
| **Khi ôn phỏng vấn** | 4.3, 4.4, 5.3, 8, 9, 10, 11 | Câu hỏi so sánh và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Trừu tượng là gì?

### 1.1. Khái niệm

**Trừu tượng** (abstraction) là **chỉ đưa ra những gì cần thiết, giấu đi cách thực hiện**. Người dùng biết đối tượng **làm được gì**, không cần biết nó **làm thế nào**.

> [!TIP]
> **Hình dung dễ nhớ:** cây ATM. Bạn thấy bốn việc: xem số dư, rút tiền, chuyển khoản, đổi PIN. Phía sau là đếm tiền bằng cảm biến, mã hóa, gọi về ngân hàng, ghi nhật ký. Bạn không cần biết những thứ đó để rút được tiền, và ngân hàng thay toàn bộ hệ thống phía sau thì bạn **vẫn bấm như cũ**.

![Người dùng ATM chỉ thấy các nút chức năng, mọi xử lý phức tạp nằm phía sau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/07-idea.png)

Bạn đã dùng trừu tượng từ ngày đầu học Java: `System.out.println("Hi")` in ra màn hình, còn việc chuyển chữ thành byte và gọi hệ điều hành thì không ai phải nghĩ tới.

### 1.2. Trừu tượng cũng là chọn lọc

Nghĩa thứ hai của trừu tượng: khi mô hình hóa một thứ trong đời thật, **chỉ giữ những đặc điểm liên quan** tới bài toán. Cùng là một con người:

| Phần mềm | Cần biết | Bỏ qua |
| :--- | :--- | :--- |
| Quản lý sinh viên | Mã số, tên, lớp, điểm | Nhóm máu, chiều cao |
| Bệnh viện | Nhóm máu, tiền sử bệnh | Điểm số |
| Giao hàng | Tên, địa chỉ, số điện thoại | Cả hai thứ trên |

Không có lớp `Person` "đúng" cho mọi phần mềm. Lớp tốt là lớp **đủ dùng cho bài toán của nó**.

### 1.3. Trừu tượng khác đóng gói

Hai khái niệm này hay bị trộn lẫn vì cùng có chữ "giấu":

| | Trừu tượng (Abstraction) | Đóng gói (Encapsulation) |
| :--- | :--- | :--- |
| Câu hỏi | Nên cho bên ngoài **thấy những gì**? | Làm sao **bảo vệ** bên trong? |
| Giấu cái gì | **Cách làm**, sự phức tạp | **Dữ liệu** |
| Mục đích | Dễ dùng, dễ thay thế | An toàn, dữ liệu luôn hợp lệ |
| Xảy ra khi | **Thiết kế**: quyết định lớp có những phương thức nào | **Cài đặt**: viết code cho lớp |
| Công cụ trong Java | `abstract class`, `interface` | `private`, getter, setter |
| Với cây ATM | Màn hình chỉ có bốn nút | Két sắt khóa kín, không ai thò tay vào được |

Hai thứ bổ sung cho nhau: trừu tượng quyết định **mặt trước** có gì, đóng gói **giữ cho mặt sau** không bị chạm vào.

### 1.4. Hai công cụ trong Java

| Công cụ | Mức trừu tượng | Dùng khi |
| :--- | :--- | :--- |
| **Abstract class** | Một phần: có chỗ viết sẵn, có chỗ chừa trống | Các lớp con **cùng họ**, có phần code chung |
| **Interface** | Gần như toàn phần: chủ yếu là cam kết | Các lớp **khác họ** nhưng cùng khả năng |

---

## 2. Vấn đề: lớp cha không biết trả lời

Ta có `Shape` làm lớp cha. `Circle` và `Square` tính được diện tích, còn một "hình" chung chung thì diện tích bằng bao nhiêu? Nhiều người viết tạm `return 0`:

```java
class Shape {
    double area() {
        return 0;                     // trả tạm cho có
    }
}

class Square extends Shape {
    private final double side;

    Square(double side) {
        this.side = side;
    }

    @Override
    double area() {
        return side * side;
    }
}

class Triangle extends Shape {
    private final double base;
    private final double height;

    Triangle(double base, double height) {
        this.base = base;
        this.height = height;
    }

    double getArea() {                // viết nhầm tên
        return base * height / 2;
    }
}

public class Main {
    public static void main(String[] args) {
        Shape[] shapes = {new Square(3), new Triangle(4, 5), new Shape()};
        for (Shape s : shapes) {
            System.out.println(s.getClass().getSimpleName() + ": " + s.area());
        }
    }
}
```

**Kết quả:**

```text
Square: 9.0
Triangle: 0.0
Shape: 0.0
```

Hai lỗi cùng lọt qua mà không ai báo:

- `Triangle` viết nhầm tên phương thức, nên dùng bản `return 0` của lớp cha. Tam giác có diện tích bằng 0.
- `new Shape()` tạo ra một "hình" vô nghĩa.

Cái ta muốn nói với trình biên dịch là: *"mọi hình đều **phải** có diện tích, nhưng tôi **không biết** cách tính, hãy bắt lớp con trả lời"*. Đó chính là `abstract`.

---

## 3. Abstract class

### 3.1. Cú pháp

```java
abstract class Shape {                       // lớp trừu tượng
    private final String color;              // có thuộc tính

    protected Shape(String color) {          // có constructor
        this.color = color;
    }

    abstract double area();                  // phương thức trừu tượng: không có phần thân

    void describe() {                        // phương thức thường: viết sẵn
        System.out.println(color + " " + getClass().getSimpleName() + ", area = " + area());
    }
}

class Square extends Shape {
    private final double side;

    Square(String color, double side) {
        super(color);
        this.side = side;
    }

    @Override
    double area() {
        return side * side;
    }
}

class Rectangle extends Shape {
    private final double width;
    private final double height;

    Rectangle(String color, double width, double height) {
        super(color);
        this.width = width;
        this.height = height;
    }

    @Override
    double area() {
        return width * height;
    }
}

public class Main {
    public static void main(String[] args) {
        Shape[] shapes = {new Square("Red", 3), new Rectangle("Blue", 4, 5)};
        for (Shape s : shapes) {
            s.describe();
        }
    }
}
```

**Kết quả:**

```text
Red Square, area = 9.0
Blue Rectangle, area = 20.0
```

![Shape viết sẵn color và describe, chừa trống area cho từng lớp con điền vào](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/07-half-built.png)

`describe()` viết **một lần** ở lớp cha và gọi `area()`, dù lúc viết chưa ai biết `area()` tính thế nào. Lớp cha yên tâm gọi, vì Java bảo đảm mọi đối tượng thật đều có `area()`.

### 3.2. Không tạo đối tượng được

```java
abstract class Shape {
    abstract double area();
}

public class Main {
    public static void main(String[] args) {
        Shape s = new Shape();
        System.out.println(s.area());
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: Shape is abstract; cannot be instantiated
        Shape s = new Shape();
                  ^
```

Nếu cho phép, `s.area()` sẽ chạy cái gì khi nó không có phần thân? Cấm `new` là để câu hỏi đó không bao giờ xảy ra.

Nhưng **khai báo biến** kiểu `Shape`, mảng `Shape[]`, `List<Shape>`, tham số kiểu `Shape` thì hoàn toàn được. `new Shape[2]` cũng được, vì nó tạo một **mảng** gồm hai ô `null`, không tạo `Shape` nào.

### 3.3. Không new được, vậy constructor để làm gì?

Đây là câu hỏi phỏng vấn kinh điển. Constructor của abstract class **không** dùng để tạo nó, mà để **khởi tạo phần thuộc về nó** khi lớp con được tạo:

```java
abstract class Animal {
    private final String name;

    protected Animal(String name) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name is required");
        }
        this.name = name;
        System.out.println("1. Animal part ready");
    }

    String getName() {
        return name;
    }
}

class Dog extends Animal {
    Dog(String name) {
        super(name);
        System.out.println("2. Dog part ready");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog("Rex");
        System.out.println(d.getName());

        try {
            new Dog(" ");
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
1. Animal part ready
2. Dog part ready
Rex
Error: Name is required
```

Thuộc tính `name` là `private` ở `Animal`, chỉ `Animal` gán được. Việc kiểm tra dữ liệu viết một lần, mọi lớp con đều được hưởng.

> [!TIP]
> Constructor của abstract class nên để `protected`. Để `public` không sai, nhưng gây hiểu nhầm là gọi được từ bên ngoài.

![Constructor của Animal gán name trước, rồi constructor của Dog mới chạy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/07-constructor.png)

### 3.4. Abstract class chứa được những gì?

| Thành phần | Có được không? |
| :--- | :---: |
| Thuộc tính thường, `private`, `static`, `final` | Có |
| Constructor | Có, nhưng không thể là `abstract` |
| Phương thức thường, có phần thân | Có |
| Phương thức trừu tượng | Có, từ **0** tới nhiều |
| Phương thức `static`, `private`, `final` | Có, miễn là không `abstract` |
| Phương thức `main` | Có, và chạy được bình thường |

Nói gọn: abstract class có **mọi thứ** của lớp thường, cộng thêm phương thức trừu tượng, trừ đi khả năng `new`.

**Abstract class mà không có phương thức trừu tượng nào** vẫn hợp lệ. Dùng khi muốn nói "lớp này chỉ để kế thừa, đừng tạo trực tiếp". Chiều ngược lại thì không: có **dù chỉ một** phương thức trừu tượng, lớp **bắt buộc** phải là `abstract`.

---

## 4. Abstract method

### 4.1. Quy tắc

![Ba cách viết phương thức draw: abstract không có phần thân, phần thân rỗng, và thiếu cả hai gây lỗi biên dịch](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/07-abstract-vs-empty.png)

Phương thức trừu tượng chỉ có phần khai báo, kết thúc bằng dấu `;`, **không có cặp ngoặc nhọn**:

```java
abstract double area();          // đúng
abstract double area() { }       // lỗi: abstract methods cannot have a body
double area();                   // lỗi: missing method body, or declare abstract
```

`{ }` rỗng **không phải** là không có phần thân. `void draw() { }` là một phương thức thường, chỉ là không làm gì cả. Khác biệt rất quan trọng: lớp con quên ghi đè `draw() { }` thì không ai báo, còn quên `abstract void draw()` thì lỗi biên dịch.

### 4.2. Lớp con bắt buộc phải viết

Quay lại lỗi viết nhầm tên ở mục 2, lần này với `abstract`:

```java
abstract class Shape {
    abstract double area();
}

class Triangle extends Shape {
    private final double base = 4;
    private final double height = 5;

    double getArea() {
        return base * height / 2;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Triangle().area());
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:5: error: Triangle is not abstract and does not override abstract method area() in Shape
class Triangle extends Shape {
^
```

Lỗi được phát hiện ngay khi biên dịch, trước khi có ai nhìn thấy diện tích bằng 0.

### 4.3. Những từ khóa không đi cùng abstract

*Phần nâng cao, lần đầu học có thể bỏ qua.*

`abstract` nghĩa là "**phải** được lớp con viết lại". Từ khóa nào ngăn việc đó thì không đi cùng được:

| Viết | Vì sao mâu thuẫn |
| :--- | :--- |
| `abstract final` | `final` cấm ghi đè, `abstract` lại bắt ghi đè |
| `abstract private` | `private` thì lớp con không nhìn thấy để ghi đè |
| `abstract static` | `static` không ghi đè được, và gọi `Shape.area()` thì không có phần thân để chạy |
| `abstract synchronized` | `synchronized` nói về cách **chạy** phần thân, mà ở đây không có phần thân |

```java
abstract class Shape {
    abstract private double area();
}

public class Main {
    public static void main(String[] args) { }
}
```

**Lỗi biên dịch:**

```text
Main.java:2: error: illegal combination of modifiers: abstract and private
    abstract private double area();
                            ^
```

Tương tự, một lớp không thể vừa `abstract` vừa `final`: một bên bắt phải kế thừa, một bên cấm kế thừa.

### 4.4. Mức truy cập và quy tắc ghi đè

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Khi viết phần thân cho phương thức trừu tượng, mọi [quy tắc ghi đè](./04-method-overriding.md#4-các-quy-tắc-ghi-đè) vẫn áp dụng: cùng tham số, kiểu trả về giống hoặc là lớp con, không thu hẹp mức truy cập. Phương thức trừu tượng thường để `protected` (chỉ dùng trong nội bộ cây kế thừa) hoặc `public` (cho cả bên ngoài gọi).

Không gọi được bản trừu tượng bằng `super`, vì không có gì để chạy: `super.area()` báo lỗi `abstract method area() in Shape cannot be accessed directly`.

---

## 5. Kế thừa abstract class

### 5.1. Hai lựa chọn của lớp con

Lớp con của một abstract class chỉ có hai đường:

1. Viết **đủ** mọi phương thức trừu tượng, và trở thành lớp bình thường, `new` được.
2. Còn thiếu dù chỉ một, thì chính nó cũng phải là **`abstract`**.

### 5.2. Viết dần qua nhiều tầng

Đường thứ hai rất hữu ích: mỗi tầng điền thêm một phần, tầng cuối cùng điền nốt.

![Vehicle chừa trống hai phương thức, MotorVehicle điền một, ElectricCar điền nốt phần còn lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/07-chain.png)

```java
abstract class Vehicle {
    abstract int wheels();

    abstract String energy();

    void describe() {
        System.out.println(getClass().getSimpleName() + ": " + wheels() + " wheels, runs on " + energy());
    }
}

abstract class Car extends Vehicle {        // điền một phần, vẫn là abstract
    @Override
    int wheels() {
        return 4;
    }
}

class ElectricCar extends Car {             // điền nốt
    @Override
    String energy() {
        return "battery";
    }
}

class GasCar extends Car {
    @Override
    String energy() {
        return "gasoline";
    }
}

class Bicycle extends Vehicle {             // điền cả hai một lúc
    @Override
    int wheels() {
        return 2;
    }

    @Override
    String energy() {
        return "human power";
    }
}

public class Main {
    public static void main(String[] args) {
        Vehicle[] vehicles = {new ElectricCar(), new GasCar(), new Bicycle()};
        for (Vehicle v : vehicles) {
            v.describe();
        }
    }
}
```

**Kết quả:**

```text
ElectricCar: 4 wheels, runs on battery
GasCar: 4 wheels, runs on gasoline
Bicycle: 2 wheels, runs on human power
```

`Car` biết chắc ô tô có 4 bánh, nhưng chưa biết chạy bằng gì, nên vẫn là `abstract`.

### 5.3. Bắt lớp con viết lại phương thức đã có

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Ít người biết: abstract class có thể khai báo **lại** một phương thức đã có phần thân ở lớp cha thành trừu tượng. Ví dụ `toString()` của `Object` in ra thứ vô dụng, ta muốn **ép** mọi lớp con phải viết bản tử tế:

```java
abstract class Entity {
    @Override
    public abstract String toString();
}

class Product extends Entity {
    private final String name = "Coffee";
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Product());
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:6: error: Product is not abstract and does not override abstract method toString() in Entity
class Product extends Entity {
^
```

**Cách sửa:** viết `toString()` trong `Product`, ví dụ `return name;`. Từ giờ ai tạo lớp con của `Entity` mà quên viết `toString()` đều bị trình biên dịch nhắc, thay vì để tới lúc chạy mới thấy in ra một chuỗi vô nghĩa kiểu `Product@1b6d3586`.

---

## 6. Viết khung ở lớp cha: Template Method

Sức mạnh lớn nhất của abstract class là viết được **cả quy trình** ở lớp cha, chỉ chừa trống vài bước. Mẫu này tên là **Template Method** (học kỹ ở [bài Template Method](../../design-patterns/behavioral/03-template-method.md)). Bạn đã gặp nó trong [bài 3 (bảng lương)](./03-inheritance.md#12-ví-dụ-tổng-hợp-tính-lương-nhân-viên) và [bài 4 (gửi thông báo)](./04-method-overriding.md#12-ví-dụ-tổng-hợp-hệ-thống-gửi-thông-báo). Dưới đây là dạng ngắn gọn nhất, đủ ba loại bước:

```java
import java.util.List;

abstract class ReportExporter {
    // Khung: cố định, lớp con không đổi được
    public final void export(List<String> rows) {
        System.out.println(header());
        for (String row : rows) {
            System.out.println(formatRow(row));
        }
        String footer = footer();
        if (!footer.isEmpty()) {
            System.out.println(footer);
        }
    }

    protected abstract String header();              // bắt buộc

    protected abstract String formatRow(String row); // bắt buộc

    protected String footer() {                      // tùy chọn, có mặc định
        return "";
    }
}

class CsvExporter extends ReportExporter {
    @Override
    protected String header() {
        return "name";
    }

    @Override
    protected String formatRow(String row) {
        return row;
    }
}

class HtmlExporter extends ReportExporter {
    @Override
    protected String header() {
        return "<ul>";
    }

    @Override
    protected String formatRow(String row) {
        return "  <li>" + row + "</li>";
    }

    @Override
    protected String footer() {
        return "</ul>";
    }
}

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("An", "Binh");
        new CsvExporter().export(names);
        new HtmlExporter().export(names);
    }
}
```

**Kết quả:**

```text
name
An
Binh
<ul>
  <li>An</li>
  <li>Binh</li>
</ul>
```

Cùng một khung ba bước, mỗi lớp con điền một kiểu:

![export gọi header, formatRow, footer theo thứ tự cố định, CsvExporter và HtmlExporter điền nội dung khác nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/07-template.png)

| Loại bước | Khai báo | Ví dụ |
| :--- | :--- | :--- |
| Khung, không ai được đổi | `public final` | `export()` |
| **Bắt buộc** lớp con viết | `protected abstract` | `header()`, `formatRow()` |
| **Tùy chọn** (gọi là *hook*, móc nối) | `protected`, có sẵn phần thân | `footer()` |

> [!WARNING]
> Đừng gọi phương thức trừu tượng trong **constructor** của lớp cha. Khi đó phần của lớp con chưa khởi tạo, các thuộc tính của nó còn là `null` hoặc `0`. Xem câu đố ở [mục 11.3](#113-gọi-phương-thức-trừu-tượng-trong-constructor).

---

## 7. Abstract class và interface

### 7.1. Bảng so sánh

![Abstract class trả lời câu hỏi "là gì", interface trả lời câu hỏi "làm được gì"](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/07-vs-interface.png)

| | Abstract class | Interface |
| :--- | :--- | :--- |
| Ý nghĩa | Lớp con **là một** loại của nó | Lớp **làm được** những việc này |
| Từ khóa | `extends` | `implements` |
| Một lớp dùng được | **Một** | **Nhiều** |
| Thuộc tính | Mọi loại, lưu được **trạng thái** riêng của từng đối tượng | Chỉ hằng số `public static final` |
| Constructor | Có | **Không** |
| Phương thức không có phần thân | Phải ghi `abstract` | Mặc định là `public abstract` |
| Phương thức có phần thân | Có | Có, từ Java 8 (`default`, `static`), từ Java 9 thêm `private` |
| Mức truy cập của phương thức | Tùy ý | `public` hoặc `private`, không có `protected` |
| Viết bằng lambda | Không | Được, nếu chỉ có một phương thức trừu tượng |

> [!IMPORTANT]
> Từ Java 8, interface cũng có phương thức có phần thân, nên câu trả lời "interface không có phần thân" đã **lỗi thời**. Khác biệt cốt lõi còn lại là hai điều: abstract class có **trạng thái và constructor**, còn interface cho phép **cài đặt nhiều cái cùng lúc**.

Thử thêm thuộc tính thường vào interface:

```java
interface Account {
    long balance;
}

public class Main {
    public static void main(String[] args) { }
}
```

**Lỗi biên dịch:**

```text
Main.java:2: error: = expected
    long balance;
                ^
```

Trình biên dịch đòi dấu `=`, vì trong interface nó hiểu `balance` là một **hằng số**, phải gán giá trị ngay.

### 7.2. Khi nào dùng cái nào?

```mermaid
flowchart TD
    A["Cần một kiểu chung<br/>cho nhiều lớp"] --> B{"Các lớp có chung<br/>thuộc tính hoặc<br/>phần lớn code?"}
    B -->|Không| I["Interface"]
    B -->|Có| C{"Quan hệ là một<br/>có tự nhiên không?"}
    C -->|Không| I
    C -->|Có| D{"Bên ngoài có thể cần<br/>cách cài đặt khác hẳn?"}
    D -->|Không| E["Abstract class"]
    D -->|Có| F["Cả hai: interface cho bên ngoài,<br/>abstract class chứa code chung"]
```

| Tình huống | Chọn |
| :--- | :--- |
| `Car`, `Bicycle` cùng có màu, số bánh, cách mô tả giống nhau | Abstract class `Vehicle` |
| `Bird` và `Airplane` cùng bay được | Interface `Flyable` |
| Có một quy trình cố định, chỉ khác vài bước | Abstract class với Template Method |
| Lớp đã `extends` một lớp khác rồi | Interface, vì không còn chỗ cho `extends` |
| Service trong Spring, cần thay được khi test | Interface |
| Chưa chắc chắn | **Interface** trước. Sau này thấy code trùng nhau thì thêm abstract class phía dưới |

**Câu trả lời mẫu khi phỏng vấn:** "Em dùng abstract class khi các lớp có quan hệ *là một* và có chung trạng thái hoặc code, ví dụ các loại tài khoản ngân hàng đều có số dư. Em dùng interface khi chỉ cần cam kết về khả năng, để nhiều lớp không liên quan cùng cài đặt được. Thực tế hay dùng cả hai: interface cho bên ngoài, abstract class để dùng lại code."

---

## 8. Kết hợp cả hai: bài học từ AbstractList

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Thư viện Java dùng mẫu này khắp nơi: `List` là interface, `AbstractList` là abstract class viết sẵn gần hết, và `ArrayList` kế thừa `AbstractList`. Nhờ vậy, muốn có một loại `List` của riêng mình, bạn chỉ cần viết **hai phương thức**:

![Chỉ viết get và size, AbstractList lo toàn bộ các phương thức còn lại của List](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/07-skeletal.png)

```java
import java.util.AbstractList;
import java.util.List;
import java.util.Objects;

class Range extends AbstractList<Integer> {        // các số từ start tới trước end
    private final int start;
    private final int end;

    Range(int start, int end) {
        this.start = start;
        this.end = end;
    }

    @Override
    public Integer get(int index) {
        Objects.checkIndex(index, size());
        return start + index;
    }

    @Override
    public int size() {
        return end - start;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Integer> range = new Range(5, 10);
        System.out.println(range);
        System.out.println(range.contains(7));
        System.out.println(range.indexOf(9));
        System.out.println(range.subList(1, 3));
        System.out.println(range.equals(List.of(5, 6, 7, 8, 9)));

        int sum = 0;
        for (int n : range) {
            sum += n;
        }
        System.out.println(sum);
    }
}
```

**Kết quả:**

```text
[5, 6, 7, 8, 9]
true
4
[6, 7]
true
35
```

`contains`, `indexOf`, `subList`, `equals`, `toString`, vòng lặp `for` đều chạy, dù ta không viết dòng nào cho chúng. `AbstractList` viết sẵn tất cả **dựa trên** `get()` và `size()`. `Range(0, 1000000)` còn không tốn bộ nhớ chứa một triệu số, vì mỗi số được tính khi cần.

**Vì sao vẫn cần interface `List`?** Vì có lớp muốn cài đặt theo cách khác hẳn, hoặc đã kế thừa lớp khác. Bên ngoài chỉ phụ thuộc vào `List`, còn dùng `AbstractList` hay không là chuyện nội bộ. Bạn sẽ gặp mẫu này trong dự án dưới dạng:

- Interface `PaymentService`: bên ngoài dùng.
- `abstract class AbstractPaymentService implements PaymentService`: chứa phần kiểm tra, ghi nhật ký dùng chung.
- `MomoPaymentService`, `VnpayPaymentService`: chỉ viết phần riêng.

Khi abstract class `implements` một interface, nó **không bắt buộc** phải viết đủ phương thức. Phần thiếu được chuyển xuống cho lớp con.

---

## 9. Abstract ở những nơi khác

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. Lớp vô danh

`new Shape() { ... }` trông giống như tạo đối tượng từ abstract class, nhưng thật ra là tạo một **lớp con không tên** rồi `new` lớp con đó:

```java
abstract class Greeting {
    abstract String text();

    void print() {
        System.out.println(text());
    }
}

public class Main {
    public static void main(String[] args) {
        Greeting g = new Greeting() {
            @Override
            String text() {
                return "Hello!";
            }
        };
        g.print();
        System.out.println(g.getClass() == Greeting.class);
    }
}
```

**Kết quả:**

```text
Hello!
false
```

Abstract class **không** viết bằng lambda được, dù chỉ có một phương thức trừu tượng. Lambda chỉ dùng cho interface.

### 9.2. Enum có phương thức trừu tượng

Mỗi hằng số của enum tự viết cách làm của mình. Đây là cách rất gọn để thay một chuỗi `switch`:

```java
enum Operator {
    ADD("+") {
        @Override
        int apply(int a, int b) {
            return a + b;
        }
    },
    MULTIPLY("*") {
        @Override
        int apply(int a, int b) {
            return a * b;
        }
    };

    private final String symbol;

    Operator(String symbol) {
        this.symbol = symbol;
    }

    abstract int apply(int a, int b);

    String getSymbol() {
        return symbol;
    }
}

public class Main {
    public static void main(String[] args) {
        for (Operator op : Operator.values()) {
            System.out.println("6 " + op.getSymbol() + " 2 = " + op.apply(6, 2));
        }
    }
}
```

**Kết quả:**

```text
6 + 2 = 8
6 * 2 = 12
```

Thêm `DIVIDE` mà quên viết `apply()` thì không biên dịch được. (Không cần, và cũng không được, ghi `abstract enum`.)

### 9.3. Abstract class có sẵn trong Java

| Lớp | Phải viết | Được cho sẵn |
| :--- | :--- | :--- |
| `Number` | `intValue()`, `longValue()`, `doubleValue()`, `floatValue()` | `byteValue()`, `shortValue()` |
| `InputStream` | `read()` đọc một byte | `readAllBytes()`, `skip()`, `transferTo()`... |
| `AbstractList` | `get()`, `size()` | Gần như toàn bộ `List` |
| `HttpServlet` | Không bắt buộc cái nào, nhưng là `abstract` để không ai tạo trực tiếp | `service()` gọi tới `doGet()`, `doPost()` |

---

## 10. Thiết kế mức trừu tượng tốt

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 10.1. Trừu tượng bị rò rỉ

Trừu tượng tốt giấu được cách làm. Khi chi tiết bên trong **lộ ra** ở phần khai báo, ta gọi là **rò rỉ** (leaky abstraction):

![Khai báo trả về ResultSet và ném SQLException làm lộ ra bên trong dùng SQL](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/07-leaky.png)

```java
// Rò rỉ: ai nhìn vào cũng biết bên trong là SQL
abstract class UserRepository {
    abstract ResultSet runSelect(String sql) throws SQLException;
}

// Tốt: chỉ nói làm được gì
abstract class UserRepository {
    abstract Optional<User> findByEmail(String email);
}
```

Với bản đầu, muốn chuyển sang lưu ở file hay gọi API thì **mọi nơi dùng** đều phải sửa: họ đang viết câu SQL, đọc `ResultSet` và bắt `SQLException`. Bản sau thì đổi bên trong thoải mái.

### 10.2. Ba dấu hiệu cần xem lại

| Dấu hiệu | Ví dụ | Sửa |
| :--- | :--- | :--- |
| Tên nói **cách làm**, không nói mục đích | `saveToMySql(user)` | `save(user)` |
| Kiểu dữ liệu của công nghệ cụ thể lộ ra ngoài | Trả về `ResultSet`, `HttpResponse` | Trả về lớp của bài toán, như `User` |
| Lớp con phải viết phương thức nó **không dùng tới**, để trống hoặc ném lỗi | `Fish` phải viết `walk()` | Tách nhỏ ra, đưa phần đó sang interface riêng |

### 10.3. Đừng trừu tượng hóa quá sớm

Chỉ có **một** lớp con và chưa thấy lớp thứ hai ở đâu, thì khoan tạo abstract class. Đoán trước phần chung khi mới có một ví dụ thường đoán sai, rồi phải sửa cả cây kế thừa. Một quy tắc thực tế: khi thấy đoạn code tương tự xuất hiện **lần thứ ba**, hãy rút nó lên lớp cha.

---

## 11. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Hãy tự ghi ra giấy trước khi mở đáp án.

### 11.1. Biên dịch được không?

```java
abstract class A {
    abstract void run();
}

abstract class B extends A {
}

class C extends B {
}
```

<details>
<summary><b>Xem đáp án</b></summary>

`B` thì được: nó là `abstract` nên không cần viết `run()`. `C` thì **lỗi**: `C is not abstract and does not override abstract method run() in A`. Nợ được chuyển từ `A` qua `B` xuống `C`, và lớp thường đầu tiên phải trả.

</details>

### 11.2. Mảng của abstract class

```java
abstract class Shape {
    abstract double area();
}

public class Main {
    public static void main(String[] args) {
        Shape[] shapes = new Shape[2];
        System.out.println(shapes.length);
        System.out.println(shapes[0]);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
2
null
```

`new Shape[2]` tạo một mảng, không tạo `Shape` nào, nên hợp lệ. Các ô ban đầu là `null`.

</details>

### 11.3. Gọi phương thức trừu tượng trong constructor

```java
abstract class Base {
    Base() {
        System.out.println("In constructor: " + getName());
    }

    abstract String getName();
}

class Child extends Base {
    private String name = "Child";

    @Override
    String getName() {
        return name;
    }
}

public class Main {
    public static void main(String[] args) {
        Base b = new Child();
        System.out.println("After: " + b.getName());
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
In constructor: null
After: Child
```

Constructor của `Base` chạy **trước** khi `Child` gán `name = "Child"`. Lúc đó `name` còn là `null`. Sau khi tạo xong, gọi lại thì mới ra đúng. Vì vậy không gọi phương thức trừu tượng (hay bất kỳ phương thức nào ghi đè được) trong constructor.

</details>

### 11.4. Phương thức static của abstract class

```java
abstract class Counter {
    private static int count = 0;

    Counter() {
        count++;
    }

    static int getCount() {
        return count;
    }
}

class ClickCounter extends Counter {
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Counter.getCount());
        new ClickCounter();
        new ClickCounter();
        System.out.println(Counter.getCount());
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
0
2
```

Phương thức `static` thuộc về lớp, không cần đối tượng, nên gọi được dù `Counter` là `abstract`. Bộ đếm tăng hai lần vì constructor của `Counter` chạy mỗi khi tạo một đối tượng lớp con.

</details>

### 11.5. Lớp vô danh

```java
abstract class Task {
    abstract void run();
}

public class Main {
    public static void main(String[] args) {
        Task a = new Task() {
            @Override
            void run() { }
        };
        Task b = new Task() {
            @Override
            void run() { }
        };
        System.out.println(a.getClass() == b.getClass());
        System.out.println(a instanceof Task);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
false
true
```

Hai lớp vô danh là **hai lớp con khác nhau** của `Task`, dù nội dung giống hệt, nên `getClass()` không bằng nhau. Cả hai đều là `instanceof Task`.

</details>

---

## 12. Ví dụ tổng hợp: tài khoản ngân hàng

**Yêu cầu:**

- Mọi tài khoản có số tài khoản, số dư, nạp tiền, rút tiền. Số tiền phải dương.
- **Quy định rút tiền khác nhau:** tài khoản thanh toán được rút tới 0, tài khoản tiết kiệm phải giữ lại tối thiểu 50.000, tài khoản tín dụng được **âm** tới hạn mức.
- Cuối tháng mỗi loại xử lý một kiểu: tiết kiệm được cộng lãi, tín dụng bị tính lãi trên khoản nợ, thanh toán bị trừ phí duy trì.
- **Chuyển tiền** được giữa mọi loại tài khoản. Bên ngoài chỉ cần biết "chuyển đi được" và "nhận vào được".

Điểm khác nhau giữa ba loại chỉ là **mức sàn** của số dư:

![Tài khoản thanh toán có sàn 0, tiết kiệm có sàn 50.000, tín dụng có sàn âm hạn mức](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/07-minimum-balance.png)

```mermaid
classDiagram
    class Transferable {
        <<interface>>
        +withdraw(long amount) void
        +deposit(long amount) void
    }
    class Account {
        <<abstract>>
        -String number
        -long balance
        #Account(String number, long balance)
        +deposit(long amount) void
        +withdraw(long amount) void
        +closeMonth() void
        #minimumBalance()* long
        #monthlyChange()* long
    }
    class CheckingAccount {
        #minimumBalance() long
        #monthlyChange() long
    }
    class SavingsAccount {
        #minimumBalance() long
        #monthlyChange() long
    }
    class CreditAccount {
        -long creditLimit
        #minimumBalance() long
        #monthlyChange() long
    }
    Transferable <|.. Account
    Account <|-- CheckingAccount
    Account <|-- SavingsAccount
    Account <|-- CreditAccount
```

```java
import java.util.List;
import java.util.Objects;

interface Transferable {
    void withdraw(long amount);

    void deposit(long amount);
}

abstract class Account implements Transferable {
    private final String number;
    private long balance;

    protected Account(String number, long balance) {
        this.number = Objects.requireNonNull(number);
        this.balance = balance;
    }

    @Override
    public final void deposit(long amount) {
        requirePositive(amount);
        balance += amount;
    }

    // Khung rút tiền: chung cho mọi loại, chỉ khác mức tối thiểu
    @Override
    public final void withdraw(long amount) {
        requirePositive(amount);
        if (balance - amount < minimumBalance()) {
            throw new IllegalStateException(number + ": not enough money");
        }
        balance -= amount;
    }

    public final void closeMonth() {
        balance += monthlyChange();
        System.out.println(this);
    }

    protected abstract long minimumBalance();       // số dư được phép thấp nhất

    protected abstract long monthlyChange();        // cộng (lãi) hoặc trừ (phí) cuối tháng

    protected final long getBalance() {
        return balance;
    }

    private static void requirePositive(long amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
    }

    @Override
    public String toString() {
        return getClass().getSimpleName() + " " + number + ": " + balance;
    }
}

class CheckingAccount extends Account {
    private static final long MONTHLY_FEE = 5000;

    CheckingAccount(String number, long balance) {
        super(number, balance);
    }

    @Override
    protected long minimumBalance() {
        return 0;
    }

    @Override
    protected long monthlyChange() {
        return -Math.min(MONTHLY_FEE, getBalance());    // không trừ quá số đang có
    }
}

class SavingsAccount extends Account {
    SavingsAccount(String number, long balance) {
        super(number, balance);
    }

    @Override
    protected long minimumBalance() {
        return 50000;
    }

    @Override
    protected long monthlyChange() {
        return getBalance() / 100;                      // lãi 1%
    }
}

class CreditAccount extends Account {
    private final long creditLimit;

    CreditAccount(String number, long creditLimit) {
        super(number, 0);
        this.creditLimit = creditLimit;
    }

    @Override
    protected long minimumBalance() {
        return -creditLimit;
    }

    @Override
    protected long monthlyChange() {
        return getBalance() < 0 ? getBalance() * 2 / 100 : 0;   // nợ thì tính lãi 2%
    }
}

class TransferService {
    void transfer(Transferable from, Transferable to, long amount) {
        try {
            from.withdraw(amount);
        } catch (IllegalStateException e) {
            System.out.println("Transfer failed: " + e.getMessage());
            return;
        }
        to.deposit(amount);
        System.out.println("Transferred " + amount);
    }
}

public class Main {
    public static void main(String[] args) {
        Account checking = new CheckingAccount("CHK-1", 100000);
        Account savings = new SavingsAccount("SAV-1", 200000);
        Account credit = new CreditAccount("CRD-1", 500000);

        TransferService service = new TransferService();
        service.transfer(checking, savings, 100000);
        service.transfer(savings, checking, 260000);
        service.transfer(credit, checking, 300000);

        System.out.println("--- end of month ---");
        for (Account a : List.of(checking, savings, credit)) {
            a.closeMonth();
        }
    }
}
```

**Kết quả:**

```text
Transferred 100000
Transfer failed: SAV-1: not enough money
Transferred 300000
--- end of month ---
CheckingAccount CHK-1: 295000
SavingsAccount SAV-1: 303000
CreditAccount CRD-1: -306000
```

**Các kỹ thuật được dùng:**

| Kỹ thuật | Ở đâu | Mục |
| :--- | :--- | :---: |
| Abstract class giữ trạng thái và code chung | `balance`, `deposit()`, `withdraw()` | 3 |
| Constructor `protected` | `Account(...)` | 3.3 |
| Abstract method cho phần khác nhau | `minimumBalance()`, `monthlyChange()` | 4 |
| Template Method với `final` | `withdraw()`, `closeMonth()` | 6 |
| Kết hợp interface và abstract class | `TransferService` chỉ biết `Transferable` | 7, 8 |
| Đóng gói | `balance` là `private`, lớp con chỉ đọc qua `getBalance()` | |

- Ba quy định rút tiền khác nhau được rút gọn thành **một con số**: số dư được phép thấp nhất. Tìm ra được điểm khác biệt nhỏ nhất như vậy chính là việc "trừu tượng hóa".
- Lần chuyển thứ hai thất bại vì tiết kiệm có 300.000, rút 260.000 thì còn 40.000, thấp hơn mức tối thiểu 50.000.
- `TransferService` nhận `Transferable`, nên sau này chuyển tiền sang ví điện tử, vốn không phải `Account`, vẫn dùng được.

> [!NOTE]
> Trong hệ thống thật, rút và nạp phải nằm trong một **transaction** của database, để không có chuyện trừ tiền rồi mà bên kia không nhận được. Xem [bài Transaction](../../database/sql/08-transactions.md).

---

## 13. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `new` một abstract class | Lỗi `is abstract; cannot be instantiated`. Tạo lớp con |
| 2 | Lớp cha trả về giá trị giả (`return 0`, `return null`) | Quên ghi đè mà không ai báo. Dùng `abstract` |
| 3 | Viết `abstract void f() { }` | Lỗi, phương thức trừu tượng không có phần thân |
| 4 | Lớp có abstract method nhưng quên ghi `abstract` ở lớp | Lỗi biên dịch |
| 5 | `private abstract`, `static abstract`, `final abstract` | Lỗi `illegal combination of modifiers` |
| 6 | Nghĩ abstract class không có constructor | Có, để khởi tạo phần chung khi tạo lớp con |
| 7 | Gọi phương thức trừu tượng trong constructor | Thuộc tính của lớp con còn `null` |
| 8 | Nói "interface không có phương thức có phần thân" | Lỗi thời từ Java 8 |
| 9 | Dùng abstract class chỉ để gom vài hàm tiện ích | Dùng lớp `final` với phương thức `static` và constructor `private` |
| 10 | Đưa vào lớp cha thứ mà chỉ vài lớp con cần | Lớp con khác phải để trống hoặc ném lỗi. Tách interface |
| 11 | Để lộ `ResultSet`, `SQLException` ở phần khai báo | Rò rỉ, khó thay đổi về sau |
| 12 | Tạo abstract class khi mới có một lớp con | Dễ đoán sai phần chung. Đợi tới khi thật sự trùng lặp |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - **Trừu tượng:** cho thấy **làm được gì**, giấu **làm thế nào**. Đóng gói thì giấu và bảo vệ **dữ liệu**.
> - **Abstract class** là bản thiết kế viết dở: không `new` được, nhưng có đủ thuộc tính, constructor, phương thức thường.
> - **Abstract method** không có phần thân, lớp con **bắt buộc** viết. Có một abstract method thì lớp phải là `abstract`, chiều ngược lại không cần.
> - Constructor của abstract class chạy khi tạo **lớp con**, để khởi tạo phần chung.
> - `abstract` không đi cùng `private`, `static`, `final`.
> - Lớp con chưa viết đủ thì cũng phải là `abstract`.
> - Abstract class: quan hệ **là một**, có **trạng thái** chung, chỉ `extends` được **một**. Interface: **làm được gì**, không có trạng thái, `implements` được **nhiều**.
> - Dùng cả hai: interface cho bên ngoài, abstract class chứa code chung, như `List` và `AbstractList`.
> - **Template Method:** khung `final`, bước bắt buộc `abstract`, bước tùy chọn có sẵn phần thân.
> - Trừu tượng tốt thì tên nói **mục đích**, không để lộ công nghệ bên trong.

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 15.1. Dễ: Đúng hay sai?

Trả lời đúng hoặc sai, kèm một câu lý do:

1. Lớp trừu tượng có thể không có phương thức trừu tượng nào.
2. Lớp trừu tượng không có constructor, vì không `new` được.
3. Lớp con của lớp trừu tượng bắt buộc phải viết hết các phương thức trừu tượng.
4. Khai báo được biến có kiểu là lớp trừu tượng.
5. `abstract` đi cùng `private` được.

<details>
<summary><b>Gợi ý</b></summary>

Hỏi "ai sẽ gọi constructor của cha?" cho câu 2, và "nếu lớp con cũng là abstract thì sao?" cho câu 3.

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **Đúng.** Khi chỉ muốn cấm `new` trực tiếp, vẫn đánh dấu lớp là `abstract` được.
2. **Sai.** Có, và constructor của lớp con gọi nó qua `super(...)`.
3. **Sai một phần.** Chỉ lớp con **không trừu tượng** mới bắt buộc. Lớp con cũng là `abstract` thì được để lại cho đời sau.
4. **Đúng.** `Shape s = new Circle(1);` là cách dùng thường gặp nhất.
5. **Sai.** `private` thì lớp con không thấy, vậy ai viết phần thân?

</details>

### 15.2. Vừa: Đồ uống pha theo khuôn

Trà và cà phê pha theo cùng bốn bước: đun nước, pha, rót ra ly, thêm nếm. Bước 1 và 3 giống nhau, bước 2 và 4 khác nhau. Viết lớp trừu tượng `Drink` giữ đúng thứ tự bốn bước, không cho lớp con đổi thứ tự. Cà phê đen thì không thêm nếm gì.

**Kết quả cần in ra:**

```text
Boil water
Steep the tea
Pour into cup
Add lemon
---
Boil water
Drip coffee through filter
Pour into cup
```

<details>
<summary><b>Gợi ý</b></summary>

`prepare()` là phương thức `final` gọi bốn bước. `brew()` là `abstract` vì ai cũng phải có. `addExtras()` thì có người cần, có người không, nên cho phần thân rỗng để ai cần mới ghi đè.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
abstract class Drink {
    final void prepare() {
        System.out.println("Boil water");
        brew();
        System.out.println("Pour into cup");
        addExtras();
    }

    protected abstract void brew();      // bắt buộc: mỗi loại pha một kiểu

    protected void addExtras() {         // tùy chọn: mặc định không thêm gì
    }
}

class Tea extends Drink {
    @Override
    protected void brew() {
        System.out.println("Steep the tea");
    }

    @Override
    protected void addExtras() {
        System.out.println("Add lemon");
    }
}

class BlackCoffee extends Drink {
    @Override
    protected void brew() {
        System.out.println("Drip coffee through filter");
    }
}

public class Main {
    public static void main(String[] args) {
        new Tea().prepare();
        System.out.println("---");
        new BlackCoffee().prepare();
    }
}
```

Đây là mẫu **Template Method**. Phân biệt hai loại chỗ trống: `abstract` là câu hỏi bắt buộc trả lời, còn phương thức rỗng (gọi là *hook*) là câu hỏi được phép bỏ qua.

</details>

### 15.3. Khó: Nhân vật trong game

Mọi nhân vật có tên, máu, và mất máu theo cùng một quy tắc (không xuống dưới 0). Mỗi loại đánh một kiểu:

- Chiến binh (`Warrior`) gây 30 sát thương.
- Pháp sư (`Mage`) gây 50, nhưng mỗi lần tốn 40 năng lượng, ban đầu có 60. Hết năng lượng thì gây 5.

Viết lớp trừu tượng `Fighter` và hai lớp con. Cho hai bên đánh lần lượt, chiến binh đánh trước, tới khi có người hết máu.

**Kết quả cần in ra** với chiến binh 100 máu và pháp sư 70 máu:

```text
Knight hits Wizard for 30, 40 left
Wizard hits Knight for 50, 50 left
Knight hits Wizard for 30, 10 left
Wizard hits Knight for 5, 45 left
Knight hits Wizard for 30, 0 left
Knight wins
```

<details>
<summary><b>Gợi ý</b></summary>

Phần chung (`name`, `health`, `takeDamage`, `isAlive`) nằm ở lớp cha. Phần khác nhau là `protected abstract int damage()`. Phương thức `attack(target)` ở lớp cha gọi `damage()` rồi gọi `target.takeDamage(...)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
abstract class Fighter {
    private final String name;
    private int health;

    protected Fighter(String name, int health) {
        this.name = name;
        this.health = health;
    }

    protected abstract int damage();

    final void attack(Fighter target) {
        int amount = damage();
        target.takeDamage(amount);
        System.out.println(name + " hits " + target.name + " for " + amount + ", " + target.health + " left");
    }

    private void takeDamage(int amount) {
        health = Math.max(0, health - amount);
    }

    boolean isAlive() {
        return health > 0;
    }

    String getName() {
        return name;
    }
}

class Warrior extends Fighter {
    Warrior(String name, int health) {
        super(name, health);
    }

    @Override
    protected int damage() {
        return 30;
    }
}

class Mage extends Fighter {
    private int mana = 60;

    Mage(String name, int health) {
        super(name, health);
    }

    @Override
    protected int damage() {
        if (mana < 40) {
            return 5;
        }
        mana -= 40;
        return 50;
    }
}

public class Main {
    public static void main(String[] args) {
        Fighter attacker = new Warrior("Knight", 100);
        Fighter defender = new Mage("Wizard", 70);

        while (true) {
            attacker.attack(defender);
            if (!defender.isAlive()) {
                break;
            }
            Fighter temp = attacker;      // đổi lượt
            attacker = defender;
            defender = temp;
        }
        System.out.println(attacker.getName() + " wins");
    }
}
```

`takeDamage` là `private` mà `attack` vẫn gọi được trên `target`, vì `private` giới hạn theo **lớp**, không theo đối tượng ([bài 2, mục 3.4](./02-encapsulation.md#34-private-giới-hạn-theo-lớp-không-theo-đối-tượng)). Nhờ vậy lớp con không thể tự ý trừ máu ai: mọi đòn đánh phải đi qua `attack`.

</details>

---

## 16. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Khái niệm trừu tượng

<details>
<summary><b>Câu 1:</b> Trừu tượng (abstraction) là gì? Cho một ví dụ.</summary>

Là chỉ đưa ra những gì cần thiết và giấu cách thực hiện. Ví dụ `List` cho biết có `add`, `get`, `remove`, còn bên trong dùng mảng hay danh sách liên kết thì người dùng không cần biết.

</details>

<details>
<summary><b>Câu 2:</b> Trừu tượng khác đóng gói ở điểm nào?</summary>

Trừu tượng giấu cách làm, quyết định bên ngoài thấy những gì, thực hiện bằng abstract class và interface. Đóng gói giấu và bảo vệ dữ liệu, thực hiện bằng `private` và getter, setter. Hai thứ bổ sung cho nhau.

</details>

<details>
<summary><b>Câu 3:</b> Kể bốn tính chất của OOP, mỗi tính chất một câu.</summary>

Đóng gói: giấu dữ liệu, chỉ cho truy cập qua phương thức. Kế thừa: lớp con dùng lại và mở rộng lớp cha. Đa hình: cùng lời gọi, mỗi đối tượng làm một kiểu. Trừu tượng: chỉ cho thấy làm được gì, giấu cách làm.

</details>

<details>
<summary><b>Câu 4:</b> Java có những công cụ nào để thể hiện trừu tượng?</summary>

Abstract class, cho phép viết sẵn một phần và chừa trống một phần. Interface, chủ yếu là cam kết về khả năng.

</details>

### Abstract class

<details>
<summary><b>Câu 5:</b> Abstract class là gì?</summary>

Là lớp khai báo với `abstract`, không tạo đối tượng trực tiếp được, dùng để làm lớp cha. Nó có thể có thuộc tính, constructor, phương thức thường và phương thức trừu tượng.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không <code>new</code> được abstract class?</summary>

Vì nó có thể chứa phương thức chưa có phần thân. Nếu tạo được đối tượng thì gọi phương thức đó sẽ không có gì để chạy.

</details>

<details>
<summary><b>Câu 7:</b> Không <code>new</code> được, vậy abstract class có constructor để làm gì?</summary>

Để khởi tạo phần thuộc tính của nó khi một lớp con được tạo. Lớp con gọi qua `super(...)`. Nhờ đó việc kiểm tra và gán dữ liệu chung chỉ viết một lần.

</details>

<details>
<summary><b>Câu 8:</b> Abstract class có bắt buộc phải có abstract method không?</summary>

Không. Có thể khai báo `abstract` chỉ để ngăn tạo trực tiếp. Nhưng nếu lớp có một abstract method thì lớp bắt buộc phải là `abstract`.

</details>

<details>
<summary><b>Câu 9:</b> Abstract class có thể là <code>final</code> không?</summary>

Không. `abstract` cần có lớp con để dùng được, còn `final` cấm kế thừa.

</details>

<details>
<summary><b>Câu 10:</b> Khai báo <code>Shape[] a = new Shape[3];</code> với <code>Shape</code> là abstract có được không?</summary>

Được. Câu lệnh tạo một mảng có ba ô `null`, không tạo đối tượng `Shape` nào.

</details>

<details>
<summary><b>Câu 11:</b> <code>new Shape() { ... }</code> có phải là tạo đối tượng từ abstract class không?</summary>

Không. Nó tạo một lớp con vô danh, viết đủ các phương thức trừu tượng trong cặp ngoặc, rồi tạo đối tượng từ lớp con đó.

</details>

### Abstract method

<details>
<summary><b>Câu 12:</b> Abstract method khác phương thức có phần thân rỗng <code>void draw() { }</code> thế nào?</summary>

Abstract method không có phần thân, lớp con bắt buộc phải viết, quên là lỗi biên dịch. Phương thức rỗng là phương thức bình thường không làm gì, lớp con quên ghi đè thì không ai báo.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao abstract method không thể là <code>private</code>, <code>static</code> hay <code>final</code>?</summary>

Vì abstract method phải được lớp con ghi đè. `private` thì lớp con không thấy, `static` thì không ghi đè được, `final` thì cấm ghi đè.

</details>

<details>
<summary><b>Câu 14:</b> Lớp con không viết đủ các abstract method thì sao?</summary>

Lỗi biên dịch, trừ khi lớp con cũng khai báo là `abstract`. Khi đó phần còn thiếu được chuyển xuống lớp kế thừa tiếp theo.

</details>

<details>
<summary><b>Câu 15:</b> Có gọi <code>super.area()</code> được không nếu <code>area()</code> ở lớp cha là abstract?</summary>

Không, lỗi biên dịch, vì bản ở lớp cha không có phần thân để chạy.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao dùng <code>abstract</code> tốt hơn là cho lớp cha <code>return 0</code>?</summary>

Lớp con quên ghi đè hoặc viết sai tên thì `abstract` báo lỗi ngay khi biên dịch. Với `return 0`, chương trình chạy ra kết quả sai mà không ai biết.

</details>

<details>
<summary><b>Câu 17:</b> Phương thức thường trong abstract class gọi abstract method được không?</summary>

Được, và đó là điểm mạnh nhất. Khi chạy, đối tượng thật luôn là lớp con đã viết đủ, nên lời gọi chạy bản của lớp con. Mẫu Template Method dựa trên điều này.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao không nên gọi abstract method trong constructor của lớp cha?</summary>

Vì constructor của cha chạy trước khi thuộc tính của lớp con được khởi tạo. Bản của lớp con sẽ đọc ra `null` hoặc `0`.

</details>

### So với interface

<details>
<summary><b>Câu 19:</b> So sánh abstract class và interface.</summary>

Abstract class có thuộc tính, constructor, phương thức với mọi mức truy cập, lớp con chỉ `extends` được một. Interface chỉ có hằng số, không có constructor, lớp cài đặt được nhiều interface. Về ý nghĩa, abstract class là quan hệ 'là một', interface là 'làm được gì'.

</details>

<details>
<summary><b>Câu 20:</b> Từ Java 8, interface có phương thức <code>default</code>. Vậy còn cần abstract class không?</summary>

Vẫn cần. Interface không lưu được trạng thái riêng của từng đối tượng và không có constructor. Khi các lớp có thuộc tính chung hoặc cần kiểm tra dữ liệu lúc tạo thì phải dùng abstract class.

</details>

<details>
<summary><b>Câu 21:</b> Khi nào chọn abstract class, khi nào chọn interface?</summary>

Abstract class khi các lớp cùng họ, có trạng thái hoặc phần lớn code chung. Interface khi chỉ cần cam kết về khả năng, khi các lớp không liên quan nhau, hoặc khi lớp đã kế thừa lớp khác. Chưa chắc thì bắt đầu bằng interface.

</details>

<details>
<summary><b>Câu 22:</b> Abstract class <code>implements</code> một interface có phải viết đủ các phương thức không?</summary>

Không. Phần chưa viết được chuyển cho lớp con. Lớp thường đầu tiên trong cây kế thừa phải viết đủ.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao thư viện Java có cả <code>List</code> và <code>AbstractList</code>?</summary>

`List` là interface để bên ngoài sử dụng và cho phép mọi cách cài đặt. `AbstractList` viết sẵn hầu hết phương thức dựa trên `get()` và `size()`, giúp người muốn tạo một loại `List` mới viết rất ít code.

</details>

<details>
<summary><b>Câu 24:</b> Abstract class chỉ có một abstract method thì viết bằng lambda được không?</summary>

Không. Lambda chỉ dùng cho interface có đúng một phương thức trừu tượng. Với abstract class thì dùng lớp vô danh.

</details>

### Thiết kế và tình huống

<details>
<summary><b>Câu 25:</b> Template Method gồm những loại bước nào? Khai báo mỗi loại ra sao?</summary>

Phương thức khung là `final`. Bước bắt buộc là `protected abstract`. Bước tùy chọn (hook) là `protected` có sẵn phần thân mặc định.

</details>

<details>
<summary><b>Câu 26:</b> Trừu tượng bị rò rỉ là gì? Cho ví dụ.</summary>

Là khi chi tiết bên trong lộ ra ở phần khai báo. Ví dụ repository trả về `ResultSet` và ném `SQLException`: nơi dùng biết bên trong là SQL, nên không đổi sang cách lưu khác được mà không sửa nơi dùng.

</details>

<details>
<summary><b>Câu 27:</b> Các loại tài khoản có quy định rút tiền khác nhau. Thiết kế thế nào?</summary>

Abstract class `Account` giữ số dư và viết khung `withdraw()` là `final`, trong đó gọi abstract method `minimumBalance()`. Mỗi loại tài khoản chỉ trả về mức số dư thấp nhất được phép.

</details>

<details>
<summary><b>Câu 28:</b> Muốn ép mọi lớp con phải viết <code>toString()</code> thì làm sao?</summary>

Khai báo lại trong abstract class: `public abstract String toString();`. Lớp con không viết sẽ bị lỗi biên dịch, dù `Object` đã có sẵn bản mặc định.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào không nên tạo abstract class?</summary>

Khi mới có một lớp con và chưa rõ phần chung, khi chỉ muốn gom vài hàm tiện ích, hoặc khi các lớp chỉ giống nhau về khả năng chứ không cùng họ.

</details>

<details>
<summary><b>Câu 30:</b> Enum có abstract method được không? Dùng để làm gì?</summary>

Được. Mỗi hằng số phải tự viết phần thân, nên mỗi giá trị có hành vi riêng mà không cần `switch`. Thêm hằng số mới mà quên viết là lỗi biên dịch.

</details>

---

| [« Bài 6: Tính đa hình](./06-polymorphism.md) | [Về đầu trang](#bài-7-lớp-trừu-tượng-abstract-class) | [Bài 8: Giao diện »](./08-interface.md) |
| :--- | :---: | ---: |
