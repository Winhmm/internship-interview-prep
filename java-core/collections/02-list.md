# Bài 2: Danh sách (List)

> **Java Core · Collections · Bài 2/17**
>
> `List` là **interface**, tức là một bản hợp đồng: nó nói một danh sách phải làm được những gì, chưa nói làm bằng cách nào. `ArrayList` ([bài 3](./03-array-list.md)) và `LinkedList` ([bài 4](./04-linked-list.md)) là hai lớp ký vào hợp đồng đó. Học `List` trước thì phần lớn những gì bạn biết sẽ dùng được cho **mọi** loại danh sách, và khi học từng lớp cụ thể bạn chỉ còn phải tìm hiểu một chuyện: bên trong nó làm thế nào.

**Sau bài này bạn sẽ nắm được:**

- [x] Ba lời hứa của `List`: có thứ tự, có chỉ số, cho phép trùng
- [x] Thao tác theo vị trí, và phân biệt "ô" với "khe" để không bao giờ nhầm chỉ số
- [x] Hai danh sách bằng nhau khi nào
- [x] Vì sao có danh sách gọi `add` lại bị từ chối, và cách nhận ra trước
- [x] Đi tới, đi lui và sửa trong lúc duyệt bằng `ListIterator`
- [x] Chia trang bằng `subList`
- [x] Sáu bài toán danh sách kinh điển hay gặp khi học và phỏng vấn

**Bản đồ bài học:**

```mermaid
mindmap
  root((List))
    Hợp đồng
      Thứ tự
      Chỉ số
      Cho trùng
    Vị trí
      get và set
      add và remove
      Ô và khe
    Bằng nhau
      Cùng phần tử
      Cùng thứ tự
    Các loại
      ArrayList
      LinkedList
      Không sửa được
    Duyệt
      for each
      ListIterator
      reversed
    Bài toán
      Bỏ trùng
      Gộp
      Đảo ngược
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ ba từ: **thứ tự, chỉ số, trùng**. Mọi phương thức riêng của `List` đều xoay quanh chữ "chỉ số".
> 2. Khi dạy phần chỉ số, vẽ một hàng ô lên bảng rồi hỏi: "có bao nhiêu chỗ để chen thêm một ô?". Học sinh thường trả lời 4 cho hàng 4 ô, trong khi đáp án là 5. Từ đó giải thích `add` và `get` có giới hạn khác nhau.
> 3. [Mục 9](#9-sáu-bài-toán-kinh-điển) là phần luyện tay. Che lời giải, tự viết trên giấy trước.

> [!NOTE]
> **Kiến thức cần có trước:** [Tổng quan Collections](./01-overview.md) và [Interface](../oop/08-interface.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [List là gì?](#1-list-là-gì)
2. [Làm việc theo vị trí](#2-làm-việc-theo-vị-trí)
3. [So sánh hai danh sách](#3-so-sánh-hai-danh-sách)
4. [Một hợp đồng, nhiều cách cài đặt](#4-một-hợp-đồng-nhiều-cách-cài-đặt)
5. [Danh sách không sửa được](#5-danh-sách-không-sửa-được)
6. [Duyệt danh sách](#6-duyệt-danh-sách)
7. [Sắp xếp và tìm kiếm](#7-sắp-xếp-và-tìm-kiếm)
8. [Chia trang bằng subList](#8-chia-trang-bằng-sublist)
9. [Sáu bài toán kinh điển](#9-sáu-bài-toán-kinh-điển)
10. [Nên dùng List khi nào?](#10-nên-dùng-list-khi-nào)
11. [Những chi tiết hay bị hỏi](#11-những-chi-tiết-hay-bị-hỏi)
12. [Đoán kết quả](#12-đoán-kết-quả)
13. [Ví dụ tổng hợp: danh sách việc cần làm](#13-ví-dụ-tổng-hợp-danh-sách-việc-cần-làm)
14. [Lỗi thường gặp](#14-lỗi-thường-gặp)
15. [Tóm tắt nhanh](#15-tóm-tắt-nhanh)
16. [Bài tập thực hành](#16-bài-tập-thực-hành)
17. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tối chủ nhật, bạn viết ra giấy những việc phải làm ngày mai:

> 0. Uống thuốc
> 1. Nộp bài tập
> 2. Mua sữa
> 3. Uống thuốc

Tờ giấy này có ba điều đáng chú ý. Việc nào viết trước thì **đứng trước**. Bạn có thể nói "việc số 1 là gì?" và ai cũng chỉ đúng một dòng. Và "uống thuốc" xuất hiện **hai lần** mà không sao cả, vì đúng là phải uống hai lần.

Bạn viết ra sổ tay, ra điện thoại hay ra bảng trắng thì nó vẫn là danh sách việc, vẫn có ba điều trên. **Danh sách việc** là `List`. **Sổ tay, điện thoại, bảng trắng** là các lớp như `ArrayList`, `LinkedList`: khác nhau ở cách ghi, giống nhau ở những gì làm được.

![Tờ danh sách việc cần làm có thứ tự, có số thứ tự và cho phép việc trùng nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Interface** | Bản hợp đồng ghi *phải làm được gì* | Bản mô tả công việc |
| **Lớp cài đặt** | Lớp viết ra *cách làm* thật sự | Người đi làm |
| **Chỉ số (index)** | Vị trí, đếm từ 0 | Số thứ tự của dòng |
| **Khe (gap)** | Chỗ giữa hai phần tử, nơi chen thêm được | Khe giữa hai cuốn sách |
| **Không sửa được (unmodifiable)** | Mọi lệnh thêm, xóa, thay đều bị từ chối | Tờ giấy đã ép nhựa |
| **Thao tác tùy chọn** | Việc có tên trong hợp đồng nhưng được phép từ chối | Quán có ghi "giao hàng" nhưng hôm nay nghỉ giao |
| **Iterator** | Con trỏ đi qua từng phần tử | Ngón tay dò từng dòng |
| **Hai con trỏ** | Kỹ thuật dùng hai chỉ số cùng chạy | Hai ngón tay dò hai đầu tờ giấy |
| **Phân trang** | Mỗi lần chỉ lấy một phần của danh sách | Trang 1, trang 2 của Google |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 6.1, 7.1 | Dùng được mọi danh sách theo vị trí |
| **Lần hai** | 4, 5, 6.2, 6.3, 7.2, 8, 9, 10, 13 | Hiểu danh sách không sửa được, giải được bài toán thường gặp |
| **Khi ôn phỏng vấn** | 11, 12 | Trả lời câu hỏi mở rộng và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#16-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. List là gì?

### 1.1. Ba lời hứa

`List` là interface trong gói `java.util`, kế thừa `Collection`. Lớp nào cài đặt `List` cũng phải giữ ba lời hứa:

| Lời hứa | Nghĩa là | `Set` có hứa không? |
| :--- | :--- | :---: |
| **Có thứ tự** | Thêm trước đứng trước, thứ tự không tự thay đổi | Không |
| **Có chỉ số** | Mỗi phần tử có một vị trí: 0, 1, 2... | Không |
| **Cho phép trùng** | Cùng một giá trị xuất hiện nhiều lần được | Không |

> [!WARNING]
> **"Có thứ tự" khác "được sắp xếp".** `List` giữ đúng thứ tự *bạn thêm vào*, nó không tự xếp từ nhỏ tới lớn. Muốn xếp thì phải gọi `sort`.

![Thêm 7, 3, 9 vào List thì giữ nguyên 7, 3, 9, gọi sort mới thành 3, 7, 9](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/02-order-vs-sorted.png)

### 1.2. Không new được List

`List` chỉ là hợp đồng nên không tạo đối tượng trực tiếp được:

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> tasks = new List<>();
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:5: error: List is abstract; cannot be instantiated
        List<String> tasks = new List<>();
                             ^
```

