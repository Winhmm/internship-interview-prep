# Bài 3: Múi giờ (Instant & ZonedDateTime)

> **Java Core · Ngày giờ · Bài 3/3**
>
> Khách đặt hàng lúc 23 giờ ngày 14, báo cáo lại ghi ngày 14 lúc 16 giờ, còn đồng nghiệp ở Paris thấy 17 giờ. Ba con số, **một** thời điểm. Lỗi "lệch 7 tiếng" là lỗi mà gần như lập trình viên Việt Nam nào cũng gặp một lần. Bài này giải thích nó từ gốc, rồi đưa ra một quy tắc đơn giản để không bao giờ dính nữa: **lưu theo giờ chung, chỉ đổi ra giờ địa phương khi hiển thị.**

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu UTC, múi giờ và vì sao cùng một lúc mà đồng hồ khác nhau
- [x] Dùng `Instant` để ghi thời điểm, `ZonedDateTime` để hiển thị
- [x] Đổi giờ giữa các nước, hiểu giờ mùa hè
- [x] Lưu ngày giờ trong database và gửi qua API cho đúng
- [x] Sửa được lỗi "lệch 7 tiếng"

**Bản đồ bài học:**

```mermaid
mindmap
  root((Múi giờ))
    Trục chung
      UTC
      Instant
      Epoch
    Địa phương
      ZoneId
      ZoneOffset
      ZonedDateTime
    Giờ mùa hè
      Giờ không tồn tại
      Giờ lặp hai lần
    Lưu và gửi
      Lưu UTC
      ISO có chữ Z
    Lỗi hay gặp
      Lệch 7 tiếng
      systemDefault
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **một tiếng pháo nổ, nhiều đồng hồ treo tường**. Tiếng pháo là `Instant`. Mỗi đồng hồ là một `ZonedDateTime`.
> 2. Khi dạy, vẽ một đường thẳng, chấm một điểm, rồi viết ba con số giờ dưới cùng điểm đó. Hỏi: "có mấy sự kiện?". Chỉ một.
> 3. Mỗi khi gặp một giá trị ngày giờ trong code, hãy hỏi: "đây là **thời điểm** hay là **số trên đồng hồ**?". Trả lời được là chọn đúng kiểu.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Ngày và giờ](./01-local-date-and-time.md), [Bài 2: Khoảng thời gian](./02-period-and-duration.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Instant: một thời điểm](#1-instant-một-thời-điểm)
2. [ZonedDateTime: đồng hồ có dán tên thành phố](#2-zoneddatetime-đồng-hồ-có-dán-tên-thành-phố)
3. [Giờ mùa hè](#3-giờ-mùa-hè)
4. [Lưu và gửi: quy tắc vàng](#4-lưu-và-gửi-quy-tắc-vàng)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Bắt lỗi "lệch 7 tiếng"](#6-bắt-lỗi-lệch-7-tiếng)
7. [Ví dụ tổng hợp: lịch họp ba nước](#7-ví-dụ-tổng-hợp-lịch-họp-ba-nước)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Đêm giao thừa, Nam ở Sài Gòn gọi điện cho chị ở Paris và bạn ở Tokyo.

Đúng nửa đêm, pháo hoa nổ. Nam hét: *"Mười hai giờ rồi!"* Chị ở Paris nhìn đồng hồ: *"Ở đây mới sáu giờ chiều"*. Bạn ở Tokyo: *"Bên mình hai giờ sáng rồi"*.

Ba người nói ba con số, nhưng họ đều nghe **cùng một tiếng pháo**, qua cùng một cuộc gọi. Không ai sai cả.

Sau đó cả nhóm muốn ghi lại vào nhật ký chung. Ghi "12 giờ đêm" thì người sau đọc không biết đêm ở đâu. Họ thống nhất: **nhật ký luôn ghi theo giờ của một chiếc đồng hồ chung đặt ở Greenwich**. Ai đọc thì tự đổi ra giờ nhà mình.

Năm đó chị ở Paris còn than: cuối tháng 3, một đêm đồng hồ nhảy thẳng từ 2 giờ sang 3 giờ. Ca trực đêm của chị ngắn mất một tiếng. Ở Sài Gòn không có chuyện đó.

- Tiếng pháo là **`Instant`**: một điểm trên trục thời gian.
- Đồng hồ ở mỗi nhà là **`ZonedDateTime`**.
- Đồng hồ chung là **UTC**.
- Đêm bị mất một tiếng là **giờ mùa hè** (Daylight Saving Time).

![Một tiếng pháo, ba chiếc đồng hồ ở Sài Gòn, Paris, Tokyo](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/date-time/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **UTC** | Giờ chuẩn chung của thế giới | Đồng hồ ở Greenwich mà cả nhóm thống nhất |
| **`Instant`** | Một thời điểm trên trục chung | Tiếng pháo |
| **Epoch** | Mốc 0: 1/1/1970 00:00 UTC | Vạch số 0 của cây thước |
| **`ZoneId`** | Tên múi giờ: `Asia/Ho_Chi_Minh` | Địa chỉ nhà, kèm mọi quy định đổi giờ ở đó |
| **`ZoneOffset`** | Độ lệch cố định: `+07:00` | "Nhanh hơn Greenwich 7 tiếng" |
| **`ZonedDateTime`** | Ngày giờ kèm múi giờ | Đồng hồ có dán tên thành phố |
| **DST** | Daylight Saving Time, giờ mùa hè | Vặn đồng hồ hai lần mỗi năm |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4.1 | Dùng `Instant`, đổi sang giờ Việt Nam |
| **Lần hai** | 4, 6 | Lưu và gửi ngày giờ đúng, sửa lỗi lệch 7 tiếng |
| **Khi ôn phỏng vấn** | 3, 5 | Trả lời câu hỏi về giờ mùa hè, `OffsetDateTime` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Instant: một thời điểm

```java
import java.time.Duration;
import java.time.Instant;
import java.time.ZoneId;

