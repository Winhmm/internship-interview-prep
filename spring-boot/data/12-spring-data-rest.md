# Bài 12: API từ repository (Spring Data REST)

> **Spring Boot · Data · Bài 12/12**
>
> Viết controller chỉ để gọi thẳng `repository.findAll()`, `save()`, `deleteById()` là việc lặp đi lặp lại. **Spring Data REST** nhìn vào repository và tự tạo cả bộ API: xem, thêm, sửa, xóa, phân trang, tìm kiếm, kèm đường dẫn tới các dữ liệu liên quan. Bài này dạy cách dùng, cách **khóa bớt**, và khi nào thì đừng dùng.

**Sau bài này bạn sẽ nắm được:**

- [x] Có API đầy đủ mà không viết một controller nào
- [x] Đọc được JSON kiểu HAL với `_links` và `_embedded`
- [x] Ẩn bớt thao tác nguy hiểm, kiểm tra dữ liệu, thêm luật riêng
- [x] Tự thêm liên kết vào API của mình với Spring HATEOAS
- [x] Biết khi nào nên và không nên dùng

**Bản đồ bài học:**

```mermaid
mindmap
  root((Data REST))
    Tự sinh
      Xem và phân trang
      Thêm sửa xóa
      Tìm kiếm
      Quan hệ
    Đọc kết quả
      HAL
      links
      embedded
    Tùy chỉnh
      Đổi đường dẫn
      Ẩn thao tác
      Kiểm tra dữ liệu
      Projection
    HATEOAS
      EntityModel
      linkTo
    Khi nào dùng
      Trang quản trị
      Bản mẫu
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở trình duyệt vào địa chỉ gốc `/api`, rồi **chỉ bấm vào các đường dẫn** trong JSON để đi tiếp. Bạn sẽ hiểu ý tưởng của HATEOAS ngay.
> 2. Khi dạy, cho lớp đếm số dòng controller phải viết ở [bài REST controller](../basics/04-rest-controller.md), rồi so với bài này.
> 3. Đọc kỹ mục 4. Bật Data REST mà không khóa gì là mở toang cửa kho.

> [!NOTE]
> **Kiến thức cần có trước:** [HTTP và REST](../basics/02-http-and-json.md), [Bài 3: OneToMany](./03-one-to-many.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-data-rest`, `spring-boot-starter-data-jpa` và driver MySQL. Cấu hình database như [bài 1](./01-entity-manager-and-persistence-context.md#11-chuẩn-bị).
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Spring Data REST 5.2, Spring HATEOAS 3.2.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [API không cần controller](#1-api-không-cần-controller)
2. [Đọc JSON kiểu HAL](#2-đọc-json-kiểu-hal)
3. [Tìm kiếm, sửa, nối quan hệ](#3-tìm-kiếm-sửa-nối-quan-hệ)
4. [Khóa bớt trước khi mở cửa](#4-khóa-bớt-trước-khi-mở-cửa)
5. [Tự thêm liên kết với Spring HATEOAS](#5-tự-thêm-liên-kết-với-spring-hateoas)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Trung tâm Sao Mai mở thư viện nhỏ. Tuần đầu, học viên muốn mượn gì thì hỏi chị Thư. Chị đứng ở quầy, nghe, đi vào kệ, lấy ra, ghi sổ. Câu hỏi nào cũng y như nhau: "Có sách Toán 9 không chị?".

Anh Khang đề nghị: "Mình làm **thư viện tự phục vụ** đi." Kệ nào cũng gắn bảng tên. Cuốn sách nào cũng dán một tờ giấy ở bìa sau: "Sách cùng tác giả: **kệ B, ngăn 3**. Sách cùng môn: **kệ A, ngăn 1**". Học viên chỉ cần tới cửa, đọc bảng chỉ dẫn, đi theo mũi tên là tới nơi.

Chị Thư rảnh hẳn. Nhưng ngày thứ hai, có người mang trả sách rồi tiện tay **bỏ luôn hai cuốn vào thùng rác**. Tủ hồ sơ học phí cũng để ngay lối đi, ai cũng mở được.

Thế là chị Thư khóa tủ hồ sơ, treo bảng "Không tự ý bỏ sách". Tự phục vụ thì tiện, nhưng phải biết **cái gì** để tự phục vụ.

![Thư viện tự phục vụ: kệ có bảng tên, sách có giấy chỉ đường, tủ hồ sơ khóa lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/12-story.png)

Đối chiếu sang Spring Data REST:

- Chị Thư đứng quầy là **controller** chỉ biết chuyển lời.
- Kệ mở cho mọi người là **repository được xuất ra** thành API.
- Tờ giấy chỉ đường dán ở bìa sau là **`_links`**.
- Khóa tủ hồ sơ là **`exported = false`**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Spring Data REST** | Tự tạo API từ repository | Thư viện tự phục vụ |
| **Resource** | Một thứ có địa chỉ riêng trên API | Một cuốn sách ở một chỗ trên kệ |
| **HAL** | Quy ước viết JSON kèm liên kết | Mẫu tờ giấy chỉ đường |
| **HATEOAS** | Câu trả lời tự chỉ ra đi đâu tiếp | Đi theo mũi tên, không cần học thuộc |
| **Projection** | Bản rút gọn của dữ liệu | Thẻ sách ghi tên và tác giả |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Tạo API tự động, đọc HAL, dùng tìm kiếm và quan hệ |
| **Lần hai** | 4, 5 | Khóa bớt thao tác, kiểm tra dữ liệu, tự thêm liên kết |
| **Khi ôn phỏng vấn** | 6 | Trả lời "có nên dùng Spring Data REST không" |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. API không cần controller

Hai entity và hai repository. Không có class nào gắn `@RestController`:

```properties
# application.properties
spring.data.rest.base-path=/api
```

```java
// Course.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.ManyToOne;

@Entity
public class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private int fee;

    @ManyToOne(fetch = FetchType.LAZY)
    private Teacher teacher;

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public int getFee() { return fee; }
    public void setFee(int fee) { this.fee = fee; }
    public Teacher getTeacher() { return teacher; }
    public void setTeacher(Teacher teacher) { this.teacher = teacher; }
}
```

```java
// Teacher.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Teacher {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.repository.query.Param;

import java.util.List;

public interface CourseRepository extends JpaRepository<Course, Long> {
    List<Course> findByFeeLessThanEqual(@Param("fee") int fee);
}
```

```java
// TeacherRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface TeacherRepository extends JpaRepository<Teacher, Long> { }
```

```console
$ curl localhost:8080/api
{
  "_links" : {
    "courses" : {
      "href" : "http://localhost:8080/api/courses{?page,size,sort*}",
      "templated" : true
    },
    "teachers" : {
      "href" : "http://localhost:8080/api/teachers{?page,size,sort*}",
      "templated" : true
    },
    "profile" : {
      "href" : "http://localhost:8080/api/profile"
    }
  }
}
$ curl -X POST localhost:8080/api/teachers \
  -H 'Content-Type: application/json' \
  -d '{"name":"thầy Bình"}'
{
  "_links" : {
    "self" : {
      "href" : "http://localhost:8080/api/teachers/1"
    },
    "teacher" : {
      "href" : "http://localhost:8080/api/teachers/1"
    }
  },
  "name" : "thầy Bình"
}
$ curl -X POST localhost:8080/api/courses \
  -H 'Content-Type: application/json' \
  -d '{"title":"Toán 9","fee":800,"teacher":"/api/teachers/1"}'
{
  "_links" : {
    "self" : {
      "href" : "http://localhost:8080/api/courses/1"
    },
    "course" : {
      "href" : "http://localhost:8080/api/courses/1"
    },
    "teacher" : {
      "href" : "http://localhost:8080/api/courses/1/teacher"
    }
  },
  "fee" : 800,
  "title" : "Toán 9"
}
$ curl localhost:8080/api/courses/1
{
  "_links" : {
    "self" : {
      "href" : "http://localhost:8080/api/courses/1"
    },
    "course" : {
      "href" : "http://localhost:8080/api/courses/1"
    },
    "teacher" : {
      "href" : "http://localhost:8080/api/courses/1/teacher"
    }
  },
  "fee" : 800,
  "title" : "Toán 9"
}
$ curl localhost:8080/api/courses/1/teacher
  "name" : "thầy Bình"
```

Chỉ từ hai interface, ta có mười mấy địa chỉ API. Tên đường dẫn lấy từ tên entity, viết thường và chuyển sang **số nhiều** theo tiếng Anh: `Course` thành `courses`.

| Thao tác | Địa chỉ | Phương thức của repository |
| :--- | :--- | :--- |
| `GET /api/courses` | Danh sách, có phân trang | `findAll(Pageable)` |
| `GET /api/courses/1` | Một mục | `findById` |
| `POST /api/courses` | Thêm, trả `201` | `save` |
| `PUT /api/courses/1` | Thay toàn bộ | `save` |
| `PATCH /api/courses/1` | Sửa vài trường | `save` |
| `DELETE /api/courses/1` | Xóa | `delete` |
| `GET /api/courses/1/teacher` | Dữ liệu liên quan | Quan hệ JPA |
| `GET /api/courses/search/...` | Tìm kiếm | Phương thức `findBy...` |

---

## 2. Đọc JSON kiểu HAL

Thêm vài khóa rồi xem danh sách có phân trang:

```console
$ curl "localhost:8080/api/courses?size=2&sort=fee,desc"
{
  "_embedded" : {
    "courses" : [ {
      "_links" : {
        "self" : {
          "href" : "http://localhost:8080/api/courses/2"
        },
        "course" : {
          "href" : "http://localhost:8080/api/courses/2"
        },
        "teacher" : {
          "href" : "http://localhost:8080/api/courses/2/teacher"
        }
      },
      "fee" : 2500,
      "title" : "IELTS"
    }, {
      "_links" : {
        "self" : {
          "href" : "http://localhost:8080/api/courses/3"
        },
        "course" : {
          "href" : "http://localhost:8080/api/courses/3"
        },
        "teacher" : {
          "href" : "http://localhost:8080/api/courses/3/teacher"
        }
      },
      "fee" : 700,
      "title" : "Hóa 9"
    } ]
  },
  "_links" : {
    "first" : {
      "href" : "http://localhost:8080/api/courses?page=0&size=2&sort=fee,desc"
    },
    "self" : {
      "href" : "http://localhost:8080/api/courses?page=0&size=2&sort=fee,desc"
    },
    "next" : {
      "href" : "http://localhost:8080/api/courses?page=1&size=2&sort=fee,desc"
    },
    "last" : {
      "href" : "http://localhost:8080/api/courses?page=1&size=2&sort=fee,desc"
    },
    "profile" : {
      "href" : "http://localhost:8080/api/profile/courses"
    },
    "search" : {
      "href" : "http://localhost:8080/api/courses/search"
    }
  },
  "page" : {
    "number" : 0,
    "size" : 2,
    "totalElements" : 3,
    "totalPages" : 2
  }
}
```

Có ba phần, gọi là quy ước **HAL**:

- **`_embedded`**: dữ liệu thật.
- **`_links`**: những nơi có thể đi tiếp. `self` là địa chỉ của chính nó, `next` là trang sau.
- **`page`**: thông tin phân trang.

**HATEOAS** là tên gọi của ý tưởng "câu trả lời tự chỉ đường". Phía giao diện không cần tự ghép chuỗi `?page=1&size=2`, chỉ cần lấy `_links.next.href`. Hết trang thì không có `next`, nút "Trang sau" tự ẩn.

> [!NOTE]
> Bạn có để ý không có trường `id`? Với Data REST, **địa chỉ** chính là danh tính: `/api/courses/1`. Muốn hiện `id` thì cấu hình `exposeIdsFor(Course.class)` như ở mục 4.4.

---

## 3. Tìm kiếm, sửa, nối quan hệ

Mọi phương thức `findBy...` trong repository đều nằm dưới `/search`:

```console
$ curl localhost:8080/api/courses/search
{
  "_links" : {
    "findByFeeLessThanEqual" : {
      "href" : "http://localhost:8080/api/courses/search/findByFeeLessThanEqual{?fee}",
      "templated" : true
    },
    "self" : {
      "href" : "http://localhost:8080/api/courses/search"
    }
  }
}
$ curl "localhost:8080/api/courses/search/findByFeeLessThanEqual?fee=700"
      "fee" : 600,
      "title" : "Lý 9"
$ curl -X PATCH localhost:8080/api/courses/1 \
  -H 'Content-Type: application/json' \
  -d '{"fee":850}'
  "fee" : 850,
  "title" : "Toán 9"
$ curl -X PUT localhost:8080/api/courses/1 \
  -H 'Content-Type: application/json' \
  -d '{"title":"Toán 9A"}'
  "fee" : 0,
  "title" : "Toán 9A"
$ curl -s -o /dev/null -w "%{http_code}\n" -X PUT -H "Content-Type: text/uri-list" -d "/api/teachers/2" localhost:8080/api/courses/1/teacher
204
$ curl localhost:8080/api/courses/1/teacher
  "name" : "cô Hoa"
$ curl -s -o /dev/null -w "%{http_code}\n" -X DELETE localhost:8080/api/courses/2
200
```

- **`PATCH`** chỉ đụng tới trường được gửi. Tên khóa học giữ nguyên.
- **`PUT`** thay toàn bộ: thiếu `fee` thì `fee` về 0. Hầu hết trường hợp bạn cần `PATCH`.
- **`DELETE`** trả `200` kèm nội dung vừa xóa nếu request có header `Accept` (curl luôn gửi), còn không thì trả `204`.
- Quan hệ được trỏ bằng **địa chỉ**, không phải số. Đổi giáo viên là gửi địa chỉ của giáo viên mới với kiểu nội dung `text/uri-list`.

---

## 4. Khóa bớt trước khi mở cửa

Mặc định **mọi** repository `public` đều thành API, ai cũng xóa được. Đây là phần quan trọng nhất của bài.

### 4.1. Chỉ mở những gì được chọn

```properties
# application.properties
spring.data.rest.base-path=/api
spring.data.rest.detection-strategy=annotated
```

```java
// Course.java
package com.example.demo;

import com.fasterxml.jackson.annotation.JsonIgnore;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Positive;

@Entity
public class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotBlank(message = "Tên khóa học không được trống")
    private String title;

    @Positive(message = "Học phí phải lớn hơn 0")
    private int fee;

    @JsonIgnore
    private String internalNote = "chỉ nội bộ";

    protected Course() { }
    public Course(String title, int fee) { this.title = title; this.fee = fee; }
    public Long getId() { return id; }
    public String getTitle() { return title; }
    public int getFee() { return fee; }
    public String getInternalNote() { return internalNote; }
}
```

```java
// Payment.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Payment {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private int amount;
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.repository.query.Param;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;
import org.springframework.data.rest.core.annotation.RestResource;

import java.util.List;

@RepositoryRestResource(path = "khoa-hoc", collectionResourceRel = "courses")
public interface CourseRepository extends JpaRepository<Course, Long> {

    @RestResource(path = "theo-ten", rel = "theo-ten")
    List<Course> findByTitleContaining(@Param("ten") String title);

    @Override @RestResource(exported = false)
    void deleteById(Long id);

    @Override @RestResource(exported = false)
    void delete(Course course);
}
```

```java
// PaymentRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface PaymentRepository extends JpaRepository<Payment, Long> { }     // không gắn gì: không có API
```

```java
// DataRestConfig.java
package com.example.demo;

import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Lazy;
import org.springframework.data.rest.core.config.RepositoryRestConfiguration;
import org.springframework.data.rest.core.event.ValidatingRepositoryEventListener;
import org.springframework.data.rest.webmvc.config.RepositoryRestConfigurer;
import org.springframework.validation.beanvalidation.LocalValidatorFactoryBean;
import org.springframework.web.servlet.config.annotation.CorsRegistry;

@Configuration
public class DataRestConfig implements RepositoryRestConfigurer {

    private final LocalValidatorFactoryBean validator;
    public DataRestConfig(@Lazy LocalValidatorFactoryBean validator) { this.validator = validator; }

    @Override
    public void configureRepositoryRestConfiguration(RepositoryRestConfiguration config, CorsRegistry cors) {
        config.exposeIdsFor(Course.class);
    }

    @Override
    public void configureValidatingRepositoryEventListener(ValidatingRepositoryEventListener listener) {
        listener.addValidator("beforeCreate", validator);
        listener.addValidator("beforeSave", validator);
    }
}
```

```java
// CourseRules.java
package com.example.demo;

import org.springframework.data.rest.core.annotation.HandleAfterCreate;
import org.springframework.data.rest.core.annotation.RepositoryEventHandler;
import org.springframework.stereotype.Component;

@Component
@RepositoryEventHandler
public class CourseRules {

    @HandleAfterCreate
    public void announce(Course course) {
        System.out.println("đã mở khóa " + course.getTitle());
    }
}
```

```console
$ curl localhost:8080/api
{
  "_links" : {
    "courses" : {
      "href" : "http://localhost:8080/api/khoa-hoc{?page,size,sort*}",
      "templated" : true
    },
    "profile" : {
      "href" : "http://localhost:8080/api/profile"
    }
  }
}
$ curl -X POST localhost:8080/api/khoa-hoc \
  -H 'Content-Type: application/json' \
  -d '{"title":"Toán 9","fee":800}'
{
  "_links" : {
    "self" : {
      "href" : "http://localhost:8080/api/khoa-hoc/1"
    },
    "course" : {
      "href" : "http://localhost:8080/api/khoa-hoc/1"
    }
  },
  "title" : "Toán 9",
  "fee" : 800,
  "id" : 1
}
$ curl -s -o /dev/null -w "%{http_code}\n" -X DELETE localhost:8080/api/khoa-hoc/1
405
$ curl -s -o /dev/null -w "%{http_code}\n" localhost:8080/api/payments
404
$ curl -X POST localhost:8080/api/khoa-hoc \
  -H 'Content-Type: application/json' \
  -d '{"title":"","fee":-5}'
{
  "errors" : [ {
    "entity" : "Course",
    "invalidValue" : "",
    "message" : "Tên khóa học không được trống",
    "property" : "title"
  }, {
    "entity" : "Course",
    "invalidValue" : -5,
    "message" : "Học phí phải lớn hơn 0",
    "property" : "fee"
  } ]
}
$ curl "localhost:8080/api/khoa-hoc/search/theo-ten?ten=9"
      "title" : "Toán 9",
```

- `detection-strategy=annotated`: chỉ repository gắn `@RepositoryRestResource` mới có API. **Luôn bật.** `payments` vì vậy trả `404`.
- `@RestResource(exported = false)` trên `delete` và `deleteById`: xóa bị từ chối với `405`.
- `@JsonIgnore` giấu `internalNote`.

### 4.2. Kiểm tra dữ liệu

Data REST gọi kiểm tra theo **sự kiện**: `beforeCreate` (trước khi thêm), `beforeSave` (trước khi sửa). Phải tự nối validator như trong `DataRestConfig`, khi đó lỗi trả về `400` kèm danh sách. Không nối thì `@NotBlank` vẫn được Hibernate chặn lúc ghi, nhưng người dùng nhận lỗi `500` khó hiểu.

### 4.3. Thêm việc riêng

`@RepositoryEventHandler` với `@HandleBeforeCreate`, `@HandleAfterCreate`, `@HandleBeforeSave`, `@HandleBeforeDelete` là chỗ viết luật nhỏ: ghi log, gửi thông báo, điền giá trị mặc định. Các sự kiện này **chỉ** chạy khi gọi qua API của Data REST, gọi `repository.save` từ code thì không.

### 4.4. Phân quyền

Gắn thẳng `@PreAuthorize` lên phương thức repository, hoặc chặn theo địa chỉ trong `SecurityFilterChain`. Cách dùng ở [bài bảo mật](../basics/10-security-and-jwt.md).

---

## 5. Tự thêm liên kết với Spring HATEOAS

Không dùng Data REST mà vẫn muốn API có `_links`? Dùng riêng `spring-boot-starter-hateoas`. Liên kết được tạo từ chính phương thức controller, nên đổi đường dẫn thì liên kết tự đổi theo:

```java
// CourseView.java
package com.example.demo;

public record CourseView(Long id, String title, boolean open) { }
```

```java
// CourseController.java
package com.example.demo;

import org.springframework.hateoas.EntityModel;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

import static org.springframework.hateoas.server.mvc.WebMvcLinkBuilder.linkTo;
import static org.springframework.hateoas.server.mvc.WebMvcLinkBuilder.methodOn;

@RestController
@RequestMapping("/courses")
public class CourseController {

    private final Map<Long, CourseView> courses = Map.of(
            1L, new CourseView(1L, "Toán 9", true), 2L, new CourseView(2L, "Lý 9", false));

    @GetMapping("/{id}")
    public EntityModel<CourseView> one(@PathVariable Long id) {
        CourseView course = courses.get(id);
        EntityModel<CourseView> model = EntityModel.of(course,
                linkTo(methodOn(CourseController.class).one(id)).withSelfRel());
        if (course.open()) {
            model.add(linkTo(methodOn(CourseController.class).enroll(id)).withRel("enroll"));
        }
        return model;
    }

    @PostMapping("/{id}/enrollments")
    public ResponseEntity<Void> enroll(@PathVariable Long id) { return ResponseEntity.noContent().build(); }
}
```

```console
$ curl localhost:8080/courses/1
{
  "_links" : {
    "self" : {
      "href" : "http://localhost:8080/courses/1"
    },
    "enroll" : {
      "href" : "http://localhost:8080/courses/1/enrollments"
    }
  },
  "id" : 1,
  "title" : "Toán 9",
  "open" : true
}
$ curl localhost:8080/courses/2
{
  "_links" : {
    "self" : {
      "href" : "http://localhost:8080/courses/2"
    }
  },
  "id" : 2,
  "title" : "Lý 9",
  "open" : false
}
```

`methodOn(...)` không gọi phương thức thật. Nó tạo một bản giả của controller chỉ để **ghi lại** bạn định gọi gì, rồi đổi thành địa chỉ.

Khóa Lý 9 đã đóng nên **không có** liên kết `enroll`. Giao diện chỉ cần xem có liên kết đó không để hiện nút "Đăng ký". Luật "khi nào được đăng ký" nằm một chỗ ở máy chủ.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Khi nào nên dùng Spring Data REST?

![Khi nào dùng Data REST, khi nào viết controller](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/12-choose.png)

| Hợp | Không hợp |
| :--- | :--- |
| Trang quản trị nội bộ, danh mục đơn giản | Nghiệp vụ nhiều bước: đặt hàng, thanh toán |
| Làm bản mẫu trong một buổi chiều | API công khai cho đối tác |
| Dữ liệu gần như chỉ thêm, sửa, xóa | Hình dạng JSON phải khác bảng |

Lý do lớn nhất để tránh: API **dính chặt** vào entity. Đổi tên cột hay tên trường là API đổi theo, và ứng dụng điện thoại của khách hỏng.

### 6.2. Dùng cùng lúc với controller tự viết được không?

Được. Muốn thay một địa chỉ của Data REST bằng code của mình thì dùng `@RepositoryRestController` thay cho `@RestController`. Hoặc để hai phần ở hai tiền tố khác nhau, đơn giản hơn nhiều.

### 6.3. Projection là gì?

Một interface chỉ có vài hàm đọc, gắn `@Projection(name = "gon", types = Course.class)`, đặt cùng package với entity. Gọi `?projection=gon` để nhận bản rút gọn.

### 6.4. Vì sao phải đặt `base-path`?

Để các địa chỉ tự sinh không trộn với trang web và controller của bạn, và để viết luật bảo mật cho `/api/**` chỉ bằng một dòng.

### 6.5. Ngoài đời có mấy ai làm HATEOAS đầy đủ?

Không nhiều. Phần lớn API chỉ dùng JSON thường và tài liệu OpenAPI. Dù vậy, hai ý rất đáng mang theo: liên kết phân trang `next`, và "có liên kết nghĩa là được phép làm".

---

## 7. Đoán kết quả

### 7.1. Ai xóa được?

```java
public interface StudentRepository extends JpaRepository<Student, Long> { }
```

Dự án có Data REST với cấu hình mặc định, chưa có bảo mật. Một người lạ gửi `DELETE /students/5`.

<details>
<summary><b>Xem đáp án</b></summary>

**Xóa được.** Mặc định mọi repository `public` đều có API đủ thêm, sửa, xóa. Hãy bật `detection-strategy=annotated` và phân quyền trước khi đưa lên mạng.

</details>

### 7.2. `PUT` thiếu trường

Khóa học đang là `{"title":"Toán 9","fee":800}`. Gửi `PUT /api/courses/1` với `{"title":"Toán 9A"}`. Học phí còn bao nhiêu?

<details>
<summary><b>Xem đáp án</b></summary>

**0.** `PUT` là thay toàn bộ, trường không gửi về giá trị mặc định. Muốn chỉ đổi tên thì dùng `PATCH`.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Lộ dữ liệu không định công khai | Mọi repository đều được mở | `detection-strategy=annotated` |
| Dữ liệu sai trả về `500` | Chưa nối validator với sự kiện | `configureValidatingRepositoryEventListener` |
| Không thấy `id` trong JSON | Data REST dùng địa chỉ thay cho `id` | `exposeIdsFor(...)` |
| Gửi `"teacher": 1` thì báo lỗi | Quan hệ phải trỏ bằng địa chỉ | `"teacher": "/api/teachers/1"` |
| `@HandleBeforeCreate` không chạy | Gọi `repository.save` từ code, hoặc quên `@Component` | Chỉ chạy qua API của Data REST |
| JSON có `"hibernateLazyInitializer": { }` | Quan hệ `LAZY` trả về một proxy của Hibernate | `@JsonIgnoreProperties("hibernateLazyInitializer")` trên entity |
| `Could not generate CGLIB subclass of class java.lang.String` | `methodOn` trỏ tới phương thức trả về `String`, một class không kế thừa được | Trả về `ResponseEntity` hoặc `EntityModel` |
| Đổi tên trường làm hỏng ứng dụng di động | API dính với entity | Viết controller và DTO |

---

## 9. Tóm tắt nhanh

- Spring Data REST: có repository là có API đầy đủ theo chuẩn HAL.
- `_embedded` là dữ liệu, `_links` là chỉ đường, `page` là phân trang.
- `findBy...` nằm dưới `/search`. Quan hệ trỏ bằng địa chỉ.
- **Trước khi dùng**: `base-path`, `detection-strategy=annotated`, khóa thao tác xóa, nối validator, phân quyền.
- Hợp với trang quản trị và bản mẫu. Nghiệp vụ thật và API công khai thì viết controller với DTO.
- Spring HATEOAS dùng riêng được: `EntityModel`, `linkTo`, `methodOn`.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Ghép địa chỉ

Có `Book` và `BookRepository` với `findByAuthor(@Param("author") String author)`, `base-path=/api`. Viết địa chỉ cho: a) trang 2, mỗi trang 5 cuốn, sắp theo tên b) sách của tác giả "An" c) sửa riêng giá của cuốn số 3

<details>
<summary><b>Xem đáp án</b></summary>

a) `GET /api/books?page=1&size=5&sort=title` (trang đếm từ 0). b) `GET /api/books/search/findByAuthor?author=An`. c) `PATCH /api/books/3` với `{"price":...}`.

