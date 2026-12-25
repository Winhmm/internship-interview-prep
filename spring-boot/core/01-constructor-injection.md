# Bài 1: Tiêm phụ thuộc qua constructor (Constructor Injection)

> **Spring Boot · Core · Bài 1/11**
>
> Phần căn bản đã giới thiệu IoC và DI trong một bài. Từ đây ta đi chậm lại, mỗi bài một chủ đề, đào tới tận nơi. Bài đầu tiên nói về cách tiêm phụ thuộc quan trọng nhất: **qua constructor**. Bạn sẽ thấy Spring làm gì sau lưng mình, và vì sao IDE cứ báo "no usages" dù code chạy ngon lành.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích IoC và DI bằng một câu, không cần thuộc định nghĩa
- [x] Tự viết constructor injection từng bước, từ interface tới địa chỉ web
- [x] Kể lại được Spring đã gọi những dòng `new` nào, theo thứ tự nào
- [x] Hiểu cảnh báo "no usages" của IDE và biết khi nào nên lo
- [x] Trả lời câu phỏng vấn "vì sao nên dùng constructor injection?"

**Bản đồ bài học:**

```mermaid
mindmap
  root((Constructor Injection))
    Ý tưởng
      IoC
      DI
      Container
    Làm từng bước
      Interface
      Component
      Constructor
      Gọi thử
    Phía sau
      Spring gọi new
      Thứ tự tạo bean
      No usages
    Vì sao nên dùng
      final
      Dễ kiểm thử
      Báo lỗi sớm
    Chi tiết
      Autowired
      Nhiều constructor
      Tiêm cả danh sách
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Gõ lại ví dụ ở mục 3 bằng tay, đừng chép. Mỗi file chỉ vài dòng.
> 2. Khi dạy, cho cả lớp đóng vai: một bạn là hội viên, một bạn là quầy lễ tân, một bạn là huấn luyện viên. Hội viên **không được tự đi tìm** huấn luyện viên.
> 3. Đặt `System.out.println` trong mọi constructor. Nhìn thứ tự in ra là hiểu Spring làm gì, không cần tưởng tượng.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 3 phần căn bản: IoC, DI và Bean](../basics/03-ioc-and-di.md), [Interface trong OOP](../../java-core/oop/08-interface.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Project cần starter `spring-boot-starter-webmvc`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [IoC là gì? Nhắc lại trong hai phút](#1-ioc-là-gì-nhắc-lại-trong-hai-phút)
2. [DI có mấy kiểu?](#2-di-có-mấy-kiểu)
3. [Viết từng bước](#3-viết-từng-bước)
4. [IDE báo "no usages" là sao?](#4-ide-báo-no-usages-là-sao)
5. [Phía sau hậu trường](#5-phía-sau-hậu-trường)
6. [Vì sao nên chọn constructor?](#6-vì-sao-nên-chọn-constructor)
7. [@Autowired có cần viết không?](#7-autowired-có-cần-viết-không)
8. [Những chi tiết hay bị hỏi](#8-những-chi-tiết-hay-bị-hỏi)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Ví dụ tổng hợp](#10-ví-dụ-tổng-hợp)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Phòng tập FitZone vừa mở. An là hội viên đầu tiên.

Tuần đầu, An **tự lo** huấn luyện viên. Muốn tập chạy thì lên mạng tìm người, gọi điện, thương lượng, ký giấy. Tuần sau thích bơi, An lại tìm từ đầu. Mỗi lần đổi môn là một lần mệt.

Tuần thứ ba, phòng tập có **quầy lễ tân**. Khi làm thẻ, An chỉ ghi vào tờ khai: "Tôi cần **một huấn luyện viên**". Lễ tân xem sổ, gọi người phù hợp ra, và giao cho An **ngay lúc nhận thẻ**. An chưa từng gọi điện cho ai.

Có hai điều hay:

- Tờ khai có ô "huấn luyện viên" bắt buộc. **Chưa có người thì chưa phát thẻ.** Không có chuyện An vào phòng tập rồi mới phát hiện không ai hướng dẫn.
- Phòng tập đổi huấn luyện viên, An không phải sửa gì cả. Vẫn là "một huấn luyện viên".

![Hội viên tự đi tìm huấn luyện viên so với ghi vào tờ khai để lễ tân giao người](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/01-story.png)

Đối chiếu sang Spring:

- An là `DemoController`, huấn luyện viên là `Coach`.
- Tờ khai là **constructor**. Ô bắt buộc là **tham số** của constructor.
- Quầy lễ tân là **Spring container**. Cuốn sổ là danh sách bean.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **IoC** | Đảo quyền: việc tạo object giao cho người khác | Lễ tân lo tìm người, An không lo nữa |
| **DI** | Đưa thứ cần dùng từ ngoài vào | Lễ tân dẫn huấn luyện viên tới |
| **Dependency** | Thứ mà class cần để làm việc | Huấn luyện viên |
| **Spring container** | Phần của Spring tạo, giữ và lắp ráp bean. Tên khác: `ApplicationContext` | Quầy lễ tân cùng cuốn sổ |
| **Bean** | Object do Spring tạo và quản lý | Người có tên trong sổ |
| **Constructor injection** | Tiêm qua tham số constructor | Ô bắt buộc trên tờ khai |
| **`@Component`** | Nhãn báo "hãy tạo bean từ class này" | Ghi tên vào sổ |
| **`@Autowired`** | Nhãn báo "hãy tiêm vào đây" | Mũi tên "giao người tại quầy này" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Viết được constructor injection và gọi thử bằng trình duyệt |
| **Lần hai** | 5, 6, 7 | Hiểu Spring làm gì phía sau, giải thích được vì sao chọn constructor |
| **Khi ôn phỏng vấn** | 8 | Trả lời câu hỏi về nhiều constructor, tiêm danh sách, vòng tròn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. IoC là gì? Nhắc lại trong hai phút

Bình thường, class cần gì thì **tự tạo** thứ đó:

```java
public class Member {
    private final Coach coach = new RunningCoach();   // tự đi tìm
}
```

Dòng `new RunningCoach()` khóa chặt hai class vào nhau. Muốn đổi sang bơi thì phải mở `Member` ra sửa.

**Inversion of Control (IoC)**, dịch sát là "đảo ngược quyền điều khiển", nghĩa là: quyền quyết định "tạo cái gì, lúc nào" chuyển từ class của bạn sang **một nơi khác**. Trong Spring, nơi đó là **container**.

```mermaid
flowchart LR
    subgraph A["Trước: tự lo"]
        M1[Member] -->|new| R1[RunningCoach]
    end
    subgraph B["Sau: IoC"]
        C[Spring container] -->|tạo| R2[RunningCoach]
        C -->|tạo và đưa coach vào| M2[Member]
    end
