# Bài 1: Làm quen với Spring Boot (Spring Boot Overview)

> **Spring Boot · Căn bản · Bài 1/15**
>
> Bạn đã biết Java, nhưng chương trình của bạn mới chỉ in chữ ra màn hình đen. Bài này đưa Java lên web: bạn sẽ hiểu Spring Boot là gì, tạo project đầu tiên trong vài phút, và mở trình duyệt thấy dòng chữ do chính mình viết ra.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích Spring Boot giúp gì, và khác Spring ở điểm nào
- [x] Tạo một project mới bằng Spring Initializr và mở trong IntelliJ
- [x] Biết từng file, từng thư mục trong project để làm gì
- [x] Viết một địa chỉ web trả về dữ liệu
- [x] Đọc được log khi chạy, và tự sửa các lỗi hay gặp nhất

**Bản đồ bài học:**

```mermaid
mindmap
  root((Spring Boot))
    Vì sao cần
      Backend là gì
      Spring và Spring Boot
    Ba món quà
      Starter
      Tự cấu hình
      Server có sẵn
    Bắt tay làm
      Cài đặt
      Tạo project
      Chạy
    Viết code
      Controller đầu tiên
      Tham số
    Mang đi
      application.properties
      File jar
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Làm theo ngay từ mục 3. Thấy dòng chữ của mình hiện trên trình duyệt rồi hãy đọc lại phần lý thuyết.
> 2. Khi dạy, cho cả lớp cùng tạo project một lúc. Bạn nào xong trước thì đi giúp bạn bên cạnh, vì lỗi cài đặt mỗi máy mỗi khác.
> 3. Các dòng chữ có dấu `@` rất lạ mắt. Lần đầu chỉ cần biết **nó làm gì**, chưa cần biết nó hoạt động ra sao.

> [!NOTE]
> **Kiến thức cần có trước:** Java cơ bản: class, object, phương thức, `package` ([phần OOP](../../java-core/oop/01-class-and-object.md)). Chưa cần biết gì về web.
>
> **Phiên bản:** bài viết theo Spring Boot **4.2** và Java **21**.
>
> **Về kết quả trong bài:** các controller và bài tập đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Phần bấm chuột trên trang tạo project và các lệnh `mvnw` viết theo [tài liệu chính thức](https://docs.spring.io/spring-boot/tutorial/first-application/). Thời gian, số tiến trình trên máy bạn sẽ khác.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Backend và Spring Boot](#1-backend-và-spring-boot)
2. [Spring và Spring Boot](#2-spring-và-spring-boot)
3. [Chuẩn bị máy](#3-chuẩn-bị-máy)
4. [Tạo project đầu tiên](#4-tạo-project-đầu-tiên)
5. [Trong project có gì?](#5-trong-project-có-gì)
6. [Địa chỉ web đầu tiên](#6-địa-chỉ-web-đầu-tiên)
7. [Chuyện gì xảy ra lúc khởi động?](#7-chuyện-gì-xảy-ra-lúc-khởi-động)
8. [Cấu hình đầu tiên](#8-cấu-hình-đầu-tiên)
9. [Phiên bản và những tên gọi cũ](#9-phiên-bản-và-những-tên-gọi-cũ)
10. [Đóng gói và mang đi](#10-đóng-gói-và-mang-đi)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An muốn mở quán cà phê, và có hai cách.

**Cách một:** thuê một miếng đất trống. An tự xây tường, kéo điện, lắp ống nước, xin giấy phép, mua từng cái ổ cắm. Ba tháng sau vẫn chưa bán được ly nào.

**Cách hai:** thuê một mặt bằng **đã hoàn thiện**. Điện nước có sẵn, quầy có sẵn, máy pha cà phê cắm điện là chạy. An dọn vào buổi sáng, buổi chiều đã bán ly đầu tiên. Không thích màu tường thì sơn lại.

![Miếng đất trống phải tự xây mọi thứ, còn mặt bằng hoàn thiện thì dọn vào là bán được ngay](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/01-story.png)

Viết web bằng Java cũng vậy. Cách một là tự ghép từng thư viện, tự viết hàng trăm dòng cấu hình. Cách hai là **Spring Boot**: mọi thứ cơ bản đã sẵn sàng, bạn chỉ lo phần của riêng mình là **pha cà phê**, tức là viết tính năng.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Backend** | Phần chạy trên máy chủ, xử lý và trả dữ liệu | Bếp và kho của quán |
| **Framework** | Bộ khung có sẵn, bạn viết phần còn thiếu vào | Mặt bằng đã hoàn thiện |
| **Dependency (thư viện)** | Code của người khác mà project mình dùng | Máy pha cà phê mua về |
| **Maven** | Công cụ tải thư viện và đóng gói project | Người đi mua đồ và đóng hàng |
| **Starter** | Một gói thư viện hay dùng chung với nhau | Bộ dụng cụ pha chế trọn gói |
| **Annotation** | Nhãn dán lên code, bắt đầu bằng `@` | Biển tên trên áo nhân viên |
| **Endpoint** | Một địa chỉ mà bên ngoài gọi vào được | Một món trong thực đơn |
| **Tomcat** | Chương trình nhận yêu cầu từ trình duyệt | Nhân viên đứng ở quầy |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 3, 4, 5, 6 | Tạo, chạy project và viết được địa chỉ web đầu tiên |
| **Lần hai** | 2, 7, 8, 10 | Hiểu vì sao nó chạy được, tự cấu hình và đóng gói |
| **Khi ôn phỏng vấn** | 9 | Trả lời câu hỏi về phiên bản và những tên gọi cũ mới |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

### Lộ trình toàn bộ Spring Boot

Bài này là bài đầu tiên của cả bộ **55 bài**. Chưa cần quan tâm phần dưới, nhưng khi học xong một phần và tự hỏi "tiếp theo học gì?", hãy quay lại đây:

![Lộ trình sáu phần của Spring Boot, từ căn bản tới hệ thống lớn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/01-roadmap.png)

| Thứ tự | Phần | Số bài | Học xong bạn sẽ |
| :---: | :--- | :---: | :--- |
| 1 | **Căn bản** (đang ở đây) | 15 | Tự làm một API hoàn chỉnh: database, đăng nhập, kiểm thử, đưa lên máy chủ |
| 2 | [Spring Core](../core/01-constructor-injection.md) | 11 | Hiểu IoC, bean, scope, vòng đời, AOP, tự viết một starter |
| 3 | [Dữ liệu](../data/01-entity-manager-and-persistence-context.md) | 13 | Nối các bảng, tránh N+1, hiểu transaction, dùng Flyway và Redis |
| 4 | [Web](../web/01-spring-mvc-and-thymeleaf.md) | 5 | Làm trang web và form với Thymeleaf, thiết kế API, đẩy dữ liệu tức thời, đa ngôn ngữ |
| 5 | [Bảo mật](../security/01-security-internals.md) | 4 | Hiểu bên trong Spring Security, refresh token, đăng nhập bằng Google |
| 6 | [Nâng cao](../advanced/01-rabbitmq.md) | 7 | RabbitMQ, Kafka, Batch, microservices, WebFlux, GraphQL, kiểm thử chuyên sâu |

- **Mới bắt đầu:** đi hết phần 1, rồi học phần 2 từ bài 1 tới bài 8.
- **Sắp phỏng vấn thực tập:** phần 1, thêm phần 2 (bài 1 tới 7), phần 3 (bài 1, 3, 8), phần 5 (bài 1).
- **Sắp làm đồ án:** phần 1, rồi chọn thêm từ phần 3, 4, 5 theo thứ đang cần. Phần 6 để dành cho lúc thật sự cần tới.

---

## 1. Backend và Spring Boot

### 1.1. Backend làm gì?

Khi bạn mở một ứng dụng đọc truyện, phần bạn nhìn thấy (nút bấm, hình ảnh) là **frontend**. Còn danh sách truyện lấy từ đâu ra? Từ một chương trình khác, chạy trên máy chủ, luôn đứng chờ và trả lời. Đó là **backend**.

![Trình duyệt gửi yêu cầu tới backend, backend lấy dữ liệu trong database rồi trả lời](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/01-backend.png)

Backend thường làm ba việc lặp đi lặp lại:

1. **Nhận** yêu cầu: "cho tôi danh sách sách".
2. **Xử lý**: kiểm tra, tính toán, đọc hoặc ghi database.
3. **Trả lời**: gửi dữ liệu về.

**Spring Boot** là bộ khung Java giúp bạn viết backend. Nó lo việc 1 và việc 3, để bạn tập trung vào việc 2.

### 1.2. Nếu không có Spring Boot thì sao?

Bạn vẫn viết được web bằng Java thuần. Nhưng phải tự làm lấy rất nhiều thứ:

| Việc | Tự làm | Spring Boot |
| :--- | :--- | :--- |
| Nhận yêu cầu từ trình duyệt | Cài Tomcat riêng, chép file `.war` vào | Tomcat nằm sẵn trong ứng dụng |
| Chọn thư viện và phiên bản hợp nhau | Tự tìm, tự thử, hay bị xung đột | Chọn sẵn cho bạn |
| Biến object Java thành dữ liệu gửi đi | Tự ghép chuỗi | Tự động |
| Kết nối database | Tự mở, tự đóng từng kết nối | Khai báo vài dòng |
| Cấu hình | Nhiều file XML dài | Phần lớn không phải viết |

> [!IMPORTANT]
> **Spring Boot** là framework giúp tạo ứng dụng Java, nhất là ứng dụng web, chạy được ngay với rất ít cấu hình.

---

## 2. Spring và Spring Boot

Hai cái tên này hay bị dùng lẫn lộn.

- **Spring** (Spring Framework) ra đời trước. Nó là bộ công cụ rất mạnh, nhưng phải tự lắp ráp và cấu hình.
- **Spring Boot** xây **trên** Spring. Nó lắp sẵn các bộ phận theo cách mà đa số dự án cần.

> Spring là **đồ nghề**. Spring Boot là **mặt bằng đã lắp sẵn đồ nghề**. Học Spring Boot nghĩa là bạn vẫn đang dùng Spring.

Spring Boot tặng bạn ba món quà:

![Ba món quà của Spring Boot: starter gom thư viện, tự cấu hình, và server có sẵn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/01-three-gifts.png)

### 2.1. Starter: mua trọn bộ

Làm web cần thư viện nhận yêu cầu, thư viện chuyển đổi dữ liệu, thư viện ghi log, Tomcat... Mỗi thứ một phiên bản, chọn sai là không chạy. **Starter** gom sẵn thành một gói:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```

