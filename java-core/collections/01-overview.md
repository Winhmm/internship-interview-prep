# Bài 1: Tổng quan Collections Framework (Collections Overview)

> **Java Core · Collections · Bài 1/17**
>
> Gần như chương trình nào cũng phải giữ **nhiều thứ cùng lúc**: danh sách đơn hàng, các khách thành viên, bảng giá, hàng người đang chờ. Collections Framework là bộ "hộp đựng" Java làm sẵn cho việc đó. Bài này cho bạn cái nhìn toàn cảnh: có **những loại hộp nào**, chúng **khác nhau ở đâu**, và gặp một bài toán thì **chọn hộp nào**. Cách hoạt động bên trong của từng loại sẽ được học kỹ ở các bài sau.

**Sau bài này bạn sẽ nắm được:**

- [x] Vì sao mảng không đủ dùng và Collections Framework giải quyết điều gì
- [x] Phân biệt bốn nhóm `List`, `Set`, `Queue`, `Map` bằng một câu hỏi cho mỗi nhóm
- [x] Đọc được cây phân cấp, và biết vì sao `Map` đứng riêng
- [x] Hiểu dấu `<>` (generics) và vì sao phải viết `List<Integer>` thay vì `List<int>`
- [x] Thêm, xóa, tìm, duyệt mọi loại collection, và xóa an toàn khi đang duyệt
- [x] Phân biệt `List.of`, `Arrays.asList` và `new ArrayList<>(...)`
- [x] Chọn đúng collection cho từng tình huống và giải thích được lý do

**Bản đồ bài học:**

```mermaid
mindmap
  root((Collections))
    Vì sao cần
      Mảng cố định
      Có sẵn phép toán
    Bốn nhóm
      List
      Set
      Queue
      Map
    Generics
      Kiểu phần tử
      Kiểu bọc
    Thao tác
      Thêm và xóa
      Tìm
      Duyệt
    Tạo nhanh
      List.of
      Arrays.asList
      Bản sao và khung nhìn
    Lựa chọn
      Big O
      Sơ đồ chọn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đừng học thuộc tên lớp. Hãy nhớ **bốn câu hỏi** ở [mục 2.1](#21-bốn-kiểu-cất-đồ): cần thứ tự? cấm trùng? ai trước phục vụ trước? tra bằng tên?
> 2. Khi dạy, phát cho lớp một xấp giấy ghi món nước có vài tờ trùng nhau, rồi yêu cầu bốn nhóm xếp theo bốn cách: danh sách, tập hợp, hàng đợi, bảng tra. Ai cũng thấy ngay cùng dữ liệu mà kết quả khác nhau.
> 3. Hãy gõ lại [mục 2.2](#22-cùng-dữ-liệu-bốn-kết-quả) và đổi thử `ArrayList` thành `LinkedList`. Chương trình vẫn chạy, và đó là ý chính của [mục 7](#7-khai-báo-bằng-interface).
> 4. Bài này rộng chứ không sâu. Câu "bên trong `HashMap` hoạt động thế nào" để dành cho [bài 14](./14-hash-map.md).

> [!NOTE]
> **Kiến thức cần có trước:** [Lớp và đối tượng](../oop/01-class-and-object.md), [Tính đa hình](../oop/06-polymorphism.md), [Interface](../oop/08-interface.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao cần Collections Framework?](#1-vì-sao-cần-collections-framework)
2. [Bốn nhóm chính](#2-bốn-nhóm-chính)
3. [Cây phân cấp](#3-cây-phân-cấp)
4. [Generics: dấu <> nghĩa là gì?](#4-generics-dấu--nghĩa-là-gì)
5. [Các thao tác chung](#5-các-thao-tác-chung)
6. [Duyệt qua từng phần tử](#6-duyệt-qua-từng-phần-tử)
7. [Khai báo bằng interface](#7-khai-báo-bằng-interface)
8. [Tạo collection nhanh](#8-tạo-collection-nhanh)
9. [Lớp tiện ích Collections](#9-lớp-tiện-ích-collections)
10. [Nhanh hay chậm: Big O](#10-nhanh-hay-chậm-big-o)
11. [Chọn collection nào?](#11-chọn-collection-nào)
12. [Những điều nên biết thêm](#12-những-điều-nên-biết-thêm)
13. [Đoán kết quả](#13-đoán-kết-quả)
14. [Ví dụ tổng hợp: một buổi sáng ở quán trà sữa](#14-ví-dụ-tổng-hợp-một-buổi-sáng-ở-quán-trà-sữa)
15. [Lỗi thường gặp](#15-lỗi-thường-gặp)
16. [Tóm tắt nhanh](#16-tóm-tắt-nhanh)
17. [Bài tập thực hành](#17-bài-tập-thực-hành)
18. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn mở một quán trà sữa. Ngày đầu tiên, bạn nhận ra mình cần tới **bốn kiểu ghi chép**:

- **Cuốn sổ đơn hàng:** ghi lần lượt từng ly đã bán. Hai người cùng gọi trà sữa thì ghi hai dòng.
- **Danh sách khách thành viên:** chị Lan ghé năm lần trong ngày vẫn chỉ có **một** cái tên trong danh sách.
- **Bảng giá:** ai hỏi "latte bao nhiêu?" thì dò chữ *latte*, đọc ngay ra con số bên cạnh.
- **Hàng người đang chờ:** ai tới trước được phục vụ trước.

Bạn hoàn toàn có thể ghi tất cả vào một tờ giấy, nhưng tới lúc đông khách sẽ rối tung. Mỗi việc cần **đúng loại sổ** của nó.

Java có sẵn cả bốn loại sổ: `List`, `Set`, `Map` và `Queue`. Bài này giúp bạn biết khi nào dùng cuốn nào.

![Quán trà sữa cần bốn kiểu ghi chép: sổ đơn hàng, danh sách thành viên, bảng giá và hàng chờ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-story.png)

### Lộ trình 17 bài Collections

![Lộ trình 17 bài chia theo năm nhóm: nền tảng, List, Queue, Set và Map](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-roadmap.png)

| Bài | Bạn sẽ trả lời được |
| :--- | :--- |
| **1. Tổng quan** | Có những loại nào, khi nào dùng loại nào? |
| [2. List](./02-list.md) | Mọi danh sách đều hứa làm được gì? |
| [3. ArrayList](./03-array-list.md) | Mảng tự lớn lên bằng cách nào? |
| [4. LinkedList](./04-linked-list.md) | Vì sao chèn nhanh mà tìm lại chậm? |
| [5. Stack](./05-stack.md) | Nút "hoàn tác" hoạt động ra sao? |
| [6. Queue và Deque](./06-queue-and-deque.md) | Xếp hàng một đầu và hai đầu khác nhau thế nào? |
| [7. PriorityQueue](./07-priority-queue.md) | Làm sao cho ca cấp cứu lên trước? |
| [8. equals và hashCode](./08-equals-and-hash-code.md) | Thế nào là hai đối tượng "giống nhau"? |
| [9. Set](./09-set.md) | Vì sao tập hợp không có phần tử trùng? |
| [10. HashSet](./10-hash-set.md) | Tìm trong một triệu phần tử sao nhanh vậy? |
| [11. LinkedHashSet](./11-linked-hash-set.md) | Bỏ trùng mà vẫn giữ thứ tự? |
| [12. TreeSet](./12-tree-set.md) | Lúc nào cũng được xếp sẵn? |
| [13. Map](./13-map.md) | Tra cứu theo khóa là gì? |
| [14. HashMap](./14-hash-map.md) | Bên trong có gì mà ai cũng hỏi? |
| [15. LinkedHashMap](./15-linked-hash-map.md) | Làm bộ nhớ đệm đơn giản thế nào? |
| [16. TreeMap](./16-tree-map.md) | Tìm khóa gần nhất? |
| [17. Iterator](./17-iterator.md) | Duyệt và xóa cùng lúc sao cho đúng? |

### Cú pháp Java cần đọc được

Các bài Collections dùng một số cú pháp mà người mới có thể chưa gặp. Bạn **chưa cần viết được**, chỉ cần nhìn vào là đọc hiểu. Gặp chỗ lạ thì quay lại bảng này:

| Cú pháp | Đọc là | Học kỹ ở |
| :--- | :--- | :--- |
| `for (String s : list)` | Lần lượt với mỗi `s` trong `list` | [Nhập môn Java](../basics/01-java-basics.md#64-vòng-lặp-for-each) |
| `a > b ? x : y` | Nếu `a > b` thì lấy `x`, không thì lấy `y` | [Nhập môn Java](../basics/01-java-basics.md#54-toán-tử-ba-ngôi) |
| `try { ... } catch (E e) { ... }` | Làm thử, nếu gặp lỗi `E` thì làm phần trong `catch` thay vì sập | [Nhập môn Java](../basics/01-java-basics.md#103-try-và-catch) |
| `record Task(String name, int days) { }` | Lớp chỉ để chứa dữ liệu, Java viết sẵn constructor, `name()`, `days()`, `equals`, `toString` | [Đóng gói](../oop/02-encapsulation.md) |
| `x -> x * 2` | **Lambda**: một hàm nhỏ không tên, nhận `x`, trả về `x * 2` | [Loạt bài Lambda và Stream](../lambda-and-streams/01-lambda-expressions.md) |
| `(a, b) -> a + b` | Lambda nhận hai tham số | Như trên |
| `Task::name` | Viết gọn của `t -> t.name()` | Như trên |
| `Integer::sum` | Viết gọn của `(a, b) -> a + b` | Như trên |
| `var x = ...` | Để Java tự đoán kiểu của `x` từ vế phải | Chỉ là cách viết ngắn |
| `enum Day { MON, TUE }` | Một kiểu chỉ có vài giá trị cố định | [Nhập môn Java](../basics/01-java-basics.md#53-switch) |
| `List<String>` | Danh sách **chỉ chứa** `String` | [Mục 4 của bài này](#4-generics-dấu--nghĩa-là-gì) |

Một ví dụ dùng gần hết bảng trên. Thử đọc trước, rồi xem lời giải thích bên dưới:

```java
import java.util.ArrayList;
import java.util.List;

