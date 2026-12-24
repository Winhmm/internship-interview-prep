# Bài 12: Tập hợp sắp xếp (TreeSet)

> **Java Core · Collections · Bài 12/17**
>
> `TreeSet` là tập hợp lúc nào cũng được **sắp xếp sẵn**. Nhưng giá trị thật của nó không nằm ở chỗ in ra cho đẹp. Nó trả lời được những câu hỏi mà `HashSet` bó tay: *số nào gần nhất?*, *có gì trong khoảng từ 8 giờ tới 10 giờ?*, *ai đứng ngay trên tôi?*. Bên trong là một **cây tìm kiếm tự cân bằng**, cấu trúc bạn sẽ gặp lại ở `TreeMap`, trong `HashMap`, và cả trong index của MySQL.

**Sau bài này bạn sẽ nắm được:**

- [x] Dùng nhóm phương thức riêng: `floor`, `ceiling`, `lower`, `higher`
- [x] Lấy một khoảng bằng `headSet`, `tailSet`, `subSet`
- [x] Vì sao `TreeSet` có thể âm thầm làm **mất phần tử**, và cách tránh
- [x] Cây tìm kiếm hoạt động ra sao, và vì sao phải cân bằng
- [x] Tự viết một cây tìm kiếm nhỏ
- [x] Chọn giữa `TreeSet`, `HashSet`, `PriorityQueue` và `List` đã sắp xếp

**Bản đồ bài học:**

```mermaid
mindmap
  root((TreeSet))
    Đặc điểm
      Luôn sắp xếp
      Không trùng
      Log n
    Câu hỏi riêng
      Nhỏ nhất và lớn nhất
      Gần nhất
      Trong khoảng
    Thế nào là trùng
      So sánh ra 0
      thenComparing
    Bên trong
      Cây tìm kiếm
      Trái nhỏ phải lớn
      Đỏ đen
    Bài toán
      Số gần nhất
      Lịch hẹn
      Bảng xếp hạng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ trò **đoán số**: "lớn hơn hay nhỏ hơn?". Mỗi câu hỏi loại đi một nửa. Cây tìm kiếm chơi đúng trò này.
> 2. Khi dạy, chơi thật với cả lớp: nghĩ một số từ 1 tới 100, cho đoán. Đếm số lượt, hiếm khi quá 7. Rồi hỏi: "nếu là số từ 1 tới một triệu thì sao?". Đáp án là 20.
> 3. Dành thời gian cho [mục 3](#3-trùng-nghĩa-là-so-sánh-ra-0). Đó là lỗi làm mất dữ liệu mà không báo gì cả.

> [!NOTE]
> **Kiến thức cần có trước:** [Set](./09-set.md) và [Comparable, Comparator](../oop/08-interface.md#8-comparable-và-comparator).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [TreeSet là gì?](#1-treeset-là-gì)
2. [Những câu hỏi chỉ TreeSet trả lời được](#2-những-câu-hỏi-chỉ-treeset-trả-lời-được)
3. [Trùng nghĩa là so sánh ra 0](#3-trùng-nghĩa-là-so-sánh-ra-0)
4. [Bên trong: cây tìm kiếm](#4-bên-trong-cây-tìm-kiếm)
5. [Tự viết một cây tìm kiếm](#5-tự-viết-một-cây-tìm-kiếm)
6. [Tốc độ](#6-tốc-độ)
7. [Chọn loại nào?](#7-chọn-loại-nào)
8. [Bài toán](#8-bài-toán)
9. [Những chi tiết hay bị hỏi](#9-những-chi-tiết-hay-bị-hỏi)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Ví dụ tổng hợp: bảng xếp hạng game](#11-ví-dụ-tổng-hợp-bảng-xếp-hạng-game)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn nghĩ trong đầu một số từ 1 tới 100, bạn mình đoán.

- *"50?"* "Nhỏ hơn."
- *"25?"* "Lớn hơn."
- *"37?"* "Lớn hơn."
- *"43?"* "Đúng rồi!"

Bốn câu là xong, vì mỗi câu trả lời **loại đi một nửa** số còn lại. Với 100 số thì nhiều nhất 7 câu. Với một triệu số cũng chỉ khoảng 20 câu.

`TreeSet` cất dữ liệu sao cho lúc nào cũng chơi được trò này: mỗi phần tử là một câu hỏi, nhỏ hơn thì rẽ trái, lớn hơn thì rẽ phải. Và trò này làm được một việc mà [chiếc tủ thuốc của `HashSet`](./10-hash-set.md#câu-chuyện-mở-đầu) không làm được: khi **không có** số bạn cần, nó vẫn chỉ ra được **số gần nhất**.

![Trò đoán số: 50, 25, 37, 43, mỗi câu trả lời loại đi một nửa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/12-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Cây tìm kiếm nhị phân** | Mỗi nút: bên trái nhỏ hơn, bên phải lớn hơn | Trò đoán số được vẽ ra giấy |
| **Gốc, lá** | Nút trên cùng, nút không có con | Câu hỏi đầu tiên, câu hỏi cuối cùng |
| **Chiều cao** | Số câu hỏi nhiều nhất phải trả lời | Số lượt đoán |
| **Cân bằng** | Hai bên trái phải cao gần bằng nhau | Hai đầu cân thăng bằng |
| **Cây đỏ đen** | Cây tự cân bằng nhờ tô màu các nút | Người đi trên dây tự chỉnh thăng bằng |
| **`floor`, `ceiling`** | Lớn nhất mà không quá `x`, nhỏ nhất mà không dưới `x` | Sàn nhà và trần nhà |
| **Khung nhìn khoảng** | Nhìn vào một đoạn của tập hợp gốc | Cửa sổ nhìn vào một đoạn đường |
| **Thứ tự tự nhiên** | Cách so có sẵn của kiểu, qua `Comparable` | Số thì so lớn nhỏ, chữ thì so vần |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 7, 8.1 | Dùng đúng `TreeSet` và tránh mất phần tử |
| **Lần hai** | 4.1 đến 4.3, 5, 6, 8.2, 8.3, 11 | Hiểu cây tìm kiếm, tự viết được |
| **Khi ôn phỏng vấn** | 4.4, 9, 10 | Trả lời câu hỏi về cây đỏ đen và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. TreeSet là gì?

### 1.1. Đặc điểm

| Đặc điểm | |
| :--- | :--- |
| Phần tử trùng | Không |
| Thứ tự | Luôn tăng dần, hoặc theo `Comparator` bạn đưa |
| `add`, `contains`, `remove` | `O(log n)` |
| `null` | Không cho phép (với thứ tự tự nhiên) |
| Phần tử cần có | `Comparable`, hoặc đưa `Comparator` |
| Khả năng riêng | Tìm gần nhất, lấy theo khoảng |
| An toàn khi nhiều luồng cùng sửa | Không |

### 1.2. Cách tạo

```java
import java.util.Comparator;
import java.util.List;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        TreeSet<Integer> numbers = new TreeSet<>(List.of(40, 10, 30, 20, 10));
        System.out.println(numbers);

        TreeSet<Integer> descending = new TreeSet<>(Comparator.reverseOrder());
        descending.addAll(numbers);
        System.out.println(descending);

        TreeSet<String> byLength = new TreeSet<>(
                Comparator.comparingInt(String::length).thenComparing(Comparator.naturalOrder()));
        byLength.addAll(List.of("kiwi", "fig", "banana", "plum"));
        System.out.println(byLength);
    }
}
```

**Kết quả:**

```text
[10, 20, 30, 40]
[40, 30, 20, 10]
[fig, kiwi, plum, banana]
```

Bạn không bao giờ gọi `sort`. Phần tử được đặt **đúng chỗ ngay lúc thêm vào**.

> [!TIP]
> Khai báo biến bằng `NavigableSet` hoặc `TreeSet` khi cần các phương thức ở mục 2. Khai báo bằng `Set` thì không thấy chúng.

---

## 2. Những câu hỏi chỉ TreeSet trả lời được

### 2.1. Đầu và cuối

```java
import java.util.List;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        TreeSet<Integer> scores = new TreeSet<>(List.of(70, 95, 82, 60));
        System.out.println("lowest " + scores.first() + ", highest " + scores.last());
        System.out.println(scores.descendingSet());         // khung nhìn ngược

        System.out.println(scores.pollFirst() + " removed, " + scores);
        System.out.println(scores.pollLast() + " removed, " + scores);
    }
}
```

**Kết quả:**

```text
lowest 60, highest 95
[95, 82, 70, 60]
60 removed, [70, 82, 95]
95 removed, [70, 82]
```

`first()` và `last()` ném `NoSuchElementException` khi rỗng. `pollFirst()` và `pollLast()` trả về `null`.

### 2.2. Bốn người hàng xóm

Đây là nhóm phương thức đáng giá nhất của `TreeSet`:

| Phương thức | Trả lời câu hỏi |
| :--- | :--- |
| `floor(x)` | Lớn nhất mà **nhỏ hơn hoặc bằng** `x` |
| `ceiling(x)` | Nhỏ nhất mà **lớn hơn hoặc bằng** `x` |
| `lower(x)` | Lớn nhất mà **nhỏ hơn hẳn** `x` |
| `higher(x)` | Nhỏ nhất mà **lớn hơn hẳn** `x` |

```java
import java.util.List;
import java.util.TreeSet;

