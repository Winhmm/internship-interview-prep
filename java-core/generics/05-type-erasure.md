# Bài 5: Xóa kiểu (Type Erasure)

> **Java Core · Generics · Bài 5/6**
>
> Vì sao không viết được `new T()`? Vì sao `if (list instanceof List<String>)` bị cấm? Vì sao hai phương thức `save(List<String>)` và `save(List<Integer>)` không đứng chung được? Ba câu hỏi, **một** câu trả lời: Java **bóc hết nhãn** sau khi biên dịch xong. Bài này cho bạn thấy tận mắt chuyện đó trong file `.class`, liệt kê mọi hệ quả, và quan trọng nhất: chỉ cách đi vòng qua từng cái.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích được type erasure, câu phỏng vấn generics hay gặp nhất
- [x] Biết mọi thứ generics không làm được, và cách thay thế
- [x] Dùng `Class<T>` và `Supplier<T>` để tạo đối tượng kiểu `T`
- [x] Hiểu heap pollution và khi nào được phép `@SuppressWarnings("unchecked")`
- [x] Hiểu vì sao Jackson phải dùng `TypeReference<List<User>>() {}`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Xóa kiểu))
    Là gì
      T thành Object
      Có giới hạn thì thành giới hạn
      Java tự chèn ép kiểu
    Hệ quả
      Không new T
      Không instanceof List của String
      Không mảng generic
      Không nạp chồng trùng
    Đi vòng
      Class của T
      Supplier của T
      Truyền hàm tạo mảng
    Không bị xóa
      Khai báo trường
      Lớp cha
      TypeReference
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **bóc nhãn ở cổng xưởng**: kiểm tra xong xuôi rồi mới bóc, nên hộp ra khỏi cổng vẫn đúng đồ, chỉ là không ai đọc được nhãn nữa.
> 2. Khi dạy, cho học sinh tự chạy `javap` ở [mục 1.2](#12-nhìn-tận-mắt). Thấy chữ `Object` nằm trong file `.class` là khỏi phải tranh luận.
> 3. Đừng học thuộc danh sách "không làm được". Với mỗi điều, hỏi: "lúc chạy, Java có biết `T` là gì không?". Không biết thì không làm được.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1](./01-generic-classes.md) tới [Bài 4](./04-wildcards.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21, kể cả những ví dụ cố tình sai.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuyện gì xảy ra với T?](#1-chuyện-gì-xảy-ra-với-t)
2. [Những thứ không làm được](#2-những-thứ-không-làm-được)
3. [Đi vòng thế nào?](#3-đi-vòng-thế-nào)
4. [Cảnh báo unchecked và heap pollution](#4-cảnh-báo-unchecked-và-heap-pollution)
5. [Thứ không bị xóa](#5-thứ-không-bị-xóa)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: kho cài đặt an toàn kiểu](#8-ví-dụ-tổng-hợp-kho-cài-đặt-an-toàn-kiểu)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bên trong xưởng cô Tư, hộp nào cũng có nhãn: "BÁNH", "GIÀY", "SÁCH". Chú bảo vệ kiểm tra từng cái, bỏ nhầm là trả lại.

Nhưng ở **cổng ra**, có một quy định từ thời mới mở xưởng: xe tải của khách cũ chỉ nhận **hộp trơn không nhãn**. Xưởng không muốn mất những khách đó. Vậy là trước khi lên xe, hộp nào cũng bị **bóc nhãn**.

Có sao không? Không sao, vì mọi thứ đã được kiểm tra **trước khi** bóc. Hộp bánh vẫn là bánh.

Chỉ có vài chuyện bất tiện:

- Người ở bến xe hỏi *"trong mấy hộp này, hộp nào là hộp BÁNH?"* Không ai trả lời được. Muốn biết phải mở ra xem.
- Có người đứng ở bến nói *"làm cho tôi thêm một món giống trong hộp này"*. Giống cái gì? Nhãn đâu mà biết.
- Cô Tư nghĩ ra cách: ai cần thì **ghi riêng một tờ giấy**, kẹp bên ngoài: "hộp này là BÁNH". Tờ giấy đó không thuộc về cái hộp, nên không bị bóc.

Và đây là phần tương ứng:

- Bóc nhãn ở cổng là **type erasure**, xảy ra lúc **biên dịch xong**.
- "Xe tải của khách cũ" là **code viết trước Java 5**, vẫn phải chạy được.
- Bến xe là **lúc chạy** (runtime).
- Tờ giấy kẹp ngoài là **`Class<T>`**.

![Trong xưởng hộp nào cũng có nhãn, qua cổng thì bị bóc, tờ giấy kẹp ngoài thì còn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/05-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Type erasure (xóa kiểu)** | Trình biên dịch bỏ thông tin generics sau khi kiểm tra xong | Bóc nhãn ở cổng |
| **Bytecode** | Nội dung file `.class`, thứ máy ảo thật sự chạy | Hộp trên xe tải |
| **Runtime (lúc chạy)** | Khi chương trình đang chạy | Ở bến xe |
| **`Class<T>`** | Đối tượng đại diện cho một lớp: `String.class` | Tờ giấy kẹp ngoài |
| **Heap pollution** | Biến ghi nhãn này nhưng bên trong chứa thứ khác | Hộp "BÁNH" đựng giày |
| **Unchecked cast** | Ép kiểu mà lúc chạy không ai kiểm tra được | Tự dán nhãn mà không mở hộp ra xem |
| **Reifiable** | Kiểu còn đầy đủ thông tin lúc chạy | Đồ không cần nhãn cũng nhận ra |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 3.2 | Hiểu xóa kiểu và đi vòng qua những lỗi hay gặp |
| **Lần hai** | 3.3, 4, 8 | Làm việc với mảng, cảnh báo unchecked, `Class<T>` |
| **Khi ôn phỏng vấn** | 5, 6, 7 | Giải thích `TypeReference`, bridge method |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuyện gì xảy ra với T?

### 1.1. Hai bước của trình biên dịch

Khi biên dịch, Java làm hai việc, đúng thứ tự:

1. **Kiểm tra** mọi thứ với đầy đủ thông tin kiểu. Sai là dừng.
2. **Xóa**: thay `T` bằng `Object` (hoặc bằng giới hạn của nó), và **chèn ép kiểu** vào những chỗ lấy ra.

Bạn viết như bên trái, file `.class` chứa thứ tương đương bên phải:

| Bạn viết | Sau khi xóa |
| :--- | :--- |
| `class Box<T> { T item; }` | `class Box { Object item; }` |
| `class Stats<N extends Number> { N max; }` | `class Stats { Number max; }` |
| `Box<String> b = new Box<>();` | `Box b = new Box();` |
| `String s = b.get();` | `String s = (String) b.get();` |

![Trước khi biên dịch có hai lớp hộp khác nhãn, sau khi xóa chỉ còn một lớp Box chứa Object](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/05-erasure.png)

Tức là generics cho bạn **đúng thứ code** mà ngày xưa người ta phải viết tay với `Object`, chỉ khác là phần ép kiểu do máy viết, và máy đã kiểm tra trước nên không sai.

### 1.2. Nhìn tận mắt

```java
class Box<T> {
    private T item;

    void put(T item) {
        this.item = item;
    }

    T get() {
        return item;
    }
}

class Stats<N extends Number> {
    N max;
}

public class Main {
    public static void main(String[] args) {
        Box<String> box = new Box<>();
        box.put("tea");
        String s = box.get();
        System.out.println(s);
    }
}
```

```console
$ javac Main.java
$ javap -s -p Box.class | grep -A1 -E 'item|put|get' | grep descriptor
    descriptor: Ljava/lang/Object;
    descriptor: (Ljava/lang/Object;)V
    descriptor: ()Ljava/lang/Object;
$ javap -s -p Stats.class | grep -A1 max
  N max;
    descriptor: Ljava/lang/Number;
$ javap -c Main.class | grep -E 'Box.get|checkcast'
      15: invokevirtual #16                 // Method Box.get:()Ljava/lang/Object;
      18: checkcast     #20                 // class java/lang/String
```

`javap` là công cụ đi kèm JDK để đọc file `.class`. Ba điều nhìn thấy được:

- Trường và phương thức của `Box` đều dùng `Ljava/lang/Object;`. Chữ `T` đã biến mất.
- Trong `Stats`, `N` thành `Number`, vì có giới hạn.
- Trong `main`, ngay sau khi gọi `Box.get` có lệnh **`checkcast String`**: đó là phép ép kiểu máy tự chèn.

### 1.3. Vì sao Java làm vậy?

Generics ra đời ở Java 5 (năm 2004), khi đã có rất nhiều thư viện dùng `List` trần. Xóa kiểu cho phép code cũ và code mới **chạy chung** mà không ai phải viết lại: với máy ảo, `List<String>` và `List` là cùng một thứ. C# chọn cách khác, giữ kiểu lại lúc chạy, và phải làm thêm một bộ collection mới bên cạnh bộ cũ.

---

## 2. Những thứ không làm được

Mọi điều dưới đây đều có chung lý do: **lúc chạy, không ai biết `T` là gì**.

### 2.1. Không hỏi được kiểu bên trong

```java
import java.util.List;

public class Main {
    static void check(Object o) {
        if (o instanceof List<String>) {
            System.out.println("a list of strings");
        }
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:5: error: Object cannot be safely cast to List<String>
        if (o instanceof List<String>) {
            ^
```

Lúc chạy chỉ biết đó là `List`. Hỏi được tới đó thôi: `o instanceof List<?>`. Muốn biết chắc bên trong thì phải **mở ra xem từng phần tử**:

```java
import java.util.List;

public class Main {
    static boolean isListOfStrings(Object o) {
        return o instanceof List<?> list && list.stream().allMatch(x -> x instanceof String);
    }

    public static void main(String[] args) {
        System.out.println(isListOfStrings(List.of("a", "b")) + " " + isListOfStrings(List.of("a", 1))
                + " " + isListOfStrings(List.of()));
    }
}
```

**Kết quả:**

```text
true false true
```

Danh sách rỗng ra `true`, và không có cách nào biết ban đầu nó được khai báo là gì.

### 2.2. Không tạo được T

```java
class Factory<T> {
    T create() {
        return new T();
    }

    T[] createArray(int size) {
        return new T[size];
    }
}

public class Main {
}
```

**Lỗi biên dịch:**

```text
Main.java:3: error: unexpected type
        return new T();
                   ^
  required: class
  found:    type parameter T
  where T is a type-variable:
    T extends Object declared in class Factory
Main.java:7: error: generic array creation
        return new T[size];
               ^
```

Lúc chạy `new T()` sẽ thành `new Object()`, chắc chắn không phải thứ bạn muốn. Hơn nữa, `T` có thể là lớp không có constructor rỗng. Cách thay thế ở mục 3.

### 2.3. Không nạp chồng chỉ khác nhau phần trong dấu nhọn

```java
import java.util.List;

class Printer {
    void print(List<String> names) { }

    void print(List<Integer> numbers) { }
}

public class Main {
}
```

**Lỗi biên dịch:**

```text
Main.java:6: error: name clash: print(List<Integer>) and print(List<String>) have the same erasure
    void print(List<Integer> numbers) { }
         ^
```

Sau khi xóa, cả hai đều thành `print(List)`. Đặt tên khác nhau: `printNames`, `printNumbers`. Đã gặp ở [bài nạp chồng](../oop/05-method-overloading.md).

### 2.4. Bảng đầy đủ

| Không viết được | Vì sao | Thay bằng |
| :--- | :--- | :--- |
| `new T()` | Không biết tạo gì | `Supplier<T>` |
| `new T[10]` | Mảng cần biết kiểu phần tử lúc tạo | `List<T>`, hoặc nhận hàm tạo mảng |
| `x instanceof T` | Không biết hỏi gì | `type.isInstance(x)` với `Class<T> type` |
| `x instanceof List<String>` từ một `Object` | Nhãn đã bóc | `x instanceof List<?>` |
| `T.class`, `List<String>.class` | Chỉ có một `List.class` | Nhận `Class<T>`, hoặc `TypeReference` ở mục 5 |
| Trường `static T` | Cả lớp dùng chung | Bỏ `static` |
| `catch (T e)` | Phải chọn nhánh `catch` lúc chạy | Bắt lớp cha rồi kiểm tra |
| `class MyError<T> extends Exception` | Như trên | Bỏ `<T>`, xem [Exceptions bài 4](../exceptions/04-custom-exceptions.md) |
| `List<int>` | `int` không thay bằng `Object` được | `List<Integer>` |

---

## 3. Đi vòng thế nào?

### 3.1. `Class<T>`: tờ giấy kẹp ngoài

`String.class` là một đối tượng kiểu `Class<String>`. Truyền nó vào là đã đưa được thông tin kiểu xuống tận lúc chạy:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static <T> List<T> onlyOfType(List<?> items, Class<T> type) {
        List<T> result = new ArrayList<>();
        for (Object item : items) {
            if (type.isInstance(item)) {                   // thay cho: item instanceof T
                result.add(type.cast(item));               // thay cho: (T) item, và có kiểm tra thật
            }
        }
        return result;
    }

    public static void main(String[] args) {
        List<Object> mixed = List.of("tea", 1, "cake", 2.5, 3);
        List<String> words = onlyOfType(mixed, String.class);
        List<Integer> numbers = onlyOfType(mixed, Integer.class);
        System.out.println(words + " " + numbers);
        System.out.println(onlyOfType(mixed, Number.class));

        try {
            Integer wrong = Integer.class.cast("tea");
        } catch (ClassCastException e) {
            System.out.println("cast() really checks: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
[tea, cake] [1, 3]
[1, 2.5, 3]
cast() really checks: Cannot cast java.lang.String to java.lang.Integer
```

Tham số `Class<T>` làm **hai việc cùng lúc**: cho trình biên dịch biết `T` là gì (nên kết quả là `List<String>`), và cho lúc chạy một vật để hỏi. Vì vậy bạn gặp nó khắp nơi: `objectMapper.readValue(json, User.class)`, `context.getBean(UserService.class)`.

![Tờ giấy Class của String làm hai việc: báo kiểu cho trình biên dịch và cho lúc chạy một vật để hỏi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/05-class-token.png)

### 3.2. `Supplier<T>`: đưa luôn cách tạo

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Supplier;

class Pool<T> {
    private final List<T> free = new ArrayList<>();
    private final Supplier<T> creator;
    private int created;

    Pool(Supplier<T> creator) {
        this.creator = creator;
    }

    T borrow() {
        if (free.isEmpty()) {
            created++;
            return creator.get();                          // thay cho: new T()
        }
        return free.remove(free.size() - 1);
    }

    void giveBack(T item) {
        free.add(item);
    }

    int created() {
        return created;
    }
}

public class Main {
    public static void main(String[] args) {
        Pool<StringBuilder> pool = new Pool<>(StringBuilder::new);
        for (int i = 0; i < 5; i++) {
            StringBuilder sb = pool.borrow();
            sb.setLength(0);
            sb.append("job ").append(i);
            pool.giveBack(sb);
        }
        System.out.println("5 jobs, created " + pool.created());
    }
}
```

**Kết quả:**

```text
5 jobs, created 1
```

`StringBuilder::new` là "cách tạo một `StringBuilder`". Cần tham số thì dùng `Function<A, T>`. Cách này **tốt hơn** `type.getDeclaredConstructor().newInstance()`: không cần reflection, và constructor không tồn tại thì báo lỗi ngay lúc biên dịch.

### 3.3. Mảng của T

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.function.IntFunction;

class GrowingArray<T> {
    private Object[] data = new Object[2];                 // bên trong dùng Object[], như ArrayList
    private int size;

    void add(T item) {
        if (size == data.length) {
            data = Arrays.copyOf(data, size * 2);
        }
        data[size++] = item;
    }

    @SuppressWarnings("unchecked")                         // an toàn: chỉ add(T) mới ghi vào data
    T get(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException(index);
        }
        return (T) data[index];
    }

    T[] toArray(IntFunction<T[]> creator) {                // người gọi đưa cách tạo mảng
        T[] result = creator.apply(size);
        System.arraycopy(data, 0, result, 0, size);
        return result;
    }
}

public class Main {
    public static void main(String[] args) {
        GrowingArray<String> a = new GrowingArray<>();
        for (String s : List.of("tea", "milk", "cola")) {
            a.add(s);
        }
        System.out.println(a.get(2).toUpperCase());

        String[] array = a.toArray(String[]::new);
        System.out.println(array.length + " " + array.getClass().getSimpleName());

        String[] fromList = new ArrayList<>(List.of("x", "y")).toArray(String[]::new);     // JDK cũng làm vậy
        System.out.println(Arrays.toString(fromList));
    }
}
```

**Kết quả:**

```text
COLA
3 String[]
[x, y]
```

`String[]::new` nghĩa là "cho tôi số lượng, tôi tạo mảng `String`". Đó là lý do `list.toArray(String[]::new)` có hình dạng kỳ lạ như vậy.

> [!TIP]
> Trong lớp generic, lựa chọn đầu tiên luôn là **`List<T>`**. Chỉ dùng mảng khi thật sự cần tốc độ.

---

## 4. Cảnh báo unchecked và heap pollution

### 4.1. Ép kiểu mà không ai kiểm tra

```java
import java.util.List;

public class Main {
    @SuppressWarnings("unchecked")
    static <T> List<T> trustMe(List<?> list) {
        return (List<T>) list;                             // lúc chạy thành: return list;
    }

    public static void main(String[] args) {
        List<Integer> numbers = trustMe(List.of("not a number"));      // không lỗi gì cả!
        System.out.println("size " + numbers.size() + ", content " + numbers);
        try {
            int first = numbers.get(0);
            System.out.println(first);
        } catch (ClassCastException e) {
            System.out.println("exploded far away from the mistake");
        }
    }
}
```

**Kết quả:**

```text
size 1, content [not a number]
exploded far away from the mistake
```

Dòng `(List<T>) list` trông như một phép kiểm tra, nhưng sau khi xóa kiểu thì nó **không làm gì cả**. `(T) value` cũng vậy. Một danh sách chữ mang nhãn `List<Integer>`, in ra vẫn bình thường, tới lúc lấy ra dùng mới nổ. Tình trạng "nhãn một đằng, đồ một nẻo" này gọi là **heap pollution**.

### 4.2. Khi nào được phép @SuppressWarnings?

Chỉ khi bạn **tự chứng minh được** là an toàn mà trình biên dịch không thấy được. Như `GrowingArray` ở trên: chỉ có `add(T)` ghi vào mảng, nên thứ lấy ra chắc chắn là `T`. Ba quy tắc:

1. Đặt ở phạm vi **nhỏ nhất**: một biến, một phương thức. Không bao giờ đặt lên cả lớp.
2. Viết **lý do** vì sao an toàn, ngay bên cạnh.
3. Không chứng minh được thì đổi thiết kế: nhận thêm `Class<T>` và dùng `type.cast(...)`.

---

## 5. Thứ không bị xóa

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Thông tin generics bị xóa khỏi **đối tượng**, nhưng vẫn còn ghi trong **khai báo** của lớp: kiểu của trường, tham số phương thức, và lớp cha. Đọc lại được bằng reflection:

```java
import java.lang.reflect.ParameterizedType;
import java.lang.reflect.Type;
import java.util.List;
import java.util.Map;

abstract class TypeReference<T> {                          // giống của Jackson, rút gọn
    Type type() {
        var parent = (ParameterizedType) getClass().getGenericSuperclass();
        return parent.getActualTypeArguments()[0];
    }
}

public class Main {
    Map<String, List<Integer>> scores;

    public static void main(String[] args) throws Exception {
        System.out.println(Main.class.getDeclaredField("scores").getGenericType());        // đọc từ khai báo trường

        var ref = new TypeReference<List<String>>() { };                                   // chú ý cặp { }
        System.out.println(ref.type());
    }
}
```

**Kết quả:**

```text
java.util.Map<java.lang.String, java.util.List<java.lang.Integer>>
java.util.List<java.lang.String>
```

Mẹo nằm ở cặp ngoặc nhọn `{ }`: nó tạo ra một **lớp con vô danh** của `TypeReference<List<String>>`. Lớp con ghi rõ cha của nó là ai, nên thông tin `List<String>` nằm lại trong file `.class`.

Bây giờ bạn hiểu dòng code hay gặp này:

```java
List<User> users = mapper.readValue(json, new TypeReference<List<User>>() { });
```

Viết `mapper.readValue(json, List.class)` thì Jackson chỉ biết "một danh sách gì đó", nên trả về danh sách các `LinkedHashMap`. Bạn gọi `users.get(0).getName()` là `ClassCastException`. Lỗi này **rất nhiều người** từng gặp. `RestClient` của Spring có `ParameterizedTypeReference` với cùng một mẹo, xem [bài gọi API ngoài trong Spring Boot](../../spring-boot/advanced/09-files-email-and-external-apis.md).

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Bridge method

Lớp `Name implements Comparable<Name>` viết `compareTo(Name)`. Nhưng sau khi xóa, interface đòi `compareTo(Object)`. Trình biên dịch tự sinh thêm một phương thức cầu nối:

```java
import java.lang.reflect.Method;
import java.util.Arrays;
import java.util.Comparator;

class Name implements Comparable<Name> {
    public int compareTo(Name other) {
        return 0;
    }
}

public class Main {
    public static void main(String[] args) {
        Arrays.stream(Name.class.getDeclaredMethods())
                .sorted(Comparator.comparing(Method::isBridge))
                .forEach(m -> System.out.println("compareTo(" + m.getParameterTypes()[0].getSimpleName()
                        + "), bridge " + m.isBridge()));
    }
}
```

**Kết quả:**

```text
compareTo(Name), bridge false
compareTo(Object), bridge true
```

Bản `compareTo(Object)` chỉ ép kiểu rồi gọi bản của bạn. Đọc thêm ở [bài ghi đè](../oop/04-method-overriding.md).

### 6.2. Kiểu nào còn nguyên lúc chạy?

Gọi là **reifiable**: kiểu nguyên thủy, lớp không generic (`String`), raw type, `List<?>`, và mảng của những thứ đó. Chỉ những kiểu này mới tạo được mảng: `new List<?>[3]` thì được, `new List<String>[3]` thì không.

### 6.3. Có ảnh hưởng tốc độ không?

Không đáng kể. Phép ép kiểu máy chèn vào cực rẻ. Cái tốn hơn là phải dùng `Integer` thay cho `int`, vì mỗi số là một đối tượng. Dữ liệu số rất lớn thì dùng `int[]` hoặc `IntStream`.

### 6.4. Vậy generics có vô dụng lúc chạy không?

Mục đích của nó là giúp **trước khi chạy**. Chương trình đã biên dịch mà không có cảnh báo `unchecked` nào thì sẽ **không** có `ClassCastException` do generics. Đó là lời bảo đảm rất đáng giá.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Ba phép so sánh

```java
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> a = new ArrayList<>();
        List<Integer> b = new ArrayList<>();
        List<String> c = new LinkedList<>();
        System.out.println((a.getClass() == b.getClass()) + " " + (a.getClass() == c.getClass()) + " " + a.equals(b));
    }
}
```

**Kết quả:**

```text
true false true
```

`a` và `b` cùng là `ArrayList` lúc chạy. `equals` của `List` so nội dung, hai danh sách rỗng thì bằng nhau, dù một bên là chữ, một bên là số.

### 7.2. Nổ ở đâu?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    @SuppressWarnings({"unchecked", "rawtypes"})
    public static void main(String[] args) {
        List<String> names = new ArrayList<>();
        ((List) names).add(42);
        System.out.println("1. " + names);
        Object o = names.get(0);
        System.out.println("2. " + o);
        try {
            String s = names.get(0);
            System.out.println("3. " + s);
        } catch (ClassCastException e) {
            System.out.println("3. boom");
        }
    }
}
```

**Kết quả:**

```text
1. [42]
2. 42
3. boom
```

Cùng một lời gọi `names.get(0)`: gán vào `Object` thì máy không chèn ép kiểu, nên yên ổn. Gán vào `String` thì có, nên nổ.

### 7.3. Varargs generic

```java
import java.util.Arrays;

public class Main {
    static <T> T[] pack(T... items) {
        return items;                                      // đưa mảng varargs ra ngoài: nguy hiểm
    }

    static <T> T[] two(T a, T b) {
        return pack(a, b);                                 // ở đây T là gì? mảng tạo ra là Object[]
    }

    public static void main(String[] args) {
        System.out.println(Arrays.toString(pack("a", "b")));
        try {
            String[] result = two("a", "b");
            System.out.println(result.length);
        } catch (ClassCastException e) {
            System.out.println("Object[] is not String[]");
        }
    }
}
```

**Kết quả:**

```text
[a, b]
Object[] is not String[]
```

Trong `two`, trình biên dịch chỉ biết `T`, sau khi xóa là `Object`, nên nó tạo mảng `Object[]`. Ra tới `main`, máy ép sang `String[]` và hỏng. Đây là lý do có cảnh báo ở [bài 2, mục 5.2](./02-generic-methods.md#52-varargs-và-generics): đừng bao giờ đưa mảng varargs generic ra ngoài.

---

## 8. Ví dụ tổng hợp: kho cài đặt an toàn kiểu

Một `Map<String, Object>` để cất cài đặt thì lấy ra phải ép kiểu, gõ nhầm tên khóa cũng không ai báo. Hãy cho **mỗi khóa mang theo kiểu của nó**:

```java
import java.time.Duration;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.function.Function;

final class Key<T> {                                                   // khóa biết kiểu của giá trị
    private final String name;
    private final Class<T> type;
    private final T defaultValue;
    private final Function<String, T> parser;

    private Key(String name, Class<T> type, T defaultValue, Function<String, T> parser) {
        this.name = name;
        this.type = type;
        this.defaultValue = defaultValue;
        this.parser = parser;
    }

    static <T> Key<T> of(String name, Class<T> type, T defaultValue, Function<String, T> parser) {
        return new Key<>(name, type, defaultValue, parser);
    }

    String name() {
        return name;
    }

    Class<T> type() {
        return type;
    }

    T defaultValue() {
        return defaultValue;
    }

    T parse(String text) {
        return parser.apply(text);
    }
}

class Settings {
    static final Key<Integer> PORT = Key.of("port", Integer.class, 8080, Integer::parseInt);
    static final Key<Boolean> DEBUG = Key.of("debug", Boolean.class, false, Boolean::parseBoolean);
    static final Key<Duration> TIMEOUT = Key.of("timeout", Duration.class, Duration.ofSeconds(30), Duration::parse);

    private final Map<Key<?>, Object> values = new HashMap<>();        // bên trong chứa đủ loại

    <T> Settings set(Key<T> key, T value) {                            // cửa vào: T của khóa và giá trị phải khớp
        values.put(key, value);
        return this;
    }

    <T> T get(Key<T> key) {                                            // cửa ra: nhận đúng T
        Object value = values.get(key);
        return value == null ? key.defaultValue() : key.type().cast(value);
    }

    void load(Map<String, String> source, Key<?>... keys) {
        for (Key<?> key : keys) {
            loadOne(source, key);
        }
    }

    private <T> void loadOne(Map<String, String> source, Key<T> key) { // đặt tên cho dấu ?
        String text = source.get(key.name());
        if (text == null) {
            return;
        }
        try {
            set(key, key.parse(text));
        } catch (RuntimeException e) {
            throw new IllegalArgumentException(
                    "'%s' is not a valid %s for %s".formatted(text, key.type().getSimpleName(), key.name()), e);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Settings settings = new Settings();
        settings.set(Settings.DEBUG, true);

        int port = settings.get(Settings.PORT);                        // không ép kiểu
        long seconds = settings.get(Settings.TIMEOUT).toSeconds();     // gọi được phương thức của Duration
        System.out.println(port + " " + settings.get(Settings.DEBUG) + " " + seconds);

        Map<String, String> file = new LinkedHashMap<>(Map.of("port", "9000", "timeout", "PT5S"));
        settings.load(file, Settings.PORT, Settings.TIMEOUT, Settings.DEBUG);
        System.out.println(settings.get(Settings.PORT) + " " + settings.get(Settings.TIMEOUT));

        try {
            settings.load(Map.of("port", "abc"), Settings.PORT);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
8080 true 30
9000 PT5S
'abc' is not a valid Integer for port
```

Viết `settings.set(Settings.PORT, "nine")` thì **không biên dịch được**. Trong cùng một `Map` có đủ loại giá trị, mà vẫn an toàn tuyệt đối, vì hai cửa `set` và `get` đều buộc khóa và giá trị khớp nhau.

Phương thức `loadOne` là **wildcard capture** của [bài 4, mục 7.1](./04-wildcards.md#71-hoán-đổi-hai-phần-tử-của-list), dùng trong tình huống thật.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `(T) value` để "kiểm tra kiểu" | Không kiểm tra gì cả. Dùng `type.cast(value)` |
| 2 | `@SuppressWarnings("unchecked")` cho hết gạch vàng | Giấu lỗi. Chỉ dùng khi chứng minh được là an toàn |
| 3 | `mapper.readValue(json, List.class)` | Ra danh sách `LinkedHashMap`. Dùng `TypeReference` |
| 4 | `new TypeReference<List<User>>()` quên `{ }` | Không biên dịch, vì là lớp trừu tượng |
| 5 | Nạp chồng `f(List<String>)` và `f(List<Integer>)` | Trùng sau khi xóa. Đặt tên khác |
| 6 | Trả về mảng varargs `T...` | `ClassCastException` ở chỗ gọi |
| 7 | Tạo `T` bằng reflection khi không cần | Nhận `Supplier<T>` gọn và an toàn hơn |
| 8 | `(T[]) new Object[n]` rồi đưa ra ngoài | Người nhận ép sang `String[]` là hỏng. Chỉ giữ bên trong, hoặc nhận `IntFunction<T[]>` |
| 9 | Tin rằng `List<Integer>` thì bên trong chắc chắn là `Integer` | Chỉ chắc khi không có cảnh báo `unchecked` nào |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Type erasure**: kiểm tra xong thì xóa. `T` thành `Object`, `T extends Number` thành `Number`, và máy tự chèn ép kiểu.
> - Lý do: để code cũ trước Java 5 chạy chung được.
> - Lúc chạy không biết `T`, nên không có: `new T()`, `new T[]`, `instanceof T`, `T.class`, nạp chồng chỉ khác phần trong `<>`.
> - Đi vòng: **`Class<T>`** để hỏi và ép kiểu, **`Supplier<T>`** để tạo, **`IntFunction<T[]>`** để tạo mảng.
> - `(T) x` không kiểm tra gì cả, có thể gây **heap pollution**.
> - Khai báo của trường và lớp cha **không bị xóa**: đó là cách `TypeReference` hoạt động.
> - Không có cảnh báo `unchecked` thì không có `ClassCastException` do generics.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Sau khi xóa còn gì?

Viết lại từng khai báo như sau khi bị xóa kiểu:

1. `class Node<E> { E value; Node<E> next; }`
2. `<T extends Comparable<T>> T max(List<T> list)`
3. `<T extends Animal & Runnable> void run(T t)`
4. `Map<String, List<Integer>> groups;`
5. `String s = list.get(0);` với `List<String> list`

Hai phương thức nào **không** đứng chung một lớp được: (a) `void f(Set<String> s)`, (b) `void f(Set<Integer> s)`, (c) `void f(List<String> s)`?

<details>
<summary><b>Gợi ý</b></summary>

Bỏ hết `<...>`. `T` thay bằng giới hạn đầu tiên, không có giới hạn thì thay bằng `Object`.

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `class Node { Object value; Node next; }`
2. `Comparable max(List list)`
3. `void run(Animal t)`
4. `Map groups;`
5. `String s = (String) list.get(0);`

(a) và (b): cả hai thành `f(Set)`. (c) thì thành `f(List)`, vẫn khác.

</details>

### 11.2. Vừa: Đọc dữ liệu lạ

Viết `Reader` bọc một `Map<String, Object>` (như JSON đã đọc xong): `get(String key, Class<T> type)` trả về `T`, thiếu khóa hoặc sai kiểu thì ném lỗi nói rõ. `getList(String key, Class<T> elementType)` trả về `List<T>` sau khi kiểm tra **từng phần tử**.

**Kết quả cần in ra:**

```text
MAI 21 [a, b]
email is missing
age: expected String but got Integer
scores[1]: expected Integer but got String
```

<details>
<summary><b>Gợi ý</b></summary>

`type.isInstance(value)` rồi `type.cast(value)`. Với danh sách: `value instanceof List<?> list`, rồi đi từng phần tử và báo cả vị trí bị sai.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

class Reader {
    private final Map<String, Object> data;

    Reader(Map<String, Object> data) {
        this.data = data;
    }

    private static <T> T check(String where, Object value, Class<T> type) {
        if (value == null) {
            throw new IllegalArgumentException(where + " is missing");
        }
        if (!type.isInstance(value)) {
            throw new IllegalArgumentException("%s: expected %s but got %s"
                    .formatted(where, type.getSimpleName(), value.getClass().getSimpleName()));
        }
        return type.cast(value);
    }

    <T> T get(String key, Class<T> type) {
        return check(key, data.get(key), type);
    }

    <T> List<T> getList(String key, Class<T> elementType) {
        List<?> raw = check(key, data.get(key), List.class);
        List<T> result = new ArrayList<>();
        for (int i = 0; i < raw.size(); i++) {
            result.add(check(key + "[" + i + "]", raw.get(i), elementType));
        }
        return result;
    }
}

public class Main {
    public static void main(String[] args) {
        Reader r = new Reader(Map.of("name", "Mai", "age", 20, "tags", List.of("a", "b"), "scores", List.of(9, "x")));
        System.out.println(r.get("name", String.class).toUpperCase() + " " + (r.get("age", Integer.class) + 1)
                + " " + r.getList("tags", String.class));
        Runnable[] mistakes = {
                () -> r.get("email", String.class),
                () -> r.get("age", String.class),
                () -> r.getList("scores", Integer.class)
        };
        for (Runnable m : mistakes) {
            try {
                m.run();
            } catch (IllegalArgumentException e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

`check(..., List.class)` trả về `List` trần, gán vào `List<?>` là an toàn và không có cảnh báo. Lỗi được phát hiện **ngay lúc đọc**, kèm vị trí, thay vì nổ ở đâu đó về sau.

</details>

### 11.3. Khó: Hộp tiêm phụ thuộc tí hon

Spring làm được `context.getBean(UserService.class)`. Viết `Container` thu nhỏ:

- `register(Class<T> type, Function<Container, ? extends T> creator)`: dạy cách tạo.
- `get(Class<T> type)`: tạo lần đầu rồi **dùng lại** (singleton).
- Chưa đăng ký thì ném lỗi rõ ràng. Hai thứ cần nhau vòng tròn thì báo lỗi, không chạy mãi.

**Kết quả cần in ra:**

```text
mail to Mai
same object: true
nobody registered Runnable
circular: A -> B -> A
```

<details>
<summary><b>Gợi ý</b></summary>

`Map<Class<?>, Function<Container, ?>>` và `Map<Class<?>, Object>`. Lấy ra thì `type.cast(...)`. Phát hiện vòng tròn: giữ một `Set<Class<?>>` những thứ **đang được tạo**, dùng `LinkedHashSet` để in ra đường đi.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashMap;
import java.util.LinkedHashSet;
import java.util.Map;
import java.util.Set;
import java.util.function.Function;
import java.util.stream.Collectors;

class Container {
    private final Map<Class<?>, Function<Container, ?>> creators = new HashMap<>();
    private final Map<Class<?>, Object> ready = new HashMap<>();
    private final Set<Class<?>> creating = new LinkedHashSet<>();

    <T> Container register(Class<T> type, Function<Container, ? extends T> creator) {
        creators.put(type, creator);
        return this;
    }

    <T> T get(Class<T> type) {
        Object existing = ready.get(type);
        if (existing != null) {
            return type.cast(existing);
        }
        Function<Container, ?> creator = creators.get(type);
        if (creator == null) {
            throw new IllegalStateException("nobody registered " + type.getSimpleName());
        }
        if (!creating.add(type)) {
            throw new IllegalStateException("circular: " + creating.stream()
                    .map(Class::getSimpleName).collect(Collectors.joining(" -> ")) + " -> " + type.getSimpleName());
        }
        try {
            T created = type.cast(creator.apply(this));
            ready.put(type, created);
            return created;
        } finally {
            creating.remove(type);
        }
    }
}

interface Mailer {
    String send(String to);
}

record FakeMailer() implements Mailer {
    public String send(String to) {
        return "mail to " + to;
    }
}

record SignupService(Mailer mailer) {
    String signup(String name) {
        return mailer.send(name);
    }
}

record A(B b) { }

record B(A a) { }

public class Main {
    public static void main(String[] args) {
        Container c = new Container()
                .register(Mailer.class, x -> new FakeMailer())                       // đăng ký theo interface
                .register(SignupService.class, x -> new SignupService(x.get(Mailer.class)))
                .register(A.class, x -> new A(x.get(B.class)))
                .register(B.class, x -> new B(x.get(A.class)));

        System.out.println(c.get(SignupService.class).signup("Mai"));
        System.out.println("same object: " + (c.get(Mailer.class) == c.get(SignupService.class).mailer()));
        for (Class<?> type : new Class<?>[]{Runnable.class, A.class}) {
            try {
                c.get(type);
            } catch (IllegalStateException e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

`register(Mailer.class, x -> new FakeMailer())` biên dịch được nhờ `? extends T`: chỉ cần tạo ra **một loại** `Mailer`. Đăng ký nhầm, như trả về `String` cho `Mailer.class`, là bị chặn ngay. Đây là ý tưởng cốt lõi của [IoC container trong Spring](../../spring-boot/basics/03-ioc-and-di.md).

</details>

---

## 12. Câu hỏi ôn tập

### Là gì

<details>
<summary><b>Câu 1:</b> Type erasure là gì?</summary>

Sau khi kiểm tra kiểu, trình biên dịch xóa thông tin generics, file `.class` chỉ còn kiểu thường.

</details>

<details>
<summary><b>Câu 2:</b> <code>T</code> không giới hạn bị thay bằng gì?</summary>

`Object`. Vì vậy `T get()` trong file `.class` là `Object get()`.

</details>

<details>
<summary><b>Câu 3:</b> <code>N extends Number</code> bị thay bằng gì?</summary>

`Number`. Nhờ biết trước là `Number` nên gọi được `doubleValue()` mà không phải ép kiểu.

</details>

<details>
<summary><b>Câu 4:</b> <code>T extends Animal &amp; Runnable</code> bị thay bằng gì?</summary>

`Animal`, giới hạn đầu tiên. Khi cần gọi phương thức của `Runnable`, trình biên dịch tự chèn thêm một phép ép kiểu.

</details>

<details>
<summary><b>Câu 5:</b> Trình biên dịch chèn thêm gì vào chỗ lấy giá trị ra?</summary>

Phép ép kiểu (`checkcast`). Bạn viết `String s = box.get();`, còn trong file `.class` là `String s = (String) box.get();`. Vì vậy `ClassCastException` có thể nổ ở một dòng không hề có dấu ép kiểu.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao Java chọn xóa kiểu?</summary>

Để tương thích với code và thư viện viết trước Java 5. Nhờ vậy một thư viện biên dịch bằng Java 1.4 vẫn chạy chung được với code mới, không ai phải viết lại.

</details>

<details>
<summary><b>Câu 7:</b> Xem chuyện này bằng công cụ gì?</summary>

`javap`, đi kèm JDK. Gõ `javap -c Box` để xem bytecode, hoặc `javap -s Box` để xem kiểu của các phương thức sau khi xóa.

</details>

### Hệ quả

<details>
<summary><b>Câu 8:</b> Vì sao không viết được <code>new T()</code>?</summary>

Lúc chạy không biết `T` là lớp nào. `T` đã thành `Object`, nên nếu cho phép thì nó sẽ tạo ra một `Object` trống rỗng, không phải thứ bạn muốn.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao <code>o instanceof List&lt;String&gt;</code> bị cấm khi <code>o</code> là <code>Object</code>?</summary>

Vì lúc chạy danh sách không còn nhớ nó chứa kiểu gì. Nếu biến đã có kiểu `Collection<String>` thì hỏi `instanceof List<String>` lại được, vì trình biên dịch tự suy ra chắc chắn.

</details>

<details>
<summary><b>Câu 10:</b> Vậy hỏi được gì?</summary>

`o instanceof List<?>`, rồi kiểm tra từng phần tử. Ví dụ `o instanceof List<?> list && list.stream().allMatch(x -> x instanceof String)`.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao không nạp chồng được <code>f(List&lt;String&gt;)</code> và <code>f(List&lt;Integer&gt;)</code>?</summary>

Sau khi xóa kiểu cả hai đều là `f(List)`. Trong một lớp không được có hai phương thức cùng tên, cùng tham số. Lỗi báo là `name clash: ... have the same erasure`. Cách chữa là đặt hai tên khác nhau.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao lớp exception không được generic?</summary>

Khối `catch` phải chọn theo kiểu lúc chạy, mà thông tin đó đã bị xóa.

</details>

<details>
<summary><b>Câu 13:</b> <code>new ArrayList&lt;String&gt;().getClass() == new ArrayList&lt;Integer&gt;().getClass()</code> ra gì?</summary>

`true`. Cả hai đều in ra `class java.util.ArrayList`. Chỉ có một lớp, không có lớp riêng cho từng kiểu.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao không tạo được mảng <code>new T[10]</code>?</summary>

Mảng cần biết kiểu phần tử thật lúc tạo để còn kiểm tra khi ghi vào.

</details>

### Đi vòng

<details>
<summary><b>Câu 15:</b> <code>Class&lt;T&gt;</code> giúp được gì?</summary>

Mang thông tin kiểu xuống lúc chạy: `isInstance` để hỏi, `cast` để ép kiểu có kiểm tra.

</details>

<details>
<summary><b>Câu 16:</b> Muốn tạo đối tượng kiểu <code>T</code> thì nhận tham số gì?</summary>

`Supplier<T>`, ví dụ truyền `StringBuilder::new`. Bên trong gọi `supplier.get()` là có đối tượng mới, không cần biết tên lớp.

</details>

<details>
<summary><b>Câu 17:</b> <code>String[]::new</code> là gì?</summary>

Một hàm nhận số lượng và tạo mảng `String`. Đưa cho `list.toArray(String[]::new)` thì nhận về đúng `String[]`, thay vì `Object[]`.

</details>

<details>
<summary><b>Câu 18:</b> Trong lớp generic nên dùng mảng hay <code>List&lt;T&gt;</code>?</summary>

`List<T>`, trừ khi thật sự cần tốc độ. `List<T>` được kiểm tra kiểu đầy đủ, còn mảng phải ép kiểu `(T[]) new Object[n]` và đi kèm cảnh báo.

</details>

<details>
<summary><b>Câu 19:</b> <code>ArrayList</code> bên trong dùng mảng kiểu gì?</summary>

`Object[]`, rồi ép kiểu khi lấy ra. An toàn được là nhờ mọi lối vào như `add(E e)` đều đã kiểm tra kiểu từ lúc biên dịch.

</details>

### Cảnh báo

<details>
<summary><b>Câu 20:</b> <code>(T) value</code> có kiểm tra kiểu lúc chạy không?</summary>

Không. Sau khi xóa nó không làm gì cả. Nếu `T` có giới hạn, ví dụ `T extends Number`, thì nó kiểm tra đúng giới hạn đó, vẫn không biết `T` thật là gì. Muốn kiểm tra thật thì dùng `type.cast(value)`.

</details>

<details>
<summary><b>Câu 21:</b> Heap pollution là gì?</summary>

Biến có kiểu generic này nhưng thực tế chứa đối tượng kiểu khác.

</details>

<details>
<summary><b>Câu 22:</b> Khi nào được dùng <code>@SuppressWarnings("unchecked")</code>?</summary>

Khi tự chứng minh được là an toàn, đặt ở phạm vi nhỏ nhất và ghi rõ lý do.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao không nên trả về mảng varargs <code>T...</code>?</summary>

Mảng thật có thể là `Object[]`, chỗ gọi ép sang kiểu khác là hỏng.

</details>

<details>
<summary><b>Câu 24:</b> Biên dịch không có cảnh báo <code>unchecked</code> nào thì được bảo đảm điều gì?</summary>

Không có `ClassCastException` do generics gây ra. Đó là lời hứa của Java, nên đừng tắt cảnh báo cho xong. Mỗi cảnh báo là một chỗ lời hứa không còn hiệu lực.

</details>

### Không bị xóa

<details>
<summary><b>Câu 25:</b> Thông tin generics nào vẫn còn sau khi biên dịch?</summary>

Khai báo của trường, tham số và kết quả của phương thức, và lớp cha.

</details>

<details>
<summary><b>Câu 26:</b> <code>new TypeReference&lt;List&lt;User&gt;&gt;() { }</code> hoạt động nhờ đâu?</summary>

Cặp `{ }` tạo một lớp con, và khai báo lớp cha của lớp con đó vẫn giữ `List<User>`.

</details>

<details>
<summary><b>Câu 27:</b> <code>mapper.readValue(json, List.class)</code> có vấn đề gì?</summary>

Không biết kiểu phần tử nên trả về các `LinkedHashMap`, dùng như `User` thì lỗi.

</details>

<details>
<summary><b>Câu 28:</b> Bridge method là gì?</summary>

Phương thức trình biên dịch tự sinh để lớp con vẫn ghi đè đúng sau khi xóa kiểu.

</details>

### Khác

<details>
<summary><b>Câu 29:</b> Generics có làm chương trình chậm đi không?</summary>

Không đáng kể. Tốn hơn là việc phải gói `int` thành `Integer`.

</details>

<details>
<summary><b>Câu 30:</b> Reifiable type là gì?</summary>

Kiểu còn đầy đủ thông tin lúc chạy, như `String`, `int`, `List<?>`.

</details>

---

| [« Bài 4: Wildcard](./04-wildcards.md) | [Về đầu trang](#bài-5-xóa-kiểu-type-erasure) | [Bài 6: Dùng trong dự án thật »](./06-best-practices.md) |
| :--- | :---: | ---: |
