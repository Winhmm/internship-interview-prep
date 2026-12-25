# Bài 2: Khoảng thời gian (Period & Duration)

> **Java Core · Ngày giờ · Bài 2/3**
>
> "Bạn bao nhiêu tuổi?" và "Cuộc gọi kéo dài bao lâu?" đều hỏi về một **khoảng** thời gian, nhưng là hai kiểu khoảng khác hẳn nhau. Một bên đếm bằng năm, tháng, ngày trên tờ lịch. Một bên đếm bằng giây trên đồng hồ bấm giờ. Java có hai lớp cho hai việc: **`Period`** và **`Duration`**. Dùng nhầm thì hoặc lỗi, hoặc sai một ngày mà không ai hiểu vì sao.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt `Period` và `Duration`, chọn đúng trong từng tình huống
- [x] Tính tuổi, số ngày giữa hai mốc, số ngày còn lại
- [x] Tránh cái bẫy `getDays()` không phải là tổng số ngày
- [x] Đo thời gian chạy, đặt timeout, in "2 giờ 15 phút"
- [x] Kiểm tra hai lịch hẹn có trùng nhau không

**Bản đồ bài học:**

```mermaid
mindmap
  root((Khoảng thời gian))
    Period
      Năm tháng ngày
      Tính tuổi
      Theo lịch
    Duration
      Giây và nano giây
      Đo thời gian
      Timeout
    ChronoUnit
      Tổng số ngày
      Tổng số phút
    Bẫy
      getDays không phải tổng
      LocalDate không có giờ
    Ứng dụng
      Trùng lịch
      Đếm ngược
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh: `Period` là **đếm tờ lịch**, `Duration` là **đồng hồ bấm giờ**.
> 2. Khi dạy, hỏi: "một tháng là bao nhiêu ngày?". Em nói 30, em nói 31, em nói 28. Vì không ai trả lời chắc được nên **tháng không đổi ra giây được**, và vì vậy phải có hai lớp.
> 3. Cần "tổng cộng bao nhiêu ngày" thì đi thẳng tới `ChronoUnit.DAYS.between`. Đây là câu hỏi thường gặp nhất.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Ngày và giờ](./01-local-date-and-time.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Hai loại khoảng](#1-hai-loại-khoảng)
2. [Tổng cộng bao nhiêu ngày?](#2-tổng-cộng-bao-nhiêu-ngày)
3. [Dùng Duration](#3-dùng-duration)
4. [Hai lịch hẹn có trùng nhau không?](#4-hai-lịch-hẹn-có-trùng-nhau-không)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Ví dụ tổng hợp: thư viện tính tiền phạt](#6-ví-dụ-tổng-hợp-thư-viện-tính-tiền-phạt)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Chị Lan có hai việc trong ngày.

Buổi sáng, chị đưa con đi tiêm. Cô y tá hỏi: *"Bé mấy tháng tuổi rồi?"* Chị nhìn **tờ lịch**, lật từ ngày sinh tới hôm nay: *"Một năm, hai tháng, mười ngày"*. Không ai trả lời *"37.584.000 giây"*.

Buổi chiều chị nướng bánh. Công thức ghi *"nướng 45 phút"*. Chị cầm **đồng hồ bấm giờ**. Bắt đầu lúc mấy giờ, hôm nay thứ mấy, tháng này có 30 hay 31 ngày, không quan trọng. Chỉ cần đủ 45 phút.

Tối đó chồng chị hỏi: *"Hợp đồng thuê nhà còn bao nhiêu ngày?"* Chị trả lời: *"Hai tháng năm ngày"*. Chồng: *"Không, anh hỏi **tổng cộng** bao nhiêu ngày cơ?"* Chị phải đếm lại. "Năm ngày" trong câu "hai tháng năm ngày" **không phải** là câu trả lời.

- Tuổi của bé là **`Period`**: năm, tháng, ngày theo lịch.
- Thời gian nướng bánh là **`Duration`**: giây, phút, giờ.
- "Tổng cộng bao nhiêu ngày" là **`ChronoUnit.DAYS.between`**.

![Tuổi đếm bằng tờ lịch, nướng bánh đếm bằng đồng hồ bấm giờ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/date-time/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`Period`** | Khoảng tính theo năm, tháng, ngày | Đếm tờ lịch |
| **`Duration`** | Khoảng tính theo giây và nano giây | Đồng hồ bấm giờ |
| **`ChronoUnit`** | Đơn vị thời gian: `DAYS`, `HOURS`... dùng để đếm tổng | Cái thước, chọn vạch chia |
| **Timeout** | Chờ tối đa bao lâu | "Mười phút không thấy là về" |
| **TTL** | Time To Live, hạn dùng | Hạn sử dụng trên hộp sữa |
| **Nửa mở `[a, b)`** | Tính điểm đầu, không tính điểm cuối | Tiết học 7h tới 8h, 8h là tiết sau |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1 | Tính tuổi, đếm ngày, đo thời gian |
| **Lần hai** | 3.2, 4, 6 | Đặt timeout, in khoảng thời gian, kiểm tra trùng lịch |
| **Khi ôn phỏng vấn** | 5 | Trả lời câu hỏi vặn về `getDays`, đổi giờ mùa hè |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Hai loại khoảng

```java
import java.time.Duration;
import java.time.LocalDate;
import java.time.LocalTime;
import java.time.Period;