public class Main {
    static void ask(TreeSet<Integer> s, int x) {
        System.out.println(x + ": floor " + s.floor(x) + ", ceiling " + s.ceiling(x)
                + ", lower " + s.lower(x) + ", higher " + s.higher(x));
    }

    public static void main(String[] args) {
        TreeSet<Integer> s = new TreeSet<>(List.of(10, 20, 30, 40));
        ask(s, 25);           // không có trong tập
        ask(s, 30);           // có trong tập
        ask(s, 5);            // nhỏ hơn tất cả
    }
}
```

**Kết quả:**

```text
25: floor 20, ceiling 30, lower 20, higher 30
30: floor 30, ceiling 30, lower 20, higher 40
5: floor null, ceiling 10, lower null, higher 10
```

![Trên trục số 10, 20, 30, 40: với 25 thì floor là 20, ceiling là 30, với 30 thì floor và ceiling là chính nó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/12-neighbors.png)

Mẹo nhớ: `floor` là **sàn nhà**, ở dưới chân bạn. `ceiling` là **trần nhà**, ở trên đầu. Cả hai chấp nhận chính `x`. Còn `lower`, `higher` thì **nhất định phải khác** `x`. Không có ai phù hợp thì cả bốn trả về `null`.

### 2.3. Lấy theo khoảng

```java
import java.util.List;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        TreeSet<Integer> hours = new TreeSet<>(List.of(7, 9, 10, 13, 15, 18));
        System.out.println("before 10:       " + hours.headSet(10));
        System.out.println("up to 10:        " + hours.headSet(10, true));
        System.out.println("from 13:         " + hours.tailSet(13));
        System.out.println("9 to before 15:  " + hours.subSet(9, 15));

        hours.subSet(9, 15).clear();                     // xóa cả khoảng
        System.out.println(hours);
    }
}
```

**Kết quả:**

```text
before 10:       [7, 9]
up to 10:        [7, 9, 10]
from 13:         [13, 15, 18]
9 to before 15:  [9, 10, 13]
[7, 15, 18]
```

![Trục giờ: headSet lấy phía trước, tailSet lấy phía sau, subSet lấy ở giữa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/12-ranges.png)

Quy ước mặc định giống [subList](./02-list.md#22-ô-và-khe): **lấy đầu trái, không lấy đầu phải**. Muốn khác thì truyền thêm `true` hoặc `false`.

Cả ba trả về **khung nhìn**: sửa khung là sửa tập gốc, như dòng `clear()` ở trên.

---

## 3. Trùng nghĩa là so sánh ra 0

### 3.1. Mất phần tử mà không ai báo

`TreeSet` **không** dùng `equals` hay `hashCode`. Hai phần tử so sánh ra 0 thì nó coi là một:

```java
import java.util.Comparator;
import java.util.List;
import java.util.TreeSet;

record Player(String name, int score) { }

public class Main {
    public static void main(String[] args) {
        List<Player> players = List.of(
                new Player("An", 90), new Player("Binh", 85), new Player("Chi", 90));

        TreeSet<Player> wrong = new TreeSet<>(Comparator.comparingInt(Player::score));
        wrong.addAll(players);
        System.out.println("wrong: " + wrong.size() + " players");

        TreeSet<Player> right = new TreeSet<>(
                Comparator.comparingInt(Player::score).thenComparing(Player::name));
        right.addAll(players);
        System.out.println("right: " + right.size() + " players");
    }
}
```

**Kết quả:**

```text
wrong: 2 players
right: 3 players
```

![An và Chi cùng 90 điểm nên TreeSet coi là một, Chi bị bỏ mất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/12-lost-tie.png)

`Chi` có cùng 90 điểm với `An`, phép so ra 0, vậy `Chi` bị coi là trùng và **biến mất**. Không lỗi, không cảnh báo.

> [!CAUTION]
> `Comparator` cho `TreeSet` phải so tới **thứ phân biệt được từng phần tử**, thường là mã hoặc tên: `.thenComparing(Player::name)`. Đây là lỗi nguy hiểm nhất khi dùng `TreeSet`.

### 3.2. Phần tử không so sánh được

```java
import java.util.TreeSet;

