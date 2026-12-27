# Bài 2: Quan hệ một một (@OneToOne)

> **Spring Boot · Data · Bài 2/13**
>
> Mỗi giáo viên có **một** trang giới thiệu, mỗi trang giới thiệu thuộc về **một** giáo viên. Đây là quan hệ đơn giản nhất, nên là chỗ tốt nhất để học ba khái niệm sẽ theo bạn suốt phần này: **khóa ngoại nằm ở bên nào**, **cascade** và **quan hệ hai chiều**.

**Sau bài này bạn sẽ nắm được:**

- [x] Nối hai bảng một một, và chọn đúng bên giữ khóa ngoại
- [x] Dùng `cascade` để lưu, xóa kèm theo
- [x] Viết quan hệ hai chiều với `mappedBy`
- [x] Phân biệt `cascade = REMOVE` và `orphanRemoval`
- [x] Biết vì sao `@OneToOne` hai chiều hay sinh thêm câu SQL

**Bản đồ bài học:**

```mermaid
mindmap
  root((OneToOne))
    Khóa ngoại
      JoinColumn
      Bên giữ khóa
      Unique
    Cascade
      PERSIST
      REMOVE
      ALL
      orphanRemoval
    Hai chiều
      mappedBy
      Đồng bộ hai phía
    Khóa chung
      MapsId
    Bẫy
      Vòng lặp JSON
      Lazy không lazy
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Vẽ hai bảng ra giấy **trước** khi viết nhãn. Cột khóa ngoại nằm ở bảng nào thì `@JoinColumn` nằm ở class đó.
> 2. Khi dạy, hỏi: "Xóa giáo viên thì trang giới thiệu có nên còn không?" Câu trả lời quyết định cascade.
> 3. Chỉ viết hai chiều khi **thật sự cần** đi từ cả hai phía. Mặc định là một chiều.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: EntityManager](./01-entity-manager-and-persistence-context.md), [Khóa ngoại và JOIN](../../database/sql/01-fundamentals.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cấu hình database như [bài 1](./01-entity-manager-and-persistence-context.md#11-chuẩn-bị).
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Database là **MySQL 8**, Hibernate ORM 7.4.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Thiết kế hai bảng](#1-thiết-kế-hai-bảng)
2. [Một chiều: từ giáo viên tới hồ sơ](#2-một-chiều-từ-giáo-viên-tới-hồ-sơ)
3. [Cascade: làm gì thì làm luôn cho bên kia](#3-cascade-làm-gì-thì-làm-luôn-cho-bên-kia)
4. [Hai chiều: từ hồ sơ tìm ngược về giáo viên](#4-hai-chiều-từ-hồ-sơ-tìm-ngược-về-giáo-viên)
5. [orphanRemoval: dọn trang mồ côi](#5-orphanremoval-dọn-trang-mồ-côi)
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

Trung tâm Sao Mai có **bảng tên giáo viên** treo ở sảnh, và một **cuốn album** giới thiệu từng người: ảnh, sở thích, kênh YouTube.

Bảng tên thì ai vào cũng nhìn, nên phải gọn. Album thì dày, lâu lâu mới có người mở. Vì vậy trung tâm để riêng.

Làm sao biết trang album nào của ai? Trên bảng tên, dưới mỗi cái tên có một dòng nhỏ: "**xem album trang 7**". Nhìn tên là biết mở trang mấy. Ngược lại, cầm trang 7 lên mà không ghi tên ai thì phải ra sảnh dò từng dòng.

Khi thầy Bình nghỉ dạy, chị Thư gỡ tên thầy khỏi bảng. Nếu quên **rút luôn trang 7**, album sẽ có một trang mồ côi, không ai trỏ tới.

![Bảng tên giáo viên ghi "xem album trang 7" và cuốn album có trang số 7](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/02-story.png)

Đối chiếu sang JPA:

- Bảng tên là bảng `teachers`, album là bảng `teacher_profiles`.
- Dòng "xem trang 7" là **khóa ngoại** `profile_id`, khai báo bằng **`@JoinColumn`**.
- Rút luôn trang khi gỡ tên là **`cascade = REMOVE`**.
- Ghi thêm tên giáo viên lên trang album, để đi được cả hai chiều, là **`mappedBy`**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Khóa ngoại** | Cột chứa `id` của dòng ở bảng khác | "Xem trang 7" |
| **Bên sở hữu (owning side)** | Class có `@JoinColumn`, bảng của nó giữ khóa ngoại | Bảng tên |
| **Bên nghịch (inverse side)** | Class có `mappedBy`, chỉ để đọc ngược lại | Trang album |
| **Cascade** | Làm gì với entity này thì làm luôn với entity kia | Gỡ tên thì rút luôn trang |
| **Orphan (mồ côi)** | Dòng không còn ai trỏ tới | Trang album của người đã nghỉ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Nối hai bảng một chiều, lưu và xóa kèm nhau |
| **Lần hai** | 4, 5 | Viết quan hệ hai chiều, hiểu `orphanRemoval` |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về `@MapsId`, lazy, vòng lặp JSON |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Thiết kế hai bảng

```mermaid
erDiagram
    TEACHERS ||--o| TEACHER_PROFILES : "profile_id"
    TEACHERS {
        bigint id PK
        varchar name
        bigint profile_id FK "unique"
    }
    TEACHER_PROFILES {
        bigint id PK
        varchar youtube_channel
        varchar hobby
    }
