# Bài 1: Đường dẫn và file (Path & Files)

> **Java Core · File I/O · Bài 1/4**
>
> Chương trình tắt là mọi biến biến mất. Muốn còn lại thì phải ghi ra **file**. Java có hai bộ công cụ cho việc này: bộ cũ `java.io.File` từ 1996, và bộ mới `java.nio.file` từ Java 7, gọn và an toàn hơn hẳn. Bài này dạy bộ mới: đọc ghi một file trong **một dòng**, tạo, chép, xóa, đi khắp cây thư mục, và tránh những cái bẫy về đường dẫn làm chương trình chạy trên máy bạn mà không chạy trên máy khác.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt đường dẫn tuyệt đối và tương đối, biết "thư mục hiện tại" là đâu
- [x] Đọc, ghi, ghi thêm một file chữ bằng `Files`
- [x] Kiểm tra, tạo, chép, đổi tên, xóa file và thư mục
- [x] Đi khắp cây thư mục bằng `Files.walk`
- [x] Chặn lỗ hổng "path traversal" khi nhận tên file từ người dùng

**Bản đồ bài học:**

```mermaid
mindmap
  root((File và Path))
    Path
      Chỉ là địa chỉ
      Tuyệt đối và tương đối
      resolve
      normalize
    Files đọc ghi
      readString
      writeString
      lines
    Files quản lý
      exists
      copy và move
      delete
      createDirectories
    Cây thư mục
      list
      walk
    An toàn
      try-with-resources
      Path traversal
      Ghi rồi đổi tên
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **bưu tá**: `Path` là **địa chỉ ghi trên phong bì**, `Files` là **bưu tá** đi tới đó làm việc. Ghi địa chỉ một căn nhà chưa xây vẫn được.
> 2. Khi dạy, cho học sinh in `Path.of("").toAbsolutePath()` trong IntelliJ và trong terminal. Hai kết quả khác nhau, và đó là lý do của câu "sao không tìm thấy file".
> 3. Vừa đọc vừa mở thư mục bên cạnh, xem file hiện ra, biến mất.

> [!NOTE]
> **Kiến thức cần có trước:** [Exceptions](../exceptions/03-checked-and-unchecked.md), vì mọi thao tác file đều có thể ném `IOException`. Mục 5 cần [Stream](../lambda-and-streams/04-stream-basics.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. Các ví dụ tạo file trong thư mục tạm hoặc thư mục hiện tại.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Path: địa chỉ](#1-path-địa-chỉ)
2. [Đọc và ghi file chữ](#2-đọc-và-ghi-file-chữ)
3. [Quản lý file và thư mục](#3-quản-lý-file-và-thư-mục)
4. [Đi khắp cây thư mục](#4-đi-khắp-cây-thư-mục)
5. [Hai bộ công cụ](#5-hai-bộ-công-cụ)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: dọn thư mục Downloads](#8-ví-dụ-tổng-hợp-dọn-thư-mục-downloads)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tí viết thư cho bạn. Trên phong bì ghi địa chỉ.

Lần đầu Tí ghi: *"Nhà màu xanh, bên trái"*. Bưu tá hỏi: *"Bên trái của **chỗ nào**?"* Đứng ở cổng trường thì ra nhà cô Lan, đứng ở chợ thì ra tiệm sửa xe. Cùng một dòng chữ, hai nơi khác nhau, tùy người đọc **đang đứng ở đâu**.

Lần sau Tí ghi đủ: *"Số 12, hẻm Hoa Sữa, phường 3, thành phố Hồ Chí Minh"*. Đứng ở đâu cũng tới đúng một chỗ.

Tí còn học được vài điều nữa. Ghi địa chỉ một căn nhà **chưa xây** cũng được, tới lúc bưu tá đi giao mới biết không có. Và có hôm một người lạ đưa phong bì ghi: *"Vào nhà Tí, rồi **đi ra cửa sau, sang nhà hàng xóm**, lấy cái ti vi"*. Bưu tá mà cứ làm theo thì to chuyện.

- Địa chỉ là **`Path`**. Bưu tá là **`Files`**.
- "Bên trái" là **đường dẫn tương đối**, phụ thuộc thư mục hiện tại.
- Địa chỉ đủ là **đường dẫn tuyệt đối**.
- "Đi ra cửa sau" là **`../`**, và là cách tấn công tên **path traversal**.

![Địa chỉ tương đối dẫn tới hai nơi khác nhau, địa chỉ đầy đủ thì luôn tới một chỗ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`Path`** | Đối tượng mô tả một đường dẫn | Địa chỉ trên phong bì |
| **`Files`** | Lớp tiện ích làm việc thật với file | Bưu tá |
| **Tuyệt đối (absolute)** | Đường dẫn đầy đủ từ gốc | Số nhà, đường, thành phố |
| **Tương đối (relative)** | Tính từ thư mục hiện tại | "Bên trái" |
| **Working directory** | Thư mục mà chương trình đang đứng | Chỗ bạn đang đứng |
| **`IOException`** | Lỗi khi đọc ghi: không có file, hết đĩa, không có quyền | Giao thư không được |
| **NIO.2** | Tên của bộ công cụ mới, gói `java.nio.file` | Bưu điện đời mới |
| **Metadata** | Thông tin về file: kích thước, ngày sửa | Con dấu, ngày gửi |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Đọc, ghi, tạo, chép, xóa file thoải mái |
| **Lần hai** | 4, 5, 8 | Đi khắp cây thư mục, viết công cụ dọn dẹp |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời câu hỏi về `File` cũ, ghi file an toàn, path traversal |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Path: địa chỉ

### 1.1. Tạo và ghép

```java
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) {
        Path p = Path.of("data", "2026", "sales.csv");         // tự dùng dấu / hoặc \ tùy hệ điều hành
        System.out.println(p);
        System.out.println(p.getFileName() + " | " + p.getParent() + " | " + p.getNameCount());

        Path folder = Path.of("data");
        System.out.println(folder.resolve("menu.txt"));        // nối thêm vào
        System.out.println(p.resolveSibling("costs.csv"));     // thay tên file, cùng thư mục
        System.out.println(Path.of("data/../logs/./app.log").normalize());
        System.out.println(Path.of("data").relativize(p));     // từ data đi tới p thế nào
        System.out.println(p.isAbsolute());
    }
}
```

**Kết quả:**

```text
data/2026/sales.csv
sales.csv | data/2026 | 3
data/menu.txt
data/2026/costs.csv
logs/app.log
2026/sales.csv
false
```

`Path` chỉ là **chữ có cấu trúc**. Không dòng nào ở trên đụng tới ổ đĩa, file không tồn tại cũng không sao.

Đừng ghép đường dẫn bằng `folder + "/" + name`. Dễ thừa thiếu dấu gạch, và `\` trên Windows trong chuỗi Java phải viết `\\`. Dùng `Path.of` và `resolve`.

### 1.2. "Thư mục hiện tại" là đâu?

`Path.of("menu.txt")` là đường dẫn **tương đối**, tính từ nơi chương trình được **khởi động**, không phải nơi đặt file `.java` hay `.class`:

| Chạy từ | Thư mục hiện tại |
| :--- | :--- |
| IntelliJ | Thư mục gốc của project (hoặc module) |
| Terminal | Thư mục bạn đang đứng khi gõ `java` |
| Docker | `WORKDIR` trong Dockerfile |

Gặp `NoSuchFileException: menu.txt` thì việc đầu tiên là in ra xem mình đang đứng đâu:

```java
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) {
        Path here = Path.of("").toAbsolutePath();
        System.out.println(here.isAbsolute() + " " + Path.of("menu.txt").toAbsolutePath().startsWith(here));
    }
}
```

**Kết quả:**

```text
true true
```

File đóng **trong JAR** (đặt ở `src/main/resources`) thì không phải là file trên đĩa, không đọc bằng `Path.of` được. Phải dùng `Main.class.getResourceAsStream("/menu.txt")`. Đây là lý do số một của lỗi "chạy trong IDE thì được, đóng JAR thì không".

---

## 2. Đọc và ghi file chữ

### 2.1. File nhỏ: một dòng

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;
import java.util.List;

public class Main {
    public static void main(String[] args) throws IOException {
        Path file = Path.of("menu.txt");
        Files.writeString(file, "Phở 45000\nBún 40000\n");                       // tạo mới hoặc GHI ĐÈ
        Files.writeString(file, "Cơm 35000\n", StandardOpenOption.APPEND);        // ghi thêm vào cuối

        System.out.print(Files.readString(file));                                // cả file thành một chuỗi
        List<String> lines = Files.readAllLines(file);                           // thành danh sách dòng
        System.out.println(lines.size() + " lines, " + Files.size(file) + " bytes");
        Files.delete(file);
    }
}
```