record Box(int size) { }

public class Main {
    public static void main(String[] args) {
        try {
            new TreeSet<Box>().add(new Box(1));
        } catch (ClassCastException e) {
            System.out.println("Box is not Comparable");
        }
        try {
            new TreeSet<String>().add(null);
        } catch (NullPointerException e) {
            System.out.println("null cannot be compared");
        }
    }
}
```

**Kết quả:**

```text
Box is not Comparable
null cannot be compared
```

**Vì sao?** Muốn đặt một phần tử vào cây, `TreeSet` phải hỏi "nhỏ hơn hay lớn hơn?". Lớp `Box` không trả lời được câu đó (không có `Comparable`), nên lỗi ngay ở phần tử **đầu tiên**. `null` cũng vậy: không có gì để so. Cách sửa cho `Box`: `new TreeSet<>(Comparator.comparingInt(Box::size))`.

### 3.3. Sửa phần tử đang nằm trong cây

Giống [HashSet](./08-equals-and-hash-code.md#71-sửa-đối-tượng-sau-khi-bỏ-vào-hashset) và [PriorityQueue](./07-priority-queue.md#32-sửa-phần-tử-đang-nằm-trong-hàng): sửa thuộc tính dùng để so sánh thì phần tử nằm **sai chỗ** trong cây, tìm và xóa đều có thể thất bại. Dùng `record`, và muốn đổi thì **lấy ra, tạo cái mới, thêm vào**.

---

## 4. Bên trong: cây tìm kiếm

### 4.1. Trái nhỏ, phải lớn

`TreeSet` bọc một `TreeMap`, giống như `HashSet` bọc `HashMap`. Và `TreeMap` là một **cây tìm kiếm nhị phân**. Mỗi nút có tối đa hai con, theo một quy tắc duy nhất: **mọi thứ bên trái nhỏ hơn nút, mọi thứ bên phải lớn hơn nút**.

![Cây với gốc 50, tìm 43: rẽ trái ở 50, rẽ phải ở 25, rẽ phải ở 37 rồi thấy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/12-search.png)

Tìm một số là đi từ gốc xuống, mỗi nút hỏi một câu "nhỏ hơn hay lớn hơn?". Số bước nhiều nhất bằng **chiều cao** của cây.

Khác với [heap](./07-priority-queue.md#41-cây-mà-cha-luôn-nhỏ-hơn-con): heap chỉ so cha với con, còn ở đây trái và phải cũng có thứ tự. Đòi hỏi nhiều hơn, đổi lại trả lời được nhiều câu hỏi hơn.

### 4.2. Thêm và duyệt

**Thêm:** đi như lúc tìm, tới chỗ trống thì đặt vào.

**Duyệt tăng dần:** với mỗi nút, đi hết **bên trái**, rồi **chính nó**, rồi hết **bên phải**. Cách đi này tên là *in-order* và luôn cho ra dãy đã sắp xếp:

![Duyệt trái, giữa, phải thì ra dãy tăng dần 12, 25, 37, 50, 62, 75, 87](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/12-in-order.png)

### 4.3. Vì sao phải cân bằng?

Thêm `50, 25, 75, 12, 37` thì cây đẹp. Nhưng thêm `1, 2, 3, 4, 5` thì số nào cũng lớn hơn số trước, cây chỉ toàn rẽ phải và biến thành một **danh sách liên kết**:

![Cây lệch cao 7 tầng, cây cân bằng chỉ 3 tầng với cùng 7 phần tử](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/12-balance.png)

Tìm trong cây lệch là `O(n)`, mất hết ý nghĩa. Vì vậy `TreeMap` dùng **cây đỏ đen**, một loại cây **tự cân bằng**: sau mỗi lần thêm hay xóa, nó kiểm tra và **xoay** lại nếu cần.

Đo thật chiều cao cây bên trong `TreeSet` khi thêm các số **tăng dần**, tức là trường hợp tệ nhất của cây thường:

| Số phần tử | Cây thường, không cân bằng | `TreeSet` |
| ---: | ---: | ---: |
| 7 | 7 | 4 |
| 1.000 | 1.000 | 17 |
| 1.000.000 | 1.000.000 | 37 |

Một triệu phần tử mà không bao giờ phải hỏi quá 37 câu.

### 4.4. Cây đỏ đen làm gì?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Mỗi nút được tô **đỏ** hoặc **đen**, và cây luôn giữ các quy tắc:

1. Gốc màu đen.
2. Nút đỏ không có con màu đỏ.
3. Mọi đường từ gốc xuống các chỗ trống đều đi qua **cùng số nút đen**.

Từ quy tắc 2 và 3 suy ra: đường dài nhất không quá **gấp đôi** đường ngắn nhất. Không cân bằng hoàn hảo, nhưng đủ để chiều cao luôn cỡ `log n`.

Khi quy tắc bị phá, cây sửa bằng cách đổi màu và **xoay**. Phép xoay đổi vai cha con mà vẫn giữ nguyên "trái nhỏ, phải lớn":

![Xoay trái: 10, 20, 30 thẳng hàng được xoay để 20 lên làm gốc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/12-rotation.png)

Mỗi lần thêm hoặc xóa chỉ cần nhiều nhất vài phép xoay. Khi phỏng vấn, bạn chỉ cần nói được ba quy tắc và ý nghĩa của chúng, hiếm khi phải viết code cây đỏ đen.

---

## 5. Tự viết một cây tìm kiếm

Bản này **không** tự cân bằng, để tập trung vào ý chính:

```java
import java.util.ArrayList;
import java.util.List;

class MyTreeSet<E extends Comparable<E>> {
    private static class Node<E> {
        final E item;
        Node<E> left;
        Node<E> right;

        Node(E item) {
            this.item = item;
        }
    }

    private Node<E> root;

    boolean add(E item) {
        if (root == null) {
            root = new Node<>(item);
            return true;
        }
        Node<E> n = root;
        while (true) {
            int c = item.compareTo(n.item);
            if (c == 0) {
                return false;                       // so ra 0 là trùng
            }
            Node<E> child = c < 0 ? n.left : n.right;
            if (child == null) {                    // tới chỗ trống: đặt vào
                if (c < 0) {
                    n.left = new Node<>(item);
                } else {
                    n.right = new Node<>(item);
                }
                return true;
            }
            n = child;
        }
    }

    int stepsToFind(E item) {                       // đếm số câu hỏi
        int steps = 0;
        for (Node<E> n = root; n != null; ) {
            steps++;
            int c = item.compareTo(n.item);
            if (c == 0) {
                return steps;
            }
            n = c < 0 ? n.left : n.right;
        }
        return -1;
    }

