# Bài 2: Reflection (Reflection API)

> **Java Core · Annotation và Reflection · Bài 2/3**
>
> Bạn viết lớp `Student`, Jackson đọc được trường `name` của nó để ra JSON. Người viết Jackson chưa từng nghe tới lớp `Student` của bạn. Làm sao được? Nhờ **reflection**: khả năng để chương trình **tự soi gương** lúc đang chạy, xem một lớp có những trường gì, phương thức gì, rồi đọc, ghi, gọi chúng. Spring, Hibernate, JUnit, Jackson đều đứng trên nền này.

**Sau bài này bạn sẽ nắm được:**

- [x] Lấy đối tượng `Class` bằng ba cách
- [x] Liệt kê, đọc, ghi trường; gọi phương thức; tạo đối tượng bằng tên
- [x] Hiểu `getFields` khác `getDeclaredFields`, và `InvocationTargetException`
- [x] Biết cái giá phải trả: chậm hơn, mất kiểm tra kiểu, phá đóng gói
- [x] Tự viết một bộ chuyển đối tượng thành JSON

**Bản đồ bài học:**

```mermaid
mindmap
  root((Reflection))
    Class
      dot class
      getClass
      forName
    Soi
      Field
      Method
      Constructor
      RecordComponent
    Làm
      get và set
      invoke
      newInstance
    Giá phải trả
      Mất kiểm tra kiểu
      Chậm hơn
      Phá đóng gói
      Module chặn
    Ai dùng
      Spring
      Hibernate
      Jackson
      JUnit
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **bản vẽ của ngôi nhà**. `Class` là bản vẽ. Có bản vẽ thì biết nhà có mấy phòng, cửa ở đâu, dù chưa từng vào nhà.
> 2. Khi dạy, cho học sinh viết một lớp bất kỳ, rồi chạy chương trình **của bạn** in ra mọi trường và phương thức của lớp đó. Các em sẽ ngạc nhiên thật sự.
> 3. Học để **hiểu framework**, không phải để dùng hằng ngày. Trong code nghiệp vụ, gần như lúc nào cũng có cách khác tốt hơn.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Annotation](./01-annotations.md), [Đóng gói](../oop/02-encapsulation.md), [Nạp lớp trong JVM](../jvm/02-class-loading.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Đối tượng Class](#1-đối-tượng-class)
2. [Soi: lớp này có gì?](#2-soi-lớp-này-có-gì)
3. [Làm: đọc, ghi, gọi, tạo](#3-làm-đọc-ghi-gọi-tạo)
4. [Đọc record](#4-đọc-record)
5. [Cái giá phải trả](#5-cái-giá-phải-trả)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Ví dụ tổng hợp: đối tượng thành JSON](#7-ví-dụ-tổng-hợp-đối-tượng-thành-json)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Anh Dũng làm nghề kiểm tra nhà. Mỗi ngày anh tới một căn nhà **chưa từng thấy**.

Anh không hỏi chủ nhà từng câu *"có mấy phòng?"*. Anh xin **bản vẽ**. Trên bản vẽ có đủ: ba phòng ngủ, một phòng khách, cửa sổ hướng đông, và cả một **phòng kho khóa kín** mà khách tới chơi không bao giờ biết.

Có bản vẽ, anh đi từng phòng, ghi lại tình trạng. Cách làm **giống hệt nhau** cho mọi căn nhà.

Phòng kho thì khóa. Anh có một **chùm chìa vạn năng**. Dùng được, nhưng anh chỉ dùng khi thật cần, vì chủ nhà khóa lại là có lý do. Gần đây có mấy tòa nhà mới lắp **bảo vệ ở cổng**: không có tên trong danh sách thì chìa vạn năng cũng vô ích.

Anh Dũng chậm hơn chủ nhà. Chủ nhà nhắm mắt cũng đi tới bếp, còn anh phải tra bản vẽ trước.

- Bản vẽ là đối tượng **`Class`**.
- Phòng là **`Field`**, việc làm được trong nhà là **`Method`**.
- Chìa vạn năng là **`setAccessible(true)`**.
- Bảo vệ ở cổng là **hệ thống module** (Java 9 trở lên).
- Tra bản vẽ chậm hơn là **chi phí của reflection**.

![Người kiểm tra cầm bản vẽ nhà, thấy cả phòng kho khóa kín](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/annotations-and-reflection/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Reflection** | Chương trình tự xem và tự thao tác cấu trúc của nó lúc chạy | Soi gương |
| **`Class<T>`** | Đối tượng mô tả một lớp | Bản vẽ ngôi nhà |
| **`Field`** | Mô tả một trường | Một căn phòng trên bản vẽ |
| **`Method`** | Mô tả một phương thức | Một công việc làm được trong nhà |
| **`Constructor`** | Mô tả một constructor | Cách xây nhà |
| **`invoke`** | Gọi phương thức thông qua `Method` | Nhờ người khác bấm nút giùm |
| **`setAccessible`** | Xin bỏ qua `private` | Chìa vạn năng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1 | Lấy `Class`, liệt kê trường, gọi phương thức |
| **Lần hai** | 3, 4, 7 | Tự viết công cụ chung cho mọi lớp |
| **Khi ôn phỏng vấn** | 5, 6 | Trả lời câu hỏi về hiệu năng, module, Singleton bị phá |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Đối tượng Class

```java
import java.lang.reflect.Modifier;
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) throws Exception {
        Class<String> a = String.class;                          // biết trước tên lớp lúc viết code
        Class<?> b = "hello".getClass();                         // hỏi một đối tượng đang có
        Class<?> c = Class.forName("java.lang.String");          // chỉ có tên, dạng chuỗi
        System.out.println((a == b) + " " + (b == c));           // mỗi lớp chỉ có MỘT đối tượng Class

        System.out.println(a.getName() + " | " + a.getSimpleName() + " | " + a.getPackageName());
        System.out.println(ArrayList.class.getSuperclass().getSimpleName() + " " + ArrayList.class.getInterfaces().length);
        System.out.println(Modifier.toString(String.class.getModifiers()));
        System.out.println(int.class + " " + int[].class.getSimpleName() + " " + Integer.class.isInstance(5));
    }
}
```

**Kết quả:**

```text
true true
java.lang.String | String | java.lang
AbstractList 4
public final
int int[] true
```

| Cách | Dùng khi |
| :--- | :--- |
| `Student.class` | Biết lớp lúc viết code. An toàn nhất, trình biên dịch kiểm tra được |
| `object.getClass()` | Có đối tượng, muốn biết lớp **thật** của nó |
| `Class.forName("...")` | Tên lớp nằm trong file cấu hình, như tên driver JDBC ngày xưa |

---

## 2. Soi: lớp này có gì?

```java
import java.lang.reflect.Constructor;
import java.lang.reflect.Field;
import java.lang.reflect.Method;
import java.lang.reflect.Modifier;
import java.util.Arrays;
import java.util.Comparator;

