# Bài 1: JVM là gì? (JVM Overview)

> **Java Core · JVM · Bài 1/6**
>
> Bạn bấm Run, chương trình chạy. Ở giữa có một cỗ máy mà hầu hết người viết Java không bao giờ nhìn tới: **JVM**. Nó đọc file `.class`, dịch sang lệnh của CPU, cấp bộ nhớ, dọn rác, bắt lỗi. Hiểu nó thì bạn trả lời được "JDK, JRE, JVM khác nhau thế nào", và quan trọng hơn, biết phải nhìn vào đâu khi chương trình chậm hoặc hết bộ nhớ.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt JDK, JRE, JVM bằng một câu
- [x] Giải thích "viết một lần, chạy khắp nơi"
- [x] Đọc được bytecode đơn giản bằng `javap`
- [x] Hiểu vì sao chương trình Java **càng chạy càng nhanh**
- [x] Kể được bốn phần chính của JVM và việc của từng phần

**Bản đồ bài học:**

```mermaid
mindmap
  root((JVM))
    Ba chữ J
      JDK để viết
      JRE để chạy
      JVM là cỗ máy
    Bytecode
      File class
      Không phụ thuộc hệ điều hành
      javap
    Bên trong
      Nạp lớp
      Bộ nhớ
      Bộ máy thực thi
      Dọn rác
    JIT
      Thông dịch trước
      Đoạn nóng thì biên dịch
      Khởi động rồi mới nhanh
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **bản nhạc và người chơi đàn**. Bản nhạc (bytecode) viết một lần. Ở đâu có người chơi đàn (JVM) thì ở đó có nhạc.
> 2. Khi dạy, làm thật: `javac` trên máy này, chép file `.class` sang máy khác hệ điều hành rồi `java`. Chạy được. Học sinh nhớ mãi.
> 3. Sáu bài JVM nên học theo thứ tự. Bài này là bản đồ, năm bài sau đi vào từng phòng.

> [!NOTE]
> **Kiến thức cần có trước:** [Nhập môn Java](../basics/01-java-basics.md). Biết [Lớp và đối tượng](../oop/01-class-and-object.md) thì càng tốt.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. Máy thử có 2 lõi, chạy Linux.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [JDK, JRE, JVM](#1-jdk-jre-jvm)
2. [Viết một lần, chạy khắp nơi](#2-viết-một-lần-chạy-khắp-nơi)
3. [Bên trong JVM](#3-bên-trong-jvm)
4. [JIT: vì sao càng chạy càng nhanh?](#4-jit-vì-sao-càng-chạy-càng-nhanh)
5. [Khởi động chậm, chạy lâu thì nhanh](#5-khởi-động-chậm-chạy-lâu-thì-nhanh)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: soi hành trình của một phương thức](#8-ví-dụ-tổng-hợp-soi-hành-trình-của-một-phương-thức)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Lộ trình 6 bài về JVM](#10-lộ-trình-6-bài-về-jvm)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Nhạc sĩ Hoàng viết một bài hát. Ông có hai cách phổ biến nó.

**Cách một:** thu âm riêng cho từng loại máy. Máy quay đĩa một bản, băng cassette một bản, điện thoại một bản. Ra loại máy mới lại phải thu lại. Đó là cách của C và C++: mỗi hệ điều hành phải biên dịch riêng.

**Cách hai:** viết ra **bản nhạc** trên giấy. Bản nhạc không kêu được, nhưng ở đâu có **người biết đọc nhạc** thì ở đó hát lên được. Hà Nội, Paris, Tokyo đều cùng một bản nhạc. Đó là cách của Java.

Người nhạc công lần đầu nhìn bản nhạc thì chơi chậm: đọc một nốt, bấm một phím. Tới đoạn điệp khúc lặp đi lặp lại hai mươi lần, anh **thuộc luôn**, không cần nhìn giấy nữa, tay chạy nhanh vèo vèo.

- Bản nhạc là **bytecode**, nằm trong file `.class`.
- Nhạc công là **JVM**. Mỗi hệ điều hành có một nhạc công riêng, nhưng ai cũng đọc được cùng bản nhạc.
- Đọc từng nốt là **thông dịch** (interpreter).
- Thuộc đoạn điệp khúc là **biên dịch JIT**.
- Bộ đồ nghề của nhạc sĩ (giấy kẻ, bút, đàn để thử) là **JDK**.

![Một bản nhạc, ba nhạc công ở ba nơi cùng chơi ra một bài](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **JVM** | Java Virtual Machine, cỗ máy chạy bytecode | Nhạc công |
| **JRE** | JVM cộng thư viện có sẵn, đủ để **chạy** | Nhạc công có đủ đàn |
| **JDK** | JRE cộng công cụ để **viết** (`javac`, `jar`, `javap`) | Phòng làm việc của nhạc sĩ |
| **Bytecode** | Lệnh cho JVM, nằm trong file `.class` | Bản nhạc |
| **Thông dịch** | Đọc lệnh nào chạy lệnh đó | Nhìn từng nốt mà đàn |
| **JIT** | Just-In-Time, dịch đoạn hay dùng thành lệnh CPU ngay lúc chạy | Thuộc lòng điệp khúc |
| **Native code** | Lệnh mà CPU hiểu trực tiếp | Ngón tay tự chạy |
| **HotSpot** | Tên JVM phổ biến nhất, có trong OpenJDK | Một trường phái nhạc công |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 5 | Phân biệt JDK, JRE, JVM, hiểu chạy khắp nơi |
| **Lần hai** | 3, 4.1, 4.2 | Biết các phần của JVM và JIT làm gì |
| **Khi ôn phỏng vấn** | 4.3, 6 | Trả lời câu hỏi về tầng biên dịch, tham số JVM |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. JDK, JRE, JVM

![Ba vòng lồng nhau: JVM ở trong JRE, JRE ở trong JDK](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/01-jdk-jre-jvm.png)

| | Gồm gì | Ai cần |
| :--- | :--- | :--- |
| **JVM** | Cỗ máy chạy bytecode | Không cài riêng, luôn nằm trong hai cái dưới |
| **JRE** | JVM + thư viện chuẩn (`java.util`, `java.io`...) | Người chỉ **chạy** chương trình |
| **JDK** | JRE + `javac`, `jar`, `javap`, `jcmd`, `jshell`... | Người **viết** chương trình, tức là bạn |

Câu trả lời một hơi: *"JDK để viết, JRE để chạy, JVM là cỗ máy bên trong thật sự chạy."*

Từ Java 11, Oracle không phát hành JRE riêng nữa, nên trên máy bạn thường chỉ thấy JDK. Khái niệm JRE vẫn còn: các image Docker như `eclipse-temurin:21-jre` nhỏ hơn bản `jdk` đáng kể vì bỏ công cụ lập trình. Xem [Dockerfile](../../devops/docker/03-images-and-dockerfile.md).

---

## 2. Viết một lần, chạy khắp nơi

### 2.1. Hai chặng

```java
public class Main {
    static int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        System.out.println(add(2, 3));
    }
}
```

```console
$ javac Main.java
$ file Main.class
Main.class: compiled Java class data, version 65.0
$ java Main
5
$ javap -c Main.class | sed -n '/int add/,/ireturn/p'
  static int add(int, int);
    Code:
       0: iload_0
       1: iload_1
       2: iadd
       3: ireturn
