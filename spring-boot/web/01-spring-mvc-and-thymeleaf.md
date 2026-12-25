# Bài 1: Trang web với Spring MVC (Thymeleaf)

> **Spring Boot · Web · Bài 1/4**
>
> Phần căn bản dạy bạn trả về **JSON** cho ứng dụng khác đọc. Bài này trả về **HTML** cho con người đọc: danh sách, trang chi tiết, menu dùng chung, tiếng Việt và tiếng Anh. Không cần React, chỉ cần Spring Boot và **Thymeleaf**.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt `@Controller` với `@RestController`
- [x] Đưa dữ liệu ra trang bằng `Model` và các thuộc tính `th:`
- [x] Tách phần đầu trang, menu, chân trang dùng chung
- [x] Phục vụ CSS, ảnh; làm trang báo lỗi riêng
- [x] Làm trang hai ngôn ngữ và tránh lỗ hổng XSS

**Bản đồ bài học:**

```mermaid
mindmap
  root((Spring MVC và Thymeleaf))
    Đường đi
      Controller
      Model
      View
    Thymeleaf
      th text
      th each
      th if
      th href
    Dùng chung
      Fragment
      Bố cục
      CSS và ảnh
    Hoàn thiện
      Trang lỗi
      Đa ngôn ngữ
      Chống XSS
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở trang, bấm chuột phải chọn **Xem nguồn trang**. Bạn sẽ thấy HTML thường, không còn dấu vết `th:`. Mọi việc đã xong ở máy chủ.
> 2. Khi dạy, mở thẳng file `.html` bằng trình duyệt (không chạy Spring). Trang vẫn hiện với dữ liệu mẫu. Đó là điểm hay của Thymeleaf.
> 3. Thêm từng thuộc tính một, tải lại trang, nhìn sự khác nhau.

> [!NOTE]
> **Kiến thức cần có trước:** [REST controller](../basics/04-rest-controller.md), HTML căn bản (thẻ `h1`, `table`, `a`).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-webmvc` và `spring-boot-starter-thymeleaf`. File HTML đặt trong `src/main/resources/templates`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Trang đầu tiên](#1-trang-đầu-tiên)
2. [Những thuộc tính th: hay dùng](#2-những-thuộc-tính-th-hay-dùng)
3. [Dùng chung đầu trang và chân trang](#3-dùng-chung-đầu-trang-và-chân-trang)
4. [Trang báo lỗi riêng](#4-trang-báo-lỗi-riêng)
5. [Hai ngôn ngữ](#5-hai-ngôn-ngữ)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm in thiệp của cô Lan có một ngăn đầy **thiệp in sẵn**. Trên thiệp đã có hoa văn, khung viền, lời chúc. Chỉ chừa vài chỗ trống: "Thân mời ________", "vào lúc ________".

Khách đặt 200 thiệp, đưa cho cô một danh sách tên. Cô nhân viên cầm danh sách, lấy từng thiệp in sẵn, **điền tên vào chỗ trống**. Người nhận chỉ thấy một tấm thiệp đẹp ghi đúng tên mình. Họ không biết phía sau có một mẫu chung.

Muốn đổi màu hoa văn? Sửa **một** bản mẫu, 200 thiệp đổi theo.

Có lần cô nhân viên mới viết tay lại từ đầu cả 200 thiệp, vừa mệt vừa sai chính tả. Cô Lan chỉ cười: "Mẫu ra mẫu, tên ra tên. Đừng trộn vào nhau".

![Thiệp in sẵn có chỗ trống, danh sách tên, và tấm thiệp hoàn chỉnh](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-web/01-story.png)

Đối chiếu sang Spring MVC:

- Danh sách tên là **Model**.
- Thiệp in sẵn là **View**, tức file HTML có chỗ trống `th:text`.
- Người lấy danh sách và chọn mẫu là **Controller**.
- Tấm thiệp hoàn chỉnh là HTML gửi về trình duyệt.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **MVC** | Tách dữ liệu, giao diện và người điều phối | Danh sách tên, thiệp mẫu, cô nhân viên |
| **Template** | File HTML có chỗ trống | Thiệp in sẵn |
| **Thymeleaf** | Công cụ điền dữ liệu vào template | Cây bút của cô nhân viên |
| **Fragment** | Mẩu HTML dùng lại ở nhiều trang | Con dấu của tiệm |
| **Render** | Ghép dữ liệu vào mẫu, ra HTML | Viết xong tấm thiệp |
| **SSR** | HTML được làm xong ở máy chủ | Thiệp giao tận tay, mở ra là đọc |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết trang danh sách, trang chi tiết, menu dùng chung |
| **Lần hai** | 4, 5 | Có trang lỗi đẹp, trang hai ngôn ngữ |
| **Khi ôn phỏng vấn** | 6 | Trả lời về ViewResolver, XSS, SSR so với React |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Trang đầu tiên

```java
// Course.java
package com.example.demo;

import java.time.LocalDate;

public record Course(Long id, String title, int fee, boolean open, LocalDate startDate) { }
```

```java
// CourseService.java
package com.example.demo;

import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.util.List;
import java.util.Optional;

@Service
public class CourseService {

    private final List<Course> courses = List.of(
            new Course(1L, "Toán 9", 800_000, true, LocalDate.of(2026, 9, 5)),
            new Course(2L, "Lý 9", 600_000, false, LocalDate.of(2026, 9, 7)),
            new Course(3L, "IELTS <cấp tốc>", 2_500_000, true, LocalDate.of(2026, 10, 1)));

    public List<Course> findAll() { return courses; }

    public Optional<Course> find(Long id) {
        return courses.stream().filter(course -> course.id().equals(id)).findFirst();
    }
}
```

```java
// CourseController.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.server.ResponseStatusException;

@Controller                                             // không phải @RestController
@RequestMapping("/courses")
public class CourseController {

    private final CourseService courses;
    public CourseController(CourseService courses) { this.courses = courses; }

    @GetMapping
    public String list(Model model) {
        model.addAttribute("courses", courses.findAll());   // danh sách tên
        return "courses/list";                              // chọn mẫu: templates/courses/list.html
    }

    @GetMapping("/{id}")
    public String detail(@PathVariable Long id, Model model) {
        Course course = courses.find(id)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
        model.addAttribute("course", course);
        return "courses/detail";
    }
}
```

```html
<!-- templates/courses/list.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<head><title>Khóa học</title></head>
<body>
<h1>Khóa học</h1>
<ul>
    <li th:each="course : ${courses}">
        <a th:href="@{/courses/{id}(id=${course.id})}" th:text="${course.title}">Tên mẫu</a>
    </li>
</ul>
</body>
</html>
```

```html
<!-- templates/courses/detail.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<head><title th:text="${course.title}">Khóa học</title></head>
<body>
<h1 th:text="${course.title}">Tên mẫu</h1>
<p>Khai giảng: <span th:text="${#temporals.format(course.startDate, 'dd/MM/yyyy')}">01/01/2026</span></p>
<p>Học phí: <span th:text="${#numbers.formatDecimal(course.fee, 1, 'POINT', 0, 'POINT')}">0</span> đ</p>
<p th:if="${course.open}">Đang nhận học viên</p>
<p th:unless="${course.open}">Đã đủ chỗ</p>
</body>
</html>
```

```console
$ curl localhost:8080/courses
<!DOCTYPE html>
<html lang="vi">
<head><title>Khóa học</title></head>
<body>
<h1>Khóa học</h1>
<ul>
    <li>
        <a href="/courses/1">Toán 9</a>
    </li>
    <li>
        <a href="/courses/2">Lý 9</a>
    </li>
    <li>
        <a href="/courses/3">IELTS &lt;cấp tốc&gt;</a>
    </li>
</ul>
</body>
</html>
$ curl localhost:8080/courses/2
<!DOCTYPE html>
<html lang="vi">
<head><title>Lý 9</title></head>
<body>
<h1>Lý 9</h1>
<p>Khai giảng: <span>07/09/2026</span></p>
<p>Học phí: <span>600.000</span> đ</p>

<p>Đã đủ chỗ</p>
</body>
</html>
```

Đường đi của một request:

```mermaid
sequenceDiagram
    participant B as Trình duyệt
    participant D as DispatcherServlet
    participant C as CourseController
    participant V as Thymeleaf
    B->>D: GET /courses
    D->>C: gọi list(model)
    C-->>D: trả về "courses/list"
    D->>V: mẫu "courses/list" và dữ liệu trong model
    V-->>B: HTML hoàn chỉnh
```

**`@Controller` và `@RestController`** khác nhau đúng một điểm. Với `@Controller`, chuỗi trả về là **tên của template**. Với `@RestController`, chuỗi trả về là **nội dung** gửi thẳng cho người dùng.

---

## 2. Những thuộc tính `th:` hay dùng

Thymeleaf đọc các thuộc tính `th:`, làm việc của nó, rồi **xóa chúng đi**. Chữ có sẵn trong thẻ ("Tên mẫu") chỉ hiện khi mở file trực tiếp.

| Thuộc tính | Việc làm | Ví dụ |
| :--- | :--- | :--- |
| `th:text` | Thay nội dung thẻ | `th:text="${course.title}"` |
| `th:each` | Lặp thẻ | `th:each="course, i : ${courses}"` |
| `th:if`, `th:unless` | Hiện thẻ khi đúng, khi sai | `th:if="${course.open}"` |
| `th:href`, `th:src` | Tạo đường dẫn | `th:href="@{/courses/{id}(id=${course.id})}"` |
| `th:classappend` | Thêm class CSS | `th:classappend="${course.open} ? 'open' : 'full'"` |
| `th:value`, `th:field` | Ô nhập liệu | [Bài 2](./02-forms-and-validation.md) |

Bốn kiểu biểu thức:

| Viết | Nghĩa |
| :--- | :--- |
| `${course.title}` | Lấy dữ liệu từ model |
| `@{/courses(page=2)}` | Đường dẫn, tự thêm tiền tố ứng dụng và tham số `?page=2` |
| `#{menu.home}` | Câu chữ theo ngôn ngữ (mục 5) |
| `~{fragments :: header}` | Một mẩu HTML dùng chung (mục 3) |

Ví dụ bảng có số thứ tự, định dạng tiền và trường hợp danh sách rỗng:

```html
<!-- templates/courses/list.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<body>
<p th:if="${#lists.isEmpty(courses)}">Chưa có khóa học nào.</p>
<table th:unless="${#lists.isEmpty(courses)}">
    <tr th:each="course, i : ${courses}" th:classappend="${course.open} ? 'open' : 'full'">
        <td th:text="${i.count}">1</td>
        <td th:text="${course.title}">Toán 9</td>
        <td th:text="|${#numbers.formatDecimal(course.fee, 1, 'POINT', 0, 'POINT')} đ|">800.000 đ</td>
    </tr>
</table>
</body>
</html>
```

```console
$ curl localhost:8080/courses
<table>
    <tr class="open">
        <td>1</td>
        <td>Toán 9</td>
        <td>800.000 đ</td>
    </tr>
    <tr class="full">
        <td>2</td>
        <td>Lý 9</td>
        <td>600.000 đ</td>
    </tr>
    <tr class="open">
        <td>3</td>
        <td>IELTS &lt;cấp tốc&gt;</td>
        <td>2.500.000 đ</td>
    </tr>
</table>
```

- `i.count` đếm từ 1, `i.index` đếm từ 0, `i.last` là dòng cuối.
- Dấu `|...|` ghép chữ với dữ liệu, khỏi phải cộng chuỗi.
- Tên khóa `IELTS <cấp tốc>` được đổi thành `&lt;cấp tốc&gt;`. Đó là lớp bảo vệ quan trọng, xem mục 6.2.

---

## 3. Dùng chung đầu trang và chân trang

Mười trang cùng một menu. Đổi tên một mục mà phải sửa mười file thì sớm muộn cũng sót. **Fragment** là mẩu HTML đặt tên được, chỗ nào cần thì gọi.

Cách hay nhất là làm **một bố cục** nhận nội dung như nhận tham số:

```html
<!-- templates/layout.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org" th:fragment="page(title, content)">
<head>
    <title th:text="|${title} · Sao Mai|">Sao Mai</title>
    <link rel="stylesheet" th:href="@{/css/style.css}">
</head>
<body>
<nav><a th:href="@{/}">Trang chủ</a> <a th:href="@{/courses}">Khóa học</a></nav>
<main th:replace="${content}">Nội dung từng trang</main>
<footer>Trung tâm Sao Mai</footer>
</body>
</html>
```

```html
<!-- templates/home.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org"
      th:replace="~{layout :: page('Trang chủ', ~{::main})}">
<body>
<main>
    <h1>Chào mừng bạn</h1>
</main>
</body>
</html>
```

```java
// HomeController.java
package com.example.demo;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class HomeController {
    @GetMapping("/")
    public String home() { return "home"; }
}
```

```css
/* static/css/style.css */
nav a { margin-right: 12px; }
```

```console
$ curl localhost:8080/
<!DOCTYPE html>
<html lang="vi">
<head>
    <title>Trang chủ · Sao Mai</title>
    <link rel="stylesheet" href="/css/style.css">
</head>
<body>
<nav><a href="/">Trang chủ</a> <a href="/courses">Khóa học</a></nav>
<main>
    <h1>Chào mừng bạn</h1>
</main>
<footer>Trung tâm Sao Mai</footer>
</body>
</html>
$ curl -sI localhost:8080/css/style.css
HTTP/1.1 200
Content-Type: text/css
```

Đọc `~{layout :: page('Trang chủ', ~{::main})}` từ trong ra ngoài: "Lấy thẻ `main` của **trang này**, đưa vào mẩu `page` của file `layout`". Mỗi trang chỉ còn viết phần riêng của nó.

**File tĩnh** (CSS, JavaScript, ảnh) đặt trong `src/main/resources/static`. Đường dẫn không có chữ `static`: file `static/css/style.css` có địa chỉ `/css/style.css`.

---

## 4. Trang báo lỗi riêng

Mặc định Spring Boot hiện trang trắng "Whitelabel Error Page". Đặt file vào thư mục `templates/error`, tên file là mã lỗi:

```html
<!-- templates/error/404.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<body>
<h1>Không tìm thấy trang</h1>
<p>Địa chỉ <code th:text="${path}">/x</code> không tồn tại.</p>
<a th:href="@{/}">Về trang chủ</a>
</body>
</html>
```

```html
<!-- templates/error/5xx.html -->
<!DOCTYPE html>
<html lang="vi"><body><h1>Hệ thống đang gặp sự cố</h1></body></html>
```

```java
// BrokenController.java
package com.example.demo;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class BrokenController {
    @GetMapping("/broken")
    public String broken() { throw new IllegalStateException("hỏng rồi"); }
}
```

```console
$ curl -H "Accept: text/html" localhost:8080/khong-co
<!DOCTYPE html>
<html lang="vi">
<body>
<h1>Không tìm thấy trang</h1>
<p>Địa chỉ <code>/khong-co</code> không tồn tại.</p>
<a href="/">Về trang chủ</a>
</body>
</html>
$ curl -H "Accept: text/html" localhost:8080/broken
<!DOCTYPE html>
<html lang="vi"><body><h1>Hệ thống đang gặp sự cố</h1></body></html>
$ curl localhost:8080/khong-co
{"timestamp":"2026-12-25T21:08:42.671Z","status":404,"error":"Not Found","path":"/khong-co"}
```

- `404.html` dùng cho đúng mã 404. `5xx.html` dùng cho mọi mã từ 500 tới 599.
- Trình duyệt xin `text/html` thì nhận trang HTML. Ứng dụng gọi API thì vẫn nhận JSON. Spring Boot tự phân biệt theo header `Accept`.
- Đừng hiện chi tiết ngoại lệ cho người dùng. Nó chỉ nên nằm trong log.

---

## 5. Hai ngôn ngữ

Tách câu chữ ra file, mỗi ngôn ngữ một file. Trong HTML chỉ ghi **mã** của câu:

```properties
# messages.properties
home.title=Chào mừng tới Sao Mai
home.count=Hiện có {0} khóa học
```

```properties
# messages_en.properties
home.title=Welcome to Sao Mai
home.count=We have {0} courses
```

```properties
# application.properties
spring.messages.fallback-to-system-locale=false
```

```html
<!-- templates/home.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<body>
<h1 th:text="#{home.title}">Tiêu đề</h1>
<p th:text="#{home.count(${total})}">Số khóa học</p>
</body>
</html>
```

```java
// WebConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.LocaleResolver;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
import org.springframework.web.servlet.i18n.CookieLocaleResolver;
import org.springframework.web.servlet.i18n.LocaleChangeInterceptor;

import java.util.Locale;

@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Bean
    LocaleResolver localeResolver() {                         // nhớ lựa chọn trong cookie
        CookieLocaleResolver resolver = new CookieLocaleResolver("lang");
        resolver.setDefaultLocale(Locale.of("vi"));
        return resolver;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        LocaleChangeInterceptor change = new LocaleChangeInterceptor();
        change.setParamName("lang");                          // bấm ?lang=en là đổi
        registry.addInterceptor(change);
    }
}
```

```java
// HomeController.java
package com.example.demo;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class HomeController {
    @GetMapping("/")
    public String home(Model model) {
        model.addAttribute("total", 12);
        return "home";
    }
}
```

```console
$ curl localhost:8080/
<h1>Chào mừng tới Sao Mai</h1>
<p>Hiện có 12 khóa học</p>
$ curl "localhost:8080/?lang=en"
<h1>Welcome to Sao Mai</h1>
<p>We have 12 courses</p>
$ curl -sI "localhost:8080/?lang=en"
Set-Cookie: lang=en; Path=/; SameSite=Lax
```

Lần đầu bấm `?lang=en`, máy chủ gửi về một cookie. Các trang sau tự hiện tiếng Anh. Các thông báo lỗi của Bean Validation cũng dùng chung mấy file này.

> [!NOTE]
> `messages.properties` là bản **mặc định**. Thiếu `messages_en.properties` hoặc thiếu một câu trong đó thì dùng câu ở bản mặc định, không báo lỗi. Hãy lưu file bằng UTF-8.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Từ chuỗi `"courses/list"` tới file HTML bằng cách nào?

**ViewResolver** ghép tiền tố và hậu tố: `classpath:/templates/` cộng `courses/list` cộng `.html`. Đổi được bằng `spring.thymeleaf.prefix` và `spring.thymeleaf.suffix`.

### 6.2. `th:text` và `th:utext`, XSS là gì?

Ai đó đăng ký với tên `<script>...</script>`. Nếu trang in nguyên văn, trình duyệt của người khác sẽ **chạy** đoạn mã đó, ví dụ lấy trộm cookie. Đó là **XSS**.

`th:text` đổi `<` thành `&lt;`, trình duyệt chỉ hiện chữ, không chạy. `th:utext` **không** đổi. Chỉ dùng `th:utext` với HTML do chính bạn viết, không bao giờ với dữ liệu người dùng nhập.

### 6.3. Dữ liệu nào trang nào cũng cần thì để đâu?

Trong một class `@ControllerAdvice`, viết phương thức gắn `@ModelAttribute`. Nó chạy trước mọi controller:

```java
@ControllerAdvice
public class CommonModel {
    @ModelAttribute("centerName")
    public String centerName() { return "Trung tâm Sao Mai"; }
}
```

### 6.4. Sửa HTML mà trang không đổi?

Thymeleaf nhớ template đã đọc. Lúc phát triển thì thêm `spring-boot-devtools`, nó tự tắt bộ nhớ đó, hoặc đặt `spring.thymeleaf.cache=false`.

### 6.5. Thymeleaf hay React?

![Khi nào dùng Thymeleaf, khi nào dùng React](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-web/01-choose.png)

| | Thymeleaf (máy chủ làm HTML) | React, Vue (trình duyệt làm HTML) |
| :--- | :--- | :--- |
| Dựng dự án | Một dự án | Hai dự án, phải có API |
| Lần đầu mở | Nhanh, máy tìm kiếm đọc được ngay | Phải tải JavaScript trước |
| Tương tác nhiều | Mỗi thao tác tải lại trang | Mượt |
| Hợp với | Trang quản trị, trang nội dung, form | Ứng dụng phức tạp như bảng kéo thả |

Hai thứ không loại trừ nhau. Nhiều dự án dùng Thymeleaf cho trang quản trị và React cho trang khách.

### 6.6. Trả JSON từ một `@Controller` được không?

Được. Gắn `@ResponseBody` lên phương thức đó. `@RestController` chính là `@Controller` cộng sẵn `@ResponseBody` cho mọi phương thức.

---

## 7. Đoán kết quả

### 7.1. Trình duyệt hiện gì?

```java
@RestController
public class PageController {
    @GetMapping("/")
    public String home() { return "home"; }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

Hiện đúng **chữ** `home`, không phải trang `home.html`. `@RestController` coi giá trị trả về là nội dung. Đổi thành `@Controller`.

</details>

### 7.2. In ra gì?

```html
<p th:text="${course.title}">Toán</p>
```

Trong model không có `course`.

<details>
<summary><b>Xem đáp án</b></summary>

**Lỗi 500**: `course` là `null` nên không lấy được `title`. Viết `${course?.title}` thì chỉ in ra rỗng. Dấu `?.` nghĩa là "nếu có thì lấy tiếp". Còn `${ten_khong_ton_tai}` đứng một mình thì không lỗi, chỉ in ra rỗng.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Hiện chữ `courses/list` thay vì trang | Dùng `@RestController` | `@Controller` |
| `Error resolving template [courses/list]` | Sai tên, sai thư mục, thiếu `.html` | Đặt đúng trong `templates/` |
| `Circular view path [courses]` | Tên view trùng địa chỉ, thiếu Thymeleaf | Thêm `spring-boot-starter-thymeleaf` |
| Trang hiện nhưng không có dữ liệu | Quên `model.addAttribute`, hoặc sai tên | So tên trong `${...}` với tên trong model |
| CSS không ăn | Đặt sai thư mục, hoặc viết `/static/css/...` | `static/css/x.css` gọi bằng `/css/x.css` |
| `Property or field 'x' cannot be found` | Sai tên trường, thiếu getter | Kiểm tra class, record |
| Tiếng Việt thành ký tự lạ | File không lưu UTF-8 | Đổi bảng mã của file |

---

## 9. Tóm tắt nhanh

- `@Controller` trả về **tên template**, dữ liệu đi qua `Model`.
- `th:text`, `th:each`, `th:if`, `th:href="@{...}"` là bốn thứ dùng hằng ngày.
- Bố cục chung: `th:fragment="page(title, content)"` và `th:replace`.
- File tĩnh trong `static/`, trang lỗi trong `templates/error/`.
- Hai ngôn ngữ: `messages.properties`, `messages_en.properties`, `#{ma.cau}`.
- Luôn dùng `th:text` cho dữ liệu người dùng. `th:utext` mở cửa cho XSS.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Viết thuộc tính

Có `student` với `name`, `score`. Viết thẻ: a) hiện tên b) chỉ hiện "Đậu" khi điểm từ 5 c) đường dẫn tới `/students/{id}/edit`

<details>
<summary><b>Xem đáp án</b></summary>

a) `<b th:text="${student.name}"></b>` b) `<span th:if="${student.score >= 5}">Đậu</span>` c) `<a th:href="@{/students/{id}/edit(id=${student.id})}">Sửa</a>`

