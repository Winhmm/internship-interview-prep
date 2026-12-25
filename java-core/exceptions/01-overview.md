# Bài 1: Làm quen với ngoại lệ (Exception)

> **Java Core · Exceptions · Bài 1/6**
>
> Chương trình chạy đúng lúc mọi thứ suôn sẻ thì ai cũng viết được. Người đi làm khác người mới học ở chỗ: họ biết chương trình sẽ làm gì khi khách gõ chữ vào ô số, khi file bị xóa, khi mạng đứt giữa chừng. Java có hẳn một cơ chế cho những lúc đó, gọi là **ngoại lệ** (exception). Bài này trả lời ba câu: ngoại lệ là gì, nó đi đâu khi không ai xử lý, và đọc mấy chục dòng chữ đỏ kia thế nào cho nhanh.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích được exception là gì, và vì sao cần nó
- [x] Hiểu chồng lời gọi (call stack), và exception đi ngược lên thế nào
- [x] Đọc stack trace trong 10 giây, kể cả khi có `Caused by`
- [x] Vẽ được cây `Throwable`, `Error`, `Exception`, `RuntimeException`
- [x] Nhận mặt những exception hay gặp nhất và biết phải xem lại chỗ nào
- [x] Dùng `throw` để tự báo lỗi

**Bản đồ bài học:**

```mermaid
mindmap
  root((Exception))
    Là gì
      Một đối tượng
      Mang theo lời nhắn
      Nhớ nơi xảy ra
    Đi đâu
      Ngược lên call stack
      Có người bắt thì dừng
      Không ai bắt thì sập
    Đọc lỗi
      Dòng đầu là chuyện gì
      Dòng at là ở đâu
      Caused by là gốc rễ
    Gia đình
      Throwable
      Error
      Exception
      RuntimeException
    Tự báo lỗi
      throw
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **quán ăn**: phụ bếp gặp chuyện không tự giải quyết được thì báo lên người đã giao việc cho mình. Cứ thế đi lên, tới khi có người xử lý.
> 2. Khi dạy, cho bốn học sinh đứng thành hàng: quản lý, phục vụ, bếp trưởng, phụ bếp. Người cuối hô "hết trứng", từng người chọn "tôi lo được" hoặc "chuyển lên". Cả lớp sẽ thấy call stack bằng mắt.
> 3. Hãy **cố tình làm chương trình sập** rồi đọc thông báo. Mười lần như vậy là hết sợ chữ đỏ.

> [!NOTE]
> **Kiến thức cần có trước:** [Nhập môn Java](../basics/01-java-basics.md), nhất là mục hàm và mục 10 "Khi có lỗi". Biết [Kế thừa](../oop/03-inheritance.md) thì đọc mục 4 dễ hơn.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Exception là gì?](#1-exception-là-gì)
2. [Exception đi đâu?](#2-exception-đi-đâu)
3. [Đọc stack trace](#3-đọc-stack-trace)
4. [Cây gia đình của exception](#4-cây-gia-đình-của-exception)
5. [Những gương mặt hay gặp](#5-những-gương-mặt-hay-gặp)
6. [Tự mình báo lỗi bằng throw](#6-tự-mình-báo-lỗi-bằng-throw)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: nhận đơn trà sữa](#8-ví-dụ-tổng-hợp-nhận-đơn-trà-sữa)
9. [Lộ trình 6 bài Exceptions](#9-lộ-trình-6-bài-exceptions)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán cơm của cô Tư có bốn người làm việc theo dây chuyền:

- **Quản lý** nhận khách, giao cho **phục vụ**.
- **Phục vụ** ghi món, giao cho **bếp trưởng**.
- **Bếp trưởng** nấu, nhờ **phụ bếp** đi lấy trứng.
- **Phụ bếp** mở tủ lạnh. Hết trứng.

Phụ bếp làm gì bây giờ? Cậu không thể đưa ra một quả trứng **giả** rồi coi như xong. Cậu cũng không có quyền đổi món cho khách. Việc đúng duy nhất là **dừng tay và báo lên** người đã giao việc: *"Chị ơi, hết trứng!"*

Bếp trưởng nghe xong có hai lựa chọn. Lo được thì lo: *"Để chị làm món khác."* Chuyện dừng ở đó, khách không hề biết. Không lo được thì **báo tiếp** cho phục vụ. Phục vụ không lo được thì báo quản lý. Còn nếu cả quản lý cũng bó tay, thì đêm đó quán **đóng cửa**.

Trong Java:

- Tiếng kêu "hết trứng" là một **exception**.
- Hành động kêu lên là **`throw`** (ném).
- Người đứng ra giải quyết là **`catch`** (bắt).
- Không ai giải quyết, quán đóng cửa: chương trình **sập**.

![Phụ bếp báo hết trứng, lời báo đi ngược lên qua bếp trưởng, phục vụ, quản lý cho tới khi có người xử lý](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Exception (ngoại lệ)** | Đối tượng mô tả một chuyện bất thường vừa xảy ra | Tiếng kêu "hết trứng!" |
| **`throw` (ném)** | Phát ra một exception | Kêu lên |
| **`catch` (bắt)** | Nhận exception và xử lý | "Để chị lo" |
| **Call stack (chồng lời gọi)** | Danh sách các hàm đang làm dở, ai gọi ai | Dây chuyền giao việc trong quán |
| **Lan truyền (propagate)** | Exception đi ngược lên từng hàm | Báo lên cấp trên |
| **Stack trace** | Bản in của call stack lúc xảy ra chuyện | Biên bản ghi lại ai giao việc cho ai |
| **`Throwable`** | Tổ tiên của mọi thứ ném được | Tên chung của mọi loại sự cố |
| **`Error`** | Sự cố của chính máy ảo Java, thường bó tay | Quán cháy |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 3.1, 3.2, 5.1, 9 | Hiểu exception đi đâu, đọc được thông báo lỗi |
| **Lần hai** | 2.3, 3.3, 3.4, 4, 6, 8 | Đọc được lỗi của dự án thật, biết tự báo lỗi |
| **Khi ôn phỏng vấn** | 5.2, 7 | Trả lời các câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Exception là gì?

### 1.1. Một chương trình bị sập

Cô Tư muốn chia đều 100 quả trứng cho số bàn:

```java
public class Main {
    static int eggsPerTable(int eggs, int tables) {
        return eggs / tables;
    }