public class Main {
    public static void main(String[] args) {
        Instant bang = Instant.parse("2026-02-16T17:00:00Z");       // chữ Z: giờ UTC
        System.out.println(bang + " | " + bang.getEpochSecond() + " giây kể từ 1/1/1970");
        for (String zone : new String[]{"Asia/Ho_Chi_Minh", "Europe/Paris", "Asia/Tokyo", "UTC"}) {
            System.out.println(bang.atZone(ZoneId.of(zone)));
        }
        System.out.println(bang.plus(Duration.ofMinutes(90)));
        System.out.println(Instant.EPOCH + " " + Instant.ofEpochMilli(1_000));
    }
}
```

**Kết quả:**

```text
2026-02-16T17:00:00Z | 1771261200 giây kể từ 1/1/1970
2026-02-17T00:00+07:00[Asia/Ho_Chi_Minh]
2026-02-16T18:00+01:00[Europe/Paris]
2026-02-17T02:00+09:00[Asia/Tokyo]
2026-02-16T17:00Z[UTC]
2026-02-16T18:30:00Z
1970-01-01T00:00:00Z 1970-01-01T00:00:01Z
```

![Một điểm trên trục thời gian UTC, bốn con số giờ khác nhau bên dưới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/date-time/03-timeline.png)

Bên trong `Instant` chỉ là số giây (và nano giây) kể từ **epoch**. Không có năm, tháng, hay múi giờ, nên `instant.getYear()` không tồn tại: muốn biết "năm mấy" thì phải trả lời trước câu "năm mấy **ở đâu**?".

`Instant.now()` cho cùng một giá trị dù máy chủ đặt ở Singapore hay Mỹ. Đó là lý do nó là lựa chọn mặc định cho `createdAt`, `updatedAt`, nhật ký.

---

## 2. ZonedDateTime: đồng hồ có dán tên thành phố

```java
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;

public class Main {
    static final ZoneId VN = ZoneId.of("Asia/Ho_Chi_Minh");
    static final ZoneId PARIS = ZoneId.of("Europe/Paris");
    static final DateTimeFormatter F = DateTimeFormatter.ofPattern("dd/MM HH:mm");

    public static void main(String[] args) {
        // đồng hồ -> thời điểm: phải nói rõ ở đâu
        ZonedDateTime call = LocalDateTime.of(2026, 1, 20, 9, 0).atZone(VN);
        Instant when = call.toInstant();
        System.out.println(call + " = " + when);

        // cùng thời điểm, đồng hồ khác
        System.out.println("Paris: " + call.withZoneSameInstant(PARIS).format(F));
        // giữ con số, đổi thành phố: THÀNH THỜI ĐIỂM KHÁC
        ZonedDateTime other = call.withZoneSameLocal(PARIS);
        System.out.println("same local: " + other.format(F) + " = " + other.toInstant());

        System.out.println(call.isEqual(call.withZoneSameInstant(PARIS)) + " " + call.equals(call.withZoneSameInstant(PARIS)));
    }
}
```

**Kết quả:**

```text
2026-01-20T09:00+07:00[Asia/Ho_Chi_Minh] = 2026-01-20T02:00:00Z
Paris: 20/01 03:00
same local: 20/01 09:00 = 2026-01-20T08:00:00Z
true false
```

| Muốn | Dùng |
| :--- | :--- |
| Thời điểm thành giờ địa phương | `instant.atZone(zone)` |
| Giờ địa phương thành thời điểm | `localDateTime.atZone(zone).toInstant()` |
| "9 giờ Sài Gòn thì Paris là mấy giờ?" | `withZoneSameInstant` |
| "Cũng là 9 giờ, nhưng ở Paris" | `withZoneSameLocal` |
| So hai `ZonedDateTime` có cùng thời điểm không | `isEqual`, đừng dùng `equals` |

Múi giờ của Việt Nam là **`Asia/Ho_Chi_Minh`**. Không có `Asia/Hanoi`: danh sách này do một tổ chức quốc tế đặt, mỗi vùng lấy tên một thành phố.

---

## 3. Giờ mùa hè

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Nhiều nước vặn đồng hồ **nhanh lên** một tiếng vào mùa xuân và **chậm lại** vào mùa thu. Việt Nam không áp dụng, nhưng khách hàng hoặc máy chủ của bạn có thể ở nơi có.

```java
import java.time.Duration;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.Period;
import java.time.ZoneId;
import java.time.ZonedDateTime;

