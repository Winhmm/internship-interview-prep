# Bài 2: Luồng byte (Byte Streams)

> **Java Core · File I/O · Bài 2/4**
>
> Ảnh, nhạc, PDF, file ZIP không phải là chữ, chúng là **dãy byte**. Và chúng thường to, không thể bốc cả lên bộ nhớ một lúc. `InputStream` và `OutputStream` là cách Java cho dữ liệu **chảy qua** từng chút một, như nước qua ống. Hiểu hai lớp này là hiểu luôn cách tải file, đọc mạng, nén ZIP, vì tất cả đều dùng chung một ý tưởng.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu stream (luồng dữ liệu) là gì, và vì sao không nhầm với Stream của Java 8
- [x] Chép file bằng vòng lặp với mảng đệm, hiểu từng dòng của nó
- [x] Giải thích vì sao có đệm thì nhanh gấp hàng chục lần
- [x] Lồng các stream vào nhau: đệm, nén, tính mã băm
- [x] Đọc và ghi file ZIP, tải file lớn mà không tốn bộ nhớ

**Bản đồ bài học:**

```mermaid
mindmap
  root((Luồng byte))
    Hai chiều
      InputStream đọc vào
      OutputStream ghi ra
    Vòng lặp kinh điển
      read trả về số byte
      Hết thì trả về -1
      transferTo
    Đệm
      Ít lần chạm đĩa
      BufferedInputStream
      flush
    Lồng nhau
      Decorator
      GZIP
      Digest
    Dùng ở đâu
      Chép file
      Tải mạng
      ZIP
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **chuyển nước từ giếng về bể**. Đọc từng byte là múc bằng **muỗng**, có đệm là múc bằng **xô**. Số nước như nhau, số lần đi thì khác một trời một vực.
> 2. Khi dạy, cho hai em chuyển một chậu đậu: một em dùng đũa gắp từng hạt, một em dùng chén.
> 3. Gõ lại vòng lặp ở [mục 2](#2-vòng-lặp-kinh-điển) cho tới khi thuộc. Nó xuất hiện trong mọi ngôn ngữ.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Đường dẫn và file](./01-paths-and-files.md), [try-with-resources](../exceptions/05-try-with-resources.md), [Mảng](../basics/05-arrays.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. Thời gian đo trên máy 2 lõi, ổ SSD.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Hai lớp cha](#1-hai-lớp-cha)
2. [Vòng lặp kinh điển](#2-vòng-lặp-kinh-điển)
3. [Đệm](#3-đệm)
4. [Lồng stream vào nhau](#4-lồng-stream-vào-nhau)
5. [ZIP](#5-zip)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: chép file có tiến độ, kiểm tra và giới hạn](#8-ví-dụ-tổng-hợp-chép-file-có-tiến-độ-kiểm-tra-và-giới-hạn)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Nhà Tí có cái **giếng** ở cuối vườn và cái **bể** trong bếp. Mỗi sáng phải chuyển nước.

Hôm đầu Tí cầm **cái muỗng**. Múc một muỗng, đi năm mươi mét, đổ vào bể, quay lại. Tới trưa bể mới ướt đáy.

Hôm sau Tí cầm **cái xô**. Cũng quãng đường đó, mỗi chuyến được tám lít. Hai mươi chuyến là xong. Nước không nặng hơn, chân không nhanh hơn, chỉ là **bớt số chuyến**.

Mẹ dạy thêm ba điều:

- Chuyến cuối nước giếng cạn, xô chỉ đầy **một nửa**. Đổ đúng nửa xô đó thôi, đừng tưởng là đầy.
- Về tới nhà phải **đổ xô vào bể**, để xô nước ngoài sân thì trong bếp vẫn không có nước.
- Muốn nước sạch thì **gắn thêm cái lọc** vào đầu ống. Muốn đo lượng nước thì gắn thêm đồng hồ. Ống nối ống, nước vẫn chảy.

Đối chiếu sang Java:

- Giếng là **file**, bể là nơi nhận.
- Muỗng là `read()` từng byte, xô là **mảng đệm** `byte[8192]`.
- "Xô đầy một nửa" là **số byte mà `read` trả về**.
- "Đổ xô vào bể" là **`flush`** và `close`.
- Gắn lọc vào ống là **lồng stream**: nén, giải nén, băm.

![Múc nước bằng muỗng đi nghìn chuyến, bằng xô đi hai mươi chuyến](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Byte** | Đơn vị dữ liệu nhỏ nhất khi đọc ghi, giá trị 0 tới 255 | Một giọt nước |
| **`InputStream`** | Nguồn để **đọc** byte vào chương trình | Vòi nước chảy vào |
| **`OutputStream`** | Nơi để **ghi** byte ra | Ống xả ra |
| **Buffer (đệm)** | Mảng tạm giữ nhiều byte | Cái xô |
| **`flush`** | Đẩy hết phần còn trong đệm ra ngoài | Đổ nốt xô nước |
| **Lồng stream (decorator)** | Stream này bọc stream kia để thêm chức năng | Gắn lọc vào đầu ống |
| **EOF** | End Of File, hết dữ liệu | Giếng cạn |
| **Checksum (mã băm)** | Con số tóm tắt nội dung, đổi một byte là khác hẳn | Dấu niêm phong |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1 | Chép file bằng tay, hiểu vì sao cần đệm |
| **Lần hai** | 3.2, 4, 5, 8 | Nén, băm, làm việc với ZIP, tải file |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời câu hỏi về `read` trả về `int`, NIO channel |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Hai lớp cha

Mọi thứ trong bài này đều là con của hai lớp trừu tượng:

| Đọc vào: `InputStream` | Ghi ra: `OutputStream` |
| :--- | :--- |
| `Files.newInputStream(path)` | `Files.newOutputStream(path)` |
| `socket.getInputStream()` | `socket.getOutputStream()` |
| `new ByteArrayInputStream(bytes)` | `new ByteArrayOutputStream()` |
| `file.getInputStream()` của Spring khi upload | `response.getOutputStream()` khi tải xuống |

Nguồn là gì cũng được: file, mạng, mảng byte. Cách dùng **giống hệt nhau**. Đó là [đa hình](../oop/06-polymorphism.md) phục vụ bạn hằng ngày.

> [!NOTE]
> **Đừng nhầm** hai chữ "stream". `InputStream` là dòng **byte** chảy từ file hay mạng. `Stream<T>` của Java 8 ([bài này](../lambda-and-streams/04-stream-basics.md)) là dòng **đối tượng** để lọc và biến đổi. Trùng tên, không liên quan.

---

## 2. Vòng lặp kinh điển

```java
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    static long copy(Path from, Path to) throws IOException {
        long total = 0;
        try (InputStream in = Files.newInputStream(from);
             OutputStream out = Files.newOutputStream(to)) {
            byte[] buffer = new byte[8192];                  // cái xô 8 KB
            int n;
            while ((n = in.read(buffer)) != -1) {            // múc: được n byte, -1 là hết
                out.write(buffer, 0, n);                     // đổ ĐÚNG n byte, không phải cả xô
                total += n;
            }
        }
        return total;
    }

    public static void main(String[] args) throws IOException {
        Path a = Files.createTempFile("a", ".bin");
        Path b = Files.createTempFile("b", ".bin");
        Files.write(a, new byte[20_000]);
        System.out.println(copy(a, b) + " bytes, same content: " + (Files.mismatch(a, b) == -1));
    }
}
```

**Kết quả:**

```text
20000 bytes, same content: true
```

![Ba lần múc: 8192, 8192, rồi lần cuối chỉ 3616 byte](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/02-loop.png)

Từng dòng:

- `in.read(buffer)` đổ dữ liệu vào mảng, trả về **số byte thật sự đọc được**. File 20.000 byte thì ba lần là 8192, 8192, 3616.
- `out.write(buffer, 0, n)` chỉ ghi `n` byte đầu. Viết `out.write(buffer)` là lỗi kinh điển: lần cuối ghi cả 8192 byte, trong đó 4576 byte là **rác của lần trước**. File chép ra to hơn bản gốc, ảnh thì hỏng.
- Trả về `-1` nghĩa là hết. Đọc từ mạng thì `n` có thể nhỏ hơn 8192 **bất cứ lúc nào**, không phải chỉ lần cuối.

Hiểu rồi thì từ nay gọi cho gọn, JDK đã viết sẵn đúng vòng lặp đó:

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;

public class Main {
    public static void main(String[] args) throws IOException {
        ByteArrayInputStream in = new ByteArrayInputStream("hello".getBytes());
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        long n = in.transferTo(out);                        // từ Java 9
        System.out.println(n + " " + out);
        System.out.println(in.readAllBytes().length);       // đã đọc hết rồi, còn 0
    }
}
```

