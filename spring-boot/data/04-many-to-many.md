# Bài 4: Quan hệ nhiều nhiều (@ManyToMany)

> **Spring Boot · Data · Bài 4/13**
>
> Một học viên học nhiều khóa, một khóa có nhiều học viên. Bảng không chứa được danh sách trong một ô, nên phải có **bảng thứ ba** đứng giữa. `@ManyToMany` giấu bảng đó đi cho gọn. Nhưng trong phần lớn dự án thật, tới một ngày bạn sẽ cần lôi nó ra ánh sáng.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết `@ManyToMany` với bảng trung gian `@JoinTable`
- [x] Ghi danh, hủy ghi danh, và biết SQL sinh ra
- [x] Biết vì sao dùng `Set` thay vì `List`
- [x] Nhận ra lúc nào phải tách bảng trung gian thành entity riêng
- [x] Viết entity trung gian với khóa ghép

**Bản đồ bài học:**

```mermaid
mindmap
  root((ManyToMany))
    Bảng trung gian
      Hai khóa ngoại
      JoinTable
    Cách viết
      Bên sở hữu
      Set thay List
      Không cascade REMOVE
    Entity trung gian
      Khi cần thêm cột
      Khóa ghép
      Hai ManyToOne
    Truy vấn
      Ai học khóa nào
      Đếm
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Khi nghe "nhiều nhiều", hãy tìm **danh từ ở giữa**: học viên và khóa học có *lượt ghi danh*, bác sĩ và bệnh nhân có *lịch hẹn*. Nếu gọi tên được nó, nhiều khả năng nó xứng đáng là một entity.
> 2. Khi dạy, thử hỏi: "Ghi điểm của An trong khóa Toán vào **bảng nào**?" Cả lớp sẽ tự thấy cần bảng thứ ba.
> 3. Học `@ManyToMany` để đọc code. Khi thiết kế mới, nghĩ tới entity trung gian trước.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 3: Quan hệ một nhiều](./03-one-to-many.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cấu hình database như [bài 1](./01-entity-manager-and-persistence-context.md#11-chuẩn-bị).
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Database là **MySQL 8**, Hibernate ORM 7.4.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao cần bảng thứ ba?](#1-vì-sao-cần-bảng-thứ-ba)
2. [Viết @ManyToMany](#2-viết-manytomany)
3. [Ba quy tắc khi dùng @ManyToMany](#3-ba-quy-tắc-khi-dùng-manytomany)
4. [Khi cuốn sổ cần thêm cột](#4-khi-cuốn-sổ-cần-thêm-cột)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Đoán kết quả](#6-đoán-kết-quả)
7. [Ví dụ tổng hợp](#7-ví-dụ-tổng-hợp)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An muốn học Toán và Anh. Chi học Toán và Vẽ. Chị Thư nghĩ cách ghi lại.

Ghi tên khóa lên thẻ học viên? Thẻ chỉ có một ô, mà An học tới hai môn, tháng sau có thể thành bốn. Ghi tên học viên lên tờ lịch khóa học? Khóa Toán có ba mươi người, ghi sao cho hết.

Cuối cùng chị mở một **cuốn sổ ghi danh** riêng. Mỗi dòng đúng hai cột: **ai**, **khóa nào**.

```text
An   | Toán
An   | Anh
Chi  | Toán
Chi  | Vẽ
```

Ai cũng vui. Thẻ học viên và tờ lịch không phải sửa gì.

Nửa năm sau, thầy Bình hỏi: "Em An ghi danh **ngày nào**, được **mấy điểm**?" Chị Thư nhìn cuốn sổ hai cột. Chỗ để ghi điểm chính là **trên từng dòng của cuốn sổ này**, chứ không phải trên thẻ An, cũng không phải trên tờ lịch Toán. Cuốn sổ từng chỉ là thứ phụ, giờ thành **nhân vật chính**.

![Thẻ học viên, tờ lịch khóa học, và cuốn sổ ghi danh ở giữa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/04-story.png)

Đối chiếu sang JPA:

- Cuốn sổ hai cột là **bảng trung gian**, khai báo bằng **`@JoinTable`**.
- `@ManyToMany` là khi bạn **không nhắc tới** cuốn sổ trong code Java.
- Thêm cột ngày và điểm là lúc cuốn sổ thành **entity `Enrollment`**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Join table** | Bảng trung gian, mỗi dòng nối một cặp | Sổ ghi danh |
| **`@JoinTable`** | Nhãn khai báo bảng đó và hai cột của nó | Trang bìa cuốn sổ |
| **Association entity** | Entity đại diện cho chính mối quan hệ | Một dòng ghi danh có ngày và điểm |
| **Khóa ghép (composite key)** | Khóa chính gồm nhiều cột | "An và Toán" cùng nhau xác định một dòng |
| **`@EmbeddedId`** | Gói khóa ghép vào một class nhỏ | Con dấu đóng cả hai tên |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết `@ManyToMany`, ghi danh và hủy ghi danh |
| **Lần hai** | 4 | Tách bảng trung gian thành entity có thêm cột |
| **Khi ôn phỏng vấn** | 5 | Trả lời câu hỏi về `Set`, cascade, khóa ghép |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao cần bảng thứ ba?

```mermaid
erDiagram
    STUDENTS ||--o{ COURSE_STUDENTS : ""
    COURSES ||--o{ COURSE_STUDENTS : ""
    COURSE_STUDENTS {
        bigint course_id PK "FK"
        bigint student_id PK "FK"
    }
    STUDENTS {
        bigint id PK
        varchar name
    }
    COURSES {
        bigint id PK
        varchar title
    }
```

Quan hệ nhiều nhiều trong database luôn là **hai quan hệ một nhiều** gặp nhau ở bảng giữa. Khóa chính gồm cả hai cột, nên một học viên không thể ghi danh hai lần vào cùng khóa.

---

## 2. Viết `@ManyToMany`

```java
// Student.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.ManyToMany;
import jakarta.persistence.Table;

import java.util.HashSet;
import java.util.Set;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @ManyToMany(mappedBy = "students")
    private Set<Course> courses = new HashSet<>();

    protected Student() { }
    public Student(String name) { this.name = name; }

    public Long getId() { return id; }
    public String getName() { return name; }
    public Set<Course> getCourses() { return courses; }

    @Override
    public boolean equals(Object o) { return this == o || o instanceof Student s && id != null && id.equals(s.getId()); }

    @Override
    public int hashCode() { return Student.class.hashCode(); }
}
```

```java
// Course.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.JoinTable;
import jakarta.persistence.ManyToMany;
import jakarta.persistence.Table;

import java.util.HashSet;
import java.util.Set;

@Entity
@Table(name = "courses")
public class Course {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;

    @ManyToMany
    @JoinTable(name = "course_students",
            joinColumns = @JoinColumn(name = "course_id"),              // cột trỏ về chính mình
            inverseJoinColumns = @JoinColumn(name = "student_id"))      // cột trỏ sang bên kia
    private Set<Student> students = new HashSet<>();

    protected Course() { }
    public Course(String title) { this.title = title; }

    public void enroll(Student student) {
        students.add(student);
        student.getCourses().add(this);
    }

    public void withdraw(Student student) {
        students.remove(student);
        student.getCourses().remove(this);
    }

    public String getTitle() { return title; }
    public Set<Student> getStudents() { return students; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface CourseRepository extends JpaRepository<Course, Long> {
    List<Course> findByStudentsName(String studentName);
}
```

```java
// StudentRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> { }
```

```java
// EnrollmentService.java
package com.example.demo;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Transactional
public class EnrollmentService {
    private final CourseRepository courses;
    private final StudentRepository students;

    public EnrollmentService(CourseRepository courses, StudentRepository students) {
        this.courses = courses;
        this.students = students;
    }

    public void enroll(Long courseId, Long studentId) {
        courses.findById(courseId).orElseThrow().enroll(students.findById(studentId).orElseThrow());
    }

    public void withdraw(Long courseId, Long studentId) {
        courses.findById(courseId).orElseThrow().withdraw(students.findById(studentId).orElseThrow());
    }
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
        var context = SpringApplication.run(DemoApplication.class, args);
        CourseRepository courses = context.getBean(CourseRepository.class);
        courses.saveAll(List.of(new Course("Toán"), new Course("Anh")));
        context.getBean(StudentRepository.class).saveAll(List.of(new Student("An"), new Student("Chi")));
        EnrollmentService service = context.getBean(EnrollmentService.class);

        System.out.println("--- An ghi danh Toán");
        service.enroll(1L, 1L);
        service.enroll(2L, 1L);
        service.enroll(1L, 2L);

        System.out.println("--- An học những khóa nào?");
        courses.findByStudentsName("An").forEach(c -> System.out.println(c.getTitle()));

        System.out.println("--- An nghỉ Toán");
        service.withdraw(1L, 1L);
        System.out.println("--- hết");
    }
}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
Hibernate: select c1_0.id,c1_0.title from courses c1_0 left join course_students s1_0 on c1_0.id=s1_0.course_id left join students s1_1 on s1_1.id=s1_0.student_id where s1_1.name=?
Toán
Anh
--- An nghỉ Toán
Hibernate: select c1_0.id,c1_0.title from courses c1_0 where c1_0.id=?
Hibernate: select s1_0.id,s1_0.name from students s1_0 where s1_0.id=?
Hibernate: select s1_0.course_id,s1_1.id,s1_1.name from course_students s1_0 join students s1_1 on s1_1.id=s1_0.student_id where s1_0.course_id=?
Hibernate: select c1_0.student_id,c1_1.id,c1_1.title from course_students c1_0 join courses c1_1 on c1_1.id=c1_0.course_id where c1_0.student_id=?
Hibernate: delete from course_students where course_id=? and student_id=?
--- hết
```

```sql
SELECT * FROM course_students
```

```text
+-----------+------------+
| course_id | student_id |
+-----------+------------+
|         2 |          1 |
|         1 |          2 |
+-----------+------------+
```

Nhìn SQL lúc "An nghỉ Toán": tải khóa học, tải danh sách học viên, rồi `delete` **đúng một dòng** ở bảng trung gian. Học viên An và khóa Toán không bị đụng tới.

---

## 3. Ba quy tắc khi dùng `@ManyToMany`

### 3.1. Dùng `Set`, đừng dùng `List`

Cùng đoạn code, chỉ đổi `Set` thành `List`. Khóa học có ba học viên, bỏ một người:

```java
// Student.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "students")
public class Student {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    protected Student() { }
    public Student(String name) { this.name = name; }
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
import jakarta.persistence.JoinTable;
import jakarta.persistence.ManyToMany;
import jakarta.persistence.Table;

import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "courses")
public class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToMany(cascade = CascadeType.PERSIST)
    @JoinTable(name = "course_students")
    List<Student> students = new ArrayList<>();            // List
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

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        TransactionTemplate tx = new TransactionTemplate(context.getBean(PlatformTransactionManager.class));
        tx.executeWithoutResult(s -> {
            Course math = new Course();
            math.students.addAll(List.of(new Student("An"), new Student("Chi"), new Student("Lan")));
            em.persist(math);
        });
        System.out.println("--- bỏ một người");
        tx.executeWithoutResult(s -> em.find(Course.class, 1L).students.removeFirst());
    }
}
```

**Kết quả:**

```text
--- bỏ một người
Hibernate: select c1_0.id from courses c1_0 where c1_0.id=?
Hibernate: select s1_0.course_id,s1_1.id,s1_1.name from course_students s1_0 join students s1_1 on s1_1.id=s1_0.students_id where s1_0.course_id=?
Hibernate: delete from course_students where course_id=?
Hibernate: insert into course_students (course_id,students_id) values (?,?)
Hibernate: insert into course_students (course_id,students_id) values (?,?)
```

Với `List`, Hibernate **xóa sạch** các dòng của khóa học rồi **chèn lại** những người còn lại. Khóa có 500 người, một người nghỉ là 500 câu SQL. Với `Set` chỉ một câu `delete`.

### 3.2. Không bao giờ cascade `REMOVE`

Xóa khóa Toán mà xóa luôn An, Chi khỏi trung tâm? Rồi An lại kéo theo khóa Anh? Với `@ManyToMany`, cascade `REMOVE` hoặc `ALL` có thể **quét sạch hai bảng**. Chỉ dùng `PERSIST`, `MERGE`, hoặc không gì cả.

Xóa một khóa học: các dòng ở bảng trung gian của phía **sở hữu** (có `@JoinTable`) tự được xóa. Xóa từ phía `mappedBy` (học viên) thì bạn phải tự gỡ các liên kết trước.

### 3.3. Chọn một bên sở hữu

Bên có `@JoinTable` là bên quyết định. Bên kia ghi `mappedBy`. Nếu **cả hai** đều có `@JoinTable`, Hibernate tưởng là hai quan hệ khác nhau và chèn trùng.

---

## 4. Khi cuốn sổ cần thêm cột

### 4.1. Dấu hiệu

`@ManyToMany` **không có chỗ** cho cột thứ ba. Ngay khi cần bất kỳ thứ gì sau đây, hãy tách entity:

- Ngày ghi danh, điểm, trạng thái, học phí đã đóng
- Ai là người thêm vào
- Ẩn đi thay vì xóa

![Từ ManyToMany sang entity Enrollment có thêm ngày và điểm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/04-association-entity.png)

### 4.2. Entity `Enrollment`

Một quan hệ nhiều nhiều trở thành **hai** quan hệ nhiều một:

```java
// Student.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "students")
public class Student {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    protected Student() { }
    public Student(String name) { this.name = name; }
    public Long getId() { return id; }
    public String getName() { return name; }
}
```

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

    protected Course() { }
    public Course(String title) { this.title = title; }
    public Long getId() { return id; }
    public String getTitle() { return title; }
}
```

