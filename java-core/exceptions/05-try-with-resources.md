# Bài 5: Tự động đóng (try-with-resources)

> **Java Core · Exceptions · Bài 5/6**
>
> Ứng dụng chạy êm cả ngày, tới tối bỗng đứng hình, khởi động lại thì hết, hôm sau lại đứng. Rất nhiều khi thủ phạm là một thứ **mở ra mà quên đóng**: file, kết nối database, kết nối mạng. Mỗi lần quên một chút, tới lúc cạn sạch. Java có một cú pháp làm cho việc quên đóng trở nên **không thể**, và nó còn sửa luôn cái bẫy "mất lỗi gốc" ở bài 2.

**Sau bài này bạn sẽ nắm được:**

- [x] Biết những gì phải đóng, và quên đóng thì hậu quả ra sao
- [x] Viết `try-with-resources` thay cho `finally` dài dòng
- [x] Tự viết lớp dùng được trong đó bằng `AutoCloseable`
- [x] Nắm thứ tự: đóng trước hay `catch` trước, cái nào đóng trước cái nào
- [x] Hiểu `Suppressed`, và vì sao không còn mất lỗi gốc
- [x] Đọc, ghi file đúng cách

**Bản đồ bài học:**

```mermaid
mindmap
  root((try with resources))
    Vì sao
      Quên đóng là rò rỉ
      finally dài và dễ sai
    Cú pháp
      Khai báo trong ngoặc tròn
      Tự gọi close
      Đóng ngược thứ tự
    AutoCloseable
      Một phương thức close
      Lớp của bạn cũng làm được
    Suppressed
      Giữ cả hai lỗi
    Áp dụng
      File
      Database
      Đo thời gian
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **phòng khách sạn dùng thẻ từ**: rút thẻ ra khỏi ổ là đèn, máy lạnh tự tắt. Không ai cần **nhớ** tắt nữa.
> 2. Khi dạy, cho 3 cây bút là 3 "kết nối". Mỗi học sinh mượn một cây rồi "quên" trả. Tới em thứ tư thì không còn bút. Đó là rò rỉ tài nguyên.
> 3. Phải tự chạy ví dụ ở [mục 4.2](#42-quên-đóng-file-thì-mất-dữ-liệu). Thấy file rỗng một lần là nhớ mãi.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2: try, catch, finally](./02-try-catch-finally.md) và [Interface](../oop/08-interface.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao phải đóng?](#1-vì-sao-phải-đóng)
2. [try-with-resources](#2-try-with-resources)
3. [Không còn mất lỗi gốc](#3-không-còn-mất-lỗi-gốc)
4. [Làm việc với file](#4-làm-việc-với-file)
5. [Những gì phải đóng?](#5-những-gì-phải-đóng)
6. [Dùng close cho việc khác](#6-dùng-close-cho-việc-khác)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: báo cáo doanh thu từ file](#9-ví-dụ-tổng-hợp-báo-cáo-doanh-thu-từ-file)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Khách sạn cũ của chú Bảy có tờ giấy dán ở cửa: *"Quý khách vui lòng tắt đèn, tắt máy lạnh, khóa nước trước khi ra ngoài."* Khách đọc rồi vẫn quên. Người vội ra sân bay, người nghe điện thoại, người bị đau bụng chạy đi bệnh viện. Cuối tháng nhìn hóa đơn điện, chú Bảy muốn khóc.

Chú thử thuê người đi kiểm tra từng phòng. Đỡ hơn, nhưng người đó cũng có lúc quên, có lúc tắt nhầm phòng đang có khách.

Cuối cùng chú lắp **ổ cắm thẻ từ**. Vào phòng, cắm thẻ, có điện. Ra khỏi phòng, rút thẻ, mọi thứ tự tắt. Khách vội hay thong thả, vui hay giận, **đi ra bằng cách nào cũng vậy**.

- Tờ giấy dán cửa là lời dặn "nhớ gọi `close()` nhé".
- Người đi kiểm tra là `finally` viết tay.
- Ổ cắm thẻ từ là **try-with-resources**.

![Ba đời khách sạn: tờ giấy nhắc, người đi kiểm tra, và ổ cắm thẻ từ tự tắt điện](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/05-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Tài nguyên (resource)** | Thứ phải mượn, dùng xong phải trả: file, kết nối | Phòng khách sạn |
| **Rò rỉ (leak)** | Mượn mà quên trả, tới lúc cạn | Đèn sáng cả tháng ở phòng trống |
| **`close()`** | Trả lại tài nguyên | Rút thẻ |
| **`AutoCloseable`** | Interface của những thứ biết tự đóng | Phòng có ổ cắm thẻ |
| **Suppressed (bị nén lại)** | Lỗi phụ, được đính kèm vào lỗi chính | Ghi chú thêm ở cuối biên bản |
| **Bộ đệm (buffer)** | Chỗ gom dữ liệu, đầy mới ghi một lần | Xe buýt đợi đủ khách mới chạy |
| **Flush** | Đẩy hết những gì còn trong bộ đệm ra | Tới giờ thì xe chạy dù chưa đủ khách |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 4 | Đọc ghi file an toàn, hiểu vì sao phải đóng |
| **Lần hai** | 2.3, 2.4, 3, 5, 6, 9 | Tự viết tài nguyên, hiểu lỗi bị nén |
| **Khi ôn phỏng vấn** | 7, 8 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao phải đóng?

### 1.1. Mượn mà quên trả

Database chỉ cho mở một số kết nối nhất định. Đây là mô hình thu nhỏ, chỉ có 3 kết nối:

```java
class Pool {
    private int free = 3;

