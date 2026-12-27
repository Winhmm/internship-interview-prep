# Bài 8: Transaction chuyên sâu (Propagation, Rollback & Isolation)

> **Spring Boot · Data · Bài 8/13**
>
> `@Transactional` trông đơn giản: dán lên là xong. Rồi một ngày phương thức này gọi phương thức kia, cái trong lỗi, cái ngoài bắt lỗi, và tất cả bị hủy kèm dòng chữ lạ `Transaction silently rolled back`. Bài này giải thích từng nút vặn của `@Transactional`, kèm ví dụ chạy thật để bạn không phải học thuộc.

**Sau bài này bạn sẽ nắm được:**

- [x] Chọn đúng `propagation`: `REQUIRED`, `REQUIRES_NEW`, và biết năm loại còn lại
- [x] Nói chính xác khi nào Spring rollback, khi nào không
- [x] Giải thích và tránh `UnexpectedRollbackException`
- [x] Làm việc **sau khi commit** bằng `@TransactionalEventListener`
- [x] Dùng `readOnly`, `timeout`, `isolation` có lý do

**Bản đồ bài học:**

```mermaid
mindmap
  root((Transactional))
    Propagation
      REQUIRED
      REQUIRES_NEW
      Năm loại khác
    Rollback
      RuntimeException
      Checked exception
      rollbackFor
      rollback only
    Sau commit
      Event
      Gửi mail
    Tham số khác
      readOnly
      timeout
      isolation
    Bẫy
      Gọi nội bộ
      Cạn pool
      Gọi mạng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Vẽ transaction thành một **cái hộp**. `REQUIRED` là bước vào hộp đang mở, `REQUIRES_NEW` là mở hộp thứ hai.
> 2. Khi dạy, cho lớp đoán "còn mấy dòng trong bảng?" trước khi chạy từng ví dụ ở mục 1 và 2.
> 3. Bật `logging.level.org.springframework.orm.jpa=DEBUG` một lần để thấy Spring mở, tạm dừng, và commit transaction lúc nào.

> [!NOTE]
> **Kiến thức cần có trước:** [`@Transactional` căn bản](../basics/13-orders-and-transactions.md#4-transaction-được-hết-hoặc-không-gì-cả), [Transaction trong SQL](../../database/sql/08-transactions.md), [Bài 11 phần Core: AOP](../core/11-aop-in-depth.md) (phần proxy).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cấu hình database như [bài 1](./01-entity-manager-and-persistence-context.md#11-chuẩn-bị).
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Database là **MySQL 8**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [REQUIRED: bỏ chung giỏ](#1-required-bỏ-chung-giỏ)
2. [REQUIRES_NEW: mang giỏ riêng](#2-requires_new-mang-giỏ-riêng)
3. [Khi nào rollback?](#3-khi-nào-rollback)
4. [Làm việc sau khi commit](#4-làm-việc-sau-khi-commit)
5. [Các tham số còn lại](#5-các-tham-số-còn-lại)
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

Nhóm bạn của An đi chợ chung một **giỏ**. Quy ước: tới quầy tính tiền, hoặc trả đủ mọi thứ trong giỏ, hoặc **trả lại hết**.

An rủ thêm Chi. Chi thấy đã có giỏ thì **bỏ chung vào**. Đến quầy, món của Chi bị hỏng, không bán được. Theo quy ước, **cả giỏ** phải trả lại, kể cả đồ của An. An năn nỉ: "Bỏ món của Chi ra thôi được không?". Không được. Giỏ đã bị dán nhãn "**hủy**", ai cũng thấy.

Lần sau, Chi mang theo **giỏ riêng**. Chi tính tiền xong trước, cầm hóa đơn. Sau đó giỏ của An có vấn đề, trả lại hết. Đồ của Chi vẫn là của Chi.

Rồi có người thứ ba, chuyên **ghi nhật ký** chuyến đi: "10 giờ, An tính tiền, thất bại". Người này phải dùng giỏ riêng. Nếu bỏ nhật ký vào giỏ của An, khi giỏ bị trả lại thì tờ nhật ký cũng mất, không ai biết chuyện gì đã xảy ra.

![Bỏ chung một giỏ so với mang giỏ riêng khi đi chợ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/08-story.png)

Đối chiếu sang Spring:

- Bỏ chung giỏ là **`REQUIRED`**. Giỏ riêng là **`REQUIRES_NEW`**.
- Nhãn "hủy" là trạng thái **rollback-only**.
- Năn nỉ mà vẫn không được là **`UnexpectedRollbackException`**.
- Tính tiền xong rồi mới gọi xe chở về là việc **sau khi commit**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Propagation** | Quy tắc khi một phương thức có transaction gọi một phương thức khác cũng có | Chung giỏ hay giỏ riêng |
| **Rollback-only** | Transaction đã bị đánh dấu phải hủy, không cứu được | Nhãn "hủy" trên giỏ |
| **Savepoint** | Điểm đánh dấu giữa transaction để quay lại một phần | Dấu gạch chia đôi giỏ |
| **Isolation** | Mức độ hai transaction nhìn thấy dữ liệu dở dang của nhau | Có thấy được giỏ người khác không |
| **After commit** | Thời điểm dữ liệu đã chắc chắn được ghi | Đã cầm hóa đơn |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Hiểu `REQUIRED`, `REQUIRES_NEW`, khi nào rollback |
| **Lần hai** | 4, 5 | Làm việc sau commit, dùng `readOnly` và `timeout` |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về năm loại propagation còn lại, isolation, cạn pool |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. `REQUIRED`: bỏ chung giỏ

Đây là mặc định. Có transaction rồi thì **tham gia**, chưa có thì mở mới. Đặt hàng và ghi nhật ký, nhật ký bị lỗi:

```java
// Note.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "notes")
public class Note {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String text;

