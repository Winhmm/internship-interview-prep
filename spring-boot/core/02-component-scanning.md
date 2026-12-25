# Bài 2: Spring tìm bean ở đâu? (Component Scanning)

> **Spring Boot · Core · Bài 2/11**
>
> Bạn dán `@Component` lên class, và nó thành bean. Nhưng Spring **biết tìm class đó ở đâu**? Bài này trả lời câu hỏi ấy, cùng với lỗi mà gần như ai học Spring Boot cũng gặp một lần: "Mình đã dán nhãn rồi mà sao nó báo không tìm thấy?"

**Sau bài này bạn sẽ nắm được:**

- [x] Kể được `@SpringBootApplication` gồm ba nhãn nào
- [x] Chỉ ra ngay package nào được quét, package nào không
- [x] Dùng `scanBasePackages` và biết cái bẫy đi kèm
- [x] Phân biệt `@Component`, `@Service`, `@Repository`, `@Controller`
- [x] Loại bớt hoặc kéo thêm một class cụ thể

**Bản đồ bài học:**

```mermaid
mindmap
  root((Component Scanning))
    Mặc định
      Package của main
      Mọi package con
    Ra ngoài vùng quét
      Báo thiếu bean
      Chuyển vào trong
      scanBasePackages
      Import
    Nhãn
      Component
      Service
      Repository
      Controller
      Tự tạo nhãn
    Lọc
      excludeFilters
      Trùng tên bean
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Vẽ cây thư mục ra giấy, khoanh vùng từ `DemoApplication` trở xuống. Class nằm trong vùng khoanh thì được thấy.
> 2. Khi dạy, **cố tình gây lỗi** ở mục 3 cho cả lớp xem trước, rồi mới giải thích. Lỗi nhìn thấy tận mắt thì nhớ lâu.
> 3. Khi gặp lỗi thiếu bean, tập hỏi đúng thứ tự: có nhãn chưa, nằm trong vùng quét chưa, có bị lọc không.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Constructor Injection](./01-constructor-injection.md), [Package và Maven](../../java-core/basics/08-packages-and-maven.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [@SpringBootApplication gồm những gì?](#1-springbootapplication-gồm-những-gì)
2. [Vùng quét mặc định](#2-vùng-quét-mặc-định)
3. [Tự tay gây ra lỗi](#3-tự-tay-gây-ra-lỗi)
4. [Mở rộng vùng quét](#4-mở-rộng-vùng-quét)
5. [@Component, @Service, @Repository, @Controller khác gì nhau?](#5-component-service-repository-controller-khác-gì-nhau)
6. [Loại bớt khi quét](#6-loại-bớt-khi-quét)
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

FitZone có một tòa nhà. Đầu tháng, chị quản lý đi **điểm danh** nhân viên để ghi vào sổ.

Cách chị làm rất đơn giản: đứng ở **cửa phòng mình**, đi qua phòng đó, rồi vào **mọi phòng nằm bên trong**. Ai **đeo thẻ tên** thì ghi vào sổ. Ai không đeo thẻ, chị coi như khách, đi qua.

Hôm đó anh Tú, huấn luyện viên mới, đeo thẻ đàng hoàng nhưng lại ngồi ở **tòa nhà bên cạnh**. Chị quản lý không sang đó. Kết quả: khách hỏi anh Tú, lễ tân lật sổ và nói "không có ai tên như vậy".

Anh Tú không sai, thẻ cũng không sai. Chỉ là **chị quản lý không đi tới chỗ anh ngồi**. Có hai cách sửa: anh dọn về tòa nhà chính, hoặc dặn chị lần sau ghé thêm tòa bên kia.

![Chị quản lý điểm danh từ phòng mình trở vào trong, anh Tú ngồi ở tòa nhà bên cạnh nên không có tên trong sổ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/02-story.png)

Đối chiếu sang Spring:

- Phòng của chị quản lý là **package chứa `DemoApplication`**. Các phòng bên trong là **package con**.
- Thẻ tên là **`@Component`** và họ hàng của nó.
- Ngồi ở tòa bên cạnh là **package nằm ngoài** package gốc.
- Dặn chị ghé thêm là **`scanBasePackages`**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Component scanning** | Quá trình Spring dò các package để tìm class có nhãn | Đi điểm danh |
| **Base package** | Package bắt đầu dò, dò cả mọi package con | Phòng của chị quản lý |
| **Classpath** | Tập hợp mọi class chương trình nhìn thấy | Cả khu phố |
| **Stereotype** | Nhãn cho biết vai trò của class: `@Service`, `@Repository`... | Thẻ tên có ghi chức danh |
| **Auto-configuration** | Spring Boot tự tạo sẵn bean dựa trên thư viện có mặt | Dịch vụ điện nước tòa nhà tự lắp sẵn |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 5 | Đặt class đúng chỗ, tự sửa lỗi thiếu bean |
| **Lần hai** | 4, 6 | Quét thêm package khác, tự tạo nhãn, loại bớt class |
| **Khi ôn phỏng vấn** | 7 | Trả lời câu hỏi về `@Import`, trùng tên bean, package mặc định |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. `@SpringBootApplication` gồm những gì?

Mọi project Spring Boot đều bắt đầu bằng class này:

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

`@SpringBootApplication` là **ba nhãn gộp làm một**:

| Nhãn bên trong | Việc nó làm |
| :--- | :--- |
| `@EnableAutoConfiguration` | Bật phần tự cấu hình: có Tomcat trong thư viện thì tạo máy chủ, có driver MySQL thì tạo kết nối |
| `@ComponentScan` | Đi điểm danh class có nhãn, **bắt đầu từ package của chính class này** |
| `@SpringBootConfiguration` | Cho phép khai báo thêm bean bằng `@Bean` trong class này. Bản chất là `@Configuration` |

Dòng `SpringApplication.run(DemoApplication.class, args)` làm ba việc theo thứ tự: tạo container, quét và tạo mọi bean, rồi khởi động máy chủ web nếu có.

![SpringBootApplication tách ra thành ba nhãn, mỗi nhãn một việc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/02-three-in-one.png)

---

## 2. Vùng quét mặc định

Quy tắc chỉ có một câu: **package chứa `DemoApplication` và mọi package con của nó.**

```text
src/main/java
└── com
    └── example
        ├── demo                         <- DemoApplication ở đây, quét từ đây
        │   ├── DemoApplication.java
        │   ├── coach
        │   │   ├── Coach.java
        │   │   └── SwimCoach.java       <- thấy
        │   └── web
        │       └── DemoController.java   <- thấy
        └── util
            └── StretchCoach.java        <- KHÔNG thấy, nằm ngoài demo
