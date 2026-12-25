# Bài 4: Serialization và JSON

> **Java Core · File I/O · Bài 4/4**
>
> Đối tượng sống trong bộ nhớ, đầy những mũi tên trỏ qua lại. File và mạng thì chỉ hiểu dãy byte. Đổi đối tượng thành dãy byte gọi là **serialization**, đổi ngược lại gọi là **deserialization**. Java có sẵn cơ chế này từ năm 1997, chỉ cần `implements Serializable`. Nghe quá tiện, và chính các tác giả Java sau này gọi đó là *"một sai lầm khủng khiếp"*. Bài này cho bạn biết nó hoạt động ra sao, vì sao nguy hiểm, và ngày nay người ta dùng gì.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu serialization là gì và gặp nó ở đâu
- [x] Dùng `Serializable`, `transient`, `serialVersionUID` và hiểu từng cái
- [x] Giải thích vì sao **không bao giờ** deserialize dữ liệu từ bên ngoài
- [x] So sánh với JSON, chọn đúng định dạng cho từng việc
- [x] Tự viết một bộ ghi JSON nhỏ để hiểu Jackson làm gì

**Bản đồ bài học:**

```mermaid
mindmap
  root((Serialization))
    Là gì
      Đối tượng thành byte
      Lưu file, gửi mạng
    Của Java
      Serializable
      transient
      serialVersionUID
    Vấn đề
      Bỏ qua constructor
      Vỡ khi đổi lớp
      Lỗ hổng bảo mật
    Ngày nay
      JSON
      Jackson
      Protobuf
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tháo tủ gỗ để gửi đi**: tháo rời, đánh số từng tấm, bên kia ráp lại. Tờ hướng dẫn ráp phải **đúng đời tủ**.
> 2. Khi dạy, chạy ví dụ ở [mục 2.3](#23-đổi-lớp-rồi-đọc-file-cũ): lưu bằng lớp cũ, đọc bằng lớp mới, thấy lỗi.
> 3. Chương này chủ yếu để **đọc hiểu code cũ và trả lời phỏng vấn**. Code mới thì dùng JSON.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2: Luồng byte](./02-byte-streams.md), [Lớp và đối tượng](../oop/01-class-and-object.md). Mục 5 cần [Reflection](../annotations-and-reflection/02-reflection.md) nếu muốn hiểu sâu.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Gặp ở đâu?](#1-gặp-ở-đâu)
2. [Serialization của Java](#2-serialization-của-java)
3. [Vì sao không nên dùng nữa?](#3-vì-sao-không-nên-dùng-nữa)
4. [JSON: lựa chọn ngày nay](#4-json-lựa-chọn-ngày-nay)
5. [Jackson làm gì bên trong?](#5-jackson-làm-gì-bên-trong)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Ví dụ tổng hợp: lưu và đọc tiến độ trò chơi](#7-ví-dụ-tổng-hợp-lưu-và-đọc-tiến-độ-trò-chơi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bà Năm có cái **tủ gỗ** muốn gửi cho con gái ở Đà Lạt. Tủ to, xe không chở nguyên được.

Bác thợ **tháo rời**, đánh số từng tấm, xếp vào thùng dẹt. Trên Đà Lạt, một bác thợ khác mở thùng, ráp theo số, ra **đúng cái tủ đó**.

Có ba chuyện đáng nhớ:

- Trong tủ có **cái két nhỏ đựng vàng**. Bà không gửi theo, dán giấy "bỏ trống, tự lắp sau".
- Lần sau bà gửi cái tủ **đời mới**, thêm một ngăn. Bác thợ Đà Lạt vẫn cầm tờ hướng dẫn đời cũ. Ráp không vô.
- Tệ nhất: có người lạ gửi tới một thùng ghi "tủ của mẹ con". Bác thợ cứ ráp theo tờ hướng dẫn **để trong thùng**. Tờ đó viết: *"Bước 1: mở cổng nhà. Bước 2: tắt báo động."* Bác làm theo từng bước.

Đối chiếu sang Java:

- Tháo rời là **serialize**, ráp lại là **deserialize**.
- Két vàng không gửi là trường **`transient`**.
- Đời tủ là **`serialVersionUID`**.
- Thùng của người lạ là **lỗ hổng deserialization**, một trong những lỗ hổng nghiêm trọng nhất lịch sử Java.

![Tháo tủ thành các tấm đánh số, chở đi, ráp lại ở nơi khác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/04-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Serialize** | Đổi đối tượng thành dãy byte hoặc chữ | Tháo tủ, đóng thùng |
| **Deserialize** | Đổi ngược lại thành đối tượng | Mở thùng, ráp lại |
| **`Serializable`** | Interface rỗng, đánh dấu "cho phép tháo" | Tem "được phép tháo rời" |
| **`transient`** | Trường không được đưa vào | Két vàng để lại |
| **`serialVersionUID`** | Số phiên bản của lớp | Đời tủ |
| **JSON** | Định dạng chữ, người đọc được, ngôn ngữ nào cũng hiểu | Bản kê viết bằng tiếng phổ thông |
| **Marker interface** | Interface không có phương thức, chỉ để đánh dấu | Con tem |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 4 | Hiểu serialization, biết nên dùng JSON |
| **Lần hai** | 2.3, 3, 5, 7 | Hiểu vì sao Serializable nguy hiểm, Jackson làm gì |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về `Externalizable`, record, kế thừa |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Gặp ở đâu?

| Tình huống | Thường dùng |
| :--- | :--- |
| REST API trả dữ liệu cho trình duyệt | JSON |
| Lưu đối tượng vào Redis | JSON, hoặc serialization của Java nếu **quên cấu hình** |
| Gửi tin qua Kafka, RabbitMQ | JSON, Avro, Protobuf |
| Lưu session của Tomcat xuống đĩa | Serialization của Java |
| Lỗi "NotSerializableException" khi bật cache Redis trong Spring | Đang dùng serialization của Java mà không biết |

Dòng cuối là lý do phổ biến nhất khiến người mới gặp chủ đề này. Cách sửa đúng là **cấu hình JSON** cho Redis, không phải thêm `implements Serializable` khắp nơi.

---

## 2. Serialization của Java

### 2.1. Ghi và đọc

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;
import java.util.List;

class Address implements Serializable {
    private static final long serialVersionUID = 1L;
    final String city;

    Address(String city) {
        this.city = city;
    }
}

class User implements Serializable {
    private static final long serialVersionUID = 1L;
    final String name;
    final Address address;
    final List<String> roles;
    transient String password;                         // không ghi ra

    User(String name, Address address, List<String> roles, String password) {
        System.out.println("constructor runs");
        this.name = name;
        this.address = address;
        this.roles = roles;
        this.password = password;
    }
}

public class Main {
    static byte[] toBytes(Object o) throws IOException {
        ByteArrayOutputStream bytes = new ByteArrayOutputStream();
        try (ObjectOutputStream out = new ObjectOutputStream(bytes)) {
            out.writeObject(o);                        // ghi cả những gì nó trỏ tới
        }
        return bytes.toByteArray();
    }

    static Object fromBytes(byte[] data) throws IOException, ClassNotFoundException {
        try (ObjectInputStream in = new ObjectInputStream(new ByteArrayInputStream(data))) {
            return in.readObject();
        }
    }

    public static void main(String[] args) throws Exception {
        byte[] data = toBytes(new User("An", new Address("Hue"), List.of("ADMIN"), "secret"));
        User copy = (User) fromBytes(data);
        System.out.println(copy.name + " " + copy.address.city + " " + copy.roles + " " + copy.password);
        System.out.println(data.length > 200 ? "more than 200 bytes for one small user" : "small");
    }
}
```