**Kết quả:**

```text
Phở 45000
Bún 40000
Cơm 35000
3 lines, 34 bytes
```

Mặc định là **UTF-8**, tiếng Việt an toàn. Để ý: 30 ký tự (tính cả xuống dòng) mà 34 byte, vì chữ có dấu tốn 2 tới 3 byte ([Unicode](../strings/06-unicode-and-encoding.md)).

> [!WARNING]
> `writeString` không nói gì thêm là **xóa sạch nội dung cũ**. Muốn báo lỗi nếu file đã có thì dùng `StandardOpenOption.CREATE_NEW`.

### 2.2. File lớn: từng dòng một

`readString` và `readAllLines` nạp **cả file** vào bộ nhớ. File log 5 GB thì chết. `Files.lines` đọc tới đâu xử lý tới đó:

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) throws IOException {
        Path log = Path.of("app.log");
        StringBuilder sb = new StringBuilder();
        for (int i = 1; i <= 100_000; i++) {
            sb.append(i % 1000 == 0 ? "ERROR" : "INFO").append(" request ").append(i).append('\n');
        }
        Files.writeString(log, sb);

        try (Stream<String> lines = Files.lines(log)) {          // PHẢI đóng
            System.out.println("errors: " + lines.filter(l -> l.startsWith("ERROR")).count());
        }
        try (Stream<String> lines = Files.lines(log)) {
            lines.filter(l -> l.startsWith("ERROR")).limit(2).forEach(System.out::println);
        }
        Files.delete(log);
    }
}
```

**Kết quả:**

```text
errors: 100
ERROR request 1000
ERROR request 2000
```

`Files.lines`, `Files.list`, `Files.walk` giữ file hoặc thư mục đang mở, nên **luôn đặt trong try-with-resources**. Hầu hết stream khác thì không cần đóng.

![Đọc cả file vào bộ nhớ một lúc, so với đọc từng dòng như băng chuyền](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/01-read-all-vs-lines.png)

---

## 3. Quản lý file và thư mục

```java
import java.io.IOException;
import java.nio.file.DirectoryNotEmptyException;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.NoSuchFileException;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;