</details>

### 10.2. Vừa: Danh mục chỉ xem

Bảng `Subject` (môn học) cho mọi người xem, không ai được thêm, sửa, xóa qua API. Gợi ý: kế thừa `Repository` thay vì `JpaRepository` và chỉ khai báo phương thức đọc.

<details>
<summary><b>Lời giải</b></summary>

```java
// Subject.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Subject {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    public String getName() { return name; }
}
```

```java
// SubjectRepository.java
package com.example.demo;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.repository.Repository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

import java.util.Optional;

@RepositoryRestResource
public interface SubjectRepository extends Repository<Subject, Long> {
    Page<Subject> findAll(Pageable pageable);
    Optional<Subject> findById(Long id);
}
```

```console
$ curl localhost:8080/subjects
      "name" : "Toán"
      "name" : "Lý"
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST -H "Content-Type: application/json" -d '{"name":"Hóa"}' localhost:8080/subjects
405
$ curl -s -o /dev/null -w "%{http_code}\n" -X DELETE localhost:8080/subjects/1
405
```

Repository không có `save` và `delete` thì Data REST không thể mở chúng ra. Đây là cách chắc chắn nhất: **không có phương thức thì không có API**.

</details>

### 10.3. Khó: Chọn cách làm

Trung tâm cần: a) trang quản trị danh mục phòng học, b) API đăng ký khóa học có kiểm tra còn chỗ, trừ ví, gửi email, c) API cho ứng dụng của phụ huynh do công ty khác viết. Chọn Data REST hay controller cho từng cái, giải thích.

