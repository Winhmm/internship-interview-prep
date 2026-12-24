# Bài 3: Danh sách mảng (ArrayList)

> **Java Core · Collections · Bài 3/17**
>
> `ArrayList` là collection được dùng nhiều nhất trong Java. [Bài 2](./02-list.md) đã học `List` hứa làm được những gì. Bài này mở nắp ra xem: bên trong nó **chỉ là một mảng bình thường**, và gần như mọi điểm mạnh, điểm yếu của nó đều suy ra được từ đó. Học xong, bạn sẽ dùng thành thạo mọi thao tác và tự viết được một `ArrayList` thu nhỏ.

**Sau bài này bạn sẽ nắm được:**

- [x] Thêm, lấy, sửa, xóa, tìm, cắt và sắp xếp danh sách
- [x] Phân biệt **số phần tử** (size) với **sức chứa** (capacity)
- [x] Giải thích vì sao lấy theo vị trí thì nhanh, còn chèn vào giữa thì chậm
- [x] Biết `ArrayList` lớn lên bằng cách nào, và vì sao tăng gấp rưỡi chứ không tăng từng ô
- [x] Xóa trong vòng lặp mà không bỏ sót phần tử
- [x] Tránh bẫy hai chỗ cùng trỏ tới một đối tượng
- [x] Tự viết một `ArrayList` đơn giản để hiểu tận gốc

**Bản đồ bài học:**

```mermaid
mindmap
  root((ArrayList))
    Thao tác
      Thêm
      Lấy và sửa
      Xóa
      Tìm
      Cắt đoạn
    Bên trong
      Mảng
      size
      capacity
    Tự lớn lên
      Gấp rưỡi
      Chép sang mảng mới
      Đặt trước sức chứa
    Tốc độ
      Lấy theo vị trí nhanh
      Chèn giữa chậm
    Cẩn thận
      Xóa khi duyệt
      Dùng chung đối tượng
      subList
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ một câu: **`ArrayList` là mảng cộng với một con số đếm**. Lấy theo vị trí nhanh vì là mảng. Chèn giữa chậm cũng vì là mảng.
> 2. Khi dạy, mời 5 bạn đứng thành hàng rồi cho một bạn chen vào vị trí số 1. Cả lớp thấy ngay ai phải lùi lại, và vì sao chen ở cuối hàng thì không phiền ai.
> 3. [Mục 5](#5-tự-viết-một-arraylist-thu-nhỏ) là phần đáng công nhất. Tự gõ lại được 40 dòng đó thì các câu hỏi phỏng vấn về `ArrayList` đều dễ.

> [!NOTE]
> **Kiến thức cần có trước:** [Tổng quan Collections](./01-overview.md) và [List](./02-list.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [ArrayList là gì?](#1-arraylist-là-gì)
2. [Các thao tác cơ bản](#2-các-thao-tác-cơ-bản)
3. [Bên trong ArrayList có gì?](#3-bên-trong-arraylist-có-gì)
4. [ArrayList tự lớn lên thế nào?](#4-arraylist-tự-lớn-lên-thế-nào)
5. [Tự viết một ArrayList thu nhỏ](#5-tự-viết-một-arraylist-thu-nhỏ)
6. [Tốc độ của từng thao tác](#6-tốc-độ-của-từng-thao-tác)
7. [Duyệt và xóa cho đúng](#7-duyệt-và-xóa-cho-đúng)
8. [Sắp xếp](#8-sắp-xếp)
9. [Danh sách chứa đối tượng](#9-danh-sách-chứa-đối-tượng)
10. [Danh sách của danh sách](#10-danh-sách-của-danh-sách)
11. [So sánh với mảng, Vector và LinkedList](#11-so-sánh-với-mảng-vector-và-linkedlist)
12. [Những chi tiết hay bị hỏi](#12-những-chi-tiết-hay-bị-hỏi)
13. [Đoán kết quả](#13-đoán-kết-quả)
14. [Ví dụ tổng hợp: danh sách phát nhạc](#14-ví-dụ-tổng-hợp-danh-sách-phát-nhạc)
15. [Lỗi thường gặp](#15-lỗi-thường-gặp)
16. [Tóm tắt nhanh](#16-tóm-tắt-nhanh)
17. [Bài tập thực hành](#17-bài-tập-thực-hành)
18. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn có một kệ sách 10 ô, đánh số từ 0 tới 9, sách luôn xếp sát nhau từ trái sang.

- Bạn bè hỏi *"cho mượn cuốn ở ô số 4"*: bạn với tay lấy ngay, không cần nhìn các ô khác.
- Mua sách mới, đặt vào **ô trống kế tiếp**: xong trong một giây.
- Muốn đặt một cuốn vào **ô số 1** để giữ đúng bộ truyện: mọi cuốn từ ô 1 trở đi phải dịch sang phải một ô.
- Kệ đầy: bạn mua **kệ mới to hơn**, chuyển hết sách sang, rồi bỏ kệ cũ.

`ArrayList` hoạt động y như chiếc kệ đó. Bạn chỉ cần nhớ hình ảnh này là đoán được thao tác nào nhanh, thao tác nào chậm.

![Kệ sách đánh số: lấy theo ô thì nhanh, thêm ở cuối thì nhanh, chen vào giữa phải dịch cả hàng, đầy thì đổi kệ to hơn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Chỉ số (index)** | Vị trí của phần tử, đếm từ 0 | Số ô trên kệ |
| **Số phần tử (size)** | Đang chứa bao nhiêu phần tử | Số cuốn sách đang có trên kệ |
| **Sức chứa (capacity)** | Mảng bên trong có bao nhiêu ô | Tổng số ô của kệ |
| **Dịch chuyển (shift)** | Dời các phần tử sang trái hoặc phải một ô | Đẩy sách để chừa chỗ |
| **Cấp phát lại** | Tạo mảng lớn hơn rồi chép sang | Mua kệ mới, chuyển sách |
| **Khung nhìn (view)** | Nhìn vào một phần của dữ liệu gốc, không phải bản sao | Ô cửa sổ nhìn vào kệ |
| **Sao chép nông** | Chép danh sách nhưng vẫn chung các đối tượng bên trong | Chép tờ địa chỉ, không xây nhà mới |
| **Comparator** | Quy tắc xếp ai trước ai sau | "Xếp theo chiều cao" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1 đến 2.4, 2.6, 3.1 đến 3.3, 7, 8.1 | Dùng thành thạo và hiểu vì sao nhanh, vì sao chậm |
| **Lần hai** | 2.5, 3.4, 4, 5, 6, 8.2, 9, 10, 14 | Hiểu cách tự lớn lên, tự viết được, tránh bẫy |
| **Khi ôn phỏng vấn** | 11, 12, 13 | Trả lời câu hỏi so sánh và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#17-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. ArrayList là gì?

### 1.1. Khái niệm

`ArrayList` là lớp cài đặt interface `List` bằng **một mảng có thể tự thay bằng mảng lớn hơn khi đầy**.

| Đặc điểm | |
| :--- | :--- |
| Thứ tự | Giữ đúng thứ tự thêm vào |
| Phần tử trùng | Cho phép |
| `null` | Cho phép |
| Lấy theo chỉ số | Rất nhanh |
| Thêm, xóa ở cuối | Rất nhanh |
| Thêm, xóa ở đầu và giữa | Chậm dần khi danh sách dài |
| An toàn khi nhiều luồng cùng sửa | Không |

### 1.2. Ba cách tạo

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> empty = new ArrayList<>();                        // rỗng
        List<String> planned = new ArrayList<>(100);                   // rỗng, chuẩn bị sẵn 100 ô
        List<String> copied = new ArrayList<>(List.of("An", "Binh"));  // chép từ collection khác

        System.out.println(empty + " size " + empty.size());
        System.out.println(planned + " size " + planned.size());
        System.out.println(copied + " size " + copied.size());
    }
}
```