    void borrow() {
        if (free == 0) {
            throw new IllegalStateException("no free connection");
        }
        free--;
    }

    void giveBack() {
        free++;
    }

    int getFree() {
        return free;
    }
}

public class Main {
    static final Pool POOL = new Pool();

    static void handleRequest(String input) {
        POOL.borrow();
        int n = Integer.parseInt(input);              // hỏng ở đây thì sao?
        POOL.giveBack();
    }

    public static void main(String[] args) {
        String[] requests = {"1", "x", "2", "y", "3", "z", "4", "5"};
        for (String r : requests) {
            try {
                handleRequest(r);
                System.out.println(r + ": ok, free = " + POOL.getFree());
            } catch (NumberFormatException e) {
                System.out.println(r + ": bad input, free = " + POOL.getFree());
            } catch (IllegalStateException e) {
                System.out.println(r + ": " + e.getMessage());
            }
        }
    }
}
```

**Kết quả:**

```text
1: ok, free = 3
x: bad input, free = 2
2: ok, free = 2
y: bad input, free = 1
3: ok, free = 1
z: bad input, free = 0
4: no free connection
5: no free connection
```

Người viết **có nhớ** `giveBack()`. Nhưng mỗi lần dữ liệu hỏng, exception nhảy qua dòng đó, và mất một kết nối. Sau ba lần, khách `4` và `5` gõ hoàn toàn đúng cũng không vào được.

Đây đúng là kiểu lỗi "chạy êm cả ngày, tới tối thì chết": phải có đủ số lần hỏng mới lộ ra. Thông báo lỗi lại chỉ vào người vô tội.

### 1.2. Sửa bằng finally: đúng, nhưng mệt

Theo [bài 2](./02-try-catch-finally.md), việc dọn dẹp để trong `finally`. Với đọc file, viết cho đúng thì ra thế này:

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    static String firstLine(Path path) throws IOException {
        BufferedReader reader = null;                 // phải khai báo ngoài
        try {
            reader = Files.newBufferedReader(path);
            return reader.readLine();
        } finally {
            if (reader != null) {                     // có thể chưa mở được
                reader.close();                       // chính dòng này cũng có thể ném
            }
        }
    }

    public static void main(String[] args) throws IOException {
        Path menu = Files.writeString(Path.of("menu.txt"), "matcha 35000\ncoffee 20000\n");
        System.out.println(firstLine(menu));
    }
}
```

**Kết quả:**

```text
matcha 35000
```

Tám dòng để đọc một dòng. Mở hai file thì phải lồng hai tầng. Và vẫn còn cái bẫy: `close()` ném lỗi thì **che mất** lỗi gốc.

---

## 2. try-with-resources

### 2.1. Cú pháp

Vẫn việc đó:

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    static String firstLine(Path path) throws IOException {
        try (BufferedReader reader = Files.newBufferedReader(path)) {
            return reader.readLine();
        }
    }

    public static void main(String[] args) throws IOException {
        Path menu = Files.writeString(Path.of("menu.txt"), "matcha 35000\ncoffee 20000\n");
        System.out.println(firstLine(menu));
    }
}
```

**Kết quả:**

```text
matcha 35000
```

Tài nguyên khai báo trong **ngoặc tròn** sau `try`. Ra khỏi khối bằng cách nào cũng vậy, chạy hết, `return`, hay ném lỗi, Java đều tự gọi `close()`. Không cần `finally`, không cần kiểm tra `null`.

### 2.2. Lớp của bạn cũng dùng được

Chỉ cần cài đặt `AutoCloseable`, một interface có đúng một phương thức là `close()`:

```java
class Room implements AutoCloseable {
    private final String name;

    Room(String name) {
        this.name = name;
        System.out.println("open  " + name);
    }

    void sleep() {
        System.out.println("sleep in " + name);
    }

    @Override
    public void close() {                       // không khai báo throws, nên nơi dùng khỏi phải bắt
        System.out.println("close " + name);
    }
}

public class Main {
    public static void main(String[] args) {
        try (Room room = new Room("101")) {
            room.sleep();
        }
        System.out.println("---");
        try (Room room = new Room("102")) {
            room.sleep();
            throw new IllegalStateException("fire alarm");
        } catch (IllegalStateException e) {
            System.out.println("caught " + e.getMessage());
        } finally {
            System.out.println("finally");
        }
    }
}
```

**Kết quả:**

```text
open  101
sleep in 101
close 101
---
open  102
sleep in 102
close 102
caught fire alarm
finally
```

Nhìn kỹ thứ tự ở phòng 102: **`close` chạy trước `catch`**. Vì vậy trong `catch` và `finally`, tài nguyên đã đóng rồi, và biến `room` cũng không dùng được nữa.

![Thứ tự: mở, làm việc, close, rồi mới tới catch và finally](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/05-order.png)

Sửa lại cái hồ kết nối ở mục 1.1 theo cách này thì không bao giờ cạn nữa. Đó là bài tập 12.2.

### 2.3. Nhiều tài nguyên, đóng ngược thứ tự

```java
class Thing implements AutoCloseable {
    private final String name;

    Thing(String name) {
        this.name = name;
        System.out.println("open  " + name);
    }

    @Override
    public void close() {
        System.out.println("close " + name);
    }
}

public class Main {
    public static void main(String[] args) {
        try (Thing connection = new Thing("connection");
             Thing statement = new Thing("statement");
             Thing result = new Thing("result")) {
            System.out.println("read data");
        }
    }
}
```

**Kết quả:**

```text
open  connection
open  statement
open  result
read data
close result
close statement
close connection
```

Cách nhau bằng dấu **chấm phẩy**. Mở sau thì đóng trước, như mặc áo trong rồi áo ngoài, lúc cởi phải cởi áo ngoài trước. Rất hợp lý, vì cái mở sau thường **dựa vào** cái mở trước.

### 2.4. Mở nửa chừng thì hỏng

```java
class Thing implements AutoCloseable {
    private final String name;