public class Main {
    public static void main(String[] args) throws IOException {
        Path shop = Files.createTempDirectory("shop");           // thư mục tạm, tên không trùng
        Path backup = shop.resolve("backup/2026");
        Files.createDirectories(backup);                         // tạo cả các tầng ở giữa
        Path menu = Files.writeString(shop.resolve("menu.txt"), "tea");

        Files.copy(menu, backup.resolve("menu.txt"));
        try {
            Files.copy(menu, backup.resolve("menu.txt"));        // đã có rồi
        } catch (FileAlreadyExistsException e) {
            System.out.println("already exists");
        }
        Files.copy(menu, backup.resolve("menu.txt"), StandardCopyOption.REPLACE_EXISTING);

        Path renamed = Files.move(menu, shop.resolve("menu-old.txt"));      // đổi tên cũng là move
        System.out.println(Files.exists(menu) + " " + Files.exists(renamed) + " " + Files.isDirectory(backup));

        try {
            Files.delete(shop);
        } catch (DirectoryNotEmptyException e) {
            System.out.println("directory is not empty");
        }
        try {
            Files.delete(menu);
        } catch (NoSuchFileException e) {
            System.out.println("nothing to delete");
        }
        System.out.println(Files.deleteIfExists(menu));          // không có thì thôi, không ném lỗi
    }
}
```

**Kết quả:**

```text
already exists
false true true
directory is not empty
nothing to delete
false
```

| Việc | Phương thức | Lưu ý |
| :--- | :--- | :--- |
| Có tồn tại không | `Files.exists(p)` | Kiểm tra xong tới lúc dùng, file vẫn có thể biến mất |
| Tạo thư mục | `createDirectories` | Tạo đủ các tầng, đã có thì không sao |
| Chép | `copy` | Mặc định báo lỗi nếu đích đã có |
| Dời, đổi tên | `move` | |
| Xóa | `delete`, `deleteIfExists` | Thư mục phải rỗng |
| File tạm | `createTempFile`, `createTempDirectory` | Tự xóa khi xong việc |
| Thông tin | `size`, `getLastModifiedTime` | |

Điểm hay của bộ mới: mỗi loại lỗi có **exception riêng nói rõ tên file**. Bộ cũ `file.delete()` chỉ trả về `false`, không biết vì sao.

---

## 4. Đi khắp cây thư mục

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Comparator;
import java.util.stream.Stream;

public class Main {
    static void put(Path root, String name, int size) throws IOException {
        Path p = root.resolve(name);
        Files.createDirectories(p.getParent());
        Files.write(p, new byte[size]);
    }

    public static void main(String[] args) throws IOException {
        Path root = Files.createTempDirectory("photos");
        put(root, "tet/a.jpg", 300);
        put(root, "tet/b.png", 100);
        put(root, "hue/2025/c.jpg", 500);
        put(root, "readme.txt", 10);

        try (Stream<Path> s = Files.list(root)) {                      // chỉ một tầng
            System.out.println("list: " + s.map(p -> p.getFileName().toString()).sorted().toList());
        }
        try (Stream<Path> s = Files.walk(root)) {                      // mọi tầng
            s.filter(Files::isRegularFile)
                    .filter(p -> p.toString().endsWith(".jpg"))
                    .sorted()
                    .forEach(p -> System.out.println("jpg:  " + root.relativize(p)));
        }
        try (Stream<Path> s = Files.walk(root)) {                      // xóa cả cây: con trước, cha sau
            for (Path p : s.sorted(Comparator.reverseOrder()).toList()) {
                Files.delete(p);
            }
        }
        System.out.println(Files.exists(root));
    }
}
```