```

Khóa ngoại đặt ở `teachers`. Cột này phải **unique**: hai giáo viên không được trỏ chung một trang. Quên `unique` thì về mặt database đó là quan hệ nhiều một, không phải một một.

> **Vì sao không gộp chung một bảng?** Thường thì **nên gộp**. Tách ra chỉ đáng khi: phần chi tiết ít khi đọc, có quyền truy cập khác, hoặc nhiều dòng không có phần đó.

---

## 2. Một chiều: từ giáo viên tới hồ sơ

```java
// TeacherProfile.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "teacher_profiles")
public class TeacherProfile {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String youtubeChannel;
    private String hobby;

    protected TeacherProfile() { }

    public TeacherProfile(String youtubeChannel, String hobby) {
        this.youtubeChannel = youtubeChannel;
        this.hobby = hobby;
    }

    public Long getId() { return id; }
    public String getHobby() { return hobby; }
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
import jakarta.persistence.JoinColumn;
import jakarta.persistence.OneToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "teachers")
public class Teacher {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "profile_id", unique = true)      // khóa ngoại nằm ở bảng teachers
    private TeacherProfile profile;

    protected Teacher() { }

    public Teacher(String name, TeacherProfile profile) {
        this.name = name;
        this.profile = profile;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
    public TeacherProfile getProfile() { return profile; }
    public void setProfile(TeacherProfile profile) { this.profile = profile; }
}
```

```java
// TeacherRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface TeacherRepository extends JpaRepository<Teacher, Long> { }
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        TeacherRepository teachers = SpringApplication.run(DemoApplication.class, args).getBean(TeacherRepository.class);

        System.out.println("--- lưu một, được hai");
        teachers.save(new Teacher("Thầy Bình", new TeacherProfile("binh.math", "cờ vua")));

        System.out.println("--- đọc");
        Teacher binh = teachers.findById(1L).orElseThrow();
        System.out.println(binh.getName() + " thích " + binh.getProfile().getHobby());

        System.out.println("--- xóa một, mất hai");
        teachers.deleteById(1L);
    }
}
```

**Kết quả:**

```text
--- lưu một, được hai
Hibernate: insert into teacher_profiles (hobby,youtube_channel) values (?,?)
Hibernate: insert into teachers (name,profile_id) values (?,?)
--- đọc
Hibernate: select t1_0.id,t1_0.name,p1_0.id,p1_0.hobby,p1_0.youtube_channel from teachers t1_0 left join teacher_profiles p1_0 on p1_0.id=t1_0.profile_id where t1_0.id=?
Thầy Bình thích cờ vua
--- xóa một, mất hai
Hibernate: select t1_0.id,t1_0.name,p1_0.id,p1_0.hobby,p1_0.youtube_channel from teachers t1_0 left join teacher_profiles p1_0 on p1_0.id=t1_0.profile_id where t1_0.id=?
Hibernate: delete from teachers where id=?
Hibernate: delete from teacher_profiles where id=?
```

Một lần `save` ra hai câu `insert`, và đúng thứ tự: `teacher_profiles` trước để có `id`, rồi mới tới `teachers`. Khi đọc, Hibernate tự `left join` vì `@OneToOne` mặc định tải ngay (**EAGER**).

---

## 3. Cascade: làm gì thì làm luôn cho bên kia

### 3.1. Quên cascade thì sao?

Bỏ `cascade` đi, giữ nguyên mọi thứ khác:

```java
// Teacher.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.OneToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "teachers")
public class Teacher {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToOne
    @JoinColumn(name = "profile_id", unique = true)
    private TeacherProfile profile;

    protected Teacher() { }

    public Teacher(String name, TeacherProfile profile) {
        this.name = name;
        this.profile = profile;
    }

