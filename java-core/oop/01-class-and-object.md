# Bài 1: Lớp và đối tượng (Class and Object)

> **Java Core · OOP · Bài 1/15**
>
> Lớp (class) và đối tượng (object) là nền móng của lập trình hướng đối tượng. Mọi chủ đề phía sau như đóng gói, kế thừa, đa hình hay trừu tượng đều xây dựng trên hai khái niệm này.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt lớp và đối tượng, hiểu ba đặc điểm của một đối tượng
- [x] Khai báo lớp, tạo đối tượng và hiểu chuyện gì xảy ra khi gọi `new`
- [x] Bộ nhớ JVM: stack, heap, metaspace, mỗi thứ (biến cục bộ, đối tượng, thuộc tính, mảng, `static`, chuỗi) được lưu ở đâu và sống bao lâu
- [x] Tham chiếu, `null`, pass by value, String Pool và thu gom rác
- [x] Constructor, `this`, thành viên `static`, giá trị mặc định
- [x] `toString()`, `equals()` và các lỗi hay gặp khi phỏng vấn
- [x] Thứ tự khởi tạo một đối tượng và ví dụ tổng hợp áp dụng toàn bộ kiến thức

**Bản đồ bài học:**

```mermaid
mindmap
  root((Class và Object))
    Khái niệm
      Lớp là bản thiết kế
      Đối tượng là thực thể
      Trạng thái, hành vi, định danh
    Khai báo và sử dụng
      Thuộc tính, phương thức
      Toán tử new
      Toán tử dấu chấm
    Bộ nhớ
      Stack, heap, metaspace
      Tham chiếu và null
      Pass by value
      Garbage Collection
    Khởi tạo
      Constructor và this
      Thứ tự khởi tạo
      Giá trị mặc định
    Thành viên lớp
      static
      toString, equals
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đọc theo đúng thứ tự, mỗi phần dựa trên phần trước.
> 2. **Gõ lại và chạy** từng ví dụ, đoán kết quả **trước khi** chạy rồi so với phần **Kết quả**.
> 3. Với mục 4, tự **vẽ sơ đồ stack và heap** ra giấy cho từng ví dụ, đây là kỹ năng giúp hiểu Java sâu nhất.
> 4. Cuối cùng tự trả lời các câu hỏi ôn tập, câu nào sai thì quay lại phần tương ứng.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Khái niệm](#1-khái-niệm)
2. [Khai báo lớp](#2-khai-báo-lớp)
3. [Tạo và sử dụng đối tượng](#3-tạo-và-sử-dụng-đối-tượng)
4. [Bộ nhớ: dữ liệu được lưu ở đâu](#4-bộ-nhớ-dữ-liệu-được-lưu-ở-đâu)
5. [Constructor](#5-constructor)
6. [Giá trị mặc định](#6-giá-trị-mặc-định)
7. [Thành viên instance và static](#7-thành-viên-instance-và-static)
8. [Từ khóa this](#8-từ-khóa-this)
9. [toString() và equals()](#9-tostring-và-equals)
10. [Ví dụ tổng hợp: thư viện mini](#10-ví-dụ-tổng-hợp-thư-viện-mini)
11. [So sánh lớp và đối tượng](#11-so-sánh-lớp-và-đối-tượng)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

> [!NOTE]
> **Cách chạy thử code:** hầu hết ví dụ đều có `public class Main`, và một số tên lớp như `Point` xuất hiện ở nhiều mục. Mỗi ví dụ nên lưu thành một file `Main.java` riêng, đặt trong thư mục riêng. Ví dụ nào cũng đủ để dán nguyên vào là chạy, trừ những đoạn ngắn không có `Main` chỉ dùng để giải thích.

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn viết chương trình quản lý điểm cho lớp 40 người. Cách nghĩ ra đầu tiên là tạo ba mảng: một mảng tên, một mảng tuổi, một mảng điểm. Bạn An nằm ở vị trí số 0 của cả ba mảng.

Tuần sau thầy yêu cầu sắp xếp theo điểm. Bạn sắp xếp mảng điểm, quên sắp xếp mảng tên, và thế là điểm 9.5 của An chạy sang tên của Bình. Chương trình không báo lỗi gì cả.

Vấn đề nằm ở chỗ: tên, tuổi, điểm của **cùng một người** lại nằm ở **ba nơi khác nhau**. Lập trình hướng đối tượng giải quyết đúng chuyện này: gom mọi thứ thuộc về một sinh viên vào **một chỗ**.

![Bên trái: dữ liệu sinh viên nằm rải ở ba mảng, bên phải: mỗi sinh viên là một đối tượng gom đủ thông tin](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-why-oop.png)

### Lập trình hướng đối tượng (OOP) là gì?

**OOP** (Object-Oriented Programming, lập trình hướng đối tượng) là cách viết chương trình dưới dạng các **đối tượng**. Mỗi đối tượng gom hai thứ vào một chỗ: **dữ liệu** của nó, và **những việc nó làm được**. Cách nghĩ này gần với đời thật: một chiếc xe *có* màu sắc, tốc độ, và *biết* tăng tốc, phanh.

So sánh hai cách viết cùng một bài toán:

```java
class Student {
    String name;
    double score;

    boolean isPassed() {
        return score >= 5;
    }
}

public class Main {
    public static void main(String[] args) {
        // Cách 1: mỗi loại thông tin một mảng, phải tự nhớ vị trí nào của ai
        String[] names = {"An", "Binh"};
        double[] scores = {9.5, 4.0};
        System.out.println(names[0] + " passed: " + (scores[0] >= 5));

        // Cách 2 (OOP): mọi thứ của An nằm trong một đối tượng
        Student an = new Student();
        an.name = "An";
        an.score = 9.5;
        System.out.println(an.name + " passed: " + an.isPassed());
    }
}
```

**Kết quả:**

```text
An passed: true
An passed: true
```

Kết quả giống nhau, nhưng ở cách 2, tên và điểm của An **không thể bị lệch nhau**, và quy định "từ 5 điểm là đậu" chỉ viết một lần trong `isPassed()`. Chưa cần hiểu hết từng dòng, bài này sẽ giải thích lần lượt.

### Bạn cần biết gì trước?

**Chưa từng viết code?** Hãy học [Bài nhập môn Java](../basics/01-java-basics.md) trước. Bài đó đi từ con số 0: cài đặt, biến, `if`, vòng lặp, mảng, hàm.

Đã biết lập trình thì chỉ cần nhìn qua bảng sau. Dòng nào còn lạ thì bấm vào để ôn lại đúng phần đó:

| Kiến thức | Ví dụ | Nghĩa là |
| :--- | :--- | :--- |
| [Biến và kiểu dữ liệu](../basics/01-java-basics.md#2-biến-và-kiểu-dữ-liệu) | `int age = 20;` `String name = "An";` | Một chiếc hộp có tên, chứa một giá trị |
| [In ra màn hình](../basics/01-java-basics.md#1-chương-trình-đầu-tiên) | `System.out.println("Hi");` | Hiện chữ `Hi` rồi xuống dòng |
| [Điều kiện](../basics/01-java-basics.md#5-cho-chương-trình-tự-quyết-định) | `if (age >= 18) { ... }` | Chỉ làm khi điều kiện đúng |
| [Vòng lặp](../basics/01-java-basics.md#6-bắt-máy-làm-đi-làm-lại) | `for (int i = 0; i < 3; i++) { ... }` | Làm lại 3 lần |
| [Mảng](../basics/01-java-basics.md#7-mảng-nhiều-giá-trị-trong-một-biến) | `int[] a = {7, 8, 9};` `a[0]` | Dãy giá trị cùng loại, vị trí đầu tiên là 0 |
| [Hàm (phương thức)](../basics/01-java-basics.md#9-hàm-đặt-tên-cho-một-việc) | `static int add(int a, int b) { return a + b; }` | Nhận đầu vào, trả về kết quả |
| [Hàm `main`](../basics/01-java-basics.md#14-giải-phẫu-từng-phần) | `public static void main(String[] args)` | Nơi chương trình bắt đầu chạy |

### Cài đặt và chạy thử

1. Tải **JDK 21** (bộ công cụ để biên dịch và chạy Java) ở [adoptium.net](https://adoptium.net) và cài như phần mềm bình thường.
2. Cài **IntelliJ IDEA** (các tính năng cơ bản dùng miễn phí), chọn **New Project**, ngôn ngữ **Java**.
3. Trong thư mục `src`, tạo file `Main.java`, dán code vào, bấm nút **Run**.

Không muốn cài gì thì có thể dùng một trang chạy Java trực tuyến, chọn phiên bản 21. Nếu quen dòng lệnh: `javac Main.java` để biên dịch, `java Main` để chạy.

### Lộ trình 15 bài OOP

Chín bài đầu là phần nền, nên học **theo thứ tự**, vì mỗi bài dựa trên bài trước:

![Lộ trình 9 bài: nền tảng, bốn tính chất và công cụ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-roadmap.png)

| Bài | Bạn sẽ trả lời được |
| :--- | :--- |
| **1. Lớp và đối tượng** | Đối tượng là gì, nằm ở đâu trong bộ nhớ? |
| [2. Tính đóng gói](./02-encapsulation.md) | Làm sao để không ai sửa bậy dữ liệu của tôi? |
| [3. Tính kế thừa](./03-inheritance.md) | Làm sao để không phải chép lại code giống nhau? |
| [4. Ghi đè phương thức](./04-method-overriding.md) | Lớp con làm khác lớp cha bằng cách nào? |
| [5. Nạp chồng phương thức](./05-method-overloading.md) | Vì sao nhiều hàm được trùng tên? |
| [6. Tính đa hình](./06-polymorphism.md) | Làm sao bỏ được chuỗi `if/else` dài ngoằng? |
| [7. Lớp trừu tượng](./07-abstract-class.md) | Làm sao bắt lớp con phải viết đủ? |
| [8. Giao diện](./08-interface.md) | Làm sao để các lớp không họ hàng cùng làm một việc? |
| [9. Tính trừu tượng](./09-abstraction.md) | Nên cho người khác thấy gì, giấu gì? |

Sáu bài sau là công cụ dùng hằng ngày trong dự án, học theo thứ tự nào cũng được:

| Bài | Bạn sẽ trả lời được |
| :--- | :--- |
| [10. Lớp lồng nhau](./10-nested-classes.md) | Vì sao có lớp viết bên trong lớp khác? |
| [11. Enum](./11-enum.md) | Làm sao để trạng thái không bao giờ bị gõ sai? |
| [12. Record](./12-record.md) | Vì sao bốn mươi dòng rút còn một dòng? |
| [13. Sealed và pattern matching](./13-sealed-and-pattern-matching.md) | Làm sao để máy nhắc khi mình quên một trường hợp? |
| [14. Sao chép đối tượng](./14-object-copying.md) | Vì sao sửa bản sao mà bản gốc cũng đổi? |
| [15. SOLID](./15-solid.md) | Thế nào là code dễ sửa? |

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Lớp (class)** | Bản thiết kế | Bản vẽ ngôi nhà |
| **Đối tượng (object, instance)** | Thứ cụ thể làm ra từ bản thiết kế | Căn nhà số 12 đã xây xong |
| **Thuộc tính (field)** | Thông tin mà đối tượng có | Màu sơn, số phòng |
| **Phương thức (method)** | Việc mà đối tượng làm được | Mở cửa, bật đèn |
| **Constructor** | Đoạn code chạy lúc tạo đối tượng | Nghi thức bàn giao nhà: ghi tên chủ, giao chìa khóa |
| **Tham chiếu (reference)** | Địa chỉ dẫn tới đối tượng, không phải chính đối tượng | Tờ giấy ghi địa chỉ nhà |
| `null` | Chưa trỏ tới đối tượng nào | Tờ giấy địa chỉ để trống |
| `static` | Của chung cả lớp, không của riêng ai | Quy định chung của khu phố |
| **Biên dịch (compile)** | Dịch code sang dạng máy chạy được, đồng thời kiểm tra lỗi | Biên tập viên soát lỗi trước khi in sách |
| **JVM** | Chương trình chạy code Java sau khi biên dịch | Đầu đọc đĩa |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 5.1 đến 5.3, 8 | Tạo và dùng được đối tượng |
| **Lần hai** | 4.1 đến 4.3, 4.9 đến 4.12, 5.4, 6, 7, 9, 10 | Hiểu tham chiếu và bộ nhớ, tránh lỗi `null` |
| **Khi ôn phỏng vấn** | 4.4 đến 4.8, 4.13, 5.5 | Trả lời được câu hỏi sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Khái niệm

### 1.1. Lớp (Class)

Lớp là **bản thiết kế (khuôn mẫu)** mô tả một loại đối tượng sẽ có những dữ liệu gì và làm được những việc gì. Bản thân lớp chỉ là bản mô tả, chưa phải là một thứ cụ thể tồn tại trong bộ nhớ để sử dụng.

### 1.2. Đối tượng (Object)

Đối tượng là **một thực thể cụ thể được tạo ra từ lớp**, còn gọi là thể hiện (instance) của lớp. Mỗi đối tượng có vùng nhớ riêng để lưu dữ liệu của chính nó, nên từ một lớp có thể tạo ra rất nhiều đối tượng khác nhau.

> [!TIP]
> **Hình dung dễ nhớ:** lớp giống **bản vẽ thiết kế ngôi nhà**, ghi rõ nhà có mấy phòng, cửa ở đâu, sơn màu gì, nhưng không ai ở được trong bản vẽ. Từ một bản vẽ có thể xây **nhiều ngôi nhà thật** (đối tượng), mỗi nhà có địa chỉ riêng, sơn màu khác nhau, sửa nhà này không ảnh hưởng nhà kia.

![Lớp Car là bản thiết kế, ba đối tượng car1, car2, car3 có dữ liệu riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-class-objects.png)

Một số ví dụ khác để thấy rõ mối quan hệ "một lớp, nhiều đối tượng":

| Lớp (khuôn mẫu chung) | Đối tượng (cá thể cụ thể) | Dữ liệu riêng của từng đối tượng |
| :--- | :--- | :--- |
| `Student` | Sinh viên An, sinh viên Bình | Mã số, họ tên, điểm của từng người |
| `BankAccount` | Tài khoản số 123, tài khoản số 456 | Số tài khoản, chủ tài khoản, số dư |
| `Phone` | Điện thoại của An, điện thoại của Bình | Hãng, màu, phần trăm pin |
| `Song` | Bài "Hà Nội mùa thu", bài "Sài Gòn đẹp lắm" | Tên bài, ca sĩ, thời lượng |

### 1.3. Ba đặc điểm của một đối tượng

| Đặc điểm | Ý nghĩa | Ví dụ với chiếc xe |
| :--- | :--- | :--- |
| **Trạng thái** (state) | Dữ liệu của đối tượng tại một thời điểm, lưu trong **thuộc tính** (field) | Hãng Toyota, màu đỏ, tốc độ 50 km/h |
| **Hành vi** (behavior) | Những việc đối tượng làm được, viết thành **phương thức** (method) | Tăng tốc, phanh, hiển thị thông tin |
| **Định danh** (identity) | Mỗi đối tượng là một thực thể riêng biệt trong bộ nhớ | Hai xe cùng hãng, cùng màu, cùng tốc độ vẫn là hai xe khác nhau |

### 1.4. Nhận diện lớp, đối tượng, thuộc tính và phương thức từ đề bài

Khi gặp một bài toán, có thể tìm lớp và các thành phần của nó dựa vào **loại từ** trong đề bài:

| Loại từ trong đề bài | Thường trở thành | Ví dụ |
| :--- | :--- | :--- |
| **Danh từ chung** chỉ một loại sự vật | **Lớp** | sinh viên, môn học, tài khoản |
| **Danh từ riêng**, một cá thể cụ thể | **Đối tượng** | sinh viên An, môn Java |
| **Đặc điểm, số liệu** mô tả sự vật | **Thuộc tính** | mã số, họ tên, điểm, số dư |
| **Động từ**, hành động của sự vật | **Phương thức** | đăng ký, tính điểm, rút tiền |

**Ví dụ đề bài:** "Mỗi **sinh viên** có **mã số**, **họ tên** và **điểm trung bình**. Sinh viên có thể **đăng ký môn học** và **xem kết quả**. Sinh viên **Nguyễn Văn An** mã SV01 có điểm 8.5."

```mermaid
classDiagram
    class Student {
        String id
        String name
        double gpa
        registerCourse(String courseId) void
        showResult() void
    }