Phải chọn một lớp cụ thể sau chữ `new`: `List<String> tasks = new ArrayList<>();`.

### 1.3. Ai cài đặt List?

![Hợp đồng List ở giữa, bên dưới là ArrayList, LinkedList, Vector và danh sách không sửa được từ List.of](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/02-contract.png)

| Loại | Bên trong | Dùng khi |
| :--- | :--- | :--- |
| `ArrayList` | Mảng tự lớn lên | **Mặc định** |
| `LinkedList` | Các nút nối nhau | Hiếm khi, xem [bài 4](./04-linked-list.md) |
| `List.of(...)`, `List.copyOf(...)` | Lớp nội bộ của JDK | Dữ liệu cố định, không cho sửa |
| `Arrays.asList(...)` | Bọc một mảng có sẵn | Đổi mảng thành danh sách nhanh |
| `CopyOnWriteArrayList` | Mảng, mỗi lần ghi chép lại | Nhiều luồng, đọc nhiều ghi ít |
| `Vector`, `Stack` | Mảng, có khóa | Không dùng cho code mới |

### 1.4. List thêm gì so với Collection?

`Collection` đã có `add`, `remove`, `contains`, `size`. `List` thêm những thứ **cần tới vị trí**:

| Nhóm | Phương thức |
| :--- | :--- |
| Theo vị trí | `get(i)`, `set(i, x)`, `add(i, x)`, `remove(i)` |
| Tìm vị trí | `indexOf(x)`, `lastIndexOf(x)` |
| Hai đầu (Java 21) | `getFirst()`, `getLast()`, `addFirst(x)`, `addLast(x)`, `removeFirst()`, `removeLast()`, `reversed()` |
| Cả danh sách | `sort(...)`, `replaceAll(...)` |
| Một đoạn | `subList(from, to)` |
| Duyệt hai chiều | `listIterator()` |
| Tạo nhanh | `List.of(...)`, `List.copyOf(...)` |

---

## 2. Làm việc theo vị trí

### 2.1. Các thao tác

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> tasks = new ArrayList<>();
        tasks.add("Homework");
        tasks.add("Buy milk");
        tasks.add(0, "Medicine");                 // chen lên đầu
        System.out.println(tasks);

        System.out.println(tasks.get(1));         // việc số 1
        tasks.set(2, "Buy bread");                // đổi việc số 2
        tasks.addLast("Medicine");                // Java 21, giống add
        System.out.println(tasks);

        System.out.println(tasks.indexOf("Medicine") + " " + tasks.lastIndexOf("Medicine"));

        String done = tasks.remove(0);            // làm xong việc đầu tiên
        System.out.println("done " + done + ", left " + tasks);
    }
}
```

**Kết quả:**

```text
[Medicine, Homework, Buy milk]
Homework
[Medicine, Homework, Buy bread, Medicine]
0 3
done Medicine, left [Homework, Buy bread, Medicine]
```

**Theo dõi từng bước:**

| Lệnh | Danh sách sau đó |
| :--- | :--- |
| `add("Homework")`, `add("Buy milk")` | `[Homework, Buy milk]` |
| `add(0, "Medicine")` | `[Medicine, Homework, Buy milk]`, hai việc cũ lùi lại một ô |
| `set(2, "Buy bread")` | `[Medicine, Homework, Buy bread]`, thay chứ không chen |
| `addLast("Medicine")` | `[Medicine, Homework, Buy bread, Medicine]`, trùng vẫn được |
| `remove(0)` | `[Homework, Buy bread, Medicine]`, mọi việc phía sau dồn lên |

`indexOf` trả về vị trí **đầu tiên** tìm thấy (0), `lastIndexOf` trả về vị trí **cuối cùng** (3). Không tìm thấy thì cả hai trả về `-1`.

### 2.2. Ô và khe

Vì sao danh sách có 4 phần tử thì `add(4, x)` được mà `get(4)` lại lỗi? Vì hai phương thức nói về **hai thứ khác nhau**:

- `get`, `set`, `remove` nói về **ô**, nơi đang có phần tử. 4 phần tử thì có 4 ô: từ 0 tới 3.
- `add` nói về **khe** để chen vào. 4 phần tử thì có 5 khe: trước phần tử đầu, giữa các phần tử, và sau phần tử cuối.

![Bốn ô đánh số 0 tới 3 và năm khe đánh số 0 tới 4](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/02-cells-and-gaps.png)

| Phương thức | Chỉ số hợp lệ | Với 4 phần tử |
| :--- | :--- | :--- |
| `get(i)`, `set(i, x)`, `remove(i)` | `0` tới `size() - 1` | 0, 1, 2, 3 |
| `add(i, x)` | `0` tới `size()` | 0, 1, 2, 3, 4 |
| `subList(from, to)` | `0` tới `size()`, và `from <= to` | Hai khe bao quanh đoạn cần lấy |

`subList(1, 3)` chính là "đoạn nằm giữa khe 1 và khe 3". Nghĩ theo khe thì không phải nhớ câu "không lấy phần tử cuối" nữa.

### 2.3. Vòng lặp hay dùng

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> temps = List.of(30, 32, 31, 35);

        for (int i = 1; i < temps.size(); i++) {                 // bắt đầu từ 1
            int change = temps.get(i) - temps.get(i - 1);        // so với phần tử liền trước
            System.out.println("Day " + i + ": " + (change > 0 ? "+" : "") + change);
        }
    }
}
```

**Kết quả:**

```text
Day 1: +2
Day 2: -1
Day 3: +4
```

Cần so phần tử với **phần tử bên cạnh** là lúc dùng vòng lặp có chỉ số. Vòng lặp bắt đầu từ 1 vì phần tử 0 không có ai đứng trước.

---

## 3. So sánh hai danh sách

### 3.1. Bằng nhau khi nào?

Hai `List` bằng nhau khi có **cùng số phần tử**, và **từng cặp ở cùng vị trí bằng nhau** theo `equals`:

```java
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> a = new ArrayList<>(List.of("A", "B"));
        List<String> b = new LinkedList<>(List.of("A", "B"));
        List<String> c = List.of("B", "A");

        System.out.println(a.equals(b));     // khác lớp, vẫn bằng
        System.out.println(a.equals(c));     // khác thứ tự, không bằng
        System.out.println(a == b);          // hai đối tượng khác nhau
    }
}
```

**Kết quả:**

```text
true
false
false
```

![A B bằng A B dù khác lớp, nhưng không bằng B A vì khác thứ tự](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/02-equality.png)

Hợp đồng của `List` quy định rõ cách so sánh này, nên **khác lớp vẫn bằng nhau được**.

### 3.2. So sánh không tính thứ tự

