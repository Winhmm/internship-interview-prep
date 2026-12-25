# Bài 2: Nạp lớp (Class Loading)

> **Java Core · JVM · Bài 2/6**
>
> `ClassNotFoundException` và `NoClassDefFoundError` là hai lỗi người mới sợ nhất, vì thông báo chẳng nói vì sao. Chúng đều đến từ **class loader**, bộ phận đi tìm file `.class` và đưa vào bộ nhớ. Bài này theo chân một lớp từ lúc còn là file trên đĩa tới lúc dùng được, để mỗi lần gặp lỗi bạn biết ngay nó chết ở bước nào.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể ba chặng: nạp, liên kết, khởi tạo
- [x] Biết chính xác khi nào một lớp được khởi tạo, khi nào không
- [x] Giải thích ba class loader và quy tắc "hỏi cha trước"
- [x] Phân biệt bốn lỗi liên quan tới nạp lớp và cách tìm nguyên nhân
- [x] Viết một class loader nhỏ, hiểu vì sao Spring DevTools, Tomcat cần nó

**Bản đồ bài học:**

```mermaid
mindmap
  root((Nạp lớp))
    Ba chặng
      Nạp file
      Liên kết
      Khởi tạo
    Khi nào
      Lần đầu dùng
      Không phải lúc khởi động
    Ba loader
      Bootstrap
      Platform
      Application
    Hỏi cha trước
      An toàn
      Không trùng
    Lỗi
      ClassNotFound
      NoClassDefFound
      ExceptionInInitializer
      NoSuchMethod
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **thuê thợ**: gọi thợ khi có việc, không gọi hết một trăm thợ từ sáng sớm. JVM cũng chỉ nạp lớp khi dùng tới.
> 2. Khi dạy phần lỗi, xóa thử một file `.class` rồi chạy. Thấy lỗi do chính tay mình gây ra thì nhớ rất lâu.
> 3. Gặp lỗi thật, tìm chữ **`Caused by`** cuối cùng trước đã.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: JVM là gì](./01-overview.md), [static và thứ tự khởi tạo](../basics/07-static-and-final.md#4-thứ-tự-khởi-tạo), [classpath](../basics/08-packages-and-maven.md#2-classpath-jvm-tìm-lớp-ở-đâu).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Ba chặng](#1-ba-chặng)
2. [Khi nào một lớp được khởi tạo?](#2-khi-nào-một-lớp-được-khởi-tạo)
3. [Ba class loader](#3-ba-class-loader)
4. [Bốn lỗi, bốn nguyên nhân](#4-bốn-lỗi-bốn-nguyên-nhân)
5. [Lớp đến từ đâu?](#5-lớp-đến-từ-đâu)
6. [Tự viết class loader](#6-tự-viết-class-loader)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: hệ thống plugin tí hon](#9-ví-dụ-tổng-hợp-hệ-thống-plugin-tí-hon)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Công trình của chú Hai cần đủ loại thợ: thợ hồ, thợ điện, thợ nước. Chú không gọi hết tới từ ngày đầu. Đường ống chưa có thì gọi thợ nước tới ngồi chơi à? **Cần ai mới gọi người đó.**

Mỗi lần cần, quy trình như sau:

1. **Tìm hồ sơ.** Chú không tự tìm. Chú gọi cho **anh trai** trước, anh gọi cho **cha**. Cha có sổ thợ gia đình, thợ tin cậy nhất. Cha không có thì anh tìm trong sổ của anh. Anh cũng không có thì chú mới tìm trong sổ của mình.
2. **Kiểm tra giấy tờ.** Chứng chỉ thật hay giả? Giả thì mời về.
3. **Dọn chỗ.** Dành sẵn một tủ đồ, còn trống.
4. **Bắt tay vào việc.** Thợ bày đồ nghề ra tủ. Lúc này mới sẵn sàng.

Có người lạ tới xưng là "thợ điện của gia đình". Chú không sợ: chú luôn hỏi cha trước, mà sổ của cha đã có thợ điện rồi, nên người lạ không bao giờ được chọn.

- Tìm hồ sơ là **nạp** (loading). Hỏi cha trước là **parent delegation**.
- Kiểm tra giấy tờ và dọn chỗ là **liên kết** (linking).
- Bày đồ nghề là **khởi tạo** (initialization): chạy khối `static`.

![Chú Hai hỏi anh, anh hỏi cha: ai có hồ sơ thì trả về, không có mới tự tìm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Class loader** | Bộ phận tìm và nạp lớp | Người đi tìm thợ |
| **Loading** | Đọc file `.class` vào bộ nhớ | Lấy hồ sơ thợ về |
| **Linking** | Kiểm tra và chuẩn bị chỗ | Xem giấy tờ, dọn tủ |
| **Initialization** | Chạy các phần `static` | Bày đồ nghề ra |
| **Parent delegation** | Hỏi loader cha trước khi tự tìm | Hỏi cha trước |
| **Lazy** | Tới lúc cần mới làm | Cần thợ nào gọi thợ đó |
| **Metaspace** | Vùng nhớ chứa thông tin về các lớp | Tủ đựng hồ sơ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4 | Biết lớp được nạp khi nào, đọc hiểu bốn lỗi |
| **Lần hai** | 3, 5 | Hiểu ba loader và cách tìm nguyên nhân lỗi trong dự án |
| **Khi ôn phỏng vấn** | 6, 7 | Viết class loader riêng, trả lời câu hỏi vặn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Ba chặng

![Nạp, liên kết gồm kiểm tra, chuẩn bị, phân giải, rồi khởi tạo](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/02-phases.png)

| Chặng | JVM làm gì | Hỏng thì lỗi gì |
| :--- | :--- | :--- |
| **1. Nạp** | Tìm file `.class`, đọc các byte, tạo đối tượng `Class` | `ClassNotFoundException`, `NoClassDefFoundError` |
| **2. Liên kết: kiểm tra** | Bytecode có hợp lệ không, phiên bản có hỗ trợ không | `VerifyError`, `UnsupportedClassVersionError` |
| **2. Liên kết: chuẩn bị** | Dành chỗ cho trường `static`, đặt giá trị **mặc định** (0, `null`) | |
| **2. Liên kết: phân giải** | Đổi tên (`"java.util.List"`) thành địa chỉ thật | `NoSuchMethodError`, `NoSuchFieldError` |
| **3. Khởi tạo** | Gán giá trị cho trường `static`, chạy khối `static` | `ExceptionInInitializerError` |

Bước "chuẩn bị" giải thích một điều lạ ở [bài static](../basics/07-static-and-final.md#81-thứ-tự-viết-có-quan-trọng): trường `static` có thể được đọc khi vẫn còn là 0. Chỗ đã dọn, đồ chưa bày.

---

## 2. Khi nào một lớp được khởi tạo?

Đúng **lần đầu được dùng thật**. "Dùng thật" là: `new`, gọi phương thức `static`, đọc hoặc gán trường `static` (trừ hằng số), khởi tạo một lớp con, hoặc `Class.forName`.

```java
class Heavy {
    static final int LIMIT = 10;                   // hằng số biên dịch
    static int counter = 0;

