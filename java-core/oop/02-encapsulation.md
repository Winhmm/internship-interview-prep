# Bài 2: Tính đóng gói (Encapsulation)

> **Java Core · OOP · Bài 2/15**
>
> Đóng gói là tính chất nền tảng nhất trong bốn tính chất của OOP (đóng gói, kế thừa, đa hình, trừu tượng). Đây cũng là chủ đề gần như luôn xuất hiện trong phỏng vấn Java, từ câu hỏi cơ bản về `private`, getter, setter đến các câu nâng cao về sao chép phòng vệ và lớp bất biến. Bài tiếp theo: [Inheritance](./03-inheritance.md).

**Sau bài này bạn sẽ nắm được:**

- [x] Đóng gói là gì, trạng thái và bất biến của lớp
- [x] Bốn mức access modifier, đặc biệt là `protected` khi khác package
- [x] Viết getter, setter, phương thức nghiệp vụ đúng cách
- [x] Bảo vệ thuộc tính kiểu tham chiếu bằng sao chép phòng vệ
- [x] Thiết kế lớp bất biến và dùng `record`
- [x] Giới hạn của `private` (Reflection) và phân biệt đóng gói với trừu tượng
- [x] Ví dụ tổng hợp giỏ hàng và checklist thiết kế một lớp đóng gói tốt

**Bản đồ bài học:**

```mermaid
mindmap
  root((Encapsulation))
    Khái niệm
      Gom dữ liệu và hành vi
      Giấu dữ liệu
      Bất biến của lớp
    Access modifier
      private
      default
      protected
      public
    Cửa giao tiếp
      Getter
      Setter có kiểm tra
      Phương thức nghiệp vụ
      Tell, Don't Ask
    Dữ liệu tham chiếu
      Bản chỉ đọc
      Sao chép phòng vệ
      Nông và sâu
    Mức cao hơn
      Lớp bất biến, record
      Package, module
      Reflection
```

