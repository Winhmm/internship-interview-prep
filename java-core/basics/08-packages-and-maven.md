# Bài 8: Package, JAR và Maven (Packages & Maven)

> **Java Core · Nhập môn · Bài 8/9**
>
> Chương trình đầu tiên của bạn có một file. Dự án đi làm có vài trăm file, cộng vài chục thư viện người khác viết. Bài này trả lời ba câu hỏi mà người mới nào cũng lúng túng: file để ở đâu cho đúng (**package**), làm sao gói cả chương trình thành một file để đem đi chạy (**JAR**), và làm sao để không phải tự tải từng thư viện (**Maven**).

**Sau bài này bạn sẽ nắm được:**

- [x] Chia code vào package, đặt tên đúng quy ước, dùng `import`
- [x] Hiểu classpath, và đọc được lỗi `ClassNotFoundException`
- [x] Đóng gói chương trình thành file `.jar` và chạy nó
- [x] Đọc hiểu file `pom.xml`, thêm thư viện, chọn đúng `scope`
- [x] Thuộc các lệnh Maven dùng hằng ngày và biết xử lý xung đột phiên bản

**Bản đồ bài học:**

```mermaid
mindmap
  root((Tổ chức dự án))
    Package
      Thư mục có tên
      import
      Quyền truy cập
    Classpath
      Nơi JVM tìm lớp
      ClassNotFoundException
    JAR
      File nén các class
      Manifest
      Main-Class
    Maven
      pom.xml
      Tọa độ thư viện
      scope
      Vòng đời build
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **thư viện sách**. Package là kệ, classpath là danh sách các kệ thủ thư được phép tìm, JAR là thùng sách đóng gói gửi đi, Maven là người đi mượn sách từ thư viện trung tâm giúp bạn.
> 2. Làm phần 2 và 3 bằng **dòng lệnh**, đừng dùng IDE. Tự tay gõ `javac`, `jar`, `java -cp` một lần thì mọi lỗi classpath sau này đều hiểu được.
> 3. Phần Maven thì mở một project có sẵn (ví dụ project Spring Boot) ra đọc `pom.xml` song song với bài.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Nhập môn Java](./01-java-basics.md) và [Lớp và đối tượng](../oop/01-class-and-object.md).
>
> **Cách chạy thử code:** các lệnh ở mục 1, 2, 3 và 6 đã chạy thật bằng JDK 21 trên Linux. Trên Windows, dùng Git Bash thì gõ y hệt, riêng dấu ngăn trong `-cp` là `;` thay cho `:`.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Package](#1-package)
2. [Classpath: JVM tìm lớp ở đâu?](#2-classpath-jvm-tìm-lớp-ở-đâu)
3. [JAR: gói cả chương trình thành một file](#3-jar-gói-cả-chương-trình-thành-một-file)
4. [Maven](#4-maven)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Ví dụ tổng hợp: dùng thư viện bằng tay](#6-ví-dụ-tổng-hợp-dùng-thư-viện-bằng-tay)
7. [Lỗi thường gặp](#7-lỗi-thường-gặp)
8. [Tóm tắt nhanh](#8-tóm-tắt-nhanh)
9. [Bài tập thực hành](#9-bài-tập-thực-hành)
10. [Câu hỏi ôn tập](#10-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Phòng của Tí có ba trăm cuốn sách chất đống giữa nhà. Cần cuốn nào thì bới cả đống. Có hai cuốn cùng tên "Toán", một của lớp 5, một của lớp 6, lần nào cũng lấy nhầm.

Tí đóng **kệ có dán nhãn**: "Lớp 5", "Lớp 6", "Truyện". Từ đó nói "cuốn Toán ở kệ Lớp 5" là không ai nhầm.

Bạn ở xa muốn đọc. Tí xếp sách vào **một cái thùng**, dán tờ giấy bên ngoài ghi "bắt đầu đọc từ cuốn này", rồi gửi đi.

Rồi Tí cần thêm sách tham khảo. Ban đầu Tí tự chạy khắp nơi mượn. Mượn cuốn A thì trang cuối ghi "đọc kèm cuốn B", mượn B thì lại cần C. Mệt quá, Tí nhờ **thư viện thành phố**: chỉ cần viết một tờ phiếu "tôi cần cuốn A, bản in lần 3", thư viện tự gửi A, kèm luôn B và C.

- Kệ có nhãn là **package**.
- Thùng sách là **JAR**, tờ giấy bên ngoài là **manifest**.
- Tờ phiếu là **`pom.xml`**, thư viện thành phố là **Maven Central**.
- B và C đi kèm là **phụ thuộc bắc cầu** (transitive dependency).

![Đống sách xếp lên kệ có nhãn, đóng thùng gửi đi, và tờ phiếu mượn sách gửi thư viện trung tâm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/08-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Package** | Thư mục có tên, chứa các lớp liên quan | Kệ sách có nhãn |
| **`import`** | Cho phép gọi lớp bằng tên ngắn | Nói "cuốn Toán" thay vì "cuốn Toán kệ Lớp 5" |
| **Classpath** | Danh sách nơi JVM tìm file `.class` | Danh sách kệ thủ thư được tìm |
| **JAR** | File nén chứa các file `.class` | Thùng sách |
| **Manifest** | File mô tả nằm trong JAR | Tờ giấy dán ngoài thùng |
| **Thư viện (library)** | Code người khác viết sẵn cho mình dùng | Sách mượn |
| **Dependency** | Thư viện mà dự án cần | Cuốn ghi trên phiếu |
| **Repository** | Kho chứa thư viện | Thư viện thành phố |
| **Build** | Biên dịch, kiểm thử, đóng gói | Dọn, kiểm tra, đóng thùng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 4.1, 4.2, 4.4 | Đặt code đúng chỗ, thêm được thư viện |
| **Lần hai** | 2, 3, 4.3 | Hiểu classpath, đóng gói và chạy JAR |
| **Khi ôn phỏng vấn** | 4.5, 5 | Xử lý xung đột phiên bản, trả lời câu hỏi về module |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#9-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Package

### 1.1. Vì sao cần?

Ba lý do: **tìm cho dễ**, **tránh trùng tên** (hai lớp `Order` ở hai package khác nhau không đụng nhau), và **kiểm soát quyền truy cập** (không ghi gì trước tên lớp thì chỉ trong package dùng được, xem [access modifiers](../oop/02-encapsulation.md#3-access-modifiers)).

### 1.2. Luật và quy ước

Dòng đầu tiên của file cho biết nó thuộc package nào, và **đường dẫn thư mục phải khớp**:

```text
src/
  com/winhmm/shop/
    Main.java                 package com.winhmm.shop;
    model/
      Order.java              package com.winhmm.shop.model;
    service/
      OrderService.java       package com.winhmm.shop.service;
