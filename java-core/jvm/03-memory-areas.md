# Bài 3: Các vùng nhớ của JVM (Memory Areas)

> **Java Core · JVM · Bài 3/6**
>
> Đặt `-Xmx512m` mà tiến trình ăn tới 800 MB, vì sao? `StackOverflowError` khác `OutOfMemoryError` ở đâu? Một đối tượng `Integer` tốn bao nhiêu byte? [Bài 1 của phần OOP](../oop/01-class-and-object.md#4-bộ-nhớ-dữ-liệu-được-lưu-ở-đâu) đã cho bạn thấy stack và heap trong từng dòng code. Bài này nhìn từ **bên ngoài** vào: cả tiến trình Java có những vùng nào, mỗi vùng rộng bao nhiêu, đầy thì báo lỗi gì, và chỉnh bằng tham số nào.

**Sau bài này bạn sẽ nắm được:**

- [x] Vẽ được bản đồ bộ nhớ của một tiến trình Java
- [x] Nhìn lỗi biết ngay vùng nào đầy, và nên nghi ngờ điều gì
- [x] Ước lượng một đối tượng, một danh sách tốn bao nhiêu byte
- [x] Dùng đúng `-Xmx`, `-Xms`, `-Xss`, `MaxRAMPercentage`
- [x] Tính được container Docker cần cấp bao nhiêu RAM

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bộ nhớ JVM))
    Mỗi luồng một cái
      Stack
      PC register
    Chung cho mọi luồng
      Heap
      Metaspace
      Code cache
    Ngoài heap
      Direct memory
      Bản thân JVM
    Lỗi
      StackOverflowError
      Java heap space
      Metaspace
      unable to create native thread
    Chỉnh
      Xmx và Xms
      Xss
      MaxRAMPercentage
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **quán ăn**: mỗi nhân viên có **mặt bàn riêng** nhỏ xíu (stack), cả quán dùng chung **nhà kho** lớn (heap), trên tường có **kệ công thức** (metaspace).
> 2. Khi dạy, cho học sinh viết hàm gọi chính nó không có điểm dừng, rồi viết vòng lặp thêm vào danh sách không ngừng. Hai lỗi khác nhau, hai vùng khác nhau.
> 3. Thuộc bảng ở [mục 3](#3-đầy-vùng-nào-báo-lỗi-gì). Đi làm gặp lỗi bộ nhớ là mở lại bảng này.

> [!NOTE]
> **Kiến thức cần có trước:** [Lớp và đối tượng, mục 4](../oop/01-class-and-object.md#4-bộ-nhớ-dữ-liệu-được-lưu-ở-đâu) về stack và heap, [Bài 1: JVM là gì](./01-overview.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. Máy thử có 2 lõi và 8 GB RAM, số byte đo trên JVM 64 bit.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bản đồ](#1-bản-đồ)
2. [Từng vùng, kèm thí nghiệm](#2-từng-vùng-kèm-thí-nghiệm)
3. [Đầy vùng nào, báo lỗi gì?](#3-đầy-vùng-nào-báo-lỗi-gì)
4. [Một đối tượng nặng bao nhiêu?](#4-một-đối-tượng-nặng-bao-nhiêu)
5. [Đặt tham số](#5-đặt-tham-số)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán xem vùng nào?](#7-đoán-xem-vùng-nào)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: bảng theo dõi bộ nhớ](#9-ví-dụ-tổng-hợp-bảng-theo-dõi-bộ-nhớ)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán chú Hai mỗi nhân viên có một **mặt bàn** rộng một mét. Đang gọt cà rốt mà cần pha nước chấm, thì đặt thớt khác **chồng lên**. Pha xong, cất đi, gọt tiếp. Bàn nhỏ, nhưng làm gì cũng ngay trước mặt nên rất nhanh. Bàn của ai người đó dùng, không ai đụng ai.

Có hôm một cậu nhận công thức ghi: *"để làm món A, trước hết hãy làm món A"*. Cậu chồng thớt lên thớt, tới lúc **đổ cả chồng xuống đất**.

Đồ to thì để ở **nhà kho** chung. Ai cần thì ghi vào giấy "bao gạo, kệ số 7" rồi để tờ giấy trên bàn mình. Kho rộng nhưng có hạn. Có tháng ai cũng chở hàng về mà không ai dọn, xe hàng tới không còn chỗ dỡ.

Trên tường là **kệ công thức**: mỗi món một tờ, cả quán dùng chung.

Và có một điều chủ nhà cho thuê hay quên: ngoài kho và bàn, quán còn cần chỗ để xe, nhà vệ sinh, tủ điện. Thuê mặt bằng 100 mét mà làm kho đúng 100 mét thì không có chỗ đứng.

- Mặt bàn là **stack**, mỗi luồng một cái. Đổ chồng thớt là **`StackOverflowError`**.
- Nhà kho là **heap**. Hết chỗ dỡ hàng là **`OutOfMemoryError: Java heap space`**.
- Kệ công thức là **metaspace**.
- Chỗ để xe, tủ điện là phần **ngoài heap**. Vì vậy container không thể cấp RAM đúng bằng `-Xmx`.

![Quán ăn: mỗi nhân viên một mặt bàn, chung một nhà kho và một kệ công thức](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Stack** | Vùng nhớ riêng của mỗi luồng, chứa các lời gọi đang chạy | Mặt bàn của từng người |
| **Stack frame** | Phần của một lời gọi phương thức: tham số, biến cục bộ | Một tấm thớt |
| **Heap** | Vùng chung chứa mọi đối tượng | Nhà kho |
| **Metaspace** | Chứa thông tin về các lớp | Kệ công thức |
| **Code cache** | Chứa lệnh CPU do JIT dịch ra | Những món đã thuộc lòng |
| **Direct memory** | Bộ nhớ ngoài heap, dùng cho đọc ghi mạng và file | Bãi dỡ hàng trước cửa |
| **RSS** | Tổng RAM thật mà tiến trình đang dùng | Diện tích mặt bằng |
| **OOM** | Out Of Memory, hết bộ nhớ | Hết chỗ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3, 7 | Vẽ bản đồ bộ nhớ, đọc hiểu lỗi |
| **Lần hai** | 2.2, 4, 5 | Ước lượng kích thước, đặt tham số cho container |
| **Khi ôn phỏng vấn** | 2.3, 6, 8 | Trả lời câu hỏi về object header, escape analysis |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bản đồ

![Bản đồ bộ nhớ: stack của từng luồng, heap, metaspace, code cache, direct memory, và phần riêng của JVM](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/03-map.png)

| Vùng | Chứa gì | Của ai | Mặc định | Tham số |
| :--- | :--- | :--- | :--- | :--- |
| **Stack** | Biến cục bộ, tham số, địa chỉ quay về | **Mỗi luồng** | 1 MB | `-Xss` |
| **Heap** | Mọi đối tượng, mảng, String Pool | Chung | Tối đa 1/4 RAM | `-Xmx`, `-Xms` |
| **Metaspace** | Thông tin lớp, bytecode | Chung | Không giới hạn | `-XX:MaxMetaspaceSize` |
| **Code cache** | Lệnh do JIT dịch | Chung | Khoảng 240 MB | `-XX:ReservedCodeCacheSize` |
| **Direct memory** | Bộ đệm mạng, file | Chung | Bằng `-Xmx` | `-XX:MaxDirectMemorySize` |
| **PC register** | Đang chạy tới lệnh nào | Mỗi luồng | Vài byte | |

Bốn vùng cuối nằm **ngoài heap**. `-Xmx` chỉ giới hạn heap, không giới hạn cả tiến trình. Đó là câu trả lời cho câu hỏi ở đầu bài.

---

## 2. Từng vùng, kèm thí nghiệm

### 2.1. Stack: sâu bao nhiêu thì đổ?

```java
public class Main {
    static int depth = 0;

    static void dive() {
        depth++;
        dive();
    }

    static void tryDive(String label) {
        depth = 0;
        try {
            dive();
        } catch (StackOverflowError e) {
            System.out.println(label + ": more than 5000 calls deep: " + (depth > 5_000));
        }
    }

    public static void main(String[] args) throws InterruptedException {
        tryDive("main thread");
        int[] small = new int[1];
        Thread t = new Thread(null, () -> {
            tryDive("small stack ");
            small[0] = depth;
        }, "small", 256 * 1024);                          // luồng này chỉ có 256 KB
        t.start();
        t.join();
        System.out.println("still running");
    }
}
```

**Kết quả:**

```text
main thread: more than 5000 calls deep: true
small stack : more than 5000 calls deep: false
still running
```

Trên máy thử nghiệm, stack 1 MB chứa được từ mười nghìn tới hai mươi mấy nghìn lời gọi, tùy phương thức có bao nhiêu biến và JIT đã dịch chưa. Luồng có stack nhỏ thì đổ sớm hơn nhiều.

Gần như mọi `StackOverflowError` đều do **đệ quy không có điểm dừng**. Ba thủ phạm hay gặp trong dự án thật:

- `toString()` của `Order` in ra `Customer`, `toString()` của `Customer` lại in ra danh sách `Order`.
- Chuyển entity có quan hệ hai chiều sang JSON, xem [Spring Data JPA](../../spring-boot/basics/11-relationships-and-flyway.md).
- Getter gọi chính nó: `int getAge() { return getAge(); }`.

Tăng `-Xss` chỉ làm lỗi tới chậm hơn. Hãy đọc stack trace: vài dòng **lặp đi lặp lại** chính là vòng tròn.

### 2.2. Heap: đầy thì sao?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<byte[]> store = new ArrayList<>();
        try {
            while (true) {
                store.add(new byte[1024 * 1024]);          // mỗi lần 1 MB, giữ lại hết
            }
        } catch (OutOfMemoryError e) {
            int stored = store.size();
            store = null;                                  // thả ra thì mới có chỗ để in
            System.out.println("stored more than 20 MB: " + (stored > 20) + ", " + e.getMessage());
        }
    }
}
```

```console
$ java -Xmx64m Main
stored more than 20 MB: true, Java heap space
```

Trước khi ném lỗi, JVM đã cố dọn rác hết sức. `OutOfMemoryError` nghĩa là **mọi thứ trong heap đều đang có người giữ**. Hai khả năng: dữ liệu thật sự lớn (tải cả bảng một triệu dòng), hoặc [rò rỉ](./05-memory-leaks.md).

Heap còn được chia thành vùng trẻ và vùng già để dọn rác cho nhanh, đó là chuyện của [bài 4](./04-garbage-collection.md).

### 2.3. Metaspace và phần còn lại

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.lang.management.ManagementFactory;
import java.lang.management.MemoryPoolMXBean;
import java.lang.management.MemoryType;

public class Main {
    public static void main(String[] args) {
        int classes = ManagementFactory.getClassLoadingMXBean().getLoadedClassCount();
        System.out.println("classes loaded for a tiny program: more than 400? " + (classes > 400));
        for (MemoryPoolMXBean pool : ManagementFactory.getMemoryPoolMXBeans()) {
            if (pool.getType() == MemoryType.NON_HEAP) {
                System.out.println("- " + pool.getName());
            }
        }
    }
}
```

**Kết quả:**

```text
classes loaded for a tiny program: more than 400? true
- CodeHeap 'non-nmethods'
- Metaspace
- CodeHeap 'profiled nmethods'
- Compressed Class Space
- CodeHeap 'non-profiled nmethods'
```

Chương trình vài dòng cũng kéo theo vài trăm lớp của JDK. Ứng dụng Spring Boot nạp hơn mười nghìn lớp, metaspace khoảng 60 tới 100 MB là bình thường.

Metaspace đầy khi chương trình **sinh ra lớp mới không ngừng**, thường do proxy động tạo sai cách hoặc triển khai lại nhiều lần trên một máy chủ không tắt.

---

## 3. Đầy vùng nào, báo lỗi gì?

| Thông báo | Vùng | Nghi ngờ đầu tiên |
| :--- | :--- | :--- |
| `StackOverflowError` | Stack | Đệ quy không dừng |
| `OutOfMemoryError: Java heap space` | Heap | Rò rỉ, hoặc tải quá nhiều dữ liệu một lúc |
| `OutOfMemoryError: GC overhead limit exceeded` | Heap | Gần đầy, JVM dành gần hết thời gian để dọn mà không được gì |
| `OutOfMemoryError: Metaspace` | Metaspace | Sinh lớp không ngừng, hoặc đặt giới hạn quá thấp |
| `OutOfMemoryError: unable to create native thread` | Hệ điều hành | Tạo quá nhiều luồng. Dùng [thread pool](../multithreading/06-executor-service.md) |
| `OutOfMemoryError: Requested array size exceeds VM limit` | Heap | Tính sai độ dài mảng |
| `Cannot reserve ... direct buffer memory` | Ngoài heap | Bộ đệm mạng không được trả lại |
| Tiến trình **biến mất**, mã thoát **137** | Cả tiến trình | Hệ điều hành hoặc Docker giết vì vượt RAM |

Dòng cuối quan trọng và hay gây hoang mang: **không có dòng log nào của Java**, vì Java không kịp nói gì. Xem [Docker bài 8](../../devops/docker/08-production-and-troubleshooting.md).

---

## 4. Một đối tượng nặng bao nhiêu?

### 4.1. Cân thử

JVM cho hỏi luồng hiện tại đã xin bao nhiêu byte. Nhờ vậy cân được từng đối tượng:

```java
import java.lang.management.ManagementFactory;
import java.util.ArrayList;
import java.util.List;
import java.util.function.Supplier;

public class Main {
    static Object sink;
    static final char[] HELLO = {'h', 'e', 'l', 'l', 'o'};

    record Point(int x, int y) {
    }

    static long bytes(Supplier<Object> maker) {
        var mx = (com.sun.management.ThreadMXBean) ManagementFactory.getThreadMXBean();
        for (int i = 0; i < 1000; i++) {
            sink = maker.get();                              // chạy nháp
        }
        long before = mx.getCurrentThreadAllocatedBytes();
        for (int i = 0; i < 1000; i++) {
            sink = maker.get();
        }
        return (mx.getCurrentThreadAllocatedBytes() - before) / 1000;
    }

    public static void main(String[] args) {
        System.out.println("new Object()       " + bytes(Object::new));
        System.out.println("Integer 1000       " + bytes(() -> Integer.valueOf(1000)));
        System.out.println("Point(int, int)    " + bytes(() -> new Point(1, 2)));
        System.out.println("int[0]             " + bytes(() -> new int[0]));
        System.out.println("int[100]           " + bytes(() -> new int[100]));
        System.out.println("String of 5 chars  " + bytes(() -> new String(HELLO)));
        List<Integer> source = new ArrayList<>();
        for (int i = 0; i < 1000; i++) {
            source.add(i + 1000);
        }
        System.out.println("int[1000]          " + bytes(() -> new int[1000]));
        System.out.println("1000 Integer list  " + (bytes(() -> new ArrayList<>(source)) + 1000 * 16));
    }
}
```

**Kết quả:**

```text
new Object()       16
Integer 1000       16
Point(int, int)    24
int[0]             16
int[100]           416
String of 5 chars  48
int[1000]          4016
1000 Integer list  20040
```

### 4.2. Vì sao một con số lại tốn 16 byte?

![Một Integer gồm 12 byte phần đầu và 4 byte dữ liệu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/03-object-layout.png)

Mỗi đối tượng gồm:

| Phần | Kích thước | Để làm gì |
| :--- | :---: | :--- |
| **Header** | 12 byte | Biết nó thuộc lớp nào, có đang bị khóa không, tuổi khi dọn rác |
| **Dữ liệu** | Tùy trường | `int` 4, `long` 8, tham chiếu 4 |
| **Đệm** | 0 tới 7 | Làm tròn lên bội số của **8** |

- `Integer`: 12 + 4 = 16 byte, trong khi `int` chỉ 4.
- `Point(int, int)`: 12 + 8 = 20, làm tròn thành 24.
- Mảng có thêm 4 byte ghi độ dài: `int[100]` là 16 + 400 = 416.
- `String` là hai đối tượng: 24 byte cho chính nó, cộng mảng byte bên trong. Chuỗi 5 chữ là 24 + 24 = 48.

Danh sách 1.000 số `Integer` nặng gấp khoảng **năm lần** `int[1000]`. Với một nghìn số thì chẳng sao, với một trăm triệu số thì là 400 MB so với 2 GB.

> [!NOTE]
> Java 25 cho phép rút header còn 8 byte, và từ Java 27 đó là mặc định. Khi ấy `Point(int, int)` chỉ còn 16 byte.

### 4.3. Ước lượng nhanh cho dự án

Một entity có 10 trường, vài chuỗi ngắn: khoảng **300 tới 500 byte**. Tải 10.000 dòng: 5 MB, thoải mái. Tải một triệu dòng: 500 MB, sập. Vì vậy mới cần **phân trang**, hoặc đọc từng phần bằng stream.

---

## 5. Đặt tham số

### 5.1. Heap

| Tham số | Nghĩa | Lời khuyên |
| :--- | :--- | :--- |
| `-Xmx2g` | Heap tối đa | Luôn đặt khi chạy thật |
| `-Xms2g` | Heap lúc khởi động | Đặt bằng `-Xmx` cho máy chủ để khỏi phải xin thêm giữa chừng |
| `-XX:MaxRAMPercentage=75` | Heap tối đa theo phần trăm RAM | Hợp với container |
| `-XX:+HeapDumpOnOutOfMemoryError` | Hết heap thì chụp lại toàn bộ | **Luôn bật** trên máy chủ, xem [bài 6](./06-tools-and-tuning.md) |

### 5.2. Container: tính cho đủ

Từ Java 10, JVM biết mình đang ở trong container và lấy giới hạn RAM của container để tính. Không đặt gì thì heap tối đa là **một phần tư**: container 1 GB chỉ được 256 MB heap, phí.

![RAM của container chia cho heap, metaspace, code cache, stack các luồng, và phần dự trữ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jvm/03-container.png)

Công thức nhẩm:

> **RAM container ≈ heap + metaspace (100) + code cache (50 tới 100) + số luồng × 1 MB + 100 dự trữ**

Ứng dụng Spring Boot nhỏ với heap 512 MB và 50 luồng: khoảng 512 + 100 + 70 + 50 + 100, tức là nên cấp **800 MB tới 1 GB**. Đặt giới hạn container đúng bằng `-Xmx` thì gần như chắc chắn bị giết với mã 137.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Đối tượng có luôn nằm trên heap không?

Theo đặc tả thì có. Nhưng nhờ **escape analysis** ([bài 1](./01-overview.md#42-jit-tối-ưu-những-gì)), đối tượng không ra khỏi phương thức có thể được JIT xé ra thành các biến rời, không hề được cấp phát. Bạn không điều khiển được chuyện đó, chỉ cần biết là nó có.

### 6.2. PermGen là gì?

Tên cũ của nơi chứa thông tin lớp, có từ Java 7 trở về trước, nằm trong heap và có giới hạn cứng. Java 8 thay bằng **Metaspace**, nằm ngoài heap và tự nới. Đọc bài viết cũ thấy `-XX:MaxPermSize` thì biết là đã lỗi thời.

### 6.3. String Pool nằm ở đâu?

Trong **heap**, từ Java 7. Xem [So sánh và String Pool](../strings/02-string-comparison-and-pool.md).

### 6.4. Biến static nằm ở đâu?

Trong heap, gắn với đối tượng `Class` của lớp đó. Thông tin mô tả lớp thì ở metaspace.

### 6.5. Virtual thread có stack 1 MB không?

Không. Stack của [virtual thread](../multithreading/09-virtual-threads.md) nằm trên heap, bắt đầu từ vài trăm byte và nới dần. Nhờ vậy mở được hàng trăm nghìn cái.

### 6.6. Có nên bắt OutOfMemoryError không?

Hầu như không. Lỗi có thể nổ ở bất kỳ luồng nào, chương trình ở trạng thái không tin được nữa. Tốt nhất là chụp heap, tắt, và để Docker hoặc Kubernetes khởi động lại: thêm `-XX:+ExitOnOutOfMemoryError`.

---

## 7. Đoán xem vùng nào?

Với mỗi thứ, nói nó nằm ở vùng nào, rồi mở đáp án.

```java
class Shop {
    static int count = 0;
    String name = "Tea";

    void open(int hour) {
        int minutes = hour * 60;
        List<String> staff = new ArrayList<>();
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

| Thứ | Vùng |
| :--- | :--- |
| Mô tả lớp `Shop`, bytecode của `open` | Metaspace |
| `count` | Heap, trong đối tượng `Class<Shop>` |
| `name` của từng `Shop` | Heap, trong đối tượng `Shop` |
| Chuỗi `"Tea"` | Heap, trong String Pool |
| `hour`, `minutes`, biến `staff` | Stack, trong frame của `open` |
| Đối tượng `ArrayList` | Heap |
| Bản dịch của `open` khi đã nóng | Code cache |

</details>

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Bắt được StackOverflowError không?

```java
public class Main {
    static int calls = 0;

    static int f(int n) {
        calls++;
        return f(n + 1) + 1;
    }

    public static void main(String[] args) {
        try {
            f(0);
        } catch (Exception e) {
            System.out.println("exception");
        } catch (Error e) {
            System.out.println("error " + e.getClass().getSimpleName() + " " + (calls > 1000));
        }
    }
}
```

**Kết quả:**

```text
error StackOverflowError true
```

Nó là `Error`, không phải `Exception`. Bắt được, nhưng trong dự án thật thì nên sửa đệ quy.

### 8.2. Một luồng hết stack, luồng khác thì sao?

```java
public class Main {
    static void loop() {
        loop();
    }

    public static void main(String[] args) throws InterruptedException {
        Thread t = new Thread(Main::loop);
        t.setUncaughtExceptionHandler((th, e) -> System.out.println("thread died: " + e.getClass().getSimpleName()));
        t.start();
        t.join();
        System.out.println("main is fine");
    }
}
```

**Kết quả:**

```text
thread died: StackOverflowError
main is fine
```

Mỗi luồng một stack riêng. Cái này đổ không ảnh hưởng cái kia. Heap thì ngược lại: đầy là **mọi luồng** cùng gặp nạn.

### 8.3. Đệ quy hay vòng lặp?

```java
public class Main {
    static long sumRecursive(int n) {
        return n == 0 ? 0 : n + sumRecursive(n - 1);
    }

    static long sumLoop(int n) {
        long s = 0;
        for (int i = 1; i <= n; i++) {
            s += i;
        }
        return s;
    }

    public static void main(String[] args) {
        System.out.println(sumRecursive(1_000) + " " + sumLoop(1_000));
        try {
            System.out.println(sumRecursive(10_000_000));
        } catch (StackOverflowError e) {
            System.out.println("too deep, loop gives " + sumLoop(10_000_000));
        }
    }
}
```

**Kết quả:**

```text
500500 500500
too deep, loop gives 50000005000000
```

Đệ quy có điểm dừng đúng vẫn đổ nếu **quá sâu**. Java không tự biến đệ quy thành vòng lặp như một số ngôn ngữ khác.

---

## 9. Ví dụ tổng hợp: bảng theo dõi bộ nhớ

Một lớp nhỏ in tình hình bộ nhớ, đúng thứ mà Actuator và Grafana hiện cho bạn:

```java
import java.lang.management.ManagementFactory;
import java.lang.management.MemoryUsage;
import java.util.ArrayList;
import java.util.List;

class MemoryReport {
    private static String bar(long used, long max) {
        int filled = (int) (used * 20 / max);
        return "[" + "#".repeat(filled) + ".".repeat(20 - filled) + "]";
    }

    static long usedMb() {
        System.gc();
        return ManagementFactory.getMemoryMXBean().getHeapMemoryUsage().getUsed() / (1024 * 1024);
    }

    static void print(String title) {
        long used = usedMb();
        MemoryUsage heap = ManagementFactory.getMemoryMXBean().getHeapMemoryUsage();
        long max = heap.getMax() / (1024 * 1024);
        System.out.printf("%-14s heap %s about %d of %d MB%n", title, bar(used, max), (used + 5) / 10 * 10, max);
    }
}

public class Main {
    public static void main(String[] args) {
        MemoryReport.print("start");
        List<byte[]> data = new ArrayList<>();
        for (int i = 0; i < 50; i++) {
            data.add(new byte[1024 * 1024 - 16]);
        }
        MemoryReport.print("50 MB loaded");
        data.clear();
        MemoryReport.print("released");
        System.out.println("more than one thread even in a tiny program: "
                + (ManagementFactory.getThreadMXBean().getThreadCount() > 1));
    }
}
```

```console
$ java -Xmx100m -XX:+UseSerialGC Main
start          heap [....................] about 0 of 96 MB
50 MB loaded   heap [##########..........] about 50 of 96 MB
released       heap [....................] about 0 of 96 MB
more than one thread even in a tiny program: true
```

Bộ nhớ lên rồi **xuống lại** sau khi thả: khỏe mạnh. Lên mà không bao giờ xuống về mức cũ: dấu hiệu rò rỉ, chủ đề của [bài 5](./05-memory-leaks.md).

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Giới hạn RAM container bằng đúng `-Xmx` | Bị giết, mã 137. Cộng thêm phần ngoài heap |
| 2 | Không đặt gì khi chạy trong container | Chỉ dùng được 1/4 RAM. Đặt `MaxRAMPercentage` |
| 3 | Tăng `-Xss` để chữa `StackOverflowError` | Lỗi tới muộn hơn. Sửa đệ quy |
| 4 | Tăng `-Xmx` để chữa rò rỉ | Sập chậm hơn. Tìm chỗ giữ |
| 5 | `findAll()` trên bảng lớn | Hết heap. Phân trang |
| 6 | `toString` của hai entity gọi nhau | `StackOverflowError`. Bỏ quan hệ ra khỏi `toString` |
| 7 | Tạo một `Thread` cho mỗi yêu cầu | Mỗi luồng 1 MB stack. Dùng thread pool hoặc virtual thread |
| 8 | `catch (OutOfMemoryError e)` rồi chạy tiếp | Trạng thái không đáng tin. Chụp heap rồi khởi động lại |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Mỗi luồng một **stack**. Chung: **heap, metaspace, code cache, direct memory**.
> - `-Xmx` chỉ giới hạn **heap**, tiến trình luôn dùng nhiều hơn.
> - Đệ quy không dừng: `StackOverflowError`. Heap đầy: `OutOfMemoryError: Java heap space`.
> - Mã thoát **137** và không có log: bị giết vì vượt RAM.
> - Mỗi đối tượng có header 12 byte, làm tròn bội 8. `Integer` 16 byte, `int` 4 byte.
> - Container: heap khoảng 60 tới 75% RAM là hợp lý.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Ước lượng

Ước lượng số byte của `record User(long id, int age, String name)`, không tính chuỗi `name`. (Header 12, `long` 8, `int` 4, tham chiếu 4.)

<details>
<summary><b>Gợi ý</b></summary>

Cộng lại rồi làm tròn lên bội số của 8.

</details>

<details>
<summary><b>Lời giải</b></summary>

12 + 8 + 4 + 4 = 28, làm tròn thành **32 byte**. Chuỗi `name` là một đối tượng riêng: 24 byte cho `String` cộng mảng byte bên trong (16 + số ký tự, làm tròn). Tên 5 chữ là thêm 48 byte.

</details>

### 12.2. Vừa: Chẩn đoán

(a) Container 512 MB, `-Xmx512m`, chạy vài giờ thì khởi động lại, log không có lỗi gì. (b) Log có `StackOverflowError`, stack trace lặp hai dòng `Order.toString` và `Customer.toString`. (c) `unable to create native thread` lúc giờ cao điểm. Nêu nguyên nhân và cách sửa.

<details>
<summary><b>Gợi ý</b></summary>

Tra bảng ở mục 3.

</details>

<details>
<summary><b>Lời giải</b></summary>

- (a) Bị giết vì vượt RAM (mã 137): heap 512 MB cộng phần ngoài heap là vượt giới hạn. Hạ `-Xmx` xuống khoảng 320 tới 380 MB, hoặc tăng RAM container.
- (b) Hai `toString` gọi vòng. Bỏ danh sách `orders` ra khỏi `Customer.toString`.
- (c) Mỗi yêu cầu tạo một luồng mới. Dùng thread pool có giới hạn, hoặc virtual thread.

</details>

### 12.3. Khó: Bỏ đệ quy

Viết hàm tính độ sâu của danh sách liên kết 1.000.000 nút. Bản đệ quy sẽ đổ stack. Viết bản dùng vòng lặp, rồi viết hàm đếm số nút của **cây** không dùng đệ quy.

**Kết quả cần in ra** cho danh sách một triệu nút và cây lệch trái 200.000 nút:

```text
1000000
200000
```

<details>
<summary><b>Gợi ý</b></summary>

Với cây, tự quản lý một `Deque`: lấy một nút ra, bỏ các con vào. "Ngăn xếp" của bạn nằm trên heap nên rộng hơn nhiều.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    static class Node {
        Node left;
        Node right;
    }

    static int length(Node head) {
        int n = 0;
        for (Node cur = head; cur != null; cur = cur.left) {
            n++;
        }
        return n;
    }

    static int count(Node root) {
        Deque<Node> todo = new ArrayDeque<>();
        todo.push(root);
        int n = 0;
        while (!todo.isEmpty()) {
            Node cur = todo.pop();
            n++;
            if (cur.left != null) {
                todo.push(cur.left);
            }
            if (cur.right != null) {
                todo.push(cur.right);
            }
        }
        return n;
    }

    static Node chain(int size) {
        Node head = new Node();
        Node cur = head;
        for (int i = 1; i < size; i++) {
            cur.left = new Node();
            cur = cur.left;
        }
        return head;
    }

    public static void main(String[] args) {
        System.out.println(length(chain(1_000_000)));
        System.out.println(count(chain(200_000)));
    }
}
```

Đệ quy dùng stack của luồng (1 MB), vòng lặp với `Deque` dùng heap (hàng GB). Cùng một thuật toán, chỉ đổi nơi cất "việc đang làm dở".

</details>

---

## 13. Câu hỏi ôn tập

### Bản đồ

<details>
<summary><b>Câu 1:</b> Vùng nhớ nào là của riêng từng luồng?</summary>

Stack và PC register. Heap, metaspace, code cache thì dùng chung.

</details>

<details>
<summary><b>Câu 2:</b> Stack chứa gì?</summary>

Các stack frame của những phương thức đang chạy, mỗi frame có tham số, biến cục bộ và nơi quay về.

</details>

<details>
<summary><b>Câu 3:</b> Heap chứa gì?</summary>

Mọi đối tượng và mảng, kể cả String Pool và các biến `static` (gắn với đối tượng `Class`).

</details>

<details>
<summary><b>Câu 4:</b> Metaspace chứa gì, thay cho cái gì?</summary>

Thông tin mô tả lớp và bytecode. Nó thay PermGen từ Java 8, nằm ngoài heap và tự nới.

</details>

<details>
<summary><b>Câu 5:</b> Code cache là gì?</summary>

Nơi cất lệnh CPU mà JIT đã dịch.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao tiến trình dùng nhiều RAM hơn <code>-Xmx</code>?</summary>

`-Xmx` chỉ giới hạn heap. Còn metaspace, code cache, stack của các luồng, direct memory và bản thân JVM.

</details>

### Lỗi

<details>
<summary><b>Câu 7:</b> <code>StackOverflowError</code> thường do đâu?</summary>

Đệ quy không có điểm dừng, hoặc hai phương thức gọi vòng nhau như hai `toString`.

</details>

<details>
<summary><b>Câu 8:</b> Đọc stack trace của lỗi đó thế nào?</summary>

Tìm vài dòng lặp đi lặp lại, đó chính là vòng tròn.

</details>

<details>
<summary><b>Câu 9:</b> Tăng <code>-Xss</code> có chữa được đệ quy vô tận không?</summary>

Không, chỉ làm lỗi tới chậm hơn.

</details>

<details>
<summary><b>Câu 10:</b> <code>Java heap space</code> nghĩa là gì?</summary>

Heap đầy và dọn rác cũng không ra chỗ trống. Hoặc dữ liệu quá lớn, hoặc rò rỉ.

</details>

<details>
<summary><b>Câu 11:</b> <code>GC overhead limit exceeded</code> nghĩa là gì?</summary>

JVM dành gần như toàn bộ thời gian để dọn rác mà thu lại rất ít. Coi như heap đã đầy.

</details>

<details>
<summary><b>Câu 12:</b> <code>unable to create native thread</code> có phải thiếu heap không?</summary>

Không. Hệ điều hành không cho tạo thêm luồng. Giảm số luồng, dùng thread pool hoặc virtual thread.

</details>

<details>
<summary><b>Câu 13:</b> Container thoát với mã 137 và không có log, vì sao?</summary>

Bị hệ điều hành giết vì vượt giới hạn RAM. Java không kịp ghi gì.

</details>

<details>
<summary><b>Câu 14:</b> Một luồng bị <code>StackOverflowError</code> thì các luồng khác có sao không?</summary>

Không, mỗi luồng một stack. Còn heap đầy thì mọi luồng cùng gặp nạn.

</details>

<details>
<summary><b>Câu 15:</b> Có nên bắt <code>OutOfMemoryError</code> rồi chạy tiếp không?</summary>

Không. Trạng thái chương trình không còn đáng tin. Nên chụp heap rồi khởi động lại.

</details>

### Kích thước

<details>
<summary><b>Câu 16:</b> Một đối tượng gồm những phần nào?</summary>

Header 12 byte, dữ liệu các trường, và phần đệm để tròn bội số của 8.

</details>

<details>
<summary><b>Câu 17:</b> <code>int</code> và <code>Integer</code> tốn bao nhiêu byte?</summary>

`int` 4 byte. `Integer` là đối tượng 16 byte, chưa kể tham chiếu trỏ tới nó.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao <code>Point(int, int)</code> là 24 byte chứ không phải 20?</summary>

12 byte header cộng 8 byte dữ liệu là 20, làm tròn lên bội số của 8 thành 24.

</details>

<details>
<summary><b>Câu 19:</b> <code>int[1000]</code> và danh sách 1.000 <code>Integer</code> hơn kém nhau bao nhiêu?</summary>

Khoảng năm lần: 4 KB so với 20 KB, vì mỗi số thành một đối tượng riêng cộng tham chiếu.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao không nên <code>findAll()</code> trên bảng một triệu dòng?</summary>

Mỗi dòng khoảng vài trăm byte trên heap, một triệu dòng là vài trăm MB. Phải phân trang.

</details>

### Tham số

<details>
<summary><b>Câu 21:</b> <code>-Xmx</code> và <code>-Xms</code> là gì?</summary>

Kích thước heap tối đa và lúc khởi động. Máy chủ thường đặt bằng nhau.

</details>

<details>
<summary><b>Câu 22:</b> Mặc định heap tối đa là bao nhiêu?</summary>

Một phần tư RAM của máy, hoặc của container.

</details>

<details>
<summary><b>Câu 23:</b> Đặt heap theo phần trăm RAM bằng tham số nào?</summary>

`-XX:MaxRAMPercentage=75`. Tiện cho container vì đổi RAM không phải sửa lệnh.

</details>

<details>
<summary><b>Câu 24:</b> Container 1 GB nên đặt heap khoảng bao nhiêu?</summary>

Khoảng 600 tới 750 MB, chừa phần còn lại cho metaspace, code cache và stack các luồng.

</details>

<details>
<summary><b>Câu 25:</b> Tham số nào nên luôn bật trên máy chủ để điều tra hết bộ nhớ?</summary>

`-XX:+HeapDumpOnOutOfMemoryError`. Khi hết heap nó tự chụp lại để phân tích.

</details>

### Chi tiết

<details>
<summary><b>Câu 26:</b> Đối tượng có khi nào không nằm trên heap không?</summary>

JIT có thể bỏ việc cấp phát nếu đối tượng không ra khỏi phương thức. Bạn không điều khiển trực tiếp được.

</details>

<details>
<summary><b>Câu 27:</b> Stack mặc định của một luồng là bao nhiêu?</summary>

1 MB trên Linux 64 bit. 1.000 luồng có thể chiếm tới 1 GB địa chỉ nhớ.

</details>

<details>
<summary><b>Câu 28:</b> Virtual thread có tốn 1 MB stack không?</summary>

Không. Stack của nó nằm trên heap, bắt đầu rất nhỏ và nới dần.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao đệ quy sâu một triệu tầng nên viết lại bằng vòng lặp?</summary>

Stack chỉ chứa khoảng vài chục nghìn lời gọi. Vòng lặp với `Deque` cất việc dở trên heap, rộng hơn nhiều.

</details>

<details>
<summary><b>Câu 30:</b> Heap lên cao rồi tụt xuống sau khi dọn rác có đáng lo không?</summary>

Không, đó là bình thường. Đáng lo là mức thấp nhất sau mỗi lần dọn cứ tăng dần.

</details>

---

| [« Bài 2: Nạp lớp](./02-class-loading.md) | [Về đầu trang](#bài-3-các-vùng-nhớ-của-jvm-memory-areas) | [Bài 4: Garbage Collection »](./04-garbage-collection.md) |
| :--- | :---: | ---: |