```java
// Enrollment.java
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

import java.time.LocalDate;

@Entity
@Table(name = "enrollments",
        uniqueConstraints = @UniqueConstraint(columnNames = {"student_id", "course_id"}))
public class Enrollment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "student_id")
    private Student student;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "course_id")
    private Course course;

    private LocalDate enrolledOn;
    private Integer score;                                  // null: chưa có điểm

    protected Enrollment() { }

    public Enrollment(Student student, Course course, LocalDate enrolledOn) {
        this.student = student;
        this.course = course;
        this.enrolledOn = enrolledOn;
    }

    public void grade(int score) {
        if (score < 0 || score > 10) throw new IllegalArgumentException("Điểm từ 0 tới 10");
        this.score = score;
    }

    public Student getStudent() { return student; }
    public Course getCourse() { return course; }
    public Integer getScore() { return score; }
}
```

```java
// EnrollmentRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.List;
import java.util.Optional;

public interface EnrollmentRepository extends JpaRepository<Enrollment, Long> {

    @EntityGraph(attributePaths = "course")
    List<Enrollment> findByStudentIdOrderByEnrolledOn(Long studentId);

    Optional<Enrollment> findByStudentIdAndCourseId(Long studentId, Long courseId);

    @Query("SELECT AVG(e.score) FROM Enrollment e WHERE e.course.id = :courseId")
    Double averageScore(Long courseId);
}
```