    E floor(E item) {
        E best = null;
        for (Node<E> n = root; n != null; ) {
            int c = item.compareTo(n.item);
            if (c == 0) {
                return n.item;
            }
            if (c < 0) {
                n = n.left;                         // nút này lớn quá, sang trái
            } else {
                best = n.item;                      // ứng viên, thử tìm số lớn hơn nữa
                n = n.right;
            }
        }
        return best;
    }

    List<E> inOrder() {
        List<E> out = new ArrayList<>();
        walk(root, out);
        return out;
    }

    private void walk(Node<E> n, List<E> out) {
        if (n == null) {
            return;
        }
        walk(n.left, out);
        out.add(n.item);
        walk(n.right, out);
    }
}

public class Main {
    public static void main(String[] args) {
        MyTreeSet<Integer> tree = new MyTreeSet<>();
        for (int x : new int[]{50, 25, 75, 12, 37, 62, 87, 25}) {
            tree.add(x);
        }
        System.out.println(tree.inOrder());
        System.out.println("steps to find 62: " + tree.stepsToFind(62));
        System.out.println("floor 60: " + tree.floor(60) + ", floor 5: " + tree.floor(5));

        MyTreeSet<Integer> skewed = new MyTreeSet<>();
        for (int i = 1; i <= 7; i++) {
            skewed.add(i);
        }
        System.out.println("skewed, steps to find 7: " + skewed.stepsToFind(7));
    }
}
```

**Kết quả:**

```text
[12, 25, 37, 50, 62, 75, 87]
steps to find 62: 3
floor 60: 50, floor 5: null
skewed, steps to find 7: 7
```

Hãy chú ý phương thức `floor`: nó chạy y như lúc tìm, chỉ thêm một việc là **ghi nhớ ứng viên tốt nhất** mỗi khi rẽ phải. Toàn bộ sức mạnh "tìm gần nhất" nằm ở một dòng đó.

---

## 6. Tốc độ

Đo với 1 triệu số nguyên ngẫu nhiên trên máy của mình:

| Việc | `TreeSet` | `HashSet` |
| :--- | ---: | ---: |
| Thêm 1 triệu phần tử | 1.060 tới 1.270 ms | 270 tới 410 ms |
| Hỏi `contains` 1 triệu lần | 870 tới 1.030 ms | 130 tới 260 ms |
| Bộ nhớ mỗi phần tử | Khoảng 40 byte | Khoảng 41 byte |

Chậm hơn `HashSet` khoảng 3 tới 6 lần. Tính ra mỗi thao tác vẫn chỉ khoảng **một phần triệu giây**, nên đừng ngại dùng khi cần tới khả năng riêng của nó.

![TreeSet chậm hơn HashSet vài lần, nhưng làm được những việc HashSet không làm được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/12-tradeoff.png)

| Thao tác | Tốc độ |
| :--- | :---: |
| `add`, `remove`, `contains` | `O(log n)` |
| `floor`, `ceiling`, `lower`, `higher` | `O(log n)` |
| `first`, `last`, `pollFirst`, `pollLast` | `O(log n)` |
| Duyệt hết theo thứ tự | `O(n)` |
| `headSet`, `subSet`, `tailSet` | `O(1)` để tạo khung nhìn |
| `subSet(...).size()` | **`O(k)`**, phải đếm từng phần tử trong khoảng |

Dòng cuối là một bất ngờ: `TreeSet` không biết sẵn mỗi khoảng có bao nhiêu phần tử, nên muốn biết "tôi đứng hạng mấy?" bằng `headSet(x).size()` sẽ phải đếm.

---

## 7. Chọn loại nào?

| Bạn cần | Chọn |
| :--- | :--- |
| Chỉ hỏi "có không?" | `HashSet` |
| Giữ thứ tự thêm vào | `LinkedHashSet` |
| Lúc nào cũng cần có thứ tự, trong khi vẫn thêm bớt | **`TreeSet`** |
| Tìm giá trị gần nhất, lấy theo khoảng | **`TreeSet`** |
| Chỉ cần lấy phần tử nhỏ nhất ra, cho phép trùng | `PriorityQueue` |
| Có đủ dữ liệu rồi, sắp xếp một lần | `ArrayList` rồi `sort` |
| Sắp xếp để hiển thị cuối cùng | `new TreeSet<>(set)`, hoặc `stream().sorted()` |

**So với `PriorityQueue`:** cả hai đều đưa phần tử nhỏ nhất ra trước. `TreeSet` duyệt được theo thứ tự, xem được cả hai đầu, xóa phần tử bất kỳ trong `O(log n)`, nhưng **không cho trùng**. `PriorityQueue` cho trùng và nhẹ hơn, xem phần tử đầu là `O(1)`.

---

## 8. Bài toán

### 8.1. Giá trị gần nhất

**Đề:** shop có các cỡ giày. Khách hỏi cỡ không có, hãy gợi ý cỡ gần nhất.

```java
import java.util.List;
import java.util.TreeSet;

public class Main {
    static Double nearest(TreeSet<Double> sizes, double want) {
        Double below = sizes.floor(want);
        Double above = sizes.ceiling(want);
        if (below == null) {
            return above;                            // cả hai cùng null khi tập rỗng
        }
        if (above == null) {
            return below;
        }
        return want - below <= above - want ? below : above;
    }

    public static void main(String[] args) {
        TreeSet<Double> sizes = new TreeSet<>(List.of(38.0, 39.5, 41.0, 43.0));
        for (double want : new double[]{39.0, 41.0, 42.5, 36.0, 50.0}) {
            System.out.println(want + " -> " + nearest(sizes, want));
        }
    }
}
```

**Kết quả:**

```text
39.0 -> 39.5
41.0 -> 41.0
42.5 -> 43.0
36.0 -> 38.0
50.0 -> 43.0
```

Với `HashSet` thì phải duyệt hết. Ở đây chỉ hai câu hỏi, dù shop có một triệu cỡ giày.

### 8.2. Lịch hẹn không trùng giờ

**Đề:** tiệm cắt tóc nhận lịch hẹn. Chỉ nhận khi không chồng lên lịch nào đã có.

**Ý tưởng:** các lịch đã có không chồng nhau, nên lịch mới chỉ có thể đụng **hai người hàng xóm**: lịch ngay trước và lịch ngay sau. Không cần xét những lịch khác.

```java
import java.util.Comparator;
import java.util.TreeSet;

record Booking(int start, int end, String name) { }

class BarberShop {
    private final TreeSet<Booking> bookings = new TreeSet<>(Comparator.comparingInt(Booking::start));