    Thing(String name, boolean broken) {
        if (broken) {
            throw new IllegalStateException("cannot open " + name);
        }
        this.name = name;
        System.out.println("open  " + name);
    }

    @Override
    public void close() {
        System.out.println("close " + name);
    }
}

public class Main {
    public static void main(String[] args) {
        try (Thing a = new Thing("A", false);
             Thing b = new Thing("B", true);
             Thing c = new Thing("C", false)) {
            System.out.println("never here");
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
open  A
close A
cannot open B
```

`A` đã mở nên được đóng. `B` chưa mở xong nên không có gì để đóng. `C` chưa tới lượt. Viết đúng logic này bằng `finally` tay thì rất dài, và gần như ai cũng sót.

> [!TIP]
> Vì vậy hãy khai báo **mỗi tài nguyên một biến riêng**. Viết lồng `new A(new B())` mà constructor của `A` hỏng thì `B` không có tên, không ai đóng nó.

Từ Java 9, biến đã khai báo sẵn cũng dùng được, miễn là không gán lại: `try (reader) { ... }`.

---

## 3. Không còn mất lỗi gốc

Nhắc lại bẫy ở [bài 2, mục 4.3](./02-try-catch-finally.md#43-ném-trong-finally-che-mất-lỗi-gốc): thân `try` ném lỗi A, `finally` ném lỗi B, và chỉ B sống sót. Với `try-with-resources`:

```java
class UsbDrive implements AutoCloseable {
    void copy() {
        throw new IllegalStateException("disk is full");
    }

    @Override
    public void close() {
        throw new IllegalStateException("cannot eject safely");
    }
}

public class Main {
    public static void main(String[] args) {
        try (UsbDrive usb = new UsbDrive()) {
            usb.copy();
        } catch (IllegalStateException e) {
            System.out.println("main : " + e.getMessage());
            for (Throwable t : e.getSuppressed()) {
                System.out.println("extra: " + t.getMessage());
            }
            System.out.println();
            e.printStackTrace(System.out);
        }
    }
}
```

**Kết quả:**

```text
main : disk is full
extra: cannot eject safely

java.lang.IllegalStateException: disk is full
	at UsbDrive.copy(Main.java:3)
	at Main.main(Main.java:15)
	Suppressed: java.lang.IllegalStateException: cannot eject safely
		at UsbDrive.close(Main.java:8)
		at Main.main(Main.java:14)
```

Lỗi quan trọng, "đầy ổ đĩa", vẫn là lỗi chính. Lỗi lúc đóng được **đính kèm** dưới dòng `Suppressed`. Không mất gì cả.

![Với finally, lỗi lúc đóng đè mất lỗi gốc. Với try-with-resources, lỗi gốc ở trên và lỗi lúc đóng được đính kèm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/05-suppressed.png)

| | `Caused by` | `Suppressed` |
| :--- | :--- | :--- |
| Quan hệ | Lỗi này **gây ra** lỗi kia | Lỗi này xảy ra **thêm**, trong lúc lỗi kia đang bay |
| Số lượng | Một | Nhiều |
| Lấy bằng | `getCause()` | `getSuppressed()` |
| Ai gắn | Bạn, qua constructor | Java, hoặc bạn gọi `addSuppressed` |

Còn nếu thân `try` êm mà chỉ `close()` ném thì sao? Khi đó nó là lỗi duy nhất, và được ném ra bình thường.

---

## 4. Làm việc với file

### 4.1. Đọc và ghi

```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) {
        Path in = Path.of("menu.txt");
        Path out = Path.of("cheap.txt");
        try {
            Files.writeString(in, "matcha,35000\ncoffee,20000\ntea,15000\n");

            try (BufferedReader reader = Files.newBufferedReader(in);
                 BufferedWriter writer = Files.newBufferedWriter(out)) {
                String line;
                while ((line = reader.readLine()) != null) {          // null nghĩa là hết file
                    String[] parts = line.split(",");
                    if (Integer.parseInt(parts[1]) < 30_000) {
                        writer.write(parts[0]);
                        writer.newLine();
                    }
                }
            }                                                         // cả hai file đã đóng

            System.out.print(Files.readString(out));
        } catch (IOException e) {
            System.out.println("file problem: " + e);
        }
    }
}
```

**Kết quả:**

```text
coffee
tea
```

Ở đây `try` ngoài để bắt lỗi, `try` trong để đóng file. Đọc `out` phải nằm **sau** khi `writer` đã đóng, lý do ở ngay mục dưới.

> [!NOTE]
> File nhỏ thì dùng `Files.readString`, `Files.readAllLines`, `Files.writeString`. Chúng tự mở và tự đóng, không cần `try-with-resources`.

### 4.2. Quên đóng file thì mất dữ liệu

```java
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) throws IOException {
        Path a = Path.of("forgot.txt");
        BufferedWriter forgot = Files.newBufferedWriter(a);
        forgot.write("invoice 17: 500000");                       // không close
        System.out.println("forgot.txt: " + Files.size(a) + " bytes");

        Path b = Path.of("closed.txt");
        try (BufferedWriter closed = Files.newBufferedWriter(b)) {
            closed.write("invoice 17: 500000");
        }
        System.out.println("closed.txt: " + Files.size(b) + " bytes");
    }
}
```

```console
$ java Main
forgot.txt: 0 bytes
closed.txt: 18 bytes
$ wc -c forgot.txt closed.txt
 0 forgot.txt