<details>
<summary><b>Xem đáp án</b></summary>

a) **Data REST**: chỉ thêm, sửa, xóa, người dùng là nội bộ. b) **Controller và service**: nhiều bước, một transaction, không phải "lưu một dòng". c) **Controller với DTO** và tài liệu OpenAPI: công ty khác phụ thuộc vào API, nên hình dạng JSON phải ổn định, không được đổi theo entity.

</details>

---

## 11. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Spring Data REST làm gì?</summary>

Tự tạo API REST đầy đủ từ các repository, không cần viết controller.

</details>

<details>
<summary><b>Câu 2:</b> Đường dẫn của <code>Course</code> mặc định là gì, vì sao?</summary>

`/courses`: tên entity viết thường, chuyển sang số nhiều tiếng Anh.

</details>

<details>
<summary><b>Câu 3:</b> Phương thức <code>findByFeeLessThanEqual</code> nằm ở địa chỉ nào?</summary>

`/courses/search/findByFeeLessThanEqual`.

</details>

<details>
<summary><b>Câu 4:</b> Phân trang và sắp xếp bằng tham số nào?</summary>

`page`, `size`, `sort`. Trang đếm từ 0.

</details>

<details>
<summary><b>Câu 5:</b> Thêm mới thành công trả mã gì?</summary>