```

- Toàn chữ thường, không dấu, không gạch dưới.
- Bắt đầu bằng **tên miền viết ngược**: `com.winhmm`, `vn.edu.hcmue`. Tên miền là duy nhất trên thế giới nên không trùng ai.
- `com.winhmm.shop` và `com.winhmm.shop.model` là **hai package riêng biệt**. Với Java không có "package con", tên giống nhau chỉ để người đọc dễ nhìn.

![Cây thư mục khớp với tên package từng tầng một](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/08-package.png)

### 1.3. import

```java
import java.util.List;                       // một lớp
import java.util.Map;
import static java.lang.Math.max;            // một phương thức static

public class Main {
    public static void main(String[] args) {
        List<Integer> a = List.of(3, 9);
        Map<String, Integer> m = Map.of("tea", 5);
        java.util.Date old = new java.util.Date(0);      // viết tên đầy đủ, không cần import
        System.out.println(max(a.get(0), a.get(1)) + " " + m + " " + old.getTime());
    }
}
```

**Kết quả:**

```text
9 {tea=5} 0
```

- `import` **không** chép code vào, không làm chương trình to lên hay chậm đi. Nó chỉ cho trình biên dịch biết `List` là `java.util.List`.
- `java.lang` (`String`, `System`, `Math`) được import sẵn. Lớp trong cùng package cũng khỏi import.
- Hai lớp trùng tên (`java.util.Date` và `java.sql.Date`) thì import một cái, cái kia viết tên đầy đủ.
- `import java.util.*;` chạy được nhưng nên tránh: người đọc không biết lớp nào từ đâu ra.

---

## 2. Classpath: JVM tìm lớp ở đâu?

Tự tay làm một dự án hai file, không dùng IDE:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("placeholder");
    }
}
```