**Kết quả:**

```text
[] size 0
[] size 0
[An, Binh] size 2
```

> [!IMPORTANT]
> `new ArrayList<>(100)` **không** tạo ra 100 phần tử. Nó vẫn rỗng, chỉ có sẵn 100 ô trống bên trong. Số 100 là **sức chứa**, không phải số phần tử.

---

## 2. Các thao tác cơ bản

### 2.1. Thêm

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> books = new ArrayList<>();
        books.add("Java");                          // thêm vào cuối
        books.add("SQL");
        books.add(1, "OOP");                        // chen vào vị trí 1
        System.out.println(books);

        books.addAll(List.of("Git", "Linux"));      // thêm cả nhóm vào cuối
        System.out.println(books);

        try {
            books.add(9, "Docker");                 // cách xa chỗ trống kế tiếp
        } catch (IndexOutOfBoundsException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
[Java, OOP, SQL]
[Java, OOP, SQL, Git, Linux]
Index: 9, Size: 5
```

Sách phải xếp sát nhau, nên vị trí chen vào chỉ được từ `0` tới `size()`. Không thể để trống vài ô rồi đặt vào ô số 9.

### 2.2. Lấy và sửa

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> books = new ArrayList<>(List.of("Java", "OOP", "SQL"));

        System.out.println(books.get(0));                    // phần tử đầu
        System.out.println(books.get(books.size() - 1));     // phần tử cuối

        String old = books.set(1, "Design Patterns");        // thay, trả về giá trị cũ
        System.out.println(old + " -> " + books);

        try {
            books.get(3);
        } catch (IndexOutOfBoundsException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Java
SQL
OOP -> [Java, Design Patterns, SQL]
Index 3 out of bounds for length 3
```

Có 3 phần tử thì chỉ số chạy từ 0 tới 2. Trong Java 21 có thể viết gọn `books.getFirst()` và `books.getLast()`.

> [!WARNING]
> **`add(i, x)` khác `set(i, x)`.** `add` chen thêm nên danh sách **dài ra**. `set` thay thế nên độ dài **giữ nguyên**.

### 2.3. Xóa

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> books = new ArrayList<>(List.of("Java", "OOP", "SQL", "OOP", "Git"));

        String removed = books.remove(0);              // theo vị trí, trả về phần tử bị xóa
        System.out.println(removed + " | " + books);

        boolean ok = books.remove("OOP");              // theo giá trị, chỉ xóa cái đầu tiên
        System.out.println(ok + " | " + books);

        books.removeIf(b -> b.startsWith("G"));        // mọi phần tử thỏa điều kiện
        System.out.println(books);

        books.clear();
        System.out.println(books + " " + books.isEmpty());
    }
}
```

**Kết quả:**

```text
Java | [OOP, SQL, OOP, Git]
true | [SQL, OOP, Git]
[SQL, OOP]
[] true
```

| Cách | Xóa gì | Trả về |
| :--- | :--- | :--- |
| `remove(int index)` | Phần tử ở vị trí đó | Phần tử vừa xóa |
| `remove(Object o)` | Phần tử **đầu tiên** bằng `o` | `true` nếu có xóa |
| `removeIf(điều kiện)` | **Mọi** phần tử thỏa điều kiện | `true` nếu có xóa |

> [!CAUTION]
> Với `List<Integer>`, `list.remove(1)` xóa **vị trí** 1, không phải **số** 1. Muốn xóa số 1 thì viết `list.remove(Integer.valueOf(1))`. Lý do có ở [bài nạp chồng phương thức, mục 9.1](../oop/05-method-overloading.md#91-listremove-xóa-theo-vị-trí-hay-theo-giá-trị).

### 2.4. Tìm

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> books = List.of("Java", "OOP", "SQL", "OOP");

        System.out.println(books.contains("SQL"));
        System.out.println(books.indexOf("OOP"));          // vị trí đầu tiên
        System.out.println(books.lastIndexOf("OOP"));      // vị trí cuối cùng
        System.out.println(books.indexOf("Docker"));       // không có
    }
}
```

**Kết quả:**

```text
true
1
3
-1
```

`-1` nghĩa là **không tìm thấy**. Cả ba phương thức đều so bằng `equals`, và đều phải đi từng phần tử một.

### 2.5. Cắt một đoạn với subList

