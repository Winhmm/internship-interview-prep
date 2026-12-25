# Bài 4: Toán tử (Operators)

> **Java Core · Nhập môn · Bài 4/9**
>
> `i = i++` in ra gì? `if (user != null & user.isActive())` sai ở đâu? `n & 1` để làm gì? Toán tử là thứ bạn dùng ở mọi dòng code nên dễ tưởng mình đã biết hết. Bài này đi từ những toán tử quen thuộc tới bốn phép tính trên **bit**, thứ xuất hiện trong mã nguồn `HashMap`, trong hệ thống phân quyền, và trong rất nhiều câu phỏng vấn thuật toán.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt `i++` và `++i`, đọc được những biểu thức rối
- [x] Hiểu `&&` và `||` dừng sớm, và tận dụng để tránh `NullPointerException`
- [x] Biết thứ tự ưu tiên nào phải nhớ, chỗ nào cứ thêm ngoặc
- [x] Dùng `&`, `|`, `^`, `~`, `<<`, `>>`, `>>>`
- [x] Lưu nhiều quyền trong một số `int`, giải bài "tìm số lẻ loi"

**Bản đồ bài học:**

```mermaid
mindmap
  root((Toán tử))
    Tính và gán
      Cộng trừ nhân chia
      Tăng giảm
      Gán kèm phép tính
    Đúng sai
      So sánh
      Và, hoặc, không
      Dừng sớm
      Ba ngôi
    Trên bit
      AND OR XOR NOT
      Dịch trái phải
      Cờ và quyền
    Ưu tiên
      Nhân trước cộng
      AND trước OR
      Nghi ngờ thì thêm ngoặc
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **bảng công tắc điện**: mỗi bit là một công tắc. `|` là bật, `&` với `~` là tắt, `^` là đảo, `&` là xem công tắc có đang bật không.
> 2. Khi dạy phần dừng sớm, hỏi: *"Mẹ dặn: nếu trời nắng **và** quần áo đã giặt thì phơi. Nhìn ra thấy mưa, con có cần đi kiểm tra máy giặt không?"*
> 3. Gặp biểu thức rối thì viết ra giấy từng bước, mỗi bước ghi lại giá trị của biến.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Nhập môn Java](./01-java-basics.md) mục 3, và [Bài 3: Số trong máy tính](./03-numbers-and-big-decimal.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Tính và gán](#1-tính-và-gán)
2. [Đúng và sai](#2-đúng-và-sai)
3. [Thứ tự ưu tiên](#3-thứ-tự-ưu-tiên)
4. [Làm việc với bit](#4-làm-việc-với-bit)
5. [Đoán kết quả](#5-đoán-kết-quả)
6. [Ví dụ tổng hợp: phân quyền cho cửa hàng](#6-ví-dụ-tổng-hợp-phân-quyền-cho-cửa-hàng)
7. [Lỗi thường gặp](#7-lỗi-thường-gặp)
8. [Tóm tắt nhanh](#8-tóm-tắt-nhanh)
9. [Bài tập thực hành](#9-bài-tập-thực-hành)
10. [Câu hỏi ôn tập](#10-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Kho hàng của bà Năm có một **bảng công tắc** gồm bốn cái: đèn, quạt, máy lạnh, camera.

Mỗi tối bà ghi vào sổ trạng thái của cả bốn. Lúc đầu bà ghi dài: *"đèn bật, quạt tắt, máy lạnh bật, camera bật"*. Tí thấy vậy bày cho bà ghi gọn: `1` là bật, `0` là tắt. Thế là chỉ còn **`1011`**. Bốn thông tin nằm trong một con số.

Rồi bà nghĩ ra cách ra lệnh cho người trực đêm bằng **tờ giấy đục lỗ**. Đặt tờ giấy lên bảng, chỉ những công tắc lộ ra qua lỗ mới bị đụng tới:

- Tờ "bật camera": lỗ ở vị trí camera, lệnh là **bật**. Mấy cái khác giữ nguyên.
- Tờ "tắt đèn": lỗ ở vị trí đèn, lệnh là **tắt**.
- Tờ "xem máy lạnh": nhìn qua lỗ, thấy sáng là đang bật.

Tờ giấy đục lỗ có tên trong lập trình: **mặt nạ bit** (bitmask). Và mỗi kiểu ra lệnh là một toán tử.

![Bảng bốn công tắc ghi thành 1011, và tờ giấy đục lỗ chỉ chạm vào một công tắc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/04-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Toán tử (operator)** | Ký hiệu của một phép tính: `+`, `&&`, `>` | Động từ trong câu |
| **Toán hạng (operand)** | Thứ được tính: `a` và `b` trong `a + b` | Danh từ trong câu |
| **Ưu tiên (precedence)** | Phép nào tính trước | Nhân chia trước, cộng trừ sau |
| **Dừng sớm (short-circuit)** | Biết chắc kết quả rồi thì thôi, không xét tiếp | Thấy mưa thì khỏi kiểm tra máy giặt |
| **Bit** | Một chữ số 0 hoặc 1 | Một công tắc |
| **Mặt nạ (mask)** | Số dùng để chọn ra vài bit | Tờ giấy đục lỗ |
| **Dịch bit (shift)** | Đẩy cả dãy bit sang trái hoặc phải | Cả hàng người cùng bước sang một ô |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1 | Đọc đúng mọi biểu thức trong code hằng ngày |
| **Lần hai** | 3.2, 4.1, 4.2, 6 | Biết các phép tính trên bit, làm được hệ thống quyền |
| **Khi ôn phỏng vấn** | 4.3, 4.4, 5 | Giải các câu đố phỏng vấn về bit và về `i++` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#9-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Tính và gán

### 1.1. i++ và ++i

Cả hai đều làm `i` tăng 1. Khác nhau ở **giá trị trả ra cho biểu thức bên ngoài**:

```java
public class Main {
    public static void main(String[] args) {
        int i = 5;
        int a = i++;            // đưa ra 5, rồi mới tăng
        System.out.println(a + " " + i);

        int j = 5;
        int b = ++j;            // tăng trước, rồi đưa ra 6
        System.out.println(b + " " + j);

        int k = 5;
        k++;                    // đứng một mình thì hai cách như nhau
        System.out.println(k);
    }
}
```

**Kết quả:**

```text
5 6
6 6
6
```

![i++ đưa giá trị cũ ra trước rồi tăng, ++i tăng trước rồi mới đưa ra](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/04-increment.png)

Mẹo nhớ: đọc từ **trái sang phải**. `i++` thấy `i` trước nên lấy `i` ra trước. `++i` thấy `++` trước nên tăng trước.

Trong code thật, hãy để `i++` đứng **một mình một dòng**. Viết `arr[i++] = arr[++j]` không làm chương trình nhanh hơn, chỉ làm người đọc chậm đi.

### 1.2. Gán kèm phép tính có ép kiểu ngầm

```java
public class Main {
    public static void main(String[] args) {
        short s = 10;
        s += 5;                      // được: tự ép về short
        s = (short) (s + 5);         // viết dài thì phải ép tay
        int total = 100;
        total *= 1.08;               // cũng ép: 108.0 thành 108
        System.out.println(s + " " + total);
        int x = 3;
        int y = x = 7;               // gán là một biểu thức, trả về giá trị vừa gán
        System.out.println(x + " " + y);
    }
}
```

**Kết quả:**

```text
20 108
7 7
```

`a += b` là `a = (kiểu của a) (a + b)`. Tiện, nhưng `total *= 1.08` cũng âm thầm cắt mất phần lẻ, hãy cẩn thận khi có tiền.

---

## 2. Đúng và sai

### 2.1. Dừng sớm

```java
public class Main {
    static boolean check(String name, boolean result) {
        System.out.print(name + " ");
        return result;
    }

