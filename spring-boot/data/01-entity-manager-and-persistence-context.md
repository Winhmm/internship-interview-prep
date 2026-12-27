# Bài 1: EntityManager và bộ nhớ tạm của Hibernate (Persistence Context)

> **Spring Boot · Data · Bài 1/13**
>
> Ở [phần căn bản](../basics/10-spring-data-jpa.md), bạn gọi `repository.save()` và mọi thứ chạy. Nhưng có những chuyện khó hiểu: vì sao sửa object mà **không gọi `save`** vẫn được lưu? Vì sao gọi `findById` hai lần chỉ có **một** câu SQL? Câu trả lời nằm ở một vùng nhớ mà ít tài liệu nhập môn nhắc tới. Hiểu nó rồi, 11 bài còn lại nhẹ đi một nửa.

**Sau bài này bạn sẽ nắm được:**

- [x] Dùng `EntityManager` để thêm, đọc, sửa, xóa, truy vấn
- [x] Kể bốn trạng thái của một entity và cách chuyển qua lại
- [x] Giải thích dirty checking: sửa object là tự lưu
- [x] Biết khi nào câu SQL thật sự được gửi đi (flush)
- [x] Hiểu `save()` của Spring Data làm gì bên trong

**Bản đồ bài học:**

```mermaid
mindmap
  root((Persistence Context))
    EntityManager
      persist
      find
      merge
      remove
      JPQL
    Bốn trạng thái
      Mới
      Được quản lý
      Tách rời
      Đã xóa
    Phép màu
      Cache cấp một
      Dirty checking
      Flush
    Trong Spring Data
      save
      deleteById
      Transaction
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Luôn bật `spring.jpa.show-sql=true` khi học. Nhìn SQL in ra, đừng đoán.
> 2. Khi dạy, vẽ cái bàn làm việc của cô thủ thư lên bảng. Hồ sơ nào **nằm trên bàn** thì được theo dõi, hồ sơ nào **ai đó mang về nhà** thì không.
> 3. Với mỗi dòng code, tự hỏi: "object này đang ở trên bàn hay ở ngoài?"

> [!NOTE]
> **Kiến thức cần có trước:** [Spring Data JPA căn bản](../basics/10-spring-data-jpa.md), [Transaction trong SQL](../../database/sql/08-transactions.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần hai thư viện `spring-boot-starter-data-jpa` và `mysql-connector-j`, cùng một database trống tên `demo`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Database là **MySQL 8**, Hibernate ORM 7.4. Phần tạo bảng lúc khởi động được lược bớt.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Thêm, đọc, sửa, xóa bằng EntityManager](#1-thêm-đọc-sửa-xóa-bằng-entitymanager)
2. [Cái bàn: persistence context](#2-cái-bàn-persistence-context)
3. [Bốn trạng thái của entity](#3-bốn-trạng-thái-của-entity)
4. [Flush: lúc nào SQL được gửi?](#4-flush-lúc-nào-sql-được-gửi)
5. [save() của Spring Data làm gì?](#5-save-của-spring-data-làm-gì)
6. [Làm việc với nhiều dữ liệu](#6-làm-việc-với-nhiều-dữ-liệu)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp](#9-ví-dụ-tổng-hợp)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Trung tâm Sao Mai giữ hồ sơ học viên trong **kho** dưới tầng hầm. Chị Thư là người duy nhất được xuống kho.

Đi xuống kho rất mất công, nên chị làm việc theo cách riêng. Sáng ra, chị dọn một **cái bàn trống**. Ai hỏi hồ sơ số 5, chị xuống lấy, **đặt lên bàn**. Lát sau có người hỏi lại số 5, chị với tay lấy trên bàn, khỏi xuống nữa.

Lúc đặt hồ sơ lên bàn, chị **chụp lại một tấm ảnh**. Trong ngày, thầy cô cứ việc cầm bút sửa thẳng lên hồ sơ. Tới cuối buổi, chị so từng hồ sơ với tấm ảnh. Cái nào **khác ảnh** thì chị mang xuống kho cập nhật. Không ai phải nói "chị ơi lưu giúp em".

Hết buổi, chị **dọn sạch bàn**. Hồ sơ nào ai đó đã cầm về nhà thì sau này họ có sửa gì, chị cũng không biết nữa.

![Chị Thư, cái bàn có các hồ sơ kèm ảnh chụp, và kho dưới tầng hầm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/01-story.png)

Đối chiếu sang Hibernate:

- Kho là **database**. Chị Thư là **`EntityManager`**. Cái bàn là **persistence context**.
- So với tấm ảnh là **dirty checking**. Mang xuống kho là **flush**.
- Một buổi làm việc là một **transaction**. Hồ sơ mang về nhà là entity **tách rời (detached)**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`EntityManager`** | Interface của JPA để làm việc với entity | Chị Thư |
| **Persistence context** | Vùng nhớ giữ các entity đang được theo dõi | Cái bàn |
| **Managed** | Entity đang nằm trong vùng nhớ đó | Hồ sơ trên bàn |
| **Detached** | Entity từng được theo dõi, nay đã ra ngoài | Hồ sơ mang về nhà |
| **Dirty checking** | So entity với bản chụp ban đầu để biết đã đổi gì | So hồ sơ với tấm ảnh |
| **Flush** | Gửi các thay đổi xuống database bằng SQL | Mang hồ sơ đã sửa xuống kho |
| **JPQL** | Ngôn ngữ truy vấn viết theo tên class và thuộc tính | Phiếu yêu cầu viết theo tên người, không theo số kệ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Dùng được `EntityManager`, hiểu vì sao sửa object là tự lưu |
| **Lần hai** | 4, 5, 6 | Biết lúc nào SQL được gửi, `save` làm gì, tránh lỗi detached |
| **Khi ôn phỏng vấn** | 7 | Trả lời câu hỏi về `persist` và `merge`, cache cấp hai, `getReference` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Thêm, đọc, sửa, xóa bằng `EntityManager`

### 1.1. Chuẩn bị

```properties
# application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/demo
spring.datasource.username=app
spring.datasource.password=secret
spring.jpa.hibernate.ddl-auto=create
spring.jpa.show-sql=true
spring.jpa.open-in-view=false
```

```java
// Student.java
package com.example.demo;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    private String email;

    protected Student() { }                    // JPA cần constructor rỗng

    public Student(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    @Override
    public String toString() {
        return "Student{" + id + ", " + name + ", " + email + "}";
    }
}
```

### 1.2. Lớp làm việc với database

```java
// StudentDao.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Repository
public class StudentDao {

