# Bài 7: Ai sửa, sửa lúc nào, và hai người cùng sửa (Auditing & Locking)

> **Spring Boot · Data · Bài 7/13**
>
> Hai câu hỏi mà dự án nào cũng gặp. Một: "Dòng này do **ai** sửa, **lúc nào**?" Spring Data tự ghi giúp bạn, khỏi phải nhớ. Hai: "Hai người **cùng sửa một dòng** thì ai thắng?" Nếu không làm gì, người lưu sau sẽ xóa sạch công sức của người trước mà không ai hay biết.

**Sau bài này bạn sẽ nắm được:**

- [x] Tự động ghi ngày tạo, ngày sửa, người tạo, người sửa
- [x] Tái hiện lỗi mất cập nhật bằng code chạy được
- [x] Chặn nó bằng khóa lạc quan `@Version`
- [x] Dùng khóa bi quan `PESSIMISTIC_WRITE` khi tranh chấp cao
- [x] Chọn đúng loại khóa, và trả mã lỗi hợp lý cho người dùng

**Bản đồ bài học:**

```mermaid
mindmap
  root((Auditing và khóa))
    Auditing
      CreatedDate
      LastModifiedDate
      CreatedBy
      Lớp cha chung
    Mất cập nhật
      Tái hiện
      Vì sao im lặng
    Khóa lạc quan
      Version
      Thử lại
      Mã 409
    Khóa bi quan
      FOR UPDATE
      Thời gian chờ
      Deadlock
    Không cần khóa
      UPDATE có điều kiện
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Học lỗi **trước**, cách chữa sau. Chạy ví dụ mục 2, nhìn dữ liệu bị mất rồi mới đọc tiếp.
> 2. Khi dạy, cho hai bạn cùng sửa một tờ giấy: mỗi người chép về một bản, sửa, rồi nộp lại đè lên bản gốc.
> 3. Lạc quan là "cứ làm, cuối cùng kiểm tra". Bi quan là "giữ chặt rồi mới làm". Hai cái tên nói đúng tính cách của chúng.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Persistence Context](./01-entity-manager-and-persistence-context.md), [ACID](../../database/sql/09-acid.md). Nên đọc thêm [Race condition](../../system-design/01-race-condition.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cấu hình database như [bài 1](./01-entity-manager-and-persistence-context.md#11-chuẩn-bị).
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Database là **MySQL 8**, Hibernate ORM 7.4.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Auditing: ai làm, lúc nào](#1-auditing-ai-làm-lúc-nào)
2. [Mất cập nhật: xem tận mắt](#2-mất-cập-nhật-xem-tận-mắt)
3. [Khóa lạc quan: @Version](#3-khóa-lạc-quan-version)
4. [Khóa bi quan: FOR UPDATE](#4-khóa-bi-quan-for-update)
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

Trung tâm Sao Mai có một **tờ thời khóa biểu** dùng chung.

Chị Thư chụp ảnh tờ đó, về bàn sửa giờ lớp Toán. Cùng lúc, anh Khang cũng chụp ảnh, về sửa phòng lớp Anh. Chị Thư sửa xong, in bản mới **dán đè** lên. Năm phút sau anh Khang dán bản của mình **đè lên bản của chị**. Giờ mới của lớp Toán biến mất. Không ai làm sai, cũng không ai biết.

Trung tâm thử hai cách.

**Cách một.** Góc tờ giấy ghi **số phiên bản**: "bản 7". Ai muốn dán bản mới phải trả lời: "Tôi sửa từ bản số mấy?". Chị Thư nói bản 7, tờ trên tường đang là 7, dán được, giờ thành bản 8. Anh Khang nói bản 7, mà tường đang là 8. "Có người sửa trước anh rồi, xem lại đi".

**Cách hai.** Ai muốn sửa thì **gỡ tờ giấy mang về bàn**. Người khác tới thấy tường trống thì phải đứng đợi. An toàn tuyệt đối, nhưng nếu người kia đi ăn trưa thì cả trung tâm cùng đợi.

![Hai người cùng sửa thời khóa biểu: ghi số phiên bản, hoặc gỡ hẳn tờ giấy mang về](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/07-story.png)

Đối chiếu sang JPA:

- Dán đè lên nhau là **lost update** (mất cập nhật).
- Số phiên bản là **`@Version`**, khóa **lạc quan**.
- Gỡ tờ giấy mang về là **`SELECT ... FOR UPDATE`**, khóa **bi quan**.
- Chữ ký và ngày giờ ở góc giấy là **auditing**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Auditing** | Tự ghi ai làm, lúc nào | Chữ ký và ngày ở góc giấy |
| **Lost update** | Người lưu sau đè mất thay đổi của người trước | Dán đè lên nhau |
| **Optimistic lock** | Không khóa gì, tới lúc lưu mới kiểm tra | Hỏi "sửa từ bản số mấy" |
| **Pessimistic lock** | Giữ chặt dòng từ lúc đọc | Gỡ tờ giấy mang về |
| **Version** | Số tăng thêm mỗi lần dòng được sửa | "Bản 7" |
| **Deadlock** | Hai bên giữ hai thứ và chờ nhau mãi | Mỗi người giữ một tờ, cùng đợi tờ kia |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Bật auditing, chặn mất cập nhật bằng `@Version` |
| **Lần hai** | 4, 5 | Dùng khóa bi quan, chọn đúng loại khóa |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về thử lại, deadlock, khóa phân tán |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Auditing: ai làm, lúc nào

### 1.1. Thời gian

Ba bước: bật bằng `@EnableJpaAuditing`, gắn bộ lắng nghe lên entity, dán nhãn lên thuộc tính. Vì entity nào cũng cần, ta viết một **lớp cha chung**:

```java
// AuditedEntity.java
package com.example.demo;