Nếu chỉ cần biết hai danh sách có cùng các phần tử hay không, hãy sắp xếp hai **bản sao** rồi so:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static boolean sameItems(List<String> x, List<String> y) {
        List<String> a = new ArrayList<>(x);
        List<String> b = new ArrayList<>(y);
        a.sort(null);                        // null: dùng thứ tự tự nhiên
        b.sort(null);
        return a.equals(b);
    }

    public static void main(String[] args) {
        System.out.println(sameItems(List.of("A", "B", "B"), List.of("B", "A", "B")));
        System.out.println(sameItems(List.of("A", "B", "B"), List.of("A", "A", "B")));
    }
}
```

**Kết quả:**

```text
true
false
```

Đừng đổi sang `Set` để so: `Set` bỏ phần tử trùng, nên hai danh sách ở dòng thứ hai sẽ bị coi là giống nhau.

---

## 4. Một hợp đồng, nhiều cách cài đặt

### 4.1. Cùng code, khác lớp

Phương thức nhận `List` thì dùng được cho mọi danh sách:

```java
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;

public class Main {
    static String describe(List<String> list) {
        if (list.isEmpty()) {
            return "empty";
        }
        return list.size() + " items, first " + list.getFirst() + ", last " + list.getLast();
    }

    public static void main(String[] args) {
        System.out.println(describe(new ArrayList<>(List.of("A", "B", "C"))));
        System.out.println(describe(new LinkedList<>(List.of("X", "Y"))));
        System.out.println(describe(List.of("Only")));
        System.out.println(describe(List.of()));
    }
}
```

**Kết quả:**

```text
3 items, first A, last C
2 items, first X, last Y
1 items, first Only, last Only
empty
```

`isEmpty()` được kiểm tra trước, vì `getFirst()` trên danh sách rỗng sẽ ném `NoSuchElementException`.

### 4.2. Có trong hợp đồng nhưng được phép từ chối

Đây là chỗ `List` khác với những hợp đồng bạn quen. Các phương thức **làm thay đổi** danh sách được gọi là **thao tác tùy chọn**: lớp cài đặt được phép từ chối bằng cách ném `UnsupportedOperationException`.

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class Main {
    static String attempt(Runnable action) {
        try {
            action.run();
            return "yes";
        } catch (UnsupportedOperationException e) {
            return "no ";
        }
    }

    static void check(String name, List<String> list) {
        String set = attempt(() -> list.set(0, "Z"));
        String add = attempt(() -> list.add("N"));
        String sort = attempt(() -> list.sort(null));
        System.out.println(name + " set: " + set + " add: " + add + " sort: " + sort);
    }

    public static void main(String[] args) {
        check("ArrayList    ", new ArrayList<>(List.of("B", "A")));
        check("Arrays.asList", Arrays.asList("B", "A"));
        check("List.of      ", List.of("B", "A"));
    }
}
```

**Kết quả:**

```text
ArrayList     set: yes add: yes sort: yes
Arrays.asList set: yes add: no  sort: yes
List.of       set: no  add: no  sort: no
```

![ArrayList cho phép tất cả, Arrays.asList chỉ cho thay và sắp xếp, List.of từ chối tất cả](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/02-optional-operations.png)

> [!IMPORTANT]
> Trình biên dịch **không** cảnh báo, vì kiểu vẫn là `List`. Khi nhận một danh sách từ nơi khác mà bạn cần sửa, hãy chép ra trước: `new ArrayList<>(list)`.

---

## 5. Danh sách không sửa được

### 5.1. Vì sao lại muốn không sửa được?

- **An toàn:** đưa danh sách cho nơi khác mà không lo bị sửa lén.
- **Dễ hiểu:** đọc code thấy `List.of` là biết nội dung không đổi.
- **Dùng chung giữa nhiều luồng** không cần khóa, nếu phần tử bên trong cũng bất biến.

### 5.2. Các cách tạo

| Cách | Đặc điểm |
| :--- | :--- |
| `List.of("A", "B")` | Tạo mới. Không nhận `null` |
| `List.copyOf(list)` | Bản sao độc lập. Không nhận `null` |
| `Collections.unmodifiableList(list)` | Khung nhìn: danh sách gốc đổi thì nó đổi theo |
| `stream.toList()` | Kết quả của Stream. Cho phép `null` |

Sự khác nhau giữa bản sao và khung nhìn có hình minh họa ở [bài 1, mục 8.2](./01-overview.md#82-khung-nhìn-và-bản-sao).

### 5.3. Hai điều dễ bất ngờ

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<StringBuilder> notes = List.of(new StringBuilder("draft"));
        notes.get(0).append(" v2");               // sửa đối tượng bên trong thì được
        System.out.println(notes);

        List<String> names = List.of("An", "Binh");
        try {
            System.out.println(names.contains(null));
        } catch (NullPointerException e) {
            System.out.println("NullPointerException");
        }
    }
}
```

**Kết quả:**

```text
[draft v2]
NullPointerException
```

1. **Khóa chỉ ở lớp ngoài.** Danh sách không cho thêm bớt, nhưng đối tượng bên trong vẫn sửa được. Muốn bất biến hoàn toàn thì phần tử cũng phải bất biến, như `String` hoặc `record` chứa toàn kiểu bất biến.
2. **`List.of` ghét `null` tới mức hỏi cũng không cho.** `contains(null)` ném `NullPointerException`, trong khi `ArrayList` trả về `false`.

---

## 6. Duyệt danh sách

### 6.1. Ba cách quen thuộc

```java
for (String t : tasks) { ... }                       // chỉ cần giá trị
for (int i = 0; i < tasks.size(); i++) { ... }       // cần vị trí
tasks.forEach(t -> ...);                             // việc ngắn
```

Đã học ở [bài 1, mục 6](./01-overview.md#6-duyệt-qua-từng-phần-tử). Phần dưới là hai cách **chỉ `List` mới có**.

### 6.2. ListIterator: đi tới, đi lui, sửa tại chỗ

`ListIterator` là một con trỏ đứng ở **khe** giữa các phần tử. Nó đi được hai chiều, và cho phép thay, thêm, xóa **an toàn trong lúc duyệt**:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.ListIterator;

public class Main {
    public static void main(String[] args) {
        List<String> tasks = new ArrayList<>(List.of("medicine", "homework", "milk"));

        ListIterator<String> it = tasks.listIterator();
        while (it.hasNext()) {
            String t = it.next();
            if (t.equals("homework")) {
                it.set("HOMEWORK");               // thay phần tử vừa đi qua
                it.add("check homework");         // chen ngay sau nó
            } else if (t.equals("medicine")) {
                it.remove();                      // xóa phần tử vừa đi qua
            }
        }
        System.out.println(tasks);

        while (it.hasPrevious()) {                // đang ở cuối, đi ngược về
            System.out.println(it.previousIndex() + ": " + it.previous());
        }
    }
}
```

**Kết quả:**

```text
[HOMEWORK, check homework, milk]
2: milk
1: check homework
0: HOMEWORK
```

![Con trỏ của ListIterator đứng ở khe, next đi qua phần tử bên phải, previous đi qua phần tử bên trái](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/02-list-iterator.png)

| Phương thức | Việc làm |
| :--- | :--- |
| `next()`, `previous()` | Bước qua một phần tử và trả về nó |
| `hasNext()`, `hasPrevious()` | Còn phần tử ở phía đó không |
| `set(x)` | Thay phần tử **vừa đi qua** |
| `remove()` | Xóa phần tử **vừa đi qua** |
| `add(x)` | Chen vào đúng chỗ con trỏ đang đứng |