    protected Note() { }
    public Note(String text) { this.text = text; }
    public String getText() { return text; }
}
```

```java
// NoteRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface NoteRepository extends JpaRepository<Note, Long> { }
```

```java
// AuditService.java
package com.example.demo;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class AuditService {
    private final NoteRepository notes;
    public AuditService(NoteRepository notes) { this.notes = notes; }

    @Transactional                                       // mặc định: REQUIRED
    public void write(String text, boolean fail) {
        notes.save(new Note("nhật ký: " + text));
        if (fail) throw new IllegalStateException("hỏng máy ghi");
    }
}
```

```java
// OrderService.java
package com.example.demo;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class OrderService {
    private final NoteRepository notes;
    private final AuditService audit;

    public OrderService(NoteRepository notes, AuditService audit) {
        this.notes = notes;
        this.audit = audit;
    }

    @Transactional
    public void place() {
        notes.save(new Note("đơn hàng"));
        try {
            audit.write("đặt hàng", true);
        } catch (IllegalStateException e) {
            System.out.println("  bắt được lỗi, cho qua: " + e.getMessage());
        }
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
        try {
            context.getBean(OrderService.class).place();
            System.out.println("đặt hàng xong");
        } catch (Exception e) {
            System.out.println(e.getClass().getSimpleName() + ": " + e.getMessage());
        }
        System.out.println("trong bảng: " + context.getBean(NoteRepository.class).findAll().stream().map(Note::getText).toList());
    }
}
```

**Kết quả:**

```text
  bắt được lỗi, cho qua: hỏng máy ghi
UnexpectedRollbackException: Transaction silently rolled back because it has been marked as rollback-only
trong bảng: []
```

Lỗi đã được **bắt**, vậy mà cả đơn hàng vẫn mất, kèm một ngoại lệ mới. Chuyện gì đã xảy ra?

```mermaid
sequenceDiagram
    participant P as OrderService.place
    participant X as Proxy của AuditService
    participant T as Transaction chung
    P->>T: mở, lưu đơn hàng
    P->>X: write()
    X->>X: thấy IllegalStateException đi ra
    X->>T: đánh dấu rollback-only
    X-->>P: ném tiếp lỗi
    P->>P: catch, chạy tiếp bình thường
    P->>T: xong rồi, commit đi
    T-->>P: không được, đã bị đánh dấu hủy
```

Ngoại lệ đi **xuyên qua proxy** của `AuditService`. Proxy không biết bên ngoài có bắt hay không, nó dán nhãn "hủy" ngay. Lúc `place` xin commit thì đã muộn.

---

## 2. `REQUIRES_NEW`: mang giỏ riêng

Chỉ đổi một chỗ:

```java
// AuditService.java
package com.example.demo;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

@Service
public class AuditService {
    private final NoteRepository notes;
    public AuditService(NoteRepository notes) { this.notes = notes; }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void write(String text, boolean fail) {
        notes.save(new Note("nhật ký: " + text));
        if (fail) throw new IllegalStateException("hỏng máy ghi");
    }
}
```

**Kết quả:**

```text
  bắt được lỗi, cho qua: hỏng máy ghi
đặt hàng xong
trong bảng: [đơn hàng]
```

Nhật ký hỏng thì chỉ nhật ký mất. Đơn hàng vẫn còn. Chiều ngược lại, đơn hàng hỏng mà nhật ký phải còn, cũng đúng:

```java
// OrderService.java
package com.example.demo;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class OrderService {
    private final NoteRepository notes;
    private final AuditService audit;

    public OrderService(NoteRepository notes, AuditService audit) {
        this.notes = notes;
        this.audit = audit;
    }

    @Transactional
    public void place() {
        notes.save(new Note("đơn hàng"));
        audit.write("có người đặt hàng", false);
        throw new IllegalArgumentException("hết hàng");
    }
}
```

**Kết quả:**

```text
IllegalArgumentException: hết hàng
trong bảng: [nhật ký: có người đặt hàng]
```

Đây là lý do nhật ký, thống kê số lần đăng nhập sai hay dùng `REQUIRES_NEW`: chúng phải được ghi lại **kể cả khi việc chính thất bại**.

> [!WARNING]
> `REQUIRES_NEW` cần **kết nối thứ hai** trong khi kết nối thứ nhất vẫn đang bị giữ. Pool có 10 kết nối, 10 request cùng lúc đều giữ một và xin thêm một: tất cả đứng đợi nhau mãi. Dùng ít thôi, và để pool rộng hơn số thread cùng lúc.

---

## 3. Khi nào rollback?

### 3.1. Quy tắc mặc định

| Ngoại lệ thoát ra khỏi phương thức | Rollback? |
| :--- | :--- |
| `RuntimeException` và class con | **Có** |
| `Error` | **Có** |
| Checked exception: `IOException`, `Exception`... | **Không**, vẫn commit |
| Bị bắt bên trong phương thức, không ra ngoài | **Không** |

```java
// Note.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "notes")
public class Note {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String text;
    protected Note() { }
    public Note(String text) { this.text = text; }
    public String getText() { return text; }
}
```

```java
// NoteService.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.interceptor.TransactionAspectSupport;