**Kết quả:**

```text
5 hello
0
```

| Việc | Cách gọn nhất |
| :--- | :--- |
| Chép file | `Files.copy(from, to)` |
| Chép từ stream vào file | `Files.copy(inputStream, path)` |
| Chép giữa hai stream | `in.transferTo(out)` |
| Đọc hết vào mảng (chỉ khi **nhỏ**) | `in.readAllBytes()` |

---

## 3. Đệm

### 3.1. Muỗng và xô, đo thật

```java
import java.io.BufferedInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    static long countZeros(InputStream in) throws IOException {
        long zeros = 0;
        int b;
        while ((b = in.read()) != -1) {                      // từng byte một
            if (b == 0) {
                zeros++;
            }
        }
        return zeros;
    }

    public static void main(String[] args) throws IOException {
        Path p = Files.createTempFile("data", ".bin");
        Files.write(p, new byte[2_000_000]);

        long t1 = System.nanoTime();
        try (InputStream in = Files.newInputStream(p)) {
            countZeros(in);
        }
        long t2 = System.nanoTime();
        try (InputStream in = new BufferedInputStream(Files.newInputStream(p))) {
            countZeros(in);
        }
        long t3 = System.nanoTime();
        System.out.println("buffered is at least 3 times faster: " + ((t2 - t1) > 3 * (t3 - t2)));
        Files.delete(p);
    }
}
```