```console
$ cat src/shop/Main.java
package shop;

import shop.model.Order;

public class Main {
    public static void main(String[] args) {
        System.out.println(new Order("tea", 30000));
    }
}
$ javac -d out $(find src -name '*.java')
$ find out -name '*.class' | sort
out/shop/Main.class
out/shop/model/Order.class
$ java -cp out shop.Main
Order[item=tea, total=30000]
$ java shop.Main 2>&1 | head -3
Error: Could not find or load main class shop.Main
Caused by: java.lang.ClassNotFoundException: shop.Main
```

- `javac -d out` biên dịch và đặt file `.class` vào `out/`, giữ nguyên cây thư mục theo package.
- `java -cp out shop.Main` nghĩa là: tìm lớp trong thư mục `out`, chạy lớp có **tên đầy đủ** `shop.Main`.
- Lệnh cuối quên `-cp`, JVM tìm ở thư mục hiện tại, không thấy.

Bây giờ thì hai lỗi nổi tiếng rất dễ hiểu:

| Lỗi | Nghĩa | Thường do |
| :--- | :--- | :--- |
| `ClassNotFoundException` | Đi tìm lớp theo tên, không thấy trên classpath | Thiếu thư viện, gõ sai tên |
| `NoClassDefFoundError` | Lúc biên dịch có, lúc chạy không có (hoặc nạp thất bại) | Đóng gói thiếu, khối `static` ném lỗi |
| `NoSuchMethodError` | Có lớp, nhưng là **phiên bản khác** | Xung đột phiên bản thư viện, xem mục 4.5 |

---

## 3. JAR: gói cả chương trình thành một file

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello from a jar, " + (args.length > 0 ? args[0] : "stranger"));
    }
}
```

```console
$ jar --create --file hello.jar --main-class Main Main.class
$ jar --list --file hello.jar
META-INF/
META-INF/MANIFEST.MF
Main.class
$ java -jar hello.jar An
Hello from a jar, An
$ unzip -p hello.jar META-INF/MANIFEST.MF | grep Main
Main-Class: Main
```

JAR thật ra là một file **ZIP** đổi đuôi. Bên trong có các file `.class` và một file `MANIFEST.MF`, trong đó dòng `Main-Class` cho biết chạy từ đâu.

Ba loại JAR hay gặp:

| Loại | Chứa gì | Chạy bằng |
| :--- | :--- | :--- |
| JAR thư viện | Chỉ code của thư viện, không có `Main-Class` | Không chạy, đưa vào classpath |
| JAR chạy được | Code của bạn. Thư viện phải nằm bên ngoài | `java -jar`, cần kèm thư viện |
| **Fat JAR** | Code của bạn **và** mọi thư viện | `java -jar`, một file là đủ |

Spring Boot tạo ra fat JAR: chép một file lên máy chủ là chạy. Xem [bài Triển khai](../../spring-boot/basics/14-monitoring-and-deployment.md).

---

## 4. Maven

### 4.1. Maven làm gì?

Dự án có 30 thư viện mà tự lo thì phải: tìm từng file, tải đúng phiên bản, tải luôn thư viện của thư viện, đưa hết vào classpath, rồi mọi người trong nhóm lặp lại y hệt. Maven làm hết, từ **một file** `pom.xml`:

![pom.xml khai báo một thư viện, Maven tải nó và mọi thứ nó cần từ Maven Central về máy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/08-maven.png)

Nó còn áp một **cấu trúc thư mục chung**. Mở dự án Maven nào cũng thấy y như nhau:

```text
my-app/
  pom.xml                      khai báo dự án
  src/main/java/               code chính
  src/main/resources/          file cấu hình, ảnh, SQL
  src/test/java/               code kiểm thử
  target/                      kết quả build, đừng đưa lên Git