import java.io.IOException;
import java.util.List;

@Service
public class NoteService {
    private final EntityManager em;
    public NoteService(EntityManager em) { this.em = em; }

    @Transactional
    public void runtime() {
        em.persist(new Note("1. RuntimeException"));
        throw new IllegalStateException();
    }

    @Transactional
    public void checked() throws IOException {
        em.persist(new Note("2. IOException"));
        throw new IOException();
    }

    @Transactional(rollbackFor = Exception.class)
    public void checkedWithRule() throws IOException {
        em.persist(new Note("3. IOException có rollbackFor"));
        throw new IOException();
    }

    @Transactional
    public void caughtInside() {
        em.persist(new Note("4. bắt bên trong"));
        try {
            throw new IllegalStateException();
        } catch (IllegalStateException ignored) { }
    }

    @Transactional
    public void manual() {
        em.persist(new Note("5. tự đánh dấu hủy"));
        TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
    }

    @Transactional(readOnly = true)
    public List<String> all() {
        return em.createQuery("SELECT n.text FROM Note n ORDER BY n.id", String.class).getResultList();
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
    interface Step { void run() throws Exception; }

    public static void main(String[] args) {
        NoteService service = SpringApplication.run(DemoApplication.class, args).getBean(NoteService.class);
        for (Step step : List.<Step>of(service::runtime, service::checked, service::checkedWithRule,
                service::caughtInside, service::manual)) {
            try { step.run(); } catch (Exception ignored) { }
        }
        System.out.println("được lưu:");
        service.all().forEach(System.out::println);
    }
}
```

**Kết quả:**

```text
được lưu:
2. IOException
4. bắt bên trong
```

Dòng số 2 gây bất ngờ nhất: ném `IOException` mà dữ liệu **vẫn được lưu**. Quy tắc này có từ thời trước, khi checked exception được coi là "kết quả khác thường nhưng có dự tính".

### 3.2. Nên làm gì trong dự án?

- Ngoại lệ nghiệp vụ của bạn nên kế thừa `RuntimeException`. Khi đó quy tắc mặc định luôn đúng ý.
- Phải ném checked exception thì ghi `rollbackFor = Exception.class`.
- Muốn đổi cho cả dự án thì đặt `@EnableTransactionManagement(rollbackOn = RollbackOn.ALL_EXCEPTIONS)`.

---

## 4. Làm việc sau khi commit

### 4.1. Vấn đề

Đặt hàng xong thì gửi email. Gửi **trong** transaction có hai rủi ro: gửi rồi mà transaction bị hủy thì khách nhận email cho đơn không tồn tại. Và trong lúc chờ máy chủ mail, kết nối database bị giữ không.

### 4.2. `@TransactionalEventListener`

Trong transaction chỉ **báo tin**. Việc gửi email chạy khi đã chắc chắn commit:

```java
// OrderPlaced.java
package com.example.demo;

public record OrderPlaced(String customer) { }
```

```java
// OrderService.java
package com.example.demo;

import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class OrderService {
    private final ApplicationEventPublisher events;
    public OrderService(ApplicationEventPublisher events) { this.events = events; }

    @Transactional
    public void place(String customer, boolean outOfStock) {
        System.out.println("lưu đơn của " + customer);
        events.publishEvent(new OrderPlaced(customer));
        System.out.println("đã báo tin, transaction vẫn đang mở");
        if (outOfStock) throw new IllegalStateException("hết hàng");
    }
}
```

```java
// MailListener.java
package com.example.demo;

import org.springframework.context.event.EventListener;
import org.springframework.stereotype.Component;
import org.springframework.transaction.event.TransactionPhase;
import org.springframework.transaction.event.TransactionalEventListener;

@Component
public class MailListener {

    @EventListener
    public void immediately(OrderPlaced event) {
        System.out.println("  [@EventListener] chạy ngay");
    }