public class Main {
    public static void main(String[] args) {
        ZoneId paris = ZoneId.of("Europe/Paris");
        // 29/3/2026: 2 giờ nhảy thẳng sang 3 giờ. "2:30" không tồn tại
        System.out.println(LocalDateTime.of(2026, 3, 29, 2, 30).atZone(paris));

        ZonedDateTime sat = LocalDateTime.of(2026, 3, 28, 9, 0).atZone(paris);
        System.out.println("tomorrow same time: " + sat.plus(Period.ofDays(1)));
        System.out.println("exactly 24 hours:   " + sat.plus(Duration.ofDays(1)));

        LocalDate day = LocalDate.of(2026, 3, 29);
        System.out.println(Duration.between(day.atStartOfDay(paris), day.plusDays(1).atStartOfDay(paris)));

        // 25/10/2026: 2:30 xảy ra HAI lần
        ZonedDateTime first = LocalDateTime.of(2026, 10, 25, 2, 30).atZone(paris);
        System.out.println(first + " | " + first.withLaterOffsetAtOverlap());
    }
}
```

**Kết quả:**

```text
2026-03-29T03:30+02:00[Europe/Paris]
tomorrow same time: 2026-03-29T09:00+02:00[Europe/Paris]
exactly 24 hours:   2026-03-29T10:00+02:00[Europe/Paris]
PT23H
2026-10-25T02:30+02:00[Europe/Paris] | 2026-10-25T02:30+01:00[Europe/Paris]
```

![Mùa xuân đồng hồ nhảy từ 2 giờ sang 3 giờ, mùa thu giờ từ 2 tới 3 lặp lại hai lần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/date-time/03-dst.png)

Rút ra:

- Đừng tự cộng `7 * 3600` giây để đổi giờ. Độ lệch của nhiều nơi **thay đổi trong năm**. Dùng `ZoneId`.
- `ZoneId.of("Europe/Paris")` biết mọi quy định đổi giờ. `ZoneOffset.of("+01:00")` thì không.
- "Mỗi ngày lúc 9 giờ" dùng `Period.ofDays(1)`, không phải `Duration.ofHours(24)`.

---

## 4. Lưu và gửi: quy tắc vàng

> **Lưu và gửi theo UTC. Chỉ đổi sang giờ địa phương ở bước cuối cùng, khi hiển thị cho người xem.**

![Người dùng nhập giờ địa phương, đổi sang Instant, lưu UTC, rồi đổi ra giờ của người xem](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/date-time/03-rule.png)

### 4.1. Hai chiều

```java
import java.time.Instant;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;

public class Main {
    static final DateTimeFormatter VIEW = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");

    static Instant fromUser(String input, ZoneId zone) {              // vào
        return LocalDateTime.parse(input, VIEW).atZone(zone).toInstant();
    }

    static String toUser(Instant when, ZoneId zone) {                 // ra
        return when.atZone(zone).format(VIEW);
    }

