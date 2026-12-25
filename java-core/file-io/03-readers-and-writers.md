# Bài 3: Đọc ghi văn bản (Readers & Writers)

> **Java Core · File I/O · Bài 3/4**
>
> File chữ cũng chỉ là byte trên đĩa. Muốn thành chữ thì phải **dịch**, và dịch sai bảng mã thì "Phở" thành "Phá»Ÿ". `Reader` và `Writer` lo phần dịch đó. Bài này cũng là nơi bạn học xử lý loại file gặp nhiều nhất khi đi làm: **CSV**, kèm những cái bẫy của nó, và cách đọc một file mười triệu dòng mà không tốn quá vài MB bộ nhớ.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt luồng byte và luồng ký tự, biết khi nào dùng cái nào
- [x] Đọc từng dòng bằng `BufferedReader`, ghi bằng `BufferedWriter`
- [x] Luôn chỉ rõ bảng mã, và biết xử lý file từ Excel
- [x] Đọc và ghi CSV đúng, kể cả khi dữ liệu có dấu phẩy và dấu nháy
- [x] Xử lý file rất lớn theo kiểu đọc tới đâu làm tới đó

**Bản đồ bài học:**

```mermaid
mindmap
  root((Đọc ghi chữ))
    Reader và Writer
      Byte cộng bảng mã
      BufferedReader
      BufferedWriter
    Bảng mã
      UTF-8
      BOM của Excel
    Từng dòng
      readLine trả null
      lines
    CSV
      Dấu phẩy trong dữ liệu
      Dấu nháy kép
      Dùng thư viện
    File lớn
      Không gom hết
      Ghi theo lô
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **phiên dịch viên**: byte là tiếng nước ngoài, chữ là tiếng Việt, bảng mã là **cuốn từ điển**. Cầm nhầm từ điển thì dịch ra chữ vô nghĩa.
> 2. Khi dạy, mở một file tiếng Việt bằng sai bảng mã cho cả lớp thấy "Phá»Ÿ". Ai cũng từng gặp, giờ mới biết vì sao.
> 3. Với CSV, hãy tự viết bộ tách một lần để hiểu, rồi trong dự án thật thì dùng thư viện.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1](./01-paths-and-files.md), [Bài 2: Luồng byte](./02-byte-streams.md), [Unicode và mã hóa](../strings/06-unicode-and-encoding.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Từ byte tới chữ](#1-từ-byte-tới-chữ)
2. [Đọc và ghi từng dòng](#2-đọc-và-ghi-từng-dòng)
3. [File từ Excel và BOM](#3-file-từ-excel-và-bom)
4. [CSV: tưởng dễ](#4-csv-tưởng-dễ)
5. [File rất lớn](#5-file-rất-lớn)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: nhập đơn hàng từ CSV](#8-ví-dụ-tổng-hợp-nhập-đơn-hàng-từ-csv)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Công ty của chị Mai nhận thư từ khắp nơi. Thư nào cũng viết bằng **mật mã số**: 80, 104, 225... Muốn đọc phải tra từ điển.

Cô thư ký mới cầm **từ điển số 1** dịch lá thư được viết bằng **từ điển số 8**. Ra một câu toàn ký tự lạ. Cô báo: *"Thư hỏng rồi chị ơi."* Thư không hỏng, chỉ là **cầm nhầm từ điển**. Từ đó công ty có luật: ngoài bì thư phải ghi rõ dùng từ điển nào.

Có lá thư dài **ba nghìn trang**. Cô thư ký trước dịch hết cả ba nghìn trang ra bàn rồi mới gọi chị Mai vào đọc. Bàn sập. Cô mới thông minh hơn: dịch **một dòng, đọc một dòng**, xong dòng nào bỏ dòng đó.

Rồi tới bảng kê hàng hóa. Mỗi món cách nhau bằng dấu phẩy: `Trà sữa, 30000`. Đẹp. Tới món tên là *"Cơm, canh, cá kho"* thì loạn. Người gửi phải để cả tên trong **ngoặc kép** thì mới hiểu đúng.

- Mật mã số là **byte**. Từ điển là **bảng mã** (charset).
- Người dịch là **`Reader`** và **`Writer`**.
- Dịch một dòng, đọc một dòng là **`BufferedReader.readLine()`**.
- Bảng kê cách nhau bằng dấu phẩy là **CSV**.

![Cùng dãy số, cầm đúng từ điển ra "Phở", cầm nhầm ra chữ lạ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`Reader`** | Đọc byte và dịch thành chữ | Người dịch thư đến |
| **`Writer`** | Dịch chữ thành byte và ghi ra | Người dịch thư đi |
| **Charset (bảng mã)** | Quy tắc đổi giữa chữ và byte | Từ điển |
| **`BufferedReader`** | Reader có đệm, đọc được từng dòng | Dịch cả đoạn, đưa từng dòng |
| **BOM** | Ba byte ẩn ở đầu file báo "đây là UTF-8" | Tem dán trên bì thư |
| **CSV** | File bảng, mỗi dòng một bản ghi, ngăn bằng dấu phẩy | Bảng kê hàng |
| **Xử lý theo lô (batch)** | Gom vài trăm dòng rồi làm một lần | Đợi đủ xe mới chở |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Đọc ghi file chữ đúng bảng mã, từng dòng |
| **Lần hai** | 4, 5, 8 | Đọc CSV, xử lý file lớn trong dự án |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời câu hỏi về `Scanner`, `PrintWriter`, `FileReader` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Từ byte tới chữ

```java
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.Reader;
import java.nio.charset.Charset;
import java.nio.charset.StandardCharsets;
import java.util.Arrays;