    boolean book(int start, int end, String name) {
        Booking wanted = new Booking(start, end, name);
        Booking before = bookings.floor(wanted);           // bắt đầu trước hoặc cùng lúc
        Booking after = bookings.ceiling(wanted);          // bắt đầu sau hoặc cùng lúc
        if (before != null && before.end() > start) {
            System.out.println(name + ": conflicts with " + before.name());
            return false;
        }
        if (after != null && after.start() < end) {
            System.out.println(name + ": conflicts with " + after.name());
            return false;
        }
        bookings.add(wanted);
        System.out.println(name + ": booked " + start + "-" + end);
        return true;
    }
}

public class Main {
    public static void main(String[] args) {
        BarberShop shop = new BarberShop();
        shop.book(9, 10, "An");
        shop.book(13, 15, "Binh");
        shop.book(10, 11, "Chi");
        shop.book(14, 16, "Dung");
        shop.book(12, 14, "Em");
        shop.book(11, 13, "Giang");
    }
}
```

**Kết quả:**

```text
An: booked 9-10
Binh: booked 13-15
Chi: booked 10-11
Dung: conflicts with Binh
Em: conflicts with Binh
Giang: booked 11-13
```

![Lịch mới chỉ cần so với lịch ngay trước và lịch ngay sau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/12-booking.png)

Ở đây `Comparator` chỉ so giờ bắt đầu mà **không** sợ mất phần tử, vì hai lịch cùng giờ bắt đầu chắc chắn chồng nhau và đã bị từ chối từ trước. Đó là trường hợp hiếm hoi "so một tiêu chí" là đúng ý.

### 8.3. Điểm cao thứ ba

**Đề:** tìm **mức** điểm cao thứ ba, các điểm bằng nhau tính là một mức. Không đủ ba mức thì trả về mức cao nhất.

```java
import java.util.TreeSet;

public class Main {
    static int thirdHighest(int[] scores) {
        TreeSet<Integer> top = new TreeSet<>();
        for (int s : scores) {
            top.add(s);                    // tự bỏ trùng
            if (top.size() > 3) {
                top.pollFirst();           // chỉ giữ 3 mức cao nhất
            }
        }
        return top.size() == 3 ? top.first() : top.last();
    }

    public static void main(String[] args) {
        System.out.println(thirdHighest(new int[]{90, 95, 90, 80, 95, 70}));
        System.out.println(thirdHighest(new int[]{90, 95}));
    }
}
```

**Kết quả:**

```text
80
95
```

Cùng ý "nhóm chỉ có K chỗ" với [bài PriorityQueue](./07-priority-queue.md#61-k-phần-tử-lớn-nhất). Dùng `TreeSet` khi đề nói **các mức khác nhau**, dùng `PriorityQueue` khi các giá trị trùng vẫn tính riêng.

---

## 9. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. compareTo nên thống nhất với equals

Tài liệu Java khuyên: `a.compareTo(b) == 0` thì `a.equals(b)` cũng nên là `true`. Không giữ điều này thì chương trình vẫn chạy, nhưng `TreeSet` và `HashSet` cho hai kết quả khác nhau với cùng dữ liệu. Ví dụ nổi tiếng là `BigDecimal` ở [bài 8, mục 7.3](./08-equals-and-hash-code.md#73-khi-equals-và-compareto-không-đồng-ý-với-nhau).

### 9.2. Khung nhìn khoảng có giới hạn

```java
import java.util.List;
import java.util.SortedSet;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        TreeSet<Integer> s = new TreeSet<>(List.of(1, 5, 9));
        SortedSet<Integer> view = s.subSet(1, 6);
        s.add(3);
        System.out.println(view);                // thấy phần tử mới của tập gốc

        try {
            view.add(100);                       // ngoài khoảng của khung nhìn
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
[1, 3, 5]
key out of range
```

Khung nhìn thấy mọi thay đổi của tập gốc trong khoảng của nó, và từ chối phần tử nằm ngoài khoảng.

### 9.3. Vì sao không dùng cây AVL?

Cây AVL cân bằng chặt hơn nên tìm nhanh hơn một chút, nhưng phải xoay nhiều hơn khi thêm và xóa. Cây đỏ đen nới lỏng để thêm, xóa rẻ hơn, hợp với một lớp dùng cho mọi mục đích.

Còn database thì dùng **B+ tree**, mỗi nút chứa hàng trăm khóa thay vì một, vì đọc từ đĩa theo từng trang lớn. Xem [bài chỉ mục, mục 3](../../database/sql/07-indexes.md#3-b-tree-cấu-trúc-bên-trong-index).

### 9.4. Nhiều luồng

Dùng `ConcurrentSkipListSet`: cũng luôn sắp xếp, cũng có `floor` và `ceiling`, và an toàn khi nhiều luồng cùng sửa.

---

## 10. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 10.1. Chữ hoa và chữ thường

```java
import java.util.List;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        System.out.println(new TreeSet<>(List.of("banana", "Apple", "cherry", "Zebra")));
        System.out.println(new TreeSet<>(List.of("10", "9", "100")));
    }
}
```

**Kết quả:**

```text
[Apple, Zebra, banana, cherry]
[10, 100, 9]
```

`String` so theo mã ký tự: mọi chữ hoa đứng trước mọi chữ thường, nên `Zebra` trước `banana`. Và chuỗi số so từng chữ: `"100"` trước `"9"`.

### 10.2. contains dùng gì để so?

```java
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        TreeSet<String> s = new TreeSet<>(String.CASE_INSENSITIVE_ORDER);
        s.add("Java");
        System.out.println(s.contains("JAVA") + " " + s.add("java") + " " + s);
        System.out.println(s.contains("JAVA") && s.iterator().next().equals("JAVA"));
    }
}
```

**Kết quả:**

```text
true false [Java]
false
```

`contains` hỏi `Comparator`, không hỏi `equals`. Nó nói "có `JAVA`", dù thứ nằm bên trong là `Java`.

### 10.3. Trừ để so sánh

```java
import java.util.List;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        TreeSet<Double> s = new TreeSet<>((a, b) -> (int) (a - b));
        s.addAll(List.of(1.2, 1.9, 2.5));
        System.out.println(s);
    }
}
```

**Kết quả:**

```text
[1.2, 2.5]
```

`(int) (1.9 - 1.2)` là `0`, nên `1.9` bị coi là trùng với `1.2`. Còn `2.5 - 1.2 = 1.3` ép thành 1, vẫn được giữ. Dùng `Double.compare` hoặc `Comparator.comparingDouble`.

---

## 11. Ví dụ tổng hợp: bảng xếp hạng game

**Yêu cầu:**

- Người chơi có điểm, bảng xếp hạng từ cao xuống thấp. Bằng điểm thì ai đạt mức đó **trước** đứng trên.
- Cộng điểm cho một người thì vị trí cập nhật ngay.
- Xem top 3.
- Xem người **ngay trên** mình và còn thiếu bao nhiêu điểm để vượt.
- Tìm những người có điểm trong một khoảng.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.TreeSet;

record Entry(String name, int score, long reachedAt) { }

class Leaderboard {
    private static final Comparator<Entry> ORDER = Comparator.comparingInt(Entry::score).reversed()
            .thenComparingLong(Entry::reachedAt);          // reachedAt không bao giờ trùng

    private final TreeSet<Entry> ranking = new TreeSet<>(ORDER);
    private final Map<String, Entry> byName = new HashMap<>();
    private long clock = 0;

    void addPoints(String name, int points) {
        Entry old = byName.get(name);
        int score = points;
        if (old != null) {
            ranking.remove(old);                           // lấy ra trước
            score += old.score();
        }
        Entry updated = new Entry(name, score, clock++);   // tạo cái mới
        ranking.add(updated);                              // rồi thêm vào đúng chỗ
        byName.put(name, updated);
    }

    List<String> top(int n) {
        List<String> result = new ArrayList<>();
        for (Entry e : ranking) {
            if (result.size() == n) {
                break;
            }
            result.add(e.name() + ":" + e.score());
        }
        return result;
    }

    String nextTarget(String name) {
        Entry me = byName.get(name);
        Entry above = ranking.lower(me);                   // đứng ngay trước mình trong bảng
        if (above == null) {
            return name + " is the leader";
        }
        return name + " needs " + (above.score() - me.score() + 1) + " to pass " + above.name();
    }

    List<String> between(int low, int high) {              // điểm từ low tới high
        Entry from = new Entry("", high, Long.MIN_VALUE);  // bảng xếp giảm dần nên high đứng trước
        Entry to = new Entry("", low, Long.MAX_VALUE);
        List<String> names = new ArrayList<>();
        for (Entry e : ranking.subSet(from, true, to, true)) {
            names.add(e.name());
        }
        return names;
    }
}

public class Main {
    public static void main(String[] args) {
        Leaderboard board = new Leaderboard();
        board.addPoints("An", 120);
        board.addPoints("Binh", 200);
        board.addPoints("Chi", 150);
        board.addPoints("Dung", 150);
        board.addPoints("Em", 90);
        System.out.println(board.top(3));
        System.out.println(board.nextTarget("Dung"));

        board.addPoints("An", 100);
        System.out.println(board.top(3));
        System.out.println(board.nextTarget("An"));
        System.out.println(board.nextTarget("Em"));
        System.out.println("100 to 200: " + board.between(100, 200));
    }
}
```

