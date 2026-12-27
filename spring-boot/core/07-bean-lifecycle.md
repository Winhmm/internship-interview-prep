# Bài 7: Từ lúc sinh ra tới lúc dọn dẹp (Bean Lifecycle)

> **Spring Boot · Core · Bài 7/11**
>
> Mở cửa hàng thì phải bật đèn, kiểm kho. Đóng cửa thì phải tắt bếp, khóa két. Bean cũng vậy: có việc cần làm **ngay sau khi sinh ra** và **ngay trước khi biến mất**. Spring cho bạn hai điểm móc vào: `@PostConstruct` và `@PreDestroy`. Cuối bài là một lưu ý mà rất nhiều người bỏ sót: với `prototype`, việc dọn dẹp **không tự chạy**.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể đúng thứ tự các bước trong đời một bean
- [x] Dùng `@PostConstruct` và `@PreDestroy` đúng việc
- [x] Biết vì sao không nên làm việc nặng trong constructor
- [x] Tự dọn dẹp cho bean prototype
- [x] Tắt ứng dụng êm, không cắt ngang request đang chạy

**Bản đồ bài học:**

```mermaid
mindmap
  root((Vòng đời bean))
    Sinh ra
      Constructor
      Tiêm phụ thuộc
      PostConstruct
    Làm việc
      Nhận request
    Dọn dẹp
      PreDestroy
      Thứ tự ngược
      Tắt êm
    Lưu ý
      Prototype không dọn
      kill -9
      Cách khác
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. In một dòng ở mỗi bước rồi nhìn thứ tự. Bài này gần như chỉ cần nhìn kết quả là hiểu.
> 2. Khi dạy, cho lớp đóng vai một ngày của quán: mở cửa, bán hàng, đóng cửa. Việc nào ai làm, làm lúc nào.
> 3. Với mỗi thứ bạn **mở** (file, kết nối, thread), hãy hỏi ngay: "Ai **đóng**, và đóng lúc nào?"

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 3: Setter và Field](./03-setter-and-field-injection.md) (thứ tự tiêm), [Bài 6: Scopes](./06-bean-scopes.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Muốn xem phần dọn dẹp, hãy tắt ứng dụng bằng `Ctrl + C` trong terminal hoặc nút **Exit** của IDE.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Các bước trong đời một bean](#1-các-bước-trong-đời-một-bean)
2. [@PostConstruct dùng để làm gì?](#2-postconstruct-dùng-để-làm-gì)
3. [@PreDestroy dùng để làm gì?](#3-predestroy-dùng-để-làm-gì)
4. [Lưu ý riêng: prototype không được dọn dẹp](#4-lưu-ý-riêng-prototype-không-được-dọn-dẹp)
5. [Tắt ứng dụng cho êm](#5-tắt-ứng-dụng-cho-êm)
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

Mỗi sáng, chị Mai mở phòng tập theo đúng một trình tự.

Trước hết phải **có mặt bằng** đã. Rồi người ta **chuyển máy chạy, tạ, khăn** tới. Khi đồ đạc đã đủ, chị mới **chuẩn bị**: bật điện, thử máy, nạp danh sách hội viên. Xong xuôi mới **mở cửa đón khách**.

Tối tới, chị không dập cầu dao rồi về. Chị treo biển **"ngừng nhận khách mới"**, chờ người đang tập xong, rồi mới **dọn dẹp**: tắt máy, chốt sổ, khóa cửa.

Có lần thử máy chạy **trước khi** xe chở máy tới. Dĩ nhiên là không có máy nào để thử. Đó là lỗi làm việc chuẩn bị quá sớm.

Còn ly giấy? Chị không đi theo từng khách để thu ly về. Phát ra rồi thì **ai dùng người đó tự bỏ**.

![Một ngày của phòng tập: có mặt bằng, chuyển đồ tới, chuẩn bị, đón khách, dọn dẹp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/07-story.png)

Đối chiếu sang Spring:

- Có mặt bằng là **constructor**. Chuyển đồ tới là **tiêm phụ thuộc**.
- Chuẩn bị là **`@PostConstruct`**. Dọn dẹp là **`@PreDestroy`**.
- Biển "ngừng nhận khách mới" là **graceful shutdown**.
- Ly giấy là bean **`prototype`**: Spring không thu hồi.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Lifecycle** | Các bước từ lúc tạo ra tới lúc bỏ đi | Một ngày của phòng tập |
| **`@PostConstruct`** | Phương thức chạy một lần, sau khi tiêm xong | Bật điện, thử máy |
| **`@PreDestroy`** | Phương thức chạy một lần, trước khi bean bị bỏ | Tắt máy, khóa cửa |
| **Callback** | Phương thức bạn viết, người khác gọi đúng lúc | Danh sách việc dán trên tường |
| **Graceful shutdown** | Tắt êm: ngừng nhận mới, làm nốt việc dở | Treo biển rồi chờ khách về |
| **Tài nguyên** | Thứ mở ra phải đóng lại: file, kết nối, thread | Đèn, nước, khóa cửa |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Dùng đúng hai nhãn, biết thứ tự chạy |
| **Lần hai** | 4, 5 | Dọn dẹp prototype, tắt ứng dụng êm |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về các cách khác, thứ tự giữa nhiều bean |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Các bước trong đời một bean

```mermaid
flowchart LR
    A[Container khởi động] --> B[Gọi constructor]
    B --> C[Tiêm field và setter]
    C --> D["@PostConstruct"]
    D --> E[Bean sẵn sàng làm việc]
    E --> F[Container tắt]
    F --> G["@PreDestroy"]
    G --> H[Bỏ đi]