import jakarta.persistence.Column;
import jakarta.persistence.EntityListeners;
import jakarta.persistence.MappedSuperclass;
import org.springframework.data.annotation.CreatedBy;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedBy;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

import java.time.Instant;

@MappedSuperclass                                      // không có bảng riêng, chỉ cho con thừa hưởng cột
@EntityListeners(AuditingEntityListener.class)
public abstract class AuditedEntity {

    @CreatedDate
    @Column(nullable = false, updatable = false)
    private Instant createdAt;

    @LastModifiedDate
    @Column(nullable = false)
    private Instant updatedAt;

    @CreatedBy
    @Column(updatable = false)
    private String createdBy;

    @LastModifiedBy
    private String updatedBy;

    public String history() {
        return "tạo bởi " + createdBy + ", sửa bởi " + updatedBy + ", đã sửa sau khi tạo: " + updatedAt.isAfter(createdAt);
    }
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
public class Course extends AuditedEntity {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;

    protected Course() { }
    public Course(String title) { this.title = title; }
    public void rename(String title) { this.title = title; }
}
```

### 1.2. Người làm

Spring không biết ai đang đăng nhập, bạn phải chỉ cho nó bằng một bean `AuditorAware`:

```java
// AuditConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.domain.AuditorAware;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

import java.util.Optional;

@Configuration
@EnableJpaAuditing
public class AuditConfig {

    static final ThreadLocal<String> CURRENT_USER = new ThreadLocal<>();   // giả lập người đang đăng nhập

    @Bean
    AuditorAware<String> auditorAware() {
        return () -> Optional.ofNullable(CURRENT_USER.get()).or(() -> Optional.of("hệ thống"));
    }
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
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) throws Exception {
        var context = SpringApplication.run(DemoApplication.class, args);
        CourseRepository courses = context.getBean(CourseRepository.class);
        TransactionTemplate tx = new TransactionTemplate(context.getBean(PlatformTransactionManager.class));

        AuditConfig.CURRENT_USER.set("thu");
        courses.save(new Course("Toán 9"));
        System.out.println(courses.findById(1L).orElseThrow().history());

        Thread.sleep(50);
        AuditConfig.CURRENT_USER.set("khang");
        tx.executeWithoutResult(s -> courses.findById(1L).orElseThrow().rename("Toán 9 nâng cao"));
        System.out.println(courses.findById(1L).orElseThrow().history());
    }
}
```

**Kết quả:**

```text
tạo bởi thu, sửa bởi thu, đã sửa sau khi tạo: false
tạo bởi thu, sửa bởi khang, đã sửa sau khi tạo: true
```

Có Spring Security thì lấy tên từ `SecurityContextHolder`:

```java
return () -> Optional.ofNullable(SecurityContextHolder.getContext().getAuthentication())
        .filter(Authentication::isAuthenticated)
        .map(Authentication::getName);
```

> [!NOTE]
> Auditing chỉ cho biết lần sửa **cuối cùng**. Muốn xem lại **mọi** lần sửa thì cần bảng lịch sử, viết tay hoặc dùng Hibernate Envers. Và câu `UPDATE` bằng JPQL **không** đi qua bộ lắng nghe, nên `updatedAt` không đổi.

---

## 2. Mất cập nhật: xem tận mắt

Khóa học còn 10 chỗ. Hai nhân viên cùng mở trang, mỗi người trừ đi số khách của mình. Mỗi "nhân viên" là một transaction riêng, đọc **trước** khi người kia lưu:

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
    private int seats;

    protected Course() { }
    public Course(int seats) { this.seats = seats; }
    public void take(int count) { this.seats -= count; }
    public int getSeats() { return seats; }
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

import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) throws Exception {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        TransactionTemplate tx = new TransactionTemplate(context.getBean(PlatformTransactionManager.class));
        tx.executeWithoutResult(s -> em.persist(new Course(10)));

        CyclicBarrier bothHaveRead = new CyclicBarrier(2);          // bắt cả hai cùng đọc xong mới đi tiếp
        try (var pool = Executors.newFixedThreadPool(2)) {
            for (int people : new int[] {3, 4}) {
                pool.submit(() -> {
                    try {
                        tx.executeWithoutResult(s -> {
                            Course course = em.find(Course.class, 1L);
                            await(bothHaveRead);
                            course.take(people);
                        });
                        System.out.println("trừ " + people + ": thành công");
                    } catch (Exception e) {
                        System.out.println("trừ " + people + ": " + e.getClass().getSimpleName());
                    }
                });
            }
        }
        System.out.println("Đúng ra còn 3, thực tế còn ít nhất 6: " + (em.find(Course.class, 1L).getSeats() >= 6));
    }

    static void await(CyclicBarrier barrier) {
        try { barrier.await(5, TimeUnit.SECONDS); } catch (Exception e) { throw new IllegalStateException(e); }
    }
}
```