**Kết quả:**

```text
[Binh:200, Chi:150, Dung:150]
Dung needs 1 to pass Chi
[An:220, Binh:200, Chi:150]
An is the leader
Em needs 61 to pass Dung
100 to 200: [Binh, Chi, Dung]
```

![An từ 120 lên 220 điểm: lấy bản cũ ra, thêm bản mới, cây đặt An lên đầu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/12-leaderboard.png)

**Nhìn lại:**

- `Chi` và `Dung` cùng 150 điểm mà không ai biến mất, nhờ `thenComparingLong(reachedAt)`, và luật "đạt trước đứng trên" cũng do chính nó lo.
- "Người ngay trên mình" là `lower`, vì bảng xếp giảm dần nên đứng trước nghĩa là điểm cao hơn.
- Cập nhật điểm là **lấy ra, tạo mới, thêm vào**, không bao giờ sửa phần tử đang nằm trong cây. `record` làm cho việc sửa nhầm là không thể.
- Hai collection phối hợp: `Map` tìm người theo tên, `TreeSet` lo thứ hạng.

**Tự thử thêm:** thêm phương thức `rank(name)` cho biết đang hạng mấy bằng `headSet(me).size() + 1`, rồi nghĩ xem vì sao nó chậm khi có một triệu người chơi. Redis có sẵn kiểu *sorted set* giải quyết đúng bài toán này.

---

## 12. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `Comparator` chỉ so một tiêu chí có thể bằng nhau | **Mất phần tử, không báo lỗi.** Thêm `thenComparing` |
| 2 | Phần tử không `Comparable`, không đưa `Comparator` | `ClassCastException` khi `add` |
| 3 | Thêm `null` | `NullPointerException` |
| 4 | Dùng `floor(x)` mà không kiểm tra `null` | `NullPointerException` khi không có ai phù hợp |
| 5 | Nhầm `lower` với `floor` | `floor` nhận chính `x`, `lower` thì không |
| 6 | Tưởng `subSet(a, b)` lấy cả `b` | Không lấy đầu phải. Dùng `subSet(a, true, b, true)` |
| 7 | Sửa phần tử đang nằm trong cây | Sai vị trí, không tìm lại được |
| 8 | `(a, b) -> a - b`, hoặc ép `double` thành `int` | Tràn số, hoặc mất phần tử. Dùng `Integer.compare`, `Double.compare` |
| 9 | Gọi `headSet(x).size()` liên tục trên tập lớn | Phải đếm từng phần tử |
| 10 | Dùng `TreeSet` chỉ để hỏi "có không?" | Chậm hơn `HashSet` vài lần mà không được gì |
| 11 | Khai báo kiểu `Set` rồi gọi `floor` | Lỗi biên dịch. Khai báo `TreeSet` hoặc `NavigableSet` |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - `TreeSet` luôn **sắp xếp**, không trùng, mọi thao tác chính là `O(log n)`.
> - Khả năng riêng: `floor`, `ceiling` (nhận cả `x`), `lower`, `higher` (khác hẳn `x`), và lấy khoảng bằng `headSet`, `tailSet`, `subSet`.
> - Trùng là khi **so sánh ra 0**, không dùng `equals`. Nhớ `thenComparing` tới thứ phân biệt được từng phần tử.
> - Các khoảng là **khung nhìn**, mặc định lấy đầu trái, bỏ đầu phải.
> - Bên trong là **cây tìm kiếm**: trái nhỏ, phải lớn. Duyệt trái, giữa, phải thì ra thứ tự tăng dần.
> - **Cây đỏ đen** tự cân bằng, một triệu phần tử cũng chỉ cao vài chục tầng.
> - Muốn đổi phần tử: lấy ra, tạo cái mới, thêm vào.
> - Chỉ cần hỏi "có không?" thì dùng `HashSet`.

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 14.1. Dễ: Đoán kết quả: hàng xóm