```

Xem thật:

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ConfigurableApplicationContext;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ConfigurableApplicationContext context = SpringApplication.run(DemoApplication.class, args);
        System.out.println("4. làm việc: " + context.getBean(SwimCoach.class).dailyWorkout());
        context.close();                         // giả lập việc tắt ứng dụng
    }
}

@Component
class Pool {
    String name() { return "hồ 25 m"; }
}

@Component
class SwimCoach {

    @Autowired
    private Pool pool;

    SwimCoach() {
        System.out.println("1. constructor, pool = " + pool);
    }

    @PostConstruct
    void warmUp() {
        System.out.println("2. @PostConstruct, pool = " + pool.name());
        System.out.println("3. khởi động xong");
    }

    String dailyWorkout() { return "bơi 500 m"; }

    @PreDestroy
    void cleanUp() {
        System.out.println("5. @PreDestroy, lau khô hồ");
    }
}
```

**Kết quả:**

```text
1. constructor, pool = null
2. @PostConstruct, pool = hồ 25 m
3. khởi động xong
4. làm việc: bơi 500 m
5. @PreDestroy, lau khô hồ
```

Ở bước 1, `pool` vẫn là `null` vì đồ chưa được chuyển tới. Ở bước 2 thì đã có. (Ví dụ cố tình dùng field injection để thấy điều này. Với constructor injection, `pool` có ngay từ bước 1.)

---

## 2. `@PostConstruct` dùng để làm gì?

### 2.1. Những việc hợp lý

- Nạp dữ liệu ít thay đổi vào bộ nhớ: danh sách tỉnh thành, bảng giá.
- Kiểm tra cấu hình, sai thì **ném lỗi để ứng dụng không khởi động**.
- Mở tài nguyên: kết nối, thread nền.

```properties
# application.properties
shop.open-hour=25
```

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Component
class OpeningHours {

    @Value("${shop.open-hour}")
    private int openHour;

    @PostConstruct
    void check() {
        if (openHour < 0 || openHour > 23) {
            throw new IllegalStateException("shop.open-hour phải từ 0 tới 23, đang là " + openHour);
        }
    }
}
```

**Ứng dụng không khởi động được:**

```text
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'openingHours': Invocation of init method failed
Caused by: java.lang.IllegalStateException: shop.open-hour phải từ 0 tới 23, đang là 25
```

Ứng dụng dừng ngay với thông báo rõ ràng. Tốt hơn nhiều so với chạy cả ngày rồi mới phát hiện quán mở cửa lúc 25 giờ.

### 2.2. Vì sao không làm hết trong constructor?

| | Constructor | `@PostConstruct` |
| :--- | :--- | :--- |
| Phụ thuộc qua field, setter | Chưa có | Đã có |
| `@Value` trên field | Chưa có | Đã có |
| Chạy khi viết unit test bằng `new` | **Luôn chạy** | Không chạy, test nhẹ hơn |
| Ý nghĩa | Gán giá trị | Làm việc chuẩn bị |

Dùng constructor injection thì constructor đã có đủ mọi thứ, nên **về kỹ thuật** làm luôn trong đó cũng được. Nhưng đọc file hay gọi mạng trong constructor khiến mỗi lần `new` trong test đều kéo theo cả đống việc. Hãy giữ constructor nhẹ.

### 2.3. Quy định về phương thức

- Không nhận tham số.
- Nên trả về `void`.
- Mức truy cập nào cũng được, kể cả `private`.
- Tên tùy ý. Mỗi class nên có **một** `@PostConstruct` cho dễ theo dõi.

> [!WARNING]
> Ngoại lệ ném ra từ `@PostConstruct` làm **cả ứng dụng** không khởi động. Với việc không quan trọng, như nạp sẵn cache cho nhanh, hãy bắt lỗi và ghi log.

---

## 3. `@PreDestroy` dùng để làm gì?

Trả lại những gì đã mượn: đóng file, tắt thread nền, ghi nốt dữ liệu đang giữ trong bộ nhớ. Ví dụ bộ ghi nhật ký gom nhiều dòng rồi mới ghi một lần:

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PreDestroy;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        AuditLog log = context.getBean(AuditLog.class);
        log.add("An vào");
        log.add("Chi vào");
        log.add("An ra");
        log.add("Chi ra");
        System.out.println("--- tắt ứng dụng ---");
        context.close();
    }
}

@Component
class AuditLog {
    private final List<String> buffer = new ArrayList<>();

    void add(String line) {
        buffer.add(line);
        if (buffer.size() == 3) {
            flush();
        }
    }

    @PreDestroy
    void flush() {
        System.out.println("ghi xuống đĩa: " + buffer);
        buffer.clear();
    }
}
```

