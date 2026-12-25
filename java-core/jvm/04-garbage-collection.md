# Bài 4: Dọn rác tự động (Garbage Collection)

> **Java Core · JVM · Bài 4/6**
>
> Trong C, bạn xin bộ nhớ thì phải tự trả. Quên trả là rò rỉ, trả hai lần là sập. Java có người dọn giùm: **Garbage Collector**, viết tắt GC. Bạn chỉ việc `new`, không bao giờ `delete`. Nhưng người dọn phòng cũng cần thời gian, và có lúc bắt cả nhà **đứng yên** để dọn. Bài này cho bạn biết GC quyết định cái gì là rác bằng cách nào, vì sao đa số lần dọn chỉ mất chưa tới một mili giây, và chọn bộ dọn rác nào.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích GC biết một đối tượng là rác bằng cách nào, kể cả khi có vòng tròn
- [x] Hiểu vùng trẻ, vùng già, và vì sao chia như vậy thì nhanh
- [x] Phân biệt Serial, Parallel, G1, ZGC, chọn được cái phù hợp
- [x] Đọc được log GC
- [x] Biết điều gì trong code giúp GC nhẹ việc, điều gì là vô ích

**Bản đồ bài học:**

```mermaid
mindmap
  root((Garbage Collection))
    Thế nào là rác
      Không ai với tới được
      GC root
      Vòng tròn vẫn là rác
    Dọn thế nào
      Đánh dấu
      Quét
      Dồn lại
    Chia tuổi
      Eden
      Survivor
      Vùng già
    Các bộ dọn
      Serial
      Parallel
      G1
      ZGC
    Trong code
      Giữ ít thôi
      Đóng tài nguyên
      Đừng gọi System.gc
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **sợi dây diều**. Con diều (đối tượng) còn dây nối về tay người (GC root) thì còn giữ. Đứt dây là bay mất, dù hai con diều còn buộc vào nhau.
> 2. Khi dạy, cho một em đứng làm "root", các em khác nắm tay nối dài. Ai buông tay thì cả đoạn phía sau là rác.
> 3. Học tới mục 4 là đủ đi phỏng vấn thực tập. Mục 5 trở đi dành cho lúc đi làm.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 3: Các vùng nhớ](./03-memory-areas.md), [Lớp và đối tượng mục 4.13](../oop/01-class-and-object.md#413-thu-gom-rác-garbage-collection).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. Số mili giây đo trên máy 2 lõi, máy bạn sẽ khác.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Thế nào là rác?](#1-thế-nào-là-rác)
2. [Dọn bằng cách nào?](#2-dọn-bằng-cách-nào)
3. [Chia theo tuổi](#3-chia-theo-tuổi)
4. [Bốn bộ dọn rác](#4-bốn-bộ-dọn-rác)
5. [G1 và ZGC làm gì khác?](#5-g1-và-zgc-làm-gì-khác)
6. [Viết code thế nào cho nhẹ rác?](#6-viết-code-thế-nào-cho-nhẹ-rác)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: cùng một việc, ba kiểu giữ](#9-ví-dụ-tổng-hợp-cùng-một-việc-ba-kiểu-giữ)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Khách sạn Hoa Biển có một người dọn phòng tên Sáu.

**Làm sao biết đồ nào là rác?** Sáu không hỏi "cái này có ai cần không?" cho từng món. Anh làm ngược lại: đi từ **quầy lễ tân**, xem sổ khách đang ở, tới từng phòng, từng khách, từng vali của khách, dán nhãn xanh vào mọi thứ gặp được. Đi hết một vòng, **thứ gì không có nhãn là rác**. Hai cái vali buộc vào nhau trong góc hành lang, không thuộc về khách nào, cũng là rác.

**Dọn chỗ nào trước?** Sáu để ý: ly giấy, khăn giấy, vỏ bánh ở **sảnh** thì mười phút sau đã là rác. Còn đồ đã nằm trong **kho gửi dài hạn** thì cả tháng chẳng ai đụng. Thế là anh chia hai việc: sảnh thì dọn **liên tục**, mỗi lần chưa tới một phút. Kho thì lâu lâu mới dọn một lần.

**Có làm phiền khách không?** Lúc dán nhãn, nếu khách cứ kéo vali chạy qua chạy lại thì không đếm nổi. Hồi mới vào nghề, Sáu hô: *"Mọi người đứng yên!"*, dọn xong mới cho đi. Sau này anh học được cách vừa dọn vừa để khách đi lại, chỉ xin đứng yên một thoáng.

- Quầy lễ tân là **GC root**. Dán nhãn là **mark**.
- Sảnh là **vùng trẻ** (young generation). Kho là **vùng già** (old generation).
- "Mọi người đứng yên" là **stop-the-world**.
- Vừa dọn vừa cho đi lại là các bộ dọn hiện đại: **G1, ZGC**.

![Người dọn phòng đi từ quầy lễ tân dán nhãn xanh, thứ không có nhãn là rác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/04-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Garbage (rác)** | Đối tượng không ai với tới được nữa | Đồ không thuộc khách nào |
| **GC root** | Điểm bắt đầu để đi tìm | Quầy lễ tân |
| **Reachable** | Đi từ root tới được | Có nhãn xanh |
| **Mark, sweep, compact** | Đánh dấu, quét bỏ, dồn lại | Dán nhãn, vứt, xếp gọn |
| **Young, old generation** | Vùng đối tượng mới, vùng đối tượng sống lâu | Sảnh, kho dài hạn |
| **Minor GC** | Dọn vùng trẻ | Lau sảnh |
| **Stop-the-world** | Mọi luồng phải dừng để GC làm việc | "Mọi người đứng yên!" |
| **Throughput** | Phần thời gian chương trình được làm việc thật | Bao nhiêu phần trăm ngày khách đi lại được |
| **Latency (pause)** | Một lần dừng dài bao lâu | Đứng yên bao nhiêu giây |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Trả lời được "GC hoạt động thế nào" |
| **Lần hai** | 4, 6, 7 | Chọn bộ dọn rác, đọc log, viết code nhẹ rác |
| **Khi ôn phỏng vấn** | 5, 8 | Trả lời câu hỏi về G1, ZGC, `finalize` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Thế nào là rác?

### 1.1. Với tới được thì còn, không thì là rác

```java
import java.lang.ref.WeakReference;