```

Đối thủ của Maven là **Gradle**: cấu hình bằng code Kotlin hoặc Groovy, build nhanh hơn với dự án lớn, là mặc định của Android. Khái niệm giống nhau, học một cái là hiểu cái kia.

### 4.2. Đọc pom.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.winhmm</groupId>              <!-- của ai: tên miền viết ngược -->
    <artifactId>my-app</artifactId>            <!-- tên dự án -->
    <version>1.0.0-SNAPSHOT</version>          <!-- SNAPSHOT: đang phát triển, còn thay đổi -->

    <properties>
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
            <version>3.14.0</version>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.2</version>
            <scope>test</scope>                <!-- chỉ dùng khi kiểm thử -->
        </dependency>
    </dependencies>
</project>
```

Ba thứ `groupId`, `artifactId`, `version` gộp lại là **tọa độ**, xác định đúng một thư viện trên đời, như địa chỉ nhà gồm thành phố, đường, số nhà. Tìm tọa độ ở trang `central.sonatype.com`, rồi chép vào.

Thêm vào `pom.xml` xong thì **bấm nút tải lại** (Reload) trong IntelliJ. Quên bước này là lý do số một của câu "em thêm rồi mà nó vẫn báo đỏ".

### 4.3. scope: dùng lúc nào?

| `scope` | Lúc biên dịch | Lúc test | Có trong gói chạy thật | Ví dụ |
| :--- | :---: | :---: | :---: | :--- |
| `compile` (mặc định) | Có | Có | Có | Spring, Jackson |
| `test` | Không | Có | Không | JUnit, Mockito |
| `runtime` | Không | Có | Có | Driver MySQL |
| `provided` | Có | Có | Không | Lombok, Servlet API |

Vì sao driver MySQL là `runtime`? Vì code của bạn chỉ gọi `java.sql.Connection`, không gọi thẳng lớp nào của driver. Để `runtime` thì lỡ tay `import com.mysql...` sẽ bị chặn ngay. Xem [JDBC](../jdbc/01-connecting-and-querying.md).

### 4.4. Lệnh dùng hằng ngày

Maven chạy theo **vòng đời**: gọi bước sau thì mọi bước trước tự chạy.

![Vòng đời Maven: validate, compile, test, package, verify, install, deploy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/08-lifecycle.png)

| Lệnh | Làm gì |
| :--- | :--- |
| `mvn compile` | Biên dịch code chính |
| `mvn test` | Biên dịch rồi chạy kiểm thử |
| `mvn package` | Tất cả những bước trên, rồi đóng gói vào `target/*.jar` |
| `mvn install` | Như trên, rồi chép JAR vào kho trên máy để dự án khác của bạn dùng |
| **`mvn clean package`** | Xóa `target/` cũ rồi đóng gói lại từ đầu |
| `mvn clean package -DskipTests` | Như trên, bỏ qua kiểm thử |
| `mvn dependency:tree` | In cây thư viện |

Nhiều dự án có sẵn file **`mvnw`** (Maven Wrapper). Gõ `./mvnw test` thay cho `mvn test`: nó tự tải đúng phiên bản Maven của dự án, máy bạn khỏi cài gì.

Thư viện tải về nằm ở thư mục **`.m2/repository`** trong thư mục người dùng, dùng chung cho mọi dự án. File tải dở bị hỏng thì vào đó xóa đúng thư mục của thư viện ấy rồi chạy lại.

### 4.5. Xung đột phiên bản

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Bạn dùng thư viện A và B. A cần `jackson 2.15`, B cần `jackson 2.17`. Trên classpath chỉ nên có **một** bản. Maven chọn bản **gần gốc nhất** trong cây (khai báo trực tiếp luôn thắng), cùng khoảng cách thì ai viết trước thắng. Chọn trúng bản cũ thì lúc chạy có thể nổ `NoSuchMethodError`.