**Kết quả:**

```text
ghi xuống đĩa: [An vào, Chi vào, An ra]
--- tắt ứng dụng ---
ghi xuống đĩa: [Chi ra]
```

Không có `@PreDestroy` thì dòng "Chi ra" mất luôn khi tắt.

### 3.1. Khi nào `@PreDestroy` **không** chạy?

![PreDestroy chạy khi tắt đàng hoàng, không chạy khi kill -9, mất điện hay với bean prototype](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/07-predestroy.png)

| Cách tắt | Có chạy không? |
| :--- | :--- |
| `Ctrl + C`, nút Exit của IDE, `kill <pid>` | Có |
| `docker stop` | Có, nếu dọn xong trong 10 giây |
| `context.close()` | Có |
| `kill -9 <pid>`, Task Manager "End task" | **Không** |
| Mất điện, hết bộ nhớ và bị hệ điều hành giết | **Không** |
| Bean là `prototype` | **Không**, xem mục 4 |

> [!IMPORTANT]
> `@PreDestroy` là để dọn dẹp cho **gọn**, không phải để giữ dữ liệu cho **an toàn**. Dữ liệu quan trọng như đơn hàng, tiền bạc phải ghi xuống database ngay, đừng gom rồi chờ tới lúc tắt.

---

## 4. Lưu ý riêng: prototype không được dọn dẹp

### 4.1. Chứng minh

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        context.getBean(Notebook.class);
        context.getBean(Notebook.class);
        System.out.println("--- tắt ứng dụng ---");
        context.close();
    }
}

@Component
class Lamp {
    @PostConstruct void on() { System.out.println("đèn: bật"); }
    @PreDestroy void off() { System.out.println("đèn: tắt"); }
}

@Component
@Scope("prototype")
class Notebook {
    @PostConstruct void open() { System.out.println("sổ: mở"); }
    @PreDestroy void close() { System.out.println("sổ: đóng"); }
}
```

**Kết quả:**

```text
đèn: bật
sổ: mở
sổ: mở
--- tắt ứng dụng ---
đèn: tắt
```

`sổ: mở` in hai lần, `sổ: đóng` **không lần nào**. Đèn là singleton nên được tắt đàng hoàng.

### 4.2. Vì sao Spring làm vậy?

Muốn dọn thì phải **nhớ** đã đưa ra những object nào. Nếu mỗi giây tạo một nghìn object prototype, Spring nhớ hết thì Garbage Collector không thu dọn được object nào, bộ nhớ đầy dần. Vì vậy Spring chọn: **đưa ra xong là quên**. Trách nhiệm dọn thuộc về **người xin**.

### 4.3. Vậy dọn thế nào?

Cách sạch nhất: cho class thực hiện `AutoCloseable` rồi dùng `try-with-resources`, y như với file. Ai xin thì người đó đóng:

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).getBean(LessonService.class).teach("An");
    }
}

@Component
@Scope("prototype")
class Notebook implements AutoCloseable {
    @PostConstruct void open() { System.out.println("sổ: mở"); }
    void write(String text) { System.out.println("sổ: ghi " + text); }
    @Override public void close() { System.out.println("sổ: đóng"); }
}

@Service
class LessonService {
    private final ObjectProvider<Notebook> notebooks;

    LessonService(ObjectProvider<Notebook> notebooks) { this.notebooks = notebooks; }

    void teach(String member) {
        try (Notebook notebook = notebooks.getObject()) {
            notebook.write("buổi tập của " + member);
        }
    }
}
```

