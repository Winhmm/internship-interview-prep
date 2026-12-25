# Bài 1: Ngày và giờ (LocalDate, LocalTime, LocalDateTime)

> **Java Core · Ngày giờ · Bài 1/3**
>
> Hạn nộp bài là ngày mấy? Đơn hàng đặt được bao lâu rồi? Khách sinh 29/2 thì năm nay mừng sinh nhật hôm nào? Ngày giờ có mặt trong **mọi** ứng dụng, và cũng là nơi sinh ra nhiều lỗi ngớ ngẩn nhất. Từ Java 8, gói `java.time` làm cho việc này dễ hẳn. Bài này dạy phần dùng hằng ngày: tạo, đọc, tính tới tính lui, so sánh, in ra và đọc vào.

**Sau bài này bạn sẽ nắm được:**

- [x] Chọn đúng giữa `LocalDate`, `LocalTime`, `LocalDateTime`
- [x] Cộng trừ ngày tháng, hiểu chuyện cuối tháng và năm nhuận
- [x] So sánh, tìm "thứ hai tuần sau", "ngày cuối tháng"
- [x] In ra kiểu Việt Nam và đọc chữ thành ngày
- [x] Tránh những lỗi kinh điển: quên gán lại, nhầm `YYYY` với `yyyy`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Ngày giờ))
    Ba lớp
      LocalDate
      LocalTime
      LocalDateTime
    Tính toán
      plusDays
      withDayOfMonth
      TemporalAdjusters
    So sánh
      isBefore
      isAfter
      equals
    Chữ và ngày
      ISO 8601
      DateTimeFormatter
      parse
    Tính chất
      Bất biến
      Không có múi giờ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tờ lịch treo tường** và **đồng hồ treo tường**. `LocalDate` là tờ lịch, `LocalTime` là đồng hồ, `LocalDateTime` là chụp cả hai trong một tấm ảnh. Không cái nào ghi **bạn đang ở nước nào**.
> 2. Khi dạy, cho học sinh tính tay "31/1 cộng một tháng là ngày mấy?" trước khi chạy code. Tranh cãi xong thì xem Java trả lời.
> 3. Tra tài liệu bằng cách gõ `LocalDate.now().` rồi xem IDE gợi ý. Tên phương thức rất có quy luật: `plus`, `minus`, `with`, `get`, `is`, `to`.