**Kết quả:**

```text
trừ 3: thành công
trừ 4: thành công
Đúng ra còn 3, thực tế còn ít nhất 6: true
```

Cả hai đều báo **thành công**. Cả hai cùng đọc được 10, một người ghi 7, một người ghi 6. Ai ghi sau thì thắng. `@Transactional` **không** giúp được, vì mỗi transaction đều đúng theo góc nhìn của riêng nó.

---

## 3. Khóa lạc quan: `@Version`

### 3.1. Thêm một thuộc tính

Chỉ một dòng trong entity, phần còn lại của ví dụ giữ nguyên:

```java
// Course.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import jakarta.persistence.Version;

@Entity
@Table(name = "courses")
public class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Version
    private int version;                       // Hibernate tự tăng, bạn không bao giờ gán

    private int seats;

    protected Course() { }
    public Course(int seats) { this.seats = seats; }
    public void take(int count) { this.seats -= count; }
    public int getSeats() { return seats; }
}
```

**Kết quả:**

```text
Hibernate: update courses set seats=?,version=? where id=? and version=?
Hibernate: update courses set seats=?,version=? where id=? and version=?
trừ 3: thành công
trừ 4: ObjectOptimisticLockingFailureException
```

Một người thành công, một người nhận `ObjectOptimisticLockingFailureException`. Bí mật nằm trong câu `UPDATE`:

```sql
UPDATE courses SET seats = 7, version = 1 WHERE id = 1 AND version = 0
```

Người thứ hai cũng gửi `WHERE version = 0`, nhưng lúc này version đã là 1. **Không dòng nào khớp**, số dòng bị ảnh hưởng là 0, và Hibernate hiểu ngay rằng có người đã sửa trước.

```mermaid
sequenceDiagram
    participant A as Chị Thư
    participant D as Database
    participant B as Anh Khang
    A->>D: đọc: 10 chỗ, version 0
    B->>D: đọc: 10 chỗ, version 0
    A->>D: UPDATE ... WHERE version = 0
    D-->>A: 1 dòng, version thành 1
    B->>D: UPDATE ... WHERE version = 0
    D-->>B: 0 dòng: từ chối
```

### 3.2. Rồi sao nữa? Xử lý khi thua

Có hai hướng, tùy ai là người sửa:

**Máy tự làm được** (trừ kho, cộng điểm): đọc lại và **thử lại** vài lần. Mỗi lần thử phải là **transaction mới**, nên vòng lặp nằm **ngoài** `@Transactional`:

```java
// DemoApplication.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

import java.util.concurrent.Executors;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) throws Exception {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        TransactionTemplate tx = new TransactionTemplate(context.getBean(PlatformTransactionManager.class));
        tx.executeWithoutResult(s -> em.persist(new Course(10)));

        try (var pool = Executors.newFixedThreadPool(5)) {
            for (int i = 0; i < 5; i++) {
                pool.submit(() -> takeWithRetry(tx, em));
            }
        }
        System.out.println("5 người, mỗi người 1 chỗ, còn lại: " + em.find(Course.class, 1L).getSeats());
    }

    static void takeWithRetry(TransactionTemplate tx, EntityManager em) {
        for (int attempt = 1; attempt <= 10; attempt++) {
            try {
                tx.executeWithoutResult(s -> em.find(Course.class, 1L).take(1));
                return;
            } catch (OptimisticLockingFailureException e) {
                // có người nhanh hơn, vòng lặp đọc lại từ đầu
            }
        }
        System.out.println("bỏ cuộc sau 10 lần");
    }
}
```

**Kết quả:**

```text
5 người, mỗi người 1 chỗ, còn lại: 5
```

**Người sửa trên màn hình**: đừng tự thử lại, vì ghi đè im lặng chính là thứ ta đang tránh. Trả về **`409 Conflict`** kèm lời nhắn "có người vừa sửa, hãy tải lại". Ví dụ đầy đủ ở mục 8.

> [!IMPORTANT]
> Với màn hình sửa, `version` phải **đi một vòng**: gửi ra cùng dữ liệu, trình duyệt giữ lại, gửi về khi lưu. Nếu không, lúc lưu bạn đọc lại entity với version mới nhất và việc kiểm tra mất hết ý nghĩa.

---

## 4. Khóa bi quan: `FOR UPDATE`

