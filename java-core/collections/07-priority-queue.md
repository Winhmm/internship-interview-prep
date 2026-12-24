# Bài 7: Hàng đợi ưu tiên (PriorityQueue)

> **Java Core · Collections · Bài 7/17**
>
> Có những hàng đợi mà "ai tới trước phục vụ trước" lại là sai: phòng cấp cứu, danh sách việc có hạn nộp, chuyến xe sắp chạy. `PriorityQueue` lấy ra phần tử **quan trọng nhất**, bất kể vào lúc nào. Bên trong nó là một cấu trúc rất thông minh tên là **heap**: không sắp xếp toàn bộ, chỉ sắp xếp vừa đủ để lúc nào cũng biết ai đứng đầu.

**Sau bài này bạn sẽ nắm được:**

- [x] `PriorityQueue` khác `Queue` thường ở đâu
- [x] Đặt mức ưu tiên bằng `Comparator`, kể cả khi hai phần tử ngang nhau
- [x] Vì sao in ra lại thấy "lộn xộn", và đó không phải lỗi
- [x] Heap là gì, thêm và lấy ra diễn ra thế nào
- [x] Tự viết một heap nhỏ
- [x] Bốn dạng bài kinh điển: K phần tử lớn nhất, gộp nhiều danh sách, xếp phòng họp, trung vị
- [x] Khi nào nên sắp xếp luôn, khi nào nên dùng `PriorityQueue`

**Bản đồ bài học:**

```mermaid
mindmap
  root((PriorityQueue))
    Quy tắc
      Ưu tiên ra trước
      Nhỏ nhất đứng đầu
      Comparator
    Hiểu lầm
      In ra không theo thứ tự
      Ngang nhau thì sao
      Sửa phần tử
    Heap
      Cây trong mảng
      Nổi lên
      Chìm xuống
    Tốc độ
      Thêm log n
      Lấy log n
      Xem 1 bước
    Bài toán
      Top K
      Gộp K danh sách
      Phòng họp
      Trung vị
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ một câu: **`PriorityQueue` chỉ bảo đảm phần tử đứng đầu**. Phần còn lại không được sắp xếp, và nó không hứa điều đó.
> 2. Khi dạy heap, hãy dùng hình ảnh **giải đấu**: cha phải "thắng" hai con của mình. Người vô địch ở trên cùng, nhưng người đứng thứ nhì và thứ ba chưa chắc nằm ở đâu.
> 3. Cho lớp chạy thử [mục 3.1](#31-in-ra-không-theo-thứ-tự) trước khi giảng heap. Cảm giác "sao lạ vậy?" làm phần giải thích dễ vào hơn nhiều.

> [!NOTE]
> **Kiến thức cần có trước:** [Queue và Deque](./06-queue-and-deque.md), và [Comparable, Comparator](../oop/08-interface.md#8-comparable-và-comparator).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [PriorityQueue là gì?](#1-priorityqueue-là-gì)
2. [Đặt mức ưu tiên](#2-đặt-mức-ưu-tiên)
3. [Hai hiểu lầm lớn](#3-hai-hiểu-lầm-lớn)
4. [Bên trong: heap](#4-bên-trong-heap)
5. [Tốc độ](#5-tốc-độ)
6. [Bốn dạng bài kinh điển](#6-bốn-dạng-bài-kinh-điển)
7. [PriorityQueue, sắp xếp, hay TreeSet?](#7-priorityqueue-sắp-xếp-hay-treeset)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: phòng cấp cứu](#9-ví-dụ-tổng-hợp-phòng-cấp-cứu)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Phòng cấp cứu, 9 giờ tối. Người đầu tiên bị đứt tay nhẹ. Mười phút sau có người gãy chân. Rồi một ca đau tim được đưa vào.

Nếu xếp hàng theo thứ tự tới, ca đau tim phải chờ sau cùng. Không bệnh viện nào làm vậy. Y tá đánh giá từng người khi vào cửa, cho một **mức độ nghiêm trọng**, và bác sĩ luôn khám người **nặng nhất trước**. Hai người nặng như nhau thì ai tới trước khám trước.

Để ý là y tá **không cần xếp hạng cả phòng** từ 1 tới 50. Chị chỉ cần trả lời đúng một câu hỏi: "ai tiếp theo?". `PriorityQueue` cũng lười một cách khôn ngoan như vậy.

![Phòng cấp cứu: ca đau tim tới sau nhưng được khám đầu tiên](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Mức ưu tiên (priority)** | Quyết định ai ra trước | Mức độ nghiêm trọng của bệnh nhân |
| **Heap (đống)** | Cây mà cha luôn "hơn" con | Sơ đồ giải đấu |
| **Min heap** | Heap có số **nhỏ nhất** ở trên cùng | Bảng thi chạy: thời gian ít nhất đứng đầu |
| **Max heap** | Heap có số **lớn nhất** ở trên cùng | Bảng điểm: điểm cao nhất đứng đầu |
| **Gốc (root)** | Phần tử trên cùng của cây | Nhà vô địch |
| **Nổi lên (sift up)** | Phần tử mới đổi chỗ dần lên trên | Nhân viên giỏi được thăng chức từng bậc |
| **Chìm xuống (sift down)** | Phần tử ở gốc đổi chỗ dần xuống dưới | Người ngồi nhầm ghế sếp bị đưa về đúng chỗ |
| **Comparator** | Quy tắc so hai phần tử, ai trước ai sau | Bảng tiêu chí của y tá |
| **Trung vị (median)** | Số đứng chính giữa khi xếp theo thứ tự | Học sinh có chiều cao ở giữa lớp |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 6.1 | Dùng đúng `PriorityQueue` và tránh các hiểu lầm |
| **Lần hai** | 4, 5, 6.3, 7, 9 | Hiểu heap, biết khi nào nên dùng |
| **Khi ôn phỏng vấn** | 6.2, 6.4, 8 | Giải các bài khó và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. PriorityQueue là gì?

### 1.1. Quan trọng hơn thì ra trước

`PriorityQueue` cài đặt interface `Queue`, nên vẫn dùng `offer`, `poll`, `peek`. Khác biệt duy nhất: `poll()` trả về phần tử **có ưu tiên cao nhất**, không phải phần tử vào trước.

```java
import java.util.ArrayDeque;
import java.util.PriorityQueue;
import java.util.Queue;

public class Main {
    static void test(String name, Queue<Integer> q) {
        for (int x : new int[]{30, 10, 40, 20}) {
            q.offer(x);
        }
        System.out.print(name);
        while (!q.isEmpty()) {
            System.out.print(q.poll() + " ");
        }
        System.out.println();
    }

