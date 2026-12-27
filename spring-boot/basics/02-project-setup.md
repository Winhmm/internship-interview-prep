# Bài 2: Cài đặt và tạo project (Project Setup)

> **Spring Boot · Căn bản · Bài 2/20**
>
> Bài này dắt bạn đi từ một cái máy trống tới lúc mở trình duyệt thấy dữ liệu do chính chương trình của mình trả về. Từng cú bấm đều được ghi ra. Nhưng không chỉ bấm: bạn sẽ hiểu **từng file** trong project để làm gì, **từng dòng** trong `pom.xml` nghĩa là gì, và **chuyện gì xảy ra** trong khoảng hai giây từ lúc bấm nút chạy tới lúc hiện chữ `Started`.

**Sau bài này bạn sẽ nắm được:**

- [x] Cài JDK và IntelliJ, tạo project `shop` bằng Spring Initializr
- [x] Hiểu Maven: nó lấy thư viện ở đâu, starter là gì, vì sao không phải ghi phiên bản
- [x] Đọc được từng dòng log khởi động
- [x] Kể được những việc `SpringApplication.run` làm phía sau
- [x] Viết địa chỉ web đầu tiên, lưu bằng Git, đóng gói thành một file chạy được

**Bản đồ bài học:**

```mermaid
mindmap
  root((Tạo project))
    Cài đặt
      JDK 21
      IntelliJ
    Initializr
      Chọn từng ô
    Maven
      Toạ độ thư viện
      Starter
      Parent
    Chạy
      Đọc log
      Bảy việc phía sau
    Endpoint đầu tiên
      Controller
      JSON
    Giữ gìn
      Git
      File jar
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở máy lên và làm theo từng bước. Bài này đọc suông thì không được gì.
> 2. Khi dạy, dành hẳn một buổi cho phần cài đặt. Mỗi máy một lỗi khác nhau, mục 10 liệt kê những lỗi hay gặp nhất.
> 3. Mục 5 (Maven) và mục 7 (chuyện gì xảy ra khi chạy) là hai mục dễ bị bỏ qua nhất, mà lại giúp gỡ lỗi nhiều nhất về sau.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1](./01-overview.md). Đã đọc [package và Maven](../../java-core/basics/08-packages-and-maven.md) thì mục 5 sẽ rất nhẹ, chưa đọc cũng không sao.
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8. Đường dẫn, giờ giấc và số mili giây trên máy bạn sẽ khác.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Cài đồ nghề](#1-cài-đồ-nghề)
2. [Tạo project bằng Spring Initializr](#2-tạo-project-bằng-spring-initializr)
3. [Mở bằng IntelliJ](#3-mở-bằng-intellij)
4. [Dạo một vòng trong project](#4-dạo-một-vòng-trong-project)
5. [Maven và pom.xml](#5-maven-và-pomxml)
6. [Chạy lần đầu và đọc log](#6-chạy-lần-đầu-và-đọc-log)
7. [Chuyện gì xảy ra trong hai giây đó?](#7-chuyện-gì-xảy-ra-trong-hai-giây-đó)
8. [Địa chỉ web đầu tiên](#8-địa-chỉ-web-đầu-tiên)
9. [Lưu lại và đóng gói](#9-lưu-lại-và-đóng-gói)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An thuê được mặt bằng để mở cửa hàng. Có hai cách bắt đầu:

- **Tự lo từ con số không:** đi mua dây điện, ống nước, ổ khóa, bóng đèn. Mua về mới biết bóng đèn này không vừa cái đui kia.
- **Gọi một đội xây dựng quen việc:** nói "em mở cửa hàng, cần điện, nước, quầy tính tiền". Hôm sau họ giao một mặt bằng **đã có đủ**, mọi thứ vừa khít với nhau. An chỉ việc bày hàng.

**Spring Initializr** là nơi bạn nói với đội xây dựng mình cần gì. **Starter** là "gói điện", "gói nước", mỗi gói gồm nhiều món đã chọn sẵn cho khớp. **Maven** là người đi mua và chở đồ về.

![Bạn chọn gói web ở Initializr, Maven chở về hàng chục thư viện đã khớp phiên bản, đặt vào project shop](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **JDK** | Bộ công cụ để viết và chạy Java | Bộ đồ nghề |
| **IDE** | Phần mềm viết code, ở đây là IntelliJ | Bàn làm việc có sẵn dụng cụ |
| **Maven** | Công cụ tải thư viện, biên dịch, đóng gói | Người đi mua đồ và đóng hàng |
| **`pom.xml`** | File ghi project cần gì | Danh sách mua sắm |
| **Dependency** | Một thư viện mà project cần | Một món trong danh sách |
| **Starter** | Dependency kéo theo cả bộ | Gói điện trọn bộ |
| **Endpoint** | Một địa chỉ web mà ứng dụng chịu trả lời | Một món trong thực đơn |
| **JAR** | File đóng gói code Java | Thùng hàng đã niêm phong |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Chưa có gì |
| **Sau bài này** | Project `shop` chạy được, vào `/api/info` thấy thông tin cửa hàng, đã lưu vào Git |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 6, 8, 9 | Có project chạy được trên máy mình |
| **Lần hai** | 5, 7 | Hiểu Maven và quá trình khởi động |
| **Khi ôn phỏng vấn** | 10, 11, 12 | Tự gỡ được lỗi cài đặt, trả lời được câu hỏi về starter |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành).

---

## 1. Cài đồ nghề

### 1.1. JDK 21

Mở cửa sổ dòng lệnh. Trên Windows: bấm phím `Windows`, gõ `powershell`, Enter. Rồi gõ:

```bash
java -version
```

- Hiện số `21` (hoặc từ 17 trở lên): có rồi, qua mục sau.
- Báo *không nhận ra lệnh* hoặc hiện số nhỏ hơn 17: vào [adoptium.net](https://adoptium.net), chọn bản **21**, loại **JDK**, tải file `.msi` về cài. Trong lúc cài, bật tùy chọn **Set JAVA_HOME variable**. Cài xong phải **đóng và mở lại** cửa sổ dòng lệnh, vì cửa sổ cũ không biết có gì mới.

Gõ thêm một lệnh nữa:

```bash
javac -version
```

Có `java` mà không có `javac` nghĩa là bạn cài nhầm bản chỉ để **chạy** (JRE), không có công cụ **biên dịch**.

### 1.2. IntelliJ IDEA

Tải ở [jetbrains.com/idea](https://www.jetbrains.com/idea/). Các tính năng miễn phí là đủ cho cả khóa. Cài với lựa chọn mặc định.

### 1.3. Git

```bash
git --version
```

Chưa có thì tải ở [git-scm.com](https://git-scm.com), cài mặc định. MySQL và Postman để tới bài cần dùng rồi cài, giờ chưa cần.

> **Có cần cài Maven không?** Không. Mỗi project Spring Boot kèm sẵn file `mvnw` (Maven Wrapper), nó tự tải đúng phiên bản Maven.

---

## 2. Tạo project bằng Spring Initializr

Mở trình duyệt, vào **[start.spring.io](https://start.spring.io)**. Đây là trang chính thức của Spring, chỉ làm một việc: sinh ra project trống theo ý bạn. Chọn lần lượt:

| Ô | Chọn | Vì sao |
| :--- | :--- | :--- |
| **Project** | **Maven** | Trang này **mặc định là Gradle**, nhớ bấm đổi. Cả hai cùng một việc, Maven dễ đọc hơn cho người mới |
| **Language** | Java | |
| **Spring Boot** | Số lớn nhất **không có** chữ `SNAPSHOT`, `M1`, `RC1` | Có những chữ đó là bản đang làm dở |
| **Group** | `com.example` | Tên tổ chức, thường là tên miền viết ngược |
| **Artifact** | `shop` | Tên project. Ô **Name** tự điền theo |
| **Package name** | `com.example.shop` | Tự ghép từ hai ô trên. Đây là package gốc của mọi class |
| **Packaging** | Jar | Đóng gói thành một file tự chạy được |
| **Configuration** | Properties | Dạng của file cấu hình. Nếu không thấy ô này thì bỏ qua |
| **Java** | **21** | Mặc định là 17, nhớ đổi cho khớp JDK đã cài |

Bên phải, bấm **Add Dependencies**, tìm và chọn **hai** thứ:

- **Spring Web**: để làm web.
- **Spring Boot DevTools**: tự khởi động lại khi sửa code, đỡ phải bấm dừng rồi chạy.

Chưa thêm MySQL hay bảo mật vội. Mỗi bài cần gì sẽ thêm nấy, nhờ vậy bạn thấy rõ từng thư viện mang lại điều gì.

Bấm **Generate**. Trình duyệt tải về `shop.zip`. Giải nén vào một thư mục có đường dẫn **ngắn, không dấu, không khoảng trắng**, ví dụ `D:\projects\shop`.

> [!WARNING]
> Đừng để project trong `Desktop` nằm trên OneDrive, hay thư mục tên `Tài liệu của tôi`. Dấu tiếng Việt và việc đồng bộ file là nguồn của rất nhiều lỗi khó hiểu.

> **Muốn có chỗ để thử lung tung?** Làm lại đúng các bước này lần nữa với tên `demo`, package `com.example.demo`. Các bài đào sâu ở phần [Spring Core](../core/01-constructor-injection.md), [Dữ liệu](../data/01-entity-manager-and-persistence-context.md), [Web](../web/01-spring-mvc-and-thymeleaf.md) đều viết trên project `demo` như vậy, để cửa hàng của bạn luôn gọn gàng.

---

## 3. Mở bằng IntelliJ

1. **File**, chọn **Open**, tìm tới thư mục `shop`. Chọn đúng thư mục có file `pom.xml` **ngay bên trong**. (Giải nén hay bị lồng `shop\shop`, chọn cái trong cùng.)
2. IntelliJ hỏi có tin project này không: chọn **Trust Project**.
3. **Chờ.** Góc dưới bên phải có thanh tiến trình. Lần đầu Maven phải tải vài chục thư viện, mất từ một tới vài phút.
4. Kiểm tra JDK: **File**, **Project Structure**, mục **Project**, ô **SDK** phải là 21.

Code gạch đỏ khắp nơi? Gần như chắc chắn là **chưa tải xong**. Đã xong mà vẫn đỏ thì mở cửa sổ **Maven** ở cạnh phải, bấm nút tải lại (hai mũi tên tròn).

---

## 4. Dạo một vòng trong project

```text
shop/
├── src/
│   ├── main/
│   │   ├── java/com/example/shop/
│   │   │   └── ShopApplication.java    # nơi chương trình bắt đầu
│   │   └── resources/
│   │       └── application.properties  # file cấu hình
│   └── test/java/com/example/shop/
│       └── ShopApplicationTests.java   # code kiểm thử, học ở bài 19
├── .gitignore                          # những thứ Git không cần lưu
├── mvnw                                # Maven kèm theo, cho macOS và Linux
├── mvnw.cmd                            # Maven kèm theo, cho Windows
└── pom.xml                             # danh sách thư viện và cách đóng gói
```

(Trong `resources` còn có hai thư mục trống `static` và `templates`: chỗ để ảnh, HTML. Bài 18 sẽ dùng `static`.)

Ba chỗ bạn sẽ mở hằng ngày: `src/main/java` để viết code, `application.properties` để cấu hình, `pom.xml` để thêm thư viện.

**Vì sao thư mục lồng nhau dài như vậy?** Đó là quy ước của Maven: code thật ở `src/main`, code kiểm thử ở `src/test`, mọi project Java dùng Maven đều giống nhau. Nhờ vậy mở project của người khác ra là biết ngay cái gì ở đâu.

Mở `ShopApplication.java`:

```java
package com.example.shop;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ShopApplication {

    public static void main(String[] args) {
        SpringApplication.run(ShopApplication.class, args);
    }
}
```

Vẫn là hàm `main` quen thuộc của Java. Chỉ có hai điều mới: một cái nhãn `@SpringBootApplication`, và một dòng giao quyền cho Spring. Mục 7 sẽ mở hai thứ này ra xem.

---

## 5. Maven và `pom.xml`

### 5.1. Đọc từng phần

Mở `pom.xml`. File của bạn có thể có thêm vài thẻ trống như `<url/>`, `<licenses>`, `<developers>`, xóa đi cũng được. Phần còn lại:

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.1</version>
    <relativePath/>
</parent>
```

