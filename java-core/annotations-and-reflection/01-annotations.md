# Bài 1: Annotation (Annotations)

> **Java Core · Annotation và Reflection · Bài 1/3**
>
> `@Override`, `@Test`, `@Entity`, `@RestController`... Mở một project Java nào cũng thấy chữ `@` khắp nơi. Người mới hay nghĩ chúng là "phép thuật". Sự thật thì ngược lại: **bản thân annotation không làm gì cả**. Nó chỉ là một tờ giấy dán. Có người đọc tờ giấy đó thì mới có chuyện xảy ra. Hiểu câu này là bạn hiểu được một nửa Spring Boot.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu annotation là gì, vì sao nó "không tự làm gì"
- [x] Dùng đúng những annotation có sẵn của Java
- [x] Tự viết annotation, có thuộc tính và giá trị mặc định
- [x] Hiểu `@Retention` và `@Target`, hai thứ quyết định số phận của annotation
- [x] Viết một bộ kiểm tra dữ liệu nhỏ giống `@NotBlank`, `@Size`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Annotation))
    Là gì
      Tờ giấy dán
      Không tự chạy
    Có sẵn
      Override
      Deprecated
      SuppressWarnings
      FunctionalInterface
    Tự viết
      interface
      Thuộc tính
      Giá trị mặc định
    Meta
      Retention
      Target
      Inherited
      Repeatable
    Ai đọc
      Trình biên dịch
      Bộ xử lý lúc biên dịch
      Reflection lúc chạy
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tờ giấy dán trên thùng hàng**: "Hàng dễ vỡ". Tờ giấy không tự đỡ cái thùng. Người bốc vác **đọc** nó rồi mới nhẹ tay.
> 2. Khi dạy, dán một tờ "Không ngồi" lên ghế rồi hỏi: "tờ giấy có cản được ai không?". Nó chỉ có tác dụng khi có người đọc và làm theo.
> 3. Mỗi lần gặp một annotation mới, hãy hỏi: "**ai** đọc nó, và đọc **lúc nào**?". Trả lời được là hết thấy phép thuật.