record Task(String name, int days) { }

public class Main {
    public static void main(String[] args) {
        List<Task> tasks = new ArrayList<>();
        tasks.add(new Task("Homework", 1));
        tasks.add(new Task("Essay", 7));
        tasks.add(new Task("Slides", 3));

        tasks.removeIf(t -> t.days() > 5);
        for (Task t : tasks) {
            String label = t.days() == 1 ? "urgent" : "ok";
            System.out.println(t.name() + ": " + label);
        }

        try {
            tasks.get(99);
        } catch (IndexOutOfBoundsException e) {
            System.out.println("no such task");
        }
    }
}
```

**Kết quả:**

```text
Homework: urgent
Slides: ok
no such task
```

- `new Task("Essay", 7)` tạo một công việc, không cần viết constructor vì đã có `record`.
- `tasks.removeIf(t -> t.days() > 5)` là "xóa mọi `t` còn hơn 5 ngày".
- `t.days() == 1 ? "urgent" : "ok"` là "còn 1 ngày thì `urgent`, không thì `ok`".
- `tasks.get(99)` hỏi một vị trí không tồn tại. Không có `try` thì chương trình sập ngay tại đó, có `catch` thì nó in lời nhắn rồi chạy tiếp.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Collection** | Một đối tượng chứa nhiều đối tượng khác | Cái hộp đựng đồ |
| **Framework** | Bộ công cụ làm sẵn, dùng chung một quy ước | Bộ hộp nhựa cùng hãng, nắp dùng lẫn được |
| **Phần tử (element)** | Một món nằm trong collection | Một món đồ trong hộp |
| **Khóa và giá trị (key, value)** | Dùng khóa để tìm ra giá trị | Tên món và giá tiền |
| **Chỉ số (index)** | Vị trí của phần tử, đếm từ 0 | Số ghế trong rạp |
| **Generics** `<...>` | Nhãn ghi loại đồ được phép bỏ vào | Nhãn "chỉ đựng gia vị" |
| **Kiểu bọc (wrapper)** | Phiên bản đối tượng của kiểu nguyên thủy: `Integer` cho `int` | Đồng xu bỏ trong phong bì |
| **Duyệt (iterate)** | Đi qua từng phần tử một | Điểm danh cả lớp |
| **Big O** | Cách nói số bước tăng thế nào khi dữ liệu nhiều lên | "Đông gấp đôi thì chờ lâu gấp đôi" |
| **Không sửa được (unmodifiable)** | Tạo xong thì không thêm, không xóa được | Tờ thực đơn ép nhựa |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1 đến 3.3, 4.1 đến 4.3, 5.1, 5.2, 6.1 đến 6.4, 7, 11 | Biết bốn nhóm, dùng được các thao tác cơ bản |
| **Lần hai** | 3.4, 5.3, 5.4, 6.5, 8, 9, 10, 14 | Tránh được lỗi hay gặp, chọn collection có lý do |
| **Khi ôn phỏng vấn** | 4.4, 12, 13 | Trả lời câu hỏi mở rộng và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#17-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao cần Collections Framework?

### 1.1. Mảng và những điều bất tiện

Trước giờ, muốn giữ nhiều giá trị ta dùng **mảng**. Mảng nhanh và đơn giản, nhưng có một giới hạn lớn: **kích thước cố định ngay từ lúc tạo**.

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        String[] drinks = {"Milk tea", "Latte", "Matcha"};

        try {
            drinks[3] = "Peach tea";                    // món thứ tư, không còn chỗ
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Error: " + e.getMessage());
        }

        // Muốn thêm thì phải tự tạo mảng lớn hơn rồi chép sang
        String[] bigger = Arrays.copyOf(drinks, drinks.length + 1);
        bigger[3] = "Peach tea";
        System.out.println(Arrays.toString(bigger));
    }
}
```

**Kết quả:**

```text
Error: Index 3 out of bounds for length 3
[Milk tea, Latte, Matcha, Peach tea]
```

Ngoài ra, với mảng bạn còn phải **tự viết** nhiều thứ:

| Việc cần làm | Với mảng |
| :--- | :--- |
| Thêm khi đã đầy | Tạo mảng mới, chép sang |
| Xóa một phần tử ở giữa | Tự dồn các phần tử phía sau lên |
| Kiểm tra có chứa giá trị nào không | Tự viết vòng lặp |
| Không cho trùng | Tự kiểm tra trước khi thêm |
| Tra giá theo tên món | Tự giữ hai mảng song song, rất dễ lệch |

Cùng việc đó với `ArrayList`, loại collection hay dùng nhất:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> drinks = new ArrayList<>();
        drinks.add("Milk tea");
        drinks.add("Latte");
        drinks.add("Matcha");
        drinks.add("Peach tea");                        // tự có thêm chỗ
        drinks.remove("Latte");                         // tự dồn lại

        System.out.println(drinks);
        System.out.println(drinks.contains("Matcha"));  // tự tìm
        System.out.println(drinks.size());
    }
}
```

**Kết quả:**

```text
[Milk tea, Matcha, Peach tea]
true
3
```

![Mảng đầy thì phải tự tạo mảng mới và chép sang, ArrayList tự lo việc đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-array-vs-list.png)

### 1.2. Collections Framework là gì?

**Collections Framework** là bộ interface và lớp có sẵn trong Java (phần lớn ở gói `java.util`) để **lưu và xử lý nhóm đối tượng**. Nó gồm ba phần:

| Phần | Vai trò | Ví dụ |
| :--- | :--- | :--- |
| **Interface** | Quy định *làm được việc gì* | `List`, `Set`, `Queue`, `Map` |
| **Lớp cài đặt** | Quyết định *làm bằng cách nào* | `ArrayList`, `HashSet`, `ArrayDeque`, `HashMap` |
| **Thuật toán** | Các việc dùng chung cho nhiều loại | `Collections.sort()`, `Collections.max()` |

Nếu bạn đã học [bài Interface](../oop/08-interface.md), đây chính là ví dụ đẹp nhất của nó: một hợp đồng `List`, nhiều lớp cùng ký, và nơi sử dụng chỉ cần biết hợp đồng.

**Lợi ích:** không phải tự viết lại những thứ khó và dễ sai, chạy nhanh vì đã được tối ưu nhiều năm, và mọi lập trình viên Java đọc vào đều hiểu.

### 1.3. Khi nào vẫn dùng mảng?

| | Mảng | Collection |
| :--- | :--- | :--- |
| Kích thước | Cố định | Tự thay đổi |
| Chứa được | Cả kiểu nguyên thủy và đối tượng | Chỉ đối tượng (`int` phải thành `Integer`) |
| Độ dài | `arr.length` | `list.size()` |
| In ra | Phải dùng `Arrays.toString(arr)` | `System.out.println(list)` là đủ |
| Phép toán có sẵn | Rất ít | Nhiều: `add`, `remove`, `contains`... |
| Bộ nhớ cho số nguyên | Gọn | Tốn hơn |

**Quy tắc đơn giản:** mặc định dùng collection. Dùng mảng khi số lượng biết trước và không đổi (12 tháng, bàn cờ 8 x 8), hoặc khi xử lý rất nhiều số và cần tiết kiệm bộ nhớ.

---

## 2. Bốn nhóm chính

### 2.1. Bốn kiểu cất đồ

Mỗi nhóm trả lời một câu hỏi khác nhau:

| Nhóm | Câu hỏi | Đặc điểm | Ở quán trà sữa |
| :--- | :--- | :--- | :--- |
| **`List`** | "Món thứ mấy?" | Có thứ tự, có chỉ số, **cho trùng** | Sổ đơn hàng |
| **`Set`** | "Có trong nhóm chưa?" | **Không trùng** | Danh sách thành viên |
| **`Queue`** | "Tới lượt ai?" | Lấy ra theo quy tắc, thường là vào trước ra trước | Hàng chờ |
| **`Map`** | "Tên này ứng với cái gì?" | Từng cặp **khóa và giá trị**, khóa không trùng | Bảng giá |

![List là dãy ô đánh số, Set là túi không trùng, Queue là hàng người, Map là bảng tra hai cột](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-four-types.png)

### 2.2. Cùng dữ liệu, bốn kết quả

Bốn ly nước được gọi theo thứ tự: latte, trà sữa, latte, matcha. Bỏ vào bốn loại collection:

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Queue;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        String[] orders = {"Latte", "Milk tea", "Latte", "Matcha"};

        List<String> list = new ArrayList<>();
        Set<String> set = new HashSet<>();
        Queue<String> queue = new ArrayDeque<>();
        Map<String, Integer> count = new HashMap<>();

        for (String drink : orders) {
            list.add(drink);
            set.add(drink);
            queue.offer(drink);
            count.put(drink, count.getOrDefault(drink, 0) + 1);   // số lần đã thấy, cộng 1
        }

        System.out.println("List:  " + list + ", item 1 = " + list.get(1));
        System.out.println("Set:   " + set + ", size = " + set.size());
        System.out.println("Queue: first out = " + queue.poll() + ", remaining " + queue);
        System.out.println("Map:   " + count + ", latte = " + count.get("Latte"));
    }
}
```

**Kết quả:**

```text
List:  [Latte, Milk tea, Latte, Matcha], item 1 = Milk tea
Set:   [Milk tea, Latte, Matcha], size = 3
Queue: first out = Latte, remaining [Milk tea, Latte, Matcha]
Map:   {Milk tea=1, Latte=2, Matcha=1}, latte = 2
```

Nhìn từng dòng:

- **`List`** giữ đủ bốn ly, đúng thứ tự gọi. Chỉ số đếm **từ 0**, nên món 1 là `Milk tea`.
- **`Set`** chỉ còn ba món. Lần thêm `Latte` thứ hai bị bỏ qua. Thứ tự in ra **không phải** thứ tự thêm vào: `Latte` được thêm trước mà lại đứng sau.
- **`Queue`** đưa ra món vào đầu tiên, phần còn lại dồn lên.
- **`Map`** nhớ mỗi món đi kèm một con số.

