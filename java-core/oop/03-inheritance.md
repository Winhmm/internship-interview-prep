# Bài 3: Tính kế thừa (Inheritance)

> **Java Core · OOP · Bài 3/15**
>
> Kế thừa cho phép xây lớp mới dựa trên lớp có sẵn, thay vì viết lại từ đầu. Đây là nền tảng để hiểu [tính đa hình](./06-polymorphism.md), và là chủ đề có nhiều câu hỏi "bẫy" khi phỏng vấn: thứ tự chạy constructor, ghi đè hay nạp chồng, vì sao Java không cho kế thừa nhiều lớp, và khi nào **không nên** dùng kế thừa.

**Sau bài này bạn sẽ nắm được:**

- [x] Kế thừa là gì, phân biệt quan hệ **là một** (IS-A) và **có một** (HAS-A)
- [x] Lớp con nhận được gì, không nhận được gì từ lớp cha, và đối tượng lớp con trông thế nào trong bộ nhớ
- [x] Constructor chạy theo thứ tự nào, cách dùng `super(...)`
- [x] Ghi đè phương thức đúng quy tắc, phân biệt với nạp chồng và che khuất
- [x] Ép kiểu lên, ép kiểu xuống, dùng `instanceof` an toàn
- [x] Chặn hoặc giới hạn kế thừa bằng `final` và `sealed`
- [x] Khi nào dùng kế thừa, khi nào nên thay bằng composition
- [x] Ví dụ tổng hợp: hệ thống tính lương nhân viên

**Bản đồ bài học:**

```mermaid
mindmap
  root((Inheritance))
    Khái niệm
      extends
      IS-A và HAS-A
      Mọi lớp kế thừa Object
    Lớp con nhận gì
      Thuộc tính, phương thức
      private vẫn tồn tại
      Constructor không kế thừa
    Constructor
      super ngầm định
      Thứ tự khởi tạo
    Ghi đè
      Override
      Khác overload
      Che khuất
    Ép kiểu
      Upcasting
      Downcasting
      instanceof
    Kiểm soát
      final
      sealed
    Thiết kế
      Composition
      Liskov
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Dùng xuyên suốt **một** họ ví dụ: `Animal` là cha, `Dog` và `Cat` là con. Chỉ đổi sang ví dụ khác khi đã nắm ý chính.
> 2. Với mỗi đoạn code có `super` hoặc ghi đè, **che phần kết quả lại** và đoán trước. Bài này học bằng cách đoán sai rồi hiểu vì sao sai.
> 3. Phần đáng dạy kỹ nhất là [mục 4](#4-constructor-và-super) (thứ tự constructor) và [mục 5](#5-ghi-đè-phương-thức-override) (ghi đè), vì hầu hết câu hỏi phỏng vấn nằm ở đây.
> 4. Đừng bỏ qua [mục 11](#11-khi-nào-không-nên-dùng-kế-thừa). Biết khi nào **không** dùng kế thừa mới là điểm phân biệt người hiểu sâu.

> [!NOTE]
> **Kiến thức cần có trước:** [Class và Object](./01-class-and-object.md), [Encapsulation](./02-encapsulation.md).
>
> **Cách chạy thử code:** mỗi ví dụ có `public class Main` nên lưu thành một file `Main.java` riêng trong thư mục riêng để tránh trùng tên lớp. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Khái niệm](#1-khái-niệm)
2. [Ví dụ minh họa](#2-ví-dụ-minh-họa)
3. [Lớp con nhận được gì từ lớp cha?](#3-lớp-con-nhận-được-gì-từ-lớp-cha)
4. [Constructor và super()](#4-constructor-và-super)
5. [Ghi đè phương thức (Override)](#5-ghi-đè-phương-thức-override)
6. [Che khuất thuộc tính và phương thức static](#6-che-khuất-thuộc-tính-và-phương-thức-static)
7. [Các kiểu kế thừa](#7-các-kiểu-kế-thừa)
8. [Lớp Object: tổ tiên của mọi lớp](#8-lớp-object-tổ-tiên-của-mọi-lớp)
9. [Ép kiểu và instanceof](#9-ép-kiểu-và-instanceof)
10. [Chặn và giới hạn kế thừa: final, sealed](#10-chặn-và-giới-hạn-kế-thừa-final-sealed)
11. [Khi nào không nên dùng kế thừa?](#11-khi-nào-không-nên-dùng-kế-thừa)
12. [Ví dụ tổng hợp: tính lương nhân viên](#12-ví-dụ-tổng-hợp-tính-lương-nhân-viên)
13. [Lợi ích và cái giá của kế thừa](#13-lợi-ích-và-cái-giá-của-kế-thừa)
14. [Lỗi thường gặp](#14-lỗi-thường-gặp)
15. [Tóm tắt nhanh](#15-tóm-tắt-nhanh)
16. [Bài tập thực hành](#16-bài-tập-thực-hành)
17. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Trường bạn có ba loại đơn: xin nghỉ học, xin học bổng, xin chuyển lớp. Đơn nào cũng bắt đầu bằng họ tên, mã sinh viên, lớp, số điện thoại. Lúc làm ba mẫu đơn, bạn chép phần đó ba lần.

Rồi trường yêu cầu thêm ô "email". Bạn phải sửa cả ba mẫu, và quên mất mẫu chuyển lớp.

Cách khôn hơn: làm **một mẫu chung** có sẵn phần thông tin cá nhân, ba loại đơn chỉ **viết thêm** phần riêng của mình. Sửa mẫu chung một lần, cả ba đơn cùng thay đổi. Trong Java, mẫu chung là **lớp cha**, ba loại đơn là **lớp con**.

![Ba tờ đơn chép lại cùng một phần thông tin cá nhân, và một mẫu chung được ba đơn dùng lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Kế thừa (inheritance)** | Lớp con có sẵn những gì lớp cha có | Con thừa hưởng nhà của cha mẹ |
| **Lớp cha (superclass)** | Lớp chứa phần chung | Mẫu đơn chung |
| **Lớp con (subclass)** | Lớp dùng lại lớp cha và thêm phần riêng | Đơn xin học bổng |
| `extends` | "Kế thừa từ" | "Dựa trên mẫu..." |
| `super` | Phần thuộc về lớp cha | "Như trong mẫu chung đã ghi" |
| **Ghi đè (override)** | Lớp con làm lại một việc theo cách của mình | Cùng món canh chua, mỗi nhà nấu một kiểu |
| **Quan hệ IS-A** | "Là một": chó **là một** động vật | Hình vuông là một hình |
| **Quan hệ HAS-A** | "Có một": xe **có một** động cơ | Nhà có cửa sổ |
| **Ép kiểu (cast)** | Nói với Java rằng đối tượng này thuộc loại cụ thể hơn | "Đây không chỉ là xe, đây là xe tải" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4.1, 4.2, 5 | Viết được lớp cha, lớp con, dùng `super` |
| **Lần hai** | 7, 8, 9, 11, 12 | Biết khi nào **không** nên kế thừa |
| **Khi ôn phỏng vấn** | 4.3, 4.4, 6, 10 | Thứ tự khởi tạo, che khuất, `final`, `sealed` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#16-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Khái niệm

### 1.1. Kế thừa là gì?

Tính kế thừa (Inheritance) là cơ chế cho phép một lớp **nhận lại thuộc tính và phương thức của một lớp có sẵn**, rồi **bổ sung hoặc thay đổi** cho phù hợp. Lớp cho gọi là **lớp cha**, lớp nhận gọi là **lớp con**.

> [!TIP]
> **Hình dung dễ nhớ:** mọi điện thoại đều gọi và nhắn tin được. Khi hãng làm **điện thoại thông minh**, họ không phát minh lại việc gọi và nhắn tin, mà lấy nguyên những gì điện thoại đã có, **thêm** chụp ảnh, lướt web, và **làm lại** màn hình gọi cho đẹp hơn. Điện thoại thông minh **là một** điện thoại, chỉ là có nhiều thứ hơn.

![Lớp con Dog nhận name, eat từ Animal, thêm breed và làm lại makeSound](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-idea.png)

Lớp con làm được ba việc:

| Việc | Ý nghĩa | Ví dụ với `Dog extends Animal` |
| :--- | :--- | :--- |
| **Dùng lại** | Có sẵn thành viên của lớp cha mà không phải viết | `name`, `eat()` |
| **Thêm mới** | Có thêm thành viên riêng | `breed`, `fetch()` |
| **Ghi đè** | Làm lại một phương thức của lớp cha theo cách riêng | `makeSound()` kêu "Woof" |

### 1.2. Các thuật ngữ

| Thuật ngữ | Tên khác hay gặp |
| :--- | :--- |
| **Lớp cha** | superclass, parent class, base class |
| **Lớp con** | subclass, child class, derived class |
| **Kế thừa** | `extends` (mở rộng), inherit |

Java chọn từ `extends` nghĩa là "**mở rộng**", rất sát nghĩa: lớp con là lớp cha được mở rộng thêm. Vì vậy tuy tên là "sub" (dưới, nhỏ hơn), lớp con thường **có nhiều thành viên hơn** lớp cha.

### 1.3. IS-A và HAS-A

Trước khi viết `extends`, hãy đọc thành lời câu "**lớp con là một lớp cha**". Nghe hợp lý thì mới dùng kế thừa.

| Câu nói | Quan hệ | Cách viết trong Java |
| :--- | :--- | :--- |
| Con chó **là một** động vật | IS-A | `class Dog extends Animal` |
| Lập trình viên **là một** nhân viên | IS-A | `class Developer extends Employee` |
| Xe hơi **có một** động cơ | HAS-A | `class Car { private Engine engine; }` |
| Lớp học **có nhiều** sinh viên | HAS-A | `class Classroom { private List<Student> students; }` |

`class Car extends Engine` vẫn **biên dịch được**, nhưng sai về ý nghĩa: xe hơi không phải là một loại động cơ. Quan hệ HAS-A được làm bằng cách đặt đối tượng này làm thuộc tính của đối tượng kia, gọi là **composition**, xem kỹ ở [mục 11](#11-khi-nào-không-nên-dùng-kế-thừa).

### 1.4. Kế thừa trong Java

```java
class Animal {
    // thành viên chung
}

