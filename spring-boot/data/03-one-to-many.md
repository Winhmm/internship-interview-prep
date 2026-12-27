# Bài 3: Quan hệ một nhiều (@OneToMany & @ManyToOne)

> **Spring Boot · Data · Bài 3/13**
>
> Một giáo viên dạy nhiều khóa học, một khóa học có nhiều đánh giá, một đơn hàng có nhiều dòng. Đây là quan hệ **gặp nhiều nhất** trong mọi dự án. Phần căn bản đã giới thiệu `@ManyToOne`. Bài này đi hết phần còn lại: danh sách ở phía "một", lưu và xóa phần tử con, và những cái bẫy khiến Hibernate sinh ra SQL lạ.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết quan hệ hai chiều với `@ManyToOne` và `@OneToMany(mappedBy)`
- [x] Viết phương thức `add`, `remove` giữ hai phía khớp nhau
- [x] Thêm, xóa phần tử con qua cha bằng cascade và `orphanRemoval`
- [x] Biết vì sao `@OneToMany` một chiều dễ sinh SQL thừa
- [x] Xử lý `LazyInitializationException` đúng cách

**Bản đồ bài học:**

```mermaid
mindmap
  root((Một nhiều))
    Phía nhiều
      ManyToOne
      Giữ khóa ngoại
      LAZY
    Phía một
      OneToMany
      mappedBy
      add và remove
    Con sống theo cha
      Cascade ALL
      orphanRemoval
    Bẫy
      Một chiều
      Lazy lỗi
      equals và hashCode
      Danh sách quá dài
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Khóa ngoại **luôn** nằm ở phía "nhiều". Không có ngoại lệ. Từ đó suy ra ai giữ `@JoinColumn`.
> 2. Khi dạy, cho lớp vẽ bảng `courses` có cột `teacher_id`, rồi hỏi: "Muốn biết thầy Bình dạy gì thì nhìn cột nào?"
> 3. Với mỗi `@OneToMany` định viết, hãy hỏi: "Danh sách này có thể dài tới đâu?". Nếu câu trả lời là "vài nghìn" thì đừng viết.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2: OneToOne](./02-one-to-one.md) (khái niệm `mappedBy`, cascade), [equals và hashCode](../../java-core/collections/08-equals-and-hash-code.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cấu hình database như [bài 1](./01-entity-manager-and-persistence-context.md#11-chuẩn-bị).
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Database là **MySQL 8**, Hibernate ORM 7.4.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Hai bảng, một khóa ngoại](#1-hai-bảng-một-khóa-ngoại)
2. [Giáo viên và khóa học](#2-giáo-viên-và-khóa-học)
3. [Con sống theo cha: khóa học và đánh giá](#3-con-sống-theo-cha-khóa-học-và-đánh-giá)
4. [LazyInitializationException](#4-lazyinitializationexception)
5. [Danh sách quá dài thì đừng viết](#5-danh-sách-quá-dài-thì-đừng-viết)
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

Trung tâm Sao Mai dán lịch khóa học. Mỗi tờ lịch ghi rõ góc dưới: "**Giáo viên: thầy Bình**". Muốn biết khóa Toán 9 ai dạy, nhìn tờ lịch là xong.

Còn muốn biết thầy Bình dạy những khóa nào thì sao? Chị Thư lật hết các tờ, lấy ra những tờ có tên thầy. Không ai viết lên áo thầy một danh sách dài mọi khóa học. **Mỗi tờ tự nhớ thầy của nó** là đủ.

Rồi trung tâm làm thêm **hộp phiếu nhận xét** cho từng khóa. Phiếu bỏ vào hộp Toán 9 thì thuộc về Toán 9. Khóa Toán 9 kết thúc và hủy, cái hộp bỏ đi, phiếu bên trong cũng bỏ theo. Phiếu không có khóa học thì chẳng để làm gì.

Nhưng hủy khóa Toán 9 mà **cho thầy Bình nghỉ luôn** thì vô lý. Thầy còn dạy ba khóa khác.

![Các tờ lịch khóa học đều ghi tên thầy Bình, và hộp phiếu nhận xét của từng khóa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/03-story.png)

Đối chiếu sang JPA:

- "Giáo viên: thầy Bình" ở góc tờ lịch là cột **`teacher_id`** trong bảng `courses`: **`@ManyToOne`**.
- Lật tờ lịch tìm ngược là **`@OneToMany(mappedBy = "teacher")`**.
- Hộp phiếu đi theo khóa học là **`cascade = ALL`** cùng **`orphanRemoval`**.
- Hủy khóa mà không đuổi thầy là **không cascade REMOVE** về phía giáo viên.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Phía nhiều** | Class có `@ManyToOne`, bảng giữ khóa ngoại | Tờ lịch |
| **Phía một** | Class có `@OneToMany` | Thầy Bình |
| **Aggregate** | Cha và các con luôn đi cùng nhau, con không sống riêng | Hộp phiếu của một khóa |
| **Lazy collection** | Danh sách chỉ được tải khi chạm vào | Hộp dán kín, mở ra mới biết bên trong |
| **Bulk** | Làm hàng loạt bằng một câu SQL | Bỏ nguyên cái hộp |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết quan hệ hai chiều, thêm và xóa con qua cha |
| **Lần hai** | 4, 5 | Tránh `LazyInitializationException`, tránh danh sách quá dài |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về một chiều, `equals`, `List` hay `Set` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Hai bảng, một khóa ngoại

```mermaid
erDiagram
    TEACHERS ||--o{ COURSES : "teacher_id"
    COURSES ||--o{ REVIEWS : "course_id"
    COURSES {
        bigint id PK
        varchar title
        bigint teacher_id FK
    }
    REVIEWS {
        bigint id PK
        varchar comment
        bigint course_id FK
    }
```

Khóa ngoại nằm ở phía **nhiều**. Một ô trong bảng chỉ chứa được một giá trị: tờ lịch ghi được một tên thầy, còn ô "các khóa học" của thầy thì không thể chứa cả danh sách.

---

## 2. Giáo viên và khóa học

### 2.1. Viết hai phía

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

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;

    @ManyToOne(fetch = FetchType.LAZY)              // luôn ghi LAZY
    @JoinColumn(name = "teacher_id")
    private Teacher teacher;

    protected Course() { }
    public Course(String title) { this.title = title; }

    public String getTitle() { return title; }
    public Teacher getTeacher() { return teacher; }
    void setTeacher(Teacher teacher) { this.teacher = teacher; }
}
```

```java
// Teacher.java
package com.example.demo;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.OneToMany;
import jakarta.persistence.Table;

import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "teachers")
public class Teacher {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToMany(mappedBy = "teacher", cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    private List<Course> courses = new ArrayList<>();

    protected Teacher() { }
    public Teacher(String name) { this.name = name; }

    public void addCourse(Course course) {
        courses.add(course);
        course.setTeacher(this);                    // quan trọng: gán cả phía giữ khóa ngoại
    }

    public String getName() { return name; }
    public List<Course> getCourses() { return List.copyOf(courses); }
}
```

```java
// TeacherRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface TeacherRepository extends JpaRepository<Teacher, Long> { }
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface CourseRepository extends JpaRepository<Course, Long> {
    List<Course> findByTeacherName(String name);
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        TeacherRepository teachers = context.getBean(TeacherRepository.class);
        CourseRepository courses = context.getBean(CourseRepository.class);

        System.out.println("--- lưu thầy, các khóa lưu theo");
        Teacher binh = new Teacher("Thầy Bình");
        binh.addCourse(new Course("Toán 9"));
        binh.addCourse(new Course("Toán 10"));
        teachers.save(binh);

        System.out.println("--- tìm khóa theo tên thầy");
        courses.findByTeacherName("Thầy Bình").forEach(c -> System.out.println(c.getTitle()));
    }
}
```

**Kết quả:**

```text
--- lưu thầy, các khóa lưu theo
Hibernate: insert into teachers (name) values (?)
Hibernate: insert into courses (teacher_id,title) values (?,?)
Hibernate: insert into courses (teacher_id,title) values (?,?)
--- tìm khóa theo tên thầy
Hibernate: select c1_0.id,c1_0.teacher_id,c1_0.title from courses c1_0 left join teachers t1_0 on t1_0.id=c1_0.teacher_id where t1_0.name=?
Toán 9
Toán 10
```

Ba câu `insert`, hai khóa học đều có `teacher_id`. `findByTeacherName` đi qua quan hệ: Spring Data tự `join` hai bảng.

### 2.2. Vì sao phải có `addCourse`?

Bỏ dòng `course.setTeacher(this)` thì trong Java danh sách có khóa học, nhưng cột `teacher_id` là `NULL`. Phía `mappedBy` **chỉ để đọc**. Gói hai việc vào một phương thức thì không ai quên được.

Trả về `List.copyOf(courses)` để người khác không gọi `teacher.getCourses().add(...)` đi đường tắt.

### 2.3. Vì sao luôn ghi `LAZY` cho `@ManyToOne`?

Mặc định của `@ManyToOne` là **EAGER**: đọc một khóa học là tải luôn thầy. Nghe tiện, nhưng đọc 100 khóa bằng JPQL thì có thể kéo theo hàng chục câu tải thầy, kể cả khi màn hình không hiện tên thầy. Ghi `LAZY`, chỗ nào cần thì nói rõ bằng `JOIN FETCH`, xem [bài 5](./05-fetching-and-projections.md).

| Nhãn | Mặc định | Nên đặt |
| :--- | :--- | :--- |
| `@ManyToOne`, `@OneToOne` | EAGER | `LAZY` |
| `@OneToMany`, `@ManyToMany` | LAZY | Giữ nguyên |

---

## 3. Con sống theo cha: khóa học và đánh giá

Đánh giá không có khóa học thì vô nghĩa. Vậy cha quản lý trọn vòng đời của con:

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
    private String comment;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "course_id")
    private Course course;

    protected Review() { }
    Review(String comment, Course course) { this.comment = comment; this.course = course; }
    public Long getId() { return id; }
    public String getComment() { return comment; }
}
```

```java
// Course.java
package com.example.demo;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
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

    @OneToMany(mappedBy = "course", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Review> reviews = new ArrayList<>();

    protected Course() { }
    public Course(String title) { this.title = title; }

    public void addReview(String comment) { reviews.add(new Review(comment, this)); }
    public void removeReview(Long reviewId) { reviews.removeIf(r -> r.getId().equals(reviewId)); }
    public List<Review> getReviews() { return List.copyOf(reviews); }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface CourseRepository extends JpaRepository<Course, Long> { }
```

```java
// CourseService.java
package com.example.demo;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class CourseService {
    private final CourseRepository courses;

    public CourseService(CourseRepository courses) { this.courses = courses; }

    @Transactional
    public void create() {
        Course math = new Course("Toán 9");
        math.addReview("Dễ hiểu");
        math.addReview("Bài tập hơi nhiều");
        courses.save(math);
    }

    @Transactional
    public void removeReview(Long courseId, Long reviewId) {
        courses.findById(courseId).orElseThrow().removeReview(reviewId);     // chỉ bỏ khỏi danh sách
    }

    @Transactional
    public void delete(Long courseId) {
        courses.deleteById(courseId);
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        CourseService service = SpringApplication.run(DemoApplication.class, args).getBean(CourseService.class);
        System.out.println("--- tạo khóa kèm 2 đánh giá");
        service.create();
        System.out.println("--- bỏ một đánh giá khỏi danh sách");
        service.removeReview(1L, 1L);
        System.out.println("--- xóa khóa học");
        service.delete(1L);
    }
}
```

**Kết quả:**

```text
--- tạo khóa kèm 2 đánh giá
Hibernate: insert into courses (title) values (?)
Hibernate: insert into reviews (comment,course_id) values (?,?)
Hibernate: insert into reviews (comment,course_id) values (?,?)
--- bỏ một đánh giá khỏi danh sách
Hibernate: select c1_0.id,c1_0.title from courses c1_0 where c1_0.id=?
Hibernate: select r1_0.course_id,r1_0.id,r1_0.comment from reviews r1_0 where r1_0.course_id=?
Hibernate: delete from reviews where id=?
--- xóa khóa học
Hibernate: select c1_0.id,c1_0.title from courses c1_0 where c1_0.id=?
Hibernate: select r1_0.course_id,r1_0.id,r1_0.comment from reviews r1_0 where r1_0.course_id=?
Hibernate: delete from reviews where id=?
Hibernate: delete from courses where id=?
```

Bỏ khỏi `List` là có câu `delete`. Không cần `ReviewRepository`, không cần gọi xóa ở đâu cả. Cách nghĩ này gọi là **aggregate**: mọi thay đổi với đánh giá đều đi qua khóa học.

> [!WARNING]
> Xóa khóa học có 5 000 đánh giá bằng cascade sẽ tải 5 000 dòng lên rồi gửi 5 000 câu `delete`. Với số lượng lớn, dùng một câu JPQL `DELETE FROM Review r WHERE r.course.id = :id` trước, hoặc khai báo `ON DELETE CASCADE` ở database.

---

## 4. `LazyInitializationException`

### 4.1. Gặp lỗi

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
    private String title;

    @ElementCollection
    private List<String> topics = new ArrayList<>();

    protected Course() { }
    public Course(String title, List<String> topics) { this.title = title; this.topics.addAll(topics); }
    public String getTitle() { return title; }
    public List<String> getTopics() { return topics; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.Optional;

public interface CourseRepository extends JpaRepository<Course, Long> {

    @Query("SELECT c FROM Course c LEFT JOIN FETCH c.topics WHERE c.id = :id")
    Optional<Course> findWithTopics(Long id);
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.hibernate.LazyInitializationException;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        CourseRepository courses = SpringApplication.run(DemoApplication.class, args).getBean(CourseRepository.class);
        courses.save(new Course("Toán 9", List.of("Phương trình", "Hình tròn")));

        Course course = courses.findById(1L).orElseThrow();       // transaction của findById đã xong
        System.out.println("tên: " + course.getTitle());
        try {
            System.out.println("chủ đề: " + course.getTopics());
        } catch (LazyInitializationException e) {
            System.out.println("LỖI: " + e.getMessage());
        }

        System.out.println("cách sửa: " + courses.findWithTopics(1L).orElseThrow().getTopics());
    }
}
```

**Kết quả:**

```text
tên: Toán 9
LỖI: Cannot lazily initialize collection of role 'com.example.demo.Course.topics' with key '1' (no session)
cách sửa: [Phương trình, Hình tròn]
```

Danh sách lazy giống **hộp dán kín**. Muốn mở phải có chị Thư ở đó. Bạn mang hộp về nhà (entity đã tách rời) rồi mới mở thì không ai xuống kho giúp được nữa.

### 4.2. Ba cách sửa, và một cách đừng dùng

| Cách | Khi nào |
| :--- | :--- |
| `JOIN FETCH` hoặc `@EntityGraph` | Biết trước cần danh sách. **Nên dùng** |
| Chuyển sang DTO **bên trong** service có `@Transactional` | Luôn tốt |
| `Hibernate.initialize(course.getTopics())` trong transaction | Trường hợp lẻ |
| Đổi sang `FetchType.EAGER` | **Đừng**: từ nay mọi chỗ đọc khóa học đều phải tải danh sách |

(`@ElementCollection` trong ví dụ là cách lưu danh sách giá trị đơn giản, không cần entity riêng. Hibernate tạo bảng `course_topics` cho bạn.)

---

## 5. Danh sách quá dài thì đừng viết

Một khóa học phổ biến có 20 000 đánh giá. Viết `course.getReviews().size()` là tải cả 20 000 dòng lên bộ nhớ, chỉ để đếm.

![Danh sách ngắn thì để trong entity, danh sách dài thì hỏi repository có phân trang](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/03-long-list.png)

Quy tắc: **danh sách có giới hạn tự nhiên** (dòng của một đơn hàng, chương của một khóa học) thì dùng `@OneToMany`. **Danh sách lớn dần theo thời gian** (đánh giá, đơn hàng của khách, bình luận) thì **bỏ** `@OneToMany`, chỉ giữ `@ManyToOne` và hỏi repository:

```java
public interface ReviewRepository extends JpaRepository<Review, Long> {
    Page<Review> findByCourseId(Long courseId, Pageable pageable);
    long countByCourseId(Long courseId);
}
```

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. `@OneToMany` một chiều sinh SQL gì?

Không viết `@ManyToOne`, chỉ có danh sách ở phía cha. Thử hai kiểu:

```java
// Course.java
package com.example.demo;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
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

    @OneToMany(cascade = CascadeType.ALL)
    @JoinColumn(name = "course_id")                // một chiều, có JoinColumn
    private List<Review> reviews = new ArrayList<>();

    protected Course() { }
    public Course(String title) { this.title = title; }
    public void add(Review review) { reviews.add(review); }
}
```

```java
// Review.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "reviews")
public class Review {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String comment;

    protected Review() { }
    public Review(String comment) { this.comment = comment; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface CourseRepository extends JpaRepository<Course, Long> { }
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        CourseRepository courses = SpringApplication.run(DemoApplication.class, args).getBean(CourseRepository.class);
        System.out.println("---");
        Course math = new Course("Toán 9");
        math.add(new Review("Dễ hiểu"));
        math.add(new Review("Hay"));
        courses.save(math);
    }
}
```

**Kết quả:**

```text
---
Hibernate: insert into courses (title) values (?)
Hibernate: insert into reviews (comment) values (?)
Hibernate: insert into reviews (comment) values (?)
Hibernate: update reviews set course_id=? where id=?
Hibernate: update reviews set course_id=? where id=?
```

`Review` không biết khóa học của mình, nên được chèn với `course_id` rỗng, rồi mới `update` lại: **mỗi đánh giá hai câu SQL**. Bỏ luôn `@JoinColumn` thì còn tệ hơn: Hibernate tạo thêm **một bảng trung gian**. Vì vậy kiểu hai chiều với `mappedBy` ở mục 3 là kiểu nên dùng.

### 6.2. `equals` và `hashCode` cho entity

Dùng `Set<Review>` hoặc gọi `contains`, `remove` thì cần chúng đúng. Khó ở chỗ `id` là `null` trước khi lưu, rồi có giá trị sau khi lưu. Mẫu an toàn:

```java
@Override
public boolean equals(Object other) {
    return this == other || (other instanceof Review review && id != null && id.equals(review.getId()));
}

@Override
public int hashCode() {
    return Review.class.hashCode();      // cố định, không đổi khi có id
}
```

Đừng dùng `@Data` của Lombok trên entity: nó đưa mọi thuộc tính, kể cả danh sách lazy, vào `equals`, `hashCode`, `toString`, dễ gây vòng lặp và tải dữ liệu ngoài ý muốn.

### 6.3. `List` hay `Set`?

Phần lớn trường hợp dùng `List` là đủ. Dùng `Set` khi cần `JOIN FETCH` **hai danh sách** cùng lúc, vì hai `List` sẽ báo `MultipleBagFetchException`, xem [bài 5](./05-fetching-and-projections.md).

### 6.4. Giữ thứ tự danh sách

- `@OrderBy("createdAt DESC")`: xếp khi đọc, bằng `ORDER BY`.
- `@OrderColumn`: lưu vị trí vào một cột riêng, dùng khi người dùng kéo thả để xếp.

### 6.5. Gán cha mà không cần tải cha

Thêm đánh giá cho khóa số 5 thì không cần đọc cả khóa học: `new Review(comment, courses.getReferenceById(5L))`. Chỉ một câu `insert`. Nếu khóa 5 không tồn tại, khóa ngoại của database sẽ chặn lại.

---

## 7. Đoán kết quả

### 7.1. Cột khóa ngoại có giá trị gì?

Entity như mục 2, nhưng đoạn code đi đường tắt:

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
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "teacher_id")
    private Teacher teacher;

    protected Course() { }
    public Course(String title) { this.title = title; }
}
```

```java
// Teacher.java
package com.example.demo;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.OneToMany;
import jakarta.persistence.Table;