Dùng `ListIterator` khi cần **vừa duyệt vừa chen hoặc thay**. Chỉ xóa thì `removeIf` gọn hơn, chỉ thay thì `replaceAll` gọn hơn.

### 6.3. Duyệt ngược

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> steps = new ArrayList<>(List.of("open", "edit", "save"));

        for (String s : steps.reversed()) {              // Java 21
            System.out.println("undo " + s);
        }

        List<String> back = steps.reversed();
        steps.add("close");
        System.out.println(back);                        // khung nhìn nên thấy phần tử mới
        System.out.println(steps);                       // danh sách gốc không bị đảo
    }
}
```

**Kết quả:**

```text
undo save
undo edit
undo open
[close, save, edit, open]
[open, edit, save, close]
```

`reversed()` trả về **khung nhìn ngược**, không chép gì và không đảo danh sách gốc. `Collections.reverse(list)` thì đảo thật danh sách gốc.

---

## 7. Sắp xếp và tìm kiếm

### 7.1. sort

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> tasks = new ArrayList<>(List.of("Milk", "Homework", "Gym"));

        tasks.sort(null);                                          // chữ cái
        System.out.println(tasks);

        tasks.sort(Comparator.comparingInt(String::length));       // ngắn trước
        System.out.println(tasks);

        tasks.sort(Comparator.reverseOrder());                     // ngược chữ cái
        System.out.println(tasks);
    }
}
```

**Kết quả:**

```text
[Gym, Homework, Milk]
[Gym, Milk, Homework]
[Milk, Homework, Gym]
```

`sort` thay đổi danh sách đang gọi. Cần giữ bản gốc thì chép ra trước.

### 7.2. binarySearch: tìm trong danh sách đã sắp xếp

`indexOf` hỏi từng phần tử. Nếu danh sách **đã sắp xếp**, `Collections.binarySearch` mỗi lần bỏ đi được một nửa:

```java
import java.util.Collections;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> sorted = List.of(10, 20, 30, 40, 50);
        System.out.println(Collections.binarySearch(sorted, 40));     // tìm thấy ở vị trí 3

        int r = Collections.binarySearch(sorted, 35);                 // không có
        System.out.println(r + ", insert at " + (-r - 1));

        List<Integer> messy = List.of(50, 10, 40, 20, 30);
        System.out.println(Collections.binarySearch(messy, 50));      // chưa sắp xếp: kết quả vô nghĩa
        System.out.println(messy.indexOf(50));
    }
}
```

**Kết quả:**

```text
3
-4, insert at 3
-6
0
```

- Không tìm thấy thì trả về **số âm**, cho biết nên chen vào đâu: vị trí là `-r - 1`.
- Danh sách chưa sắp xếp thì kết quả **sai mà không báo lỗi**: số 50 rõ ràng có ở vị trí 0.

---

## 8. Chia trang bằng subList

Danh sách 7 bài viết, mỗi trang 3 bài. Trang 1 lấy từ 0 tới 3, trang 2 từ 3 tới 6, trang 3 chỉ còn một bài:

```java
import java.util.List;

public class Main {
    static <T> List<T> page(List<T> all, int page, int size) {
        int from = (page - 1) * size;
        if (from >= all.size()) {
            return List.of();                             // quá trang cuối
        }
        int to = Math.min(from + size, all.size());       // trang cuối có thể thiếu
        return all.subList(from, to);
    }

    public static void main(String[] args) {
        List<String> posts = List.of("P1", "P2", "P3", "P4", "P5", "P6", "P7");
        for (int p = 1; p <= 4; p++) {
            System.out.println("Page " + p + ": " + page(posts, p, 3));
        }
    }
}
```

**Kết quả:**

```text
Page 1: [P1, P2, P3]
Page 2: [P4, P5, P6]
Page 3: [P7]
Page 4: []
```

![Bảy bài viết chia thành ba trang, trang cuối chỉ có một bài nhờ Math.min](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/02-pagination.png)

Hai chỗ người mới hay quên: `Math.min` cho **trang cuối**, và kiểm tra khi số trang **quá lớn**. Thiếu một trong hai là gặp `IndexOutOfBoundsException` hoặc `IllegalArgumentException`.