`201 Created` kèm địa chỉ của mục vừa tạo.

</details>

### HAL và HATEOAS

<details>
<summary><b>Câu 6:</b> HAL là gì?</summary>

Quy ước viết JSON có `_links` cho liên kết và `_embedded` cho dữ liệu.

</details>

<details>
<summary><b>Câu 7:</b> HATEOAS nghĩa là gì?</summary>

Câu trả lời tự chỉ ra những việc và những nơi có thể đi tiếp.

</details>

<details>
<summary><b>Câu 8:</b> <code>_links.next</code> có ích gì cho giao diện?</summary>

Không phải tự ghép địa chỉ trang sau. Hết trang thì không có `next`.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao JSON của Data REST không có <code>id</code>?</summary>

Địa chỉ của mục đã là danh tính. Muốn hiện thì dùng `exposeIdsFor`.

</details>

<details>
<summary><b>Câu 10:</b> Đổi giáo viên của một khóa học bằng cách nào?</summary>

Gửi `PUT` tới `/courses/1/teacher` với địa chỉ của giáo viên mới, kiểu `text/uri-list`.

</details>

<details>
<summary><b>Câu 11:</b> <code>linkTo(methodOn(...))</code> có lợi gì so với ghép chuỗi?</summary>

Liên kết sinh ra từ chính phương thức controller, đổi đường dẫn thì tự đổi theo.

