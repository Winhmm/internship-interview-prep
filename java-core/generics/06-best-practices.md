# Bài 6: Generics trong dự án thật (Best Practices)

> **Java Core · Generics · Bài 6/6**
>
> Biết cú pháp là một chuyện, dùng cho đúng chỗ là chuyện khác. Bài này dựng lại những lớp generic mà **gần như dự án Spring Boot nào cũng có**: `ApiResponse<T>`, `PageResult<T>`, `Repository<T, ID>`, `Result<T>`. Rồi luyện đọc những chữ ký dài trong JDK và Spring cho hết sợ, học khi nào **không** nên dùng generics, và ôn lại cả sáu bài bằng mười câu phỏng vấn.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết được bốn lớp generic dùng ngay trong dự án
- [x] Đọc được chữ ký của `Collectors`, `Comparator`, `JpaRepository`
- [x] Biết khi nào generics làm code tệ hơn
- [x] Có bộ quy tắc ngắn để tự kiểm tra code của mình
- [x] Trả lời mười câu phỏng vấn về generics

**Bản đồ bài học:**

```mermaid
mindmap
  root((Generics trong dự án))
    Bốn lớp hay dùng
      ApiResponse
      PageResult
      Repository
      Result
    Đọc chữ ký
      Tách từng miếng
      Bỏ dấu hỏi rồi đọc
    Quy tắc
      Cụ thể trước
      Generic khi có kiểu thứ hai
      Không bỏ qua cảnh báo
    Ôn tập
      Sáu bài
      Mười câu phỏng vấn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở một project Spring Boot của bạn, tìm mọi chỗ có `<`. Với mỗi chỗ, tự hỏi: ai khai báo `T`, ai điền?
> 2. Khi dạy, cho học sinh viết `UserRepository` và `OrderRepository` bằng tay trước. Tới lúc các em kêu "giống nhau quá", mới giới thiệu `Repository<T, ID>`.
> 3. Bốn lớp ở [mục 1 tới 4](#1-apiresponset-một-khuôn-cho-mọi-câu-trả-lời) có thể chép thẳng vào dự án của bạn.

> [!NOTE]
> **Kiến thức cần có trước:** năm bài đầu của phần Generics. Đã làm quen [REST Controller](../../spring-boot/basics/04-rest-controller.md) thì càng dễ hình dung.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21, chỉ dùng Java thuần nên không cần cài Spring. Những đoạn có ghi "minh họa" thì chỉ để đọc.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [`ApiResponse<T>`: một khuôn cho mọi câu trả lời](#1-apiresponset-một-khuôn-cho-mọi-câu-trả-lời)
2. [`PageResult<T>`: chia trang và đổi kiểu bên trong](#2-pageresultt-chia-trang-và-đổi-kiểu-bên-trong)
3. [`Repository<T, ID>`: một thủ kho cho mọi loại hàng](#3-repositoryt-id-một-thủ-kho-cho-mọi-loại-hàng)
4. [`Result<T>`: hoặc kết quả, hoặc lý do](#4-resultt-hoặc-kết-quả-hoặc-lý-do)
5. [Luyện đọc chữ ký dài](#5-luyện-đọc-chữ-ký-dài)
6. [Quy tắc, và khi nào không dùng generics](#6-quy-tắc-và-khi-nào-không-dùng-generics)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ôn lại sáu bài và mười câu phỏng vấn](#8-ôn-lại-sáu-bài-và-mười-câu-phỏng-vấn)
9. [Ví dụ tổng hợp: từ yêu cầu tới câu trả lời](#9-ví-dụ-tổng-hợp-từ-yêu-cầu-tới-câu-trả-lời)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Xưởng cô Tư giờ đã lớn. Thợ mới vào rất hăng, thấy cái gì cũng muốn làm **khuôn đa năng**.

Cậu Bảo làm một cái khuôn vặn được **sáu** kiểu, thay được năm loại đáy, lắp được bốn loại nắp. Cậu tự hào lắm. Nhưng cả năm chỉ có tiệm bánh đặt hàng, mỗi lần đặt lại phải mở sách hướng dẫn ra tra. Cô Tư cất cái khuôn lên kệ.

Chị Hòa thì khác. Chị để ý thấy **ngày nào** xưởng cũng đóng hàng theo cùng một cách: hộp, phiếu ghi trạng thái, ngày giờ. Hàng bên trong thì đổi liên tục, còn cách đóng thì y hệt. Chị làm một **khuôn duy nhất** cho việc đó. Cả xưởng dùng mỗi ngày, không ai cần sách hướng dẫn.

Cô Tư treo hai cái khuôn cạnh nhau ở cửa, kèm một dòng chữ: *"Làm khuôn khi đã thấy mình lặp lại. Đừng làm khuôn vì nghĩ rằng sẽ lặp lại."*

- Khuôn của chị Hòa là **`ApiResponse<T>`**, **`Repository<T, ID>`**: phần bao ngoài giống nhau, phần bên trong thay đổi.
- Khuôn của cậu Bảo là lớp có **năm tham số kiểu** mà chỉ dùng ở một chỗ.

![Khuôn sáu kiểu nằm trên kệ, khuôn đơn giản được cả xưởng dùng mỗi ngày](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/06-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **DTO** | Đối tượng chỉ để chở dữ liệu ra ngoài | Kiện hàng |
| **Envelope (phong bì)** | Lớp bao ngoài giống nhau cho mọi câu trả lời | Phiếu giao hàng |
| **Repository** | Lớp chuyên cất và tìm dữ liệu | Thủ kho |
| **`Result<T>`** | Hoặc là kết quả, hoặc là lỗi | Phiếu "có hàng" hoặc "hết hàng, vì sao" |
| **Sealed** | Chỉ những lớp được liệt kê mới được kế thừa | Danh sách khách mời đóng |
| **YAGNI** | "Bạn sẽ không cần tới nó đâu" | Lời dặn cô Tư treo ở cửa |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Có ngay ba lớp dùng được trong dự án |
| **Lần hai** | 4, 6, 9 | Biết `Result<T>`, biết khi nào không dùng generics |
| **Khi ôn phỏng vấn** | 5, 7, 8 | Đọc chữ ký dài, ôn mười câu hay gặp |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. `ApiResponse<T>`: một khuôn cho mọi câu trả lời

Mọi API của bạn trả về cùng một hình dạng: có thành công không, dữ liệu gì, lời nhắn gì. Chỉ phần **dữ liệu** là thay đổi.

```java
import java.util.List;