```java
// DemoApplication.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

import java.time.LocalDate;
import java.util.stream.Stream;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        EnrollmentRepository enrollments = context.getBean(EnrollmentRepository.class);
        TransactionTemplate tx = new TransactionTemplate(context.getBean(PlatformTransactionManager.class));

        tx.executeWithoutResult(s -> {
            Student an = new Student("An"), chi = new Student("Chi");
            Course math = new Course("Toán"), english = new Course("Anh");
            Stream.of(an, chi, math, english).forEach(em::persist);
            enrollments.save(new Enrollment(an, math, LocalDate.of(2026, 9, 5)));
            enrollments.save(new Enrollment(an, english, LocalDate.of(2026, 9, 1)));
            enrollments.save(new Enrollment(chi, math, LocalDate.of(2026, 9, 6)));
        });
        tx.executeWithoutResult(s -> {
            enrollments.findByStudentIdAndCourseId(1L, 1L).orElseThrow().grade(9);
            enrollments.findByStudentIdAndCourseId(2L, 1L).orElseThrow().grade(6);
        });

        System.out.println("--- bảng điểm của An");
        enrollments.findByStudentIdOrderByEnrolledOn(1L)
                .forEach(e -> System.out.println(e.getCourse().getTitle() + ": " + e.getScore()));
        System.out.println("--- điểm trung bình môn Toán");
        System.out.println(enrollments.averageScore(1L));
        System.out.println("--- An ghi danh Toán lần nữa");
        try {
            tx.executeWithoutResult(s -> enrollments.save(new Enrollment(
                    em.getReference(Student.class, 1L), em.getReference(Course.class, 1L), LocalDate.now())));
        } catch (DataIntegrityViolationException e) {
            System.out.println("database từ chối, vi phạm ràng buộc unique");
        }
    }
}
```