    static {
        System.out.println("  Heavy initialized");
    }
}

class Child extends Heavy {
    static {
        System.out.println("  Child initialized");
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        System.out.println("1. declare a variable");
        Heavy h = null;
        System.out.println("2. create an array");
        Heavy[] array = new Heavy[3];
        System.out.println("3. read a constant " + Heavy.LIMIT);
        System.out.println("4. Heavy.class " + Heavy.class.getSimpleName());
        System.out.println("5. read a parent field through the child");
        int c = Child.counter;
        System.out.println("6. new Child()");
        new Child();
        System.out.println("7. again");
        new Child();
    }
}
```

**Kết quả:**

```text
1. declare a variable
2. create an array
3. read a constant 10
4. Heavy.class Heavy
5. read a parent field through the child
  Heavy initialized
6. new Child()
  Child initialized
7. again
```

Bốn dòng đầu **không** khởi tạo gì cả. Khai báo biến, tạo mảng, đọc hằng số, hỏi `.class` đều chưa cần tới đồ nghề. Dòng 5 thú vị: gọi qua `Child` nhưng trường thuộc về `Heavy`, nên chỉ `Heavy` được khởi tạo.

**Vì sao điều này đáng biết?**

- Chương trình khởi động nhanh hơn: lớp nào không dùng thì không tốn gì.
- Lỗi trong khối `static` có thể nổ ở một nơi rất xa, vào lúc rất muộn.
- JVM bảo đảm khởi tạo **đúng một lần**, kể cả khi mười luồng cùng gọi. Đó là nền tảng của cách viết Singleton gọn nhất:

```java
class Config {
    private Config() {
        System.out.println("loading config...");
    }

    private static class Holder {                  // chỉ được nạp khi gọi get()
        static final Config INSTANCE = new Config();
    }