```

- **Chặng 1**, `javac` dịch file `.java` thành **bytecode**. Làm một lần.
- **Chặng 2**, JVM đọc bytecode và chạy. Mỗi hệ điều hành có JVM của nó.

![javac dịch một lần thành Main.class, ba JVM trên Windows, Linux, macOS cùng đọc file đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/01-portable.png)

**Cái độc lập với hệ điều hành là bytecode, còn JVM thì không.** JVM cho Windows và JVM cho Linux là hai chương trình khác nhau, viết bằng C++. Đây là chỗ hay bị hỏi vặn.

### 2.2. Đọc bốn dòng bytecode

| Lệnh | Nghĩa |
| :--- | :--- |
| `iload_0` | Lấy số nguyên ở ô biến 0 (`a`), đặt lên bàn |
| `iload_1` | Lấy `b`, đặt lên bàn |
| `iadd` | Lấy hai số trên bàn, cộng, đặt kết quả lại lên bàn |
| `ireturn` | Trả về số đang trên bàn |

"Bàn" ở đây tên thật là **operand stack**, một ngăn xếp nhỏ của mỗi lời gọi phương thức. Chữ `i` ở đầu là `int`. Bạn không cần viết bytecode, nhưng biết đọc sơ sơ thì gỡ được nhiều câu hỏi: `a + b` với chuỗi biến thành gì, generics bị [xóa](../generics/05-type-erasure.md) ra sao, boxing xảy ra ở đâu.

Bytecode không chỉ đến từ Java. **Kotlin, Scala, Groovy** cũng dịch ra bytecode và chạy trên cùng JVM, dùng chung thư viện của nhau.

---

## 3. Bên trong JVM

![Bốn phần của JVM: nạp lớp, vùng nhớ, bộ máy thực thi, bộ dọn rác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/01-architecture.png)

| Phần | Việc | Học kỹ ở |
| :--- | :--- | :--- |
| **Class loader** | Tìm file `.class`, kiểm tra, đưa vào bộ nhớ | [Bài 2](./02-class-loading.md) |
| **Vùng nhớ** | Stack cho lời gọi phương thức, heap cho đối tượng, metaspace cho thông tin lớp | [Bài 3](./03-memory-areas.md) |
| **Bộ máy thực thi** | Thông dịch, và biên dịch JIT | Mục 4 |
| **Garbage collector** | Dọn đối tượng không ai dùng | [Bài 4](./04-garbage-collection.md) |

Chương trình cần nói chuyện với hệ điều hành (mở file, gửi mạng) thì đi qua **JNI**, cánh cửa gọi sang code C.

Tự hỏi JVM đang chạy về chính nó:

```java
public class Main {
    public static void main(String[] args) {
        Runtime rt = Runtime.getRuntime();
        System.out.println("spec version " + System.getProperty("java.specification.version"));
        System.out.println("vm name      " + System.getProperty("java.vm.name"));
        System.out.println("cpu cores    " + rt.availableProcessors());
        System.out.println("max heap is about a quarter of RAM: " + (rt.maxMemory() > 100_000_000));
    }
}
```

**Kết quả:**

```text
spec version 21
vm name      OpenJDK 64-Bit Server VM
cpu cores    2
max heap is about a quarter of RAM: true
```

---

## 4. JIT: vì sao càng chạy càng nhanh?

### 4.1. Nhìn tận mắt

```java
public class Main {
    static long work() {
        long sum = 0;
        for (int i = 0; i < 20_000; i++) {
            sum += i % 7 * (i & 3);
        }
        return sum;
    }

