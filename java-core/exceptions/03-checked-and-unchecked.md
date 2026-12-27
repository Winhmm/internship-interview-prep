# Bài 3: Bắt buộc hay tùy bạn (Checked và Unchecked)

> **Java Core · Exceptions · Bài 3/6**
>
> Bạn gọi `Integer.parseInt` thì Java im lặng. Bạn gọi `Thread.sleep` thì Java gạch đỏ, bắt viết `try/catch` mới cho chạy. Vì sao có lỗi phải xử lý, có lỗi lại không? Đây là câu hỏi phỏng vấn số một về exception, và cũng là chỗ nhiều người trả lời thuộc lòng mà không hiểu. Bài này giải thích từ gốc: ai có thể tránh được lỗi đó, lập trình viên hay không ai cả?

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt `throw` và `throws`
- [x] Phân biệt checked và unchecked, giải thích được **lý do** chia làm hai
- [x] Đọc và sửa lỗi `unreported exception`
- [x] Quyết định khi nào bắt, khi nào khai báo `throws`
- [x] Chặn dữ liệu xấu ngay ở cửa hàm (fail fast)
- [x] Trả lời các câu hỏi về `throws` khi kế thừa, khi dùng lambda, và về `@Transactional`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Checked và unchecked))
    Hai từ khóa
      throw là hành động
      throws là lời cảnh báo
    Checked
      Trình biên dịch bắt xử lý
      Chuyện bên ngoài
      IOException
    Unchecked
      RuntimeException và Error
      Thường do code sai
    Hai lựa chọn
      Bắt
      Khai báo throws
    Kế thừa
      Con không được hứa tệ hơn cha
    Fail fast
      Kiểm tra ở cửa
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hai chuyện ở sân bay: **bão** (không ai tránh được, hãng phải báo trước) và **quên hộ chiếu** (lỗi của bạn, không ai phải báo trước). Đó là checked và unchecked.
> 2. Khi dạy, đọc to từng tình huống: "file bị xóa", "chia cho 0", "mạng đứt", "vượt chỉ số mảng". Cả lớp giơ tay trái nếu là bão, tay phải nếu là quên hộ chiếu.
> 3. Phân biệt `throw` và `throws` bằng chữ **s**: `throws` nằm ở chữ ký hàm, có thể liệt kê **nhiều** loại.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1](./01-overview.md) (nhất là [cây gia đình](./01-overview.md#4-cây-gia-đình-của-exception)) và [Bài 2](./02-try-catch-finally.md). Mục 6 cần [Ghi đè phương thức](../oop/04-method-overriding.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [throw và throws](#1-throw-và-throws)
2. [Checked và unchecked](#2-checked-và-unchecked)
3. [Vì sao phải chia làm hai?](#3-vì-sao-phải-chia-làm-hai)
4. [throws lan đi thế nào?](#4-throws-lan-đi-thế-nào)
5. [Chặn ngay ở cửa (fail fast)](#5-chặn-ngay-ở-cửa-fail-fast)
6. [throws và kế thừa](#6-throws-và-kế-thừa)
7. [Checked exception và lambda](#7-checked-exception-và-lambda)
8. [Vì sao Spring gần như chỉ dùng unchecked?](#8-vì-sao-spring-gần-như-chỉ-dùng-unchecked)
9. [Những chi tiết hay bị hỏi](#9-những-chi-tiết-hay-bị-hỏi)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Ví dụ tổng hợp: chuyển khoản](#11-ví-dụ-tổng-hợp-chuyển-khoản)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn đặt vé máy bay đi Đà Nẵng. Có hai loại chuyện có thể làm hỏng chuyến đi:

**Chuyện thứ nhất: bão.** Bạn chuẩn bị kỹ tới đâu cũng không cản được bão. Vì vậy hãng bay **buộc phải nói trước**, và bạn phải ký xác nhận: *"Chuyến bay có thể bị hoãn do thời tiết. Quý khách đồng ý chứ?"* Chưa ký thì chưa xuất vé. Bạn có hai cách: tự lên phương án dự phòng, hoặc nói lại với người đang chờ đón mình: *"Có thể em tới trễ, anh tự tính nhé."*

**Chuyện thứ hai: bạn quên giấy tờ ở nhà.** Hãng không bắt ai ký tờ "tôi có thể quên giấy tờ". Vì chuyện này **tránh được**, chỉ cần kiểm tra túi trước khi đi. Nếu mọi thứ có thể quên đều phải ký thì tờ giấy dài cả trăm trang.

Java cũng chia như vậy:

- **Checked exception** là bão. Trình biên dịch bắt bạn "ký": hoặc xử lý bằng `catch`, hoặc báo lại bằng `throws`.
- **Unchecked exception** là quên giấy tờ. Không ai bắt ký. Cách xử lý đúng là **viết code cẩn thận hơn**.

![Bão là checked, hãng phải báo trước và khách phải ký. Quên giấy tờ là unchecked, tự kiểm tra là tránh được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`throw`** | Ném một exception ngay lúc này | "Chuyến bay bị hủy!" |
| **`throws`** | Ghi ở chữ ký hàm: "hàm này có thể ném loại đó" | Dòng cảnh báo in trên vé |
| **Checked** | Loại mà trình biên dịch bắt phải xử lý | Bão, phải ký xác nhận |
| **Unchecked** | Loại không bắt buộc | Quên giấy tờ |
| **Khai báo (declare)** | Viết `throws` để đẩy việc xử lý lên người gọi | "Anh tự tính nhé" |
| **Bọc (wrap)** | Bắt loại này, ném loại khác, giữ cái cũ làm nguyên nhân | Bỏ thư vào phong bì mới |
| **Fail fast** | Thấy sai thì dừng ngay ở cửa | Kiểm tra giấy tờ trước khi lên máy bay |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Phân biệt hai loại và sửa được lỗi biên dịch |
| **Lần hai** | 4, 5, 6.1, 11 | Chọn đúng giữa bắt và khai báo, viết hàm biết tự bảo vệ |
| **Khi ôn phỏng vấn** | 6.2, 7, 8, 9, 10 | Trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. throw và throws

### 1.1. Một chữ s, hai việc khác nhau

```java
import java.io.IOException;

public class Main {
    static String download(String url) throws IOException {      // cảnh báo: hàm này có thể ném IOException
        if (!url.startsWith("https://")) {
            throw new IOException("cannot connect to " + url);   // hành động: ném ngay
        }
        return "content of " + url;
    }

    public static void main(String[] args) {
        for (String url : new String[]{"https://hcmue.edu.vn", "ftp://old-server"}) {
            try {
                System.out.println(download(url));
            } catch (IOException e) {
                System.out.println("offline mode: " + e.getMessage());
            }
        }
    }
}
```

**Kết quả:**

```text
content of https://hcmue.edu.vn
offline mode: cannot connect to ftp://old-server
```

| | `throw` | `throws` |
| :--- | :--- | :--- |
| Là gì | Một **hành động** | Một **lời cảnh báo** |
| Nằm ở đâu | Trong thân hàm | Ở chữ ký hàm, sau dấu `)` |
| Theo sau là | Một **đối tượng**: `new IOException(...)` | Tên **lớp**, có thể nhiều: `IOException, SQLException` |
| Chạy tới đó thì | Hàm dừng ngay | Không có gì xảy ra |

`throws` không ném gì cả. Nó chỉ nói: "ai gọi tôi thì hãy chuẩn bị".

### 1.2. Sau throw không còn gì

```java
public class Main {
    static int half(int n) {
        if (n % 2 != 0) {
            throw new IllegalArgumentException("odd number: " + n);
            System.out.println("rounding down");
        }
        return n / 2;
    }

    public static void main(String[] args) {
        System.out.println(half(10));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:5: error: unreachable statement
            System.out.println("rounding down");
            ^
```

`throw` kết thúc hàm giống `return`, nên câu lệnh đứng ngay sau nó không bao giờ tới lượt. Java gọi đó là **unreachable statement** và không cho biên dịch.

---

## 2. Checked và unchecked

### 2.1. Khi trình biên dịch bắt bạn ký

```java
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) {
        String text = Files.readString(Path.of("menu.txt"));
        System.out.println(text);
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:6: error: unreported exception IOException; must be caught or declared to be thrown
        String text = Files.readString(Path.of("menu.txt"));
                                      ^
```

Dịch ra: *"có một `IOException` chưa ai lo: phải bắt nó, hoặc khai báo là sẽ ném"*. Chương trình **chưa hề chạy**, file có tồn tại hay không cũng chưa biết. Java chỉ nhìn chữ ký của `readString`, thấy ghi `throws IOException`, và yêu cầu bạn tỏ thái độ.

### 2.2. Hai cách ký

**Cách 1: bắt lấy.** Dùng khi bạn biết phải làm gì.

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    static String readMenu() {
        try {
            return Files.readString(Path.of("menu.txt"));
        } catch (IOException e) {
            System.out.println("(no menu file, use the default menu)");
            return "matcha 35000";
        }
    }

    public static void main(String[] args) {
        System.out.println(readMenu());
    }
}
```

**Kết quả:**

```text
(no menu file, use the default menu)
matcha 35000
```

**Cách 2: khai báo.** Dùng khi bạn không biết phải làm gì, và người gọi mới là người quyết định.

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    static String readMenu() throws IOException {
        return Files.readString(Path.of("menu.txt"));
    }

    public static void main(String[] args) {
        try {
            System.out.println(readMenu());
        } catch (IOException e) {
            System.out.println("Cannot open the shop today: " + e);
        }
    }
}
```

**Kết quả:**

```text
Cannot open the shop today: java.nio.file.NoSuchFileException: menu.txt
```

![Hai cách trả lời trình biên dịch: catch để tự lo, hoặc throws để người gọi lo](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/03-catch-or-declare.png)

> [!WARNING]
> Có một cách "ký" thứ ba mà người mới rất hay làm vì IntelliJ gợi ý sẵn: bắt rồi để trống, hoặc chỉ `e.printStackTrace()`. Gạch đỏ biến mất, nhưng chương trình chạy tiếp như thể file đã đọc xong. Đó là ký cho có.

### 2.3. Loại không cần ký

```java
public class Main {
    static int price(String text) {              // không cần throws
        return Integer.parseInt(text);           // không cần try/catch
    }

    public static void main(String[] args) {
        System.out.println(price("35000"));
    }
}
```

**Kết quả:**

```text
35000
```

`parseInt` cũng có thể ném `NumberFormatException`, nhưng trình biên dịch không đòi hỏi gì. Vì đó là loại unchecked.

### 2.4. Nhìn vào đâu để biết?

Chỉ nhìn **tổ tiên** của nó:

![Cây Throwable tô hai màu: nhánh Error và RuntimeException là unchecked, phần còn lại là checked](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/03-tree.png)

> **Là `RuntimeException`, `Error`, hoặc con cháu của hai lớp đó thì unchecked. Còn lại đều là checked.**

| Checked | Unchecked |
| :--- | :--- |
| `IOException`, `FileNotFoundException` | `NullPointerException` |
| `SQLException` | `IllegalArgumentException`, `NumberFormatException` |
| `InterruptedException` | `IllegalStateException` |
| `ClassNotFoundException` | `IndexOutOfBoundsException` |
| `TimeoutException`, `ExecutionException` | `ArithmeticException`, `ClassCastException` |
| Chính `Exception` | `StackOverflowError`, `OutOfMemoryError` |

> [!NOTE]
> Tên gọi này dễ gây hiểu lầm. Checked **không** có nghĩa là "xảy ra lúc biên dịch". Mọi exception đều xảy ra **lúc chạy**. Checked nghĩa là "được **kiểm tra** lúc biên dịch xem bạn đã chuẩn bị chưa".

### 2.5. Bắt một loại không thể xảy ra

```java
import java.io.IOException;

public class Main {
    public static void main(String[] args) {
        try {
            System.out.println("no file here");
        } catch (IOException e) {
            System.out.println("never");
        }
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: exception IOException is never thrown in body of corresponding try statement
        } catch (IOException e) {
          ^
```

Với checked, trình biên dịch biết chắc trong `try` không có gì ném `IOException`, nên bắt là thừa. Với `RuntimeException` thì nó không bao giờ biết chắc, nên luôn cho bắt. `catch (Exception e)` cũng luôn được phép, vì `Exception` bao gồm cả nhánh unchecked.

---

## 3. Vì sao phải chia làm hai?

Câu hỏi để phân biệt là: **viết code hoàn hảo thì có tránh được lỗi này không?**

| Tình huống | Code hoàn hảo tránh được không? | Loại | Cách xử lý đúng |
| :--- | :---: | :--- | :--- |
| File bị người khác xóa mất | Không | Checked | Có phương án dự phòng |
| Mạng đứt giữa chừng | Không | Checked | Thử lại, hoặc báo người dùng |
| Vượt chỉ số mảng | Có | Unchecked | Sửa vòng lặp |
| Gọi phương thức trên `null` | Có | Unchecked | Sửa chỗ quên gán |
| Đưa số lượng âm | Có | Unchecked | Kiểm tra trước khi gọi |

Vậy nên:

- Gặp checked, hãy hỏi: *"Chuyện này sẽ xảy ra một ngày nào đó. Lúc đó làm gì?"*
- Gặp unchecked, hãy hỏi: *"Mình viết sai chỗ nào?"* Bọc `try/catch` quanh một `NullPointerException` là dán băng keo lên ống nước vỡ.

Thử tưởng tượng nếu `NullPointerException` là checked: mỗi dấu chấm trong chương trình đều phải nằm trong `try`. Không ai đọc nổi.

---

## 4. throws lan đi thế nào?

Mỗi hàm trên đường đi đều phải tỏ thái độ, cho tới khi có người bắt:

```java
import java.io.IOException;

public class Main {
    static String readFile(String name) throws IOException {
        throw new IOException(name + " not found");
    }

    static String loadMenu() throws IOException {         // không lo được, báo tiếp
        return readFile("menu.txt");
    }

    static void openShop() {                              // lo được, nên không cần throws nữa
        try {
            System.out.println(loadMenu());
        } catch (IOException e) {
            System.out.println("Open with the paper menu. Reason: " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        openShop();
    }
}
```

**Kết quả:**

```text
Open with the paper menu. Reason: menu.txt not found
```

**Bắt hay khai báo?** Hỏi: *"Ở đây mình có đủ thông tin để quyết định không?"*

- `readFile` chỉ biết "không có file". Nó không biết file này quan trọng tới đâu. Khai báo.
- `openShop` biết là có thực đơn giấy. Bắt.

Viết `throws Exception` cho nhanh thì sao? Chạy được, nhưng giống như dán lên vé dòng chữ "có thể xảy ra **chuyện gì đó**". Người gọi buộc phải `catch (Exception e)`, và lẫn lộn tất cả. Chỉ nên dùng trong bài tập nhỏ hoặc hàm test.

---

## 5. Chặn ngay ở cửa (fail fast)

Unchecked exception có công dụng tuyệt vời: biến một lỗi khó tìm thành một lỗi **dễ tìm**. So sánh hai lớp:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

class LooseCart {
    private final List<String> items = new ArrayList<>();

    void add(String item) {
        items.add(item);                                         // nhận cả null
    }

    int totalLength() {
        int n = 0;
        for (String s : items) {
            n += s.length();                                     // nổ ở đây, rất lâu sau đó
        }
        return n;
    }
}

class StrictCart {
    private final List<String> items = new ArrayList<>();

    void add(String item) {
        items.add(Objects.requireNonNull(item, "item must not be null"));
    }
}

public class Main {
    public static void main(String[] args) {
        LooseCart loose = new LooseCart();
        loose.add("pen");
        loose.add(null);                                         // thủ phạm
        System.out.println("loose: added");
        try {
            loose.totalLength();
        } catch (NullPointerException e) {
            System.out.println("loose : blames " + e.getStackTrace()[0].getMethodName());
        }

        try {
            new StrictCart().add(null);
        } catch (NullPointerException e) {
            System.out.println("strict: blames " + e.getStackTrace()[1].getMethodName() + ", " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
loose: added
loose : blames totalLength
strict: blames add, item must not be null
```

Giỏ dễ dãi nhận `null` rồi nổ ở `totalLength`, một hàm **hoàn toàn vô tội**. Trong dự án thật, hai chỗ đó có thể cách nhau cả tiếng đồng hồ và mười file. Giỏ nghiêm khắc nổ ngay tại `add`, đúng nơi thủ phạm đang đứng.

Bộ công cụ ba món:

| Tình huống | Ném | Ví dụ |
| :--- | :--- | :--- |
| Tham số là `null` mà không được phép | `NullPointerException` qua `Objects.requireNonNull` | `requireNonNull(item, "item must not be null")` |
| Tham số có giá trị vô lý | `IllegalArgumentException` | Số lượng âm, email thiếu `@` |
| Tham số ổn, nhưng **đối tượng** đang không sẵn sàng | `IllegalStateException` | Đặt hàng khi giỏ trống, rút tiền từ tài khoản bị khóa |

> [!TIP]
> Đặt mọi kiểm tra ở **đầu hàm**, trước khi thay đổi bất cứ thứ gì. Như vậy khi ném, đối tượng vẫn nguyên vẹn. Cách viết này gọi là **guard clause** (câu gác cổng).

---

## 6. throws và kế thừa

### 6.1. Lớp con không được hứa tệ hơn lớp cha

```java
import java.io.IOException;

class Storage {
    String load(String name) {                                   // không cảnh báo gì
        return "memory:" + name;
    }
}

class FileStorage extends Storage {
    @Override
    String load(String name) throws IOException {                // thêm cảnh báo mới
        throw new IOException("no file " + name);
    }
}

public class Main {
    public static void main(String[] args) {
        Storage s = new FileStorage();
        System.out.println(s.load("menu"));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:11: error: load(String) in FileStorage cannot override load(String) in Storage
    String load(String name) throws IOException {                // thêm cảnh báo mới
           ^
  overridden method does not throw IOException
```

Nhìn `main`: biến `s` có kiểu `Storage`, mà `Storage.load` không cảnh báo gì, nên trình biên dịch không bắt ai xử lý. Nếu cho phép `FileStorage` lặng lẽ ném `IOException` thì cả hệ thống "ký tên" sụp đổ. Vì vậy khi ghi đè, phương thức con chỉ được:

| Cha khai báo | Con được khai báo | Được không? |
| :--- | :--- | :---: |
| `throws IOException` | Không khai báo gì | Có |
| `throws IOException` | `throws IOException` | Có |
| `throws IOException` | `throws FileNotFoundException` (con của nó) | Có |
| `throws IOException` | `throws Exception` (rộng hơn) | Không |
| `throws IOException` | `throws SQLException` (loại khác) | Không |
| Không khai báo gì | Bất kỳ checked nào | Không |
| Bất kể | Bất kỳ **unchecked** nào | Có |

Cách nhớ: **con được hứa ít rắc rối hơn cha, không được nhiều hơn**. [Interface](../oop/08-interface.md) và lớp cài đặt cũng theo luật này.

### 6.2. Constructor thì ngược lại

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.io.IOException;

class Connection {
    Connection() throws IOException {
        throw new IOException("server is down");
    }
}

class SecureConnection extends Connection {
    SecureConnection() throws IOException {             // bắt buộc phải khai báo
        System.out.println("secure");
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            new SecureConnection();
        } catch (IOException e) {
            System.out.println("failed: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
failed: server is down
```

Constructor con luôn gọi constructor cha trước (`super()` ngầm). Cha có thể ném thì con **phải** khai báo, và không bắt được bên trong, vì lời gọi `super()` không được nằm trong `try`. Constructor ném exception thì **không có đối tượng nào** được trao cho bạn.

---

## 7. Checked exception và lambda

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.io.IOException;
import java.util.List;

public class Main {
    static void send(String email) throws IOException {
        System.out.println("sent to " + email);
    }

    public static void main(String[] args) {
        List<String> emails = List.of("an@mail.vn", "binh@mail.vn");
        emails.forEach(e -> send(e));
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:11: error: unreported exception IOException; must be caught or declared to be thrown
        emails.forEach(e -> send(e));
                                ^
```

`forEach` nhận một `Consumer`, mà phương thức `accept` của `Consumer` **không khai báo `throws`**. Lambda chính là phần cài đặt của `accept`, nên theo luật ở mục 6.1, nó không được ném checked exception. Thêm `throws` vào `main` cũng vô ích.

Ba cách giải quyết, từ đơn giản nhất:

```java
import java.io.IOException;
import java.io.UncheckedIOException;
import java.util.List;

public class Main {
    static void send(String email) throws IOException {
        if (!email.contains("@")) {
            throw new IOException("bad address " + email);
        }
        System.out.println("sent to " + email);
    }

    static void sendUnchecked(String email) {               // cách 2: bọc thành unchecked
        try {
            send(email);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    public static void main(String[] args) throws IOException {
        List<String> emails = List.of("an@mail.vn", "binh@mail.vn");

        for (String e : emails) {                           // cách 1: vòng lặp thường
            send(e);
        }

        try {
            List.of("chi@mail.vn", "nobody").forEach(Main::sendUnchecked);
        } catch (UncheckedIOException e) {
            System.out.println("stopped: " + e.getCause().getMessage());
        }
    }
}
```

**Kết quả:**

```text
sent to an@mail.vn
sent to binh@mail.vn
sent to chi@mail.vn
stopped: bad address nobody
```

Cách 3 là bắt ngay trong lambda, khi bạn muốn một email hỏng không làm dừng những email khác.

---

## 8. Vì sao Spring gần như chỉ dùng unchecked?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Ý tưởng "bắt lập trình viên phải ký" rất hay trên giấy. Nhưng sau nhiều năm dùng, người ta thấy ba vấn đề:

1. **Đa số nơi gọi không làm gì được.** Database chết thì hàm tính hóa đơn cũng chịu. Nó chỉ biết thêm `throws SQLException`, rồi hàm gọi nó lại thêm, cứ thế khắp dự án.
2. **Lộ chi tiết bên trong.** Hàm `findUser() throws SQLException` nói cho cả thế giới biết bạn dùng SQL. Mai đổi sang gọi API là phải sửa chữ ký ở mọi nơi.
3. **Lách luật.** Quá mệt với việc ký, nhiều người để `catch` trống, và như vậy còn tệ hơn không có.

Vì thế Spring, Hibernate và đa số ngôn ngữ ra đời sau Java (Kotlin, C#) chọn unchecked. Spring bắt `SQLException` rồi bọc thành `DataAccessException`, một loại unchecked.

**Một hệ quả bạn phải nhớ:** `@Transactional` của Spring mặc định chỉ hoàn tác (rollback) khi gặp **unchecked**.

| Trong hàm có `@Transactional` ném | Mặc định |
| :--- | :--- |
| `RuntimeException` hoặc `Error` | Hoàn tác |
| Checked exception | **Vẫn lưu** những gì đã làm |

Muốn hoàn tác với cả checked thì viết `@Transactional(rollbackFor = Exception.class)`. Chuyện này có kỹ trong [bài Spring Data JPA](../../spring-boot/basics/13-orders-and-transactions.md#4-transaction-được-hết-hoặc-không-gì-cả).

> [!NOTE]
> **Vậy trong code của mình thì chọn loại nào?** Mặc định chọn **unchecked**. Chỉ chọn checked khi đủ cả hai: người gọi **có thể làm gì đó có ích**, và bạn **muốn ép** họ phải nghĩ tới. Trong ứng dụng web, trường hợp này rất hiếm.

---

## 9. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. Ném lại Exception mà không cần throws Exception

```java
import java.io.IOException;

public class Main {
    static void work(boolean broken) throws IOException {       // không phải throws Exception
        try {
            if (broken) {
                throw new IOException("disk error");
            }
        } catch (Exception e) {
            System.out.println("log: " + e.getMessage());
            throw e;                                             // kiểu của e là Exception
        }
    }

    public static void main(String[] args) {
        try {
            work(true);
        } catch (IOException e) {
            System.out.println("caught " + e.getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
log: disk error
caught IOException
```

`e` có kiểu `Exception` mà hàm chỉ khai báo `throws IOException`, vẫn biên dịch được. Từ Java 7, trình biên dịch nhìn vào khối `try` và thấy checked duy nhất có thể ném là `IOException`. Điều kiện: bạn không gán lại `e`.

### 9.2. Checked chỉ là luật của trình biên dịch

Máy ảo Java **không phân biệt** checked và unchecked. Lúc chạy, mọi thứ đều bay như nhau. Luật "phải ký" chỉ do `javac` kiểm tra. Vì vậy Kotlin chạy trên cùng máy ảo mà không có khái niệm checked.

Một mẹo dùng generics có thể qua mặt được `javac`:

```java
import java.io.IOException;

public class Main {
    @SuppressWarnings("unchecked")
    static <T extends Throwable> void sneaky(Throwable t) throws T {
        throw (T) t;
    }

    static void quiet() {                                        // không khai báo gì
        Main.<RuntimeException>sneaky(new IOException("surprise"));
    }

    public static void main(String[] args) {
        try {
            quiet();
        } catch (Exception e) {
            System.out.println(e);
        }
    }
}
```

**Kết quả:**

```text
java.io.IOException: surprise
```

Hàm `quiet` không cảnh báo gì mà vẫn ném được `IOException`. Đừng viết như vậy trong dự án. Biết để hiểu `@SneakyThrows` của Lombok làm gì.

---

## 10. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 10.1. Có biên dịch được không?

```java
public class Main {
    static void risky() throws RuntimeException {
        System.out.println("risky");
    }

    public static void main(String[] args) {
        risky();
    }
}
```

**Kết quả:**

```text
risky
```

Được. `throws` với loại unchecked chỉ có tác dụng **ghi chú** cho người đọc. Không ai bị bắt phải xử lý.

### 10.2. throws Exception

```java
public class Main {
    static void risky() throws Exception {
        System.out.println("risky");
    }

    public static void main(String[] args) {
        risky();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: unreported exception Exception; must be caught or declared to be thrown
        risky();
             ^
```

Không được. Hàm chẳng ném gì cả, nhưng trình biên dịch chỉ đọc **chữ ký**. `Exception` là checked, nên phải bắt hoặc khai báo.

### 10.3. Ai nhận được?

```java
import java.io.FileNotFoundException;
import java.io.IOException;

public class Main {
    static void open(int n) throws IOException {
        if (n == 1) {
            throw new FileNotFoundException("one");
        }
        if (n == 2) {
            throw new IllegalStateException("two");
        }
        throw new IOException("three");
    }

    public static void main(String[] args) {
        for (int i = 1; i <= 3; i++) {
            try {
                open(i);
            } catch (FileNotFoundException e) {
                System.out.println("F " + e.getMessage());
            } catch (IOException e) {
                System.out.println("I " + e.getMessage());
            } catch (Exception e) {
                System.out.println("E " + e.getMessage());
            }
        }
    }
}
```

**Kết quả:**

```text
F one
E two
I three
```

`IllegalStateException` không cần có trong `throws` mà vẫn được ném. Nó không phải `IOException`, nên rơi xuống tấm lưới cuối cùng.

---

## 11. Ví dụ tổng hợp: chuyển khoản

Một hàm chuyển tiền gặp đủ ba loại chuyện: người gọi đưa dữ liệu vô lý (lỗi code), tài khoản không đủ tiền (chuyện nghiệp vụ), và mạng ngân hàng đứt (chuyện bên ngoài).

```java
import java.io.IOException;
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    static final Map<String, Integer> BALANCE = new LinkedHashMap<>(Map.of("an", 500));
    static boolean networkUp = true;

    static void notifyBank(String message) throws IOException {     // checked: không ai tránh được
        if (!networkUp) {
            throw new IOException("network is down");
        }
        System.out.println("  bank received: " + message);
    }

    static void transfer(String from, String to, int amount) throws IOException {
        // gác cổng: kiểm tra hết rồi mới động vào tiền
        if (amount <= 0) {
            throw new IllegalArgumentException("amount must be positive, got " + amount);
        }
        if (!BALANCE.containsKey(from)) {
            throw new IllegalArgumentException("no such account: " + from);
        }
        int current = BALANCE.get(from);
        if (current < amount) {
            throw new IllegalStateException(from + " has " + current + ", needs " + amount);
        }

        notifyBank(from + " -> " + to + ": " + amount);             // việc có thể hỏng làm trước
        BALANCE.put(from, current - amount);                        // chắc chắn rồi mới trừ
        BALANCE.merge(to, amount, Integer::sum);
    }

    static void tryTransfer(String from, String to, int amount) {
        System.out.println(from + " sends " + amount);
        try {
            transfer(from, to, amount);
            System.out.println("  done");
        } catch (IOException e) {
            System.out.println("  please try again later (" + e.getMessage() + ")");
        } catch (IllegalStateException e) {
            System.out.println("  rejected: " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        tryTransfer("an", "binh", 200);
        tryTransfer("an", "binh", 900);
        networkUp = false;
        tryTransfer("an", "binh", 100);
        System.out.println(new java.util.TreeMap<>(BALANCE));
        tryTransfer("an", "binh", -50);
    }
}
```

**Kết quả:**

```text
an sends 200
  bank received: an -> binh: 200
  done
an sends 900
  rejected: an has 300, needs 900
an sends 100
  please try again later (network is down)
{an=300, binh=200}
an sends -50
Exception in thread "main" java.lang.IllegalArgumentException: amount must be positive, got -50
	at Main.transfer(Main.java:19)
	at Main.tryTransfer(Main.java:37)
	at Main.main(Main.java:52)
```

Ba loại chuyện, ba cách đối xử:

- **Mạng đứt** (checked): mời khách thử lại. Số dư còn nguyên, vì việc dễ hỏng được làm **trước** khi trừ tiền.
- **Không đủ tiền**: từ chối và nói rõ lý do.
- **Số tiền âm**: đây là lỗi của **lập trình viên** đã để lọt dữ liệu xấu, nên không bắt. Cho nó sập để người viết code thấy và sửa.

---

## 12. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nhầm `throw` với `throws` | `throw` là hành động trong thân hàm, `throws` là cảnh báo ở chữ ký |
| 2 | Nghĩ checked là "lỗi lúc biên dịch" | Mọi exception đều xảy ra lúc chạy. Checked là được **kiểm tra** lúc biên dịch |
| 3 | `catch` trống cho hết gạch đỏ | Lỗi biến mất, dữ liệu sai. Bọc thành `RuntimeException` còn tốt hơn nhiều |
| 4 | `throws Exception` ở mọi hàm | Người gọi không biết chuyện gì. Ghi loại cụ thể |
| 5 | Bọc `try/catch` quanh `NullPointerException` | Giấu lỗi code. Tìm chỗ quên gán mà sửa |
| 6 | Kiểm tra tham số ở giữa hàm, sau khi đã đổi dữ liệu | Ném ra khi dữ liệu dở dang. Gác cổng ở **đầu** hàm |
| 7 | Ghi đè phương thức rồi thêm checked mới | Không biên dịch được. Bọc thành unchecked |
| 8 | Ném checked trong `@Transactional` và tưởng sẽ hoàn tác | Dữ liệu vẫn được lưu. Dùng unchecked hoặc `rollbackFor` |
| 9 | Quên rằng `Exception` cũng là checked | `throw new Exception("x")` bắt mọi nơi gọi phải ký |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - **`throw`** ném một đối tượng. **`throws`** cảnh báo ở chữ ký hàm.
> - **Unchecked**: `RuntimeException`, `Error` và con cháu. **Checked**: phần còn lại.
> - Checked thì trình biên dịch bắt chọn một trong hai: **bắt**, hoặc **khai báo**.
> - Checked dành cho chuyện bên ngoài, code hoàn hảo cũng không tránh được. Unchecked thường là do code sai, hãy **sửa code**.
> - Bắt ở nơi **đủ thông tin để quyết định**.
> - **Fail fast**: kiểm tra ở đầu hàm bằng `requireNonNull`, `IllegalArgumentException`, `IllegalStateException`.
> - Khi ghi đè, con không được khai báo checked mới hoặc rộng hơn cha.
> - Lambda trong `forEach`, `map` không ném checked được. Bọc lại.
> - `@Transactional` mặc định chỉ hoàn tác khi gặp unchecked.

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 14.1. Dễ: Bão hay quên giấy tờ?

Phân loại checked hay unchecked, và nói cách xử lý hợp lý:

1. `FileNotFoundException`
2. `ArrayIndexOutOfBoundsException`
3. `InterruptedException`
4. `NumberFormatException`
5. `OutOfMemoryError`
6. Lớp `class PaymentException extends Exception`
7. Lớp `class CartException extends IllegalStateException`

<details>
<summary><b>Gợi ý</b></summary>

Đừng học thuộc tên. Lần theo tổ tiên: có đi qua `RuntimeException` hoặc `Error` không?

</details>

<details>
<summary><b>Lời giải</b></summary>

| # | Loại | Vì sao | Xử lý |
| :---: | :--- | :--- | :--- |
| 1 | Checked | Con của `IOException` | Báo người dùng, hoặc dùng file mặc định |
| 2 | Unchecked | Con cháu của `RuntimeException` | Sửa vòng lặp |
| 3 | Checked | Con trực tiếp của `Exception` | Dừng việc đang làm, xem [bài 6](./06-best-practices.md) |
| 4 | Unchecked | Con của `IllegalArgumentException` | Kiểm tra dữ liệu. Bắt khi dữ liệu do người dùng gõ |
| 5 | Unchecked | Là `Error` | Không bắt. Tìm chỗ ngốn bộ nhớ |
| 6 | Checked | Kế thừa thẳng `Exception` | Người gọi bị ép phải ký |
| 7 | Unchecked | Ông của nó là `RuntimeException` | Không ai bị ép |

</details>

### 14.2. Vừa: Lớp tài khoản biết tự vệ

Viết lớp `Account` có `deposit`, `withdraw`, `close`. Yêu cầu: số tiền phải dương; không rút quá số dư; tài khoản đã đóng thì không làm gì được nữa; chủ tài khoản không được `null` hay rỗng. Chọn đúng loại exception cho từng trường hợp, và sau mọi lần hỏng, số dư không đổi.

**Kết quả cần in ra:**

```text
deposit 100 : ok
deposit -5  : IllegalArgumentException, amount must be positive, got -5
withdraw 300: IllegalStateException, balance is 100, cannot withdraw 300
blank owner : IllegalArgumentException, owner must not be blank
after close : IllegalStateException, An's account is closed
balance: 100
```

<details>
<summary><b>Gợi ý</b></summary>

Hỏi: "sai ở **tham số** hay ở **tình trạng của đối tượng**?". Sai tham số là `IllegalArgumentException`, sai tình trạng là `IllegalStateException`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Account {
    private final String owner;
    private int balance;
    private boolean closed;

    Account(String owner) {
        if (owner == null || owner.isBlank()) {
            throw new IllegalArgumentException("owner must not be blank");
        }
        this.owner = owner;
    }

    void deposit(int amount) {
        requireOpen();
        requirePositive(amount);
        balance += amount;
    }

    void withdraw(int amount) {
        requireOpen();
        requirePositive(amount);
        if (amount > balance) {
            throw new IllegalStateException("balance is " + balance + ", cannot withdraw " + amount);
        }
        balance -= amount;
    }

    void close() {
        closed = true;
    }

    int getBalance() {
        return balance;
    }

    private void requireOpen() {
        if (closed) {
            throw new IllegalStateException(owner + "'s account is closed");
        }
    }

    private static void requirePositive(int amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("amount must be positive, got " + amount);
        }
    }
}

public class Main {
    static void attempt(String label, Runnable action) {
        try {
            action.run();
            System.out.println(label + ": ok");
        } catch (IllegalArgumentException | IllegalStateException e) {
            System.out.println(label + ": " + e.getClass().getSimpleName() + ", " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        Account a = new Account("An");
        attempt("deposit 100 ", () -> a.deposit(100));
        attempt("deposit -5  ", () -> a.deposit(-5));
        attempt("withdraw 300", () -> a.withdraw(300));
        attempt("blank owner ", () -> new Account("  "));
        a.close();
        attempt("after close ", () -> a.deposit(1));
        System.out.println("balance: " + a.getBalance());
    }
}
```

Hai hàm `requireOpen` và `requirePositive` giúp mỗi phương thức mở đầu bằng vài dòng gác cổng dễ đọc, không phải chép lại `if`.

</details>

### 14.3. Khó: Lambda được phép ném checked

Tạo interface `ThrowingFunction<T, R>` có `R apply(T t) throws Exception`, và hàm `unchecked(...)` biến nó thành `Function<T, R>` thường để dùng trong `map`. Checked exception thì bọc bằng `RuntimeException`, còn `RuntimeException` thì ném nguyên, không bọc thêm lớp nào.

**Kết quả cần in ra:**

```text
[user-1, user-2]
RuntimeException: server refused x9, cause: java.io.IOException: server refused x9
IllegalArgumentException: empty id, cause: null
```

<details>
<summary><b>Gợi ý</b></summary>

Hàm `unchecked` nhận một `ThrowingFunction` và **trả về một lambda** có `try/catch` bên trong. Nhớ đặt `catch (RuntimeException e)` trước `catch (Exception e)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.IOException;
import java.util.List;
import java.util.function.Function;

@FunctionalInterface
interface ThrowingFunction<T, R> {
    R apply(T t) throws Exception;
}

public class Main {
    static <T, R> Function<T, R> unchecked(ThrowingFunction<T, R> f) {
        return t -> {
            try {
                return f.apply(t);
            } catch (RuntimeException e) {
                throw e;
            } catch (Exception e) {
                throw new RuntimeException(e.getMessage(), e);
            }
        };
    }

    static String fetch(String id) throws IOException {
        if (id.isEmpty()) {
            throw new IllegalArgumentException("empty id");
        }
        if (id.startsWith("x")) {
            throw new IOException("server refused " + id);
        }
        return "user-" + id;
    }

    static void run(List<String> ids) {
        try {
            System.out.println(ids.stream().map(unchecked(Main::fetch)).toList());
        } catch (RuntimeException e) {
            System.out.println(e.getClass().getSimpleName() + ": " + e.getMessage() + ", cause: " + e.getCause());
        }
    }

    public static void main(String[] args) {
        run(List.of("1", "2"));
        run(List.of("1", "x9"));
        run(List.of("1", ""));
    }
}
```

Dòng cuối có `cause: null`, vì `IllegalArgumentException` được ném nguyên, không bị bọc. Nhiều dự án có sẵn một lớp tiện ích y như thế này.

</details>

---

## 15. Câu hỏi ôn tập

### throw và throws

<details>
<summary><b>Câu 1:</b> <code>throw</code> và <code>throws</code> khác nhau thế nào?</summary>

`throw` là hành động ném một đối tượng, nằm trong thân hàm. `throws` là lời cảnh báo ở chữ ký hàm, liệt kê các loại có thể ném.

</details>

<details>
<summary><b>Câu 2:</b> Khai báo <code>throws IOException</code> mà thân hàm không ném gì thì có biên dịch được không?</summary>

Được. Nhưng nơi gọi vẫn phải xử lý, vì trình biên dịch chỉ đọc chữ ký.

</details>

<details>
<summary><b>Câu 3:</b> Viết câu lệnh ngay sau <code>throw</code> thì sao?</summary>

Không biên dịch được, báo `unreachable statement`. Trình biên dịch biết chắc không bao giờ chạy tới dòng đó. Tương tự khi viết code ngay sau `return`.

</details>

<details>
<summary><b>Câu 4:</b> Một hàm có thể khai báo nhiều loại trong <code>throws</code> không?</summary>

Có, cách nhau bằng dấu phẩy. Ví dụ `void load() throws IOException, SQLException`. Danh sách quá ba loại thì thường là dấu hiệu nên dịch sang một loại chung của mình.

</details>

### Checked và unchecked

<details>
<summary><b>Câu 5:</b> Checked exception là gì?</summary>

Loại mà trình biên dịch bắt phải xử lý: hoặc `catch`, hoặc khai báo `throws`.

</details>

<details>
<summary><b>Câu 6:</b> Làm sao biết một lớp là checked hay unchecked?</summary>

Nhìn tổ tiên. Có `RuntimeException` hoặc `Error` trong dòng họ là unchecked, còn lại là checked.

</details>

<details>
<summary><b>Câu 7:</b> Kể ba checked và ba unchecked hay gặp.</summary>

Checked: `IOException`, `SQLException`, `InterruptedException`. Unchecked: `NullPointerException`, `IllegalArgumentException`, `IndexOutOfBoundsException`.

</details>

<details>
<summary><b>Câu 8:</b> Checked exception có xảy ra lúc biên dịch không?</summary>

Không. Mọi exception xảy ra lúc chạy. Chỉ việc kiểm tra xem bạn đã xử lý chưa mới diễn ra lúc biên dịch.

</details>

<details>
<summary><b>Câu 9:</b> Chính lớp <code>Exception</code> là checked hay unchecked?</summary>

Checked. `Throwable` cũng vậy. Quy tắc là chỉ nhánh `RuntimeException` và nhánh `Error` được miễn, mọi thứ còn lại đều bị kiểm tra.

</details>

<details>
<summary><b>Câu 10:</b> <code>Error</code> là checked hay unchecked?</summary>

Unchecked. Trình biên dịch không bắt xử lý. Hết bộ nhớ hay tràn stack có thể xảy ra ở bất kỳ dòng nào, bắt khai báo thì hàm nào cũng phải ghi.

</details>

<details>
<summary><b>Câu 11:</b> Sửa lỗi <code>unreported exception ... must be caught or declared to be thrown</code> thế nào?</summary>

Bọc lời gọi trong `try/catch`, hoặc thêm `throws` vào hàm đang viết.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao <code>catch (IOException e)</code> có khi bị báo lỗi biên dịch?</summary>

Vì trong `try` không có gì ném `IOException`. Trình biên dịch biết chắc điều đó với loại checked.

</details>

### Vì sao chia hai

<details>
<summary><b>Câu 13:</b> Ý tưởng đằng sau việc chia hai loại là gì?</summary>

Checked cho chuyện code hoàn hảo cũng không tránh được, như mất mạng. Unchecked cho lỗi lập trình, cách xử lý đúng là sửa code.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao <code>NullPointerException</code> không phải là checked?</summary>

Vì nó có thể xảy ra ở mọi dấu chấm. Bắt xử lý hết thì không ai đọc nổi code.

</details>

<details>
<summary><b>Câu 15:</b> Khi nào nên bắt, khi nào nên khai báo <code>throws</code>?</summary>

Bắt ở nơi có đủ thông tin để quyết định làm gì. Chưa đủ thì khai báo để người gọi lo.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao không nên viết <code>throws Exception</code> khắp nơi?</summary>

Người gọi không biết chuyện gì có thể xảy ra, và buộc phải bắt gộp tất cả.

</details>

<details>
<summary><b>Câu 17:</b> Tự tạo exception trong ứng dụng Spring thì nên chọn loại nào?</summary>

Unchecked, tức là kế thừa `RuntimeException`. `@Transactional` mặc định chỉ hoàn tác với loại này, và các tầng ở giữa không phải ghi `throws`.

</details>

<details>
<summary><b>Câu 18:</b> Kể một nhược điểm của checked exception.</summary>

`throws` lan khắp dự án và làm lộ chi tiết bên trong, ví dụ `SQLException` xuất hiện ở tầng không liên quan tới SQL.

</details>

### Fail fast

<details>
<summary><b>Câu 19:</b> Fail fast là gì?</summary>

Phát hiện sai thì dừng ngay ở đầu hàm, để lỗi hiện ra đúng nơi gây ra nó.

</details>

<details>
<summary><b>Câu 20:</b> <code>Objects.requireNonNull</code> làm gì?</summary>

Trả về chính đối tượng đó nếu khác `null`, ngược lại ném `NullPointerException` với lời nhắn bạn đặt.

</details>

<details>
<summary><b>Câu 21:</b> Phân biệt <code>IllegalArgumentException</code> và <code>IllegalStateException</code>.</summary>

Cái đầu là tham số sai. Cái sau là tham số ổn nhưng đối tượng đang ở trạng thái không cho phép.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao phải kiểm tra trước khi thay đổi dữ liệu?</summary>

Để khi ném exception, đối tượng vẫn nguyên vẹn, không bị dở dang.

</details>

### Kế thừa và lambda

<details>
<summary><b>Câu 23:</b> Khi ghi đè, phương thức con được khai báo <code>throws</code> thế nào?</summary>

Không khai báo, khai báo giống cha, hoặc khai báo lớp con của loại cha đã khai báo. Unchecked thì thoải mái.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao phương thức con không được thêm checked mới?</summary>

Vì người gọi qua kiểu của lớp cha không được cảnh báo, nên sẽ không xử lý.

</details>

<details>
<summary><b>Câu 25:</b> Constructor cha khai báo <code>throws IOException</code> thì constructor con phải làm gì?</summary>

Cũng phải khai báo, vì nó luôn gọi `super()` và không thể bắt quanh lời gọi đó.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao lambda trong <code>forEach</code> không ném được <code>IOException</code>?</summary>

Vì phương thức `accept` của `Consumer` không khai báo `throws`.

</details>

<details>
<summary><b>Câu 27:</b> Kể cách xử lý khi cần gọi hàm ném checked trong lambda.</summary>

Dùng vòng lặp thường, bắt ngay trong lambda, hoặc bọc thành unchecked như `UncheckedIOException`.

</details>

### Đào sâu

<details>
<summary><b>Câu 28:</b> <code>@Transactional</code> mặc định hoàn tác khi nào?</summary>

Khi gặp `RuntimeException` hoặc `Error`. Checked thì vẫn lưu, trừ khi đặt `rollbackFor`.

</details>

<details>
<summary><b>Câu 29:</b> Máy ảo Java có phân biệt checked và unchecked lúc chạy không?</summary>

Không. Đó hoàn toàn là luật của trình biên dịch `javac`. Vì vậy các ngôn ngữ khác chạy trên máy ảo Java như Kotlin không hề có checked exception.

</details>

<details>
<summary><b>Câu 30:</b> <code>catch (Exception e) { throw e; }</code> có bắt buộc hàm phải <code>throws Exception</code> không?</summary>

Không, từ Java 7. Nếu không gán lại `e`, chỉ cần khai báo những checked mà khối `try` thật sự có thể ném.

</details>

---

| [« Bài 2: try, catch, finally](./02-try-catch-finally.md) | [Về đầu trang](#bài-3-bắt-buộc-hay-tùy-bạn-checked-và-unchecked) | [Bài 4: Tự tạo exception »](./04-custom-exceptions.md) |
| :--- | :---: | ---: |