    public static void main(String[] args) {
        System.out.println("Open the shop");
        System.out.println("Each table gets " + eggsPerTable(100, 4));
        System.out.println("Each table gets " + eggsPerTable(100, 0));
        System.out.println("Close the shop");
    }
}
```

**Kết quả:**

```text
Open the shop
Each table gets 25
Exception in thread "main" java.lang.ArithmeticException: / by zero
	at Main.eggsPerTable(Main.java:3)
	at Main.main(Main.java:9)
```

Không có bàn nào thì chia cho ai? Máy không biết trả lời, nên nó **ném ra** một `ArithmeticException` và dừng lại. Để ý dòng cuối: `Close the shop` **không bao giờ được in ra**. Mọi việc nằm sau chỗ hỏng đều bị bỏ.

### 1.2. Exception là một đối tượng bình thường

Nghe "ngoại lệ" có vẻ đặc biệt, nhưng nó cũng là một đối tượng như `String` hay `ArrayList`. Nó có lớp, có thuộc tính, có phương thức, và bạn cầm nó trên tay được:

```java
public class Main {
    static int eggsPerTable(int eggs, int tables) {
        return eggs / tables;
    }

    public static void main(String[] args) {
        try {
            eggsPerTable(100, 0);
        } catch (ArithmeticException e) {
            System.out.println("class  : " + e.getClass().getName());
            System.out.println("message: " + e.getMessage());

            StackTraceElement where = e.getStackTrace()[0];
            System.out.println("where  : " + where.getMethodName() + ", line " + where.getLineNumber());
        }
        System.out.println("still alive");
    }
}
```

**Kết quả:**

```text
class  : java.lang.ArithmeticException
message: / by zero
where  : eggsPerTable, line 3
still alive
```

Mỗi exception mang theo đúng ba thông tin, và đó cũng là ba thứ bạn cần để sửa lỗi:

| Thông tin | Lấy bằng | Trả lời câu |
| :--- | :--- | :--- |
| Tên lớp | `e.getClass()` | **Loại** chuyện gì? |
| Lời nhắn | `e.getMessage()` | **Cụ thể** là gì? |
| Dấu vết | `e.getStackTrace()` | Xảy ra **ở đâu**, ai gọi ai? |

![Một exception gồm ba phần: tên lớp, lời nhắn và dấu vết các hàm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/01-anatomy.png)

### 1.3. Nếu Java không có exception thì sao?

Ngày xưa, và ở vài ngôn ngữ khác, hàm gặp chuyện thì trả về một **con số quy ước**, ví dụ `-1`. Thử làm vậy với hàm đọc tuổi:

```java
public class Main {
    static int parseAge(String text) {
        for (char c : text.toCharArray()) {
            if (!Character.isDigit(c)) {
                return -1;                          // quy ước: -1 nghĩa là "có lỗi"
            }
        }
        return Integer.parseInt(text);
    }

    public static void main(String[] args) {
        String[] input = {"20", "2o", "22"};        // "2o" gõ nhầm chữ o
        int sum = 0;
        for (String s : input) {
            sum += parseAge(s);                     // quên kiểm tra -1
        }
        System.out.println("Average age: " + sum / input.length);
    }
}
```

**Kết quả:**

```text
Average age: 13
```

Cả ba người đều từ 20 tuổi trở lên, mà trung bình ra **13**. Chương trình không sập, không báo gì, chỉ **âm thầm sai**. Đây là loại lỗi đáng sợ nhất, vì có khi vài tháng sau mới có người phát hiện.

Exception thì khác. Bạn quên xử lý, nó **không để yên**:

```java
public class Main {
    public static void main(String[] args) {
        String[] input = {"20", "2o", "22"};
        int sum = 0;
        for (String s : input) {
            sum += Integer.parseInt(s);
        }
        System.out.println("Average age: " + sum / input.length);
    }
}
```

**Kết quả:**

```text
Exception in thread "main" java.lang.NumberFormatException: For input string: "2o"
	at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
	at java.base/java.lang.Integer.parseInt(Integer.java:662)
	at java.base/java.lang.Integer.parseInt(Integer.java:778)
	at Main.main(Main.java:6)
```

| | Trả về mã lỗi | Ném exception |
| :--- | :--- | :--- |
| Quên kiểm tra thì | Chạy tiếp với dữ liệu sai | Dừng ngay, chỉ đúng chỗ |
| Biết lý do không | Không, chỉ có một con số | Có lời nhắn và dấu vết |
| Code chính | Lẫn với hàng loạt `if` kiểm tra | Tách riêng khỏi phần xử lý lỗi |

> [!NOTE]
> Exception không phải kẻ thù. Nó là người **báo tin xấu sớm**, và tin xấu sớm luôn rẻ hơn tin xấu muộn.

---

## 2. Exception đi đâu?

### 2.1. Chồng lời gọi

Khi hàm A gọi hàm B, A **dừng lại chờ** B làm xong. B gọi C thì B cũng chờ. Java ghi nhớ những hàm đang chờ này thành một chồng, như chồng đĩa: gọi hàm thì đặt thêm một cái đĩa lên trên, hàm xong thì lấy cái trên cùng ra.

```java
public class Main {
    static void manager() {
        System.out.println("manager starts");
        waiter();
        System.out.println("manager ends");
    }

    static void waiter() {
        System.out.println("  waiter starts");
        chef();
        System.out.println("  waiter ends");
    }

    static void chef() {
        System.out.println("    chef cooks");
    }

    public static void main(String[] args) {
        manager();
    }
}
```

**Kết quả:**

```text
manager starts
  waiter starts
    chef cooks
  waiter ends
manager ends
```

Lúc `chef` đang nấu, chồng lời gọi từ dưới lên là: `main`, `manager`, `waiter`, `chef`. Ai vào **sau** thì ra **trước**.

### 2.2. Có người bắt thì dừng ở đó

Giờ cho `chef` gặp chuyện, và cho `manager` đứng ra xử lý:

```java
public class Main {
    static void manager() {
        System.out.println("manager starts");
        try {
            waiter();
            System.out.println("manager: customer is happy");
        } catch (IllegalStateException e) {
            System.out.println("manager says sorry: " + e.getMessage());
        }
        System.out.println("manager ends");
    }

