# Bài 6: Hàng đợi (Queue và Deque)

> **Java Core · Collections · Bài 6/17**
>
> Hàng đợi giữ sự công bằng: ai tới trước được phục vụ trước. Từ hàng chờ in tài liệu, tin nhắn đang gửi, tới hàng nghìn yêu cầu đổ về một máy chủ, tất cả đều xếp hàng. Bài này học hai interface: **`Queue`**, hàng một đầu vào một đầu ra, và **`Deque`**, hàng mở cả hai đầu. Nhân vật chính là `ArrayDeque`, lớp dùng một mẹo rất đẹp gọi là **mảng vòng**.

**Sau bài này bạn sẽ nắm được:**

- [x] Quy tắc vào trước ra trước, và khác ngăn xếp ở đâu
- [x] Hai nhóm phương thức: `offer`, `poll`, `peek` và `add`, `remove`, `element`
- [x] Dùng `Deque` làm hàng đợi, ngăn xếp, hoặc cả hai
- [x] Mảng vòng hoạt động thế nào, và tự viết được một cái
- [x] Tìm đường ngắn nhất trong mê cung bằng BFS
- [x] Giải các bài cửa sổ trượt và loại dần theo vòng
- [x] Biết `BlockingQueue` giải quyết chuyện gì

**Bản đồ bài học:**

```mermaid
mindmap
  root((Queue và Deque))
    Queue
      Vào trước ra trước
      offer
      poll
      peek
    Deque
      Hai đầu
      Hàng đợi
      Ngăn xếp
    ArrayDeque
      Mảng vòng
      Tự lớn lên
    Bài toán
      Loại dần
      Mê cung BFS
      Cửa sổ trượt
    Nhiều luồng
      BlockingQueue
      Người làm và người dùng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hai hình ảnh cạnh nhau: **chồng đĩa** là ngăn xếp, **hàng người mua vé** là hàng đợi.
> 2. Khi dạy mảng vòng, vẽ 8 ô thành một **vòng tròn** như mặt đồng hồ. Sau 12 giờ là 1 giờ, sau ô 7 là ô 0. Ai cũng hiểu ngay phép `% length`.
> 3. Bài mê cung ở [mục 6.4](#64-đường-ngắn-nhất-trong-mê-cung) rất hợp để diễn trên lớp: kẻ ô dưới sàn, mỗi lượt học sinh bước sang mọi ô kề bên.

> [!NOTE]
> **Kiến thức cần có trước:** [Ngăn xếp](./05-stack.md) và [ArrayList](./03-array-list.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Hàng đợi là gì?](#1-hàng-đợi-là-gì)
2. [Interface Queue](#2-interface-queue)
3. [Interface Deque](#3-interface-deque)
4. [ArrayDeque: mảng vòng](#4-arraydeque-mảng-vòng)
5. [Chọn lớp nào?](#5-chọn-lớp-nào)
6. [Sáu bài toán kinh điển](#6-sáu-bài-toán-kinh-điển)
7. [BlockingQueue: hàng đợi biết chờ](#7-blockingqueue-hàng-đợi-biết-chờ)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: máy gọi số ở phòng khám](#9-ví-dụ-tổng-hợp-máy-gọi-số-ở-phòng-khám)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quầy vé rạp phim, tối thứ bảy. Người mới tới đứng vào **cuối hàng**. Nhân viên gọi người ở **đầu hàng**. Không ai chen ngang, và người tới trước chắc chắn được phục vụ trước. Đó là `Queue`.

Rồi đời thật chen vào. Một người mua xong quay lại: "chị ơi thiếu một vé". Nhân viên cho đứng lại vào **đầu hàng**, bắt họ xếp lại từ cuối thì không công bằng. Một người khác đứng **cuối hàng** sốt ruột, bỏ về. Hàng này vừa có người vào ở đầu, vừa có người ra ở cuối. Đó là `Deque`: hàng đợi mở cả hai đầu.

![Hàng mua vé: người mới vào cuối hàng, người đầu hàng được phục vụ, còn Deque cho vào ra ở cả hai đầu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/06-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Hàng đợi (queue)** | Vào ở cuối, ra ở đầu | Hàng mua vé |
| **FIFO** | *First In, First Out*: vào trước, ra trước | Ai tới trước mua trước |
| **Deque** | *Double Ended Queue*, đọc là "đéc": hàng đợi hai đầu | Hàng mở cả hai đầu |
| **Đầu (head)** | Nơi lấy phần tử ra | Người đang đứng trước quầy |
| **Đuôi (tail)** | Nơi thêm phần tử vào | Người vừa mới tới |
| **`offer`, `poll`** | Vào hàng, ra khỏi hàng | Đứng vào, được gọi tên |
| **Mảng vòng** | Mảng mà sau ô cuối lại quay về ô 0 | Mặt đồng hồ: sau 12 là 1 |
| **BFS** | Tìm theo chiều rộng: xét mọi ô gần trước, ô xa sau | Vết dầu loang |
| **Cửa sổ trượt** | Đoạn có độ dài cố định, dịch dần sang phải | Ô cửa sổ trên toa tàu đang chạy |
| **Chặn (block)** | Luồng đứng chờ tới khi có việc | Đầu bếp ngồi đợi có đơn |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 6.1, 6.2 | Dùng thành thạo `Queue` và `Deque` |
| **Lần hai** | 4, 5, 6.3, 6.4, 9 | Hiểu mảng vòng, giải được bài mê cung |
| **Khi ôn phỏng vấn** | 6.5, 6.6, 7, 8 | Cửa sổ trượt, nhiều luồng và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Hàng đợi là gì?

### 1.1. Vào trước, ra trước

**Hàng đợi** (queue) thêm phần tử ở **đuôi** và lấy ra ở **đầu**. Phần tử vào trước sẽ ra trước, viết tắt là **FIFO** (*First In, First Out*).

![Cùng đưa vào A, B, C: hàng đợi trả ra A, B, C, ngăn xếp trả ra C, B, A](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/06-fifo-lifo.png)

| | Hàng đợi | Ngăn xếp |
| :--- | :--- | :--- |
| Quy tắc | Vào trước ra trước | Vào sau ra trước |
| Thêm ở | Đuôi | Đỉnh |
| Lấy ở | Đầu | Đỉnh |
| Vào A, B, C thì ra | A, B, C | C, B, A |
| Hợp với | Việc phải công bằng, đúng thứ tự | Việc cần quay lại bước gần nhất |

### 1.2. Gặp ở đâu?

| Ở đâu | Cái gì đang xếp hàng |
| :--- | :--- |
| Máy in dùng chung | Các tài liệu chờ in |
| Ứng dụng nhắn tin khi mất mạng | Tin nhắn chờ gửi |
| Máy chủ web | Yêu cầu chờ luồng xử lý |
| Bàn phím | Phím đã gõ mà chương trình chưa kịp đọc |
| Hệ thống lớn (Kafka, RabbitMQ) | Tin nhắn giữa các dịch vụ |

---

## 2. Interface Queue

### 2.1. Ba thao tác chính

```java
import java.util.ArrayDeque;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {
        Queue<String> line = new ArrayDeque<>();
        line.offer("An");                       // vào cuối hàng
        line.offer("Binh");
        line.offer("Chi");
        System.out.println(line);

        System.out.println("next: " + line.peek());      // xem ai tới lượt
        System.out.println("serve " + line.poll());      // mời ra khỏi hàng
        System.out.println("serve " + line.poll());
        System.out.println(line + " size " + line.size());
    }
}
```

**Kết quả:**

```text
[An, Binh, Chi]
next: An
serve An
serve Binh
[Chi] size 1
```

**Theo dõi hàng:** An tới trước nên An được mời trước, đó là **FIFO**: vào trước, ra trước. `peek()` chỉ nhìn nên An vẫn còn trong hàng, `poll()` mới mời An ra. Sau hai lần `poll()`, chỉ còn Chi.

### 2.2. Hai nhóm phương thức

`Queue` có **hai bộ** cho cùng ba việc. Chúng chỉ khác nhau khi **không làm được**:

| Việc | Không được thì ném lỗi | Không được thì trả về giá trị đặc biệt |
| :--- | :--- | :--- |
| Thêm vào đuôi | `add(x)` | `offer(x)` trả về `false` |
| Lấy ra ở đầu | `remove()` | `poll()` trả về `null` |
| Xem phần tử đầu | `element()` | `peek()` trả về `null` |

```java
import java.util.ArrayDeque;
import java.util.NoSuchElementException;
import java.util.Queue;
import java.util.concurrent.ArrayBlockingQueue;