> [!NOTE]
> **Kiến thức cần có trước:** [Lớp và đối tượng](../oop/01-class-and-object.md), [Chuỗi](../strings/01-string-basics.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. Ví dụ dùng ngày cố định thay cho `now()` để kết quả luôn giống nhau.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Ba lớp](#1-ba-lớp)
2. [Tính toán](#2-tính-toán)
3. [So sánh](#3-so-sánh)
4. [Ngày và chữ](#4-ngày-và-chữ)
5. [Lớp cũ: Date và Calendar](#5-lớp-cũ-date-và-calendar)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Ví dụ tổng hợp: lịch trả góp](#7-ví-dụ-tổng-hợp-lịch-trả-góp)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm bà Năm cho thuê truyện. Trên tường có **tờ lịch** và **cái đồng hồ**.

Khách thuê truyện, bà nhìn lịch, ghi: *"Trả ngày 15 tháng 3"*. Giờ thì bà không ghi, vì trả lúc nào trong ngày cũng được. Quán mở cửa **7 giờ sáng**, ngày nào cũng vậy, nên tấm bảng ngoài cửa chỉ ghi giờ, không ghi ngày. Còn hẹn thợ sửa máy lạnh thì phải ghi **cả ngày lẫn giờ**.

Hồi trước bà xài một cuốn lịch cũ kỳ quặc: **tháng Giêng ghi là tháng 0**, năm thì phải trừ đi 1900, và ai mượn xem cũng **viết đè lên được**. Tháng nào cũng có chuyện cãi nhau.

Một hôm có khách thuê ngày 31 tháng 1, thời hạn một tháng. Trả ngày 31 tháng 2 à? Làm gì có. Bà nghĩ một lúc rồi ghi: *"ngày **cuối** tháng 2"*.

- Chỉ ngày: **`LocalDate`**. Chỉ giờ: **`LocalTime`**. Cả hai: **`LocalDateTime`**.
- Cuốn lịch cũ là **`java.util.Date`** và `Calendar`.
- Không ai viết đè lên được là **bất biến**.
- "Cuối tháng 2" đúng là cách Java làm khi `plusMonths(1)`.

![Tờ lịch, đồng hồ, và tờ giấy hẹn ghi cả hai](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/date-time/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`LocalDate`** | Ngày, tháng, năm. Không có giờ | Tờ lịch |
| **`LocalTime`** | Giờ, phút, giây. Không có ngày | Đồng hồ treo tường |
| **`LocalDateTime`** | Cả hai, vẫn không có múi giờ | Giấy hẹn |
| **Bất biến** | Tính toán trả về đối tượng mới, cái cũ không đổi | Lịch in sẵn, không ai tẩy được |
| **ISO 8601** | Chuẩn quốc tế: `2026-03-15T07:30:00` | Cách ghi mà nước nào cũng hiểu |
| **Formatter** | Khuôn để in ra và đọc vào | Mẫu đơn có ô ngày, ô tháng |
| **Parse** | Đọc chữ thành ngày giờ | Đọc tờ giấy hẹn |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3, 4.1 | Tạo, cộng trừ, so sánh, in ngày kiểu Việt Nam |
| **Lần hai** | 2.2, 4.2, 7 | Xử lý lịch hẹn, hạn chót, đọc ngày từ người dùng |
| **Khi ôn phỏng vấn** | 5, 6 | Trả lời câu hỏi về `Date` cũ, `YYYY`, năm nhuận |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Ba lớp

```java
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.Month;

public class Main {
    public static void main(String[] args) {
        LocalDate due = LocalDate.of(2026, 3, 15);                 // tháng 3 là 3, không phải 2
        LocalDate same = LocalDate.of(2026, Month.MARCH, 15);
        LocalTime open = LocalTime.of(7, 30);
        LocalDateTime meeting = LocalDateTime.of(due, open);       // ghép hai cái
        System.out.println(due + " | " + open + " | " + meeting);
        System.out.println(due.equals(same));

        System.out.println(due.getYear() + " " + due.getMonthValue() + " " + due.getDayOfMonth());
        System.out.println(due.getDayOfWeek() + " " + due.lengthOfMonth() + " " + due.isLeapYear());
        System.out.println(meeting.toLocalDate() + " " + meeting.toLocalTime());
        System.out.println(LocalDate.now().getYear() >= 2026);     // hôm nay
    }
}
```

**Kết quả:**

```text
2026-03-15 | 07:30 | 2026-03-15T07:30
true
2026 3 15
SUNDAY 31 false
2026-03-15 07:30
true
```

| Cần lưu | Chọn |
| :--- | :--- |
| Ngày sinh, hạn nộp, ngày lễ | `LocalDate` |
| Giờ mở cửa, giờ báo thức hằng ngày | `LocalTime` |
| Lịch hẹn tại một nơi: "9 giờ sáng 20/5, phòng 302" | `LocalDateTime` |
| **Thời điểm việc gì đó xảy ra**: đặt hàng, đăng nhập | `Instant`, xem [bài 3](./03-time-zones.md) |

Dòng cuối rất quan trọng. `LocalDateTime` **không biết mình ở múi giờ nào**: "9 giờ" ở Hà Nội và "9 giờ" ở Paris cách nhau sáu tiếng (năm tiếng vào mùa hè).

---

## 2. Tính toán

### 2.1. Cộng trừ, và nhớ gán lại

```java
import java.time.LocalDate;
import java.time.LocalTime;

public class Main {
    public static void main(String[] args) {
        LocalDate d = LocalDate.of(2026, 1, 31);
        d.plusDays(1);                                             // quên gán: mất
        System.out.println(d);
        System.out.println(d.plusDays(1) + " " + d.minusWeeks(2) + " " + d.plusYears(1));
        System.out.println(d.plusMonths(1));                       // 31/2 không có: lùi về ngày cuối tháng
        System.out.println(d.plusMonths(1).plusMonths(1));         // không quay lại được ngày 31!
        System.out.println(d.plusMonths(2));
        System.out.println(LocalTime.of(23, 30).plusHours(2));     // quay vòng qua nửa đêm
        System.out.println(LocalDate.of(2024, 2, 29).plusYears(1));
    }
}
```

**Kết quả:**

```text
2026-01-31
2026-02-01 2026-01-17 2027-01-31
2026-02-28
2026-03-28
2026-03-31
01:30
2025-02-28
```

![31 tháng 1 cộng một tháng ra 28 tháng 2, cộng tiếp ra 28 tháng 3, còn cộng thẳng hai tháng ra 31 tháng 3](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/date-time/01-plus-months.png)

Hai điều phải nhớ:

- **Bất biến** như `String`: `d.plusDays(1);` không gán lại thì mất.
- Cộng tháng gặp ngày không tồn tại thì **lùi về cuối tháng**. Vì vậy tính các kỳ trả góp phải cộng từ **ngày gốc**: `start.plusMonths(1)`, `start.plusMonths(2)`..., đừng cộng dồn từ kỳ trước.

### 2.2. "Thứ hai tuần sau", "ngày cuối tháng"

```java
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.temporal.TemporalAdjusters;

public class Main {
    public static void main(String[] args) {
        LocalDate d = LocalDate.of(2026, 3, 18);                    // thứ tư
        System.out.println(d.with(TemporalAdjusters.next(DayOfWeek.MONDAY)));
        System.out.println(d.with(TemporalAdjusters.previousOrSame(DayOfWeek.MONDAY)));   // đầu tuần này
        System.out.println(d.with(TemporalAdjusters.firstDayOfMonth()));
        System.out.println(d.with(TemporalAdjusters.lastDayOfMonth()));
        System.out.println(d.with(TemporalAdjusters.firstInMonth(DayOfWeek.FRIDAY)));     // thứ sáu đầu tháng
        System.out.println(d.withDayOfMonth(1).withMonth(12));
    }
}
```

**Kết quả:**

```text
2026-03-23
2026-03-16
2026-03-01
2026-03-31
2026-03-06
2026-12-01
```

`with...` là "giữ nguyên, thay đúng phần này". `TemporalAdjusters` có sẵn gần hết những câu hỏi bạn cần.

---

## 3. So sánh

```java
import java.time.LocalDate;
import java.util.List;

public class Main {
    static boolean isOpen(LocalDate day, LocalDate from, LocalDate to) {
        return !day.isBefore(from) && !day.isAfter(to);            // gồm cả hai đầu
    }

    public static void main(String[] args) {
        LocalDate a = LocalDate.of(2026, 3, 1);
        LocalDate b = LocalDate.of(2026, 3, 31);
        System.out.println(a.isBefore(b) + " " + a.isAfter(b) + " " + a.isEqual(LocalDate.parse("2026-03-01")));
        System.out.println(isOpen(LocalDate.of(2026, 3, 31), a, b));
        System.out.println(List.of(b, a).stream().sorted().toList());      // có Comparable sẵn
    }
}
```

**Kết quả:**

```text
true false true
true
[2026-03-01, 2026-03-31]
```

Không dùng `<`, `>` hay `==` với đối tượng. "Trong khoảng, gồm cả hai đầu" viết là **không trước** đầu này **và không sau** đầu kia.

---

## 4. Ngày và chữ

### 4.1. In ra

```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.FormatStyle;
import java.util.Locale;

public class Main {
    public static void main(String[] args) {
        LocalDateTime t = LocalDateTime.of(2026, 3, 5, 14, 7, 9);
        System.out.println(t);                                                       // ISO 8601
        System.out.println(t.format(DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm")));
        System.out.println(t.format(DateTimeFormatter.ofPattern("d/M/yy h:mm a", Locale.US)));
        Locale vi = Locale.of("vi", "VN");
        System.out.println(t.format(DateTimeFormatter.ofPattern("EEEE, 'ngày' d 'tháng' M 'năm' yyyy", vi)));
        System.out.println(t.toLocalDate().format(DateTimeFormatter.ofLocalizedDate(FormatStyle.LONG).withLocale(vi)));
    }
}
```

**Kết quả:**

```text
2026-03-05T14:07:09
05/03/2026 14:07
5/3/26 2:07 PM
Thứ Năm, ngày 5 tháng 3 năm 2026
5 tháng 3, 2026
```

![Bảng chữ cái của khuôn định dạng: dd ngày, MM tháng, yyyy năm, HH giờ 24, mm phút](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/date-time/01-pattern.png)

| Ký hiệu | Nghĩa | Hay nhầm với |
| :---: | :--- | :--- |
| `dd` | Ngày trong tháng, hai chữ số | `DD`: ngày thứ mấy trong **năm** |
| `MM` | **Tháng** | `mm`: **phút** |
| `yyyy` | Năm | `YYYY`: năm theo **tuần**, xem mục 6.2 |
| `HH` | Giờ, 0 tới 23 | `hh`: giờ 1 tới 12, phải kèm `a` |
| `EEEE` | Thứ, đầy đủ | |
| `'ngày'` | Chữ giữ nguyên, đặt trong nháy đơn | |

`Locale.of("vi", "VN")` có từ Java 19. Dự án dùng Java 17 trở xuống thì viết `new Locale("vi", "VN")`.

Viết thường hay viết hoa là hai nghĩa khác nhau. Mẹo: **đơn vị lớn thì chữ hoa hơn**: `MM` (tháng) lớn hơn `mm` (phút).

### 4.2. Đọc vào

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;

public class Main {
    static final DateTimeFormatter LOOSE = DateTimeFormatter.ofPattern("dd/MM/yyyy");
    static final DateTimeFormatter STRICT = DateTimeFormatter.ofPattern("dd/MM/uuuu").withResolverStyle(ResolverStyle.STRICT);

    static String read(String s, DateTimeFormatter f) {
        try {
            return LocalDate.parse(s, f).toString();
        } catch (DateTimeParseException e) {
            return "invalid";
        }
    }

    public static void main(String[] args) {
        System.out.println(LocalDate.parse("2026-03-05"));              // dạng ISO: không cần khuôn
        for (String s : new String[]{"05/03/2026", "5/3/2026", "31/02/2026", "45/03/2026"}) {
            System.out.println(s + " -> " + read(s, LOOSE) + " | strict: " + read(s, STRICT));
        }
    }
}
```

**Kết quả:**

```text
2026-03-05
05/03/2026 -> 2026-03-05 | strict: 2026-03-05
5/3/2026 -> invalid | strict: invalid
31/02/2026 -> 2026-02-28 | strict: invalid
45/03/2026 -> invalid | strict: invalid
```

Để ý dòng `31/02/2026`: khuôn bình thường **âm thầm sửa** thành 28/02. Với dữ liệu người dùng nhập, dùng `ResolverStyle.STRICT` và chữ `uuuu` thay cho `yyyy` (chế độ chặt đòi hỏi vậy). Muốn nhận cả `5/3/2026` thì khuôn là `d/M/uuuu`.

`DateTimeFormatter` bất biến và an toàn với nhiều luồng, nên khai báo một lần làm hằng `static final`.

---

## 5. Lớp cũ: Date và Calendar

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.time.Instant;
import java.time.LocalDate;
import java.time.ZoneId;
import java.util.Calendar;
import java.util.Date;
import java.util.GregorianCalendar;

public class Main {
    @SuppressWarnings("deprecation")
    public static void main(String[] args) {
        Date weird = new Date(126, 2, 15);                          // năm trừ 1900, tháng đếm từ 0
        LocalDate modern = weird.toInstant().atZone(ZoneId.systemDefault()).toLocalDate();
        System.out.println(modern);
        System.out.println(new GregorianCalendar(2026, Calendar.MARCH, 15).get(Calendar.MONTH));
        System.out.println(Date.from(Instant.EPOCH).getTime());
        weird.setMonth(11);                                         // ai cũng sửa được
        System.out.println(weird.getMonth());
    }
}
```

**Kết quả:**

```text
2026-03-15
2
0
11
```

| | `Date`, `Calendar` | `java.time` |
| :--- | :--- | :--- |
| Tháng 1 là số mấy | 0 | 1 |
| Sửa được | Có, dễ bị đổi lén | Không |
| An toàn nhiều luồng | `SimpleDateFormat` thì **không** | Có |
| Chỉ ngày, chỉ giờ | Không có | Có lớp riêng |
| Dùng khi | Gặp thư viện cũ | Mọi lúc |

Gặp code cũ thì đổi sang mới ngay ở **ranh giới**: `date.toInstant()`, và chiều ngược lại `Date.from(instant)`. Bên trong chương trình chỉ dùng `java.time`.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Sinh ngày 29/2 thì năm thường mừng hôm nào?

`LocalDate.of(2004, 2, 29).withYear(2026)` ra **28/2**. `MonthDay.of(2, 29).atYear(2026)` cũng vậy. Luật từng nước khác nhau (có nơi tính 1/3), nên hãy hỏi nghiệp vụ chứ đừng tự quyết.

### 6.2. YYYY và yyyy

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.Locale;

public class Main {
    public static void main(String[] args) {
        LocalDate d = LocalDate.of(2025, 12, 29);
        System.out.println(d.format(DateTimeFormatter.ofPattern("yyyy-MM-dd")));
        System.out.println(d.format(DateTimeFormatter.ofPattern("YYYY-MM-dd", Locale.UK)));
    }
}
```

**Kết quả:**

```text
2025-12-29
2026-12-29
```

`YYYY` là "năm của **tuần** chứa ngày đó". Tuần cuối tháng 12 có thể được tính cho năm sau. Lỗi này chạy đúng suốt **mười một tháng rưỡi**, rồi nổ vào mấy ngày cuối năm, lúc cả nhóm đang nghỉ lễ.

### 6.3. Lưu ngày sinh bằng gì trong database?

`LocalDate` với cột `DATE`. Đừng dùng `DATETIME` hay `TIMESTAMP`: đổi múi giờ một cái là ngày sinh lệch một ngày.

### 6.4. Đưa ngày vào JSON thế nào?

Dạng ISO: `"2026-03-15"`. Spring Boot làm sẵn như vậy. Đừng gửi `"15/03/2026"` trong API: người Mỹ đọc `03/04` là 4 tháng 3. Việc hiển thị kiểu Việt Nam để giao diện lo.

### 6.5. Viết test cho code có LocalDate.now() thế nào?

Nhận `Clock` từ bên ngoài: `LocalDate.now(clock)`. Khi test thì đưa `Clock.fixed(...)`. Ví dụ ở [SOLID, bài tập 13.3](../oop/15-solid.md#133-khó-viết-được-test).

---

## 7. Ví dụ tổng hợp: lịch trả góp

Mua điện thoại 10 triệu, trả góp 6 kỳ, mỗi tháng một lần. Hạn trả rơi vào cuối tuần thì dời sang thứ hai.

```java
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.temporal.TemporalAdjusters;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

record Installment(int number, LocalDate due, long amount) {
    private static final DateTimeFormatter FORMAT = DateTimeFormatter.ofPattern("EEE dd/MM/yyyy", Locale.of("vi", "VN"));

    String describe(LocalDate today) {
        String status = due.isBefore(today) ? "đã qua" : due.isEqual(today) ? "HÔM NAY" : "sắp tới";
        return "Kỳ %d: %s | %,d | %s".formatted(number, due.format(FORMAT), amount, status);
    }
}

class InstallmentPlan {
    static List<Installment> create(LocalDate purchased, long price, int months) {
        List<Installment> plan = new ArrayList<>();
        long each = price / months / 1000 * 1000;                          // chẵn nghìn
        for (int i = 1; i <= months; i++) {
            LocalDate due = skipWeekend(purchased.plusMonths(i));          // luôn tính từ ngày GỐC
            long amount = i < months ? each : price - each * (months - 1); // kỳ cuối gánh phần lẻ
            plan.add(new Installment(i, due, amount));
        }
        return plan;
    }

    private static LocalDate skipWeekend(LocalDate d) {
        DayOfWeek day = d.getDayOfWeek();
        boolean weekend = day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY;
        return weekend ? d.with(TemporalAdjusters.next(DayOfWeek.MONDAY)) : d;
    }
}

public class Main {
    public static void main(String[] args) {
        LocalDate today = LocalDate.of(2026, 3, 31);
        List<Installment> plan = InstallmentPlan.create(LocalDate.of(2026, 1, 31), 10_000_000, 6);
        plan.forEach(i -> System.out.println(i.describe(today)));
        System.out.println("Tổng: " + plan.stream().mapToLong(Installment::amount).sum());
    }
}
```

**Kết quả:**

```text
Kỳ 1: Th 2 02/03/2026 | 1,666,000 | đã qua
Kỳ 2: Th 3 31/03/2026 | 1,666,000 | HÔM NAY
Kỳ 3: Th 5 30/04/2026 | 1,666,000 | sắp tới
Kỳ 4: Th 2 01/06/2026 | 1,666,000 | sắp tới
Kỳ 5: Th 3 30/06/2026 | 1,666,000 | sắp tới
Kỳ 6: Th 6 31/07/2026 | 1,670,000 | sắp tới
Tổng: 10000000
```

Nếu tính kỳ sau từ kỳ trước thì sau tháng 2, mọi kỳ còn lại đều kẹt ở ngày 28, và mỗi lần dời cuối tuần lại lệch thêm.

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Quên gán, và tháng 13

```java
import java.time.DateTimeException;
import java.time.LocalDate;

public class Main {
    public static void main(String[] args) {
        LocalDate d = LocalDate.of(2026, 12, 31);
        d.plusDays(1);
        System.out.println(d + " " + d.plusDays(1));
        try {
            LocalDate.of(2026, 2, 30);
        } catch (DateTimeException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
2026-12-31 2027-01-01
Invalid date 'FEBRUARY 30'
```

`plusMonths` thì tự lùi về ngày hợp lệ, còn `of` thì **ném lỗi**: bạn nói thẳng ra một ngày không tồn tại.

### 8.2. Thứ tự cộng

```java
import java.time.LocalDate;

public class Main {
    public static void main(String[] args) {
        LocalDate d = LocalDate.of(2026, 1, 30);
        System.out.println(d.plusMonths(1).plusDays(1) + " " + d.plusDays(1).plusMonths(1));
    }
}
```

**Kết quả:**

```text
2026-03-01 2026-02-28
```

Cùng "một tháng và một ngày" mà ra hai kết quả. Với ngày tháng, thứ tự cộng có ý nghĩa.

### 8.3. MM hay mm

```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class Main {
    public static void main(String[] args) {
        LocalDateTime t = LocalDateTime.of(2026, 3, 5, 14, 45);
        System.out.println(t.format(DateTimeFormatter.ofPattern("dd/mm/yyyy hh:MM")));
    }
}
```

**Kết quả:**

```text
05/45/2026 02:03
```

"Ngày 05, **phút** 45, năm 2026, 02 giờ, **tháng** 03". Không có lỗi nào được báo.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `date.plusDays(1);` không gán | Không có tác dụng |
| 2 | `mm` cho tháng, `MM` cho phút | In sai mà không báo lỗi |
| 3 | `YYYY` thay vì `yyyy` | Sai vào tuần cuối năm |
| 4 | `hh` mà không có `a` | 14 giờ in thành `02` |
| 5 | Cộng dồn tháng từ kỳ trước | Kẹt ở ngày 28. Cộng từ ngày gốc |
| 6 | Dùng `LocalDateTime` cho thời điểm sự kiện | Không biết múi giờ. Dùng `Instant` |
| 7 | Đọc ngày người dùng nhập bằng khuôn thường | 31/02 thành 28/02. Dùng `STRICT` |
| 8 | `SimpleDateFormat` làm biến `static` | Nhiều luồng dùng chung là ra kết quả sai |
| 9 | Lưu ngày sinh bằng `Date` hoặc `TIMESTAMP` | Lệch một ngày khi đổi múi giờ |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **`LocalDate`** ngày, **`LocalTime`** giờ, **`LocalDateTime`** cả hai. Không cái nào có múi giờ.
> - Bất biến: **luôn gán lại**.
> - `plusMonths` gặp ngày không có thì lùi về cuối tháng.
> - So bằng `isBefore`, `isAfter`, `isEqual`.
> - `TemporalAdjusters` cho "thứ hai tuần sau", "cuối tháng".
> - Khuôn: `dd/MM/yyyy HH:mm`. Phân biệt hoa thường.
> - Đọc dữ liệu người dùng: `ResolverStyle.STRICT` và `uuuu`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Còn mấy ngày nữa là cuối tuần

Viết `daysToWeekend(LocalDate d)`: số ngày tới thứ bảy gần nhất, thứ bảy và chủ nhật thì trả về 0.

**Kết quả cần in ra** cho thứ hai 16/3/2026, thứ sáu 20/3, chủ nhật 22/3:

```text
MONDAY 5
FRIDAY 1
SUNDAY 0
```

<details>
<summary><b>Gợi ý</b></summary>

`d.getDayOfWeek().getValue()`: thứ hai là 1, chủ nhật là 7.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.LocalDate;

public class Main {
    static int daysToWeekend(LocalDate d) {
        return Math.max(0, 6 - d.getDayOfWeek().getValue());
    }

    public static void main(String[] args) {
        for (int day : new int[]{16, 20, 22}) {
            LocalDate d = LocalDate.of(2026, 3, day);
            System.out.println(d.getDayOfWeek() + " " + daysToWeekend(d));
        }
    }
}
```

</details>

### 11.2. Vừa: Cộng ngày làm việc

Viết `plusWorkingDays(LocalDate from, int days, Set<LocalDate> holidays)` bỏ qua thứ bảy, chủ nhật và ngày lễ.

**Kết quả cần in ra** cho thứ tư 29/4/2026 cộng 3 ngày làm việc, nghỉ lễ 30/4 và 1/5:

```text
2026-05-06 WEDNESDAY
```

<details>
<summary><b>Gợi ý</b></summary>

Lặp: tiến một ngày, nếu là ngày làm việc thì đếm thêm một. Dừng khi đếm đủ.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.Set;

public class Main {
    static boolean isWorkingDay(LocalDate d, Set<LocalDate> holidays) {
        DayOfWeek w = d.getDayOfWeek();
        return w != DayOfWeek.SATURDAY && w != DayOfWeek.SUNDAY && !holidays.contains(d);
    }

    static LocalDate plusWorkingDays(LocalDate from, int days, Set<LocalDate> holidays) {
        LocalDate d = from;
        while (days > 0) {
            d = d.plusDays(1);
            if (isWorkingDay(d, holidays)) {
                days--;
            }
        }
        return d;
    }

    public static void main(String[] args) {
        Set<LocalDate> holidays = Set.of(LocalDate.of(2026, 4, 30), LocalDate.of(2026, 5, 1));
        LocalDate result = plusWorkingDays(LocalDate.of(2026, 4, 29), 3, holidays);
        System.out.println(result + " " + result.getDayOfWeek());
    }
}
```

Giao hàng "trong 3 ngày làm việc" gửi hôm thứ tư mà tới thứ tư tuần sau mới nhận: nghỉ lễ hai ngày rồi tới cuối tuần.

</details>

### 11.3. Khó: In lịch tháng

In lịch tháng 3/2026, bắt đầu từ thứ hai, canh cột đều nhau.

**Kết quả cần in ra:**

```text
Mo Tu We Th Fr Sa Su
                   1
 2  3  4  5  6  7  8
 9 10 11 12 13 14 15
16 17 18 19 20 21 22
23 24 25 26 27 28 29
30 31
```

<details>
<summary><b>Gợi ý</b></summary>

Số ô trống ở đầu là `getDayOfWeek().getValue() - 1` của ngày 1. Sau mỗi chủ nhật thì xuống dòng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.YearMonth;

public class Main {
    static String calendar(YearMonth month) {
        StringBuilder sb = new StringBuilder("Mo Tu We Th Fr Sa Su\n");
        int blanks = month.atDay(1).getDayOfWeek().getValue() - 1;
        sb.append("   ".repeat(blanks));
        for (int day = 1; day <= month.lengthOfMonth(); day++) {
            sb.append(String.format("%2d", day));
            boolean sunday = (blanks + day) % 7 == 0;
            sb.append(sunday || day == month.lengthOfMonth() ? "\n" : " ");
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.print(calendar(YearMonth.of(2026, 3)));
    }
}
```

`YearMonth` là một lớp nữa của `java.time`, rất hợp cho "báo cáo tháng 3" hay hạn thẻ tín dụng.

</details>

---

## 12. Câu hỏi ôn tập

### Ba lớp

<details>
<summary><b>Câu 1:</b> <code>LocalDate</code>, <code>LocalTime</code>, <code>LocalDateTime</code> khác nhau thế nào?</summary>

Chỉ ngày, chỉ giờ, và cả hai. Không lớp nào chứa múi giờ.

</details>

<details>
<summary><b>Câu 2:</b> Ngày sinh nên dùng lớp nào?</summary>

`LocalDate`, lưu vào cột `DATE`. Ngày sinh không phụ thuộc giờ hay múi giờ.

</details>

<details>
<summary><b>Câu 3:</b> Thời điểm khách bấm đặt hàng nên dùng lớp nào?</summary>

`Instant`, vì cần biết chính xác lúc nào trên trục thời gian chung, không phụ thuộc nơi khách ở.

</details>

<details>
<summary><b>Câu 4:</b> <code>LocalDate.of(2026, 3, 15)</code> là tháng mấy?</summary>

Tháng 3. Trong `java.time`, tháng đếm từ 1, khác với `Calendar` đếm từ 0.

</details>

<details>
<summary><b>Câu 5:</b> Ghép <code>LocalDate</code> và <code>LocalTime</code> thành <code>LocalDateTime</code> thế nào?</summary>

`LocalDateTime.of(date, time)` hoặc `date.atTime(time)`.

</details>

<details>
<summary><b>Câu 6:</b> <code>LocalDate.of(2026, 2, 30)</code> thì sao?</summary>

Ném `DateTimeException`, vì ngày đó không tồn tại.

</details>

### Tính toán

<details>
<summary><b>Câu 7:</b> <code>date.plusDays(1);</code> đứng một mình có tác dụng gì không?</summary>

Không. Đối tượng bất biến, phải viết `date = date.plusDays(1)`.

</details>

<details>
<summary><b>Câu 8:</b> 31/1/2026 cộng một tháng ra ngày mấy?</summary>

28/2/2026. Ngày không tồn tại thì lùi về ngày cuối tháng.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao tính các kỳ trả góp phải cộng từ ngày gốc?</summary>

Cộng dồn từ kỳ trước thì sau tháng 2, mọi kỳ kẹt ở ngày 28. Dùng `start.plusMonths(i)`.

</details>

<details>
<summary><b>Câu 10:</b> <code>LocalTime.of(23, 30).plusHours(2)</code> ra gì?</summary>

`01:30`. Nó quay vòng qua nửa đêm, không biết gì về ngày.

</details>

<details>
<summary><b>Câu 11:</b> Lấy ngày cuối tháng thế nào?</summary>

`date.with(TemporalAdjusters.lastDayOfMonth())`, hoặc `YearMonth.from(date).atEndOfMonth()`.

</details>

<details>
<summary><b>Câu 12:</b> <code>next(MONDAY)</code> và <code>nextOrSame(MONDAY)</code> khác nhau khi nào?</summary>

Khi hôm nay là thứ hai: `next` ra thứ hai tuần sau, `nextOrSame` ra chính hôm nay.

</details>

<details>
<summary><b>Câu 13:</b> Sinh 29/2 thì <code>withYear(2026)</code> ra gì?</summary>

28/2/2026. Nghiệp vụ muốn tính 1/3 thì phải tự xử lý.

</details>

### So sánh

<details>
<summary><b>Câu 14:</b> Kiểm tra một ngày nằm trong khoảng, gồm hai đầu, viết thế nào?</summary>

`!d.isBefore(from) && !d.isAfter(to)`.

</details>

<details>
<summary><b>Câu 15:</b> So hai <code>LocalDate</code> bằng <code>==</code> có được không?</summary>

Không. Đó là so địa chỉ. Dùng `equals` hoặc `isEqual`.

</details>

<details>
<summary><b>Câu 16:</b> Sắp xếp danh sách <code>LocalDate</code> có cần viết <code>Comparator</code> không?</summary>

Không. Các lớp này đã cài đặt `Comparable`.

</details>

### Chữ và ngày

<details>
<summary><b>Câu 17:</b> Khuôn in ngày kiểu Việt Nam?</summary>

`dd/MM/yyyy`, có giờ thì `dd/MM/yyyy HH:mm`.

</details>

<details>
<summary><b>Câu 18:</b> <code>MM</code> và <code>mm</code> khác nhau thế nào?</summary>

`MM` là tháng, `mm` là phút. Nhầm thì in sai mà không báo lỗi.

</details>

<details>
<summary><b>Câu 19:</b> <code>HH</code> và <code>hh</code> khác nhau thế nào?</summary>

`HH` là giờ 0 tới 23. `hh` là 1 tới 12 và phải đi kèm `a` để biết sáng hay chiều.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao không nên dùng <code>YYYY</code>?</summary>

Đó là năm theo tuần. Mấy ngày cuối tháng 12 có thể in ra năm sau.

</details>

<details>
<summary><b>Câu 21:</b> <code>LocalDate.parse("2026-03-15")</code> có cần khuôn không?</summary>

Không, vì đó là dạng chuẩn ISO 8601.

</details>

<details>
<summary><b>Câu 22:</b> Đọc <code>31/02/2026</code> bằng khuôn thường ra gì?</summary>

Bị sửa âm thầm thành 28/02/2026. Dùng `ResolverStyle.STRICT` thì báo lỗi.

</details>

<details>
<summary><b>Câu 23:</b> Chữ cố định trong khuôn viết thế nào?</summary>

Đặt trong nháy đơn: `'ngày' d 'tháng' M`.

</details>

<details>
<summary><b>Câu 24:</b> Trong API nên gửi ngày theo dạng nào?</summary>

ISO 8601, như `2026-03-15`. Không ai hiểu nhầm ngày với tháng. Giao diện tự đổi khi hiển thị.

</details>

### Lớp cũ

<details>
<summary><b>Câu 25:</b> Kể ba nhược điểm của <code>Date</code> và <code>Calendar</code>?</summary>

Tháng đếm từ 0, sửa được nên dễ bị đổi lén, và không có lớp riêng cho chỉ ngày hay chỉ giờ.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không để <code>SimpleDateFormat</code> làm biến <code>static</code> dùng chung?</summary>

Nó không an toàn với nhiều luồng, có thể ra ngày sai. `DateTimeFormatter` thì an toàn.

</details>

<details>
<summary><b>Câu 27:</b> Đổi <code>java.util.Date</code> sang <code>LocalDate</code> thế nào?</summary>

`date.toInstant().atZone(ZoneId.systemDefault()).toLocalDate()`.

</details>

<details>
<summary><b>Câu 28:</b> Gặp thư viện cũ trả về <code>Date</code> thì nên làm gì?</summary>

Đổi sang `java.time` ngay khi nhận, bên trong chương trình chỉ dùng lớp mới.

</details>

### Vận dụng

<details>
<summary><b>Câu 29:</b> Code dùng <code>LocalDate.now()</code> thì viết test thế nào?</summary>

Nhận `Clock` từ bên ngoài và gọi `LocalDate.now(clock)`. Khi test truyền `Clock.fixed`.

</details>

<details>
<summary><b>Câu 30:</b> <code>d.plusMonths(1).plusDays(1)</code> và <code>d.plusDays(1).plusMonths(1)</code> có luôn bằng nhau không?</summary>

Không. Ở cuối tháng, thứ tự cộng cho kết quả khác nhau.

</details>

---

| [« Phần File I/O: Serialization](../file-io/04-serialization.md) | [Về đầu trang](#bài-1-ngày-và-giờ-localdate-localtime-localdatetime) | [Bài 2: Khoảng thời gian »](./02-period-and-duration.md) |
| :--- | :---: | ---: |