public class Main {
    static class Suitcase {
        Suitcase other;
        byte[] data = new byte[1_000_000];
    }

    static boolean alive(WeakReference<?> tag) {
        System.gc();                                    // chỉ dùng trong thí nghiệm
        return tag.get() != null;
    }

    public static void main(String[] args) {
        Suitcase a = new Suitcase();
        Suitcase b = new Suitcase();
        a.other = b;
        b.other = a;                                    // buộc vào nhau thành vòng tròn
        WeakReference<Suitcase> tagA = new WeakReference<>(a);     // nhìn được mà không giữ
        WeakReference<Suitcase> tagB = new WeakReference<>(b);

        b = null;
        System.out.println("b is null, but a still points to it: " + alive(tagB));
        System.out.println(a.other != null);
        a = null;
        System.out.println("nobody holds the pair: " + alive(tagA) + " " + alive(tagB));
    }
}
```

**Kết quả:**

```text
b is null, but a still points to it: true
true
nobody holds the pair: false false
```

Hai điều quan trọng:

- Gán `b = null` **không** biến đối tượng thành rác, vì `a.other` vẫn giữ nó.
- Hai đối tượng giữ nhau thành vòng tròn, nhưng **không ai từ bên ngoài** với tới: vẫn là rác. Java không đếm số người giữ, nó đi từ root ra. Vì vậy không sợ vòng tròn, khác với cách đếm tham chiếu ở một số ngôn ngữ.

### 1.2. Root gồm những gì?

![Từ stack, biến static và luồng đang chạy đi theo mũi tên, phần không tới được là rác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/04-reachability.png)

| GC root | Ví dụ |
| :--- | :--- |
| Biến cục bộ, tham số trên **stack** của mọi luồng | `List<User> users` trong phương thức đang chạy |
| Biến **`static`** của lớp đang được nạp | `static Map<String, Object> CACHE` |
| **Luồng** đang chạy | Thread pool, và `ThreadLocal` của nó |
| Tham chiếu từ code C (JNI) | Hiếm gặp |

Nhìn bảng này là hiểu vì sao `static List` là thủ phạm rò rỉ số một: nó **là** root, sống tới cuối chương trình.

---

## 2. Dọn bằng cách nào?

![Ba bước: đánh dấu, quét bỏ để lại lỗ trống, dồn lại cho liền nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/04-mark-sweep-compact.png)

1. **Mark**: đi từ root, đánh dấu mọi thứ gặp được.
2. **Sweep**: bỏ thứ không có dấu. Bộ nhớ giờ lỗ chỗ như tổ ong.
3. **Compact**: dồn những thứ còn lại sát vào nhau.

Vì sao phải dồn? Còn trống tổng cộng 10 MB nhưng rải thành một nghìn lỗ nhỏ thì không đặt nổi một mảng 1 MB. Dồn xong thì chỗ trống liền một dải, và việc `new` trở nên cực rẻ: chỉ cần **đẩy một con trỏ** lên. Trong Java, `new` nhanh hơn `malloc` của C trong đa số trường hợp.

Một điều ngược với trực giác: thời gian dọn phụ thuộc vào số đối tượng **còn sống**, không phải số rác. Rác không được dán nhãn, không được chép đi đâu, nên một triệu đối tượng rác gần như không tốn gì.

---

## 3. Chia theo tuổi

### 3.1. Đa số chết trẻ

Người ta đo hàng nghìn chương trình và thấy một quy luật: **hầu hết đối tượng chết rất sớm**. Chuỗi tạm trong một dòng `println`, DTO của một yêu cầu web, iterator của một vòng lặp. Còn cái gì đã sống qua vài phút thì thường sống tới cuối: cache, kết nối, cấu hình.

Vậy thì chia heap làm hai:

![Eden, hai vùng survivor và vùng già, đối tượng đi từ trái sang phải theo tuổi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/04-generations.png)

1. Đối tượng mới sinh ra ở **Eden**.
2. Eden đầy: **minor GC**. Những cái còn sống (rất ít) được chép sang một vùng **Survivor**, tăng một tuổi. Cả Eden được coi là trống, không cần dọn từng cái.
3. Mỗi lần minor GC, cái còn sống được chép qua lại giữa hai vùng Survivor, thêm một tuổi.
4. Đủ tuổi (tối đa 15) thì **lên vùng già**.
5. Vùng già đầy dần thì mới dọn tới, lâu hơn nhiều.

### 3.2. Xem tận mắt

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<byte[]> keep = new ArrayList<>();
        for (int i = 0; i < 200_000; i++) {
            byte[] temp = new byte[10_000];              // tổng cộng khoảng 2 GB rác
            if (i % 2_000 == 0) {
                keep.add(temp);                          // giữ lại 1 phần 2000
            }
        }
        System.out.println("kept " + keep.size());
    }
}
```