    public static void main(String[] args) {
        test("ArrayDeque:    ", new ArrayDeque<>());
        test("PriorityQueue: ", new PriorityQueue<>());
    }
}
```

**Kết quả:**

```text
ArrayDeque:    30 10 40 20 
PriorityQueue: 10 20 30 40
```

![Cùng thêm 30, 10, 40, 20: hàng đợi thường trả đúng thứ tự vào, hàng đợi ưu tiên trả từ nhỏ tới lớn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-vs-queue.png)

> [!IMPORTANT]
> Mặc định, phần tử **nhỏ nhất** có ưu tiên cao nhất. Nghe hơi ngược, nhưng hãy nghĩ tới "hạng 1, hạng 2, hạng 3": số nhỏ thì đứng trước.

### 1.2. Đặc điểm

| Đặc điểm | |
| :--- | :--- |
| Thứ tự lấy ra | Theo ưu tiên |
| Thứ tự khi in hoặc duyệt | **Không** theo thứ tự nào đáng tin |
| Phần tử trùng | Cho phép |
| `null` | Không cho phép |
| Giới hạn kích thước | Không, tự lớn lên |
| Phần tử phải | So sánh được: có `Comparable`, hoặc đưa `Comparator` |
| An toàn khi nhiều luồng | Không. Dùng `PriorityBlockingQueue` |

---

## 2. Đặt mức ưu tiên

### 2.1. Lớn nhất ra trước

```java
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Integer> biggestFirst = new PriorityQueue<>(Comparator.reverseOrder());
        biggestFirst.addAll(List.of(30, 10, 40, 20));
        System.out.println(biggestFirst.poll() + " " + biggestFirst.poll());

        PriorityQueue<String> shortestFirst = new PriorityQueue<>(Comparator.comparingInt(String::length));
        shortestFirst.addAll(List.of("banana", "fig", "apple"));
        System.out.println(shortestFirst.poll() + " " + shortestFirst.poll());
    }
}
```

**Kết quả:**

```text
40 30
fig apple
```

`Comparator` trả lời câu hỏi "ai đứng trước?". Ai đứng trước thì ra trước.

### 2.2. Với đối tượng của bạn

```java
import java.util.Comparator;
import java.util.PriorityQueue;

record Task(String title, int daysLeft) { }

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Task> tasks = new PriorityQueue<>(Comparator.comparingInt(Task::daysLeft));
        tasks.offer(new Task("Essay", 7));
        tasks.offer(new Task("Java homework", 1));
        tasks.offer(new Task("Slides", 3));

        System.out.println("Most urgent: " + tasks.peek().title());
        while (!tasks.isEmpty()) {
            Task t = tasks.poll();
            System.out.println(t.daysLeft() + " day(s): " + t.title());
        }
    }
}
```

**Kết quả:**

```text
Most urgent: Java homework
1 day(s): Java homework
3 day(s): Slides
7 day(s): Essay
```

Quên đưa `Comparator` và lớp cũng không có `Comparable` thì chương trình vẫn **biên dịch được**, nhưng khi `offer` sẽ ném `ClassCastException`:

```java
import java.util.PriorityQueue;

record Task(String title, int daysLeft) { }

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Task> tasks = new PriorityQueue<>();
        try {
            tasks.offer(new Task("Essay", 7));
            tasks.offer(new Task("Slides", 3));
        } catch (ClassCastException e) {
            System.out.println("ClassCastException: Task is not Comparable");
        }
    }
}
```

**Kết quả:**

```text
ClassCastException: Task is not Comparable
```

**Đọc code:** `Comparator.comparingInt(Task::daysLeft)` nghĩa là "so hai công việc bằng số ngày còn lại, số nhỏ đứng trước". Nhờ vậy việc còn 1 ngày ra đầu tiên dù được thêm vào thứ hai. Đoạn thứ hai lỗi vì hàng đợi hỏi "việc nào nhỏ hơn?" mà không ai dạy nó cách so hai `Task`. Trình biên dịch không phát hiện được chuyện này, chỉ lúc chạy mới biết.

### 2.3. Hai phần tử ngang nhau thì ai trước?

`PriorityQueue` **không hứa** giữ thứ tự vào trước cho các phần tử ngang ưu tiên:

```java
import java.util.Comparator;
import java.util.PriorityQueue;

record Patient(String name, int level, long number) { }

public class Main {
    static void test(String title, Comparator<Patient> order) {
        PriorityQueue<Patient> q = new PriorityQueue<>(order);
        long number = 0;
        for (String name : new String[]{"An", "Binh", "Chi", "Dung", "Em"}) {
            q.offer(new Patient(name, 2, number++));       // ai cũng mức 2
        }
        System.out.print(title);
        while (!q.isEmpty()) {
            System.out.print(q.poll().name() + " ");
        }
        System.out.println();
    }