```

Container làm đúng hai việc:

1. **Tạo và quản lý object.** Đây là phần IoC.
2. **Đưa object này vào object kia.** Đây là phần DI.

> [!NOTE]
> IoC là **ý tưởng**, DI là **một cách thực hiện** ý tưởng đó. Có thể đảo quyền bằng cách khác, ví dụ bạn viết hàm rồi để framework gọi. Nhưng trong Spring, nói IoC thì gần như luôn là nói DI.

---

## 2. DI có mấy kiểu?

Spring đưa phụ thuộc vào bằng ba con đường:

| Kiểu | Đưa vào qua đâu | Khi nào dùng | Bài |
| :--- | :--- | :--- | :--- |
| **Constructor** | Tham số của constructor | Phụ thuộc **bắt buộc**. Dùng mặc định | Bài này |
| **Setter** | Phương thức `setXxx` | Phụ thuộc **có cũng được, không có cũng chạy** | [Bài 3](./03-setter-and-field-injection.md) |
| **Field** | Gán thẳng vào thuộc tính | **Không nên dùng** cho code mới, vẫn gặp trong code cũ và test | [Bài 3](./03-setter-and-field-injection.md) |

Nhớ nhanh theo phòng tập: constructor là **ô bắt buộc trên tờ khai**, setter là **tờ phụ lục nộp sau**, field là **nhét người vào phòng thay đồ lúc không ai để ý**.

---

## 3. Viết từng bước

Mục tiêu: mở `http://localhost:8080/workout` thì thấy bài tập hôm nay.

![Bốn bước: viết interface, dán nhãn Component, xin qua constructor, gọi thử](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/01-steps.png)

### 3.1. Bước 1: khai báo thứ mình cần

```java
// Coach.java
package com.example.demo;

public interface Coach {
    String dailyWorkout();
}
```

`Coach` là **ô trên tờ khai**. Nó chỉ nói "ai đó biết giao bài tập", không nói người đó là ai.

### 3.2. Bước 2: có người làm được việc đó, và ghi tên vào sổ

```java
// RunningCoach.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class RunningCoach implements Coach {

    @Override
    public String dailyWorkout() {
        return "Chạy bền 5 km";
    }
}
```

`@Component` chính là động tác **ghi tên vào sổ**. Thiếu nhãn này, class vẫn biên dịch bình thường, nhưng Spring không hề biết tới nó.

### 3.3. Bước 3: xin qua constructor

```java
// DemoController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    private final Coach coach;

    public DemoController(Coach coach) {
        this.coach = coach;
    }

    @GetMapping("/workout")
    public String workout() {
        return coach.dailyWorkout();
    }
}
```

Đọc kỹ constructor. Nó nói: "Muốn có `DemoController` thì **phải đưa cho tôi một `Coach`**". Không có chữ `RunningCoach` nào ở đây cả.

### 3.4. Bước 4: chạy và gọi thử

```console
$ curl localhost:8080/workout
Chạy bền 5 km
```

Bạn chưa từng viết `new RunningCoach()` hay `new DemoController(...)`. Spring đã viết hộ.

### 3.5. Đổi huấn luyện viên mà không đụng tới controller

Bây giờ phòng tập đổi sang dạy bơi. Bỏ nhãn `@Component` ở `RunningCoach` (hoặc xóa file), rồi thêm:

```java
// SwimCoach.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class SwimCoach implements Coach {

    @Override
    public String dailyWorkout() {
        return "Bơi ếch 500 m";
    }
}
```

```console
$ curl localhost:8080/workout
Bơi ếch 500 m
```

`DemoController` **không đổi một chữ**. Đây là phần thưởng của việc phụ thuộc vào interface và để người khác lo chuyện tạo object.

> [!TIP]
> Nếu giữ cả hai `@Component` thì sao? Spring sẽ hỏi "chọn ai đây?" và từ chối khởi động. [Bài 4](./04-qualifier-and-primary.md) nói riêng về chuyện này.

---

## 4. IDE báo "no usages" là sao?

Mở `RunningCoach` trong IntelliJ IDEA, bạn có thể thấy tên class **bị xám** kèm dòng `no usages`. Constructor của `DemoController` cũng vậy. Nhiều bạn mới học hoảng: "Hay là mình viết sai?"

**Không sai.** IDE tìm "usages" bằng cách **đọc code của bạn**: có dòng nào viết `new RunningCoach()` không? Không có, nên nó kết luận "chưa ai dùng".

Nhưng Spring không viết dòng đó trong file `.java` nào cả. Spring tạo object **lúc chương trình đang chạy**, bằng **reflection**: đọc tên class, tìm constructor, rồi gọi. Bộ đọc code của IDE không nhìn thấy việc ấy.

```mermaid
flowchart TD
    I[IDE đọc file .java] --> Q{Có dòng new RunningCoach không?}
    Q -->|Không thấy| N[Báo no usages]
    S[Spring lúc chạy] --> F[Tìm thấy nhãn Component]
    F --> R[Gọi constructor bằng reflection]
    R --> OK[Class vẫn được dùng]
```

| Bạn đang dùng | Thường thấy gì |
| :--- | :--- |
| IntelliJ IDEA Community | Hay báo `no usages`, vì không có phần hỗ trợ Spring |
| IntelliJ IDEA Ultimate | Hiểu nhãn của Spring, hiện biểu tượng hạt đậu bên lề và ít báo nhầm |
| VS Code có gói Spring Boot | Hiểu một phần, tùy phiên bản |