    @TransactionalEventListener                              // mặc định: AFTER_COMMIT
    public void afterCommit(OrderPlaced event) {
        System.out.println("  [AFTER_COMMIT] gửi email cho " + event.customer());
    }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_ROLLBACK)
    public void afterRollback(OrderPlaced event) {
        System.out.println("  [AFTER_ROLLBACK] báo nhân viên: đơn của " + event.customer() + " bị hủy");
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
        OrderService service = SpringApplication.run(DemoApplication.class, args).getBean(OrderService.class);
        service.place("An", false);
        System.out.println("---");
        try { service.place("Chi", true); } catch (IllegalStateException e) { System.out.println("lỗi: " + e.getMessage()); }
    }
}
```

**Kết quả:**

```text
lưu đơn của An
  [@EventListener] chạy ngay
đã báo tin, transaction vẫn đang mở
  [AFTER_COMMIT] gửi email cho An
---
lưu đơn của Chi
  [@EventListener] chạy ngay
đã báo tin, transaction vẫn đang mở
  [AFTER_ROLLBACK] báo nhân viên: đơn của Chi bị hủy
lỗi: hết hàng
```

Hai lưu ý quan trọng:

- Gọi `publishEvent` khi **không có** transaction thì `@TransactionalEventListener` **im lặng không chạy**.
- Phương thức `AFTER_COMMIT` muốn ghi database thì cần `@Transactional(propagation = REQUIRES_NEW)`, vì transaction cũ đã đóng.

Thêm `@Async` để khách không phải chờ gửi email. Còn nếu email **bắt buộc** phải tới, kể cả khi máy chủ sập ngay sau commit, thì cần hàng đợi hoặc mẫu outbox, xem [bài RabbitMQ](../advanced/01-rabbitmq.md).

---

## 5. Các tham số còn lại

### 5.1. `readOnly = true`

```java
// Note.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "notes")
public class Note {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String text;
    protected Note() { }
    public Note(String text) { this.text = text; }
    public String getText() { return text; }
    public void setText(String text) { this.text = text; }
}
```

```java
// NoteService.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class NoteService {
    private final EntityManager em;
    public NoteService(EntityManager em) { this.em = em; }

    @Transactional
    public void create() { em.persist(new Note("gốc")); }

    @Transactional(readOnly = true)
    public void changeByMistake() { em.find(Note.class, 1L).setText("sửa nhầm"); }

    @Transactional(readOnly = true)
    public String read() { return em.find(Note.class, 1L).getText(); }

    @Transactional(timeout = 1)
    public void slow() throws InterruptedException {
        Thread.sleep(1500);
        em.find(Note.class, 1L);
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
    public static void main(String[] args) throws Exception {
        NoteService service = SpringApplication.run(DemoApplication.class, args).getBean(NoteService.class);
        service.create();
        service.changeByMistake();
        System.out.println("sau khi sửa nhầm: " + service.read());
        try {
            service.slow();
        } catch (Exception e) {
            System.out.println("quá giờ: " + e.getClass().getSimpleName());
        }
    }
}
```

**Kết quả:**

```text
sau khi sửa nhầm: gốc
quá giờ: TransactionException
```

`readOnly = true` khiến Hibernate **không flush**, không giữ tấm ảnh để so sánh, và báo cho database biết đây là transaction chỉ đọc. Được ba lợi ích: nhanh hơn chút, ít bộ nhớ hơn, và chặn sửa nhầm.

Mẫu hay dùng: đặt `@Transactional(readOnly = true)` ở **đầu class** service, rồi ghi đè `@Transactional` trên từng phương thức có ghi.

### 5.2. `timeout`

Tính bằng giây. Hết giờ thì câu SQL kế tiếp bị từ chối và transaction hủy. Lưu ý: nó **không** cắt ngang đoạn code Java đang chạy, chỉ kiểm tra khi đụng tới database.

### 5.3. `isolation`

Mức độ hai transaction nhìn thấy nhau. Mặc định dùng mức của database: MySQL là `REPEATABLE_READ`, PostgreSQL là `READ_COMMITTED`. Hiếm khi cần đổi. Muốn chặn hai người cùng sửa một dòng thì dùng khóa ở [bài 7](./07-auditing-and-locking.md), rõ ràng hơn nhiều so với tăng isolation. Chi tiết từng mức: [bài ACID](../../database/sql/09-acid.md).

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Đủ bảy loại propagation

![Bảng bảy loại propagation: khi đã có transaction và khi chưa có](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/08-propagation.png)

| Loại | Đã có transaction | Chưa có |
| :--- | :--- | :--- |
| `REQUIRED` (mặc định) | Tham gia | Mở mới |
| `REQUIRES_NEW` | Tạm dừng cái cũ, mở cái mới | Mở mới |
| `NESTED` | Đặt savepoint, hỏng thì quay về đó | Mở mới |
| `SUPPORTS` | Tham gia | Chạy không transaction |
| `NOT_SUPPORTED` | Tạm dừng, chạy không transaction | Chạy không transaction |
| `MANDATORY` | Tham gia | **Ném lỗi** |
| `NEVER` | **Ném lỗi** | Chạy không transaction |

Thực tế gần như chỉ dùng hai loại đầu. `MANDATORY` có ích cho phương thức "không được gọi lẻ": quên mở transaction ở ngoài là biết ngay. `NESTED` không dùng được với JPA, chỉ dùng với JDBC thuần.

### 6.2. Gọi nội bộ thì mất hiệu lực

`this.write()` không đi qua proxy, nên `REQUIRES_NEW` trên `write` **bị bỏ qua hoàn toàn**. Tách sang bean khác, hoặc dùng `TransactionTemplate` ngay tại chỗ.

### 6.3. `TransactionTemplate`

Khi chỉ một **đoạn** của phương thức cần transaction, ví dụ phải gọi mạng ở giữa:

```java
public OrderView checkout(Cart cart) {
    Order order = tx.execute(s -> orders.save(Order.pending(cart)));       // transaction 1, ngắn
    PaymentResult result = paymentClient.charge(order.total());            // gọi mạng, KHÔNG giữ kết nối
    return tx.execute(s -> orders.markPaid(order.id(), result));           // transaction 2, ngắn
}
```

### 6.4. Đặt `@Transactional` ở đâu?

Ở **service**. Đặt ở controller thì transaction kéo dài cả lúc chuyển dữ liệu ra JSON. Repository của Spring Data đã có sẵn, nhưng mỗi lời gọi là một transaction riêng, không gom được nhiều bước.

### 6.5. `@Transactional` trong test

Test có `@Transactional` sẽ **tự rollback** khi xong, database sạch cho test sau. Cẩn thận: vì không bao giờ commit nên `AFTER_COMMIT` không chạy, và có thể bỏ sót lỗi chỉ hiện khi flush.

### 6.6. Transaction có theo sang thread khác không?

**Không.** Nó gắn với thread hiện tại. Phương thức `@Async` hay code trong `CompletableFuture` chạy ở thread khác, phải tự mở transaction của mình.

---

## 7. Đoán kết quả

### 7.1. Còn mấy dòng?

```java
@Transactional
public void importAll(List<String> names) {
    for (String name : names) {
        try {
            saver.save(name);        // bean khác, @Transactional(REQUIRES_NEW), tên rỗng thì ném lỗi
        } catch (RuntimeException e) { }
    }
}
```

Gọi với `["An", "", "Chi"]`.

<details>
<summary><b>Xem đáp án</b></summary>

**Hai** dòng: An và Chi. Mỗi lần `save` là một transaction riêng, lỗi ở dòng rỗng chỉ hủy chính nó. Nếu `saver.save` dùng `REQUIRED` thì **không** còn dòng nào, kèm `UnexpectedRollbackException`.

</details>

### 7.2. Có gửi email không?

```java
public void register(String email) {          // quên @Transactional
    users.save(new User(email));
    events.publishEvent(new Registered(email));
}