Khi rất nhiều người giành **cùng một dòng** (vé concert, hàng giảm giá sốc), khóa lạc quan khiến đa số phải làm lại nhiều lần. Lúc đó nên xếp hàng ngay từ lúc đọc:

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
    private int seats;

    protected Course() { }
    public Course(int seats) { this.seats = seats; }
    public boolean take() { if (seats == 0) return false; seats--; return true; }
    public int getSeats() { return seats; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import jakarta.persistence.LockModeType;
import jakarta.persistence.QueryHint;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.jpa.repository.QueryHints;

import java.util.Optional;

public interface CourseRepository extends JpaRepository<Course, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "3000"))   // chờ tối đa 3 giây
    @Query("SELECT c FROM Course c WHERE c.id = :id")
    Optional<Course> findForUpdate(Long id);
}
```

```java
// SeatService.java
package com.example.demo;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class SeatService {
    private final CourseRepository courses;

    public SeatService(CourseRepository courses) { this.courses = courses; }

    @Transactional
    public boolean take(Long courseId) {
        return courses.findForUpdate(courseId).orElseThrow().take();
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) throws Exception {
        var context = SpringApplication.run(DemoApplication.class, args);
        CourseRepository courses = context.getBean(CourseRepository.class);
        SeatService service = context.getBean(SeatService.class);
        courses.save(new Course(3));

        AtomicInteger winners = new AtomicInteger();
        try (var pool = Executors.newFixedThreadPool(8)) {
            for (int i = 0; i < 20; i++) {
                pool.submit(() -> { if (service.take(1L)) winners.incrementAndGet(); });
            }
        }
        System.out.println("20 người giành 3 chỗ, có chỗ: " + winners.get()
                + ", còn lại: " + courses.findById(1L).orElseThrow().getSeats());
    }
}
```

**Kết quả:**

```text
20 người giành 3 chỗ, có chỗ: 3, còn lại: 0
```

Câu SQL được thêm `for update`. Người đến sau **đứng đợi** cho tới khi transaction của người trước kết thúc, rồi đọc được số mới nhất. Không ai phải thử lại, nhưng mọi người phải xếp hàng.

Ba điều cần nhớ:

- Phải có `@Transactional`. Khóa được nhả khi transaction kết thúc.
- Đừng làm việc lâu khi đang giữ khóa, đặc biệt là **gọi mạng**.
- Khóa nhiều dòng thì luôn theo **cùng một thứ tự**, ví dụ theo `id`, để tránh deadlock.

---

## 5. Chọn cách nào?

![Bảng chọn: câu UPDATE có điều kiện, khóa lạc quan, khóa bi quan](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/07-choose.png)

### 5.1. Có khi không cần khóa gì

Chỉ trừ một con số? Một câu SQL là đủ, và nhanh nhất:

```java
@Modifying
@Query("UPDATE Course c SET c.seats = c.seats - 1 WHERE c.id = :id AND c.seats > 0")
int takeOne(Long id);          // trả về 1: có chỗ, trả về 0: hết
```

Database tự khóa dòng trong đúng khoảnh khắc chạy câu đó. Đọc và ghi gộp làm một nên không ai chen vào giữa được.

### 5.2. Bảng so sánh

| | `UPDATE` có điều kiện | `@Version` | `PESSIMISTIC_WRITE` |
| :--- | :--- | :--- | :--- |
| Hợp với | Cộng trừ một con số | Người dùng sửa form, ít tranh chấp | Nhiều người giành một dòng, logic phức tạp |
| Người đến sau | Chờ rất ngắn | Bị từ chối, làm lại | Đứng đợi |
| Giữ khóa trong lúc suy nghĩ | Không | Không | Có |
| Rủi ro | Logic phải viết được trong SQL | Nhiều lần thử lại khi đông | Deadlock, chờ lâu |

Mặc định nên chọn: **thêm `@Version` vào mọi entity mà người dùng sửa được**. Nó gần như miễn phí.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Vì sao gọi là "lạc quan" và "bi quan"?

Lạc quan tin rằng ít khi đụng nhau, nên cứ làm rồi kiểm tra sau. Bi quan tin rằng thế nào cũng đụng, nên giữ chặt từ đầu.

### 6.2. Khóa lạc quan có khóa gì ở database không?

Không có khóa nào được giữ giữa lúc đọc và lúc ghi. Vì vậy nó dùng được cả khi hai lần đó cách nhau **mười phút**, qua hai request khác nhau. Khóa bi quan thì không thể.

### 6.3. `@Version` dùng kiểu gì?

`int`, `long` hoặc `Instant`. Nên dùng số: hai lần sửa trong cùng một tích tắc vẫn phân biệt được.

### 6.4. Xóa có kiểm tra version không?

Có, khi xóa qua entity: `DELETE ... WHERE id = ? AND version = ?`. Câu `DELETE` hay `UPDATE` viết bằng JPQL thì **không**, bạn phải tự thêm điều kiện.

### 6.5. Deadlock

Transaction 1 khóa dòng A rồi xin B. Transaction 2 khóa B rồi xin A. Không ai nhường. MySQL phát hiện và hủy một bên, Spring đổi thành `CannotAcquireLockException` hoặc `DeadlockLoserDataAccessException`. Cách phòng: khóa theo cùng thứ tự. Cách chữa: thử lại cả transaction.

### 6.6. Chạy nhiều máy chủ thì sao?

Cả ba cách đều an toàn, vì khóa nằm **ở database**, nơi mọi máy cùng nhìn vào. `synchronized` hay `ReentrantLock` của Java thì chỉ có tác dụng trong **một** máy.

---

## 7. Đoán kết quả

### 7.1. Ai thắng?

Entity có `@Version`, đang là 5. Request A đọc (version 5), request B đọc (version 5). B lưu trước, A lưu sau. Cột version cuối cùng là mấy, dữ liệu của ai?

<details>
<summary><b>Xem đáp án</b></summary>

Version là **6**, dữ liệu của **B**. A bị từ chối. Với khóa lạc quan, người **lưu trước** thắng. Không có khóa thì ngược lại: người **lưu sau** thắng.

</details>

### 7.2. Vì sao vẫn mất dữ liệu?

```java
@PutMapping("/courses/{id}")
@Transactional
public void update(@PathVariable Long id, @RequestBody CourseForm form) {
    Course course = courses.findById(id).orElseThrow();
    course.rename(form.title());
}
```

`Course` có `@Version`. Hai người mở form lúc 9 giờ, một người lưu 9:05, một người lưu 9:10. Có ai bị báo lỗi không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không ai cả**, và thay đổi lúc 9:05 bị mất. Lúc 9:10, code đọc lại entity với version **mới nhất** rồi lưu, nên luôn khớp. `@Version` chỉ bảo vệ hai transaction chồng lên nhau trong vài mili giây. Để bảo vệ suốt mười phút, form phải mang theo version cũ và code phải so sánh. Xem mục 8.

</details>

---

## 8. Ví dụ tổng hợp

API sửa khóa học bảo vệ được cả trường hợp người dùng mở form rất lâu. `version` đi một vòng ra trình duyệt rồi về:

```java
// Course.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.EntityListeners;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import jakarta.persistence.Version;
import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.data.annotation.LastModifiedBy;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