**Vậy khi nào nên lo?** Khi class **không có nhãn nào** của Spring mà vẫn báo `no usages`. Lúc đó rất có thể bạn đã quên `@Component`.

> [!WARNING]
> Đừng nghe lời gợi ý "Safe delete" của IDE cho class có nhãn Spring. Xóa xong code vẫn biên dịch được, và ứng dụng hỏng lúc khởi động.

Muốn biết thêm reflection hoạt động ra sao, xem [bài Reflection](../../java-core/annotations-and-reflection/02-reflection.md).

---

## 5. Phía sau hậu trường

### 5.1. Spring đã viết hộ bạn hai dòng

Nếu tự làm, bạn sẽ viết:

```java
Coach coach = new SwimCoach();
DemoController controller = new DemoController(coach);
```

Đó đúng là việc Spring làm. Để tận mắt thấy, đặt lệnh in vào từng constructor:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ConfigurableApplicationContext;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        System.out.println("1. main bắt đầu");
        ConfigurableApplicationContext context = SpringApplication.run(DemoApplication.class, args);
        System.out.println("4. Spring đã sẵn sàng");

        Gym gym = context.getBean(Gym.class);
        System.out.println("5. " + gym.open());
    }
}

interface Coach {
    String dailyWorkout();
}

@Component
class SwimCoach implements Coach {
    SwimCoach() {
        System.out.println("2. new SwimCoach()");
    }

    public String dailyWorkout() {
        return "Bơi ếch 500 m";
    }
}

@Component
class Gym {
    private final Coach coach;

    Gym(Coach coach) {
        System.out.println("3. new Gym(" + coach.getClass().getSimpleName() + ")");
        this.coach = coach;
    }

    String open() {
        return "Hôm nay: " + coach.dailyWorkout();
    }
}
```

**Kết quả:**

```text
1. main bắt đầu
2. new SwimCoach()
3. new Gym(SwimCoach)
4. Spring đã sẵn sàng
5. Hôm nay: Bơi ếch 500 m
```

Hai điều rút ra:

- Bean được tạo **ngay lúc khởi động**, trước khi dòng 4 in ra. Không đợi có người gọi mới tạo.
- `SwimCoach` có **trước** `Gym`. Spring thấy `Gym` cần `Coach` nên phải lo `Coach` trước.

> [!NOTE]
> Từ đây, ví dụ nào ngắn thì gộp mọi class vào một file `DemoApplication.java` cho dễ chép. Trong dự án thật, mỗi class `public` một file.

### 5.2. Thứ tự tạo do ai quyết định?

Do **quan hệ phụ thuộc**, không phải do thứ tự bạn viết. Thử một chuỗi ba lớp, cố tình viết ngược:

```java
// DemoApplication.java
package com.example.demo;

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
class AFrontDesk {
    AFrontDesk(BSchedule schedule) { System.out.println("tạo AFrontDesk"); }
}

@Component
class BSchedule {
    BSchedule(CCoachRepository repository) { System.out.println("tạo BSchedule"); }
}

@Component
class CCoachRepository {
    CCoachRepository() { System.out.println("tạo CCoachRepository"); }
}
```

**Kết quả:**

```text
tạo CCoachRepository
tạo BSchedule
tạo AFrontDesk
```

Spring gặp `AFrontDesk` đầu tiên, nhưng muốn gọi constructor của nó thì cần `BSchedule`, mà `BSchedule` lại cần `CCoachRepository`. Thế là nó đi xuống tận đáy rồi tạo ngược lên.

```mermaid
sequenceDiagram
    participant S as Spring container
    participant C as CCoachRepository
    participant B as BSchedule
    participant A as AFrontDesk
    S->>S: Muốn tạo A, thiếu B. Muốn tạo B, thiếu C
    S->>C: new CCoachRepository()
    S->>B: new BSchedule(c)
    S->>A: new AFrontDesk(b)
```

### 5.3. Bean tên gì? Có bao nhiêu bean?

Mỗi bean có một cái **tên**. Mặc định là tên class viết thường chữ đầu:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ConfigurableApplicationContext;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ConfigurableApplicationContext context = SpringApplication.run(DemoApplication.class, args);

        for (String name : context.getBeanDefinitionNames()) {
            Object bean = context.getBean(name);
            if (bean.getClass().getPackageName().startsWith("com.example")) {
                System.out.println(name + " -> " + bean.getClass().getSimpleName().replaceAll("\\$\\$.*", ""));
            }
        }
        System.out.println("Có hơn 20 bean không? " + (context.getBeanDefinitionCount() > 20));
    }
}

@Component
class SwimCoach { }

@Component("vipCoach")
class YogaCoach { }

@Component
class PTCoach { }
```

**Kết quả:**

```text
demoApplication -> DemoApplication
PTCoach -> PTCoach
swimCoach -> SwimCoach
vipCoach -> YogaCoach
Có hơn 20 bean không? true
```

- `SwimCoach` thành `swimCoach`.
- Tự đặt tên bằng `@Component("vipCoach")` thì dùng tên đó.
- `PTCoach` giữ nguyên `PTCoach`: khi **hai chữ đầu đều viết hoa**, Spring không đổi. Chi tiết này hay làm người ta gõ sai tên bean.
- Dù bạn chỉ viết vài class, trong container có hàng chục bean khác. Đó là phần **auto-configuration** của Spring Boot.

---

## 6. Vì sao nên chọn constructor?

Đây là câu phỏng vấn kinh điển. Có bốn lý do, mỗi lý do đi kèm một ví dụ chạy được.

![Bốn lý do chọn constructor injection: final, không thiếu phụ thuộc, dễ kiểm thử, lộ thiết kế xấu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/01-why.png)

### 6.1. Dùng được `final`

Thuộc tính `final` chỉ được gán **đúng một lần**, trong constructor. Sau đó không ai đổi được nữa, kể cả bạn lỡ tay:

```java
// DemoController.java
package com.example.demo;

class DemoController {

    private final String coach;

    DemoController(String coach) {
        this.coach = coach;
    }

    void reset() {
        this.coach = null;
    }
}
```