    public static void main(String[] args) {
        test("level only:       ", Comparator.comparingInt(Patient::level));
        test("level, then turn: ", Comparator.comparingInt(Patient::level)
                .thenComparingLong(Patient::number));
    }
}
```

**Kết quả:**

```text
level only:       An Em Dung Chi Binh 
level, then turn: An Binh Chi Dung Em
```

Dòng đầu, `An` ra trước rồi tới `Em`, người tới sau cùng. Cách sửa là phát **số thứ tự** khi vào hàng, rồi so thêm số đó bằng `thenComparing`. Mẹo này dùng rất nhiều trong thực tế.

---

## 3. Hai hiểu lầm lớn

### 3.1. In ra không theo thứ tự

```java
import java.util.List;
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Integer> q = new PriorityQueue<>();
        for (int x : List.of(50, 20, 40, 10, 30)) {
            q.offer(x);
        }
        System.out.println("print:    " + q);

        System.out.print("for-each: ");
        for (int x : q) {
            System.out.print(x + " ");
        }
        System.out.print("\npoll:     ");
        while (!q.isEmpty()) {
            System.out.print(q.poll() + " ");
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
print:    [10, 20, 40, 50, 30]
for-each: 10 20 40 50 30 
poll:     10 20 30 40 50
```

`println` và for-each đi qua mảng bên trong theo thứ tự các ô. Chỉ **ô đầu tiên** chắc chắn là nhỏ nhất, phần còn lại chưa được sắp xếp.

**Muốn thấy đúng thứ tự** mà không làm mất phần tử: chép ra một bản rồi `poll` bản đó, hoặc chép sang `List` rồi `sort`.

### 3.2. Sửa phần tử đang nằm trong hàng

```java
import java.util.Comparator;
import java.util.PriorityQueue;

class Patient {
    final String name;
    int level;                       // 1 là nặng nhất

    Patient(String name, int level) {
        this.name = name;
        this.level = level;
    }
}

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Patient> q = new PriorityQueue<>(Comparator.comparingInt((Patient p) -> p.level));
        Patient an = new Patient("An", 2);
        Patient binh = new Patient("Binh", 5);
        q.offer(an);
        q.offer(binh);

        binh.level = 1;                       // Binh trở nặng, nhưng hàng không hay biết
        System.out.println("wrong: " + q.peek().name);

        q.remove(binh);                       // đúng: lấy ra, sửa, rồi cho vào lại
        binh.level = 1;
        q.offer(binh);
        System.out.println("right: " + q.peek().name);
    }
}
```

**Kết quả:**

```text
wrong: An
right: Binh
```

![Sửa mức của Binh khi đang ở trong hàng thì vị trí không đổi, phải lấy ra rồi cho vào lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-stale.png)

`PriorityQueue` chỉ so sánh **lúc thêm vào và lấy ra**. Sửa phần tử khi nó đang nằm trong hàng thì không ai xếp lại chỗ cho nó. Tốt nhất là dùng phần tử bất biến như `record`, muốn đổi thì lấy cái cũ ra và thêm cái mới vào.

---

## 4. Bên trong: heap

### 4.1. Cây mà cha luôn nhỏ hơn con

**Heap** là một cây nhị phân, mỗi nút có tối đa hai con, và giữ hai quy tắc:

1. **Cha không lớn hơn con.** Vì vậy số nhỏ nhất luôn ở **gốc**.
2. **Lấp đầy từng tầng, từ trái sang phải.** Vì vậy cây luôn thấp và gọn.

![Heap với gốc 10, hai con 20 và 40, cha luôn nhỏ hơn con, nhưng hai con không cần theo thứ tự](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-heap-tree.png)

Để ý: heap **không** nói gì về hai anh em. 20 đứng cạnh 40 hay 40 đứng cạnh 20 đều hợp lệ. Chính nhờ đòi hỏi ít như vậy mà việc giữ gìn nó rất rẻ.

### 4.2. Cất cây trong mảng

Vì cây luôn lấp đầy từ trái sang phải, ta đánh số các nút theo từng tầng rồi cất thẳng vào mảng, không cần nút hay mũi tên nào:

![Cây được đánh số theo tầng rồi trải ra thành mảng, có công thức tìm cha và con](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-heap-array.png)

Với nút ở ô `i`:

| Cần tìm | Công thức | Ví dụ `i = 1` |
| :--- | :--- | :---: |
| Con trái | `2 * i + 1` | 3 |
| Con phải | `2 * i + 2` | 4 |
| Cha | `(i - 1) / 2` | 0 |

Đó là lý do ở [mục 3.1](#31-in-ra-không-theo-thứ-tự) bạn thấy `[10, 20, 40, 50, 30]`: đúng là các tầng của cây, đọc từ trên xuống.

### 4.3. Thêm: nổi lên

Đặt phần tử mới vào **ô trống kế tiếp**, rồi so với cha. Nhỏ hơn cha thì đổi chỗ, cứ thế cho tới khi không nhỏ hơn nữa:

![Thêm 5: đặt ở cuối, đổi chỗ với 40, rồi đổi chỗ với 10, lên tới gốc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-sift-up.png)

### 4.4. Lấy ra: chìm xuống

Lấy gốc đi thì để lại chỗ trống. Đưa phần tử **cuối cùng** lên gốc, rồi cho nó chìm dần: đổi chỗ với **đứa con nhỏ hơn**, cho tới khi không lớn hơn con nào:

![Lấy 10 ra: đưa 30 ở cuối lên gốc, đổi chỗ với 20 là con nhỏ hơn, rồi dừng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-sift-down.png)

Vì sao phải chọn đứa con **nhỏ hơn**? Vì nó sẽ trở thành cha của đứa kia. Chọn đứa lớn hơn thì quy tắc bị phá ngay.

Cả hai thao tác chỉ đi theo **một đường** từ dưới lên hoặc từ trên xuống. Cây 1 triệu phần tử chỉ cao khoảng 20 tầng, nên nhiều nhất khoảng 20 lần đổi chỗ. Đó là `O(log n)`.

### 4.5. Tự viết một heap

```java
import java.util.Arrays;

class MinHeap {
    private int[] data = new int[8];
    private int size = 0;

    void offer(int x) {
        if (size == data.length) {
            data = Arrays.copyOf(data, size * 2);
        }
        data[size] = x;                              // đặt ở ô trống kế tiếp
        int i = size++;
        while (i > 0 && data[i] < data[(i - 1) / 2]) {
            swap(i, (i - 1) / 2);                    // nổi lên
            i = (i - 1) / 2;
        }
    }

    int poll() {
        int top = data[0];
        data[0] = data[--size];                      // đưa phần tử cuối lên gốc
        int i = 0;
        while (true) {
            int left = 2 * i + 1;
            int right = left + 1;
            int smallest = i;
            if (left < size && data[left] < data[smallest]) {
                smallest = left;
            }
            if (right < size && data[right] < data[smallest]) {
                smallest = right;
            }
            if (smallest == i) {
                return top;                          // không lớn hơn con nào: đúng chỗ
            }
            swap(i, smallest);                       // chìm xuống
            i = smallest;
        }
    }

    boolean isEmpty() {
        return size == 0;
    }

    private void swap(int a, int b) {
        int t = data[a];
        data[a] = data[b];
        data[b] = t;
    }

    @Override
    public String toString() {
        return Arrays.toString(Arrays.copyOf(data, size));
    }
}