class Person {
    protected String name = "An";
    public int visits = 3;
}

class Student extends Person {
    private double gpa = 8.5;
    public String school = "HCMUE";

    public Student() { }

    private Student(double gpa) {
        this.gpa = gpa;
    }

    public void study() { }

    private void cheat() { }
}

public class Main {
    public static void main(String[] args) {
        Class<Student> type = Student.class;
        System.out.println("getFields:         " + names(type.getFields()));
        System.out.println("getDeclaredFields: " + names(type.getDeclaredFields()));
        for (Method m : sorted(type.getDeclaredMethods())) {
            System.out.println("method: " + Modifier.toString(m.getModifiers()) + " " + m.getReturnType() + " " + m.getName());
        }
        for (Constructor<?> k : type.getDeclaredConstructors()) {
            System.out.println("constructor with " + k.getParameterCount() + " parameters, private: " + Modifier.isPrivate(k.getModifiers()));
        }
    }

    static String names(Field[] fields) {
        return Arrays.stream(fields).map(Field::getName).sorted().toList().toString();
    }

    static Method[] sorted(Method[] methods) {
        Arrays.sort(methods, Comparator.comparing(Method::getName));
        return methods;
    }
}
```

**Kết quả:**

```text
getFields:         [school, visits]
getDeclaredFields: [gpa, school]
method: private void cheat
method: public void study
constructor with 0 parameters, private: false
constructor with 1 parameters, private: true
```

![getFields lấy phần public kể cả của cha, getDeclaredFields lấy mọi thứ của riêng lớp này](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/annotations-and-reflection/02-declared.png)

| | Gồm `private`? | Gồm của lớp cha? |
| :--- | :---: | :---: |
| `getFields()`, `getMethods()` | Không, chỉ `public` | Có |
| `getDeclaredFields()`, `getDeclaredMethods()` | **Có** | Không |

Muốn lấy hết mọi trường, kể cả `private` của cha, thì phải đi ngược lên: `for (Class<?> c = type; c != null; c = c.getSuperclass())`.

Java **không hứa** thứ tự các phần tử trả về, nên hãy sắp xếp nếu bạn cần kết quả ổn định.

---

## 3. Làm: đọc, ghi, gọi, tạo

### 3.1. Đọc và ghi trường

```java
import java.lang.reflect.Field;

class Wallet {
    private int balance = 100;

