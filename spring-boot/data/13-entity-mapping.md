# Bài 13: Ánh xạ entity cho đúng (Entity Mapping)

> **Spring Boot · Data · Bài 13/13**
>
> Java có enum, có kế thừa, có danh sách, có object lồng nhau. MySQL chỉ có bảng, cột và dòng. Ánh xạ sai một chỗ thì chưa thấy lỗi ngay đâu: vài tháng sau, thêm **một** trạng thái mới, và mọi đơn hàng cũ bỗng đổi nghĩa.

**Sau bài này bạn sẽ nắm được:**

- [x] Lưu enum mà không bao giờ bị lệch nghĩa
- [x] Tự viết bộ chuyển đổi giữa kiểu Java và cột
- [x] Chọn cách lưu kế thừa: một bảng, hay nhiều bảng
- [x] Lưu dữ liệu linh hoạt vào cột JSON, và xóa mềm
- [x] Ghi vài nghìn dòng mà không mất nửa phút

**Bản đồ bài học:**

```mermaid
mindmap
  root((Ánh xạ))
    Một cột
      Enum
      Converter
      JSON
    Kế thừa
      Chung một bảng
      Mỗi lớp một bảng
      MappedSuperclass
    Vòng đời dòng
      Xóa mềm
      Ghi hàng loạt
    Cẩn thận
      ORDINAL
      IDENTITY chặn batch
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Ví dụ nào cũng mở MySQL ra `SELECT *`. Nhìn **dữ liệu thật trong bảng**, đừng chỉ nhìn code.
> 2. Khi dạy mục 1, cho lớp đoán trước đơn hàng sẽ thành trạng thái gì. Khoảnh khắc "ủa?" đáng giá hơn mười phút giảng.
> 3. Mục 3 học bằng một câu hỏi: "bảng này có nhiều ô trống không, và có phải `join` không?"

> [!NOTE]
> **Kiến thức cần có trước:** [Persistence Context](./01-entity-manager-and-persistence-context.md), [Enum trong Java](../../java-core/oop/11-enum.md), [Kế thừa](../../java-core/oop/03-inheritance.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-data-jpa` và driver MySQL.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Các ví dụ chạy với Hibernate 7.4 và MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Enum: ghi số hay ghi chữ?](#1-enum-ghi-số-hay-ghi-chữ)
2. [Converter: tự định cách đổi](#2-converter-tự-định-cách-đổi)
3. [Kế thừa: một bảng hay nhiều bảng?](#3-kế-thừa-một-bảng-hay-nhiều-bảng)
4. [Cột JSON](#4-cột-json)
5. [Xóa mềm](#5-xóa-mềm)
6. [Ghi vài nghìn dòng](#6-ghi-vài-nghìn-dòng)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm may của bà Tư ghi trạng thái áo bằng **số** cho nhanh: 0 là "mới nhận", 1 là "đã may xong", 2 là "đã giao". Bảng giải nghĩa dán trên tường. Cuốn sổ đã có mấy trăm dòng.

Một hôm, con gái bà thấy thiếu bước cắt vải. Cô viết lại tờ giấy trên tường cho gọn: 0 mới nhận, **1 đã cắt**, 2 đã may xong, 3 đã giao. Không ai sửa cuốn sổ.

Sáng hôm sau, chú Bảy tới lấy áo. Sổ ghi số 1. Nhìn lên tường: "đã cắt". Bà Tư bảo chú về đợi, trong khi áo của chú **đã may xong từ tuần trước**. Còn mấy chục áo đã giao thì nay thành "đã may xong", bà đi tìm cả buổi không thấy đâu.

Sổ không sai một nét. Tờ giấy cũng không sai. Chỉ là **nghĩa của con số đã đổi**.

Từ đó bà Tư ghi thẳng bằng chữ: "đã may xong". Dài hơn chút, nhưng mười năm sau đọc vẫn đúng.

![Sổ ghi số 1, còn tờ giấy trên tường đã đổi nghĩa của số 1](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/13-story.png)

Đối chiếu sang phần mềm:

- Ghi bằng số là `EnumType.ORDINAL`, và đó lại là **mặc định** của JPA.
- Ghi bằng chữ là `EnumType.STRING`.
- Tờ giấy trên tường là file enum trong code. Sửa nó thì dễ, còn sổ (database) thì không tự sửa theo.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Ordinal** | Số thứ tự của một giá trị trong enum, đếm từ 0 | Số trên tờ giấy dán tường |
| **Converter** | Đoạn code đổi qua lại giữa kiểu Java và giá trị trong cột | Người phiên dịch |
| **Discriminator** | Cột ghi "dòng này thuộc loại nào" | Nhãn dán trên hồ sơ |
| **Soft delete (xóa mềm)** | Đánh dấu là đã xóa, dòng vẫn còn | Gạch ngang tên trong sổ thay vì xé trang |
| **Batch** | Gom nhiều câu lệnh gửi một lượt | Chở một xe thay vì xách từng món |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 3, 6 | Lưu enum đúng cách, chọn kiểu kế thừa, ghi hàng loạt |
| **Lần hai** | 2, 4, 5 | Viết converter, dùng cột JSON, xóa mềm |
| **Khi ôn phỏng vấn** | 7 | Trả lời các câu hỏi hay gặp về ánh xạ |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Enum: ghi số hay ghi chữ?

### 1.1. Mặc định là ghi số

```java
// OrderStatus.java
package com.example.demo;

public enum OrderStatus { PLACED, PAID, SHIPPED }
```

```java
// PurchaseOrder.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class PurchaseOrder {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String customer;
    private OrderStatus status;                 // không ghi gì thêm

    protected PurchaseOrder() { }
    public PurchaseOrder(String customer, OrderStatus status) { this.customer = customer; this.status = status; }

    @Override
    public String toString() { return customer + ": " + status; }
}
```

```java
// OrderRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository extends JpaRepository<PurchaseOrder, Long> { }
```

```java
// Lab.java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class Lab implements CommandLineRunner {

    private final OrderRepository orders;
    public Lab(OrderRepository orders) { this.orders = orders; }

    @Override
    public void run(String... args) {
        if (orders.count() == 0) {
            orders.saveAll(List.of(new PurchaseOrder("An", OrderStatus.PLACED), new PurchaseOrder("Binh", OrderStatus.PAID),
                    new PurchaseOrder("Chi", OrderStatus.SHIPPED)));
        }
        orders.findAll().forEach(System.out::println);
    }
}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
An: PLACED
Binh: PAID
Chi: SHIPPED
```

```sql
SELECT * FROM purchase_order
```

```text
+--------+----+----------+
| status | id | customer |
+--------+----+----------+
|      0 |  1 | An       |
|      1 |  2 | Binh     |
|      2 |  3 | Chi      |
+--------+----+----------+
```

Trong bảng là số 0, 1, 2. Bây giờ thêm trạng thái **đã xác nhận** vào giữa cho đúng thứ tự công việc:

```java
// OrderStatus.java
package com.example.demo;

public enum OrderStatus { PLACED, CONFIRMED, PAID, SHIPPED }
```

Chạy lại với **dữ liệu cũ**:

**Kết quả:**

```text
An: PLACED
Binh: CONFIRMED
Chi: PAID
```

Bình **đã trả tiền** thành "đã xác nhận". Chi **đã nhận hàng** thành "đã trả tiền". Không một lỗi nào được báo. Sắp xếp lại enum theo bảng chữ cái, xóa một giá trị ở giữa, đều gây ra chuyện này. (Đơn **mới** thì hỏng kiểu khác: bảng do Hibernate tạo có điều kiện `status between 0 and 2`, nên lưu `SHIPPED`, nay là số 3, bị MySQL từ chối.)

### 1.2. Ghi bằng chữ

```java
// PurchaseOrder.java
package com.example.demo;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import org.hibernate.annotations.JdbcTypeCode;
import org.hibernate.type.SqlTypes;

@Entity
public class PurchaseOrder {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String customer;

    @Enumerated(EnumType.STRING)
    @JdbcTypeCode(SqlTypes.VARCHAR)
    @Column(length = 20, nullable = false)
    private OrderStatus status;

    protected PurchaseOrder() { }
    public PurchaseOrder(String customer, OrderStatus status) { this.customer = customer; this.status = status; }

    @Override
    public String toString() { return customer + ": " + status; }
}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
An: PLACED
Binh: PAID
Chi: SHIPPED
```

```sql
SELECT * FROM purchase_order
```

```text
+----+---------+----------+
| id | status  | customer |
+----+---------+----------+
|  1 | PLACED  | An       |
|  2 | PAID    | Binh     |
|  3 | SHIPPED | Chi      |
+----+---------+----------+
```

> [!WARNING]
> **Vì sao cần thêm `@JdbcTypeCode(SqlTypes.VARCHAR)`?** Không có nó, Hibernate tạo cột kiểu `enum('CONFIRMED','PAID',...)` của MySQL. Thêm giá trị mới vào Java thì cột cũ **không nhận**, báo `Data truncated for column 'status'`. Để `varchar` thì thêm bao nhiêu trạng thái cũng được.

**Đổi tên** một giá trị enum vẫn làm hỏng dữ liệu cũ, vì chữ trong bảng không đổi theo. Muốn đổi thì viết thêm một câu `UPDATE` trong [Flyway](./10-flyway-migrations.md).

---

## 2. Converter: tự định cách đổi

Số điện thoại khách gõ đủ kiểu: `0901 234 567`, `+84901234567`, `090-123-4567`. Ta muốn trong Java là một kiểu `Phone` luôn hợp lệ, trong bảng luôn là một dạng:

```java
// Phone.java
package com.example.demo;

public record Phone(String value) {

    public static Phone of(String text) {
        String digits = text.replaceAll("[^0-9]", "").replaceFirst("^84", "0");
        if (!digits.matches("0\\d{9}")) {
            throw new IllegalArgumentException("Số điện thoại không hợp lệ: " + text);
        }
        return new Phone(digits);
    }
}
```

```java
// PhoneConverter.java
package com.example.demo;

import jakarta.persistence.AttributeConverter;
import jakarta.persistence.Converter;

@Converter(autoApply = true)                                        // áp dụng cho mọi thuộc tính kiểu Phone
public class PhoneConverter implements AttributeConverter<Phone, String> {

    @Override
    public String convertToDatabaseColumn(Phone phone) { return phone == null ? null : phone.value(); }

    @Override
    public Phone convertToEntityAttribute(String column) { return column == null ? null : new Phone(column); }
}
```

```java
// Customer.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Customer {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private Phone phone;

    protected Customer() { }
    public Customer(String name, Phone phone) { this.name = name; this.phone = phone; }
    public String getName() { return name; }
}
```

```java
// CustomerRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface CustomerRepository extends JpaRepository<Customer, Long> {
    Optional<Customer> findByPhone(Phone phone);
}
```

```java
// Lab.java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

@Component
public class Lab implements CommandLineRunner {

    private final CustomerRepository customers;
    public Lab(CustomerRepository customers) { this.customers = customers; }

    @Override
    public void run(String... args) {
        customers.save(new Customer("An", Phone.of("+84 901 234 567")));
        System.out.println(customers.findByPhone(Phone.of("0901-234-567")).map(Customer::getName).orElse("không thấy"));
    }
}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
An
```

```sql
SELECT * FROM customer
```

```text
+----+------+------------+
| id | name | phone      |
+----+------+------------+
|  1 | An   | 0901234567 |
+----+------+------------+
```

Gõ kiểu nào cũng tìm ra. Đổi một chỗ, cả ứng dụng theo. Converter còn hợp với: mã hóa một cột, tiền kèm đơn vị, danh sách ngắn nối bằng dấu phẩy.

---

## 3. Kế thừa: một bảng hay nhiều bảng?

Trung tâm nhận tiền mặt và thẻ. Hai loại có phần chung (số tiền), có phần riêng.

### 3.1. Chung một bảng

```java
// Payment.java
package com.example.demo;

import jakarta.persistence.DiscriminatorColumn;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Inheritance;
import jakarta.persistence.InheritanceType;

@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)               // cũng là mặc định
@DiscriminatorColumn(name = "type", length = 10)
public abstract class Payment {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private int amount;

    protected Payment() { }
    protected Payment(int amount) { this.amount = amount; }
    public int getAmount() { return amount; }
}
```

```java
// CashPayment.java
package com.example.demo;

import jakarta.persistence.DiscriminatorValue;
import jakarta.persistence.Entity;

@Entity
@DiscriminatorValue("CASH")
public class CashPayment extends Payment {

    private String cashier;

    protected CashPayment() { }
    public CashPayment(int amount, String cashier) { super(amount); this.cashier = cashier; }
}
```

```java
// CardPayment.java
package com.example.demo;

import jakarta.persistence.DiscriminatorValue;
import jakarta.persistence.Entity;

@Entity
@DiscriminatorValue("CARD")
public class CardPayment extends Payment {

    private String lastFour;

    protected CardPayment() { }
    public CardPayment(int amount, String lastFour) { super(amount); this.lastFour = lastFour; }
}
```

```java
// PaymentRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface PaymentRepository extends JpaRepository<Payment, Long> { }
```

```java
// Lab.java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class Lab implements CommandLineRunner {

    private final PaymentRepository payments;
    public Lab(PaymentRepository payments) { this.payments = payments; }

    @Override
    public void run(String... args) {
        payments.saveAll(List.of(new CashPayment(800, "Thu"), new CardPayment(2500, "4417")));
        System.out.println("--- lấy tất cả");
        payments.findAll().forEach(p -> System.out.println(p.getClass().getSimpleName() + " " + p.getAmount()));
    }
}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
--- lấy tất cả
Hibernate: select p1_0.id,p1_0.type,p1_0.amount,p1_0.last_four,p1_0.cashier from payment p1_0
CashPayment 800
CardPayment 2500
```

```sql
SELECT * FROM payment
```

```text
+--------+----+------+---------+-----------+
| amount | id | type | cashier | last_four |
+--------+----+------+---------+-----------+
|    800 |  1 | CASH | Thu     |      NULL |
|   2500 |  2 | CARD | NULL    |      4417 |
+--------+----+------+---------+-----------+
```

Một câu `SELECT`, không `join`. Cột `type` cho biết dòng nào là loại nào, Hibernate tạo đúng class con. Cái giá: cột riêng của loại này thì **trống** ở loại kia, nên không đặt được `NOT NULL` cho chúng ở database.

### 3.2. Mỗi lớp một bảng

```java
// Payment.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Inheritance;
import jakarta.persistence.InheritanceType;

@Entity
@Inheritance(strategy = InheritanceType.JOINED)
public abstract class Payment {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private int amount;

    protected Payment() { }
    protected Payment(int amount) { this.amount = amount; }
    public int getAmount() { return amount; }
}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
--- lấy tất cả
Hibernate: select p1_0.id,case when p1_1.id is not null then 1 when p1_2.id is not null then 2 end,p1_0.amount,p1_1.last_four,p1_2.cashier from payment p1_0 left join card_payment p1_1 on p1_0.id=p1_1.id left join cash_payment p1_2 on p1_0.id=p1_2.id
CashPayment 800
CardPayment 2500
```

```sql
SELECT * FROM payment
```

```text
+--------+----+
| amount | id |
+--------+----+
|    800 |  1 |
|   2500 |  2 |
+--------+----+
```

```sql
SELECT * FROM card_payment
```

```text
+----+-----------+
| id | last_four |
+----+-----------+
|  2 |      4417 |
+----+-----------+
```

Bảng gọn, đặt `NOT NULL` được. Đổi lại, mỗi lần đọc phải `left join` với **mọi** bảng con.

### 3.3. Chỉ muốn dùng chung vài cột

`id`, `createdAt`, `createdBy` lặp lại ở mọi entity? Đó không phải kế thừa trong database, chỉ là chép cột cho nhanh. Dùng `@MappedSuperclass`:

```java
@MappedSuperclass
public abstract class BaseEntity {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private Instant createdAt;
}
```

Không có bảng `base_entity`. Mỗi class con có bảng riêng, đủ các cột này.

![Ba cách lưu kế thừa: chung một bảng, mỗi lớp một bảng, chỉ chép cột](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/13-inheritance.png)

| | `SINGLE_TABLE` | `JOINED` | `@MappedSuperclass` |
| :--- | :--- | :--- | :--- |
| Số bảng | 1 | Cha 1, mỗi con 1 | Mỗi con 1 |
| Đọc tất cả các loại | Nhanh nhất | Phải `join` | Không hỏi chung được |
| Cột riêng `NOT NULL` | Không | Có | Có |
| Hợp với | Các loại gần giống nhau | Các loại khác nhau nhiều | Cột kỹ thuật dùng chung |

Còn phân vân thì chọn `SINGLE_TABLE`. Và tự hỏi trước: **có thật sự cần kế thừa không**, hay một enum `type` là đủ?

---

## 4. Cột JSON

Mỗi khóa học có vài thông tin riêng: khóa online có đường dẫn phòng học, khóa thí nghiệm có danh sách dụng cụ. Thêm mười cột mà chín cột trống thì phí. MySQL có kiểu `JSON`:

```java
// Course.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import org.hibernate.annotations.JdbcTypeCode;
import org.hibernate.type.SqlTypes;

import java.util.Map;

@Entity
public class Course {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;

    @JdbcTypeCode(SqlTypes.JSON)
    private Map<String, String> extra;

    protected Course() { }
    public Course(String title, Map<String, String> extra) { this.title = title; this.extra = extra; }
    public String getTitle() { return title; }
    public Map<String, String> getExtra() { return extra; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.NativeQuery;

import java.util.List;

public interface CourseRepository extends JpaRepository<Course, Long> {

    @NativeQuery("SELECT * FROM course WHERE extra ->> '$.room' = :room")
    List<Course> findByRoom(String room);
}
```

```java
// Lab.java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

import java.util.Map;

@Component
public class Lab implements CommandLineRunner {

    private final CourseRepository courses;
    public Lab(CourseRepository courses) { this.courses = courses; }

    @Override
    public void run(String... args) {
        courses.save(new Course("IELTS online", Map.of("room", "zoom-88")));
        courses.save(new Course("Hóa thực hành", Map.of("tools", "ống nghiệm", "room", "lab-2")));
        courses.findByRoom("lab-2").forEach(c -> System.out.println(c.getTitle() + " " + c.getExtra().get("tools")));
    }
}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
Hóa thực hành ống nghiệm
```

```sql
SELECT * FROM course
```

```text
+----+---------------+------------------------------------------+
| id | title         | extra                                    |
+----+---------------+------------------------------------------+
|  1 | IELTS online  | {"room": "zoom-88"}                      |
|  2 | Hóa thực hành | {"room": "lab-2", "tools": "ống nghiệm"} |
+----+---------------+------------------------------------------+
```

> **Đừng lạm dụng.** Thứ gì cần tìm kiếm, sắp xếp, hoặc bắt buộc phải có thì để thành **cột**. JSON dành cho phần phụ, mỗi dòng một khác.

---

## 5. Xóa mềm

Xóa nhầm một học viên là mất luôn lịch sử đóng tiền. **Xóa mềm** chỉ đánh dấu:

```java
// Student.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import org.hibernate.annotations.SoftDelete;

@Entity
@SoftDelete                                                          // của Hibernate, từ bản 6.4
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
// StudentRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> { }
```

```java
// Lab.java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class Lab implements CommandLineRunner {

    private final StudentRepository students;
    public Lab(StudentRepository students) { this.students = students; }

    @Override
    public void run(String... args) {
        students.saveAll(List.of(new Student("An"), new Student("Binh")));
        System.out.println("--- xóa số 1");
        students.deleteById(1L);
        System.out.println(students.findAll().stream().map(Student::getName).toList());
    }
}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
--- xóa số 1
Hibernate: select s1_0.id,s1_0.name from student s1_0 where s1_0.deleted=false and s1_0.id=?
Hibernate: update student set deleted=true where id=? and deleted=false
Hibernate: select s1_0.id,s1_0.name from student s1_0 where s1_0.deleted=false
[Binh]
```

```sql
SELECT id, name, deleted + 0 AS deleted FROM student
```

```text
+----+------+---------+
| id | name | deleted |
+----+------+---------+
|  1 | An   |       1 |
|  2 | Binh |       0 |
+----+------+---------+
```

Gọi `deleteById` như thường, nhưng câu lệnh là `update`. Mọi câu hỏi sau đó tự thêm điều kiện `deleted=false`. An vẫn còn trong bảng.

| Cẩn thận | Vì sao |
| :--- | :--- |
| Cột `UNIQUE` | Email của người đã xóa vẫn chiếm chỗ, đăng ký lại sẽ báo trùng |
| Câu SQL viết tay | Không được thêm điều kiện tự động, phải tự viết |
| Yêu cầu xóa dữ liệu cá nhân | Luật có thể đòi xóa **thật**. Xóa mềm không đủ |

---

## 6. Ghi vài nghìn dòng

```java
// AutoIdRow.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class AutoIdRow {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)          // MySQL cấp số
    private Long id;
    private String name;
    protected AutoIdRow() { }
    public AutoIdRow(String name) { this.name = name; }
}
```

```java
// UuidRow.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

import java.util.UUID;

@Entity
public class UuidRow {
    @Id @GeneratedValue(strategy = GenerationType.UUID)              // Java tự tạo mã
    private UUID id;
    private String name;
    protected UuidRow() { }
    public UuidRow(String name) { this.name = name; }
}
```

```java
// Lab.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.boot.CommandLineRunner;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Component;
import org.springframework.transaction.support.TransactionTemplate;

import java.util.stream.IntStream;

@Component
public class Lab implements CommandLineRunner {

    private final EntityManager em;
    private final TransactionTemplate tx;
    private final JdbcTemplate jdbc;
    public Lab(EntityManager em, TransactionTemplate tx, JdbcTemplate jdbc) { this.em = em; this.tx = tx; this.jdbc = jdbc; }

    @Override
    public void run(String... args) {
        for (int round = 0; round < 2; round++) {                    // lượt đầu làm nóng máy, không in
            boolean print = round == 1;
            measure("IDENTITY", print, () -> tx.executeWithoutResult(s -> { for (int i = 0; i < 5000; i++) em.persist(new AutoIdRow("row " + i)); }));
            measure("UUID", print, () -> tx.executeWithoutResult(s -> { for (int i = 0; i < 5000; i++) em.persist(new UuidRow("row " + i)); }));
            measure("JdbcTemplate", print, () -> tx.executeWithoutResult(s -> jdbc.batchUpdate("INSERT INTO auto_id_row (name) VALUES (?)",
                    IntStream.range(0, 5000).mapToObj(i -> new Object[] {"row " + i}).toList())));
        }
    }

    private void measure(String label, boolean print, Runnable work) {
        long start = System.nanoTime();
        work.run();
        if (print) System.out.printf("%-13s %d ms%n", label, (System.nanoTime() - start) / 1_000_000);
    }
}
```

Ghi 5000 dòng theo ba cách, đều đã bật gom lệnh:

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=500
spring.datasource.url=jdbc:mysql://localhost:3306/demo?rewriteBatchedStatements=true
```

**Kết quả:**

```text
IDENTITY      675 ms
UUID          95 ms
JdbcTemplate  29 ms
```

Với `IDENTITY`, Hibernate phải gửi **từng câu** `insert` để biết MySQL cấp số mấy. `batch_size` bị **bỏ qua** mà không có cảnh báo nào. MySQL ở đây nằm cùng máy, nên mỗi lượt đi về cực nhanh. Database ở máy khác, mỗi lượt 1 ms, thì chỉ riêng chuyện đi lại đã là 5 giây.

- **Vài chục dòng:** `saveAll` bình thường, đừng bận tâm.
- **Vài nghìn dòng trở lên:** `JdbcTemplate.batchUpdate`, hoặc [Spring Batch](../advanced/03-spring-batch.md).
- Thiếu `rewriteBatchedStatements=true` thì driver MySQL vẫn gửi từng câu, dù bạn đã gom.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. `equals` và `hashCode` của entity viết thế nào?

Không viết gì cũng được nếu entity chỉ sống trong một transaction. Cần bỏ vào `Set` thì so theo **mã nghiệp vụ** không đổi (email, mã đơn). Đừng dùng `@Data` của Lombok trên entity: nó gộp cả quan hệ vào `hashCode`, dễ tải cả database hoặc lặp vô tận.

### 7.2. `IDENTITY`, `SEQUENCE`, `UUID` chọn cái nào?

MySQL không có `SEQUENCE`, nên thường dùng `IDENTITY`. PostgreSQL thì dùng `SEQUENCE`, gom lệnh được. `UUID` không đoán được và tạo được ngoài database, nhưng dài và làm index phình to. Mã hiện cho khách xem nên là một cột riêng.

### 7.3. `@ElementCollection` là gì?

Danh sách giá trị đơn giản (số điện thoại, thẻ) cất ở bảng phụ mà không cần tạo entity. Sửa một phần tử có thể xóa rồi ghi lại **cả** danh sách. Danh sách dài thì tạo entity riêng với [`@OneToMany`](./03-one-to-many.md).

### 7.4. `@Embeddable` khác gì converter?

`@Embeddable` tách một object thành **nhiều cột** (địa chỉ: đường, quận, thành phố). Converter đổi một object thành **một cột**.

### 7.5. Có nên để Hibernate tự tạo bảng không?

Trên máy mình thì được. Máy chủ thật dùng [Flyway](./10-flyway-migrations.md) và `ddl-auto=validate`.

---

## 8. Đoán kết quả

### 8.1. Xóa một giá trị

Enum `{ PLACED, PAID, SHIPPED }` lưu bằng `ORDINAL`. Bạn xóa `PAID` vì không dùng nữa. Đơn cũ đang có số 1 và số 2 thì sao?

<details>
<summary><b>Xem đáp án</b></summary>

Số 1 thành `SHIPPED`: sai nghĩa, không báo lỗi. Số 2 thì **lỗi** lúc đọc: `ArrayIndexOutOfBoundsException: Index 2 out of bounds for length 2`. Lấy danh sách mà dính **một** dòng như vậy là hỏng cả danh sách.

</details>

### 8.2. Bảng nào?

`Animal` có `@MappedSuperclass`, `Dog` và `Cat` là `@Entity` kế thừa nó. `interface AnimalRepository extends JpaRepository<Animal, Long>` có dùng để lấy mọi con vật được không?

<details>
<summary><b>Xem đáp án</b></summary>

Không. Ứng dụng vẫn khởi động được, nhưng gọi `findAll()` là lỗi `Not an entity: com.example.demo.Animal`. `Animal` không có bảng nào để hỏi. Muốn hỏi chung mọi con vật thì phải dùng `@Entity` với `@Inheritance`.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Trạng thái cũ đổi nghĩa sau khi thêm giá trị | `ORDINAL` | `@Enumerated(EnumType.STRING)` |
| `Data truncated for column 'status'` | Cột kiểu `enum` của MySQL chưa có giá trị mới | Đổi cột sang `varchar` |
| `No enum constant ...` | Đã đổi tên giá trị, bảng còn tên cũ | `UPDATE` dữ liệu cũ bằng Flyway |
| `Not a managed type` | Class không có `@Entity`, hoặc nằm ngoài package được quét | Thêm `@Entity`, kiểm tra package |
| `Not an entity` | Repository của class `@MappedSuperclass` | Viết repository cho từng class con |
| Đăng ký lại báo trùng email dù đã xóa | Xóa mềm, dòng cũ vẫn chiếm `UNIQUE` | Đưa thời điểm xóa vào khóa `UNIQUE`, hoặc đổi email lúc xóa |
| Bật `batch_size` mà vẫn chậm | `IDENTITY`, hoặc thiếu `rewriteBatchedStatements` | Xem mục 6 |

---

## 10. Tóm tắt nhanh

- Enum luôn lưu bằng **chữ**, cột `varchar`.
- Converter đổi một kiểu Java thành một cột, `autoApply = true` để dùng khắp nơi.
- `SINGLE_TABLE` nhanh nhưng nhiều ô trống. `JOINED` gọn nhưng phải `join`. `@MappedSuperclass` chỉ để dùng chung cột.
- Cột JSON cho phần phụ. Thứ cần tìm thì để thành cột.
- `@SoftDelete` giữ lại lịch sử, nhưng coi chừng `UNIQUE` và SQL viết tay.
- `IDENTITY` không gom được lệnh ghi. Ghi nhiều thì dùng `JdbcTemplate`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Sửa một entity ẩu

Tìm ba chỗ đáng sửa:

```java
@Entity
@Data
public class Ticket {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    private Priority priority;                       // enum LOW, HIGH
    @OneToMany(mappedBy = "ticket") private List<Comment> comments;
}
```

<details>
<summary><b>Xem đáp án</b></summary>

1. `priority` đang lưu bằng số. Thêm `@Enumerated(EnumType.STRING)`.
2. `@Data` gộp `comments` vào `hashCode`, `toString`: in một vé là tải hết bình luận, và lặp vô tận nếu `Comment` cũng làm vậy. Dùng `@Getter`.
3. `comments` chưa có giá trị ban đầu, gọi `add` là `NullPointerException`. Gán `new ArrayList<>()`.

</details>

### 11.2. Vừa: Tiền không sai một đồng

Viết kiểu `Money(BigDecimal amount, String currency)` và lưu vào **hai cột** `price_amount`, `price_currency` của `Course`. Vì sao ở đây không dùng converter?

<details>
<summary><b>Gợi ý</b></summary>

Một object, nhiều cột: mục 7.4. Đặt tên cột bằng `@AttributeOverride`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// Money.java
package com.example.demo;

import jakarta.persistence.Embeddable;

import java.math.BigDecimal;

@Embeddable
public record Money(BigDecimal amount, String currency) { }
```

```java
// Course.java
package com.example.demo;

import jakarta.persistence.AttributeOverride;
import jakarta.persistence.Column;
import jakarta.persistence.Embedded;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Course {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;

    @Embedded
    @AttributeOverride(name = "amount", column = @Column(name = "price_amount", precision = 12, scale = 2))
    @AttributeOverride(name = "currency", column = @Column(name = "price_currency", length = 3))
    private Money price;

    protected Course() { }
    public Course(String title, Money price) { this.title = title; this.price = price; }
    public Money getPrice() { return price; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface CourseRepository extends JpaRepository<Course, Long> {
    List<Course> findByPriceCurrency(String currency);
}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
Money[amount=99.50, currency=USD]
```

```sql
SELECT * FROM course
```

```text
+--------------+----------------+----+--------+
| price_amount | price_currency | id | title  |
+--------------+----------------+----+--------+
|    800000.00 | VND            |  1 | Toán 9 |
|        99.50 | USD            |  2 | IELTS  |
+--------------+----------------+----+--------+
```

Converter chỉ cho **một** cột, gộp thành chữ `"99.50 USD"` thì không cộng, không so sánh được bằng SQL. Hai cột thì `findByPriceCurrency` chạy ngay.

</details>

### 11.3. Khó: Chọn cách lưu

Thông báo có ba loại: email (địa chỉ, tiêu đề), SMS (số điện thoại), thông báo trong ứng dụng (mã người dùng, đã đọc chưa). Màn hình chính là danh sách **mọi** thông báo mới nhất, 50 dòng một trang. Hai triệu dòng. Chọn cách nào?

<details>
<summary><b>Lời giải</b></summary>

`SINGLE_TABLE`. Màn hình chính hỏi **mọi loại cùng lúc**, cần nhanh, không muốn `left join` ba bảng trên hai triệu dòng. Phần riêng chỉ có một hai cột mỗi loại, ô trống không đáng kể. Đặt index trên `created_at`.

Bắt buộc có số điện thoại khi là SMS thì kiểm tra trong constructor của class con, và thêm `CHECK (type <> 'SMS' OR phone IS NOT NULL)` ở database.

Mai sau có mười loại, mỗi loại mười cột riêng, thì giữ các cột chung và đưa phần riêng vào một cột JSON.

</details>

---

## 12. Câu hỏi ôn tập

### Enum

<details>
<summary><b>Câu 1:</b> JPA mặc định lưu enum bằng gì?</summary>

Bằng số thứ tự (`ORDINAL`).

</details>

<details>
<summary><b>Câu 2:</b> Vì sao <code>ORDINAL</code> nguy hiểm?</summary>

Thêm, xóa hoặc đổi chỗ giá trị là dữ liệu cũ đổi nghĩa, không có lỗi nào báo.

</details>

<details>
<summary><b>Câu 3:</b> Lưu enum bằng chữ thế nào?</summary>

`@Enumerated(EnumType.STRING)`.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao nên ép cột thành <code>varchar</code>?</summary>

Hibernate tạo cột kiểu `enum` của MySQL, thêm giá trị mới sẽ bị từ chối.

</details>

<details>
<summary><b>Câu 5:</b> Đổi tên một giá trị enum đã lưu bằng chữ thì phải làm gì thêm?</summary>

Cập nhật dữ liệu cũ bằng câu `UPDATE`, nếu không sẽ lỗi `No enum constant`.

</details>

<details>
<summary><b>Câu 6:</b> Thêm giá trị vào **cuối** enum <code>ORDINAL</code> có hỏng không?</summary>

Không hỏng dữ liệu cũ, nhưng vẫn nên chuyển sang chữ vì sau này rất dễ quên.

</details>

### Converter

<details>
<summary><b>Câu 7:</b> Converter làm gì?</summary>

Đổi qua lại giữa một kiểu Java và giá trị của một cột.

</details>

<details>
<summary><b>Câu 8:</b> Hai phương thức của <code>AttributeConverter</code>?</summary>

`convertToDatabaseColumn` và `convertToEntityAttribute`.

</details>

<details>
<summary><b>Câu 9:</b> <code>autoApply = true</code> nghĩa là gì?</summary>

Tự áp dụng cho mọi thuộc tính có kiểu đó, không cần `@Convert`.

</details>

<details>
<summary><b>Câu 10:</b> Kiểu có converter dùng được trong <code>findBy...</code> không?</summary>

Có. Tham số cũng được đổi trước khi gửi đi.

</details>

<details>
<summary><b>Câu 11:</b> Converter khác <code>@Embeddable</code> ở điểm nào?</summary>

Converter là một cột, `@Embeddable` là nhiều cột.

</details>

### Kế thừa

<details>
<summary><b>Câu 12:</b> Kể ba cách dùng kế thừa với JPA hay gặp.</summary>

`SINGLE_TABLE`, `JOINED`, và `@MappedSuperclass`.

</details>

<details>
<summary><b>Câu 13:</b> Cột discriminator để làm gì?</summary>

Cho biết dòng thuộc class con nào.

</details>

<details>
<summary><b>Câu 14:</b> Ưu điểm lớn nhất của <code>SINGLE_TABLE</code>?</summary>

Đọc nhanh, không cần `join`.

</details>

<details>
<summary><b>Câu 15:</b> Nhược điểm của <code>SINGLE_TABLE</code>?</summary>

Cột riêng bị trống ở loại khác, không đặt `NOT NULL` được.

</details>

<details>
<summary><b>Câu 16:</b> <code>JOINED</code> lưu thế nào?</summary>

Phần chung ở bảng cha, phần riêng ở bảng con, nối bằng `id`.

</details>

<details>
<summary><b>Câu 17:</b> <code>@MappedSuperclass</code> có tạo bảng không?</summary>

Không. Nó chỉ chép các cột sang bảng của class con.

</details>

<details>
<summary><b>Câu 18:</b> Repository cho class <code>@MappedSuperclass</code> có dùng được không?</summary>

Không. Gọi `findAll()` sẽ lỗi `Not an entity`, vì nó không có bảng.

</details>

<details>
<summary><b>Câu 19:</b> Còn phân vân thì chọn cách nào?</summary>

`SINGLE_TABLE`, sau khi đã tự hỏi có thật cần kế thừa không.

</details>

### JSON và xóa mềm

<details>
<summary><b>Câu 20:</b> Lưu một <code>Map</code> thành cột JSON bằng gì?</summary>

`@JdbcTypeCode(SqlTypes.JSON)`.

</details>

<details>
<summary><b>Câu 21:</b> Khi nào **không** nên dùng cột JSON?</summary>

Khi giá trị cần tìm kiếm, sắp xếp thường xuyên hoặc bắt buộc phải có.

</details>

<details>
<summary><b>Câu 22:</b> Xóa mềm là gì?</summary>

Đánh dấu dòng là đã xóa thay vì xóa hẳn.

</details>

<details>
<summary><b>Câu 23:</b> <code>@SoftDelete</code> làm <code>deleteById</code> gửi câu lệnh gì?</summary>

`update ... set deleted=true`, và mọi truy vấn sau tự bỏ qua dòng đó.

</details>

<details>
<summary><b>Câu 24:</b> Xóa mềm gây rắc rối gì với cột <code>UNIQUE</code>?</summary>

Giá trị của dòng đã xóa vẫn chiếm chỗ, thêm lại sẽ báo trùng.

</details>

<details>
<summary><b>Câu 25:</b> Câu SQL viết tay có tự bỏ qua dòng đã xóa mềm không?</summary>

Không, phải tự thêm điều kiện.

</details>

### Ghi hàng loạt

<details>
<summary><b>Câu 26:</b> Vì sao <code>IDENTITY</code> không gom được lệnh <code>insert</code>?</summary>

Hibernate cần biết ngay số MySQL vừa cấp nên phải gửi từng câu.

</details>

<details>
<summary><b>Câu 27:</b> <code>rewriteBatchedStatements=true</code> làm gì?</summary>

Cho driver MySQL gộp nhiều câu `insert` thành một câu dài.

</details>

<details>
<summary><b>Câu 28:</b> Ghi 100 nghìn dòng nên dùng gì?</summary>

`JdbcTemplate.batchUpdate` hoặc Spring Batch.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao không nên dùng <code>@Data</code> của Lombok trên entity?</summary>

Nó gộp quan hệ vào `hashCode`, `toString`: tải thừa hoặc lặp vô tận.

</details>

<details>
<summary><b>Câu 30:</b> Mã <code>UUID</code> có lợi và hại gì?</summary>

Tạo được ngoài database và khó đoán, đổi lại dài và làm index to hơn.

</details>

---

| [« Bài 12: Spring Data REST](./12-spring-data-rest.md) | [Về đầu trang](#bài-13-ánh-xạ-entity-cho-đúng-entity-mapping) | [Web, bài 1: Spring MVC và Thymeleaf »](../web/01-spring-mvc-and-thymeleaf.md) |
| :--- | :---: | ---: |