    private final EntityManager entityManager;

    public StudentDao(EntityManager entityManager) {
        this.entityManager = entityManager;
    }

    @Transactional
    public void save(Student student) {
        entityManager.persist(student);                          // INSERT
    }

    public Student findById(Long id) {
        return entityManager.find(Student.class, id);            // SELECT theo khóa chính
    }

    public List<Student> findByName(String name) {
        return entityManager
                .createQuery("SELECT s FROM Student s WHERE s.name LIKE :name ORDER BY s.id", Student.class)
                .setParameter("name", "%" + name + "%")
                .getResultList();
    }

    @Transactional
    public Student update(Student student) {
        return entityManager.merge(student);                     // SELECT rồi UPDATE
    }

    @Transactional
    public void delete(Long id) {
        Student student = entityManager.find(Student.class, id);
        entityManager.remove(student);                           // DELETE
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
        StudentDao dao = SpringApplication.run(DemoApplication.class, args).getBean(StudentDao.class);

        System.out.println("--- thêm");
        Student an = new Student("Nguyễn An", "an@saomai.vn");
        dao.save(an);
        dao.save(new Student("Trần Chi", "chi@saomai.vn"));
        System.out.println("id vừa có: " + an.getId());

        System.out.println("--- đọc");
        System.out.println(dao.findById(1L));
        System.out.println(dao.findByName("Chi"));

        System.out.println("--- sửa");
        an.setEmail("an.moi@saomai.vn");
        dao.update(an);

        System.out.println("--- xóa");
        dao.delete(2L);
        System.out.println("còn thấy không: " + dao.findById(2L));
    }
}
```

**Kết quả:**

```text
--- thêm
Hibernate: insert into students (email,name) values (?,?)
Hibernate: insert into students (email,name) values (?,?)
id vừa có: 1
--- đọc
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
Student{1, Nguyễn An, an@saomai.vn}
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.name like ? escape '' order by s1_0.id
[Student{2, Trần Chi, chi@saomai.vn}]
--- sửa
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
Hibernate: update students set email=?,name=? where id=?
--- xóa
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
Hibernate: delete from students where id=?
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
còn thấy không: null
```

| Việc | Phương thức | Ghi nhớ |
| :--- | :--- | :--- |
| Thêm | `persist(entity)` | Có `id` ngay sau khi gọi, với khóa tự tăng |
| Đọc một dòng | `find(Class, id)` | Không có thì trả về `null` |
| Truy vấn | `createQuery(jpql, Class)` | Viết tên **class** và **thuộc tính**, không phải tên bảng và cột |
| Sửa | `merge(entity)` | Dùng cho entity từ bên ngoài đưa vào |
| Xóa | `remove(entity)` | Phải là entity **đang được quản lý** |

> [!NOTE]
> Mọi thao tác ghi phải nằm trong `@Transactional`. Đọc thì không bắt buộc, nhưng ở mục 2 bạn sẽ thấy vì sao vẫn nên có.

### 1.3. JPQL khác SQL ở đâu?

```sql
-- SQL: nói về bảng và cột
SELECT * FROM students WHERE full_name = 'An';
```

```java
// JPQL: nói về class và thuộc tính
"SELECT s FROM Student s WHERE s.name = :name"
```

Hibernate dịch JPQL sang SQL đúng kiểu của từng database. Luôn truyền giá trị bằng `:ten`, **không nối chuỗi**, để tránh SQL injection.

---

## 2. Cái bàn: persistence context

### 2.1. Hỏi hai lần, chỉ xuống kho một lần

Thêm một class để thử các tình huống. `TransactionTemplate` cho phép mở transaction ngay trong một đoạn code, rất tiện để quan sát:

```java
// DemoApplication.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        TransactionTemplate tx = context.getBean(TransactionTemplate.class);

        tx.executeWithoutResult(status -> em.persist(new Student("An", "an@saomai.vn")));

        System.out.println("--- trong một transaction");
        tx.executeWithoutResult(status -> {
            Student first = em.find(Student.class, 1L);
            Student second = em.find(Student.class, 1L);
            System.out.println("cùng object: " + (first == second));
        });

        System.out.println("--- ngoài transaction");
        Student a = em.find(Student.class, 1L);
        Student b = em.find(Student.class, 1L);
        System.out.println("cùng object: " + (a == b));
    }

    @Bean
    TransactionTemplate transactionTemplate(PlatformTransactionManager manager) {
        return new TransactionTemplate(manager);
    }
}
```

**Kết quả:**

```text
--- trong một transaction
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
cùng object: true
--- ngoài transaction
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
cùng object: false
```

Trong một transaction chỉ có **một** câu `select`: lần hai lấy trên bàn. Ngoài transaction, mỗi lời gọi là **một cái bàn mới** rồi dọn ngay, nên có hai câu `select` và hai object khác nhau.

Vùng nhớ này còn được gọi là **cache cấp một**. Nó luôn bật, không tắt được, và chỉ sống trong một transaction.

### 2.2. Sửa object là tự lưu

```java
// DemoApplication.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        TransactionTemplate tx = context.getBean(TransactionTemplate.class);
        tx.executeWithoutResult(status -> em.persist(new Student("An", "an@saomai.vn")));

        System.out.println("--- sửa mà không gọi lưu");
        tx.executeWithoutResult(status -> {
            Student an = em.find(Student.class, 1L);
            an.setEmail("an.moi@saomai.vn");
            System.out.println("đã sửa xong, sắp hết transaction");
        });

        System.out.println("--- gán lại đúng giá trị cũ");
        tx.executeWithoutResult(status -> em.find(Student.class, 1L).setEmail("an.moi@saomai.vn"));
    }

    @Bean
    TransactionTemplate transactionTemplate(PlatformTransactionManager manager) {
        return new TransactionTemplate(manager);
    }
}
```

**Kết quả:**

```text
--- sửa mà không gọi lưu
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
đã sửa xong, sắp hết transaction
Hibernate: update students set email=?,name=? where id=?
--- gán lại đúng giá trị cũ
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
```

- Câu `update` xuất hiện **sau** dòng "đã sửa xong", tức là lúc transaction kết thúc.
- Lần hai không có `update` nào: so với tấm ảnh thì không khác gì.

> [!WARNING]
> Đây cũng là một cái bẫy. Trong transaction, bạn "tạm" đổi `student.setName("***")` để che tên trước khi trả về, là tên trong database bị đổi thật. Muốn biến đổi để hiển thị thì chép sang DTO.

---

## 3. Bốn trạng thái của entity

![Bốn trạng thái: mới, được quản lý, tách rời, đã xóa, cùng các phương thức chuyển trạng thái](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/01-states.png)

```mermaid
stateDiagram-v2
    [*] --> Mới: new
    Mới --> QuảnLý: persist
    QuảnLý --> TáchRời: hết transaction, detach, clear
    TáchRời --> QuảnLý: merge (trả về bản khác)
    QuảnLý --> ĐãXóa: remove
    [*] --> QuảnLý: find, JPQL