record ApiResponse<T>(boolean success, T data, String message) {

    static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(true, data, null);
    }

    static <T> ApiResponse<T> error(String message) {                // không có dữ liệu, T suy từ chỗ nhận
        return new ApiResponse<>(false, null, message);
    }
}

record UserDto(long id, String name) { }

public class Main {
    static ApiResponse<UserDto> findUser(long id) {
        return id == 1 ? ApiResponse.ok(new UserDto(1, "Mai")) : ApiResponse.error("user " + id + " not found");
    }

    static ApiResponse<List<UserDto>> listUsers() {
        return ApiResponse.ok(List.of(new UserDto(1, "Mai"), new UserDto(2, "Hung")));
    }

    public static void main(String[] args) {
        System.out.println(findUser(1).data().name());               // data() là UserDto
        System.out.println(findUser(9));
        System.out.println(listUsers().data().size());               // data() là List<UserDto>
    }
}
```

**Kết quả:**

```text
Mai
ApiResponse[success=false, data=null, message=user 9 not found]
2
```

Hai phương thức `static` tự khai báo `<T>` của riêng chúng ([bài 2, mục 3.1](./02-generic-methods.md#31-t-của-lớp-và-t-của-phương-thức)). `error` không có đối số nào kiểu `T`, Java suy ra từ kiểu trả về của phương thức gọi nó.

Trong Spring Boot, controller trả thẳng `ApiResponse<UserDto>`, Jackson tự đổi thành JSON:

```java
// minh họa
@GetMapping("/users/{id}")
ApiResponse<UserDto> get(@PathVariable long id) {
    return ApiResponse.ok(service.find(id));
}
```

![ApiResponse là phong bì giống nhau, bên trong là UserDto, danh sách, hay trống](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/06-envelope.png)

---

## 2. `PageResult<T>`: chia trang và đổi kiểu bên trong

Danh sách dài thì phải chia trang. Tầng dưới trả về trang chứa **entity**, tầng trên cần trang chứa **DTO**. Phương thức `map` đổi phần bên trong mà giữ nguyên các con số:

```java
import java.util.List;
import java.util.function.Function;

record PageResult<T>(List<T> items, int page, int size, long totalItems) {
    PageResult {
        items = List.copyOf(items);
        if (page < 0 || size <= 0) {
            throw new IllegalArgumentException("bad page " + page + " or size " + size);
        }
    }

    static <T> PageResult<T> of(List<T> all, int page, int size) {
        int from = Math.min(page * size, all.size());
        int to = Math.min(from + size, all.size());
        return new PageResult<>(all.subList(from, to), page, size, all.size());
    }

    long totalPages() {
        return (totalItems + size - 1) / size;                       // chia làm tròn lên
    }

    boolean hasNext() {
        return page + 1 < totalPages();
    }

    <R> PageResult<R> map(Function<? super T, ? extends R> converter) {
        return new PageResult<>(items.stream().<R>map(converter).toList(), page, size, totalItems);
    }
}

record User(long id, String name, String passwordHash) { }

record UserDto(long id, String name) {
    static UserDto from(User u) {
        return new UserDto(u.id(), u.name());                        // không đưa passwordHash ra ngoài
    }
}

public class Main {
    public static void main(String[] args) {
        List<User> table = List.of(new User(1, "Mai", "x1"), new User(2, "Hung", "x2"), new User(3, "Lan", "x3"),
                new User(4, "Tu", "x4"), new User(5, "Bao", "x5"));

        PageResult<User> page = PageResult.of(table, 1, 2);
        PageResult<UserDto> forClient = page.map(UserDto::from);
        System.out.println(forClient.items());
        System.out.println("page " + (forClient.page() + 1) + "/" + forClient.totalPages() + ", next " + forClient.hasNext());
        System.out.println(PageResult.of(table, 9, 2).items() + " " + PageResult.of(List.of(), 0, 10).totalPages());
    }
}
```

**Kết quả:**

```text
[UserDto[id=3, name=Lan], UserDto[id=4, name=Tu]]
page 2/3, next true
[] 0
```

`Page<T>` của Spring Data có đúng phương thức `map` này. `Optional<T>`, `Stream<T>`, `CompletableFuture<T>` cũng vậy. **"Có `map`"** là đặc điểm chung của mọi lớp bao ngoài được thiết kế tốt.

---

## 3. `Repository<T, ID>`: một thủ kho cho mọi loại hàng

```java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.function.Function;
import java.util.function.Predicate;

interface Repository<T, ID> {
    T save(T entity);

    Optional<T> findById(ID id);

    List<T> findAll();

    boolean deleteById(ID id);
}

class InMemoryRepository<T, ID> implements Repository<T, ID> {
    private final Map<ID, T> rows = new LinkedHashMap<>();
    private final Function<? super T, ? extends ID> idOf;            // cách lấy mã số của một T

    InMemoryRepository(Function<? super T, ? extends ID> idOf) {
        this.idOf = idOf;
    }

    @Override
    public T save(T entity) {
        rows.put(idOf.apply(entity), entity);
        return entity;
    }

    @Override
    public Optional<T> findById(ID id) {
        return Optional.ofNullable(rows.get(id));
    }

    @Override
    public List<T> findAll() {
        return new ArrayList<>(rows.values());
    }

    @Override
    public boolean deleteById(ID id) {
        return rows.remove(id) != null;
    }

    protected List<T> findWhere(Predicate<? super T> condition) {
        return rows.values().stream().filter(condition).toList();
    }
}

record User(Long id, String name) { }

record Country(String code, String name, int population) { }

interface CountryRepository extends Repository<Country, String> {    // điền kiểu, rồi thêm việc riêng
    List<Country> findBiggerThan(int population);
}

class InMemoryCountryRepository extends InMemoryRepository<Country, String> implements CountryRepository {
    InMemoryCountryRepository() {
        super(Country::code);
    }

    @Override
    public List<Country> findBiggerThan(int population) {
        return findWhere(c -> c.population() > population);
    }
}