```

Thử ngay với ba package:

```java
// coach/Coach.java
package com.example.demo.coach;

public interface Coach {
    String dailyWorkout();
}
```

```java
// coach/SwimCoach.java
package com.example.demo.coach;

import org.springframework.stereotype.Component;

@Component
public class SwimCoach implements Coach {
    @Override
    public String dailyWorkout() {
        return "Bơi ếch 500 m";
    }
}
```

```java
// web/DemoController.java
package com.example.demo.web;

import com.example.demo.coach.Coach;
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

```console
$ curl localhost:8080/workout
Bơi ếch 500 m
```

Không phải khai báo gì thêm, vì `coach` và `web` đều nằm **trong** `com.example.demo`.

> [!TIP]
> Vì vậy hãy luôn đặt `DemoApplication` ở **package gốc**, cao hơn mọi package khác của dự án. Đây là cách chính Spring Boot khuyên dùng. Làm đúng điều này thì bạn gần như không bao giờ phải đụng tới `scanBasePackages`.

---

## 3. Tự tay gây ra lỗi

Giờ xóa `SwimCoach` và để `StretchCoach` ở `com.example.util`, tức là **tòa nhà bên cạnh**:

```java
// com/example/util/StretchCoach.java
package com.example.util;

import com.example.demo.coach.Coach;
import org.springframework.stereotype.Component;

@Component
public class StretchCoach implements Coach {
    @Override
    public String dailyWorkout() {
        return "Giãn cơ 10 phút";
    }
}
```

**Ứng dụng không khởi động được:**

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

Parameter 0 of constructor in com.example.demo.web.DemoController required a bean of type 'com.example.demo.coach.Coach' that could not be found.


Action:

Consider defining a bean of type 'com.example.demo.coach.Coach' in your configuration.
```

Điều gây khó chịu là class **có nhãn đầy đủ**, biên dịch không lỗi, IDE không gạch đỏ. Spring chỉ nói "không tìm thấy", chứ không nói "có đấy nhưng nằm sai chỗ".

Khi gặp lỗi `could not be found`, kiểm tra theo thứ tự này:

```mermaid
flowchart TD
    A[could not be found] --> B{Class có nhãn chưa?}
    B -->|Chưa| B1[Thêm @Component hoặc @Service]
    B -->|Rồi| C{Nằm trong package của DemoApplication?}
    C -->|Không| C1[Chuyển vào trong, hoặc mở rộng vùng quét]
    C -->|Có| D{Có điều kiện hay bộ lọc?}
    D -->|Có| D1[Xem @Profile, @ConditionalOn..., excludeFilters]
    D -->|Không| E[Kiểm tra lại kiểu: class có implements đúng interface?]