    static Config get() {
        return Holder.INSTANCE;
    }

    static void ping() {
        System.out.println("ping");
    }
}

public class Main {
    public static void main(String[] args) {
        Config.ping();
        System.out.println(Config.get() == Config.get());
    }
}
```

**Kết quả:**

```text
ping
loading config...
true
```

Gọi `ping()` chưa tạo đối tượng nào. Tới `get()` mới tạo, và chỉ một lần, không cần `synchronized`.

---

## 3. Ba class loader

### 3.1. Ai nạp cái gì?

```java
public class Main {
    public static void main(String[] args) throws Exception {
        System.out.println("String:          " + String.class.getClassLoader());
        System.out.println("java.sql.Driver: " + Class.forName("java.sql.Driver").getClassLoader().getClass().getSimpleName());
        System.out.println("Main:            " + Main.class.getClassLoader().getClass().getSimpleName());
        System.out.println("parent of App:   " + Main.class.getClassLoader().getParent().getClass().getSimpleName());
    }
}
```

**Kết quả:**

```text
String:          null
java.sql.Driver: PlatformClassLoader
Main:            AppClassLoader
parent of App:   PlatformClassLoader
```

| Loader | Nạp | Trong truyện |
| :--- | :--- | :--- |
| **Bootstrap** | Phần lõi của JDK: `java.lang`, `java.util`. Viết bằng C++ nên in ra `null` | Cha |
| **Platform** | Các module khác của JDK: `java.sql`... | Anh |
| **Application** | Code của bạn và mọi thư viện trên classpath | Chú Hai |

### 3.2. Hỏi cha trước

![Yêu cầu đi lên tới Bootstrap, không có thì đi xuống dần, cuối cùng Application tự tìm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/02-delegation.png)

Khi cần một lớp, loader **không** tự tìm ngay. Nó hỏi cha, cha hỏi tiếp cha của mình. Chỉ khi cha không có, nó mới tự tìm. Hai lợi ích:

- **An toàn.** Ai đó bỏ một lớp `java.lang.String` giả vào classpath cũng vô ích, vì Bootstrap luôn có bản thật trước.
- **Không trùng.** Mọi nơi cùng dùng một lớp `String` duy nhất.

---

## 4. Bốn lỗi, bốn nguyên nhân

### 4.1. ClassNotFoundException

Ai đó **chủ động** tìm lớp bằng tên (chuỗi), và không thấy.

```java
public class Main {
    public static void main(String[] args) {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
        } catch (ClassNotFoundException e) {
            System.out.println("ClassNotFoundException: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
ClassNotFoundException: com.mysql.cj.jdbc.Driver
```

Thường là: thiếu thư viện trong `pom.xml`, gõ sai tên trong file cấu hình, hoặc `scope` sai.

### 4.2. NoClassDefFoundError

Lúc **biên dịch** có lớp đó, lúc **chạy** thì không:

```java
class Helper {
    static String hi() {
        return "hi";
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("start");
        System.out.println(Helper.hi());
    }
}
```

```console
$ java Main
start
hi
$ rm Helper.class
$ java Main 2>&1 | head -4
start
Exception in thread "main" java.lang.NoClassDefFoundError: Helper
	at Main.main(Main.java:10)
Caused by: java.lang.ClassNotFoundException: Helper
```

Để ý chữ `start` vẫn in ra: lớp thiếu chỉ được phát hiện khi **chạy tới** dòng dùng nó. Vì vậy chương trình có thể chạy ngon cả tuần rồi mới nổ, khi có người bấm vào một chức năng ít dùng.

### 4.3. ExceptionInInitializerError

```java
class Settings {
    static final int PORT = Integer.parseInt("80a");       // lỗi lúc khởi tạo lớp

    static int port() {
        return PORT;
    }
}

public class Main {
    public static void main(String[] args) {
        for (int i = 1; i <= 2; i++) {
            try {
                Settings.port();
            } catch (Throwable t) {
                System.out.println(i + ". " + t.getClass().getSimpleName() + ": " + t.getMessage());
                System.out.println("   cause: " + t.getCause());
            }
        }
    }
}
```

**Kết quả:**

```text
1. ExceptionInInitializerError: null
   cause: java.lang.NumberFormatException: For input string: "80a"
2. NoClassDefFoundError: Could not initialize class Settings
   cause: java.lang.ExceptionInInitializerError: Exception java.lang.NumberFormatException: For input string: "80a" [in thread "main"]
```

Đây là cái bẫy lớn: **lần đầu** là `ExceptionInInitializerError` có nguyên nhân thật. **Từ lần hai trở đi** là `NoClassDefFoundError: Could not initialize class`, khiến bạn đi tìm file bị thiếu trong khi file vẫn còn đó. Gặp chữ *"Could not initialize class"* thì kéo log ngược lên tìm lỗi **đầu tiên**. (JDK đời mới kèm luôn lỗi gốc ở phần `cause` như trên, bản cũ thì để trống, nên thói quen kéo ngược log vẫn cần.)

### 4.4. NoSuchMethodError

Tìm thấy lớp, nhưng là **phiên bản khác**, không có phương thức cần gọi. Gần như chắc chắn là xung đột phiên bản thư viện. Chạy `mvn dependency:tree`, xem [bài Maven](../basics/08-packages-and-maven.md#45-xung-đột-phiên-bản).

### 4.5. Bảng tra nhanh

| Lỗi | Lớp có trên classpath không? | Nhìn vào đâu |
| :--- | :--- | :--- |
| `ClassNotFoundException` | Không | `pom.xml`, tên lớp trong cấu hình |
| `NoClassDefFoundError: X` | Không | Gói JAR lúc chạy, `scope` |
| `NoClassDefFoundError: Could not initialize class X` | Có | Lỗi **trước đó** trong log |
| `NoSuchMethodError` | Có, sai phiên bản | `mvn dependency:tree` |
| `UnsupportedClassVersionError` | Có, biên dịch bằng Java mới hơn | [Phiên bản Java](../basics/09-java-versions.md#4-nâng-cấp-phiên-bản) |

---

## 5. Lớp đến từ đâu?

Khi nghi có hai phiên bản, hỏi thẳng JVM đang dùng file nào:

```java
public class Main {
    public static void main(String[] args) {
        var location = Main.class.getProtectionDomain().getCodeSource().getLocation();
        System.out.println(location.getProtocol() + ", ends with a folder: " + location.getPath().endsWith("/"));
        System.out.println(Main.class.getResource("/java/lang/String.class"));
    }
}
```

**Kết quả:**

```text
file, ends with a folder: true
jrt:/java.base/java/lang/String.class
```

Trong dự án thật, dòng đầu in ra đường dẫn đầy đủ tới file JAR, ví dụ `.../jackson-databind-2.15.2.jar`. Đang chờ bản 2.17 mà thấy 2.15 là tìm ra thủ phạm. Cách khác không cần sửa code: chạy với `-Xlog:class+load`, JVM in ra từng lớp và nơi nó lấy lớp đó.

---

## 6. Tự viết class loader

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Lớp không nhất thiết phải đến từ file. Nó có thể đến từ mạng, từ database, hay từ một thư mục đặc biệt:

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

class FolderLoader extends ClassLoader {
    private final Path folder;

    FolderLoader(Path folder) {
        super(null);                                          // không hỏi loader ứng dụng
        this.folder = folder;
    }

    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        try {
            byte[] bytes = Files.readAllBytes(folder.resolve(name.replace('.', '/') + ".class"));
            return defineClass(name, bytes, 0, bytes.length);
        } catch (IOException e) {
            throw new ClassNotFoundException(name, e);
        }
    }
}

class Plugin {
    static int loads = 0;
}

public class Main {
    public static void main(String[] args) throws Exception {
        Class<?> a = new FolderLoader(Path.of(".")).loadClass("Plugin");
        Class<?> b = new FolderLoader(Path.of(".")).loadClass("Plugin");
        System.out.println(a.getName().equals(b.getName()) + " " + (a == b) + " " + (a == Plugin.class));
        Object plugin = Plugin.class.getDeclaredConstructor().newInstance();
        System.out.println(a.isInstance(plugin));
    }
}
```

**Kết quả:**

```text
true false false
false
```

Ba lớp cùng tên, cùng file, nhưng là **ba lớp khác nhau**. Với JVM, danh tính của một lớp gồm **tên và loader đã nạp nó**. Đó là lời giải cho thông báo kỳ quặc: *"class User cannot be cast to class User"*.

Ai dùng kỹ thuật này?

- **Tomcat**: mỗi ứng dụng web một loader, nên hai ứng dụng dùng hai phiên bản Jackson khác nhau vẫn chạy chung.
- **Spring Boot DevTools**: code của bạn nằm ở một loader riêng. Sửa code thì bỏ loader cũ, tạo loader mới, khởi động lại rất nhanh vì các thư viện vẫn giữ nguyên.
- **Spring Boot fat JAR**: loader riêng biết đọc JAR nằm trong JAR.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Class.forName khác loadClass thế nào?

`Class.forName("X")` nạp **và khởi tạo** (chạy khối `static`). `loader.loadClass("X")` chỉ nạp. Ngày xưa phải viết `Class.forName("com.mysql.jdbc.Driver")` để khối `static` của driver tự đăng ký. Từ JDBC 4 thì không cần nữa, xem [JDBC](../jdbc/01-connecting-and-querying.md).

### 7.2. Lớp có bị gỡ khỏi bộ nhớ không?

Có, khi **loader** của nó không còn ai giữ. Loader ứng dụng sống tới cuối chương trình, nên lớp của bạn thực tế không bao giờ bị gỡ. Với Tomcat, loader của ứng dụng cũ mà còn bị ai giữ lại thì mỗi lần triển khai lại là đầy thêm, tới lúc `OutOfMemoryError: Metaspace`.

### 7.3. Interface có được khởi tạo khi lớp cài đặt nó được khởi tạo không?

Không, trừ khi interface có phương thức `default`. Lớp cha thì luôn được khởi tạo trước.

### 7.4. ServiceLoader là gì?

Cách để thư viện tự giới thiệu mình: trong JAR có file `META-INF/services/java.sql.Driver` ghi tên lớp cài đặt. `ServiceLoader.load(Driver.class)` đọc file đó và tạo đối tượng. JDBC, SLF4J tìm nhau theo cách này.

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Hằng số hay không?

```java
import java.util.UUID;

class A {
    static final String X = "x";

    static {
        System.out.println("A init");
    }
}

class B {
    static final String X = UUID.randomUUID().toString().substring(0, 0);

    static {
        System.out.println("B init");
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("[" + A.X + "]");
        System.out.println("[" + B.X + "]");
    }
}
```

**Kết quả:**

```text
[x]
B init
[]
```

`A.X` là hằng số biên dịch, đã được chép thẳng vào `Main`. `B.X` phải tính lúc chạy nên lớp `B` được khởi tạo.

### 8.2. Vòng tròn khởi tạo

```java
class P {
    static int x = Q.y + 1;
}

class Q {
    static int y = P.x + 1;
}

public class Main {
    public static void main(String[] args) {
        System.out.println(P.x + " " + Q.y);
    }
}
```

**Kết quả:**

```text
2 1
```

`P` đang khởi tạo dở, cần `Q`. `Q` khởi tạo, cần `P.x`, mà `P` đang dở nên đọc được giá trị mặc định 0. `Q.y` là 1, `P.x` là 2. Gọi `Q.y` trước thì kết quả đảo lại. Hai lớp phụ thuộc vòng vào `static` của nhau là một thiết kế nên tránh.

### 8.3. Mảng của lớp có lỗi

```java
class Broken {
    static int x = 1 / 0;
}

public class Main {
    public static void main(String[] args) {
        Broken[] a = new Broken[2];
        System.out.println("array ok " + a.length);
        try {
            new Broken();
        } catch (ExceptionInInitializerError e) {
            System.out.println(e.getCause().getMessage());
        }
    }
}
```

**Kết quả:**

```text
array ok 2
/ by zero
```

---

## 9. Ví dụ tổng hợp: hệ thống plugin tí hon

Chương trình chính không biết trước có những plugin nào. Thả file vào là chạy, tên lớp nằm trong cấu hình.

```java
import java.util.ArrayList;
import java.util.List;

interface Plugin {
    String run(String input);
}

class UpperPlugin implements Plugin {
    public String run(String s) {
        return s.toUpperCase();
    }
}

class BrokenPlugin implements Plugin {
    static final int SIZE = Integer.parseInt("oops");

    public String run(String s) {
        return s;
    }
}

class PluginRegistry {
    private final List<Plugin> plugins = new ArrayList<>();

    void load(List<String> classNames) {
        for (String name : classNames) {
            try {
                Class<?> type = Class.forName(name);
                if (!Plugin.class.isAssignableFrom(type)) {
                    System.out.println("skip " + name + ": not a Plugin");
                    continue;
                }
                plugins.add((Plugin) type.getDeclaredConstructor().newInstance());
                System.out.println("loaded " + name);
            } catch (ClassNotFoundException e) {
                System.out.println("skip " + name + ": not found");
            } catch (ExceptionInInitializerError e) {
                System.out.println("skip " + name + ": static init failed, " + e.getCause().getMessage());
            } catch (ReflectiveOperationException e) {
                System.out.println("skip " + name + ": " + e);
            }
        }
    }

    String runAll(String input) {
        String s = input;
        for (Plugin p : plugins) {
            s = p.run(s);
        }
        return s;
    }
}

public class Main {
    public static void main(String[] args) {
        PluginRegistry registry = new PluginRegistry();
        registry.load(List.of("UpperPlugin", "MissingPlugin", "BrokenPlugin", "java.lang.String"));
        System.out.println(registry.runAll("hello"));
    }
}
```

**Kết quả:**

```text
loaded UpperPlugin
skip MissingPlugin: not found
skip BrokenPlugin: static init failed, For input string: "oops"
skip java.lang.String: not a Plugin
HELLO
```

Một plugin hỏng không kéo sập cả chương trình. Đây là khung xương của mọi hệ thống mở rộng: IntelliJ, Jenkins, Minecraft đều nạp plugin theo ý tưởng này.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Thấy `NoClassDefFoundError` là đi tìm file thiếu | Đọc kỹ: có chữ "Could not initialize" thì lỗi nằm ở khối `static` |
| 2 | Chỉ đọc dòng lỗi cuối cùng trong log | Kéo lên tìm lỗi đầu tiên |
| 3 | Đọc file, gọi mạng trong khối `static` | Lỗi khó bắt, khó thử lại. Làm trong constructor hoặc `@PostConstruct` |
| 4 | Để hai JAR chứa cùng một lớp | Bản nào thắng tùy thứ tự classpath |
| 5 | Bắt `Exception` mà tưởng bắt được mọi lỗi nạp lớp | `NoClassDefFoundError` là `Error`, không phải `Exception` |
| 6 | "class X cannot be cast to class X" | Hai loader khác nhau cùng nạp X. Hay gặp với DevTools |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Ba chặng: **nạp, liên kết, khởi tạo**. Khởi tạo là lúc chạy phần `static`.
> - Lớp chỉ được khởi tạo ở **lần dùng thật đầu tiên**, đúng một lần.
> - Ba loader: **Bootstrap, Platform, Application**. Luôn **hỏi cha trước**.
> - `ClassNotFoundException`: tìm theo tên không thấy. `NoClassDefFoundError`: lúc biên dịch có, lúc chạy không.
> - "Could not initialize class": khối `static` đã hỏng từ trước.
> - Danh tính lớp = tên + loader.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Bác sĩ khám lỗi

Đoán nguyên nhân: (a) `ClassNotFoundException: org.postgresql.Driver`. (b) `NoClassDefFoundError: Could not initialize class com.app.JwtKeys`. (c) `NoSuchMethodError: com.fasterxml.jackson...writeString()`. (d) `UnsupportedClassVersionError ... 65.0`.

<details>
<summary><b>Gợi ý</b></summary>

Tra bảng ở mục 4.5.

</details>

<details>
<summary><b>Lời giải</b></summary>

- (a) Thiếu driver PostgreSQL trong `pom.xml`, hoặc để nhầm `scope` là `test`.
- (b) Khối `static` của `JwtKeys` ném lỗi, có thể vì thiếu biến môi trường chứa khóa. Tìm `ExceptionInInitializerError` trước đó trong log.
- (c) Hai thư viện kéo về hai phiên bản Jackson. Xem `mvn dependency:tree`.
- (d) Biên dịch bằng Java 21, chạy bằng bản cũ hơn.

</details>

### 12.2. Vừa: In gì, theo thứ tự nào?

```java
class Base {
    static { System.out.println("Base"); }
}
class One extends Base {
    static { System.out.println("One"); }
    static void hi() { System.out.println("hi"); }
}
class Two extends Base {
    static { System.out.println("Two"); }
}
```

`main` chạy: `One.hi(); new Two(); One.hi();`

**Kết quả cần in ra:**

```text
Base
One
hi
Two
hi
```

<details>
<summary><b>Gợi ý</b></summary>

`Base` chỉ được khởi tạo một lần, dù có hai lớp con.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Base {
    static {
        System.out.println("Base");
    }
}

class One extends Base {
    static {
        System.out.println("One");
    }

    static void hi() {
        System.out.println("hi");
    }
}

class Two extends Base {
    static {
        System.out.println("Two");
    }
}

public class Main {
    public static void main(String[] args) {
        One.hi();
        new Two();
        One.hi();
    }
}
```

</details>

### 12.3. Khó: Khởi tạo lười có tham số

Lớp `Database` tốn 2 giây để tạo. Viết sao cho: chỉ tạo khi gọi `get()` lần đầu, tạo đúng một lần dù mười luồng cùng gọi, không dùng `synchronized`.

**Kết quả cần in ra** khi 10 luồng cùng gọi:

```text
before: 0
after: 1
```

<details>
<summary><b>Gợi ý</b></summary>

Lớp `Holder` lồng bên trong ở mục 2. Đếm số lần constructor chạy bằng `AtomicInteger`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.concurrent.atomic.AtomicInteger;

class Database {
    static final AtomicInteger CREATED = new AtomicInteger();

    private Database() {
        CREATED.incrementAndGet();
        try {
            Thread.sleep(200);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    private static class Holder {
        static final Database INSTANCE = new Database();
    }

    static Database get() {
        return Holder.INSTANCE;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("before: " + Database.CREATED.get());
        Thread[] threads = new Thread[10];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = new Thread(Database::get);
            threads[i].start();
        }
        for (Thread t : threads) {
            t.join();
        }
        System.out.println("after: " + Database.CREATED.get());
    }
}
```

JVM giữ khóa trong lúc khởi tạo `Holder`, chín luồng còn lại tự động chờ. Đọc `CREATED` làm `Database` được khởi tạo, nhưng `Holder` thì chưa, nên dòng đầu vẫn là 0.

</details>

---

## 13. Câu hỏi ôn tập

### Ba chặng

<details>
<summary><b>Câu 1:</b> Ba chặng của việc nạp lớp?</summary>

Nạp (đọc file `.class`), liên kết (kiểm tra, chuẩn bị, phân giải), khởi tạo (chạy phần `static`).

</details>

<details>
<summary><b>Câu 2:</b> Giá trị <code>static</code> được gán ở chặng nào?</summary>

Chặng chuẩn bị đặt giá trị mặc định 0 hoặc `null`. Chặng khởi tạo mới gán giá trị bạn viết.

</details>

<details>
<summary><b>Câu 3:</b> Bước kiểm tra (verify) để làm gì?</summary>

Bảo đảm bytecode hợp lệ, không phá JVM. File `.class` có thể bị sửa hoặc hỏng, nên không tin sẵn.

</details>

<details>
<summary><b>Câu 4:</b> Khi chương trình khởi động, JVM có nạp hết mọi lớp không?</summary>

Không. Lớp nào dùng tới mới nạp, nhờ vậy khởi động nhanh và đỡ tốn bộ nhớ.

</details>

### Khi nào khởi tạo

<details>
<summary><b>Câu 5:</b> Những hành động nào làm lớp được khởi tạo?</summary>

`new`, gọi phương thức `static`, đọc hoặc gán trường `static` không phải hằng số, khởi tạo lớp con, `Class.forName`.

</details>

<details>
<summary><b>Câu 6:</b> <code>Heavy[] a = new Heavy[3];</code> có chạy khối <code>static</code> của <code>Heavy</code> không?</summary>

Không. Mới tạo ba ô `null`, chưa cần tới lớp thật.

</details>

<details>
<summary><b>Câu 7:</b> Đọc hằng số <code>static final int</code> có khởi tạo lớp không?</summary>

Không. Giá trị đã được chép vào nơi dùng từ lúc biên dịch.

</details>

<details>
<summary><b>Câu 8:</b> Khởi tạo lớp con thì lớp cha có được khởi tạo không?</summary>

Có, và chạy trước. Interface thì không, trừ khi nó có phương thức `default`.

</details>

<details>
<summary><b>Câu 9:</b> Mười luồng cùng dùng một lớp lần đầu thì khối <code>static</code> chạy mấy lần?</summary>

Một. JVM khóa lại, các luồng khác chờ tới khi xong.

</details>

<details>
<summary><b>Câu 10:</b> Cách viết Singleton bằng lớp <code>Holder</code> dựa vào điều gì?</summary>

Dựa vào việc lớp lồng chỉ được khởi tạo khi dùng tới, đúng một lần, an toàn với nhiều luồng.

</details>

### Class loader

<details>
<summary><b>Câu 11:</b> Kể ba class loader có sẵn?</summary>

Bootstrap nạp phần lõi JDK, Platform nạp các module JDK còn lại, Application nạp code và thư viện của bạn.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao <code>String.class.getClassLoader()</code> trả về <code>null</code>?</summary>

`String` do Bootstrap nạp, loader này viết bằng C++ nên không có đối tượng Java đại diện.

</details>

<details>
<summary><b>Câu 13:</b> Parent delegation là gì?</summary>

Loader hỏi cha trước, cha không có mới tự tìm.

</details>

<details>
<summary><b>Câu 14:</b> Quy tắc đó bảo vệ khỏi chuyện gì?</summary>

Khỏi việc ai đó đưa lớp `java.lang.String` giả vào classpath để thay bản thật.

</details>

<details>
<summary><b>Câu 15:</b> Danh tính của một lớp trong JVM gồm những gì?</summary>

Tên đầy đủ và class loader đã nạp nó. Cùng tên mà khác loader là hai lớp khác nhau.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao có lỗi "class User cannot be cast to class User"?</summary>

Hai loader khác nhau cùng nạp `User`. Hay gặp với DevTools hoặc máy chủ chạy nhiều ứng dụng.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao Tomcat dùng loader riêng cho từng ứng dụng?</summary>

Để mỗi ứng dụng dùng phiên bản thư viện riêng mà không đụng nhau, và gỡ được một ứng dụng khi triển khai lại.

</details>

<details>
<summary><b>Câu 18:</b> DevTools khởi động lại nhanh nhờ đâu?</summary>

Chỉ bỏ và tạo lại loader chứa code của bạn, các thư viện ở loader khác vẫn giữ nguyên.

</details>

### Lỗi

<details>
<summary><b>Câu 19:</b> <code>ClassNotFoundException</code> xảy ra khi nào?</summary>

Khi có code tìm lớp theo tên bằng `Class.forName` hay tương tự mà không thấy trên classpath.

</details>

<details>
<summary><b>Câu 20:</b> <code>NoClassDefFoundError</code> xảy ra khi nào?</summary>

Lúc biên dịch có lớp, lúc chạy không tìm thấy, hoặc lớp đã khởi tạo thất bại trước đó.

</details>

<details>
<summary><b>Câu 21:</b> Cái nào là <code>Exception</code>, cái nào là <code>Error</code>?</summary>

`ClassNotFoundException` là checked exception. `NoClassDefFoundError` là `Error`, nên `catch (Exception e)` không bắt được.

</details>

<details>
<summary><b>Câu 22:</b> "Could not initialize class X" gợi ý điều gì?</summary>

Khối `static` của X đã ném lỗi ở lần dùng đầu. Tìm `ExceptionInInitializerError` trước đó trong log.

</details>

<details>
<summary><b>Câu 23:</b> <code>ExceptionInInitializerError</code> cho biết nguyên nhân thật ở đâu?</summary>

Ở `getCause()`, tức là phần `Caused by` trong stack trace.

</details>

<details>
<summary><b>Câu 24:</b> <code>NoSuchMethodError</code> thường do đâu?</summary>

Trên classpath là phiên bản thư viện khác với bản đã dùng khi biên dịch.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao thiếu một lớp mà chương trình vẫn chạy được một lúc?</summary>

Lớp chỉ được nạp khi chạy tới chỗ dùng nó. Chức năng ít dùng thì lỗi lộ ra rất muộn.

</details>

### Thực hành

<details>
<summary><b>Câu 26:</b> Làm sao biết một lớp được lấy từ JAR nào?</summary>

`X.class.getProtectionDomain().getCodeSource().getLocation()`, hoặc chạy với `-Xlog:class+load`.

</details>

<details>
<summary><b>Câu 27:</b> <code>Class.forName</code> khác <code>loader.loadClass</code> ở đâu?</summary>

`forName` nạp và khởi tạo. `loadClass` chỉ nạp, chưa chạy khối `static`.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao không nên gọi mạng hay đọc file trong khối <code>static</code>?</summary>

Lỗi thì lớp hỏng luôn tới khi khởi động lại, thông báo khó hiểu, và không thử lại được.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào một lớp bị gỡ khỏi bộ nhớ?</summary>

Khi class loader của nó không còn ai tham chiếu. Lớp do loader ứng dụng nạp thì sống tới cuối chương trình.

</details>

<details>
<summary><b>Câu 30:</b> <code>ServiceLoader</code> dùng để làm gì?</summary>

Tìm các lớp cài đặt được khai báo trong `META-INF/services`. JDBC tìm driver theo cách này.

</details>

---

| [« Bài 1: JVM là gì](./01-overview.md) | [Về đầu trang](#bài-2-nạp-lớp-class-loading) | [Bài 3: Các vùng nhớ »](./03-memory-areas.md) |
| :--- | :---: | ---: |