@TransactionalEventListener
public void welcome(Registered event) { mail.send(event.email()); }
```

<details>
<summary><b>Xem đáp án</b></summary>

**Không**, và không có lỗi nào. `users.save` tự mở rồi đóng transaction của riêng nó. Tới lúc `publishEvent` thì không còn transaction nào để chờ commit, nên listener bị bỏ qua. Thêm `@Transactional` cho `register` là chạy.

</details>

---

## 8. Ví dụ tổng hợp

Đặt khóa học gồm đủ các phần: việc chính trong một transaction, nhật ký luôn được ghi, email chỉ gửi khi thành công.

```java
// Course.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "courses")
public class Course {
    @Id private Long id;
    private int seats;
    protected Course() { }
    public Course(Long id, int seats) { this.id = id; this.seats = seats; }
    public void takeSeat() {
        if (seats == 0) throw new SoldOutException(id);
        seats--;
    }
}
```

```java
// SoldOutException.java
package com.example.demo;

public class SoldOutException extends RuntimeException {
    public SoldOutException(Long courseId) { super("Khóa " + courseId + " đã hết chỗ"); }
}
```

```java
// Attempt.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "attempts")
public class Attempt {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String student;
    private Long courseId;
    protected Attempt() { }
    public Attempt(String student, Long courseId) { this.student = student; this.courseId = courseId; }
}
```

```java
// AttemptLog.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

@Service
public class AttemptLog {
    private final EntityManager em;
    public AttemptLog(EntityManager em) { this.em = em; }

    @Transactional(propagation = Propagation.REQUIRES_NEW)      // còn lại kể cả khi đăng ký thất bại
    public void record(String student, Long courseId) { em.persist(new Attempt(student, courseId)); }
}
```

```java
// RegistrationService.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import jakarta.persistence.LockModeType;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class RegistrationService {

    public record Registered(String student, Long courseId) { }

    private final EntityManager em;
    private final AttemptLog attempts;
    private final ApplicationEventPublisher events;

    public RegistrationService(EntityManager em, AttemptLog attempts, ApplicationEventPublisher events) {
        this.em = em;
        this.attempts = attempts;
        this.events = events;
    }

    @Transactional
    public void register(String student, Long courseId) {
        attempts.record(student, courseId);
        em.find(Course.class, courseId, LockModeType.PESSIMISTIC_WRITE).takeSeat();
        events.publishEvent(new Registered(student, courseId));
    }
}
```

```java
// WelcomeMail.java
package com.example.demo;