    public static void main(String[] args) {
        ZoneId vn = ZoneId.of("Asia/Ho_Chi_Minh");
        Instant saved = fromUser("15/03/2026 02:30", vn);
        System.out.println("database/API: " + saved);
        System.out.println("Vietnam:      " + toUser(saved, vn));
        System.out.println("New York:     " + toUser(saved, ZoneId.of("America/New_York")));

        // "đơn hàng ngày 15/3" của người Việt là khoảng nào theo UTC?
        LocalDate day = LocalDate.of(2026, 3, 15);
        System.out.println(day.atStartOfDay(vn).toInstant() + " .. " + day.plusDays(1).atStartOfDay(vn).toInstant());
    }
}
```

**Kết quả:**

```text
database/API: 2026-03-14T19:30:00Z
Vietnam:      15/03/2026 02:30
New York:     14/03/2026 15:30
2026-03-14T17:00:00Z .. 2026-03-15T17:00:00Z
```

Hai dòng cuối rất hay bị quên. Báo cáo "doanh thu ngày 15/3" phải lọc từ **17 giờ UTC ngày 14** tới 17 giờ UTC ngày 15. Lọc `DATE(created_at) = '2026-03-15'` trên dữ liệu UTC thì mất hết đơn hàng trước 7 giờ sáng.

### 4.2. Chọn kiểu cho từng trường

| Trường | Kiểu Java | Cột MySQL | Vì sao |
| :--- | :--- | :--- | :--- |
| `createdAt`, `paidAt` | `Instant` | `TIMESTAMP` hoặc `DATETIME` ghi theo UTC | Là thời điểm |
| `birthday`, `holiday` | `LocalDate` | `DATE` | Không phụ thuộc nơi ở |
| `openTime` | `LocalTime` | `TIME` | Lặp lại hằng ngày |
| Lịch hẹn **tương lai** tại một nơi | `LocalDateTime` kèm `ZoneId` | `DATETIME` và một cột tên múi giờ | Xem bên dưới |

Ngoại lệ đáng nhớ là dòng cuối. Buổi hòa nhạc "20 giờ ngày 1/6 năm sau tại Paris" phải diễn ra lúc 20 giờ **theo đồng hồ Paris**. Nếu từ giờ tới đó nước Pháp bỏ giờ mùa hè, thời điểm UTC đã lưu sẽ sai. Với lịch tương lai, thứ người ta hứa là **con số trên đồng hồ ở nơi đó**.

Trong JSON, thời điểm viết theo ISO có `Z`: `"createdAt": "2026-03-14T19:30:00Z"`. Trình duyệt chỉ cần `new Date(...)` là hiện đúng giờ của người xem.

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. UTC và GMT khác nhau không?

Trong lập trình hằng ngày coi như một. GMT là tên một múi giờ, UTC là chuẩn thời gian. Java dùng UTC.

### 5.2. OffsetDateTime là gì?

Ngày giờ kèm **độ lệch cố định** (`2026-03-15T02:30+07:00`), không biết quy định giờ mùa hè. Hay gặp ở ranh giới: API của bên khác, cột `TIMESTAMP WITH TIME ZONE` của PostgreSQL.

### 5.3. System.currentTimeMillis() có phụ thuộc múi giờ không?

Không. Nó là số mili giây kể từ epoch theo UTC, giống `Instant.now().toEpochMilli()`. Múi giờ chỉ xuất hiện khi bạn **đổi ra** ngày giờ để đọc.

### 5.4. TIMESTAMP và DATETIME của MySQL khác nhau thế nào?

`TIMESTAMP` được đổi sang UTC khi lưu và đổi lại theo múi giờ của **phiên kết nối** khi đọc, chỉ tới năm 2038. `DATETIME` lưu đúng con số bạn đưa, không đổi gì. Cách an toàn: cho ứng dụng và kết nối cùng dùng UTC. Với Spring Boot, đặt `spring.jpa.properties.hibernate.jdbc.time_zone=UTC`.

### 5.5. Epoch tính bằng giây hay mili giây?

Tùy nơi. Java và JavaScript hay dùng **mili giây** (13 chữ số), Unix, JWT và nhiều API dùng **giây** (10 chữ số). Nhầm chiều này thì ra tháng 1 năm 1970, nhầm chiều kia thì ra một năm rất xa trong tương lai.

```java
import java.time.Instant;

public class Main {
    public static void main(String[] args) {
        long seconds = 1_773_516_600L;
        System.out.println(Instant.ofEpochSecond(seconds));
        System.out.println(Instant.ofEpochMilli(seconds));           // quên nhân 1000
    }
}
```

**Kết quả:**

```text
2026-03-14T19:30:00Z
1970-01-21T12:38:36.600Z
```

---

## 6. Bắt lỗi "lệch 7 tiếng"

Kịch bản quen thuộc: chạy trên máy mình thì đúng, đưa lên máy chủ hoặc Docker thì lệch đúng 7 tiếng.

```java
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.util.TimeZone;

public class Main {
    static void run(String machineZone) {
        TimeZone.setDefault(TimeZone.getTimeZone(machineZone));       // giả làm máy đặt ở nơi khác
        Instant order = Instant.parse("2026-03-14T19:30:00Z");
        LocalDateTime wrong = LocalDateTime.ofInstant(order, ZoneId.systemDefault());
        LocalDateTime right = LocalDateTime.ofInstant(order, ZoneId.of("Asia/Ho_Chi_Minh"));
        System.out.println(machineZone + ": systemDefault=" + wrong + " | explicit=" + right);
    }