```

---

## 4. Mở rộng vùng quét

### 4.1. `scanBasePackages`

Khi thật sự không chuyển class được (ví dụ module dùng chung của công ty), hãy chỉ thêm chỗ cần quét:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication(scanBasePackages = {"com.example.demo", "com.example.util"})
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

```console
$ curl localhost:8080/workout
Giãn cơ 10 phút
```

### 4.2. Cái bẫy: khai báo rồi thì mặc định biến mất

Nhiều bạn chỉ ghi package **mới**, nghĩ rằng package cũ vẫn được quét:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication(scanBasePackages = "com.example.util")
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

```console
$ curl localhost:8080/workout
{"timestamp":"2026-12-25T19:47:46.778Z","status":404,"error":"Not Found","path":"/workout"}
```

Lần này ứng dụng **khởi động bình thường**, nhưng gọi thì `404`. `DemoController` nằm ở `com.example.demo.web`, giờ không ai quét tới nữa, nên địa chỉ `/workout` không tồn tại. Kiểu lỗi im lặng này khó tìm hơn hẳn lỗi ở mục 3.

> [!WARNING]
> `scanBasePackages` **thay thế** vùng mặc định chứ không cộng thêm. Phải liệt kê cả package của chính bạn.

### 4.3. Viết cho an toàn khi đổi tên package

Chuỗi `"com.example.util"` gõ sai một chữ cũng không ai báo. Dùng `scanBasePackageClasses` thì chỉ vào **một class** trong package đó, IDE sẽ tự sửa khi bạn đổi tên:

```java
@SpringBootApplication(scanBasePackageClasses = {DemoApplication.class, StretchCoach.class})
```

### 4.4. Nên dùng cách nào?

| Tình huống | Nên làm |
| :--- | :--- |
| Class của chính dự án nằm sai chỗ | **Chuyển nó vào trong** package gốc. Gần như luôn là câu trả lời đúng |
| Dự án nhiều module, package anh em với nhau | Đặt `DemoApplication` ở package cha chung, ví dụ `com.example` |
| Module dùng chung không sửa được | `scanBasePackages` hoặc `@Import` (mục 7.1) |
| Thư viện viết cho nhiều dự án dùng | Tự viết auto-configuration, xem [bài 10](./10-custom-starter.md) |

---

## 5. `@Component`, `@Service`, `@Repository`, `@Controller` khác gì nhau?

Mở mã nguồn của `@Service` ra, bạn sẽ thấy nó **chính là** `@Component` được đặt tên khác:

```java
@Component
public @interface Service {
    String value() default "";
}
```

Với việc quét, bốn nhãn như nhau. Khác ở **ý nghĩa** và vài khả năng cộng thêm:

| Nhãn | Dán lên class nào | Được cộng thêm gì |
| :--- | :--- | :--- |
| `@Component` | Class không thuộc ba loại dưới: tiện ích, bộ gửi tin | Không có gì thêm |
| `@Service` | Lớp nghiệp vụ | Không có gì thêm, chỉ để người đọc hiểu vai trò |
| `@Repository` | Lớp làm việc với database | Lỗi của database được đổi sang nhóm `DataAccessException` |
| `@Controller` | Lớp nhận request, trả về trang HTML | Được dò `@GetMapping`, `@PostMapping`... |
| `@RestController` | Như trên, nhưng trả về dữ liệu | `@Controller` cộng `@ResponseBody` |
| `@Configuration` | Class khai báo bean bằng `@Bean` | Các `@Bean` gọi nhau vẫn ra cùng một object, xem [bài 8](./08-java-config.md) |

![Các nhãn Service, Repository, Controller đều là Component có thêm chức danh](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/02-stereotypes.png)

Dán `@Component` lên controller thì sao? Class vẫn là bean, nhưng các `@GetMapping` bên trong **không hoạt động**. Đó là lý do nên dùng đúng nhãn.

### 5.1. Tự tạo nhãn của mình

Vì nhãn có thể chứa nhãn, bạn tự làm được một cái. Ví dụ `@CoachBean` dành cho huấn luyện viên:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println(context.getBeansWithAnnotation(CoachBean.class).keySet());
    }
}

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Component
@interface CoachBean { }

@CoachBean
class SwimCoach { }

@CoachBean
class YogaCoach { }

@Component
class FrontDesk { }
```

**Kết quả:**

```text
[swimCoach, yogaCoach]
```

`@CoachBean` mang `@Component` bên trong nên hai class được quét. Ngoài ra bạn còn lấy ra được đúng nhóm huấn luyện viên.

---

## 6. Loại bớt khi quét

### 6.1. `excludeFilters`