`subList(from, to)` lấy từ vị trí `from` tới **trước** vị trí `to`:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> days = new ArrayList<>(List.of(10, 20, 30, 40, 50));

        List<Integer> middle = days.subList(1, 4);
        System.out.println(middle);

        middle.set(0, 99);                                  // sửa qua khung nhìn
        System.out.println(days);

        List<Integer> copy = new ArrayList<>(days.subList(1, 4));   // bản sao thật sự
        copy.set(0, 0);
        System.out.println(days);
    }
}
```

**Kết quả:**

```text
[20, 30, 40]
[10, 99, 30, 40, 50]
[10, 99, 30, 40, 50]
```

![subList là khung nhìn vào ba ô giữa của danh sách gốc, sửa qua khung là sửa danh sách gốc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-sublist.png)

`subList` là **khung nhìn**, không phải bản sao. Sửa trong khung là sửa thẳng danh sách gốc. Cần một danh sách độc lập thì bọc bằng `new ArrayList<>(...)`.

Nhờ là khung nhìn, có một mẹo rất gọn để xóa cả đoạn: `days.subList(1, 4).clear();`.

### 2.6. Bảng tra nhanh

| Muốn | Viết |
| :--- | :--- |
| Thêm vào cuối | `list.add(x)` |
| Chen vào vị trí `i` | `list.add(i, x)` |
| Lấy, thay ở vị trí `i` | `list.get(i)`, `list.set(i, x)` |
| Xóa theo vị trí, theo giá trị | `list.remove(i)`, `list.remove(x)` |
| Xóa theo điều kiện | `list.removeIf(x -> ...)` |
| Thay mọi phần tử theo công thức | `list.replaceAll(x -> ...)` |
| Có chứa không, ở đâu | `list.contains(x)`, `list.indexOf(x)` |
| Số phần tử, có rỗng không | `list.size()`, `list.isEmpty()` |
| Sắp xếp | `list.sort(comparator)` |
| Đảo ngược, xáo trộn | `Collections.reverse(list)`, `Collections.shuffle(list)` |
| Chép ra bản mới | `new ArrayList<>(list)` |
| Sang mảng | `list.toArray(new String[0])` |

---

## 3. Bên trong ArrayList có gì?

### 3.1. Một mảng và một con số

Rút gọn mã nguồn của `ArrayList` trong JDK thì còn lại hai thuộc tính chính:

```java
public class ArrayList<E> {
    Object[] elementData;    // chiếc kệ
    private int size;        // đang có bao nhiêu cuốn
}
```

- **`elementData`** là mảng chứa phần tử. Độ dài của nó gọi là **sức chứa** (capacity).
- **`size`** là số phần tử đang có thật.

![Mảng 10 ô, 4 ô đầu có dữ liệu, size bằng 4, capacity bằng 10](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-size-capacity.png)

`list.size()` trả về `size`, không phải sức chứa. Những ô phía sau vẫn tồn tại nhưng bạn không được chạm vào. Không có phương thức nào cho hỏi sức chứa, vì đó là chuyện nội bộ, đúng tinh thần [đóng gói](../oop/02-encapsulation.md).

### 3.2. Vì sao lấy theo vị trí lại nhanh?

Các ô của mảng nằm **liền nhau** trong bộ nhớ và rộng bằng nhau. Biết địa chỉ ô đầu tiên là tính được ngay địa chỉ ô thứ `i`:

```text
địa chỉ ô i = địa chỉ ô 0 + i x độ rộng một ô
```

Một phép nhân và một phép cộng, dù danh sách có 10 hay 10 triệu phần tử. Đó là `O(1)`.

![Muốn lấy ô 3 thì nhân ra khoảng cách rồi nhảy thẳng tới, không đi qua các ô trước](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-random-access.png)

> [!NOTE]
> Mỗi ô của mảng chứa **tham chiếu** tới đối tượng, không chứa bản thân đối tượng. Nhớ lại [bài lớp và đối tượng](../oop/01-class-and-object.md): ô giống tờ giấy ghi địa chỉ nhà. Chuyện này quan trọng ở [mục 9](#9-danh-sách-chứa-đối-tượng).

### 3.3. Vì sao chen vào giữa lại chậm?

Phần tử phải nằm sát nhau, nên muốn chen vào vị trí 1 thì mọi phần tử từ vị trí 1 trở đi phải **dịch sang phải một ô** trước:

![Chen X vào vị trí 1: dịch D, rồi C, rồi B sang phải, sau đó đặt X vào ô 1](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-insert-middle.png)

Danh sách có `n` phần tử, chen vào vị trí `i` thì phải dời `n - i` phần tử:

| Chen vào | Số phần tử phải dời | Tốc độ |
| :--- | :---: | :---: |
| Cuối (`i = n`) | 0 | `O(1)` |
| Giữa (`i = n / 2`) | n / 2 | `O(n)` |
| Đầu (`i = 0`) | n | `O(n)` |

### 3.4. Xóa thì dồn lại

Ngược với chen: xóa ở vị trí `i` thì các phần tử phía sau **dịch sang trái** để lấp chỗ trống, rồi ô cuối được gán `null`.

![Xóa B ở vị trí 1: C và D dịch sang trái, ô cuối thành null](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-remove-shift.png)

Gán `null` cho ô cuối để đối tượng cũ không còn bị danh sách giữ tham chiếu, nhờ đó [Garbage Collector](../oop/01-class-and-object.md#413-thu-gom-rác-garbage-collection) dọn được nó.

Xóa ở **cuối** không phải dời ai, nên cũng là `O(1)`. Vì vậy `ArrayList` làm việc rất tốt khi chỉ thêm và xóa ở cuối.

---

## 4. ArrayList tự lớn lên thế nào?

### 4.1. Ba bước khi đầy

Gọi `add` mà mảng đã hết ô trống thì `ArrayList` làm ba việc:

1. Tạo một mảng mới lớn hơn, thường **gấp rưỡi** mảng cũ.
2. Chép toàn bộ phần tử sang.
3. Dùng mảng mới, mảng cũ bị bỏ đi.

![Mảng 10 ô đã đầy, tạo mảng 15 ô, chép 10 phần tử sang rồi thêm phần tử thứ 11](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-grow.png)

### 4.2. Sức chứa tăng ra sao?

Công thức trong JDK: `mới = cũ + (cũ >> 1)`. Phép `>> 1` là chia đôi và bỏ phần lẻ. Đây là sức chứa thật, đo khi thêm lần lượt từng phần tử vào `new ArrayList<>()`:

| Khi thêm phần tử thứ | 1 | 11 | 16 | 23 | 34 | 50 | 74 | 110 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Sức chứa thành | 10 | 15 | 22 | 33 | 49 | 73 | 109 | 163 |

Ví dụ: 15 + 7 = 22, rồi 22 + 11 = 33.

Vài điều thú vị:

- `new ArrayList<>()` ban đầu có sức chứa **0**. Mảng 10 ô chỉ được tạo khi bạn thêm phần tử **đầu tiên**, để danh sách rỗng không tốn chỗ.
- Xóa phần tử **không** làm sức chứa nhỏ lại. Kể cả gọi `clear()`.

### 4.3. Vì sao không tăng từng ô một?

Vì mỗi lần tăng là một lần chép lại tất cả. Thử đếm tổng số lần chép khi thêm 10.000 phần tử, theo hai cách:

```java
public class Main {
    static long countCopies(int n, boolean growByHalf) {
        int capacity = 10;
        long copies = 0;
        for (int size = 0; size < n; size++) {
            if (size == capacity) {                 // đầy
                copies += size;                     // phải chép hết sang mảng mới
                capacity += growByHalf ? capacity >> 1 : 1;
            }
        }
        return copies;
    }

    public static void main(String[] args) {
        System.out.println("Grow by 1 slot: " + countCopies(10_000, false));
        System.out.println("Grow by half:   " + countCopies(10_000, true));
    }
}
```

**Kết quả:**

```text
Grow by 1 slot: 49994955
Grow by half:   28096
```

![Thêm 10.000 phần tử: tăng từng ô phải chép gần 50 triệu lần, tăng gấp rưỡi chỉ khoảng 28 nghìn lần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-growth-cost.png)

Tăng gấp rưỡi thì tính ra mỗi phần tử chỉ bị chép khoảng 2 tới 3 lần. Thỉnh thoảng có một lần `add` chậm vì phải đổi kệ, nhưng chia đều ra thì mỗi lần `add` vẫn là `O(1)`. Cách nói chính xác là **`O(1)` khấu hao** (amortized).

### 4.4. Đặt trước sức chứa

Nếu biết trước sẽ thêm khoảng bao nhiêu phần tử, hãy nói luôn để khỏi phải đổi kệ nhiều lần:

```java
List<String> lines = new ArrayList<>(50_000);
```

Danh sách nhỏ thì không cần. Làm vậy chỉ đáng khi có hàng chục nghìn phần tử trở lên. Hai phương thức liên quan, ít dùng, chỉ có trên kiểu `ArrayList`:

| Phương thức | Việc làm |
| :--- | :--- |
| `ensureCapacity(n)` | Bảo đảm có ít nhất `n` ô |
| `trimToSize()` | Cắt sức chứa cho vừa khít số phần tử |

---

## 5. Tự viết một ArrayList thu nhỏ

Đây là cách tốt nhất để hiểu. Lớp dưới có đủ những gì vừa học: mảng, biến đếm, dịch chuyển, và tự lớn lên:

```java
import java.util.Arrays;

class MyList<E> {
    private Object[] data = new Object[2];      // để nhỏ cho dễ thấy lúc lớn lên
    private int size = 0;

    int size() {
        return size;
    }

    void add(E value) {
        add(size, value);                       // thêm cuối là chen vào vị trí size
    }

    void add(int index, E value) {
        if (index < 0 || index > size) {
            throw new IndexOutOfBoundsException("Index: " + index + ", Size: " + size);
        }
        if (size == data.length) {
            grow();
        }
        for (int i = size; i > index; i--) {    // dời từ cuối về, để không đè mất dữ liệu
            data[i] = data[i - 1];
        }
        data[index] = value;
        size++;
    }

    @SuppressWarnings("unchecked")
    E get(int index) {
        check(index);
        return (E) data[index];
    }

    E remove(int index) {
        E old = get(index);
        for (int i = index; i < size - 1; i++) {
            data[i] = data[i + 1];              // dồn sang trái
        }
        data[--size] = null;                    // bỏ tham chiếu ở ô cuối
        return old;
    }

    private void grow() {
        int newCapacity = data.length + Math.max(1, data.length >> 1);
        System.out.println("  grow " + data.length + " -> " + newCapacity);
        data = Arrays.copyOf(data, newCapacity);
    }

    private void check(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("Index: " + index + ", Size: " + size);
        }
    }

    @Override
    public String toString() {
        return Arrays.toString(Arrays.copyOf(data, size));   // chỉ in phần có dữ liệu
    }
}