</details>

<details>
<summary><b>Câu 12:</b> <code>EntityModel</code> là gì?</summary>

Lớp bọc dữ liệu cùng với các liên kết của nó.

</details>

### Khóa bớt

<details>
<summary><b>Câu 13:</b> Mặc định repository nào được mở thành API?</summary>

Mọi repository `public`, trừ khi đổi `detection-strategy`.

</details>

<details>
<summary><b>Câu 14:</b> <code>detection-strategy=annotated</code> làm gì?</summary>

Chỉ mở repository có `@RepositoryRestResource`.

</details>

<details>
<summary><b>Câu 15:</b> Cấm xóa qua API thế nào?</summary>

Ghi đè `delete` và `deleteById`, gắn `@RestResource(exported = false)`.

</details>

<details>
<summary><b>Câu 16:</b> Gọi thao tác bị cấm thì nhận mã gì?</summary>

`405 Method Not Allowed`.

</details>

<details>
<summary><b>Câu 17:</b> Giấu một trường khỏi JSON bằng gì?</summary>

`@JsonIgnore`.

</details>

<details>
<summary><b>Câu 18:</b> Cách chắc chắn nhất để API chỉ đọc?</summary>

Kế thừa `Repository` và chỉ khai báo phương thức đọc.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao nên đặt <code>base-path</code>?</summary>

