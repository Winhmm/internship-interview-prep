# Bài 5: Tải đúng thứ cần dùng (Fetching & Projections)

> **Spring Boot · Data · Bài 5/13**
>
> Trang danh sách khóa học chạy tốt với 10 dòng, tới 200 dòng thì mất ba giây. Code không sai, chỉ là nó gửi **201 câu SQL** thay vì một. Đây là vấn đề hiệu năng **số một** của mọi dự án dùng JPA. Bài này dạy cách phát hiện, bốn cách chữa, và cách chỉ lấy đúng những cột cần thiết.

**Sau bài này bạn sẽ nắm được:**

- [x] Đếm số câu SQL thật sự được gửi, thay vì đoán
- [x] Chữa N+1 bằng `JOIN FETCH`, `@EntityGraph`, batch fetching
- [x] Tránh hai cái bẫy: nhân dòng và phân trang trong bộ nhớ
- [x] Lấy đúng cột cần dùng bằng projection
- [x] Chọn đúng cách cho từng màn hình

**Bản đồ bài học:**

```mermaid
mindmap
  root((Tải dữ liệu))
    N cộng 1
      Phát hiện
      Đếm SQL
    Bốn cách chữa
      JOIN FETCH
      EntityGraph
      Batch size
      Projection
    Bẫy
      Hai danh sách
      Fetch và phân trang
    Projection
      Record
      Interface
      Gộp số liệu
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Bật `show-sql`, mở một trang danh sách, rồi **đếm**. Con số luôn gây bất ngờ.
> 2. Khi dạy, cho một bạn đóng vai chị Thư chạy xuống kho lấy từng hồ sơ một, một bạn khác cầm danh sách xuống lấy một lượt. Bấm giờ cả hai.
> 3. Hỏi trước khi viết truy vấn: "Màn hình này hiện **những cột nào**?"

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 3: Quan hệ một nhiều](./03-one-to-many.md), [JOIN trong SQL](../../database/sql/05-joins.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cấu hình database như [bài 1](./01-entity-manager-and-persistence-context.md#11-chuẩn-bị).
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Database là **MySQL 8**, Hibernate ORM 7.4.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Nhìn tận mắt N+1](#1-nhìn-tận-mắt-n1)
2. [Ba cách tải kèm quan hệ](#2-ba-cách-tải-kèm-quan-hệ)
3. [Hai cái bẫy của JOIN FETCH](#3-hai-cái-bẫy-của-join-fetch)
4. [Projection: chỉ lấy cột cần dùng](#4-projection-chỉ-lấy-cột-cần-dùng)
5. [Chọn cách nào?](#5-chọn-cách-nào)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp](#8-ví-dụ-tổng-hợp)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Giám đốc bảo chị Thư: "Cho tôi danh sách các khóa học, kèm **tên giáo viên** của từng khóa".

Chị xuống kho, lấy lên **một xấp** 20 tờ lịch. Đặt lên bàn, đọc tờ đầu: "Giáo viên số 7". Chị xuống kho tìm hồ sơ số 7. Lên. Tờ thứ hai: "Giáo viên số 3". Xuống. Lên. Tờ thứ ba...

Hết hai mươi tờ, chị đi **21 chuyến**. Mỗi chuyến chỉ một phút, nhưng cộng lại hết nửa buổi sáng.

Hôm sau chị khôn hơn. Trước khi xuống, chị hỏi: "Anh cần gì nữa không?". Giám đốc nói: "Tên giáo viên". Chị xuống **một chuyến**, lấy cả hai thứ kẹp sẵn vào nhau.

Hôm sau nữa, chị hỏi kỹ hơn: "Anh cần cả hồ sơ, hay chỉ cần **cái tên**?". "Chỉ tên khóa và tên thầy thôi". Chị khỏi ôm hai mươi tập hồ sơ dày, chỉ mang lên **một tờ giấy** ghi hai cột.

![Chị Thư đi 21 chuyến, đi một chuyến ôm cả xấp, và đi một chuyến với một tờ giấy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/05-story.png)

Đối chiếu sang JPA:

- 21 chuyến là **N+1**: một câu lấy danh sách, cộng N câu lấy thứ đi kèm.
- Một chuyến lấy cả hai là **`JOIN FETCH`** hoặc **`@EntityGraph`**.
- Gom số hồ sơ lại, mỗi chuyến lấy nhiều cái là **batch fetching**.
- Một tờ giấy hai cột là **projection**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **N+1** | Một câu lấy danh sách rồi N câu lấy phần đi kèm | 21 chuyến xuống kho |
| **`JOIN FETCH`** | Truy vấn lấy luôn quan hệ trong một câu | Kẹp sẵn hai thứ |
| **`@EntityGraph`** | Nói tên quan hệ cần tải, không phải viết JPQL | Ghi chú "nhớ lấy kèm" |
| **Batch fetching** | Gom nhiều `id` vào một câu `IN` | Cầm danh sách số xuống kho |
| **Projection** | Chỉ lấy một số cột, không lấy cả entity | Tờ giấy hai cột |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4 | Phát hiện và chữa N+1, viết projection |
| **Lần hai** | 3, 5 | Tránh bẫy hai danh sách, bẫy phân trang, chọn đúng cách |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về batch size, `Hibernate.isInitialized`, native query |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Nhìn tận mắt N+1

### 1.1. Đoạn code vô tội

```java
// Teacher.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "teachers")
public class Teacher {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String biography;