public class Main {
    public static void main(String[] args) {
        MyList<String> list = new MyList<>();
        for (String s : new String[]{"A", "B", "C", "D"}) {
            list.add(s);
        }
        System.out.println(list);

        list.add(1, "X");
        System.out.println(list + " size " + list.size());

        System.out.println("removed " + list.remove(0) + " -> " + list);

        try {
            list.get(10);
        } catch (IndexOutOfBoundsException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
  grow 2 -> 3
  grow 3 -> 4
[A, B, C, D]
  grow 4 -> 6
[A, X, B, C, D] size 5
removed A -> [X, B, C, D]
Index: 10, Size: 4
```

**Những chỗ đáng chú ý:**

| Dòng | Vì sao |
| :--- | :--- |
| `private Object[] data` | Java không cho viết `new E[...]`, nên phải dùng `Object[]` rồi ép kiểu lúc lấy ra |
| Vòng lặp trong `add` chạy **từ cuối về** | Chạy từ đầu thì phần tử trước đè mất phần tử sau |
| `index > size` trong `add`, nhưng `index >= size` trong `get` | Được chen vào ngay sau phần tử cuối, nhưng không được lấy ở đó |
| `data[--size] = null` | Giảm `size` trước, rồi xóa tham chiếu ở ô vừa dư ra |

`ArrayList` thật khác ở chỗ dùng `System.arraycopy` để dời cả khối một lúc, nhanh hơn vòng lặp nhiều, nhưng ý tưởng thì giống hệt.

---

## 6. Tốc độ của từng thao tác

### 6.1. Bảng tổng hợp

![Ba nhóm thao tác của ArrayList: nhảy thẳng tới O(1), phải tìm từng ô O(n), phải dời các ô phía sau O(n)](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-speed.png)

| Thao tác | Tốc độ | Vì sao |
| :--- | :---: | :--- |
| `get(i)`, `set(i, x)` | `O(1)` | Tính ra địa chỉ rồi nhảy thẳng tới |
| `add(x)` vào cuối | `O(1)` khấu hao | Thỉnh thoảng mới phải đổi mảng |
| `remove(size() - 1)` | `O(1)` | Không phải dời ai |
| `add(i, x)`, `remove(i)` | `O(n)` | Dời các phần tử phía sau |
| `contains(x)`, `indexOf(x)` | `O(n)` | So từng phần tử |
| `remove(x)` theo giá trị | `O(n)` | Tìm rồi dời |
| `removeIf(...)` | `O(n)` | Chỉ đi một lượt, dồn một lần |
| `size()`, `isEmpty()` | `O(1)` | Đọc biến có sẵn |
| `sort(...)` | `O(n log n)` | Thuật toán sắp xếp |

### 6.2. Thêm vào đầu và thêm vào cuối

Thêm 100.000 số vào danh sách rỗng, một lần thêm vào cuối, một lần thêm vào đầu. Đo trên máy của mình, máy khác sẽ ra con số khác nhưng khoảng cách vẫn rất lớn:

| Cách thêm | Thời gian |
| :--- | ---: |
| `list.add(x)` | Dưới 10 mili giây |
| `list.add(0, x)` | Khoảng 400 mili giây |

Lần thêm vào đầu thứ 100.000 phải dời 99.999 phần tử. Cộng tất cả lại là gần 5 tỉ lượt dời.

> [!TIP]
> Cần thêm và lấy ra ở **đầu** thường xuyên, ví dụ hàng chờ, thì dùng `ArrayDeque`. Đừng dùng `list.add(0, x)` hay `list.remove(0)` trong vòng lặp lớn.

---

## 7. Duyệt và xóa cho đúng

### 7.1. Chọn cách duyệt

| Cách | Khi nào dùng |
| :--- | :--- |
| `for (String s : list)` | Mặc định, khi chỉ cần giá trị |
| `for (int i = 0; i < list.size(); i++)` | Cần vị trí, hoặc cần thay bằng `set(i, x)` |
| `list.forEach(s -> ...)` | Việc ngắn, một dòng |

### 7.2. Xóa trong vòng lặp có chỉ số

Xóa trong for-each thì gặp `ConcurrentModificationException`, như [bài 1, mục 6.5](./01-overview.md#65-xóa-khi-đang-duyệt). Đổi sang vòng lặp có chỉ số thì hết lỗi, nhưng lại **bỏ sót**:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> a = new ArrayList<>(List.of(10, 20, 20, 30));
        for (int i = 0; i < a.size(); i++) {            // sai: xóa xong vẫn i++
            if (a.get(i) == 20) {
                a.remove(i);
            }
        }
        System.out.println("forward:  " + a);

        List<Integer> b = new ArrayList<>(List.of(10, 20, 20, 30));
        for (int i = b.size() - 1; i >= 0; i--) {       // đúng: đi từ cuối về
            if (b.get(i) == 20) {
                b.remove(i);
            }
        }
        System.out.println("backward: " + b);

        List<Integer> c = new ArrayList<>(List.of(10, 20, 20, 30));
        c.removeIf(x -> x == 20);                       // gọn nhất
        System.out.println("removeIf: " + c);
    }
}
```

**Kết quả:**

```text
forward:  [10, 20, 30]
backward: [10, 30]
removeIf: [10, 30]
```

![Xóa ở vị trí 1 thì số 20 thứ hai dồn về vị trí 1, trong khi i đã nhảy sang 2 nên bỏ sót](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-skip-bug.png)

Xóa ở vị trí 1 xong, số `20` thứ hai **dồn về đúng vị trí 1**. Nhưng `i++` đã đưa bạn sang vị trí 2, nên nó không bao giờ được xét. Đi từ cuối về thì những phần tử bị dồn là những phần tử **đã xét rồi**, nên không sót.

**Nên dùng `removeIf`:** gọn, không sót, và nhanh hơn vì chỉ dồn một lượt.

### 7.3. Sửa mọi phần tử

Trong for-each, gán lại biến lặp **không** thay đổi danh sách:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> prices = new ArrayList<>(List.of(30, 40, 50));

        for (Integer p : prices) {
            p = p + 5;                          // chỉ đổi biến p, danh sách không hay biết
        }
        System.out.println(prices);

        prices.replaceAll(p -> p + 5);          // đúng
        System.out.println(prices);
    }
}
```

**Kết quả:**

```text
[30, 40, 50]
[35, 45, 55]
```

Biến `p` là một **bản sao tham chiếu**. Gán `p` sang số khác không đụng gì tới ô trong danh sách.

---

## 8. Sắp xếp

### 8.1. Số và chuỗi

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> scores = new ArrayList<>(List.of(7, 9, 5, 8));
        scores.sort(Comparator.naturalOrder());             // tăng dần
        System.out.println(scores);
        scores.sort(Comparator.reverseOrder());             // giảm dần
        System.out.println(scores);

        List<String> names = new ArrayList<>(List.of("binh", "Chi", "an"));
        names.sort(Comparator.naturalOrder());              // chữ hoa đứng trước chữ thường
        System.out.println(names);
        names.sort(String.CASE_INSENSITIVE_ORDER);
        System.out.println(names);
    }
}
```

**Kết quả:**

```text
[5, 7, 8, 9]
[9, 8, 7, 5]
[Chi, an, binh]
[an, binh, Chi]
```

`sort` sửa thẳng danh sách và không trả về gì. Gọi trên `List.of(...)` thì bị từ chối bằng `UnsupportedOperationException`.

### 8.2. Đối tượng, theo nhiều tiêu chí

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

record Student(String name, double score) { }

public class Main {
    public static void main(String[] args) {
        List<Student> students = new ArrayList<>(List.of(
                new Student("Chi", 8.0),
                new Student("An", 9.5),
                new Student("Binh", 8.0)));

        // điểm cao trước, bằng điểm thì theo tên
        students.sort(Comparator.comparingDouble(Student::score).reversed()
                .thenComparing(Student::name));

        for (Student s : students) {
            System.out.println(s.name() + " " + s.score());
        }
    }
}
```

**Kết quả:**

```text
An 9.5
Binh 8.0
Chi 8.0
```

Sắp xếp của Java là **ổn định** (stable): hai phần tử được coi là bằng nhau thì giữ nguyên thứ tự trước đó. `Comparator` đã học kỹ ở [bài Interface, mục 8](../oop/08-interface.md#8-comparable-và-comparator).

---

## 9. Danh sách chứa đối tượng

### 9.1. Dùng lại một đối tượng trong vòng lặp

Đây là lỗi người mới gặp rất nhiều:

```java
import java.util.ArrayList;
import java.util.List;

class Song {
    String title;