```

| Trạng thái | Tên tiếng Anh | Trong database có dòng này? | Sửa có tự lưu? |
| :--- | :--- | :--- | :--- |
| Mới | Transient | Không | Không |
| Được quản lý | Managed | Có, hoặc sắp có | **Có** |
| Tách rời | Detached | Có | Không |
| Đã xóa | Removed | Sắp mất | Không |

### 3.1. Entity tách rời

Lấy ra trong transaction này, sửa ở ngoài. Không ai theo dõi nên không có gì xảy ra:

```java
// DemoApplication.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        TransactionTemplate tx = context.getBean(TransactionTemplate.class);
        tx.executeWithoutResult(status -> em.persist(new Student("An", "an@saomai.vn")));

        Student outside = tx.execute(status -> em.find(Student.class, 1L));   // hết transaction: tách rời
        System.out.println("--- sửa bên ngoài");
        outside.setEmail("ngoai@saomai.vn");
        System.out.println("trong kho: " + em.find(Student.class, 1L).getEmail());

        System.out.println("--- merge");
        tx.executeWithoutResult(status -> {
            Student managed = em.merge(outside);
            System.out.println("merge trả về chính object cũ? " + (managed == outside));
            managed.setEmail("trong@saomai.vn");
            outside.setEmail("khong-ai-biet@saomai.vn");
        });
        System.out.println("trong kho: " + em.find(Student.class, 1L).getEmail());
    }

    @Bean
    TransactionTemplate transactionTemplate(PlatformTransactionManager manager) {
        return new TransactionTemplate(manager);
    }
}
```

**Kết quả:**

```text
--- sửa bên ngoài
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
trong kho: an@saomai.vn
--- merge
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
merge trả về chính object cũ? false
Hibernate: update students set email=?,name=? where id=?
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
trong kho: trong@saomai.vn
```

`merge` **không** đưa object của bạn lên bàn. Nó lấy bản trong kho lên, chép dữ liệu của bạn vào, rồi trả về **bản trên bàn**. Từ đó phải dùng bản được trả về.

---

## 4. Flush: lúc nào SQL được gửi?

Hibernate gom các thay đổi lại, gửi đi ở ba thời điểm:

1. Trước khi **commit**.
2. Trước khi chạy một **truy vấn JPQL** có thể bị ảnh hưởng.
3. Khi bạn gọi `flush()`.

```java
// DemoApplication.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        TransactionTemplate tx = context.getBean(TransactionTemplate.class);
        tx.executeWithoutResult(status -> em.persist(new Student("An", "an@saomai.vn")));

        System.out.println("--- bắt đầu");
        tx.executeWithoutResult(status -> {
            Student an = em.find(Student.class, 1L);
            an.setEmail("moi@saomai.vn");
            System.out.println("đã sửa, chưa có UPDATE");
            Long count = em.createQuery("SELECT COUNT(s) FROM Student s WHERE s.email = 'moi@saomai.vn'", Long.class)
                    .getSingleResult();
            System.out.println("đếm được: " + count);
        });
    }

    @Bean
    TransactionTemplate transactionTemplate(PlatformTransactionManager manager) {
        return new TransactionTemplate(manager);
    }
}
```

**Kết quả:**

```text
--- bắt đầu
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
đã sửa, chưa có UPDATE
Hibernate: update students set email=?,name=? where id=?
Hibernate: select count(s1_0.id) from students s1_0 where s1_0.email='moi@saomai.vn'
đếm được: 1
```

`update` chen vào ngay **trước** câu đếm. Nếu không, kết quả đếm sẽ là 0 và sai với những gì code vừa làm.

> [!IMPORTANT]
> **Flush không phải commit.** Flush gửi SQL đi, nhưng transaction vẫn chưa chốt. Lỗi sau đó thì mọi thứ vẫn được hoàn lại.

Với khóa tự tăng (`IDENTITY`), `persist` phải `INSERT` **ngay lập tức**, không đợi flush, vì chỉ database mới biết `id` là bao nhiêu.

---

## 5. `save()` của Spring Data làm gì?

Mã nguồn thật, lược bớt:

```java
@Transactional
public <S extends T> S save(S entity) {
    if (entityInformation.isNew(entity)) {
        entityManager.persist(entity);
        return entity;
    } else {
        return entityManager.merge(entity);
    }
}
```

"Mới hay không" xét theo `id`: `id` là `null` thì mới. Từ đó suy ra ba điều hữu ích:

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
    private String email;

    protected Student() { }
    public Student(String name, String email) { this.name = name; this.email = email; }

    public Long getId() { return id; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

```java
// StudentRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> { }
```

```java
// StudentService.java
package com.example.demo;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class StudentService {

    private final StudentRepository students;

    public StudentService(StudentRepository students) {
        this.students = students;
    }

    @Transactional
    public void changeEmail(Long id, String email) {
        Student student = students.findById(id).orElseThrow();
        student.setEmail(email);                    // đủ rồi, không cần students.save(student)
    }

    public void changeEmailWithoutTransaction(Long id, String email) {
        Student student = students.findById(id).orElseThrow();
        student.setEmail(email);                    // tách rời: không lưu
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
        var context = SpringApplication.run(DemoApplication.class, args);
        StudentRepository students = context.getBean(StudentRepository.class);
        StudentService service = context.getBean(StudentService.class);

        System.out.println("--- save entity mới");
        students.save(new Student("An", "an@saomai.vn"));

        System.out.println("--- đổi email, có transaction");
        service.changeEmail(1L, "moi@saomai.vn");

        System.out.println("--- đổi email, KHÔNG transaction");
        service.changeEmailWithoutTransaction(1L, "mat@saomai.vn");

        System.out.println("--- kết quả");
        System.out.println(students.findById(1L).orElseThrow().getEmail());
    }
}
```

**Kết quả:**

```text
--- save entity mới
Hibernate: insert into students (email,name) values (?,?)
--- đổi email, có transaction
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
Hibernate: update students set email=?,name=? where id=?
--- đổi email, KHÔNG transaction
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
--- kết quả
Hibernate: select s1_0.id,s1_0.email,s1_0.name from students s1_0 where s1_0.id=?
moi@saomai.vn
```

1. Trong `@Transactional`, sửa entity là đủ. Gọi thêm `save` thừa, nhưng vô hại.
2. Ngoài `@Transactional`, **bắt buộc** gọi `save`, và nó tốn thêm một câu `select` do `merge`.
3. Tự gán sẵn `id` (ví dụ mã UUID) thì Spring Data tưởng là **cũ**, nên `select` trước rồi mới `insert`. Cách chữa: thực hiện interface `Persistable` hoặc dùng `@Version`.

---

## 6. Làm việc với nhiều dữ liệu

Thêm 10 000 học viên trong một transaction thì cái bàn chất đầy 10 000 hồ sơ, mỗi lần flush phải so từng cái. Cách làm: cứ một lô thì **flush rồi dọn bàn**:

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
// StudentImporter.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.hibernate.Session;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class StudentImporter {

    private static final int BATCH = 100;
    private final EntityManager entityManager;

    public StudentImporter(EntityManager entityManager) {
        this.entityManager = entityManager;
    }

    @Transactional
    public void importAll(int total) {
        for (int i = 1; i <= total; i++) {
            entityManager.persist(new Student("Học viên " + i));
            if (i % BATCH == 0) {
                System.out.println("đang giữ " + managed() + " entity, flush và clear");
                entityManager.flush();
                entityManager.clear();
            }
        }
        System.out.println("cuối cùng còn giữ " + managed());
    }

    private int managed() {
        return entityManager.unwrap(Session.class).getStatistics().getEntityCount();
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
        SpringApplication.run(DemoApplication.class, args).getBean(StudentImporter.class).importAll(250);
    }
}
```