**Kết quả:**

```text
buffered is at least 3 times faster: true
```

Trên máy thử nghiệm: đọc 2 triệu byte từng cái một mất khoảng 0,75 giây, có đệm chỉ khoảng 0,04 giây. Code trong vòng lặp **y hệt nhau**, chỉ khác lớp bọc bên ngoài.

Vì sao? Mỗi lần đọc file là một lần **nhờ hệ điều hành**, và cái giá nằm ở lần nhờ, không nằm ở số byte. `BufferedInputStream` nhờ một lần lấy 8 KB, rồi phát dần từng byte từ mảng trong bộ nhớ.

![Không đệm thì mỗi byte một lần gọi hệ điều hành, có đệm thì 8192 byte một lần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/02-buffer.png)

**Khi nào cần `Buffered...`?** Khi bạn đọc hoặc ghi **từng chút một**. Đã tự dùng mảng 8 KB như mục 2, hoặc dùng `transferTo`, thì không cần bọc nữa.

### 3.2. flush và close

```java
import java.io.BufferedOutputStream;
import java.io.IOException;
import java.io.OutputStream;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) throws IOException {
        Path p = Files.createTempFile("out", ".txt");
        OutputStream out = new BufferedOutputStream(Files.newOutputStream(p));
        out.write("hello".getBytes());
        System.out.println("after write: " + Files.size(p));       // còn nằm trong xô
        out.flush();
        System.out.println("after flush: " + Files.size(p));
        out.write(" world".getBytes());
        out.close();                                                // close tự flush
        System.out.println("after close: " + Files.size(p));
    }
}
```

**Kết quả:**

```text
after write: 0
after flush: 5
after close: 11
```

Quên `close()` là file **thiếu phần cuối**, mà không có lỗi nào báo. Dùng try-with-resources thì không bao giờ quên. Gọi `flush()` bằng tay chỉ cần khi muốn bên kia nhận **ngay** trong lúc vẫn còn mở, như khi chat qua mạng.

---

## 4. Lồng stream vào nhau

Mỗi lớp thêm một chức năng, lớp ngoài gọi lớp trong. Đây là mẫu thiết kế **Decorator**, học kỹ ở [bài Decorator](../../design-patterns/structural/02-decorator.md).

```java
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.OutputStream;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.DigestInputStream;
import java.security.MessageDigest;
import java.util.HexFormat;
import java.util.zip.GZIPInputStream;
import java.util.zip.GZIPOutputStream;

public class Main {
    public static void main(String[] args) throws Exception {
        String text = "Hôm nay trời đẹp. ".repeat(1000);
        Path gz = Files.createTempFile("log", ".gz");
        try (OutputStream out = new GZIPOutputStream(Files.newOutputStream(gz))) {        // nén rồi ghi
            out.write(text.getBytes(StandardCharsets.UTF_8));
        }
        System.out.println(text.getBytes(StandardCharsets.UTF_8).length + " -> under 200 bytes: " + (Files.size(gz) < 200));

        MessageDigest sha = MessageDigest.getInstance("SHA-256");
        ByteArrayOutputStream back = new ByteArrayOutputStream();
        try (var in = new GZIPInputStream(new DigestInputStream(Files.newInputStream(gz), sha))) {   // đọc, băm, giải nén
            in.transferTo(back);
        }
        System.out.println(back.toString(StandardCharsets.UTF_8).equals(text));
        System.out.println("checksum has " + HexFormat.of().formatHex(sha.digest()).length() + " hex characters");
    }
}
```