**Lỗi biên dịch:**

```text
com/example/demo/DemoController.java:12: error: cannot assign a value to final variable coach
        this.coach = null;
            ^
```

Lỗi hiện ngay khi viết code, không phải lúc 2 giờ sáng trên máy chủ. Ngoài ra bean được **nhiều thread dùng chung**, nên thuộc tính không đổi được là thuộc tính an toàn.

### 6.2. Không bao giờ tồn tại một object thiếu phụ thuộc

Nếu trong sổ không có ai là `Coach`, ứng dụng **từ chối khởi động** và nói rõ thiếu gì:

```java
// Coach.java
package com.example.demo;

public interface Coach {
    String dailyWorkout();
}
```

```java
// Gym.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class Gym {
    private final Coach coach;

    public Gym(Coach coach) {
        this.coach = coach;
    }
}
```

**Ứng dụng không khởi động được:**

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

Parameter 0 of constructor in com.example.demo.Gym required a bean of type 'com.example.demo.Coach' that could not be found.


Action:

Consider defining a bean of type 'com.example.demo.Coach' in your configuration.
```

Đọc lỗi này theo thứ tự: **class nào** (`Gym`), **tham số thứ mấy** (`Parameter 0`, đếm từ 0), **thiếu kiểu gì** (`Coach`). Ba thông tin là đủ để sửa.

Hỏng lúc khởi động nghe đáng sợ, nhưng nó **tốt hơn nhiều** so với chạy êm rồi `NullPointerException` khi khách bấm nút đặt lịch.

### 6.3. Kiểm thử không cần Spring

Constructor là một phương thức Java bình thường. Trong test, bạn tự `new` và đưa đồ giả vào, không cần khởi động gì cả:

```java
// DemoApplication.java
package com.example.demo;

public class DemoApplication {
    public static void main(String[] args) {
        Coach fake = () -> "bài tập giả";          // Coach chỉ có một phương thức nên viết được bằng lambda
        Gym gym = new Gym(fake);

        System.out.println(gym.open().equals("Hôm nay: bài tập giả") ? "PASS" : "FAIL");
    }
}

interface Coach {
    String dailyWorkout();
}

class Gym {
    private final Coach coach;

    Gym(Coach coach) {
        this.coach = coach;
    }

    String open() {
        return "Hôm nay: " + coach.dailyWorkout();
    }
}
```

**Kết quả:**

```text
PASS
```

Chạy mất vài phần nghìn giây. Với field injection, bạn không có cửa nào để đưa `fake` vào, trừ khi dùng reflection.

### 6.4. Nhìn constructor là thấy thiết kế có vấn đề

Constructor có 9 tham số trông rất chướng mắt. Đó là **điều tốt**: nó báo rằng class đang ôm quá nhiều việc, nên tách ra. Field injection giấu chuyện này đi, vì thêm một dòng `@Autowired` nữa chẳng ai để ý.

| Số tham số | Nên nghĩ gì |
| :--- | :--- |
| 1 tới 4 | Bình thường |
| 5 tới 6 | Dừng lại xem có gom được không |
| Từ 7 | Gần như chắc chắn class đang làm nhiều hơn một việc |

---

## 7. `@Autowired` có cần viết không?

### 7.1. Một constructor thì không cần

Class chỉ có **một constructor** thì Spring tự hiểu phải dùng nó. Các ví dụ từ đầu bài đều không có `@Autowired`. Viết thêm cũng không sai:

```java
@Autowired
public DemoController(Coach coach) {
    this.coach = coach;
}
```

Bạn sẽ gặp kiểu này nhiều trong tài liệu và khóa học, vì trước Spring 4.3 thì bắt buộc phải viết.

### 7.2. Từ hai constructor trở lên thì phải chỉ rõ

```java
// DemoApplication.java
package com.example.demo;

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
class SwimCoach { }

@Component
class Gym {
    Gym() {
        System.out.println("Gọi Gym() rỗng");
    }

    Gym(SwimCoach coach) {
        System.out.println("Gọi Gym(coach)");
    }
}
```

**Kết quả:**

```text
Gọi Gym() rỗng
```

Cẩn thận: có constructor rỗng thì Spring **lặng lẽ dùng constructor rỗng**, không báo gì. `coach` chưa bao giờ được đưa vào. Thêm `@Autowired` vào constructor bạn muốn:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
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
class SwimCoach { }

@Component
class Gym {
    Gym() {
        System.out.println("Gọi Gym() rỗng");
    }

    @Autowired
    Gym(SwimCoach coach) {
        System.out.println("Gọi Gym(coach)");
    }
}
```

**Kết quả:**

```text
Gọi Gym(coach)
```

Còn nếu có hai constructor, **không cái nào rỗng**, không cái nào có `@Autowired`, thì Spring chịu thua:

```java
// DemoApplication.java
package com.example.demo;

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
class SwimCoach { }

@Component
class YogaCoach { }

@Component
class Gym {
    Gym(SwimCoach coach) { }
    Gym(YogaCoach coach) { }
}
```

**Ứng dụng không khởi động được:**

```text
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'gym' defined in file [target/classes/com/example/demo/Gym.class]: Failed to instantiate [com.example.demo.Gym]: No default constructor found
Caused by: org.springframework.beans.BeanInstantiationException: Failed to instantiate [com.example.demo.Gym]: No default constructor found
Caused by: java.lang.NoSuchMethodException: com.example.demo.Gym.<init>()
```

Spring đành tìm constructor rỗng mà không có, nên báo `No default constructor found`.

### 7.3. Lombok `@RequiredArgsConstructor`

Trong dự án thật, bạn sẽ gặp class không có constructor nào mà vẫn chạy:

```java
@Service
@RequiredArgsConstructor
public class GymService {
    private final Coach coach;
    private final MemberRepository memberRepository;
}
```

Lombok **sinh ra constructor** nhận mọi thuộc tính `final` lúc biên dịch. Nên đây vẫn là constructor injection, chỉ là máy gõ hộ. Quên chữ `final` thì thuộc tính đó không có trong constructor và sẽ là `null`.

