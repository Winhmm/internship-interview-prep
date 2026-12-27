# Bài 1: Nhập môn Java (Java Basics)

> **Java Core · Nhập môn · Bài 1/9**
>
> Bài này dành cho người **chưa từng viết một dòng code nào**. Không cần biết gì trước, chỉ cần một chiếc máy tính. Học xong, bạn viết được những chương trình nhỏ có tính toán, có lựa chọn, có lặp lại, và đủ nền để bước vào [lập trình hướng đối tượng](../oop/01-class-and-object.md). Nếu bạn đã biết biến, `if`, vòng lặp, mảng và hàm thì đọc lướt mục 2, 8, 10 rồi sang phần OOP.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu lập trình là gì, Java chạy code của bạn ra sao
- [x] Cài đặt và chạy được chương trình đầu tiên
- [x] Lưu dữ liệu vào biến, tính toán, nhập từ bàn phím
- [x] Cho chương trình tự quyết định bằng `if` và `switch`
- [x] Bắt máy làm đi làm lại bằng vòng lặp
- [x] Lưu nhiều giá trị bằng mảng, xử lý chữ bằng `String`
- [x] Chia chương trình thành các hàm
- [x] Đọc hiểu thông báo lỗi và tự sửa

**Bản đồ bài học:**

```mermaid
mindmap
  root((Nhập môn Java))
    Bắt đầu
      Cài đặt
      Hello World
    Dữ liệu
      Biến
      Kiểu dữ liệu
      Phép tính
      Nhập và in
    Điều khiển
      if và else
      switch
      while và for
    Nhóm dữ liệu
      Mảng
      String
    Tổ chức
      Hàm
      Tham số
    Gỡ lỗi
      Đọc thông báo
      try và catch
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. **Tự gõ, đừng chép dán.** Gõ sai rồi tự sửa là lúc bạn học được nhiều nhất.
> 2. Mỗi ví dụ, đọc code trước, **đoán** nó in ra gì, rồi mới chạy. Đoán sai càng tốt, bạn vừa tìm ra chỗ mình hiểu nhầm.
> 3. Chạy xong thì **đổi thử**: thay số, thay chữ, xóa một dấu `;` xem Java nói gì.
> 4. Đừng cố xong trong một ngày. Chia làm bốn buổi theo [bảng ở dưới](#nên-đọc-mục-nào-trước).

> [!NOTE]
> **Kiến thức cần có trước:** không cần gì cả.
>
> **Cách chạy thử code:** mỗi ví dụ là một chương trình đầy đủ. Dán nguyên vào file `Main.java` rồi bấm Run. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chương trình đầu tiên](#1-chương-trình-đầu-tiên)
2. [Biến và kiểu dữ liệu](#2-biến-và-kiểu-dữ-liệu)
3. [Tính toán](#3-tính-toán)
4. [Nhập từ bàn phím](#4-nhập-từ-bàn-phím)
5. [Cho chương trình tự quyết định](#5-cho-chương-trình-tự-quyết-định)
6. [Bắt máy làm đi làm lại](#6-bắt-máy-làm-đi-làm-lại)
7. [Mảng: nhiều giá trị trong một biến](#7-mảng-nhiều-giá-trị-trong-một-biến)
8. [Làm việc với chữ](#8-làm-việc-với-chữ)
9. [Hàm: đặt tên cho một việc](#9-hàm-đặt-tên-cho-một-việc)
10. [Khi có lỗi](#10-khi-có-lỗi)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Ví dụ tổng hợp: sổ điểm của lớp](#12-ví-dụ-tổng-hợp-sổ-điểm-của-lớp)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn nhờ em trai nấu giúp tô mì: *"Nấu cho anh tô mì nhé!"*. Mười phút sau có mì ăn. Em tự biết phải đun nước, bóc gói, chờ chín.

Giờ hãy nhờ một **người máy**. Nó khỏe, nhanh, không biết mệt, nhưng **không tự suy ra điều gì**. Bạn phải nói từng bước:

1. Đổ 400 ml nước vào nồi.
2. Bật bếp.
3. **Trong khi** nước chưa sôi, **chờ**.
4. **Nếu** thích ăn cay **thì** cho thêm ớt.
5. Cho mì vào, đợi 3 phút, tắt bếp.

Quên bước 1 thì người máy đun nồi không. Viết bước 5 trước bước 2 thì có tô mì sống. Nó không ngốc, nó chỉ làm **đúng y** những gì bạn viết, theo **đúng thứ tự**.

**Lập trình** là viết những chỉ dẫn như vậy cho máy tính. Và bạn vừa dùng ba ý tưởng quan trọng nhất của mọi ngôn ngữ lập trình: làm **tuần tự**, **lặp lại** ("trong khi"), và **lựa chọn** ("nếu").

![Người máy nấu mì theo từng bước: tuần tự, lặp lại khi nước chưa sôi, lựa chọn nếu ăn cay](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Code, mã nguồn** | Chỉ dẫn viết cho máy | Công thức nấu ăn |
| **Biên dịch (compile)** | Dịch code sang dạng máy hiểu, đồng thời soát lỗi chính tả | Phiên dịch viên |
| **Chạy (run)** | Máy làm theo chỉ dẫn | Bắt tay vào nấu |
| **Biến (variable)** | Chiếc hộp có tên, chứa một giá trị | Hũ dán nhãn "Đường" |
| **Kiểu dữ liệu (type)** | Loại giá trị mà hộp chứa được | Hũ đựng bột, chai đựng nước |
| **Chuỗi (String)** | Dữ liệu dạng chữ | Một dòng chữ |
| **Điều kiện** | Câu hỏi có đáp án đúng hoặc sai | "Trời có mưa không?" |
| **Vòng lặp (loop)** | Làm đi làm lại | Chạy 5 vòng sân |
| **Mảng (array)** | Dãy hộp cùng loại, đánh số từ 0 | Vỉ trứng |
| **Hàm (method)** | Một việc được đặt tên, gọi lúc nào cũng được | Nút "Nấu cơm" trên nồi điện |
| **Tham số** | Thứ đưa vào cho hàm | Gạo và nước |
| **Lỗi (bug)** | Chỗ chương trình làm sai ý bạn | Nêm nhầm muối thành đường |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 3.2, 10.1, 10.2 | Chạy được chương trình, biết đọc lỗi |
| **Lần hai** | 3.3, 3.4, 4, 5, 6.1 đến 6.4 | Viết được chương trình có lựa chọn và lặp lại |
| **Lần ba** | 7.1 đến 7.3, 8, 9.1 đến 9.4 | Xử lý được danh sách, chữ, và chia hàm |
| **Lần bốn** | 6.5, 7.4, 9.5, 10.3, 10.4, 11, 12 | Ghép tất cả thành một chương trình thật |

Lượt nào cũng nên làm vài [bài tập](#15-bài-tập-thực-hành) và thử trả lời vài câu hỏi ôn tập.

### Lộ trình toàn bộ Java Core

Bài này là bài đầu tiên của cả bộ. Chưa cần quan tâm phần dưới, nhưng khi học xong một phần và tự hỏi "tiếp theo học gì?", hãy quay lại đây:

![Lộ trình 14 phần của Java Core, từ nhập môn tới lập trình mạng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-roadmap.png)

| Thứ tự | Phần | Số bài | Học xong bạn sẽ |
| :---: | :--- | :---: | :--- |
| 1 | **Nhập môn** (đang ở đây) | 9 | Viết được chương trình nhỏ, hiểu số, mảng, `static`, Maven |
| 2 | [Lập trình hướng đối tượng](../oop/01-class-and-object.md) | 15 | Chia chương trình thành các lớp, hiểu bốn tính chất, SOLID |
| 3 | [String](../strings/01-string-basics.md) | 7 | Xử lý chữ, tiếng Việt có dấu, biểu thức chính quy |
| 4 | [Collections](../collections/01-overview.md) | 17 | Chọn đúng `List`, `Set`, `Map`, hiểu `HashMap` bên trong |
| 5 | [Generics](../generics/01-generic-classes.md) | 6 | Đọc và viết được `<T extends Comparable<T>>` |
| 6 | [Exceptions](../exceptions/01-overview.md) | 6 | Xử lý lỗi đúng cách, không che giấu lỗi |
| 7 | [Lambda và Stream](../lambda-and-streams/01-lambda-expressions.md) | 9 | Viết code xử lý dữ liệu ngắn gọn, dùng `Optional` |
| 8 | [Đa luồng](../multithreading/01-threads.md) | 10 | Chạy nhiều việc cùng lúc mà không sai dữ liệu |
| 9 | [JVM](../jvm/01-overview.md) | 6 | Hiểu bộ nhớ, Garbage Collection, tìm được chỗ rò rỉ |
| 10 | [File I/O](../file-io/01-paths-and-files.md) | 4 | Đọc ghi file, CSV, xử lý file lớn |
| 11 | [Ngày giờ](../date-time/01-local-date-and-time.md) | 3 | Tính ngày tháng, không còn lỗi lệch 7 tiếng |
| 12 | [Annotation và Reflection](../annotations-and-reflection/01-annotations.md) | 3 | Hiểu Spring làm việc thế nào, tự viết một Spring tí hon |
| 13 | [JDBC](../jdbc/01-connecting-and-querying.md) | 3 | Nối Java với MySQL an toàn, hiểu transaction và connection pool |
| 14 | [Lập trình mạng](../networking/01-sockets.md) | 2 | Viết máy chủ nhỏ, gọi API của người khác |

- **Mới bắt đầu:** đi theo thứ tự từ 1 tới 7. Phần 4 và 5 có bài khó, gặp mục *Phần nâng cao* thì cứ lướt qua.
- **Sắp phỏng vấn thực tập:** ưu tiên 2, 4, 6, 7, rồi 8 và 9.
- **Sắp làm đồ án:** thêm 11, 13, rồi sang [Spring Boot](../../spring-boot/basics/01-overview.md).
- **Học xong phần 2 và 7:** đọc [Design Patterns](../../design-patterns/01-overview.md), mười cách thiết kế lớp hay gặp nhất, cũng là phần rất hay bị hỏi khi phỏng vấn.

---

## 1. Chương trình đầu tiên

### 1.1. Java chạy code của bạn thế nào?

Máy tính không đọc được chữ `System.out.println`. Từ lúc bạn viết tới lúc máy chạy có hai bước:

![Main.java được javac biên dịch thành Main.class, rồi JVM chạy Main.class trên mọi hệ điều hành](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-compile-run.png)

1. **Biên dịch:** chương trình `javac` dịch file `Main.java` (bạn đọc được) thành `Main.class` (máy ảo Java đọc được). Viết sai cú pháp thì nó dừng ở đây và báo lỗi.
2. **Chạy:** chương trình `java`, còn gọi là **JVM** (máy ảo Java), đọc `Main.class` và làm theo.

Vì sao phải qua một máy ảo? Vì Windows, macOS, Linux "nói" những ngôn ngữ máy khác nhau. Java dịch một lần ra `.class`, còn mỗi hệ điều hành có một JVM riêng lo phần còn lại. Nhờ vậy **viết một lần, chạy ở đâu cũng được**.

Trong IntelliJ, bấm nút Run là cả hai bước tự chạy nối nhau.

### 1.2. Cài đặt

| Bước | Làm gì |
| :---: | :--- |
| 1 | Tải **JDK 21** ở [adoptium.net](https://adoptium.net), cài như phần mềm bình thường, cứ bấm Next |
| 2 | Tải **IntelliJ IDEA** ở [jetbrains.com/idea](https://www.jetbrains.com/idea/download/), các tính năng cơ bản dùng miễn phí |
| 3 | Mở IntelliJ, chọn **New Project**, đặt tên, chọn ngôn ngữ **Java**, mục JDK chọn **21**, bấm **Create** |
| 4 | Bên trái, bấm chuột phải vào thư mục `src`, chọn **New**, **Java Class**, gõ `Main`, bấm Enter |
| 5 | Xóa hết chữ có sẵn, gõ code ở mục 1.3, bấm mũi tên xanh cạnh dòng `main` |

Chưa muốn cài gì? Tìm "online Java compiler", chọn bản 21, dán code vào là chạy được. Khi học nghiêm túc thì nên cài thật.

### 1.3. Hello World

Theo truyền thống, chương trình đầu tiên của mọi lập trình viên là in ra một lời chào:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
        System.out.println("My name is An");
    }
}
```