    @Override
    public String toString() {
        return title;
    }
}

public class Main {
    public static void main(String[] args) {
        String[] titles = {"Rain", "Sun", "Wind"};

        List<Song> wrong = new ArrayList<>();
        Song song = new Song();                 // chỉ new một lần
        for (String t : titles) {
            song.title = t;
            wrong.add(song);
        }
        System.out.println(wrong);

        List<Song> right = new ArrayList<>();
        for (String t : titles) {
            Song s = new Song();                // mỗi vòng một đối tượng mới
            s.title = t;
            right.add(s);
        }
        System.out.println(right);
    }
}
```

**Kết quả:**

```text
[Wind, Wind, Wind]
[Rain, Sun, Wind]
```

![Ba ô của danh sách cùng trỏ tới một đối tượng Song, nên cả ba đều thấy giá trị cuối cùng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-shared-object.png)

Danh sách chứa **tham chiếu**. Thêm cùng một đối tượng ba lần là ghi cùng một địa chỉ vào ba ô. Đối tượng đó đổi tên thành `Wind` thì cả ba ô đều thấy `Wind`.

### 9.2. Chép danh sách không chép đối tượng

```java
import java.util.ArrayList;
import java.util.List;

class Player {
    final String name;
    int score;

    Player(String name, int score) {
        this.name = name;
        this.score = score;
    }