> [!NOTE]
> Trong ứng dụng thật, dữ liệu nằm trong database thì nên chia trang ngay ở câu SQL bằng `LIMIT` và `OFFSET` ([bài sắp xếp và gom nhóm](../../database/sql/04-sorting-and-grouping.md#27-limit-và-offset)), thay vì tải hết về rồi mới cắt.

---

## 9. Sáu bài toán kinh điển

Mỗi bài đều ngắn, và ý tưởng của chúng xuất hiện lại trong rất nhiều bài khó hơn. Hãy tự nghĩ trước khi xem lời giải.

### 9.1. Tìm lớn nhất

**Ý tưởng:** cầm phần tử đầu tiên, gặp phần tử lớn hơn thì đổi.

```java
import java.util.List;

public class Main {
    static int max(List<Integer> list) {
        if (list.isEmpty()) {
            throw new IllegalArgumentException("Empty list");
        }
        int best = list.get(0);              // không khởi tạo bằng 0
        for (int x : list) {
            if (x > best) {
                best = x;
            }
        }
        return best;
    }

    public static void main(String[] args) {
        System.out.println(max(List.of(3, 9, 4)));
        System.out.println(max(List.of(-5, -2, -8)));
    }
}
```

**Kết quả:**

```text
9
-2
```

Khởi tạo `best = 0` là lỗi kinh điển: với danh sách toàn số âm, kết quả sẽ là 0, một số không hề có trong danh sách.

### 9.2. Lọc sang danh sách mới

**Ý tưởng:** đừng xóa trong danh sách cũ, hãy **nhặt** những phần tử cần giữ sang danh sách mới.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static List<Integer> passed(List<Integer> scores) {
        List<Integer> result = new ArrayList<>();
        for (int s : scores) {
            if (s >= 5) {
                result.add(s);
            }
        }
        return result;
    }

    public static void main(String[] args) {
        List<Integer> scores = List.of(7, 3, 9, 4, 5);
        System.out.println(passed(scores));
        System.out.println(scores.stream().filter(s -> s >= 5).toList());   // cách viết bằng Stream
    }
}
```

**Kết quả:**

```text
[7, 9, 5]
[7, 9, 5]
```

**Đi từng số:** 7 giữ, 3 bỏ, 9 giữ, 4 bỏ, 5 giữ, nên còn `[7, 9, 5]`. Danh sách gốc vẫn nguyên 5 số. Cách này an toàn vì ta chỉ **đọc** danh sách cũ và **thêm** vào danh sách mới, không có chuyện vừa duyệt vừa xóa. Dòng cuối làm y hệt bằng Stream: `filter` nghĩa là "chỉ giữ những phần tử thỏa điều kiện", `toList()` là gom lại thành danh sách.

### 9.3. Bỏ trùng, giữ thứ tự

**Ý tưởng:** dùng một `Set` làm "sổ ghi những ai đã gặp". `add` trả về `false` nghĩa là đã gặp rồi.

```java
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    static List<String> distinct(List<String> list) {
        Set<String> seen = new HashSet<>();
        List<String> result = new ArrayList<>();
        for (String s : list) {
            if (seen.add(s)) {               // true: lần đầu gặp
                result.add(s);
            }
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(distinct(List.of("tea", "milk", "tea", "bread", "milk")));
    }
}
```

**Kết quả:**

```text
[tea, milk, bread]
```

![Đi qua từng món, hỏi sổ đã gặp: lần đầu thì nhặt, đã có thì bỏ qua](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/02-distinct.png)

Cũng có thể viết `result.contains(s)` mà không cần `Set`, nhưng khi đó mỗi lần kiểm tra phải đi qua cả danh sách, chậm hẳn khi dữ liệu lớn.

### 9.4. Đảo ngược tại chỗ

**Ý tưởng:** hai con trỏ ở hai đầu, đổi chỗ rồi cùng đi vào giữa.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static void reverse(List<Integer> list) {
        int left = 0;
        int right = list.size() - 1;
        while (left < right) {
            int temp = list.get(left);
            list.set(left, list.get(right));
            list.set(right, temp);
            left++;
            right--;
        }
    }

    public static void main(String[] args) {
        List<Integer> a = new ArrayList<>(List.of(1, 2, 3, 4, 5));
        reverse(a);
        System.out.println(a);
    }
}
```

**Kết quả:**

```text
[5, 4, 3, 2, 1]
```

![Hai con trỏ ở hai đầu đổi chỗ cho nhau rồi tiến vào giữa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/02-two-pointers.png)

Danh sách `n` phần tử chỉ cần `n / 2` lần đổi chỗ, và không cần danh sách thứ hai.

### 9.5. Gộp hai danh sách đã sắp xếp

**Ý tưởng:** hai hàng người đã xếp theo chiều cao. Luôn so hai người đứng đầu, ai thấp hơn thì bước ra trước.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static List<Integer> merge(List<Integer> a, List<Integer> b) {
        List<Integer> result = new ArrayList<>(a.size() + b.size());
        int i = 0;
        int j = 0;
        while (i < a.size() && j < b.size()) {
            if (a.get(i) <= b.get(j)) {
                result.add(a.get(i++));
            } else {
                result.add(b.get(j++));
            }
        }
        result.addAll(a.subList(i, a.size()));       // phần còn dư của a
        result.addAll(b.subList(j, b.size()));       // phần còn dư của b
        return result;
    }

    public static void main(String[] args) {
        System.out.println(merge(List.of(1, 4, 9), List.of(2, 3, 10, 12)));
    }
}
```

**Kết quả:**

```text
[1, 2, 3, 4, 9, 10, 12]
```

![Luôn so hai phần tử đứng đầu hai hàng, phần tử nhỏ hơn được lấy ra trước](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/02-merge.png)

Mỗi phần tử được lấy đúng một lần nên tốc độ là `O(n + m)`. Đây chính là trái tim của thuật toán sắp xếp trộn (merge sort).

### 9.6. Phần tử xuất hiện nhiều nhất

**Ý tưởng:** đếm bằng `Map`, rồi tìm số đếm lớn nhất.

```java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public class Main {
    static String mostFrequent(List<String> list) {
        Map<String, Integer> count = new LinkedHashMap<>();
        for (String s : list) {
            count.merge(s, 1, Integer::sum);         // chưa có thì 1, có rồi thì cộng 1
        }
        String best = null;
        int bestCount = 0;
        for (Map.Entry<String, Integer> e : count.entrySet()) {
            if (e.getValue() > bestCount) {
                best = e.getKey();
                bestCount = e.getValue();
            }
        }
        return best + " x" + bestCount;
    }

    public static void main(String[] args) {
        System.out.println(mostFrequent(List.of("tea", "milk", "tea", "bread", "tea", "milk")));
    }
}
```

**Kết quả:**

```text
tea x3
```

| Bài toán | Kỹ thuật | Tốc độ |
| :--- | :--- | :---: |
| Lớn nhất | Giữ ứng viên tốt nhất | `O(n)` |
| Lọc | Nhặt sang danh sách mới | `O(n)` |
| Bỏ trùng | Sổ ghi bằng `HashSet` | `O(n)` |
| Đảo ngược | Hai con trỏ ngược chiều | `O(n)` |
| Gộp | Hai con trỏ cùng chiều | `O(n + m)` |
| Nhiều nhất | Đếm bằng `Map` | `O(n)` |

---

## 10. Nên dùng List khi nào?

| Câu hỏi | Nếu có |
| :--- | :--- |
| Thứ tự có quan trọng không? | `List` |
| Cần "phần tử thứ mấy" không? | `List` |
| Một giá trị xuất hiện nhiều lần có ý nghĩa không? | `List` |
| Chủ yếu hỏi "có chứa X không" trên dữ liệu lớn? | Cân nhắc `Set` |
| Tra cứu theo mã, theo tên? | `Map` |
| Chỉ thêm và lấy ở đầu hoặc cuối? | `Deque` |

Đã chọn `List` rồi thì chọn lớp nào?

```mermaid
flowchart TD
    A["Cần một List"] --> B{"Nội dung có thay đổi không?"}
    B -- "Không" --> C["List.of hoặc List.copyOf"]
    B -- "Có" --> D{"Nhiều luồng cùng dùng,<br/>đọc nhiều, ghi rất ít?"}
    D -- "Có" --> E["CopyOnWriteArrayList"]
    D -- "Không" --> F["ArrayList"]
```

`LinkedList` không có trong sơ đồ là có chủ ý. [Bài 4](./04-linked-list.md) sẽ cho thấy vì sao bằng số đo.

---

## 11. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 11.1. get(i) không phải lúc nào cũng nhanh

Hợp đồng `List` hứa `get(i)` **chạy đúng**, không hứa **chạy nhanh**. Với `ArrayList`, `get(i)` là `O(1)`. Với `LinkedList`, phải đi qua từng nút nên là `O(n)`, và vòng lặp `for (int i...)` gọi `get(i)` sẽ thành `O(n²)`.

Vì vậy, phương thức nhận tham số kiểu `List` nên ưu tiên **for-each**: nhanh với mọi loại danh sách.

### 11.2. RandomAccess

`RandomAccess` là một [marker interface](../oop/08-interface.md#10-marker-interface) để đánh dấu "`get(i)` của tôi nhanh":

```java
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;
import java.util.RandomAccess;

public class Main {
    public static void main(String[] args) {
        System.out.println(new ArrayList<>() instanceof RandomAccess);
        System.out.println(new LinkedList<>() instanceof RandomAccess);
        System.out.println(List.of(1, 2, 3) instanceof RandomAccess);
    }
}
```

**Kết quả:**

```text
true
false
true
```

`Collections.binarySearch` dựa vào dấu này để chọn cách làm phù hợp.

### 11.3. Danh sách làm khóa của Map

`List` có `hashCode` tính từ **nội dung**. Dùng danh sách làm khóa của `HashMap` rồi sửa danh sách đó thì `hashCode` đổi, và bạn không tìm lại được khóa cũ. Nếu cần, hãy dùng bản không sửa được: `List.copyOf(list)`.

### 11.4. Danh sách chứa kiểu con

`List<Integer>` **không** gán được cho `List<Number>`, dù `Integer` là con của `Number`. Chỉ cần đọc thì khai báo `List<? extends Number>`. Lý do đã giải thích ở [bài đa hình, mục 8](../oop/06-polymorphism.md#8-đa-hình-với-mảng-và-generics).

---

## 12. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 12.1. add hay set?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(List.of("A", "B", "C"));
        list.add(1, "X");
        list.set(1, "Y");
        list.remove(2);
        System.out.println(list);
    }
}
```

