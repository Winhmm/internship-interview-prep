# Bài 8: Giao diện (Interface)

> **Java Core · OOP · Bài 8/15**
>
> Các bài trước đã nhiều lần dùng tới interface: [bài 6](./06-polymorphism.md#5-đa-hình-qua-interface) dùng nó để đa hình giữa các lớp không cùng họ, [bài 7](./07-abstract-class.md#7-abstract-class-và-interface) so sánh nó với abstract class. Bài này đi vào chính interface: **viết thế nào**, mỗi phiên bản Java đã thêm gì, vì sao có `default`, xử lý xung đột ra sao, và những interface có sẵn mà bạn sẽ dùng mỗi ngày như `Comparable`, `Comparator`, `Runnable`. Đây cũng là bài chuẩn bị trực tiếp cho lambda và Stream.

**Sau bài này bạn sẽ nắm được:**

- [x] Khai báo và cài đặt interface, biết những từ khóa Java **tự thêm** cho bạn
- [x] Cài đặt nhiều interface, và interface kế thừa interface
- [x] Bốn loại phương thức trong interface: trừu tượng, `default`, `static`, `private`
- [x] Vì sao Java 8 thêm `default`, và ba quy tắc khi các bản `default` xung đột
- [x] Functional interface và mối quan hệ với lambda
- [x] Phân biệt `Comparable` với `Comparator` và dùng thành thạo cả hai
- [x] Marker interface, và nguyên tắc tách nhỏ interface (chữ **I** trong SOLID)

**Bản đồ bài học:**

```mermaid
mindmap
  root((Interface))
    Khái niệm
      Bản cam kết
      implements
      Nhiều interface
    Bên trong có gì
      Hằng số
      Trừu tượng
      default
      static
      private
    Xung đột
      Lớp thắng
      Con thắng cha
      Tự chọn
    Các loại
      Functional
      Marker
      Generic
    Dùng hằng ngày
      Comparable
      Comparator
      Runnable
    Thiết kế
      Tách nhỏ
      Đặt tên
      Repository
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ một câu: **interface là bản hợp đồng**. Nó ghi "phải làm được những việc này", không ghi "làm như thế nào", và ai ký (`implements`) thì phải làm đủ.
> 2. Khi dạy, chia lớp thành hai nhóm: một nhóm viết `interface Storage`, nhóm kia viết code **dùng** nó ngay, khi chưa có lớp nào cài đặt. Cả hai nhóm vẫn làm việc được cùng lúc. Đó chính là giá trị của hợp đồng.
> 3. Đừng học thuộc "Java 8 thêm cái này, Java 9 thêm cái kia". Hãy hiểu câu chuyện ở [mục 5.1](#51-vì-sao-có-default): **thêm một phương thức vào interface làm hỏng mọi lớp đang dùng nó**. Từ đó suy ra được cả ba.
> 4. [Mục 8](#8-comparable-và-comparator) có trong hầu hết các buổi phỏng vấn Java. Hãy tự gõ lại, đừng chỉ đọc.

> [!NOTE]
> **Kiến thức cần có trước:** [Override](./04-method-overriding.md), [Polymorphism](./06-polymorphism.md), [Abstraction](./07-abstract-class.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Khái niệm](#1-khái-niệm)
2. [Cú pháp và những từ khóa được tự thêm](#2-cú-pháp-và-những-từ-khóa-được-tự-thêm)
3. [Cài đặt nhiều interface](#3-cài-đặt-nhiều-interface)
4. [Interface kế thừa interface](#4-interface-kế-thừa-interface)
5. [Phương thức default, static và private](#5-phương-thức-default-static-và-private)
6. [Xung đột giữa các phương thức default](#6-xung-đột-giữa-các-phương-thức-default)
7. [Functional interface và lambda](#7-functional-interface-và-lambda)
8. [Comparable và Comparator](#8-comparable-và-comparator)
9. [Interface generic](#9-interface-generic)
10. [Marker interface](#10-marker-interface)
11. [Thiết kế interface tốt](#11-thiết-kế-interface-tốt)
12. [Đoán kết quả](#12-đoán-kết-quả)
13. [Ví dụ tổng hợp: kho sản phẩm](#13-ví-dụ-tổng-hợp-kho-sản-phẩm)
14. [Lỗi thường gặp](#14-lỗi-thường-gặp)
15. [Tóm tắt nhanh](#15-tóm-tắt-nhanh)
16. [Bài tập thực hành](#16-bài-tập-thực-hành)
17. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Một công ty đăng tin tuyển tài xế. Tin tuyển ghi ba yêu cầu: **lái được xe**, **đọc được bản đồ**, **giao được hàng**. Tin tuyển không hỏi bạn là ai, quê ở đâu, từng làm nghề gì.

Một cựu bộ đội, một sinh viên làm thêm và một bác từng chạy taxi cùng ứng tuyển. Ba người không họ hàng gì nhau, nhưng ai **làm được đủ ba việc** thì đều nhận được. Người quản lý giao việc cũng không cần biết đó là ai, chỉ cần biết "tài xế thì lái được xe".

**Interface** là bản tin tuyển dụng đó: chỉ ghi **phải làm được gì**, không ghi làm như thế nào.

![Bản mô tả công việc của tài xế ghi ba việc phải làm được, ba người khác nhau cùng đáp ứng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/08-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Interface (giao diện)** | Danh sách những việc phải làm được | Bản mô tả công việc |
| `implements` | "Tôi cam kết làm được những việc này" | Ký hợp đồng |
| **Cài đặt (implementation)** | Phần code thật sự làm việc | Người đi làm hằng ngày |
| **Phương thức `default`** | Việc đã có sẵn cách làm, muốn đổi thì đổi | Điều khoản mặc định trong hợp đồng |
| **Functional interface** | Interface chỉ có đúng một việc phải làm | Hợp đồng một điều khoản |
| **Lambda** | Cách viết ngắn cho interface một việc: `x -> x + 1` | Tờ giấy nhớ thay cho bản hợp đồng dài |
| **Generic `<T>`** | Chừa chỗ cho kiểu dữ liệu, điền sau | Hộp dán nhãn "đựng ..." |
| `Comparable`, `Comparator` | Quy tắc xếp ai trước ai sau | Xếp hàng theo chiều cao hay theo tên |
| **Marker interface** | Interface trống, chỉ để đánh dấu | Con dấu "Đã kiểm dịch" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 5.1 | Viết và cài đặt được interface |
| **Lần hai** | 5.2, 5.4, 7, 8, 11, 13 | Viết lambda, sắp xếp danh sách theo ý mình |
| **Khi ôn phỏng vấn** | 5.3, 6, 9, 10, 12 | Xung đột `default`, marker interface, câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#16-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Khái niệm

### 1.1. Interface là gì?

**Interface** là một **bản cam kết về khả năng**: nó liệt kê những việc mà một lớp phải làm được, không quy định làm thế nào. Lớp nào ghi `implements` thì phải viết đủ những việc đó.

> [!TIP]
> **Hình dung dễ nhớ:** chuẩn cổng USB-C. Tài liệu chuẩn quy định hình dạng, chân nào truyền điện, chân nào truyền dữ liệu, chứ không sản xuất ra sản phẩm nào. Hãng điện thoại, hãng sạc, hãng tai nghe **không quen biết nhau**, nhưng cùng theo chuẩn nên cắm vào là chạy.

![Interface Storage đứng giữa, một bên viết code sử dụng, một bên viết code cài đặt, hai bên không cần biết nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/08-contract.png)

```java
interface Storage {                              // hợp đồng
    void save(String name, String content);

    String load(String name);
}

class MemoryStorage implements Storage {         // bên cài đặt
    private final java.util.Map<String, String> files = new java.util.HashMap<>();

    @Override
    public void save(String name, String content) {
        files.put(name, content);
    }

    @Override
    public String load(String name) {
        return files.get(name);
    }
}

class NoteApp {                                  // bên sử dụng: chỉ biết hợp đồng
    private final Storage storage;

    NoteApp(Storage storage) {
        this.storage = storage;
    }

    void write(String text) {
        storage.save("note", text);
    }

    void read() {
        System.out.println("Note: " + storage.load("note"));
    }
}

public class Main {
    public static void main(String[] args) {
        NoteApp app = new NoteApp(new MemoryStorage());
        app.write("Learn interface");
        app.read();
    }
}
```

**Kết quả:**

```text
Note: Learn interface
```

`NoteApp` viết xong được ngay cả khi chưa có `MemoryStorage`. Sau này thêm `FileStorage` hay `CloudStorage` thì `NoteApp` không đổi một dòng.

### 1.2. Interface để làm gì?

| Mục đích | Giải thích |
| :--- | :--- |
| **Đa hình** giữa các lớp khác họ | `Bird` và `Airplane` cùng `Flyable` |
| **Giảm phụ thuộc** | Nơi dùng chỉ biết hợp đồng, thay phần cài đặt dễ dàng |
| **Bù cho việc chỉ `extends` được một lớp** | `implements` được nhiều interface |
| **Chia việc cho nhóm** | Thống nhất interface trước, mỗi người làm một bên |
| **Dễ viết test** | Đưa bản giả vào thay bản thật |
| **Dùng được lambda** | Interface có một phương thức trừu tượng |

---

## 2. Cú pháp và những từ khóa được tự thêm

### 2.1. Bạn viết ít, Java tự thêm

![Phương thức tự thành public abstract, thuộc tính tự thành public static final](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/08-implicit.png)

```java
interface Shape {
    double PI = 3.14;            // thật ra là: public static final double PI = 3.14;

    double area();               // thật ra là: public abstract double area();
}
```

| Bạn viết | Java hiểu là | Hệ quả |
| :--- | :--- | :--- |
| Phương thức không có phần thân | `public abstract` | Lớp cài đặt **phải ghi `public`** |
| Thuộc tính | `public static final` | Là **hằng số**, phải gán giá trị ngay |

Viết thừa ra cũng không sai, nhưng theo quy ước chung thì nên bỏ đi cho gọn.

### 2.2. Quên public khi cài đặt

Đây là lỗi người mới gặp nhiều nhất. Không ghi gì trong lớp nghĩa là mức `default`, hẹp hơn `public`:

```java
interface Shape {
    double area();
}

class Square implements Shape {
    double area() {
        return 9;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Square().area());
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:6: error: area() in Square cannot implement area() in Shape
    double area() {
           ^
  attempting to assign weaker access privileges; was public
```

> [!WARNING]
> Chữ "default" có **hai nghĩa** hoàn toàn khác nhau. *Mức truy cập default* là khi không ghi gì trước phương thức của **lớp**. *Phương thức `default`* là phương thức có phần thân trong **interface**, phải ghi rõ từ khóa `default`, và nó là `public`.

### 2.3. Thuộc tính là hằng số

```java
interface Config {
    int MAX_USERS = 100;
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Config.MAX_USERS);
        Config.MAX_USERS = 200;
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:8: error: cannot assign a value to static final variable MAX_USERS
        Config.MAX_USERS = 200;
              ^
```

Vì là `static final`, interface **không lưu được trạng thái** riêng cho từng đối tượng. Đây là khác biệt lớn nhất so với abstract class.

> [!NOTE]
> Đừng tạo interface chỉ để chứa hằng số rồi cho các lớp `implements` nó để gọi tắt. Cách đó để lộ hằng số ra thành một phần của lớp. Hãy dùng `enum`, hoặc một lớp `final` với các hằng `public static final`.

### 2.4. Những gì interface không có

| Không có | Vì sao |
| :--- | :--- |
| Constructor | Không `new` được, và không có trạng thái để khởi tạo |
| Thuộc tính thường | Chỉ có hằng số |
| Phương thức `protected` | Hợp đồng là để cho bên ngoài dùng |
| Phương thức `final` | Phương thức trừu tượng phải được ghi đè, còn `default` là để cho phép ghi đè |

---

## 3. Cài đặt nhiều interface

### 3.1. Cú pháp

Một lớp `extends` **tối đa một** lớp và `implements` **bao nhiêu** interface cũng được. `extends` luôn viết trước:

```java
class Device {
    private final String name;

    Device(String name) {
        this.name = name;
    }

    String getName() {
        return name;
    }
}

interface Camera {
    void takePhoto();
}

interface MusicPlayer {
    void play(String song);
}

class Phone extends Device implements Camera, MusicPlayer {
    Phone(String name) {
        super(name);
    }

    @Override
    public void takePhoto() {
        System.out.println(getName() + " takes a photo");
    }

    @Override
    public void play(String song) {
        System.out.println(getName() + " plays " + song);
    }
}

public class Main {
    static void shoot(Camera c) {
        c.takePhoto();
    }

    public static void main(String[] args) {
        Phone phone = new Phone("Pixel");
        shoot(phone);
        phone.play("Hello");
        System.out.println(phone instanceof Camera);
        System.out.println(phone instanceof MusicPlayer);
    }
}
```

**Kết quả:**

```text
Pixel takes a photo
Pixel plays Hello
true
true
```

Lớp `Phone` có một lớp cha và hai vai trò:

![Phone kế thừa Device, đồng thời cài đặt Camera và MusicPlayer](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/08-roles.png)

### 3.2. Hai interface có phương thức trừu tượng giống hệt nhau

Không có vấn đề gì. Một phần thân **thỏa mãn cả hai** hợp đồng:

```java
interface Printer {
    void start();
}

interface Scanner {
    void start();
}

class Copier implements Printer, Scanner {
    @Override
    public void start() {
        System.out.println("Copier starts");
    }
}

public class Main {
    public static void main(String[] args) {
        Printer p = new Copier();
        Scanner s = new Copier();
        p.start();
        s.start();
    }
}
```

**Kết quả:**

```text
Copier starts
Copier starts
```

Nhưng nếu hai phương thức cùng tên, cùng tham số mà **kiểu trả về không hợp nhau** (`int` và `String`), thì không lớp nào cài đặt được cả hai cùng lúc.

Trường hợp phức tạp hơn, khi các phương thức **có phần thân**, nằm ở [mục 6](#6-xung-đột-giữa-các-phương-thức-default).

---

## 4. Interface kế thừa interface

Interface dùng `extends` (không phải `implements`) để mở rộng interface khác, và **được kế thừa nhiều** cái cùng lúc:

```java
interface Readable {
    String read();
}

interface Writable {
    void write(String text);
}

interface Document extends Readable, Writable {
    int length();
}

class TextDocument implements Document {
    private String content = "";

    @Override
    public String read() {
        return content;
    }

    @Override
    public void write(String text) {
        content = text;
    }

    @Override
    public int length() {
        return content.length();
    }
}

public class Main {
    static void printContent(Readable r) {          // chỉ cho quyền đọc
        System.out.println("Content: " + r.read());
    }

    public static void main(String[] args) {
        Document doc = new TextDocument();
        doc.write("Hello");
        printContent(doc);
        System.out.println("Length: " + doc.length());
    }
}
```

**Kết quả:**

```text
Content: Hello
Length: 5
```

`TextDocument` ký một hợp đồng `Document` là phải làm đủ cả ba việc. Đổi lại, nó đóng được cả ba vai. `printContent` chỉ nhận `Readable` nên **không thể** vô tình sửa nội dung.

| Quan hệ | Từ khóa | Số lượng |
| :--- | :--- | :--- |
| Lớp với lớp | `extends` | Một |
| Lớp với interface | `implements` | Nhiều |
| Interface với interface | `extends` | Nhiều |
| Interface với lớp | Không có | |

---

## 5. Phương thức default, static và private

### 5.1. Vì sao có default?

Trước Java 8, interface chỉ có phương thức trừu tượng. Điều đó dẫn tới một vấn đề lớn: **thêm một phương thức vào interface là làm hỏng mọi lớp đang cài đặt nó**.

![Thêm phương thức trừu tượng làm mọi lớp cũ lỗi biên dịch, thêm phương thức default thì không ảnh hưởng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/08-evolution.png)

Java 8 muốn thêm `forEach`, `sort`, `stream` vào `List`, vốn đã có rất nhiều lớp khắp thế giới cài đặt. Bắt mọi người sửa code là không thể. Giải pháp: phương thức **`default`**, có sẵn phần thân, lớp nào không viết thì dùng bản có sẵn.

```java
interface Greeter {
    String name();

    default void greet() {                       // có sẵn, ghi đè hay không tùy ý
        System.out.println("Hello, I am " + name());
    }
}

class Student implements Greeter {
    @Override
    public String name() {
        return "An";
    }
}

class Robot implements Greeter {
    @Override
    public String name() {
        return "R2";
    }

    @Override
    public void greet() {
        System.out.println("Beep. Unit " + name());
    }
}

public class Main {
    public static void main(String[] args) {
        new Student().greet();
        new Robot().greet();
    }
}
```

**Kết quả:**

```text
Hello, I am An
Beep. Unit R2
```

`greet()` gọi `name()` chưa có phần thân, giống hệt cách abstract class làm. Điều nó **không** làm được là lưu dữ liệu, vì interface không có thuộc tính thường.

### 5.2. Phương thức static

Phương thức `static` trong interface thường dùng để **tạo đối tượng** hoặc làm hàm tiện ích liên quan tới interface đó. Ví dụ có sẵn: `List.of(...)`, `Comparator.comparing(...)`, `Map.entry(...)`.

```java
interface Discount {
    long apply(long price);

    static Discount none() {
        return price -> price;
    }

    static Discount percent(int value) {
        if (value < 0 || value > 100) {
            throw new IllegalArgumentException("Percent must be 0..100");
        }
        return price -> price * (100 - value) / 100;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Discount.none().apply(200));
        System.out.println(Discount.percent(25).apply(200));
    }
}
```

**Kết quả:**

```text
200
150
```

Khác với lớp, phương thức `static` của interface **không được kế thừa**. Phải gọi qua đúng tên interface:

```java
interface Tool {
    static void info() {
        System.out.println("Tool info");
    }
}

class Hammer implements Tool {
}

public class Main {
    public static void main(String[] args) {
        Tool.info();
        Hammer.info();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:13: error: cannot find symbol
        Hammer.info();
              ^
  symbol:   method info()
  location: class Hammer
```

Vì sao lại cấm? Một lớp có thể cài đặt nhiều interface. Nếu hai interface cùng có `static void info()` thì `Hammer.info()` sẽ không biết gọi bản nào. Bắt viết rõ `Tool.info()` thì không bao giờ nhầm.

### 5.3. Phương thức private

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Từ Java 9. Hai phương thức `default` có đoạn code trùng nhau thì rút ra thành một phương thức `private`, không để lộ ra ngoài hợp đồng:

```java
interface Logger {
    void write(String line);

    default void info(String message) {
        log("INFO", message);
    }

    default void error(String message) {
        log("ERROR", message);
    }

    private void log(String level, String message) {      // chỉ dùng bên trong
        write("[" + level + "] " + message);
    }
}

class ConsoleLogger implements Logger {
    @Override
    public void write(String line) {
        System.out.println(line);
    }
}

public class Main {
    public static void main(String[] args) {
        Logger logger = new ConsoleLogger();
        logger.info("Server started");
        logger.error("Disk is full");
    }
}
```

**Kết quả:**

```text
[INFO] Server started
[ERROR] Disk is full
```

**Đọc code:** `info` và `error` chỉ khác nhau ở chữ `INFO` hay `ERROR`, phần ghép chuỗi giống hệt nên được gom vào `log`. Lớp `ConsoleLogger` chỉ phải viết đúng một phương thức `write`, hai phương thức kia được tặng sẵn. Nó cũng không nhìn thấy và không gọi được `log`, vì `log` là `private`.

### 5.4. Bảng tổng hợp

![Bốn loại phương thức trong interface, ai viết phần thân và ai gọi được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/08-four-methods.png)

| Loại | Từ Java | Có phần thân | Lớp cài đặt | Gọi bằng |
| :--- | :---: | :---: | :--- | :--- |
| Trừu tượng | 1.0 | Không | **Bắt buộc** viết | Đối tượng |
| `default` | 8 | Có | Ghi đè nếu muốn | Đối tượng |
| `static` | 8 | Có | Không ghi đè, không kế thừa | Tên interface |
| `private` | 9 | Có | Không nhìn thấy | Chỉ bên trong interface |

> [!NOTE]
> `default` sinh ra để **mở rộng interface cũ** một cách an toàn, và để thêm vài phương thức tiện lợi dựa trên phương thức có sẵn. Đừng dùng nó để nhồi nghiệp vụ vào interface. Có nhiều code chung thì dùng abstract class.

---

## 6. Xung đột giữa các phương thức default

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Một lớp nhận nhiều bản `default` cùng chữ ký thì dùng bản nào? Java có **ba quy tắc**, xét lần lượt từ trên xuống:

![Lớp thắng interface, interface con thắng interface cha, còn lại thì lớp phải tự chọn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/08-conflict.png)

### 6.1. Quy tắc 1: lớp luôn thắng

Phương thức có trong **lớp** hoặc lớp cha luôn được ưu tiên hơn bản `default` của interface. Ví dụ ở [bài 4, mục 8.2](./04-method-overriding.md#82-interface-và-phương-thức-default).

### 6.2. Quy tắc 2: interface con thắng interface cha

Bản **cụ thể hơn** trong cây kế thừa được chọn:

```java
interface Animal {
    default String sound() {
        return "...";
    }
}

interface Bird extends Animal {
    @Override
    default String sound() {
        return "Tweet";
    }
}

class Parrot implements Animal, Bird {
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Parrot().sound());
    }
}
```

**Kết quả:**

```text
Tweet
```

`Parrot` ghi cả `Animal` lẫn `Bird`, nhưng `Bird` đã viết lại `sound()` của `Animal` nên bản của `Bird` thắng. Thứ tự viết sau `implements` không quan trọng.

### 6.3. Quy tắc 3: còn lại thì phải tự chọn

Hai interface **không liên quan** nhau thì trình biên dịch không đoán, mà báo lỗi:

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
}

public class Main {
    public static void main(String[] args) {
        new Copier().start();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:13: error: types Printable and Scannable are incompatible;
class Copier implements Printable, Scannable {
^
  class Copier inherits unrelated defaults for start() from types Printable and Scannable
```

Cách sửa là ghi đè trong `Copier`, và nếu muốn dùng lại bản có sẵn thì gọi `Printable.super.start()`. Ví dụ đầy đủ ở [bài 3, mục 7](./03-inheritance.md#7-các-kiểu-kế-thừa).

> [!NOTE]
> Lỗi này cũng xảy ra khi **một bên là `default`, một bên là trừu tượng**: Java không tự lấy bản `default` để đáp ứng hợp đồng của interface kia, lớp phải tự viết.

**Vậy interface có gây bài toán hình thoi không?** Có thể trùng **hành vi**, và Java bắt bạn giải quyết ngay lúc biên dịch. Còn trùng **trạng thái**, phần rắc rối nhất của đa kế thừa, thì không thể xảy ra, vì interface không có thuộc tính thường.

---

## 7. Functional interface và lambda

### 7.1. Khái niệm

**Functional interface** là interface có **đúng một phương thức trừu tượng**. Nhờ chỉ có một, trình biên dịch biết phần thân bạn viết là của phương thức nào, nên viết được bằng **lambda**:

![Từ lớp có tên, sang lớp vô danh, rồi lambda, phần thân vẫn là một](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/08-lambda.png)

```java
@FunctionalInterface
interface Operation {
    int apply(int a, int b);
}

class Add implements Operation {                      // cách 1: lớp có tên
    @Override
    public int apply(int a, int b) {
        return a + b;
    }
}

public class Main {
    public static void main(String[] args) {
        Operation op1 = new Add();

        Operation op2 = new Operation() {             // cách 2: lớp vô danh
            @Override
            public int apply(int a, int b) {
                return a + b;
            }
        };

        Operation op3 = (a, b) -> a + b;              // cách 3: lambda

        Operation op4 = Integer::sum;                 // cách 4: tham chiếu phương thức

        System.out.println(op1.apply(2, 3));
        System.out.println(op2.apply(2, 3));
        System.out.println(op3.apply(2, 3));
        System.out.println(op4.apply(2, 3));
    }
}
```

**Kết quả:**

```text
5
5
5
5
```

### 7.2. @FunctionalInterface

Annotation này không bắt buộc. Nó nhờ trình biên dịch **kiểm tra**, giống `@Override`. Ai đó lỡ thêm phương thức trừu tượng thứ hai thì báo lỗi ngay:

```java
@FunctionalInterface
interface Operation {
    int apply(int a, int b);

    int undo(int result);
}

public class Main {
    public static void main(String[] args) { }
}
```

**Lỗi biên dịch:**

```text
Main.java:1: error: Unexpected @FunctionalInterface annotation
@FunctionalInterface
^
  Operation is not a functional interface
    multiple non-overriding abstract methods found in interface Operation
```

**Những thứ không bị tính** vào "một phương thức trừu tượng": phương thức `default`, `static`, `private`, và các phương thức đã có trong `Object` như `equals`. Vì vậy `Comparator` vẫn là functional interface, dù nó khai báo cả `compare` lẫn `equals`.

### 7.3. Những functional interface có sẵn

Đừng tự tạo khi Java đã có. Bốn cái đầu nằm trong `java.util.function`, là nền của Stream:

| Interface | Phương thức | Nghĩa | Ví dụ lambda |
| :--- | :--- | :--- | :--- |
| `Predicate<T>` | `boolean test(T t)` | Kiểm tra điều kiện | `s -> s.isEmpty()` |
| `Function<T, R>` | `R apply(T t)` | Biến T thành R | `s -> s.length()` |
| `Consumer<T>` | `void accept(T t)` | Nhận vào, không trả về | `s -> System.out.println(s)` |
| `Supplier<T>` | `T get()` | Không nhận gì, trả về T | `() -> new ArrayList<>()` |
| `Runnable` | `void run()` | Chạy một việc | `() -> save()` |
| `Comparator<T>` | `int compare(T a, T b)` | So sánh | `(a, b) -> a.compareTo(b)` |

```java
import java.util.List;
import java.util.function.Consumer;
import java.util.function.Function;
import java.util.function.Predicate;

public class Main {
    static void process(List<String> names, Predicate<String> filter,
                        Function<String, String> change, Consumer<String> action) {
        for (String name : names) {
            if (filter.test(name)) {
                action.accept(change.apply(name));
            }
        }
    }

    public static void main(String[] args) {
        List<String> names = List.of("An", "Binh", "Chi", "Dung");
        process(names, n -> n.length() > 2, String::toUpperCase, System.out::println);
    }
}
```

**Kết quả:**

```text
BINH
CHI
DUNG
```

> [!NOTE]
> Đây mới là phần làm quen. Muốn học kỹ lambda, method reference và Stream, xem [loạt bài Lambda và Stream](../lambda-and-streams/01-lambda-expressions.md).

---

## 8. Comparable và Comparator

### 8.1. Comparable: thứ tự tự nhiên

Sắp xếp số thì ai cũng biết, nhưng sắp xếp `Student` thì theo gì? `Comparable<T>` để lớp **tự trả lời**: đây là thứ tự mặc định của tôi. Phương thức `compareTo` trả về:

- Số **âm**: `this` đứng **trước**.
- **0**: ngang nhau.
- Số **dương**: `this` đứng **sau**.

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

record Student(String code, String name, double score) implements Comparable<Student> {
    @Override
    public int compareTo(Student other) {
        return code.compareTo(other.code);          // mặc định: theo mã
    }
}

public class Main {
    public static void main(String[] args) {
        List<Student> list = new ArrayList<>(List.of(
                new Student("SV03", "An", 7.5),
                new Student("SV01", "Chi", 9.0),
                new Student("SV02", "Binh", 7.5)));
        Collections.sort(list);
        for (Student s : list) {
            System.out.println(s.code() + " " + s.name());
        }
    }
}
```

**Kết quả:**

```text
SV01 Chi
SV02 Binh
SV03 An
```

`String`, `Integer`, `LocalDate`, `BigDecimal` đều đã cài đặt `Comparable`.

### 8.2. Comparator: thứ tự theo yêu cầu

Mỗi lớp chỉ có **một** thứ tự tự nhiên. Muốn xếp theo điểm, theo tên, hay lớp đó không phải của bạn, thì dùng `Comparator<T>`, nằm **bên ngoài** lớp:

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

record Student(String code, String name, double score) { }

public class Main {
    static void print(String title, List<Student> list) {
        System.out.print(title + ":");
        for (Student s : list) {
            System.out.print(" " + s.name() + "(" + s.score() + ")");
        }
        System.out.println();
    }

    public static void main(String[] args) {
        List<Student> list = new ArrayList<>(List.of(
                new Student("SV03", "An", 7.5),
                new Student("SV01", "Chi", 9.0),
                new Student("SV02", "Binh", 7.5)));

        list.sort(Comparator.comparing(Student::name));
        print("By name", list);

        list.sort(Comparator.comparingDouble(Student::score).reversed());
        print("By score, high first", list);

        list.sort(Comparator.comparingDouble(Student::score).reversed()
                .thenComparing(Student::code));
        print("Then by code", list);
    }
}
```

**Kết quả:**

```text
By name: An(7.5) Binh(7.5) Chi(9.0)
By score, high first: Chi(9.0) An(7.5) Binh(7.5)
Then by code: Chi(9.0) Binh(7.5) An(7.5)
```

`comparing` là phương thức `static`, còn `reversed` và `thenComparing` là phương thức `default`. Cả ba đều nằm trong interface `Comparator`: đây là ví dụ đẹp nhất về ích lợi của mục 5.

Ở lần xếp thứ hai, An và Bình bằng điểm nên giữ nguyên thứ tự trước đó (sắp xếp của `List` là **ổn định**). Lần thứ ba thêm tiêu chí phụ là mã, nên Bình (SV02) lên trước An (SV03).

### 8.3. So sánh

![Comparable nằm trong lớp và chỉ có một, Comparator nằm ngoài lớp và có bao nhiêu cũng được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/08-comparable.png)

| | `Comparable<T>` | `Comparator<T>` |
| :--- | :--- | :--- |
| Phương thức | `int compareTo(T other)` | `int compare(T a, T b)` |
| Nằm ở | **Trong** lớp cần so sánh | **Ngoài** lớp, lớp riêng hoặc lambda |
| Số lượng cách sắp xếp | Một | Bao nhiêu cũng được |
| Phải sửa lớp | Có | Không |
| Gói | `java.lang` | `java.util` |
| Dùng với | `Collections.sort(list)`, `new TreeSet<>()` | `list.sort(comparator)`, `new TreeSet<>(comparator)` |

### 8.4. Ba cái bẫy

**Bẫy 1: lấy hiệu hai số.** `(a, b) -> a - b` rất phổ biến nhưng sai khi hiệu bị **tràn số**:

```java
import java.util.Comparator;

public class Main {
    public static void main(String[] args) {
        Comparator<Integer> wrong = (a, b) -> a - b;
        Comparator<Integer> right = (a, b) -> Integer.compare(a, b);

        int big = Integer.MAX_VALUE;
        System.out.println(wrong.compare(big, -1));     // đáng lẽ phải là số dương
        System.out.println(right.compare(big, -1));
    }
}
```

**Kết quả:**

```text
-2147483648
1
```

Luôn dùng `Integer.compare(a, b)`, `Double.compare(a, b)` hoặc `Comparator.comparingInt(...)`.

**Bẫy 2: `compareTo` không khớp với `equals`.** `TreeSet` và `TreeMap` **không gọi `equals`**, chúng coi `compareTo` trả về 0 là **trùng**:

```java
import java.util.Comparator;
import java.util.Set;
import java.util.TreeSet;

record Student(String name, double score) { }

public class Main {
    public static void main(String[] args) {
        Set<Student> set = new TreeSet<>(Comparator.comparingDouble(Student::score));
        set.add(new Student("An", 7.5));
        set.add(new Student("Binh", 7.5));
        System.out.println(set);
    }
}
```

**Kết quả:**

```text
[Student[name=An, score=7.5]]
```

Bình bị bỏ mất chỉ vì bằng điểm An. Cách sửa: thêm `.thenComparing(Student::name)`.

**Bẫy 3: quên cài đặt.** Đưa lớp không có `Comparable` vào `TreeSet` mà không kèm `Comparator` thì **biên dịch được** nhưng khi chạy ném `ClassCastException`. Còn `Collections.sort(list)` thì phát hiện ngay lúc biên dịch.

---

## 9. Interface generic

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Interface nhận tham số kiểu, để một hợp đồng dùng được cho nhiều loại dữ liệu. `Comparable<T>` chính là một ví dụ (học kỹ ở [phần Generics](../generics/01-generic-classes.md)). Bạn tự viết cũng dễ:

```java
interface Converter<S, T> {
    T convert(S source);
}

class LengthConverter implements Converter<String, Integer> {       // chốt kiểu ngay
    @Override
    public Integer convert(String source) {
        return source.length();
    }
}

class Pair<T> implements Converter<T, String> {                     // vẫn để ngỏ
    @Override
    public String convert(T source) {
        return "(" + source + ", " + source + ")";
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new LengthConverter().convert("Java"));
        System.out.println(new Pair<Integer>().convert(7));
    }
}
```

**Kết quả:**

```text
4
(7, 7)
```

Trong Spring Data, `interface UserRepository extends JpaRepository<User, Long>` cũng là interface generic: chốt kiểu thực thể là `User`, kiểu khóa chính là `Long`. Bạn không viết lớp cài đặt nào, vì Spring **tự tạo** một lớp cài đặt lúc ứng dụng khởi động.

Một lớp **không** cài đặt được cùng một interface generic hai lần với hai kiểu khác nhau, ví dụ `implements Comparable<A>, Comparable<B>`, vì sau khi [xóa kiểu](./05-method-overloading.md#23-hai-trường-hợp-trông-khác-mà-vẫn-trùng) cả hai chỉ còn là `Comparable`.

---

## 10. Marker interface

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Marker interface** (interface đánh dấu) **không có phương thức nào**. Nó chỉ dán nhãn "lớp này thuộc nhóm đặc biệt" để nơi khác kiểm tra:

| Marker interface | Ý nghĩa |
| :--- | :--- |
| `Serializable` | Cho phép chuyển đối tượng thành chuỗi byte |
| `Cloneable` | Cho phép `Object.clone()` sao chép |
| `RandomAccess` | Danh sách truy cập theo vị trí nhanh, như `ArrayList` |

```java
class Box implements Cloneable {
    int value = 5;

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}

class PlainBox {
    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}

public class Main {
    public static void main(String[] args) throws CloneNotSupportedException {
        Box copy = (Box) new Box().clone();
        System.out.println(copy.value);
        try {
            new PlainBox().clone();
        } catch (CloneNotSupportedException e) {
            System.out.println("Not Cloneable: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
5
Not Cloneable: PlainBox
```

Hai lớp có code `clone()` giống hệt, chỉ khác chữ `implements Cloneable`. Ngày nay người ta thường dùng **annotation** cho việc đánh dấu, như `@Entity`, `@Service`. Marker interface vẫn có một lợi thế: nó là một **kiểu**, nên trình biên dịch kiểm tra được, ví dụ khai báo tham số `void save(Serializable data)`.

---

## 11. Thiết kế interface tốt

### 11.1. Tách nhỏ: Interface Segregation

Chữ **I** trong SOLID, **Interface Segregation Principle**: *đừng bắt ai phụ thuộc vào thứ họ không dùng*.

![Interface Machine quá lớn bắt máy in cũ phải viết scan và fax, tách thành ba interface nhỏ thì mỗi máy chỉ nhận phần mình làm được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/08-segregation.png)

```java
// Quá lớn: máy in đời cũ phải viết cả scan() và fax()
interface Machine {
    void print(String doc);
    void scan(String doc);
    void fax(String doc);
}

class OldPrinter implements Machine {
    public void print(String doc) { System.out.println("Print " + doc); }
    public void scan(String doc) { throw new UnsupportedOperationException(); }
    public void fax(String doc) { throw new UnsupportedOperationException(); }
}
```

Nơi nhận một `Machine` tưởng rằng `scan()` dùng được, tới lúc chạy mới nổ lỗi. Tách nhỏ ra thì trình biên dịch lo việc đó:

```java
interface Printer {
    void print(String doc);
}

interface Scanner {
    void scan(String doc);
}

class OldPrinter implements Printer {
    @Override
    public void print(String doc) {
        System.out.println("Old printer prints " + doc);
    }
}

class OfficeMachine implements Printer, Scanner {
    @Override
    public void print(String doc) {
        System.out.println("Office machine prints " + doc);
    }

    @Override
    public void scan(String doc) {
        System.out.println("Office machine scans " + doc);
    }
}

public class Main {
    static void printAll(Printer p) {
        p.print("report");
    }

    static void archive(Scanner s) {
        s.scan("contract");
    }

    public static void main(String[] args) {
        OfficeMachine office = new OfficeMachine();
        printAll(new OldPrinter());
        printAll(office);
        archive(office);
        // archive(new OldPrinter());   không biên dịch được, đúng như mong muốn
    }
}
```

**Kết quả:**

```text
Old printer prints report
Office machine prints report
Office machine scans contract
```

### 11.2. Đặt tên

- Khả năng thì dùng tính từ: `Comparable`, `Runnable`, `Closeable`, `Printable`.
- Vai trò thì dùng danh từ: `List`, `PaymentMethod`, `UserRepository`.
- Java **không** thêm chữ `I` phía trước như C#. Viết `UserService`, không viết `IUserService`.
- Lớp cài đặt nên đặt tên theo **điểm khác biệt**: `ArrayList`, `LinkedList`, `GmailSender`. Trong dự án Spring bạn sẽ gặp nhiều `UserServiceImpl`. Tên này chấp nhận được khi chỉ có một bản cài đặt, nhưng không nói lên điều gì.

### 11.3. Khi nào chưa cần interface?

- Lớp chỉ chứa dữ liệu, như `Student`, `OrderRequest`.
- Lớp tiện ích toàn phương thức `static`.
- Chỉ có một cách cài đặt, không có lý do thay đổi, và không cần thay khi test.

Tách interface ra sau rất dễ: trong IntelliJ, chuột phải vào lớp, chọn **Refactor**, rồi **Extract Interface**. Không cần làm sẵn "phòng khi".

### 11.4. Interface là lời hứa lâu dài

Một khi người khác đã cài đặt interface của bạn, thêm phương thức trừu tượng hay đổi tham số là làm hỏng code của họ. Vì vậy hãy bắt đầu **thật nhỏ**. Thêm sau thì dễ (bằng `default`), bớt đi thì rất khó.

---

## 12. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Hãy tự ghi ra giấy trước khi mở đáp án.

### 12.1. Biên dịch được không?

```java
interface A {
    int value();
}

class B implements A {
    int value() { return 1; }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** `value()` trong interface là `public`, còn trong `B` thiếu `public` nên hẹp hơn: `attempting to assign weaker access privileges; was public`.

</details>

### 12.2. Lớp cha và interface

```java
interface Hello {
    default void hi() {
        System.out.println("Hi from interface");
    }
}

class Parent {
    public void hi() {
        System.out.println("Hi from class");
    }
}

class Child extends Parent implements Hello {
}

public class Main {
    public static void main(String[] args) {
        Hello h = new Child();
        h.hi();
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
Hi from class
```

Quy tắc 1: lớp thắng interface. `Parent.hi()` được dùng để đáp ứng luôn hợp đồng của `Hello`, `Child` không cần viết gì.

</details>

### 12.3. default gọi phương thức bị ghi đè

```java
interface Animal {
    default String name() {
        return "animal";
    }

    default void describe() {
        System.out.println("I am a " + name());
    }
}

class Cat implements Animal {
    @Override
    public String name() {
        return "cat";
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Cat();
        a.describe();
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
I am a cat
```

`describe()` không bị ghi đè nên chạy bản `default`. Bên trong, `name()` là `this.name()`, mà `this` là đối tượng `Cat`, nên chạy bản của `Cat`. Đa hình hoạt động trong interface y như trong lớp.

</details>

### 12.4. Hằng số

```java
interface Small {
    int SIZE = 1;
}

interface Big {
    int SIZE = 100;
}

class Box implements Small, Big {
}

public class Main {
    public static void main(String[] args) {
        Box box = new Box();
        Small s = box;
        Big b = box;
        System.out.println(s.SIZE);
        System.out.println(b.SIZE);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
1
100
```

Hằng số thuộc về interface, được chọn theo **kiểu khai báo**, không có đa hình. `s.SIZE` nhìn kiểu `Small`, `b.SIZE` nhìn kiểu `Big`, dù cả hai cùng trỏ tới một đối tượng. Nên viết rõ `Small.SIZE`.

</details>

### 12.5. Lambda và this

```java
interface Task {
    void run();
}

public class Main {
    private final String name = "Main";

    void test() {
        Task anonymous = new Task() {
            private final String name = "Anonymous";

            @Override
            public void run() {
                System.out.println(this.name);
            }
        };
        Task lambda = () -> System.out.println(this.name);

        anonymous.run();
        lambda.run();
    }

    public static void main(String[] args) {
        new Main().test();
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
Anonymous
Main
```

Trong lớp vô danh, `this` là **đối tượng vô danh** đó. Trong lambda, `this` là đối tượng của **lớp bao quanh**. Đây là một khác biệt thật sự giữa hai cách viết, không chỉ là viết ngắn hơn.

</details>

---

## 13. Ví dụ tổng hợp: kho sản phẩm

**Yêu cầu:** một phần quản lý sản phẩm theo đúng cách tổ chức của dự án thật.

- Lưu trữ sản phẩm phía sau một interface, để sau này thay bằng database.
- Có nơi chỉ được **đọc**, có nơi được đọc và ghi.
- Tìm kiếm theo **điều kiện bất kỳ**, sắp xếp theo **tiêu chí bất kỳ**, mà không phải viết thêm phương thức cho mỗi kiểu.
- Sản phẩm có thứ tự mặc định theo mã.

```mermaid
classDiagram
    class Reader~T~ {
        <<interface>>
        +findAll() List~T~
        +search(Predicate filter, Comparator order) List~T~
        +count() int
    }
    class Writer~T~ {
        <<interface>>
        +save(T item) void
    }
    class ProductRepository {
        <<interface>>
        +findById(int id) Optional~Product~
        +inMemory()$ ProductRepository
    }
    class InMemoryProductRepository {
        -Map products
    }
    class Product {
        <<record>>
        +compareTo(Product other) int
    }
    class CatalogPage {
        -Reader~Product~ products
    }
    Reader <|-- ProductRepository
    Writer <|-- ProductRepository
    ProductRepository <|.. InMemoryProductRepository
    CatalogPage --> Reader : chỉ đọc
    ProductRepository ..> Product
```

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.function.Predicate;

record Product(int id, String name, long price) implements Comparable<Product> {
    @Override
    public int compareTo(Product other) {
        return Integer.compare(id, other.id);
    }
}

interface Reader<T> {
    List<T> findAll();

    // Viết sẵn dựa trên findAll(), lớp cài đặt có thể ghi đè bằng bản nhanh hơn
    default List<T> search(Predicate<T> filter, Comparator<T> order) {
        List<T> result = new ArrayList<>();
        for (T item : findAll()) {
            if (filter.test(item)) {
                result.add(item);
            }
        }
        result.sort(order);
        return result;
    }

    default int count() {
        return findAll().size();
    }
}

interface Writer<T> {
    void save(T item);
}

interface ProductRepository extends Reader<Product>, Writer<Product> {
    Optional<Product> findById(int id);

    static ProductRepository inMemory() {
        return new InMemoryProductRepository();
    }
}

class InMemoryProductRepository implements ProductRepository {
    private final Map<Integer, Product> products = new HashMap<>();

    @Override
    public void save(Product item) {
        products.put(item.id(), item);
    }

    @Override
    public Optional<Product> findById(int id) {
        return Optional.ofNullable(products.get(id));
    }

    @Override
    public List<Product> findAll() {
        List<Product> all = new ArrayList<>(products.values());
        all.sort(Comparator.naturalOrder());             // dùng compareTo của Product
        return all;
    }

    @Override
    public int count() {
        return products.size();                          // nhanh hơn bản default
    }
}

class CatalogPage {
    private final Reader<Product> products;              // chỉ cần quyền đọc

    CatalogPage(Reader<Product> products) {
        this.products = products;
    }

    void show(String title, Predicate<Product> filter, Comparator<Product> order) {
        System.out.println(title);
        for (Product p : products.search(filter, order)) {
            System.out.println("  #" + p.id() + " " + p.name() + " " + p.price());
        }
    }
}

public class Main {
    public static void main(String[] args) {
        ProductRepository repository = ProductRepository.inMemory();
        repository.save(new Product(3, "Mouse", 250));
        repository.save(new Product(1, "Laptop", 15000));
        repository.save(new Product(2, "Keyboard", 700));
        repository.save(new Product(4, "Cable", 250));

        CatalogPage page = new CatalogPage(repository);
        page.show("All, default order", p -> true, Comparator.naturalOrder());
        page.show("Under 1000, cheapest first", p -> p.price() < 1000,
                Comparator.comparingLong(Product::price).thenComparing(Product::name));

        System.out.println("Count: " + repository.count());
        System.out.println("Find #2: " + repository.findById(2).map(Product::name).orElse("not found"));
        System.out.println("Find #9: " + repository.findById(9).map(Product::name).orElse("not found"));
    }
}
```

**Kết quả:**

```text
All, default order
  #1 Laptop 15000
  #2 Keyboard 700
  #3 Mouse 250
  #4 Cable 250
Under 1000, cheapest first
  #4 Cable 250
  #3 Mouse 250
  #2 Keyboard 700
Count: 4
Find #2: Keyboard
Find #9: not found
```

![CatalogPage chỉ cầm Reader, trang quản lý cầm ProductRepository, bản lưu trong bộ nhớ thay được bằng bản dùng database](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/08-repository.png)

**Các kỹ thuật được dùng:**

| Kỹ thuật | Ở đâu | Mục |
| :--- | :--- | :---: |
| Interface generic | `Reader<T>`, `Writer<T>` | 9 |
| Tách nhỏ interface | `CatalogPage` chỉ nhận `Reader`, không gọi được `save()` | 11.1 |
| Interface kế thừa nhiều interface | `ProductRepository` | 4 |
| Phương thức `default`, ghi đè khi cần | `search()`, `count()` | 5.1 |
| Phương thức `static` để tạo đối tượng | `ProductRepository.inMemory()` | 5.2 |
| Functional interface | `Predicate`, `Comparator` | 7 |
| Thứ tự tự nhiên và thứ tự theo yêu cầu | `compareTo()`, `comparingLong(...)` | 8 |

- Một phương thức `search` thay cho `findByName`, `findByPriceLessThan`, `findCheapest`..., vì điều kiện và cách sắp xếp được **truyền vào**.
- `Mouse` và `Cable` cùng giá 250, `thenComparing` xếp tiếp theo tên nên `Cable` đứng trước.
- Khi học Spring Data, bạn sẽ thấy cấu trúc y hệt: `UserRepository extends JpaRepository<User, Long>`.

---

## 14. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên `public` khi cài đặt phương thức | Lỗi `weaker access privileges` |
| 2 | Viết phần thân mà không có `default` | Lỗi `interface abstract methods cannot have body` |
| 3 | Tưởng thuộc tính trong interface thay đổi được | Là `public static final` |
| 4 | Dùng `implements` giữa hai interface | Interface với interface dùng `extends` |
| 5 | Gọi phương thức `static` của interface qua lớp cài đặt | Không được kế thừa, gọi qua tên interface |
| 6 | Hai bản `default` trùng nhau mà không ghi đè | Lỗi `inherits unrelated defaults` |
| 7 | Nhầm mức truy cập default với phương thức `default` | Hai khái niệm khác hẳn nhau |
| 8 | `(a, b) -> a - b` | Tràn số. Dùng `Integer.compare` |
| 9 | `TreeSet` với `Comparator` chỉ so một tiêu chí | Mất phần tử. Thêm `thenComparing` |
| 10 | Interface quá lớn | Lớp phải ném `UnsupportedOperationException`. Tách nhỏ |
| 11 | Thêm phương thức trừu tượng vào interface đang có người dùng | Hỏng mọi lớp cài đặt. Dùng `default` |
| 12 | Tạo interface cho mọi lớp, kể cả lớp chứa dữ liệu | Rối mà không có lợi |
| 13 | Nói "interface không có phương thức có phần thân" | Lỗi thời từ Java 8 |

---

## 15. Tóm tắt nhanh

> [!NOTE]
> - **Interface** là bản cam kết về khả năng. Lớp `implements` thì phải viết đủ các phương thức trừu tượng, và phải ghi `public`.
> - Java tự thêm `public abstract` cho phương thức, `public static final` cho thuộc tính. Không có constructor, không có trạng thái.
> - Lớp `extends` một lớp, `implements` nhiều interface. Interface `extends` nhiều interface.
> - Bốn loại phương thức: **trừu tượng** (phải viết), **`default`** (có sẵn, ghi đè được), **`static`** (gọi qua tên interface), **`private`** (dùng nội bộ).
> - `default` ra đời để **thêm phương thức vào interface cũ** mà không làm hỏng code đang chạy.
> - Xung đột `default`: **lớp thắng**, rồi **interface con thắng**, còn lại phải **tự ghi đè** và gọi `A.super.method()`.
> - **Functional interface** có đúng một phương thức trừu tượng, viết được bằng lambda.
> - **`Comparable`**: trong lớp, một thứ tự mặc định. **`Comparator`**: ngoài lớp, bao nhiêu thứ tự cũng được.
> - So sánh số bằng `Integer.compare`, đừng lấy hiệu.
> - Interface nên **nhỏ**, mỗi cái một vai trò (Interface Segregation).

---

## 16. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 16.1. Dễ: Tìm lỗi trong bốn dòng

Dòng nào không biên dịch được? Vì sao?

```java
interface Flyable {
    int MAX_HEIGHT = 100;
    void fly();
    default void land() { System.out.println("Landing"); }
}

class Bird implements Flyable {
    void fly() { System.out.println("Flap"); }        // 1
}

class Test {
    void run() {
        Flyable.MAX_HEIGHT = 200;                     // 2
        Flyable f = new Flyable();                    // 3
        Flyable g = () -> System.out.println("Whoosh"); // 4
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Phương thức trong interface mặc định là `public abstract`, còn biến mặc định là `public static final`. Interface này có mấy phương thức **trừu tượng**?

</details>

<details>
<summary><b>Lời giải</b></summary>

| Dòng | Kết quả | Vì sao |
| :---: | :--- | :--- |
| 1 | Lỗi | `fly()` của interface là `public`, viết thiếu `public` là hẹp hơn |
| 2 | Lỗi | `MAX_HEIGHT` là hằng số |
| 3 | Lỗi | Không `new` được interface |
| 4 | Hợp lệ | Chỉ có một phương thức trừu tượng (`land` là `default`), nên viết bằng lambda được |

</details>

### 16.2. Vừa: Bộ lọc ghép được

Viết functional interface `TextRule` có `boolean check(String s)` và phương thức `default and(TextRule other)` để ghép hai quy tắc. Dùng nó để kiểm tra mật khẩu: ít nhất 8 ký tự **và** có chữ số.

```java
TextRule longEnough = s -> s.length() >= 8;
TextRule hasDigit = s -> s.matches(".*\\d.*");
TextRule strong = longEnough.and(hasDigit);
```

**Kết quả cần in ra** cho ba mật khẩu `abc1`, `abcdefgh`, `abcdefg1`:

```text
abc1: false
abcdefgh: false
abcdefg1: true
```

<details>
<summary><b>Gợi ý</b></summary>

`and` trả về một `TextRule` mới, viết bằng lambda: `s -> this.check(s) && other.check(s)`. Trong lambda, `this` là quy tắc đang đứng trước dấu chấm.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;

@FunctionalInterface
interface TextRule {
    boolean check(String s);

    default TextRule and(TextRule other) {
        return s -> check(s) && other.check(s);
    }
}

public class Main {
    public static void main(String[] args) {
        TextRule longEnough = s -> s.length() >= 8;
        TextRule hasDigit = s -> s.matches(".*\\d.*");
        TextRule strong = longEnough.and(hasDigit);

        for (String password : List.of("abc1", "abcdefgh", "abcdefg1")) {
            System.out.println(password + ": " + strong.check(password));
        }
    }
}
```

Hai quy tắc nhỏ ghép thành quy tắc lớn, rồi quy tắc lớn lại ghép tiếp được. `Predicate` có sẵn của Java cũng có `and`, `or`, `negate` hoạt động y như vậy.

</details>

### 16.3. Khó: Tách một interface quá to

Interface dưới đây bắt mọi máy phải làm được mọi việc. Máy in rẻ tiền đành ném lỗi. Hãy tách ra, rồi viết `BasicPrinter` (chỉ in) và `OfficeMachine` (in và quét), cùng hàm `scanAll` chỉ nhận những máy **quét được**.

```java
interface Machine {
    void print(String doc);
    void scan(String doc);
}

class BasicPrinter implements Machine {
    public void print(String doc) { System.out.println("Print " + doc); }
    public void scan(String doc)  { throw new UnsupportedOperationException(); }
}
```

**Kết quả cần in ra:**

```text
Basic prints report
Office prints report
Office scans contract
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi khả năng một interface: `Printer` và `Scanner`. Một lớp cài đặt được nhiều interface. Khi đó đưa nhầm `BasicPrinter` vào `scanAll` là lỗi **biên dịch**, không phải lỗi lúc chạy.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;

interface DocumentPrinter {
    void print(String doc);
}

interface DocumentScanner {
    void scan(String doc);
}

class BasicPrinter implements DocumentPrinter {
    @Override
    public void print(String doc) {
        System.out.println("Basic prints " + doc);
    }
}

class OfficeMachine implements DocumentPrinter, DocumentScanner {
    @Override
    public void print(String doc) {
        System.out.println("Office prints " + doc);
    }

    @Override
    public void scan(String doc) {
        System.out.println("Office scans " + doc);
    }
}

public class Main {
    static void printAll(List<DocumentPrinter> printers, String doc) {
        for (DocumentPrinter p : printers) {
            p.print(doc);
        }
    }

    static void scanAll(List<DocumentScanner> scanners, String doc) {
        for (DocumentScanner s : scanners) {
            s.scan(doc);
        }
    }

    public static void main(String[] args) {
        OfficeMachine office = new OfficeMachine();
        printAll(List.of(new BasicPrinter(), office), "report");
        scanAll(List.of(office), "contract");
    }
}
```

Dấu hiệu nên tách interface: có lớp cài đặt phải viết `throw new UnsupportedOperationException()` hoặc để phần thân rỗng cho xong. Mình đặt tên `DocumentScanner` để khỏi trùng với `java.util.Scanner`.

</details>

---

## 17. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Cơ bản

<details>
<summary><b>Câu 1:</b> Interface là gì? Dùng để làm gì?</summary>

Là bản cam kết về khả năng: liệt kê những việc lớp phải làm được, không quy định cách làm. Dùng để đa hình giữa các lớp khác họ, giảm phụ thuộc, bù cho việc chỉ `extends` được một lớp, chia việc trong nhóm và dễ viết test.

</details>

<details>
<summary><b>Câu 2:</b> Phương thức và thuộc tính trong interface mặc định có những từ khóa nào?</summary>

Phương thức không có phần thân là `public abstract`. Thuộc tính là `public static final`, tức là hằng số và phải gán giá trị ngay.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao lớp cài đặt phải ghi <code>public</code> trước phương thức?</summary>

Phương thức trong interface là `public`. Không ghi gì trong lớp thì là mức default, hẹp hơn, vi phạm quy tắc ghi đè không được thu hẹp mức truy cập.

</details>

<details>
<summary><b>Câu 4:</b> Interface có constructor không? Vì sao?</summary>

Không. Interface không tạo đối tượng trực tiếp được và không có thuộc tính thường, nên không có trạng thái nào để khởi tạo.

</details>

<details>
<summary><b>Câu 5:</b> Lớp không viết đủ các phương thức của interface thì sao?</summary>

Lỗi biên dịch, trừ khi lớp đó khai báo là `abstract`. Khi đó phần còn thiếu chuyển cho lớp con.

</details>

<details>
<summary><b>Câu 6:</b> Một lớp <code>implements</code> được bao nhiêu interface? Interface <code>extends</code> được bao nhiêu interface?</summary>

Cả hai đều không giới hạn. Lớp thì chỉ `extends` được một lớp.

</details>

<details>
<summary><b>Câu 7:</b> Hai interface có phương thức trừu tượng giống hệt nhau, một lớp cài đặt cả hai thì có lỗi không?</summary>

Không. Một phần thân thỏa mãn cả hai. Chỉ lỗi khi kiểu trả về không hợp nhau, ví dụ `int` và `String`.

</details>

### default, static, private

<details>
<summary><b>Câu 8:</b> Interface có thể có phương thức có phần thân không?</summary>

Có. Từ Java 8 có `default` và `static`, từ Java 9 có thêm `private`.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao Java 8 thêm phương thức <code>default</code>?</summary>

Để thêm phương thức mới vào interface đã có nhiều người cài đặt mà không làm hỏng code của họ. Nhờ đó `List` có thêm `sort`, `forEach`, `stream`.

</details>

<details>
<summary><b>Câu 10:</b> Phương thức <code>default</code> khác mức truy cập default thế nào?</summary>

Phương thức `default` là phương thức có phần thân trong interface, phải ghi từ khóa `default`, và là `public`. Mức truy cập default là khi không ghi gì trước thành phần của lớp, chỉ dùng được trong cùng package.

</details>

<details>
<summary><b>Câu 11:</b> Phương thức <code>static</code> của interface có được lớp cài đặt kế thừa không?</summary>

Không. Phải gọi qua tên interface, ví dụ `List.of(...)`. Điều này khác với phương thức `static` của lớp cha.

</details>

<details>
<summary><b>Câu 12:</b> Phương thức <code>private</code> trong interface dùng để làm gì?</summary>

Chứa đoạn code dùng chung cho các phương thức `default` trong cùng interface, mà không để lộ ra ngoài.

</details>

<details>
<summary><b>Câu 13:</b> Có <code>default</code> rồi thì interface thay được abstract class chưa?</summary>

Chưa. Interface vẫn không có thuộc tính riêng cho từng đối tượng và không có constructor. Cần trạng thái chung hoặc nhiều code chung thì dùng abstract class.

</details>

<details>
<summary><b>Câu 14:</b> Nêu ba quy tắc khi nhiều phương thức <code>default</code> xung đột.</summary>

Một, phương thức của lớp hoặc lớp cha luôn thắng interface. Hai, interface con thắng interface cha. Ba, còn lại thì lớp phải tự ghi đè, và có thể gọi bản muốn dùng bằng `A.super.method()`.

</details>

### Functional interface

<details>
<summary><b>Câu 15:</b> Functional interface là gì?</summary>

Là interface có đúng một phương thức trừu tượng, nên viết được bằng lambda. Có thể có thêm nhiều phương thức `default`, `static`.

</details>

<details>
<summary><b>Câu 16:</b> <code>@FunctionalInterface</code> có bắt buộc không?</summary>

Không. Nó nhờ trình biên dịch kiểm tra, báo lỗi nếu có hơn một phương thức trừu tượng.

</details>

<details>
<summary><b>Câu 17:</b> <code>Comparator</code> khai báo cả <code>compare</code> và <code>equals</code>, vì sao vẫn là functional interface?</summary>

Vì `equals` đã có sẵn trong `Object`, nên không được tính. Chỉ còn `compare` là phương thức trừu tượng.

</details>

<details>
<summary><b>Câu 18:</b> Phân biệt <code>Predicate</code>, <code>Function</code>, <code>Consumer</code>, <code>Supplier</code>.</summary>

`Predicate<T>` nhận T trả về boolean. `Function<T, R>` nhận T trả về R. `Consumer<T>` nhận T, không trả về. `Supplier<T>` không nhận gì, trả về T.

</details>

<details>
<summary><b>Câu 19:</b> Từ khóa <code>this</code> trong lambda và trong lớp vô danh khác nhau thế nào?</summary>

Trong lớp vô danh, `this` là đối tượng của lớp vô danh. Trong lambda, `this` là đối tượng của lớp bao quanh.

</details>

### Comparable và Comparator

<details>
<summary><b>Câu 20:</b> Phân biệt <code>Comparable</code> và <code>Comparator</code>.</summary>

`Comparable` nằm trong lớp, có `compareTo(T other)`, định nghĩa một thứ tự tự nhiên. `Comparator` nằm ngoài lớp, có `compare(a, b)`, tạo được nhiều cách sắp xếp mà không sửa lớp.

</details>

<details>
<summary><b>Câu 21:</b> <code>compareTo</code> trả về số âm, 0, số dương nghĩa là gì?</summary>

Số âm: đối tượng hiện tại đứng trước. 0: ngang nhau. Số dương: đứng sau.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao không nên viết <code>(a, b) -> a - b</code>?</summary>

Phép trừ có thể tràn số, ví dụ `Integer.MAX_VALUE - (-1)` ra số âm, làm sắp xếp sai. Dùng `Integer.compare(a, b)`.

</details>

<details>
<summary><b>Câu 23:</b> Sắp xếp sinh viên theo điểm giảm dần, bằng điểm thì theo tên. Viết thế nào?</summary>

`list.sort(Comparator.comparingDouble(Student::score).reversed().thenComparing(Student::name));`

</details>

<details>
<summary><b>Câu 24:</b> Thêm hai sinh viên bằng điểm vào <code>TreeSet</code> so sánh theo điểm thì chuyện gì xảy ra?</summary>

Người thứ hai bị bỏ qua. `TreeSet` coi kết quả so sánh bằng 0 là trùng, không gọi `equals`. Thêm tiêu chí phụ bằng `thenComparing`.

</details>

### Thiết kế

<details>
<summary><b>Câu 25:</b> Marker interface là gì? Cho ví dụ.</summary>

Là interface không có phương thức nào, chỉ để đánh dấu. Ví dụ `Serializable`, `Cloneable`. Ngày nay thường thay bằng annotation, nhưng marker interface có lợi thế là một kiểu nên trình biên dịch kiểm tra được.

</details>

<details>
<summary><b>Câu 26:</b> Interface Segregation Principle nói gì?</summary>

Đừng bắt lớp phụ thuộc vào phương thức nó không dùng. Interface lớn nên tách thành nhiều interface nhỏ, mỗi cái một vai trò. Dấu hiệu cần tách là lớp phải để trống hoặc ném `UnsupportedOperationException`.

</details>

<details>
<summary><b>Câu 27:</b> Cần thêm phương thức vào interface đang được 20 lớp cài đặt. Làm thế nào?</summary>

Thêm dưới dạng `default` với cách làm hợp lý mặc định, lớp nào cần thì ghi đè. Nếu không có mặc định hợp lý thì tạo interface mới kế thừa interface cũ.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao service trong Spring thường có interface?</summary>

Để nơi dùng chỉ phụ thuộc vào hợp đồng, thay được phần cài đặt và đưa bản giả vào khi test. Nếu chỉ có một cách cài đặt và không có nhu cầu đó thì không bắt buộc.

</details>

<details>
<summary><b>Câu 29:</b> <code>UserRepository extends JpaRepository&lt;User, Long&gt;</code> không có lớp cài đặt nào, vì sao vẫn chạy?</summary>

Vì Spring Data tự tạo một lớp cài đặt interface đó khi ứng dụng khởi động, rồi đưa đối tượng của lớp đó vào nơi cần.

</details>

<details>
<summary><b>Câu 30:</b> Khi nào không cần tạo interface?</summary>

Với lớp chỉ chứa dữ liệu, lớp tiện ích toàn `static`, hoặc khi chỉ có một cách cài đặt và không có lý do thay đổi. Cần thì tách ra sau, IDE hỗ trợ sẵn.

</details>

---

| [« Bài 7: Lớp trừu tượng](./07-abstract-class.md) | [Về đầu trang](#bài-8-giao-diện-interface) | [Bài 9: Tính trừu tượng »](./09-abstraction.md) |
| :--- | :---: | ---: |