public class Main {
    public static void main(String[] args) {
        Period age = Period.between(LocalDate.of(2004, 11, 20), LocalDate.of(2026, 3, 15));
        System.out.println(age + " -> " + age.getYears() + " years " + age.getMonths() + " months " + age.getDays() + " days");

        Duration call = Duration.between(LocalTime.of(9, 50), LocalTime.of(11, 5, 30));
        System.out.println(call + " -> " + call.toMinutes() + " minutes in total");
        System.out.println(call.toHoursPart() + "h " + call.toMinutesPart() + "m " + call.toSecondsPart() + "s");
    }
}
```

**Kết quả:**

```text
P21Y3M23D -> 21 years 3 months 23 days
PT1H15M30S -> 75 minutes in total
1h 15m 30s
```

| | `Period` | `Duration` |
| :--- | :--- | :--- |
| Lưu | Năm, tháng, ngày (ba số riêng) | Tổng số giây và nano giây |
| Dùng với | `LocalDate` | `LocalTime`, `LocalDateTime`, `Instant` |
| In ra | `P21Y3M23D` | `PT1H15M30S` |
| Hợp với | Tuổi, thâm niên, hợp đồng | Cuộc gọi, timeout, tốc độ |

Chữ `P` là *period*, `T` là *time*. Đây là dạng chuẩn ISO 8601, đọc lại được bằng `Duration.parse("PT1H15M30S")`.

![Period giữ ba ngăn năm, tháng, ngày. Duration giữ một con số giây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/date-time/02-two-kinds.png)

---

## 2. Tổng cộng bao nhiêu ngày?

```java
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.Period;
import java.time.temporal.ChronoUnit;

