# Bài 2: Form, kiểm tra dữ liệu và CRUD (Forms)

> **Spring Boot · Web · Bài 2/5**
>
> Người dùng gõ sai là chuyện hằng ngày: bỏ trống tên, học phí âm, ngày không có thật. Một form tốt giữ nguyên những gì họ đã gõ, chỉ đúng chỗ sai, và không tạo hai đơn khi họ bấm tải lại trang. Cuối bài là một trang quản lý đủ thêm, xem, sửa, xóa.

**Sau bài này bạn sẽ nắm được:**

- [x] Nối form HTML với một object Java
- [x] Hiện lỗi ngay dưới từng ô, giữ lại dữ liệu đã gõ
- [x] Tránh gửi trùng bằng cách chuyển hướng sau khi lưu
- [x] Viết luật kiểm tra của riêng mình
- [x] Làm trọn một trang thêm, sửa, xóa với MySQL

**Bản đồ bài học:**

```mermaid
mindmap
  root((Form))
    Nối dữ liệu
      th object
      th field
      Select và checkbox
    Kiểm tra
      Valid
      BindingResult
      th errors
      Luật tự viết
    Sau khi gửi
      Chuyển hướng
      Thông báo một lần
    An toàn
      DTO riêng
      Xóa bằng POST
      CSRF
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở thẻ **Network** của trình duyệt (phím F12), bật "Preserve log", bấm gửi form. Nhìn hai dòng `302` rồi `200` là hiểu mục 3.
> 2. Khi dạy, cho lớp thử bấm F5 sau khi gửi form ở hai phiên bản: có và không có chuyển hướng.
> 3. Với mỗi ô nhập, hỏi: "Để trống thì sao? Gõ chữ vào ô số thì sao?".

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Spring MVC và Thymeleaf](./01-spring-mvc-and-thymeleaf.md), [Kiểm tra dữ liệu](../basics/12-validation-and-error-handling.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-webmvc`, `spring-boot-starter-thymeleaf`, `spring-boot-starter-validation`. Mục 6 cần thêm JPA và MySQL.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Hai địa chỉ cho một form](#1-hai-địa-chỉ-cho-một-form)
2. [Gửi sai: giữ dữ liệu, chỉ đúng chỗ](#2-gửi-sai-giữ-dữ-liệu-chỉ-đúng-chỗ)
3. [Gửi đúng: chuyển hướng sau khi lưu](#3-gửi-đúng-chuyển-hướng-sau-khi-lưu)
4. [Các loại ô nhập](#4-các-loại-ô-nhập)
5. [Luật kiểm tra của riêng mình](#5-luật-kiểm-tra-của-riêng-mình)
6. [Trang quản lý hoàn chỉnh](#6-trang-quản-lý-hoàn-chỉnh)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An đi làm thẻ thư viện ở hai nơi.

Nơi thứ nhất, An điền tờ đơn, nộp vào ô cửa. Cô nhân viên liếc qua, vò tờ giấy ném đi: "**Sai rồi, làm lại tờ khác**". Sai chỗ nào? Không nói. An điền lại từ đầu mười dòng, lại sai, lại bị vò.

Nơi thứ hai, chú nhân viên khoanh **bút đỏ** đúng ô ngày sinh, ghi bên cạnh: "ngày này chưa tới". Chú trả lại **chính tờ đơn đó**. An sửa một ô, nộp lại, xong.

Nộp xong, chú không để An đứng mãi ở ô cửa. Chú chỉ tay: "**Mời em qua quầy số 2 nhận thẻ**". Nếu cứ đứng đó, lát sau An lại chìa tờ đơn ra lần nữa, và thư viện làm nhầm hai thẻ.

![Hai cách nhận đơn: vò bỏ, hoặc khoanh đỏ chỗ sai và trả lại, rồi mời qua quầy khác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-web/02-story.png)

Đối chiếu sang Spring MVC:

- Tờ đơn là **form object**. Bút đỏ là **`BindingResult`** và **`th:errors`**.
- Trả lại chính tờ đơn là **hiện lại form** với dữ liệu người dùng vừa gõ.
- Mời qua quầy số 2 là **redirect** sau khi lưu thành công.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Form object** | Class chứa dữ liệu của form | Tờ đơn |
| **Data binding** | Đổi chữ trong form thành trường của object | Chép tờ đơn vào máy |
| **`BindingResult`** | Danh sách lỗi của lần gửi này | Những chỗ khoanh bút đỏ |
| **Redirect** | Bảo trình duyệt đi sang địa chỉ khác | "Mời em qua quầy số 2" |
| **Flash attribute** | Dữ liệu sống đúng tới trang kế tiếp | Miếng giấy hẹn, dùng xong bỏ |
| **CSRF** | Trang lạ lén gửi form bằng tên của bạn | Người khác nộp đơn giả chữ ký |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Làm form thêm mới có báo lỗi và chuyển hướng |
| **Lần hai** | 4, 5, 6 | Dùng đủ loại ô nhập, tự viết luật, làm trọn trang quản lý |
| **Khi ôn phỏng vấn** | 7 | Trả lời về CSRF, thứ tự `BindingResult`, mass assignment |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Hai địa chỉ cho một form

`GET` để **hiện** form trống, `POST` để **nhận** form đã điền:

```java
// CourseForm.java
package com.example.demo;

import jakarta.validation.constraints.Future;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;
import jakarta.validation.constraints.Size;
import org.springframework.format.annotation.DateTimeFormat;

import java.time.LocalDate;

public class CourseForm {

    @NotBlank(message = "Vui lòng nhập tên khóa học")
    @Size(max = 50, message = "Tên tối đa {max} ký tự")
    private String title;

    @NotNull(message = "Vui lòng nhập học phí")
    @Positive(message = "Học phí phải lớn hơn 0")
    private Integer fee;                                   // Integer, không phải int

    @NotNull(message = "Vui lòng chọn ngày khai giảng")
    @Future(message = "Ngày khai giảng phải ở tương lai")
    @DateTimeFormat(iso = DateTimeFormat.ISO.DATE)
    private LocalDate startDate;

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public Integer getFee() { return fee; }
    public void setFee(Integer fee) { this.fee = fee; }
    public LocalDate getStartDate() { return startDate; }
    public void setStartDate(LocalDate startDate) { this.startDate = startDate; }
}
```

```java
// CourseController.java
package com.example.demo;

import jakarta.validation.Valid;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.mvc.support.RedirectAttributes;

import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

@Controller
@RequestMapping("/courses")
public class CourseController {

    private final List<String> saved = new CopyOnWriteArrayList<>();

    @GetMapping("/new")
    public String newForm(Model model) {
        model.addAttribute("courseForm", new CourseForm());                 // tờ đơn trống
        return "courses/form";
    }

    @PostMapping
    public String create(@Valid @ModelAttribute("courseForm") CourseForm form,
                         BindingResult result,                              // phải đứng NGAY SAU form
                         RedirectAttributes flash) {
        if (result.hasErrors()) {
            return "courses/form";                                          // trả lại chính tờ đơn đó
        }
        saved.add(form.getTitle());
        flash.addFlashAttribute("message", "Đã thêm khóa " + form.getTitle());
        return "redirect:/courses";                                         // mời qua quầy số 2
    }

    @GetMapping
    public String list(Model model) {
        model.addAttribute("courses", saved);
        return "courses/list";
    }
}
```

```html
<!-- templates/courses/form.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<body>
<form th:action="@{/courses}" th:object="${courseForm}" method="post">
    <label>Tên khóa <input th:field="*{title}"></label>
    <em th:errors="*{title}">lỗi tên</em>

    <label>Học phí <input type="number" th:field="*{fee}"></label>
    <em th:errors="*{fee}">lỗi học phí</em>

    <label>Khai giảng <input type="date" th:field="*{startDate}"></label>
    <em th:errors="*{startDate}">lỗi ngày</em>

    <button>Lưu</button>
</form>
</body>
</html>
```

```html
<!-- templates/courses/list.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<body>
<p class="ok" th:if="${message}" th:text="${message}">Đã thêm</p>
<ul><li th:each="title : ${courses}" th:text="${title}">Toán</li></ul>
</body>
</html>
```

```console
$ curl localhost:8080/courses/new
<form action="/courses" method="post">
    <label>Tên khóa <input id="title" name="title" value=""></label>


    <label>Học phí <input type="number" id="fee" name="fee" value=""></label>


    <label>Khai giảng <input type="date" id="startDate" name="startDate" value=""></label>


    <button>Lưu</button>
</form>
```

- `th:object="${courseForm}"` chọn object cho cả form. Bên trong, `*{title}` nghĩa là "trường `title` của object đó".
- `th:field` tự sinh ra ba thuộc tính: `id`, `name`, `value`. Bạn khỏi viết ba lần cùng một tên.
- `th:errors` chỉ hiện thẻ khi trường đó **có lỗi**.

---

## 2. Gửi sai: giữ dữ liệu, chỉ đúng chỗ

Gửi học phí âm, bỏ trống tên, ngày trong quá khứ:

```console
$ curl -s -X POST -d "title=&fee=-5&startDate=2020-01-01" localhost:8080/courses
<form action="/courses" method="post">
    <label>Tên khóa <input id="title" name="title" value=""></label>
    <em>Vui lòng nhập tên khóa học</em>

    <label>Học phí <input type="number" id="fee" name="fee" value="-5"></label>
    <em>Học phí phải lớn hơn 0</em>

    <label>Khai giảng <input type="date" id="startDate" name="startDate" value="2020-01-01"></label>
    <em>Ngày khai giảng phải ở tương lai</em>

    <button>Lưu</button>
</form>
```

Hai điều đáng chú ý:

- Ô học phí vẫn còn `value="-5"`. Người dùng không phải gõ lại từ đầu.
- Mỗi lỗi nằm ngay cạnh ô của nó.

**Vì sao `Integer` chứ không phải `int`?** Người dùng để trống ô số. `int` không chứa được "trống", còn `Integer` là `null` và `@NotNull` báo đúng câu bạn muốn.

### 2.1. Gõ chữ vào ô số

Lỗi này xảy ra **trước** Bean Validation: Spring không đổi nổi `"abc"` thành số. Câu báo lỗi mặc định rất khó đọc:

```console
$ curl -s -X POST -d "title=A&fee=abc&startDate=2099-01-01" localhost:8080/courses
    <em>Failed to convert property value of type &#39;java.lang.String&#39; to required type &#39;java.lang.Integer&#39; for property &#39;fee&#39;; For input string: &quot;abc&quot;</em>
```

Thêm câu của mình vào `messages.properties`, theo dạng `typeMismatch.<tên object>.<tên trường>`, hoặc chung cho một kiểu:

```properties
# messages.properties
typeMismatch.courseForm.fee=Học phí phải là một con số
typeMismatch.java.time.LocalDate=Ngày không hợp lệ
```

```console
$ curl -s -X POST -d "title=A&fee=abc&startDate=31-02-2099" localhost:8080/courses
    <em>Học phí phải là một con số</em>
    <em>Ngày không hợp lệ</em>
```

---

## 3. Gửi đúng: chuyển hướng sau khi lưu

```console
$ curl -si -X POST -d "title=Toán 9&fee=800&startDate=2099-09-05" localhost:8080/courses
HTTP/1.1 302
Location: /courses;jsessionid=0BCDF4CDF1FE32978B780114C3286ED2
```

Máy chủ không trả về trang, mà trả `302` kèm `Location: /courses`. Trình duyệt tự `GET` sang đó. (Đoạn `;jsessionid=...` chỉ xuất hiện ở lần đầu, khi máy chủ chưa biết trình duyệt có nhận cookie hay không. Muốn bỏ hẳn thì đặt `server.servlet.session.tracking-modes=cookie`.)

```mermaid
sequenceDiagram
    participant B as Trình duyệt
    participant S as Máy chủ
    B->>S: POST /courses (dữ liệu form)
    S->>S: lưu vào database
    S-->>B: 302, sang /courses
    B->>S: GET /courses
    S-->>B: 200, trang danh sách
    Note over B: Bấm F5 chỉ lặp lại GET, không tạo thêm đơn
```

Cách này gọi là **PRG** (Post, Redirect, Get). Nếu trả luôn trang HTML từ `POST`, người dùng bấm F5 là trình duyệt gửi lại form, tạo khóa học thứ hai.

**Flash attribute** là dữ liệu đi qua được đúng một lần chuyển hướng. Mở trang danh sách hai lần liên tiếp (`-c` lưu cookie, `-b` gửi lại cookie, giống trình duyệt):

```console
$ curl -s -c cookie.txt -o /dev/null -X POST -d "title=Lý 9&fee=600&startDate=2099-09-05" localhost:8080/courses
$ curl -s -b cookie.txt localhost:8080/courses
<p class="ok">Đã thêm khóa Lý 9</p>
<ul><li>Lý 9</li></ul>
$ curl -s -b cookie.txt localhost:8080/courses
<ul><li>Lý 9</li></ul>
```

Lần thứ hai câu "Đã thêm khóa" biến mất. `Model` thường không qua được, vì sau chuyển hướng là một request hoàn toàn mới.

---

## 4. Các loại ô nhập

```java
// Level.java
package com.example.demo;

public enum Level { BASIC, MEDIUM, ADVANCED }
```

```java
// SurveyForm.java
package com.example.demo;

import java.util.ArrayList;
import java.util.List;

public class SurveyForm {
    private Level level = Level.MEDIUM;               // giá trị chọn sẵn
    private String shift = "evening";
    private List<String> subjects = new ArrayList<>(List.of("math"));
    private boolean newsletter = true;

    public Level getLevel() { return level; }
    public void setLevel(Level level) { this.level = level; }
    public String getShift() { return shift; }
    public void setShift(String shift) { this.shift = shift; }
    public List<String> getSubjects() { return subjects; }
    public void setSubjects(List<String> subjects) { this.subjects = subjects; }
    public boolean isNewsletter() { return newsletter; }
    public void setNewsletter(boolean newsletter) { this.newsletter = newsletter; }
}
```

```java
// SurveyController.java
package com.example.demo;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.ResponseBody;

import java.util.LinkedHashMap;
import java.util.Map;

@Controller
public class SurveyController {

    @ModelAttribute("levels")
    public Level[] levels() { return Level.values(); }              // có sẵn cho mọi trang của controller này

    @ModelAttribute("allSubjects")
    public Map<String, String> subjects() {
        Map<String, String> all = new LinkedHashMap<>();
        all.put("math", "Toán"); all.put("physics", "Lý"); all.put("english", "Anh");
        return all;
    }

    @GetMapping("/survey")
    public String form(Model model) {
        model.addAttribute("surveyForm", new SurveyForm());
        return "survey";
    }

    @PostMapping("/survey") @ResponseBody
    public String submit(@ModelAttribute SurveyForm form) {
        return form.getLevel() + " | " + form.getShift() + " | " + form.getSubjects() + " | " + form.isNewsletter();
    }
}
```

```html
<!-- templates/survey.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<body>
<form th:action="@{/survey}" th:object="${surveyForm}" method="post">
    <select th:field="*{level}">
        <option th:each="level : ${levels}" th:value="${level}" th:text="#{|level.${level}|}">Mức</option>
    </select>

    <input type="radio" th:field="*{shift}" value="morning"> Sáng
    <input type="radio" th:field="*{shift}" value="evening"> Tối

    <label th:each="subject : ${allSubjects}">
        <input type="checkbox" th:field="*{subjects}" th:value="${subject.key}">
        <span th:text="${subject.value}">Môn</span>
    </label>

    <input type="checkbox" th:field="*{newsletter}"> Nhận tin
</form>
</body>
</html>
```

```properties
# messages.properties
level.BASIC=Căn bản
level.MEDIUM=Trung bình
level.ADVANCED=Nâng cao
```

```console
$ curl localhost:8080/survey
        <option value="BASIC">Căn bản</option>
        <option value="MEDIUM" selected="selected">Trung bình</option>
        <option value="ADVANCED">Nâng cao</option>
    <input type="radio" value="morning" id="shift1" name="shift"> Sáng
    <input type="radio" value="evening" id="shift2" name="shift" checked="checked"> Tối
    <input type="checkbox" id="newsletter1" name="newsletter" value="true" checked="checked"><input type="hidden" name="_newsletter" value="on"/> Nhận tin
$ curl -s -X POST -d "level=ADVANCED&shift=morning&subjects=math&subjects=english" localhost:8080/survey
ADVANCED | morning | [math, english] | true
```

`th:field` tự đánh dấu `selected` và `checked` theo dữ liệu trong object. Nhờ vậy cùng một file HTML dùng được cho cả "thêm mới" lẫn "sửa".

Thymeleaf thêm một ô ẩn `_newsletter`. Trình duyệt **không gửi gì** khi ô checkbox không được đánh dấu. Ô ẩn báo cho Spring biết: "ô này có trên form, người dùng đã bỏ chọn".

---

## 5. Luật kiểm tra của riêng mình

### 5.1. Annotation tự viết

Mã khóa học phải bắt đầu bằng tiền tố cho trước. Cần hai phần: annotation và class kiểm tra.

```java
// CourseCode.java
package com.example.demo;

import jakarta.validation.Constraint;
import jakarta.validation.Payload;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Constraint(validatedBy = CourseCodeValidator.class)
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface CourseCode {
    String prefix() default "SM";
    String message() default "Mã phải bắt đầu bằng {prefix}";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

```java
// CourseCodeValidator.java
package com.example.demo;

import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

public class CourseCodeValidator implements ConstraintValidator<CourseCode, String> {

    private String prefix;

    @Override
    public void initialize(CourseCode annotation) { prefix = annotation.prefix(); }

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value == null || value.isBlank() || value.startsWith(prefix);    // để trống là việc của @NotBlank
    }
}
```

```java
// EnrollForm.java
package com.example.demo;

import jakarta.validation.constraints.AssertTrue;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

import java.time.LocalDate;

public class EnrollForm {
    @NotBlank(message = "Vui lòng nhập mã") @CourseCode(prefix = "SM-")
    private String code;
    @NotNull private LocalDate from;
    @NotNull private LocalDate to;

    @AssertTrue(message = "Ngày kết thúc phải sau ngày bắt đầu")              // luật giữa hai trường
    public boolean isPeriodValid() { return from == null || to == null || to.isAfter(from); }

    public String getCode() { return code; }
    public void setCode(String code) { this.code = code; }
    public LocalDate getFrom() { return from; }
    public void setFrom(LocalDate from) { this.from = from; }
    public LocalDate getTo() { return to; }
    public void setTo(LocalDate to) { this.to = to; }
}
```

```java
// EnrollController.java
package com.example.demo;

import jakarta.validation.Valid;
import org.springframework.beans.propertyeditors.StringTrimmerEditor;
import org.springframework.stereotype.Controller;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.WebDataBinder;
import org.springframework.web.bind.annotation.InitBinder;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.ResponseBody;

import java.util.List;
import java.util.Set;

@Controller
public class EnrollController {

    private final Set<String> usedCodes = Set.of("SM-01");

    @InitBinder
    void trimAll(WebDataBinder binder) {
        binder.registerCustomEditor(String.class, new StringTrimmerEditor(true));    // "   " thành null
    }

    @PostMapping("/enroll") @ResponseBody
    public List<String> submit(@Valid @ModelAttribute EnrollForm form, BindingResult result) {
        if (form.getCode() != null && usedCodes.contains(form.getCode())) {
            result.rejectValue("code", "duplicate", "Mã này đã có người dùng");      // luật cần hỏi database
        }
        return result.getFieldErrors().stream().map(e -> e.getField() + ": " + e.getDefaultMessage()).sorted().toList();
    }
}
```

```console
$ curl -X POST "localhost:8080/enroll?code=AB-1&from=2026-01-01&to=2026-02-01"
["code: Mã phải bắt đầu bằng SM-"]
$ curl -X POST "localhost:8080/enroll?code=SM-01&from=2026-03-01&to=2026-02-01"
["code: Mã này đã có người dùng","periodValid: Ngày kết thúc phải sau ngày bắt đầu"]
$ curl -X POST "localhost:8080/enroll?code=%20%20&from=2026-01-01&to=2026-02-01"
["code: Vui lòng nhập mã"]
```

Ba chỗ để đặt luật:

| Luật | Đặt ở đâu |
| :--- | :--- |
| Trên **một** trường | Annotation có sẵn, hoặc tự viết |
| Giữa **nhiều** trường | Phương thức `@AssertTrue` trong form |
| Cần hỏi **database** | `result.rejectValue(...)` trong controller hoặc service |

`@InitBinder` chạy trước mỗi lần đổi dữ liệu. `StringTrimmerEditor(true)` cắt khoảng trắng hai đầu và biến chuỗi rỗng thành `null`.

---

## 6. Trang quản lý hoàn chỉnh

Thêm, xem, sửa, xóa học viên với MySQL. Một form dùng cho cả thêm và sửa:

```java
// Student.java
package com.example.demo;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Student {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    @Column(unique = true) private String email;

    protected Student() { }
    public Student(String name, String email) { this.name = name; this.email = email; }
    public void update(String name, String email) { this.name = name; this.email = email; }

    public Long getId() { return id; }
    public String getName() { return name; }
    public String getEmail() { return email; }
}
```

```java
// StudentRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {
    boolean existsByEmailAndIdNot(String email, Long id);
}
```

```java
// StudentForm.java
package com.example.demo;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;

public class StudentForm {
    private Long id;                                       // null là thêm mới
    @NotBlank(message = "Vui lòng nhập tên") private String name;
    @NotBlank(message = "Vui lòng nhập email") @Email(message = "Email không đúng") private String email;

    static StudentForm of(Student student) {
        StudentForm form = new StudentForm();
        form.id = student.getId(); form.name = student.getName(); form.email = student.getEmail();
        return form;
    }
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

```java
// StudentService.java
package com.example.demo;

import org.springframework.data.domain.Sort;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.server.ResponseStatusException;

import java.util.List;

@Service
@Transactional
public class StudentService {

    private final StudentRepository students;
    public StudentService(StudentRepository students) { this.students = students; }

    @Transactional(readOnly = true)
    public List<Student> findAll() { return students.findAll(Sort.by("name")); }

    @Transactional(readOnly = true)
    public Student get(Long id) {
        return students.findById(id).orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    }

    @Transactional(readOnly = true)
    public boolean emailTaken(String email, Long id) {
        return students.existsByEmailAndIdNot(email, id == null ? -1L : id);
    }

    public void save(StudentForm form) {
        if (form.getId() == null) {
            students.save(new Student(form.getName(), form.getEmail()));
        } else {
            get(form.getId()).update(form.getName(), form.getEmail());       // dirty checking tự lưu
        }
    }

    public void delete(Long id) { students.deleteById(id); }
}
```

```java
// StudentController.java
package com.example.demo;

import jakarta.validation.Valid;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.mvc.support.RedirectAttributes;

@Controller
@RequestMapping("/students")
public class StudentController {

    private final StudentService service;
    public StudentController(StudentService service) { this.service = service; }

    @GetMapping
    public String list(Model model) {
        model.addAttribute("students", service.findAll());
        return "students/list";
    }

    @GetMapping("/new")
    public String create(Model model) {
        model.addAttribute("studentForm", new StudentForm());
        return "students/form";
    }

    @GetMapping("/{id}/edit")
    public String edit(@PathVariable Long id, Model model) {
        model.addAttribute("studentForm", StudentForm.of(service.get(id)));
        return "students/form";
    }

    @PostMapping("/save")
    public String save(@Valid @ModelAttribute StudentForm studentForm, BindingResult result, RedirectAttributes flash) {
        if (!result.hasFieldErrors("email") && service.emailTaken(studentForm.getEmail(), studentForm.getId())) {
            result.rejectValue("email", "duplicate", "Email này đã được dùng");
        }
        if (result.hasErrors()) {
            return "students/form";
        }
        service.save(studentForm);
        flash.addFlashAttribute("message", "Đã lưu " + studentForm.getName());
        return "redirect:/students";
    }

    @PostMapping("/{id}/delete")                                              // POST, không phải GET
    public String delete(@PathVariable Long id, RedirectAttributes flash) {
        service.delete(id);
        flash.addFlashAttribute("message", "Đã xóa");
        return "redirect:/students";
    }
}
```

```html
<!-- templates/students/list.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<body>
<p th:if="${message}" th:text="${message}">Đã lưu</p>
<a th:href="@{/students/new}">Thêm học viên</a>
<table>
    <tr th:each="s : ${students}">
        <td th:text="${s.name}">An</td>
        <td th:text="${s.email}">an@x.vn</td>
        <td>
            <a th:href="@{/students/{id}/edit(id=${s.id})}">Sửa</a>
            <form th:action="@{/students/{id}/delete(id=${s.id})}" method="post"
                  onsubmit="return confirm('Xóa thật không?')"><button>Xóa</button></form>
        </td>
    </tr>
</table>
</body>
</html>
```

```html
<!-- templates/students/form.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<body>
<h1 th:text="${studentForm.id == null} ? 'Thêm học viên' : 'Sửa học viên'">Học viên</h1>
<form th:action="@{/students/save}" th:object="${studentForm}" method="post">
    <input type="hidden" th:field="*{id}">
    <label>Tên <input th:field="*{name}"></label> <em th:errors="*{name}"></em>
    <label>Email <input th:field="*{email}"></label> <em th:errors="*{email}"></em>
    <button>Lưu</button>
</form>
</body>
</html>
```

```console
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST -d "name=An&email=an@x.vn" localhost:8080/students/save
302
$ curl -s -X POST -d "name=Chi&email=an@x.vn" localhost:8080/students/save
<h1>Thêm học viên</h1>
    <label>Email <input id="email" name="email" value="an@x.vn"></label> <em>Email này đã được dùng</em>
$ curl localhost:8080/students/1/edit
<h1>Sửa học viên</h1>
    <input type="hidden" id="id" name="id" value="1">
    <label>Tên <input id="name" name="name" value="An"></label>
    <label>Email <input id="email" name="email" value="an@x.vn"></label>
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST -d "id=1&name=An Nguyễn&email=an@x.vn" localhost:8080/students/save
302
$ curl localhost:8080/students
        <td>An Nguyễn</td>
        <td>an@x.vn</td>
        <td>
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST localhost:8080/students/1/delete
302
$ curl -s localhost:8080/students | grep -c '<td>'
0
```

`existsByEmailAndIdNot` là chi tiết nhỏ nhưng dễ quên: khi sửa, email của **chính học viên đó** không được tính là trùng.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Vì sao `BindingResult` phải đứng ngay sau form?

Spring gắn nó với tham số **ngay trước**. Để sai chỗ thì Spring coi như bạn không muốn tự xử lý lỗi, và trả về `400` luôn.

### 7.2. Vì sao xóa phải dùng `POST`?

`GET` phải an toàn: gọi bao nhiêu lần cũng không đổi dữ liệu. Trình duyệt và máy tìm kiếm có thể tự mở mọi đường dẫn `GET`. Nút xóa mà là đường dẫn `GET` thì một con bot dạo qua là hết sạch dữ liệu.

### 7.3. Vì sao không dùng thẳng entity làm form object?

Kẻ xấu gửi thêm `role=ADMIN` vào form. Spring gắn dữ liệu theo tên trường, nên entity có trường `role` là bị sửa. Lỗi này gọi là **mass assignment**. `StudentForm` chỉ chứa đúng những trường được phép sửa.

### 7.4. CSRF là gì?

Bạn đang đăng nhập ngân hàng. Bạn mở một trang lạ, trang đó âm thầm gửi form chuyển tiền tới ngân hàng, và trình duyệt tự kèm cookie của bạn. **CSRF** là vậy. Khi có Spring Security, Thymeleaf tự thêm một ô ẩn `_csrf` chứa mã bí mật vào mọi form dùng `th:action`. Trang lạ không biết mã đó nên bị từ chối. Chi tiết ở [bài đăng nhập bằng form](../security/02-form-login-and-sessions.md).

### 7.5. Kiểm tra bằng JavaScript rồi thì có cần kiểm tra ở máy chủ?

**Luôn cần.** JavaScript giúp người dùng thấy lỗi nhanh. Nhưng ai cũng gửi thẳng request bằng `curl` được, như trong bài này.

---

## 8. Đoán kết quả

### 8.1. Bấm F5

```java
@PostMapping("/orders")
public String create(OrderForm form, Model model) {
    service.save(form);
    model.addAttribute("message", "Đặt hàng thành công");
    return "orders/done";
}
```

Khách thấy trang "thành công" rồi bấm F5 hai lần. Có mấy đơn?

<details>
<summary><b>Xem đáp án</b></summary>


**Ba** đơn (nếu khách đồng ý khi trình duyệt hỏi "gửi lại form?"). Trang cuối cùng là kết quả của `POST`, F5 là gửi lại `POST`. Sửa thành `return "redirect:/orders/" + id`.

</details>

### 8.2. Ô checkbox

Form không dùng `th:field` mà viết tay `<input type="checkbox" name="active">`. Người dùng **bỏ chọn** rồi lưu. Trong form object, `active` mặc định là `true`. Kết quả là gì?

<details>
<summary><b>Xem đáp án</b></summary>


Vẫn là `true`. Bỏ chọn thì trình duyệt không gửi gì, Spring không biết để đổi. `th:field` sinh thêm ô ẩn `_active` để giải quyết đúng chuyện này.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Neither BindingResult nor plain target object for bean name 'courseForm'` | `GET` hiện form mà quên đưa object vào model | `model.addAttribute("courseForm", new CourseForm())` |
| Lỗi nhập liệu ra trang `400` | Thiếu `BindingResult`, hoặc đặt sai chỗ | Đặt ngay sau tham số form |
| Kiểm tra không chạy | Quên `@Valid`, thiếu thư viện validation | Thêm cả hai |
| Mọi trường đều `null` | Form object thiếu setter | Thêm setter, hoặc dùng `record` |
| Câu báo lỗi dài, có tên class Java | Chưa đặt câu cho `typeMismatch` | Thêm vào `messages.properties` |
| Thông báo mất sau khi chuyển hướng | Dùng `model` thay vì flash | `addFlashAttribute` |
| `403` khi gửi form có Spring Security | Thiếu mã CSRF | Dùng `th:action` thay cho `action` |

---

## 10. Tóm tắt nhanh

- `GET` hiện form, `POST` nhận form. Sai thì trả lại chính trang form, đúng thì **redirect**.
- `th:object`, `th:field="*{...}"`, `th:errors="*{...}"`.
- `BindingResult` đứng **ngay sau** tham số có `@Valid`.
- Ô số và ngày dùng `Integer`, `LocalDate`, đặt câu cho `typeMismatch`.
- Luật một trường: annotation. Nhiều trường: `@AssertTrue`. Cần database: `rejectValue`.
- Form object riêng, không dùng entity. Xóa bằng `POST`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Tìm lỗi

```java
@PostMapping("/rooms")
public String create(@Valid RoomForm form, Model model, BindingResult result) {
    if (result.hasErrors()) return "redirect:/rooms/new";
    ...
}
```

Có hai lỗi. Tìm và sửa.

<details>
<summary><b>Xem đáp án</b></summary>


1. `BindingResult` phải đứng **ngay sau** `form`, không phải sau `model`. 2. Có lỗi mà `redirect` thì mất hết dữ liệu đã gõ và mọi thông báo lỗi. Phải `return "rooms/form"`.

</details>

### 11.2. Vừa: Xác nhận mật khẩu

Viết form đăng ký có `password` và `confirm`. Mật khẩu ít nhất 8 ký tự. Hai ô phải giống nhau, lỗi hiện dưới ô `confirm`.

<details>
<summary><b>Gợi ý</b></summary>


`rejectValue("confirm", ...)` đặt lỗi vào đúng ô bạn muốn.

</details>

<details>
<summary><b>Lời giải</b></summary>


```java
// RegisterForm.java
package com.example.demo;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record RegisterForm(
        @NotBlank(message = "Nhập mật khẩu") @Size(min = 8, message = "Ít nhất {min} ký tự") String password,
        String confirm) { }
```

```java
// RegisterController.java
package com.example.demo;

import jakarta.validation.Valid;
import org.springframework.stereotype.Controller;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.ResponseBody;

import java.util.Map;
import java.util.TreeMap;

@Controller
public class RegisterController {

    @PostMapping("/register") @ResponseBody
    public Map<String, String> register(@Valid RegisterForm form, BindingResult result) {
        if (!result.hasFieldErrors("password") && !form.password().equals(form.confirm())) {
            result.rejectValue("confirm", "mismatch", "Hai mật khẩu không giống nhau");
        }
        Map<String, String> errors = new TreeMap<>();
        result.getFieldErrors().forEach(e -> errors.put(e.getField(), e.getDefaultMessage()));
        return errors;
    }
}
```

```console
$ curl -s -X POST -d "password=123&confirm=123" localhost:8080/register
{"password":"Ít nhất 8 ký tự"}
$ curl -s -X POST -d "password=matkhau123&confirm=matkhau124" localhost:8080/register
{"confirm":"Hai mật khẩu không giống nhau"}
$ curl -s -X POST -d "password=matkhau123&confirm=matkhau123" localhost:8080/register
{}
```

`record` cũng làm form object được: Spring gắn dữ liệu qua constructor. Đừng bao giờ đưa mật khẩu trở lại trang khi hiện lại form: dùng `<input type="password">` không có `th:field`.

</details>

### 11.3. Khó: Form nhiều dòng

Form đơn hàng có nhiều dòng, mỗi dòng có tên món và số lượng. Người dùng thêm dòng bằng JavaScript. Tên của các ô phải viết thế nào để Spring gắn vào `List<OrderLine> lines`? Kiểm tra từng dòng ra sao?

<details>
<summary><b>Lời giải</b></summary>


Tên ô viết theo số thứ tự: `lines[0].name`, `lines[0].quantity`, `lines[1].name`... Trong form object:

```java
@Valid                                  // có @Valid ở đây thì mới kiểm tra từng dòng
@NotEmpty(message = "Cần ít nhất một món")
private List<OrderLine> lines = new ArrayList<>();
```

Với Thymeleaf, dòng có sẵn viết `th:field="*{lines[__${i.index}__].name}"`. Khi JavaScript thêm dòng mới, chỉ cần dùng số thứ tự tiếp theo.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Một form cần mấy địa chỉ?</summary>

Hai: `GET` để hiện form, `POST` để nhận dữ liệu.

</details>

<details>
<summary><b>Câu 2:</b> <code>th:object</code> và <code>*{title}</code> liên quan thế nào?</summary>

`th:object` chọn object cho form, `*{title}` là trường `title` của object đó.

</details>

<details>
<summary><b>Câu 3:</b> <code>th:field</code> sinh ra những thuộc tính nào?</summary>

`id`, `name` và `value` (hoặc `checked`, `selected`).

</details>

<details>
<summary><b>Câu 4:</b> <code>th:errors</code> hiện khi nào?</summary>

Khi trường đó có lỗi trong `BindingResult`.

</details>

<details>
<summary><b>Câu 5:</b> <code>BindingResult</code> chứa gì?</summary>

Các lỗi gắn dữ liệu và lỗi kiểm tra của lần gửi này.

</details>

<details>
<summary><b>Câu 6:</b> <code>BindingResult</code> phải đứng ở đâu?</summary>

Ngay sau tham số form có `@Valid`.

</details>

### Gửi sai, gửi đúng

<details>
<summary><b>Câu 7:</b> Khi có lỗi thì controller trả về gì?</summary>

Tên của trang form, không redirect, để giữ dữ liệu đã gõ và lỗi.

</details>

<details>
<summary><b>Câu 8:</b> Khi thành công thì trả về gì?</summary>

`redirect:/...` để trình duyệt chuyển sang trang khác.

</details>

<details>
<summary><b>Câu 9:</b> PRG là gì?</summary>

Post, Redirect, Get: sau khi lưu thì chuyển hướng, tránh gửi trùng khi bấm F5.

</details>

<details>
<summary><b>Câu 10:</b> Flash attribute khác <code>Model</code> ở đâu?</summary>

Flash sống qua đúng một lần chuyển hướng. `Model` chỉ sống trong một request.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao ô số nên dùng <code>Integer</code> thay vì <code>int</code>?</summary>

Để trống thì là `null`, `@NotNull` báo được đúng câu. `int` không chứa được `null`.

</details>

<details>
<summary><b>Câu 12:</b> Gõ chữ vào ô số thì lỗi xảy ra ở bước nào?</summary>

Bước gắn dữ liệu, trước Bean Validation.

</details>

<details>
<summary><b>Câu 13:</b> Đổi câu báo lỗi đó bằng cách nào?</summary>

Thêm khóa `typeMismatch.<object>.<trường>` vào `messages.properties`.

</details>

### Ô nhập và luật

<details>
<summary><b>Câu 14:</b> Vì sao Thymeleaf thêm ô ẩn <code>_newsletter</code>?</summary>

Checkbox bỏ chọn thì trình duyệt không gửi gì. Ô ẩn báo cho Spring biết là đã bỏ chọn.

</details>

<details>
<summary><b>Câu 15:</b> Danh sách cho ô <code>select</code> nên đưa vào model ở đâu?</summary>

Phương thức `@ModelAttribute` trong controller, để có mặt cả khi hiện lại form lỗi.

</details>

<details>
<summary><b>Câu 16:</b> Viết annotation kiểm tra riêng cần mấy phần?</summary>

Hai: annotation có `@Constraint` và class `ConstraintValidator`.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao validator riêng thường trả về <code>true</code> với <code>null</code>?</summary>

Kiểm tra trống là việc của `@NotNull`, `@NotBlank`. Mỗi luật lo một việc.

</details>

<details>
<summary><b>Câu 18:</b> Kiểm tra "ngày kết thúc sau ngày bắt đầu" đặt ở đâu?</summary>

Phương thức `@AssertTrue` trong form object.

</details>

<details>
<summary><b>Câu 19:</b> Kiểm tra "email đã có người dùng" đặt ở đâu?</summary>

Hỏi database rồi `result.rejectValue(...)`.

</details>

<details>
<summary><b>Câu 20:</b> <code>@InitBinder</code> dùng để làm gì?</summary>

Cấu hình việc gắn dữ liệu trước mỗi request, ví dụ cắt khoảng trắng.

</details>

<details>
<summary><b>Câu 21:</b> <code>StringTrimmerEditor(true)</code> làm gì với chuỗi toàn khoảng trắng?</summary>

Biến thành `null`.

</details>

### An toàn

<details>
<summary><b>Câu 22:</b> Vì sao không dùng entity làm form object?</summary>

Kẻ xấu gửi thêm trường như `role` là sửa được dữ liệu không được phép.

</details>

<details>
<summary><b>Câu 23:</b> Mass assignment là gì?</summary>

Người dùng gửi thêm tham số để ghi vào những trường mà form không có.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao xóa phải dùng <code>POST</code> chứ không phải <code>GET</code>?</summary>

`GET` có thể bị mở tự động bởi trình duyệt, bot, nên không được làm đổi dữ liệu.

</details>

<details>
<summary><b>Câu 25:</b> CSRF là gì?</summary>

Trang lạ lén gửi request bằng phiên đăng nhập của bạn.

</details>

<details>
<summary><b>Câu 26:</b> Thymeleaf giúp chống CSRF thế nào?</summary>

Tự thêm ô ẩn `_csrf` vào form dùng `th:action` khi có Spring Security.

</details>

<details>
<summary><b>Câu 27:</b> Đã kiểm tra bằng JavaScript thì bỏ kiểm tra ở máy chủ được không?</summary>

Không. Ai cũng gửi thẳng request tới máy chủ được.

</details>

### Vận dụng

<details>
<summary><b>Câu 28:</b> Một trang form dùng chung cho thêm và sửa bằng cách nào?</summary>

Form object có `id`. `null` là thêm mới, có giá trị là sửa.

</details>

<details>
<summary><b>Câu 29:</b> Khi sửa, vì sao kiểm tra trùng email phải loại trừ chính mình?</summary>

Không thì học viên giữ nguyên email cũ cũng bị báo trùng.

</details>

<details>
<summary><b>Câu 30:</b> Ô nhập cho danh sách nhiều dòng đặt tên thế nào?</summary>

Theo số thứ tự: `lines[0].name`, `lines[1].name`.

</details>

---

| [« Bài 1: Spring MVC và Thymeleaf](./01-spring-mvc-and-thymeleaf.md) | [Về đầu trang](#bài-2-form-kiểm-tra-dữ-liệu-và-crud-forms) | [Bài 3: Thiết kế API »](./03-api-design-in-practice.md) |
| :--- | :---: | ---: |