    public static void main(String[] args) {
        run("Asia/Ho_Chi_Minh");                                      // laptop
        run("UTC");                                                   // máy chủ, container
    }
}
```

**Kết quả:**

```text
Asia/Ho_Chi_Minh: systemDefault=2026-03-15T02:30 | explicit=2026-03-15T02:30
UTC: systemDefault=2026-03-14T19:30 | explicit=2026-03-15T02:30
```

Laptop đặt giờ Việt Nam, container thường đặt UTC. Mọi thứ dùng `ZoneId.systemDefault()`, kể cả ngầm bên trong `LocalDateTime.now()` và `LocalDate.now()`, sẽ cho kết quả khác nhau.

Ba bước sửa:

1. Thời điểm sự kiện: đổi `LocalDateTime` thành `Instant`.
2. Chỗ hiển thị: ghi rõ `ZoneId`, đừng dùng `systemDefault()`.
3. "Hôm nay" theo giờ Việt Nam: `LocalDate.now(ZoneId.of("Asia/Ho_Chi_Minh"))`.

Đặt cứng múi giờ của máy chủ (biến môi trường `TZ`, hoặc `-Duser.timezone`) là cách chữa tạm. Nó chạy được cho tới khi có người quên đặt.

---

## 7. Ví dụ tổng hợp: lịch họp ba nước

```java
import java.time.Duration;
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;
import java.util.LinkedHashMap;
import java.util.Map;

class Meeting {
    private static final DateTimeFormatter F = DateTimeFormatter.ofPattern("dd/MM HH:mm");
    private final String title;
    private final Instant start;
    private final Duration length;

    Meeting(String title, LocalDateTime start, ZoneId organizer, Duration length) {
        this.title = title;
        this.start = start.atZone(organizer).toInstant();          // lưu thời điểm
        this.length = length;
    }

    String invitation(String name, ZoneId zone) {
        ZonedDateTime from = start.atZone(zone);                   // hiển thị theo người nhận
        ZonedDateTime to = from.plus(length);
        boolean office = !from.toLocalTime().isBefore(LocalTime.of(8, 0))
                && !to.toLocalTime().isAfter(LocalTime.of(18, 0));
        return "%s: %s, %s tới %s%s".formatted(name, title, from.format(F), to.toLocalTime(), office ? "" : "  (ngoài giờ làm)");
    }

    String reminder(Instant now) {
        long minutes = Duration.between(now, start).toMinutes();
        return minutes > 0 ? "còn " + minutes + " phút" : "đã bắt đầu";
    }
}

public class Main {
    public static void main(String[] args) {
        Map<String, ZoneId> people = new LinkedHashMap<>();
        people.put("Nam (HCM)", ZoneId.of("Asia/Ho_Chi_Minh"));
        people.put("Claire (Paris)", ZoneId.of("Europe/Paris"));
        people.put("Ken (Tokyo)", ZoneId.of("Asia/Tokyo"));

        Meeting m = new Meeting("Demo", LocalDateTime.of(2026, 3, 27, 15, 0), people.get("Nam (HCM)"), Duration.ofMinutes(45));
        people.forEach((name, zone) -> System.out.println(m.invitation(name, zone)));
        System.out.println(m.reminder(Instant.parse("2026-03-27T07:35:00Z")));

        Meeting next = new Meeting("Demo", LocalDateTime.of(2026, 4, 3, 15, 0), people.get("Nam (HCM)"), Duration.ofMinutes(45));
        System.out.println(next.invitation("Claire (Paris)", people.get("Claire (Paris)")));
    }
}
```

**Kết quả:**

```text
Nam (HCM): Demo, 27/03 15:00 tới 15:45
Claire (Paris): Demo, 27/03 09:00 tới 09:45
Ken (Tokyo): Demo, 27/03 17:00 tới 17:45
còn 25 phút
Claire (Paris): Demo, 03/04 10:00 tới 10:45
```

Cùng là 15 giờ thứ sáu ở Việt Nam, mà với Claire tuần này là 9 giờ, tuần sau là 10 giờ: Paris vừa đổi sang giờ mùa hè. Không dòng code nào phải sửa.

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Hôm nay là ngày mấy?

```java
import java.time.Instant;
import java.time.LocalDate;
import java.time.ZoneId;

public class Main {
    public static void main(String[] args) {
        Instant t = Instant.parse("2026-12-31T18:00:00Z");
        System.out.println(LocalDate.ofInstant(t, ZoneId.of("Asia/Ho_Chi_Minh")).getYear());
        System.out.println(LocalDate.ofInstant(t, ZoneId.of("America/New_York")).getYear());
    }
}
```

**Kết quả:**

```text
2027
2026
```

Cùng một thời điểm, hai người đang sống ở hai năm khác nhau.

### 8.2. Đọc chuỗi không có Z

```java
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;

public class Main {
    public static void main(String[] args) {
        String text = "2026-03-15T09:00:00";
        System.out.println(LocalDateTime.parse(text));
        try {
            System.out.println(Instant.parse(text));
        } catch (DateTimeParseException e) {
            System.out.println("not an instant: which zone?");
        }
    }
}
```

**Kết quả:**

```text
2026-03-15T09:00
not an instant: which zone?
```

Thiếu múi giờ thì không phải là một thời điểm. Java thà báo lỗi còn hơn đoán giùm bạn.

### 8.3. Hai cách đổi múi giờ

```java
import java.time.ZoneId;
import java.time.ZonedDateTime;