public class Main {
    public static void main(String[] args) {
        LocalDate from = LocalDate.of(2026, 1, 10);
        LocalDate to = LocalDate.of(2026, 3, 15);
        System.out.println("getDays: " + Period.between(from, to).getDays());        // SAI nếu cần tổng
        System.out.println("total:   " + ChronoUnit.DAYS.between(from, to));         // ĐÚNG
        System.out.println(ChronoUnit.MONTHS.between(from, to) + " full months, "
                + ChronoUnit.WEEKS.between(from, to) + " full weeks");
        System.out.println(ChronoUnit.DAYS.between(to, from));                       // ngược chiều: âm

        LocalDateTime a = LocalDateTime.of(2026, 3, 14, 23, 0);
        LocalDateTime b = LocalDateTime.of(2026, 3, 15, 1, 0);
        System.out.println(ChronoUnit.DAYS.between(a, b) + " " + ChronoUnit.DAYS.between(a.toLocalDate(), b.toLocalDate()));
    }
}
```

**Kết quả:**

```text
getDays: 5
total:   64
2 full months, 9 full weeks
-64
0 1
```

![Hai tháng năm ngày: getDays chỉ trả về ngăn "ngày" là 5, còn tổng là 64](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/date-time/02-get-days.png)

- `Period.getDays()` chỉ là **ngăn "ngày"**, không phải tổng. Đây là lỗi phổ biến nhất của cả gói `java.time`.
- `ChronoUnit.X.between` đếm số đơn vị **trọn vẹn**, phần dư bị bỏ.
- Dòng cuối: từ 23 giờ hôm nay tới 1 giờ sáng mai chỉ là hai tiếng, nên theo đồng hồ là **0** ngày trọn. Theo tờ lịch thì đã qua **1** ngày. Muốn hỏi kiểu nào thì phải nói rõ.

---

## 3. Dùng Duration

### 3.1. Đo thời gian chạy

```java
import java.time.Duration;
import java.time.Instant;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        long start = System.nanoTime();                                // cho phép đo
        Thread.sleep(120);
        Duration took = Duration.ofNanos(System.nanoTime() - start);
        System.out.println(took.toMillis() >= 120);

        Instant from = Instant.now();                                  // cho nhật ký: biết cả thời điểm
        Thread.sleep(50);
        System.out.println(Duration.between(from, Instant.now()).compareTo(Duration.ofMillis(45)) > 0);
    }
}
```

**Kết quả:**

```text
true
true
```

Đo khoảng thời gian thì dùng `System.nanoTime()`. Đồng hồ hệ thống (`Instant.now()`, `currentTimeMillis`) có thể bị **chỉnh lại** giữa chừng khi máy đồng bộ giờ, và khi đó khoảng đo ra có thể âm.

### 3.2. Timeout, hạn dùng, và in cho người đọc

```java
import java.time.Duration;
import java.time.LocalDateTime;

public class Main {
    static String human(Duration d) {
        if (d.isNegative()) {
            return human(d.negated()) + " trước";
        }
        StringBuilder sb = new StringBuilder();
        if (d.toDays() > 0) {
            sb.append(d.toDays()).append(" ngày ");
        }
        if (d.toHoursPart() > 0) {
            sb.append(d.toHoursPart()).append(" giờ ");
        }
        if (d.toMinutesPart() > 0 || sb.isEmpty()) {
            sb.append(d.toMinutesPart()).append(" phút");
        }
        return sb.toString().strip();
    }

    public static void main(String[] args) {
        Duration ttl = Duration.ofMinutes(90);
        LocalDateTime created = LocalDateTime.of(2026, 3, 15, 8, 0);
        LocalDateTime now = LocalDateTime.of(2026, 3, 15, 9, 45);
        System.out.println("expired: " + now.isAfter(created.plus(ttl)));
        System.out.println(human(Duration.ofMinutes(1575)));
        System.out.println(human(Duration.ofSeconds(20)));
        System.out.println(human(Duration.between(now, created)));
        System.out.println(ttl.multipliedBy(2) + " " + ttl.plusSeconds(30) + " " + ttl.dividedBy(Duration.ofMinutes(20)));
    }
}
```

**Kết quả:**

```text
expired: true
1 ngày 2 giờ 15 phút
0 phút
1 giờ 45 phút trước
PT3H PT1H30M30S 4
```

Các phương thức `to...Part()` (Java 9) lấy đúng **phần** giờ, phần phút sau khi đã trừ đơn vị lớn hơn. `toMinutes()` thì là **tổng**.

Nhiều thư viện nhận thẳng `Duration`: `HttpClient.connectTimeout(Duration.ofSeconds(5))`, cache, và file cấu hình Spring Boot viết được `timeout: 5s`. Hơn hẳn `int timeout = 5000`: năm nghìn **gì**?

---

## 4. Hai lịch hẹn có trùng nhau không?

Bài toán có trong mọi ứng dụng đặt phòng, đặt sân, đặt lịch khám. Người mới thường viết bốn nhánh `if`. Chỉ cần một dòng:

> **Trùng khi:** A bắt đầu **trước khi** B kết thúc, **và** B bắt đầu **trước khi** A kết thúc.

```java
import java.time.LocalTime;