```java
import java.util.List;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        TreeSet<Integer> set = new TreeSet<>(List.of(10, 20, 30, 40));
        System.out.println(set.floor(20) + " " + set.lower(20));
        System.out.println(set.ceiling(25) + " " + set.higher(40));
        System.out.println(set.headSet(30) + " " + set.tailSet(30));
        System.out.println(set.pollFirst() + " " + set);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`floor` và `ceiling` tính cả số bằng, `lower` và `higher` thì không. Không tìm thấy thì trả về `null`. `headSet` mặc định không lấy mốc, `tailSet` có lấy mốc.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
20 10
30 null
[10, 20] [30, 40]
10 [20, 30, 40]
```

`headSet(30)` và `tailSet(30)` ghép lại vừa đúng cả tập hợp, không thừa không thiếu. Nhờ vậy quy ước "đầu lấy, cuối không lấy" rất tiện khi chia khoảng.

</details>

### 14.2. Vừa: Chọn kích cỡ áo

Cửa hàng có áo số 36, 38, 42, 44. Khách mặc số `n`: nếu có đúng số thì lấy, không có thì lấy **số lớn hơn gần nhất**, hết số lớn hơn thì báo `Sorry`.

**Kết quả cần in ra** cho khách số 38, 39, 45:

```text
38 -> 38
39 -> 42
45 -> Sorry
```

<details>
<summary><b>Gợi ý</b></summary>

Một phương thức của `TreeSet` làm được cả hai việc đầu. Trường hợp cuối là khi nó trả về `null`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        TreeSet<Integer> sizes = new TreeSet<>(List.of(36, 38, 42, 44));
        for (int wanted : new int[] {38, 39, 45}) {
            Integer size = sizes.ceiling(wanted);
            System.out.println(wanted + " -> " + (size == null ? "Sorry" : size));
        }
    }
}
```

Phải khai báo `Integer size`, không phải `int size`. Viết `int` thì khi `ceiling` trả về `null`, Java cố mở hộp `null` và ném `NullPointerException`.

</details>

### 14.3. Khó: Hai học sinh điểm gần nhau nhất

Cho danh sách điểm chưa sắp xếp, tìm khoảng cách **nhỏ nhất** giữa hai điểm bất kỳ. Điểm tới liên tục, sau mỗi điểm mới phải trả lời ngay khoảng cách nhỏ nhất tính tới lúc đó.

**Kết quả cần in ra** khi điểm tới lần lượt là 50, 90, 65, 85, 63:

```text
+50 best = none
+90 best = 40
+65 best = 15
+85 best = 5
+63 best = 2
```

<details>
<summary><b>Gợi ý</b></summary>

Điểm mới chỉ có thể tạo khoảng cách nhỏ hơn với hai hàng xóm **sát nó nhất**: `floor` và `ceiling`. Không cần so với tất cả.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        TreeSet<Integer> scores = new TreeSet<>();
        int best = Integer.MAX_VALUE;
        for (int score : new int[] {50, 90, 65, 85, 63}) {
            Integer below = scores.floor(score);
            Integer above = scores.ceiling(score);
            if (below != null) {
                best = Math.min(best, score - below);
            }
            if (above != null) {
                best = Math.min(best, above - score);
            }
            scores.add(score);
            System.out.println("+" + score + " best = " + (scores.size() < 2 ? "none" : best));
        }
    }
}
```

Mỗi điểm mới chỉ tốn `O(log n)`. Nếu sắp xếp lại cả danh sách sau mỗi điểm thì tốn `O(n log n)` mỗi lần. Khi dữ liệu **tới dần** và cần trả lời ngay, cây là lựa chọn hợp lý. Có hai điểm bằng nhau thì sao? `floor` tính cả số bằng, nên khoảng cách là 0, vẫn đúng.

</details>

---

## 15. Câu hỏi ôn tập

### Cơ bản

<details>
<summary><b>Câu 1:</b> <code>TreeSet</code> khác <code>HashSet</code> ở điểm nào?</summary>

Luôn sắp xếp, có các phương thức tìm gần nhất và lấy khoảng, thao tác là `O(log n)` thay vì `O(1)`, và phần tử phải so sánh được.

</details>

<details>
<summary><b>Câu 2:</b> Phần tử của <code>TreeSet</code> cần điều kiện gì?</summary>

Cài đặt `Comparable`, hoặc `TreeSet` được tạo với một `Comparator`.

</details>

<details>
<summary><b>Câu 3:</b> Tạo <code>TreeSet</code> xếp giảm dần thế nào?</summary>

`new TreeSet<>(Comparator.reverseOrder())`. Hoặc giữ tập tăng dần như cũ rồi duyệt qua `descendingSet()` khi cần chiều ngược lại.

</details>

<details>
<summary><b>Câu 4:</b> <code>TreeSet</code> có chứa <code>null</code> được không?</summary>

Không, với thứ tự tự nhiên thì ném `NullPointerException`, vì không so sánh được.

</details>

### Hàng xóm và khoảng

<details>
<summary><b>Câu 5:</b> Tập 10, 20, 30. <code>floor(20)</code>, <code>lower(20)</code>, <code>ceiling(21)</code>, <code>higher(30)</code> cho kết quả gì?</summary>

20, 10, 30 và `null`. `floor` và `ceiling` nhận cả số bằng, `lower` và `higher` thì không. Không có ai phù hợp thì trả về `null`.

</details>

<details>
<summary><b>Câu 6:</b> <code>floor</code> và <code>lower</code> khác nhau thế nào?</summary>

`floor(x)` nhận cả chính `x`. `lower(x)` phải nhỏ hơn hẳn `x`.

</details>

<details>
<summary><b>Câu 7:</b> <code>subSet(5, 10)</code> có gồm 5 và 10 không?</summary>

Có 5, không có 10. Muốn cả hai thì viết `subSet(5, true, 10, true)`.

</details>

<details>
<summary><b>Câu 8:</b> <code>headSet</code>, <code>tailSet</code>, <code>subSet</code> trả về bản sao hay khung nhìn?</summary>

Khung nhìn. Sửa qua nó là sửa tập gốc, và thấy được thay đổi của tập gốc.

</details>

<details>
<summary><b>Câu 9:</b> Tìm giá trị gần <code>x</code> nhất bằng <code>TreeSet</code> thế nào?</summary>

Lấy `floor(x)` và `ceiling(x)`, bên nào gần hơn thì chọn, nhớ xử lý khi một bên là `null`.

</details>

<details>
<summary><b>Câu 10:</b> <code>first()</code> và <code>pollFirst()</code> khác nhau thế nào?</summary>

`first()` chỉ xem và ném lỗi khi rỗng. `pollFirst()` lấy ra và trả về `null` khi rỗng.

</details>

### Trùng

