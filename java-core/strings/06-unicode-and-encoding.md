# Bài 6: Unicode và chữ tiếng Việt (Unicode and Encoding)

> **Java Core · String · Bài 6/7**
>
> Bạn lưu "Nguyễn" vào file, mở ra thấy `Nguyá»…n`. Tìm "Hòa" trong danh sách mà không ra, dù mắt nhìn thấy rõ ràng. Một biểu tượng mặt cười làm `length()` trả về 2. Đây là những lỗi mà lập trình viên Việt Nam nào cũng gặp, và tài liệu tiếng Anh thường lướt qua. Bài này giải thích tận gốc: máy tính lưu chữ thế nào, **UTF-8** là gì, vì sao một chữ `ế` lại có hai cách viết, và cách tìm kiếm không dấu.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt ký tự, mã Unicode, và byte
- [x] Hiểu vì sao chữ Việt bị vỡ, và sửa thế nào
- [x] So sánh đúng hai chuỗi tiếng Việt trông giống hệt nhau
- [x] Bỏ dấu tiếng Việt, tạo slug, tìm kiếm không dấu
- [x] Đếm và cắt đúng khi có biểu tượng cảm xúc
- [x] Trả lời "Java dùng bảng mã nào?" khi phỏng vấn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Unicode))
    Ba tầng
      Chữ mắt nhìn thấy
      Mã Unicode
      Byte trong file
    UTF-8
      Chữ Anh 1 byte
      Chữ Việt 2 hoặc 3 byte
      Luôn ghi rõ
    Tiếng Việt
      Dựng sẵn NFC
      Tổ hợp NFD
      Bỏ dấu
    Emoji
      Hai char một mã
      Nhiều mã một hình
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **gửi thư bằng mật mã**: hai bên phải dùng **cùng một quyển sổ mã**. Bên gửi dùng sổ A, bên nhận tra sổ B thì ra chữ lung tung.
> 2. Khi dạy, đưa cho hai nhóm hai bảng mã khác nhau (nhóm 1: 1 là A, nhóm 2: 1 là K). Nhóm 1 viết số, nhóm 2 dịch. Cả lớp sẽ tự hiểu vì sao chữ bị vỡ.
> 3. Chỉ cần nhớ một câu cho công việc: **chỗ nào cũng ghi rõ UTF-8**.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1](./01-string-basics.md) và [Bài 5](./05-regular-expressions.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng, lưu bằng **UTF-8**. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. Nếu màn hình của bạn hiện dấu `?` thay cho chữ Việt thì lỗi ở **cửa sổ dòng lệnh**, không phải ở code: trên Windows gõ `chcp 65001` trước khi chạy, hoặc chạy trong IntelliJ.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Ba tầng của một chữ](#1-ba-tầng-của-một-chữ)
2. [Vì sao chữ bị vỡ?](#2-vì-sao-chữ-bị-vỡ)
3. [Một chữ, hai cách viết](#3-một-chữ-hai-cách-viết)
4. [Bỏ dấu tiếng Việt](#4-bỏ-dấu-tiếng-việt)
5. [Emoji và những ký tự to](#5-emoji-và-những-ký-tự-to)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: ô tìm kiếm tiếng Việt](#8-ví-dụ-tổng-hợp-ô-tìm-kiếm-tiếng-việt)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Ông Sáu nhận đơn khắc bảng qua **điện tín**. Điện tín chỉ gửi được **số**, nên tiệm và khách phải có chung một **quyển sổ mã**: số 1 là chữ A, số 2 là chữ B.

Một hôm có đơn từ tỉnh xa. Bên kia gửi đúng, ông nhận đúng từng con số, nhưng khắc ra thì chẳng ai đọc nổi: `Nguyá»…n`. Gọi điện hỏi mới biết: bên kia tra **sổ mới**, còn ông vẫn tra **sổ cũ**. Số thì không sai số nào. Sai ở quyển sổ.

Từ đó, đầu mỗi bức điện đều ghi rõ: *"Dùng sổ UTF-8."*

Chuyện chưa hết. Có hai người khách cùng đặt chữ `ế`. Người thứ nhất viết trong đơn: "một chữ **ế**". Người thứ hai viết: "một chữ **e**, thêm cái **mũ**, thêm cái **dấu sắc**". Khắc ra, hai tấm **giống hệt nhau**. Nhưng cậu con trai so hai tờ đơn thì bảo: *"Khác nhau mà cha, một tờ có một ký hiệu, tờ kia có ba."*

- Quyển sổ mã là **encoding** (bảng mã), và UTF-8 là quyển sổ cả thế giới đang dùng.
- Đọc bằng nhầm sổ là lỗi **vỡ chữ**.
- "Một chữ ế" là dạng **dựng sẵn** (NFC), "e, mũ, sắc" là dạng **tổ hợp** (NFD).

![Cùng những con số, tra đúng sổ thì ra Nguyễn, tra nhầm sổ thì ra chữ lạ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/06-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Unicode** | Danh sách mọi ký tự trên thế giới, mỗi ký tự một số | Sổ hộ khẩu của các chữ |
| **Code point (điểm mã)** | Số của một ký tự trong Unicode, viết `U+1EBF` | Số hộ khẩu |
| **Encoding (bảng mã)** | Quy tắc đổi số đó thành byte | Quyển sổ mã |
| **UTF-8** | Bảng mã phổ biến nhất, chữ Anh 1 byte, chữ khác 2 tới 4 byte | Quyển sổ ai cũng có |
| **NFC** | Mỗi chữ có dấu là **một** ký tự | "Một chữ ế" |
| **NFD** | Chữ gốc và dấu **tách rời** | "e, mũ, sắc" |
| **Slug** | Chuỗi không dấu dùng trong đường dẫn | `tra-sua-da-lat` |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4 | Hết lỗi vỡ chữ, bỏ dấu được |
| **Lần hai** | 3, 8 | So sánh và tìm kiếm tiếng Việt cho đúng |
| **Khi ôn phỏng vấn** | 5, 6, 7 | Hiểu emoji, `char`, UTF-16 |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Ba tầng của một chữ

```java
import java.nio.charset.StandardCharsets;
import java.util.HexFormat;

public class Main {
    public static void main(String[] args) {
        for (String s : new String[]{"A", "đ", "ế", "😀"}) {
            byte[] bytes = s.getBytes(StandardCharsets.UTF_8);
            System.out.println(s + "  code point U+" + "%04X".formatted(s.codePointAt(0))
                    + "  bytes " + HexFormat.ofDelimiter(" ").formatHex(bytes)
                    + "  char count " + s.length());
        }
    }
}
```

**Kết quả:**

```text
A  code point U+0041  bytes 41  char count 1
đ  code point U+0111  bytes c4 91  char count 1
ế  code point U+1EBF  bytes e1 ba bf  char count 1
😀  code point U+1F600  bytes f0 9f 98 80  char count 2
```

Cùng một chữ nhưng có ba tầng, hầu hết nhầm lẫn đến từ việc lẫn lộn các tầng này:

| Tầng | Là gì | Chữ `ế` |
| :--- | :--- | :--- |
| 1. **Chữ** mắt nhìn thấy | Hình vẽ | ế |
| 2. **Mã Unicode** | Một con số, cả thế giới thống nhất | `U+1EBF` |
| 3. **Byte** | Thứ thật sự nằm trong file, chạy trên mạng | `e1 ba bf` nếu dùng UTF-8 |

![Ba tầng: chữ, mã Unicode, byte, với bốn ví dụ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/06-layers.png)

Trong UTF-8: chữ tiếng Anh và số tốn **1** byte, chữ `đ`, `ă`, `ơ` tốn **2** byte, phần lớn chữ Việt có dấu như `ế`, `ộ` tốn **3** byte, biểu tượng cảm xúc tốn **4** byte.

---

## 2. Vì sao chữ bị vỡ?

```java
import java.nio.charset.Charset;
import java.nio.charset.StandardCharsets;

public class Main {
    public static void main(String[] args) {
        byte[] sent = "Nguyễn".getBytes(StandardCharsets.UTF_8);             // ghi bằng sổ UTF-8
        System.out.println("characters 6, bytes " + sent.length);

        System.out.println(new String(sent, StandardCharsets.UTF_8));        // đọc đúng sổ
        System.out.println(new String(sent, Charset.forName("windows-1252")));   // đọc nhầm sổ cũ của Windows
        System.out.println(new String("Nguyễn".getBytes(StandardCharsets.US_ASCII),
                StandardCharsets.US_ASCII));                                 // ghi bằng sổ không có chữ ễ
    }
}
```

**Kết quả:**

```text
characters 6, bytes 8
Nguyễn
Nguyá»…n
Nguy?n
```

Hai kiểu hỏng khác nhau, nhìn là chẩn đoán được:

| Nhìn thấy | Chuyện gì đã xảy ra | Còn cứu được không |
| :--- | :--- | :--- |
| `Nguyá»…n` | Byte **đúng**, nhưng đọc nhầm sổ | **Có**, đọc lại bằng UTF-8 |
| `Nguy?n` | Lúc **ghi**, sổ không có chữ đó nên bị thay bằng `?` | **Không**, chữ đã mất thật |

> [!IMPORTANT]
> Mọi chỗ đổi giữa **chuỗi** và **byte** đều phải ghi rõ `StandardCharsets.UTF_8`: `getBytes(...)`, `new String(bytes, ...)`, đọc ghi file, gửi qua mạng.

Kiểm tra theo đường đi của dữ liệu, chỗ nào cũng phải là UTF-8:

1. File `.java` và IDE.
2. `Files.readString(path)` và `Files.writeString(path, s)`: đã mặc định UTF-8.
3. Trang web: `Content-Type: text/html; charset=UTF-8`. Spring Boot lo sẵn cho JSON.
4. MySQL: bảng và kết nối dùng **`utf8mb4`**. Cái tên `utf8` trong MySQL là bản thiếu, chỉ chứa tới 3 byte, gặp emoji là lỗi.

Từ **Java 18**, bảng mã mặc định của Java là UTF-8 trên mọi hệ điều hành. Trước đó nó theo máy, nên cùng một code chạy trên Linux thì đúng, trên Windows thì vỡ.

---

## 3. Một chữ, hai cách viết

```java
import java.text.Normalizer;

public class Main {
    public static void main(String[] args) {
        String a = "Hòa";
        String b = Normalizer.normalize(a, Normalizer.Form.NFD);        // tách dấu ra

        System.out.println(a + " " + b);                                // mắt thường thấy y hệt
        System.out.println(a.length() + " " + b.length());
        System.out.println(a.equals(b));
        System.out.println(a.equals(Normalizer.normalize(b, Normalizer.Form.NFC)));
    }
}
```

**Kết quả:**

```text
Hòa Hòa
3 4
false
true
```

![Chữ ế dạng dựng sẵn là một ký tự, dạng tổ hợp là ba ký tự xếp chồng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/06-nfc-nfd.png)

Unicode cho phép hai cách:

- **NFC** (dựng sẵn): `ò` là một ký tự. Bàn phím Windows, hầu hết bộ gõ dùng cách này.
- **NFD** (tổ hợp): `o` rồi tới dấu huyền đứng riêng. **Tên file tạo trên nhiều máy Mac** và chữ copy từ một số file PDF ở dạng này.

Người dùng copy tên từ file PDF rồi tìm trong hệ thống của bạn: nhìn thì y hệt, `equals` thì `false`, câu `WHERE name = ?` cũng không ra. Cách chữa: **chuẩn hóa về NFC ngay ở cửa vào**, trước khi lưu và trước khi so sánh.

```java
import java.text.Normalizer;

public class Main {
    static String clean(String input) {
        return Normalizer.normalize(input, Normalizer.Form.NFC).strip();
    }

    public static void main(String[] args) {
        String fromPdf = " Ho\u0300a ";                                 // o + dấu huyền rời
        System.out.println(clean(fromPdf).equals("Hòa"));
    }
}
```

**Kết quả:**

```text
true
```

> [!NOTE]
> Còn một chuyện nữa của riêng tiếng Việt: `Hòa` và `Hoà` là hai cách **đặt dấu** khác nhau. Máy coi là hai chuỗi khác nhau, và NFC không gộp được. Muốn tìm ra cả hai thì so sánh theo dạng **bỏ dấu** như mục 4.

---

## 4. Bỏ dấu tiếng Việt

Tách dấu ra bằng NFD, rồi xóa hết các dấu:

```java
import java.text.Normalizer;

public class Main {
    static String removeAccents(String s) {
        return Normalizer.normalize(s, Normalizer.Form.NFD)
                .replaceAll("\\p{M}", "")                 // \p{M}: mọi loại dấu đứng riêng
                .replace('đ', 'd')                        // đ là chữ riêng, không phải d thêm dấu
                .replace('Đ', 'D');
    }

    static String slug(String s) {
        return removeAccents(s)
                .toLowerCase()
                .replaceAll("[^a-z0-9]+", "-")            // mọi thứ khác thành dấu gạch
                .replaceAll("^-|-$", "");                 // bỏ gạch ở hai đầu
    }

    public static void main(String[] args) {
        System.out.println(removeAccents("Đường phố Đà Lạt về đêm"));
        System.out.println(slug("  Trà sữa Đà Lạt: 25.000đ/ly!  "));
        System.out.println(removeAccents("Hòa").equals(removeAccents("Hoà")));
    }
}
```

**Kết quả:**

```text
Duong pho Da Lat ve dem
tra-sua-da-lat-25-000d-ly
true
```

Quên hai dòng `đ`, `Đ` là lỗi gặp nhiều nhất: kết quả ra `đuong pho đa Lat`. Trong Unicode, `đ` là một chữ cái **độc lập**, không tách ra được.

---

## 5. Emoji và những ký tự to

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Một hình, hai char

```java
public class Main {
    public static void main(String[] args) {
        String s = "hi😀";
        System.out.println("length     : " + s.length());
        System.out.println("code points: " + s.codePointCount(0, s.length()));

        System.out.println("half of it : " + Character.isSurrogate(s.charAt(2)));
        System.out.println("reversed   : " + new StringBuilder(s).reverse());
        s.codePoints().forEach(c -> System.out.print(Character.toString(c) + "|"));
        System.out.println();
    }
}
```

**Kết quả:**

```text
length     : 4
code points: 3
half of it : true
reversed   : 😀ih
h|i|😀|
```

Một `char` của Java có 16 bit, chứa được 65.536 giá trị. Unicode có khoảng 150 nghìn ký tự, nên những ký tự ra đời sau (emoji, chữ cổ) phải dùng **hai** `char` ghép lại, gọi là **surrogate pair**. Cách mã hóa này tên là **UTF-16**.

Hệ quả: `length()` đếm số **`char`**, không phải số chữ. `charAt(2)` trả về **nửa** cái mặt cười. Cần đi qua từng ký tự cho đúng thì dùng `codePoints()`. (`StringBuilder.reverse()` thì đã được viết cẩn thận để không xé đôi cặp này.)

### 5.2. Một hình, nhiều mã

```java
import java.util.regex.Pattern;

public class Main {
    static long visible(String s) {
        return Pattern.compile("\\X").matcher(s).results().count();        // \X: một "chữ" theo mắt người
    }

    public static void main(String[] args) {
        String family = "👨‍👩‍👧";
        System.out.println("length " + family.length()
                + ", code points " + family.codePointCount(0, family.length())
                + ", visible " + visible(family));
        String decomposed = "e\u0302\u0301";                               // ế viết rời
        System.out.println("length " + decomposed.length() + ", visible " + visible(decomposed));
    }
}
```

**Kết quả:**

```text
length 8, code points 5, visible 1
length 3, visible 1
```

Gia đình ba người kia là **ba** emoji nối bằng hai ký tự vô hình. Muốn đếm đúng số chữ người dùng nhìn thấy (giới hạn 160 ký tự, cắt tiêu đề) thì dùng `\X`.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Java dùng bảng mã nào?

Câu trả lời đủ ý: **bên trong**, chuỗi hoạt động theo **UTF-16** (`char` 16 bit, `length()` đếm theo đó). **Khi ra ngoài** (file, mạng), mặc định là **UTF-8** từ Java 18. Còn việc tiết kiệm 1 byte cho chữ Latin ([bài 2](./02-string-comparison-and-pool.md)) là chi tiết bên trong, không ảnh hưởng gì tới code của bạn.

### 6.2. toLowerCase và Locale

```java
import java.util.Locale;

public class Main {
    public static void main(String[] args) {
        System.out.println("TITLE".toLowerCase(Locale.ROOT));
        System.out.println("TITLE".toLowerCase(Locale.forLanguageTag("tr")));      // máy ở Thổ Nhĩ Kỳ
        System.out.println("title".equals("TITLE".toLowerCase(Locale.forLanguageTag("tr"))));
    }
}
```

**Kết quả:**

```text
title
tıtle
false
```

Trong tiếng Thổ Nhĩ Kỳ, chữ `I` viết thường là `ı` (không chấm). `toLowerCase()` không tham số thì dùng quy ước của máy đang chạy, nên code so sánh mã, tên cột, tên lệnh sẽ hỏng khi chạy ở máy đó. Xử lý chữ cho **máy** thì luôn ghi `Locale.ROOT`.

### 6.3. Ký tự vô hình

Dữ liệu copy từ web, Excel, Word hay lẫn những thứ mắt không thấy: khoảng trắng không ngắt `\u00A0`, khoảng trắng rộng 0 `\u200B`, dấu hiệu đầu file (BOM) `\uFEFF`. `strip()` **không** bỏ được ba thứ này.

```java
public class Main {
    public static void main(String[] args) {
        String s = "\uFEFFmai\u200B\u00A0";
        System.out.println(s.strip().length() + " " + s.strip().equals("mai"));
        String clean = s.replaceAll("[\\uFEFF\\u200B]", "").replace('\u00A0', ' ').strip();
        System.out.println(clean.length() + " " + clean.equals("mai"));
    }
}
```

**Kết quả:**

```text
6 false
3 true
```

Hai chuỗi trông y hệt mà `equals` ra `false`, hãy in **`length()`** và mã của từng ký tự ra. Đó là cách tìm lỗi nhanh nhất.

### 6.4. Độ dài tính bằng gì?

Cột `VARCHAR(50)` của MySQL đếm theo **ký tự**. Nhưng giới hạn của một tin nhắn, một trường trong giao thức mạng, hay cột của một số database khác lại đếm theo **byte**. Khi đó phải đo bằng `s.getBytes(StandardCharsets.UTF_8).length`.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Bốn con số

```java
import java.nio.charset.StandardCharsets;

public class Main {
    public static void main(String[] args) {
        System.out.println("Việt".length() + " " + "Việt".getBytes(StandardCharsets.UTF_8).length);
        System.out.println("đ".length() + " " + "đ".getBytes(StandardCharsets.UTF_8).length);
    }
}
```

**Kết quả:**

```text
4 6
1 2
```

`V`, `i`, `t` mỗi chữ 1 byte, `ệ` 3 byte: tổng 6. Chữ `đ` tốn 2 byte.

### 7.2. Cắt đôi mặt cười

```java
public class Main {
    public static void main(String[] args) {
        String s = "ok😀";
        String cut = s.substring(0, 3);
        System.out.println(cut.length() + " " + cut.equals("ok") + " " + Character.isHighSurrogate(cut.charAt(2)));
        System.out.println(s.substring(0, s.offsetByCodePoints(0, 3)));
    }
}
```

**Kết quả:**

```text
3 false true
ok😀
```

`substring(0, 3)` cắt trúng giữa mặt cười, để lại **nửa** ký tự, khi hiện ra thường thành dấu `?` hoặc ô vuông. `offsetByCodePoints(0, 3)` cho biết vị trí của **ký tự thật** thứ ba.

### 7.3. Chữ hoa của ß

```java
import java.util.Locale;

public class Main {
    public static void main(String[] args) {
        String s = "straße";
        System.out.println(s.toUpperCase(Locale.ROOT) + " " + s.length() + " " + s.toUpperCase(Locale.ROOT).length());
    }
}
```

**Kết quả:**

```text
STRASSE 6 7
```

Chữ `ß` của tiếng Đức viết hoa thành **hai** chữ `SS`. Đừng bao giờ giả định đổi hoa thường thì độ dài giữ nguyên.

---

## 8. Ví dụ tổng hợp: ô tìm kiếm tiếng Việt

Người dùng gõ `da lat`, `Đà Lạt`, hay `ĐÀ LẠT` đều phải ra. Nhưng ai gõ **có dấu** thì kết quả đúng dấu phải đứng **trước**.

```java
import java.text.Normalizer;
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.Locale;

class VietnameseText {
    static String normal(String s) {                              // gọn, NFC, chữ thường
        return Normalizer.normalize(s, Normalizer.Form.NFC)
                .strip()
                .replaceAll("\\s+", " ")
                .toLowerCase(Locale.ROOT);
    }

    static String plain(String s) {                               // thêm bước bỏ dấu
        return Normalizer.normalize(normal(s), Normalizer.Form.NFD)
                .replaceAll("\\p{M}", "")
                .replace('đ', 'd');
    }
}

record Place(String name, String normal, String plain) {
    Place(String name) {                                          // tính sẵn một lần, khỏi tính lại mỗi lần tìm
        this(name, VietnameseText.normal(name), VietnameseText.plain(name));
    }
}

class PlaceSearch {
    private final List<Place> places;

    PlaceSearch(String... names) {
        places = Arrays.stream(names).map(Place::new).toList();
    }

    List<String> find(String query) {
        if (query == null || query.isBlank()) {
            return List.of();
        }
        String exact = VietnameseText.normal(query);
        String loose = VietnameseText.plain(query);
        return places.stream()
                .filter(p -> p.plain().contains(loose))
                .sorted(Comparator.comparing((Place p) -> !p.normal().contains(exact)))     // đúng dấu lên trước
                .map(Place::name)
                .toList();
    }
}

public class Main {
    public static void main(String[] args) {
        PlaceSearch search = new PlaceSearch("Chợ Đa Lát", "Chợ Đà Lạt", "Hồ Xuân Hương Đà Lạt", "Bến Thành");
        for (String q : new String[]{"da lat", "ĐÀ   LẠT", "đa lát", "huong", "hà nội"}) {
            System.out.println(q + " -> " + search.find(q));
        }
        String fromMac = Normalizer.normalize("Đà Lạt", Normalizer.Form.NFD);
        System.out.println("NFD input -> " + search.find(fromMac).size() + " results");
    }
}
```

**Kết quả:**

```text
da lat -> [Chợ Đa Lát, Chợ Đà Lạt, Hồ Xuân Hương Đà Lạt]
ĐÀ   LẠT -> [Chợ Đà Lạt, Hồ Xuân Hương Đà Lạt, Chợ Đa Lát]
đa lát -> [Chợ Đa Lát, Chợ Đà Lạt, Hồ Xuân Hương Đà Lạt]
huong -> [Hồ Xuân Hương Đà Lạt]
hà nội -> []
NFD input -> 3 results
```

Điểm quan trọng: dạng không dấu được **tính sẵn khi lưu**, không tính lúc tìm. Trong database cũng vậy: thêm một cột `name_plain` và đánh [index](../../database/sql/07-indexes.md) lên cột đó.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `s.getBytes()` không ghi bảng mã | Trước Java 18 thì tùy máy. Ghi `StandardCharsets.UTF_8` |
| 2 | Thấy `Nguyá»…n` rồi sửa bằng cách thay từng chữ | Sửa ở chỗ **đọc**, dùng đúng UTF-8 |
| 3 | So sánh tiếng Việt mà không chuẩn hóa | NFC và NFD khác nhau. `Normalizer` ở cửa vào |
| 4 | Bỏ dấu mà quên chữ `đ` | `Đà Lạt` thành `Đa Lat` |
| 5 | MySQL dùng `utf8` | Emoji là lỗi. Dùng `utf8mb4` |
| 6 | Dùng `length()` làm số chữ khi có emoji | Đếm bằng `codePointCount` hoặc `\X` |
| 7 | `substring` cắt giữa emoji | Ra ký tự hỏng. Dùng `offsetByCodePoints` |
| 8 | `toLowerCase()` cho mã lệnh, tên cột | Hỏng ở máy Thổ Nhĩ Kỳ. Dùng `Locale.ROOT` |
| 9 | Tin rằng `strip()` bỏ được mọi thứ vô hình | Còn `\u00A0`, `\u200B`, BOM |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Ba tầng: **chữ**, **mã Unicode**, **byte**. Bảng mã là quy tắc đổi mã thành byte.
> - Chữ vỡ `á»…` là **đọc nhầm sổ**, cứu được. Dấu `?` là **mất thật**.
> - Chỗ nào đổi chuỗi và byte cũng ghi **UTF-8**. MySQL thì `utf8mb4`.
> - `ế` có hai cách viết: **NFC** một ký tự, **NFD** tách dấu. Chuẩn hóa về NFC ở cửa vào.
> - Bỏ dấu: NFD, xóa `\p{M}`, và nhớ chữ **đ**.
> - Java dùng UTF-16 bên trong: emoji chiếm hai `char`, `length()` không phải số chữ.
> - Xử lý chữ cho máy thì `Locale.ROOT`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chẩn đoán

Mỗi trường hợp, chuyện gì đã xảy ra?

1. Trang web hiện `Tráº§n`.
2. File xuất ra hiện `Tr?n`.
3. Tìm `Hòa` không ra, dù nhìn thấy `Hòa` trong bảng. `length()` của hai chuỗi là 3 và 4.
4. Lưu tên có 😀 vào MySQL thì báo `Incorrect string value`.
5. Chạy trong IntelliJ thì đúng, chạy trong cửa sổ lệnh thì hiện `Tr?n`.

<details>
<summary><b>Gợi ý</b></summary>

Với mỗi trường hợp, hỏi: byte còn đúng không? Chỗ nào đang đọc hoặc ghi bằng sổ khác?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. Byte là UTF-8 nhưng trình duyệt đọc bằng bảng mã cũ. Thiếu `charset=UTF-8`.
2. Lúc ghi file đã dùng bảng mã không có chữ `ầ`. Dữ liệu trong file mất rồi, phải xuất lại bằng UTF-8.
3. Một bên NFC (3 ký tự), một bên NFD (4 ký tự). Chuẩn hóa cả hai về NFC.
4. Cột dùng `utf8` của MySQL, chỉ chứa ký tự tới 3 byte. Đổi sang `utf8mb4`.
5. Chuỗi trong Java đúng. Cửa sổ lệnh không hiển thị được. Gõ `chcp 65001`.

</details>

### 11.2. Vừa: Cắt tiêu đề

Viết `shorten(String title, int max)`: dài quá `max` **chữ nhìn thấy** thì cắt và thêm `…`, kết quả không quá `max` chữ kể cả dấu `…`. Không được xé đôi emoji hay chữ có dấu.

**Kết quả cần in ra:**

```text
Trà sữa
Trà sữa t…
Vui😀…
```

<details>
<summary><b>Gợi ý</b></summary>

Tách thành danh sách các "chữ" bằng `\X`, rồi `limit(max - 1)` và nối lại.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;
import java.util.regex.MatchResult;
import java.util.regex.Pattern;

public class Main {
    private static final Pattern VISIBLE = Pattern.compile("\\X");

    static String shorten(String title, int max) {
        List<String> letters = VISIBLE.matcher(title).results().map(MatchResult::group).toList();
        if (letters.size() <= max) {
            return title;
        }
        return String.join("", letters.subList(0, max - 1)).stripTrailing() + "…";
    }

    public static void main(String[] args) {
        System.out.println(shorten("Trà sữa", 10));
        System.out.println(shorten("Trà sữa trân châu", 10));
        System.out.println(shorten("Vui😀😀😀😀", 5));
    }
}
```

Dòng thứ hai: 9 chữ đầu là `Trà sữa t`, thêm dấu ba chấm là đủ 10.

</details>

### 11.3. Khó: Cứu dữ liệu vỡ

Viết `repair(String s)`: nếu chuỗi trông như UTF-8 bị đọc nhầm bằng `windows-1252` thì sửa lại, còn chuỗi bình thường thì giữ nguyên. Không được làm hỏng chuỗi đang đúng.

**Kết quả cần in ra:**

```text
Nguyá»…n VÄƒn BÃ¬nh
Nguyễn Văn Bình
Nguyễn Văn Bình
plain text
```

<details>
<summary><b>Gợi ý</b></summary>

Làm ngược lại: đổi chuỗi thành byte bằng `windows-1252`, rồi đọc bằng UTF-8. Dùng `newDecoder()` và `newEncoder()` vì chúng **báo lỗi** khi gặp thứ không hợp lệ, thay vì lặng lẽ thay bằng `?`. Bước nào lỗi thì chuỗi vốn không bị vỡ kiểu này, trả về nguyên bản.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.nio.ByteBuffer;
import java.nio.CharBuffer;
import java.nio.charset.CharacterCodingException;
import java.nio.charset.Charset;
import java.nio.charset.StandardCharsets;

public class Main {
    private static final Charset OLD = Charset.forName("windows-1252");

    static String repair(String s) {
        try {
            ByteBuffer bytes = OLD.newEncoder().encode(CharBuffer.wrap(s));
            return StandardCharsets.UTF_8.newDecoder().decode(bytes).toString();
        } catch (CharacterCodingException e) {
            return s;                                          // không phải kiểu vỡ này: giữ nguyên
        }
    }

    public static void main(String[] args) {
        String broken = new String("Nguyễn Văn Bình".getBytes(StandardCharsets.UTF_8), OLD);
        System.out.println(broken);
        System.out.println(repair(broken));
        System.out.println(repair("Nguyễn Văn Bình"));
        System.out.println(repair("plain text"));
    }
}
```

Cách này cứu được phần lớn, không phải tất cả: `windows-1252` bỏ trống vài mã, chữ nào rơi đúng vào đó thì đã mất byte từ lúc đọc nhầm. Vì vậy luôn chạy thử trên **bản sao** trước khi sửa dữ liệu thật.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Unicode là gì?</summary>

Danh sách gán cho mỗi ký tự trên thế giới một con số duy nhất.

</details>

<details>
<summary><b>Câu 2:</b> Bảng mã (encoding) là gì?</summary>

Quy tắc đổi các con số đó thành byte để lưu và gửi đi. Ví dụ quen thuộc nhất là UTF-8. Ghi bằng bảng mã nào thì phải đọc bằng đúng bảng mã đó.

</details>

<details>
<summary><b>Câu 3:</b> Unicode và UTF-8 khác nhau thế nào?</summary>

Unicode là danh sách số. UTF-8 là một cách ghi các số đó thành byte.

</details>

<details>
<summary><b>Câu 4:</b> Trong UTF-8, chữ <code>a</code>, <code>đ</code>, <code>ế</code>, 😀 tốn mấy byte?</summary>

Lần lượt 1, 2, 3 và 4 byte. Vì vậy đếm byte và đếm ký tự ra hai con số khác nhau, và cắt mảng byte ở giữa chừng có thể làm hỏng một chữ.

</details>

<details>
<summary><b>Câu 5:</b> <code>"Việt".length()</code> và số byte UTF-8 của nó là bao nhiêu?</summary>

4 và 6. `V`, `i`, `t` mỗi chữ 1 byte, riêng `ệ` cần 3 byte. Đó là khi chuỗi ở dạng NFC, dạng NFD thì hai con số lớn hơn.

</details>

### Vỡ chữ

<details>
<summary><b>Câu 6:</b> Vì sao "Nguyễn" hiện thành <code>Nguyá»…n</code>?</summary>

Dữ liệu ghi bằng UTF-8 nhưng được đọc bằng bảng mã khác. Mỗi chữ có dấu gồm 2 hoặc 3 byte bị đọc thành 2 hoặc 3 ký tự lạ. Dữ liệu gốc vẫn còn nguyên, chỉ cần đọc lại cho đúng.

</details>

<details>
<summary><b>Câu 7:</b> <code>Nguy?n</code> khác <code>Nguyá»…n</code> ở điểm nào?</summary>

Dấu `?` là chữ đã mất lúc ghi, không cứu được. Kiểu kia chỉ là đọc nhầm, đọc lại đúng bảng mã là được.

</details>

<details>
<summary><b>Câu 8:</b> Đổi chuỗi thành byte thế nào cho đúng?</summary>

`s.getBytes(StandardCharsets.UTF_8)`. Gọi `s.getBytes()` không ghi bảng mã thì trên Java 17 trở về trước nó dùng bảng mã của máy, chạy ở Windows khác chạy ở Linux.

</details>

<details>
<summary><b>Câu 9:</b> Từ Java mấy thì bảng mã mặc định là UTF-8 trên mọi máy?</summary>

Java 18. Trước đó thì theo hệ điều hành. Vì vậy cứ ghi rõ `StandardCharsets.UTF_8`, chạy bản nào cũng đúng.

</details>

<details>
<summary><b>Câu 10:</b> MySQL nên dùng bảng mã nào?</summary>

`utf8mb4`. Kèm collation `utf8mb4_0900_ai_ci`, là mặc định của MySQL 8.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao không dùng <code>utf8</code> của MySQL?</summary>

Nó chỉ chứa ký tự tới 3 byte, không lưu được emoji. Chèn `😀` vào cột `utf8` thì báo lỗi `Incorrect string value`. Tên `utf8` của MySQL là cách gọi tắt của `utf8mb3`.

</details>

### Tiếng Việt

<details>
<summary><b>Câu 12:</b> NFC và NFD khác nhau thế nào?</summary>

NFC gộp chữ và dấu thành một ký tự. NFD tách chữ gốc và các dấu ra riêng.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao hai chuỗi nhìn giống nhau mà <code>equals</code> ra <code>false</code>?</summary>

Có thể một bên NFC, một bên NFD, hoặc có ký tự vô hình. Cách chữa: đưa cả hai về NFC bằng `Normalizer.normalize(s, Normalizer.Form.NFC)` rồi mới so.

</details>

<details>
<summary><b>Câu 14:</b> Dạng NFD hay đến từ đâu?</summary>

Tên file tạo trên nhiều máy Mac và chữ copy từ một số file PDF.

</details>

<details>
<summary><b>Câu 15:</b> Nên chuẩn hóa ở đâu?</summary>

Ngay khi nhận dữ liệu vào, trước khi lưu và so sánh. Làm ở cửa vào một lần thì mọi chỗ phía sau không phải lo nữa. Bỏ sót thì trong database có hai "Nguyễn" khác nhau.

</details>

<details>
<summary><b>Câu 16:</b> Bỏ dấu tiếng Việt gồm những bước nào?</summary>

Đổi sang NFD, xóa `\p{M}`, rồi thay `đ` thành `d` và `Đ` thành `D`.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao phải xử lý riêng chữ <code>đ</code>?</summary>

Nó là một chữ cái độc lập trong Unicode, không tách thành `d` và dấu được.

</details>

<details>
<summary><b>Câu 18:</b> <code>Hòa</code> và <code>Hoà</code> có thành một sau khi chuẩn hóa NFC không?</summary>

Không. Đó là hai vị trí đặt dấu khác nhau. So sánh dạng bỏ dấu thì giống.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao nên lưu sẵn cột không dấu?</summary>

Để tìm kiếm nhanh và đánh index được, không phải tính lại mỗi lần.

</details>

### Emoji

<details>
<summary><b>Câu 20:</b> Một <code>char</code> của Java có bao nhiêu bit?</summary>

16 bit. Nó chứa được 65.536 giá trị, đủ cho mọi chữ tiếng Việt nhưng không đủ cho emoji.

</details>

<details>
<summary><b>Câu 21:</b> <code>"😀".length()</code> ra mấy?</summary>

2, vì cần hai `char`. Vì vậy `"😀".charAt(0)` chỉ lấy được một nửa ký tự, in ra thành dấu `?` hoặc ô vuông.

</details>

<details>
<summary><b>Câu 22:</b> Surrogate pair là gì?</summary>

Hai `char` ghép lại để biểu diễn một ký tự có mã lớn hơn 65.535.

</details>

<details>
<summary><b>Câu 23:</b> Đếm số mã Unicode trong chuỗi thế nào?</summary>

`s.codePointCount(0, s.length())`. `"a😀b"` có `length()` là 4 nhưng `codePointCount` là 3.

</details>

<details>
<summary><b>Câu 24:</b> Đi qua từng ký tự đúng cách khi có emoji thế nào?</summary>

Dùng `s.codePoints()`. Nó cho ra các số `int`, mỗi số là một ký tự trọn vẹn. Muốn đổi lại thành chữ thì dùng `Character.toString(codePoint)`.

</details>

<details>
<summary><b>Câu 25:</b> <code>\X</code> trong regex khớp với gì?</summary>

Một chữ theo cách mắt người nhìn, dù gồm nhiều mã. Emoji gia đình 👨‍👩‍👧 gồm 5 mã Unicode, `length()` là 8, nhưng `\X` chỉ đếm là 1. Dùng nó khi cần đếm chữ để giới hạn độ dài hiển thị.

</details>

### Khác

<details>
<summary><b>Câu 26:</b> Bên trong, chuỗi Java hoạt động theo bảng mã nào?</summary>

UTF-16. Mỗi `char` là một đơn vị UTF-16. Khi toàn chữ Latin đơn giản, Java cất gọn 1 byte mỗi chữ, nhưng `charAt` vẫn hoạt động như cũ.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao nên viết <code>toLowerCase(Locale.ROOT)</code> cho mã lệnh?</summary>

Để kết quả không phụ thuộc ngôn ngữ của máy, ví dụ chữ `I` của Thổ Nhĩ Kỳ.

</details>

<details>
<summary><b>Câu 28:</b> <code>strip()</code> có bỏ được khoảng trắng không ngắt <code>\u00A0</code> không?</summary>

Không. Phải tự thay. Ví dụ `s.replace('\u00A0', ' ').strip()`. Ký tự này hay lẫn vào khi copy từ trang web hoặc Word.

</details>

<details>
<summary><b>Câu 29:</b> Hai chuỗi trông giống nhau mà so không bằng, bước tìm lỗi đầu tiên là gì?</summary>

In `length()` và mã của từng ký tự ra xem. Ví dụ `s.codePoints().forEach(c -> System.out.printf("U+%04X ", c))`. Ký tự vô hình như `U+00A0`, `U+200B`, `U+FEFF` sẽ lộ ra ngay.

</details>

<details>
<summary><b>Câu 30:</b> Đổi sang chữ hoa có luôn giữ nguyên độ dài không?</summary>

Không. `ß` viết hoa thành `SS`. Vì vậy đừng cấp sẵn mảng theo `s.length()` rồi mới đổi chữ hoa.

</details>

---

| [« Bài 5: Biểu thức chính quy](./05-regular-expressions.md) | [Về đầu trang](#bài-6-unicode-và-chữ-tiếng-việt-unicode-and-encoding) | [Bài 7: Bài toán phỏng vấn »](./07-interview-problems.md) |
| :--- | :---: | ---: |