**Kết quả:**

```text
list: [hue, readme.txt, tet]
jpg:  hue/2025/c.jpg
jpg:  tet/a.jpg
false
```

![Files.list chỉ thấy tầng đầu, Files.walk đi hết mọi tầng của cây thư mục](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/01-walk.png)

Java không có sẵn lệnh "xóa cả thư mục". Phải đi hết cây và xóa **từ dưới lên**, vì thư mục còn đồ thì không xóa được. Sắp `reverseOrder` thì đường dẫn dài (con) đứng trước đường dẫn ngắn (cha).

---

## 5. Hai bộ công cụ

| | `java.io.File` (cũ) | `Path` và `Files` (mới) |
| :--- | :--- | :--- |
| Từ | Java 1.0 | Java 7 |
| Báo lỗi | Trả về `false` | Exception nói rõ lý do |
| Đọc cả file | Tự viết vòng lặp | Một dòng |
| Đi cây thư mục | Tự đệ quy | `walk` |
| Đổi qua lại | `file.toPath()` | `path.toFile()` |

Code mới thì dùng `Path`. Gặp thư viện cũ đòi `File` thì `path.toFile()`. Đừng nhầm `java.io.File` (một lớp) với `java.nio.file.Files` (có chữ s, lớp tiện ích).

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Ghi file mà mất điện giữa chừng thì sao?

File cũ đã bị xóa trắng, file mới ghi được một nửa: mất cả hai. Cách an toàn: ghi ra **file tạm cùng thư mục**, xong hết rồi mới **đổi tên** đè lên. Đổi tên trong cùng một ổ đĩa là thao tác trọn vẹn: hoặc thấy bản cũ, hoặc thấy bản mới.

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;

public class Main {
    static void saveSafely(Path target, String content) throws IOException {
        Path temp = Files.createTempFile(target.toAbsolutePath().getParent(), "save", ".tmp");
        try {
            Files.writeString(temp, content);
            Files.move(temp, target, StandardCopyOption.ATOMIC_MOVE, StandardCopyOption.REPLACE_EXISTING);
        } finally {
            Files.deleteIfExists(temp);              // nếu có lỗi giữa chừng thì dọn
        }
    }

    public static void main(String[] args) throws IOException {
        Path config = Path.of("config.txt");
        saveSafely(config, "v1");
        saveSafely(config, "v2");
        System.out.println(Files.readString(config));
        Files.delete(config);
    }
}
```

**Kết quả:**

```text
v2
```

### 6.2. Path traversal: đừng tin tên file của người dùng

API tải file nhận `name` rồi trả về `uploads/<name>`. Kẻ xấu gửi `../../etc/passwd`:

```java
import java.nio.file.Path;

public class Main {
    static final Path UPLOADS = Path.of("/srv/app/uploads");

    static Path unsafe(String name) {
        return UPLOADS.resolve(name).normalize();
    }

    static Path safe(String name) {
        Path p = UPLOADS.resolve(name).normalize();
        if (!p.startsWith(UPLOADS)) {
            throw new IllegalArgumentException("Bad file name: " + name);
        }
        return p;
    }