    static void waiter() {
        System.out.println("  waiter starts");
        chef();
        System.out.println("  waiter ends");
    }

    static void chef() {
        System.out.println("    chef starts");
        throw new IllegalStateException("out of eggs");
    }

    public static void main(String[] args) {
        manager();
        System.out.println("shop is still open");
    }
}
```

**Kết quả:**

```text
manager starts
  waiter starts
    chef starts
manager says sorry: out of eggs
manager ends
shop is still open
```

Đọc kỹ những dòng **không có** trong kết quả:

- `waiter ends` không in ra. `waiter` không có `catch`, nên exception đi **xuyên qua** nó. Hàm này bị cắt ngang.
- `manager: customer is happy` cũng không in ra. Trong khối `try`, từ chỗ hỏng trở đi đều bị bỏ.
- `manager ends` và `shop is still open` thì có. Bắt được rồi thì mọi thứ sau `catch` **chạy tiếp bình thường**.

![Exception bay ngược từ chef lên waiter rồi tới manager, nơi có catch thì dừng lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/01-propagation.png)

Quy tắc chỉ có một câu: **exception đi ngược lên từng hàm, tới `catch` đầu tiên hợp với nó thì dừng.**

### 2.3. Không ai bắt thì sao?

Exception ra khỏi cả `main` thì không còn ai để báo nữa. Khi đó máy ảo Java in stack trace, và **luồng** đang chạy kết thúc. Chương trình của bạn chỉ có một luồng nên cả chương trình dừng.

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("start");
        int[] seats = new int[3];
        seats[3] = 1;
        System.out.println("end");
    }
}
```

```console
$ java Main
start
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3
	at Main.main(Main.java:5)
$ echo $?
1
```

Dòng cuối cùng, số `1`, là **mã thoát** (`$?` hỏi "lệnh vừa rồi kết thúc thế nào?"). Kết thúc êm đẹp thì mã là `0`. Khác `0` là có chuyện. [Docker](../../devops/docker/02-containers.md) và các công cụ triển khai nhìn đúng con số này để biết ứng dụng có vừa sập hay không.

> [!NOTE]
> Trong ứng dụng web như Spring Boot, một exception **không** làm sập cả server. Mỗi yêu cầu được phục vụ riêng, và Spring đã đặt sẵn một `catch` ở ngoài cùng. Người dùng nhận mã lỗi 500, những người khác vẫn dùng bình thường.

---

## 3. Đọc stack trace

### 3.1. Từng phần một

```java
public class Main {
    public static void main(String[] args) {
        printReport("Nam");
    }

    static void printReport(String name) {
        System.out.println(name + ": " + average(new int[0]));
    }

    static int average(int[] scores) {
        int sum = 0;
        for (int s : scores) {
            sum += s;
        }
        return sum / scores.length;
    }
}
```

**Kết quả:**

```text
Exception in thread "main" java.lang.ArithmeticException: / by zero
	at Main.average(Main.java:15)
	at Main.printReport(Main.java:7)
	at Main.main(Main.java:3)
```

![Stack trace được tách thành từng phần: luồng, tên lớp, lời nhắn, và các dòng at](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/01-stack-trace.png)

| Phần | Ở ví dụ trên | Nói lên điều gì |
| :--- | :--- | :--- |
| Luồng | `"main"` | Chuyện xảy ra ở luồng nào |
| Tên lớp | `java.lang.ArithmeticException` | Loại lỗi |
| Lời nhắn | `/ by zero` | Cụ thể: chia cho 0 |
| Dòng `at` đầu tiên | `Main.average(Main.java:15)` | **Nơi xảy ra**: hàm `average`, dòng 15 |
| Các dòng `at` sau | `printReport`, `main` | Ai đã gọi, đọc từ trên xuống |

Cách đọc nhanh, ba bước:

1. Đọc **dòng đầu** để biết chuyện gì.
2. Tìm dòng `at` **đầu tiên có tên file của bạn**.
3. Mở đúng dòng đó. Trong IntelliJ, chỉ cần bấm vào chữ màu xanh.

Ở đây dòng 15 là `sum / scores.length`. Mảng rỗng nên `length` bằng 0. Nhưng lỗi **nên sửa ở đâu** thì chưa chắc là dòng 15. Có khi lỗi thật là `printReport` đã đưa vào một mảng rỗng. Vì vậy mới cần các dòng `at` phía sau.

### 3.2. Khi lỗi nằm trong thư viện

```java
public class Main {
    static int readPrice(String text) {
        return Integer.parseInt(text);
    }

    public static void main(String[] args) {
        System.out.println(readPrice("35k"));
    }
}
```

**Kết quả:**

```text
Exception in thread "main" java.lang.NumberFormatException: For input string: "35k"
	at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
	at java.base/java.lang.Integer.parseInt(Integer.java:662)
	at java.base/java.lang.Integer.parseInt(Integer.java:778)
	at Main.readPrice(Main.java:3)
	at Main.main(Main.java:7)
```

Ba dòng đầu có chữ `java.base/`, đó là code **của Java**, không phải của bạn. Thư viện của Java gần như không bao giờ sai. Cứ lướt qua, tới dòng đầu tiên là file của bạn: `Main.readPrice(Main.java:3)`. Bạn đã đưa cho `parseInt` một chuỗi không phải số, và lời nhắn cho biết luôn chuỗi đó: `"35k"`.

> [!TIP]
> Dự án Spring Boot in ra hàng trăm dòng `at`, phần lớn là của Spring và Tomcat. Bấm Ctrl+F tìm tên package của bạn, ví dụ `com.example`, là tới ngay chỗ cần xem.

### 3.3. Caused by: đi tìm gốc rễ

Nhiều khi một hàm bắt được lỗi, rồi ném ra một lỗi khác **dễ hiểu hơn**, và gắn lỗi cũ vào làm nguyên nhân. Khi đó stack trace có thêm `Caused by`:

```java
public class Main {
    static int readPrice(String text) {
        return Integer.parseInt(text);
    }

    static void loadMenu() {
        try {
            readPrice("35k");
        } catch (NumberFormatException e) {
            throw new IllegalStateException("Cannot load the menu", e);   // e là nguyên nhân
        }
    }

    public static void main(String[] args) {
        loadMenu();
    }
}
```