**Kết quả:**

```text
--- bảng điểm của An
Hibernate: select e1_0.id,e1_0.course_id,c1_0.id,c1_0.title,e1_0.enrolled_on,e1_0.score,e1_0.student_id from enrollments e1_0 join courses c1_0 on c1_0.id=e1_0.course_id where e1_0.student_id=? order by e1_0.enrolled_on
Anh: null
Toán: 9
--- điểm trung bình môn Toán
Hibernate: select avg(e1_0.score) from enrollments e1_0 where e1_0.course_id=?
7.5
--- An ghi danh Toán lần nữa
Hibernate: insert into enrollments (course_id,enrolled_on,score,student_id) values (?,?,?,?)
database từ chối, vi phạm ràng buộc unique
```

`Student` và `Course` **không cần** giữ danh sách nào. Mọi câu hỏi đều đi qua `EnrollmentRepository`. Thêm một cột mới sau này chỉ là thêm một thuộc tính.

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Khóa riêng hay khóa ghép?

Ở trên, `Enrollment` có `id` tự tăng cộng ràng buộc `unique`. Cách khác là dùng **khóa ghép** từ hai khóa ngoại:

```java
@Embeddable
public record EnrollmentId(Long studentId, Long courseId) implements Serializable { }

@Entity
public class Enrollment {
    @EmbeddedId
    private EnrollmentId id;

    @ManyToOne(fetch = FetchType.LAZY)
    @MapsId("studentId")
    private Student student;

    @ManyToOne(fetch = FetchType.LAZY)
    @MapsId("courseId")
    private Course course;
}
```

| | `id` riêng + unique | Khóa ghép |
| :--- | :--- | :--- |
| Code | Đơn giản | Thêm class khóa, `@MapsId` |
| Đường dẫn API | `/enrollments/57` | `/students/1/enrollments/3` |
| Bảng khác trỏ tới | Một cột | Hai cột |
| Bộ nhớ | Thêm một cột và một index | Gọn hơn |

Phần lớn dự án chọn **`id` riêng** cho đỡ phức tạp. Nhưng đừng quên ràng buộc `unique`.

### 5.2. Chuyển từ `@ManyToMany` sang entity có khó không?

Database gần như không đổi: thêm cột `id` và các cột mới vào bảng trung gian. Phía Java thì phải sửa mọi chỗ gọi `course.getStudents()`. Càng để lâu càng nhiều chỗ, nên nếu nghi ngờ thì **tách ngay từ đầu**.

### 5.3. Khi nào `@ManyToMany` là đủ?