    public static void main(String[] args) {
        System.out.println(unsafe("../../../etc/passwd"));
        System.out.println(safe("cat.jpg"));
        try {
            safe("../../../etc/passwd");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
/etc/passwd
/srv/app/uploads/cat.jpg
Bad file name: ../../../etc/passwd
```

Ba bước: nối, **`normalize`**, rồi kiểm tra còn nằm trong thư mục cho phép. Tốt hơn nữa là tự đặt tên file bằng UUID khi lưu, như [bài Upload file](../../spring-boot/advanced/09-files-email-and-external-apis.md).

### 6.3. exists rồi mới đọc có an toàn không?

Không tuyệt đối. Giữa lúc kiểm tra và lúc đọc, tiến trình khác có thể xóa file. Cứ đọc thẳng và bắt `NoSuchFileException` thì chắc hơn.

### 6.4. Windows và Linux khác nhau chỗ nào?

Dấu ngăn (`\` và `/`), Linux **phân biệt hoa thường** (`Menu.txt` khác `menu.txt`), ký tự xuống dòng (`\r\n` và `\n`). Chạy trên Windows được mà lên máy chủ Linux báo không thấy file, hãy nghi chữ hoa chữ thường trước.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. resolve với đường dẫn tuyệt đối

```java
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) {
        System.out.println(Path.of("/data").resolve("a.txt"));
        System.out.println(Path.of("/data").resolve("/etc/hosts"));
        System.out.println(Path.of("a/b").equals(Path.of("a/./b")));
        System.out.println(Path.of("a/b").equals(Path.of("a/./b").normalize()));
    }
}
```

**Kết quả:**

```text
/data/a.txt
/etc/hosts
false
true
```

Nối thêm một đường dẫn **tuyệt đối** thì phần trước bị bỏ hẳn. Thêm một lý do để kiểm tra `startsWith` như mục 6.2.

### 7.2. Ghi hai lần

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) throws IOException {
        Path p = Files.createTempFile("note", ".txt");
        Files.writeString(p, "hello world");
        Files.writeString(p, "bye");
        System.out.println(Files.readString(p) + " " + Files.size(p));
    }
}
```

**Kết quả:**

```text
bye 3
```

Lần ghi thứ hai xóa sạch lần thứ nhất. Chỉ còn ba byte của `bye`.

### 7.3. Dòng trống ở cuối

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) throws IOException {
        Path p = Files.createTempFile("note", ".txt");
        Files.writeString(p, "a\nb\n");
        System.out.println(Files.readAllLines(p).size() + " " + Files.readString(p).split("\n", -1).length);
    }
}
```

**Kết quả:**

```text
2 3
```

`readAllLines` hiểu `\n` là kết thúc dòng, nên có hai dòng. `split` với `-1` coi `\n` là dấu ngăn, nên có thêm phần rỗng ở cuối.

---

## 8. Ví dụ tổng hợp: dọn thư mục Downloads

Xếp file vào thư mục theo loại, và báo cáo dung lượng.

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Stream;

class Organizer {
    private static final Map<String, String> FOLDERS = Map.of(
            "jpg", "images", "png", "images", "pdf", "documents", "docx", "documents", "zip", "archives");

    static String extension(Path p) {
        String name = p.getFileName().toString();
        int dot = name.lastIndexOf('.');
        return dot <= 0 ? "" : name.substring(dot + 1).toLowerCase();      // ".gitignore" không có đuôi
    }

    static Path freeName(Path target) {                                    // trùng tên thì thêm số
        Path candidate = target;
        String name = target.getFileName().toString();
        int dot = name.lastIndexOf('.');
        String base = dot > 0 ? name.substring(0, dot) : name;
        String ext = dot > 0 ? name.substring(dot) : "";
        for (int i = 1; Files.exists(candidate); i++) {
            candidate = target.resolveSibling(base + "-" + i + ext);
        }
        return candidate;
    }

    static Map<String, Long> organize(Path root) throws IOException {
        List<Path> files;
        try (Stream<Path> s = Files.list(root)) {
            files = s.filter(Files::isRegularFile).sorted().toList();      // gom xong mới dời
        }
        Map<String, Long> bytes = new TreeMap<>();
        for (Path file : files) {
            String folder = FOLDERS.getOrDefault(extension(file), "others");
            Path dir = Files.createDirectories(root.resolve(folder));
            bytes.merge(folder, Files.size(file), Long::sum);
            Files.move(file, freeName(dir.resolve(file.getFileName())));
        }
        return bytes;
    }
}

public class Main {
    public static void main(String[] args) throws IOException {
        Path downloads = Files.createTempDirectory("downloads");
        for (String name : List.of("cat.JPG", "cv.pdf", "song.mp3", "photo.png", ".hidden")) {
            Files.write(downloads.resolve(name), new byte[name.length() * 100]);
        }
        Files.createDirectories(downloads.resolve("images"));
        Files.write(downloads.resolve("images/photo.png"), new byte[1]);    // đã có sẵn một file trùng tên

        System.out.println(Organizer.organize(downloads));
        try (Stream<Path> s = Files.walk(downloads)) {
            s.filter(Files::isRegularFile).map(downloads::relativize).sorted().forEach(System.out::println);
        }
    }
}
```

**Kết quả:**

```text
{documents=600, images=1600, others=1500}
documents/cv.pdf
images/cat.JPG
images/photo-1.png
images/photo.png
others/.hidden
others/song.mp3
```

