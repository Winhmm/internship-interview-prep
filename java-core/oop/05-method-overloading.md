# Bài 5: Nạp chồng phương thức (Method Overloading)

> **Java Core · OOP · Bài 5/15**
>
> [Bài 4](./04-method-overriding.md) nói về ghi đè: lớp con viết lại phương thức của lớp cha. Bài này nói về thứ có tên gần giống nhưng bản chất khác hẳn: **nạp chồng**, tức là nhiều phương thức **cùng tên, khác tham số**. Khai báo thì rất dễ, cái khó là trả lời: *khi có nhiều bản cùng nhận được đối số, trình biên dịch chọn bản nào?* Bài này đi hết quy tắc chọn đó, kèm những cái bẫy có thật trong thư viện Java mà bạn sẽ gặp khi đi làm.

**Sau bài này bạn sẽ nắm được:**

- [x] Nạp chồng là gì, thế nào là hợp lệ, vì sao chỉ đổi kiểu trả về thì không được
- [x] Ba vòng chọn phương thức của trình biên dịch và thứ tự ưu tiên
- [x] Giải thích được lỗi `reference to ... is ambiguous` và cách sửa
- [x] Dùng varargs đúng cách
- [x] Hiểu vì sao nạp chồng chọn theo **kiểu khai báo** chứ không theo đối tượng thật
- [x] Tránh các bẫy của `List.remove`, `StringBuilder.append`, `BigDecimal`
- [x] Biết khi nào nên nạp chồng, khi nào nên đặt tên khác

**Bản đồ bài học:**

```mermaid
mindmap
  root((Overload))
    Khái niệm
      Cùng tên
      Khác tham số
      Chọn lúc biên dịch
    Khai báo
      Khác số lượng
      Khác kiểu
      Khác thứ tự
      Không tính kiểu trả về
    Chọn bản nào
      Vòng 1 nới kiểu
      Vòng 2 boxing
      Vòng 3 varargs
      Bản cụ thể nhất
      Lỗi ambiguous
    Bẫy
      null
      Kiểu khai báo
      List.remove
      char thành int
      Lambda
    Thiết kế
      Dồn về một bản
      Cùng ý nghĩa
      Đặt tên khác
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ một câu: **nạp chồng là chuyện của trình biên dịch**. Nó chỉ nhìn **kiểu khai báo** của đối số, không biết đối tượng thật là gì.
> 2. Phần trọng tâm là [mục 3](#3-trình-biên-dịch-chọn-bản-nào). Thuộc ba vòng chọn thì hầu hết câu đố đều giải được.
> 3. Khi dạy, viết sẵn 4 bản `print(long)`, `print(Integer)`, `print(Object)`, `print(int...)`, gọi `print(5)` và hỏi cả lớp. Sau đó xóa dần từng bản đang thắng để xem bản nào lên thay.
> 4. Trong IntelliJ, giữ `Ctrl` (macOS: `Cmd`) rồi bấm vào tên phương thức ở nơi gọi, IDE sẽ nhảy tới đúng bản được chọn. Đây là cách kiểm tra nhanh nhất.

> [!NOTE]
> **Kiến thức cần có trước:** [Class và Object](./01-class-and-object.md), kiểu nguyên thủy và lớp bọc (`int` và `Integer`). [Mục 7](#7-chọn-theo-kiểu-khai-báo-không-theo-đối-tượng-thật) cần thêm [Inheritance](./03-inheritance.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Khái niệm](#1-khái-niệm)
2. [Thế nào là nạp chồng hợp lệ?](#2-thế-nào-là-nạp-chồng-hợp-lệ)
3. [Trình biên dịch chọn bản nào?](#3-trình-biên-dịch-chọn-bản-nào)
4. [Chuyển kiểu khi gọi phương thức](#4-chuyển-kiểu-khi-gọi-phương-thức)
5. [Bản cụ thể nhất và lỗi ambiguous](#5-bản-cụ-thể-nhất-và-lỗi-ambiguous)
6. [Varargs](#6-varargs)
7. [Chọn theo kiểu khai báo, không theo đối tượng thật](#7-chọn-theo-kiểu-khai-báo-không-theo-đối-tượng-thật)
8. [Nạp chồng ở những nơi khác](#8-nạp-chồng-ở-những-nơi-khác)
9. [Bẫy có thật trong thư viện Java](#9-bẫy-có-thật-trong-thư-viện-java)
10. [Nạp chồng và lambda](#10-nạp-chồng-và-lambda)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Ví dụ tổng hợp: hóa đơn bán hàng](#12-ví-dụ-tổng-hợp-hóa-đơn-bán-hàng)
13. [Khi nào nên và không nên nạp chồng?](#13-khi-nào-nên-và-không-nên-nạp-chồng)
14. [Lỗi thường gặp](#14-lỗi-thường-gặp)
15. [Tóm tắt nhanh](#15-tóm-tắt-nhanh)
16. [Bài tập thực hành](#16-bài-tập-thực-hành)
17. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Ở quầy lễ tân khách sạn, bạn chỉ cần nói "cho tôi gửi đồ". Đưa **vali**, nhân viên cất vào kho. Đưa **áo khoác**, nhân viên treo lên móc. Đưa **chìa khóa**, nhân viên bỏ vào ngăn tủ.

Hãy tưởng tượng nếu phải nhớ ba câu khác nhau: "gửi vali", "gửi áo", "gửi chìa khóa". Phiền hơn hẳn mà chẳng được gì, vì nhân viên **nhìn món đồ là biết** phải làm sao.

Java cũng vậy: nhiều phương thức được phép **trùng tên**, và Java nhìn vào **thứ bạn đưa** để chọn đúng cái.

![Quầy gửi đồ chỉ có một tên gọi là gửi đồ, đưa vali, áo khoác hay chìa khóa thì được xử lý khác nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/05-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Nạp chồng (overload)** | Nhiều phương thức cùng tên, khác tham số | Một câu "gửi đồ", nhiều cách xử lý |
| **Tham số (parameter)** | Đầu vào ghi khi khai báo phương thức | Ô trống trên phiếu gửi đồ |
| **Đối số (argument)** | Giá trị thật truyền vào lúc gọi | Món đồ bạn đưa |
| **Kiểu nguyên thủy (primitive)** | Kiểu giá trị đơn giản: `int`, `double`, `char`... | Tiền lẻ |
| **Lớp bọc (wrapper)** | Phiên bản đối tượng của kiểu nguyên thủy: `Integer`, `Double` | Tiền lẻ bỏ trong phong bì |
| **Nới kiểu (widening)** | Tự đổi sang kiểu lớn hơn: `int` thành `long` | Rót nước từ ly nhỏ sang ly lớn |
| **Boxing** | Tự đổi `int` thành `Integer` | Bỏ tiền vào phong bì |
| **Varargs** | Nhận số lượng đầu vào tùy ý | Giỏ hàng, bỏ bao nhiêu món cũng được |
| **Mơ hồ (ambiguous)** | Java không biết chọn bản nào nên báo lỗi | Đưa một món mà hai nhân viên cùng nhận |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 3.1, 3.2, 8.1, 8.2 | Viết được phương thức nạp chồng, biết ba vòng chọn |
| **Lần hai** | 2.3, 4, 5, 6, 7, 9, 12 | Đọc hiểu lỗi `ambiguous`, tránh bẫy `List.remove` |
| **Khi ôn phỏng vấn** | 3.3, 8.3, 8.4, 10, 11, 13 | Câu đố và cách thiết kế |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#16-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Khái niệm

### 1.1. Nạp chồng là gì?

**Nạp chồng** (overload) là có nhiều phương thức **cùng tên** nhưng **khác danh sách tham số**, thường trong cùng một lớp. Bạn đã dùng nó từ bài Java đầu tiên: `System.out.println` nhận được số, chuỗi, ký tự, `boolean`, là vì có sẵn 10 phương thức cùng tên `println`.

> [!TIP]
> **Hình dung dễ nhớ:** ở quầy lễ tân, bạn chỉ cần nói "gửi đồ". Đưa vali thì nhân viên cất vào kho, đưa áo khoác thì treo lên móc, đưa chìa khóa thì bỏ vào ngăn tủ. Một tên gọi cho **một việc**, cách làm tùy **thứ bạn đưa**.

![Cùng tên add, trình biên dịch nhìn đối số để nối lời gọi tới đúng bản](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/05-idea.png)

```java
class Calculator {
    int add(int a, int b) {
        System.out.println("add(int, int)");
        return a + b;
    }