public class Main {
    static String decode(byte[] bytes, Charset charset) throws IOException {
        try (Reader reader = new InputStreamReader(new ByteArrayInputStream(bytes), charset)) {
            StringBuilder sb = new StringBuilder();
            int c;
            while ((c = reader.read()) != -1) {            // giờ mỗi lần đọc ra một KÝ TỰ
                sb.append((char) c);
            }
            return sb.toString();
        }
    }

    public static void main(String[] args) throws IOException {
        byte[] bytes = "Phở".getBytes(StandardCharsets.UTF_8);
        System.out.println(Arrays.toString(bytes));
        System.out.println(decode(bytes, StandardCharsets.UTF_8));
        System.out.println(decode(bytes, StandardCharsets.ISO_8859_1).length() + " wrong characters");
    }
}
```

**Kết quả:**

```text
[80, 104, -31, -69, -97]
Phở
5 wrong characters
```

`InputStreamReader` là **cây cầu**: một đầu nhận byte, một đầu nhả chữ, ở giữa là bảng mã. Ba chữ cái của "Phở" là năm byte. Đọc theo từng byte (ISO-8859-1) thì ra năm ký tự lạ.

![InputStreamReader là cây cầu giữa luồng byte và luồng ký tự, ở giữa là bảng mã](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/03-bridge.png)

**Quy tắc:** ở đâu có byte biến thành chữ thì ở đó **ghi rõ bảng mã**. Từ Java 18 mặc định là UTF-8, nhưng trên Java cũ, mặc định tùy hệ điều hành, và đó là lý do tiếng Việt hay hỏng khi đổi máy.

---

## 2. Đọc và ghi từng dòng

```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) throws IOException {
        Path p = Files.createTempFile("menu", ".txt");
        try (BufferedWriter w = Files.newBufferedWriter(p, StandardCharsets.UTF_8)) {
            w.write("Phở bò");
            w.newLine();                                      // xuống dòng theo hệ điều hành
            w.write("Bún chả");
            w.newLine();
        }

        try (BufferedReader r = Files.newBufferedReader(p, StandardCharsets.UTF_8)) {
            String line;
            int number = 0;
            while ((line = r.readLine()) != null) {           // hết file trả về null, không phải -1
                System.out.println(++number + ". " + line);
            }
        }
        try (BufferedReader r = Files.newBufferedReader(p)) {
            System.out.println(r.lines().map(String::length).toList());      // hoặc dùng Stream
        }
    }
}
```

**Kết quả:**

```text
1. Phở bò
2. Bún chả
[6, 7]
```

`readLine()` trả về dòng chữ **không kèm** ký tự xuống dòng, và hiểu cả `\n` lẫn `\r\n`. Hết file thì trả về **`null`**. Dòng trống ở giữa thì trả về chuỗi rỗng `""`, đừng nhầm hai cái.

Ghi nhiều dòng có định dạng thì `PrintWriter` tiện hơn, vì có `println` và `printf`:

```java
import java.io.IOException;
import java.io.PrintWriter;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) throws IOException {
        Path p = Files.createTempFile("bill", ".txt");
        try (PrintWriter out = new PrintWriter(Files.newBufferedWriter(p))) {
            out.println("BILL");
            out.printf("%-10s%8d%n", "Tea", 30_000);
            if (out.checkError()) {                            // PrintWriter KHÔNG ném IOException
                throw new IOException("Cannot write the bill");
            }
        }
        System.out.print(Files.readString(p));
    }
}
```

**Kết quả:**

```text
BILL
Tea          30000
```

> [!WARNING]
> `PrintWriter` **nuốt lỗi**: đĩa đầy cũng im lặng. Phải hỏi `checkError()`. Với dữ liệu quan trọng thì dùng `BufferedWriter`.

---

## 3. File từ Excel và BOM

Người dùng lưu file từ Excel bằng "CSV UTF-8". Bạn đọc cột đầu tiên tên `name`, so với `"name"` ra **`false`**, dù nhìn y hệt:

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    static String stripBom(String s) {
        return s.startsWith("\uFEFF") ? s.substring(1) : s;
    }

    public static void main(String[] args) throws IOException {
        Path p = Files.createTempFile("excel", ".csv");
        Files.writeString(p, "\uFEFFname,price\nTrà,30000\n");       // Excel thêm ký tự ẩn này
        String header = Files.readAllLines(p).get(0);
        String first = header.split(",")[0];
        System.out.println(first.equals("name") + " " + first.length());
        System.out.println(stripBom(first).equals("name"));
    }
}
```