**Kết quả:**

```text
[A, Y, C]
```

`add(1, "X")` ra `[A, X, B, C]`. `set(1, "Y")` thay `X`, thành `[A, Y, B, C]`. `remove(2)` xóa `B`.

### 12.2. Chép tham chiếu hay chép danh sách?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static void change(List<String> list) {
        list.add("inside");
        list = new ArrayList<>();
        list.add("lost");
    }

    public static void main(String[] args) {
        List<String> a = new ArrayList<>(List.of("start"));
        List<String> b = a;
        b.add("via b");
        change(a);
        System.out.println(a);
    }
}
```

**Kết quả:**

```text
[start, via b, inside]
```

`b = a` không tạo danh sách mới, hai biến cùng trỏ một danh sách. Trong `change`, lệnh `add` đầu tiên sửa danh sách gốc, còn sau khi gán `list = new ...` thì tham số trỏ sang danh sách khác, không liên quan gì tới bên ngoài.

### 12.3. Arrays.asList và mảng gốc

```java
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        String[] array = {"A", "B"};
        List<String> list = Arrays.asList(array);
        list.set(0, "Z");
        array[1] = "Y";
        System.out.println(Arrays.toString(array) + " " + list);
    }
}
```

**Kết quả:**

```text
[Z, Y] [Z, Y]
```

`Arrays.asList` chỉ **bọc** mảng, không chép. Sửa bên này thì bên kia thấy.

### 12.4. List.of với một danh sách

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = List.of(1, 2, 3);
        System.out.println(List.of(nums).size());
        System.out.println(List.copyOf(nums).size());
    }
}
```

**Kết quả:**

```text
1
3
```

`List.of(nums)` tạo danh sách có **một** phần tử, phần tử đó là cả danh sách `nums`. Muốn chép nội dung thì dùng `List.copyOf`.

---

## 13. Ví dụ tổng hợp: danh sách việc cần làm

**Yêu cầu:**

- Việc thường thêm vào cuối. Việc **gấp** chen vào sau các việc gấp đang có, trước mọi việc thường.
- Đánh dấu xong theo số thứ tự người dùng nhìn thấy, bắt đầu từ **1**.
- Đẩy một việc lên trên một bậc.
- Tìm theo từ khóa, không phân biệt hoa thường.
- Trả danh sách ra ngoài mà không ai sửa lén được.

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

record Task(String title, boolean urgent) { }

class TodoList {
    private final List<Task> tasks = new ArrayList<>();
    private final List<Task> finished = new ArrayList<>();

    void add(String title) {
        tasks.add(new Task(title, false));
    }

    void addUrgent(String title) {
        int i = 0;
        while (i < tasks.size() && tasks.get(i).urgent()) {   // đi qua hết các việc gấp
            i++;
        }
        tasks.add(i, new Task(title, true));                  // i là khe ngay sau việc gấp cuối cùng
    }

    boolean complete(int number) {
        int index = number - 1;                               // người dùng đếm từ 1
        if (index < 0 || index >= tasks.size()) {
            return false;
        }
        finished.add(tasks.remove(index));
        return true;
    }

    void moveUp(int number) {
        int index = number - 1;
        if (index >= 1 && index < tasks.size()) {
            Collections.swap(tasks, index, index - 1);
        }
    }

    List<Task> search(String keyword) {
        List<Task> found = new ArrayList<>();
        for (Task t : tasks) {
            if (t.title().toLowerCase().contains(keyword.toLowerCase())) {
                found.add(t);
            }
        }
        return found;
    }

    List<Task> all() {
        return List.copyOf(tasks);                            // bản sao không sửa được
    }

    void print() {
        for (int i = 0; i < tasks.size(); i++) {
            Task t = tasks.get(i);
            System.out.println((i + 1) + ". " + (t.urgent() ? "(!) " : "") + t.title());
        }
        System.out.println("finished: " + finished.size());
    }
}

public class Main {
    public static void main(String[] args) {
        TodoList todo = new TodoList();
        todo.add("Buy milk");
        todo.add("Read chapter 3");
        todo.addUrgent("Submit homework");
        todo.addUrgent("Pay rent");
        todo.print();

        System.out.println("--- complete 1, move up 3, complete 9");
        todo.complete(1);
        todo.moveUp(3);
        System.out.println(todo.complete(9));
        todo.print();

        System.out.println("--- search");
        System.out.println(todo.search("READ"));

        try {
            todo.all().clear();
        } catch (UnsupportedOperationException e) {
            System.out.println("Cannot modify from outside");
        }
    }
}
```

**Kết quả:**

```text
1. (!) Submit homework
2. (!) Pay rent
3. Buy milk
4. Read chapter 3
finished: 0
--- complete 1, move up 3, complete 9
false
1. (!) Pay rent
2. Read chapter 3
3. Buy milk
finished: 1
--- search
[Task[title=Read chapter 3, urgent=false]]
Cannot modify from outside
```

**Nhìn lại:**

- Cả lớp chỉ dùng các thao tác theo vị trí: `add(i, x)`, `remove(i)`, `get(i)`, `swap`. Đó là lý do `List` hợp với bài này.
- Người dùng đếm từ 1, máy đếm từ 0. Việc đổi `number - 1` chỉ nằm ở **đầu mỗi phương thức**, để phần còn lại không phải nghĩ tới.
- `all()` trả về `List.copyOf`, đúng tinh thần [đóng gói](../oop/02-encapsulation.md#6-đóng-gói-thuộc-tính-kiểu-tham-chiếu).

**Tự thử thêm:** thêm chức năng hoàn tác việc vừa đánh dấu xong, và không cho đẩy việc thường lên trên việc gấp.

---

## 14. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Viết `new List<>()` | Lỗi biên dịch. Dùng `new ArrayList<>()` |
| 2 | Nghĩ `List` tự sắp xếp | Chỉ giữ thứ tự thêm vào. Gọi `sort` |
| 3 | `get(list.size())` | Vượt quá ô cuối. Dùng `size() - 1` hoặc `getLast()` |
| 4 | `getFirst()` trên danh sách rỗng | `NoSuchElementException`. Kiểm tra `isEmpty()` trước |
| 5 | Nhận `List` rồi gọi `add` ngay | Có thể là danh sách không sửa được. Chép ra trước |
| 6 | So sánh bằng `==` | So địa chỉ. Dùng `equals` |
| 7 | Dùng `Set` để so hai danh sách không tính thứ tự | Mất phần tử trùng. Sắp xếp hai bản sao rồi so |
| 8 | `binarySearch` trên danh sách chưa sắp xếp | Kết quả sai mà không báo lỗi |
| 9 | Quên `Math.min` khi chia trang | Lỗi ở trang cuối |
| 10 | Khởi tạo giá trị lớn nhất bằng 0 | Sai với số âm. Lấy phần tử đầu tiên |
| 11 | `b = a` rồi tưởng có hai danh sách | Vẫn là một. Dùng `new ArrayList<>(a)` |
| 12 | `List.of(danhSach)` để chép | Ra danh sách một phần tử. Dùng `List.copyOf` |

---

## 15. Tóm tắt nhanh

> [!NOTE]
> - `List` là **interface** với ba lời hứa: **có thứ tự, có chỉ số, cho phép trùng**.
> - Có thứ tự nghĩa là giữ thứ tự thêm vào, không phải tự sắp xếp.
> - `get`, `set`, `remove` nói về **ô**: 0 tới `size() - 1`. `add` nói về **khe**: 0 tới `size()`.
> - Hai danh sách bằng nhau khi cùng phần tử và **cùng thứ tự**, không cần cùng lớp.
> - Các phương thức sửa đổi là **thao tác tùy chọn**: `List.of` từ chối tất cả, `Arrays.asList` từ chối thêm bớt.
> - Nhận danh sách từ nơi khác mà cần sửa thì chép: `new ArrayList<>(list)`.
> - `ListIterator` đi hai chiều và cho thay, thêm, xóa khi đang duyệt. `reversed()` là khung nhìn ngược.
> - `binarySearch` chỉ đúng khi danh sách đã sắp xếp.
> - Chia trang: `from = (page - 1) * size`, `to = min(from + size, n)`.
> - Mặc định chọn **`ArrayList`**, dữ liệu cố định chọn **`List.of`**.

---

## 16. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 16.1. Dễ: Đoán kết quả: remove số nào?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(List.of(10, 1, 20, 2));
        list.remove(1);
        System.out.println(list);
        list.remove(Integer.valueOf(20));
        System.out.println(list);
        list.add(1, 99);
        System.out.println(list + " " + list.indexOf(2));
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`remove` có hai bản: nhận `int` là **vị trí**, nhận đối tượng là **giá trị**. Số `1` viết trần là `int`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
[10, 20, 2]
[10, 2]
[10, 99, 2] 2
```