**Kết quả:**

```text
Hello, World!
My name is An
```

Thấy hai dòng này hiện ra là bạn đã viết được phần mềm đầu tiên.

### 1.4. Giải phẫu từng phần

![Từng phần của Hello World: tên lớp, hàm main, câu lệnh, dấu chấm phẩy, cặp ngoặc nhọn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-anatomy.png)

| Phần | Nghĩa là | Lúc này bạn cần biết |
| :--- | :--- | :--- |
| `public class Main { }` | Một lớp tên `Main` | Mọi code Java phải nằm trong một lớp. Tên phải trùng tên file `Main.java` |
| `public static void main(String[] args)` | Hàm `main` | **Cửa vào**: Java luôn bắt đầu chạy từ đây. Cứ chép y nguyên, học OOP xong sẽ hiểu từng chữ |
| `System.out.println(...)` | In ra màn hình rồi xuống dòng | Bỏ chữ `ln` (thành `print`) thì in mà không xuống dòng |
| `"Hello, World!"` | Một chuỗi chữ | Chữ phải nằm trong **nháy kép** |
| `;` | Kết thúc một câu lệnh | Như dấu chấm hết câu. Quên là lỗi |
| `{ }` | Gom các câu lệnh thành một khối | Có mở thì phải có đóng |

Java **phân biệt hoa thường**: `Main` khác `main`, `System` khác `system`.

> [!NOTE]
> **Thấy trên mạng có code chỉ viết `void main()`?** Từ Java 25, chương trình nhỏ được viết gọn: `void main() { IO.println("Hello"); }`, không cần lớp, không cần `public static`. Ý nghĩa vẫn y như trên, chỉ bớt chữ. Tài liệu này dùng kiểu đầy đủ, vì JDK 21 cần nó và mọi dự án thật đều viết như vậy.

### 1.5. Chú thích

Phần sau `//` là lời nhắn cho người đọc, Java bỏ qua:

```java
public class Main {
    public static void main(String[] args) {
        // Dòng này không ảnh hưởng gì tới chương trình
        System.out.println("Tea");      // có thể viết ở cuối dòng
        /* Chú thích dài
           nhiều dòng */
        System.out.println("Coffee");
    }
}
```

**Kết quả:**

```text
Tea
Coffee
```

Các ví dụ trong tài liệu này dùng chú thích tiếng Việt để giải thích ngay cạnh dòng code.

---

## 2. Biến và kiểu dữ liệu

### 2.1. Biến là chiếc hộp có tên

```java
public class Main {
    public static void main(String[] args) {
        int age = 20;                    // tạo hộp tên age, bỏ số 20 vào
        System.out.println(age);

        age = 21;                        // thay thứ bên trong hộp
        System.out.println(age);

        int nextYear = age + 1;          // lấy ra dùng, hộp age không đổi
        System.out.println(nextYear + " " + age);
    }
}
```

**Kết quả:**

```text
20
21
22 21
```

![Biến age là chiếc hộp có nhãn: bỏ 20 vào, thay bằng 21, lấy ra tính mà không mất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-variable.png)

Đọc câu `int age = 20;` từ trái sang: "tạo một chiếc hộp chứa **số nguyên**, dán nhãn **age**, bỏ **20** vào".

> [!IMPORTANT]
> Dấu `=` trong Java **không** có nghĩa "bằng nhau" như trong Toán. Nó nghĩa là "**bỏ vế phải vào hộp bên trái**". Vì vậy `age = age + 1` hoàn toàn hợp lý: lấy số trong hộp, cộng 1, bỏ lại vào hộp.

Chỉ ghi kiểu (`int`) ở **lần đầu** tạo biến. Những lần sau chỉ viết tên.

### 2.2. Các kiểu hay dùng

Mỗi hộp chỉ chứa được một loại đồ, và loại đó phải khai báo trước:

| Kiểu | Chứa gì | Ví dụ | Ghi nhớ |
| :--- | :--- | :--- | :--- |
| `int` | Số nguyên, tới khoảng 2,1 tỉ | `int age = 20;` | Dùng nhiều nhất |
| `long` | Số nguyên rất lớn | `long people = 8_000_000_000L;` | Thêm `L` ở cuối |
| `double` | Số có phần lẻ | `double score = 8.5;` | Dấu **chấm**, không phải phẩy |
| `boolean` | Đúng hoặc sai | `boolean passed = true;` | Chỉ có `true` và `false` |
| `char` | Đúng một ký tự | `char grade = 'A';` | Nháy **đơn** |
| `String` | Một chuỗi chữ | `String name = "An";` | Nháy **kép**, chữ `S` viết hoa |

```java
public class Main {
    public static void main(String[] args) {
        String name = "An";
        int age = 20;
        double score = 8.5;
        char grade = 'A';
        boolean passed = true;
        long population = 8_000_000_000L;        // dấu _ chỉ để dễ đọc

        System.out.println(name + " is " + age + " years old");
        System.out.println("score " + score + ", grade " + grade + ", passed " + passed);
        System.out.println(population);
    }
}
```

**Kết quả:**

```text
An is 20 years old
score 8.5, grade A, passed true
8000000000
```

![Mỗi kiểu dữ liệu là một loại hộp: int cho số nguyên, double cho số lẻ, boolean cho đúng sai, char cho một ký tự, String cho chữ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-types.png)

Bỏ sai loại vào hộp thì Java từ chối ngay khi biên dịch:

```java
public class Main {
    public static void main(String[] args) {
        int age = "twenty";
        System.out.println(age);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:3: error: incompatible types: String cannot be converted to int
        int age = "twenty";
                  ^
```

Thông báo nghĩa là: "`String` không đổi thành `int` được". Đây là điểm mạnh của Java: nhiều lỗi bị bắt **trước khi** chương trình chạy.

### 2.3. Đặt tên biến

| Quy tắc | Đúng | Sai |
| :--- | :--- | :--- |
| Bắt đầu bằng chữ, không có dấu cách | `studentName` | `student name`, `1student` |
| Từ thứ hai trở đi viết hoa chữ đầu (camelCase) | `totalPrice` | `total_price` (chạy được nhưng không theo lệ) |
| Không trùng từ khóa của Java | `className` | `class`, `int` |
| Tên nói lên ý nghĩa | `daysLeft` | `d`, `x1`, `abc` |

Sáu tháng sau mở lại, `daysLeft` tự giải thích, còn `d` thì bạn phải đoán.

### 2.4. Đổi kiểu

```java
public class Main {
    public static void main(String[] args) {
        int small = 7;
        double big = small;                          // int sang double: tự động
        System.out.println(big);

        double price = 9.99;
        int cut = (int) price;                       // double sang int: phải ghi rõ, và bị CẮT phần lẻ
        System.out.println(cut);

        int number = Integer.parseInt("42");         // chữ "42" thành số 42
        String text = String.valueOf(number);        // số thành chữ
        System.out.println(number + 1);
        System.out.println(text + 1);                // chữ + số: ghép lại, không cộng
    }
}
```