    public static void main(String[] args) {
        long check = 0;
        long first = 0;
        long last = 0;
        for (int round = 1; round <= 3_000; round++) {
            long t = System.nanoTime();
            check += work();
            long time = System.nanoTime() - t;
            if (round == 1) {
                first = time;
            }
            last = time;
        }
        System.out.println("last call is more than 3 times faster than the first: " + (first > last * 3));
        System.out.println(check > 0);
    }
}
```

**Kết quả:**

```text
last call is more than 3 times faster than the first: true
true
```

Cùng một phương thức, cùng dữ liệu. Lần đầu chậm vì JVM **thông dịch** từng lệnh. JVM đếm số lần chạy, thấy phương thức này **nóng** thì dịch hẳn sang lệnh CPU, có tối ưu. Từ đó về sau chạy bản đã dịch.

Tắt JIT đi để thấy nó đáng giá bao nhiêu:

```java
public class Main {
    public static void main(String[] args) {
        long t = System.nanoTime();
        long sum = 0;
        for (int i = 0; i < 100_000_000; i++) {
            sum += i % 3;
        }
        long ms = (System.nanoTime() - t) / 1_000_000;
        System.out.println(sum + (ms > 700 ? " slow" : " fast"));
    }
}
```

```console
$ java Main
99999999 fast
$ java -Xint Main
99999999 slow
```

`-Xint` nghĩa là chỉ thông dịch. Trên máy thử nghiệm, vòng lặp này chậm đi **hơn mười lần** (khoảng 0,08 giây so với 1,07 giây).

### 4.2. JIT tối ưu những gì?

| Tên | Làm gì | Ví dụ |
| :--- | :--- | :--- |
| **Inlining** | Chép thân phương thức nhỏ vào chỗ gọi | `getName()` gọi một tỷ lần cũng không tốn gì |
| Bỏ code thừa | Kết quả không ai dùng thì khỏi tính | Đo tốc độ sai vì lý do này |
| **Escape analysis** | Đối tượng không ra khỏi phương thức thì khỏi tạo trên heap | `new Point(1, 2)` dùng rồi bỏ |
| Gộp vòng lặp | Làm nhiều bước một lúc | Tính tổng mảng |

Hệ quả thực tế: **hãy viết code rõ ràng, đừng tối ưu vặt.** Tách phương thức nhỏ, dùng getter, tạo record tạm: JIT lo hết.

### 4.3. Hai tầng biên dịch

*Phần nâng cao, lần đầu học có thể bỏ qua.*

JVM HotSpot có hai trình biên dịch: **C1** dịch nhanh, tối ưu ít, và **C2** dịch lâu, tối ưu mạnh. Một phương thức thường đi: thông dịch, rồi C1, rồi C2 khi rất nóng. Cách này gọi là **tiered compilation**, bật sẵn.

JIT còn **đoán**: "tới giờ biến này toàn là `Dog`", rồi tối ưu theo. Đoán sai thì nó hủy bản đã dịch, quay về thông dịch (**deoptimization**). Vì vậy nhìn biểu đồ hiệu năng, thỉnh thoảng thấy một cú khựng rồi nhanh lại.

---

## 5. Khởi động chậm, chạy lâu thì nhanh

Từ mục 4 suy ra tính cách của Java:

| Tình huống | Java có hợp không? |
| :--- | :--- |
| Máy chủ web chạy nhiều ngày | **Rất hợp**. Mọi đoạn nóng đều đã được tối ưu |
| Lệnh nhỏ chạy nửa giây rồi tắt | Kém hơn. Chưa kịp nóng đã xong |
| Hàm chạy theo yêu cầu trên cloud (serverless) | Cần cẩn thận. Có thể dùng GraalVM native image |

**GraalVM native image** dịch sẵn cả chương trình thành file chạy thẳng, khởi động trong vài chục mili giây. Đổi lại, build lâu và dùng [reflection](../annotations-and-reflection/02-reflection.md) phải khai báo trước. Spring Boot có hỗ trợ.

Đo tốc độ trong Java cũng phải nhớ chuyện này: **đừng tin lần chạy đầu tiên**. Muốn đo nghiêm túc thì dùng công cụ JMH, xem [bài 6](./06-tools-and-tuning.md).

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Java là ngôn ngữ biên dịch hay thông dịch?

**Cả hai.** Biên dịch từ `.java` sang bytecode, rồi JVM vừa thông dịch vừa biên dịch JIT. Trả lời đủ ba chữ này là đạt.

### 6.2. JVM có mấy loại?

JVM là một **bản đặc tả**, ai cũng viết được. Phổ biến nhất là HotSpot (trong OpenJDK, Oracle JDK, Temurin). Còn có Eclipse OpenJ9 (tiết kiệm bộ nhớ), GraalVM.

### 6.3. Tham số JVM viết ở đâu?

Trước tên lớp: `java -Xmx512m -jar app.jar`. Viết sau thì nó thành tham số của `main`.

| Dạng | Nghĩa | Ví dụ |
| :--- | :--- | :--- |
| `-X...` | Tham số riêng của JVM | `-Xmx512m`, `-Xint` |
| `-XX:...` | Tham số nâng cao | `-XX:+UseZGC` |
| `-D...` | Thuộc tính cho chương trình | `-Dspring.profiles.active=prod` |

### 6.4. Chương trình tắt khi nào?

Khi mọi luồng **không phải daemon** kết thúc, hoặc khi gọi `System.exit(0)`. `main` xong mà còn luồng khác đang chạy thì JVM vẫn sống. Xem [Luồng](../multithreading/01-threads.md).

### 6.5. Bytecode có bị dịch ngược được không?

Rất dễ. Mở file `.class` trong IntelliJ là thấy lại gần như mã nguồn. Vì vậy **đừng bao giờ** để mật khẩu trong code, dù đã đóng gói thành JAR.

---

## 7. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Ghép chuỗi hằng

```java
public class Main {
    public static void main(String[] args) {
        String a = "ja" + "va";
        System.out.println(a == "java");
    }
}
```

```console
$ java Main
true
$ javap -c Main.class | grep ldc
       0: ldc           #7                  // String java
       7: ldc           #7                  // String java