public class Main {
    public static void main(String[] args) {
        Repository<User, Long> users = new InMemoryRepository<>(User::id);          // không cần viết lớp mới
        users.save(new User(1L, "Mai"));
        users.save(new User(1L, "Mai Tran"));
        System.out.println(users.findById(1L).map(User::name).orElse("?") + " " + users.findAll().size()
                + " " + users.deleteById(5L));

        CountryRepository countries = new InMemoryCountryRepository();
        countries.save(new Country("VN", "Vietnam", 100));
        countries.save(new Country("LA", "Laos", 8));
        System.out.println(countries.findBiggerThan(50));
    }
}
```

**Kết quả:**

```text
Mai Tran 1 false
[Country[code=VN, name=Vietnam, population=100]]
```

So với dòng bạn vẫn viết trong Spring Data JPA:

```java
// minh họa
interface UserRepository extends JpaRepository<User, Long> {
    List<User> findByName(String name);
}
```

Giờ thì đọc được trọn vẹn: `JpaRepository<T, ID>` là interface có hai chỗ trống, bạn **điền** `User` và `Long`, nên `findById` nhận `Long` và trả về `Optional<User>`. Spring tự viết phần cài đặt. Và lớp `InMemoryRepository` ở trên chính là thứ nên dùng khi [viết test](../../spring-boot/basics/09-testing.md) mà không muốn mở database.

---

## 4. `Result<T>`: hoặc kết quả, hoặc lý do

Không phải lúc nào lỗi cũng nên ném exception. Kiểm tra dữ liệu nhập, đọc một dòng trong file mười nghìn dòng: hỏng là **chuyện bình thường**. Khi đó trả về một giá trị nói rõ cả hai khả năng:

```java
import java.util.List;
import java.util.function.Function;

sealed interface Result<T> {
    record Ok<T>(T value) implements Result<T> { }

    record Failed<T>(String reason) implements Result<T> { }

    default <R> Result<R> then(Function<? super T, Result<R>> next) {          // nối bước, hỏng thì dừng
        return switch (this) {
            case Ok<T> ok -> next.apply(ok.value());
            case Failed<T> failed -> new Failed<>(failed.reason());
        };
    }
}

public class Main {
    static Result<Integer> parse(String text) {
        try {
            return new Result.Ok<>(Integer.parseInt(text.strip()));
        } catch (NumberFormatException e) {
            return new Result.Failed<>("'" + text + "' is not a number");
        }
    }

    static Result<Integer> checkAge(int age) {
        return age >= 0 && age <= 150 ? new Result.Ok<>(age) : new Result.Failed<>(age + " is not a real age");
    }

    static Result<String> ticket(int age) {
        return new Result.Ok<>(age < 12 ? "child ticket" : "adult ticket");
    }

    public static void main(String[] args) {
        for (String input : List.of(" 9 ", "abc", "200", "30")) {
            Result<String> result = parse(input).then(Main::checkAge).then(Main::ticket);
            System.out.println(switch (result) {                               // trình biên dịch bắt xử lý đủ hai nhánh
                case Result.Ok<String> ok -> "ok: " + ok.value();
                case Result.Failed<String> failed -> "failed: " + failed.reason();
            });
        }
    }
}
```

**Kết quả:**

```text
ok: child ticket
failed: 'abc' is not a number
failed: 200 is not a real age
ok: adult ticket
```

Nhờ `sealed`, `switch` biết chỉ có đúng hai khả năng nên không cần `default`. Người gọi **không thể quên** trường hợp hỏng, vì muốn lấy `value` thì phải đi qua `switch`.

| Dùng | Khi |
| :--- | :--- |
| `Optional<T>` | Có hoặc không, không cần lý do |
| `Result<T>` | Hỏng là chuyện thường, và người gọi cần biết lý do |
| Exception | Hỏng là bất thường, hoặc phải báo lên nhiều tầng ([Exceptions bài 6](../exceptions/06-best-practices.md)) |

---

## 5. Luyện đọc chữ ký dài

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Bí quyết: đọc **từ ngoài vào trong**, và lần đầu cứ **bỏ qua** các dấu `? super`, `? extends`.

### 5.1. `Comparator.comparing`

```java
static <T, U extends Comparable<? super U>>
Comparator<T> comparing(Function<? super T, ? extends U> keyExtractor)
```

1. Bỏ wildcard: `<T, U extends Comparable<U>> Comparator<T> comparing(Function<T, U> key)`.
2. Đọc: "đưa tôi cách lấy từ một `T` ra một `U` **so sánh được**, tôi trả về trọng tài cho `T`".
3. Ráp vào thật: `Comparator.comparing(User::name)`. `T` là `User`, `U` là `String`.

### 5.2. `Collectors.groupingBy`

```java
static <T, K, A, D> Collector<T, ?, Map<K, D>>
groupingBy(Function<? super T, ? extends K> classifier, Collector<? super T, A, D> downstream)
```

1. `Collector<T, ?, R>` nghĩa là "nhận vào các `T`, cho ra một `R`". Dấu `?` ở giữa là đồ dùng nội bộ, không cần quan tâm.
2. Đọc: "đưa tôi cách lấy khóa `K` từ `T`, và cách gom các `T` thành một `D`, tôi cho bạn `Map<K, D>`".
3. Ráp vào: `groupingBy(User::city, counting())`. `K` là `String`, `D` là `Long`, ra `Map<String, Long>`.

### 5.3. `Map.merge` và `Stream.collect`

| Chữ ký (đã bỏ wildcard) | Đọc là |
| :--- | :--- |
| `V merge(K key, V value, BiFunction<V, V, V> f)` | Khóa này, giá trị này; đã có rồi thì gộp hai `V` thành một `V` |
| `<R> Stream<R> flatMap(Function<T, Stream<R>> f)` | Mỗi `T` nở thành một dòng `R`, tôi nối hết lại |
| `<U> U reduce(U start, BiFunction<U, T, U> add, BinaryOperator<U> join)` | Bắt đầu từ `U`, cộng dồn từng `T` vào |
| `<T> T[] toArray(IntFunction<T[]> creator)` | Đưa tôi cách tạo mảng `T` |

> [!TIP]
> Đọc chữ ký là kỹ năng đáng giá nhất của cả phần này. IDE cho bạn xem chữ ký khi giữ chuột (Ctrl+P, Ctrl+Q trong IntelliJ). Chữ ký generic nói gần như đủ phương thức làm gì, trước cả khi đọc tài liệu.

---

## 6. Quy tắc, và khi nào không dùng generics

| Nên | Vì sao |
| :--- | :--- |
| Viết **cụ thể** trước, có kiểu thứ hai rồi mới đổi sang generic | Không đoán trước nhu cầu |
| Tham số kiểu xuất hiện ít nhất hai lần | Một lần thì `?` hoặc lớp cha là đủ |
| Nhận tham số rộng (`? extends`, `? super`), trả về kiểu rõ ràng (`List<T>`) | Người gọi dễ dùng |
| Ưu tiên `List<T>` hơn `T[]` | Mảng và generics không hợp nhau |
| Đặt tên có nghĩa khi có từ ba tham số trở lên | `<REQUEST, RESPONSE>` dễ đọc hơn `<A, B>` |
| Xử lý mọi cảnh báo `unchecked` | Mỗi cảnh báo là một lỗi tiềm ẩn |

Những dấu hiệu cho thấy **đang lạm dụng**:

```java
// minh họa: đừng làm vậy
abstract class BaseService<E extends BaseEntity<ID>, ID, D extends BaseDto, R extends BaseRepository<E, ID>, M extends BaseMapper<E, D>> { ... }
```

Năm chỗ trống, mỗi lớp con phải điền đủ năm. Tới khi `OrderService` cần kiểm tra tồn kho còn `UserService` cần gửi mail, lớp cha thành chỗ chứa toàn ngoại lệ. Vài dòng lặp lại ở mỗi service rẻ hơn nhiều so với cái khung này.

Ba câu tự hỏi trước khi viết `<T>`:

1. Hiện tại đã có **hai kiểu thật** cần dùng chưa?
2. Phần logic có **thật sự giống hệt** không, hay chỉ hơi giống?
3. Dùng một interface bình thường ([đa hình](../oop/06-polymorphism.md)) có đủ không?

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Ôn lại trong bốn dòng

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static <T> String kind(List<T> list) {
        return "list";
    }

    static String kind(Object o) {
        return "object";
    }

    static int countNumbers(List<? extends Number> list) {
        return list.size();
    }

    public static void main(String[] args) {
        System.out.println(new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass());     // bài 5
        System.out.println(kind(List.of(1)) + " " + kind("x"));                                            // bài 2
        System.out.println(countNumbers(List.of(1, 2.5)));                                                 // bài 4
        List<Object> anything = new ArrayList<>(List.of("a"));
        anything.add(1);
        System.out.println(anything);                                                                      // bài 1
    }
}
```