**Kết quả:**

```text
false 5
true
```

Ký tự ẩn đó là **BOM**. Java không tự bỏ, bạn phải bỏ. Chiều ngược lại: xuất CSV cho người dùng mở bằng Excel thì nên **thêm** `\uFEFF` ở đầu, không thì tiếng Việt trong Excel bị vỡ.

---

## 4. CSV: tưởng dễ

### 4.1. split(",") sai ở đâu?

```java
public class Main {
    public static void main(String[] args) {
        String line = "2,\"Cơm, canh, cá kho\",55000,\"Quán \"\"Chị Bảy\"\"\"";
        System.out.println(line);
        String[] parts = line.split(",");
        System.out.println(parts.length + " columns, but there should be 4");
    }
}
```

**Kết quả:**

```text
2,"Cơm, canh, cá kho",55000,"Quán ""Chị Bảy"""
6 columns, but there should be 4
```

Luật của CSV (chuẩn RFC 4180):

- Dữ liệu có dấu phẩy, dấu nháy hoặc xuống dòng thì **bọc trong nháy kép**.
- Dấu nháy kép bên trong thì **viết hai lần**.
- Một bản ghi có thể kéo dài **nhiều dòng**, nếu trong nháy có xuống dòng.

### 4.2. Bộ tách tự viết

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static List<String> parse(String line) {
        List<String> fields = new ArrayList<>();
        StringBuilder field = new StringBuilder();
        boolean quoted = false;
        for (int i = 0; i < line.length(); i++) {
            char c = line.charAt(i);
            if (quoted) {
                if (c == '"' && i + 1 < line.length() && line.charAt(i + 1) == '"') {
                    field.append('"');                       // hai nháy liền nhau là một nháy thật
                    i++;
                } else if (c == '"') {
                    quoted = false;                          // đóng ngoặc
                } else {
                    field.append(c);                         // dấu phẩy ở đây chỉ là chữ
                }
            } else if (c == '"') {
                quoted = true;
            } else if (c == ',') {
                fields.add(field.toString());
                field.setLength(0);
            } else {
                field.append(c);
            }
        }
        fields.add(field.toString());                        // ô cuối cùng
        return fields;
    }

    static String quote(String s) {                          // chiều ghi ra
        boolean needed = s.contains(",") || s.contains("\"") || s.contains("\n");
        return needed ? "\"" + s.replace("\"", "\"\"") + "\"" : s;
    }

    public static void main(String[] args) {
        System.out.println(String.join(" | ", parse("2,\"Cơm, canh, cá kho\",55000,\"Quán \"\"Chị Bảy\"\"\"")));
        System.out.println(parse("a,,c,").size() + " columns");
        System.out.println(quote("Cơm, canh") + " " + quote("tea") + " " + quote("5\" pipe"));
    }
}
```

**Kết quả:**

```text
2 | Cơm, canh, cá kho | 55000 | Quán "Chị Bảy"
4 columns
"Cơm, canh" tea "5"" pipe"
```

![Đi từng ký tự với hai trạng thái: ngoài ngoặc và trong ngoặc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/03-csv-states.png)

Bộ tách này là một **máy hai trạng thái**: đang ở ngoài ngoặc, hay đang ở trong ngoặc. Dấu phẩy chỉ có nghĩa khi ở ngoài. Nó vẫn chưa xử lý bản ghi nhiều dòng, nên trong dự án thật hãy dùng thư viện: **Apache Commons CSV**, OpenCSV, hoặc Jackson CSV.

### 4.3. Cẩn thận khi xuất CSV

Một ô bắt đầu bằng `=`, `+`, `-`, `@` thì Excel coi là **công thức** và chạy nó. Kẻ xấu đặt tên tài khoản là `=HYPERLINK(...)`, kế toán mở file xuất ra là dính. Với dữ liệu do người dùng nhập, thêm một dấu nháy đơn `'` vào trước những ô như vậy. Tên của lỗi này: **CSV injection**.

---