public class Main {
    record Slot(LocalTime start, LocalTime end) {
        Slot {
            if (!start.isBefore(end)) {
                throw new IllegalArgumentException("start must be before end");
            }
        }

        boolean overlaps(Slot o) {
            return start.isBefore(o.end) && o.start.isBefore(end);
        }

        static Slot of(String a, String b) {
            return new Slot(LocalTime.parse(a), LocalTime.parse(b));
        }
    }

    public static void main(String[] args) {
        Slot booked = Slot.of("09:00", "10:30");
        for (Slot s : new Slot[]{Slot.of("08:00", "09:30"), Slot.of("09:30", "10:00"), Slot.of("08:00", "12:00"),
                Slot.of("10:30", "11:00"), Slot.of("07:00", "09:00")}) {
            System.out.println(s.start() + "-" + s.end() + " " + (booked.overlaps(s) ? "overlaps" : "free"));
        }
    }
}
```

**Kết quả:**

```text
08:00-09:30 overlaps
09:30-10:00 overlaps
08:00-12:00 overlaps
10:30-11:00 free
07:00-09:00 free
```

![Năm trường hợp của hai khoảng thời gian, hai trường hợp chạm đầu đuôi thì không trùng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/date-time/02-overlap.png)

Khoảng thời gian nên hiểu theo kiểu **nửa mở**: gồm giờ bắt đầu, không gồm giờ kết thúc. Nhờ vậy lịch 9:00 tới 10:30 và lịch 10:30 tới 11:00 nằm **sát nhau** mà không trùng.

Trong SQL cũng là đúng điều kiện đó: `WHERE start_time < :end AND end_time > :start`.

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Duration.between với LocalDate thì sao?

Ném `UnsupportedTemporalTypeException`. `LocalDate` không có giờ nên không đo bằng giây được. Dùng `ChronoUnit.DAYS.between`, hoặc đổi sang `atStartOfDay()`.

### 5.2. Period.ofMonths(1) và Period.ofDays(30) có bằng nhau không?

Không. `equals` so ba ngăn riêng. Và cộng vào ngày cũng ra kết quả khác nhau. `Period.ofDays(45)` không tự đổi thành "1 tháng 15 ngày".

### 5.3. Một ngày có luôn là 24 giờ không?

Ở Việt Nam thì có. Ở nơi có **giờ mùa hè**, có ngày 23 giờ và ngày 25 giờ. `Period.ofDays(1)` là "ngày mai cùng giờ này", `Duration.ofDays(1)` là "đúng 24 giờ nữa". Hai cái khác nhau vào hôm đổi giờ, xem [bài 3](./03-time-zones.md).

### 5.4. Tính tuổi thế nào cho đúng?

`Period.between(birth, today).getYears()`. Đừng lấy số ngày chia 365 (sai vì năm nhuận), cũng đừng lấy năm trừ năm (sai khi chưa tới sinh nhật).

---

## 6. Ví dụ tổng hợp: thư viện tính tiền phạt

Mượn sách tối đa 14 ngày, trễ thì phạt 2.000 đồng mỗi ngày, tối đa 50.000. Kèm nhắc nhở.

```java
import java.time.LocalDate;
import java.time.Period;
import java.time.temporal.ChronoUnit;
import java.util.List;

record Loan(String book, LocalDate borrowed) {
    private static final Period MAX = Period.ofDays(14);
    private static final int FINE_PER_DAY = 2_000;
    private static final int MAX_FINE = 50_000;

    LocalDate due() {
        return borrowed.plus(MAX);
    }

    long lateDays(LocalDate today) {
        return Math.max(0, ChronoUnit.DAYS.between(due(), today));       // tổng số ngày, không phải getDays
    }

    long fine(LocalDate today) {
        return Math.min(MAX_FINE, lateDays(today) * FINE_PER_DAY);
    }

    String message(LocalDate today) {
        long left = ChronoUnit.DAYS.between(today, due());
        if (left < 0) {
            return "trễ " + lateDays(today) + " ngày, phạt " + fine(today);
        }
        if (left == 0) {
            return "HẠN TRẢ HÔM NAY";
        }
        return left <= 3 ? "sắp tới hạn, còn " + left + " ngày" : "còn " + left + " ngày";
    }
}