**Kết quả:**

```text
đang giữ 100 entity, flush và clear
đang giữ 100 entity, flush và clear
cuối cùng còn giữ 50
```

Với số lượng thật lớn, JDBC batch hoặc `LOAD DATA` nhanh hơn nhiều, xem [bài JdbcClient](./09-jdbc-client.md).

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. `find`, `getReference`, `findById`, `getReferenceById`

`getReference` trả về **phiếu hẹn**: một proxy chỉ có `id`, chưa hỏi database. Chỉ khi bạn đọc thuộc tính khác thì nó mới đi lấy. Rất hợp để gán khóa ngoại mà không cần đọc cả dòng: `order.setCustomer(customers.getReferenceById(5L))`.

### 7.2. `persist` hay `merge`?

| | `persist` | `merge` |
| :--- | :--- | :--- |
| Dùng cho | Entity mới | Entity tách rời |
| Object bạn đưa vào | Trở thành được quản lý | **Không**, phải dùng object trả về |
| SQL | `INSERT` | Thường là `SELECT` rồi `UPDATE` |

### 7.3. Cache cấp một và cấp hai

Cấp một sống trong một transaction, luôn bật. Cấp hai dùng chung cho cả ứng dụng, phải tự bật và chọn thư viện. Trong Spring Boot, phần lớn dự án không dùng cấp hai mà dùng `@Cacheable` ở lớp service, xem [bài cache](../advanced/08-caching-async-and-scheduling.md).