Khi mối nối đúng là chỉ để nối, số lượng nhỏ, và không ai quan tâm nó sinh ra lúc nào: bài viết và nhãn (tag), người dùng và vai trò, sản phẩm và danh mục.

### 5.4. Tìm học viên học **đủ cả** hai khóa

```java
@Query("""
        SELECT e.student FROM Enrollment e
        WHERE e.course.id IN :courseIds
        GROUP BY e.student
        HAVING COUNT(e) = :size
        """)
List<Student> findStudentsInAll(Collection<Long> courseIds, long size);
```

`IN` nghĩa là "một trong các khóa", nên cần `HAVING COUNT` để đòi **đủ** số khóa. Đây là câu hỏi hay gặp khi phỏng vấn SQL.

---

## 6. Đoán kết quả

### 6.1. Bảng trung gian còn mấy dòng?

An học Toán, Anh. Chi học Toán. Dùng entity ở mục 2, gọi `courses.deleteById(1L)` (Toán).

<details>
<summary><b>Xem đáp án</b></summary>

Còn **một** dòng: An học Anh. `Course` là bên sở hữu nên Hibernate tự xóa hai dòng nối với Toán trước, rồi xóa khóa học. An và Chi vẫn còn nguyên trong bảng `students`.

</details>

### 6.2. Xóa học viên thì sao?

Vẫn dữ liệu trên, gọi `students.deleteById(1L)` (An).

<details>
<summary><b>Xem đáp án</b></summary>

**Lỗi khóa ngoại.** `Student` là phía `mappedBy`, Hibernate không tự dọn bảng trung gian. Phải gỡ An khỏi từng khóa trước: `Set.copyOf(an.getCourses()).forEach(c -> c.withdraw(an))`, rồi mới xóa.

</details>

---

## 7. Ví dụ tổng hợp

API ghi danh có giới hạn số chỗ. Đủ các tình huống: ghi danh thành công, trùng, hết chỗ, và xem danh sách lớp.

```java
// Student.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "students")
public class Student {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    protected Student() { }
}
```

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
    private int capacity;
    protected Course() { }
    public int getCapacity() { return capacity; }
}
```

```java
// Enrollment.java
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

import java.time.LocalDate;

@Entity
@Table(name = "enrollments", uniqueConstraints = @UniqueConstraint(columnNames = {"student_id", "course_id"}))
public class Enrollment {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @ManyToOne(fetch = FetchType.LAZY, optional = false) @JoinColumn(name = "student_id")
    private Student student;
    @ManyToOne(fetch = FetchType.LAZY, optional = false) @JoinColumn(name = "course_id")
    private Course course;
    private LocalDate enrolledOn;

    protected Enrollment() { }
    public Enrollment(Student student, Course course) {
        this.student = student;
        this.course = course;
        this.enrolledOn = LocalDate.now();
    }
}
```

```java
// CourseRepository.java
package com.example.demo;

import jakarta.persistence.LockModeType;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;

import java.util.Optional;

public interface CourseRepository extends JpaRepository<Course, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT c FROM Course c WHERE c.id = :id")
    Optional<Course> findForUpdate(Long id);
}
```

```java
// EnrollmentRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.List;

public interface EnrollmentRepository extends JpaRepository<Enrollment, Long> {
    boolean existsByStudentIdAndCourseId(Long studentId, Long courseId);
    long countByCourseId(Long courseId);

    @Query("SELECT e.student.name FROM Enrollment e WHERE e.course.id = :courseId ORDER BY e.student.name")
    List<String> studentNames(Long courseId);
}
```

```java
// EnrollmentService.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.server.ResponseStatusException;

@Service
public class EnrollmentService {
    private final CourseRepository courses;
    private final EnrollmentRepository enrollments;
    private final EntityManager em;

    public EnrollmentService(CourseRepository courses, EnrollmentRepository enrollments, EntityManager em) {
        this.courses = courses;
        this.enrollments = enrollments;
        this.em = em;
    }

    @Transactional
    public long enroll(Long courseId, Long studentId) {
        Course course = courses.findForUpdate(courseId)              // khóa dòng: hai người giành chỗ cuối thì xếp hàng
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
        if (enrollments.existsByStudentIdAndCourseId(studentId, courseId)) {
            throw new ResponseStatusException(HttpStatus.CONFLICT);
        }
        long taken = enrollments.countByCourseId(courseId);
        if (taken >= course.getCapacity()) {
            throw new ResponseStatusException(HttpStatus.CONFLICT);
        }
        enrollments.save(new Enrollment(em.getReference(Student.class, studentId), course));
        return course.getCapacity() - taken - 1;
    }
}
```

```java
// EnrollmentController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping("/courses/{courseId}/students")
public class EnrollmentController {
    private final EnrollmentService service;
    private final EnrollmentRepository enrollments;

    public EnrollmentController(EnrollmentService service, EnrollmentRepository enrollments) {
        this.service = service;
        this.enrollments = enrollments;
    }