    int add(int a, int b, int c) {
        System.out.println("add(int, int, int)");
        return a + b + c;
    }

    double add(double a, double b) {
        System.out.println("add(double, double)");
        return a + b;
    }
}

public class Main {
    public static void main(String[] args) {
        Calculator c = new Calculator();
        System.out.println(c.add(2, 3));
        System.out.println(c.add(2, 3, 4));
        System.out.println(c.add(2.5, 3.5));
    }
}
```

**Kết quả:**

```text
add(int, int)
5
add(int, int, int)
9
add(double, double)
6.0
```

### 1.2. Vì sao cần nạp chồng?

Không có nạp chồng thì phải đặt tên kiểu `addTwoInts`, `addThreeInts`, `addTwoDoubles`. Người dùng phải nhớ nhiều tên cho cùng một việc. Nạp chồng giúp:

- **Dễ nhớ:** một việc, một tên.
- **Nhận nhiều kiểu đầu vào** cho cùng một việc: `println(int)`, `println(String)`.
- **Có giá trị mặc định:** Java không cho viết `connect(String host, int port = 3306)` như Python hay C++. Muốn có tham số tùy chọn thì viết thêm một bản ít tham số hơn, xem [mục 8.2](#82-thay-cho-tham-số-mặc-định).

### 1.3. Nạp chồng khác ghi đè

Bảng so sánh đầy đủ ở [bài 3, mục 5.5](./03-inheritance.md#55-ghi-đè-override-và-nạp-chồng-overload). Ở đây chỉ cần nhớ hai dòng:

| | Overload (nạp chồng) | Override (ghi đè) |
| :--- | :--- | :--- |
| Tham số | **Phải khác** | **Phải giống** |
| Ai chọn | **Trình biên dịch**, theo kiểu khai báo | **JVM**, theo đối tượng thật |

Vì được chốt lúc biên dịch, nạp chồng còn gọi là **đa hình lúc biên dịch** (compile-time polymorphism), còn ghi đè là **đa hình lúc chạy**. Cả hai được nói kỹ ở [bài 6](./06-polymorphism.md).

---

## 2. Thế nào là nạp chồng hợp lệ?

### 2.1. Ba cách làm khác danh sách tham số

| Cách | Ví dụ |
| :--- | :--- |
| Khác **số lượng** | `find(String name)` và `find(String name, int limit)` |
| Khác **kiểu** | `find(String name)` và `find(int id)` |
| Khác **thứ tự** kiểu | `find(String name, int limit)` và `find(int limit, String name)` |

Cách thứ ba hợp lệ nhưng **không nên dùng**: người đọc rất khó biết hai bản khác nhau ở đâu.

![Đổi số lượng hoặc kiểu tham số thì được, chỉ đổi tên tham số hoặc kiểu trả về thì lỗi biên dịch](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/05-valid.png)

### 2.2. Những thứ không tạo ra nạp chồng

Java phân biệt các phương thức bằng **chữ ký**: tên, cộng với kiểu và thứ tự tham số. Khác những thứ còn lại thì vẫn bị coi là **trùng**:

| Chỉ khác | Có phải nạp chồng? |
| :--- | :---: |
| Kiểu trả về | Không |
| Tên tham số | Không |
| Mức truy cập (`public`, `private`) | Không |
| `static`, `final` | Không |
| `throws` | Không |

```java
class Converter {
    int parse(String text) {
        return Integer.parseInt(text);
    }