> [!NOTE]
> **Kiến thức cần có trước:** [Lớp và đối tượng](../oop/01-class-and-object.md), [Interface](../oop/08-interface.md), [Enum](../oop/11-enum.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. Bài này có dùng vài dòng reflection để đọc annotation. Chưa cần hiểu kỹ, [bài 2](./02-reflection.md) sẽ giải thích từng dòng.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Annotation không tự làm gì](#1-annotation-không-tự-làm-gì)
2. [Những annotation có sẵn](#2-những-annotation-có-sẵn)
3. [Tự viết annotation](#3-tự-viết-annotation)
4. [Retention và Target](#4-retention-và-target)
5. [Kế thừa, lặp lại, và ghép](#5-kế-thừa-lặp-lại-và-ghép)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Ví dụ tổng hợp: bộ kiểm tra dữ liệu](#7-ví-dụ-tổng-hợp-bộ-kiểm-tra-dữ-liệu)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Kho hàng của chú Sáu có hàng trăm thùng giống hệt nhau. Chú dán giấy lên để phân biệt.

Tờ thứ nhất: *"**DỄ VỠ**"*. Anh bốc vác đọc, nhẹ tay hơn.

Tờ thứ hai: *"**GIAO TRƯỚC**: ưu tiên 1, người nhận: cô Lan"*. Tờ này có **ô để điền**. Anh tài xế đọc rồi xếp thùng đó lên đầu xe.

Tờ thứ ba dán bằng **keo dỏm**, ra khỏi kho là rớt. Tài xế không bao giờ thấy.

Rồi một hôm thằng cháu dán bừa lên một thùng tờ: *"**TỰ ĐỘNG BAY TỚI NHÀ KHÁCH**"*. Cả ngày thùng vẫn nằm đó. Không ai trong kho biết phải làm gì với tờ giấy ấy.

- Tờ giấy là **annotation**.
- Ô để điền là **thuộc tính** của annotation: `@Delivery(priority = 1, to = "Lan")`.
- Anh bốc vác, anh tài xế là **người đọc**: trình biên dịch, Spring, JUnit...
- Keo dỏm là **`RetentionPolicy.SOURCE`**, keo tốt là **`RUNTIME`**.
- Tờ "tự động bay" là annotation **không có ai xử lý**: viết đúng cú pháp nhưng vô dụng.

![Ba thùng hàng dán ba tờ giấy: người bốc vác đọc một tờ, tài xế đọc một tờ, tờ còn lại không ai đọc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/annotations-and-reflection/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Annotation** | Thông tin gắn thêm vào code, bắt đầu bằng `@` | Tờ giấy dán trên thùng |
| **Metadata** | Dữ liệu **nói về** dữ liệu hoặc code | Nhãn ghi trên hộp, không phải thứ trong hộp |
| **Element** (thuộc tính) | Ô điền của annotation | Ô "người nhận", "ưu tiên" |
| **Retention** | Annotation sống tới lúc nào | Loại keo dán |
| **Target** | Được dán vào đâu | "Chỉ dán lên nắp thùng" |
| **Meta-annotation** | Annotation dán lên annotation khác | Hướng dẫn in sau tờ giấy dán |
| **Annotation processor** | Chương trình đọc annotation lúc biên dịch | Người kiểm hàng ngay tại cửa kho |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1 | Dùng đúng annotation có sẵn, tự viết một cái đơn giản |
| **Lần hai** | 3, 4, 7 | Tự viết annotation có người đọc |
| **Khi ôn phỏng vấn** | 5, 6 | Trả lời câu hỏi về retention, kế thừa, và vì sao `@Transactional` không chạy |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Annotation không tự làm gì

```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
@interface RunTwice { }

public class Main {
    @RunTwice
    static void hello() {
        System.out.println("hello");
    }

    public static void main(String[] args) throws Exception {
        hello();                                                      // có chạy hai lần không?
        System.out.println("---");
        var method = Main.class.getDeclaredMethod("hello");
        int times = method.isAnnotationPresent(RunTwice.class) ? 2 : 1;   // phải có người ĐỌC
        for (int i = 0; i < times; i++) {
            method.invoke(null);
        }
    }
}
```

**Kết quả:**

```text
hello
---
hello
hello
```

Lần gọi đầu chỉ in một lần: Java **không quan tâm** `@RunTwice` nghĩa là gì. Phần dưới có đoạn code đi hỏi "phương thức này có dán tờ `RunTwice` không?", rồi tự gọi hai lần. **Chính đoạn code đó** làm việc, không phải annotation.

Vậy `@Test` không chạy test, JUnit chạy. `@Autowired` không đưa đối tượng vào, Spring đưa. Chạy một lớp `@Service` bằng `new MyService()` ngoài Spring thì mọi annotation của Spring trên đó đều là giấy lộn.

![Annotation chỉ là nhãn. Trình biên dịch, bộ xử lý lúc biên dịch, và framework lúc chạy là ba người đọc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/annotations-and-reflection/01-readers.png)

---

## 2. Những annotation có sẵn

```java
import java.util.ArrayList;
import java.util.List;

class Shape {
    double area() {
        return 0;
    }

    /** @deprecated dùng {@link #area()} */
    @Deprecated(since = "2.0", forRemoval = true)
    double getArea() {
        return area();
    }
}

class Square extends Shape {
    private final double side;

    Square(double side) {
        this.side = side;
    }

    @Override
    double area() {
        return side * side;
    }
}

@FunctionalInterface
interface Rule {
    boolean ok(int n);
}

public class Main {
    @SuppressWarnings("unchecked")                                  // lý do: thư viện cũ trả về List không kiểu
    static List<String> legacy() {
        List raw = new ArrayList();
        raw.add("An");
        return raw;
    }

    public static void main(String[] args) {
        Rule even = n -> n % 2 == 0;
        System.out.println(new Square(3).area() + " " + even.ok(4) + " " + legacy());
    }
}
```

**Kết quả:**

```text
9.0 true [An]
```

| Annotation | Ai đọc | Tác dụng |
| :--- | :--- | :--- |
| `@Override` | Trình biên dịch | Báo lỗi nếu **không** ghi đè được gì |
| `@Deprecated` | Trình biên dịch, IDE | Cảnh báo người dùng phương thức cũ, gạch ngang tên |
| `@SuppressWarnings` | Trình biên dịch | Tắt cảnh báo. Đặt ở phạm vi **nhỏ nhất**, kèm lý do |
| `@FunctionalInterface` | Trình biên dịch | Báo lỗi nếu interface không có đúng một phương thức trừu tượng |
| `@SafeVarargs` | Trình biên dịch | Hứa rằng tham số varargs kiểu generic được dùng an toàn |

`@Override` là cái đáng dùng nhất. Thử gõ nhầm tên:

```java
class Animal {
    @Override
    public String tostring() {
        return "animal";
    }
}

public class Main { }
```

**Lỗi biên dịch:**

```text
Main.java:2: error: method does not override or implement a method from a supertype
    @Override
    ^
```

Không có `@Override` thì code biên dịch bình thường, và bạn mất nửa buổi tìm xem vì sao `toString` của mình không chạy.

---

## 3. Tự viết annotation

### 3.1. Khai báo và thuộc tính

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Retention(RetentionPolicy.RUNTIME)                                 // còn sống tới lúc chạy
@Target({ElementType.METHOD, ElementType.TYPE})                     // chỉ dán lên phương thức và lớp
@interface Todo {
    String value();                                                 // bắt buộc phải điền
    int priority() default 3;                                       // có giá trị mặc định
    String[] owners() default {};
}

@Todo("tách lớp này ra")
class OrderService {
    @Todo(value = "kiểm tra số âm", priority = 1, owners = {"An", "Bình"})
    void pay() { }

    @Todo(value = "ghi log", owners = "Chi")                        // mảng một phần tử: bỏ được ngoặc nhọn
    void ship() { }
}

public class Main {
    public static void main(String[] args) throws Exception {
        System.out.println(OrderService.class.getAnnotation(Todo.class).value());
        for (String name : new String[]{"pay", "ship"}) {
            Todo t = OrderService.class.getDeclaredMethod(name).getAnnotation(Todo.class);
            System.out.println(name + ": " + t.value() + ", ưu tiên " + t.priority() + ", " + String.join("+", t.owners()));
        }
    }
}
```

**Kết quả:**

```text
tách lớp này ra
pay: kiểm tra số âm, ưu tiên 1, An+Bình
ship: ghi log, ưu tiên 3, Chi
```

- Khai báo bằng **`@interface`**. Mỗi thuộc tính viết như một phương thức không tham số.
- Thuộc tính tên **`value`** được đặc cách: nếu chỉ điền mình nó thì bỏ được chữ `value =`.
- Kiểu cho phép: kiểu cơ bản, `String`, `Class`, enum, annotation khác, và mảng của các kiểu đó.
- Giá trị phải là **hằng số biết lúc biên dịch**. `@Todo(someVariable)` không được, `null` cũng không.

### 3.2. Giá trị phải là hằng số

```java
@interface Limit {
    int value();
}

public class Main {
    static final int MAX = 10;
    static int current = 5;

    @Limit(MAX * 2)
    void ok() { }

    @Limit(current)
    void wrong() { }
}
```

**Lỗi biên dịch:**

```text
Main.java:12: error: element value must be a constant expression
    @Limit(current)
           ^
```

Annotation được ghi thẳng vào file `.class` lúc biên dịch, khi đó chưa có biến nào chạy cả. Vì vậy Spring phải dùng **chuỗi** `@Value("${app.limit}")`, rồi tự đọc cấu hình lúc chạy.

---

## 4. Retention và Target

### 4.1. Sống tới lúc nào

```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.util.Arrays;

@Retention(RetentionPolicy.SOURCE)
@interface OnlySource { }

@interface NothingDeclared { }                                      // quên ghi: mặc định là CLASS

@Retention(RetentionPolicy.RUNTIME)
@interface AtRuntime { }

@OnlySource @NothingDeclared @AtRuntime
class Box { }

public class Main {
    public static void main(String[] args) {
        System.out.println(Arrays.toString(Box.class.getAnnotations()));
    }
}
```

**Kết quả:**

```text
[@AtRuntime()]
```

![Ba mức: SOURCE rụng khi biên dịch, CLASS rụng khi nạp lớp, RUNTIME còn tới lúc chạy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/annotations-and-reflection/01-retention.png)

| Mức | Còn trong `.java` | Còn trong `.class` | Đọc được lúc chạy | Ví dụ |
| :--- | :---: | :---: | :---: | :--- |
| `SOURCE` | Có | Không | Không | `@Override`, `@SuppressWarnings`, Lombok `@Getter` |
| `CLASS` (**mặc định**) | Có | Có | **Không** | Công cụ đọc file `.class` |
| `RUNTIME` | Có | Có | **Có** | Hầu hết annotation của Spring, JPA, JUnit, Jackson |

> [!WARNING]
> Lỗi phổ biến nhất khi tự viết annotation: **quên `@Retention(RUNTIME)`**. Không có lỗi nào được báo, chỉ là `getAnnotation` luôn trả về `null`.

### 4.2. Dán vào đâu

`@Target` nhận các giá trị của `ElementType`: `TYPE` (lớp, interface, enum, record), `FIELD`, `METHOD`, `PARAMETER`, `CONSTRUCTOR`, `ANNOTATION_TYPE`, `TYPE_USE`... Dán sai chỗ thì trình biên dịch chặn ngay:

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@interface Timed { }

@Timed
public class Main { }
```

**Lỗi biên dịch:**

```text
Main.java:7: error: annotation interface not applicable to this kind of declaration
@Timed
^
```

Luôn khai báo `@Target`. Nó vừa ngăn dùng sai, vừa cho người đọc biết annotation dành cho chỗ nào.

---

## 5. Kế thừa, lặp lại, và ghép

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.lang.annotation.Inherited;
import java.lang.annotation.Repeatable;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME) @Inherited
@interface Audited { }

@Retention(RetentionPolicy.RUNTIME)
@interface Plain { }

@Retention(RetentionPolicy.RUNTIME) @Repeatable(Roles.class)
@interface Role { String value(); }

@Retention(RetentionPolicy.RUNTIME)
@interface Roles { Role[] value(); }

@Audited @Plain
class Base {
    @Audited
    void save() { }
}

@Role("ADMIN") @Role("STAFF")
class Child extends Base {
    @Override
    void save() { }
}

public class Main {
    public static void main(String[] args) throws Exception {
        System.out.println(Child.class.isAnnotationPresent(Audited.class) + " " + Child.class.isAnnotationPresent(Plain.class));
        System.out.println(Child.class.getDeclaredMethod("save").isAnnotationPresent(Audited.class));
        for (Role r : Child.class.getAnnotationsByType(Role.class)) {
            System.out.print(r.value() + " ");
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
true false
false
ADMIN STAFF
```

- **`@Inherited`** chỉ có tác dụng với annotation trên **lớp**, và chỉ theo `extends`. Annotation trên phương thức hay trên interface **không** tự truyền xuống. (Spring có bộ tìm kiếm riêng, đi ngược lên cha và interface, nên trong Spring thường thấy "có vẻ kế thừa được".)
- **`@Repeatable`** cho phép dán nhiều tờ cùng loại, bên trong gom vào một annotation "bao".
- **Ghép annotation**: `@RestController` được dán sẵn `@Controller` và `@ResponseBody`, `@SpringBootApplication` gồm ba cái. Đó là quy ước của Spring, không phải tính năng của Java.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Lombok hoạt động thế nào nếu annotation không làm gì?

Lombok đăng ký một **annotation processor**, chạy **ngay trong lúc biên dịch**. Nó thấy `@Getter` thì chèn thêm phương thức vào lớp. Vì vậy `@Getter` chỉ cần mức `SOURCE`, và IDE phải cài plugin mới hiểu. MapStruct cũng chạy lúc biên dịch, nhưng **sinh ra file mới** thay vì sửa lớp của bạn.

### 6.2. Vì sao @Transactional trên phương thức private không có tác dụng?

Vì người đọc là một **proxy** đứng bên ngoài đối tượng, mà proxy không chen vào lời gọi `private`, cũng không chen vào lời gọi nội bộ `this.save()`. Annotation vẫn nằm đó, chỉ là người đọc không có mặt. Xem [bài 3](./03-dynamic-proxy.md).

### 6.3. Annotation có làm chương trình chậm không?

Bản thân nó thì không, chỉ thêm ít byte trong file `.class`. Thứ tốn thời gian là việc **quét và đọc** bằng reflection lúc khởi động. Đây là một lý do Spring Boot khởi động mất vài giây.

### 6.4. Annotation hay file cấu hình XML?

Annotation nằm cạnh code nên dễ đọc, nhưng muốn đổi phải biên dịch lại. Thứ thay đổi theo môi trường (địa chỉ database, mật khẩu) thì để trong file cấu hình.

### 6.5. TYPE_USE là gì?

Là dán được vào **bất kỳ chỗ nào có tên kiểu**: `List<@NonNull String>`. Dùng cho công cụ kiểm tra `null` và Bean Validation: `List<@NotBlank String>`.

---

## 7. Ví dụ tổng hợp: bộ kiểm tra dữ liệu

Tự làm một bản thu nhỏ của Bean Validation (`@NotBlank`, `@Size`, `@Min`). Ba annotation, và **một** lớp đọc chúng.

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.Field;
import java.util.ArrayList;
import java.util.List;

@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.FIELD)
@interface NotBlank { String message() default "không được để trống"; }

@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.FIELD)
@interface Size { int min() default 0; int max() default Integer.MAX_VALUE; }

@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.FIELD)
@interface Min { long value(); }

class RegisterRequest {
    @NotBlank @Size(min = 3, max = 20)
    private final String username;
    @NotBlank(message = "bạn quên nhập email rồi")
    private final String email;
    @Min(13)
    private final int age;

    RegisterRequest(String username, String email, int age) {
        this.username = username;
        this.email = email;
        this.age = age;
    }
}

class Validator {                                                   // người đọc giấy
    static List<String> validate(Object target) {
        List<String> errors = new ArrayList<>();
        for (Field f : target.getClass().getDeclaredFields()) {
            f.setAccessible(true);
            Object value;
            try {
                value = f.get(target);
            } catch (IllegalAccessException e) {
                throw new IllegalStateException(e);
            }
            NotBlank notBlank = f.getAnnotation(NotBlank.class);
            if (notBlank != null && (value == null || value.toString().isBlank())) {
                errors.add(f.getName() + ": " + notBlank.message());
                continue;                                           // trống rồi thì khỏi kiểm tra độ dài
            }
            Size size = f.getAnnotation(Size.class);
            if (size != null && value instanceof String s && (s.length() < size.min() || s.length() > size.max())) {
                errors.add(f.getName() + ": dài từ " + size.min() + " tới " + size.max() + " ký tự");
            }
            Min min = f.getAnnotation(Min.class);
            if (min != null && value instanceof Number n && n.longValue() < min.value()) {
                errors.add(f.getName() + ": tối thiểu là " + min.value());
            }
        }
        return errors;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Validator.validate(new RegisterRequest("an", " ", 10)));
        System.out.println(Validator.validate(new RegisterRequest("phong", "p@x.vn", 20)));
    }
}
```

**Kết quả:**

```text
[username: dài từ 3 tới 20 ký tự, email: bạn quên nhập email rồi, age: tối thiểu là 13]
[]
```

`Validator` không biết gì về `RegisterRequest`. Mai mốt thêm lớp `ProductRequest` với vài tờ giấy dán là dùng được ngay, không sửa một dòng nào của `Validator`. Đó là lý do framework thích annotation: **bạn khai báo ý định, framework lo cách làm**.

Bản thật (Hibernate Validator) có thêm: đọc quy tắc một lần rồi nhớ lại, kiểm tra lồng nhau bằng `@Valid`, thông báo nhiều ngôn ngữ. Xem [Spring Boot bài 12](../../spring-boot/basics/12-validation-and-error-handling.md).

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Quên một dòng

```java
@interface Important { }

@Important
class Report { }

public class Main {
    public static void main(String[] args) {
        System.out.println(Report.class.isAnnotationPresent(Important.class));
    }
}
```

**Kết quả:**

```text
false
```

Thiếu `@Retention(RetentionPolicy.RUNTIME)`. Tờ giấy có dán, nhưng rụng trước khi chương trình chạy.

### 8.2. Con có được dán không?

```java
import java.lang.annotation.Inherited;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Inherited @Retention(RetentionPolicy.RUNTIME)
@interface Tracked { }

@Tracked
interface Service { }

@Tracked
class Parent { }

class A implements Service { }

class B extends Parent { }

public class Main {
    public static void main(String[] args) {
        System.out.println(A.class.isAnnotationPresent(Tracked.class) + " " + B.class.isAnnotationPresent(Tracked.class));
    }
}
```

**Kết quả:**

```text
false true
```

`@Inherited` chỉ theo `extends`, không theo `implements`.

### 8.3. Annotation có bằng nhau không?

```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
@interface Tag { String value() default "x"; }

@Tag class A { }
@Tag("x") class B { }

public class Main {
    public static void main(String[] args) {
        System.out.println(A.class.getAnnotation(Tag.class).equals(B.class.getAnnotation(Tag.class)));
        System.out.println(A.class.getAnnotation(Tag.class));
    }
}
```

**Kết quả:**

```text
true
@Tag("x")
```

Lúc chạy, annotation là một đối tượng cài đặt interface `Tag`, so sánh theo **giá trị** của các thuộc tính.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên `@Retention(RUNTIME)` | `getAnnotation` trả về `null`, không báo lỗi |
| 2 | Tưởng annotation tự chạy | Phải có code đọc nó |
| 3 | Bỏ `@Override` | Gõ nhầm tên phương thức mà không ai báo |
| 4 | `@SuppressWarnings("all")` trên cả lớp | Che mất cảnh báo thật. Đặt sát chỗ cần, kèm lý do |
| 5 | Không khai báo `@Target` | Người khác dán nhầm chỗ, im lặng không chạy |
| 6 | Điền biến vào thuộc tính | Phải là hằng số biết lúc biên dịch |
| 7 | Tạo đối tượng bằng `new` rồi chờ `@Autowired` chạy | Người đọc là Spring, mà Spring không tạo đối tượng này |
| 8 | Trông vào `@Inherited` cho phương thức hoặc interface | Không có tác dụng |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Annotation là **nhãn dán**, tự nó không làm gì. Phải có **người đọc**.
> - Ba người đọc: trình biên dịch, bộ xử lý lúc biên dịch (Lombok), code lúc chạy (Spring, JUnit).
> - Tự viết: `@interface`, thuộc tính như phương thức, `default` cho giá trị mặc định.
> - **`@Retention(RUNTIME)`** nếu muốn đọc lúc chạy. Mặc định là `CLASS`, không đọc được.
> - **`@Target`** giới hạn chỗ dán.
> - Giá trị phải là hằng số.
> - `@Inherited` chỉ cho lớp, chỉ theo `extends`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Dán nhãn tác giả

Viết `@Author(name, year)` với `year` mặc định 2026, dán lên lớp, rồi in ra.

**Kết quả cần in ra:**

```text
Phong, 2026
```

<details>
<summary><b>Gợi ý</b></summary>

Nhớ `@Retention(RetentionPolicy.RUNTIME)` và `@Target(ElementType.TYPE)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@interface Author {
    String name();
    int year() default 2026;
}

@Author(name = "Phong")
class Report { }

public class Main {
    public static void main(String[] args) {
        Author a = Report.class.getAnnotation(Author.class);
        System.out.println(a.name() + ", " + a.year());
    }
}
```

</details>

### 11.2. Vừa: Xuất CSV theo nhãn

Viết `@Column(name, order)` và hàm `toCsv(List<?>)` in ra tiêu đề cùng các dòng, đúng thứ tự `order`. Trường không dán nhãn thì bỏ qua.

**Kết quả cần in ra:**

```text
Họ tên,Điểm
An,8.5
Bình,7.0
```

<details>
<summary><b>Gợi ý</b></summary>

Lấy `getDeclaredFields()`, lọc trường có annotation, sắp xếp theo `order()`. Với `record` thì trường là `private final`, cần `setAccessible(true)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.Field;
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.stream.Collectors;

@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.FIELD)
@interface Column { String name(); int order(); }

class Student {
    @Column(name = "Điểm", order = 2) private final double gpa;
    @Column(name = "Họ tên", order = 1) private final String name;
    private final String password;

    Student(String name, double gpa, String password) {
        this.name = name;
        this.gpa = gpa;
        this.password = password;
    }
}

public class Main {
    static String toCsv(List<?> items) {
        List<Field> fields = Arrays.stream(items.get(0).getClass().getDeclaredFields())
                .filter(f -> f.isAnnotationPresent(Column.class))
                .sorted(Comparator.comparingInt(f -> f.getAnnotation(Column.class).order()))
                .toList();
        fields.forEach(f -> f.setAccessible(true));
        String header = fields.stream().map(f -> f.getAnnotation(Column.class).name()).collect(Collectors.joining(","));
        String body = items.stream()
                .map(item -> fields.stream().map(f -> read(f, item)).collect(Collectors.joining(",")))
                .collect(Collectors.joining("\n"));
        return header + "\n" + body;
    }

    static String read(Field f, Object target) {
        try {
            return String.valueOf(f.get(target));
        } catch (IllegalAccessException e) {
            throw new IllegalStateException(e);
        }
    }

    public static void main(String[] args) {
        System.out.println(toCsv(List.of(new Student("An", 8.5, "123"), new Student("Bình", 7, "abc"))));
    }
}
```

Mật khẩu không dán nhãn nên không bị xuất ra. "Chỉ xuất thứ được cho phép" luôn an toàn hơn "xuất hết trừ thứ bị cấm".

</details>

### 11.3. Khó: Mini JUnit

Viết `@Test(expected = ...)` và bộ chạy: tìm mọi phương thức có `@Test`, mỗi test tạo một đối tượng **mới**, bắt lỗi và báo kết quả.

**Kết quả cần in ra:**

```text
PASS addition
PASS divideByZero
PASS freshObject
FAIL wrongOnPurpose: check failed
3 passed, 1 failed
```

<details>
<summary><b>Gợi ý</b></summary>

`expected` có kiểu `Class<? extends Throwable>`, mặc định là một lớp đánh dấu nghĩa là "không mong lỗi nào". Khi phương thức gọi bằng `invoke` ném lỗi, lỗi thật nằm trong `InvocationTargetException.getCause()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;
import java.util.Arrays;
import java.util.Comparator;

@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.METHOD)
@interface Test {
    Class<? extends Throwable> expected() default None.class;

    class None extends Throwable { }
}

class CalculatorTest {
    private int counter = 0;

    @Test void addition() { check(1 + 1 == 2); counter++; }

    @Test void freshObject() { check(counter == 0); }

    @Test void wrongOnPurpose() { check(2 * 2 == 5); }

    @Test(expected = ArithmeticException.class) void divideByZero() { int x = 1 / counter; }

    void helper() { throw new IllegalStateException("không phải test"); }

    private static void check(boolean ok) {
        if (!ok) {
            throw new AssertionError("check failed");
        }
    }
}

public class Main {
    static void run(Class<?> type) throws Exception {
        int passed = 0, failed = 0;
        Method[] methods = type.getDeclaredMethods();
        Arrays.sort(methods, Comparator.comparing(Method::getName));       // thứ tự của reflection không được bảo đảm
        for (Method m : methods) {
            Test test = m.getAnnotation(Test.class);
            if (test == null) {
                continue;
            }
            Throwable thrown = null;
            try {
                m.invoke(type.getDeclaredConstructor().newInstance());     // đối tượng mới cho mỗi test
            } catch (InvocationTargetException e) {
                thrown = e.getCause();
            }
            boolean ok = thrown == null ? test.expected() == Test.None.class : test.expected().isInstance(thrown);
            System.out.println((ok ? "PASS " : "FAIL ") + m.getName() + (ok || thrown == null ? "" : ": " + thrown.getMessage()));
            if (ok) {
                passed++;
            } else {
                failed++;
            }
        }
        System.out.println(passed + " passed, " + failed + " failed");
    }

    public static void main(String[] args) throws Exception {
        run(CalculatorTest.class);
    }
}
```

JUnit thật cũng tạo một đối tượng mới cho mỗi phương thức test, đúng lý do ở đây: test này không được làm bẩn dữ liệu của test kia.

</details>

---

## 12. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Annotation là gì?</summary>

Thông tin gắn thêm vào code, bắt đầu bằng `@`. Nó mô tả code chứ không thay đổi cách code chạy.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao nói annotation không tự làm gì?</summary>

Vì phải có người đọc nó: trình biên dịch, bộ xử lý lúc biên dịch, hoặc code dùng reflection lúc chạy.

</details>

<details>
<summary><b>Câu 3:</b> Kể ba "người đọc" annotation và ví dụ?</summary>

Trình biên dịch đọc `@Override`, Lombok đọc `@Getter` lúc biên dịch, Spring đọc `@Service` lúc chạy.

</details>

<details>
<summary><b>Câu 4:</b> <code>@Test</code> có tự chạy phương thức không?</summary>

Không. JUnit tìm các phương thức có `@Test` rồi gọi chúng.

</details>

<details>
<summary><b>Câu 5:</b> Tạo <code>new UserService()</code> ngoài Spring thì <code>@Autowired</code> bên trong có chạy không?</summary>

Không. Spring không tạo đối tượng đó nên không ai đọc tờ giấy, trường vẫn là `null`.

</details>

### Annotation có sẵn

<details>
<summary><b>Câu 6:</b> <code>@Override</code> để làm gì?</summary>

Nhờ trình biên dịch kiểm tra phương thức có thật sự ghi đè không. Gõ nhầm tên hay sai tham số là báo lỗi ngay.

</details>

<details>
<summary><b>Câu 7:</b> <code>@Deprecated(forRemoval = true)</code> báo điều gì?</summary>

Phương thức này đã cũ và sẽ bị xóa trong một phiên bản sau, nên chuyển sang cái khác sớm.

</details>

<details>
<summary><b>Câu 8:</b> Dùng <code>@SuppressWarnings</code> thế nào cho đúng?</summary>

Đặt ở phạm vi nhỏ nhất, ghi đúng loại cảnh báo, và viết kèm lý do vì sao an toàn.

</details>

<details>
<summary><b>Câu 9:</b> <code>@FunctionalInterface</code> có bắt buộc để dùng lambda không?</summary>

Không. Nó chỉ nhờ trình biên dịch giữ cho interface luôn có đúng một phương thức trừu tượng.

</details>

### Tự viết

<details>
<summary><b>Câu 10:</b> Khai báo annotation bằng từ khóa nào?</summary>

`@interface`.

</details>

<details>
<summary><b>Câu 11:</b> Thuộc tính của annotation viết thế nào?</summary>

Như phương thức không tham số: `int priority() default 3;`.

</details>

<details>
<summary><b>Câu 12:</b> Thuộc tính tên <code>value</code> có gì đặc biệt?</summary>

Nếu chỉ điền mình nó thì bỏ được tên: `@Todo("x")` thay cho `@Todo(value = "x")`.

</details>

<details>
<summary><b>Câu 13:</b> Thuộc tính không có <code>default</code> thì sao?</summary>

Người dùng bắt buộc phải điền, không thì lỗi biên dịch.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao không truyền biến vào annotation được?</summary>

Giá trị được ghi vào file `.class` lúc biên dịch, nên phải là hằng số biết trước.

</details>

<details>
<summary><b>Câu 15:</b> Thuộc tính có thể là <code>null</code> không?</summary>

Không. Thường dùng chuỗi rỗng hoặc một lớp đánh dấu làm giá trị mặc định để diễn tả "không có".

</details>

<details>
<summary><b>Câu 16:</b> Thuộc tính có thể có kiểu <code>LocalDate</code> không?</summary>

Không. Chỉ có kiểu cơ bản, `String`, `Class`, enum, annotation và mảng của chúng.

</details>

### Retention và Target

<details>
<summary><b>Câu 17:</b> Ba mức của <code>@Retention</code>?</summary>

`SOURCE` chỉ có trong mã nguồn, `CLASS` có trong file `.class`, `RUNTIME` đọc được lúc chạy.

</details>

<details>
<summary><b>Câu 18:</b> Mặc định là mức nào và hậu quả?</summary>

`CLASS`. Quên khai báo thì reflection không thấy annotation, và không có thông báo lỗi nào.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao <code>@Override</code> chỉ cần mức <code>SOURCE</code>?</summary>

Vì chỉ trình biên dịch cần nó. Kiểm tra xong là hết việc.

</details>

<details>
<summary><b>Câu 20:</b> <code>@Target</code> để làm gì?</summary>

Giới hạn chỗ được dán. Dán sai chỗ thì lỗi biên dịch thay vì im lặng không chạy.

</details>

<details>
<summary><b>Câu 21:</b> Meta-annotation là gì?</summary>

Annotation dán lên annotation khác, như `@Retention`, `@Target`, `@Inherited`.

</details>

### Nâng cao

<details>
<summary><b>Câu 22:</b> <code>@Inherited</code> có tác dụng trong trường hợp nào?</summary>

Annotation dán trên lớp cha, đọc từ lớp con theo `extends`. Không có tác dụng với phương thức hay interface.

</details>

<details>
<summary><b>Câu 23:</b> Muốn dán cùng một annotation hai lần thì cần gì?</summary>

`@Repeatable` và một annotation bao chứa mảng.

</details>

<details>
<summary><b>Câu 24:</b> <code>@RestController</code> liên quan gì tới <code>@Controller</code>?</summary>

Nó được dán sẵn `@Controller` và `@ResponseBody`. Spring đọc được annotation ghép như vậy.

</details>

<details>
<summary><b>Câu 25:</b> Lombok sinh getter bằng cách nào?</summary>

Bằng annotation processor chạy trong lúc biên dịch, chèn phương thức vào lớp trước khi tạo file `.class`.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao <code>@Transactional</code> trên phương thức <code>private</code> không chạy?</summary>

Spring xử lý nó bằng proxy đứng ngoài đối tượng, mà proxy không chen vào được phương thức `private`.

</details>

<details>
<summary><b>Câu 27:</b> Annotation có làm chậm chương trình không?</summary>

Bản thân thì không. Việc quét và đọc bằng reflection lúc khởi động mới tốn thời gian.

</details>

### Vận dụng

<details>
<summary><b>Câu 28:</b> Lợi ích của việc viết bộ kiểm tra dữ liệu bằng annotation?</summary>

Một bộ đọc dùng cho mọi lớp. Thêm lớp mới chỉ cần dán nhãn, không sửa bộ đọc.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao mini JUnit tạo đối tượng mới cho mỗi test?</summary>

Để dữ liệu của test này không ảnh hưởng test kia, và chạy theo thứ tự nào cũng ra cùng kết quả.

</details>

<details>
<summary><b>Câu 30:</b> Địa chỉ database nên để trong annotation hay file cấu hình?</summary>

File cấu hình. Nó thay đổi theo môi trường, còn đổi annotation thì phải biên dịch lại.

</details>

---

| [« Phần Ngày giờ: Múi giờ](../date-time/03-time-zones.md) | [Về đầu trang](#bài-1-annotation-annotations) | [Bài 2: Reflection »](./02-reflection.md) |
| :--- | :---: | ---: |