    protected Teacher() { }
    public Teacher(String name) { this.name = name; this.biography = "Tiểu sử rất dài của " + name; }
    public String getName() { return name; }
}
```

```java
// Course.java
package com.example.demo;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.OneToMany;
import jakarta.persistence.Table;

import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "courses")
public class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "teacher_id")
    private Teacher teacher;

    @OneToMany(mappedBy = "course", cascade = CascadeType.ALL)
    private List<Review> reviews = new ArrayList<>();

    protected Course() { }
    public Course(String title, Teacher teacher) { this.title = title; this.teacher = teacher; }
    public void addReview(int stars) { reviews.add(new Review(this, stars)); }
    public String getTitle() { return title; }
    public Teacher getTeacher() { return teacher; }
    public List<Review> getReviews() { return reviews; }
}
```

```java
// Review.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "reviews")
public class Review {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private int stars;
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "course_id")
    private Course course;

    protected Review() { }
    Review(Course course, int stars) { this.course = course; this.stars = stars; }
    public int getStars() { return stars; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.List;

public interface CourseRepository extends JpaRepository<Course, Long> {

    @Query("SELECT c FROM Course c JOIN FETCH c.teacher")
    List<Course> findAllWithTeacher();

    @EntityGraph(attributePaths = "teacher")
    List<Course> findAllByOrderByTitle();
}
```

Một class nhỏ để **đếm** số câu SQL, dùng thống kê có sẵn của Hibernate (cần `hibernate.generate_statistics=true`):

```java
// SqlCounter.java
package com.example.demo;

import jakarta.persistence.EntityManagerFactory;
import org.hibernate.SessionFactory;
import org.hibernate.stat.Statistics;
import org.springframework.stereotype.Component;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

@Component
public class SqlCounter {
    private final Statistics statistics;
    private final TransactionTemplate transaction;

    public SqlCounter(EntityManagerFactory factory, PlatformTransactionManager manager) {
        this.statistics = factory.unwrap(SessionFactory.class).getStatistics();
        this.transaction = new TransactionTemplate(manager);
    }

    public void count(String label, Runnable work) {
        statistics.clear();
        transaction.executeWithoutResult(status -> work.run());
        System.out.println(label + ": " + statistics.getPrepareStatementCount() + " câu SQL");
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        CourseRepository courses = context.getBean(CourseRepository.class);
        SqlCounter counter = context.getBean(SqlCounter.class);

        counter.count("(chuẩn bị 20 khóa, 20 thầy)", () -> {
            EntityManager em = context.getBean(EntityManager.class);
            for (int i = 1; i <= 20; i++) {
                Teacher teacher = new Teacher("Thầy " + i);
                em.persist(teacher);
                Course course = new Course("Khóa " + i, teacher);
                course.addReview(5);
                course.addReview(4);
                em.persist(course);
            }
        });

        counter.count("findAll rồi đọc tên thầy", () ->
                courses.findAll().forEach(c -> c.getTeacher().getName()));
        counter.count("JOIN FETCH", () ->
                courses.findAllWithTeacher().forEach(c -> c.getTeacher().getName()));
        counter.count("@EntityGraph", () ->
                courses.findAllByOrderByTitle().forEach(c -> c.getTeacher().getName()));
    }
}
```

**Kết quả:**

```text
(chuẩn bị 20 khóa, 20 thầy): 80 câu SQL
findAll rồi đọc tên thầy: 21 câu SQL
JOIN FETCH: 1 câu SQL
@EntityGraph: 1 câu SQL
```

**21 so với 1.** Dòng `c.getTeacher().getName()` trông như đọc bộ nhớ, thật ra là một chuyến xuống kho. Với 200 khóa là 201 câu, và nếu database ở máy khác, mỗi câu mất 1 tới 2 mili giây chỉ để đi và về.

### 1.2. Vì sao khó phát hiện?

- Trên máy bạn có 5 dòng dữ liệu nên vẫn nhanh.
- Kết quả **luôn đúng**, chỉ chậm.
- Nếu các khóa cùng một thầy, cache cấp một che bớt, số câu ít hơn thực tế.

Vì vậy hãy viết test **đếm số câu SQL** cho những màn hình quan trọng, dùng đúng `SqlCounter` ở trên.

---

## 2. Ba cách tải kèm quan hệ

### 2.1. `JOIN FETCH`

```java
@Query("SELECT c FROM Course c JOIN FETCH c.teacher")
List<Course> findAllWithTeacher();
```

Khác `JOIN` thường ở chữ `FETCH`: `JOIN` chỉ để **lọc**, `JOIN FETCH` mới **mang dữ liệu về**. Khóa học có thể chưa có thầy thì dùng `LEFT JOIN FETCH`, nếu không các khóa đó biến mất khỏi kết quả.

### 2.2. `@EntityGraph`

Cùng hiệu quả, không phải viết JPQL, ghép được với tên phương thức:

```java
@EntityGraph(attributePaths = "teacher")
List<Course> findAllByOrderByTitle();

@EntityGraph(attributePaths = {"teacher", "teacher.profile"})     // đi sâu nhiều tầng
Optional<Course> findWithTeacherById(Long id);
```

`@EntityGraph` luôn dùng `LEFT JOIN`.

### 2.3. Batch fetching: một dòng cấu hình cho cả dự án

```properties
spring.jpa.properties.hibernate.default_batch_fetch_size=50
```

Không đổi dòng code nào. Khi cần thầy của khóa đầu tiên, Hibernate nhìn quanh xem trên bàn còn khóa nào chưa tải thầy, rồi hỏi **50 người một lượt** bằng `WHERE id IN (...)`:

```java
// DemoApplication.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        CourseRepository courses = context.getBean(CourseRepository.class);
        SqlCounter counter = context.getBean(SqlCounter.class);
        counter.count("(chuẩn bị)", () -> {
            EntityManager em = context.getBean(EntityManager.class);
            for (int i = 1; i <= 20; i++) {
                Teacher teacher = new Teacher("Thầy " + i);
                em.persist(teacher);
                Course course = new Course("Khóa " + i, teacher);
                course.addReview(5);
                course.addReview(4);
                em.persist(course);
            }
        });

        counter.count("đọc tên thầy", () ->
                courses.findAll().forEach(c -> c.getTeacher().getName()));
        counter.count("đọc tên thầy và đếm đánh giá", () ->
                courses.findAll().forEach(c -> { c.getTeacher().getName(); c.getReviews().size(); }));
    }
}
```

**Kết quả:**

```text
(chuẩn bị): 80 câu SQL
đọc tên thầy: 2 câu SQL
đọc tên thầy và đếm đánh giá: 3 câu SQL
```

Hai câu, và ba câu khi thêm danh sách đánh giá. Không tốt bằng một câu, nhưng nó **cứu cả những chỗ bạn quên**. Rất đáng bật cho mọi dự án.

---

## 3. Hai cái bẫy của `JOIN FETCH`

### 3.1. Fetch hai danh sách cùng lúc

Khóa học có `reviews` và `lessons`, cả hai là `List`. `JOIN FETCH` cả hai thì Hibernate từ chối:

```java
// Course.java
package com.example.demo;