**Kết quả:**

```text
24000 -> under 200 bytes: true
true
checksum has 64 hex characters
```

![Nước chảy qua ba đoạn ống: file, băm, giải nén, rồi tới chương trình](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/02-pipeline.png)

Đọc từ **trong ra ngoài**: byte từ file đi qua `DigestInputStream` (tính mã băm), rồi qua `GZIPInputStream` (giải nén), rồi tới bạn. Dữ liệu chỉ chảy qua **một lần**, không cần lưu bản trung gian. Đóng lớp ngoài cùng là đóng hết.

---

## 5. ZIP

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Map;
import java.util.TreeMap;
import java.util.zip.ZipEntry;
import java.util.zip.ZipInputStream;
import java.util.zip.ZipOutputStream;

public class Main {
    static void zip(Path target, Map<String, String> files) throws IOException {
        try (ZipOutputStream out = new ZipOutputStream(Files.newOutputStream(target))) {
            for (Map.Entry<String, String> e : files.entrySet()) {
                out.putNextEntry(new ZipEntry(e.getKey()));              // mở một file bên trong
                out.write(e.getValue().getBytes());
                out.closeEntry();
            }
        }
    }

    static void unzip(Path source, Path folder) throws IOException {
        try (ZipInputStream in = new ZipInputStream(Files.newInputStream(source))) {
            ZipEntry entry;
            while ((entry = in.getNextEntry()) != null) {
                Path p = folder.resolve(entry.getName()).normalize();
                if (!p.startsWith(folder)) {                             // chặn tên có ../
                    throw new IOException("Bad entry: " + entry.getName());
                }
                Files.createDirectories(p.getParent());
                Files.copy(in, p);                                       // chỉ chép tới hết entry hiện tại
                System.out.println("unzipped " + entry.getName() + " " + Files.size(p));
            }
        }
    }