**Kết quả:**

```text
sổ: mở
sổ: ghi buổi tập của An
sổ: đóng
```

| Cách | Khi nào |
| :--- | :--- |
| `AutoCloseable` + `try-with-resources` | Mặc định, dùng xong đóng ngay |
| `context.getBeanFactory().destroyBean(notebook)` | Khi class không sửa được nhưng có `@PreDestroy` |
| Không làm gì | Object không giữ tài nguyên nào, Garbage Collector lo được. Đây là **đa số** trường hợp |

> [!NOTE]
> Một điều nữa về prototype: nó **không cần `@Lazy`**. Bản thân nó đã chỉ được tạo khi có người xin.

---

## 5. Tắt ứng dụng cho êm

Khi triển khai bản mới, máy chủ gửi tín hiệu tắt trong khi còn khách đang chờ thanh toán. Spring Boot mặc định bật **graceful shutdown**: ngừng nhận request mới, chờ request đang chạy xong (tối đa 30 giây), rồi mới chạy `@PreDestroy`.

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PreDestroy;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }

    @PostMapping("/pay")
    String pay() throws InterruptedException {
        System.out.println("bắt đầu thanh toán");
        Thread.sleep(1500);
        System.out.println("thanh toán xong");
        return "Đã thanh toán";
    }

    @PreDestroy
    void close() {
        System.out.println("@PreDestroy: khóa két");
    }
}
```

Gửi request, rồi tắt ứng dụng trong lúc nó đang chạy dở:

```console
$ curl -s -X POST localhost:8080/pay & sleep 0.5; pkill -TERM -f com.example.demo.DemoApplication; wait
Đã thanh toán
```

**Cửa sổ chạy ứng dụng in ra:**

```text
bắt đầu thanh toán
thanh toán xong
@PreDestroy: khóa két
```

Khách vẫn nhận được câu trả lời, dù lệnh tắt đã tới từ giữa chừng. Đổi thời gian chờ bằng:

```properties
spring.lifecycle.timeout-per-shutdown-phase=20s
```

Muốn tắt ngay lập tức như trước đây thì đặt `server.shutdown=immediate`. Phần triển khai xem [bài giám sát và triển khai](../advanced/10-monitoring-and-deployment.md).

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Các cách khác để móc vào vòng đời

| Cách | Khi khởi tạo | Khi dọn dẹp | Nhận xét |
| :--- | :--- | :--- | :--- |
| Nhãn Jakarta | `@PostConstruct` | `@PreDestroy` | **Nên dùng**, không dính vào class của Spring |
| Interface của Spring | `InitializingBean` | `DisposableBean` | Gặp trong code thư viện |
| Thuộc tính của `@Bean` | `initMethod = "start"` | `destroyMethod = "stop"` | Khi class là của **thư viện**, không dán nhãn được |

Dùng cả ba trong một class thì thứ tự thế nào?

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.beans.factory.DisposableBean;
import org.springframework.beans.factory.InitializingBean;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).close();
    }

    @Bean(initMethod = "start", destroyMethod = "stop")
    Machine machine() {
        return new Machine();
    }
}

class Machine implements InitializingBean, DisposableBean {
    @PostConstruct void a() { System.out.println("@PostConstruct"); }
    @Override public void afterPropertiesSet() { System.out.println("InitializingBean"); }
    void start() { System.out.println("initMethod"); }

    @PreDestroy void b() { System.out.println("@PreDestroy"); }
    @Override public void destroy() { System.out.println("DisposableBean"); }
    void stop() { System.out.println("destroyMethod"); }
}
```

**Kết quả:**

```text
@PostConstruct
InitializingBean
initMethod
@PreDestroy
DisposableBean
destroyMethod
```

### 6.2. `@Bean` tự đoán phương thức đóng

Class trả về từ `@Bean` mà có phương thức `public` tên `close()` hoặc `shutdown()` không tham số, Spring **tự gọi** khi tắt. Nhờ vậy `HikariDataSource` được đóng mà bạn không khai báo gì. Muốn tắt hành vi này: `@Bean(destroyMethod = "")`.

### 6.3. Nhiều bean thì ai dọn trước?