    @PutMapping("/{studentId}")
    public String enroll(@PathVariable Long courseId, @PathVariable Long studentId) {
        return "Còn " + service.enroll(courseId, studentId) + " chỗ";
    }

    @GetMapping
    public List<String> students(@PathVariable Long courseId) {
        return enrollments.studentNames(courseId);
    }
}
```

(Dữ liệu có sẵn: học viên An, Chi, Lan và khóa Toán giới hạn 2 chỗ.)

```console
$ curl -X PUT localhost:8080/courses/1/students/1
Còn 1 chỗ
$ curl -X PUT localhost:8080/courses/1/students/1
{"timestamp":"2026-12-25T20:58:12.093Z","status":409,"error":"Conflict","path":"/courses/1/students/1"}
$ curl -X PUT localhost:8080/courses/1/students/2
Còn 0 chỗ
$ curl -X PUT localhost:8080/courses/1/students/3
{"timestamp":"2026-12-25T20:58:12.184Z","status":409,"error":"Conflict","path":"/courses/1/students/3"}
$ curl localhost:8080/courses/1/students
["An","Chi"]
```

Kiểm tra trùng và đếm chỗ trong code để có thông báo đẹp. Ràng buộc `unique` ở database mới là thứ **bảo đảm**. Dòng `findForUpdate` khóa khóa học lại, để hai người không cùng giành chỗ cuối, xem [bài 7](./07-auditing-and-locking.md).

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Bỏ một phần tử mà sinh hàng trăm câu SQL | Dùng `List` | Chuyển sang `Set` |
| `Duplicate entry` ở bảng trung gian | Cả hai bên đều có `@JoinTable` | Một bên dùng `mappedBy` |
| Xóa một khóa học mà mất cả học viên | Cascade `ALL` hoặc `REMOVE` | Bỏ cascade đó ngay |
| Thêm vào `student.getCourses()` mà không lưu | Đó là phía `mappedBy` | Thêm qua phía sở hữu |
| `contains`, `remove` trên `Set` không đúng | Thiếu `equals`, `hashCode` | Viết theo [mẫu ở bài 3](./03-one-to-many.md#62-equals-và-hashcode-cho-entity) |
| Không có chỗ ghi ngày, điểm | Đang dùng `@ManyToMany` | Tách entity trung gian |
| Ghi danh trùng dù code đã kiểm tra | Hai request chạy cùng lúc | Ràng buộc `unique` ở database |

---

## 9. Tóm tắt nhanh

- Nhiều nhiều trong database luôn cần **bảng trung gian**.
- `@ManyToMany` + `@JoinTable` ở bên sở hữu, `mappedBy` ở bên kia.
- Dùng **`Set`**. **Không** cascade `REMOVE`.
- Cần thêm bất kỳ cột nào thì tách thành **entity trung gian** với hai `@ManyToOne`.
- Entity trung gian phải có `unique(student_id, course_id)`.
- Phân vân thì tách ngay từ đầu.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: `@ManyToMany` hay entity riêng?

1. Bài viết và tag
2. Diễn viên và phim, kèm tên vai diễn
3. Người dùng và nhóm chat, kèm vai trò trong nhóm và lúc tham gia
4. Món ăn và nguyên liệu, kèm số lượng

<details>
<summary><b>Xem đáp án</b></summary>

1. `@ManyToMany` là đủ. 2, 3, 4 đều cần **entity riêng**, vì có thông tin nằm trên chính mối nối: tên vai, vai trò và thời điểm, số lượng.

</details>

### 10.2. Vừa: Đếm tag

Viết `Post` và `Tag` với `@ManyToMany`. Tạo 3 bài: bài 1 gắn `java`, `spring`; bài 2 gắn `java`; bài 3 gắn `java`, `sql`. Viết truy vấn JPQL trả về tag cùng số bài, nhiều nhất đứng đầu, bằng nhau thì theo tên:

```text
java: 3
spring: 1
sql: 1
```

<details>
<summary><b>Gợi ý</b></summary>

`SELECT t.name, COUNT(p) FROM Post p JOIN p.tags t GROUP BY t.name ORDER BY COUNT(p) DESC, t.name`

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// Tag.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;

@Entity
public class Tag {
    @Id
    private String name;

    protected Tag() { }
    public Tag(String name) { this.name = name; }

    @Override public boolean equals(Object o) { return o instanceof Tag t && name.equals(t.name); }
    @Override public int hashCode() { return name.hashCode(); }
}
```

```java
// Post.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinTable;
import jakarta.persistence.ManyToMany;

import java.util.HashSet;
import java.util.List;
import java.util.Set;

@Entity
public class Post {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToMany
    @JoinTable(name = "post_tags")
    private Set<Tag> tags = new HashSet<>();

    protected Post() { }
    public Post(Tag... tags) { this.tags.addAll(List.of(tags)); }
}
```