```console
$ java -Xmx64m -XX:+UseSerialGC -Xlog:gc Main | tail -3
[0.143s][info][gc] GC(111) Pause Young (Allocation Failure) 19M->2M(61M) 0.064ms
[0.144s][info][gc] GC(112) Pause Young (Allocation Failure) 19M->2M(61M) 0.079ms
kept 100
$ java -Xmx64m -XX:+UseSerialGC -Xlog:gc Main | grep -c 'Pause Young'
113
$ java -Xmx64m -XX:+UseSerialGC -Xlog:gc Main | grep -c 'Pause Full'
0
```

Chương trình tạo ra **2 GB** dữ liệu mà chỉ cần 64 MB heap. Đọc một dòng log:

> `Pause Young (Allocation Failure) 19M->2M(61M) 0.045ms`

"Dừng để dọn vùng trẻ, vì Eden hết chỗ. Trước khi dọn dùng 19 MB, sau còn 2 MB, heap đang rộng 61 MB. Mất 0,045 mili giây."

Hơn một trăm lần dọn, mỗi lần chưa tới một phần mười mili giây, vì gần như không có gì còn sống để chép. Đó là sức mạnh của việc chia tuổi.

---

## 4. Bốn bộ dọn rác

![Bốn bộ dọn trên hai trục: dừng ngắn và làm được nhiều việc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/04-collectors.png)

| Bộ dọn | Bật bằng | Cách làm | Hợp với |
| :--- | :--- | :--- | :--- |
| **Serial** | `-XX:+UseSerialGC` | Một luồng, dừng hết để dọn | Chương trình nhỏ, container 1 lõi |
| **Parallel** | `-XX:+UseParallelGC` | Nhiều luồng cùng dọn, vẫn dừng hết | Xử lý hàng loạt ban đêm: cần xong sớm, không ai chờ từng giây |
| **G1** | Mặc định | Chia heap thành hàng nghìn ô, ưu tiên ô nhiều rác nhất, dừng theo mục tiêu (200 ms) | **Hầu hết ứng dụng web** |
| **ZGC** | `-XX:+UseZGC` | Dọn trong khi chương trình vẫn chạy, dừng dưới 1 ms | Heap lớn, cần phản hồi đều: giao dịch, trò chơi |