class Dog extends Animal {
    // thành viên riêng của Dog
}
```

- Mỗi lớp chỉ được `extends` **đúng một** lớp ([mục 7](#7-các-kiểu-kế-thừa)).
- Lớp không ghi `extends` thì tự động kế thừa lớp **`Object`** ([mục 8](#8-lớp-object-tổ-tiên-của-mọi-lớp)).
- Quan hệ có tính **bắc cầu**: `Puppy extends Dog`, `Dog extends Animal` thì `Puppy` cũng là một `Animal`.
- Không được kế thừa **vòng tròn**: `A extends B` và `B extends A` báo lỗi biên dịch.

---

## 2. Ví dụ minh họa

### 2.1. Khi không dùng kế thừa

Hai lớp `Dog` và `Cat` có phần lớn code giống hệt nhau:

```java
class Dog {
    private final String name;

    Dog(String name) {
        this.name = name;
    }

    void eat() {
        System.out.println(name + " is eating");
    }

    void sleep() {
        System.out.println(name + " is sleeping");
    }

    void bark() {
        System.out.println(name + ": Woof!");
    }
}

class Cat {
    private final String name;

    Cat(String name) {
        this.name = name;
    }

    void eat() {
        System.out.println(name + " is eating");
    }

    void sleep() {
        System.out.println(name + " is sleeping");
    }

    void meow() {
        System.out.println(name + ": Meow!");
    }
}
```

Có 20 loại động vật thì chép 20 lần. Muốn đổi câu thông báo khi ăn phải sửa 20 chỗ, sót một chỗ là chương trình chạy không đồng nhất.

### 2.2. Khi dùng kế thừa

Đưa phần **giống nhau** lên lớp cha `Animal`, lớp con chỉ viết phần **khác**:

```java
class Animal {
    private final String name;

    Animal(String name) {
        this.name = name;
    }

    String getName() {
        return name;
    }

    void eat() {
        System.out.println(name + " is eating");
    }

    void sleep() {
        System.out.println(name + " is sleeping");
    }
}

class Dog extends Animal {
    Dog(String name) {
        super(name);
    }

    void bark() {
        System.out.println(getName() + ": Woof!");
    }
}

class Cat extends Animal {
    Cat(String name) {
        super(name);
    }

    void meow() {
        System.out.println(getName() + ": Meow!");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog("Rex");
        dog.eat();      // có sẵn từ Animal
        dog.bark();     // của riêng Dog

        Cat cat = new Cat("Mimi");
        cat.sleep();    // có sẵn từ Animal
        cat.meow();     // của riêng Cat
    }
}
```

**Kết quả:**

```text
Rex is eating
Rex: Woof!
Mimi is sleeping
Mimi: Meow!
```

**Giải thích:**

- `Dog` không hề viết `eat()`, nhưng `dog.eat()` vẫn chạy vì được kế thừa từ `Animal`.
- `super(name)` gọi constructor của `Animal` để gán `name`, vì `name` là việc của lớp cha.
- Trong `Dog` phải dùng `getName()` thay vì `name`, vì `name` là `private` của `Animal`. Đóng gói **vẫn có hiệu lực** giữa cha và con.
- `cat.bark()` sẽ báo lỗi biên dịch: `Cat` và `Dog` là **anh em**, không nhận được gì của nhau.

![Trước khi kế thừa hai lớp lặp lại name, eat, sleep, sau khi kế thừa phần chung nằm ở Animal](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-before-after.png)

---

## 3. Lớp con nhận được gì từ lớp cha?

### 3.1. Bảng tổng hợp

| Thành viên của lớp cha | Lớp con dùng trực tiếp được không? | Ghi chú |
| :--- | :---: | :--- |
| Thuộc tính, phương thức `public` | Có | |
| Thuộc tính, phương thức `protected` | Có | Kể cả khác package, qua kế thừa ([bài 2, mục 3.3](./02-encapsulation.md#33-protected-khi-khác-package)) |
| Thuộc tính, phương thức `default` | Chỉ khi **cùng package** | |
| Thuộc tính, phương thức `private` | Không | Vẫn **tồn tại** trong đối tượng, xem mục 3.2 |
| Thành viên `static` | Có, theo mức truy cập | Dùng chung, không nhân bản cho lớp con |
| **Constructor** | **Không được kế thừa** | Phải gọi qua `super(...)` ([mục 4](#4-constructor-và-super)) |

### 3.2. Thuộc tính private của cha vẫn nằm trong đối tượng con

Đây là điểm nhiều người hiểu nhầm. `private` chỉ chặn việc **truy cập từ code của lớp con**, chứ không làm thuộc tính biến mất. Trong ví dụ trên, `new Dog("Rex")` có `name` không? **Có**, nếu không thì `eat()` lấy đâu ra tên để in.

![Một đối tượng Dog trên heap gồm phần của Animal và phần của Dog](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-object-memory.png)

Tạo một đối tượng `Dog` thì trên heap chỉ có **một** đối tượng duy nhất, chứa thuộc tính của **cả chuỗi kế thừa**. Không có một đối tượng `Animal` riêng nào được tạo kèm.

```java
class Animal {
    private String name = "Rex";

    String getName() {
        return name;
    }
}

class Dog extends Animal {
    void show() {
        System.out.println(name);
    }
}

