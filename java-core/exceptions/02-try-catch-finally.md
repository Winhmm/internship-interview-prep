# Bài 2: Bắt và dọn dẹp (try, catch, finally)

> **Java Core · Exceptions · Bài 2/6**
>
> Ai học Java cũng viết được `try/catch`. Nhưng hỏi "dòng nào chạy, dòng nào bị bỏ, theo thứ tự nào" thì nhiều người đi làm vài năm vẫn trả lời sai, nhất là khi có `return` nằm trong `finally`. Bài này đi từng bước một, mỗi bước đều chạy thật, để bạn **nhìn** được đường đi của chương trình thay vì học thuộc.

**Sau bài này bạn sẽ nắm được:**

- [x] Chỉ ra chính xác dòng nào chạy khi có và không có exception
- [x] Viết nhiều `catch` đúng thứ tự, và gộp bằng dấu `|`
- [x] Hiểu `finally` chạy khi nào, và ba trường hợp nó không chạy
- [x] Tránh ba cái bẫy của `finally`: `return`, đổi giá trị, ném đè
- [x] Bắt rồi ném lại, lồng `try` trong `try`
- [x] Viết vòng lặp thử lại, và nhập liệu không bao giờ sập

**Bản đồ bài học:**

```mermaid
mindmap
  root((try catch finally))
    try
      Chỉ bọc phần có thể hỏng
      Hỏng là nhảy ngay
    catch
      Con trước cha sau
      Gộp bằng dấu gạch đứng
      Ném lại
    finally
      Luôn chạy
      Dùng để dọn dẹp
      Trừ System.exit
    Bẫy
      return trong finally
      Ném trong finally
    Áp dụng
      Thử lại
      Nhập liệu
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **diễn viên xiếc đi dây**: `try` là đi trên dây, `catch` là tấm lưới bên dưới, `finally` là tắt đèn dọn sân khấu. Đi được hay ngã thì sân khấu vẫn phải dọn.
> 2. Khi dạy, in một đoạn code có 5 câu `println`, cho học sinh dùng ngón tay **đi theo** đường chạy. Đi hai lần: một lần êm, một lần hỏng.
> 3. Mục 4 toàn câu đố phỏng vấn. Đừng học thuộc đáp án, hãy đọc phần "vì sao".

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Làm quen với ngoại lệ](./01-overview.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [try và catch](#1-try-và-catch)
2. [Nhiều loại lỗi, nhiều cách xử lý](#2-nhiều-loại-lỗi-nhiều-cách-xử-lý)
3. [finally: luôn chạy](#3-finally-luôn-chạy)
4. [Ba cái bẫy của finally](#4-ba-cái-bẫy-của-finally)
5. [Lồng nhau và ném lại](#5-lồng-nhau-và-ném-lại)
6. [Hai việc hay gặp nhất](#6-hai-việc-hay-gặp-nhất)
7. [Bên trong máy ảo Java](#7-bên-trong-máy-ảo-java)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: máy rút tiền](#9-ví-dụ-tổng-hợp-máy-rút-tiền)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tối nay rạp xiếc có tiết mục đi dây. Trước giờ diễn, đạo diễn dặn ba điều:

1. **"Cô Lan đi trên dây."** Phần nguy hiểm, có thể ngã.
2. **"Nếu cô Lan ngã, lưới số 1 đỡ. Nếu dây đứt, đội kỹ thuật vào."** Mỗi loại sự cố có người lo riêng.
3. **"Dù chuyện gì xảy ra, cuối tiết mục phải tắt đèn, thu dây."** Diễn thành công cũng dọn, ngã cũng dọn. Không dọn thì tiết mục sau vấp phải dây.

Có một điều đạo diễn **không** dặn mà ai cũng hiểu: ngã rồi thì **không** leo lên diễn tiếp từ giữa dây. Đoạn còn lại của tiết mục bị bỏ.

Ba lời dặn đó chính là `try`, `catch` và `finally`.

![Diễn viên đi trên dây là try, tấm lưới là catch, tắt đèn dọn sân khấu là finally](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`try`** | Khối code có thể gặp chuyện | Đi trên dây |
| **`catch`** | Khối xử lý một loại exception | Tấm lưới, đội kỹ thuật |
| **`finally`** | Khối luôn chạy, dù êm hay hỏng | Tắt đèn, thu dây |
| **Multi-catch** | Một `catch` nhận nhiều loại, cách nhau bằng dấu `\|` | Một đội lo hai việc |
| **Ném lại (rethrow)** | Bắt rồi, làm vài việc, rồi ném đi tiếp | Sơ cứu xong chuyển lên bệnh viện |
| **Che mất (mask)** | Exception sau làm mất dấu exception trước | Vụ sau ồn hơn, không ai nhớ vụ trước |
| **Thử lại (retry)** | Hỏng thì làm lại vài lần | Gọi điện máy bận thì gọi lại |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 3.1, 6.1 | Viết được `try/catch/finally` đúng |
| **Lần hai** | 2.3, 3.2, 3.3, 5, 6.2, 9 | Dùng thành thạo trong bài tập và dự án |
| **Khi ôn phỏng vấn** | 4, 7, 8 | Giải được mọi câu đố về `finally` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. try và catch

### 1.1. Hai con đường

Cùng một đoạn code, chạy hai lần: một lần êm, một lần hỏng.

```java
public class Main {
    static void show(String text) {
        System.out.println("--- " + text);
        try {
            System.out.println("1. before");
            int n = Integer.parseInt(text);
            System.out.println("2. after, n = " + n);
        } catch (NumberFormatException e) {
            System.out.println("3. catch");
        }
        System.out.println("4. the end");
    }