import jakarta.persistence.ElementCollection;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "courses")
public class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @ElementCollection
    private List<String> reviews = new ArrayList<>();
    @ElementCollection
    private List<String> lessons = new ArrayList<>();
}
```

```java
// DemoApplication.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        EntityManager em = SpringApplication.run(DemoApplication.class, args).getBean(EntityManager.class);
        try {
            em.createQuery("SELECT c FROM Course c LEFT JOIN FETCH c.reviews LEFT JOIN FETCH c.lessons", Course.class)
                    .getResultList();
        } catch (IllegalArgumentException e) {
            System.out.println("Loại lỗi: " + e.getCause().getClass().getSimpleName());
            System.out.println(e.getCause().getMessage());
        }
    }
}
```

**Kết quả:**

```text
Loại lỗi: MultipleBagFetchException
cannot simultaneously fetch multiple bags: [com.example.demo.Course.lessons, com.example.demo.Course.reviews]
```

Lý do: 10 đánh giá và 20 bài học ghép với nhau thành **200 dòng** cho một khóa. Đổi sang `Set` thì hết lỗi nhưng vẫn kéo về 200 dòng. Cách đúng: fetch **một** danh sách, danh sách kia để batch fetching lo.

### 3.2. Fetch danh sách kèm phân trang

`JOIN FETCH` một danh sách rồi thêm `Pageable`: một khóa học có 10 đánh giá chiếm 10 dòng, nên `LIMIT 20` của database không còn nghĩa là "20 khóa học". Hibernate đành **tải tất cả lên bộ nhớ** rồi tự cắt, kèm cảnh báo:

```text
HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory
```

Bảng có một triệu dòng thì ứng dụng hết bộ nhớ. Cách đúng là **hai bước**: lấy trang `id` trước, rồi tải đầy đủ theo các `id` đó:

```java
@Query("SELECT c.id FROM Course c ORDER BY c.id")
Page<Long> findIds(Pageable pageable);