> [!WARNING]
> `HashSet` và `HashMap` **không hứa gì về thứ tự**. Nếu bạn chạy thử mà thấy đúng thứ tự thì chỉ là tình cờ. Cần thứ tự thì dùng `LinkedHashSet`, `LinkedHashMap` (theo lúc thêm) hoặc `TreeSet`, `TreeMap` (theo giá trị tăng dần).

### 2.3. Bảng so sánh

| | `List` | `Set` | `Queue` | `Map` |
| :--- | :---: | :---: | :---: | :---: |
| Cho phần tử trùng | Có | Không | Có | Khóa: không, giá trị: có |
| Lấy theo chỉ số | Có | Không | Không | Không, lấy theo khóa |
| Có thứ tự | Có | Tùy lớp | Tùy lớp | Tùy lớp |
| Là `Collection` | Có | Có | Có | **Không** |
| Thêm bằng | `add(e)` | `add(e)` | `offer(e)` | `put(k, v)` |
| Lớp hay dùng nhất | `ArrayList` | `HashSet` | `ArrayDeque` | `HashMap` |

---

## 3. Cây phân cấp

### 3.1. Nhìn toàn cảnh

![Iterable đứng đầu, Collection chia thành List, Set, Queue, còn Map đứng thành một cây riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-hierarchy.png)

Đọc từ trên xuống:

- **`Iterable`**: "duyệt được bằng vòng lặp for-each".
- **`Collection`**: thêm các thao tác chung như `add`, `remove`, `size`, `contains`.
- **`List`, `Set`, `Queue`**: mỗi interface thêm quy tắc riêng của nhóm mình.
- **`Deque`**: hàng đợi hai đầu, thêm và lấy được ở cả đầu lẫn cuối.
- Hàng dưới cùng là các **lớp** thật sự, thứ bạn viết sau chữ `new`.

Bạn không cần nhớ cả cây. **Bốn lớp giải quyết phần lớn công việc hằng ngày** là `ArrayList`, `HashSet`, `ArrayDeque` và `HashMap`.

### 3.2. Vì sao Map đứng riêng?

`Collection` chứa **từng phần tử một**, nên có `add(e)`. `Map` chứa **từng cặp**, nên cần `put(khóa, giá trị)`. Hai cách dùng khác nhau quá nhiều để chung một interface.

`Map` vẫn được coi là thành viên của Collections Framework, và nó cho bạn "nhìn" nội dung dưới dạng collection:

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> prices = new TreeMap<>();
        prices.put("Milk tea", 35);
        prices.put("Latte", 45);
        prices.put("Matcha", 45);

        System.out.println(prices.keySet());      // Set các khóa
        System.out.println(prices.values());      // Collection các giá trị, có thể trùng
        System.out.println(prices.entrySet());    // Set các cặp
    }
}
```

**Kết quả:**

```text
[Latte, Matcha, Milk tea]
[45, 45, 35]
[Latte=45, Matcha=45, Milk tea=35]
```

**Đọc kết quả:** `keySet()` cho các khóa (không trùng nên là `Set`), `values()` cho các giá trị (45 xuất hiện hai lần, được phép trùng), `entrySet()` cho từng cặp `khóa=giá trị`. Tên món hiện theo chữ cái vì ví dụ dùng `TreeMap`, loại `Map` luôn xếp theo khóa. Học kỹ ở [bài 13](./13-map.md#3-duyệt-map).

### 3.3. Đọc tên lớp là đoán được cách làm việc

Tên các lớp được ghép theo công thức **cách cất bên trong + nhóm**:

![ArrayList là mảng cộng List, HashSet là băm cộng Set, TreeMap là cây cộng Map](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-naming.png)

| Phần đầu | Bên trong là | Nghĩa là |
| :--- | :--- | :--- |
| `Array` | Mảng | Lấy theo vị trí rất nhanh |
| `Linked` | Các nút nối nhau | Với `LinkedHashSet`, `LinkedHashMap`: nhớ thứ tự thêm vào |
| `Hash` | Bảng băm | Tìm rất nhanh, không có thứ tự |
| `Tree` | Cây | Lúc nào cũng được sắp xếp |

Gặp `LinkedHashMap` lần đầu, bạn vẫn đoán được: là `Map`, tìm nhanh nhờ `Hash`, nhớ thứ tự nhờ `Linked`.

### 3.4. Collection, Collections và Arrays

Ba cái tên rất hay bị nhầm, và là câu phỏng vấn quen thuộc:

| Tên | Là gì | Dùng để |
| :--- | :--- | :--- |
| `Collection` | **Interface** | Kiểu chung của `List`, `Set`, `Queue` |
| `Collections` | **Lớp tiện ích**, toàn phương thức `static` | Sắp xếp, đảo, tìm lớn nhất trên collection |
| `Arrays` | **Lớp tiện ích**, toàn phương thức `static` | Sắp xếp, in, chép **mảng** |

Mẹo nhớ: có chữ **s** ở cuối là **hộp dụng cụ**.

---

## 4. Generics: dấu <> nghĩa là gì?

Mục này chỉ giới thiệu vừa đủ để dùng collection. Muốn học trọn vẹn, xem [phần Generics](../generics/01-generic-classes.md) gồm 6 bài.

### 4.1. Khi không ghi kiểu

Trong `List<String>`, phần `<String>` nói rằng danh sách này **chỉ chứa chuỗi**. Trước Java 5 chưa có cách viết này, và chuyện sau hay xảy ra:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List prices = new ArrayList();      // không ghi kiểu, bỏ gì vào cũng được
        prices.add(35);
        prices.add("45");                   // lỡ tay bỏ một chuỗi, không ai cản

        try {
            int total = 0;
            for (Object p : prices) {
                total += (Integer) p;       // tới "45" thì hỏng
            }
            System.out.println(total);
        } catch (ClassCastException e) {
            System.out.println("ClassCastException at runtime");
        }
    }
}
```

**Kết quả:**

```text
ClassCastException at runtime
```

Lỗi nằm ở dòng `add("45")`, nhưng chương trình lại hỏng ở **một dòng khác, vào lúc đang chạy**. Đây là loại lỗi khó tìm nhất.

### 4.2. Khi có ghi kiểu

Thêm `<Integer>`, trình biên dịch chặn ngay tại chỗ sai:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> prices = new ArrayList<>();
        prices.add(35);
        prices.add("45");
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:8: error: incompatible types: String cannot be converted to Integer
        prices.add("45");
                   ^
```

Câu báo lỗi dịch ra là: *kiểu không khớp, `String` không đổi được thành `Integer`*. Ngoài ra khi lấy ra cũng không cần ép kiểu nữa: `int p = prices.get(0);`.

![Hộp không nhãn thì bỏ gì vào cũng được và hỏng lúc lấy ra, hộp có nhãn thì bị chặn ngay lúc bỏ vào](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-generics.png)

### 4.3. Dấu <> trống và kiểu nguyên thủy

**Dấu `<>` trống** (gọi là *diamond*) ở bên phải nghĩa là "giống bên trái, tự suy ra giúp tôi":

```java
List<String> a = new ArrayList<String>();   // viết đầy đủ
List<String> b = new ArrayList<>();         // như trên, gọn hơn, nên dùng
```

**Không viết được `List<int>`.** Collection chỉ chứa đối tượng, nên phải dùng kiểu bọc:

| Nguyên thủy | Kiểu bọc |
| :--- | :--- |
| `int` | `Integer` |
| `long` | `Long` |
| `double` | `Double` |
| `boolean` | `Boolean` |
| `char` | `Character` |

Viết `list.add(5)` vẫn được, vì Java tự đổi `int` thành `Integer` (**boxing**) khi bỏ vào, và đổi ngược lại (**unboxing**) khi lấy ra.

### 4.4. Cái bẫy của việc tự đổi kiểu

*Phần nâng cao, lần đầu học có thể bỏ qua.*

`Map.get()` trả về `null` khi không có khóa. Nếu bạn hứng bằng `int`, Java phải đổi `null` thành `int`, và không làm được:

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> prices = new HashMap<>();
        prices.put("Latte", 45);

        Integer missing = prices.get("Cola");
        System.out.println(missing);

        try {
            int price = prices.get("Cola");               // null không thành int được
            System.out.println(price);
        } catch (NullPointerException e) {
            System.out.println("NullPointerException");
        }

        System.out.println(prices.getOrDefault("Cola", 0));   // cách an toàn
    }
}
```

**Kết quả:**

```text
null
NullPointerException
0
```