---

## 8. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Tiêm cả danh sách

Tham số kiểu `List<Coach>` thì Spring gom **mọi bean** kiểu `Coach` vào. Kiểu `Map<String, Coach>` thì khóa là tên bean:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

interface Coach { String dailyWorkout(); }

@Component @Order(2)
class SwimCoach implements Coach { public String dailyWorkout() { return "Bơi"; } }

@Component @Order(1)
class RunningCoach implements Coach { public String dailyWorkout() { return "Chạy"; } }

@Component
class Gym {
    Gym(List<Coach> list, Map<String, Coach> map) {
        System.out.println(list.stream().map(Coach::dailyWorkout).toList());
        System.out.println(map.keySet());
        System.out.println(map.get("swimCoach").dailyWorkout());
    }
}
```

**Kết quả:**

```text
[Chạy, Bơi]
[runningCoach, swimCoach]
Bơi
```

`@Order` quyết định thứ tự trong `List`, số nhỏ đứng trước. `Map` rất hợp để chọn theo yêu cầu của khách lúc đang chạy, thay cho một dãy `if else`.

### 8.2. Phụ thuộc vòng tròn

`Gym` cần `Coach`, `Coach` lại cần `Gym`. Không ai được tạo trước:

```java
// DemoApplication.java
package com.example.demo;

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
class Gym { Gym(Coach coach) { } }

@Component
class Coach { Coach(Gym gym) { } }
```

**Ứng dụng không khởi động được:**

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

The dependencies of some of the beans in the application context form a cycle:

┌─────┐
|  coach defined in file [target/classes/com/example/demo/Coach.class]
↑     ↓
|  gym defined in file [target/classes/com/example/demo/Gym.class]
└─────┘


Action:

Relying upon circular references is discouraged and they are prohibited by default. Update your application to remove the dependency cycle between beans. As a last resort, it may be possible to break the cycle automatically by setting spring.main.allow-circular-references to true.
```

Đây lại là một ưu điểm nữa của constructor: vòng tròn lộ ra ngay. Cách sửa đúng là **tách phần chung** ra class thứ ba, đừng vội bật `allow-circular-references`.

### 8.3. Inject interface hay class cụ thể?

Cả hai đều được. `Gym(SwimCoach coach)` vẫn chạy, nhưng bạn mất khả năng thay người mà không sửa `Gym`. Quy tắc thực tế:

- Có **từ hai cách làm trở lên**, hoặc gọi ra ngoài (gửi mail, thanh toán): dùng interface.
- Chỉ có một cách làm và chưa thấy cách thứ hai, ví dụ `MemberService`: dùng thẳng class, đừng tạo interface cho có.

### 8.4. Class phải `public` không?

Không. Class và constructor để mức mặc định của package vẫn được, như trong các ví dụ ở trên. Riêng `private` thì sao? Spring vẫn gọi được constructor `private` nhờ reflection, nhưng đừng làm vậy.

---

## 9. Đoán kết quả

Tự trả lời trước khi mở đáp án.

### 9.1. In mấy lần?

```java
// DemoApplication.java
package com.example.demo;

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
class SwimCoach {
    SwimCoach() { System.out.println("tạo SwimCoach"); }
}

@Component
class GymA { GymA(SwimCoach coach) { System.out.println("A nhận " + (coach != null)); } }

@Component
class GymB { GymB(SwimCoach coach) { System.out.println("B nhận " + (coach != null)); } }
```


<details>
<summary><b>Xem đáp án</b></summary>


**Kết quả:**

```text
tạo SwimCoach
A nhận true
B nhận true
```

`tạo SwimCoach` chỉ in **một lần**. Hai phòng tập dùng chung một object. Mặc định bean là **singleton**, xem [bài 6](./06-bean-scopes.md).

</details>

### 9.2. Có `null` không?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        Gym mine = new Gym(null);
        System.out.println(mine.coach);
    }
}

@Component
class SwimCoach { public String toString() { return "thầy bơi"; } }

@Component
class Gym {
    final SwimCoach coach;
    Gym(SwimCoach coach) {
        this.coach = coach;
        System.out.println("nhận " + coach);
    }
}
```


<details>
<summary><b>Xem đáp án</b></summary>


**Kết quả:**

```text
nhận thầy bơi
nhận null
null
```

Lần đầu Spring gọi, đưa vào đúng thầy bơi. Lần sau **bạn tự `new`**, Spring không dính gì tới object đó, bạn đưa `null` thì nó là `null`. Đây là lỗi hay gặp: tự `new` một service rồi thắc mắc vì sao phụ thuộc bên trong rỗng.

</details>

### 9.3. Thứ tự nào?

```java
// DemoApplication.java
package com.example.demo;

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
class Alpha { Alpha() { System.out.println("Alpha"); } }

@Component
class Beta { Beta(Gamma gamma) { System.out.println("Beta"); } }

@Component
class Gamma { Gamma() { System.out.println("Gamma"); } }
```


<details>
<summary><b>Xem đáp án</b></summary>


**Kết quả:**

```text
Alpha
Gamma
Beta
```

`Alpha` không phụ thuộc ai, gặp trước thì tạo trước. Tới `Beta` thì phải lo `Gamma` xong đã. Tới lượt `Gamma` thì nó có sẵn rồi, không tạo lại.

</details>

---

## 10. Ví dụ tổng hợp

Ghép lại thành một luồng nhỏ: hội viên đăng ký lớp, hệ thống kiểm tra gói tập, chọn huấn luyện viên theo môn, rồi gửi tin nhắn. Mỗi class một việc, nối với nhau **chỉ bằng constructor**.

```mermaid
flowchart LR
    C[ClassController] --> S[ClassService]
    S --> P[PlanChecker]
    S --> D[CoachDirectory]
    S --> N[Notifier]
    D --> R[RunningCoach]
    D --> W[SwimCoach]
```

```java
// Coach.java
package com.example.demo;