**Kết quả:**

```text
true
list object
2
[a, 1]
```

- Dòng 1: lúc chạy chỉ có một lớp `ArrayList`.
- Dòng 2: bản nhận `List<T>` cụ thể hơn bản nhận `Object` nên được chọn khi truyền danh sách.
- Dòng 3: `List.of(1, 2.5)` là danh sách của một kiểu con của `Number`, vừa khớp `? extends Number`.
- Dòng 4: `List<Object>` là cái hộp cố ý đựng mọi thứ.

### 7.2. Chuỗi map

```java
import java.util.Optional;

public class Main {
    public static void main(String[] args) {
        Optional<String> name = Optional.of("mai");
        Optional<Integer> length = name.map(String::length);
        Optional<Optional<Integer>> nested = name.map(n -> Optional.of(n.length()));
        Optional<Integer> flat = name.flatMap(n -> Optional.of(n.length()));
        System.out.println(length + " " + nested + " " + flat);
    }
}
```

**Kết quả:**

```text
Optional[3] Optional[Optional[3]] Optional[3]
```

`map` có chữ ký `<U> Optional<U> map(Function<T, U>)`. Hàm trả về `Optional<Integer>` thì `U` là `Optional<Integer>`, nên kết quả bọc hai lớp. Đọc chữ ký là thấy trước được.

### 7.3. Lỗi nằm ở đâu?

```java
import java.util.List;

record ApiResponse<T>(T data) {
    static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(data);
    }
}

class Animal { }

class Dog extends Animal { }

public class Main {
    static ApiResponse<Animal> a() {
        return ApiResponse.ok(new Dog());
    }

    static ApiResponse<Animal> b() {
        ApiResponse<Dog> dog = ApiResponse.ok(new Dog());
        return dog;
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:20: error: incompatible types: ApiResponse<Dog> cannot be converted to ApiResponse<Animal>
        return dog;
               ^
```

`a()` ổn: Java nhìn chỗ nhận kết quả, chọn `T` là `Animal`, và `Dog` là một `Animal`. `b()` hỏng: `ApiResponse<Dog>` đã chốt, mà nó không phải là `ApiResponse<Animal>`. Lại là [thùng táo và thùng trái cây](./04-wildcards.md).

---

## 8. Ôn lại sáu bài và mười câu phỏng vấn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```mermaid
flowchart TD
    A[Định viết T] --> B{Đã có hai kiểu thật cần dùng?}
    B -->|Chưa| C[Viết cụ thể]
    B -->|Rồi| D{Cần nhớ lại kiểu cụ thể?}
    D -->|Không| E[Dùng lớp cha hoặc interface]
    D -->|Có| F{Cần gọi phương thức trên T?}
    F -->|Không| G[T trần]
    F -->|Có| H[T extends X]
    G --> I{Tham số là danh sách, hàm?}
    H --> I
    I -->|Chỉ lấy ra| J[? extends T]
    I -->|Chỉ bỏ vào| K[? super T]
    I -->|Cả hai| L[T]