## 5. File rất lớn

Nguyên tắc: **không bao giờ gom hết vào một `List`**. Đọc một dòng, xử lý, quên nó đi:

```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

public class Main {
    static int batches = 0;

    static void saveBatch(List<String> batch) {               // thay cho một lệnh INSERT nhiều dòng
        batches++;
        batch.clear();
    }

    public static void main(String[] args) throws IOException {
        Path big = Files.createTempFile("big", ".csv");
        try (BufferedWriter w = Files.newBufferedWriter(big)) {
            for (int i = 1; i <= 1_000_000; i++) {
                w.write(i + ",item" + i + "," + i % 100 + "\n");
            }
        }

        long total = 0;
        List<String> batch = new ArrayList<>(1000);
        try (BufferedReader r = Files.newBufferedReader(big)) {
            String line;
            while ((line = r.readLine()) != null) {
                total += Integer.parseInt(line.substring(line.lastIndexOf(',') + 1));
                batch.add(line);
                if (batch.size() == 1000) {
                    saveBatch(batch);
                }
            }
        }
        if (!batch.isEmpty()) {
            saveBatch(batch);                                  // lô cuối thường không đủ 1000
        }
        System.out.println("file larger than 15 MB: " + (Files.size(big) > 15_000_000));
        System.out.println("total " + total + ", batches " + batches);
        Files.delete(big);
    }
}
```

```console
$ java -Xmx16m Main
file larger than 15 MB: true
total 49500000, batches 1000
```

Một triệu dòng, file gần 20 MB, chạy ngon trong heap **16 MB**. Cách này xử lý file 20 GB cũng chỉ tốn chừng đó bộ nhớ.

![Băng chuyền: đọc từng dòng, gom đủ một nghìn thì ghi xuống database rồi dọn trống](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/03-batch.png)

Gom lô 500 tới 1000 dòng rồi mới ghi xuống database, vì mỗi câu lệnh là một chuyến đi mạng. Quên xử lý **lô cuối** là lỗi rất hay gặp: file 1.000.300 dòng mà database thiếu 300.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. FileReader có gì không ổn?

`new FileReader("a.txt")` trước Java 11 **không cho chọn bảng mã**, luôn dùng mặc định của hệ điều hành. Cứ dùng `Files.newBufferedReader(path, charset)`.

### 6.2. Scanner hay BufferedReader?

`Scanner` tách sẵn số, chữ, tiện cho **nhập từ bàn phím** và bài tập nhỏ. `BufferedReader` nhanh hơn nhiều lần với file lớn. Làm bài thuật toán có hàng trăm nghìn số đầu vào thì phải đổi sang `BufferedReader`.

### 6.3. Gặp byte sai bảng mã thì sao?

`Files.readString` và `Files.newBufferedReader` **ném** `MalformedInputException`. Còn `new InputStreamReader(in, charset)` thì **im lặng** thay bằng ký tự `�`. Thấy `MalformedInputException` nghĩa là file không phải UTF-8, thường là file cũ từ Windows. Hỏi người gửi, hoặc thử `Charset.forName("windows-1258")` (tiếng Việt).

### 6.4. Xuống dòng: \n hay \r\n?

Windows dùng `\r\n`, Linux và macOS dùng `\n`. Đọc bằng `readLine` thì không phải lo. Tự `split("\n")` thì trên file Windows, mỗi dòng dính thêm `\r` ở cuối. Dùng `split("\\R")` hoặc `lines()`.

### 6.5. Đọc và ghi cùng một file được không?

Không nên. Mở để ghi là file bị xóa trắng ngay, chưa kịp đọc gì. Ghi ra file tạm rồi đổi tên, như [bài 1](./01-paths-and-files.md#61-ghi-file-mà-mất-điện-giữa-chừng-thì-sao).

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. split bỏ mất ô trống

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        System.out.println("a,b,,".split(",").length);
        System.out.println("a,b,,".split(",", -1).length);
        System.out.println(Arrays.toString(",a".split(",")));
    }
}
```

**Kết quả:**

```text
2
4
[, a]
```

`split` mặc định **bỏ các ô trống ở cuối**. Với dữ liệu dạng bảng, luôn truyền `-1`.

### 7.2. Dòng trống và hết file

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.StringReader;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader r = new BufferedReader(new StringReader("a\n\nb"));
        String line;
        int count = 0;
        while ((line = r.readLine()) != null && !line.isEmpty()) {
            count++;
        }
        System.out.println(count + " [" + line + "] " + r.readLine() + " " + r.readLine());
    }
}
```

**Kết quả:**

```text
1 [] b null
```

Điều kiện `!line.isEmpty()` làm vòng lặp dừng ở dòng trống, bỏ sót `b`. Muốn bỏ qua dòng trống thì `continue` bên trong, đừng đặt vào điều kiện của `while`.