**Project cha.** Bên trong nó là một bảng dài ghi "thư viện này thì dùng phiên bản kia" cho hàng trăm thư viện, đã được đội Spring thử là chạy khớp với nhau.

```xml
<groupId>com.example</groupId>
<artifactId>shop</artifactId>
<version>0.0.1-SNAPSHOT</version>
```

**Toạ độ của chính project bạn.** Mọi thư viện Java trên đời đều có đúng ba thông tin này: ai làm (`groupId`), tên gì (`artifactId`), bản nào (`version`). Giống như địa chỉ nhà: thành phố, đường, số.

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <scope>runtime</scope>
        <optional>true</optional>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

**Danh sách mua sắm.** Để ý: không dòng nào ghi `<version>`. Phiên bản đã có trong bảng của project cha. Muốn nâng cấp cả bộ thì chỉ sửa **một** con số ở `parent`.

`scope` cho biết món đó dùng lúc nào:

| `scope` | Lúc viết code | Lúc chạy | Lúc kiểm thử |
| :--- | :---: | :---: | :---: |
| (không ghi) | Có | Có | Có |
| `runtime` | Không | Có | Có |
| `test` | Không | Không | Có |

(Trên trang Initializr, ô bạn chọn tên là "Spring Web", còn trong file thì là `spring-boot-starter-webmvc`. Bài viết cũ hay ghi `spring-boot-starter-web`: tên đó từ Spring Boot 4 đã bị đánh dấu là lỗi thời.)