**Kết quả:**

```text
constructor runs
An Hue [ADMIN] null
more than 200 bytes for one small user
```

Ba điều đáng để ý:

- Dòng `constructor runs` in **đúng một lần**, lúc `new`. Lúc đọc lại, JVM dựng đối tượng mà **không gọi constructor**. Mọi kiểm tra bạn viết trong đó bị bỏ qua.
- Nó ghi cả `Address` và danh sách: đi theo mọi mũi tên. Một mắt xích không `Serializable` là hỏng cả chuỗi.
- `password` thành `null` vì là `transient`.

### 2.2. Quên implements Serializable

```java
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.NotSerializableException;
import java.io.ObjectOutputStream;
import java.io.Serializable;

public class Main {
    static class Engine {                              // quên Serializable
    }

    static class Car implements Serializable {
        final Engine engine = new Engine();
    }

    public static void main(String[] args) throws IOException {
        try (ObjectOutputStream out = new ObjectOutputStream(new ByteArrayOutputStream())) {
            out.writeObject(new Car());
        } catch (NotSerializableException e) {
            System.out.println("NotSerializableException: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
NotSerializableException: Main$Engine
```

Thông báo ghi tên lớp **bị thiếu** (`Engine`), không phải lớp bạn đang ghi (`Car`).