### 7.3. Đọc từng ký tự

```java
import java.io.IOException;
import java.io.StringReader;

public class Main {
    public static void main(String[] args) throws IOException {
        StringReader r = new StringReader("ở😀");
        int n = 0;
        while (r.read() != -1) {
            n++;
        }
        System.out.println(n);
    }
}
```

**Kết quả:**

```text
3
```

`Reader` đọc từng `char`. Chữ `ở` là một `char`, còn biểu tượng cảm xúc cần **hai**. Xem [Unicode](../strings/06-unicode-and-encoding.md).

---

## 8. Ví dụ tổng hợp: nhập đơn hàng từ CSV

Đọc file, kiểm tra từng dòng, dòng tốt thì cộng vào báo cáo, dòng hỏng thì ghi ra file lỗi kèm số dòng và lý do để người dùng sửa.

```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

class OrderImporter {
    record Order(String customer, String item, int quantity) {
        static Order parse(String line) {
            String[] f = line.split(",", -1);
            if (f.length != 3) {
                throw new IllegalArgumentException("expected 3 columns, got " + f.length);
            }
            String customer = f[0].strip();
            if (customer.isEmpty()) {
                throw new IllegalArgumentException("missing customer");
            }
            int quantity;
            try {
                quantity = Integer.parseInt(f[2].strip());
            } catch (NumberFormatException e) {
                throw new IllegalArgumentException("bad quantity '" + f[2].strip() + "'");
            }
            if (quantity <= 0) {
                throw new IllegalArgumentException("quantity must be positive");
            }
            return new Order(customer, f[1].strip(), quantity);
        }
    }

    record Report(int ok, int failed, Map<String, Integer> byItem) {
    }

    static Report run(Path input, Path errors) throws IOException {
        Map<String, Integer> byItem = new TreeMap<>();
        int ok = 0;
        int failed = 0;
        try (BufferedReader in = Files.newBufferedReader(input, StandardCharsets.UTF_8);
             BufferedWriter err = Files.newBufferedWriter(errors, StandardCharsets.UTF_8)) {
            in.readLine();                                             // bỏ dòng tiêu đề
            int number = 1;
            String line;
            while ((line = in.readLine()) != null) {
                number++;
                if (line.isBlank()) {
                    continue;
                }
                try {
                    Order o = Order.parse(line);
                    byItem.merge(o.item(), o.quantity(), Integer::sum);
                    ok++;
                } catch (IllegalArgumentException e) {
                    failed++;
                    err.write("line " + number + ": " + e.getMessage() + " | " + line);
                    err.newLine();
                }
            }
        }
        return new Report(ok, failed, byItem);
    }
}

public class Main {
    public static void main(String[] args) throws IOException {
        Path input = Files.createTempFile("orders", ".csv");
        Path errors = Files.createTempFile("errors", ".txt");
        Files.write(input, List.of("customer,item,quantity", "An,Trà sữa,2", "Bình,Bánh,x", "", ",Trà sữa,1",
                "Chi,Trà sữa,3", "Dũng,Bánh", "An,Bánh,0", "Hoa,Bánh,4"));
        System.out.println(OrderImporter.run(input, errors));
        System.out.print(Files.readString(errors));
    }
}
```

**Kết quả:**

```text
Report[ok=3, failed=4, byItem={Bánh=4, Trà sữa=5}]
line 3: bad quantity 'x' | Bình,Bánh,x
line 5: missing customer | ,Trà sữa,1
line 7: expected 3 columns, got 2 | Dũng,Bánh
line 8: quantity must be positive | An,Bánh,0
```

Người dùng nhận được danh sách lỗi có **số dòng**, sửa đúng chỗ rồi nộp lại. Một dòng hỏng không làm hỏng cả file. Đây là khác biệt giữa một chức năng nhập liệu dùng được và một chức năng bị gọi điện phàn nàn mỗi ngày.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Không ghi rõ bảng mã | Tiếng Việt hỏng khi đổi máy, đổi Java |
| 2 | `line.split(",")` cho CSV | Sai khi dữ liệu có dấu phẩy. Dùng thư viện |
| 3 | `split(",")` không có `-1` | Mất ô trống ở cuối |
| 4 | Quên BOM khi nhận file từ Excel | Cột đầu tiên không bao giờ khớp tên |
| 5 | `readAllLines` file vài GB | Hết bộ nhớ. `readLine` hoặc `lines` |
| 6 | Quên lưu lô cuối | Thiếu dữ liệu ở cuối file |
| 7 | `PrintWriter` mà không `checkError` | Đĩa đầy cũng không biết |
| 8 | `while ((line = r.readLine()) != null && !line.isEmpty())` | Dừng ở dòng trống đầu tiên |
| 9 | Báo lỗi "file không hợp lệ" mà không nói dòng nào | Người dùng bó tay. Luôn kèm số dòng |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Reader, Writer** = luồng byte + **bảng mã**. Luôn ghi rõ UTF-8.
> - `BufferedReader.readLine()` trả về `null` khi hết, `""` khi gặp dòng trống.
> - Excel thêm BOM `\uFEFF` ở đầu file.
> - CSV có luật về nháy kép. Tự viết để hiểu, dùng thư viện để làm thật.
> - File lớn: đọc từng dòng, xử lý theo lô, nhớ lô cuối.
> - Nhập liệu tốt là báo được **dòng nào, sai gì**.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Đánh số dòng