</details>

### 10.2. Vừa: Bảng điểm

Hiện bảng điểm có số thứ tự, tên, điểm, xếp loại. Từ 8 là "Giỏi", từ 5 là "Đạt", còn lại "Chưa đạt". Xếp loại nên viết ở đâu: trong HTML hay trong Java?

<details>
<summary><b>Gợi ý</b></summary>

`th:switch` viết được, nhưng thử nghĩ: mai mốt xuất ra Excel cũng cần xếp loại thì sao?

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// Student.java
package com.example.demo;

public record Student(String name, double score) {
    public String getRank() { return score >= 8 ? "Giỏi" : score >= 5 ? "Đạt" : "Chưa đạt"; }
}
```

```java
// ScoreController.java
package com.example.demo;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

import java.util.List;

@Controller
public class ScoreController {
    @GetMapping("/scores")
    public String scores(Model model) {
        model.addAttribute("students", List.of(new Student("An", 9), new Student("Chi", 6.5), new Student("Lan", 4)));
        return "scores";
    }
}
```

```html
<!-- templates/scores.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<body>
<table>
    <tr th:each="student, i : ${students}">
        <td th:text="${i.count}"></td><td th:text="${student.name}"></td>
        <td th:text="${student.score}"></td><td th:text="${student.rank}"></td>
    </tr>