### 5.2. Một dòng kéo theo cả bộ

Bạn chỉ xin **một** thứ là `starter-webmvc`. Nhưng bản thân nó lại cần những thứ khác, những thứ đó lại cần thứ khác nữa. Maven lần theo hết:

```text
spring-boot-starter-webmvc
├── spring-boot-starter              # phần lõi: container, tự cấu hình, ghi log
│   ├── spring-boot-autoconfigure
│   └── spring-core, spring-beans, spring-context
├── spring-boot-starter-jackson      # đổi object thành JSON
├── spring-boot-starter-tomcat       # máy chủ web
└── spring-webmvc                    # nhận request, tìm đúng phương thức
```

(Sơ đồ rút gọn. Muốn xem đầy đủ, mở cửa sổ **Maven** trong IntelliJ, xem mục **Dependencies**.)

Đó là ý nghĩa của **starter**: bản thân nó gần như không có dòng code nào, nó chỉ là **một danh sách** những thứ hay đi chung.

### 5.3. Thư viện nằm ở đâu?

Maven tải từ **Maven Central**, một kho công cộng trên mạng, về thư mục `.m2/repository` trong thư mục người dùng của bạn. Lần sau, project khác cần cùng phiên bản thì lấy luôn ở đó, không tải lại. Vì vậy lần đầu rất chậm mà các lần sau rất nhanh.

### 5.4. Vài lệnh cần biết

Chạy trong thư mục project (IntelliJ có sẵn cửa sổ **Terminal** ở dưới). Trên Windows dùng `.\mvnw`, trên macOS và Linux dùng `./mvnw`:

| Lệnh | Làm gì |
| :--- | :--- |
| `.\mvnw compile` | Biên dịch code vào thư mục `target/classes` |
| `.\mvnw test` | Biên dịch rồi chạy các bài kiểm thử |
| `.\mvnw package` | Làm hết các bước trên, rồi đóng thành file `.jar` |
| `.\mvnw clean` | Xóa thư mục `target` để làm lại từ đầu |
| `.\mvnw spring-boot:run` | Chạy ứng dụng |

Các bước nối tiếp nhau: gọi `package` thì `compile` và `test` tự chạy trước. Vì vậy test hỏng là không đóng gói được, đúng ý người thiết kế.

---

## 6. Chạy lần đầu và đọc log

Mở `ShopApplication.java`, bấm nút **tam giác xanh** cạnh hàm `main`, chọn **Run**. Cửa sổ bên dưới hiện:

```text
2026-12-28T01:49:06.348+07:00  INFO 14620 --- [shop] [           main] com.example.shop.ShopApplication         : Starting ShopApplication using Java 21.0.13.1 with PID 14620 (D:\projects\shop\target\classes started by An in D:\projects\shop)
2026-12-28T01:49:06.351+07:00  INFO 14620 --- [shop] [           main] com.example.shop.ShopApplication         : No active profile set, falling back to 1 default profile: "default"
2026-12-28T01:49:07.421+07:00  INFO 14620 --- [shop] [           main] o.s.boot.tomcat.TomcatWebServer          : Tomcat initialized with port 8080 (http)
2026-12-28T01:49:07.434+07:00  INFO 14620 --- [shop] [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2026-12-28T01:49:07.435+07:00  INFO 14620 --- [shop] [           main] o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/11.0]
2026-12-28T01:49:07.459+07:00  INFO 14620 --- [shop] [           main] b.w.c.s.WebApplicationContextInitializer : Root WebApplicationContext: initialization completed in 1040 ms
2026-12-28T01:49:07.898+07:00  INFO 14620 --- [shop] [           main] o.s.boot.tomcat.TomcatWebServer          : Tomcat started on port 8080 (http) with context path '/'
2026-12-28T01:49:07.912+07:00  INFO 14620 --- [shop] [           main] com.example.shop.ShopApplication         : Started ShopApplication in 2.032 seconds (process running for 2.264)
```

(Phía trên còn có dòng chữ Spring to đùng để trang trí, gọi là *banner*.)

**Đọc một dòng log.** Dòng nào cũng cùng một khuôn:

| Phần | Nghĩa |
| :--- | :--- |
| `2026-12-27T23:58:05...+07:00` | Lúc nào, múi giờ nào |
| `INFO` | Mức quan trọng: `INFO` là thông tin, `WARN` là nên để ý, `ERROR` là có lỗi |
| Con số sau đó | Mã số của chương trình trên máy (PID) |
| `[shop]` | Tên ứng dụng, lấy từ `spring.application.name` |
| `[main]` | Luồng (thread) nào đang nói |
| `o.s.boot.tomcat.TomcatWebServer` | Class nào nói. Tên package dài thì được viết tắt |
| Sau dấu `:` | Nội dung |

**Dịch từng dòng:**

| Dòng | Nghĩa |
| :--- | :--- |
| `Starting ShopApplication using Java 21...` | Bắt đầu, dùng Java 21, chạy từ thư mục nào |
| `No active profile set...` | Chưa chọn môi trường nào, dùng mặc định. Bài 5 sẽ nói |
| `Tomcat initialized with port 8080 (http)` | Đã dựng máy chủ web, chưa mở cửa |
| `Starting service [Tomcat]`, `Starting Servlet engine...` | Tomcat đang bật |
| `Root WebApplicationContext: initialization completed` | **Cái hộp của Spring** đã dựng xong khung và gắn vào Tomcat. Ngay sau dòng này, Spring tạo và nối các object của bạn |
| `Tomcat started on port 8080 (http)...` | Mở cửa, bắt đầu nhận khách |
| `Started ShopApplication in ... seconds` | **Xong. Thấy dòng này là thành công** |

Từ giờ, mỗi lần chạy chỉ cần tìm **hai** dòng cuối. Không có chữ `Started` thì đọc lỗi ở phía trên nó.

Mở trình duyệt vào **http://localhost:8080**. Bạn thấy trang trắng có chữ **Whitelabel Error Page** và số **404**. Đừng buồn, đó là tin tốt: ứng dụng **đã trả lời**. Nó nói "tôi đây, nhưng tôi chưa có trang nào ở địa chỉ này".

---

## 7. Chuyện gì xảy ra trong hai giây đó?

Đây là mục quan trọng nhất của bài. Dòng `SpringApplication.run(...)` làm khoảng bảy việc, theo thứ tự:

```mermaid
flowchart TD
    A["1. Đọc cấu hình<br/>application.properties, biến môi trường"] --> B["2. Tạo cái hộp trống<br/>ApplicationContext"]
    B --> C["3. Quét package com.example.shop<br/>tìm class có nhãn"]
    C --> D["4. Xem có thư viện nào<br/>rồi tự cấu hình cho nó"]
    D --> E["5. Tạo mọi object<br/>và nối chúng lại"]
    E --> F["6. Bật Tomcat<br/>ngồi chờ ở cổng 8080"]
    F --> G["7. Báo Started<br/>và chờ khách"]
```

Bước 3 và 4 là do ba nhãn gộp trong `@SpringBootApplication`:

| Nhãn bên trong | Dặn Spring điều gì |
| :--- | :--- |
| `@ComponentScan` | Hãy quét package này và **mọi package con**, tìm class có nhãn |
| `@EnableAutoConfiguration` | Hãy nhìn các thư viện đang có rồi tự cấu hình |
| `@SpringBootConfiguration` | Class này cũng là nơi được khai báo object |

### 7.1. Mở hộp ra xem

Đừng tin lời, hãy nhìn tận mắt. `run(...)` có trả về một giá trị: chính là **cái hộp**. Sửa tạm `main`:

Trong `ShopApplication.java`, thay:

```java
        SpringApplication.run(ShopApplication.class, args);
```

thành:

```java
        ConfigurableApplicationContext box = SpringApplication.run(ShopApplication.class, args);

        System.out.println("Số object trong hộp: " + box.getBeanDefinitionCount());
        for (String name : box.getBeanDefinitionNames()) {
            if (name.matches("shopApplication|dispatcherServlet|jacksonJsonMapper|tomcatServletWebServerFactory")) {
                System.out.println("  " + name + "  ->  " + box.getBean(name).getClass().getSimpleName());
            }
        }
```