import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "teachers")
public class Teacher {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    @OneToMany(mappedBy = "teacher", cascade = CascadeType.PERSIST)
    List<Course> courses = new ArrayList<>();

    protected Teacher() { }
    public Teacher(String name) { this.name = name; }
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

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        new TransactionTemplate(context.getBean(PlatformTransactionManager.class)).executeWithoutResult(status -> {
            Teacher binh = new Teacher("Thầy Bình");
            binh.courses.add(new Course("Toán 9"));      // chỉ thêm vào danh sách
            em.persist(binh);
        });
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```sql
SELECT id, title, teacher_id FROM courses
```

```text
+----+--------+------------+
| id | title  | teacher_id |
+----+--------+------------+
|  1 | Toán 9 |       NULL |
+----+--------+------------+
```

Khóa học được lưu nhờ cascade, nhưng `teacher_id` là `NULL`: phía giữ khóa ngoại chưa ai gán. Chính vì vậy cần `addCourse`.

</details>

### 7.2. Xóa thầy thì sao?

`Teacher.courses` chỉ có cascade `PERSIST, MERGE`. Thầy Bình đang có hai khóa. Gọi `teachers.deleteById(1L)`.

<details>
<summary><b>Xem đáp án</b></summary>

**Lỗi** khóa ngoại: `Cannot delete or update a parent row: a foreign key constraint fails`. Database không cho xóa thầy khi còn khóa học trỏ tới. Đây là **điều tốt**. Cách làm đúng: chuyển các khóa cho người khác, hoặc gán `teacher = null`, rồi mới xóa.

</details>

---

## 8. Ví dụ tổng hợp

Đơn hàng và các dòng hàng: ví dụ một nhiều kinh điển. Tổng tiền tính từ các dòng, thêm trùng món thì cộng số lượng, đơn đã chốt thì không sửa được.

```java
// OrderLine.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;
import jakarta.persistence.UniqueConstraint;

@Entity
@Table(name = "order_lines", uniqueConstraints = @UniqueConstraint(columnNames = {"order_id", "product"}))
public class OrderLine {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id")
    private PurchaseOrder order;

    private String product;
    private int price;
    private int quantity;

    protected OrderLine() { }

    OrderLine(PurchaseOrder order, String product, int price, int quantity) {
        this.order = order;
        this.product = product;
        this.price = price;
        this.quantity = quantity;
    }

    void increase(int more) { quantity += more; }
    int amount() { return price * quantity; }
    public String getProduct() { return product; }
    public int getQuantity() { return quantity; }
}
```

```java
// PurchaseOrder.java
package com.example.demo;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.OneToMany;
import jakarta.persistence.OrderBy;
import jakarta.persistence.Table;

import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

@Entity
@Table(name = "orders")
public class PurchaseOrder {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String customer;
    private boolean confirmed;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    @OrderBy("id")
    private List<OrderLine> lines = new ArrayList<>();

    protected PurchaseOrder() { }
    public PurchaseOrder(String customer) { this.customer = customer; }

    public void add(String product, int price, int quantity) {
        mustBeOpen();
        find(product).ifPresentOrElse(
                line -> line.increase(quantity),
                () -> lines.add(new OrderLine(this, product, price, quantity)));
    }

    public void remove(String product) {
        mustBeOpen();
        lines.removeIf(line -> line.getProduct().equals(product));
    }

    public void confirm() {
        if (lines.isEmpty()) throw new IllegalStateException("Đơn chưa có món nào");
        confirmed = true;
    }

    public int total() { return lines.stream().mapToInt(OrderLine::amount).sum(); }

    private Optional<OrderLine> find(String product) {
        return lines.stream().filter(line -> line.getProduct().equals(product)).findFirst();
    }

    private void mustBeOpen() {
        if (confirmed) throw new IllegalStateException("Đơn đã chốt");
    }

    public Long getId() { return id; }
    public List<OrderLine> getLines() { return List.copyOf(lines); }
}
```

```java
// OrderRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface OrderRepository extends JpaRepository<PurchaseOrder, Long> {
    @EntityGraph(attributePaths = "lines")
    Optional<PurchaseOrder> findWithLinesById(Long id);
}
```

```java
// OrderService.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.server.ResponseStatusException;

import java.util.List;
import java.util.function.Consumer;

@Service
@Transactional
public class OrderService {

    public record LineView(String product, int quantity) { }
    public record OrderView(Long id, List<LineView> lines, int total) {
        static OrderView of(PurchaseOrder o) {
            return new OrderView(o.getId(),
                    o.getLines().stream().map(l -> new LineView(l.getProduct(), l.getQuantity())).toList(), o.total());
        }
    }

    private final OrderRepository orders;

    public OrderService(OrderRepository orders) { this.orders = orders; }

    public Long open(String customer) { return orders.save(new PurchaseOrder(customer)).getId(); }

    public OrderView change(Long id, Consumer<PurchaseOrder> action) {
        PurchaseOrder order = orders.findWithLinesById(id)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
        action.accept(order);
        return OrderView.of(order);
    }
}
```

```java
// OrderController.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderService service;

    public OrderController(OrderService service) { this.service = service; }

    @PostMapping
    public Long open(@RequestParam String customer) { return service.open(customer); }

    @PostMapping("/{id}/lines")
    public OrderService.OrderView add(@PathVariable Long id, @RequestParam String product,
                                      @RequestParam int price, @RequestParam int quantity) {
        return service.change(id, order -> order.add(product, price, quantity));
    }

    @DeleteMapping("/{id}/lines/{product}")
    public OrderService.OrderView remove(@PathVariable Long id, @PathVariable String product) {
        return service.change(id, order -> order.remove(product));
    }

    @PostMapping("/{id}/confirm")
    public OrderService.OrderView confirm(@PathVariable Long id) {
        return service.change(id, PurchaseOrder::confirm);
    }

    @ExceptionHandler(IllegalStateException.class)
    @ResponseStatus(HttpStatus.CONFLICT)
    public String conflict(IllegalStateException e) { return e.getMessage(); }
}
```

```console
$ curl -X POST "localhost:8080/orders?customer=An"
1
$ curl -X POST "localhost:8080/orders/1/lines?product=tra&price=20000&quantity=1"
{"id":1,"lines":[{"product":"tra","quantity":1}],"total":20000}
$ curl -X POST "localhost:8080/orders/1/lines?product=banh&price=15000&quantity=2"
{"id":1,"lines":[{"product":"tra","quantity":1},{"product":"banh","quantity":2}],"total":50000}
$ curl -X POST "localhost:8080/orders/1/lines?product=tra&price=20000&quantity=2"
{"id":1,"lines":[{"product":"tra","quantity":3},{"product":"banh","quantity":2}],"total":90000}
$ curl -X DELETE localhost:8080/orders/1/lines/banh
{"id":1,"lines":[{"product":"tra","quantity":3}],"total":60000}
$ curl -X POST localhost:8080/orders/1/confirm
{"id":1,"lines":[{"product":"tra","quantity":3}],"total":60000}
$ curl -X POST "localhost:8080/orders/1/lines?product=banh&price=15000&quantity=1"
Đơn đã chốt
```

```sql
SELECT id, order_id, product, quantity FROM order_lines
```

```text
+----+----------+---------+----------+
| id | order_id | product | quantity |
+----+----------+---------+----------+
|  1 |        1 | tra     |        3 |
+----+----------+---------+----------+
```

Quy tắc nghiệp vụ nằm **trong entity cha**. Service và controller không thể phá vỡ, vì không có đường nào sửa thẳng `lines`.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Khóa ngoại là `NULL` sau khi lưu | Chỉ thêm vào danh sách phía `mappedBy` | Gán cả hai phía trong `addXxx` |
| `LazyInitializationException` | Chạm danh sách lazy ngoài transaction | `JOIN FETCH`, hoặc đổi sang DTO trong service |
| `insert` rồi `update` cho mỗi phần tử con | `@OneToMany` một chiều | Chuyển sang hai chiều với `mappedBy` |
| Có thêm bảng `courses_reviews` lạ | Một chiều không có `@JoinColumn` | Như trên |
| `a foreign key constraint fails` khi xóa cha | Con vẫn trỏ tới | Xử lý con trước, hoặc cascade nếu con phụ thuộc hoàn toàn |
| `A collection with orphan deletion was no longer referenced` | Gán danh sách mới: `course.setReviews(newList)` | Sửa ngay trên danh sách cũ: `clear()` rồi `addAll()` |
| Trang chậm dần theo thời gian | `getReviews().size()` trên danh sách lớn | Dùng `count` và phân trang |

---

## 10. Tóm tắt nhanh

- Khóa ngoại **luôn** ở phía nhiều: `@ManyToOne(fetch = LAZY)` cùng `@JoinColumn`.
- Phía một: `@OneToMany(mappedBy = "...")`, chỉ để đọc ngược.
- Luôn có phương thức `add`, `remove` gán cả hai phía.
- Con phụ thuộc hoàn toàn vào cha: `cascade = ALL, orphanRemoval = true`.
- Con sống độc lập: không cascade `REMOVE`.
- Danh sách có thể dài vô tận thì **bỏ** `@OneToMany`, dùng repository có phân trang.
- `LazyInitializationException`: tải trước bằng `JOIN FETCH`, đừng đổi sang EAGER.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Cha nào nên quản con?

Với mỗi cặp, có nên dùng `@OneToMany` với `cascade = ALL, orphanRemoval = true` không?

1. Bài viết và các đoạn văn của bài
2. Khách hàng và đơn hàng
3. Phòng ban và nhân viên
4. Khảo sát và các câu hỏi

<details>
<summary><b>Xem đáp án</b></summary>

1. **Có**: đoạn văn không sống riêng, số lượng ít. 2. **Không**: đơn hàng tăng mãi, và xóa khách không được xóa lịch sử mua. 3. **Không**: giải thể phòng ban không phải là đuổi việc. 4. **Có**.

</details>

### 11.2. Vừa: Playlist

`Playlist` có nhiều `Song(title, seconds)`. Viết `add`, `remove(title)`, `totalSeconds()`. Tạo playlist ba bài 200, 180, 240 giây, lưu, rồi trong một transaction khác bỏ bài thứ hai:

```text
Lúc đầu: 620 giây
Bỏ bài Nắng: 440 giây
Số bài trong database: 2
```

<details>
<summary><b>Gợi ý</b></summary>

Bỏ khỏi danh sách với `orphanRemoval = true` là đủ để dòng trong database bị xóa.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// Song.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;

@Entity
public class Song {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    String title;
    int seconds;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "playlist_id")
    private Playlist playlist;