Muốn bỏ qua một class có nhãn mà không sửa được file đó, dùng bộ lọc. Lúc này viết `@ComponentScan` riêng:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.FilterType;
import org.springframework.stereotype.Component;

@SpringBootApplication
@ComponentScan(excludeFilters = @ComponentScan.Filter(
        type = FilterType.ASSIGNABLE_TYPE, classes = OldCoach.class))
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println("NewCoach: " + context.containsBean("newCoach"));
        System.out.println("OldCoach: " + context.containsBean("oldCoach"));
    }
}

@Component
class NewCoach { }

@Component
class OldCoach { }
```

**Kết quả:**

```text
NewCoach: true
OldCoach: false
```

| `FilterType` | Lọc theo |
| :--- | :--- |
| `ANNOTATION` | Class có nhãn nào đó |
| `ASSIGNABLE_TYPE` | Đúng class đó hoặc class con của nó |
| `REGEX` | Tên đầy đủ khớp biểu thức chính quy |
| `ASPECTJ` | Mẫu kiểu AspectJ, ví dụ `com.example..*Old*` |
| `CUSTOM` | Tự viết class lọc |

### 6.2. Cách thường dùng hơn

Trong dự án thật, bộ lọc khá hiếm. Muốn bật tắt bean theo hoàn cảnh, người ta dùng:

- `@Profile("dev")`: chỉ có khi chạy ở môi trường `dev`. Xem [bài cấu hình và profile](../basics/08-configuration-and-profiles.md).
- `@ConditionalOnProperty`: chỉ có khi một dòng cấu hình bật lên. Xem [bài 10](./10-custom-starter.md).

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. `@Import`: gọi đích danh

Không quét cả package mà chỉ muốn đúng một class, dùng `@Import`. Class được import **không cần nhãn gì cả**:

```java
// com/example/util/StretchCoach.java
package com.example.util;

public class StretchCoach {
    public String dailyWorkout() { return "Giãn cơ 10 phút"; }
}
```

```java
// DemoApplication.java
package com.example.demo;

import com.example.util.StretchCoach;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Import;

@SpringBootApplication
@Import(StretchCoach.class)
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println(context.getBean(StretchCoach.class).dailyWorkout());
    }
}
```

**Kết quả:**

```text
Giãn cơ 10 phút
```

`@Import` rõ ràng hơn `scanBasePackages`: nhìn vào là biết chính xác cái gì được kéo vào. Các nhãn dạng `@EnableScheduling`, `@EnableCaching` bên trong đều dùng `@Import`.

### 7.2. Hai class trùng tên ở hai package

`com.example.demo.a.Coach` và `com.example.demo.b.Coach` là hai class hợp lệ của Java. Nhưng tên bean mặc định của cả hai đều là `coach`:

```java
// a/Coach.java
package com.example.demo.a;

import org.springframework.stereotype.Component;

@Component
public class Coach { }
```

```java
// b/Coach.java
package com.example.demo.b;

import org.springframework.stereotype.Component;

@Component
public class Coach { }
```

**Ứng dụng không khởi động được:**

```text
org.springframework.beans.factory.BeanDefinitionStoreException: Failed to parse configuration class [com.example.demo.DemoApplication]
Caused by: org.springframework.context.annotation.ConflictingBeanDefinitionException: Annotation-specified bean name 'coach' for bean class [com.example.demo.b.Coach] conflicts with existing, non-compatible bean definition of same name and class [com.example.demo.a.Coach]
```

Sửa bằng cách đặt tên riêng: `@Component("bCoach")`, hoặc tốt hơn là đổi tên class.

### 7.3. Để `DemoApplication` không có package thì sao?

Đừng làm vậy. Không có dòng `package` nghĩa là class nằm ở **package mặc định**, và vùng quét trở thành **toàn bộ classpath**, kể cả hàng nghìn class của thư viện. Spring Boot in cảnh báo và rất hay hỏng lúc khởi động.

### 7.4. Quét có chậm không?

Spring **không nạp** từng class để xem nhãn. Nó đọc thẳng nội dung file `.class`, tìm phần ghi nhãn, nên rất nhanh. Vùng quét vài trăm class chỉ mất một phần nhỏ của giây. Ứng dụng khởi động chậm thường do việc khác: kết nối database, tạo bảng, nạp nhiều thư viện.

### 7.5. Entity và repository có theo vùng quét này không?

Có, nhưng bằng **cơ chế riêng**. Spring Boot lấy cùng package gốc để tìm `@Entity` và interface repository. Điểm hay bị hỏi: `scanBasePackages` **không** kéo theo hai thứ đó. Nếu entity nằm ngoài package gốc thì phải thêm `@EntityScan`, còn repository thì thêm `@EnableJpaRepositories`.

---

## 8. Đoán kết quả

### 8.1. Có bao nhiêu bean huấn luyện viên?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println(context.getBeansOfType(Coach.class).keySet());
    }
}

interface Coach { }

@Component
class SwimCoach implements Coach { }

class YogaCoach implements Coach { }

@Component
abstract class BaseCoach implements Coach { }

@Service
class RunningCoach extends BaseCoach { }
```