**Kết quả:**

```text
7.0
9
43
421
```

Đổ từ ly nhỏ sang ly lớn thì không tràn, nên Java tự làm. Đổ từ ly lớn sang ly nhỏ có thể mất bớt, nên bạn phải viết `(int)` để xác nhận "tôi biết mình đang làm gì". Nhớ rằng nó **cắt bỏ** phần lẻ, không làm tròn: 9.99 thành 9.

### 2.5. Hằng số và var

```java
public class Main {
    public static void main(String[] args) {
        final double VAT = 0.1;                      // final: gán một lần, không đổi được nữa
        var price = 200.0;                           // var: Java tự đoán kiểu double
        System.out.println(price * (1 + VAT));
    }
}
```

**Kết quả:**

```text
220.00000000000003
```

- `final` dùng cho những giá trị không bao giờ được đổi, theo lệ viết HOA_TOÀN_BỘ.
- `var` chỉ là cách viết ngắn. Lúc mới học nên ghi rõ kiểu để tập quen.

Kết quả là 220.00000000000003 chứ không phải 220: `double` lưu số lẻ **gần đúng**, giống như 1/3 không viết hết được thành số thập phân. Hiển thị thì làm tròn bằng `printf` ([mục 8.4](#84-in-có-định-dạng-với-printf)), còn tính tiền thật thì dùng số nguyên (đồng, xu).

---

## 3. Tính toán

### 3.1. Năm phép tính

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(17 + 5);
        System.out.println(17 - 5);
        System.out.println(17 * 5);
        System.out.println(17 / 5);            // chia hai số nguyên: BỎ phần lẻ
        System.out.println(17 % 5);            // phần dư
        System.out.println(17 / 5.0);          // có một số lẻ thì ra số lẻ
        System.out.println(2 + 3 * 4);         // nhân chia trước
        System.out.println((2 + 3) * 4);       // trong ngoặc trước
    }
}
```

**Kết quả:**

```text
22
12
85
3
2
3.4
14
20
```

![17 cái kẹo chia 5 bạn: mỗi bạn 3 cái là phép chia nguyên, dư 2 cái là phép chia lấy dư](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-division.png)

Hai phép dễ nhầm nhất:

- `17 / 5` ra **3**: 17 cái kẹo chia cho 5 bạn, mỗi bạn được 3 cái nguyên.
- `17 % 5` ra **2**: số kẹo còn dư.

Phép `%` dùng rất nhiều. `n % 2 == 0` để biết số chẵn. `phút % 60` để biết số phút lẻ. `n % 10` để lấy chữ số cuối.

### 3.2. Viết tắt

| Viết tắt | Nghĩa là | Đọc là |
| :--- | :--- | :--- |
| `x += 5` | `x = x + 5` | Tăng `x` thêm 5 |
| `x -= 5` | `x = x - 5` | Giảm `x` đi 5 |
| `x *= 2` | `x = x * 2` | Nhân đôi `x` |
| `x++` | `x = x + 1` | Tăng `x` thêm 1 |
| `x--` | `x = x - 1` | Giảm `x` đi 1 |

### 3.3. So sánh và kết hợp điều kiện

Phép so sánh luôn cho ra `true` hoặc `false`:

| Phép | Nghĩa | Phép | Nghĩa |
| :---: | :--- | :---: | :--- |
| `==` | Bằng nhau | `!=` | Khác nhau |
| `>` `<` | Lớn hơn, nhỏ hơn | `>=` `<=` | Lớn hơn hoặc bằng, nhỏ hơn hoặc bằng |
| `&&` | **Và**: cả hai cùng đúng | `\|\|` | **Hoặc**: ít nhất một cái đúng |
| `!` | **Không**: đảo ngược | | |

```java
public class Main {
    public static void main(String[] args) {
        int age = 20;
        boolean hasTicket = false;

        System.out.println(age >= 18);
        System.out.println(age >= 18 && hasTicket);       // đủ tuổi VÀ có vé
        System.out.println(age >= 18 || hasTicket);       // đủ tuổi HOẶC có vé
        System.out.println(!hasTicket);                   // KHÔNG có vé
        System.out.println(age % 2 == 0);                 // tuổi là số chẵn?
    }
}
```

**Kết quả:**

```text
true
false
true
true
true
```

> [!WARNING]
> `=` là **gán**, `==` là **so sánh**. Đây là lỗi số một của người mới. Nhớ: hỏi thì phải hỏi **hai lần** dấu bằng.

Muốn viết "tuổi từ 18 tới 60", phải tách thành hai câu hỏi: `age >= 18 && age <= 60`. Viết `18 <= age <= 60` như trong Toán thì Java không hiểu.

### 3.4. Dấu cộng với chữ

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Total: " + 1 + 2);
        System.out.println("Total: " + (1 + 2));
        System.out.println(1 + 2 + " apples");
    }
}
```

**Kết quả:**

```text
Total: 12
Total: 3
3 apples
```

Java đọc từ trái sang phải. Gặp chữ rồi thì mọi `+` phía sau đều là **ghép**. Dòng đầu: `"Total: " + 1` thành `"Total: 1"`, ghép tiếp `2` thành `"Total: 12"`. Muốn cộng trước thì đóng ngoặc.

---

## 4. Nhập từ bàn phím

`Scanner` là công cụ có sẵn để đọc những gì người dùng gõ. Vì nó nằm ở "ngăn tủ" khác nên phải `import` (lấy ra) ở đầu file:

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        // Chạy thật thì viết: new Scanner(System.in)
        // Ở đây giả lập người dùng gõ sẵn ba dòng để bạn thấy kết quả
        Scanner input = new Scanner("An\n20\n8.5\n");

        System.out.println("Your name? ");
        String name = input.nextLine();                // đọc cả dòng chữ
        System.out.println("Your age? ");
        int age = Integer.parseInt(input.nextLine());  // đọc dòng chữ rồi đổi ra số
        System.out.println("Your score? ");
        double score = Double.parseDouble(input.nextLine());

        System.out.println("Hi " + name + ", next year you are " + (age + 1));
        System.out.println("Score: " + score);
    }
}
```

**Kết quả:**

```text
Your name? 
Your age? 
Your score? 
Hi An, next year you are 21
Score: 8.5
```

![Người dùng gõ phím, Scanner đọc từng dòng, chương trình đổi chữ thành số rồi dùng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-scanner.png)

Khi chạy trên máy bạn, đổi thành `new Scanner(System.in)`. Chương trình sẽ **dừng lại chờ** ở mỗi `nextLine()` cho tới khi bạn gõ và bấm Enter.

> [!TIP]
> `Scanner` có sẵn `nextInt()` để đọc thẳng số, nhưng trộn nó với `nextLine()` thì hay bị **bỏ qua mất một dòng**: `nextInt()` chỉ lấy con số, để lại dấu Enter, và `nextLine()` kế tiếp vớ ngay phải dấu Enter đó. Cứ đọc bằng `nextLine()` rồi đổi kiểu như trên là không bao giờ gặp.

---

## 5. Cho chương trình tự quyết định

### 5.1. if và else

```java
public class Main {
    public static void main(String[] args) {
        double score = 7.2;

        if (score >= 8) {
            System.out.println("Excellent");
        } else if (score >= 6.5) {
            System.out.println("Good");
        } else if (score >= 5) {
            System.out.println("Pass");
        } else {
            System.out.println("Fail");
        }
        System.out.println("Done");
    }
}
```

**Kết quả:**

```text
Good
Done
```

Java hỏi **lần lượt từ trên xuống**, gặp câu đầu tiên đúng thì làm rồi **bỏ qua hết** phần còn lại:

```mermaid
flowchart TD
    A["score = 7.2"] --> B{"score >= 8?"}
    B -- "Có" --> C["Excellent"]
    B -- "Không" --> D{"score >= 6.5?"}
    D -- "Có" --> E["Good"]
    D -- "Không" --> F{"score >= 5?"}
    F -- "Có" --> G["Pass"]
    F -- "Không" --> H["Fail"]
    C --> I["Done"]
    E --> I
    G --> I
    H --> I
```

Vì vậy **thứ tự rất quan trọng**. Đưa `score >= 5` lên đầu thì mọi điểm từ 5 trở lên đều thành `Pass`, kể cả 9.5.

### 5.2. Luôn viết cặp ngoặc nhọn

```java
public class Main {
    public static void main(String[] args) {
        int stock = 5;
        if (stock == 0)
            System.out.println("Sold out");
            System.out.println("Please come back tomorrow");     // trông như nằm trong if
    }
}
```

**Kết quả:**

```text
Please come back tomorrow
```

Còn 5 món mà vẫn đuổi khách về. Không có `{ }` thì `if` chỉ quản **đúng một** câu lệnh ngay sau nó, thụt lề đẹp tới đâu cũng vô ích. Hãy luôn viết ngoặc nhọn, kể cả khi chỉ có một dòng.

### 5.3. switch

Khi so một biến với nhiều **giá trị cụ thể**, `switch` gọn hơn một chuỗi `if`:

```java
enum Size { S, M, L }                         // một kiểu chỉ có đúng ba giá trị