```java
// PostRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.List;

public interface PostRepository extends JpaRepository<Post, Long> {

    record TagCount(String name, long posts) { }

    @Query("""
            SELECT t.name AS name, COUNT(p) AS posts FROM Post p JOIN p.tags t
            GROUP BY t.name ORDER BY COUNT(p) DESC, t.name
            """)
    List<TagCount> countByTag();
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

import java.util.List;
import java.util.stream.Stream;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        PostRepository posts = context.getBean(PostRepository.class);
        new TransactionTemplate(context.getBean(PlatformTransactionManager.class)).executeWithoutResult(s -> {
            Tag java = new Tag("java"), spring = new Tag("spring"), sql = new Tag("sql");
            Stream.of(java, spring, sql).forEach(em::persist);
            posts.saveAll(List.of(new Post(java, spring), new Post(java), new Post(java, sql)));
        });
        posts.countByTag().forEach(t -> System.out.println(t.name() + ": " + t.posts()));
    }
}
```

`Tag` dùng chính `name` làm khóa chính nên `equals` viết đơn giản, vì `name` có sẵn từ lúc tạo.

</details>

### 10.3. Khó: Chuyển đổi không mất dữ liệu

Dự án đang chạy với `@ManyToMany` và bảng `course_students(course_id, student_id)`, khóa chính ghép, có 50 000 dòng. Sếp muốn thêm ngày ghi danh và điểm. Viết câu lệnh SQL chuyển bảng cũ thành bảng cho entity `Enrollment` có `id` tự tăng, không mất dòng nào.

<details>
<summary><b>Gợi ý</b></summary>

Bỏ khóa chính ghép, thêm cột `id` tự tăng làm khóa chính, rồi thêm lại ràng buộc `unique`. MySQL cần index cho khóa ngoại, nên tạo `unique` **trước khi** bỏ khóa chính cũ.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
ALTER TABLE course_students
    ADD CONSTRAINT uq_enrollment UNIQUE (course_id, student_id);

ALTER TABLE course_students
    DROP PRIMARY KEY,
    ADD COLUMN id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY FIRST,
    ADD COLUMN enrolled_on DATE NULL,
    ADD COLUMN score INT NULL;