<details>
<summary><b>Xem đáp án</b></summary>


**Kết quả:**

```text
[runningCoach, swimCoach]
```

`YogaCoach` không có nhãn. `BaseCoach` có nhãn nhưng là `abstract`, không tạo object được nên Spring bỏ qua. `RunningCoach` dùng `@Service` vẫn được quét.

</details>

### 8.2. Class con có được thừa hưởng nhãn không?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println(context.containsBean("swimCoach"));
        System.out.println(context.containsBean("kidSwimCoach"));
    }
}

@Component
class SwimCoach { }

class KidSwimCoach extends SwimCoach { }
```


<details>
<summary><b>Xem đáp án</b></summary>


**Kết quả:**

```text
true
false
```

`@Component` **không truyền** xuống class con. Mỗi class muốn thành bean phải tự có nhãn.

</details>

### 8.3. Class lồng nhau

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        for (String name : context.getBeanDefinitionNames()) {
            if (name.toLowerCase().contains("coach")) System.out.println(name);
        }
    }
}

class Team {

    @Component
    static class SwimCoach { }

    @Component
    class YogaCoach { }
}
```


<details>
<summary><b>Xem đáp án</b></summary>


**Kết quả:**

```text
team.SwimCoach
```

Class lồng `static` được quét, tên bean có kèm tên class ngoài. Class lồng **không** `static` thì không, vì muốn tạo nó phải có object của class ngoài trước.

</details>

---

## 9. Ví dụ tổng hợp

Một dự án nhỏ chia package theo **chức năng**, cách sắp xếp được dùng nhiều trong dự án thật. Mỗi chức năng một thư mục, chỉ cái gì cần dùng chung mới để `public`.

```text
com.example.demo
├── DemoApplication.java
├── coach
│   ├── Coach.java
│   ├── CoachService.java
│   ├── RunningCoach.java        (không public, chỉ dùng trong package coach)
│   └── SwimCoach.java           (không public)
└── booking
    ├── BookingController.java
    └── BookingService.java
```

```java
// coach/Coach.java
package com.example.demo.coach;

interface Coach {
    String name();
}
```

```java
// coach/RunningCoach.java
package com.example.demo.coach;

import org.springframework.stereotype.Component;

@Component
class RunningCoach implements Coach {
    public String name() { return "Tú (chạy bộ)"; }
}
```

```java
// coach/SwimCoach.java
package com.example.demo.coach;

import org.springframework.stereotype.Component;

@Component
class SwimCoach implements Coach {
    public String name() { return "Hà (bơi)"; }
}
```

```java
// coach/CoachService.java
package com.example.demo.coach;

import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class CoachService {

    private final List<Coach> coaches;

    CoachService(List<Coach> coaches) {
        this.coaches = coaches;
    }

    public List<String> names() {
        return coaches.stream().map(Coach::name).toList();
    }
}
```

```java
// booking/BookingService.java
package com.example.demo.booking;

import com.example.demo.coach.CoachService;
import org.springframework.stereotype.Service;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@Service
class BookingService {

    private final CoachService coachService;
    private final Map<String, String> bookings = new ConcurrentHashMap<>();

    BookingService(CoachService coachService) {
        this.coachService = coachService;
    }

    String book(String member, int number) {
        String coach = coachService.names().get(number - 1);
        String old = bookings.putIfAbsent(coach, member);
        return old == null ? member + " đã đặt " + coach : coach + " đã có người đặt";
    }
}
```

```java
// booking/BookingController.java
package com.example.demo.booking;

import com.example.demo.coach.CoachService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
class BookingController {

    private final CoachService coachService;
    private final BookingService bookingService;

    BookingController(CoachService coachService, BookingService bookingService) {
        this.coachService = coachService;
        this.bookingService = bookingService;
    }

    @GetMapping("/coaches")
    List<String> coaches() {
        return coachService.names();
    }

    @PostMapping("/coaches/{number}/bookings")
    String book(@PathVariable int number, @RequestParam String member) {
        return bookingService.book(member, number);
    }
}
```

```console
$ curl localhost:8080/coaches
["Tú (chạy bộ)","Hà (bơi)"]
$ curl -X POST "localhost:8080/coaches/2/bookings?member=An"
An đã đặt Hà (bơi)
$ curl -X POST "localhost:8080/coaches/2/bookings?member=Chi"
Hà (bơi) đã có người đặt
```