</table>
</body>
</html>
```

```console
$ curl localhost:8080/scores
<table>
    <tr>
        <td>1</td><td>An</td>
        <td>9.0</td><td>Giỏi</td>
    </tr>
    <tr>
        <td>2</td><td>Chi</td>
        <td>6.5</td><td>Đạt</td>
    </tr>
    <tr>
        <td>3</td><td>Lan</td>
        <td>4.0</td><td>Chưa đạt</td>
    </tr>
</table>
```

Quy tắc xếp loại nằm trong **Java**, nên trang web, file Excel và API cùng dùng một chỗ. HTML chỉ lo hiển thị.

</details>

### 10.3. Khó: Phân trang

Làm thanh phân trang cho danh sách khóa học: hiện "Trước", các số trang, "Sau". Trang đang xem thì không bấm được. Dữ liệu là `Page<Course>` của Spring Data.

<details>
<summary><b>Gợi ý</b></summary>

`Page` có `number` (từ 0), `totalPages`, `hasPrevious()`, `hasNext()`. Dùng `#numbers.sequence(0, n)` để lặp số.

</details>

<details>
<summary><b>Lời giải</b></summary>

```html
<nav th:if="${page.totalPages > 1}">
    <a th:if="${page.hasPrevious()}" th:href="@{/courses(page=${page.number - 1})}">Trước</a>
    <span th:each="n : ${#numbers.sequence(0, page.totalPages - 1)}">
        <b th:if="${n == page.number}" th:text="${n + 1}">1</b>
        <a th:unless="${n == page.number}" th:href="@{/courses(page=${n})}" th:text="${n + 1}">2</a>
    </span>
    <a th:if="${page.hasNext()}" th:href="@{/courses(page=${page.number + 1})}">Sau</a>
</nav>
```