    public static void main(String[] args) {
        show("42");
        show("abc");
    }
}
```

**Kết quả:**

```text
--- 42
1. before
2. after, n = 42
4. the end
--- abc
1. before
3. catch
4. the end
```

![Hai đường đi: không lỗi thì bỏ qua catch, có lỗi thì bỏ phần còn lại của try](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/02-flow.png)

| | Dòng 1 | Dòng 2 | Dòng 3 (`catch`) | Dòng 4 |
| :--- | :---: | :---: | :---: | :---: |
| Không có lỗi | Có | Có | Không | Có |
| Có lỗi | Có | **Không** | Có | Có |

Hỏng ở đâu thì nhảy **ngay tại đó** vào `catch`. Xong `catch` thì đi tiếp ra ngoài, **không quay lại** trong `try`.

### 1.2. Bọc bao nhiêu là vừa?

Bọc cả trăm dòng vào một `try` thì khi có lỗi, bạn không biết dòng nào hỏng. Bọc từng dòng một thì rối mắt. Quy tắc: bọc **một việc trọn vẹn**, tức là những dòng mà nếu một dòng hỏng thì các dòng sau cũng vô nghĩa.

```java
public class Main {
    public static void main(String[] args) {
        String quantityText = "3";
        String priceText = "35k";

        int total = 0;                                   // khai báo ngoài để dùng được sau try
        try {
            int quantity = Integer.parseInt(quantityText);
            int price = Integer.parseInt(priceText);     // hỏng ở đây
            total = quantity * price;                    // không có giá thì dòng này vô nghĩa
        } catch (NumberFormatException e) {
            System.out.println("Wrong number. " + e.getMessage());
        }
        System.out.println("total = " + total);
    }
}
```

**Kết quả:**

```text
Wrong number. For input string: "35k"
total = 0
```

Biến khai báo **trong** `try` thì ra ngoài là mất, kể cả trong `catch`. Muốn dùng sau thì khai báo trước `try`, như `total` ở trên.

### 1.3. Lấy thông tin từ exception

```java
public class Main {
    public static void main(String[] args) {
        try {
            int price = Integer.parseInt("35k");
        } catch (NumberFormatException e) {
            System.out.println("getMessage: " + e.getMessage());
            System.out.println("toString  : " + e);
            e.printStackTrace();
        }
        System.out.println("still running");
    }
}
```

**Kết quả:**

```text
getMessage: For input string: "35k"
toString  : java.lang.NumberFormatException: For input string: "35k"
java.lang.NumberFormatException: For input string: "35k"
	at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
	at java.base/java.lang.Integer.parseInt(Integer.java:662)
	at java.base/java.lang.Integer.parseInt(Integer.java:778)
	at Main.main(Main.java:4)
still running
```

| Gọi | Cho gì | Dùng khi |
| :--- | :--- | :--- |
| `e.getMessage()` | Chỉ lời nhắn | Báo cho người dùng, khi lời nhắn dễ hiểu |
| `e.toString()` hoặc `"" + e` | Tên lớp + lời nhắn | Ghi một dòng ngắn |
| `e.printStackTrace()` | Tất cả, kèm dấu vết | Lúc đang học và tìm lỗi. Dự án thật thì ghi log, xem [bài 6](./06-best-practices.md) |

> [!NOTE]
> `printStackTrace()` in ra kênh `System.err`, không phải `System.out`. Hai kênh này độc lập, nên trong IntelliJ có khi chữ đỏ xuất hiện lẫn lộn, trước hoặc sau dòng bạn mong đợi. Đó không phải lỗi thứ tự của chương trình.

---

## 2. Nhiều loại lỗi, nhiều cách xử lý

### 2.1. Mỗi loại một catch

```java
import java.util.List;

public class Main {
    static final List<String> PRICES = List.of("35000", "30000", "free");