Class để mức mặc định của package vẫn được quét và tiêm bình thường. Nhờ vậy `booking` **không thể** dùng thẳng `SwimCoach`, chỉ đi qua cửa chính là `CoachService`. Trình biên dịch giữ hộ ranh giới cho bạn.

---

## 10. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Có nhãn rồi mà vẫn `could not be found` | Class nằm ngoài package của `DemoApplication` | Chuyển vào trong |
| Khởi động bình thường nhưng mọi địa chỉ đều `404` | `scanBasePackages` thiếu package của controller, hoặc `DemoApplication` nằm trong package con như `com.example.demo.config` | Liệt kê đủ, hoặc đưa `DemoApplication` lên package gốc |
| `404` dù controller đã là bean | Dán `@Component` thay vì `@RestController` | Dùng đúng nhãn |
| `ConflictingBeanDefinitionException` | Hai class trùng tên ở hai package | Đặt tên bean riêng |
| `Not a managed type: class ...` | Entity nằm ngoài vùng quét của JPA | Chuyển vào trong, hoặc `@EntityScan` |
| Cảnh báo `Your ApplicationContext is unlikely to start due to a @ComponentScan of the default package` | `DemoApplication` không có dòng `package` | Đặt nó vào một package |

---

## 11. Tóm tắt nhanh

- `@SpringBootApplication` = `@EnableAutoConfiguration` + `@ComponentScan` + `@SpringBootConfiguration`.
- Vùng quét mặc định: package của `DemoApplication` **và mọi package con**.
- Để `DemoApplication` ở package gốc là tránh được gần hết rắc rối.
- `scanBasePackages` **thay thế** vùng mặc định, phải ghi cả package của mình.
- `@Service`, `@Repository`, `@Controller` đều là `@Component` kèm chức danh. `@Repository` và `@Controller` có thêm khả năng riêng.
- `@Import` kéo vào đúng một class, class đó không cần nhãn.
- Nhãn không truyền xuống class con. Class `abstract` và interface không thành bean.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Ai được điểm danh?

`DemoApplication` ở `com.shop.app`. Những class sau, class nào thành bean?

1. `com.shop.app.order.OrderService` có `@Service`
2. `com.shop.common.PriceFormatter` có `@Component`
3. `com.shop.app.CartService` không có nhãn
4. `com.shop.application.MailSender` có `@Component`
5. `com.shop.app.order.internal.OrderIdMaker` có `@Component`

<details>
<summary><b>Xem đáp án</b></summary>


Class **1** và **5**.

- Số 2 nằm ở `com.shop.common`, không phải con của `com.shop.app`.
- Số 3 không có nhãn.
- Số 4 là bẫy: `com.shop.application` **bắt đầu bằng** chữ `com.shop.app` nhưng là một package khác hẳn, không phải package con.

</details>

### 12.2. Vừa: Kéo một package dùng chung

Có class `com.example.common.VatCalculator` mang `@Component`, phương thức `int withVat(int price)` cộng thêm 8%. Hãy làm cho `DemoApplication` ở `com.example.demo` dùng được nó, mà vẫn giữ nguyên vùng quét cũ. In giá 100 000 sau thuế:

```text
Sau thuế: 108000
```

<details>
<summary><b>Gợi ý</b></summary>


Có hai cách: `scanBasePackages` ghi **hai** package, hoặc `@Import` đúng một class. Cách nào ít rủi ro hơn?

</details>

<details>
<summary><b>Lời giải</b></summary>


```java
// com/example/common/VatCalculator.java
package com.example.common;

import org.springframework.stereotype.Component;

@Component
public class VatCalculator {
    public int withVat(int price) {
        return price * 108 / 100;
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import com.example.common.VatCalculator;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Import;

@SpringBootApplication
@Import(VatCalculator.class)
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

```java
// Shop.java
package com.example.demo;

import com.example.common.VatCalculator;
import org.springframework.stereotype.Component;

