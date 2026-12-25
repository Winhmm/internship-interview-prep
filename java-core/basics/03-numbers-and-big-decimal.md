# Bài 3: Số trong máy tính và BigDecimal (Numbers & BigDecimal)

> **Java Core · Nhập môn · Bài 3/9**
>
> `0.1 + 0.2` ra `0.30000000000000004`. Hai tỷ cộng một tỷ ra **âm** một tỷ hai. Máy tính không hỏng, nó chỉ có số ô nhớ giới hạn. Bài này cho bạn thấy vì sao, khi nào chuyện đó thành tai họa (gợi ý: khi có **tiền**), và cách tính đúng tới từng đồng bằng `BigDecimal`.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích tràn số và chặn nó bằng `Math.addExact`
- [x] Giải thích vì sao số thực không chính xác, và so sánh chúng cho đúng
- [x] Dùng `BigDecimal` để tính tiền: tạo, cộng trừ nhân chia, làm tròn
- [x] Tránh hai cái bẫy lớn: `new BigDecimal(0.1)` và `equals`
- [x] Dùng `Math`, `Random`, `BigInteger` khi cần

**Bản đồ bài học:**

```mermaid
mindmap
  root((Số))
    Số nguyên
      Có giới hạn
      Tràn số
      addExact
    Số thực
      Hệ 2 không viết được 0.1
      So bằng khoảng cách
      NaN và Infinity
    BigDecimal
      Tạo từ chuỗi
      Chia phải làm tròn
      compareTo
    Tiện ích
      Math
      Random
      BigInteger
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hai hình ảnh: **đồng hồ công tơ mét** chạy hết số thì quay về 0 (tràn số), và **chia ba cái bánh** ra 0,333... viết mãi không hết (số thực).
> 2. Khi dạy, cho cả lớp cộng tay `0,333 + 0,333 + 0,333`. Ra `0,999` chứ không phải 1. Máy tính gặp đúng chuyện đó với số `0,1`.
> 3. Chỉ nhớ một quy tắc cũng đủ sống: **có tiền thì không dùng `double`**.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Nhập môn Java](./01-java-basics.md) và [Bài 2: Kiểu nguyên thủy và lớp bọc](./02-primitive-and-wrapper.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Số nguyên: khi hết chỗ thì quay vòng](#1-số-nguyên-khi-hết-chỗ-thì-quay-vòng)
2. [Số thực: gần đúng](#2-số-thực-gần-đúng)
3. [BigDecimal: tính tiền cho đúng](#3-bigdecimal-tính-tiền-cho-đúng)
4. [Chọn cách nào để lưu tiền?](#4-chọn-cách-nào-để-lưu-tiền)
5. [Những tiện ích hay dùng](#5-những-tiện-ích-hay-dùng)
6. [Đoán kết quả](#6-đoán-kết-quả)
7. [Ví dụ tổng hợp: chia hóa đơn không lệch một đồng](#7-ví-dụ-tổng-hợp-chia-hóa-đơn-không-lệch-một-đồng)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bà Năm cho cháu Tí viết phần mềm tính tiền cho tiệm tạp hóa. Tí dùng `double` cho mọi thứ. Tuần đầu êm xuôi.

Tuần thứ hai, một khách mua ba gói kẹo giá 1,1 đô. Hóa đơn in ra **3,3000000000000003**. Khách cười: *"Ba phần mười triệu tỷ đó tôi có phải trả không con?"*

Tuần thứ ba, sổ tổng kết cuối tháng lệch **7 đồng** so với ngăn kéo. Bà Năm đếm lại ba lần. Không ai ăn bớt. Hàng nghìn hóa đơn, mỗi cái lệch một chút xíu, cộng lại thành 7 đồng.

Cuối năm còn vui hơn: ô "doanh thu cả năm" hiện **âm 1,2 tỷ**. Bà bán được ba tỷ mốt, mà máy đếm tới hai tỷ mốt là **quay vòng** xuống âm, như công tơ mét xe cũ chạy quá 99.999 km thì nhảy về 00.000.

Tí học được hai bài học:

- Máy lưu số nguyên trong **số ô cố định**. Quá là quay vòng: **tràn số**.
- Máy lưu số lẻ bằng **hệ 2**, và nhiều số đẹp trong hệ 10 như 0,1 **không viết hết được** trong hệ 2.

![Công tơ mét chạy quá thì quay về số âm, và số 0,1 trong hệ 2 viết mãi không hết](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Tràn số (overflow)** | Kết quả vượt giới hạn của kiểu nên quay vòng | Công tơ mét nhảy về 0 |
| **Số thực dấu phẩy động** | `float`, `double`: số lẻ lưu gần đúng | Cân đồng hồ ở chợ |
| **`BigDecimal`** | Số lẻ lưu **chính xác** theo hệ 10 | Cân tiểu ly của tiệm vàng |
| **Scale** | Số chữ số sau dấu phẩy | "Lấy hai số lẻ" |
| **Rounding mode** | Quy tắc làm tròn | Làm tròn tới nghìn đồng |
| **`NaN`** | "Not a Number", kết quả vô nghĩa | Đáp án "không tính được" |
| **`BigInteger`** | Số nguyên dài bao nhiêu cũng được | Giấy cuộn, viết mãi không hết chỗ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1.1, 1.2, 2.1, 2.2, 3.1, 3.2 | Không còn tính tiền bằng `double` |
| **Lần hai** | 1.3, 3.3, 3.4, 4, 7 | Viết được phần tính tiền cho dự án thật |
| **Khi ôn phỏng vấn** | 2.3, 3.5, 5 | Giải thích `NaN`, chọn kiểu làm tròn, chuyện bên trong |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Số nguyên: khi hết chỗ thì quay vòng

### 1.1. Nhìn tận mắt

```java
public class Main {
    public static void main(String[] args) {
        int max = Integer.MAX_VALUE;
        System.out.println(max);
        System.out.println(max + 1);
        System.out.println(2_000_000_000 + 1_000_000_000);
        System.out.println(24 * 60 * 60 * 1000 * 1000);        // số micro giây trong một ngày?
        System.out.println(24L * 60 * 60 * 1000 * 1000);       // chữ L ở số ĐẦU TIÊN
    }
}
```

**Kết quả:**

```text
2147483647
-2147483648
-1294967296
500654080
86400000000
```

Không lỗi, không cảnh báo, chỉ có kết quả sai. `int` dùng 32 ô, mỗi ô là 0 hoặc 1. Số lớn nhất cộng thêm 1 thì ô đầu tiên, ô dùng để ghi dấu, bật lên: thành số âm nhỏ nhất.

![Vòng tròn số: đi quá 2147483647 thì sang âm 2147483648](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/03-overflow.png)

Để ý dòng cuối: đặt `L` ở số **đầu tiên**. Phép nhân chạy từ trái sang phải, viết `24 * 60 * 60 * 1000 * 1000L` thì vẫn ổn trong ví dụ này vì bốn số đầu chưa tràn, nhưng dài hơn một chút là tràn trước khi gặp chữ `L`.

### 1.2. Bắt máy phải kêu lên

```java
public class Main {
    public static void main(String[] args) {
        try {
            int total = Math.addExact(2_000_000_000, 1_000_000_000);
            System.out.println(total);
        } catch (ArithmeticException e) {
            System.out.println("Stopped: " + e.getMessage());
        }
        long big = 3_000_000_000L;
        System.out.println((int) big);                 // ép kiểu: cắt bớt, im lặng
        try {
            Math.toIntExact(big);                      // ép kiểu có kiểm tra
        } catch (ArithmeticException e) {
            System.out.println("Stopped: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Stopped: integer overflow
-1294967296
Stopped: integer overflow
```

`addExact`, `subtractExact`, `multiplyExact`, `toIntExact` làm y như phép tính thường, nhưng tràn thì **ném lỗi**. Với tiền và số lượng hàng, một chương trình dừng lại còn tốt hơn một chương trình ghi số sai vào sổ.

### 1.3. Hai chỗ tràn mà ít ai ngờ

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(Math.abs(Integer.MIN_VALUE));          // trị tuyệt đối mà vẫn âm!
        int low = 2_000_000_000;
        int high = 2_100_000_000;
        System.out.println((low + high) / 2);                     // điểm giữa trong tìm kiếm nhị phân
        System.out.println(low + (high - low) / 2);               // cách đúng
        System.out.println(-7 / 2 + " " + -7 % 2 + " " + Math.floorDiv(-7, 2) + " " + Math.floorMod(-7, 2));
    }
}
```

**Kết quả:**

```text
-2147483648
-97483648
2050000000
-3 -1 -4 1
```

- Phía âm có nhiều hơn phía dương đúng một số, nên `-(-2147483648)` không có chỗ chứa. Lỗi này hay gặp khi viết `Math.abs(x.hashCode()) % n`. Dùng `Math.floorMod(x.hashCode(), n)` là đúng.
- `(low + high) / 2` từng nằm sai trong chính thư viện Java suốt nhiều năm mới có người phát hiện.
- `%` với số âm cho ra số âm. `floorMod` luôn cho kết quả từ 0 trở lên khi số chia dương.

---

## 2. Số thực: gần đúng

### 2.1. Vì sao 0.1 + 0.2 không bằng 0.3?

```java
import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        System.out.println(0.1 + 0.2);
        System.out.println(0.1 + 0.2 == 0.3);
        System.out.println(1.1 * 3);
        System.out.println(new BigDecimal(0.1));        // soi xem trong máy thật ra là số nào
        System.out.println(0.5 + 0.25);
    }
}
```

**Kết quả:**

```text
0.30000000000000004
false
3.3000000000000003
0.1000000000000000055511151231257827021181583404541015625
0.75
```

Trong hệ 10, một phần ba viết là 0,3333... không bao giờ hết. Trong **hệ 2**, một phần mười cũng vậy: `0.0001100110011...` lặp mãi. `double` chỉ có 64 ô nên phải **cắt**, và phần bị cắt chính là sai số. Dòng thứ tư cho thấy con số thật sự nằm trong máy: gần 0,1, nhưng không phải 0,1.

Còn `0.5` là một phần hai, `0.25` là một phần tư, viết được gọn trong hệ 2, nên cộng ra đúng tuyệt đối. Đây không phải lỗi của Java: Python, JavaScript, C, Excel đều như vậy, vì cùng theo chuẩn IEEE 754.

### 2.2. So sánh hai số thực

```java
public class Main {
    static boolean almostEqual(double a, double b) {
        return Math.abs(a - b) < 1e-9;              // 1e-9 là 0,000000001
    }

    public static void main(String[] args) {
        double sum = 0;
        for (int i = 0; i < 10; i++) {
            sum += 0.1;
        }
        System.out.println(sum + " " + (sum == 1.0) + " " + almostEqual(sum, 1.0));
    }
}
```

**Kết quả:**

```text
0.9999999999999999 false true
```

Đừng dùng `==` với kết quả tính toán của `double`. Hỏi "hai số có **đủ gần** nhau không". Cũng đừng viết `for (double x = 0; x != 1.0; x += 0.1)`: vòng lặp đó không bao giờ dừng.

### 2.3. Chia cho 0, NaN và Infinity

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(1.0 / 0);
        System.out.println(0.0 / 0);
        double bad = Math.sqrt(-1);
        System.out.println(bad + " " + (bad == bad) + " " + Double.isNaN(bad));
        try {
            System.out.println(1 / 0);
        } catch (ArithmeticException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Infinity
NaN
NaN false true
/ by zero
```

Số nguyên chia 0 thì ném lỗi, số thực thì ra `Infinity` hoặc `NaN` và chạy tiếp. `NaN` là giá trị duy nhất **không bằng chính nó**. Nó còn lây: cộng gì với `NaN` cũng ra `NaN`. Thấy `NaN` trong báo cáo thì đi ngược lên tìm phép chia `0.0 / 0`, thường là trung bình của một danh sách rỗng.

---

## 3. BigDecimal: tính tiền cho đúng

### 3.1. Tạo thế nào cho đúng?

```java
import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        BigDecimal wrong = new BigDecimal(0.1);          // sai số của double đi vào luôn
        BigDecimal right = new BigDecimal("0.1");        // từ chuỗi: chính xác
        BigDecimal alsoRight = BigDecimal.valueOf(0.1);  // qua Double.toString, cũng được
        System.out.println(wrong);
        System.out.println(right + " " + alsoRight);
        System.out.println(new BigDecimal("0.1").add(new BigDecimal("0.2")));
    }
}
```

**Kết quả:**

```text
0.1000000000000000055511151231257827021181583404541015625
0.1 0.1
0.3
```

**Luôn tạo từ chuỗi** (hoặc `valueOf`, hoặc từ `long`). `new BigDecimal(0.1)` giữ lại chính xác... cái sai của `double`.

### 3.2. Cộng, trừ, nhân, chia

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class Main {
    public static void main(String[] args) {
        BigDecimal price = new BigDecimal("35000");
        BigDecimal quantity = BigDecimal.valueOf(3);
        BigDecimal total = price.multiply(quantity);
        BigDecimal discount = total.multiply(new BigDecimal("0.07"));
        System.out.println(total + " - " + discount + " = " + total.subtract(discount));

        total.add(BigDecimal.TEN);                         // quên gán lại
        System.out.println(total);

        try {
            System.out.println(new BigDecimal("10").divide(new BigDecimal("3")));
        } catch (ArithmeticException e) {
            System.out.println(e.getMessage());
        }
        System.out.println(new BigDecimal("10").divide(new BigDecimal("3"), 2, RoundingMode.HALF_UP));
    }
}
```

**Kết quả:**

```text
105000 - 7350.00 = 97650.00
105000
Non-terminating decimal expansion; no exact representable decimal result.
3.33
```

Ba điều cần nhớ:

1. Không dùng được `+ - * /`, phải gọi `add`, `subtract`, `multiply`, `divide`.
2. `BigDecimal` **bất biến** như `String`: không gán lại là mất kết quả.
3. Chia thì **phải nói rõ** lấy mấy số lẻ và làm tròn kiểu nào. Không nói mà gặp số viết mãi không hết là ném lỗi. Đây là lỗi hay gặp nhất, và thường chỉ lộ ra với một số dữ liệu nhất định.

### 3.3. Làm tròn

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class Main {
    public static void main(String[] args) {
        String[] values = {"2.5", "3.5", "2.4", "-2.5"};
        RoundingMode[] modes = {RoundingMode.HALF_UP, RoundingMode.HALF_EVEN, RoundingMode.DOWN, RoundingMode.UP,
                RoundingMode.FLOOR, RoundingMode.CEILING};
        for (RoundingMode mode : modes) {
            StringBuilder row = new StringBuilder(String.format("%-10s", mode));
            for (String v : values) {
                row.append(String.format("%6s", new BigDecimal(v).setScale(0, mode)));
            }
            System.out.println(row);
        }
        System.out.println(new BigDecimal("48650").setScale(-3, RoundingMode.HALF_UP).toPlainString());
    }
}
```

**Kết quả:**

```text
HALF_UP        3     4     2    -3
HALF_EVEN      2     4     2    -2
DOWN           2     3     2    -2
UP             3     4     3    -3
FLOOR          2     3     2    -3
CEILING        3     4     3    -2
49000
```

| Kiểu | Nghĩa | Dùng khi |
| :--- | :--- | :--- |
| **`HALF_UP`** | Từ 5 trở lên thì làm tròn lên | Cách học ở trường, hóa đơn |
| **`HALF_EVEN`** | Đúng 5 thì về số **chẵn** gần nhất | Ngân hàng, thống kê: cộng nhiều số không bị lệch một phía |
| `DOWN` | Cắt bỏ phần lẻ | Tính điểm thưởng, không cho dư |
| `UP` | Có lẻ là tăng | Tính số thùng cần để chở hết hàng |
| `FLOOR`, `CEILING` | Về phía âm, về phía dương | Giống `DOWN`, `UP` nhưng khác ở số âm |

Mẹo cho tiền Việt: `setScale(-3, ...)` làm tròn tới **hàng nghìn**.

![Trục số với 2.5: HALF_UP về 3, HALF_EVEN về 2, và 3.5 thì cả hai về 4](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/03-rounding.png)

### 3.4. So sánh: đừng dùng equals

```java
import java.math.BigDecimal;
import java.util.HashSet;
import java.util.Set;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        BigDecimal a = new BigDecimal("1.0");
        BigDecimal b = new BigDecimal("1.00");
        System.out.println(a.equals(b));                  // so cả số chữ số lẻ
        System.out.println(a.compareTo(b) == 0);          // so giá trị
        System.out.println(a.signum() > 0);               // dương?
        System.out.println(new HashSet<>(Set.of(a, b)).size() + " " + new TreeSet<>(Set.of(a, b)).size());
    }
}
```

**Kết quả:**

```text
false
true
true
2 1
```

`equals` coi `1.0` và `1.00` là **khác nhau**, vì scale khác nhau. Muốn hỏi "bằng tiền không" thì `compareTo(...) == 0`. Kiểm tra bằng 0 thì `x.signum() == 0`, đừng viết `x.equals(BigDecimal.ZERO)`: với `0.00` nó trả về `false`.

### 3.5. Bên trong có gì?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Một `BigDecimal` gồm hai số nguyên: **unscaled value** và **scale**. Số `12.34` là `1234` với scale `2`, nghĩa là 1234 chia 10². Toàn số nguyên, nên không có sai số. Cái giá: chậm hơn `double` hàng chục lần và tốn nhiều bộ nhớ hơn. Với hóa đơn thì không ai nhận ra. Với mô phỏng vật lý tính hàng tỷ phép thì dùng `double`.

---

## 4. Chọn cách nào để lưu tiền?

| Cách | Ưu | Nhược | Hợp với |
| :--- | :--- | :--- | :--- |
| `double` | Viết gọn | **Sai số** | Không dùng cho tiền |
| `long` số đồng nguyên | Nhanh, chính xác, viết gọn | Phải tự lo khi chia, khi có số lẻ | Tiền Việt, ví điểm |
| **`BigDecimal`** | Chính xác, có số lẻ, có quy tắc làm tròn | Dài dòng | Hóa đơn, thuế, lãi, ngoại tệ |

Trong MySQL, cột tương ứng là `DECIMAL(15, 2)`, không phải `FLOAT` hay `DOUBLE`. Trong Spring Boot, thuộc tính `BigDecimal` tự khớp với cột `DECIMAL`, như [bài JPA](../../spring-boot/basics/06-spring-data-jpa.md) đã dùng.

---

## 5. Những tiện ích hay dùng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Math

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(Math.round(2.5) + " " + Math.round(-2.5));
        System.out.println(Math.ceil(7 / 2) + " " + Math.ceil(7 / 2.0));      // chia nguyên trước rồi mới ceil!
        System.out.println(Math.pow(2, 10) + " " + Math.sqrt(144) + " " + Math.hypot(3, 4));
        System.out.println(Math.clamp(150, 0, 100));                          // từ Java 21: kẹp vào khoảng
        int items = 23;
        int pageSize = 10;
        System.out.println((items + pageSize - 1) / pageSize + " pages");     // làm tròn lên bằng số nguyên
    }
}
```

**Kết quả:**

```text
3 -2
3.0 4.0
1024.0 12.0 5.0
100
3 pages
```

Dòng thứ hai là lỗi rất hay gặp khi tính số trang: `7 / 2` ra `3` trước, `ceil` không còn gì để làm. `Math.round(-2.5)` ra `-2` vì nó làm tròn về phía dương.

### 5.2. Số ngẫu nhiên

```java
import java.util.Random;
import java.util.concurrent.ThreadLocalRandom;

public class Main {
    public static void main(String[] args) {
        Random fixed = new Random(42);                     // cùng hạt giống: cùng dãy số
        System.out.println(fixed.nextInt(100) + " " + fixed.nextInt(100) + " " + fixed.nextInt(100));
        Random again = new Random(42);
        System.out.println(again.nextInt(100) + " " + again.nextInt(100) + " " + again.nextInt(100));
        int dice = ThreadLocalRandom.current().nextInt(1, 7);    // từ 1 tới 6
        System.out.println(dice >= 1 && dice <= 6);
    }
}
```

**Kết quả:**

```text
30 63 48
30 63 48
true
```

| Công cụ | Dùng khi |
| :--- | :--- |
| `new Random(seed)` | Cần lặp lại được: kiểm thử, trò chơi |
| `ThreadLocalRandom.current()` | Số ngẫu nhiên bình thường, nhiều luồng |
| `SecureRandom` | **Mật khẩu, mã OTP, token**. Hai loại trên đoán được |

### 5.3. BigInteger

```java
import java.math.BigInteger;

public class Main {
    public static void main(String[] args) {
        long fact = 1;
        BigInteger big = BigInteger.ONE;
        for (int i = 1; i <= 25; i++) {
            fact *= i;
            big = big.multiply(BigInteger.valueOf(i));
        }
        System.out.println(fact);         // long đã tràn từ 21!
        System.out.println(big);
    }
}
```

**Kết quả:**

```text
7034535277573963776
15511210043330985984000000
```

`BigInteger` dài tùy ý, cách dùng giống `BigDecimal`. Đi làm ít gặp, đi phỏng vấn thuật toán và mật mã thì có.

---

## 6. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 6.1. Cộng gộp và ép kiểu ngầm

```java
public class Main {
    public static void main(String[] args) {
        int x = 10;
        x += 3.7;
        byte b = 127;
        b++;
        System.out.println(x + " " + b);
    }
}
```

**Kết quả:**

```text
13 -128
```

`x += 3.7` thật ra là `x = (int) (x + 3.7)`: ép kiểu ngầm, mất phần lẻ. Viết `x = x + 3.7` thì trình biên dịch chặn lại. `b++` cũng ép ngầm về `byte`, nên quay vòng.

### 6.2. Số lớn và số nhỏ

```java
public class Main {
    public static void main(String[] args) {
        double big = 1e16;
        System.out.println(big + 1 == big);
        float f = 16_777_216f;
        System.out.println(f + 1 == f);
        System.out.println((int) 3e9 + " " + (int) Double.NaN);
    }
}
```

**Kết quả:**

```text
true
true
2147483647 0
```

`double` giữ được khoảng 15 tới 17 chữ số. Với số có 17 chữ số, cộng 1 rơi ra ngoài phần nhớ được. Còn `(int)` từ `double` thì khác từ `long`: vượt quá là **kẹp** vào giá trị lớn nhất, `NaN` thành 0.

### 6.3. Thứ tự tính

```java
public class Main {
    public static void main(String[] args) {
        double percent = 45 / 60 * 100;
        double fixed = 45 * 100.0 / 60;
        System.out.println(percent + " " + fixed);
    }
}
```

**Kết quả:**

```text
0.0 75.0
```

`45 / 60` là chia nguyên, ra 0, nhân gì cũng 0. Nhân trước, và cho một số thành số thực.

---

## 7. Ví dụ tổng hợp: chia hóa đơn không lệch một đồng

Ba người ăn hết 100.000 đồng, chia đều. Mỗi người 33.333, cộng lại 99.999. Một đồng đi đâu? Hóa đơn thật phải khớp tuyệt đối.

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.ArrayList;
import java.util.List;

class Bill {
    private static final BigDecimal VAT = new BigDecimal("0.08");
    private BigDecimal subtotal = BigDecimal.ZERO;