Một bẫy khác: so sánh hai `Integer` bằng `==`. Xem câu đố ở [mục 13.2](#132-so-sánh-hai-số-trong-list).

---

## 5. Các thao tác chung

### 5.1. Bảng thao tác

Mọi `List`, `Set`, `Queue` đều có những phương thức này, vì chúng nằm ở interface `Collection`:

| Phương thức | Việc làm | Trả về |
| :--- | :--- | :--- |
| `add(e)` | Thêm một phần tử | `true` nếu collection có thay đổi |
| `remove(o)` | Xóa **một** phần tử bằng `o` | `true` nếu có xóa |
| `contains(o)` | Có chứa `o` không | `true` hoặc `false` |
| `size()` | Số phần tử | `int` |
| `isEmpty()` | Có rỗng không | `true` hoặc `false` |
| `clear()` | Xóa hết | Không trả về |
| `addAll(c)` | Thêm tất cả phần tử của `c` | `true` nếu có thay đổi |
| `removeIf(điều kiện)` | Xóa mọi phần tử thỏa điều kiện | `true` nếu có xóa |

`Map` có bộ riêng: `put(k, v)`, `get(k)`, `remove(k)`, `containsKey(k)`, `size()`, `isEmpty()`, `clear()`.

### 5.2. Ví dụ

```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.HashSet;

public class Main {
    static void test(String name, Collection<String> c) {
        System.out.println("--- " + name);
        System.out.println("add An:       " + c.add("An"));
        System.out.println("add Binh:     " + c.add("Binh"));
        System.out.println("add An again: " + c.add("An"));
        System.out.println("size:         " + c.size());
        System.out.println("remove An:    " + c.remove("An"));
        System.out.println("contains An:  " + c.contains("An"));
        System.out.println("remove Chi:   " + c.remove("Chi"));
    }

    public static void main(String[] args) {
        test("ArrayList", new ArrayList<>());
        test("HashSet", new HashSet<>());
    }
}
```

**Kết quả:**

```text
--- ArrayList
add An:       true
add Binh:     true
add An again: true
size:         3
remove An:    true
contains An:  true
remove Chi:   false
--- HashSet
add An:       true
add Binh:     true
add An again: false
size:         2
remove An:    true
contains An:  false
remove Chi:   false
```

Hai điều đáng chú ý:

- `HashSet.add("An")` lần hai trả về **`false`**: đã có rồi, không có gì thay đổi. Nhiều người dùng chính giá trị này để phát hiện trùng.
- `ArrayList.remove("An")` chỉ xóa **bản đầu tiên**, nên `contains("An")` vẫn là `true`.

Phương thức `test` nhận kiểu `Collection<String>` nên dùng được cho cả hai loại. Đó là [đa hình](../oop/06-polymorphism.md) trong công việc thật.

### 5.3. Thao tác giữa hai nhóm

```java
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        Set<String> monday = new TreeSet<>(List.of("An", "Binh", "Chi"));
        Set<String> tuesday = new TreeSet<>(List.of("Binh", "Chi", "Dung"));

        Set<String> either = new TreeSet<>(monday);     // chép ra trước, để giữ nguyên bản gốc
        either.addAll(tuesday);
        System.out.println("Either day:  " + either);

        Set<String> both = new TreeSet<>(monday);
        both.retainAll(tuesday);
        System.out.println("Both days:   " + both);

        Set<String> onlyMonday = new TreeSet<>(monday);
        onlyMonday.removeAll(tuesday);
        System.out.println("Only Monday: " + onlyMonday);

        System.out.println(either.containsAll(monday));
    }
}
```

**Kết quả:**

```text
Either day:  [An, Binh, Chi, Dung]
Both days:   [Binh, Chi]
Only Monday: [An]
true
```

![Hai tập khách thứ hai và thứ ba: addAll lấy cả hai, retainAll lấy phần chung, removeAll lấy phần chỉ có ở thứ hai](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-set-operations.png)

> [!IMPORTANT]
> Ba phương thức này **sửa thẳng** collection đang gọi. Muốn giữ bản gốc thì chép ra một bản mới trước, như ví dụ trên.

### 5.4. contains tìm bằng equals

`contains` và `remove` hỏi "có phần tử nào **bằng** cái này không", và chữ "bằng" được quyết định bởi phương thức `equals`. Lớp chưa ghi đè `equals` thì hai đối tượng khác nhau luôn bị coi là khác, dù nội dung y hệt:

```java
import java.util.ArrayList;
import java.util.List;

class Customer {
    final String name;

    Customer(String name) {
        this.name = name;
    }
}

record Member(String name) { }              // record có sẵn equals theo nội dung

public class Main {
    public static void main(String[] args) {
        List<Customer> customers = new ArrayList<>();
        customers.add(new Customer("Lan"));
        System.out.println(customers.contains(new Customer("Lan")));

        List<Member> members = new ArrayList<>();
        members.add(new Member("Lan"));
        System.out.println(members.contains(new Member("Lan")));
    }
}
```

**Kết quả:**

```text
false
true
```

Với `HashSet` và `HashMap` còn cần cả `hashCode`. Bạn đã gặp chuyện này ở [bài ghi đè phương thức, mục 7](../oop/04-method-overriding.md#7-ghi-đè-tostring-equals-và-hashcode), và [bài 8](./08-equals-and-hash-code.md) của phần này sẽ nói kỹ.

---

## 6. Duyệt qua từng phần tử

### 6.1. Vòng lặp for-each

Cách phổ biến nhất, dùng được cho **mọi** `Collection` và cả mảng:

```java
for (String drink : drinks) {
    System.out.println(drink);
}
```

Đọc là: "với mỗi `drink` nằm trong `drinks`, hãy làm...".

### 6.2. Vòng lặp có chỉ số

Chỉ dùng cho `List`, khi bạn **cần biết vị trí**:

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> queue = List.of("An", "Binh", "Chi");
        for (int i = 0; i < queue.size(); i++) {
            System.out.println((i + 1) + ". " + queue.get(i));
        }
    }
}
```

**Kết quả:**

```text
1. An
2. Binh
3. Chi
```

`Set` không có `get(i)`, vì phần tử của nó không có vị trí.

### 6.3. Phương thức forEach

Viết gọn bằng lambda:

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> drinks = List.of("Milk tea", "Latte");
        drinks.forEach(d -> System.out.println("- " + d));
        drinks.forEach(System.out::println);      // còn gọn hơn khi chỉ cần in
    }
}
```

**Kết quả:**

```text
- Milk tea
- Latte
Milk tea
Latte
```

**Đọc code:** `d -> System.out.println("- " + d)` là một **lambda**, đọc là "với mỗi `d`, hãy in ra dấu gạch và `d`". Danh sách sẽ lần lượt đưa từng phần tử vào `d`. Dòng dưới, `System.out::println`, là cách viết gọn hơn nữa khi việc cần làm chỉ là gọi đúng một phương thức có sẵn. Chưa quen thì cứ dùng for-each, kết quả như nhau. Xem thêm [cú pháp cần đọc được](#cú-pháp-java-cần-đọc-được) ở đầu bài.

### 6.4. Duyệt Map

`Map` không đứng thẳng vào for-each được, phải lấy ra tập các cặp bằng `entrySet()`:

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> prices = new LinkedHashMap<>();
        prices.put("Milk tea", 35);
        prices.put("Latte", 45);

        for (Map.Entry<String, Integer> entry : prices.entrySet()) {
            System.out.println(entry.getKey() + " costs " + entry.getValue());
        }

        for (String name : prices.keySet()) {             // chỉ cần khóa
            System.out.println(name);
        }

        prices.forEach((name, price) -> System.out.println(name + " = " + price));
    }
}
```

**Kết quả:**

```text
Milk tea costs 35
Latte costs 45
Milk tea
Latte
Milk tea = 35
Latte = 45
```

**Ba cách, chọn theo thứ bạn cần:** cần cả khóa lẫn giá trị thì `entrySet()`, trong đó `getKey()` lấy khóa và `getValue()` lấy giá trị. Chỉ cần khóa thì `keySet()`. Muốn viết ngắn thì `forEach` với lambda hai tham số: `(name, price) -> ...`.

### 6.5. Xóa khi đang duyệt

Đây là lỗi gần như ai học collection cũng gặp:

```java
import java.util.ArrayList;
import java.util.ConcurrentModificationException;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> prices = new ArrayList<>(List.of(35, 20, 45, 15));
        try {
            for (Integer p : prices) {
                if (p < 30) {
                    prices.remove(p);               // rút ghế khi đang đếm ghế
                }
            }
        } catch (ConcurrentModificationException e) {
            System.out.println("ConcurrentModificationException");
        }

        List<Integer> again = new ArrayList<>(List.of(35, 20, 45, 15));
        again.removeIf(p -> p < 30);                // cách đúng và gọn nhất
        System.out.println(again);
    }
}
```

**Kết quả:**

```text
ConcurrentModificationException
[35, 45]
```

![Bạn vừa đếm ghế vừa có người rút ghế thì đếm sai, nên Java dừng lại và báo lỗi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-remove-while-looping.png)

Hãy hình dung bạn đang đếm ghế trong phòng mà có người rút bớt ghế ra. Bạn không còn biết mình đã đếm tới đâu. Java phát hiện điều đó và dừng lại, thay vì cho ra kết quả sai.

> [!TIP]
> Cần xóa theo điều kiện thì dùng **`removeIf`**. [Bài 17](./17-iterator.md#3-xóa-trong-lúc-duyệt) dạy cách còn lại là dùng `Iterator`.

---

## 7. Khai báo bằng interface

Từ đầu bài, bên trái luôn là interface, bên phải mới là lớp:

```java
List<String> drinks = new ArrayList<>();        // nên viết
ArrayList<String> drinks2 = new ArrayList<>();  // chạy được, nhưng không nên
```

Lý do: phần còn lại của chương trình chỉ dựa vào hợp đồng `List`. Mai cần đổi sang lớp khác thì **chỉ sửa đúng một chỗ**:

```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    // Nhận kiểu càng chung, càng nhiều nơi dùng được
    static int totalLength(Collection<String> words) {
        int total = 0;
        for (String w : words) {
            total += w.length();
        }
        return total;
    }

    public static void main(String[] args) {
        List<String> list = new ArrayList<>(List.of("tea", "milk", "tea"));
        Set<String> set = new HashSet<>(list);

        System.out.println(totalLength(list));
        System.out.println(totalLength(set));       // "tea" chỉ còn một
    }
}
```

**Kết quả:**

```text
10
7
```

![Phần còn lại của chương trình chỉ nối vào ổ cắm List, phía sau thay ArrayList hay LinkedList đều được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-interface-first.png)

| Vị trí | Nên dùng kiểu |
| :--- | :--- |
| Biến, thuộc tính | `List`, `Set`, `Map`, `Deque` |
| Tham số | Kiểu chung nhất đủ dùng: `Collection`, hoặc `List` khi cần vị trí |
| Kiểu trả về | `List`, `Set`, `Map` để người gọi biết đặc điểm |
| Sau chữ `new` | Lớp cụ thể |

---

## 8. Tạo collection nhanh

### 8.1. Ba cách và chỗ khác nhau

Ba dòng này trông giống nhau nhưng cho ra ba thứ khác hẳn:

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class Main {
    static void tryIt(String name, List<String> list) {
        String set;
        String add;
        try {
            list.set(0, "X");
            set = "ok";
        } catch (UnsupportedOperationException e) {
            set = "refused";
        }
        try {
            list.add("Y");
            add = "ok";
        } catch (UnsupportedOperationException e) {
            add = "refused";
        }
        System.out.println(name + ": set " + set + ", add " + add + " -> " + list);
    }

    public static void main(String[] args) {
        tryIt("List.of      ", List.of("A", "B"));
        tryIt("Arrays.asList", Arrays.asList("A", "B"));
        tryIt("new ArrayList", new ArrayList<>(List.of("A", "B")));
    }
}
```