```

`"ja" + "va"` được tính **từ lúc biên dịch**. Trong bytecode chỉ còn một chuỗi `java`.

### 7.2. Tham số đứng sai chỗ

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(args.length + " " + System.getProperty("mode"));
    }
}
```

```console
$ java -Dmode=test Main
0 test
$ java Main -Dmode=test
1 null
```

Lệnh sau, `-Dmode=test` đứng sau tên lớp nên chỉ là một chữ bình thường trong `args`.

### 7.3. Vòng lặp không ai cần

```java
public class Main {
    public static void main(String[] args) {
        long t = System.nanoTime();
        for (int round = 0; round < 50; round++) {
            empty();                                      // tổng cộng 100 tỷ vòng
        }
        System.out.println("under 1 second: " + ((System.nanoTime() - t) / 1_000_000 < 1000));
    }

    static void empty() {
        for (int i = 0; i < 2_000_000_000; i++) {
            // không làm gì
        }
    }
}
```

**Kết quả:**

```text
under 1 second: true
```

100 tỷ vòng mà gần như tức thì: JIT thấy thân rỗng nên **bỏ luôn vòng lặp**. Vì vậy đo tốc độ bằng cách tự viết vòng lặp rất dễ ra số vô nghĩa.

---

## 8. Ví dụ tổng hợp: soi hành trình của một phương thức