public class Main {
    public static void main(String[] args) {
        int day = 7;
        String kind = switch (day) {
            case 2, 3, 4, 5, 6 -> "work";
            case 7, 8 -> "weekend";           // 8 là Chủ nhật
            default -> "unknown";             // mọi trường hợp còn lại
        };
        System.out.println(kind);

        Size size = Size.M;
        int price = switch (size) {
            case S -> 30;
            case M -> 35;
            case L -> 40;
        };
        System.out.println(size + " costs " + price);
    }
}
```

**Kết quả:**

```text
weekend
M costs 35
```

![switch giống bảng chỉ đường ở ngã rẽ: giá trị nào thì đi lối đó, không khớp thì đi lối default](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-switch.png)

`enum` là một kiểu do bạn tự đặt, chỉ gồm vài giá trị cố định. Dùng `Size.M` an toàn hơn chữ `"M"`, vì gõ nhầm thành `Size.N` thì Java báo lỗi ngay, còn gõ nhầm chữ thì không ai nhắc.

> [!NOTE]
> Bạn sẽ gặp kiểu `switch` cũ trong nhiều tài liệu: `case 1: ... break;`. Kiểu đó quên `break` là chạy **tuột** xuống nhánh dưới. Kiểu mới với `->` không có lỗi này.

### 5.4. Toán tử ba ngôi

Chọn một trong hai giá trị thì viết gọn thành một dòng:

```java
public class Main {
    public static void main(String[] args) {
        int age = 15;
        int price = age < 18 ? 50 : 80;        // dưới 18 thì 50, không thì 80
        System.out.println(price);
    }
}
```

**Kết quả:**

```text
50
```

Đọc `điều kiện ? a : b` là "**nếu** đúng thì `a`, **không thì** `b`". Chỉ dùng cho trường hợp đơn giản. Lồng hai ba cái vào nhau thì không ai đọc nổi.

---

## 6. Bắt máy làm đi làm lại

### 6.1. while: trong khi còn đúng thì còn làm

```java
public class Main {
    public static void main(String[] args) {
        int money = 100;
        int days = 0;
        while (money >= 30) {             // còn đủ tiền ăn sáng thì còn ăn
            money -= 30;
            days++;
            System.out.println("day " + days + ", left " + money);
        }
        System.out.println("stop after " + days + " days");
    }
}
```

**Kết quả:**

```text
day 1, left 70
day 2, left 40
day 3, left 10
stop after 3 days
```

![Vòng while: hỏi điều kiện, đúng thì làm rồi quay lại hỏi, sai thì đi ra](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-while.png)

Trước **mỗi** vòng, Java hỏi lại điều kiện. Sau ngày 3 còn 10, `10 >= 30` là sai nên dừng.

> [!CAUTION]
> Quên dòng `money -= 30` thì tiền không bao giờ giảm, điều kiện đúng mãi, chương trình **chạy không bao giờ dừng**. Gặp cảnh này thì bấm ô vuông đỏ trong IntelliJ. Mỗi khi viết `while`, hãy tự hỏi: "dòng nào làm cho điều kiện có lúc trở thành sai?".

### 6.2. for: biết trước số lần

```java
public class Main {
    public static void main(String[] args) {
        for (int i = 1; i <= 5; i++) {
            System.out.print(i + " ");
        }
        System.out.println();

        int sum = 0;
        for (int i = 1; i <= 100; i++) {      // cộng từ 1 tới 100
            sum += i;
        }
        System.out.println(sum);

        for (int i = 10; i > 0; i -= 3) {     // đếm lùi, mỗi lần 3
            System.out.print(i + " ");
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
1 2 3 4 5 
5050
10 7 4 1
```

Trong ngoặc có **ba phần**, cách nhau bằng `;`:

| Phần | Ví dụ | Chạy khi nào |
| :--- | :--- | :--- |
| Bắt đầu | `int i = 1` | Một lần duy nhất, lúc đầu |
| Điều kiện | `i <= 5` | **Trước** mỗi vòng, sai thì dừng |
| Bước | `i++` | **Sau** mỗi vòng |

![Ba phần của vòng for và thứ tự chạy: bắt đầu, hỏi điều kiện, làm, bước, hỏi lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-for.png)

Hãy dò tay vòng lặp đầu tiên. Đây là kỹ năng quan trọng nhất khi học lập trình:

| Vòng | `i` | `i <= 5`? | In ra |
| :---: | :---: | :---: | :--- |
| 1 | 1 | Đúng | `1` |
| 2 | 2 | Đúng | `2` |
| 3 | 3 | Đúng | `3` |
| 4 | 4 | Đúng | `4` |
| 5 | 5 | Đúng | `5` |
| | 6 | **Sai** | Dừng |

**Chọn cái nào?** Biết trước số lần thì `for`. Chưa biết, chỉ biết lúc nào dừng, thì `while`.

### 6.3. break và continue

```java
public class Main {
    public static void main(String[] args) {
        for (int i = 1; i <= 10; i++) {
            if (i == 3) {
                continue;                 // bỏ qua số 3, sang vòng kế tiếp
            }
            if (i == 6) {
                break;                    // thoát hẳn khỏi vòng lặp
            }
            System.out.print(i + " ");
        }
        System.out.println("end");
    }
}
```

**Kết quả:**

```text
1 2 4 5 end
```

`continue` là "vòng này thôi, sang vòng sau". `break` là "nghỉ luôn".

### 6.4. Vòng lặp for-each

Muốn đi qua **từng phần tử** của một dãy mà không cần số thứ tự:

```java
public class Main {
    public static void main(String[] args) {
        String[] drinks = {"tea", "coffee", "milk"};
        for (String d : drinks) {                 // với mỗi d trong drinks
            System.out.println("I like " + d);
        }
    }
}
```

**Kết quả:**

```text
I like tea
I like coffee
I like milk
```

Dấu `:` đọc là "**trong**". Mỗi vòng, `d` lần lượt là `tea`, `coffee`, `milk`.

### 6.5. Vòng lặp trong vòng lặp

```java
public class Main {
    public static void main(String[] args) {
        for (int row = 1; row <= 3; row++) {
            for (int star = 1; star <= row; star++) {
                System.out.print("* ");
            }
            System.out.println("  row " + row);
        }
    }
}
```

**Kết quả:**

```text
*   row 1
* *   row 2
* * *   row 3
```

![Vòng ngoài đi từng hàng, với mỗi hàng vòng trong vẽ đủ số sao rồi mới xuống hàng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-nested.png)

Như kim đồng hồ: kim phút (vòng trong) đi hết một vòng thì kim giờ (vòng ngoài) mới nhích một nấc. Vòng ngoài 3 lần, vòng trong lần lượt 1, 2, 3 lần, tổng cộng in 6 ngôi sao.

---

## 7. Mảng: nhiều giá trị trong một biến

### 7.1. Vỉ trứng đánh số từ 0

Lưu điểm của 40 bạn chẳng lẽ tạo 40 biến? Dùng **mảng**: một dãy ô cùng kiểu, đứng liền nhau, có đánh số.

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] scores = {8, 5, 9, 7};              // bốn ô, đã có giá trị
        System.out.println(scores[0]);            // ô ĐẦU TIÊN là số 0
        System.out.println(scores[3]);            // ô cuối là số 3
        System.out.println(scores.length);        // có mấy ô

        scores[1] = 6;                            // thay ô số 1
        System.out.println(Arrays.toString(scores));

        int[] empty = new int[3];                 // ba ô, ban đầu đều là 0
        System.out.println(Arrays.toString(empty));
    }
}
```

**Kết quả:**

```text
8
7
4
[8, 6, 9, 7]
[0, 0, 0]
```

![Mảng 4 ô đánh số từ 0 tới 3, ô cuối cùng là length trừ 1](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-array.png)

**Vì sao đếm từ 0?** Con số đó là "cách ô đầu tiên bao xa". Ô đầu cách chính nó 0 ô. Vì vậy ô cuối luôn là `length - 1`.

Hai điều cần nhớ: mảng có **độ dài cố định**, tạo 4 ô thì mãi là 4 ô. Và in thẳng `System.out.println(scores)` ra một chuỗi vô nghĩa, phải dùng `Arrays.toString`.

### 7.2. Ba việc hay làm với mảng

```java
public class Main {
    public static void main(String[] args) {
        int[] scores = {8, 5, 9, 7};

        int sum = 0;                              // 1. tính tổng: bắt đầu từ 0, cộng dần
        for (int s : scores) {
            sum += s;
        }
        System.out.println("average " + (double) sum / scores.length);

        int max = scores[0];                      // 2. tìm lớn nhất: tạm coi ô đầu là lớn nhất
        for (int s : scores) {
            if (s > max) {
                max = s;                          // gặp ai lớn hơn thì đổi ngôi
            }
        }
        System.out.println("max " + max);

        int count = 0;                            // 3. đếm: thấy ai đạt thì cộng 1
        for (int s : scores) {
            if (s >= 7) {
                count++;
            }
        }
        System.out.println(count + " good scores");
    }
}
```

**Kết quả:**

```text
average 7.25
max 9
3 good scores
```

Dò tay phần tìm lớn nhất:

| Xét `s` | `max` trước đó | `s > max`? | `max` sau đó |
| :---: | :---: | :---: | :---: |
| 8 | 8 | Không | 8 |
| 5 | 8 | Không | 8 |
| 9 | 8 | **Có** | **9** |
| 7 | 9 | Không | 9 |

Ba khuôn này (cộng dồn, giữ kỷ lục, đếm) dùng lại trong hàng nghìn bài toán khác nhau.

### 7.3. Bước ra ngoài mảng

```java
public class Main {
    public static void main(String[] args) {
        int[] scores = {8, 5, 9, 7};
        for (int i = 0; i <= scores.length; i++) {        // sai: phải là <
            System.out.println(scores[i]);
        }
    }
}
```

**Kết quả:**

```text
8
5
9
7
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 4 out of bounds for length 4
	at Main.main(Main.java:5)
```

In được bốn số rồi **sập**. Thông báo nói rõ: "vị trí 4 nằm ngoài mảng có độ dài 4". Vòng lặp theo chỉ số luôn là `i < scores.length`, không có dấu bằng.

### 7.4. Mảng hai chiều

Bảng có hàng và cột thì dùng mảng của các mảng:

```java
public class Main {
    public static void main(String[] args) {
        int[][] seats = {
                {1, 0, 1},                        // hàng 0: 1 là có người, 0 là trống
                {0, 0, 1}                         // hàng 1
        };
        System.out.println(seats[1][2]);          // hàng 1, cột 2

        int free = 0;
        for (int[] row : seats) {
            for (int seat : row) {
                if (seat == 0) {
                    free++;
                }
            }
        }
        System.out.println(free + " free seats");
    }
}
```

**Kết quả:**

```text
1
3 free seats
```

![Mảng hai chiều là bảng có hàng và cột, seats 1 2 là hàng 1 cột 2](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-grid.png)

Luôn đọc là **hàng trước, cột sau**.

---

## 8. Làm việc với chữ

### 8.1. Những thao tác hay dùng

```java
public class Main {
    public static void main(String[] args) {
        String s = "Hello Java";
        System.out.println(s.length());               // số ký tự, tính cả dấu cách
        System.out.println(s.charAt(0));              // ký tự ở vị trí 0
        System.out.println(s.toUpperCase());
        System.out.println(s.substring(6));           // từ vị trí 6 tới hết
        System.out.println(s.substring(0, 5));        // từ 0 tới TRƯỚC 5
        System.out.println(s.indexOf("Java"));        // nằm ở vị trí nào
        System.out.println(s.contains("java"));       // có chứa không, phân biệt hoa thường
        System.out.println(s.replace("Java", "World"));
        System.out.println("  tea  ".trim() + "|");   // bỏ dấu cách hai đầu
        System.out.println("a,b,c".split(",").length);
    }
}
```

**Kết quả:**

```text
10
H
HELLO JAVA
Java
Hello
6
false
Hello World
tea|
3
```

![Chuỗi Hello Java là dãy ký tự đánh số từ 0, substring 0 5 lấy năm ký tự đầu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-string.png)

Chuỗi cũng đánh số từ 0 như mảng. Khác nhau một chút: độ dài của mảng là `length` (không ngoặc), của chuỗi là `length()` (có ngoặc).

### 8.2. So sánh chữ bằng equals

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        String typed = new Scanner("yes").nextLine();     // chữ người dùng gõ vào
        System.out.println(typed == "yes");               // SAI cách
        System.out.println(typed.equals("yes"));          // đúng cách
        System.out.println(typed.equalsIgnoreCase("YES"));
    }
}
```

**Kết quả:**

```text
false
true
true
```

> [!IMPORTANT]
> So sánh chữ thì **luôn dùng `equals`**. `==` với chuỗi hỏi "có phải **cùng một vật** không?", còn `equals` mới hỏi "**nội dung** có giống nhau không?". Hai tờ giấy cùng ghi chữ "yes" vẫn là hai tờ giấy. Lý do sâu hơn nằm ở [bài Lớp và đối tượng](../oop/01-class-and-object.md#9-tostring-và-equals). Muốn học kỹ về chuỗi thì có hẳn [phần String](../strings/01-string-basics.md) gồm 7 bài.

### 8.3. Chuỗi không bao giờ thay đổi

```java
public class Main {
    public static void main(String[] args) {
        String name = "an";
        name.toUpperCase();                      // tạo ra "AN" rồi... vứt đi
        System.out.println(name);

        name = name.toUpperCase();               // phải cất kết quả lại
        System.out.println(name);

        StringBuilder sb = new StringBuilder();  // cần ghép rất nhiều lần thì dùng cái này
        for (int i = 1; i <= 5; i++) {
            sb.append(i).append("-");
        }
        System.out.println(sb);
    }
}
```

**Kết quả:**

```text
an
AN
1-2-3-4-5-
```

Mọi thao tác trên `String` đều trả về một chuỗi **mới**, chuỗi cũ giữ nguyên. `StringBuilder` thì khác: nó là tờ nháp, viết thêm vào được, nên nhanh hơn nhiều khi phải ghép trong vòng lặp.

### 8.4. In có định dạng với printf

```java
public class Main {
    public static void main(String[] args) {
        String item = "Tea";
        int count = 3;
        double total = 104.5678;
        System.out.printf("%s x%d = %.2f%n", item, count, total);
        System.out.printf("|%-8s|%5d|%n", item, count);
    }
}
```

**Kết quả:**

```text
Tea x3 = 104.57
|Tea     |    3|
```

| Ký hiệu | Chỗ dành cho |
| :---: | :--- |
| `%s` | Chữ |
| `%d` | Số nguyên |
| `%.2f` | Số lẻ, giữ 2 chữ số sau dấu chấm (có làm tròn) |
| `%n` | Xuống dòng |
| `%-8s`, `%5d` | Chiếm 8 chỗ canh trái, chiếm 5 chỗ canh phải, để kẻ bảng cho thẳng |

---

## 9. Hàm: đặt tên cho một việc

### 9.1. Vì sao cần hàm?

Bạn cần tính tiền có thuế ở mười chỗ. Chép công thức mười lần thì lúc thuế đổi phải sửa mười chỗ, và chắc chắn quên một. Hãy **đặt tên** cho công thức đó, rồi gọi tên:

```java
public class Main {
    static double withTax(double price) {        // nhận price, trả về một số double
        return price * 1.1;
    }