Đọc một file, ghi ra file mới với số thứ tự trước mỗi dòng, canh ba chữ số.

**Kết quả cần in ra** cho hai dòng "xin chào" và "tạm biệt":

```text
001 xin chào
002 tạm biệt
```

<details>
<summary><b>Gợi ý</b></summary>

`"%03d %s"` với `formatted`. Mở cả `BufferedReader` và `BufferedWriter` trong một `try`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) throws IOException {
        Path in = Files.writeString(Files.createTempFile("in", ".txt"), "xin chào\ntạm biệt\n");
        Path out = Files.createTempFile("out", ".txt");
        try (BufferedReader r = Files.newBufferedReader(in);
             BufferedWriter w = Files.newBufferedWriter(out)) {
            String line;
            int n = 0;
            while ((line = r.readLine()) != null) {
                w.write("%03d %s".formatted(++n, line));
                w.newLine();
            }
        }
        System.out.print(Files.readString(out));
    }
}
```

</details>

### 11.2. Vừa: Thống kê log

Mỗi dòng log có dạng `2026-05-20 10:15:03 ERROR PaymentService timeout`. Đếm số dòng theo mức (`INFO`, `ERROR`...), và tìm lớp có nhiều `ERROR` nhất.

**Kết quả cần in ra:**

```text
{ERROR=3, INFO=2}
worst: PaymentService 2
```

<details>
<summary><b>Gợi ý</b></summary>

`split(" ", 5)` giới hạn số phần để nội dung cuối không bị cắt vụn. Dùng `merge` với `TreeMap`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.StringReader;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) throws IOException {
        String log = """
                2026-05-20 10:15:03 INFO OrderService created order 1
                2026-05-20 10:15:04 ERROR PaymentService timeout after 5 s
                2026-05-20 10:15:05 INFO OrderService created order 2
                2026-05-20 10:15:09 ERROR MailService smtp refused
                2026-05-20 10:16:00 ERROR PaymentService timeout after 5 s
                """;
        Map<String, Integer> levels = new TreeMap<>();
        Map<String, Integer> errors = new TreeMap<>();
        try (BufferedReader r = new BufferedReader(new StringReader(log))) {
            String line;
            while ((line = r.readLine()) != null) {
                String[] f = line.split(" ", 5);
                levels.merge(f[2], 1, Integer::sum);
                if (f[2].equals("ERROR")) {
                    errors.merge(f[3], 1, Integer::sum);
                }
            }
        }
        System.out.println(levels);
        errors.entrySet().stream().max(Map.Entry.comparingByValue())
                .ifPresent(e -> System.out.println("worst: " + e.getKey() + " " + e.getValue()));
    }
}
```

</details>

### 11.3. Khó: Sắp xếp file lớn hơn bộ nhớ

File có rất nhiều số, mỗi dòng một số, không nạp hết vào bộ nhớ được. Sắp tăng dần bằng cách: chia thành các mảnh nhỏ, sắp từng mảnh, rồi **trộn** các mảnh lại.

**Kết quả cần in ra** với 10 số và mảnh cỡ 3:

```text
4 chunks -> 1 2 3 4 5 6 7 8 9 10
```

<details>
<summary><b>Gợi ý</b></summary>

Khi trộn, mỗi mảnh mở một `BufferedReader`. Dùng `PriorityQueue` giữ số nhỏ nhất hiện tại của từng mảnh: lấy ra, ghi, rồi đọc số kế tiếp từ chính mảnh đó.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

public class Main {
    record Head(int value, BufferedReader source) {
    }

    static Path writeSorted(List<Integer> chunk) throws IOException {
        chunk.sort(null);
        Path p = Files.createTempFile("chunk", ".txt");
        Files.write(p, chunk.stream().map(String::valueOf).toList());
        chunk.clear();
        return p;
    }