@Query("SELECT c FROM Course c LEFT JOIN FETCH c.reviews WHERE c.id IN :ids ORDER BY c.id")
List<Course> findWithReviews(Collection<Long> ids);
```

Fetch **một đối tượng** (`@ManyToOne`) kèm phân trang thì không sao, vì mỗi khóa chỉ có một thầy, số dòng không đổi.

> [!TIP]
> Muốn chặn hẳn tai nạn này, đặt `spring.jpa.properties.hibernate.query.fail_on_pagination_over_collection_fetch=true`. Khi đó nó ném lỗi thay vì âm thầm tải cả bảng.

---

## 4. Projection: chỉ lấy cột cần dùng

Màn hình danh sách chỉ hiện tên khóa và tên thầy. Vậy mà `JOIN FETCH` kéo về cả tiểu sử dài mấy trang của thầy. Projection lấy **đúng những gì cần**, và không tạo entity nào để theo dõi.

### 4.1. Bằng `record`

Cách nên dùng mặc định. Kiểu trả về là `record`, truy vấn liệt kê đúng thứ tự:

```java
// Teacher.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "teachers")
public class Teacher {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String biography;
    protected Teacher() { }
    public Teacher(String name) { this.name = name; this.biography = "rất dài"; }
}
```

```java
// Course.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "courses")
public class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "teacher_id")
    private Teacher teacher;
    protected Course() { }
    public Course(String title, Teacher teacher) { this.title = title; this.teacher = teacher; }
}
```

```java
// Review.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "reviews")
public class Review {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private int stars;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "course_id")
    private Course course;
    protected Review() { }
    public Review(Course course, int stars) { this.course = course; this.stars = stars; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.List;

public interface CourseRepository extends JpaRepository<Course, Long> {

    record CourseRow(Long id, String title, String teacherName) { }

    @Query("SELECT c.id, c.title, c.teacher.name FROM Course c ORDER BY c.id")
    List<CourseRow> findRows();

    record CourseRating(String title, long reviews, double average) { }

    @Query("""
            SELECT c.title, COUNT(r), COALESCE(AVG(r.stars), 0)
            FROM Course c LEFT JOIN Review r ON r.course = c
            GROUP BY c.id, c.title ORDER BY c.id
            """)
    List<CourseRating> findRatings();

    interface TitleOnly { String getTitle(); }

    List<TitleOnly> findByTitleContaining(String text);
}
```

```java
// DemoApplication.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

import java.util.stream.Stream;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        CourseRepository courses = context.getBean(CourseRepository.class);
        new TransactionTemplate(context.getBean(PlatformTransactionManager.class)).executeWithoutResult(s -> {
            Teacher binh = new Teacher("Thầy Bình");
            Course math = new Course("Toán 9", binh), english = new Course("Anh 9", binh);
            Stream.of(binh, math, english, new Review(math, 5), new Review(math, 4)).forEach(em::persist);
        });

        System.out.println("--- hai cột");
        courses.findRows().forEach(System.out::println);
        System.out.println("--- gộp số liệu");
        courses.findRatings().forEach(System.out::println);
        System.out.println("--- interface");
        courses.findByTitleContaining("Toán").forEach(t -> System.out.println(t.getTitle()));
    }
}
```

**Kết quả:**

```text
--- hai cột
Hibernate: select c1_0.id,c1_0.title,t1_0.name from courses c1_0 join teachers t1_0 on t1_0.id=c1_0.teacher_id order by c1_0.id
CourseRow[id=1, title=Toán 9, teacherName=Thầy Bình]
CourseRow[id=2, title=Anh 9, teacherName=Thầy Bình]
--- gộp số liệu
Hibernate: select c1_0.title,count(r1_0.id),coalesce(avg(r1_0.stars),0) from courses c1_0 left join reviews r1_0 on r1_0.course_id=c1_0.id group by c1_0.id,c1_0.title order by c1_0.id
CourseRating[title=Toán 9, reviews=2, average=4.5]
CourseRating[title=Anh 9, reviews=0, average=0.0]
--- interface
Hibernate: select c1_0.title from courses c1_0 where c1_0.title like ? escape '\\'
Toán 9
```

Nhìn các câu `select`: **không có** `biography`. Truy vấn gộp số liệu tính xong trong database, chỉ trả về hai dòng, thay vì kéo mọi đánh giá lên rồi tính bằng Java.

### 4.2. Bằng interface

`TitleOnly` ở trên: chỉ khai báo getter, Spring Data tự viết truy vấn lấy đúng cột đó. Rất gọn cho vài cột của **cùng một bảng**.

> [!WARNING]
> Interface lồng nhau kiểu `getTeacher().getName()` trông tiện, nhưng Spring Data sẽ tải **cả** entity `Teacher`. Muốn lấy cột ở bảng khác thì dùng `record` kèm `@Query`.

### 4.3. Projection không sửa được

`record` không phải entity, không có dirty checking. Đó là ưu điểm: nhẹ và an toàn. Cần sửa thì tải entity.

---

## 5. Chọn cách nào?

![Bảng chọn cách tải theo từng màn hình](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/05-choose.png)

| Màn hình | Cách nên dùng |
| :--- | :--- |
| Danh sách, bảng, báo cáo: **chỉ đọc** | Projection bằng `record` |
| Mở một khóa để **sửa** | Entity, `@EntityGraph` cho quan hệ cần dùng |
| Chi tiết một khóa kèm danh sách đánh giá | Entity cộng truy vấn đánh giá có phân trang |
| Những chỗ còn lại, lỡ quên | `default_batch_fetch_size` đỡ hộ |

Thứ tự ưu tiên khi viết màn hình mới: **projection trước**, entity khi cần sửa.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Vì sao không để EAGER hết cho xong?

Với JPQL, EAGER **vẫn gây N+1**: Hibernate chạy câu của bạn trước, rồi đi tải từng quan hệ EAGER bằng câu riêng. Tệ hơn, giờ bạn không tắt được nó ở nơi không cần.

### 6.2. `Page`, `Slice` và `List`

`Page` chạy thêm một câu `count(*)` để biết tổng số trang. Màn hình kiểu "xem thêm" không cần tổng thì dùng `Slice`: nó lấy dư một dòng để biết còn trang sau hay không.

### 6.3. Native query với projection

```java
@NativeQuery("SELECT c.title AS title, COUNT(*) AS reviews FROM courses c JOIN reviews r ON r.course_id = c.id GROUP BY c.id")
List<TitleCount> countNative();          // TitleCount là interface có getTitle(), getReviews()
```

Tên cột phải khớp tên getter. Dùng khi cần thứ JPQL không có, như window function.

### 6.4. Biết một quan hệ đã được tải chưa?

`Hibernate.isInitialized(course.getReviews())` trả về `true` hoặc `false` mà **không** kích hoạt việc tải.

### 6.5. Tìm N+1 trong dự án đang chạy

- Log: `logging.level.org.hibernate.SQL=debug`, tìm các câu giống nhau lặp lại.
- Test: đếm bằng `Statistics` như mục 1.
- Máy chủ thật: công cụ theo dõi hiện số câu SQL mỗi request.

---

## 7. Đoán kết quả

### 7.1. Bao nhiêu câu SQL?

20 khóa học, **chỉ có 3 thầy** dạy tất cả. Dùng `findAll()` rồi đọc `getTeacher().getName()` trong một transaction. Không bật batch.

<details>
<summary><b>Xem đáp án</b></summary>

**4**: một câu lấy khóa học, ba câu lấy ba thầy. Thầy đã tải nằm sẵn trên bàn (cache cấp một). Đây là lý do N+1 dễ bị bỏ sót khi dữ liệu mẫu ít đa dạng.

</details>

### 7.2. Khóa học nào biến mất?

`SELECT c FROM Course c JOIN FETCH c.teacher` trên bảng có 10 khóa, trong đó 2 khóa chưa phân thầy. Kết quả mấy khóa?

<details>
<summary><b>Xem đáp án</b></summary>

**8.** `JOIN FETCH` là inner join. Phải dùng `LEFT JOIN FETCH` để giữ lại hai khóa chưa có thầy. Lỗi này đáng sợ vì không báo gì, chỉ thiếu dữ liệu.

</details>

---

## 8. Ví dụ tổng hợp

Màn hình quản lý: danh sách khóa học có phân trang, kèm tên thầy, số đánh giá, điểm trung bình. Đúng **hai** câu SQL dù dữ liệu lớn tới đâu: một câu lấy trang, một câu đếm.

```java
// Course.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "courses")
public class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    private String teacherName;
    protected Course() { }
    public Course(String title, String teacherName) { this.title = title; this.teacherName = teacherName; }
}
```

```java
// Review.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "reviews")
public class Review {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private int stars;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "course_id")
    private Course course;
    protected Review() { }
    public Review(Course course, int stars) { this.course = course; this.stars = stars; }
}
```

```java
// CourseRow.java
package com.example.demo;