    public String getName() { return name; }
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
        TeacherRepository teachers = SpringApplication.run(DemoApplication.class, args).getBean(TeacherRepository.class);
        try {
            teachers.save(new Teacher("Thầy Bình", new TeacherProfile("binh.math", "cờ vua")));
        } catch (Exception e) {
            System.out.println(e.getClass().getSimpleName());
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
InvalidDataAccessApiUsageException
org.hibernate.TransientPropertyValueException: Persistent instance of 'com.example.demo.Teacher' references an unsaved transient instance of 'com.example.demo.TeacherProfile' (persist the transient instance before flushing) [com.example.demo.Teacher.profile -> com.example.demo.TeacherProfile]
```

Đọc thành lời: "Thầy Bình trỏ tới một trang album **chưa từng được lưu**". Bạn phải lưu hồ sơ trước, hoặc thêm cascade.

### 3.2. Các loại cascade

![Bảng các loại cascade: PERSIST, MERGE, REMOVE, ALL](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/02-cascade.png)

| Loại | Khi bạn làm với giáo viên | Thì với hồ sơ |
| :--- | :--- | :--- |
| `PERSIST` | Lưu mới | Lưu mới theo |
| `MERGE` | Cập nhật entity tách rời | Cập nhật theo |
| `REMOVE` | Xóa | **Xóa theo** |
| `REFRESH`, `DETACH` | Đọc lại, tách ra | Làm theo, hiếm dùng |
| `ALL` | Tất cả ở trên | Tất cả |

**Chọn thế nào?** Hỏi một câu: "**Bên kia có thể sống một mình không?**"

- Trang album không có giáo viên thì vô nghĩa: dùng `ALL`.
- Giáo viên với môn học: xóa giáo viên mà xóa luôn môn Toán là thảm họa. Chỉ `PERSIST`, `MERGE`, hoặc không cascade.

> [!WARNING]
> Đừng đặt `cascade = ALL` theo thói quen. `REMOVE` là phần nguy hiểm nhất trong đó, và nó **không hỏi lại**.

---

## 4. Hai chiều: từ hồ sơ tìm ngược về giáo viên

Màn hình "tìm theo sở thích" lấy ra hồ sơ rồi cần hiện tên giáo viên. Database **không cần sửa gì**, vì khóa ngoại đã đủ để đi cả hai chiều. Chỉ cần thêm một thuộc tính vào Java:

```java
// TeacherProfile.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.OneToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "teacher_profiles")
public class TeacherProfile {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String hobby;

    @OneToOne(mappedBy = "profile")              // "profile" là tên thuộc tính bên class Teacher
    private Teacher teacher;

    protected TeacherProfile() { }
    public TeacherProfile(String hobby) { this.hobby = hobby; }

    public String getHobby() { return hobby; }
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
import jakarta.persistence.JoinColumn;
import jakarta.persistence.OneToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "teachers")
public class Teacher {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToOne(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "profile_id", unique = true)
    private TeacherProfile profile;

    protected Teacher() { }
    public Teacher(String name) { this.name = name; }

    public void changeProfile(TeacherProfile profile) {     // giữ hai phía khớp nhau
        if (this.profile != null) this.profile.setTeacher(null);
        this.profile = profile;
        if (profile != null) profile.setTeacher(this);
    }

    public String getName() { return name; }
    public TeacherProfile getProfile() { return profile; }
}
```

```java
// TeacherRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface TeacherRepository extends JpaRepository<Teacher, Long> { }
```

```java
// TeacherProfileRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface TeacherProfileRepository extends JpaRepository<TeacherProfile, Long> {
    List<TeacherProfile> findByHobby(String hobby);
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
        Teacher binh = new Teacher("Thầy Bình");
        binh.changeProfile(new TeacherProfile("cờ vua"));
        context.getBean(TeacherRepository.class).save(binh);

        System.out.println("--- ai thích cờ vua?");
        context.getBean(TeacherProfileRepository.class).findByHobby("cờ vua")
                .forEach(p -> System.out.println(p.getTeacher().getName()));
    }
}
```

**Kết quả:**

```text
--- ai thích cờ vua?
Hibernate: select tp1_0.id,tp1_0.hobby from teacher_profiles tp1_0 where tp1_0.hobby=?
Hibernate: select t1_0.id,t1_0.name,p1_0.id,p1_0.hobby from teachers t1_0 left join teacher_profiles p1_0 on p1_0.id=t1_0.profile_id where t1_0.profile_id=?
Thầy Bình
```

Ba điều cần nhớ về `mappedBy`:

1. Giá trị là **tên thuộc tính Java** ở class kia, không phải tên cột.
2. Nó nói: "Khóa ngoại do **bên kia** quản, tôi chỉ đọc ngược". Gán `profile.setTeacher(...)` mà không gán phía `Teacher` thì **không lưu gì cả**.
3. Vì vậy cần một phương thức như `changeProfile` để gán **cả hai phía** cùng lúc.

---

## 5. `orphanRemoval`: dọn trang mồ côi

`cascade = REMOVE` chỉ chạy khi **xóa giáo viên**. Còn khi giáo viên **đổi sang hồ sơ khác** thì hồ sơ cũ nằm lại, không ai trỏ tới. `orphanRemoval = true` dọn nốt trường hợp này:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        TeacherRepository teachers = context.getBean(TeacherRepository.class);
        Teacher binh = new Teacher("Thầy Bình");
        binh.changeProfile(new TeacherProfile("cờ vua"));
        teachers.save(binh);

        System.out.println("--- đổi hồ sơ");
        new TransactionTemplate(context.getBean(PlatformTransactionManager.class)).executeWithoutResult(status ->
                teachers.findById(1L).orElseThrow().changeProfile(new TeacherProfile("câu cá")));
        System.out.println("số hồ sơ còn lại: " + context.getBean(TeacherProfileRepository.class).count());
    }
}
```