import org.springframework.stereotype.Component;
import org.springframework.transaction.event.TransactionalEventListener;

@Component
public class WelcomeMail {
    @TransactionalEventListener
    public void send(RegistrationService.Registered event) {
        System.out.println("Gửi email: chào " + event.student() + " tới khóa " + event.courseId());
    }
}
```

```java
// RegistrationController.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class RegistrationController {
    private final RegistrationService service;
    public RegistrationController(RegistrationService service) { this.service = service; }

    @PostMapping("/courses/{id}/registrations")
    public String register(@PathVariable Long id, @RequestParam String student) {
        service.register(student, id);
        return "Đăng ký thành công";
    }

    @ExceptionHandler(SoldOutException.class)
    @ResponseStatus(HttpStatus.CONFLICT)
    public String soldOut(SoldOutException e) { return e.getMessage(); }
}
```

(Khóa số 1 còn đúng một chỗ.)

```console
$ curl -X POST "localhost:8080/courses/1/registrations?student=An"
Đăng ký thành công
$ curl -X POST "localhost:8080/courses/1/registrations?student=Chi"
Khóa 1 đã hết chỗ
```

```sql
SELECT id, course_id, student FROM attempts
```

```text
+----+-----------+---------+
| id | course_id | student |
+----+-----------+---------+
|  1 |         1 | An      |
|  2 |         1 | Chi     |
+----+-----------+---------+
```

```sql
SELECT id, seats FROM courses
```

```text
+----+-------+
| id | seats |
+----+-------+
|  1 |     0 |
+----+-------+
```

**Cửa sổ chạy ứng dụng in ra:**

```text
Gửi email: chào An tới khóa 1
```

Chi bị từ chối: chỗ không bị trừ âm, **không** có email, nhưng lần thử của Chi **vẫn được ghi lại** để sau này biết khóa học nào đang thiếu chỗ.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `UnexpectedRollbackException: Transaction silently rolled back` | Bắt lỗi của phương thức `REQUIRED` bên trong | `REQUIRES_NEW` cho phần được phép hỏng, hoặc đừng bắt |
| Ném lỗi mà dữ liệu vẫn được lưu | Checked exception | `RuntimeException` hoặc `rollbackFor` |
| `REQUIRES_NEW` không có tác dụng | Gọi nội bộ trong cùng class | Tách bean |
| Đông khách thì ứng dụng treo, báo hết kết nối | `REQUIRES_NEW` lồng nhau, hoặc gọi mạng trong transaction | Bớt lồng, đưa lời gọi mạng ra ngoài |
| Listener sau commit không chạy | `publishEvent` ngoài transaction | Thêm `@Transactional` cho nơi báo tin |
| Listener sau commit ghi database mà không thấy dữ liệu | Transaction cũ đã đóng | `REQUIRES_NEW` trên listener |
| Khách nhận email cho đơn hàng không tồn tại | Gửi email trong transaction | Chuyển sang `AFTER_COMMIT` |

---

## 10. Tóm tắt nhanh

- `REQUIRED`: chung giỏ. Bên trong ném lỗi là **cả giỏ** bị đánh dấu hủy, bắt lỗi cũng không cứu được.
- `REQUIRES_NEW`: giỏ riêng, tốn thêm một kết nối. Dùng cho nhật ký.
- Mặc định chỉ rollback với `RuntimeException` và `Error`. **Checked exception thì vẫn commit.**
- Gửi email, gọi API: làm **sau commit** bằng `@TransactionalEventListener`.
- Phương thức chỉ đọc: `readOnly = true`.
- Transaction càng ngắn càng tốt, không gọi mạng bên trong.
- Chỉ có tác dụng khi đi qua proxy, và chỉ trong một thread.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Commit hay rollback?

1. Phương thức `@Transactional` ném `NullPointerException`
2. Ném `FileNotFoundException`
3. Ném `FileNotFoundException`, có `rollbackFor = IOException.class`
4. Gọi `repository.save()`, bắt `DataIntegrityViolationException` rồi trả về `false`

<details>
<summary><b>Xem đáp án</b></summary>

1. Rollback. 2. **Commit**. 3. Rollback, vì `FileNotFoundException` là con của `IOException`. 4. Rollback và ném `UnexpectedRollbackException`: `save` có `@Transactional` sẵn, đã đánh dấu hủy transaction chung trước khi bạn kịp bắt.

</details>

### 11.2. Vừa: Nhập danh sách, dòng nào hỏng bỏ dòng đó

Viết `importAll(List<String>)`: mỗi tên lưu trong transaction riêng, tên trùng thì bỏ qua, cuối cùng trả về số dòng thành công. Dùng `TransactionTemplate` để không phải tách bean. Nhập `An, Chi, An, Lan`:

```text
bỏ qua: An
thành công: 3
```

<details>
<summary><b>Gợi ý</b></summary>

Cột `name` có `unique`. Bắt lỗi **bên ngoài** `tx.execute`, khi transaction đó đã đóng hẳn.

</details>

<details>
<summary><b>Lời giải</b></summary>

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
    @Column(unique = true)
    private String name;
    protected Student() { }
    public Student(String name) { this.name = name; }
}
```