**Ngược với thứ tự tạo.** `Gym` cần `Pool`, nên `Pool` tạo trước và dọn **sau**. Như vậy trong `@PreDestroy` của `Gym`, `Pool` vẫn còn dùng được:

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).close();
    }
}

@Component
class Gym {
    Gym(Pool pool) { }
    @PostConstruct void open() { System.out.println("mở Gym"); }
    @PreDestroy void close() { System.out.println("đóng Gym"); }
}

@Component
class Pool {
    @PostConstruct void open() { System.out.println("mở Pool"); }
    @PreDestroy void close() { System.out.println("đóng Pool"); }
}
```

**Kết quả:**

```text
mở Pool
mở Gym
đóng Gym
đóng Pool
```

### 6.4. `@Transactional`, `@Async` trong `@PostConstruct`

**Không hoạt động.** Lúc `@PostConstruct` chạy, lớp bọc (proxy) của Spring chưa hoàn thành. Cần transaction khi khởi động thì dùng `ApplicationRunner` hoặc lắng nghe `ApplicationReadyEvent`, học ở [bài 9](./09-container-startup.md).

### 6.5. `@PostConstruct` lấy từ package nào?

`jakarta.annotation.PostConstruct`, có sẵn trong mọi starter. Tài liệu cũ ghi `javax.annotation.PostConstruct`, đó là tên trước Spring Boot 3, giờ dùng sẽ **không được gọi** hoặc không biên dịch được.

---

## 7. Đoán kết quả

### 7.1. In mấy dòng?

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        new Printer();
        context.close();
    }
}

@Component
class Printer {
    Printer() { System.out.println("tạo"); }
    @PostConstruct void init() { System.out.println("chuẩn bị"); }
    @PreDestroy void end() { System.out.println("dọn"); }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
tạo
chuẩn bị
tạo
dọn
```

`new Printer()` chỉ chạy constructor. Spring không biết gì về object đó, nên không có `chuẩn bị`, cũng không có `dọn`.

</details>

### 7.2. Bean lazy thì sao?

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).close();
        System.out.println("hết");
    }
}

@Component
@Lazy
class Printer {
    @PostConstruct void init() { System.out.println("chuẩn bị"); }
    @PreDestroy void end() { System.out.println("dọn"); }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
hết
```

Chưa ai cần `Printer` nên nó chưa từng được tạo. Không có gì để dọn.

</details>

---

## 8. Ví dụ tổng hợp

Bộ gửi thông báo chạy nền. Khi khởi động thì mở một thread để gửi dần. Khi tắt thì **gửi nốt** những tin còn trong hàng đợi rồi mới dừng.

```java
// NotificationQueue.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.stereotype.Component;

import java.util.concurrent.BlockingQueue;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.LinkedBlockingQueue;
import java.util.concurrent.TimeUnit;

@Component
public class NotificationQueue {

    private final BlockingQueue<String> queue = new LinkedBlockingQueue<>();
    private ExecutorService worker;
    private volatile boolean running;

    @PostConstruct
    void start() {
        running = true;
        worker = Executors.newSingleThreadExecutor(Thread.ofPlatform().name("gui-tin").factory());
        worker.submit(this::sendLoop);
        System.out.println("Bộ gửi tin: bắt đầu");
    }

    public void add(String message) {
        queue.add(message);
    }