Ba chi tiết của người làm thật: gom danh sách **trước** rồi mới dời (vừa duyệt vừa sửa thư mục dễ sót), đổi đuôi về chữ thường, và không bao giờ ghi đè file trùng tên.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `NoSuchFileException` dù "file nằm ngay đó" | Đứng sai thư mục. In `Path.of("").toAbsolutePath()` |
| 2 | Viết cứng `C:\\Users\\Phong\\...` | Máy khác không có. Dùng đường dẫn tương đối hoặc cấu hình |
| 3 | `writeString` để ghi thêm | Mất nội dung cũ. Thêm `APPEND` |
| 4 | Không đóng `Files.lines`, `Files.walk` | Hết số file được mở cùng lúc |
| 5 | `readAllLines` với file vài GB | Hết bộ nhớ. Dùng `Files.lines` |
| 6 | Đọc file trong JAR bằng `Path.of` | Không thấy. Dùng `getResourceAsStream` |
| 7 | Nhận tên file từ người dùng mà không kiểm tra | Path traversal. `normalize` rồi `startsWith` |
| 8 | `Files.delete` thư mục còn đồ | `DirectoryNotEmptyException`. Xóa từ dưới lên |
| 9 | Nuốt `IOException` bằng `catch` rỗng | Mất dữ liệu mà không ai biết |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **`Path`** là địa chỉ, **`Files`** làm việc thật.
> - Đường dẫn tương đối tính từ **nơi khởi động** chương trình.
> - Nhỏ: `readString`, `writeString`, `readAllLines`. Lớn: `Files.lines` trong try-with-resources.
> - `writeString` **ghi đè**, thêm `APPEND` để ghi tiếp.
> - `createDirectories`, `copy`, `move`, `deleteIfExists`, `walk`.
> - File quan trọng: ghi ra file tạm rồi `move`.
> - Tên file từ người dùng: `resolve`, `normalize`, `startsWith`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Đếm dòng, từ, ký tự

Ghi vào file ba dòng chữ rồi in số dòng, số từ, số ký tự (không tính xuống dòng).

**Kết quả cần in ra** cho `"to be or\nnot to be\n\n"`:

```text
3 lines, 6 words, 17 characters
```

<details>
<summary><b>Gợi ý</b></summary>

`readAllLines`, rồi cộng dồn. Dòng trống thì `split` ra một phần tử rỗng, hãy bỏ qua bằng `isBlank`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

public class Main {
    public static void main(String[] args) throws IOException {
        Path p = Files.createTempFile("poem", ".txt");
        Files.writeString(p, "to be or\nnot to be\n\n");
        List<String> lines = Files.readAllLines(p);
        int words = 0;
        int chars = 0;
        for (String line : lines) {
            words += line.isBlank() ? 0 : line.strip().split("\\s+").length;
            chars += line.length();
        }
        System.out.println(lines.size() + " lines, " + words + " words, " + chars + " characters");
        Files.delete(p);
    }
}
```

</details>

### 11.2. Vừa: File lớn nhất

Tìm 2 file lớn nhất trong một cây thư mục, in đường dẫn tương đối và kích thước.

**Kết quả cần in ra:**

```text
a/b/movie.mp4 9000
a/song.mp3 4000
```

<details>
<summary><b>Gợi ý</b></summary>

`Files.size` ném checked exception nên không dùng thẳng trong lambda được. Viết một hàm bọc lại, đổi thành `UncheckedIOException`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Comparator;
import java.util.stream.Stream;

public class Main {
    static long size(Path p) {
        try {
            return Files.size(p);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    public static void main(String[] args) throws IOException {
        Path root = Files.createTempDirectory("big");
        Files.createDirectories(root.resolve("a/b"));
        Files.write(root.resolve("a/b/movie.mp4"), new byte[9_000]);
        Files.write(root.resolve("a/song.mp3"), new byte[4_000]);
        Files.write(root.resolve("note.txt"), new byte[10]);
        try (Stream<Path> s = Files.walk(root)) {
            s.filter(Files::isRegularFile)
                    .sorted(Comparator.comparingLong(Main::size).reversed())
                    .limit(2)
                    .forEach(p -> System.out.println(root.relativize(p) + " " + size(p)));
        }
    }
}
```

</details>

### 11.3. Khó: Tìm file trùng nội dung

Trong một thư mục có nhiều ảnh bị chép trùng với tên khác nhau. In ra từng nhóm file có **nội dung** giống nhau.

**Kết quả cần in ra:**

```text
[[cat-copy.jpg, cat.jpg]]
```

<details>
<summary><b>Gợi ý</b></summary>