public record CourseRow(Long id, String title, String teacher, long reviews, double average) { }
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

public interface CourseRepository extends JpaRepository<Course, Long> {

    @Query(value = """
            SELECT new com.example.demo.CourseRow(c.id, c.title, c.teacherName, COUNT(r), COALESCE(AVG(r.stars), 0.0))
            FROM Course c LEFT JOIN Review r ON r.course = c
            GROUP BY c.id, c.title, c.teacherName
            """,
            countQuery = "SELECT COUNT(c) FROM Course c")
    Page<CourseRow> findRows(Pageable pageable);
}
```

```java
// CourseController.java
package com.example.demo;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class CourseController {

    public record PageView<T>(List<T> items, int page, int totalPages, long totalItems) {
        static <T> PageView<T> of(Page<T> p) {
            return new PageView<>(p.getContent(), p.getNumber(), p.getTotalPages(), p.getTotalElements());
        }
    }

    private final CourseRepository courses;

    public CourseController(CourseRepository courses) { this.courses = courses; }

    @GetMapping("/courses")
    public PageView<CourseRow> list(@RequestParam(defaultValue = "0") int page,
                                    @RequestParam(defaultValue = "2") int size) {
        return PageView.of(courses.findRows(PageRequest.of(page, Math.min(size, 100), Sort.by("title"))));
    }
}
```

```console
$ curl "localhost:8080/courses?page=0&size=2"
{"items":[{"id":1,"title":"Anh 9","teacher":"Cô Lan","reviews":1,"average":3.0},{"id":2,"title":"Toán 9","teacher":"Thầy Bình","reviews":2,"average":4.5}],"page":0,"totalPages":2,"totalItems":3}
$ curl "localhost:8080/courses?page=1&size=2"
{"items":[{"id":3,"title":"Vẽ","teacher":"Cô Mai","reviews":0,"average":0.0}],"page":1,"totalPages":2,"totalItems":3}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
Hibernate: select c1_0.id,c1_0.title,c1_0.teacher_name,count(r1_0.id),coalesce(avg(r1_0.stars),0.0) from courses c1_0 left join reviews r1_0 on r1_0.course_id=c1_0.id group by c1_0.id,c1_0.title,c1_0.teacher_name order by c1_0.title limit ?
Hibernate: select count(c1_0.id) from courses c1_0
Hibernate: select c1_0.id,c1_0.title,c1_0.teacher_name,count(r1_0.id),coalesce(avg(r1_0.stars),0.0) from courses c1_0 left join reviews r1_0 on r1_0.course_id=c1_0.id group by c1_0.id,c1_0.title,c1_0.teacher_name order by c1_0.title limit ?,?
```

(Dữ liệu mẫu: ba khóa Anh 9, Toán 9, Vẽ.) Ở trang thứ hai chỉ có một câu SQL: Spring Data thấy trang cuối chưa đầy thì tự tính được tổng, khỏi đếm.

Đầu ra được gói trong `PageView` của mình. Đừng trả thẳng `Page` của Spring Data: cấu trúc JSON của nó dài và có thể đổi theo phiên bản.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Trang danh sách càng nhiều dữ liệu càng chậm | N+1 | `@EntityGraph`, projection, batch size |
| `MultipleBagFetchException` | `JOIN FETCH` hai `List` | Fetch một, cái kia để batch |
| Cảnh báo `HHH90003004 ... applying in memory` | Phân trang cùng `JOIN FETCH` danh sách | Hai bước: lấy `id` trước |
| Kết quả thiếu dòng | `JOIN FETCH` thay vì `LEFT JOIN FETCH` | Thêm `LEFT` |
| `could not extract ... no constructor` với projection | Kiểu trong `record` không khớp kiểu trả về | `COUNT` là `long`, `AVG` là `double` |
| Projection interface vẫn tải cả bảng khác | Getter lồng nhau | Dùng `record` với `@Query` |
| `query specified join fetching, but the owner was not present` | `JOIN FETCH` trong truy vấn không chọn entity cha | Bỏ `FETCH` khi dùng projection |

---

## 10. Tóm tắt nhanh

- **N+1**: một câu lấy danh sách, N câu lấy phần đi kèm. Kết quả đúng nhưng chậm.
- Đừng đoán, hãy **đếm** bằng `show-sql` hoặc `Statistics`.
- Chỉ đọc thì **projection**. Cần sửa thì entity với `JOIN FETCH` hoặc `@EntityGraph`.
- Bật `default_batch_fetch_size` cho cả dự án.
- `JOIN FETCH` **một** danh sách thôi, và **không** kèm phân trang.
- `LEFT JOIN FETCH` khi quan hệ có thể trống.
- EAGER không chữa được N+1.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Đọc log

Log của một trang in ra: một câu `select ... from orders limit 10`, rồi 10 câu `select ... from customers where id=?`. Bảng `customers` có 4 khách khác nhau trong 10 đơn này. Có gì vô lý không?

<details>
<summary><b>Xem đáp án</b></summary>

**Có.** Trong một transaction thì chỉ cần 4 câu, vì khách đã tải nằm trong cache cấp một. Ra 10 câu nghĩa là mỗi lần đọc nằm ở một transaction khác, nhiều khả năng đang chạy **ngoài** `@Transactional`. Có hai việc phải sửa: gom vào một transaction, và chữa N+1.

</details>

### 11.2. Vừa: Báo cáo doanh thu

Có `Sale(product, amount, soldOn)`. Viết projection trả về từng sản phẩm, số lượt bán và tổng tiền, chỉ lấy sản phẩm có tổng trên 50 000, cao nhất đứng đầu. Dữ liệu: trà 30 000 và 40 000, bánh 20 000, cà phê 60 000.

```text
ProductRevenue[product=trà, times=2, total=70000]
ProductRevenue[product=cà phê, times=1, total=60000]
```

<details>
<summary><b>Gợi ý</b></summary>

Lọc sau khi gộp thì dùng `HAVING`. `SUM` của cột `int` trả về kiểu `Long`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// Sale.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Sale {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String product;
    private int amount;
    protected Sale() { }
    public Sale(String product, int amount) { this.product = product; this.amount = amount; }
}
```