    protected Song() { }
    Song(String title, int seconds, Playlist playlist) {
        this.title = title; this.seconds = seconds; this.playlist = playlist;
    }
}
```

```java
// Playlist.java
package com.example.demo;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.OneToMany;

import java.util.ArrayList;
import java.util.List;

@Entity
public class Playlist {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @OneToMany(mappedBy = "playlist", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Song> songs = new ArrayList<>();

    public void add(String title, int seconds) { songs.add(new Song(title, seconds, this)); }
    public void remove(String title) { songs.removeIf(s -> s.title.equals(title)); }
    public int totalSeconds() { return songs.stream().mapToInt(s -> s.seconds).sum(); }
}
```

```java
// PlaylistService.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Transactional
public class PlaylistService {
    private final EntityManager em;
    public PlaylistService(EntityManager em) { this.em = em; }

    public int create() {
        Playlist p = new Playlist();
        p.add("Mưa", 200);
        p.add("Nắng", 180);
        p.add("Gió", 240);
        em.persist(p);
        return p.totalSeconds();
    }

    public int remove(Long id, String title) {
        Playlist p = em.find(Playlist.class, id);
        p.remove(title);
        return p.totalSeconds();
    }

    public long songsInDatabase() {
        return em.createQuery("SELECT COUNT(s) FROM Song s", Long.class).getSingleResult();
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        PlaylistService service = SpringApplication.run(DemoApplication.class, args).getBean(PlaylistService.class);
        System.out.println("Lúc đầu: " + service.create() + " giây");
        System.out.println("Bỏ bài Nắng: " + service.remove(1L, "Nắng") + " giây");
        System.out.println("Số bài trong database: " + service.songsInDatabase());
    }
}
```

</details>

### 11.3. Khó: Bình luận trả lời bình luận

Thiết kế entity `Comment` có thể trả lời một `Comment` khác (quan hệ một nhiều **với chính nó**). Có nên viết danh sách `replies` không? Viết truy vấn lấy các bình luận gốc của một bài, và các trả lời của một bình luận.

<details>
<summary><b>Gợi ý</b></summary>

Khóa ngoại `parent_id` trỏ về chính bảng `comments`. Bình luận gốc có `parent_id` là `NULL`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
@Entity
@Table(name = "comments", indexes = @Index(columnList = "post_id, parent_id"))
public class Comment {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long postId;
    private String text;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "parent_id")
    private Comment parent;                 // null nếu là bình luận gốc
}

public interface CommentRepository extends JpaRepository<Comment, Long> {
    Page<Comment> findByPostIdAndParentIsNull(Long postId, Pageable pageable);
    List<Comment> findByParentIdOrderById(Long parentId);
}
```

**Không** viết `replies`: số trả lời lớn dần không giới hạn, và đọc cả cây bằng danh sách lazy sẽ ra một câu SQL cho mỗi bình luận. Muốn lấy cả cây trong một lần thì dùng truy vấn đệ quy (`WITH RECURSIVE`).

</details>

---

## 12. Câu hỏi ôn tập

### Khóa ngoại và hai phía

<details>
<summary><b>Câu 1:</b> Trong quan hệ một nhiều, khóa ngoại nằm ở bảng nào?</summary>

Bảng phía nhiều. Ví dụ `courses.teacher_id`.

</details>

<details>
<summary><b>Câu 2:</b> <code>@ManyToOne</code> và <code>@OneToMany</code> đặt ở đâu?</summary>

`@ManyToOne` ở class phía nhiều (`Course`), `@OneToMany` ở class phía một (`Teacher`).

</details>

<details>
<summary><b>Câu 3:</b> <code>@OneToMany(mappedBy = "teacher")</code> nghĩa là gì?</summary>

Khóa ngoại do thuộc tính `teacher` của `Course` quản lý, danh sách này chỉ để đọc ngược.

</details>

<details>
<summary><b>Câu 4:</b> Chỉ gọi <code>teacher.getCourses().add(course)</code> rồi lưu thì sao?</summary>

`teacher_id` vẫn `NULL`, vì chưa gán phía giữ khóa ngoại.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao nên có phương thức <code>addCourse</code>?</summary>

Để gán cả hai phía cùng lúc, không ai quên được.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao trả về <code>List.copyOf(courses)</code>?</summary>

Để bên ngoài không sửa danh sách trực tiếp mà bỏ qua `addCourse`.

</details>

### Fetch

<details>
<summary><b>Câu 7:</b> <code>@ManyToOne</code> mặc định tải kiểu gì, nên đổi thành gì?</summary>

EAGER. Nên ghi `fetch = FetchType.LAZY`.

</details>

<details>
<summary><b>Câu 8:</b> <code>@OneToMany</code> mặc định tải kiểu gì?</summary>

LAZY, giữ nguyên.

</details>

<details>
<summary><b>Câu 9:</b> <code>LazyInitializationException</code> xảy ra khi nào?</summary>

Khi chạm vào dữ liệu lazy của entity đã tách rời, tức là ngoài transaction.

</details>

<details>
<summary><b>Câu 10:</b> Kể hai cách sửa đúng.</summary>

Tải trước bằng `JOIN FETCH` hoặc `@EntityGraph`, hoặc chuyển sang DTO ngay trong service có `@Transactional`.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao không nên sửa bằng cách đổi sang EAGER?</summary>

Mọi nơi đọc entity đó đều phải tải danh sách, kể cả nơi không cần.

</details>

### Vòng đời của con

<details>
<summary><b>Câu 12:</b> Khi nào dùng <code>cascade = ALL, orphanRemoval = true</code>?</summary>

Khi con không tồn tại nếu thiếu cha, như dòng hàng của một đơn hàng.

</details>

<details>
<summary><b>Câu 13:</b> Bỏ một phần tử khỏi danh sách có <code>orphanRemoval</code> thì sao?</summary>

Dòng tương ứng trong database bị xóa.

</details>

<details>
<summary><b>Câu 14:</b> Xóa thầy khi còn khóa học, không có cascade REMOVE thì sao?</summary>

Database báo lỗi khóa ngoại và không cho xóa.

</details>

<details>
<summary><b>Câu 15:</b> Có nên cascade REMOVE từ giáo viên sang khóa học không?</summary>

Không. Khóa học vẫn có ý nghĩa khi đổi giáo viên.

</details>

<details>
<summary><b>Câu 16:</b> Xóa cha có 5 000 con bằng cascade có vấn đề gì?</summary>

Tải 5 000 dòng rồi gửi 5 000 câu `delete`. Nên xóa con bằng một câu JPQL trước.

</details>

<details>
<summary><b>Câu 17:</b> Gán danh sách mới cho thuộc tính có <code>orphanRemoval</code> thì sao?</summary>

Lỗi `no longer referenced`. Hãy `clear()` rồi `addAll()` trên danh sách cũ.

</details>

<details>
<summary><b>Câu 18:</b> Aggregate là gì?</summary>

Nhóm cha con luôn thay đổi cùng nhau, mọi thao tác với con đều đi qua cha.

</details>

### Thiết kế

<details>
<summary><b>Câu 19:</b> Khi nào không nên viết <code>@OneToMany</code>?</summary>

Khi danh sách lớn dần không giới hạn, như đánh giá hay đơn hàng của khách.

</details>

<details>
<summary><b>Câu 20:</b> Thay <code>@OneToMany</code> bằng gì cho danh sách dài?</summary>

Truy vấn trong repository có phân trang: `findByCourseId(id, pageable)`.

</details>

<details>
<summary><b>Câu 21:</b> Đếm số đánh giá bằng <code>getReviews().size()</code> có hại gì?</summary>

Tải toàn bộ danh sách lên bộ nhớ chỉ để đếm. Dùng `countByCourseId`.

</details>

<details>
<summary><b>Câu 22:</b> <code>@OneToMany</code> một chiều có <code>@JoinColumn</code> sinh SQL thừa gì?</summary>

Chèn con trước với khóa ngoại rỗng, rồi thêm một câu `update` cho mỗi con.

</details>

<details>
<summary><b>Câu 23:</b> <code>@OneToMany</code> một chiều không có <code>@JoinColumn</code> thì sao?</summary>

Hibernate tạo thêm một bảng trung gian.

</details>

<details>
<summary><b>Câu 24:</b> Thêm con cho một cha có sẵn mà không muốn đọc cha thì làm thế nào?</summary>

Dùng `getReferenceById(id)` để có proxy, chỉ tốn một câu `insert`.

</details>

### Chi tiết

<details>
<summary><b>Câu 25:</b> Vì sao <code>hashCode</code> của entity nên cố định?</summary>

`id` đổi từ `null` sang có giá trị sau khi lưu. Nếu `hashCode` đổi theo thì `HashSet` không tìm lại được.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không dùng <code>@Data</code> của Lombok trên entity?</summary>

Nó đưa cả danh sách lazy vào `toString`, `equals`, `hashCode`, dễ gây vòng lặp và truy vấn thừa.

</details>

<details>
<summary><b>Câu 27:</b> <code>@OrderBy</code> khác <code>@OrderColumn</code> thế nào?</summary>

`@OrderBy` xếp bằng `ORDER BY` khi đọc. `@OrderColumn` lưu vị trí vào một cột riêng.

</details>

<details>
<summary><b>Câu 28:</b> <code>@ElementCollection</code> dùng khi nào?</summary>

Khi cần lưu danh sách giá trị đơn giản như chuỗi, không đáng tạo entity riêng.

</details>

<details>
<summary><b>Câu 29:</b> <code>findByTeacherName</code> trong <code>CourseRepository</code> hoạt động thế nào?</summary>

Spring Data đi từ `Course.teacher` sang `Teacher.name`, tự `join` hai bảng.

</details>

<details>
<summary><b>Câu 30:</b> Quan hệ một nhiều với chính nó dùng làm gì?</summary>

Cấu trúc cây: bình luận trả lời bình luận, danh mục cha con. Khóa ngoại `parent_id` trỏ về cùng bảng.

</details>

---

| [« Bài 2: OneToOne](./02-one-to-one.md) | [Về đầu trang](#bài-3-quan-hệ-một-nhiều-onetomany--manytoone) | [Bài 4: Quan hệ nhiều nhiều »](./04-many-to-many.md) |
| :--- | :---: | ---: |