Ba bước xử lý:

1. `mvn dependency:tree` xem ai kéo bản nào về.
2. Khai báo thẳng phiên bản mong muốn trong `pom.xml` của mình (hoặc trong `dependencyManagement`).
3. Hoặc loại bản không muốn bằng `<exclusions>`.

Với Spring Boot, phần lớn chuyện này đã có người lo: `spring-boot-starter-parent` chốt sẵn phiên bản của hàng trăm thư viện chạy tốt với nhau. Vì vậy trong dự án Spring Boot, **đừng ghi `<version>`** cho những thư viện nó đã quản lý.

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. SNAPSHOT là gì?

`1.0.0-SNAPSHOT` là bản đang làm dở, Maven có thể tải lại để lấy bản mới hơn cùng tên. Bản không có chữ đó là **bản phát hành**, đã ra thì không đổi nữa.

### 5.2. Đọc số phiên bản thế nào?

`3.14.2` là **major.minor.patch**: số đầu tăng khi có thay đổi phá vỡ code cũ, số giữa khi thêm tính năng, số cuối khi sửa lỗi. Nâng số cuối thì yên tâm, nâng số đầu thì phải đọc hướng dẫn chuyển đổi.

### 5.3. Module (JPMS) là gì?

Từ Java 9, có thể đặt file `module-info.java` để khai báo dự án **cần** module nào và **cho ra ngoài** package nào. Chính JDK được chia thành module như vậy. Ứng dụng Spring Boot thông thường hầu như không viết file này. Biết khái niệm là đủ, xem thêm ở [Encapsulation mục 9](../oop/02-encapsulation.md#9-đóng-gói-ở-mức-package-và-module).

### 5.4. Package mặc định

File không có dòng `package` thì thuộc **package không tên**. Lớp ở package khác **không import được** nó. Vì vậy chỉ dùng cho bài tập một file, như các ví dụ trong bộ tài liệu này.

### 5.5. Chia package theo tầng hay theo tính năng?

Theo tầng: `controller`, `service`, `repository`. Theo tính năng: `order`, `product`, `user`, mỗi cái chứa đủ các tầng. Dự án nhỏ theo tầng cho dễ nhìn. Dự án lớn theo tính năng thì sửa một chức năng chỉ ở một chỗ.

---

## 6. Ví dụ tổng hợp: dùng thư viện bằng tay

Để hiểu Maven làm thay bạn việc gì, hãy tự làm một lần: một thư viện nhỏ đóng thành JAR, và một chương trình dùng nó.

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("placeholder");
    }
}
```

```console
$ javac -d lib-out lib-src/text/Texts.java
$ jar --create --file texts-1.0.jar -C lib-out .
$ javac -cp texts-1.0.jar -d app-out app-src/shop/Main.java
$ java -cp app-out:texts-1.0.jar shop.Main
Milk tea
$ java -cp app-out shop.Main 2>&1 | head -2
Exception in thread "main" java.lang.NoClassDefFoundError: text/Texts
	at shop.Main.main(Main.java:7)