public class Main {
    public static void main(String[] args) {
        LocalDate today = LocalDate.of(2026, 3, 20);
        for (Loan l : List.of(
                new Loan("Java", LocalDate.of(2026, 3, 15)),
                new Loan("SQL", LocalDate.of(2026, 3, 8)),
                new Loan("Docker", LocalDate.of(2026, 3, 6)),
                new Loan("Spring", LocalDate.of(2026, 3, 1)),
                new Loan("English", LocalDate.of(2026, 1, 1)))) {
            System.out.println(l.book() + " (" + l.due() + "): " + l.message(today));
        }
    }
}
```

**Kết quả:**

```text
Java (2026-03-29): còn 9 ngày
SQL (2026-03-22): sắp tới hạn, còn 2 ngày
Docker (2026-03-20): HẠN TRẢ HÔM NAY
Spring (2026-03-15): trễ 5 ngày, phạt 10000
English (2026-01-15): trễ 64 ngày, phạt 50000
```

Nếu dùng `Period.between(due, today).getDays()` cho cuốn English thì ra 5 ngày, vì "2 tháng 5 ngày". Người mượn trễ hơn hai tháng mà chỉ bị phạt 10.000 đồng.

---

## 7. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Đủ mười tám tuổi chưa?

```java
import java.time.LocalDate;
import java.time.Period;

public class Main {
    static boolean adult(LocalDate birth, LocalDate today) {
        return Period.between(birth, today).getYears() >= 18;
    }

    public static void main(String[] args) {
        LocalDate birth = LocalDate.of(2008, 3, 16);
        System.out.println(adult(birth, LocalDate.of(2026, 3, 15)) + " " + adult(birth, LocalDate.of(2026, 3, 16)));
        System.out.println(2026 - birth.getYear());
    }
}
```

**Kết quả:**

```text
false true
18
```

Hôm trước sinh nhật vẫn là 17. Lấy năm trừ năm thì ra 18 từ đầu tháng Giêng.

### 7.2. Duration với LocalDate

```java
import java.time.Duration;
import java.time.LocalDate;
import java.time.temporal.UnsupportedTemporalTypeException;

public class Main {
    public static void main(String[] args) {
        LocalDate a = LocalDate.of(2026, 3, 1);
        try {
            System.out.println(Duration.between(a, a.plusDays(1)));
        } catch (UnsupportedTemporalTypeException e) {
            System.out.println("LocalDate has no seconds");
        }
        System.out.println(Duration.between(a.atStartOfDay(), a.plusDays(1).atStartOfDay()));
    }
}
```

**Kết quả:**

```text
LocalDate has no seconds
PT24H
```

### 7.3. Phần hay tổng

```java
import java.time.Duration;