Tách API tự sinh khỏi phần còn lại, viết luật bảo mật dễ hơn.

</details>

<details>
<summary><b>Câu 20:</b> Kiểm tra dữ liệu với Data REST cần làm gì thêm?</summary>

Nối validator vào sự kiện `beforeCreate` và `beforeSave`.

</details>

<details>
<summary><b>Câu 21:</b> Không nối validator thì <code>@NotBlank</code> có tác dụng không?</summary>

Hibernate vẫn chặn lúc ghi, nhưng người dùng nhận lỗi `500` thay vì `400` rõ ràng.

</details>

<details>
<summary><b>Câu 22:</b> <code>@HandleBeforeCreate</code> chạy khi nào?</summary>

Trước khi Data REST lưu mục mới, chỉ khi gọi qua API của nó.

</details>

### Vận dụng

<details>
<summary><b>Câu 23:</b> <code>PUT</code> và <code>PATCH</code> khác nhau gì?</summary>

`PUT` thay toàn bộ, trường thiếu về mặc định. `PATCH` chỉ sửa trường được gửi.

</details>

<details>
<summary><b>Câu 24:</b> Projection dùng để làm gì?</summary>

Trả về bản rút gọn của dữ liệu, chọn bằng `?projection=tên`.

</details>

<details>
<summary><b>Câu 25:</b> Khi nào hợp dùng Data REST?</summary>