```java
// StudentRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> { }
```

```java
// StudentImporter.java
package com.example.demo;

import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

import java.util.List;

@Service
public class StudentImporter {
    private final StudentRepository students;
    private final TransactionTemplate tx;

    public StudentImporter(StudentRepository students, PlatformTransactionManager manager) {
        this.students = students;
        this.tx = new TransactionTemplate(manager);
    }

    public int importAll(List<String> names) {
        int success = 0;
        for (String name : names) {
            try {
                tx.executeWithoutResult(status -> students.save(new Student(name)));
                success++;
            } catch (DataIntegrityViolationException e) {
                System.out.println("bỏ qua: " + name);
            }
        }
        return success;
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
        StudentImporter importer = SpringApplication.run(DemoApplication.class, args).getBean(StudentImporter.class);
        System.out.println("thành công: " + importer.importAll(List.of("An", "Chi", "An", "Lan")));
    }
}
```

`importAll` **không** có `@Transactional`. Nếu có, mọi lần `execute` sẽ tham gia vào transaction chung và dòng trùng sẽ kéo đổ tất cả.

</details>

### 11.3. Khó: Đổi điểm lấy quà

Luồng: trừ điểm trong database, gọi API kho quà (mất 2 giây, có thể lỗi), nếu lỗi thì hoàn điểm. Viết khung code sao cho **không** giữ kết nối trong lúc gọi API. Nếu máy chủ sập đúng lúc đang gọi API thì sao?

<details>
<summary><b>Gợi ý</b></summary>