    void add(String unitPrice, int quantity) {
        subtotal = subtotal.add(new BigDecimal(unitPrice).multiply(BigDecimal.valueOf(quantity)));
    }

    BigDecimal vat() {
        return subtotal.multiply(VAT).setScale(0, RoundingMode.HALF_UP);      // tiền Việt không có số lẻ
    }

    BigDecimal total() {
        return subtotal.add(vat());
    }

    List<BigDecimal> split(int people) {
        BigDecimal n = BigDecimal.valueOf(people);
        BigDecimal share = total().divide(n, 0, RoundingMode.DOWN);           // ai cũng trả ít nhất chừng này
        BigDecimal rest = total().subtract(share.multiply(n));                // phần lẻ còn dư
        List<BigDecimal> shares = new ArrayList<>();
        for (int i = 0; i < people; i++) {
            boolean extra = BigDecimal.valueOf(i).compareTo(rest) < 0;        // vài người đầu trả thêm 1 đồng
            shares.add(extra ? share.add(BigDecimal.ONE) : share);
        }
        return shares;
    }
}

public class Main {
    public static void main(String[] args) {
        Bill bill = new Bill();
        bill.add("35000", 2);
        bill.add("22593", 1);
        System.out.println("vat   " + bill.vat());
        System.out.println("total " + bill.total());
        List<BigDecimal> shares = bill.split(3);
        System.out.println("split " + shares);
        BigDecimal check = shares.stream().reduce(BigDecimal.ZERO, BigDecimal::add);
        System.out.println("exact " + (check.compareTo(bill.total()) == 0));
    }
}
```

**Kết quả:**

```text
vat   7407
total 100000
split [33334, 33333, 33333]
exact true
```

Quy tắc chung khi chia tiền: **làm tròn xuống** cho mọi người, rồi phát phần dư. Tổng luôn khớp. Mỗi phép làm tròn chỉ thực hiện **một lần**, ở đúng chỗ nghiệp vụ quy định, đừng làm tròn ở từng bước trung gian.

---

## 8. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Dùng `double` cho tiền | Lệch dần. Dùng `BigDecimal` hoặc `long` |
| 2 | `new BigDecimal(0.1)` | Mang theo sai số. Dùng `new BigDecimal("0.1")` |
| 3 | `total.add(x);` không gán lại | Mất kết quả, vì bất biến |
| 4 | `a.divide(b)` không cho cách làm tròn | Ném `ArithmeticException` với số như 10/3 |
| 5 | So `BigDecimal` bằng `equals` | `1.0` khác `1.00`. Dùng `compareTo` |
| 6 | So `double` bằng `==` | Dùng khoảng cách nhỏ hơn một ngưỡng |
| 7 | `int seconds * 1000` với số lớn | Tràn âm thầm. Dùng `long` hoặc `multiplyExact` |
| 8 | `Math.ceil(a / b)` với hai số nguyên | Chia nguyên trước. Viết `(a + b - 1) / b` |
| 9 | Tạo mã OTP bằng `Random` | Đoán được. Dùng `SecureRandom` |
| 10 | `Math.abs(hash) % n` | Có thể âm. Dùng `Math.floorMod(hash, n)` |

---

## 9. Tóm tắt nhanh

> [!NOTE]
> - Số nguyên vượt giới hạn thì **quay vòng, không báo lỗi**. Cần chắc thì `Math.addExact`.
> - `double` lưu **gần đúng**. Đừng so bằng `==`, đừng dùng cho tiền.
> - `BigDecimal`: tạo từ **chuỗi**, **gán lại** kết quả, chia phải có **scale và cách làm tròn**, so bằng **`compareTo`**.
> - `HALF_UP` cho hóa đơn, `HALF_EVEN` cho ngân hàng và thống kê.
> - Số nguyên chia 0 ném lỗi. Số thực ra `Infinity` hoặc `NaN`.
> - Mật khẩu, OTP, token: `SecureRandom`.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Sửa hàm tính phần trăm

Hàm dưới đây trả về `0.0` khi có 45 bạn đi học trong lớp 60 bạn, và trả về `NaN` khi lớp rỗng. Sửa để ra `75.0`, và `0.0` với lớp rỗng.

```java
static double attendance(int present, int total) {
    return present / total * 100;
}
```

<details>
<summary><b>Gợi ý</b></summary>

Cho phép chia thành chia số thực, và xử lý riêng `total == 0`. (Với code gốc, lớp rỗng thật ra ném lỗi chứ không ra `NaN`. Vì sao?)

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
static double attendance(int present, int total) {
    if (total == 0) {
        return 0.0;
    }
    return present * 100.0 / total;
}
```

Code gốc chia hai số **nguyên**, nên `total == 0` ném `ArithmeticException`. Chỉ khi sửa thành chia số thực mới có nguy cơ ra `NaN`, vì vậy vẫn phải kiểm tra.

</details>

### 10.2. Vừa: Lãi kép

Gửi 10.000.000 đồng, lãi 5,5% mỗi năm, lãi nhập gốc, làm tròn tới đồng mỗi năm. In số tiền cuối mỗi năm trong 3 năm.

**Kết quả cần in ra:**

```text
Year 1: 10550000
Year 2: 11130250
Year 3: 11742414
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi năm: `balance = balance.multiply(new BigDecimal("1.055")).setScale(0, RoundingMode.HALF_UP)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class Main {
    public static void main(String[] args) {
        BigDecimal balance = new BigDecimal("10000000");
        BigDecimal rate = new BigDecimal("1.055");
        for (int year = 1; year <= 3; year++) {
            balance = balance.multiply(rate).setScale(0, RoundingMode.HALF_UP);
            System.out.println("Year " + year + ": " + balance);
        }
    }
}
```

Không gọi `setScale` thì sau vài chục năm con số có hàng trăm chữ số lẻ.

</details>

### 10.3. Khó: Giảm giá phân bổ

Đơn hàng có ba món 100.000, 50.000 và 30.000, được giảm tổng cộng 20.000. Phân bổ phần giảm theo **tỷ lệ giá** từng món, làm tròn tới đồng, tổng phần giảm phải đúng 20.000.

**Kết quả cần in ra:**

```text
[11111, 5556, 3333]
20000
```

<details>
<summary><b>Gợi ý</b></summary>

Các món đầu tính theo tỷ lệ và làm tròn. Món **cuối cùng** nhận phần còn lại, bằng 20.000 trừ những gì đã phân bổ.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.ArrayList;
import java.util.List;

public class Main {
    static List<BigDecimal> allocate(List<BigDecimal> prices, BigDecimal discount) {
        BigDecimal sum = prices.stream().reduce(BigDecimal.ZERO, BigDecimal::add);
        List<BigDecimal> result = new ArrayList<>();
        BigDecimal used = BigDecimal.ZERO;
        for (int i = 0; i < prices.size() - 1; i++) {
            BigDecimal part = discount.multiply(prices.get(i)).divide(sum, 0, RoundingMode.HALF_UP);   // nhân trước, chia sau
            result.add(part);
            used = used.add(part);
        }
        result.add(discount.subtract(used));
        return result;
    }

    public static void main(String[] args) {
        List<BigDecimal> prices = List.of(new BigDecimal("100000"), new BigDecimal("50000"), new BigDecimal("30000"));
        List<BigDecimal> parts = allocate(prices, new BigDecimal("20000"));
        System.out.println(parts);
        System.out.println(parts.stream().reduce(BigDecimal.ZERO, BigDecimal::add));
    }
}
```

Đây là bài toán có thật trong mọi hệ thống bán hàng: khi khách trả lại một món, phải biết món đó đã được giảm bao nhiêu.

</details>

---

## 11. Câu hỏi ôn tập

### Số nguyên

<details>
<summary><b>Câu 1:</b> Tràn số là gì?</summary>

Kết quả vượt giới hạn của kiểu nên quay vòng sang đầu kia. `Integer.MAX_VALUE + 1` ra số âm nhỏ nhất.

</details>

<details>
<summary><b>Câu 2:</b> Java có báo lỗi khi <code>int</code> bị tràn không?</summary>

Không, nó im lặng cho kết quả sai. Muốn báo lỗi thì dùng `Math.addExact`, `Math.multiplyExact`.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao <code>24 * 60 * 60 * 1000 * 1000</code> gán vào <code>long</code> vẫn sai?</summary>

Cả năm số đều là `int` nên phép nhân tính bằng `int` và tràn trước, sau đó mới đổi sang `long`. Viết `24L` ở đầu.

</details>

<details>
<summary><b>Câu 4:</b> <code>(int) 3_000_000_000L</code> ra gì?</summary>

Một số âm, vì chỉ giữ lại 32 bit thấp. `Math.toIntExact` thì ném lỗi thay vì cắt im lặng.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao <code>Math.abs(Integer.MIN_VALUE)</code> vẫn âm?</summary>

Phía âm nhiều hơn phía dương một số, nên không có `int` nào chứa được 2.147.483.648.

</details>

<details>
<summary><b>Câu 6:</b> Tính điểm giữa của <code>low</code> và <code>high</code> thế nào cho an toàn?</summary>

`low + (high - low) / 2`. Viết `(low + high) / 2` có thể tràn khi hai số đều lớn.

</details>

<details>
<summary><b>Câu 7:</b> <code>-7 % 2</code> ra gì, và <code>Math.floorMod(-7, 2)</code> ra gì?</summary>

`-1` và `1`. Kiểm tra số lẻ bằng `n % 2 == 1` sai với số âm, nên viết `n % 2 != 0`.

</details>

### Số thực

<details>
<summary><b>Câu 8:</b> Vì sao <code>0.1 + 0.2</code> không bằng <code>0.3</code>?</summary>

`0.1` trong hệ 2 là số lặp vô hạn, `double` phải cắt bớt nên có sai số. Cộng hai số gần đúng thì sai số lộ ra.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao <code>0.5 + 0.25</code> lại đúng tuyệt đối?</summary>

Vì chúng là lũy thừa của một phần hai, viết được gọn trong hệ 2.

</details>

<details>
<summary><b>Câu 10:</b> So sánh hai <code>double</code> thế nào?</summary>

Kiểm tra khoảng cách: `Math.abs(a - b) < 1e-9`. Ngưỡng chọn theo độ lớn của dữ liệu.

</details>

<details>
<summary><b>Câu 11:</b> <code>1 / 0</code> và <code>1.0 / 0</code> khác nhau thế nào?</summary>

Số nguyên thì ném `ArithmeticException`. Số thực thì ra `Infinity` và chương trình chạy tiếp.

</details>

<details>
<summary><b>Câu 12:</b> <code>NaN</code> là gì, kiểm tra thế nào?</summary>

Kết quả không xác định, như `0.0 / 0`. Phải dùng `Double.isNaN(x)`, vì `NaN == NaN` là `false`.

</details>

<details>
<summary><b>Câu 13:</b> Trong báo cáo hiện <code>NaN</code> thì thường do đâu?</summary>

Chia `0.0` cho 0, hay gặp nhất là tính trung bình của danh sách rỗng.

</details>

<details>
<summary><b>Câu 14:</b> <code>float</code> và <code>double</code> khác nhau thế nào, chọn cái nào?</summary>

`float` chính xác khoảng 7 chữ số, `double` khoảng 15. Mặc định dùng `double`.

</details>

### BigDecimal

<details>
<summary><b>Câu 15:</b> Vì sao không dùng <code>double</code> để lưu tiền?</summary>

Sai số nhỏ cộng dồn qua hàng nghìn hóa đơn thành số tiền lệch thật. Sổ sách phải khớp tuyệt đối.

</details>

<details>
<summary><b>Câu 16:</b> <code>new BigDecimal(0.1)</code> sai ở đâu?</summary>

`0.1` đã là số gần đúng trước khi được đưa vào, nên `BigDecimal` giữ nguyên cái sai. Dùng `new BigDecimal("0.1")`.

</details>

<details>
<summary><b>Câu 17:</b> <code>BigDecimal.valueOf(0.1)</code> có đúng không?</summary>

Đúng, vì nó đổi qua chuỗi `"0.1"` trước. Nhưng nếu biến `double` đã là kết quả tính toán sai thì không cứu được.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao gọi <code>total.add(x)</code> xong mà <code>total</code> không đổi?</summary>

`BigDecimal` bất biến, `add` trả về đối tượng mới. Phải viết `total = total.add(x)`.

</details>

<details>
<summary><b>Câu 19:</b> <code>divide</code> ném <code>ArithmeticException</code> khi nào?</summary>

Khi kết quả có vô hạn chữ số lẻ, như 10 chia 3, mà bạn không cho scale và cách làm tròn.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao <code>new BigDecimal("1.0").equals(new BigDecimal("1.00"))</code> là <code>false</code>?</summary>

`equals` so cả scale. Muốn so giá trị thì `compareTo(...) == 0`.

</details>

<details>
<summary><b>Câu 21:</b> Kiểm tra một <code>BigDecimal</code> bằng 0 thế nào?</summary>

`x.signum() == 0`. Dùng `equals(BigDecimal.ZERO)` sẽ sai với `0.00`.

</details>

<details>
<summary><b>Câu 22:</b> <code>HALF_UP</code> và <code>HALF_EVEN</code> khác nhau thế nào?</summary>

Chỉ khác khi phần lẻ đúng bằng một nửa: `HALF_UP` luôn lên, `HALF_EVEN` về số chẵn. 2.5 thành 3 và 2.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao ngân hàng hay dùng <code>HALF_EVEN</code>?</summary>

Một nửa số lần lên, một nửa số lần xuống, nên cộng hàng triệu số không bị lệch về một phía.

</details>

<details>
<summary><b>Câu 24:</b> Làm tròn 48.650 tới hàng nghìn thế nào?</summary>

`setScale(-3, RoundingMode.HALF_UP)`, ra 49.000. Khi in nên dùng `toPlainString()` để không hiện dạng `4.9E+4`.

</details>

<details>
<summary><b>Câu 25:</b> Bên trong <code>BigDecimal</code> lưu gì?</summary>

Một số nguyên và một scale. `12.34` là `1234` với scale `2`. Toàn số nguyên nên không có sai số.

</details>

<details>
<summary><b>Câu 26:</b> Cột tiền trong MySQL nên dùng kiểu gì?</summary>

`DECIMAL(15, 2)`, tương ứng với `BigDecimal`. `FLOAT` và `DOUBLE` có cùng vấn đề sai số như trong Java.

</details>

### Tiện ích

<details>
<summary><b>Câu 27:</b> Vì sao <code>Math.ceil(7 / 2)</code> ra <code>3.0</code> chứ không phải <code>4.0</code>?</summary>

`7 / 2` là chia nguyên, ra 3 trước khi tới `ceil`. Viết `7 / 2.0`, hoặc `(7 + 2 - 1) / 2`.

</details>

<details>
<summary><b>Câu 28:</b> <code>new Random(42)</code> có gì đặc biệt?</summary>

Cùng hạt giống thì cho cùng một dãy số. Hữu ích khi kiểm thử, vì lần nào cũng chạy giống nhau.

</details>

<details>
<summary><b>Câu 29:</b> Tạo mã OTP nên dùng gì?</summary>

`SecureRandom`. `Random` tính ra theo công thức, biết vài số là đoán được số tiếp theo.

</details>

<details>
<summary><b>Câu 30:</b> Tính 25 giai thừa nên dùng kiểu gì?</summary>

`BigInteger`. `long` chỉ chứa được tới 20 giai thừa, sau đó tràn.

</details>

---

| [« Bài 2: Kiểu nguyên thủy và lớp bọc](./02-primitive-and-wrapper.md) | [Về đầu trang](#bài-3-số-trong-máy-tính-và-bigdecimal-numbers--bigdecimal) | [Bài 4: Toán tử »](./04-operators.md) |
| :--- | :---: | ---: |
