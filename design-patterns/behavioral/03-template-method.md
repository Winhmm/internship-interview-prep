# Bài 3: Template Method, quy trình chung, chừa vài chỗ trống

> **Design Patterns · Nhóm hành vi (Behavioral) · Bài 3/3**
>
> Ba lớp đọc file CSV, Excel, JSON. Mở ra xem thì giống nhau tới chín phần mười: mở file, đọc, kiểm tra, lưu, đóng, ghi log. Chỉ khác đúng một đoạn ở giữa. **Template Method** viết quy trình đó **một lần** ở lớp cha, và chừa chỗ trống cho lớp con điền phần khác nhau. Mỗi khi bạn viết `extends OncePerRequestFilter` trong Spring là bạn đang điền vào một chỗ trống như thế.

**Sau bài này bạn sẽ nắm được:**

- [x] Nhận ra những lớp "gần giống nhau" nên gom lại
- [x] Viết được Template Method: khung `final`, bước `abstract`, hook tùy chọn
- [x] Hiểu câu "đừng gọi chúng tôi, chúng tôi sẽ gọi bạn"
- [x] Viết bản dùng lambda, không cần kế thừa
- [x] Phân biệt Template Method với Strategy và Factory Method

**Bản đồ bài học:**

```mermaid
mindmap
  root((Template Method))
    Vấn đề
      Các lớp gần giống nhau
      Sửa một chỗ quên hai chỗ
    Khung
      Phương thức final
      Bước abstract
      Hook tùy chọn
    Nguyên tắc
      Cha gọi con
    Cách khác
      Truyền lambda vào
    Có sẵn
      AbstractList
      OncePerRequestFilter
      JdbcTemplate
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nghĩ tới **tờ đơn có sẵn**: "Tôi tên là ____, sinh ngày ____, xin nghỉ vì ____". Phần chữ in là khung, chỗ gạch là phần của bạn.
> 2. Khi dạy, chiếu hai lớp gần giống nhau cạnh nhau, cho học viên tô màu phần **khác**. Phần không tô chính là template.
> 3. Đây là bài cuối của phần này. Học xong hãy quay lại bảng ở [bài mở đầu](../01-overview.md) và thử tự kể câu chuyện của cả mười pattern.

> [!NOTE]
> **Kiến thức cần có trước:** [Abstract class](../../java-core/oop/07-abstract-class.md), [Ghi đè](../../java-core/oop/04-method-overriding.md). Nên đọc [Strategy](./01-strategy.md) trước để so sánh.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ có phần kết quả đều đã được biên dịch và chạy thật bằng JDK 21, ví dụ có Spring thì chạy với Spring Framework 7 (muốn tự chạy thì dán vào một project Spring Boot).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bài toán: ba lớp gần y như nhau](#1-bài-toán-ba-lớp-gần-y-như-nhau)
2. [Viết Template Method](#2-viết-template-method)
3. [Cấu trúc](#3-cấu-trúc)
4. [Hook: chỗ trống không bắt buộc](#4-hook-chỗ-trống-không-bắt-buộc)
5. [Bản không cần kế thừa: đưa lambda vào](#5-bản-không-cần-kế-thừa-đưa-lambda-vào)
6. [Template Method có sẵn quanh bạn](#6-template-method-có-sẵn-quanh-bạn)
7. [Khi nào dùng, khi nào không?](#7-khi-nào-dùng-khi-nào-không)
8. [Phân biệt với pattern giống nó](#8-phân-biệt-với-pattern-giống-nó)
9. [Ví dụ tổng hợp: báo cáo cuối ngày](#9-ví-dụ-tổng-hợp-báo-cáo-cuối-ngày)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn vào bệnh viện khám răng. Quy trình là: lấy số, đo huyết áp, **khám**, trả tiền, nhận thuốc.

Tuần sau đưa em đi khám mắt. Vẫn: lấy số, đo huyết áp, **khám**, trả tiền, nhận thuốc.

Khoa nào cũng theo đúng năm bước đó. Bệnh viện in quy trình **một lần**, treo ở sảnh. Chỉ bước số 3 là mỗi khoa tự lo: nha sĩ soi răng, bác sĩ mắt cho đọc bảng chữ.

![Quy trình năm bước của bệnh viện, bốn bước chung cho mọi khoa, riêng bước khám mỗi khoa làm một kiểu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/template-story.png)

Ba điều đáng để ý:

- **Bệnh viện** giữ thứ tự. Khoa răng không được tự ý thu tiền trước khi đo huyết áp.
- Bác sĩ **không tự đi tìm** bệnh nhân. Tới lượt thì quy trình đưa bệnh nhân vào.
- Bệnh viện đổi luật ("phải đeo khẩu trang") thì sửa **một** tờ quy trình, khoa nào cũng áp dụng.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Template method** | Phương thức ở lớp cha, viết sẵn thứ tự các bước | Tờ quy trình ở sảnh |
| **Bước bắt buộc (abstract)** | Bước lớp con phải tự viết | Bước "khám" |
| **Hook (móc)** | Bước có sẵn bản mặc định, con muốn thì thay | "Có cần thay áo không?", mặc định là không |
| **Bước chung** | Bước cha viết luôn, giống nhau cho mọi con | Lấy số, trả tiền |
| **Hollywood Principle** | "Đừng gọi chúng tôi, chúng tôi sẽ gọi bạn" | Đi thử vai xong thì về chờ điện thoại |
| **Callback** | Đoạn code đưa vào để người khác gọi lúc cần | Dặn trước: "tới bước đó thì làm thế này" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Gom được các lớp giống nhau thành một khung |
| **Lần hai** | 4, 5, 6 | Biết dùng hook, viết được bản lambda, dùng trong Spring |
| **Khi ôn phỏng vấn** | 7, 8 | Biết khi nào không dùng, phân biệt với Strategy |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bài toán: ba lớp gần y như nhau

```java
import java.util.ArrayList;
import java.util.List;