**Kết quả:**

```text
Exception in thread "main" java.lang.IllegalStateException: Cannot load the menu
	at Main.loadMenu(Main.java:10)
	at Main.main(Main.java:15)
Caused by: java.lang.NumberFormatException: For input string: "35k"
	at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
	at java.base/java.lang.Integer.parseInt(Integer.java:662)
	at java.base/java.lang.Integer.parseInt(Integer.java:778)
	at Main.readPrice(Main.java:3)
	at Main.loadMenu(Main.java:8)
	... 1 more
```

Đọc từ trên xuống: "Không tải được thực đơn" là **hậu quả**. `Caused by: ... "35k"` là **nguyên nhân**. Có nhiều `Caused by` thì **cái cuối cùng** là gốc rễ, hãy đọc nó trước.

Dòng `... 1 more` nghĩa là "còn 1 dòng nữa, giống hệt phần đã in ở trên", Java bỏ bớt cho gọn.

### 3.4. NullPointerException nói rõ hơn bạn tưởng

`NullPointerException` là lỗi nổi tiếng nhất của Java: bạn gọi phương thức trên một biến **chưa trỏ tới đối tượng nào**.

```java
class Address {
    String city;
}

class Customer {
    Address address;
}

public class Main {
    public static void main(String[] args) {
        Customer customer = new Customer();
        customer.address = new Address();
        System.out.println(customer.address.city.toUpperCase());
    }
}
```

**Kết quả:**

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.toUpperCase()" because "customer.address.city" is null
	at Main.main(Main.java:13)
```

Trên một dòng có tới ba dấu chấm, vậy cái nào bị `null`? Từ Java 14, lời nhắn chỉ đích danh: `customer.address.city` là `null`, nên không gọi `toUpperCase()` được.

> [!NOTE]
> Nếu bạn thấy tên lạ như `"<local1>"` thay vì tên biến, đó là vì code được biên dịch bằng lệnh `javac` trần, không kèm tên biến. IntelliJ và Maven mặc định có kèm.

---

## 4. Cây gia đình của exception

### 4.1. Bốn cái tên phải nhớ

Mọi thứ ném được trong Java đều là con cháu của `Throwable`:

![Cây kế thừa: Throwable có hai con là Error và Exception, Exception có con là RuntimeException](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/01-hierarchy.png)

| Lớp | Là gì | Ví dụ | Bạn nên làm gì |
| :--- | :--- | :--- | :--- |
| **`Throwable`** | Tổ tiên chung | | Không dùng trực tiếp |
| **`Error`** | Sự cố nặng của máy ảo Java | `OutOfMemoryError`, `StackOverflowError` | Thường **không** bắt. Sửa nguyên nhân |
| **`Exception`** | Chuyện bất thường mà chương trình có thể xử lý | `IOException`, `SQLException` | Bắt, hoặc báo lên |
| **`RuntimeException`** | Con của `Exception`, thường do **code viết sai** | `NullPointerException`, `IllegalArgumentException` | Sửa code. Bắt khi có lý do rõ ràng |

Vì là cây kế thừa, nên `catch` một lớp cha sẽ bắt được mọi lớp con. Đó là [tính đa hình](../oop/06-polymorphism.md):

```java
public class Main {
    public static void main(String[] args) {
        try {
            Integer.parseInt("abc");
        } catch (RuntimeException e) {                                    // bắt bằng lớp cha
            System.out.println(e.getClass().getSimpleName());
            System.out.println(e instanceof NumberFormatException);
            System.out.println(e instanceof IllegalArgumentException);   // cha của NumberFormatException
            System.out.println(e instanceof Exception);
        }
    }
}
```

**Kết quả:**

```text
NumberFormatException
true
true
true
```

`Exception` còn được chia thành hai nhóm: **checked** (trình biên dịch bắt bạn phải xử lý) và **unchecked** (không bắt). Đó là chuyện của [bài 3](./03-checked-and-unchecked.md).

### 4.2. Error: khi quán cháy

```java
public class Main {
    static int depth = 0;

    static void callMyself() {
        depth++;
        callMyself();                   // quên điều kiện dừng
    }

    public static void main(String[] args) {
        try {
            callMyself();
        } catch (StackOverflowError e) {
            System.out.println("deeper than 1000 calls: " + (depth > 1000));
            System.out.println(e.getClass().getSuperclass().getName());
            System.out.println("is an Exception: " + ((Object) e instanceof Exception));
        }
    }
}
```

**Kết quả:**

```text
deeper than 1000 calls: true
java.lang.VirtualMachineError
is an Exception: false
```

Hàm tự gọi mình mãi, chồng đĩa cao quá thì đổ: `StackOverflowError`. Ở đây ta bắt chỉ để **xem mặt** nó. Trong code thật, đừng bắt `Error`: hãy sửa hàm cho có điều kiện dừng.

Cha của `StackOverflowError` là `VirtualMachineError`, một nhánh của `Error`. Nó **không phải** là `Exception`, nên `catch (Exception e)` không bắt được nó.

---

## 5. Những gương mặt hay gặp

### 5.1. Tám exception phổ biến

Một chương trình cố tình phạm tám lỗi, mỗi lỗi một dòng:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static void breakSomething(int n) {
        String name = null;
        Object text = "hello";
        switch (n) {
            case 1 -> System.out.println(10 / 0);
            case 2 -> System.out.println(name.length());
            case 3 -> System.out.println(new int[]{1, 2, 3}[3]);
            case 4 -> System.out.println("java".charAt(9));
            case 5 -> System.out.println((Integer) text);
            case 6 -> System.out.println(Integer.parseInt("12.5"));
            case 7 -> List.of("a", "b").add("c");
            case 8 -> new ArrayList<String>().iterator().next();
            default -> { }
        }
    }

    public static void main(String[] args) {
        for (int i = 1; i <= 8; i++) {
            try {
                breakSomething(i);
            } catch (RuntimeException e) {
                System.out.println(i + ". " + e.getClass().getSimpleName() + ": " + e.getMessage());
            }
        }
    }
}
```

**Kết quả:**