Một khai báo này kéo về hàng chục thư viện đã được thử là hợp nhau.

### 2.2. Tự cấu hình (auto-configuration)

Lúc khởi động, Spring Boot nhìn xem trong project có những thư viện gì rồi **đoán ý bạn**:

- Thấy thư viện web: "à, bạn muốn làm web", nó bật Tomcat ở cổng 8080.
- Thấy thư viện database: "à, bạn cần kết nối", nó chuẩn bị kết nối theo địa chỉ bạn khai báo.

Đoán không đúng ý thì bạn khai báo lại, và **ý của bạn luôn được ưu tiên**.

### 2.3. Server có sẵn

Ngày trước: cài Tomcat, đóng gói `.war`, chép vào thư mục của Tomcat, khởi động lại. Giờ Tomcat nằm **bên trong** ứng dụng. Chạy hàm `main` như mọi chương trình Java khác là web đã lên.

---

## 3. Chuẩn bị máy

### 3.1. Cài JDK 21

Spring Boot 4.2 cần Java **17 trở lên**. Bài này dùng Java 21. Mở cửa sổ dòng lệnh và kiểm tra:

```bash
java -version
```

Dòng đầu có số `21` (hoặc từ 17 trở lên) là được. Chưa có thì tải ở [adoptium.net](https://adoptium.net), chọn **JDK**, cài với các lựa chọn mặc định, rồi **mở lại** cửa sổ dòng lệnh.

### 3.2. Cài IntelliJ IDEA

Tải ở [jetbrains.com/idea](https://www.jetbrains.com/idea/). Bản miễn phí là đủ cho cả khóa này.

### 3.3. Có cần cài Maven không?

**Không.** Mỗi project tạo ra đã kèm sẵn file `mvnw` (*Maven Wrapper*), nó tự tải đúng phiên bản Maven khi cần.

---

## 4. Tạo project đầu tiên

### 4.1. Dùng Spring Initializr

Không ai tạo project Spring Boot từ thư mục trống. Vào **[start.spring.io](https://start.spring.io)**, trang chính thức để sinh project, rồi chọn:

| Ô | Chọn | Nghĩa |
| :--- | :--- | :--- |
| **Project** | Maven | Công cụ quản lý thư viện |
| **Language** | Java | |
| **Spring Boot** | Bản mới nhất **không có** chữ `SNAPSHOT`, `M1`, `RC1` | Có những chữ đó là bản thử nghiệm |
| **Group** | `com.example` | Thường là tên miền viết ngược |
| **Artifact** | `demo` | Tên project |
| **Packaging** | Jar | Đóng gói thành một file chạy được |
| **Java** | 21 | Khớp với JDK đã cài |
| **Dependencies** | Bấm **Add**, chọn **Spring Web** | Để làm web |

Bấm **Generate**, trình duyệt tải về file `demo.zip`. Giải nén ra một thư mục có đường dẫn **ngắn và không dấu**, ví dụ `D:\projects\demo`.

### 4.2. Mở bằng IntelliJ

1. **File**, chọn **Open**, rồi chọn thư mục `demo` (thư mục có file `pom.xml` bên trong).
2. IntelliJ hỏi có tin tưởng project không, chọn **Trust Project**.
3. **Chờ** thanh tiến trình ở góc dưới bên phải chạy xong. Lần đầu Maven phải tải nhiều thư viện, có thể mất vài phút.

> [!WARNING]
> Mở ra thấy code gạch đỏ khắp nơi? Đa số trường hợp là do **chưa tải xong thư viện**. Chờ xong rồi mà vẫn đỏ thì mở cửa sổ **Maven** ở cạnh phải, bấm nút tải lại (hai mũi tên xoay tròn).

---

## 5. Trong project có gì?

### 5.1. Cây thư mục

```text
demo/
├── pom.xml                                  # danh sách thư viện
├── mvnw, mvnw.cmd                           # Maven kèm theo project
└── src/
    ├── main/
    │   ├── java/com/example/demo/
    │   │   └── DemoApplication.java         # nơi chương trình bắt đầu
    │   └── resources/
    │       ├── application.properties       # file cấu hình
    │       ├── static/                      # ảnh, css, html tĩnh
    │       └── templates/                   # trang html sinh động
    └── test/java/com/example/demo/
        └── DemoApplicationTests.java        # code kiểm thử
```

Người mới chỉ cần quan tâm **ba** chỗ: `pom.xml`, thư mục `java`, và `application.properties`.

### 5.2. pom.xml: danh sách đi chợ

Đây là những phần quan trọng trong file, các phần khác tạm bỏ qua:

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.1</version>
</parent>

<groupId>com.example</groupId>
<artifactId>demo</artifactId>
<version>0.0.1-SNAPSHOT</version>

<properties>
    <java.version>21</java.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

| Phần | Nghĩa |
| :--- | :--- |
| `parent` | Project cha, chứa bảng phiên bản của hàng trăm thư viện |
| `groupId`, `artifactId`, `version` | Tên và phiên bản của project **bạn** |
| `java.version` | Dùng Java mấy |
| `dependencies` | Các thư viện cần dùng |
| `scope: test` | Chỉ dùng khi kiểm thử, không đóng gói theo |

**Để ý:** hai thư viện trong `dependencies` **không ghi phiên bản**. Phiên bản đã có trong `parent`. Đổi một số ở `parent` là cả bộ cùng nâng cấp.

> Sửa `pom.xml` xong, nhớ bấm nút tải lại Maven thì thư viện mới có tác dụng.

### 5.3. DemoApplication.java: cửa chính

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

Vẫn là hàm `main` quen thuộc. Chỉ có hai điều mới:

- `@SpringBootApplication`: dán nhãn "đây là ứng dụng Spring Boot".
- `SpringApplication.run(...)`: khởi động toàn bộ Spring Boot.

### 5.4. Chạy thử

Bấm nút tam giác màu xanh cạnh hàm `main`, chọn **Run**. Hoặc gõ trong cửa sổ dòng lệnh ở thư mục project:

```bash
./mvnw spring-boot:run
```

(Trên Windows gõ `.\mvnw spring-boot:run`.) Cuối màn hình sẽ có những dòng dạng này:

```text
... : Starting DemoApplication using Java 21 with PID 12345
... : Tomcat initialized with port 8080 (http)
... : Tomcat started on port 8080 (http) with context path '/'
... : Started DemoApplication in 1.5 seconds
```

![Đọc log khởi động: đang bật, Tomcat nghe cổng 8080, đã sẵn sàng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/01-startup-log.png)

Chỉ cần tìm **hai** dòng: Tomcat chạy ở cổng nào, và chữ `Started`. Thấy `Started` là thành công.

Mở **http://localhost:8080**. Bạn sẽ thấy trang **Whitelabel Error Page** với mã **404**. **Đừng lo, đó là tin tốt:** ứng dụng đã chạy và trả lời bạn, chỉ là bạn chưa viết trang nào cả.

> `localhost` là "chính máy này", `8080` là số cổng, giống số phòng trong một tòa nhà.

---

## 6. Địa chỉ web đầu tiên

### 6.1. Viết controller

Bấm chuột phải vào package `com.example.demo`, chọn **New**, **Java Class**, đặt tên `HelloController`:

```java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController                         // class này nhận yêu cầu từ web
public class HelloController {

    @GetMapping("/hello")               // ai vào /hello thì chạy phương thức này
    public String hello() {
        return "Xin chào Spring Boot!"; // gửi chuỗi này về trình duyệt
    }
}
```

**Khởi động lại** ứng dụng (nút vuông đỏ để dừng, rồi chạy lại), mở **http://localhost:8080/hello**. Trình duyệt hiện:

```text
Xin chào Spring Boot!
```

Bạn vừa viết xong một **endpoint**. Không có dòng nào gọi `new HelloController()`, cũng không có dòng nào gọi `hello()`. Spring Boot tự tìm thấy class nhờ nhãn `@RestController`, tự tạo object, và tự gọi phương thức khi có người vào đúng địa chỉ.

![Trình duyệt vào /hello, Tomcat nhận, Spring tìm phương thức có nhãn GetMapping /hello, chạy và trả chuỗi về](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/01-request-flow.png)

### 6.2. Nhận tham số

Muốn chào đúng tên người vào? Thêm một phương thức:

```java
@GetMapping("/greet")
public String greet(@RequestParam(defaultValue = "bạn") String name) {
    return "Chào " + name + "!";
}
```

(Nhớ `import org.springframework.web.bind.annotation.RequestParam;`. Trong IntelliJ, đặt con trỏ vào chữ đỏ rồi bấm `Alt + Enter`.)

| Vào địa chỉ | Kết quả |
| :--- | :--- |
| `/greet?name=An` | `Chào An!` |
| `/greet` | `Chào bạn!` |

Phần sau dấu `?` gọi là **tham số**. `@RequestParam` lấy giá trị của `name` rồi đưa vào biến cùng tên.

### 6.3. Trả về object

Ứng dụng thật ít khi trả về một câu chữ. Nó trả về **dữ liệu**. Hãy cho phương thức trả về một object:

```java
@GetMapping("/book")
public Book book() {
    return new Book(1, "Dế Mèn phiêu lưu ký", 45000);
}

record Book(int id, String title, int price) {}
```

(`record` là cách viết gọn một class chỉ để chứa dữ liệu, có từ Java 16. Đặt dòng này ngay trong `HelloController`, ngoài các phương thức.) Vào `/book`:

```json
{"id":1,"title":"Dế Mèn phiêu lưu ký","price":45000}
```

Spring Boot tự đổi object Java thành **JSON**, dạng dữ liệu mà mọi ngôn ngữ đều đọc được. [Bài 2](./02-http-and-json.md) sẽ nói kỹ về JSON.

---

## 7. Chuyện gì xảy ra lúc khởi động?

### 7.1. Ba nhãn gộp làm một

`@SpringBootApplication` thực ra là ba nhãn viết gọn:

| Nhãn | Việc |
| :--- | :--- |
| `@SpringBootConfiguration` | Đánh dấu đây là nơi chứa cấu hình |
| `@EnableAutoConfiguration` | Bật tính năng tự cấu hình (mục 2.2) |
| `@ComponentScan` | **Đi tìm** các class có dán nhãn như `@RestController` |

```mermaid
flowchart TD
    A["Chạy main"] --> B["SpringApplication.run"]
    B --> C["Quét các class trong package,<br/>tìm nhãn @RestController..."]
    C --> D["Nhìn thư viện đang có,<br/>tự cấu hình"]
    D --> E["Bật Tomcat ở cổng 8080"]
    E --> F["Started: đứng chờ yêu cầu"]
```

### 7.2. Bẫy package

`@ComponentScan` chỉ tìm trong **package chứa `DemoApplication` và các package con** của nó.

![Class nằm trong com.example.demo và package con thì được tìm thấy, nằm ở com.example.other thì không](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/01-package-scan.png)

| Class nằm ở | Có được tìm thấy? |
| :--- | :---: |
| `com.example.demo` | Có |
| `com.example.demo.controller` | Có |
| `com.example.other` | **Không** |

Đặt sai chỗ thì không có thông báo lỗi nào cả, chỉ là vào địa chỉ đó luôn ra 404. Quy tắc: **giữ `DemoApplication` ở package ngoài cùng, mọi thứ khác đặt bên trong**.

---

## 8. Cấu hình đầu tiên

Mở `src/main/resources/application.properties`:

```properties
spring.application.name=demo
server.port=9090
app.shop-name=Nha sach An
```

Khởi động lại, log báo Tomcat ở cổng **9090**. Mỗi dòng là một cặp `tên=giá trị`. Có những tên Spring Boot quy định sẵn (`server.port`), và có những tên bạn tự đặt (`app.shop-name`).

Lấy giá trị tự đặt ra dùng trong code bằng `@Value`:

```java
@Value("${app.shop-name}")
private String shopName;
```

(`import org.springframework.beans.factory.annotation.Value;`)

> [!CAUTION]
> Đừng viết mật khẩu thật vào file này rồi đẩy lên GitHub. Cách làm đúng là dùng biến môi trường, sẽ học ở bài về cấu hình.

**Đỡ phải khởi động lại bằng tay:** thêm dependency **Spring Boot DevTools** lúc tạo project. Mỗi khi bạn build lại (`Ctrl + F9` trong IntelliJ), nó tự khởi động lại ứng dụng rất nhanh.

---

## 9. Phiên bản và những tên gọi cũ

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Học Spring Boot trên mạng, bạn sẽ gặp nhiều bài viết cũ. Biết mấy điểm này thì không bị rối:

| Trong bài cũ | Ở Spring Boot 4 | Ghi chú |
| :--- | :--- | :--- |
| `spring-boot-starter-web` | `spring-boot-starter-webmvc` | Tên cũ còn dùng được nhưng đã bị đánh dấu là lỗi thời |
| `import javax.persistence...` | `import jakarta.persistence...` | Đổi từ Spring Boot 3. Thấy `javax` là bài viết rất cũ |
| `@RequestMapping(method = GET)` | `@GetMapping` | Cả hai đều chạy, cách sau gọn hơn |
| Java 8, Java 11 | Java 17 trở lên | Từ Spring Boot 3 |
| `WebSecurityConfigurerAdapter` | Không còn nữa | Bỏ từ Spring Security 6 |

**Nên học bản nào?** Bản mới nhất. Nhiều công ty vẫn chạy bản 3.x, nhưng các khái niệm trong khóa này (controller, service, repository, DI) giống nhau ở cả hai.

---

## 10. Đóng gói và mang đi

Ứng dụng của bạn đang chạy từ IntelliJ. Muốn đưa cho máy khác thì đóng gói:

```bash
./mvnw package
```

Trong thư mục `target` có file `demo-0.0.1-SNAPSHOT.jar`, khoảng vài chục MB. File này chứa **tất cả**: code của bạn, mọi thư viện, và cả Tomcat. Máy khác chỉ cần có Java:

```bash
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

![Một file jar chứa code của bạn, các thư viện và Tomcat, máy nào có Java cũng chạy được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/01-fat-jar.png)

Đó cũng là file mà bạn đưa vào Docker image ở [phần DevOps](../../devops/docker/03-images-and-dockerfile.md#11-áp-dụng-cho-spring-boot).

---

## 11. Đoán kết quả

### 11.1. Vào địa chỉ nào?

```java
@RestController
public class MenuController {
    @GetMapping("/menu")
    public String menu() {
        return "Cà phê sữa";
    }
}
```

`application.properties` có dòng `server.port=8081`. Muốn thấy chữ "Cà phê sữa" thì vào địa chỉ nào?

<details>
<summary><b>Xem đáp án</b></summary>

`http://localhost:8081/menu`. Cổng lấy từ file cấu hình, đường dẫn lấy từ `@GetMapping`. Tên class và tên phương thức không ảnh hưởng gì tới địa chỉ.

</details>

### 11.2. Vì sao 404?

Bạn tạo `HelloController` trong package `com.example.controller`, còn `DemoApplication` ở `com.example.demo`. Chạy không báo lỗi, nhưng `/hello` ra 404. Vì sao?

<details>
<summary><b>Xem đáp án</b></summary>

`com.example.controller` không nằm trong `com.example.demo`, nên Spring không quét tới. Chuyển thành `com.example.demo.controller` là được.

</details>

### 11.3. Trả về cái gì?

```java
@GetMapping("/numbers")
public List<Integer> numbers() {
    return List.of(1, 2, 3);
}
```

Trình duyệt hiện gì?

<details>
<summary><b>Xem đáp án</b></summary>

`[1,2,3]`. Danh sách Java được đổi thành mảng JSON, giống như object được đổi thành JSON ở mục 6.3.

</details>

---

## 12. Lỗi thường gặp

| # | Dấu hiệu | Nguyên nhân / Cách sửa |
| :---: | :--- | :--- |
| 1 | `Web server failed to start. Port 8080 was already in use.` | Ứng dụng cũ chưa tắt, hoặc chương trình khác giữ cổng. Tắt nó, hoặc đổi `server.port` |
| 2 | Vào trang ra 404 | Gõ sai đường dẫn, thiếu `@RestController`, hoặc class nằm ngoài package được quét |
| 3 | Sửa code mà trang không đổi | Chưa khởi động lại |
| 4 | Code đỏ hết ngay khi mở project | Maven chưa tải xong, hoặc mở nhầm thư mục cha. Phải mở thư mục có `pom.xml` |
| 5 | `release version 21 not supported` | JDK đang dùng cũ hơn `java.version`. Vào **File**, **Project Structure**, chọn lại JDK |
| 6 | Chạy xong tự tắt ngay, không có dòng Tomcat | Quên thêm Spring Web, nên nó không phải ứng dụng web |
| 7 | Dùng `@Controller` thay vì `@RestController` và gặp lỗi khi trả chuỗi | `@Controller` hiểu chuỗi trả về là **tên trang HTML**. Trả dữ liệu thì dùng `@RestController` |
| 8 | Tiếng Việt trong `application.properties` bị lỗi chữ | File `.properties` được đọc bằng bảng mã cũ ISO-8859-1, không phải UTF-8. Viết không dấu, hoặc dùng `application.yaml` |
| 9 | `Ambiguous mapping` | Hai phương thức cùng khai báo một địa chỉ |

**Mẹo đọc lỗi:** khi khởi động thất bại, Spring Boot thường in một khung có tiêu đề `APPLICATION FAILED TO START`, gồm **Description** (chuyện gì) và **Action** (nên làm gì). Hãy tìm khung đó trước, đừng hoảng vì hàng trăm dòng đỏ.

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - **Backend** nhận yêu cầu, xử lý, trả dữ liệu. **Spring Boot** giúp viết backend bằng Java với rất ít cấu hình.
> - Spring là đồ nghề, Spring Boot lắp sẵn đồ nghề: **starter**, **tự cấu hình**, **server có sẵn**.
> - Tạo project ở **start.spring.io**, mở bằng IntelliJ, chạy hàm `main`.
> - `@RestController` đánh dấu class nhận yêu cầu, `@GetMapping("/...")` gắn địa chỉ cho phương thức.
> - Trả về object thì Spring Boot tự đổi thành **JSON**.
> - Mọi class phải nằm trong package của `DemoApplication` hoặc package con.
> - Đóng gói bằng `./mvnw package`, chạy bằng `java -jar`.

| Muốn | Làm |
| :--- | :--- |
| Chạy ứng dụng | Nút Run, hoặc `./mvnw spring-boot:run` |
| Đổi cổng | `server.port=9090` |
| Thêm thư viện | Khai báo trong `pom.xml`, rồi tải lại Maven |
| Lấy tham số `?name=An` | `@RequestParam String name` |
| Đóng gói | `./mvnw package` |

**Trả lời phỏng vấn trong 30 giây:** *"Spring Boot xây trên Spring Framework, giúp tạo ứng dụng chạy được ngay mà ít phải cấu hình. Nó có ba điểm chính: starter gom các thư viện hợp phiên bản với nhau, auto-configuration tự cấu hình dựa trên thư viện có trong project, và server nhúng nên chỉ cần chạy file jar. Annotation @SpringBootApplication gộp ba việc: đánh dấu lớp cấu hình, bật tự cấu hình, và quét các component trong package."*

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** làm trên chính project `demo`. Tạo một controller mới cho mỗi bài. Bí quá 10 phút thì mở gợi ý.

### 14.1. Dễ: Giới thiệu bản thân

Viết ba địa chỉ: `/me` trả về tên bạn, `/me/age` trả về tuổi, `/me/hobbies` trả về danh sách ba sở thích.

<details>
<summary><b>Gợi ý</b></summary>

Kiểu trả về có thể là `String`, `int`, `List<String>`. Mỗi địa chỉ là một phương thức có `@GetMapping` riêng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import java.util.List;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/me")                  // phần đầu chung cho mọi địa chỉ trong class
public class MeController {

    @GetMapping
    public String name() {
        return "Nguyễn Văn An";
    }

    @GetMapping("/age")
    public int age() {
        return 20;
    }

    @GetMapping("/hobbies")
    public List<String> hobbies() {
        return List.of("đọc sách", "đá bóng", "lập trình");
    }
}
```

`@RequestMapping("/me")` đặt trên class để khỏi viết lại `/me` ba lần.

</details>

### 14.2. Vừa: Máy tính

Viết `/calc/add?a=3&b=5` trả về `8`. Thử tiếp: thiếu `b` thì sao? Gõ `b=abc` thì sao?

<details>
<summary><b>Gợi ý</b></summary>

`@RequestParam` dùng được với kiểu `int`, Spring tự đổi chữ thành số. Hai tham số nối nhau bằng dấu `&`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
@RestController
@RequestMapping("/calc")
public class CalcController {

    @GetMapping("/add")
    public int add(@RequestParam int a, @RequestParam int b) {
        return a + b;
    }
}
```

- Thiếu `b`: Spring trả về lỗi **400**, vì `@RequestParam` mặc định là **bắt buộc**. Muốn cho phép bỏ trống thì thêm `defaultValue = "0"`.
- `b=abc`: cũng lỗi **400**, vì không đổi được thành số.

Mã 400 nghĩa là "người gọi gửi sai". Bạn không phải viết dòng kiểm tra nào, Spring đã làm giúp.

</details>

### 14.3. Khó: Tìm sách

Có sẵn danh sách 4 cuốn sách (`id`, `title`, `price`) trong một biến. Viết `/books` trả về tất cả, và `/books?maxPrice=50000` chỉ trả về sách có giá không quá 50000. Chỉ dùng **một** phương thức.

<details>
<summary><b>Gợi ý</b></summary>

Tham số không bắt buộc: `@RequestParam(required = false) Integer maxPrice`. Phải là `Integer` chứ không phải `int`, vì khi vắng mặt nó sẽ là `null`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
@RestController
public class BookController {

    record Book(int id, String title, int price) {}

    private final List<Book> books = List.of(
            new Book(1, "Dế Mèn phiêu lưu ký", 45000),
            new Book(2, "Tắt đèn", 38000),
            new Book(3, "Số đỏ", 62000),
            new Book(4, "Lão Hạc", 30000));

    @GetMapping("/books")
    public List<Book> findBooks(@RequestParam(required = false) Integer maxPrice) {
        if (maxPrice == null) {
            return books;
        }
        return books.stream()
                .filter(book -> book.price() <= maxPrice)
                .toList();
    }
}
```

Viết `int maxPrice` cùng `required = false` thì khi thiếu tham số sẽ bị lỗi, vì kiểu `int` không chứa được `null`.

Nhìn lại class này: nó vừa giữ dữ liệu, vừa lọc, vừa nhận yêu cầu. Ứng dụng nhỏ thì được, lớn lên sẽ rất rối. Tách ba việc đó ra là nội dung của các bài sau.

</details>

---

## 15. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Backend làm ba việc chính nào?</summary>

Nhận yêu cầu, xử lý (kiểm tra, tính toán, đọc ghi database), và trả dữ liệu về.

</details>

<details>
<summary><b>Câu 2:</b> Spring Boot là gì?</summary>

Là framework xây trên Spring, giúp tạo ứng dụng Java chạy được ngay với rất ít cấu hình.

</details>

<details>
<summary><b>Câu 3:</b> Spring và Spring Boot khác nhau thế nào?</summary>

Spring là bộ công cụ phải tự lắp ráp và cấu hình. Spring Boot lắp sẵn các bộ phận đó theo cách đa số dự án cần.

</details>

<details>
<summary><b>Câu 4:</b> Starter là gì?</summary>

Là một gói gom các thư viện hay dùng chung, với phiên bản đã hợp nhau.

</details>

<details>
<summary><b>Câu 5:</b> Auto-configuration hoạt động dựa vào đâu?</summary>

Dựa vào các thư viện có trong project. Ví dụ thấy thư viện web thì tự bật Tomcat.

</details>

<details>
<summary><b>Câu 6:</b> Bạn tự cấu hình khác với mặc định thì Spring Boot theo ai?</summary>

Theo cấu hình của bạn. Ví dụ mặc định là cổng 8080, bạn ghi `server.port=9090` thì nó dùng 9090. Phần nào bạn không nói tới thì vẫn giữ mặc định.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao không cần cài Tomcat riêng?</summary>

Tomcat được nhúng sẵn bên trong ứng dụng. Vì vậy chỉ cần chạy hàm `main` là có một máy chủ web. Ngày trước phải cài Tomcat lên máy rồi chép file `.war` vào.

</details>

### Tạo project

<details>
<summary><b>Câu 8:</b> Trang chính thức để sinh project Spring Boot là gì?</summary>

`start.spring.io`, còn gọi là Spring Initializr. Chọn vài ô, bấm Generate là tải về một project chạy được ngay. IntelliJ bản trả phí có sẵn màn hình tương tự.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không nên chọn bản có chữ <code>SNAPSHOT</code> hay <code>RC</code>?</summary>

Đó là bản thử nghiệm, chưa phát hành chính thức. Chúng có thể còn lỗi và thay đổi bất ngờ. Hãy chọn bản chỉ có số, không có chữ nào đi kèm.

</details>

<details>
<summary><b>Câu 10:</b> Muốn làm web thì thêm dependency nào trên start.spring.io?</summary>

Spring Web. Nó kéo theo Tomcat, Spring MVC và Jackson, đủ để viết API trả về JSON.

</details>

<details>
<summary><b>Câu 11:</b> <code>pom.xml</code> dùng để làm gì?</summary>

Khai báo thông tin project và danh sách thư viện để Maven tải về.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao các starter trong <code>pom.xml</code> không cần ghi phiên bản?</summary>

Phiên bản đã được quy định trong `spring-boot-starter-parent`.

</details>

<details>
<summary><b>Câu 13:</b> <code>mvnw</code> là gì?</summary>

Maven Wrapper: Maven kèm theo project, tự tải đúng phiên bản nên không cần cài Maven.

</details>

<details>
<summary><b>Câu 14:</b> File cấu hình của ứng dụng nằm ở đâu?</summary>

`src/main/resources/application.properties`. Đổi file này xong phải khởi động lại ứng dụng thì mới có tác dụng.

</details>

### Chạy và viết code

<details>
<summary><b>Câu 15:</b> Dòng log nào cho biết ứng dụng đã khởi động xong?</summary>

Dòng có chữ `Started DemoApplication in ... seconds`. Chưa thấy dòng này thì đừng vội mở trình duyệt. Thấy `APPLICATION FAILED TO START` thì đọc phần `Description` ngay bên dưới.

</details>

<details>
<summary><b>Câu 16:</b> Vừa chạy project mới, vào <code>localhost:8080</code> ra 404. Có phải lỗi không?</summary>

Không. Ứng dụng đã chạy, chỉ là chưa có trang nào ở địa chỉ đó.

</details>

<details>
<summary><b>Câu 17:</b> <code>@RestController</code> có tác dụng gì?</summary>

Đánh dấu class nhận yêu cầu từ web, và kết quả trả về được gửi thẳng cho người gọi.

</details>

<details>
<summary><b>Câu 18:</b> <code>@GetMapping("/hello")</code> nghĩa là gì?</summary>

Khi có yêu cầu GET tới `/hello` thì chạy phương thức này. Gõ địa chỉ trên trình duyệt chính là gửi một yêu cầu GET. Còn gửi POST tới đó thì nhận mã 405.

</details>

<details>
<summary><b>Câu 19:</b> Lấy giá trị <code>name</code> trong <code>/greet?name=An</code> bằng cách nào?</summary>

Dùng `@RequestParam String name` trong tham số của phương thức.

</details>

<details>
<summary><b>Câu 20:</b> Phương thức trả về một object thì trình duyệt nhận được gì?</summary>

Dữ liệu JSON, do Spring Boot tự chuyển đổi. Tên thuộc tính của object thành tên khóa trong JSON. Danh sách thì thành mảng `[...]`.

</details>

<details>
<summary><b>Câu 21:</b> <code>@RestController</code> khác <code>@Controller</code> ở điểm nào khi trả về chuỗi?</summary>

`@RestController` gửi nguyên chuỗi. `@Controller` hiểu chuỗi đó là tên trang HTML.

</details>

<details>
<summary><b>Câu 22:</b> <code>@RequestMapping</code> đặt trên class để làm gì?</summary>

Khai báo phần đầu chung cho mọi địa chỉ trong class. Nhờ vậy không phải gõ lại `/api/books` ở từng phương thức, và muốn đổi thì chỉ sửa một chỗ.

</details>

### Bên trong

<details>
<summary><b>Câu 23:</b> <code>@SpringBootApplication</code> gộp ba nhãn nào?</summary>

`@SpringBootConfiguration`, `@EnableAutoConfiguration` và `@ComponentScan`.

</details>

<details>
<summary><b>Câu 24:</b> Spring Boot tìm các class có nhãn trong phạm vi nào?</summary>

Trong package chứa class có `@SpringBootApplication` và các package con.

</details>

<details>
<summary><b>Câu 25:</b> Controller đặt ngoài phạm vi quét thì có báo lỗi không?</summary>

Không báo lỗi, chỉ là địa chỉ của nó luôn ra 404. Đây là lý do nó khó tìm. Hãy kiểm tra dòng `package` ở đầu file: nó phải bắt đầu giống package của class có `main`.

</details>

<details>
<summary><b>Câu 26:</b> Đổi cổng của ứng dụng bằng cách nào?</summary>

Thêm `server.port=9090` vào `application.properties`. Hoặc đặt lúc chạy: `java -jar app.jar --server.port=9090`, không cần sửa file.

</details>

### Đóng gói và lỗi

<details>
<summary><b>Câu 27:</b> File <code>.jar</code> do Spring Boot đóng gói chứa những gì?</summary>

Code của bạn, mọi thư viện và cả Tomcat, nên chỉ cần Java là chạy được.

</details>

<details>
<summary><b>Câu 28:</b> Lệnh nào đóng gói, lệnh nào chạy file đã đóng gói?</summary>

`./mvnw package` rồi `java -jar target/demo-0.0.1-SNAPSHOT.jar`.

</details>

<details>
<summary><b>Câu 29:</b> <code>Port 8080 was already in use</code> sửa thế nào?</summary>

Tắt chương trình đang giữ cổng 8080, hoặc đổi `server.port`.

</details>

<details>
<summary><b>Câu 30:</b> Thấy <code>import javax.persistence</code> trong bài hướng dẫn thì hiểu gì?</summary>

Đó là bài cho phiên bản cũ. Từ Spring Boot 3 trở đi dùng `jakarta`.

</details>

---

| [« Phần DevOps: Docker](../../devops/docker/09-deployment-and-ci-cd.md) | [Về đầu trang](#bài-1-làm-quen-với-spring-boot-spring-boot-overview) | [Bài 2: HTTP, REST và JSON »](./02-http-and-json.md) |
| :--- | :---: | ---: |