RENAME TABLE course_students TO enrollments;
```

`enrolled_on` để `NULL` cho dữ liệu cũ, vì ta **không biết** ngày thật. Đừng điền đại ngày hôm nay: đó là dữ liệu sai mà trông như đúng. Trong dự án, các câu này nằm trong một file Flyway, xem [bài 10](./10-flyway-migrations.md).

</details>

---

## 11. Câu hỏi ôn tập

### Bảng trung gian

<details>
<summary><b>Câu 1:</b> Vì sao quan hệ nhiều nhiều cần bảng thứ ba?</summary>

Một ô chỉ chứa một giá trị, nên cả hai bảng đều không ghi được danh sách. Bảng giữa ghi từng cặp.

</details>

<details>
<summary><b>Câu 2:</b> Khóa chính của bảng trung gian thuần thường là gì?</summary>

Khóa ghép từ hai khóa ngoại, nhờ đó một cặp không thể lặp lại.

</details>

<details>
<summary><b>Câu 3:</b> Nhiều nhiều tương đương mấy quan hệ một nhiều?</summary>

Hai, cùng gặp nhau ở bảng trung gian.

</details>

<details>
<summary><b>Câu 4:</b> <code>@JoinTable</code> có những phần nào?</summary>

Tên bảng, `joinColumns` trỏ về entity hiện tại, `inverseJoinColumns` trỏ sang entity kia.

</details>

<details>
<summary><b>Câu 5:</b> Bỏ <code>@JoinTable</code> thì Hibernate làm gì?</summary>

Tự đặt tên bảng và cột theo quy tắc mặc định, ví dụ `courses_students`.

</details>

### Cách viết

<details>
<summary><b>Câu 6:</b> Bên nào là bên sở hữu trong <code>@ManyToMany</code>?</summary>

Bên có `@JoinTable`. Bên kia dùng `mappedBy`.

</details>

<details>
<summary><b>Câu 7:</b> Cả hai bên đều khai báo <code>@JoinTable</code> thì sao?</summary>

Hibernate coi là hai quan hệ riêng, chèn trùng dòng hoặc tạo hai bảng.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao dùng <code>Set</code> thay cho <code>List</code>?</summary>

Với `List`, bỏ một phần tử khiến Hibernate xóa hết rồi chèn lại. Với `Set` chỉ xóa đúng một dòng.

</details>

<details>
<summary><b>Câu 9:</b> Dùng <code>Set</code> thì entity cần có gì?</summary>

`equals` và `hashCode` đúng, không đổi khi entity được lưu.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao không cascade <code>REMOVE</code> với <code>@ManyToMany</code>?</summary>

Xóa một khóa học sẽ xóa luôn học viên đang học các khóa khác.

</details>

<details>
<summary><b>Câu 11:</b> Hủy ghi danh thì câu SQL nào chạy?</summary>

Một câu `delete` ở bảng trung gian. Hai bảng chính không đổi.

</details>

<details>
<summary><b>Câu 12:</b> Xóa entity phía sở hữu thì bảng trung gian ra sao?</summary>

Hibernate tự xóa các dòng nối của nó trước.

</details>

<details>
<summary><b>Câu 13:</b> Xóa entity phía <code>mappedBy</code> thì sao?</summary>

Lỗi khóa ngoại nếu chưa gỡ các liên kết, vì Hibernate không tự dọn từ phía này.

</details>

### Entity trung gian

<details>
<summary><b>Câu 14:</b> Khi nào phải tách bảng trung gian thành entity?</summary>

Khi mối nối có thông tin riêng: ngày ghi danh, điểm, số lượng, trạng thái.

</details>

<details>
<summary><b>Câu 15:</b> Entity trung gian gồm những quan hệ gì?</summary>

Hai `@ManyToOne`, mỗi cái trỏ về một bên.

</details>

<details>
<summary><b>Câu 16:</b> Ràng buộc nào không được quên khi dùng <code>id</code> riêng?</summary>

`unique(student_id, course_id)`, để một người không ghi danh hai lần.

</details>

<details>
<summary><b>Câu 17:</b> Ưu điểm của <code>id</code> riêng so với khóa ghép?</summary>

Code đơn giản, bảng khác trỏ tới chỉ cần một cột, đường dẫn API gọn.

</details>

<details>
<summary><b>Câu 18:</b> <code>@EmbeddedId</code> và <code>@MapsId</code> dùng khi nào?</summary>

Khi dùng khóa ghép: `@EmbeddedId` gói hai cột vào một class, `@MapsId` nối từng phần với quan hệ tương ứng.

</details>

<details>
<summary><b>Câu 19:</b> Điểm của An trong môn Toán nên lưu ở đâu?</summary>

Ở `Enrollment`, vì nó thuộc về cặp An và Toán, không thuộc riêng bên nào.

</details>

<details>
<summary><b>Câu 20:</b> Nếu nghi ngờ sau này sẽ cần thêm cột thì sao?</summary>

Tách entity ngay từ đầu, vì chuyển đổi về sau phải sửa nhiều chỗ trong code.

</details>

<details>
<summary><b>Câu 21:</b> Kể ba ví dụ mà <code>@ManyToMany</code> là đủ.</summary>

Bài viết và tag, người dùng và vai trò, sản phẩm và danh mục.

</details>

### Truy vấn

<details>
<summary><b>Câu 22:</b> <code>findByStudentsName("An")</code> trong <code>CourseRepository</code> nghĩa là gì?</summary>

Tìm khóa học có học viên tên An, Spring Data tự `join` qua bảng trung gian.

</details>

<details>
<summary><b>Câu 23:</b> Tìm học viên học đủ cả hai khóa thì thêm gì ngoài <code>IN</code>?</summary>

`GROUP BY` học viên và `HAVING COUNT = 2`, vì `IN` chỉ đòi có một trong hai.

</details>

<details>
<summary><b>Câu 24:</b> Tính điểm trung bình một khóa bằng JPQL thế nào?</summary>

`SELECT AVG(e.score) FROM Enrollment e WHERE e.course.id = :id`. Dòng `NULL` tự được bỏ qua.

</details>

<details>
<summary><b>Câu 25:</b> <code>HAVING</code> khác <code>WHERE</code> ở đâu?</summary>

`WHERE` lọc dòng trước khi gom nhóm, `HAVING` lọc nhóm sau khi gom.

</details>

### Tình huống

<details>
<summary><b>Câu 26:</b> Code đã kiểm tra trùng, vì sao vẫn cần <code>unique</code> ở database?</summary>

Hai request cùng lúc có thể cùng thấy "chưa có" rồi cùng chèn. Chỉ database chặn được chắc chắn.

</details>

<details>
<summary><b>Câu 27:</b> Hai người giành chỗ cuối của khóa học thì làm sao?</summary>

Khóa dòng khóa học bằng `PESSIMISTIC_WRITE` rồi mới đếm và chèn.

</details>

<details>
<summary><b>Câu 28:</b> Lỗi vi phạm <code>unique</code> ra ngoại lệ gì trong Spring?</summary>

`DataIntegrityViolationException`.

</details>

<details>
<summary><b>Câu 29:</b> Chuyển bảng trung gian cũ sang có ngày ghi danh, dữ liệu cũ điền gì?</summary>

Để `NULL`, vì không biết ngày thật. Điền ngày hôm nay là tạo dữ liệu sai.

</details>

<details>
<summary><b>Câu 30:</b> Quan hệ giỏ hàng và sản phẩm nên dùng kiểu gì?</summary>

Entity trung gian `CartItem`, vì có số lượng trên từng dòng.

</details>

---

| [« Bài 3: Quan hệ một nhiều](./03-one-to-many.md) | [Về đầu trang](#bài-4-quan-hệ-nhiều-nhiều-manytomany) | [Bài 5: Tải dữ liệu và Projection »](./05-fetching-and-projections.md) |
| :--- | :---: | ---: |
