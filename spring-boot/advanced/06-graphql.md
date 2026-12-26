# Bài 6: API theo ý người gọi với GraphQL (GraphQL)

> **Spring Boot · Nâng cao · Bài 6/6**
>
> Màn hình điện thoại cần tên khóa học và ảnh. Trang web cần thêm giáo viên, đánh giá, lịch học. Với REST, bạn làm hai API, hoặc một API trả thừa đủ thứ. **GraphQL** đảo ngược: máy chủ công bố mình **có** gì, người gọi viết ra đúng thứ mình **cần**.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu GraphQL giải quyết vấn đề gì của REST
- [x] Viết schema, truy vấn và thao tác ghi
- [x] Nối dữ liệu lồng nhau mà không dính lỗi N+1
- [x] Báo lỗi, kiểm tra dữ liệu, chặn truy vấn quá sâu
- [x] Biết khi nào chọn GraphQL, khi nào ở lại với REST

**Bản đồ bài học:**

```mermaid
mindmap
  root((GraphQL))
    Ý tưởng
      Hỏi gì được nấy
      Một địa chỉ
    Schema
      Type
      Query
      Mutation
    Spring Boot
      QueryMapping
      SchemaMapping
      BatchMapping
    Cẩn thận
      N cộng 1
      Truy vấn quá sâu
      Lỗi trả 200
    So với REST
      Hợp khi nào
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Bật GraphiQL (mục 2.3), gõ truy vấn ngay trên trình duyệt, để nó tự gợi ý tên trường. Cách học nhanh nhất.
> 2. Khi dạy, phát hai tờ gọi món: một tờ chỉ có "suất A, suất B", một tờ cho đánh dấu từng món. Hỏi lớp: bếp nào cực hơn?
> 3. Đọc schema trước, đọc code sau. Schema là hợp đồng.

> [!NOTE]
> **Kiến thức cần có trước:** [REST controller](../basics/04-rest-controller.md), [Lỗi N+1](../data/03-one-to-many.md), [Thiết kế API](../web/03-api-design-in-practice.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-graphql` và `spring-boot-starter-webmvc`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vấn đề của REST](#1-vấn-đề-của-rest)
2. [Truy vấn đầu tiên](#2-truy-vấn-đầu-tiên)
3. [N+1 quay trở lại](#3-n1-quay-trở-lại)
4. [Ghi dữ liệu và báo lỗi](#4-ghi-dữ-liệu-và-báo-lỗi)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Đoán kết quả](#6-đoán-kết-quả)
7. [Lỗi thường gặp](#7-lỗi-thường-gặp)
8. [Tóm tắt nhanh](#8-tóm-tắt-nhanh)
9. [Bài tập thực hành](#9-bài-tập-thực-hành)
10. [Câu hỏi ôn tập](#10-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán cơm trưa của cô Sáu bán **theo suất**. Suất A có cơm, thịt, canh, dưa, chuối. An chỉ muốn cơm với canh thì cũng phải lấy cả khay, thịt bỏ thừa. Chị Thư muốn thịt của suất A và cá của suất B thì phải mua hai suất, đi hai lượt.

Quán bên cạnh phát cho mỗi khách **một tờ phiếu** in mọi món đang có. Khách đánh dấu: cơm, canh, thêm cá. Đưa phiếu **một lần**, nhận về đúng một khay, có đúng những thứ đã đánh dấu.

Khách thích lắm. Còn bếp thì cực hơn: không biết trước ai gọi gì. Có hôm một khách đánh dấu **hết** các món, mỗi món một trăm phần. Quán phải thêm luật: mỗi phiếu tối đa mười dòng.

Chị phụ bếp mới lúc đầu làm thế này: đọc phiếu thấy mười khay cần canh, chị xuống bếp múc **từng chén**, mười lượt. Cô Sáu bảo: "Gom lại, bưng **một nồi** lên rồi chia".

![Bán theo suất cố định, và bán theo tờ phiếu khách tự đánh dấu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/06-story.png)

Đối chiếu sang phần mềm:

- Bán theo suất là **REST**: máy chủ quyết định hình dạng câu trả lời.
- Tờ phiếu in mọi món là **schema**. Phiếu đã đánh dấu là **query**.
- Bưng một nồi rồi chia là **`@BatchMapping`**.
- Tối đa mười dòng là **giới hạn độ sâu và độ phức tạp**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Schema** | Bản mô tả mọi dữ liệu và thao tác có thể gọi | Tờ phiếu in sẵn |
| **Query** | Yêu cầu đọc dữ liệu | Phiếu đã đánh dấu |
| **Mutation** | Yêu cầu ghi dữ liệu | Phiếu đặt chỗ |
| **Resolver** | Hàm lấy dữ liệu cho một trường | Người phụ trách một món |
| **Over-fetching** | Nhận nhiều hơn cần | Thịt bỏ thừa |
| **Under-fetching** | Một lần gọi không đủ, phải gọi tiếp | Mua hai suất, đi hai lượt |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết schema, truy vấn dữ liệu lồng nhau |
| **Lần hai** | 4 | Ghi dữ liệu và báo lỗi |
| **Khi ôn phỏng vấn** | 5 | Trả lời GraphQL hay REST, bảo mật, bộ nhớ đệm |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#9-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vấn đề của REST

Trang chi tiết khóa học cần: tên khóa, tên giáo viên, ba đánh giá mới nhất.

```text
GET /courses/1              nhận 20 trường, dùng 2        (over-fetching)
GET /teachers/7             phải gọi thêm                 (under-fetching)
GET /courses/1/reviews?size=3
```

Ba lượt đi về. Trên mạng di động, mỗi lượt có thể mất vài trăm mili giây. Với GraphQL, một lượt:

```graphql
{ course(id: 1) { title teacher { name } reviews { stars } } }
```

---

## 2. Truy vấn đầu tiên

### 2.1. Schema

Viết trước tiên, đặt trong `src/main/resources/graphql/`:

```graphql
# graphql/schema.graphqls
type Query {
    course(id: ID!): Course
    courses(maxFee: Int): [Course!]!
}

type Course {
    id: ID!
    title: String!
    fee: Int!
    teacher: Teacher!
}

type Teacher {
    id: ID!
    name: String!
}
```

Dấu `!` là **không bao giờ null**. `[Course!]!` là danh sách không null, chứa các phần tử không null.

### 2.2. Code

```java
// School.java
package com.example.demo;

import org.springframework.stereotype.Component;

import java.util.Collection;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.TreeSet;

@Component
public class School {                                            // đóng vai database

    public record Course(Long id, String title, int fee, Long teacherId) { }
    public record Teacher(Long id, String name) { }

    private final List<Course> courses = List.of(new Course(1L, "Toán 9", 800, 7L),
            new Course(2L, "Lý 9", 600, 7L), new Course(3L, "IELTS", 2500, 8L));
    private final Map<Long, Teacher> teachers = Map.of(7L, new Teacher(7L, "Bình"), 8L, new Teacher(8L, "Hoa"));

    public Optional<Course> course(Long id) { return courses.stream().filter(c -> c.id().equals(id)).findFirst(); }
    public List<Course> courses() { return courses; }

    public Teacher teacher(Long id) {
        System.out.println("hỏi database: giáo viên " + id);
        return teachers.get(id);
    }
    public List<Teacher> teachers(Collection<Long> ids) {
        System.out.println("hỏi database một lần: giáo viên " + new TreeSet<>(ids));
        return ids.stream().distinct().map(teachers::get).toList();
    }
}
```

```java
// CourseGraphController.java
package com.example.demo;

import org.springframework.graphql.data.method.annotation.Argument;
import org.springframework.graphql.data.method.annotation.QueryMapping;
import org.springframework.graphql.data.method.annotation.SchemaMapping;
import org.springframework.stereotype.Controller;

import java.util.List;
import java.util.Optional;

@Controller
public class CourseGraphController {

    private final School school;
    public CourseGraphController(School school) { this.school = school; }

    @QueryMapping                                                // tên phương thức trùng tên trong type Query
    public Optional<School.Course> course(@Argument Long id) { return school.course(id); }

    @QueryMapping
    public List<School.Course> courses(@Argument Integer maxFee) {
        return school.courses().stream().filter(c -> maxFee == null || c.fee() <= maxFee).toList();
    }

    @SchemaMapping                                               // lấy trường teacher của Course
    public School.Teacher teacher(School.Course course) { return school.teacher(course.teacherId()); }
}
```

Mọi truy vấn gửi tới **một địa chỉ duy nhất**, `POST /graphql`:

```console
$ curl -X POST localhost:8080/graphql \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ course(id: 1) { title } }"}'
{"data":{"course":{"title":"Toán 9"}}}
$ curl -X POST localhost:8080/graphql \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ course(id: 1) { title fee teacher { name } } }"}'
{"data":{"course":{"title":"Toán 9","fee":800,"teacher":{"name":"Bình"}}}}
$ curl -X POST localhost:8080/graphql \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ courses(maxFee: 1000) { id title } }"}'
{"data":{"courses":[{"id":"1","title":"Toán 9"},{"id":"2","title":"Lý 9"}]}}
```

Cùng một controller, hình dạng câu trả lời do **người gọi** quyết định. Không ai hỏi `teacher` thì phương thức `teacher` không chạy.

`@QueryMapping` lo các trường của `Query`. `@SchemaMapping` lo trường con của một kiểu khác. Trường nào trùng tên với thuộc tính của `record` (`id`, `title`, `fee`) thì tự có, không phải viết gì.

### 2.3. Thử trên trình duyệt

```properties
spring.graphql.graphiql.enabled=true
```

Mở `localhost:8080/graphiql`. Có gợi ý tên trường, có tài liệu tự sinh từ schema. Chỉ bật khi phát triển.

---

## 3. N+1 quay trở lại

Hỏi giáo viên của **mọi** khóa học:

```console
$ curl -s -o /dev/null -X POST -H "Content-Type: application/json" -d '{"query":"{ courses { title teacher { name } } }"}' localhost:8080/graphql
```

**Cửa sổ chạy ứng dụng in ra:**

```text
hỏi database: giáo viên 7
hỏi database: giáo viên 7
hỏi database: giáo viên 8
```

Ba khóa học, ba lần hỏi database, có hai lần hỏi cùng một người. Một trăm khóa là một trăm lần. Đổi `@SchemaMapping` thành **`@BatchMapping`**: Spring gom mọi khóa học lại, gọi phương thức **một lần**:

```java
// CourseGraphController.java
package com.example.demo;

import org.springframework.graphql.data.method.annotation.Argument;
import org.springframework.graphql.data.method.annotation.BatchMapping;
import org.springframework.graphql.data.method.annotation.QueryMapping;
import org.springframework.stereotype.Controller;

import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

@Controller
public class CourseGraphController {

    private final School school;
    public CourseGraphController(School school) { this.school = school; }

    @QueryMapping
    public List<School.Course> courses(@Argument Integer maxFee) { return school.courses(); }

    @BatchMapping
    public Map<School.Course, School.Teacher> teacher(List<School.Course> courses) {
        Map<Long, School.Teacher> byId = school.teachers(courses.stream().map(School.Course::teacherId).toList())
                .stream().collect(Collectors.toMap(School.Teacher::id, t -> t));
        return courses.stream().collect(Collectors.toMap(c -> c, c -> byId.get(c.teacherId())));
    }
}
```

```console
$ curl -X POST localhost:8080/graphql \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ courses { title teacher { name } } }"}'
{"data":{"courses":[{"title":"Toán 9","teacher":{"name":"Bình"}},{"title":"Lý 9","teacher":{"name":"Bình"}},{"title":"IELTS","teacher":{"name":"Hoa"}}]}}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
hỏi database một lần: giáo viên [7, 8]
```

**Quy tắc**: trường con nào phải hỏi database thì dùng `@BatchMapping` ngay từ đầu.

---

## 4. Ghi dữ liệu và báo lỗi

```graphql
# graphql/schema.graphqls
type Query { ping: String }

type Mutation {
    createCourse(input: CourseInput!): Course          # không có "!": khi lỗi thì trường này là null
}

input CourseInput {
    title: String!
    fee: Int!
}

type Course { id: ID! title: String! fee: Int! }
```

```java
// CourseMutations.java
package com.example.demo;

import graphql.GraphQLError;
import jakarta.validation.ConstraintViolationException;
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Positive;
import org.springframework.graphql.data.method.annotation.Argument;
import org.springframework.graphql.data.method.annotation.GraphQlExceptionHandler;
import org.springframework.graphql.data.method.annotation.MutationMapping;
import org.springframework.graphql.execution.ErrorType;
import org.springframework.stereotype.Controller;

import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;
import java.util.stream.Collectors;

@Controller
public class CourseMutations {

    public record CourseInput(@NotBlank String title, @Positive int fee) { }
    public record Course(Long id, String title, int fee) { }

    private final AtomicLong ids = new AtomicLong();
    private final Set<String> titles = ConcurrentHashMap.newKeySet();

    @MutationMapping
    public Course createCourse(@Argument @Valid CourseInput input) {
        if (!titles.add(input.title())) {
            throw new IllegalStateException("Đã có khóa " + input.title());
        }
        return new Course(ids.incrementAndGet(), input.title(), input.fee());
    }

    @GraphQlExceptionHandler
    public GraphQLError duplicate(IllegalStateException e) {
        return GraphQLError.newError().errorType(ErrorType.BAD_REQUEST).message(e.getMessage())
                .extensions(Map.of("code", "DUPLICATE_COURSE")).build();
    }

    @GraphQlExceptionHandler
    public GraphQLError invalid(ConstraintViolationException e) {
        String detail = e.getConstraintViolations().stream()
                .map(v -> v.getPropertyPath().toString().replaceAll(".*\\.", "") + " " + v.getMessage()).sorted()
                .collect(Collectors.joining(", "));
        return GraphQLError.newError().errorType(ErrorType.BAD_REQUEST).message(detail).build();
    }
}
```

Dữ liệu vào được gửi riêng trong `variables`, không ghép vào chuỗi truy vấn:

```console
$ curl -X POST localhost:8080/graphql \
  -H 'Content-Type: application/json' \
  -d '{"query":"mutation($c: CourseInput!) { createCourse(input: $c) { id title } }","variables":{"c":{"title":"Hóa 9","fee":700}}}'
{"data":{"createCourse":{"id":"1","title":"Hóa 9"}}}
$ curl -s -X POST -H "Content-Type: application/json" -d '{"query":"mutation($c: CourseInput!) { createCourse(input: $c) { id } }","variables":{"c":{"title":"Hóa 9","fee":700}}}' localhost:8080/graphql | grep -oE '"message":"[^"]*"|"code":"[^"]*"'
"message":"Đã có khóa Hóa 9"
"code":"DUPLICATE_COURSE"
$ curl -s -X POST -H "Content-Type: application/json" -d '{"query":"mutation($c: CourseInput!) { createCourse(input: $c) { id } }","variables":{"c":{"title":"","fee":-1}}}' localhost:8080/graphql | grep -oE '"message":"[^"]*"'
"message":"fee must be greater than 0, title must not be blank"
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST -H "Content-Type: application/json" -d '{"query":"{ khong_co }"}' localhost:8080/graphql
200
```

Chú ý dòng cuối: truy vấn sai mà mã HTTP vẫn **200**. GraphQL đặt lỗi trong trường `errors` của JSON (người gọi xin kiểu `application/graphql-response+json` thì Spring mới trả 400 cho truy vấn không hợp lệ). Một câu trả lời có thể vừa có `data` vừa có `errors`: phần này được, phần kia hỏng.

> [!WARNING]
> Không bắt ngoại lệ thì người gọi nhận `INTERNAL_ERROR` kèm một mã, chi tiết nằm trong log. Đó là điều tốt: không lộ thông tin bên trong. Chỉ đổi thành thông báo rõ những lỗi bạn **muốn** cho người ngoài thấy.

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. GraphQL hay REST?

![Chọn GraphQL hay REST](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/06-choose.png)

| | REST | GraphQL |
| :--- | :--- | :--- |
| Hình dạng câu trả lời | Máy chủ quyết định | Người gọi quyết định |
| Bộ nhớ đệm HTTP, CDN | Dễ: mỗi thứ một địa chỉ | Khó: một địa chỉ, toàn `POST` |
| Theo dõi, giới hạn lượt gọi | Dễ: đếm theo địa chỉ | Khó: mỗi truy vấn nặng nhẹ khác nhau |
| Tải file | Bình thường | Không hợp, dùng REST bên cạnh |
| Thay đổi API | Phiên bản | Thêm trường, đánh dấu `@deprecated` trường cũ |
| Hợp với | API công khai, dịch vụ gọi nhau, thêm sửa xóa đơn giản | Nhiều loại giao diện, màn hình phức tạp, dữ liệu lồng nhau |

Ứng dụng nhỏ có một giao diện: REST là đủ.

### 5.2. Người lạ gửi truy vấn khổng lồ thì sao?

```graphql
{ courses { teacher { courses { teacher { courses { title } } } } } }
```

Mỗi tầng nhân lên. Phải giới hạn, bằng hai bean:

```java
@Bean Instrumentation maxDepth() { return new MaxQueryDepthInstrumentation(8); }
@Bean Instrumentation maxComplexity() { return new MaxQueryComplexityInstrumentation(200); }
```

Danh sách nào cũng phải phân trang. API chỉ cho ứng dụng của mình dùng thì tốt nhất là chỉ chấp nhận các truy vấn đã đăng ký trước.

### 5.3. Phân quyền

Đặt `@PreAuthorize` trên phương thức controller hoặc service như bình thường. Đừng chặn theo địa chỉ: mọi thứ đều chung `/graphql`.

### 5.4. Đẩy dữ liệu tức thời

Loại thứ ba là **Subscription**: phương thức gắn `@SubscriptionMapping` trả về `Flux`, chạy trên WebSocket hoặc SSE.

### 5.5. Phân trang

Quy ước phổ biến là `Connection` với `edges`, `cursor`, `pageInfo`. Spring GraphQL hỗ trợ sẵn: trả về `Window<Course>` hoặc `Slice<Course>` của Spring Data là đủ.

### 5.6. Kiểm thử

`@GraphQlTest(CourseGraphController.class)` nạp phần GraphQL, rồi `graphQlTester.document("{ course(id: 1) { title } }").execute().path("course.title").entity(String.class).isEqualTo("Toán 9")`.

---

## 6. Đoán kết quả

### 6.1. Có chạy không?

Schema có `teacher: Teacher!`. Phương thức `teacher` trả về `null` cho khóa số 2. Truy vấn `{ courses { title teacher { name } } }` với `courses: [Course!]!`.

<details>
<summary><b>Xem đáp án</b></summary>

**Cả `data` thành `null`.** `teacher` không được null mà lại null, nên `Course` đó hỏng. `Course` không được null trong danh sách, nên cả danh sách hỏng. Danh sách cũng không được null, nên lan tới tận gốc. Chỉ đặt `!` khi **chắc chắn** không bao giờ null.

</details>

### 6.2. Mấy lần hỏi database?

20 khóa học, mỗi khóa một giáo viên và một phòng học. Hai trường con đều dùng `@SchemaMapping`.

<details>
<summary><b>Xem đáp án</b></summary>

1 + 20 + 20 = **41**. Dùng `@BatchMapping` cho cả hai thì còn 1 + 1 + 1 = **3**.

</details>

---

## 7. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `404` khi gọi `/graphql` | Không tìm thấy schema | Đặt file `.graphqls` trong `resources/graphql/` |
| `Field 'x' in type 'Query' is undefined` | Sai tên, hoặc schema chưa có | So với schema, xem gợi ý trong GraphiQL |
| Trường luôn là `null` | Tên phương thức hoặc thuộc tính khác tên trong schema | Đặt trùng, hoặc `@QueryMapping("ten")`. Xem log lúc khởi động: Spring liệt kê trường chưa có ai lo |
| Chậm khi hỏi danh sách | N+1 | `@BatchMapping` |
| Lỗi nào cũng là `INTERNAL_ERROR` | Chưa xử lý ngoại lệ | `@GraphQlExceptionHandler` |
| Giao diện tưởng thành công khi có lỗi | Chỉ nhìn mã HTTP | Luôn kiểm tra trường `errors` |

---

## 8. Tóm tắt nhanh

- Schema là hợp đồng. Một địa chỉ `POST /graphql`.
- `@QueryMapping` để đọc, `@MutationMapping` để ghi, `@SchemaMapping` cho trường con.
- Trường con hỏi database thì dùng `@BatchMapping`.
- Lỗi nằm trong `errors`, mã HTTP vẫn 200.
- Giới hạn độ sâu, độ phức tạp, phân trang danh sách.
- Nhiều giao diện, dữ liệu lồng nhau thì GraphQL. Còn lại, REST đơn giản hơn.

---

## 9. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 9.1. Dễ: Viết truy vấn

Với schema ở mục 2, viết truy vấn lấy tên và học phí của khóa số 3 cùng tên giáo viên, trong một lần gọi lấy thêm tên khóa số 1.

<details>
<summary><b>Xem đáp án</b></summary>

```graphql
{
    ielts: course(id: 3) { title fee teacher { name } }
    math: course(id: 1) { title }
}
```

`ielts:` và `math:` là **bí danh** (alias), bắt buộc vì hỏi `course` hai lần với tham số khác nhau.

</details>

### 9.2. Vừa: Thêm đánh giá

Thêm `reviews: [Review!]!` và `averageStars: Float` cho `Course`. `averageStars` tính từ đánh giá. Hỏi 10 khóa cả hai trường mà chỉ được hỏi database **một** lần cho phần đánh giá.

<details>
<summary><b>Gợi ý</b></summary>

Hai trường cùng cần một dữ liệu. `averageStars` có thể tính từ kết quả đã nạp nếu `Course` mang theo danh sách đánh giá, hoặc dùng một `DataLoader` chung.

</details>

<details>
<summary><b>Lời giải</b></summary>

Hai phương thức `@BatchMapping` riêng sẽ hỏi **hai** lần. Đăng ký một `DataLoader` rồi dùng chung:

```java
public ReviewController(BatchLoaderRegistry registry, ReviewRepository reviews) {
    registry.<Long, List<Review>>forName("reviews")
            .registerMappedBatchLoader((courseIds, env) -> Mono.fromCallable(() -> reviews.findByCourseIds(courseIds)));
}

@SchemaMapping
public CompletableFuture<List<Review>> reviews(Course course, DataLoader<Long, List<Review>> reviews) {
    return reviews.load(course.id());
}

@SchemaMapping
public CompletableFuture<Double> averageStars(Course course, DataLoader<Long, List<Review>> reviews) {
    return reviews.load(course.id())
            .thenApply(list -> list.stream().mapToInt(Review::stars).average().orElse(0));
}
```

`DataLoader` gom mọi lời `load` trong một lượt và nhớ kết quả, nên mã khóa nào cũng chỉ được hỏi một lần. `@BatchMapping` chính là cách viết gọn của thứ này.

</details>

### 9.3. Khó: Ở lại hay chuyển?

Trung tâm Sao Mai có 40 API REST, một trang web và một ứng dụng điện thoại. Nhóm muốn chuyển hết sang GraphQL vì "ứng dụng phải gọi sáu API cho trang chủ". Bạn khuyên gì?

<details>
<summary><b>Lời giải</b></summary>

Vấn đề chỉ nằm ở **trang chủ**, không phải ở 40 API. Hai cách ít tốn hơn:

1. Thêm một API `GET /home` gom sẵn sáu phần, gọi song song ở phía máy chủ. Một buổi chiều là xong.
2. Nếu nhiều màn hình cùng gặp chuyện này và thay đổi liên tục, đặt GraphQL **phía trước**, gọi lại các service đang có. API REST cũ vẫn giữ cho đối tác và các dịch vụ khác.

Viết lại 40 API đang chạy tốt là đổi rủi ro lớn lấy lợi ích nhỏ. Chọn công nghệ theo vấn đề, không theo trào lưu.

</details>

---

## 10. Câu hỏi ôn tập

### Ý tưởng

<details>
<summary><b>Câu 1:</b> GraphQL khác REST ở điểm cốt lõi nào?</summary>

Người gọi quyết định nhận những trường nào, thay vì máy chủ.

</details>

<details>
<summary><b>Câu 2:</b> Over-fetching là gì?</summary>

Nhận về nhiều dữ liệu hơn mức cần.

</details>

<details>
<summary><b>Câu 3:</b> Under-fetching là gì?</summary>

Một lần gọi không đủ, phải gọi thêm API khác.

</details>

<details>
<summary><b>Câu 4:</b> Schema dùng để làm gì?</summary>

Mô tả mọi kiểu dữ liệu và thao tác. Là hợp đồng giữa hai bên và là tài liệu.

</details>

<details>
<summary><b>Câu 5:</b> Ba loại thao tác của GraphQL?</summary>

Query để đọc, Mutation để ghi, Subscription để nhận dữ liệu liên tục.

</details>

<details>
<summary><b>Câu 6:</b> Dấu <code>!</code> trong schema nghĩa là gì?</summary>

Không bao giờ `null`.

</details>

<details>
<summary><b>Câu 7:</b> <code>[Course!]!</code> đọc thế nào?</summary>

Danh sách không null, các phần tử bên trong cũng không null.

</details>

### Spring Boot

<details>
<summary><b>Câu 8:</b> File schema đặt ở đâu?</summary>

`src/main/resources/graphql/`, đuôi `.graphqls`.

</details>

<details>
<summary><b>Câu 9:</b> Mọi truy vấn gửi tới địa chỉ nào?</summary>

`POST /graphql`.

</details>

<details>
<summary><b>Câu 10:</b> <code>@QueryMapping</code> nối với schema bằng gì?</summary>

Tên phương thức trùng tên trường trong `type Query`.

</details>

<details>
<summary><b>Câu 11:</b> <code>@SchemaMapping</code> dùng khi nào?</summary>

Lấy dữ liệu cho một trường con của kiểu khác, như `teacher` của `Course`.

</details>

<details>
<summary><b>Câu 12:</b> Trường nào không cần viết phương thức?</summary>

Trường trùng tên với thuộc tính của object trả về.

</details>

<details>
<summary><b>Câu 13:</b> <code>@Argument</code> làm gì?</summary>

Lấy tham số của truy vấn.

</details>

<details>
<summary><b>Câu 14:</b> GraphiQL là gì?</summary>

Trang thử truy vấn trên trình duyệt, có gợi ý và tài liệu.

</details>

### N+1

<details>
<summary><b>Câu 15:</b> Vì sao GraphQL dễ dính N+1?</summary>

Trường con được lấy riêng cho từng object cha.

</details>

<details>
<summary><b>Câu 16:</b> <code>@BatchMapping</code> giải quyết bằng cách nào?</summary>

Gom mọi object cha lại, gọi phương thức một lần với cả danh sách.

</details>

<details>
<summary><b>Câu 17:</b> 50 khóa học, <code>teacher</code> dùng <code>@SchemaMapping</code>, hỏi database mấy lần?</summary>

51 lần.

</details>

<details>
<summary><b>Câu 18:</b> <code>DataLoader</code> làm gì?</summary>

Gom các yêu cầu theo khóa thành một lần nạp và nhớ kết quả trong request đó.

</details>

### Lỗi

<details>
<summary><b>Câu 19:</b> Truy vấn sai thì mã HTTP là gì?</summary>

Vẫn 200. Lỗi nằm trong trường `errors`.

</details>

<details>
<summary><b>Câu 20:</b> Có thể vừa có <code>data</code> vừa có <code>errors</code> không?</summary>

Có, khi một phần thành công và một phần hỏng.

</details>

<details>
<summary><b>Câu 21:</b> Đổi ngoại lệ thành lỗi rõ ràng bằng gì?</summary>

`@GraphQlExceptionHandler`.

</details>

<details>
<summary><b>Câu 22:</b> Trường bắt buộc mà trả về <code>null</code> thì sao?</summary>

Lỗi lan lên object cha, có thể làm cả `data` thành `null`.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao nên gửi dữ liệu qua <code>variables</code>?</summary>

Không phải ghép chuỗi, tránh lỗi và tránh chèn truy vấn lạ.

</details>

### Cẩn thận và lựa chọn

<details>
<summary><b>Câu 24:</b> Truy vấn lồng quá sâu nguy hiểm thế nào, chặn bằng gì?</summary>

Dữ liệu nhân lên theo từng tầng. Giới hạn độ sâu và độ phức tạp.

</details>

<details>
<summary><b>Câu 25:</b> Phân quyền GraphQL đặt ở đâu?</summary>

Trên phương thức, bằng `@PreAuthorize`, vì mọi thứ chung một địa chỉ.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao dùng bộ nhớ đệm HTTP khó hơn REST?</summary>

Mọi truy vấn đều là `POST` tới một địa chỉ.

</details>

<details>
<summary><b>Câu 27:</b> Đổi API GraphQL có cần phiên bản không?</summary>

Thường không: thêm trường mới, đánh dấu `@deprecated` trường cũ.

</details>

<details>
<summary><b>Câu 28:</b> Tải file lên có nên dùng GraphQL?</summary>

Không, dùng một API REST bên cạnh.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào GraphQL đáng dùng?</summary>

Nhiều loại giao diện, màn hình cần dữ liệu lồng nhau và thay đổi thường xuyên.

</details>

<details>
<summary><b>Câu 30:</b> Khi nào REST tốt hơn?</summary>

API công khai, dịch vụ gọi nhau, thao tác đơn giản, cần bộ nhớ đệm.

</details>

---

| [« Bài 5: WebFlux](./05-webflux.md) | [Về đầu trang](#bài-6-api-theo-ý-người-gọi-với-graphql-graphql) | [Về lộ trình Spring Boot »](../basics/01-overview.md#lộ-trình-toàn-bộ-spring-boot) |
| :--- | :---: | ---: |