```text
1. ArithmeticException: / by zero
2. NullPointerException: Cannot invoke "String.length()" because "name" is null
3. ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3
4. StringIndexOutOfBoundsException: Index 9 out of bounds for length 4
5. ClassCastException: class java.lang.String cannot be cast to class java.lang.Integer (java.lang.String and java.lang.Integer are in module java.base of loader 'bootstrap')
6. NumberFormatException: For input string: "12.5"
7. UnsupportedOperationException: null
8. NoSuchElementException: null
```

| Exception | Nghĩa là | Xem lại |
| :--- | :--- | :--- |
| `ArithmeticException` | Chia số nguyên cho 0 | Số chia lấy từ đâu? |
| `NullPointerException` | Dùng biến đang là `null` | Biến đó được gán ở đâu, có nhánh nào quên không? |
| `ArrayIndexOutOfBoundsException` | Ra ngoài mảng | Vòng lặp dùng `<=` hay `<`? |
| `StringIndexOutOfBoundsException` | Ra ngoài chuỗi | Chuỗi có ngắn hơn bạn nghĩ không? |
| `ClassCastException` | Ép kiểu sai | Kiểm tra bằng `instanceof` trước khi ép |
| `NumberFormatException` | Chuỗi không phải số | Dữ liệu người dùng gõ, khoảng trắng thừa |
| `UnsupportedOperationException` | Đối tượng không cho làm việc này | Danh sách từ `List.of` là loại không sửa được |
| `NoSuchElementException` | Lấy phần tử khi không còn gì | Gọi `hasNext()` hoặc `isEmpty()` trước |

Để ý dòng 7 và 8: lời nhắn là `null`. Không phải exception nào cũng có lời nhắn, khi đó tên lớp và số dòng là tất cả những gì bạn có.

Hai cái nữa bạn sẽ tự ném rất nhiều: `IllegalArgumentException` (đưa vào giá trị vô lý) và `IllegalStateException` (gọi không đúng lúc). Ngoài ra còn `ConcurrentModificationException`, đã có kỹ trong [bài Iterator](../collections/17-iterator.md#3-xóa-trong-lúc-duyệt).

### 5.2. Những chỗ tưởng có lỗi mà lại không

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(1.0 / 0);
        System.out.println(0.0 / 0);
        System.out.println(Integer.MAX_VALUE + 1);

        String name = null;
        System.out.println("Hello " + name);

        System.out.println(Math.addExact(Integer.MAX_VALUE, 1));
    }
}
```

**Kết quả:**

```text
Infinity
NaN
-2147483648
Hello null
Exception in thread "main" java.lang.ArithmeticException: integer overflow
	at java.base/java.lang.Math.addExact(Math.java:911)
	at Main.main(Main.java:10)
```

- Chia **số thực** cho 0 không ném gì, chỉ ra `Infinity` hoặc `NaN` (không phải số).
- Cộng quá giới hạn của `int` thì **quay vòng** thành số âm, hoàn toàn im lặng. Muốn được báo thì dùng `Math.addExact`.
- Nối chuỗi với `null` ra chữ `null`. Đó là lý do có những email mở đầu bằng "Xin chào null".

---

## 6. Tự mình báo lỗi bằng throw

Bạn không chỉ nhận exception, bạn còn **ném** được. Hàm nhận dữ liệu vô lý thì nên báo ngay, thay vì cố làm tiếp:

```java
public class Main {
    static int stock = 5;

    static void sell(int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("quantity must be positive, got " + quantity);
        }
        if (quantity > stock) {
            throw new IllegalStateException("only " + stock + " left, cannot sell " + quantity);
        }
        stock -= quantity;
        System.out.println("sold " + quantity + ", " + stock + " left");
    }

    public static void main(String[] args) {
        int[] orders = {2, -3, 10, 3};
        for (int q : orders) {
            try {
                sell(q);
            } catch (IllegalArgumentException | IllegalStateException e) {
                System.out.println("rejected: " + e.getMessage());
            }
        }
    }
}
```

**Kết quả:**

```text
sold 2, 3 left
rejected: quantity must be positive, got -3
rejected: only 3 left, cannot sell 10
sold 3, 0 left
```

Tách ra từng phần: `new IllegalArgumentException("...")` là **tạo** đối tượng, `throw` là **ném** nó đi. Gặp `throw`, hàm dừng ngay tại đó, y như gặp `return`.

Hãy thử bỏ hai câu `if`. Đơn `-3` sẽ làm kho **tăng** thêm 3 quyển, không ai hay biết.

> [!TIP]
> Viết lời nhắn sao cho người đọc không phải mở code: nói **quy định là gì** và **đã nhận được gì**. So sánh `"invalid"` với `"quantity must be positive, got -3"`.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Dòng nào được in?

```java
public class Main {
    static int parse(String s) {
        System.out.print("[" + s + "]");
        return Integer.parseInt(s);
    }