    static void greet(String name) {             // void: chỉ làm, không trả về gì
        System.out.println("Hello " + name);
    }

    public static void main(String[] args) {
        greet("An");
        greet("Binh");

        double tea = withTax(100);
        System.out.printf("%.1f%n", tea);
        System.out.printf("%.1f%n", withTax(250) + withTax(50));
    }
}
```

**Kết quả:**

```text
Hello An
Hello Binh
110.0
330.0
```

![Hàm là chiếc máy: bỏ nguyên liệu vào, máy làm việc, đưa ra thành phẩm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-method.png)

Hàm giống chiếc máy xay: bỏ cam vào (tham số), máy chạy (thân hàm), ra nước cam (giá trị trả về). Người dùng không cần biết lưỡi dao quay thế nào.

### 9.2. Từng phần của một hàm

```text
static  double  withTax  (double price)  {
  │       │        │           │
  │       │        │           └─ tham số: đưa gì vào
  │       │        └─ tên hàm, nên là động từ
  │       └─ kiểu trả về, void nếu không trả về gì
  └─ lúc này cứ viết static, học OOP xong sẽ rõ
```

- `return` làm hai việc: **đưa kết quả ra**, và **kết thúc hàm** ngay lập tức.
- Biến trong ngoặc lúc viết hàm gọi là **tham số**, giá trị thật lúc gọi là **đối số**.
- Hàm viết **ngang hàng** với `main`, không viết bên trong `main`.

### 9.3. In ra và trả về là hai việc khác nhau

```java
public class Main {
    static void printDouble(int x) {
        System.out.println(x * 2);
    }

    static int getDouble(int x) {
        return x * 2;
    }

    public static void main(String[] args) {
        printDouble(5);                       // hiện ra màn hình, hết
        int y = getDouble(5) + 1;             // có kết quả trong tay, dùng tiếp được
        System.out.println(y);
        getDouble(100);                       // gọi mà không dùng: không thấy gì cả
    }
}
```

**Kết quả:**

```text
10
11
```

Người mới hay nhầm hai thứ này. **In** là nói to cho mọi người nghe. **Trả về** là đưa tận tay người gọi. Hàm trả về kết quả thì linh hoạt hơn, vì người gọi muốn in, cộng tiếp hay cất đi đều được.

### 9.4. Đưa bản sao vào hàm

```java
import java.util.Arrays;

public class Main {
    static void change(int number, int[] list) {
        number = 99;                          // chỉ sửa bản sao
        list[0] = 99;                         // sửa thật ô đầu của mảng
    }

    public static void main(String[] args) {
        int n = 1;
        int[] a = {1, 2, 3};
        change(n, a);
        System.out.println(n + " " + Arrays.toString(a));
    }
}
```

**Kết quả:**

```text
1 [99, 2, 3]
```

![Đưa số vào hàm là photo một tờ giấy, đưa mảng vào hàm là đưa địa chỉ nhà](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-copy.png)

Java luôn đưa **bản sao** vào hàm. Với số, bản sao của số 1 là một số 1 khác, sửa thoải mái không ảnh hưởng ai. Với mảng, thứ được sao là **địa chỉ** của mảng. Hai người cầm hai tờ giấy ghi cùng một địa chỉ, người này vào nhà sơn lại tường thì người kia tới cũng thấy tường mới.

### 9.5. Biến sống ở đâu?

```java
public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 3; i++) {
            int square = i * i;
        }
        System.out.println(square);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:6: error: cannot find symbol
        System.out.println(square);
                           ^
  symbol:   variable square
  location: class Main
```

Biến chỉ sống trong cặp `{ }` nơi nó được tạo ra. `square` sinh ra trong vòng lặp và biến mất khi hết vòng. Cần dùng bên ngoài thì tạo nó **trước** vòng lặp.

---

## 10. Khi có lỗi

Gặp lỗi không phải là bạn kém. Lập trình viên mười năm kinh nghiệm vẫn gặp lỗi mỗi ngày, họ chỉ **đọc lỗi nhanh hơn**.

### 10.1. Ba loại lỗi

![Ba loại lỗi: lỗi biên dịch, lỗi khi chạy, lỗi logic, càng về sau càng khó tìm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-errors.png)

| Loại | Khi nào | Ai phát hiện | Ví dụ |
| :--- | :--- | :--- | :--- |
| **Lỗi biên dịch** | Trước khi chạy | Java, chỉ rõ dòng | Quên `;`, sai kiểu, gõ nhầm tên |
| **Lỗi khi chạy** (exception) | Đang chạy thì sập | Java, chỉ rõ dòng | Chia cho 0, vượt chỉ số mảng |
| **Lỗi logic** | Chạy êm nhưng kết quả sai | **Chỉ có bạn** | Tính trung bình mà quên chia |

### 10.2. Đọc thông báo lỗi

```java
public class Main {
    public static void main(String[] args) {
        int total = 10
        System.out.println(totl);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:3: error: ';' expected
        int total = 10
                      ^
```

Đọc theo thứ tự: `Main.java:3` là **file và số dòng**, sau chữ `error:` là **nội dung**: "thiếu dấu `;`". Dấu `^` chỉ đúng chỗ. Sửa xong lỗi này rồi chạy lại, Java mới báo tiếp lỗi thứ hai: `totl` gõ thiếu chữ `a`.

Còn đây là lỗi khi chạy:

```java
public class Main {
    static int divide(int a, int b) {
        return a / b;
    }

    public static void main(String[] args) {
        System.out.println(divide(10, 2));
        System.out.println(divide(10, 0));
    }
}
```

**Kết quả:**

```text
5
Exception in thread "main" java.lang.ArithmeticException: / by zero
	at Main.divide(Main.java:3)
	at Main.main(Main.java:8)
```

Dòng đầu nói **chuyện gì**: `/ by zero`, chia cho 0. Các dòng `at ...` nói **ở đâu**, đọc từ trên xuống: lỗi xảy ra trong `divide` ở dòng 3, và `divide` được gọi từ `main` ở dòng 8.

| Thông báo hay gặp | Nghĩa là | Xem lại |
| :--- | :--- | :--- |
| `';' expected` | Thiếu dấu chấm phẩy | Cuối dòng được chỉ |
| `cannot find symbol` | Không biết tên này là gì | Gõ nhầm tên, quên `import`, biến đã hết đời |
| `incompatible types` | Bỏ sai loại vào hộp | Kiểu hai bên dấu `=` |
| `missing return statement` | Hàm hứa trả về mà có nhánh không trả | Nhánh `else` |
| `reached end of file while parsing` | Thiếu dấu `}` | Đếm lại ngoặc |
| `ArrayIndexOutOfBoundsException` | Vượt ra ngoài mảng | Điều kiện vòng lặp |
| `NullPointerException` | Dùng một biến chưa trỏ tới đâu | Biến đó đã được gán chưa |
| `NumberFormatException` | Đổi chữ không phải số thành số | Dữ liệu nhập vào |

> [!TIP]
> Có nhiều lỗi thì **sửa lỗi đầu tiên trước** rồi chạy lại. Các lỗi sau thường chỉ là hậu quả dây chuyền.

### 10.3. try và catch

Người dùng gõ chữ vào ô nhập số thì chương trình không nên sập. `try` là "làm thử", `catch` là "nếu có chuyện thì làm thế này":

```java
public class Main {
    static int toNumber(String text) {
        try {
            return Integer.parseInt(text);
        } catch (NumberFormatException e) {
            System.out.println("\"" + text + "\" is not a number, use 0");
            return 0;
        }
    }