```java
// SaleRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.List;

public interface SaleRepository extends JpaRepository<Sale, Long> {

    record ProductRevenue(String product, long times, long total) { }

    @Query("""
            SELECT s.product, COUNT(s), SUM(s.amount) FROM Sale s
            GROUP BY s.product HAVING SUM(s.amount) > :minimum
            ORDER BY SUM(s.amount) DESC
            """)
    List<ProductRevenue> revenueAbove(long minimum);
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SaleRepository sales = SpringApplication.run(DemoApplication.class, args).getBean(SaleRepository.class);
        sales.saveAll(List.of(new Sale("trà", 30_000), new Sale("trà", 40_000),
                new Sale("bánh", 20_000), new Sale("cà phê", 60_000)));
        sales.revenueAbove(50_000).forEach(System.out::println);
    }
}
```

</details>

### 11.3. Khó: Test chặn N+1

Viết test để **không ai** lỡ đưa N+1 trở lại màn hình danh sách. Test phải thất bại nếu số câu SQL vượt quá 2, với 5 khóa và 5 thầy.

```text
CourseRepositoryTest
  [PASS] plainFindAllWouldFail()
  [PASS] listUsesAtMostTwoStatements()

Tests run: 2, Failures: 0
```

<details>
<summary><b>Gợi ý</b></summary>