18 closed.txt
18 total
```

Không có lỗi nào được báo. Chương trình kết thúc êm đẹp. Nhưng file thứ nhất **rỗng**, hóa đơn 17 không tồn tại.

`BufferedWriter` gom chữ vào bộ đệm, đầy mới ghi xuống ổ đĩa, giống xe buýt đợi đủ khách. `close()` là hiệu lệnh cho chuyến cuối cùng. Không có hiệu lệnh thì khách trên xe không bao giờ tới nơi.

![Chữ nằm trong bộ đệm, chỉ khi flush hoặc close mới xuống ổ đĩa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/05-buffer.png)

---

## 5. Những gì phải đóng?

| Thứ | Quên đóng thì |
| :--- | :--- |
| File: `BufferedReader`, `BufferedWriter`, `InputStream`... | Mất dữ liệu chưa ghi, hết số file được mở |
| `Files.lines`, `Files.list`, `Files.walk` | File hoặc thư mục bị giữ. Đây là những `Stream` **phải** đóng |
| Database: `Connection`, `PreparedStatement`, `ResultSet` | Cạn hồ kết nối, ứng dụng đứng hình |
| Kết nối mạng: `Socket`, thân phản hồi HTTP | Cạn kết nối |
| `ExecutorService` | Luồng còn sống, chương trình không tắt. Từ Java 19 đặt được trong `try (...)` |
| Khóa: `Lock` | Người khác chờ mãi. `Lock` không phải `AutoCloseable`, vẫn dùng `finally` |

Khung code với database, bạn sẽ gặp trong mọi giáo trình JDBC:

```java
// minh họa, cần có database và driver mới chạy được
String sql = "SELECT title FROM books WHERE price < ?";
try (Connection connection = dataSource.getConnection();
     PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setInt(1, 50_000);
    try (ResultSet rows = statement.executeQuery()) {
        while (rows.next()) {
            System.out.println(rows.getString("title"));
        }
    }
}
```

Trong Spring Boot, `JdbcTemplate` và Spring Data JPA tự làm việc này cho bạn.

**Những gì không cần đóng:** danh sách, chuỗi, đối tượng thường (bộ dọn rác lo), và `Stream` tạo từ collection như `list.stream()`.

> [!WARNING]
> Đừng đóng `new Scanner(System.in)`. Đóng `Scanner` là đóng luôn `System.in`, và cả chương trình không đọc bàn phím được nữa. Quy tắc chung: **ai mở thì người đó đóng**. `System.in` do máy ảo mở, không phải bạn.

---

## 6. Dùng close cho việc khác

`close()` không bắt buộc phải là "đóng" thứ gì. Nó chỉ là "việc phải làm khi ra khỏi khối". Ví dụ, thụt dòng khi in báo cáo rồi tự lùi lại:

```java
class Section implements AutoCloseable {
    private static int depth = 0;

    Section(String title) {
        line("[" + title + "]");
        depth++;
    }

    static void line(String text) {
        System.out.println("  ".repeat(depth) + text);
    }

    @Override
    public void close() {
        depth--;
    }
}

public class Main {
    public static void main(String[] args) {
        try (Section shop = new Section("Shop")) {
            try (Section drinks = new Section("Drinks")) {
                Section.line("matcha 35000");
                Section.line("coffee 20000");
            }
            try (Section food = new Section("Food")) {
                Section.line("bread 15000");
            }
            Section.line("open until 22:00");
        }
        Section.line("the end");
    }
}
```

**Kết quả:**

```text
[Shop]
  [Drinks]
    matcha 35000
    coffee 20000
  [Food]
    bread 15000
  open until 22:00
the end
```

Bất cứ cặp việc nào đi đôi, **bắt đầu và kết thúc**, đều hợp với cách này: đo thời gian, đổi cấu hình tạm rồi trả lại, bật rồi tắt vòng quay "đang tải".

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. AutoCloseable và Closeable

| | `AutoCloseable` | `Closeable` |
| :--- | :--- | :--- |
| Ở đâu | `java.lang`, từ Java 7 | `java.io`, từ Java 5 |
| `close()` khai báo | `throws Exception` | `throws IOException` |
| Gọi `close()` hai lần | Nên không sao, nhưng không bắt buộc | **Bắt buộc** lần thứ hai không gây gì |
| Quan hệ | Cha | Con |

Lớp của bạn thì cài `AutoCloseable`, và khi ghi đè `close()` hãy **bỏ `throws`** hoặc ghi loại cụ thể. Giữ nguyên `throws Exception` là ép mọi nơi dùng phải `catch (Exception e)`.

### 7.2. Tài nguyên là null

```java
public class Main {
    static AutoCloseable find(boolean exists) {
        return exists ? () -> System.out.println("closed") : null;
    }

    public static void main(String[] args) throws Exception {
        try (AutoCloseable a = find(true); AutoCloseable b = find(false)) {
            System.out.println("b is " + b);
        }
        System.out.println("no exception");
    }
}
```

**Kết quả:**

```text
b is null
closed
no exception
```

Tài nguyên `null` thì Java bỏ qua, không gọi `close()`, không ném gì. Ví dụ này cũng cho thấy `AutoCloseable` chỉ có một phương thức, nên viết bằng [lambda](../oop/08-interface.md#7-functional-interface-và-lambda) được.

### 7.3. Trình biên dịch viết hộ những gì?

`try (R r = open()) { use(r); }` được dịch thành gần như thế này:

```java
R r = open();
Throwable primary = null;
try {
    use(r);
} catch (Throwable t) {
    primary = t;
    throw t;
} finally {
    if (r != null) {
        if (primary != null) {
            try {
                r.close();
            } catch (Throwable extra) {
                primary.addSuppressed(extra);      // đính kèm, không che
            }
        } else {
            r.close();
        }
    }
}
```

Nhìn đoạn này là hiểu hết: vì sao `null` không sao, vì sao `close` chạy trước `catch` của bạn, và `Suppressed` từ đâu ra. Đây cũng là đoạn mà bạn **đáng lẽ phải tự viết** nếu không có cú pháp này.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. return và close, ai trước?

```java
public class Main {
    static String work() {
        try (AutoCloseable a = () -> System.out.print("close ")) {
            System.out.print("work ");
            return "done";
        } catch (Exception e) {
            return "error";
        } finally {
            System.out.print("finally ");
        }
    }