    static List<Path> split(Path input, int size) throws IOException {
        List<Path> parts = new ArrayList<>();
        List<Integer> chunk = new ArrayList<>(size);
        try (BufferedReader r = Files.newBufferedReader(input)) {
            String line;
            while ((line = r.readLine()) != null) {
                chunk.add(Integer.valueOf(line));
                if (chunk.size() == size) {
                    parts.add(writeSorted(chunk));
                }
            }
        }
        if (!chunk.isEmpty()) {
            parts.add(writeSorted(chunk));
        }
        return parts;
    }

    static void merge(List<Path> parts, Path output) throws IOException {
        PriorityQueue<Head> heap = new PriorityQueue<>(Comparator.comparingInt(Head::value));
        List<BufferedReader> readers = new ArrayList<>();
        try (BufferedWriter w = Files.newBufferedWriter(output)) {
            for (Path p : parts) {
                BufferedReader r = Files.newBufferedReader(p);
                readers.add(r);
                heap.add(new Head(Integer.parseInt(r.readLine()), r));
            }
            while (!heap.isEmpty()) {
                Head h = heap.poll();
                w.write(h.value() + "\n");
                String next = h.source().readLine();
                if (next != null) {
                    heap.add(new Head(Integer.parseInt(next), h.source()));
                }
            }
        } finally {
            for (BufferedReader r : readers) {
                r.close();
            }
        }
    }