**Chọn thế nào?** Đừng chọn gì cả: để mặc định G1. Đo thấy có vấn đề rồi mới đổi. Đa số ứng dụng không bao giờ cần đổi.

> [!NOTE]
> Trước Java 27, trên máy có dưới 2 lõi hoặc dưới khoảng 2 GB RAM, JVM tự chọn **Serial** thay cho G1. Container nhỏ hay rơi vào trường hợp này mà không ai để ý. Từ Java 27, G1 là mặc định ở mọi nơi.

Hỏi JVM đang dùng bộ nào:

```java
import java.lang.management.GarbageCollectorMXBean;
import java.lang.management.ManagementFactory;

public class Main {
    public static void main(String[] args) {
        for (GarbageCollectorMXBean gc : ManagementFactory.getGarbageCollectorMXBeans()) {
            System.out.println(gc.getName());
        }
    }
}
```

```console
$ java Main
G1 Young Generation
G1 Concurrent GC
G1 Old Generation
$ java -XX:+UseParallelGC Main
PS MarkSweep
PS Scavenge
$ java -XX:+UseZGC Main
ZGC Cycles
ZGC Pauses
```

---

## 5. G1 và ZGC làm gì khác?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. G1: chia thành ô

G1 (Garbage First) chia heap thành khoảng hai nghìn **ô** (region) bằng nhau. Mỗi ô lúc này là Eden, lúc khác là vùng già. Mỗi lần dọn, nó không dọn cả heap mà chọn những ô **nhiều rác nhất** trước, đúng như tên gọi, và dừng lại khi gần hết 200 ms cho phép. Phần đánh dấu vùng già chạy **song song** với chương trình.

Đối tượng to hơn nửa ô (ví dụ mảng vài MB) được xếp riêng thành các ô "humongous", dọn kém hiệu quả hơn. Vì vậy đừng đọc cả file 500 MB vào một mảng.

### 5.2. ZGC: gần như không dừng

ZGC dời được đối tượng **trong khi chương trình vẫn đang dùng nó**. Bí quyết là mỗi lần chương trình đọc một tham chiếu, có một đoạn kiểm tra nhỏ: "đối tượng này đã dời chưa? dời rồi thì sửa địa chỉ". Thời gian dừng dưới một mili giây, không phụ thuộc heap rộng 1 GB hay 1 TB. Cái giá: tốn thêm CPU và một ít bộ nhớ.

### 5.3. Đánh đổi

Có ba thứ mà không bộ dọn nào thắng cả ba: **dừng ngắn**, **làm được nhiều việc**, **ít tốn bộ nhớ**. Parallel chọn cái thứ hai, ZGC chọn cái thứ nhất, Serial chọn cái thứ ba, G1 đứng giữa.

---

## 6. Viết code thế nào cho nhẹ rác?

| Nên | Vì sao |
| :--- | :--- |
| Để biến có phạm vi **hẹp** | Hết phương thức là thành rác ngay |
| Tránh tạo đối tượng trong vòng lặp **nóng** nếu dễ tránh | `Long sum` thành `long sum` |
| Đọc dữ liệu lớn từng phần | Ít thứ sống cùng lúc |
| Cache phải có **giới hạn** và hạn dùng | Không thì là rò rỉ có kế hoạch |
| Đóng tài nguyên bằng [try-with-resources](../exceptions/05-try-with-resources.md) | GC không đóng file, kết nối giùm bạn |

| Không cần | Vì sao |
| :--- | :--- |
| Gán `x = null` ở cuối phương thức | Biến cục bộ tự hết hiệu lực. JIT còn biết trước cả khi phương thức kết thúc |
| Gọi `System.gc()` | Xem mục 7.1 |
| Tái sử dụng đối tượng nhỏ bằng "object pool" | `new` rất rẻ, pool thì giữ chúng lên vùng già và dễ lỗi. Chỉ dùng cho thứ đắt: kết nối, luồng |
| Sợ tạo record tạm trong stream | Chết ngay trong Eden, gần như miễn phí |

---

## 7. Những chi tiết hay bị hỏi

### 7.1. Có nên gọi System.gc()?

Không. Nó chỉ là **lời đề nghị**, và nếu được nghe theo thì thường là một lần dọn toàn bộ, dừng lâu. JVM biết lúc nào cần dọn hơn bạn. Trong tài liệu này nó chỉ xuất hiện ở thí nghiệm.

### 7.2. finalize() là gì?