public interface Coach {
    String sport();
    String dailyWorkout();
}
```

```java
// RunningCoach.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class RunningCoach implements Coach {
    @Override public String sport() { return "running"; }
    @Override public String dailyWorkout() { return "Chạy bền 5 km"; }
}
```

```java
// SwimCoach.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class SwimCoach implements Coach {
    @Override public String sport() { return "swimming"; }
    @Override public String dailyWorkout() { return "Bơi ếch 500 m"; }
}
```

```java
// CoachDirectory.java
package com.example.demo;

import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

@Component
public class CoachDirectory {

    private final Map<String, Coach> bySport;

    public CoachDirectory(List<Coach> coaches) {
        this.bySport = coaches.stream().collect(Collectors.toUnmodifiableMap(Coach::sport, c -> c));
    }

    public Coach find(String sport) {
        Coach coach = bySport.get(sport);
        if (coach == null) {
            throw new IllegalArgumentException("Chưa có lớp " + sport);
        }
        return coach;
    }
}
```

`CoachDirectory` nhận danh sách rồi dựng sẵn bảng tra trong constructor. Sau này thêm `YogaCoach`, bạn chỉ thêm **một file**, không sửa file nào khác.

```java
// PlanChecker.java
package com.example.demo;

import org.springframework.stereotype.Component;

import java.util.Set;

@Component
public class PlanChecker {

    private static final Set<String> VIP = Set.of("An", "Bình");

    public boolean canJoin(String member, String sport) {
        return !sport.equals("swimming") || VIP.contains(member);
    }
}
```

```java
// Notifier.java
package com.example.demo;

public interface Notifier {
    void send(String member, String message);
}
```

```java
// ConsoleNotifier.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class ConsoleNotifier implements Notifier {
    @Override
    public void send(String member, String message) {
        System.out.println("Gửi " + member + ": " + message);
    }
}
```

```java
// ClassService.java
package com.example.demo;

import org.springframework.stereotype.Service;

@Service
public class ClassService {

    private final PlanChecker planChecker;
    private final CoachDirectory coachDirectory;
    private final Notifier notifier;

    public ClassService(PlanChecker planChecker, CoachDirectory coachDirectory, Notifier notifier) {
        this.planChecker = planChecker;
        this.coachDirectory = coachDirectory;
        this.notifier = notifier;
    }

    public String join(String member, String sport) {
        if (!planChecker.canJoin(member, sport)) {
            return "Gói của " + member + " chưa có môn " + sport;
        }
        String workout = coachDirectory.find(sport).dailyWorkout();
        notifier.send(member, workout);
        return "Đã đăng ký. Bài đầu tiên: " + workout;
    }
}
```

```java
// ClassController.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ClassController {

    private final ClassService classService;

    public ClassController(ClassService classService) {
        this.classService = classService;
    }

    @PostMapping("/classes/{sport}")
    public String join(@PathVariable String sport, @RequestParam String member) {
        return classService.join(member, sport);
    }

    @ExceptionHandler(IllegalArgumentException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public String notFound(IllegalArgumentException e) {
        return e.getMessage();
    }
}
```

```console
$ curl -X POST "localhost:8080/classes/swimming?member=An"
Đã đăng ký. Bài đầu tiên: Bơi ếch 500 m
$ curl -X POST "localhost:8080/classes/swimming?member=Chi"
Gói của Chi chưa có môn swimming
$ curl -X POST "localhost:8080/classes/running?member=Chi"
Đã đăng ký. Bài đầu tiên: Chạy bền 5 km
$ curl -X POST "localhost:8080/classes/yoga?member=An"
Chưa có lớp yoga
```

**Cửa sổ chạy ứng dụng in ra:**

```text
Gửi An: Bơi ếch 500 m
Gửi Chi: Chạy bền 5 km
```

Thử tưởng tượng viết test cho `ClassService`: chỉ cần `new ClassService(new PlanChecker(), directory, fakeNotifier)`. Không máy chủ, không tin nhắn thật nào bị gửi.

---

## 11. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `required a bean of type 'Coach' that could not be found` | Quên `@Component`, hoặc class nằm ngoài package được quét | Thêm nhãn, xem [bài 2](./02-component-scanning.md) |
| `required a single bean, but 2 were found` | Hai class cùng kiểu đều có nhãn | [Bài 4](./04-qualifier-and-primary.md) |
| `No default constructor found` | Nhiều constructor, không cái nào có `@Autowired` | Giữ một constructor, hoặc thêm `@Autowired` |
| `NullPointerException` ở phụ thuộc | Tự `new` service, hoặc có constructor rỗng nên Spring dùng nhầm | Lấy bean từ Spring, bỏ constructor rỗng |
| `The dependencies of some of the beans form a cycle` | Hai bean cần nhau | Tách phần chung ra class thứ ba |
| IDE báo `no usages` | IDE không thấy lời gọi bằng reflection | Bỏ qua nếu class có nhãn của Spring |
| `Parameter 0 of constructor ... required a bean of type 'java.lang.String'` | Constructor của bean nhận `String`, `int` | Dùng `@Value` hoặc `@ConfigurationProperties` |

---

## 12. Tóm tắt nhanh

- **IoC**: giao việc tạo object cho người khác. **DI**: người đó đưa phụ thuộc vào cho bạn.
- Bốn bước: interface, `@Component`, tham số constructor, chạy.
- Spring gọi `new` hộ bạn, **lúc khởi động**, tạo phụ thuộc trước, dùng reflection.
- `no usages` với class có nhãn Spring là bình thường.
- Chọn constructor vì: dùng được `final`, không có object thiếu đồ, test không cần Spring, lộ class ôm quá nhiều việc.
- Một constructor thì không cần `@Autowired`. Từ hai trở lên thì phải chỉ rõ.
- `List<Coach>` và `Map<String, Coach>` nhận **mọi** bean kiểu `Coach`.

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Quán trà sữa

Viết interface `Tea` có `String name()`, class `MilkTea` trả về "Trà sữa trân châu", và class `Shop` nhận `Tea` qua constructor, in "Quán bán: ..." ngay trong constructor. Kết quả cần có:

```text
Quán bán: Trà sữa trân châu
```

<details>
<summary><b>Gợi ý</b></summary>


`MilkTea` và `Shop` đều cần `@Component`. `Tea` là interface nên không cần nhãn.

</details>

<details>
<summary><b>Lời giải</b></summary>


```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