public class Main {
    public static void main(String[] args) {
        ZonedDateTime vn = ZonedDateTime.parse("2026-01-10T07:00+07:00[Asia/Ho_Chi_Minh]");
        ZoneId utc = ZoneId.of("UTC");
        System.out.println(vn.withZoneSameInstant(utc).toLocalTime() + " " + vn.withZoneSameLocal(utc).toLocalTime());
    }
}
```

**Kết quả:**

```text
00:00 07:00
```

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `LocalDateTime createdAt = LocalDateTime.now()` | Lệch 7 tiếng khi lên máy chủ. `Instant.now()` |
| 2 | `ZoneId.systemDefault()` ở chỗ hiển thị | Kết quả phụ thuộc máy. Ghi rõ múi giờ |
| 3 | Tự cộng 7 tiếng | Sai với nơi có giờ mùa hè, và dễ cộng hai lần |
| 4 | `withZoneSameLocal` khi muốn đổi giờ | Thành thời điểm khác. `withZoneSameInstant` |
| 5 | Lọc "ngày 15" trực tiếp trên dữ liệu UTC | Thiếu và thừa 7 tiếng. Đổi hai mốc đầu cuối trước |
| 6 | Gửi JSON không có `Z` | Bên nhận phải đoán múi giờ |
| 7 | Nhầm giây với mili giây | Ra năm 1970 |
| 8 | So `ZonedDateTime` bằng `equals` | So cả múi giờ. Dùng `isEqual` hoặc đổi sang `Instant` |
| 9 | Lưu lịch hẹn tương lai chỉ bằng UTC | Sai nếu nước đó đổi quy định. Lưu giờ địa phương kèm múi giờ |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **`Instant`**: thời điểm, như nhau ở mọi nơi. Dùng cho `createdAt`.
> - **`ZonedDateTime`**: đồng hồ ở một thành phố.
> - Đổi: `instant.atZone(zone)` và `local.atZone(zone).toInstant()`.
> - **Lưu và gửi UTC, đổi giờ khi hiển thị.**
> - Việt Nam: `Asia/Ho_Chi_Minh`, `+07:00`, không có giờ mùa hè.
> - Đừng dùng `systemDefault()` ngầm. Container thường chạy UTC.
> - Lịch hẹn tương lai: giờ địa phương kèm múi giờ.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Trận đấu mấy giờ?

Trận đấu ở London bắt đầu 20:00 ngày 15/8/2026 giờ địa phương (`Europe/London`). Ở Việt Nam là mấy giờ, ngày nào?

**Kết quả cần in ra:**

```text
02:00 16/08/2026
```

<details>
<summary><b>Gợi ý</b></summary>

`LocalDateTime.of(...).atZone(...)` rồi `withZoneSameInstant`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;

public class Main {
    public static void main(String[] args) {
        var kickoff = LocalDateTime.of(2026, 8, 15, 20, 0).atZone(ZoneId.of("Europe/London"));
        var vn = kickoff.withZoneSameInstant(ZoneId.of("Asia/Ho_Chi_Minh"));
        System.out.println(vn.format(DateTimeFormatter.ofPattern("HH:mm dd/MM/yyyy")));
    }
}
```

Tháng 8 London đang ở giờ mùa hè (`+01:00`), nên chỉ lệch 6 tiếng, không phải 7.

</details>

### 11.2. Vừa: Doanh thu theo ngày Việt Nam

Cho danh sách đơn hàng lưu bằng `Instant`, tính doanh thu theo **ngày ở Việt Nam**.

**Kết quả cần in ra** cho `2026-03-14T16:59:00Z` 100, `2026-03-14T17:00:00Z` 200, `2026-03-15T16:00:00Z` 300:

```text
{2026-03-14=100, 2026-03-15=500}
```

<details>
<summary><b>Gợi ý</b></summary>

`Collectors.groupingBy(o -> LocalDate.ofInstant(o.at(), VN), TreeMap::new, Collectors.summingInt(...))`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.Instant;
import java.time.LocalDate;
import java.time.ZoneId;
import java.util.List;
import java.util.TreeMap;
import java.util.stream.Collectors;

public class Main {
    record Order(Instant at, int amount) { }