    public static void main(String[] args) {
        System.out.println(toNumber("42"));
        System.out.println(toNumber("abc"));
        System.out.println("still running");
    }
}
```

**Kết quả:**

```text
42
"abc" is not a number, use 0
0
still running
```

`e` là vật chứa thông tin về lỗi, `e.getMessage()` cho biết nội dung. Chỉ bắt những lỗi bạn **biết cách xử lý**. Bắt hết mọi lỗi rồi im lặng bỏ qua thì chương trình sai mà không ai hay. Muốn học kỹ phần này, xem [loạt bài Exceptions](../exceptions/01-overview.md).

### 10.4. Tìm lỗi logic

Kết quả sai mà không có thông báo gì, hãy **soi từng bước**:

1. **In ra giữa chừng:** thêm `System.out.println("sum = " + sum);` vào trong vòng lặp để xem giá trị thay đổi thế nào.
2. **Dò tay:** kẻ bảng như ở mục 6.2, mỗi cột một biến.
3. **Dùng Debug:** trong IntelliJ, bấm vào lề trái cạnh số dòng để đặt chấm đỏ, bấm nút con bọ, rồi bấm F8 để đi từng dòng và xem mọi biến.
4. **Thử với dữ liệu nhỏ nhất:** mảng một phần tử, số 0, chuỗi rỗng. Lỗi rất hay nấp ở những trường hợp biên.

---

## 11. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 11.1. Chia rồi mới đổi

```java
public class Main {
    public static void main(String[] args) {
        double a = 5 / 2;
        double b = 5 / 2.0;
        System.out.println(a + " " + b);
    }
}
```

**Kết quả:**

```text
2.0 2.5
```

`5 / 2` là chia hai số nguyên nên ra 2 **trước**, rồi mới đổi thành 2.0. Phần lẻ đã mất từ lúc chia.

### 11.2. Trước hay sau?

```java
public class Main {
    public static void main(String[] args) {
        int x = 5;
        System.out.println(x++);         // dùng trước, tăng sau
        System.out.println(x);
        System.out.println(++x);         // tăng trước, dùng sau
    }
}
```

**Kết quả:**

```text
5
6
7
```

`x++` đưa giá trị **cũ** ra rồi mới tăng. Để khỏi nhầm, hãy viết `x++;` thành một dòng riêng.

### 11.3. Vòng lặp chạy mấy lần?

```java
public class Main {
    public static void main(String[] args) {
        int count = 0;
        for (int i = 0; i < 10; i += 3) {
            count++;
        }
        System.out.println(count);
    }
}
```

**Kết quả:**

```text
4
```

`i` lần lượt là 0, 3, 6, 9 rồi tới 12 thì dừng. Bốn lần. Dò bằng tay luôn chắc hơn nhẩm.

### 11.4. Số tràn

```java
public class Main {
    public static void main(String[] args) {
        int big = 2_000_000_000;
        System.out.println(big + big);
        System.out.println((long) big + big);
    }
}
```

**Kết quả:**

```text
-294967296
4000000000
```

`int` chứa tối đa khoảng 2,1 tỉ. Vượt quá thì nó **quay vòng** sang số âm như đồng hồ công tơ mét, không báo lỗi gì. Số lớn thì dùng `long`.

---

## 12. Ví dụ tổng hợp: sổ điểm của lớp

**Yêu cầu:** có tên và điểm của các bạn trong lớp. In bảng điểm kèm xếp loại, điểm trung bình, bạn cao điểm nhất, và biểu đồ số bạn mỗi loại.

```java
public class Main {
    static String rank(double score) {
        if (score >= 8) {
            return "A";
        }
        if (score >= 6.5) {
            return "B";
        }
        if (score >= 5) {
            return "C";
        }
        return "F";
    }

    static double average(double[] scores) {
        double sum = 0;
        for (double s : scores) {
            sum += s;
        }
        return sum / scores.length;
    }

    static int indexOfMax(double[] scores) {              // trả về VỊ TRÍ, không phải điểm
        int best = 0;
        for (int i = 1; i < scores.length; i++) {
            if (scores[i] > scores[best]) {
                best = i;
            }
        }
        return best;
    }

    static int countRank(double[] scores, String wanted) {
        int count = 0;
        for (double s : scores) {
            if (rank(s).equals(wanted)) {                 // so sánh chữ bằng equals
                count++;
            }
        }
        return count;
    }