```

- "sinh viên" là danh từ chung nên trở thành lớp `Student`.
- "mã số", "họ tên", "điểm trung bình" trở thành thuộc tính `id`, `name`, `gpa`.
- "đăng ký môn học", "xem kết quả" trở thành phương thức `registerCourse()`, `showResult()`.
- "Nguyễn Văn An mã SV01 có điểm 8.5" là một **đối tượng** cụ thể, tạo bằng `new Student()` rồi gán dữ liệu.

---

## 2. Khai báo lớp

### 2.1. Cú pháp

![Lớp Car với ba phần được tô màu: thuộc tính, constructor và phương thức](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-class-anatomy.png)

Lớp được khai báo bằng từ khóa `class`, theo sau là tên lớp và phần thân trong cặp ngoặc nhọn:

```java
class ClassName {
    Type fieldName;              // thuộc tính: dữ liệu của đối tượng

    ClassName() {                // constructor: chạy lúc tạo đối tượng
    }

    ReturnType methodName() {    // phương thức: việc đối tượng làm được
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

**Giải phẫu lớp `Car`:**

```text
class Car {                          <- khai báo lớp, tên lớp là Car

    String brand;                    <- THUỘC TÍNH (trạng thái),
    String color;                       mỗi đối tượng có một bộ riêng
    int speed;

    void accelerate(int amount) {    <- PHƯƠNG THỨC (hành vi)
        speed += amount;                kiểu trả về void, nhận tham số amount,
    }                                   sửa speed của đối tượng đang gọi

    void showInfo() {                <- PHƯƠNG THỨC không tham số,
        System.out.println(...);        đọc thuộc tính để in ra
    }
}                                    <- không viết constructor nên Java
                                        tự thêm Car() {} khi biên dịch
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
| 1. Khai báo | `Car car1` | Tạo biến tham chiếu `car1` kiểu `Car` (một ô trên **stack** nếu là biến cục bộ), lúc này chưa trỏ tới đối tượng nào |
| 2. Cấp phát | `new` | Xin vùng nhớ mới trên **heap**, gán giá trị mặc định cho thuộc tính (xem [mục 6](#6-giá-trị-mặc-định)) |
| 3. Khởi tạo | `Car()` | Constructor chạy để gán giá trị ban đầu, `new` trả về tham chiếu và gán cho `car1` |

![Ba bước của Car car1 = new Car(): khai báo trên stack, cấp phát trên heap, khởi tạo và gán tham chiếu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-new-steps.png)

Mục 4 sẽ phân tích chi tiết ba bước này ở mức bộ nhớ và bytecode.

### 3.2. Truy cập thuộc tính và gọi phương thức

Dùng **toán tử dấu chấm** (`.`) để truy cập thuộc tính và gọi phương thức của một đối tượng. Ví dụ dưới đây chép lại lớp `Car` ở [mục 2.3](#23-ví-dụ-lớp-car) để bạn dán nguyên cả đoạn vào `Main.java` là chạy được:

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

## 4. Bộ nhớ: dữ liệu được lưu ở đâu

Muốn hiểu thật sự lớp và đối tượng, cần biết khi chương trình chạy thì **từng thứ** (biến cục bộ, tham số, đối tượng, thuộc tính, mảng, biến `static`, chuỗi, code của phương thức) nằm ở vùng nhớ nào, sống bao lâu và ai được nhìn thấy nó. Phần này đi từ bức tranh tổng quan của JVM, đến từng vùng nhớ, rồi theo dõi bộ nhớ từng bước qua một chương trình cụ thể.

> [!NOTE]
> Các con số (kích thước đối tượng, kích thước stack, độ sâu đệ quy) trong phần này đo trên **OpenJDK 21, HotSpot JVM, Linux 64-bit**. Đặc tả JVM chỉ quy định **vai trò** của các vùng nhớ, còn cách bố trí cụ thể do từng JVM tự chọn, nên trên máy khác con số có thể chênh lệch một chút nhưng bản chất không đổi.

### 4.1. Bức tranh tổng quan về bộ nhớ JVM

Khi chạy lệnh `java Main`, hệ điều hành cấp cho **JVM** (Java Virtual Machine, máy ảo Java) một vùng bộ nhớ, JVM tự chia vùng nhớ đó thành các khu vực có nhiệm vụ khác nhau:

![Các vùng nhớ của JVM: stack riêng từng thread, heap và metaspace dùng chung](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-jvm-memory.png)

| Vùng nhớ | Riêng hay chung | Chứa gì | Lỗi khi đầy |
| :--- | :--- | :--- | :--- |
| **Stack** (Java stack) | **Riêng** từng thread | Các **khung** (frame) của phương thức đang chạy: biến cục bộ, tham số, `this`, kết quả trung gian | `StackOverflowError` |
| **Heap** | **Chung** cho mọi thread | **Mọi đối tượng** và **mọi mảng**, bên trong là thuộc tính instance. Từ Java 7 (HotSpot) còn chứa **biến `static`** và **String Pool** | `OutOfMemoryError: Java heap space` |
| **Metaspace** (hiện thực của Method Area) | **Chung** | **Thông tin về lớp**: tên lớp, danh sách thuộc tính, phương thức, **bytecode** của phương thức, constant pool | `OutOfMemoryError: Metaspace` |
| **PC Register** | **Riêng** từng thread | Vị trí lệnh bytecode đang chạy của thread đó | Không |
| **Native Method Stack** | **Riêng** từng thread | Dùng khi gọi phương thức viết bằng C/C++ (phương thức `native`) | `StackOverflowError` |

Với lập trình hằng ngày và phỏng vấn, cần nắm chắc ba vùng: **stack**, **heap** và **metaspace**.

### 4.2. Stack: nơi các phương thức chạy

**Stack** (ngăn xếp) hoạt động theo nguyên tắc **LIFO** (Last In First Out, vào sau ra trước), giống một chồng đĩa: đĩa đặt vào sau cùng được lấy ra đầu tiên.

**Mỗi lần gọi một phương thức**, JVM đẩy (push) lên đỉnh stack một **khung** (stack frame) dành riêng cho lần gọi đó. **Khi phương thức kết thúc** (chạy hết, gặp `return` hoặc ném ngoại lệ), khung đó bị lấy ra (pop) và **toàn bộ biến trong khung biến mất ngay lập tức**, không cần bộ thu gom rác.

![Các khung được đẩy lên khi gọi phương thức và lấy ra khi phương thức kết thúc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-stack-frames.png)

Một khung gồm ba phần chính:

| Thành phần | Chứa gì |
| :--- | :--- |
| **Mảng biến cục bộ** (local variable array) | Các ô đánh số 0, 1, 2, ... chứa **tham số** và **biến cục bộ**. Với phương thức instance và constructor, ô số 0 luôn là **`this`** |
| **Ngăn xếp toán hạng** (operand stack) | Chỗ tạm để tính toán, ví dụ tính `speed + amount` thì đẩy hai giá trị vào, cộng, rồi lấy kết quả ra |
| **Dữ liệu khung** (frame data) | Thông tin để quay về phương thức gọi khi kết thúc, liên kết tới constant pool của lớp |

Mỗi ô trong mảng biến cục bộ chứa **một trong hai thứ**:

- **Giá trị** thật sự, nếu biến có kiểu nguyên thủy (`int`, `long`, `double`, `boolean`, `char`, ...).
- **Tham chiếu** trỏ tới đối tượng trên heap, nếu biến có kiểu đối tượng (`Car`, `String`, mảng, ...). Stack **không bao giờ** chứa bản thân đối tượng.

**Xem tận mắt bằng bytecode.** Công cụ `javap -c` (có sẵn trong JDK) cho xem bytecode mà `javac` sinh ra. Với lớp `Car` ở mục 2.3 và đoạn `main` sau:

```java
public class Main {
    public static void main(String[] args) {
        Car car1 = new Car();
        car1.accelerate(50);
    }
}
```

Chạy `javac Main.java` rồi `javap -c Main`, phần `main` cho ra:

```text
public static void main(java.lang.String[]);
  Code:
     0: new           #7                  // class Car
     3: dup
     4: invokespecial #9                  // Method Car."<init>":()V
     7: astore_1
     8: aload_1
     9: bipush        50
    11: invokevirtual #10                 // Method Car.accelerate:(I)V
    14: return
```

**Giải thích:**

- `new`: cấp phát vùng nhớ cho một đối tượng `Car` **trên heap**, gán giá trị mặc định cho các thuộc tính, rồi đẩy **tham chiếu** tới đối tượng vào ngăn xếp toán hạng.
- `dup`: nhân đôi tham chiếu đó, vì một bản sẽ bị lệnh sau "tiêu thụ".
- `invokespecial Car."<init>"`: gọi **constructor** (trong bytecode constructor có tên là `<init>`) trên đối tượng vừa tạo, dùng hết một bản tham chiếu.
- `astore_1`: cất bản tham chiếu còn lại vào **ô số 1** của mảng biến cục bộ, đó chính là biến `car1`. Ô số 0 là tham số `args`.
- `aload_1`, `bipush 50`, `invokevirtual`: lấy `car1` và số 50 ra, gọi `accelerate(50)` trên đối tượng mà `car1` trỏ tới.

Đây chính là ba bước của `new` ở [mục 3.1](#31-chuyện-gì-xảy-ra-khi-gọi-new) nhìn ở mức bytecode. Còn bytecode của phương thức `accelerate(int amount)` trong lớp `Car`:

```text
void accelerate(int);
  Code:
     0: aload_0
     1: dup
     2: getfield      #7                  // Field speed:I
     5: iload_1
     6: iadd
     7: putfield      #7                  // Field speed:I
    10: return
```

`aload_0` nạp **`this`** từ ô số 0, `iload_1` nạp tham số `amount` từ ô số 1. Như vậy **`this` thực chất là một tham số ẩn** mà JVM tự truyền vào mọi phương thức instance, nhờ đó `car1.accelerate(50)` biết phải sửa `speed` của `car1` chứ không phải của xe khác.

**Stack có kích thước giới hạn.** Trên HotSpot Linux 64-bit, mỗi thread mặc định có stack **1 MB** (chỉnh bằng tùy chọn `-Xss`, ví dụ `java -Xss4m Main`). Gọi đệ quy không có điểm dừng làm các khung chồng lên mãi cho đến khi hết chỗ:

```java
public class Main {
    static int depth = 0;

    static void recurse() {
        depth++;
        recurse();
    }

    public static void main(String[] args) {
        try {
            recurse();
        } catch (StackOverflowError e) {
            System.out.println("Error: " + e.getClass().getSimpleName());
            System.out.println("Depth > 1000: " + (depth > 1000));
        }
    }
}
```

**Kết quả:**

```text
Error: StackOverflowError
Depth > 1000: true
```

**Giải thích:**

- Mỗi lần `recurse()` gọi chính nó lại đẩy thêm một khung mới, không khung nào được lấy ra vì không lần gọi nào kết thúc.
- Khi stack đầy, JVM ném `StackOverflowError`. Nếu in trực tiếp `depth`, trên máy thử nghiệm được khoảng 23 nghìn lần gọi với stack mặc định 1 MB, khoảng 3,6 nghìn với `-Xss256k` và khoảng 100 nghìn với `-Xss4m`. Con số thay đổi theo máy và theo số biến cục bộ trong mỗi khung.

> [!TIP]
> Vì mỗi thread có **stack riêng**, biến cục bộ của thread này thread khác **không nhìn thấy được**. Do đó biến cục bộ luôn an toàn khi chạy nhiều luồng (thread-safe), còn đối tượng trên heap thì có thể bị nhiều thread cùng đọc ghi, đây là gốc rễ của các lỗi đồng thời sẽ học ở phần Multithreading.

### 4.3. Heap: nơi các đối tượng sống

**Heap** là vùng nhớ lớn, dùng chung cho mọi thread, chứa:

- **Mọi đối tượng** tạo bằng `new`, **bất kể** câu lệnh `new` được viết ở đâu (trong `main`, trong một phương thức nhỏ, trong vòng lặp).
- **Mọi mảng**, kể cả mảng kiểu nguyên thủy như `int[]`, `double[]`, vì trong Java mảng cũng là đối tượng.
- **Thuộc tính instance** của đối tượng, nằm **bên trong** vùng nhớ của chính đối tượng đó. Thuộc tính kiểu nguyên thủy chứa giá trị, thuộc tính kiểu đối tượng chứa tham chiếu tới một đối tượng khác cũng trên heap.

**Bên trong một đối tượng có gì?** Trên HotSpot 64-bit, mỗi đối tượng gồm ba phần:

![Bố cục bộ nhớ của Point, Car và int[3]: header, thuộc tính, phần đệm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-object-layout.png)

| Phần | Kích thước | Ý nghĩa |
| :--- | :--- | :--- |
| **Mark word** | 8 byte | Mã băm (`hashCode`), thông tin khóa khi đồng bộ (`synchronized`), tuổi của đối tượng dùng cho GC |
| **Class pointer** | 4 byte | Con trỏ tới thông tin lớp trong metaspace, nhờ nó JVM biết đối tượng thuộc lớp nào để gọi đúng phương thức |
| **Dữ liệu thuộc tính** | Tùy lớp | `int` 4 byte, `long`, `double` 8 byte, mỗi tham chiếu 4 byte |
| **Đệm** (padding) | 0 đến 7 byte | Kích thước đối tượng luôn được làm tròn lên bội số của 8 |

Mảng có thêm 4 byte lưu **độ dài** (`length`) trong header. Kích thước đo thực tế bằng `Instrumentation.getObjectSize()`:

| Đối tượng | Tính toán | Kích thước |
| :--- | :--- | :---: |
| `new Empty()` (lớp rỗng) | 12 header + 4 đệm | 16 byte |
| `new Point()` (`int x, y`) | 12 + 4 + 4 = 20, đệm thành | 24 byte |
| `new Car()` (`String brand, color`, `int speed`) | 12 + 4 + 4 + 4 | 24 byte |
| `new int[3]` | 16 header + 3 × 4 = 28, đệm thành | 32 byte |
| `new double[3]` | 16 + 3 × 8 | 40 byte |
| `new Car[3]` | 16 + 3 × 4 (ba tham chiếu `null`) = 28, đệm thành | 32 byte |

**Giải thích:**

- Tham chiếu chỉ tốn 4 byte vì HotSpot mặc định bật **compressed oops** (nén tham chiếu) khi heap nhỏ hơn 32 GB, nếu tắt (`-XX:-UseCompressedOops`) thì mỗi tham chiếu tốn 8 byte và `new Car()` thành 32 byte.
- Kích thước của `new Car()` **không** tính chuỗi `"Toyota"` mà `brand` trỏ tới, vì chuỗi đó là một đối tượng **riêng** trên heap, `Car` chỉ giữ tham chiếu 4 byte tới nó.
- `new Car[3]` chỉ tốn 32 byte vì nó chứa ba tham chiếu `null`, chưa có đối tượng `Car` nào (xem [mục 4.12](#412-mảng-đối-tượng)).

**Heap cũng có giới hạn.** Kích thước tối đa chỉnh bằng `-Xmx` (mặc định khoảng 1/4 RAM của máy). Liên tục tạo đối tượng mà vẫn giữ tham chiếu tới chúng thì GC không dọn được, đến lúc heap đầy:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<byte[]> list = new ArrayList<>();
        try {
            while (true) {
                list.add(new byte[1024 * 1024]);
            }
        } catch (OutOfMemoryError e) {
            int created = list.size();
            list = null;
            System.out.println("Error: " + e.getMessage());
            System.out.println("Created some 1MB arrays: " + (created > 0));
        }
    }
}
```

Chạy với heap tối đa 32 MB: `java -Xmx32m Main`

**Kết quả:**

```text
Error: Java heap space
Created some 1MB arrays: true
```

**Giải thích:**

- Mỗi vòng lặp tạo một mảng 1 MB trên heap, và `list` vẫn giữ tham chiếu tới mọi mảng nên GC không thu hồi được mảng nào.
- Khi không còn chỗ, JVM ném `OutOfMemoryError` với thông báo `Java heap space`.
- `list = null;` bỏ tham chiếu tới danh sách để GC dọn được các mảng, nhờ đó các lệnh in phía sau có bộ nhớ để chạy.

> [!NOTE]
> **Heap chia thế hệ.** Phần lớn đối tượng "chết trẻ" (ví dụ đối tượng tạm trong một phương thức), nên GC chia heap thành **Young Generation** (nơi đối tượng mới được tạo, dọn thường xuyên và nhanh) và **Old Generation** (nơi chứa đối tượng sống lâu, sống sót qua nhiều lần dọn). Chi tiết thuộc phần JVM nâng cao.

### 4.4. Metaspace và biến static

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Metaspace** lưu **thông tin về lớp** (class metadata), được nạp khi lớp được dùng lần đầu: tên lớp, lớp cha, danh sách thuộc tính và kiểu của chúng, danh sách phương thức, **bytecode của từng phương thức**, constant pool.

Điều này dẫn tới một ý rất quan trọng:

> [!IMPORTANT]
> **Code của phương thức chỉ có một bản duy nhất** trong metaspace, dùng chung cho mọi đối tượng của lớp. Tạo 1 triệu đối tượng `Car` thì có 1 triệu bộ thuộc tính trên heap, nhưng `accelerate()` vẫn chỉ có một bản. Mỗi lần gọi, JVM truyền `this` vào để phương thức biết đang làm việc với đối tượng nào (xem bytecode `aload_0` ở [mục 4.2](#42-stack-nơi-các-phương-thức-chạy)).

**Biến `static` nằm ở đâu?** Đây là câu hỏi phỏng vấn hay bị trả lời sai vì vị trí đã thay đổi qua các phiên bản:

| Phiên bản HotSpot | Thông tin lớp (metadata) | Biến `static` | String Pool |
| :--- | :--- | :--- | :--- |
| Java 6 trở về trước | PermGen (vùng cố định, thuộc heap của JVM) | PermGen | PermGen |
| Java 7 | PermGen | **Heap**, nằm trong đối tượng `java.lang.Class` của lớp | **Heap** |
| Java 8 trở đi | **Metaspace** (bộ nhớ native, ngoài heap) | **Heap**, nằm trong đối tượng `java.lang.Class` của lớp | **Heap** |

**Giải thích:**

- Khi nạp một lớp, JVM tạo một đối tượng đặc biệt kiểu `java.lang.Class` đại diện cho lớp đó (chính là đối tượng mà `Car.class` trả về). Từ Java 7, **biến `static` được lưu bên trong đối tượng `Class` này, trên heap**.
- Theo **đặc tả** JVM, biến `static` thuộc về Method Area, nên nhiều tài liệu vẫn ghi "biến static nằm ở method area". Câu trả lời đầy đủ khi phỏng vấn: theo đặc tả là method area, còn trên HotSpot từ Java 8 thì thông tin lớp nằm ở metaspace, giá trị biến `static` nằm trên heap cùng đối tượng `Class`.
- Dù nằm ở đâu, bản chất không đổi: biến `static` có **đúng một bản cho cả lớp**, được tạo khi lớp được nạp và tồn tại chừng nào lớp còn được nạp (thường là suốt chương trình).
- Nếu biến `static` là tham chiếu (ví dụ `static List<String> cache = new ArrayList<>();`) thì đối tượng `ArrayList` nằm trên heap và **không bao giờ bị GC dọn** chừng nào lớp còn đó. Đây là nguyên nhân rò rỉ bộ nhớ (memory leak) phổ biến khi cứ thêm phần tử vào `cache` mà không xóa.

### 4.5. Bảng tra: thứ gì được lưu ở đâu

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Thứ cần lưu | Ví dụ | Nằm ở đâu | Sống bao lâu |
| :--- | :--- | :--- | :--- |
| Biến cục bộ kiểu nguyên thủy | `int x = 5;` trong `main` | **Stack**, ô chứa trực tiếp giá trị `5` | Đến khi phương thức kết thúc |
| Biến cục bộ kiểu đối tượng | `Car car1` trong `main` | **Stack** chứa **tham chiếu**, đối tượng mà nó trỏ tới nằm trên **heap** | Biến: đến khi phương thức kết thúc. Đối tượng: đến khi không còn tham chiếu nào |
| Tham số của phương thức | `amount` trong `accelerate(int amount)` | **Stack**, trong khung của phương thức đó | Đến khi phương thức kết thúc |
| `this` | Trong phương thức instance, constructor | **Stack**, ô số 0 của khung | Đến khi phương thức kết thúc |
| Đối tượng | `new Car()` | **Heap** (kể cả khi `new` viết trong phương thức) | Đến khi GC thu hồi |
| Thuộc tính instance kiểu nguyên thủy | `int speed` của `Car` | **Heap**, bên trong đối tượng | Cùng vòng đời với đối tượng |
| Thuộc tính instance kiểu đối tượng | `String brand` của `Car` | **Heap**, bên trong đối tượng chứa **tham chiếu**, chuỗi là đối tượng riêng cũng trên heap | Cùng vòng đời với đối tượng |
| Mảng (mọi loại) | `new int[3]`, `new Car[3]` | **Heap** | Đến khi GC thu hồi |
| Biến `static` | `static int count` | **Heap**, trong đối tượng `Class` (HotSpot Java 7+) | Chừng nào lớp còn được nạp |
| Chuỗi literal | `"Java"` | **Heap**, trong String Pool (xem [mục 4.8](#48-string-và-string-pool)) | Thường là suốt chương trình |
| Code của phương thức, thông tin lớp | Bytecode của `accelerate()` | **Metaspace** | Chừng nào lớp còn được nạp |

> [!CAUTION]
> **Hiểu sai thường gặp:** "kiểu nguyên thủy nằm trên stack, đối tượng nằm trên heap". Câu đúng là: **biến cục bộ** nằm trên stack, **đối tượng** nằm trên heap. Một biến `int` vẫn nằm trên **heap** nếu nó là **thuộc tính** của đối tượng (như `speed` của `Car`) hoặc là phần tử của mảng (`new int[3]`). Vị trí phụ thuộc vào **biến được khai báo ở đâu**, không phụ thuộc vào kiểu của nó.

### 4.6. Theo dõi bộ nhớ từng bước qua một chương trình

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
class Student {
    static int count = 0;

    String name;
    int age;
    double[] scores;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
        this.scores = new double[3];
        count++;
    }
}

public class Main {
    static Student create(String name, int age) {
        Student s = new Student(name, age);
        s.scores[0] = 8.5;
        return s;
    }

    public static void main(String[] args) {
        int x = 5;
        int y = x;
        y = 10;

        Student st = create("An", 20);

        System.out.println(x + " " + y);
        System.out.println(st.name + " " + st.age + " " + st.scores[0]);
        System.out.println(Student.count);
    }
}
```

**Kết quả:**

```text
5 10
An 20 8.5
1
```

Để sơ đồ gọn và không bị chồng mũi tên, ta đặt cho mỗi đối tượng trên heap một "địa chỉ" tượng trưng như `@A`, `@B`. Một ô ghi `= @A` nghĩa là ô đó chứa **tham chiếu** trỏ tới đối tượng `@A`. Java không cho lập trình viên xem địa chỉ thật, các ký hiệu này chỉ để minh họa.

**Bước 1:** `main` vừa chạy xong ba dòng `int x = 5; int y = x; y = 10;`.

```text
          STACK (thread main)                         HEAP
   +----------------------------------+
   | main             <- đỉnh stack   |     @R  String[0] (mảng args rỗng)
   |   args = @R                      |
   |   x    = 5                       |
   |   y    = 10                      |
   |   st   = (chưa có giá trị)       |
   +----------------------------------+
```

- `x` và `y` là biến cục bộ kiểu `int` nên ô của chúng chứa **trực tiếp giá trị**.
- `int y = x;` **sao chép giá trị** 5 sang ô `y`, hai ô hoàn toàn độc lập, nên `y = 10` chỉ sửa ô `y`, ô `x` vẫn là 5. Đây là lý do dòng đầu in ra `5 10`.
- `args` là biến tham chiếu, trỏ tới mảng `String[]` mà JVM tạo trên heap khi gọi `main`.

**Bước 2:** `main` gọi `create("An", 20)`, `create` gọi `new Student(name, age)`, constructor vừa chạy xong dòng `count++;`.

```text
          STACK (thread main)                         HEAP
   +----------------------------------+
   | Student(...)     <- đỉnh stack   |     @A  Student
   |   this = @A                      |         +-------------------------+
   |   name = @S                      |         | name   = @S             |
   |   age  = 20                      |         | age    = 20             |
   +----------------------------------+         | scores = @B             |
   | create                           |         +-------------------------+
   |   name = @S                      |
   |   age  = 20                      |     @B  double[3]
   |   s    = (chưa có giá trị)       |         +-------------------------+
   +----------------------------------+         | [0.0, 0.0, 0.0]         |
   | main                             |         +-------------------------+
   |   args = @R                      |
   |   x    = 5                       |     @S  String "An" (trong String Pool)
   |   y    = 10                      |     @R  String[0]
   |   st   = (chưa có giá trị)       |
   +----------------------------------+     Class Student: static count = 1
```

- Có **ba khung** chồng lên nhau: `main` ở dưới cùng, `create` ở giữa, constructor `Student(...)` ở trên cùng. Mỗi khung có biến riêng, tham số `name`, `age` của `create` và của constructor là **các ô khác nhau**, chỉ được sao chép cùng giá trị.
- `new Student(...)` tạo đối tượng `@A` trên **heap**. Thuộc tính `age` kiểu `int` nằm **bên trong đối tượng trên heap**, không phải trên stack.
- `this.scores = new double[3];` tạo thêm một đối tượng mảng riêng `@B`, thuộc tính `scores` chỉ giữ tham chiếu tới mảng đó, các phần tử mảng nhận giá trị mặc định `0.0`.
- Ba chỗ là `name` của `create`, `name` của constructor và thuộc tính `name` của `@A` đều chứa `@S`, tức là cùng trỏ tới **một** chuỗi `"An"` trong String Pool, không có bản sao chuỗi nào được tạo ra.
- `this` trong khung constructor chứa `@A`, đó là cách constructor biết đang khởi tạo đối tượng nào.
- `s` trong `create` chưa có giá trị vì lệnh `new` chưa trả về.
- `count` thuộc về lớp chứ không thuộc đối tượng `@A`, nên được vẽ riêng: chỉ có một bản, lưu cùng đối tượng `Class` của `Student`.

Cùng thời điểm ở bước 2, vẽ bằng mũi tên cho dễ hình dung:

![Bộ nhớ khi constructor Student đang chạy: ba khung trên stack, đối tượng Student, mảng double và chuỗi An trên heap](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-memory-walkthrough.png)

**Bước 3:** constructor chạy xong, `create` gán `s = @A`, sửa `s.scores[0] = 8.5`, chạy `return s;` rồi kết thúc, `main` nhận kết quả vào `st`.

```text
          STACK (thread main)                         HEAP
   +----------------------------------+
   | main             <- đỉnh stack   |     @A  Student
   |   args = @R                      |         +-------------------------+
   |   x    = 5                       |         | name   = @S             |
   |   y    = 10                      |         | age    = 20             |
   |   st   = @A                      |         | scores = @B             |
   +----------------------------------+         +-------------------------+

     Khung Student(...) và khung create     @B  double[3]
     đã bị lấy ra khỏi stack, các biến          +-------------------------+
     this, name, age, s không còn nữa.          | [8.5, 0.0, 0.0]         |
                                                +-------------------------+

                                            @S  String "An" (trong String Pool)
                                            @R  String[0]

                                            Class Student: static count = 1
```

- Khi constructor và `create` kết thúc, **khung của chúng bị xóa khỏi stack**, các biến `this`, `name`, `age`, `s` không còn nữa.
- Nhưng đối tượng `@A` **vẫn còn sống** vì nó nằm trên heap, không thuộc về khung nào, và `return s;` đã trả **tham chiếu** `@A` về cho `st`. Đây là ý quan trọng nhất của cả phần này: **đối tượng được tạo trong một phương thức vẫn dùng được sau khi phương thức đó kết thúc**, miễn là còn tham chiếu trỏ tới nó.
- `s.scores[0] = 8.5` sửa phần tử của mảng `@B` trên heap, nên `st.scores[0]` đọc ra `8.5`.
- Nếu `create` không `return s;` (ví dụ kiểu trả về là `void`) thì sau khi nó kết thúc, không còn tham chiếu nào tới `@A` và `@B`, cả hai trở thành rác chờ GC dọn.
- `Student.count` là 1 vì mới tạo một đối tượng.

> [!NOTE]
> **Escape analysis.** Trình biên dịch JIT của HotSpot có thể phát hiện một đối tượng **không bao giờ thoát ra ngoài** phương thức (không được trả về, không được gán vào thuộc tính hay biến `static`) và tối ưu bằng cách không cấp phát nó trên heap mà tách thành các biến cục bộ (scalar replacement). Đây chỉ là tối ưu ngầm để chạy nhanh hơn, kết quả chương trình không đổi, nên khi lập luận về code luôn coi **mọi đối tượng đều nằm trên heap**.

### 4.7. So sánh stack và heap

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Tiêu chí | Stack | Heap |
| :--- | :--- | :--- |
| Chứa | Khung phương thức: biến cục bộ, tham số, `this` | Đối tượng, mảng, thuộc tính instance, biến `static`, String Pool |
| Phạm vi | Riêng từng thread | Dùng chung cho mọi thread |
| Cấp phát và giải phóng | Tự động khi gọi và kết thúc phương thức (đẩy, lấy khung) | Cấp phát bằng `new`, giải phóng bởi **Garbage Collector** |
| Tốc độ | Rất nhanh, chỉ cần dịch đỉnh stack | Chậm hơn, cần tìm chỗ trống và tốn công dọn rác |
| Kích thước | Nhỏ, mặc định khoảng 1 MB mỗi thread (`-Xss`) | Lớn, mặc định khoảng 1/4 RAM (`-Xmx`) |
| Vòng đời dữ liệu | Gắn với lần gọi phương thức | Độc lập với phương thức, sống đến khi không còn tham chiếu |
| An toàn đa luồng | Có, thread khác không nhìn thấy | Không tự động, cần đồng bộ khi nhiều thread cùng sửa |
| Lỗi khi đầy | `StackOverflowError` (thường do đệ quy không dừng) | `OutOfMemoryError: Java heap space` (giữ quá nhiều đối tượng) |

> [!TIP]
> **Vì sao phải chia hai vùng?** Biến cục bộ có vòng đời rất rõ ràng (gắn với lần gọi phương thức) nên đặt trên stack để cấp phát và xóa gần như miễn phí. Còn đối tượng có thể cần sống lâu hơn phương thức tạo ra nó, có thể được nhiều phương thức, nhiều thread cùng dùng, nên phải đặt ở vùng chung (heap) và để GC quyết định khi nào xóa.

### 4.8. String và String Pool

*Phần nâng cao, lần đầu học có thể bỏ qua.*

`String` là đối tượng nên luôn nằm trên heap, nhưng chuỗi viết trực tiếp trong code (**literal**, như `"Java"`) được JVM gom vào một khu riêng trên heap gọi là **String Pool**: mỗi nội dung chỉ lưu **một bản**, mọi literal giống nhau dùng chung bản đó.

```java
public class Main {
    public static void main(String[] args) {
        String s1 = "Java";
        String s2 = "Java";
        String s3 = new String("Java");

        System.out.println(s1 == s2);
        System.out.println(s1 == s3);
        System.out.println(s1 == s3.intern());
        System.out.println(s1.equals(s3));
    }
}
```

**Kết quả:**

```text
true
false
true
true
```

![s1 và s2 cùng trỏ một chuỗi trong String Pool, s3 trỏ chuỗi mới ngoài Pool](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-string-pool.png)

**Giải thích:**

- `s1` và `s2` cùng là literal `"Java"` nên cùng trỏ tới **một** đối tượng trong String Pool, `s1 == s2` là `true`.
- `new String("Java")` luôn tạo **đối tượng mới** trên heap, ngoài Pool, nên `s1 == s3` là `false` dù cùng nội dung.
- `intern()` trả về bản chuỗi trong Pool có cùng nội dung, nên `s1 == s3.intern()` là `true`.
- So sánh nội dung chuỗi luôn dùng `equals()`, không dùng `==`.
- `String` là lớp **bất biến** (immutable), nhờ vậy nhiều biến dùng chung một đối tượng trong Pool mà không sợ bị ai sửa mất (xem bài [Encapsulation](./02-encapsulation.md), mục lớp bất biến).
- Đọc kỹ hơn ở [bài So sánh chuỗi và String Pool](../strings/02-string-comparison-and-pool.md).

### 4.9. Gán tham chiếu không tạo bản sao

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

![p1 và p2 cùng trỏ một Point, p3 trỏ Point khác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-reference-assign.png)

**Giải thích:**

- `Point p2 = p1;` chỉ **sao chép tham chiếu**, `p1` và `p2` cùng trỏ tới **một** đối tượng, nên `p2.x = 10` cũng làm `p1.x` thành 10.
- `==` với biến tham chiếu so sánh **hai biến có trỏ tới cùng một đối tượng hay không**: `p1 == p2` là true, còn `p3` là đối tượng khác dù cùng giá trị nên `p1 == p3` là false.

> [!TIP]
> Muốn tạo **bản sao thực sự** thì phải tạo đối tượng mới và sao chép từng thuộc tính, cách thường dùng là **copy constructor** (xem [mục 5.4](#54-copy-constructor)).

### 4.10. Java truyền tham số theo giá trị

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

![Trong replace(), b là bản sao tham chiếu, gán b sang Box mới không ảnh hưởng box của main](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-pass-by-value.png)

**Giải thích:**

- Trong `change()`, `b` là bản sao tham chiếu nhưng **vẫn trỏ cùng đối tượng** với `box`, nên `b.value = 100` sửa đúng đối tượng đó.
- Trong `replace()`, `b = new Box();` chỉ làm **bản sao `b`** trỏ sang đối tượng mới, `box` bên ngoài vẫn trỏ đối tượng cũ nên vẫn in ra 100.
- Khi `replace()` kết thúc, `b` bị xóa khỏi stack, đối tượng có `value = 999` không còn ai trỏ tới nên trở thành rác.

### 4.11. Giá trị null

Biến tham chiếu mang giá trị `null` nghĩa là **không trỏ tới đối tượng nào**. Gọi phương thức hoặc truy cập thuộc tính qua biến `null` gây lỗi lúc chạy `NullPointerException`. Đoạn trích dưới đây đặt trong `main` (cùng file với lớp `Car`):

```java
Car car = null;
car.showInfo();
```

- Chương trình **vẫn biên dịch được**, nhưng khi chạy tới dòng thứ hai thì ném `NullPointerException`.
- Với tham chiếu có thể là `null`, cần kiểm tra trước khi dùng, ví dụ `if (car != null)`.
- Về bộ nhớ, `null` chỉ là một **giá trị đặc biệt của ô tham chiếu**, ô `car` trên stack vẫn tồn tại nhưng không trỏ đi đâu, và **không có đối tượng nào** được tạo trên heap.

### 4.12. Mảng đối tượng

> [!WARNING]
> `new Car[3]` **không** tạo ra ba chiếc xe. Lệnh này chỉ tạo một mảng gồm **ba ô tham chiếu có giá trị `null`**.

Ví dụ dưới dùng một lớp `Car` rút gọn, chỉ có hãng xe:

```java
class Car {
    String brand;
}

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

**Bộ nhớ ngay sau `new Car[3]`:** chỉ có **một** đối tượng trên heap là mảng, chứa ba ô tham chiếu rỗng.

```text
          STACK                         HEAP
   +------------------+
   | main             |     @M  Car[3]
   |   args = @R      |         +-------------------------+
   |   cars = @M      |         | [null, null, null]      |
   +------------------+         +-------------------------+
```

**Bộ nhớ sau vòng lặp:** heap có mảng và **ba** đối tượng `Car` (chưa tính ba chuỗi `"Car 1"`, `"Car 2"`, `"Car 3"`), mỗi ô mảng chứa tham chiếu tới một đối tượng `Car` riêng.

```text
          STACK                         HEAP
   +------------------+
   | main             |     @M  Car[3]
   |   args = @R      |         +-------------------------+
   |   cars = @M      |         | [@C1, @C2, @C3]         |
   +------------------+         +-------------------------+

                            @C1 Car { brand = "Car 1", color = null, speed = 0 }
                            @C2 Car { brand = "Car 2", color = null, speed = 0 }
                            @C3 Car { brand = "Car 3", color = null, speed = 0 }
```

So với mảng kiểu nguyên thủy như `new int[3]`, các ô chứa **trực tiếp giá trị** `[0, 0, 0]` chứ không chứa tham chiếu, nên không cần `new` thêm gì cho từng phần tử.

### 4.13. Thu gom rác (Garbage Collection)

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Java **không** yêu cầu lập trình viên tự giải phóng bộ nhớ như `free()` trong C hay `delete` trong C++. Việc dọn heap do **Garbage Collector** (GC, bộ thu gom rác) của JVM tự làm.

**GC dựa vào đâu để biết đối tượng nào là rác?** GC bắt đầu từ một tập điểm xuất phát gọi là **GC roots**, rồi đi theo mọi tham chiếu để đánh dấu những đối tượng **còn với tới được** (reachable). Đối tượng nào không được đánh dấu là rác.

| GC root | Ví dụ |
| :--- | :--- |
| Biến cục bộ, tham số trong các khung **đang có trên stack** của mọi thread | `car1` trong `main` đang chạy |
| Biến `static` của các lớp đã nạp | `static List<String> cache` |
| Thread đang chạy, tham chiếu do JVM hoặc code native giữ | Đối tượng `Thread` của luồng `main` |

![GC đi từ GC roots theo tham chiếu, đối tượng không với tới được là rác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-gc-roots.png)

**Giải thích:**

- Đối tượng `Student`, mảng `double[3]` và chuỗi `"An"` với tới được từ biến `st` (một GC root) nên còn sống.
- Hai đối tượng `Car X` và `Car Y` trỏ lẫn nhau nhưng **không có đường nào đi từ GC root tới chúng**, nên cả hai đều là rác. Đây là điểm khác với cách "đếm số tham chiếu" (reference counting): Java không xét "còn ai trỏ tới không" mà xét "**còn với tới được từ GC root không**", nhờ vậy vòng tham chiếu không làm rò rỉ bộ nhớ.

Một đối tượng thường trở thành rác khi:

- Biến tham chiếu duy nhất tới nó được gán `null` hoặc gán sang đối tượng khác.
- Phương thức chứa biến tham chiếu duy nhất tới nó **kết thúc**, khung bị lấy khỏi stack (như đối tượng `value = 999` ở [mục 4.10](#410-java-truyền-tham-số-theo-giá-trị)).
- Đối tượng chứa tham chiếu tới nó cũng trở thành rác.

> [!NOTE]
> - Đối tượng là rác **không** bị thu hồi ngay lập tức, GC tự chọn thời điểm chạy (thường khi vùng Young Generation đầy).
> - `System.gc()` chỉ là **gợi ý** cho JVM, không bắt buộc JVM chạy thu gom rác ngay.
> - GC chỉ dọn **heap**. Stack không cần GC vì khung tự biến mất khi phương thức kết thúc.

> [!WARNING]
> Có GC **không có nghĩa** là không thể rò rỉ bộ nhớ. Nếu chương trình **vẫn giữ tham chiếu** tới những đối tượng không còn dùng nữa (ví dụ cứ thêm vào một danh sách `static` mà không bao giờ xóa), GC coi chúng là còn sống và không dọn, heap đầy dần cho tới `OutOfMemoryError`.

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

![Lớp không có constructor thì tạo được Book với title null, lớp có constructor Book(String title) thì bắt buộc đưa tên sách](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-constructor.png)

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

```mermaid
flowchart LR
    A["new Student()"] --> B["Student()"]
    B -- "this(#quot;Unknown#quot;, 18)" --> D["Student(String name, int age)<br/>this.name = name<br/>this.age = age"]
    C["new Student(#quot;An#quot;)"] --> E["Student(String name)"]
    E -- "this(name, 18)" --> D
    F["new Student(#quot;Binh#quot;, 20)"] --> D
```

Dù gọi `new` với constructor nào, cuối cùng việc gán thuộc tính đều đi về **một constructor duy nhất**, muốn thêm kiểm tra dữ liệu (ví dụ tuổi không âm) chỉ cần sửa ở đó.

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

### 5.5. Thứ tự khởi tạo một đối tượng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Ngoài constructor, Java còn hai chỗ khác có thể chạy code khi khởi tạo: **khởi tạo thuộc tính tại chỗ** (`int a = 10;`) và **khối khởi tạo** (initializer block, một khối `{ ... }` viết thẳng trong lớp). Thêm `static` phía trước thì thành **khối static**, chạy cho lớp chứ không cho từng đối tượng.

```java
class Demo {
    static int created;
    int a = 10;
    int b;

    static {
        System.out.println("1. Static block: runs once when the class loads");
    }

    {
        System.out.println("2. Initializer block: a = " + a + ", b = " + b);
        b = 20;
    }

    Demo() {
        System.out.println("3. Constructor: a = " + a + ", b = " + b);
        created++;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("Main starts");
        new Demo();
        System.out.println("---");
        new Demo();
        System.out.println("Created: " + Demo.created);
    }
}
```

**Kết quả:**

```text
Main starts
1. Static block: runs once when the class loads
2. Initializer block: a = 10, b = 0
3. Constructor: a = 10, b = 20
---
2. Initializer block: a = 10, b = 0
3. Constructor: a = 10, b = 20
Created: 2
```

```mermaid
flowchart TD
    S["Lần đầu dùng lớp: nạp lớp<br/>chạy khối static (một lần duy nhất)"] --> N
    N["new Demo(): cấp phát trên heap<br/>mọi thuộc tính nhận giá trị mặc định (a = 0, b = 0)"] --> F
    F["Khởi tạo thuộc tính tại chỗ và khối khởi tạo<br/>theo thứ tự viết trong lớp (a = 10, rồi khối { ... } gán b = 20)"] --> C
    C["Thân constructor"] --> R["new trả về tham chiếu"]
```

**Giải thích:**

- `Main starts` in ra **trước** khối static, vì lớp `Demo` chỉ được nạp khi chương trình **dùng tới nó lần đầu** (lệnh `new Demo()`), không phải lúc chương trình khởi động.
- Khối static chạy **đúng một lần**, lần `new Demo()` thứ hai không in lại dòng `1.`.
- Khi khối khởi tạo chạy, `a` đã là 10 (vì `int a = 10;` viết phía trên khối) còn `b` vẫn là giá trị mặc định 0. Khối gán `b = 20` nên constructor thấy `b = 20`.
- Khởi tạo tại chỗ và khối khởi tạo chạy **theo thứ tự xuất hiện** trong lớp, và luôn chạy **trước thân constructor**.

> [!NOTE]
> Khi học [kế thừa](./03-inheritance.md#43-thứ-tự-khởi-tạo-đầy-đủ) sẽ thấy thêm một bước nữa: constructor của **lớp cha** luôn chạy trước (qua lời gọi `super()` ngầm định ở đầu constructor), rồi mới tới các bước của lớp con.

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
| Cách gọi | `objectName.fieldName` | `ClassName.fieldName` |
| Lưu ở đâu | **Heap**, bên trong từng đối tượng | **Heap**, cùng đối tượng `Class` của lớp (HotSpot Java 7+, xem [mục 4.4](#44-metaspace-và-biến-static)) |
| Sống bao lâu | Cùng vòng đời với đối tượng | Chừng nào lớp còn được nạp |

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

**Sơ đồ bộ nhớ** sau khi tạo ba đối tượng:

![Mỗi đối tượng Counter có id riêng, static count chỉ có một bản](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-static-instance.png)

Ba đối tượng mỗi cái có `id` **riêng nằm bên trong nó**, còn `count` **không nằm trong đối tượng nào** mà thuộc về lớp, cả ba cùng đọc và sửa chung một ô đó.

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

![Bốn lần chụp cùng một đối tượng P khi gọi nối tiếp addScore, điểm tăng 0, 10, 15, 18](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-this-chain.png)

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

**Chuyện gì xảy ra trong `p.addScore(10).addScore(5).addScore(3)`** (giả sử `p` trỏ tới đối tượng `@P`):

```text
   p.addScore(10)     ->  this là @P, score: 0  -> 10,  trả về this = @P
    .addScore(5)      ->  this là @P, score: 10 -> 15,  trả về this = @P
    .addScore(3)      ->  this là @P, score: 15 -> 18,  trả về this = @P
```

Cả ba lần gọi đều làm việc trên **cùng một đối tượng** `@P`, vì mỗi lần gọi trả về chính `this`. Kỹ thuật này gọi là **method chaining**, rất hay gặp trong `StringBuilder` (`sb.append("a").append("b")`) và các thư viện Java.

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

![a và b trỏ hai đối tượng Point khác nhau có cùng nội dung](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-equals.png)

| Phép so sánh | So sánh cái gì | Kết quả |
| :--- | :--- | :---: |
| `a == b` | Hai **tham chiếu** `@A` và `@B` có giống nhau không | `false` |
| `a.equals(b)` khi **chưa** ghi đè | Giống `==` (mặc định của `Object`) | `false` |
| `a.equals(b)` khi **đã** ghi đè | Từng thuộc tính: `1 == 1` và `2 == 2` | `true` |

- Chi tiết các quy tắc viết `equals()` và `hashCode()` xem bài **Equals và HashCode** (đang biên soạn).

---

## 10. Ví dụ tổng hợp: thư viện mini

Ví dụ này dùng lại gần như toàn bộ kiến thức của bài: lớp, đối tượng, constructor và `this(...)`, thuộc tính `static`, mảng đối tượng, `null`, method chaining, `toString()`, `equals()` và `hashCode()`.

**Yêu cầu:** thư viện lưu tối đa 10 cuốn sách. Mỗi cuốn có mã ISBN, tên, tác giả (không biết thì ghi `Unknown`) và trạng thái còn sách hay đã cho mượn. Cho phép thêm sách, tìm sách theo tên, mượn và trả sách, đếm tổng số sách đã tạo. Hai cuốn được xem là **cùng một đầu sách** nếu trùng ISBN.

```mermaid
classDiagram
    class Book {
        int totalBooks$
        String isbn
        String title
        String author
        boolean available
        Book(String isbn, String title, String author)
        Book(String isbn, String title)
        borrow() boolean
        giveBack() void
        toString() String
        equals(Object o) boolean
        hashCode() int
    }
    class Library {
        Book[] books
        int size
        addBook(Book book) Library
        findByTitle(String title) Book
        printAll() void
    }
    Library o-- Book : chứa tối đa 10
```

Trong sơ đồ lớp, thành phần gạch chân (ký hiệu `$` khi viết) là thành phần `static`.

```java
import java.util.Objects;

class Book {
    static int totalBooks = 0;

    String isbn;
    String title;
    String author;
    boolean available;

    Book(String isbn, String title, String author) {
        this.isbn = isbn;
        this.title = title;
        this.author = author;
        this.available = true;
        totalBooks++;
    }

    Book(String isbn, String title) {
        this(isbn, title, "Unknown");
    }

    boolean borrow() {
        if (!available) {
            return false;
        }
        available = false;
        return true;
    }

    void giveBack() {
        available = true;
    }

    @Override
    public String toString() {
        return title + " (" + author + ") - " + (available ? "available" : "borrowed");
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) {
            return true;
        }
        if (!(o instanceof Book)) {
            return false;
        }
        Book other = (Book) o;
        return isbn.equals(other.isbn);
    }

    @Override
    public int hashCode() {
        return Objects.hash(isbn);
    }
}

class Library {
    Book[] books = new Book[10];
    int size = 0;

    Library addBook(Book book) {
        books[size] = book;
        size++;
        return this;
    }

    Book findByTitle(String title) {
        for (int i = 0; i < size; i++) {
            if (books[i].title.equals(title)) {
                return books[i];
            }
        }
        return null;
    }

    void printAll() {
        for (int i = 0; i < size; i++) {
            System.out.println((i + 1) + ". " + books[i]);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Library library = new Library();
        library.addBook(new Book("111", "Clean Code", "Robert Martin"))
               .addBook(new Book("222", "Effective Java", "Joshua Bloch"))
               .addBook(new Book("333", "Java Core"));

        Book book = library.findByTitle("Effective Java");
        System.out.println("Borrow 1: " + book.borrow());
        System.out.println("Borrow 2: " + book.borrow());
        library.printAll();

        Book copy = new Book("222", "Effective Java (reprint)", "Joshua Bloch");
        System.out.println("Same ISBN: " + book.equals(copy));
        System.out.println("Same object: " + (book == copy));
        System.out.println("Books created: " + Book.totalBooks);
        System.out.println("Find a missing book: " + library.findByTitle("Python"));
    }
}
```

**Kết quả:**

```text
Borrow 1: true
Borrow 2: false
1. Clean Code (Robert Martin) - available
2. Effective Java (Joshua Bloch) - borrowed
3. Java Core (Unknown) - available
Same ISBN: true
Same object: false
Books created: 4
Find a missing book: null
```

**Kiến thức được dùng ở đâu:**

| Kiến thức | Chỗ dùng trong ví dụ | Xem lại |
| :--- | :--- | :--- |
| Nạp chồng constructor, `this(...)` | `Book(isbn, title)` gọi `this(isbn, title, "Unknown")` | [mục 5.3](#53-nạp-chồng-constructor-và-this) |
| `this` phân biệt thuộc tính và tham số | `this.isbn = isbn;` | [mục 8](#8-từ-khóa-this) |
| Thuộc tính `static` | `totalBooks` đếm mọi cuốn sách được tạo, kể cả `copy` | [mục 7](#7-thành-viên-instance-và-static) |
| Mảng đối tượng | `Book[] books = new Book[10]`, ban đầu 10 ô `null` | [mục 4.12](#412-mảng-đối-tượng) |
| Method chaining | `addBook()` trả về `this` nên gọi nối tiếp được | [mục 8](#8-từ-khóa-this) |
| Trạng thái thay đổi qua phương thức | `borrow()` lần 2 trả về `false` vì sách đã được mượn | [mục 3.2](#32-truy-cập-thuộc-tính-và-gọi-phương-thức) |
| `null` là "không tìm thấy" | `findByTitle("Python")` trả về `null` | [mục 4.11](#411-giá-trị-null) |
| `toString()` | `printAll()` in mỗi cuốn bằng cách nối chuỗi với `books[i]` | [mục 9.1](#91-ghi-đè-tostring) |
| `equals()` khác `==` | `book.equals(copy)` là `true` (cùng ISBN), `book == copy` là `false` | [mục 9.2](#92-ghi-đè-equals-và-hashcode) |

**Bộ nhớ ở cuối `main`:**

```text
          STACK                              HEAP
   +--------------------+
   | main               |     @L   Library { books = @ARR, size = 3 }
   |   args    = @R     |     @ARR Book[10] [@B1, @B2, @B3, null, null, ..., null]
   |   library = @L     |
   |   book    = @B2    |     @B1  Book { "111", "Clean Code",     available = true  }
   |   copy    = @B4    |     @B2  Book { "222", "Effective Java", available = false }
   +--------------------+     @B3  Book { "333", "Java Core",      available = true  }
                              @B4  Book { "222", "Effective Java (reprint)", ... }

                              Class Book: static totalBooks = 4
```

![Biến library trỏ tới mảng 10 ô, ba ô đầu trỏ ba cuốn sách, biến book trỏ cùng cuốn với ô số 1, biến copy trỏ một đối tượng riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/01-library.png)

- `book` và `books[1]` cùng trỏ `@B2`, nên `book.borrow()` làm cuốn thứ hai trong thư viện chuyển sang `borrowed`.
- `@B4` không nằm trong thư viện nhưng vẫn được đếm vào `totalBooks`, vì constructor của **mọi** đối tượng `Book` đều tăng biến dùng chung này.

> [!TIP]
> **Bài tập mở rộng để tự luyện (hoặc giao cho người học):** thêm phương thức `giveBack()` vào kịch bản, đếm số sách đang được mượn, chặn thêm sách khi thư viện đã đủ 10 cuốn (hiện tại sẽ ném `ArrayIndexOutOfBoundsException`), và không cho thêm hai cuốn trùng ISBN bằng cách dùng `equals()`.

---

## 11. So sánh lớp và đối tượng

| Tiêu chí | Lớp (Class) | Đối tượng (Object) |
| :--- | :--- | :--- |
| **Bản chất** | Bản thiết kế, khuôn mẫu | Thực thể cụ thể tạo từ lớp |
| **Cách tạo** | Khai báo bằng từ khóa `class` | Tạo bằng toán tử `new` |
| **Bộ nhớ** | Không cấp vùng nhớ cho dữ liệu đối tượng | Mỗi đối tượng có vùng nhớ riêng trên heap |
| **Số lượng** | Khai báo một lần | Tạo được nhiều đối tượng từ một lớp |
| **Ví dụ** | `Car` | `car1`, `car2` |

> Lớp trả lời câu hỏi **"đối tượng loại này có gì và làm được gì"**, còn đối tượng là **một cá thể cụ thể** mang dữ liệu thật để chương trình làm việc.

---

## 12. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Khai báo biến tham chiếu nhưng quên `new` rồi gọi phương thức | `NullPointerException` (thuộc tính, phần tử mảng) hoặc lỗi biên dịch chưa khởi tạo (biến cục bộ) |
| 2 | Nghĩ `new Car[3]` tạo ra ba đối tượng `Car` | Mảng chỉ chứa ba tham chiếu `null`, phải `new Car()` cho từng ô |
| 3 | Nghĩ `Point p2 = p1;` tạo ra bản sao | Hai biến cùng trỏ một đối tượng, muốn bản sao thì dùng copy constructor |
| 4 | Dùng `==` để so sánh nội dung hai đối tượng | `==` chỉ so sánh tham chiếu, dùng `equals()` đã ghi đè |
| 5 | Viết kiểu trả về cho constructor (`void Student()`) | Java coi là phương thức thường, không tự chạy khi `new` (và vẫn tự tạo constructor mặc định rỗng nếu lớp không có constructor nào khác) |
| 6 | Đã khai báo constructor có tham số mà vẫn gọi `new ClassName()` | Lỗi biên dịch vì Java không còn tự tạo constructor mặc định |
| 7 | `this(...)` không ở dòng đầu, gọi `this(...)` vòng tròn, hoặc dùng `this` trong `static` | Lỗi biên dịch |
| 8 | Truy cập thuộc tính instance trực tiếp từ `main` hay phương thức `static` | Lỗi biên dịch, phải truy cập qua một đối tượng |
| 9 | Dùng `static` cho dữ liệu riêng của từng đối tượng (ví dụ `static String name`) | Mọi đối tượng dùng chung một giá trị, đối tượng tạo sau ghi đè đối tượng trước |
| 10 | Ghi đè `equals()` nhưng quên `hashCode()` | `HashSet`, `HashMap` hoạt động sai |
| 11 | Nghĩ rằng "kiểu nguyên thủy nằm trên stack, đối tượng nằm trên heap" | Sai với thuộc tính và phần tử mảng, vị trí phụ thuộc biến **khai báo ở đâu**: biến cục bộ trên stack, thuộc tính và phần tử mảng trên heap |
| 12 | Nghĩ rằng đối tượng tạo trong phương thức sẽ mất khi phương thức kết thúc | Chỉ khung (biến cục bộ) mất, đối tượng trên heap vẫn sống nếu còn tham chiếu (ví dụ được `return` ra ngoài) |
| 13 | Đệ quy không có điểm dừng | `StackOverflowError` vì các khung chồng lên tới khi stack đầy |
| 14 | Cứ thêm đối tượng vào danh sách `static` hoặc danh sách sống lâu mà không xóa | GC không dọn được vì vẫn còn tham chiếu, dẫn tới rò rỉ bộ nhớ và `OutOfMemoryError` |
| 15 | So sánh chuỗi bằng `==` | Chỉ đúng khi tình cờ cùng trỏ một đối tượng trong String Pool, phải dùng `equals()` |
| 16 | Nghĩ rằng khối `static` chạy mỗi lần `new` | Khối `static` chỉ chạy **một lần** khi lớp được nạp, khối khởi tạo không `static` mới chạy mỗi lần `new` |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - **Class** là bản thiết kế, **object** là thực thể tạo từ class bằng `new`.
> - `new` = cấp phát trên **heap** + gán giá trị mặc định + chạy **constructor** + trả về **tham chiếu**.
> - JVM có ba vùng nhớ chính: **stack** (riêng từng thread), **heap** và **metaspace** (dùng chung).
> - **Stack** chứa khung của phương thức đang chạy: **biến cục bộ, tham số, `this`**. Khung mất khi phương thức kết thúc. Đầy thì `StackOverflowError`.
> - **Heap** chứa **mọi đối tượng, mọi mảng, thuộc tính instance**, biến `static` và String Pool (HotSpot Java 7+). Dọn bởi **GC**. Đầy thì `OutOfMemoryError`.
> - **Metaspace** chứa thông tin lớp và **bytecode của phương thức** (một bản cho cả lớp).
> - Vị trí phụ thuộc biến **khai báo ở đâu**, không phụ thuộc kiểu: `int` cục bộ trên stack, `int` thuộc tính trên heap.
> - Đối tượng tạo trong phương thức **vẫn sống** sau khi phương thức kết thúc nếu còn tham chiếu. `this` là **tham số ẩn** ở ô số 0 của khung.
> - GC dọn đối tượng **không với tới được từ GC root**, kể cả các đối tượng trỏ vòng lẫn nhau.
> - Biến kiểu lớp chứa **tham chiếu**, gán `p2 = p1` **không tạo bản sao**.
> - Java **luôn pass by value**, với đối tượng là bản sao của tham chiếu.
> - `new Car[3]` chỉ tạo 3 ô **`null`**.
> - Constructor: trùng tên lớp, **không kiểu trả về**, khai báo constructor bất kỳ thì **mất constructor mặc định**.
> - `this(...)` phải ở **dòng đầu**, không gọi vòng tròn.
> - Thứ tự khởi tạo: **khối `static`** (một lần khi nạp lớp) → **giá trị mặc định** → **khởi tạo tại chỗ và khối khởi tạo** (theo thứ tự viết) → **thân constructor**.
> - Thuộc tính có **giá trị mặc định**, biến cục bộ thì **không**.
> - `static` thuộc về **lớp**, dùng chung, không dùng được `this`.
> - `==` so sánh **tham chiếu**, `equals()` mặc định cũng vậy, ghi đè `equals()` thì phải ghi đè cả `hashCode()`.

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 14.1. Dễ: Đoán kết quả: mấy chiếc hộp?

Không chạy code. Vẽ stack và heap ra giấy, rồi viết ba dòng mà chương trình sẽ in.

```java
class Box {
    int value;

    Box(int value) {
        this.value = value;
    }
}

public class Main {
    static void change(Box b) {
        b.value = 99;
        b = new Box(5);
        b.value = 7;
    }

    public static void main(String[] args) {
        Box x = new Box(1);
        Box y = x;
        Box z = new Box(1);

        y.value = 2;
        System.out.println(x.value + " " + y.value + " " + z.value);
        System.out.println((x == y) + " " + (x == z));

        change(z);
        System.out.println(z.value);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Đếm số lần chữ `new` chạy: đó là số đối tượng trên heap. `Box y = x;` không có `new` nên không có hộp mới. Trong `change`, `b` là một biến riêng, lúc đầu trỏ cùng chỗ với `z`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
2 2 1
true false
99
```

- Dòng 1: `x` và `y` cùng trỏ **một** hộp, nên sửa qua `y` thì nhìn qua `x` cũng thấy. `z` là hộp khác.
- Dòng 2: `==` hỏi "có phải cùng một hộp không". `x` và `z` có lúc cùng chứa số 1 nhưng vẫn là hai hộp.
- Dòng 3: `b.value = 99` sửa đúng cái hộp của `z`. Từ dòng `b = new Box(5)` trở đi, `b` trỏ sang hộp mới, nên số 7 không liên quan gì tới `z`.

</details>

### 14.2. Vừa: Lớp Rectangle

Viết lớp `Rectangle` có chiều rộng và chiều cao (kiểu `double`), hai constructor: một nhận cả hai cạnh, một chỉ nhận một cạnh để tạo hình vuông. Có `area()`, `perimeter()` và `toString()`.

```java
Rectangle a = new Rectangle(3, 4);
Rectangle b = new Rectangle(5);
System.out.println(a + ", area " + a.area());
System.out.println(b + ", perimeter " + b.perimeter());
```

**Kết quả cần in ra:**

```text
Rectangle 3.0 x 4.0, area 12.0
Rectangle 5.0 x 5.0, perimeter 20.0
```

<details>
<summary><b>Gợi ý</b></summary>

Constructor một tham số nên gọi lại constructor hai tham số bằng `this(side, side)`, để phần gán giá trị chỉ viết một lần. Muốn `println(a)` in đẹp thì ghi đè `toString()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Rectangle {
    double width;
    double height;

    Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    Rectangle(double side) {
        this(side, side);
    }

    double area() {
        return width * height;
    }

    double perimeter() {
        return 2 * (width + height);
    }

    @Override
    public String toString() {
        return "Rectangle " + width + " x " + height;
    }
}

public class Main {
    public static void main(String[] args) {
        Rectangle a = new Rectangle(3, 4);
        Rectangle b = new Rectangle(5);
        System.out.println(a + ", area " + a.area());
        System.out.println(b + ", perimeter " + b.perimeter());
    }
}
```

`area()` và `perimeter()` không nhận tham số nào, vì mỗi hình đã tự mang theo hai cạnh của mình. Đó là khác biệt lớn nhất so với viết một hàm `area(double w, double h)` đứng riêng.

</details>

### 14.3. Khó: Máy phát số thứ tự

Ở quầy giao dịch, mỗi khách lấy một phiếu, số trên phiếu tự tăng 1, 2, 3... Viết lớp `Ticket` sao cho người gọi **chỉ đưa tên khách**, không đưa số. Thêm phương thức trả lời: đã phát bao nhiêu phiếu? Suy nghĩ: biến nào là của từng phiếu, biến nào là của chung?

```java
Ticket a = new Ticket("An");
Ticket b = new Ticket("Binh");
System.out.println(a);
System.out.println(b);
System.out.println("Issued: " + Ticket.issued());
```

**Kết quả cần in ra:**

```text
#1 An
#2 Binh
Issued: 2
```

<details>
<summary><b>Gợi ý</b></summary>

Số thứ tự của từng phiếu là thuộc tính thường. Bộ đếm dùng chung cho mọi phiếu là `static`. Phương thức `issued()` không cần một phiếu cụ thể nào, nên cũng là `static`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Ticket {
    private static int count = 0;       // của chung: máy phát số

    private final int number;           // của riêng từng phiếu
    private final String customer;

    Ticket(String customer) {
        count++;
        this.number = count;
        this.customer = customer;
    }

    static int issued() {
        return count;
    }

    @Override
    public String toString() {
        return "#" + number + " " + customer;
    }
}

public class Main {
    public static void main(String[] args) {
        Ticket a = new Ticket("An");
        Ticket b = new Ticket("Binh");
        System.out.println(a);
        System.out.println(b);
        System.out.println("Issued: " + Ticket.issued());
    }
}
```

Hai lỗi hay gặp: để `number` là `static` thì **mọi** phiếu đều hiện số mới nhất (`#2 An`), còn để `count` không `static` thì mỗi phiếu có bộ đếm riêng và ai cũng là số 1. Hãy thử sửa để nhìn thấy cả hai lỗi này.

</details>

---

## 15. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Khái niệm và khai báo lớp

<details>
<summary><b>Câu 1:</b> Lập trình hướng đối tượng (OOP) là gì? Khác gì so với viết các hàm rời rạc?</summary>

Là cách tổ chức chương trình thành các **đối tượng**, mỗi đối tượng gom dữ liệu và các việc làm trên dữ liệu đó vào một chỗ. Viết hàm rời rạc thì dữ liệu nằm một nơi, hàm nằm một nơi, chương trình lớn lên là khó biết hàm nào được sửa dữ liệu nào.

</details>

<details>
<summary><b>Câu 2:</b> Lớp (class) là gì?</summary>

Là bản thiết kế (khuôn mẫu) mô tả một loại đối tượng gồm những thuộc tính (dữ liệu) và phương thức (hành vi) nào, bản thân lớp chưa phải là thực thể cụ thể để sử dụng.

</details>

<details>
<summary><b>Câu 3:</b> Đối tượng (object) là gì?</summary>

Là một thực thể cụ thể được tạo ra từ lớp, còn gọi là thể hiện (instance) của lớp, có vùng nhớ riêng để lưu dữ liệu của chính nó.

</details>

<details>
<summary><b>Câu 4:</b> Mỗi đối tượng có ba đặc điểm nào?</summary>

Trạng thái (dữ liệu lưu trong thuộc tính), hành vi (các phương thức) và định danh (mỗi đối tượng là một thực thể riêng biệt trong bộ nhớ).

</details>

<details>
<summary><b>Câu 5:</b> Khi đọc một đề bài, làm sao để tìm ra lớp, thuộc tính và phương thức?</summary>

Danh từ chung chỉ một loại sự vật thường là **lớp** (sinh viên, tài khoản), đặc điểm hay số liệu mô tả sự vật là **thuộc tính** (mã số, số dư), động từ chỉ hành động của sự vật là **phương thức** (đăng ký, rút tiền), còn danh từ riêng chỉ một cá thể cụ thể là **đối tượng** (sinh viên An).

</details>

### Tạo đối tượng và bộ nhớ

<details>
<summary><b>Câu 6:</b> Câu lệnh <code>Car car1 = new Car();</code> gồm những bước nào?</summary>

Khai báo biến tham chiếu `car1`, toán tử `new` cấp phát vùng nhớ trên heap và gán giá trị mặc định cho thuộc tính, constructor được gọi để khởi tạo, cuối cùng tham chiếu tới đối tượng được gán cho `car1`.

</details>

<details>
<summary><b>Câu 7:</b> Đối tượng và biến tham chiếu được lưu ở đâu trong bộ nhớ?</summary>

Đối tượng tạo bằng `new` luôn nằm trên heap, kể cả khi lệnh `new` viết trong một phương thức. Biến tham chiếu là biến cục bộ hoặc tham số thì nằm trên stack, trong khung của phương thức, và chỉ chứa tham chiếu trỏ tới đối tượng trên heap. Biến tham chiếu là thuộc tính của một đối tượng thì nằm bên trong đối tượng đó trên heap.

</details>

<details>
<summary><b>Câu 8:</b> Sau lệnh <code>Point p2 = p1;</code> thì có mấy đối tượng <code>Point</code>?</summary>

Vẫn chỉ có một đối tượng, lệnh gán chỉ sao chép tham chiếu nên `p1` và `p2` cùng trỏ tới một đối tượng, sửa qua `p2` thì `p1` cũng thấy thay đổi. Muốn có bản sao thực sự thì dùng copy constructor như `new Point(p1)`.

</details>

<details>
<summary><b>Câu 9:</b> Toán tử <code>==</code> khi dùng với hai biến tham chiếu so sánh điều gì?</summary>

So sánh hai biến có trỏ tới cùng một đối tượng hay không, chứ không so sánh nội dung bên trong đối tượng.

</details>

<details>
<summary><b>Câu 10:</b> Java truyền đối tượng vào phương thức theo tham chiếu hay theo giá trị?</summary>

Theo giá trị, giá trị được truyền là bản sao của tham chiếu nên phương thức sửa được dữ liệu bên trong đối tượng nhưng không làm biến bên ngoài trỏ sang đối tượng khác được.

</details>

<details>
<summary><b>Câu 11:</b> Lệnh <code>Car[] cars = new Car[3];</code> tạo ra bao nhiêu đối tượng <code>Car</code>?</summary>

Không tạo đối tượng `Car` nào, lệnh này chỉ tạo một mảng gồm ba tham chiếu có giá trị `null`, phải dùng `new Car()` cho từng phần tử thì mới có đối tượng.

</details>

<details>
<summary><b>Câu 12:</b> Gọi phương thức qua một biến tham chiếu đang là <code>null</code> thì chuyện gì xảy ra?</summary>

Chương trình vẫn biên dịch được nhưng khi chạy sẽ ném `NullPointerException` vì không có đối tượng nào để gọi phương thức.

</details>

<details>
<summary><b>Câu 13:</b> Khi nào một đối tượng trở thành rác và ai giải phóng vùng nhớ của nó?</summary>

Khi không còn biến tham chiếu nào trỏ tới đối tượng đó, Garbage Collector của JVM sẽ tự động thu hồi vùng nhớ, lập trình viên không cần tự giải phóng.

</details>

### Bộ nhớ stack, heap và metaspace

<details>
<summary><b>Câu 14:</b> JVM chia bộ nhớ thành những vùng chính nào? Vùng nào riêng cho từng thread, vùng nào dùng chung?</summary>

Ba vùng quan trọng nhất là stack, heap và metaspace (hiện thực của method area trên HotSpot), ngoài ra còn PC register và native method stack. Stack, PC register và native method stack là riêng của từng thread. Heap và metaspace dùng chung cho mọi thread.

</details>

<details>
<summary><b>Câu 15:</b> "Biến kiểu <code>int</code> luôn nằm trên stack" đúng hay sai?</summary>

Sai. Vị trí phụ thuộc vào **biến được khai báo ở đâu** chứ không phụ thuộc kiểu. `int` là biến cục bộ hoặc tham số thì nằm trên stack, nhưng `int` là thuộc tính của đối tượng (như `speed` của `Car`) hoặc phần tử của mảng (`new int[3]`) thì nằm trên heap, bên trong đối tượng hoặc mảng đó.

</details>

<details>
<summary><b>Câu 16:</b> Đối tượng tạo bằng <code>new</code> bên trong một phương thức có bị xóa khi phương thức đó kết thúc không?</summary>

Không bị xóa ngay. Khi phương thức kết thúc chỉ có **khung** của nó (các biến cục bộ, tham số) bị xóa khỏi stack, còn đối tượng nằm trên heap. Nếu phương thức trả tham chiếu ra ngoài hoặc gán vào thuộc tính, biến `static` thì đối tượng tiếp tục được dùng. Nếu không còn tham chiếu nào tới nó thì nó trở thành rác và GC sẽ thu hồi sau.

</details>

<details>
<summary><b>Câu 17:</b> Biến <code>static</code> được lưu ở đâu?</summary>

Theo đặc tả JVM, biến `static` thuộc method area. Trên HotSpot từ Java 7, giá trị của biến `static` được lưu trên **heap**, bên trong đối tượng `java.lang.Class` đại diện cho lớp, còn từ Java 8 thông tin lớp nằm ở **metaspace** (thay cho PermGen). Biến `static` chỉ có một bản cho cả lớp và tồn tại chừng nào lớp còn được nạp.

</details>

<details>
<summary><b>Câu 18:</b> <code>StackOverflowError</code> và <code>OutOfMemoryError: Java heap space</code> xảy ra khi nào?</summary>

`StackOverflowError` xảy ra khi stack của một thread hết chỗ, thường do đệ quy không có điểm dừng làm các khung chồng lên mãi (kích thước stack chỉnh bằng `-Xss`). `OutOfMemoryError: Java heap space` xảy ra khi heap hết chỗ mà GC không dọn được gì thêm, thường do chương trình giữ tham chiếu tới quá nhiều đối tượng (kích thước heap chỉnh bằng `-Xmx`).

</details>

<details>
<summary><b>Câu 19:</b> Với <code>String s1 = "Java"; String s2 = "Java"; String s3 = new String("Java");</code> thì <code>s1 == s2</code> và <code>s1 == s3</code> cho kết quả gì?</summary>

`s1 == s2` là `true` vì hai literal giống nhau dùng chung một đối tượng trong String Pool (nằm trên heap). `s1 == s3` là `false` vì `new String(...)` luôn tạo đối tượng mới ngoài Pool. Muốn so sánh nội dung chuỗi phải dùng `equals()`.

</details>

<details>
<summary><b>Câu 20:</b> GC xác định đối tượng nào là rác như thế nào? Hai đối tượng trỏ lẫn nhau nhưng không còn ai khác trỏ tới thì có bị dọn không?</summary>

GC bắt đầu từ các GC root (biến cục bộ và tham số trong các khung đang có trên stack, biến `static`, thread đang chạy...) và đi theo tham chiếu để đánh dấu đối tượng còn với tới được, đối tượng không được đánh dấu là rác. Hai đối tượng trỏ lẫn nhau mà không đi tới được từ GC root nào thì **vẫn bị dọn**, vì Java không dùng cách đếm số tham chiếu.

</details>

### Constructor và giá trị mặc định

<details>
<summary><b>Câu 21:</b> Constructor là gì và có những đặc điểm nào?</summary>

Là khối lệnh được gọi tự động khi tạo đối tượng bằng `new` để khởi tạo thuộc tính, có tên trùng với tên lớp, không có kiểu trả về (kể cả `void`) và chỉ chạy một lần cho mỗi đối tượng.

</details>

<details>
<summary><b>Câu 22:</b> Khi nào Java tự tạo constructor mặc định?</summary>

Chỉ khi lớp không khai báo constructor nào, nếu lớp đã khai báo ít nhất một constructor thì Java không tự tạo constructor mặc định nữa.

</details>

<details>
<summary><b>Câu 23:</b> Lệnh <code>this(...)</code> trong constructor dùng để làm gì và có quy tắc gì?</summary>

Dùng để gọi một constructor khác của cùng lớp nhằm tránh lặp code, lệnh `this(...)` bắt buộc phải là câu lệnh đầu tiên trong constructor và các constructor không được gọi nhau thành vòng tròn.

</details>

<details>
<summary><b>Câu 24:</b> Giá trị mặc định của thuộc tính kiểu <code>int</code>, <code>double</code>, <code>boolean</code> và kiểu tham chiếu là gì?</summary>

Lần lượt là `0`, `0.0`, `false` và `null`. Chỉ thuộc tính mới có giá trị mặc định. Biến cục bộ trong phương thức mà chưa gán thì không biên dịch được.

</details>

<details>
<summary><b>Câu 25:</b> Biến cục bộ trong phương thức có giá trị mặc định không?</summary>

Không, biến cục bộ phải được gán giá trị trước khi dùng, nếu không chương trình báo lỗi `variable might not have been initialized`.

</details>

<details>
<summary><b>Câu 26:</b> Thứ tự các bước khi tạo một đối tượng bằng <code>new</code> là gì?</summary>

Nếu lớp chưa được nạp thì nạp lớp và chạy khối `static` (một lần). Sau đó cấp phát đối tượng trên heap, mọi thuộc tính nhận giá trị mặc định, rồi chạy các lệnh khởi tạo thuộc tính tại chỗ và khối khởi tạo theo thứ tự viết trong lớp, cuối cùng chạy thân constructor và `new` trả về tham chiếu. Khi có kế thừa, constructor lớp cha chạy trước các bước của lớp con.

</details>

### static, this, toString() và equals()

<details>
<summary><b>Câu 27:</b> Thuộc tính <code>static</code> khác thuộc tính instance ở điểm nào?</summary>

Thuộc tính instance mỗi đối tượng có một bản riêng, còn thuộc tính `static` thuộc về lớp, chỉ có một bản duy nhất dùng chung cho mọi đối tượng và tồn tại ngay cả khi chưa tạo đối tượng nào.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao trong phương thức <code>static</code> không dùng được <code>this</code> và thuộc tính instance?</summary>

Vì phương thức `static` thuộc về lớp và có thể được gọi khi chưa có đối tượng nào, nên không có "đối tượng hiện tại" để `this` trỏ tới hay để lấy thuộc tính instance. Đây cũng là lý do `main` được khai báo `static`, để JVM gọi được khi chưa có đối tượng nào.

</details>

<details>
<summary><b>Câu 29:</b> Từ khóa <code>this</code> là gì và thường dùng trong những trường hợp nào?</summary>

Là tham chiếu tới đối tượng hiện tại, thường dùng để phân biệt thuộc tính với tham số trùng tên, gọi constructor khác bằng `this(...)`, truyền đối tượng hiện tại làm đối số và trả về chính đối tượng (`return this;`) để gọi phương thức nối tiếp.

</details>

<details>
<summary><b>Câu 30:</b> Khi in một đối tượng bằng <code>System.out.println(obj)</code> thì Java làm gì?</summary>

Java tự gọi `obj.toString()`, nếu lớp không ghi đè `toString()` thì kết quả là tên lớp kèm mã băm, ví dụ `Point@1b6d3586`.

</details>

---

| [« Nhập môn: Các phiên bản Java](../basics/09-java-versions.md) | [Về đầu trang](#bài-1-lớp-và-đối-tượng-class-and-object) | [Bài 2: Tính đóng gói »](./02-encapsulation.md) |
| :--- | :---: | ---: |