@Entity
@Table(name = "courses")
@EntityListeners(AuditingEntityListener.class)
public class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Version
    private int version;

    private String title;
    private String room;

    @LastModifiedBy
    private String updatedBy;

    protected Course() { }
    public Course(String title, String room) { this.title = title; this.room = room; }

    public void edit(String title, String room, int expectedVersion) {
        if (expectedVersion != version) {
            throw new OptimisticLockingFailureException("Đã có người sửa trước");
        }
        this.title = title;
        this.room = room;
    }

    public Long getId() { return id; }
    public int getVersion() { return version; }
    public String getTitle() { return title; }
    public String getRoom() { return room; }
    public String getUpdatedBy() { return updatedBy; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface CourseRepository extends JpaRepository<Course, Long> { }
```

```java
// AuditConfig.java
package com.example.demo;

import jakarta.servlet.http.HttpServletRequest;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.domain.AuditorAware;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;
import org.springframework.web.context.request.RequestContextHolder;

import java.util.Optional;

@Configuration
@EnableJpaAuditing
public class AuditConfig {
    @Bean
    AuditorAware<String> auditorAware(HttpServletRequest request) {
        return () -> RequestContextHolder.getRequestAttributes() == null
                ? Optional.of("hệ thống") : Optional.ofNullable(request.getHeader("X-User"));
    }
}
```

```java
// CourseService.java
package com.example.demo;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class CourseService {

    public record CourseView(Long id, String title, String room, int version, String updatedBy) {
        static CourseView of(Course c) {
            return new CourseView(c.getId(), c.getTitle(), c.getRoom(), c.getVersion(), c.getUpdatedBy());
        }
    }

    private final CourseRepository courses;

    public CourseService(CourseRepository courses) { this.courses = courses; }

    @Transactional(readOnly = true)
    public CourseView get(Long id) { return CourseView.of(courses.findById(id).orElseThrow()); }

    @Transactional
    public CourseView edit(Long id, String title, String room, int version) {
        Course course = courses.findById(id).orElseThrow();
        course.edit(title, room, version);
        courses.flush();                       // để version và updatedBy mới có trong câu trả lời
        return CourseView.of(course);
    }
}
```

```java
// CourseController.java
package com.example.demo;

import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/courses/{id}")
public class CourseController {

    public record EditRequest(String title, String room, int version) { }

    private final CourseService service;

    public CourseController(CourseService service) { this.service = service; }

    @GetMapping
    public CourseService.CourseView get(@PathVariable Long id) { return service.get(id); }

    @PutMapping
    public CourseService.CourseView edit(@PathVariable Long id, @RequestBody EditRequest body) {
        return service.edit(id, body.title(), body.room(), body.version());
    }

    @ExceptionHandler(OptimisticLockingFailureException.class)
    @ResponseStatus(HttpStatus.CONFLICT)
    public String conflict() { return "Có người vừa sửa khóa học này. Hãy tải lại trang."; }
}
```

Chị Thư và anh Khang cùng mở trang (version 0). Chị Thư lưu trước:

```console
$ curl localhost:8080/courses/1
{"id":1,"title":"Toán 9","room":"P101","version":0,"updatedBy":"hệ thống"}
$ curl -H "X-User: thu" -X PUT localhost:8080/courses/1 \
  -H 'Content-Type: application/json' \
  -d '{"title":"Toán 9 nâng cao","room":"P101","version":0}'
{"id":1,"title":"Toán 9 nâng cao","room":"P101","version":1,"updatedBy":"thu"}
$ curl -H "X-User: khang" -X PUT localhost:8080/courses/1 \
  -H 'Content-Type: application/json' \
  -d '{"title":"Toán 9","room":"P205","version":0}'
Có người vừa sửa khóa học này. Hãy tải lại trang.
$ curl localhost:8080/courses/1
{"id":1,"title":"Toán 9 nâng cao","room":"P101","version":1,"updatedBy":"thu"}
```

Anh Khang nhận `409`, tải lại, thấy tên mới của chị Thư, rồi sửa phòng trên bản mới nhất. Không ai mất gì.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `createdAt` luôn là `null` | Thiếu `@EnableJpaAuditing` hoặc `@EntityListeners` | Thêm cả hai |
| `updatedAt` không đổi sau khi sửa hàng loạt | `UPDATE` bằng JPQL không qua bộ lắng nghe | Tự ghi thêm cột đó trong câu JPQL |
| Có `@Version` mà vẫn mất dữ liệu của form | Không gửi version ra và nhận về | So sánh version của form |
| Thử lại mãi vẫn lỗi | Vòng lặp nằm **trong** `@Transactional` | Đưa vòng lặp ra ngoài |
| `Query requires transaction be in progress` | Dùng `@Lock` mà thiếu `@Transactional` | Thêm `@Transactional` ở service |
| Cả hệ thống chậm khi đông khách | Giữ khóa bi quan trong lúc gọi mạng | Gọi mạng trước hoặc sau transaction |
| `Lock wait timeout exceeded` | Có transaction giữ khóa quá lâu | Tìm và rút ngắn transaction đó |

---

## 10. Tóm tắt nhanh

- **Auditing**: `@EnableJpaAuditing`, `AuditingEntityListener`, bốn nhãn thời gian và người. Đặt trong lớp cha `@MappedSuperclass`.
- **Mất cập nhật** xảy ra kể cả khi có `@Transactional`.
- **`@Version`**: người lưu trước thắng, người sau nhận lỗi. Nên có ở mọi entity người dùng sửa được.
- Form mở lâu: version phải **đi ra và quay về**, trả `409` khi lệch.
- **`PESSIMISTIC_WRITE`**: xếp hàng từ lúc đọc, dùng khi tranh chấp cao, transaction phải ngắn.
- Chỉ cộng trừ số thì một câu `UPDATE ... WHERE seats > 0` là đủ.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chọn loại khóa

1. Sửa hồ sơ cá nhân
2. Bán 100 vé giá sốc cho 50 000 người bấm cùng lúc
3. Đếm lượt xem bài viết
4. Kế toán duyệt một phiếu chi, có nhiều bước kiểm tra trong một transaction

<details>
<summary><b>Xem đáp án</b></summary>

1. `@Version`. 2. `UPDATE` có điều kiện, hoặc đưa ra Redis. Khóa bi quan sẽ tạo hàng đợi khổng lồ giữ hết kết nối. 3. `UPDATE ... SET views = views + 1`, không cần khóa gì thêm. 4. `PESSIMISTIC_WRITE`, vì hai người không được cùng duyệt một phiếu và logic phức tạp.

</details>

### 11.2. Vừa: Rút tiền

`Wallet(owner, balance)` có `@Version`. Viết `withdraw` với thử lại tối đa 5 lần. 10 thread cùng rút, mỗi thread 100, số dư ban đầu 500. Kết quả phải là đúng 5 người rút được:

```text
rút được: 5 người, còn 0
```

<details>
<summary><b>Gợi ý</b></summary>

Thiếu tiền thì trả về `false` ngay, không thử lại. Chỉ thử lại với `OptimisticLockingFailureException`. Số lần thử nên đủ lớn, hoặc lặp cho tới khi biết chắc kết quả.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// Wallet.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Version;

@Entity
public class Wallet {
    @Id private String owner;
    @Version private int version;
    private int balance;

    protected Wallet() { }
    public Wallet(String owner, int balance) { this.owner = owner; this.balance = balance; }

    public boolean withdraw(int amount) {
        if (balance < amount) return false;
        balance -= amount;
        return true;
    }
    public int getBalance() { return balance; }
}
```

```java
// WalletService.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.locks.LockSupport;

@Service
public class WalletService {
    private final EntityManager em;
    private final TransactionTemplate tx;

    public WalletService(EntityManager em, PlatformTransactionManager manager) {
        this.em = em;
        this.tx = new TransactionTemplate(manager);
    }

    public boolean withdraw(String owner, int amount) {
        for (int attempt = 1; attempt <= 20; attempt++) {
            try {
                return Boolean.TRUE.equals(tx.execute(s -> em.find(Wallet.class, owner).withdraw(amount)));
            } catch (OptimisticLockingFailureException e) {
                LockSupport.parkNanos(ThreadLocalRandom.current().nextLong(5_000_000));   // nghỉ ngẫu nhiên tối đa 5 ms
            }
        }
        throw new IllegalStateException("Hệ thống đang bận");
    }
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

import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        EntityManager em = context.getBean(EntityManager.class);
        WalletService service = context.getBean(WalletService.class);
        new TransactionTemplate(context.getBean(PlatformTransactionManager.class))
                .executeWithoutResult(s -> em.persist(new Wallet("An", 500)));

        AtomicInteger success = new AtomicInteger();
        try (var pool = Executors.newFixedThreadPool(10)) {
            for (int i = 0; i < 10; i++) {
                pool.submit(() -> { if (service.withdraw("An", 100)) success.incrementAndGet(); });
            }
        }
        System.out.println("rút được: " + success.get() + " người, còn " + em.find(Wallet.class, "An").getBalance());
    }
}
```

Nghỉ một khoảng **ngẫu nhiên** giữa các lần thử để mọi người đừng lao vào cùng lúc lần nữa. Kỹ thuật này gọi là **backoff** kèm **jitter**.

</details>

### 11.3. Khó: Chuyển ghế giữa hai lớp

`moveSeat(Long from, Long to)` trừ một chỗ ở lớp này, cộng cho lớp kia, dùng khóa bi quan. Hai người cùng gọi `moveSeat(1, 2)` và `moveSeat(2, 1)` thì có nguy cơ gì? Viết lại cho an toàn.

<details>
<summary><b>Gợi ý</b></summary>

Người thứ nhất khóa lớp 1 rồi xin lớp 2. Người thứ hai khóa lớp 2 rồi xin lớp 1.

</details>

<details>
<summary><b>Lời giải</b></summary>

Nguy cơ **deadlock**. Sửa bằng cách luôn khóa dòng có `id` nhỏ trước, bất kể chiều chuyển:

```java
@Transactional
public void moveSeat(Long from, Long to) {
    Long first = Math.min(from, to);
    Long second = Math.max(from, to);
    Course a = courses.findForUpdate(first).orElseThrow();
    Course b = courses.findForUpdate(second).orElseThrow();

    Course source = from.equals(first) ? a : b;
    Course target = from.equals(first) ? b : a;
    source.removeSeat();
    target.addSeat();
}
```

Cả hai người đều xin lớp 1 trước. Người đến sau đợi ở ngay bước đầu, chưa giữ gì trong tay, nên không thể có vòng chờ.

</details>

---

## 12. Câu hỏi ôn tập

### Auditing

<details>
<summary><b>Câu 1:</b> Auditing trong Spring Data làm gì?</summary>

Tự ghi thời gian tạo, thời gian sửa, người tạo, người sửa vào entity.

</details>

<details>
<summary><b>Câu 2:</b> Cần những gì để bật?</summary>

`@EnableJpaAuditing`, `@EntityListeners(AuditingEntityListener.class)` trên entity, và các nhãn như `@CreatedDate`.

</details>

<details>
<summary><b>Câu 3:</b> <code>AuditorAware</code> để làm gì?</summary>

Cho Spring Data biết ai đang thao tác, thường lấy từ Spring Security.

</details>

<details>
<summary><b>Câu 4:</b> <code>@MappedSuperclass</code> khác <code>@Entity</code> thế nào?</summary>

Không có bảng riêng, chỉ cho các entity con thừa hưởng cột.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao cột <code>createdAt</code> nên có <code>updatable = false</code>?</summary>

Để không câu `UPDATE` nào đổi được ngày tạo.

</details>

<details>
<summary><b>Câu 6:</b> Auditing có lưu lịch sử mọi lần sửa không?</summary>

Không, chỉ biết lần cuối. Muốn đủ lịch sử thì cần bảng riêng hoặc Hibernate Envers.

</details>

<details>
<summary><b>Câu 7:</b> <code>UPDATE</code> bằng JPQL có làm <code>updatedAt</code> đổi không?</summary>

Không, vì không đi qua bộ lắng nghe của entity.

</details>

### Mất cập nhật

<details>
<summary><b>Câu 8:</b> Lost update là gì?</summary>

Hai người cùng đọc một dòng, cùng sửa, người lưu sau ghi đè mất thay đổi của người trước.

</details>

<details>
<summary><b>Câu 9:</b> <code>@Transactional</code> có tự chặn được lost update không?</summary>

Không. Mỗi transaction đều hợp lệ, chỉ là dựa trên dữ liệu đã cũ.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao lỗi này nguy hiểm?</summary>

Không có thông báo nào. Cả hai người đều thấy "lưu thành công".

</details>

### Khóa lạc quan

<details>
<summary><b>Câu 11:</b> <code>@Version</code> hoạt động thế nào?</summary>

Mỗi lần sửa, version tăng lên. Câu `UPDATE` có thêm `WHERE version = giá trị cũ`, không khớp thì báo lỗi.

</details>

<details>
<summary><b>Câu 12:</b> Ai thắng khi dùng <code>@Version</code>?</summary>

Người lưu trước. Người lưu sau nhận `ObjectOptimisticLockingFailureException`.

</details>

<details>
<summary><b>Câu 13:</b> Có cần tự gán giá trị cho version không?</summary>

Không. Hibernate tự quản lý, tự gán có thể làm hỏng việc kiểm tra.

</details>

<details>
<summary><b>Câu 14:</b> Khi nào nên tự động thử lại?</summary>

Khi máy có thể tự tính lại từ dữ liệu mới, như trừ kho. Không tự thử lại khi con người vừa sửa form.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao vòng lặp thử lại phải nằm ngoài <code>@Transactional</code>?</summary>

Mỗi lần thử cần transaction mới để đọc dữ liệu mới. Transaction cũ đã hỏng.

</details>

<details>
<summary><b>Câu 16:</b> Hai người mở form 10 phút rồi lưu, cần làm gì để phát hiện?</summary>

Gửi version ra cùng form, nhận về khi lưu và so với version hiện tại.

</details>

<details>
<summary><b>Câu 17:</b> Nên trả mã HTTP nào khi version lệch?</summary>

`409 Conflict`, kèm lời nhắn tải lại dữ liệu.

</details>

<details>
<summary><b>Câu 18:</b> Có khóa nào được giữ ở database giữa lúc đọc và lúc ghi không?</summary>

Không. Vì vậy dùng được cả khi hai việc cách nhau rất lâu.

</details>

### Khóa bi quan

<details>
<summary><b>Câu 19:</b> <code>PESSIMISTIC_WRITE</code> sinh ra câu SQL gì?</summary>

`SELECT ... FOR UPDATE`, khóa dòng cho tới hết transaction.

</details>

<details>
<summary><b>Câu 20:</b> Người khác đọc dòng đang bị khóa bằng <code>FOR UPDATE</code> thì sao?</summary>

Phải đợi. Còn `SELECT` thường thì vẫn đọc được bản cũ.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao phải có <code>@Transactional</code> khi dùng <code>@Lock</code>?</summary>

Khóa sống theo transaction. Không có transaction thì báo lỗi hoặc khóa nhả ngay.

</details>

<details>
<summary><b>Câu 22:</b> Không nên làm gì khi đang giữ khóa bi quan?</summary>

Gọi API bên ngoài hay làm việc lâu, vì mọi người khác đều đang xếp hàng.

</details>

<details>
<summary><b>Câu 23:</b> Tránh deadlock khi khóa hai dòng bằng cách nào?</summary>

Luôn khóa theo cùng một thứ tự, ví dụ `id` nhỏ trước.

</details>

### Chọn cách

<details>
<summary><b>Câu 24:</b> Trừ kho một sản phẩm, cách nào gọn nhất?</summary>

Một câu `UPDATE ... SET stock = stock - 1 WHERE id = ? AND stock > 0` rồi xem số dòng bị ảnh hưởng.

</details>

<details>
<summary><b>Câu 25:</b> Người dùng sửa form thì nên dùng gì?</summary>

`@Version`.

</details>

<details>
<summary><b>Câu 26:</b> Nhiều người giành một dòng với logic phức tạp thì dùng gì?</summary>

`PESSIMISTIC_WRITE` với transaction ngắn.

</details>

<details>
<summary><b>Câu 27:</b> <code>synchronized</code> có thay được các cách trên không?</summary>

Không, khi chạy nhiều máy chủ. Nó chỉ khóa trong một tiến trình Java.

</details>

<details>
<summary><b>Câu 28:</b> Backoff kèm jitter là gì?</summary>

Nghỉ một khoảng ngẫu nhiên trước khi thử lại, để mọi người không cùng lao vào một lúc.

</details>

<details>
<summary><b>Câu 29:</b> Lỗi <code>Lock wait timeout exceeded</code> nói lên điều gì?</summary>

Có transaction khác giữ khóa quá lâu. Cần tìm và rút ngắn nó.

</details>

<details>
<summary><b>Câu 30:</b> Xóa entity có <code>@Version</code> có được kiểm tra không?</summary>

Có, câu `DELETE` cũng kèm `AND version = ?`.

</details>

---

| [« Bài 6: Truy vấn động](./06-dynamic-queries.md) | [Về đầu trang](#bài-7-ai-sửa-sửa-lúc-nào-và-hai-người-cùng-sửa-auditing--locking) | [Bài 8: Transaction chuyên sâu »](./08-transactions-in-depth.md) |
| :--- | :---: | ---: |