    public static void main(String[] args) {
        try {
            int total = parse("1") + parse("x") + parse("3");
            System.out.println(total);
        } catch (NumberFormatException e) {
            System.out.println(" stop");
        }
    }
}
```

**Kết quả:**

```text
[1][x] stop
```

Java tính từ trái sang phải. Tới `parse("x")` thì hỏng, nên `parse("3")` **không hề được gọi**, và `total` cũng không có giá trị nào.

### 7.2. Bắt nhầm người

```java
public class Main {
    public static void main(String[] args) {
        try {
            try {
                Object o = "text";
                Integer n = (Integer) o;
            } catch (NullPointerException e) {
                System.out.println("inner");
            }
            System.out.println("between");
        } catch (RuntimeException e) {
            System.out.println("outer " + e.getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
outer ClassCastException
```

`catch` bên trong chỉ nhận `NullPointerException`, mà đây là `ClassCastException`, nên nó đi tiếp ra ngoài. Dòng `between` nằm trên đường đi nên bị bỏ qua.

### 7.3. Tạo mà không ném

```java
public class Main {
    static void check(int age) {
        if (age < 0) {
            new IllegalArgumentException("negative age");
        }
        System.out.println("age ok: " + age);
    }

    public static void main(String[] args) {
        check(-5);
    }
}
```

**Kết quả:**

```text
age ok: -5
```

Thiếu chữ `throw`. Exception chỉ là một đối tượng, tạo ra rồi để đó thì chẳng có chuyện gì xảy ra. Trình biên dịch cũng không cảnh báo, nên lỗi này rất khó nhìn thấy.

---

## 8. Ví dụ tổng hợp: nhận đơn trà sữa

Quán nhận đơn dạng chữ: `tên món, số lượng, giá`. Trong đó có dòng gõ sai. Yêu cầu: dòng nào hỏng thì **báo rõ dòng số mấy, hỏng gì**, những dòng khác vẫn tính bình thường.

```java
public class Main {
    static int parseNumber(String text, String field) {
        try {
            return Integer.parseInt(text.trim());
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException(field + " is not a number: \"" + text.trim() + "\"", e);
        }
    }

    static int lineTotal(String line) {
        String[] parts = line.split(",");
        if (parts.length != 3) {
            throw new IllegalArgumentException("expected 3 parts, got " + parts.length);
        }
        int quantity = parseNumber(parts[1], "quantity");
        int price = parseNumber(parts[2], "price");
        if (quantity <= 0) {
            throw new IllegalArgumentException("quantity must be positive, got " + quantity);
        }
        return quantity * price;
    }

    public static void main(String[] args) {
        String[] lines = {
            "matcha, 2, 35000",
            "peach tea, hai, 30000",
            "coffee, 1",
            "milk tea, -1, 40000",
            "lemon tea, 3, 20000"
        };

        int total = 0;
        int failed = 0;
        for (int i = 0; i < lines.length; i++) {
            try {
                total += lineTotal(lines[i]);
            } catch (IllegalArgumentException e) {
                failed++;
                System.out.println("Line " + (i + 1) + ": " + e.getMessage());
            }
        }
        System.out.println("Total: " + total + ", failed lines: " + failed);
    }
}
```

**Kết quả:**

```text
Line 2: quantity is not a number: "hai"
Line 3: expected 3 parts, got 2
Line 4: quantity must be positive, got -1
Total: 130000, failed lines: 3
```

Ba điều đáng học ở đây:

1. **`try` nằm trong vòng lặp.** Mỗi dòng có một cơ hội riêng. Đặt `try` bao ngoài vòng lặp thì hỏng dòng 2 là bỏ luôn dòng 3, 4, 5.
2. **`parseNumber` dịch lỗi.** `For input string: "hai"` không cho biết ô nào sai. `quantity is not a number: "hai"` thì có.
3. **Nơi phát hiện và nơi xử lý tách nhau.** `lineTotal` chỉ biết dòng này sai. Còn bỏ qua hay dừng lại là quyết định của `main`.

---

## 9. Lộ trình 6 bài Exceptions

![Lộ trình sáu bài: làm quen, try catch finally, checked và unchecked, tự tạo exception, try-with-resources, quy tắc thực tế](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/01-roadmap.png)

| Bài | Bạn sẽ trả lời được |
| :--- | :--- |
| **1. Làm quen với ngoại lệ** | Exception là gì, đi đâu, đọc thế nào? |
| [2. try, catch, finally](./02-try-catch-finally.md) | Dòng nào chạy, dòng nào bị bỏ? `finally` có luôn chạy không? |
| [3. Checked và unchecked](./03-checked-and-unchecked.md) | Vì sao có lỗi trình biên dịch bắt xử lý, có lỗi thì không? |
| [4. Tự tạo exception](./04-custom-exceptions.md) | Đặt tên riêng cho lỗi của mình để làm gì? |
| [5. try-with-resources](./05-try-with-resources.md) | Làm sao để không bao giờ quên đóng file, đóng kết nối? |
| [6. Quy tắc thực tế](./06-best-practices.md) | Bắt ở đâu, ghi log thế nào, điều gì không được làm? |

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Hoảng khi thấy chữ đỏ, không đọc | Dòng đầu và dòng `at` đầu tiên của bạn đã đủ để tìm ra |
| 2 | Đọc stack trace từ dưới lên | Dòng `at` trên cùng mới là nơi xảy ra |
| 3 | Bỏ qua `Caused by` | Sửa phần hậu quả, nguyên nhân còn nguyên. Đọc `Caused by` **cuối cùng** |
| 4 | Chụp màn hình mỗi dòng đầu khi hỏi bài | Người giúp không biết ở đâu. Chép cả stack trace |
| 5 | Trả về `-1` hay `null` để báo lỗi | Nơi gọi quên kiểm tra. Ném exception |
| 6 | Viết `new IllegalArgumentException(...)` mà quên `throw` | Không có chuyện gì xảy ra |
| 7 | Bắt `Error` rồi chạy tiếp | Máy ảo đã trong tình trạng xấu. Sửa nguyên nhân |
| 8 | Tưởng `catch (Exception e)` bắt được tất cả | `Error` thì không |
| 9 | Lời nhắn chung chung như `"error"` | Ghi quy định và giá trị đã nhận |
| 10 | Đặt `try` bao cả vòng lặp khi muốn bỏ qua từng dòng hỏng | Hỏng một là bỏ hết. Đặt `try` **trong** vòng lặp |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Exception** là một đối tượng báo chuyện bất thường, mang theo loại lỗi, lời nhắn và dấu vết.
> - `throw` là ném, `catch` là bắt. Ném thì hàm dừng ngay.
> - Exception **đi ngược lên** từng hàm trong call stack, gặp `catch` hợp đầu tiên thì dừng. Không ai bắt thì luồng kết thúc.
> - Đọc stack trace: dòng đầu là **chuyện gì**, dòng `at` đầu tiên có file của bạn là **ở đâu**, `Caused by` cuối cùng là **gốc rễ**.
> - `Throwable` có hai con: **`Error`** (máy ảo gặp nạn, đừng bắt) và **`Exception`**. `RuntimeException` là con của `Exception`, thường do code sai.
> - Báo lỗi bằng exception tốt hơn trả về `-1`, vì quên xử lý thì nó không im lặng.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Đọc biên bản

Nhìn stack trace này và trả lời: chuyện gì xảy ra, ở hàm nào, dòng mấy, và ai đã gọi hàm đó?

```text
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 5
	at Exam.lastScore(Exam.java:22)
	at Exam.printSummary(Exam.java:14)
	at Exam.main(Exam.java:6)
```

<details>
<summary><b>Gợi ý</b></summary>

Mảng có 5 phần tử thì chỉ số lớn nhất là bao nhiêu? Dòng `at` nào ở trên cùng?

</details>

<details>
<summary><b>Lời giải</b></summary>

- **Chuyện gì:** lấy phần tử số 5 của một mảng chỉ có 5 phần tử. Chỉ số hợp lệ là 0 đến 4.
- **Ở đâu:** hàm `lastScore`, dòng 22 của file `Exam.java`.
- **Ai gọi:** `printSummary` ở dòng 14, còn `printSummary` được `main` gọi ở dòng 6.

Tên hàm là "điểm cuối cùng", nên rất có thể dòng 22 viết `scores[scores.length]`. Đúng phải là `scores[scores.length - 1]`.

</details>

### 12.2. Vừa: Máy tính không sập

Viết hàm `calculate(String a, String op, String b)` nhận ba chuỗi và trả về kết quả `int`. Hỗ trợ `+`, `-`, `*`, `/`. Dữ liệu sai thì ném `IllegalArgumentException` có lời nhắn rõ ràng. `main` thử năm phép tính, phép nào hỏng thì in lý do.

**Kết quả cần in ra:**

```text
6 * 7 = 42
6 / 0 -> cannot divide 6 by zero
six + 1 -> not a number: six
6 % 4 -> unknown operator: %
9 - 10 = -1
```

<details>
<summary><b>Gợi ý</b></summary>

Có hai loại lỗi sẵn của Java cần "dịch" sang lời dễ hiểu: `NumberFormatException` và chia cho 0. Với chia cho 0, kiểm tra trước bằng `if` thì gọn hơn là bắt.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static int number(String s) {
        try {
            return Integer.parseInt(s);
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException("not a number: " + s, e);
        }
    }

    static int calculate(String a, String op, String b) {
        int x = number(a);
        int y = number(b);
        if (op.equals("/") && y == 0) {
            throw new IllegalArgumentException("cannot divide " + x + " by zero");
        }
        return switch (op) {
            case "+" -> x + y;
            case "-" -> x - y;
            case "*" -> x * y;
            case "/" -> x / y;
            default -> throw new IllegalArgumentException("unknown operator: " + op);
        };
    }

    public static void main(String[] args) {
        String[][] tests = {{"6", "*", "7"}, {"6", "/", "0"}, {"six", "+", "1"}, {"6", "%", "4"}, {"9", "-", "10"}};
        for (String[] t : tests) {
            try {
                System.out.println(String.join(" ", t) + " = " + calculate(t[0], t[1], t[2]));
            } catch (IllegalArgumentException e) {
                System.out.println(String.join(" ", t) + " -> " + e.getMessage());
            }
        }
    }
}
```

Trong `switch` dạng mũi tên, nhánh `default` được phép `throw` thay cho trả về một giá trị.

</details>

### 12.3. Khó: Lần tới gốc rễ

Mỗi exception có `getCause()` trả về nguyên nhân, hoặc `null` nếu không có. Viết hàm `rootCause(Throwable t)` lần theo dây nguyên nhân tới tận cùng, và hàm `printChain` in cả dây.

**Kết quả cần in ra** cho một lỗi ba tầng:

```text
RuntimeException: payment failed
  IllegalStateException: cannot save invoice 17
    IOException: disk is full
root: disk is full
```

<details>
<summary><b>Gợi ý</b></summary>

Giống đi dọc một [danh sách liên kết](../collections/04-linked-list.md): `getCause()` đóng vai trò `next`. Dừng khi nó là `null`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static Throwable rootCause(Throwable t) {
        while (t.getCause() != null) {
            t = t.getCause();
        }
        return t;
    }

    static void printChain(Throwable t) {
        String indent = "";
        while (t != null) {
            System.out.println(indent + t.getClass().getSimpleName() + ": " + t.getMessage());
            indent += "  ";
            t = t.getCause();
        }
    }

    public static void main(String[] args) {
        Exception disk = new java.io.IOException("disk is full");
        Exception save = new IllegalStateException("cannot save invoice 17", disk);
        Exception pay = new RuntimeException("payment failed", save);

        printChain(pay);
        System.out.println("root: " + rootCause(pay).getMessage());
    }
}
```

Khách thấy "thanh toán thất bại", nhưng việc phải làm là **dọn ổ đĩa**. Vì vậy khi sửa lỗi, luôn tìm tới nguyên nhân cuối cùng.

</details>

---

## 13. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Exception là gì?</summary>

Một đối tượng mô tả chuyện bất thường xảy ra lúc chương trình đang chạy. Nó mang theo loại lỗi (tên lớp), lời nhắn và dấu vết các hàm.

</details>

<details>
<summary><b>Câu 2:</b> Lỗi biên dịch khác exception thế nào?</summary>

Lỗi biên dịch xảy ra trước khi chạy, chương trình chưa hề bắt đầu. Exception xảy ra trong lúc chạy.

</details>

<details>
<summary><b>Câu 3:</b> <code>throw</code> và <code>catch</code> làm gì?</summary>

`throw` phát ra một exception và dừng hàm tại đó. `catch` nhận exception và xử lý để chương trình chạy tiếp.

</details>

<details>
<summary><b>Câu 4:</b> Ném exception hơn trả về <code>-1</code> ở điểm nào?</summary>

Nơi gọi quên kiểm tra `-1` thì chương trình chạy tiếp với dữ liệu sai. Quên xử lý exception thì nó dừng ngay, kèm lý do và vị trí.

</details>

<details>
<summary><b>Câu 5:</b> Ba thông tin quan trọng nhất trong một exception là gì?</summary>

Tên lớp (loại lỗi), lời nhắn từ `getMessage()`, và stack trace.

</details>

<details>
<summary><b>Câu 6:</b> Viết <code>new IllegalArgumentException("x");</code> mà không có <code>throw</code> thì sao?</summary>

Không có gì xảy ra. Đó chỉ là tạo ra một đối tượng rồi bỏ đi.

</details>

### Exception đi đâu

<details>
<summary><b>Câu 7:</b> Call stack là gì?</summary>

Danh sách các hàm đang được gọi dở. Hàm được gọi sau nằm trên, xong trước.

</details>

<details>
<summary><b>Câu 8:</b> Exception lan truyền thế nào?</summary>

Hàm hiện tại không bắt thì bị cắt ngang, exception chuyển lên hàm đã gọi nó, cứ thế tới khi gặp `catch` phù hợp.

</details>

<details>
<summary><b>Câu 9:</b> Các dòng nằm sau chỗ ném trong khối <code>try</code> có chạy không?</summary>

Không. Chương trình nhảy thẳng tới `catch` phù hợp. Vì vậy đừng đặt việc bắt buộc phải làm, như đóng file, ở cuối khối `try`. Chỗ của nó là `finally`.

</details>

<details>
<summary><b>Câu 10:</b> Bắt được exception rồi thì chương trình chạy tiếp từ đâu?</summary>

Từ dòng ngay sau toàn bộ khối `try/catch`, không quay lại chỗ đã hỏng.

</details>

<details>
<summary><b>Câu 11:</b> Không ai bắt exception thì chuyện gì xảy ra?</summary>

Máy ảo in stack trace và kết thúc luồng đó. Chương trình chỉ có luồng `main` thì dừng luôn, mã thoát là 1.

</details>

<details>
<summary><b>Câu 12:</b> Một exception trong Spring Boot có làm sập cả server không?</summary>

Không. Spring đã bắt ở ngoài cùng, yêu cầu đó nhận mã 500, các yêu cầu khác vẫn chạy.

</details>

### Đọc stack trace

<details>
<summary><b>Câu 13:</b> Dòng đầu tiên của stack trace cho biết gì?</summary>

Luồng, tên lớp exception và lời nhắn. Ví dụ `Exception in thread "main" java.lang.ArithmeticException: / by zero`. Đọc dòng này trước, thường đã đoán được một nửa.

</details>

<details>
<summary><b>Câu 14:</b> Trong các dòng <code>at</code>, dòng nào là nơi xảy ra lỗi?</summary>

Dòng trên cùng. Các dòng dưới là những hàm đã gọi nó. Mỗi dòng có tên file và số dòng, ví dụ `Main.java:12`. Trong IntelliJ bấm vào là nhảy tới đúng chỗ.

</details>

<details>
<summary><b>Câu 15:</b> Mấy dòng đầu là <code>java.base/...</code> thì phải làm gì?</summary>

Lướt qua, tìm dòng đầu tiên có tên file của mình. Thư viện của Java hiếm khi sai. Thường là code của bạn đã đưa cho nó một giá trị không hợp lệ.

</details>

<details>
<summary><b>Câu 16:</b> <code>Caused by</code> nghĩa là gì?</summary>

Exception phía trên được gây ra bởi exception này. Có nhiều `Caused by` thì cái cuối cùng là gốc rễ.

</details>

<details>
<summary><b>Câu 17:</b> <code>... 5 more</code> nghĩa là gì?</summary>

Còn 5 dòng nữa trùng với phần đã in ở trên, được lược bớt. Muốn xem đủ thì tìm lên phần in phía trên, các dòng đó nằm ở cuối.

</details>

<details>
<summary><b>Câu 18:</b> Từ Java 14, lời nhắn của <code>NullPointerException</code> có gì hay?</summary>

Nó chỉ đích danh biểu thức nào đang là `null` và phương thức nào không gọi được.

</details>

### Cây gia đình

<details>
<summary><b>Câu 19:</b> Vẽ cây <code>Throwable</code>.</summary>

`Throwable` có hai con là `Error` và `Exception`. `Exception` có con là `RuntimeException`, và các lớp khác như `IOException`, `SQLException`.

</details>

<details>
<summary><b>Câu 20:</b> <code>Error</code> khác <code>Exception</code> thế nào?</summary>

`Error` là sự cố của máy ảo như hết bộ nhớ, thường không cứu được nên không nên bắt. `Exception` là chuyện chương trình có thể xử lý.

</details>

<details>
<summary><b>Câu 21:</b> <code>catch (Exception e)</code> có bắt được <code>StackOverflowError</code> không?</summary>

Không, vì nó là con của `Error`, không phải của `Exception`.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao <code>catch (RuntimeException e)</code> bắt được <code>NumberFormatException</code>?</summary>

Vì `NumberFormatException` là con cháu của `RuntimeException`. `catch` lớp cha thì bắt được mọi lớp con.

</details>

<details>
<summary><b>Câu 23:</b> <code>StackOverflowError</code> thường do đâu?</summary>

Hàm gọi lại chính nó mà không có điều kiện dừng, làm chồng lời gọi quá cao.

</details>

### Những exception hay gặp

<details>
<summary><b>Câu 24:</b> Khi nào gặp <code>NullPointerException</code>?</summary>

Khi gọi phương thức hoặc lấy thuộc tính trên một biến đang là `null`.

</details>

<details>
<summary><b>Câu 25:</b> Khi nào gặp <code>ClassCastException</code>?</summary>

Khi ép một đối tượng sang kiểu mà nó không phải. Nên kiểm tra bằng `instanceof` trước.

</details>

<details>
<summary><b>Câu 26:</b> <code>List.of("a").add("b")</code> ném gì? Vì sao?</summary>

`UnsupportedOperationException`, vì danh sách từ `List.of` không cho sửa.

</details>

<details>
<summary><b>Câu 27:</b> <code>1 / 0</code> và <code>1.0 / 0</code> khác nhau thế nào?</summary>

Số nguyên thì ném `ArithmeticException`. Số thực thì ra `Infinity`, không ném gì.

</details>

<details>
<summary><b>Câu 28:</b> <code>Integer.MAX_VALUE + 1</code> có ném exception không?</summary>

Không, nó quay vòng thành số âm. Muốn được báo thì dùng `Math.addExact`.

</details>

<details>
<summary><b>Câu 29:</b> <code>IllegalArgumentException</code> và <code>IllegalStateException</code> dùng khi nào?</summary>

Cái đầu khi giá trị đưa vào vô lý. Cái sau khi đối tượng đang ở trạng thái không cho làm việc đó, ví dụ bán khi kho đã hết.

</details>

<details>
<summary><b>Câu 30:</b> Xử lý một danh sách, muốn bỏ qua phần tử hỏng thì đặt <code>try</code> ở đâu?</summary>

Bên trong vòng lặp, để mỗi phần tử được thử riêng.

</details>

---

| [« Phần Generics: Dùng trong dự án thật](../generics/06-best-practices.md) | [Về đầu trang](#bài-1-làm-quen-với-ngoại-lệ-exception) | [Bài 2: try, catch, finally »](./02-try-catch-finally.md) |
| :--- | :---: | ---: |