public class Main {
    public static void main(String[] args) {
        Duration d = Duration.ofMinutes(135);
        System.out.println(d.toHours() + " " + d.toMinutes() + " " + d.toMinutesPart());
        System.out.println(Duration.ofHours(24).equals(Duration.ofDays(1)));
    }
}
```

**Kết quả:**

```text
2 135 15
true
```

---

## 8. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `Period.between(a, b).getDays()` để lấy tổng | Chỉ là phần lẻ. `ChronoUnit.DAYS.between` |
| 2 | Tính tuổi bằng số ngày chia 365 | Lệch vì năm nhuận. `Period.getYears` |
| 3 | Tính tuổi bằng năm trừ năm | Sai khi chưa tới sinh nhật |
| 4 | `Duration.between` với `LocalDate` | Ném lỗi |
| 5 | `int timeout = 30` không ghi đơn vị | Giây hay mili giây? Dùng `Duration` |
| 6 | Đo thời gian chạy bằng `LocalDateTime.now()` | Bị ảnh hưởng khi chỉnh giờ. `System.nanoTime` |
| 7 | Kiểm tra trùng lịch bằng nhiều `if` | Dễ sót trường hợp bao trùm. Dùng một điều kiện ở mục 4 |
| 8 | In `d.toMinutes()` sau `d.toHours()` | "2 giờ 135 phút". Dùng `toMinutesPart` |

---

## 9. Tóm tắt nhanh

> [!NOTE]
> - **`Period`**: năm, tháng, ngày. **`Duration`**: giây. Không đổi qua lại được.
> - Tổng số ngày: **`ChronoUnit.DAYS.between(a, b)`**.
> - Tuổi: `Period.between(birth, today).getYears()`.
> - `toMinutes()` là tổng, `toMinutesPart()` là phần.
> - Đo tốc độ: `System.nanoTime()`.
> - Trùng lịch: `a.start < b.end && b.start < a.end`, khoảng nửa mở.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Đếm ngược tới Tết

Từ 15/3/2026 tới Tết Nguyên đán 6/2/2027 còn tổng cộng bao nhiêu ngày? Và là mấy tháng mấy ngày?

**Kết quả cần in ra:**

```text
328 days
10 months 22 days
```

<details>
<summary><b>Gợi ý</b></summary>

Câu đầu dùng `ChronoUnit`, câu sau dùng `Period`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.LocalDate;
import java.time.Period;
import java.time.temporal.ChronoUnit;

public class Main {
    public static void main(String[] args) {
        LocalDate today = LocalDate.of(2026, 3, 15);
        LocalDate tet = LocalDate.of(2027, 2, 6);
        System.out.println(ChronoUnit.DAYS.between(today, tet) + " days");
        Period p = Period.between(today, tet);
        System.out.println(p.toTotalMonths() + " months " + p.getDays() + " days");
    }
}
```

</details>

### 10.2. Vừa: Tổng giờ làm

Cho danh sách ca làm `"08:00-12:00"`, `"13:30-17:45"`, `"22:00-02:00"` (qua nửa đêm). Tính tổng thời gian.

**Kết quả cần in ra:**

```text
12h15m
```

<details>
<summary><b>Gợi ý</b></summary>

`Duration.between` ra số âm khi ca qua nửa đêm. Âm thì cộng thêm 24 giờ.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.Duration;
import java.time.LocalTime;
import java.util.List;

public class Main {
    static Duration shift(String text) {
        String[] p = text.split("-");
        Duration d = Duration.between(LocalTime.parse(p[0]), LocalTime.parse(p[1]));
        return d.isNegative() ? d.plusDays(1) : d;
    }

    public static void main(String[] args) {
        Duration total = List.of("08:00-12:00", "13:30-17:45", "22:00-02:00").stream()
                .map(Main::shift)
                .reduce(Duration.ZERO, Duration::plus);
        System.out.println(total.toHours() + "h" + total.toMinutesPart() + "m");
    }
}
```

</details>

### 10.3. Khó: Gộp lịch bận

Cho các khoảng bận, có thể chồng lên nhau, hãy gộp lại rồi in ra những khoảng **rảnh** trong giờ làm 8:00 tới 17:00.

**Kết quả cần in ra** cho bận 9:00-10:00, 9:30-11:00, 14:00-15:00, 11:00-11:30:

```text
[08:00-09:00, 11:30-14:00, 15:00-17:00]
```

<details>
<summary><b>Gợi ý</b></summary>

Sắp theo giờ bắt đầu. Giữ một con trỏ `free` là lúc bắt đầu rảnh. Gặp khoảng bận bắt đầu sau `free` thì có một khoảng rảnh ở giữa. Rồi dời `free` tới giờ kết thúc, nếu nó muộn hơn.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.LocalTime;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {
    record Slot(LocalTime start, LocalTime end) {
        static Slot of(String a, String b) {
            return new Slot(LocalTime.parse(a), LocalTime.parse(b));
        }

        @Override
        public String toString() {
            return start + "-" + end;
        }
    }

    static List<Slot> free(List<Slot> busy, LocalTime open, LocalTime close) {
        List<Slot> result = new ArrayList<>();
        LocalTime free = open;
        for (Slot b : busy.stream().sorted(Comparator.comparing(Slot::start)).toList()) {
            if (b.start().isAfter(free)) {
                result.add(new Slot(free, b.start()));
            }
            if (b.end().isAfter(free)) {
                free = b.end();
            }
        }
        if (free.isBefore(close)) {
            result.add(new Slot(free, close));
        }
        return result;
    }

    public static void main(String[] args) {
        List<Slot> busy = List.of(Slot.of("09:00", "10:00"), Slot.of("09:30", "11:00"),
                Slot.of("14:00", "15:00"), Slot.of("11:00", "11:30"));
        System.out.println(free(busy, LocalTime.of(8, 0), LocalTime.of(17, 0)));
    }
}
```