### 7.4. Vì sao không tự tạo `EntityManager`?

Object được tiêm vào là một **proxy**. Mỗi lần gọi, nó tìm `EntityManager` của transaction đang chạy. Nhờ vậy một bean singleton dùng nó an toàn với nhiều thread, dù `EntityManager` thật thì không.

### 7.5. `open-in-view` là gì?

Mặc định Spring Boot giữ cái bàn mở **suốt cả request**, kể cả khi đã ra khỏi service. Tiện, nhưng giữ kết nối database lâu và che giấu lỗi tải dữ liệu. Các bài trong phần này đều đặt `spring.jpa.open-in-view=false`, cũng là lời khuyên cho dự án thật.

---

## 8. Đoán kết quả

### 8.1. Mấy câu SQL?

```java
@Transactional
public void rename(Long id) {
    Student s = entityManager.find(Student.class, id);
    s.setName("A");
    s.setName("B");
    s.setName("C");
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Hai**: một `select`, một `update` với tên `C`. Hibernate chỉ so trạng thái cuối cùng với tấm ảnh ban đầu, không quan tâm bạn đổi mấy lần ở giữa.

</details>

### 8.2. Có `insert` không?

```java
// Student.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;

@Entity
public class Student {
    @Id
    private String code;
    private String name;