```

Che cột giữa, tự trả lời thành tiếng rồi mới xem.

| # | Câu hỏi | Ý chính | Bài |
| :---: | :--- | :--- | :---: |
| 1 | Generics để làm gì? | Một lớp cho nhiều kiểu, bắt lỗi lúc biên dịch, khỏi ép kiểu | [1](./01-generic-classes.md) |
| 2 | Raw type là gì, vì sao tránh? | Bỏ `<>`, mất kiểm tra, lỗi nổ chỗ khác | [1](./01-generic-classes.md) |
| 3 | Lớp generic và phương thức generic khác nhau thế nào? | `T` của lớp cố định theo đối tượng, `T` của phương thức theo từng lần gọi | [2](./02-generic-methods.md) |
| 4 | `<T extends Comparable<T>>` nghĩa là gì? | T, miễn là so sánh được với T | [3](./03-bounded-types.md) |
| 5 | `List<Dog>` có phải `List<Animal>` không? | Không, nếu không thì mèo lọt vào danh sách chó | [4](./04-wildcards.md) |
| 6 | PECS là gì? | Lấy ra thì `extends`, bỏ vào thì `super` | [4](./04-wildcards.md) |
| 7 | `List<?>` và `List<Object>`? | Mọi danh sách nhưng không thêm được, và chỉ đúng danh sách `Object` | [4](./04-wildcards.md) |
| 8 | Type erasure là gì? | Biên dịch xong thì xóa, `T` thành `Object` hoặc giới hạn | [5](./05-type-erasure.md) |
| 9 | Vì sao không `new T()` được? Thay bằng gì? | Lúc chạy không biết T. Dùng `Supplier<T>` hoặc `Class<T>` | [5](./05-type-erasure.md) |
| 10 | Vì sao Jackson cần `TypeReference`? | `List.class` không mang kiểu phần tử, lớp con vô danh thì có | [5](./05-type-erasure.md) |

---

## 9. Ví dụ tổng hợp: từ yêu cầu tới câu trả lời

Ghép cả bốn lớp thành một luồng hoàn chỉnh như trong dự án thật: kiểm tra dữ liệu bằng `Result<T>`, cất bằng `Repository<T, ID>`, chia trang bằng `PageResult<T>`, trả về bằng `ApiResponse<T>`.

```java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.function.Function;
import java.util.function.Predicate;

record ApiResponse<T>(boolean success, T data, List<String> errors) {
    static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(true, data, List.of());
    }

    static <T> ApiResponse<T> error(List<String> errors) {
        return new ApiResponse<>(false, null, List.copyOf(errors));
    }
}

record PageResult<T>(List<T> items, int page, long totalItems) {
    <R> PageResult<R> map(Function<? super T, ? extends R> f) {
        return new PageResult<>(items.stream().<R>map(f).toList(), page, totalItems);
    }
}

class Validator<T> {                                                   // gom luật kiểm tra cho một kiểu
    private record Rule<T>(Predicate<? super T> ok, String message) { }

    private final List<Rule<T>> rules = new ArrayList<>();

    Validator<T> require(Predicate<? super T> ok, String message) {
        rules.add(new Rule<>(ok, message));
        return this;
    }

    <F> Validator<T> field(String name, Function<? super T, ? extends F> getter, Validator<F> inner) {     // dùng lại luật cho từng trường
        for (Rule<F> rule : inner.rules) {
            rules.add(new Rule<>(t -> rule.ok().test(getter.apply(t)), name + " " + rule.message()));
        }
        return this;
    }

    List<String> problems(T value) {
        return rules.stream().filter(r -> !r.ok().test(value)).map(Rule::message).toList();
    }
}

class Repository<T, ID> {
    private final Map<ID, T> rows = new LinkedHashMap<>();
    private final Function<? super T, ? extends ID> idOf;

    Repository(Function<? super T, ? extends ID> idOf) {
        this.idOf = idOf;
    }

    T save(T entity) {
        rows.put(idOf.apply(entity), entity);
        return entity;
    }

    PageResult<T> page(int page, int size) {
        return new PageResult<>(rows.values().stream().skip((long) page * size).limit(size).toList(), page, rows.size());
    }

    int nextNumber() {
        return rows.size() + 1;
    }
}

record CreateProduct(String name, Integer price) { }

record Product(int id, String name, int price) { }

record ProductDto(String label) {
    static ProductDto from(Product p) {
        return new ProductDto("#" + p.id() + " " + p.name() + " " + p.price());
    }
}

class ProductController {
    private static final Validator<Object> REQUIRED = new Validator<Object>().require(v -> v != null, "is required");
    private static final Validator<String> TEXT = new Validator<String>().require(s -> s != null && !s.isBlank(), "is blank");
    private static final Validator<CreateProduct> RULES = new Validator<CreateProduct>()
            .field("name", CreateProduct::name, TEXT)
            .field("price", CreateProduct::price, REQUIRED)            // luật cho Object, dùng cho Integer được
            .require(p -> p.price() == null || p.price() > 0, "price must be positive");

    private final Repository<Product, Integer> products = new Repository<>(Product::id);

    ApiResponse<ProductDto> create(CreateProduct request) {
        List<String> problems = RULES.problems(request);
        if (!problems.isEmpty()) {
            return ApiResponse.error(problems);
        }
        Product saved = products.save(new Product(products.nextNumber(), request.name().strip(), request.price()));
        return ApiResponse.ok(ProductDto.from(saved));
    }

    ApiResponse<PageResult<ProductDto>> list(int page) {
        return ApiResponse.ok(products.page(page, 2).map(ProductDto::from));
    }
}