public class Main {
    public static void main(String[] args) {
        Queue<String> empty = new ArrayDeque<>();
        System.out.println(empty.poll() + " " + empty.peek());
        try {
            empty.remove();
        } catch (NoSuchElementException e) {
            System.out.println("remove: NoSuchElementException");
        }

        Queue<String> small = new ArrayBlockingQueue<>(1);     // hàng chỉ có 1 chỗ
        System.out.println(small.offer("A") + " " + small.offer("B"));
        try {
            small.add("C");
        } catch (IllegalStateException e) {
            System.out.println("add: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
null null
remove: NoSuchElementException
true false
add: Queue full
```

`ArrayDeque` tự lớn lên nên không bao giờ đầy, `add` và `offer` như nhau. Sự khác biệt chỉ lộ ra với hàng **có giới hạn** như `ArrayBlockingQueue`.

> [!TIP]
> Mặc định dùng bộ ba **`offer`, `poll`, `peek`**. Hàng rỗng là chuyện bình thường, không phải lỗi.

### 2.3. Xử lý hết hàng đợi

```java
import java.util.ArrayDeque;
import java.util.List;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {
        Queue<String> jobs = new ArrayDeque<>(List.of("print A", "print B"));

        String job;
        while ((job = jobs.poll()) != null) {          // lấy ra, có thì làm, hết thì dừng
            System.out.println("doing " + job);
            if (job.equals("print A")) {
                jobs.offer("staple A");                // việc này sinh thêm việc khác
            }
        }
        System.out.println("done");
    }
}
```

**Kết quả:**

```text
doing print A
doing print B
doing staple A
done
```

Trong lúc xử lý vẫn thêm việc mới vào cuối hàng được. Đây là điểm mạnh so với for-each: nếu dùng for-each mà thêm phần tử thì gặp `ConcurrentModificationException`.

---

## 3. Interface Deque

### 3.1. Hai đầu, đủ bốn hướng

`Deque` kế thừa `Queue` và cho **thêm, lấy, xem ở cả hai đầu**:

![Deque có bốn hướng: thêm đầu, lấy đầu, thêm cuối, lấy cuối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/06-deque-ends.png)

| | Ở đầu | Ở cuối |
| :--- | :--- | :--- |
| Thêm | `offerFirst(x)`, `addFirst(x)` | `offerLast(x)`, `addLast(x)` |
| Lấy ra | `pollFirst()`, `removeFirst()` | `pollLast()`, `removeLast()` |
| Xem | `peekFirst()`, `getFirst()` | `peekLast()`, `getLast()` |

Trong mỗi ô, phương thức đứng trước **không** ném lỗi khi rỗng, phương thức đứng sau thì **có** (riêng `ArrayDeque` không bao giờ đầy, nên hai cách thêm như nhau).

### 3.2. Một Deque, ba vai trò

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    public static void main(String[] args) {
        Deque<Integer> asQueue = new ArrayDeque<>();
        asQueue.offerLast(1);
        asQueue.offerLast(2);
        asQueue.offerLast(3);
        System.out.println("queue: " + asQueue.pollFirst() + " " + asQueue.pollFirst());

        Deque<Integer> asStack = new ArrayDeque<>();
        asStack.push(1);
        asStack.push(2);
        asStack.push(3);
        System.out.println("stack: " + asStack.pop() + " " + asStack.pop());

        Deque<String> recent = new ArrayDeque<>();       // 3 trang xem gần nhất
        for (String page : new String[]{"home", "news", "music", "sports"}) {
            recent.offerFirst(page);
            if (recent.size() > 3) {
                recent.pollLast();                       // bỏ trang cũ nhất
            }
        }
        System.out.println("recent: " + recent);
    }
}
```

**Kết quả:**

```text
queue: 1 2
stack: 3 2
recent: [sports, music, news]
```

Những cái tên khác nhau thật ra là cùng một việc:

| Dùng như ngăn xếp | Dùng như hàng đợi | Tên đầy đủ của Deque |
| :--- | :--- | :--- |
| `push(x)` | | `addFirst(x)` |
| `pop()` | `remove()` | `removeFirst()` |
| `peek()` | `peek()` | `peekFirst()` |
| | `offer(x)` | `offerLast(x)` |
| | `poll()` | `pollFirst()` |

Khi dùng **cả hai đầu**, hãy viết tên đầy đủ có `First`, `Last` để người đọc khỏi phải đoán.

---

## 4. ArrayDeque: mảng vòng

### 4.1. Vấn đề của mảng thường

Lấy ra ở đầu một mảng thường thì phải dồn mọi phần tử sang trái, là `O(n)`. Ở [bài LinkedList](./04-linked-list.md#53-đo-thật), xóa hết 100.000 phần tử từ đầu `ArrayList` mất hơn 400 mili giây.

**Nếu không dồn thì sao?** Để nguyên các phần tử, chỉ dời **vị trí đầu hàng** sang phải. Lấy ra là `O(1)`. Nhưng khi đó các ô bên trái bị bỏ trống, còn bên phải thì sớm muộn cũng hết chỗ.

### 4.2. Cuộn mảng thành vòng tròn

Lời giải: khi đi tới ô cuối cùng thì **quay về ô 0**, nơi đã có chỗ trống. Hãy tưởng tượng mảng được uốn thành một vòng tròn:

![Mảng 8 ô uốn thành vòng tròn như mặt đồng hồ, head và tail cùng chạy theo một chiều](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/06-circular.png)

Chỉ cần một công thức:

```text
ô kế tiếp = (ô hiện tại + 1) % số ô
```

Với 8 ô: `(6 + 1) % 8 = 7`, rồi `(7 + 1) % 8 = 0`. Phép chia lấy dư `%` lo việc quay vòng.

### 4.3. Tự viết hàng đợi vòng

```java
import java.util.Arrays;

class CircularQueue {
    private final String[] data;
    private int head = 0;                    // vị trí người đầu hàng
    private int size = 0;

    CircularQueue(int capacity) {
        data = new String[capacity];
    }

    boolean offer(String item) {
        if (size == data.length) {
            return false;                    // đầy
        }
        int tail = (head + size) % data.length;   // ô trống ngay sau người cuối
        data[tail] = item;
        size++;
        return true;
    }

    String poll() {
        if (size == 0) {
            return null;
        }
        String item = data[head];
        data[head] = null;
        head = (head + 1) % data.length;     // đầu hàng nhích sang ô kế tiếp
        size--;
        return item;
    }

    void print(String action) {
        System.out.printf("%-10s %s head=%d size=%d%n", action, Arrays.toString(data), head, size);
    }
}

public class Main {
    public static void main(String[] args) {
        CircularQueue q = new CircularQueue(4);
        q.offer("A");
        q.offer("B");
        q.offer("C");
        q.print("add ABC");
        q.poll();
        q.poll();
        q.print("poll x2");
        q.offer("D");
        q.offer("E");
        q.print("add DE");
        System.out.println(q.offer("F") + " " + q.offer("G"));
        q.print("add F");
        System.out.println(q.poll() + q.poll() + q.poll() + q.poll());
    }
}
```

**Kết quả:**

```text
add ABC    [A, B, C, null] head=0 size=3
poll x2    [null, null, C, null] head=2 size=1
add DE     [E, null, C, D] head=2 size=3
true false
add F      [E, F, C, D] head=2 size=4
CDEF
```

![Từng bước: A B C vào, A B ra, D vào ô 3, E quay về ô 0](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/06-circular-steps.png)

Nhìn dòng `add DE`: `E` nằm ở ô 0, **trước** `C` và `D` trong mảng, nhưng vẫn là người **cuối hàng**. Thứ tự hàng đợi được tính từ `head`, không phải từ ô 0.

### 4.4. ArrayDeque thật thì sao?

`ArrayDeque` của Java dùng đúng ý tưởng này, thêm hai điều:

- **Thêm được ở cả hai đầu.** Thêm vào đầu là lùi `head` một ô, cũng quay vòng: trước ô 0 là ô cuối.
- **Tự lớn lên khi đầy.** Đo thật trên JDK 21, số ô thay đổi khi thêm dần: 17, 36, 74, 111, 166... Lúc còn nhỏ thì tăng khoảng gấp đôi, lớn rồi thì tăng gấp rưỡi.

Vì vậy mọi thao tác ở hai đầu đều là `O(1)` khấu hao, và không tốn thêm nút nào như `LinkedList`.

---

## 5. Chọn lớp nào?

| Lớp | Bên trong | Giới hạn kích thước | Dùng khi |
| :--- | :--- | :---: | :--- |
| **`ArrayDeque`** | Mảng vòng | Không | **Mặc định** cho hàng đợi và ngăn xếp |
| `LinkedList` | Nút liên kết đôi | Không | Cần chứa `null`, hoặc cần thêm cả thao tác theo vị trí |
| `PriorityQueue` | Heap | Không | Ra theo **mức ưu tiên**, xem [bài 7](./07-priority-queue.md) |
| `ArrayBlockingQueue` | Mảng vòng | **Có** | Nhiều luồng, cần giới hạn số việc đang chờ |
| `LinkedBlockingQueue` | Nút | Tùy chọn | Nhiều luồng |
| `ConcurrentLinkedQueue` | Nút | Không | Nhiều luồng, không cần đứng chờ |

So `ArrayDeque` với `LinkedList` khi dùng làm hàng đợi: đo 2 triệu lượt vào và ra thì `ArrayDeque` nhanh gấp khoảng 2 tới 3 lần ([số liệu ở bài 4](./04-linked-list.md#7-dùng-làm-hàng-đợi-và-ngăn-xếp)).

> [!WARNING]
> `ArrayDeque` **không** có `get(i)`, không chứa `null`, và **không** ghi đè `equals`. Hai `ArrayDeque` cùng nội dung so bằng `equals` vẫn ra `false`. Muốn so nội dung thì đổi sang `List` trước.

---

## 6. Sáu bài toán kinh điển

### 6.1. Loại dần theo vòng

**Đề:** mọi người đứng thành vòng tròn, cứ đếm tới người thứ `k` thì người đó bị loại. Ai còn lại cuối cùng?

**Ý tưởng:** ai chưa tới số `k` thì từ đầu hàng **đi xuống cuối hàng**. Hàng đợi trở thành vòng tròn.

```java
import java.util.ArrayDeque;
import java.util.List;
import java.util.Queue;

public class Main {
    static String lastOne(List<String> names, int k) {
        Queue<String> circle = new ArrayDeque<>(names);
        while (circle.size() > 1) {
            for (int i = 1; i < k; i++) {
                circle.offer(circle.poll());        // chưa tới lượt loại: xuống cuối hàng
            }
            System.out.println("out: " + circle.poll());
        }
        return circle.poll();
    }

    public static void main(String[] args) {
        System.out.println("winner: " + lastOne(List.of("An", "Binh", "Chi", "Dung", "Em"), 3));
    }
}
```

**Kết quả:**

```text
out: Chi
out: An
out: Em
out: Binh
winner: Dung
```

![Đếm tới 3: An và Binh chuyển xuống cuối hàng, Chi bị loại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/06-circle-game.png)

Mẹo `q.offer(q.poll())` dùng cho mọi việc **xoay vòng công bằng**: chia lượt chơi, chia thời gian CPU cho các chương trình.

### 6.2. Số yêu cầu trong 10 giây gần nhất

**Đề:** mỗi khi có người truy cập, cho biết trong 10 giây vừa qua có bao nhiêu lượt. Đây là cách máy chủ chặn người gửi quá nhiều yêu cầu.

**Ý tưởng:** xếp hàng các thời điểm. Thời điểm cũ luôn ở đầu hàng, hết hạn thì mời ra.

```java
import java.util.ArrayDeque;
import java.util.Queue;

class RequestCounter {
    private static final int WINDOW = 10;
    private final Queue<Integer> times = new ArrayDeque<>();

    int hit(int now) {
        times.offer(now);
        while (times.peek() <= now - WINDOW) {     // đầu hàng luôn là lượt cũ nhất
            times.poll();
        }
        return times.size();
    }
}

public class Main {
    public static void main(String[] args) {
        RequestCounter counter = new RequestCounter();
        for (int t : new int[]{1, 4, 9, 12, 15, 40}) {
            System.out.println("second " + t + ": " + counter.hit(t) + " requests");
        }
    }
}
```

**Kết quả:**

```text
second 1: 1 requests
second 4: 2 requests
second 9: 3 requests
second 12: 3 requests
second 15: 3 requests
second 40: 1 requests
```

Vì sao `times.peek()` không cần kiểm tra `null`? Vì vừa mới thêm `now` vào, nên hàng không bao giờ rỗng ở chỗ này.

### 6.3. Chuỗi đối xứng

**Đề:** `racecar` đọc xuôi hay ngược đều như nhau. Kiểm tra một chuỗi có đối xứng không, bỏ qua dấu cách và hoa thường.

**Ý tưởng:** so chữ ở **hai đầu**, giống thì bỏ cả hai rồi so tiếp. Việc cần hai đầu là việc của `Deque`.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    static boolean isPalindrome(String s) {
        Deque<Character> d = new ArrayDeque<>();
        for (char c : s.toLowerCase().toCharArray()) {
            if (Character.isLetterOrDigit(c)) {
                d.offerLast(c);
            }
        }
        while (d.size() > 1) {
            if (!d.pollFirst().equals(d.pollLast())) {
                return false;
            }
        }
        return true;                        // còn 0 hoặc 1 chữ ở giữa
    }

    public static void main(String[] args) {
        System.out.println(isPalindrome("Never odd or even"));
        System.out.println(isPalindrome("queue"));
    }
}
```

**Kết quả:**

```text
true
false
```

**Chạy thử với `racecar`:** hai đầu `r` và `r` giống nhau, bỏ. Còn `aceca`, hai đầu `a` và `a`, bỏ. Còn `cec`, `c` và `c`, bỏ. Còn đúng một chữ `e` ở giữa thì không cần so với ai nữa, kết luận là đối xứng. Với `queue`, ngay lần đầu `q` khác `e` nên dừng luôn.

### 6.4. Đường ngắn nhất trong mê cung

**Đề:** đi từ góc trên trái tới góc dưới phải, mỗi bước sang một ô kề bên, `#` là tường. Ít nhất bao nhiêu bước?

**Ý tưởng: vết dầu loang.** Bắt đầu từ ô xuất phát (0 bước), loang ra mọi ô kề bên (1 bước), rồi mọi ô kề của chúng (2 bước)... Hàng đợi bảo đảm **ô gần luôn được xét trước ô xa**, nên lần đầu chạm tới đích cũng là đường ngắn nhất.

```java
import java.util.ArrayDeque;
import java.util.Queue;

record Cell(int row, int col, int steps) { }

public class Main {
    static int shortestPath(String[] maze) {
        int rows = maze.length;
        int cols = maze[0].length();
        boolean[][] visited = new boolean[rows][cols];
        int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

        Queue<Cell> queue = new ArrayDeque<>();
        queue.offer(new Cell(0, 0, 0));
        visited[0][0] = true;

        while (!queue.isEmpty()) {
            Cell c = queue.poll();
            if (c.row() == rows - 1 && c.col() == cols - 1) {
                return c.steps();                         // tới đích
            }
            for (int[] d : directions) {
                int r = c.row() + d[0];
                int k = c.col() + d[1];
                boolean inside = r >= 0 && r < rows && k >= 0 && k < cols;
                if (inside && !visited[r][k] && maze[r].charAt(k) != '#') {
                    visited[r][k] = true;                 // đánh dấu NGAY khi xếp hàng
                    queue.offer(new Cell(r, k, c.steps() + 1));
                }
            }
        }
        return -1;                                        // loang hết mà không tới đích
    }

    public static void main(String[] args) {
        System.out.println(shortestPath(new String[]{
                "..#.",
                "....",
                "#.#.",
                "...."}));
        System.out.println(shortestPath(new String[]{
                ".#",
                "#."}));
    }
}
```

**Kết quả:**

```text
6
-1
```

![Mỗi ô ghi số bước từ điểm xuất phát, các ô cùng số bước loang ra cùng lúc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/06-bfs.png)

Thuật toán này gọi là **BFS** (*Breadth First Search*, tìm theo chiều rộng). Hai điều phải nhớ:

- **Đánh dấu đã qua ngay khi cho vào hàng**, không đợi tới lúc lấy ra. Nếu không, một ô sẽ bị xếp hàng nhiều lần.
- Thay hàng đợi bằng [ngăn xếp](./05-stack.md#53-đổi-đệ-quy-thành-ngăn-xếp-tự-quản) thì vẫn tới được đích, nhưng **không còn chắc là ngắn nhất**.

### 6.5. Lớn nhất trong cửa sổ trượt

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Đề:** cho dãy số và cửa sổ dài `k`. Mỗi lần cửa sổ trượt một bước, cho biết số lớn nhất bên trong.

**Ý tưởng:** `Deque` giữ những **ứng viên còn cơ hội** làm số lớn nhất, xếp giảm dần. Số mới tới, mọi ứng viên **nhỏ hơn** nó ở cuối hàng hết cơ hội, vì vừa nhỏ hơn vừa sẽ ra khỏi cửa sổ trước.

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;

public class Main {
    static List<Integer> maxOfWindows(int[] a, int k) {
        List<Integer> result = new ArrayList<>();
        Deque<Integer> candidates = new ArrayDeque<>();          // cất vị trí
        for (int i = 0; i < a.length; i++) {
            while (!candidates.isEmpty() && a[candidates.peekLast()] <= a[i]) {
                candidates.pollLast();                           // nhỏ hơn số mới: hết cơ hội
            }
            candidates.offerLast(i);
            if (candidates.peekFirst() <= i - k) {
                candidates.pollFirst();                          // đã trượt ra khỏi cửa sổ
            }
            if (i >= k - 1) {
                result.add(a[candidates.peekFirst()]);           // đầu hàng là số lớn nhất
            }
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(maxOfWindows(new int[]{2, 5, 3, 1, 4, 6}, 3));
    }
}
```

**Kết quả:**

```text
[5, 5, 4, 6]
```

![Cửa sổ dài 3 trượt trên dãy 2 5 3 1 4 6, số lớn nhất lần lượt là 5, 5, 4, 6](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/06-sliding-window.png)

Mỗi vị trí vào hàng một lần và ra nhiều nhất một lần, nên tốc độ là `O(n)`, thay vì `O(n x k)` nếu dò lại từng cửa sổ.

### 6.6. Làm hàng đợi bằng hai ngăn xếp

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Đề:** chỉ có ngăn xếp, hãy tạo ra hàng đợi. Câu này hay được hỏi để xem bạn có hiểu bản chất của cả hai không.

**Ý tưởng:** đảo ngược **hai lần** thì trở lại thứ tự ban đầu. Đổ chồng thứ nhất sang chồng thứ hai là một lần đảo.

```java
import java.util.ArrayDeque;
import java.util.Deque;

class TwoStackQueue<E> {
    private final Deque<E> in = new ArrayDeque<>();
    private final Deque<E> out = new ArrayDeque<>();

    void offer(E x) {
        in.push(x);
    }

    E poll() {
        if (out.isEmpty()) {                 // chỉ đổ khi chồng ra đã hết
            while (!in.isEmpty()) {
                out.push(in.pop());
            }
        }
        return out.poll();
    }
}

public class Main {
    public static void main(String[] args) {
        TwoStackQueue<Integer> q = new TwoStackQueue<>();
        q.offer(1);
        q.offer(2);
        q.offer(3);
        System.out.print(q.poll() + " ");
        q.offer(4);
        System.out.println(q.poll() + " " + q.poll() + " " + q.poll() + " " + q.poll());
    }
}
```

**Kết quả:**

```text
1 2 3 4 null
```

![Chồng vào có 3 trên cùng, đổ sang chồng ra thì 1 lên trên cùng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/06-two-stacks.png)

Có lần `poll` phải đổ cả chồng, nhưng mỗi phần tử chỉ bị đổ **đúng một lần** trong đời, nên trung bình vẫn là `O(1)`.

---

## 7. BlockingQueue: hàng đợi biết chờ

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Trong chương trình nhiều luồng, thường có luồng **tạo ra việc** và luồng **làm việc**. Chuyện gì xảy ra khi người làm nhanh hơn, hàng rỗng? Hoặc người tạo nhanh hơn, việc chất đống?

`BlockingQueue` giải quyết cả hai bằng cách cho luồng **đứng chờ**:

| Phương thức | Khi hàng đầy | Khi hàng rỗng |
| :--- | :--- | :--- |
| `put(x)` | Đứng chờ tới khi có chỗ | |
| `take()` | | Đứng chờ tới khi có việc |

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<String> orders = new ArrayBlockingQueue<>(2);     // quầy chỉ để được 2 đơn

        Thread chef = new Thread(() -> {
            try {
                int cooked = 0;
                while (true) {
                    String order = orders.take();          // rỗng thì đứng chờ
                    if (order.equals("CLOSE")) {
                        break;                             // tín hiệu nghỉ
                    }
                    cooked++;
                }
                System.out.println("Chef cooked " + cooked);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        chef.start();

        for (int i = 1; i <= 5; i++) {
            orders.put("order " + i);                      // đầy thì đứng chờ
        }
        orders.put("CLOSE");
        chef.join();
        System.out.println("Shop closed");
    }
}
```

**Kết quả:**

```text
Chef cooked 5
Shop closed
```

![Phục vụ đặt đơn lên quầy có hai chỗ, đầu bếp lấy đơn xuống, đầy hoặc rỗng thì đứng chờ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/06-blocking.png)

Mô hình này tên là **người sản xuất và người tiêu thụ** (producer, consumer). Nó đứng sau `ExecutorService` của Java, và ở quy mô lớn hơn là Kafka, RabbitMQ. Giới hạn kích thước của hàng rất quan trọng: không có nó, việc đến nhanh hơn việc làm sẽ ăn hết bộ nhớ. Mô hình này được viết từng bước ở [bài 5 phần Đa luồng](../multithreading/05-producer-consumer.md).

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Trộn hai đầu

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    public static void main(String[] args) {
        Deque<Integer> d = new ArrayDeque<>();
        d.offer(1);
        d.push(2);
        d.addLast(3);
        d.offerFirst(4);
        System.out.println(d);
        System.out.println(d.poll() + " " + d.pollLast() + " " + d.pop());
    }
}
```

**Kết quả:**

```text
[4, 2, 1, 3]
4 3 2
```

`offer` và `addLast` thêm vào cuối. `push` và `offerFirst` thêm vào đầu. `poll` và `pop` cùng lấy ở đầu.

### 8.2. Hai hàng giống nhau

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {
        Queue<Integer> a = new ArrayDeque<>(List.of(1, 2));
        Queue<Integer> b = new ArrayDeque<>(List.of(1, 2));
        System.out.println(a.equals(b));
        System.out.println(new ArrayList<>(a).equals(new ArrayList<>(b)));
        System.out.println(new LinkedList<>(a).equals(new LinkedList<>(b)));
    }
}
```

**Kết quả:**

```text
false
true
true
```

`ArrayDeque` không ghi đè `equals` nên so theo địa chỉ. `LinkedList` là một `List` nên so theo nội dung.

### 8.3. Xoay vòng bao nhiêu lần?

```java
import java.util.ArrayDeque;
import java.util.List;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {
        Queue<String> q = new ArrayDeque<>(List.of("A", "B", "C"));
        for (int i = 0; i < 4; i++) {
            q.offer(q.poll());
        }
        System.out.println(q);
    }
}
```

**Kết quả:**

```text
[B, C, A]
```

Xoay 3 lần là về chỗ cũ, lần thứ tư đưa `A` xuống cuối.

---

## 9. Ví dụ tổng hợp: máy gọi số ở phòng khám

**Yêu cầu:**

- Bệnh nhân lấy số và chờ theo thứ tự.
- Bấm "gọi" thì mời người đầu hàng. Người vắng mặt được xếp xuống **cuối hàng**, vắng lần thứ hai thì hủy số.
- Bác sĩ cho đi xét nghiệm, người đó quay lại thì vào **đầu hàng**, không phải chờ lại từ đầu.
- Người ở cuối hàng có thể bỏ về.
- Màn hình hiện 3 người sắp tới lượt.

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Clinic {
    private final Deque<String> line = new ArrayDeque<>();
    private final Set<String> missedOnce = new HashSet<>();

    void checkIn(String name) {
        line.offerLast(name);
    }

    void returnFromTest(String name) {
        line.offerFirst(name);                       // được ưu tiên quay lại
    }

    String lastLeaves() {
        return line.pollLast();
    }

    String call(Set<String> inRoom) {                // những người đang có mặt
        while (!line.isEmpty()) {
            String next = line.pollFirst();
            if (inRoom.contains(next)) {
                return next;
            }
            if (missedOnce.add(next)) {              // true: vắng lần đầu
                System.out.println("  " + next + " is absent, moved to the end");
                line.offerLast(next);
            } else {
                System.out.println("  " + next + " is absent again, cancelled");
            }
        }
        return null;
    }

    List<String> screen() {
        List<String> top = new ArrayList<>();
        for (String name : line) {                   // duyệt từ đầu hàng, không lấy ra
            if (top.size() == 3) {
                break;
            }
            top.add(name);
        }
        return top;
    }
}

public class Main {
    public static void main(String[] args) {
        Clinic clinic = new Clinic();
        for (String name : List.of("An", "Binh", "Chi", "Dung", "Em")) {
            clinic.checkIn(name);
        }
        System.out.println("screen " + clinic.screen());

        Set<String> present = Set.of("An", "Chi", "Dung", "Em");      // Binh đi ra ngoài
        System.out.println("called " + clinic.call(present));
        System.out.println("called " + clinic.call(present));

        clinic.returnFromTest("An");
        System.out.println("screen " + clinic.screen());

        System.out.println("called " + clinic.call(present));
        clinic.checkIn("Giang");
        System.out.println(clinic.lastLeaves() + " leaves");
        System.out.println("called " + clinic.call(present));
        System.out.println("called " + clinic.call(present));
        System.out.println("called " + clinic.call(present));
    }
}
```

**Kết quả:**

```text
screen [An, Binh, Chi]
called An
  Binh is absent, moved to the end
called Chi
screen [An, Dung, Em]
called An
Giang leaves
called Dung
called Em
  Binh is absent again, cancelled
called null
```

**Nhìn lại:**

- Bốn tình huống thực tế khớp đúng bốn hướng của `Deque`: vào cuối, ra đầu, vào đầu, ra cuối.
- `call` dùng `while` vì một lần bấm nút có thể phải bỏ qua nhiều người vắng. Hai lần vắng thì hủy, nhờ vậy vòng lặp chắc chắn dừng, kể cả khi mọi người đều đi vắng.
- `screen` duyệt bằng for-each nên **không** làm mất ai khỏi hàng.

**Tự thử thêm:** ước tính thời gian chờ của từng người, và thêm hàng ưu tiên cho người già. Gợi ý cho phần ưu tiên: đọc [bài 7](./07-priority-queue.md).

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `int x = queue.poll()` khi hàng có thể rỗng | `NullPointerException` khi đổi `null` thành `int`. Kiểm tra trước |
| 2 | Dùng `ArrayList` làm hàng đợi với `remove(0)` | `O(n)` mỗi lần. Dùng `ArrayDeque` |
| 3 | Trộn `push` với `offer` trên cùng một `Deque` | Phần tử vào hai đầu khác nhau. Viết rõ `First`, `Last` |
| 4 | Thêm phần tử trong for-each | `ConcurrentModificationException`. Dùng `while` với `poll()` |
| 5 | Bỏ `null` vào `ArrayDeque` | `NullPointerException` |
| 6 | So hai `ArrayDeque` bằng `equals` | Luôn `false`. Đổi sang `List` rồi so |
| 7 | BFS: đánh dấu đã qua lúc lấy ra | Một ô bị xếp hàng nhiều lần, rất chậm |
| 8 | BFS: quên đánh dấu ô xuất phát | Đi vòng lại ô đầu |
| 9 | Mảng vòng: quên `% length` | `ArrayIndexOutOfBoundsException` |
| 10 | Hàng đợi nhiều luồng dùng `ArrayDeque` | Mất dữ liệu. Dùng `BlockingQueue` |
| 11 | `BlockingQueue` không đặt giới hạn | Việc chất đống tới hết bộ nhớ |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Queue**: vào ở đuôi, ra ở đầu, **vào trước ra trước** (FIFO).
> - Dùng bộ ba **`offer`, `poll`, `peek`**. Bộ `add`, `remove`, `element` ném lỗi khi không làm được.
> - **Deque**: thêm và lấy ở cả hai đầu, dùng được như hàng đợi lẫn ngăn xếp.
> - Mặc định chọn **`ArrayDeque`**. Bên trong là **mảng vòng**: `(i + 1) % length`.
> - Lấy ra không phải dồn phần tử, chỉ dời vị trí `head`, nên là `O(1)`.
> - Xoay vòng công bằng: `q.offer(q.poll())`.
> - **BFS** với hàng đợi tìm đường **ngắn nhất**. Đánh dấu ngay khi cho vào hàng.
> - Cửa sổ trượt: `Deque` giữ các ứng viên giảm dần.
> - Nhiều luồng: **`BlockingQueue`**, `put` chờ khi đầy, `take` chờ khi rỗng.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Đoán kết quả: hai nhóm phương thức

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.NoSuchElementException;

public class Main {
    public static void main(String[] args) {
        Deque<String> line = new ArrayDeque<>();
        System.out.println(line.poll());
        try {
            line.remove();
        } catch (NoSuchElementException e) {
            System.out.println("Nobody is waiting");
        }

        line.offer("An");
        line.offer("Binh");
        line.offerFirst("VIP");
        System.out.println(line.peek() + " " + line.size());
        System.out.println(line.pollLast() + " " + line);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Khi hàng rỗng: `poll` trả về `null`, `remove` ném lỗi. `offerFirst` cho chen lên đầu.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
null
Nobody is waiting
VIP 3
Binh [VIP, An]
```

`peek()` chỉ nhìn nên kích thước vẫn là 3. `pollLast()` lấy người đứng cuối, điều mà một hàng đợi bình thường không cho phép: đây là khả năng riêng của `Deque`.

</details>

### 12.2. Vừa: Máy in dùng chung

Phòng có một máy in. Mỗi lượt máy chỉ in được **2 trang**. Tài liệu chưa in xong thì phải quay lại cuối hàng để nhường người khác. Cho biết thứ tự hoàn thành của: `A` 3 trang, `B` 1 trang, `C` 4 trang.

**Kết quả cần in ra:**

```text
Turn 2: B done
Turn 4: A done
Turn 5: C done
```

<details>
<summary><b>Gợi ý</b></summary>

Lấy tài liệu ở đầu hàng ra, trừ 2 trang. Còn trang thì cho vào cuối hàng, hết thì in ra là xong. Dùng `record Job(String name, int pages)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayDeque;
import java.util.Queue;

record Job(String name, int pages) {
}

public class Main {
    public static void main(String[] args) {
        Queue<Job> queue = new ArrayDeque<>();
        queue.offer(new Job("A", 3));
        queue.offer(new Job("B", 1));
        queue.offer(new Job("C", 4));

        int turn = 0;
        while (!queue.isEmpty()) {
            Job job = queue.poll();
            turn++;
            int left = job.pages() - 2;
            if (left > 0) {
                queue.offer(new Job(job.name(), left));
            } else {
                System.out.println("Turn " + turn + ": " + job.name() + " done");
            }
        }
    }
}
```

Cách chia lượt này gọi là **round-robin**. Hệ điều hành cũng chia thời gian CPU cho các chương trình theo ý tưởng này, nhờ vậy một chương trình nặng không làm các chương trình khác đứng im.

</details>

### 12.3. Khó: Quả cam chín

Một khay cam: `2` là quả hỏng, `1` là quả tươi, `0` là ô trống. Mỗi phút, quả hỏng làm hỏng các quả tươi ở **bốn ô kề cạnh**. Sau mấy phút thì không còn quả tươi? Trả về `-1` nếu có quả không bao giờ hỏng.

**Kết quả cần in ra** cho hai khay `{{2,1,1},{1,1,0},{0,1,1}}` và `{{2,0,1}}`:

```text
4
-1
```

<details>
<summary><b>Gợi ý</b></summary>

Giống bài mê cung ở [mục 6.4](#64-đường-ngắn-nhất-trong-mê-cung), nhưng có **nhiều điểm xuất phát**: cho mọi quả hỏng vào hàng đợi ngay từ đầu. Mỗi phút xử lý đúng số quả đang có trong hàng lúc đó.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayDeque;
import java.util.Queue;

public class Main {
    static int minutes(int[][] grid) {
        Queue<int[]> queue = new ArrayDeque<>();
        int fresh = 0;
        for (int r = 0; r < grid.length; r++) {
            for (int c = 0; c < grid[0].length; c++) {
                if (grid[r][c] == 2) {
                    queue.offer(new int[] {r, c});
                } else if (grid[r][c] == 1) {
                    fresh++;
                }
            }
        }

        int[][] steps = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int time = 0;
        while (!queue.isEmpty() && fresh > 0) {
            time++;
            for (int i = queue.size(); i > 0; i--) {        // đúng những quả hỏng của phút này
                int[] cell = queue.poll();
                for (int[] step : steps) {
                    int r = cell[0] + step[0];
                    int c = cell[1] + step[1];
                    boolean inside = r >= 0 && r < grid.length && c >= 0 && c < grid[0].length;
                    if (inside && grid[r][c] == 1) {
                        grid[r][c] = 2;
                        fresh--;
                        queue.offer(new int[] {r, c});
                    }
                }
            }
        }
        return fresh == 0 ? time : -1;
    }

    public static void main(String[] args) {
        System.out.println(minutes(new int[][] {{2, 1, 1}, {1, 1, 0}, {0, 1, 1}}));
        System.out.println(minutes(new int[][] {{2, 0, 1}}));
    }
}
```

Chi tiết dễ sai: `int i = queue.size()` phải được chốt **trước** khi thêm quả mới. Viết `i < queue.size()` trong điều kiện lặp thì hàng cứ dài ra và phút này lẫn với phút sau.

</details>

---

## 13. Câu hỏi ôn tập

### Queue

<details>
<summary><b>Câu 1:</b> Hàng đợi hoạt động theo quy tắc nào? Khác ngăn xếp ở đâu?</summary>

FIFO: vào trước ra trước. Hàng đợi thêm ở đuôi, lấy ở đầu. Ngăn xếp thêm và lấy ở cùng một đầu nên vào sau ra trước.

</details>

<details>
<summary><b>Câu 2:</b> <code>offer</code>, <code>poll</code>, <code>peek</code> khác <code>add</code>, <code>remove</code>, <code>element</code> thế nào?</summary>

Khi không làm được, bộ đầu trả về `false` hoặc `null`, bộ sau ném lỗi.

</details>

<details>
<summary><b>Câu 3:</b> <code>poll()</code> và <code>peek()</code> khác nhau thế nào?</summary>

`poll()` lấy phần tử đầu ra khỏi hàng, `peek()` chỉ xem. Hàng rỗng thì cả hai đều trả về `null`. Hai bản ném lỗi tương ứng là `remove()` và `element()`.

</details>

<details>
<summary><b>Câu 4:</b> Với <code>ArrayDeque</code>, <code>add</code> và <code>offer</code> có khác nhau không?</summary>

Kết quả như nhau, vì `ArrayDeque` tự lớn lên nên không bao giờ đầy. Khác biệt chỉ thấy ở hàng có giới hạn như `ArrayBlockingQueue`.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao <code>int x = q.poll();</code> có thể gây <code>NullPointerException</code>?</summary>

Hàng rỗng thì `poll()` trả về `null`, và Java không đổi `null` thành `int` được.

</details>

<details>
<summary><b>Câu 6:</b> Vừa xử lý hàng đợi vừa thêm việc mới vào thì dùng vòng lặp nào?</summary>

`while ((x = q.poll()) != null)` hoặc `while (!q.isEmpty())`. For-each sẽ ném `ConcurrentModificationException`.

</details>

### Deque

<details>
<summary><b>Câu 7:</b> Deque là gì?</summary>

Hàng đợi hai đầu: thêm, lấy, xem được ở cả đầu lẫn cuối. `Deque` kế thừa `Queue`.

</details>

<details>
<summary><b>Câu 8:</b> <code>push(x)</code> trên <code>Deque</code> tương đương phương thức nào?</summary>

`addFirst(x)`. `pop()` tương đương `removeFirst()`. Vì vậy một `Deque` dùng được làm ngăn xếp: thêm và lấy cùng ở một đầu.

</details>

<details>
<summary><b>Câu 9:</b> Giữ danh sách 10 mục xem gần nhất bằng <code>Deque</code> thế nào?</summary>

`offerFirst(x)` khi có mục mới, nếu `size() > 10` thì `pollLast()` để bỏ mục cũ nhất.

</details>

<details>
<summary><b>Câu 10:</b> Kiểm tra chuỗi đối xứng bằng <code>Deque</code> ra sao?</summary>

Cho mọi chữ vào, rồi lặp: lấy một chữ ở đầu và một chữ ở cuối, khác nhau thì không đối xứng. Dừng khi còn 0 hoặc 1 chữ.

</details>

### ArrayDeque và mảng vòng

<details>
<summary><b>Câu 11:</b> Vì sao không dùng <code>ArrayList</code> làm hàng đợi?</summary>

`remove(0)` phải dồn mọi phần tử, là `O(n)`. Hàng dài thì rất chậm.

</details>

<details>
<summary><b>Câu 12:</b> Mảng vòng giải quyết vấn đề gì?</summary>

Lấy phần tử đầu mà không phải dồn: chỉ dời vị trí `head`. Khi tới cuối mảng thì quay về ô 0 để dùng lại các ô đã trống.

</details>

<details>
<summary><b>Câu 13:</b> Viết công thức tìm ô kế tiếp và ô trống ở đuôi trong mảng vòng.</summary>

Ô kế tiếp: `(i + 1) % n`. Ô trống ở đuôi: `(head + size) % n`.

</details>

<details>
<summary><b>Câu 14:</b> Mảng 5 ô, <code>head = 3</code>, <code>size = 4</code>. Phần tử nằm ở những ô nào?</summary>

Ô 3, 4, 0, 1. Ô trống là ô 2, vì `(3 + 4) % 5 = 2`. Đây là mảng vòng: hết ô cuối thì quay lại ô 0. Phép `%` lo phần quay vòng đó.

</details>

<details>
<summary><b>Câu 15:</b> So sánh <code>ArrayDeque</code> với <code>LinkedList</code> khi làm hàng đợi.</summary>

Cả hai đều `O(1)` ở hai đầu. `ArrayDeque` nhanh hơn, tốn ít bộ nhớ hơn, nhưng không chứa `null` và không lấy theo vị trí được.

</details>

<details>
<summary><b>Câu 16:</b> Hai <code>ArrayDeque</code> cùng nội dung có <code>equals</code> không?</summary>

Không, vì `ArrayDeque` không ghi đè `equals`. Đổi sang `ArrayList` rồi so.

</details>

### Bài toán

<details>
<summary><b>Câu 17:</b> <code>q.offer(q.poll())</code> làm gì, dùng khi nào?</summary>

Đưa người đầu hàng xuống cuối hàng. Dùng cho các việc xoay vòng: chia lượt, trò chơi loại dần.

</details>

<details>
<summary><b>Câu 18:</b> BFS là gì, vì sao dùng hàng đợi?</summary>

Duyệt theo chiều rộng: xét hết các ô cách 1 bước, rồi 2 bước... Hàng đợi bảo đảm ô gần được xét trước ô xa.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao BFS tìm được đường ngắn nhất?</summary>

Vì các ô được xét theo số bước tăng dần, nên lần đầu tiên chạm tới đích là với số bước ít nhất. Điều này đúng khi mỗi bước tốn như nhau.

</details>

<details>
<summary><b>Câu 20:</b> Trong BFS nên đánh dấu đã qua lúc nào?</summary>

Ngay khi cho vào hàng đợi. Đợi tới lúc lấy ra thì một ô có thể bị cho vào hàng nhiều lần.

</details>

<details>
<summary><b>Câu 21:</b> Thay hàng đợi bằng ngăn xếp trong bài mê cung thì sao?</summary>

Thành DFS. Vẫn tìm được đường nếu có, nhưng không chắc là đường ngắn nhất.

</details>

<details>
<summary><b>Câu 22:</b> Đếm số yêu cầu trong 10 giây gần nhất bằng hàng đợi thế nào?</summary>

Mỗi yêu cầu cho thời điểm vào cuối hàng, rồi bỏ khỏi đầu hàng các thời điểm đã quá 10 giây. Số phần tử còn lại là câu trả lời.

</details>

<details>
<summary><b>Câu 23:</b> Bài lớn nhất trong cửa sổ trượt: <code>Deque</code> chứa gì?</summary>

Vị trí của các ứng viên có giá trị giảm dần. Phần tử đầu luôn là số lớn nhất của cửa sổ hiện tại.

</details>

<details>
<summary><b>Câu 24:</b> Làm hàng đợi bằng hai ngăn xếp thế nào? Tốc độ?</summary>

Thêm thì `push` vào chồng thứ nhất. Lấy ra thì `pop` ở chồng thứ hai, chồng này rỗng thì đổ hết chồng thứ nhất sang. Trung bình `O(1)`, vì mỗi phần tử chỉ bị đổ một lần.

</details>

<details>
<summary><b>Câu 25:</b> Trong bài trên, vì sao chỉ đổ khi chồng thứ hai rỗng?</summary>

Nếu đổ khi còn phần tử, các phần tử mới sẽ nằm đè lên phần tử cũ và ra trước, sai thứ tự.

</details>

### Nhiều luồng và lựa chọn

<details>
<summary><b>Câu 26:</b> <code>BlockingQueue</code> khác <code>Queue</code> thường ở điểm nào?</summary>

An toàn khi nhiều luồng cùng dùng, và biết chờ: `put` đứng chờ khi hàng đầy, `take` đứng chờ khi hàng rỗng.

</details>

<details>
<summary><b>Câu 27:</b> Mô hình người sản xuất và người tiêu thụ là gì?</summary>

Một nhóm luồng tạo việc và đưa vào hàng đợi, nhóm khác lấy việc ra làm. Hai bên không cần biết nhau và chạy với tốc độ khác nhau.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao nên đặt giới hạn cho hàng đợi việc?</summary>

Để khi việc đến nhanh hơn khả năng xử lý thì bên tạo việc phải chậm lại, thay vì chất đống tới hết bộ nhớ.

</details>

<details>
<summary><b>Câu 29:</b> Hàng đợi trong chương trình một luồng nên chọn lớp nào? Nhiều luồng thì sao?</summary>

Một luồng: `ArrayDeque`. Nhiều luồng: `ArrayBlockingQueue`, `LinkedBlockingQueue`, hoặc `ConcurrentLinkedQueue` nếu không cần chờ.

</details>

<details>
<summary><b>Câu 30:</b> <code>PriorityQueue</code> có phải FIFO không?</summary>

Không. Nó là một `Queue` nhưng lấy ra phần tử có mức ưu tiên cao nhất, không phải phần tử vào trước.

</details>

---

| [« Bài 5: Ngăn xếp (Stack)](./05-stack.md) | [Về đầu trang](#bài-6-hàng-đợi-queue-và-deque) | [Bài 7: Hàng đợi ưu tiên (PriorityQueue) »](./07-priority-queue.md) |
| :--- | :---: | ---: |