@Component
public class Shop {
    public Shop(VatCalculator vat) {
        System.out.println("Sau thuế: " + vat.withVat(100_000));
    }
}
```


`@Import` không đụng gì tới vùng quét mặc định, nên không dính bẫy ở mục 4.2. Khi cần nhiều class trong package đó thì mới tính tới `scanBasePackages`.

</details>

### 12.3. Khó: Nhãn riêng để đăng ký lệnh

Làm một chương trình nhận lệnh dạng chữ. Mỗi lệnh là một class có nhãn `@Command("tên")`. Class `CommandCenter` tự gom mọi lệnh và chạy theo tên. Kết quả khi gọi lần lượt `hello`, `time`, `dance`:

```text
Xin chào
Mở cửa 6:00 đến 22:00
Không có lệnh dance
```

<details>
<summary><b>Gợi ý</b></summary>


- `@Command` chứa `@Component` và một thuộc tính `value`.
- Muốn `value` của `@Command` thành tên bean, dùng `@AliasFor(annotation = Component.class)`.
- `CommandCenter` nhận `Map<String, Runnable>`.

</details>

<details>
<summary><b>Lời giải</b></summary>


```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.core.annotation.AliasFor;
import org.springframework.stereotype.Component;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.util.List;
import java.util.Map;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        CommandCenter center = SpringApplication.run(DemoApplication.class, args).getBean(CommandCenter.class);
        for (String name : List.of("hello", "time", "dance")) {
            center.execute(name);
        }
    }
}

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Component
@interface Command {
    @AliasFor(annotation = Component.class)
    String value();
}

@Command("hello")
class HelloCommand implements Runnable {
    public void run() { System.out.println("Xin chào"); }
}

@Command("time")
class OpenTimeCommand implements Runnable {
    public void run() { System.out.println("Mở cửa 6:00 đến 22:00"); }
}

@Component
class CommandCenter {
    private final Map<String, Runnable> commands;

    CommandCenter(Map<String, Runnable> commands) {
        this.commands = commands;
    }