JVM cho xem trực tiếp nó đang biên dịch gì, bằng `-XX:+PrintCompilation`:

```java
public class Main {
    static int square(int x) {
        return x * x;
    }

    public static void main(String[] args) {
        long sum = 0;
        for (int i = 0; i < 200_000; i++) {
            sum += square(i % 100);
        }
        System.out.println(sum);
    }
}
```

```console
$ java -XX:+PrintCompilation Main | grep 'Main::'
33    5 %     3       Main::main @ 4 (35 bytes)
33    4       2       Main::square (4 bytes)
34    6       3       Main::main (35 bytes)
34    7 %     4       Main::main @ 4 (35 bytes)
36    5 %     3       Main::main @ 4 (35 bytes)   made not entrant
$ java -Xint -XX:+PrintCompilation Main | grep -c 'Main::'
0
```

Mỗi dòng gồm: số mili giây từ lúc khởi động, mã số, **tầng biên dịch**, tên phương thức. Tầng 1 tới 3 là C1, tầng 4 là C2. Dấu `%` nghĩa là dịch ngay giữa lúc vòng lặp đang chạy. "made not entrant" là bản cũ bị bỏ vì đã có bản tốt hơn. Số liệu mỗi lần chạy một khác. Với `-Xint` thì không có dòng nào.

Trong thực tế bạn không bật tham số này trên máy chủ. Nó chỉ để bạn tin rằng những gì vừa học là có thật.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nói "JVM độc lập với hệ điều hành" | Bytecode độc lập. JVM thì mỗi hệ một bản |
| 2 | Chỉ cài JRE rồi gõ `javac` | `command not found`. Cài JDK |
| 3 | Đặt `-Xmx` sau `-jar app.jar` | Không có tác dụng. Đặt trước |
| 4 | Đo tốc độ bằng một lần chạy | Đo lúc chưa nóng. Dùng JMH |
| 5 | Kết luận "Java chậm" từ chương trình chạy nửa giây | Phần lớn là thời gian khởi động |
| 6 | Để mật khẩu trong code vì "đã biên dịch rồi" | Dịch ngược trong một phút |
| 7 | Tự tối ưu từng phép tính | JIT làm tốt hơn. Viết cho dễ đọc |