Cần import thêm: `org.springframework.context.ConfigurableApplicationContext`.

Chạy lại, kéo xuống cuối log:

```text
Số object trong hộp: 166
  shopApplication  ->  ShopApplication
  dispatcherServlet  ->  DispatcherServlet
  jacksonJsonMapper  ->  JsonMapper
  tomcatServletWebServerFactory  ->  TomcatServletWebServerFactory
```

Bạn chưa viết gì, mà trong hộp đã có cả trăm object. Trong đó có máy chủ Tomcat, có bộ đổi JSON, có `DispatcherServlet` (người sẽ nhận mọi request, bài 7 nói kỹ), và có cả `shopApplication` là class của **bạn**. Những object nằm trong hộp như vậy được gọi là **bean**.

> **Đây là toàn bộ "phép thuật" của Spring Boot:** tạo ra rất nhiều object giúp bạn, và nối chúng lại. Bài 3, 4, 5 sẽ mở từng lớp của nó.

Xem xong thì trả `main` về như cũ (bấm `Ctrl + Z`).

---

## 8. Địa chỉ web đầu tiên

### 8.1. Viết code

Trong IntelliJ, bấm chuột phải vào package `com.example.shop`, chọn **New**, **Java Class**. Gõ `info.InfoController` rồi Enter: IntelliJ tự tạo luôn package `info` và class bên trong.

**Tạo file** `src/main/java/com/example/shop/info/InfoController.java`:

```java
package com.example.shop.info;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController                                      // (1)
public class InfoController {

    record ShopInfo(String name, String slogan) {    // (2)
    }

    @GetMapping("/api/info")                         // (3)
    public ShopInfo info() {
        return new ShopInfo("An Shop", "Bàn phím, chuột, tai nghe");    // (4)
    }
}
```

| Số | Giải thích |
| :---: | :--- |
| 1 | Nhãn "class này nhận request từ web". Nhờ nó mà lúc quét (việc số 3), Spring nhặt class này bỏ vào hộp |
| 2 | `record` là cách viết gọn một class chỉ để chứa dữ liệu. Có sẵn constructor và cách đọc từng giá trị ([bài record](../../java-core/oop/12-record.md)) |
| 3 | "Ai gửi `GET` tới `/api/info` thì chạy phương thức này" |
| 4 | Trả về một **object Java**, không phải chuỗi JSON |

### 8.2. Chạy lại và xem

Bấm nút chạy lại (hoặc dừng rồi chạy). Mở **http://localhost:8080/api/info**:

```http
GET http://localhost:8080/api/info
```

**Trả về `200 OK`:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"name": "An Shop", "slogan": "Bàn phím, chuột, tai nghe"}
```

Bạn không viết dòng nào đổi object thành JSON, không viết dòng nào gọi `info()`, cũng không `new InfoController()`. Ai làm những việc đó? Lần theo từng bước:

```mermaid
sequenceDiagram
    participant B as Trình duyệt
    participant T as Tomcat
    participant D as DispatcherServlet
    participant C as InfoController
    participant J as Jackson
    B->>T: GET /api/info
    T->>D: có khách
    Note over D: tra bảng: /api/info thuộc về InfoController.info
    D->>C: gọi info()
    C-->>D: object ShopInfo
    D->>J: đổi giúp thành JSON
    J-->>D: {"name":"An Shop",...}
    D-->>B: 200 OK kèm JSON
```

### 8.3. Để nó tự khởi động lại

Mỗi lần sửa code phải dừng rồi chạy lại thì mệt. DevTools (đã thêm lúc tạo project) sẽ tự khởi động lại **mỗi khi code được biên dịch lại**. Trong IntelliJ, biên dịch bằng `Ctrl + F9` (**Build Project**).

Thử: sửa `"An Shop"` thành tên bạn thích, bấm `Ctrl + F9`, nhìn log chạy lại rất nhanh, rồi tải lại trang.

*Vì sao nhanh hơn chạy lại từ đầu?* DevTools tách các class ra hai phần: thư viện (không đổi, giữ nguyên) và code của bạn (nạp lại). Nó chỉ dựng lại phần sau.

> Khi đóng gói để đưa lên máy chủ, DevTools tự bị bỏ ra. Đó là lý do `pom.xml` ghi `<optional>true</optional>`.

---

## 9. Lưu lại và đóng gói

### 9.1. Lưu bằng Git

Mở cửa sổ **Terminal** trong IntelliJ, trong thư mục project:

```bash
git init
git add .
git commit -m "Bài 2: tạo project"
```

Từ giờ cuối mỗi bài đều `git add .` rồi `git commit`. Bài sau làm hỏng gì thì quay về:

```bash
git restore .
```

Lệnh này bỏ mọi thay đổi **chưa commit** trong các file đã có, đưa code về đúng lần lưu gần nhất.

File `.gitignore` có sẵn đã dặn Git bỏ qua thư mục `target` và cấu hình riêng của IntelliJ. Những thứ đó máy nào cũng tự sinh ra được, không cần lưu.

### 9.2. Đóng thành một file

```bash
.\mvnw package
java -jar target/shop-0.0.1-SNAPSHOT.jar
```

Một file `.jar` duy nhất chứa **code của bạn, mọi thư viện, và cả Tomcat**. Máy nào có Java 21 là chạy được, không cần cài thêm gì. Đó là điều Spring Boot thay đổi so với thời phải cài Tomcat riêng. Bài 20 sẽ đưa file này lên máy chủ thật.

### 9.3. Project sau bài 2

```text
src/main/
├── java/com/example/shop/
│   ├── info/
│   │   └── InfoController.java  # mới
│   └── ShopApplication.java
└── resources/
    └── application.properties