    private void sendLoop() {
        try {
            while (running || !queue.isEmpty()) {
                String message = queue.poll(200, TimeUnit.MILLISECONDS);
                if (message != null) {
                    Thread.sleep(300);                      // giả lập gửi mất thời gian
                    System.out.println("đã gửi: " + message);
                }
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    @PreDestroy
    void stop() throws InterruptedException {
        System.out.println("Bộ gửi tin: còn " + queue.size() + " tin chờ, gửi nốt");
        running = false;
        worker.shutdown();
        boolean done = worker.awaitTermination(5, TimeUnit.SECONDS);
        System.out.println("Bộ gửi tin: " + (done ? "đã gửi hết" : "hết giờ, bỏ lại " + queue.size() + " tin"));
    }
}
```

```java
// OrderController.java
package com.example.demo;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OrderController {

    private final NotificationQueue notifications;

    public OrderController(NotificationQueue notifications) {
        this.notifications = notifications;
    }

    @PostMapping("/orders")
    public String place(@RequestParam String customer) {
        notifications.add("Cảm ơn " + customer);
        return "Đã đặt hàng";
    }
}
```

```console
$ curl -X POST "localhost:8080/orders?customer=An"
Đã đặt hàng
$ curl -X POST "localhost:8080/orders?customer=Chi"
Đã đặt hàng
$ curl -X POST "localhost:8080/orders?customer=Lan"
Đã đặt hàng
```

**Cửa sổ chạy ứng dụng in ra:**

```text
Bộ gửi tin: bắt đầu
Bộ gửi tin: còn 2 tin chờ, gửi nốt
đã gửi: Cảm ơn An
đã gửi: Cảm ơn Chi
đã gửi: Cảm ơn Lan
Bộ gửi tin: đã gửi hết
```

Ứng dụng nhận lệnh tắt ngay sau request thứ ba, vậy mà không tin nào bị mất. Để ý hai chi tiết: `awaitTermination` có **giới hạn 5 giây**, vì không thể chờ mãi, và hết giờ thì ghi rõ đã bỏ lại bao nhiêu tin.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `NullPointerException` trong constructor | Dùng field được tiêm khi chưa có | Constructor injection, hoặc `@PostConstruct` |
| `@PostConstruct` không chạy | Tự `new` object, hoặc import từ `javax` | Lấy bean từ Spring, import `jakarta.annotation` |
| `@PreDestroy` không chạy | Bean prototype, hoặc bị `kill -9` | Tự đóng, hoặc tắt bằng tín hiệu thường |
| Ứng dụng tắt mãi không xong | Thread nền không dừng | Dừng thread trong `@PreDestroy`, đặt giới hạn thời gian |
| Khởi động rất lâu | `@PostConstruct` làm việc nặng | Dời sang chạy nền sau khi khởi động |
| `LazyInitializationException` hoặc không có transaction trong `@PostConstruct` | Proxy chưa sẵn sàng | Dùng `ApplicationRunner` |

---

## 10. Tóm tắt nhanh

- Thứ tự: **constructor, tiêm, `@PostConstruct`, làm việc, `@PreDestroy`**.
- `@PostConstruct`: chuẩn bị, kiểm tra cấu hình. Ném lỗi là ứng dụng dừng.
- `@PreDestroy`: trả tài nguyên. Không chạy khi `kill -9`, mất điện, hay với **prototype**.
- Dọn dẹp chạy **ngược** thứ tự tạo.
- Prototype giữ tài nguyên thì cho nó `AutoCloseable` và dùng `try-with-resources`.
- Spring Boot 4 mặc định tắt êm: chờ request đang chạy xong, tối đa 30 giây.
- Class của thư viện thì dùng `@Bean(initMethod, destroyMethod)`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Nạp thực đơn

`MenuCache` có phương thức `price(String name)`. Khi khởi động, nạp sẵn hai món vào `Map` rồi in số món đã nạp. Khi tắt, in "xóa thực đơn". Kết quả khi hỏi giá "trà":

```text
đã nạp 2 món
20000
xóa thực đơn
```

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println(context.getBean(MenuCache.class).price("trà"));
        context.close();
    }
}

@Component
class MenuCache {
    private final Map<String, Integer> prices = new ConcurrentHashMap<>();

    @PostConstruct
    void load() {
        prices.put("trà", 20_000);
        prices.put("cà phê", 25_000);
        System.out.println("đã nạp " + prices.size() + " món");
    }

    int price(String name) { return prices.getOrDefault(name, 0); }

    @PreDestroy
    void clear() { System.out.println("xóa thực đơn"); }
}
```

</details>

### 11.2. Vừa: Class của thư viện

`LegacyPrinter` là class trong thư viện, bạn không sửa được. Nó có `connect()` và `disconnect()`. Hãy biến nó thành bean để `connect()` tự chạy lúc khởi động và `disconnect()` tự chạy lúc tắt.

```text
máy in: đã kết nối
máy in: đã ngắt
```

<details>
<summary><b>Gợi ý</b></summary>

Không dán nhãn lên class được thì dùng `@Bean` và hai thuộc tính của nó.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).close();
    }