Đặt nó thành fragment `pager(page, url)` để mọi danh sách dùng chung.

</details>

---

## 11. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> MVC là gì?</summary>

Tách làm ba phần: Model giữ dữ liệu, View là giao diện, Controller điều phối.

</details>

<details>
<summary><b>Câu 2:</b> <code>@Controller</code> và <code>@RestController</code> khác nhau ở đâu?</summary>

Chuỗi trả về của `@Controller` là tên template, của `@RestController` là nội dung.

</details>

<details>
<summary><b>Câu 3:</b> Đưa dữ liệu từ controller ra trang bằng gì?</summary>

`Model`: `model.addAttribute("tên", giá trị)`.

</details>

<details>
<summary><b>Câu 4:</b> <code>return "courses/list"</code> tìm file nào?</summary>

`src/main/resources/templates/courses/list.html`.

</details>

<details>
<summary><b>Câu 5:</b> Thành phần nào đổi tên view thành file?</summary>

ViewResolver, bằng cách ghép tiền tố và hậu tố.

</details>

<details>
<summary><b>Câu 6:</b> SSR nghĩa là gì?</summary>

HTML được ghép xong ở máy chủ rồi mới gửi về trình duyệt.

</details>

### Thymeleaf

<details>
<summary><b>Câu 7:</b> <code>th:text</code> làm gì?</summary>