public class Main {
    public static void main(String[] args) {
        MinHeap h = new MinHeap();
        for (int x : new int[]{50, 20, 40, 10, 30}) {
            h.offer(x);
            System.out.println("offer " + x + " -> " + h);
        }
        h.offer(5);
        System.out.println("offer 5  -> " + h);
        while (!h.isEmpty()) {
            System.out.print(h.poll() + " ");
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
offer 50 -> [50]
offer 20 -> [20, 50]
offer 40 -> [20, 50, 40]
offer 10 -> [10, 20, 40, 50]
offer 30 -> [10, 20, 40, 50, 30]
offer 5  -> [5, 20, 10, 50, 30, 40]
5 10 20 30 40 50
```

Mảng sau khi thêm 5 số đầu giống hệt kết quả `print` của `PriorityQueue` thật ở mục 3.1. Để cho gọn, lớp này bỏ qua việc kiểm tra `poll()` khi rỗng.

---

## 5. Tốc độ

| Thao tác | Tốc độ | Vì sao |
| :--- | :---: | :--- |
| `peek()` | `O(1)` | Luôn là ô 0 |
| `offer(x)` | `O(log n)` | Nổi lên theo một đường |
| `poll()` | `O(log n)` | Chìm xuống theo một đường |
| `remove(x)`, `contains(x)` | `O(n)` | Phải dò từng ô |
| `size()` | `O(1)` | |
| `new PriorityQueue<>(collection)` | `O(n)` | Dựng cả heap một lượt, nhanh hơn thêm từng phần tử |

So với các cách khác, khi cần thêm 20.000 số rồi lần lượt lấy ra số nhỏ nhất. Đo trên máy của mình:

| Cách | Thời gian |
| :--- | ---: |
| `ArrayList`, sắp xếp lại sau mỗi lần thêm | Khoảng 960 mili giây |
| `ArrayList`, mỗi lần lấy thì dò tìm số nhỏ nhất | 400 tới 570 mili giây |
| `PriorityQueue` | Khoảng 5 mili giây |

![Heap nhanh hơn gần 200 lần so với sắp xếp lại sau mỗi lần thêm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-speed.png)

---

## 6. Bốn dạng bài kinh điển

### 6.1. K phần tử lớn nhất

**Đề:** tìm 3 điểm cao nhất trong danh sách rất dài.

**Cách dễ:** sắp xếp hết rồi lấy 3 phần tử đầu. Đúng, nhưng phí công xếp hạng cả triệu người chỉ để biết 3 người.

**Ý tưởng:** giữ một nhóm chỉ có **3 người**. Ai mới tới thì cho vào nhóm, rồi loại **người thấp nhất**. Muốn biết nhanh ai thấp nhất thì dùng heap **nhỏ nhất đứng đầu**.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

public class Main {
    static List<Integer> topK(List<Integer> scores, int k) {
        PriorityQueue<Integer> team = new PriorityQueue<>();      // nhỏ nhất đứng đầu
        for (int s : scores) {
            team.offer(s);
            if (team.size() > k) {
                team.poll();                                      // loại người thấp nhất
            }
        }
        List<Integer> result = new ArrayList<>(team);
        result.sort(Comparator.reverseOrder());
        return result;
    }

    public static void main(String[] args) {
        System.out.println(topK(List.of(70, 95, 60, 88, 91, 75, 99, 82), 3));
    }
}
```

**Kết quả:**

```text
[99, 95, 91]
```

![Nhóm chỉ có 3 chỗ, người mới vào thì người thấp nhất bị loại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-top-k.png)

> [!WARNING]
> Chỗ này rất dễ nhầm: tìm K phần tử **lớn nhất** thì dùng heap **nhỏ nhất đứng đầu**. Vì ta cần loại nhanh người yếu nhất trong nhóm, không cần biết ai giỏi nhất.

Tốc độ là `O(n log k)`, bộ nhớ chỉ `O(k)`. Đo thật với 5 triệu số, lấy 10 số lớn nhất: sắp xếp mất hơn 3 giây, cách này khoảng 0,4 giây.

### 6.2. Gộp K danh sách đã sắp xếp

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Đề:** có nhiều danh sách, mỗi danh sách đã sắp xếp. Gộp thành một.

**Ý tưởng:** ở [bài List, mục 9.5](./02-list.md#95-gộp-hai-danh-sách-đã-sắp-xếp) ta so hai người đứng đầu hai hàng. Giờ có K hàng, hãy cho **người đầu của mỗi hàng** vào heap. Ai nhỏ nhất thì bước ra, và người đứng sau người đó bước vào.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

record Item(int value, int listIndex, int position) { }

public class Main {
    static List<Integer> mergeAll(List<List<Integer>> lists) {
        PriorityQueue<Item> heads = new PriorityQueue<>(Comparator.comparingInt(Item::value));
        for (int i = 0; i < lists.size(); i++) {
            if (!lists.get(i).isEmpty()) {
                heads.offer(new Item(lists.get(i).get(0), i, 0));
            }
        }
        List<Integer> result = new ArrayList<>();
        while (!heads.isEmpty()) {
            Item smallest = heads.poll();
            result.add(smallest.value());
            int next = smallest.position() + 1;
            List<Integer> source = lists.get(smallest.listIndex());
            if (next < source.size()) {                       // hàng đó còn người thì cho vào thay
                heads.offer(new Item(source.get(next), smallest.listIndex(), next));
            }
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(mergeAll(List.of(
                List.of(1, 8, 9),
                List.of(2, 3, 10),
                List.of(),
                List.of(4, 5))));
    }
}
```

**Kết quả:**

```text
[1, 2, 3, 4, 5, 8, 9, 10]
```

![Heap chỉ giữ người đứng đầu của mỗi hàng, ai nhỏ nhất ra trước rồi người kế tiếp vào thay](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-merge-k.png)

Heap không bao giờ có quá K phần tử, nên dù tổng cộng có hàng triệu số, mỗi lần lấy ra vẫn chỉ `O(log K)`. Đây là cách các chương trình sắp xếp những file quá lớn không chứa nổi trong bộ nhớ.

### 6.3. Cần bao nhiêu phòng họp?

**Đề:** cho giờ bắt đầu và kết thúc của các cuộc họp. Cần ít nhất bao nhiêu phòng để không ai trùng giờ?

**Ý tưởng:** xét các cuộc họp theo giờ bắt đầu. Heap giữ **giờ kết thúc** của những phòng đang dùng. Cuộc họp mới tới thì hỏi phòng **xong sớm nhất**: đã xong chưa? Xong rồi thì dùng lại, chưa thì mở thêm phòng.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

record Meeting(int start, int end) { }

public class Main {
    static int roomsNeeded(List<Meeting> meetings) {
        List<Meeting> sorted = new ArrayList<>(meetings);
        sorted.sort(Comparator.comparingInt(Meeting::start));

        PriorityQueue<Integer> busyUntil = new PriorityQueue<>();
        for (Meeting m : sorted) {
            if (!busyUntil.isEmpty() && busyUntil.peek() <= m.start()) {
                busyUntil.poll();                 // phòng xong sớm nhất đã trống
            }
            busyUntil.offer(m.end());
        }
        return busyUntil.size();                  // số phòng đã phải mở
    }

    public static void main(String[] args) {
        System.out.println(roomsNeeded(List.of(
                new Meeting(9, 11), new Meeting(10, 12),
                new Meeting(11, 13), new Meeting(14, 15))));
        System.out.println(roomsNeeded(List.of(
                new Meeting(9, 12), new Meeting(10, 13), new Meeting(11, 14))));
    }
}
```

**Kết quả:**

```text
2
3
```

![Bốn cuộc họp trên trục thời gian xếp vừa vào hai phòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-meeting-rooms.png)

Mỗi cuộc họp dùng lại nhiều nhất một phòng, nên kích thước heap không bao giờ giảm. Kích thước cuối cùng chính là số phòng nhiều nhất từng cần.

### 6.4. Trung vị của dòng số

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Đề:** các con số tới lần lượt. Sau mỗi số, cho biết **trung vị**, tức là số đứng giữa.

**Ý tưởng:** chia các số thành hai nửa. **Nửa nhỏ** cần biết số **lớn nhất** của mình, **nửa lớn** cần biết số **nhỏ nhất** của mình. Hai người đứng ở biên giới đó chính là hai số ở giữa.

```java
import java.util.Comparator;
import java.util.PriorityQueue;

class MedianFinder {
    private final PriorityQueue<Integer> small = new PriorityQueue<>(Comparator.reverseOrder());
    private final PriorityQueue<Integer> large = new PriorityQueue<>();

    void add(int x) {
        small.offer(x);                       // đi qua nửa nhỏ trước
        large.offer(small.poll());            // người lớn nhất nửa nhỏ sang nửa lớn
        if (large.size() > small.size()) {
            small.offer(large.poll());        // giữ nửa nhỏ bằng hoặc hơn đúng 1 người
        }
    }

    double median() {
        if (small.size() > large.size()) {
            return small.peek();
        }
        return (small.peek() + large.peek()) / 2.0;
    }
}

public class Main {
    public static void main(String[] args) {
        MedianFinder m = new MedianFinder();
        for (int x : new int[]{5, 2, 10, 4}) {
            m.add(x);
            System.out.println("add " + x + " -> median " + m.median());
        }
    }
}
```

**Kết quả:**

```text
add 5 -> median 5.0
add 2 -> median 3.5
add 10 -> median 5.0
add 4 -> median 4.5
```

![Nửa nhỏ có 2 và 4 với 4 đứng đầu, nửa lớn có 5 và 10 với 5 đứng đầu, trung vị là 4,5](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/07-median.png)

Mỗi số thêm vào tốn `O(log n)`, hỏi trung vị là `O(1)`. Đây là bài khó quen thuộc, và cái hay nằm ở chỗ **hai heap quay mặt vào nhau**.

---

## 7. PriorityQueue, sắp xếp, hay TreeSet?

| | `PriorityQueue` | `List` rồi `sort` | `TreeSet` |
| :--- | :---: | :---: | :---: |
| Xem phần tử đầu | `O(1)` | `O(1)` sau khi xếp | `O(log n)` |
| Thêm khi đang dùng | `O(log n)` | Phải xếp lại | `O(log n)` |
| Duyệt đúng thứ tự | Không | Có | Có |
| Cho phần tử trùng | Có | Có | **Không** |
| Xem cả nhỏ nhất lẫn lớn nhất | Không | Có | Có |
| Xóa một phần tử bất kỳ | `O(n)` | `O(n)` | `O(log n)` |

**Cách chọn:**

- Dữ liệu **có đủ từ đầu**, cần xếp một lần: dùng `sort`.
- Phần tử **vào ra liên tục**, luôn cần "cái quan trọng nhất": dùng `PriorityQueue`.
- Chỉ cần **K phần tử** trong dữ liệu rất lớn: dùng `PriorityQueue` có K chỗ.
- Cần **không trùng**, cần tìm phần tử gần nhất, hoặc duyệt theo thứ tự bất cứ lúc nào: dùng `TreeSet`.

`PriorityQueue` còn có mặt trong thuật toán **Dijkstra** tìm đường đi ngắn nhất trên bản đồ. Đó là BFS của [bài 6](./06-queue-and-deque.md#64-đường-ngắn-nhất-trong-mê-cung), thay hàng đợi thường bằng hàng đợi ưu tiên, dùng khi các đoạn đường dài ngắn khác nhau.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. So sánh chuỗi số

```java
import java.util.List;
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        PriorityQueue<String> q = new PriorityQueue<>(List.of("9", "10", "2"));
        System.out.println(q.poll() + " " + q.poll() + " " + q.poll());
    }
}
```

**Kết quả:**

```text
10 2 9
```

Đây là chuỗi, nên so theo **chữ cái**: `"1"` đứng trước `"2"`, vậy `"10"` nhỏ nhất. Muốn so theo giá trị số thì dùng `PriorityQueue<Integer>`.

### 8.2. Trừ để so sánh

```java
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Integer> q = new PriorityQueue<>((a, b) -> a - b);
        q.offer(Integer.MIN_VALUE);
        q.offer(1);
        System.out.println(q.peek());

        PriorityQueue<Integer> safe = new PriorityQueue<>(Integer::compare);
        safe.offer(Integer.MIN_VALUE);
        safe.offer(1);
        System.out.println(safe.peek());
    }
}
```

**Kết quả:**

```text
1
-2147483648
```

`1 - Integer.MIN_VALUE` **tràn số** và ra số âm, nên 1 bị coi là nhỏ hơn. Dùng `Integer::compare` hoặc `Comparator.comparingInt`, đừng lấy hiệu.

### 8.3. Bỏ trùng?

```java
import java.util.List;
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Integer> q = new PriorityQueue<>(List.of(3, 1, 3, 1));
        q.remove(1);
        System.out.println(q.size() + " " + q.peek());
    }
}
```

**Kết quả:**

```text
3 1
```

`PriorityQueue` cho phép trùng, nên có 4 phần tử. Nó không có thao tác theo vị trí, vì vậy `remove(1)` xóa **giá trị** 1, và chỉ xóa **một** số 1. Khác hẳn `List<Integer>`.

---

## 9. Ví dụ tổng hợp: phòng cấp cứu

**Yêu cầu:**

- Bệnh nhân vào được đánh giá mức 1 (nguy kịch) tới 5 (nhẹ).
- Khám người nặng nhất trước. Cùng mức thì ai tới trước khám trước.
- Bệnh nhân đang chờ có thể **trở nặng**, phải được xếp lại đúng chỗ, và vẫn giữ quyền lợi "tới trước".
- Hiện danh sách chờ theo đúng thứ tự mà không làm mất ai.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.PriorityQueue;

record Patient(String name, int level, int arrival) implements Comparable<Patient> {
    @Override
    public int compareTo(Patient other) {
        return Comparator.comparingInt(Patient::level)
                .thenComparingInt(Patient::arrival)
                .compare(this, other);
    }
}

class EmergencyRoom {
    private final PriorityQueue<Patient> queue = new PriorityQueue<>();
    private final Map<String, Patient> waiting = new HashMap<>();     // tra nhanh theo tên
    private int arrivals = 0;

    void arrive(String name, int level) {
        Patient p = new Patient(name, level, ++arrivals);
        queue.offer(p);
        waiting.put(name, p);
    }

    boolean changeLevel(String name, int newLevel) {
        Patient old = waiting.get(name);
        if (old == null) {
            return false;                                             // không có, hoặc đã khám rồi
        }
        queue.remove(old);                                            // lấy bản cũ ra
        Patient updated = new Patient(name, newLevel, old.arrival()); // giữ nguyên lượt tới
        queue.offer(updated);
        waiting.put(name, updated);
        return true;
    }

    String treatNext() {
        Patient p = queue.poll();
        if (p == null) {
            return "nobody";
        }
        waiting.remove(p.name());
        return p.name() + " (level " + p.level() + ")";
    }

    List<String> board() {
        List<Patient> copy = new ArrayList<>(queue);
        copy.sort(null);                                              // chép ra rồi mới xếp
        List<String> names = new ArrayList<>();
        for (Patient p : copy) {
            names.add(p.name() + ":" + p.level());
        }
        return names;
    }
}

public class Main {
    public static void main(String[] args) {
        EmergencyRoom er = new EmergencyRoom();
        er.arrive("An", 4);
        er.arrive("Binh", 3);
        er.arrive("Chi", 1);
        er.arrive("Dung", 3);
        er.arrive("Em", 4);
        System.out.println(er.board());

        System.out.println("treat " + er.treatNext());
        System.out.println("Em gets worse: " + er.changeLevel("Em", 2));
        System.out.println("An gets worse: " + er.changeLevel("An", 3));
        System.out.println(er.board());

        System.out.println("Chi again: " + er.changeLevel("Chi", 1));
        for (int i = 0; i < 5; i++) {
            System.out.println("treat " + er.treatNext());
        }
    }
}
```

**Kết quả:**

```text
[Chi:1, Binh:3, Dung:3, An:4, Em:4]
treat Chi (level 1)
Em gets worse: true
An gets worse: true
[Em:2, An:3, Binh:3, Dung:3]
Chi again: false
treat Em (level 2)
treat An (level 3)
treat Binh (level 3)
treat Dung (level 3)
treat nobody
```

**Nhìn lại:**

- `An` được nâng lên mức 3 thì đứng **trước** `Binh` và `Dung`, vì tới sớm nhất. Đó là nhờ `changeLevel` giữ nguyên số `arrival`.
- `Patient` là `record` nên không thể lỡ tay sửa mức khi đang nằm trong hàng, tránh được cái bẫy ở [mục 3.2](#32-sửa-phần-tử-đang-nằm-trong-hàng).
- `queue.remove(old)` là `O(n)`. Vài chục bệnh nhân thì không đáng kể. Nếu có hàng triệu phần tử và đổi mức liên tục thì `TreeSet` hợp hơn.
- Thêm một `Map` để tra theo tên: kết hợp hai collection, mỗi cái làm việc nó giỏi nhất.

**Tự thử thêm:** nhiều bác sĩ khám cùng lúc, và tự động nâng mức cho người chờ quá lâu.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | In ra rồi tưởng `PriorityQueue` bị lỗi | Chỉ phần tử đầu là đúng. Dùng `poll()` để lấy theo thứ tự |
| 2 | Duyệt bằng for-each để lấy theo ưu tiên | Sai thứ tự. Chép sang `List` rồi `sort` |
| 3 | Sửa phần tử đang nằm trong hàng | Vị trí không đổi. Lấy ra, sửa, thêm lại |
| 4 | Lớp không có `Comparable`, cũng không đưa `Comparator` | `ClassCastException` khi `offer` |
| 5 | Tưởng mặc định lớn nhất ra trước | Mặc định **nhỏ nhất**. Dùng `Comparator.reverseOrder()` |
| 6 | Tưởng ngang nhau thì vào trước ra trước | Không được hứa. Thêm số thứ tự bằng `thenComparing` |
| 7 | `(a, b) -> a - b` | Tràn số. Dùng `Integer::compare` |
| 8 | Tìm K lớn nhất bằng heap lớn nhất chứa **mọi** phần tử | Vẫn đúng nhưng tốn bộ nhớ. Dùng heap nhỏ nhất có K chỗ |
| 9 | Gọi `contains`, `remove(x)` liên tục trên hàng lớn | `O(n)` mỗi lần. Cân nhắc `TreeSet` |
| 10 | `peek().title()` khi hàng rỗng | `NullPointerException`. Kiểm tra `isEmpty()` |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - `PriorityQueue` là `Queue` nhưng lấy ra **theo ưu tiên**, không theo thứ tự vào.
> - Mặc định **nhỏ nhất ra trước**. Đổi bằng `Comparator`.
> - Chỉ **phần tử đầu** được bảo đảm. In ra hoặc duyệt thì không theo thứ tự.
> - Ngang ưu tiên thì không hứa ai trước. Cần thì so thêm **số thứ tự**.
> - Đừng sửa phần tử đang nằm trong hàng. Lấy ra, sửa, thêm lại.
> - Bên trong là **heap** cất trong mảng: con ở `2i + 1`, `2i + 2`, cha ở `(i - 1) / 2`.
> - Thêm thì **nổi lên**, lấy ra thì **chìm xuống**, đều `O(log n)`. `peek()` là `O(1)`.
> - K phần tử **lớn nhất**: heap **nhỏ nhất** có K chỗ.
> - Gộp K danh sách: heap giữ người đứng đầu mỗi hàng. Trung vị: hai heap quay mặt vào nhau.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Đoán kết quả: in ra và lấy ra

```java
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        for (int x : new int[] {5, 3, 8, 1}) {
            pq.add(x);
        }
        System.out.println(pq);
        System.out.println(pq.poll() + " " + pq.poll());

        PriorityQueue<String> words = new PriorityQueue<>(Comparator.comparing(String::length).reversed());
        words.addAll(List.of("tea", "coffee", "milk"));
        System.out.println(words.peek());
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Vẽ heap ra giấy: mỗi số mới đứng cuối rồi nổi lên khi nhỏ hơn cha. Lệnh `println(pq)` in **mảng bên trong**, không phải thứ tự lấy ra.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
[1, 3, 8, 5]
1 3
coffee
```

Các bước: `[5]`, thêm 3 đổi chỗ với 5 thành `[3, 5]`, thêm 8 thành `[3, 5, 8]`, thêm 1 nổi qua 5 rồi qua 3 thành `[1, 3, 8, 5]`. In ra có vẻ lộn xộn, nhưng phần tử đầu luôn là nhỏ nhất.

</details>

### 12.2. Vừa: Ba sản phẩm rẻ nhất

Cho danh sách sản phẩm, in ra 3 sản phẩm **rẻ nhất**, cùng giá thì xếp theo tên. Dùng heap có đúng 3 phần tử, không sắp xếp cả danh sách.

**Kết quả cần in ra** (từ rẻ tới đắt):

```text
Pen 5
Tape 7
Cap 12
```

<details>
<summary><b>Gợi ý</b></summary>

Nghịch lý hay gặp: tìm 3 cái **rẻ nhất** thì heap phải để cái **đắt nhất** ở trên, vì đó là cái dễ bị đuổi ra nhất. Thêm xong mà quá 3 phần tử thì `poll()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

record Product(String name, int price) {
}

public class Main {
    public static void main(String[] args) {
        List<Product> products = List.of(
                new Product("Pen", 5), new Product("Bag", 90), new Product("Cup", 12),
                new Product("Cap", 12), new Product("Lamp", 40), new Product("Tape", 7));

        Comparator<Product> cheapFirst = Comparator.comparingInt(Product::price).thenComparing(Product::name);
        PriorityQueue<Product> keep = new PriorityQueue<>(cheapFirst.reversed());    // đắt nhất ở trên
        for (Product p : products) {
            keep.add(p);
            if (keep.size() > 3) {
                keep.poll();
            }
        }

        List<Product> result = new ArrayList<>(keep);
        result.sort(cheapFirst);
        for (Product p : result) {
            System.out.println(p.name() + " " + p.price());
        }
    }
}
```

`Cup` và `Cap` cùng giá 12, chỉ còn chỗ cho một. Nhờ `thenComparing` theo tên mà kết quả luôn là `Cap`, không phụ thuộc thứ tự thêm vào. Với danh sách `n` phần tử và cần `k` cái, cách này là `O(n log k)`.

</details>

### 12.3. Khó: Nối dây

Có nhiều đoạn dây dài 4, 3, 2, 6. Mỗi lần nối hai đoạn tốn chi phí bằng **tổng độ dài** của chúng. Nối tất cả thành một đoạn với chi phí nhỏ nhất. In ra từng lần nối và tổng chi phí.

**Kết quả cần in ra:**

```text
2 + 3 = 5
4 + 5 = 9
6 + 9 = 15
Cost: 29
```

<details>
<summary><b>Gợi ý</b></summary>

Đoạn nào được nối sớm thì bị tính tiền nhiều lần. Vậy nên nối những đoạn **ngắn nhất** trước. Mỗi vòng: lấy hai đoạn ngắn nhất, nối lại, rồi trả đoạn mới vào hàng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Integer> ropes = new PriorityQueue<>(List.of(4, 3, 2, 6));
        int cost = 0;
        while (ropes.size() > 1) {
            int a = ropes.poll();
            int b = ropes.poll();
            System.out.println(a + " + " + b + " = " + (a + b));
            cost += a + b;
            ropes.add(a + b);
        }
        System.out.println("Cost: " + cost);
    }
}
```

Sắp xếp một lần từ đầu là chưa đủ, vì đoạn vừa nối xong có thể không còn là đoạn ngắn nhất. Phải luôn hỏi lại "bây giờ hai đoạn nào ngắn nhất?", và đó đúng là việc của `PriorityQueue`. Thuật toán nén Huffman dùng cách làm y hệt.

</details>

---

## 13. Câu hỏi ôn tập

### Cơ bản

<details>
<summary><b>Câu 1:</b> <code>PriorityQueue</code> khác <code>Queue</code> thường thế nào?</summary>

`poll()` trả về phần tử có ưu tiên cao nhất, không phải phần tử vào trước.

</details>

<details>
<summary><b>Câu 2:</b> Mặc định, <code>PriorityQueue&lt;Integer&gt;</code> lấy ra số nào trước?</summary>

Số nhỏ nhất. Nó theo thứ tự tự nhiên của phần tử, số nhỏ được coi là ưu tiên cao. Với `String` thì chữ đứng trước trong bảng mã ra trước.

</details>

<details>
<summary><b>Câu 3:</b> Làm sao để số lớn nhất ra trước?</summary>

`new PriorityQueue<>(Comparator.reverseOrder())`. Với đối tượng thì `new PriorityQueue<>(Comparator.comparingInt(Task::priority).reversed())`. Đừng viết `(a, b) -> b - a`, vì có thể tràn số.

</details>

<details>
<summary><b>Câu 4:</b> Bỏ đối tượng của lớp tự viết vào <code>PriorityQueue</code> cần điều kiện gì?</summary>

Lớp phải cài đặt `Comparable`, hoặc phải đưa `Comparator` vào constructor. Thiếu cả hai thì ném `ClassCastException` lúc chạy.

</details>

<details>
<summary><b>Câu 5:</b> <code>PriorityQueue</code> có cho phần tử trùng và <code>null</code> không?</summary>

Cho phần tử trùng, không cho `null`. `null` không so sánh được với ai, và `poll()` cũng cần `null` để báo là hàng rỗng.

</details>

<details>
<summary><b>Câu 6:</b> Hai phần tử ngang ưu tiên thì phần tử nào ra trước?</summary>

Không được bảo đảm. Muốn vào trước ra trước thì thêm số thứ tự vào phần tử và so tiếp bằng `thenComparing`.

</details>

### Hiểu lầm hay gặp

<details>
<summary><b>Câu 7:</b> Vì sao in <code>PriorityQueue</code> ra lại thấy không theo thứ tự?</summary>

Vì `toString` đọc mảng của heap theo thứ tự ô. Heap chỉ bảo đảm phần tử đầu tiên là nhỏ nhất.

</details>

<details>
<summary><b>Câu 8:</b> Muốn xem toàn bộ phần tử theo thứ tự mà không làm mất phần tử nào?</summary>

Chép sang `ArrayList` rồi `sort`, hoặc chép ra một `PriorityQueue` khác rồi `poll` bản chép.

</details>

<details>
<summary><b>Câu 9:</b> Sửa mức ưu tiên của phần tử đang nằm trong hàng thì sao?</summary>

Vị trí không được cập nhật, `peek` và `poll` có thể trả về sai. Phải lấy ra, sửa, rồi thêm lại.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao nên dùng <code>record</code> làm phần tử của <code>PriorityQueue</code>?</summary>

Vì `record` không cho đổi thuộc tính, nên không thể lỡ tay làm sai thứ tự của heap.

</details>

### Heap

<details>
<summary><b>Câu 11:</b> Heap là gì? Hai quy tắc của nó?</summary>

Là cây nhị phân trong đó cha không lớn hơn con (với min heap), và các tầng được lấp đầy từ trái sang phải.

</details>

<details>
<summary><b>Câu 12:</b> Heap có phải là cây được sắp xếp hoàn toàn không?</summary>

Không. Chỉ có quan hệ giữa cha và con. Hai nút anh em không theo thứ tự nào.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao cất heap trong mảng được mà không cần tham chiếu?</summary>

Vì cây luôn lấp đầy từ trái sang phải, nên vị trí của cha và con tính được bằng công thức từ chỉ số.

</details>

<details>
<summary><b>Câu 14:</b> Nút ở ô 4 có cha và con ở những ô nào?</summary>

Cha ở ô `(4 - 1) / 2 = 1`. Con ở ô 9 và ô 10. Công thức chung cho ô `i`: cha là `(i - 1) / 2`, hai con là `2i + 1` và `2i + 2`.

</details>

<details>
<summary><b>Câu 15:</b> Mô tả các bước khi <code>offer(x)</code>.</summary>

Đặt `x` vào ô trống kế tiếp, so với cha, nhỏ hơn thì đổi chỗ, lặp lại cho tới khi không nhỏ hơn cha hoặc tới gốc.

</details>

<details>
<summary><b>Câu 16:</b> Mô tả các bước khi <code>poll()</code>.</summary>

Lấy gốc ra, đưa phần tử cuối lên gốc, so với hai con, đổi chỗ với con nhỏ hơn, lặp lại cho tới khi không lớn hơn con nào.

</details>

<details>
<summary><b>Câu 17:</b> Khi chìm xuống, vì sao phải đổi với con nhỏ hơn?</summary>

Vì con được đưa lên sẽ là cha của con còn lại, nên nó phải là phần tử nhỏ hơn trong hai con.

</details>

<details>
<summary><b>Câu 18:</b> Mảng <code>[10, 30, 20, 40, 25]</code> có phải min heap không?</summary>

Không. Phần tử 25 ở ô 4 có cha ở ô 1 là 30, mà 30 lớn hơn 25.

</details>

### Tốc độ và lựa chọn

<details>
<summary><b>Câu 19:</b> Tốc độ của <code>peek</code>, <code>offer</code>, <code>poll</code>, <code>contains</code>?</summary>

`peek` là `O(1)`, `offer` và `poll` là `O(log n)`, `contains` là `O(n)`.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao <code>offer</code> và <code>poll</code> chỉ là <code>O(log n)</code>?</summary>

Vì phần tử chỉ di chuyển dọc theo một đường giữa gốc và lá, mà chiều cao của cây là khoảng `log n`.

</details>

<details>
<summary><b>Câu 21:</b> Khi nào dùng <code>sort</code> thay cho <code>PriorityQueue</code>?</summary>

Khi có đủ dữ liệu từ đầu và cần toàn bộ theo thứ tự. `PriorityQueue` hợp khi phần tử vào ra liên tục, hoặc chỉ cần vài phần tử đứng đầu.

</details>

<details>
<summary><b>Câu 22:</b> So sánh <code>PriorityQueue</code> với <code>TreeSet</code>.</summary>

`TreeSet` luôn được sắp xếp, duyệt đúng thứ tự, xóa phần tử bất kỳ trong `O(log n)`, nhưng không cho trùng. `PriorityQueue` cho trùng, xem phần tử đầu `O(1)`, nhưng không duyệt theo thứ tự được.

</details>

<details>
<summary><b>Câu 23:</b> Dùng hàng đợi ưu tiên với nhiều luồng thì chọn lớp nào?</summary>

`PriorityBlockingQueue`. Nó còn biết chờ: `take()` trên hàng rỗng thì đứng đợi tới khi có phần tử. Xem [bài producer và consumer](../multithreading/05-producer-consumer.md).

</details>

### Bài toán

<details>
<summary><b>Câu 24:</b> Tìm K phần tử lớn nhất thì dùng heap loại nào? Vì sao?</summary>

Heap nhỏ nhất đứng đầu, có tối đa K phần tử. Mỗi khi vượt quá K thì loại phần tử nhỏ nhất, còn lại chính là K phần tử lớn nhất.

</details>

<details>
<summary><b>Câu 25:</b> Tốc độ và bộ nhớ của cách trên so với sắp xếp?</summary>

`O(n log k)` và `O(k)` bộ nhớ, so với `O(n log n)` khi sắp xếp toàn bộ.

</details>

<details>
<summary><b>Câu 26:</b> Tìm phần tử lớn thứ K thì làm thế nào?</summary>

Giữ heap nhỏ nhất có K phần tử như bài trên. Sau khi duyệt hết, `peek()` chính là phần tử lớn thứ K.

</details>

<details>
<summary><b>Câu 27:</b> Gộp K danh sách đã sắp xếp bằng heap ra sao?</summary>

Cho phần tử đầu của mỗi danh sách vào heap. Lặp: lấy phần tử nhỏ nhất ra, rồi thêm phần tử kế tiếp của chính danh sách đó. Tốc độ `O(n log K)`.

</details>

<details>
<summary><b>Câu 28:</b> Bài xếp phòng họp: heap chứa gì?</summary>

Giờ kết thúc của các phòng đang dùng, sớm nhất đứng đầu. Cuộc họp mới dùng lại phòng đó nếu đã xong, nếu không thì mở thêm phòng.

</details>

<details>
<summary><b>Câu 29:</b> Tính trung vị của dòng số bằng hai heap thế nào?</summary>

Một heap lớn nhất giữ nửa nhỏ, một heap nhỏ nhất giữ nửa lớn, chênh nhau không quá một phần tử. Trung vị là đỉnh của heap nhiều hơn, hoặc trung bình của hai đỉnh.

</details>

<details>
<summary><b>Câu 30:</b> Dijkstra dùng <code>PriorityQueue</code> để làm gì?</summary>

Để luôn xét điểm có tổng khoảng cách nhỏ nhất trước. Đó là BFS được thay hàng đợi thường bằng hàng đợi ưu tiên, dùng khi các đoạn đường dài ngắn khác nhau.

</details>

---

| [« Bài 6: Hàng đợi (Queue và Deque)](./06-queue-and-deque.md) | [Về đầu trang](#bài-7-hàng-đợi-ưu-tiên-priorityqueue) | [Bài 8: So sánh đối tượng (equals và hashCode) »](./08-equals-and-hash-code.md) |
| :--- | :---: | ---: |