    public static void main(String[] args) {
        System.out.println(work());
    }
}
```

**Kết quả:**

```text
work close finally done
```

Giá trị `done` được chuẩn bị, rồi `close`, rồi `finally`, rồi mới thật sự trả về.

### 8.2. Chỉ close hỏng

```java
public class Main {
    public static void main(String[] args) {
        try (AutoCloseable a = () -> { throw new IllegalStateException("A"); };
             AutoCloseable b = () -> { throw new IllegalStateException("B"); }) {
            System.out.println("body is fine");
        } catch (Exception e) {
            System.out.println(e.getMessage() + ", suppressed: " + e.getSuppressed().length
                    + " (" + e.getSuppressed()[0].getMessage() + ")");
        }
    }
}
```

**Kết quả:**

```text
body is fine
B, suppressed: 1 (A)
```

Đóng ngược thứ tự nên `B` hỏng trước, trở thành lỗi chính. `A` hỏng sau, được đính kèm. Để ý: dù `B` hỏng lúc đóng, `A` **vẫn được đóng**.

### 8.3. Hai lần close

```java
class Ticket implements AutoCloseable {
    private int closed = 0;

    @Override
    public void close() {
        closed++;
        System.out.println("close #" + closed);
    }
}

public class Main {
    public static void main(String[] args) {
        try (Ticket t = new Ticket()) {
            System.out.println("using");
            t.close();
        }
    }
}
```

**Kết quả:**

```text
using
close #1
close #2
```

Bạn đã tự gọi `close()` trong thân, Java vẫn gọi thêm lần nữa. Vì vậy `close()` nên viết sao cho gọi hai lần cũng không sao, ví dụ nhớ lại "đã đóng rồi" bằng một biến `boolean`.

---

## 9. Ví dụ tổng hợp: báo cáo doanh thu từ file

Đọc file bán hàng, bỏ qua dòng hỏng, ghi hai file: báo cáo và danh sách lỗi. File không có thì báo tử tế. Cả ba file đều phải được đóng trong mọi tình huống.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.PrintWriter;
import java.nio.file.Files;
import java.nio.file.NoSuchFileException;
import java.nio.file.Path;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    static void buildReport(Path sales, Path report, Path errors) throws IOException {
        Map<String, Integer> totals = new TreeMap<>();
        int lineNumber = 0;

        try (BufferedReader reader = Files.newBufferedReader(sales);
             PrintWriter bad = new PrintWriter(Files.newBufferedWriter(errors))) {
            String line;
            while ((line = reader.readLine()) != null) {
                lineNumber++;
                try {
                    String[] parts = line.split(",");
                    totals.merge(parts[0], Integer.parseInt(parts[1]) * Integer.parseInt(parts[2]), Integer::sum);
                } catch (NumberFormatException | ArrayIndexOutOfBoundsException e) {
                    bad.println("line " + lineNumber + " \"" + line + "\": " + e.getMessage());
                }
            }
        }

        try (PrintWriter out = new PrintWriter(Files.newBufferedWriter(report))) {
            totals.forEach((name, total) -> out.printf("%-8s %,10d%n", name, total));
            out.printf("%-8s %,10d%n", "TOTAL", totals.values().stream().mapToInt(Integer::intValue).sum());
        }
    }

    public static void main(String[] args) throws IOException {
        Path sales = Path.of("sales.csv");
        Files.writeString(sales, "matcha,2,35000\ncoffee,5,20000\nmatcha,x,35000\ntea\ncoffee,1,20000\n");

        for (Path input : new Path[]{sales, Path.of("yesterday.csv")}) {
            System.out.println("== " + input);
            try {
                buildReport(input, Path.of("report.txt"), Path.of("errors.txt"));
                System.out.print(Files.readString(Path.of("report.txt")));
                System.out.print(Files.readString(Path.of("errors.txt")));
            } catch (NoSuchFileException e) {
                System.out.println("file not found: " + e.getFile());
            }
        }
    }
}
```

**Kết quả:**

```text
== sales.csv
coffee      120,000
matcha       70,000
TOTAL       190,000
line 3 "matcha,x,35000": For input string: "x"
line 4 "tea": Index 1 out of bounds for length 1
== yesterday.csv
file not found: yesterday.csv
```

Ba tầng `try`, mỗi tầng một nhiệm vụ rõ ràng:

- **Trong cùng**: bỏ qua từng dòng hỏng, ghi lại số dòng.
- **Ở giữa**: `try-with-resources`, chỉ lo đóng file. Không `catch` gì cả.
- **Ngoài cùng**, ở `main`: quyết định nói gì khi không có file.

Khi `yesterday.csv` không tồn tại, `reader` mở hỏng ngay, nên `errors.txt` **không hề bị mở** và không bị xóa nội dung. Thử đảo thứ tự hai tài nguyên xem chuyện gì xảy ra với file đó.