Đây là lõi của chức năng "tìm giờ họp chung" trong Google Calendar. Cũng là họ hàng với bài LeetCode 56 (Merge Intervals).

</details>

---

## 11. Câu hỏi ôn tập

### Hai loại khoảng

<details>
<summary><b>Câu 1:</b> <code>Period</code> và <code>Duration</code> khác nhau thế nào?</summary>

`Period` tính bằng năm, tháng, ngày theo lịch. `Duration` tính bằng giây và nano giây.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao Java cần hai lớp?</summary>

Một tháng có thể là 28 tới 31 ngày, không đổi ra giây cố định được. Khoảng theo lịch và khoảng theo đồng hồ là hai thứ khác nhau.

</details>

<details>
<summary><b>Câu 3:</b> Tính tuổi dùng lớp nào?</summary>

`Period.between(birth, today).getYears()`. Nó biết xét đã tới sinh nhật hay chưa.

</details>

<details>
<summary><b>Câu 4:</b> Thời lượng cuộc gọi dùng lớp nào?</summary>

`Duration`, vì cần giờ, phút, giây chính xác.

</details>

<details>
<summary><b>Câu 5:</b> <code>PT1H15M30S</code> nghĩa là gì?</summary>

Khoảng 1 giờ 15 phút 30 giây, viết theo chuẩn ISO 8601.

</details>

<details>
<summary><b>Câu 6:</b> <code>P1Y2M10D</code> là của lớp nào?</summary>

`Period`: 1 năm 2 tháng 10 ngày.

</details>

### Đếm tổng

<details>
<summary><b>Câu 7:</b> <code>Period.between(10/1, 15/3).getDays()</code> ra mấy?</summary>

5, vì khoảng đó là "2 tháng 5 ngày". Nó chỉ trả về ngăn ngày.

</details>

<details>
<summary><b>Câu 8:</b> Muốn tổng số ngày thì viết gì?</summary>

`ChronoUnit.DAYS.between(a, b)`.

</details>

<details>
<summary><b>Câu 9:</b> <code>ChronoUnit.DAYS.between(b, a)</code> khi <code>b</code> sau <code>a</code> thì sao?</summary>

Ra số âm. Tham số thứ nhất là điểm bắt đầu.

</details>

<details>
<summary><b>Câu 10:</b> Từ 23:00 hôm nay tới 1:00 sáng mai là mấy ngày theo <code>ChronoUnit.DAYS</code> trên <code>LocalDateTime</code>?</summary>

0, vì chưa đủ 24 giờ. Muốn đếm theo tờ lịch thì đổi sang `LocalDate` trước.

</details>

<details>
<summary><b>Câu 11:</b> <code>ChronoUnit.MONTHS.between</code> đếm thế nào?</summary>

Đếm số tháng trọn vẹn, phần dư bị bỏ.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao không tính tuổi bằng số ngày chia 365?</summary>

Có năm nhuận nên lệch dần, sai đúng quanh ngày sinh nhật.

</details>

### Duration

<details>
<summary><b>Câu 13:</b> <code>toMinutes()</code> và <code>toMinutesPart()</code> khác nhau thế nào?</summary>

Với 2 giờ 15 phút, `toMinutes()` là 135 (tổng), `toMinutesPart()` là 15 (phần còn lại sau giờ).

</details>

<details>
<summary><b>Câu 14:</b> Đo thời gian chạy nên dùng gì?</summary>