**Kết quả:**

```text
List.of      : set refused, add refused -> [A, B]
Arrays.asList: set ok, add refused -> [X, B]
new ArrayList: set ok, add ok -> [X, B, Y]
```

| Cách | Sửa phần tử | Thêm, xóa | Chứa `null` | Dùng khi |
| :--- | :---: | :---: | :---: | :--- |
| `List.of(...)` | Không | Không | Không | Dữ liệu cố định |
| `Arrays.asList(...)` | Có | Không | Có | Bọc một mảng có sẵn |
| `new ArrayList<>(...)` | Có | Có | Có | Cần thay đổi về sau |

`Set.of(...)` và `Map.of(khóa, giá trị, ...)` cũng có, và cũng không sửa được.

> [!TIP]
> Muốn vừa viết nhanh vừa sửa được thì ghép hai cách: `new ArrayList<>(List.of("A", "B"))`.

### 8.2. Khung nhìn và bản sao

Hai cách để đưa danh sách ra ngoài mà không cho sửa, nhưng chúng khác nhau khi **bản gốc thay đổi**:

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> menu = new ArrayList<>(List.of("Milk tea", "Latte"));

        List<String> view = Collections.unmodifiableList(menu);   // cửa kính nhìn vào menu
        List<String> copy = List.copyOf(menu);                    // tấm ảnh chụp menu

        menu.add("Matcha");
        System.out.println("view: " + view);
        System.out.println("copy: " + copy);
    }
}
```

**Kết quả:**

```text
view: [Milk tea, Latte, Matcha]
copy: [Milk tea, Latte]
```

![Khung nhìn như cửa kính thấy mọi thay đổi bên trong, bản sao như tấm ảnh giữ nguyên lúc chụp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-view-vs-copy.png)

Cả hai đều từ chối `add`. **Khung nhìn** thay đổi theo bản gốc, **bản sao** thì không. Đây là công cụ cho việc *sao chép phòng vệ* ở [bài đóng gói](../oop/02-encapsulation.md#6-đóng-gói-thuộc-tính-kiểu-tham-chiếu).

### 8.3. Đổi qua lại giữa các loại

Hầu hết các lớp đều có constructor nhận một collection khác, nên đổi loại chỉ cần một dòng:

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        List<String> orders = List.of("Milk tea", "Latte", "Milk tea", "Matcha");

        List<String> unique = new ArrayList<>(new LinkedHashSet<>(orders));   // bỏ trùng, giữ thứ tự
        System.out.println(unique);

        System.out.println(new TreeSet<>(orders));                            // bỏ trùng, xếp theo chữ cái

        String[] array = orders.toArray(new String[0]);                       // sang mảng
        System.out.println(array.length + " " + Arrays.toString(array));

        List<String> back = new ArrayList<>(Arrays.asList(array));            // từ mảng về
        System.out.println(back.equals(orders));
    }
}
```

**Kết quả:**

```text
[Milk tea, Latte, Matcha]
[Latte, Matcha, Milk tea]
4 [Milk tea, Latte, Milk tea, Matcha]
true
```

**Đọc từ trong ra ngoài:** `new ArrayList<>(new LinkedHashSet<>(orders))` làm hai việc nối nhau. Đổ `orders` vào `LinkedHashSet` thì phần tử trùng bị loại mà thứ tự vẫn giữ. Rồi đổ tiếp kết quả đó sang `ArrayList` để lại dùng được `get(i)`. Danh sách gốc `orders` không hề thay đổi. `new String[0]` trong `toArray` chỉ để báo "hãy trả về mảng `String`", độ dài 0 là bình thường, Java tự tạo mảng đủ lớn.

---

## 9. Lớp tiện ích Collections

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> scores = new ArrayList<>(List.of(7, 9, 5, 9, 8));

        System.out.println("max:       " + Collections.max(scores));
        System.out.println("min:       " + Collections.min(scores));
        System.out.println("count 9:   " + Collections.frequency(scores, 9));

        Collections.sort(scores);
        System.out.println("sorted:    " + scores);
        Collections.reverse(scores);
        System.out.println("reversed:  " + scores);
        Collections.swap(scores, 0, 4);
        System.out.println("swap 0, 4: " + scores);
    }
}
```

**Kết quả:**

```text
max:       9
min:       5
count 9:   2
sorted:    [5, 7, 8, 9, 9]
reversed:  [9, 9, 8, 7, 5]
swap 0, 4: [5, 9, 8, 7, 9]
```

| Phương thức | Việc làm |
| :--- | :--- |
| `sort(list)`, `sort(list, comparator)` | Sắp xếp |
| `reverse(list)`, `shuffle(list)` | Đảo ngược, xáo trộn |
| `max(c)`, `min(c)` | Lớn nhất, nhỏ nhất |
| `frequency(c, o)` | Đếm số lần xuất hiện |
| `binarySearch(list, key)` | Tìm nhanh, danh sách **phải được sắp xếp trước** |
| `unmodifiableList(list)` | Khung nhìn không sửa được |
| `emptyList()` | Danh sách rỗng, không sửa được |

Sắp xếp theo tiêu chí riêng (theo giá, theo tên) dùng `Comparator`, đã học ở [bài Interface, mục 8](../oop/08-interface.md#8-comparable-và-comparator). Cách viết hay gặp hiện nay là `list.sort(comparator)`.

---

## 10. Nhanh hay chậm: Big O

### 10.1. Đếm số bước

Tìm một người trong danh sách 10 người thì dễ. Trong 1 triệu người thì sao? **Big O** mô tả **số bước tăng thế nào khi dữ liệu nhiều lên**:

| Ký hiệu | Đọc là | Số bước với 1.000.000 phần tử | Giống như |
| :--- | :--- | ---: | :--- |
| `O(1)` | Hằng số | Khoảng 1 | Mở đúng ngăn tủ có ghi tên |
| `O(log n)` | Logarit | Khoảng 20 | Tra từ điển, mỗi lần bỏ đi một nửa |
| `O(n)` | Tuyến tính | Tới 1.000.000 | Hỏi từng người một |

![Khi số phần tử tăng, O(n) dốc lên rất nhanh, O(log n) gần như nằm ngang, O(1) không đổi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-big-o.png)

### 10.2. Bảng tốc độ

| Lớp | Lấy theo vị trí hoặc khóa | Thêm | Tìm (`contains`) | Xóa theo giá trị |
| :--- | :---: | :---: | :---: | :---: |
| `ArrayList` | `O(1)` | Cuối: `O(1)`, giữa: `O(n)` | `O(n)` | `O(n)` |
| `LinkedList` | `O(n)` | Hai đầu: `O(1)` | `O(n)` | `O(n)` |
| `ArrayDeque` | Không có | Hai đầu: `O(1)` | `O(n)` | `O(n)` |
| `PriorityQueue` | Xem phần tử đầu: `O(1)` | `O(log n)` | `O(n)` | `O(n)` |
| `HashSet` | Không có | `O(1)` | `O(1)` | `O(1)` |
| `TreeSet` | Không có | `O(log n)` | `O(log n)` | `O(log n)` |
| `HashMap` | `O(1)` | `O(1)` | Theo khóa: `O(1)` | Theo khóa: `O(1)` |
| `TreeMap` | `O(log n)` | `O(log n)` | Theo khóa: `O(log n)` | Theo khóa: `O(log n)` |

Các ô `O(1)` của nhóm `Hash` là **trung bình**, khi `hashCode` được viết tốt. Thêm vào cuối `ArrayList` hoặc hai đầu `ArrayDeque` thỉnh thoảng tốn thêm vì phải mở rộng mảng, tính trung bình vẫn là `O(1)`.

### 10.3. Đếm tận mắt

Lớp `Ticket` dưới đây đếm số lần `equals` được gọi. Ta tìm chiếc vé **cuối cùng** trong 10.000 vé:

```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.HashSet;

class Ticket {
    static int compares = 0;
    final int id;

    Ticket(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object o) {
        compares++;
        return o instanceof Ticket t && t.id == id;
    }

    @Override
    public int hashCode() {
        return id;
    }
}

public class Main {
    static void find(String name, Collection<Ticket> tickets) {
        for (int i = 1; i <= 10_000; i++) {
            tickets.add(new Ticket(i));
        }
        Ticket.compares = 0;
        boolean found = tickets.contains(new Ticket(10_000));
        System.out.println(name + ": " + found + ", compared " + Ticket.compares + " times");
    }

    public static void main(String[] args) {
        find("ArrayList", new ArrayList<>());
        find("HashSet", new HashSet<>());
    }
}
```

**Kết quả:**

```text
ArrayList: true, compared 10000 times
HashSet: true, compared 1 times
```

![Tìm vé cuối cùng: ArrayList hỏi 10.000 lần, HashSet đi thẳng tới đúng ngăn và hỏi 1 lần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-contains-cost.png)

Đổi sang thời gian thật: danh sách 100.000 số, gọi `contains` 10.000 lần. Đo trên máy của mình, máy khác sẽ ra con số khác nhưng khoảng cách vẫn rất lớn:

| | Thời gian |
| :--- | ---: |
| `ArrayList` | Khoảng 1 giây |
| `HashSet` | Dưới 2 mili giây |

> [!IMPORTANT]
> Cần gọi `contains` nhiều lần trên dữ liệu lớn thì dùng `HashSet`, đừng dùng `ArrayList`. Đây là lỗi làm chậm chương trình phổ biến nhất của người mới.

---

## 11. Chọn collection nào?

Đi theo sơ đồ, trả lời từng câu hỏi:

```mermaid
flowchart TD
    A["Cần lưu nhiều thứ"] --> B{"Tra theo khóa?<br/>ví dụ tên ra giá"}
    B -- "Có" --> C{"Khóa cần thứ tự?"}
    C -- "Không" --> C1["HashMap"]
    C -- "Theo lúc thêm" --> C2["LinkedHashMap"]
    C -- "Tăng dần" --> C3["TreeMap"]
    B -- "Không" --> D{"Lấy ra theo lượt?"}
    D -- "Vào trước ra trước,<br/>hoặc vào sau ra trước" --> D1["ArrayDeque"]
    D -- "Ưu tiên trước" --> D2["PriorityQueue"]
    D -- "Không" --> E{"Cấm trùng?"}
    E -- "Không" --> E1["ArrayList"]
    E -- "Có" --> F{"Cần thứ tự?"}
    F -- "Không" --> F1["HashSet"]
    F -- "Theo lúc thêm" --> F2["LinkedHashSet"]
    F -- "Tăng dần" --> F3["TreeSet"]