    public static void main(String[] args) {
        String[] names = {"An", "Binh", "Chi", "Dung", "Em"};
        double[] scores = {8.5, 6.0, 9.25, 4.5, 7.0};

        for (int i = 0; i < names.length; i++) {
            System.out.printf("%-6s%6.2f  %s%n", names[i], scores[i], rank(scores[i]));
        }

        System.out.printf("average %.2f%n", average(scores));
        System.out.println("best: " + names[indexOfMax(scores)]);

        String[] ranks = {"A", "B", "C", "F"};
        for (String r : ranks) {
            System.out.println(r + " " + "#".repeat(countRank(scores, r)));
        }
    }
}
```

**Kết quả:**

```text
An      8.50  A
Binh    6.00  C
Chi     9.25  A
Dung    4.50  F
Em      7.00  B
average 7.05
best: Chi
A ##
B #
C #
F #
```

![Chương trình sổ điểm chia thành bốn hàm nhỏ, main chỉ lo gọi và in](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/01-gradebook.png)

**Nhìn lại:**

- `main` đọc như một bản tóm tắt. Muốn biết xếp loại tính sao thì mở `rank`, không cần đọc hết.
- `indexOfMax` trả về **vị trí** thay vì điểm, nhờ vậy tra được cả tên lẫn điểm.
- Tên và điểm của một người nằm ở **hai mảng khác nhau**, chỉ liên hệ với nhau qua số thứ tự. Sắp xếp một mảng mà quên mảng kia là loạn hết.

Vấn đề ở gạch đầu dòng cuối chính là lý do **lập trình hướng đối tượng** ra đời, và là câu chuyện mở đầu của [bài kế tiếp](../oop/01-class-and-object.md).

**Tự thử thêm:** thêm hàm tìm bạn thấp điểm nhất, và in tên những bạn trên trung bình.

---

## 13. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên `;` hoặc thiếu `}` | Không biên dịch được. Đọc số dòng trong thông báo |
| 2 | Dùng `=` để so sánh | Phải là `==` |
| 3 | So sánh chữ bằng `==` | Lúc đúng lúc sai. Dùng `equals` |
| 4 | Chia hai số nguyên rồi ngạc nhiên vì mất phần lẻ | Đổi một số thành `double` |
| 5 | Vòng lặp mảng viết `i <= a.length` | Vượt chỉ số. Phải là `<` |
| 6 | Quên thay đổi biến trong `while` | Chạy mãi không dừng |
| 7 | Bỏ ngoặc nhọn sau `if` | Chỉ một dòng nằm trong `if` |
| 8 | Đặt `;` ngay sau `if (...)` hoặc `for (...)` | Thân bị cắt rời, chạy sai mà không báo lỗi |
| 9 | Gọi `name.toUpperCase()` mà không cất kết quả | Chuỗi cũ không đổi |
| 10 | Viết hàm bên trong `main` | Lỗi biên dịch. Hàm phải ngang hàng với `main` |
| 11 | Tên file khác tên lớp `public` | Lỗi biên dịch |
| 12 | Hoảng khi thấy chữ đỏ rồi xóa hết viết lại | Đọc dòng đầu tiên, nó đã nói phải sửa ở đâu |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - Code chạy **từ trên xuống**, bắt đầu ở `main`.
> - **Biến** là hộp có tên và có kiểu: `int`, `double`, `boolean`, `char`, `String`.
> - `=` là bỏ vào hộp, `==` là hỏi bằng nhau. So chữ thì `equals`.
> - `/` với hai số nguyên bỏ phần lẻ, `%` lấy phần dư.
> - `if` hỏi từ trên xuống, gặp câu đúng đầu tiên thì dừng. `switch` để so với nhiều giá trị cụ thể.
> - `for` khi biết số lần, `while` khi chỉ biết lúc dừng, for-each khi đi qua từng phần tử.
> - **Mảng** đánh số từ 0, ô cuối là `length - 1`, độ dài cố định.
> - **Hàm** nhận tham số, trả về kết quả bằng `return`. In và trả về là hai việc khác nhau.
> - Đọc lỗi: **số dòng** trước, **nội dung** sau, sửa lỗi đầu tiên trước.

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 15.1. Dễ: Tính tiền trà sữa

Một ly trà sữa giá 35.000 đồng, mỗi phần trân châu thêm 5.000 đồng. Khách mua 2 ly, mỗi ly thêm 1 phần trân châu, và đưa 100.000 đồng. Viết chương trình tính tổng tiền và tiền thối. Hãy đặt tên biến cho từng con số, đừng viết thẳng số vào phép tính.

**Kết quả cần in ra:**

```text
Total: 80000
Change: 20000
```

<details>
<summary><b>Gợi ý</b></summary>

Cần bốn biến `int`: giá một ly, giá trân châu, số ly, tiền khách đưa. Tổng tiền bằng (giá ly + giá trân châu) nhân số ly. Nhớ cặp ngoặc tròn.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    public static void main(String[] args) {
        int teaPrice = 35000;
        int toppingPrice = 5000;
        int cups = 2;
        int paid = 100000;

        int total = (teaPrice + toppingPrice) * cups;
        int change = paid - total;

        System.out.println("Total: " + total);
        System.out.println("Change: " + change);
    }
}
```

Quên cặp ngoặc thì máy tính `5000 * 2` trước rồi mới cộng 35000, ra 45000. Nhân và chia luôn làm trước cộng và trừ ([mục 3.1](#31-năm-phép-tính)). Đặt tên cho từng con số còn có lợi: mai quán tăng giá thì chỉ sửa đúng một dòng.

</details>

### 15.2. Dễ: Giá vé theo tuổi

Rạp phim bán vé: dưới 6 tuổi miễn phí, từ 6 tới 17 tuổi 45.000, từ 18 tới 59 tuổi 90.000, từ 60 tuổi trở lên 50.000. Viết hàm `ticketPrice(int age)` trả về giá vé, rồi thử với các tuổi 5, 6, 17, 18, 60.

**Kết quả cần in ra:**

```text
5 -> 0
6 -> 45000
17 -> 45000
18 -> 90000
60 -> 50000
```

<details>
<summary><b>Gợi ý</b></summary>

Hỏi lần lượt từ tuổi nhỏ tới tuổi lớn bằng `if`, `else if`. Đã qua được câu hỏi `age < 6` thì ở câu sau chỉ cần hỏi `age < 18`, không cần ghi lại `age >= 6`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static int ticketPrice(int age) {
        if (age < 6) {
            return 0;
        } else if (age < 18) {
            return 45000;
        } else if (age < 60) {
            return 90000;
        } else {
            return 50000;
        }
    }

    public static void main(String[] args) {
        int[] ages = {5, 6, 17, 18, 60};
        for (int age : ages) {
            System.out.println(age + " -> " + ticketPrice(age));
        }
    }
}
```

Các tuổi 5, 6, 17, 18, 60 không phải chọn bừa. Đó là những con số nằm **sát ranh giới**, nơi người ta hay viết nhầm `<` với `<=`. Khi thử chương trình, hãy luôn thử đúng ở ranh giới.

</details>

### 15.3. Vừa: Bảng cửu chương

Viết hàm `printTable(int n)` in bảng cửu chương của `n`, từ 1 tới 5. Gọi hàm này cho số 7.

**Kết quả cần in ra:**

```text
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
7 x 4 = 28
7 x 5 = 35
```

<details>
<summary><b>Gợi ý</b></summary>

Số lần lặp đã biết trước (5 lần) nên dùng `for`. Hàm này chỉ in, không trả về gì, nên kiểu trả về là `void`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static void printTable(int n) {
        for (int i = 1; i <= 5; i++) {
            System.out.println(n + " x " + i + " = " + (n * i));
        }
    }

    public static void main(String[] args) {
        printTable(7);
    }
}
```

Cặp ngoặc quanh `n * i` ở đây không bắt buộc, vì nhân được tính trước. Nhưng nếu đổi thành phép cộng mà bỏ ngoặc, `" = " + n + i` sẽ ghép chữ và in ra `= 71` thay vì `= 8`.

</details>

### 15.4. Vừa: Cả lớp có bao nhiêu bạn trên trung bình?

Cho mảng điểm `{6.5, 8.0, 5.0, 9.5, 7.0}`. In ra điểm trung bình (1 chữ số lẻ), điểm cao nhất, và số bạn có điểm **lớn hơn** trung bình.

**Kết quả cần in ra:**

```text
Average: 7.2
Max: 9.5
Above average: 2
```

<details>
<summary><b>Gợi ý</b></summary>

Phải biết điểm trung bình rồi mới đếm được ai cao hơn. Vì vậy cần duyệt mảng **hai lần**: lần đầu tính tổng và tìm lớn nhất, lần sau để đếm.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    public static void main(String[] args) {
        double[] scores = {6.5, 8.0, 5.0, 9.5, 7.0};

        double sum = 0;
        double max = scores[0];
        for (double s : scores) {
            sum += s;
            if (s > max) {
                max = s;
            }
        }
        double average = sum / scores.length;

        int count = 0;
        for (double s : scores) {
            if (s > average) {
                count++;
            }
        }

        System.out.printf("Average: %.1f%n", average);
        System.out.println("Max: " + max);
        System.out.println("Above average: " + count);
    }
}
```

`max` bắt đầu bằng `scores[0]`, không phải bằng 0. Bắt đầu bằng 0 vẫn đúng với bảng điểm, nhưng sai với một dãy toàn số âm, ví dụ nhiệt độ mùa đông.

</details>

### 15.5. Khó: Chữ đọc xuôi đọc ngược đều giống nhau

Viết hàm `isPalindrome(String s)` trả về `true` nếu chuỗi đọc xuôi và đọc ngược như nhau, không phân biệt hoa thường. Thử với `"Level"`, `"Java"`, `"a"`.

**Kết quả cần in ra:**

```text
Level: true
Java: false
a: true
```

<details>
<summary><b>Gợi ý</b></summary>

Đặt hai ngón tay ở hai đầu chuỗi: `left = 0` và `right = s.length() - 1`. So hai ký tự, khác nhau thì trả lời `false` ngay, giống nhau thì mỗi ngón tay bước vào trong một bước. Dừng khi hai ngón tay gặp nhau.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static boolean isPalindrome(String s) {
        String text = s.toLowerCase();
        int left = 0;
        int right = text.length() - 1;
        while (left < right) {
            if (text.charAt(left) != text.charAt(right)) {
                return false;
            }
            left++;
            right--;
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println("Level: " + isPalindrome("Level"));
        System.out.println("Java: " + isPalindrome("Java"));
        System.out.println("a: " + isPalindrome("a"));
    }
}
```

`return false` kết thúc hàm ngay lập tức, không cần so nốt. Chỉ khi đi hết vòng lặp mà không thấy chỗ nào khác thì mới được kết luận `true`. Chuỗi một ký tự không vào vòng lặp lần nào, nên cũng là `true`.

</details>

### 15.6. Khó: Tìm số nguyên tố

Số nguyên tố là số lớn hơn 1, chỉ chia hết cho 1 và chính nó. Viết hàm `isPrime(int n)`, rồi in các số nguyên tố từ 1 tới 30 trên một dòng, cách nhau một dấu cách.

**Kết quả cần in ra:**

```text
2 3 5 7 11 13 17 19 23 29
```

<details>
<summary><b>Gợi ý</b></summary>

Thử chia `n` cho 2, 3, 4... Có số nào chia hết (`n % i == 0`) thì không phải số nguyên tố. Không cần thử tới tận `n`: nếu `n = a * b` thì số nhỏ hơn trong hai số luôn thỏa `a * a <= n`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static boolean isPrime(int n) {
        if (n < 2) {
            return false;
        }
        for (int i = 2; i * i <= n; i++) {
            if (n % i == 0) {
                return false;
            }
        }
        return true;
    }