Thay nội dung của thẻ bằng dữ liệu, có đổi ký tự đặc biệt để an toàn.

</details>

<details>
<summary><b>Câu 8:</b> Lặp một danh sách bằng gì?</summary>

`th:each="item : ${items}"`.

</details>

<details>
<summary><b>Câu 9:</b> Lấy số thứ tự trong vòng lặp thế nào?</summary>

`th:each="item, i : ${items}"` rồi dùng `i.count` (từ 1) hoặc `i.index` (từ 0).

</details>

<details>
<summary><b>Câu 10:</b> Vì sao dùng <code>@{/courses}</code> thay vì viết thẳng <code>/courses</code>?</summary>

Tự thêm tiền tố của ứng dụng và ghép tham số đúng cách.

</details>

<details>
<summary><b>Câu 11:</b> <code>${...}</code>, <code>#{...}</code>, <code>~{...}</code> khác nhau gì?</summary>

Lần lượt là dữ liệu trong model, câu chữ theo ngôn ngữ, và fragment.

</details>

<details>
<summary><b>Câu 12:</b> <code>${course?.title}</code> có dấu <code>?.</code> để làm gì?</summary>

Nếu `course` là `null` thì trả về rỗng, không báo lỗi.

</details>

<details>
<summary><b>Câu 13:</b> Chữ nằm sẵn trong thẻ có <code>th:text</code> để làm gì?</summary>