Trang quản trị nội bộ, danh mục, bản mẫu: những nơi chỉ thêm, sửa, xóa đơn giản.

</details>

<details>
<summary><b>Câu 26:</b> Khi nào không nên dùng?</summary>

Nghiệp vụ nhiều bước, API công khai, hoặc JSON phải khác cấu trúc bảng.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao API dính với entity là vấn đề?</summary>

Đổi tên trường hay cấu trúc bảng làm hỏng mọi bên đang dùng API.

</details>

<details>
<summary><b>Câu 28:</b> Có dùng chung Data REST và controller tự viết được không?</summary>

Được, nên để hai tiền tố khác nhau cho rõ ràng.

</details>

<details>
<summary><b>Câu 29:</b> Gửi <code>"teacher": 1</code> vì sao lỗi?</summary>

Data REST chờ địa chỉ của giáo viên, ví dụ `/api/teachers/1`.

</details>

<details>
<summary><b>Câu 30:</b> Phân quyền cho Data REST đặt ở đâu?</summary>

`@PreAuthorize` trên phương thức repository, hoặc luật theo địa chỉ trong `SecurityFilterChain`.

</details>

---

| [« Bài 11: Redis](./11-redis.md) | [Về đầu trang](#bài-12-api-từ-repository-spring-data-rest) | [Web, bài 1: Spring MVC và Thymeleaf »](../web/01-spring-mvc-and-thymeleaf.md) |
| :--- | :---: | ---: |