`@DataJpaTest` khởi động đúng phần JPA. Lấy `Statistics` từ `EntityManagerFactory`. Nhớ `entityManager.flush()` rồi `clear()` sau khi tạo dữ liệu, nếu không mọi thứ nằm sẵn trên bàn và số câu luôn đẹp.

</details>

<details>
<summary><b>Lời giải</b></summary>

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
    protected Teacher() { }
    public Teacher(String name) { this.name = name; }
    public String getName() { return name; }
}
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
    @ManyToOne(fetch = FetchType.LAZY)
    private Teacher teacher;
    protected Course() { }
    public Course(Teacher teacher) { this.teacher = teacher; }
    public Teacher getTeacher() { return teacher; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface CourseRepository extends JpaRepository<Course, Long> {
    @EntityGraph(attributePaths = "teacher")
    List<Course> findAllByOrderById();
}
```

```java
// CourseRepositoryTest.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.hibernate.SessionFactory;
import org.hibernate.stat.Statistics;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;
import org.springframework.boot.jdbc.test.autoconfigure.AutoConfigureTestDatabase;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest(properties = "spring.jpa.properties.hibernate.generate_statistics=true")
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class CourseRepositoryTest {

    @Autowired CourseRepository courses;
    @Autowired EntityManager entityManager;

    @BeforeEach
    void prepare() {
        for (int i = 1; i <= 5; i++) {
            Teacher teacher = new Teacher("Thầy " + i);
            entityManager.persist(teacher);
            entityManager.persist(new Course(teacher));
        }
        entityManager.flush();
        entityManager.clear();                 // dọn bàn, để lần đọc sau là đọc thật
    }

    @Test
    void listUsesAtMostTwoStatements() {
        assertThat(statementsOf(() -> courses.findAllByOrderById().forEach(c -> c.getTeacher().getName())))
                .isLessThanOrEqualTo(2);
    }

    @Test
    void plainFindAllWouldFail() {
        assertThat(statementsOf(() -> courses.findAll().forEach(c -> c.getTeacher().getName())))
                .isEqualTo(6);
    }

    private long statementsOf(Runnable work) {
        Statistics statistics = entityManager.getEntityManagerFactory()
                .unwrap(SessionFactory.class).getStatistics();
        statistics.clear();
        work.run();
        return statistics.getPrepareStatementCount();
    }
}
```

Test thứ hai chứng minh cách đo có tác dụng: với `findAll` thường thì đúng là 6 câu.

</details>

---

## 12. Câu hỏi ôn tập

### N+1

<details>
<summary><b>Câu 1:</b> N+1 là gì?</summary>

Một câu SQL lấy danh sách N phần tử, rồi N câu nữa để lấy quan hệ của từng phần tử.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao N+1 khó phát hiện?</summary>

Kết quả vẫn đúng, và trên máy có ít dữ liệu nên vẫn nhanh. Chỉ khi nhiều dữ liệu mới chậm.

</details>

<details>
<summary><b>Câu 3:</b> Làm sao đếm số câu SQL?</summary>

Bật `show-sql` rồi nhìn log, hoặc dùng `Statistics.getPrepareStatementCount()` của Hibernate.

</details>

<details>
<summary><b>Câu 4:</b> 20 khóa học của 3 thầy, đọc tên thầy trong một transaction. Mấy câu SQL?</summary>

Bốn: một câu lấy khóa học, ba câu lấy ba thầy, nhờ cache cấp một.

</details>

<details>
<summary><b>Câu 5:</b> Đổi sang EAGER có chữa được N+1 không?</summary>

Không. Với JPQL, Hibernate vẫn tải từng quan hệ EAGER bằng câu riêng.

</details>

### Tải kèm

<details>
<summary><b>Câu 6:</b> <code>JOIN FETCH</code> khác <code>JOIN</code> thế nào?</summary>

`JOIN` chỉ dùng để lọc hoặc sắp xếp. `JOIN FETCH` mang luôn dữ liệu của quan hệ về.

</details>

<details>
<summary><b>Câu 7:</b> Khi nào phải viết <code>LEFT JOIN FETCH</code>?</summary>

Khi quan hệ có thể trống. Nếu không, các dòng đó biến mất khỏi kết quả.

</details>

<details>
<summary><b>Câu 8:</b> <code>@EntityGraph(attributePaths = "teacher")</code> làm gì?</summary>

Tải kèm `teacher` cho phương thức đó mà không cần viết JPQL.

</details>

<details>
<summary><b>Câu 9:</b> <code>default_batch_fetch_size=50</code> có tác dụng gì?</summary>

Khi cần tải quan hệ lazy, Hibernate gom tối đa 50 `id` vào một câu `IN`.

</details>

<details>
<summary><b>Câu 10:</b> Batch fetching hơn <code>JOIN FETCH</code> ở điểm nào?</summary>

Không cần sửa code, áp dụng cho cả dự án, và dùng được với nhiều danh sách cùng lúc.

</details>

### Bẫy

<details>
<summary><b>Câu 11:</b> <code>MultipleBagFetchException</code> xảy ra khi nào?</summary>

Khi `JOIN FETCH` hai `List` trong một truy vấn.

</details>

<details>
<summary><b>Câu 12:</b> Đổi hai <code>List</code> thành <code>Set</code> có phải cách hay không?</summary>

Hết lỗi nhưng số dòng vẫn nhân lên, 10 nhân 20 thành 200 dòng. Nên fetch một, cái kia để batch.

</details>

<details>
<summary><b>Câu 13:</b> <code>JOIN FETCH</code> danh sách kèm phân trang có vấn đề gì?</summary>

Hibernate tải toàn bộ lên bộ nhớ rồi mới cắt trang.

</details>

<details>
<summary><b>Câu 14:</b> Cách phân trang đúng khi cần kèm danh sách?</summary>

Lấy trang các `id` trước, rồi `JOIN FETCH` với `WHERE id IN (...)`.

</details>

<details>
<summary><b>Câu 15:</b> <code>JOIN FETCH</code> một <code>@ManyToOne</code> kèm phân trang có sao không?</summary>

Không sao, vì số dòng không đổi.

</details>

<details>
<summary><b>Câu 16:</b> Làm sao để ứng dụng báo lỗi thay vì âm thầm tải cả bảng?</summary>

Bật `hibernate.query.fail_on_pagination_over_collection_fetch=true`.

</details>

### Projection

<details>
<summary><b>Câu 17:</b> Projection là gì?</summary>

Chỉ lấy một số cột vào `record` hoặc interface, không tạo entity.

</details>

<details>
<summary><b>Câu 18:</b> Ba lợi ích của projection?</summary>

Ít cột hơn, không tốn công theo dõi thay đổi, và không vô tình kéo theo quan hệ lazy.

</details>

<details>
<summary><b>Câu 19:</b> Khi nào không dùng được projection?</summary>

Khi cần sửa dữ liệu rồi lưu, vì `record` không được theo dõi.

</details>

<details>
<summary><b>Câu 20:</b> <code>COUNT</code> và <code>AVG</code> trong JPQL trả về kiểu gì?</summary>

`COUNT` là `Long`, `AVG` là `Double`. `record` phải khai báo kiểu khớp.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao nên tính tổng trong SQL thay vì trong Java?</summary>

Database chỉ trả về vài dòng kết quả, thay vì gửi mọi dòng về để cộng.

</details>

<details>
<summary><b>Câu 22:</b> Projection interface có getter lồng nhau gặp vấn đề gì?</summary>

Spring Data tải cả entity bên kia, mất hết lợi ích.

</details>

<details>
<summary><b>Câu 23:</b> Có dùng <code>JOIN FETCH</code> trong truy vấn trả về projection được không?</summary>

Không. Chỉ dùng `JOIN` thường.

</details>

### Phân trang

<details>
<summary><b>Câu 24:</b> <code>Page</code> khác <code>Slice</code> ở đâu?</summary>

`Page` chạy thêm câu đếm để biết tổng. `Slice` chỉ biết còn trang sau hay không.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao cần <code>countQuery</code> riêng khi truy vấn có <code>GROUP BY</code>?</summary>

Câu đếm tự sinh từ truy vấn gộp thường sai hoặc chậm, nên viết riêng câu đếm đơn giản.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không trả thẳng <code>Page</code> ra JSON?</summary>

Cấu trúc dài, có thể đổi theo phiên bản. Gói vào kiểu riêng của mình.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao phải giới hạn <code>size</code> tối đa?</summary>

Khách có thể gửi `size=1000000` làm máy chủ tải cả bảng.

</details>

### Thực tế

<details>
<summary><b>Câu 28:</b> Màn hình danh sách chỉ đọc nên dùng gì?</summary>

Projection bằng `record`.

</details>

<details>
<summary><b>Câu 29:</b> Test chống N+1 cần chú ý gì khi chuẩn bị dữ liệu?</summary>

Phải `flush()` rồi `clear()`, nếu không dữ liệu nằm sẵn trong bộ nhớ và số câu luôn thấp.

</details>

<details>
<summary><b>Câu 30:</b> Kiểm tra một quan hệ lazy đã tải chưa mà không kích hoạt việc tải?</summary>

`Hibernate.isInitialized(course.getReviews())`.

</details>

---

| [« Bài 4: ManyToMany](./04-many-to-many.md) | [Về đầu trang](#bài-5-tải-đúng-thứ-cần-dùng-fetching--projections) | [Bài 6: Truy vấn động »](./06-dynamic-queries.md) |
| :--- | :---: | ---: |