Gom theo kích thước trước (khác kích thước thì chắc chắn khác nội dung), rồi trong mỗi nhóm tính mã băm SHA-256.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.MessageDigest;
import java.util.ArrayList;
import java.util.HexFormat;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Stream;

public class Main {
    static String hash(Path p) throws Exception {
        byte[] digest = MessageDigest.getInstance("SHA-256").digest(Files.readAllBytes(p));
        return HexFormat.of().formatHex(digest);
    }

    static List<List<String>> duplicates(Path root) throws Exception {
        List<Path> files;
        try (Stream<Path> s = Files.walk(root)) {
            files = s.filter(Files::isRegularFile).sorted().toList();
        }
        Map<Long, List<Path>> bySize = new TreeMap<>();
        for (Path p : files) {
            bySize.computeIfAbsent(Files.size(p), k -> new ArrayList<>()).add(p);
        }
        List<List<String>> result = new ArrayList<>();
        for (List<Path> sameSize : bySize.values()) {
            if (sameSize.size() < 2) {
                continue;                                       // một mình một cỡ: khỏi băm
            }
            Map<String, List<String>> byHash = new TreeMap<>();
            for (Path p : sameSize) {
                byHash.computeIfAbsent(hash(p), k -> new ArrayList<>()).add(p.getFileName().toString());
            }
            byHash.values().stream().filter(g -> g.size() > 1).forEach(result::add);
        }
        return result;
    }