Dòng đầu bỏ phần tử ở **vị trí** 1. Tình cờ phần tử đó cũng mang giá trị 1, nên rất dễ tưởng là xóa theo giá trị. Hãy đổi `10, 1` thành `1, 10` rồi chạy lại để thấy rõ.

</details>

### 16.2. Vừa: Xoay danh sách

Viết `rotateLeft(List<T> list, int k)` trả về danh sách **mới**, trong đó `k` phần tử đầu được chuyển ra cuối. `[A, B, C, D, E]` với `k = 2` thành `[C, D, E, A, B]`. Phải chạy đúng cả khi `k` lớn hơn số phần tử.

**Kết quả cần in ra** với `k` bằng 2 và 7:

```text
[C, D, E, A, B]
[C, D, E, A, B]
```

<details>
<summary><b>Gợi ý</b></summary>

Xoay 5 phần tử 5 lần là về chỗ cũ, nên chỉ cần quan tâm `k % size`. Sau đó ghép hai khúc `subList`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static <T> List<T> rotateLeft(List<T> list, int k) {
        if (list.isEmpty()) {
            return new ArrayList<>();
        }
        int cut = k % list.size();
        List<T> result = new ArrayList<>(list.subList(cut, list.size()));
        result.addAll(list.subList(0, cut));
        return result;
    }

    public static void main(String[] args) {
        List<String> list = List.of("A", "B", "C", "D", "E");
        System.out.println(rotateLeft(list, 2));
        System.out.println(rotateLeft(list, 7));
    }
}
```

Không kiểm tra danh sách rỗng thì `k % 0` ném `ArithmeticException`. Danh sách rỗng, danh sách một phần tử và `k = 0` là ba trường hợp nên thử đầu tiên.

</details>

### 16.3. Khó: Dồn số 0 về cuối

Cho danh sách số, hãy dồn mọi số 0 về cuối, giữ nguyên thứ tự các số khác. Làm **ngay trên danh sách**, không tạo danh sách mới, và chỉ duyệt một lượt (đây là câu hỏi phỏng vấn quen thuộc).

**Kết quả cần in ra** cho `[0, 1, 0, 3, 12]`:

```text
[1, 3, 12, 0, 0]
```

<details>
<summary><b>Gợi ý</b></summary>

Dùng hai chỉ số. `read` đi qua từng phần tử, `write` đánh dấu chỗ trống tiếp theo cho số khác 0. Gặp số khác 0 thì đổi chỗ phần tử ở `read` với phần tử ở `write`, rồi tăng `write`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Main {
    static void moveZeros(List<Integer> list) {
        int write = 0;
        for (int read = 0; read < list.size(); read++) {
            if (list.get(read) != 0) {
                Collections.swap(list, write, read);
                write++;
            }
        }
    }

    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(List.of(0, 1, 0, 3, 12));
        moveZeros(list);
        System.out.println(list);
    }
}
```

Cách nghĩ dễ hơn là xóa số 0 rồi thêm vào cuối. Nhưng mỗi lần xóa giữa `ArrayList` phải dời các ô phía sau, tổng cộng là `O(n²)`. Cách hai chỉ số chỉ là `O(n)`.

</details>

---

## 17. Câu hỏi ôn tập

### Hợp đồng List

<details>
<summary><b>Câu 1:</b> <code>List</code> là lớp hay interface? Có <code>new</code> được không?</summary>

Là interface, không `new` được. Phải tạo bằng lớp cài đặt như `ArrayList`, hoặc bằng `List.of(...)`.

</details>

<details>
<summary><b>Câu 2:</b> Ba đặc điểm của <code>List</code> là gì?</summary>

Có thứ tự (giữ thứ tự thêm vào), có chỉ số, và cho phép phần tử trùng.

</details>

<details>
<summary><b>Câu 3:</b> "Có thứ tự" và "được sắp xếp" khác nhau thế nào?</summary>

Có thứ tự nghĩa là phần tử giữ nguyên vị trí theo lúc thêm. Được sắp xếp nghĩa là xếp theo giá trị, ví dụ tăng dần. `List` chỉ hứa điều thứ nhất.

</details>

<details>
<summary><b>Câu 4:</b> <code>List</code> có gì mà <code>Collection</code> không có?</summary>

Các thao tác theo vị trí: `get(i)`, `set(i, x)`, `add(i, x)`, `remove(i)`, `indexOf`, `subList`, `listIterator`, và `sort`.

</details>

<details>
<summary><b>Câu 5:</b> Kể tên các lớp cài đặt <code>List</code> bạn biết.</summary>

`ArrayList`, `LinkedList`, `CopyOnWriteArrayList`, hai lớp cũ `Vector` và `Stack`, cùng các lớp nội bộ đứng sau `List.of` và `Arrays.asList`.

</details>

### Vị trí

<details>
<summary><b>Câu 6:</b> Danh sách có 4 phần tử. Chỉ số hợp lệ của <code>get</code> và của <code>add</code> là gì?</summary>

`get` từ 0 tới 3. `add` từ 0 tới 4, vì có 5 khe để chen vào, kể cả khe sau phần tử cuối.

</details>

<details>
<summary><b>Câu 7:</b> <code>subList(2, 5)</code> lấy những phần tử nào?</summary>

Các phần tử ở vị trí 2, 3, 4. Tổng cộng 5 - 2 = 3 phần tử. Quy tắc quen thuộc: lấy đầu, bỏ cuối. Đây là khung nhìn, sửa qua nó là sửa luôn danh sách gốc.

</details>