    public static void main(String[] args) throws IOException {
        Path zip = Files.createTempDirectory("z").resolve("report.zip");
        zip(zip, new TreeMap<>(Map.of("a.txt", "hello", "data/b.txt", "hi")));
        unzip(zip, Files.createTempDirectory("out"));
        try {
            zip(zip, Map.of("../evil.sh", "rm"));
            unzip(zip, Files.createTempDirectory("out"));
        } catch (IOException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
unzipped a.txt 5
unzipped data/b.txt 2
Bad entry: ../evil.sh
```

Lỗ hổng tên file có `../` nằm trong ZIP nổi tiếng tới mức có tên riêng: **Zip Slip**. Giải nén file do người dùng gửi lên thì luôn phải kiểm tra, và giới hạn luôn **tổng dung lượng** sau khi giải nén: một file ZIP 42 KB có thể bung ra hàng triệu GB ("zip bomb").

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Vì sao read() trả về int chứ không phải byte?

Vì cần thêm một giá trị để báo **hết**: -1. Byte có đủ 256 giá trị, dùng hết rồi, không còn chỗ. Nên `read()` trả về 0 tới 255 cho dữ liệu, -1 cho hết.

### 6.2. byte trong Java có dấu

`byte` chạy từ -128 tới 127. Byte `0xFF` in ra là `-1`. Muốn số 255 thì `b & 0xFF`.

### 6.3. Đệm to hơn có nhanh hơn không?

Từ 1 byte lên 8 KB: nhanh gấp hàng chục lần. Từ 8 KB lên 64 KB: nhanh thêm một chút. Lên 10 MB: không nhanh hơn, chỉ tốn bộ nhớ. 8 KB là mặc định của JDK vì vậy.

### 6.4. NIO Channel và ByteBuffer là gì?

Bộ công cụ cấp thấp hơn: `FileChannel` đọc ghi qua `ByteBuffer`, cho phép nhảy tới vị trí bất kỳ, khóa file, ánh xạ file vào bộ nhớ, và chép file mà dữ liệu không đi qua bộ nhớ của Java. Database, Kafka, Netty dùng nó. Ứng dụng thông thường hiếm khi cần tới, biết tên và biết để làm gì là đủ.

### 6.5. ByteArrayInputStream có cần đóng không?

Không, nó chỉ là mảng trong bộ nhớ. Nhưng cứ đặt trong try-with-resources cũng chẳng hại gì, và code không phải sửa khi đổi sang nguồn khác.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Đọc hai lần

```java
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.InputStream;

public class Main {
    public static void main(String[] args) throws IOException {
        InputStream in = new ByteArrayInputStream(new byte[]{10, 20, 30});
        System.out.println(in.read() + " " + in.read());
        System.out.println(in.readAllBytes().length + " " + in.read());
    }
}
```

**Kết quả:**

```text
10 20
1 -1
```

Stream chỉ chảy **một chiều, một lần**. Đọc rồi là qua. Vì vậy body của một yêu cầu HTTP đọc trong filter rồi thì controller không đọc lại được nữa.

### 7.2. Ghi cả cái xô

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;

public class Main {
    public static void main(String[] args) throws IOException {
        var in = new ByteArrayInputStream("ABCDE".getBytes());
        var out = new ByteArrayOutputStream();
        byte[] buf = new byte[3];
        while (in.read(buf) != -1) {
            out.write(buf);                      // lỗi: bỏ qua số byte đọc được
        }
        System.out.println(out);
    }
}
```

**Kết quả:**

```text
ABCDEC
```

Lần hai chỉ đọc được `DE`, đè lên hai ô đầu. Ô thứ ba vẫn là `C` của lần trước.

### 7.3. Byte âm

```java
import java.io.ByteArrayInputStream;

public class Main {
    public static void main(String[] args) {
        byte[] data = {(byte) 200, 5};
        var in = new ByteArrayInputStream(data);
        System.out.println(data[0] + " " + in.read() + " " + (data[0] & 0xFF));
    }
}
```

**Kết quả:**

```text
-56 200 200
```

---

## 8. Ví dụ tổng hợp: chép file có tiến độ, kiểm tra và giới hạn

Phần lõi của một chức năng tải file lên: không tin kích thước khách khai, báo tiến độ, tính mã băm, hỏng thì dọn sạch.

```java
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.HexFormat;
import java.util.function.LongConsumer;

class Uploader {
    record Result(Path file, long size, String sha256) {
    }

    private final Path folder;
    private final long maxBytes;

    Uploader(Path folder, long maxBytes) {
        this.folder = folder;
        this.maxBytes = maxBytes;
    }

    Result save(InputStream source, LongConsumer onProgress) throws IOException {
        Path temp = Files.createTempFile(folder, "upload", ".part");
        boolean done = false;
        try (InputStream in = source; OutputStream out = Files.newOutputStream(temp)) {
            MessageDigest sha = MessageDigest.getInstance("SHA-256");
            byte[] buffer = new byte[8192];
            long total = 0;
            int n;
            while ((n = in.read(buffer)) != -1) {
                total += n;
                if (total > maxBytes) {                               // đếm byte THẬT, dừng ngay khi vượt
                    throw new IOException("File is larger than " + maxBytes + " bytes");
                }
                out.write(buffer, 0, n);
                sha.update(buffer, 0, n);
                onProgress.accept(total);
            }
            done = true;
            return new Result(temp, total, HexFormat.of().formatHex(sha.digest()));
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        } finally {
            if (!done) {
                Files.deleteIfExists(temp);                           // không để lại file dở dang
            }
        }
    }
}

public class Main {
    public static void main(String[] args) throws IOException {
        Path folder = Files.createTempDirectory("uploads");
        Uploader uploader = new Uploader(folder, 50_000);
        Uploader.Result r = uploader.save(new ByteArrayInputStream(new byte[20_000]),
                t -> System.out.println("  received " + t));
        System.out.println(r.size() + " " + r.sha256().substring(0, 12) + "...");
        try {
            uploader.save(new ByteArrayInputStream(new byte[60_000]), t -> { });
        } catch (IOException e) {
            System.out.println(e.getMessage());
        }
        try (var s = Files.list(folder)) {
            System.out.println("files left: " + s.count());
        }
    }
}
```

**Kết quả:**

```text
  received 8192
  received 16384
  received 20000
20000 28b4f41a7f3e...
File is larger than 50000 bytes
files left: 1
```

Dù file 5 GB, phương thức này vẫn chỉ dùng 8 KB bộ nhớ. Đó là sức mạnh của việc cho dữ liệu chảy qua thay vì bốc cả lên.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `out.write(buffer)` thay vì `write(buffer, 0, n)` | File thừa rác ở cuối |
| 2 | Đọc từng byte không đệm | Chậm hàng chục lần. Dùng mảng hoặc `Buffered...` |
| 3 | Quên đóng khi ghi | Mất phần còn trong đệm. try-with-resources |
| 4 | `readAllBytes` với file lớn | Hết bộ nhớ. `transferTo` |
| 5 | Đọc stream hai lần | Lần hai rỗng. Cần đọc lại thì mở lại hoặc cất vào mảng |
| 6 | Tin `Content-Length` mà khách gửi | Có thể khai gian. Đếm byte thật |
| 7 | Giải nén ZIP không kiểm tra tên | Zip Slip |
| 8 | Dùng stream byte để đọc chữ tiếng Việt | Cắt đôi một ký tự. Dùng Reader ở [bài 3](./03-readers-and-writers.md) |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - `InputStream` đọc vào, `OutputStream` ghi ra, làm việc với **byte**.
> - Vòng lặp: `while ((n = in.read(buffer)) != -1) out.write(buffer, 0, n);`, hoặc `in.transferTo(out)`.
> - `read` trả về **số byte đọc được**, -1 là hết.
> - Đệm giảm **số lần gọi hệ điều hành**. 8 KB là đủ.
> - `close` tự `flush`. Luôn dùng try-with-resources.
> - Lồng được: băm, nén, đệm. Đọc từ trong ra ngoài.
> - Stream chỉ đọc được **một lần**.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Nhận dạng ảnh PNG

Mọi file PNG bắt đầu bằng 8 byte: `137 80 78 71 13 10 26 10`. Viết `isPng(Path)` chỉ đọc 8 byte đầu.

**Kết quả cần in ra** cho một file PNG giả và một file chữ:

```text
true false
```

<details>
<summary><b>Gợi ý</b></summary>

`in.readNBytes(8)` rồi `Arrays.equals`. Nhớ ép `(byte) 137`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Arrays;

public class Main {
    private static final byte[] PNG = {(byte) 137, 80, 78, 71, 13, 10, 26, 10};

    static boolean isPng(Path p) throws IOException {
        try (InputStream in = Files.newInputStream(p)) {
            return Arrays.equals(in.readNBytes(8), PNG);
        }
    }

    public static void main(String[] args) throws IOException {
        Path a = Files.createTempFile("a", ".png");
        Files.write(a, new byte[]{(byte) 137, 80, 78, 71, 13, 10, 26, 10, 0, 0, 0});
        Path b = Files.createTempFile("b", ".png");
        Files.writeString(b, "I am not an image");
        System.out.println(isPng(a) + " " + isPng(b));
    }
}
```

Đừng tin đuôi file. Khi nhận file tải lên, kiểm tra vài byte đầu chắc hơn nhiều.

</details>

### 11.2. Vừa: Chia nhỏ và ghép lại

Chia một file thành các mảnh 10 byte, rồi ghép lại, kiểm tra giống bản gốc.

**Kết quả cần in ra** với file 25 byte:

```text
10 10 5 same: true
```

<details>
<summary><b>Gợi ý</b></summary>

`in.readNBytes(10)` trả về mảng ngắn hơn ở lần cuối, và mảng rỗng khi hết.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

public class Main {
    static List<Path> split(Path file, int size) throws IOException {
        List<Path> parts = new ArrayList<>();
        try (InputStream in = Files.newInputStream(file)) {
            byte[] chunk;
            while ((chunk = in.readNBytes(size)).length > 0) {
                parts.add(Files.write(Files.createTempFile("part", ".bin"), chunk));
            }
        }
        return parts;
    }

    static void join(List<Path> parts, Path target) throws IOException {
        try (OutputStream out = Files.newOutputStream(target)) {
            for (Path p : parts) {
                Files.copy(p, out);
            }
        }
    }

    public static void main(String[] args) throws IOException {
        Path original = Files.write(Files.createTempFile("o", ".bin"), "abcdefghijklmnopqrstuvwxy".getBytes());
        List<Path> parts = split(original, 10);
        for (Path p : parts) {
            System.out.print(Files.size(p) + " ");
        }
        Path joined = Files.createTempFile("j", ".bin");
        join(parts, joined);
        System.out.println("same: " + (Files.mismatch(original, joined) == -1));
    }
}
```

Đây là cách các trang tải file lớn lên theo mảnh: rớt mạng thì chỉ gửi lại mảnh bị mất.

</details>

### 11.3. Khó: Tự viết một đoạn ống

Viết `CountingOutputStream` bọc một `OutputStream` khác, đếm số byte đi qua. Dùng nó để biết GZIP nén được bao nhiêu mà không cần ghi ra file.

**Kết quả cần in ra** khi nén 10.000 chữ `a`:

```text
10000 -> under 100: true
```

<details>
<summary><b>Gợi ý</b></summary>

Kế thừa `FilterOutputStream`, ghi đè `write(int)` và `write(byte[], int, int)`. Đích cuối cùng có thể là `OutputStream.nullOutputStream()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.FilterOutputStream;
import java.io.IOException;
import java.io.OutputStream;
import java.util.zip.GZIPOutputStream;

public class Main {
    static class CountingOutputStream extends FilterOutputStream {
        private long count = 0;

        CountingOutputStream(OutputStream out) {
            super(out);
        }

        @Override
        public void write(int b) throws IOException {
            out.write(b);
            count++;
        }

        @Override
        public void write(byte[] b, int off, int len) throws IOException {
            out.write(b, off, len);                // gọi thẳng, đừng để lớp cha ghi từng byte
            count += len;
        }

        long count() {
            return count;
        }
    }

    public static void main(String[] args) throws IOException {
        var compressed = new CountingOutputStream(OutputStream.nullOutputStream());
        var raw = new CountingOutputStream(new GZIPOutputStream(compressed));
        try (raw) {
            raw.write("a".repeat(10_000).getBytes());
        }
        System.out.println(raw.count() + " -> under 100: " + (compressed.count() < 100));
    }
}
```

Một lớp đặt trước GZIP đếm byte gốc, một lớp đặt sau đếm byte đã nén. Cùng một đoạn ống, gắn ở hai chỗ.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> <code>InputStream</code> và <code>OutputStream</code> khác nhau thế nào?</summary>

`InputStream` để đọc dữ liệu vào chương trình, `OutputStream` để ghi ra. Cả hai làm việc với byte.

</details>

<details>
<summary><b>Câu 2:</b> <code>InputStream</code> có liên quan gì tới <code>Stream</code> của Java 8 không?</summary>

Không, chỉ trùng tên. Một bên là dòng byte từ file hay mạng, một bên là dòng đối tượng để xử lý.

</details>

<details>
<summary><b>Câu 3:</b> Khi nào dùng luồng byte, khi nào dùng luồng ký tự?</summary>

Byte cho ảnh, nhạc, PDF, ZIP, dữ liệu mạng. Ký tự (Reader, Writer) cho văn bản.

</details>

<details>
<summary><b>Câu 4:</b> <code>in.read(buffer)</code> trả về gì?</summary>

Số byte thật sự đọc được, có thể nhỏ hơn độ dài mảng. Trả về -1 khi hết dữ liệu.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao phải viết <code>out.write(buffer, 0, n)</code>?</summary>

Lần đọc cuối thường không đầy mảng. Ghi cả mảng là ghi luôn phần rác còn lại từ lần trước.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao <code>read()</code> không tham số trả về <code>int</code>?</summary>

Cần 256 giá trị cho dữ liệu và thêm -1 để báo hết. Kiểu `byte` không đủ chỗ.

</details>

<details>
<summary><b>Câu 7:</b> <code>in.transferTo(out)</code> làm gì?</summary>

Chép toàn bộ từ stream này sang stream kia, có sẵn vòng lặp và mảng đệm. Có từ Java 9.

</details>

<details>
<summary><b>Câu 8:</b> Khi nào không nên dùng <code>readAllBytes()</code>?</summary>

Khi dữ liệu lớn hoặc không biết trước độ lớn. Nó nạp tất cả vào bộ nhớ.

</details>

<details>
<summary><b>Câu 9:</b> Đọc xong một <code>InputStream</code>, đọc lại từ đầu được không?</summary>

Thường là không. Dữ liệu chỉ chảy một lần, phải mở stream mới.

</details>

### Đệm

<details>
<summary><b>Câu 10:</b> Vì sao có đệm lại nhanh hơn?</summary>

Giảm số lần gọi hệ điều hành. Mỗi lần gọi tốn kém, còn lấy 1 byte hay 8 KB trong một lần gọi thì gần như nhau.

</details>

<details>
<summary><b>Câu 11:</b> Khi nào không cần bọc <code>BufferedInputStream</code>?</summary>

Khi đã đọc bằng mảng vài KB hoặc dùng `transferTo`. Bọc thêm cũng không nhanh hơn.

</details>

<details>
<summary><b>Câu 12:</b> Kích thước đệm bao nhiêu là hợp lý?</summary>

8 KB, mặc định của JDK. Lớn hơn nữa hầu như không nhanh thêm.

</details>

<details>
<summary><b>Câu 13:</b> <code>flush()</code> làm gì?</summary>

Đẩy phần còn trong đệm ra đích. `close()` tự gọi `flush()`.

</details>

<details>
<summary><b>Câu 14:</b> Khi nào cần tự gọi <code>flush()</code>?</summary>

Khi muốn bên nhận thấy ngay trong lúc stream vẫn mở, như gửi tin nhắn qua socket.

</details>

<details>
<summary><b>Câu 15:</b> Quên <code>close()</code> khi ghi thì hậu quả gì?</summary>

File thiếu phần cuối, không có lỗi nào báo, và file vẫn bị giữ mở.

</details>

### Lồng và nén

<details>
<summary><b>Câu 16:</b> Lồng stream là mẫu thiết kế gì?</summary>

Decorator: mỗi lớp bọc lớp khác cùng kiểu và thêm một chức năng.

</details>

<details>
<summary><b>Câu 17:</b> Đọc <code>new GZIPInputStream(Files.newInputStream(p))</code> thế nào?</summary>

Từ trong ra ngoài: mở file, rồi giải nén những byte đọc được.

</details>

<details>
<summary><b>Câu 18:</b> Phải đóng những lớp nào khi lồng ba lớp?</summary>

Chỉ lớp ngoài cùng, nó tự đóng các lớp bên trong.

</details>

<details>
<summary><b>Câu 19:</b> <code>DigestInputStream</code> dùng để làm gì?</summary>

Tính mã băm của dữ liệu ngay trong lúc đọc, không cần đọc thêm lần nữa.

</details>

<details>
<summary><b>Câu 20:</b> Zip Slip là gì?</summary>

File ZIP chứa tên có `../`, giải nén không kiểm tra sẽ ghi đè file ngoài thư mục đích.

</details>

<details>
<summary><b>Câu 21:</b> Zip bomb là gì, phòng thế nào?</summary>

File nén rất nhỏ nhưng bung ra cực lớn. Phòng bằng cách đếm và giới hạn số byte sau khi giải nén.

</details>

<details>
<summary><b>Câu 22:</b> <code>ZipInputStream.getNextEntry()</code> trả về <code>null</code> khi nào?</summary>

Khi không còn file nào trong ZIP.

</details>

### Vận dụng

<details>
<summary><b>Câu 23:</b> Chép file nhanh gọn nhất bằng gì?</summary>

`Files.copy(from, to)`.

</details>

<details>
<summary><b>Câu 24:</b> Làm sao nhận file 5 GB mà chỉ tốn 8 KB bộ nhớ?</summary>

Đọc từng mảnh vào một mảng 8 KB rồi ghi ngay ra đĩa, không giữ lại.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao không tin kích thước file mà khách khai báo?</summary>

Có thể khai gian. Phải đếm số byte thật trong lúc đọc và dừng khi vượt.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao controller đọc body rỗng sau khi một filter đã đọc?</summary>

Body là stream chỉ đọc được một lần. Filter phải bọc lại yêu cầu để cất nội dung.

</details>

<details>
<summary><b>Câu 27:</b> Kiểm tra một file có thật là ảnh PNG không thì làm gì?</summary>

Đọc 8 byte đầu và so với chữ ký của PNG, không dựa vào đuôi file.

</details>

<details>
<summary><b>Câu 28:</b> <code>(byte) 200</code> in ra gì?</summary>

`-56`, vì `byte` có dấu. Lấy lại 200 bằng `b & 0xFF`.

</details>

<details>
<summary><b>Câu 29:</b> Đang ghi file thì lỗi giữa chừng, nên làm gì với file dở?</summary>

Xóa trong `finally`. Tốt nhất là ghi ra file tạm, xong mới đổi tên.

</details>

<details>
<summary><b>Câu 30:</b> <code>FileChannel</code> khác gì <code>InputStream</code>?</summary>

Cấp thấp hơn: nhảy tới vị trí bất kỳ, khóa file, ánh xạ vào bộ nhớ. Dùng trong database, máy chủ hiệu năng cao.

</details>

---

| [« Bài 1: Đường dẫn và file](./01-paths-and-files.md) | [Về đầu trang](#bài-2-luồng-byte-byte-streams) | [Bài 3: Luồng ký tự »](./03-readers-and-writers.md) |
| :--- | :---: | ---: |