```

Thử với vài tình huống:

| Tình huống | Chọn | Vì sao |
| :--- | :--- | :--- |
| Danh sách bài hát trong playlist | `ArrayList` | Có thứ tự, một bài có thể xuất hiện hai lần |
| Các email đã đăng ký, chặn trùng | `HashSet` | Không trùng, kiểm tra nhanh |
| Mã sinh viên ra thông tin sinh viên | `HashMap` | Tra theo khóa |
| Nút "hoàn tác" trong trình soạn thảo | `ArrayDeque` | Làm sau thì hủy trước |
| Hàng chờ in tài liệu | `ArrayDeque` | Vào trước ra trước |
| Bệnh nhân cấp cứu | `PriorityQueue` | Nặng hơn được khám trước |
| Từ điển, in theo thứ tự chữ cái | `TreeMap` | Tra theo từ, luôn được sắp xếp |
| Bảng xếp hạng theo điểm | `ArrayList` rồi sắp xếp | Hai người có thể bằng điểm, dùng điểm làm khóa của `Map` sẽ mất một người |
| Trang vừa xem, không lặp, đúng thứ tự | `LinkedHashSet` | Không trùng và nhớ thứ tự |

> [!TIP]
> **Phân vân thì dùng `ArrayList` hoặc `HashMap`.** Chỉ đổi khi có lý do rõ ràng. Nhờ khai báo bằng interface, đổi sau cũng không tốn công.

---

## 12. Những điều nên biết thêm

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 12.1. Lấy phần tử đầu và cuối trong Java 21

![getFirst lấy phần tử đầu, getLast lấy phần tử cuối, reversed cho danh sách theo chiều ngược lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/01-sequenced.png)

Trước Java 21, lấy phần tử cuối của danh sách phải viết `list.get(list.size() - 1)`. Java 21 thêm interface `SequencedCollection` cho các loại có thứ tự:

```java
import java.util.LinkedHashSet;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> list = List.of("An", "Binh", "Chi");
        System.out.println(list.getFirst() + " " + list.getLast());
        System.out.println(list.reversed());

        LinkedHashSet<String> set = new LinkedHashSet<>(list);
        System.out.println(set.getLast());
    }
}
```

**Kết quả:**

```text
An Chi
[Chi, Binh, An]
Chi
```

`HashSet` không có các phương thức này, vì nó không có khái niệm "đầu" và "cuối".

### 12.2. Những lớp cũ nên tránh

| Lớp cũ | Có từ | Dùng thay thế |
| :--- | :--- | :--- |
| `Vector` | Java 1.0 | `ArrayList` |
| `Stack` | Java 1.0 | `ArrayDeque` |
| `Hashtable` | Java 1.0 | `HashMap`, hoặc `ConcurrentHashMap` khi nhiều luồng |
| `Enumeration` | Java 1.0 | `Iterator` |

Các lớp này ra đời trước Collections Framework (Java 1.2). `Vector`, `Stack`, `Hashtable` khóa ở mọi thao tác nên chậm hơn khi chỉ có một luồng. Chúng vẫn chạy, và vẫn hay được hỏi khi phỏng vấn.

### 12.3. Dùng chung giữa nhiều luồng

`ArrayList`, `HashMap`, `HashSet` **không an toàn** khi nhiều luồng cùng sửa một lúc: có thể mất dữ liệu mà không báo lỗi. Khi đó dùng các lớp trong gói `java.util.concurrent`, như `ConcurrentHashMap` và `CopyOnWriteArrayList`. Chúng có bài riêng ở [phần Đa luồng](../multithreading/08-concurrent-utilities.md). Nếu mỗi luồng dùng collection riêng của mình thì không cần lo.

### 12.4. Loại nào chứa được null?

| Loại | `null` |
| :--- | :--- |
| `ArrayList`, `LinkedList` | Được, bao nhiêu cũng được |
| `HashSet`, `LinkedHashSet` | Được một |
| `HashMap`, `LinkedHashMap` | Một khóa `null`, giá trị thì tùy ý |
| `TreeSet`, khóa của `TreeMap` | Không, vì không so sánh được (khi dùng thứ tự tự nhiên) |
| `ArrayDeque`, `PriorityQueue` | Không |
| `List.of`, `Set.of`, `Map.of` | Không |
| `Hashtable`, `ConcurrentHashMap` | Không, cả khóa lẫn giá trị |

Cho dù được phép, cũng nên tránh bỏ `null` vào collection. Không có dữ liệu thì trả về **collection rỗng**, đừng trả về `null`: nơi gọi chỉ cần viết vòng lặp, không phải kiểm tra.

---

## 13. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 13.1. Xóa mà không bị báo lỗi

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("An", "Binh", "Chi", "Dung"));
        for (String n : names) {
            System.out.println("visit " + n);
            if (n.equals("Chi")) {
                names.remove(n);
            }
        }
        System.out.println(names);
    }
}
```

**Kết quả:**

```text
visit An
visit Binh
visit Chi
[An, Binh, Dung]
```

Không có lỗi nào, nhưng `Dung` **bị bỏ sót**. Xóa đúng phần tử áp chót thì số đã duyệt (3) vừa bằng kích thước mới (3), vòng lặp tưởng là đã xong. Lỗi im lặng còn nguy hiểm hơn lỗi có báo, nên đừng xóa trong for-each kể cả khi "chạy thử thấy được".

### 13.2. So sánh hai số trong List

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> a = List.of(100, 1000);
        List<Integer> b = List.of(100, 1000);
        System.out.println(a.get(0) == b.get(0));
        System.out.println(a.get(1) == b.get(1));
        System.out.println(a.get(1).equals(b.get(1)));
    }
}
```

**Kết quả:**

```text
true
false
true
```

`Integer` là đối tượng nên `==` so **địa chỉ**. Java dùng lại sẵn các `Integer` từ -128 tới 127, vì vậy 100 tình cờ đúng, 1000 thì sai. Luôn dùng `equals`.

### 13.3. final có chặn được không?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        final List<String> menu = new ArrayList<>();
        menu.add("Latte");
        menu.add("Matcha");
        System.out.println(menu);
    }
}
```

**Kết quả:**

```text
[Latte, Matcha]
```

`final` chỉ cấm **gán biến sang danh sách khác**, không cấm sửa bên trong. Muốn cấm sửa thì dùng `List.of` hoặc `List.copyOf`.

### 13.4. Hai collection bằng nhau khi nào?

```java
import java.util.ArrayList;
import java.util.HashSet;
import java.util.LinkedList;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        List<Integer> a = new ArrayList<>(List.of(1, 2, 3));
        List<Integer> b = new LinkedList<>(List.of(1, 2, 3));
        List<Integer> c = new ArrayList<>(List.of(3, 2, 1));
        Set<Integer> d = new HashSet<>(c);
        Set<Integer> e = new TreeSet<>(a);

        System.out.println(a.equals(b));
        System.out.println(a.equals(c));
        System.out.println(d.equals(e));
        System.out.println(a.equals(d));
    }
}
```

**Kết quả:**

```text
true
false
true
false
```

- Hai `List` bằng nhau khi cùng phần tử, **cùng thứ tự**, không cần cùng lớp.
- Hai `Set` bằng nhau khi cùng phần tử, thứ tự không tính.
- `List` không bao giờ bằng `Set`.

---

## 14. Ví dụ tổng hợp: một buổi sáng ở quán trà sữa

**Yêu cầu:** quay lại quán ở đầu bài.

- Có bảng giá, in theo đúng thứ tự trên thực đơn.
- Ghi lại mọi đơn hàng. Gọi món không có trong bảng giá thì từ chối.
- Khách xếp hàng, ai tới trước làm trước.
- Cuối buổi báo cáo: doanh thu, số khách khác nhau, và số ly bán được của từng món theo thứ tự chữ cái.

**Chọn collection:**

| Dữ liệu | Chọn | Lý do |
| :--- | :--- | :--- |
| Bảng giá | `LinkedHashMap` | Tra theo tên món, giữ thứ tự thực đơn |
| Sổ đơn hàng | `ArrayList` | Giữ đủ mọi đơn |
| Hàng chờ | `ArrayDeque` | Vào trước ra trước |
| Khách khác nhau | `HashSet` | Không trùng, chỉ cần đếm |
| Báo cáo từng món | `TreeMap` | Xếp theo chữ cái |

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Queue;
import java.util.Set;
import java.util.TreeMap;

record Order(String customer, String drink) { }

class TeaShop {
    private final Map<String, Integer> prices = new LinkedHashMap<>();
    private final List<Order> history = new ArrayList<>();
    private final Queue<Order> waiting = new ArrayDeque<>();

    void addDrink(String name, int price) {
        prices.put(name, price);
    }

    void printMenu() {
        prices.forEach((name, price) -> System.out.println("  " + name + ": " + price));
    }

    void order(String customer, String drink) {
        if (!prices.containsKey(drink)) {
            System.out.println("Sorry " + customer + ", no " + drink);
            return;
        }
        Order order = new Order(customer, drink);
        history.add(order);
        waiting.offer(order);
    }

    void serveNext() {
        Order next = waiting.poll();                // null khi không còn ai chờ
        if (next == null) {
            System.out.println("Nobody is waiting");
            return;
        }
        System.out.println("Serving " + next.customer() + ": " + next.drink()
                + " (" + waiting.size() + " waiting)");
    }

    int revenue() {
        int total = 0;
        for (Order o : history) {
            total += prices.get(o.drink());
        }
        return total;
    }

    int customerCount() {
        Set<String> names = new HashSet<>();
        for (Order o : history) {
            names.add(o.customer());                // tên trùng tự bị bỏ qua
        }
        return names.size();
    }

