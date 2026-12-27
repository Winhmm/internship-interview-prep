# Bài 5: Một ứng dụng nói nhiều thứ tiếng (Internationalization)

> **Spring Boot · Web · Bài 5/5**
>
> Khách Việt thấy "Họ tên không được để trống", khách Anh thấy "Name must not be blank", cùng một dòng code. Làm từ đầu thì mất một buổi. Để tới lúc có hai trăm câu chữ nằm rải rác trong code rồi mới làm thì mất một tháng.

**Sau bài này bạn sẽ nắm được:**

- [x] Đưa mọi câu chữ ra khỏi code, vào file theo từng ngôn ngữ
- [x] Biết khách dùng ngôn ngữ nào, và cho khách tự đổi
- [x] Dịch thông báo kiểm tra dữ liệu và thông báo lỗi của API
- [x] Hiện tiền, ngày tháng, số lượng đúng thói quen từng nơi
- [x] Tránh những cái bẫy chỉ lộ ra trên máy chủ

**Bản đồ bài học:**

```mermaid
mindmap
  root((Đa ngôn ngữ))
    File câu chữ
      messages.properties
      MessageSource
      Tham số
    Chọn ngôn ngữ
      Accept-Language
      Cookie
      Tham số lang
    Dùng ở đâu
      Trang web
      Kiểm tra dữ liệu
      Lỗi API
    Không chỉ là chữ
      Tiền và số
      Ngày giờ
      Số ít số nhiều
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Gọi cùng một địa chỉ hai lần, chỉ đổi `Accept-Language`. Thấy câu trả lời đổi theo là hiểu một nửa bài.
> 2. Khi dạy, mở một trang web quen thuộc, đổi ngôn ngữ, cho lớp liệt kê mọi thứ thay đổi. Không chỉ có chữ.
> 3. Ứng dụng chỉ có tiếng Việt cũng nên học mục 1 và 3: gom câu chữ về một chỗ, sửa chính tả khỏi tìm khắp code.

> [!NOTE]
> **Kiến thức cần có trước:** [Thymeleaf](./01-spring-mvc-and-thymeleaf.md), [Form và kiểm tra dữ liệu](./02-forms-and-validation.md), [Xử lý lỗi](../basics/12-validation-and-error-handling.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-webmvc`, `spring-boot-starter-validation`, và `spring-boot-starter-thymeleaf` cho mục 5.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Gom câu chữ vào file](#1-gom-câu-chữ-vào-file)
2. [Khách dùng ngôn ngữ nào?](#2-khách-dùng-ngôn-ngữ-nào)
3. [Dịch thông báo kiểm tra dữ liệu](#3-dịch-thông-báo-kiểm-tra-dữ-liệu)
4. [Dịch lỗi của API](#4-dịch-lỗi-của-api)
5. [Trang web với Thymeleaf](#5-trang-web-với-thymeleaf)
6. [Không chỉ là chữ](#6-không-chỉ-là-chữ)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Khách sạn nhỏ của anh Vũ ở Hội An có một cậu lễ tân thuộc lòng mọi câu bằng tiếng Việt. Khách Pháp tới, cậu lúng túng. Anh Vũ thuê thêm một người biết tiếng Pháp. Rồi tiếng Hàn. Mỗi lần đổi giờ ăn sáng là phải dặn lại **từng người**, và luôn có một người nói giờ cũ.

Chị Thư bày cách khác. Chị làm một **cuốn sổ câu mẫu**, mỗi câu có một mã: `breakfast.time`. Mỗi thứ tiếng là một cột. Lễ tân chỉ cần biết khách nói tiếng gì, lật đúng cột, đọc. Đổi giờ ăn sáng thì sửa đúng một dòng trong sổ. Thêm tiếng Nhật thì thêm một cột, không phải thuê ai.

Khách nói một thứ tiếng chưa có trong sổ? Đọc cột tiếng Anh.

Rồi chị phát hiện chuyện không nằm ở chữ. Khách Mỹ đọc "05/06" thành ngày 6 tháng 5. Hóa đơn ghi "1.500" thì người Việt hiểu là một nghìn rưỡi, còn khách Anh tưởng là một phẩy rưỡi.

![Lễ tân tra sổ câu mẫu theo mã và theo cột ngôn ngữ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-web/05-story.png)

Đối chiếu sang phần mềm:

- Cuốn sổ câu mẫu là các file **`messages.properties`**, mỗi ngôn ngữ một file.
- Người lật sổ là **`MessageSource`**.
- "Khách nói tiếng gì" là **`Locale`**, do **`LocaleResolver`** tìm ra.
- Cột tiếng Anh dự phòng là file **mặc định**, không có đuôi ngôn ngữ.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Locale** | Ngôn ngữ và vùng: `vi`, `en`, `en_US` | Khách nói tiếng gì, đến từ đâu |
| **i18n** | Viết tắt của internationalization: chuẩn bị để dịch được | Làm sẵn cuốn sổ có nhiều cột |
| **Bundle** | Bộ file cùng tên, khác đuôi ngôn ngữ | Cả cuốn sổ |
| **Fallback** | Phương án khi thiếu bản dịch | Đọc cột tiếng Anh |
| **`Accept-Language`** | Header trình duyệt tự gửi, nói người dùng thích ngôn ngữ nào | Khách chào câu đầu tiên |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Gom câu chữ ra file, chọn ngôn ngữ, dịch thông báo kiểm tra |
| **Lần hai** | 4, 5 | Dịch lỗi API và trang web, cho khách tự đổi |
| **Khi ôn phỏng vấn** | 6, 7 | Hiện tiền, ngày đúng cách, trả lời câu hỏi về múi giờ |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Gom câu chữ vào file

```properties
# messages.properties
greeting=Hello {0}!
cart.items={0,choice,0#Your cart is empty|1#1 course in your cart|1<{0} courses in your cart}
```

```properties
# messages_vi.properties
greeting=Chào {0}!
cart.items={0,choice,0#Giỏ hàng trống|0<Có {0} khóa học trong giỏ}
```

```java
// GreetingController.java
package com.example.demo;

import org.springframework.context.MessageSource;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.Locale;

@RestController
public class GreetingController {

    private final MessageSource messages;
    public GreetingController(MessageSource messages) { this.messages = messages; }

    @GetMapping("/greet")
    public String greet(@RequestParam String name, Locale locale) {       // Spring tự đưa ngôn ngữ của khách vào
        return messages.getMessage("greeting", new Object[] {name}, locale);
    }

    @GetMapping("/cart")
    public String cart(@RequestParam int items, Locale locale) {
        return messages.getMessage("cart.items", new Object[] {items}, locale);
    }
}
```

```console
$ curl -s -H "Accept-Language: vi" "localhost:8080/greet?name=An"
Chào An!
$ curl -s -H "Accept-Language: en" "localhost:8080/greet?name=An"
Hello An!
$ curl -s -H "Accept-Language: en" "localhost:8080/cart?items=1"
1 course in your cart
$ curl -s -H "Accept-Language: en" "localhost:8080/cart?items=3"
3 courses in your cart
$ curl -s -H "Accept-Language: vi" "localhost:8080/cart?items=3"
Có 3 khóa học trong giỏ
```

Không có một chữ nào của người dùng nằm trong code. Spring Boot thấy file `messages.properties` thì tự tạo `MessageSource`.

- `{0}` là chỗ điền tham số thứ nhất.
- Tiếng Anh phân biệt số ít, số nhiều. Tiếng Việt thì không. Để **file dịch** lo chuyện đó bằng `choice`, đừng viết `if` trong code.

> [!WARNING]
> **Dấu nháy đơn `'` là ký tự đặc biệt** trong câu có tham số. Viết `It's {0}` thì ra `Its {0}`: mất dấu nháy, mà tham số cũng không được điền. Phải viết hai dấu: `It''s {0}`.

---

## 2. Khách dùng ngôn ngữ nào?

### 2.1. Mặc định: theo trình duyệt

Trình duyệt tự gửi `Accept-Language`. Giao diện máy bằng tiếng Pháp mà ứng dụng chỉ có tiếng Việt và tiếng Anh thì sao?

```console
$ curl -s -H "Accept-Language: fr" "localhost:8080/greet?name=An"
Hello An!
```

Chạy lại đúng code đó trên một máy cài **tiếng Việt**:

```console
$ curl -s -H "Accept-Language: fr" "localhost:8080/greet?name=An"
Chào An!
```

Không có `messages_fr.properties`, Spring thử tiếp **ngôn ngữ của hệ điều hành máy chủ**, rồi mới tới file mặc định. Máy bạn cài tiếng Việt thì khách Pháp nhận tiếng Việt, còn máy chủ trên mạng thường là tiếng Anh. **Cùng một code, hai kết quả.** Tắt đi cho chắc:

```properties
# application.properties
spring.messages.fallback-to-system-locale=false
```

### 2.2. Cho khách tự chọn

Người Việt ở Mỹ dùng máy tiếng Anh nhưng muốn đọc tiếng Việt. Cho họ bấm nút, và **nhớ** lựa chọn bằng cookie:

```java
// LocaleConfig.java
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
public class LocaleConfig implements WebMvcConfigurer {

    @Bean
    public LocaleResolver localeResolver() {                              // tên bean phải đúng là localeResolver
        CookieLocaleResolver resolver = new CookieLocaleResolver("lang");
        resolver.setDefaultLocaleFunction(request ->                      // chưa có cookie thì theo trình duyệt
                request.getHeader("Accept-Language") != null ? request.getLocale() : Locale.of("vi"));
        return resolver;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        LocaleChangeInterceptor change = new LocaleChangeInterceptor();
        change.setParamName("lang");                                      // thêm ?lang=vi vào bất kỳ địa chỉ nào
        registry.addInterceptor(change);
    }
}
```

```console
$ curl -s -i -H "Accept-Language: en" "localhost:8080/greet?name=An&lang=vi" | grep -E "Set-Cookie|Chào|Hello"
Set-Cookie: lang=vi; Path=/; SameSite=Lax
Chào An!
$ curl -s -H "Accept-Language: en" -H "Cookie: lang=vi" "localhost:8080/greet?name=An"
Chào An!
$ curl -s "localhost:8080/greet?name=An"
Chào An!
```

Thứ tự: khách đã chọn, rồi trình duyệt, rồi mặc định. Đã đăng nhập thì lưu lựa chọn vào tài khoản, để đổi máy vẫn nhớ, và để **email gửi lúc nửa đêm** cũng đúng ngôn ngữ.

![Thứ tự tìm ngôn ngữ của khách](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-web/05-resolve.png)

---

## 3. Dịch thông báo kiểm tra dữ liệu

Hibernate Validator có sẵn bản dịch cho nhiều thứ tiếng, trong đó **chưa chắc** có đủ câu bạn muốn. Tự viết thì đặt mã trong ngoặc nhọn:

```properties
# messages.properties
name.required=Name must not be blank
age.min=You must be at least {value} years old
error.invalid=Some fields are invalid
error.course.notFound=Course {0} does not exist
```

```properties
# messages_vi.properties
name.required=Họ tên không được để trống
age.min=Bạn phải từ {value} tuổi trở lên
error.invalid=Có ô chưa hợp lệ
error.course.notFound=Không có khóa học số {0}
```

```java
// Registration.java
package com.example.demo;

import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;

public record Registration(@NotBlank(message = "{name.required}") String name,
                           @Min(value = 16, message = "{age.min}") int age) { }
```

```console
$ curl -H "Accept-Language: vi" -X POST localhost:8080/registrations \
  -H 'Content-Type: application/json' \
  -d '{"name":"","age":12}'
{"detail":"Có ô chưa hợp lệ","status":400,"title":"Bad Request","errors":{"age":"Bạn phải từ 16 tuổi trở lên","name":"Họ tên không được để trống"}}
$ curl -H "Accept-Language: en" -X POST localhost:8080/registrations \
  -H 'Content-Type: application/json' \
  -d '{"name":"","age":12}'
{"detail":"Some fields are invalid","status":400,"title":"Bad Request","errors":{"age":"You must be at least 16 years old","name":"Name must not be blank"}}
```

Spring Boot nối sẵn bộ kiểm tra dữ liệu với `messages.properties`. `{value}` lấy từ chính nhãn `@Min(value = 16)`, đổi 16 thành 18 thì câu chữ tự đổi theo.

---

## 4. Dịch lỗi của API

Exception ghi bằng tiếng Anh cho **lập trình viên** đọc trong log. Câu cho **khách** được tra ở chỗ xử lý lỗi, nơi biết ngôn ngữ của khách:

```java
@ExceptionHandler
public ProblemDetail notFound(CourseNotFoundException e, Locale locale) {
    ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND,
            messages.getMessage("error.course.notFound", new Object[] {e.getId()}, locale));
    problem.setProperty("code", "COURSE_NOT_FOUND");                  // mã cố định, không dịch
    return problem;
}
```

```console
$ curl -s -H "Accept-Language: vi" localhost:8080/courses/7
{"detail":"Không có khóa học số 7","status":404,"title":"Not Found","code":"COURSE_NOT_FOUND"}
$ curl -s -H "Accept-Language: en" localhost:8080/courses/1500
{"detail":"Course 1,500 does not exist","status":404,"title":"Not Found","code":"COURSE_NOT_FOUND"}
```

Luôn kèm một trường **`code`** không đổi. Ứng dụng điện thoại dựa vào `code` để xử lý, không dựa vào câu chữ. Có `code` rồi thì giao diện cũng có thể tự dịch, máy chủ khỏi cần biết ngôn ngữ.

Để ý câu tiếng Anh: khóa số 1500 bị viết thành `1,500`. `{0}` định dạng số theo ngôn ngữ. **Mã số** thì không được có dấu phẩy: viết `{0,number,#}`, hoặc đưa vào dưới dạng chuỗi.

---

## 5. Trang web với Thymeleaf

```properties
# messages.properties
page.title=Courses
course.price=Price: {0}
```

```properties
# messages_vi.properties
page.title=Khóa học
course.price=Học phí: {0}
```

```java
// PageController.java
package com.example.demo;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

import java.time.LocalDate;

@Controller
public class PageController {

    @GetMapping("/courses")
    public String courses(Model model) {
        model.addAttribute("price", 1500000);
        model.addAttribute("start", LocalDate.of(2027, 6, 5));
        return "courses";
    }
}
```

```html
<!-- courses.html -->
<h1 th:text="#{page.title}">tiêu đề</h1>
<p th:text="#{course.price(${#numbers.formatInteger(price, 1, 'DEFAULT')})}">giá</p>
<p th:text="${#temporals.format(start, 'SHORT')}">ngày</p>
```

```console
$ curl -s -H "Accept-Language: vi-VN" localhost:8080/courses
<h1>Khóa học</h1>
<p>Học phí: 1.500.000</p>
<p>05/06/2027</p>
$ curl -s -H "Accept-Language: en-US" localhost:8080/courses
<h1>Courses</h1>
<p>Price: 1,500,000</p>
<p>6/5/27</p>
```

`#{...}` là tra câu chữ, `${...}` là lấy dữ liệu. Cùng một con số, cùng một ngày: người Việt thấy `1.500.000` và ngày trước tháng sau, người Mỹ thấy `1,500,000` và tháng trước ngày sau.

---

## 6. Không chỉ là chữ

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
// Formats.java
package com.example.demo;

import java.text.NumberFormat;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.FormatStyle;
import java.util.List;
import java.util.Locale;

public class Formats {

    public static void main(String[] args) {
        Locale vi = Locale.of("vi", "VN");
        LocalDate day = LocalDate.of(2027, 6, 5);
        for (Locale l : List.of(vi, Locale.US, Locale.GERMANY)) {
            System.out.println(l + " | " + NumberFormat.getInstance(l).format(1234567.5) + " | "
                    + NumberFormat.getCurrencyInstance(l).format(1500) + " | "
                    + day.format(DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM).withLocale(l)));
        }
    }
}
```

**Kết quả:**

```text
vi_VN | 1.234.567,5 | 1.500 ₫ | 5 thg 6, 2027
en_US | 1,234,567.5 | $1,500.00 | Jun 5, 2027
de_DE | 1.234.567,5 | 1.500,00 € | 05.06.2027
```

> [!CAUTION]
> **Đổi ký hiệu tiền không phải là đổi tiền.** `getCurrencyInstance(Locale.US)` chỉ viết số 1500 kèm dấu `$`. Học phí 1500 **đồng** hiện thành 1500 **đô** là chuyện đã xảy ra thật. Đơn vị tiền phải đi cùng số tiền trong dữ liệu, không lấy theo ngôn ngữ của khách.

**API trả dữ liệu thì đừng định dạng.** Trả `1500000` và `"2027-06-05"`, để giao diện tự viết theo ý người xem. Chỉ định dạng ở trang web, email, file in ra.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Múi giờ có đi theo ngôn ngữ không?

Không. Người nói tiếng Việt có thể ở Đức. Lưu mọi thời điểm bằng `Instant` (giờ UTC), hỏi múi giờ riêng, chỉ đổi lúc hiển thị. Xem [múi giờ trong Java](../../java-core/date-time/03-time-zones.md).

### 7.2. File dịch bị lỗi font tiếng Việt?

Spring Boot đọc `messages*.properties` bằng **UTF-8**. IntelliJ có thể đang lưu file bằng bảng mã khác: vào **Settings**, **File Encodings**, chọn UTF-8 cho file properties.

### 7.3. Thiếu bản dịch thì sao?

Thiếu trong `messages_vi` thì lấy từ file mặc định. Thiếu ở cả hai thì `getMessage` ném `NoSuchMessageException`. Đặt `spring.messages.use-code-as-default-message=true` thì hiện chính cái mã, dễ thấy lúc đang làm. Tốt hơn nữa: viết một test so tập mã của các file.

### 7.4. Gọi `getMessage` trong service hay trong controller?

Càng gần chỗ hiển thị càng tốt. Service nên ném exception có mã và tham số, không ném câu đã dịch: cùng một lỗi có thể đi vào log, vào API, vào email.

### 7.5. Việc chạy nền thì lấy `Locale` ở đâu?

Không có request nên không có `Accept-Language`. Truyền ngôn ngữ của người nhận vào như một tham số, lấy từ tài khoản của họ.

### 7.6. Nội dung do người dùng nhập có dịch bằng cách này không?

Không. Tên khóa học nhiều thứ tiếng là **dữ liệu**, cất trong bảng `course_translation(course_id, lang, title)`.

---

## 8. Đoán kết quả

### 8.1. Tiếng gì?

Có `messages.properties` (tiếng Anh), `messages_vi.properties`. Khách gửi `Accept-Language: vi-VN`. Có tìm được `messages_vi` không?

<details>
<summary><b>Xem đáp án</b></summary>

Có. Java tìm từ cụ thể tới chung: `messages_vi_VN`, rồi `messages_vi`, rồi `messages`. Vì vậy chỉ cần file theo ngôn ngữ, khi nào cần khác biệt theo vùng mới tạo thêm.

</details>

### 8.2. Vì sao tham số không được điền?

`welcome=Let's start, {0}!` gọi với tham số `An`.

<details>
<summary><b>Xem đáp án</b></summary>

Ra `Lets start, {0}!`. Dấu nháy đơn mở đầu một đoạn "giữ nguyên", kéo dài tới hết câu, nên `{0}` cũng bị giữ nguyên. Viết `Let''s start, {0}!`.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `NoSuchMessageException: No message found under code ...` | Sai mã, hoặc thiếu trong file mặc định | Thêm vào `messages.properties` |
| Máy mình tiếng Việt, máy chủ tiếng Anh | Lấy theo ngôn ngữ của hệ điều hành | `fallback-to-system-locale=false` |
| `?lang=vi` báo lỗi `Cannot change HTTP Accept-Language header` | Bộ mặc định không cho đổi | Khai báo `CookieLocaleResolver` |
| Khai báo resolver mà không có tác dụng | Tên bean khác `localeResolver` | Đặt đúng tên phương thức |
| Thông báo hiện nguyên chữ `{name.required}` | Không tìm thấy mã, hoặc file không nằm trong `resources` | Kiểm tra tên file và mã |
| Tiếng Việt thành dấu hỏi | File không lưu bằng UTF-8 | Đổi bảng mã của file |

---

## 10. Tóm tắt nhanh

- Câu chữ nằm trong `messages.properties` và `messages_xx.properties`, tra bằng `MessageSource`.
- Nhận `Locale locale` làm tham số của controller hoặc hàm xử lý lỗi.
- `CookieLocaleResolver` và `LocaleChangeInterceptor` để khách tự đổi.
- Kiểm tra dữ liệu: `message = "{ma.cau.chu}"`.
- API lỗi luôn có `code` cố định bên cạnh câu đã dịch.
- Tắt `fallback-to-system-locale`. Đơn vị tiền và múi giờ không đi theo ngôn ngữ.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Thêm một thứ tiếng

Thêm tiếng Pháp cho mục 1. Cần sửa những file nào?

<details>
<summary><b>Xem đáp án</b></summary>

Chỉ **thêm** `messages_fr.properties` với hai mã `greeting` và `cart.items`. Không sửa dòng code nào. Đó là cách kiểm tra bạn đã tách câu chữ sạch chưa.

</details>

### 11.2. Vừa: Canh chừng bản dịch thiếu

Viết một test: mọi mã có trong `messages.properties` phải có trong `messages_vi.properties`, và ngược lại.

<details>
<summary><b>Gợi ý</b></summary>

`Properties.load` với một `Reader` UTF-8, rồi so `stringPropertyNames()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// MessagesTest.java
package com.example.demo;

import org.junit.jupiter.api.Test;

import java.io.IOException;
import java.io.InputStreamReader;
import java.io.Reader;
import java.nio.charset.StandardCharsets;
import java.util.Properties;
import java.util.Set;
import java.util.TreeSet;

import static org.assertj.core.api.Assertions.assertThat;

class MessagesTest {

    @Test
    void everyKeyIsTranslated() throws IOException {
        assertThat(keys("messages_vi.properties")).isEqualTo(keys("messages.properties"));
    }

    private Set<String> keys(String file) throws IOException {
        Properties properties = new Properties();
        try (Reader reader = new InputStreamReader(getClass().getResourceAsStream("/" + file), StandardCharsets.UTF_8)) {
            properties.load(reader);
        }
        return new TreeSet<>(properties.stringPropertyNames());
    }
}
```

Cố tình quên dịch `cart.empty`:

**Kết quả:**

```text
MessagesTest
  [FAIL] everyKeyIsTranslated()
      expected: ["cart.empty", "greeting"]
       but was: ["greeting"]

Tests run: 1, Failures: 1
```

Test này chạy trong tích tắc và bắt được lỗi mà không ai nhìn thấy cho tới khi khách phàn nàn.

</details>

### 11.3. Khó: Email nửa đêm

Hai giờ sáng, một công việc hẹn giờ gửi email nhắc lịch học cho 500 học viên, có người Việt, có người nước ngoài. Thiết kế phần ngôn ngữ và giờ giấc.

<details>
<summary><b>Gợi ý</b></summary>

Không có request nào cả. Ngôn ngữ và múi giờ phải nằm sẵn ở đâu đó.

</details>

<details>
<summary><b>Lời giải</b></summary>

1. Bảng `users` có thêm `language` (`vi`, `en`) và `time_zone` (`Asia/Ho_Chi_Minh`). Ghi lần đầu theo trình duyệt lúc đăng ký, cho sửa trong trang cá nhân.
2. Buổi học lưu bằng `Instant`.
3. Với mỗi người: `Locale.of(user.language())` để tra tiêu đề và nội dung, `lesson.start().atZone(ZoneId.of(user.timeZone()))` để ra giờ của **họ**.
4. Thư có Thymeleaf: tạo `new Context(locale)` rồi `templateEngine.process("reminder", context)`, `#{...}` trong mẫu sẽ dùng đúng ngôn ngữ.
5. Luôn ghi rõ múi giờ trong thư: "19:00 (giờ Việt Nam)".

</details>

---

## 12. Câu hỏi ôn tập

### File câu chữ

<details>
<summary><b>Câu 1:</b> <code>messages.properties</code> không có đuôi ngôn ngữ dùng để làm gì?</summary>

Là bản mặc định, dùng khi không có bản dịch phù hợp.

</details>

<details>
<summary><b>Câu 2:</b> File tiếng Việt đặt tên thế nào?</summary>

`messages_vi.properties`.

</details>

<details>
<summary><b>Câu 3:</b> Interface nào dùng để tra câu chữ?</summary>

`MessageSource`, phương thức `getMessage(mã, tham số, locale)`.

</details>

<details>
<summary><b>Câu 4:</b> <code>{0}</code> trong câu chữ nghĩa là gì?</summary>

Chỗ điền tham số thứ nhất.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao phải viết <code>''</code> thay cho <code>'</code>?</summary>

Dấu nháy đơn là ký tự đặc biệt, viết một dấu thì tham số phía sau không được điền.

</details>

<details>
<summary><b>Câu 6:</b> Xử lý số ít, số nhiều ở đâu?</summary>

Trong file dịch, bằng `choice`, vì mỗi ngôn ngữ một luật.

</details>

<details>
<summary><b>Câu 7:</b> Khách gửi <code>vi-VN</code>, Java tìm file theo thứ tự nào?</summary>

`messages_vi_VN`, `messages_vi`, rồi `messages`.

</details>

<details>
<summary><b>Câu 8:</b> Thiếu mã ở mọi file thì sao?</summary>

`getMessage` ném `NoSuchMessageException`.

</details>

### Chọn ngôn ngữ

<details>
<summary><b>Câu 9:</b> Mặc định Spring lấy ngôn ngữ từ đâu?</summary>

Từ header `Accept-Language` của trình duyệt.

</details>

<details>
<summary><b>Câu 10:</b> Lấy <code>Locale</code> trong controller thế nào?</summary>

Khai báo tham số kiểu `Locale`, Spring tự đưa vào.

</details>

<details>
<summary><b>Câu 11:</b> <code>CookieLocaleResolver</code> làm gì?</summary>

Nhớ ngôn ngữ khách đã chọn trong cookie.

</details>

<details>
<summary><b>Câu 12:</b> <code>LocaleChangeInterceptor</code> làm gì?</summary>

Đọc tham số như `?lang=vi` và đổi ngôn ngữ.

</details>

<details>
<summary><b>Câu 13:</b> Bean resolver phải tên gì?</summary>

`localeResolver`.

</details>

<details>
<summary><b>Câu 14:</b> <code>fallback-to-system-locale</code> nên đặt gì, vì sao?</summary>

`false`. Nếu không, kết quả phụ thuộc hệ điều hành của máy chủ.

</details>

<details>
<summary><b>Câu 15:</b> Người dùng đã đăng nhập thì nên lưu ngôn ngữ ở đâu?</summary>

Trong tài khoản, để đổi máy vẫn nhớ và để gửi email đúng ngôn ngữ.

</details>

### Kiểm tra dữ liệu và lỗi

<details>
<summary><b>Câu 16:</b> Đặt câu chữ riêng cho <code>@NotBlank</code> thế nào?</summary>

`@NotBlank(message = "{name.required}")` và thêm mã vào file.

</details>

<details>
<summary><b>Câu 17:</b> <code>{value}</code> trong thông báo của <code>@Min</code> là gì?</summary>

Giá trị khai báo trên nhãn, ví dụ 16.

</details>

<details>
<summary><b>Câu 18:</b> Câu trong exception nên viết cho ai?</summary>

Cho lập trình viên đọc log. Câu cho khách được tra ở chỗ xử lý lỗi.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao lỗi API cần trường <code>code</code>?</summary>

Để chương trình phía gọi dựa vào, câu chữ có thể đổi hoặc được dịch.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao mã số 1500 hiện thành <code>1,500</code>?</summary>

`{0}` định dạng số theo ngôn ngữ. Dùng `{0,number,#}` hoặc đưa vào dạng chuỗi.

</details>

### Trang web và định dạng

<details>
<summary><b>Câu 21:</b> Trong Thymeleaf, <code>#{...}</code> khác <code>${...}</code> thế nào?</summary>

`#{...}` tra câu chữ, `${...}` lấy dữ liệu.

</details>

<details>
<summary><b>Câu 22:</b> Người Việt và người Mỹ viết <code>1500000</code> khác nhau thế nào?</summary>

`1.500.000` và `1,500,000`.

</details>

<details>
<summary><b>Câu 23:</b> <code>getCurrencyInstance</code> có đổi tiền đồng sang đô không?</summary>

Không. Nó chỉ đổi ký hiệu và cách viết. Đơn vị tiền phải có trong dữ liệu.

</details>

<details>
<summary><b>Câu 24:</b> API JSON có nên trả số tiền đã định dạng không?</summary>

Không, trả số nguyên bản, giao diện tự định dạng.

</details>

<details>
<summary><b>Câu 25:</b> Ngày trong JSON nên viết dạng nào?</summary>

ISO: `2027-06-05`.

</details>

### Thực tế

<details>
<summary><b>Câu 26:</b> Múi giờ có suy ra từ ngôn ngữ được không?</summary>

Không. Phải hỏi và lưu riêng.

</details>

<details>
<summary><b>Câu 27:</b> Việc chạy nền lấy <code>Locale</code> ở đâu?</summary>

Từ dữ liệu của người nhận, truyền vào như tham số.

</details>

<details>
<summary><b>Câu 28:</b> Tên khóa học nhiều thứ tiếng cất ở đâu?</summary>

Trong database, bảng bản dịch riêng. Đó là dữ liệu, không phải câu chữ của ứng dụng.

</details>

<details>
<summary><b>Câu 29:</b> Làm sao biết bản dịch bị thiếu mã?</summary>

Viết test so tập mã của các file.

</details>

<details>
<summary><b>Câu 30:</b> Ứng dụng chỉ có tiếng Việt thì có nên dùng <code>messages.properties</code> không?</summary>

Nên. Câu chữ gom một chỗ, sửa dễ, sau này thêm ngôn ngữ không phải sửa code.

</details>

---

| [« Bài 4: WebSocket](./04-websocket.md) | [Về đầu trang](#bài-5-một-ứng-dụng-nói-nhiều-thứ-tiếng-internationalization) | [Security, bài 1: Bên trong Spring Security »](../security/01-security-internals.md) |
| :--- | :---: | ---: |