<details>
<summary><b>Câu 8:</b> <code>list.getFirst()</code> trên danh sách rỗng thì sao?</summary>

Ném `NoSuchElementException`. Nên kiểm tra `isEmpty()` trước.

</details>

<details>
<summary><b>Câu 9:</b> Khi nào dùng vòng lặp có chỉ số thay cho for-each?</summary>

Khi cần biết vị trí, cần so với phần tử bên cạnh, hoặc cần thay phần tử bằng `set(i, x)`.

</details>

### So sánh

<details>
<summary><b>Câu 10:</b> Hai <code>List</code> bằng nhau khi nào? Có cần cùng lớp không?</summary>

Khi cùng số phần tử và từng cặp ở cùng vị trí bằng nhau theo `equals`. Không cần cùng lớp: `ArrayList` và `LinkedList` có thể bằng nhau.

</details>

<details>
<summary><b>Câu 11:</b> Kiểm tra hai danh sách có cùng các phần tử, không tính thứ tự, bằng cách nào?</summary>

Chép mỗi danh sách ra một bản, sắp xếp cả hai rồi so bằng `equals`. Không đổi sang `Set` vì sẽ mất phần tử trùng.

</details>

<details>
<summary><b>Câu 12:</b> <code>List</code> có bằng <code>Set</code> khi cùng phần tử không?</summary>

Không bao giờ. Hợp đồng của `List` quy định chỉ bằng một `List` khác.

</details>

### Không sửa được

<details>
<summary><b>Câu 13:</b> <code>UnsupportedOperationException</code> xuất hiện khi nào?</summary>

Khi gọi thao tác sửa đổi mà danh sách không hỗ trợ, ví dụ `add` trên `List.of(...)` hoặc trên `Arrays.asList(...)`.

</details>

<details>
<summary><b>Câu 14:</b> Phương thức nhận tham số <code>List&lt;String&gt;</code> và cần thêm phần tử. Nên làm gì cho an toàn?</summary>

Chép ra danh sách của mình trước: `new ArrayList<>(list)`. Danh sách nhận vào có thể không sửa được, và sửa thẳng cũng ảnh hưởng nơi gọi.

</details>

<details>
<summary><b>Câu 15:</b> <code>List.of(...)</code> có làm cho các đối tượng bên trong bất biến không?</summary>

Không. Chỉ danh sách không thêm bớt được, còn đối tượng bên trong vẫn sửa được nếu lớp của nó cho phép.

</details>

<details>
<summary><b>Câu 16:</b> <code>List.of("A").contains(null)</code> trả về gì?</summary>

Không trả về gì, nó ném `NullPointerException`. Với `ArrayList` thì trả về `false`.

</details>

<details>
<summary><b>Câu 17:</b> <code>List.copyOf(a)</code> và <code>List.of(a)</code> khác nhau thế nào?</summary>

`copyOf` chép các phần tử của `a`. `List.of(a)` tạo danh sách có một phần tử là chính danh sách `a`.

</details>

### Duyệt và sắp xếp

<details>
<summary><b>Câu 18:</b> <code>ListIterator</code> hơn <code>Iterator</code> ở điểm nào?</summary>

Đi được hai chiều, biết vị trí, và cho phép `set`, `add` trong lúc duyệt. `Iterator` chỉ đi tới và chỉ có `remove`.

</details>

<details>
<summary><b>Câu 19:</b> <code>list.reversed()</code> và <code>Collections.reverse(list)</code> khác nhau thế nào?</summary>

`reversed()` (Java 21) trả về khung nhìn ngược, danh sách gốc giữ nguyên. `Collections.reverse` đảo thật danh sách gốc.

</details>

<details>
<summary><b>Câu 20:</b> <code>list.sort(null)</code> nghĩa là gì?</summary>

Sắp xếp theo thứ tự tự nhiên của phần tử, tức là theo `compareTo`. Phần tử phải cài đặt `Comparable`.

</details>

<details>
<summary><b>Câu 21:</b> Điều kiện để dùng <code>Collections.binarySearch</code>? Không thấy thì trả về gì?</summary>

Danh sách phải được sắp xếp theo đúng thứ tự dùng để tìm. Không thấy thì trả về số âm `r`, vị trí nên chen vào là `-r - 1`.

</details>

### Bài toán

<details>
<summary><b>Câu 22:</b> Viết công thức chỉ số để lấy trang <code>p</code> (đếm từ 1), mỗi trang <code>s</code> phần tử.</summary>

`from = (p - 1) * s`, `to = Math.min(from + s, list.size())`. Nếu `from >= size` thì trả về danh sách rỗng.

</details>

<details>
<summary><b>Câu 23:</b> Bỏ phần tử trùng mà giữ thứ tự, vì sao nên dùng thêm <code>HashSet</code>?</summary>

Để kiểm tra đã gặp hay chưa trong `O(1)`. Nếu dùng `result.contains` thì mỗi lần là `O(n)`, tổng cộng `O(n²)`.

</details>

<details>
<summary><b>Câu 24:</b> Đảo ngược danh sách mà không tạo danh sách mới thì làm thế nào?</summary>

Dùng hai con trỏ ở hai đầu, đổi chỗ hai phần tử rồi cùng tiến vào giữa, dừng khi gặp nhau.

</details>

<details>
<summary><b>Câu 25:</b> Gộp hai danh sách đã sắp xếp có độ dài <code>n</code> và <code>m</code> mất bao lâu? Ý tưởng?</summary>

`O(n + m)`. Luôn so hai phần tử đầu còn lại, lấy phần tử nhỏ hơn. Hết một bên thì chép nốt bên kia.

</details>

<details>
<summary><b>Câu 26:</b> Tìm số lớn nhất, vì sao không nên khởi tạo bằng 0?</summary>

Vì nếu mọi số đều âm thì kết quả là 0, không có trong danh sách. Nên khởi tạo bằng phần tử đầu tiên.

</details>

### Mở rộng

<details>
<summary><b>Câu 27:</b> Vì sao phương thức nhận <code>List</code> nên duyệt bằng for-each?</summary>

Vì `get(i)` của `LinkedList` là `O(n)`, vòng lặp có chỉ số sẽ thành `O(n²)`. For-each nhanh với mọi loại danh sách.

</details>

<details>
<summary><b>Câu 28:</b> <code>RandomAccess</code> dùng để làm gì?</summary>

Là marker interface đánh dấu danh sách có `get(i)` nhanh. `ArrayList` có, `LinkedList` không có.

</details>

<details>
<summary><b>Câu 29:</b> Dùng <code>List</code> làm khóa của <code>HashMap</code> có rủi ro gì?</summary>

`hashCode` tính từ nội dung. Sửa danh sách sau khi đã làm khóa thì không tìm lại được. Nên dùng `List.copyOf`.

</details>

<details>
<summary><b>Câu 30:</b> Khi nào chọn <code>List</code>, khi nào chọn <code>Set</code>?</summary>

Chọn `List` khi thứ tự, vị trí hoặc số lần xuất hiện có ý nghĩa. Chọn `Set` khi chỉ cần biết có hay không và không cho trùng.

</details>

---

| [« Bài 1: Tổng quan Collections Framework](./01-overview.md) | [Về đầu trang](#bài-2-danh-sách-list) | [Bài 3: Danh sách mảng (ArrayList) »](./03-array-list.md) |
| :--- | :---: | ---: |