public class Main {
    public static void main(String[] args) {
        new Dog().show();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:11: error: name has private access in Animal
        System.out.println(name);
                           ^
```

Sửa bằng cách gọi `getName()`.

### 3.3. Nên để thuộc tính là private hay protected?

`protected` cho lớp con dùng thẳng thuộc tính nên trông tiện hơn, nhưng cũng mở cửa cho **mọi lớp con và mọi lớp cùng package** gán giá trị sai, phá bất biến của lớp cha.

> [!TIP]
> Quy tắc thực hành: giữ **thuộc tính là `private`**, cung cấp **phương thức `protected`** cho những việc chỉ lớp con mới cần. Lớp cha vẫn kiểm soát được dữ liệu của mình.

---

## 4. Constructor và super()

### 4.1. Constructor của cha luôn chạy trước

Muốn xây tầng hai thì phải có tầng một. Phần dữ liệu của lớp cha phải được khởi tạo **xong** trước khi lớp con làm phần của mình:

```java
class Animal {
    Animal() {
        System.out.println("1. Animal constructor");
    }
}

class Dog extends Animal {
    Dog() {
        System.out.println("2. Dog constructor");
    }
}

class Puppy extends Dog {
    Puppy() {
        System.out.println("3. Puppy constructor");
    }
}

public class Main {
    public static void main(String[] args) {
        new Puppy();
    }
}
```

**Kết quả:**

```text
1. Animal constructor
2. Dog constructor
3. Puppy constructor
```

Không ai viết `super()`, nhưng constructor của cha vẫn chạy. Lý do: nếu constructor không bắt đầu bằng `super(...)` hay `this(...)`, trình biên dịch **tự chèn `super();`** vào dòng đầu tiên.

![Lời gọi constructor đi từ Puppy lên Object, thân constructor chạy từ Object xuống Puppy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-constructor-chain.png)

Lời gọi đi **từ con lên cha**, còn thân constructor chạy **từ cha xuống con**.

### 4.2. Khi lớp cha không có constructor không tham số

`super()` được chèn tự động là lời gọi **không tham số**. Nếu lớp cha không có constructor như vậy thì lỗi:

```java
class Animal {
    private final String name;

    Animal(String name) {
        this.name = name;
    }
}

class Dog extends Animal {
    Dog() {
        System.out.println("Dog created");
    }
}

public class Main {
    public static void main(String[] args) {
        new Dog();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:10: error: constructor Animal in class Animal cannot be applied to given types;
    Dog() {
          ^
  required: String
  found:    no arguments
  reason: actual and formal argument lists differ in length
```

Nhớ lại [bài 1](./01-class-and-object.md): khi đã tự viết một constructor bất kỳ thì Java **không** tặng constructor mặc định nữa. Cách sửa đúng là gọi rõ `super(...)` với tham số phù hợp:

```java
class Animal {
    private final String name;

    Animal(String name) {
        this.name = name;
    }

    String getName() {
        return name;
    }
}

class Dog extends Animal {
    private final String breed;

    Dog(String name, String breed) {
        super(name);          // phần của cha giao cho cha
        this.breed = breed;   // phần của mình tự làm
    }

    Dog(String name) {
        this(name, "Unknown");  // gọi constructor khác của chính Dog
    }

    String info() {
        return getName() + " (" + breed + ")";
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Dog("Rex", "Husky").info());
        System.out.println(new Dog("Lucky").info());
    }
}
```

**Kết quả:**

```text
Rex (Husky)
Lucky (Unknown)
```

**Quy tắc về `super(...)` và `this(...)`:**

- Phải là **câu lệnh đầu tiên** trong constructor.
- Vì vậy một constructor chỉ dùng được **một trong hai**. `Dog(String name)` gọi `this(...)`, và constructor được gọi tới mới là nơi gọi `super(...)`.
- Không dùng được thuộc tính hay phương thức của đối tượng trong tham số của `super(...)`, vì lúc đó đối tượng chưa được khởi tạo.

> [!NOTE]
> Từ **Java 25**, quy tắc "câu lệnh đầu tiên" được nới lỏng: được viết một số câu lệnh trước `super(...)`, ví dụ kiểm tra tham số, miễn là không đọc tới đối tượng đang tạo. Khi học và phỏng vấn, cứ trả lời theo quy tắc cũ và nhắc thêm điểm mới này nếu nhớ.

### 4.3. Thứ tự khởi tạo đầy đủ

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Bài 1 đã học thứ tự khởi tạo của một lớp. Khi có kế thừa, thêm phần của lớp cha:

```java
class Parent {
    static { System.out.println("1. Parent static block"); }

    int a = print("3. Parent field");

    { System.out.println("4. Parent instance block"); }

    Parent() { System.out.println("5. Parent constructor"); }

    static int print(String message) {
        System.out.println(message);
        return 0;
    }
}

class Child extends Parent {
    static { System.out.println("2. Child static block"); }

    int b = print("6. Child field");

    { System.out.println("7. Child instance block"); }

    Child() { System.out.println("8. Child constructor"); }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("--- first object");
        new Child();
        System.out.println("--- second object");
        new Child();
    }
}
```

**Kết quả:**

```text
--- first object
1. Parent static block
2. Child static block
3. Parent field
4. Parent instance block
5. Parent constructor
6. Child field
7. Child instance block
8. Child constructor
--- second object
3. Parent field
4. Parent instance block
5. Parent constructor
6. Child field
7. Child instance block
8. Child constructor
```

> [!IMPORTANT]
> **Cách nhớ:** *static trước, cha trước, thuộc tính trước constructor*.
> 1. Phần `static` của cha, rồi của con, **chỉ một lần** khi lớp được nạp.
> 2. Thuộc tính và khối khởi tạo của cha, rồi **constructor của cha**.
> 3. Thuộc tính và khối khởi tạo của con, rồi **constructor của con**.

### 4.4. Bẫy: gọi phương thức bị ghi đè trong constructor

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Kết quả của đoạn code này là câu hỏi phỏng vấn kinh điển:

```java
class Parent {
    Parent() {
        show();
    }

    void show() {
        System.out.println("Parent");
    }
}

class Child extends Parent {
    private String message = "Hello";

    @Override
    void show() {
        System.out.println("Child: " + message);
    }
}

public class Main {
    public static void main(String[] args) {
        Child c = new Child();
        c.show();
    }
}
```

**Kết quả:**

```text
Child: null
Child: Hello
```

**Giải thích:**

- `new Child()` chạy constructor của `Parent` trước, trong đó gọi `show()`.
- Đối tượng đang tạo là `Child` nên `show()` **của `Child`** được chạy ([mục 5](#5-ghi-đè-phương-thức-override)).
- Nhưng lúc này thuộc tính của `Child` **chưa được khởi tạo** (bước 3 ở mục 4.3), nên `message` vẫn là `null`.

> [!CAUTION]
> Trong constructor, chỉ gọi phương thức `private`, `static` hoặc `final`, là những phương thức lớp con **không thể ghi đè**. Đây cũng là lý do [bài 2](./02-encapsulation.md#46-lưu-ý-về-getter-và-setter) khuyên cẩn thận khi gọi setter từ constructor.

---

## 5. Ghi đè phương thức (Override)

> [!TIP]
> Mục này là phần cần biết để hiểu kế thừa. Cơ chế bên trong JVM, từng quy tắc kèm lỗi thật và cách ghi đè `equals`, `hashCode` nằm ở bài riêng: [Override](./04-method-overriding.md).

### 5.1. Khái niệm

**Ghi đè** là lớp con **viết lại phần thân** của một phương thức đã có ở lớp cha, giữ nguyên tên và danh sách tham số:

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

class Fish extends Animal {
}

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog();
        dog.makeSound();

        Fish fish = new Fish();
        fish.makeSound();

        Animal animal = new Dog();
        animal.makeSound();
    }
}
```

**Kết quả:**

```text
Woof!
Some sound
Woof!
```

**Giải thích:**

- `Dog` ghi đè nên chạy bản của `Dog`. `Fish` không ghi đè nên dùng bản của `Animal`.
- Dòng cuối quan trọng nhất: biến khai báo kiểu `Animal`, nhưng **đối tượng thật là `Dog`**, nên vẫn kêu "Woof!". Java chọn phương thức theo **đối tượng thật lúc chạy**, không theo kiểu của biến. Cơ chế này là cốt lõi của **đa hình**, sẽ học kỹ ở bài sau.

![JVM tìm phương thức từ lớp thật của đối tượng rồi đi ngược lên lớp cha](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-method-lookup.png)

Về mặt ý nghĩa, JVM tìm phương thức **bắt đầu từ lớp thật của đối tượng**, không có thì đi lên lớp cha, cứ thế tới `Object`. Gặp bản nào trước thì chạy bản đó.

### 5.2. Vì sao luôn nên viết @Override?

`@Override` nhờ trình biên dịch kiểm tra giúp "tôi định ghi đè, xem có đúng không". Thiếu nó, gõ sai tên hay sai tham số sẽ tạo ra **một phương thức mới**, và chương trình chạy sai mà không báo gì:

```java
class Animal {
    void makeSound() {
        System.out.println("Some sound");
    }
}

class Dog extends Animal {
    @Override
    void makesound() {
        System.out.println("Woof!");
    }
}

public class Main {
    public static void main(String[] args) {
        new Dog().makeSound();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:8: error: method does not override or implement a method from a supertype
    @Override
    ^
```

Nhờ có `@Override`, lỗi gõ chữ `s` thường được phát hiện ngay. Bỏ `@Override` đi thì chương trình biên dịch được và in ra `Some sound`.

### 5.3. Gọi lại phương thức của cha bằng super

Ghi đè không nhất thiết là vứt bỏ hoàn toàn bản cũ. `super.tênPhươngThức()` gọi bản của lớp cha để **làm thêm** thay vì làm lại:

```java
class Employee {
    private final String name;

    Employee(String name) {
        this.name = name;
    }

    String describe() {
        return "Name: " + name;
    }
}

class Manager extends Employee {
    private final int teamSize;

    Manager(String name, int teamSize) {
        super(name);
        this.teamSize = teamSize;
    }

    @Override
    String describe() {
        return super.describe() + ", team size: " + teamSize;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Manager("Lan", 5).describe());
    }
}
```

**Kết quả:**

```text
Name: Lan, team size: 5
```

> [!CAUTION]
> Quên `super.` mà viết `return describe() + ...` thì phương thức **tự gọi chính nó** mãi mãi, dẫn tới `StackOverflowError`. Ngoài ra Java không cho nhảy cóc: không có cú pháp `super.super.describe()` để gọi bản của lớp ông.

**Ba cách dùng `super`:**

| Cách viết | Ý nghĩa |
| :--- | :--- |
| `super(...)` | Gọi constructor của lớp cha, chỉ dùng ở đầu constructor |
| `super.method()` | Gọi phiên bản của lớp cha khi lớp con đã ghi đè |
| `super.field` | Truy cập thuộc tính của lớp cha khi lớp con khai báo trùng tên |

### 5.4. Các quy tắc khi ghi đè

| # | Quy tắc | Sai thì sao? |
| :---: | :--- | :--- |
| 1 | **Tên và danh sách tham số** phải giống hệt | Thành nạp chồng, không phải ghi đè |
| 2 | **Kiểu trả về** giống hệt, hoặc là **lớp con** của kiểu ban đầu (covariant return) | Lỗi biên dịch |
| 3 | Mức truy cập **không được hẹp hơn** bản của cha | Lỗi biên dịch |
| 4 | Không được ném thêm **checked exception** mới hoặc rộng hơn | Lỗi biên dịch |
| 5 | Phương thức **`final`** không ghi đè được | Lỗi biên dịch |
| 6 | Phương thức **`private`** không ghi đè được, vì lớp con không thấy nó | Thành phương thức mới, không liên quan |
| 7 | Phương thức **`static`** không ghi đè được, chỉ bị **che khuất** | Xem [mục 6](#6-che-khuất-thuộc-tính-và-phương-thức-static) |

**Vì sao có quy tắc 3?** Vì nơi nào dùng được `Animal` thì phải dùng được `Dog`. Nếu `Animal` hứa `makeSound()` là `public` mà `Dog` thu hẹp thành `private`, người cầm biến `Animal` sẽ gọi vào một thứ không được phép gọi:

```java
class Animal {
    public void makeSound() {
        System.out.println("Some sound");
    }
}

class Dog extends Animal {
    @Override
    void makeSound() {
        System.out.println("Woof!");
    }
}

public class Main {
    public static void main(String[] args) {
        new Dog().makeSound();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:9: error: makeSound() in Dog cannot override makeSound() in Animal
    void makeSound() {
         ^
  attempting to assign weaker access privileges; was public
```

Mức `default` (không ghi gì) hẹp hơn `public`. Chiều ngược lại, **mở rộng** từ `protected` thành `public`, thì được.

**Quy tắc 2, covariant return**, giúp nơi gọi khỏi phải ép kiểu:

```java
class Animal {
    Animal reproduce() {
        return new Animal();
    }
}

class Dog extends Animal {
    @Override
    Dog reproduce() {          // Dog là lớp con của Animal nên hợp lệ
        return new Dog();
    }

    void bark() {
        System.out.println("Woof!");
    }
}

public class Main {
    public static void main(String[] args) {
        new Dog().reproduce().bark();
    }
}
```

**Kết quả:**

```text
Woof!
```

### 5.5. Ghi đè (override) và nạp chồng (overload)

> [!TIP]
> Nạp chồng có bài riêng, gồm quy tắc chọn phương thức và các bẫy thường gặp: [Overload](./05-method-overloading.md).

Hai khái niệm tên gần giống nhau và gần như chắc chắn được hỏi khi phỏng vấn:

| | Override (ghi đè) | Overload (nạp chồng) |
| :--- | :--- | :--- |
| Ở đâu | Giữa lớp cha và lớp con | Trong cùng một lớp (hoặc cả lớp con) |
| Tên phương thức | Giống | Giống |
| Danh sách tham số | **Giống hệt** | **Phải khác** |
| Kiểu trả về | Giống, hoặc là lớp con | Tùy ý |
| Chọn bản nào để chạy | **Lúc chạy**, theo đối tượng thật | **Lúc biên dịch**, theo kiểu khai báo của tham số |
| Mục đích | Lớp con làm theo cách riêng | Cùng một việc với đầu vào khác nhau |

Đoạn code sau trộn cả hai để thấy sự khác biệt:

```java
class Animal {
    void eat() {
        System.out.println("Animal eats");
    }
}

class Dog extends Animal {
    @Override
    void eat() {                       // override
        System.out.println("Dog eats");
    }

    void eat(String food) {            // overload
        System.out.println("Dog eats " + food);
    }
}

public class Main {
    static void feed(Animal a) {
        System.out.print("feed(Animal): ");
        a.eat();
    }

    static void feed(Dog d) {
        System.out.print("feed(Dog): ");
        d.eat();
    }

    public static void main(String[] args) {
        Animal a = new Dog();
        feed(a);
        feed(new Dog());
        new Dog().eat("bone");
    }
}
```

**Kết quả:**

```text
feed(Animal): Dog eats
feed(Dog): Dog eats
Dog eats bone
```

Dòng đầu tiên là điểm thú vị: `a` có kiểu khai báo là `Animal` nên trình biên dịch chọn `feed(Animal)` (**overload, theo kiểu khai báo**). Nhưng bên trong, `a.eat()` lại chạy bản của `Dog` (**override, theo đối tượng thật**).

---

## 6. Che khuất thuộc tính và phương thức static

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Thuộc tính không bị ghi đè

Chỉ **phương thức của đối tượng** mới ghi đè được. Lớp con khai báo thuộc tính **trùng tên** với cha thì đối tượng có **cả hai**, và bản của con che khuất bản của cha (field hiding):

```java
class Animal {
    String type = "Animal";

    String getType() {
        return type;
    }
}

class Dog extends Animal {
    String type = "Dog";

    @Override
    String getType() {
        return type;
    }

    void showBoth() {
        System.out.println(type + " / " + super.type);
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        System.out.println(a.type);
        System.out.println(a.getType());
        new Dog().showBoth();
    }
}
```

**Kết quả:**

```text
Animal
Dog
Dog / Animal
```

![Đối tượng Dog có hai thuộc tính type, thuộc tính chọn theo kiểu biến còn phương thức chọn theo đối tượng thật](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-field-hiding.png)

- `a.type` chọn theo **kiểu khai báo của biến** (`Animal`), nên ra `Animal`.
- `a.getType()` chọn theo **đối tượng thật** (`Dog`), nên ra `Dog`.

Cùng một đối tượng mà hỏi hai cách ra hai kết quả, rất dễ gây lỗi. **Đừng bao giờ khai báo thuộc tính trùng tên với lớp cha.** Để thuộc tính `private` và truy cập qua phương thức thì không gặp chuyện này.

### 6.2. Phương thức static bị che khuất

Phương thức `static` thuộc về **lớp**, không thuộc về đối tượng, nên không có "đối tượng thật" nào để chọn lúc chạy:

```java
class Animal {
    static void info() {
        System.out.println("Animal info");
    }
}

class Dog extends Animal {
    static void info() {
        System.out.println("Dog info");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal.info();
        Dog.info();

        Animal a = new Dog();
        a.info();
    }
}
```

**Kết quả:**

```text
Animal info
Dog info
Animal info
```

`a.info()` ra `Animal info` vì được chọn theo kiểu khai báo của `a`. Thêm `@Override` vào `info()` của `Dog` sẽ báo lỗi biên dịch, xác nhận đây không phải ghi đè. Luôn gọi phương thức `static` qua **tên lớp** để khỏi nhầm.

### 6.3. Tổng kết: chọn theo cái gì?

| Thành viên | Chọn theo | Thời điểm |
| :--- | :--- | :--- |
| Phương thức của đối tượng | **Đối tượng thật** | Lúc chạy |
| Thuộc tính | Kiểu khai báo của biến | Lúc biên dịch |
| Phương thức `static` | Kiểu khai báo của biến | Lúc biên dịch |
| Bản nạp chồng nào | Kiểu khai báo của tham số | Lúc biên dịch |

---

## 7. Các kiểu kế thừa

![Kế thừa đơn, nhiều cấp, phân nhánh thì được, kế thừa nhiều lớp thì không](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-types.png)

| Kiểu | Mô tả | Java cho phép với lớp? |
| :--- | :--- | :---: |
| **Đơn** (single) | Một con, một cha | Có |
| **Nhiều cấp** (multilevel) | Ông, cha, con | Có |
| **Phân nhánh** (hierarchical) | Một cha, nhiều con | Có |
| **Đa kế thừa** (multiple) | Một con, **nhiều cha** | **Không** |

### Vì sao Java không cho đa kế thừa lớp?

Vì **bài toán hình thoi** (diamond problem). Giả sử được phép viết như sau:

```java
class Device { void start() { } }
class Printer extends Device { void start() { System.out.println("Printer"); } }
class Scanner extends Device { void start() { System.out.println("Scanner"); } }

class Copier extends Printer, Scanner { }   // KHÔNG hợp lệ trong Java
```

`new Copier().start()` phải chạy bản của `Printer` hay `Scanner`? Không có câu trả lời hợp lý. Ngoài ra, nếu `Device` có thuộc tính thì `Copier` có một hay hai bản? Java chọn cách đơn giản là **cấm hẳn**.

**Thay thế bằng interface:** một lớp được `implements` **nhiều** interface. Nếu hai interface có phương thức `default` trùng nhau, trình biên dịch **bắt buộc** lớp phải tự ghi đè để nói rõ chọn cái nào:

```java
interface Printable {
    default void start() {
        System.out.println("Printer starts");
    }
}

interface Scannable {
    default void start() {
        System.out.println("Scanner starts");
    }
}

class Copier implements Printable, Scannable {
    @Override
    public void start() {
        Printable.super.start();
        Scannable.super.start();
    }
}

public class Main {
    public static void main(String[] args) {
        new Copier().start();
    }
}
```

**Kết quả:**

```text
Printer starts
Scanner starts
```

Interface có bài riêng ở [bài 8](./08-interface.md). Ở đây chỉ cần nhớ: **`extends` một lớp, `implements` nhiều interface**.

> [!TIP]
> Đừng để cây kế thừa **quá sâu**. Muốn hiểu một lớp ở tầng thứ 5 phải đọc cả 4 lớp phía trên. Thực tế nên dừng ở 2 đến 3 tầng do mình tự viết.

---

## 8. Lớp Object: tổ tiên của mọi lớp

### 8.1. Những gì có sẵn từ Object

![Lớp Object ở gốc, String, mảng int, Animal, Student ở dưới, Dog dưới Animal](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-object-root.png)

Lớp không ghi `extends` thì ngầm `extends Object`. Vì vậy **mọi** đối tượng trong Java, kể cả mảng, đều có các phương thức sau:

| Phương thức | Mặc định làm gì | Có nên ghi đè? |
| :--- | :--- | :--- |
| `toString()` | Trả về `TênLớp@mã băm` | Nên, để in ra dễ đọc |
| `equals(Object o)` | So sánh **tham chiếu** (`==`) | Khi cần so theo nội dung |
| `hashCode()` | Số sinh từ danh tính của đối tượng | **Bắt buộc** khi đã ghi đè `equals` |
| `getClass()` | Trả về lớp thật của đối tượng | Không được, là `final` |
| `clone()` | Sao chép nông, `protected` | Hạn chế, nên dùng constructor sao chép |
| `wait()`, `notify()`, `notifyAll()` | Phối hợp giữa các luồng | Không được, là `final` |
| `finalize()` | Gọi trước khi bị thu gom rác | **Đừng dùng**, đã bị loại bỏ dần từ Java 9 |

```java
class Animal {
}

class Dog extends Animal {
}

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog();
        Class<?> c = dog.getClass();
        while (c != null) {
            System.out.println(c.getName());
            c = c.getSuperclass();
        }
    }
}
```

**Kết quả:**

```text
Dog
Animal
java.lang.Object
```

Đoạn code đi ngược cây kế thừa, và luôn kết thúc ở `java.lang.Object`, lớp duy nhất không có cha.

### 8.2. equals khi có kế thừa

Ở [bài 1, mục 9](./01-class-and-object.md) ta đã viết `equals()` cho một lớp. Khi có lớp con thì xuất hiện vấn đề: dùng `instanceof` hay `getClass()` để kiểm tra kiểu?

```java
class Point {
    final int x, y;

    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Point p && x == p.x && y == p.y;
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
        return o instanceof ColorPoint c && super.equals(c) && color.equals(c.color);
    }
}

public class Main {
    public static void main(String[] args) {
        Point p = new Point(1, 2);
        ColorPoint cp = new ColorPoint(1, 2, "red");
        System.out.println(p.equals(cp));
        System.out.println(cp.equals(p));
    }
}
```

**Kết quả:**

```text
true
false
```

`p` bằng `cp`, nhưng `cp` lại **không** bằng `p`. Điều này vi phạm tính **đối xứng** mà `equals` bắt buộc phải có, khiến `HashSet`, `List.contains()` hoạt động khó lường.

| Cách kiểm tra trong `equals` | Đặc điểm |
| :--- | :--- |
| `getClass() == o.getClass()` | Chỉ bằng nhau khi **cùng đúng một lớp**. Luôn đối xứng. |
| `o instanceof Point` | Lớp con vẫn có thể bằng lớp cha. Chỉ an toàn khi lớp con **không** thêm thuộc tính vào phép so sánh, hoặc khi lớp là `final`. |

Cách tránh gọn nhất: lớp nào cần so theo giá trị thì để `final` hoặc dùng `record`, đừng cho kế thừa.

---

## 9. Ép kiểu và instanceof

### 9.1. Kiểu của biến và kiểu của đối tượng

Trong `Animal a = new Dog("Rex");` có **hai kiểu** khác nhau:

- **Kiểu khai báo** (`Animal`): quyết định được **gọi những gì**, trình biên dịch kiểm tra.
- **Kiểu thật** (`Dog`): quyết định **chạy bản nào**, JVM xét lúc chạy.

![Biến kiểu Animal chỉ thấy phần Animal của đối tượng Dog, ép kiểu xuống Dog thì thấy đủ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-casting.png)

Hãy hình dung biến là **chiếc điều khiển từ xa**, đối tượng là chiếc TV. Điều khiển loại đơn giản chỉ có vài nút, nên dù TV có nhiều chức năng hơn thì ta cũng không bấm được. TV không hề bị mất chức năng, chỉ là điều khiển không có nút.

### 9.2. Upcasting: từ con lên cha

Gán đối tượng lớp con cho biến lớp cha **luôn an toàn** và tự động, vì chó chắc chắn là động vật:

```java
Animal a = new Dog("Rex");   // tự động, không cần viết (Animal)
a.eat();                     // được
a.bark();                    // lỗi biên dịch: Animal không có bark()
```

Nhờ upcasting, một phương thức `feed(Animal a)` nhận được mọi loại động vật, và một `List<Animal>` chứa được cả chó lẫn mèo.

### 9.3. Downcasting: từ cha xuống con

Chiều ngược lại phải **ghi rõ**, vì không phải động vật nào cũng là chó. Trình biên dịch tin lời bạn, còn JVM kiểm tra lại lúc chạy:

```java
class Animal {
}

class Dog extends Animal {
    void bark() {
        System.out.println("Woof!");
    }
}

class Cat extends Animal {
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        Dog d = (Dog) a;        // đúng, đối tượng thật là Dog
        d.bark();

        Animal b = new Cat();
        Dog e = (Dog) b;        // biên dịch được, nhưng lỗi khi chạy
        e.bark();
    }
}
```

**Kết quả:**

```text
Woof!
Exception in thread "main" java.lang.ClassCastException: class Cat cannot be cast to class Dog (Cat and Dog are in unnamed module of loader 'app')
	at Main.main(Main.java:20)
```

> [!NOTE]
> Ép kiểu với đối tượng **không tạo đối tượng mới và không biến đổi đối tượng**. `a` và `d` cùng trỏ tới một đối tượng, chỉ khác kiểu của biến. Điều này khác với ép kiểu số như `(int) 3.9`, vốn tạo ra một giá trị mới.

### 9.4. Kiểm tra bằng instanceof

Từ **Java 16**, `instanceof` cho đặt tên biến ngay tại chỗ, vừa kiểm tra vừa ép kiểu:

```java
class Animal {
}

class Dog extends Animal {
    void bark() {
        System.out.println("Woof!");
    }
}

class Cat extends Animal {
    void meow() {
        System.out.println("Meow!");
    }
}

public class Main {
    static void talk(Animal a) {
        // Cách cũ
        if (a instanceof Dog) {
            Dog d = (Dog) a;
            d.bark();
        }
        // Cách mới, từ Java 16
        if (a instanceof Cat c) {
            c.meow();
        }
    }

    public static void main(String[] args) {
        talk(new Dog());
        talk(new Cat());

        Animal dog = new Dog();
        System.out.println(dog instanceof Dog);
        System.out.println(dog instanceof Animal);
        System.out.println(dog instanceof Object);

        Animal none = null;
        System.out.println(none instanceof Animal);
    }
}
```

**Kết quả:**

```text
Woof!
Meow!
true
true
true
false
```

- Đối tượng `Dog` là `instanceof` của `Dog` và **mọi lớp tổ tiên**.
- `null instanceof` bất kỳ thứ gì đều là `false`, nên không cần kiểm tra `null` riêng.

> [!WARNING]
> Nếu thấy mình viết một chuỗi dài `if (a instanceof Dog) ... else if (a instanceof Cat) ...`, thường là dấu hiệu nên dùng **ghi đè**: cho lớp cha một phương thức `makeSound()` và để mỗi lớp con tự làm. Khi thêm `Bird` thì không phải sửa lại chuỗi `if`.

---

## 10. Chặn và giới hạn kế thừa: final, sealed

*Phần nâng cao, lần đầu học có thể bỏ qua.*

![Lớp thường cho mọi lớp kế thừa, lớp sealed chỉ cho các lớp có tên trong permits, lớp final không cho ai](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-final-sealed.png)

### 10.1. Từ khóa final

| Đặt `final` ở | Ý nghĩa | Ví dụ có sẵn |
| :--- | :--- | :--- |
| **Lớp** | Không ai kế thừa được | `String`, `Integer`, mọi `record` |
| **Phương thức** | Lớp con không ghi đè được | `Object.getClass()` |
| **Biến, thuộc tính** | Chỉ gán một lần | `private final String name` |

```java
class Account {
    private long balance = 1000;

    final boolean checkPin(String pin) {
        return "1234".equals(pin);
    }
}

class HackedAccount extends Account {
    @Override
    boolean checkPin(String pin) {
        return true;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new HackedAccount().checkPin("0000"));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:11: error: checkPin(String) in HackedAccount cannot override checkPin(String) in Account
    boolean checkPin(String pin) {
            ^
  overridden method is final
```

**Vì sao `String` là `final`?** Nếu kế thừa được, ai đó có thể viết lớp con làm `length()` hay `equals()` trả về kết quả sai, phá hỏng bảo mật, String Pool và tính bất biến mà cả hệ thống đang dựa vào.

### 10.2. Lớp sealed (Java 17)

`final` thì cấm tất cả, không `final` thì cho tất cả. **`sealed`** nằm giữa: chỉ cho phép **một danh sách lớp con cụ thể**.

```java
sealed class Payment permits CashPayment, CardPayment {
}

final class CashPayment extends Payment {
}

non-sealed class CardPayment extends Payment {
}

class CryptoPayment extends Payment {
}

public class Main {
    public static void main(String[] args) {
        System.out.println("OK");
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:10: error: class is not allowed to extend sealed class: Payment (as it is not listed in its 'permits' clause)
class CryptoPayment extends Payment {
^
```

`CryptoPayment` không có trong danh sách `permits` nên bị từ chối. Mỗi lớp con được phép phải chọn một trong ba:

| Từ khóa ở lớp con | Ý nghĩa |
| :--- | :--- |
| `final` | Dừng tại đây, không ai kế thừa tiếp |
| `sealed` | Cho kế thừa tiếp, nhưng cũng theo danh sách |
| `non-sealed` | Mở lại, ai kế thừa cũng được |

Dùng `sealed` khi biết chắc **toàn bộ** các loại có thể có, ví dụ trạng thái đơn hàng hay phương thức thanh toán. Từ Java 21, `switch` trên kiểu `sealed` được trình biên dịch kiểm tra đủ trường hợp, thiếu một loại là báo lỗi.

---

## 11. Khi nào không nên dùng kế thừa?

### 11.1. Kế thừa tạo ra sự phụ thuộc rất chặt

Lớp con phụ thuộc cả vào **cách làm bên trong** của lớp cha, không chỉ vào những gì lớp cha công bố. Ví dụ kinh điển từ sách *Effective Java*: muốn một `HashSet` biết đếm **đã thêm bao nhiêu lần**.

```java
import java.util.Collection;
import java.util.HashSet;
import java.util.List;

class CountingSet<E> extends HashSet<E> {
    private int addCount = 0;

    @Override
    public boolean add(E e) {
        addCount++;
        return super.add(e);
    }

    @Override
    public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);
    }

    int getAddCount() {
        return addCount;
    }
}

public class Main {
    public static void main(String[] args) {
        CountingSet<String> set = new CountingSet<>();
        set.addAll(List.of("A", "B", "C"));
        System.out.println(set.getAddCount());
    }
}
```

**Kết quả:**

```text
6
```

Thêm 3 phần tử mà đếm ra **6**. Lý do: bên trong, `HashSet.addAll()` lại gọi `add()` cho từng phần tử, mà `add()` đã bị ghi đè nên đếm thêm lần nữa. Code của ta trông hoàn toàn đúng, chỉ sai vì **không biết lớp cha làm gì bên trong**. Tệ hơn, nếu phiên bản Java sau đổi cách cài đặt thì kết quả lại khác.

### 11.2. Composition: có một thay vì là một

**Composition** là giữ đối tượng kia làm **thuộc tính** và nhờ nó làm việc. Ta chỉ dùng những gì nó công bố, không phụ thuộc cách nó làm bên trong:

```java
import java.util.Collection;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class CountingSet<E> {
    private final Set<E> set = new HashSet<>();   // HAS-A
    private int addCount = 0;

    boolean add(E e) {
        addCount++;
        return set.add(e);
    }

    boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return set.addAll(c);
    }

    int getAddCount() {
        return addCount;
    }

    int size() {
        return set.size();
    }
}

public class Main {
    public static void main(String[] args) {
        CountingSet<String> counting = new CountingSet<>();
        counting.addAll(List.of("A", "B", "C"));
        System.out.println(counting.getAddCount());
        System.out.println(counting.size());
    }
}
```

**Kết quả:**

```text
3
3
```

![Kế thừa làm addAll của HashSet gọi ngược về add đã ghi đè, composition thì không](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-composition.png)

| | Kế thừa (IS-A) | Composition (HAS-A) |
| :--- | :--- | :--- |
| Cách viết | `extends` | Thuộc tính |
| Mức phụ thuộc | Chặt, vào cả chi tiết bên trong | Lỏng, chỉ vào phương thức công khai |
| Lộ ra bên ngoài | **Mọi** phương thức `public` của cha | Chỉ những gì mình chọn |
| Thay đổi lúc chạy | Không, cố định khi viết code | Được, gán đối tượng khác |
| Số lượng | Một lớp cha | Bao nhiêu thành phần cũng được |

> [!IMPORTANT]
> Nguyên tắc nổi tiếng: **"ưu tiên composition hơn kế thừa"** (favor composition over inheritance). Không có nghĩa là cấm kế thừa, mà là: chỉ dùng kế thừa khi **thật sự có quan hệ "là một"**, đừng dùng chỉ để **đỡ phải viết lại code**.

### 11.3. Nguyên tắc thay thế Liskov

Một bài kiểm tra chắc chắn hơn câu "là một": **ở mọi nơi dùng lớp cha, thay bằng lớp con thì chương trình vẫn phải đúng**. Đây là chữ **L** trong SOLID.

Hình vuông **là một** hình chữ nhật, đúng trong toán học. Nhưng trong code:

```java
class Rectangle {
    protected int width, height;

    void setWidth(int w) {
        width = w;
    }

    void setHeight(int h) {
        height = h;
    }

    int area() {
        return width * height;
    }
}

class Square extends Rectangle {
    @Override
    void setWidth(int w) {
        width = height = w;
    }

    @Override
    void setHeight(int h) {
        width = height = h;
    }
}

public class Main {
    static void resize(Rectangle r) {
        r.setWidth(5);
        r.setHeight(4);
        System.out.println("Expected 20, got " + r.area());
    }

    public static void main(String[] args) {
        resize(new Rectangle());
        resize(new Square());
    }
}
```

**Kết quả:**

```text
Expected 20, got 20
Expected 20, got 16
```

`resize()` viết đúng cho mọi hình chữ nhật, nhưng đưa hình vuông vào thì sai. `Rectangle` ngầm hứa "đổi chiều rộng không ảnh hưởng chiều cao", và `Square` đã phá lời hứa đó. Cách sửa: cho cả hai cùng `implements` một interface `Shape` có `area()`, không kế thừa lẫn nhau, hoặc làm chúng **bất biến** (không có setter).

> [!NOTE]
> Ngay cả thư viện Java cũng từng mắc lỗi này: `java.util.Stack extends Vector`. Ngăn xếp chỉ nên thêm và lấy ở đỉnh, nhưng vì kế thừa `Vector` nên ai cũng gọi được `stack.add(0, x)` để chèn vào đáy. Tài liệu Java hiện khuyên dùng `Deque` thay cho `Stack`.

### 11.4. Bốn câu hỏi trước khi viết extends

1. Câu "**lớp con là một lớp cha**" có đúng **mãi mãi** không, hay chỉ đúng lúc này? (`Student extends Person` ổn, nhưng một người vừa là sinh viên vừa là nhân viên thì sao?)
2. Lớp con có cần **mọi** phương thức công khai của lớp cha không? Có phương thức nào phải ghi đè chỉ để ném lỗi "không hỗ trợ" không?
3. Thay lớp cha bằng lớp con ở mọi nơi có còn đúng không?
4. Lớp cha có được **thiết kế để kế thừa** không, hay là lớp của thư viện mà ta không kiểm soát?

Một câu trả lời "không" là đủ để cân nhắc composition.

---

## 12. Ví dụ tổng hợp: tính lương nhân viên

**Yêu cầu:** công ty có ba loại nhân viên.

- **Toàn thời gian:** lương cố định mỗi tháng.
- **Bán thời gian:** lương theo giờ, làm quá 80 giờ thì phần vượt được tính gấp rưỡi.
- **Quản lý:** là nhân viên toàn thời gian, có thêm phụ cấp 500 cho mỗi người trong nhóm.

Mọi nhân viên đều có mã, tên, và in được phiếu lương. Phiếu lương có định dạng chung, không loại nào được đổi.

```mermaid
classDiagram
    class Employee {
        -int id
        -String name
        #Employee(int id, String name)
        +getName() String
        #getTitle() String
        +calculateSalary() long
        +printPayslip() void
    }
    class FullTimeEmployee {
        -long monthlySalary
        #getTitle() String
        +calculateSalary() long
    }
    class PartTimeEmployee {
        -int REGULAR_HOURS$
        -long hourlyRate
        -int hours
        #getTitle() String
        +calculateSalary() long
    }
    class Manager {
        -long BONUS_PER_MEMBER$
        -int teamSize
        #getTitle() String
        +calculateSalary() long
    }
    Employee <|-- FullTimeEmployee
    Employee <|-- PartTimeEmployee
    FullTimeEmployee <|-- Manager
```

Mũi tên tam giác rỗng chỉ từ lớp con **lên** lớp cha. Dấu `#` là `protected`.

```java
import java.util.List;

class Employee {
    private final int id;
    private final String name;

    protected Employee(int id, String name) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name is required");
        }
        this.id = id;
        this.name = name;
    }

    public String getName() {
        return name;
    }

    protected String getTitle() {
        return "Employee";
    }

    public long calculateSalary() {
        return 0;
    }

    // final: định dạng phiếu lương giống nhau cho mọi loại nhân viên
    public final void printPayslip() {
        System.out.printf("#%d %-6s %-10s %6d%n", id, name, getTitle(), calculateSalary());
    }
}

class FullTimeEmployee extends Employee {
    private final long monthlySalary;

    FullTimeEmployee(int id, String name, long monthlySalary) {
        super(id, name);
        this.monthlySalary = monthlySalary;
    }

    @Override
    protected String getTitle() {
        return "Full-time";
    }

    @Override
    public long calculateSalary() {
        return monthlySalary;
    }
}

class PartTimeEmployee extends Employee {
    private static final int REGULAR_HOURS = 80;

    private final long hourlyRate;
    private final int hours;

    PartTimeEmployee(int id, String name, long hourlyRate, int hours) {
        super(id, name);
        this.hourlyRate = hourlyRate;
        this.hours = hours;
    }

    @Override
    protected String getTitle() {
        return "Part-time";
    }

    @Override
    public long calculateSalary() {
        int regular = Math.min(hours, REGULAR_HOURS);
        int overtime = Math.max(hours - REGULAR_HOURS, 0);
        return regular * hourlyRate + overtime * hourlyRate * 3 / 2;
    }
}

class Manager extends FullTimeEmployee {
    private static final long BONUS_PER_MEMBER = 500;

    private final int teamSize;

    Manager(int id, String name, long monthlySalary, int teamSize) {
        super(id, name, monthlySalary);
        this.teamSize = teamSize;
    }

    @Override
    protected String getTitle() {
        return "Manager";
    }

    @Override
    public long calculateSalary() {
        return super.calculateSalary() + teamSize * BONUS_PER_MEMBER;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> employees = List.of(
                new FullTimeEmployee(1, "An", 12000),
                new PartTimeEmployee(2, "Binh", 100, 90),
                new Manager(3, "Cuong", 20000, 4));

        long total = 0;
        for (Employee e : employees) {
            e.printPayslip();
            total += e.calculateSalary();
        }
        System.out.printf("Total: %d%n", total);
    }
}
```

**Kết quả:**

```text
#1 An     Full-time   12000
#2 Binh   Part-time    9500
#3 Cuong  Manager     22000
Total: 43500
```

![Lương của An 12.000, Bình 9.500, Cường 22.000 được tính theo ba cách, phiếu lương in chung một kiểu, tổng 43.500](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/03-payroll.png)

**Các kỹ thuật được dùng:**

| Kỹ thuật | Ở đâu | Mục |
| :--- | :--- | :---: |
| Đưa phần chung lên lớp cha | `id`, `name`, `printPayslip()` ở `Employee` | 2 |
| Thuộc tính `private`, constructor `protected` | `Employee` | 3 |
| Gọi `super(...)` | Mọi lớp con | 4 |
| Ghi đè, có `@Override` | `calculateSalary()`, `getTitle()` | 5 |
| Làm thêm trên bản của cha | `super.calculateSalary() + ...` ở `Manager` | 5.3 |
| Kế thừa nhiều cấp | `Manager`, `FullTimeEmployee`, `Employee` | 7 |
| Upcasting | `List<Employee>` chứa cả ba loại | 9 |
| Chặn ghi đè | `final printPayslip()` | 10 |

- **Kiểm tra bằng tay:** Bình làm 90 giờ, 80 giờ đầu là 8.000, 10 giờ vượt là 10 x 100 x 1,5 = 1.500, tổng 9.500. Cường được 20.000 + 4 x 500 = 22.000.
- `printPayslip()` viết ở lớp cha, không biết gì về các lớp con, nhưng vẫn gọi đúng `calculateSalary()` của từng loại. Lớp cha giữ **khung**, lớp con điền **chi tiết**, đây là mẫu thiết kế **Template Method**.
- Thêm loại nhân viên mới (thực tập sinh) chỉ cần viết **một lớp mới**, vòng lặp trong `main` không phải sửa.

> [!NOTE]
> `Employee.calculateSalary()` trả về `0` là một điểm chưa đẹp: lỡ quên ghi đè thì nhân viên nhận lương 0 mà không ai hay. Cách đúng là khai báo `Employee` là **`abstract class`** và `calculateSalary()` là **phương thức trừu tượng**, khi đó quên ghi đè sẽ báo lỗi biên dịch. Xem [bài 7 về tính trừu tượng](./07-abstract-class.md).

---

## 13. Lợi ích và cái giá của kế thừa

| Lợi ích | Ý nghĩa |
| :--- | :--- |
| **Tái sử dụng code** | Phần chung viết một lần ở lớp cha |
| **Dễ mở rộng** | Thêm loại mới bằng cách thêm lớp con |
| **Nền tảng của đa hình** | Dùng chung một kiểu cha cho nhiều loại đối tượng |
| **Tổ chức rõ ràng** | Cây lớp phản ánh cách phân loại ngoài đời |

| Cái giá | Ý nghĩa |
| :--- | :--- |
| **Phụ thuộc chặt** | Sửa lớp cha có thể làm hỏng mọi lớp con |
| **Đóng gói yếu đi** | Lớp con có thể phụ thuộc chi tiết bên trong của cha |
| **Cứng nhắc** | Chỉ có một lớp cha, không đổi được lúc chạy |
| **Khó đọc khi sâu** | Phải đọc cả chuỗi lớp mới hiểu một lớp |

---

## 14. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Lớp cha chỉ có constructor có tham số, lớp con quên gọi `super(...)` | Lỗi biên dịch, phải gọi `super(...)` với đủ tham số |
| 2 | Đặt `super(...)` sau câu lệnh khác | Lỗi biên dịch ở các bản trước Java 25 |
| 3 | Truy cập thẳng thuộc tính `private` của cha | Lỗi biên dịch, dùng getter hoặc phương thức `protected` |
| 4 | Không viết `@Override` | Gõ sai tên thành phương thức mới, chạy sai mà không báo |
| 5 | Ghi đè với mức truy cập hẹp hơn | Lỗi biên dịch, chỉ được giữ nguyên hoặc mở rộng |
| 6 | Viết `describe()` thay vì `super.describe()` khi ghi đè | Tự gọi chính nó, `StackOverflowError` |
| 7 | Khai báo thuộc tính trùng tên với lớp cha | Có hai bản, đọc ra giá trị tùy kiểu của biến |
| 8 | Tưởng phương thức `static` ghi đè được | Chỉ bị che khuất, chọn theo kiểu khai báo |
| 9 | Gọi phương thức có thể bị ghi đè trong constructor | Chạy khi lớp con chưa khởi tạo, thuộc tính là `null` hoặc 0 |
| 10 | Ép kiểu xuống mà không kiểm tra | `ClassCastException`, dùng `instanceof` trước |
| 11 | Ghi đè `equals` mà quên `hashCode` | `HashSet`, `HashMap` hoạt động sai |
| 12 | Kế thừa chỉ để dùng lại code (`Car extends Engine`) | Sai quan hệ, lộ phương thức thừa, dùng composition |
| 13 | Kế thừa lớp thư viện không thiết kế cho việc đó | Sai kết quả vì chi tiết bên trong, như `CountingSet` |
| 14 | Cây kế thừa quá sâu | Khó hiểu, khó sửa, nên dừng ở 2 đến 3 tầng |

---

## 15. Tóm tắt nhanh

> [!NOTE]
> - Kế thừa là lớp con **dùng lại, thêm mới, ghi đè** thành viên của lớp cha, dùng từ khóa **`extends`**. Chỉ dùng khi đúng quan hệ **"là một"**.
> - Mỗi lớp chỉ `extends` **một** lớp, không ghi thì là `Object`. Muốn nhiều thì dùng interface.
> - Thuộc tính `private` của cha **vẫn nằm trong** đối tượng con, chỉ là không truy cập trực tiếp được. **Constructor không được kế thừa**.
> - Constructor của cha **chạy trước**. Không viết `super(...)` thì trình biên dịch tự chèn `super()`.
> - Thứ tự khởi tạo: static cha, static con, rồi thuộc tính và constructor của cha, rồi thuộc tính và constructor của con.
> - **Ghi đè** cần cùng tên, cùng tham số, không thu hẹp mức truy cập. Luôn viết **`@Override`**.
> - **Phương thức** chọn theo **đối tượng thật** lúc chạy. **Thuộc tính, `static`, bản nạp chồng** chọn theo **kiểu khai báo** lúc biên dịch.
> - Upcasting tự động và an toàn. Downcasting phải kiểm tra bằng **`instanceof`**.
> - **`final`** cấm kế thừa hoặc ghi đè. **`sealed`** chỉ cho một danh sách lớp con.
> - **Ưu tiên composition hơn kế thừa**, và kiểm tra bằng nguyên tắc Liskov: thay cha bằng con thì chương trình vẫn đúng.

---

## 16. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 16.1. Dễ: Đoán kết quả: ai lên tiếng trước?

Viết ra bốn dòng theo đúng thứ tự.

```java
class Animal {
    String name = "animal";

    Animal() {
        System.out.println("Animal is born");
    }

    void speak() {
        System.out.println(name + " makes a sound");
    }
}

class Dog extends Animal {
    String name = "dog";

    Dog() {
        System.out.println("Dog is born");
    }

    @Override
    void speak() {
        super.speak();
        System.out.println(name + " says Woof");
    }
}

public class Main {
    public static void main(String[] args) {
        new Dog().speak();
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Constructor của cha luôn chạy trước. Lớp `Dog` khai báo lại một thuộc tính `name` nữa, nên mỗi đối tượng `Dog` có **hai** biến `name`. Phương thức viết trong lớp nào thì nhìn thấy `name` của lớp đó.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
Animal is born
Dog is born
animal makes a sound
dog says Woof
```

`super.speak()` chạy code viết trong `Animal`, và ở đó chữ `name` là `name` của `Animal`. Đây là hiện tượng **che khuất thuộc tính** ([mục 6.1](#61-thuộc-tính-không-bị-ghi-đè)). Bài học: đừng khai báo lại thuộc tính trùng tên với lớp cha, hãy để một biến `name` ở cha và truyền giá trị qua `super(name)`.

</details>

### 16.2. Vừa: Sản phẩm và sản phẩm điện tử

Cửa hàng bán hàng thường và hàng điện tử. Hàng điện tử có thêm số tháng bảo hành và phải cộng thuế 10%. Viết lớp `Product` (tên, giá) và `ElectronicProduct` kế thừa nó, dùng lại tối đa code của cha.

**Kết quả cần in ra** cho một cuốn sổ giá 20 và một tai nghe giá 300 bảo hành 12 tháng:

```text
Notebook: 20
Headphones: 330, warranty 12 months
```

<details>
<summary><b>Gợi ý</b></summary>

Constructor của con gọi `super(name, price)`. `finalPrice()` của con lấy `super.finalPrice()` rồi cộng 10%. `toString()` của con cũng nên bắt đầu bằng `super.toString()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Product {
    private final String name;
    private final long price;

    Product(String name, long price) {
        this.name = name;
        this.price = price;
    }

    long finalPrice() {
        return price;
    }

    @Override
    public String toString() {
        return name + ": " + finalPrice();
    }
}

class ElectronicProduct extends Product {
    private final int warrantyMonths;

    ElectronicProduct(String name, long price, int warrantyMonths) {
        super(name, price);
        this.warrantyMonths = warrantyMonths;
    }

    @Override
    long finalPrice() {
        return super.finalPrice() * 110 / 100;
    }

    @Override
    public String toString() {
        return super.toString() + ", warranty " + warrantyMonths + " months";
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Product("Notebook", 20));
        System.out.println(new ElectronicProduct("Headphones", 300, 12));
    }
}
```

Để ý dòng thứ hai in giá 330. `toString()` nằm ở `Product`, nhưng khi nó gọi `finalPrice()` thì bản của `ElectronicProduct` được chạy. Lớp cha viết khung, lớp con thay một chi tiết.

</details>

### 16.3. Khó: Có nên kế thừa không?

Một bạn viết `class Stack extends ArrayList<String>` để làm ngăn xếp: thêm `push` và `pop`, xong rất nhanh. Hãy:

1. Viết một dòng code cho thấy ngăn xếp này bị phá luật "vào sau, ra trước".
2. Viết lại bằng **composition** để không phá được nữa.

**Kết quả cần in ra** của bản viết lại, khi đẩy `a`, `b`, `c` rồi lấy hai lần:

```text
c b, left 1
```

<details>
<summary><b>Gợi ý</b></summary>

Kế thừa thì nhận **hết** phương thức của cha, kể cả `add(0, x)`, `remove(0)`, `clear()`. Composition: giữ một `ArrayList` làm thuộc tính `private`, và chỉ mở ra những phương thức mình muốn.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Câu 1:** `stack.add(0, "x")` nhét phần tử xuống tận đáy, hoặc `stack.remove(0)` rút phần tử ở đáy lên. Cả hai đều biên dịch được, vì `Stack` "là một" `ArrayList`.

**Câu 2:**

```java
import java.util.ArrayList;
import java.util.List;

class TextStack {
    private final List<String> items = new ArrayList<>();

    void push(String item) {
        items.add(item);
    }

    String pop() {
        if (items.isEmpty()) {
            throw new IllegalStateException("Stack is empty");
        }
        return items.remove(items.size() - 1);
    }

    int size() {
        return items.size();
    }
}

public class Main {
    public static void main(String[] args) {
        TextStack stack = new TextStack();
        stack.push("a");
        stack.push("b");
        stack.push("c");
        System.out.println(stack.pop() + " " + stack.pop() + ", left " + stack.size());
    }
}
```

Hỏi "ngăn xếp **là một** danh sách, hay **có một** danh sách bên trong?". Câu trả lời là có một. Chính Java từng mắc lỗi này: lớp `java.util.Stack` kế thừa `Vector` nên cũng gọi được `add(0, x)`, và nay được khuyên đừng dùng.

</details>

---

## 17. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Khái niệm

<details>
<summary><b>Câu 1:</b> Tính kế thừa là gì? Dùng từ khóa nào trong Java?</summary>

Là cơ chế cho phép một lớp nhận lại thuộc tính và phương thức của một lớp có sẵn, rồi thêm mới hoặc ghi đè cho phù hợp. Trong Java dùng từ khóa `extends`.

</details>

<details>
<summary><b>Câu 2:</b> Phân biệt quan hệ IS-A và HAS-A.</summary>

IS-A nghĩa là "là một", ví dụ chó là một động vật, thể hiện bằng `extends`. HAS-A nghĩa là "có một", ví dụ xe hơi có một động cơ, thể hiện bằng cách đặt đối tượng này làm thuộc tính của đối tượng kia (composition).

</details>

<details>
<summary><b>Câu 3:</b> Lớp không ghi <code>extends</code> thì kế thừa lớp nào?</summary>

Ngầm kế thừa `java.lang.Object`. Vì vậy mọi đối tượng đều có `toString()`, `equals()`, `hashCode()`, `getClass()`.

</details>

<details>
<summary><b>Câu 4:</b> Lớp con nhận được những gì từ lớp cha? Cái gì không được kế thừa?</summary>

Dùng được các thành viên `public`, `protected`, và `default` nếu cùng package. Thành viên `private` không truy cập trực tiếp được. Constructor không được kế thừa, chỉ gọi được qua `super(...)`.

</details>

<details>
<summary><b>Câu 5:</b> Đối tượng lớp con có chứa thuộc tính <code>private</code> của lớp cha không?</summary>

Có. Thuộc tính vẫn nằm trong đối tượng trên heap, chỉ là code của lớp con không truy cập trực tiếp được, phải qua phương thức của lớp cha.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao Java không cho một lớp kế thừa nhiều lớp?</summary>

Để tránh bài toán hình thoi: nếu hai lớp cha cùng có một phương thức với cách làm khác nhau thì không biết lớp con dùng bản nào, và thuộc tính của lớp ông có một hay hai bản. Java thay bằng việc cho `implements` nhiều interface.

</details>

<details>
<summary><b>Câu 7:</b> Hai interface có phương thức <code>default</code> trùng nhau, một lớp <code>implements</code> cả hai thì sao?</summary>

Lỗi biên dịch, trừ khi lớp tự ghi đè phương thức đó. Trong bản ghi đè có thể gọi bản của từng interface bằng `TênInterface.super.phươngThức()`.

</details>

### Constructor và super

<details>
<summary><b>Câu 8:</b> Khi tạo đối tượng lớp con, constructor nào chạy trước?</summary>

Thân constructor của lớp cha chạy trước, rồi mới tới lớp con. Phần dữ liệu của cha phải được khởi tạo xong thì con mới dùng được.

</details>

<details>
<summary><b>Câu 9:</b> Không viết <code>super()</code> thì constructor của lớp cha có chạy không?</summary>

Có. Nếu constructor không bắt đầu bằng `super(...)` hoặc `this(...)`, trình biên dịch tự chèn `super()` không tham số vào đầu.

</details>

<details>
<summary><b>Câu 10:</b> Lớp cha chỉ có constructor <code>Animal(String name)</code>. Lớp con viết <code>Dog() { }</code> thì sao?</summary>

Lỗi biên dịch, vì `super()` được chèn tự động không tìm thấy constructor không tham số ở `Animal`. Phải gọi rõ, ví dụ `Dog() { super("Unknown"); }`.

</details>

<details>
<summary><b>Câu 11:</b> Nêu thứ tự khởi tạo đầy đủ khi tạo đối tượng lớp con lần đầu tiên.</summary>

Khối và thuộc tính `static` của cha, rồi của con (chỉ một lần). Sau đó thuộc tính và khối khởi tạo của cha, constructor của cha. Cuối cùng thuộc tính và khối khởi tạo của con, constructor của con.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao không nên gọi phương thức có thể bị ghi đè trong constructor?</summary>

Constructor của cha chạy trước khi thuộc tính của con được khởi tạo. Nếu nó gọi một phương thức bị lớp con ghi đè, bản của lớp con sẽ chạy trên đối tượng chưa khởi tạo xong và thấy thuộc tính là `null` hoặc 0.

</details>

<details>
<summary><b>Câu 13:</b> Từ khóa <code>super</code> có những cách dùng nào?</summary>

`super(...)` gọi constructor của lớp cha, `super.method()` gọi phiên bản của lớp cha khi lớp con đã ghi đè, `super.field` truy cập thuộc tính của lớp cha khi lớp con khai báo trùng tên.

</details>

### Ghi đè và che khuất

<details>
<summary><b>Câu 14:</b> Phân biệt override và overload.</summary>

Override là lớp con viết lại phương thức của lớp cha với cùng tên, cùng tham số, bản nào chạy được chọn lúc chạy theo đối tượng thật. Overload là nhiều phương thức cùng tên nhưng khác tham số, bản nào chạy được chọn lúc biên dịch theo kiểu khai báo của tham số.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao nên luôn viết <code>@Override</code>?</summary>

Để trình biên dịch kiểm tra có đúng là đang ghi đè không. Nếu gõ sai tên hoặc sai tham số thì báo lỗi ngay, thay vì âm thầm tạo ra một phương thức mới không bao giờ được gọi.

</details>

<details>
<summary><b>Câu 16:</b> Phương thức ở lớp cha là <code>protected</code>. Lớp con ghi đè thành <code>public</code> được không? Thành <code>private</code> thì sao?</summary>

Thành `public` được, vì mở rộng mức truy cập. Thành `private` thì lỗi biên dịch, vì không được thu hẹp: nơi dùng lớp cha phải dùng được lớp con.

</details>

<details>
<summary><b>Câu 17:</b> Covariant return type là gì?</summary>

Khi ghi đè, kiểu trả về được phép là lớp con của kiểu trả về ban đầu. Ví dụ `Animal reproduce()` ở cha, `Dog reproduce()` ở con. Nhờ vậy nơi gọi không phải ép kiểu.

</details>

<details>
<summary><b>Câu 18:</b> Có ghi đè được phương thức <code>static</code>, <code>private</code>, <code>final</code> không?</summary>

Không. `static` chỉ bị che khuất (method hiding), chọn theo kiểu khai báo. `private` thì lớp con không thấy nên khai báo trùng tên là một phương thức mới. `final` thì báo lỗi biên dịch.

</details>

<details>
<summary><b>Câu 19:</b> <code>Animal a = new Dog();</code> cả hai lớp đều có thuộc tính <code>type</code> và phương thức ghi đè <code>getType()</code>. <code>a.type</code> và <code>a.getType()</code> lấy của lớp nào?</summary>

`a.type` lấy của `Animal` vì thuộc tính chọn theo kiểu khai báo của biến. `a.getType()` chạy bản của `Dog` vì phương thức chọn theo đối tượng thật.

</details>

<details>
<summary><b>Câu 20:</b> Viết <code>return describe() + "..."</code> trong phương thức <code>describe()</code> đang ghi đè thì chuyện gì xảy ra?</summary>

Phương thức tự gọi chính nó vô hạn và dẫn tới `StackOverflowError`. Phải viết `super.describe()` để gọi bản của lớp cha.

</details>

### Ép kiểu, final, sealed

<details>
<summary><b>Câu 21:</b> Upcasting và downcasting khác nhau thế nào?</summary>

Upcasting là gán đối tượng lớp con cho biến lớp cha, tự động và luôn an toàn. Downcasting là ép từ kiểu cha về kiểu con, phải ghi rõ và có thể ném `ClassCastException` nếu đối tượng thật không phải kiểu đó.

</details>

<details>
<summary><b>Câu 22:</b> <code>Animal a = new Dog();</code> Vì sao <code>a.bark()</code> báo lỗi dù đối tượng thật là <code>Dog</code>?</summary>

Vì trình biên dịch chỉ xét kiểu khai báo của biến. `Animal` không có `bark()` nên không cho gọi. Muốn gọi phải ép kiểu về `Dog` sau khi kiểm tra bằng `instanceof`.

</details>

<details>
<summary><b>Câu 23:</b> Từ khóa <code>final</code> đặt ở lớp, phương thức, biến có ý nghĩa gì?</summary>

Ở lớp là không cho kế thừa, ở phương thức là không cho ghi đè, ở biến là chỉ được gán một lần.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao lớp <code>String</code> là <code>final</code>?</summary>

Để không ai tạo được lớp con thay đổi hành vi của chuỗi. Nhờ vậy tính bất biến được bảo đảm, String Pool dùng chung an toàn, và các chỗ cần bảo mật (đường dẫn, tên lớp, mật khẩu kết nối) không bị đánh lừa.

</details>

<details>
<summary><b>Câu 25:</b> Lớp <code>sealed</code> dùng để làm gì? Lớp con của nó phải khai báo thế nào?</summary>

Giới hạn chỉ những lớp trong danh sách `permits` mới được kế thừa. Mỗi lớp con phải khai báo là `final`, `sealed` hoặc `non-sealed`. Có chính thức từ Java 17.

</details>

### Thiết kế

<details>
<summary><b>Câu 26:</b> Vì sao nói "ưu tiên composition hơn kế thừa"?</summary>

Kế thừa làm lớp con phụ thuộc cả vào cách làm bên trong của lớp cha và lộ ra mọi phương thức công khai của cha. Composition chỉ dùng phương thức công khai của đối tượng thành phần nên phụ thuộc lỏng hơn, chọn được thứ muốn lộ ra, và đổi được lúc chạy.

</details>

<details>
<summary><b>Câu 27:</b> Lớp <code>CountingSet extends HashSet</code> đếm số lần thêm, gọi <code>addAll</code> với 3 phần tử lại ra 6. Vì sao?</summary>

`addAll()` đã ghi đè cộng 3, rồi gọi `super.addAll()`. Bên trong, bản của lớp cha gọi `add()` cho từng phần tử, mà `add()` cũng đã bị ghi đè nên cộng thêm 3. Sửa bằng composition: giữ một `HashSet` làm thuộc tính.

</details>

<details>
<summary><b>Câu 28:</b> Nguyên tắc thay thế Liskov là gì? Cho ví dụ vi phạm.</summary>

Ở mọi nơi dùng lớp cha, thay bằng lớp con thì chương trình vẫn phải đúng. Ví dụ vi phạm: `Square extends Rectangle` có setter, đặt chiều rộng 5 và chiều cao 4 nhưng diện tích ra 16 thay vì 20.

</details>

<details>
<summary><b>Câu 29:</b> Thấy một chuỗi dài <code>if (x instanceof A) ... else if (x instanceof B) ...</code>, nên cải tiến thế nào?</summary>

Đưa hành vi đó thành một phương thức ở lớp cha và để từng lớp con ghi đè. Khi thêm loại mới chỉ cần thêm lớp con, không phải sửa chuỗi `if` ở nhiều nơi.

</details>

<details>
<summary><b>Câu 30:</b> Nêu ưu điểm và nhược điểm của kế thừa.</summary>

Ưu điểm: tái sử dụng code, dễ thêm loại mới, là nền tảng của đa hình. Nhược điểm: lớp con phụ thuộc chặt vào lớp cha, đóng gói yếu đi, chỉ có một lớp cha, và cây kế thừa sâu thì khó đọc, khó sửa.

</details>

---

| [« Bài 2: Tính đóng gói](./02-encapsulation.md) | [Về đầu trang](#bài-3-tính-kế-thừa-inheritance) | [Bài 4: Ghi đè phương thức »](./04-method-overriding.md) |
| :--- | :---: | ---: |