**Kết quả:**

```text
--- đổi hồ sơ
Hibernate: select t1_0.id,t1_0.name,p1_0.id,p1_0.hobby from teachers t1_0 left join teacher_profiles p1_0 on p1_0.id=t1_0.profile_id where t1_0.id=?
Hibernate: insert into teacher_profiles (hobby) values (?)
Hibernate: update teachers set name=?,profile_id=? where id=?
Hibernate: delete from teacher_profiles where id=?
Hibernate: select count(*) from teacher_profiles tp1_0
số hồ sơ còn lại: 1
```

| | `cascade = REMOVE` | `orphanRemoval = true` |
| :--- | :--- | :--- |
| Xóa giáo viên | Xóa hồ sơ | Xóa hồ sơ |
| Gán hồ sơ khác, hoặc gán `null` | Hồ sơ cũ **còn nguyên** | Xóa hồ sơ cũ |

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Đặt khóa ngoại ở bên nào?

Đặt ở bên **hay được đọc trước** hoặc bên **có sau**. Hai cách phổ biến:

- `teachers.profile_id`: đọc giáo viên là biết ngay có hồ sơ hay không.
- `teacher_profiles.teacher_id`: thêm hồ sơ mà không đụng vào bảng `teachers`. Hợp khi bảng chính có sẵn và không muốn sửa.

### 6.2. Dùng chung khóa chính: `@MapsId`

Cách gọn nhất về database: bảng phụ **không có `id` riêng**, dùng luôn `id` của giáo viên. Vừa là khóa chính vừa là khóa ngoại, không cần cột `unique`:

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

    protected Teacher() { }
    public Teacher(String name) { this.name = name; }
    public Long getId() { return id; }
}
```

```java
// TeacherProfile.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.MapsId;
import jakarta.persistence.OneToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "teacher_profiles")
public class TeacherProfile {
    @Id
    private Long id;                               // không @GeneratedValue

    @OneToOne(fetch = FetchType.LAZY)
    @MapsId                                        // lấy id của teacher làm id của mình
    @JoinColumn(name = "teacher_id")
    private Teacher teacher;

    private String hobby;

    protected TeacherProfile() { }
    public TeacherProfile(Teacher teacher, String hobby) { this.teacher = teacher; this.hobby = hobby; }
    public Long getId() { return id; }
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
        TransactionTemplate tx = new TransactionTemplate(context.getBean(PlatformTransactionManager.class));
        System.out.println("---");
        tx.executeWithoutResult(s -> em.persist(new Teacher("Cô Lan")));
        tx.executeWithoutResult(s -> {
            Teacher binh = new Teacher("Thầy Bình");
            em.persist(binh);
            TeacherProfile profile = new TeacherProfile(binh, "cờ vua");
            em.persist(profile);
            System.out.println("giáo viên " + binh.getId() + ", hồ sơ " + profile.getId());
        });
    }
}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
giáo viên 2, hồ sơ 2
```

```sql
SHOW COLUMNS FROM teacher_profiles
```

```text
+------------+--------------+------+-----+---------+-------+
| Field      | Type         | Null | Key | Default | Extra |
+------------+--------------+------+-----+---------+-------+
| teacher_id | bigint       | NO   | PRI |    NULL |       |
| hobby      | varchar(255) | YES  |     |    NULL |       |
+------------+--------------+------+-----+---------+-------+
```

### 6.3. `@OneToOne` phía `mappedBy` không lazy được

Đặt `fetch = LAZY` ở bên có `mappedBy` **không có tác dụng**. Lý do: nhìn vào dòng `teacher_profiles`, Hibernate không biết có giáo viên nào trỏ tới hay không, nên không quyết được nên để `null` hay để proxy. Nó phải hỏi database ngay. Lấy 50 hồ sơ là thêm 50 câu `select` hoặc một câu `join`. Cách tránh: bỏ chiều ngược, hoặc dùng `@MapsId` một chiều.

### 6.4. Trả entity hai chiều ra JSON

`Teacher` có `profile`, `profile` có `teacher`, `teacher` lại có `profile`... JSON chạy vòng mãi tới khi lỗi. Đừng chữa bằng `@JsonIgnore` rải khắp nơi. Hãy trả về **DTO**, bạn quyết định chính xác cái gì được đưa ra.

### 6.5. Khi nào **không** nên dùng `@OneToOne`?

Khi hai phần luôn được đọc cùng nhau. Gộp vào một bảng, và nếu muốn gom nhóm trong Java thì dùng `@Embedded`:

```java
@Embeddable
public record Address(String street, String city) { }