    Map<String, Integer> soldByDrink() {
        Map<String, Integer> sold = new TreeMap<>();
        for (Order o : history) {
            sold.merge(o.drink(), 1, Integer::sum); // chưa có thì ghi 1, có rồi thì cộng 1
        }
        return sold;
    }
}

public class Main {
    public static void main(String[] args) {
        TeaShop shop = new TeaShop();
        shop.addDrink("Milk tea", 35);
        shop.addDrink("Latte", 45);
        shop.addDrink("Matcha", 45);
        System.out.println("Menu:");
        shop.printMenu();

        shop.order("Lan", "Milk tea");
        shop.order("Minh", "Latte");
        shop.order("Hoa", "Cola");
        shop.order("Lan", "Milk tea");

        shop.serveNext();
        shop.serveNext();
        shop.serveNext();
        shop.serveNext();

        System.out.println("Revenue: " + shop.revenue());
        System.out.println("Customers: " + shop.customerCount());
        System.out.println("Sold: " + shop.soldByDrink());
    }
}
```

**Kết quả:**

```text
Menu:
  Milk tea: 35
  Latte: 45
  Matcha: 45
Sorry Hoa, no Cola
Serving Lan: Milk tea (2 waiting)
Serving Minh: Latte (1 waiting)
Serving Lan: Milk tea (0 waiting)
Nobody is waiting
Revenue: 115
Customers: 2
Sold: {Latte=1, Milk tea=2}
```

**Nhìn lại:** `Lan` mua hai lần nên có hai đơn trong `List`, nhưng chỉ được tính một khách trong `Set`. Mỗi yêu cầu được giải quyết gần như chỉ bằng việc **chọn đúng loại collection**. Nếu dùng mảng cho tất cả, bạn sẽ phải viết thêm rất nhiều vòng lặp.

**Tự thử thêm:** in ra món bán chạy nhất, và chặn không cho một khách gọi quá ba ly.

---

## 15. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Viết `List<int>` | Lỗi biên dịch `unexpected type`. Dùng `List<Integer>` |
| 2 | Bỏ trống kiểu: `List list = new ArrayList()` | Mất kiểm tra kiểu. Luôn ghi `<...>` |
| 3 | Xóa phần tử trong for-each | `ConcurrentModificationException` hoặc bỏ sót. Dùng `removeIf` |
| 4 | `add` vào `List.of` hoặc `Arrays.asList` | `UnsupportedOperationException`. Bọc bằng `new ArrayList<>(...)` |
| 5 | Dựa vào thứ tự của `HashSet`, `HashMap` | Thứ tự không được hứa. Dùng loại `Linked` hoặc `Tree` |
| 6 | `int x = map.get(key)` khi khóa có thể không có | `NullPointerException`. Dùng `getOrDefault` |
| 7 | So sánh hai `Integer` bằng `==` | Sai với số ngoài -128 tới 127. Dùng `equals` |
| 8 | `list.get(list.size())` | `IndexOutOfBoundsException`. Phần tử cuối là `size() - 1` |
| 9 | Gọi `contains` nhiều lần trên `ArrayList` lớn | Rất chậm. Dùng `HashSet` |
| 10 | Quên `equals` và `hashCode` khi bỏ đối tượng vào `HashSet` | Vẫn bị trùng. Ghi đè cả hai, hoặc dùng `record` |
| 11 | Khai báo kiểu cụ thể khắp nơi | Khó thay đổi. Khai báo bằng `List`, `Set`, `Map` |
| 12 | Trả về `null` thay cho danh sách rỗng | Nơi gọi dễ gặp `NullPointerException`. Trả về `List.of()` |
| 13 | Nhầm `length`, `length()` và `size()` | Mảng: `length`. Chuỗi: `length()`. Collection: `size()` |

---

## 16. Tóm tắt nhanh

> [!NOTE]
> - **Collections Framework** là bộ hộp đựng có sẵn, gồm interface, lớp cài đặt và thuật toán.
> - **`List`**: có thứ tự, cho trùng. **`Set`**: không trùng. **`Queue`**: lấy theo lượt. **`Map`**: khóa ra giá trị.
> - `Map` **không** kế thừa `Collection`, nhưng vẫn thuộc Collections Framework.
> - Đọc tên lớp: `Array` lấy theo vị trí nhanh, `Hash` tìm nhanh và không thứ tự, `Linked` nhớ thứ tự thêm, `Tree` luôn sắp xếp.
> - Luôn ghi kiểu trong `<>`. Kiểu nguyên thủy phải dùng kiểu bọc: `List<Integer>`.
> - `contains` và `remove` dựa vào **`equals`**. Nhóm `Hash` cần thêm **`hashCode`**.
> - Đừng xóa trong for-each, dùng **`removeIf`**.
> - Khai báo bằng **interface**, tạo bằng lớp: `List<String> a = new ArrayList<>();`.
> - `List.of` không sửa được gì, `Arrays.asList` sửa được phần tử nhưng không thêm bớt, `new ArrayList<>` thì tùy ý.
> - `ArrayList.contains` là `O(n)`, `HashSet.contains` là `O(1)` trung bình.
> - Phân vân thì chọn **`ArrayList`** hoặc **`HashMap`**.

---

## 17. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 17.1. Dễ: Chọn đồ đựng

Với mỗi nhu cầu, chọn `List`, `Set`, `Queue` hay `Map`, và nói lý do trong một câu:

1. Các bài hát trong danh sách phát, một bài có thể xuất hiện hai lần.
2. Những email đã đăng ký nhận tin, không ai bị gửi hai lần.
3. Tra số điện thoại theo tên.
4. Khách chờ thanh toán ở quầy, ai đến trước được phục vụ trước.
5. Điểm danh: hôm nay những ai có mặt?

<details>
<summary><b>Gợi ý</b></summary>

Hỏi ba câu theo thứ tự: có phải tra cái này ra cái kia không? Có cấm trùng không? Có lấy ra theo lượt không?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **`List`**: cần thứ tự và cho phép trùng.
2. **`Set`**: cấm trùng, thứ tự không quan trọng.
3. **`Map`**: tra từ khóa (tên) ra giá trị (số điện thoại).
4. **`Queue`**: vào trước ra trước.
5. **`Set`**: mỗi người chỉ tính một lần, và câu hỏi hay gặp là "bạn này có mặt không?".

</details>

### 17.2. Vừa: Đếm từ trong một câu

Cho câu `"to be or not to be"`. In ra: tổng số từ, số từ khác nhau, và mỗi từ xuất hiện mấy lần theo thứ tự bảng chữ cái.

**Kết quả cần in ra:**

```text
Words: 6
Different: 4
be = 2
not = 1
or = 1
to = 2
```

<details>
<summary><b>Gợi ý</b></summary>

`sentence.split(" ")` cắt câu thành mảng từ. Đếm bằng `Map<String, Integer>`: gặp một từ thì lấy số cũ (chưa có thì coi là 0) cộng thêm 1. Muốn khóa tự xếp theo bảng chữ cái thì dùng `TreeMap`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        String[] words = "to be or not to be".split(" ");

        Map<String, Integer> counts = new TreeMap<>();
        for (String word : words) {
            counts.put(word, counts.getOrDefault(word, 0) + 1);
        }

        System.out.println("Words: " + words.length);
        System.out.println("Different: " + counts.size());
        for (Map.Entry<String, Integer> e : counts.entrySet()) {
            System.out.println(e.getKey() + " = " + e.getValue());
        }
    }
}
```

Số từ khác nhau chính là số khóa, nên không cần thêm một `Set`. Chỉ một dòng `counts.put(...)` đã làm được việc mà với mảng phải viết hai vòng lặp lồng nhau.

</details>

### 17.3. Khó: Mua chung

An muốn mua `{milk, bread, egg}`, Bình muốn mua `{egg, rice, milk}`. In ra bốn danh sách, đều xếp theo bảng chữ cái: cần mua tất cả, cả hai cùng cần, chỉ An cần, chỉ một trong hai người cần. Hai tập ban đầu **không được thay đổi**.

**Kết quả cần in ra:**

```text
All: [bread, egg, milk, rice]
Both: [egg, milk]
Only An: [bread]
Only one: [bread, rice]
```

<details>
<summary><b>Gợi ý</b></summary>