interface Tea {
    String name();
}

@Component
class MilkTea implements Tea {
    public String name() { return "Trà sữa trân châu"; }
}

@Component
class Shop {
    Shop(Tea tea) {
        System.out.println("Quán bán: " + tea.name());
    }
}
```


Dán nhãn lên class cụ thể, không dán lên interface. Spring cần một class **`new` được**.

</details>

### 13.2. Vừa: Tính tiền có nhiều loại giảm giá

Có interface `Discount` với `int apply(int price)`. Viết `MemberDiscount` (giảm 10%) và `FlatDiscount` (giảm thẳng 20 000). `PriceCalculator` nhận **danh sách** giảm giá và áp dụng lần lượt, phần trăm trước, giảm thẳng sau. Với giá 200 000, kết quả cần có:

```text
200000 qua MemberDiscount
180000 qua FlatDiscount
160000
```

<details>
<summary><b>Gợi ý</b></summary>


Tham số constructor là `List<Discount>`. Thứ tự trong danh sách do `@Order` quyết định.

</details>

<details>
<summary><b>Lời giải</b></summary>


```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println(context.getBean(PriceCalculator.class).total(200_000));
    }
}

interface Discount {
    int apply(int price);
}

@Component @Order(1)
class MemberDiscount implements Discount {
    public int apply(int price) { return price * 90 / 100; }
}

@Component @Order(2)
class FlatDiscount implements Discount {
    public int apply(int price) { return price - 20_000; }
}

@Component
class PriceCalculator {
    private final List<Discount> discounts;

    PriceCalculator(List<Discount> discounts) {
        this.discounts = discounts;
    }

    int total(int price) {
        for (Discount discount : discounts) {
            System.out.println(price + " qua " + discount.getClass().getSimpleName());
            price = discount.apply(price);
        }
        return price;
    }
}
```


Đổi thứ tự `@Order` thì ra 162 000. Khi thứ tự ảnh hưởng tới tiền, hãy luôn ghi `@Order` rõ ràng, đừng trông vào may rủi.

</details>

### 13.3. Khó: Gỡ vòng tròn

`OrderService` gọi `CustomerService.addPoint`, còn `CustomerService` gọi `OrderService.countOrders`. Ứng dụng không khởi động được. Hãy sửa mà **không** dùng `allow-circular-references`, để chạy ra:

```text
Cộng điểm cho An
Cộng điểm cho An
An là khách quen
```

<details>
<summary><b>Gợi ý</b></summary>


Hỏi: hai bên thật ra đang tranh nhau **dữ liệu** gì? `countOrders` chỉ cần số đơn, không cần cả `OrderService`. Đưa số đơn ra một class riêng.

</details>

<details>
<summary><b>Lời giải</b></summary>


```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Repository;
import org.springframework.stereotype.Service;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        OrderService orders = context.getBean(OrderService.class);
        orders.place("An");
        orders.place("An");
        System.out.println(context.getBean(CustomerService.class).rank("An"));
    }
}

@Repository
class OrderCounter {                                   // phần chung được tách ra
    private final Map<String, Integer> counts = new ConcurrentHashMap<>();

    int increase(String customer) { return counts.merge(customer, 1, Integer::sum); }
    int countOf(String customer) { return counts.getOrDefault(customer, 0); }
}

@Service
class CustomerService {
    private final OrderCounter counter;

    CustomerService(OrderCounter counter) { this.counter = counter; }

    void addPoint(String customer) { System.out.println("Cộng điểm cho " + customer); }

    String rank(String customer) {
        return customer + (counter.countOf(customer) >= 2 ? " là khách quen" : " là khách mới");
    }
}

@Service
class OrderService {
    private final OrderCounter counter;
    private final CustomerService customers;

    OrderService(OrderCounter counter, CustomerService customers) {
        this.counter = counter;
        this.customers = customers;
    }