    public static void main(String[] args) {
        ZoneId vn = ZoneId.of("Asia/Ho_Chi_Minh");
        List<Order> orders = List.of(
                new Order(Instant.parse("2026-03-14T16:59:00Z"), 100),
                new Order(Instant.parse("2026-03-14T17:00:00Z"), 200),
                new Order(Instant.parse("2026-03-15T16:00:00Z"), 300));
        TreeMap<LocalDate, Integer> revenue = orders.stream().collect(Collectors.groupingBy(
                o -> LocalDate.ofInstant(o.at(), vn), TreeMap::new, Collectors.summingInt(Order::amount)));
        System.out.println(revenue);
    }
}
```

Hai đơn đầu chỉ cách nhau một phút, nhưng ở Việt Nam là hai ngày khác nhau.

</details>

### 11.3. Khó: Nhắc lúc 9 giờ sáng hằng ngày

Viết `nextRun(Instant now, LocalTime at, ZoneId zone)` trả về lần chạy kế tiếp, là thời điểm **sau** `now` mà đồng hồ ở `zone` chỉ đúng `at`.

**Kết quả cần in ra** cho 9:00 Paris, tính từ `2026-03-28T07:00:00Z` và từ `2026-03-28T08:00:00Z`:

```text
2026-03-28T08:00:00Z
2026-03-29T07:00:00Z
```

<details>
<summary><b>Gợi ý</b></summary>

Lấy ngày hôm nay **ở zone đó**, ghép với `at`. Nếu không sau `now` thì cộng một **ngày lịch** (`plusDays`), đừng cộng 24 giờ.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.Instant;
import java.time.LocalTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;

public class Main {
    static Instant nextRun(Instant now, LocalTime at, ZoneId zone) {
        ZonedDateTime candidate = now.atZone(zone).toLocalDate().atTime(at).atZone(zone);
        if (!candidate.toInstant().isAfter(now)) {
            candidate = candidate.toLocalDate().plusDays(1).atTime(at).atZone(zone);
        }
        return candidate.toInstant();
    }

    public static void main(String[] args) {
        ZoneId paris = ZoneId.of("Europe/Paris");
        System.out.println(nextRun(Instant.parse("2026-03-28T07:00:00Z"), LocalTime.of(9, 0), paris));
        System.out.println(nextRun(Instant.parse("2026-03-28T08:00:00Z"), LocalTime.of(9, 0), paris));
    }
}
```

Hai lần chạy cách nhau **23 giờ**, vì đêm đó Paris mất một tiếng. `@Scheduled(cron = "0 0 9 * * *", zone = "Europe/Paris")` của Spring cũng phải tính như vậy.

</details>

---

## 12. Câu hỏi ôn tập

### Thời điểm

<details>
<summary><b>Câu 1:</b> UTC là gì?</summary>

Giờ chuẩn chung của thế giới. Các múi giờ được mô tả bằng độ lệch so với nó, như Việt Nam là `+07:00`.

</details>

<details>
<summary><b>Câu 2:</b> <code>Instant</code> lưu gì bên trong?</summary>

Số giây và nano giây kể từ epoch, 1/1/1970 00:00 UTC.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao <code>Instant</code> không có <code>getYear()</code>?</summary>

Cùng một thời điểm có thể thuộc hai năm khác nhau ở hai nơi. Phải chọn múi giờ trước.

</details>

<details>
<summary><b>Câu 4:</b> <code>Instant.now()</code> trên máy ở Singapore và ở Mỹ có khác nhau không?</summary>

Không, nếu đồng hồ hai máy đều đúng. Nó không phụ thuộc múi giờ của máy.

</details>

<details>
<summary><b>Câu 5:</b> Chữ <code>Z</code> ở cuối <code>2026-03-15T02:30:00Z</code> nghĩa là gì?</summary>

Giờ này là giờ UTC, độ lệch bằng 0.

</details>

<details>
<summary><b>Câu 6:</b> <code>System.currentTimeMillis()</code> có phụ thuộc múi giờ không?</summary>

Không. Đó là số mili giây kể từ epoch.

</details>

### Múi giờ

<details>
<summary><b>Câu 7:</b> <code>ZoneId</code> và <code>ZoneOffset</code> khác nhau thế nào?</summary>

`ZoneId` là tên vùng, biết cả quy định giờ mùa hè. `ZoneOffset` chỉ là một độ lệch cố định.

</details>

<details>
<summary><b>Câu 8:</b> Múi giờ Việt Nam viết thế nào trong Java?</summary>

`ZoneId.of("Asia/Ho_Chi_Minh")`.

</details>

<details>
<summary><b>Câu 9:</b> Đổi <code>Instant</code> ra giờ Việt Nam thế nào?</summary>

`instant.atZone(ZoneId.of("Asia/Ho_Chi_Minh"))`.

</details>

<details>
<summary><b>Câu 10:</b> Đổi <code>LocalDateTime</code> thành <code>Instant</code> cần thêm gì?</summary>

Một múi giờ: `local.atZone(zone).toInstant()`.

</details>

<details>
<summary><b>Câu 11:</b> <code>withZoneSameInstant</code> và <code>withZoneSameLocal</code> khác nhau thế nào?</summary>

Cái đầu giữ thời điểm, đổi con số. Cái sau giữ con số, thành thời điểm khác.

</details>

<details>
<summary><b>Câu 12:</b> So hai <code>ZonedDateTime</code> khác múi giờ mà cùng thời điểm bằng gì?</summary>

`isEqual`, hoặc đổi cả hai sang `Instant`. `equals` so cả múi giờ nên ra `false`.