    public static void main(String[] args) {
        System.out.println(check("A", false) && check("B", true));     // A sai: khỏi xét B
        System.out.println(check("A", true) || check("B", true));      // A đúng: khỏi xét B
        System.out.println(check("A", false) & check("B", true));      // một dấu &: xét cả hai
    }
}
```

**Kết quả:**

```text
A false
A true
A B false
```

![Hai cửa nối tiếp: cửa A đóng thì không ai đi tới cửa B](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/04-short-circuit.png)

Nhờ dừng sớm, dòng dưới đây **an toàn**, và thứ tự hai vế là bắt buộc:

```java
if (user != null && user.isActive()) { ... }
```

`user` là `null` thì vế sau không được chạm tới. Đảo ngược hai vế, hoặc viết nhầm một dấu `&`, là `NullPointerException`.

Mẹo hiệu năng cũng từ đây: đặt điều kiện **rẻ** trước, điều kiện **đắt** (gọi database) sau.

### 2.2. Toán tử ba ngôi

```java
public class Main {
    public static void main(String[] args) {
        int score = 7;
        String result = score >= 5 ? "pass" : "fail";
        System.out.println(result);
        String grade = score >= 8 ? "A" : score >= 6 ? "B" : "C";      // lồng một tầng còn đọc được
        System.out.println(grade);
    }
}
```

**Kết quả:**

```text
pass
B
```

Hợp với việc **chọn một trong hai giá trị**. Lồng từ hai tầng trở lên, hoặc bên trong có việc cần làm, thì dùng `if` hoặc [`switch`](./01-java-basics.md#53-switch). Có một cái bẫy mở hộp `null` ở [bài 2](./02-primitive-and-wrapper.md#44-toán-tử-ba-ngôi-âm-thầm-mở-hộp).

### 2.3. Đảo điều kiện (định luật De Morgan)

| Phủ định của | Là |
| :--- | :--- |
| `a && b` | `!a \|\| !b` |
| `a \|\| b` | `!a && !b` |
| `x > 5` | `x <= 5` |

"Không phải (vừa giàu vừa đẹp)" nghĩa là "không giàu **hoặc** không đẹp". Rất hữu ích khi đổi `if` lồng nhau thành `return` sớm.

---

## 3. Thứ tự ưu tiên

### 3.1. Bốn dòng đủ dùng

Từ cao xuống thấp:

1. `!`, `++`, `--`, ép kiểu `(int)`
2. `* / %` rồi `+ -`
3. So sánh `< > <= >=` rồi `== !=`
4. `&&` rồi **`||`**, sau đó ba ngôi, cuối cùng là gán

```java
public class Main {
    public static void main(String[] args) {
        boolean admin = true;
        boolean owner = false;
        boolean locked = true;
        System.out.println(admin || owner && !locked);         // && trước ||
        System.out.println((admin || owner) && !locked);
        System.out.println((int) 7.9 / 2);                     // ép kiểu trước, chia sau
        System.out.println((int) (7.9 / 2.0 * 2));
        System.out.println("sum " + 1 + 2 + " " + (1 + 2));    // cộng chuỗi từ trái sang
    }
}
```

**Kết quả:**

```text
true
false
3
7
sum 12 3
```

Hai dòng đầu là lỗ hổng bảo mật có thật: tài khoản **bị khóa** vẫn vào được chỉ vì thiếu một cặp ngoặc. Quy tắc thực tế: **trộn `&&` với `||` thì luôn thêm ngoặc**, kể cả khi bạn nhớ đúng thứ tự.

### 3.2. Bit đứng ở đâu?

Các phép trên bit có ưu tiên **thấp hơn so sánh**. `n & 1 == 0` được hiểu thành `n & (1 == 0)`, tức là `int & boolean`, không biên dịch được:

```java
public class Main {
    public static void main(String[] args) {
        int n = 6;
        if (n & 1 == 0) {
            System.out.println("even");
        }
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:4: error: bad operand types for binary operator '&'
        if (n & 1 == 0) {
              ^
  first type:  int
  second type: boolean
```

Phải viết `(n & 1) == 0`. Dịch bit cũng thấp hơn cộng: `1 << 2 + 1` là `1 << 3`.

---

## 4. Làm việc với bit

### 4.1. Bốn phép cơ bản

Xếp hai số chồng lên nhau, so từng cột:

| Phép | Ra 1 khi | `1100` với `1010` | Dùng để |
| :--- | :--- | :---: | :--- |
| `&` (AND) | Cả hai là 1 | `1000` | **Xem** hoặc giữ lại vài bit |
| `\|` (OR) | Có ít nhất một 1 | `1110` | **Bật** bit |
| `^` (XOR) | Hai bên **khác** nhau | `0110` | **Đảo** bit |
| `~` (NOT) | Đảo hết | | Tạo mặt nạ để **tắt** bit |

```java
public class Main {
    static String bits(int n) {
        return String.format("%4s", Integer.toBinaryString(n)).replace(' ', '0');
    }

    public static void main(String[] args) {
        int a = 0b1100;
        int b = 0b1010;
        System.out.println("a & b = " + bits(a & b));
        System.out.println("a | b = " + bits(a | b));
        System.out.println("a ^ b = " + bits(a ^ b));
        System.out.println("~5    = " + ~5);              // luôn bằng -n - 1
    }
}
```

**Kết quả:**

```text
a & b = 1000
a | b = 1110
a ^ b = 0110
~5    = -6
```

### 4.2. Cờ: nhiều câu trả lời trong một số

Đây là bảng công tắc của bà Năm, và cũng là cách Linux lưu quyền file (`chmod 755`):

```java
public class Main {
    static final int READ = 1;             // 0001
    static final int WRITE = 1 << 1;       // 0010
    static final int DELETE = 1 << 2;      // 0100
    static final int ADMIN = 1 << 3;       // 1000

    public static void main(String[] args) {
        int permissions = READ | WRITE;                          // gộp lại
        System.out.println(permissions);
        System.out.println((permissions & WRITE) != 0);          // có quyền ghi không?
        permissions |= DELETE;                                   // bật
        permissions &= ~WRITE;                                   // tắt
        permissions ^= ADMIN;                                    // đảo
        System.out.println(Integer.toBinaryString(permissions));
        boolean all = (permissions & (READ | DELETE)) == (READ | DELETE);    // có ĐỦ cả hai?
        System.out.println(all);
    }
}
```

**Kết quả:**

```text
3
true
1101
true
```

![Bốn thao tác trên bảng công tắc: bật bằng OR, tắt bằng AND với NOT, đảo bằng XOR, xem bằng AND](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/04-flags.png)

Trong Java hiện đại, làm việc này bằng **`EnumSet`** thì dễ đọc hơn và nhanh ngang nhau, vì bên trong nó cũng dùng bit. Xem [bài Enum](../oop/11-enum.md). Cờ bit vẫn cần biết để đọc mã nguồn cũ, giao thức mạng, và để lưu gọn vào một cột database.

### 4.3. Dịch bit

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
public class Main {
    public static void main(String[] args) {
        System.out.println((5 << 1) + " " + (5 << 3));          // nhân 2, nhân 8
        System.out.println((20 >> 2) + " " + (-20 >> 2));       // chia 4, giữ dấu
        System.out.println(-1 >> 28);
        System.out.println(-1 >>> 28);                          // lấp bằng số 0, không giữ dấu
        System.out.println((1 << 31) + " " + (1 << 32));        // chỉ dùng 5 bit cuối của số lần dịch
    }
}
```

**Kết quả:**

```text
10 40
5 -5
-1
15
-2147483648 1
```

- `<<` đẩy sang trái, lấp số 0: mỗi bước là **nhân 2**.
- `>>` đẩy sang phải, lấp bằng **bit dấu**: chia 2 làm tròn xuống.
- `>>>` đẩy sang phải, luôn lấp **số 0**. Chỉ khác `>>` ở số âm.

`HashMap` dùng đúng phép này để trộn mã băm: `h ^ (h >>> 16)`, rồi tìm ngăn bằng `hash & (n - 1)`. Giải thích đầy đủ ở [bài HashMap](../collections/14-hash-map.md).

Đừng viết `x << 1` thay cho `x * 2` để "cho nhanh". Trình biên dịch JIT đã tự làm, còn người đọc thì phải dừng lại suy nghĩ.

### 4.4. Bốn mẹo phỏng vấn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Mẹo | Vì sao đúng |
| :--- | :--- |
| `(n & 1) == 1`: n lẻ | Bit cuối là hàng đơn vị. Đúng cả với số âm |
| `n > 0 && (n & (n - 1)) == 0`: n là lũy thừa của 2 | Lũy thừa của 2 chỉ có một bit 1. Trừ 1 thì bit đó tắt, các bit sau bật hết |
| `a ^ a` là 0, `a ^ 0` là a | Giống nhau thì tắt hết. Dùng để tìm số lẻ loi |
| `Integer.bitCount(n)` | Đếm số bit 1, có sẵn trong Java |

---

## 5. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 5.1. i = i++

```java
public class Main {
    public static void main(String[] args) {
        int i = 5;
        i = i++;
        System.out.println(i);
        int j = 2;
        j = j++ + ++j;
        System.out.println(j);
    }
}
```

**Kết quả:**

```text
5
6
```

`i = i++`: lấy 5 cất ra ngoài, tăng `i` lên 6, rồi gán 5 đã cất vào `i`. Việc tăng bị ghi đè.

`j++ + ++j`: vế trái đưa ra 2 (`j` thành 3), vế phải tăng thành 4 rồi đưa ra 4. Tổng 6.

### 5.2. Thứ tự tính là từ trái sang

```java
public class Main {
    public static void main(String[] args) {
        int[] a = {10, 20, 30};
        int i = 0;
        a[i++] = a[i] + 5;
        System.out.println(a[0] + " " + a[1] + " " + i);
        int x = 1;
        x += x++ + ++x;
        System.out.println(x);
    }
}
```

**Kết quả:**

```text
25 20 1
5
```

Vế trái của phép gán được xét **trước**: chọn ô `a[0]`, `i` thành 1. Rồi mới tính vế phải: `a[1] + 5` là 25. Dòng sau: giá trị `x` ở bên trái được nhớ là 1, cộng với `1 + 3`, ra 5.

### 5.3. & hay &&

```java
public class Main {
    public static void main(String[] args) {
        int n = 0;
        boolean r = n != 0 && 10 / n > 1;
        System.out.println(r);
        int count = 0;
        if (count++ > 0 & count++ > 0 | count++ > 0) {
            System.out.println("in");
        }
        System.out.println(count);
    }
}
```

**Kết quả:**

```text
false
in
3
```

Với `&&`, phép chia cho 0 không bao giờ chạy. Với `&` và `|`, cả ba vế đều chạy, nên `count` lên 3. Vế cuối so 2 với 0, đúng, nên vào `if`.

---

## 6. Ví dụ tổng hợp: phân quyền cho cửa hàng

Mỗi nhân viên có một số `int` chứa quyền, mỗi vai trò là một nhóm quyền. Cả bảng quyền nằm gọn trong một cột database.

```java
import java.util.ArrayList;
import java.util.List;

final class Permission {
    static final int VIEW = 1;
    static final int SELL = 1 << 1;
    static final int REFUND = 1 << 2;
    static final int EDIT_PRICE = 1 << 3;
    static final int MANAGE_STAFF = 1 << 4;

    static final int CASHIER = VIEW | SELL;
    static final int MANAGER = CASHIER | REFUND | EDIT_PRICE;
    static final int OWNER = MANAGER | MANAGE_STAFF;

    private static final String[] NAMES = {"VIEW", "SELL", "REFUND", "EDIT_PRICE", "MANAGE_STAFF"};

    private Permission() {
    }

    static boolean has(int granted, int required) {
        return (granted & required) == required;               // có đủ MỌI quyền yêu cầu
    }

    static List<String> names(int granted) {
        List<String> result = new ArrayList<>();
        for (int i = 0; i < NAMES.length; i++) {
            if ((granted & (1 << i)) != 0) {
                result.add(NAMES[i]);
            }
        }
        return result;
    }
}

class Staff {
    private final String name;
    private int permissions;

    Staff(String name, int role) {
        this.name = name;
        this.permissions = role;
    }

    void grant(int p) {
        permissions |= p;
    }

    void revoke(int p) {
        permissions &= ~p;
    }

    void tryTo(String action, int required) {
        String verdict = Permission.has(permissions, required) ? "ok" : "denied";
        System.out.println(name + " " + action + ": " + verdict);
    }

    @Override
    public String toString() {
        return name + " " + permissions + " " + Permission.names(permissions);
    }
}

public class Main {
    public static void main(String[] args) {
        Staff ti = new Staff("Ti", Permission.CASHIER);
        System.out.println(ti);
        ti.tryTo("refund", Permission.REFUND);
        ti.grant(Permission.REFUND);
        ti.tryTo("refund", Permission.REFUND);
        ti.revoke(Permission.SELL);
        ti.tryTo("sell and refund", Permission.SELL | Permission.REFUND);
        System.out.println(ti);
        System.out.println("owner = " + Integer.toBinaryString(Permission.OWNER));
    }
}
```

**Kết quả:**

```text
Ti 3 [VIEW, SELL]
Ti refund: denied
Ti refund: ok
Ti sell and refund: denied
Ti 5 [VIEW, REFUND]
owner = 11111
```

Để ý `has` so với `== required` chứ không phải `!= 0`. Viết `!= 0` thì người có **một** trong hai quyền cũng lọt qua.

---

## 7. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `if (a = b)` với `boolean` | Gán chứ không so sánh, vẫn biên dịch. Viết `if (a)` |
| 2 | `user != null & user.isActive()` | Không dừng sớm, `NullPointerException`. Dùng `&&` |
| 3 | `user.isActive() && user != null` | Sai thứ tự. Kiểm tra `null` trước |
| 4 | Trộn `&&` và `\|\|` không ngoặc | `&&` tính trước, dễ sai ý. Luôn thêm ngoặc |
| 5 | `i = i++` | `i` không đổi. Viết `i++` |
| 6 | `n % 2 == 1` để tìm số lẻ | Sai với số âm. Dùng `n % 2 != 0` |
| 7 | `n & 1 == 0` | Không biên dịch. `(n & 1) == 0` |
| 8 | `2 ^ 10` với ý "2 mũ 10" | Ra 8, vì `^` là XOR. Dùng `Math.pow` hoặc `1 << 10` |
| 9 | Kiểm tra nhiều quyền bằng `!= 0` | Có một quyền cũng lọt. So với `== required` |
| 10 | `"total: " + a + b` | Nối chuỗi `a` rồi `b`. Viết `(a + b)` |

---

## 8. Tóm tắt nhanh

> [!NOTE]
> - `i++` đưa ra giá trị **cũ**, `++i` đưa ra giá trị **mới**.
> - `+=` có **ép kiểu ngầm**.
> - `&&` và `||` **dừng sớm**. `&` và `|` thì không.
> - `&&` tính trước `||`. Trộn hai cái thì thêm ngoặc.
> - Bit: `|` bật, `& ~` tắt, `^` đảo, `&` xem.
> - `<<` nhân 2, `>>` chia 2 giữ dấu, `>>>` lấp số 0.
> - `a ^ a` là 0. `n & (n - 1)` xóa bit 1 cuối cùng.

---

## 9. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 9.1. Dễ: Năm nhuận

Viết `isLeap(int year)`: chia hết cho 4 nhưng không chia hết cho 100, hoặc chia hết cho 400. Chỉ dùng một dòng `return`.

**Kết quả cần in ra** cho 2024, 2023, 1900, 2000:

```text
2024 true
2023 false
1900 false
2000 true
```

<details>
<summary><b>Gợi ý</b></summary>

Hai vế nối nhau bằng `||`. Vế đầu gồm hai điều kiện nối bằng `&&`. Thêm ngoặc cho rõ.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static boolean isLeap(int year) {
        return (year % 4 == 0 && year % 100 != 0) || year % 400 == 0;
    }

    public static void main(String[] args) {
        for (int y : new int[]{2024, 2023, 1900, 2000}) {
            System.out.println(y + " " + isLeap(y));
        }
    }
}
```

Trong dự án thật thì dùng `java.time.Year.isLeap(2024)`, có sẵn.

</details>

### 9.2. Vừa: Số lẻ loi

Trong mảng `{4, 1, 7, 1, 4}`, mọi số xuất hiện hai lần, trừ một số. Tìm số đó, không dùng collection.

**Kết quả cần in ra:**

```text
7
```

<details>
<summary><b>Gợi ý</b></summary>

`a ^ a` là 0, và XOR không quan tâm thứ tự. XOR tất cả lại thì các cặp tự triệt tiêu.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static int single(int[] numbers) {
        int result = 0;
        for (int n : numbers) {
            result ^= n;
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(single(new int[]{4, 1, 7, 1, 4}));
    }
}
```

O(n) thời gian, O(1) bộ nhớ. Dùng `HashSet` cũng ra, nhưng tốn O(n) bộ nhớ. Đây là bài LeetCode 136.

</details>

### 9.3. Khó: Đếm bit 1

Viết `count(int n)` đếm số bit 1, chạy đúng cả với số âm, và số vòng lặp chỉ bằng **số bit 1** chứ không phải 32.

**Kết quả cần in ra** cho 0, 11, 64 và -1, kèm kết quả của `Integer.bitCount` để so:

```text
0: 0 0
11: 3 3
64: 1 1
-1: 32 32
```

<details>
<summary><b>Gợi ý</b></summary>

`n & (n - 1)` xóa đúng một bit 1, cái nằm ngoài cùng bên phải. Lặp tới khi `n` bằng 0.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static int count(int n) {
        int c = 0;
        while (n != 0) {
            n &= n - 1;
            c++;
        }
        return c;
    }

    public static void main(String[] args) {
        for (int n : new int[]{0, 11, 64, -1}) {
            System.out.println(n + ": " + count(n) + " " + Integer.bitCount(n));
        }
    }
}
```

Điều kiện là `n != 0`, không phải `n > 0`: với số âm, `n > 0` làm vòng lặp không chạy lần nào. Số -1 có đủ 32 bit 1.

</details>

---

## 10. Câu hỏi ôn tập

### Tính và gán

<details>
<summary><b>Câu 1:</b> <code>i++</code> và <code>++i</code> khác nhau thế nào?</summary>

Cả hai tăng `i` lên 1. `i++` đưa giá trị cũ ra cho biểu thức, `++i` đưa giá trị mới. Đứng một mình thì như nhau.

</details>

<details>
<summary><b>Câu 2:</b> <code>int i = 5; i = i++;</code> thì <code>i</code> bằng mấy?</summary>

Vẫn là 5. Giá trị cũ được cất trước, `i` tăng lên 6, rồi bị ghi đè lại bằng 5.

</details>

<details>
<summary><b>Câu 3:</b> <code>s += 5</code> với <code>s</code> là <code>short</code> được, sao <code>s = s + 5</code> lại không?</summary>

`s + 5` ra `int`, gán vào `short` phải ép kiểu. `+=` thì tự chèn phép ép kiểu.

</details>

<details>
<summary><b>Câu 4:</b> <code>total *= 1.08</code> với <code>total</code> là <code>int</code> có gì cần cẩn thận?</summary>

Phần lẻ bị cắt im lặng, không phải làm tròn. Với tiền thì dùng `BigDecimal`.

</details>

<details>
<summary><b>Câu 5:</b> <code>"sum " + 1 + 2</code> ra gì?</summary>

`sum 12`. Tính từ trái sang, chuỗi cộng số ra chuỗi. Muốn cộng số trước thì `(1 + 2)`.

</details>

### Đúng sai

<details>
<summary><b>Câu 6:</b> Dừng sớm là gì?</summary>

Với `&&`, vế trái sai thì không xét vế phải. Với `||`, vế trái đúng thì không xét vế phải. Kết quả đã chắc chắn rồi.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao <code>user != null &amp;&amp; user.isActive()</code> an toàn?</summary>

`user` là `null` thì vế đầu sai, vế sau không được chạy tới nên không có lỗi.

</details>

<details>
<summary><b>Câu 8:</b> <code>&amp;</code> với <code>boolean</code> khác gì <code>&amp;&amp;</code>?</summary>

`&` luôn xét cả hai vế. Hiếm khi cần, và dễ gây `NullPointerException` khi gõ nhầm.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao nên đặt điều kiện rẻ trước điều kiện đắt?</summary>

Nhờ dừng sớm, nếu điều kiện rẻ đã quyết định được kết quả thì khỏi chạy cái đắt, ví dụ một câu truy vấn database.

</details>

<details>
<summary><b>Câu 10:</b> Phủ định của <code>a &amp;&amp; b</code> là gì?</summary>

`!a || !b`. Đây là định luật De Morgan, dùng để viết `return` sớm.

</details>

<details>
<summary><b>Câu 11:</b> Khi nào nên dùng toán tử ba ngôi?</summary>

Khi chọn một trong hai giá trị đơn giản. Lồng nhiều tầng thì đổi sang `if` hoặc `switch`.

</details>

### Ưu tiên

<details>
<summary><b>Câu 12:</b> Trong <code>a || b &amp;&amp; c</code>, phép nào tính trước?</summary>

`b && c`. Trộn hai toán tử này thì nên luôn viết ngoặc để người đọc khỏi phải nhớ.

</details>

<details>
<summary><b>Câu 13:</b> <code>(int) 7.9 / 2</code> ra gì?</summary>

`3`. Ép kiểu có ưu tiên cao nên `7.9` thành `7` trước, rồi chia nguyên cho 2.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao <code>n &amp; 1 == 0</code> không biên dịch được?</summary>

`==` được tính trước `&`, thành `n & (1 == 0)`, tức `int & boolean`. Viết `(n & 1) == 0`.

</details>

<details>
<summary><b>Câu 15:</b> <code>1 &lt;&lt; 2 + 1</code> ra gì?</summary>

`8`. Phép cộng tính trước, nên là `1 << 3`.

</details>

### Bit

<details>
<summary><b>Câu 16:</b> <code>&amp;</code>, <code>|</code>, <code>^</code> cho ra 1 khi nào?</summary>

`&` khi cả hai là 1, `|` khi có ít nhất một, `^` khi hai bên khác nhau.

</details>

<details>
<summary><b>Câu 17:</b> <code>2 ^ 10</code> trong Java ra gì?</summary>

`8`, vì `^` là XOR chứ không phải lũy thừa. Muốn 2 mũ 10 thì `1 << 10` hoặc `Math.pow(2, 10)`.

</details>

<details>
<summary><b>Câu 18:</b> <code>~5</code> bằng mấy?</summary>

`-6`. Công thức chung là `~n == -n - 1`, do cách máy lưu số âm.

</details>

<details>
<summary><b>Câu 19:</b> Bật một cờ trong <code>permissions</code> thế nào?</summary>

`permissions |= WRITE`. Bit đó đã bật thì giữ nguyên.

</details>

<details>
<summary><b>Câu 20:</b> Tắt một cờ thế nào?</summary>

`permissions &= ~WRITE`. `~WRITE` là mặt nạ có mọi bit bằng 1, trừ bit cần tắt.

</details>

<details>
<summary><b>Câu 21:</b> Kiểm tra có đủ nhiều cờ cùng lúc thế nào?</summary>

`(p & required) == required`. So với `!= 0` chỉ cho biết có ít nhất một cờ.

</details>

<details>
<summary><b>Câu 22:</b> <code>&lt;&lt;</code> và <code>&gt;&gt;</code> tương đương phép gì?</summary>

`<<` 1 bước là nhân 2. `>>` 1 bước là chia 2, làm tròn xuống, giữ dấu.

</details>

<details>
<summary><b>Câu 23:</b> <code>&gt;&gt;</code> và <code>&gt;&gt;&gt;</code> khác nhau thế nào?</summary>

`>>` lấp bằng bit dấu nên số âm vẫn âm. `>>>` luôn lấp số 0. Với số dương thì hai cái như nhau.

</details>

<details>
<summary><b>Câu 24:</b> Có nên viết <code>x &lt;&lt; 1</code> thay <code>x * 2</code> cho nhanh không?</summary>

Không. JIT tự tối ưu phép nhân, còn code thì khó đọc hơn.

</details>

<details>
<summary><b>Câu 25:</b> Trong Java hiện đại, thay cờ bit bằng gì?</summary>

`EnumSet`. Nó dùng bit ở bên trong nên vẫn nhanh, mà đọc ra tên và được kiểm tra kiểu.

</details>

### Mẹo

<details>
<summary><b>Câu 26:</b> Kiểm tra số lẻ bằng bit thế nào?</summary>

`(n & 1) == 1`. Đúng cả với số âm, trong khi `n % 2 == 1` thì sai vì `-3 % 2` là `-1`.

</details>

<details>
<summary><b>Câu 27:</b> Kiểm tra lũy thừa của 2 thế nào?</summary>

`n > 0 && (n & (n - 1)) == 0`. Số đó chỉ có đúng một bit 1, trừ đi 1 thì không còn bit nào trùng.

</details>

<details>
<summary><b>Câu 28:</b> Tìm số xuất hiện một lần khi mọi số khác xuất hiện hai lần?</summary>

XOR tất cả lại. Các cặp triệt tiêu vì `a ^ a` là 0, còn lại đúng số cần tìm.

</details>

<details>
<summary><b>Câu 29:</b> <code>n &amp; (n - 1)</code> làm gì?</summary>

Xóa bit 1 ngoài cùng bên phải. Lặp tới khi bằng 0 thì đếm được số bit 1.

</details>

<details>
<summary><b>Câu 30:</b> <code>HashMap</code> dùng <code>hash &amp; (n - 1)</code> để làm gì?</summary>

Tìm ngăn, thay cho phép chia lấy dư. Chỉ đúng khi `n` là lũy thừa của 2, nên số ngăn của `HashMap` luôn như vậy.

</details>

---

| [« Bài 3: Số và BigDecimal](./03-numbers-and-big-decimal.md) | [Về đầu trang](#bài-4-toán-tử-operators) | [Bài 5: Mảng »](./05-arrays.md) |
| :--- | :---: | ---: |