Dữ liệu mẫu khi mở file HTML trực tiếp. Chạy thật thì bị thay.

</details>

<details>
<summary><b>Câu 14:</b> Trình duyệt có thấy thuộc tính <code>th:</code> không?</summary>

Không. Thymeleaf xóa chúng khi ghép xong.

</details>

### Dùng chung

<details>
<summary><b>Câu 15:</b> Fragment là gì?</summary>

Mẩu HTML đặt tên được, dùng lại ở nhiều trang.

</details>

<details>
<summary><b>Câu 16:</b> Làm bố cục chung bằng cách nào?</summary>

Một fragment nhận tham số, ví dụ `page(title, content)`, các trang dùng `th:replace` để đưa nội dung vào.

</details>

<details>
<summary><b>Câu 17:</b> File CSS đặt ở đâu và gọi bằng địa chỉ nào?</summary>

Đặt trong `static/css/`, gọi bằng `/css/...`, không có chữ `static`.

</details>

<details>
<summary><b>Câu 18:</b> Dữ liệu trang nào cũng cần thì đưa vào model ở đâu?</summary>

Phương thức `@ModelAttribute` trong class `@ControllerAdvice`.

</details>

<details>
<summary><b>Câu 19:</b> Làm trang 404 riêng thế nào?</summary>