`System.nanoTime()`. Đồng hồ hệ thống có thể bị chỉnh giữa chừng làm kết quả sai, thậm chí âm.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao dùng <code>Duration</code> cho timeout tốt hơn <code>int</code>?</summary>

Nhìn là biết đơn vị. `int timeout = 5000` không cho biết là giây hay mili giây.

</details>

<details>
<summary><b>Câu 16:</b> <code>Duration.between</code> với hai <code>LocalDate</code> thì sao?</summary>

Ném lỗi vì `LocalDate` không có giờ. Dùng `ChronoUnit.DAYS` hoặc `atStartOfDay()`.

</details>

<details>
<summary><b>Câu 17:</b> Cộng nhiều <code>Duration</code> trong stream thế nào?</summary>

`reduce(Duration.ZERO, Duration::plus)`.

</details>

<details>
<summary><b>Câu 18:</b> Ca làm 22:00 tới 02:00 thì <code>Duration.between</code> ra gì?</summary>

Âm 20 giờ. Phải cộng thêm 24 giờ khi ca qua nửa đêm.

</details>

<details>
<summary><b>Câu 19:</b> <code>Duration.ofHours(24).equals(Duration.ofDays(1))</code> ra gì?</summary>

`true`. `Duration` coi một ngày đúng bằng 24 giờ.

</details>

### Trùng lịch

<details>
<summary><b>Câu 20:</b> Điều kiện hai khoảng thời gian trùng nhau?</summary>

`a.start < b.end && b.start < a.end`.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao dùng khoảng nửa mở?</summary>

Để hai lịch nối tiếp nhau như 9:00-10:00 và 10:00-11:00 không bị coi là trùng.

</details>

<details>
<summary><b>Câu 22:</b> Trường hợp nào người mới hay quên khi viết nhiều <code>if</code>?</summary>

Khoảng này bao trùm hẳn khoảng kia.

</details>

<details>
<summary><b>Câu 23:</b> Viết điều kiện đó trong SQL thế nào?</summary>

`WHERE start_time < :end AND end_time > :start`.

</details>

<details>
<summary><b>Câu 24:</b> Kiểm tra bằng <code>SELECT</code> rồi <code>INSERT</code> có đủ để chống đặt trùng không?</summary>

Không. Hai người cùng lúc vẫn lọt. Cần khóa hoặc ràng buộc trong database.

</details>

### Chi tiết

<details>
<summary><b>Câu 25:</b> <code>Period.ofMonths(1)</code> có bằng <code>Period.ofDays(30)</code> không?</summary>

Không. Ba ngăn được so riêng, và cộng vào ngày cũng cho kết quả khác.

</details>

<details>
<summary><b>Câu 26:</b> <code>Period.ofDays(1)</code> và <code>Duration.ofDays(1)</code> khác nhau khi nào?</summary>

Ở nơi có giờ mùa hè, vào hôm đổi giờ: một bên là "ngày mai cùng giờ", một bên là đúng 24 giờ.

</details>

<details>
<summary><b>Câu 27:</b> Spring Boot cho viết khoảng thời gian trong cấu hình thế nào?</summary>

Viết `5s`, `10m`, `PT30S`, và hứng bằng thuộc tính kiểu `Duration`.

</details>

<details>
<summary><b>Câu 28:</b> TTL là gì?</summary>

Time To Live, hạn dùng của một dữ liệu, như token 15 phút hay cache 10 phút.

</details>

<details>
<summary><b>Câu 29:</b> Kiểm tra một token đã hết hạn chưa thế nào?</summary>

`now.isAfter(created.plus(ttl))`, với `now` và `created` là `Instant`.

</details>

<details>
<summary><b>Câu 30:</b> Tính tiền phạt trễ hạn mà dùng <code>getDays()</code> thì hậu quả gì?</summary>

Người trễ 2 tháng 5 ngày chỉ bị tính 5 ngày.

</details>

---

| [« Bài 1: Ngày và giờ](./01-local-date-and-time.md) | [Về đầu trang](#bài-2-khoảng-thời-gian-period--duration) | [Bài 3: Múi giờ »](./03-time-zones.md) |
| :--- | :---: | ---: |