public class Main {
    public static void main(String[] args) {
        ProductController api = new ProductController();
        System.out.println(api.create(new CreateProduct(" ", null)).errors());
        System.out.println(api.create(new CreateProduct("Tea", -5)).errors());
        for (String name : List.of("Tea", "Cake", "Milk")) {
            System.out.println(api.create(new CreateProduct(name, 20)).data());
        }
        System.out.println(api.list(1));
    }
}
```

**Kết quả:**

```text
[name is blank, price is required]
[price must be positive]
ProductDto[label=#1 Tea 20]
ProductDto[label=#2 Cake 20]
ProductDto[label=#3 Milk 20]
ApiResponse[success=true, data=PageResult[items=[ProductDto[label=#3 Milk 20]], page=1, totalItems=3], errors=[]]
```

Nhìn lại kiểu trả về `ApiResponse<PageResult<ProductDto>>`: ba lớp hộp lồng nhau mà đọc vẫn trôi, "câu trả lời chứa một trang các sản phẩm". Và `Validator`, `Repository`, `PageResult`, `ApiResponse` không lớp nào biết gì về **sản phẩm**. Thêm chức năng quản lý khách hàng thì dùng lại được cả bốn.

![Yêu cầu đi qua Validator, Repository, PageResult rồi được bọc trong ApiResponse](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/generics/06-flow.png)

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Trả về `ApiResponse<Object>` hoặc `ApiResponse<?>` cho nhanh | Tài liệu API và người gọi không biết có gì bên trong. Ghi rõ kiểu |
| 2 | Lớp cha generic với bốn, năm tham số kiểu | Mọi lớp con bị trói. Chấp nhận lặp lại vài dòng |
| 3 | `Map<String, Object>` thay cho DTO | Mất hết kiểm tra kiểu. Viết `record` |
| 4 | Dùng `Optional<T>` làm tham số hoặc trường | Dành cho kết quả trả về. Xem [bài Optional](../lambda-and-streams/08-optional.md) |
| 5 | `Result<T>` cho mọi thứ, kể cả lỗi lập trình | Lỗi lập trình thì cứ ném exception |
| 6 | Truyền entity thẳng ra ngoài thay vì `page.map(Dto::from)` | Lộ trường nhạy cảm |
| 7 | `record PageResult<T>(List<T> items)` không sao chép | Người ngoài sửa được. `List.copyOf` |
| 8 | Viết generic trước khi có kiểu thứ hai | Khuôn của cậu Bảo, nằm trên kệ |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Bốn lớp hay dùng: **`ApiResponse<T>`** (phong bì), **`PageResult<T>`** (chia trang, có `map`), **`Repository<T, ID>`** (thủ kho), **`Result<T>`** (kết quả hoặc lý do).
> - Lớp bao ngoài tốt thì có `map`.
> - Đọc chữ ký dài: từ ngoài vào trong, bỏ qua `? super`, `? extends` ở lượt đầu, rồi ráp kiểu thật vào.
> - Cụ thể trước, generic sau khi có kiểu thứ hai.
> - Nhận tham số rộng, trả về kiểu rõ ràng.
> - Không để sót cảnh báo `unchecked` nào.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Đọc chữ ký

Giải thích bằng lời, và cho biết `T`, `K`, `V`, `R` là gì trong ví dụ đi kèm:

1. `<R> Stream<R> map(Function<? super T, ? extends R> f)` với `users.stream().map(User::age)`
2. `V computeIfAbsent(K key, Function<? super K, ? extends V> f)` với `Map<String, List<User>> m`, gọi `m.computeIfAbsent("Hue", k -> new ArrayList<>())`
3. `static <T> Predicate<T> not(Predicate<? super T> p)` với `Predicate.not(String::isBlank)`
4. `<U> CompletableFuture<U> thenCompose(Function<? super T, ? extends CompletionStage<U>> f)` với một `CompletableFuture<Long>`, hàm trả về `CompletableFuture<User>`

<details>
<summary><b>Gợi ý</b></summary>

Bỏ các dấu `?` trước, đọc phần còn lại, rồi ráp kiểu thật.

</details>

<details>
<summary><b>Lời giải</b></summary>

1. "Đưa cách biến `T` thành `R`, tôi cho dòng `R`." `T` là `User`, `R` là `Integer`.
2. "Khóa này chưa có thì tạo giá trị bằng hàm của bạn, rồi trả về giá trị đang có." `K` là `String`, `V` là `List<User>`.
3. "Đưa một điều kiện, tôi trả về điều kiện ngược lại." `T` là `String`.
4. "Xong `T` thì chạy bước tiếp theo cũng bất đồng bộ, tôi trả về một lớp phẳng." `T` là `Long`, `U` là `User`.

</details>

### 12.2. Vừa: Either

Viết `Either<L, R>` giữ **đúng một** trong hai giá trị. Có `left(...)`, `right(...)` để tạo, `map(...)` chỉ đổi bên phải, `fold(...)` nhận hai hàm và trả về một kết quả chung. Thêm `static` `split(List<Either<L, R>>)` tách thành hai danh sách.

**Kết quả cần in ra:**

```text
got 40, bad: x
[1, 3] [bad: two, bad: four]
```

<details>
<summary><b>Gợi ý</b></summary>

`sealed interface` với hai record. `fold` có chữ ký `<T> T fold(Function<? super L, ? extends T> onLeft, Function<? super R, ? extends T> onRight)`. Có `fold` rồi thì `map` và `split` viết dựa vào nó.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;

sealed interface Either<L, R> {
    record Left<L, R>(L value) implements Either<L, R> { }

    record Right<L, R>(R value) implements Either<L, R> { }

    record Split<L, R>(List<L> lefts, List<R> rights) { }

    static <L, R> Either<L, R> left(L value) {
        return new Left<>(value);
    }

    static <L, R> Either<L, R> right(R value) {
        return new Right<>(value);
    }

    default <T> T fold(Function<? super L, ? extends T> onLeft, Function<? super R, ? extends T> onRight) {
        return switch (this) {
            case Left<L, R> l -> onLeft.apply(l.value());
            case Right<L, R> r -> onRight.apply(r.value());
        };
    }

    default <T> Either<L, T> map(Function<? super R, ? extends T> f) {
        return fold(Either::left, r -> Either.right(f.apply(r)));
    }

    static <L, R> Split<L, R> split(List<Either<L, R>> all) {
        List<L> lefts = new ArrayList<>();
        List<R> rights = new ArrayList<>();
        for (Either<L, R> e : all) {
            e.fold(lefts::add, rights::add);
        }
        return new Split<>(lefts, rights);
    }
}

public class Main {
    static Either<String, Integer> parse(String s) {
        try {
            return Either.right(Integer.parseInt(s));
        } catch (NumberFormatException e) {
            return Either.left("bad: " + s);
        }
    }

    public static void main(String[] args) {
        String good = parse("20").map(n -> n * 2).fold(e -> e, n -> "got " + n);
        String bad = parse("x").map(n -> n * 2).fold(e -> e, n -> "got " + n);
        System.out.println(good + ", " + bad);

        List<Either<String, Integer>> all = List.of("1", "two", "3", "four").stream().map(Main::parse).toList();
        Either.Split<String, Integer> split = Either.split(all);
        System.out.println(split.rights() + " " + split.lefts());
    }
}
```

Kết quả của `fold` được gán vào biến `String` trước rồi mới in. Đặt thẳng vào `println` thì Java không biết chọn `println(String)` hay `println(char[])`, vì `T` của `fold` còn đang phải suy ra. Đây là một ví dụ nữa cho việc Java nhìn vào **chỗ nhận kết quả**.

`Result<T>` ở mục 4 chính là `Either<String, T>` được đặt tên cho dễ hiểu. Trong dự án, tên có nghĩa thường tốt hơn tên trừu tượng.

</details>

### 12.3. Khó: Bộ lọc truy vấn an toàn kiểu

Viết để có thể gọi:

```java
Query<User> q = Query.from(users)
        .where(User::age, atLeast(18))
        .where(User::name, startsWith("M"))
        .orderBy(User::age);
```

`where` nhận cách lấy một trường kiểu `F` và một điều kiện áp dụng cho `F`. Viết `.where(User::age, startsWith("M"))` thì phải **không biên dịch được**. `orderBy` chỉ nhận trường so sánh được. `list()` trả về `List<T>`, `first()` trả về `Optional<T>`.

**Kết quả cần in ra:**

```text
[User[name=Manh, age=19], User[name=Minh, age=19], User[name=Mai, age=30]]
4 adults, first Mai
Optional.empty
```

<details>
<summary><b>Gợi ý</b></summary>

`<F> Query<T> where(Function<? super T, ? extends F> field, Predicate<? super F> condition)`. `orderBy` có thêm giới hạn `<F extends Comparable<? super F>>`. Mỗi lời gọi trả về một `Query` mới, không sửa cái cũ.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Comparator;
import java.util.List;
import java.util.Optional;
import java.util.function.Function;
import java.util.function.Predicate;
import java.util.stream.Stream;

final class Query<T> {
    private final List<T> source;
    private final Predicate<T> filter;
    private final Comparator<T> order;

    private Query(List<T> source, Predicate<T> filter, Comparator<T> order) {
        this.source = source;
        this.filter = filter;
        this.order = order;
    }

    static <T> Query<T> from(List<? extends T> source) {
        return new Query<>(List.copyOf(source), t -> true, null);
    }

    <F> Query<T> where(Function<? super T, ? extends F> field, Predicate<? super F> condition) {
        return new Query<>(source, filter.and(t -> condition.test(field.apply(t))), order);
    }

    <F extends Comparable<? super F>> Query<T> orderBy(Function<? super T, ? extends F> field) {
        Comparator<T> next = (a, b) -> field.apply(a).compareTo(field.apply(b));
        return new Query<>(source, filter, order == null ? next : order.thenComparing(next));
    }

    List<T> list() {
        Stream<T> matches = source.stream().filter(filter);
        return (order == null ? matches : matches.sorted(order)).toList();
    }

    Optional<T> first() {
        return list().stream().findFirst();
    }
}

final class Conditions {
    private Conditions() { }

    static <N extends Comparable<? super N>> Predicate<N> atLeast(N min) {
        return value -> value.compareTo(min) >= 0;
    }

    static Predicate<String> startsWith(String prefix) {
        return s -> s.startsWith(prefix);
    }
}

record User(String name, int age) { }

public class Main {
    public static void main(String[] args) {
        List<User> users = List.of(new User("Mai", 30), new User("Hung", 25), new User("Minh", 19),
                new User("My", 12), new User("Manh", 19));

        Query<User> adults = Query.<User>from(users).where(User::age, Conditions.atLeast(18));
        System.out.println(adults.where(User::name, Conditions.startsWith("M")).orderBy(User::age).orderBy(User::name).list());
        System.out.println(adults.list().size() + " adults, first " + adults.first().map(User::name).orElse("none"));
        System.out.println(adults.where(User::name, Conditions.startsWith("Z")).first());
    }
}
```

`adults` được dùng lại nhiều lần mà không lần nào ảnh hưởng lần nào, vì `Query` bất biến. Các thư viện truy vấn như QueryDSL và jOOQ dựa trên đúng ý tưởng này: **kiểu của trường quyết định điều kiện nào hợp lệ**.

</details>

---

## 13. Câu hỏi ôn tập

### Bốn lớp hay dùng

<details>
<summary><b>Câu 1:</b> <code>ApiResponse&lt;T&gt;</code> giải quyết chuyện gì?</summary>

Mọi câu trả lời có cùng hình dạng, chỉ phần dữ liệu `T` là thay đổi.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao <code>static &lt;T&gt; ApiResponse&lt;T&gt; ok(T data)</code> phải khai báo <code>&lt;T&gt;</code>?</summary>

Phương thức `static` không dùng được `T` của lớp. Chữ `<T>` này là một chỗ trống mới, chỉ tình cờ trùng tên. Nhờ vậy gọi được `ApiResponse.ok(user)` mà không ghi kiểu.

</details>

<details>
<summary><b>Câu 3:</b> <code>ApiResponse.error("...")</code> không có đối số kiểu <code>T</code>, Java suy ra <code>T</code> từ đâu?</summary>

Từ chỗ nhận kết quả, ví dụ kiểu trả về của phương thức đang gọi.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao <code>PageResult&lt;T&gt;</code> nên có <code>map</code>?</summary>

Để đổi phần tử từ entity sang DTO mà giữ nguyên thông tin trang.

</details>

<details>
<summary><b>Câu 5:</b> Chữ ký của <code>map</code> trên <code>PageResult&lt;T&gt;</code> là gì?</summary>

`<R> PageResult<R> map(Function<? super T, ? extends R> f)`.

</details>

<details>
<summary><b>Câu 6:</b> Trong <code>Repository&lt;T, ID&gt;</code>, hai tham số kiểu là gì?</summary>

Kiểu của đối tượng được cất, và kiểu của mã số. Ví dụ `Repository<User, Long>`: cất `User`, tìm bằng mã số kiểu `Long`.

</details>

<details>
<summary><b>Câu 7:</b> <code>interface UserRepository extends JpaRepository&lt;User, Long&gt;</code> đang làm gì?</summary>

Điền `User` và `Long` vào hai chỗ trống của `JpaRepository`.

</details>

<details>
<summary><b>Câu 8:</b> <code>InMemoryRepository</code> lấy mã số của <code>T</code> bằng cách nào khi không biết <code>T</code> là gì?</summary>

Nhận một `Function<T, ID>` lúc tạo. Ví dụ `new InMemoryRepository<>(User::id)`. Cách này không bắt entity phải cài đặt interface nào.

</details>

<details>
<summary><b>Câu 9:</b> <code>Result&lt;T&gt;</code> khác <code>Optional&lt;T&gt;</code> ở đâu?</summary>

`Result` cho biết lý do khi hỏng, `Optional` chỉ cho biết có hay không.

</details>

<details>
<summary><b>Câu 10:</b> Khi nào nên dùng <code>Result&lt;T&gt;</code> thay cho exception?</summary>

Khi hỏng là chuyện bình thường và người gọi xử lý ngay tại chỗ.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao <code>sealed</code> hợp với <code>Result&lt;T&gt;</code>?</summary>

Trình biên dịch biết chỉ có hai khả năng nên `switch` bắt xử lý đủ cả hai.

</details>

### Đọc chữ ký

<details>
<summary><b>Câu 12:</b> Mẹo đọc một chữ ký generic dài là gì?</summary>

Đọc từ ngoài vào trong, tạm bỏ qua `? super` và `? extends`, rồi ráp kiểu thật vào.

</details>

<details>
<summary><b>Câu 13:</b> Trong <code>Comparator.comparing(User::name)</code>, <code>T</code> và <code>U</code> là gì?</summary>

`T` là `User`, `U` là `String`. `comparing` trả về `Comparator<User>`, còn việc so sánh thật sự diễn ra giữa hai chuỗi.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao <code>U</code> trong <code>comparing</code> có giới hạn <code>Comparable</code>?</summary>

Vì phải so sánh các giá trị `U` lấy ra được. Lấy ra một kiểu không biết so sánh thì phải dùng bản hai tham số: `comparing(User::address, someComparator)`.

</details>

<details>
<summary><b>Câu 15:</b> Dấu <code>?</code> ở giữa <code>Collector&lt;T, ?, R&gt;</code> là gì?</summary>

Kiểu nội bộ trong lúc gom, người dùng không cần biết. Ví dụ `Collectors.averagingInt` cần giữ cả tổng lẫn số lượng, nhưng cách nó giữ là chuyện riêng của nó.

</details>

<details>
<summary><b>Câu 16:</b> <code>groupingBy(User::city, counting())</code> cho ra kiểu gì?</summary>

`Map<String, Long>`. Khóa là kết quả của `User::city`, giá trị là kết quả của `counting()`, luôn là `Long`.

</details>

### Thiết kế

<details>
<summary><b>Câu 17:</b> Khi nào nên viết một lớp thành generic?</summary>

Khi đã có ít nhất hai kiểu thật cần dùng cùng một logic giống hệt nhau.

</details>

<details>
<summary><b>Câu 18:</b> Dấu hiệu lạm dụng generics là gì?</summary>

Nhiều tham số kiểu, lớp con phải điền đủ thứ, và chỉ dùng ở một nơi.

</details>

<details>
<summary><b>Câu 19:</b> Tham số nên rộng hay hẹp? Kết quả trả về thì sao?</summary>

Tham số nên rộng (dùng wildcard khi hợp), kết quả nên rõ ràng, không có wildcard.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao không nên trả về <code>ApiResponse&lt;Object&gt;</code>?</summary>

Người gọi và tài liệu API không biết bên trong có gì. Swagger chỉ hiện ra một ô trống, còn người gọi trong Java phải ép kiểu và đoán. Hãy ghi rõ `ApiResponse<UserResponse>`.

</details>

<details>
<summary><b>Câu 21:</b> Khi nào đa hình là đủ, không cần generics?</summary>

Khi không cần nhớ lại kiểu cụ thể, chỉ cần gọi phương thức của lớp cha.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao dùng <code>Map&lt;String, Object&gt;</code> thay cho DTO là không tốt?</summary>

Mất kiểm tra kiểu, gõ nhầm tên khóa hay ép sai kiểu tới lúc chạy mới biết.

</details>

### Ôn cả phần

<details>
<summary><b>Câu 23:</b> Generics bắt lỗi lúc nào?</summary>

Lúc biên dịch. Lúc chạy thì thông tin kiểu đã bị xóa. Vì vậy cảnh báo `unchecked` lúc biên dịch là lời cuối cùng bạn nhận được.

</details>

<details>
<summary><b>Câu 24:</b> <code>List&lt;Dog&gt;</code> truyền vào <code>List&lt;Animal&gt;</code> được không? Sửa tham số thế nào?</summary>

Không. Sửa thành `List<? extends Animal>` nếu chỉ đọc. Nếu cần cả thêm vào, thì phải đi theo từng kiểu cụ thể: `<T extends Animal> void f(List<T> list, T item)`.

</details>

<details>
<summary><b>Câu 25:</b> Muốn bỏ <code>Dog</code> vào một danh sách nhận từ bên ngoài thì tham số nên viết gì?</summary>

`List<? super Dog>`. Nhờ vậy nhận được `List<Dog>`, `List<Animal>` và cả `List<Object>`.

</details>

<details>
<summary><b>Câu 26:</b> Lúc chạy có phân biệt được <code>List&lt;String&gt;</code> và <code>List&lt;Integer&gt;</code> không?</summary>

Không, vì thông tin kiểu đã bị xóa. `list instanceof ArrayList<?>` thì hỏi được, còn bên trong là chuỗi hay số thì phải nhìn từng phần tử.

</details>

<details>
<summary><b>Câu 27:</b> Ép kiểu có kiểm tra với kiểu <code>T</code> làm thế nào?</summary>

Nhận `Class<T> type` rồi gọi `type.cast(value)`. Sai kiểu thì `ClassCastException` ném ra ngay tại dòng đó, thay vì ở một chỗ xa lạ như `(T) value`.

</details>

<details>
<summary><b>Câu 28:</b> Đọc JSON thành <code>List&lt;User&gt;</code> bằng Jackson thế nào cho đúng?</summary>

Truyền `new TypeReference<List<User>>() { }`. Đưa `List.class` vào thì Jackson không biết phần tử là gì và trả về các `LinkedHashMap`.

</details>

<details>
<summary><b>Câu 29:</b> <code>Optional&lt;String&gt;.map</code> với hàm trả về <code>Optional&lt;Integer&gt;</code> ra gì? Dùng gì để tránh?</summary>

`Optional<Optional<Integer>>`. Dùng `flatMap`. `map` luôn bọc kết quả thêm một lớp hộp, còn `flatMap` giữ nguyên cái hộp mà hàm đã trả về.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao <code>ApiResponse&lt;Dog&gt;</code> không gán được cho <code>ApiResponse&lt;Animal&gt;</code>?</summary>

Generics là bất biến: hai kiểu đó không có quan hệ cha con. Cách chữa là tạo lại: `ApiResponse.<Animal>ok(dog)`, hoặc cho nơi nhận khai báo `ApiResponse<? extends Animal>`.

</details>

---

| [« Bài 5: Xóa kiểu](./05-type-erasure.md) | [Về đầu trang](#bài-6-generics-trong-dự-án-thật-best-practices) | [Phần Exceptions: Làm quen với ngoại lệ »](../exceptions/01-overview.md) |
| :--- | :---: | ---: |
