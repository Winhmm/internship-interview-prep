# Bài 2: Decorator, bọc thêm một lớp để thêm tính năng

> **Design Patterns · Nhóm cấu trúc (Structural) · Bài 2/4**
>
> Muốn thêm tính năng cho một lớp, phản xạ đầu tiên là viết lớp con. Nhưng có ba tính năng thì cần tám lớp con, năm tính năng thì ba mươi hai. **Decorator** đi đường khác: mỗi tính năng là một **lớp vỏ**, muốn gì thì bọc nấy, bọc bao nhiêu lớp cũng được, mà bên ngoài nhìn vẫn là **cùng một kiểu**. Bạn đã dùng nó nếu từng viết `new BufferedReader(new FileReader(...))`.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu vì sao kế thừa làm số lớp bùng nổ
- [x] Viết được Decorator và giải thích đúng đường đi của lời gọi qua từng lớp vỏ
- [x] Biết vì sao **thứ tự bọc** lại quan trọng
- [x] Dùng Decorator để thêm ghi log, thử lại, cache cho một service có sẵn
- [x] Nhận ra Decorator trong `java.io` và `Collections`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Decorator))
    Vấn đề
      Bùng nổ lớp con
      Không sửa lớp cũ
    Cách viết
      Cùng interface
      Chứa cái bên trong
      Gọi rồi thêm
    Cần hiểu
      Đi vào rồi đi ra
      Thứ tự bọc
    Dùng thật
      Ghi log
      Thử lại
      Cache
    Có sẵn
      BufferedReader
      GZIPOutputStream
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hai chữ **là** và **có**: decorator **là** một `Dish`, và **có** một `Dish` bên trong. Cả hai điều cùng lúc. Hiểu được chỗ này là hiểu cả pattern.
> 2. Khi dạy, dùng áo mùa đông: mặc áo thun, khoác thêm áo len, khoác thêm áo mưa. Mặc mấy lớp thì bạn vẫn là bạn.
> 3. Tự vẽ mũi tên đi vào rồi đi ra cho `price()` với ba lớp bọc. Vẽ được một lần là không bao giờ nhầm nữa.