---

## 10. Lộ trình 6 bài về JVM

![Lộ trình sáu bài: tổng quan, nạp lớp, vùng nhớ, dọn rác, rò rỉ, công cụ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/01-roadmap.png)

| Bài | Bạn sẽ trả lời được |
| :--- | :--- |
| **1. JVM là gì** | JDK, JRE, JVM khác nhau thế nào? |
| [2. Nạp lớp](./02-class-loading.md) | Vì sao có `NoClassDefFoundError`? |
| [3. Các vùng nhớ](./03-memory-areas.md) | Biến nằm ở đâu, `StackOverflowError` do đâu? |
| [4. Garbage Collection](./04-garbage-collection.md) | Ai dọn rác, dọn thế nào? |
| [5. Rò rỉ bộ nhớ](./05-memory-leaks.md) | Có bộ dọn rác rồi, sao vẫn hết bộ nhớ? |
| [6. Công cụ và tinh chỉnh](./06-tools-and-tuning.md) | Máy chủ đang chậm, xem ở đâu? |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **JDK** để viết, **JRE** để chạy, **JVM** là cỗ máy.
> - `javac` dịch `.java` thành **bytecode**. Bytecode chạy trên mọi hệ điều hành có JVM.
> - JVM gồm: **nạp lớp, vùng nhớ, bộ máy thực thi, dọn rác**.
> - Lúc đầu **thông dịch**, đoạn nóng được **JIT** dịch sang lệnh CPU.
> - Vì vậy Java khởi động chậm, chạy lâu thì nhanh, và đừng tin lần đo đầu tiên.
> - Viết code rõ ràng, để JIT lo phần tối ưu vặt.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Ghép cặp

Ghép công cụ với việc: `javac`, `java`, `javap`, `jar`, `jshell`, `jcmd`. Việc: đọc bytecode, chạy chương trình, thử nhanh một dòng code, hỏi thăm JVM đang chạy, biên dịch, đóng gói.

<details>
<summary><b>Gợi ý</b></summary>

Chữ sau `java` hoặc `j` thường là viết tắt của việc nó làm.

</details>

<details>
<summary><b>Lời giải</b></summary>

`javac` biên dịch. `java` chạy. `javap` đọc bytecode. `jar` đóng gói. `jshell` thử nhanh. `jcmd` hỏi thăm JVM đang chạy (bài 6).

</details>

### 12.2. Vừa: Đọc bytecode

Đoạn dưới là bytecode của một phương thức `static int f(int, int)`. Nó tính gì?

```text
iload_0
iload_1
imul
iconst_2
iadd
ireturn
```

<details>
<summary><b>Gợi ý</b></summary>

Vẽ "cái bàn" ra giấy. `imul` lấy hai số trên bàn nhân lại. `iconst_2` đặt số 2 lên bàn.

</details>

<details>
<summary><b>Lời giải</b></summary>

`a * b + 2`. Đi từng bước: bàn có `a`, rồi `a, b`, nhân thành `a*b`, thêm 2 thành `a*b, 2`, cộng thành `a*b+2`, trả về.

</details>

### 12.3. Khó: Đo cho đúng

Bạn của bạn viết đoạn sau và kết luận "`StringBuilder` chậm hơn dấu `+`". Chỉ ra **ba** vấn đề của phép đo.

```java
long t1 = System.nanoTime();
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 100; i++) sb.append(i);
long t2 = System.nanoTime();
String s = "";
for (int i = 0; i < 100; i++) s += i;
long t3 = System.nanoTime();
System.out.println((t2 - t1) + " vs " + (t3 - t2));
```

<details>
<summary><b>Gợi ý</b></summary>

