# Class và Object trong Java

> **SESSION 1 · Java Core · OOP**
>
> Lớp (class) và đối tượng (object) là nền móng của lập trình hướng đối tượng. Mọi chủ đề phía sau như đóng gói, kế thừa, đa hình hay trừu tượng đều xây dựng trên hai khái niệm này.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt lớp và đối tượng, hiểu ba đặc điểm của một đối tượng
- [x] Khai báo lớp, tạo đối tượng và hiểu chuyện gì xảy ra khi gọi `new`
- [x] Cách Java lưu đối tượng trong bộ nhớ (stack, heap, tham chiếu, `null`)
- [x] Constructor, `this`, thành viên `static`, giá trị mặc định
- [x] `toString()`, `equals()` và các lỗi hay gặp khi phỏng vấn

---

## Mục lục

1. [Khái niệm](#1-khái-niệm)
2. [Khai báo lớp](#2-khai-báo-lớp)
3. [Tạo và sử dụng đối tượng](#3-tạo-và-sử-dụng-đối-tượng)
4. [Biến tham chiếu và bộ nhớ](#4-biến-tham-chiếu-và-bộ-nhớ)
5. [Constructor](#5-constructor)
6. [Giá trị mặc định](#6-giá-trị-mặc-định)
7. [Thành viên instance và static](#7-thành-viên-instance-và-static)
8. [Từ khóa this](#8-từ-khóa-this)
9. [toString() và equals()](#9-tostring-và-equals)
10. [So sánh lớp và đối tượng](#10-so-sánh-lớp-và-đối-tượng)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

> [!NOTE]
> **Cách chạy thử code:** hầu hết ví dụ đều có `public class Main`, và một số tên lớp như `Point` xuất hiện ở nhiều mục. Mỗi ví dụ nên lưu thành một file `Main.java` riêng, đặt trong thư mục riêng. Ví dụ nào dùng lại lớp `Car` ở mục 2.3 thì chép lớp `Car` vào chung file với `Main`.

---

## 1. Khái niệm

### 1.1. Lớp (Class)

Lớp là **bản thiết kế (khuôn mẫu)** mô tả một loại đối tượng sẽ có những dữ liệu gì và làm được những việc gì. Bản thân lớp chỉ là bản mô tả, chưa phải là một thứ cụ thể tồn tại trong bộ nhớ để sử dụng.

### 1.2. Đối tượng (Object)

Đối tượng là **một thực thể cụ thể được tạo ra từ lớp**, còn gọi là thể hiện (instance) của lớp. Mỗi đối tượng có vùng nhớ riêng để lưu dữ liệu của chính nó, nên từ một lớp có thể tạo ra rất nhiều đối tượng khác nhau.

> [!TIP]
> **Hình dung dễ nhớ:** lớp giống **bản vẽ thiết kế ngôi nhà**, ghi rõ nhà có mấy phòng, cửa ở đâu, sơn màu gì, nhưng không ai ở được trong bản vẽ. Từ một bản vẽ có thể xây **nhiều ngôi nhà thật** (đối tượng), mỗi nhà có địa chỉ riêng, sơn màu khác nhau, sửa nhà này không ảnh hưởng nhà kia.

```mermaid
flowchart LR
    C["Lớp Car<br/>(bản thiết kế)"] -->|new Car| O1["car1<br/>Toyota, Red, 50"]
    C -->|new Car| O2["car2<br/>Honda, Black, 70"]
    C -->|new Car| O3["car3<br/>..."]
```

### 1.3. Ba đặc điểm của một đối tượng

| Đặc điểm | Ý nghĩa | Ví dụ với chiếc xe |
| :--- | :--- | :--- |
| **Trạng thái** (state) | Dữ liệu của đối tượng tại một thời điểm, lưu trong **thuộc tính** (field) | Hãng Toyota, màu đỏ, tốc độ 50 km/h |
| **Hành vi** (behavior) | Những việc đối tượng làm được, viết thành **phương thức** (method) | Tăng tốc, phanh, hiển thị thông tin |
| **Định danh** (identity) | Mỗi đối tượng là một thực thể riêng biệt trong bộ nhớ | Hai xe cùng hãng, cùng màu, cùng tốc độ vẫn là hai xe khác nhau |

---

## 2. Khai báo lớp

### 2.1. Cú pháp

Lớp được khai báo bằng từ khóa `class`, theo sau là tên lớp và phần thân trong cặp ngoặc nhọn:

```java
class TenLop {
    kieuDuLieu thuocTinh;

    TenLop() {
    }

    kieuTraVe phuongThuc() {
    }
}
```

| Thành phần | Vai trò |
| :--- | :--- |
| **Thuộc tính** (field, instance variable) | Biến khai báo trong lớp, nằm ngoài mọi phương thức, lưu trạng thái của từng đối tượng |
| **Constructor** (hàm khởi tạo) | Có tên trùng tên lớp, không có kiểu trả về, tự chạy khi `new` để gán giá trị ban đầu (xem [mục 5](#5-constructor)) |
| **Phương thức** (method) | Khối lệnh thể hiện hành vi, đọc và thay đổi thuộc tính của chính đối tượng đó |

### 2.2. Quy ước đặt tên

| Thành phần | Quy ước | Ví dụ |
| :--- | :--- | :--- |
| Lớp | PascalCase, là danh từ | `Student`, `BankAccount` |
| Thuộc tính | camelCase | `studentName`, `balance` |
| Phương thức | camelCase, thường là động từ | `getBalance()`, `showInfo()` |
| Hằng số (`static final`) | Viết hoa, nối bằng `_` | `MAX_SPEED` |
| File `.java` | Trùng tên lớp `public` duy nhất trong file | `Main.java` chứa `public class Main` |

### 2.3. Ví dụ: lớp Car

```java
class Car {
    String brand;
    String color;
    int speed;

    void accelerate(int amount) {
        speed += amount;
    }

    void showInfo() {
        System.out.println(brand + " - " + color + " - " + speed + " km/h");
    }
}
```

```mermaid
classDiagram
    class Car {
        String brand
        String color
        int speed
        accelerate(int amount) void
        showInfo() void
    }
```

- `brand`, `color`, `speed` là **thuộc tính**.
- `accelerate()` và `showInfo()` là **phương thức**.
- Lớp không khai báo constructor nên Java tự tạo **constructor mặc định** không tham số.

> [!IMPORTANT]
> Để tập trung vào khái niệm lớp và đối tượng, các thuộc tính trong bài để mức truy cập mặc định. Trong thực tế nên khai báo `private` và truy cập qua phương thức, xem bài [Encapsulation](./02-encapsulation.md).

---

## 3. Tạo và sử dụng đối tượng

### 3.1. Chuyện gì xảy ra khi gọi new?

Câu lệnh `Car car1 = new Car();` thực chất gồm **ba bước**:

| Bước | Phần code | Diễn ra |
| :---: | :--- | :--- |
| 1. Khai báo | `Car car1` | Tạo biến tham chiếu `car1` kiểu `Car`, lúc này chưa trỏ tới đối tượng nào |
| 2. Cấp phát | `new` | Xin vùng nhớ mới trên **heap**, gán giá trị mặc định cho thuộc tính (xem [mục 6](#6-giá-trị-mặc-định)) |
| 3. Khởi tạo | `Car()` | Constructor chạy để gán giá trị ban đầu, `new` trả về tham chiếu và gán cho `car1` |

### 3.2. Truy cập thuộc tính và gọi phương thức

Dùng **toán tử dấu chấm** (`.`) để truy cập thuộc tính và gọi phương thức của một đối tượng:

```java
public class Main {
    public static void main(String[] args) {
        Car car1 = new Car();
        car1.brand = "Toyota";
        car1.color = "Red";
        car1.accelerate(50);

        Car car2 = new Car();
        car2.brand = "Honda";
        car2.color = "Black";
        car2.accelerate(30);
        car2.accelerate(40);

        car1.showInfo();
        car2.showInfo();
    }
}
```

**Kết quả:**

```text
Toyota - Red - 50 km/h
Honda - Black - 70 km/h
```

**Giải thích:**

- `car1` và `car2` được tạo từ cùng lớp `Car` nhưng có **dữ liệu hoàn toàn độc lập**.
- Bên trong `accelerate()`, biến `speed` là thuộc tính **của đối tượng đang gọi phương thức**: `car1.accelerate(50)` sửa `speed` của `car1`, còn `car2.accelerate(30)` sửa `speed` của `car2`.

---

## 4. Biến tham chiếu và bộ nhớ

### 4.1. Stack và heap

| Vùng nhớ | Chứa gì | Vòng đời |
| :--- | :--- | :--- |
| **Stack** | Biến cục bộ và tham số của phương thức đang chạy | Mỗi lần gọi phương thức tạo một khung (frame), khung bị xóa khi phương thức kết thúc |
| **Heap** | Tất cả đối tượng tạo bằng `new` | Tồn tại cho đến khi không còn tham chiếu nào trỏ tới và bị bộ thu gom rác dọn đi |

- Biến **kiểu nguyên thủy** (`int`, `double`, `boolean`...) lưu **trực tiếp giá trị**.
- Biến **kiểu lớp** (như `Car car1`) không chứa đối tượng mà chỉ chứa **tham chiếu** ("địa chỉ" của đối tượng trên heap), nên được gọi là **biến tham chiếu**.
- Biến tham chiếu là **biến cục bộ** (như `car1` trong `main`) thì nằm trên **stack**. Nếu nó là **thuộc tính** của một đối tượng khác thì nằm bên trong đối tượng đó trên **heap**.

### 4.2. Gán tham chiếu không tạo bản sao

```java
class Point {
    int x;
    int y;
}

public class Main {
    public static void main(String[] args) {
        Point p1 = new Point();
        p1.x = 1;
        p1.y = 2;

        Point p2 = p1;
        p2.x = 10;

        Point p3 = new Point();
        p3.x = 10;
        p3.y = 2;

        System.out.println(p1.x + " " + p1.y);
        System.out.println(p1 == p2);
        System.out.println(p1 == p3);
    }
}
```

**Kết quả:**

```text
10 2
true
false
```

**Sơ đồ bộ nhớ:**

```text
        STACK                         HEAP
   +-----------+              +----------------+
   | p1  ------+------+-----> | Point          |
   +-----------+      |       |   x = 10       |
   | p2  ------+------+       |   y = 2        |
   +-----------+              +----------------+
   | p3  ------+------------> | Point          |
   +-----------+              |   x = 10       |
                              |   y = 2        |
                              +----------------+
```

**Giải thích:**

- `Point p2 = p1;` chỉ **sao chép tham chiếu**, `p1` và `p2` cùng trỏ tới **một** đối tượng, nên `p2.x = 10` cũng làm `p1.x` thành 10.
- `==` với biến tham chiếu so sánh **hai biến có trỏ tới cùng một đối tượng hay không**: `p1 == p2` là true, còn `p3` là đối tượng khác dù cùng giá trị nên `p1 == p3` là false.

> [!TIP]
> Muốn tạo **bản sao thực sự** thì phải tạo đối tượng mới và sao chép từng thuộc tính, cách thường dùng là **copy constructor** (xem [mục 5.4](#54-copy-constructor)).

### 4.3. Java truyền tham số theo giá trị

> [!IMPORTANT]
> Java **luôn truyền theo giá trị** (pass by value). Với đối tượng, giá trị được truyền là **bản sao của tham chiếu**: phương thức sửa được dữ liệu **bên trong** đối tượng, nhưng không thể làm biến bên ngoài **trỏ sang đối tượng khác**.

```java
class Box {
    int value;
}

public class Main {
    static void change(Box b) {
        b.value = 100;
    }

    static void replace(Box b) {
        b = new Box();
        b.value = 999;
    }

    public static void main(String[] args) {
        Box box = new Box();
        box.value = 1;
        change(box);
        System.out.println(box.value);
        replace(box);
        System.out.println(box.value);
    }
}
```

**Kết quả:**

```text
100
100
```

**Sơ đồ bộ nhớ** bên trong `replace()`, sau lệnh `b = new Box()`:

```text
        STACK                         HEAP
   +-----------+              +----------------+
   | box ------+------------> | Box            |
   +-----------+              |   value = 100  |
   | b   ------+-----+        +----------------+
   +-----------+     |        +----------------+
                     +------> | Box            |
                              |   value = 999  |
                              +----------------+
```

**Giải thích:**

- Trong `change()`, `b` là bản sao tham chiếu nhưng **vẫn trỏ cùng đối tượng** với `box`, nên `b.value = 100` sửa đúng đối tượng đó.
- Trong `replace()`, `b = new Box();` chỉ làm **bản sao `b`** trỏ sang đối tượng mới, `box` bên ngoài vẫn trỏ đối tượng cũ nên vẫn in ra 100.
- Khi `replace()` kết thúc, `b` bị xóa khỏi stack, đối tượng có `value = 999` không còn ai trỏ tới nên trở thành rác.

### 4.4. Giá trị null

Biến tham chiếu mang giá trị `null` nghĩa là **không trỏ tới đối tượng nào**. Gọi phương thức hoặc truy cập thuộc tính qua biến `null` gây lỗi lúc chạy `NullPointerException`. Đoạn trích dưới đây đặt trong `main` (cùng file với lớp `Car`):

```java
Car car = null;
car.showInfo();
```

- Chương trình **vẫn biên dịch được**, nhưng khi chạy tới dòng thứ hai thì ném `NullPointerException`.
- Với tham chiếu có thể là `null`, cần kiểm tra trước khi dùng, ví dụ `if (car != null)`.

### 4.5. Mảng đối tượng

> [!WARNING]
> `new Car[3]` **không** tạo ra ba chiếc xe. Lệnh này chỉ tạo một mảng gồm **ba ô tham chiếu có giá trị `null`**.

```java
public class Main {
    public static void main(String[] args) {
        Car[] cars = new Car[3];
        System.out.println(cars[0]);

        for (int i = 0; i < cars.length; i++) {
            cars[i] = new Car();
            cars[i].brand = "Car " + (i + 1);
        }
        System.out.println(cars[2].brand);
    }
}
```

**Kết quả:**

```text
null
Car 3
```

**Giải thích:**

- Dòng đầu in ra `null` vì `cars[0]` chưa trỏ tới đối tượng nào, nếu lúc đó viết `cars[0].brand = "Toyota";` sẽ gặp `NullPointerException`.
- Sau vòng lặp, mỗi ô đã trỏ tới một đối tượng `Car` riêng nhờ `new Car()`.

### 4.6. Thu gom rác (Garbage Collection)

- Java **không** yêu cầu tự giải phóng bộ nhớ như C/C++.
- Khi một đối tượng **không còn tham chiếu nào trỏ tới** (biến được gán `null`, gán sang đối tượng khác, hoặc ra khỏi phạm vi), đối tượng trở thành rác và **Garbage Collector** của JVM sẽ tự thu hồi vùng nhớ vào một thời điểm nào đó.
- `System.gc()` chỉ là **gợi ý** cho JVM, không bắt buộc JVM chạy thu gom rác ngay.

---

## 5. Constructor

### 5.1. Khái niệm

Constructor là khối lệnh đặc biệt **tự động chạy mỗi khi tạo đối tượng bằng `new`**, dùng để gán giá trị ban đầu cho thuộc tính.

| Đặc điểm | Chi tiết |
| :--- | :--- |
| Tên | Trùng hoàn toàn với tên lớp |
| Kiểu trả về | **Không có**, kể cả `void` |
| Số lần chạy | Một lần cho mỗi đối tượng, đúng lúc đối tượng được tạo |

> [!WARNING]
> Nếu viết `void Car() {}` thì Java coi đó là **một phương thức bình thường** trùng tên lớp, phương thức này **không tự chạy** khi dùng `new`.

### 5.2. Constructor mặc định

- Lớp **không khai báo constructor nào**: trình biên dịch tự thêm constructor mặc định không tham số, không làm gì.
- Lớp **đã khai báo ít nhất một constructor**: Java **không** tự thêm constructor mặc định nữa.

```java
class Book {
    String title;

    Book(String title) {
        this.title = title;
    }
}
```

| Lệnh | Kết quả |
| :--- | :--- |
| `new Book("Java")` | Hợp lệ |
| `new Book()` | Lỗi biên dịch: `constructor Book in class Book cannot be applied to given types` |

Muốn dùng `new Book()` thì phải tự khai báo thêm constructor không tham số.

### 5.3. Nạp chồng constructor và this(...)

Một lớp có thể có **nhiều constructor** với danh sách tham số khác nhau. Để tránh lặp code, constructor này gọi constructor khác của cùng lớp bằng `this(...)`:

```java
class Student {
    String name;
    int age;

    Student() {
        this("Unknown", 18);
    }

    Student(String name) {
        this(name, 18);
    }

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student();
        Student s2 = new Student("An");
        Student s3 = new Student("Binh", 20);
        System.out.println(s1.name + " " + s1.age);
        System.out.println(s2.name + " " + s2.age);
        System.out.println(s3.name + " " + s3.age);
    }
}
```

**Kết quả:**

```text
Unknown 18
An 18
Binh 20
```

**Giải thích:**

- Hai constructor đầu chuyển việc gán giá trị cho constructor đầy đủ tham số qua `this(...)`, logic gán chỉ nằm **ở một chỗ**.
- Java chọn constructor dựa vào **số lượng và kiểu đối số** khi gọi `new`.

> [!WARNING]
> **Quy tắc của `this(...)`:**
> - Phải là **câu lệnh đầu tiên** trong constructor.
> - Các constructor **không được gọi nhau thành vòng tròn** (ví dụ `A()` gọi `this(1)` còn `A(int x)` lại gọi `this()`), nếu không sẽ báo lỗi biên dịch `recursive constructor invocation`.

### 5.4. Copy constructor

Copy constructor nhận vào **một đối tượng cùng lớp** và tạo ra **đối tượng mới** có dữ liệu giống hệt, đây là cách tạo bản sao thực sự:

```java
class Point {
    int x;
    int y;

    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    Point(Point other) {
        this(other.x, other.y);
    }
}

public class Main {
    public static void main(String[] args) {
        Point p1 = new Point(1, 2);
        Point p2 = new Point(p1);
        p2.x = 10;
        System.out.println(p1.x + " " + p2.x);
        System.out.println(p1 == p2);
    }
}
```

**Kết quả:**

```text
1 10
false
```

**Giải thích:**

- `p2` là đối tượng mới sao chép từ `p1`, sửa `p2.x` **không ảnh hưởng** `p1`.
- Nếu thuộc tính là kiểu tham chiếu (mảng, `List`, đối tượng khác), copy constructor cần tạo bản sao cho **cả thuộc tính đó**, nếu chỉ gán tham chiếu thì hai đối tượng vẫn dùng chung dữ liệu bên trong.

---

## 6. Giá trị mặc định

Thuộc tính (cả instance lẫn `static`) và phần tử mảng chưa được gán sẽ tự nhận giá trị mặc định:

| Kiểu dữ liệu | Giá trị mặc định |
| :--- | :---: |
| `byte`, `short`, `int`, `long` | `0` |
| `float`, `double` | `0.0` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| Kiểu tham chiếu (`String`, mảng, lớp...) | `null` |

```java
class Sample {
    int i;
    double d;
    boolean b;
    char c;
    String s;
}

public class Main {
    public static void main(String[] args) {
        Sample obj = new Sample();
        System.out.println(obj.i);
        System.out.println(obj.d);
        System.out.println(obj.b);
        System.out.println((int) obj.c);
        System.out.println(obj.s);
    }
}
```

**Kết quả:**

```text
0
0.0
false
0
null
```

Giá trị `char` mặc định là ký tự có mã 0 (`'\u0000'`), không hiển thị được nên được ép sang `int` để in ra mã số.

> [!WARNING]
> **Biến cục bộ không có giá trị mặc định.** Dùng biến cục bộ trước khi gán sẽ báo lỗi biên dịch `variable x might not have been initialized`.

---

## 7. Thành viên instance và static

### 7.1. Thuộc tính instance và thuộc tính static

| | Thuộc tính instance | Thuộc tính `static` |
| :--- | :--- | :--- |
| Thuộc về | Từng đối tượng | Lớp |
| Số bản | Mỗi đối tượng một bản riêng | Một bản duy nhất, dùng chung |
| Tồn tại khi | Đã tạo đối tượng | Ngay cả khi chưa có đối tượng nào |
| Cách gọi | `doiTuong.thuocTinh` | `TenLop.thuocTinh` |

```java
class Counter {
    static int count = 0;
    int id;

    Counter() {
        count++;
        id = count;
    }

    static int getCount() {
        return count;
    }
}

public class Main {
    public static void main(String[] args) {
        Counter a = new Counter();
        Counter b = new Counter();
        Counter c = new Counter();
        System.out.println(a.id + " " + b.id + " " + c.id);
        System.out.println(Counter.getCount());
    }
}
```

**Kết quả:**

```text
1 2 3
3
```

**Giải thích:**

- Mỗi lần tạo đối tượng, constructor tăng biến dùng chung `count` rồi gán cho `id` **riêng** của đối tượng đó.
- `count` chỉ có một bản nên sau ba lần tạo đối tượng có giá trị 3.
- Thuộc tính `static` cũng có giá trị mặc định, viết `static int count;` (không `= 0`) thì vẫn bắt đầu từ 0.

### 7.2. Hằng số static final

- `static final` là **hằng số của lớp**: một bản dùng chung, không gán lại được sau khi khởi tạo.
- Đặt tên viết hoa và gọi qua tên lớp, ví dụ `static final int MAX_SPEED = 200;` dùng là `Car.MAX_SPEED`, tương tự `Math.PI` của Java.

### 7.3. Phương thức instance và phương thức static

| | Phương thức instance | Phương thức `static` |
| :--- | :--- | :--- |
| Gọi qua | Đối tượng: `car1.showInfo()` | Tên lớp: `Counter.getCount()`, `Math.sqrt(4)` |
| Dùng được `this` | Có | **Không** |
| Truy cập thành viên instance | Có | **Không** truy cập trực tiếp được |

- Nếu trong `getCount()` viết `return id;` thì báo lỗi `non-static variable id cannot be referenced from a static context`.
- Đây cũng là lý do `main` là `static`: JVM gọi được `main` khi **chưa có đối tượng nào**.

> [!TIP]
> Có thể gọi thành viên `static` qua đối tượng (ví dụ `a.count`) nhưng dễ gây hiểu nhầm là mỗi đối tượng có `count` riêng, nên **luôn gọi qua tên lớp** (`Counter.count`).

---

## 8. Từ khóa this

`this` là **tham chiếu tới đối tượng hiện tại**, tức là đối tượng đang gọi phương thức hoặc đang được constructor khởi tạo.

| # | Cách dùng | Ví dụ |
| :---: | :--- | :--- |
| 1 | Phân biệt thuộc tính với tham số trùng tên | `this.name = name;` |
| 2 | Gọi constructor khác trong cùng lớp | `this("Unknown", 18);` (xem [mục 5.3](#53-nạp-chồng-constructor-và-this)) |
| 3 | Truyền chính đối tượng hiện tại làm đối số | `team.addPlayer(this);` |
| 4 | Trả về chính đối tượng để gọi nối tiếp (method chaining) | `return this;` |

**Ví dụ minh họa cách dùng 3 và 4:**

```java
import java.util.ArrayList;
import java.util.List;

class Team {
    List<Player> players = new ArrayList<>();

    void addPlayer(Player p) {
        players.add(p);
    }
}

class Player {
    String name;
    int score;

    Player(String name) {
        this.name = name;
    }

    Player addScore(int points) {
        this.score += points;
        return this;
    }

    void joinTeam(Team team) {
        team.addPlayer(this);
    }
}

public class Main {
    public static void main(String[] args) {
        Team team = new Team();
        Player p = new Player("An");
        p.addScore(10).addScore(5).addScore(3);
        p.joinTeam(team);
        System.out.println(p.score);
        System.out.println(team.players.get(0).name);
        System.out.println(team.players.get(0) == p);
    }
}
```

**Kết quả:**

```text
18
An
true
```

**Giải thích:**

- `addScore()` trả về `this` nên `p.addScore(10)` trả về chính `p`, nhờ đó viết nối tiếp được `.addScore(5).addScore(3)`, tổng điểm là 18.
- Trong `joinTeam()`, `this` chính là `p` nên `team.addPlayer(this)` thêm đúng `p` vào đội, dòng cuối in ra true.

> [!WARNING]
> **Quên `this` khi tham số trùng tên thuộc tính:** lệnh `name = name;` chỉ gán tham số cho chính nó, thuộc tính **không thay đổi**. Trong constructor thì thuộc tính giữ giá trị mặc định, còn trong setter hay phương thức thường thì thuộc tính giữ giá trị cũ. Ngoài ra `this` **không dùng được** trong ngữ cảnh `static`.

---

## 9. toString() và equals()

Mọi lớp đều ngầm kế thừa lớp `Object`, nên mọi đối tượng đều có sẵn `toString()` và `equals()`:

| Phương thức | Hành vi mặc định (chưa ghi đè) |
| :--- | :--- |
| `toString()` | Trả về tên lớp kèm mã băm thập lục phân, ví dụ `Point@1b6d3586` (mã băm khác nhau giữa các đối tượng và các lần chạy) |
| `equals()` | So sánh giống `==`, chỉ true khi hai biến trỏ tới **cùng một đối tượng** |

### 9.1. Ghi đè toString()

```java
class Point {
    int x;
    int y;

    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    @Override
    public String toString() {
        return "Point(" + x + ", " + y + ")";
    }
}

public class Main {
    public static void main(String[] args) {
        Point a = new Point(1, 2);
        Point b = new Point(1, 2);
        System.out.println(a);
        System.out.println(a == b);
        System.out.println(a.equals(b));
    }
}
```

**Kết quả:**

```text
Point(1, 2)
false
false
```

**Giải thích:**

- `System.out.println(a)` tự gọi `a.toString()`, nên in ra `Point(1, 2)`.
- `a` và `b` cùng dữ liệu nhưng là hai đối tượng khác nhau nên `a == b` là false.
- Lớp chưa ghi đè `equals()` nên `a.equals(b)` cũng là false.

### 9.2. Ghi đè equals() và hashCode()

Muốn hai đối tượng cùng dữ liệu được xem là bằng nhau thì ghi đè `equals()`, **đồng thời** ghi đè `hashCode()` để hai đối tượng bằng nhau luôn có cùng mã băm (bắt buộc khi dùng với `HashSet`, `HashMap`):

```java
import java.util.Objects;

class Point {
    int x;
    int y;

    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) {
            return true;
        }
        if (!(o instanceof Point)) {
            return false;
        }
        Point other = (Point) o;
        return x == other.x && y == other.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y);
    }
}

public class Main {
    public static void main(String[] args) {
        Point a = new Point(1, 2);
        Point b = new Point(1, 2);
        System.out.println(a == b);
        System.out.println(a.equals(b));
        System.out.println(a.hashCode() == b.hashCode());
    }
}
```

**Kết quả:**

```text
false
true
true
```

**Giải thích:**

- `a == b` vẫn false vì đó là hai đối tượng khác nhau.
- `equals()` giờ so sánh theo `x` và `y` nên trả về true, và hai đối tượng bằng nhau có cùng `hashCode()`.
- Chi tiết các quy tắc viết `equals()` và `hashCode()` xem bài [Equals và HashCode](./08-equals-and-hashcode.md).

---

## 10. So sánh lớp và đối tượng

| Tiêu chí | Lớp (Class) | Đối tượng (Object) |
| :--- | :--- | :--- |
| **Bản chất** | Bản thiết kế, khuôn mẫu | Thực thể cụ thể tạo từ lớp |
| **Cách tạo** | Khai báo bằng từ khóa `class` | Tạo bằng toán tử `new` |
| **Bộ nhớ** | Không cấp vùng nhớ cho dữ liệu đối tượng | Mỗi đối tượng có vùng nhớ riêng trên heap |
| **Số lượng** | Khai báo một lần | Tạo được nhiều đối tượng từ một lớp |
| **Ví dụ** | `Car` | `car1`, `car2` |

> Lớp trả lời câu hỏi **"đối tượng loại này có gì và làm được gì"**, còn đối tượng là **một cá thể cụ thể** mang dữ liệu thật để chương trình làm việc.

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Khai báo biến tham chiếu nhưng quên `new` rồi gọi phương thức | `NullPointerException` (thuộc tính, phần tử mảng) hoặc lỗi biên dịch chưa khởi tạo (biến cục bộ) |
| 2 | Nghĩ `new Car[3]` tạo ra ba đối tượng `Car` | Mảng chỉ chứa ba tham chiếu `null`, phải `new Car()` cho từng ô |
| 3 | Nghĩ `Point p2 = p1;` tạo ra bản sao | Hai biến cùng trỏ một đối tượng, muốn bản sao thì dùng copy constructor |
| 4 | Dùng `==` để so sánh nội dung hai đối tượng | `==` chỉ so sánh tham chiếu, dùng `equals()` đã ghi đè |
| 5 | Viết kiểu trả về cho constructor (`void Student()`) | Java coi là phương thức thường, không tự chạy khi `new` (và vẫn tự tạo constructor mặc định rỗng nếu lớp không có constructor nào khác) |
| 6 | Đã khai báo constructor có tham số mà vẫn gọi `new TenLop()` | Lỗi biên dịch vì Java không còn tự tạo constructor mặc định |
| 7 | `this(...)` không ở dòng đầu, gọi `this(...)` vòng tròn, hoặc dùng `this` trong `static` | Lỗi biên dịch |
| 8 | Truy cập thuộc tính instance trực tiếp từ `main` hay phương thức `static` | Lỗi biên dịch, phải truy cập qua một đối tượng |
| 9 | Dùng `static` cho dữ liệu riêng của từng đối tượng (ví dụ `static String name`) | Mọi đối tượng dùng chung một giá trị, đối tượng tạo sau ghi đè đối tượng trước |
| 10 | Ghi đè `equals()` nhưng quên `hashCode()` | `HashSet`, `HashMap` hoạt động sai |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Class** là bản thiết kế, **object** là thực thể tạo từ class bằng `new`.
> - `new` = cấp phát trên **heap** + gán giá trị mặc định + chạy **constructor** + trả về **tham chiếu**.
> - Biến kiểu lớp chứa **tham chiếu**, gán `p2 = p1` **không tạo bản sao**.
> - Java **luôn pass by value**, với đối tượng là bản sao của tham chiếu.
> - `new Car[3]` chỉ tạo 3 ô **`null`**.
> - Constructor: trùng tên lớp, **không kiểu trả về**, khai báo constructor bất kỳ thì **mất constructor mặc định**.
> - `this(...)` phải ở **dòng đầu**, không gọi vòng tròn.
> - Thuộc tính có **giá trị mặc định**, biến cục bộ thì **không**.
> - `static` thuộc về **lớp**, dùng chung, không dùng được `this`.
> - `==` so sánh **tham chiếu**, `equals()` mặc định cũng vậy, ghi đè `equals()` thì phải ghi đè cả `hashCode()`.

---

## 13. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Khái niệm và khai báo lớp

<details>
<summary><b>Câu 1:</b> Lớp (class) là gì?</summary>

Là bản thiết kế (khuôn mẫu) mô tả một loại đối tượng gồm những thuộc tính (dữ liệu) và phương thức (hành vi) nào, bản thân lớp chưa phải là thực thể cụ thể để sử dụng.

</details>

<details>
<summary><b>Câu 2:</b> Đối tượng (object) là gì?</summary>

Là một thực thể cụ thể được tạo ra từ lớp, còn gọi là thể hiện (instance) của lớp, có vùng nhớ riêng để lưu dữ liệu của chính nó.

</details>

<details>
<summary><b>Câu 3:</b> Mỗi đối tượng có ba đặc điểm nào?</summary>

Trạng thái (dữ liệu lưu trong thuộc tính), hành vi (các phương thức) và định danh (mỗi đối tượng là một thực thể riêng biệt trong bộ nhớ).

</details>

<details>
<summary><b>Câu 4:</b> Từ một lớp có thể tạo ra bao nhiêu đối tượng?</summary>

Bao nhiêu cũng được (chỉ giới hạn bởi bộ nhớ), mỗi đối tượng có dữ liệu độc lập với các đối tượng khác.

</details>

<details>
<summary><b>Câu 5:</b> Một lớp thường gồm những thành phần nào?</summary>

Thuộc tính (field) để lưu trạng thái, constructor để khởi tạo đối tượng và phương thức (method) để thể hiện hành vi.

</details>

<details>
<summary><b>Câu 6:</b> Quy ước đặt tên lớp, thuộc tính, phương thức và hằng số trong Java như thế nào?</summary>

Tên lớp viết theo PascalCase (ví dụ `BankAccount`), tên thuộc tính và phương thức viết theo camelCase (ví dụ `studentName`, `getBalance()`), hằng số viết hoa toàn bộ và nối bằng dấu gạch dưới (ví dụ `MAX_SPEED`).

</details>

### Tạo đối tượng và bộ nhớ

<details>
<summary><b>Câu 7:</b> Câu lệnh <code>Car car1 = new Car();</code> gồm những bước nào?</summary>

Khai báo biến tham chiếu `car1`, toán tử `new` cấp phát vùng nhớ trên heap và gán giá trị mặc định cho thuộc tính, constructor được gọi để khởi tạo, cuối cùng tham chiếu tới đối tượng được gán cho `car1`.

</details>

<details>
<summary><b>Câu 8:</b> Toán tử dấu chấm (<code>.</code>) dùng để làm gì?</summary>

Dùng để truy cập thuộc tính và gọi phương thức của một đối tượng thông qua biến tham chiếu, ví dụ `car1.brand` hoặc `car1.showInfo()`.

</details>

<details>
<summary><b>Câu 9:</b> Trong ví dụ mục 3.2, vì sao gọi <code>car2.accelerate(40)</code> không làm thay đổi tốc độ của <code>car1</code>?</summary>

Vì mỗi đối tượng có bộ thuộc tính riêng, trong phương thức `accelerate()` biến `speed` là thuộc tính của đối tượng đang gọi, nên chỉ `speed` của `car2` bị thay đổi.

</details>

<details>
<summary><b>Câu 10:</b> Đối tượng và biến tham chiếu được lưu ở đâu trong bộ nhớ?</summary>

Đối tượng tạo bằng `new` nằm trên heap. Biến tham chiếu cục bộ nằm trên stack và chỉ chứa tham chiếu trỏ tới đối tượng trên heap, còn biến tham chiếu là thuộc tính của một đối tượng thì nằm trong đối tượng đó trên heap.

</details>

<details>
<summary><b>Câu 11:</b> Sau lệnh <code>Point p2 = p1;</code> thì có mấy đối tượng <code>Point</code>?</summary>

Vẫn chỉ có một đối tượng, lệnh gán chỉ sao chép tham chiếu nên `p1` và `p2` cùng trỏ tới một đối tượng, sửa qua `p2` thì `p1` cũng thấy thay đổi. Muốn có bản sao thực sự thì dùng copy constructor như `new Point(p1)`.

</details>

<details>
<summary><b>Câu 12:</b> Toán tử <code>==</code> khi dùng với hai biến tham chiếu so sánh điều gì?</summary>

So sánh hai biến có trỏ tới cùng một đối tượng hay không, chứ không so sánh nội dung bên trong đối tượng.

</details>

<details>
<summary><b>Câu 13:</b> Java truyền đối tượng vào phương thức theo tham chiếu hay theo giá trị?</summary>

Theo giá trị, giá trị được truyền là bản sao của tham chiếu nên phương thức sửa được dữ liệu bên trong đối tượng nhưng không làm biến bên ngoài trỏ sang đối tượng khác được.

</details>

<details>
<summary><b>Câu 14:</b> Trong ví dụ <code>Box</code>, vì sao sau khi gọi <code>replace(box)</code> giá trị in ra vẫn là 100?</summary>

Vì lệnh `b = new Box();` chỉ làm bản sao tham chiếu `b` trong phương thức trỏ sang đối tượng mới, biến `box` bên ngoài vẫn trỏ tới đối tượng cũ có `value` là 100.

</details>

<details>
<summary><b>Câu 15:</b> Lệnh <code>Car[] cars = new Car[3];</code> tạo ra bao nhiêu đối tượng <code>Car</code>?</summary>

Không tạo đối tượng `Car` nào, lệnh này chỉ tạo một mảng gồm ba tham chiếu có giá trị `null`, phải dùng `new Car()` cho từng phần tử thì mới có đối tượng.

</details>

<details>
<summary><b>Câu 16:</b> Gọi phương thức qua một biến tham chiếu đang là <code>null</code> thì chuyện gì xảy ra?</summary>

Chương trình vẫn biên dịch được nhưng khi chạy sẽ ném `NullPointerException` vì không có đối tượng nào để gọi phương thức.

</details>

<details>
<summary><b>Câu 17:</b> Khi nào một đối tượng trở thành rác và ai giải phóng vùng nhớ của nó?</summary>

Khi không còn biến tham chiếu nào trỏ tới đối tượng đó, Garbage Collector của JVM sẽ tự động thu hồi vùng nhớ, lập trình viên không cần tự giải phóng.

</details>

### Constructor và giá trị mặc định

<details>
<summary><b>Câu 18:</b> Constructor là gì và có những đặc điểm nào?</summary>

Là khối lệnh được gọi tự động khi tạo đối tượng bằng `new` để khởi tạo thuộc tính, có tên trùng với tên lớp, không có kiểu trả về (kể cả `void`) và chỉ chạy một lần cho mỗi đối tượng.

</details>

<details>
<summary><b>Câu 19:</b> Nếu viết <code>void Student() {}</code> trong lớp <code>Student</code> thì đó có phải constructor không?</summary>

Không, vì có kiểu trả về `void` nên Java coi đó là một phương thức bình thường trùng tên lớp, phương thức này không tự chạy khi dùng `new`.

</details>

<details>
<summary><b>Câu 20:</b> Khi nào Java tự tạo constructor mặc định?</summary>

Chỉ khi lớp không khai báo constructor nào, nếu lớp đã khai báo ít nhất một constructor thì Java không tự tạo constructor mặc định nữa.

</details>

<details>
<summary><b>Câu 21:</b> Lệnh <code>this(...)</code> trong constructor dùng để làm gì và có quy tắc gì?</summary>

Dùng để gọi một constructor khác của cùng lớp nhằm tránh lặp code, lệnh `this(...)` bắt buộc phải là câu lệnh đầu tiên trong constructor và các constructor không được gọi nhau thành vòng tròn.

</details>

<details>
<summary><b>Câu 22:</b> Copy constructor là gì?</summary>

Là constructor nhận vào một đối tượng cùng lớp và tạo ra đối tượng mới có dữ liệu giống hệt, ví dụ `Point(Point other)`, dùng để tạo bản sao thực sự thay vì chỉ sao chép tham chiếu.

</details>

<details>
<summary><b>Câu 23:</b> Giá trị mặc định của thuộc tính kiểu <code>int</code>, <code>double</code>, <code>boolean</code> và kiểu tham chiếu là gì?</summary>

Lần lượt là `0`, `0.0`, `false` và `null`.

</details>

<details>
<summary><b>Câu 24:</b> Biến cục bộ trong phương thức có giá trị mặc định không?</summary>

Không, biến cục bộ phải được gán giá trị trước khi dùng, nếu không chương trình báo lỗi `variable might not have been initialized`.

</details>

### static, this, toString() và equals()

<details>
<summary><b>Câu 25:</b> Thuộc tính <code>static</code> khác thuộc tính instance ở điểm nào?</summary>

Thuộc tính instance mỗi đối tượng có một bản riêng, còn thuộc tính `static` thuộc về lớp, chỉ có một bản duy nhất dùng chung cho mọi đối tượng và tồn tại ngay cả khi chưa tạo đối tượng nào.

</details>

<details>
<summary><b>Câu 26:</b> Trong ví dụ <code>Counter</code>, sau khi tạo ba đối tượng thì <code>Counter.getCount()</code> trả về bao nhiêu và vì sao?</summary>

Trả về 3, vì `count` là biến `static` dùng chung, mỗi lần tạo đối tượng constructor đều tăng `count` lên 1.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao trong phương thức <code>static</code> không dùng được <code>this</code> và thuộc tính instance?</summary>

Vì phương thức `static` thuộc về lớp và có thể được gọi khi chưa có đối tượng nào, nên không có "đối tượng hiện tại" để `this` trỏ tới hay để lấy thuộc tính instance. Đây cũng là lý do `main` được khai báo `static`, để JVM gọi được khi chưa có đối tượng nào.

</details>

<details>
<summary><b>Câu 28:</b> Từ khóa <code>this</code> là gì và thường dùng trong những trường hợp nào?</summary>

Là tham chiếu tới đối tượng hiện tại, thường dùng để phân biệt thuộc tính với tham số trùng tên, gọi constructor khác bằng `this(...)`, truyền đối tượng hiện tại làm đối số và trả về chính đối tượng (`return this;`) để gọi phương thức nối tiếp.

</details>

<details>
<summary><b>Câu 29:</b> Khi in một đối tượng bằng <code>System.out.println(obj)</code> thì Java làm gì?</summary>

Java tự gọi `obj.toString()`, nếu lớp không ghi đè `toString()` thì kết quả là tên lớp kèm mã băm, ví dụ `Point@1b6d3586`.

</details>

<details>
<summary><b>Câu 30:</b> Hai đối tượng <code>Point</code> có cùng <code>x</code> và <code>y</code> thì <code>a.equals(b)</code> trả về gì?</summary>

Nếu lớp chưa ghi đè `equals()` thì trả về false, vì `equals()` mặc định của lớp `Object` so sánh giống `==`. Nếu lớp đã ghi đè `equals()` để so sánh theo `x` và `y` thì trả về true, khi đó cũng phải ghi đè `hashCode()` để hai đối tượng bằng nhau có cùng mã băm.

</details>

---

<p align="right"><a href="#class-và-object-trong-java">⬆ Về đầu trang</a></p>