> [!NOTE]
> **Kiến thức cần có trước:** [Class và Object](./01-class-and-object.md).
>
> **Cách chạy thử code:** hầu hết ví dụ đều có `public class Main`, mỗi ví dụ nên lưu thành một file `Main.java` riêng trong thư mục riêng để tránh trùng tên lớp. Riêng ví dụ ở mục 3.3 gồm hai file thuộc hai package, có hướng dẫn chạy riêng.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Khái niệm](#1-khái-niệm)
2. [Ví dụ minh họa](#2-ví-dụ-minh-họa)
3. [Access Modifiers](#3-access-modifiers)
4. [Getter và Setter](#4-getter-và-setter)
5. [Phương thức nghiệp vụ](#5-phương-thức-nghiệp-vụ)
6. [Đóng gói thuộc tính kiểu tham chiếu](#6-đóng-gói-thuộc-tính-kiểu-tham-chiếu)
7. [Lớp bất biến (Immutable class)](#7-lớp-bất-biến-immutable-class)
8. [Ví dụ tổng hợp: giỏ hàng](#8-ví-dụ-tổng-hợp-giỏ-hàng)
9. [Đóng gói ở mức package và module](#9-đóng-gói-ở-mức-package-và-module)
10. [Đóng gói và Reflection](#10-đóng-gói-và-reflection)
11. [Encapsulation, Data Hiding và Abstraction](#11-encapsulation-data-hiding-và-abstraction)
12. [Lợi ích của tính đóng gói](#12-lợi-ích-của-tính-đóng-gói)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn để dành tiền theo hai cách. Cách một: để tiền trên bàn trong phòng trọ. Ai đi ngang cũng cầm lên đếm, lấy bớt, hoặc bỏ nhầm tờ giấy lộn vào. Cuối tháng thiếu 200 nghìn, bạn không biết hỏi ai.

Cách hai: dùng heo đất. Bỏ tiền vào **chỉ qua khe**, lấy ra **chỉ khi mở khóa**. Không ai chạm thẳng vào tiền được, và nếu có gì sai, bạn biết ngay phải kiểm tra ở đâu.

Trong bài 1, mọi thuộc tính của đối tượng đang "để trên bàn": chỗ nào cũng viết được `student.age = -5`. Bài này biến đối tượng thành một con heo đất.

![Heo đất có khe bỏ tiền và ổ khóa, còn đống tiền để trên bàn thì ai cũng lấy được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Đóng gói (encapsulation)** | Giữ dữ liệu bên trong, chỉ cho chạm vào qua những lối đã định | Heo đất |
| `private` | Chỉ bên trong lớp mới dùng được | Đồ trong ngăn kéo có khóa |
| `public` | Ai cũng dùng được | Chuông cửa |
| **Access modifier** | Từ khóa quy định ai được dùng | Bảng "Chỉ dành cho nhân viên" |
| **Getter** | Phương thức để **xem** dữ liệu | Nhân viên đọc số dư cho bạn nghe |
| **Setter** | Phương thức để **sửa** dữ liệu, có kiểm tra | Nhân viên kiểm tra giấy tờ rồi mới đổi thông tin |
| **Package** | Thư mục chứa các lớp liên quan | Một phòng ban trong công ty |
| **Ngoại lệ (exception)** | Cách chương trình báo "không làm được" và dừng việc đang làm | Máy ATM báo "Số dư không đủ" |
| **Bất biến (immutable)** | Tạo xong là không đổi được nữa | Giấy khai sinh |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 3.2, 4, 5 | Viết được lớp có `private`, getter, setter |
| **Lần hai** | 3.3 đến 3.6, 6, 7, 8 | Không để lộ danh sách bên trong, tạo lớp bất biến |
| **Khi ôn phỏng vấn** | 9, 10, 11 | Trả lời câu hỏi mở rộng |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Khái niệm

### 1.1. Đóng gói là gì?

Tính đóng gói (Encapsulation) là kỹ thuật **gom dữ liệu (thuộc tính) và các phương thức xử lý dữ liệu đó vào chung một lớp**, đồng thời **giấu dữ liệu bên trong** để bên ngoài không thể truy cập hay sửa đổi trực tiếp. Muốn đọc hoặc thay đổi dữ liệu, bên ngoài bắt buộc phải đi qua các phương thức mà lớp cho phép, nhờ đó lớp luôn kiểm soát được dữ liệu của chính nó.

> [!TIP]
> **Hình dung dễ nhớ:** đóng gói giống một **chiếc máy ATM**. Tiền được cất trong két sắt bên trong máy (dữ liệu bị giấu đi), người dùng không thể tự mở két mà chỉ thao tác qua các nút như rút tiền, xem số dư (phương thức). Khi bấm rút tiền, máy tự kiểm tra mã PIN và số dư rồi mới đưa tiền ra, vì vậy tiền trong máy luôn an toàn và đúng quy tắc.

Tên gọi **encapsulation** bắt nguồn từ **capsule** (viên nang, viên thuốc con nhộng): thuốc được bọc kín trong lớp vỏ, người uống không chạm vào thuốc bên trong. Một số hình ảnh đời thực khác:

| Đời thực | Phần được giấu bên trong (dữ liệu) | Phần công khai để dùng (phương thức) |
| :--- | :--- | :--- |
| Máy ATM | Két tiền, số dư trong hệ thống | Nút rút tiền, xem số dư, đổi mã PIN |
| Điều khiển TV | Mạch điện, tín hiệu hồng ngoại | Nút nguồn, tăng giảm âm lượng, chuyển kênh |
| Xe máy | Động cơ, hộp số, bộ chế hòa khí | Tay ga, phanh, công tắc đèn |
| Lớp `BankAccount` | Thuộc tính `private balance` | Phương thức `public deposit()`, `withdraw()`, `getBalance()` |

![Code bên ngoài chỉ đi qua các phương thức public, không chạm thẳng vào balance private](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-capsule.png)

Code bên ngoài **chỉ đi được qua các cửa `public`**, mỗi cửa tự kiểm tra trước khi chạm vào dữ liệu. Đường đi thẳng vào `balance` bị trình biên dịch chặn.

### 1.2. Trạng thái và bất biến của lớp

| Khái niệm | Ý nghĩa | Ví dụ |
| :--- | :--- | :--- |
| **Trạng thái** (state) | Tập giá trị các thuộc tính của đối tượng tại một thời điểm | Tài khoản có số dư 500 |
| **Bất biến của lớp** (class invariant) | Điều kiện **luôn phải đúng** với mọi đối tượng của lớp trong suốt vòng đời | Số dư không bao giờ âm, tuổi luôn lớn hơn hoặc bằng 0 |

> [!IMPORTANT]
> Mục tiêu thật sự của đóng gói là đảm bảo **không có cách nào từ bên ngoài làm bất biến của lớp bị phá vỡ**.

Một vài ví dụ bất biến của các lớp quen thuộc:

| Lớp | Bất biến (luôn phải đúng) | Phương thức phải giữ bất biến |
| :--- | :--- | :--- |
| `BankAccount` | `balance >= 0` | `withdraw()` từ chối khi không đủ tiền |
| `Student` | Tên không rỗng, `0 <= gpa <= 4` | Constructor, `setGpa()` |
| `Rectangle` | `width > 0` và `height > 0` | Constructor, `resize()` |
| `Classroom` | Số sinh viên không vượt sức chứa | `addStudent()` |
| `ShoppingCart` | Đã thanh toán thì không thêm, bớt món được | `addItem()`, `removeItem()` |

Khi thiết kế một lớp, hãy **viết ra bất biến trước**, sau đó đảm bảo mọi constructor và phương thức `public` đều giữ cho bất biến đúng. Nếu thuộc tính để `public`, bất biến có thể bị phá ở bất kỳ dòng code nào trong chương trình.

### 1.3. Đóng gói trong Java

Trong Java, đóng gói thường được thực hiện qua hai bước:

1. Khai báo các thuộc tính với từ khóa `private` để chỉ chính lớp đó mới truy cập được.
2. Cung cấp các phương thức `public` như getter, setter hoặc phương thức nghiệp vụ để bên ngoài đọc và thay đổi dữ liệu có kiểm soát.

Nguyên tắc cốt lõi: **đối tượng tự chịu trách nhiệm quản lý trạng thái của chính nó**, bên ngoài chỉ được yêu cầu đối tượng làm gì chứ không được trực tiếp can thiệp vào dữ liệu bên trong. Không chỉ thuộc tính, các phương thức phụ chỉ dùng nội bộ cũng nên khai báo `private` để giấu chi tiết xử lý.

---

## 2. Ví dụ minh họa

![Gán tuổi âm 20: thuộc tính public nhận luôn giá trị sai, thuộc tính private có setAge kiểm tra nên giữ nguyên 20](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-with-without.png)

### 2.1. Khi không đóng gói

Thuộc tính `name` và `age` khai báo `public` nên bất kỳ đâu cũng gán được giá trị, kể cả giá trị vô lý:

```java
class Student {
    public String name;
    public int age;
}

public class Main {
    public static void main(String[] args) {
        Student student = new Student();
        student.name = "An";
        student.age = -20;
        System.out.println(student.name + " - " + student.age);
    }
}
```

**Kết quả:**

```text
An - -20
```

**Vấn đề:**

- Đối tượng `student` mang tuổi âm, hoàn toàn sai thực tế nhưng không có gì ngăn cản.
- Nếu chương trình có hàng trăm chỗ gán `student.age`, không thể biết chỗ nào gán sai và cũng không có một nơi chung để kiểm tra dữ liệu.

### 2.2. Khi có đóng gói

Thuộc tính đổi thành `private`, mọi thao tác đọc và ghi phải đi qua constructor và phương thức của lớp:

```java
class Student {
    private String name;
    private int age;

    public Student(String name, int age) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name is required");
        }
        this.name = name;
        setAge(age);
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        if (age < 0) {
            throw new IllegalArgumentException("Age cannot be negative");
        }
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args) {
        Student student = new Student("An", 20);
        System.out.println(student.getName() + " - " + student.getAge());

        try {
            student.setAge(-20);
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }
        System.out.println(student.getAge());
    }
}
```

**Kết quả:**

```text
An - 20
Error: Age cannot be negative
20
```

**Giải thích từng phần:**

| Thành phần | Vai trò |
| :--- | :--- |
| `private String name`, `private int age` | Thuộc tính bị giấu, bên ngoài không thể viết `student.age = -20` nữa (lỗi biên dịch `age has private access in Student`) |
| Constructor `Student(String name, int age)` | Kiểm tra tên không `null` hay rỗng, gán tên rồi gọi `setAge(age)` để tuổi ban đầu cũng được kiểm tra |
| `getName()`, `getAge()` | Cho phép bên ngoài **đọc** giá trị. Lớp không có `setName()` nên tên chỉ được đặt một lần khi tạo đối tượng |
| `setAge(int age)` | Tuổi âm thì ném `IllegalArgumentException` và dừng ngay, lệnh gán `this.age = age` phía dưới không chạy |
| Khối `try-catch` trong `main` | Bắt ngoại lệ để chương trình không dừng đột ngột và in ra thông báo lỗi |

Dòng cuối in ra 20 cho thấy tuổi **vẫn giữ giá trị cũ**, bất biến "tuổi không âm" luôn được giữ đúng.

**Luồng xử lý của `setAge()`:**

```mermaid
flowchart TD
    A["Bên ngoài gọi student.setAge(x)"] --> B{"x < 0 ?"}
    B -- "Có" --> C["throw IllegalArgumentException<br/>lệnh gán không chạy, age giữ giá trị cũ"]
    B -- "Không" --> D["this.age = x"]
```

**So sánh hai cách viết:**

| Tiêu chí | Không đóng gói (mục 2.1) | Có đóng gói (mục 2.2) |
| :--- | :--- | :--- |
| Gán tuổi âm | Gán được, không ai biết | Bị chặn, ném ngoại lệ có thông báo rõ ràng |
| Nơi kiểm tra dữ liệu | Không có, hoặc rải rác khắp chương trình | Một chỗ duy nhất trong lớp |
| Đổi tên sau khi tạo | Đổi được tùy ý | Không đổi được vì không có `setName()` |
| Thêm quy tắc mới (ví dụ tuổi tối đa 150) | Phải sửa mọi chỗ gán `age` | Chỉ sửa `setAge()` |

---

## 3. Access Modifiers

### 3.1. Bốn mức truy cập

Access modifier (phạm vi truy cập) là từ khóa đặt trước lớp, thuộc tính, phương thức hoặc constructor để quy định **những đoạn code nào được phép sử dụng** thành phần đó. Đây chính là công cụ để "giấu dữ liệu" trong tính đóng gói. Java có bốn mức, xếp từ hẹp đến rộng:

| Access Modifier | Cùng lớp | Cùng package | Lớp con khác package | Khác package (không kế thừa) |
| :--- | :---: | :---: | :---: | :---: |
| `private` | Có | Không | Không | Không |
| `default` (package-private) | Có | Có | Không | Không |
| `protected` | Có | Có | Có (*) | Không |
| `public` | Có | Có | Có | Có |

(*) Chỉ thông qua kế thừa, xem chi tiết ở [mục 3.3](#33-protected-khi-khác-package).

**Ghi chú từng mức:**

- `private`: chỉ dùng được trong chính lớp khai báo. Quyền `private` xét **theo lớp chứ không theo đối tượng** (xem [mục 3.4](#34-private-giới-hạn-theo-lớp-không-theo-đối-tượng)).
- `default`: có được khi **không ghi access modifier nào**.
- `protected`: giống `default`, thêm các lớp con ở package khác thông qua kế thừa.
- `public`: dùng được ở mọi nơi.

**Hình dung bốn mức như các vòng tròn lồng nhau**, vòng trong cùng hẹp nhất:

```text
+-------------------------------------------------------------------+
| public: dùng được ở mọi nơi                                       |
|   +-----------------------------------------------------------+   |
|   | protected: cùng package + lớp con ở package khác          |   |
|   |   +---------------------------------------------------+   |   |
|   |   | default: chỉ trong cùng package                   |   |   |
|   |   |   +-------------------------------------------+   |   |   |
|   |   |   | private: chỉ trong chính lớp khai báo     |   |   |   |
|   |   |   +-------------------------------------------+   |   |   |
|   |   +---------------------------------------------------+   |   |
|   +-----------------------------------------------------------+   |
+-------------------------------------------------------------------+
```

**Ví dụ hình dung với hai package:** lớp `Product` có bốn thuộc tính với bốn mức truy cập khác nhau.

![Lớp nào trong hai package truy cập được thuộc tính nào của Product](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-access-levels.png)

| Code viết trong lớp | `price` (`private`) | `stock` (`default`) | `discount` (`protected`) | `name` (`public`) |
| :--- | :---: | :---: | :---: | :---: |
| `Product` (chính nó) | Có | Có | Có | Có |
| `Order` (cùng package) | Không | Có | Có | Có |
| `SaleProduct` (lớp con, khác package) | Không | Không | Có, qua kế thừa | Có |
| `Report` (khác package, không kế thừa) | Không | Không | Không | Có |

> [!WARNING]
> **Không được viết từ khóa `default`** trước thuộc tính hay phương thức của lớp để khai báo mức truy cập này. Từ khóa `default` dành cho việc khác như nhánh mặc định trong `switch` hay phương thức mặc định trong `interface`.

> [!TIP]
> **Nguyên tắc chọn access modifier:** luôn bắt đầu từ mức hẹp nhất (`private`) và chỉ mở rộng khi thật sự cần. Thuộc tính gần như luôn là `private`, phương thức hỗ trợ bên trong cũng nên `private`, chỉ phương thức bên ngoài cần gọi mới để `public`.

### 3.2. Ví dụ trong cùng package

Các lớp nằm cùng một file thì thuộc cùng một package:

```java
class Person {
    private String name = "An";
    String address = "HCM";
    protected int age = 20;
    public String phone = "0909";

    public String getName() {
        return name;
    }
}

public class Main {
    public static void main(String[] args) {
        Person p = new Person();
        System.out.println(p.address);
        System.out.println(p.age);
        System.out.println(p.phone);
        System.out.println(p.getName());
    }
}
```

**Kết quả:**

```text
HCM
20
0909
An
```

**Giải thích:**

- `Main` và `Person` cùng package nên truy cập được `address` (`default`), `age` (`protected`) và `phone` (`public`).
- `name` là `private` nên `Main` chỉ đọc được qua `getName()`. Nếu viết `p.name` thì báo lỗi biên dịch `name has private access in Person`.

### 3.3. protected khi khác package

Đây là phần **dễ nhầm nhất** của access modifier. Lớp `Animal` nằm trong package `animal`, lớp `Dog` kế thừa nó nằm trong package `pet`.

**File `animal/Animal.java`:**

```java
package animal;

public class Animal {
    protected String name = "Animal";
}
```

**File `pet/Dog.java`:**

```java
package pet;

import animal.Animal;

public class Dog extends Animal {
    public void show() {
        System.out.println(name);
        System.out.println(this.name);
        Dog other = new Dog();
        System.out.println(other.name);
    }

    public static void main(String[] args) {
        new Dog().show();
    }
}
```

**Cách chạy** (từ thư mục chứa hai thư mục `animal` và `pet`):

```bash
javac animal/Animal.java pet/Dog.java
java pet.Dog
```

**Kết quả:**

```text
Animal
Animal
Animal
```

**Giải thích:**

- `Dog` truy cập `name` thông qua kế thừa, tức là qua chính nó (`name`, `this.name`) hoặc qua tham chiếu có kiểu `Dog`.
- Nếu trong `Dog` viết `Animal a = new Animal();` rồi `a.name` thì báo lỗi biên dịch `name has protected access in Animal`, vì lớp con ở package khác **không được truy cập thành viên `protected` qua tham chiếu kiểu lớp cha**.
- Một lớp ở package `pet` mà **không kế thừa** `Animal` thì hoàn toàn không truy cập được `name`.

> [!NOTE]
> **Các quy tắc phụ của `protected` khi khác package:**
> - Thành viên `static protected` thì lớp con truy cập được qua tên lớp cha, ví dụ `Animal.x`.
> - Constructor `protected` chỉ gọi được qua `super(...)` trong constructor của lớp con, không tạo trực tiếp đối tượng lớp cha bằng `new Animal()` được. Còn `new Dog()` vẫn bình thường nếu constructor của `Dog` cho phép truy cập.

### 3.4. private giới hạn theo lớp, không theo đối tượng

Một điểm nhiều người hiểu sai là `private` chỉ cho phép "chính đối tượng đó" truy cập. Thực tế, **mọi code nằm trong lớp** đều truy cập được thuộc tính `private` của **bất kỳ đối tượng nào cùng lớp**:

```java
class Account {
    private double balance;

    public Account(double balance) {
        this.balance = balance;
    }

    public boolean isRicherThan(Account other) {
        return this.balance > other.balance;
    }
}

public class Main {
    public static void main(String[] args) {
        Account a = new Account(500);
        Account b = new Account(300);
        System.out.println(a.isRicherThan(b));
        System.out.println(b.isRicherThan(a));
    }
}
```

**Kết quả:**

```text
true
false
```

Trong `isRicherThan()`, đối tượng `a` đọc được `other.balance` của `b` dù `balance` là `private`, vì đoạn code đó nằm trong lớp `Account`. Đây cũng là lý do `equals()` tự viết có thể so sánh trực tiếp thuộc tính `private` của hai đối tượng.

### 3.5. Lớp lồng và thành viên private

Lớp lồng (nested class) được xem là một phần của lớp bên ngoài, nên **lớp lồng và lớp bao ngoài truy cập được thành viên `private` của nhau**:

```java
class Outer {
    private int secret = 42;

    class Inner {
        void show() {
            System.out.println(secret);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer outer = new Outer();
        Outer.Inner inner = outer.new Inner();
        inner.show();
    }
}
```

**Kết quả:**

```text
42
```

**Đọc code:** `show()` nằm trong `Inner` mà in được `secret` của `Outer`, dù `secret` là `private`. Lý do: `private` nghĩa là "chỉ trong **thân lớp ngoài cùng** này", mà `Inner` nằm trọn bên trong đó. Cú pháp `outer.new Inner()` trông lạ vì mỗi `Inner` phải gắn với một `Outer` cụ thể. Lần đầu học chỉ cần biết là có chuyện này, ít khi phải tự viết.

### 3.6. Lưu ý với lớp top-level và constructor

- Bảng ở mục 3.1 áp dụng cho **thành viên của lớp** (thuộc tính, phương thức, constructor).
- **Lớp top-level** (không nằm trong lớp khác) chỉ được là `public` hoặc `default`, **không** được `private` hay `protected`. Lớp lồng thì dùng được cả bốn mức.
- Mỗi file `.java` có **tối đa một** lớp `public` top-level, tên file phải trùng tên lớp đó.
- Constructor có thể là `private` để không cho bên ngoài dùng `new`, kỹ thuật này dùng trong lớp tiện ích chỉ có phương thức `static` (như `Math`) hoặc mẫu thiết kế Singleton.

---

## 4. Getter và Setter

### 4.1. Getter

Getter là phương thức dùng để **đọc** giá trị của một thuộc tính `private`:

- Kiểu trả về trùng kiểu thuộc tính, không nhận tham số.
- Tên theo dạng `get` + tên thuộc tính viết hoa chữ cái đầu.

```java
private String name;

public String getName() {
    return name;
}
```

Với thuộc tính kiểu `boolean` (kiểu nguyên thủy), getter thường dùng tiền tố `is` thay vì `get`. Kiểu bọc `Boolean` thì thường vẫn dùng `get`.

```java
private boolean active;

public boolean isActive() {
    return active;
}
```

Nơi khác sẽ gọi `person.getName()` thay vì `person.name`. Trông dài hơn một chút, nhưng đổi lại bên ngoài **chỉ xem được, không sửa được**. Bạn không bắt buộc phải viết getter cho mọi thuộc tính, chỉ viết cho những gì bên ngoài thật sự cần biết.

### 4.2. Setter

Setter là phương thức dùng để **ghi** giá trị cho thuộc tính `private`:

- Kiểu trả về thường là `void`, nhận một tham số cùng kiểu thuộc tính.
- Tên theo dạng `set` + tên thuộc tính viết hoa chữ cái đầu.
- **Điểm quan trọng nhất:** setter có thể **kiểm tra dữ liệu trước khi gán**, nhờ vậy giá trị sai bị chặn ngay từ đầu.

```java
private int age;

public void setAge(int age) {
    if (age < 0) {
        throw new IllegalArgumentException("Age cannot be negative");
    }
    this.age = age;
}
```

Có thể hình dung setter như người gác cổng: giá trị hợp lệ thì cho qua, không hợp lệ thì chặn lại, và dữ liệu cũ vẫn còn nguyên:

![setAge(20) đi qua cổng, setAge(-5) bị chặn và age giữ nguyên giá trị cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-setter-gate.png)

### 4.3. Từ khóa this trong setter

Tham số `age` trùng tên với thuộc tính `age`, khi đó viết `age` thì Java hiểu là **tham số**. `this` đại diện cho đối tượng hiện tại nên `this.age` là **thuộc tính**, và `this.age = age` nghĩa là "gán tham số `age` cho thuộc tính `age` của đối tượng".

> [!WARNING]
> Quên `this` và viết `age = age` thì tham số tự gán cho chính nó, thuộc tính **không hề thay đổi**.

### 4.4. Quy ước JavaBeans

Cách đặt tên `getXxx()`, `isXxx()`, `setXxx()` không do trình biên dịch bắt buộc mà xuất phát từ **quy ước JavaBeans**. Tuy vậy nhiều thư viện và framework như **Spring, Hibernate, Jackson** (chuyển đối tượng sang JSON) dựa vào quy ước này để tự động đọc và ghi thuộc tính, nên đặt tên sai (ví dụ `getname()` hay `fetchName()`) có thể khiến framework không nhận ra thuộc tính.

Một lớp JavaBean chuẩn thường có:

- Thuộc tính `private`
- Constructor không tham số
- Getter, setter theo đúng quy ước

### 4.5. Ví dụ đầy đủ

Lớp `Product` có tên, giá và trạng thái còn bán, trong đó giá phải là số hữu hạn lớn hơn 0 và tên không được rỗng (`isBlank()` có từ Java 11):

```java
class Product {
    private String name;
    private double price;
    private boolean active;

    public Product(String name, double price) {
        setName(name);
        setPrice(price);
        this.active = true;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name is required");
        }
        this.name = name;
    }

    public double getPrice() {
        return price;
    }

    public void setPrice(double price) {
        if (!Double.isFinite(price) || price <= 0) {
            throw new IllegalArgumentException("Price must be a finite positive number");
        }
        this.price = price;
    }

    public boolean isActive() {
        return active;
    }

    public void setActive(boolean active) {
        this.active = active;
    }
}

public class Main {
    public static void main(String[] args) {
        Product p = new Product("Laptop", 1500.0);
        p.setActive(false);
        System.out.println(p.getName() + " " + p.getPrice() + " " + p.isActive());

        try {
            p.setPrice(-5);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
        System.out.println(p.getPrice());
    }
}
```

**Kết quả:**

```text
Laptop 1500.0 false
Price must be a finite positive number
1500.0
```

**Giải thích:**

- `setPrice(-5)` bị từ chối, giá vẫn giữ nguyên 1500.0.
- `!Double.isFinite(price)` chặn các giá trị đặc biệt `NaN` và vô cực (`Infinity`), vì phép so sánh `price <= 0` không bắt được hai trường hợp này.
- `name == null || name.isBlank()` phải kiểm tra `null` **trước**, nếu `name` là `null` thì vế đầu đúng và Java không xét vế sau, tránh `NullPointerException`.
- `isBlank()` bắt cả chuỗi rỗng lẫn chuỗi toàn khoảng trắng, còn `isEmpty()` chỉ bắt chuỗi rỗng.

**Diễn biến khi gọi `p.setPrice(-5)`:**

```mermaid
sequenceDiagram
    participant M as main
    participant P as Product p
    M->>P: setPrice(-5)
    P->>P: Kiểm tra: -5 là số hữu hạn nhưng <= 0
    P-->>M: throw IllegalArgumentException
    Note over P: Lệnh this.price = price không chạy,<br/>price vẫn là 1500.0
    M->>M: catch, in thông báo lỗi
    M->>P: getPrice()
    P-->>M: 1500.0
```

### 4.6. Lưu ý về getter và setter

1. **Không bắt buộc** thuộc tính nào cũng có cả getter và setter, chỉ cung cấp khi bên ngoài thật sự cần.
2. Có thể chỉ có getter mà **không có setter** để thuộc tính chỉ đọc từ bên ngoài, ví dụ mã số sinh viên sau khi tạo không được đổi.
3. Getter, setter **không phải cách duy nhất** để đóng gói, có thể dùng phương thức nghiệp vụ (xem [mục 5](#5-phương-thức-nghiệp-vụ)).
4. **Constructor cũng phải kiểm tra dữ liệu** bằng cách gọi lại setter hoặc dùng chung logic kiểm tra, nếu gán thẳng thì đối tượng vẫn có thể được tạo với trạng thái sai.
5. Setter chỉ gán mà không kiểm tra gì thì **gần như không khác** để thuộc tính `public`. Với thuộc tính như `boolean active`, cả `true` và `false` đều hợp lệ nên setter chỉ cần gán.
6. Getter không nhất thiết trả về đúng thuộc tính đang lưu, ví dụ lớp lưu `birthYear` nhưng cung cấp `getAge()` tính từ năm hiện tại, bên ngoài không cần biết bên trong lưu dữ liệu thế nào.

> [!WARNING]
> **Gọi setter từ constructor khi lớp có thể bị kế thừa:** lớp con có thể ghi đè setter, và phương thức ghi đè sẽ chạy khi đối tượng lớp con **chưa khởi tạo xong**. Các ví dụ trong bài gọi setter từ constructor cho dễ hiểu. Khi viết lớp cho phép kế thừa, nên đưa logic kiểm tra vào một phương thức `private` để cả constructor và setter cùng gọi, hoặc khai báo setter (hay cả lớp) là `final`.

---

### 4.7. Getter, setter giúp thay đổi cách lưu trữ bên trong

Một lợi ích rất thực tế nhưng hay bị bỏ qua: vì bên ngoài chỉ làm việc qua phương thức, lớp có thể **lưu dữ liệu theo cách khác** với cách nó công khai ra ngoài. Lớp `Temperature` dưới đây **bên trong lưu độ Kelvin**, nhưng bên ngoài chỉ làm việc với độ C và độ F:

```java
class Temperature {
    private double kelvin;

    public Temperature(double celsius) {
        setCelsius(celsius);
    }

    public double getCelsius() {
        return kelvin - 273.15;
    }

    public void setCelsius(double celsius) {
        double k = celsius + 273.15;
        if (!Double.isFinite(k) || k < 0) {
            throw new IllegalArgumentException("Below absolute zero");
        }
        this.kelvin = k;
    }

    public double getFahrenheit() {
        return getCelsius() * 9 / 5 + 32;
    }
}

public class Main {
    public static void main(String[] args) {
        Temperature t = new Temperature(25);
        System.out.printf("%.1f C = %.1f F%n", t.getCelsius(), t.getFahrenheit());
        t.setCelsius(100);
        System.out.printf("%.1f C = %.1f F%n", t.getCelsius(), t.getFahrenheit());
        try {
            t.setCelsius(-300);
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }
        System.out.printf("%.1f C%n", t.getCelsius());
    }
}
```

**Kết quả:**

```text
25.0 C = 77.0 F
100.0 C = 212.0 F
Error: Below absolute zero
100.0 C
```

**Giải thích:**

- Bên ngoài gọi `getCelsius()`, `setCelsius()` mà **không hề biết** bên trong lưu `kelvin`. Sau này muốn đổi sang lưu độ C hay độ F, chỉ cần sửa trong lớp, code ở `main` và mọi nơi khác **không phải sửa dòng nào**.
- `getFahrenheit()` là **getter tính toán**: không có thuộc tính `fahrenheit` nào, giá trị được tính từ dữ liệu đang có.
- Bất biến "nhiệt độ không thấp hơn độ không tuyệt đối" (Kelvin không âm) được giữ trong `setCelsius()`, constructor cũng gọi `setCelsius()` nên đối tượng không bao giờ được tạo ra với nhiệt độ sai.
- Nếu ban đầu viết `public double celsius;` thì khi đổi sang lưu `kelvin`, mọi chỗ viết `t.celsius` trong chương trình đều phải sửa.

Ba nơi sử dụng dưới đây chỉ biết các phương thức `public`. Ngày mai lớp có đổi sang lưu độ F thì cả ba vẫn chạy, không phải sửa dòng nào:

![Bên ngoài gọi getCelsius, getFahrenheit, setCelsius, bên trong lưu kelvin ở dạng private](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-change-inside.png)

## 5. Phương thức nghiệp vụ

### 5.1. Khái niệm

Phương thức nghiệp vụ (business method) thể hiện **một hành động có ý nghĩa thực tế** thay vì chỉ gán giá trị. Với tài khoản ngân hàng, nếu có `setBalance()` thì bên ngoài đặt số dư thành bất kỳ con số nào. Cách đúng là chỉ cho phép **nạp tiền** (`deposit()`) và **rút tiền** (`withdraw()`), mỗi thao tác có kiểm tra riêng:

```java
class BankAccount {
    private final String accountNumber;
    private double balance;

    public BankAccount(String accountNumber) {
        if (accountNumber == null || accountNumber.isBlank()) {
            throw new IllegalArgumentException("Account number is required");
        }
        this.accountNumber = accountNumber;
        this.balance = 0;
    }

    public String getAccountNumber() {
        return accountNumber;
    }

    public double getBalance() {
        return balance;
    }

    public void deposit(double amount) {
        if (!Double.isFinite(amount) || amount <= 0) {
            throw new IllegalArgumentException("Amount must be a finite positive number");
        }
        balance += amount;
    }

    public void withdraw(double amount) {
        if (!Double.isFinite(amount) || amount <= 0) {
            throw new IllegalArgumentException("Amount must be a finite positive number");
        }
        if (amount > balance) {
            throw new IllegalStateException("Not enough balance");
        }
        balance -= amount;
    }
}

public class Main {
    public static void main(String[] args) {
        BankAccount acc = new BankAccount("123456");
        acc.deposit(500);
        acc.withdraw(200);
        System.out.println(acc.getBalance());

        try {
            acc.withdraw(1000);
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
        System.out.println(acc.getBalance());
    }
}
```

**Kết quả:**

```text
300.0
Not enough balance
300.0
```

**Giải thích:**

- Lớp không có setter nào. `accountNumber` là `final` và chỉ có getter nên không đổi được sau khi tạo.
- `balance` chỉ thay đổi qua `deposit()` và `withdraw()`.
- `withdraw(-100)` ném `IllegalArgumentException` (số tiền không hợp lệ), còn rút số dương lớn hơn số dư thì ném `IllegalStateException` (không đủ tiền). Cả hai trường hợp số dư đều không đổi.

**Diễn biến các lần gọi trong `main`:**

```mermaid
sequenceDiagram
    participant M as main
    participant A as BankAccount acc
    M->>A: deposit(500)
    A->>A: 500 hợp lệ, balance: 0 -> 500
    M->>A: withdraw(200)
    A->>A: 200 hợp lệ và 200 <= 500, balance: 500 -> 300
    M->>A: withdraw(1000)
    A->>A: 1000 > 300
    A-->>M: throw IllegalStateException("Not enough balance")
    Note over A: balance vẫn là 300
```

> [!NOTE]
> Ví dụ dùng `double` cho dễ hiểu. Trong ứng dụng thực tế, tiền tệ và số dư nên dùng `BigDecimal` vì `double` có sai số làm tròn, ví dụ `0.1 + 0.2` cho ra `0.30000000000000004` chứ không phải `0.3`.

### 5.2. Nguyên tắc Tell, Don't Ask

"Tell, Don't Ask" (ra lệnh, đừng hỏi): thay vì lấy dữ liệu của đối tượng ra để tự xử lý rồi gán ngược lại, **hãy yêu cầu đối tượng tự làm việc đó**.

**Cách viết sai, vi phạm nguyên tắc** (giả sử lớp có `setBalance()`):

```java
if (acc.getBalance() >= 200) {
    acc.setBalance(acc.getBalance() - 200);
}
```

Logic kiểm tra nằm **bên ngoài** lớp, nơi nào cần rút tiền cũng phải viết lại, chỉ cần một chỗ quên kiểm tra là số dư bị âm.

**Cách viết đúng nguyên tắc:**

```java
acc.withdraw(200);
```

Toàn bộ quy tắc nằm gọn trong `withdraw()`, muốn thêm phí rút tiền hay hạn mức mỗi ngày cũng chỉ sửa **một chỗ**. Đây chính là tinh thần của đóng gói: dữ liệu và hành vi xử lý dữ liệu luôn đi cùng nhau.

![Ask: lấy số dư ra tự tính rồi gán lại. Tell: chỉ gọi withdraw, tài khoản tự lo](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-tell-dont-ask.png)

```mermaid
flowchart LR
    subgraph ASK["Ask: hỏi dữ liệu rồi tự xử lý"]
        direction TB
        A1["Code bên ngoài"] -- "1. getBalance()" --> A2["acc"]
        A1 -- "2. tự so sánh, tự tính" --> A1
        A1 -- "3. setBalance(...)" --> A2
    end
    subgraph TELL["Tell: ra lệnh, đối tượng tự xử lý"]
        direction TB
        T1["Code bên ngoài"] -- "withdraw(200)" --> T2["acc tự kiểm tra<br/>và tự trừ tiền"]
    end
```

| | Ask (hỏi) | Tell (ra lệnh) |
| :--- | :--- | :--- |
| Quy tắc nghiệp vụ nằm ở | Rải rác ở mọi nơi gọi | Một chỗ, trong lớp |
| Lớp cần công khai | Getter **và** setter cho dữ liệu | Chỉ hành động có ý nghĩa |
| Quên kiểm tra ở một chỗ | Dữ liệu sai | Không thể quên, vì kiểm tra luôn chạy |

---

## 6. Đóng gói thuộc tính kiểu tham chiếu

### 6.1. Vấn đề khi getter trả về đối tượng bên trong

Biến kiểu tham chiếu chỉ chứa "địa chỉ" trỏ tới đối tượng. Getter trả về trực tiếp một thuộc tính kiểu `List` hay mảng thực chất là **trả về chính đối tượng bên trong**, bên ngoài có thể thêm, xóa, sửa dữ liệu mà không qua kiểm tra nào.

**Xem lỗi xảy ra thế nào:** lớp `Classroom` chỉ nhận tối đa 2 sinh viên, nhưng getter trả về thẳng danh sách bên trong.

```java
import java.util.ArrayList;
import java.util.List;

class Classroom {
    private final List<String> students = new ArrayList<>();

    public void addStudent(String name) {
        if (students.size() >= 2) {
            throw new IllegalStateException("Class is full");
        }
        students.add(name);
    }

    public List<String> getStudents() {
        return students;
    }
}

public class Main {
    public static void main(String[] args) {
        Classroom room = new Classroom();
        room.addStudent("An");
        room.addStudent("Binh");

        List<String> list = room.getStudents();
        list.add("Cuong");
        list.add("Dung");
        list.remove("An");

        System.out.println(room.getStudents());
        System.out.println(room.getStudents().size());
    }
}
```

**Kết quả:**

```text
[Binh, Cuong, Dung]
3
```

**Sơ đồ bộ nhớ:**

![list và thuộc tính students cùng trỏ một ArrayList](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-leaky-getter.png)

**Giải thích:**

- `getStudents()` trả về **tham chiếu** tới chính danh sách bên trong `room`. Biến `list` ở `main` và thuộc tính `students` cùng trỏ một đối tượng.
- Qua `list`, bên ngoài thêm Cuong, Dung và xóa An mà **không đi qua `addStudent()`**, quy tắc "tối đa 2 sinh viên" bị phá, lớp học có 3 người.
- Thuộc tính đã là `private` **và** `final` nhưng vẫn không ngăn được, vì `private` chỉ chặn truy cập **biến** `students`, còn đối tượng mà biến trỏ tới thì đã bị "rò" ra ngoài qua getter.

**Các cách khắc phục:**

| Cách | Đặc điểm |
| :--- | :--- |
| `new ArrayList<>(list)` | Bản sao độc lập, **sửa được**, nhưng sửa bản sao không ảnh hưởng dữ liệu trong lớp |
| `List.copyOf(list)` (Java 10+) | Bản sao độc lập, **chỉ đọc**, không chấp nhận phần tử `null` |
| `Collections.unmodifiableList(list)` | Bản **chỉ đọc** nhưng **vẫn liên kết** với danh sách gốc, thấy được thay đổi sau này bên trong lớp |

Ví dụ dùng bản chỉ đọc:

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class Classroom {
    private final List<String> students = new ArrayList<>();

    public void addStudent(String name) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name is required");
        }
        if (students.size() >= 2) {
            throw new IllegalStateException("Class is full");
        }
        students.add(name);
    }

    public List<String> getStudents() {
        return Collections.unmodifiableList(students);
    }
}

public class Main {
    public static void main(String[] args) {
        Classroom room = new Classroom();
        room.addStudent("An");
        room.addStudent("Binh");
        System.out.println(room.getStudents());

        try {
            room.getStudents().add("Cuong");
        } catch (UnsupportedOperationException e) {
            System.out.println("Cannot modify the list from outside");
        }
    }
}
```

**Kết quả:**

```text
[An, Binh]
Cannot modify the list from outside
```

**Giải thích:**

- Lớp học chỉ nhận tối đa 2 sinh viên qua `addStudent()`.
- `room.getStudents().add("Cuong")` ném `UnsupportedOperationException` vì danh sách trả về chỉ đọc. Nếu getter viết `return students;` thì lệnh này thêm được Cuong và vượt giới hạn 2 sinh viên.
- `students` khai báo `final` để không bị gán sang danh sách khác, đây là thói quen tốt với thuộc tính chỉ khởi tạo một lần.
- Gọi `addStudent("Cuong")` khi lớp đã đủ thì ném `IllegalStateException`, còn `getStudents().add("Cuong")` thì ném `UnsupportedOperationException`.

> [!NOTE]
> `unmodifiableList` chỉ chặn thêm, xóa, thay phần tử của danh sách. Nếu phần tử là đối tượng có thể sửa (ví dụ `List<Student>`), bên ngoài vẫn sửa được dữ liệu **của từng phần tử**. Ở ví dụ này phần tử là `String` (lớp bất biến) nên không gặp vấn đề đó.

### 6.2. Sao chép phòng vệ (defensive copy)

Không chỉ getter, **constructor và setter** nhận đối tượng có thể thay đổi từ bên ngoài cũng gặp vấn đề tương tự, vì bên ngoài vẫn giữ tham chiếu tới đối tượng đã truyền vào. **Sao chép phòng vệ** là tạo bản sao **khi nhận vào** và **khi trả ra**, để bên trong và bên ngoài không bao giờ dùng chung một đối tượng:

```java
import java.util.Arrays;

class Grades {
    private final int[] scores;

    public Grades(int[] scores) {
        if (scores == null) {
            throw new IllegalArgumentException("Scores are required");
        }
        this.scores = Arrays.copyOf(scores, scores.length);
    }

    public int[] getScores() {
        return Arrays.copyOf(scores, scores.length);
    }
}

public class Main {
    public static void main(String[] args) {
        int[] input = {8, 9, 10};
        Grades grades = new Grades(input);

        input[0] = 0;
        grades.getScores()[1] = 0;

        System.out.println(Arrays.toString(grades.getScores()));
    }
}
```

**Kết quả:**

```text
[8, 9, 10]
```

**Giải thích:**

- Constructor sao chép `input`, nên `input[0] = 0` chỉ sửa mảng bên ngoài.
- Getter trả về bản sao, nên `grades.getScores()[1] = 0` chỉ sửa bản sao vừa nhận.
- Dữ liệu bên trong không bị ảnh hưởng. Ngoài `Arrays.copyOf()` có thể dùng `scores.clone()`, với `List` thì dùng `new ArrayList<>(list)` hoặc `List.copyOf(list)`.

**Sơ đồ bộ nhớ** ngay sau dòng `grades.getScores()[1] = 0;`:

![Ba mảng riêng biệt: mảng input, bản sao bên trong Grades và bản sao trả ra](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-defensive-copy.png)

Có **ba mảng khác nhau**: mảng của bên ngoài, mảng riêng của `Grades` và mảng tạm trả ra. Bên ngoài sửa mảng nào cũng không chạm được tới bản riêng của `Grades`.

> [!WARNING]
> **`final` không đồng nghĩa với bất biến.** `final` ở thuộc tính `scores` chỉ ngăn gán `scores` sang mảng khác, **không ngăn sửa phần tử** bên trong mảng. Vì vậy `final` không thay thế được sao chép phòng vệ.

### 6.3. Sao chép nông và sao chép sâu

Các cách sao chép như `clone()`, `Arrays.copyOf()`, `new ArrayList<>(...)` hay `List.copyOf(...)` đều là **sao chép nông** (shallow copy): chỉ tạo mảng hoặc danh sách mới chứa **cùng các phần tử**, không sao chép từng phần tử.

| Trường hợp | Sao chép nông có đủ không? |
| :--- | :--- |
| Mảng kiểu nguyên thủy một chiều (`int[]`) | Đủ |
| Danh sách phần tử bất biến (`List<String>`) | Đủ |
| Mảng hai chiều (`int[][]`) | Không đủ, các mảng con vẫn dùng chung |
| Danh sách đối tượng có thể sửa (`List<Student>`) | Không đủ, các đối tượng `Student` vẫn dùng chung |

Với các trường hợp không đủ cần **sao chép sâu** (deep copy), tức là sao chép thêm từng phần tử bên trong.

**Ví dụ với mảng hai chiều:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[][] original = {{1, 2}, {3, 4}};

        int[][] shallow = original.clone();

        int[][] deep = new int[original.length][];
        for (int i = 0; i < original.length; i++) {
            deep[i] = original[i].clone();
        }

        original[0][0] = 99;

        System.out.println(Arrays.deepToString(shallow));
        System.out.println(Arrays.deepToString(deep));
        System.out.println(shallow == original);
        System.out.println(shallow[0] == original[0]);
        System.out.println(deep[0] == original[0]);
    }
}
```

**Kết quả:**

```text
[[99, 2], [3, 4]]
[[1, 2], [3, 4]]
false
true
false
```

![Sao chép nông dùng chung mảng con, sao chép sâu tạo mảng con mới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-shallow-deep.png)

**Giải thích:**

- `original.clone()` chỉ tạo mảng ngoài mới (`shallow == original` là `false`), nhưng các ô của nó chứa **cùng tham chiếu** tới hai mảng con gốc (`shallow[0] == original[0]` là `true`). Sửa `original[0][0] = 99` thì `shallow` cũng thấy.
- Sao chép sâu tạo mới **cả mảng con** bằng `original[i].clone()`, nên `deep` giữ nguyên `[[1, 2], [3, 4]]`.

---

## 7. Lớp bất biến (Immutable class)

### 7.1. Khái niệm và cách tạo

Lớp bất biến là lớp mà đối tượng sau khi tạo **không thể thay đổi trạng thái**, đây là mức đóng gói chặt chẽ nhất. Các lớp quen thuộc như `String`, `Integer`, `LocalDate` đều là lớp bất biến.

**Năm điều kiện để tạo lớp bất biến:**

1. Ngăn lớp con ghi đè làm thay đổi hành vi: khai báo lớp là `final`, hoặc để constructor là `private` và tạo đối tượng qua phương thức `static`.
2. Tất cả thuộc tính là `private final`, được gán **một lần duy nhất** trong constructor.
3. Không có setter hay phương thức nào thay đổi thuộc tính.
4. Thuộc tính kiểu tham chiếu có thể thay đổi (mảng, `List`...) phải **sao chép phòng vệ** ở constructor và getter.
5. Thao tác "thay đổi" được thực hiện bằng cách **trả về đối tượng mới**.

```java
final class Money {
    private final String currency;
    private final long amount;

    public Money(String currency, long amount) {
        if (amount < 0) {
            throw new IllegalArgumentException("Amount cannot be negative");
        }
        this.currency = currency;
        this.amount = amount;
    }

    public String getCurrency() {
        return currency;
    }

    public long getAmount() {
        return amount;
    }

    public Money add(long value) {
        return new Money(currency, amount + value);
    }

    @Override
    public String toString() {
        return amount + " " + currency;
    }
}

public class Main {
    public static void main(String[] args) {
        Money a = new Money("VND", 1000);
        Money b = a.add(500);
        System.out.println(a);
        System.out.println(b);
    }
}
```

**Kết quả:**

```text
1000 VND
1500 VND
```

**Giải thích:**

- `add()` **không sửa** `a` mà tạo đối tượng mới `b`.
- Đối tượng bất biến an toàn khi chia sẻ cho nhiều nơi dùng chung, kể cả khi nhiều luồng (thread) cùng đọc, vì không ai thay đổi được nó.

![add() tạo đối tượng Money mới, a giữ nguyên](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-immutable.png)

`String` cũng hoạt động đúng như vậy, mọi phương thức "sửa chuỗi" đều trả về chuỗi mới:

```java
public class Main {
    public static void main(String[] args) {
        String s = "java";
        String upper = s.toUpperCase();
        System.out.println(s);
        System.out.println(upper);
        System.out.println(s == upper);
    }
}
```

**Kết quả:**

```text
java
JAVA
false
```

`s.toUpperCase()` không sửa `s` mà tạo đối tượng mới, `s` vẫn là `java`. Lỗi rất hay gặp của người mới là viết `s.toUpperCase();` rồi in `s` và thắc mắc vì sao chuỗi không đổi, cách đúng là `s = s.toUpperCase();`.

### 7.2. Record (Java 16 trở lên)

`record` là cú pháp ngắn gọn để tạo **lớp bất biến chuyên chứa dữ liệu**. Khai báo `record Point(int x, int y)` thì Java tự sinh:

- Các thuộc tính `private final`
- Constructor đầy đủ tham số
- Phương thức đọc `x()` và `y()` (không có tiền tố `get`)
- `equals()`, `hashCode()` và `toString()`

Có thể viết thêm **compact constructor** để kiểm tra dữ liệu:

```java
record Point(int x, int y) {
    Point {
        if (x < 0 || y < 0) {
            throw new IllegalArgumentException("Coordinates must be non-negative");
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Point p = new Point(3, 4);
        System.out.println(p.x() + " " + p.y());
        System.out.println(p);
    }
}
```

**Kết quả:**

```text
3 4
Point[x=3, y=4]
```

- `new Point(-1, 2)` sẽ ném `IllegalArgumentException`.
- `record` không có setter và không khai báo thêm được thuộc tính instance nào ngoài các thành phần trong ngoặc.

---

## 8. Ví dụ tổng hợp: giỏ hàng

Ví dụ này kết hợp các kỹ thuật đóng gói trong bài vào một lớp hoàn chỉnh.

**Yêu cầu:** giỏ hàng thuộc về một khách hàng, chứa tối đa 3 món. Mỗi món có tên, đơn giá và số lượng đều phải hợp lệ. Có thể thêm món, bỏ món, xem danh sách, tính tổng tiền. Sau khi thanh toán thì giỏ hàng bị khóa, không thêm hay bỏ món được nữa.

**Bất biến cần giữ:** chủ giỏ không rỗng, số món không quá 3, mọi món đều hợp lệ, đã thanh toán thì không đổi được nội dung.

```mermaid
classDiagram
    class CartItem {
        <<record>>
        String name
        long price
        int quantity
        subtotal() long
    }
    class ShoppingCart {
        -int MAX_ITEMS$
        -String owner
        -List~CartItem~ items
        -boolean checkedOut
        +ShoppingCart(String owner)
        +addItem(String name, long price, int quantity) void
        +removeItem(String name) void
        +getTotal() long
        +getItems() List~CartItem~
        +getOwner() String
        +checkout() void
        -ensureNotCheckedOut() void
    }
    ShoppingCart o-- CartItem : chứa tối đa 3
```

Trong sơ đồ lớp, dấu `-` là `private`, dấu `+` là `public`, thành phần gạch chân là `static`.

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

record CartItem(String name, long price, int quantity) {
    CartItem {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name is required");
        }
        if (price <= 0 || quantity <= 0) {
            throw new IllegalArgumentException("Price and quantity must be positive");
        }
    }

    long subtotal() {
        return price * quantity;
    }
}

class ShoppingCart {
    private static final int MAX_ITEMS = 3;

    private final String owner;
    private final List<CartItem> items = new ArrayList<>();
    private boolean checkedOut;

    public ShoppingCart(String owner) {
        if (owner == null || owner.isBlank()) {
            throw new IllegalArgumentException("Owner is required");
        }
        this.owner = owner;
    }

    public void addItem(String name, long price, int quantity) {
        ensureNotCheckedOut();
        if (items.size() >= MAX_ITEMS) {
            throw new IllegalStateException("Cart is full");
        }
        items.add(new CartItem(name, price, quantity));
    }

    public void removeItem(String name) {
        ensureNotCheckedOut();
        items.removeIf(item -> item.name().equals(name));
    }

    public long getTotal() {
        long total = 0;
        for (CartItem item : items) {
            total += item.subtotal();
        }
        return total;
    }

    public List<CartItem> getItems() {
        return Collections.unmodifiableList(items);
    }

    public String getOwner() {
        return owner;
    }

    public void checkout() {
        ensureNotCheckedOut();
        if (items.isEmpty()) {
            throw new IllegalStateException("Cart is empty");
        }
        checkedOut = true;
    }

    private void ensureNotCheckedOut() {
        if (checkedOut) {
            throw new IllegalStateException("Cart already checked out");
        }
    }
}

public class Main {
    public static void main(String[] args) {
        ShoppingCart cart = new ShoppingCart("An");
        cart.addItem("Keyboard", 500_000, 1);
        cart.addItem("Mouse", 200_000, 2);

        try {
            cart.addItem("Speaker", -1, 1);
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }

        cart.addItem("Mouse pad", 50_000, 1);
        System.out.println(cart.getOwner() + ": " + cart.getItems().size() + " items, total " + cart.getTotal());

        try {
            cart.addItem("Headphones", 300_000, 1);
        } catch (IllegalStateException e) {
            System.out.println("Error: " + e.getMessage());
        }

        try {
            cart.getItems().clear();
        } catch (UnsupportedOperationException e) {
            System.out.println("Error: cannot clear the cart from outside");
        }

        cart.removeItem("Mouse pad");
        System.out.println("After removing the mouse pad: total " + cart.getTotal());

        cart.checkout();
        try {
            cart.addItem("USB", 100_000, 1);
        } catch (IllegalStateException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Error: Price and quantity must be positive
An: 3 items, total 950000
Error: Cart is full
Error: cannot clear the cart from outside
After removing the mouse pad: total 900000
Error: Cart already checked out
```

![Giỏ hàng có ba món, bốn thao tác sai từ bên ngoài đều bị chặn ở cửa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/02-cart.png)

**Kỹ thuật đóng gói được dùng ở đâu:**

| Kỹ thuật | Chỗ dùng trong ví dụ | Xem lại |
| :--- | :--- | :--- |
| Thuộc tính `private`, hằng số `private static final` | `owner`, `items`, `checkedOut`, `MAX_ITEMS` | [mục 3](#3-access-modifiers) |
| Constructor kiểm tra dữ liệu | `ShoppingCart(owner)` từ chối chủ giỏ rỗng | [mục 4.6](#46-lưu-ý-về-getter-và-setter) |
| Chỉ có getter, không có setter | `getOwner()`, không có `setOwner()` hay `setItems()` | [mục 4.6](#46-lưu-ý-về-getter-và-setter) |
| Getter tính toán | `getTotal()` tính từ danh sách, không lưu thuộc tính `total` | [mục 4.7](#47-getter-setter-giúp-thay-đổi-cách-lưu-trữ-bên-trong) |
| Phương thức nghiệp vụ thay cho setter | `addItem()`, `removeItem()`, `checkout()` | [mục 5](#5-phương-thức-nghiệp-vụ) |
| Phương thức hỗ trợ `private` | `ensureNotCheckedOut()` dùng chung cho nhiều phương thức, bên ngoài không cần biết | [mục 1.3](#13-đóng-gói-trong-java) |
| Trả về bản chỉ đọc | `getItems()` trả `Collections.unmodifiableList`, gọi `clear()` bị chặn | [mục 6.1](#61-vấn-đề-khi-getter-trả-về-đối-tượng-bên-trong) |
| Lớp bất biến bằng `record` | `CartItem` có compact constructor kiểm tra dữ liệu, không ai sửa được món sau khi tạo | [mục 7.2](#72-record-java-16-trở-lên) |

> [!TIP]
> Vì `CartItem` là bất biến, danh sách chỉ đọc trả ra từ `getItems()` là **an toàn hoàn toàn**: bên ngoài không thêm bớt được món, cũng không sửa được giá hay số lượng của từng món. Nếu `CartItem` là lớp thường có setter thì vẫn còn lỗ hổng như lưu ý ở mục 6.1.

### Checklist thiết kế một lớp đóng gói tốt

- [ ] Đã viết ra **bất biến** của lớp chưa?
- [ ] Mọi thuộc tính đều `private`? Thuộc tính không đổi sau khi tạo đã `final` chưa?
- [ ] Constructor có **kiểm tra dữ liệu** để không tạo ra đối tượng sai ngay từ đầu?
- [ ] Chỉ cung cấp getter cho dữ liệu bên ngoài **thật sự cần đọc**?
- [ ] Đã thay setter tùy ý bằng **phương thức nghiệp vụ** có ý nghĩa (`deposit`, `addItem`) chưa?
- [ ] Setter (nếu có) có kiểm tra dữ liệu không?
- [ ] Thuộc tính là mảng, `List`, đối tượng có thể sửa: đã **sao chép phòng vệ** hoặc trả **bản chỉ đọc** chưa?
- [ ] Phương thức chỉ dùng nội bộ đã để `private` chưa?
- [ ] Lớp có thể làm **bất biến** được không? Nếu được, ưu tiên `final class` hoặc `record`.

---

## 9. Đóng gói ở mức package và module

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đóng gói không chỉ áp dụng cho thuộc tính trong một lớp mà còn ở mức lớn hơn:

| Mức | Cách đóng gói |
| :--- | :--- |
| **Lớp** | Thuộc tính và phương thức nội bộ để `private` |
| **Package** | Lớp chỉ phục vụ cài đặt bên trong để `default` (không ghi `public`), chỉ lớp đóng vai trò "cửa giao tiếp" mới `public` |
| **Module** (Java 9+, JPMS) | Chỉ các package ghi trong `exports` mới dùng được từ module khác, các package còn lại bị giấu dù có lớp `public` |

Ví dụ file `module-info.java`:

```java
module com.shop {
    exports com.shop.api;
}
```

Module `com.shop` chỉ cho bên ngoài dùng package `com.shop.api`, các package như `com.shop.internal` được giấu hoàn toàn.

```mermaid
flowchart LR
    X["Module khác<br/>(code của người dùng thư viện)"]
    subgraph M["module com.shop"]
        subgraph A["package com.shop.api (được exports)"]
            S["public class OrderService"]
        end
        subgraph I["package com.shop.internal (không exports)"]
            R["public class PriceCalculator"]
        end
        S --> R
    end
    X --> S
    X -. "lỗi biên dịch dù lớp là public" .-> R
```

Ba mức đóng gói lồng nhau giống búp bê Nga: **module** giấu package, **package** giấu lớp `default`, **lớp** giấu thành viên `private`.

---

## 10. Đóng gói và Reflection

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Reflection là cơ chế cho phép chương trình đọc và thao tác với lớp, thuộc tính, phương thức **lúc đang chạy**. Với Reflection, có thể truy cập cả thuộc tính `private` bằng `setAccessible(true)`:

```java
import java.lang.reflect.Field;

class Secret {
    private String password = "123456";
}

public class Main {
    public static void main(String[] args) throws Exception {
        Secret s = new Secret();
        Field field = Secret.class.getDeclaredField("password");
        field.setAccessible(true);
        System.out.println(field.get(s));
        field.set(s, "hacked");
        System.out.println(field.get(s));
    }
}
```

**Kết quả:**

```text
123456
hacked
```

**Giải thích:**

- `private` là cơ chế **kiểm soát lúc biên dịch** để bảo vệ thiết kế, **không phải cơ chế bảo mật tuyệt đối**.
- Các framework như Spring, Hibernate dùng Reflection để gán giá trị cho thuộc tính `private`.
- Từ Java 9, nếu lớp nằm trong module không mở (`opens`) package cho bên ngoài thì `setAccessible(true)` bị chặn và ném `InaccessibleObjectException`.

> [!CAUTION]
> Không lưu dữ liệu nhạy cảm như mật khẩu dạng chữ thô trong đối tượng với suy nghĩ `private` là đủ an toàn.

---

## 11. Encapsulation, Data Hiding và Abstraction

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Khái niệm | Tập trung vào | Thực hiện bằng | Trả lời câu hỏi |
| :--- | :--- | :--- | :--- |
| **Encapsulation** (đóng gói) | Gom dữ liệu và phương thức vào một lớp, kiểm soát cách truy cập | Access modifier, getter, setter, phương thức nghiệp vụ | Dữ liệu được bảo vệ thế nào? |
| **Data Hiding** (che giấu dữ liệu) | Một phần của đóng gói: giấu dữ liệu để bên ngoài không thấy, không chạm được | `private` | Ai được thấy dữ liệu? |
| **Abstraction** (trừu tượng) | Chỉ công khai những gì đối tượng làm được, giấu cách làm | `abstract class`, `interface` | Đối tượng làm được gì? |

> [!TIP]
> **Ví dụ chiếc xe máy:** trừu tượng là người lái chỉ cần biết vặn ga thì xe chạy, bóp phanh thì xe dừng. Đóng gói là động cơ được bọc kín trong vỏ máy để người lái không tự chỉnh từng bộ phận bên trong. Trừu tượng quyết định **cái gì được công khai**, đóng gói đảm bảo **phần còn lại được giấu kỹ**. Tính trừu tượng có [bài riêng](./07-abstract-class.md).

---

## 12. Lợi ích của tính đóng gói

| # | Lợi ích | Ý nghĩa |
| :---: | :--- | :--- |
| 1 | **Data Hiding** (che giấu dữ liệu) | Dữ liệu và chi tiết xử lý được giấu, bên ngoài chỉ thấy phương thức cần thiết |
| 2 | **Data Integrity** (toàn vẹn dữ liệu) | Mọi thay đổi đi qua phương thức có kiểm tra, bất biến của lớp luôn đúng |
| 3 | **Controlled Access** (kiểm soát truy cập) | Lớp tự quyết định thuộc tính nào được đọc, được ghi và ghi theo điều kiện gì |
| 4 | **Maintainability** (dễ bảo trì) | Sửa quy tắc chỉ cần sửa một chỗ trong lớp thay vì tìm khắp chương trình |
| 5 | **Flexibility** (linh hoạt) | Đổi cách lưu trữ bên trong mà code bên ngoài không cần sửa |
| 6 | **Loose Coupling** (giảm phụ thuộc) | Các lớp chỉ làm việc qua phương thức công khai, không phụ thuộc chi tiết của nhau |
| 7 | **Reusability, Testability** (dễ tái sử dụng, kiểm thử) | Mỗi lớp là một khối độc lập, giao tiếp rõ ràng nên dễ dùng lại và dễ viết test |

---

## 13. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Khai báo thuộc tính `public` cho nhanh | Bên ngoài gán được giá trị sai, không có cách nào chặn |
| 2 | Setter không kiểm tra, hoặc constructor gán thẳng dù setter có kiểm tra | Đối tượng vẫn được tạo hoặc bị sửa thành trạng thái sai |
| 3 | Quên `this` (viết `age = age`) | Thuộc tính không được gán |
| 4 | Tự động sinh getter, setter cho mọi thuộc tính | Lộ cả dữ liệu không nên cho sửa |
| 5 | Getter trả về trực tiếp `List` hoặc mảng bên trong | Bên ngoài sửa được dữ liệu, dùng bản chỉ đọc hoặc bản sao |
| 6 | Constructor, setter gán thẳng mảng hoặc `List` nhận từ bên ngoài | Bên ngoài vẫn giữ tham chiếu và sửa được, phải sao chép phòng vệ |
| 7 | Nghĩ `final` là đủ để dữ liệu không đổi | `final` chỉ khóa tham chiếu, phần tử bên trong vẫn sửa được |
| 8 | Đặt logic nghiệp vụ bên ngoài lớp (get, xử lý, rồi set) | Vi phạm Tell, Don't Ask, logic bị lặp và dễ quên kiểm tra |
| 9 | Viết từ khóa `default` trước thuộc tính để khai báo mức `default` | Lỗi biên dịch, cách đúng là không ghi access modifier nào |
| 10 | Đặt tên getter, setter sai quy ước JavaBeans | Framework như Spring, Jackson không nhận ra thuộc tính |
| 11 | Gọi `s.toUpperCase();` mà không gán lại | Chuỗi gốc không đổi vì `String` bất biến, phải viết `s = s.toUpperCase();` |
| 12 | Dùng `clone()` cho mảng hai chiều hoặc danh sách đối tượng có thể sửa rồi nghĩ đã an toàn | Chỉ là sao chép nông, phần tử bên trong vẫn dùng chung, cần sao chép sâu |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - Đóng gói = **gom dữ liệu + phương thức** vào lớp và **giấu dữ liệu**, mục tiêu là giữ **bất biến của lớp**.
> - Thực hiện: thuộc tính `private` + phương thức `public` có kiểm tra.
> - Access modifier từ hẹp đến rộng: `private` → `default` → `protected` → `public`, luôn **bắt đầu từ hẹp nhất**.
> - `private` xét **theo lớp**, không theo đối tượng. `protected` khác package chỉ truy cập được **qua kế thừa**.
> - Setter phải **kiểm tra dữ liệu**, constructor cũng phải kiểm tra.
> - Ưu tiên **phương thức nghiệp vụ** (Tell, Don't Ask) thay cho setter tùy ý.
> - Getter, setter cho phép **đổi cách lưu trữ bên trong** mà không ảnh hưởng code bên ngoài, getter có thể **tính toán** thay vì trả thuộc tính.
> - Thuộc tính kiểu tham chiếu: **sao chép phòng vệ** khi nhận vào và trả ra, `final` **không** đồng nghĩa với bất biến.
> - Lớp bất biến: lớp `final`, thuộc tính `private final`, không setter, trả về đối tượng mới. `record` (Java 16+) là cách viết nhanh.
> - `private` không phải bảo mật tuyệt đối, Reflection vẫn truy cập được.

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 15.1. Dễ: Đoán kết quả: khóa cửa trước, quên cửa sau

Thuộc tính đã `private` và `final`. Lớp này đã an toàn chưa? Viết ra kết quả trước khi mở lời giải.

```java
import java.util.ArrayList;
import java.util.List;

class Team {
    private final List<String> members;

    Team(List<String> members) {
        this.members = members;
    }

    List<String> getMembers() {
        return members;
    }

    int size() {
        return members.size();
    }
}

public class Main {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("An", "Binh"));
        Team team = new Team(names);

        names.add("Chi");
        System.out.println(team.size());

        team.getMembers().clear();
        System.out.println(team.size());
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`final` chỉ cấm biến `members` trỏ sang danh sách khác. Có bao nhiêu nơi đang cầm tham chiếu tới **cùng** danh sách đó?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
3
0
```

Danh sách bên trong bị sửa từ hai hướng: qua biến `names` đã đưa vào constructor, và qua getter. Sửa bằng cách chép ở cả hai cửa ([mục 6.2](#62-sao-chép-phòng-vệ-defensive-copy)):

```java
Team(List<String> members) {
    this.members = List.copyOf(members);     // chép lúc nhận vào
}

List<String> getMembers() {
    return members;                          // bản chép này không sửa được, trả ra yên tâm
}
```

</details>

### 15.2. Vừa: Nhiệt kế không cho giá trị vô lý

Viết lớp `Thermometer` lưu nhiệt độ theo độ C. Không vật nào lạnh hơn -273.15 độ C, nên giá trị nhỏ hơn phải bị từ chối bằng `IllegalArgumentException`. Cho đọc theo cả độ C lẫn độ F (`F = C * 9 / 5 + 32`), nhưng bên trong chỉ lưu **một** số.

**Kết quả cần in ra** khi tạo nhiệt kế 25 độ, đọc hai kiểu, rồi thử đặt -300:

```text
25.0 C, 77.0 F
Error: Too cold: -300.0
Still 25.0 C
```

<details>
<summary><b>Gợi ý</b></summary>

Constructor và setter cần cùng một phép kiểm tra. Đừng chép hai lần, hãy cho constructor gọi setter hoặc gọi chung một phương thức `private`. Độ F không cần thuộc tính riêng: tính ra lúc có người hỏi.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Thermometer {
    private static final double ABSOLUTE_ZERO = -273.15;

    private double celsius;

    Thermometer(double celsius) {
        this.celsius = check(celsius);
    }

    void setCelsius(double celsius) {
        this.celsius = check(celsius);
    }

    double getCelsius() {
        return celsius;
    }

    double getFahrenheit() {
        return celsius * 9 / 5 + 32;
    }

    private static double check(double value) {
        if (value < ABSOLUTE_ZERO) {
            throw new IllegalArgumentException("Too cold: " + value);
        }
        return value;
    }
}

public class Main {
    public static void main(String[] args) {
        Thermometer t = new Thermometer(25);
        System.out.println(t.getCelsius() + " C, " + t.getFahrenheit() + " F");
        try {
            t.setCelsius(-300);
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }
        System.out.println("Still " + t.getCelsius() + " C");
    }
}
```

Nếu lưu cả độ C lẫn độ F thành hai thuộc tính thì sẽ có ngày sửa cái này mà quên cái kia, và nhiệt kế nói hai nhiệt độ khác nhau. Thứ gì **tính ra được** thì đừng lưu.

</details>

### 15.3. Khó: Tài khoản có nhật ký

Viết lớp `BankAccount` có số dư và **lịch sử giao dịch**. Yêu cầu:

- Gửi và rút phải có số tiền dương. Rút quá số dư thì báo lỗi và **không ghi** vào lịch sử.
- Không có `setBalance`.
- Bên ngoài xem được lịch sử nhưng không sửa được.

**Kết quả cần in ra** khi gửi 500, rút 200, rút 1000, rồi thử xóa lịch sử từ bên ngoài:

```text
Error: Need 1000, have 300
300 [+500, -200]
Error: history is read-only
```

<details>
<summary><b>Gợi ý</b></summary>

Thứ tự trong `withdraw`: kiểm tra trước, đổi số dư và ghi lịch sử sau. Trả lịch sử bằng `Collections.unmodifiableList(history)` hoặc `List.copyOf(history)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class BankAccount {
    private long balance;
    private final List<String> history = new ArrayList<>();

    void deposit(long amount) {
        requirePositive(amount);
        balance += amount;
        history.add("+" + amount);
    }

    void withdraw(long amount) {
        requirePositive(amount);
        if (amount > balance) {
            throw new IllegalStateException("Need " + amount + ", have " + balance);
        }
        balance -= amount;
        history.add("-" + amount);
    }

    long getBalance() {
        return balance;
    }

    List<String> getHistory() {
        return Collections.unmodifiableList(history);
    }

    private static void requirePositive(long amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
    }
}

public class Main {
    public static void main(String[] args) {
        BankAccount account = new BankAccount();
        account.deposit(500);
        account.withdraw(200);
        try {
            account.withdraw(1000);
        } catch (IllegalStateException e) {
            System.out.println("Error: " + e.getMessage());
        }
        System.out.println(account.getBalance() + " " + account.getHistory());
        try {
            account.getHistory().clear();
        } catch (UnsupportedOperationException e) {
            System.out.println("Error: history is read-only");
        }
    }
}
```

Bất biến của lớp này là: **số dư luôn bằng tổng các dòng trong lịch sử**. Vì hai thứ chỉ được đổi cùng nhau, bên trong `deposit` và `withdraw`, nên bất biến không bao giờ hỏng. Có thêm `setBalance` là mất ngay điều này.

</details>

---

## 16. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Khái niệm

<details>
<summary><b>Câu 1:</b> Tính đóng gói (Encapsulation) là gì?</summary>

Là kỹ thuật gom thuộc tính và các phương thức xử lý dữ liệu đó vào cùng một lớp, đồng thời hạn chế bên ngoài truy cập trực tiếp vào dữ liệu và chi tiết triển khai bên trong của đối tượng.

</details>

<details>
<summary><b>Câu 2:</b> Trong Java, tính đóng gói thường được thực hiện bằng cách nào?</summary>

Khai báo thuộc tính là `private` và cung cấp các phương thức `public` như getter, setter hoặc phương thức nghiệp vụ để truy cập và thay đổi dữ liệu có kiểm soát.

</details>

<details>
<summary><b>Câu 3:</b> Bất biến của lớp (class invariant) là gì và đóng gói giúp gì cho nó?</summary>

Là điều kiện luôn phải đúng với mọi đối tượng của lớp, ví dụ số dư không âm. Đóng gói đảm bảo mọi thay đổi đều đi qua phương thức có kiểm tra nên không có cách nào từ bên ngoài làm bất biến bị phá vỡ.

</details>

<details>
<summary><b>Câu 4:</b> Nếu ở lớp khác viết <code>student.age = 20</code> trong khi <code>age</code> là <code>private</code> thì chuyện gì xảy ra?</summary>

Chương trình không biên dịch được và báo lỗi `age has private access in Student`, muốn thay đổi phải gọi `setAge()`.

</details>

### Access modifiers

<details>
<summary><b>Câu 5:</b> Java có mấy mức truy cập cho thành viên của lớp, kể tên theo thứ tự từ hẹp đến rộng?</summary>

Có bốn mức là `private`, `default`, `protected` và `public`.

</details>

<details>
<summary><b>Câu 6:</b> Thành viên không ghi access modifier (<code>default</code>) được truy cập ở đâu?</summary>

Chỉ trong cùng lớp và các lớp cùng package. Mức này còn gọi là package-private và không được viết từ khóa `default` trước thành viên của lớp.

</details>

<details>
<summary><b>Câu 7:</b> <code>protected</code> khác <code>default</code> ở điểm nào?</summary>

`protected` cho phép thêm lớp con ở package khác truy cập thông qua kế thừa, còn `default` thì không.

</details>

<details>
<summary><b>Câu 8:</b> <code>private</code> giới hạn truy cập theo lớp hay theo đối tượng?</summary>

Theo lớp. Mọi code nằm trong lớp đều truy cập được thành viên `private` của bất kỳ đối tượng nào cùng lớp, ví dụ `this.balance > other.balance` trong lớp `Account`.

</details>

<details>
<summary><b>Câu 9:</b> Lớp top-level được phép dùng những access modifier nào?</summary>

Chỉ `public` hoặc `default`, không được dùng `private` hay `protected`. Mỗi file `.java` có tối đa một lớp `public` top-level và tên file phải trùng tên lớp đó.

</details>

### Getter, setter và phương thức nghiệp vụ

<details>
<summary><b>Câu 10:</b> Getter là gì và với thuộc tính kiểu <code>boolean</code> thì đặt tên thế nào?</summary>

Getter là phương thức trả về giá trị của thuộc tính và không nhận tham số. Với kiểu `boolean` thường dùng tiền tố `is`, ví dụ `isActive()`.

</details>

<details>
<summary><b>Câu 11:</b> Setter thường có kiểu trả về gì và ngoài việc gán giá trị còn có vai trò gì?</summary>

Setter thường có kiểu trả về `void` và còn dùng để kiểm tra tính hợp lệ của dữ liệu trước khi gán cho thuộc tính.

</details>

<details>
<summary><b>Câu 12:</b> Trong câu lệnh <code>this.age = age</code>, từ khóa <code>this</code> dùng để làm gì?</summary>

`this` đại diện cho đối tượng hiện tại, giúp phân biệt thuộc tính `this.age` với tham số `age` trùng tên. Nếu bỏ `this` thì tham số tự gán cho chính nó và thuộc tính không thay đổi.

</details>

<details>
<summary><b>Câu 13:</b> Có bắt buộc mọi thuộc tính <code>private</code> đều phải có cả getter và setter không?</summary>

Không, chỉ cung cấp khi cần thiết, ví dụ chỉ có getter mà không có setter để thuộc tính chỉ đọc được từ bên ngoài.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao constructor nên gọi lại setter hoặc dùng chung logic kiểm tra?</summary>

Vì nếu constructor gán thẳng giá trị thì đối tượng vẫn có thể được tạo ra với trạng thái sai ngay từ đầu. Nếu lớp cho phép kế thừa thì nên dùng phương thức kiểm tra `private` hoặc setter `final` để lớp con không ghi đè được.

</details>

<details>
<summary><b>Câu 15:</b> Quy ước JavaBeans là gì và vì sao nên tuân theo?</summary>

Là quy ước đặt tên `getXxx()`, `isXxx()`, `setXxx()` cho thuộc tính `private`, kèm constructor không tham số. Nên tuân theo vì nhiều framework như Spring, Hibernate, Jackson dựa vào quy ước này để tự động đọc và ghi thuộc tính.

</details>

<details>
<summary><b>Câu 16:</b> Trong lớp <code>BankAccount</code>, vì sao không nên cung cấp <code>setBalance()</code>?</summary>

Vì bên ngoài có thể đặt số dư bất kỳ mà không qua các bước kiểm tra khi nạp và rút tiền. Dùng `deposit()` và `withdraw()` giúp lớp kiểm soát từng thao tác.

</details>

<details>
<summary><b>Câu 17:</b> Trong ví dụ <code>BankAccount</code>, gọi <code>withdraw(-100)</code> và rút quá số dư khác nhau thế nào?</summary>

`withdraw(-100)` ném `IllegalArgumentException` vì số tiền không hợp lệ. Rút số tiền dương lớn hơn số dư thì ném `IllegalStateException` vì không đủ tiền. Cả hai trường hợp đều không làm thay đổi số dư.

</details>

<details>
<summary><b>Câu 18:</b> Nguyên tắc "Tell, Don't Ask" là gì?</summary>

Là yêu cầu đối tượng tự thực hiện hành động thay vì lấy dữ liệu của nó ra xử lý rồi gán ngược lại, ví dụ gọi `acc.withdraw(200)` thay vì tự kiểm tra `getBalance()` rồi gọi `setBalance()`.

</details>

<details>
<summary><b>Câu 19:</b> Getter, setter giúp thay đổi cách lưu trữ bên trong của lớp như thế nào? Cho ví dụ.</summary>

Bên ngoài chỉ gọi phương thức nên không phụ thuộc vào thuộc tính thật sự được lưu. Ví dụ lớp `Temperature` công khai `getCelsius()`, `setCelsius()`, `getFahrenheit()` nhưng bên trong lưu `kelvin`, đổi cách lưu chỉ cần sửa trong lớp, code bên ngoài giữ nguyên. Nếu để `public double celsius` thì đổi cách lưu sẽ phải sửa mọi chỗ dùng.

</details>

### Thuộc tính kiểu tham chiếu và lớp bất biến

<details>
<summary><b>Câu 20:</b> Getter trả về trực tiếp một thuộc tính kiểu <code>List</code> thì có vấn đề gì?</summary>

Bên ngoài có thể thêm, xóa hay sửa phần tử của `List` bên trong đối tượng mà không qua kiểm soát. Cần trả về bản sao độc lập (`new ArrayList<>(...)`, `List.copyOf(...)`) hoặc bản chỉ đọc `Collections.unmodifiableList(...)`, lưu ý bản chỉ đọc vẫn liên kết với danh sách gốc.

</details>

<details>
<summary><b>Câu 21:</b> Sao chép phòng vệ (defensive copy) là gì?</summary>

Là kỹ thuật tạo bản sao của đối tượng có thể thay đổi (mảng, `List`...) khi nhận vào qua constructor, setter và khi trả ra qua getter, để bên trong và bên ngoài không dùng chung một đối tượng.

</details>

<details>
<summary><b>Câu 22:</b> Khai báo <code>private final int[] scores</code> thì các phần tử của mảng có còn thay đổi được không?</summary>

Có. `final` chỉ ngăn gán mảng khác cho `scores`. Nếu bên ngoài giữ tham chiếu đến mảng (do truyền vào qua constructor, setter hoặc lấy ra qua getter mà không sao chép) thì vẫn sửa được từng phần tử, vì vậy cần sao chép phòng vệ.

</details>

<details>
<summary><b>Câu 23:</b> Sao chép nông khác sao chép sâu thế nào?</summary>

Sao chép nông chỉ tạo mảng hoặc danh sách mới chứa cùng các phần tử, sao chép sâu sao chép thêm từng phần tử bên trong. Với `int[]` hay `List<String>` thì sao chép nông là đủ, còn với `int[][]` hay `List<Student>` thì cần sao chép sâu.

</details>

<details>
<summary><b>Câu 24:</b> Lớp bất biến là gì và được tạo như thế nào?</summary>

Là lớp mà đối tượng sau khi tạo không thể thay đổi trạng thái. Cách tạo: khai báo lớp `final` (hoặc constructor `private` kèm phương thức `static` tạo đối tượng), thuộc tính `private final`, không có setter, sao chép phòng vệ thuộc tính có thể thay đổi, và trả về đối tượng mới khi cần "thay đổi". Ví dụ lớp `String`.

</details>

<details>
<summary><b>Câu 25:</b> <code>record</code> trong Java là gì và liên quan gì đến đóng gói?</summary>

`record` (từ Java 16) là cú pháp ngắn gọn để tạo lớp bất biến chứa dữ liệu. Java tự sinh thuộc tính `private final`, constructor, phương thức đọc, `equals()`, `hashCode()`, `toString()` và không có setter. Có thể kiểm tra dữ liệu trong compact constructor.

</details>

<details>
<summary><b>Câu 26:</b> Thuộc tính <code>private final List&lt;String&gt; students</code> mà getter viết <code>return students;</code> thì có an toàn không?</summary>

Không. `private` chỉ chặn truy cập biến, `final` chỉ chặn gán biến sang danh sách khác, còn getter trả về tham chiếu tới chính danh sách bên trong, nên bên ngoài vẫn thêm, xóa phần tử được mà không đi qua phương thức kiểm tra của lớp. Phải trả về bản chỉ đọc hoặc bản sao.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao gọi <code>s.toUpperCase();</code> xong in <code>s</code> vẫn là chữ thường?</summary>

Vì `String` là lớp bất biến, `toUpperCase()` không sửa đối tượng `s` mà trả về một chuỗi mới. Phải gán lại kết quả: `s = s.toUpperCase();`.

</details>

### Mở rộng

<details>
<summary><b>Câu 28:</b> Reflection có truy cập được thuộc tính <code>private</code> không?</summary>

Có, dùng `setAccessible(true)` là đọc và ghi được thuộc tính `private`. Vì vậy `private` chỉ là cơ chế kiểm soát lúc biên dịch chứ không phải bảo mật tuyệt đối. Từ Java 9, module không mở package sẽ chặn việc này bằng `InaccessibleObjectException`.

</details>

<details>
<summary><b>Câu 29:</b> Encapsulation khác Abstraction ở điểm nào?</summary>

Encapsulation tập trung vào giấu và bảo vệ dữ liệu bên trong bằng access modifier. Abstraction tập trung vào chỉ công khai những gì đối tượng làm được và giấu cách làm, thường thực hiện bằng `abstract class` và `interface`.

</details>

<details>
<summary><b>Câu 30:</b> Tính đóng gói mang lại những lợi ích nào?</summary>

Che giấu dữ liệu, đảm bảo toàn vẹn dữ liệu, kiểm soát quyền truy cập, dễ bảo trì, linh hoạt khi thay đổi cài đặt bên trong, giảm sự phụ thuộc giữa các lớp, dễ tái sử dụng và kiểm thử.

</details>

---

| [« Bài 1: Lớp và đối tượng](./01-class-and-object.md) | [Về đầu trang](#bài-2-tính-đóng-gói-encapsulation) | [Bài 3: Tính kế thừa »](./03-inheritance.md) |
| :--- | :---: | ---: |