    int getBalance() {
        return balance;
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        Wallet w = new Wallet();
        Field f = Wallet.class.getDeclaredField("balance");
        f.setAccessible(true);                       // bỏ dòng này: IllegalAccessException (nếu ở lớp khác)
        System.out.println(f.get(w));
        f.set(w, 999);
        System.out.println(w.getBalance());
        try {
            f.set(w, "nhiều lắm");                   // sai kiểu: lúc chạy mới biết
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
100
999
Can not set int field Wallet.balance to java.lang.String
```

`private` ngăn được **lỗi vô ý**, không ngăn được người cố tình. Đó là lý do reflection phải dùng cẩn thận.

### 3.2. Gọi phương thức, và lỗi bị bọc

```java
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;

class Calculator {
    public int add(int a, int b) {
        return a + b;
    }

    public static String version() {
        return "1.0";
    }

    public int divide(int a, int b) {
        return a / b;
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        Calculator c = new Calculator();
        Method add = Calculator.class.getMethod("add", int.class, int.class);     // phải chỉ rõ kiểu tham số
        System.out.println(add.invoke(c, 2, 3));
        System.out.println(Calculator.class.getMethod("version").invoke(null));   // static: đối tượng là null

        try {
            Calculator.class.getMethod("divide", int.class, int.class).invoke(c, 1, 0);
        } catch (InvocationTargetException e) {
            System.out.println(e.getMessage() + " | cause: " + e.getCause());     // lỗi thật nằm bên trong
        }
        try {
            Calculator.class.getMethod("ad", int.class, int.class);
        } catch (NoSuchMethodException e) {
            System.out.println("NoSuchMethodException: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
5
1.0
null | cause: java.lang.ArithmeticException: / by zero
NoSuchMethodException: Calculator.ad(int,int)
```

**`InvocationTargetException`** nghĩa là: "gọi được rồi, nhưng chính phương thức đó ném lỗi". Lỗi thật là `getCause()`. Bạn sẽ gặp nó trong nhật ký của Spring khá thường xuyên: hãy kéo xuống dòng `Caused by`.

![Lỗi thật được bọc trong InvocationTargetException như hộp trong hộp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/annotations-and-reflection/02-invocation.png)

### 3.3. Tạo đối tượng

```java
import java.lang.reflect.Constructor;

record Point(int x, int y) { }

class Settings {
    String theme = "dark";

    private Settings() { }
}

public class Main {
    public static void main(String[] args) throws Exception {
        Constructor<Point> k = Point.class.getDeclaredConstructor(int.class, int.class);
        System.out.println(k.newInstance(3, 4));

        Constructor<Settings> hidden = Settings.class.getDeclaredConstructor();
        hidden.setAccessible(true);
        System.out.println(hidden.newInstance().theme);

        try {
            Point.class.getDeclaredConstructor();                 // record không có constructor rỗng
        } catch (NoSuchMethodException e) {
            System.out.println("no default constructor");
        }
    }
}
```

**Kết quả:**

```text
Point[x=3, y=4]
dark
no default constructor
```

Đây là lời giải thích cho lỗi quen thuộc *"No default constructor for entity"* của Hibernate: nó tạo đối tượng rỗng bằng reflection rồi mới điền từng trường, nên lớp `@Entity` phải có constructor không tham số.

---

## 4. Đọc record

`record` có cách soi riêng, gọn và **theo đúng thứ tự khai báo**:

```java
import java.lang.reflect.RecordComponent;
import java.util.List;

record Order(int id, String customer, List<String> items) { }

public class Main {
    public static void main(String[] args) throws Exception {
        Order o = new Order(7, "An", List.of("tea", "cake"));
        for (RecordComponent c : Order.class.getRecordComponents()) {
            System.out.println(c.getName() + ": " + c.getGenericType() + " = " + c.getAccessor().invoke(o));
        }
    }
}
```

**Kết quả:**

```text
id: int = 7
customer: class java.lang.String = An
items: java.util.List<java.lang.String> = [tea, cake]
```

Để ý `java.util.List<java.lang.String>`: kiểu generic **khai báo** trên trường và phương thức vẫn còn, dù [đối tượng lúc chạy đã bị xóa kiểu](../generics/05-type-erasure.md). Nhờ vậy Jackson biết phải tạo danh sách `String` chứ không phải danh sách bất kỳ.

---

## 5. Cái giá phải trả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Mất kiểm tra lúc biên dịch

Đổi tên trường `balance` thành `amount` bằng IDE: mọi chỗ gọi bình thường tự đổi theo. Còn chuỗi `"balance"` trong `getDeclaredField` thì không. Bạn chỉ biết khi chương trình đã chạy.

### 5.2. Chậm hơn

```java
import java.lang.reflect.Method;

public class Main {
    static int next(int x) {
        return x + 1;
    }

    public static void main(String[] args) throws Exception {
        int n = 5_000_000;
        long lookup = 0, invoke = 0;
        for (int round = 0; round < 3; round++) {                // vài vòng cho JIT nóng máy
            long t = System.nanoTime();
            int x = 0;
            for (int i = 0; i < n; i++) {
                x = (int) Main.class.getDeclaredMethod("next", int.class).invoke(null, x);   // tìm lại mỗi lần
            }
            lookup = System.nanoTime() - t;

            Method m = Main.class.getDeclaredMethod("next", int.class);
            t = System.nanoTime();
            x = 0;
            for (int i = 0; i < n; i++) {
                x = (int) m.invoke(null, x);                     // tìm một lần, dùng lại
            }
            invoke = System.nanoTime() - t;
        }
        System.out.printf("lookup + invoke: %d ns, invoke only: %d ns%n", lookup / n, invoke / n);
    }
}
```

**Kết quả:**

```text
lookup + invoke: 31 ns, invoke only: 8 ns
```

Số trên máy bạn sẽ khác, nhưng tỉ lệ thì tương tự: giữ `Method` lại dùng chung nhanh hơn vài lần so với tìm lại mỗi lần gọi. Lời gọi thường thì JIT chèn thẳng vào nơi gọi, gần như bằng 0. Bài học: **tìm một lần, nhớ lại dùng nhiều lần**. Framework đều làm vậy: soi hết lúc khởi động rồi cất vào `Map`.

Một mili giây là một triệu nano giây, mà một câu SQL thường mất cỡ mili giây. Vì vậy trong ứng dụng web, reflection hiếm khi là chỗ nghẽn.

### 5.3. Module có thể chặn

```java
import java.lang.reflect.Field;

public class Main {
    public static void main(String[] args) throws Exception {
        Field value = String.class.getDeclaredField("value");
        try {
            value.setAccessible(true);
        } catch (RuntimeException e) {
            System.out.println(e.getClass().getSimpleName());
            System.out.println(e.getMessage().split(": ", 2)[1]);
        }
    }
}
```

**Kết quả:**

```text
InaccessibleObjectException
module java.base does not "opens java.lang" to unnamed module @15db9742
```

Từ Java 9, thư viện chuẩn được chia thành module, và từ Java 17 chìa vạn năng **không mở được** phần bên trong của JDK. Thư viện cũ chạy trên Java 17 báo đúng lỗi này. Cách sửa tốt là **nâng phiên bản thư viện**. Chữa tạm: tham số `--add-opens java.base/java.lang=ALL-UNNAMED`.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Reflection có phá được Singleton không?

Được: gọi constructor `private` là ra đối tượng thứ hai. Cách chống: dùng [`enum`](../oop/11-enum.md) một phần tử. Java cấm hẳn việc tạo enum bằng reflection.

```java
import java.lang.reflect.Constructor;

class Single {
    static final Single INSTANCE = new Single();

    private Single() { }
}

enum SafeSingle { INSTANCE }

public class Main {
    public static void main(String[] args) throws Exception {
        Constructor<Single> k = Single.class.getDeclaredConstructor();
        k.setAccessible(true);
        System.out.println(k.newInstance() == Single.INSTANCE);

        Constructor<?> e = SafeSingle.class.getDeclaredConstructors()[0];
        e.setAccessible(true);
        try {
            e.newInstance("X", 1);
        } catch (IllegalArgumentException ex) {
            System.out.println(ex.getMessage());
        }
    }
}
```

**Kết quả:**

```text
false
Cannot reflectively create enum objects
```

### 6.2. Sửa trường final bằng reflection được không?

Trường `final` thường của lớp bình thường thì sửa được sau `setAccessible(true)`, nhưng code khác có thể vẫn dùng giá trị cũ vì JIT đã tối ưu. Trường `static final` và trường của `record` thì bị từ chối. Từ JDK 26, sửa trường `final` kiểu này còn bị cảnh báo, và sẽ bị cấm mặc định trong tương lai. Kết luận: đừng làm.

### 6.3. Spring quét annotation bằng reflection à?

Bước **tìm lớp** thì Spring đọc thẳng file `.class` mà chưa nạp, để khỏi tốn bộ nhớ cho các lớp không liên quan. Sau khi biết lớp nào là Bean, nó mới nạp rồi dùng reflection để tạo đối tượng, đọc `@Autowired`...

### 6.4. Khi nào nên tự dùng reflection?

Khi viết **công cụ chung** cho những lớp chưa biết trước: framework, thư viện, công cụ test. Trong code nghiệp vụ, hãy nghĩ tới interface, lambda, hoặc `Map<String, Supplier<...>>` trước.

### 6.5. MethodHandle và VarHandle là gì?

API mới hơn (Java 7 và 9) cho cùng mục đích, kiểm tra quyền **một lần** lúc lấy và được JIT tối ưu tốt hơn. Thư viện hiệu năng cao hay dùng. Từ JDK 18, `Method.invoke` bên trong cũng chạy bằng `MethodHandle`.

---

## 7. Ví dụ tổng hợp: đối tượng thành JSON

Bản thu nhỏ của Jackson: nhận **bất kỳ** đối tượng nào, đi qua từng trường, gặp đối tượng con thì đi tiếp vào trong.

```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.reflect.Field;
import java.lang.reflect.Modifier;
import java.util.ArrayList;
import java.util.Collection;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.stream.Collectors;

@Retention(RetentionPolicy.RUNTIME)
@interface JsonIgnore { }

@Retention(RetentionPolicy.RUNTIME)
@interface JsonName { String value(); }

class MiniJson {
    private static final Map<Class<?>, List<Field>> CACHE = new ConcurrentHashMap<>();   // soi một lần, nhớ lại

    static String write(Object o) {
        if (o == null || o instanceof Number || o instanceof Boolean) {
            return String.valueOf(o);
        }
        if (o instanceof CharSequence || o instanceof Character || o instanceof Enum<?>) {
            return quote(o.toString());
        }
        if (o instanceof Collection<?> c) {
            return c.stream().map(MiniJson::write).collect(Collectors.joining(",", "[", "]"));
        }
        if (o instanceof Map<?, ?> m) {
            return m.entrySet().stream().map(e -> quote(e.getKey().toString()) + ":" + write(e.getValue()))
                    .collect(Collectors.joining(",", "{", "}"));
        }
        return CACHE.computeIfAbsent(o.getClass(), MiniJson::scan).stream()
                .map(f -> quote(nameOf(f)) + ":" + write(read(f, o)))                    // đệ quy vào trong
                .collect(Collectors.joining(",", "{", "}"));
    }

    private static List<Field> scan(Class<?> type) {
        List<Field> fields = new ArrayList<>();
        for (Class<?> c = type; c != null && c != Object.class; c = c.getSuperclass()) {
            for (Field f : c.getDeclaredFields()) {
                if (!Modifier.isStatic(f.getModifiers()) && !f.isAnnotationPresent(JsonIgnore.class)) {
                    f.setAccessible(true);
                    fields.add(f);
                }
            }
        }
        return fields;
    }

    private static String nameOf(Field f) {
        JsonName n = f.getAnnotation(JsonName.class);
        return n == null ? f.getName() : n.value();
    }

    private static Object read(Field f, Object target) {
        try {
            return f.get(target);
        } catch (IllegalAccessException e) {
            throw new IllegalStateException("cannot read " + f, e);
        }
    }

    private static String quote(String s) {
        return "\"" + s.replace("\\", "\\\\").replace("\"", "\\\"").replace("\n", "\\n") + "\"";
    }
}

enum Level { GOLD }

record Address(String city, int zip) { }

class User {
    private final String name = "Nguyễn \"An\"";
    @JsonIgnore private final String password = "123";
    @JsonName("member_level") private final Level level = Level.GOLD;
    private final Address address = new Address("Huế", 49000);
    private final List<Integer> scores = List.of(8, 9);
}

public class Main {
    public static void main(String[] args) {
        System.out.println(MiniJson.write(new User()));
        System.out.println(MiniJson.write(Map.of("ok", true)));
    }
}
```

**Kết quả:**

```text
{"name":"Nguyễn \"An\"","member_level":"GOLD","address":{"city":"Huế","zip":49000},"scores":[8,9]}
{"ok":true}
```

Riêng `MiniJson` chưa tới sáu mươi dòng mà đã chạy được với **mọi** lớp. Thử nghĩ: nếu `User` có trường `Department`, và `Department` có danh sách `User` thì sao? Đệ quy vô tận, `StackOverflowError`. Đó chính là lỗi kinh điển khi trả thẳng `@Entity` hai chiều ra API, và là một lý do phải dùng DTO.

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. getClass hay kiểu khai báo?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> a = new ArrayList<>();
        List<Integer> b = new ArrayList<>();
        System.out.println(a.getClass().getSimpleName() + " " + (a.getClass() == b.getClass()));
    }
}
```

**Kết quả:**

```text
ArrayList true
```

`getClass` cho biết lớp thật (`ArrayList`), không phải kiểu biến (`List`). Kiểu `String` hay `Integer` đã bị xóa.

### 8.2. Tìm phương thức của cha

```java
class A {
    public void hello() { }
}

class B extends A { }

public class Main {
    public static void main(String[] args) throws Exception {
        System.out.println(B.class.getMethod("hello").getDeclaringClass().getSimpleName());
        try {
            B.class.getDeclaredMethod("hello");
        } catch (NoSuchMethodException e) {
            System.out.println("not declared in B");
        }
    }
}
```

**Kết quả:**

```text
A
not declared in B
```

### 8.3. int và Integer

```java
class Box {
    public void put(int x) {
        System.out.println("put " + x);
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        try {
            Box.class.getMethod("put", Integer.class);
        } catch (NoSuchMethodException e) {
            System.out.println("no put(Integer)");
        }
        Box.class.getMethod("put", int.class).invoke(new Box(), Integer.valueOf(5));
    }
}
```

**Kết quả:**

```text
no put(Integer)
put 5
```

Lúc **tìm** thì `int.class` và `Integer.class` là hai kiểu khác nhau. Lúc **gọi** thì `invoke` tự mở hộp giùm.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `getField` với trường `private` | `NoSuchFieldException`. Dùng `getDeclaredField` |
| 2 | Quên `setAccessible(true)` | `IllegalAccessException` |
| 3 | Chỉ đọc dòng đầu của `InvocationTargetException` | Không thấy lỗi thật. Xem `getCause()` |
| 4 | Tìm `Method` trong vòng lặp | Chậm. Tìm một lần rồi giữ lại |
| 5 | Trông vào thứ tự của `getDeclaredFields` | Không được bảo đảm. Tự sắp xếp, hoặc dùng `getRecordComponents` |
| 6 | `Class.forName` với tên do người dùng nhập | Kẻ xấu chọn lớp tùy ý. Chỉ cho phép danh sách định sẵn |
| 7 | Dùng reflection cho việc interface làm được | Khó đọc, mất kiểm tra kiểu |
| 8 | Lớp chỉ có constructor có tham số mà đưa cho Hibernate | "No default constructor" |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **`Class`** là bản vẽ. Lấy bằng `X.class`, `obj.getClass()`, `Class.forName`.
> - `getX` lấy phần `public` kể cả của cha. **`getDeclaredX`** lấy mọi thứ của riêng lớp đó.
> - `setAccessible(true)` để vượt `private`. Phần bên trong JDK thì không vượt được nữa.
> - `field.get/set`, `method.invoke`, `constructor.newInstance`.
> - Lỗi thật nằm trong `InvocationTargetException.getCause()`.
> - Tìm một lần, nhớ lại dùng nhiều lần.
> - Để **viết framework**, không phải để viết nghiệp vụ.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: toString tự động

Viết `describe(Object o)` in ra tên lớp và mọi trường theo thứ tự chữ cái, dạng `Car{speed=80, wheels=4}`.

**Kết quả cần in ra:**

```text
Car{speed=80, wheels=4}
```

<details>
<summary><b>Gợi ý</b></summary>

`getDeclaredFields()`, sắp theo `Field::getName`, `setAccessible(true)`, rồi `f.get(o)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.reflect.Field;
import java.util.Arrays;
import java.util.Comparator;
import java.util.StringJoiner;

class Car {
    private final int wheels = 4;
    private final int speed = 80;
}

public class Main {
    static String describe(Object o) throws IllegalAccessException {
        Field[] fields = o.getClass().getDeclaredFields();
        Arrays.sort(fields, Comparator.comparing(Field::getName));
        StringJoiner sj = new StringJoiner(", ", o.getClass().getSimpleName() + "{", "}");
        for (Field f : fields) {
            f.setAccessible(true);
            sj.add(f.getName() + "=" + f.get(o));
        }
        return sj.toString();
    }

    public static void main(String[] args) throws Exception {
        System.out.println(describe(new Car()));
    }
}
```

</details>

### 11.2. Vừa: Chép trường cùng tên

Viết `copy(Object from, Object to)` chép mọi trường **cùng tên và cùng kiểu** từ đối tượng này sang đối tượng kia (giống `BeanUtils.copyProperties` của Spring).

**Kết quả cần in ra** khi chép từ `UserEntity(id=1, name=An, passwordHash=...)` sang `UserDto`:

```text
UserDto{id=1, name=An, age=?}
```

<details>
<summary><b>Gợi ý</b></summary>

Với mỗi trường của `to`, thử tìm trường cùng tên trong `from`. Không có thì bỏ qua.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.reflect.Field;

class UserEntity {
    Long id = 1L;
    String name = "An";
    String passwordHash = "$2a$10$abc";
    int age = 20;
}

class UserDto {
    Long id;
    String name;
    String age = "?";

    @Override
    public String toString() {
        return "UserDto{id=" + id + ", name=" + name + ", age=" + age + "}";
    }
}

public class Main {
    static void copy(Object from, Object to) throws IllegalAccessException {
        for (Field target : to.getClass().getDeclaredFields()) {
            Field source;
            try {
                source = from.getClass().getDeclaredField(target.getName());
            } catch (NoSuchFieldException e) {
                continue;
            }
            if (source.getType() == target.getType()) {
                source.setAccessible(true);
                target.setAccessible(true);
                target.set(to, source.get(from));
            }
        }
    }

    public static void main(String[] args) throws Exception {
        UserDto dto = new UserDto();
        copy(new UserEntity(), dto);
        System.out.println(dto);
    }
}
```

`age` không được chép vì khác kiểu, và **không có lời cảnh báo nào**. Đổi tên một trường cũng im lặng mất dữ liệu như vậy. Vì thế nhiều nhóm chọn MapStruct: sinh code lúc biên dịch, sai tên là biết ngay.

</details>

### 11.3. Khó: Bảng lệnh từ phương thức

Viết `CommandRunner`: mọi phương thức `public` khai báo trong một lớp trở thành một lệnh. Nhận dòng chữ `"add 2 3"`, tìm phương thức cùng tên và cùng số tham số, đổi chuỗi sang đúng kiểu rồi gọi.

**Kết quả cần in ra:**

```text
add 2 3 -> 5
repeat ha 3 -> hahaha
half 5 -> 2.5
add two 3 -> bad number: For input string: "two"
repeat ha -1 -> failed: java.lang.IllegalArgumentException: count is negative: -1
drop users -> unknown command: drop
```

<details>
<summary><b>Gợi ý</b></summary>

`method.getParameterTypes()` cho biết cần đổi sang kiểu gì. Dùng một `Map<Class<?>, Function<String, Object>>` làm bảng đổi kiểu.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;
import java.util.Arrays;
import java.util.Map;
import java.util.function.Function;

class Commands {
    public int add(int a, int b) { return a + b; }

    public String repeat(String s, int times) { return s.repeat(times); }

    public double half(double x) { return x / 2; }
}

class CommandRunner {
    private static final Map<Class<?>, Function<String, Object>> CONVERTERS = Map.of(
            int.class, Integer::parseInt, double.class, Double::parseDouble, String.class, s -> s);
    private final Object target;

    CommandRunner(Object target) {
        this.target = target;
    }

    String run(String line) {
        String[] parts = line.split(" ");
        String[] args = Arrays.copyOfRange(parts, 1, parts.length);
        for (Method m : target.getClass().getDeclaredMethods()) {
            if (!m.getName().equals(parts[0]) || m.getParameterCount() != args.length) {
                continue;
            }
            try {
                Object[] values = new Object[args.length];
                for (int i = 0; i < args.length; i++) {
                    values[i] = CONVERTERS.get(m.getParameterTypes()[i]).apply(args[i]);
                }
                return String.valueOf(m.invoke(target, values));
            } catch (NumberFormatException e) {
                return "bad number: " + e.getMessage();
            } catch (InvocationTargetException e) {
                return "failed: " + e.getCause();
            } catch (IllegalAccessException e) {
                throw new IllegalStateException(e);
            }
        }
        return "unknown command: " + parts[0];
    }
}

public class Main {
    public static void main(String[] args) {
        CommandRunner r = new CommandRunner(new Commands());
        for (String line : new String[]{"add 2 3", "repeat ha 3", "half 5", "add two 3", "repeat ha -1", "drop users"}) {
            System.out.println(line + " -> " + r.run(line));
        }
    }
}
```

`@RequestMapping("/add")` cùng `@RequestParam int a` của Spring MVC chính là ý tưởng này: tìm phương thức theo địa chỉ, đổi chuỗi trong URL sang đúng kiểu tham số, rồi `invoke`.

</details>

---

## 12. Câu hỏi ôn tập

### Class

<details>
<summary><b>Câu 1:</b> Reflection là gì?</summary>

Khả năng để chương trình xem và thao tác cấu trúc của chính nó lúc đang chạy: liệt kê trường, gọi phương thức, tạo đối tượng.

</details>

<details>
<summary><b>Câu 2:</b> Ba cách lấy đối tượng <code>Class</code>?</summary>

`Student.class`, `student.getClass()`, và `Class.forName("com.shop.Student")`.

</details>

<details>
<summary><b>Câu 3:</b> <code>"a".getClass() == String.class</code> ra gì?</summary>

`true`. Mỗi lớp chỉ có một đối tượng `Class` (với cùng một class loader).

</details>

<details>
<summary><b>Câu 4:</b> <code>List&lt;String&gt; list = new ArrayList&lt;&gt;()</code> thì <code>list.getClass()</code> là gì?</summary>

`ArrayList`. `getClass` trả về lớp thật của đối tượng, không phải kiểu của biến.

</details>

### Soi

<details>
<summary><b>Câu 5:</b> <code>getFields</code> và <code>getDeclaredFields</code> khác nhau thế nào?</summary>

Cái đầu lấy trường `public`, kể cả của cha. Cái sau lấy mọi trường của riêng lớp đó, kể cả `private`.

</details>

<details>
<summary><b>Câu 6:</b> Lấy cả trường <code>private</code> của lớp cha thế nào?</summary>

Đi ngược bằng `getSuperclass()` và gọi `getDeclaredFields()` ở từng tầng.

</details>

<details>
<summary><b>Câu 7:</b> Thứ tự của <code>getDeclaredMethods()</code> có được bảo đảm không?</summary>

Không. Cần ổn định thì tự sắp xếp.

</details>

<details>
<summary><b>Câu 8:</b> Với <code>record</code> nên dùng phương thức nào?</summary>

`getRecordComponents()`. Nó trả về theo đúng thứ tự khai báo.

</details>

<details>
<summary><b>Câu 9:</b> Kiểu generic của một trường có đọc được lúc chạy không?</summary>

Có, bằng `getGenericType()`. Kiểu khai báo vẫn được lưu trong file `.class`, chỉ có đối tượng là bị xóa kiểu.

</details>

### Làm

<details>
<summary><b>Câu 10:</b> <code>setAccessible(true)</code> để làm gì?</summary>

Xin bỏ qua kiểm tra `private`, để đọc, ghi hay gọi được từ bên ngoài.

</details>

<details>
<summary><b>Câu 11:</b> Gọi phương thức <code>static</code> bằng reflection thế nào?</summary>

`method.invoke(null, args)`, vì không cần đối tượng.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao <code>getMethod</code> cần kiểu tham số?</summary>

Vì có thể có nhiều phương thức cùng tên (nạp chồng). Tên và kiểu tham số mới xác định được một phương thức.

</details>

<details>
<summary><b>Câu 13:</b> <code>int.class</code> và <code>Integer.class</code> có giống nhau không?</summary>

Không. Tìm `getMethod("put", Integer.class)` sẽ không thấy `put(int)`.

</details>

<details>
<summary><b>Câu 14:</b> <code>InvocationTargetException</code> nghĩa là gì?</summary>

Phương thức được gọi đã ném lỗi. Lỗi thật nằm trong `getCause()`.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao <code>@Entity</code> cần constructor không tham số?</summary>

Hibernate tạo đối tượng rỗng bằng reflection rồi mới điền từng trường.

</details>

<details>
<summary><b>Câu 16:</b> Tạo đối tượng qua constructor có tham số thế nào?</summary>

`getDeclaredConstructor(int.class, int.class).newInstance(3, 4)`.

</details>

### Cái giá

<details>
<summary><b>Câu 17:</b> Kể ba nhược điểm của reflection?</summary>

Mất kiểm tra lúc biên dịch, chậm hơn lời gọi thường, và phá tính đóng gói.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao đổi tên trường bằng IDE có thể làm hỏng code dùng reflection?</summary>

Tên nằm trong chuỗi, như `"balance"`, IDE không chắc chắn đổi theo và trình biên dịch không kiểm tra.

</details>

<details>
<summary><b>Câu 19:</b> Cách giảm chi phí của reflection?</summary>

Tìm `Field`, `Method` một lần rồi giữ lại trong `Map` để dùng nhiều lần.

</details>

<details>
<summary><b>Câu 20:</b> Trong ứng dụng web, reflection có thường là chỗ nghẽn không?</summary>

Hiếm khi. Một câu SQL hay một lời gọi mạng tốn hơn hàng nghìn lần.

</details>

<details>
<summary><b>Câu 21:</b> <code>InaccessibleObjectException</code> xảy ra khi nào?</summary>

Khi đụng vào phần bên trong của một module không mở, như `String.value` từ Java 17. Nên nâng phiên bản thư viện.

</details>

<details>
<summary><b>Câu 22:</b> <code>--add-opens</code> là gì?</summary>

Tham số mở một package của module cho reflection. Chỉ nên dùng tạm thời.

</details>

### Chi tiết

<details>
<summary><b>Câu 23:</b> Reflection phá Singleton thế nào?</summary>

Gọi constructor `private` sau `setAccessible(true)` để tạo đối tượng thứ hai.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao Singleton bằng <code>enum</code> thì an toàn?</summary>

Java cấm tạo enum bằng reflection, ném `IllegalArgumentException`.

</details>

<details>
<summary><b>Câu 25:</b> Có nên sửa trường <code>final</code> bằng reflection không?</summary>

Không. Code đã tối ưu có thể vẫn dùng giá trị cũ, và Java đang siết dần việc này.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao <code>Class.forName</code> với chuỗi người dùng nhập là nguy hiểm?</summary>

Người dùng chọn được lớp tùy ý để nạp và chạy khối `static`. Chỉ cho phép danh sách định sẵn.

</details>

### Vận dụng

<details>
<summary><b>Câu 27:</b> Jackson chuyển một lớp chưa từng biết thành JSON bằng cách nào?</summary>

Soi các getter và trường của lớp đó, đọc giá trị, gặp đối tượng con thì làm tiếp vào trong.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao trả thẳng hai <code>@Entity</code> trỏ qua lại ra JSON lại bị <code>StackOverflowError</code>?</summary>

Bộ chuyển đi từ cái này sang cái kia rồi quay lại mãi mãi. Dùng DTO để cắt vòng.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào nên tự dùng reflection?</summary>

Khi viết công cụ chung cho các lớp chưa biết trước. Code nghiệp vụ thì dùng interface hoặc lambda.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao nhiều nhóm chọn MapStruct thay cho chép trường bằng reflection?</summary>

MapStruct sinh code lúc biên dịch, nên sai tên hay sai kiểu là thấy ngay, và chạy nhanh như code tự viết.

</details>

---

| [« Bài 1: Annotation](./01-annotations.md) | [Về đầu trang](#bài-2-reflection-reflection-api) | [Bài 3: Dynamic proxy »](./03-dynamic-proxy.md) |
| :--- | :---: | ---: |