`addAll` là gộp, `retainAll` là phần chung, `removeAll` là bỏ bớt. Cả ba đều **sửa** tập đứng trước dấu chấm, nên phải chép ra một tập mới trước. Câu cuối bằng "tất cả" trừ "cả hai cùng cần".

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Set;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        Set<String> an = Set.of("milk", "bread", "egg");
        Set<String> binh = Set.of("egg", "rice", "milk");

        Set<String> all = new TreeSet<>(an);
        all.addAll(binh);

        Set<String> both = new TreeSet<>(an);
        both.retainAll(binh);

        Set<String> onlyAn = new TreeSet<>(an);
        onlyAn.removeAll(binh);

        Set<String> onlyOne = new TreeSet<>(all);
        onlyOne.removeAll(both);

        System.out.println("All: " + all);
        System.out.println("Both: " + both);
        System.out.println("Only An: " + onlyAn);
        System.out.println("Only one: " + onlyOne);
    }
}
```

`an` và `binh` được tạo bằng `Set.of` nên không sửa được. Nếu lỡ viết `an.addAll(binh)` thì chương trình ném `UnsupportedOperationException` ngay, thay vì âm thầm làm hỏng dữ liệu gốc.

</details>

---

## 18. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Collections Framework là gì? Gồm những phần nào?</summary>

Là bộ interface và lớp có sẵn để lưu và xử lý nhóm đối tượng. Gồm ba phần: interface (`List`, `Set`, `Queue`, `Map`), các lớp cài đặt (`ArrayList`, `HashMap`...) và các thuật toán dùng chung (`Collections.sort`...).

</details>

<details>
<summary><b>Câu 2:</b> Collection hơn mảng ở điểm nào? Khi nào vẫn nên dùng mảng?</summary>

Collection tự thay đổi kích thước và có sẵn nhiều phép toán. Mảng hợp khi số lượng cố định, hoặc khi xử lý rất nhiều số nguyên thủy và cần tiết kiệm bộ nhớ.

</details>

<details>
<summary><b>Câu 3:</b> Phân biệt <code>List</code>, <code>Set</code>, <code>Queue</code>, <code>Map</code>, mỗi loại một câu.</summary>

`List` có thứ tự và cho trùng. `Set` không cho trùng. `Queue` lấy phần tử ra theo lượt. `Map` lưu từng cặp khóa và giá trị.

</details>

<details>
<summary><b>Câu 4:</b> <code>Map</code> có kế thừa <code>Collection</code> không? Vì sao?</summary>

Không. `Collection` làm việc với từng phần tử (`add(e)`), còn `Map` làm việc với từng cặp (`put(k, v)`). `Map` vẫn thuộc Collections Framework và cho xem nội dung qua `keySet()`, `values()`, `entrySet()`.

</details>

<details>
<summary><b>Câu 5:</b> <code>Collection</code> và <code>Collections</code> khác nhau thế nào?</summary>

`Collection` là interface chung của `List`, `Set`, `Queue`. `Collections` là lớp tiện ích chứa các phương thức `static` như `sort`, `max`, `reverse`.

</details>

<details>
<summary><b>Câu 6:</b> Chỉ nhìn tên, <code>LinkedHashSet</code> có đặc điểm gì?</summary>

Là `Set` nên không trùng, có `Hash` nên tìm nhanh, có `Linked` nên nhớ thứ tự thêm vào.

</details>

<details>
<summary><b>Câu 7:</b> Interface nào giúp một đối tượng dùng được trong for-each?</summary>

`Iterable`. `Collection` kế thừa nó. `Map` thì không, nên phải duyệt qua `entrySet()` hoặc `keySet()`.

</details>

### Generics

<details>
<summary><b>Câu 8:</b> <code>&lt;String&gt;</code> trong <code>List&lt;String&gt;</code> dùng để làm gì?</summary>

Quy định danh sách chỉ chứa `String`. Bỏ sai kiểu thì lỗi ngay khi biên dịch, và khi lấy ra không cần ép kiểu.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không viết được <code>List&lt;int&gt;</code>?</summary>

Vì collection chỉ chứa đối tượng, mà `int` là kiểu nguyên thủy. Dùng kiểu bọc `Integer`, Java tự đổi qua lại.

</details>

<details>
<summary><b>Câu 10:</b> Dấu <code>&lt;&gt;</code> trống trong <code>new ArrayList&lt;&gt;()</code> nghĩa là gì?</summary>

Để trình biên dịch tự suy ra kiểu từ vế trái. Bỏ hẳn cả dấu `<>` thì khác: khi đó là kiểu thô, mất kiểm tra kiểu.

</details>

<details>
<summary><b>Câu 11:</b> <code>int price = map.get("Cola")</code> có thể gây lỗi gì?</summary>

`NullPointerException` khi không có khóa `Cola`: `get` trả về `null` và Java không đổi `null` thành `int` được. Dùng `getOrDefault("Cola", 0)`.

</details>

### Thao tác và duyệt

<details>
<summary><b>Câu 12:</b> <code>add</code> của <code>Set</code> trả về <code>false</code> khi nào?</summary>

Khi phần tử đã có sẵn, nên tập hợp không thay đổi. Có thể dùng để phát hiện phần tử trùng.

</details>

<details>
<summary><b>Câu 13:</b> <code>list.remove("An")</code> xóa tất cả chữ <code>An</code> hay chỉ một?</summary>

Chỉ một, là phần tử đầu tiên bằng `An`. Muốn xóa hết dùng `list.removeIf(s -> s.equals("An"))`.

</details>

<details>
<summary><b>Câu 14:</b> <code>contains</code> dựa vào đâu để biết hai đối tượng bằng nhau?</summary>

Dựa vào `equals`. Với `HashSet` và `HashMap` thì dùng cả `hashCode` để tìm đúng ngăn trước. `TreeSet` thì dùng kết quả so sánh thứ tự.

</details>

<details>
<summary><b>Câu 15:</b> Tìm những người có mặt ở cả hai danh sách <code>a</code> và <code>b</code> bằng cách nào?</summary>

Chép `a` ra một `Set` mới rồi gọi `retainAll(b)`. Chép ra trước vì `retainAll` sửa thẳng collection đang gọi.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao <code>Set</code> không có <code>get(i)</code>?</summary>

Vì phần tử của `Set` không có vị trí. Muốn lấy theo vị trí thì chép sang `List`.

</details>

<details>
<summary><b>Câu 17:</b> Viết vòng lặp in mọi cặp trong <code>Map&lt;String, Integer&gt; m</code>.</summary>

`for (Map.Entry<String, Integer> e : m.entrySet()) { System.out.println(e.getKey() + " " + e.getValue()); }`, hoặc gọn hơn: `m.forEach((k, v) -> System.out.println(k + " " + v));`

</details>

<details>
<summary><b>Câu 18:</b> Xóa phần tử của <code>ArrayList</code> trong for-each thì chuyện gì xảy ra?</summary>

Thường ném `ConcurrentModificationException`. Riêng khi xóa phần tử áp chót thì không báo lỗi nhưng bỏ sót phần tử cuối. Cách đúng là `removeIf` hoặc dùng `Iterator`.

</details>

### Khai báo và tạo

<details>
<summary><b>Câu 19:</b> Vì sao nên viết <code>List&lt;String&gt; a = new ArrayList&lt;&gt;()</code> thay vì <code>ArrayList&lt;String&gt; a = ...</code>?</summary>

Để phần còn lại chỉ phụ thuộc vào hợp đồng `List`. Khi cần đổi sang lớp khác thì chỉ sửa chỗ `new`.

</details>

<details>
<summary><b>Câu 20:</b> <code>List.of</code>, <code>Arrays.asList</code>, <code>new ArrayList&lt;&gt;(...)</code> khác nhau thế nào?</summary>

`List.of` không sửa, không thêm bớt được, và không nhận `null`. `Arrays.asList` thay được phần tử nhưng không thêm bớt được. `new ArrayList<>(...)` làm được tất cả.

</details>

<details>
<summary><b>Câu 21:</b> <code>Collections.unmodifiableList(a)</code> và <code>List.copyOf(a)</code> khác nhau ở đâu?</summary>

Cái đầu là khung nhìn, `a` thay đổi thì nó thay đổi theo. Cái sau là bản sao độc lập tại thời điểm gọi. Cả hai đều không cho sửa.

</details>

<details>
<summary><b>Câu 22:</b> Bỏ phần tử trùng trong một <code>List</code> mà giữ nguyên thứ tự bằng một dòng?</summary>

`new ArrayList<>(new LinkedHashSet<>(list))`. `LinkedHashSet` vừa bỏ trùng vừa nhớ thứ tự gặp đầu tiên. Dùng `HashSet` thì cũng hết trùng nhưng thứ tự bị xáo trộn.

</details>

<details>
<summary><b>Câu 23:</b> <code>final List&lt;String&gt; a = new ArrayList&lt;&gt;()</code> có thêm phần tử được không?</summary>

Được. `final` chỉ cấm gán `a` sang danh sách khác. Muốn cấm sửa nội dung thì dùng `List.of` hoặc `List.copyOf`.

</details>

### Hiệu năng và lựa chọn

<details>
<summary><b>Câu 24:</b> <code>O(1)</code>, <code>O(log n)</code>, <code>O(n)</code> nghĩa là gì? Xếp từ nhanh tới chậm.</summary>

Là cách số bước tăng theo số phần tử. `O(1)` không đổi, `O(log n)` tăng rất chậm (1 triệu phần tử khoảng 20 bước), `O(n)` tăng tương ứng với số phần tử. Thứ tự nhanh tới chậm đúng như trên.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao <code>HashSet.contains</code> nhanh hơn <code>ArrayList.contains</code>?</summary>

`ArrayList` phải so từng phần tử, `O(n)`. `HashSet` tính `hashCode` để đi thẳng tới đúng ngăn, trung bình `O(1)`.

</details>

<details>
<summary><b>Câu 26:</b> Cần lưu mã sinh viên kèm thông tin và tìm theo mã. Chọn gì?</summary>

`HashMap<String, Student>`, vì tra theo khóa trung bình `O(1)`. Nếu cần in theo mã tăng dần thì dùng `TreeMap`.

</details>

<details>
<summary><b>Câu 27:</b> Làm chức năng "hoàn tác" thì chọn gì?</summary>

`ArrayDeque`, dùng như ngăn xếp với `push` và `pop`: việc làm sau được hủy trước. Không nên dùng lớp `Stack` cũ.

</details>

<details>
<summary><b>Câu 28:</b> In các từ khác nhau của một đoạn văn theo thứ tự chữ cái. Chọn gì?</summary>

`TreeSet<String>`: vừa bỏ trùng vừa luôn được sắp xếp. Nhớ đưa về cùng chữ thường trước, nếu không `Java` và `java` bị coi là hai từ.

</details>

### Mở rộng

<details>
<summary><b>Câu 29:</b> Vì sao không nên dùng <code>Vector</code>, <code>Stack</code>, <code>Hashtable</code> trong code mới?</summary>

Chúng có từ Java 1.0 và khóa ở mọi thao tác nên chậm khi chỉ có một luồng. Dùng `ArrayList`, `ArrayDeque`, `HashMap`; cần nhiều luồng thì dùng `ConcurrentHashMap`.

</details>

<details>
<summary><b>Câu 30:</b> Phương thức tìm kiếm không thấy kết quả nào thì nên trả về <code>null</code> hay danh sách rỗng?</summary>

Danh sách rỗng, ví dụ `List.of()`. Nơi gọi cứ việc duyệt mà không phải kiểm tra `null`, tránh được `NullPointerException`.

</details>

---

| [« Phần String: Bài toán phỏng vấn](../strings/07-interview-problems.md) | [Về đầu trang](#bài-1-tổng-quan-collections-framework-collections-overview) | [Bài 2: Danh sách (List) »](./02-list.md) |
| :--- | :---: | ---: |