```

Lệnh cuối quên thư viện lúc chạy: `NoClassDefFoundError`, dù lúc biên dịch mọi thứ đều ổn. Khi bạn bấm Run trong IntelliJ, nó gõ hộ bạn đúng những lệnh này, với một `-cp` dài vài chục JAR lấy từ `pom.xml`.

---

## 7. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Dòng `package` không khớp thư mục | Biên dịch hoặc chạy không tìm thấy lớp |
| 2 | Chạy `java shop/Main.class` | Phải là tên lớp đầy đủ: `java shop.Main` |
| 3 | Thêm thư viện vào `pom.xml` mà quên Reload | IDE vẫn báo đỏ |
| 4 | Đưa thư mục `target/` lên Git | Rác. Thêm vào `.gitignore` |
| 5 | Driver database để scope `test` | Chạy thật thì không tìm thấy driver |
| 6 | Ghi `<version>` cho thư viện Spring Boot đã quản lý | Dễ gây `NoSuchMethodError` |
| 7 | `import java.awt.List` thay vì `java.util.List` | IDE gợi ý nhầm, lỗi khó hiểu. Nhìn kỹ dòng import |
| 8 | Bỏ JAR vào project bằng tay rồi gửi bạn | Máy bạn kia không có. Khai báo trong `pom.xml` |
| 9 | Phiên bản JDK trong `pom.xml` cao hơn JDK đang cài | `release version ... not supported` |

---

## 8. Tóm tắt nhanh

> [!NOTE]
> - **Package**: thư mục có tên, dòng `package` phải khớp đường dẫn, tên là tên miền viết ngược.
> - **`import`** chỉ để viết tên ngắn, không ảnh hưởng tốc độ.
> - **Classpath**: danh sách nơi tìm lớp. Thiếu thì `ClassNotFoundException` hoặc `NoClassDefFoundError`.
> - **JAR** là file ZIP có `MANIFEST.MF`. Fat JAR chứa luôn thư viện.
> - **Maven**: khai báo trong `pom.xml` bằng ba tọa độ, nó tải cả thư viện bắc cầu.
> - `scope`: `compile`, `test`, `runtime`, `provided`.
> - Lệnh hay dùng nhất: `mvn clean package`, `mvn test`, `mvn dependency:tree`.

---

## 9. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 9.1. Dễ: Sửa cấu trúc

Tìm **ba** chỗ sai:

```text
src/main/java/Com/Winhmm/Shop_App/OrderService.java
    package com.winhmm.shop;
    import java.util.*;
target/                     (đã commit lên Git)
```

<details>
<summary><b>Gợi ý</b></summary>

So tên thư mục với dòng `package`, và nhớ lại quy ước đặt tên.

</details>

<details>
<summary><b>Lời giải</b></summary>

1. Thư mục không khớp dòng `package`. Phải là `src/main/java/com/winhmm/shop/OrderService.java`.
2. Tên package không được có chữ hoa và gạch dưới.
3. `target/` không đưa lên Git. Thêm dòng `target/` vào `.gitignore`.

`import java.util.*` không sai, chỉ nên viết rõ từng lớp.

</details>

### 9.2. Vừa: Chọn scope

Chọn scope cho: driver PostgreSQL, JUnit, Lombok, `spring-boot-starter-web`, Testcontainers, thư viện tạo PDF dùng trong hóa đơn.

<details>
<summary><b>Gợi ý</b></summary>

Hỏi ba câu: code chính có gọi thẳng lớp của nó không? Lúc chạy thật có cần không? Hay chỉ kiểm thử mới dùng?

</details>

<details>
<summary><b>Lời giải</b></summary>

| Thư viện | scope |
| :--- | :--- |
| Driver PostgreSQL | `runtime` |
| JUnit, Testcontainers | `test` |
| Lombok | `provided` (dự án Spring Boot thường ghi `<optional>true</optional>`) |
| `spring-boot-starter-web`, thư viện PDF | `compile`, tức là không cần ghi |

</details>

### 9.3. Khó: Đọc cây phụ thuộc

`mvn dependency:tree` in ra như dưới. Chương trình lỗi `NoSuchMethodError` ở một phương thức chỉ có từ `common-text 2.0`. Vì sao, và sửa thế nào?

```text
com.winhmm:my-app:jar:1.0.0
+- org.acme:report:jar:3.0:compile
|  \- org.acme:common-text:jar:1.4:compile
\- org.acme:mailer:jar:5.1:compile
   \- (org.acme:common-text:jar:2.0:compile - omitted for conflict with 1.4)