    static void order(String index) {
        try {
            int i = Integer.parseInt(index);
            int price = Integer.parseInt(PRICES.get(i));
            System.out.println("price: " + price);
        } catch (NumberFormatException e) {
            System.out.println("not a number: " + e.getMessage());
        } catch (IndexOutOfBoundsException e) {
            System.out.println("no such item: " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        order("1");
        order("one");
        order("7");
        order("2");
    }
}
```

**Kết quả:**

```text
price: 30000
not a number: For input string: "one"
no such item: Index 7 out of bounds for length 3
not a number: For input string: "free"
```

Java dò các `catch` **từ trên xuống**, gặp cái đầu tiên phù hợp thì vào, và **chỉ vào một cái**. Những cái còn lại bị bỏ qua, giống `if / else if`.

Để ý đơn cuối: `order("2")` báo `not a number` nhưng thật ra số thứ tự `2` là đúng, chỉ có giá `free` là sai. Hai chỗ khác nhau cùng ném một loại lỗi thì `catch` không phân biệt được. Muốn phân biệt, tách thành hai `try`, hoặc tự tạo exception riêng như ở [bài 4](./04-custom-exceptions.md).

### 2.2. Con đứng trước, cha đứng sau

`NumberFormatException` là con của `IllegalArgumentException`. Đặt cha lên trước thì sao?

```java
public class Main {
    public static void main(String[] args) {
        try {
            Integer.parseInt("abc");
        } catch (IllegalArgumentException e) {
            System.out.println("general");
        } catch (NumberFormatException e) {
            System.out.println("specific");
        }
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: exception NumberFormatException has already been caught
        } catch (NumberFormatException e) {
          ^
```

Cha đã nhận hết rồi, con không bao giờ tới lượt. Trình biên dịch thấy ngay và từ chối. Cách nhớ: **lưới mắt nhỏ đặt trên, lưới mắt to đặt dưới cùng**.

![Các catch xếp như những tấm lưới, loại cụ thể ở trên, loại chung ở dưới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/02-catch-order.png)

### 2.3. Gộp nhiều loại bằng dấu gạch đứng

Hai loại lỗi xử lý y hệt nhau thì đừng chép code hai lần:

```java
public class Main {
    static String describe(String text) {
        try {
            char first = text.charAt(0);
            return first + " / " + Integer.parseInt(text);
        } catch (StringIndexOutOfBoundsException | NumberFormatException e) {
            return "bad input (" + e.getClass().getSimpleName() + ")";
        }
    }

    public static void main(String[] args) {
        System.out.println(describe("25"));
        System.out.println(describe(""));
        System.out.println(describe("abc"));
    }
}
```

**Kết quả:**

```text
2 / 25
bad input (StringIndexOutOfBoundsException)
bad input (NumberFormatException)
```

Hai điều kiện nhỏ hay bị hỏi:

- Các loại trong một `catch` **không được là cha con** của nhau. `NumberFormatException | IllegalArgumentException` bị từ chối, vì viết mỗi cha là đủ.
- Biến `e` lúc này là hằng, không gán lại được.

---

## 3. finally: luôn chạy

### 3.1. Ba tình huống, một kết quả

```java
public class Main {
    static void perform(String text) {
        try {
            System.out.println("walk the rope");
            System.out.println("length: " + text.length());
        } catch (NullPointerException e) {
            System.out.println("fall into the net");
        } finally {
            System.out.println("turn off the lights");
        }
        System.out.println("next show");
    }

    public static void main(String[] args) {
        perform("hello");
        System.out.println();
        perform(null);
    }
}
```

**Kết quả:**

```text
walk the rope
length: 5
turn off the lights
next show

walk the rope
fall into the net
turn off the lights
next show
```

Hai trường hợp đầu: êm cũng dọn, hỏng mà bắt được cũng dọn. Còn trường hợp thứ ba, hỏng mà **không ai bắt**:

```java
public class Main {
    static void perform() {
        try {
            System.out.println("walk the rope");
            throw new IllegalStateException("the rope broke");
        } finally {
            System.out.println("turn off the lights");
        }
    }

    public static void main(String[] args) {
        try {
            perform();
        } catch (IllegalStateException e) {
            System.out.println("director: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
walk the rope
turn off the lights
director: the rope broke
```

`perform` không có `catch`, chỉ có `finally`. Viết vậy hoàn toàn hợp lệ. Exception vẫn đi lên, nhưng **trên đường đi nó ghé `finally` trước**.

![Ba đường đi êm, bắt được, không bắt được đều đi qua finally](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/02-finally.png)

### 3.2. Kể cả khi đã return

```java
public class Main {
    static String check(int age) {
        try {
            if (age < 18) {
                return "denied";
            }
            return "welcome";
        } finally {
            System.out.println("checked age " + age);
        }
    }

    public static void main(String[] args) {
        System.out.println(check(15));

        for (int i = 1; i <= 3; i++) {
            try {
                if (i == 2) {
                    continue;
                }
                System.out.println("work " + i);
            } finally {
                System.out.println("clean " + i);
            }
        }
    }
}
```

**Kết quả:**

```text
checked age 15
denied
work 1
clean 1
clean 2
work 3
clean 3
```

`checked age 15` in ra **trước** `denied`. Lệnh `return` đã được quyết định, nhưng trước khi rời hàm, Java chạy xong `finally` đã. `break` và `continue` cũng vậy.

Đó là lý do `finally` là chỗ để **trả lại những gì đã mượn**: đóng file, trả kết nối, mở khóa.

### 3.3. Khi nào finally không chạy?

```java
public class Main {
    public static void main(String[] args) {
        try {
            System.out.println("working");
            System.exit(0);
        } finally {
            System.out.println("clean up");
        }
    }
}
```

**Kết quả:**

```text
working
```

Không có dòng `clean up`. `System.exit` tắt cả máy ảo ngay lập tức. Tổng cộng có ba trường hợp:

1. Gọi `System.exit()`.
2. Máy ảo bị tắt đột ngột: mất điện, lệnh `kill -9`.
3. Khối `try` không bao giờ kết thúc: vòng lặp vô hạn, chờ mãi mãi.

---

## 4. Ba cái bẫy của finally

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 4.1. return trong finally nuốt mất lỗi

```java
public class Main {
    @SuppressWarnings("finally")
    static int pay(int amount) {
        try {
            if (amount < 0) {
                throw new IllegalArgumentException("negative amount");
            }
            return amount;
        } finally {
            return 0;                       // ĐỪNG BAO GIỜ làm thế này
        }
    }

    public static void main(String[] args) {
        System.out.println(pay(500));
        System.out.println(pay(-500));
    }
}
```

**Kết quả:**

```text
0
0
```

Hai lần gọi đều ra `0`. Lần đầu mất kết quả đúng là 500. Lần hai còn tệ hơn: exception **biến mất không dấu vết**.

Vì sao? Lúc vào `finally`, Java đang cầm một việc dang dở: "trả về 500", hoặc "ném exception này". `return` trong `finally` là một **mệnh lệnh mới**, nên việc cũ bị vứt đi. `break` hay `continue` thoát ra khỏi `finally` cũng gây hậu quả y hệt.

> [!WARNING]
> Quy tắc không có ngoại lệ: **không bao giờ viết `return` trong `finally`**. IntelliJ và `javac -Xlint` đều cảnh báo chỗ này.

### 4.2. finally có đổi được giá trị trả về không?

```java
public class Main {
    static int number() {
        int x = 1;
        try {
            return x;
        } finally {
            x = 99;
        }
    }

    static StringBuilder text() {
        StringBuilder sb = new StringBuilder("one");
        try {
            return sb;
        } finally {
            sb.append(" ninety-nine");
        }
    }

    public static void main(String[] args) {
        System.out.println(number());
        System.out.println(text());
    }
}
```

**Kết quả:**

```text
1
one ninety-nine
```

Câu này rất hay gặp khi phỏng vấn. Gặp `return x`, Java **chép giá trị của `x` ra một chỗ riêng**, rồi mới chạy `finally`.

- `number()`: thứ được chép là số `1`. Sau đó `x` thành 99 cũng không ảnh hưởng tới bản chép.
- `text()`: thứ được chép là **địa chỉ** của `StringBuilder`. Đối tượng thì vẫn chỉ có một, nên `append` vào nó là người nhận cũng thấy.

![Với int thì bản chép giữ số 1, với StringBuilder thì bản chép vẫn trỏ tới cùng một đối tượng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/exceptions/02-return-copy.png)

Đây chính là chuyện "đưa bản sao vào hàm" ở [bài nhập môn](../basics/01-java-basics.md#94-đưa-bản-sao-vào-hàm), chỉ khác là lần này bản sao đi **ra**.

### 4.3. Ném trong finally che mất lỗi gốc

```java
public class Main {
    static void copyFile() {
        try {
            throw new IllegalStateException("disk is full");          // lỗi thật
        } finally {
            throw new IllegalStateException("cannot close the file");  // lỗi lúc dọn dẹp
        }
    }

    public static void main(String[] args) {
        try {
            copyFile();
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
cannot close the file
```

Bạn sẽ mất cả buổi đi tìm hiểu vì sao không đóng được file, trong khi nguyên nhân thật là **đầy ổ đĩa**. Chỉ một exception được bay lên, và cái sau đè cái trước.

Đây là lý do [try-with-resources](./05-try-with-resources.md) ra đời: nó giữ lại **cả hai**.

---

## 5. Lồng nhau và ném lại

### 5.1. Bắt, làm một việc, rồi ném tiếp

Đôi khi bạn chỉ muốn **ghi nhận** chứ không giải quyết được. Khi đó bắt, làm phần của mình, rồi ném lại:

```java
public class Main {
    static int failures = 0;

    static void pay(int amount) {
        try {
            if (amount > 100) {
                throw new IllegalStateException("bank refused " + amount);
            }
            System.out.println("paid " + amount);
        } catch (IllegalStateException e) {
            failures++;             // việc của mình: đếm
            throw e;                // chuyện còn lại: để người gọi quyết định
        }
    }

    public static void main(String[] args) {
        for (int amount : new int[]{50, 500, 80}) {
            try {
                pay(amount);
            } catch (IllegalStateException e) {
                System.out.println("tell the customer: " + e.getMessage());
            }
        }
        System.out.println("failures: " + failures);
    }
}
```

**Kết quả:**

```text
paid 50
tell the customer: bank refused 500
paid 80
failures: 1
```

`throw e` ném lại **chính đối tượng cũ**, nên dấu vết vẫn chỉ về nơi xảy ra đầu tiên. Rất tốt cho việc tìm lỗi.

### 5.2. Exception ném từ catch đi đâu?

```java
public class Main {
    public static void main(String[] args) {
        try {
            try {
                throw new IllegalStateException("first");
            } catch (IllegalStateException e) {
                System.out.println("A caught " + e.getMessage());
                throw new IllegalArgumentException("second");
            } catch (IllegalArgumentException e) {
                System.out.println("B caught " + e.getMessage());
            } finally {
                System.out.println("inner finally");
            }
        } catch (IllegalArgumentException e) {
            System.out.println("C caught " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
A caught first
inner finally
C caught second
```

B **không** bắt được `second`, dù đúng loại. Các `catch` cùng một `try` chỉ canh cho **khối `try`** đó, không canh cho nhau. Exception ném từ trong `catch` đi ra ngoài, ghé `finally`, rồi gặp C.

---

## 6. Hai việc hay gặp nhất

### 6.1. Nhập tới khi đúng thì thôi

Đây là bài tập mà gần như ai mới học cũng dính một cái bẫy. Đọc thử đoạn này và tìm lỗi:

```java
// CHẠY MÃI KHÔNG DỪNG khi người dùng gõ chữ
while (true) {
    try {
        int age = scanner.nextInt();
        break;
    } catch (InputMismatchException e) {
        System.out.println("Please type a number");
    }
}
```

Gõ `abc` một lần, màn hình in "Please type a number" **hàng nghìn lần**. Vì sao? `nextInt()` thấy `abc` không phải số nên ném lỗi, nhưng **không lấy chữ đó ra**. Vòng sau nó gặp lại đúng chữ `abc`, và cứ thế.

Cách an toàn: đọc **cả dòng** bằng `nextLine()`, rồi tự đổi sang số.

```java
import java.util.Scanner;

public class Main {
    static int readAge(Scanner scanner) {
        while (true) {
            System.out.print("Age: ");
            String line = scanner.nextLine();
            try {
                int age = Integer.parseInt(line.trim());
                if (age >= 0 && age <= 150) {
                    return age;
                }
                System.out.println("Age must be from 0 to 150");
            } catch (NumberFormatException e) {
                System.out.println("\"" + line + "\" is not a number, try again");
            }
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner("abc\n-5\n 20 \n");      // giả làm người gõ ba dòng
        System.out.println("Hello, " + readAge(scanner) + " years old");
    }
}
```

**Kết quả:**

```text
Age: "abc" is not a number, try again
Age: Age must be from 0 to 150
Age: Hello, 20 years old
```

Khi dùng thật, chỉ cần đổi thành `new Scanner(System.in)`.

### 6.2. Thử lại vài lần

Mạng chập chờn là chuyện **tạm thời**, thử lại thường được. Mẫu này xuất hiện trong mọi dự án có gọi dịch vụ bên ngoài:

```java
public class Main {
    static int calls = 0;

    static String callBank() {                      // giả lập: hai lần đầu hỏng, lần ba được
        calls++;
        if (calls < 3) {
            throw new IllegalStateException("timeout on call " + calls);
        }
        return "OK";
    }

    static String withRetry(int maxAttempts) {
        for (int attempt = 1; ; attempt++) {
            try {
                return callBank();
            } catch (IllegalStateException e) {
                System.out.println("attempt " + attempt + " failed: " + e.getMessage());
                if (attempt == maxAttempts) {
                    throw e;                        // hết lượt thì phải báo, không giấu
                }
            }
        }
    }

    public static void main(String[] args) {
        System.out.println(withRetry(5));

        calls = 0;
        try {
            withRetry(2);
        } catch (IllegalStateException e) {
            System.out.println("give up: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
attempt 1 failed: timeout on call 1
attempt 2 failed: timeout on call 2
OK
attempt 1 failed: timeout on call 1
attempt 2 failed: timeout on call 2
give up: timeout on call 2
```

Ba điều phải có trong mọi đoạn thử lại:

1. **Giới hạn số lần.** Không giới hạn là vòng lặp vô tận.
2. **Hết lượt thì ném ra**, đừng trả về `null`.
3. **Chỉ thử lại lỗi tạm thời.** Sai mật khẩu thì thử lại một trăm lần vẫn sai. Trong thực tế còn nghỉ một chút giữa hai lần, lần sau nghỉ lâu hơn lần trước.

---

## 7. Bên trong máy ảo Java

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Vì sao `try` gần như không làm chương trình chậm đi? Hãy nhìn bytecode, tức là thứ `javac` tạo ra:

```java
public class Main {
    static int parse(String s) {
        try {
            return Integer.parseInt(s);
        } catch (NumberFormatException e) {
            return 0;
        }
    }

    public static void main(String[] args) {
        System.out.println(parse("7") + parse("x"));
    }
}
```

```console
$ java Main
7
$ javap -c Main.class | sed -n '/int parse/,/^$/p'
  static int parse(java.lang.String);
    Code:
       0: aload_0
       1: invokestatic  #7                  // Method java/lang/Integer.parseInt:(Ljava/lang/String;)I
       4: ireturn
       5: astore_1
       6: iconst_0
       7: ireturn
    Exception table:
       from    to  target type
           0     4     5   Class java/lang/NumberFormatException
```

Không có lệnh nào tên là `try` cả. Thay vào đó, cuối hàm có một **bảng exception** (Exception table), đọc là: "nếu có `NumberFormatException` khi đang chạy từ lệnh 0 tới trước lệnh 4, thì nhảy tới lệnh 5".

Không có lỗi thì bảng này không ai đụng tới, nên **vào `try` gần như miễn phí**. Có lỗi thì máy ảo mới mở bảng ra tra. Phần tốn kém là lúc **tạo** exception, sẽ đo ở [bài 6](./06-best-practices.md).

Còn `finally` thì sao? `javac` **chép nội dung khối `finally` vào mọi lối ra** của `try` và `catch`. Nhờ vậy đi đường nào cũng gặp nó.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Thứ tự các chữ cái

```java
public class Main {
    static String run() {
        try {
            System.out.print("A");
            throw new RuntimeException();
        } catch (RuntimeException e) {
            System.out.print("B");
            return "C";
        } finally {
            System.out.print("D");
        }
    }

    public static void main(String[] args) {
        System.out.println(run() + "E");
    }
}
```

**Kết quả:**

```text
ABDCE
```

`catch` quyết định trả về `C` nhưng phải chạy `finally` in `D` trước. Sau đó `main` mới nhận được `C` và in cùng `E`.

### 8.2. Ba lần return

```java
public class Main {
    @SuppressWarnings("finally")
    static int run() {
        int x = 1;
        try {
            x = 2;
            return x / 0;
        } catch (ArithmeticException e) {
            x = 3;
            return x;
        } finally {
            x = 4;
        }
    }

    public static void main(String[] args) {
        System.out.println(run());
    }
}
```

**Kết quả:**

```text
3
```

`return x` trong `catch` đã chép số 3 ra. `finally` đổi `x` thành 4 nhưng không có `return`, nên bản chép giữ nguyên. Nếu thêm `return x;` vào `finally` thì kết quả là 4.

### 8.3. finally trong vòng lặp

```java
public class Main {
    public static void main(String[] args) {
        int count = 0;
        for (int i = 0; i < 4; i++) {
            try {
                if (i == 1) {
                    continue;
                }
                if (i == 3) {
                    break;
                }
                count += 10;
            } finally {
                count++;
            }
        }
        System.out.println(count);
    }
}
```

**Kết quả:**

```text
24
```

`count += 10` chạy hai lần (i = 0 và i = 2). `count++` chạy **cả bốn** lần, kể cả lúc `continue` và `break`. Tổng cộng 24.

---

## 9. Ví dụ tổng hợp: máy rút tiền

Máy ATM có một luật quan trọng: **dù giao dịch thành công, thất bại, hay máy hỏng, thẻ phải được trả lại cho khách**. Đây là việc sinh ra để cho `finally`.

```java
public class Main {
    static int balance = 1000;
    static int cashInMachine = 600;

    static void withdraw(String amountText) {
        System.out.println("> card in, asking for " + amountText);
        try {
            int amount = Integer.parseInt(amountText);
            if (amount <= 0 || amount % 50 != 0) {
                throw new IllegalArgumentException("amount must be a multiple of 50");
            }
            if (amount > balance) {
                throw new IllegalStateException("not enough balance");
            }
            if (amount > cashInMachine) {
                throw new UnsupportedOperationException("machine is short of cash");
            }
            balance -= amount;
            cashInMachine -= amount;
            System.out.println("  take your " + amount + ", balance " + balance);
        } catch (NumberFormatException e) {
            System.out.println("  please type digits only");
        } catch (IllegalArgumentException | IllegalStateException e) {
            System.out.println("  sorry, " + e.getMessage());
        } finally {
            System.out.println("  card out");
        }
    }

    public static void main(String[] args) {
        String[] requests = {"200", "abc", "70", "5000", "500"};
        for (String r : requests) {
            try {
                withdraw(r);
            } catch (RuntimeException e) {
                System.out.println("  [call technician] " + e.getMessage());
            }
        }
        System.out.println("balance " + balance + ", cash " + cashInMachine);
    }
}
```

**Kết quả:**

```text
> card in, asking for 200
  take your 200, balance 800
  card out
> card in, asking for abc
  please type digits only
  card out
> card in, asking for 70
  sorry, amount must be a multiple of 50
  card out
> card in, asking for 5000
  sorry, not enough balance
  card out
> card in, asking for 500
  card out
  [call technician] machine is short of cash
balance 800, cash 400
```

Soi lại từng quyết định:

- `NumberFormatException` đứng **trước** `IllegalArgumentException` vì nó là lớp con.
- "Máy hết tiền" không phải lỗi của khách, nên `withdraw` **không bắt**. Nó đi lên cho người khác lo. Nhưng thẻ vẫn ra trước, nhờ `finally`.
- Kiểm tra **hết mọi điều kiện rồi mới trừ tiền**. Nhờ vậy đơn hỏng không bao giờ làm số dư bị lệch.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Để `catch` trống | Lỗi biến mất. Ít nhất phải ghi lại, xem [bài 6](./06-best-practices.md) |
| 2 | Đặt `catch` cha trước con | Không biên dịch được. Loại cụ thể lên trước |
| 3 | `return` trong `finally` | Nuốt mất exception và kết quả đúng |
| 4 | Ném exception trong `finally` | Che mất lỗi gốc. Dùng `try-with-resources` |
| 5 | Tưởng sau `catch` sẽ quay lại `try` | Không. Muốn làm lại thì phải có vòng lặp |
| 6 | Dùng biến khai báo trong `try` ở bên ngoài | Không biên dịch được. Khai báo trước `try` |
| 7 | `scanner.nextInt()` trong vòng lặp thử lại | Lặp vô tận. Dùng `nextLine()` rồi `parseInt` |
| 8 | Thử lại không giới hạn số lần | Treo chương trình, làm bên kia quá tải |
| 9 | Bọc cả hàm dài vào một `try` | Không biết chỗ nào hỏng. Bọc một việc trọn vẹn |
| 10 | Tưởng các `catch` canh cho nhau | Exception ném từ `catch` này không vào `catch` bên cạnh |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Hỏng ở đâu trong `try` thì nhảy ngay vào `catch` phù hợp **đầu tiên**, phần còn lại của `try` bị bỏ.
> - Nhiều `catch`: loại **con trước, cha sau**. Xử lý giống nhau thì gộp bằng `|`.
> - `finally` chạy trong mọi trường hợp, kể cả đã `return`, `break`, `continue`. Trừ `System.exit`, máy tắt đột ngột, hoặc `try` không bao giờ xong.
> - **Không** `return` và **không** ném trong `finally`.
> - `return x` chép giá trị trước rồi mới chạy `finally`. Kiểu nguyên thủy thì không đổi được nữa, đối tượng thì nội dung vẫn đổi được.
> - `throw e` ném lại chính exception cũ, giữ nguyên dấu vết.
> - Nhập liệu: đọc cả dòng rồi đổi sang số. Thử lại: phải có giới hạn, hết lượt thì ném ra.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Đi theo đường chạy

Không chạy máy, viết ra giấy những gì chương trình in:

```java
public class Main {
    static void step(int n) {
        try {
            System.out.print(n + "a ");
            if (n == 2) {
                throw new IllegalArgumentException();
            }
            if (n == 3) {
                throw new IllegalStateException();
            }
            System.out.print(n + "b ");
        } catch (IllegalArgumentException e) {
            System.out.print(n + "c ");
        } finally {
            System.out.print(n + "d ");
        }
        System.out.println(n + "e");
    }

    public static void main(String[] args) {
        try {
            for (int i = 1; i <= 4; i++) {
                step(i);
            }
        } catch (IllegalStateException e) {
            System.out.println("stop");
        }
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Với n = 3, trong `step` không có `catch` nào hợp. Những dòng nào vẫn chạy? Vòng lặp trong `main` có đi tiếp tới 4 không?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
1a 1b 1d 1e
2a 2c 2d 2e
3a 3d stop
```

- n = 1: êm, đi `a b d e`.
- n = 2: hỏng nhưng bắt được, đi `a c d e`.
- n = 3: không ai bắt trong `step`, nên chỉ `a d` rồi thoát hẳn khỏi hàm, không có `e`. `main` bắt được, nhưng `try` nằm **ngoài** vòng lặp nên n = 4 không bao giờ chạy.

</details>

### 12.2. Vừa: Nhập điểm của lớp

Viết hàm `readScores(Scanner sc, int count)` đọc đủ `count` điểm hợp lệ (số thực từ 0 đến 10). Dòng nào sai thì in lý do và hỏi lại **đúng vị trí đó**, không được bỏ sót.

**Kết quả cần in ra** khi người dùng gõ lần lượt `8.5`, `mười`, `11`, `9`, `7`:

```text
Score 2: not a number, got mười
Score 2: must be from 0 to 10, got 11
[8.5, 9.0, 7.0]
```

<details>
<summary><b>Gợi ý</b></summary>

Dùng vòng `while` với điều kiện "chưa đủ số lượng", chỉ tăng biến đếm khi điểm hợp lệ. `Double.parseDouble` cũng ném `NumberFormatException`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Arrays;
import java.util.Scanner;

public class Main {
    static double[] readScores(Scanner sc, int count) {
        double[] scores = new double[count];
        int filled = 0;
        while (filled < count) {
            String line = sc.nextLine().trim();
            try {
                double score = Double.parseDouble(line);
                if (score < 0 || score > 10) {
                    System.out.println("Score " + (filled + 1) + ": must be from 0 to 10, got " + line);
                    continue;
                }
                scores[filled++] = score;
            } catch (NumberFormatException e) {
                System.out.println("Score " + (filled + 1) + ": not a number, got " + line);
            }
        }
        return scores;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner("8.5\nmười\n11\n9\n7\n");
        System.out.println(Arrays.toString(readScores(sc, 3)));
    }
}
```

Biến `filled` chỉ tăng ở đúng một chỗ, sau khi mọi kiểm tra đã qua. Nhờ vậy dòng hỏng không để lại lỗ trống trong mảng.

</details>

### 12.3. Khó: Bộ thử lại dùng chung

Viết `static <T> T retry(int maxAttempts, Supplier<T> job)`: chạy `job`, hỏng thì chạy lại, tối đa `maxAttempts` lần. Hai yêu cầu thêm:

- Gặp `IllegalArgumentException` thì **ném ra ngay**, không thử lại, vì dữ liệu sai thì làm lại vẫn sai.
- Hết lượt thì ném `IllegalStateException` có ghi số lần đã thử, kèm lỗi cuối cùng làm nguyên nhân.

**Kết quả cần in ra:**

```text
done on call 3
failed after 3 attempts, cause: busy, calls: 3
no retry, calls: 1
```

<details>
<summary><b>Gợi ý</b></summary>

`Supplier<T>` là một [functional interface](../oop/08-interface.md#7-functional-interface-và-lambda), gọi `job.get()` để chạy. Nhớ đặt `catch (IllegalArgumentException e)` trước `catch (RuntimeException e)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.function.Supplier;

public class Main {
    static <T> T retry(int maxAttempts, Supplier<T> job) {
        RuntimeException last = null;
        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            try {
                return job.get();
            } catch (IllegalArgumentException e) {
                throw e;
            } catch (RuntimeException e) {
                last = e;
            }
        }
        throw new IllegalStateException("failed after " + maxAttempts + " attempts", last);
    }

    static int calls;

    static String flaky(int successOn) {
        calls++;
        if (calls < successOn) {
            throw new IllegalStateException("busy");
        }
        return "done on call " + calls;
    }

    public static void main(String[] args) {
        calls = 0;
        System.out.println(retry(3, () -> flaky(3)));

        calls = 0;
        try {
            retry(3, () -> flaky(10));
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage() + ", cause: " + e.getCause().getMessage() + ", calls: " + calls);
        }

        calls = 0;
        try {
            retry(3, () -> {
                calls++;
                return Integer.parseInt("abc");
            });
        } catch (IllegalArgumentException e) {
            System.out.println("no retry, calls: " + calls);
        }
    }
}
```

`NumberFormatException` là con của `IllegalArgumentException`, nên phép thử cuối chỉ gọi đúng một lần. Đây là bản thu nhỏ của những thư viện thử lại dùng trong dự án thật.

</details>

---

## 13. Câu hỏi ôn tập

### try và catch

<details>
<summary><b>Câu 1:</b> Có lỗi ở dòng thứ hai của <code>try</code> thì dòng thứ ba có chạy không?</summary>

Không. Chương trình nhảy ngay vào `catch` phù hợp. Dòng thứ nhất đã chạy rồi thì không được hoàn lại. Ví dụ đã trừ tiền ở dòng một mà dòng hai lỗi thì tiền vẫn bị trừ.

</details>

<details>
<summary><b>Câu 2:</b> Xong <code>catch</code> thì chương trình đi đâu?</summary>

Chạy `finally` nếu có, rồi đi tiếp dòng sau toàn bộ khối. Không quay lại `try`.

</details>

<details>
<summary><b>Câu 3:</b> Không có lỗi thì <code>catch</code> có chạy không?</summary>

Không, nó bị bỏ qua hoàn toàn. Chương trình chạy hết `try`, qua `finally` nếu có, rồi đi tiếp.

</details>

<details>
<summary><b>Câu 4:</b> Biến khai báo trong <code>try</code> có dùng được trong <code>catch</code> không?</summary>

Không. Muốn dùng ở cả hai thì khai báo trước `try`. Mỗi cặp `{ }` là một phạm vi riêng. Lý do: nếu lỗi xảy ra trước dòng khai báo thì biến đó còn chưa tồn tại.

</details>

<details>
<summary><b>Câu 5:</b> Nên bọc bao nhiêu code vào một <code>try</code>?</summary>

Một việc trọn vẹn: những dòng mà một dòng hỏng thì các dòng sau cũng vô nghĩa.

</details>

<details>
<summary><b>Câu 6:</b> <code>getMessage()</code>, <code>toString()</code> và <code>printStackTrace()</code> khác nhau thế nào?</summary>

Lần lượt cho: chỉ lời nhắn; tên lớp kèm lời nhắn; và toàn bộ gồm cả dấu vết.

</details>

### Nhiều catch

<details>
<summary><b>Câu 7:</b> Java chọn <code>catch</code> theo cách nào?</summary>

Dò từ trên xuống, vào cái đầu tiên phù hợp, và chỉ vào một cái.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao phải đặt <code>catch</code> lớp con trước lớp cha?</summary>

Cha bắt được mọi con, nên con đặt sau sẽ không bao giờ tới lượt. Trình biên dịch báo lỗi.

</details>

<details>
<summary><b>Câu 9:</b> Multi-catch là gì?</summary>

Một `catch` nhận nhiều loại, viết `catch (A | B e)`, dùng khi cách xử lý giống nhau.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao không viết được <code>catch (NumberFormatException | IllegalArgumentException e)</code>?</summary>

Vì hai lớp là cha con. Viết mỗi lớp cha là đủ. Lỗi báo là `Alternatives in a multi-catch statement cannot be related by subclassing`. Multi-catch dành cho các loại không có quan hệ họ hàng.

</details>

<details>
<summary><b>Câu 11:</b> Exception ném từ trong một <code>catch</code> có vào <code>catch</code> bên cạnh không?</summary>

Không. Các `catch` chỉ canh cho khối `try`, nên nó đi ra ngoài.

</details>

### finally

<details>
<summary><b>Câu 12:</b> <code>finally</code> dùng để làm gì?</summary>

Dọn dẹp, trả lại những gì đã mượn: đóng file, trả kết nối, mở khóa.

</details>

<details>
<summary><b>Câu 13:</b> <code>finally</code> có chạy khi <code>try</code> đã <code>return</code> không?</summary>

Có. Nó chạy trước khi hàm thật sự kết thúc. Nhờ vậy đặt `lock.unlock()` hay `connection.close()` ở đây là yên tâm, dù hàm thoát ở dòng nào.

</details>

<details>
<summary><b>Câu 14:</b> Có được viết <code>try</code> với <code>finally</code> mà không có <code>catch</code> không?</summary>

Có. Exception vẫn đi lên, sau khi `finally` chạy xong. Nghĩa là "tôi không xử lý lỗi này, nhưng phải dọn dẹp trước khi để nó đi". Chỉ có `try` trơ trọi thì không biên dịch được.

</details>

<details>
<summary><b>Câu 15:</b> Khi nào <code>finally</code> không chạy?</summary>

Khi gọi `System.exit`, khi máy ảo bị tắt đột ngột, hoặc khi `try` không bao giờ kết thúc.

</details>

<details>
<summary><b>Câu 16:</b> Exception không được bắt thì <code>finally</code> chạy trước hay sau khi nó đi lên hàm gọi?</summary>

Trước. Exception ghé `finally` rồi mới đi lên. Vì vậy trên màn hình, dòng in trong `finally` hiện ra trước stack trace.

</details>

### Bẫy

<details>
<summary><b>Câu 17:</b> <code>return</code> trong <code>finally</code> gây hại gì?</summary>

Nó thay thế kết quả đang chuẩn bị trả về, và làm biến mất luôn exception đang bay.

</details>

<details>
<summary><b>Câu 18:</b> <code>try { return x; } finally { x = 99; }</code> với <code>x</code> là <code>int</code> bằng 1 thì trả về mấy?</summary>

Trả về 1. Giá trị đã được chép ra trước khi `finally` chạy. Muốn thấy khác biệt thì trả về một đối tượng, xem câu tiếp theo.

</details>

<details>
<summary><b>Câu 19:</b> Vẫn đoạn đó nhưng trả về một <code>StringBuilder</code> và <code>finally</code> gọi <code>append</code> thì sao?</summary>

Người nhận thấy phần được thêm vào, vì cái được chép là địa chỉ, đối tượng vẫn là một.

</details>

<details>
<summary><b>Câu 20:</b> <code>try</code> ném lỗi A, <code>finally</code> ném lỗi B. Bên ngoài nhận lỗi nào?</summary>

Lỗi B. Lỗi A bị mất. Nên dùng `try-with-resources` để giữ cả hai.

</details>

<details>
<summary><b>Câu 21:</b> <code>break</code> và <code>continue</code> trong <code>try</code> có bỏ qua <code>finally</code> không?</summary>

Không, `finally` vẫn chạy. Mỗi vòng lặp chạy `finally` một lần, kể cả vòng bị `continue` bỏ dở.

</details>

### Ném lại và thử lại

<details>
<summary><b>Câu 22:</b> <code>throw e;</code> trong <code>catch</code> có làm mất dấu vết ban đầu không?</summary>

Không. Đó là chính đối tượng cũ, dấu vết vẫn chỉ nơi xảy ra đầu tiên.

</details>

<details>
<summary><b>Câu 23:</b> Khi nào nên bắt rồi ném lại?</summary>

Khi cần làm một việc phụ như đếm, ghi nhận, nhưng không tự giải quyết được.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao <code>scanner.nextInt()</code> trong vòng lặp có thể lặp vô tận?</summary>

Khi gặp chữ, nó ném lỗi mà không lấy chữ đó ra, nên lần sau gặp lại đúng chữ ấy.

</details>

<details>
<summary><b>Câu 25:</b> Sửa cái bẫy đó thế nào?</summary>

Đọc cả dòng bằng `nextLine()` rồi đổi bằng `Integer.parseInt`.

</details>

<details>
<summary><b>Câu 26:</b> Một đoạn thử lại tốt cần những gì?</summary>

Giới hạn số lần, hết lượt thì ném ra, và chỉ thử lại những lỗi tạm thời.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao không nên thử lại khi gặp lỗi dữ liệu sai?</summary>

Vì dữ liệu không đổi thì kết quả vẫn sai, chỉ tốn thời gian.

</details>

### Bên trong

<details>
<summary><b>Câu 28:</b> Khối <code>try</code> có làm chương trình chậm không khi không có lỗi?</summary>

Gần như không. Java dùng một bảng exception, chỉ tra khi có lỗi.

</details>

<details>
<summary><b>Câu 29:</b> Bảng exception trong bytecode ghi gì?</summary>

Khoảng lệnh được canh, loại exception, và địa chỉ cần nhảy tới.

</details>

<details>
<summary><b>Câu 30:</b> <code>javac</code> làm gì để <code>finally</code> luôn được chạy?</summary>

Chép nội dung `finally` vào mọi lối ra của `try` và `catch`.

</details>

---

| [« Bài 1: Làm quen với ngoại lệ](./01-overview.md) | [Về đầu trang](#bài-2-bắt-và-dọn-dẹp-try-catch-finally) | [Bài 3: Checked và unchecked »](./03-checked-and-unchecked.md) |
| :--- | :---: | ---: |