    public static void main(String[] args) throws Exception {
        Path root = Files.createTempDirectory("dup");
        Files.writeString(root.resolve("cat.jpg"), "CAT");
        Files.writeString(root.resolve("cat-copy.jpg"), "CAT");
        Files.writeString(root.resolve("dog.jpg"), "DOG");
        Files.writeString(root.resolve("house.jpg"), "HOUSE");
        System.out.println(duplicates(root));
    }
}
```

`dog.jpg` cùng kích thước với `cat.jpg` nhưng khác mã băm nên không bị gom nhầm. `house.jpg` một mình một cỡ, khỏi đọc nội dung.

</details>

---

## 12. Câu hỏi ôn tập

### Path

<details>
<summary><b>Câu 1:</b> <code>Path</code> và <code>Files</code> khác nhau thế nào?</summary>

`Path` chỉ mô tả đường dẫn, không đụng ổ đĩa. `Files` là lớp tiện ích thực hiện việc đọc, ghi, chép, xóa.

</details>

<details>
<summary><b>Câu 2:</b> Tạo <code>Path</code> tới file không tồn tại có lỗi không?</summary>

Không. Lỗi chỉ xảy ra khi `Files` thật sự mở file đó.

</details>

<details>
<summary><b>Câu 3:</b> Đường dẫn tương đối tính từ đâu?</summary>

Từ thư mục nơi chương trình được khởi động, không phải nơi chứa file `.java` hay `.class`.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao chạy trong IntelliJ thì thấy file, chạy bằng terminal thì không?</summary>

Hai nơi có thư mục hiện tại khác nhau. In `Path.of("").toAbsolutePath()` để kiểm tra.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao không nên ghép đường dẫn bằng dấu <code>+</code>?</summary>

Dễ sai dấu ngăn giữa Windows và Linux, thừa hoặc thiếu dấu gạch. Dùng `Path.of` và `resolve`.

</details>

<details>
<summary><b>Câu 6:</b> <code>normalize()</code> làm gì?</summary>

Rút gọn các phần `.` và `..`, ví dụ `data/../logs` thành `logs`. Nó chỉ xử lý chữ, không xem ổ đĩa.

</details>

<details>
<summary><b>Câu 7:</b> <code>Path.of("/data").resolve("/etc/hosts")</code> ra gì?</summary>

`/etc/hosts`. Nối với đường dẫn tuyệt đối thì phần trước bị bỏ.

</details>

### Đọc và ghi

<details>
<summary><b>Câu 8:</b> Đọc cả file chữ nhỏ bằng gì?</summary>

`Files.readString(path)`, có từ Java 11. Mặc định UTF-8.

</details>

<details>
<summary><b>Câu 9:</b> <code>Files.writeString</code> với file đã có thì sao?</summary>

Ghi đè, nội dung cũ mất. Muốn ghi thêm thì truyền `StandardOpenOption.APPEND`.

</details>

<details>
<summary><b>Câu 10:</b> Muốn báo lỗi nếu file đã tồn tại thì làm sao?</summary>

Truyền `StandardOpenOption.CREATE_NEW`.

</details>

<details>
<summary><b>Câu 11:</b> File log 5 GB nên đọc thế nào?</summary>

`Files.lines` trong try-with-resources, xử lý từng dòng. `readAllLines` sẽ làm hết bộ nhớ.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao phải đóng stream của <code>Files.lines</code>?</summary>

Nó giữ file đang mở. Không đóng thì cạn số file hệ điều hành cho phép mở cùng lúc.

</details>

<details>
<summary><b>Câu 13:</b> Đọc file nằm trong JAR bằng gì?</summary>

`getResourceAsStream`. Nó không phải file thật trên đĩa nên `Path.of` không thấy.

</details>

### Quản lý

<details>
<summary><b>Câu 14:</b> <code>createDirectory</code> và <code>createDirectories</code> khác nhau thế nào?</summary>

Bản có chữ s tạo đủ các tầng ở giữa, và không báo lỗi nếu đã có.

</details>

<details>
<summary><b>Câu 15:</b> <code>Files.copy</code> khi file đích đã có thì sao?</summary>

Ném `FileAlreadyExistsException`, trừ khi truyền `REPLACE_EXISTING`.

</details>

<details>
<summary><b>Câu 16:</b> Đổi tên file bằng phương thức nào?</summary>

`Files.move(old, old.resolveSibling("new.txt"))`.

</details>

<details>
<summary><b>Câu 17:</b> <code>delete</code> và <code>deleteIfExists</code> khác nhau thế nào?</summary>

Không có file thì `delete` ném `NoSuchFileException`, `deleteIfExists` trả về `false`.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao không xóa được thư mục?</summary>

Còn đồ bên trong. Phải đi hết cây và xóa từ dưới lên.

</details>

<details>
<summary><b>Câu 19:</b> <code>Files.list</code> và <code>Files.walk</code> khác nhau thế nào?</summary>

`list` chỉ một tầng, `walk` đi hết mọi tầng con.

</details>

<details>
<summary><b>Câu 20:</b> <code>File</code> cũ dở ở điểm nào?</summary>

Lỗi chỉ trả về `false`, không biết lý do. Thiếu nhiều thao tác tiện dụng. Vẫn còn gặp trong thư viện cũ.

</details>

<details>
<summary><b>Câu 21:</b> Đổi <code>Path</code> thành <code>File</code> thế nào?</summary>

`path.toFile()`, chiều ngược lại là `file.toPath()`.

</details>

### An toàn

<details>
<summary><b>Câu 22:</b> Path traversal là gì?</summary>

Kẻ tấn công gửi tên file có `../` để đọc hoặc ghi ra ngoài thư mục cho phép.

</details>

<details>
<summary><b>Câu 23:</b> Chặn path traversal thế nào?</summary>

Nối đường dẫn, `normalize`, rồi kiểm tra `startsWith` thư mục gốc. Hoặc tự đặt tên file bằng UUID.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao nên ghi ra file tạm rồi đổi tên?</summary>

Nếu hỏng giữa chừng thì bản cũ vẫn còn nguyên. Đổi tên là thao tác trọn vẹn.

</details>

<details>
<summary><b>Câu 25:</b> File tạm nên đặt ở đâu khi dùng cách đó?</summary>

Cùng thư mục với file đích, vì đổi tên trọn vẹn chỉ bảo đảm trong cùng một ổ đĩa.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao <code>exists</code> rồi mới đọc vẫn có thể lỗi?</summary>

Giữa hai bước, file có thể bị xóa. Nên đọc thẳng và bắt exception.

</details>

### Vận dụng

<details>
<summary><b>Câu 27:</b> Tên file <code>Menu.txt</code> chạy trên Windows được, lên Linux không thấy, vì sao?</summary>

Linux phân biệt hoa thường. Code đang tìm `menu.txt`.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao file "Phở" có số byte nhiều hơn số ký tự?</summary>

UTF-8 dùng 2 tới 3 byte cho chữ có dấu.

</details>

<details>
<summary><b>Câu 29:</b> Vừa duyệt <code>Files.list</code> vừa dời file có vấn đề gì?</summary>

Có thể sót hoặc gặp file hai lần. Gom ra danh sách trước rồi mới dời.

</details>

<details>
<summary><b>Câu 30:</b> Tìm file trùng nội dung nhanh thì làm gì trước?</summary>

Gom theo kích thước. Khác kích thước chắc chắn khác nội dung, đỡ phải đọc và băm.

</details>

---

| [« Phần JVM: Công cụ và tinh chỉnh](../jvm/06-tools-and-tuning.md) | [Về đầu trang](#bài-1-đường-dẫn-và-file-path--files) | [Bài 2: Luồng byte »](./02-byte-streams.md) |
| :--- | :---: | ---: |