    public static void main(String[] args) {
        for (int n = 1; n <= 30; n++) {
            if (isPrime(n)) {
                System.out.print(n + " ");
            }
        }
        System.out.println();
    }
}
```

Tách phần kiểm tra ra một hàm riêng giúp vòng lặp trong `main` đọc như một câu nói: *với mỗi số từ 1 tới 30, nếu là số nguyên tố thì in ra*. Đây là lý do quan trọng nhất để viết hàm: cho người đọc hiểu nhanh.

</details>

---

## 16. Câu hỏi ôn tập

### Bắt đầu

<details>
<summary><b>Câu 1:</b> Lập trình là gì?</summary>

Viết những chỉ dẫn từng bước cho máy tính làm theo. Máy làm đúng y những gì bạn viết, theo đúng thứ tự.

</details>

<details>
<summary><b>Câu 2:</b> Từ file <code>Main.java</code> tới lúc chạy có mấy bước?</summary>

Hai bước: biên dịch bằng `javac` ra `Main.class`, rồi JVM chạy file đó.

</details>

<details>
<summary><b>Câu 3:</b> Chương trình Java bắt đầu chạy từ đâu?</summary>

Từ hàm `main`. Dòng đầy đủ là `public static void main(String[] args)`. Gõ sai một chữ, ví dụ `Main` viết hoa, là Java báo không tìm thấy hàm `main`.

</details>

<details>
<summary><b>Câu 4:</b> <code>System.out.println</code> và <code>System.out.print</code> khác nhau thế nào?</summary>

`println` in xong thì xuống dòng, `print` thì không. Muốn in nhiều thứ trên cùng một dòng thì dùng `print`, xong thì gọi `System.out.println()` để xuống dòng.

</details>

### Biến và phép tính

<details>
<summary><b>Câu 5:</b> Câu <code>int age = 20;</code> nghĩa là gì?</summary>

Tạo một biến tên `age` kiểu số nguyên và bỏ giá trị 20 vào. Đọc dấu `=` là "gán cho", không phải "bằng". Vế phải tính xong rồi mới bỏ vào vế trái.

</details>

<details>
<summary><b>Câu 6:</b> <code>x = x + 1</code> có vô lý không?</summary>

Không. `=` nghĩa là gán: lấy giá trị của `x`, cộng 1, bỏ lại vào `x`.

</details>

<details>
<summary><b>Câu 7:</b> Lưu điểm 8.5 thì dùng kiểu nào? Lưu tên người thì dùng kiểu nào?</summary>

`double` cho điểm, `String` cho tên. Tên người phải nằm trong dấu nháy kép: `String name = "An";`.

</details>

<details>
<summary><b>Câu 8:</b> <code>17 / 5</code> và <code>17 % 5</code> ra gì?</summary>

3 và 2. Chia hai số nguyên thì bỏ phần lẻ, `%` lấy phần dư. Muốn ra 3.4 thì ít nhất một bên phải là số thực: `17 / 5.0`.

</details>

<details>
<summary><b>Câu 9:</b> Làm sao biết <code>n</code> là số chẵn?</summary>

`n % 2 == 0`. Số lẻ thì `n % 2 != 0`. Đừng viết `n % 2 == 1`, vì với số âm phép này ra `-1`.

</details>

<details>
<summary><b>Câu 10:</b> <code>"Total: " + 1 + 2</code> ra gì?</summary>

`Total: 12`. Đã gặp chữ thì `+` là ghép. Muốn cộng trước thì viết `(1 + 2)`.

</details>

<details>
<summary><b>Câu 11:</b> <code>(int) 9.99</code> ra bao nhiêu?</summary>

9. Ép kiểu cắt bỏ phần lẻ, không làm tròn. Muốn làm tròn thì dùng `Math.round(9.99)`, ra 10.

</details>

### Điều kiện và vòng lặp

<details>
<summary><b>Câu 12:</b> <code>=</code> và <code>==</code> khác nhau thế nào?</summary>

`=` gán giá trị, `==` so sánh có bằng nhau không. Viết nhầm `if (a = 5)` với số nguyên thì Java báo lỗi biên dịch, nên bạn sẽ biết ngay. Riêng chuỗi thì so bằng `equals`, không dùng `==`.

</details>

<details>
<summary><b>Câu 13:</b> Viết điều kiện "tuổi từ 18 tới 60".</summary>

`age >= 18 && age <= 60`. Không viết được `18 <= age <= 60` như trong toán, vì Java tính vế trái ra `true` hoặc `false` rồi không so tiếp với 60 được.

</details>

<details>
<summary><b>Câu 14:</b> Trong chuỗi <code>if</code>, <code>else if</code>, có khi nào hai nhánh cùng chạy không?</summary>

Không. Chỉ nhánh đúng đầu tiên chạy, phần còn lại bị bỏ qua.

</details>

<details>
<summary><b>Câu 15:</b> Khi nào dùng <code>for</code>, khi nào dùng <code>while</code>?</summary>

`for` khi biết trước số lần lặp. `while` khi chỉ biết điều kiện dừng.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao vòng <code>while</code> có thể chạy mãi?</summary>

Vì trong thân không có gì làm cho điều kiện trở thành sai. Ví dụ quên `i++`. Khi lỡ chạy mãi thì nhấn nút dừng màu đỏ trong IntelliJ, hoặc `Ctrl + C` trong cửa sổ dòng lệnh.

</details>

<details>
<summary><b>Câu 17:</b> <code>break</code> và <code>continue</code> khác nhau thế nào?</summary>

`break` thoát hẳn vòng lặp. `continue` bỏ qua phần còn lại của vòng này và sang vòng kế tiếp.

</details>

<details>
<summary><b>Câu 18:</b> <code>for (int i = 0; i &lt; 10; i += 3)</code> chạy mấy lần?</summary>

4 lần, với `i` là 0, 3, 6, 9. Sau lần cuối `i` thành 12, điều kiện `12 < 10` sai nên dừng.

</details>

### Mảng và chuỗi

<details>
<summary><b>Câu 19:</b> Mảng <code>a</code> có 5 phần tử. Phần tử đầu và cuối viết thế nào?</summary>

`a[0]` và `a[4]`, hay `a[a.length - 1]`. Số thứ tự bắt đầu từ 0, nên `a[5]` là ra ngoài mảng và bị `ArrayIndexOutOfBoundsException`.

</details>

<details>
<summary><b>Câu 20:</b> <code>ArrayIndexOutOfBoundsException</code> nghĩa là gì?</summary>

Truy cập một vị trí không tồn tại trong mảng, thường do vòng lặp viết `<=` thay vì `<`.

</details>

<details>
<summary><b>Câu 21:</b> Làm sao in cả mảng cho dễ đọc?</summary>

`Arrays.toString(a)`. Cần `import java.util.Arrays;`. In thẳng `a` thì ra thứ khó hiểu như `[I@1b6d3586`, đó là kiểu và mã của mảng chứ không phải nội dung.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao so sánh hai chuỗi phải dùng <code>equals</code>?</summary>

`==` hỏi có phải cùng một đối tượng không, `equals` mới so nội dung.

</details>

<details>
<summary><b>Câu 23:</b> <code>name.toUpperCase();</code> có làm <code>name</code> thành chữ hoa không?</summary>

Không. Chuỗi không thay đổi được, phải viết `name = name.toUpperCase();`.

</details>

<details>
<summary><b>Câu 24:</b> <code>"Hello".substring(1, 3)</code> ra gì?</summary>

`el`. Lấy từ vị trí 1 tới trước vị trí 3. Vị trí đếm từ 0: `H` là 0, `e` là 1, `l` là 2. Độ dài kết quả luôn là số sau trừ số trước.

</details>

### Hàm và lỗi

<details>
<summary><b>Câu 25:</b> <code>void</code> nghĩa là gì?</summary>

Hàm chỉ làm việc, không trả về giá trị nào. Hàm có ghi kiểu khác, ví dụ `int`, thì bắt buộc phải có `return` một giá trị đúng kiểu đó.

</details>

<details>
<summary><b>Câu 26:</b> In ra và trả về khác nhau thế nào?</summary>

In là hiện lên màn hình. Trả về là đưa giá trị cho nơi gọi để dùng tiếp.

</details>

<details>
<summary><b>Câu 27:</b> Đưa một biến <code>int</code> vào hàm rồi sửa trong hàm, biến bên ngoài có đổi không? Còn mảng?</summary>

Biến `int` không đổi vì hàm nhận bản sao. Nội dung mảng thì đổi, vì hàm nhận bản sao của địa chỉ, cùng trỏ tới một mảng.

</details>

<details>
<summary><b>Câu 28:</b> Có ba loại lỗi nào, loại nào khó tìm nhất?</summary>

Lỗi biên dịch, lỗi khi chạy, lỗi logic. Lỗi logic khó nhất vì không có thông báo nào.

</details>

<details>
<summary><b>Câu 29:</b> Có mười lỗi biên dịch cùng lúc thì nên làm gì?</summary>

Sửa lỗi đầu tiên rồi biên dịch lại, vì các lỗi sau thường do lỗi đầu gây ra.

</details>

<details>
<summary><b>Câu 30:</b> <code>try</code> và <code>catch</code> dùng để làm gì?</summary>

Làm thử một việc có thể lỗi. Nếu lỗi xảy ra thì chạy phần `catch` thay vì để chương trình sập.

</details>

---

|   | [Về đầu trang](#bài-1-nhập-môn-java-java-basics) | [Bài 2: Kiểu nguyên thủy và lớp bọc »](./02-primitive-and-wrapper.md) |
| :--- | :---: | ---: |