    public static void main(String[] args) throws IOException {
        Path input = Files.write(Files.createTempFile("n", ".txt"),
                List.of("9", "4", "7", "1", "8", "2", "6", "3", "10", "5"));
        List<Path> parts = split(input, 3);
        Path output = Files.createTempFile("sorted", ".txt");
        merge(parts, output);
        System.out.println(parts.size() + " chunks -> " + String.join(" ", Files.readAllLines(output)));
    }
}
```

Đây là **external merge sort**, đúng cách MySQL làm khi `ORDER BY` trên dữ liệu lớn hơn bộ đệm sắp xếp.

</details>

---

## 12. Câu hỏi ôn tập

### Reader và Writer

<details>
<summary><b>Câu 1:</b> <code>Reader</code> khác <code>InputStream</code> ở điểm nào?</summary>

`InputStream` đọc byte. `Reader` đọc ký tự, tức là đã dịch byte qua một bảng mã.

</details>

<details>
<summary><b>Câu 2:</b> <code>InputStreamReader</code> làm gì?</summary>

Là cầu nối: nhận một luồng byte và bảng mã, cho ra ký tự.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao luôn nên ghi rõ bảng mã?</summary>

Mặc định của Java cũ tùy hệ điều hành, nên cùng một file đọc trên hai máy ra hai kết quả. Ghi rõ UTF-8 là hết.

</details>

<details>
<summary><b>Câu 4:</b> "Phở" có mấy ký tự, mấy byte trong UTF-8?</summary>

3 ký tự, 5 byte. Chữ `ở` tốn 3 byte.

</details>

<details>
<summary><b>Câu 5:</b> Từ Java mấy thì mặc định là UTF-8 trên mọi hệ điều hành?</summary>

Java 18. Riêng các phương thức của `Files` thì luôn mặc định UTF-8.

</details>

<details>
<summary><b>Câu 6:</b> <code>readLine()</code> trả về gì khi hết file?</summary>

`null`. Dòng trống thì trả về chuỗi rỗng.

</details>

<details>
<summary><b>Câu 7:</b> <code>readLine()</code> có trả về ký tự xuống dòng không?</summary>

Không, nó cắt bỏ, và hiểu cả `\n` lẫn `\r\n`.

</details>

<details>
<summary><b>Câu 8:</b> <code>PrintWriter</code> nguy hiểm ở chỗ nào?</summary>

Không ném `IOException` khi ghi lỗi. Phải tự hỏi `checkError()`.

</details>

<details>
<summary><b>Câu 9:</b> <code>Scanner</code> và <code>BufferedReader</code> chọn cái nào?</summary>

`Scanner` cho nhập từ bàn phím, tách số tiện. `BufferedReader` cho file lớn, nhanh hơn nhiều.

</details>

<details>
<summary><b>Câu 10:</b> <code>FileReader</code> cũ có vấn đề gì?</summary>

Trước Java 11 không chọn được bảng mã. Nên dùng `Files.newBufferedReader`.

</details>

### Bảng mã và Excel

<details>
<summary><b>Câu 11:</b> BOM là gì?</summary>

Ký tự ẩn `\uFEFF` ở đầu file, Excel thêm vào để đánh dấu UTF-8.

</details>

<details>
<summary><b>Câu 12:</b> Đọc CSV từ Excel mà cột đầu tiên không khớp tên, vì sao?</summary>

Tên cột dính BOM ở trước. Bỏ ký tự `\uFEFF` rồi mới so.

</details>

<details>
<summary><b>Câu 13:</b> Xuất CSV cho người dùng mở bằng Excel thì cần thêm gì?</summary>

Ghi `\uFEFF` ở đầu file để Excel hiểu là UTF-8, tiếng Việt không vỡ.

</details>

<details>
<summary><b>Câu 14:</b> <code>MalformedInputException</code> nghĩa là gì?</summary>

File có byte không hợp lệ với bảng mã đang dùng, thường là file không phải UTF-8.

</details>

<details>
<summary><b>Câu 15:</b> Thấy ký tự <code>�</code> trong kết quả nghĩa là gì?</summary>

Có byte không dịch được và đã bị thay thế. Dữ liệu gốc ở chỗ đó coi như mất.

</details>

### CSV

<details>
<summary><b>Câu 16:</b> Vì sao <code>split(",")</code> không đủ để đọc CSV?</summary>

Dữ liệu có thể chứa dấu phẩy trong nháy kép, dấu nháy viết đôi, hoặc xuống dòng bên trong ô.

</details>

<details>
<summary><b>Câu 17:</b> Trong CSV, dấu nháy kép bên trong dữ liệu viết thế nào?</summary>

Viết hai lần, và cả ô được bọc trong nháy kép.

</details>

<details>
<summary><b>Câu 18:</b> <code>"a,b,,".split(",")</code> ra mấy phần tử?</summary>

2, vì ô trống ở cuối bị bỏ. Truyền `-1` thì ra 4.

</details>

<details>
<summary><b>Câu 19:</b> Thư viện nào nên dùng để đọc CSV?</summary>

Apache Commons CSV, OpenCSV hoặc Jackson CSV.

</details>

<details>
<summary><b>Câu 20:</b> CSV injection là gì?</summary>

Ô bắt đầu bằng `=`, `+`, `-`, `@` bị Excel chạy như công thức. Dữ liệu người dùng nhập phải được vô hiệu trước khi xuất.

</details>

### File lớn

<details>
<summary><b>Câu 21:</b> Đọc file 20 GB trong heap 16 MB được không?</summary>

Được, nếu đọc từng dòng, xử lý rồi bỏ, không gom vào danh sách.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao nên ghi xuống database theo lô?</summary>

Mỗi câu lệnh là một chuyến đi mạng. Gom 500 tới 1000 dòng một lần nhanh hơn nhiều so với từng dòng.

</details>

<details>
<summary><b>Câu 23:</b> Lỗi hay gặp nhất khi xử lý theo lô?</summary>

Quên lưu lô cuối cùng khi nó chưa đủ kích thước.

</details>

<details>
<summary><b>Câu 24:</b> <code>Files.lines</code> và <code>BufferedReader.readLine</code> khác nhau thế nào?</summary>

Cùng đọc từng dòng. `lines` cho `Stream`, tiện lọc và đếm. `readLine` tiện khi cần số dòng, xử lý lỗi từng dòng.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao vòng <code>while</code> dừng ở dòng trống là sai?</summary>

File có thể có dòng trống ở giữa, phần sau bị bỏ sót. Nên `continue` khi gặp dòng trống.

</details>

<details>
<summary><b>Câu 26:</b> Đọc và ghi đè cùng một file có được không?</summary>

Không. Mở để ghi là nội dung cũ mất ngay. Ghi ra file tạm rồi đổi tên.

</details>

### Vận dụng

<details>
<summary><b>Câu 27:</b> Chức năng nhập CSV tốt cần báo lỗi thế nào?</summary>

Kèm số dòng, lý do và nội dung dòng đó, để người dùng sửa đúng chỗ.

</details>

<details>
<summary><b>Câu 28:</b> Một dòng hỏng có nên dừng cả việc nhập không?</summary>

Tùy nghiệp vụ. Thường thì ghi lại lỗi và đi tiếp. Nếu cần "tất cả hoặc không gì" thì dùng giao dịch.

</details>

<details>
<summary><b>Câu 29:</b> <code>split("\n")</code> với file từ Windows có vấn đề gì?</summary>

Mỗi dòng còn dính `\r` ở cuối. Dùng `lines()` hoặc `split("\\R")`.

</details>

<details>
<summary><b>Câu 30:</b> Sắp xếp file lớn hơn bộ nhớ bằng cách nào?</summary>

Chia mảnh, sắp từng mảnh rồi ghi ra, sau đó trộn các mảnh bằng hàng đợi ưu tiên.

</details>

---

| [« Bài 2: Luồng byte](./02-byte-streams.md) | [Về đầu trang](#bài-3-đọc-ghi-văn-bản-readers--writers) | [Bài 4: Serialization »](./04-serialization.md) |
| :--- | :---: | ---: |