> [!NOTE]
> `PrintWriter` rất tiện nhưng có một tật: nó **không ném** `IOException` khi ghi hỏng, chỉ lặng lẽ ghi nhớ. Dữ liệu quan trọng thì gọi thêm `out.checkError()`, hoặc dùng `BufferedWriter`.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Gọi `close()` ở dòng cuối, không có `finally` | Có exception là bị nhảy qua. Dùng `try-with-resources` |
| 2 | Quên đóng `BufferedWriter` | File rỗng hoặc cụt, không báo lỗi |
| 3 | Đọc lại file khi chưa đóng `writer` | Chỉ thấy một phần. Đọc sau khi ra khỏi khối |
| 4 | Lồng `new A(new B())` | `A` hỏng thì `B` không ai đóng. Tách hai biến |
| 5 | Quên rằng `Files.lines` cũng phải đóng | Hết số file được mở |
| 6 | Đóng `Scanner(System.in)` | Cả chương trình mất bàn phím |
| 7 | Trả về một tài nguyên đang nằm trong `try (...)` | Người nhận được thứ đã đóng |
| 8 | Để `close()` khai báo `throws Exception` | Ép mọi nơi dùng phải bắt `Exception` |
| 9 | Dùng tài nguyên trong `catch` | Đã đóng rồi, và biến cũng không còn |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Thứ mượn thì phải trả: file, kết nối database, kết nối mạng. Quên là **rò rỉ**, ứng dụng chết từ từ.
> - `try (R r = ...) { }` tự gọi `close()` dù ra khỏi khối bằng cách nào.
> - Dùng được với mọi lớp cài **`AutoCloseable`**, kể cả lớp của bạn.
> - Thứ tự: đóng tài nguyên **trước**, rồi mới tới `catch` và `finally`. Nhiều tài nguyên thì **mở sau đóng trước**.
> - Lỗi lúc đóng được đính kèm vào lỗi chính, xem bằng `getSuppressed()`. Không còn mất lỗi gốc.
> - Mỗi tài nguyên một biến riêng, đừng lồng constructor.
> - `BufferedWriter` không đóng thì dữ liệu nằm lại trong bộ đệm, file rỗng.
> - Ai mở thì người đó đóng. Đừng đóng `System.in`.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Thứ tự mở và đóng

Không chạy máy, viết ra những gì chương trình in:

```java
class Box implements AutoCloseable {
    private final String name;

    Box(String name) {
        this.name = name;
        System.out.print("+" + name + " ");
    }

    @Override
    public void close() {
        System.out.print("-" + name + " ");
    }
}

public class Main {
    static void run(int failAt) {
        try (Box a = new Box("a"); Box b = new Box("b")) {
            if (failAt == 1) {
                throw new RuntimeException();
            }
            try (Box c = new Box("c")) {
                if (failAt == 2) {
                    throw new RuntimeException();
                }
                System.out.print("ok ");
            }
        } catch (RuntimeException e) {
            System.out.print("! ");
        }
        System.out.println();
    }

    public static void main(String[] args) {
        run(0);
        run(1);
        run(2);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Dấu `+` là mở, dấu `-` là đóng. Đóng ngược thứ tự mở, và đóng xong mới tới `catch`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
+a +b +c ok -c -b -a
+a +b -b -a !
+a +b +c -c -b -a !
```

Dù hỏng ở đâu, mỗi dấu `+` luôn có đúng một dấu `-` đi kèm. Đó là lời hứa của `try-with-resources`.

</details>

### 12.2. Vừa: Hồ kết nối không bao giờ cạn