```

---

## 10. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Port 8080 was already in use` | Bản cũ chưa tắt, hoặc chương trình khác đang giữ cổng | Bấm nút vuông đỏ dừng bản cũ. Hoặc thêm `server.port=8081` vào `application.properties` |
| Vào `/api/info` ra 404 | Controller nằm **ngoài** package `com.example.shop` nên không được quét | Chuyển vào đúng package |
| Vẫn 404 | Chưa khởi động lại sau khi thêm class | Chạy lại, tìm chữ `Started` |
| Code đỏ, `package org.springframework does not exist` | Maven chưa tải xong | Bấm nút tải lại trong cửa sổ Maven |
| `invalid target release: 21` hoặc `release version 21 not supported` | IntelliJ hoặc Maven đang dùng JDK cũ | Project Structure, SDK chọn 21. Kiểm tra cả `JAVA_HOME` |
| Tải thư viện báo `Connection timed out` | Mạng trường hoặc công ty chặn | Đổi mạng, thử phát wifi từ điện thoại |
| Chữ tiếng Việt thành `B?n ph�m` | File lưu sai bảng mã | Góc dưới bên phải IntelliJ, chọn UTF-8 |
| `mvnw` báo không nhận ra lệnh | Quên `.\` ở đầu, hoặc đứng sai thư mục | Gõ `.\mvnw` tại nơi có `pom.xml` |

Đây là lỗi trùng cổng trông như thế nào ngoài đời. Chạy hai bản cùng lúc:

```console
$ (chạy bản thứ hai khi bản thứ nhất chưa tắt)
APPLICATION FAILED TO START
Description:
Web server failed to start. Port 8080 was already in use.
Action:
Identify and stop the process that's listening on port 8080 or configure this application to listen on another port.
```

Để ý hai phần `Description` và `Action`. Spring Boot cố gắng giải thích lỗi bằng tiếng người **và** gợi ý cách sửa. **Hãy tập thói quen đọc hai phần này trước tiên**, trước khi đi tìm trên mạng.

---

## 11. Đoán kết quả

### 11.1. Đặt nhầm chỗ

Bạn tạo class `HelloController` có đủ `@RestController` và `@GetMapping("/hello")`, nhưng đặt trong package `com.example.web`. Vào `/hello` thấy gì?

<details>
<summary><b>Xem đáp án</b></summary>

**404.** `@SpringBootApplication` nằm ở `com.example.shop` nên Spring chỉ quét `com.example.shop` và các package con. `com.example.web` là anh em, không phải con. Class đó không bao giờ được bỏ vào hộp. Không có lỗi nào hiện ra, nên đây là một trong những bẫy mất nhiều thời gian nhất của người mới.

</details>

### 11.2. Hai phương thức cùng địa chỉ

Thêm vào `InfoController` một phương thức nữa cũng `@GetMapping("/api/info")`. Chuyện gì xảy ra?

<details>
<summary><b>Xem đáp án</b></summary>

Ứng dụng **không khởi động được**, báo `Ambiguous mapping`: hai phương thức cùng nhận một địa chỉ, Spring không biết chọn cái nào. Lỗi hiện ngay lúc khởi động chứ không đợi tới khi có khách, vì bảng địa chỉ được dựng ở việc số 5. Lỗi sớm là lỗi tốt.

</details>

### 11.3. Trả về chuỗi

Đổi `info()` cho trả về `String` là `"An Shop"`. Trình duyệt nhận được `"An Shop"` có ngoặc kép hay không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không có ngoặc kép.** Trả về `String` thì Spring gửi đúng chuỗi đó đi, coi như văn bản, không qua Jackson. Trả về object mới đổi sang JSON. Vì vậy API thật luôn trả về object, để kết quả lúc nào cũng là JSON.

</details>

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - Tạo project ở **start.spring.io**: nhớ đổi sang **Maven** và **Java 21**, thêm Spring Web và DevTools.
> - **`pom.xml`**: `parent` giữ bảng phiên bản, `dependencies` là danh sách mua sắm.
> - **Starter** là một tên kéo theo cả bộ thư viện đã khớp nhau.
> - **`SpringApplication.run`**: đọc cấu hình, tạo hộp, quét class, tự cấu hình, tạo và nối object, bật Tomcat.
> - Object nằm trong hộp gọi là **bean**.
> - `@RestController` và `@GetMapping` là đủ để có một địa chỉ web trả về JSON.
> - Class phải nằm trong package của `ShopApplication` hoặc package con.
> - Gặp lỗi khởi động: đọc **Description** và **Action** trước.

**Trả lời phỏng vấn trong 30 giây:** *"Khi chạy hàm main, SpringApplication.run đọc cấu hình, tạo ApplicationContext, quét các class có annotation từ package gốc trở xuống, áp dụng auto-configuration dựa trên thư viện có trong classpath, tạo và tiêm các bean, rồi khởi động Tomcat nhúng. Annotation SpringBootApplication gộp ba thứ: ComponentScan, EnableAutoConfiguration và Configuration. Starter thì là tập hợp dependency đã khớp phiên bản, nhờ bảng phiên bản trong spring-boot-starter-parent."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 13.1. Dễ: Thêm giờ mở cửa

Thêm trường `openingHours` vào `/api/info`, giá trị `"8:00 - 21:00"`. Chỉ được sửa `InfoController`.

<details>
<summary><b>Gợi ý</b></summary>

Sửa hai chỗ: khai báo `record` và dòng `new ShopInfo(...)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `InfoController.java`, thay:

```java
    record ShopInfo(String name, String slogan) {    // (2)
```

thành:

```java
    record ShopInfo(String name, String slogan, String openingHours) {
```

Trong `InfoController.java`, thay:

```java
        return new ShopInfo("An Shop", "Bàn phím, chuột, tai nghe");    // (4)
```

thành:

```java
        return new ShopInfo("An Shop", "Bàn phím, chuột, tai nghe", "8:00 - 21:00");
```

**Trả về `200 OK`:**

```json
{"name": "An Shop", "slogan": "Bàn phím, chuột, tai nghe", "openingHours": "8:00 - 21:00"}
```

Tên trường trong JSON chính là tên trong `record`. Đổi tên ở Java là đổi luôn API, nên khi đã có người dùng thì đừng đổi tùy tiện.

</details>

### 13.2. Vừa: Đếm lượt xem

Thêm địa chỉ `/api/visits`: mỗi lần vào, con số tăng thêm một. Tắt ứng dụng rồi bật lại thì con số ra sao? Vì sao?

<details>
<summary><b>Gợi ý</b></summary>

Một biến trong class là đủ, vì Spring chỉ tạo **một** object controller. Nhiều khách vào cùng lúc thì `count++` có an toàn không? ([bài Atomic](../../java-core/multithreading/03-volatile-and-atomic.md))

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/info/VisitController.java`:

```java
package com.example.shop.info;

import java.util.Map;
import java.util.concurrent.atomic.AtomicInteger;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class VisitController {

    private final AtomicInteger count = new AtomicInteger();

    @GetMapping("/api/visits")
    public Map<String, Integer> visits() {
        return Map.of("visits", count.incrementAndGet());
    }
}
```

Vào ba lần, lần thứ ba nhận:

**Trả về `200 OK`:**

```json
{"visits": 3}
```

Tắt rồi bật lại thì về **1**: biến nằm trong bộ nhớ, chương trình tắt là mất. Đó chính là lý do cần database, và là bài học của bài 9. Dùng `AtomicInteger` vì Tomcat phục vụ mỗi khách bằng một luồng riêng, nhiều luồng cùng `count++` sẽ đếm thiếu.

</details>

### 13.3. Khó: Đi tìm cái hộp

Viết một địa chỉ `/api/beans` trả về **danh sách tên** những bean thuộc package `com.example.shop`, sắp xếp theo bảng chữ cái. (Chỉ để học, đừng để địa chỉ này trên máy chủ thật.)

<details>
<summary><b>Gợi ý</b></summary>

Controller có thể xin chính cái hộp: khai báo `ApplicationContext` trong constructor, Spring sẽ đưa vào. Lấy tên bằng `getBeanDefinitionNames()`, lấy class bằng `getType(name)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/info/BeanController.java`:

```java
package com.example.shop.info;

import java.util.Arrays;
import java.util.List;