    double parse(String text) {
        return Double.parseDouble(text);
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Converter().parse("5"));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:6: error: method parse(String) is already defined in class Converter
    double parse(String text) {
           ^
```

**Vì sao kiểu trả về không được tính?** Vì nơi gọi có quyền **bỏ qua** kết quả. Với dòng `converter.parse("5");` đứng một mình, trình biên dịch không có gì để biết bạn muốn bản nào. Cách đúng là đặt hai tên: `parseInt` và `parseDouble`, đúng như thư viện Java đã làm.

Khi danh sách tham số **đã khác** thì kiểu trả về được tùy ý. Ví dụ `Math.round(float)` trả về `int`, còn `Math.round(double)` trả về `long`.

### 2.3. Hai trường hợp trông khác mà vẫn trùng

**Generics.** `List<String>` và `List<Integer>` là hai kiểu khác nhau khi viết code, nhưng sau khi biên dịch, phần trong `<>` bị **xóa** (type erasure), cả hai đều thành `List`:

```java
import java.util.List;

public class Main {
    static void printAll(List<String> names) { }

    static void printAll(List<Integer> numbers) { }

    public static void main(String[] args) { }
}
```

**Lỗi biên dịch:**

```text
Main.java:6: error: name clash: printAll(List<Integer>) and printAll(List<String>) have the same erasure
    static void printAll(List<Integer> numbers) { }
                ^
```

**Mảng và varargs.** `int...` thực chất là `int[]`:

```java
public class Main {
    static void sum(int[] numbers) { }

    static void sum(int... numbers) { }

    public static void main(String[] args) { }
}
```

**Lỗi biên dịch:**

```text
Main.java:4: error: cannot declare both sum(int...) and sum(int[]) in Main
    static void sum(int... numbers) { }
                ^
```

**Cách sửa:** đặt tên khác nhau cho hai phương thức, ví dụ `printNames(List<String>)` và `printNumbers(List<Integer>)`. Với trường hợp thứ hai, chỉ cần giữ bản `int...`, vì nó nhận được cả một mảng có sẵn lẫn các số viết rời.

---

## 3. Trình biên dịch chọn bản nào?

### 3.1. Khi có nhiều bản cùng nhận được

Khi đối số khớp hoàn toàn với một bản thì không có gì để bàn. Câu chuyện bắt đầu khi **không có bản nào khớp hoàn toàn** nhưng nhiều bản **đều nhận được** nhờ chuyển kiểu:

```java
public class Main {
    static void print(long x) {
        System.out.println("long");
    }

    static void print(Integer x) {
        System.out.println("Integer");
    }

    static void print(Object x) {
        System.out.println("Object");
    }

    static void print(int... x) {
        System.out.println("int...");
    }

    public static void main(String[] args) {
        print(5);
    }
}
```

**Kết quả:**

```text
long
```

Số `5` kiểu `int` nhận được bởi cả bốn bản. Nhiều người đoán `Integer` vì "gần nhất", nhưng kết quả là `long`.

### 3.2. Ba vòng chọn

Trình biên dịch tìm theo **ba vòng**. Vòng nào có ít nhất một bản phù hợp thì **dừng ở vòng đó**, không xét vòng sau:

![Vòng 1 khớp hoặc nới kiểu, vòng 2 cho phép boxing, vòng 3 cho phép varargs](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/05-three-rounds.png)

| Vòng | Được phép | Ví dụ với `print(5)` |
| :---: | :--- | :--- |
| 1 | Khớp hoàn toàn, hoặc **nới kiểu** (`int` thành `long`, lớp con thành lớp cha) | `print(int)`, `print(long)`, `print(double)` |
| 2 | Thêm **boxing, unboxing** (`int` thành `Integer`, và ngược lại) | `print(Integer)`, `print(Object)` |
| 3 | Thêm **varargs** | `print(int...)` |

Nếu trong cùng một vòng có nhiều bản phù hợp thì chọn **bản cụ thể nhất** ([mục 5](#5-bản-cụ-thể-nhất-và-lỗi-ambiguous)). Áp dụng cho ví dụ trên, bỏ dần bản đang thắng:

| Các bản còn lại | `print(5)` chạy bản | Vòng |
| :--- | :--- | :---: |
| `long`, `Integer`, `Object`, `int...` | `long` | 1 |
| `Integer`, `Object`, `int...` | `Integer` | 2, `Integer` cụ thể hơn `Object` |
| `Object`, `int...` | `Object` | 2 |
| `int...` | `int...` | 3 |

> [!NOTE]
> **Vì sao lại có thứ tự này?** Vì tương thích ngược. Trước Java 5 chưa có boxing và varargs, chỉ có vòng 1. Khi thêm hai tính năng mới, Java đặt chúng ở vòng sau để những chương trình cũ vẫn gọi đúng phương thức như trước.

### 3.3. Chốt ngay trong bytecode

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Lựa chọn của trình biên dịch được ghi thẳng vào file `.class`:

```java
public class Main {
    static void print(long x) { }

    static void print(Object x) { }

    public static void main(String[] args) {
        print(5);
        print("hi");
    }
}
```

**Các lệnh gọi trong bytecode (đã lược bớt):**

```text
invokestatic  Method print:(J)V
invokestatic  Method print:(Ljava/lang/Object;)V
```

`(J)V` là mô tả của phương thức nhận `long` (Java ký hiệu `long` là `J`) và trả về `void`. Lúc chạy, JVM **không chọn lại** nữa. Hệ quả thực tế: thêm một bản nạp chồng mới vào thư viện thì code cũ **chưa biên dịch lại** vẫn gọi bản cũ.

---

## 4. Chuyển kiểu khi gọi phương thức

### 4.1. Nới kiểu nguyên thủy

![byte nới thành short, int, long, float, double, còn char nới thẳng thành int](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/05-widening.png)

Kiểu nhỏ tự chuyển sang kiểu lớn hơn theo chiều mũi tên. Khi không có bản khớp hoàn toàn, trình biên dịch chọn bản **gần nhất** trên đường đi:

```java
public class Main {
    static void show(int x) {
        System.out.println("int: " + x);
    }

    static void show(double x) {
        System.out.println("double: " + x);
    }

    public static void main(String[] args) {
        byte b = 10;
        show(b);
        show('A');
        show(100L);
        show(1.5f);
        show(7 / 2);
        show(7 / 2.0);
    }
}
```

**Kết quả:**

```text
int: 10
int: 65
double: 100.0
double: 1.5
int: 3
double: 3.5
```

- `byte` không có bản riêng, bản gần nhất là `int`.
- `'A'` thành `int`, giá trị 65 là mã của ký tự đó.
- `long` không lùi về `int` được (có thể mất dữ liệu), nên đi tiếp tới `double`.
- `7 / 2` là chia hai số `int`, kết quả `int` là 3. `7 / 2.0` có một số `double` nên cả biểu thức là `double`.

> [!WARNING]
> Nới từ `int` hoặc `long` sang `float` được phép tự động nhưng **có thể mất độ chính xác**. Gọi `show(float x)` với `123456789` thì `x` nhận giá trị `123456792`. Tính tiền thì đừng để rơi vào bản `float` hay `double`.

### 4.2. Không thu hẹp kiểu tự động

`5` viết trong code có kiểu là `int`, dù giá trị vừa với `byte`. Khi gọi phương thức, Java không tự thu hẹp:

```java
public class Main {
    static void save(byte value) { }

    public static void main(String[] args) {
        byte b = 5;       // gán thì được, vì 5 là hằng số vừa với byte
        save(b);
        save(5);          // gọi phương thức thì không
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: incompatible types: possible lossy conversion from int to byte
        save(5);          // gọi phương thức thì không
             ^
Note: Some messages have been simplified; recompile with -Xdiags:verbose to get full output
```

Viết `save((byte) 5)` là được.

### 4.3. Boxing: được một bước, không được hai

`int` boxing thành `Integer`, rồi `Integer` được coi là lớp cha của nó như `Number`, `Object`. Nhưng `int` **không** thành `Long` được:

| Từ `int` tới | Được không? | Đường đi |
| :--- | :---: | :--- |
| `long` | Có | Nới kiểu |
| `Integer` | Có | Boxing |
| `Number`, `Object` | Có | Boxing thành `Integer`, rồi coi như lớp cha |
| `Long` | **Không** | Phải nới thành `long` rồi mới boxing, Java không cho phép |

```java
public class Main {
    static void find(Long id) {
        System.out.println("Find " + id);
    }

    public static void main(String[] args) {
        find(5L);
        find(5);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:8: error: incompatible types: int cannot be converted to Long
        find(5);
             ^
Note: Some messages have been simplified; recompile with -Xdiags:verbose to get full output
```

Bạn sẽ gặp lỗi này thường xuyên khi làm Spring Data JPA với khóa chính kiểu `Long`: `repository.findById(5)` báo lỗi, phải viết `findById(5L)`.

---

## 5. Bản cụ thể nhất và lỗi ambiguous

### 5.1. Quy tắc

Trong cùng một vòng có nhiều bản phù hợp, trình biên dịch chọn bản **cụ thể nhất**. Bản A cụ thể hơn bản B nếu **mọi đối số A nhận được thì B cũng nhận được**. Ví dụ `String` cụ thể hơn `Object`, `int` cụ thể hơn `long`.

Nếu không bản nào cụ thể hơn bản nào, trình biên dịch báo lỗi `ambiguous` (mơ hồ), chứ không chọn bừa.

### 5.2. Truyền null

`null` hợp với mọi kiểu tham chiếu, nên là câu đố kinh điển:

![String nằm dưới Object nên cụ thể hơn, còn String và Integer ngang hàng nên trình biên dịch không chọn được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/05-specific.png)

```java
public class Main {
    static void print(Object x) {
        System.out.println("Object");
    }

    static void print(String x) {
        System.out.println("String");
    }

    public static void main(String[] args) {
        print(null);
        print((Object) null);
    }
}
```

**Kết quả:**

```text
String
Object
```

`String` là lớp con của `Object` nên cụ thể hơn. Thêm một bản `Integer`, vốn **ngang hàng** với `String`, thì không so được nữa:

```java
public class Main {
    static void print(Object x) { }

    static void print(String x) { }

    static void print(Integer x) { }

    public static void main(String[] args) {
        print(null);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:9: error: reference to print is ambiguous
        print(null);
        ^
  both method print(String) in Main and method print(Integer) in Main match
```

**Cách sửa:** nói rõ kiểu bằng ép kiểu, `print((String) null)`. Thông báo `reference to print is ambiguous` nghĩa là "lời gọi này mập mờ, tôi không biết chọn bản nào".

### 5.3. Nhiều tham số, mỗi bản hơn một chỗ

```java
public class Main {
    static void move(int x, long y) { }

    static void move(long x, int y) { }

    public static void main(String[] args) {
        move(1, 2);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: reference to move is ambiguous
        move(1, 2);
        ^
  both method move(int,long) in Main and method move(long,int) in Main match
```

Bản đầu cụ thể hơn ở tham số thứ nhất, bản sau cụ thể hơn ở tham số thứ hai. Không bản nào hơn hẳn, nên báo lỗi.

**Cách sửa lỗi ambiguous:**

- Ép kiểu ở nơi gọi để nói rõ: `print((String) null)`, `move(1, 2L)`.
- Thêm một bản khớp hoàn toàn: `move(int x, int y)`.
- Tốt nhất là **thiết kế lại**: đặt tên khác nhau. Nơi gọi phải ép kiểu mới chạy được là dấu hiệu các bản quá giống nhau.

> [!NOTE]
> Hai bản dễ gây mơ hồ vẫn **khai báo được**, chỉ báo lỗi khi có lời gọi mơ hồ. Vì vậy lỗi có thể xuất hiện ở code của người dùng thư viện, không phải ở code của người viết.

---

## 6. Varargs

### 6.1. Cách dùng

**Varargs** (variable arguments) cho phép truyền **số lượng đối số tùy ý**. Viết ba dấu chấm sau kiểu:

```java
public class Main {
    static int sum(int... numbers) {
        System.out.print(numbers.length + " numbers, sum = ");
        int total = 0;
        for (int n : numbers) {
            total += n;
        }
        return total;
    }

    public static void main(String[] args) {
        System.out.println(sum());
        System.out.println(sum(5));
        System.out.println(sum(1, 2, 3));
        System.out.println(sum(new int[]{4, 5}));
    }
}
```

**Kết quả:**

```text
0 numbers, sum = 0
1 numbers, sum = 5
3 numbers, sum = 6
2 numbers, sum = 9
```

Bên trong phương thức, `numbers` là một mảng `int[]` bình thường. Trình biên dịch tự gói các đối số thành mảng. Không truyền gì thì là mảng **rỗng**, không phải `null`.

![Các đối số được gói vào mảng numbers, không truyền gì thì là mảng rỗng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/05-varargs.png)

**Quy tắc:** mỗi phương thức chỉ có **một** varargs, và phải là tham số **cuối cùng**. `log(String message, Object... args)` thì được, `log(Object... args, String message)` thì không.

### 6.2. Varargs luôn được xét sau cùng

```java
public class Main {
    static void log(String message) {
        System.out.println("one");
    }

    static void log(String message, Object arg) {
        System.out.println("two");
    }

    static void log(String message, Object... args) {
        System.out.println("varargs");
    }

    public static void main(String[] args) {
        log("start");
        log("user {}", "An");
        log("user {} age {}", "An", 20);
    }
}
```

**Kết quả:**

```text
one
two
varargs
```

Thư viện ghi log SLF4J khai báo đúng kiểu này. Các bản một và hai tham số có sẵn để khỏi phải tạo mảng trong những trường hợp hay gặp nhất.

### 6.3. Đừng nạp chồng hai bản varargs

```java
public class Main {
    static void join(String first, String... rest) { }

    static void join(String... all) { }

    public static void main(String[] args) {
        join("a", "b");
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: reference to join is ambiguous
        join("a", "b");
        ^
  both method join(String,String...) in Main and method join(String...) in Main match
```

Muốn bắt buộc có **ít nhất một** đối số thì chỉ giữ bản `join(String first, String... rest)`.

### 6.4. Mảng truyền vào Object...

```java
public class Main {
    static void count(Object... items) {
        System.out.println(items.length);
    }

    public static void main(String[] args) {
        String[] names = {"An", "Binh", "Chi"};
        int[] scores = {7, 8, 9};
        count(names);
        count((Object) names);
        count(scores);
    }
}
```

**Kết quả:**

```text
3
1
1
```

- `String[]` cũng là một `Object[]`, nên được dùng **làm chính mảng** `items`, có 3 phần tử.
- Ép sang `Object` thì cả mảng chỉ là **một** đối số.
- `int[]` không phải `Object[]` (vì `int` không phải `Object`), nên cũng là **một** đối số. Đây là lý do `Arrays.asList(new int[]{7, 8, 9})` cho ra danh sách chỉ có **một** phần tử.

---

## 7. Chọn theo kiểu khai báo, không theo đối tượng thật

### 7.1. Cái bẫy lớn nhất

Phương thức `describe` có ba bản cho ba loại tập hợp. Đoán xem vòng lặp in ra gì:

```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    static String describe(Set<?> s) {
        return "Set";
    }

    static String describe(List<?> l) {
        return "List";
    }

    static String describe(Collection<?> c) {
        return "Unknown collection";
    }

    public static void main(String[] args) {
        List<Collection<?>> all = List.of(new HashSet<String>(), new ArrayList<String>());
        for (Collection<?> c : all) {
            System.out.println(describe(c));
        }
        System.out.println(describe(new ArrayList<String>()));
    }
}
```

**Kết quả:**

```text
Unknown collection
Unknown collection
List
```

![Trình biên dịch chỉ thấy kiểu Collection của biến c nên cả hai lần lặp đều gọi bản Collection](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/05-declared-type.png)

Trong vòng lặp, biến `c` có kiểu khai báo là `Collection<?>`. Trình biên dịch chốt `describe(Collection)` **một lần duy nhất**, dùng cho mọi lần lặp. Đối tượng thật là `HashSet` hay `ArrayList` thì cũng không thay đổi gì. Dòng cuối gọi trực tiếp với `ArrayList` nên mới chọn được bản `List`.

### 7.2. Muốn chọn theo đối tượng thật thì làm sao?

**Cách 1: ghi đè.** Nếu các lớp là của bạn, đưa hành vi vào trong lớp. Đây là cách nên nghĩ tới đầu tiên:

```java
import java.util.List;

abstract class Shape {
    abstract String describe();
}

class Circle extends Shape {
    @Override
    String describe() {
        return "Circle";
    }
}

class Square extends Shape {
    @Override
    String describe() {
        return "Square";
    }
}

public class Main {
    public static void main(String[] args) {
        for (Shape s : List.of(new Circle(), new Square())) {
            System.out.println(s.describe());
        }
    }
}
```

**Kết quả:**

```text
Circle
Square
```

**Cách 2: một phương thức, kiểm tra kiểu bên trong.** Dùng khi không sửa được các lớp đó, như `List` và `Set` của Java:

```java
import java.util.Collection;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    static String describe(Collection<?> c) {
        return switch (c) {
            case Set<?> s -> "Set";
            case List<?> l -> "List";
            default -> "Unknown collection";
        };
    }

    public static void main(String[] args) {
        Collection<?> c = new HashSet<String>();
        System.out.println(describe(c));
    }
}
```

**Kết quả:**

```text
Set
```

Cú pháp `switch` theo kiểu cần Java 21. Bản cũ hơn thì dùng `if` với `instanceof`.

### 7.3. Overload và override cùng lúc

Khi một lời gọi dính cả hai, trình tự luôn là: trình biên dịch **chốt chữ ký** trước, JVM **chọn bản** của chữ ký đó sau. Ví dụ `Animal a = new Dog(); a.eat("bone");` đã được mổ xẻ ở [bài 4, mục 9.1](./04-method-overriding.md#91-nạp-chồng-overload). Điều này cũng giải thích lỗi `equals(Point)` ở [bài 4, mục 3.2](./04-method-overriding.md#32-lỗi-âm-thầm-khi-thiếu-override): tưởng là ghi đè nhưng thực ra là nạp chồng.

---

## 8. Nạp chồng ở những nơi khác

### 8.1. Constructor

Constructor cũng nạp chồng được, và đây là nơi bạn dùng nó nhiều nhất. Các constructor gọi nhau bằng `this(...)`, xem [bài 1, mục 5.3](./01-class-and-object.md#53-nạp-chồng-constructor-và-this).

![new Temperature(100) không rõ độ C hay độ F, còn ofCelsius và ofFahrenheit thì tên nói rõ đơn vị](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/05-static-factory.png)

Hạn chế của constructor là **tên bị cố định** theo tên lớp, nên có lúc không nạp chồng nổi. Muốn tạo nhiệt độ từ độ C hoặc từ độ F, cả hai đều là một số `double`, trùng chữ ký. Cách giải là **static factory method**, đặt được tên rõ ràng:

```java
class Temperature {
    private final double celsius;

    private Temperature(double celsius) {
        this.celsius = celsius;
    }

    static Temperature ofCelsius(double value) {
        return new Temperature(value);
    }

    static Temperature ofFahrenheit(double value) {
        return new Temperature((value - 32) * 5 / 9);
    }

    double getCelsius() {
        return celsius;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Temperature.ofCelsius(37).getCelsius());
        System.out.println(Temperature.ofFahrenheit(212).getCelsius());
    }
}
```

**Kết quả:**

```text
37.0
100.0
```

### 8.2. Thay cho tham số mặc định

Viết một bản đầy đủ tham số, các bản còn lại **gọi về bản đó** với giá trị mặc định:

```java
class Database {
    static void connect(String host) {
        connect(host, 3306);
    }

    static void connect(String host, int port) {
        connect(host, port, 30);
    }

    static void connect(String host, int port, int timeoutSeconds) {
        System.out.println(host + ":" + port + ", timeout " + timeoutSeconds + "s");
    }
}

public class Main {
    public static void main(String[] args) {
        Database.connect("localhost");
        Database.connect("localhost", 3307);
        Database.connect("db.example.com", 3306, 5);
    }
}
```

**Kết quả:**

```text
localhost:3306, timeout 30s
localhost:3307, timeout 30s
db.example.com:3306, timeout 5s
```

Toàn bộ xử lý nằm ở **một** chỗ. Sửa lỗi hay thêm tính năng chỉ cần sửa bản đầy đủ nhất.

### 8.3. static, private và main

*Phần nâng cao, lần đầu học có thể bỏ qua.*

- Phương thức `static`, `private`, `final` đều **nạp chồng được**, khác với ghi đè.
- Một bản `static` và một bản không `static` cũng nạp chồng được với nhau, miễn là khác tham số.
- `main` cũng nạp chồng được. JVM chỉ khởi động từ `main(String[] args)`, các bản khác phải tự gọi:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Started by JVM");
        main(5);
    }

    public static void main(int times) {
        System.out.println("Called with " + times);
    }
}
```

**Kết quả:**

```text
Started by JVM
Called with 5
```

**Đọc kết quả:** Java chỉ tự gọi `main(String[] args)`. Bản `main(int times)` là một phương thức bình thường trùng tên, chạy được vì ta gọi `main(5)`. Trong dự án thật thì đừng đặt trùng như vậy, người đọc sẽ bối rối. Đây chủ yếu là câu đố khi phỏng vấn.

### 8.4. Nạp chồng giữa lớp cha và lớp con

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Lớp con thừa hưởng phương thức của cha, nên thêm một bản khác tham số ở lớp con cũng là nạp chồng. Có một điểm dễ nhầm: trình biên dịch xét **chung** các bản của cả cha lẫn con, không ưu tiên lớp con:

```java
class Printer {
    void print(int x) {
        System.out.println("Printer int");
    }
}

class ColorPrinter extends Printer {
    void print(double x) {
        System.out.println("ColorPrinter double");
    }
}

public class Main {
    public static void main(String[] args) {
        new ColorPrinter().print(5);
        new ColorPrinter().print(5.0);
    }
}
```

**Kết quả:**

```text
Printer int
ColorPrinter double
```

`print(5)` chạy bản ở lớp cha, vì `int` khớp hoàn toàn. (Ở C++ thì ngược lại, phương thức của lớp con che hết các bản cùng tên của lớp cha.)

---

## 9. Bẫy có thật trong thư viện Java

### 9.1. List.remove: xóa theo vị trí hay theo giá trị?

`List<Integer>` có hai bản: `remove(int index)` xóa theo **vị trí**, `remove(Object o)` xóa theo **giá trị**.

![remove(1) xóa phần tử ở vị trí 1, remove(Integer.valueOf(1)) xóa phần tử có giá trị 1](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/05-list-remove.png)

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> numbers = new ArrayList<>(List.of(10, 20, 30, 1));
        numbers.remove(1);
        System.out.println(numbers);

        numbers.remove(Integer.valueOf(1));
        System.out.println(numbers);
    }
}
```

**Kết quả:**

```text
[10, 30, 1]
[10, 30]
```

`remove(1)` với `1` kiểu `int` khớp hoàn toàn `remove(int)` ở vòng 1, nên xóa phần tử **ở vị trí 1** là số 20. Muốn xóa giá trị 1 thì phải truyền một đối tượng `Integer`. `Set<Integer>` không có bản theo vị trí nên không bị vấn đề này.

### 9.2. char biến thành số

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder();
        char c = 'a';
        sb.append(c);
        sb.append(c + 1);
        sb.append((char) (c + 1));
        System.out.println(sb);

        System.out.println('a' + 'b');
        System.out.println("" + 'a' + 'b');
    }
}
```

**Kết quả:**

```text
a98b
195
ab
```

`c + 1` có kiểu `int` (phép tính trên `char` luôn cho ra `int`), nên `append(int)` được chọn và nối vào chuỗi số `98`. Muốn ra chữ `b` thì phải ép về `char`. Tương tự, `'a' + 'b'` là phép cộng hai số, 97 + 98.

### 9.3. new BigDecimal(double) và new BigDecimal(String)

```java
import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        System.out.println(new BigDecimal("0.1"));
        System.out.println(new BigDecimal(0.1));
        System.out.println(BigDecimal.valueOf(0.1));
    }
}
```

**Kết quả:**

```text
0.1
0.1000000000000000055511151231257827021181583404541015625
0.1
```

Hai constructor nạp chồng, chỉ khác nhau cặp dấu nháy, mà kết quả khác hẳn. Số `0.1` kiểu `double` vốn không chính xác tuyệt đối, và `BigDecimal(double)` giữ nguyên sai số đó. Tính tiền thì luôn dùng bản **`String`**.

### 9.4. char[] không giống các mảng khác

```java
public class Main {
    public static void main(String[] args) {
        char[] letters = {'J', 'a', 'v', 'a'};
        System.out.println(letters);
        System.out.println(String.valueOf(letters));

        try {
            System.out.println(String.valueOf(null));
        } catch (NullPointerException e) {
            System.out.println("NullPointerException");
        }
        System.out.println(String.valueOf((Object) null));
    }
}
```

**Kết quả:**

```text
Java
Java
NullPointerException
null
```

- `println` có bản riêng cho `char[]` nên in ra được chữ. Mảng `int[]` thì rơi vào `println(Object)`, in ra dạng `[I@...`.
- `String.valueOf(null)` chọn `valueOf(char[])` vì `char[]` cụ thể hơn `Object`, rồi lỗi khi đọc mảng `null`. Ép sang `Object` thì mới ra chữ `null`.

---

## 10. Nạp chồng và lambda

*Phần nâng cao, lần đầu học có thể bỏ qua.*

> [!NOTE]
> Mục này là phần nâng cao, có thể đọc lướt nếu bạn chưa học lambda.

Lambda không có kiểu cố định, kiểu của nó do **nơi nhận** quyết định. Nếu nơi nhận lại có nhiều bản thì dễ mơ hồ:

```java
import java.util.function.Consumer;
import java.util.function.Function;

public class Main {
    static void handle(Consumer<String> c) { }

    static void handle(Function<String, Integer> f) { }

    public static void main(String[] args) {
        handle(s -> s.length());
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:10: error: reference to handle is ambiguous
        handle(s -> s.length());
        ^
  both method handle(Consumer<String>) in Main and method handle(Function<String,Integer>) in Main match
```

`s -> s.length()` vừa có thể là "lấy độ dài rồi bỏ đi" (`Consumer`), vừa có thể là "trả về độ dài" (`Function`). Ghi rõ kiểu của tham số, `(String s) -> s.length()`, thì biên dịch được và chọn bản `Function` (bản có trả về giá trị). Muốn bản `Consumer` thì phải ép kiểu. Nhưng nếu bạn là người viết API, hãy đặt **hai tên khác nhau**, như thư viện Java làm với `thenAccept` và `thenApply` của `CompletableFuture`.

---

## 11. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Hãy tự ghi ra giấy trước khi mở đáp án.

### 11.1. short, byte và char

```java
public class Main {
    static void f(short x) {
        System.out.println("short");
    }

    static void f(long x) {
        System.out.println("long");
    }

    public static void main(String[] args) {
        byte b = 1;
        f(b);
        f('a');
        f(1);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
short
long
long
```

`byte` nới được thành `short`, gần hơn `long`. `char` **không** nới được thành `short`, dù cùng 2 byte, vì `char` không có số âm còn `short` thì có. Nó đi thẳng tới `int`, không có bản `int` nên lên `long`. `1` là `int` nên cũng lên `long`.

</details>

### 11.2. Toán tử ba ngôi

```java
public class Main {
    static void f(int x) {
        System.out.println("int " + x);
    }

    static void f(double x) {
        System.out.println("double " + x);
    }

    public static void main(String[] args) {
        f(true ? 1 : 2.0);
        f(true ? 1 : 2);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
double 1.0
int 1
```

Biểu thức `? :` chỉ có **một** kiểu cho cả hai nhánh. Một bên `int`, một bên `double` thì cả biểu thức là `double`, nên `1` thành `1.0` và bản `double` được chọn, dù điều kiện là `true`.

</details>

### 11.3. Boxing hay varargs?

```java
public class Main {
    static void test(Object x) {
        System.out.println("Object");
    }

    static void test(int... x) {
        System.out.println("varargs " + x.length);
    }

    public static void main(String[] args) {
        test(5);
        test(5, 6);
        test();
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
Object
varargs 2
varargs 0
```

`test(5)`: vòng 1 không có bản nào, vòng 2 boxing thành `Integer` rồi khớp `Object`, dừng ở đó. `test(5, 6)`: chỉ có varargs nhận được hai đối số. `test()`: varargs nhận mảng rỗng.

</details>

### 11.4. Kiểu khai báo và đối tượng thật

```java
class Animal { }

class Dog extends Animal { }

public class Main {
    static void greet(Animal a) {
        System.out.println("Hello animal");
    }

    static void greet(Dog d) {
        System.out.println("Hello dog");
    }

    public static void main(String[] args) {
        Animal a = new Dog();
        greet(a);
        greet((Dog) a);
        var d = new Dog();
        greet(d);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
Hello animal
Hello dog
Hello dog
```

Dòng 1: `a` khai báo kiểu `Animal` nên chọn `greet(Animal)`. Dòng 2: ép kiểu thành `Dog` là đổi **kiểu khai báo** của biểu thức, nên chọn `greet(Dog)`. Dòng 3: `var` lấy kiểu của vế phải là `Dog`, nên cũng chọn `greet(Dog)`.

</details>

### 11.5. Overload gặp override

```java
class Parent {
    void test(long x) {
        System.out.println("Parent long");
    }
}

class Child extends Parent {
    @Override
    void test(long x) {
        System.out.println("Child long");
    }

    void test(int x) {
        System.out.println("Child int");
    }
}

public class Main {
    public static void main(String[] args) {
        Parent p = new Child();
        p.test(5);
        p.test(5L);

        Child c = new Child();
        c.test(5);
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```text
Child long
Child long
Child int
```

Cả hai dòng đều gọi qua biến kiểu `Parent`, mà `Parent` chỉ có `test(long)`, nên chữ ký được chốt là `test(long)`. Lúc chạy, JVM chọn bản `test(long)` của `Child`. Bản `test(int)` không bao giờ được xét, dù `5` khớp hoàn toàn với nó. Dòng cuối gọi qua kiểu `Child` nên mới thấy `test(int)`.

</details>

---

## 12. Ví dụ tổng hợp: hóa đơn bán hàng

**Yêu cầu:** lớp `Receipt` cho phép thêm hàng theo nhiều cách, tùy người dùng có gì trong tay:

- Có sẵn đối tượng `Product`, kèm số lượng hoặc không (mặc định 1).
- Chỉ có tên và giá, kèm số lượng hoặc không.
- Thêm nhiều sản phẩm một lúc.
- In hóa đơn đầy đủ hoặc chỉ in vài dòng đầu.

Việc kiểm tra dữ liệu chỉ được viết **một lần**.

```mermaid
classDiagram
    class Receipt {
        -List~Line~ lines
        +add(Product product) Receipt
        +add(Product product, int quantity) Receipt
        +add(String name, long price) Receipt
        +add(String name, long price, int quantity) Receipt
        +addAll(Product... products) Receipt
        +print() void
        +print(int maxLines) void
        +total() long
    }
    class Product {
        <<record>>
        String name
        long price
    }
    class Line {
        <<record>>
        Product product
        int quantity
        amount() long
    }
    Receipt --> Line
    Line --> Product
```

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

record Product(String name, long price) {
    Product {
        Objects.requireNonNull(name, "name");
        if (price < 0) {
            throw new IllegalArgumentException("Price must not be negative");
        }
    }
}

record Line(Product product, int quantity) {
    long amount() {
        return product.price() * quantity;
    }
}

class Receipt {
    private static final int DEFAULT_QUANTITY = 1;
    private final List<Line> lines = new ArrayList<>();

    // Bản đầy đủ: mọi bản khác đều đi qua đây
    Receipt add(Product product, int quantity) {
        Objects.requireNonNull(product, "product");
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive");
        }
        lines.add(new Line(product, quantity));
        return this;
    }

    Receipt add(Product product) {
        return add(product, DEFAULT_QUANTITY);
    }

    Receipt add(String name, long price) {
        return add(new Product(name, price));
    }

    Receipt add(String name, long price, int quantity) {
        return add(new Product(name, price), quantity);
    }

    // Đặt tên khác cho varargs để không lẫn với các bản add
    Receipt addAll(Product... products) {
        for (Product p : products) {
            add(p);
        }
        return this;
    }

    long total() {
        long sum = 0;
        for (Line line : lines) {
            sum += line.amount();
        }
        return sum;
    }

    void print() {
        print(lines.size());
    }

    void print(int maxLines) {
        int shown = Math.min(maxLines, lines.size());
        for (Line line : lines.subList(0, shown)) {
            System.out.println(line.product().name() + " x" + line.quantity() + " = " + line.amount());
        }
        if (shown < lines.size()) {
            System.out.println("... and " + (lines.size() - shown) + " more");
        }
        System.out.println("Total: " + total());
    }
}

public class Main {
    public static void main(String[] args) {
        Product coffee = new Product("Coffee", 30000);
        Product cake = new Product("Cake", 45000);

        Receipt receipt = new Receipt()
                .add(coffee)
                .add(cake, 2)
                .add("Water", 10000)
                .add("Candy", 2000, 5)
                .addAll(coffee, cake);

        receipt.print();
        System.out.println("--- short ---");
        receipt.print(2);

        try {
            receipt.add("Tea", 20000, 0);
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Coffee x1 = 30000
Cake x2 = 90000
Water x1 = 10000
Candy x5 = 10000
Coffee x1 = 30000
Cake x1 = 45000
Total: 215000
--- short ---
Coffee x1 = 30000
Cake x2 = 90000
... and 4 more
Total: 215000
Error: Quantity must be positive
```

![Các bản add ít tham số đều gọi về bản add(Product, int), nơi duy nhất kiểm tra dữ liệu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/05-delegate.png)

**Các kỹ thuật được dùng:**

| Kỹ thuật | Ở đâu | Mục |
| :--- | :--- | :---: |
| Khác số lượng tham số, thay cho giá trị mặc định | `add(product)`, `print()` | 8.2 |
| Khác kiểu tham số | `add(Product, int)` và `add(String, long)` | 2.1 |
| Dồn về một bản duy nhất | Mọi bản đều tới `add(Product, int)` | 8.2 |
| Varargs, đặt tên riêng để tránh nhầm | `addAll(Product...)` | 6 |
| Nới kiểu `int` thành `long` | `add("Water", 10000)`, số `10000` là `int` | 4.1 |

- Lỗi số lượng bằng 0 được phát hiện dù gọi qua bản `add(String, long, int)`, vì bản đó cũng đi qua `add(Product, int)`.
- `add("Water", 10000)` không bị lẫn với `add(Product, int)`, vì `String` và `Product` không liên quan gì nhau.

---

## 13. Khi nào nên và không nên nạp chồng?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Nên nạp chồng khi:**

- Các bản làm **cùng một việc**, chỉ khác dạng đầu vào.
- Cần tham số tùy chọn, số lượng ít (hai, ba bản).
- Các bản khác nhau ở **số lượng** tham số, hoặc kiểu **không liên quan** gì nhau, nhìn là biết bản nào chạy.

**Không nên khi:**

| Tình huống | Nên làm |
| :--- | :--- |
| Các bản làm việc **khác nhau** | Đặt tên khác. `List.remove` là bài học: xóa theo vị trí và xóa theo giá trị là hai việc |
| Cùng số lượng tham số, kiểu là cha con hoặc chuyển qua lại được | Đặt tên khác: `writeInt`, `writeLong` như `ObjectOutputStream` |
| Hai bản chỉ khác thứ tự tham số | Giữ một bản |
| Cần chọn theo loại đối tượng lúc chạy | Dùng [ghi đè](./04-method-overriding.md) |
| Quá nhiều tham số tùy chọn, 5 tới 10 bản | Dùng **Builder** |

> [!IMPORTANT]
> Quy tắc dễ nhớ: nếu người đọc phải **dừng lại suy nghĩ** xem bản nào sẽ chạy, thì không nên nạp chồng. Trình biên dịch hiểu được chưa đủ, đồng nghiệp cũng phải hiểu ngay.

---

## 14. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Chỉ đổi kiểu trả về | Lỗi `already defined`. Đổi tham số hoặc đặt tên khác |
| 2 | Nạp chồng `List<String>` và `List<Integer>` | Lỗi `same erasure`. Đặt tên khác |
| 3 | Tưởng `int` sẽ chọn `Integer` trước `long` | Chọn `long`. Nới kiểu luôn trước boxing |
| 4 | Truyền `5` cho tham số `Long` | Lỗi biên dịch. Viết `5L` |
| 5 | Truyền `null` khi có nhiều bản ngang hàng | Lỗi `ambiguous`. Ép kiểu hoặc thiết kế lại |
| 6 | Tưởng nạp chồng chọn theo đối tượng thật | Chọn theo kiểu khai báo. Dùng ghi đè |
| 7 | `numbers.remove(1)` để xóa giá trị 1 | Xóa vị trí 1. Dùng `remove(Integer.valueOf(1))` |
| 8 | `sb.append(c + 1)` với `c` là `char` | Nối số vào chuỗi. Ép về `(char)` |
| 9 | `new BigDecimal(0.1)` | Có sai số. Dùng `new BigDecimal("0.1")` |
| 10 | Viết `equals(Student s)` tưởng là ghi đè | Là nạp chồng. Dùng `equals(Object o)` với `@Override` |
| 11 | Hai bản varargs cùng tên | Dễ `ambiguous`. Chỉ giữ một |
| 12 | Chép lại code xử lý trong từng bản | Sửa một chỗ quên chỗ khác. Dồn về một bản |
| 13 | Truyền `int[]` cho `Object...` | Thành một phần tử. Dùng `Integer[]` hoặc tham số `int...` |

---

## 15. Tóm tắt nhanh

> [!NOTE]
> - Nạp chồng là nhiều phương thức **cùng tên, khác danh sách tham số** (số lượng, kiểu, thứ tự). Chỉ khác **kiểu trả về** thì không được.
> - **Trình biên dịch** chọn bản, theo **kiểu khai báo** của đối số, và ghi luôn vào bytecode. JVM không chọn lại.
> - Ba vòng: **khớp hoặc nới kiểu**, rồi **boxing**, cuối cùng là **varargs**. Vòng nào có bản phù hợp thì dừng.
> - Trong cùng một vòng thì chọn bản **cụ thể nhất**. Không có bản nào hơn hẳn thì lỗi `ambiguous`.
> - `int` thành `long`, `Integer`, `Object` được, thành `Long` thì **không**. `char` nới thành `int`, không thành `short`.
> - `int...` thực chất là `int[]`, luôn được xét cuối cùng.
> - Constructor, `static`, `private`, `main` đều nạp chồng được.
> - Bẫy cần nhớ: `List.remove(1)`, `append(c + 1)`, `new BigDecimal(0.1)`, `String.valueOf(null)`.
> - Thiết kế: các bản phải **cùng ý nghĩa**, và **dồn về một bản** đầy đủ nhất. Nếu người đọc phải đoán thì đặt tên khác.

---

## 16. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 16.1. Dễ: Chọn đúng bản nào?

Với mỗi lời gọi, viết ra bản được chọn trước khi mở lời giải.

```java
public class Main {
    static void show(int x)    { System.out.println("int"); }
    static void show(long x)   { System.out.println("long"); }
    static void show(double x) { System.out.println("double"); }
    static void show(Object x) { System.out.println("Object"); }

    public static void main(String[] args) {
        byte b = 1;
        show(b);
        show(5L);
        show(3.0f);
        show('A');
        show("A");
        show(Integer.valueOf(5));
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Không có bản khớp hẳn thì Java thử **nới rộng** kiểu số trước (`byte` lên `int`, `float` lên `double`, `char` lên `int`). Chỉ khi không nới được mới tính tới chuyện đóng hộp hay mở hộp. Với dòng cuối, `Integer` **là một** `Object`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
int
long
double
int
Object
Object
```

Hai dòng dễ sai: `'A'` chọn `int`, vì `char` nới được lên `int`. Còn `Integer` chọn `Object`, vì đi lên lớp cha là nới rộng (vòng 1), còn mở hộp thành `int` thuộc vòng 2 ([mục 3](#3-trình-biên-dịch-chọn-bản-nào)).

</details>

### 16.2. Vừa: Hàm join nhiều cách gọi

Viết các bản nạp chồng của `join` để cả ba lời gọi sau đều chạy, và phần ghép chuỗi chỉ được viết **một lần**:

```java
join("a", "b", "c")                     // nối bằng dấu phẩy
join(List.of("x", "y"))                 // nhận một danh sách
joinWith(" - ", List.of("x", "y"))      // tự chọn dấu nối
```

**Kết quả cần in ra:**

```text
a, b, c
x, y
x - y
```

<details>
<summary><b>Gợi ý</b></summary>

Viết bản đầy đủ nhất trước: `joinWith(String separator, List<String> items)`. Hai bản `join` chỉ là lời gọi về bản đó. Bản đầu tiên dùng `String...`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;

public class Main {
    static String joinWith(String separator, List<String> items) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < items.size(); i++) {
            if (i > 0) {
                sb.append(separator);
            }
            sb.append(items.get(i));
        }
        return sb.toString();
    }

    static String join(List<String> items) {
        return joinWith(", ", items);
    }

    static String join(String... items) {
        return join(List.of(items));
    }

    public static void main(String[] args) {
        System.out.println(join("a", "b", "c"));
        System.out.println(join(List.of("x", "y")));
        System.out.println(joinWith(" - ", List.of("x", "y")));
    }
}
```

Vì sao bản tự chọn dấu nối mang tên khác? Nếu cũng tên `join(String separator, String... items)` thì `join("a", "b", "c")` khớp cả hai bản, và trình biên dịch báo *ambiguous*. Khi hai bản dễ lẫn nhau, đổi tên tốt hơn là cố nạp chồng.

</details>

### 16.3. Khó: Ghi đè hay nạp chồng quyết định?

Hai cơ chế cùng xuất hiện trong một lời gọi. Viết ra ba dòng kết quả.

```java
class Animal { }

class Cat extends Animal { }

class Vet {
    void treat(Animal a) { System.out.println("Vet treats an animal"); }
    void treat(Cat c)    { System.out.println("Vet treats a cat"); }
}

class CatVet extends Vet {
    @Override
    void treat(Animal a) { System.out.println("CatVet treats an animal"); }
}

public class Main {
    public static void main(String[] args) {
        Vet vet = new CatVet();
        Animal pet = new Cat();

        vet.treat(pet);
        vet.treat(new Cat());
        vet.treat((Cat) pet);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Làm đúng hai bước. Bước 1, lúc biên dịch: chọn **chữ ký** dựa vào kiểu khai báo của tham số. Bước 2, lúc chạy: chọn **lớp** dựa vào đối tượng thật đứng trước dấu chấm.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
CatVet treats an animal
Vet treats a cat
Vet treats a cat
```

- Dòng 1: `pet` khai báo là `Animal`, nên chữ ký được chốt là `treat(Animal)`. Lúc chạy, `vet` thật là `CatVet`, lớp này có ghi đè `treat(Animal)`.
- Dòng 2 và 3: tham số có kiểu `Cat`, chữ ký là `treat(Cat)`. `CatVet` không ghi đè bản này, nên bản của `Vet` chạy.

Đối tượng `Cat` nằm trong biến `Animal` không được "nhận ra" khi chọn bản nạp chồng. Chỉ đối tượng **trước dấu chấm** mới được nhìn lúc chạy.

</details>

---

## 17. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Khái niệm và khai báo

<details>
<summary><b>Câu 1:</b> Nạp chồng (overload) là gì? Cho một ví dụ trong thư viện Java.</summary>

Là nhiều phương thức cùng tên nhưng khác danh sách tham số. Ví dụ `System.out.println` có các bản cho `int`, `String`, `char`, `Object`...

</details>

<details>
<summary><b>Câu 2:</b> Có những cách nào làm cho danh sách tham số khác nhau?</summary>

Khác số lượng, khác kiểu, hoặc khác thứ tự các kiểu. Cách cuối hợp lệ nhưng khó đọc nên không khuyến khích.

</details>

<details>
<summary><b>Câu 3:</b> Hai phương thức chỉ khác kiểu trả về có phải là nạp chồng không? Vì sao?</summary>

Không, báo lỗi `already defined`. Nơi gọi có thể bỏ qua kết quả, nên trình biên dịch không có thông tin để chọn bản nào.

</details>

<details>
<summary><b>Câu 4:</b> Các bản nạp chồng có được có kiểu trả về khác nhau không?</summary>

Được, miễn là danh sách tham số đã khác nhau. Ví dụ `Math.round(float)` trả về `int`, `Math.round(double)` trả về `long`.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao không nạp chồng được <code>print(List&lt;String&gt;)</code> và <code>print(List&lt;Integer&gt;)</code>?</summary>

Vì sau khi biên dịch, phần generics bị xóa, cả hai đều thành `print(List)`, trùng chữ ký.

</details>

<details>
<summary><b>Câu 6:</b> Phương thức <code>static</code>, <code>private</code>, <code>final</code>, constructor và <code>main</code> có nạp chồng được không?</summary>

Được hết. Riêng `main` thì JVM chỉ khởi động từ `main(String[] args)`, các bản khác phải tự gọi.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao gọi nạp chồng là đa hình lúc biên dịch?</summary>

Vì cùng một tên có nhiều cách làm, và bản nào chạy đã được trình biên dịch chốt sẵn. Ghi đè thì được chọn lúc chạy theo đối tượng thật.

</details>

<details>
<summary><b>Câu 8:</b> Java không có tham số mặc định. Làm thế nào để có tham số tùy chọn?</summary>

Viết bản đầy đủ tham số, rồi thêm các bản ít tham số hơn gọi về bản đầy đủ với giá trị mặc định. Quá nhiều tham số tùy chọn thì dùng Builder.

</details>

### Quy tắc chọn

<details>
<summary><b>Câu 9:</b> Trình biên dịch chọn bản nạp chồng theo ba vòng nào?</summary>

Vòng 1: khớp hoàn toàn hoặc nới kiểu. Vòng 2: thêm boxing và unboxing. Vòng 3: thêm varargs. Vòng nào có bản phù hợp thì dừng, trong vòng đó chọn bản cụ thể nhất.

</details>

<details>
<summary><b>Câu 10:</b> Có <code>print(long)</code>, <code>print(Integer)</code>, <code>print(Object)</code>. Gọi <code>print(5)</code> chạy bản nào?</summary>

Bản `long`. Nới `int` thành `long` thuộc vòng 1, còn boxing thành `Integer` thuộc vòng 2.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao nới kiểu được ưu tiên hơn boxing?</summary>

Để tương thích ngược. Boxing chỉ có từ Java 5, đặt nó ở vòng sau thì các chương trình viết trước đó vẫn gọi đúng phương thức cũ.

</details>

<details>
<summary><b>Câu 12:</b> Gọi <code>find(5)</code> với <code>find(Long id)</code> có biên dịch được không?</summary>

Không. `int` phải nới thành `long` rồi mới boxing thành `Long`, Java không cho phép đường đi này. Phải viết `find(5L)`.

</details>

<details>
<summary><b>Câu 13:</b> <code>char</code> có nới thành <code>short</code> được không? Gọi <code>f('a')</code> khi có <code>f(short)</code> và <code>f(long)</code> thì sao?</summary>

Không, vì `char` không có số âm còn `short` thì có. `char` nới thẳng thành `int`, ở đây không có bản `int` nên chọn `f(long)`.

</details>

<details>
<summary><b>Câu 14:</b> Có <code>print(Object)</code> và <code>print(String)</code>. Gọi <code>print(null)</code> chạy bản nào?</summary>

Bản `String`, vì `String` là lớp con của `Object` nên cụ thể hơn.

</details>

<details>
<summary><b>Câu 15:</b> Câu trên, thêm bản <code>print(Integer)</code> thì sao?</summary>

Lỗi biên dịch `reference to print is ambiguous`. `String` và `Integer` ngang hàng, không bản nào cụ thể hơn.

</details>

<details>
<summary><b>Câu 16:</b> Có <code>move(int, long)</code> và <code>move(long, int)</code>. Gọi <code>move(1, 2)</code> thì sao? Sửa thế nào?</summary>

Lỗi ambiguous, vì mỗi bản cụ thể hơn ở một tham số. Viết `move(1, 2L)`, hoặc thêm bản `move(int, int)`, tốt nhất là đặt lại tên.

</details>

### Varargs

<details>
<summary><b>Câu 17:</b> Varargs là gì? Bên trong phương thức nó là gì?</summary>

Là cú pháp `int... numbers` cho phép truyền số lượng đối số tùy ý. Bên trong phương thức, nó là một mảng `int[]`. Không truyền gì thì là mảng rỗng.

</details>

<details>
<summary><b>Câu 18:</b> Có <code>log(String)</code> và <code>log(String, Object...)</code>. Gọi <code>log("hi")</code> chạy bản nào?</summary>

Bản `log(String)`, vì khớp ngay ở vòng 1, còn varargs tới vòng 3 mới được xét.

</details>

<details>
<summary><b>Câu 19:</b> Truyền <code>int[]</code> có 3 phần tử vào <code>count(Object... items)</code> thì <code>items.length</code> bằng bao nhiêu?</summary>

Bằng 1. `int[]` không phải `Object[]` nên cả mảng được coi là một đối số. Truyền `String[]` hoặc `Integer[]` thì ra 3.

</details>

### Kiểu khai báo và kế thừa

<details>
<summary><b>Câu 20:</b> Có <code>greet(Animal)</code> và <code>greet(Dog)</code>. <code>Animal a = new Dog(); greet(a);</code> chạy bản nào?</summary>

Bản `greet(Animal)`. Nạp chồng chọn theo kiểu khai báo của biến là `Animal`, không theo đối tượng thật.

</details>

<details>
<summary><b>Câu 21:</b> Muốn hành vi thay đổi theo đối tượng thật thì làm thế nào?</summary>

Dùng ghi đè: đưa phương thức vào trong các lớp. Nếu không sửa được các lớp đó thì viết một phương thức nhận kiểu cha, bên trong kiểm tra bằng `instanceof` hoặc `switch` theo kiểu.

</details>

<details>
<summary><b>Câu 22:</b> So sánh ngắn gọn overload và override.</summary>

Overload: cùng tên, khác tham số, trình biên dịch chọn theo kiểu khai báo, không cần kế thừa. Override: cùng chữ ký, cần kế thừa, JVM chọn theo đối tượng thật lúc chạy, kiểu trả về và mức truy cập phải theo quy tắc.

</details>

<details>
<summary><b>Câu 23:</b> Viết <code>equals(Student s)</code> trong lớp <code>Student</code> là overload hay override?</summary>

Là overload, vì `equals` của `Object` nhận tham số kiểu `Object`. Các lớp như `ArrayList`, `HashSet` vẫn gọi bản `equals(Object)` mặc định nên so sánh sai. Thêm `@Override` sẽ phát hiện ngay.

</details>

<details>
<summary><b>Câu 24:</b> Lớp cha có <code>print(int)</code>, lớp con thêm <code>print(double)</code>. Gọi <code>print(5)</code> trên đối tượng lớp con chạy bản nào?</summary>

Bản `print(int)` của lớp cha. Trình biên dịch xét chung các bản của cả hai lớp và chọn bản phù hợp nhất, không ưu tiên lớp con.

</details>

### Bẫy thực tế và thiết kế

<details>
<summary><b>Câu 25:</b> <code>List&lt;Integer&gt; list</code> chứa 10, 20, 30, 1. Gọi <code>list.remove(1)</code> xóa phần tử nào?</summary>

Xóa số 20, vì bản `remove(int index)` được chọn. Muốn xóa giá trị 1 thì viết `list.remove(Integer.valueOf(1))`.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao <code>sb.append(c + 1)</code> với <code>c = 'a'</code> lại nối số 98?</summary>

Phép cộng trên `char` cho ra `int`, nên bản `append(int)` được chọn. Phải ép kiểu: `sb.append((char) (c + 1))`.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao nên dùng <code>new BigDecimal("0.1")</code> thay cho <code>new BigDecimal(0.1)</code>?</summary>

`0.1` kiểu `double` không chính xác tuyệt đối, và constructor nhận `double` giữ nguyên sai số đó. Bản nhận `String` giữ đúng giá trị viết ra.

</details>

<details>
<summary><b>Câu 28:</b> Khi viết nhiều bản nạp chồng, nên tổ chức code thế nào?</summary>

Viết xử lý ở một bản đầy đủ tham số nhất, các bản còn lại chỉ gọi về bản đó. Nhờ vậy việc kiểm tra dữ liệu và sửa lỗi chỉ nằm ở một nơi.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào nên đặt tên khác thay vì nạp chồng?</summary>

Khi các bản làm việc khác nhau, khi cùng số lượng tham số mà kiểu là cha con hoặc chuyển qua lại được, khi tham số là lambda, hoặc khi người đọc phải đoán xem bản nào chạy.

</details>

<details>
<summary><b>Câu 30:</b> Cần tạo <code>Temperature</code> từ độ C hoặc độ F, đều là <code>double</code>. Vì sao không nạp chồng constructor được, và giải quyết thế nào?</summary>

Hai constructor cùng nhận một `double` thì trùng chữ ký, mà constructor không đổi tên được. Dùng static factory method: `Temperature.ofCelsius(37)` và `Temperature.ofFahrenheit(98.6)`.

</details>

---

| [« Bài 4: Ghi đè phương thức](./04-method-overriding.md) | [Về đầu trang](#bài-5-nạp-chồng-phương-thức-method-overloading) | [Bài 6: Tính đa hình »](./06-polymorphism.md) |
| :--- | :---: | ---: |