Tạo file `templates/error/404.html`.

</details>

<details>
<summary><b>Câu 20:</b> <code>5xx.html</code> dùng cho những lỗi nào?</summary>

Mọi mã từ 500 tới 599 chưa có file riêng.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao cùng địa chỉ lỗi mà trình duyệt nhận HTML, curl nhận JSON?</summary>

Spring Boot chọn theo header `Accept` của request.

</details>

### Ngôn ngữ và an toàn

<details>
<summary><b>Câu 22:</b> Làm trang nhiều ngôn ngữ cần những file nào?</summary>

`messages.properties` cho mặc định và `messages_en.properties`, `messages_ja.properties` cho từng ngôn ngữ.

</details>

<details>
<summary><b>Câu 23:</b> <code>LocaleChangeInterceptor</code> làm gì?</summary>

Đổi ngôn ngữ khi địa chỉ có tham số như `?lang=en`.

</details>

<details>
<summary><b>Câu 24:</b> <code>CookieLocaleResolver</code> làm gì?</summary>

Nhớ ngôn ngữ đã chọn trong cookie.

</details>

<details>
<summary><b>Câu 25:</b> XSS là gì?</summary>

Kẻ xấu chèn mã JavaScript vào dữ liệu, mã đó chạy trong trình duyệt của người khác.