import org.springframework.context.ApplicationContext;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class BeanController {

    private final ApplicationContext box;

    public BeanController(ApplicationContext box) {          // xin cái hộp
        this.box = box;
    }

    @GetMapping("/api/beans")
    public List<String> beans() {
        return Arrays.stream(box.getBeanDefinitionNames())
                .filter(name -> {
                    Class<?> type = box.getType(name);
                    return type != null && type.getPackageName().startsWith("com.example.shop");
                })
                .sorted()
                .toList();
    }
}
```

**Trả về `200 OK`:**

```json
["beanController", "infoController", "shopApplication"]
```

Ba bean của bạn, tên là tên class viết thường chữ đầu. Mẹo này rất hữu ích ở những bài sau khi nghi ngờ "class của mình có được nhặt không?".

</details>

---

## 14. Câu hỏi ôn tập

### Tạo project

<details>
<summary><b>Câu 1:</b> Spring Initializr dùng để làm gì?</summary>

Sinh ra một project Spring Boot trống theo lựa chọn của mình: công cụ build, phiên bản, tên, và các thư viện cần có.

</details>

<details>
<summary><b>Câu 2:</b> Trên Initializr, hai ô nào có giá trị mặc định cần đổi trong khóa này?</summary>

Project mặc định là Gradle, đổi thành Maven. Java mặc định là 17, đổi thành 21.

</details>

<details>
<summary><b>Câu 3:</b> Bản Spring Boot có chữ <code>SNAPSHOT</code> hay <code>RC1</code> là gì?</summary>

Là bản đang làm dở hoặc bản thử trước khi phát hành, không nên dùng để học hay chạy thật.

</details>

<details>
<summary><b>Câu 4:</b> Group, Artifact và Package name khác nhau thế nào?</summary>

Group là tên tổ chức, Artifact là tên project, Package name là package gốc của code, thường ghép từ hai cái trên.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao nên đặt project trong đường dẫn không dấu, không khoảng trắng?</summary>

Nhiều công cụ xử lý không tốt dấu tiếng Việt và khoảng trắng, gây ra lỗi khó hiểu.

</details>

<details>
<summary><b>Câu 6:</b> DevTools giúp gì?</summary>

Tự khởi động lại ứng dụng nhanh khi code được biên dịch lại. Nó tự bị bỏ ra khi đóng gói.

</details>

### Maven

<details>
<summary><b>Câu 7:</b> <code>pom.xml</code> chứa những gì?</summary>

Project cha, toạ độ của project, phiên bản Java, danh sách thư viện, và cách đóng gói.

</details>

<details>
<summary><b>Câu 8:</b> Ba thông tin nào xác định một thư viện?</summary>

`groupId`, `artifactId` và `version`: ai làm, tên gì, bản nào.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao các dependency của Spring Boot không cần ghi phiên bản?</summary>

Project cha `spring-boot-starter-parent` đã có sẵn bảng phiên bản của hàng trăm thư viện, đã thử là khớp nhau.

</details>

<details>
<summary><b>Câu 10:</b> Starter là gì?</summary>

Một dependency gần như không có code, chỉ là danh sách kéo theo cả bộ thư viện hay dùng chung.

</details>

<details>
<summary><b>Câu 11:</b> <code>spring-boot-starter-webmvc</code> mang về những gì?</summary>

Phần lõi Spring, Spring MVC, Jackson để đổi JSON, và Tomcat.

</details>

<details>
<summary><b>Câu 12:</b> <code>scope</code> là <code>test</code> nghĩa là gì?</summary>

Thư viện đó chỉ dùng khi kiểm thử, không có mặt lúc chạy và không được đóng gói.

</details>

<details>
<summary><b>Câu 13:</b> Maven để thư viện đã tải ở đâu?</summary>

Trong thư mục `.m2/repository` của người dùng, các project dùng chung.

</details>

<details>
<summary><b>Câu 14:</b> <code>mvnw</code> là gì?</summary>

Maven Wrapper: file kèm theo project, tự tải đúng phiên bản Maven nên không cần cài Maven trước.

</details>

<details>
<summary><b>Câu 15:</b> Gọi <code>mvnw package</code> thì những bước nào chạy trước?</summary>

Biên dịch rồi kiểm thử. Test hỏng thì không đóng gói.

</details>

### Khởi động

<details>
<summary><b>Câu 16:</b> <code>@SpringBootApplication</code> gộp những nhãn nào?</summary>

`@ComponentScan`, `@EnableAutoConfiguration` và `@SpringBootConfiguration`.

</details>

<details>
<summary><b>Câu 17:</b> Kể các việc chính <code>SpringApplication.run</code> làm.</summary>

Đọc cấu hình, tạo container, quét class, tự cấu hình, tạo và nối các bean, bật Tomcat, báo đã sẵn sàng.

</details>

<details>
<summary><b>Câu 18:</b> <code>run</code> trả về cái gì?</summary>

Trả về container (`ConfigurableApplicationContext`), nơi giữ mọi bean.

</details>

<details>
<summary><b>Câu 19:</b> Bean là gì?</summary>

Là object do Spring tạo ra và giữ trong container.

</details>

<details>
<summary><b>Câu 20:</b> Dòng log nào cho biết ứng dụng đã chạy thành công?</summary>

Dòng `Started ShopApplication in ... seconds`.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao vào trang chủ lần đầu thấy 404 lại là tin tốt?</summary>

Nghĩa là ứng dụng đang chạy và trả lời, chỉ là chưa có trang nào ở địa chỉ đó.

</details>

<details>
<summary><b>Câu 22:</b> Controller đặt ngoài package gốc thì sao?</summary>

Không được quét, không thành bean, vào địa chỉ của nó sẽ thấy 404 mà không có lỗi nào.

</details>

### Endpoint đầu tiên

<details>
<summary><b>Câu 23:</b> <code>@RestController</code> nói gì với Spring?</summary>

Class này nhận request từ web, và giá trị trả về được gửi thẳng về cho khách, object thì đổi thành JSON.

</details>

<details>
<summary><b>Câu 24:</b> Ai đổi object thành JSON?</summary>

Jackson, được Spring MVC gọi sau khi phương thức trả về.

</details>

<details>
<summary><b>Câu 25:</b> Hai phương thức cùng <code>@GetMapping</code> một địa chỉ thì sao?</summary>

Ứng dụng không khởi động được, báo Ambiguous mapping.

</details>

<details>
<summary><b>Câu 26:</b> Trả về <code>String</code> khác trả về object ở điểm nào?</summary>

`String` được gửi đi nguyên văn, object được đổi thành JSON.

</details>

### Đóng gói và gỡ lỗi

<details>
<summary><b>Câu 27:</b> File <code>.jar</code> của Spring Boot chứa gì?</summary>

Code của mình, mọi thư viện, và cả Tomcat, nên máy nào có Java là chạy được.

</details>

<details>
<summary><b>Câu 28:</b> Gặp lỗi khởi động, nên đọc phần nào trước?</summary>

Hai phần Description và Action, nơi Spring Boot giải thích lỗi và gợi ý cách sửa.

</details>

<details>
<summary><b>Câu 29:</b> Sửa lỗi trùng cổng 8080 thế nào?</summary>

Tắt chương trình đang giữ cổng, hoặc đổi cổng bằng `server.port` trong `application.properties`.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao không lưu thư mục <code>target</code> vào Git?</summary>

Nó được sinh ra từ code mỗi lần biên dịch, máy nào cũng tự tạo lại được.

</details>

---

| [« Bài 1: Bức tranh toàn cảnh](./01-overview.md) | [Về đầu trang](#bài-2-cài-đặt-và-tạo-project-project-setup) | [Bài 3: IoC và DI »](./03-ioc-and-di.md) |
| :--- | :---: | ---: |