    protected Student() { }
    public Student(String code, String name) { this.code = code; this.name = name; }
}
```

```java
// StudentRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, String> { }
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        StudentRepository students = SpringApplication.run(DemoApplication.class, args).getBean(StudentRepository.class);
        System.out.println("---");
        students.save(new Student("SV01", "An"));
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
---
Hibernate: select s1_0.code,s1_0.name from student s1_0 where s1_0.code=?
Hibernate: insert into student (name,code) values (?,?)
```

Có, nhưng kèm một câu `select` thừa. `code` khác `null` nên Spring Data tưởng là dòng cũ và gọi `merge`.

</details>

---

## 9. Ví dụ tổng hợp

API học viên có sửa một phần. Service chỉ sửa entity, không gọi `save`, và trả về DTO để không lộ entity ra ngoài.

```java
// Student.java
package com.example.demo;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false, unique = true)
    private String email;

    protected Student() { }

    public Student(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public void changeContact(String name, String email) {
        if (name != null) this.name = name;
        if (email != null) this.email = email;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
    public String getEmail() { return email; }
}
```

```java
// StudentRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> { }
```

```java
// StudentService.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.server.ResponseStatusException;

@Service
public class StudentService {

    public record StudentView(Long id, String name, String email) {
        static StudentView of(Student s) { return new StudentView(s.getId(), s.getName(), s.getEmail()); }
    }

    private final StudentRepository students;

    public StudentService(StudentRepository students) {
        this.students = students;
    }

    @Transactional
    public StudentView create(String name, String email) {
        return StudentView.of(students.save(new Student(name, email)));
    }

    @Transactional
    public StudentView change(Long id, String name, String email) {
        Student student = students.findById(id)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
        student.changeContact(name, email);
        return StudentView.of(student);
    }
}
```

```java
// StudentController.java
package com.example.demo;

import jakarta.validation.Valid;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/students")
public class StudentController {

    public record CreateRequest(@NotBlank String name, @Email @NotBlank String email) { }
    public record ChangeRequest(String name, @Email String email) { }

    private final StudentService service;

    public StudentController(StudentService service) {
        this.service = service;
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public StudentService.StudentView create(@Valid @RequestBody CreateRequest request) {
        return service.create(request.name(), request.email());
    }

    @PatchMapping("/{id}")
    public StudentService.StudentView change(@PathVariable Long id, @Valid @RequestBody ChangeRequest request) {
        return service.change(id, request.name(), request.email());
    }
}
```

```console
$ curl -X POST localhost:8080/students \
  -H 'Content-Type: application/json' \
  -d '{"name":"An","email":"an@saomai.vn"}'
{"id":1,"name":"An","email":"an@saomai.vn"}
$ curl -X PATCH localhost:8080/students/1 \
  -H 'Content-Type: application/json' \
  -d '{"email":"an.moi@saomai.vn"}'
{"id":1,"name":"An","email":"an.moi@saomai.vn"}
$ curl -X PATCH localhost:8080/students/99 \
  -H 'Content-Type: application/json' \
  -d '{"name":"Ai đó"}'
{"timestamp":"2026-12-25T20:56:32.858Z","status":404,"error":"Not Found","path":"/students/99"}
```

```sql
SELECT id, name, email FROM students
```

```text
+----+------+------------------+
| id | name | email            |
+----+------+------------------+
|  1 | An   | an.moi@saomai.vn |
+----+------+------------------+
```

---

## 10. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `No EntityManager with actual transaction available for current thread` | Gọi `persist`, `remove` ngoài transaction | Thêm `@Transactional` |
| Sửa entity mà database không đổi | Entity đã tách rời | Sửa trong `@Transactional`, hoặc gọi `save` |
| Database tự đổi dù không gọi `save` | Dirty checking | Đừng sửa entity để hiển thị, chép sang DTO |
| `detached entity passed to persist` | Gọi `persist` với entity đã có `id` | Dùng `merge` hoặc `save` |
| `Removing a detached instance` | `remove` một entity tách rời | `find` lại trong transaction rồi xóa |
| Bộ nhớ tăng khi nhập nhiều dữ liệu | Bàn chất quá nhiều entity | `flush()` và `clear()` theo lô |
| `No default constructor for entity` | Thiếu constructor rỗng | Thêm constructor `protected` không tham số |

---

## 11. Tóm tắt nhanh

- `EntityManager`: `persist`, `find`, `merge`, `remove`, `createQuery`.
- **Persistence context** là vùng nhớ theo dõi entity, sống trong một transaction.
- Trong vùng đó: cùng `id` là cùng object, và **sửa là tự lưu**.
- Bốn trạng thái: mới, được quản lý, tách rời, đã xóa.
- **Flush** gửi SQL, **commit** mới chốt. Flush tự chạy trước commit và trước truy vấn.
- `save()` là `persist` nếu `id` rỗng, ngược lại là `merge`.
- `merge` trả về **object khác**, hãy dùng object đó.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Entity đang ở trạng thái nào?

Sau từng dòng, `s` ở trạng thái gì?

```java
@Transactional
public void demo() {
    Student s = new Student("An", "a@b.c");   // 1
    entityManager.persist(s);                 // 2
    entityManager.detach(s);                  // 3
    Student t = entityManager.merge(s);       // 4: s là gì? t là gì?
    entityManager.remove(t);                  // 5: t là gì?
}
```

<details>
<summary><b>Xem đáp án</b></summary>

1. Mới. 2. Được quản lý. 3. Tách rời. 4. `s` **vẫn tách rời**, `t` được quản lý. 5. `t` đã xóa.

</details>

### 12.2. Vừa: Lỗi che số điện thoại

Phương thức sau khiến số điện thoại trong database biến thành `***`. Vì sao? Sửa thế nào?

```java
@Transactional
public Student getForDisplay(Long id) {
    Student s = students.findById(id).orElseThrow();
    s.setPhone("***");
    return s;
}
```

<details>
<summary><b>Xem đáp án</b></summary>

`s` đang được quản lý, nên cuối transaction Hibernate thấy khác tấm ảnh và gửi `UPDATE`. Sửa: **không đổi entity**, trả về DTO:

```java
@Transactional(readOnly = true)
public StudentView getForDisplay(Long id) {
    Student s = students.findById(id).orElseThrow();
    return new StudentView(s.getId(), s.getName(), "***");
}
```

`readOnly = true` là lớp bảo vệ thêm: Hibernate không tự flush trong transaction chỉ đọc.

</details>

### 12.3. Khó: Chuyển lớp hàng loạt

Viết `moveAll(String from, String to)` đổi `className` của mọi học viên từ lớp này sang lớp khác, theo **hai cách**: (a) tải lên rồi sửa từng entity, (b) một câu `UPDATE` JPQL. Đếm số câu SQL của mỗi cách với 3 học viên:

```text
(a) từng entity
Hibernate: select s1_0.id,s1_0.class_name from student s1_0 where s1_0.class_name=?
Hibernate: update student set class_name=? where id=?
Hibernate: update student set class_name=? where id=?
Hibernate: update student set class_name=? where id=?
(b) một câu UPDATE
Hibernate: update student s1_0 set class_name=? where s1_0.class_name=?
số dòng đổi: 3
```

<details>
<summary><b>Gợi ý</b></summary>

- JPQL cập nhật dùng `createQuery("UPDATE ...").executeUpdate()`.
- Câu `UPDATE` JPQL đi thẳng xuống database, **không** đụng tới các entity đang trên bàn.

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
    private String className;

    protected Student() { }
    public Student(String className) { this.className = className; }
    public void setClassName(String className) { this.className = className; }
}
```

```java
// ClassMover.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class ClassMover {
    private final EntityManager em;

    public ClassMover(EntityManager em) { this.em = em; }

    @Transactional
    public void seed() {
        for (int i = 0; i < 3; i++) em.persist(new Student("A1"));
    }

    @Transactional
    public void oneByOne(String from, String to) {
        em.createQuery("SELECT s FROM Student s WHERE s.className = :from", Student.class)
                .setParameter("from", from).getResultList()
                .forEach(s -> s.setClassName(to));
    }

    @Transactional
    public int allAtOnce(String from, String to) {
        return em.createQuery("UPDATE Student s SET s.className = :to WHERE s.className = :from")
                .setParameter("to", to).setParameter("from", from).executeUpdate();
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
        ClassMover mover = SpringApplication.run(DemoApplication.class, args).getBean(ClassMover.class);
        mover.seed();
        System.out.println("(a) từng entity");
        mover.oneByOne("A1", "A2");
        System.out.println("(b) một câu UPDATE");
        System.out.println("số dòng đổi: " + mover.allAtOnce("A2", "A3"));
    }
}
```

Cách (a) tốn 4 câu, 10 000 học viên thì 10 001 câu. Cách (b) luôn một câu, nhưng nếu trong cùng transaction bạn đã tải học viên lên trước đó thì các object ấy **vẫn giữ giá trị cũ**. Gọi `clear()` sau khi cập nhật, hoặc dùng `@Modifying(clearAutomatically = true)` với Spring Data.

</details>

---

## 13. Câu hỏi ôn tập

### EntityManager

<details>
<summary><b>Câu 1:</b> <code>EntityManager</code> là gì?</summary>

Interface của JPA để thêm, đọc, sửa, xóa và truy vấn entity. Hibernate là bên thực hiện.

</details>

<details>
<summary><b>Câu 2:</b> <code>persist</code> và <code>find</code> làm gì?</summary>

`persist` đưa entity mới vào theo dõi và sẽ `INSERT`. `find` đọc một dòng theo khóa chính, không có thì trả về `null`.

</details>

<details>
<summary><b>Câu 3:</b> JPQL khác SQL thế nào?</summary>

JPQL viết theo tên class và thuộc tính, ví dụ `FROM Student s WHERE s.name = :name`. Hibernate dịch sang SQL.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao phải dùng <code>:name</code> thay vì nối chuỗi?</summary>

Tránh SQL injection, giống dấu hỏi trong `PreparedStatement`.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao entity cần constructor rỗng?</summary>

Hibernate tạo object trước rồi mới gán dữ liệu đọc từ database. Để `protected` là đủ.

</details>

<details>
<summary><b>Câu 6:</b> Ghi dữ liệu ngoài transaction thì sao?</summary>

Báo `No EntityManager with actual transaction available`.

</details>

### Persistence context

<details>
<summary><b>Câu 7:</b> Persistence context là gì?</summary>

Vùng nhớ giữ các entity đang được theo dõi trong một transaction.

</details>

<details>
<summary><b>Câu 8:</b> Trong một transaction, <code>find</code> cùng <code>id</code> hai lần thì có mấy câu SQL?</summary>

Một. Lần hai lấy từ vùng nhớ, và ra đúng object cũ.

</details>

<details>
<summary><b>Câu 9:</b> Cache cấp một có tắt được không?</summary>

Không. Nó luôn bật và sống trong phạm vi một transaction.

</details>

<details>
<summary><b>Câu 10:</b> Dirty checking là gì?</summary>

Trước khi flush, Hibernate so entity với bản chụp lúc tải. Khác thì tự gửi `UPDATE`.

</details>

<details>
<summary><b>Câu 11:</b> Trong <code>@Transactional</code>, sửa entity rồi có cần gọi <code>save</code> không?</summary>

Không cần. Cuối transaction nó tự được lưu.

</details>

<details>
<summary><b>Câu 12:</b> Gán lại đúng giá trị cũ có sinh <code>UPDATE</code> không?</summary>

Không, vì so với bản chụp thì không khác gì.

</details>

<details>
<summary><b>Câu 13:</b> Rủi ro của dirty checking là gì?</summary>

Sửa entity để hiển thị, như che số điện thoại, sẽ bị lưu thật vào database.

</details>

### Bốn trạng thái

<details>
<summary><b>Câu 14:</b> Kể bốn trạng thái của entity.</summary>

Mới (transient), được quản lý (managed), tách rời (detached), đã xóa (removed).

</details>

<details>
<summary><b>Câu 15:</b> Entity trở thành tách rời khi nào?</summary>

Khi transaction kết thúc, hoặc gọi `detach`, `clear`.

</details>

<details>
<summary><b>Câu 16:</b> Sửa entity tách rời thì sao?</summary>

Không có gì được lưu, cho tới khi gọi `merge` hoặc `save`.

</details>

<details>
<summary><b>Câu 17:</b> <code>merge(outside)</code> có làm <code>outside</code> thành được quản lý không?</summary>

Không. Nó trả về một object khác đang được quản lý, phải dùng object đó.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao không <code>remove</code> được entity tách rời?</summary>

JPA chỉ xóa entity đang được quản lý. Hãy `find` lại rồi xóa.

</details>

### Flush và commit

<details>
<summary><b>Câu 19:</b> Flush là gì?</summary>

Gửi các thay đổi đang chờ xuống database bằng SQL.

</details>

<details>
<summary><b>Câu 20:</b> Flush khác commit thế nào?</summary>

Sau flush, transaction vẫn hoàn lại được. Commit mới chốt.

</details>

<details>
<summary><b>Câu 21:</b> Flush tự chạy khi nào?</summary>

Trước khi commit, và trước khi chạy JPQL có thể bị ảnh hưởng.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao <code>persist</code> với khóa tự tăng lại <code>INSERT</code> ngay?</summary>

Chỉ database biết `id` mới là bao nhiêu, nên phải chèn mới có.

</details>

<details>
<summary><b>Câu 23:</b> Nhập 10 000 dòng bằng <code>persist</code> nên làm gì để không đầy bộ nhớ?</summary>

Cứ một lô, ví dụ 100 dòng, thì `flush()` rồi `clear()`.

</details>

### Spring Data

<details>
<summary><b>Câu 24:</b> <code>save()</code> của Spring Data làm gì bên trong?</summary>

`id` rỗng thì `persist`, có `id` thì `merge`.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao gán sẵn <code>id</code> rồi <code>save</code> lại sinh thêm một câu <code>SELECT</code>?</summary>

Spring Data tưởng là dòng cũ nên gọi `merge`, và `merge` phải đọc trước.

</details>

<details>
<summary><b>Câu 26:</b> <code>getReferenceById</code> dùng khi nào?</summary>

Khi chỉ cần gán khóa ngoại, không cần đọc cả dòng. Nó trả về proxy chưa hỏi database.

</details>

<details>
<summary><b>Câu 27:</b> <code>UPDATE</code> bằng JPQL có làm đổi các entity đang trong vùng nhớ không?</summary>

Không. Chúng vẫn giữ giá trị cũ, cần `clear()` hoặc `clearAutomatically = true`.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao <code>EntityManager</code> được tiêm vào bean singleton mà vẫn an toàn?</summary>

Đó là proxy, mỗi lần gọi nó dùng `EntityManager` của transaction hiện tại.

</details>

<details>
<summary><b>Câu 29:</b> <code>open-in-view=true</code> có tác hại gì?</summary>

Giữ kết nối database suốt request và che giấu truy vấn chạy ngoài service.

</details>

<details>
<summary><b>Câu 30:</b> Cache cấp hai khác cấp một thế nào?</summary>

Cấp hai dùng chung cho cả ứng dụng, phải tự bật. Nhiều dự án dùng `@Cacheable` thay thế.

</details>

---

| [« Phần Core, bài 11: AOP chuyên sâu](../core/11-aop-in-depth.md) | [Về đầu trang](#bài-1-entitymanager-và-bộ-nhớ-tạm-của-hibernate-persistence-context) | [Bài 2: Quan hệ một một »](./02-one-to-one.md) |
| :--- | :---: | ---: |