Phương thức được gọi trước khi đối tượng bị dọn. Nghe thì hay, thực tế: không biết khi nào chạy, có thể không bao giờ chạy, làm chậm việc dọn, có thể làm đối tượng "sống lại". Nó bị khuyên bỏ từ Java 9 và sẽ bị gỡ hẳn. Thay bằng `AutoCloseable` với try-with-resources.

### 7.3. Có thể dự đoán khi nào GC chạy không?

Không. Chỉ biết: nó chạy khi cần chỗ. Đừng viết code phụ thuộc vào thời điểm đó.

### 7.4. Minor, major, full GC khác nhau thế nào?

**Minor**: dọn vùng trẻ, rất nhanh. **Major**: dọn vùng già. **Full**: dọn tất cả, kể cả metaspace, dừng lâu nhất. Với G1, thấy nhiều dòng `Pause Full` trong log là dấu hiệu xấu: heap quá nhỏ hoặc đang rò rỉ.

### 7.5. GC có dọn stack không?

Không cần. Phương thức kết thúc là frame của nó biến mất. GC chỉ lo heap (và metaspace).

### 7.6. Bốn loại tham chiếu

Strong, soft, weak, phantom. Chúng là cách nói với GC "tôi giữ chặt tới mức nào". Chi tiết ở [bài 5](./05-memory-leaks.md#4-bốn-mức-giữ).

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Đối tượng nào thành rác?

```java
import java.lang.ref.WeakReference;
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Object> list = new ArrayList<>();
        Object x = new Object();
        Object y = new Object();
        list.add(x);
        var tagX = new WeakReference<>(x);
        var tagY = new WeakReference<>(y);
        x = null;
        y = null;
        System.gc();
        System.out.println((tagX.get() == null) + " " + (tagY.get() == null) + " " + list.size());
    }
}
```

**Kết quả:**

```text
false true 1
```

`x = null` nhưng `list` vẫn giữ. Chỉ đối tượng của `y` là rác.

### 8.2. Đối tượng có tự đóng không?

```java
public class Main {
    static class Connection implements AutoCloseable {
        @Override
        public void close() {
            System.out.println("closed");
        }
    }

    public static void main(String[] args) {
        Connection forgotten = new Connection();
        forgotten = null;
        System.gc();
        System.out.println("gc done");
        try (Connection c = new Connection()) {
            System.out.println("using");
        }
    }
}
```

**Kết quả:**

```text
gc done
using
closed
```

GC dọn **bộ nhớ**, nó không biết `close()` là gì. Kết nối bị quên thì vẫn mở ở phía database, tới khi hết số kết nối cho phép.

### 8.3. Heap nhỏ hơn dữ liệu

```java
public class Main {
    public static void main(String[] args) {
        long total = 0;
        for (int i = 0; i < 10_000; i++) {
            int[] block = new int[250_000];        // 1 MB mỗi lần
            total += block.length * 4L;
        }
        System.out.println(total / 1_000_000_000 + " GB allocated");
    }
}
```

```console
$ java -Xmx32m Main
10 GB allocated
```

Tạo ra 10 GB trong một heap 32 MB mà không lỗi, vì mỗi lúc chỉ có một mảng còn sống. Điều quan trọng không phải là tạo **bao nhiêu**, mà là **giữ** bao nhiêu.

---

## 9. Ví dụ tổng hợp: cùng một việc, ba kiểu giữ

So ba cách xử lý một triệu bản ghi: giữ hết, giữ có giới hạn, và xử lý xong bỏ ngay.

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.HashMap;
import java.util.Map;
import java.util.function.IntConsumer;

public class Main {
    record Row(int id, String text) {
    }

    static long totalLength = 0;

    static boolean run(IntConsumer work) {
        try {
            for (int i = 0; i < 1_000_000; i++) {
                work.accept(i);
            }
            return true;
        } catch (OutOfMemoryError e) {
            return false;                                    // chưa in ở đây: heap đang đầy
        }
    }

    static boolean useAndForget() {
        return run(i -> totalLength += new Row(i, "row number " + i).text().length());
    }

    static boolean keepLast() {
        Deque<Row> last = new ArrayDeque<>();
        return run(i -> {
            last.addLast(new Row(i, "row number " + i));
            if (last.size() > 1000) {
                last.removeFirst();
            }
        });
    }

    static boolean keepAll() {
        Map<Integer, Row> all = new HashMap<>();
        return run(i -> all.put(i, new Row(i, "row number " + i)));
    }

    static void report(String name, boolean finished) {
        System.out.println(name + (finished ? "finished" : "OutOfMemoryError"));
    }

    public static void main(String[] args) {
        report("use and forget:  ", useAndForget());
        report("keep last 1000:  ", keepLast());
        report("keep everything: ", keepAll());
    }
}
```

```console
$ java -Xmx64m -XX:+UseSerialGC Main
use and forget:  finished
keep last 1000:  finished
keep everything: OutOfMemoryError
```

Cùng số đối tượng được **tạo**. Khác nhau ở số đối tượng được **giữ**. Hai cách đầu nhẹ tênh, cách cuối hết bộ nhớ. Khi gặp bài toán dữ liệu lớn, câu hỏi đầu tiên luôn là: *mỗi lúc cần giữ bao nhiêu?*

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Gọi `System.gc()` để "giải phóng bộ nhớ" | Dừng lâu, không chữa được rò rỉ |
| 2 | Trông cậy GC đóng file, kết nối | Hết kết nối. Dùng try-with-resources |
| 3 | Viết `finalize()` | Không đáng tin, sắp bị gỡ |
| 4 | Gán `null` khắp nơi | Rối code, vô ích với biến cục bộ |
| 5 | Chép tham số GC từ bài viết năm 2012 | Nhiều cái đã bị bỏ, JVM không khởi động được |
| 6 | Đổi bộ dọn rác khi chưa đo | Có khi chậm hơn. Xem log trước |
| 7 | Cache là `static HashMap` không giới hạn | Mọi thứ lên vùng già rồi ở lại mãi |
| 8 | Tự viết object pool cho đối tượng nhỏ | Chậm hơn `new`, dễ sai |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Rác là đối tượng **không với tới được từ GC root** (stack, `static`, luồng). Vòng tròn cô lập vẫn là rác.
> - Ba bước: **mark, sweep, compact**. Chi phí theo số đối tượng còn sống.
> - Đa số chết trẻ nên chia **vùng trẻ** (Eden, Survivor) và **vùng già**.
> - **G1** là mặc định. **ZGC** khi cần dừng dưới 1 ms. **Parallel** cho xử lý hàng loạt. **Serial** cho chương trình nhỏ.
> - GC chỉ dọn bộ nhớ, không đóng tài nguyên.
> - Không gọi `System.gc()`, không viết `finalize()`.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Còn hay mất?

Sau dòng cuối, những đối tượng `Node` nào là rác?

```java
Node a = new Node("A");
Node b = new Node("B");
Node c = new Node("C");
a.next = b;
b.next = c;
c.next = a;
b = null;
c = null;
a = a.next;      // a giờ chỉ vào B
```

<details>
<summary><b>Gợi ý</b></summary>

Vẽ ba hình tròn và các mũi tên. Đi từ biến `a`.

</details>

<details>
<summary><b>Lời giải</b></summary>

Không có cái nào là rác. `a` chỉ vào B, B chỉ C, C chỉ A. Từ `a` đi được tới cả ba. Nếu thêm `a = null` thì cả ba cùng thành rác, dù vẫn nối vòng với nhau.

</details>

### 12.2. Vừa: Đọc log

```text
[10.1s] GC(40) Pause Young (Normal) 410M->180M(512M) 12ms
[60.4s] GC(41) Pause Young (Normal) 470M->310M(512M) 25ms
[95.0s] GC(42) Pause Young (Mixed)  500M->430M(512M) 48ms
[99.2s] GC(43) Pause Full           511M->498M(512M) 1850ms
[99.9s] GC(44) Pause Full           511M->502M(512M) 1910ms
```

Chuyện gì đang xảy ra? Nêu hai khả năng và bước tiếp theo.

<details>
<summary><b>Gợi ý</b></summary>

Nhìn con số **sau mũi tên** qua từng dòng.

</details>

<details>
<summary><b>Lời giải</b></summary>

Lượng còn lại sau mỗi lần dọn tăng dần: 180, 310, 430, 498, 502. GC dọn nhưng không ra bao nhiêu, rồi phải Full GC gần hai giây mỗi lần. Người dùng thấy máy chủ đứng hình.

Hai khả năng: rò rỉ bộ nhớ, hoặc có một yêu cầu đang tải quá nhiều dữ liệu. Bước tiếp theo: chụp heap (`jcmd <pid> GC.heap_dump file.hprof`) và xem lớp nào chiếm nhiều nhất, theo [bài 6](./06-tools-and-tuning.md). Tăng `-Xmx` chỉ mua thêm thời gian.

</details>

### 12.3. Khó: Cache có giới hạn

Viết `LruCache<K, V>` giữ tối đa `n` phần tử, đầy thì bỏ cái **lâu nhất không dùng**. Dưới 20 dòng.

**Kết quả cần in ra** với `n = 2`, thêm a, b, đọc a, thêm c:

```text
[a, c]
```

<details>
<summary><b>Gợi ý</b></summary>

`LinkedHashMap` có constructor với `accessOrder = true` và phương thức `removeEldestEntry` để ghi đè.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    static class LruCache<K, V> extends LinkedHashMap<K, V> {
        private final int capacity;

        LruCache(int capacity) {
            super(16, 0.75f, true);                       // true: xếp theo lần dùng gần nhất
            this.capacity = capacity;
        }

        @Override
        protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
            return size() > capacity;
        }
    }

    public static void main(String[] args) {
        LruCache<String, Integer> cache = new LruCache<>(2);
        cache.put("a", 1);
        cache.put("b", 2);
        cache.get("a");
        cache.put("c", 3);
        System.out.println(cache.keySet());
    }
}
```

Có giới hạn thì cache không bao giờ thành rò rỉ. Dự án thật dùng thư viện Caffeine, có thêm hạn dùng và thống kê. Xem [LinkedHashMap](../collections/15-linked-hash-map.md).

</details>

---

## 13. Câu hỏi ôn tập

### Thế nào là rác

<details>
<summary><b>Câu 1:</b> Garbage Collection là gì?</summary>

JVM tự tìm và thu hồi bộ nhớ của những đối tượng không còn ai dùng tới, bạn không phải tự giải phóng.

</details>

<details>
<summary><b>Câu 2:</b> GC xác định rác bằng cách nào?</summary>

Đi từ các GC root theo mọi tham chiếu, đánh dấu thứ gặp được. Cái không được đánh dấu là rác.

</details>

<details>
<summary><b>Câu 3:</b> Kể ba loại GC root?</summary>

Biến cục bộ trên stack của các luồng, biến `static`, và các luồng đang chạy.

</details>

<details>
<summary><b>Câu 4:</b> Hai đối tượng trỏ vòng vào nhau có bị dọn không?</summary>

Có, nếu không ai từ root với tới. Java không đếm tham chiếu nên không sợ vòng tròn.

</details>

<details>
<summary><b>Câu 5:</b> Gán <code>x = null</code> thì đối tượng có thành rác ngay không?</summary>

Chỉ khi không còn ai khác giữ. Nó vẫn sống nếu nằm trong một danh sách nào đó.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao <code>static List</code> hay gây rò rỉ?</summary>

Biến `static` là GC root, sống tới cuối chương trình, nên mọi thứ bên trong cũng vậy.

</details>

### Cách dọn

<details>
<summary><b>Câu 7:</b> Mark, sweep, compact là gì?</summary>

Đánh dấu cái còn sống, bỏ cái còn lại, dồn những cái sống sát vào nhau để chỗ trống liền một dải.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao phải dồn?</summary>

Không dồn thì chỗ trống vụn ra thành nhiều lỗ nhỏ, không đặt được đối tượng lớn dù tổng còn nhiều.

</details>

<details>
<summary><b>Câu 9:</b> Thời gian dọn phụ thuộc vào số rác hay số đối tượng còn sống?</summary>

Chủ yếu vào số còn sống, vì chỉ chúng được đánh dấu và chép đi.

</details>

<details>
<summary><b>Câu 10:</b> Stop-the-world là gì?</summary>

Mọi luồng của chương trình phải dừng để GC làm việc an toàn. Người dùng thấy như máy khựng lại.

</details>

<details>
<summary><b>Câu 11:</b> <code>new</code> trong Java có đắt không?</summary>

Rất rẻ, gần như chỉ đẩy một con trỏ trong Eden. Đắt là khi giữ đối tượng lại lâu.

</details>

### Chia tuổi

<details>
<summary><b>Câu 12:</b> Vì sao chia heap thành vùng trẻ và vùng già?</summary>

Đa số đối tượng chết rất sớm. Dọn riêng vùng trẻ thì nhanh, thu lại nhiều, không phải đụng tới phần sống lâu.

</details>

<details>
<summary><b>Câu 13:</b> Đường đi của một đối tượng sống lâu?</summary>

Sinh ở Eden, qua lại hai vùng Survivor, mỗi lần dọn thêm một tuổi, đủ tuổi thì lên vùng già.

</details>

<details>
<summary><b>Câu 14:</b> Minor GC và Full GC khác nhau thế nào?</summary>

Minor chỉ dọn vùng trẻ, thường dưới vài mili giây. Full dọn toàn bộ, có thể mất hàng giây.

</details>

<details>
<summary><b>Câu 15:</b> Thấy nhiều <code>Pause Full</code> trong log nghĩa là gì?</summary>

Heap quá nhỏ hoặc đang rò rỉ. Đây là dấu hiệu cần điều tra.

</details>

<details>
<summary><b>Câu 16:</b> Đọc <code>410M-&gt;180M(512M) 12ms</code> thế nào?</summary>

Trước khi dọn dùng 410 MB, sau còn 180 MB, heap 512 MB, dừng 12 mili giây.

</details>

### Các bộ dọn

<details>
<summary><b>Câu 17:</b> Bộ dọn rác mặc định hiện nay là gì?</summary>

G1. Trước Java 27, máy dưới 2 lõi hoặc ít RAM thì JVM tự chọn Serial.

</details>

<details>
<summary><b>Câu 18:</b> G1 khác các bộ cũ ở điểm nào?</summary>

Chia heap thành nhiều ô, mỗi lần dọn ô nhiều rác nhất trước, cố giữ thời gian dừng quanh mục tiêu 200 ms.

</details>

<details>
<summary><b>Câu 19:</b> ZGC có gì đặc biệt?</summary>

Dọn và dời đối tượng khi chương trình vẫn chạy, dừng dưới 1 ms bất kể heap lớn cỡ nào. Tốn thêm CPU.

</details>

<details>
<summary><b>Câu 20:</b> Khi nào dùng Parallel GC?</summary>

Khi cần làm được nhiều việc nhất và không quan tâm từng lần dừng, như xử lý dữ liệu ban đêm.

</details>

<details>
<summary><b>Câu 21:</b> Khi nào dùng Serial GC?</summary>

Chương trình nhỏ, container một lõi, heap vài chục tới một trăm MB.

</details>

<details>
<summary><b>Câu 22:</b> Nên chọn bộ nào cho ứng dụng Spring Boot thông thường?</summary>

Để mặc định G1. Chỉ đổi khi đo thấy thời gian dừng là vấn đề thật.

</details>

### Trong code

<details>
<summary><b>Câu 23:</b> Có nên gọi <code>System.gc()</code> không?</summary>

Không. Nó có thể gây một lần dọn toàn bộ rất lâu, và không chữa được rò rỉ.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao không dùng <code>finalize()</code>?</summary>

Không biết khi nào chạy, có thể không chạy, làm chậm GC, và sẽ bị gỡ khỏi Java. Dùng `AutoCloseable`.

</details>

<details>
<summary><b>Câu 25:</b> GC có tự đóng file và kết nối database không?</summary>

Không đáng tin. Phải tự đóng bằng try-with-resources.

</details>

<details>
<summary><b>Câu 26:</b> Có cần gán <code>null</code> cho biến cục bộ khi dùng xong không?</summary>

Không. JIT biết biến không còn được dùng, kể cả trước khi phương thức kết thúc.

</details>

<details>
<summary><b>Câu 27:</b> Object pool có giúp nhẹ GC không?</summary>

Với đối tượng nhỏ thì không, còn hại. Chỉ nên dùng cho thứ tạo ra đắt như kết nối và luồng.

</details>

<details>
<summary><b>Câu 28:</b> Tạo 10 GB dữ liệu trong heap 32 MB được không?</summary>

Được, nếu mỗi lúc chỉ giữ một ít. Quan trọng là giữ bao nhiêu, không phải tạo bao nhiêu.

</details>

<details>
<summary><b>Câu 29:</b> Cache cần điều kiện gì để không thành rò rỉ?</summary>

Có giới hạn số lượng hoặc hạn dùng. Không có thì nó chỉ lớn lên.

</details>

<details>
<summary><b>Câu 30:</b> GC có dọn stack không?</summary>

Không cần. Phương thức kết thúc thì frame của nó tự biến mất.

</details>

---

| [« Bài 3: Các vùng nhớ](./03-memory-areas.md) | [Về đầu trang](#bài-4-dọn-rác-tự-động-garbage-collection) | [Bài 5: Rò rỉ bộ nhớ »](./05-memory-leaks.md) |
| :--- | :---: | ---: |