```

<details>
<summary><b>Gợi ý</b></summary>

Hai bản cách gốc bằng nhau. Maven chọn theo luật nào?

</details>

<details>
<summary><b>Lời giải</b></summary>

Hai bản `common-text` đều cách gốc hai bước, nên bản của `report` thắng vì được khai báo **trước**: 1.4. `mailer` gọi phương thức chỉ có ở 2.0 nên lỗi lúc chạy.

Sửa: khai báo thẳng `common-text` bản 2.0 trong `pom.xml` của mình. Khai báo trực tiếp chỉ cách gốc một bước nên luôn thắng. Sau đó phải **chạy thử phần báo cáo**, vì `report` được viết cho 1.4, có thể không hợp với 2.0.

</details>

---

## 10. Câu hỏi ôn tập

### Package và import

<details>
<summary><b>Câu 1:</b> Package dùng để làm gì?</summary>

Gom các lớp liên quan, tránh trùng tên, và giới hạn quyền truy cập ở mức package.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao tên package thường bắt đầu bằng <code>com.</code> hoặc <code>vn.</code>?</summary>

Đó là tên miền viết ngược. Tên miền là duy nhất nên package của hai công ty không bao giờ trùng nhau.

</details>

<details>
<summary><b>Câu 3:</b> Dòng <code>package com.winhmm.shop;</code> đòi hỏi file nằm ở đâu?</summary>

Trong thư mục `com/winhmm/shop` tính từ gốc mã nguồn. Không khớp thì khi chạy sẽ không tìm thấy lớp.

</details>

<details>
<summary><b>Câu 4:</b> <code>com.winhmm.shop.model</code> có phải là package con của <code>com.winhmm.shop</code> không?</summary>

Với Java thì không, chúng là hai package độc lập. Thành viên mức package của bên này, bên kia không thấy.

</details>

<details>
<summary><b>Câu 5:</b> <code>import</code> có làm chương trình chậm đi không?</summary>

Không. Nó chỉ giúp trình biên dịch hiểu tên ngắn, file `.class` luôn ghi tên đầy đủ.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao dùng <code>String</code> không cần import?</summary>

Nó nằm trong `java.lang`, package được import sẵn. Lớp trong cùng package cũng không cần.

</details>

<details>
<summary><b>Câu 7:</b> Cần cả <code>java.util.Date</code> và <code>java.sql.Date</code> trong một file thì sao?</summary>

Import một cái, cái kia viết tên đầy đủ mỗi lần dùng.

</details>

<details>
<summary><b>Câu 8:</b> File không có dòng <code>package</code> thì có vấn đề gì?</summary>

Nó thuộc package không tên, lớp ở package khác không import được. Chỉ hợp với bài tập nhỏ.

</details>

### Classpath

<details>
<summary><b>Câu 9:</b> Classpath là gì?</summary>

Danh sách thư mục và file JAR mà JVM tìm lớp trong đó, đặt bằng `-cp`.

</details>

<details>
<summary><b>Câu 10:</b> <code>ClassNotFoundException</code> và <code>NoClassDefFoundError</code> khác nhau thế nào?</summary>

Cái đầu là đi tìm lớp theo tên mà không thấy. Cái sau là lúc biên dịch có, lúc chạy thì thiếu hoặc nạp thất bại.

</details>

<details>
<summary><b>Câu 11:</b> <code>NoSuchMethodError</code> thường do đâu?</summary>

Trên classpath có lớp đó nhưng ở phiên bản khác với bản đã dùng để biên dịch. Xem lại cây phụ thuộc.

</details>

<details>
<summary><b>Câu 12:</b> Chạy lớp <code>Main</code> trong package <code>shop</code> bằng lệnh gì?</summary>

`java -cp out shop.Main`. Dùng tên lớp đầy đủ, không phải đường dẫn file.

</details>

### JAR

<details>
<summary><b>Câu 13:</b> JAR là gì?</summary>

File ZIP chứa các file `.class`, tài nguyên và `MANIFEST.MF`.

</details>

<details>
<summary><b>Câu 14:</b> <code>Main-Class</code> trong manifest để làm gì?</summary>

Cho `java -jar` biết chạy phương thức `main` của lớp nào.

</details>

<details>
<summary><b>Câu 15:</b> Fat JAR là gì, ai hay dùng?</summary>

JAR chứa cả code và mọi thư viện, một file là chạy được. Spring Boot đóng gói theo cách này.

</details>

<details>
<summary><b>Câu 16:</b> JAR thư viện có chạy được bằng <code>java -jar</code> không?</summary>

Không, vì không có `Main-Class`. Nó được đưa vào classpath để chương trình khác dùng.

</details>

### Maven

<details>
<summary><b>Câu 17:</b> Maven giải quyết việc gì?</summary>

Tải thư viện kèm các thư viện bắc cầu, thống nhất cấu trúc thư mục, và tự động biên dịch, kiểm thử, đóng gói.

</details>

<details>
<summary><b>Câu 18:</b> Tọa độ của một thư viện gồm gì?</summary>

`groupId`, `artifactId`, `version`. Ba cái này xác định đúng một file trên kho.

</details>

<details>
<summary><b>Câu 19:</b> Phụ thuộc bắc cầu là gì?</summary>

Thư viện mà thư viện của bạn cần. Bạn khai báo A, Maven tự tải luôn B mà A dùng.

</details>

<details>
<summary><b>Câu 20:</b> Thư viện tải về nằm ở đâu trên máy?</summary>

Trong `.m2/repository` ở thư mục người dùng, dùng chung cho mọi dự án.

</details>

<details>
<summary><b>Câu 21:</b> Scope <code>test</code> nghĩa là gì?</summary>

Chỉ dùng khi biên dịch và chạy kiểm thử, không có trong gói chạy thật. Ví dụ JUnit.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao driver MySQL để scope <code>runtime</code>?</summary>

Code chỉ gọi giao diện JDBC, không gọi thẳng lớp của driver. Lúc chạy mới cần tới nó.

</details>

<details>
<summary><b>Câu 23:</b> <code>mvn package</code> có chạy kiểm thử không?</summary>

Có. Gọi một bước thì mọi bước trước nó trong vòng đời đều chạy, gồm `compile` và `test`.

</details>

<details>
<summary><b>Câu 24:</b> <code>mvn install</code> khác <code>mvn package</code> ở đâu?</summary>

Nó chép thêm JAR vào `.m2` để dự án khác trên cùng máy dùng được.

</details>

<details>
<summary><b>Câu 25:</b> <code>mvn clean</code> làm gì, khi nào cần?</summary>

Xóa thư mục `target/`. Dùng khi nghi kết quả build cũ còn sót, ví dụ vừa đổi tên hoặc xóa lớp.

</details>

<details>
<summary><b>Câu 26:</b> <code>mvnw</code> là gì?</summary>

Maven Wrapper, tự tải đúng phiên bản Maven của dự án. Người mới vào nhóm không cần cài Maven.

</details>

<details>
<summary><b>Câu 27:</b> Hai thư viện cần hai phiên bản khác nhau của cùng một thư viện thì Maven chọn bản nào?</summary>

Bản gần gốc nhất trong cây. Bằng nhau thì bản khai báo trước. Khai báo trực tiếp luôn thắng.

</details>

<details>
<summary><b>Câu 28:</b> Tìm ai kéo một thư viện vào dự án bằng lệnh gì?</summary>

`mvn dependency:tree`. Nó in cả cây, kèm bản nào bị bỏ vì xung đột.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao trong dự án Spring Boot thường không ghi <code>&lt;version&gt;</code>?</summary>

`spring-boot-starter-parent` đã chốt sẵn các phiên bản chạy tốt với nhau. Tự ghi đè dễ gây lệch.

</details>

<details>
<summary><b>Câu 30:</b> <code>SNAPSHOT</code> trong số phiên bản nghĩa là gì?</summary>

Bản đang phát triển, nội dung còn thay đổi. Bản phát hành thì không có chữ này và không đổi nữa.

</details>

---

| [« Bài 7: static và final](./07-static-and-final.md) | [Về đầu trang](#bài-8-package-jar-và-maven-packages--maven) | [Bài 9: Các phiên bản Java »](./09-java-versions.md) |
| :--- | :---: | ---: |