    @Bean(initMethod = "connect", destroyMethod = "disconnect")
    LegacyPrinter legacyPrinter() {
        return new LegacyPrinter();
    }
}

class LegacyPrinter {
    public void connect() { System.out.println("máy in: đã kết nối"); }
    public void disconnect() { System.out.println("máy in: đã ngắt"); }
}
```

Phải ghi `destroyMethod` vì Spring chỉ tự đoán hai tên `close` và `shutdown`.

</details>

### 11.3. Khó: Đo thời gian sống của bean

Viết class cha `Timed` in "X mở" và "X đóng, đã phục vụ N lượt". Hai bean con `Cashier` và `Kitchen` (`Cashier` cần `Kitchen`). Gọi `Cashier.sell()` hai lần, mỗi lần gọi `Kitchen.cook()`. Dự đoán thứ tự in trước khi chạy:

```text
Kitchen mở
Cashier mở
Cashier đóng, đã phục vụ 2 lượt
Kitchen đóng, đã phục vụ 2 lượt
```

<details>
<summary><b>Gợi ý</b></summary>

`@PostConstruct` và `@PreDestroy` đặt ở class cha **vẫn có tác dụng** với class con. Thứ tự đóng ngược với thứ tự mở.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

import java.util.concurrent.atomic.AtomicInteger;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        Cashier cashier = context.getBean(Cashier.class);
        cashier.sell();
        cashier.sell();
        context.close();
    }
}

abstract class Timed {
    protected final AtomicInteger served = new AtomicInteger();

    @PostConstruct
    void opened() { System.out.println(getClass().getSimpleName() + " mở"); }

    @PreDestroy
    void closed() { System.out.println(getClass().getSimpleName() + " đóng, đã phục vụ " + served.get() + " lượt"); }
}

@Component
class Cashier extends Timed {
    private final Kitchen kitchen;

    Cashier(Kitchen kitchen) { this.kitchen = kitchen; }

    void sell() {
        kitchen.cook();
        served.incrementAndGet();
    }
}

@Component
class Kitchen extends Timed {
    void cook() { served.incrementAndGet(); }
}
```

`Kitchen` mở trước vì `Cashier` cần nó, và đóng sau cùng cũng vì vậy.

</details>

---

## 12. Câu hỏi ôn tập

### Thứ tự

<details>
<summary><b>Câu 1:</b> Các bước trong đời một bean singleton?</summary>

Constructor, tiêm field và setter, `@PostConstruct`, làm việc, rồi `@PreDestroy` khi container tắt.

</details>

<details>
<summary><b>Câu 2:</b> Lúc constructor chạy, field có <code>@Autowired</code> đã có giá trị chưa?</summary>

Chưa, vẫn là `null`. Tới `@PostConstruct` mới có.

</details>

<details>
<summary><b>Câu 3:</b> <code>@PostConstruct</code> chạy mấy lần với một bean singleton?</summary>

Một lần, ngay sau khi tiêm xong.

</details>

<details>
<summary><b>Câu 4:</b> <code>Gym</code> cần <code>Pool</code>. Khi tắt, ai chạy <code>@PreDestroy</code> trước?</summary>

`Gym` trước, `Pool` sau. Ngược với thứ tự tạo, để `Gym` vẫn dùng được `Pool` khi dọn.

</details>

### `@PostConstruct`

<details>
<summary><b>Câu 5:</b> Kể ba việc hợp với <code>@PostConstruct</code>.</summary>

Nạp dữ liệu ít đổi vào bộ nhớ, kiểm tra cấu hình, mở kết nối hoặc thread nền.

</details>

<details>
<summary><b>Câu 6:</b> <code>@PostConstruct</code> ném ngoại lệ thì sao?</summary>

Ứng dụng không khởi động. Đây là cách tốt để chặn cấu hình sai.

</details>

<details>
<summary><b>Câu 7:</b> Phương thức <code>@PostConstruct</code> có nhận tham số không?</summary>

Không. Cần gì thì để Spring tiêm vào thuộc tính trước đó.

</details>

<details>
<summary><b>Câu 8:</b> Phương thức đó có để <code>private</code> được không?</summary>

Được, Spring gọi bằng reflection.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không nên làm việc nặng trong constructor?</summary>

Mỗi lần test viết `new` đều phải chạy việc nặng đó, và với field injection thì phụ thuộc còn chưa có.

</details>

<details>
<summary><b>Câu 10:</b> <code>@Transactional</code> trên phương thức <code>@PostConstruct</code> có tác dụng không?</summary>

Không, vì proxy chưa hoàn thành. Dùng `ApplicationRunner` hoặc `ApplicationReadyEvent`.

</details>

<details>
<summary><b>Câu 11:</b> <code>@PostConstruct</code> lấy từ package nào?</summary>

`jakarta.annotation`. Bản `javax.annotation` là của thời trước Spring Boot 3.

</details>

### `@PreDestroy`

<details>
<summary><b>Câu 12:</b> <code>@PreDestroy</code> dùng để làm gì?</summary>

Trả tài nguyên: đóng file, dừng thread, ghi nốt dữ liệu đang gom.

</details>

<details>
<summary><b>Câu 13:</b> Kể hai trường hợp <code>@PreDestroy</code> không chạy dù bean là singleton.</summary>

Bị `kill -9`, hoặc mất điện. Tiến trình biến mất, không ai kịp gọi.

</details>

<details>
<summary><b>Câu 14:</b> Có nên gom đơn hàng trong bộ nhớ rồi ghi ở <code>@PreDestroy</code> không?</summary>

Không. Mất điện là mất đơn. Dữ liệu quan trọng phải ghi ngay.

</details>

<details>
<summary><b>Câu 15:</b> <code>docker stop</code> có làm <code>@PreDestroy</code> chạy không?</summary>

Có, nếu dọn xong trước khi Docker hết kiên nhẫn, mặc định 10 giây.

</details>

<details>
<summary><b>Câu 16:</b> Dừng thread nền trong <code>@PreDestroy</code> cần chú ý gì?</summary>

Đặt giới hạn thời gian chờ, ví dụ `awaitTermination(5, SECONDS)`, để ứng dụng không treo.

</details>

### Prototype

<details>
<summary><b>Câu 17:</b> <code>@PostConstruct</code> có chạy với bean prototype không?</summary>

Có, mỗi object một lần.

</details>

<details>
<summary><b>Câu 18:</b> <code>@PreDestroy</code> có chạy với bean prototype không?</summary>

Không. Spring đưa object ra rồi không giữ lại.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao Spring không nhớ các object prototype để dọn giúp?</summary>

Nhớ hết thì Garbage Collector không thu dọn được, bộ nhớ sẽ đầy.

</details>

<details>
<summary><b>Câu 20:</b> Prototype có mở file thì dọn thế nào?</summary>

Cho class thực hiện `AutoCloseable` và dùng trong `try-with-resources`.

</details>

<details>
<summary><b>Câu 21:</b> Prototype có cần <code>@Lazy</code> không?</summary>

Không, nó vốn chỉ được tạo khi có người xin.

</details>

### Tắt êm

<details>
<summary><b>Câu 22:</b> Graceful shutdown là gì?</summary>

Ngừng nhận request mới, chờ request đang chạy xong, rồi mới tắt.

</details>

<details>
<summary><b>Câu 23:</b> Mặc định chờ tối đa bao lâu, đổi ở đâu?</summary>

30 giây. Đổi bằng `spring.lifecycle.timeout-per-shutdown-phase`.

</details>

<details>
<summary><b>Câu 24:</b> <code>@PreDestroy</code> chạy trước hay sau khi request cuối cùng xong?</summary>

Sau. Nhờ vậy request đang chạy vẫn dùng được các bean.

</details>

### Cách khác

<details>
<summary><b>Câu 25:</b> <code>InitializingBean</code> và <code>DisposableBean</code> là gì?</summary>

Interface của Spring, tương đương `@PostConstruct` và `@PreDestroy`, hay gặp trong code thư viện.

</details>

<details>
<summary><b>Câu 26:</b> Class của thư viện không dán nhãn được thì móc vào vòng đời bằng gì?</summary>

`@Bean(initMethod = "connect", destroyMethod = "disconnect")`.

</details>

<details>
<summary><b>Câu 27:</b> Dùng cả ba cách khởi tạo thì thứ tự là gì?</summary>

`@PostConstruct`, `afterPropertiesSet()`, rồi `initMethod`.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao <code>HikariDataSource</code> tự được đóng mà không cần khai báo?</summary>

Spring tự tìm phương thức `close()` hoặc `shutdown()` của object trả về từ `@Bean` và gọi khi tắt.

</details>

<details>
<summary><b>Câu 29:</b> Muốn Spring đừng tự gọi <code>close()</code> thì làm gì?</summary>

Ghi `@Bean(destroyMethod = "")`.

</details>

<details>
<summary><b>Câu 30:</b> Tự <code>new</code> một class có <code>@PostConstruct</code> thì phương thức đó có chạy không?</summary>

Không. Chỉ bean do Spring tạo mới có vòng đời này.

</details>

---

| [« Bài 6: Bean Scopes](./06-bean-scopes.md) | [Về đầu trang](#bài-7-từ-lúc-sinh-ra-tới-lúc-dọn-dẹp-bean-lifecycle) | [Bài 8: Java Config và @Bean »](./08-java-config.md) |
| :--- | :---: | ---: |