class CsvImporter {
    void run(String content) {
        System.out.println("start");
        List<String> names = new ArrayList<>();
        for (String line : content.split("\n")) {
            names.add(line.split(",")[0]);                  // chỉ khác đoạn này
        }
        names.removeIf(String::isBlank);
        System.out.println("saved " + names);
        System.out.println("done");
    }
}

class KeyValueImporter {
    void run(String content) {
        System.out.println("start");
        List<String> names = new ArrayList<>();
        for (String pair : content.split(";")) {
            names.add(pair.split("=")[1]);                  // chỉ khác đoạn này
        }
        System.out.println("saved " + names);               // ủa, thiếu dòng removeIf
        System.out.println("done");
    }
}

public class Main {
    public static void main(String[] args) {
        new CsvImporter().run("An,20\n ,0\nBinh,21");
        new KeyValueImporter().run("name=Chi;name= ;name=Dung");
    }
}
```

**Kết quả:**

```text
start
saved [An, Binh]
done
start
saved [Chi,  , Dung]
done
```

Có người đã sửa `CsvImporter` để bỏ tên trống, và **quên** lớp thứ hai. Tên trống lọt vào database.

| Dấu hiệu | Ý nghĩa |
| :--- | :--- |
| Lớp mới được tạo bằng cách chép lớp cũ rồi sửa vài dòng | Có một quy trình chung đang trốn trong đó |
| Sửa một lớp là phải nhớ sửa các lớp anh em | Quy trình đang bị chép |
| Các lớp cùng **thứ tự** bước, khác **nội dung** một vài bước | Đúng bài của Template Method |

---

## 2. Viết Template Method

### 2.1. Ba bước

1. Đưa quy trình lên lớp cha, thành một phương thức `final`.
2. Đoạn khác nhau thì thay bằng một phương thức `abstract`.
3. Mỗi lớp con chỉ viết phương thức đó.

```java
import java.util.ArrayList;
import java.util.List;

abstract class Importer {

    final void run(String content) {                         // TEMPLATE METHOD: thứ tự nằm ở đây
        System.out.println("start " + getClass().getSimpleName());
        List<String> names = new ArrayList<>(parse(content));     // bước riêng, chưa biết ai làm
        names.removeIf(String::isBlank);                     // sửa một chỗ, mọi con đều được
        save(names);
        System.out.println("done");
    }

    protected abstract List<String> parse(String content);   // chỗ trống bắt buộc điền

    private void save(List<String> names) {                  // bước chung, con không cần biết
        System.out.println("  saved " + names);
    }
}

class CsvImporter extends Importer {
    @Override
    protected List<String> parse(String content) {
        return content.lines().map(line -> line.split(",")[0]).toList();
    }
}

class KeyValueImporter extends Importer {
    @Override
    protected List<String> parse(String content) {
        List<String> names = new ArrayList<>();
        for (String pair : content.split(";")) {
            names.add(pair.split("=")[1]);
        }
        return names;
    }
}

public class Main {
    public static void main(String[] args) {
        new CsvImporter().run("An,20\n ,0\nBinh,21");
        new KeyValueImporter().run("name=Chi;name= ;name=Dung");
    }
}
```

**Kết quả:**

```text
start CsvImporter
  saved [An, Binh]
done
start KeyValueImporter
  saved [Chi, Dung]
done
```

Mỗi lớp con giờ chỉ còn đúng phần **của riêng nó**. Thêm loại file mới: vài dòng. Quên viết `parse`: không biên dịch được. Thêm bước kiểm tra: sửa một nơi.

### 2.2. Vì sao từng chữ lại như vậy?

| Chữ | Lý do |
| :--- | :--- |
| `final` ở `run` | Con không được đổi thứ tự hay bỏ bước. Đây là phần bệnh viện giữ |
| `abstract` ở `parse` | Con **bắt buộc** phải viết |
| `protected` ở `parse` | Để con ghi đè được, mà bên ngoài không gọi lẻ bước này |
| `private` ở `save` | Bước chung, con không cần biết và không sửa được |

### 2.3. Ai gọi ai?

```mermaid
sequenceDiagram
    participant M as main
    participant I as Importer (cha)
    participant C as CsvImporter (con)
    M->>I: run(content)
    Note over I: in "start"
    I->>C: parse(content)
    C-->>I: [An, " ", Binh]
    Note over I: bỏ tên trống
    Note over I: save
    Note over I: in "done"