</details>

<details>
<summary><b>Câu 13:</b> <code>OffsetDateTime</code> hay gặp ở đâu?</summary>

Ở ranh giới hệ thống: API bên ngoài, cột `TIMESTAMP WITH TIME ZONE`.

</details>

### Giờ mùa hè

<details>
<summary><b>Câu 14:</b> Giờ mùa hè gây ra hai tình huống lạ nào?</summary>

Có giờ không tồn tại (mùa xuân nhảy qua) và có giờ xảy ra hai lần (mùa thu lặp lại).

</details>

<details>
<summary><b>Câu 15:</b> Việt Nam có giờ mùa hè không?</summary>

Không. Quanh năm là `+07:00`.

</details>

<details>
<summary><b>Câu 16:</b> <code>atZone</code> với giờ không tồn tại thì Java làm gì?</summary>

Đẩy tới sau khoảng bị mất, như 2:30 thành 3:30.

</details>

<details>
<summary><b>Câu 17:</b> "Mỗi ngày lúc 9 giờ" thì cộng <code>Period.ofDays(1)</code> hay <code>Duration.ofDays(1)</code>?</summary>

`Period.ofDays(1)`. `Duration` là đúng 24 giờ, sẽ lệch vào hôm đổi giờ.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao không nên tự cộng số giờ lệch?</summary>

Độ lệch của nhiều nơi thay đổi trong năm, và dễ cộng hai lần. `ZoneId` lo hết.

</details>

### Lưu và gửi

<details>
<summary><b>Câu 19:</b> Quy tắc lưu thời gian là gì?</summary>

Lưu và gửi theo UTC, chỉ đổi sang giờ địa phương khi hiển thị.

</details>

<details>
<summary><b>Câu 20:</b> <code>createdAt</code> nên dùng kiểu gì?</summary>

`Instant`. Đó là một thời điểm.

</details>

<details>
<summary><b>Câu 21:</b> Gửi thời điểm trong JSON thế nào?</summary>

Chuỗi ISO có `Z`, như `"2026-03-14T19:30:00Z"`.

</details>

<details>
<summary><b>Câu 22:</b> Lịch hẹn tương lai nên lưu thế nào?</summary>

Giờ địa phương kèm tên múi giờ, vì quy định giờ của một nước có thể thay đổi trước ngày đó.

</details>

<details>
<summary><b>Câu 23:</b> "Đơn hàng ngày 15/3 ở Việt Nam" ứng với khoảng UTC nào?</summary>

Từ `2026-03-14T17:00Z` tới `2026-03-15T17:00Z`, không gồm điểm cuối.

</details>

<details>
<summary><b>Câu 24:</b> <code>TIMESTAMP</code> và <code>DATETIME</code> của MySQL khác nhau thế nào?</summary>

`TIMESTAMP` đổi qua lại theo múi giờ của kết nối và chỉ tới năm 2038. `DATETIME` lưu nguyên con số.

</details>

<details>
<summary><b>Câu 25:</b> Epoch 10 chữ số và 13 chữ số khác nhau thế nào?</summary>

10 chữ số là giây, 13 chữ số là mili giây. Dùng `ofEpochSecond` hay `ofEpochMilli` cho đúng.

</details>

### Bắt lỗi

<details>
<summary><b>Câu 26:</b> Vì sao code chạy đúng trên laptop mà lên Docker thì lệch 7 tiếng?</summary>

Laptop đặt giờ Việt Nam, container thường đặt UTC, còn code dùng múi giờ mặc định của máy.

</details>

<details>
<summary><b>Câu 27:</b> Những lời gọi nào ngầm dùng múi giờ của máy?</summary>

`LocalDateTime.now()`, `LocalDate.now()`, `ZoneId.systemDefault()`, và `toString` của `Date`.

</details>

<details>
<summary><b>Câu 28:</b> Lấy "hôm nay" theo giờ Việt Nam thế nào?</summary>

`LocalDate.now(ZoneId.of("Asia/Ho_Chi_Minh"))`.

</details>

<details>
<summary><b>Câu 29:</b> <code>Instant.parse("2026-03-15T09:00:00")</code> thì sao?</summary>

Ném lỗi, vì chuỗi không cho biết múi giờ nên không xác định được thời điểm.

</details>

<details>
<summary><b>Câu 30:</b> Đặt biến môi trường <code>TZ</code> cho máy chủ có phải cách sửa tốt không?</summary>

Chỉ là chữa tạm. Sửa gốc là dùng `Instant` và ghi rõ múi giờ khi hiển thị.

</details>

---

| [« Bài 2: Khoảng thời gian](./02-period-and-duration.md) | [Về đầu trang](#bài-3-múi-giờ-instant--zoneddatetime) | [Phần tiếp theo: Annotation »](../annotations-and-reflection/01-annotations.md) |
| :--- | :---: | ---: |