> [!NOTE]
> **Kiến thức cần có trước:** [Interface](../../java-core/oop/08-interface.md), [Kế thừa](../../java-core/oop/03-inheritance.md). Nên đọc [Adapter](./01-adapter.md) trước để thấy chỗ khác nhau.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ có phần kết quả đều đã được biên dịch và chạy thật bằng JDK 21, ví dụ có Spring thì chạy với Spring Framework 7 (muốn tự chạy thì dán vào một project Spring Boot).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bài toán: lớp con sinh sôi](#1-bài-toán-lớp-con-sinh-sôi)
2. [Viết Decorator](#2-viết-decorator)
3. [Cấu trúc](#3-cấu-trúc)
4. [Dùng thật: thêm tính năng cho một service](#4-dùng-thật-thêm-tính-năng-cho-một-service)
5. [Khi nào dùng, khi nào không?](#5-khi-nào-dùng-khi-nào-không)
6. [Decorator có sẵn trong Java](#6-decorator-có-sẵn-trong-java)
7. [Viết gọn bằng lambda](#7-viết-gọn-bằng-lambda)
8. [Phân biệt với cái giống nó](#8-phân-biệt-với-cái-giống-nó)
9. [Ví dụ tổng hợp: thông báo nhiều lớp vỏ](#9-ví-dụ-tổng-hợp-thông-báo-nhiều-lớp-vỏ)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán phở có một món gốc: **phở thường**, 40 nghìn. Khách gọi thêm:

- Thêm trứng: cộng 7 nghìn.
- Thêm thịt: cộng 20 nghìn.
- Thêm quẩy: cộng 5 nghìn.

Quán có cần in thực đơn đủ mọi kiểu "phở trứng", "phở thịt", "phở trứng thịt", "phở trứng quẩy", "phở thịt quẩy", "phở trứng thịt quẩy" không? Không. Người tính tiền chỉ làm thế này: lấy giá tô phở, **cộng thêm** từng món.

Để ý một điều nhỏ mà quan trọng: **tô phở thêm trứng thì vẫn là một tô phở**. Vẫn bưng ra bàn như cũ, vẫn ăn như cũ, và vẫn **gọi thêm** được nữa.

![Tô phở thường được bọc thêm trứng, rồi thịt, rồi quẩy, giá cộng dần qua từng lớp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/decorator-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Component** | Interface chung của món gốc và mọi lớp vỏ | "Một món ăn" |
| **Concrete Component** | Đối tượng gốc, nằm trong cùng | Tô phở thường |
| **Decorator** | Lớp vỏ: cũng là món ăn, và chứa một món ăn bên trong | "Thêm trứng" |
| **Bọc (wrap)** | Đưa đối tượng cũ vào constructor của lớp vỏ | Cho trứng vào tô |
| **Chuyển tiếp (delegate)** | Gọi cùng phương thức đó trên đối tượng bên trong | "Tô phở này bao nhiêu?" |
| **Bùng nổ lớp (class explosion)** | Số lớp tăng theo cấp số nhân | In thực đơn cho mọi kiểu kết hợp |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết được Decorator và giải thích đường đi của lời gọi |
| **Lần hai** | 4, 5, 7 | Dùng Decorator cho service thật, biết chọn thứ tự bọc |
| **Khi ôn phỏng vấn** | 6, 8 | Đọc được java.io, phân biệt với Proxy và kế thừa |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bài toán: lớp con sinh sôi

### 1.1. Cách một: lớp con

```java
class Pho {
    int price() {
        return 40;
    }
}

class PhoWithEgg extends Pho {
    int price() {
        return super.price() + 7;
    }
}

class PhoWithBeef extends Pho {
    int price() {
        return super.price() + 20;
    }
}

class PhoWithEggAndBeef extends PhoWithEgg {      // lặp lại con số 20
    int price() {
        return super.price() + 20;
    }
}
```

Đếm xem cần bao nhiêu lớp:

| Số món thêm | Số lớp phải viết |
| :---: | :---: |
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 5 | 32 |
| 10 | 1.024 |

Mỗi món thêm làm **gấp đôi** số lớp, vì mọi tô cũ đều có thêm bản "có món mới". Và đó là chưa tính "hai phần trứng".

### 1.2. Cách hai: một lớp nhiều cờ

```java
class Pho {
    boolean egg;
    boolean beef;
    boolean dough;

    int price() {
        int total = 40;
        if (egg) {
            total += 7;
        }
        if (beef) {
            total += 20;
        }
        if (dough) {
            total += 5;
        }
        return total;
    }
}
```

Đỡ hơn nhiều, và **với ba món thì cách này hoàn toàn ổn**. Nhưng:

- Thêm món nào cũng phải mở lớp `Pho` ra sửa.
- Hai phần trứng thì cờ `boolean` không diễn tả được.
- Nếu `Pho` là lớp của thư viện thì không sửa được.

---

## 2. Viết Decorator

### 2.1. Hai điều cùng lúc

Lớp "thêm trứng" phải thỏa **cả hai**:

1. Nó **là** một món ăn (`implements Dish`), để bưng ra bàn được, và để bọc tiếp được.
2. Nó **có** một món ăn bên trong (`private final Dish inner`), để biết giá gốc mà cộng.

```java
interface Dish {                                          // Component
    int price();

    String name();
}

class Pho implements Dish {                               // món gốc
    public int price() {
        return 40;
    }

    public String name() {
        return "pho";
    }
}

class Egg implements Dish {                               // 1. LÀ một món ăn
    private final Dish inner;                             // 2. CÓ một món ăn bên trong

    Egg(Dish inner) {
        this.inner = inner;
    }

    public int price() {
        return inner.price() + 7;                         // hỏi bên trong, rồi thêm phần mình
    }

    public String name() {
        return inner.name() + " + egg";
    }
}

class Beef implements Dish {
    private final Dish inner;

    Beef(Dish inner) {
        this.inner = inner;
    }

    public int price() {
        return inner.price() + 20;
    }

    public String name() {
        return inner.name() + " + beef";
    }
}

public class Main {
    static void serve(Dish dish) {                        // chỉ biết Dish, không quan tâm mấy lớp vỏ
        System.out.println(dish.name() + " = " + dish.price());
    }

    public static void main(String[] args) {
        serve(new Pho());
        serve(new Egg(new Pho()));
        serve(new Beef(new Egg(new Pho())));
        serve(new Egg(new Egg(new Pho())));               // hai trứng, không cần viết gì thêm
    }
}
```

**Kết quả:**

```text
pho = 40
pho + egg = 47
pho + egg + beef = 67
pho + egg + egg = 54
```

Ba lớp nhỏ mà ghép được vô số tô. Mười món thêm thì cần **mười** lớp vỏ, thay vì 1.024 lớp.

### 2.2. Lời gọi đi thế nào?

Đây là phần quan trọng nhất bài. Xem `new Beef(new Egg(new Pho())).price()`:

![Lời gọi price đi từ lớp vỏ ngoài cùng là Beef vào Egg rồi vào Pho, sau đó kết quả đi ngược ra: 40, 47, 67](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/decorator-layers.png)

```mermaid
sequenceDiagram
    participant C as serve
    participant B as Beef
    participant E as Egg
    participant P as Pho
    C->>B: price()
    B->>E: inner.price()
    E->>P: inner.price()
    P-->>E: 40
    E-->>B: 40 + 7 = 47
    B-->>C: 47 + 20 = 67
```

Đọc thành lời:

1. Người tính tiền hỏi lớp **ngoài cùng**: "bao nhiêu?"
2. `Beef` không biết. Nó hỏi thứ bên trong nó.
3. `Egg` cũng không biết. Nó hỏi tiếp vào trong.
4. `Pho` biết: 40.
5. Kết quả **đi ngược ra**, mỗi lớp cộng thêm phần của mình.

`Beef` không hề biết bên trong nó là `Egg` hay `Pho`. Nó chỉ biết đó là một `Dish`. Vì vậy ghép kiểu nào cũng chạy.

---

## 3. Cấu trúc

```mermaid
classDiagram
    class Dish {
        <<interface>>
        +price() int
        +name() String
    }
    class Pho {
        +price() int
        +name() String
    }
    class Egg {
        -Dish inner
        +price() int
        +name() String
    }
    class Beef {
        -Dish inner
        +price() int
        +name() String
    }
    Dish <|.. Pho
    Dish <|.. Egg
    Dish <|.. Beef
    Egg o--> Dish : bọc
    Beef o--> Dish : bọc
```

Dấu hiệu nhận ra Decorator: một lớp có **hai mũi tên cùng chỉ tới một interface**. Một cái là "cài đặt", một cái là "chứa".

### 3.1. Lớp vỏ cha cho đỡ lặp

Khi interface có nhiều phương thức mà mỗi lớp vỏ chỉ muốn thay một, người ta viết một lớp cha **chuyển tiếp hết** vào trong:

```java
import java.util.List;

interface Playlist {
    void add(String song);

    int size();

    List<String> songs();
}

abstract class PlaylistDecorator implements Playlist {           // chuyển tiếp tất cả
    protected final Playlist inner;

    protected PlaylistDecorator(Playlist inner) {
        this.inner = inner;
    }

    public void add(String song) {
        inner.add(song);
    }

    public int size() {
        return inner.size();
    }

    public List<String> songs() {
        return inner.songs();
    }
}

class SimplePlaylist implements Playlist {
    private final List<String> songs = new java.util.ArrayList<>();

    public void add(String song) {
        songs.add(song);
    }

    public int size() {
        return songs.size();
    }

    public List<String> songs() {
        return List.copyOf(songs);
    }
}

class NoDuplicates extends PlaylistDecorator {                   // chỉ thay đúng cái cần thay
    NoDuplicates(Playlist inner) {
        super(inner);
    }

    @Override
    public void add(String song) {
        if (inner.songs().contains(song)) {
            System.out.println("  already there: " + song);
            return;                                              // không chuyển tiếp nữa
        }
        super.add(song);
    }
}

public class Main {
    public static void main(String[] args) {
        Playlist list = new NoDuplicates(new SimplePlaylist());
        list.add("Rain");
        list.add("Sun");
        list.add("Rain");
        System.out.println(list.size() + " " + list.songs());
    }
}
```

**Kết quả:**

```text
  already there: Rain
2 [Rain, Sun]
```

Để ý: lớp vỏ có quyền **không** chuyển tiếp. Nó làm được ba việc: thêm trước, thêm sau, hoặc chặn lại.

---

## 4. Dùng thật: thêm tính năng cho một service

### 4.1. Tình huống

Có `WeatherService` gọi một API thời tiết. Nó chạy được, nhưng: thỉnh thoảng mạng lỗi, gọi nhiều thì tốn tiền, và không ai biết nó chậm bao nhiêu. Bạn cần thêm **thử lại**, **cache**, **ghi log**. Nhét cả ba vào `WeatherService` thì nó thành một mớ hỗn độn, và service khác cần thử lại thì phải chép.

Mỗi tính năng một lớp vỏ:

```java
import java.util.HashMap;
import java.util.Map;

interface WeatherService {
    String today(String city);
}

class ApiWeatherService implements WeatherService {              // việc chính, không biết gì tới log, cache
    private int calls = 0;

    public String today(String city) {
        calls++;
        System.out.println("      [api] call #" + calls);
        if (calls == 1) {
            throw new IllegalStateException("network error");     // giả lập: lần đầu mạng chập chờn
        }
        return city + ": sunny";
    }
}

record RetryWeather(WeatherService inner, int times) implements WeatherService {
    public String today(String city) {
        for (int attempt = 1; ; attempt++) {
            try {
                return inner.today(city);
            } catch (IllegalStateException e) {
                System.out.println("    [retry] attempt " + attempt + " failed: " + e.getMessage());
                if (attempt == times) {
                    throw e;
                }
            }
        }
    }
}

record CachedWeather(WeatherService inner, Map<String, String> cache) implements WeatherService {
    public String today(String city) {
        String saved = cache.get(city);
        if (saved != null) {
            System.out.println("  [cache] hit");
            return saved;                                         // khỏi đi vào trong
        }
        System.out.println("  [cache] miss");
        String fresh = inner.today(city);
        cache.put(city, fresh);
        return fresh;
    }
}

record LoggedWeather(WeatherService inner) implements WeatherService {
    public String today(String city) {
        System.out.println("[log] ask " + city);
        String result = inner.today(city);
        System.out.println("[log] got " + result);
        return result;
    }
}

public class Main {
    public static void main(String[] args) {
        WeatherService service =
                new LoggedWeather(
                        new CachedWeather(
                                new RetryWeather(
                                        new ApiWeatherService(), 3), new HashMap<>()));

        service.today("Hue");
        System.out.println("---- second time ----");
        service.today("Hue");
    }
}
```

**Kết quả:**

```text
[log] ask Hue
  [cache] miss
      [api] call #1
    [retry] attempt 1 failed: network error
      [api] call #2
[log] got Hue: sunny
---- second time ----
[log] ask Hue
  [cache] hit
[log] got Hue: sunny
```

- `ApiWeatherService` không đổi một chữ.
- Nơi dùng vẫn chỉ gọi `service.today("Hue")`.
- Không muốn cache khi chạy test? Bỏ một dòng lúc lắp ráp.
- Lần thứ hai, lời gọi dừng ở lớp cache, không đi vào `retry` và `api`.

### 4.2. Thứ tự bọc quyết định kết quả

Ví dụ tính tiền: giảm 10%, và cộng phí giao 20 nghìn. Bọc khác thứ tự thì ra số khác:

```java
interface Bill {
    int total();
}

record Food(int total) implements Bill {
}

record Discount10(Bill inner) implements Bill {
    public int total() {
        return inner.total() * 90 / 100;
    }
}

record ShippingFee(Bill inner) implements Bill {
    public int total() {
        return inner.total() + 20;
    }
}

public class Main {
    public static void main(String[] args) {
        Bill discountFirst = new ShippingFee(new Discount10(new Food(200)));
        Bill feeFirst = new Discount10(new ShippingFee(new Food(200)));
        System.out.println("discount inside, fee outside: " + discountFirst.total());
        System.out.println("fee inside, discount outside: " + feeFirst.total());
    }
}
```

**Kết quả:**

```text
discount inside, fee outside: 200
fee inside, discount outside: 198
```

- Cách một: 200 giảm còn 180, cộng 20 thành **200**.
- Cách hai: 200 cộng 20 thành 220, giảm còn **198**. Giảm giá luôn cả phí giao.

> **Lớp trong cùng chạy xong trước.** Với cache và thử lại ở mục 4.1 cũng vậy: đặt log ở ngoài cùng thì thấy cả lần trúng cache, đặt log bên trong cache thì chỉ thấy những lần gọi API thật. Không có thứ tự nào luôn đúng, phải chọn theo điều mình muốn.

---

## 5. Khi nào dùng, khi nào không?

| Nên dùng | Không nên |
| :--- | :--- |
| Nhiều tính năng nhỏ, **ghép tự do** với nhau | Chỉ có một, hai tính năng cố định: viết thẳng vào |
| Không sửa được lớp gốc | Interface có 20 phương thức mà chỉ thêm việc cho một |
| Bật tắt tính năng lúc lắp ráp | Tính năng mới cần đụng vào phần `private` của lớp gốc |
| Muốn mỗi lớp chỉ lo một việc | Bên ngoài cần biết chính xác lớp gốc là gì |

**Được gì:** thêm tính năng không sửa code cũ, ghép tùy ý, mỗi lớp nhỏ và dễ test riêng.

**Mất gì:**

- Nhiều lớp nhỏ na ná nhau.
- Khó gỡ lỗi: vết lỗi (stack trace) đi qua nhiều lớp vỏ.
- **Không còn nhận ra lớp gốc:** `service instanceof ApiWeatherService` ra `false`, vì lớp ngoài cùng là lớp vỏ.

---

## 6. Decorator có sẵn trong Java

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. `java.io` là một cửa hàng Decorator

Đây là lý do code đọc ghi file trông như búp bê Nga:

```java
import java.io.BufferedOutputStream;
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.OutputStream;
import java.nio.charset.StandardCharsets;
import java.util.zip.GZIPInputStream;
import java.util.zip.GZIPOutputStream;

public class Main {
    public static void main(String[] args) throws IOException {
        byte[] text = "pho ".repeat(1_000).getBytes(StandardCharsets.UTF_8);

        ByteArrayOutputStream target = new ByteArrayOutputStream();            // gốc
        try (OutputStream out = new BufferedOutputStream(new GZIPOutputStream(target))) {   // hai lớp vỏ
            out.write(text);                                                   // vẫn chỉ là write
        }
        System.out.println("before: " + text.length + " bytes");
        System.out.println("after:  " + target.size() + " bytes");

        byte[] back = new GZIPInputStream(new ByteArrayInputStream(target.toByteArray())).readAllBytes();
        System.out.println("same?   " + java.util.Arrays.equals(text, back));
    }
}
```

**Kết quả:**

```text
before: 4000 bytes
after:  45 bytes
same?   true
```

| Lớp | Vai |
| :--- | :--- |
| `OutputStream` | Component |
| `FileOutputStream`, `ByteArrayOutputStream` | Gốc: nơi dữ liệu thật sự tới |
| `BufferedOutputStream` | Lớp vỏ: gom lại ghi một thể |
| `GZIPOutputStream` | Lớp vỏ: nén |

`BufferedReader` bọc một `Reader` và thêm `readLine()` ([bài đọc ghi chữ](../../java-core/file-io/03-readers-and-writers.md)). Còn `InputStreamReader` đứng giữa chúng thì lại là **Adapter**, vì nó đổi từ `InputStream` sang `Reader`.

### 6.2. Lớp vỏ của `Collections`

`Collections.synchronizedList(list)` nhận `List`, trả về `List`, thêm khóa quanh mỗi lời gọi. `Collections.unmodifiableList(list)` cũng vậy, nhưng chặn mọi thao tác sửa.

### 6.3. Trong Spring

- `HttpServletRequestWrapper`: bọc một request để đổi vài thứ trước khi đưa vào trong. Hay dùng trong filter.
- `PasswordEncoder` có `DelegatingPasswordEncoder`: xem tên thuật toán ở đầu chuỗi rồi chuyển cho đúng bộ mã hóa bên trong. Hình dáng "bọc và chuyển tiếp" giống, mục đích là chọn lựa.
- Bạn có thể tự viết một `@Primary` bean bọc bean khác. Nhưng với log, cache, thử lại, dự án Spring thường dùng `@Cacheable` và AOP, tức là [Proxy](./04-proxy.md).

---

## 7. Viết gọn bằng lambda

Interface chỉ có **một** phương thức thì lớp vỏ có thể là một phương thức nhận hàm, trả về hàm:

```java
import java.util.function.UnaryOperator;

public class Main {
    static UnaryOperator<String> withLog(UnaryOperator<String> inner) {
        return text -> {
            String result = inner.apply(text);
            System.out.println("  '" + text + "' -> '" + result + "'");
            return result;
        };
    }

    public static void main(String[] args) {
        UnaryOperator<String> trim = String::strip;
        UnaryOperator<String> upper = String::toUpperCase;

        UnaryOperator<String> clean = text -> withLog(upper).apply(withLog(trim).apply(text));
        System.out.println(clean.apply("  pho bo "));
    }
}
```

**Kết quả:**

```text
  '  pho bo ' -> 'pho bo'
  'pho bo' -> 'PHO BO'
PHO BO
```

Với các hàm biến đổi đơn giản, Java có sẵn `andThen` và `compose` để nối ([bài functional interface](../../java-core/lambda-and-streams/02-functional-interfaces.md)). Interface nhiều phương thức thì vẫn nên viết lớp.

---

## 8. Phân biệt với cái giống nó

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Với kế thừa

| | Kế thừa | Decorator |
| :--- | :--- | :--- |
| Chọn tính năng lúc nào? | Lúc viết code | **Lúc chạy** |
| Ghép nhiều tính năng | Phải viết lớp cho mỗi tổ hợp | Bọc nhiều lớp |
| Thêm hai lần cùng một thứ | Không | Được |
| Thấy phần `protected` của lớp gốc | Có | Không |

### 8.2. Với Proxy

Hai sơ đồ **giống hệt nhau**: cùng interface, cùng chứa đối tượng bên trong. Khác ở **ý định**:

| | Decorator | Proxy |
| :--- | :--- | :--- |
| Để làm gì? | **Thêm** việc hoặc kết quả mới | **Kiểm soát** việc gọi: được gọi không, gọi lúc nào |
| Ai bọc? | Nơi dùng tự bọc, biết mình bọc gì | Thường có sẵn, nơi dùng không biết |
| Bọc nhiều lớp? | Thường xuyên | Thường một lớp |
| Ví dụ | Thêm trứng | Thư ký chặn cửa |

Lớp cache ở mục 4 nằm ngay ranh giới: gọi là "caching decorator" hay "caching proxy" đều có người dùng. Đừng mất thời gian tranh cãi, hãy nói được **nó làm gì**.

---

## 9. Ví dụ tổng hợp: thông báo nhiều lớp vỏ

Gửi thông báo cho khách. Bản gốc chỉ gửi. Các tính năng ghép thêm: che số điện thoại, chặn giờ khuya, giới hạn độ dài. Mỗi khách hàng doanh nghiệp chọn một bộ khác nhau **trong cấu hình**:

```java
import java.util.List;
import java.util.Map;
import java.util.function.UnaryOperator;

interface Notifier {
    void send(String to, String text);
}

class ConsoleNotifier implements Notifier {
    public void send(String to, String text) {
        System.out.println("  -> " + to + ": " + text);
    }
}

record HidePhone(Notifier inner) implements Notifier {
    public void send(String to, String text) {
        inner.send(to, text.replaceAll("\\b0\\d{9}\\b", "0*********"));     // sửa đầu vào rồi chuyển tiếp
    }
}

record MaxLength(Notifier inner, int max) implements Notifier {
    public void send(String to, String text) {
        inner.send(to, text.length() <= max ? text : text.substring(0, max - 3) + "...");
    }
}

record QuietHours(Notifier inner, int hourNow) implements Notifier {
    public void send(String to, String text) {
        if (hourNow >= 22 || hourNow < 7) {
            System.out.println("  (quiet hours, skipped)");                  // chặn lại, không chuyển tiếp
            return;
        }
        inner.send(to, text);
    }
}

public class Main {
    static Notifier build(List<String> features, int hourNow) {
        Map<String, UnaryOperator<Notifier>> wrappers = Map.of(              // tên trong cấu hình -> cách bọc
                "hide-phone", HidePhone::new,
                "max-15", inner -> new MaxLength(inner, 15),
                "quiet", inner -> new QuietHours(inner, hourNow));

        Notifier notifier = new ConsoleNotifier();
        for (String feature : features) {
            notifier = wrappers.get(feature).apply(notifier);                // bọc dần từ trong ra ngoài
        }
        return notifier;
    }

    public static void main(String[] args) {
        String text = "Call 0901234567 for your order";

        System.out.println("Shop A, no feature:");
        build(List.of(), 10).send("An", text);
        System.out.println("Shop B, hide phone:");
        build(List.of("hide-phone"), 10).send("An", text);
        System.out.println("Shop C, hide phone first, then cut to 15:");
        build(List.of("max-15", "hide-phone"), 10).send("An", text);
        System.out.println("Shop C, WRONG order:");
        build(List.of("hide-phone", "max-15"), 10).send("An", text);
        System.out.println("Shop D, quiet hours at 23h:");
        build(List.of("hide-phone", "quiet"), 23).send("An", text);
    }
}
```

**Kết quả:**

```text
Shop A, no feature:
  -> An: Call 0901234567 for your order
Shop B, hide phone:
  -> An: Call 0********* for your order
Shop C, hide phone first, then cut to 15:
  -> An: Call 0******...
Shop C, WRONG order:
  -> An: Call 0901234...
Shop D, quiet hours at 23h:
  (quiet hours, skipped)
```

- Ba lớp vỏ cho ra ba kiểu tác động khác nhau: **sửa đầu vào**, **cắt bớt**, **chặn hẳn**.
- Bộ tính năng là một danh sách chữ, đọc từ cấu hình được. Kế thừa không bao giờ làm được chuyện này lúc đang chạy.
- Cửa hàng C: `hide-phone` bọc ngoài `max-15` nên số điện thoại được che **trước**, rồi mới cắt. Đảo thứ tự thì số bị cắt cụt trước, phần che không nhận ra đó là số điện thoại nữa, và **lộ mất bảy chữ số**. Cùng hai lớp vỏ, chỉ khác thứ tự.

---

## 10. Đoán kết quả

### 10.1. In ra gì?

```java
interface Text {
    String get();
}

public class Main {
    static Text star(Text inner) {
        return () -> "*" + inner.get() + "*";
    }

    static Text bracket(Text inner) {
        return () -> "[" + inner.get() + "]";
    }

    public static void main(String[] args) {
        System.out.println(star(bracket(() -> "hi")).get());
        System.out.println(bracket(star(() -> "hi")).get());
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

In ra `*[hi]*` rồi `[*hi*]`. Lớp ngoài cùng trong code cũng là lớp ngoài cùng trong kết quả. Đây là cách dễ nhất để nhớ thứ tự bọc.

</details>

### 10.2. Mấy lần gọi API?

Ở mục 4.1, đổi thứ tự: `new RetryWeather(new CachedWeather(new ApiWeatherService(), ...), 3)`. Gọi `today("Hue")` hai lần thì API bị gọi mấy lần?

<details>
<summary><b>Xem đáp án</b></summary>

**Hai lần**, giống như trước. Lần đầu: cache trượt, API lỗi, lỗi đi xuyên qua cache (chưa kịp lưu), lớp thử lại gọi vào trong lần nữa, cache lại trượt, API thành công, lưu. Lần hai: trúng cache. Khác biệt nằm ở chỗ `[cache] miss` in ra hai lần trong lượt đầu. Thứ tự không phải lúc nào cũng làm đổi kết quả, nhưng lúc nào cũng nên nghĩ tới.

</details>

### 10.3. Còn nhận ra không?

`Dish dish = new Egg(new Pho());` thì `dish instanceof Pho` là gì?

<details>
<summary><b>Xem đáp án</b></summary>

**false.** Đối tượng ngoài cùng là `Egg`. Tô phở nằm bên trong, trong một thuộc tính `private`. Vì vậy code nào hay hỏi `instanceof` hoặc ép kiểu về lớp gốc sẽ hỏng khi có người bọc thêm vỏ.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên gọi `inner` | Mất luôn việc chính. Chỉ bỏ qua khi **cố ý** chặn |
| 2 | Gọi `inner` hai lần trong một phương thức | Trừ tiền hai lần, gửi hai tin |
| 3 | Lớp vỏ cài đặt interface **khác** | Không bọc tiếp được. Đó là Adapter rồi |
| 4 | Không nghĩ tới thứ tự | Giảm giá cả phí ship, che số điện thoại sau khi đã cắt |
| 5 | Lớp vỏ ép kiểu `(Pho) inner` | Hỏng ngay khi bên trong là lớp vỏ khác |
| 6 | Interface quá to | Mỗi lớp vỏ phải chuyển tiếp hai chục phương thức. Tách nhỏ interface |
| 7 | Lắp ráp ở nhiều nơi, mỗi nơi một thứ tự | Gom vào một factory |
| 8 | Bọc 7, 8 lớp | Gỡ lỗi rất khổ. Xem lại có gộp được không |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Decorator** thêm tính năng cho một đối tượng bằng cách **bọc** nó, không sửa lớp gốc.
> - **Hai điều cùng lúc:** lớp vỏ **là** một Component, và **có** một Component bên trong.
> - **Đường đi:** lời gọi đi từ ngoài vào trong, kết quả đi từ trong ra ngoài.
> - Lớp vỏ có thể thêm việc **trước**, **sau**, hoặc **chặn** luôn.
> - **Thứ tự bọc** có thể làm đổi kết quả.
> - Kế thừa thì số lớp **nhân** lên, Decorator thì **cộng** thêm.
> - **Có sẵn:** `BufferedReader`, `GZIPOutputStream`, `Collections.synchronizedList`.

**Trả lời phỏng vấn trong 30 giây:** *"Decorator thêm tính năng cho đối tượng bằng cách bọc nó trong một lớp khác có cùng interface. Lớp vỏ giữ đối tượng gốc bên trong, chuyển lời gọi vào rồi làm thêm việc của mình. Vì cùng interface nên bọc được nhiều lớp và ghép tùy ý, tránh việc phải viết lớp con cho mọi tổ hợp. Ví dụ quen nhất là java.io: BufferedInputStream bọc FileInputStream. Khi dùng cần để ý thứ tự bọc vì nó có thể làm đổi kết quả."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Trang trí câu chào

Có `interface Greeting { String text(); }` và bản gốc trả về `"hello"`. Viết hai lớp vỏ: `Loud` đổi thành chữ hoa, `Excited` thêm `"!!!"` ở cuối. In ra kết quả của cả hai thứ tự bọc. Có khác nhau không?

<details>
<summary><b>Gợi ý</b></summary>

Dùng `record` cho gọn: `record Loud(Greeting inner) implements Greeting`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
interface Greeting {
    String text();
}

record Loud(Greeting inner) implements Greeting {
    public String text() {
        return inner.text().toUpperCase();
    }
}

record Excited(Greeting inner) implements Greeting {
    public String text() {
        return inner.text() + "!!!";
    }
}

public class Main {
    public static void main(String[] args) {
        Greeting hello = () -> "hello";
        System.out.println(new Loud(new Excited(hello)).text());
        System.out.println(new Excited(new Loud(hello)).text());
    }
}
```

**Kết quả:**

```text
HELLO!!!
HELLO!!!
```

Giống nhau, vì viết hoa dấu chấm than thì nó vẫn là dấu chấm than. Nếu `Excited` thêm chữ `" yeah"` thì sẽ khác.

</details>

### 13.2. Vừa: Đo giờ và giới hạn số lần gọi

Có `interface Calculator { long compute(int n); }`. Viết `Timed` in ra mỗi lần tính mất bao nhiêu mili giây, và `LimitedCalls` chỉ cho gọi tối đa `max` lần, quá thì ném `IllegalStateException`. Ghép cả hai.

<details>
<summary><b>Gợi ý</b></summary>

`LimitedCalls` cần nhớ số lần đã gọi nên phải là lớp thường, không phải `record`. Đồng hồ nên được đưa vào từ ngoài, để khi thử thì dùng đồng hồ giả.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.function.LongSupplier;

interface Calculator {
    long compute(int n);
}

class SumCalculator implements Calculator {
    public long compute(int n) {
        long sum = 0;
        for (int i = 1; i <= n; i++) {
            sum += i;
        }
        return sum;
    }
}

record Timed(Calculator inner, LongSupplier clockMs) implements Calculator {
    public long compute(int n) {
        long start = clockMs.getAsLong();
        try {
            return inner.compute(n);
        } finally {                                               // lỗi cũng vẫn đo được
            System.out.println("compute(" + n + ") took " + (clockMs.getAsLong() - start) + " ms");
        }
    }
}

class LimitedCalls implements Calculator {
    private final Calculator inner;
    private int left;

    LimitedCalls(Calculator inner, int max) {
        this.inner = inner;
        this.left = max;
    }

    public long compute(int n) {
        if (left == 0) {
            throw new IllegalStateException("no calls left");
        }
        left--;
        return inner.compute(n);
    }
}

public class Main {
    public static void main(String[] args) {
        long[] now = {0};
        LongSupplier fakeClock = () -> now[0] += 5;               // chạy thật: System::currentTimeMillis
        Calculator calc = new LimitedCalls(new Timed(new SumCalculator(), fakeClock), 2);
        System.out.println(calc.compute(10));
        System.out.println(calc.compute(100));
        try {
            calc.compute(1_000);
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
compute(10) took 5 ms
55
compute(100) took 5 ms
5050
no calls left
```

Giới hạn đặt ngoài cùng nên lần gọi thứ ba bị chặn trước khi tới phần đo giờ. Đồng hồ giả mỗi lần hỏi thì nhích 5 ms, nên kết quả luôn giống nhau.

</details>

### 13.3. Khó: `Reader` tự che số thẻ

Viết `MaskingReader extends FilterReader` để mọi chữ số đọc ra đều thành `#`, rồi bọc nó bằng `BufferedReader`. `FilterReader` là lớp vỏ cha có sẵn của Java, đã chuyển tiếp mọi thứ.

<details>
<summary><b>Gợi ý</b></summary>

Ghi đè **cả hai**: `int read()` và `int read(char[] buf, int off, int len)`. `BufferedReader` gọi bản thứ hai.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.BufferedReader;
import java.io.FilterReader;
import java.io.IOException;
import java.io.Reader;
import java.io.StringReader;

class MaskingReader extends FilterReader {
    MaskingReader(Reader inner) {
        super(inner);
    }

    @Override
    public int read() throws IOException {
        int c = super.read();
        return Character.isDigit(c) ? '#' : c;
    }

    @Override
    public int read(char[] buf, int off, int len) throws IOException {
        int count = super.read(buf, off, len);                     // có thể là -1 khi hết
        for (int i = off; i < off + count; i++) {
            if (Character.isDigit(buf[i])) {
                buf[i] = '#';
            }
        }
        return count;
    }
}

public class Main {
    public static void main(String[] args) throws IOException {
        Reader source = new StringReader("Card 4111 1111\nTable 5\n");
        try (BufferedReader in = new BufferedReader(new MaskingReader(source))) {
            String line;
            while ((line = in.readLine()) != null) {
                System.out.println(line);
            }
        }
    }
}
```

**Kết quả:**

```text
Card #### ####
Table #
```

Chỉ ghi đè `read()` là bẫy quen thuộc: `BufferedReader` đọc cả khối nên đi lối kia, và số thẻ lộ nguyên. Khi viết lớp vỏ cho một lớp có nhiều lối vào, phải canh **mọi** lối.

</details>

---

## 14. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Decorator là gì?</summary>

Là pattern thêm tính năng cho một đối tượng bằng cách bọc nó trong lớp khác có cùng interface, không sửa lớp gốc.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao dùng kế thừa để thêm tính năng lại gây bùng nổ lớp?</summary>

Mỗi tổ hợp tính năng cần một lớp riêng, nên thêm một tính năng là số lớp tăng gấp đôi.

</details>

<details>
<summary><b>Câu 3:</b> Có 5 món thêm, kế thừa cần bao nhiêu lớp, Decorator cần bao nhiêu?</summary>

Kế thừa cần 32 lớp cho mọi tổ hợp. Decorator cần 1 lớp gốc và 5 lớp vỏ.

</details>

<details>
<summary><b>Câu 4:</b> Lớp vỏ phải thỏa hai điều gì?</summary>

Cài đặt cùng interface với đối tượng gốc, và chứa một đối tượng kiểu đó bên trong.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao lớp vỏ phải cùng interface?</summary>

Để nơi dùng không phân biệt được, và để lớp vỏ khác bọc tiếp lên nó được.

</details>

<details>
<summary><b>Câu 6:</b> Các vai trong Decorator là gì?</summary>

Component là interface chung, Concrete Component là đối tượng gốc, Decorator là lớp vỏ cha, Concrete Decorator là từng lớp vỏ cụ thể.

</details>

### Cách hoạt động

<details>
<summary><b>Câu 7:</b> Lời gọi đi qua các lớp vỏ theo thứ tự nào?</summary>

Đi từ lớp ngoài cùng vào trong tới đối tượng gốc, rồi kết quả đi ngược từ trong ra ngoài.

</details>

<details>
<summary><b>Câu 8:</b> <code>new Beef(new Egg(new Pho())).price()</code> tính thế nào?</summary>

Phở trả về 40, lớp trứng cộng 7 thành 47, lớp thịt cộng 20 thành 67.

</details>

<details>
<summary><b>Câu 9:</b> Một lớp vỏ có thể làm những gì với lời gọi?</summary>

Làm thêm việc trước, làm thêm việc sau, sửa đầu vào hoặc kết quả, hoặc chặn không cho đi tiếp.

</details>

<details>
<summary><b>Câu 10:</b> Bọc cùng một lớp vỏ hai lần có được không?</summary>

Được. Mỗi lần bọc là một đối tượng riêng, ví dụ thêm hai phần trứng.

</details>

<details>
<summary><b>Câu 11:</b> Lớp vỏ có biết bên trong nó là đối tượng gốc hay lớp vỏ khác không?</summary>

Không, nó chỉ biết đó là một Component. Nhờ vậy ghép kiểu nào cũng được.

</details>

<details>
<summary><b>Câu 12:</b> Lớp vỏ cha <code>abstract</code> để làm gì?</summary>

Chuyển tiếp sẵn mọi phương thức vào trong, để từng lớp vỏ chỉ ghi đè cái nó quan tâm.

</details>

### Thứ tự

<details>
<summary><b>Câu 13:</b> Vì sao thứ tự bọc quan trọng?</summary>

Mỗi lớp làm việc trên kết quả của lớp bên trong, nên đổi thứ tự có thể đổi kết quả, ví dụ giảm giá trước hay sau khi cộng phí giao.

</details>

<details>
<summary><b>Câu 14:</b> Đặt lớp log ngoài lớp cache thì thấy gì?</summary>

Thấy mọi lời gọi, kể cả lần trúng cache. Đặt bên trong thì chỉ thấy những lần gọi thật.

</details>

<details>
<summary><b>Câu 15:</b> Làm sao tránh việc mỗi nơi bọc một thứ tự?</summary>

Gom việc lắp ráp vào một chỗ, ví dụ một factory hoặc một phương thức `@Bean`.

</details>

### Có sẵn

<details>
<summary><b>Câu 16:</b> Decorator xuất hiện ở đâu trong <code>java.io</code>?</summary>

`BufferedInputStream`, `GZIPOutputStream`, `BufferedReader` đều bọc một luồng khác và vẫn là luồng cùng loại.

</details>

<details>
<summary><b>Câu 17:</b> <code>InputStreamReader</code> là Decorator hay Adapter?</summary>

Adapter, vì nó đổi từ `InputStream` sang `Reader`, hai kiểu khác nhau.

</details>

<details>
<summary><b>Câu 18:</b> <code>Collections.synchronizedList</code> làm gì?</summary>

Bọc một `List` và thêm khóa quanh mỗi lời gọi, kết quả vẫn là một `List`.

</details>

<details>
<summary><b>Câu 19:</b> Trong Spring, lớp nào giúp bọc request?</summary>

`HttpServletRequestWrapper`, hay dùng trong filter để đổi vài thứ trước khi đưa vào trong.

</details>

### So sánh

<details>
<summary><b>Câu 20:</b> Decorator khác kế thừa ở điểm nào?</summary>

Kế thừa cố định lúc viết code. Decorator chọn và ghép được lúc chạy.

</details>

<details>
<summary><b>Câu 21:</b> Decorator khác Proxy ở điểm nào?</summary>

Sơ đồ giống nhau, khác mục đích. Decorator thêm tính năng, Proxy kiểm soát việc gọi tới đối tượng thật.

</details>

<details>
<summary><b>Câu 22:</b> Decorator khác Adapter ở điểm nào?</summary>

Decorator giữ nguyên interface, Adapter đổi interface.

</details>

<details>
<summary><b>Câu 23:</b> Decorator khác Strategy ở điểm nào?</summary>

Decorator thay lớp vỏ bên ngoài, bọc được nhiều lớp. Strategy thay cách làm bên trong, thường chỉ có một cái tại một lúc.

</details>

### Đánh giá

<details>
<summary><b>Câu 24:</b> Khi nào nên dùng Decorator?</summary>

Khi có nhiều tính năng nhỏ cần ghép tự do, hoặc khi không sửa được lớp gốc.

</details>

<details>
<summary><b>Câu 25:</b> Khi nào không nên?</summary>

Khi chỉ có một hai tính năng cố định, hoặc interface quá to khiến lớp vỏ phải chuyển tiếp rất nhiều phương thức.

</details>

<details>
<summary><b>Câu 26:</b> Nhược điểm của Decorator là gì?</summary>

Nhiều lớp nhỏ, khó gỡ lỗi khi bọc nhiều lớp, và không còn nhận ra kiểu của đối tượng gốc.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao <code>new Egg(new Pho()) instanceof Pho</code> là <code>false</code>?</summary>

Vì đối tượng ngoài cùng là `Egg`, còn `Pho` nằm trong một thuộc tính của nó.

</details>

<details>
<summary><b>Câu 28:</b> Hai lỗi nguy hiểm nhất khi viết lớp vỏ là gì?</summary>

Quên gọi vào bên trong làm mất việc chính, hoặc gọi hai lần làm việc bị thực hiện hai lần.

</details>

<details>
<summary><b>Câu 29:</b> Decorator thể hiện nguyên tắc SOLID nào?</summary>

Mở để mở rộng, đóng để sửa đổi: thêm tính năng bằng lớp mới. Ngoài ra mỗi lớp chỉ lo một việc.

</details>

<details>
<summary><b>Câu 30:</b> Interface chỉ có một phương thức thì viết Decorator gọn thế nào?</summary>

Viết một phương thức nhận đối tượng gốc và trả về một lambda gọi nó rồi làm thêm việc.

</details>

---

| [« Bài 1: Adapter](./01-adapter.md) | [Về đầu trang](#bài-2-decorator-bọc-thêm-một-lớp-để-thêm-tính-năng) | [Bài 3: Facade »](./03-facade.md) |
| :--- | :---: | ---: |