Hai transaction ngắn, lời gọi mạng nằm giữa. Cần một trạng thái `PENDING` để sau này biết việc gì còn dở.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public void redeem(Long memberId, Long giftId) {
    Long id = tx.execute(s -> {
        members.takePoints(memberId, gifts.priceOf(giftId));          // UPDATE ... WHERE points >= ?
        return redemptions.save(new Redemption(memberId, giftId, PENDING)).getId();
    });

    boolean ok;
    try {
        giftApi.send(id, giftId);                                     // gửi kèm id để kho quà nhận ra yêu cầu lặp
        ok = true;
    } catch (RestClientException e) {
        ok = false;
    }

    boolean success = ok;
    tx.executeWithoutResult(s -> {
        Redemption redemption = redemptions.findById(id).orElseThrow();
        if (success) redemption.complete();
        else {
            redemption.fail();
            members.givePoints(memberId, gifts.priceOf(giftId));
        }
    });
}
```

Máy chủ sập giữa chừng: dòng `PENDING` nằm lại trong database. Một tác vụ hẹn giờ quét các dòng `PENDING` quá 5 phút, hỏi lại kho quà theo `id`, rồi hoàn tất hoặc hoàn điểm. Hết giờ khi gọi API **không có nghĩa** là quà chưa gửi, nên phải hỏi lại chứ đừng vội hoàn điểm.

</details>

---

## 12. Câu hỏi ôn tập

### Propagation

<details>
<summary><b>Câu 1:</b> Propagation mặc định của <code>@Transactional</code> là gì?</summary>

`REQUIRED`: có transaction rồi thì tham gia, chưa có thì mở mới.

</details>

<details>
<summary><b>Câu 2:</b> <code>REQUIRES_NEW</code> làm gì?</summary>

Tạm dừng transaction hiện tại, mở một transaction hoàn toàn riêng.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao nhật ký thường dùng <code>REQUIRES_NEW</code>?</summary>

Để nhật ký vẫn được lưu kể cả khi việc chính bị rollback.

</details>

<details>
<summary><b>Câu 4:</b> Rủi ro của <code>REQUIRES_NEW</code> với connection pool?</summary>

Mỗi request giữ hai kết nối cùng lúc. Đông khách thì mọi người giữ một và chờ một, pool cạn.

</details>

<details>
<summary><b>Câu 5:</b> <code>MANDATORY</code> để làm gì?</summary>

Bắt buộc nơi gọi phải có transaction sẵn, không thì ném lỗi.

</details>

<details>
<summary><b>Câu 6:</b> <code>NESTED</code> khác <code>REQUIRES_NEW</code> thế nào?</summary>

`NESTED` dùng savepoint trong cùng transaction, ngoài hỏng thì trong cũng mất. `REQUIRES_NEW` hoàn toàn độc lập.

</details>

<details>
<summary><b>Câu 7:</b> <code>SUPPORTS</code> nghĩa là gì?</summary>

Có transaction thì tham gia, không có thì chạy bình thường không transaction.

</details>

### Rollback

<details>
<summary><b>Câu 8:</b> Mặc định Spring rollback với loại ngoại lệ nào?</summary>

`RuntimeException` và `Error`.

</details>

<details>
<summary><b>Câu 9:</b> Ném <code>IOException</code> ra khỏi phương thức <code>@Transactional</code> thì sao?</summary>

Transaction vẫn commit, vì đó là checked exception.

</details>

<details>
<summary><b>Câu 10:</b> Sửa điều đó bằng cách nào?</summary>

`rollbackFor = Exception.class`, hoặc cho ngoại lệ nghiệp vụ kế thừa `RuntimeException`.

</details>

<details>
<summary><b>Câu 11:</b> <code>UnexpectedRollbackException</code> xảy ra khi nào?</summary>

Khi phương thức `REQUIRED` bên trong ném lỗi, bên ngoài bắt lại rồi cố commit một transaction đã bị đánh dấu hủy.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao bắt ngoại lệ ở ngoài không cứu được transaction?</summary>

Proxy của phương thức trong đã đánh dấu rollback-only ngay khi ngoại lệ đi qua nó.

</details>

<details>
<summary><b>Câu 13:</b> Ngoại lệ được bắt ngay trong chính phương thức thì có rollback không?</summary>

Không, vì nó không đi ra ngoài proxy.

</details>

<details>
<summary><b>Câu 14:</b> Muốn hủy transaction mà không ném ngoại lệ thì làm gì?</summary>

Gọi `setRollbackOnly()` trên trạng thái transaction hiện tại.

</details>

### Sau commit

<details>
<summary><b>Câu 15:</b> Vì sao không nên gửi email bên trong transaction?</summary>

Transaction có thể bị hủy sau khi đã gửi, và kết nối database bị giữ trong lúc chờ.

</details>

<details>
<summary><b>Câu 16:</b> <code>@TransactionalEventListener</code> chạy lúc nào?</summary>

Mặc định sau khi commit thành công.

</details>

<details>
<summary><b>Câu 17:</b> Nó khác <code>@EventListener</code> thế nào?</summary>

`@EventListener` chạy ngay khi báo tin, bên trong transaction.

</details>

<details>
<summary><b>Câu 18:</b> Báo tin khi không có transaction thì <code>@TransactionalEventListener</code> ra sao?</summary>

Không chạy, và không có thông báo.

</details>

<details>
<summary><b>Câu 19:</b> Listener sau commit muốn ghi database cần gì?</summary>

`@Transactional(propagation = REQUIRES_NEW)`.

</details>

<details>
<summary><b>Câu 20:</b> Email bắt buộc phải tới dù máy chủ sập ngay sau commit thì dùng gì?</summary>

Hàng đợi tin nhắn hoặc mẫu outbox, vì event trong bộ nhớ sẽ mất khi sập.

</details>

### Tham số

<details>
<summary><b>Câu 21:</b> <code>readOnly = true</code> có lợi ích gì?</summary>

Hibernate không flush, bớt công theo dõi, và chặn việc sửa nhầm.

</details>

<details>
<summary><b>Câu 22:</b> <code>timeout = 5</code> nghĩa là gì?</summary>

Quá 5 giây thì câu SQL kế tiếp bị từ chối và transaction hủy. Nó không cắt ngang code Java.

</details>

<details>
<summary><b>Câu 23:</b> Mức isolation mặc định của MySQL là gì?</summary>

`REPEATABLE_READ`.

</details>

<details>
<summary><b>Câu 24:</b> Có nên tăng isolation để chống hai người cùng sửa một dòng không?</summary>

Nên dùng `@Version` hoặc `PESSIMISTIC_WRITE`, rõ ràng và ít ảnh hưởng hơn.

</details>

### Bẫy

<details>
<summary><b>Câu 25:</b> Vì sao gọi <code>this.write()</code> thì <code>REQUIRES_NEW</code> không có tác dụng?</summary>

Lời gọi nội bộ không đi qua proxy, nhãn bị bỏ qua.

</details>

<details>
<summary><b>Câu 26:</b> <code>@Transactional</code> nên đặt ở lớp nào?</summary>

Service, nơi gom đủ các bước của một nghiệp vụ.

</details>

<details>
<summary><b>Câu 27:</b> <code>TransactionTemplate</code> dùng khi nào?</summary>

Khi chỉ một đoạn của phương thức cần transaction, ví dụ có lời gọi mạng ở giữa.

</details>

<details>
<summary><b>Câu 28:</b> Transaction có đi theo sang phương thức <code>@Async</code> không?</summary>

Không, vì nó gắn với thread. Phương thức đó phải tự mở transaction.

</details>

<details>
<summary><b>Câu 29:</b> Test có <code>@Transactional</code> thì dữ liệu ra sao sau khi chạy?</summary>

Tự rollback, nên database sạch cho test sau.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao transaction nên ngắn?</summary>

Nó giữ một kết nối và các khóa. Càng lâu càng nhiều người phải chờ.

</details>

---

| [« Bài 7: Auditing và khóa dòng](./07-auditing-and-locking.md) | [Về đầu trang](#bài-8-transaction-chuyên-sâu-propagation-rollback--isolation) | [Bài 9: JdbcClient »](./09-jdbc-client.md) |
| :--- | :---: | ---: |