### 2.3. Đổi lớp rồi đọc file cũ

![Ghi bằng lớp đời 1, đọc bằng lớp đời 2: số phiên bản khác nhau thì từ chối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/04-version.png)

Khi ghi, Java ghi kèm **`serialVersionUID`**. Khi đọc, nó so với lớp hiện tại. Khác là ném `InvalidClassException`.

Bạn không khai báo thì Java **tự tính** từ tên trường, tên phương thức, interface... Thêm một phương thức `private` thôi cũng ra số khác, và mọi file đã lưu trở thành rác. Vì vậy luôn tự khai báo `private static final long serialVersionUID = 1L;`, và chỉ tăng khi bạn **cố ý** cắt đứt với dữ liệu cũ.

Số giống nhau thì Java khá dễ tính: trường mới thêm nhận giá trị mặc định (`null`, `0`), trường đã bỏ thì bị lờ đi.

---

## 3. Vì sao không nên dùng nữa?

### 3.1. Lỗ hổng bảo mật

`readObject()` tạo ra **bất kỳ lớp nào** mà dữ liệu yêu cầu, miễn là lớp đó có trên classpath, và chạy những đoạn code gắn với việc đọc của lớp đó. Bạn ép kiểu `(User)` thì **đã muộn**: đối tượng kia đã được tạo, code đã chạy rồi.

Kẻ tấn công ghép nối các lớp có sẵn trong thư viện phổ biến thành một chuỗi mà khi đọc lên sẽ **chạy lệnh trên máy chủ**. Năm 2015, một chuỗi như vậy trong Apache Commons Collections làm hàng loạt máy chủ WebLogic, JBoss, Jenkins bị chiếm quyền.

> [!WARNING]
> **Không bao giờ** gọi `ObjectInputStream.readObject()` trên dữ liệu đến từ bên ngoài: yêu cầu HTTP, cookie, file người dùng tải lên. Bắt buộc phải dùng (hệ thống cũ) thì đặt bộ lọc `ObjectInputFilter` chỉ cho phép một danh sách lớp.

### 3.2. Những phiền toái khác

| Vấn đề | Hậu quả |
| :--- | :--- |
| Bỏ qua constructor | Đối tượng không hợp lệ vẫn được tạo |
| Dính chặt vào tên lớp, tên package | Đổi tên package là không đọc được dữ liệu cũ |
| Chỉ Java đọc được | Trình duyệt, Python bó tay |
| Người không đọc được | Mở file ra toàn ký tự lạ, khó tìm lỗi |
| Phá Singleton | Đọc lên ra đối tượng thứ hai |

---

## 4. JSON: lựa chọn ngày nay

```json
{
  "name": "An",
  "address": { "city": "Hue" },
  "roles": ["ADMIN"]
}
```

![Bảng so sánh serialization của Java, JSON và Protobuf](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/file-io/04-compare.png)

| | Serialization của Java | JSON | Protobuf |
| :--- | :--- | :--- | :--- |
| Người đọc được | Không | **Có** | Không |
| Ngôn ngữ khác đọc được | Không | **Có** | Có |
| Kích thước | To | Vừa | **Nhỏ** |
| Cần mô tả trước (schema) | Không | Không | Có, file `.proto` |
| An toàn với dữ liệu lạ | **Không** | Có, nếu không bật nhận kiểu tự do | Có |
| Dùng khi | Hầu như không | REST API, cấu hình, log | Dịch vụ gọi nhau (gRPC), lưu lượng lớn |

Với Jackson, thư viện có sẵn trong Spring Boot:

```java
ObjectMapper mapper = new ObjectMapper();
String json = mapper.writeValueAsString(user);           // đối tượng thành JSON
User back = mapper.readValue(json, User.class);          // JSON thành đối tượng
```

Trong Spring Boot, bạn còn chẳng phải gọi: `@RestController` và `@RequestBody` tự làm, xem [REST controller](../../spring-boot/basics/04-rest-controller.md). Muốn một trường không ra JSON thì `@JsonIgnore`, tương đương `transient`. Tốt hơn nữa là dùng **DTO riêng** chỉ chứa thứ cần gửi.

---

## 5. Jackson làm gì bên trong?

Viết một bộ ghi JSON tí hon, dùng [reflection](../annotations-and-reflection/02-reflection.md) để hỏi record có những thành phần nào:

```java
import java.lang.reflect.RecordComponent;
import java.util.Collection;
import java.util.List;
import java.util.Map;
import java.util.StringJoiner;

public class Main {
    record Address(String city) {
    }

    record User(String name, int age, boolean active, Address address, List<String> roles) {
    }

    static String toJson(Object o) throws ReflectiveOperationException {
        if (o == null || o instanceof Number || o instanceof Boolean) {
            return String.valueOf(o);
        }
        if (o instanceof Record r) {
            StringJoiner j = new StringJoiner(",", "{", "}");
            for (RecordComponent c : r.getClass().getRecordComponents()) {
                j.add(quote(c.getName()) + ":" + toJson(c.getAccessor().invoke(r)));      // đệ quy
            }
            return j.toString();
        }
        if (o instanceof Collection<?> list) {
            StringJoiner j = new StringJoiner(",", "[", "]");
            for (Object item : list) {
                j.add(toJson(item));
            }
            return j.toString();
        }
        if (o instanceof Map<?, ?> map) {
            StringJoiner j = new StringJoiner(",", "{", "}");
            for (Map.Entry<?, ?> e : map.entrySet()) {
                j.add(quote(e.getKey().toString()) + ":" + toJson(e.getValue()));
            }
            return j.toString();
        }
        return quote(o.toString());
    }

    static String quote(String s) {                                   // ký tự đặc biệt phải được thoát
        return "\"" + s.replace("\\", "\\\\").replace("\"", "\\\"").replace("\n", "\\n") + "\"";
    }

    public static void main(String[] args) throws ReflectiveOperationException {
        User u = new User("An \"Bi\"", 20, true, new Address("Huế"), List.of("ADMIN", "USER"));
        System.out.println(toJson(u));
        System.out.println(toJson(Map.of("ok", false)));
    }
}
```

**Kết quả:**

```text
{"name":"An \"Bi\"","age":20,"active":true,"address":{"city":"Huế"},"roles":["ADMIN","USER"]}
{"ok":false}
```

Bốn mươi dòng mà đã ghi được đối tượng lồng nhau. Jackson hoàn chỉnh hơn ở mọi mặt: đọc ngược lại, ngày giờ, enum, tên tùy chỉnh, xử lý dữ liệu lớn theo dòng, và nhanh. Nhưng ý tưởng chính là vậy: **hỏi lớp có gì, rồi đệ quy**.

Từ đây cũng hiểu vì sao hai entity trỏ vòng vào nhau thì Jackson chạy mãi tới `StackOverflowError`: `Order` ghi `Customer`, `Customer` ghi danh sách `Order`...

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Serializable là marker interface nghĩa là gì?