Cái nào chạy trước? Chạy mấy lần? Kết quả có ai dùng không?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **Chưa nóng.** Đo đúng một lần, lúc JVM còn thông dịch và còn phải nạp lớp `StringBuilder`. Cái đứng trước gánh chi phí nạp lớp.
2. **Dữ liệu quá nhỏ.** 100 lần thì chênh lệch vài micro giây, nhiễu còn lớn hơn.
3. **Kết quả không ai dùng.** Khi nóng lên, JIT có quyền bỏ luôn cả vòng lặp.

Cách đúng: dùng JMH, nó tự chạy nóng, lặp nhiều lần, và "tiêu thụ" kết quả. Đo đại khái thì chạy thử vài nghìn lần trước, đảo thứ tự, tăng dữ liệu, và in kết quả ra.

</details>

---

## 13. Câu hỏi ôn tập

### Ba chữ J

<details>
<summary><b>Câu 1:</b> JDK, JRE, JVM khác nhau thế nào?</summary>

JVM là cỗ máy chạy bytecode. JRE là JVM cộng thư viện chuẩn, đủ để chạy. JDK là JRE cộng công cụ như `javac`, để viết.

</details>

<details>
<summary><b>Câu 2:</b> Lập trình viên cần cài cái nào?</summary>

JDK. Nó gồm luôn hai cái kia.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao image Docker chạy ứng dụng thường dùng bản <code>jre</code>?</summary>

Lúc chạy không cần `javac` và công cụ lập trình, bỏ đi thì image nhỏ hơn và ít thứ để tấn công hơn.

</details>

<details>
<summary><b>Câu 4:</b> JVM có phải một phần mềm duy nhất không?</summary>

Không. JVM là bản đặc tả, có nhiều bản cài đặt: HotSpot, OpenJ9, GraalVM. HotSpot phổ biến nhất.

</details>

### Bytecode

<details>
<summary><b>Câu 5:</b> Bytecode là gì?</summary>

Tập lệnh dành cho JVM, nằm trong file `.class`, do `javac` tạo ra từ mã nguồn.

</details>

<details>
<summary><b>Câu 6:</b> "Viết một lần, chạy khắp nơi" nhờ đâu?</summary>

Bytecode giống nhau ở mọi nơi, mỗi hệ điều hành có JVM riêng để chạy nó.

</details>

<details>
<summary><b>Câu 7:</b> JVM có độc lập với hệ điều hành không?</summary>

Không. Chính vì JVM được làm riêng cho từng hệ mà bytecode mới độc lập được.

</details>

<details>
<summary><b>Câu 8:</b> Xem bytecode bằng lệnh gì?</summary>

`javap -c TenLop.class`. Thêm `-p` để thấy cả thành viên `private`.

</details>

<details>
<summary><b>Câu 9:</b> Ngôn ngữ nào khác chạy trên JVM?</summary>

Kotlin, Scala, Groovy, Clojure. Chúng cũng dịch ra bytecode và dùng chung được thư viện Java.

</details>

<details>
<summary><b>Câu 10:</b> File <code>.class</code> có dịch ngược được không?</summary>

Được, rất dễ. Vì vậy không để mật khẩu, khóa bí mật trong code.

</details>

<details>
<summary><b>Câu 11:</b> <code>"ja" + "va" == "java"</code> ra gì, vì sao?</summary>

`true`. Ghép hai hằng được tính lúc biên dịch, nên cả hai cùng là một chuỗi trong String Pool.

</details>

### Bên trong

<details>
<summary><b>Câu 12:</b> Bốn phần chính của JVM?</summary>

Bộ nạp lớp, các vùng nhớ, bộ máy thực thi (thông dịch và JIT), bộ dọn rác.

</details>

<details>
<summary><b>Câu 13:</b> Class loader làm gì?</summary>

Tìm file `.class`, kiểm tra tính hợp lệ, đưa thông tin lớp vào bộ nhớ khi lớp được dùng lần đầu.

</details>

<details>
<summary><b>Câu 14:</b> JNI là gì?</summary>

Java Native Interface, cách gọi sang code viết bằng C hoặc C++. JDK dùng nó để mở file, gửi mạng.

</details>

<details>
<summary><b>Câu 15:</b> Operand stack là gì?</summary>