```

Bình thường, lớp con gọi lớp cha (`super.xxx()`). Ở đây **ngược lại**: cha gọi con. Con không tự chạy, nó ngồi chờ tới lượt. Người ta gọi vui là **nguyên tắc Hollywood**: *đừng gọi chúng tôi, chúng tôi sẽ gọi bạn*. Mọi framework đều sống bằng nguyên tắc này: bạn viết phương thức, framework quyết định lúc nào gọi nó.

---

## 3. Cấu trúc

```mermaid
classDiagram
    class Importer {
        <<abstract>>
        +run(String content) void
        #parse(String content)* List
        -save(List names) void
    }
    class CsvImporter {
        #parse(String content) List
    }
    class KeyValueImporter {
        #parse(String content) List
    }
    Importer <|-- CsvImporter
    Importer <|-- KeyValueImporter
```

Chỉ có một loại mũi tên: kế thừa. Đây là pattern hiếm hoi **dựa hẳn vào kế thừa**, trong khi phần lớn pattern khác tìm cách tránh nó.

![Lớp cha giữ khung năm bước, hai lớp con chỉ cắm mảnh ghép của mình vào đúng một ô trống](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/template-slots.png)

---

## 4. Hook: chỗ trống không bắt buộc

Có những bước mà **phần lớn** lớp con không cần, chỉ một vài lớp muốn. Bắt tất cả viết thì phiền. Vậy viết sẵn bản mặc định, ai cần thì ghi đè:

```java
abstract class Beverage {
    final void prepare() {
        System.out.println(getClass().getSimpleName() + ":");
        System.out.println("  boil water");
        brew();
        System.out.println("  pour into cup");
        if (wantsSugar()) {                                 // hook kiểu câu hỏi
            System.out.println("  add sugar");
        }
        afterServing();                                     // hook kiểu việc làm thêm
    }

    protected abstract void brew();                         // bắt buộc

    protected boolean wantsSugar() {                        // mặc định là có
        return true;
    }

    protected void afterServing() {                         // mặc định không làm gì
    }
}

class Tea extends Beverage {
    protected void brew() {
        System.out.println("  steep the tea");
    }
}

class BlackCoffee extends Beverage {
    protected void brew() {
        System.out.println("  drip the coffee");
    }

    @Override
    protected boolean wantsSugar() {
        return false;
    }

    @Override
    protected void afterServing() {
        System.out.println("  clean the filter");
    }
}

public class Main {
    public static void main(String[] args) {
        new Tea().prepare();
        new BlackCoffee().prepare();
    }
}
```

**Kết quả:**

```text
Tea:
  boil water
  steep the tea
  pour into cup
  add sugar
BlackCoffee:
  boil water
  drip the coffee
  pour into cup
  clean the filter
```

| Loại bước | Ở lớp cha | Lớp con |
| :--- | :--- | :--- |
| Bước chung | `private` hoặc `final`, có thân | Không đụng tới |
| Bước bắt buộc | `abstract` | **Phải** viết |
| Hook | Có thân mặc định, thường rỗng | Muốn thì ghi đè |

> **Giữ số bước bắt buộc ít thôi.** Lớp cha đòi viết 8 phương thức `abstract` thì viết lớp con khổ không kém gì viết từ đầu.

---

## 5. Bản không cần kế thừa: đưa lambda vào

Kế thừa có hai điểm phiền: tốn suất `extends` duy nhất, và phải viết cả một lớp dù bước khác nhau chỉ có một dòng. Từ khi có lambda, có thể giữ khung, còn chỗ trống thì **nhận vào làm tham số**:

```java
import java.util.List;
import java.util.function.Function;

class Importer {
    void run(String name, String content, Function<String, List<String>> parse) {   // chỗ trống là tham số
        System.out.println("start " + name);
        List<String> names = parse.apply(content).stream().filter(s -> !s.isBlank()).toList();
        System.out.println("  saved " + names);
        System.out.println("done");
    }
}

public class Main {
    public static void main(String[] args) {
        Importer importer = new Importer();
        importer.run("csv", "An,20\nBinh,21", text -> text.lines().map(l -> l.split(",")[0]).toList());
        importer.run("list", "Chi Dung", text -> List.of(text.split(" ")));
    }
}
```

**Kết quả:**

```text
start csv
  saved [An, Binh]
done
start list
  saved [Chi, Dung]
done
```

Ví dụ thật và rất hay dùng: khung "mở, làm, luôn luôn đóng". Người dùng chỉ đưa vào phần **làm**, không thể quên đóng:

```java
import java.util.function.Function;

class Connection {
    String query(String sql) {
        if (sql.contains("ghost")) {
            throw new IllegalStateException("table not found");
        }
        return "3 rows";
    }

    void close() {
        System.out.println("  connection closed");
    }
}