@Entity
public class Teacher {
    @Embedded
    private Address address;      // thành hai cột street, city ngay trong bảng teachers
}
```

---

## 7. Đoán kết quả

### 7.1. Có lưu không?

Entity như mục 4 (hai chiều). Đoạn sau gán **sai phía**:

```java
@Transactional
public void link(Long teacherId, Long profileId) {
    Teacher teacher = teachers.findById(teacherId).orElseThrow();
    TeacherProfile profile = profiles.findById(profileId).orElseThrow();
    profile.setTeacher(teacher);
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Không có câu `UPDATE` nào.** `TeacherProfile.teacher` là phía `mappedBy`, chỉ để đọc. Khóa ngoại nằm ở `Teacher.profile`, nên phải gán ở đó. Đây là lỗi im lặng: không báo gì, dữ liệu cũng không đổi.

</details>

### 7.2. Bao nhiêu dòng bị xóa?

`Teacher.profile` có `cascade = PERSIST`, không có `orphanRemoval`. Gọi `teachers.deleteById(1L)`.

<details>
<summary><b>Xem đáp án</b></summary>

**Một** dòng ở `teachers`. Hồ sơ nằm lại, thành mồ côi. Database không báo lỗi vì khóa ngoại nằm ở phía giáo viên, xóa giáo viên thì khóa ngoại mất theo.

</details>

---

## 8. Ví dụ tổng hợp

API giáo viên: thêm kèm hồ sơ, đổi hồ sơ, và gỡ hồ sơ. Trả về DTO nên không có vòng lặp.

```java
// TeacherProfile.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "teacher_profiles")
public class TeacherProfile {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String youtubeChannel;
    private String hobby;

    protected TeacherProfile() { }
    public TeacherProfile(String youtubeChannel, String hobby) {
        this.youtubeChannel = youtubeChannel;
        this.hobby = hobby;
    }
    public String getYoutubeChannel() { return youtubeChannel; }
    public String getHobby() { return hobby; }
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
import jakarta.persistence.JoinColumn;
import jakarta.persistence.OneToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "teachers")
public class Teacher {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @OneToOne(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "profile_id", unique = true)
    private TeacherProfile profile;

    protected Teacher() { }
    public Teacher(String name) { this.name = name; }
    public Long getId() { return id; }
    public String getName() { return name; }
    public TeacherProfile getProfile() { return profile; }
    public void setProfile(TeacherProfile profile) { this.profile = profile; }
}
```

```java
// TeacherRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface TeacherRepository extends JpaRepository<Teacher, Long> { }
```

```java
// TeacherController.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@RestController
@RequestMapping("/teachers")
public class TeacherController {

    public record ProfileBody(String youtubeChannel, String hobby) { }
    public record TeacherView(Long id, String name, ProfileBody profile) {
        static TeacherView of(Teacher t) {
            TeacherProfile p = t.getProfile();
            return new TeacherView(t.getId(), t.getName(),
                    p == null ? null : new ProfileBody(p.getYoutubeChannel(), p.getHobby()));
        }
    }

    private final TeacherRepository teachers;

    public TeacherController(TeacherRepository teachers) {
        this.teachers = teachers;
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public TeacherView create(@RequestParam String name) {
        return TeacherView.of(teachers.save(new Teacher(name)));
    }

    @PutMapping("/{id}/profile")
    @Transactional
    public TeacherView putProfile(@PathVariable Long id, @RequestBody ProfileBody body) {
        Teacher teacher = find(id);
        teacher.setProfile(new TeacherProfile(body.youtubeChannel(), body.hobby()));
        return TeacherView.of(teacher);
    }

    @DeleteMapping("/{id}/profile")
    @Transactional
    public TeacherView deleteProfile(@PathVariable Long id) {
        Teacher teacher = find(id);
        teacher.setProfile(null);
        return TeacherView.of(teacher);
    }

    private Teacher find(Long id) {
        return teachers.findById(id).orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    }
}
```

(Để ngắn gọn, ví dụ đặt `@Transactional` ngay ở controller. Dự án thật nên đặt ở service.)

```console
$ curl -X POST "localhost:8080/teachers?name=Binh"
{"id":1,"name":"Binh","profile":null}
$ curl -X PUT localhost:8080/teachers/1/profile \
  -H 'Content-Type: application/json' \
  -d '{"youtubeChannel":"binh.math","hobby":"cờ vua"}'
{"id":1,"name":"Binh","profile":{"youtubeChannel":"binh.math","hobby":"cờ vua"}}
$ curl -X PUT localhost:8080/teachers/1/profile \
  -H 'Content-Type: application/json' \
  -d '{"youtubeChannel":"binh.math","hobby":"câu cá"}'
{"id":1,"name":"Binh","profile":{"youtubeChannel":"binh.math","hobby":"câu cá"}}
```

```sql
SELECT * FROM teacher_profiles
```

```text
+----+--------+-----------------+
| id | hobby  | youtube_channel |
+----+--------+-----------------+
|  2 | câu cá | binh.math       |
+----+--------+-----------------+
```

```console
$ curl -X DELETE localhost:8080/teachers/1/profile
{"id":1,"name":"Binh","profile":null}
```

```sql
SELECT (SELECT COUNT(*) FROM teachers) AS teachers, (SELECT COUNT(*) FROM teacher_profiles) AS profiles
```

```text
+----------+----------+
| teachers | profiles |
+----------+----------+
|        1 |        0 |
+----------+----------+
```

Sau hai lần `PUT` chỉ còn **một** hồ sơ với `id = 2`: hồ sơ cũ đã được `orphanRemoval` dọn.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `references an unsaved transient instance` | Entity bên kia chưa được lưu | `cascade = PERSIST`, hoặc lưu bên kia trước |
| Gán quan hệ mà database không đổi | Gán ở phía `mappedBy` | Gán ở phía có `@JoinColumn`, hoặc cả hai |
| `mappedBy reference an unknown target entity property` | `mappedBy` ghi tên cột thay vì tên thuộc tính | Ghi tên thuộc tính Java |
| JSON lồng nhau vô tận | Trả entity hai chiều | Trả DTO |
| Một loạt `select` khi đọc danh sách | Phía `mappedBy` luôn tải ngay | Bỏ chiều ngược, hoặc `JOIN FETCH` |
| Bảng chi tiết đầy dòng không ai trỏ tới | Thiếu `orphanRemoval` | Thêm `orphanRemoval = true` |
| `Duplicate entry ... for key` khi đổi hồ sơ | Hai giáo viên trỏ chung một hồ sơ | Tạo hồ sơ mới, đừng dùng lại |

---

## 10. Tóm tắt nhanh

- Bên có **`@JoinColumn`** giữ khóa ngoại, là bên quyết định việc lưu.
- Bên có **`mappedBy`** chỉ đọc ngược, ghi tên **thuộc tính** của bên kia.
- Khóa ngoại một một phải **unique**.
- `cascade` theo câu hỏi: bên kia có sống một mình được không?
- `orphanRemoval` dọn cả khi **thay** hoặc **gỡ**, không chỉ khi xóa.
- Hai phần luôn đọc cùng nhau thì gộp bảng, dùng `@Embedded`.
- Luôn trả DTO ra ngoài.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chọn cascade

Mỗi cặp sau nên cascade gì từ bên trái sang bên phải?

1. Đơn hàng và phiếu giao hàng của đơn đó
2. Nhân viên và chỗ ngồi (chỗ ngồi còn dùng cho người khác)
3. Người dùng và ảnh đại diện

<details>
<summary><b>Xem đáp án</b></summary>

1. `ALL`, vì phiếu không có đơn thì vô nghĩa. 2. **Không cascade**: nhân viên nghỉ thì chỗ ngồi vẫn còn. 3. `ALL` kèm `orphanRemoval`, vì đổi ảnh thì ảnh cũ nên bị xóa.

</details>

### 11.2. Vừa: Thẻ thư viện

Mỗi `Student` có tối đa một `LibraryCard(code)`. Khóa ngoại nằm ở bảng thẻ (`library_cards.student_id`). Chỉ cần đi từ thẻ về học viên. Viết entity một chiều, repository có `findByCode`, và in tên chủ thẻ:

```text
Chủ thẻ: An
```

<details>
<summary><b>Gợi ý</b></summary>

`@JoinColumn` đặt ở class nào thì bảng của class đó có khóa ngoại. Ở đây là `LibraryCard`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// Student.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Student {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    protected Student() { }
    public Student(String name) { this.name = name; }
    public String getName() { return name; }
}
```

```java
// LibraryCard.java
package com.example.demo;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.OneToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "library_cards")
public class LibraryCard {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true)
    private String code;

    @OneToOne(cascade = CascadeType.PERSIST, optional = false)
    @JoinColumn(name = "student_id", unique = true)
    private Student student;

    protected LibraryCard() { }
    public LibraryCard(String code, Student student) { this.code = code; this.student = student; }
    public Student getStudent() { return student; }
}
```

```java
// LibraryCardRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface LibraryCardRepository extends JpaRepository<LibraryCard, Long> {
    Optional<LibraryCard> findByCode(String code);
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
        LibraryCardRepository cards = SpringApplication.run(DemoApplication.class, args).getBean(LibraryCardRepository.class);
        cards.save(new LibraryCard("TV-001", new Student("An")));
        System.out.println("Chủ thẻ: " + cards.findByCode("TV-001").orElseThrow().getStudent().getName());
    }
}
```

Chỉ `PERSIST`, không `REMOVE`: hủy thẻ thì học viên vẫn còn. `optional = false` nói rằng thẻ nào cũng phải có chủ, nhờ đó Hibernate dùng `inner join`.

</details>

### 11.3. Khó: Đổi chỗ hai hồ sơ

Hai giáo viên lỡ bị gắn nhầm hồ sơ của nhau. Viết `swap(Long a, Long b)` đổi hồ sơ cho nhau. Gán thẳng `a.setProfile(b.getProfile())` rồi ngược lại thì gặp lỗi gì? Sửa ra sao?

<details>
<summary><b>Gợi ý</b></summary>

Cột `profile_id` là `unique`. Hãy nghĩ tới trạng thái **ở giữa** hai câu `UPDATE`.

</details>

<details>
<summary><b>Lời giải</b></summary>

Hibernate gửi hai câu `UPDATE` lần lượt. Sau câu thứ nhất, **cả hai** giáo viên cùng trỏ một hồ sơ, MySQL báo `Duplicate entry`. Phải gỡ ra trước:

```java
@Transactional
public void swap(Long idA, Long idB) {
    Teacher a = teachers.findById(idA).orElseThrow();
    Teacher b = teachers.findById(idB).orElseThrow();
    TeacherProfile ofA = a.getProfile();
    TeacherProfile ofB = b.getProfile();

    a.setProfile(null);
    teachers.flush();            // gửi UPDATE ... SET profile_id = NULL ngay
    b.setProfile(ofA);
    teachers.flush();
    a.setProfile(ofB);
}
```

Cách này đòi hỏi **không** bật `orphanRemoval`, nếu không dòng `setProfile(null)` sẽ xóa mất hồ sơ. Với hai chức năng "thay là xóa" và "đổi chỗ" cùng tồn tại, cách gọn hơn là đổi **nội dung** hai hồ sơ cho nhau thay vì đổi khóa ngoại.

</details>

---

## 12. Câu hỏi ôn tập

### Khóa ngoại

<details>
<summary><b>Câu 1:</b> Khi nào hai bảng có quan hệ một một?</summary>

Khi mỗi dòng bên này ứng với tối đa một dòng bên kia và ngược lại, ví dụ giáo viên và hồ sơ của họ.

</details>

<details>
<summary><b>Câu 2:</b> <code>@JoinColumn(name = "profile_id")</code> đặt ở class <code>Teacher</code> nghĩa là gì?</summary>

Bảng `teachers` có cột khóa ngoại `profile_id` trỏ tới bảng hồ sơ.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao cột khóa ngoại của quan hệ một một phải unique?</summary>

Nếu không, nhiều giáo viên có thể trỏ chung một hồ sơ, thành quan hệ nhiều một.

</details>

<details>
<summary><b>Câu 4:</b> Bên sở hữu quan hệ là bên nào?</summary>

Bên có `@JoinColumn`. Thay đổi ở bên này mới được ghi xuống database.

</details>

<details>
<summary><b>Câu 5:</b> Khi nào nên gộp hai bảng thay vì <code>@OneToOne</code>?</summary>

Khi hai phần luôn được đọc cùng nhau. Trong Java vẫn gom được bằng `@Embedded`.

</details>

<details>
<summary><b>Câu 6:</b> Đặt khóa ngoại ở bảng phụ có lợi gì?</summary>

Không phải sửa bảng chính đang có sẵn dữ liệu.

</details>

### Cascade

<details>
<summary><b>Câu 7:</b> <code>cascade = PERSIST</code> làm gì?</summary>

Lưu giáo viên mới thì hồ sơ mới cũng được lưu theo.

</details>

<details>
<summary><b>Câu 8:</b> Lưu giáo viên với hồ sơ mới mà không có cascade thì sao?</summary>

Lỗi vì entity trỏ tới một object chưa được lưu (transient).

</details>

<details>
<summary><b>Câu 9:</b> Khi nào dùng <code>cascade = REMOVE</code>?</summary>

Khi bên kia không thể tồn tại một mình, như hồ sơ của một giáo viên.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao không nên đặt <code>CascadeType.ALL</code> theo thói quen?</summary>

Nó bao gồm `REMOVE`, có thể xóa dây chuyền những dữ liệu còn đang dùng ở nơi khác.

</details>

<details>
<summary><b>Câu 11:</b> Lưu giáo viên kèm hồ sơ, câu <code>insert</code> nào chạy trước?</summary>

Bảng hồ sơ trước, để có `id` làm khóa ngoại cho bảng giáo viên.

</details>

### Hai chiều

<details>
<summary><b>Câu 12:</b> <code>mappedBy = "profile"</code> nghĩa là gì?</summary>

Khóa ngoại do thuộc tính `profile` bên class `Teacher` quản lý, bên này chỉ đọc ngược.

</details>

<details>
<summary><b>Câu 13:</b> Thêm chiều ngược có làm đổi cấu trúc bảng không?</summary>

Không. Vẫn một khóa ngoại, chỉ thêm thuộc tính trong Java.

</details>

<details>
<summary><b>Câu 14:</b> Gán giá trị ở phía <code>mappedBy</code> rồi lưu thì sao?</summary>

Không có câu `UPDATE` nào, và không báo lỗi.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao cần phương thức như <code>changeProfile</code>?</summary>

Để gán cả hai phía cùng lúc, tránh trường hợp trong bộ nhớ một phía đúng một phía sai.

</details>

<details>
<summary><b>Câu 16:</b> Khi nào nên viết hai chiều?</summary>

Khi thật sự cần đi từ cả hai phía. Mặc định nên một chiều cho đơn giản.

</details>

### Orphan

<details>
<summary><b>Câu 17:</b> <code>orphanRemoval = true</code> khác <code>cascade = REMOVE</code> ở đâu?</summary>

Nó xóa cả khi thay hồ sơ khác hoặc gán `null`, không chỉ khi xóa giáo viên.

</details>

<details>
<summary><b>Câu 18:</b> Dòng mồ côi sinh ra khi nào?</summary>

Khi giáo viên được gán hồ sơ khác mà không có `orphanRemoval`, hồ sơ cũ không còn ai trỏ tới.

</details>

<details>
<summary><b>Câu 19:</b> Có nên bật <code>orphanRemoval</code> cho quan hệ với phòng học dùng chung không?</summary>

Không. Gỡ phòng khỏi một lớp sẽ xóa luôn phòng mà lớp khác đang dùng.

</details>

### Tải dữ liệu

<details>
<summary><b>Câu 20:</b> <code>@OneToOne</code> mặc định tải kiểu gì?</summary>

EAGER: đọc giáo viên là tải luôn hồ sơ, thường bằng `left join`.

</details>

<details>
<summary><b>Câu 21:</b> Đổi sang tải khi cần thế nào?</summary>

`@OneToOne(fetch = FetchType.LAZY)` ở phía có khóa ngoại.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao phía <code>mappedBy</code> không lazy được?</summary>

Hibernate không biết bên kia có dòng nào hay không để chọn giữa `null` và proxy, nên phải hỏi ngay.

</details>

<details>
<summary><b>Câu 23:</b> <code>optional = false</code> có tác dụng gì?</summary>

Nói rằng luôn có bên kia, nhờ đó Hibernate dùng `inner join` và cột không nhận `null`.

</details>

### `@MapsId` và JSON

<details>
<summary><b>Câu 24:</b> <code>@MapsId</code> để làm gì?</summary>

Dùng `id` của entity kia làm khóa chính của mình, bảng phụ không cần cột `id` riêng.

</details>

<details>
<summary><b>Câu 25:</b> Ưu điểm của khóa chính dùng chung?</summary>

Tự nhiên là một một, bớt một cột và một index, tìm hồ sơ bằng thẳng `id` giáo viên.

</details>

<details>
<summary><b>Câu 26:</b> Trả entity hai chiều ra JSON gặp lỗi gì?</summary>

Vòng lặp vô tận: giáo viên chứa hồ sơ, hồ sơ chứa giáo viên.

</details>

<details>
<summary><b>Câu 27:</b> Cách xử lý nên dùng cho vòng lặp JSON?</summary>

Trả về DTO chỉ gồm những trường cần thiết.

</details>

<details>
<summary><b>Câu 28:</b> <code>@Embedded</code> khác <code>@OneToOne</code> thế nào?</summary>

`@Embedded` đưa các trường vào chung một bảng, không có khóa ngoại, không có bảng thứ hai.

</details>

### Tình huống

<details>
<summary><b>Câu 29:</b> Đổi chỗ hai hồ sơ có khóa ngoại unique vì sao dễ lỗi?</summary>

Giữa hai câu `UPDATE` có lúc hai dòng trùng giá trị. Phải gán `null` và flush trước.

</details>

<details>
<summary><b>Câu 30:</b> <code>mappedBy</code> ghi <code>"profile_id"</code> thì sao?</summary>

Lỗi khi khởi động, vì phải ghi tên thuộc tính Java là `profile`.

</details>

---

| [« Bài 1: EntityManager](./01-entity-manager-and-persistence-context.md) | [Về đầu trang](#bài-2-quan-hệ-một-một-onetoone) | [Bài 3: Quan hệ một nhiều »](./03-one-to-many.md) |
| :--- | :---: | ---: |