Ngăn xếp nhỏ của mỗi lời gọi phương thức, nơi các lệnh bytecode đặt và lấy giá trị để tính.

</details>

### JIT

<details>
<summary><b>Câu 16:</b> JIT là gì?</summary>

Just-In-Time compiler: dịch những phương thức chạy nhiều thành lệnh CPU ngay trong lúc chương trình đang chạy.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao lần gọi đầu chậm hơn lần gọi thứ một nghìn?</summary>

Lúc đầu JVM thông dịch từng lệnh. Khi phương thức đủ nóng, JIT dịch và tối ưu nó.

</details>

<details>
<summary><b>Câu 18:</b> Java là ngôn ngữ biên dịch hay thông dịch?</summary>

Cả hai: `javac` biên dịch sang bytecode, JVM thông dịch bytecode và biên dịch JIT phần nóng.

</details>

<details>
<summary><b>Câu 19:</b> Inlining là gì?</summary>

Chép thân phương thức nhỏ vào chỗ gọi, bỏ được chi phí gọi. Nhờ vậy getter gần như miễn phí.

</details>

<details>
<summary><b>Câu 20:</b> Escape analysis là gì?</summary>

JIT xét xem đối tượng có ra khỏi phương thức không. Không ra thì có thể khỏi cấp phát trên heap.

</details>

<details>
<summary><b>Câu 21:</b> C1 và C2 khác nhau thế nào?</summary>

C1 dịch nhanh, tối ưu ít. C2 dịch lâu hơn, tối ưu mạnh. Phương thức nóng đi từ C1 lên C2.

</details>

<details>
<summary><b>Câu 22:</b> Deoptimization là gì?</summary>

JIT đoán sai thì hủy bản đã dịch, quay về thông dịch rồi dịch lại. Thấy như một cú khựng ngắn.

</details>

<details>
<summary><b>Câu 23:</b> <code>-Xint</code> làm gì?</summary>

Tắt JIT, chỉ thông dịch. Dùng để thí nghiệm, vòng lặp tính toán có thể chậm hơn mười lần.

</details>

### Vận dụng

<details>
<summary><b>Câu 24:</b> Vì sao Java hợp với máy chủ hơn là lệnh chạy nửa giây?</summary>

Máy chủ chạy lâu nên mọi đoạn nóng đều được tối ưu. Lệnh ngắn thì chưa kịp nóng đã xong.

</details>

<details>
<summary><b>Câu 25:</b> GraalVM native image giải quyết việc gì?</summary>

Dịch sẵn thành file chạy thẳng, khởi động rất nhanh, tốn ít bộ nhớ. Đổi lại build lâu và hạn chế reflection.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không nên tự viết vòng lặp để đo tốc độ?</summary>

Dễ đo lúc chưa nóng, và JIT có thể bỏ luôn đoạn code không ai dùng kết quả. Nên dùng JMH.

</details>

<details>
<summary><b>Câu 27:</b> <code>java -jar app.jar -Xmx512m</code> sai ở đâu?</summary>

Tham số JVM phải đứng trước `-jar`. Đứng sau thì nó thành tham số của `main`.

</details>

<details>
<summary><b>Câu 28:</b> <code>-D</code> dùng để làm gì?</summary>

Đặt thuộc tính hệ thống, đọc bằng `System.getProperty`. Ví dụ `-Dspring.profiles.active=prod`.

</details>

<details>
<summary><b>Câu 29:</b> JVM tắt khi nào?</summary>

Khi mọi luồng không phải daemon kết thúc, hoặc có người gọi `System.exit`.

</details>

<details>
<summary><b>Câu 30:</b> Có nên viết code khó đọc để chạy nhanh hơn không?</summary>

Hầu như không. JIT tối ưu tốt nhất với code đơn giản, phương thức nhỏ. Đo trước, tối ưu sau.

</details>

---

| [« Phần Đa luồng: Quy tắc thực tế](../multithreading/10-best-practices.md) | [Về đầu trang](#bài-1-jvm-là-gì-jvm-overview) | [Bài 2: Nạp lớp »](./02-class-loading.md) |
| :--- | :---: | ---: |