class Database {
    <T> T withConnection(Function<Connection, T> work) {        // khung
        Connection connection = new Connection();
        System.out.println("  connection opened");
        try {
            return work.apply(connection);                      // chỗ trống
        } finally {
            connection.close();                                 // không ai quên được nữa
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Database db = new Database();
        String result = db.withConnection(c -> c.query("SELECT * FROM dish"));
        System.out.println(result);
        try {
            db.withConnection(c -> c.query("SELECT * FROM ghost"));
        } catch (IllegalStateException e) {
            System.out.println("error: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
  connection opened
  connection closed
3 rows
  connection opened
  connection closed
error: table not found
```

`JdbcTemplate`, `TransactionTemplate`, `RestTemplate` của Spring làm đúng cách này. Chữ **Template** trong tên chính là từ pattern này mà ra, dù chúng dùng callback thay cho kế thừa.

| | Kế thừa | Lambda |
| :--- | :--- | :--- |
| Số chỗ trống | Nhiều, có tên rõ ràng | Hợp với **một, hai** chỗ |
| Các bước cần dùng chung dữ liệu | Dễ, dùng thuộc tính | Khó hơn |
| Dùng ở một chỗ rồi thôi | Nặng nề | Gọn |
| Tốn suất `extends` | Có | Không |

---

## 6. Template Method có sẵn quanh bạn

### 6.1. `AbstractList`: viết hai phương thức, được cả một danh sách

Lớp cha đã viết sẵn hàng chục phương thức, tất cả dựa trên hai chỗ trống `get` và `size`:

```java
import java.util.AbstractList;
import java.util.List;

class SquareNumbers extends AbstractList<Integer> {              // không lưu phần tử nào cả
    private final int count;

    SquareNumbers(int count) {
        this.count = count;
    }

    @Override
    public Integer get(int index) {
        return (index + 1) * (index + 1);
    }

    @Override
    public int size() {
        return count;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Integer> squares = new SquareNumbers(6);
        System.out.println(squares);                             // toString có sẵn
        System.out.println(squares.contains(25));                // contains có sẵn
        System.out.println(squares.indexOf(16));                 // indexOf có sẵn
        System.out.println(squares.subList(1, 4));               // subList có sẵn
    }
}
```

**Kết quả:**

```text
[1, 4, 9, 16, 25, 36]
true
3
[4, 9, 16]
```

### 6.2. Trong web và Spring

| Lớp cha | Khung làm gì | Chỗ trống của bạn |
| :--- | :--- | :--- |
| `HttpServlet` | Đọc loại request, gọi đúng phương thức | `doGet`, `doPost` |
| `OncePerRequestFilter` | Bảo đảm mỗi request chỉ lọc một lần | `doFilterInternal` (bắt buộc), `shouldNotFilter` (hook) |
| `JdbcTemplate` | Mở, chạy, duyệt, đóng, đổi exception | Lambda đọc một dòng (`RowMapper`) |
| `InputStream` | `read(byte[])`, `readAllBytes`, `skip` | `read()` |

`OncePerRequestFilter` là cái bạn gặp sớm nhất, khi viết bộ lọc JWT ([bài bảo mật](../../spring-boot/basics/10-security-and-jwt.md)).

---

## 7. Khi nào dùng, khi nào không?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Nên dùng | Không nên |
| :--- | :--- |
| Nhiều lớp cùng thứ tự bước, khác vài bước | Mỗi lớp một thứ tự khác nhau |
| Muốn **ép** thứ tự, không cho đổi | Cần đổi cách làm lúc đang chạy: dùng Strategy |
| Viết framework, chừa chỗ cho người khác điền | Chỉ một chỗ trống ngắn: truyền lambda gọn hơn |
| | Lớp con đã phải kế thừa lớp khác |

**Được gì:** quy trình viết một lần; lớp con rất ngắn; quên bước bắt buộc thì không biên dịch được.

**Mất gì:**

- Con dính chặt vào cha. Sửa cha là ảnh hưởng mọi con.
- Khó đọc: muốn hiểu một lớp con phải mở cả lớp cha.
- Không đổi được lúc chạy.

### 7.1. Cạm bẫy: gọi chỗ trống trong constructor

```java
abstract class Screen {
    Screen() {
        System.out.println("title = " + title());           // nguy hiểm
    }

    protected abstract String title();
}

class HomeScreen extends Screen {
    private final String name;

    HomeScreen(String name) {
        this.name = name;
    }

    protected String title() {
        return name;
    }
}

public class Main {
    public static void main(String[] args) {
        new HomeScreen("Home");
    }
}
```

**Kết quả:**

```text
title = null
```

Ra `null`, dù `name` là `final` và đã được truyền vào. Constructor của cha chạy **trước**, lúc đó dòng `this.name = name` chưa chạy. Khung phải nằm trong một phương thức riêng (`run`, `prepare`), gọi **sau khi** đối tượng đã tạo xong.

---

## 8. Phân biệt với pattern giống nó

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Với Strategy

| | Template Method | Strategy |
| :--- | :--- | :--- |
| Dùng gì? | **Kế thừa** | **Chứa** |
| Thay phần nào? | Vài bước trong khung cố định | Cả cách làm |
| Đổi lúc chạy | Không | Được |
| Ai giữ quy trình? | Lớp cha | Mỗi strategy tự lo |
| Câu hỏi | "Bước số 3 làm thế nào?" | "Việc này làm theo cách nào?" |

Bản lambda ở mục 5 nằm **giữa** hai cái: khung cố định như Template Method, chỗ trống thì đưa vào như Strategy. Vì vậy nhiều người nói đó là "Template Method viết bằng Strategy". Cả hai cách gọi đều hiểu được.

### 8.2. Với Factory Method

[Factory Method](../creational/02-factory-method.md) thường **nằm trong** một Template Method: khung có một bước là "tạo đối tượng", và bước đó để con quyết định. Nói cách khác, factory method là một chỗ trống mà việc của nó là **tạo ra** thứ gì đó.

---

## 9. Ví dụ tổng hợp: báo cáo cuối ngày

Cửa hàng xuất nhiều loại báo cáo. Loại nào cũng: đo giờ, lấy dữ liệu, bỏ qua nếu trống, định dạng, gửi đi, và **lỗi thì phải báo** chứ không được im. Lớp con chỉ lo dữ liệu và cách trình bày:

```java
import java.util.List;

abstract class DailyReport<T> {
    final boolean generate() {                                    // khung, không ai đổi được
        System.out.println("== " + title() + " ==");
        try {
            List<T> rows = loadRows();
            if (rows.isEmpty() && !sendWhenEmpty()) {
                System.out.println("(nothing today, skipped)");
                return false;
            }
            StringBuilder body = new StringBuilder();
            for (T row : rows) {
                body.append("  ").append(format(row)).append("\n");
            }
            System.out.print(body);
            String footer = footer(rows);
            if (!footer.isEmpty()) {
                System.out.println("  " + footer);
            }
            return true;
        } catch (RuntimeException e) {
            System.out.println("  FAILED, tell the admin: " + e.getMessage());
            return false;
        }
    }

    protected abstract String title();                            // ba chỗ bắt buộc

    protected abstract List<T> loadRows();

    protected abstract String format(T row);

    protected boolean sendWhenEmpty() {                           // hai hook
        return false;
    }

    protected String footer(List<T> rows) {
        return "";
    }
}

record Sale(String item, int amount) {
}

class SalesReport extends DailyReport<Sale> {
    protected String title() {
        return "Sales";
    }

    protected List<Sale> loadRows() {
        return List.of(new Sale("tea", 120), new Sale("cake", 80));
    }

    protected String format(Sale sale) {
        return sale.item() + ": " + sale.amount();
    }

    @Override
    protected String footer(List<Sale> rows) {
        return "total " + rows.stream().mapToInt(Sale::amount).sum();
    }
}

class ComplaintReport extends DailyReport<String> {
    protected String title() {
        return "Complaints";
    }

    protected List<String> loadRows() {
        return List.of();
    }

    protected String format(String row) {
        return "! " + row;
    }

    @Override
    protected boolean sendWhenEmpty() {
        return true;                                              // không có khiếu nại cũng là tin đáng báo
    }

    @Override
    protected String footer(List<String> rows) {
        return rows.size() + " complaints";
    }
}

class StockReport extends DailyReport<String> {
    protected String title() {
        return "Low stock";
    }

    protected List<String> loadRows() {
        throw new IllegalStateException("warehouse is offline");
    }

    protected String format(String row) {
        return row;
    }
}

public class Main {
    public static void main(String[] args) {
        int sent = 0;
        for (DailyReport<?> report : List.of(new SalesReport(), new ComplaintReport(), new StockReport())) {
            if (report.generate()) {
                sent++;
            }
        }
        System.out.println(sent + " reports sent");
    }
}
```

**Kết quả:**

```text
== Sales ==
  tea: 120
  cake: 80
  total 200
== Complaints ==
  0 complaints
== Low stock ==
  FAILED, tell the admin: warehouse is offline
2 reports sent
```

- Xử lý lỗi viết **một lần** ở khung. Người viết báo cáo mới không thể quên.
- `StockReport` hỏng nhưng hai báo cáo kia vẫn gửi được.
- Hook `sendWhenEmpty` là một quyết định có ý nghĩa: với doanh thu thì trống là bỏ qua, với khiếu nại thì "không có gì" lại là tin vui cần báo.

---

## 10. Đoán kết quả

### 10.1. Ai chạy?

```java
abstract class Game {
    final void play() {
        start();
        turn();
        end();
    }

    void start() {
        System.out.print("start ");
    }

    abstract void turn();

    void end() {
        System.out.print("end ");
    }
}

class Chess extends Game {
    void turn() {
        System.out.print("move ");
    }

    void end() {
        super.end();
        System.out.print("shake-hands ");
    }
}

public class Main {
    public static void main(String[] args) {
        Game game = new Chess();
        game.play();
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

In ra `start move end shake-hands`. `end` vừa chạy bản của cha (nhờ `super.end()`) vừa thêm phần của con. Đây là cách thường gặp để **thêm vào** một bước mà không mất phần cũ.

</details>

### 10.2. Con có đổi được khung không?

Trong lớp `CsvImporter extends Importer`, viết thêm `void run(String content) { }`. Có được không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không biên dịch được**, vì `run` là `final` ở lớp cha. Đó chính là mục đích: nếu bỏ `final`, một lớp con có thể vô tình bỏ mất bước dọn tên trống hay bước lưu, và lớp cha không bảo đảm được gì nữa.

</details>

### 10.3. Quên gọi `super`

Lớp cha có hook `protected void close()` dùng để đóng file. Lớp con ghi đè `close()` để in thêm một dòng, quên gọi `super.close()`. Chuyện gì xảy ra?

<details>
<summary><b>Xem đáp án</b></summary>

File **không được đóng**, và không có lỗi nào. Bước quan trọng không nên để làm hook. Cách an toàn: đóng file trong khung (`finally`), rồi gọi thêm một hook **rỗng** `afterClose()` cho con.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên `final` ở phương thức khung | Con đổi được thứ tự, bỏ được bước |
| 2 | Quá nhiều bước `abstract` | Viết lớp con khổ như viết từ đầu. Đổi bớt thành hook |
| 3 | Bước quan trọng làm thành hook | Con ghi đè mà quên `super` là mất. Để trong khung |
| 4 | Gọi bước `abstract` trong constructor | Con chưa khởi tạo xong, đọc ra `null` |
| 5 | Để các bước là `public` | Người ngoài gọi lẻ từng bước, sai thứ tự |
| 6 | Cây kế thừa nhiều tầng: con của con lại chừa chỗ trống | Không ai đọc nổi. Giữ một tầng |
| 7 | Khung có nhiều `if` hỏi "con này là loại nào" | Dấu hiệu các lớp không thật sự cùng quy trình |
| 8 | Dùng kế thừa cho một chỗ trống một dòng | Truyền lambda gọn hơn |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Template Method:** lớp cha viết khung quy trình, lớp con điền vài bước.
> - **Ba loại bước:** bước chung (`private`), bước bắt buộc (`abstract`), hook (có mặc định).
> - Phương thức khung nên là **`final`**, các bước nên là **`protected`**.
> - **Cha gọi con**, không phải con gọi cha: nguyên tắc Hollywood.
> - **Bản lambda** hợp khi chỉ có một, hai chỗ trống. `JdbcTemplate` làm như vậy.
> - **Đừng** gọi bước của con trong constructor của cha.
> - **Khác Strategy:** Template Method kế thừa và thay vài bước, Strategy chứa và thay cả cách làm.

**Trả lời phỏng vấn trong 30 giây:** *"Template Method đặt khung của một quy trình ở lớp cha, trong đó một số bước để abstract cho lớp con viết. Phương thức khung thường là final để giữ đúng thứ tự. Ví dụ em hay gặp là OncePerRequestFilter của Spring: lớp cha lo việc mỗi request chỉ lọc một lần, em chỉ viết doFilterInternal. Nó khác Strategy ở chỗ dùng kế thừa và chỉ thay vài bước, còn Strategy dùng composition và thay được lúc chạy. Khi chỉ có một chỗ khác nhau thì em truyền lambda vào cho gọn."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Thư mời

Viết `Letter` có `final String write(String name)` theo khung: lời chào, nội dung, lời kết. Lời chào mặc định `Dear ...`, lời kết mặc định `Best regards`. Viết thư mời sinh nhật (chỉ điền nội dung) và thư cho bạn thân (đổi cả lời chào).

<details>
<summary><b>Gợi ý</b></summary>

`body()` là `abstract`. `greeting(name)` và `closing()` là hook có bản mặc định.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
abstract class Letter {
    final String write(String name) {
        return greeting(name) + "\n" + body() + "\n" + closing();
    }

    protected String greeting(String name) {
        return "Dear " + name + ",";
    }

    protected abstract String body();

    protected String closing() {
        return "Best regards";
    }
}

class BirthdayInvitation extends Letter {
    protected String body() {
        return "Please come to my birthday party on Saturday.";
    }
}

class FriendLetter extends Letter {
    @Override
    protected String greeting(String name) {
        return "Hey " + name + "!";
    }

    protected String body() {
        return "Pho tonight?";
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new BirthdayInvitation().write("Mr. Minh"));
        System.out.println("---");
        System.out.println(new FriendLetter().write("An"));
    }
}
```

**Kết quả:**

```text
Dear Mr. Minh,
Please come to my birthday party on Saturday.
Best regards
---
Hey An!
Pho tonight?
Best regards
```

</details>

### 13.2. Vừa: Khung thử lại

Viết `abstract class RetryTask<T>` có `final T run(int times)`: gọi `attempt()`, lỗi thì gọi hook `onFailure(int attempt, RuntimeException e)` (mặc định không làm gì) rồi thử lại, hết lượt thì ném lỗi cuối cùng.

<details>
<summary><b>Gợi ý</b></summary>

Vòng `for` với `try catch` bên trong. Giữ lỗi cuối trong một biến để ném ra sau vòng lặp.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
abstract class RetryTask<T> {
    final T run(int times) {
        RuntimeException last = new IllegalArgumentException("times must be at least 1");
        for (int i = 1; i <= times; i++) {
            try {
                return attempt();
            } catch (RuntimeException e) {
                last = e;
                onFailure(i, e);
            }
        }
        throw last;
    }

    protected abstract T attempt();

    protected void onFailure(int attempt, RuntimeException e) {
    }
}

public class Main {
    public static void main(String[] args) {
        RetryTask<String> download = new RetryTask<>() {              // lớp vô danh, tiện khi dùng một lần
            private int calls = 0;

            protected String attempt() {
                calls++;
                if (calls < 3) {
                    throw new IllegalStateException("network error " + calls);
                }
                return "file content";
            }

            @Override
            protected void onFailure(int attempt, RuntimeException e) {
                System.out.println("attempt " + attempt + " failed: " + e.getMessage());
            }
        };
        System.out.println(download.run(5));
    }
}
```

**Kết quả:**

```text
attempt 1 failed: network error 1
attempt 2 failed: network error 2
file content
```

</details>

### 13.3. Khó: Chuyển từ kế thừa sang lambda

Lấy `RetryTask` ở bài trên, viết lại thành phương thức `static <T> T retry(int times, Supplier<T> work, BiConsumer<Integer, RuntimeException> onFailure)`, và một bản nạp chồng không cần `onFailure`. So sánh hai cách: khi nào thích cách nào hơn?

<details>
<summary><b>Gợi ý</b></summary>

Bản nạp chồng gọi bản đầy đủ với `(attempt, e) -> { }`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.function.BiConsumer;
import java.util.function.Supplier;

class Retry {
    static <T> T retry(int times, Supplier<T> work) {
        return retry(times, work, (attempt, e) -> { });
    }

    static <T> T retry(int times, Supplier<T> work, BiConsumer<Integer, RuntimeException> onFailure) {
        RuntimeException last = new IllegalArgumentException("times must be at least 1");
        for (int i = 1; i <= times; i++) {
            try {
                return work.get();
            } catch (RuntimeException e) {
                last = e;
                onFailure.accept(i, e);
            }
        }
        throw last;
    }
}

public class Main {
    public static void main(String[] args) {
        int[] calls = {0};
        String result = Retry.retry(3, () -> {
            if (++calls[0] < 2) {
                throw new IllegalStateException("busy");
            }
            return "ok after " + calls[0];
        }, (attempt, e) -> System.out.println("attempt " + attempt + ": " + e.getMessage()));
        System.out.println(result);

        try {
            Retry.retry(2, () -> {
                throw new IllegalStateException("always broken");
            });
        } catch (IllegalStateException e) {
            System.out.println("gave up: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
attempt 1: busy
ok after 2
gave up: always broken
```

Bản lambda gọn hơn hẳn khi chỉ có một hai chỗ trống và dùng tại chỗ. Bản kế thừa hợp khi có nhiều chỗ trống, các bước cần dùng chung dữ liệu, hoặc khi bạn muốn đặt tên cho từng loại việc.

</details>

---

## 14. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Template Method là gì?</summary>

Là pattern đặt khung của một quy trình ở lớp cha và để lớp con viết một vài bước trong đó.

</details>

<details>
<summary><b>Câu 2:</b> Dấu hiệu nào cho thấy nên dùng Template Method?</summary>

Nhiều lớp có cùng thứ tự các bước, chỉ khác nội dung vài bước, và hay phải sửa đồng loạt.

</details>

<details>
<summary><b>Câu 3:</b> Ví Template Method với thứ gì ngoài đời?</summary>

Quy trình khám bệnh: lấy số, đo huyết áp, khám, trả tiền. Chỉ bước khám là mỗi khoa làm khác.

</details>

<details>
<summary><b>Câu 4:</b> Phương thức khung nên khai báo <code>final</code> để làm gì?</summary>

Để lớp con không đổi được thứ tự và không bỏ được bước nào.

</details>

<details>
<summary><b>Câu 5:</b> Bước để trống cho lớp con khai báo thế nào?</summary>

Là phương thức `abstract`, thường kèm `protected`.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao các bước nên là <code>protected</code> chứ không <code>public</code>?</summary>

Để lớp con ghi đè được mà bên ngoài không gọi lẻ từng bước, sai thứ tự.

</details>

<details>
<summary><b>Câu 7:</b> Quên viết bước bắt buộc thì sao?</summary>

Không biên dịch được, vì lớp con chưa cài đặt hết phương thức `abstract`.

</details>

### Các loại bước

<details>
<summary><b>Câu 8:</b> Hook là gì?</summary>

Là bước có sẵn bản mặc định ở lớp cha, thường rỗng, lớp con cần thì ghi đè.

</details>

<details>
<summary><b>Câu 9:</b> Hook khác bước <code>abstract</code> ở điểm nào?</summary>

Bước `abstract` bắt buộc phải viết, hook thì tùy chọn.

</details>

<details>
<summary><b>Câu 10:</b> Hook trả về <code>boolean</code> thường dùng làm gì?</summary>

Để khung hỏi lớp con có muốn làm một bước nào đó không.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao không nên để việc quan trọng trong hook?</summary>

Lớp con ghi đè mà quên gọi `super` thì việc đó bị mất mà không có lỗi.

</details>

<details>
<summary><b>Câu 12:</b> Có nên có nhiều bước <code>abstract</code> không?</summary>

Không. Càng nhiều thì viết lớp con càng khổ. Bước nào có giá trị mặc định hợp lý thì đổi thành hook.

</details>

### Nguyên tắc

<details>
<summary><b>Câu 13:</b> Nguyên tắc Hollywood nói gì?</summary>

"Đừng gọi chúng tôi, chúng tôi sẽ gọi bạn": lớp cha hoặc framework quyết định lúc nào gọi code của bạn.

</details>

<details>
<summary><b>Câu 14:</b> Trong Template Method, ai gọi ai?</summary>

Lớp cha gọi phương thức của lớp con, nhờ đa hình.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao không gọi bước <code>abstract</code> trong constructor của lớp cha?</summary>

Constructor của cha chạy trước, lúc đó thuộc tính của lớp con chưa được gán nên đọc ra giá trị mặc định.

</details>

<details>
<summary><b>Câu 16:</b> Template Method giúp tránh lặp code thế nào?</summary>

Phần giống nhau viết một lần ở lớp cha, lớp con chỉ còn phần khác nhau.

</details>

### Bản lambda

<details>
<summary><b>Câu 17:</b> Làm sao viết Template Method mà không cần kế thừa?</summary>

Giữ khung trong một phương thức và nhận bước khác nhau làm tham số, thường là một lambda.

</details>

<details>
<summary><b>Câu 18:</b> Khi nào nên dùng bản lambda?</summary>

Khi chỉ có một hai chỗ trống ngắn và dùng ngay tại chỗ.

</details>

<details>
<summary><b>Câu 19:</b> Khi nào bản kế thừa hợp hơn?</summary>

Khi có nhiều chỗ trống, các bước cần dùng chung dữ liệu, hoặc cần đặt tên và dùng lại.

</details>

<details>
<summary><b>Câu 20:</b> Khung "mở, làm, đóng" có lợi ích gì?</summary>

Người dùng chỉ viết phần làm, còn việc đóng nằm trong `finally` của khung nên không ai quên được.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao <code>JdbcTemplate</code> có chữ Template?</summary>

Vì nó giữ khung mở kết nối, chạy lệnh, duyệt kết quả, đóng, và chỉ chừa phần đọc từng dòng cho mình.

</details>

### Có sẵn

<details>
<summary><b>Câu 22:</b> Kế thừa <code>AbstractList</code> tối thiểu phải viết gì?</summary>

`get(int index)` và `size()`. Các phương thức như `contains`, `indexOf`, `subList` đã có sẵn.

</details>

<details>
<summary><b>Câu 23:</b> <code>OncePerRequestFilter</code> có chỗ trống nào?</summary>

`doFilterInternal` bắt buộc, và hook `shouldNotFilter` để bỏ qua một số request.

</details>

<details>
<summary><b>Câu 24:</b> <code>HttpServlet</code> dùng Template Method thế nào?</summary>

Phương thức `service` xem loại request rồi gọi `doGet`, `doPost` mà lớp con ghi đè.

</details>

### So sánh và đánh giá

<details>
<summary><b>Câu 25:</b> Template Method khác Strategy ở điểm nào?</summary>

Template Method dùng kế thừa để thay vài bước, cố định lúc viết code. Strategy dùng cách chứa để thay cả cách làm, đổi được lúc chạy.

</details>

<details>
<summary><b>Câu 26:</b> Template Method liên quan gì tới Factory Method?</summary>

Factory Method thường là một bước trong khung, bước mà việc của nó là tạo ra đối tượng.

</details>

<details>
<summary><b>Câu 27:</b> Nhược điểm của Template Method là gì?</summary>

Lớp con dính chặt vào lớp cha, tốn suất kế thừa, và muốn hiểu lớp con phải đọc cả lớp cha.

</details>

<details>
<summary><b>Câu 28:</b> Khung có nhiều <code>if</code> hỏi loại của lớp con thì nói lên điều gì?</summary>

Các lớp đó không thật sự cùng một quy trình, hoặc phần khác nhau chưa được tách ra thành bước.

</details>

<details>
<summary><b>Câu 29:</b> Lớp con muốn thêm việc vào một bước mà không mất phần cũ thì làm sao?</summary>

Ghi đè bước đó, gọi `super` rồi viết thêm phần của mình.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao framework hay dùng Template Method?</summary>

Framework biết quy trình chung nhưng không biết nghiệp vụ của bạn, nên giữ khung và chừa chỗ cho bạn điền.

</details>

---

| [« Bài 2: Observer](./02-observer.md) | [Về đầu trang](#bài-3-template-method-quy-trình-chung-chừa-vài-chỗ-trống) | [Phần Spring Boot »](../../spring-boot/basics/01-overview.md) |
| :--- | :---: | ---: |