    void place(String customer) {
        counter.increase(customer);
        customers.addPoint(customer);
    }
}
```


Mũi tên giờ chỉ đi một chiều: `OrderService` tới `CustomerService`, cả hai tới `OrderCounter`. Vòng tròn hầu như luôn che giấu một class **chưa được đặt tên**.

</details>

---

## 14. Câu hỏi ôn tập

### IoC và DI

<details>
<summary><b>Câu 1:</b> IoC là gì, nói bằng một câu?</summary>

Giao quyền tạo và quản lý object cho một nơi khác, thay vì class tự `new`. Trong Spring, nơi đó là container.

</details>

<details>
<summary><b>Câu 2:</b> DI khác IoC chỗ nào?</summary>

IoC là ý tưởng, DI là cách làm: đưa phụ thuộc từ ngoài vào qua constructor, setter hoặc field.

</details>

<details>
<summary><b>Câu 3:</b> Spring container làm hai việc chính nào?</summary>

Tạo và quản lý bean, rồi đưa bean này vào bean kia. Ví dụ tạo `SwimCoach` rồi đưa vào `DemoController`.

</details>

<details>
<summary><b>Câu 4:</b> <code>ApplicationContext</code> là gì?</summary>

Interface đại diện cho container. `SpringApplication.run(...)` trả về nó, gọi `getBean` để lấy bean ra xem.

</details>

<details>
<summary><b>Câu 5:</b> Ba kiểu injection, kiểu nào nên dùng mặc định?</summary>

Constructor, setter, field. Mặc định dùng constructor vì phụ thuộc bắt buộc được bảo đảm có mặt.

</details>

### Viết constructor injection

<details>
<summary><b>Câu 6:</b> Các bước viết constructor injection?</summary>

Viết interface, dán `@Component` lên class thực hiện, khai báo tham số constructor, gán vào thuộc tính `private final`.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao dán <code>@Component</code> lên <code>SwimCoach</code> chứ không dán lên interface <code>Coach</code>?</summary>

Spring cần tạo object, mà interface thì không `new` được.

</details>

<details>
<summary><b>Câu 8:</b> Quên <code>@Component</code> thì lúc biên dịch có báo lỗi không?</summary>

Không. Lỗi hiện lúc khởi động: `required a bean of type 'Coach' that could not be found`.

</details>

<details>
<summary><b>Câu 9:</b> Đổi <code>RunningCoach</code> sang <code>SwimCoach</code> thì <code>DemoController</code> phải sửa gì?</summary>

Không sửa gì, vì nó chỉ biết interface `Coach`.

</details>

<details>
<summary><b>Câu 10:</b> Constructor nhận <code>String url</code> thì Spring có tự đưa vào được không?</summary>

Không, vì không có bean kiểu `String`. Dùng `@Value("${app.url}") String url` hoặc `@ConfigurationProperties`.

</details>

### Phía sau

<details>
<summary><b>Câu 11:</b> Spring tạo bean lúc nào?</summary>

Mặc định ngay khi khởi động, trước khi ứng dụng báo `Started`.

</details>

<details>
<summary><b>Câu 12:</b> Spring gọi constructor bằng cách nào khi không có dòng <code>new</code> nào trong code?</summary>

Bằng reflection: tìm class có nhãn, lấy constructor rồi gọi lúc đang chạy.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao IDE báo <code>no usages</code> cho class có <code>@Component</code>?</summary>

IDE chỉ đọc code tĩnh, không thấy lời gọi bằng reflection. Class vẫn được Spring dùng.

</details>

<details>
<summary><b>Câu 14:</b> Khi nào <code>no usages</code> là dấu hiệu đáng lo?</summary>

Khi class không có nhãn nào của Spring, rất có thể bạn quên `@Component`.

</details>

<details>
<summary><b>Câu 15:</b> <code>A</code> cần <code>B</code>, <code>B</code> cần <code>C</code>. Thứ tự tạo?</summary>

`C`, `B`, `A`. Phụ thuộc luôn được tạo trước.

</details>

<details>
<summary><b>Câu 16:</b> Bean của class <code>SwimCoach</code> tên mặc định là gì? Còn <code>PTCoach</code>?</summary>

`swimCoach` và `PTCoach`. Hai chữ đầu đều viết hoa thì Spring giữ nguyên.

</details>

<details>
<summary><b>Câu 17:</b> Hai class cùng cần <code>SwimCoach</code> thì có mấy object <code>SwimCoach</code>?</summary>

Một. Bean mặc định là singleton, mọi nơi dùng chung.

</details>

### Vì sao chọn constructor

<details>
<summary><b>Câu 18:</b> Vì sao <code>final</code> chỉ hợp với constructor injection?</summary>

Thuộc tính `final` phải được gán xong trong constructor. Setter và field injection gán sau đó nên không dùng được.

</details>

<details>
<summary><b>Câu 19:</b> Constructor injection giúp phát hiện lỗi sớm thế nào?</summary>

Thiếu bean thì ứng dụng không khởi động, thay vì `NullPointerException` khi khách đang dùng.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao dễ viết unit test hơn?</summary>

Test chỉ cần `new Gym(fakeCoach)`, không cần khởi động Spring hay dùng reflection.

</details>

<details>
<summary><b>Câu 21:</b> Constructor có 9 tham số nói lên điều gì?</summary>

Class đang ôm nhiều việc. Nên tách ra vài class nhỏ, đừng giấu bằng field injection.

</details>

<details>
<summary><b>Câu 22:</b> <code>private final</code> có lợi gì khi nhiều request chạy cùng lúc?</summary>

Bean được nhiều thread dùng chung. Thuộc tính không đổi được thì không lo thread này sửa làm hỏng thread kia.

</details>

### `@Autowired` và nhiều constructor

<details>
<summary><b>Câu 23:</b> Khi nào không cần viết <code>@Autowired</code> trên constructor?</summary>

Khi class chỉ có một constructor. Có từ Spring 4.3.

</details>

<details>
<summary><b>Câu 24:</b> Class có constructor rỗng và constructor nhận <code>Coach</code>, không cái nào có <code>@Autowired</code>. Spring chọn cái nào?</summary>

Constructor rỗng, và không cảnh báo gì. `coach` sẽ là `null`.

</details>

<details>
<summary><b>Câu 25:</b> Hai constructor đều có tham số, không có <code>@Autowired</code> thì sao?</summary>

Ứng dụng không khởi động, báo `No default constructor found`.

</details>

<details>
<summary><b>Câu 26:</b> <code>@RequiredArgsConstructor</code> của Lombok có phải là constructor injection không?</summary>

Có. Lombok sinh constructor nhận các thuộc tính `final`, Spring dùng constructor đó.

</details>

### Chi tiết

<details>
<summary><b>Câu 27:</b> Tham số <code>List&lt;Coach&gt;</code> nhận được gì?</summary>

Mọi bean kiểu `Coach`, sắp theo `@Order`, số nhỏ đứng trước.

</details>

<details>
<summary><b>Câu 28:</b> <code>Map&lt;String, Coach&gt;</code> thì khóa là gì?</summary>

Tên bean, ví dụ `map.get("swimCoach")`. Hợp để chọn theo yêu cầu lúc đang chạy.

</details>

<details>
<summary><b>Câu 29:</b> Hai bean cần nhau qua constructor thì chuyện gì xảy ra?</summary>

Spring báo `form a cycle` và không khởi động. Nên tách phần chung ra class thứ ba.

</details>

<details>
<summary><b>Câu 30:</b> Tự viết <code>new ClassService(...)</code> trong code chính thì mất gì?</summary>

Object đó nằm ngoài Spring: không ai tiêm phụ thuộc, `@Transactional` và cấu hình cũng không có tác dụng với nó.

</details>

---

| [« Phần căn bản, bài 15: Project hoàn chỉnh](../basics/15-complete-project.md) | [Về đầu trang](#bài-1-tiêm-phụ-thuộc-qua-constructor-constructor-injection) | [Bài 2: Component Scanning »](./02-component-scanning.md) |
| :--- | :---: | ---: |