    @Override
    public String toString() {
        return name + ":" + score;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Player> team = new ArrayList<>();
        team.add(new Player("An", 10));

        List<Player> copy = new ArrayList<>(team);
        copy.add(new Player("Binh", 20));          // chỉ thêm vào bản sao
        copy.get(0).score = 99;                    // sửa đối tượng dùng chung

        System.out.println("team: " + team);
        System.out.println("copy: " + copy);
    }
}
```

**Kết quả:**

```text
team: [An:99]
copy: [An:99, Binh:20]
```

Hai danh sách là hai chiếc kệ riêng, nên thêm vào kệ này không ảnh hưởng kệ kia. Nhưng ô số 0 của cả hai cùng trỏ tới **một** `An`. Đây là **sao chép nông**, đã gặp ở [bài đóng gói, mục 6.3](../oop/02-encapsulation.md#63-sao-chép-nông-và-sao-chép-sâu). Dùng đối tượng bất biến (như `record`, `String`) thì không phải lo chuyện này.

---

## 10. Danh sách của danh sách

Cần dữ liệu dạng bảng mà mỗi hàng dài ngắn khác nhau, ta lồng `List` trong `List`:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<List<String>> classes = new ArrayList<>();
        classes.add(new ArrayList<>(List.of("An", "Binh", "Chi")));
        classes.add(new ArrayList<>(List.of("Dung")));
        classes.add(new ArrayList<>());

        classes.get(1).add("Em");                       // thêm vào lớp thứ hai
        System.out.println(classes.get(0).get(2));      // lớp 0, bạn số 2

        for (int i = 0; i < classes.size(); i++) {
            System.out.println("Class " + i + ": " + classes.get(i));
        }
    }
}
```

**Kết quả:**

```text
Chi
Class 0: [An, Binh, Chi]
Class 1: [Dung, Em]
Class 2: []
```

![Danh sách ngoài có ba ô, mỗi ô trỏ tới một danh sách tên dài ngắn khác nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/03-nested.png)

Đọc `classes.get(0).get(2)` từ trái sang: lấy lớp số 0, rồi trong lớp đó lấy bạn số 2.

> [!WARNING]
> `new ArrayList<>()` ở ngoài chỉ tạo danh sách **ngoài**. Mỗi hàng bên trong phải tự tạo rồi `add` vào, nếu không thì `classes.get(0)` sẽ ném `IndexOutOfBoundsException`.

---

## 11. So sánh với mảng, Vector và LinkedList

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| | Mảng | `ArrayList` | `Vector` | `LinkedList` |
| :--- | :---: | :---: | :---: | :---: |
| Tự lớn lên | Không | Gấp rưỡi | Gấp đôi | Không cần, thêm từng nút |
| Kiểu nguyên thủy | Có | Không | Không | Không |
| Lấy theo vị trí | `O(1)` | `O(1)` | `O(1)` | `O(n)` |
| Thêm vào đầu | Tự viết | `O(n)` | `O(n)` | `O(1)` |
| Thêm vào cuối | Tự viết | `O(1)` khấu hao | `O(1)` khấu hao | `O(1)` |
| Khóa khi nhiều luồng | Không | Không | Có, ở mọi thao tác | Không |
| Nên dùng | Kích thước cố định | **Mặc định** | Không, đã cũ | Hiếm khi |

`LinkedList` nghe có vẻ hợp khi hay chen vào giữa, nhưng thực tế thường không nhanh hơn, vì nó phải đi từng nút để tới được chỗ cần chen. [Bài 1](./01-overview.md#10-nhanh-hay-chậm-big-o) đã có bảng tốc độ, còn [bài 4](./04-linked-list.md#5-tốc-độ-lý-thuyết-và-thực-tế) so sánh hai lớp này bằng số đo thật.

---

## 12. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 12.1. modCount: vì sao phát hiện được việc sửa khi đang duyệt?

`ArrayList` có một biến đếm tên `modCount`, tăng lên mỗi khi **số phần tử thay đổi** (`add`, `remove`, `clear`). Vòng lặp for-each ghi nhớ giá trị này lúc bắt đầu, và mỗi lần lấy phần tử kế tiếp thì so lại. Khác nhau là ném `ConcurrentModificationException` ngay. Cách làm "hỏng thì báo sớm" này gọi là **fail-fast**.

- `sort` và `replaceAll` cũng tăng `modCount`, nên đừng gọi chúng khi đang duyệt.
- `set(i, x)` không đổi số phần tử nên **không** tăng `modCount`. Gọi `set` trong for-each không gây lỗi.
- Fail-fast chỉ là sự giúp đỡ để tìm lỗi, không phải lời hứa. Có trường hợp lọt lưới, như câu đố ở [bài 1, mục 13.1](./01-overview.md#131-xóa-mà-không-bị-báo-lỗi).

### 12.2. Dùng chung giữa nhiều luồng

Hai luồng cùng `add` có thể ghi đè vào cùng một ô, kết quả là mất phần tử mà không báo lỗi. Các lựa chọn:

| Cách | Khi nào |
| :--- | :--- |
| Mỗi luồng một danh sách riêng | Tốt nhất, nếu được |
| `Collections.synchronizedList(list)` | Đọc và ghi đều vừa phải. Khi duyệt vẫn phải tự khóa |
| `CopyOnWriteArrayList` | Đọc rất nhiều, ghi rất ít. Mỗi lần ghi là chép lại cả mảng |

### 12.3. Tham số của constructor bằng 0

`new ArrayList<>()` và `new ArrayList<>(0)` trông giống nhau, nhưng lớn lên khác nhau:

| | Sức chứa khi thêm dần |
| :--- | :--- |
| `new ArrayList<>()` | 0, 10, 15, 22, 33... |
| `new ArrayList<>(0)` | 0, 1, 2, 3, 4, 6, 9, 13... |

Loại thứ hai đi từng bước nhỏ, tiết kiệm chỗ nhưng phải chép nhiều lần hơn lúc đầu. Trừ khi biết chắc danh sách gần như luôn rỗng, hãy dùng loại thứ nhất.

---

## 13. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 13.1. Có 10 ô thì đặt được vào ô 0 không?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(10);
        try {
            list.set(0, "A");
            System.out.println(list);
        } catch (IndexOutOfBoundsException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Index 0 out of bounds for length 0
```

Sức chứa là 10 nhưng **số phần tử là 0**. `set` chỉ thay được phần tử đã có.

### 13.2. Xóa hết bằng vòng lặp

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));
        for (int i = 0; i < list.size(); i++) {
            list.remove(i);
        }
        System.out.println(list);
    }
}
```

**Kết quả:**

```text
[2, 4, 6]
```

Mỗi lần xóa, phần tử kế tiếp dồn vào chỗ trống rồi bị `i++` nhảy qua. Kết quả là xóa cách một. Muốn xóa hết thì gọi `clear()`.

### 13.3. subList sau khi danh sách gốc thay đổi

```java
import java.util.ArrayList;
import java.util.ConcurrentModificationException;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(List.of(1, 2, 3, 4));
        List<Integer> part = list.subList(0, 2);

        part.add(99);
        System.out.println(list);

        list.add(5);
        try {
            System.out.println(part);
        } catch (ConcurrentModificationException e) {
            System.out.println("ConcurrentModificationException");
        }
    }
}
```

**Kết quả:**

```text
[1, 2, 99, 3, 4]
ConcurrentModificationException
```

Thêm **qua khung nhìn** thì được, và danh sách gốc nhận phần tử ở đúng cuối khung. Nhưng thêm **thẳng vào danh sách gốc** thì khung nhìn hỏng, lần dùng tiếp theo sẽ ném lỗi.

### 13.4. Arrays.asList với mảng số

```java
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        Integer[] b = {1, 2, 3};
        System.out.println(Arrays.asList(a).size());
        System.out.println(Arrays.asList(b).size());
        System.out.println(List.of(b).contains(2));
    }
}
```

**Kết quả:**

```text
1
3
true
```

`int[]` không tự đổi thành `Integer[]`, nên `Arrays.asList(a)` tạo ra danh sách có **một phần tử, là cả cái mảng**. Muốn đổi `int[]` sang danh sách thì dùng vòng lặp, hoặc `Arrays.stream(a).boxed().toList()`.

---

## 14. Ví dụ tổng hợp: danh sách phát nhạc

**Yêu cầu:**

- Thêm bài hát vào cuối danh sách.
- "Phát kế tiếp": chen bài vào ngay sau bài đang phát.
- Chuyển sang bài sau, hết danh sách thì quay lại đầu.
- Kéo một bài sang vị trí khác.
- Xóa bài. Xóa một bài đứng **trước** bài đang phát thì bài đang phát không được đổi.
- Tính tổng thời lượng, và liệt kê các bài dài nhất trước mà không làm đảo lộn danh sách phát.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

record Track(String title, int seconds) { }

class Playlist {
    private final List<Track> tracks = new ArrayList<>();
    private int current = 0;

    void add(Track t) {
        tracks.add(t);
    }

    void playNext(Track t) {
        if (tracks.isEmpty()) {
            tracks.add(t);
        } else {
            tracks.add(current + 1, t);             // chen ngay sau bài đang phát
        }
    }

    void next() {
        if (!tracks.isEmpty()) {
            current = (current + 1) % tracks.size();   // hết thì quay về 0
        }
    }

    void move(int from, int to) {
        Track playing = tracks.get(current);
        tracks.add(to, tracks.remove(from));        // lấy ra rồi đặt vào chỗ mới
        current = tracks.indexOf(playing);          // tìm lại bài đang phát
    }

    void remove(int index) {
        tracks.remove(index);
        if (index < current) {
            current--;                              // mọi thứ phía sau vừa dồn lên một ô
        } else if (current == tracks.size()) {
            current = 0;                            // vừa xóa bài cuối, cũng là bài đang phát
        }
    }

    int totalSeconds() {
        int total = 0;
        for (Track t : tracks) {
            total += t.seconds();
        }
        return total;
    }

    List<String> longestFirst() {
        List<Track> sorted = new ArrayList<>(tracks);   // chép ra để không đảo danh sách phát
        sorted.sort(Comparator.comparingInt(Track::seconds).reversed());
        List<String> titles = new ArrayList<>();
        for (Track t : sorted) {
            titles.add(t.title());
        }
        return titles;
    }

    void print(String action) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < tracks.size(); i++) {
            String title = tracks.get(i).title();
            sb.append(i == current ? "[" + title + "] " : title + " ");
        }
        System.out.println(action + ": " + sb.toString().trim());
    }
}

public class Main {
    public static void main(String[] args) {
        Playlist p = new Playlist();
        p.add(new Track("Rain", 210));
        p.add(new Track("Sun", 180));
        p.add(new Track("Wind", 240));
        p.print("start    ");

        p.next();
        p.print("next     ");

        p.playNext(new Track("Moon", 200));
        p.print("play next");

        p.move(3, 0);
        p.print("move 3->0");

        p.remove(0);
        p.print("remove 0 ");

        System.out.println("total: " + p.totalSeconds() / 60 + "m" + p.totalSeconds() % 60 + "s");
        System.out.println("longest first: " + p.longestFirst());
        p.print("unchanged");
    }
}
```

**Kết quả:**

```text
start    : [Rain] Sun Wind
next     : Rain [Sun] Wind
play next: Rain [Sun] Moon Wind
move 3->0: Wind Rain [Sun] Moon
remove 0 : Rain [Sun] Moon
total: 9m50s
longest first: [Rain, Moon, Sun]
unchanged: Rain [Sun] Moon
```

**Nhìn lại:**

- `Sun` nằm trong ngoặc vuông suốt từ `next` trở đi, dù danh sách bị chen, kéo và xóa. Đó là nhờ `current` được chỉnh lại mỗi khi phần tử dồn chỗ.
- `ArrayList` là lựa chọn hợp lý: danh sách ngắn, thường lấy theo vị trí, việc dời vài chục phần tử không đáng kể.
- `longestFirst` chép ra danh sách mới trước khi sắp xếp. Quên bước này thì danh sách phát của người dùng bị xáo trộn.
- `move` tìm lại bài đang phát bằng `indexOf`, nên nếu danh sách có hai bài giống hệt nhau thì có thể tìm nhầm.

**Tự thử thêm:** thêm chức năng xáo trộn (`shuffle`) mà bài đang phát vẫn đứng đầu, và sửa `move` cho đúng cả khi có bài trùng.

---

## 15. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `list.get(list.size())` | `IndexOutOfBoundsException`. Phần tử cuối ở `size() - 1` |
| 2 | Nhầm sức chứa với số phần tử | `new ArrayList<>(10)` vẫn rỗng |
| 3 | Dùng `add(i, x)` khi muốn thay thế | Danh sách dài ra. Dùng `set(i, x)` |
| 4 | `remove(1)` trên `List<Integer>` để xóa số 1 | Xóa vị trí 1. Dùng `Integer.valueOf(1)` |
| 5 | Xóa trong vòng lặp `i++` | Bỏ sót. Dùng `removeIf` hoặc đi từ cuối về |
| 6 | Gán lại biến trong for-each để sửa danh sách | Không có tác dụng. Dùng `replaceAll` hoặc `set` |
| 7 | `new` một lần rồi thêm nhiều lần trong vòng lặp | Mọi ô trỏ cùng một đối tượng |
| 8 | Tưởng `new ArrayList<>(a)` chép cả đối tượng bên trong | Chỉ chép tham chiếu |
| 9 | Tưởng `subList` là bản sao | Là khung nhìn. Bọc bằng `new ArrayList<>(...)` |
| 10 | `add(0, x)` hoặc `remove(0)` trong vòng lặp lớn | Rất chậm. Dùng `ArrayDeque` |
| 11 | `Arrays.asList(mảng int[])` | Danh sách một phần tử. Dùng `Integer[]` hoặc stream |
| 12 | Viết `list = list.sort(...)` | Lỗi biên dịch, `sort` không trả về gì |
| 13 | Quên tạo danh sách con khi dùng `List<List<...>>` | `IndexOutOfBoundsException` |

---

## 16. Tóm tắt nhanh

> [!NOTE]
> - `ArrayList` là **một mảng cộng một biến đếm `size`**.
> - **Size** là số phần tử đang có, **capacity** là số ô của mảng bên trong.
> - `get`, `set` là `O(1)`. Thêm và xóa ở **cuối** là `O(1)`. Ở **đầu và giữa** là `O(n)` vì phải dời phần tử.
> - Đầy thì tạo mảng **gấp rưỡi** rồi chép sang: 10, 15, 22, 33... Mảng 10 ô chỉ được tạo khi thêm phần tử đầu tiên.
> - Biết trước số lượng lớn thì viết `new ArrayList<>(n)`.
> - `add(i, x)` chen thêm, `set(i, x)` thay thế. `remove(int)` theo vị trí, `remove(Object)` theo giá trị.
> - Xóa theo điều kiện: **`removeIf`**. Sửa mọi phần tử: **`replaceAll`**.
> - Danh sách chứa **tham chiếu**: chép danh sách không chép đối tượng bên trong.
> - `subList` là **khung nhìn** của danh sách gốc.
> - Không an toàn khi nhiều luồng cùng sửa.

---

## 17. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 17.1. Dễ: Đoán kết quả: size hay capacity?

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> a = new ArrayList<>(100);
        System.out.println(a.size());

        a.add("x");
        List<String> b = a;
        List<String> c = new ArrayList<>(a);
        a.add("y");
        System.out.println(a.size() + " " + b.size() + " " + c.size());

        a.set(0, null);
        System.out.println(a + " " + a.contains(null));
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Số 100 trong ngoặc là số **ô để sẵn**, không phải số phần tử. Biến nào trỏ cùng danh sách, biến nào có danh sách riêng?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
0
2 2 1
[null, y] true
```

`b = a` là hai tên gọi của một danh sách, còn `new ArrayList<>(a)` là bản chép tại thời điểm đó, nên không thấy `"y"` thêm vào sau. `ArrayList` cho phép chứa `null` và tìm được `null`.

</details>

### 17.2. Vừa: Mấy lần đổi mảng?

Không cần chạy, hãy tính: `new ArrayList<>()` rồi thêm lần lượt 50 phần tử thì mảng bên trong phải đổi sang mảng lớn hơn **mấy lần**? Tổng cộng bao nhiêu phần tử bị chép? Sau đó viết chương trình mô phỏng để kiểm tra (sức chứa mới bằng `old + old / 2`, lần thêm đầu tiên tạo mảng 10 ô).

**Kết quả cần in ra:**

```text
10 -> 15
15 -> 22
22 -> 33
33 -> 49
49 -> 73
Times: 5, copied: 129
```

<details>
<summary><b>Gợi ý</b></summary>

Dãy sức chứa: 10, 15, 22, 33... dừng khi đủ 50. Mỗi lần đổi mảng phải chép toàn bộ số phần tử đang có, tức bằng sức chứa cũ.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    public static void main(String[] args) {
        int capacity = 10;
        int copied = 0;
        int times = 0;
        for (int size = 0; size < 50; size++) {
            if (size == capacity) {              // đầy, phải đổi mảng
                int bigger = capacity + capacity / 2;
                System.out.println(capacity + " -> " + bigger);
                copied += size;
                capacity = bigger;
                times++;
            }
        }
        System.out.println("Times: " + times + ", copied: " + copied);
    }
}
```

Biết trước có 50 phần tử thì viết `new ArrayList<>(50)`: không đổi mảng lần nào, không chép phần tử nào.

</details>

### 17.3. Khó: Chọn ghế trong rạp

Rạp có 3 hàng, mỗi hàng 4 ghế. Dùng `List<List<Character>>` để lưu sơ đồ, `.` là ghế trống, `X` là đã đặt. Viết `book(row, seat)` trả về `true` nếu đặt được, `false` nếu ghế đã có người. In sơ đồ ở cuối.

**Kết quả cần in ra** khi đặt (0, 1), (2, 3), rồi đặt lại (0, 1):

```text
true
true
false
[., X, ., .]
[., ., ., .]
[., ., ., X]
```

<details>
<summary><b>Gợi ý</b></summary>

Phải tạo **ba danh sách hàng khác nhau**. Nếu tạo một hàng rồi thêm nó ba lần thì đặt một ghế sẽ thành đặt cả ba hàng ([mục 9.1](#91-dùng-lại-một-đối-tượng-trong-vòng-lặp)).

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Main {
    static List<List<Character>> seats = new ArrayList<>();

    static boolean book(int row, int seat) {
        List<Character> line = seats.get(row);
        if (line.get(seat) == 'X') {
            return false;
        }
        line.set(seat, 'X');
        return true;
    }

    public static void main(String[] args) {
        for (int row = 0; row < 3; row++) {
            seats.add(new ArrayList<>(Collections.nCopies(4, '.')));   // mỗi vòng một hàng mới
        }

        System.out.println(book(0, 1));
        System.out.println(book(2, 3));
        System.out.println(book(0, 1));
        for (List<Character> line : seats) {
            System.out.println(line);
        }
    }
}
```

`Collections.nCopies(4, '.')` cho một danh sách 4 dấu chấm nhưng **không sửa được**, nên phải bọc trong `new ArrayList<>(...)`. Ghế được đổi bằng `set` chứ không phải `add`, vì số ghế không thay đổi.

</details>

---

## 18. Câu hỏi ôn tập

### Cơ bản

<details>
<summary><b>Câu 1:</b> <code>ArrayList</code> là gì? Bên trong lưu dữ liệu bằng gì?</summary>

Là lớp cài đặt `List` bằng một mảng `Object[]` và một biến đếm `size`. Khi mảng đầy thì nó tạo mảng lớn hơn rồi chép sang.

</details>

<details>
<summary><b>Câu 2:</b> <code>ArrayList</code> có giữ thứ tự, cho trùng, cho <code>null</code> không?</summary>

Có cả ba: giữ đúng thứ tự thêm vào, cho phần tử trùng và cho `null`.

</details>

<details>
<summary><b>Câu 3:</b> <code>add(i, x)</code> và <code>set(i, x)</code> khác nhau thế nào?</summary>

`add` chen thêm vào vị trí `i`, các phần tử sau dời sang phải và danh sách dài ra. `set` thay phần tử ở vị trí `i`, độ dài giữ nguyên, trả về giá trị cũ.

</details>

<details>
<summary><b>Câu 4:</b> Danh sách có 5 phần tử. <code>add(5, x)</code> và <code>get(5)</code> có hợp lệ không?</summary>

`add(5, x)` hợp lệ, là thêm vào cuối. `get(5)` ném `IndexOutOfBoundsException`, vì chỉ số lớn nhất là 4.

</details>

<details>
<summary><b>Câu 5:</b> <code>List&lt;Integer&gt; a</code> chứa 1, 5, 3. <code>a.remove(1)</code> cho kết quả gì? Muốn xóa số 1 thì viết sao?</summary>

Xóa phần tử ở vị trí 1, tức là số 5, còn lại 1, 3. Muốn xóa số 1 thì viết `a.remove(Integer.valueOf(1))`.

</details>

<details>
<summary><b>Câu 6:</b> <code>indexOf</code> trả về gì khi không tìm thấy?</summary>

Trả về `-1`. Nó so bằng `equals` và trả về vị trí **đầu tiên**. Muốn vị trí cuối cùng thì dùng `lastIndexOf`.

</details>

### Cơ chế bên trong

<details>
<summary><b>Câu 7:</b> Size và capacity khác nhau thế nào?</summary>

Size là số phần tử đang có. Capacity là số ô của mảng bên trong. Size không bao giờ lớn hơn capacity, và chỉ có size là hỏi được qua `size()`.

</details>

<details>
<summary><b>Câu 8:</b> <code>new ArrayList&lt;&gt;(50)</code> có <code>size()</code> bằng bao nhiêu?</summary>

Bằng 0. Số 50 chỉ là sức chứa ban đầu. Vì vậy `get(0)` ngay sau đó ném `IndexOutOfBoundsException`, và `set(0, x)` cũng vậy. Phải `add` thì mới có phần tử.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao <code>get(i)</code> là <code>O(1)</code>?</summary>

Vì các ô của mảng nằm liền nhau và rộng bằng nhau, nên tính được địa chỉ ô `i` bằng một phép nhân và một phép cộng, không phải đi qua các ô trước.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao chen vào đầu danh sách là <code>O(n)</code>?</summary>

Vì mọi phần tử đang có phải dời sang phải một ô để chừa chỗ.

</details>

<details>
<summary><b>Câu 11:</b> Khi mảng bên trong đầy thì chuyện gì xảy ra?</summary>

Tạo mảng mới lớn gấp rưỡi, chép toàn bộ phần tử sang, rồi dùng mảng mới. Mảng cũ được Garbage Collector dọn.

</details>

<details>
<summary><b>Câu 12:</b> Sức chứa của <code>new ArrayList&lt;&gt;()</code> thay đổi thế nào khi thêm dần tới 16 phần tử?</summary>

Ban đầu là 0. Thêm phần tử đầu tiên thành 10, phần tử thứ 11 thành 15, phần tử thứ 16 thành 22.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao tăng gấp rưỡi thay vì tăng thêm một ô?</summary>

Tăng một ô thì lần `add` nào cũng phải chép lại tất cả, tổng cộng cỡ `n` bình phương. Tăng gấp rưỡi thì số lần chép rất ít, chia đều ra mỗi lần `add` vẫn là `O(1)`.

</details>

<details>
<summary><b>Câu 14:</b> <code>O(1)</code> khấu hao nghĩa là gì?</summary>

Từng lần `add` có thể chậm khi phải đổi mảng, nhưng tính trung bình trên nhiều lần thì mỗi lần chỉ tốn một lượng công việc cố định.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao khi xóa, ô cuối phải được gán <code>null</code>?</summary>

Để danh sách không còn giữ tham chiếu tới đối tượng đó, nhờ vậy Garbage Collector dọn được. Nếu quên thì bộ nhớ bị giữ lại vô ích.

</details>

<details>
<summary><b>Câu 16:</b> Xóa bớt phần tử có làm sức chứa nhỏ lại không?</summary>

Không, kể cả `clear()`. Muốn thu nhỏ thì gọi `trimToSize()`.

</details>

### Duyệt, xóa, sửa

<details>
<summary><b>Câu 17:</b> Vì sao xóa trong vòng lặp <code>for (int i = 0; ...; i++)</code> hay bỏ sót phần tử?</summary>

Xóa ở vị trí `i` thì phần tử kế tiếp dồn về đúng `i`, nhưng `i++` đã nhảy qua nó. Cách sửa: đi từ cuối về, hoặc dùng `removeIf`.

</details>

<details>
<summary><b>Câu 18:</b> <code>for (Integer p : list) p = p * 2;</code> có nhân đôi danh sách không?</summary>

Không. Chỉ đổi biến `p`, không đụng tới ô trong danh sách. Dùng `list.replaceAll(p -> p * 2)`.

</details>

<details>
<summary><b>Câu 19:</b> Gọi <code>set(i, x)</code> trong for-each có gây <code>ConcurrentModificationException</code> không?</summary>

Không, vì `set` không thay đổi số phần tử nên không tăng `modCount`.

</details>

<details>
<summary><b>Câu 20:</b> Fail-fast là gì?</summary>

Là cách làm báo lỗi ngay khi phát hiện danh sách bị sửa trong lúc duyệt. `ArrayList` làm việc này bằng biến đếm `modCount`. Đây là sự trợ giúp để tìm lỗi, không được bảo đảm trong mọi trường hợp.

</details>

<details>
<summary><b>Câu 21:</b> Sắp xếp danh sách sinh viên theo điểm giảm dần, bằng điểm thì theo tên. Viết thế nào?</summary>

`list.sort(Comparator.comparingDouble(Student::score).reversed().thenComparing(Student::name));`

</details>

### Tham chiếu và khung nhìn

<details>
<summary><b>Câu 22:</b> Thêm cùng một đối tượng vào danh sách ba lần rồi sửa nó thì sao?</summary>

Cả ba vị trí đều thấy thay đổi, vì ba ô cùng trỏ tới một đối tượng. Muốn ba phần tử độc lập thì phải `new` ba lần.

</details>

<details>
<summary><b>Câu 23:</b> <code>new ArrayList&lt;&gt;(a)</code> là sao chép nông hay sâu?</summary>

Sao chép nông. Hai danh sách độc lập về việc thêm bớt, nhưng các đối tượng bên trong vẫn dùng chung.

</details>

<details>
<summary><b>Câu 24:</b> <code>subList</code> trả về bản sao hay khung nhìn? Có hệ quả gì?</summary>

Khung nhìn. Sửa qua khung là sửa danh sách gốc. Nếu thêm hoặc xóa thẳng trên danh sách gốc thì khung nhìn không dùng được nữa.

</details>

<details>
<summary><b>Câu 25:</b> Xóa các phần tử từ vị trí 2 tới 4 bằng một dòng?</summary>

`list.subList(2, 5).clear();` vì vị trí kết thúc không được tính.

</details>

### So sánh và lựa chọn

<details>
<summary><b>Câu 26:</b> So sánh <code>ArrayList</code> với mảng.</summary>

Mảng có kích thước cố định và chứa được kiểu nguyên thủy. `ArrayList` tự lớn lên, có sẵn nhiều phép toán, nhưng chỉ chứa đối tượng nên tốn bộ nhớ hơn với số nguyên.

</details>

<details>
<summary><b>Câu 27:</b> So sánh <code>ArrayList</code> với <code>Vector</code>.</summary>

Cả hai đều dùng mảng. `Vector` khóa ở mọi thao tác và mặc định lớn gấp đôi, có từ Java 1.0. `ArrayList` không khóa, lớn gấp rưỡi. Code mới dùng `ArrayList`.

</details>

<details>
<summary><b>Câu 28:</b> Khi nào không nên dùng <code>ArrayList</code>?</summary>

Khi thường xuyên thêm, lấy ở đầu (dùng `ArrayDeque`), khi cần kiểm tra có chứa hay không nhiều lần (dùng `HashSet`), hoặc khi tra cứu theo khóa (dùng `HashMap`).

</details>

<details>
<summary><b>Câu 29:</b> Nhiều luồng cùng thêm vào một <code>ArrayList</code> thì có vấn đề gì?</summary>

Có thể mất phần tử hoặc ném lỗi, vì các luồng ghi đè lên nhau. Dùng danh sách riêng cho từng luồng, `Collections.synchronizedList`, hoặc `CopyOnWriteArrayList` khi đọc nhiều ghi ít.

</details>

<details>
<summary><b>Câu 30:</b> Sắp đọc khoảng 1 triệu dòng vào danh sách, tối ưu một chút bằng cách nào?</summary>

Tạo với sức chứa ước lượng trước: `new ArrayList<>(1_000_000)`, để không phải đổi mảng và chép lại nhiều lần.

</details>

---

| [« Bài 2: Danh sách (List)](./02-list.md) | [Về đầu trang](#bài-3-danh-sách-mảng-arraylist) | [Bài 4: Danh sách liên kết (LinkedList) »](./04-linked-list.md) |
| :--- | :---: | ---: |