<details>
<summary><b>Câu 11:</b> <code>TreeSet</code> quyết định hai phần tử trùng nhau bằng cách nào?</summary>

Khi `compareTo` hoặc `Comparator` trả về 0. Nó không dùng `equals` và `hashCode`.

</details>

<details>
<summary><b>Câu 12:</b> Xếp người chơi theo điểm bằng <code>TreeSet</code>, vì sao có người bị mất?</summary>

Vì hai người bằng điểm so ra 0 nên bị coi là trùng. Phải so tiếp bằng `thenComparing`, ví dụ theo tên.

</details>

<details>
<summary><b>Câu 13:</b> Khi nào chỉ so một tiêu chí là an toàn?</summary>

Khi tiêu chí đó chắc chắn không trùng giữa các phần tử, ví dụ mã duy nhất.

</details>

<details>
<summary><b>Câu 14:</b> <code>new TreeSet&lt;&gt;(String.CASE_INSENSITIVE_ORDER)</code> chứa <code>Java</code>. <code>contains("JAVA")</code> ra gì?</summary>

`true`, vì `contains` hỏi `Comparator`. Cũng vì vậy, `add("JAVA")` trả về `false` và tập vẫn chỉ giữ chữ `Java` ban đầu.

</details>

<details>
<summary><b>Câu 15:</b> <code>compareTo</code> không thống nhất với <code>equals</code> thì có hậu quả gì?</summary>

`TreeSet` và `HashSet` cho kết quả khác nhau với cùng dữ liệu, như `BigDecimal` 2.0 và 2.00.

</details>

### Cây tìm kiếm

<details>
<summary><b>Câu 16:</b> Quy tắc của cây tìm kiếm nhị phân là gì?</summary>

Mọi phần tử bên trái nhỏ hơn nút, mọi phần tử bên phải lớn hơn nút.

</details>

<details>
<summary><b>Câu 17:</b> Duyệt cây theo thứ tự nào để ra dãy tăng dần?</summary>

Trái, chính nó, rồi phải (in-order). Mọi thứ bên trái nhỏ hơn nên in trước, mọi thứ bên phải lớn hơn nên in sau, và quy tắc đó lặp lại ở từng nút.

</details>

<details>
<summary><b>Câu 18:</b> Thêm lần lượt 1, 2, 3, 4, 5 vào cây không cân bằng thì sao?</summary>

Cây lệch hẳn sang phải như danh sách liên kết, tìm mất `O(n)`.

</details>

<details>
<summary><b>Câu 19:</b> <code>TreeSet</code> dùng loại cây nào để tránh chuyện đó?</summary>

Cây đỏ đen, tự cân bằng sau mỗi lần thêm và xóa. Vì vậy một triệu phần tử thì tìm mất nhiều nhất khoảng 40 bước, thay vì một triệu bước.

</details>

<details>
<summary><b>Câu 20:</b> Nêu các quy tắc chính của cây đỏ đen.</summary>

Gốc đen, nút đỏ không có con đỏ, và mọi đường từ gốc xuống chỗ trống có cùng số nút đen.

</details>

<details>
<summary><b>Câu 21:</b> Từ các quy tắc đó suy ra điều gì về chiều cao?</summary>

Đường dài nhất không quá gấp đôi đường ngắn nhất, nên chiều cao luôn cỡ `log n`.

</details>

<details>
<summary><b>Câu 22:</b> Phép xoay trong cây dùng để làm gì?</summary>

Giảm độ lệch bằng cách đổi vai cha con, mà vẫn giữ quy tắc trái nhỏ phải lớn.

</details>

<details>
<summary><b>Câu 23:</b> Cây tìm kiếm khác heap ở điểm nào?</summary>

Heap chỉ bảo đảm cha nhỏ hơn con. Cây tìm kiếm còn có thứ tự giữa bên trái và bên phải, nên tìm được phần tử bất kỳ và duyệt được theo thứ tự.

</details>

### Tốc độ và lựa chọn

<details>
<summary><b>Câu 24:</b> Tốc độ của <code>add</code>, <code>contains</code>, <code>floor</code>?</summary>

Đều là `O(log n)`. Mỗi bước so sánh bỏ đi khoảng một nửa số phần tử còn lại. Chậm hơn `O(1)` của `HashSet` nhưng vẫn rất nhanh.

</details>

<details>
<summary><b>Câu 25:</b> <code>subSet(a, b).size()</code> có phải <code>O(1)</code> không?</summary>

Không. Phải đếm từng phần tử trong khoảng. Khoảng rộng thì tốn `O(n)`. Chỉ cần biết có rỗng không thì hỏi `isEmpty()`.

</details>

<details>
<summary><b>Câu 26:</b> Khi nào chọn <code>TreeSet</code>, khi nào chọn <code>PriorityQueue</code>?</summary>

`TreeSet` khi cần duyệt theo thứ tự, tìm gần nhất, xóa phần tử bất kỳ và không có trùng. `PriorityQueue` khi chỉ cần lấy phần tử đầu và cho phép trùng.

</details>

<details>
<summary><b>Câu 27:</b> Có sẵn toàn bộ dữ liệu, chỉ cần in ra theo thứ tự một lần thì dùng gì?</summary>

Chép vào `ArrayList` rồi `sort`, đơn giản và nhanh hơn. `TreeSet` chỉ đáng dùng khi dữ liệu còn thêm bớt mà lúc nào cũng cần đúng thứ tự.

</details>

### Ứng dụng

<details>
<summary><b>Câu 28:</b> Nhận lịch hẹn không trùng giờ, vì sao chỉ cần so với hai lịch?</summary>

Vì các lịch đã có không chồng nhau, lịch mới chỉ có thể đụng lịch ngay trước (`floor`) hoặc ngay sau (`ceiling`).

</details>

<details>
<summary><b>Câu 29:</b> Cập nhật điểm của một người đang nằm trong <code>TreeSet</code> thế nào cho đúng?</summary>

`remove` bản cũ, tạo đối tượng mới với điểm mới, rồi `add` vào. Sửa thẳng sẽ làm phần tử nằm sai chỗ.

</details>

<details>
<summary><b>Câu 30:</b> Cần tập hợp sắp xếp cho nhiều luồng thì dùng gì?</summary>

`ConcurrentSkipListSet`. Đây là bản nhiều luồng của `TreeSet`, có đủ `floor`, `ceiling`. Thao tác cũng là `O(log n)`.

</details>

---

| [« Bài 11: Tập hợp giữ thứ tự (LinkedHashSet)](./11-linked-hash-set.md) | [Về đầu trang](#bài-12-tập-hợp-sắp-xếp-treeset) | [Bài 13: Bảng tra cứu (Map) »](./13-map.md) |
| :--- | :---: | ---: |