</details>

<details>
<summary><b>Câu 26:</b> <code>th:utext</code> nguy hiểm ở chỗ nào?</summary>

In nguyên HTML, không đổi ký tự đặc biệt. Dùng với dữ liệu người dùng là mở cửa cho XSS.

</details>

### Vận dụng

<details>
<summary><b>Câu 27:</b> Sửa template mà không thấy đổi, nguyên nhân thường gặp?</summary>

Thymeleaf đang nhớ bản cũ. Dùng devtools hoặc tắt `spring.thymeleaf.cache`.

</details>

<details>
<summary><b>Câu 28:</b> Quy tắc xếp loại học sinh nên viết trong HTML hay Java?</summary>

Java, để nhiều nơi dùng chung và kiểm thử được.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào chọn Thymeleaf thay vì React?</summary>

Trang quản trị, trang nội dung, form đơn giản, nhóm nhỏ, cần hiện nhanh và dễ được tìm thấy.

</details>

<details>
<summary><b>Câu 30:</b> Muốn một phương thức trong <code>@Controller</code> trả về JSON thì làm sao?</summary>

Gắn `@ResponseBody` lên phương thức đó.

</details>

---

| [« Data, bài 12: Spring Data REST](../data/12-spring-data-rest.md) | [Về đầu trang](#bài-1-trang-web-với-spring-mvc-thymeleaf) | [Bài 2: Form và kiểm tra dữ liệu »](./02-forms-and-validation.md) |
| :--- | :---: | ---: |