Sửa ví dụ ở [mục 1.1](#11-mượn-mà-quên-trả): `borrow()` trả về một đối tượng `Lease` cài `AutoCloseable`, `close()` trả kết nối về hồ. Gọi `close()` hai lần cũng chỉ được trả **một** lần.

**Kết quả cần in ra:**

```text
ok 500, bad 500, free 3
after double close: free 3
```

<details>
<summary><b>Gợi ý</b></summary>

`Lease` cần biết hồ nào đã cho mượn mình. Viết nó thành lớp bên trong của `Pool` thì truy cập được `free`. Dùng một biến `boolean returned` để chống trả hai lần.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Pool {
    private int free;

    Pool(int size) {
        this.free = size;
    }

    Lease borrow() {
        if (free == 0) {
            throw new IllegalStateException("no free connection");
        }
        free--;
        return new Lease();
    }

    int getFree() {
        return free;
    }

    class Lease implements AutoCloseable {
        private boolean returned = false;

        @Override
        public void close() {
            if (!returned) {
                returned = true;
                free++;
            }
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Pool pool = new Pool(3);
        int ok = 0;
        int bad = 0;
        for (int i = 0; i < 1000; i++) {
            try (Pool.Lease lease = pool.borrow()) {
                Integer.parseInt(i % 2 == 0 ? "1" : "x");
                ok++;
            } catch (NumberFormatException e) {
                bad++;
            }
        }
        System.out.println("ok " + ok + ", bad " + bad + ", free " + pool.getFree());

        Pool.Lease lease = pool.borrow();
        lease.close();
        lease.close();
        System.out.println("after double close: free " + pool.getFree());
    }
}
```

500 lần hỏng mà hồ vẫn đủ 3 kết nối. Các thư viện hồ kết nối thật như HikariCP cũng làm đúng kiểu này: `connection.close()` không đóng thật, mà **trả về hồ**.

</details>

### 12.3. Khó: Ghi file kiểu "được ăn cả, ngã về không"

Đang ghi dở mà hỏng thì file cũ bị cắt cụt, mất cả dữ liệu cũ lẫn mới. Viết lớp `SafeWriter` cài `AutoCloseable`: ghi vào file tạm, chỉ khi người dùng gọi `commit()` thì lúc đóng mới **đổi tên** file tạm thành file thật. Không `commit()` thì xóa file tạm, file cũ còn nguyên.

**Kết quả cần in ra:**

```text
[price 100, price 200]
failed: For input string: "oops"
[price 100, price 200]
temp file left: false
```

<details>
<summary><b>Gợi ý</b></summary>

Dùng `Files.move(temp, target, StandardCopyOption.REPLACE_EXISTING)` và `Files.deleteIfExists(temp)`. Trong `close()` của bạn, phải đóng `BufferedWriter` **trước** khi đổi tên.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;
import java.util.List;

class SafeWriter implements AutoCloseable {
    private final Path target;
    private final Path temp;
    private final BufferedWriter writer;
    private boolean committed = false;

    SafeWriter(Path target) throws IOException {
        this.target = target;
        this.temp = Path.of(target + ".tmp");
        this.writer = Files.newBufferedWriter(temp);
    }

    void line(String text) throws IOException {
        writer.write(text);
        writer.newLine();
    }

    void commit() {
        committed = true;
    }

    @Override
    public void close() throws IOException {
        try {
            writer.close();
            if (committed) {
                Files.move(temp, target, StandardCopyOption.REPLACE_EXISTING);
            }
        } finally {
            Files.deleteIfExists(temp);
        }
    }
}

public class Main {
    static void save(Path file, List<String> prices) throws IOException {
        try (SafeWriter out = new SafeWriter(file)) {
            for (String p : prices) {
                out.line("price " + Integer.parseInt(p));
            }
            out.commit();                                    // dòng cuối cùng của thân try
        }
    }

    public static void main(String[] args) throws IOException {
        Path file = Path.of("prices.txt");
        save(file, List.of("100", "200"));
        System.out.println(Files.readAllLines(file));
        try {
            save(file, List.of("999", "oops", "888"));
        } catch (NumberFormatException e) {
            System.out.println("failed: " + e.getMessage());
        }
        System.out.println(Files.readAllLines(file));
        System.out.println("temp file left: " + Files.exists(Path.of("prices.txt.tmp")));
    }
}
```

Có lỗi thì chương trình không bao giờ tới dòng `commit()`, nên file cũ được giữ. Bạn vừa tự viết một **transaction** thu nhỏ, cùng ý tưởng với [ACID](../../database/sql/09-acid.md) trong database.

</details>

---

## 13. Câu hỏi ôn tập

### Vì sao phải đóng

<details>
<summary><b>Câu 1:</b> Tài nguyên là gì? Kể vài ví dụ.</summary>

Thứ phải mượn từ bên ngoài và trả lại sau khi dùng: file, kết nối database, kết nối mạng.

</details>

<details>
<summary><b>Câu 2:</b> Rò rỉ tài nguyên là gì?</summary>

Mở mà không đóng, lặp lại nhiều lần tới khi cạn và ứng dụng không mở thêm được.

</details>

<details>
<summary><b>Câu 3:</b> Bộ dọn rác có đóng file giúp bạn không?</summary>

Đừng trông vào nó. Bộ dọn rác lo bộ nhớ, và không hứa chạy lúc nào. File và kết nối phải tự đóng.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao gọi <code>close()</code> ở cuối hàm là chưa đủ?</summary>

Vì exception hoặc `return` ở giữa sẽ nhảy qua dòng đó. Tài nguyên bị bỏ lại ở trạng thái mở. Chạy vài nghìn lần là gặp `Too many open files`.

</details>

<details>
<summary><b>Câu 5:</b> Quên đóng <code>BufferedWriter</code> thì hậu quả là gì?</summary>

Phần còn trong bộ đệm không được ghi xuống, file có thể rỗng hoặc cụt mà không có lỗi nào.

</details>

### Cú pháp

<details>
<summary><b>Câu 6:</b> <code>try-with-resources</code> làm gì?</summary>

Tự gọi `close()` cho các tài nguyên khai báo trong ngoặc tròn, dù khối kết thúc bằng cách nào.

</details>

<details>
<summary><b>Câu 7:</b> Điều kiện để một lớp dùng được trong đó là gì?</summary>

Cài đặt interface `AutoCloseable`, hoặc con của nó là `Closeable`.

</details>

<details>
<summary><b>Câu 8:</b> Có bắt buộc phải có <code>catch</code> hay <code>finally</code> không?</summary>

Không. `try (...) { }` đứng một mình là hợp lệ. Exception nếu có sẽ đi lên hàm gọi, sau khi `close()` đã chạy.

</details>

<details>
<summary><b>Câu 9:</b> <code>close()</code> chạy trước hay sau <code>catch</code>?</summary>

Trước. Vào tới `catch` thì tài nguyên đã đóng. Vì vậy trong `catch` không dùng lại được tài nguyên, và tên biến của nó cũng không còn trong phạm vi.

</details>

<details>
<summary><b>Câu 10:</b> Nhiều tài nguyên thì đóng theo thứ tự nào?</summary>

Ngược với thứ tự mở, vì cái mở sau thường dựa vào cái mở trước.

</details>

<details>
<summary><b>Câu 11:</b> Có hai tài nguyên, cái thứ hai mở hỏng thì cái thứ nhất có được đóng không?</summary>

Có. Cái đã mở xong luôn được đóng. Đây là chỗ code viết tay hay làm sai nhất, vì phải lồng hai khối `try` mới đúng.

</details>

<details>
<summary><b>Câu 12:</b> Có dùng được biến đã khai báo từ trước không?</summary>

Có, từ Java 9, miễn là biến không bị gán lại: `try (reader) { ... }`.

</details>

<details>
<summary><b>Câu 13:</b> Tài nguyên là <code>null</code> thì sao?</summary>

Java bỏ qua, không gọi `close()` và không ném lỗi. Nhưng bên trong thân mà gọi phương thức trên nó thì vẫn bị `NullPointerException`.

</details>

### Lỗi bị nén

<details>
<summary><b>Câu 14:</b> Thân <code>try</code> ném A, <code>close()</code> ném B. Bên ngoài nhận gì?</summary>

Nhận A, còn B được đính kèm trong `getSuppressed()`. Khi in stack trace, bạn thấy B ở dòng `Suppressed:`. Nhờ vậy không lỗi nào bị giấu đi.

</details>

<details>
<summary><b>Câu 15:</b> Khác với <code>finally</code> viết tay ở chỗ nào?</summary>

Với `finally` viết tay, B đè mất A, và ta không biết nguyên nhân thật.

</details>

<details>
<summary><b>Câu 16:</b> <code>Suppressed</code> khác <code>Caused by</code> thế nào?</summary>

`Caused by` là nguyên nhân gây ra. `Suppressed` là lỗi xảy ra thêm trong lúc đang dọn dẹp.

</details>

<details>
<summary><b>Câu 17:</b> Chỉ <code>close()</code> ném lỗi, thân <code>try</code> êm thì sao?</summary>

Lỗi của `close()` được ném ra bình thường. Vì vậy một khối trông như đã làm xong vẫn có thể ném lỗi ở dấu `}`. Với file đang ghi thì đây là tin quan trọng: dữ liệu có thể chưa xuống đĩa.

</details>

<details>
<summary><b>Câu 18:</b> Tự đính kèm một exception vào exception khác bằng gì?</summary>

Gọi `addSuppressed(...)`. Ví dụ `first.addSuppressed(second); throw first;`. Hay dùng khi phải dọn nhiều thứ và muốn giữ lại mọi lỗi.

</details>

### Tự viết

<details>
<summary><b>Câu 19:</b> <code>AutoCloseable</code> khác <code>Closeable</code> thế nào?</summary>

`Closeable` là con, `close()` của nó chỉ ném `IOException` và phải gọi nhiều lần được. `AutoCloseable` tổng quát hơn, khai báo `throws Exception`.

</details>

<details>
<summary><b>Câu 20:</b> Khi tự viết <code>close()</code>, vì sao nên bỏ <code>throws Exception</code>?</summary>

Để nơi dùng không bị ép bắt `Exception`. Phương thức ghi đè được phép ném ít hơn lớp cha. Viết `public void close()` là đủ.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao <code>close()</code> nên chịu được việc gọi hai lần?</summary>

Vì người dùng có thể tự gọi trong thân, rồi Java gọi thêm lần nữa.

</details>

<details>
<summary><b>Câu 22:</b> Ngoài việc đóng, <code>close()</code> còn dùng làm gì?</summary>

Bất cứ việc gì phải làm khi ra khỏi khối: dừng đồng hồ đo, trả lại cấu hình cũ, trả kết nối về hồ.

</details>

<details>
<summary><b>Câu 23:</b> <code>connection.close()</code> với hồ kết nối có đóng thật không?</summary>

Không. Nó trả kết nối về hồ để người khác dùng. Hồ (ví dụ HikariCP) đưa cho bạn một lớp vỏ bọc kết nối thật. Quên `close()` thì kết nối không về hồ, và sau chừng 10 lần là ứng dụng đứng.

</details>

### Áp dụng

<details>
<summary><b>Câu 24:</b> <code>Files.lines(path)</code> có cần đóng không?</summary>

Có, vì `Stream` này giữ file đang mở. Tương tự với `Files.walk`, `Files.list`, `Files.find`.

</details>

<details>
<summary><b>Câu 25:</b> <code>list.stream()</code> có cần đóng không?</summary>

Không, nó không giữ tài nguyên nào bên ngoài. `Stream` cũng có phương thức `close()`, nhưng chỉ có ý nghĩa với stream mở từ file hay mạng.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không nên đóng <code>Scanner(System.in)</code>?</summary>

Vì nó đóng luôn `System.in`, sau đó không nơi nào đọc bàn phím được nữa.

</details>

<details>
<summary><b>Câu 27:</b> <code>Files.readString</code> có cần <code>try-with-resources</code> không?</summary>

Không, nó tự mở và tự đóng. Đổi lại, nó đọc cả file vào bộ nhớ, nên chỉ hợp với file nhỏ.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao không nên viết <code>new BufferedReader(new FileReader(f))</code> thành một biến duy nhất?</summary>

Nếu constructor bên ngoài hỏng thì đối tượng bên trong đã mở nhưng không có biến nào để đóng.

</details>

<details>
<summary><b>Câu 29:</b> Có nên trả về tài nguyên đang khai báo trong <code>try (...)</code> không?</summary>

Không. Nó đã bị đóng trước khi người gọi nhận được. Muốn người gọi tự quản lý thì mở tài nguyên rồi trả về mà không đặt trong `try (...)`, và ghi rõ trong tài liệu là phải đóng.

</details>

<details>
<summary><b>Câu 30:</b> <code>Lock</code> có dùng được trong <code>try-with-resources</code> không?</summary>

Không trực tiếp, vì nó không phải `AutoCloseable`. Dùng `lock()` rồi `try/finally` với `unlock()`.

</details>

---

| [« Bài 4: Tự tạo exception](./04-custom-exceptions.md) | [Về đầu trang](#bài-5-tự-động-đóng-try-with-resources) | [Bài 6: Quy tắc thực tế »](./06-best-practices.md) |
| :--- | :---: | ---: |