Nó không có phương thức nào. `ObjectOutputStream` chỉ hỏi `o instanceof Serializable`. Cùng loại với `Cloneable`, `RandomAccess`, xem [Interface mục 10](../oop/08-interface.md#10-marker-interface).

### 6.2. Lớp cha không Serializable thì sao?

Lớp con vẫn ghi được. Lúc đọc, JVM gọi **constructor không tham số của lớp cha** để dựng phần cha, nên dữ liệu của phần cha không được khôi phục. Lớp cha không có constructor đó thì ném `InvalidClassException`.

### 6.3. Trường static có được ghi không?

Không. Nó thuộc về lớp, không thuộc về đối tượng.

### 6.4. Record và enum có gì khác?

Record khi đọc lại thì **có gọi constructor chính**, nên kiểm tra trong compact constructor vẫn chạy. An toàn hơn lớp thường. Enum chỉ ghi **tên**, đọc lên ra đúng đối tượng duy nhất đó, nên enum Singleton không bị phá.

### 6.5. Externalizable là gì?

Bản tự làm hết: bạn tự viết `writeExternal` và `readExternal`. Nhanh hơn, và cần constructor `public` không tham số. Hầu như không còn gặp.

### 6.6. Có nên thêm Serializable cho DTO, entity không?

Mặc định là không cần. JPA chỉ yêu cầu với **khóa chính gồm nhiều cột** (`@Embeddable` làm id). Thêm khắp nơi "cho chắc" chỉ làm người đọc tưởng ở đâu đó có dùng.

---

## 7. Ví dụ tổng hợp: lưu và đọc tiến độ trò chơi

Lưu ra file chữ đơn giản, có phiên bản, đọc được cả file đời cũ, và không tin nội dung file.

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Properties;
import java.io.StringReader;

record SaveGame(String player, int level, List<String> items) {
    SaveGame {
        if (level < 1 || level > 100) {
            throw new IllegalArgumentException("Bad level: " + level);       // file bị sửa tay cũng không qua được
        }
        items = List.copyOf(items);
    }
}

class SaveGameStore {
    private static final int VERSION = 2;

    static void save(Path file, SaveGame g) throws IOException {
        List<String> lines = new ArrayList<>();
        lines.add("version=" + VERSION);
        lines.add("player=" + g.player());
        lines.add("level=" + g.level());
        lines.add("items=" + String.join(",", g.items()));
        Files.write(file, lines);
    }

    static SaveGame load(Path file) throws IOException {
        Properties p = new Properties();
        p.load(new StringReader(Files.readString(file)));
        int version = Integer.parseInt(p.getProperty("version", "1"));
        if (version > VERSION) {
            throw new IOException("Save file is from a newer game version: " + version);
        }
        String items = p.getProperty("items", "");                          // bản 1 chưa có trường này
        return new SaveGame(p.getProperty("player"), Integer.parseInt(p.getProperty("level")),
                items.isEmpty() ? List.of() : Arrays.asList(items.split(",")));
    }
}

public class Main {
    public static void main(String[] args) throws IOException {
        Path file = Files.createTempFile("save", ".txt");
        SaveGameStore.save(file, new SaveGame("Tí", 12, List.of("sword", "map")));
        System.out.println(SaveGameStore.load(file));

        Files.writeString(file, "player=Mai\nlevel=3\n");                    // file của phiên bản 1
        System.out.println(SaveGameStore.load(file));

        for (String bad : List.of("version=9\nplayer=x\nlevel=1\n", "player=Hacker\nlevel=9999\n")) {
            Files.writeString(file, bad);
            try {
                SaveGameStore.load(file);
            } catch (IOException | IllegalArgumentException e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

**Kết quả:**

```text
SaveGame[player=Tí, level=12, items=[sword, map]]
SaveGame[player=Mai, level=3, items=[]]
Save file is from a newer game version: 9
Bad level: 9999
```

Ba ý tưởng áp dụng cho **mọi** định dạng lưu trữ: ghi kèm **số phiên bản**, đọc được dữ liệu cũ bằng **giá trị mặc định**, và dựng đối tượng qua **constructor có kiểm tra**. Đúng ba thứ mà serialization của Java làm dở.

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. transient và static

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;

public class Main {
    static class Box implements Serializable {
        static int made = 1;
        int size = 5;
        transient int cache = 99;
    }

    public static void main(String[] args) throws Exception {
        var bytes = new ByteArrayOutputStream();
        try (var out = new ObjectOutputStream(bytes)) {
            out.writeObject(new Box());
        }
        Box.made = 7;
        try (var in = new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray()))) {
            Box b = (Box) in.readObject();
            System.out.println(Box.made + " " + b.size + " " + b.cache);
        }
    }
}
```

**Kết quả:**

```text
7 5 0
```

`static` không được ghi, nên là giá trị hiện tại 7. `cache` là `transient`: ra **0** chứ không phải 99, vì phần khởi tạo trường cũng không chạy khi đọc.

### 8.2. Hai lần ghi, một đối tượng

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) throws Exception {
        List<String> list = new ArrayList<>(List.of("a"));
        var bytes = new ByteArrayOutputStream();
        try (var out = new ObjectOutputStream(bytes)) {
            out.writeObject(list);
            list.add("b");
            out.writeObject(list);                 // cùng đối tượng đã ghi
        }
        try (var in = new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray()))) {
            Object x = in.readObject();
            Object y = in.readObject();
            System.out.println(x + " " + y + " " + (x == y));
        }
    }
}
```

**Kết quả:**

```text
[a] [a] true
```

Lần ghi thứ hai chỉ ghi "như đối tượng số 1 ở trên", nên thay đổi `"b"` **bị mất**. Nhờ cơ chế này mà vòng tròn tham chiếu không làm nó chạy mãi, nhưng cũng là cái bẫy hiếm người biết.

### 8.3. Lớp vô danh

```java
import java.io.ByteArrayOutputStream;
import java.io.NotSerializableException;
import java.io.ObjectOutputStream;
import java.util.ArrayList;

public class Main {
    void run() throws Exception {
        ArrayList<String> odd = new ArrayList<>() {{
            add("x" + Main.this.hashCode());
        }};
        try (var out = new ObjectOutputStream(new ByteArrayOutputStream())) {
            out.writeObject(odd);
            System.out.println("ok");
        } catch (NotSerializableException e) {
            System.out.println("not serializable: " + e.getMessage());
        }
    }

    public static void main(String[] args) throws Exception {
        new Main().run();
    }
}
```

**Kết quả:**

```text
not serializable: Main
```

`ArrayList` thì ghi được, nhưng lớp vô danh giữ [sợi dây tới đối tượng ngoài](../oop/10-nested-classes.md#32-sợi-dây-nằm-ở-đâu), và `Main` không `Serializable`.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Deserialize dữ liệu từ bên ngoài | Có thể bị chiếm máy chủ. Dùng JSON |
| 2 | Không khai báo `serialVersionUID` | Sửa lớp một chút là không đọc được dữ liệu cũ |
| 3 | Cache Redis báo `NotSerializableException` | Cấu hình serializer JSON |
| 4 | Quên `transient` cho mật khẩu, kết nối | Lộ thông tin, hoặc `NotSerializableException` |
| 5 | Tin rằng constructor sẽ kiểm tra khi đọc | Lớp thường thì không. Dùng record hoặc JSON |
| 6 | Trả entity thẳng ra JSON | Lộ trường nhạy cảm, vòng tròn vô tận. Dùng DTO |
| 7 | Lưu file không ghi số phiên bản | Lần sau đổi định dạng là khổ |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Serialize**: đối tượng thành byte. **Deserialize**: ngược lại.
> - `Serializable` là interface đánh dấu. `transient` là không ghi. `serialVersionUID` là số phiên bản, luôn tự khai báo.
> - Đọc lại **không gọi constructor** (trừ record).
> - **Không bao giờ** `readObject` dữ liệu từ bên ngoài.
> - Ngày nay dùng **JSON** với Jackson, hoặc Protobuf khi cần nhỏ và nhanh.
> - Định dạng nào cũng nên có số phiên bản và kiểm tra khi đọc.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Trường nào transient?

Lớp `Session` có: `userId`, `token`, `loginTime`, `Connection dbConnection`, `Logger log`, `int cachedScore` (tính lại được). Trường nào nên `transient`, vì sao?

<details>
<summary><b>Gợi ý</b></summary>

Hỏi: có bí mật không? Có mang sang máy khác được không? Có tính lại được không?

</details>

<details>
<summary><b>Lời giải</b></summary>

- `token`: bí mật, không nên ghi ra đĩa.
- `dbConnection`: gắn với máy đang chạy, mang đi vô nghĩa, và cũng không `Serializable`.
- `log`: nên là `static final`, vốn đã không được ghi.
- `cachedScore`: tính lại được. Nhớ rằng sau khi đọc nó là 0, code phải biết tính lại.

</details>

### 11.2. Vừa: Chép sâu bằng serialization

Viết `deepCopy(T object)` dùng serialization trong bộ nhớ. Chứng minh bản sao độc lập.

**Kết quả cần in ra:**

```text
[[1, 2, 3]] [[1, 2]]
```

<details>
<summary><b>Gợi ý</b></summary>

Ghi ra `ByteArrayOutputStream` rồi đọc lại ngay. Khai báo `<T extends Serializable> T`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;
import java.util.ArrayList;
import java.util.List;

public class Main {
    @SuppressWarnings("unchecked")
    static <T extends Serializable> T deepCopy(T object) {
        try {
            ByteArrayOutputStream bytes = new ByteArrayOutputStream();
            try (ObjectOutputStream out = new ObjectOutputStream(bytes)) {
                out.writeObject(object);
            }
            try (ObjectInputStream in = new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray()))) {
                return (T) in.readObject();
            }
        } catch (IOException | ClassNotFoundException e) {
            throw new IllegalStateException(e);
        }
    }

    public static void main(String[] args) {
        ArrayList<List<Integer>> a = new ArrayList<>(List.of(new ArrayList<>(List.of(1, 2))));
        ArrayList<List<Integer>> b = deepCopy(a);
        a.get(0).add(3);
        System.out.println(a + " " + b);
    }
}
```

Ở đây dữ liệu do chính ta vừa ghi ra nên an toàn. Cách này chậm, chỉ hợp cho kiểm thử. Cách tốt hơn ở bài [Sao chép đối tượng](../oop/14-object-copying.md).

</details>

### 11.3. Khó: Bỏ trường khỏi JSON

Mở rộng bộ ghi JSON ở mục 5: thêm annotation `@Hidden` đặt trên thành phần của record thì trường đó không ra JSON.

**Kết quả cần in ra:**

```text
{"email":"an@mail.com","points":10}
```

<details>
<summary><b>Gợi ý</b></summary>

Khai báo annotation với `@Retention(RUNTIME)` và `@Target(RECORD_COMPONENT)`. Kiểm tra bằng `component.isAnnotationPresent(Hidden.class)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.RecordComponent;
import java.util.StringJoiner;

public class Main {
    @Retention(RetentionPolicy.RUNTIME)
    @Target(ElementType.RECORD_COMPONENT)
    @interface Hidden {
    }

    record Account(String email, @Hidden String password, int points) {
    }

    static String toJson(Record r) throws ReflectiveOperationException {
        StringJoiner j = new StringJoiner(",", "{", "}");
        for (RecordComponent c : r.getClass().getRecordComponents()) {
            if (c.isAnnotationPresent(Hidden.class)) {
                continue;
            }
            Object v = c.getAccessor().invoke(r);
            j.add("\"" + c.getName() + "\":" + (v instanceof Number ? v : "\"" + v + "\""));
        }
        return j.toString();
    }

    public static void main(String[] args) throws ReflectiveOperationException {
        System.out.println(toJson(new Account("an@mail.com", "secret", 10)));
    }
}
```

Bạn vừa tự làm `@JsonIgnore`. Loạt bài về [Annotation và Reflection](../annotations-and-reflection/01-annotations.md) sẽ giải thích kỹ từng dòng.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Serialization là gì?</summary>

Đổi một đối tượng trong bộ nhớ thành dãy byte hoặc chữ để lưu file hay gửi qua mạng.

</details>

<details>
<summary><b>Câu 2:</b> Kể ba nơi thường cần serialization?</summary>

Trả dữ liệu từ REST API, lưu vào Redis, gửi tin qua Kafka.

</details>

<details>
<summary><b>Câu 3:</b> <code>Serializable</code> có phương thức nào?</summary>

Không có. Nó là marker interface, chỉ để đánh dấu lớp được phép ghi.

</details>

<details>
<summary><b>Câu 4:</b> Ghi và đọc bằng lớp nào?</summary>

`ObjectOutputStream.writeObject` và `ObjectInputStream.readObject`.

</details>

<details>
<summary><b>Câu 5:</b> Ghi một <code>User</code> có trường <code>Address</code> thì <code>Address</code> có được ghi theo không?</summary>

Có. Nó đi theo mọi tham chiếu. Vì vậy `Address` cũng phải `Serializable`.

</details>

<details>
<summary><b>Câu 6:</b> <code>NotSerializableException: Engine</code> nghĩa là gì?</summary>

Trong đối tượng đang ghi, có trường kiểu `Engine` không `Serializable`. Sửa `Engine`, hoặc đánh dấu trường đó `transient`.

</details>

### transient và phiên bản

<details>
<summary><b>Câu 7:</b> <code>transient</code> làm gì?</summary>

Bỏ trường đó ra khỏi dữ liệu ghi. Đọc lại thì nó có giá trị mặc định: `null`, `0`, `false`.

</details>

<details>
<summary><b>Câu 8:</b> Trường nào nên <code>transient</code>?</summary>

Mật khẩu, token, kết nối, luồng, và giá trị tính lại được.

</details>

<details>
<summary><b>Câu 9:</b> Trường <code>static</code> có được ghi không?</summary>

Không, vì nó thuộc về lớp chứ không thuộc về đối tượng.

</details>

<details>
<summary><b>Câu 10:</b> <code>transient int cache = 99</code> sau khi đọc lại bằng mấy?</summary>

Bằng 0. Phần khởi tạo trường không chạy khi deserialize.

</details>

<details>
<summary><b>Câu 11:</b> <code>serialVersionUID</code> để làm gì?</summary>

Số phiên bản của lớp. Lúc đọc, nếu khác với số trong dữ liệu thì ném `InvalidClassException`.

</details>

<details>
<summary><b>Câu 12:</b> Không khai báo <code>serialVersionUID</code> thì sao?</summary>

Java tự tính từ cấu trúc lớp. Sửa lớp một chút là ra số khác và dữ liệu cũ không đọc được nữa.

</details>

<details>
<summary><b>Câu 13:</b> Cùng <code>serialVersionUID</code>, lớp mới có thêm trường thì đọc dữ liệu cũ được không?</summary>

Được. Trường mới nhận giá trị mặc định.

</details>

### Vấn đề

<details>
<summary><b>Câu 14:</b> Deserialize lớp thường có gọi constructor không?</summary>

Không. Đối tượng được dựng thẳng, mọi kiểm tra trong constructor bị bỏ qua. Record thì có gọi.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao <code>readObject</code> trên dữ liệu bên ngoài lại nguy hiểm?</summary>

Dữ liệu quyết định lớp nào được tạo và code nào chạy theo. Kẻ tấn công có thể khiến máy chủ chạy lệnh tùy ý.

</details>

<details>
<summary><b>Câu 16:</b> Ép kiểu <code>(User) in.readObject()</code> có bảo vệ được không?</summary>

Không. Lúc ép kiểu thì đối tượng độc hại đã được tạo và code của nó đã chạy.

</details>

<details>
<summary><b>Câu 17:</b> Hệ thống cũ bắt buộc dùng thì giảm rủi ro thế nào?</summary>

Dùng `ObjectInputFilter` chỉ cho phép danh sách lớp đã biết, và không nhận dữ liệu từ nguồn không tin cậy.

</details>

<details>
<summary><b>Câu 18:</b> Kể ba nhược điểm khác của serialization Java?</summary>

Chỉ Java đọc được, dính chặt tên lớp và package, dữ liệu to và người không đọc được.

</details>

### JSON và lựa chọn khác

<details>
<summary><b>Câu 19:</b> Vì sao REST API dùng JSON?</summary>

Ngôn ngữ nào cũng đọc được, người cũng đọc được, dễ kiểm tra bằng công cụ.

</details>

<details>
<summary><b>Câu 20:</b> Jackson biết đối tượng có những trường nào bằng cách nào?</summary>

Dùng reflection để hỏi lớp, rồi đệ quy vào từng giá trị.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao hai entity trỏ vòng làm Jackson lỗi?</summary>

Ghi cái này phải ghi cái kia, rồi quay lại, mãi không dứt, tới `StackOverflowError`. Dùng DTO để cắt vòng.

</details>

<details>
<summary><b>Câu 22:</b> Giấu một trường khỏi JSON thế nào?</summary>

`@JsonIgnore`, hoặc tốt hơn là dùng DTO chỉ chứa thứ cần gửi.

</details>

<details>
<summary><b>Câu 23:</b> Protobuf hơn JSON ở điểm nào?</summary>

Nhỏ và nhanh hơn, có mô tả kiểu chặt chẽ. Đổi lại người không đọc trực tiếp được và phải có file `.proto`.

</details>

<details>
<summary><b>Câu 24:</b> Cache Redis trong Spring báo lỗi không <code>Serializable</code> thì nên sửa thế nào?</summary>

Cấu hình bộ chuyển đổi JSON cho Redis, thay vì thêm `Serializable` vào mọi lớp.

</details>

### Nâng cao

<details>
<summary><b>Câu 25:</b> Lớp cha không <code>Serializable</code>, lớp con có, thì phần của lớp cha ra sao?</summary>

Không được lưu. Lúc đọc, constructor không tham số của lớp cha chạy để dựng phần đó.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao serialization phá được Singleton, còn enum thì không?</summary>

Đọc lên là tạo đối tượng mới. Enum chỉ ghi tên và trả về đúng đối tượng có sẵn.

</details>

<details>
<summary><b>Câu 27:</b> Ghi cùng một đối tượng hai lần, giữa hai lần có sửa, thì đọc lên ra gì?</summary>

Hai lần đều ra trạng thái lần đầu. Lần ghi sau chỉ ghi tham chiếu tới lần trước.

</details>

<details>
<summary><b>Câu 28:</b> Có cần <code>Serializable</code> cho mọi entity và DTO không?</summary>

Không. Chỉ cần khi thật sự dùng cơ chế của Java, hoặc với khóa chính ghép trong JPA.

</details>

<details>
<summary><b>Câu 29:</b> Ba việc nên làm với mọi định dạng tự lưu?</summary>

Ghi số phiên bản, có giá trị mặc định cho trường thiếu, và kiểm tra hợp lệ khi đọc.

</details>

<details>
<summary><b>Câu 30:</b> Marker interface là gì, kể ví dụ?</summary>

Interface không có phương thức, chỉ để đánh dấu. Ví dụ `Serializable`, `Cloneable`, `RandomAccess`.

</details>

---

| [« Bài 3: Luồng ký tự](./03-readers-and-writers.md) | [Về đầu trang](#bài-4-serialization-và-json) | [Phần Ngày giờ: LocalDate và LocalTime »](../date-time/01-local-date-and-time.md) |
| :--- | :---: | ---: |