    void execute(String name) {
        commands.getOrDefault(name, () -> System.out.println("Không có lệnh " + name)).run();
    }
}
```


Thêm lệnh mới chỉ cần thêm một class. `@AliasFor` nối thuộc tính của nhãn bạn tạo sang thuộc tính của nhãn bên trong, chính Spring cũng dùng cách này cho `@Service`, `@GetMapping`.

</details>

---

## 13. Câu hỏi ôn tập

### Vùng quét

<details>
<summary><b>Câu 1:</b> Component scanning là gì?</summary>

Việc Spring dò các package để tìm class có nhãn như `@Component`, rồi tạo bean từ chúng.

</details>

<details>
<summary><b>Câu 2:</b> <code>@SpringBootApplication</code> gồm ba nhãn nào?</summary>

`@EnableAutoConfiguration`, `@ComponentScan` và `@SpringBootConfiguration`.

</details>

<details>
<summary><b>Câu 3:</b> Mặc định Spring Boot quét từ đâu?</summary>

Từ package của class có `@SpringBootApplication` và mọi package con.

</details>

<details>
<summary><b>Câu 4:</b> <code>DemoApplication</code> ở <code>com.example.demo</code>. Class ở <code>com.example.util</code> có được quét không?</summary>

Không, vì đó là package anh em chứ không phải package con.

</details>

<details>
<summary><b>Câu 5:</b> <code>com.shop.application</code> có phải package con của <code>com.shop.app</code> không?</summary>

Không. Package con của nó phải có dạng `com.shop.app.xxx`.

</details>

<details>
<summary><b>Câu 6:</b> Nên đặt <code>DemoApplication</code> ở đâu?</summary>

Ở package gốc của dự án, cao hơn mọi package khác, để vùng quét mặc định bao hết.

</details>

### Lỗi và cách sửa

<details>
<summary><b>Câu 7:</b> Class có <code>@Component</code> mà vẫn báo <code>could not be found</code>. Kiểm tra gì đầu tiên?</summary>

Class có nằm trong package của `DemoApplication` hoặc package con không.

</details>

<details>
<summary><b>Câu 8:</b> <code>scanBasePackages = "com.example.util"</code> gây ra chuyện gì với các class ở <code>com.example.demo</code>?</summary>

Chúng không được quét nữa, vì khai báo này thay thế vùng mặc định.

</details>

<details>
<summary><b>Câu 9:</b> Ứng dụng khởi động êm nhưng mọi địa chỉ đều trả <code>404</code>. Nghi gì?</summary>

Controller không được quét, ví dụ `DemoApplication` bị đặt trong package `config`.

</details>

<details>
<summary><b>Câu 10:</b> <code>scanBasePackageClasses</code> hơn <code>scanBasePackages</code> chỗ nào?</summary>

Chỉ vào class thật nên gõ sai là lỗi biên dịch, và IDE tự sửa khi đổi tên package.

</details>

<details>
<summary><b>Câu 11:</b> Để class chính ở package mặc định thì có hại gì?</summary>

Vùng quét thành toàn bộ classpath, rất chậm và hay hỏng. Spring Boot cũng in cảnh báo.

</details>

<details>
<summary><b>Câu 12:</b> Hai class cùng tên <code>Coach</code> ở hai package đều có <code>@Component</code> thì sao?</summary>

Trùng tên bean `coach`, Spring báo `ConflictingBeanDefinitionException`. Đặt tên riêng bằng `@Component("bCoach")`.

</details>

<details>
<summary><b>Câu 13:</b> <code>scanBasePackages</code> có kéo theo <code>@Entity</code> ở package khác không?</summary>

Không. Entity cần `@EntityScan`, repository cần `@EnableJpaRepositories`.

</details>

### Các nhãn

<details>
<summary><b>Câu 14:</b> <code>@Service</code> khác <code>@Component</code> ở điểm nào?</summary>

Về việc quét thì giống hệt. `@Service` cho người đọc biết đây là lớp nghiệp vụ.

</details>

<details>
<summary><b>Câu 15:</b> <code>@Repository</code> có thêm khả năng gì?</summary>

Lỗi riêng của database được đổi thành nhóm `DataAccessException` của Spring.

</details>

<details>
<summary><b>Câu 16:</b> <code>@RestController</code> bằng những nhãn nào?</summary>

`@Controller` cộng `@ResponseBody`.

</details>

<details>
<summary><b>Câu 17:</b> Dán <code>@Component</code> lên class có <code>@GetMapping</code> thì sao?</summary>

Class thành bean nhưng địa chỉ không hoạt động, vì Spring MVC chỉ dò trong class có `@Controller`.

</details>

<details>
<summary><b>Câu 18:</b> Có tự tạo được nhãn quét của riêng mình không?</summary>

Có. Viết annotation chứa `@Component`, ví dụ `@CoachBean`, với `@Retention(RUNTIME)`.

</details>

<details>
<summary><b>Câu 19:</b> <code>@AliasFor</code> dùng để làm gì trong nhãn tự tạo?</summary>

Nối thuộc tính của nhãn mình với thuộc tính của nhãn bên trong, ví dụ truyền tên bean cho `@Component`.

</details>

### Class nào thành bean

<details>
<summary><b>Câu 20:</b> Interface có <code>@Component</code> có thành bean không?</summary>

Không, Spring không tạo object từ interface được.

</details>

<details>
<summary><b>Câu 21:</b> Class <code>abstract</code> có <code>@Component</code> thì sao?</summary>

Bị bỏ qua khi quét. Class con cụ thể có nhãn riêng mới thành bean.

</details>

<details>
<summary><b>Câu 22:</b> Class con có thừa hưởng <code>@Component</code> của class cha không?</summary>

Không. Class con phải tự có nhãn.

</details>

<details>
<summary><b>Câu 23:</b> Class lồng <code>static</code> có <code>@Component</code> được quét không?</summary>

Có. Class lồng không `static` thì không.

</details>

<details>
<summary><b>Câu 24:</b> Class không <code>public</code> có thành bean được không?</summary>

Được. Nhờ vậy có thể giấu class bên trong package mà vẫn tiêm bình thường.

</details>

### Lọc và kéo thêm

<details>
<summary><b>Câu 25:</b> <code>@Import(StretchCoach.class)</code> có cần <code>StretchCoach</code> mang nhãn không?</summary>

Không. Import đích danh là đủ để thành bean.

</details>

<details>
<summary><b>Câu 26:</b> Khi nào nên dùng <code>@Import</code> thay <code>scanBasePackages</code>?</summary>

Khi chỉ cần một vài class cụ thể ở package khác, để không làm mất vùng quét mặc định.

</details>

<details>
<summary><b>Câu 27:</b> <code>excludeFilters</code> dùng để làm gì?</summary>

Bỏ qua một số class dù chúng có nhãn, ví dụ lọc theo kiểu `ASSIGNABLE_TYPE`.

</details>

<details>
<summary><b>Câu 28:</b> Muốn bean chỉ có ở môi trường <code>dev</code> thì dùng gì, có cần bộ lọc không?</summary>

Dùng `@Profile("dev")`, không cần bộ lọc.

</details>

<details>
<summary><b>Câu 29:</b> Spring có nạp mọi class để xem nhãn không?</summary>

Không. Nó đọc thẳng file `.class` nên quét vài trăm class vẫn rất nhanh.

</details>

<details>
<summary><b>Câu 30:</b> <code>@EnableScheduling</code> hoạt động nhờ nhãn nào bên trong?</summary>

`@Import`. Nó kéo class cấu hình của phần hẹn giờ vào container.

</details>

---

| [« Bài 1: Constructor Injection](./01-constructor-injection.md) | [Về đầu trang](#bài-2-spring-tìm-bean-ở-đâu-component-scanning) | [Bài 3: Setter và Field Injection »](./03-setter-and-field-injection.md) |
| :--- | :---: | ---: |
